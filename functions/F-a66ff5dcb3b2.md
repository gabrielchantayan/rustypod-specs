<!-- Trusted provenance: F-a66ff5dcb3b2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a66ff5dcb3b2

## Purpose

F-a66ff5dcb3b2 forwards an opaque 32-bit input to an unresolved dependency, performs an extended ordered sequence of indirect calls, modifies memory through fixed and computed addresses, and reaches a final unresolved four-argument transfer.

The established behavior is an access-and-state contract, not an application-level operation. Constants, recurring offsets, and self-referential stores do not establish parsing, formatting, allocation, initialization, or collection semantics.

This document distinguishes:

- **Established static evidence:** operations and ordering represented in the supplied material.
- **[INFERENCE]:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which this contract supplies no invented semantics.

All descriptions of later operations are conditional on preceding calls returning and preceding accesses succeeding. No runtime tests have been performed.

## Interface

### Explicit input and output

| Item | Contract |
|---|---|
| Input | One opaque 32-bit value. |
| Initial forwarding | The first indirect call receives the input unchanged. |
| Input interpretation | No established signedness, pointer meaning, ownership meaning, sentinel, or permitted range. |
| Validation | No visible validation before initial forwarding. |
| Explicit result | None represented. |
| Completion | A return follows the final indirect transfer in the representation; whether that transfer returns is unknown. |

Zero and 0xFFFFFFFF do not select a visible rejection or early-return path.

### Implicit inputs

Execution additionally depends on entry control-flow context, computed executable targets, primary and secondary call-result channels, fixed-location storage, and memory reachable through computed addresses.

Memory is consumed when the corresponding read is reached. In particular, fixed-location reads are not snapshots taken on entry. Earlier unresolved calls and earlier computed writes may have changed the storage they read.

### Widths and storage layout

Direct accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Several dependency results are represented as 64-bit carriers, with lower and upper 32-bit portions consumed separately.

Recurring offsets include +0x04, +0x05, +0x09, +0x0D, +0x11, +0x14, +0x15, +0x24, +0x34, +0x44, +0x54, +0x64, and +0x74. These are access locations, not a recovered structure layout. Object boundaries, alignment guarantees, byte order, and allocation sizes are not established.

The value read at fixed location 0x05 is converted into a 32-bit base. Its underlying storage declaration is absent; the exact width of that fixed-location read remains **documented_only**. This uncertainty does not affect its established position in the access order or its subsequent use as a base.

### Preconditions and ownership

Successful continuation requires executable indirect targets, meaningful result channels, and accessible memory at every encountered address and width. Low, unaligned, or overlapping addresses are not automatically excluded or repaired.

No ownership discipline is established. Dependencies may retain arguments, mutate globals or reachable storage, allocate, release memory, or fail to return. Neither preservation nor ownership effects may be inferred merely from the absence of dependency implementations.

## Behavior

### Ordered dependency phase

The initial target depends on entry control-flow context. Subsequent targets are also computed; the representation does not establish ordinary named APIs.

The call sequence is straight-line in the supplied material. Calls have zero to four explicit arguments. Arguments include shifted results, upper result words, saved earlier values, secondary result-channel values, repeated arguments, and literal zeros.

Observable requirements include preserving:

- Call order, including calls whose primary result is unused.
- Argument positions and repeated values.
- Distinctions between primary results, upper words, and secondary result channels.
- Saved values carried across intervening calls.
- Literal-zero arguments even where neighboring arguments are result-derived.

There is no visible conditional branch, bounded loop, retry, or status-based recovery in this phase. That does not guarantee normal completion.

### Arithmetic and address interpretation

Most derived values and addresses use 32-bit carriers. Conditional bit-vector examples below assume arithmetic modulo \(2^{32}\), including discarded high bits after shifts and multiplication. They do not establish target semantics for every signed-looking expression.

Masking before shifting is significant. The representation selects fields of multiple widths, including 24, 22, 21, 20, 19, 18, 17, 15, 14, 13, 12, and 11 bits. A masked field must not be replaced by the full original word.

