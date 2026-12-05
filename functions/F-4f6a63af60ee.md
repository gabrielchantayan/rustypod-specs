<!-- Trusted provenance: F-4f6a63af60ee; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4f6a63af60ee

## Purpose

F-4f6a63af60ee performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repeating call-and-write sequence. The supplied representation contains no normal return path.

Its established observable behavior is memory mutation and interaction with unresolved dependencies. Initialization, device configuration, and dispatch processing are possible interpretations, but none is established as its application-level purpose.

This contract distinguishes:

- **Established static evidence:** operations and dependencies visible in the supplied representation.
- **Conditional arithmetic consequences:** conclusions requiring a faithful 32-bit machine-operation interpretation.
- **documented_only unknowns:** properties not established by the supplied material.

No runtime tests have been performed.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the represented body. |
| Second | Opaque 32-bit value | No explicit use in the represented body. |
| Third | Pointer to a signed 16-bit quantity | Used directly as a write address and numerically in scaled addresses and call arguments. |
| Fourth | Opaque 16-bit value | Repeatedly stored during the opening update sequence. |

Let **P** denote the third argument’s numeric address. Destinations include P, 2P, 64P, and 128P. These are scaled numeric addresses, not element offsets within an established array. Providing one writable 16-bit object is insufficient to establish safe execution.

### Additional entry state

The body also consumes:

- An incoming control-flow-related value forming the first indirect target.
- An incoming integer shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for early stores.
- Global storage and addressed memory.
- Secondary result-register values associated with calls, including values used as addresses.

The actual calling convention and complete entry-state requirements are **documented_only**. The four explicit arguments do not account for every represented input.

### Outputs, ownership, and preconditions

No return value is represented, and no normal return is reachable in the displayed body. Results are the calls, reads, stores, and resulting state changes.

No explicit allocation, release, or ownership transfer is established. Dependencies may allocate, release, retain arguments, or mutate memory; their contracts are unavailable.

Progress requires valid call targets and valid storage for every access actually reached, including low numeric addresses. The function performs no visible bounds, alignment, null-address, or dependency-result validation.

### Widths and arithmetic

The representation distinguishes 8-bit, 16-bit, 32-bit, and paired 64-bit quantities.

- Narrow stores retain the destination-width bit pattern.
- Paired results are sometimes consumed as separate low and high 32-bit halves.
- Unsigned byte selectors range from 0 through 255.
- Unsigned right shifts are logical.
- Under the conditional 32-bit machine model, address additions, products, and left shifts retain their low 32 bits.

Signed overflow and left shifts of negative signed values do not receive a portable language-level interpretation here. Endianness and alignment requirements are **documented_only**.

## Behavior

### Ordering and storage terminology

The body consists of a straight-line prefix and an unconditional terminal loop. No visible branch validates inputs or handles an error result.

Repeated accesses are separate events, even when their addresses and values coincide. Reads separated by dependency calls cannot be merged. Dependencies have no established global-preservation guarantee.

The following role labels identify storage without assigning application semantics:

| Label | Identifying access pattern |
|---|---|
| **Clearing-source storage** | Evaluated three times immediately after the argument-derived stores. |
| **Reset storage** | Repeatedly assigned zero between major call and store groups. |
| **State storage** | Assigned zero near the beginning of the byte/slot section, later sampled, assigned zero again, and sampled twice more. |
| **Base storage** | Independently observed at three stages for byte destinations and later address calculations. |
| **Fixed word** | A 32-bit quantity at numeric address 68. |
| **Output storage** | Receives a dependency result logically shifted right by 18 near the end of the prefix. |

Distinct labels do not establish disjoint physical storage. Symbol overlap and computed-address aliasing remain possible.

### Opening calls and argument-derived stores

Four indirect calls precede the first direct store. Their visible arguments include 2P and shifted incoming state. The first target depends on incoming control-flow state; subsequent opening targets use embedded target-construction constants.

The opening 16-bit writes occur in this order:

