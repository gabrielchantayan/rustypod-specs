<!-- Trusted provenance: F-63ab1d52eda5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-63ab1d52eda5

## Purpose

F-63ab1d52eda5 performs an extended sequence of indirect dependency invocations, followed by ordered memory mutations and a final indirect transfer carrying four represented arguments.

No domain-level purpose is established. Numeric values resembling characters do not establish a text interface: the routine writes them at different widths to fixed and computed addresses.

This contract distinguishes:

- **Established static evidence:** represented invocations, access widths, ordering, and retained-value origins.
- **Conditional deductions:** arithmetic and memory consequences under explicitly stated assumptions.
- **documented_only:** behavior not resolved by the supplied representation.

No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has three 32-bit arguments. The first two have no explicit consumption. The third is shifted left by 18 bits, then by another 8 bits for early dependency arguments. Under truncating 32-bit arithmetic, that combined contribution depends only on its low six bits.

This does not establish whole-routine independence from other argument bits: unresolved dependencies may consume implicit machine state.

Additional inputs include incoming control context, dependency results, fixed-address state, and computed-address memory.

No return value, status, error object, or output count is declared. The final indirect transfer presents:

1. Word value `0x72`.
2. A saved word from offset `0x64` of a late-loaded base.
3. A saved word from offset `0x14` of the later doubled link base.
4. A subsequently saved word from offset `0x74` of the late-loaded base used for argument two.

A return is represented afterward. Whether the indirect target returns, and the actual calling convention, remain **documented_only**.

### Widths and preconditions

Bytes, halfwords, words, and paired results are respectively 8, 16, 32, and 64 bits. Offsets are byte offsets. Narrow stores retain low-order bits; numerical byte loads are zero-extended.

No object boundaries, capacities, alignment guarantees, or ownership-bearing layouts are established. Offset relationships are not evidence of declared fields.

Completion requires every reached memory access to be valid at its width and every reached dependency to permit continued execution. No represented validation enforces these conditions. Fixed low-address accesses and an unaligned word read prevent assuming an ordinary application-memory environment.

## Behavior

### Invocation phase and arithmetic model

The initial phase is an extended straight-line sequence of indirect invocations. No explicit loop, retry, or conditional branch is represented. The first target derives from incoming control context plus `0xFFE`; subsequent targets generally derive from embedded control-location values plus that displacement. They are not established to share one target.

Arguments include shifted primary results, secondary result words, paired-result portions, masks, logical right shifts, repeated values, and explicit zeros. Some results survive intervening invocations. Missing recovered arguments do not establish an input-free dependency; unused results do not establish an effect-free invocation.

The complete site-by-site invocation argument schedule is **documented_only in this contract**. The invocation summary does not authorize omission or reordering of those calls.

Arithmetic deductions below assume low-32-bit truncation for shifts, products, subtraction, and address addition, with ordinary sequential memory unless otherwise stated. They do not assert portable signed-arithmetic semantics. Logical shifts of paired results by 34, 36, or 44 bits select the upper word shifted right by 2, 4, or 12 bits.

The following descriptive roles identify retained values, not source identifiers or object types:

| Role | Origin or relationship |
|---|---|
| Shifted result base | A retained dependency result shifted left by 25 bits. |
| Scaled result base | A later dependency word multiplied by `0x02000000`. |
| Shifted linking word | That same later dependency word shifted left by 26 bits. |
| Small base | Another result shifted left by 8, masked to 15 bits, logically shifted right by 6, then doubled. |
| Retained early word | A separate dependency result shifted left by 8. |
| Saved field word | The pre-replacement word from byte-selected-base offset `0x54`. |
| Fourfold saved base | Four times the saved field word. |
| Earlier doubled link | Twice an intermediate word read from small-base offset `0x74`. |
| Later link word | A subsequent word selected through a fresh byte-derived offset-`0x74` access. |
| Later doubled/fourfold link bases | Twice/four times the later link word. |
| Adjusted address | Fourfold saved base minus `0x96`. |
| Working base | Four times the adjusted address. |
| External base | A retained word from external fixed state. |

The shifted and scaled result bases have 25 zero low bits. The small base ranges from zero through `0x3F8` in multiples of eight. Its half is exact and nonnegative. Scaled addresses can wrap.

### Initial mutation and zero read-back

The final dependency before direct mutation supplies a paired result. Its upper word is used as a base for a word store at offset `0x14`, receiving the shifted result base. Its low byte is then stored at shifted-result-base offset `9`.

