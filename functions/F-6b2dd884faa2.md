<!-- Trusted provenance: F-6b2dd884faa2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6b2dd884faa2

## Purpose

F-6b2dd884faa2 performs an extended sequence of indirect calls, then an ordered series of mixed-width memory accesses, and finally an unresolved indirect control transfer. It exposes no explicit parameters or result.

No application-level purpose is established. The evidence does not justify calling this an initializer, allocator, serializer, renderer, or container operation. Self-references, repeated offsets, and scaled addresses suggest structured state manipulation, but that is **inferred intent**, not a required interpretation.

This contract distinguishes:

- **Established static evidence:** interface details, data relationships, access widths, and ordering supported by the supplied representation.
- **Inferred intent:** possible interpretations without sufficient behavioral support.
- **documented_only:** unresolved properties that are not acceptance requirements.

Successful completion, valid addresses, and the accuracy of the represented control flow are not established. No runtime tests have been performed.

## Interface

### Explicit and implicit inputs

The represented interface has zero explicit arguments and no explicit return value. There is no identified caller-provided buffer, capacity, ownership token, or error-output location.

Effective inputs nevertheless include:

- Incoming control-context state used to derive the first indirect destination.
- Results and additional machine-result state from indirect calls.
- Existing memory contents read during the mutation phase.
- A global pointer-like word captured late in that phase.
- The unresolved terminal destination.

Some captured results survive many intervening calls. They are distinct from later memory reads, which must reflect preceding overlapping writes under the applicable memory model.

The representation shows a return after the terminal transfer. Whether that transfer returns, and whether the displayed return is reachable, remain **documented_only**.

### Widths and layout

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Paired result | 64 bits |
| Integer operands used for address formation | 32 bits |

Byte and halfword stores retain the low eight and sixteen bits, respectively. Explicit unsigned byte-to-word conversions zero-extend.

A paired result can supply a low 32-bit word, a high 32-bit word, or a field extracted from the complete unsigned 64-bit quantity. This does not establish an eight-byte memory layout or byte order.

Offsets identify individual accesses, not declared records. Frequently used byte offsets include 1, 5, 9, 0x0D, 0x11, 0x15, and 0x19. Word offsets include 4, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. Offset decimal 100 is 0x64.

No object size, allocation boundary, field identity, or disjointness guarantee follows from these offsets.

### Preconditions and arithmetic

Every reached indirect destination must support execution, and every reached memory access must be supported by the environment for execution to continue. No explicit null, range, alignment, capacity, or ownership checks are shown.

Literal low-address accesses are part of the representation. Their validity cannot be judged using ordinary hosted-process assumptions alone.

Unsigned masks and logical right shifts establish bit-field operations. Signed 32-bit additions, multiplications, and left shifts also occur. Portable signed-overflow behavior, negative left shifts, and out-of-range address arithmetic are **documented_only**. Modular arithmetic is not an unconditional contract.

Sequential shifts may lose bits before later operations. Wider intermediate arithmetic is acceptable only where it preserves the represented observable values.

## Behavior

### Execution and observation

The represented order consists of:

1. An indirect-call phase.
2. A direct-memory phase.
3. A terminal indirect transfer.

No explicit data-dependent branch, retry loop, early-return path, or recovery path is shown. Continuation still depends on each reached call and access completing.

This contract preserves represented access events and their ordering. It does not claim that every ordinary-memory access necessarily appears as a separate physical transaction. Where aliases, device memory, faults, callbacks, or external observers distinguish events, repeated accesses and intermediate overwrites cannot be discarded.

### Indirect-call phase

The first destination is incoming control-context state plus 0xFFE. Later destinations predominantly use embedded continuation-like values plus the same displacement. Neither proximity nor a common displacement establishes common callee behavior.

Calls display between zero and four argument words. A call with no displayed arguments does not establish that all incoming argument registers are zero or irrelevant.

Supported argument relationships include:

- A primary result shifted left eight bits.
- Separately supplied low and high words of paired results.
- A shifted low word together with an unchanged or shifted high word.
- Explicit zero arguments.
- Reuse of earlier captured results across intervening calls.
- Arguments derived from additional machine-result state with unresolved calling-convention meaning.

