<!-- Trusted provenance: F-9a8e7ef9b9dd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9a8e7ef9b9dd

## Purpose

F-9a8e7ef9b9dd invokes an ordered series of unresolved dependencies, transforms their result bit patterns, and performs direct memory reads and writes through computed addresses and fixed low addresses. It concludes with an unresolved indirect transfer represented as a call, followed by a return.

No application-level purpose is established. The evidence does not identify a parser, formatter, allocator, constructor, or device initializer. Character-like constants and pointer-like accesses do not establish text output or an object model.

This contract distinguishes:

- **Established static evidence:** visible operations, widths, data dependencies, and ordering in the supplied representation.
- **Inferred intent:** interpretations compatible with those observations but not required behavior.
- **documented_only:** unresolved execution semantics or documentary gaps explicitly excluded from an unconditional equivalence claim.

All behavioral obligations are conditional on the supplied representation accurately describing executable behavior.

## Interface

### Explicit arguments and result

The represented interface accepts two opaque **32-bit words** and has no explicit return value.

The first dependency invocation receives the two explicit words unchanged, in their original order, as its first two visible arguments. Neither word is established as a pointer, size, handle, flag set, or ownership-bearing resource.

There is no represented success indicator, error code, result structure, or explicit output-buffer argument.

### Implicit inputs

Execution also depends on:

- An incoming register-resident word.
- Incoming control-address state selecting the first indirect target.
- Ordinary and secondary register results of dependencies.
- Memory subsequently read through computed addresses.
- Fixed-address storage.
- A separate global 32-bit word whose captured value becomes an address base.

These inputs are not reducible to the two explicit arguments without additional calling-convention and environment information.

### Widths and arithmetic

| Quantity or access | Represented width |
|---|---:|
| Explicit argument | 32 bits |
| Ordinary word result, load, or store | 32 bits |
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Combined dependency result | 64 bits |
| Most address calculations | 32-bit quantities |

Byte stores retain the low eight bits; halfword stores retain the low sixteen. Byte loads used as word values are zero-extended.

Descriptions of left shifts use a **32-bit bit-vector interpretation**: upper bits shifted out of the word are discarded. Sequential transformations retain their intermediate truncations. This convention describes the represented bit processing; it does not establish signed-overflow behavior, address wrapping, or replacement-language semantics.

A combined 64-bit result can supply separate low and high 32-bit words. Logical right shifts of the complete result by 36 and 44 bits instead yield at most 28 and 20 significant bits. Those extractions are not interchangeable with the high word.

Endianness, alignment requirements, signed right-shift semantics, and excessive variable-shift counts remain **documented_only**.

### Preconditions and ownership

Normal completion requires every reached target and memory access to be supported by the actual execution environment.

No bounds, null, alignment, allocation-success, or target-validity checks are represented. Fixed low addresses are actual represented access destinations and sources, not automatically optional or invalid.

No ownership transfer, allocation boundary, retention rule, or release responsibility is established. Unknown dependencies may change ownership, resource lifetime, globals, or accessible memory.

## Behavior

### Ordered dependency processing

The function first performs a long straight-line series of indirect invocations. No explicit conditional branch or loop is represented in this phase.

The entry invocation, identified here as F-U001, receives four visible arguments:

1. The first explicit word.
2. The second explicit word.
3. The incoming implicit word shifted left by 22 bits.
4. The same shifted word again.

Its target is derived from incoming control-address state plus `0xFFE`. Subsequent targets are generally derived from embedded control locations plus the same offset. A shared offset does not establish a common executable identity, dispatch table, or shared signature.

The remaining dependency occurrences, grouped as F-U002, include invocations with:

- No explicitly represented arguments.
- An ordinary result shifted left by eight bits.
- Separate low and high words from a combined result.
- Secondary register results, sometimes shifted.
- Duplicated arguments and explicit zero words.
- Masked or shifted earlier results retained across intervening calls.

An invocation without visible arguments does not establish zero argument registers or irrelevant hidden state. Ignored results do not establish absence of effects. Dependency order must remain distinguishable; purity, idempotence, register preservation, and global preservation are not established.

