<!-- Trusted provenance: F-cfc084e8ef88; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cfc084e8ef88

## Purpose

F-cfc084e8ef88 combines an ordered sequence of unresolved indirect invocations with width-sensitive transformations and direct memory mutations. It ends with an unresolved indirect transfer represented as a four-argument invocation.

**Established static evidence:** two explicit 32-bit inputs, no explicit return value, dependency-produced words and wide results, computed-address accesses, fixed-address accesses, and repeated reads and writes.

**Inferred intent:** some cross-address writes resemble associations between linked state. No object model, domain operation, buffer format, or resource-management purpose is established.

This contract describes statically visible behavior without asserting that the supplied representation is executable as written. Unresolved matters are marked **documented_only**. In particular, this document is not a complete invocation-by-invocation implementation oracle for the extensive initial dependency region.

## Interface

### Explicit inputs and output

| Element | Width | Established behavior |
|---|---:|---|
| First input | 32 bits, represented as signed | Passed unchanged to F-000000000001 and also passed after a six-bit left shift. |
| Second input | 32 bits, opaque | Passed unchanged to F-000000000001. No subsequent direct use is visible. |
| Return value | None explicitly represented | No established status, pointer, count, or computed result. |

The first invocation displays three argument positions: the first input, the second input, and the shifted first input. Neither explicit input is directly dereferenced by this function in the supplied representation. Neither has an established ownership interpretation.

### Implicit inputs

Behavior also depends on:

- Entry linkage state used to derive the first indirect target.
- An incoming 32-bit machine-state word without visible initialization.
- Secondary result-state words exposed after selected invocations.
- Dependency results represented as 32-bit words or 64-bit aggregates.
- Existing memory contents, including values subsequently used as addresses.
- A separately loaded global word.
- The final unresolved transfer target.

The apparent two-input interface is therefore incomplete as a description of all execution inputs.

### Preconditions

Every reached dependency target must support the actual execution convention. Every reached memory access must be supported by the environment.

No visible checks establish readable or writable extents, alignment, non-null addresses, valid low addresses, bounded dependency results, or safe memory-derived shift counts. These are environmental requirements, not validation performed by F-cfc084e8ef88.

Ordinary completion additionally requires that all reached invocations return normally.

## Behavior

### Execution and ordering model

The represented path contains an initial dependency-driven region, a direct-memory mutation region, and the final indirect invocation. There is no visible conditional branch, retry, bounds check, error dispatch, or rollback.

Dependency invocations remain observable even where their displayed results are unused. An invocation displaying no arguments does not establish an empty machine-level input set.

Direct accesses must preserve the ordering constraints described below. Equal addresses, equal stored values, or later overwrites do not justify removing accesses. Computed addresses may overlap each other, fixed-address storage, or the separately loaded global.

### Dependency-driven transformations

F-000000000001 receives the explicit inputs and the shifted first input. Two further indirect invocations follow; the latter supplies a represented 64-bit result.

Early argument construction combines:

- A low result word shifted left by eight bits.
- The corresponding high result word.
- The incoming implicit word shifted left by 22 bits, including an invocation receiving this transformed value twice.
- The low 18 bits of that implicit word shifted left by ten bits.

Later invocations use shifted words, masked subsets, explicit zeros, secondary result state, and values retained across intervening calls. Some transformed values occupy more than one argument position.

The visible transformations include masks of 24, 22, 20, 19, 18, 17, 14, 13, 12, and 11 bits, among others. This does not establish a protocol or packed data format. Explicit zeros, computed zeros, secondary result-state words, and undisplayed argument positions are distinct interface facts.

The complete intermediate invocation trace, concrete target identities, and exact argument mapping at every site remain **documented_only**. This limitation does not authorize reordering, deduplicating, or omitting invocations.

### Width and arithmetic

The primary values and address-like quantities are 32-bit words. Wide results are numerically separated into low and high 32-bit portions; that separation does not establish memory endianness.

Unsigned right shifts are logical. Extracting a wide result after a logical right shift by 34, 36, or 44 bits yields, respectively, its original high word shifted logically right by two, four, or twelve bits.

