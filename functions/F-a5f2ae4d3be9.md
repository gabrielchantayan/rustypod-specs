<!-- Trusted provenance: F-a5f2ae4d3be9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a5f2ae4d3be9

## Purpose

F-a5f2ae4d3be9 executes an ordered sequence of unresolved indirect calls, derives values from returned and additional execution state, performs mixed-width memory updates, and invokes a terminal indirect target with four arguments.

No application-level purpose is established. Character-like constants do not establish text output; pointer-like accesses do not establish objects, allocation, or ownership.

This contract distinguishes:

- **Established static evidence:** operations, widths, and dependencies represented in the supplied body.
- **Inferred intent:** possible interpretation, not required behavior.
- **documented_only:** unresolved behavior that requires additional calling-convention, arithmetic, dependency, or memory-environment evidence.

No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no explicit scalar return value. Effective inputs nevertheless include:

- Incoming control state used to select the first indirect target.
- Incoming 32-bit execution state used in early argument transformations.
- Nominal 32-bit results and represented 64-bit result containers.
- Additional result-state channels consumed independently of nominal results.
- Contents of computed-address and fixed-address storage.
- The unresolved terminal target.

The first target is formed by adding `0xFFE` to incoming control state. Later targets generally use code-associated anchors with that displacement. Executable-address interpretation, wrapping, and execution-mode implications are **documented_only**.

Observable outputs are calls and their arguments, dependency effects, memory-access effects, and the terminal invocation. Normal completion requires every reached operation to complete and the terminal invocation to return. No termination guarantee is established.

### Widths, layout, and arithmetic

| Category | Represented width |
|---|---:|
| Byte accesses | 8 bits |
| Halfword stores | 16 bits |
| Word accesses and most arithmetic | 32 bits |
| Some call-result containers | 64 bits |

Offsets are byte offsets. Repeatedly used offsets include `0x04`, `0x05`, `0x09`, `0x0D`, `0x11`, `0x14`, `0x15`, `0x20`, `0x24`, `0x34`, `0x44`, `0x54`, `0x64`, and `0x74`. These do not establish a structure, buffer size, or non-overlapping fields.

Unsigned 32-bit shifts discard bits outside that width; unsigned right shifts are logical. Byte and halfword stores retain the low eight and sixteen bits respectively. Several address calculations and shifts are represented as signed 32-bit operations. Their overflow, conversion, and signed-shift semantics remain **documented_only**; modular bit-vector examples below are conditional, not a blanket resolution of signed arithmetic.

Endianness, alignment requirements, address validity, and access-fault behavior are unresolved.

### Preconditions

Successful execution requires support for every reached indirect target and memory access. No visible target validation, bounds checking, null checking, or recovery enforces these conditions.

Fixed low-address accesses are part of the represented behavior. An environment that prohibits such accesses may fault after earlier observable effects. No caller-owned buffer, allocation obligation, or ownership transfer is established.

## Behavior

### Dependency-driven phase

The large initial phase contains indirect calls interspersed with value transformations, without a represented conditional branch or loop.

Every call remains potentially observable, including calls with no displayed arguments, ignored nominal results, or exclusively zero-valued arguments. Similar call patterns do not establish common dependency identity.

Important argument transformations include:

- Left shifts of low words, commonly by eight bits.
- Forwarding high words from 64-bit result containers.
- Masking low words to 24 bits before further transformations.
- Masks selecting 22-, 20-, 19-, 18-, 17-, 14-, 13-, 12-, and 11-bit portions.
- Logical 64-bit right shifts by 34, 36, and 44.
- Repetition of one captured value in multiple argument positions.
- Forwarding saved values across intervening calls.
- Use of additional returned execution state even when the nominal result is ignored.

The first result-processing call receives four displayed arguments: the preceding result’s low word shifted left by 18, its high word, and two copies of incoming execution state shifted left by 22.

Under 32-bit bit-vector semantics, an eight-bit left shift retains only the original low 24 bits. Shifting that result right by eight does not recover the discarded high byte. A 64-bit logical right shift by 36 produces the original high word shifted right by four; a shift by 44 produces a 20-bit fragment.

Some chained shifts eliminate all retained bits under bit-vector semantics. This does not eliminate the calls that produced or consume those values. Nor does retaining a captured value imply that intervening dependencies preserve globals or memory.

