<!-- Trusted provenance: F-e16dba02a23c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e16dba02a23c

## Purpose

F-e16dba02a23c invokes a long sequence of unresolved indirect dependencies, transforms returned and secondary-register bit patterns, performs ordered memory updates, and invokes an unresolved final continuation.

The supplied static representation establishes no application-level purpose. Character-like constants do not establish formatting or textual output. Offset-based accesses do not establish an object model, collection invariant, allocation boundary, or ownership protocol.

This contract distinguishes:

- **Established static evidence:** displayed value relationships, access widths, and ordering.
- **Conditional interpretation:** consequences requiring an explicitly stated arithmetic or memory-model assumption.
- **documented_only:** unresolved behavior that must not be replaced with guessed semantics.

Successful execution is not guaranteed for arbitrary arguments, dependency results, or memory contents.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | Signed 32-bit quantity | Forwarded unchanged to the first indirect invocation and also supplied shifted left by six bits. |
| Second argument | 32 opaque bits | Forwarded unchanged to the first indirect invocation. |

Neither explicit argument is directly dereferenced in the displayed body. Dependencies may nevertheless interpret either argument as an address.

### Implicit inputs

Execution also depends on entry linkage state, embedded executable references, dependency results, unresolved secondary-register values, fixed globals, and memory reached through computed addresses.

Some dependency results are represented as combined 64-bit quantities. This representation does not independently establish the actual calling convention or whether the two halves constitute one logical return value.

### Outputs and completion

No explicit return value, status code, error object, or success flag is established. Observable results are dependency interactions, direct memory accesses, and the final invocation.

A return is displayed after the final invocation. Whether the underlying transfer returns normally, dispatches elsewhere, faults, or never returns is **documented_only**.

### Preconditions

Every reached indirect target must be executable under its actual calling convention. Every reached memory access must be valid for its width, alignment requirements, and address.

The access set includes low fixed addresses, potentially unaligned words, and addresses derived from loaded values and truncated arithmetic. Conventional heap-pointer assumptions are insufficient. No visible bounds, null, alignment, or target-validation checks enforce these preconditions.

## Behavior

### Arithmetic and access conventions

The representation distinguishes bytes, 16-bit halfwords, 32-bit words, and combined 64-bit results. Explicit unsigned-byte dereferences produce values from 0 through 255 when widened to 32 bits. Byte stores retain eight bits; halfword stores retain sixteen.

Unsigned combined-result shifts by 34, 36, and 44 bits select the upper result word and logically shift it by 2, 4, and 12 bits, respectively. Other transformations retain masked fields and apply fixed shifts.

Many address calculations use quantities represented as signed 32-bit integers. Their overflow and signed-left-shift semantics are not independently established.

Where this contract gives **conditional 32-bit bit-vector consequences**, arithmetic discards bits above bit 31, and computed addresses use the resulting 32-bit pattern. This is an interpretation, not machine-level verification.

Under that interpretation:

- Successive shifts discard information; reversing a shift does not generally restore the original value.
- Two successive left shifts can yield zero even when each individual count is below 32.
- Shifting a word left by 25 preserves only its original lowest seven bits.
- The low byte of that shifted word is zero.

Endianness, unaligned-access support, and fault behavior remain unresolved.

### Dependency-driven phase

All displayed indirect invocations preceding the first direct store execute in a straight-line sequence without a visible input-dependent branch, retry, or error check.

The first invocation receives the original first argument, the original second argument, and the first argument shifted left by six bits, in that order. Its target is derived from entry linkage state. Later targets are derived from embedded executable references.

Subsequent invocations consume combinations of lower and upper result words, retained earlier results, shifted or masked values, literal zeros, and unresolved secondary-register contents. A recurring relationship forwards the lower result word shifted left by eight bits, the upper word unchanged, and another shifted form of the lower word. Some invocations duplicate a value across argument positions.

Calls displaying no arguments are not established as having no implicit inputs. Ignored results do not establish purity. Dependency effects may change globals or memory subsequently accessed by the direct-memory phase.

### Opening memory updates

The following descriptive terms identify value relationships, not implementation identifiers:

- **Shifted base:** a dependency-supplied word shifted left by 25 bits.
- **Scaled base:** a separately supplied word multiplied by 2²⁵.
- **Selector:** a dependency result shifted left by eight bits, masked with 0x7FFF, then logically shifted right by six bits.
- **Doubled selector:** twice the selector.
- **Opening result pair:** the combined result immediately preceding the first direct store.

Conditionally, the selector is a multiple of four between 0 and 508; its doubled value is a multiple of eight between 0 and 1,016.

The opening updates preserve these observable relationships:

- A word at offset 0x14 from the upper opening-result word receives the shifted base before a byte at shifted base plus nine receives the low byte of that upper word.
- A word at offset 0x54 from 256 times the lower opening-result word receives the scaled base before the same shifted-base byte destination is overwritten with the low byte of the shifted base.
- A word at scaled base plus 0x14 is cleared before an explicit unsigned byte is read at scaled base plus five.
- The doubled-selector word at offset 0x14 is cleared before the widened byte is stored as a word at scaled base plus 0x34.
- The scaled-base word at offset 0x14 is then read and retained. Another clearing store at doubled selector plus 0x14 precedes two byte writes at doubled selector plus 0x15, each carrying the low byte of that retained word.

The byte destination at offset 0x15 overlaps the four-byte region beginning at offset 0x14. Endianness affects its significance within a word, not the overlap itself.

### Early fixed-global relationships and linked updates

The function next obtains the value associated with fixed location 0x05 and converts that value to an unsigned 32-bit quantity for address calculations. **The original access width and extension behavior are unresolved:** the supplied material omits the global’s declaration. This is not established as an unsigned-byte read.

After obtaining that value, the function writes the low byte of the doubled selector to fixed address 0x01. It then writes the low byte of the selector at offset 0x15 from the converted global value.

A word at offset 0x54 from that converted value is read before being replaced with the previously retained scaled-base word. Call the old word **the saved link**. Its saved value, rather than a later reread of the replaced location, drives subsequent scaling and address calculations.

Further updates combine words loaded at offsets 0x04, 0x14, 0x44, 0x54, 0x64, and 0x74 with byte writes at offsets 0x09, 0x0D, 0x11, and 0x15. Established effects include self-referential word stores at offsets 0x24 and 0x14, repeated stores to unchanged destinations, and explicit unsigned-byte reads whose widened values become address bases.

Two additional fixed writes have established values and positions:

| Fixed destination | Width | Value and ordering |
|---|---:|---|
| 0x54 | 32 bits | The saved link shifted left by one bit. This occurs between successive writes to the doubled-selector word at offset 0x14. |
| 0x15 | 8 bits | The low byte of the doubled selector. This follows two byte writes at doubled selector plus 0x15 carrying the low byte of four times the saved link. |

These fixed locations are actual represented accesses, not established sentinels or conventional null-object fields.

### Constant region and retained global base

For the remaining description:

- **Fourfold base** is four times the saved link.
- **Adjusted value** is the fourfold base minus 0x96.
- **Adjusted base** is four times the adjusted value.
- **Selected link** is a later word loaded at offset 0x74 from a widened explicit byte read.
- **Doubled link** is twice the selected link.
- **Fourfold link** is four times the selected link.

The function stores 0x3A as a byte at the fourfold link, as a halfword at eight times the selected link, and as a word at fourfold link plus 0x20.

At adjusted base plus 0x20, the ordered word values are 0x20, 0x2F, a freshly read unsigned byte from adjusted base plus four widened to 32 bits, and 0x20.

**After these computed-address effects, the function reads the 32-bit global at 0x087FBBBC and retains its value as the repeated-region base. Only after that read does it store the 32-bit value 0x20 at fixed address 0x60.**

This ordering is significant. Earlier computed stores may alias the global before its read. The later 0x60 store cannot be treated as preceding that read, and neither it nor subsequent aliasing writes replace the retained base with a fresh global value.

### Repeated update region

An initial four-write group has these relationships, in order:

1. A word at eight times the saved link plus 0x54 receives the fourfold link.
2. A byte at repeated-region base plus 0x19 receives the low byte of the adjusted base.
3. A byte at adjusted base plus 0x11 receives the low byte of the repeated-region base.
4. A word at repeated-region base plus 0x34 receives eight times the saved link.