Byte stores retain only the low eight bits of the supplied value. Unsigned byte reads used in word stores are zero-extended to 32 bits. Halfword stores retain 16 bits.

**Inferred machine interpretation:** left shifts, products, and address arithmetic operate modulo \(2^{32}\). The signed expressions in the representation do not independently establish portable overflow behavior. Examples involving overflow require this interpretation explicitly.

One late component is formed by shifting a dependency word left by eight bits, retaining 15 bits, and shifting logically right by six. Under 32-bit word arithmetic, it equals four times the original word’s low seven bits: a multiple of four from 0 through 508. Its double ranges from 0 through 1016 in multiples of eight.

A late shifted base has its low 25 bits clear under the same interpretation. That numerical property does not establish mapped memory or alignment support.

A later byte store uses a signed right shift with a count taken from the low byte of a computed address. Signed-shift semantics and counts of 32 or greater remain **documented_only**; no count-masking rule is established.

### Access widths and layouts

The following are access-site offsets, not a verified structure layout.

| Width | Observed relative offsets and zero-offset cases |
|---|---|
| 8 bits | 0, 1, 5, 8, 9, 13, 16, 17, 21, 25. The zero-offset case includes a store at a fourfold computed address. |
| 16 bits | Zero-offset stores at selected doubled and eightfold computed addresses. |
| 32 bits | 0, 4, 16, 20, 32, 36, 52, 64, 68, 84, 100, 116. The zero-offset case includes a store at a doubled computed address. |

No minimum allocation size, object boundary, packing convention, or alignment policy follows from these offsets.

### Initial mutation and retained values

For the following descriptions, descriptive labels identify retained values rather than source identifiers:

- **Shifted base:** a dependency word shifted left by 25 bits.
- **Product base:** a separate dependency word multiplied by \(2^{25}\).
- **Bounded component:** the multiple-of-four value described above.
- **Doubled component:** twice the bounded component.
- **Final pair:** the last represented 64-bit result before direct mutation.

A word store at the final pair’s high word plus 20 precedes a byte store at shifted base plus 9. A word store at the final pair’s low word multiplied by 256, plus 84, occurs before a second store to that same shifted-base byte. The second byte value comes from the shifted base itself, not from a fresh dependency result.

Product base plus 20 is cleared before a byte is read at product base plus 5. A clear at doubled component plus 20 precedes the corresponding zero-extended byte store at product base plus 52. Product base plus 20 is then read, followed by another clear at doubled component plus 20. Two byte stores at doubled component plus 21 use the low byte of that retained read.

These stores can affect subsequent reads through overlap. Even where word-arithmetic assumptions make a stored byte zero, the store remains part of the access sequence.

### Cross-address updates and early fixed storage

A byte read at fixed address 5 supplies an address component. After that read, fixed address 1 receives the low byte of the doubled component. Computed-address writes and reads then establish cross-references through offsets including 20, 36, 52, 68, 84, and 116.

For this region, **retained reference** means the word read at the fixed-address-5-derived base plus 84, before that field is overwritten. This value is subsequently used as both data and an address component.

Important ordering constraints include:

- Product base plus 17 receives a byte derived from a retained dependency result and is subsequently cleared.
- A word obtained at product base plus 116 supplies another base for offset-84 and offset-9 writes.
- Doubled component plus 116 is read more than once during one cross-reference update. These are distinct reads, not one contractually cached value.
- Repeated stores at retained reference plus 36 and at another base plus 9 remain separate accesses.

The fixed four-byte store at address **84** occurs after doubled component plus 20 receives a dependency-derived value shifted left by 26 bits, and before that computed field receives the retained reference. Address 84 receives the retained reference shifted left by one bit. The computed offset-20 field subsequently receives the retained reference twice.

Next, two byte stores at doubled component plus 21 carry the low byte of four times the retained reference. The byte store at fixed address **21** follows those stores and carries the low byte of the doubled component. It precedes the next word store at four times the retained reference plus 84.

Thus fixed address 84 and fixed address 21 are active mutation sites, not unspecified incidental globals. Their environment-specific meaning remains unknown, but their widths, values, and placement are established.

### Scaled references and output overwrites

Further cross-address updates use doubled, fourfold, and eightfold versions of retained words. Bytes at offset 5 are reread at different points; intervening writes may change their observations.

