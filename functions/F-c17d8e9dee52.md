<!-- Trusted provenance: F-c17d8e9dee52; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c17d8e9dee52

## Purpose

F-c17d8e9dee52 performs an ordered sequence of indirect calls, shared-state accesses, and address-derived memory writes, then enters an unconditional repeating call-and-write cycle. The supplied representation contains no normal return path.

Its established behavior concerns memory access and dependency invocation. It does not establish a particular device, protocol, object model, or application role.

**Inferred intent:** the finite prefix resembles initialization followed by persistent processing. That interpretation does not justify assigning semantic meanings to the accessed fields or indirect dependencies.

**Evidence boundary:** this contract describes static evidence in the supplied representation. Missing declarations, incomplete calling-convention information, overlapping storage annotations, and removed-region warnings limit a complete executable interpretation. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use is visible. |
| Second argument | 32 bits | No explicit use is visible. |
| Third argument | 32-bit address, presented as a pointer to a signed 16-bit quantity | Direct write destination and numeric input to address and payload calculations. |
| Fourth argument | 16 bits | Repeated payload in the initial stores. |

The third argument is not established to identify an ordinary array. Its numeric address is multiplied to obtain other byte addresses; these are not conventional element offsets from the original pointer. Its initial pointed-to value is not visibly read.

Additional entry state supplies a 32-bit value, a signed 16-bit value, and control-address material for the first indirect call. Shared storage supplies further inputs. The four explicit arguments therefore do not define a complete executable ABI.

### Outputs and completion

There is no explicit scalar result. Outputs consist of memory side effects and dependency invocations.

If the final cycle is reached, all accesses remain permitted, and every dependency returns, execution repeats indefinitely. There is no visible cancellation check, completion indication, or normal return.

### Widths and notation

This contract uses descriptive labels, not implementation identifiers:

- **P:** numeric third-argument address.
- **V:** fourth argument’s 16-bit pattern.
- **S:** low 16 bits of the additional signed entry value shifted left by five.
- **T:** low 16 bits of P shifted left by seven.
- **Clearing base:** shared value evaluated before the early clearing stores.
- **Shared address input:** shared scalar read at three distinct points during the byte-and-field phase.
- **Scratch word:** separately cleared shared storage with three subsequent value snapshots.
- **Control word:** shared storage repeatedly assigned zero.
- **Publication word:** shared destination for a result shifted right by 18.

Direct accesses have represented widths of 8, 16, or 32 bits. Some dependency results are represented as 64 bits and split into low and high 32-bit portions.

Address arithmetic uses represented 32-bit quantities. Narrow stores retain the corresponding low bits. Unsigned right shifts are logical. Exact signed-overflow and signed-left-shift execution semantics are **documented_only**, not established as portable arithmetic.

Byte order, alignment requirements, and the declared storage width and signedness of the shared address input are **documented_only**. Its captured uses are represented as 32-bit numeric address material.

## Behavior

### Ordering and aliasing

The finite prefix is sequential in the supplied representation. Calls, fresh reads, retained snapshots, and repeated stores are distinct parts of the contract.

Dependencies may modify shared storage or address-bearing memory. Derived writes may themselves alias shared storage. Consequently:

- An earlier clear does not determine a later read.
- A retained snapshot remains distinct from a fresh read.
- Equal destinations do not make repeated stores dispensable.
- Final memory contents alone do not describe the access trace.
- A fault or non-returning dependency can prevent the remaining suffix.

These requirements preserve visible evaluations without assuming volatile storage or asynchronous modification.

### Initial calls and argument-derived stores

Four indirect calls precede the first direct stores, arranged as two argument-bearing calls each followed by a call with no explicit arguments.

The first argument-bearing call receives twice P and the additional 32-bit entry value shifted left by four. The second receives twice P in both explicit positions. No captured result from these calls controls the initial stores.

The initial 16-bit write groups, in order, are:

