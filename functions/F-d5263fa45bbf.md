<!-- Trusted provenance: F-d5263fa45bbf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d5263fa45bbf

## Purpose

F-d5263fa45bbf invokes an ordered sequence of unresolved dependencies, transforms dependency-provided values, mutates memory through computed and fixed addresses, and finishes with an unresolved four-argument invocation.

**Established static evidence:** the supplied representation exposes integer transformations, indirect calls, narrow and word-sized memory accesses, repeated overwrites, and address-dependent cross-references. It does not establish a domain-level purpose.

**[INFERENCE]** Repeated field offsets suggest interconnected records. Identifying these as a particular container, allocation, text object, or device structure is not justified.

This contract separates visible access obligations from unavailable dependency semantics and machine-level details. It does not claim that the supplied representation completely establishes the executable calling convention.

## Interface

### Inputs and completion

The declared interface has no explicit parameters and no result value. Execution nevertheless consumes:

- Incoming control context selecting the first indirect target.
- Results of subsequent dependencies, including 32-bit words and 64-bit carriers.
- Additional post-invocation register values without complete return signatures.
- Existing memory at fixed and computed addresses.
- Words and bytes subsequently used to select further addresses.

No explicit success indication, error code, returned pointer, or ownership interest is established.

The visible path returns after the final invocation. Completion requires every preceding access and dependency invocation to complete, and the final dependency to return normally.

### Widths and notation

| Item | Visible width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Combined dependency-result carrier | 64 bits |
| Address-forming scalar | 32 bits |

A carrier’s low word comprises bits 0–31; its high word comprises bits 32–63. These numerical subdivisions do not establish memory endianness.

Byte and halfword stores retain the low eight and sixteen bits, respectively. Byte reads widened into words are zero-extended.

The following labels describe values by their role in the memory phase; they are not recovered implementation identifiers:

| Label | Meaning |
|---|---|
| **A** | Retained dependency word shifted left by 25 bits |
| **B** | Another retained dependency word shifted left by eight bits |
| **S** | Dependency word whose multiplication by \(2^{25}\) produces base **C** |
| **I** | Compact index formed by shifting a dependency word left eight bits, masking with 0x7FFF, then logically shifting right six bits |
| **D** | Twice **I** |
| **R** | Last 64-bit dependency result before direct mutation |
| **P** | Zero-extended byte freshly read at fixed address 0x05 |
| **N** | Word subsequently read at address **P** + 0x54 |
| **Q**, **E** | Four and eight times **N**, respectively |

Under 32-bit bit-vector interpretation, **I** is a multiple of four from 0 through 508; **D** is a multiple of eight from 0 through 1016. Neither range establishes valid storage.

Labels retain the value captured at their specified read. They do not imply that the corresponding memory remains unchanged.

### Preconditions

Normal completion requires executable indirect targets, an applicable calling convention, meaningful dependency-result registers, and readable or writable storage for every requested access width. This includes low addresses, byte-derived addresses, scaled addresses, and potentially overlapping fields.

No visible validation enforces these conditions. Alignment, address permissions, endianness, and address-space rules are **documented_only**.

## Behavior

### Dependency sequence and arithmetic

A long sequence of indirect invocations precedes the first explicit data-memory mutation. The first target depends on incoming control context; later targets are selected through address calculations shown in the representation.

Calls remain observable even when their displayed results are discarded. Dependencies cannot be assumed pure, interchangeable, removable, or preserving of global state.

Visible argument construction includes zeros, shifted low words, unchanged or transformed high words, duplicated arguments, retained earlier results, and additional post-call register values. A call with no displayed arguments does not establish the absence of implicit ABI inputs.

Masks select fields of widths including 11, 12, 13, 14, 17, 18, 19, 20, 21, 22, and 24 bits. Width and transformation order matter:

- Unsigned right shifts zero-fill.
- Masking before a shift is not generally interchangeable with masking afterward.
- Intermediate 32-bit truncation cannot be replaced by unlimited-precision arithmetic.
- Unsigned 64-bit shifts by 34, 36, and 44 bits correspond to the high word logically shifted by 2, 4, and 12 bits.
- A byte store of an address-like value stores only its low byte.

