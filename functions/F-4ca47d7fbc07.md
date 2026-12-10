<!-- Trusted provenance: F-4ca47d7fbc07; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4ca47d7fbc07

## Purpose

F-4ca47d7fbc07 accepts four 32-bit words, performs an ordered sequence of indirect dependency interactions and bit-field transformations, then mutates memory through fixed and computed addresses before an unresolved final transfer.

No application-level purpose is established. Character-like constants and recurring offsets do not establish parsing, formatting, serialization, allocation, or an object model.

This contract distinguishes:

- **Established static evidence:** behavior represented explicitly in the supplied material.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior or an explicitly unenumerated part of this contract.

All execution consequences are conditional on the represented control flow being accurate, preceding dependencies returning, and preceding accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs and output

| Input position | Width | Established treatment |
|---|---:|---|
| First | 32 bits | Forwarded unchanged to the initial dependency. |
| Second | 32 bits | Forwarded unchanged to the initial dependency. |
| Third | 32 bits, with no established signedness | Forwarded unchanged to the initial dependency. |
| Fourth | Unsigned 32 bits | Logically shifted right by two before forwarding. |

The first two inputs likewise have no established signedness or pointer interpretation.

There is no explicit result value, success indicator, error code, returned pointer, or byte count. The final dependency receives four words, but those arguments are not outputs returned to the original caller.

### Implicit inputs and preconditions

Execution also depends on incoming machine state, indirect-call results, secondary result-register state, and existing memory contents. Some dependency results are represented as 64-bit containers with low and high 32-bit halves. This does not establish complete public signatures for those dependencies.

Every reached control-flow target must be executable with a compatible calling convention. Every reached memory access must be supported by the address space and memory implementation. No explicit validation establishes these conditions.

Non-nullness, disjoint allocations, natural alignment, or a common enclosing object must not be silently assumed. Actual alignment requirements, mappings, and fault behavior are **documented_only**.

## Behavior

### Entry and dependency phase

The first dependency receives the first three inputs unchanged and the fourth input divided by four, rounded down. Its two low input bits are discarded for that argument. No rejection of small or nonmultiple-of-four values is represented.

A long, straight-line sequence of indirect interactions follows. Calls have zero through four represented argument words. Earlier primary results, paired results, secondary-register state, and retained values contribute to subsequent arguments.

Calls with unused primary results remain dependency interactions. Neither zero arguments nor repeated-looking argument patterns establish that a call is removable. No dependency is known to preserve globals, memory, incidental machine state, or ownership.

Established transformations include left shifts, logical right shifts, and masks selecting low fields of widths including 24, 21, 20, 19, 18, 17, 15, 13, and 11 bits. Certain paired-result extractions discard more than the low word:

- A logical 64-bit right shift by 36 selects original bits 36–63.
- A logical 64-bit right shift by 44 selects original bits 44–63.

Under 32-bit bit-vector interpretation, several later arguments are necessarily zero. For example, shifting a word left by 30 and subsequently left by seven removes all retained bits. These arithmetic observations do not eliminate the associated calls.

The complete call-site-by-call-site argument trace is **documented_only** here; no equivalence between distinct indirect targets is asserted.

### Width and arithmetic rules

Most values and computed addresses are represented as 32 bits. Selected dependency results occupy 64-bit containers; explicit stores use 8, 16, or 32 bits.

For machine-level bit-pattern analysis, 32-bit addition, scaling, and left shifts retain the low 32 bits. Address calculations must not be silently widened to unbounded integers. Byte and halfword stores retain the low eight and sixteen bits respectively. Unsigned byte loads are zero-extended when stored as words.

Some arithmetic is represented with signed-looking operands. The supplied material does not independently establish every underlying instruction or portable overflowing-arithmetic behavior. Conclusions requiring wrapping arithmetic are therefore conditional on the 32-bit machine interpretation.

The closing variable right shift has a count restricted to 0–255, not 0–31. Its signed interpretation and behavior for counts at least 32 remain **documented_only**.

### Analytical address labels

The following labels describe captured values, not recovered types or source identifiers:

| Label | Meaning |
|---|---|
| **Anchor** | A dependency result scaled by \(2^{25}\). |
| **Token** | Another dependency result shifted left by 25. |
| **Small index** | Low 15 bits of an eight-bit-left-shifted result, logically shifted right by six. |
| **Index base** | Twice the small index. |
| **Retained payload** | An earlier dependency result shifted left by eight and retained into the mutation region. |
| **Saved link** | A word captured from a byte-derived base’s offset 0x54 before replacement. |
| **Quad base** | Four times the saved link. |
| **Adjusted value** | Quad base minus 0x96. |
| **Publication address** | Four times the adjusted value. |
| **Publication base** | A word captured from fixed storage at address 0x087FBBBC. |

Under the 32-bit interpretation, the small index is a multiple of four from 0 through 508. The index base is a multiple of eight from 0 through 1016. These ranges do not imply valid mapped memory.

### Initial mutations and early fixed storage

The initial region stores the token as a word at offset 0x14 from the last paired result’s high word. It writes the low byte of that high word at token plus nine, stores the anchor at offset 0x54 from the paired low word scaled by 256, then overwrites token plus nine with the token’s low byte.

The anchor’s offset-0x14 word is cleared. An unsigned byte from anchor plus five is captured; the index base’s offset-0x14 word is cleared; the captured byte is stored as a word at anchor plus 0x34. The anchor’s offset-0x14 word is then read. Another clear of the index-base word precedes two byte writes at index base plus 0x15, both using the low byte of that read.

The next fixed-storage interaction is significant:

- The byte at **address 0x05** is read and zero-extended to provide a base.
- The byte at **address 0x01** is then written with the low byte of the index base.
- The byte-derived base’s offset 0x15 receives the small index’s low byte.

The read at address 0x05 is distinct from the earlier read at anchor plus five. The base it supplies is captured before the write at address 0x01; later changes to fixed storage do not retroactively change that captured base.

Subsequent writes place the retained payload’s low byte at anchor plus 0x11, store the full retained payload at offset 0x54 from the captured anchor-offset-0x14 value, and clear anchor plus 0x11. Only afterward is the word at byte-derived base plus 0x54 captured as the saved link and replaced with the captured anchor-offset-0x14 value.

The index base’s offset-0x34 word then receives the small index. Linked mutations follow, including reads at anchor plus 0x74 and index base plus 0x74, self-valued word stores through loaded addresses, and repeated byte and word writes using the saved link.

Two further fixed writes are interleaved with those derived accesses:

| Fixed access | Ordering and value |
|---|---|
| 32-bit write at **0x54** | After an index-base offset-0x14 write containing the anchor-producing result shifted left by 26; receives twice the saved link. |
| 8-bit write at **0x15** | After two subsequent offset-0x14 writes containing the saved link and two offset-0x15 byte writes containing the quad base’s low byte; receives the index base’s low byte. |

Thus, fixed address 0x54 is not simply another name for an arbitrary derived offset-0x54 destination. Its position in the access order matters if any addresses overlap.

### Linked and scaled mutation region

The saved link is used directly and scaled by two, four, or eight. The quad base is repeatedly used as a destination and as stored data. Recurring offsets include 0x04, 0x05, 0x09, 0x0D, 0x11, 0x14, 0x15, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74; no common structure layout is established.

The represented interactions include:

- Replacing a word only after capturing its previous contents.
- Writing an address-like value through that same value.
- Truncating scaled values into byte destinations.
- Reading an unsigned byte and using it as a base for an offset-0x74 word read.
- Reading a byte again after intervening writes rather than reusing its earlier value.
- Updating overlapping byte and word regions.

In particular, a byte at offset 0x15 overlaps a word beginning at offset 0x14. Neither field independence nor byte order is established.

For the closing region, the important derived values are:

- A **selected word**, obtained through the later unsigned-byte-based offset-0x74 read.
- A **closing base**, equal to twice that selected word.
- A **selected scaled base**, equal to four times that selected word.

The selected word must reflect the memory state at its actual read, not an earlier similar-looking traversal.

### Constants and publication

Numeric 0x3A is stored at three destinations: a byte at four times the selected word, a halfword at eight times that word, and a word at offset 0x20 from the fourfold-scaled destination.

