<!-- Trusted provenance: F-db0ea60c45d8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-db0ea60c45d8

## Purpose

F-db0ea60c45d8 invokes an ordered sequence of indirect dependencies, performs mixed-width memory reads and writes, and finishes with an indirect dispatch carrying four word arguments.

The supplied static representation establishes access widths, arithmetic relationships, argument sources, and ordering. It does not establish a business-level purpose. Terms such as “publication,” “field,” and “link” below identify address relationships only; they do not establish synchronization, object layout, ownership, or data-structure membership.

This contract distinguishes:

- **Established static evidence:** relationships directly supported by the supplied representation.
- **Conditional arithmetic deductions:** consequences under an ordinary 32-bit machine-bit interpretation.
- **documented_only:** unresolved behavior for which no implementation requirement is invented.

No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no declared result value. Effective inputs nevertheless include:

- Incoming machine state used to derive the first indirect target.
- An incoming word used in an early shifted argument.
- Ordinary dependency results, including selected 64-bit results.
- Auxiliary machine-word outputs from dependencies.
- Memory at absolute and computed addresses.
- An unresolved terminal dispatch target.

A significant memory input is the 32-bit word at absolute address **0x087FBBBC**. It is sampled during direct mutation, not at function entry. Its retained value becomes the **global-derived base**.

The function reaches its represented return if the terminal dispatch returns normally. No meaningful return value, success indicator, or guarantee of return is established.

### Widths and arithmetic

| Item | Width or interpretation |
|---|---|
| Byte access | 8 bits |
| Halfword access | 16 bits |
| Word access | 32 bits |
| Selected dependency results | 64 bits |
| Address-bearing arithmetic | Represented using 32-bit quantities |

A byte store retains the low eight bits; a halfword store retains the low sixteen bits. Byte reads used as word values are zero-extended. Selected 64-bit results supply low and high 32-bit words or fields beginning at bit positions 34, 36, and 44. These extractions do not establish memory byte order.

Unsigned left shifts discard bits beyond bit 31. Unsigned right shifts introduce zeroes. Intermediate truncation is significant: a later right shift does not recover discarded bits.

Some operations have signed-looking operands. Their overflow, signed-shift, and address-conversion behavior remains **documented_only**. Arithmetic deductions explicitly identified as ordinary 32-bit machine interpretation use wraparound bit patterns; they do not assert portable source-language semantics.

### Preconditions for completing execution

Every reached indirect target must support the actual calling convention and be executable. Every reached memory access must permit the required address, width, and alignment.

The function visibly performs no validation of targets, null or low addresses, memory extent, alignment, dependency success, or integer-derived address suitability. These are execution prerequisites, not enforced input checks.

## Behavior

### Ordered dependency phase

A long straight-line sequence of indirect invocations precedes the first explicit direct data store. No controlling conditional branch or loop is represented in this phase.

The first target is derived from incoming return-location-related machine state with displacement 0xFFE. Subsequent targets use embedded location values with the same displacement pattern. This does not establish a shared implementation or callback table.

Arguments include shifted dependency results, high words of 64-bit results, masked fields, duplicated values, explicit zeroes, and unresolved auxiliary outputs. Positions remain significant: an auxiliary output is not interchangeable with an explicit zero.

An early word-producing invocation is followed by a consumer receiving:

1. The produced word shifted left eight bits.
2. Bits 20–23 of that word.
3. An incoming word shifted left ten bits.

Other consumers receive transformed portions of paired-word results. Some argument values are explicitly initialized to zero and remain zero through subsequent shifts. Other shift chains require intermediate 32-bit truncation.

Every represented invocation retains its position, even when its ordinary result is unused. An invocation with no explicit arguments does not establish zero-valued argument registers. Unknown dependencies may alter memory, fail, or not return; global preservation and ownership behavior cannot be assumed.

### Entry into direct mutation

The last paired-word dependency result supplies two initial destinations: its high word plus 0x14, and its low word multiplied by 256 plus 0x54.

Retained earlier results supply a 25-bit-shifted base, a separately 2²⁵-scaled base, and a small index.

The first five explicit stores have this order:

| Order | Effect |
|---:|---|
| 1 | Store the retained 25-bit-shifted word at the final result’s high word plus 0x14 |
| 2 | Store the high word’s low byte at the shifted base plus 9 |
| 3 | Store the separately 2²⁵-scaled word at the final result’s low word multiplied by 256 plus 0x54 |
| 4 | Overwrite the byte at the shifted base plus 9 with that base’s low byte |
| 5 | Clear the word at the separately scaled base plus 0x14 |

These destinations are not established as distinct. Under ordinary 32-bit shift interpretation, the shifted base has a zero low byte, so the fourth store writes zero. The earlier byte-store event remains part of the represented behavior.

### Early address-derived mutation

The small index is obtained from a word shifted left eight bits, masked to fifteen low bits, and shifted right six bits. It is a multiple of four between zero and 508. Its doubled base is a multiple of eight between zero and 1016.

The early direct region includes:

- Two clears of the word at the small-index doubled base plus 0x14.
- Repeated byte stores at that base plus 0x15, overlapping the cleared word.
- A byte read at the separately scaled base plus 5 and a word publication of its zero-extended value at offset 0x34.
- A later word read at that scaled base plus 0x14.

The scaled-base clear precedes the byte read; the first small-index-derived clear precedes publication at offset 0x34; the scaled-base offset-0x14 read follows that publication. Because intervening destinations may alias, that read is not unconditionally zero.

A byte read at absolute address 0x05 becomes an address base for a byte store at offset 0x15 and word accesses at offset 0x54. The offset-0x54 word is read before being replaced. Its captured value is the **seed word** used below.

Further mutation includes self-address stores, repeated stores to identical destinations, and reads through previously loaded words. A loaded word at offset 0x74 becomes another base. Elsewhere, a zero-extended byte from offset 5 becomes the base of a word read at offset 0x74. No allocation or object validity follows from these uses.

The direct region uses byte offsets including 1, 5, 8, 9, 0x0D, 0x10, 0x11, 0x15, and 0x19. Word offsets include 4, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. Offset 0x64 is decimal 100, distinct from 0x74.

These offsets describe accesses, not a proven structure layout.

### Publication-base derivation and address restrictions

Several early destinations use four times the seed word. That fourfold value is subsequently reduced by 0x96, producing the **adjusted base**. Four times the adjusted base becomes the **publication field base**.

Under ordinary 32-bit machine interpretation:

- The fourfold seed value is a multiple of four.
- The adjusted base is congruent to 2 modulo 4.
- The publication field base is congruent to **8 modulo 16**.
- Its offset-4 word starts at an address congruent to **12 modulo 16**, occupying residues 12–15.

Consequently, the publication field base’s offset-4 word **cannot overlap the byte at absolute address 0x3A**, whose address is congruent to 10 modulo 16. This remains true with 32-bit wraparound. In particular, publication field base plus 4 cannot equal 0x3A.

This arithmetic restriction applies to that address family, not to every computed destination. The later **doubled-link base** is twice a word obtained from a byte-indexed offset-0x74 read. It is not restricted to a multiple of eight and can yield an offset-0x14 word overlapping 0x3A.

### Constants and global sampling

A later sequence stores 0x3A at three computed destinations: as a byte at a fourfold address, as a halfword at an eightfold address, and as a word at offset 0x20 from the fourfold address.

The word at publication field base plus 0x20 then receives:

- 0x20.
- 0x2F.
- A zero-extended byte read from publication field base plus 4.
- 0x20 again.

The byte read occurs between the second and third stores. These character-like constants do not establish text output.

**After the final computed word store of 0x20, the function reads the word at 0x087FBBBC. Only afterward does it store word value 0x20 at absolute address 0x60.**

The global-derived base is the retained result of that read. Earlier effects may influence memory before sampling. Later writes to the sampled location do not themselves replace the retained value. Hoisting the read to entry or moving it after the absolute store would change the established access order.

### Repeated publication region

Each recurring group contains these accesses, in order:

1. A word store at a scaled base plus 0x54, carrying a retained scaled-link value.
2. A byte store at global-derived base plus 0x19, carrying the publication field base’s low byte.
3. A byte store at publication field base plus 0x11, carrying the global-derived base’s low byte.
4. A word store at global-derived base plus 0x34, carrying the scaled base.

The first group uses eight times the seed word as its scaled base. Later groups use eight times the adjusted base. The scaled-link payload is four times the word whose doubled value supplies the doubled-link base.