The transformations include left shifts ranging from small field alignment to shifts by 30 or 31 bits, unsigned right shifts, masks selecting portions of words, and scaling by powers of two. Retained fields include low 24-, 21-, 20-, 19-, 18-, 17-, 16-, 15-, 13-, and 11-bit portions, as well as a single bit.

Some arguments are visibly derived from words set to zero. Their arithmetic contribution remains zero, but the receiving invocations remain potentially observable.

The complete target-resolved invocation trace and executable calling conventions are **documented_only**. This contract establishes ordered result-dependent processing, not a named protocol.

### Beginning of direct memory access

The following conceptual bases describe address expressions, not validated objects:

| Conceptual base | Derivation |
|---|---|
| Shift-derived base | A retained ordinary result shifted left by 25 bits |
| Scaled base | Another ordinary result multiplied by \(2^{25}\) |
| Small base | A result shifted left by eight, masked to 15 bits, logically shifted right by six, then doubled |

Under the stated bit-vector interpretation, the small base ranges from zero through 1016 in multiples of eight.

Following the final dependency result, the first memory effects occur in this order:

- A word containing the shift-derived base is stored at the final result’s high word plus `0x14`.
- A byte from that high word is stored at the shift-derived base plus `0x09`.
- The scaled base is stored as a word at the final result’s low word multiplied by 256, plus `0x54`.
- The low byte of the retained shift-derived base is stored again at the shift-derived base plus `0x09`.

The two byte stores use different source expressions. Their truncated values **need not differ**. In particular, a 32-bit word shifted left by 25 has a zero low byte.

The scaled base’s offset `0x14` is then cleared before its offset `0x05` is read as a byte. The small base’s offset `0x14` is cleared before that captured byte is stored, zero-extended, as a word at the scaled base’s offset `0x34`. The scaled base’s offset `0x14` is subsequently read. Another clear at the small base’s offset `0x14` precedes two byte stores at its offset `0x15`, both using the low byte of the captured word.

These operations may overlap. A byte at offset `0x15` occupies part of a word beginning at `0x14`; treating those destinations as disjoint fields would change the represented behavior.

### Memory-dependent linking and scaling

The next phase reads a byte from fixed address `0x05` and uses its zero-extended value as an address base. It also writes a byte to fixed address `0x01`.

Subsequent accesses mix captured words, repeated loads, narrow writes, and bases obtained by scaling earlier words. The computed-access inventory includes:

| Offset | Represented role |
|---|---|
| `0x01`, `0x08`, `0x09`, `0x0D`, `0x11`, `0x15`, `0x19` | Byte destinations |
| `0x04` | Word source; elsewhere byte source |
| `0x05` | Byte source |
| `0x10` | Byte and word destination |
| `0x14` | Word source and destination |
| `0x20`, `0x24`, `0x34` | Word destinations |
| `0x40` | Word source |
| `0x44`, `0x54`, `0x74` | Word sources and destinations |
| `0x64` | Word source |

This is not a structure declaration and establishes no minimum allocation size or non-aliasing guarantee.

The phase includes storing loaded bases back into memory reachable through those bases, repeated self-value stores, and byte loads followed by another address-dependent word load. Some visibly repeated source expressions are separate memory reads, not guaranteed to reproduce a previous capture.

Pointer linking is **inferred intent** only. No list, graph, object ownership, or allocation policy is established.

Fixed-address word stores include address `0x54`; fixed-address byte stores include `0x15`. Their effects can overlap later computed accesses.

### Transition into the repeated-write region

For the remaining description:

- **Root value** means the word captured earlier from offset `0x54` of the base obtained from fixed address `0x05`.
- **Adjusted value** means four times the root value, minus `0x96`.
- **Work base** means four times the adjusted value.
- **Linked base** means twice a later word obtained by reading offset `0x74` from a byte-derived base.
- **Payload base** means four times that same later word.
- **Global base** means the separately captured global address-base word.

These labels distinguish captured values; they do not assert distinct storage.

Before the repeated region, `0x3A` is written as a byte at the payload base, as a halfword at twice the payload base, and as a word at the payload base plus `0x20`. Different access widths remain significant.

