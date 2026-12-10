<!-- Trusted provenance: F-a8eaefd64451; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a8eaefd64451

## Purpose

F-a8eaefd64451 performs an ordered sequence of indirect invocations, numerical transformations, and alias-sensitive memory mutations, followed by an unresolved indirect handoff.

No application-level service is established. The representation does not establish text output, object initialization, a protocol, or a particular data structure. The supported contract concerns invocation relationships, access widths, retained values, and observable memory-access ordering.

Three evidence levels apply:

- **Established static evidence:** represented accesses, transformations, and control transfers.
- **Inferred intent:** interpretations suggested by patterns but not required by the evidence.
- **documented_only:** behavior not resolved or certified by this contract.

Every later effect is conditional on execution reaching it. An invalid access or nonreturning dependency can leave only a prefix of the effects completed.

## Interface

### Entry and completion

The presented interface declares no explicit arguments and no returned value. It nevertheless depends on incoming machine state, including:

- A control-flow value used to derive the first indirect destination.
- An incoming 32-bit register value used in early shifts.
- Results of indirect invocations, some represented as 64-bit quantities.
- Additional register outputs whose production and calling conventions are unresolved.
- Existing memory at fixed and calculated addresses.
- A fixed global word read late and retained as a publication base.

There is no established status result, returned object, output length, or allocation result.

The final interaction supplies four 32-bit arguments to an unresolved indirect destination. No result is consumed afterward. Whether that destination returns normally is **documented_only**.

### Widths and arithmetic

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword access | 16 bits |
| Word access, address-like value, most arguments | 32 bits |
| Selected invocation results | 64 bits |

Byte and halfword stores retain only the corresponding low-order bits. Unsigned byte reads used as word values are zero-extended to numerical values between 0 and 255.

Explicit unsigned 32-bit left shifts retain the low 32 bits; explicit unsigned right shifts insert zeros. A represented unsigned 64-bit right shift must occur before narrowing. It cannot generally be replaced by shifting only the low word.

Several calculations use represented signed 32-bit quantities. Signed overflow, signed left shifts, address overflow, and target-specific signed right-shift behavior are **documented_only**. Arithmetic descriptions below are conditional on the environment supporting the represented operations. Bit-vector examples explicitly assume 32-bit modular interpretation where stated.

Dividing a 64-bit result into numerical high and low words does not establish memory endianness or a complete register-return convention.

### Preconditions

No address, target, alignment, bounds, or ownership validation is represented.

Reaching completion requires all reached destinations and accesses to be supported, including low fixed addresses and a word read at unaligned address `0xA9`. Dependencies must return wherever subsequent effects are expected.

No conventional hosted-process memory map, null-page policy, or alignment tolerance may be assumed.

## Behavior

### Indirect interaction phase

A long straight-line sequence of indirect invocations precedes the explicit data-memory mutation phase. Invocations remain observable even when displayed arguments are absent, duplicated, or zero.

The first destination is obtained by adding `0xFFE` to incoming control-flow state. Most subsequent destinations use embedded location values with the same displacement. This pattern does not establish a dispatch-table lookup.

Early argument relationships include:

- A result’s low word shifted left by eight, its high word separately, and the incoming register value shifted left by ten.
- A later result’s low 24 bits shifted left by five and, separately, by two.
- Further unsigned transformations of the incoming shifted value: a left shift by seven and selection of its low 22 bits followed by a left shift by eight.
- Repetition of a shifted result in multiple argument positions.

Later interactions combine low-order masks, high words, additional register outputs, explicit zeros, and unsigned 64-bit right shifts by 34, 36, and 44 bits. Some retained unsigned values are explicitly zeroed and subsequently shifted; their derived values remain zero, without making the surrounding invocations removable.

No explicit conditional branch, retry, loop, error check, or rollback is represented in this phase. Dependencies may nevertheless change memory or globals, fault, or fail to return.

The complete invocation trace and complete calling conventions are **documented_only** in this contract.

### Initial mutations and retained bases

The following descriptive terms identify numerical values, not validated objects:

- **Large base:** an earlier 32-bit invocation result multiplied by `0x02000000`.
- **Small component:** another result shifted left by eight, masked with `0x7FFF`, then unsigned-shifted right by six.
- **Small doubled base:** twice the small component.
- **Retained shifted value:** a separate result shifted left by 25.
- **Retained byte-scaled value:** another result shifted left by eight.

