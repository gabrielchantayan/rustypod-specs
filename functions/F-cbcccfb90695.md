<!-- Trusted provenance: F-cbcccfb90695; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cbcccfb90695

## Purpose

F-cbcccfb90695 performs an ordered sequence of indirect invocations, transforms values obtained through their result channels, and then reads and modifies memory through fixed and computed addresses. Its final represented action is an unresolved indirect transfer supplied with four arguments.

No application-level purpose is established. Repeated field-like offsets and character-like constants do not establish initialization, serialization, formatting, parsing, or object management.

This contract distinguishes:

- **Established static evidence:** access widths, supplied values, dependencies, and ordering visible in the supplied representation.
- **Inferred intent:** interpretations that are plausible but not established.
- **documented_only:** unresolved behavior for which this contract supplies no invented executable semantics.

Requirements are conditional on the supplied representation accurately describing the executable path. No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no declared result. Its effective inputs nevertheless include:

- Incoming continuation-related machine state used to construct the first invocation target.
- Another incoming word used in an early shifted argument.
- Primary and secondary result-channel values from indirect invocations.
- Memory contents at fixed and computed addresses.
- The unresolved final transfer target.

A conventional parameterless invocation is therefore not a complete entry contract. The required calling convention and entry machine state are **documented_only**.

There is no established scalar return value. Observable outputs are invocation order, supplied arguments, direct memory effects, and the final transfer. A represented return after that transfer does not establish that the target returns or that execution completes normally.

### Widths and representation

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword write | 16 bits |
| Word access, address, ordinary intermediate | 32 bits |
| Selected invocation result | 64 bits |

Selected 64-bit results are separated into low and high 32-bit portions. This establishes numeric decomposition, not memory byte order.

Byte and halfword stores supply the low eight and sixteen bits respectively. Explicit unsigned-byte reads are zero-extended when converted to words. These rules do not establish whether an access is aligned, mapped, atomic, or permitted.

Arithmetic examples below explicitly assume 32-bit bit-vector semantics where necessary. Signed-looking shifts, overflowing signed arithmetic, and conversion of computed integers into addresses are not silently assigned portable semantics.

### Preconditions and ownership

Uninterrupted execution requires every reached target to be callable and every reached address to support its access width. No visible validation establishes these conditions.

No allocation, release, reference-counting, ownership transfer, or object lifetime protocol is established. Unknown dependencies cannot be assumed to preserve globals, leave memory unchanged, retain arguments, or release memory.

## Behavior

### Invocation phase

The first phase is a long, visibly straight-line sequence of indirect invocations, without a represented conditional branch or loop controlling it.

The initial target is derived from incoming machine state plus displacement 0xFFE. Most later targets use embedded continuation-like values plus that displacement; some derivations begin with embedded address-valued references. Similar construction does not establish that different sites resolve to the same function.

Invocation sites supply zero through four explicit word-sized arguments. Some consume primary results, some consume represented 64-bit results, and others use secondary result-channel values without a complete prototype. A site with no explicit arguments does not establish that its target consumes no implicit machine inputs.

Argument construction includes:

- Left shifts, commonly by eight bits.
- High-word extraction from 64-bit results.
- Unsigned right shifts.
- Masks retaining low fields, including widths from 11 through 24 bits.
- Repetition of a transformed value in multiple argument positions.
- Explicit zero arguments.
- Values retained across intervening invocations.

Several intermediates are explicitly zeroed before further shifts. Under bit-vector semantics those transformations remain zero; the intervening invocations are still required effects.

There is no visible status-dependent error branch. Invocation order and retained-result dependencies cannot be replaced with independent calculations or reordered calls.

### Arithmetic vocabulary for the memory phase

The following descriptive quantities identify value relationships, not recovered types:

| Quantity | Relationship |
|---|---|
| **Shifted base** | A retained result word shifted left by 25 bits |
| **Scale seed** | A separately retained result word |
| **Scaled base** | Scale seed multiplied by 2²⁵ |
| **Compact index** | Another result shifted left by eight, masked to fifteen low bits, then shifted right by six |
| **Doubled index** | Twice the compact index |
| **Retained shifted word** | A later result shifted left by eight |
| **Terminal low/high words** | Portions of the final represented 64-bit invocation result |