Masks select fields including low 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits, and a single low bit. These are extractions, not admissibility checks.

Some right shifts apply to the complete unsigned 64-bit result. A shift by 36 followed by narrowing yields the high word logically shifted right four bits. A shift by 44 yields the upper twenty bits of the complete result. Neither operation is a shift of only the low word.

This section describes established call/result relationships, not a complete invocation-by-invocation replay schedule. Individual indirect destinations remain unresolved.

### Initial memory mutations

The direct-memory phase begins with stores derived from the final paired result and earlier captured values:

- A captured word is written at offset 0x14 from the final result’s high word.
- A call-derived base’s offset-9 byte receives the low byte of that high word.
- A word at offset 0x54 from the final result’s low word scaled by 256 receives an earlier scaled result.
- The offset-9 byte is overwritten with the low byte of another captured word.

A scaled base’s offset-0x14 word is cleared, then its offset-5 byte is read. Another derived base’s offset-0x14 word is cleared before the captured byte is stored, zero-extended, at the first base’s offset 0x34. The first base’s offset-0x14 word is then read, and the second clear is repeated.

The readback is not unconditionally zero: intervening accesses may overlap it, and the environment may have nonordinary memory semantics. Two identical byte stores follow at offset 0x15 of the doubled masked-result-derived base.

An unsigned byte read from absolute address 0x05 becomes an address base. A byte is also written at absolute address 0x01. These are literal low-address effects, not established accesses through an implicit object.

### Chained and scaled memory updates

The middle region saves a word from offset 0x54 before overwriting that location. For the later descriptions, **saved word** means this captured value, not a subsequent reload.

Other established effects include:

- Reads through offset 0x74 followed by offset-0x54 writes through the reached values.
- A self-reference at offset 0x24, repeated with a corresponding offset-9 byte store.
- Doubled, quadrupled, and eightfold-scaled forms of the saved word.
- A word store of twice the saved word at absolute address 0x54.
- A byte store at absolute address 0x15.
- Offset-5 byte reads whose unsigned values become bases for offset-0x74 word reads.
- Offset-0x64 word reads followed by updates at offset 0x14 of reached locations.
- Repeated overwrites at offsets 0x14, 0x44, and 0x54.

Offset-5 bytes are read again after intervening writes. No invariant permits replacing a later read with an earlier captured byte.

Self-references and cross-references do not establish list membership, tree structure, allocation ownership, or lifecycle transitions. In an expression containing more than one memory read, any evaluation order not explicitly established by the representation remains **documented_only**.

### Constants, global capture, and repeated writes

A later region stores 0x3A using byte, halfword, and word widths at scaled and offset destinations. These stores do not establish contiguous text.

The following descriptive terms identify later address relationships without asserting object identity:

- **Adjusted value:** four times the saved word, minus 0x96.
- **Field base:** four times the adjusted value.
- **Publication base:** the captured global pointer-like word.
- **Link base:** twice the word obtained from the late offset-0x74 read through an unsigned offset-5 byte.

At field-base offset 0x20, the successive word values are 0x20, 0x2F, a zero-extended byte freshly read from field-base offset 4, and 0x20 again. The byte read occurs after the first two stores and before the third.

**After the last offset-0x20 overwrite, the global pointer-like word is read and captured. Only afterward is 0x20 written as a word at absolute address 0x60.** Subsequent publication-base accesses use that captured pre-write value. They do not obtain a replacement value by rereading the global after the absolute-address write.

The repeated region has an exceptional first group followed by many identical four-store groups. Within each group, the order is:

- A word store at offset 0x54 of an eightfold-scaled base.
- A byte store at publication-base offset 0x19 carrying the low byte of the field base.
- A byte store at field-base offset 0x11 carrying the low byte of the publication base.
- A word store at publication-base offset 0x34 carrying the scaled base.

The first group uses eight times the saved word. Subsequent groups use eight times the adjusted value. The first word’s stored payload is four times the word used to derive the link base.