The scaled result base is stored as a word at offset `0x54` of the final paired result’s lower word multiplied by 256. The byte at shifted-result-base offset `9` is then replaced by the shifted result base’s low byte: zero under the stated arithmetic model.

The routine clears scaled-result-base offset `0x14`, reads its offset-`5` byte, clears small-base offset `0x14`, and stores the byte as a zero-extended word at scaled-result-base offset `0x34`. It then reads back scaled-result-base offset `0x14`.

**That read-back is zero under ordinary sequential memory.** The intervening small-base store also writes zero; the same-scaled-base offset-`0x34` word is disjoint from its offset-`0x14` word, including modular address addition. No dependency intervenes. Aliasing among these stores cannot produce a nonzero read-back.

Small-base offset `0x14` is cleared again, followed by two byte stores of the read-back’s low byte at small-base offset `0x15`.

### Saved field and early link publication

The byte at fixed address `0x05` is retained before fixed byte `0x01` receives the small base’s low byte. The retained byte becomes a zero-extended address base. Its offset `0x15` receives the low byte of half the small base.

Scaled-result-base offset `0x11` receives the retained early word’s low byte. The full retained early word is stored at read-back-derived offset `0x54`, after which scaled-result-base offset `0x11` is cleared. Under the ordinary model, the word destination is fixed address `0x54`; the retained early word’s low byte is itself zero.

The word at the retained byte-selected base’s offset `0x54` is saved, then replaced by the read-back value. The saved field word therefore denotes the value before replacement, not a fresh later read.

Small-base offset `0x34` next receives half the small base. A word read from scaled-result-base offset `0x74` supplies a retained address for the following publication sequence. Its offset `0x54` first receives the shifted linking word. A separate self-linking update uses two represented reads of small-base offset `0x74`: one supplies the destination base, the other the word stored at its offset `0x54`. Their relative operand-evaluation order is unresolved.

Before the fixed-address word update at `0x54`, the retained-address sequence continues in this order:

- Saved-field-word offset `0x24` receives the saved field word.
- The retained address’s offset `9` receives the saved field word’s low byte.
- The retained address’s offset `0x54` receives the retained early word.
- Saved-field-word offset `0x24` receives the saved field word again.
- The retained address’s offset `9` receives the saved field word’s low byte again.
- Small-base offset `0x14` receives the shifted linking word.

Only then does fixed word `0x54` receive twice the saved field word. Small-base offset `0x14` receives the unscaled saved field word twice consecutively. Two byte stores at small-base offset `0x15` use the low byte of the fourfold saved base; fixed byte `0x15` then receives the small base’s low byte.

These are distinct observable accesses. Similar later destinations do not erase their significance, particularly when addresses alias.

### Intermediate links before the later link bases exist

Fourfold-saved-base offset `0x54` first receives the retained early word. Small-base offset `0x34` receives the fourfold saved base. A fresh small-base offset-`0x74` word is then read and doubled to establish the **earlier doubled link**.

Fourfold-saved-base offset `0x54` is replaced by the fourfold saved base itself. Its offset `0x15` receives the low byte of eight times the saved field word. Saved-field-word offset `0x44` receives the earlier doubled link.

A byte read from fourfold-saved-base offset `5` selects a zero-extended base; the word at that base’s offset `0x74` establishes the **first byte-selected link**. Its offset `0x44` receives the earlier doubled link.

Fourfold-saved-base offset `0x15` is then replaced by that base’s own low byte. Its offset `0x0D` receives the first byte-selected link’s low byte, while offsets `0x14` and `0x54` receive the fourfold saved base as words.

The subsequent word read at fourfold-saved-base offset `0x64` establishes another retained address. That address’s offset `0x0D` receives the first byte-selected link’s low byte, and its offset `0x14` receives the address itself.

A word is next retained from fourfold-saved-base offset `4`, establishing a **probe base**. Earlier-doubled-link offset `9` receives the first byte-selected link’s low byte, and its offset `0x44` receives eight times the saved field word.

The first byte read from probe-base offset `5` occurs after those stores. Fourfold-saved-base offset `9` then receives the earlier doubled link’s low byte. The first byte-selected link’s offset `0x44` is replaced by that probe byte as a zero-extended word.

Fourfold-saved-base offset `0x14` receives eight times the saved field word. Earlier-doubled-link offset `0x15` receives the probe base’s low byte, and its offset `0x44` is replaced by the fourfold saved base.

A second, distinct byte read from probe-base offset `5` follows. Fourfold-saved-base offset `0x15` receives the low byte of eight times the saved field word before a word is read from the second probe byte’s zero-extended base at offset `0x74`. This word establishes the **later link word**.