The subsequent explicitly repeated groups use eight times the adjusted value both for the first destination’s base and for the last stored word. The middle byte relationships remain unchanged, and the first stored word remains the fourfold link.

The initial and subsequent groups therefore differ in both the first word destination and the last word value. No advancing destination or traversal over distinct elements is established. The exact repetition count is **documented_only** here; the repeated accesses must not be collapsed into a single final-state update.

### Final fixed-global interactions

After the repeated region, the function saves the 32-bit word at fixed address 0xA9. It then saves a word at fourfold link plus 0x74 before writing fixed byte location 0x3A.

The byte written to 0x3A has an arithmetic relationship, not merely a literal destination: it is the byte conversion of eight times the byte-converted adjusted value, plus 0x30. Under the conditional bit-vector interpretation, this is the low byte of eight times the adjusted value plus 0x30, equivalently the low byte of 32 times the saved link plus 0x80. It is not necessarily 0x3A.

Words at doubled link plus 0x14 and adjusted base plus four are then saved. Several computed writes follow, including byte 0x6C at adjusted base plus eight and a self-value word at doubled link plus 0x54.

The subsequent fixed-global interactions are:

| Interaction | Established relationship and ordering |
|---|---|
| Byte write at 0x67 | Receives the low byte of the previously saved 0xA9 word. |
| Word read at doubled link plus 0x44 | Occurs after the 0x67 write; its value drives subsequent stores and a variable-count shift. |
| Byte read at 0x67 and byte write at 0x21 | A fresh read supplies the write to 0x21 after that computed word read. |
| First later byte read at 0x67 | Supplies a byte store at adjusted base plus nine after intervening computed word and byte accesses. |
| Second later byte read at 0x67 | Supplies another byte store at adjusted base plus nine after further computed accesses, including a word store at adjusted base plus 0x44 and a word read at adjusted base plus 0x54. |

All three reads of 0x67 are fresh reads. Their values are not specified as reuse of the saved 0xA9 byte. In particular, computed writes between them can alias 0x67. Under ordinary unchanged-memory conditions the values may match, but equality is not unconditional.

The full saved 0xA9 word is also written at adjusted base plus 0x44 between the two later 0x67 reads. A later word write replaces that destination with the value loaded from adjusted base plus 0x54.

### Remaining final updates and continuation

The word loaded from doubled link plus 0x44 supplies a byte at adjusted base plus 0x10 and a word at repeated-region base plus 0x54. Its variable-count right-shift result supplies a byte at doubled link plus one. The shift count is the low byte of the adjusted base. Signed-right-shift behavior and counts of 32 or greater are **documented_only**.

The same repeated-region word destination is subsequently overwritten with the adjusted base. Other final updates include:

- Copying a freshly loaded word from adjusted base plus 0x40 to adjusted base plus 0x10.
- Storing the previously saved adjusted-base-plus-four word at repeated-region base plus 0x74.
- Restoring the saved doubled-link-plus-0x14 word into doubled link plus 0x54.
- Using the low byte of the saved fourfold-link-plus-0x74 word in computed byte stores.
- Saving the word at adjusted base plus 0x14 before using its low byte in a later store.
- Writing halfword 0x65 at twice a newly loaded base.
- Writing word decimal 100 at offset 0x54 from a destination loaded from adjusted base plus 0x54.
- Writing a word at twice the value used as the second continuation argument.

The final invocation receives:

1. Constant 0x72.
2. The word loaded at offset 0x64 from the base obtained by reading doubled link plus four.
3. The earlier saved word from doubled link plus 0x14.
4. The later word loaded at offset 0x74 from the same base used for the second argument’s load.

The second and fourth values are separate loads. No validation or cleanup is visible between the final direct store and this invocation.

## Side effects

Direct memory accesses include one-, two-, and four-byte writes, explicit byte and word reads, and the unresolved-width global read associated with 0x05.

Computed destinations may overlap each other, fixed globals, or future pointer-source words. Saved values remain distinct from fresh reads even when their original locations are overwritten. Intermediate stores and repeated accesses form part of the represented behavior; final memory contents alone are insufficient to characterize it.

No direct allocation or release is identifiable. Dependencies may nevertheless allocate, release, retain, or transfer memory. Ownership, borrowing, lifetime, and final-argument interpretation are **documented_only**.

