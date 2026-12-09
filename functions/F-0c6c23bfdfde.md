<!-- Trusted provenance: F-0c6c23bfdfde; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0c6c23bfdfde

## Purpose

F-0c6c23bfdfde performs an ordered chain of indirect invocations, derives width-sensitive values from their results and implicit execution state, modifies fixed and computed memory locations, and attempts a final indirect transfer with four explicit arguments.

No application-level purpose is established. Numeric constants resembling characters do not establish text output; linked accesses and self-referential writes do not establish a collection or object model.

This contract describes behavior supported by the supplied static representation. Later effects are conditional on earlier invocations returning and earlier accesses completing. It does not establish that the representation faithfully describes executable behavior on a particular target.

## Interface

### Explicit arguments and result

| Interface component | Width | Contract |
|---|---:|---|
| First argument | 32 bits | Opaque value, passed unchanged to the first dependency invocation. |
| Second argument | 32 bits | Represented as signed; passed unchanged and also used to form a left-shifted argument. |
| Declared result | None | No explicit result, status code, or success indication. |

The first invocation receives the first argument, the second argument, and the second argument shifted left six places, in that order. No explicit argument validation or direct data-memory mutation precedes that invocation.

The arguments are not established as pointers, lengths, handles, or ownership-bearing references.

### Implicit requirements

Behavior additionally depends on:

- Incoming indirect-target selection state.
- An incoming 32-bit register-carried value without a visible definition.
- Values carried in registers after dependencies.
- Dependency results, including represented 64-bit results.
- Existing fixed and computed memory contents.
- An unresolved final transfer target.

These are execution dependencies, not a recovered public calling convention.

Every reached memory access requires storage supporting its address and width. Every reached indirect invocation requires a compatible target and calling convention. No visible checks establish these conditions.

### Storage widths and layout

Direct memory operations have widths of 8, 16, or 32 bits. Offsets in this contract are byte offsets. A byte used in address formation is zero-extended; it is not replaced by a full-width pointer read.

The observed offsets do not define a complete structure. Object boundaries, allocation extents, alignment, byte order, and lifetime rules are **documented_only**.

## Behavior

### Execution model and arithmetic

The represented path has no explicit conditional branch, retry, validation rejection, or early error return. Dependencies whose results are discarded still belong to the invocation sequence. An invocation showing no explicit arguments does not prove that its actual calling convention has no inputs.

The invocation phase combines ordinary results, register-carried values, and the separate low and high 32-bit portions of represented 64-bit results. Transformations include left shifts, unsigned right shifts, masks, and retained values reused after intervening invocations. Explicit zero arguments occur at multiple sites.

Mask placement is significant. Established transformations include retaining the low 24 bits before shifting, retaining the low 22 bits before shifting, and narrower extractions. A contract implementation cannot generally move a mask across a shift or substitute a newer result for an earlier retained result.

**Arithmetic qualification:** unsigned 32-bit transformations support logical shifts and width-limited results. Several other expressions are represented using signed 32-bit arithmetic. Their overflow, signed-left-shift behavior, and address interpretation are not independently established. Numerical examples involving truncation below expressly assume a 32-bit machine-word interpretation.

### Captured values used by the memory phase

The following descriptive names express provenance, not recovered data types:

| Name | Meaning |
|---|---|
| Shifted base | A retained low-word dependency result shifted left 25 places. |
| Scaled base | A subsequent ordinary result multiplied by \(2^{25}\). |
| Small index | A later result shifted left eight places, masked to 15 bits, then logically shifted right six places. |
| Doubled index | Twice the small index. |
| Retained shifted value | Another dependency result shifted left eight places and retained across intervening invocations. |
| Saved link | A word subsequently obtained using the byte captured from fixed address 0x05 as a base. |
| Adjusted quantity | Four times the saved link, minus 150. |
| Working base | Four times the adjusted quantity. |
| Repetition base | A word captured from fixed global storage at 0x087FBBBC. |
| Late link | A later word obtained through a fresh byte-derived address. |