Fourfold-saved-base offset `0x15` then receives the probe base’s low byte, offset `0x54` receives the fourfold saved base, offset `9` receives the later doubled link base’s low byte, and offset `0x14` again receives eight times the saved field word.

The earlier doubled link and later doubled link base have different load origins. Equality is possible but not guaranteed. Intervening writes may also make the two probe-byte reads differ.

### Constants and repeated linking

Numeric `0x3A` is stored as a byte at the later fourfold link base, as a halfword at eight times the later link word, and as a word at later-fourfold-link-base offset `0x20`, in that order.

Working-base offset `0x20` receives consecutive word stores of `0x20`, `0x2F`, a zero-extended byte freshly read from working-base offset `4`, and `0x20`. The byte read occurs after the first two stores.

The external base is retained before fixed word `0x60` receives `0x20`. No subsequent change to that external state refreshes the retained base.

Each following linking group orders four stores: the later fourfold link base as a word at a scaled destination’s offset `0x54`; the working base’s low byte at external-base offset `0x19`; the external base’s low byte at working-base offset `0x11`; and the scaled destination base as a word at external-base offset `0x34`.

The first group uses eight times the saved field word as its scaled destination. Subsequent repeated groups use eight times the adjusted address. Both byte values and the external base remain retained throughout.

Repetition is explicitly represented. Its exact multiplicity is not specified by this contract; domain meaning and instruction-level fidelity remain **documented_only**. The groups are not established as retries or safely removable idempotent operations.

### Tail state and retained arguments

After the repeated region, the routine saves fixed word `0xA9`, then later-fourfold-link-base offset `0x74`. Only afterward does fixed byte `0x3A` receive the low byte of eight times the adjusted address plus `0x30`.

Later-doubled-link-base offset `0x14` is saved for final argument three, followed by a saved word from working-base offset `4`. The working base’s low byte is stored at later-doubled-link-base offset `0x0D`; working-base offset `8` receives `0x6C`; working-base offsets `0x0D` and `9` receive the external base’s low byte. Later-doubled-link-base offset `0x54` receives that base itself.

Fixed byte `0x67` receives the saved `0xA9` word’s low byte. A word is then read from later-doubled-link-base offset `0x44`; afterward, a fresh fixed-byte `0x67` read supplies the write to fixed byte `0x21`.

The offset-`0x44` word supplies its low byte to working-base offset `0x10` and its full value to external-base offset `0x54`. A right-shifted byte is stored at later-doubled-link-base offset `1`, using the working base’s low byte as the shift count. Signed-operand behavior and counts of 32 or greater are unresolved; no five-bit count mask is established. External-base offset `0x54` is then replaced by the working base.

Working-base offset `0x40` is saved. External-base offset `0x74` receives the earlier saved working-base offset-`4` word; working-base offset `0x10` receives the saved offset-`0x40` word; external-base offset `0x44` receives the later doubled link base.

A fresh fixed-byte `0x67` read supplies working-base offset `9`. Later-doubled-link-base offset `9` receives the working base’s low byte, and working-base offset `0x44` receives the saved full `0xA9` word. A word read from working-base offset `0x54` establishes a **newer base**, followed by another distinct fixed-byte `0x67` read supplying working-base offset `9`.

The newer base’s offset `0x0D` receives the low byte of the saved later-fourfold-link-base offset-`0x74` word. Later-doubled-link-base offset `0x54` is restored from its saved offset-`0x14` word. Working-base offset `0x14` is freshly read; later-doubled-link-base offset `0x11` receives the same saved offset-`0x74` low byte. Working-base offset `9` receives the newer base’s low byte, and offset `0x44` receives the newer base as a word.

A **late base** is loaded from later-doubled-link-base offset `4`. A halfword `0x65` is stored at twice that base before its offset-`0x64` word is saved for final argument two.

The newer base’s offset `0x11` receives the freshly read working-base offset-`0x14` word’s low byte; its offset `0x54` receives word value decimal `100`. The late base’s offset `0x74` is then saved for final argument four.

Finally, a word from later-doubled-link-base offset `0x64` supplies another destination base. Later-doubled-link-base offset `9` receives the late base’s low byte. The destination base’s offset `0x54` receives the saved second argument, and a word store at twice that saved argument writes the destination base itself.

The final indirect transfer follows. Later memory contents do not replace its saved arguments.

## Side effects