Unsigned 64-bit right shifts by 34, 36, or 44 consume bits from the upper part of the carrier. They are not lower-word shifts. Successive 32-bit left shifts may erase every bit even when their individual counts are below 32.

### Beginning of direct memory updates

The following descriptive labels identify values, not dependency identities or source identifiers:

- **Shift base:** an earlier call-result word shifted left by 25.
- **Scaled base:** another earlier result multiplied by 0x02000000.
- **Small index:** a result shifted left by eight, masked with 0x7FFF, then logically shifted right by six.
- **Final result pair:** the lower and upper words of the last represented 64-bit result before direct writes.
- **Saved shifted word:** an earlier result shifted left by eight.

The first word store writes the shift base at the final result pair’s upper word +0x14. A byte store at shift base +0x09 then publishes the upper word’s low byte. A word store at 256 times the final lower word +0x54 publishes the scaled base, before shift base +0x09 is overwritten with the shift base’s low byte.

Under 32-bit bit-vector arithmetic, the replacement byte is zero because the shift base has its low 25 bits clear. This does not eliminate the preceding byte publication.

The scaled base +0x14 receives a zero word before a byte is read from scaled base +0x05. A zero-word write through twice the small index is interleaved before that byte is widened without sign extension and stored at scaled base +0x34.

The word at scaled base +0x14 is subsequently read. It is not necessarily zero: intervening computed writes may overlap it. Further zero-word writes and two consecutive byte stores through the doubled small index follow.

### First fixed-location read and rearrangement

The fixed-location value at 0x05 is read **after those initial computed updates and before the byte write at fixed address 0x01**. Its converted 32-bit value becomes the **low-location base**.

The byte at 0x01 receives the doubled small index’s low byte. Subsequent accesses use the saved low-location base, including a byte store at +0x15 and a word read at +0x54. The fixed location is not re-read for those uses.

Before that +0x54 read, the routine also performs computed writes involving the scaled base and the saved shifted word. Consequently, the word consumed at low-location base +0x54 is its value at that point, not necessarily its value on entry or immediately after the fixed-location read.

The +0x54 word is saved and then replaced. Call the saved pre-replacement word the **retained base**. Later addressing depends on that retained value; re-reading the replacement is not equivalent.

The ensuing rearrangement includes:

- Repeated word and byte stores through loaded addresses.
- Self-referential word stores at +0x24, +0x14, and +0x54 locations.
- Writes through doubled, four-times-scaled, and eight-times-scaled values.
- Byte reads whose unsigned values become bases for subsequent +0x74 word reads.
- Fixed writes at 0x54 and 0x15, interleaved with computed writes.

The word at fixed address 0x54 receives the retained base shifted left once. The byte at fixed address 0x15 receives the doubled small index’s low byte.

Repeated reads are live reads unless a value is explicitly saved. Repeated writes remain ordered events, including immediately repeated writes of the same value.

### Literal stores and publication-base capture

For the later phases, define:

- **Fourfold base:** four times the retained base.
- **Adjusted base:** the fourfold base minus 0x96.
- **Publication region:** four times the adjusted base.
- **Late loaded base:** the later word obtained through an unsigned-byte-selected +0x74 read.
- **Doubled late base:** twice the late loaded base.

The literal-store sequence writes numeric 0x3A as a byte at four times the late loaded base, as a halfword at eight times that base, and as a word at the first of those destinations +0x20.

At publication region +0x20, four successive word stores contain:

1. 0x00000020.
2. 0x0000002F.
3. The zero-extended byte read from publication region +0x04.
4. 0x00000020.

The byte read and the +0x20 word destination share the same saved base. Their address ranges do not overlap under ordinary 32-bit byte-address arithmetic, including modular wraparound. No load-after-store dependency between those particular accesses is established without a nonstandard memory mapping or external mutation.

**After all four stores**, the routine reads a 32-bit word at fixed address **0x087FBBBC**. Its saved value is the **publication base**. This read occurs **before** the fixed word write of 0x20 at **0x60**.

The publication base is therefore determined by the storage contents at that late read. It is not guaranteed to match entry-time contents: unresolved calls and preceding computed writes may have changed it. Once captured, this value supplies subsequent publication addressing without another read of 0x087FBBBC.