The word destination at the work base plus `0x20` then receives four ordered stores:

1. `0x20`.
2. `0x2F`.
3. The zero-extended byte read from the work base plus `0x04`.
4. `0x20` again.

The byte read occurs after the second store and before the third.

**Only after the fourth store is the separate global address-base word read.** Its captured value becomes the global base. This read precedes the word store of `0x20` at fixed address `0x60`.

Earlier computed stores may affect the global word. Reading it at entry, or before the four-store sequence, is not equivalent. Conversely, subsequent uses employ the captured base; the representation does not show reloading the global for every destination.

The repeated region begins with a word store at eight times the root value plus `0x54`, followed by:

- A byte store of the work base’s low byte at the global base plus `0x19`.
- A byte store of the global base’s low byte at the work base plus `0x11`.
- A word store of eight times the root value at the global base plus `0x34`.

Later repetitions use eight times the adjusted value for the scaled destination and corresponding stored word, while retaining the captured byte sources and global base. The four-effect ordering remains significant.

The exact repetition count is not enumerated in this contract and remains a **documented_only documentary gap**, not evidence of a variable iteration count or permission to collapse repeated accesses.

### Late captures and the fixed-address calculation

After the repeated region, the ordering of captures is:

1. Read a word at fixed address `0xA9`.
2. Read a word at the payload base plus `0x74`.
3. Write a byte at fixed address `0x3A`, calculated as the low eight bits of eight times the adjusted value plus `0x30`.
4. Read a word at the linked base plus `0x14`.
5. Read a word at the work base plus `0x04`.

The fixed-address write is **between** the first two and last two captures. If address `0x3A` overlaps either later word source, the later capture includes the effect of that write. The first two captured words are already retained.

The next mutation group writes the work base’s low byte at linked offset `0x0D`, `0x6C` at work offset `0x08`, and the global base’s low byte at work offsets `0x0D` and `0x09`. It then stores the linked base itself as a word at linked offset `0x54`.

### Fixed address `0x67` and intervening aliases

The low byte of the captured word from `0xA9` initializes fixed address `0x67`. A word is then read at linked offset `0x44`, followed by a byte copy from fixed address `0x67` to fixed address `0x21`.

Computed writes subsequently occur before another read of `0x67`. They include:

- A byte at work offset `0x10`.
- Two successive word values at global offset `0x54`: first the captured linked-offset-`0x44` word, then the work base.
- A byte at linked offset `0x01`, obtained using a right shift whose count is the work base’s low byte.

The word at work offset `0x40` is read before the earlier work-offset-`0x04` capture is stored at global offset `0x74`. The offset-`0x40` capture is then stored at work offset `0x10`, followed by a word store of the linked base at global offset `0x44`.

Only then is fixed address `0x67` read again for a byte store at work offset `0x09`.

Further effects precede the next such read: a byte is written at linked offset `0x09`, the full captured `0xA9` word is stored at work offset `0x44`, and a word is read from work offset `0x54`. Fixed address `0x67` is then read again for another byte store at work offset `0x09`.

These are fresh reads. Intervening computed writes may alias `0x67`, so neither later value is guaranteed to equal its initialization byte or the value copied to `0x21`. Even the copy to `0x21` follows an intervening computed word read; no universal read-side-effect assumptions are established.

### Completion effects

The word captured from work offset `0x54` becomes another destination base. Its offset `0x0D` receives the low byte of the earlier payload-offset-`0x74` capture. The earlier linked-offset-`0x14` capture is restored at linked offset `0x54`, after which work offset `0x14` is read.

Further writes use retained values rather than reloading their original sources: linked offset `0x11` receives the payload capture’s low byte, and work offsets `0x09` and `0x44` receive respectively the low byte and full word of the captured destination base.

A word read from linked offset `0x04` supplies the base for a halfword store of `0x65` at twice that value. Its offset `0x64` is then read. The late work-offset-`0x14` capture contributes a byte at the destination base’s offset `0x11`, followed by a word store of 100 at its offset `0x54`.

