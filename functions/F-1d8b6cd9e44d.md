<!-- Trusted provenance: F-1d8b6cd9e44d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1d8b6cd9e44d

## Purpose

F-1d8b6cd9e44d performs ordered indirect invocations and memory mutations, then enters an unconditional execution cycle with no represented exit.

No application-level purpose is established. Initialization or configuration is **inferred intent**, suggested by repeated clearing writes and small control values; neither interpretation is an acceptance requirement.

This contract describes established static evidence and its conditional consequences. It does not establish a verified executable interface. Unresolved incoming state, dependency interfaces, address semantics, and storage relationships limit replacement fidelity.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First | Signed 32-bit integer | Determines the initial byte-write address and two equal shifted arguments to the entry dependency. |
| Second | Opaque 32-bit quantity | No explicit use in the supplied representation. |
| Third | Pointer to 16-bit storage in a represented 32-bit address domain | Supplies a retained numerical address, dependency arguments, and halfword destinations. |
| Fourth | Opaque 16-bit quantity | Supplies repeated halfword-store values. |

The third input has no supplied length or established object layout. Multiplying its numerical address does not establish an access within an array beginning there.

The absence of an explicit use of the second input does not prove that unresolved dependencies ignore its incoming machine representation.

### Additional inputs and storage

Execution also depends on an unresolved incoming byte, incoming control-transfer state, globals, memory-derived addresses, dependency results, and secondary result channels.

The following names are descriptive contract labels, not recovered identifiers:

| Storage role | Established relationship |
|---|---|
| Checkpoint global | Read and saved before the unconditional byte store preceding the mask test; the saved value supplies a later argument on the taken branch. |
| Scaling global | Read separately three times before a six-store clearing group. |
| Clearing global | Explicitly cleared at five stages separated by calls and other writes. |
| Auxiliary global | Initially assigned zero; later captured, cleared, and freshly reloaded. |
| Address-selector global | Read separately at three later checkpoints. |
| Shifted-result global | Receives an unsigned dependency result shifted right by 18. |

These roles do not establish disjoint storage. Global declarations and alias relationships are incomplete. Explicit byte, halfword, and word accesses are respectively 8, 16, and 32 bits. The checkpoint value is retained as a 32-bit integer; scaling-global values are represented as signed 32-bit integers. Later auxiliary-global values are consumed as 32-bit quantities. The address-selector global’s storage width is not established by its conversion to a 32-bit quantity.

### Outputs and execution requirements

No ordinary return value or return path is represented. If execution reaches the terminal cycle and its accesses and dependencies continue completing, it remains there indefinitely.

There is no established success code, failure code, cancellation mechanism, or completed output buffer. Earlier execution can cease through a fault, an invalid control-transfer target, or a non-returning dependency; no recovery behavior is represented.

Reached addresses must support the specified access widths, including numerical address zero and other low addresses. Indirect targets and secondary result channels must satisfy the actual machine calling convention. These are execution requirements, not validations performed by this operation.

## Behavior

### Arithmetic and layout boundaries

Byte and halfword stores retain the low 8 and 16 bits respectively. Explicit words and most address calculations occupy a represented 32-bit domain. Some dependency results expose 64 bits, with their lower and upper 32-bit halves consumed separately.

Address scaling is numerical. Twice a pointer’s numerical address is not the next halfword element. Repeated displacements and scaling factors do not establish a contiguous buffer or common record layout.

Unsigned masks and logical right shifts permit direct bit-level conclusions. Signed left shifts, overflowing signed multiplication, and conversion of overflowing integers to addresses do not establish portable arithmetic semantics. Any conclusion requiring 32-bit wrapping is conditional on that target interpretation.

Endianness, alignment requirements, memory-map validity, and access-triggered hardware effects remain **documented_only**.

### Entry and preparation

The first explicit external memory effect writes the unresolved incoming byte to twice the first input’s numerical value. No validation precedes it.

F-unknown-01 then receives two equal arguments formed by shifting the first input left by 12. Its target depends on incoming control-transfer state.

A long preparation region invokes the call-site collection F-unknown-02 in represented order. Repeated motifs obtain a result and later pass that result shifted left by two. Other invocations expose no explicit arguments; that does not establish absence of machine-state inputs.

Several checkpoints write the incoming byte to a result-derived address shifted left by three, then pass two equal arguments formed from that result shifted left by 14. Other invocations pass a result together with its left-two-bit shift. A later checkpoint uses a left-23-bit byte-write address and subsequently passes two zero arguments.

