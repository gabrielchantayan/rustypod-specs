<!-- Trusted provenance: F-ea3bc3618ffc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ea3bc3618ffc

## Purpose

F-ea3bc3618ffc performs an extended sequence of indirect dependency invocations, followed by ordered memory mutations and a terminal indirect transfer. Its observable result is the combined effect of those invocations and memory accesses; no explicit result value is represented.

A higher-level purpose is not established. Printable constants do not establish formatting, text output, an encoding, or a string layout. Allocation, parsing, initialization, and object construction are likewise not established.

This contract distinguishes:

- **Established static evidence:** represented calls, value dependencies, memory-access widths, constants, and access order.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** behavior not resolved sufficiently to impose an executable requirement.

All execution requirements are conditional on the supplied representation identifying the actual execution path correctly.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no explicit return value. It exposes no status code, output-buffer contract, length, or ownership token.

Implicit inputs include:

- Entry control state used to derive the first indirect destination.
- An incoming 32-bit register value used in early shifts.
- Primary and secondary outputs of indirect calls.
- Results represented as 64-bit containers whose 32-bit halves are consumed separately.
- Bytes and words read from absolute and computed addresses.
- The unresolved destination of the terminal transfer.

An invocation without an explicit result can still supply a subsequently consumed secondary register output. Such an output is not implicitly zero.

The absence of an explicit return value does not promise normal return. Any dependency may prevent continuation.

### Widths and memory layout

| Quantity or access | Represented width |
|---|---:|
| Byte | 8 bits |
| Halfword | 16 bits |
| Word, address-bearing integer | 32 bits |
| Paired result container | 64 bits |

Byte stores retain the low eight bits. Byte loads used in word publications are zero-extended. A halfword store remains a 16-bit access even when its value fits in one byte.

Relative offsets include 0x01, 0x04, 0x05, 0x08, 0x09, 0x0d, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These identify accesses, not verified structure fields. No object size, allocation boundary, alignment guarantee, or separation between bases is established.

Endianness is unknown. The byte-level consequences of overlapping accesses therefore depend on the actual target memory model.

### Preconditions and arithmetic

Conditional normal execution requires valid indirect destinations, a compatible calling convention, meaningful implicit inputs, and accessible storage supporting each access width and alignment. No represented validation establishes those conditions.

Unsigned 32-bit shifts and masks have bounded bit-vector behavior: left shifts discard displaced high bits, and unsigned right shifts insert zeros. Transformations must retain their order; a right shift after a truncating left shift does not undo that truncation.

Some calculations are represented as signed 32-bit shifts, multiplication, subtraction, or right shift. Their target interpretation is **documented_only** where signed overflow, sign propagation, or target address arithmetic matters. This contract does not introduce a portable signed-overflow rule or silently widen calculations.

Null, low, wrapped, and unaligned addresses are not visibly rejected.

## Behavior

### Execution model

Three broad phases are represented:

1. Indirect invocations with intervening integer transformations.
2. Direct memory accesses with dependent addresses, mixed widths, and repeated writes.
3. A terminal indirect invocation with four visible arguments.

No explicit loop, conditional branch, retry, or local error return appears in the main sequence. Continuation nevertheless depends on every preceding invocation and access completing.

The indirect-call phase precedes the first explicit data-memory store in the body. Dependencies may themselves modify memory during that phase.

### Indirect dependency invocations

The first three invocations have no visible explicit arguments. The first destination depends on entry control state plus 0xffe. The third invocation supplies a paired result to the next invocation.

That next invocation receives four visible values:

- The low 32-bit half shifted left by eight.
- The high 32-bit half.
- Two equal values obtained by shifting the incoming register value left by 22.

Later invocations consume combinations of primary results, high halves, secondary outputs, retained earlier values, and literal or derived zeros. Established transformations include:

- Repeated left shifts by eight.
- Selection of the low 24 bits before additional shifts.
- Masks selecting low-bit ranges of several widths, including 11, 13, 16, 17, 18, 19, 20, and 21 bits.
- Unsigned right shifts.
- Left shifts up to 31 bits.
- Extraction from paired results beginning at bit positions 32, 36, or 44.
- Repetition of the same transformed value in multiple argument positions.