There is no visible graceful error result, exception translation, rollback, recovery, or transactional guarantee. A fault or nonreturning dependency can prevent later effects while leaving earlier effects in place.

Atomicity, synchronization, volatility, device-memory semantics, thread safety, and reentrancy are unresolved.

## Dependencies

Only F-e16dba02a23c has a resolved supplied identity.

| Opaque ID | Relationship | Unresolved contract |
|---|---|---|
| F-unknown-01 | Documentation label for the pre-memory indirect dependency class. Invocations receive explicit arguments, transformed results, retained values, zeros, and secondary-register contents. | Individual identities, complete argument interfaces, calling conventions, memory effects, ownership, errors, and termination. |
| F-unknown-02 | Documentation label for the final indirect continuation, receiving the four arguments specified above. | Target selection, argument meanings, control transfer, ownership, and return behavior. |

These labels do not assert that all pre-memory targets are the same function or that the final target is distinct from every earlier target.

No unresolved dependency is assumed to preserve globals, preserve unlisted registers, own memory, release memory, or return successfully. The complete per-invocation dependency trace remains **documented_only** rather than an invented interface.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

### Entry forwarding and selector boundaries

For first argument 3, the first dependency receives 3, the unchanged second argument, and 192.

Under bit-vector arithmetic, selector-producing result 0x7F gives selector 508 and doubled selector 1,016; result 0x80 gives zero for both. Applying the mask before the eight-bit shift would not satisfy this relationship.

### Overwrites and explicit byte widening

The opening byte destination receives the upper opening-result word’s low byte before receiving the shifted base’s low byte, conditionally zero. Observing only the final zero does not establish the first write.

An explicit byte read of 0xFE at scaled base plus five supplies word value 254 at scaled base plus 0x34, not a sign-extended negative value. This widening rule must not be generalized to the unresolved-width global read associated with 0x05.

### Retained global ordering

Suppose preceding computed stores change the 0x087FBBBC word to a valid base. The repeated region uses the value read after those stores and before the fixed 0x60 store. It does not use an entry-time snapshot or a fresh global read for each group.

### Arithmetic fixed-byte output

Under bit-vector arithmetic, a saved link congruent to zero modulo eight produces byte 0x80 at fixed address 0x3A. A saved link congruent to one modulo eight produces 0xA0. These criteria remain conditional on all preceding accesses completing.

### Fresh 0x67 reads

Suppose the saved 0xA9 word ends in 0xAB and no relevant aliasing intervenes before the first fresh read. The write to 0x67 carries 0xAB, and the write to 0x21 carries 0xAB.

If a later computed write changes 0x67 to 0xCD before a later read, that later adjusted-base-plus-nine store receives 0xCD. If another intervening write changes it again, the following fresh read observes the new value. Reusing the saved 0xA9 byte fails this relationship.

### Completion and invalid destinations

If all preceding operations complete, the continuation’s first argument is 0x72, and its third argument is the saved doubled-link-plus-0x14 word, not a fresh reread.

If a computed destination is inaccessible, no graceful failure or rollback is specified. Execution of the final continuation is not required after such a fault.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid input domain, and object layouts.
- Actual indirect targets, complete invocation trace, and dependency contracts.
- Machine arithmetic, calling conventions, signed overflow, and large shift counts.
- Endianness, alignment support, and access-fault behavior.
- The 0x05 global’s original read width, signedness, and extension behavior.
- Validity and environmental meaning of fixed globals and computed addresses.
- Repetition count in the expanded update region.
- Ownership, allocation extents, lifetimes, concurrency, and device effects.
- Whether represented straight-line control flow matches underlying execution.
- Whether the final transfer returns.

The supplied operations establish the fixed-global value relationships described above. Equality across fresh reads remains conditional on intervening accesses and the memory environment; it is not an unresolved license to substitute cached values.

## Evidence

This contract is based solely on the supplied static representation, not on the prior draft’s assertions or reviewer feedback as independent evidence.

Established evidence includes argument forwarding, result splitting, explicit casts and access widths, arithmetic relationships, saved-versus-fresh value distinctions, ordered fixed-global interactions, repeated writes, and the final four-argument invocation.

Higher-level intent is not established. Machine execution and unresolved dependencies were not independently inspected. No tools were used, and no runtime tests have been performed.