A later dependency-derived address chain produces a value used for three stores of **0x3A**:

- One byte at its fourfold address, without an added offset.
- One halfword at its eightfold address, without an added offset.
- One word at its fourfold address plus 32.

A retained fourfold reference is reduced by 150. Call this retained result the **adjusted reference**, and call four times that result the **output base**.

At output base plus 32, four ordered word writes carry 0x20, 0x2F, a zero-extended byte freshly read at output base plus 4, and 0x20 again. The byte read occurs after the first two writes. If storage overlaps, it observes the state resulting from those writes under the actual memory model.

Only after the final 0x20 output-field write is the separate global word read. Call its retained value the **global-derived base**. The four-byte store of **0x20 at fixed address 96** follows this global read and precedes the association-write region.

The global read cannot be deferred until after the address-96 store: aliasing could make that produce a different base. Likewise, address 96 cannot be modeled as an unrelated abstract variable.

### Repeated association region

The association region repeatedly performs an ordered four-write pattern:

- A word cross-reference at a scaled base plus 84.
- A byte at global-derived base plus 25 containing the low byte of the output base.
- A byte at output base plus 17 containing the low byte of the global-derived base.
- A word at global-derived base plus 52.

The first occurrence uses eight times the retained reference for the first destination base and the final stored word. Later occurrences use eight times the adjusted reference instead. The cross-reference value itself is retained from the earlier address chain.

This is finite, explicit repetition, not evidence of traversal or retry behavior. Exact event cardinality remains **documented_only** in this contract. Repeated accesses must not be collapsed merely because the later occurrences display equal addresses and values.

### Late fixed-address reads and mutations

After the association region, a four-byte read at fixed address **169** produces the **retained fixed word**. A word read at the retained fourfold cross-reference base plus 116 follows. The byte store at fixed address **58** then carries the low byte of eight times the adjusted reference plus 48.

That address-58 store precedes the subsequent word reads at another retained doubled base plus 20 and at output base plus 4. Call that doubled base the **late retained base**, and the word read from its offset 20 the **retained offset-20 word**.

The ordering is therefore material: address 169 is read before address 58 is written, while the later offset-20 and output-offset-4 reads occur after the address-58 write. The intervening computed offset-116 read also remains before that write.

Further computed writes include a byte value 0x6C at output base plus 8, byte associations at offsets 9 and 13, and a self-reference word at late retained base plus 84.

Fixed address **103** then receives the low byte of the retained fixed word. A computed word read at late retained base plus 68 occurs before a fresh byte read at address 103 supplies the byte stored at fixed address **33**.

The address-33 store is therefore a copy of the byte observed at address 103 at that time. It is not an unconditional copy of a retained low byte: the intervening computed read and unrestricted aliasing or external state changes are not eliminated by the representation.

### Fresh address-103 reads and retained-value writes

Computed writes intervene before two later uses of fixed address 103. Those uses are separate fresh byte reads, each supplying a store at output base plus 9.

Between and around these reads, the function performs writes at global-derived base plus 84, late retained base plus 1 and plus 9, output base plus 16 and plus 68, and other computed locations. Any of them may overlap address 103.

The full retained fixed word is separately written at output base plus 68. It remains the word originally read from address 169; it is not reconstructed from later address-103 bytes.

The global-derived offset-84 field receives a word obtained from late retained base plus 68 and then the output base. A later write at **late retained base plus 84** uses the **retained offset-20 word**. This is a retained-value write, not an established restoration of prior offset-84 contents. No alias relationship proving restoration is supplied.

A word read at output base plus 64 is copied to output base plus 16. A retained output-offset-4 word is also written at global-derived base plus 116.

### Final mutations and transfer

Near the end, a word read at late retained base plus 4 supplies another base. A halfword store of **0x65** occurs at twice that base without an added offset. Reads from its offsets 100 and 116 supply, respectively, a late address-like value and the final fourth argument.

Other final effects include:

- A byte association at an offset-17 field.
- A word store of **100** at an offset-84 field.
- A read at late retained base plus 100 that supplies a destination base.
- A word store of the late address-like value at that destination plus 84.
- A word store of that destination base at twice the late address-like value, without an added offset.