Under 32-bit bit-vector interpretation, the small component is a multiple of four between 0 and 508; the small doubled base is a multiple of eight between 0 and 1016.

The initial direct effects are ordered as follows: a word containing the retained shifted value is stored at the final 64-bit result’s high word plus `0x14`; that high word’s low byte is stored at retained-shifted-value offset `9`; the large base is stored as a word at 256 times the final result’s low word plus `0x54`; and the preceding byte destination is overwritten with the retained shifted value’s low byte.

The intermediate byte write is part of the observable sequence.

Next, large-base word `0x14` is cleared and large-base byte `5` is read. Small-doubled-base word `0x14` is cleared before the captured byte is zero-extended into large-base word `0x34`. Only then is large-base word `0x14` read and retained. Possible aliases prevent unconditional replacement of this read by zero.

Small-doubled-base word `0x14` is cleared again. Two consecutive byte stores at its offset `0x15` receive the retained word’s low byte.

### Mixed-width mutations and traversals

Fixed byte `0x05` is read as an unsigned numerical base before fixed byte `0x01` receives the small doubled base’s low byte.

At the fixed-byte-derived base plus `0x15`, the small component’s low byte is stored. Large-base byte `0x11` receives the retained byte-scaled value’s low byte; that value is then stored as a word through the previously retained word plus `0x54`; afterward, large-base byte `0x11` is cleared.

The word at the fixed-byte-derived base plus `0x54` is captured before being overwritten with the earlier retained word. Call the captured value the **captured word**.

Subsequent effects include:

- Storing the small component as a word at small-doubled-base offset `0x34`.
- Loading word-valued bases through offset `0x74` and storing through them.
- Two self-referential word stores at captured-word offset `0x24`.
- Repeated byte stores at another loaded base plus `9`.
- Overwrites using the retained byte-scaled value and an earlier invocation result shifted left by 26.

Two fixed-address writes have important placement. Small-doubled-base word `0x14` first receives the result shifted left by 26. Fixed word `0x54` then receives the captured word shifted left once. The computed word subsequently receives the captured word twice.

Later, two byte stores at small-doubled-base offset `0x15` receive the low byte of four times the captured word. Only after both does fixed byte `0x15` receive the small doubled base’s low byte.

The following traversal uses fourfold and eightfold forms of the captured word. Its effects include word stores at offsets `0x14`, `0x34`, `0x44`, and `0x54`; byte stores at offsets `9`, `0x0D`, and `0x15`; word reads at offsets `4` and `0x64`; and word loads through an unsigned byte value plus `0x74`.

Two reads of the same byte at a loaded base plus `5` are separated by mutations. The later read is fresh and can select a different offset-`0x74` traversal result.

For subsequent phases:

- **Traversal word:** the last word obtained through that byte-derived offset-`0x74` traversal.
- **Terminal base:** twice the traversal word.
- **Fourfold traversal base:** four times the traversal word.
- **Adjusted scalar:** four times the captured word minus `0x96`.
- **Adjusted base:** four times the adjusted scalar.

These access patterns establish no object boundaries or linked-object abstraction.

### Literal writes and publication

The traversal word determines three literal-valued destinations: byte `0x3A` at its fourfold base, halfword `0x003A` at its eightfold base, and word `0x0000003A` at its fourfold base plus `0x20`.

Adjusted-base word `0x20` receives, in order, word `0x20`, word `0x2F`, a zero-extended byte freshly read from adjusted-base offset `4`, and word `0x20` again.

Immediately afterward, the fixed publication global is read and retained. Only then does fixed word `0x60` receive `0x20`. The read must not be moved after that store without additional alias and memory-mapping assumptions.

The retained global value is the **publication base**. Publication does not repeatedly reload that global.

Each publication group has four ordered stores:

| Destination | Width | Value |
|---|---:|---|
| Scaled base plus `0x54` | Word | Fourfold traversal base |
| Publication base plus `0x19` | Byte | Adjusted base’s low byte |
| Adjusted base plus `0x11` | Byte | Publication base’s low byte |
| Publication base plus `0x34` | Word | Corresponding scaled value |

The first group uses eight times the captured word as its scaled base and final value. Subsequent repeated groups use eight times the adjusted scalar.

