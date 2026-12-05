<!-- Trusted provenance: F-8fc8daa7c5a3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8fc8daa7c5a3

## Purpose

F-8fc8daa7c5a3 performs an ordered sequence of indirect calls and memory accesses, followed by an unconditional repetition. The supplied static representation contains no normal return.

**Established static evidence:** Direct accesses include 8-bit, 16-bit, and 32-bit reads or writes. Destinations depend on an input address, additional incoming machine state, globals, dependency results, and values read from memory. Repeated global observations and repeated writes remain distinct events.

**Inferred intent:** The sequence resembles low-level configuration or initialization. No device model, reset protocol, object model, or public initialization API is established.

This contract describes the supplied representation. Its unusual calling interface, secondary machine outputs, and address calculations limit conclusions about executable behavior.

## Interface

### Explicit inputs

| Position | Represented width and role | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the displayed body. |
| Second | Opaque 32-bit value | No explicit use in the displayed body. |
| Third | Address represented as a pointer to signed 16-bit storage | Supplies numeric address calculations, call arguments, and a direct 16-bit write destination. |
| Fourth | Opaque 16-bit pattern | Supplies repeated initial halfword writes. |

The third input is not established to denote an array. Multiplying its numeric address by 2, 64, or 128 is not equivalent to accessing ordinary fixed offsets from that address.

No length, capacity, ownership indicator, or validity flag is supplied.

### Additional incoming state

The body also consumes:

- An incoming 32-bit value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for early halfword writes.
- An incoming control-address value used to construct the first indirect target.

The four explicit inputs therefore do not define a self-contained callable interface.

### Outputs, ownership, and prerequisites

There is no declared result, status output, or normal return. Observable outputs are calls, memory accesses, and global assignments.

Uninterrupted execution requires executable call targets, suitable calling conventions, accessible computed addresses, supported alignment, and meaningful incoming machine state. These are prerequisites, not checks performed by this function. Address zero is explicitly targeted later.

No direct allocation or release is shown. Input ownership, dependency ownership transfers, and dependency allocation or release remain **documented_only**.

## Behavior

### Widths and specification notation

The following are specification labels, not source identifiers:

- **P:** numeric third-input address.
- **V:** fourth input’s 16-bit pattern.
- **S:** additional incoming signed 16-bit value.
- **Clearing global:** the explicitly 32-bit global supplying the early clearing addresses.
- **Reset-clear region:** storage repeatedly assigned zero.
- **Reset-selector global:** separately observed storage supplying three direct byte destinations.
- **Auxiliary global:** separately cleared and reread storage.
- **Supervisor region:** storage assigned a right-shifted dependency result.

These labels do not establish disjoint storage. Global widths and overlap relationships not supplied by declarations remain unresolved.

Address and integer intermediates are represented as 32-bit quantities. Some results are represented as 64-bit aggregates whose low and high 32-bit portions are separately consumed.

Byte stores retain eight payload bits; halfword stores retain 16. Unsigned right shifts are zero-filling. Left shifts and multiplications involving signed intermediates do not establish portable overflow semantics. Any low-bit or wrapping interpretation below is conditional on the underlying machine operations.

### Entry calls and initial halfword trace

Four indirect calls occur before the first displayed write:

1. A call receives twice P and the additional incoming 32-bit value shifted left by four.
2. A call has no displayed arguments.
3. A call receives twice P in both displayed argument positions.
4. A call has no displayed arguments.

The subsequent 16-bit writes have this order:

| Writes | Destination | Payload |
|---|---|---|
| 1 | Twice P | V |
| 2 | P | S shifted left by five, narrowed to 16 bits |
| 3 | 128 times P | V |
| 4 | 64 times P | S shifted left by five, narrowed to 16 bits |
| 5–10 | Three alternating pairs: 128 times P, then 64 times P | V, then P shifted left by seven and narrowed |
| 11–18 | Four alternating pairs: 128 times P, then 64 times P | Zero, then the same narrowed address-derived pattern |

