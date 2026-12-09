<!-- Trusted provenance: F-8ff573e3bbd2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8ff573e3bbd2

## Purpose

F-8ff573e3bbd2 accepts two 32-bit inputs, makes an extended ordered sequence of indirect dependency calls, mutates computed-address and fixed-address storage, and performs a final unresolved indirect transfer.

The established behavior is state-changing, not a pure calculation. No application-level purpose is established. Repeated offsets, self-referential stores, and character-like constants do not establish object construction, text formatting, decoding, or device initialization.

This contract distinguishes:

- **Established static evidence:** widths, transformations, interactions, and access ordering visible in the supplied representation.
- **[INFERENCE]:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which no execution semantics are prescribed.

Every operation described is conditional on execution reaching it. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First input | 32 bits | Forwarded unchanged as the initial dependency’s first explicit argument. |
| Second input | 32 bits, represented as signed | Forwarded unchanged as the second explicit argument and shifted left by nine for the third. |

No input validation, range restriction, signed comparison, or negative-value rejection is visible. Neither input has an established interpretation as a pointer, length, identifier, or enumeration.

### Implicit inputs

Behavior additionally depends on:

- Incoming control-link state used to derive the first indirect target.
- Unresolved dependency results, including 32-bit words and quantities represented as 64-bit pairs.
- Additional result-register values with unavailable producer contracts.
- Existing contents of computed-address and fixed-address memory.
- The unresolved final transfer target.
- The environment’s arithmetic, addressing, alignment, byte-order, and memory-access rules.

The explicit input pair does not determine the resulting access trace or final state.

### Outputs and completion

No explicit return value or status channel is represented. Observable outputs include dependency interactions, memory accesses, mutations, and the final transfer’s arguments.

A return is represented after the terminal transfer if its target returns. Successful return, termination, and validity of the returning context remain documented_only.

### Preconditions

Successful traversal requires every reached target to be executable and every reached memory access to be valid at its stated width. Any additional dependency preconditions must also hold.

These are execution requirements, not checks implemented by this function. In particular, accessibility of low absolute addresses, unaligned word accesses, and addresses derived from byte values must not be assumed.

## Behavior

### Dependency phase

The first interaction with F-opaque-001 forwards the first input, the unchanged second input, and the second input shifted left by nine, in that order. No explicit validation or direct memory access is represented before this interaction.

A long straight-line family of calls to F-opaque-002 follows. Calls with no displayed arguments may still consume implicit state and produce side effects. Calls whose explicit results are unused remain observable interactions.

An early result is represented as a 64-bit quantity. The next relevant four-argument interaction receives:

- Its low 32-bit half shifted left by eight.
- Its high 32-bit half unchanged.
- Its high half shifted left by six.
- Its high half shifted left by nine.

Later interactions use saved results, low and high halves, masked fields, scaled values, literal zeros, and additional result-register values. Saved quantities are reused across intervening calls. This reuse does not establish that intervening dependencies preserve globals or memory.

No explicit conditional branch, retry loop, error exit, or rollback is visible in this phase. Dependencies may nevertheless fault or fail to return.

### Widths and arithmetic

The representation distinguishes 8-bit byte accesses, 16-bit stores, 32-bit arithmetic and word accesses, and selected 64-bit result extractions.

Established field transformations include:

| Transformation | Contribution |
|---|---|
| Low 24 bits shifted left by six | Original bits 0–23 occupy bits 6–29. |
| Low 22 bits shifted left by eight | Original bits 0–21 occupy bits 8–29. |
| Low 22 bits shifted left by seven | Original bits 0–21 occupy bits 7–28. |
| Low 24 bits shifted right by twenty | Original bits 20–23 become bits 0–3. |
| Low 24 bits shifted right by nineteen | Original bits 19–23 become bits 0–4. |
| Low 19 bits shifted left by two | Original bits 0–18 occupy bits 2–20. |

Masking and shifting retain their represented order. Unsigned right shifts are logical. Byte-to-unsigned-word conversions zero-extend; byte stores retain only the low eight bits.

Extraction after a 64-bit shift occurs at 64-bit width. Shifting a paired result right by 34 and then selecting 32 bits extracts the high half shifted right by two, not the low half shifted by 34.

