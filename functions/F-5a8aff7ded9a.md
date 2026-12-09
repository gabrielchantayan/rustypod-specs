<!-- Trusted provenance: F-5a8aff7ded9a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5a8aff7ded9a

## Purpose

F-5a8aff7ded9a performs a long sequence of unresolved indirect transfers, transforms dependency results and implicit entry-state values, then performs ordered memory mutations through calculated addresses. A terminal indirect transfer receives four displayed arguments.

**Established static evidence:** two explicit 32-bit inputs; additional machine-state inputs; 32-bit and paired 64-bit arithmetic; explicitly sized calculated-address accesses; fixed-address global references; repeated publications; and a terminal transfer.

**Inferred intent:** some updates resemble link maintenance between records. Neither an object model nor an application purpose is established. Numerically character-like constants do not establish text output.

This contract describes the supplied static representation, not verified executable behavior. Missing declarations and unresolved machine semantics are marked **documented_only**.

## Interface

### Inputs, output, and prerequisites

The explicit interface accepts two opaque 32-bit words. Signedness, pointer interpretation, valid ranges, and ownership roles are unspecified.

Both words reach F-000000000001 unchanged. Its third displayed argument is an implicit incoming unsigned 32-bit word logically shifted right by four. No later direct use of the explicit words is visible; their indirect effects remain dependency-dependent.

Additional inputs include another incoming 32-bit word, a return-link-derived target selector, intermediate primary and secondary machine results, and existing memory contents. The explicit arguments alone do not determine the behavior.

No explicit result value is displayed. A return appears after the terminal transfer, but that dependency’s return behavior and the executable calling convention are **documented_only**.

Progress requires valid reached targets and accessible reached memory. The representation establishes no null checks, bounds checks, alignment checks, low-address rejection, dependency-result validation, or error-status conversion. Fault propagation is **documented_only**. Earlier effects are not promised to be rolled back.

### Widths and layout

For explicitly typed calculated-address accesses:

| Access | Width | Established value treatment |
|---|---:|---|
| Byte | 8 bits | Explicit unsigned byte reads produce values 0–255; stores retain the supplied low eight bits |
| Halfword | 16 bits | Stores publish the specified 16-bit value |
| Word | 32 bits | Reads and writes carry 32-bit values |
| Paired dependency result | 64 bits | Low/high word extraction and wider logical shifts are distinguished |

Offsets are measured in bytes. Relevant offsets include 1, 4, 5, 8, 9, 0x0d, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These do not establish a single structure layout. Bases may alias; mixed-width accesses can overlap.

**Fixed-address global declarations are absent.** A conversion to a 32-bit temporary does not establish the underlying load width. An explicitly narrowed right-hand value does not establish a global destination’s store width.

| Global address | Established expression-level behavior | Unsupported details |
|---|---|---|
| 5 | Read value converted to unsigned 32 bits and retained as an address base | Load width, signedness, extension |
| 1 | Assigned the selector base narrowed to eight bits | Destination width and subsequent conversion |
| 0x15 | Assigned the selector base narrowed to eight bits | Destination width and subsequent conversion |
| 0x54 | Assigned twice the loaded link | Destination width |
| 0x60 | Assigned 0x20 | Destination width |
| 0x087fbbbc | Read value retained in a 32-bit address-holding temporary | Load width and conversion |
| 0xa9 | Read value retained in a 32-bit temporary | Load width and conversion |
| 0x3a | Assigned a character-converted adjusted-base expression, scaled by eight and increased by 0x30 | Destination width, character signedness, final conversion |
| 0x67 | Assigned the cached 0xa9 value narrowed to eight bits; subsequently read afresh | Store/load widths, declared type, extension |
| 0x21 | Assigned a fresh value read from the global at 0x67 | Source/destination widths and conversion |

All unsupported details in this table are **documented_only**. These qualifications do not weaken widths explicitly established for calculated-address dereferences.

## Behavior

### Transfers and arithmetic

The entry dependency is followed by a visibly straight-line sequence of unresolved indirect transfers. Targets use return-link-derived or code-relative bases with displacement 0xffe. F-000000000002 denotes the intermediate dependency family, not a single verified target.

Arguments include transformed primary results, high words of paired results, secondary machine results, masks, repeated values, and literal zeros. Transfers with no displayed arguments are still transfers; they are not established to have no machine-state inputs or effects. Values may remain retained across intervening transfers.

An early transformation preserves the incoming word’s low 14 bits in positions 12–25. A separate 32-bit left shift by 31 retains only the original least-significant bit.

