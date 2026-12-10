<!-- Trusted provenance: F-b5c37ba4c41a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b5c37ba4c41a

## Purpose

F-b5c37ba4c41a accepts one opaque 32-bit input, performs an ordered sequence of indirect invocations and bit transformations, then directly reads and modifies memory before a final four-argument indirect invocation.

The static evidence does not establish an application-level purpose. Character-sized constants do not establish text generation; address relationships do not establish objects, lists, allocation, or cleanup.

This contract distinguishes:

- **Established static evidence:** represented invocations, argument relationships, access widths, and access ordering.
- **Inferred intent:** no application-level interpretation is adopted.
- **documented_only:** unresolved execution semantics, dependency contracts, and details not fully enumerated here.

All acceptance examples are conditional static criteria. No runtime tests have been performed.

## Interface

### Explicit input and output

The explicit input is one 32-bit bit pattern. Its meaning as an integer, address, handle, or packed value is unknown.

F-opaque-001 receives this input unchanged. No represented validation or rejection precedes that invocation.

The represented interface specifies no explicit return value. It does not establish normal completion, a success indication, or meaningful residual register contents.

### Implicit inputs

Execution additionally depends on:

- An incoming control-link value from which the entry target is derived by adding `0xffe`.
- An incoming 32-bit register value used in early left shifts by 31.
- Primary and secondary results of indirect invocations.
- Memory values subsequently used as data and addresses.
- An unresolved final invocation target.

The explicit input therefore does not determine execution independently of machine state and dependency behavior.

### Widths and memory layout

| Item | Represented width or interpretation |
|---|---|
| Explicit input | 32 bits |
| Ordinary scalar and address expressions | 32 bits |
| Several invocation results | 64 bits |
| Byte accesses | 8 bits |
| Halfword stores | 16 bits |
| Word accesses | 32 bits |

For a 64-bit result, “low word” means bits 0–31 and “high word” means bits 32–63. These numerical slices do not establish memory endianness.

All offsets in this document are byte offsets. A word at offset `0x10` occupies four bytes and can overlap byte accesses at offsets `0x10` and `0x11`. Conversely, word offset `0x20` and byte offset `4` from the same unchanged base are disjoint, including under 32-bit modular address arithmetic.

No complete object layout, extent, alignment, field meaning, or separation between independently derived bases is established.

### Preconditions and ownership

Reaching the final invocation requires every reached target to be executable and every reached access to satisfy the actual platform’s memory rules. No represented checks establish these conditions.

No ownership transfer, allocation, release, retention, or lifetime contract is established. An unknown dependency must not be assumed to preserve globals, preserve pointed-to memory, or release any passed value.

## Behavior

### Invocation-driven phase

The first invocation forwards the explicit input. Numerous subsequent indirect invocations appear in a fixed represented order, with zero to four explicit arguments. Some results are ignored; others supply scalar values, 64-bit pairs, or secondary register state used later.

Established argument relationships include:

- Low words shifted left by 8.
- Low words masked to 24 bits before further shifts.
- High words passed unchanged, shifted left, or logically shifted right.
- High words masked to 22 bits before shifts.
- Repeated values in multiple argument positions.
- Explicit zeros mixed with result-derived arguments.
- Values retained across intervening invocations.

An early three-argument pattern supplies the low word shifted left by 8, the high word unchanged, and the low 24 bits shifted left by 6. This pattern occurs repeatedly.

An early four-argument pattern instead supplies the low word shifted left by 18, its high word, and two copies of the incoming implicit register value shifted left by 31. A later two-argument invocation combines a result shifted left by 8 with a logical right shift by 6 of the retained bit-31 quantity.

Later combinations use additional masks and shifts, including shifts of retained values rather than the most recent result. Substituting a fresh dependency result for retained state would not preserve these relationships.

There is no represented local branch, iteration condition, retry, or error-status inspection. Dependencies themselves remain unconstrained.

### Arithmetic interpretation

Unsigned masks and logical shifts establish numerical bit-slice relationships:

- A 24-bit mask followed by an 8-bit left shift fits within 32 bits.
- A 22-bit mask followed by shifts of 7 or 8 fits within 29 or 30 bits, respectively.
- An unsigned 64-bit right shift by 34, 36, or 44 followed by 32-bit extraction equals a logical right shift of the original high word by 2, 4, or 12.
- Byte reads are zero-extended where converted to words.
- Byte and halfword stores retain only their low 8 or 16 bits.