Exact complete call-site enumeration and omitted argument conventions are **documented_only** in this contract.

### Direct-memory terminology

The following are descriptive contract terms, not recovered identifiers:

- **Shifted base:** a captured result’s low word shifted left by 25.
- **Scaled base:** a separately captured 32-bit result multiplied by `0x2000000`.
- **Small index:** another captured result shifted left by eight, masked with `0x7FFF`, then logically shifted right by six.
- **Small base:** twice the small index.
- **Aligned payload:** another captured result shifted left by eight.
- **Final pair:** low and high words of the last represented 64-bit result before direct mutation.

Under bit-vector semantics, the small index is a multiple of four from zero through 508, and the small base is a multiple of eight from zero through 1016. The shifted base’s low 25 bits, including its low byte, are zero.

### Entry writes and capture-sensitive clearing

Direct mutation begins with four ordered effects: a word containing the shifted base is written at the final pair’s high word plus `0x14`; that high word’s low byte is written at shifted base plus nine; the scaled base is written at 256 times the final pair’s low word plus `0x54`; and shifted base plus nine is overwritten with the shifted base’s low byte.

The last byte is zero under the stated bit-vector interpretation. The preceding byte store remains observable.

The next access order is specifically:

1. Clear the word at scaled base plus `0x14`.
2. Read and capture the byte at scaled base plus five.
3. Clear the word at small base plus `0x14`.
4. Store the captured byte, zero-extended to a word, at scaled base plus `0x34`.
5. Read and capture the word at scaled base plus `0x14`.

The byte read precedes the small-base clear. Moving it across that clear is not part of this contract. Its value is captured before the subsequent write, rather than reread for the word assignment.

Under ordinary flat sequential memory, without external mutation or unusual address mapping, the final word read obtains zero. Later behavior uses the captured value without a null guard.

The small-base word is cleared again, followed by two consecutive byte stores at small base plus `0x15`, both carrying the captured word’s low byte.

### Fixed globals, links, and repeated updates

Next, the byte at fixed address `0x05` is read and zero-extended to obtain another base. Fixed byte `0x01` receives the small base’s low byte. The newly obtained base plus `0x15` receives the small index’s low byte.

Scaled base plus `0x11` receives the aligned payload’s low byte. A word store through the captured cleared-word value plus `0x54` follows, carrying the aligned payload; only then is scaled base plus `0x11` cleared.

The word at the newly obtained base plus `0x54` is captured before that location is overwritten with the earlier cleared-word value. Call this captured old word the **old link**. Subsequent calculations use this saved value, not a replacement read from the overwritten location.

Further accesses follow links at `0x74`, update locations at `0x24` and `0x54`, and repeat byte stores at offset nine. One linked update uses the link reached from small base plus `0x74` both as destination base and payload. Relative evaluation order between reads within that single represented assignment is not resolved here.

Two otherwise easy-to-miss fixed effects occur in this region:

- After writing a shifted captured result to small base plus `0x14`, the word at fixed address `0x54` receives the old link shifted left by one. Small base plus `0x14` is then assigned the old link twice.
- Two byte stores at small base plus `0x15`, carrying the low byte of four times the old link, precede a byte store at fixed address `0x15` carrying the small base’s low byte.

These fixed-address operations cannot be omitted as though only computed destinations were modified.

The following region uses doubled, quadrupled, and octupled values, captures links through `0x64` and `0x74`, and updates offsets including `0x0D`, `0x14`, `0x34`, `0x44`, and `0x54`. Byte sources at offset five are reread at distinct points after intervening writes. A single preserved source-byte value cannot replace these reads.

### Constants and long repeated block

A captured link, called the **constant link**, determines three ordered stores of numeric `0x3A`: a byte at four times that link, a halfword at eight times that link, and a word at four times that link plus `0x20`. These are different-width operations, not an established string.

Define the **adjusted value** as four times the old link minus `0x96`, and the **adjusted destination** as four times the adjusted value, subject to the unresolved signed-arithmetic rules.

Adjusted destination plus `0x20` receives word values in this order: `0x20`, `0x2F`, a zero-extended byte read from adjusted destination plus four, and `0x20` again. The byte read occurs after the first two word writes.