Under 32-bit word arithmetic, the small index is a multiple of four between 0 and 508; the doubled index is therefore a multiple of eight between 0 and 1016. These are stronger constraints than a generic 15-bit-index interpretation.

Captured values remain available independently of subsequent changes to their source storage. This does not imply that separate later reads observe the same contents.

### Opening effects and the first fixed-memory boundary

The final represented 64-bit result of the invocation phase supplies two opening destinations. Its high word selects an offset-20 word destination for the shifted base and supplies the first byte written at shifted-base offset 9. Its low word, scaled by 256, selects an offset-84 word destination for the scaled base. The offset-9 byte is then replaced with the low byte of the shifted base.

Both offset-9 writes are represented effects, separated by the scaled-base word write. Under truncating word semantics, the replacement byte is zero; that does not make the earlier byte write removable.

The following initialization-like effects include clearing scaled-base offset 20, capturing its offset-5 byte, clearing doubled-index offset 20, and storing the captured byte as a zero-extended word at scaled-base offset 52. A subsequent word read from scaled-base offset 20 is retained. Another doubled-index offset-20 clear and two identical offset-21 byte writes precede the fixed byte read at 0x05.

The retained word is not unconditionally zero. Computed destinations may overlap scaled-base offset 20 before its read.

The fixed 0x05 read captures one byte. Its zero-extended value becomes the base for subsequent offset-21 and offset-84 accesses. The fixed byte write at 0x01 occurs afterward and contains the low byte of the doubled index.

Before the saved-link capture, further effects include byte storage through the captured byte-derived base, temporary byte storage and clearing at scaled-base offset 17, and an offset-84 word write through the earlier retained offset-20 word. The byte-derived base’s offset-84 word is then read as the saved link and replaced with that earlier retained word.

Consequently, the saved link reflects memory after these intervening writes, not memory at the time of the fixed 0x05 read.

### Linked mutations and fresh byte-derived addresses

The next region modifies linked word locations and byte fields using the saved link, its multiples, the doubled index, and words loaded at offset 116.

Observable behavior includes repeated self-referential word writes, replacement writes at offset 84, and repeated byte writes at offsets 9 and 21. These are not evidence of ownership or a particular link structure.

One self-referential operation contains two reads of doubled-index offset 116: one determines the destination base and the other supplies the stored value. Their internal evaluation order is unresolved. Neither read is contractually eliminated.

The fixed word write at 0x54 contains the saved link shifted left one place. It occurs after a doubled-index offset-20 word write containing a dependency result shifted left 26 places, and before two replacements of that offset-20 word with the saved link.

The fixed byte write at 0x15 contains the low byte of the doubled index. It follows two offset-21 byte writes containing the low byte of four times the saved link and precedes further linked word mutations.

Byte-derived addressing remains significant throughout this region:

- A byte read at offset 5 from four times the saved link selects an offset-116 word location.
- A word read at offset 4 from that fourfold base supplies a different base for two later offset-5 byte reads.
- Those later byte reads are distinct observations separated by computed writes.
- The second of those observations selects the offset-116 word that becomes the late link.

The late link is a 32-bit word loaded through a zero-extended byte-derived base. It is not the byte itself, and the earlier offset-5 observation is not interchangeable with the later one.

Other effects connect saved-link-derived locations with doubled linked values through offsets 20, 52, 68, and 84. Because alias relationships are unrestricted, repeated assignments cannot be reduced to a final memory image without additional memory-model evidence.

### Width-specific constants and repeated publication

The value 0x3A is written at three different widths: as a byte at four times the late link, as a halfword at eight times the late link, and as a word at four times the late link plus 32. These are distinct accesses, not three equivalent character outputs.

Working-base offset 32 receives successive word values 0x20, 0x2F, a zero-extended byte freshly read from working-base offset 4, and 0x20 again. The byte observation occurs after the 0x2F write. Aliasing can therefore influence the intermediate word value.

The repetition base is captured from the 32-bit global at 0x087FBBBC after those word writes and before the fixed word write of 0x20 at 0x60.

The repeated region uses the captured base even if subsequent writes alter the global’s storage. Each group publishes four effects in a consistent order: an offset-84 word through an eightfold-scaled quantity, a byte at repetition-base offset 25, a byte at working-base offset 17, and a word at repetition-base offset 52.