Some represented signed shifts and products lack portable overflow semantics. Interpreting them as machine-width operations retaining the low 32 bits is conditional, not independently established.

A late signed-looking right shift has a count equal to the low eight bits of a calculated base. Counts of at least 32 and right shifts of negative values remain platform-dependent. No masking of that count to five bits is established.

### Opening direct-memory phase

For discussion, the **retained base** is a dependency-derived value multiplied by `0x2000000`; the **shifted state** is an earlier result shifted left by 25. A separate index is extracted by shifting another result left by 8, masking to 15 bits, and logically shifting right by 6. Under a 32-bit bit-pattern interpretation, this index is a multiple of four between `0` and `0x1fc`. Its doubled value supplies another access base.

The last invocation before direct updates produces a represented 64-bit result. Its high word supplies the base of an offset-`0x14` word store containing the shifted state. The shifted-state base then receives a byte at offset `9` from that high word. Between this byte store and a second store to the same byte destination, a word is written at `0x100` times the result’s low word plus `0x54`. The second byte store contains the low byte of the retained shifted state.

Both byte stores are represented effects; the later store does not authorize deleting the earlier one.

The retained-base word at offset `0x14` is then cleared. Before it is read back:

- A byte is read at retained-base offset `5`.
- A separately addressed word is cleared.
- The zero-extended byte is written as a word at retained-base offset `0x34`.

**Under ordinary nonconcurrent memory semantics, the readback is zero.** Offsets `0x14` and `0x34` identify disjoint word ranges from the same base. The only other intervening write is another clear; even partial overlap with that clear cannot introduce a nonzero byte. External mutation, unusual memory behavior, and faults remain separate uncertainties.

The separately addressed word is cleared again after readback, followed by two byte stores of the readback’s low byte at offset `0x15` from the doubled-index base.

### Fixed-location ordering and state propagation

A byte read at fixed address `0x05` occurs before the byte store at fixed address `0x01`. The captured byte from `0x05` becomes an address base; it is not reread after the store to `0x01`.

This region also:

- Writes the low index byte at offset `0x15` from that captured-byte base.
- Writes and then clears retained-base offset `0x11`.
- Writes a retained invocation-derived word at readback-value plus `0x54`.
- Reads a word from captured-byte base plus `0x54`, then replaces that word with the captured readback value.

Consequently, under the ordinary-memory conditions establishing zero readback, the readback-based store is a word store at fixed address `0x54`. Its stored value is not necessarily zero.

Call the word captured from captured-byte base plus `0x54` the **propagation word**. Subsequent operations reuse this captured value. They include self-addressed publication at propagation-word plus `0x24`, accesses through words loaded at offset `0x74`, and repeated byte stores at offset `9`.

Later in this propagation sequence, a word store at fixed address `0x54` contains twice the propagation word. This occurs after an offset-`0x14` store based on the earlier dependency-derived value and before subsequent offset-`0x14` stores containing the propagation word. Two byte stores at doubled-index base plus `0x15` then precede a byte store at fixed address `0x15` containing the low byte of the doubled-index base.

These fixed stores are distinct from calculated accesses that happen to use offsets `0x54` or `0x15`.

Further propagation uses fourfold and eightfold multiples of the propagation word. Word loads at offsets `0x74`, `0x64`, and `4`, and fresh byte reads at offset `5`, feed later addresses. Observable updates include:

- Words at offsets `0x14`, `0x24`, `0x34`, `0x44`, and `0x54`.
- Bytes at offsets `9`, `0x0d`, `0x11`, and `0x15`.
- A loaded word published at offset `0x14` from its own value.
- A word loaded through a byte-derived base and used for subsequent offset-`0x44` updates.

Two byte reads from the same offset-`5` destination are separated by calculated writes. They are distinct reads; arbitrary aliasing can affect the later value. Entry-snapshot evaluation of all memory inputs is therefore not equivalent.

### Constant region

A later loaded word supplies three destinations for the constant `0x3a`: a byte at four times that word, a halfword at eight times that word, and a word at four times that word plus `0x20`.

Define the **adjusted base** as four times the propagation word minus `0x96`, and the **publication base** as four times the adjusted base.

Publication-base offset `0x20` receives four word stores, in order:

1. `0x20`.
2. `0x2f`.
3. A zero-extended byte freshly read at publication-base offset `4`.
4. `0x20`.

The offset-`4` read occurs after the first two stores, but those stores cannot overlap it. This fixed-offset separation holds under modular 32-bit addressing as well. External mutation or special memory behavior is not ruled out, but the preceding offset-`0x20` stores do not themselves change the byte.

### Repeated publication

A word is captured from a separate fixed global location after the constant sequence and **before** the word store of `0x20` at fixed address `0x60`. Call its captured value the **global-derived base**. Later publication uses this captured value even if the store at `0x60` or subsequent calculated writes affect the original location.

Each publication group contains four ordered stores:

| Position | Width and relationship |
|---|---|
| First | Word: a retained publication value at an eightfold-scaled base plus `0x54` |
| Second | Byte: low publication-base byte at global-derived base plus `0x19` |
| Third | Byte: low global-derived-base byte at publication base plus `0x11` |
| Fourth | Word: the eightfold-scaled base at global-derived base plus `0x34` |

The initial group uses **eight times the propagation word in both word operations**: as the first store’s address basis and as the fourth store’s value.

Subsequent groups use **eight times the adjusted base in both places**. The initial difference is therefore not confined to one destination calculation.

The recurring groups are explicitly represented, not controlled by a visible loop condition. Their multiplicity is not enumerated in this contract and remains documented_only for executable-equivalence review. No permission to coalesce or omit stores follows: group order, within-group order, and repeated effects remain relevant whenever intermediate accesses are observable.

### Late captures and fixed-address accesses

Call the retained doubled word used throughout the final region the **late base**. It was obtained by doubling a word loaded through a byte-derived offset-`0x74` access.

After publication, the represented capture order is:

- A word from fixed address `0xa9`.
- A word from offset `0x74` of the retained publication-value base.
- A byte store at fixed address `0x3a`.
- A word from late-base offset `0x14`.
- A word from publication-base offset `4`.

The fixed-`0x3a` byte is the low eight bits of eight times the adjusted base plus `0x30`.

The word captured at `0xa9` is retained independently of subsequent fixed-byte accesses. Following several calculated stores—including byte `0x6c` at publication-base offset `8` and a self-value word at late-base offset `0x54`—its low byte is stored at fixed address `0x67`.

A word read at late-base offset `0x44` follows that fixed-byte store. The byte subsequently written to fixed address `0x21` is obtained by a fresh read at `0x67`.

Two additional fresh reads at `0x67` later supply separate byte stores at publication-base offset `9`. Calculated stores intervene before and between these reads. Those stores may alias `0x67`; neither later byte is unconditionally the low byte captured from `0xa9`.

### Final updates and terminal invocation

The final region preserves distinctions between retained words and fresh memory reads:

- The late-base offset-`0x44` word feeds a byte at publication-base offset `0x10`, a word at global-derived-base offset `0x54`, and the variable-count shifted byte at late-base offset `1`.
- Global-derived-base offset `0x54` is subsequently overwritten with the publication base.
- A fresh word from publication-base offset `0x40` is stored at offset `0x10`, after the earlier byte store there.
- The previously captured publication-base offset-`4` word is stored at global-derived-base offset `0x74`.
- The captured fixed-`0xa9` word is stored at publication-base offset `0x44`; that destination is later overwritten with a word freshly loaded from publication-base offset `0x54`.
- The captured late-base offset-`0x14` word is written at late-base offset `0x54`.

Additional byte updates use offsets `9`, `0x0d`, and `0x11`. Wider and narrower destinations may overlap; their represented ordering matters.

Near completion, a fresh word from late-base offset `4` supplies the basis for a halfword store of `0x65` at twice that value. A word is then captured from that loaded base plus `0x64`. This becomes the final invocation’s second argument.

After a byte update and a word store of decimal `100` at another calculated base plus `0x54`, the function captures a word from the same loaded base plus `0x74`, then another word from late-base offset `0x64`. The latter supplies a destination for publishing the second argument at offset `0x54` and is itself stored at twice the second argument.

F-opaque-002 receives:

1. `0x72`.
2. The captured word from the late-base-offset-`4` derived base plus `0x64`.
3. The earlier captured word from late-base offset `0x14`.
4. The late word captured from the same derived base plus `0x74`.

