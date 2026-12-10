<!-- Trusted provenance: F-8d7da8fd8bc6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8d7da8fd8bc6

## Purpose

F-8d7da8fd8bc6 performs an ordered prefix of indirect dependency invocations, transforms returned and inherited execution-state values, performs mixed-width memory accesses, and reaches an unresolved terminal dispatch.

The supplied static representation establishes these effects, but not an application-level purpose. It does not establish text formatting, object initialization, collection management, or a protocol. Constants resembling character values do not establish text semantics.

This contract distinguishes:

- **Established static evidence:** represented operations, widths, value dependencies, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** matters not resolved into an executable requirement by the available evidence.

No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters or explicit return value. Its effective inputs nevertheless include:

- Inherited control-flow state used to select the first indirect target.
- An inherited 32-bit execution-state value used in early shifted arguments.
- Dependency results represented as 32-bit words or 64-bit pairs.
- Additional post-call execution-state values whose interfaces are incompletely represented.
- Bytes and words read from fixed and computed addresses.

Observable outputs are dependency invocations, direct memory accesses, and the terminal dispatch. No success status, failure status, returned object, or output length is established.

### Widths and arithmetic

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access and most arithmetic | 32 bits |
| Selected dependency results | 64 bits |
| Address-forming quantities | Generally 32 bits |

Byte stores retain the low eight bits; halfword stores retain the low sixteen bits. Unsigned byte loads used as words are zero-extended. Splitting a 64-bit result into low and high 32-bit portions does not establish memory byte order.

Unsigned 64-bit right shifts by 34, 36, and 44 select the upper word shifted right by 2, 4, and 12, respectively. They must not be interpreted as oversized shifts of a 32-bit operand.

Unsigned fixed-width arithmetic must not be replaced with unbounded arithmetic. Some address calculations and shifts are presented using signed quantities; their overflow and high-bit behavior are **documented_only** without target-level validation. Algebraic simplifications below are conditional on 32-bit truncating arithmetic.

### Preconditions and ownership

Continuation requires valid reached targets, meaningful implicit state, supported memory accesses at the represented widths, and dependencies that return far enough for later effects to occur. Alignment and mapping requirements depend on the unavailable execution environment.

No local validation establishes these conditions. Low addresses are not checked or rejected.

No allocation, release, or ownership-transfer convention is established. Neither returned address-like values nor stored words imply ownership. Dependencies are not assumed to preserve globals, preserve unrelated execution state, retain memory, or release memory.

## Behavior

### Dependency prefix

The function begins with a long, straight-line sequence of indirect invocations. Most targets are formed from distinct control-flow-associated values plus 0xFFE; the first target instead depends on inherited control-flow state.

Invocation order is significant. Empty represented argument lists do not imply absence of implicit inputs or side effects. Ignored results do not make calls removable. Calls remain distinct even when their represented arguments match.

Arguments include shifted low result words, high result words, masked fields, duplicated values, and explicit zeroes. Masks select fields of several widths, including 24, 22, 20, 19, and 17 bits. These selections do not establish lengths, identifiers, signed ranges, or object types.

Some inputs are retained across intervening calls; others come from unresolved post-call state. Those categories must not be conflated. A three-argument represented invocation does not establish a fourth argument.

Under 32-bit truncation, shifting a word left by eight and then logically right by eight retains its low 24 bits. Using a wider intermediate can change the result. Likewise, successive shifts can discard information before a subsequent right shift. Simplifying an argument to zero does not eliminate the dependency event receiving it.

### Memory-phase terminology

The following labels describe behavioral roles, not implementation identifiers:

| Role | Meaning |
|---|---|
| Primary base | A late result-derived word shifted left by 25 |
| Secondary base | Another late word multiplied by \(2^{25}\) |
| Selector | A late word shifted left by eight, masked with 0x7FFF, then logically shifted right by six |
| Small base | Twice the selector |
| Final prefix pair | Low and high words of the last captured 64-bit prefix result |
| Earlier loaded word | A word captured from an address based on the byte at fixed address 0x05 |
| Adjusted value | Four times the earlier loaded word, minus 0x96 |
| Computed base | Four times the adjusted value |
| Chain word | A later word reached through a byte-derived address and offset 0x74 |
| Doubled-chain base | Twice the chain word |
| Payload base | Four times the chain word |
| Loaded base | A word read from fixed address 0x087FBBBC before the repetitive block |

