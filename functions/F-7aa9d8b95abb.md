<!-- Trusted provenance: F-7aa9d8b95abb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7aa9d8b95abb

## Purpose

F-7aa9d8b95abb is a side-effect-driven operation accepting one explicit integer. The supplied static representation shows an extended sequence of indirect dependency invocations, followed by computed-address and fixed-address memory mutations, then a final indirect transfer.

No domain-level purpose is established. Printable constants do not establish text output; field-shaped accesses do not establish a list, object model, or memory-management protocol.

This document distinguishes:

- **Established static evidence:** represented operations, widths supported by explicit accesses, and identified data relationships.
- **Inferred interpretation:** explicitly conditional machine-width arithmetic.
- **documented_only:** unresolved behavior or detail expressly outside this document’s specified contract.

**Coverage boundary:** this is not a complete execution-trace specification. It specifies selected dependency relationships, meaningful fixed-address accesses, and the ordered memory relationships described below. It does not enumerate the complete pre-mutation dependency sequence or every intervening computed-address operation in the scaled-mutation phase. Their omitted sequencing and dataflow are outside this document’s specified contract, not evidence that those operations are absent or reorderable.

All claims concern the supplied representation. Its correspondence to executable call boundaries and control flow has not been independently established.

## Interface

### Explicit input and result

The represented interface accepts one signed 32-bit integer and supplies no explicit return value.

The first indirect invocation, F-D001, receives three represented arguments:

| Position | Value |
|---|---|
| First | Original input |
| Second | Input shifted left by 8 bits |
| Third | Input shifted left by 14 bits |

No represented validation precedes that invocation. The target depends on entry-time control state, with a represented displacement of 0xFFE.

There is no success flag, error code, output-buffer declaration, or declared ownership-bearing parameter. Reaching the final return requires all preceding calls, accesses, and the final indirect transfer to complete and return.

### Implicit inputs and widths

Additional inputs include dependency results, secondary machine-result state, computed-address memory, fixed-address storage, and the unresolved final target. Equal explicit inputs need not produce equal effects.

The representation distinguishes:

- 8-bit byte accesses.
- 16-bit halfword accesses.
- 32-bit word accesses and integer values.
- 64-bit dependency results, often separated into low and high 32-bit words.

The logical split of a 64-bit result does not establish memory endianness. Byte stores retain the low eight bits. Explicit unsigned byte loads contribute values in 0–255.

**Important exception:** storage at fixed address 0x05 is converted to an unsigned integer, but its declaration is absent. That conversion does not establish an 8-bit load, an 8-bit storage object, or zero-extension from eight bits.

**Conditional arithmetic model:** formulas and examples involving wrapping use 32-bit results modulo \(2^{32}\). This is an inferred target-machine interpretation, not a portable guarantee for signed overflow, signed left shifts, or address wraparound. Signed right-shift behavior and excessive shift counts require a separately established execution model.

### Preconditions

Uninterrupted execution requires callable reached targets, accessible reached memory, acceptable alignment for each width, and valid lifetimes for dependency-produced and memory-loaded addresses.

These conditions are not visibly checked. Computed addresses may be zero, small, overlapping, or derived from numerical scaling. No object extent, allocation boundary, or separation between globals and computed storage is established.

## Behavior

### Dependency phase

The indirect invocations precede the first explicit data-memory store. Dependencies may nevertheless mutate memory before that store.

Established relationships include forwarding shifted 32-bit results; splitting 64-bit results; forwarding high words unchanged or shifted; reusing retained values across intervening invocations; and supplying explicit zeros or secondary machine-result values.

Selected masks and shifts extract or constrain numerical fields. They do not establish an external record format. An invocation represented without explicit arguments is not established to have no machine-state inputs. An ignored result does not make its invocation behaviorally irrelevant.

F-D002 denotes the unresolved collection of these intermediate call sites. This document does not specify their complete invocation count, argument sequence, or dataflow. It therefore does not promise complete dependency-order preservation.

### Memory-phase terminology

The following descriptive labels express numerical relationships, not object identities:

| Label | Meaning |
|---|---|
| **Anchor** | A dependency-produced 32-bit value multiplied by \(2^{25}\) |
| **Shifted base** | A retained dependency-result low word shifted left by 25 |
| **Retained word** | Another retained dependency result shifted left by 8 |
| **Index** | A later result shifted left by 8, masked by 0x7FFF, then shifted logically right by 6 |
| **Small base** | Twice the index |
| **Final pair** | Low and high words of the last represented 64-bit result before direct stores |
| **Global-derived base** | The unsigned-integer conversion of fixed-address storage at 0x05 |