The publication address is derived separately from the adjusted value. Its offset-0x20 word receives, in order, numeric 0x20, numeric 0x2F, a zero-extended byte read from publication address plus four, and numeric 0x20 again. The byte read occurs between the second and fourth writes; aliases may affect it.

The publication base is then captured from the word at **fixed address 0x087FBBBC**. After that capture, and before the publication writes, a **32-bit write at fixed address 0x60** stores numeric 0x20.

The publication region repeats a four-write pattern:

- A scaled destination’s offset-0x54 word receives the selected scaled base.
- Publication base plus 0x19 receives the publication address’s low byte.
- Publication address plus 0x11 receives the publication base’s low byte.
- Publication base plus 0x34 receives a scaled value.

The first group uses eight times the saved link for both the scaled destination base and final stored value. Subsequent groups use eight times the adjusted value instead. The captured publication base is not reloaded between groups.

The repetition is fixed and finite in the supplied representation, not visibly input-dependent. Its exact total is **documented_only** in this contract. Replacing it with one final-state update is not authorized.

### Closing captures and fixed-byte chain

After the publication region, the following capture boundary is established:

1. The **32-bit word at fixed address 0xA9** is captured.
2. The word at selected scaled base plus 0x74 is captured.
3. The **byte at fixed address 0x3A** receives the low eight bits of eight times the adjusted value plus numeric 0x30.
4. The word at closing base plus 0x14 is captured.
5. The word at publication address plus 0x04 is captured.

The first two captured words precede the fixed-byte write; the latter two follow it. Any alias with address 0x3A must respect that distinction.

Next, closing base plus 0x0D receives the publication address’s low byte. Publication address plus eight receives numeric 0x6C; its offsets 0x0D and 0x09 receive the publication base’s low byte. Closing base plus 0x54 then receives the closing base itself.

Only after those writes does the **byte at fixed address 0x67** receive the low byte of the captured 0xA9 word.

That write begins a chain with three distinct subsequent reads of address 0x67:

| Read | Destination | Intervening behavior that must be preserved |
|---|---|---|
| First | Fixed byte **0x21** | A word is first read from closing base plus 0x44. |
| Second | Byte at publication address plus 0x09 | Occurs after additional byte/word mutations and a word read at publication address plus 0x40. |
| Third | Byte at publication address plus 0x09 again | Occurs after a byte write at closing base plus 0x09, a word write at publication address plus 0x44, and a word read at publication address plus 0x54. |

These reads are not interchangeable with the originally captured low byte from address 0xA9. Derived writes can alias address 0x67, and no memory-behavior guarantee licenses caching it.

Between the first and second reads, the closing-base offset-0x44 word supplies a byte write at publication address plus 0x10, a word write at publication base plus 0x54, and the variable-shift byte at closing base plus one. Publication base plus 0x54 is subsequently overwritten with the publication address.

The word read at publication address plus 0x40 is stored at publication address plus 0x10, overlapping the earlier byte destination. The previously captured offset-0x04 word is stored at publication base plus 0x74, and publication base plus 0x44 receives the closing base.

Between the second and third reads of 0x67, closing base plus nine receives the publication address’s low byte, and publication address plus 0x44 receives the full captured 0xA9 word. A destination base is then captured from publication address plus 0x54 before the third read.

### Final mutations and transfer

After the third read of 0x67:

- The captured destination base’s offset 0x0D receives the low byte of the earlier selected-scaled-base offset-0x74 capture.
- Closing base plus 0x54 is restored from the word captured after the fixed write at 0x3A.
- Publication address plus 0x14 is read before further byte and word changes.
- Closing base plus 0x11 receives the earlier offset-0x74 capture’s low byte.
- Publication address plus nine and plus 0x44 receive the captured destination base, as a byte and word respectively.

A word loaded from closing base plus four supplies another base. A halfword at twice that base receives numeric 0x65. The word at that base plus 0x64 is captured for the final transfer.

The captured destination base’s offset 0x11 receives the low byte of the publication-address offset-0x14 read, and its offset 0x54 receives numeric 100. A word at the new base plus 0x74 is then captured. Another word is loaded from closing base plus 0x64.

The final writes place the new base’s low byte at closing base plus nine, store the captured offset-0x64 word at offset 0x54 from the last loaded word, and store that last loaded word at twice the captured offset-0x64 value.