| Group | Ordered writes |
|---|---|
| First pair | V at twice P; S at P. |
| Second pair | V at 128 times P; S at 64 times P. |
| Next three pairs | V at 128 times P; T at 64 times P, repeated three times. |
| Final four pairs | Zero at 128 times P; T at 64 times P, repeated four times. |

No dependency intervenes within this store sequence. Destinations may alias, including when P is zero.

### Early shared-base clearing and calls

Before the first clearing store, the clearing base is evaluated three times, in this order:

1. A value is captured for the four later large-scale destinations.
2. Another evaluation supplies the destination scaled by 32.
3. Another evaluation supplies the destination scaled by 64.

The six 16-bit zero stores then target, in order:

- 64 times the third evaluation;
- 32 times the second evaluation;
- 1,048,576 times the first, retained evaluation;
- 524,288 times that retained evaluation;
- 1,048,576 times that retained evaluation again;
- 524,288 times that retained evaluation again.

No dependency call separates these three evaluations. If the storage remains unchanged and has ordinary repeatable read semantics, their values coincide. The representation nevertheless does not consist of one evaluation reused for all six destinations.

The control word is cleared. Subsequent call groups use explicit zeros and captured results. One captured 32-bit result is forwarded both unchanged and shifted left by eight. Other results occupy selected argument positions while remaining positions are zero. Further control-word clears occur at later boundaries; they do not establish preservation between boundaries.

### Result-derived 16-bit updates

An extended call-and-write phase uses represented 64-bit results, forwards their low and high halves separately, and derives addresses from high halves shifted left by 16.

Recurring 16-bit update relationships include:

- A destination at twice a derived address.
- A destination at the address plus its low 24 bits shifted right by 14.
- A direct destination at the derived address.
- A destination at 256 times the address.
- A destination at 256 times the address plus a captured dependency result.

The 24-bit mask is material: shifting the complete address right by 14 is not equivalent.

Payloads include zero, narrowed address shifts, and patterns retained from earlier update groups. Some patterns survive dependency calls before being stored. Argument transformations also include shifts by 2, 16, 18, 19, 21, 25, and 28.

Under a 32-bit bit-vector interpretation, an address formed by shifting left by 16 has its low 16 bits clear. Its further left shifts by eight or ten therefore narrow to zero in a 16-bit store. This does not imply that the full address is zero.

The phase finishes with additional paired updates, repeated zero stores at large scaled addresses, and another control-word clear.

### Literal zero-address and returned-address clearing

A later group contains twelve distinct 16-bit zero stores whose destinations evaluate to numeric address zero. There is no visible null-address guard.

A subsequent primary dependency result supplies an address for two zero stores: first at twice that address, then directly at it.

Four further call groups supply addresses through additional result channels. The first three each perform two repetitions of the same two-store clearing pair; the fourth performs one pair. The ABI interpretation of these additional channels is **documented_only**.

### Byte selection and field layout relationships

The next phase interleaves calls, unsigned byte reads, byte writes, and 32-bit field accesses.

A frequent relationship reads a selector byte at a derived address plus one, then writes one byte at numeric address selector-plus-17. That destination lies between 17 and 272 inclusive. It is not established to be an element of an object array.

Payloads include zero, low bytes of 32-bit reads, and narrowed shifted values. A payload-producing 32-bit read must not be reduced to an 8-bit read merely because only its low byte is stored.

Other relationships include:

- 32-bit fields at derived bases plus 20, with differing base scales.
- Direct byte writes at offsets 17 and 1, in that order, in paired updates.
- A direct byte write at offset 28.
- A direct byte field assigned 8 and later 5, with calls between assignments.
- Region word reads at offsets zero and four.
- A dependency receiving an address 12 bytes into a region.

These establish widths and relative offsets, not a complete record size, ownership model, or field meaning.

### Three reads of the shared address input

The shared address input is evaluated at three separate points. Earlier captures must not replace later evaluations.

**First capture.** After a dependency group has produced a result, the shared address input is captured as a 32-bit base. A zero byte is written at that base plus 17.