F-000000000003 receives four represented arguments, in order: **0x72**, the late address-like value, the retained offset-20 word, and the word read from the final argument-producing base plus 116.

No operation-name or error-code interpretation of 0x72 is established. Ordinary return is conditional on this invocation returning.

## Side effects

Direct effects include byte, halfword, and word writes through computed addresses and fixed storage. Fixed sites include byte writes at addresses 1, 21, 33, 58, and 103, and four-byte writes at addresses 84 and 96.

Aliasing is unrestricted. Earlier writes can change later loaded data or address-producing values. Retained values and fresh reads are not interchangeable.

No allocation, release, retain operation, ownership transfer, or lifetime extension is directly established. Unknown dependencies may modify globals or manage memory; neither preservation nor release may be assumed.

No explicit error return, transactional guarantee, or cleanup path is visible. A fault or nonreturning dependency can leave earlier mutations in effect. No particular runtime fault has been observed.

## Dependencies

The following are specification-local opaque IDs, not resolved implementation identities.

| ID | Role |
|---|---|
| F-000000000001 | Initial linkage-derived invocation. |
| F-000000000002 | Family of remaining intermediate indirect invocation sites. |
| F-000000000003 | Final unresolved indirect invocation. |

The family designation does not assert a single shared target. These IDs establish neither distinct runtime functions nor target equivalence.

Dependency purity, global preservation, ownership, blocking, reentrancy, failure behavior, and secondary-result conventions remain unknown.

## Acceptance examples

These are conditional static examples, not executed tests.

- **Input forwarding:** with first input 3, the first invocation receives 3, the unchanged second word, and 192 in its displayed positions.

- **Wide extraction:** if a wide result’s high word is 0x80000000, logical extraction after shifting the wide value right by 34 yields 0x20000000.

- **Bounded component:** under 32-bit word arithmetic, low seven input bits of 0x7F yield component 508 and doubled component 1016.

- **Zero-extension:** if the reached product-base-offset-5 read observes 0xFE, its corresponding word store carries 0x000000FE.

- **Fixed write ordering:** if the retained reference is 7, the address-84 word store carries 14 under word arithmetic. It remains between the shifted computed-offset-20 write and the subsequent retained-reference writes.

- **Global alias:** if the separately loaded global overlaps address 96, the association base comes from the read before the fixed 0x20 store, not from a reread afterward.

- **Address-58 alias:** if the address-58 byte write overlaps the subsequent late-base-offset-20 word read, that read uses the post-write state. The retained fixed word still comes from the earlier address-169 read.

- **Fresh fixed bytes:** if an intervening computed write changes address 103 to 0xA5, a subsequent address-103 read supplies 0xA5 to its output-offset-9 store. The retained address-169 word is unaffected as a retained value.

- **No restoration assumption:** if the retained offset-20 word is 0x11223344 and the same base’s prior offset-84 contents were 0x55667788, the later retained-value write carries 0x11223344, absent an intervening fault.

- **Nonreturning transfer:** if F-000000000003 does not return, ordinary completion is not established and earlier effects are not contractually rolled back.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and intended consumer.
- Completeness of the explicit calling convention and implicit machine-state inputs.
- Concrete dependency identities, complete intermediate invocation trace, and dependency contracts.
- Exact repeated-association event cardinality.
- Endianness, alignment, valid extents, and address-space interpretation.
- Signed overflow, signed right shifts, and excessive shift counts.
- Object boundaries, alias restrictions, concurrency, and atomicity.
- Ownership and lifetime effects of dependencies.
- Final target identity and return behavior.
- Success, failure, and performance guarantees.

The meanings of fixed storage remain unknown; the explicitly described accesses and their ordering are not excluded on that basis.

## Evidence

Established claims derive from static inspection of the supplied representation: input forwarding, represented widths, numerical transformations, direct access sites, fixed-address mutations, repeated reads and writes, retained-value provenance, and final invocation arguments.

Comments, prior prose, and diagnostic annotations do not independently establish behavior. Machine-word wraparound and possible linked-state intent are identified as inference.

No implementation access, runtime execution, smoke run, or runtime tests were performed.
