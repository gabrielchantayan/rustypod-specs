<!-- Trusted provenance: F-70a61c2ffe5b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-70a61c2ffe5b

## Purpose

F-70a61c2ffe5b performs an ordered sequence of indirect dependency interactions, integer transformations, and direct memory mutations, followed by an unresolved indirect transfer with four represented arguments.

No higher-level purpose is established. Recurring offsets do not prove an object model, and character-like constants do not establish text output, parsing, formatting, or a protocol.

This contract distinguishes:

- **Established static evidence:** relationships, widths, and ordering visible in the supplied representation.
- **[INFERENCE]:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior or trace detail that this contract does not specify sufficiently for executable equivalence.

No runtime tests have been performed.

## Interface

### Explicit input and output

The represented interface accepts one signed 32-bit integer and declares no return value. There is no explicit buffer, length, object pointer, or output parameter.

The input undergoes successive left shifts by 6, then 15, then a further 9 positions when supplied as an indirect-call argument. Under a truncating 32-bit bit-vector interpretation, that argument contains only the input’s original low two bits, moved to bits 30 and 31.

That interpretation is conditional: the representation uses signed operations and does not independently establish executable overflow semantics.

Observable outputs are dependency interactions, memory effects, and the terminal transfer. No scalar success status, error status, returned allocation, or output length is established.

### Implicit inputs

Execution also depends on incoming machine context, computed call destinations, dependency result words, secondary register-derived values, existing memory, absolute-address storage, and an unresolved terminal destination. The explicit integer alone does not determine behavior.

### Widths and layouts

| Quantity or access | Represented width |
|---|---:|
| Byte load or store | 8 bits |
| Halfword store | 16 bits |
| Ordinary integer, address, and word access | 32 bits |
| Paired dependency-result container | 64 bits |

Paired results are separated into low and high 32-bit words. This does not prove a genuine 64-bit dependency return type; multiple result registers remain possible.

Byte stores retain the low eight bits. Explicit unsigned-byte-to-word propagation zero-extends. Offsets below are byte offsets, and numeric addresses and constants are decimal unless prefixed with `0x`.

The early fetch from absolute storage at address 5 is converted to an unsigned 32-bit value. Its underlying access width is not explicitly established by the supplied global declaration information; the conversion alone does not prove a word load. In contrast, the late fetch at absolute address 169 supplies a represented 32-bit word.

Memory byte order, alignment requirements, address wraparound, and the validity of small absolute addresses remain **documented_only**.

### Preconditions

No explicit input validation is represented.

Reaching the terminal transfer without a fault requires every reached destination to be executable and every reached memory access to be valid for its width and access mode. Loaded values subsequently used as addresses must support those accesses. These are necessary execution conditions, not demonstrated caller guarantees.

## Behavior

### Dependency-driven prefix and arithmetic

The prefix contains a long, ordered sequence of indirect calls interspersed with arithmetic. No explicit conditional branch, retry, or loop is represented there. Calls with unused results remain potentially observable.

The first call destination depends on incoming machine context. Later destinations generally combine embedded location values with a displacement of 4094. This does not establish a conventional function-pointer table.

Recurring argument transformations include low-word left shifts by eight, unchanged high words, shifted high words, masked fields, duplicated arguments, explicit zeros, and secondary register-derived values. Some results survive across many intervening calls.

A call with no displayed arguments does not establish that all machine argument registers contain zero. Nor does retaining a local result establish that intervening dependencies preserve globals or referenced memory.

Masks isolate fields ranging from one to 24 bits. Masking, shifting, and narrowing order matters:

- A retained 24-bit field shifted left by six occupies at most bits 6–29.
- A retained 22-bit field shifted left by eight occupies at most bits 8–29.
- A retained 19-bit field shifted left by two is below \(2^{21}\); subsequent logical shifts right by 23 or 24 produce zero.
- Unsigned 64-bit extractions shifted right by 34, 36, or 44 select portions of the high result word, not the low word.
- Explicitly zeroed local quantities remain zero under later shifts; this says nothing about dependency side effects.

The complete per-call argument trace is **documented_only** here. These recurring forms do not authorize changing call count or order.