For example, consecutive 32-bit left shifts by 14 and 28 bits leave no surviving bits under bit-vector interpretation. Signed shifts and multiplications that exceed the signed range do not establish portable overflow semantics. Actual machine behavior remains **documented_only**.

### Initial memory publication

The first four explicit stores have this order:

1. A word containing **A** goes to the address selected by the high word of **R**, at offset 0x14.
2. The high word’s low byte goes to **A** + 0x09.
3. A word containing **C** goes to 256 times the low word of **R**, at offset 0x54.
4. The low byte of **A** overwrites the byte at **A** + 0x09.

Next, **C** + 0x14 receives a zero word before the byte read at **C** + 0x05. A zero word store at **D** + 0x14 precedes publication of that byte as a zero-extended word at **C** + 0x34.

A word is then read from **C** + 0x14, followed by another zero word store at **D** + 0x14. The low byte of the captured word is written twice consecutively at **D** + 0x15.

The captured word must not automatically be treated as zero. Intervening accesses can overlap **C** + 0x14.

### Early fixed-address effects and linked fields

The byte read at fixed address **0x05** occurs after those duplicate byte stores and before the byte write at fixed address **0x01**. The latter receives the low byte of **D**.

The captured byte **P**, rather than a later reread of 0x05, selects subsequent storage. Its offset 0x15 receives the low byte of **I**.

The next linked mutations publish **B** narrowly at **C** + 0x11 and as a word through the previously captured **C** + 0x14 value, at offset 0x54. The byte at **C** + 0x11 is then overwritten with zero.

The word **N** is captured from **P** + 0x54 before that field is replaced with the earlier **C** + 0x14 word. **D** + 0x34 receives **I**.

Further operations use the word at **C** + 0x74 and fresh accesses through **D** + 0x74. They include:

- An offset-0x54 store containing **S** shifted left by 26 bits.
- A self-reference store through the value selected at **D** + 0x74.
- Repeated stores of **N** to its own offset 0x24.
- Repeated low-byte publication of **N** at the selected destination’s offset 0x09.
- Replacement of an offset-0x54 field with **B**.

The expression using **D** + 0x74 contains separate word-read occurrences. The representation does not establish their machine-level evaluation order within that expression.

A word containing **S** shifted left by 26 bits is stored at **D** + 0x14. **Only afterward**, fixed address **0x54** receives the word formed by shifting **N** left once. That fixed store precedes two word stores of **N** at **D** + 0x14.

After two byte stores of the low byte of **Q** at **D** + 0x15, fixed address **0x15** receives the low byte of **D**. This is a separate fixed-address effect, not merely another reference to **D** + 0x15.

### Scaled and byte-derived cross-references

The next region uses **Q** and **E** to publish scaled values and traverse fields:

- **Q** + 0x54 first receives **B**, then later **Q**.
- **D** + 0x34 receives **Q**.
- A word read at **D** + 0x74 is doubled to select another base.
- That doubled base is stored at **N** + 0x44.
- A byte read at **Q** + 0x05 selects a word read at the byte value plus 0x74. The resulting word selects another offset-0x44 destination.
- Narrow writes at **Q** + 0x15, **Q** + 0x0D, and linked offset-0x0D fields publish low bytes of scaled or loaded values.
- Self-reference words are written at offset 0x14 of **Q** and a destination freshly read through **Q** + 0x64.

A word read at **Q** + 0x04 selects another base whose offset-0x05 byte is read twice at distinct points. The first byte is widened for a word store through a previously selected destination. The second byte selects a fresh word read at its value plus 0x74. Intervening writes prevent assuming that the two byte reads agree.

Let **L** denote that second byte-selected word, and let **T** be twice **L**. Subsequent narrow publication uses **T**; stores also restore **Q** at **Q** + 0x54 and **E** at **Q** + 0x14.

These offsets describe individual accesses, not validated record boundaries. No uniform object layout or disjointness guarantee is established.

### Literal publication and repeated writes

The value 0x3A is stored as:

- One byte at four times **L**.
- One halfword at eight times **L**.
- One word at four times **L**, plus 0x20.

Let **H** be **Q** minus 0x96, **U** be four times **H**, and **V** be four times **L**, with the arithmetic-width qualifications already stated.