Repeated calls and writes are observable events, not interchangeable calculations.

### Checkpoint capture, unconditional store, and mask test

The checkpoint establishes this order:

1. Obtain an unsigned 32-bit dependency result.
2. Read the checkpoint global and retain its 32-bit value.
3. Write the incoming byte to the result shifted left by three.
4. Test whether the result’s low 30 bits are zero.

The global read and byte store occur on both branch outcomes. The mask test guards additional calls, not the preceding store.

On the taken branch, a dependency first receives zero. Four further calls intervene before another dependency receives the **saved checkpoint-global value shifted left by two**. This argument does not use a fresh global read. Mutation of the global by an aliasing byte store or an intervening dependency does not change the retained value.

Additional call groups occur within the taken branch. The untaken path skips them. Both paths continue into subsequent preparation; this does not imply identical dependency targets or identical external state at continuation.

### Input-derived halfword group

Let P denote the third input’s retained numerical address. Before the stores, dependencies receive combinations including twice P and 64P.

The group begins with a halfword write of the fourth input at 2P, followed by a halfword write at P containing the low 16 bits of P shifted left by 15.

Eight ordered pairs follow. Each pair writes first at 128P, then at 64P:

- At 128P, the first four values are the fourth input; the last four are zero.
- At 64P, the first value is the low 16 bits of P shifted left by 15; the remaining seven are the low 16 bits of P shifted left by seven.

All eighteen stores are separate events. Aliasing can overwrite earlier values. No null, bounds, or alignment check is represented.

### Scaling-global reads and clearing-global transitions

Three separate scaling-global reads precede the next store group:

- The first value is retained for later destinations.
- The second supplies a destination at 32 times that value.
- The third supplies the first destination, at 64 times that value.

The six zero-valued halfword stores occur in this order: the third-derived destination, the second-derived destination, then 1,048,576 and 524,288 times the first retained value, followed by that last pair again.

These are three represented reads, despite the absence of intervening dependency calls. Their equivalence under a particular memory model is not established here.

The clearing global receives five explicit zero writes:

| Clear | Position and following activity |
|---|---|
| First | After the six-store group; followed by calls including four zero arguments and two retained zero arguments. |
| Second | After that call group; followed by result propagation and shifted arguments. |
| Third | Before the long split-result and halfword-update region. |
| Fourth | After that region and its final scaled clearing writes; followed by calls whose displayed arithmetic arguments reduce to zero. |
| Fifth | After twelve zero-valued halfword writes at numerical address zero; followed by split-result calls and result-derived clears. |

Each clear establishes zero only at its own write point. No dependency is assumed to preserve the storage afterward.

### Result-driven halfword updates

The split-result region forwards lower and upper 32-bit result halves, retains selected values across calls, and derives numerical bases using left shifts, often by 16.

Its ordered update groups include:

- Halfword stores at twice a base and at the base itself.
- A destination equal to the base plus its masked low 24 bits shifted right by 14.
- Stores at 256 times a base.
- Stores at a returned integer plus that scaled base.
- Previously retained halfwords written after intervening calls.

Some groups write the doubled destination repeatedly. Values include zero, truncated shifted addresses, and earlier retained halfwords. These operations do not establish array clearing.

The region ends with additional halfword writes derived from a masked and shifted base, repeated writes at doubled and unscaled destinations, and two repetitions of a scaled zero-write pair.

After the fifth clearing-global write, a returned address receives zero halfwords at twice its numerical value and at the address itself. Four subsequent dependency sequences use unresolved secondary address results. The first three each perform four alternating zero halfword writes at doubled and unscaled destinations; the fourth performs two.

The auxiliary global is then assigned a zero-valued expression derived from an unsigned quantity already set to zero. A retained numerical selector is also zero, making the first ensuing selector-byte source address exactly 1.

### Later byte and word interactions

A recurring interaction reads an unsigned byte at a calculated address displaced by one, then writes a byte at 17 plus the read value. Its write destination therefore lies between 17 and 272 inclusive. The read byte is a **destination selector**, not a full-width pointer.

Values written include zero, truncated words, shifted dependency results, and truncated unsigned right shifts. Calls separate many writes from subsequent selector rereads. A later clear can therefore select a different destination.