### Address roles in the direct-memory suffix

The following descriptive roles identify saved values, not distinct allocations:

| Role | Meaning |
|---|---|
| **Scaled base** | One dependency result multiplied by \(2^{25}\). |
| **Shifted base** | Another result shifted left by 25. |
| **Small index** | A result shifted left by eight, masked to 15 bits, then logically shifted right by six. |
| **Doubled index** | Twice the small index. |
| **Forwarded word** | A dependency result already shifted left by eight before direct mutation begins. |
| **Early global base** | The unsigned 32-bit conversion of the fetch from absolute storage at 5. |
| **Loaded base** | The word subsequently read at early global base + 84. |
| **Fourfold base** | Four times the loaded base. |
| **Adjusted base** | Fourfold base minus 150. |
| **Repeated-write base** | Four times the adjusted base. |
| **Late global base** | A word fetched from another global storage location before repeated writes. |

Arithmetic involving these roles is subject to the unresolved executable width model.

Under truncating 32-bit arithmetic, the small index is a multiple of four from 0 through 508. It is not an arbitrary integer from 0 through 511.

### Initial stores and the early global dependency

The suffix first writes a word at offset 20 from the high word of the final paired result. It writes two bytes at shifted base + 9, separated by a word store at an address derived from the paired result’s low word.

It then clears scaled base + 20, reads an unsigned byte from scaled base + 5, clears doubled index + 20, and propagates the saved byte as a zero-extended word to scaled base + 52. The subsequent word read from scaled base + 20 supplies an **initial link**. Another clear at doubled index + 20 and two byte writes at doubled index + 21 precede the early global fetch.

The early global dependency has this established ordering:

- Storage at absolute address 5 is fetched and converted before the byte store at absolute address 1.
- Address 1 receives the low byte of the doubled index.
- Early global base + 21 receives the low byte of the small index.
- Scaled base + 17 receives the low byte of the forwarded word.
- Initial link + 84 receives the forwarded word.
- Scaled base + 17 is overwritten with zero.
- The word at early global base + 84 is read and saved as the loaded base.
- Only after that read is early global base + 84 overwritten with the initial link.

Thus the loaded base is the value observed before that last overwrite, but after all preceding potentially aliasing writes. It must not be obtained from an earlier snapshot of address 5’s referenced storage or inferred from the later replacement value.

The direct-memory suffix contains no intervening indirect calls before its terminal transfer.

### Relinking and absolute-address stores

After the early global base + 84 overwrite, a word store at doubled index + 52 precedes a word read at scaled base + 116. The latter value becomes another link base.

Stores then affect that link’s offsets 84 and 9, the loaded base’s offset 36, and doubled index + 20. The represented assignment involving doubled index + 116 reads that word twice: once to derive the destination and once to obtain the stored value. Both reads precede the resulting store, but their relative evaluation order is unresolved.

The absolute-address word store at 84 is specifically positioned between:

1. A store of a dependency-derived shifted value to doubled index + 20.
2. Two subsequent stores of the loaded base to doubled index + 20.

Absolute address 84 receives twice the loaded base, under the conditional arithmetic model. This is a word store, not a fetch or an implicit object-field update.

Two byte stores at doubled index + 21 then receive the low byte of the fourfold base. The byte store at absolute address 21 follows those two stores and precedes the next word store at fourfold base + 84. Address 21 receives the low byte of the doubled index.

These placements matter if absolute and computed addresses overlap.

Further mutations use offsets 4, 5, 9, 13, 20, 21, 52, 68, 84, 100, and 116. Words loaded from computed addresses become later bases. A byte read from fourfold base + 5 also participates directly in an address calculation for a word load at offset 116; no conventional pointer conversion or allocation boundary is established.

Repeated stores to loaded base + 36, link-base byte fields, and computed word fields must not be collapsed solely because their final values match. The complete intervening relinking trace is **documented_only** beyond the relationships specified here.

### Constants and repeated-write region

A later word read through a byte-derived address supplies a **constant-store seed**. Its doubled value becomes the **companion base**, used throughout the final mutation phase.

The numeric value 58 is stored at three widths:

- A byte at four times the constant-store seed.
- A halfword at eight times that seed.
- A word at four times that seed + 32.

