<!-- Trusted provenance: F-eabdcfa6fc67; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eabdcfa6fc67

## Purpose

F-eabdcfa6fc67 performs an ordered sequence of indirect interactions, transforms returned bit patterns, and mutates memory through both fixed and derived addresses. Its final represented action is an unresolved indirect transfer supplied with four values.

No domain-level purpose is established. Printable constants do not establish text output; repeated offsets and address-valued stores do not establish a particular object model, collection, or protocol.

This contract distinguishes:

- **Established static evidence:** widths, data relationships, and access ordering represented in the supplied material.
- **Inferred intent:** semantic interpretations beyond those relationships. None is required here.
- **documented_only:** unresolved behavior, including dependency semantics and execution-model details.

All behavior is conditional on execution reaching the relevant region. No dependency is guaranteed to return, and no derived address is guaranteed to be accessible.

## Interface

### Inputs and outputs

The represented boundary has no explicit parameters and no declared scalar result. It nevertheless consumes:

- Entry-time machine context selecting the first indirect destination.
- Dependency results represented as 32-bit words or two 32-bit portions of a 64-bit result.
- Additional post-call machine values whose production is unresolved.
- Existing memory contents, including bytes used directly as address bases.
- A stored address loaded before the repeated-publication region.
- An unresolved final destination.

A conventional parameterless calling convention is **documented_only**.

Observable outputs comprise dependency invocations, direct memory accesses, dependency-induced effects, and the final indirect transfer. There is no explicit success status, returned allocation, or error object. The represented return after the final transfer does not establish that the original caller regains control.

### Widths and interpretation

| Access or quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Paired result | 64 bits, divided into low and high 32-bit portions |
| Most address-producing arithmetic | 32 bits |

Offsets are measured in bytes. Narrow stores retain the corresponding low bits. Unsigned byte reads widen without sign extension.

The contract does not establish byte order, alignment requirements, address-space mapping, or fault behavior. Fixed and derived locations are **not established to be disjoint**. Different address calculations may identify equal or overlapping storage.

### Preconditions

Completion requires every reached destination to support its actual calling convention, every required dependency to return, and every reached memory access to be permitted at its represented width.

There are no visible general null, bounds, allocation-size, ownership, or executable-destination checks. Arithmetic and shift semantics must also be supplied by the execution environment.

## Behavior

### Indirect interactions and bit transformations

The first indirect destination depends on entry context plus a displacement of 0xFFE. Subsequent intermediate destinations use continuation-related values with the same displacement. Their semantic identities are unresolved.

The opening interactions establish these relationships:

- Two calls precede a producer of a paired result.
- Its consumer receives the low portion shifted left eight bits, the unchanged high portion, and that high portion shifted left nine bits.
- A later paired producer feeds a consumer receiving its low portion shifted left eight bits, unchanged high portion, and high-portion shifts of six and nine bits.
- The six-bit-shifted value is retained across intervening calls and later contributes a further nine-bit shift.

The remaining call-dominated region forwards combinations of shifted results, masked fields, retained earlier values, explicit zeros, and unresolved secondary post-call values. Some consumers receive the same transformed value in multiple positions. A call with no displayed arguments remains part of the interaction sequence; it is not evidence of an effect-free operation.

Masks select fields before subsequent transformations. Represented masks include low fields of 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, 11, and one bit. The order matters:

- Masking to 24 bits before a left shift excludes the original upper eight bits.
- Masking to 22 bits before a seven- or eight-bit shift is not unrestricted word shifting.
- Logical right shifts of the high portion by two, four, or twelve correspond to extraction beginning at bits 34, 36, or 44 of a paired result.
- A left shift followed by a logical right shift does not restore discarded high bits.
- Explicitly zeroed retained values remain zero through the represented shifts. This does not establish that unresolved post-call values are zero.

Unsigned 32-bit transformations discard bits beyond bit 31. Signed shifts, signed multiplication, address overflow, and oversized shift counts require execution-model qualification; they are not portable unbounded arithmetic.