### Repeated publication

The publication run repeatedly exposes an ordered group of four writes:

- A word containing four times the late loaded base at an eight-times-scaled destination +0x54.
- A byte containing the publication region’s low byte at publication base +0x19.
- A byte containing the publication base’s low byte at publication region +0x11.
- A word containing the eight-times-scaled destination at publication base +0x34.

The first group uses eight times the retained base. Subsequent groups use eight times the adjusted base.

These groups are explicitly repeated, not selected by a represented data-dependent loop. Their writes cannot be collapsed into one final-state assignment where aliasing, device memory, or access traces matter. The precise number of repeated groups is **documented_only** in this contract; no variable repetition count or runtime observation is asserted.

### Final captures interleaved with mutation

The final phase does **not** capture all of its inputs before mutation.

First, it captures the word at fixed address **0xA9**, followed by the word at four times the late loaded base +0x74. It then writes a byte at fixed address **0x3A**. That byte is the low eight bits of eight times the adjusted base plus 0x30.

**Only after the 0x3A write** does it capture the word at doubled late base +0x14 and the word at publication region +0x04, in that order.

Thus, either of these latter reads can observe the 0x3A write if its actual access overlaps that byte. The earlier two captures retain their already-read values. This ordering is significant even if an application interpretation would describe all four values as “saved state.”

Further byte stores publish saved low bytes, including literal 0x6C at publication region +0x08. A self-referential word is written at doubled late base +0x54.

### Live reads of fixed byte storage

The byte at fixed address **0x67** is assigned the low byte of the word captured from 0xA9.

The routine next reads a computed +0x44 word, then **reads the byte currently at 0x67** to supply the byte write at fixed address **0x21**. The visible sequence contains no intervening computed store between the initial 0x67 assignment and this first read, but the read remains a distinct storage access.

Two later byte stores at publication region +0x09 each obtain their value from a **new read of 0x67**:

- The first occurs after intervening word and byte mutations, including writes at publication base +0x54.
- The second occurs after further computed writes and a word read at publication region +0x54.

These are not specified as copies of the original 0xA9 word’s low byte. Intervening computed writes may overlap 0x67, so each publication uses the byte observed by its own read. Even the two later values need not be equal.

### Remaining mutation and final transfer

Other late effects include a variable-right-shift-derived byte store at doubled late base +0x01, copying a word from publication region +0x40 to +0x10, and additional self-referential and saved-value stores.

The variable shift count is selected from the publication region’s low byte. Under 32-bit bit-vector arithmetic, the region’s construction constrains this byte to values congruent to eight modulo sixteen. Counts at least 32 are therefore possible; target handling remains unresolved. Signed versus logical right-shift behavior is also not established.

A later word read at doubled late base +0x04 supplies another base. The routine stores halfword 0x0065 through twice that loaded base, then performs dependent +0x64 and +0x74 word reads. A computed +0x54 destination receives word 100. Further dependent writes precede the final transfer.

The final dependency receives four explicit 32-bit values, in order:

1. Numeric 0x72.
2. A word saved from the late loaded base’s successor +0x64 read.
3. The word captured from doubled late base +0x14 **after** the 0x3A write.
4. A word saved from the corresponding late +0x74 read.

No explicit status test, rollback, or cleanup follows.

## Side effects

### Fixed-location access summary

| Address | Established access and timing |
|---|---|
| 0x05 | Read before the 0x01 byte write; converted into the saved low-location base. Underlying read width unresolved. |
| 0x01 | Byte write of the doubled small index’s low byte. |
| 0x15 | Byte write of the doubled small index’s low byte, later in rearrangement. |
| 0x54 | Word write of the retained base shifted left once. |
| 0x087FBBBC | Word read after the four publication-region +0x20 stores and before the 0x60 write. |
| 0x60 | Word write of 0x00000020 before publication. |
| 0xA9 | Word read at the start of the final capture sequence. |
| 0x3A | Byte write between the first two and last two final captures. |
| 0x67 | Initial byte assignment, followed by three separate live byte reads. |
| 0x21 | Byte write supplied by the first live 0x67 read. |