At **U** + 0x20, the ordered word values are 0x20, 0x2F, a zero-extended fresh byte from **U** + 0x04, and 0x20 again.

The word at fixed global cell **0x087FBBBC** is then read to capture publication base **J**. **This read precedes** the fixed word store of 0x20 at **0x60**. An implementation cannot move the global read after that store on an assumption of non-aliasing.

The publication region begins with four ordered writes:

- **V** as a word at **E** + 0x54.
- The low byte of **U** at **J** + 0x19.
- The low byte of **J** at **U** + 0x11.
- **E** as a word at **J** + 0x34.

Subsequent repeated groups use eight times **H** instead of **E** for both the scaled offset-0x54 destination and the word published at **J** + 0x34. Within each group, the order remains word, byte, byte, word.

The first group therefore differs from the subsequent groups. These writes do not visibly advance a cursor. **J** remains the captured base; the global selector cell is not freshly read for each group.

Exact repetition multiplicity is not quantified by this contract. This is an explicit trace-coverage limitation, not evidence that repetition is arbitrary or data-dependent. Coalescing the region to one final assignment is not justified.

### Late fixed cells and fresh-read obligations

After repeated publication, the next observations occur in this order:

1. A word is captured from fixed address **0xA9**.
2. A word is captured from **V** + 0x74.
3. Fixed byte **0x3A** receives the low eight bits of \(8H + 0x30\).
4. Words are captured from **T** + 0x14 and **U** + 0x04.

The store at 0x3A uses the adjusted scaled value **H**, not unadjusted **Q**. Its byte width is contractual.

Subsequent byte stores publish the low byte of **U** at **T** + 0x0D, literal 0x6C at **U** + 0x08, and the low byte of **J** at **U** + 0x0D and **U** + 0x09. **T** + 0x54 temporarily receives **T**.

Fixed byte **0x67** then receives the low byte of the saved word from 0xA9. A word read at **T** + 0x44 occurs before fixed byte **0x21** is assigned from a **fresh read of 0x67**.

There are two further fresh reads of 0x67, each supplying a later byte store at **U** + 0x09. They are not necessarily copies of the originally saved low byte:

- The first follows stores through **J**, a word read at **U** + 0x40, a word store at **J** + 0x74, a word store at **U** + 0x10, and a word store at **J** + 0x44.
- Between the first and second, a byte is stored at **T** + 0x09, the saved 0xA9 word is stored at **U** + 0x44, and a word is freshly read from **U** + 0x54.

Any intervening computed-address write may alias 0x67. Each consumer must use the cell contents at its own read point.

The earlier word from **T** + 0x44 also supplies a narrow write at **U** + 0x10 and a signed-right-shift result stored narrowly at **T** + 0x01. The shift count is **U**’s low byte. Oversized-count behavior is unresolved. The subsequent word store at **U** + 0x10 overlaps the earlier byte store.

### Final mutation and transfer

Let **K** be the word freshly captured from **U** + 0x54 between the two later 0x67 reads. The saved word from **V** + 0x74 supplies low-byte stores at **K** + 0x0D and **T** + 0x11.

Before the latter store, **T** + 0x54 receives the word previously saved from **T** + 0x14, and another word is freshly read from **U** + 0x14. That fresh word later supplies a low-byte store at **K** + 0x11.

The low byte of **K** is written at **U** + 0x09, and **K** is written as a word at **U** + 0x44. A fresh word from **T** + 0x04 selects base **Y**. A halfword containing 0x65 is written at twice **Y** before a word **Z** is captured from **Y** + 0x64.

After the narrow store at **K** + 0x11, **K** + 0x54 receives the word 100. The remaining memory obligations are:

- A word is captured from **Y** + 0x74 for the final invocation.
- A destination **X** is freshly read from **T** + 0x64.
- The low byte of **Y** is written at **T** + 0x09.
- **Z** is written as a word at **X** + 0x54.
- **X** is written as a word at twice **Z**.

The final computed-address word store occurs **before** the unresolved invocation. It cannot be omitted or moved past the transfer.

The final arguments, in order, are 0x72, **Z**, the word saved earlier from **T** + 0x14, and the word captured from **Y** + 0x74. Later aliasing writes do not replace these captured arguments with fresh field contents.