The offset-84 value is four times the late link. The two byte values are respectively the low byte of the working base and the low byte of the captured repetition base. The offset-52 word records the group’s eightfold-scaled quantity.

The initial group uses eight times the saved link; subsequent groups use eight times the adjusted quantity. Each represented group remains a separate set of effects. Exact group multiplicity is **documented_only** in this contract; no single-write replacement is authorized.

### Late observations and retained values

After the repeated region, a 32-bit word is captured from fixed address 0xA9. A word is then read at offset 116 from four times the late link.

The next fixed byte write, at 0x3A, contains the low byte of eight times the adjusted quantity plus 0x30. Under truncating word arithmetic, this equals the low byte of \(32 \times (\text{saved link}-36)\), so its possible byte values are multiples of 0x20. It is not an arbitrary unknown byte or an unconditional constant.

Only after that fixed write are the following words captured, in order:

1. Offset 20 from twice the late link.
2. Offset 4 from the working base.

These captures may reflect the fixed write if storage overlaps.

Subsequent effects include 0x6C at working-base offset 8, the low byte of the repetition base at working-base offsets 13 and 9, and a self-referential word at offset 84 from twice the late link.

The low byte of the cached 0xA9 word is then written to fixed address 0x67. A word read at offset 68 from twice the late link intervenes before a fresh 0x67 byte read supplies the fixed 0x21 write.

The newly loaded offset-68 word also supplies computed word storage, byte storage at working-base offset 16, and a shifted byte at offset 1 from twice the late link. The shift count is the low eight bits of the working base.

Under the stated word-arithmetic interpretation, that count is congruent to eight modulo 16. Counts 8 and 24 are possible; counts of 32 or more also remain possible. No modulo-32 shift rule is established. Right-shifting a negative represented signed value remains **documented_only**.

Two further fresh reads of 0x67 supply separate writes at working-base offset 9. Computed word and byte mutations intervene between these observations, including a working-base offset-84 word read before the last observation. None is guaranteed to reproduce the byte initially written from 0xA9.

### Final transfer contract

Late writes preserve several earlier captures:

- The captured working-base offset-4 word is written at repetition-base offset 116.
- A later working-base offset-64 word is written at working-base offset 16.
- The earlier captured word from twice-the-late-link offset 20 is written at that same base’s offset 84.

A later read from working-base offset 20 supplies byte storage but does not replace the earlier offset-20 capture used as a final argument.

A word read at offset 4 from twice the late link supplies a new base. A halfword value 0x65 is written at twice that base before its offset-100 word is captured. Intervening mutations include decimal 100 at offset 84 through a base previously read from working-base offset 84.

The new base’s offset-116 word is captured later. Remaining accesses include a word read at offset 100 from twice the late link and a final word write at twice the retained offset-100 value.

The final indirect transfer receives these four explicit 32-bit arguments:

| Position | Value |
|---|---|
| First | 0x72. |
| Second | The retained offset-100 word from the new base. |
| Third | The earlier offset-20 word from twice the late link, captured after the fixed 0x3A write. |
| Fourth | The later offset-116 word from the new base. |

A return is represented after the transfer. Whether that transfer returns normally is unresolved.

## Side effects

### Fixed storage

| Address | Width and direction | Role |
|---|---|---|
| 0x01 | Byte write | Low byte of doubled index. |
| 0x05 | Byte read | Captured, zero-extended addressing input. |
| 0x15 | Byte write | Low byte of doubled index. |
| 0x21 | Byte write | Fresh observation of 0x67. |
| 0x3A | Byte write | Low byte of eight times adjusted quantity plus 0x30. |
| 0x54 | Word write | Saved link shifted left one place. |
| 0x60 | Word write | 0x20. |
| 0x67 | Byte write and three later reads | Mutable byte storage, not an immutable cached value. |
| 0xA9 | Word read | Cached full-width value. |
| 0x087FBBBC | Word read | Captured repetition base. |