Logical shifts of paired results by 34, 36, and 44 operate at 64-bit width before narrowing. They correspond to the high word logically shifted right by two, four, and twelve, respectively.

The arithmetic descriptions below use a **conditional 32-bit bit-vector interpretation**: arithmetic and address calculations retain their low 32 bits. Under this interpretation:

- A left shift by 25 leaves seven potentially nonzero bits.
- Left shift by eight followed by logical right shift by eight discards the original upper byte.
- Successive left shifts totaling at least 32 can eliminate the original value.
- Scaling and subtraction can wrap.

Some displayed operations involve signed quantities. Actual signed overflow, signed right shift, and out-of-range shift handling remain **documented_only**; portable expression rules do not independently certify machine behavior.

### Retained roles

The following names describe contract roles, not recovered identifiers or object types:

| Role | Meaning |
|---|---|
| High-shift base | A retained dependency-result low word shifted left by 25 |
| Shifted base | A separate retained dependency result multiplied by 2²⁵ |
| Retained shifted word | Another dependency result shifted left by eight |
| Selector | A late result shifted left by eight, masked to 15 bits, then logically shifted right by six |
| Selector base | Twice the selector |
| Final pair | Last paired result before direct memory mutation |
| Global-derived base | The retained unsigned 32-bit conversion of the global read at address 5 |
| Loaded link | Word later read at global-derived base + 0x54 |

The selector ranges from 0 to 508 in multiples of four; the selector base ranges from 0 to 1016 in multiples of eight. No rejection of these low addresses is displayed. The global-derived base is **not** established to lie between 0 and 255.

### Initial publications and global capture

Before clearing fields, the function publishes the high-shift base as a word at final-pair high word + 0x14. It publishes that high word’s low byte at high-shift base + 9, publishes the shifted base at 256 times the final-pair low word + 0x54, then overwrites high-shift base + 9 with the high-shift base’s low byte.

The word at shifted base + 0x14 is cleared. An unsigned byte is read at shifted base + 5. After clearing selector base + 0x14, the byte’s zero-extended value is written as a word at shifted base + 0x34. The word at shifted base + 0x14 is then read and retained as the **readback**.

Under stable ordinary memory and the conditional arithmetic interpretation, the displayed intervening stores do not introduce nonzero bits into that cleared word. Nevertheless, the read remains part of the access contract; device or externally changing memory is unresolved.

Following another selector-base clear, the readback’s low byte is written twice at selector base + 0x15.

The global read at address 5 occurs next and is converted to the retained global-derived base. The global at address 1 is then assigned the selector base narrowed to eight bits. A separately explicit byte store publishes the selector’s low byte at global-derived base + 0x15. The captured base is not reloaded after the global assignment.

The retained shifted word’s low byte is written at shifted base + 0x11. The full word is stored at readback + 0x54, then shifted base + 0x11 is overwritten with zero. Only afterward is the loaded link read from global-derived base + 0x54. That word is replaced with the readback, and selector base + 0x34 receives the selector.

### Link-derived mutations

A word read from shifted base + 0x74 supplies a further base. Its offset-0x54 word first receives the result used to construct the shifted base, shifted left by 26, and later receives the retained shifted word.

Another expression reads selector base + 0x74 to publish an apparent self-link at offset 0x54. The source location appears twice in that expression. A single cached load and an internal ordering between those references are not established.

Repeated publications store the loaded link at loaded link + 0x24 and its low byte at the further base + 9. Selector base + 0x14 receives the earlier result shifted by 26, then the global at absolute address 0x54 is assigned twice the loaded link, then selector base + 0x14 receives the loaded link twice.

After two byte publications of four times the loaded link at selector base + 0x15, the global at absolute address 0x15 is assigned the selector base narrowed to eight bits. Neither global assignment establishes its destination width.

Further updates use four and eight times the loaded link, with word publications at offsets 0x14, 0x34, 0x44, and 0x54 and byte publications at offsets 9, 0x0d, and 0x15. Four times the loaded link is published into its own offset-0x14 word before a later replacement. A base obtained through its offset 0x64 likewise receives itself at offset 0x14.

Twice a word read at selector base + 0x74 supplies another mutation base. An explicit unsigned byte read at four-times-loaded-link + 5 supplies a base for an offset-0x74 word read. Separately, a word read at four-times-loaded-link + 4 supplies another base whose offset-5 byte is read twice, with intervening writes. Those two byte reads need not agree.

For the remaining behavior:

- **Final byte-derived link:** word read at offset 0x74 using the later offset-5 byte as its base.
- **Doubled final link:** twice that word.
- **Retained scaled base:** four times that word.
- **Adjusted base:** four times the original loaded link minus 0x96.
- **Adjusted scaled base:** four times the adjusted base.

These are arithmetic values, not validated addresses. Under the conditional 32-bit interpretation, the adjusted base is always congruent to 2 modulo 4.

### Fixed values and repeated publication

Three explicitly sized stores publish 0x3a: a byte at retained scaled base, a halfword at eight times the final byte-derived link, and a word at retained scaled base + 0x20.

At adjusted scaled base + 0x20, successive word publications contain 0x20, 0x2f, a zero-extended byte freshly read at adjusted scaled base + 4, and 0x20 again. The byte read and all four stores remain ordered effects.

The global at 0x087fbbbc is then read into the retained **publication base**. Its access width is unresolved. After that read, the global at absolute address 0x60 is assigned 0x20, also with unresolved destination width.

Repeated publication groups use retained arithmetic values and cached low bytes. Each group publishes, in order:

1. The retained scaled base in a calculated offset-0x54 word.
2. The adjusted scaled base’s low byte at publication base + 0x19.
3. The publication base’s low byte at adjusted scaled base + 0x11.
4. A scaled word at publication base + 0x34.

The first group uses eight times the original loaded link for both its calculated destination base and final published word. Later groups use eight times the adjusted base for both roles. Repetition does not advance a cursor or refresh the cached publication bytes.

Exact repetition-count certification is **documented_only** in this contract. The repeated effects must not be reduced to a final-state description.

### Late interleaving and final transfer

After repeated publication, the global at 0xa9 is read and converted into a cached 32-bit value. Next, the word at retained scaled base + 0x74 is retained. The assignment to the global at absolute address 0x3a occurs before retaining either the word at doubled final link + 0x14 or the word at adjusted scaled base + 4.

Thus the latter two reads are not pre-assignment snapshots. Their possible overlap with the global assignment depends on its unresolved store width.

Under the additional assumption that the assignment at 0x3a stores one byte, its stored low byte is eight times the adjusted base plus 0x30, modulo 256. Because the adjusted base is congruent to 2 modulo 4, that byte must be a multiple of 0x20.

The next mutations publish cached low bytes at doubled final link + 0x0d and adjusted scaled base + 0x0d and +9, publish byte 0x6c at adjusted scaled base + 8, and store the doubled final link at its own offset-0x54 word.

The global at 0x67 is assigned the cached 0xa9 value narrowed to eight bits. A word is then read at doubled final link + 0x44. Only afterward does a fresh global read at 0x67 supply the assignment to the global at 0x21. The global widths and conversion between these accesses remain unresolved.

The newly loaded offset-0x44 word supplies an explicit byte store at adjusted scaled base + 0x10 and a word store at publication base + 0x54. Its signed right-shifted value supplies a byte at doubled final link + 1. The shift count is the adjusted scaled base’s low byte; behavior for counts outside 0–31 is **documented_only**. Publication base + 0x54 is then overwritten with the adjusted scaled base.

A word retained from adjusted scaled base + 0x40 later replaces the word at adjusted scaled base + 0x10. The earlier offset-4 word is published at publication base + 0x74, and publication base + 0x44 receives the doubled final link.

Two subsequent byte stores at adjusted scaled base + 9 each use a **fresh global read at 0x67**, converted to the explicit byte destination:

- The first precedes a byte publication at doubled final link + 9, a word publication of the cached 0xa9-derived value at adjusted scaled base + 0x44, and a word read at adjusted scaled base + 0x54.
- The second follows that offset-0x54 read and precedes a byte publication through its loaded base at offset 0x0d.

Intervening writes can alias the global storage. These fresh reads cannot be replaced by an invariant cached byte.

The retained doubled-final-link offset-0x14 word is restored at doubled final link + 0x54. A word read at adjusted scaled base + 0x14 later supplies a low-byte publication through the previously loaded offset-0x54 base at offset 0x11. Other updates publish low bytes of the retained offset-0x74 word and replace adjusted scaled base + 9 and +0x44.

Near termination, a word read at doubled final link + 4 supplies a **late base**. A halfword 0x65 is stored at twice that base. Its offset-0x64 word supplies the terminal second argument. The previously loaded offset-0x54 base receives word value 100 at offset 0x54. A later word read at late base + 0x74 supplies the terminal fourth argument.

A separate link is read at doubled final link + 0x64. Following a byte publication at doubled final link + 9, that separate link’s offset-0x54 word receives the terminal second argument. Finally, the separate link is stored as a word at twice the terminal second argument.