| Address relationship | Established access |
|---|---|
| Calculated base plus 1 | Explicit byte reads; some separate direct byte writes. |
| Base plus 17 | Explicit byte writes. |
| Scaled numerical value plus 20 | Numerous 32-bit word writes and some word reads. |
| Base plus 4 | Word reads supplying byte values or later calculations. |
| Base plus 12 | Address passed to dependencies; this alone establishes no direct access there. |
| Four times a result plus 28 | Byte write containing the low byte of four times that result. |
| Numerical address 68, or a derived offset plus 68 | Separate word reads described below. |

These width-specific relationships do not establish a shared record type.

Where a word supplies a byte-write value and a separate byte supplies the destination selector, both reads must complete before the write. A total order between those two reads is not independently established merely by their appearance within one compound expression.

### Auxiliary-global capture and fresh reloads

The auxiliary global has distinguishable saved-value and fresh-read uses:

1. After earlier byte/word activity, its value is captured. Calls intervene before that saved value shifted left by five is written as a word at four times a later result plus 20.
2. Much later, after further accesses and calls, the auxiliary global is explicitly cleared.
3. Calls follow, then a result-derived word destination receives zero. Only afterward is the auxiliary global freshly read into a retained unsigned 32-bit quantity.
4. After further calls, that retained quantity’s low byte is written using a fresh address-selector-global value plus 17. The retained auxiliary value also supplies shifted dependency arguments.
5. Calls intervene before another fresh address-selector-global read. The retained auxiliary value shifted right by 22 supplies the byte written at this new selector plus 17.
6. After further calls and a word interaction derived from the retained selector, the auxiliary global is read again. This new value multiplied by 33,554,432 determines an address retained across calls; a later word write targets that address plus 20.

Neither the initial zero assignment nor the later clear permits replacing subsequent reads with zero.

### Address-selector-global reads

Three separate reads of this global are explicit:

- The earlier read supplies a numerical selector for a zero byte write at selector plus 17. The saved selector is reused in calls and later supplies a byte-read address at twice the selector plus one.
- After the auxiliary global’s later clear and reload, a new read supplies the destination for the retained auxiliary value’s low byte.
- After intervening calls, a third read supplies the destination for the retained auxiliary value shifted right by 22. This selector is retained across further calls and then supplies a word-read address at 64 times its value. The word obtained supplies both a word-store address and its value.

These reads are not interchangeable. Unlike an explicit unsigned-byte selector read, this global access does not establish a value range of 0 through 255. Its relationship to the separately cleared global remains unknown.

### Separate word reads involving address 68

Near the end, a retained calculated base supplies a byte-write destination at base plus 17. That location receives 8, then numerical address 68 is read as a word for a dependency argument.

After intervening calls, the same byte location receives 5. Address 68 is read again for another dependency argument.

Later, following additional calls and auxiliary-global activity, a third direct word read at address 68 supplies a word write at eight times a new result plus 20.

Subsequent calls precede a different word read. Its address is 68 plus the original result’s masked low 30 bits shifted right by 20. The offset ranges from 0 through 1,023. The resulting word is copied to another result-derived destination.

An offset of zero makes the last source address coincide with 68; it does not merge the accesses or make any earlier word reusable.

### Final state changes and terminal cycle

An unsigned dependency result shifted right by 18 is written to the shifted-result global, then passed three times to a dependency. The retained shifted value is at most 16,383, so shifting it right by 19 yields zero. This conclusion concerns the retained quantity, not a later global reload.

Another independently obtained unsigned result is also shifted right by 18 and used in later calls. A retained byte selector supplies a later word-store value through an unresolved secondary address channel.

Further word writes propagate retained values through result-derived destinations. A zero numerical selector makes the final recurring byte-source address exactly 1. Before the cycle, a byte read from address 1 selects a destination at that byte plus 17, where the low byte of a retained left-shifted dependency result is written.

Each cycle iteration performs dependency calls, freshly reads an unsigned destination selector from address 1, and writes at selector plus 17. No explicit read of the selected destination’s contents is represented.

The first in-cycle write contains the low byte of the retained pre-cycle quantity shifted right by 22. Before repetition, that retained quantity is replaced with zero; subsequent writes at this cycle point contain zero. A later dependency result shifted left by two becomes an argument on the next iteration. The freshly read selector also contributes an argument shifted left by 18.

No termination test is represented.

## Side effects

Effects extend beyond storage reachable through the third input: indirect invocations, global mutations, byte/halfword/word accesses, low-address accesses, and indefinitely repeated interactions.

No atomicity, synchronization, rollback, or transactional guarantee is established. A fault or non-returning dependency can leave earlier mutations intact.