Under the conditional 32-bit model, the index is four times its source’s low seven bits: 0–508 in multiples of four. The small base is 0–1016 in multiples of eight. These ranges are numerical, not accessibility guarantees.

The global-derived base has no established eight-bit range. Later references to it must not be interpreted as references to a necessarily byte-derived address.

### Opening writes and captured state

The opening stores have this represented order:

1. A word at the final pair’s high word plus 0x14 receives the shifted base.
2. A byte at shifted base plus 0x09 receives the low byte of that high word.
3. A word at 256 times the final pair’s low word plus 0x54 receives the anchor.
4. The byte at shifted base plus 0x09 receives the low byte of the shifted base.

The two byte writes are distinct effects. Under wrapping 32-bit shift arithmetic, the second writes zero; this does not eliminate the first.

Next, anchor plus 0x14 is cleared as a word. An unsigned byte is captured from anchor plus 0x05. The small-base word at 0x14 is cleared, and the captured byte is stored, zero-extended, as a word at anchor plus 0x34. Only then is the anchor’s 0x14 word read and retained as the **captured anchor field**.

Consequently, the captured anchor field is not unconditionally zero: intervening stores may overlap it. The small-base 0x14 word is cleared again, followed by two byte writes of the captured anchor field’s low byte at small base plus 0x15.

### Early fixed-address access and replacement relationships

The conversion from fixed-address storage at **0x05** occurs before an **8-bit write at 0x01** containing the small base’s low byte. The global-derived base is retained after that conversion; subsequent accesses do not imply a fresh read of 0x05.

After the 0x01 write, a byte at global-derived base plus 0x15 receives the index’s low byte. A byte at anchor plus 0x11 receives the retained word’s low byte, and a word at captured anchor field plus 0x54 receives the retained word. The anchor-plus-0x11 byte is then overwritten with zero.

The previous word at global-derived base plus 0x54 is captured before that field receives the captured anchor field. Call this previous word the **previous link**. The small-base 0x34 word subsequently receives the index.

Further effects include a word loaded from anchor plus 0x74 becoming another base; writes through that base; and repeated self-valued word stores at previous link plus 0x24. These computed-address effects are not exhaustively sequenced here.

One represented store uses two reads of small base plus 0x74: one contributes the destination base, and the other contributes the word value. They are separate represented reads. Their within-expression evaluation order is not independently established.

A word at small base plus 0x14 receives the anchor-producing dependency value shifted left by 26. Then a **32-bit write at fixed address 0x54** receives twice the previous link. The small-base 0x14 word subsequently receives the previous link twice.

Two byte writes at small base plus 0x15 receive the low byte of four times the previous link. An **8-bit write at fixed address 0x15** then receives the small base’s low byte, before the following word update at four times the previous link plus 0x54.

### Scaled mutations and constants

For this phase, define:

- **Fourfold link:** four times the previous link.
- **Eightfold link:** eight times the previous link.
- **Doubled field base:** twice a word read from small base plus 0x74.
- **Selected base:** a later word obtained through an unsigned-byte-indexed offset-0x74 read.
- **Saved base:** twice the selected base.
- **Retained scaled base:** four times the selected base.
- **Adjusted value:** fourfold link minus 0x96.
- **Adjusted base:** four times the adjusted value.

These labels describe retained numerical values. They do not authorize combining separately timed reads.

The phase uses byte writes at offsets including 0x09, 0x0D, and 0x15, and word accesses at offsets including 0x04, 0x14, 0x34, 0x44, 0x54, 0x64, and 0x74. Some offset-0x74 reads use a base obtained from an explicitly unsigned byte load. Unlike the global-derived base from 0x05, those particular byte-derived inputs are bounded by 255.

Two byte reads from the same retained base’s offset-0x05 location are separated by writes. The later read can observe a different value. The selected base is obtained using the later byte value.

The selected base determines three constant destinations, in order:

- An 8-bit value 0x3A at four times the selected base.
- A 16-bit value 0x003A at eight times the selected base.
- A 32-bit value 0x0000003A at four times the selected base plus 0x20.