1. The fourth argument at 2P.
2. The low 16 bits of the incoming signed 16-bit state shifted left by five, at P.
3. Four pairs at 128P followed by 64P. Each first write stores the fourth argument. The first pair’s second write stores the shifted incoming state; the next three store the low 16 bits of 128P.
4. Four more pairs at 128P followed by 64P. Each first write stores zero; each second write stores the low 16 bits of 128P.

Aliasing is not checked. Later writes can replace earlier data, but the intermediate accesses remain observable.

### Three observations for the initial clearing group

The clearing-source storage is evaluated **three times before the six clearing stores**:

1. The first observation is retained for the final four stores.
2. The second observation determines the address of the second store.
3. The third observation determines the address of the first store.

Calling these observations **A**, **B**, and **C** in read order, the function performs six 16-bit zero stores at:

| Store order | Destination |
|---|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

No dependency call intervenes between these three reads, but that does not establish equal observations. Equality requires a stability assumption covering the storage and its access semantics, including possible external changes or read side effects.

The first observation remains the basis of the final four stores even if later reads differ. Conversely, the first two stores do not use that retained observation.

Reset storage then receives zero. Further zero assignments occur later, interspersed with calls and memory updates.

### Call-driven 16-bit updates

The following call groups initially pass zeros, then combinations of returned values, shifted results, and zeros. Some results are treated as 32-bit quantities; others are split into two 32-bit halves. No handle, length, status, or ownership meaning is established.

A substantial middle section constructs address bases from high result halves shifted left by 16. For such a base **B**, represented 16-bit destinations include:

- 2B and B.
- B plus the logical right shift by 14 of B’s low 24 bits.
- 256B.
- A returned displacement plus 256B.

Groups differ in order and stored values. Some clear 2B and later overwrite it. Values include zero, retained 16-bit projections, and truncated shifted bases. Calls intervene before some later stores, and returned displacements must not be assumed zero.

Under the conditional 32-bit model, B has zero low 16 bits, so its low-16-bit projection and those of further left shifts are zero. This simplifies values, not the existence or destinations of accesses.

Later operations derive a smaller base from the low 24 bits of an address shifted right by eight, write at that base and twice that base, and perform additional repeated scaled-address stores.

### Explicit zero-derived addresses

One clearing group derives its addresses from retained quantities explicitly set to zero. It performs twelve ordered 16-bit zero stores at numeric address zero.

These are not conditional clears or null checks. If address zero is inaccessible, later behavior is not normally reachable under a literal execution model. Whether zero denotes writable memory, special storage, or inaccurate recovery is **documented_only**.

Subsequent groups use returned addresses or secondary result-register values. They write zero at twice an address and then at the address itself, with several pairs repeated.

### Byte-directed operations and word slots

The next lengthy section interleaves calls with byte writes and 32-bit slot updates.

A recurring destination is formed by loading an unsigned byte from a computed address and adding 17 to the loaded value. Such destinations range from numeric address 17 through 272. The loaded byte is not a full-width pointer.

Other writes go directly to a retained or freshly computed base plus 17. These differ from selector-directed destinations.

Stored bytes include low-eight-bit projections of dependency results, loaded words, shifted retained quantities, and zero. A later zero store is not necessarily a clear of the earlier destination: selectors are sometimes reloaded after calls.

Repeated 32-bit accesses use computed addresses plus 20, with differing scale factors. Local relationships also include offsets 0, 1, 4, 12, 17, and 28. These relationships do not establish a common object type or allocation size.

Two sequences explicitly write the same retained byte to base plus 17 and then base plus 1. The order matters if accesses overlap or have device semantics.

### Ordered state-storage and base-storage observations

The following chronology identifies all displayed direct observations of these two storages and the retained-value relationships relevant to later accesses.

**1. Initial state-storage zero assignment.**  
At the beginning of the byte/slot section, state storage receives an expression established as zero from retained zero-valued state. Numerous calls and memory operations follow. The assignment does not prove that a later observation remains zero.