Computed accesses may overlap each other or fixed storage. Narrow writes affect only their represented width; wider-access byte decomposition and unaligned behavior are unresolved.

No allocation, release, lifetime extension, or ownership transfer is established. Dependency-produced address values are not validated live pointers.

There is no explicit error report, rollback, cleanup, atomicity, synchronization, or reentrancy guarantee. A failed access or nonreturning dependency may leave earlier effects without later effects.

## Dependencies

F-0c6c23bfdfde is the only supplied opaque function ID. No external invocation target has a verified opaque ID or dependency contract. The indirect invocations must not be labeled recursive merely because the entry function is the only mapped identity.

Established dependency roles comprise the initial three-argument invocation, intermediate invocations with ordinary or represented 64-bit results, register-carried inputs and outputs, and the final four-argument transfer.

No unresolved dependency is assumed to preserve globals, preserve memory, retain or release ownership, return normally, or produce valid storage addresses.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

### Initial forwarding

With first argument 0x12345678 and second argument 3, the first invocation receives 0x12345678, 3, and 0xC0.

For second-argument bit pattern 0x04000000, a truncating 32-bit shift produces a third argument of zero. That example depends on machine-word semantics and does not resolve signed-expression validity.

### Width and mask placement

A represented result with low word 0x00123456 and high word 0x89ABCDEF supplies 0x12345600 and 0x89ABCDEF at a site requiring the low word shifted eight places and the unchanged high word.

Retaining the low 24 bits of 0xABFFFFFF before shifting left six places produces 0x3FFFFFC0. Shifting the unrestricted word with 32-bit truncation produces 0xFFFFFFC0 instead.

### Byte-derived addressing

If the fixed 0x05 read captures 0xA0, the saved-link word is subsequently read at address 0xF4. Its value reflects intervening computed writes. Reading a word-sized pointer from 0x05 is not equivalent.

### Constrained fixed-write values

If the doubled index is 0x120, the fixed 0x01 and 0x15 byte writes each contain 0x20.

If the saved link is decimal 38, the adjusted quantity is 2 and the fixed 0x3A byte is 0x40. An adjusted quantity of 1 is not a valid example under the stated 32-bit arithmetic relation.

The fixed word at 0x60 receives 0x20 independently of these values.

### Captured versus refreshed storage

If the global capture yields 0x1000, repeated destinations remain relative to 0x1000 even if later writes alter the global word.

If the cached 0xA9 word has low byte 0xAB, the explicit 0x67 write contains 0xAB. If an intervening computed write changes 0x67 to 0xCD before the first fresh read, fixed address 0x21 receives 0xCD. Later offset-9 writes use their own observations.

### Retention and interruption

If the fixed 0x3A write overlaps the word later captured for the third final argument, that argument reflects the subsequent read, subject to the target memory model.

If an earlier dependency never returns, no later mutation or final transfer is required. No synthesized success or rollback is established.

## Uncertainties

The following remain **documented_only**:

- Application-level intent and executable fidelity.
- Complete calling convention, implicit-input definitions, and dependency identities.
- Dependency memory effects, ownership behavior, and termination.
- Signed overflow, invalid signed shifts, oversized shift behavior, and address overflow.
- Internal evaluation order of the two reads within the self-referential linked operation.
- Byte order, alignment, address validity, storage extents, and lifetimes.
- Alias relationships, asynchronous interference, and device-memory semantics.
- Exact repeated-group multiplicity as an independently checked acceptance quantity.
- Fault propagation and final-transfer return behavior.

These limitations do not erase established access widths, capture boundaries, fresh-read requirements, fixed-write value sources, or final argument provenance.

## Evidence

The evidence is the supplied static representation, inspected as data. No implementation access, runtime inspection, target execution, or runtime tests have been performed.

Established observations support the explicit two-argument entry, indirect-invocation phase, width-sensitive transformations, fixed and computed memory effects, retained captures, three fresh 0x67 observations, and final four-argument transfer.

Arithmetic simplifications and numerical examples are conditional where machine-word semantics are required. Higher-level intent remains unestablished. The prior draft, embedded comments, and reviewer feedback are not independent behavioral evidence.