Five calls follow before another selector-directed payload write. Later calls receive the retained base, including its left shift by two. After those calls, a selector is freshly read at twice the retained base plus one and used for another zero byte write. These uses depend on the first snapshot, not a reread of shared storage.

**Second evaluation.** Much later, after the scratch word’s second snapshot and five further calls, the shared address input is freshly evaluated as the destination base for a byte write at base-plus-17. The payload is the low byte of that separately retained scratch snapshot.

This is a direct shared-base destination, not a selector-byte lookup.

**Third capture.** Nine indirect calls after that byte write, the shared address input is freshly captured again. A byte is written at this third base plus 17, using the retained scratch snapshot shifted logically right by 22 and narrowed to eight bits.

Five further calls occur before a 32-bit read at 64 times this retained third base. The base is not reread for that scaled access. The word obtained there is subsequently stored into a result-related field at four times its own value plus 20.

Unknown dependencies and intervening stores may alter shared storage between all three evaluations.

### Scratch-word clears and three later snapshots

The scratch word is assigned zero early in the byte-and-field phase. Its three later reads have different lifetimes and uses.

**First snapshot.** After a result-derived 32-bit field update, the scratch word is captured. Seven indirect calls intervene before this retained value, shifted left by five, is written to a 32-bit field at four times a newly returned value plus 20.

Neither intervening dependencies nor later changes to the scratch word replace this retained payload.

**Second snapshot.** Much later, the scratch word is cleared again. Five calls follow, then a 32-bit zero is stored at four times a returned value plus 20. Only after that derived store is the scratch word read again.

This ordering matters even without dependency interference: the derived zero store may alias the scratch word.

The second snapshot survives subsequent calls. It supplies:

- The low-byte payload for the second shared-address-input destination.
- A call argument shifted left by two.
- A later call argument shifted logically right by six.
- The payload shifted logically right by 22 for the third shared-address-input destination.

Its value is not established to be zero merely because of the preceding clear.

**Third snapshot.** After the scaled word read through the third shared-address-input capture and the ensuing result-related field store, the scratch word is freshly read. Its value multiplied by 33,554,432 supplies a destination base.

That scaled base is retained across five calls. A 32-bit copy of the previously read word is then stored at retained-base-plus-20. The destination is not recomputed from a later scratch-word read.

### Fixed and computed low-address word reads

Numeric address 68 is read as a 32-bit word at three separate points:

| Read | Ordering and use |
|---|---|
| First fixed read | After the direct byte field is assigned 8; supplies an argument to the following dependency. |
| Second fixed read | After intervening dependencies and assignment of 5 to that byte field; supplies an argument to another dependency. |
| Third fixed read | Much later; supplies a 32-bit store at eight times a newly returned value plus 20. |

The first two reads are separated by five indirect calls. The third is not a reuse of either captured call argument.

A subsequent read is computed, not necessarily fixed. From the result used for the third fixed-read destination, the function retains the value obtained by masking to 30 bits and shifting logically right by 20. After five further calls, it freshly reads a 32-bit word at that retained value plus 68 and copies the word into another result-derived field.

The retained offset ranges from zero through 1,023. Thus the computed source ranges from address 68 through 1,091. Equality with address 68 when the offset is zero does not collapse the separate read boundary. Alignment remains a precondition of the execution environment.

### Publication, final setup, and repetition

Near the end, a captured unsigned 32-bit result is shifted right by 18 and assigned to the publication word. The published value ranges from zero through 16,383 and is forwarded to calls. Its subsequent right shift by 19 is zero.

Further setup includes result-derived 32-bit field stores, explicit zero field stores, and a field destination supplied through an additional result channel.

For final-loop setup, a dependency result is shifted left by two. A selector byte is freshly read from numeric address one, and the low byte of the shifted result is stored at selector-plus-17. The full shifted result is retained as the initial payload state.

Each iteration contains five indirect calls, a fresh selector read and byte write, then five more indirect calls.

- The first call receives the current shifted result and the previously captured selector shifted left by 18.
- The selector read again uses address one.
- The byte payload is the retained payload state shifted logically right by 22 and narrowed.
- The last captured result is shifted left by two for the next iteration.
- The retained payload state becomes zero after the first iteration.