No explicit allocation or release operation is identifiable. Dependency allocation, release, retention, and ownership transfer remain **documented_only**. No dependency is assumed to preserve globals, pointed-to memory, or storage lifetime. Passing an address alone establishes neither ownership transfer nor permission to release it.

## Dependencies

| Opaque ID | Established interaction | Unresolved contract |
|---|---|---|
| F-unknown-01 | Entry-relative indirect invocation with two equal left-12-bit arguments. | Actual identity, additional inputs, effects, errors, and return behavior. |
| F-unknown-02 | Remaining unresolved call-site collection; consumes shifted values, addresses, zeros, retained values, and split results. | Individual identities, signatures, secondary outputs, preservation, errors, and ownership. |

F-unknown-02 is a documentation grouping, not an assertion that every call site invokes one function. Empty displayed argument lists do not establish argument-free interfaces. Missing producer signatures do not establish initialized or valid secondary address results.

## Acceptance examples

All examples are conditional static consequences, not runtime observations. Execution must reach the relevant operations, and required accesses, arithmetic interpretations, and dependencies must be supported.

1. **Entry order:** With first input 3, address 6 receives the incoming byte before F-unknown-01 receives two arguments of 12,288.

2. **Untaken checkpoint:** With checkpoint result 1, the checkpoint global is read and the incoming byte is written at address 8 before the mask test rejects the additional-call branch. Skipping either access because the branch is untaken changes behavior.

3. **Checkpoint retention:** If the checkpoint global is captured as 7 and later becomes 9, the taken branch still passes 28 at the saved-value call. Four calls intervene between the branch’s initial zero-argument invocation and this saved-value invocation.

4. **Mask boundary:** Unsigned results 0, 1,073,741,824, 2,147,483,648, and 3,221,225,472 select the additional-call branch. Each still requires the preceding global read and byte store. Under 32-bit wrapping address arithmetic, their left-three-bit store addresses are all zero.

5. **Halfword values:** For P equal to 2, the truncated left-15-bit value is zero and the truncated left-seven-bit value is 256. With fourth input 4,660, address 256 receives four writes of 4,660 followed by four zero writes; the alternating writes at address 128 remain required.

6. **Saved auxiliary value:** A capture of 3 supplies the later left-five-bit word value 96, even if storage changes to 4 during intervening calls. Subsequent explicit reloads must nevertheless access storage afresh.

7. **Selector refresh:** If the two later selector-global reads yield 40 and 50, their byte destinations are 57 and 67. Reusing the earlier selector changes behavior.

8. **Address-68 refresh:** If intervening dependencies change the word at address 68, each subsequent explicit read uses the then-current word rather than the first value.

9. **Terminal selection:** Successive cycle reads of 7 and 9 from address 1 select byte writes at 24 and 26. Neither selection entails reading those destinations. After the first iteration, the cycle’s right-22-bit value source is zero.

10. **Partial execution:** An unsupported early access has no established recovery code. If every reached operation instead completes through the terminal cycle, no ordinary return follows.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and accuracy of the represented entry interface.
- Origins of the unresolved incoming byte and control-transfer state.
- Dependency identities, calling conventions, additional inputs, secondary outputs, and effects.
- Signed-overflow, signed-shift, and numerical address-conversion semantics.
- Incompletely declared global widths, overlap, and alias relationships.
- Endianness, alignment, memory-map validity, and access-triggered effects.
- Ownership, lifetime, allocation, release, and dependency error handling.
- Behavior outside the supplied representation and whether the terminal cycle reflects intended execution.

These limitations do not justify removing explicit accesses, replacing saved values with reloads, caching fresh reads across calls, coalescing repeated stores, guarding the checkpoint store with the later mask test, or introducing a return.

## Evidence

The evidence is the supplied static representation. Prior prose, reviewer feedback, comments, and diagnostic annotations are not independent proof.

Established observations include the checkpoint-global capture followed by an unconditional byte store and only then the mask test; saved-value consumption on the taken branch; explicit access widths; separate global references; repeated halfword writes; split-result consumption; displacement-specific access kinds; fresh address-68 reads; and the unconditional terminal cycle.

Application-level intent remains inferred. Unresolved machine, memory, and dependency contracts remain **documented_only**.

No implementation access, dependency inspection, runtime tests, or dynamic traces were available. Acceptance examples express conditional arithmetic and ordering consequences, not observed execution.
