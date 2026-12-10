<!-- Trusted provenance: F-bd5e36bece9f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bd5e36bece9f

## Purpose

F-bd5e36bece9f performs an ordered sequence of indirect invocations, derives values from their results and incoming machine state, mutates fixed and computed-address storage, and reaches a final unresolved indirect transfer.

No domain-level purpose is established. Numeric literals resembling characters, repeated writes, and self-referential stored values do not establish formatting, serialization, initialization, or a particular data structure.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, value relationships, and relative ordering.
- **Inferred intent:** possible interpretations that are not requirements.
- **documented_only:** unresolved execution semantics or interfaces.

All described paths are conditional on execution reaching them. No runtime tests have been performed.

## Interface

### Inputs and result

| Item | Representation | Established behavior |
|---|---|---|
| First explicit input | Unsigned 32-bit quantity | Passed intact to the first invocation; its logical right shift by four supplies the third argument. |
| Second explicit input | Opaque 32-bit quantity | Passed unchanged as the second argument of the first invocation. |
| Ordinary result | No declared scalar result | No meaningful returned scalar is established. Observable behavior consists of invocations, memory accesses, and the final transfer. |

The explicit inputs do not fully determine behavior. The initial target depends on incoming continuation-related state. Another incoming machine word contributes to early arguments without an initialization represented within this function. Later arguments include secondary machine results with unresolved interfaces.

Equal explicit inputs therefore do not imply equal behavior.

### Preconditions and storage model

Every reached indirect target must support the actual calling convention, and every reached memory location must permit the specified access. No represented validation establishes either condition.

The required environment includes:

- 8-bit byte, 16-bit halfword, and 32-bit word accesses.
- Addresses derived from dependency results, global reads, and previously read storage.
- Fixed low-address storage, including addresses 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, and 0xA9.
- Potentially overlapping fixed and computed-address regions.
- An unresolved final transfer convention.

The representation also contains 64-bit results separated into low and high 32-bit components. This extraction does not establish memory byte order.

Offsets such as 4, 5, 8, 9, 13, 17, 20, 21, 25, 32, 36, 52, 64, 68, 84, 100, and 116 are byte offsets. They do not establish object types, allocation sizes, alignment guarantees, field ownership, or non-aliasing.

## Behavior

### Indirect-invocation prefix

The first represented invocation receives, in order, the complete first input, the complete second input, and the first input logically shifted right by four.

Two further invocations follow; the latter produces a result subsequently shifted left by eight for argument construction. A long straight-line invocation sequence continues before direct memory mutation begins. No explicit conditional branch or input-dependent loop is represented in this prefix. Dependencies may nevertheless branch, fail, mutate state, or not return.

Arguments include shifted results, masked fields, low and high words of 64-bit results, explicit zeros, repeated copies of calculated values, secondary machine results, and values retained across intervening invocations.

An invocation displaying no arguments does not establish an input-free interface. An unused displayed result does not make the invocation removable. No dependency may be assumed to preserve globals, memory, ownership, or undocumented machine state.

### Width and arithmetic requirements

Unsigned 32-bit right shifts are logical. Masking to 24 bits excludes the high byte before subsequent operations. Consequently:

- A 24-bit field shifted right by 20 ranges from 0 through 15.
- The same field shifted right by 14 ranges from 0 through 1023.
- The same field shifted right by 15 ranges from 0 through 511.
- A 19-bit field shifted left by two is at most 0x1FFFFC; right-shifting that result by 23 or 24 yields zero.

Right shifts by 34, 36, or 44 apply to represented 64-bit quantities, not 32-bit operands.

Some intermediate expressions have signed-looking representations. Portable signed-overflow behavior, negative left shifts, and address wrapping are not established. Descriptions involving retained low bits are conditional on a truncating 32-bit machine interpretation. For example, successive 32-bit left shifts by 30 and seven discard all bits; widening the intermediate changes that relationship.

Byte writes retain eight bits, halfword writes sixteen, and word writes thirty-two. A byte read used as a word value is zero-extended.

### Opening direct mutations

For relational descriptions, the following names denote captured values, not object identities:

- **Shift base:** a retained dependency result scaled by \(2^{25}\).
- **Narrow field:** a late result shifted left by eight, masked to 15 bits, then logically shifted right by six.
- **Narrow base:** twice the narrow field.
- **Retained word:** an earlier result shifted left by eight.
- **Final result pair:** the high 32-bit word and the low 32-bit word shifted left by eight from the last 64-bit prefix result.

Under truncating 32-bit arithmetic, the narrow field is a multiple of four from 0 through 508; the narrow base is a multiple of eight from 0 through 1016.

Direct mutation starts with a word write at offset 20 from the high result-pair value. A byte at offset 9 from another retained shift-derived address is then written, followed by a word at offset 84 from the shifted-low result-pair value. The offset-9 byte is overwritten from a different source.

The next group clears the shift base’s offset-20 word, reads its offset-5 byte, clears the narrow base’s offset-20 word, and writes the captured byte zero-extended to the shift base’s offset-52 word. It then reads the shift base’s offset-20 word, clears the narrow base’s offset-20 word again, and writes the low byte of that captured word twice to the narrow base’s offset-21 byte.

The offset-20 read cannot automatically be replaced with zero: intervening computed writes may overlap it. Repeated writes remain distinct represented effects.

### Linked updates and fixed storage

The next phase reads the byte at fixed address **0x05**, zero-extends it, and retains that value as an early byte-derived base. **This read precedes the byte write at fixed address 0x01**, which receives the low eight bits of the narrow base.

Subsequent computed accesses include:

- A byte write at offset 21 from the captured early byte-derived base, using the narrow field’s low byte.
- A byte write at offset 17 from the shift base, using the retained word’s low byte.
- A word write at offset 84 from the captured opening offset-20 value, using the retained word.
- A zero-byte overwrite at offset 17 from the shift base.

Only afterward is a word captured from offset 84 of the early byte-derived base. Call this captured word the **linked value**. The same word location is then overwritten with the captured opening offset-20 value. The linked value remains the earlier read result even if that overwrite or later accesses alias its original storage.

Further updates read offset-116 words and write through their values, including repeated self-referential word patterns at offset 36 and repeated low-byte copies at offset 9. One word write uses two represented reads of the narrow base’s offset-116 location, one for destination construction and one for the stored value. Their relative evaluation order is not established; replacing them with one read requires an additional guarantee.

A later fixed-storage group has the following meaningful order:

1. The narrow base’s offset-20 word receives a dependency-derived value scaled by \(2^{26}\).
2. **A 32-bit word at fixed address 0x54 receives twice the captured linked value.**
3. The narrow base’s offset-20 word receives the linked value twice.
4. The narrow base’s offset-21 byte receives the low byte of four times the linked value twice.
5. **The byte at fixed address 0x15 receives the narrow base’s low byte.**

The intervening arithmetic does not authorize reordering these accesses. In particular, the fixed 0x15 byte write can overlap computed word storage. Its value is derived from the retained narrow base, not from a fresh read of the fixed 0x05 byte.

The remaining linked updates use doubled, quadrupled, and eightfold versions of read values. They combine word writes at offsets 20, 52, 68, and 84 with byte writes at offsets 9, 13, and 21. Some writes store a base relative to itself; this establishes only a bit pattern, not a list or ownership relationship.

Offset-5 bytes are read again after intervening writes and used as bases for offset-116 word reads. These later reads are not necessarily equal to earlier reads.

For the following phases, retain these relationships:

- **Quadrupled value:** four times the captured linked value.
- **Adjusted value:** the quadrupled value minus decimal 150.
- **Scaled base:** four times the adjusted value.
- **Late link:** a word obtained through the later byte-derived offset-116 access.
- **Double-link base:** twice the late link.
- **Quadruple-link base:** four times the late link.

Scaling and subtraction remain subject to the arithmetic qualifications above.

### Literal writes and repeated publication

The literal group writes numeric 0x3A as a byte at four times the late link, as a halfword at eight times the late link, and as a word at offset 32 from four times the late link. These are three distinct-width effects.

The word at offset 32 from the scaled base then receives, in order:

- 0x20.
- 0x2F.
- A zero-extended byte read from offset 4 of that base.
- 0x20 again.

**After those writes, the publication-base global is read as a 32-bit word. Only after capturing that value is the 32-bit word at fixed address 0x60 written with 0x20.**

The captured publication base governs subsequent publication accesses. It must not be replaced with a global reread after the fixed 0x60 write. No non-aliasing between the global, fixed storage, and computed destinations is established.

Each publication group contains four ordered writes:

- A word at offset 84 from an eightfold-derived base, containing the quadruple-link base.
- A byte at offset 25 from the captured publication base, containing the scaled base’s low byte.
- A byte at offset 17 from the scaled base, containing the captured publication base’s low byte.
- A word at offset 52 from the captured publication base.

The first group uses eight times the linked value for its first destination base and its offset-52 value. Subsequent groups instead use eight times the adjusted value.

The repetition is explicitly represented rather than controlled by a displayed loop. Its numeric multiplicity is **documented_only** here; collapsing it into one group is not authorized. No text encoding, output stream, or atomic-publication meaning is established.

### Final mutations and captured globals

At entry to this phase, the function **captures the 32-bit word at fixed address 0xA9**. It next captures a word at offset 116 from the quadruple-link base. Only afterward does it update the byte at fixed address **0x3A**, using the low eight bits of eight times the adjusted value plus 0x30.

The word captured from 0xA9 is retained independently of later memory changes. It supplies both a later fixed-byte write and a later computed-address word write.

Before those uses, the function captures:

- A word at offset 20 from the double-link base, retained through the final transfer.
- A word at offset 4 from the scaled base.

Computed writes then place the scaled base’s low byte at offset 13 from the double-link base, 0x6C at offset 8 from the scaled base, and the captured publication base’s low byte at offsets 13 and 9 from the scaled base. The double-link base is stored as a word at its own offset 84.

The subsequent fixed and computed accesses preserve these dependencies and ordering:

| Stage | Established relationship |
|---|---|
| Initial 0x67 write | The byte at fixed address **0x67** receives the low byte of the word captured from **0xA9**. |
| First 0x67 read | A word is read at offset 68 from the double-link base. Then the byte at **0x67 is read**, and that observed byte is written to fixed address **0x21**. |
| Intervening updates | The offset-68 word supplies a byte at scaled-base offset 16 and a word at publication-base offset 84. A shifted form supplies a byte at double-link-base offset 1. The publication-base offset-84 word is then overwritten with the scaled base. |
| Additional capture and writes | A word is read at scaled-base offset 64. The previously captured scaled-base offset-4 word is written at publication-base offset 116; the newly captured offset-64 word is written at scaled-base offset 16. The double-link base is written at publication-base offset 68. |
| Second 0x67 read | The byte at **0x67 is read again** and written to scaled-base offset 9. |
| Captured 0xA9 word use | After a byte write at double-link-base offset 9, the **full word originally captured from 0xA9** is written at scaled-base offset 68. |
| Third 0x67 read | A word is read at scaled-base offset 84. Then the byte at **0x67 is read again** and written to scaled-base offset 9. |

The three 0x67 reads are separate accesses. Neither the fixed 0x21 write nor either computed-address byte write is guaranteed to use the byte originally written to 0x67. Intervening computed writes may overlap 0x67; externally changing or special memory may also affect observations.

The variable right shift uses the offset-68 word and a count equal to the scaled base’s low eight bits. Signedness-sensitive behavior and counts at or above 32 are **documented_only**; masking the count to five bits is not justified.

### Final read-through updates and transfer

The word captured at scaled-base offset 84 becomes another computed base. The earlier quadruple-link offset-116 capture supplies low-byte writes at offset 13 from this new base and offset 17 from the double-link base. The retained double-link offset-20 word is written back at double-link offset 84.

A fresh word is read at scaled-base offset 20. Later, its low byte is written at offset 17 from the new computed base. Before that, the scaled base’s offset-9 byte and offset-68 word receive the new computed base’s low byte and full word respectively.

A word read from double-link offset 4 supplies:

- The address scale for a halfword write of 0x65 at twice that value.
- The base for an offset-100 word capture.
- The base for a later, separate offset-116 word capture.