No displayed read of the original contents at P supplies these payloads. Repetition is observable where aliases, external storage, or access faults matter; matching final memory alone is insufficient.

### Three global reads followed by six clears

The clearing global is read **three times before the clearing writes**, in this order:

1. The first observed 32-bit value is retained for the last four writes.
2. The second observed value determines the second write’s destination.
3. The third observed value determines the first write’s destination.

Calling those observations **A**, **B**, and **C**, respectively, the halfword-zero destinations are:

1. 64 times C.
2. 32 times B.
3. 1,048,576 times A.
4. 524,288 times A.
5. 1,048,576 times A again.
6. 524,288 times A again.

There is no displayed dependency call between these reads or writes. Nevertheless, the representation contains three observations, not one shared snapshot. It does not establish why they would agree or differ.

The reset-clear region is then assigned zero.

### Call-mediated setup and derived halfword destinations

Setup calls initially receive explicit zero arguments. Later calls consume preceding results, including a result shifted left by eight and results duplicated across argument positions. Distinct zero assignments to the reset-clear region separate parts of this setup.

The following configuration region repeatedly consumes two-part results and constructs address bases by shifting a result portion left by 16. Halfword destinations include:

- Twice a base.
- The base itself.
- A base plus its low 24 bits shifted right by 14.
- 256 times a base.
- 256 times a base plus another dependency result.

The mask in the adjusted address is 0x00ffffff. It is an address transformation, not a bounds check.

Payloads include zero, narrowed shifted bases, retained halfword patterns, and narrowed dependency results. Some groups retain a payload from an earlier group across further calls.

Under a 32-bit low-bit interpretation, a base formed by a left shift of 16 has its low 16 bits clear. Several further shifted halfword payloads therefore become zero. This does not remove their ordered writes or establish that their addresses are valid.

The region finishes with masked and right-shifted address forms, repeated halfword writes, and another reset-clear assignment.

### Zero-address writes and dependency-provided pointers

After further calls, explicitly zero-valued bases produce **12 consecutive halfword-zero writes at numeric address zero**, with no displayed call between those writes. The different address expressions all evaluate to zero on this path.

No null-address guard, graceful rejection, or recovery is shown. The reset-clear region is assigned zero afterward if execution continues.

Later, an ordinary represented call result supplies a halfword base: zero is written first at twice that address, then at the address itself.

Four additional sequences consume secondary machine-result addresses:

- Each of the first three sequences writes two pairs: zero at twice the address, then zero at the address.
- The fourth writes one such pair.

Their provenance is unresolved. An ordinary single-result dependency interface cannot be substituted without additional evidence.

Across the displayed straight-line body, the reset-clear region receives five distinct zero assignments. Their storage width is not established by the supplied declaration context.

### Byte-selected accesses and word-state updates

A recurring pattern reads an unsigned byte from a computed source address and writes a byte at the observed selector plus 0x11. These selected destinations range from 0x11 through 0x110 inclusive.

Selector sources include retained or dependency-derived addresses multiplied by various scales, often followed by an offset of one. A retained selector can also become an input to a later selector-source calculation. Repeated reads of the same numeric source remain separate observations.

Payloads include zero, narrowed shifted results, low bytes of 32-bit reads, and narrowed values after unsigned right shifts by 22.

Other byte writes use direct computed bases, not byte-selected addresses. These include paired writes at offsets 0x11 and one, a write at offset 0x1c, and successive values eight and five at a retained base plus 0x11.

Word writes frequently use offset 0x14, but their address scales differ: examples include 4, 8, 16, 512, and 4096. The shared offset does not establish one structure layout.

Some groups read words at offsets zero and four from a derived base and pass the address at offset 12 to dependencies. These accesses establish individual offsets, not a complete object size or ownership contract.

### Three direct reset-selector observations

The reset-selector global is distinct as a described access role from the reset-clear assignments. Its three reads occur at separate points:

| Observation | Direct byte effect | Retention and subsequent use |
|---|---|---|
| First | Zero at the observed value plus 0x11 | The observed value also feeds subsequent call arguments and, after calls, a byte-selector read at twice that retained value plus one. |
| Second | Low byte of a retained auxiliary-global observation at the freshly observed value plus 0x11 | This is a fresh destination observation, not reuse of the first. |
| Third | Low byte of that retained auxiliary observation shifted right by 22, at the newly observed value plus 0x11 | The third observed selector-global value survives five subsequent calls in the representation and supplies a word-read address equal to 64 times that value. |

All three byte destinations are **global-derived direct addresses**. There is no intervening unsigned-byte dereference selecting those destinations, and they are not restricted to 0x11–0x110.

Retention of the third observed value does not imply preservation of the global or of memory at 64 times that value. The later word read observes that memory after the intervening calls.

The word obtained there is subsequently written at four times its own numeric value plus 0x14.

### Auxiliary-global access chronology

The auxiliary global has the following meaningful chronology:

1. **Initial zero assignment.** This occurs after the secondary-result halfword sequences and before the large byte/word region.
2. **First later read.** After many calls and accesses, its value is captured following a word-state write. Further calls occur before the captured value, shifted left by five, becomes a word-store payload at a dependency-derived destination plus 0x14.
3. **Second zero assignment.** Much later, after additional word and byte activity, the global is explicitly cleared again.
4. **Fresh read after calls and a word write.** Five calls follow that clear, then a word zero is written at four times a dependency result plus 0x14. Only afterward is the auxiliary global read again. This second observation is retained across further calls and supplies the payloads for the second and third direct reset-selector byte writes.
5. **Another fresh read.** After the third reset-selector observation, five calls, the word read at 64 times that retained selector value, and its ensuing word write, the auxiliary global is read again. This third observation constructs an address scaled by **33,554,432**. Following five more calls, a word is written at that retained scaled address plus 0x14.

The final word payload is the previously obtained word from the reset-selector-derived address. The address-forming auxiliary observation is retained across the calls.

Neither clear proves that a later read returns zero. Dependencies and aliasing writes may intervene; the separate observations must not be conflated.

### Fixed address 0x44 and a later offset-0x44 read

There are **three separate 32-bit reads at fixed numeric address 0x44**:

1. After writing byte value eight at a retained base plus 0x11, the first read supplies the second argument of a displayed three-argument call.
2. After intervening dependencies and a byte write of five at that same retained destination, a fresh read supplies the second argument of a later two-argument call.
3. Much later, after further dependencies and memory activity, a fresh read supplies a word-store payload at eight times a dependency result plus 0x14.

No equality between these observations is established.

A subsequent word read uses a **computed address plus 0x44**, not necessarily fixed address 0x44. Its computed component is a retained dependency result masked with 0x3fffffff and shifted unsigned right by 20. That component ranges from zero through 1,023.

After intervening calls, the word observed at this computed address is copied to another dependency-derived destination plus 0x14. Even when the computed component happens to be zero, this remains a later, distinct observation.

### Final preparation and repetition

An unsigned 32-bit dependency result shifted right by 18 is assigned to the supervisor region. The assigned value lies between zero and 16,383. A separate later result is similarly narrowed without another displayed supervisor assignment.

Right shifts by 19 of those retained narrowed values produce zero. This constrains the corresponding call arguments, not subsequent contents of the supervisor region.

Final preparation includes additional selected byte clears, word writes using a secondary machine output, and result-derived word-state copies.

Immediately before the repetition:

- A retained selector-source index is zero.
- A byte is read at numeric address one.
- A dependency result shifted left by two supplies an initial carried value.
- Its low byte is written at the observed selector plus 0x11.

Each iteration then:

- Performs five indirect calls; the first receives the current result-derived argument and the retained selector shifted left by 18.
- Rereads the selector at address one.
- Writes the low byte of the carried value shifted unsigned right by 22 at selector plus 0x11.
- Performs five more indirect calls.
- Derives the next iteration’s first argument from the final result shifted left by two.
- Sets the carried payload value to zero.

Thus, the first in-loop byte payload depends on the initial carried value. Later in-loop payloads are zero, but selector reads continue. No exit, cancellation check, or normal return is displayed.

## Side effects

Direct effects include ordered halfword writes, byte-selector reads and writes, direct byte writes, computed word reads and writes, repeated global clears, and the supervisor assignment.

Dependencies may introduce additional effects. Nothing establishes that they preserve globals, preserve addressed memory, retain ownership, return successfully, or return at all.

No transaction, rollback, synchronization, or reentrancy protection is shown. A fault or non-return after earlier effects need not undo them. No explicit error status or recoverable-error path is established.

## Dependencies

**Dependency identities: documented_only.** The supplied identity map establishes F-8fc8daa7c5a3 only; it supplies no verified opaque IDs for the indirect callees. No additional dependency identities are invented.

Established interactions include:

- A first target derived from incoming control-address state.
- Later targets formed from numeric control addresses and offsets.
- Zero through four displayed arguments.
- Ordinary 32-bit results, represented two-part results, and secondary machine outputs.
- Results consumed as payloads, address components, and addresses.

A call with no displayed arguments does not prove the actual ABI consumes no additional state. Similar call shapes do not prove identical targets. Dependency semantics, errors, ownership, mutation, and termination remain unresolved.

## Acceptance examples

These are conditional static examples, not executed tests.

### Initial writes

Assume P is 0x1000, V is 0xabcd, S is three, calls return, and accesses are permitted. The trace begins:

- 0xabcd at 0x2000.
- 0x0060 at 0x1000.
- 0xabcd at 0x80000.
- 0x0060 at 0x40000.

Under low-bit narrowing, the later address-derived halfword payload is zero. All repeated writes remain required observations.

### Independent clearing-global observations

If the three reads observe one, two, and three, respectively, the six halfword-zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Substituting one shared value is inconsistent with that conditional trace.

### Direct versus selected destination

An unsigned-byte selector of 0xfe selects address 0x10f.

By contrast, a reset-selector-global observation of 0x2000 supplies direct destination 0x2011. If this is the third observation, its retained word-read address is 0x80000 after the intervening calls, even if the global itself changes.

### Fresh global and fixed-location reads

If a dependency changes the auxiliary global after its second clear but before the next read, the retained payload comes from the new observation, not the earlier zero.

If the first two fixed-address 0x44 reads observe different words, their respective calls receive those different words. The later copy uses the third fixed-location observation; the subsequent computed-address read is independent again.

### Faults and endless execution

If address zero is inaccessible, the first explicit zero-address halfword write may fault. Completion of all 12 writes or graceful rejection is not promised.

If the final repetition is reached and every dependency returns, it continues indefinitely. The first in-loop payload is initial-value-derived; later payloads are zero. Changes to the byte at address one can change later destinations.

## Uncertainties

The following remain **documented_only**:

- Actual entry ABI and completeness of explicit inputs.
- Fidelity of represented indirect control flow and secondary outputs.
- Signed-overflow, address-wrap, alignment, and endianness behavior.
- Unspecified global access widths and storage overlap.
- Whether addresses denote ordinary memory, external storage, aliases, or invalid locations.
- Dependency identity, mutation, ownership, error, and non-return behavior.
- Executable significance of material absent from the supplied representation.

No safe wrapper contract, device interpretation, or recoverable failure policy is established.

## Evidence

This contract uses the supplied static representation as evidence for access widths, expression dependencies, observation boundaries, write ordering, call arguments, retained values, and unconditional repetition.

Embedded comments, diagnostic annotations, prior prose, and review feedback are not independent proof of behavior. Configuration intent and field-like layouts remain interpretations.

**No runtime tests have been performed.**