Under 32-bit bit-vector semantics, the compact index ranges from 0 to 508 in multiples of four; the doubled index ranges from 0 to 1016 in multiples of eight. These bounds establish no accessible memory extent.

### Initial memory effects

The initial publication stores the shifted base as a word at terminal high word plus 0x14. It then stores the terminal high word’s low byte at shifted base plus 9, stores the scaled base at terminal low word multiplied by 256 plus 0x54, and overwrites shifted base plus 9 with the shifted base’s low byte.

Next, scaled base plus 0x14 receives a zero word, followed by an unsigned-byte read at scaled base plus 5. The doubled-index field at 0x14 receives zero before the byte is zero-extended into a word at scaled base plus 0x34. A word is then captured from scaled base plus 0x14. After another zero-word store at doubled index plus 0x14, the captured word’s low byte is stored twice at doubled index plus 0x15.

These effects remain ordered even where a value appears redundant. Aliasing may change what the captured word contains. In particular, its earlier zero store does not justify assuming that its later read necessarily yields zero.

The next fixed-address interaction is also ordered: the value at fixed address 0x05 is read and converted into a word used as an address base; fixed byte address 0x01 then receives the low byte of the doubled index. Only afterward does that loaded base plus 0x15 receive the compact index’s low byte.

Under the bit-vector premise, the shifted base’s low byte is zero. That arithmetic fact does not remove either preceding byte store or prove destination validity.

### Linked mutation and the remaining early fixed writes

The retained shifted word is written as a byte at scaled base plus 0x11, then as a word at the previously captured word plus 0x54. The byte field at scaled base plus 0x11 is subsequently cleared.

The routine captures the word at the fixed-0x05-derived base plus 0x54 and replaces that field with the previously captured word. Call the captured, displaced value the **displaced word**. The doubled-index field at 0x34 receives the compact index.

Further accesses traverse words at offsets 0x74, 0x64, and 4, and update fields at 0x14, 0x24, 0x34, 0x44, and 0x54. Destinations include values loaded through other values. One expression uses the doubled-index offset-0x74 field both to form a destination and to supply its stored value; the representation does not independently establish operand-read evaluation order within that expression.

Two fixed-address writes require preservation among these computed writes:

- The doubled-index field at 0x14 first receives the scale seed shifted left by 26. Fixed word address **0x54 then receives the displaced word shifted left by one**. Only afterward does doubled index plus 0x14 receive the displaced word, twice.
- The doubled-index byte field at 0x15 then receives the low byte of four times the displaced word, twice. **After those duplicated stores, fixed byte address 0x15 receives the low byte of the doubled index.**

Thus fixed address 0x54 is not merely another name for a computed field. Its write occurs between particular computed stores. Similarly, fixed byte 0x15 is an additional store after the duplicated computed offset-0x15 stores, not a description of their final value.

The remaining traversal repeatedly uses four and eight times the displaced word. It also reads an unsigned byte at offset 5 and treats that byte’s numeric value as a base for a word read at offset 0x74. Separate byte reads at the same field must remain separate: intervening writes may overlap their source.

### Constant publication and repeated writes

For the later regions, define:

- **Quadrupled base:** four times the displaced word.
- **Adjusted quantity:** quadrupled base minus 0x96.
- **Adjusted base:** four times the adjusted quantity.
- **Selected word:** the word obtained through the later byte-based offset-0x74 traversal.
- **Double-selected base:** twice the selected word.
- **Quad-selected base:** four times the selected word.
- **Captured global base:** a separately loaded global word.

The constant 0x3A is supplied to a byte store at quad-selected base, a halfword store at eight times the selected word, and a word store at quad-selected base plus 0x20.

Adjusted base plus 0x20 receives four word stores in order: 0x20, 0x2F, the zero-extended byte freshly read at adjusted base plus 4, and 0x20 again. The captured global base is loaded before fixed word address 0x60 receives 0x20.

The following unrolled publication region uses two captured byte values: adjusted base’s low byte and captured global base’s low byte. Each recurring group writes:

- Quad-selected base as a word at an eight-times-scaled destination plus 0x54.
- Adjusted base’s low byte at captured global base plus 0x19.
- Captured global base’s low byte at adjusted base plus 0x11.
- The eight-times-scaled quantity at captured global base plus 0x34.

The initial group uses eight times the displaced word. Later groups use eight times the adjusted quantity. Group order and repeated stores must not be collapsed into final field values.

The exact number of represented repeated groups is **documented_only** in this contract; no numeric count is asserted. This is a static-description limitation, not evidence of a runtime loop or variable iteration count.

### Ordered final mutation region

The transition out of the repeated region has a significant intervening fixed write. The routine first captures the word at fixed address **0xA9**, then captures a word at **quad-selected base plus 0x74**. It next writes fixed byte address **0x3A**, supplying the low byte of eight times the adjusted quantity plus 0x30. **Only after that byte store** does it capture words at **double-selected base plus 0x14** and **adjusted base plus 4**.

The offset-0x14 capture is retained for the final transfer. These reads cannot be grouped ahead of the fixed-0x3A write: that write may overlap either later read.

The next publications place adjusted base’s low byte at double-selected base plus 0x0D, 0x6C at adjusted base plus 8, and captured global base’s low byte at adjusted base plus 0x0D and plus 9. Double-selected base plus 0x54 receives double-selected base itself.

Fixed byte **0x67** then receives the low byte of the captured fixed-0xA9 word. That captured word and the memory byte at 0x67 are distinct subsequent value sources:

- After a word read at double-selected base plus 0x44, the byte at **0x67 is reread** to supply fixed byte address **0x21**.
- Later, **another read of 0x67** supplies a byte store at adjusted base plus 9.
- After intervening computed writes and a word read at adjusted base plus 0x54, **a further read of 0x67** supplies a second byte store at adjusted base plus 9.

The two computed destinations do not unconditionally receive the captured fixed word’s original low byte. Intervening computed writes may overlap 0x67. Even though both destinations are adjusted base plus 9, their supplied values come from distinct reads.

Between those rereads, the captured offset-0x44 word supplies a byte at adjusted base plus 0x10 and a word at captured global base plus 0x54. It also supplies the operand of a variable right shift whose low byte is written at double-selected base plus 1. The count is adjusted base’s low byte.

The shifted operand is represented as a **signed 32-bit integer**. For a negative operand, right-shift semantics remain **documented_only even for an in-range count**. Logical zero-filling is not established. Counts outside the supported width range have separately unresolved semantics; neither count masking nor a zero result is assumed.

Captured global base plus 0x54 is then replaced with adjusted base. A word read at adjusted base plus 0x40 is later written at adjusted base plus 0x10, overwriting the earlier byte field there. The earlier captured adjusted-base offset-4 word is stored at captured global base plus 0x74; captured global base plus 0x44 receives double-selected base.

Between the first and second computed stores supplied by rereads of 0x67, double-selected base plus 9 receives adjusted base’s low byte, and adjusted base plus 0x44 receives the **full captured fixed-0xA9 word**. A word is then loaded from adjusted base plus 0x54 and retained as the **late destination base**.

After the second reread-based store, late destination base plus 0x0D receives the low byte of the earlier quad-selected offset-0x74 capture. Double-selected base plus 0x54 is restored from its retained offset-0x14 capture. A new word is read at adjusted base plus 0x14. Further stores publish the offset-0x74 capture’s low byte at double-selected base plus 0x11 and the late destination base at adjusted base plus 9 and plus 0x44, using byte and word widths respectively.

### Completion boundary

A word loaded from double-selected base plus 4 becomes the **final loaded base**. A halfword 0x65 is written at twice that value, followed by a word read at final loaded base plus 0x64.

The recent adjusted-base offset-0x14 capture supplies a byte at late destination base plus 0x11; late destination base plus 0x54 receives the word value 100. A word is then read at final loaded base plus 0x74, followed by another word read at double-selected base plus 0x64.

The final loaded base’s low byte is stored at double-selected base plus 9. The last offset-0x64 capture becomes a destination base whose field at 0x54 receives the final-loaded-base offset-0x64 value. That last capture is also stored as a word at twice the final-loaded-base offset-0x64 value.

The final indirect transfer receives, in order:

1. 0x72.
2. The word read at final loaded base plus 0x64.
3. The retained word captured at double-selected base plus 0x14 immediately after the fixed-0x3A store.
4. The word read at final loaded base plus 0x74.

## Side effects

Direct effects include byte, halfword, and word writes; fixed low-address accesses; computed traversal; overwritten fields; and duplicated stores. Observed field offsets include 1, 4, 5, 8, 9, 0x0D, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These offsets do not establish one unified structure layout.

Fixed storage includes writes at 0x01, 0x15, 0x21, 0x3A, 0x54, 0x60, and 0x67, and reads at 0x05, 0x67, and 0xA9. Fixed and computed accesses may overlap.

No atomicity, transaction, rollback, synchronization, or reentrancy guarantee is established. No local error-reporting mechanism is visible. Invalid accesses or targets are not converted into a documented status result; partial mutation may precede interruption.

Unknown callees may introduce additional effects.

## Dependencies

Only F-cbcccfb90695 has an established function identity.

- **F-opaque-001:** entry-state-derived invocation role.
- **F-opaque-002:** intermediate invocation roles.
- **F-opaque-003:** final indirect-transfer role.

These documentary IDs do not resolve target identities. F-opaque-002 does not imply a shared implementation across invocation sites.

Prototypes, implicit inputs, preservation rules, ownership obligations, errors, and termination behavior are **documented_only**.

## Acceptance examples

These are conditional criteria, not executed tests.

1. **Result decomposition.** Given high word 0x89ABCDEF and low word 0x12345678, a low-word shift left by eight supplies 0x34567800 under 32-bit bit-vector semantics; an unchanged high-word argument remains 0x89ABCDEF.

2. **Mask placement.** Retaining the low 24 bits of 0xFF123456 before shifting left by six yields 0x048D1580.

3. **Fixed early stores.** If the doubled index is 0x108, both fixed byte stores at 0x01 and, later, 0x15 supply 0x08. The first follows the fixed-0x05 read; the second follows the duplicated computed byte stores. Their separation remains observable.

4. **Intervening fixed word.** If the displaced word is 0x12345678 and bit-vector semantics apply, fixed word 0x54 receives 0x2468ACF0 between the scale-seed-derived computed offset-0x14 store and the subsequent displaced-word stores.

5. **Late fixed-write aliasing.** If fixed byte 0x3A overlaps a subsequent offset-0x14 or offset-4 read, that read must reflect the preceding write according to target memory rules. A model that captures both words before the fixed write is unacceptable.

6. **Fresh fixed-byte reads.** If a computed write changes address 0x67 between its two later rereads, the corresponding adjusted-base offset-9 stores use their respective newly read values, not a cached low byte from fixed word 0xA9.

7. **Signed shift boundary.** An in-range count does not by itself authorize a logical interpretation of a negative signed operand. Excessive counts require an additional semantics premise independently.

8. **Partial failure and transfer.** An intermediate fault implies no rollback requirement. If all preceding operations complete, F-opaque-003 receives the four stated argument relationships; its return remains a separate premise.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete entry convention.
- Resolved dependency identities and prototypes.
- Whether represented 64-bit results are aggregate returns or paired channels.
- Executable signed-overflow, signed-left-shift, and address-conversion semantics.
- Negative signed-operand right-shift semantics, including in-range counts.
- Excessive variable-shift-count behavior.
- Byte order, alignment, mapping, and fault behavior.
- Object extents, alias exclusions, ownership, and lifetime.
- Numeric count of the unrolled publication groups in this contract.
- Additional callee effects and final-target return behavior.

Structured-state manipulation or formatting is **[INFERENCE]**, not an accepted application-level interpretation.

## Evidence

This contract is based solely on static inspection of the supplied representation. Prior prose, comments, and reviewer statements are not independent execution evidence.

Static support establishes the invocation dependencies, access widths, supplied-value relationships, fixed-address effects, ordered rereads of 0x67, intervening fixed-0x3A store, signed representation of the variable-shift operand, and final four-argument transfer.

Arithmetic examples are conditional deductions, not observations. No independent implementation access, runtime tests, memory traces, fault experiments, target-resolution checks, or independently verified provenance are asserted.