The adjusted-base word at 0x20 then receives 0x20, followed by 0x2F. A byte read from adjusted base plus 0x04 supplies the next word value through zero-extension. A final word store at adjusted base plus 0x20 writes 0x20 again.

The complete intervening scaled-mutation sequence is not enumerated. The specified constants and ordering do not constitute a complete trace of this phase.

### Global pointer capture and repeated writes

After the final adjusted-base-plus-0x20 store, a **32-bit read at fixed address 0x087FBBBC** supplies a retained numerical base, called the **global pointer base**. The read does not establish ownership, pointee type, or accessibility.

A **32-bit write at fixed address 0x60** then stores 0x20, before the repeated-store region begins.

The first four-store group has these ordered effects:

- A word at eightfold link plus 0x54 receives the retained scaled base.
- A byte at global pointer base plus 0x19 receives the adjusted base’s low byte.
- A byte at adjusted base plus 0x11 receives the global pointer base’s low byte.
- A word at global pointer base plus 0x34 receives the eightfold link.

Subsequent represented groups retain the two byte effects, but their first destination is eight times the adjusted value plus 0x54, and their last value is eight times the adjusted value. Thus both the first destination formula and the last value distinguish the opening group from the later groups.

The representation contains many successive groups. Their exact count is not enumerated by this contract. Repetition is established; a fill operation, delay, or removable redundancy is not.

### Final phase: alias-sensitive captures

The final phase begins with this specific interleaving:

1. Read a **32-bit word at fixed address 0xA9**.
2. Read the retained scaled base’s offset-0x74 word.
3. Write an **8-bit value at fixed address 0x3A**, retaining the low byte of eight times the adjusted value plus 0x30.
4. Read the saved base’s offset-0x14 word.
5. Read the adjusted base’s offset-0x04 word.

The 0x3A write precedes both latter reads. If its address overlaps either field, their captured values reflect that intervening write. Grouping all four reads before the write is not equivalent.

Call these captured values the **fixed word**, **scaled field**, **saved field**, and **adjusted field**, respectively.

### Final phase: byte globals and field replacement

Following those captures, byte writes affect saved base plus 0x0D and adjusted base plus 0x08, 0x0D, and 0x09. Their represented values are, respectively, the adjusted base’s low byte, 0x6C, and the global pointer base’s low byte for both remaining destinations. A word at saved base plus 0x54 receives the saved base itself.

An **8-bit write at fixed address 0x67** then receives the fixed word’s low byte. Next, the saved base’s offset-0x44 word is read. Only after that read does an **8-bit read from fixed address 0x67 supply an 8-bit write to fixed address 0x21**.

This copy is not specified as simply writing the fixed word’s original low byte: the intervening read may have environmental effects, and actual fixed/computed-address overlap is unresolved.

The captured offset-0x44 value supplies a byte store at adjusted base plus 0x10 and a word store at global pointer base plus 0x54. A byte at saved base plus 0x01 receives the low byte of that value shifted right as a represented signed integer, using the adjusted base’s low eight bits as the count. The global-pointer-base 0x54 word is then overwritten with the adjusted base.

Subsequent relationships include:

- Capturing adjusted base plus 0x40 before copying that word to adjusted base plus 0x10.
- Writing the adjusted field to global pointer base plus 0x74.
- Writing the saved base to global pointer base plus 0x44.
- Two later byte reads from fixed address 0x67, each supplying its own byte write at adjusted base plus 0x09.
- Writing the fixed word to adjusted base plus 0x44, before later replacing that field.
- Restoring the saved field to saved base plus 0x54 after intervening mutations.

Between the two later 0x67 reads, the operation writes saved base plus 0x09 and adjusted base plus 0x44, then captures the word at adjusted base plus 0x54. That captured word becomes the **late destination base**.

After the second 0x67-derived write, the scaled field’s low byte is written at late destination base plus 0x0D. The saved-field restoration follows. A word at adjusted base plus 0x14 is then captured before the scaled field’s low byte is written at saved base plus 0x11. Further writes replace adjusted base plus 0x09 and 0x44 using the late destination base.

### Terminal accesses and transfer

A word read at saved base plus 0x04 supplies a **terminal base**. A 16-bit store at twice that base writes 0x0065 before the terminal base’s offset-0x64 word is read.

The earlier captured adjusted-base 0x14 word supplies a byte at late destination base plus 0x11. A word at late destination base plus 0x54 receives decimal 100. The terminal base’s offset-0x74 word is then captured.