The second argument remains its captured value despite the final store using twice that value as an address.

## Side effects

Direct effects comprise byte, halfword, and word stores to calculated and fixed locations. Reads can observe preceding overlapping writes. Retained captures must not be silently replaced by rereads, and fresh reads must not be silently replaced by retained values.

Unknown dependencies may mutate globals, perform I/O, allocate or release memory, fail, or not return. No dependency purity or preservation guarantee is established.

There is no represented transaction boundary, rollback, lock discipline, atomicity guarantee, or recovery path. Invalid accesses and targets have no specified local conversion into recoverable errors. Partial mutation before interruption is possible.

## Dependencies

Only the subject function has an authoritative opaque identity.

| Opaque ID | Established interaction | Unresolved contract |
|---|---|---|
| F-opaque-001 | Entry indirect invocation; receives the explicit input unchanged. | Target identity, ABI, results, preservation, ownership, failure behavior. |
| F-opaque-002 | Final indirect invocation; receives the four arguments specified above. | Target identity, returning-call versus terminal-transfer behavior, side effects, ownership. |

These dependency IDs are document-local designations, not resolved identities.

The intervening indirect sites form an unresolved dependency set. Distinct sites need not denote distinct functions; similar argument patterns need not denote the same function. Their complete site-by-site trace and identity mapping are documented_only here.

## Acceptance examples

These examples are not executed tests.

### Input forwarding

Given a valid F-opaque-001 target and input `0x89abcdef`, the first invocation receives that exact 32-bit pattern without a preceding represented validation branch.

### Packed-result arguments

Given an applicable early 64-bit result with low word `0x12345678` and high word `0x9abcdef0`, the three-argument pattern produces `0x34567800`, `0x9abcdef0`, and `0x0d159e00`, assuming 32-bit bit-pattern interpretation.

### Cleared-word readback

Given valid ordinary memory, no concurrent or external mutation, and execution through the opening clear/readback sequence, the retained-base offset-`0x14` read yields zero. Even if the other clear overlaps it, zero remains the required result. The offset-`0x34` word publication cannot make this read nonzero.

### Fixed-offset separation

Given a publication-base offset-`4` byte of `0xe7` that is not externally changed, the third offset-`0x20` word store contains `0x000000e7`. The preceding `0x20` and `0x2f` word stores at offset `0x20` do not alter that byte.

### Fixed-location capture order

The byte supplying the early captured-byte base is read from `0x05` before the store to `0x01`. The global-derived base is captured before the word store at `0x60`; later publication uses the captured word, not an implicit reread.

### Initial publication difference

If eight times the propagation word differs from eight times the adjusted base, the initial group differs from later groups in both the first word destination basis and the fourth word’s stored value.

### Captured word versus fresh byte

If a calculated intervening write changes address `0x67` after its initial low-byte publication, a subsequent fresh read must observe the resulting byte under ordinary memory semantics. It must not automatically reuse the low byte of the captured `0xa9` word.

### Terminal captures

On reaching F-opaque-002, the first argument is `0x72`; the remaining arguments use the specified captures. The final store at twice the second argument does not authorize replacing that argument with a reread.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and intended callers.
- Complete indirect invocation enumeration, target identities, and ABI.
- Secondary-register result conventions and incoming implicit state.
- Publication multiplicity not enumerated here.
- Endianness, alignment, memory mapping, and special-memory semantics.
- Signed overflow and variable-count shift behavior.
- Object extents, independently derived alias relationships, and ownership.
- External mutation, concurrency, and dependency effects.
- Whether the final invocation returns.
- Fidelity of the supplied static representation to executable control flow.

These limitations do not make represented access widths or fixed-location ordering unknown. They also do not justify overlap between demonstrably disjoint offsets from one unchanged base.

## Evidence

The supplied static representation is the sole evidence. It establishes the input width, represented invocation expressions, result slicing, masks and shifts, memory-access widths, ordered stores and captures, constants, and final argument tuple.

The zero-readback conclusion follows from the represented intervening writes. The offset-`4`/offset-`0x20` separation follows from their byte ranges. The fixed-location chronology and two-part initial-publication difference follow from their represented ordering and value relationships.

No dependency bodies, caller contracts, instruction-level evidence, ABI documentation, memory map, or runtime trace were supplied. No implementation was accessed independently. No runtime tests have been performed.