No intervening invocation or data read is represented within this repetition. Repeated stores cannot be collapsed merely because their numerical operands repeat. Exact repetition multiplicity is **documented_only** in this contract; count-equivalence is not certified.

Character-data intent is only an inference. No encoding, terminator, output stream, or capacity is established.

### Final phase: opening snapshots and fixed-byte reads

The final phase begins with this access ordering:

1. Read fixed word `0xA9`.
2. Read fourfold-traversal-base word `0x74`; retain this as the **traversal snapshot**.
3. Write fixed byte `0x3A` with the low-byte result of eight times the adjusted scalar plus `0x30`.
4. Read terminal-base word `0x14`; retain this as the **restoration word**.
5. Read adjusted-base word `4`; retain it separately.

The fixed-byte mutation precedes the last two reads and can affect them through aliasing.

Terminal-base byte `0x0D` then receives the adjusted base’s low byte. Adjusted-base bytes `8`, `0x0D`, and `9` receive `0x6C`, the publication base’s low byte, and that same low byte, respectively. Terminal-base word `0x54` receives the terminal base.

Fixed byte `0x67` receives the fixed-`0xA9` snapshot’s low byte. Its subsequent uses involve three distinct reads:

- After terminal-base word `0x44` is loaded, the first read supplies fixed byte `0x21`.
- After intervening mutations, the second supplies adjusted-base byte `9`.
- After further mutations and a pointer-like word read, the third again supplies adjusted-base byte `9`.

There are two computed offset-`9` stores sourced from these fixed-byte reads, not three.

The terminal-base offset-`0x44` snapshot supplies adjusted-base byte `0x10`, publication-base word `0x54`, and a shifted byte at terminal-base offset `1`. Publication-base word `0x54` is subsequently overwritten with the adjusted base.

The shifted byte uses a represented signed right shift whose count is the adjusted base’s low eight bits. Counts from 32 through 255 have no portable 32-bit interpretation here; their target behavior is **documented_only**.

Before the second fixed-`0x67` read, adjusted-base word `0x40` is captured. Publication-base word `0x74` receives the earlier adjusted-base offset-`4` snapshot; adjusted-base word `0x10` receives the offset-`0x40` snapshot, overwriting the earlier byte there; and publication-base word `0x44` receives the terminal base.

Between the second and third fixed-byte reads, terminal-base byte `9` receives the adjusted base’s low byte, adjusted-base word `0x44` receives the fixed-`0xA9` snapshot, and adjusted-base word `0x54` is freshly read as the **pointer-like base**.

### Final phase: fresh field capture and terminal handoff

After the third fixed-`0x67` read and its adjusted-base offset-`9` store, the traversal snapshot’s low byte is stored at pointer-like-base offset `0x0D`. Terminal-base word `0x54` is then restored with the restoration word.

**Only after those two stores is adjusted-base word `0x14` freshly read.** Retain this word as the **late field snapshot**. It is not the restoration word, the fixed-`0xA9` snapshot, or a later traversal result. Both immediately preceding stores may affect it through aliasing.

Next, terminal-base byte `0x11` receives the traversal snapshot’s low byte. Adjusted-base byte `9` is then overwritten with the pointer-like base’s low byte, and adjusted-base word `0x44` is overwritten with the pointer-like base.

Consequently, the late field snapshot is captured before the terminal-base offset-`0x11` write and before those two adjusted-base overwrites. Later aliases do not change its retained numerical value.

A word is then loaded at terminal-base offset `4`; call it the **final traversal base**. A halfword destination at twice that value receives `0x0065`. The word at final-traversal-base offset `0x64` is read and retained as the **final scalar**.

**Pointer-like-base byte `0x11` receives the late field snapshot’s low byte.** Its source is the fresh adjusted-base offset-`0x14` read, not the final scalar and not the subsequent offset-`0x74` read. This byte store occurs after the offset-`0x64` read and before pointer-like-base word `0x54` receives decimal 100.

Only afterward is final-traversal-base word `0x74` read and retained. Terminal-base word `0x64` is then read as another loaded base. Terminal-base byte `9` receives the final traversal base’s low byte; the newly loaded base’s word `0x54` receives the final scalar; and a word at twice the final scalar receives that newly loaded base.

The final unresolved destination receives:

1. `0x72`.
2. The final scalar.
3. The restoration word.
4. The retained final-traversal-base offset-`0x74` word.

## Side effects

Direct fixed-address writes occur at `0x01`, `0x15`, `0x21`, `0x3A`, `0x54`, `0x60`, and `0x67`. Other effects use calculated destinations and mixed byte, halfword, and word widths.

No disjointness, endianness, atomicity, synchronization, barrier, or transactional guarantee is established. Overlapping writes may change later reads. Retained snapshots remain numerical snapshots rather than live memory references.

No direct allocation or release is identified. Dependencies are not presumed to preserve globals or reachable memory, or to allocate or release nothing. No ownership transfer, borrowing discipline, reference counting, or lifetime extension is established.

There is no represented error result, validation-failure branch, cleanup handler, or rollback. Failure may leave partial effects.

## Dependencies

F-a8eaefd64451 is the only verified opaque function identity supplied.

Other dependencies are unresolved indirect destinations derived from incoming control-flow state or embedded location values, plus the final indirect destination. No verified opaque IDs are available for them; this contract assigns none.

Displayed argument counts and result widths do not establish complete calling conventions. Apparently argument-free invocations are not presumed pure. Numerical invocation results are not presumed to identify owned allocations.

## Acceptance examples

These examples are conditional contract cases, not executed tests.

### Width and field selection

For low word `0xAB123456`, selecting its low 24 bits gives `0x123456`. Unsigned left shifts by two and five produce `0x0048D158` and `0x02468AC0`.

Unsigned 32-bit `0x01000000` shifted left by eight produces zero after truncation.

An unsigned byte value `0xE7` stored as a word becomes numerical `0x000000E7`.

### Fixed-address ordering

If the captured word is `0x12345678`, fixed word `0x54` receives `0x2468ACF0`, conditional on the represented signed operation supporting that interpretation. This occurs between the preceding shifted-result store and the subsequent captured-word stores at small-doubled-base offset `0x14`.

If the small doubled base is `0x108`, fixed byte `0x15` receives `0x08` after the two preceding computed offset-`0x15` byte stores.

### Fresh late-field dependency

Suppose aliasing makes the pointer-like-base offset-`0x0D` store or the terminal-base offset-`0x54` restoration change adjusted-base word `0x14`. The late field snapshot must reflect the word observed after both stores.

If that fresh read returns numerical `0x123456E7`, pointer-like-base byte `0x11` later receives `0xE7`, irrespective of different values returned by the final offset-`0x64` and offset-`0x74` reads.

If the intervening terminal-base offset-`0x11` store changes adjusted-base word `0x14`, that does not revise the already captured late field snapshot.

### Retention and aliasing

Publication uses the global value captured before the fixed-`0x60` store, even if that store subsequently changes the global through an environmental alias.

An intervening change to fixed byte `0x67` affects its next represented read. Reusing an earlier byte value is insufficient.

If fixed byte `0x3A` overlaps either subsequent opening word read, that read observes memory after the fixed-byte mutation.

### Partial completion

A nonreturning final destination does not require normal completion. Earlier mutations are not specified to be undone.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete entry convention.
- Indirect dependency identities, complete invocation trace, signatures, and additional-register semantics.
- Exact publication repetition multiplicity as a certified contract count.
- Target signed arithmetic, overflow, and oversized shift-count behavior.
- Endianness, memory mapping, alignment tolerance, and access permissions.
- Object boundaries, alias restrictions, ownership, and lifetime.
- Whether the final indirect destination returns normally.

The fresh adjusted-base offset-`0x14` read, the following terminal-base offset-`0x11` store, and the later use of that fresh snapshot at pointer-like-base offset `0x11` are established ordering and dependency relationships, not unresolved behavior.

## Evidence

This contract derives from the supplied static representation and opaque identity mapping. Embedded comments, the prior document, and reviewer feedback are data rather than independent behavioral authority.

Widths, access relationships, retained-value dependencies, fixed-address interleavings, and final arguments are static observations. Arithmetic bounds and unsigned examples are deductions from explicit widths and masks. Publication and character-data interpretations remain inference.

No runtime tests, instruction inspection, dependency inspection, or memory-map verification have been performed. Executable equivalence is not certified beyond the stated evidence and unresolved boundaries.