A global base is then loaded from fixed storage. Fixed word `0x60` receives `0x20` after that load and before the repeated block. The global base is captured; later writes do not imply that its backing storage is reloaded.

The repeated block preserves this order within each group:

- A scaled destination plus `0x54` receives four times the constant link.
- Global base plus `0x19` receives the adjusted destination’s low byte.
- Adjusted destination plus `0x11` receives the global base’s low byte.
- Global base plus `0x34` receives the group’s scaled value.

The first group uses eight times the old link. Subsequent groups use eight times the adjusted value. The precise repetition count is **documented_only** here; the block must not be interpreted as one logical update or a deduplicated final-state assignment.

### Late captures and fixed-address update

For the remaining behavior, the **late link base** is twice the constant link.

After the repeated block, the word at fixed address `0xA9` is captured first, followed by the word at four times the constant link plus `0x74`. The latter is the **saved linked word**.

Only after those reads, fixed byte `0x3A` receives eight times the adjusted value plus `0x30`, reduced to eight bits.

The saved word at late link base plus `0x14` is read after this fixed-byte update. The saved word at adjusted destination plus `0x04` is read afterward. Consequently, neither source is generally a pre-update snapshot. If the fixed-byte write affects either later source under the environment’s mapping and layout, that read observes the intervening update.

The next writes affect late link base plus `0x0D`, adjusted destination plus eight with byte `0x6C`, adjusted destination plus `0x0D` and nine with the global base’s low byte, and late link base plus `0x54` with the late link base itself.

### Fixed byte `0x67` and subsequent rereads

Fixed byte `0x67` now receives the low byte of the saved word from `0xA9`. The word at late link base plus `0x44` is then captured. After that read, fixed byte `0x67` is read for assignment to fixed byte `0x21`.

Several computed-address writes intervene before the next read of `0x67`:

- Adjusted destination plus `0x10` receives the captured word’s low byte.
- Global base plus `0x54` receives that word.
- Late link base plus one receives a byte from a signed right shift of that word.
- Global base plus `0x54` is overwritten with the adjusted destination.

The variable shift count is the adjusted destination’s low eight bits. Counts of 32 or greater are representable. Neither five-bit masking nor a particular oversized-count result is established.

The word at adjusted destination plus `0x40` is captured. Global base plus `0x74` receives the previously saved offset-`0x04` word; adjusted destination plus `0x10` receives the captured offset-`0x40` word; and global base plus `0x44` receives the late link base.

Only then is fixed byte `0x67` read again for a store at adjusted destination plus nine. This read must reflect any applicable preceding aliasing effects, not an assumed preserved copy of the original low byte from `0xA9`.

After a byte update at late link base plus nine and a word update at adjusted destination plus `0x44`, the word at adjusted destination plus `0x54` is loaded as another base. Fixed byte `0x67` is then read a third time and stored at adjusted destination plus nine. Intervening writes may make this read differ from either earlier read.

### Final rearrangement and transfer

The low byte of the saved linked word is written at the newly loaded base plus `0x0D`. Late link base plus `0x54` is restored from its saved offset-`0x14` word. A word is then captured from adjusted destination plus `0x14`.

Further writes place the saved linked word’s low byte at late link base plus `0x11`, the newly loaded base’s low byte at adjusted destination plus nine, and that base as a word at adjusted destination plus `0x44`.

A new base is loaded from late link base plus four. Numeric `0x65` is stored as a halfword at twice this new base. Its offset-`0x64` word is captured before byte and word updates at the preceding loaded base plus `0x11` and `0x54`; the latter receives decimal 100.

The new base’s offset-`0x74` word is captured next. Another base is then loaded from late link base plus `0x64`. Remaining writes update late link base plus nine, the last loaded base plus `0x54`, and twice the captured offset-`0x64` value.

The terminal invocation receives, in order:

1. Numeric `0x72`.
2. The captured word from the new base plus `0x64`.
3. The saved word from late link base plus `0x14`, captured after the fixed-byte `0x3A` update.
4. The captured word from the new base plus `0x74`.

These are saved values. No final reread of the third argument is represented.

## Side effects

Direct effects include byte, halfword, and word accesses; low fixed-address mutations; computed-address link changes; and repeated writes. Dependency effects are additional and unresolved.