Retained values can remain live across intervening invocations. They are not interchangeable with more recent results.

An invocation receiving zero still occurs if execution reaches it. Neither a zero argument nor an unused explicit result establishes absence of side effects.

The complete invocation schedule, formal signatures, and target identities are not resolved into separate dependency contracts here and remain **documented_only**.

### Early direct-memory effects

The final paired result supplies a high-half address-related value and a low-half value used in a multiplication by 256. Earlier results supply retained bases, a scaled base, and an index-like quantity.

The beginning of mutation has these ordering constraints:

- A word store at the high-half-derived address plus 0x14 precedes a byte store at a retained base plus 0x09.
- A word store at the low-half-derived scaled address plus 0x54 precedes another byte store to that same retained-base-plus-0x09 destination. The two byte stores use different retained values.
- A zero word store at the scaled base plus 0x14 precedes a byte read at that base plus 0x05.
- A zero word store at the doubled-index base plus 0x14 precedes publication of the zero-extended byte at the scaled base plus 0x34.
- A fresh word read at the scaled base plus 0x14 precedes another zero word store at the doubled-index base plus 0x14.

That fresh word read is not specified as a constant zero. Intervening accesses may alias it, and ordinary-memory behavior is not established.

Two identical byte writes follow at the doubled-index base plus 0x15. A byte read at absolute address 0x05 then supplies a small address-bearing value. The byte store at absolute address 0x01 occurs after that read and before the store through the newly obtained base at offset 0x15.

Subsequent accesses read and replace words at offset 0x54, follow words at offset 0x74, publish self-related values, and repeatedly modify bytes at offsets 0x09, 0x11, and 0x15. One nested update uses separate reads of the doubled-index base plus 0x74 for its destination derivation and stored value. Those reads are not guaranteed interchangeable.

### Direct global writes within computed updates

For the following description, the **retained word** is the word read from the byte-derived base plus 0x54 before that location is replaced. The **doubled-index base** is twice the earlier index-like quantity. These are explanatory roles, not inferred object types.

Two direct global writes occur amid the computed-memory updates:

**Absolute address 0x54.** A word store at the doubled-index base plus 0x14 first publishes a value derived by shifting an earlier result left by 26. Next, a **32-bit store at absolute address 0x54 publishes the retained word shifted left by one**. Only afterward is the retained word written at the doubled-index base plus 0x14, followed by another occurrence of that same computed word write.

**Absolute address 0x15.** After those computed word writes, two byte stores at the doubled-index base plus 0x15 publish the low byte of four times the retained word. Next, an **8-bit store at absolute address 0x15 publishes the low byte of the doubled-index base**. It precedes the word store at four-times-retained-word plus 0x54 and the word publication at the doubled-index base plus 0x34.

Neither absolute store may be treated as an unspecified “global mutation.” Each has a distinct width, value dependency, and position. Computed accesses may overlap either absolute destination.

### Further dependent mutation

The subsequent memory phase uses values scaled by two, four, and eight. It includes:

- Word updates at offsets 0x14, 0x24, 0x44, and 0x54.
- Further address-bearing reads at offsets 0x04, 0x64, and 0x74.
- Byte-loaded values used as bases for word reads.
- Repeated byte writes whose values alternate between truncated addresses and scaled values.
- A later repeated read of a byte at offset 0x05 rather than unconditional reuse of its earlier contents.

No non-aliasing guarantee applies. In particular, a byte at offset 0x15 can overlap a word beginning at offset 0x14. Final values cannot generally be obtained by evaluating destinations independently.

### Constant publication and repeated updates

This portion includes a byte store of 0x3a at a four-times-scaled address, a halfword store of 0x003a at the corresponding eight-times-scaled address, and a word store of 0x0000003a at the four-times-scaled address plus 0x20.

Another retained base is reduced by 0x96 and then scaled by four. Call the reduced value the **adjusted base** and its four-times-scaled value the **publication base**.

At publication-base-plus-0x20, the represented word-store sequence is:

- 0x20.
- 0x2f.
- A freshly read byte from publication-base-plus-0x04, zero-extended to a word.
- 0x20.

The byte read belongs between the second and third publications. It can observe earlier overlapping writes.