### Address roles used by the direct phase

The following descriptive roles identify data relationships, not private implementation identifiers or declared object types:

- **Shift-derived address:** a retained low result portion shifted left 25 bits.
- **Scaled address:** another producer result multiplied by 2²⁵.
- **Compact index:** the low 15 bits of an eight-bit-shifted producer result, logically shifted right six bits.
- **Compact base:** twice the compact index.
- **Retained shifted word:** a separate producer result shifted left eight bits.

Under ordinary 32-bit bit-vector interpretation, the compact index is a multiple of four between 0 and 508 inclusive; its doubled base is between 0 and 1016 inclusive. These small values are still used as addresses, not validated handles.

### Initial direct mutation

The first direct group publishes the shift-derived value at offset 0x14 from the final paired result’s high portion. It then writes that high portion’s low byte at shift-derived address plus 9, publishes the scaled address at offset 0x54 from the paired low portion multiplied by 256, and overwrites the earlier byte with the shift-derived value’s low byte.

The scaled-address word at offset 0x14 is cleared before a byte is read at offset 5. The compact-base word at offset 0x14 is then cleared, and the saved byte is widened into the scaled-address word at offset 0x34.

A subsequent read of scaled address plus 0x14 supplies a retained word. The compact-base clearing is repeated, followed by two byte stores of that retained word’s low byte at compact base plus 0x15.

The read-back is a real represented read. Earlier clearing does not justify replacing it with zero independently of aliasing and memory semantics.

### Fixed-location accesses and linked updates

After the two compact-base byte stores, a byte is read from fixed address **0x05**. Only afterward is a byte written to fixed address **0x01**, using the compact base’s low byte. The byte obtained from 0x05 is widened and used as an address base for subsequent accesses.

The resulting region publishes and follows word links at offsets 0x54 and 0x74. Important relationships include:

- The retained shifted word is written at scaled address plus 0x11 as a byte, then that byte field is cleared after an intervening word publication through the retained read-back value.
- A word at the byte-selected base plus 0x54 is read before that field is overwritten.
- That saved word becomes a **link seed** used for self-valued stores, scaling, and later address traversal.
- A link from scaled address plus 0x74 receives successive word publications at offset 0x54 and repeated low-byte updates at offset 9.
- The compact-base word at offset 0x74 is used both to select a linked destination and as the value published there. The representation contains multiple accesses; no single cached load is guaranteed.

The fixed word at **0x54** is then written with the link seed shifted left one bit. This precedes the later fixed byte store at **0x15**, which receives the compact base’s low byte. Between these fixed stores are derived word and byte writes, including repeated updates at compact base plus 0x14 and plus 0x15.

The linked region also uses four-times and eight-times-scaled forms of the link seed. It updates fields at offsets 0x0D, 0x14, 0x15, 0x34, 0x44, and 0x54, and follows links at offsets 4, 0x64, and 0x74. Byte reads at offset 5 select later word-read bases. Those byte reads are separate observations and can differ if intervening stores overlap their locations.

The final such byte-selected link supplies a **selected link**; twice that link becomes the **doubled-link base** used after the publication region.

### Constant stores and publication

The function writes 0x3A using three address calculations, in this order:

| Destination calculation | Store width |
|---|---:|
| Four times the selected link | 8 bits |
| Eight times the selected link | 16 bits |
| Four times the selected link, plus 0x20 | 32 bits |

These are not assertions of three distinct locations. The byte and halfword destinations can coincide, and derived arithmetic can create other overlaps.

A second base is formed by subtracting 0x96 from the four-times-scaled link seed and multiplying the result by four. This is the **publication base**. Its word at offset 0x20 receives, in order, 0x20, 0x2F, a widened byte freshly read at publication base plus 4, and 0x20 again.

Next, a stored address is read from fixed word location **0x087FBBBC**. That read precedes the word store of **0x20 at fixed address 0x60**. The loaded value is the **publication address**.