The absolute global location is not reread for each group. All groups use the retained global-derived base.

Every represented repetition remains a distinct access group. Exact multiplicity is **documented_only** here; that limitation is not permission to collapse the region to its final memory contents.

### Late capture order and aliasing

The transition out of repetition has this established order:

| Order | Access |
|---:|---|
| 1 | Read a word at absolute address 0xA9 |
| 2 | Read a word at retained scaled-link base plus 0x74 |
| 3 | Store a byte at absolute address 0x3A |
| 4 | Read a word at doubled-link base plus 0x14 |
| 5 | Read a word at publication field base plus 4 |

The byte at 0x3A is derived from eight times the adjusted base plus 0x30, truncated to eight bits under machine-bit interpretation.

The doubled-link offset-0x14 word can overlap 0x3A. Its capture must therefore include the preceding byte store’s effect when such overlap occurs. This captured word later supplies terminal argument three.

The publication-field offset-4 word is also captured after the byte store, but **numeric overlap with 0x3A is excluded by its address congruence**. Its ordering remains established without an invented alias.

Subsequent byte stores affect doubled-link base plus 0x0D and publication field base at offsets 8, 0x0D, and 9. The offset-8 store writes 0x6C. The word at doubled-link base plus 0x54 first receives that base and is later overwritten by the captured offset-0x14 word.

### Subsequent mutation and terminal arguments

The retained word from 0xA9 supplies a byte store at absolute address 0x67. A word read at doubled-link base plus 0x44 intervenes before a byte read at 0x67 is published to absolute address 0x21.

Additional computed stores intervene before later reads of 0x67. Those reads cannot unconditionally be replaced with the original word’s low byte: intervening aliasing or externally changing storage remains relevant.

Later effects include:

- Two word stores at global-derived base plus 0x54: first a loaded word, then the publication field base.
- A word store at global-derived base plus 0x74 carrying the earlier publication-field offset-4 capture.
- A word store at global-derived base plus 0x44 carrying the doubled-link base.
- A byte store at publication field base plus 0x10, later overlapped by a word copied from its offset 0x40.
- A word store at publication field base plus 0x44 carrying the full retained word from 0xA9, later replaced by another word.
- Address derivation from a word read at publication field base plus 0x54.

A byte store at doubled-link base plus 1 uses a signed-looking right shift. Its count is the publication field base’s low byte. Under the ordinary 32-bit interpretation, possible counts are **8, 24, 40, …, 248**, not every value from zero through 255. Signed-right-shift interpretation and behavior for counts at least 32 remain **documented_only**; modulo-32 masking is not established.

A word read at doubled-link base plus 4 supplies a late-loaded base. A halfword store of 0x65 at twice that base precedes the read at its offset 0x64. Further stores intervene before the read at its offset 0x74.

Other terminal-region effects include a word store of decimal 100 at another loaded base plus 0x54, a word read at doubled-link base plus 0x64, and a final word store at twice the retained late offset-0x64 value.

The terminal dispatch receives four represented word arguments:

1. Constant 0x72.
2. The word read at late-loaded base plus 0x64.
3. The doubled-link offset-0x14 word captured after the byte store at 0x3A.
4. The later word read at late-loaded base plus 0x74.

No explicit mutation or cleanup follows the terminal dispatch.

## Side effects

Effects comprise all reached indirect invocations and ordered direct accesses.

Absolute-address activity includes:

- Byte read at 0x05.
- Byte stores at 0x01, 0x15, 0x3A, 0x67, and 0x21.
- Later byte reads at 0x67.
- Word stores at 0x54 and 0x60.
- Word reads at 0xA9 and 0x087FBBBC.

Mutation is incremental, not transactional. A later failure has no represented rollback of earlier effects.

No explicit allocation, release, reference counting, ownership transfer, locking, retry, diagnostic, or error translation is established. Unknown callees may have such effects, but none can be assumed. Overwriting a pointer-like word does not establish release of its former referent.

Atomicity, concurrency, reentrancy, and volatile or device-memory semantics are **documented_only**. Repeated accesses must not be discarded solely because final ordinary-memory contents appear equivalent.

## Dependencies

The supplied dependency map identifies only F-db0ea60c45d8. The following opaque identifiers classify unresolved invocation surfaces; they do not identify inspected implementations.