The final captures are a word at offset `0x74` of the newly loaded base and a word at linked offset `0x64`. Subsequent effects include a byte at linked offset `0x09`, a word at the latter captured base plus `0x54`, and a word at twice the offset-`0x64` value loaded from the newly loaded base.

F-U003 receives four visible arguments: `0x72`, that offset-`0x64` value, the earlier linked-offset-`0x14` capture, and the final offset-`0x74` capture. A return follows in the representation; whether the transfer returns is **documented_only**.

## Side effects

Observable effects include dependency invocations and ordered memory reads and writes. No atomicity, rollback, synchronization, or transactional guarantee is established.

Aliasing can connect computed destinations, fixed addresses, global storage, and later sources. Captured values must be distinguished from fresh reads. Overwritten stores and repeated reads cannot be removed merely because ordinary final-memory contents might match.

No explicit recovery behavior is represented. A fault or non-returning dependency may leave earlier effects in place.

No identifiable allocation or release operation establishes resource ownership. Dependencies may modify globals or resource lifetimes before the direct-memory phase.

## Dependencies

| Opaque ID | Role | Established limitation |
|---|---|---|
| F-U001 | Entry indirect invocation | Target selected from incoming control state; signature and effects unresolved |
| F-U002 | Ordered subsequent dependency occurrences | A grouping, not one verified function identity |
| F-U003 | Terminal indirect transfer | Target, effects, calling convention, and return behavior unresolved |

No dependency is established as pure, memory-owning, memory-releasing, global-preserving, or arbitrary-register-preserving.

## Acceptance examples

These examples are conditional static obligations, not executed tests.

### Explicit forwarding and truncation

With explicit inputs `0x01234567` and `0x89ABCDEF`, F-U001 receives those exact first two words. With implicit incoming word 1, its third and fourth visible words are both `0x00400000`.

An ordinary result `0xFF000001` shifted left by eight contributes `0x00000100`, not an enlarged integer.

### Combined-result extraction

For combined result `0x123456789ABCDEF0`, logical right shifts by 36 and 44 yield `0x01234567` and `0x00012345`, respectively.

### Equal consecutive byte values

If the final combined result’s high word has low byte zero, both early stores at shift-derived offset `0x09` can write zero. Distinct source expressions do not require unequal bytes.

### Global capture timing

If the four-store sequence affects the global address-base storage, the subsequent global capture must observe the resulting state under the environment’s memory semantics. A pre-sequence capture is not acceptable.

### Intervening fixed-address write

If fixed address `0x3A` overlaps the later linked-offset-`0x14` source, that capture follows the byte update. The earlier `0xA9` and payload-offset-`0x74` captures remain retained.

### Fresh fixed-address reads

If a computed write between initialization of `0x67` and its first later read changes that byte to `0xA5`, the corresponding computed byte store uses `0xA5`. If another intervening write changes it to `0x5A`, the next read uses `0x5A`. Reusing the original `0xA9` low byte would not satisfy this scenario.

### Invalid access or non-returning target

An inaccessible reached address or non-returning dependency does not require normal completion. No cleanup, rollback, or error result may be invented.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid input domain, and actual calling convention.
- Dependency identities, signatures, hidden arguments, effects, and register-result interpretation.
- Reliability of the represented control flow and indirect targets.
- Endianness, alignment, low-address accessibility, and memory read side effects.
- Signed arithmetic, address overflow, negative right shifts, and excessive shift counts.
- Whether storage is ordinary memory, device-visible memory, or inaccurately represented.
- Allocation boundaries, ownership, and resource lifetimes.
- Terminal return behavior.
- Exact repeated-region multiplicity and a complete target-resolved dependency trace as published acceptance requirements.

These gaps do not justify adding validation, assuming harmless dependencies, or replacing suspicious accesses with no-ops.

## Evidence

This contract derives from the supplied static representation, independently of embedded comments, earlier prose, and reviewer assertions.

The corrected ordering obligations follow from the visible placement of the global read, the fixed-address `0x3A` write between capture groups, and the separate later reads of `0x67`. The two early offset-`0x09` stores visibly have distinct sources but no numerical-inequality condition.

Pointer linking remains inferred intent. No runtime execution, memory trace, dependency inspection, or runtime tests have been performed.