The publication base and byte payloads are captured values throughout this region, even if stores overlap their original sources. Repetitions must not be collapsed where observable. Their exact count is not enumerated here; this abbreviated contract is not an exact repeated-event replay specification.

### Final region: capture boundaries

The opening order of the final region is significant:

- A word is read from absolute address 0xA9.
- A word is read at offset 0x74 from the fourfold-scaled value used as the repeated region’s first-word payload.
- A byte is written at absolute address 0x3A, carrying the low byte of eight times the adjusted value plus 0x30.
- Only then are words read from link-base offset 0x14 and field-base offset 4, in that order.

The absolute-address byte write can affect either later word read through aliasing. Consequently, the four words must not be modeled as one snapshot taken before that write.

The absolute-0xA9 word remains captured for later uses of both its full word and its low byte. The captured link-base offset-0x14 word is also retained for a later store and the terminal transfer.

Subsequent byte stores place the captured low field-base byte at link-base offset 0x0D, 0x6C at field-base offset 8, and the captured low publication-base byte at field-base offsets 0x0D and 9. A self-reference word is stored at link-base offset 0x54 before the captured low byte of the absolute-0xA9 word is written to absolute address 0x67.

### Three separate reads of absolute address 0x67

The write to 0x67 does not make later reads equivalent to the originally captured byte.

**First read:** after the 0x67 write, the function reads the word at link-base offset 0x44. It then freshly reads the byte at absolute address 0x67 and copies that byte to absolute address 0x21.

Before the second 0x67 read, intervening effects include:

- A byte store at field-base offset 0x10 from the loaded offset-0x44 word.
- Two overwrites of publication-base offset 0x54, with a signed-right-shift-derived byte store at link-base offset 1 between them.
- A word read at field-base offset 0x40.
- A store of the previously captured field-base offset-4 word at publication-base offset 0x74.
- A word overwrite at field-base offset 0x10 using the offset-0x40 read.
- A word store of the link base at publication-base offset 0x44.

**Second read:** the byte at absolute address 0x67 is freshly read for a byte store at field-base offset 9.

Next, link-base offset 9 receives the captured low field-base byte, field-base offset 0x44 receives the captured absolute-0xA9 word, and field-base offset 0x54 is read as a word.

**Third read:** absolute address 0x67 is freshly read again for another byte store at field-base offset 9.

All three reads are distinct. Intervening writes may overlap 0x67. None may be replaced with the original low byte of the absolute-0xA9 word, the first 0x67 read, or another earlier observation without an additional equivalence assumption.

The signed right shift uses the loaded link-base offset-0x44 word and a count equal to the field base’s low eight bits. Negative-operand behavior and counts of 32 or greater remain **documented_only**; no explicit count check is shown.

### Final overwrites and transfer

The word captured from field-base offset 0x54 supplies a later destination base. The captured offset-0x74 word supplies byte payloads at that destination’s offset 0x0D and link-base offset 0x11.

Link-base offset 0x54 receives the previously captured link-base offset-0x14 word. Field-base offset 0x14 is then freshly read. Later stores overwrite field-base offset 9 and offset 0x44 with the captured destination base.

A fresh word read at link-base offset 4 supplies an address-related value. A halfword 0x65 is stored at twice that value before its offset-0x64 word is read. Subsequent effects include a byte store derived from the freshly read field-base offset-0x14 word and a word store of decimal 100.

A word is then read at offset 0x74 from the address-related value, followed by a word read at link-base offset 0x64. Final stores include an offset-9 byte update, an offset-0x54 word update through the latter read, and a word store through twice the earlier offset-0x64 result.

The terminal unresolved transfer receives four represented argument words:

1. 0x72.
2. The offset-0x64 word read through the value obtained from link-base offset 4.
3. The link-base offset-0x14 word captured just after the absolute-0x3A byte write.
4. The later offset-0x74 word read through the value obtained from link-base offset 4.

These are captured values, not arbitrary reloads after the final stores. No transfer result is visibly consumed.

## Side effects

Direct effects include absolute low-address writes, call-derived memory writes, mixed-width updates, repeated overwrites, self-references, and chained address formation.