Many left shifts, multiplications, and address calculations involve signed 32-bit values. Portable overflow semantics are not established. Examples using modulo-\(2^{32}\) arithmetic explicitly assume a 32-bit bit-vector interpretation.

The terminal variable right shift has two independent uncertainties:

- Its count is the low eight bits of a derived quantity; behavior for counts of 32 or greater is not established.
- Its operand is represented as a **signed 32-bit integer**. For negative operands, right-shift behavior is not established as portable even when the count is below 32. Logical zero-fill must not be assumed, nor may arithmetic sign-fill be prescribed without environment evidence.

### Initial computed-address mutations

The final paired dependency result supplies two address-related quantities. Other saved results supply additional bases and scaled values.

The first mutation group preserves these ordering relationships:

- A word store at the final high-half base plus 0x14 precedes a byte store at another derived base plus 0x09.
- A word store at the final low half scaled by 256, plus 0x54, separates two writes to that byte destination.
- A separate derived base has its word at offset 0x14 cleared before its byte at offset 0x05 is read.
- A word clear through another base intervenes before that byte is zero-extended and stored at offset 0x34 of the cleared base.
- A subsequent word read at offset 0x14 is a fresh memory access, not an unconditional reuse of zero.

The last distinction matters if intervening writes overlap the word being read.

A small address-related quantity is obtained by shifting a result left by eight, retaining bits selected by 0x7fff, then shifting right by six. Under 32-bit bit-vector semantics, it is a multiple of four from 0 through 508. Twice that quantity is a multiple of eight from 0 through 1016.

### Early fixed-address accesses

The following absolute accesses are established, in the stated relative order. Computed-address operations intervene; these are not one contiguous block.

| Absolute address | Width and direction | Value and ordering |
|---:|---|---|
| 0x05 | 8-bit read | Occurs after the initial mutation group and two identical byte stores at the doubled-small-quantity base plus 0x15. The loaded byte is zero-extended and retained as an address base. |
| 0x01 | 8-bit write | Immediately follows that fixed byte read; receives the low byte of the doubled small quantity. |
| 0x54 | 32-bit write | Later receives an earlier loaded word shifted left by one. A computed word store at offset 0x14 precedes it; further computed stores at that offset follow it. |
| 0x15 | 8-bit write | Occurs after those computed word stores and another pair of identical computed byte stores. Receives the low byte of the doubled small quantity. |

The byte loaded from absolute 0x05 is used for accesses at offsets 0x15 and 0x54. The word read at that byte-derived base plus 0x54 is saved before that location is overwritten. This saved word supplies the value later shifted into absolute 0x54 and participates in subsequent scaling and addressing.

These absolute locations are not structure-relative fields. A computed destination may nevertheless overlap them. No disjointness guarantee is established.

### Layout and intermediate mutations

Recurring offsets describe access locations, not a verified object layout.

| Relative offset | Observed width and use |
|---:|---|
| 0x01 | Byte write |
| 0x04 | Byte or word read, depending on base |
| 0x05 | Byte read |
| 0x08, 0x09, 0x0d | Byte writes |
| 0x10 | Byte and word writes |
| 0x11, 0x15, 0x19 | Byte writes |
| 0x14 | Word reads and writes |
| 0x20, 0x24, 0x34 | Word writes |
| 0x40 | Word read |
| 0x44, 0x54, 0x74 | Word reads and writes |
| 0x64 | Word reads |

Intermediate mutations include self-referential word stores, repeated byte stores, scaled address-like values, and word reads through values previously loaded from memory. Byte reads also contribute to addresses.

A mixed-width group writes numeric 0x3a to three derived destinations using byte, 16-bit, and word widths.

A later computed word destination at offset 0x20 receives, in order, 0x20, 0x2f, a zero-extended byte read from offset 0x04 of the same base, and 0x20. The byte read occurs after the first two stores.

### Fixed base load and repeated writes

After that four-store sequence, a word is loaded from fixed storage at absolute **0x087fbbbc**. The loaded value becomes a saved base for subsequent writes.

Only after that base load does a 32-bit store write numeric **0x20 to absolute 0x60**. Computed-address mutations then begin a long explicitly repeated four-write group.

Each full group performs, in order:

- A word store of a saved scaled quantity at a computed destination plus 0x54.
- A saved low-byte store at the fixed-storage-derived base plus 0x19.
- A second saved low-byte store at a different base plus 0x11.
- A word store of the group’s scaled address quantity at the fixed-storage-derived base plus 0x34.

The first group uses an earlier scaling input than the following groups. The fixed-storage base is retained from the earlier load; the repeated groups do not visibly reload its fixed location.

The exact repetition count is documented_only in this contract. The repetition is explicit, not an input-controlled loop. It must not be collapsed merely because successive stores appear identical: overlap or externally observable storage may make each access significant.

### Terminal fixed storage and interleaved mutations

For this region, **working base**, **double-derived base**, and **fixed-loaded base** are descriptive labels for saved computed values, not source identifiers or verified object types.

After the repeated group:

- A **32-bit word is read from absolute 0xa9 and saved**.
- Another word is read through a separately scaled base at offset 0x74.
- A byte is written to absolute **0x3a**, using the low-byte result of eight times the adjusted scaling quantity plus numeric 0x30.
- Words are saved from the double-derived base plus 0x14 and the working base plus 0x04.

Computed byte writes follow at offsets 0x0d, 0x08, and 0x09. The offset-0x08 store writes numeric 0x6c. A self-referential word store at the double-derived base plus 0x54 occurs before the next fixed-address store.

Absolute **0x67 then receives the low byte of the saved word from 0xa9**. This does not change the saved full-width word into a byte-sized value.

The next established accesses distinguish that saved word from later fixed-byte observations:

1. A signed word is loaded from the double-derived base plus 0x44.
2. Absolute **0x67 is read as a byte**, and its observed value is written as a byte to absolute **0x21**.
3. Computed stores write the loaded word’s low byte at the working base plus 0x10 and the full word at the fixed-loaded base plus 0x54.
4. The signed variable right shift contributes a byte store at the double-derived base plus 0x01.
5. A word store replaces the fixed-loaded base’s offset-0x54 field with the working-base value.
6. Further word reads and stores affect offsets 0x40, 0x74, 0x10, and 0x44.
7. Absolute **0x67 is read again** for a byte store at the working base plus 0x09.
8. A computed byte store intervenes before the **saved full word from 0xa9** is stored at the working base plus 0x44.
9. A word is loaded from the working base plus 0x54.
10. Absolute **0x67 is read a third time** for another byte store at the working base plus 0x09.

Each read of 0x67 observes storage at its own position in the sequence. Replacing all three reads with the byte initially stored there requires assumptions about aliasing and storage stability that are not established. Intervening computed writes may overlap fixed storage.

The saved 0xa9 word remains a separate retained value even if later writes alter memory at 0xa9. Likewise, later writes to 0x67 do not retroactively alter that saved word.

### Final updates and transfer

Further mutations restore or replace words using previously saved reads, write low bytes at offsets 0x0d and 0x11, and overwrite the working base’s offset-0x09 byte and offset-0x44 word.

The final region includes:

- A 16-bit store of numeric 0x65 at twice a newly loaded address-like value.
- A subsequent word read at offset 0x64 from that value.
- A byte store using the low byte of a recently loaded word.
- A word store of decimal 100 at offset 0x54.
- Additional reads at offsets 0x74 and 0x64.
- Computed word stores before the terminal transfer.

F-opaque-003 receives four explicit arguments: numeric 0x72, the word recently loaded at offset 0x64, the word saved earlier from the double-derived base plus 0x14, and the later word read at offset 0x74.

No explicit target validation or argument validation precedes this transfer.

## Side effects

### State and ordering

Direct effects include byte, 16-bit, and word writes to computed and absolute addresses. Dependencies may introduce additional effects.

The operation is not established as atomic, transactional, synchronized, idempotent, or reentrant. Earlier calls and writes may remain effective if execution stops later. No rollback is visible.

Repeated accesses and overwritten intermediate values remain part of the represented behavior. The evidence establishes neither ordinary-memory semantics nor hardware-register semantics.

No global-preservation guarantee may be inferred for unresolved dependencies. No guarantee excludes I/O, mutation of unrelated storage, or nonreturning behavior.

### Ownership and errors