## Side effects

Direct effects include computed-address mutation and exact fixed accesses at 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, 0xA9, and the publication-selector cell. Fixed storage must be treated by address and width, not as independent logical globals.

No disjointness assumption permits collapsing duplicate writes, discarding temporary values, caching fresh reads, or reordering overlapping byte and word accesses. Device-memory behavior is not established; access order remains relevant to alias-dependent behavior regardless.

No identified allocation, release, retain, or ownership-transfer contract exists. Unknown dependencies may alter globals, perform I/O, or acquire or release resources; none of those behaviors may be assumed absent or present.

No validation, rollback, exception translation, or explicit error-reporting path is visible. Failure may leave prior effects intact. Atomicity, synchronization, reentrancy, and thread safety are **documented_only**.

## Dependencies

Only F-d5263fa45bbf has an established identity mapping. The following are document-local opaque references:

| ID | Scope | Established interaction |
|---|---|---|
| F-unknown-01 | First indirect target | Selected using incoming control context |
| F-unknown-02 | Ordered family of intervening targets | Supplies scalar/carrier results and receives transformed or retained values |
| F-unknown-03 | Final unresolved target | Receives 0x72 and the three captured words specified above |

F-unknown-02 denotes multiple unresolved targets, not one shared callee. Complete signatures, preservation guarantees, ownership behavior, and failure behavior are unavailable. The complete per-invocation dependency trace is not enumerated here.

## Acceptance examples

These are conditional static obligations, not executed tests.

- **Compact index:** If the index-producing word’s low seven bits equal 0x7F, **I** is 508 and **D** is 1016 under 32-bit bit-vector interpretation. The fixed byte writes at 0x01 and 0x15 each publish 0xF8 when reached.
- **Shifted fixed word:** If **N** is 0x12345678 and no earlier access fails, the fixed word store at 0x54 contains 0x2468ACF0. It occurs after the specified **D** + 0x14 store and before the subsequent stores of **N** there.
- **Fixed read ordering:** The captured **P** comes from reading 0x05 before writing 0x01. Reversing those operations is not accepted merely because ordinary non-overlapping RAM would produce the same result.
- **Selector ordering:** If the word store at 0x60 affects the selector’s observable value, **J** still comes from the preceding selector read.
- **Adjusted byte:** If **H** is 0x123, the late byte store at 0x3A contains 0x48, the low byte of \(8H + 0x30\).
- **Fresh 0x67 reads:** If an intervening computed store changes 0x67 from 0xAB to 0xCD, a subsequent consumer of 0x67 uses 0xCD. Reusing the saved 0xAB is insufficient.
- **Final aliasing:** If the store of 100 changes storage later read through **Y** + 0x74 or **T** + 0x64, those reads observe the resulting state. Conversely, the final store through twice **Z** does not trigger rereading already captured invocation arguments.
- **Partial failure:** If the final computed-address store fails, earlier effects are not visibly undone, and reaching F-unknown-03 cannot be asserted.
- **Observable repetition:** Matching final RAM contents alone does not justify removing repeated publication accesses.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, record types, and memory ownership.
- Indirect-target identities, full signatures, implicit inputs, and additional result-register conventions.
- Signed-overflow behavior, address-wrap rules, and oversized signed-shift behavior.
- Endianness, alignment, permissions, and low-address validity.
- Aliasing relationships and whether storage is ordinary RAM or externally observable memory.
- Hidden dependency effects and whether the final transfer returns normally.
- Fidelity of unusual address calculations in the supplied representation.

Contract coverage is also limited: the full dependency-call trace and exact repeated-publication count are not enumerated. Those omissions prevent treating this document alone as an exhaustive executable-equivalence oracle. They do not weaken the explicit fixed-access, fresh-read, or final-tail ordering obligations.

## Evidence

Evidence consists solely of the supplied static representation. Embedded comments, prior prose, and reviewer feedback were not treated as behavioral authority.

The representation supports the stated access widths, fixed addresses, captured-value relationships, distinct read occurrences, publication ordering, final computed-address store, and final argument sources. Domain interpretations are marked **[INFERENCE]**; unresolved semantics are marked **documented_only**.

No runtime execution or runtime tests have been performed. No trusted provenance hash is asserted.