| Opaque ID | Surface | Established relationship |
|---|---|---|
| F-unresolved-001 | Entry-derived invocation | Target uses incoming machine state plus 0xFFE |
| F-unresolved-002 | Subsequent indirect invocations | Ordered calls using embedded-location-derived targets and transformed arguments |
| F-unresolved-003 | Terminal dispatch | Receives four words beginning with 0x72 |

F-unresolved-002 denotes a class of invocation sites, not a proven single callee.

For each dependency, identity, calling convention details, memory effects, global preservation, ownership behavior, failure signaling, and return guarantees remain **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

### Extraction and truncation

If the early word-producing dependency returns 0x12ABCDEF, the following consumer receives 0xABCDEF00 and 0x0000000A in its first two represented positions. Its third argument still depends on incoming state.

For unsigned 32-bit arithmetic, shifting 0xFF123456 left eight bits and then right eight bits yields 0x00123456.

### Small-index boundary and overlap

An index-producing word of 0x7F produces index 508 and doubled base 1016. Zero produces doubled base zero; neither is visibly rejected.

If that doubled base is 0x100, the word at 0x114 overlaps later byte stores at 0x115. Treating them as independent fields would violate the represented layout.

### Publication address restriction

If the seed word is 0x100, its fourfold value is 0x400, the adjusted base is 0x36A, and the publication field base is 0xDA8. Its offset-4 word occupies 0xDAC–0xDAF, not 0x3A.

The general modulo-16 restriction excludes overlap with 0x3A for every seed under the stated machine interpretation. A scenario requiring publication field base plus 4 to equal 0x3A is unreachable under that interpretation.

### Reachable late overlap

Suppose the doubled-link base is 0x26 and the required accesses are permitted. Its offset-0x14 word begins at 0x3A. The absolute byte store therefore changes one byte of that word before capture.

Terminal argument three must use the post-store capture, with the resulting word value determined by platform byte order. The publication-field offset-4 read still follows in the established order, without sharing this numeric overlap.

### Global sampling

If the word at 0x087FBBBC is 0x1000 at its represented read, the repeated groups use retained base 0x1000, including destinations 0x1019 and 0x1034.

Earlier effects can influence the sampled contents. Later memory changes do not retroactively change the retained base.

### Failure and completion

If an intermediate dependency never returns, later direct accesses are not reached. If a later memory access fails, earlier effects have no represented rollback. If the terminal dispatch returns normally, the function reaches its represented return without further explicit mutation.

## Uncertainties

The following remain **documented_only**:

- High-level purpose, valid callers, and implicit entry-state requirements.
- Dependency identities and auxiliary-output meanings.
- Signed-looking arithmetic, overflow, and excessive-shift behavior.
- Byte order, alignment, mappings, permissions, and object lifetimes.
- Aliasing not excluded by established address arithmetic.
- Any distinct physical aliasing introduced by unknown memory mappings.
- Ownership and interpretation of the global-derived base.
- Ordinary-memory, externally changing, or device-visible storage semantics.
- Exact publication-group multiplicity in this contract.
- Whether the terminal transfer is accurately represented as an ordinary returning call.
- Error consequences, concurrency guarantees, and final global invariants.

These unknowns do not erase the global sampling point, the late access order, or the publication-field non-overlap deduction under ordinary 32-bit address interpretation.

## Evidence

This contract uses only the supplied static representation as behavioral evidence. The prior draft and reviewer feedback are not independent evidence.

Established observations include the represented parameterless interface, indirect-target relationships, widths, argument transformations, direct access sequence, retained global read, and terminal argument sources.

The publication-field restriction follows independently from the represented derivation: a fourfold seed value is reduced by 0x96 and multiplied by four. The resulting address is congruent to 8 modulo 16, so its offset-4 word occupies residues 12–15 and cannot contain address 0x3A.

The late sequence independently establishes reads at 0xA9 and scaled-link offset 0x74, followed by the byte store at 0x3A, then captures at doubled-link offset 0x14 and publication-field offset 4. Only the former capture has the stated possible numeric overlap with 0x3A.

Comments and representation warnings indicate limitations; they do not prove callee semantics or memory layout. No dependency inspection, runtime execution, or tests contributed evidence.