Direct effects include byte, halfword, and word writes through retained, scaled, byte-selected, and freshly loaded addresses. Computed accesses may overlap each other or fixed state.

Fixed interactions include the byte read at `0x05`; byte writes at `0x01`, `0x15`, `0x21`, `0x3A`, and `0x67`; word writes at `0x54` and `0x60`; and the unaligned word read at `0xA9`. Under the ordinary model, the read-back-derived store also targets `0x54`.

No explicit allocation, release, lifetime extension, or ownership transfer is established. Pointer-like stores do not establish ownership. Dependencies have no established global-preservation or resource-management guarantees.

No explicit null check, bounds check, error result, recovery, or rollback is represented. Earlier effects may remain if a later access faults or a dependency does not return. Purity, atomicity, idempotence, reentrancy, and thread safety are not established.

## Dependencies

| Opaque reference | Scope |
|---|---|
| F-unresolved-01 | Invocation sites before direct mutation; not a claim that they share a target. |
| F-unresolved-02 | Final indirect transfer with four represented arguments. |

Only F-63ab1d52eda5 has an established mapped identity. Dependency calling conventions, implicit inputs, secondary-result provenance, memory effects, ownership effects, errors, and return guarantees remain **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

### Input contribution and boundaries

With truncating 32-bit shifts, third-argument values `1` and `65` both contribute `0x04000000` after the combined 26-bit shift. Only that contribution is equal.

If the small-base-producing result’s low seven bits are zero, the small base is zero. If all seven are set, it is `0x3F8`.

### Zero read-back

Assume valid accesses, ordinary sequential memory, and no external mutation. Even if the scaled result base and small base are both zero, their offset-`0x14` stores both write zero. The offset-`0x34` store cannot alter that word. The read-back and following two small-base offset-`0x15` byte stores must therefore be zero.

### Early retained-address ordering

Suppose the saved field word is `0x1234`, the retained scaled-offset-`0x74` address is `0x5000`, the retained early word is `0x11223300`, and the scaled-result-producing dependency word is `1`.

The shifted linking word is `0x04000000`. Before fixed word `0x54` receives `0x2468`, the specified sequence includes two word writes of `0x1234` at `0x1258`, two byte writes of `0x34` at `0x5009`, the intervening word write of `0x11223300` at `0x5054`, and the small-base offset-`0x14` write of `0x04000000`. These are event values, not final-memory guarantees.

### Earlier and later links remain distinct

Suppose the saved field word is `0x1000`, the earlier doubled link is `0x2000`, the first byte-selected link is `0x9000`, and the first probe-byte read returns `0x7F`.

The first byte-selected link’s offset `0x44` receives `0x2000`, then later `0x0000007F`. Earlier-doubled-link offset `0x44` receives `0x8000`, then `0x4000`.

If the later link word is subsequently loaded as `0x3000`, the tail’s doubled link base is `0x6000`, not `0x2000`.

### Saved state versus fresh reads

If the adjusted address is `0x102`, fixed byte `0x3A` receives `0x40`, after both preceding saved-word reads.

If the saved `0xA9` word has low byte `0xAB`, the explicit `0x67` write uses `0xAB`. A later read uses the byte then present at `0x67`, including changes caused by overlapping computed writes. The saved full word remains unchanged.

### Partial completion

A fault does not imply rollback or a normal error return. If the final transfer is reached, its four arguments retain the specified constant and saved-load origins.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, interface completeness, and instruction-level fidelity.
- Concrete dependency identities and complete invocation-site argument schedule.
- Endianness, memory-map validity, unaligned-access support, and access atomicity.
- Signed overflow, signed right shifts, oversized shift counts, and actual address arithmetic.
- Relative operand-evaluation order of the two early self-linking reads.
- Aliasing effects outside the proved zero-read-back interval.
- Object boundaries, capacities, lifetimes, ownership, and dependency resource effects.
- Concurrent mutation and access-triggered hardware behavior.
- Exact repeated-region multiplicity as specified by this document.
- Whether the final target returns.

These uncertainties do not make the early read-back arbitrary under ordinary sequential memory semantics.

## Evidence

The supplied static representation establishes the described access widths, retained-value origins, ordered early linking transitions, distinct earlier and later links, fixed-state interactions, and final argument origins.

The early zero-read-back deduction follows from the zero initialization, intervening zero store, disjoint same-base word ranges, and absence of intervening dependency invocations.

The source comments, prior draft, and reviewer feedback are not independent evidence. No dependency implementations, instruction-level confirmation, memory map, or execution trace were available. No runtime tests have been performed.