The repeated-publication region retains the loaded address and derived values rather than visibly reloading them each group. Each group performs, in order:

1. A word publication at offset 0x54 from an eight-times-scaled address.
2. A byte publication at publication address plus 0x19.
3. A byte publication at publication base plus 0x11.
4. A word publication at publication address plus 0x34.

The first group uses eight times the original link seed. Subsequent groups use eight times the adjusted value formed by subtracting 0x96. The word published by the first operation is four times the selected link. The byte publications use the low bytes of the publication base and publication address respectively.

This is a statically repeated region, not evidence of a data-dependent loop. Its exact repetition count is **documented_only** in this contract. The individual stores must not be collapsed when the applicable memory model makes them observable.

### Final fixed accesses and fresh byte reads

After the repeated region, the function reads a word from fixed address **0xA9**, then a word at four times the selected link plus 0x74. The fixed byte write at **0x3A** follows both reads. Its value is the low byte of eight times the retained adjusted value plus 0x30.

Before updating fixed address 0x67, the function retains words from doubled-link base plus 0x14 and publication base plus 4. Derived byte and word stores follow, including:

- 0x6C at publication base plus 8.
- Low bytes of the retained publication values at offsets 0x0D and 9.
- A self-valued word at doubled-link base plus 0x54.

It then writes the low byte of the retained 0xA9 word to fixed byte address **0x67**.

The subsequent accesses to 0x67 are distinct observations:

- After reading a word at doubled-link base plus 0x44, the function reads byte 0x67 and writes that byte to fixed address **0x21**.
- Later, after derived-memory updates, it reads byte 0x67 again for a store at publication base plus 9.
- After further derived writes and a word read at publication base plus 0x54, it reads byte 0x67 again for another store at publication base plus 9.

The later reads cannot be replaced with a retained low byte from the earlier 0xA9 word read. Between them are stores that may alias 0x67. In particular, the first later read precedes a byte store at doubled-link base plus 9 and a word store at publication base plus 0x44; the second later read follows those stores and the intervening link read.

These are represented access-order requirements, not a claim that the storage is volatile or that physical bus transactions have been independently established.

### Final linked mutation and transfer

The final region includes a byte store obtained from a signed right shift. The shifted word comes from doubled-link base plus 0x44; the count is the publication base’s low eight bits. Counts can exceed 31. Neither count masking nor a forced-zero result is established.

A word read at publication base plus 0x40 replaces the word at publication base plus 0x10. This follows an earlier byte store at that same offset. Additional publications update the publication address’s fields at offsets 0x44, 0x54, and 0x74.

A word read from publication base plus 0x54 supplies a **final link**. Its offset 0x0D receives a low byte from the retained selected-link-chain word; its offset 0x54 later receives the word value 100. A retained word from publication base plus 0x14 supplies a byte stored at final link plus 0x11.

The concluding traversal reads a **terminal node** from doubled-link base plus 4. It writes the halfword 0x65 at twice that node, then reads a linked address from terminal node plus 0x64. Subsequent operations retain the word at terminal node plus 0x74 and read another address from doubled-link base plus 0x64.

Before the final transfer, the latter address receives the former linked address at offset 0x54, and is itself stored as a word at twice the former linked address. Intervening byte stores remain relevant to aliasing.

The unresolved final transfer receives, in order:

- 0x72.
- The linked address read from terminal node plus 0x64.
- The earlier retained word from doubled-link base plus 0x14.
- The later word read from terminal node plus 0x74.

No visible result check or recovery follows.

## Side effects

### Memory visibility and aliasing

Direct effects include mixed-width accesses to fixed addresses and to addresses constructed from dependency results and prior memory reads.

No allocation separation is established. Consequently:

- Derived stores may overlap fixed locations, including 0x05, 0x54, 0x60, 0x67, and 0xA9.
- Byte stores may affect later word reads and address traversal.
- Word stores may overwrite earlier byte fields.
- A retained address remains retained even if later stores alter the location from which it was loaded.
- A freshly repeated read observes the memory state at its own point in the sequence, subject to the applicable memory model.