These values do not imply separate allocations.

Under truncating arithmetic, the selector equals four times the selector input’s low seven bits. It ranges from 0 through 508 in multiples of four; the small base ranges from 0 through 1016 in multiples of eight. Bases formed by shifting left by 25 have a zero low byte.

### Initial direct updates

The first direct updates are ordered around the final prefix pair. A word containing the primary base is stored at the high word plus 0x14. Primary-base offset 9 then receives the high word’s low byte. A word containing the secondary base is stored at 256 times the low word plus 0x54. Primary-base offset 9 is then overwritten with the primary base’s low byte.

The secondary-base word at offset 0x14 is cleared before a byte is read from secondary-base offset 5. Small-base offset 0x14 is cleared before that captured byte is stored, zero-extended, as a word at secondary-base offset 0x34. The word at secondary-base offset 0x14 is then captured.

Small-base offset 0x14 is cleared again, followed by two byte stores at small-base offset 0x15 using the captured word’s low byte. Aliasing can affect that captured word: the contract does not substitute zero merely because an earlier store cleared its nominal source.

The byte at fixed address 0x05 is subsequently read and zero-extended for address formation. After that read, fixed address 0x01 receives the small base’s low byte. Further operations update the byte-derived base at offsets 0x15 and 0x54, the secondary base at offset 0x11, and destinations selected by previously captured words.

The **earlier loaded word** is captured from byte-derived-base offset 0x54 before that location is overwritten. It supplies later scales, addresses, and stored values.

### Linked and overlapping updates

The next region interleaves word and byte updates with pointer-like reads. Significant characteristics include:

- Reads at offsets 4, 5, 0x14, 0x64, and 0x74 select later values and addresses.
- The word at small-base offset 0x74 is referenced twice in one linked assignment, as both a destination-base source and a stored-value source. These are represented read occurrences, not an established single cached read.
- Word stores at offset 0x14 overlap subsequent byte stores at offset 0x15.
- Repeated word and byte stores occur without cursor advancement.
- Fixed address 0x54 receives twice the earlier loaded word; fixed address 0x15 receives a base-derived byte.

Four and eight times the earlier loaded word are used repeatedly. A byte loaded from one computed address selects a word at offset 0x74, and further reads and intervening writes lead to the **chain word**. The latter supplies the doubled-chain base and payload base.

The chain traversal must not be collapsed into an immutable object graph. Byte sources and pointer-like words are re-read after writes that may alias them. No structure layout, disjointness, or stable pointee relationship is established.

The function then stores 0x3A through three distinct widths and destinations: a byte at the payload base, a halfword at eight times the chain word, and a word at payload-base offset 0x20.

### Constant replacement and loaded-base capture

Computed-base offset 0x20 receives four successive word values:

1. 0x20.
2. 0x2F.
3. A zero-extended byte read from computed-base offset 4.
4. 0x20 again.

The byte read occurs between the second and third word stores. Individual accesses remain relevant even where the final word is 0x20.

**After this replacement sequence, the loaded base is read as a word from fixed address 0x087FBBBC. Only afterward is word value 0x20 stored at fixed address 0x60.**

This is a captured base, not an unconditional later re-read of the global. Moving the read across the write at 0x60 is unsupported without additional memory guarantees.

### Initial four-write group and repeated suffix

The initial group and every suffix group have the same width pattern: word, byte, byte, word. Both address selection and the last word’s value distinguish the initial group from the suffix.

| Access within group | Initial group | Every suffix group |
|---|---|---|
| First word destination | Eight times the earlier loaded word, plus 0x54 | Eight times the adjusted value, plus 0x54 |
| First word value | Payload base | Payload base |
| Second access | Loaded-base offset 0x19 receives computed-base low byte | Same |
| Third access | Computed-base offset 0x11 receives loaded-base low byte | Same |
| Fourth word destination | Loaded-base offset 0x34 | Same |
| Fourth word value | Eight times the earlier loaded word | Eight times the adjusted value |