**2. First base-storage observation.**  
During the long byte-update section, base storage is sampled into a 32-bit address quantity. A byte zero is immediately written at that observed value plus 17.

The retained observation is subsequently supplied to calls, including shifted forms. After intervening calls, it also determines a selector-load address at twice that observation plus 1. That selector supplies another byte destination. This is not a fresh base-storage read.

**3. First state-storage observation.**  
Later, state storage is sampled before a sequence of seven indirect calls. The eventual 32-bit store writes that retained observation shifted left by five, at four times a dependency result plus 20.

The value is not reread at the eventual store. Dependency changes to state storage during those calls do not change this retained operand. They may still affect returned destinations or aliased memory.

**4. Second state-storage zero assignment and second observation.**  
After additional operations, including the first two fixed-word reads described below, state storage receives zero again.

Five calls follow, then a 32-bit zero store at four times a returned quantity plus 20. State storage is sampled **after** that store and those intervening calls.

This second retained observation supplies:

- Its low eight bits for a later byte store.
- Its left shift by two as a call argument.
- Its logical right shift by six as another call argument.
- The low eight bits of its logical right shift by 22 for a later byte store.

It cannot be replaced with the preceding assigned zero without an additional preservation assumption.

**5. Second base-storage observation.**  
After five more calls following the second state observation, base storage is read independently and used immediately as the destination basis for the low-eight-bit byte store: observed base plus 17.

The state operand remains the retained second state observation. The base operand is this newly evaluated base observation, not the first one.

**6. Third base-storage observation.**  
After another dependency sequence, base storage is sampled again. The low eight bits of the retained state observation shifted right by 22 are written at this third base observation plus 17.

This third base observation is retained across five subsequent calls, then multiplied by 64 to address a 32-bit load. Let that loaded word be **W**. W is stored at 4W plus 20.

**7. Third state-storage observation.**  
Following that load and store, state storage is sampled again. Its product by 33,554,432 determines a retained destination basis. After five calls, W is stored at that retained basis plus 20.

The state observation used for this destination is distinct from the earlier observation used for byte projections and arguments.

Dependencies may change either storage between observations. Retained operands nevertheless remain tied to their stated observations; fresh reads must not be substituted for them.

### Fixed-address word reads and the separate computed load

The 32-bit fixed word at numeric address 68 is read independently at three stages.

1. A retained computed base receives byte value 8 at offset 17. The fixed word is then read for the second argument of an indirect call.
2. Following that call and four further calls, byte value 5 is written at offset 17 of the same retained base. The fixed word is read again for the second argument of the next call.
3. Much later, after the third state-storage observation and further byte/call sequences, the fixed word is read again. Its value is stored as a 32-bit word at eight times a dependency result plus 20.

These observations are not interchangeable. Neither intervening calls nor intervening memory writes are established to preserve the fixed word.

For the third stage, let **R** be the 32-bit dependency result used for the destination. A derived quantity is then formed from R’s low 30 bits logically shifted right by 20. Call that quantity **Q**; it ranges from 0 through 1,023.

After another five-call sequence, a separate 32-bit load occurs at **Q plus 68**. Its result is stored at four times another dependency result plus 20.

This computed-address load is not a fourth unconditional read of the fixed word. It addresses numeric address 68 only when Q is zero. Other aliasing is environment-dependent; alignment is not checked. Even when Q is zero, the read remains a later independent observation.

### Final state updates and terminal loop

Near the end of the prefix, a dependency result is logically shifted right by 18 and assigned to output storage. The resulting 32-bit value ranges from 0 through 16,383. It is passed to dependencies; its logical right shift by 19 is zero.

Further selector-directed zero writes use independently loaded bytes from numeric address 1. Additional 32-bit stores include a retained selector value, zero, and scaled dependency results.

Immediately before loop entry, the function loads an unsigned selector from numeric address 1 and writes the low eight bits of a dependency result shifted left by two at selector plus 17. That shifted result is also retained for the first loop cycle.

Each cycle:

- Executes five indirect calls.
- Reloads the unsigned selector at numeric address 1.
- Writes the low eight bits of the retained quantity logically shifted right by 22 at selector plus 17.
- Executes five more indirect calls.
- Forms a new shifted quantity from the final result for subsequent call arguments.
- Sets the retained quantity supplying the byte projection to zero.

Thus the first cycle’s projected byte can be nonzero. Later cycles write zero, while continuing to reload their selectors. The initial pre-loop byte write is a separate event.

There is no visible exit condition, iteration limit, delay guarantee, or normal return.

## Side effects

Established direct effects include ordered 8-bit, 16-bit, and 32-bit stores; global observations and updates; argument-derived, result-derived, and selector-directed accesses; and indefinite indirect-call activity after loop entry.

Accesses may overlap each other or global storage. Repeated identical writes may remain observable, particularly for special memory.

No rollback, synchronization, atomicity, reentrancy, or fault-recovery guarantee is established. A fault or nonreturning dependency can leave partial mutations. Unknown callees may modify globals, pointed-to storage, or ownership state.

## Dependencies

The only supplied opaque function ID is F-4f6a63af60ee itself. No dependency ID is established for the indirect targets; inventing one would imply unsupported identity. Those dependencies remain **documented_only unresolved**.

Their unknown contracts include calling conventions, argument interpretation, result-register conventions, global mutations, memory retention or release, error signaling, and nonreturning behavior.

Similar target-construction patterns do not prove shared identity or shared state-preservation behavior.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Independent clearing observations.** If the clearing-source reads yield 1, 2, and 3 in order, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Treating every destination as derived from 1 is incorrect.

2. **Stable clearing source.** If all three observations are guaranteed equal, the destinations can be described using one common numeric value, but the three read events remain distinct.

3. **Retained state across calls.** If the first state observation is 3 and a later dependency changes that storage to 9, the corresponding retained-value slot store writes 96 under the 32-bit model, not 288.

4. **Zero assignment followed by mutation.** If a dependency changes state storage after its second zero assignment but before its second observation, later byte projections and arguments use the newly observed value.

5. **Independent bases.** If the second and third base observations are 4,096 and 8,192, their direct byte destinations are 4,113 and 8,209. The later 64-times-base word load uses the retained third observation.

6. **Independent fixed-word values.** If the first two fixed-word reads yield different words, their respective calls receive those different words. The third read is independently evaluated for its later slot store.

7. **Computed load distinction.** If Q is 1, the computed word load addresses 69, not 68. If Q is zero, it addresses 68 but still occurs after intervening calls.

8. **Selector boundary.** A loaded selector of 255 produces destination 272, not an index into an inferred object.

9. **Narrow truncation.** Incoming signed 16-bit state of 2,048 shifted left by five contributes zero to the corresponding 16-bit stores under the machine-bit interpretation.

10. **Loop transition and faults.** If all accesses succeed and dependencies return, the first loop projection may be nonzero and later projections are zero. If an earlier call does not return or an access faults, later events are not required; prior mutations have no represented rollback.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered boundary, explicit interface, and entry-state requirements.
- Exact indirect dependency identities and result conventions.
- Physical widths and overlaps of some global storage.
- Validity, alignment, endianness, and device semantics of addressed memory.
- External mutation and read-side-effect behavior.
- Whether excluded unreachable regions affect interpretation.
- Whether the terminal loop and unusual low-address accesses reflect intended execution.
- Application meaning, ownership transfer, and error-handling behavior.

Initialization-like intent is an inference only. It does not justify deleting repeated accesses, merging observations, assuming preserved globals, or inventing successful completion.

## Evidence

This contract is based solely on the supplied static representation. No dependency bodies, implementation access, execution traces, or runtime tests were available.

The established evidence consists of displayed access widths, ordered evaluations, retained-value uses, scaled addresses, indirect calls, repeated global observations, and the unconditional terminal loop. Recovery warnings concerning unreachable regions and overlapping symbols limit executable interpretations.

Arithmetic examples are conditional deductions, not measured behavior. No trusted snapshot provenance or runtime verification is asserted.