The final transfer receives four 32-bit words:

1. Numeric 0x72.
2. The captured word from the new base plus 0x64.
3. The closing-base offset-0x14 word captured after the fixed write at 0x3A.
4. The later word from the new base plus 0x74.

Whether this transfer returns normally, dispatches elsewhere, or does not return is **documented_only**.

## Side effects

Side effects comprise unknown dependency effects and explicit mixed-width memory accesses. Fixed storage participates in the same aliasing constraints as computed addresses; it must not be normalized into independent safe globals.

Order matters beyond final contents. Earlier writes may alter later loaded values, address-like words, or overlapping bytes. Consecutive identical writes remain distinct in the represented trace; their external observability is **documented_only**.

No explicit allocation, release, ownership transfer, lock, or synchronization operation is identifiable. Such effects inside dependencies are unknown. There is no established retention or lifetime guarantee.

No rollback is represented. A fault or nonreturning dependency can leave completed effects in place.

## Dependencies

Only F-4ca47d7fbc07 has a supplied opaque function ID. Opaque IDs for indirect dependencies are unavailable; none are invented.

| Dependency interaction | Established contract | Unresolved aspects |
|---|---|---|
| Initial indirect interaction | Three unchanged words and one logically shifted unsigned word. | Identity, result convention, memory and ownership effects. |
| Intermediate indirect interactions | Ordered calls using transformed values and implicit result state. | Complete signatures, preservation, failures, target equivalence. |
| Final indirect transfer | Numeric 0x72 followed by three captured words. | Identity, return behavior, ownership and dispatch semantics. |

No dependency is assumed to preserve globals or own, retain, or release memory.

## Acceptance examples

These are conditional static criteria, not observed executions.

### Entry quantization

Fourth inputs 0–3 produce fourth argument zero; inputs 4–7 produce one. Input 0xFFFFFFFF produces 0x3FFFFFFF. This does not imply otherwise equivalent executions.

### Width-sensitive extraction

For a paired result with high word 0x12345678, logical right shifts by 36 and 44 produce 0x01234567 and 0x00012345 respectively, regardless of the low word.

### Early fixed-storage ordering

If the byte read at address 0x05 is 0x80, its captured base is numeric 128. The following write at address 0x01 stores the index base’s low byte before the byte-derived offset-0x15 mutation. Later changes to address 0x05 do not change that captured base.

### Closing capture boundary

If the write at fixed address 0x3A overlaps closing base plus 0x14, the subsequent word capture must reflect that completed write according to the memory implementation and byte order. The earlier captures from address 0xA9 and selected scaled base plus 0x74 remain captured values.

### Re-reading fixed address 0x67

If closing base plus nine aliases address 0x67, its intervening byte write can change the value used by the third read of 0x67. The second and third derived-address byte stores need not receive equal values, despite initially publishing the captured 0xA9 byte.

### Store widths and partial completion

Valid, disjoint numeric-0x3A destinations receive 8-, 16-, and 32-bit writes, not three byte writes. If a later access faults, earlier completed writes need not be undone. No particular exception or error code is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose and inferred object or text interpretations.
- Complete calling conventions, implicit inputs, and indirect target identities.
- Byte order, mappings, alignment, concurrency, and reentrancy.
- Exact machine semantics of signed-looking arithmetic and oversized shifts.
- External visibility of repeated writes.
- Complete intermediate-call enumeration and exact publication repetition count in this contract.
- Dependency allocation, retention, release, and preservation behavior.
- Fault handling and final-transfer return behavior.

The unenumerated counts are documentary limitations, not evidence of runtime-variable repetition.

## Evidence

This contract derives from the supplied static representation, not from the prior draft, comments, or reviewer assertions as independent authority.

Established evidence includes entry forwarding, width-specific transformations, derived-address mutations, and the ordered fixed-storage interactions at 0x05, 0x01, 0x54, 0x15, 0x087FBBBC, 0x60, 0xA9, 0x3A, 0x67, and 0x21. The closing capture boundary and three separate reads of 0x67 are explicit represented interactions.

No implementation access, dependency inspection, runtime tests, or execution traces were available. Acceptance examples describe conditional consequences of static evidence, not successful execution.