No explicit allocation, release, reference-count operation, or ownership transfer is identifiable. Unresolved dependencies may nevertheless allocate or release memory. Address-like values cannot automatically be classified as owned or borrowed pointers.

No explicit error result, diagnostic, exception construction, or recovery callback is represented. Invalid targets, inaccessible memory, unsupported alignment, and arithmetic edge cases have no established recovery contract.

## Dependencies

The supplied mapping identifies only F-8ff573e3bbd2. These opaque IDs denote unresolved dependency roles, not verified distinct functions.

| Dependency ID | Role |
|---|---|
| F-opaque-001 | Initial indirect target derived from incoming control-link state, with an added displacement of 0xffe. |
| F-opaque-002 | Ordered family of intermediate indirect-call sites. |
| F-opaque-003 | Unresolved terminal transfer target. |

F-opaque-002 may include many distinct targets. Similar expressions do not prove target identity.

Calling conventions, implicit arguments, global effects, ownership, failures, and return behavior remain documented_only. A represented 64-bit result may denote two result registers rather than one semantic return object.

## Acceptance examples

These are conditional static examples, not executed tests.

### Input forwarding and width

With second input 3, the initial interaction forwards the first input unchanged, then 3 and 1536.

Under modulo-\(2^{32}\) semantics, second-input bit pattern 0x00800000 produces a zero third argument after the nine-position left shift; its unchanged second argument remains 0x00800000.

### Paired result

For the early paired result with low half 1 and high half 2, the corresponding four explicit arguments are 256, 2, 128, and 1024. This prescribes no memory byte order.

### Mask and conversion

Selecting the low 24 bits of 0xff123456 and shifting left by six yields 0x048d1580.

A reached byte read of 0xe1 becomes unsigned word value 225, not −31.

### Fixed-address ordering

If all relevant accesses succeed, the byte read at absolute 0x05 precedes the byte write at 0x01. The later word write at 0x54 precedes the byte write at 0x15. The fixed-base word load at 0x087fbbbc precedes the word store of 0x20 at 0x60.

### Saved word versus fresh byte reads

Suppose the word read at 0xa9 is 0x12345678. The subsequent byte store to 0x67 supplies 0x78, while the later saved-word store supplies 0x12345678.

If intervening permitted aliasing changes 0x67 to 0xab before one of its later reads, that read supplies 0xab. It must not be replaced with saved 0x78. A full-word observation can likewise change independently of the retained word.

### Signed terminal shift

For a nonnegative signed operand 256 and count 4, the right-shift contribution is 16 before byte truncation.

For a negative operand and count 4, this contract does not choose sign-fill or zero-fill. Counts of 32 or more introduce a separate unresolved case.

### Partial failure and transfer

Failure after earlier writes does not require rollback or a returned status. If F-opaque-003 is reached, its first explicit argument is 0x72; its remaining arguments come from the specified saved and recent reads, not the original inputs.

## Uncertainties

The following remain documented_only:

- Application purpose and valid input domain.
- Completeness and accuracy of the represented control flow.
- Callee identities, implicit inputs, preservation rules, and ownership effects.
- Semantic interpretation of paired results.
- Signed overflow, address arithmetic, and oversized shifts.
- Right shifts of negative signed terminal operands, independently of oversized counts.
- Byte order, alignment, low-address accessibility, and storage ownership.
- Relationships and overlap among computed bases and absolute storage.
- Exact multiplicity of the repeated write group.
- Ordinary-memory versus externally observable storage semantics.
- Concurrency, synchronization, lifetime, and terminal return conditions.

**[INFERENCE]** Recurring offsets and self-references may suggest linked state. Character-like constants may suggest character-related behavior. Neither establishes an object model, encoding, string result, or safe high-level algorithm.

## Evidence

This contract uses only static examination of the supplied representation. The prior draft and feedback do not independently establish behavior.

Evidence includes explicit widths, argument transformations, access order, absolute locations, saved-value reuse, constants, and terminal arguments. The overlapping-global-storage warning and unresolved terminal control flow limit higher-level interpretation.

No repository, executable, dependency implementation, runtime trace, or emulator was accessed. No runtime tests were performed. Acceptance examples are conditional consequences of the supplied static operations, not observations of successful execution.