Between the offset-100 and offset-116 captures, the new computed base’s offset-17 byte is updated and its offset-84 word receives decimal 100.

Finally, a word is read at double-link offset 100. After a byte update at double-link offset 9, that captured word supplies a destination base for an offset-84 word write containing the earlier offset-100 capture. A word at twice the earlier offset-100 capture receives the double-link offset-100 capture.

The final indirect transfer receives four represented arguments:

1. 0x72.
2. The word captured at offset 100 through the double-link offset-4 result.
3. The earlier retained double-link offset-20 word.
4. The later word captured at offset 116 through the double-link offset-4 result.

An ordinary return is displayed after the transfer. Whether the target returns normally is **documented_only**.

## Side effects

Dependencies may have additional unknown effects. Direct effects include fixed-storage writes, computed-address writes, and byte writes potentially overlapping word regions.

No isolated output buffer, allocation, deallocation, reference acquisition, release, or ownership transfer is established. Passing or storing pointer-shaped values does not establish ownership.

There is no represented bounds check, null check, error result, rollback, or recovery path. A failed dependency or invalid access may leave prior effects in place; the fault mechanism is unknown.

No locking, atomicity, memory barrier, or reentrancy guarantee is established. Represented access order does not by itself establish hardware-level ordering for concurrent observers.

## Dependencies

The only supplied opaque function identity is **F-bd5e36bece9f**. No opaque identities are provided for its indirect dependencies or final target; inventing additional IDs would imply unsupported identity information.

Dependencies are therefore referenced only by invocation role or occurrence. Their target identities, equality across occurrences, actual argument counts, calling conventions, secondary results, memory effects, ownership effects, and failure or return behavior remain **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

### Input propagation

With first input 0x12345678 and second input 0x89ABCDEF, the first invocation receives 0x12345678, 0x89ABCDEF, and 0x01234567. For first inputs below sixteen, the third argument is zero while the first remains distinct.

### Width boundary

A 24-bit extraction from 0xAB123456 yields 0x123456; shifting that extracted value right by 20 yields one. The high byte does not participate.

### Fixed-storage ordering

If the fixed 0x05 byte reads as seven, the early byte-derived base remains seven even if a subsequent write changes that storage. The 0x01 byte write occurs after that capture. Later, the fixed 0x54 word receives twice the captured linked value before the fixed 0x15 byte receives the narrow base’s low byte.

### Publication-base capture

If the publication-base global reads as a particular address, that captured address governs publication even when the following 0x60 word write overlaps and changes the global’s storage. Rereading the modified global instead would change the represented behavior.

### Independent 0x67 observations

Suppose 0xA9 supplies 0x12345678. The initial 0x67 byte write contains 0x78, while the later scaled-base offset-68 word write contains 0x12345678.

If intervening effects make the three subsequent 0x67 reads observe 0x78, 0xA1, and 0xB2, respectively, the fixed 0x21 write uses 0x78 and the two scaled-base offset-9 writes use 0xA1 and 0xB2. Reusing 0x78 for all three does not satisfy those conditional observations.

### Invalid environment

An unmapped reached low address does not imply clean rejection, rollback, or a specified exception. Those behaviors are not established.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and intended data model.
- Actual indirect interfaces and incoming machine-state requirements.
- Signed arithmetic, overflow, address wrapping, and variable-shift semantics.
- Byte order, alignment restrictions, and special-memory behavior.
- Actual aliasing among fixed, global, and computed storage.
- Relative evaluation order of multiple reads within one represented expression.
- Numeric publication repetition count in this contract.
- Final transfer and normal-return semantics.

Unusual low-address accesses and repetition do not prove that operations are erroneous or unreachable.

## Evidence

This contract is based solely on the supplied static representation. Prior prose, reviewer feedback, and embedded comments are not independent behavioral authority.

The representation establishes the fixed-access ordering, captured-value dependencies, widths, offsets, constants, and separate later reads described above. Semantic names identify relationships without asserting object types or dependency identities.

No implementation access, instruction-level confirmation, external dependency resolution, execution trace, or runtime testing has been performed.