F-000000000003 receives, in order, 0x72, the terminal second argument, the retained doubled-final-link offset-0x14 word, and the terminal fourth argument.

## Side effects

Observable effects include unresolved dependency transfers, mixed-width calculated-address writes, fixed-address global assignments, repeated publications, and reads whose results become addresses.

Cached values and fresh reads are distinct. Ordering matters even when successive stores publish identical values. Actual bus transactions, volatile semantics, and compiler preservation of redundant accesses are **documented_only**.

No atomicity, synchronization, transactionality, or reentrancy guarantee is established. No explicit allocation or release is identified. Ownership, retention, borrowing, object lifetime, and reference-count effects are **documented_only**. Unknown dependencies are not assumed to preserve globals or to acquire or release memory.

## Dependencies

These opaque IDs are local contract labels, not verified target mappings.

| ID | Role | Established information |
|---|---|---|
| F-000000000001 | Entry dependency | Two unchanged explicit words and one logically shifted implicit word |
| F-000000000002 | Intermediate dependency family | Multiple sites consuming transformed values and providing primary or paired results |
| F-000000000003 | Terminal dependency | Four displayed arguments specified above |

Individual targets, complete prototypes, complete intermediate-transfer trace, dependency memory effects, and terminal completion behavior are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Entry forwarding:** with valid entry state and target resolution, the two explicit words reach F-000000000001 unchanged; the third displayed argument is the relevant incoming unsigned word shifted right by four.
- **Selector range:** a selector-producing result of 0x7f yields selector 508 and selector base 1016 under the conditional arithmetic interpretation.
- **Global capture without width assumptions:** if the read at address 5 converts to unsigned 32-bit value 0x12345678, that is the captured base. The subsequent assignment at address 1 does not trigger its reload. The representation alone does not restrict this base to one byte.
- **Conditional global scaling:** for loaded link 0x80000001, the 32-bit wrapping value assigned at absolute address 0x54 is 2. A four-byte store of 2 additionally requires a 32-bit destination declaration or equivalent authoritative evidence.
- **Reachable late narrowing:** loaded link 0x6e yields adjusted base 0x122. Under 32-bit arithmetic and the additional byte-store interpretation at 0x3a, the published byte is 0x40. Adjusted base 0x123 is unreachable under that arithmetic relation.
- **Conditional write-before-read alias:** if the assignment at 0x3a stores one byte and doubled final link + 0x14 equals 0x3a, the subsequent word read includes that newly stored byte according to byte order.
- **Fresh global reads:** if an intervening calculated write changes the value subsequently read from the global at 0x67, the later explicit byte publication uses the fresh read after destination conversion, not an invariant cached value.
- **Repeated publications:** the displayed word-publication sequence at adjusted scaled base + 0x20 is 0x20, 0x2f, the freshly loaded byte value, then 0x20. A final-state-only account omits specified accesses.
- **Invalid address:** an inaccessible derived address has no displayed conversion into a status result. Fault handling is unresolved; rollback is not promised.

## Uncertainties

- **documented_only — Global declarations:** every fixed-address global’s access width, declared signedness, extension, and assignment conversion where not independently established.
- **documented_only — Recovery and ABI:** executable boundaries, indirect targets, implicit state, secondary results, and calling conventions.
- **documented_only — Trace certification:** complete intermediate-transfer trace and exact repeated-publication count.
- **documented_only — Expression evaluation:** ordering of multiple reads within one expression.
- **documented_only — Arithmetic:** instruction-level signed overflow, character conversion, signed right shift, and out-of-range shift behavior.
- **documented_only — Memory environment:** byte order, alignment handling, low-address mapping, concurrency, device behavior, and physical transaction preservation.
- **documented_only — Semantics and ownership:** object schemas, lifetimes, allocation contracts, application meaning, success conditions, and guaranteed return.

## Evidence

The supplied static representation establishes explicit argument forwarding, arithmetic relationships, explicitly typed calculated-address accesses, global references, and displayed access order. Prior prose, embedded comments, and reviewer assertions are not independent authority.

The global declarations needed to establish fixed-address access widths are not supplied. Temporary widths and narrowed assignment expressions do not fill that gap.

The adjusted-base relationship independently establishes congruence to 2 modulo 4 under the conditional arithmetic interpretation. The additional byte-store interpretation therefore restricts the publication at 0x3a to multiples of 0x20.

No runtime execution or tests have been performed. Acceptance examples are conditional specifications, not observed outcomes.