The four-times-derived address is the **constant-store base**.

Repeated-write base + 32 receives four successive word stores: 32, 47, a zero-extended byte fetched from repeated-write base + 4, and 32 again. The byte fetch occurs after the store of 47 and before the last store.

The late global base is then fetched. Absolute address 96 receives the word constant 32 before the first repeated group.

Each group orders a computed word store at offset 84, a byte store at late global base + 25, a byte store at repeated-write base + 17, and a word store at late global base + 52. The byte values come from the saved low bytes of the repeated-write base and late global base respectively; the global base is not reloaded for each group.

The first group uses eight times the loaded base for the computed destination and final word value. Following groups use eight times the adjusted base. The stored word at offset 84 is the constant-store base.

Exact multiplicity is **documented_only** in this contract. The recurring addresses do not establish an advancing array or permission to retain only the last group.

### Final global interactions and saved reads

After the repeated-write region, the following observation windows are established.

**Saved-read window.** A word is read from absolute address 169 and retained as the **saved global word**. Next, a word is read from constant-store base + 116 and retained as the **saved link word**. Only then does absolute address 58 receive a byte equal to the low eight bits of eight times the adjusted base plus 48.

The function next saves a word from companion base + 20, followed by a word from repeated-write base + 4. These are separate observations made after the address-58 byte store, not reads from a common earlier memory snapshot.

**Publication window.** Before publishing the saved global word’s low byte, the function writes:

- The repeated-write base’s low byte at companion base + 13.
- Byte constant 108 at repeated-write base + 8.
- The late global base’s low byte at repeated-write base + 13 and then + 9.
- The companion base itself as a word at companion base + 84.

Absolute address 103 then receives the low byte of the saved global word. A word is subsequently read from companion base + 68 and retained as a **mutation word**. After this computed read, a fresh byte read from absolute address 103 supplies the byte store at absolute address 33.

**Computed-mutation window.** Repeated-write base + 16 receives the mutation word’s low byte; late global base + 84 receives the entire mutation word. Companion base + 1 receives a byte derived from a signed right shift of the mutation word. The shift count is the low eight bits of the repeated-write base. Counts of 32 or more are possible; their executable treatment is **documented_only**.

Late global base + 84 is then overwritten with the repeated-write base. A word read at repeated-write base + 64 precedes a word store of the saved offset-4 value to late global base + 116. The offset-64 value is stored as a word at repeated-write base + 16, overlapping the earlier byte-field destination. Late global base + 68 receives the companion base.

**Reload window.** A fresh byte read from absolute address 103 supplies a store at repeated-write base + 9. Companion base + 9 then receives the repeated-write base’s low byte, and repeated-write base + 68 receives the saved global word.

A word is next read from repeated-write base + 84 and retained as the **final mutation base**. Another fresh byte read from absolute address 103 supplies another store at repeated-write base + 9.

There are therefore three distinct reads from address 103 after its publication: one for address 33 and two for computed byte stores. None may unconditionally be replaced with the saved global word’s original low byte. Intervening computed writes may alias address 103. The saved global word itself remains a retained value and is not reloaded from address 169.

### Remaining mutations and terminal transfer

The saved link word’s low byte is written at final mutation base + 13. Companion base + 84 is restored from the saved companion-offset-20 word. A new word read at repeated-write base + 20 supplies a later byte store at final mutation base + 17.

Other final mutations include companion base + 17 receiving the saved link word’s low byte, repeated-write base + 9 receiving the final mutation base’s low byte, and repeated-write base + 68 receiving the final mutation base as a word.

A word read at companion base + 4 supplies the **terminal base**. A halfword constant 101 is stored at twice that base before reading terminal base + 100. The latter word is retained as the **terminal value**.

After a byte update at final mutation base + 17, final mutation base + 84 receives word constant 100. Terminal base + 116 is then read for the fourth transfer argument. A later word read at companion base + 100 supplies a destination base. Following a byte update at companion base + 9, that destination’s offset 84 receives the terminal value, and a final word store through twice the terminal value receives the destination base.

The unresolved terminal transfer carries, in order:

1. Integer 114.
2. The retained terminal value.
3. The saved word from companion base + 20.
4. The word read from terminal base + 116.

A represented return follows the transfer when modeled as a call. Whether the executable operation returns or transfers control permanently remains unresolved.

## Side effects

Memory reads and writes, their widths, and the explicitly established ordering above are observable contract elements. Final-state equality alone does not establish equivalence.

Computed addresses, absolute storage, and different descriptive bases may overlap. Byte stores may partially overwrite words. Later reads must reflect earlier overlapping writes according to the target’s byte order and execution model; they are not automatically reads of original values.

No atomicity, synchronization, transaction boundary, or volatile classification is established.

No allocation or release operation is identifiable in the direct-memory suffix. Unknown dependencies may allocate, retain, release, or mutate memory. This contract grants no ownership transfer, distinct-object guarantee, or lifetime guarantee.

No validation failure, rollback, status translation, or recovery path is represented. A fault or non-returning dependency can leave earlier effects visible.

## Dependencies

The supplied dependency map assigns only F-70a61c2ffe5b. It supplies no opaque IDs for indirect callees. Assigning external function identities would therefore fabricate information.

The indirect callees and terminal destination are **documented_only** dependencies. Their identities, calling conventions, actual argument counts, result meanings, global effects, memory ownership behavior, error signaling, and non-returning behavior are unresolved.

No allocator, formatter, runtime service, or memory-management API is established.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Explicit-input truncation

Assuming truncating 32-bit shifts:

| Original input low two bits | Input-derived call argument |
|---|---:|
| 00 | `0x00000000` |
| 01 | `0x40000000` |
| 10 | `0x80000000` |
| 11 | `0xC0000000` |

This does not establish whole-execution equivalence for inputs sharing those bits.

### Index boundary and unsigned propagation

A source result of 127 produces small index 508 and doubled index 1016; a source result of 128 produces zero.

An unsigned byte value `0xFE` propagated from scaled base + 5 to the word field at +52 becomes 254, not −2.

### Early global ordering

If the fetch from address 5 yields a base whose offset-84 word initially contains one value, but an intervening computed store changes that word before its specified load, the loaded base must reflect the changed contents. The later overwrite at early global base + 84 does not retroactively change the saved loaded base.

### Absolute-store placement

An observation trace must place the word store at absolute address 84 between the shifted-value store and the two loaded-base stores at doubled index + 20. It must place the byte store at absolute address 21 after the two fourfold-derived byte writes and before the following fourfold-base word store.

### Late global reloads

Suppose publication leaves byte 17 at absolute address 103, and no preceding overlap changes it before the address-33 copy. Address 33 receives 17.

If a subsequent computed write changes address 103 to 34 before the first computed-byte reload, that reload supplies 34, not 17. If another intervening write changes it to 51 before the second reload, the second supplies 51. The retained saved global word remains unchanged.

### Partial effects and transfer

If execution faults after the address-58 store but before the saved companion-offset-20 read, preceding writes need not be undone.

If the terminal destination returns normally, the represented return is reached. If it does not return, no normal-return outcome is established. Neither case supplies a documented scalar result.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose, object layouts, allocation boundaries, and valid address ranges.
- Executable accuracy of computed calls and small absolute-address accesses.
- Full per-call trace and the portions of relinking not specified above.
- Exact repeated-group multiplicity.
- Address-5 fetch width, memory byte order, and alignment requirements.
- Signed overflow, address wraparound, signed-right-shift behavior, and oversized shifts.
- Dependency interfaces, ownership effects, fault delivery, concurrency, and terminal control flow.

The specified early and late global observation windows are established static ordering, not part of the unspecified trace.

**[INFERENCE]:** Repeated offsets and pointer-like chains suggest structured state manipulation. They do not establish a particular data structure or user-visible protocol.

## Evidence

This contract derives from the supplied static representation, independently of the prior draft’s claims and reviewer interpretations. Its ordering claims concern represented accesses and data dependencies, not measured machine behavior.

No implementation was executed, no dependency body was examined, and no runtime tests were performed. Acceptance examples are conditional deductions from the stated widths, ordering, and arithmetic assumptions.

Trusted provenance is reserved for the publishing system.