Consequently, the first in-loop payload may be nonzero; every later in-loop payload is zero. Calls and selector rereads continue. Neither selector values nor captured results control termination.

## Side effects

Direct effects include 8-bit, 16-bit, and 32-bit memory writes, shared-state clears and publication, and indirect dependency invocations.

The representation does not establish whether destinations are ordinary memory, mapped devices, or another externally observable storage class. Repeated accesses therefore remain distinct in this contract.

No direct allocation, release, ownership transfer, or reference-count operation is established. Dependencies may retain, invalidate, allocate, or release memory; their effects are unknown.

There is no visible validation, rollback, error result, recovery path, or exception translation. Reached execution requires callable targets, valid additional entry state, permitted accesses, and usable dependency-provided addresses. A failure can leave any completed prefix of effects applied. Atomicity, reentrancy, and concurrency guarantees are not established.

## Dependencies

F-c17d8e9dee52 is the only assigned opaque function ID in the supplied map. Every visible dependency invocation is indirect, and no target IDs are supplied. Their identities remain **documented_only**; no target identity or alias is invented.

Visible call forms have zero through four explicit arguments. Captured outputs include 32-bit values, represented 64-bit values, and additional result channels.

Similar call forms do not establish identical targets. Different argument counts do not establish distinct targets. Calling conventions, memory ownership, shared-state preservation, and failure behavior remain unresolved.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial order:** With valid entry state and returning dependencies, V is stored at twice P before S is stored at P. A null P does not introduce a supported early return.

2. **Repeated stores:** The three V/T pairs and four zero/T pairs remain separate accesses even when their destinations coincide.

3. **Clearing-base evaluations:** If all three evaluations yield B, destinations are 64B, 32B, then the four retained large-scale destinations. This equality does not establish that only one evaluation occurred.

4. **Fresh shared bases:** If dependencies change the shared address input between its first and second reads, the second direct byte destination uses the later value. The scaled word read after the third capture still uses that retained third value.

5. **Retained scratch payload:** If the first scratch snapshot is 3 and a dependency later changes shared storage, its ensuing shifted field payload remains 96.

6. **Post-clear aliasing:** If the derived zero store following the later scratch clear aliases the scratch word, the second snapshot observes storage after that store, not an earlier capture.

7. **Separate low-address reads:** If a dependency changes the word at address 68 between the first two reads, the two calls receive their respective read values. A later computed offset of 5 causes a fresh word read at address 73.

8. **Selector range:** A selector byte of 255 directs its associated byte store to address 272.

9. **Publication and repetition:** An all-ones publication input produces 16,383. An initial retained loop payload of hexadecimal 00400000 produces first in-loop payload 1, then zero thereafter. Returning dependencies and permitted accesses do not produce normal completion.

## Uncertainties

The following remain **documented_only**:

- Complete entry ABI and additional result-channel semantics.
- Exact signed arithmetic, address wrapping, byte order, and alignment behavior.
- Missing shared declarations and overlapping-storage relationships.
- Whether suspicious low-address accesses reflect executable behavior or representation limitations.
- Removed-region behavior and completeness of the supplied path.
- Dependency identity, preservation guarantees, ownership, and error behavior.
- External mechanisms capable of interrupting execution.

Initialization intent is inferred. The distinct evaluations, retained snapshots, explicit access widths, and unconditional final repetition are established within the supplied representation.

## Evidence

Evidence consists solely of the supplied static representation: explicit access widths, arithmetic relationships, call boundaries, repeated stores, shared reads and clears, result forwarding, and the unconditional final cycle.

The three early clearing-base evaluations, three shared-address-input reads, three scratch snapshots, and separate fixed and computed word reads are distinguished by their visible ordering and consumers.

Warnings concerning removed regions and overlapping storage limit interpretation; they are not independent behavioral requirements. No external implementation access, dependency resolution, runtime execution, or tests have been performed.