The adjusted value is four times the earlier loaded word minus 0x96, not the earlier loaded word itself. Neither difference may be discarded.

Suffix groups reuse captured values and computed addresses. They do not show an advancing array cursor, a refreshed loaded-base global, or a new chain traversal. All represented repeated accesses remain part of the behavior. Exact quantitative multiplicity is **documented_only** in this contract; no collection size is inferred from it.

### Captures around the fixed-address 0x3A write

After the repeated suffix, the following read/write boundary is established:

| Order | Access and captured role |
|---|---|
| Before the 0x3A write, first | Read a word at fixed address 0xA9; retain it as the fixed captured word |
| Before the 0x3A write, second | Read a word at payload-base offset 0x74; retain it as the payload captured word |
| Boundary write | Store the low byte of eight times the adjusted value plus 0x30 at fixed address 0x3A |
| After that write, first | Read a word at doubled-chain-base offset 0x14; retain it as the saved doubled-chain word |
| After that write, second | Read a word at computed-base offset 4; retain it as the saved computed word |

The two pre-write captures and two post-write captures are not interchangeable. Computed addresses may overlap 0x3A, so changing this boundary can change later stored values and terminal arguments.

The function subsequently writes computed-base low byte at doubled-chain-base offset 0x0D, byte 0x6C at computed-base offset 8, and loaded-base low byte at computed-base offsets 0x0D and 9. Doubled-chain-base offset 0x54 receives the doubled-chain base before the fixed-address 0x67 sequence.

### Separate reads of fixed address 0x67

Fixed address 0x67 receives the fixed captured word’s low byte. That stored byte is not an immutable source for all later copies.

There are three distinct subsequent reads:

- **First read:** after the word at doubled-chain-base offset 0x44 is captured, address 0x67 is read for the byte assignment to fixed address 0x21.
- **Second read:** after intervening computed-address stores and a word read at computed-base offset 0x40, address 0x67 is read again for a byte store at computed-base offset 9.
- **Third read:** after further byte and word stores and a word read at computed-base offset 0x54, address 0x67 is read again for another byte store at computed-base offset 9.

Intervening operations include stores at computed-base offsets 0x10, 9, and 0x44; doubled-chain-base offsets 1 and 9; and loaded-base offsets 0x44, 0x54, and 0x74. Their destinations may alias 0x67. Each copy therefore uses its own read’s value, not necessarily the originally written byte.

The captured word from doubled-chain-base offset 0x44 also supplies a byte at computed-base offset 0x10, a word at loaded-base offset 0x54, and a shifted byte at doubled-chain-base offset 1. The shift count is the computed base’s low eight bits. Its operand is presented as signed; signed right-shift behavior and counts beyond the word width remain **documented_only**.

Loaded-base offset 0x54 is subsequently overwritten with the computed base. The word read at computed-base offset 0x40 is later stored at computed-base offset 0x10, overlapping the earlier byte store. The saved computed word is stored at loaded-base offset 0x74.

### Final updates and terminal arguments

The word captured from computed-base offset 0x54 becomes another destination base. Its offset 0x0D receives the payload captured word’s low byte. Doubled-chain-base offset 0x54 is restored from the saved doubled-chain word.

A new word is read at computed-base offset 0x14. Its low byte is retained for a later store. Further updates use the payload captured word’s low byte at doubled-chain-base offset 0x11 and the newly selected destination base at computed-base offsets 9 and 0x44.

The final linked sequence has these dependencies and ordering constraints:

- A word read at doubled-chain-base offset 4 selects a halfword destination at twice that word; 0x65 is stored there.
- Only after that halfword store is a word read at the selected word’s offset 0x64. This becomes the final loaded word.
- The previously captured computed-base-offset-0x14 word supplies a byte at the other destination base’s offset 0x11; that base’s offset 0x54 then receives decimal 100.
- A word is captured at the selected word’s offset 0x74 after those stores.
- A further word is read at doubled-chain-base offset 0x64 before the remaining byte and word updates.
- The final explicit word store writes that further word at twice the final loaded word.

Terminal dependency U-0002 receives four represented arguments, in order:

1. 0x72.
2. The final loaded word from the selected word’s offset 0x64.
3. The saved doubled-chain word captured immediately after the 0x3A write.
4. The late word captured from the selected word’s offset 0x74.

These are designated captures, not permission to re-read their sources after later writes. A represented return follows the dispatch, but ordinary returning-call behavior is not established.

## Side effects

Direct effects include fixed low-address writes, computed-address writes, mixed-width overlap, repeated identical stores, and read-dependent destinations. Dependency effects are additional and unresolved.

Aliasing is unrestricted. Earlier writes may change later reads wherever their byte ranges overlap. Captured scalar values remain captured; distinct later reads remain distinct.

No atomicity, synchronization, rollback, or transaction boundary is shown. Repeated-access observability depends on the actual memory environment, but final-state equality alone does not establish equivalence to the represented sequence.

No local error result, validation branch, retry policy, exception handler, or recovery path is established. A faulting access, invalid target, or non-returning dependency may prevent subsequent effects. Earlier completed effects are not shown being undone.

## Dependencies

| Opaque reference | Scope | Established information |
|---|---|---|
| U-0001 | Prefix invocation family | Numerous ordered indirect sites with heterogeneous represented arguments and results |
| U-0002 | Terminal dispatch | Four represented arguments beginning with 0x72 |

U-0001 is a documentation grouping, not an assertion that its sites resolve to one function. Concrete target identities and dependency bodies are unavailable. No preservation, ownership, memory-management, or normal-return guarantee is assigned to either reference.

## Acceptance examples

These are conditional criteria, not runtime results.

### Width and selector

With ordinary byte-store semantics, storing 0x123456AB writes 0xAB. Under 32-bit truncation, selector input low bits 0x7F produce selector 508 and small base 1016; higher input bits do not affect either result.

### Initial group versus suffix

Under truncating arithmetic, if the earlier loaded word is 0x100, the adjusted value is 0x36A. The initial first-word destination is 0x854 and its fourth-word value is 0x800. A suffix group instead uses destination 0x1BA4 and fourth-word value 0x1B50.

### Capture boundary

If doubled-chain-base offset 0x14 overlaps fixed address 0x3A, its saved word must reflect the represented read after the 0x3A byte write. The fixed 0xA9 and payload-offset-0x74 words are captured before that write. Exact numeric effects depend on byte order and overlap.

### Fresh 0x67 reads

If an intervening computed-address store changes address 0x67 after the copy to 0x21, the next copy to computed-base offset 9 must use the later read’s value. Reusing the initial byte is acceptable only when additional memory conditions make the values equal.

### Overlapping stores

A byte store at offset 0x15 following a word store at offset 0x14 must be retained. The resulting word depends on byte order and the byte stored; it need not equal the earlier word.

### Interrupted execution

If a U-0001 invocation does not return, subsequent invocations, direct updates, and terminal dispatch are not reached. No completion or cleanup may be inferred.

## Uncertainties

The following remain **documented_only**:

- Application purpose, logical object types, and complete layouts.
- Actual dependency identities, interfaces, and side effects.
- Function-boundary accuracy and inherited-state meanings.
- Endianness, alignment, mappings, and device-access semantics.
- Signed overflow, signed high-bit shifts, and oversized variable shifts.
- Validity, extent, lifetime, and ownership of addressed storage.
- Exact quantitative multiplicity of the repeated suffix.
- Machine-level ordering within expressions containing multiple reads.
- Whether terminal dispatch returns or has additional successors.

**[INFERENCE]** Unusual target formation, low addresses, extensive repetition, and incomplete terminal control flow may indicate an imperfect static reconstruction. This does not justify removing represented effects or inventing cleaner application semantics.

## Evidence

This contract is based on static examination of the supplied representation, including its widths, constants, value dependencies, and access ordering. Prior prose and reviewer feedback are not independent evidence.

The supplied material directly supports the loaded-base read before the 0x60 write, the capture boundary around the 0x3A write, the separate reads of 0x67, and both initial-group/suffix differences.

No dependency-body inspection, instruction-level validation, implementation execution, or runtime testing has been performed. No snapshot hash or independently verified provenance is asserted.