Indirect calls may independently modify globals, memory, or machine state. Their preservation behavior must not be assumed.

No identified allocation or release operation establishes an ownership contract. Dependencies may allocate, retain, or release memory, but none of those behaviors is known. No safe borrowed lifetime, ownership transfer, cleanup obligation, or retained-reference guarantee can be assigned.

No explicit error result, diagnostic, rollback, or recovery action is shown. A fault or nonreturning dependency can occur after earlier side effects. Atomicity, synchronization, reentrancy, thread safety, and idempotence are not established.

## Dependencies

The supplied dependency mapping identifies only F-6b2dd884faa2. No opaque IDs resolve the indirect callees or terminal target. This contract assigns no invented function identities.

For each unresolved dependency, the following are **documented_only**:

- Destination identity and calling convention.
- Required implicit machine-state inputs.
- Meaning of result words and additional result state.
- Memory and global mutations.
- Allocation, retention, and release behavior.
- Error signaling and nonreturning behavior.

Whether the terminal destination is a returning call or a nonreturning transfer is unresolved.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Width preservation

A byte store carrying 0x123456AB writes 0xAB. The halfword store of 0x65 affects two bytes under ordinary byte-addressable memory semantics. Replacing it with a word store is unacceptable when adjacent bytes are observable.

### Complete-result extraction

For a paired result whose high word is 0x12345678, an unsigned whole-result shift right by 36 followed by narrowing produces 0x01234567. The low result word contributes nothing.

### Global capture before the 0x60 write

Suppose the absolute-0x60 write changes storage overlapping the global pointer-like word. Publication-base accesses must still use the word captured before that write. Reading the global afterward can select a different destination and does not preserve behavior.

### Final opening read order

Suppose absolute address 0x3A overlaps the word later read at link-base offset 0x14. That read must observe the preceding byte write under ordinary memory semantics. The earlier absolute-0xA9 and offset-0x74 captures remain their pre-write values.

The same ordering applies if 0x3A instead overlaps the later field-base offset-4 read.

### Independent 0x67 observations

Suppose the captured absolute-0xA9 word has low byte 0xAB. If intervening effects make the three 0x67 reads return 0xAB, 0xCD, and 0xEF, respectively, the copy to 0x21 carries 0xAB, and the two designated field-base offset-9 stores carry 0xCD and 0xEF. Reusing 0xAB for all three is unacceptable.

### Intermediate stores and aliases

An observer able to distinguish the offset-0x20 stores must observe 0x20, 0x2F, the freshly loaded byte widened to a word, and 0x20. Final-value equality alone is insufficient.

Different derived bases may alias. Later reads must account for preceding overlapping writes; descriptive names do not imply separate objects.

### Errors and terminal arguments

Invalid reached storage has no specified graceful rejection or rollback. If the terminal transfer is reached, its first represented argument is 0x72, with the remaining captured words described above.

## Uncertainties

The following remain **documented_only**:

- Application purpose and executable control-flow accuracy.
- Indirect destinations, calling conventions, and additional result-state meanings.
- Byte order, alignment requirements, valid address ranges, and device-memory semantics.
- Signed overflow, signed left shifts, and variable signed-right-shift behavior.
- Aliasing, allocation boundaries, ownership, and lifetimes.
- Fault behavior, dependency failures, and terminal return behavior.
- Operand-evaluation ordering not resolved by the supplied representation.

The call schedule and repeated-store count are not fully enumerated by this contract. No exact executable replacement or complete event-replay claim is made.

Character-like constants do not establish text output, encoding, formatting, or termination.

## Evidence

This contract uses the supplied static representation and the dependency mapping for F-6b2dd884faa2. Prior prose and feedback are not independent behavioral authority.

The representation directly supports the global capture before the absolute-0x60 store; the absolute-0x3A write between the early and later final-region captures; and three separate reads of absolute address 0x67.

It also supports the stated widths, constants, captured-value relationships, repeated overwrites, and terminal argument relationships. It does not establish runtime-valid addresses, dependency implementations, ownership, successful completion, or business intent.

No runtime tests, execution traces, or independent executable validation have been performed.