No general non-aliasing guarantee exists. Access width and order matter independently of final memory contents. In particular:

- Fixed-address stores can affect later computed-address sources.
- Computed-address stores can affect later fixed-address reads.
- Word writes can replace earlier byte writes.
- Repeated reads of `0x67` are distinct observations.
- Captured values remain distinct from subsequent contents of their source locations.

No synchronization, atomicity, transaction, rollback, or reentrancy guarantee is established.

No explicit allocation or release is identified in the direct-memory phase. Dependencies may nevertheless allocate, release, retain, or transfer resources. Integer-shaped addresses do not establish ownership or valid lifetimes.

No visible error status or recovery path exists. Invalid targets, inaccessible memory, unsupported alignment, arithmetic behavior, or nonreturning dependencies may prevent completion after earlier effects. Exact fault signaling and propagation are **documented_only**.

## Dependencies

F-a5f2ae4d3be9 is the only supplied opaque function identity. No opaque IDs are supplied for the indirect dependencies; assigning identities or helper semantics would invent evidence.

The unresolved dependency boundary includes the initial target, subsequent anchor-derived targets, and the terminal target. Their signatures, additional result channels, global effects, ownership behavior, failure conventions, and termination properties are **documented_only**.

Nothing establishes that the terminal target performs output, dispatch, cleanup, or resource release.

## Acceptance examples

These are conditional static scenarios, not executed tests.

### Width-limited transformation

For low word `0xAB123456`, an unsigned 32-bit left shift by eight yields `0x12345600`. A subsequent logical right shift by eight yields `0x00123456`, not the original word.

### Small-index boundary

If the relevant captured result’s low seven bits are all one, the small index is 508 and the small base is 1016 under bit-vector semantics. Higher bits do not contribute.

### Capture before clearing

An observable trace must place the scaled-base byte read between the scaled-base word clear and the small-base word clear. The word store at scaled base plus `0x34` uses that captured byte. A trace placing both clears before the byte read is not equivalent.

### Intervening fixed-byte write

If the fixed byte at `0x3A` overlaps the later word source at late link base plus `0x14`, that saved word reflects the fixed-byte write according to the environment’s memory semantics. The earlier `0xA9` capture does not change retrospectively.

### Distinct reads of `0x67`

If an intervening computed-address write changes fixed byte `0x67`, the next represented read uses its changed value. The assignment to `0x21` and the two later stores at adjusted destination plus nine need not carry identical bytes.

### Fixed-global trace

For an execution reaching the relevant region, the word write at fixed `0x54` precedes the two old-link assignments at small base plus `0x14`. The fixed byte write at `0x15` follows the two preceding small-base-plus-`0x15` byte writes. Omitting either fixed effect is not acceptable.

### Partial completion

If the terminal target does not return, no normal completion is established. Earlier writes remain observable; no rollback is represented.

## Uncertainties

The following remain **documented_only**:

- Application purpose and full calling convention.
- Complete call-site enumeration, dependency identities, and omitted argument conventions.
- Semantics of additional result-state channels.
- Signed overflow, signed shifts, pointer arithmetic, and oversized shift counts.
- Endianness, alignment, address mapping, and low-address accessibility.
- Ownership, allocation boundaries, lifetimes, and dependency resource effects.
- Device-memory, asynchronous-observer, and concurrency semantics.
- Exact multiplicity of the long repeated block.
- Execution-level fidelity of the represented control-flow boundary and terminal transfer.
- Runtime outcomes for concrete incoming state.

Possible record-linking intent is an inference only. These uncertainties preclude a complete executable-equivalence claim.

## Evidence

The contract is based on static inspection of the supplied representation, independently of source comments, prior prose, and reviewer conclusions.

Specific established ordering evidence includes the byte capture between the two initial clears; the fixed word `0x54` and byte `0x15` writes; the `0xA9` and linked-word captures before the fixed byte `0x3A` update; the offset-`0x14` and offset-`0x04` captures after that update; and three separate reads of fixed byte `0x67` after its assignment.

No implementation execution, runtime trace, or tests were available. Arithmetic examples are conditional deductions from represented widths. No independently verified provenance or snapshot identifier is asserted.