Computed accesses may overlap fixed storage or other computed accesses. No disjointness guarantee is established. Storage views must not be treated as independent merely because the representation names them separately.

### Failure and partial progress

There is no visible error result, validation branch, transaction, or recovery mechanism. A fault or non-returning dependency can leave preceding effects intact. Atomicity and rollback are not provided by the visible routine.

Synchronization, thread safety, reentrancy, device-memory behavior, and external mutation remain **documented_only**.

## Dependencies

These opaque IDs identify unresolved roles, not proven distinct concrete functions.

| Dependency ID | Role | Unresolved contract |
|---|---|---|
| F-unknown-01 | Initial entry-context-derived call receiving the input | Target, calling convention, effects, result channels, ownership, return behavior. |
| F-unknown-02 | Ordered family of calls preceding direct memory updates | Individual identities, possible shared targets, argument meanings, primary and secondary results, memory effects. |
| F-unknown-03 | Final four-argument transfer | Target, calling convention, effects, ownership, failure behavior, whether it returns. |

No dependency is assumed to preserve globals, preserve reachable memory, acquire ownership, release memory, or return normally.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Input preservation

For input 0xFFFFFFFF, F-unknown-01 receives exactly that 32-bit pattern. No visible preprocessing rejects or changes it.

### Width and extraction

For a 64-bit carrier with upper word 0x12345678, an unsigned right shift by 36 followed by 32-bit selection yields 0x01234567. A byte read of 0xFE widened to a word yields 0x000000FE.

### Fixed reads are late reads

If earlier effects change 0x087FBBBC before its represented word read, publication uses the newly read value. Reusing an entry-time value is incorrect. The same timing requirement applies to the fixed-location read at 0x05.

### Capture after the 0x3A mutation

Assume valid ordinary memory, doubled late base 0x26, and no intervening mutation. Its +0x14 word begins at 0x3A. The captured word therefore includes the newly written byte at 0x3A, interpreted according to target byte order. An entry-time word snapshot is not an acceptable substitute.

### Live 0x67 publication

If an intervening computed write changes 0x67 before either later publication-region +0x09 store, that store uses the changed byte. It need not use the original low byte captured from 0xA9.

### Same-base non-overlap

The literal sequence’s publication-region +0x04 byte read does not overlap its +0x20 word stores under ordinary address arithmetic. An acceptance case must not attribute that byte’s value to those stores solely because both addresses share a base.

### Arithmetic and intermediate visibility

Under 32-bit bit-vector arithmetic, the small index ranges from 0 through 508 in multiples of four. Shift base +0x09 receives the final upper word’s low byte before receiving zero. Observing only the final byte loses an established write.

### Interrupted execution

If an earlier dependency never returns, subsequent writes and the final transfer need not occur. No timeout, retry, fallback, or rollback is implied.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended invariants.
- Concrete dependency identities and calling conventions.
- Secondary result-channel definitions.
- Exact underlying read width of fixed storage at 0x05.
- Target byte order, alignment, address validity, and signed arithmetic rules.
- Variable-shift behavior, particularly counts of 32 or more.
- Precise publication-group count within this contract.
- Allocation provenance, ownership, lifetimes, and dependency retention.
- External mutation, concurrency, interrupts, and memory-mapped devices.
- Final-transfer return behavior.
- Target-level reachability and fidelity of the supplied static representation.

**[INFERENCE]:** repeated publication and self-reference may suggest an initialization-like operation. This is not an established requirement.

## Evidence

The contract rests on the supplied static representation’s explicit input forwarding, result widths, indirect-call dependencies, arithmetic, mixed-width accesses, constants, fixed-location references, and final argument order.

The ordering requirements follow the represented placement of the 0x05 and 0x087FBBBC reads, the 0x3A write between captures, and three separate reads of byte storage at 0x67. The same-base non-overlap conclusion follows from the +0x04 byte range and +0x20 word range under ordinary 32-bit byte addressing.

No dependency implementations, executable instruction stream, storage declarations for every fixed symbol, authoritative memory map, or runtime observations were supplied. No runtime tests have been performed.