There is no established atomicity, synchronization, rollback, or transaction boundary.

### Ownership and errors

No explicit allocation or release is identifiable in the direct phase. Dependencies may nevertheless allocate, release, retain pointers, modify globals, or invalidate memory.

Ownership, borrowing duration, retention, and lifetime guarantees are **documented_only**.

No explicit error status, exception handler, retry, or compensating mutation is represented. Failure to return from a dependency or complete a memory access can leave earlier writes in place. The fault mechanism and reporting contract are unresolved.

## Dependencies

Only the principal function has a supplied verified opaque identity. The following are local opaque references to dependency roles:

| Opaque ID | Role | Unresolved properties |
|---|---|---|
| F-0001 | Entry-context-selected indirect destination | Calling convention, effects, results, return behavior |
| F-0002 | Family of intermediate indirect destinations | Individual identities, result production, memory and ownership effects |
| F-0003 | Final indirect destination | Destination selection, interpretation of four values, return behavior |

F-0002 does not identify all intermediate destinations as one function. No dependency is presumed pure, global-preserving, allocation-free, or ownership-neutral.

## Acceptance examples

These are conditional deductions, not executed tests.

### Paired forwarding

If the opening paired producer supplies low portion 1 and high portion 2, and ordinary 32-bit shifts apply, the following consumer receives 0x100, 2, and 0x400.

### Width and masking

For a low word of 0xFF000001, selecting its low 24 bits before shifting left six produces 0x40. Unrestricted shifting would retain excluded contributions and produce a different value.

If a word is shifted left eight and then logically right eight, its original upper eight bits remain discarded.

### Coincident constant destinations

If the selected link is zero and the reached accesses are permitted, the 0x3A byte and halfword stores both target address zero, in that order. The following word store targets 0x20. Requiring disjoint destinations would reject represented behavior.

### Fixed-access ordering

If accesses are observable, acceptance preserves the byte read at 0x05 before the byte write at 0x01, the fixed word write at 0x54 before the later fixed byte write at 0x15, and the stored-address read before the word write at 0x60.

After publication, acceptance preserves the word read at 0xA9 before the byte write at 0x3A.

### Aliasing of 0x67

Suppose the initial fixed byte store places 0x12 at 0x67. If a later intervening derived store changes 0x67 to 0x34, the next represented read of 0x67 uses 0x34, not the retained low byte 0x12. This applies independently to each later read.

### Repetition and partial failure

For write-observable storage, acceptance preserves each reached publication store, including repeated equal-valued stores. Final-memory equality alone is insufficient.

If execution fails after partial mutation, restoration and an error result are not required by this evidence.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and intended consumer.
- Conventional callable boundary and dependency calling conventions.
- Individual intermediate dependency identities and exact call inventory.
- Production of secondary post-call values.
- Exact repeated-publication count.
- Byte order, alignment, low-address accessibility, and memory-mapped behavior.
- Signed overflow, signed shifts, address overflow, and oversized shift counts.
- Evaluation order among multiple reads contained within a single represented expression where not independently established.
- Dependency allocation, release, ownership, and global effects.
- Concurrency, external interference, and reentrancy.
- Final destination selection and normal return behavior.

These unknowns do not justify assuming disjoint memory or eliminating later reads.

## Evidence

This contract derives from the supplied static representation. Prior prose, reviewer feedback, embedded comments, and warnings are not independent behavioral authority.

Static evidence establishes represented widths, bit transformations, indirect interaction relationships, mixed-width stores, fixed-location access ordering, fresh reads of 0x67, linked traversal, and the final four-value transfer. It does not independently establish machine-level execution semantics or dependency effects.

No implementation access, runtime execution, smoke run, or runtime tests have been performed. Acceptance examples are conditional static deductions, not observed results.