**After the final publication-base-plus-0x20 store, the routine reads the separately located word-sized global that supplies the repeated-update base. Only after that global read does it store the word 0x20 at absolute address 0x60.** There is no established memory-access guarantee permitting this read to move across either surrounding store.

Call the loaded value the **global-derived base**. A finite repeated publication run then contains, in order within each group:

- A word store at a scaled destination plus 0x54.
- A byte store at global-derived-base-plus-0x19, using the low byte of the publication base.
- A byte store at publication-base-plus-0x11, using the low byte of the global-derived base.
- A word store at global-derived-base-plus-0x34.

The initial group uses eight times the retained word for its scaled destination and final word value. Later groups use eight times the adjusted base. Their common word payload derives from the earlier address-bearing value scaled by four.

These are repeated access occurrences, not merely a final-state assignment. Their exact multiplicity is not enumerated in this contract and is **documented_only**.

### Terminal access ordering

For clarity, the **terminal base** is twice the address-bearing value whose four-times-scaled form supplies the repeated word payload. The publication base and global-derived base retain the meanings above.

The terminal phase begins with a **word read at absolute address 0xa9**, followed by a word read at the four-times-scaled address plus 0x74. Both precede the **byte store at absolute address 0x3a**, whose value is the low byte of eight times the adjusted base plus 0x30.

The saved word reads at terminal-base-plus-0x14 and publication-base-plus-0x04 occur **after** the 0x3a store. They must therefore use memory as it exists after that store, including any overlap.

Before the first access to absolute address 0x67, the routine writes bytes at terminal-base-plus-0x0d and publication-base offsets 0x08, 0x0d, and 0x09. The offset-0x08 value is 0x6c. It also writes the terminal base as a word at terminal-base-plus-0x54.

The accesses involving absolute address 0x67 are distinct:

- An initial **byte write** publishes the low byte of the word previously read at 0xa9.
- A word read at terminal-base-plus-0x44 intervenes.
- A **byte read** of 0x67 supplies the byte written to absolute address 0x21.
- After intervening computed stores and another computed word read, a **fresh byte read** of 0x67 supplies a store at publication-base-plus-0x09.
- After further computed stores and a word read at publication-base-plus-0x54, another **fresh byte read** of 0x67 supplies another store at publication-base-plus-0x09.

The latter reads are not reuse of the initially written byte or of the byte copied to 0x21.

Between the copy to 0x21 and the first later read of 0x67, the routine performs a byte store at publication-base-plus-0x10, two word stores at global-derived-base-plus-0x54, a byte store at terminal-base-plus-0x01, a word read at publication-base-plus-0x40, and word stores at global-derived-base-plus-0x74, publication-base-plus-0x10, and global-derived-base-plus-0x44.

The terminal-base-plus-0x01 byte derives from a signed-represented word right-shifted by the low eight bits of the publication base. There is no range check. Sign propagation and counts outside 0–31 require actual target semantics; masking the count to five bits is not established.

Between the two later 0x67 reads, the routine writes a byte at terminal-base-plus-0x09, writes the saved 0xa9 word at publication-base-plus-0x44, and reads the word at publication-base-plus-0x54. Any computed store overlapping 0x67 can affect the next read.

After the second later read, additional updates include restoration of the saved terminal-base-plus-0x14 word to terminal-base-plus-0x54, a read at publication-base-plus-0x14, and byte and word publications through the newly read bases.

The closing accesses include a word read at terminal-base-plus-0x04, a halfword store of 0x0065 at twice that loaded value, and a word read at that loaded value plus 0x64. A byte store at an indirectly obtained base plus 0x11 precedes a word store of decimal 100 at that base plus 0x54. Later reads at offsets 0x74 and 0x64 precede the final computed byte and word stores, including a word store through a doubled loaded address.

The terminal invocation receives four visible arguments: 0x72, the word obtained through the closing offset-0x64 read, the saved terminal-base-plus-0x14 word, and the word obtained through the closing offset-0x74 read. Its destination is unresolved. A represented return follows only if that invocation returns.

## Side effects

The effect surface includes dependency execution, direct global writes, computed-memory mutation, repeated accesses, mixed-width overlap, and mutation of storage used by later address derivation.