A separate word read at saved base plus 0x64 supplies another destination base. After a byte update at saved base plus 0x09, that destination’s 0x54 word receives the captured terminal offset-0x64 value. A word at twice that captured value receives the destination base.

F-D003 then receives four represented arguments, in order:

1. 0x72.
2. The captured terminal offset-0x64 value.
3. The saved field.
4. The captured terminal offset-0x74 word.

The represented return is reached only if F-D003 returns.

## Side effects

Direct effects include byte, halfword, and word writes to computed and fixed addresses. Dependencies may have additional effects.

Ordering claims apply to the relationships expressly specified above. They do not imply that omitted dependency calls, intermediate overwrites, or repeated groups have been completely specified.

No atomicity, isolation, rollback, synchronization, or disjointness guarantee is established. Intermediate values and repeated accesses may matter through aliasing or environmental observation. A final-state-only interpretation is insufficient for the specified overwrite sequences.

No explicit allocation or release is identifiable. Unknown dependencies may allocate, release, retain arguments, transfer ownership, or invalidate storage. No global-preservation or lifetime guarantee is assumed.

No explicit error result, null check, bounds check, recovery path, or diagnostic contract is represented. Invalid targets or accesses need not produce a clean rejection. Earlier effects may remain if execution stops.

## Dependencies

These are document-local opaque references, not verified published identities:

| Reference | Role |
|---|---|
| F-D001 | First indirect invocation; receives the explicit input and two shifted forms |
| F-D002 | Unresolved collection of intermediate indirect call sites |
| F-D003 | Final indirect transfer with four represented arguments |

F-D002 does not denote one proven common callee. For every dependency, actual calling convention, memory effects, global preservation, ownership, retention, failure modes, reentrancy, and return guarantees remain **documented_only**.

## Acceptance examples

These are conditional obligations, not executed tests.

- **Input forwarding:** with input 1 and applicable 32-bit shift semantics, F-D001 receives 1, 256, and 16384, without preceding represented validation.
- **Index boundaries:** source low-seven-bit values 0 and 127 produce index values 0 and 508, and small-base values 0 and 1016. Successful memory access is not implied.
- **Unresolved global width:** if the actual 0x05 storage and conversion yield 0x105, the retained global-derived base is 0x105, not an assumed truncation to 0x05.
- **Intermediate overwrite:** with accessible disjoint destinations, shifted base plus 0x09 first receives the final high word’s low byte and later receives zero under the conditional wrapping model. Both writes belong to the specified trace.
- **Aliasing-sensitive capture:** if fixed address 0x3A overlaps the saved-base 0x14 field, the saved-field capture occurs after that byte write. Acceptance must use the post-write memory state.
- **Fixed-byte copy:** the copy into 0x21 reads 0x67 after the saved-base 0x44 read. Replacing it with an earlier cached byte is not justified unconditionally.
- **Width-sensitive constants:** the 0x3A stores occupy one, two, and four bytes; the terminal 0x65 store occupies two bytes.
- **Dynamic shift:** a count outside the shifted value’s established width requires a separately established target rule. Automatic count masking is not assumed.
- **Nonreturning dependency:** a nonreturning intermediate invocation prevents subsequent direct accesses on that path. A nonreturning F-D003 prevents the represented final return.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and valid input range.
- Executable accuracy of represented types, calls, and final control transfer.
- Complete dependency sequencing and omitted scaled-phase dataflow.
- Storage width and conversion details for fixed address 0x05.
- Target endianness, alignment, overflow, and shift rules.
- Actual alias relationships, memory mappings, and access observability.
- Exact repeated-group count as a specified contractual quantity.
- Dependency ownership, lifetime, global-state, and failure behavior.
- Fault delivery and behavior after partial completion.

Explicit fixed-address operations are established despite unresolved aliasing. Conversely, an unsigned conversion alone does not establish the source storage width.

## Evidence

The evidence is the supplied static representation, evaluated independently of the prior draft and feedback. Comments and warnings are not independent confirmation.

Supported claims include the explicit input, selected dependency transformations, explicit access widths, identified fixed-address operations, specified interleavings, repeated stores, and final four-argument transfer. Arithmetic consequences using wrapping are conditional inferences.

No implementation access, executable inspection, runtime tests, smoke runs, or observed execution traces have been performed. Acceptance examples are prospective criteria, not verification results.