There is no represented transaction, rollback, synchronization, or restoration guarantee. Some saved values are later republished, but that does not establish restoration of the overall prior state.

No allocation or release operation is identifiable as such. Ownership, retention, reference counting, lifetime, and cleanup remain **documented_only**. Unknown dependencies must not be assumed to preserve globals or to acquire or release memory.

Invalid destinations, inaccessible storage, unsupported alignment, and dependency failure have no represented local recovery path. Fault type, external reporting, and termination behavior are unresolved. Earlier effects may remain visible.

## Dependencies

The following IDs are document-local opaque references, not resolved global identities:

| Opaque ID | Scope | Established interface facts |
|---|---|---|
| F-0001 | First indirect destination | Derived from entry control state; no visible explicit arguments. |
| F-0002 | Intermediate indirect destinations collectively | Invoked with the represented transformed values; primary, paired, and secondary outputs are consumed. |
| F-0003 | Terminal indirect destination | Receives four visible arguments beginning with 0x72. |

F-0002 does not assert a single shared target or distinct targets at different sites.

Dependency signatures, memory effects, ownership effects, preservation rules, error conventions, and return behavior remain **documented_only**.

## Acceptance examples

These are conditional analytical examples, not executed tests.

1. **Paired-result forwarding.** If the third invocation supplies low half 0x00123456 and high half 0x89abcdef, the next invocation receives 0x12345600 and 0x89abcdef in its first two visible positions under 32-bit shift semantics.

2. **Truncation before reuse.** A 32-bit unsigned left shift of 0x80000001 by eight produces 0x00000100. Widening first and retaining displaced bits changes the behavior.

3. **Byte widening.** An early byte value of 0xfe is published as word 0x000000fe, not a sign-extended negative value.

4. **Absolute 0x54 publication.** If the retained word is 0x12345678 and target arithmetic permits the represented shift, the direct word store at 0x54 publishes 0x2468acf0. It occurs between the surrounding doubled-index-base-plus-0x14 writes described above.

5. **Absolute 0x15 publication.** If the doubled-index base is 0x0348, its direct byte publication at 0x15 is 0x48. It follows both computed byte writes at doubled-index-base-plus-0x15.

6. **Global-load order.** An access-observable trace must place the repeated-base global read after the final publication-base-plus-0x20 store and before the word store at 0x60.

7. **Terminal saved reads.** If the 0x3a byte store overlaps either saved-word location, the subsequent saved read observes the applicable updated contents, not a value assumed to have been captured beforehand.

8. **Fresh reads of 0x67.** If an intervening computed store changes 0x67, the next later read used for publication-base-plus-0x09 must observe the value required by that access. The byte previously copied to 0x21 is not an unconditional substitute.

9. **Transient stores.** For event-observable storage, the publication sequence 0x20, 0x2f, widened fresh byte, 0x20 cannot be replaced by one final store.

10. **Failure and continuation.** An inaccessible computed address does not require error conversion or rollback. If F-0003 does not return, no alternative continuation is specified.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose and intended consumer-visible result.
- Fidelity of execution boundaries and indirect-control reconstruction.
- Complete dependency identities, signatures, and invocation contracts.
- Initialization of implicit inputs and secondary outputs.
- Endianness, alignment rules, signed arithmetic, and exceptional shift behavior.
- Whether low absolute addresses denote ordinary memory, special storage, or representation artifacts.
- Allocation boundaries, alias relationships, ownership, and lifetime.
- Unenumerated repetition multiplicity.
- Dependency and terminal return behavior.
- Concurrency, reentrancy, atomicity, and device-memory ordering.

A possible relationship to text is inferred intent only. No stream, encoding, buffer limit, terminator, or formatting grammar is established.

## Evidence

This contract derives from the supplied static representation’s call arguments, value dependencies, access widths, arithmetic, constants, and ordered memory operations. Embedded comments and prior descriptions are not treated as authoritative behavioral evidence.

The global-write positions, global-read-before-0x60 ordering, terminal 0x3a boundary, and distinct reads of 0x67 are established by their represented access occurrences.

No dependency bodies, verified memory map, executable trace, or independent execution evidence were supplied. No runtime tests have been performed. The acceptance examples describe analytical conditions, not observed outcomes.
