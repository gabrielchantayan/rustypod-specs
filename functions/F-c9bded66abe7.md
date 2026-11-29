<!-- Trusted provenance: F-c9bded66abe7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c9bded66abe7

## Purpose

F-c9bded66abe7 conditionally processes a rectangular region from object-backed source storage into caller-supplied destination storage. A source-format tag and a destination-format selector determine whether it performs per-element processing, delegates the region to a bulk dependency, or rejects the combination.

The established behavior includes object-field reads, no-op precedence, extent reduction, dispatch, dependency-call order, direct single-byte stores, cursor corrections, and normal return values. Exact pixel encodings and most dependency memory accesses are not established.

Image-region conversion is the inferred intent. That interpretation does not establish conventional clipping, color-component meanings, overlap safety, alignment policy, or dependency success reporting.

A result of 1 means an accepted no-op or normal completion of a supported path. It is not an independent guarantee of valid memory accesses or successful conversion.

## Interface

The represented interface has thirteen positional inputs and a 32-bit result.

| Position | Role | Represented width and interpretation |
|---|---|---|
| 1 | Source object address | 32-bit address-bearing value |
| 2 | Source horizontal origin | Unsigned 32-bit |
| 3 | Source vertical origin | Unsigned 32-bit |
| 4 | Requested width | Unsigned 32-bit |
| 5 | Requested height | Unsigned 32-bit |
| 6 | Destination base address | 32-bit address-bearing value |
| 7 | Destination width | Unsigned 32-bit |
| 8 | Destination height | Unsigned 32-bit |
| 9 | Destination horizontal origin | Unsigned 32-bit |
| 10 | Destination vertical origin | Unsigned 32-bit |
| 11 | Destination-format selector | 32-bit selector |
| 12 | Uninterpreted input | 32-bit; no explicit use is shown |
| 13 | Destination pitch-policy input | Represented as signed 32-bit; supplied to dependencies |

The source object has these observable fields:

| Byte offset | Read and interpretation |
|---|---|
| 0x64 | One-byte source-format tag |
| 0x68 | 32-bit source-storage address |
| 0x94 | 32-bit dimension word; only its low 16 bits determine source width |
| 0x98 | 32-bit dimension word; only its low 16 bits determine source height |

The dimension accesses are full 32-bit reads, not 16-bit reads. Their upper 16 bits do not contribute to the dimensions.

Normal returns are:

- **1:** an early no-op or normal completion of a supported processing path.
- **0:** an unsupported active format combination.

There is no separate result for invalid pointers, inadequate storage, arithmetic overflow, dependency failure, or partial output.

The caller must provide readable object fields even for zero-area requests. Active processing additionally requires accessible storage for the addresses actually used, plus any dependency-specific preconditions. The function does not validate capacities, pointer alignment, aliasing, or address ranges.

## Behavior

### Entry reads and no-op precedence

The first object accesses read the dimension word at offset 0x94, then the dimension word at offset 0x98. Their masked values are denoted **W** and **H**, respectively.

The function returns 1 without processing if any of the following unsigned comparisons holds:

- Source horizontal origin is at least W.
- Source vertical origin is at least H.
- Destination horizontal origin is at least destination width.
- Destination vertical origin is at least destination height.

If these bounds checks pass, a requested width or requested height of zero also returns 1.

These decisions precede the source-format read, source-storage-address read, and all explicit dependency calls. Unsupported formats therefore do not necessarily produce 0: an earlier no-op takes precedence.

A zero source or destination dimension necessarily causes an origin-bound no-op. A zero-area request does not bypass the initial dimension reads.

### Extents and preparation order

For an active request, the effective dimensions are:

- **Effective width:** the minimum of requested width, destination width, and W.
- **Effective height:** the minimum of requested height, destination height, and H.

Origins are not subtracted. In particular, the function does not reduce width to the space remaining after either horizontal origin, or height to the space remaining after either vertical origin.

A valid starting point therefore does not establish that the processed region stays within the logical source or destination dimensions. Both effective dimensions are nevertheless positive on active paths and are at most 65535.

The represented preparation order is:

1. Reduce width against destination width and W.
2. Reduce height against destination height.
3. Form the destination base plus twice the destination horizontal origin.
4. Read the source-format byte at offset 0x64.
5. Form the destination base plus the destination horizontal origin, then the destination base plus three times that origin.
6. Reduce height against H.
7. Prepare twice the destination width and enter format dispatch.

Thus only the twice-horizontal-origin destination expression is formed before the format-byte read. The one-times and three-times expressions are formed afterward. These arithmetic operations do not themselves access destination memory.

### Supported dispatch

| Source tag | Destination selectors | Processing path |
|---|---|---|
| 4 | 0–7 | Per-element |
| 5 | 1, 2, 5, 6, 7 | Per-element |
| 5 | 3, 4 | Shared bulk dependency |
| 6 | 0, 1, 2, 3, 5, 6 | Per-element |
| 6 | 4, 7 | Separate bulk dependencies |
| 7 | 0, 1, 2, 3, 5, 7 | Per-element |
| 7 | 4, 6 | Separate bulk dependencies |

All other source tags return 0 for active requests. Destination selectors outside 0–7 return 0 for supported source tags. Source tag 5 with selector 0 also returns 0.

Rejected paths do not explicitly read the source-storage-address field or invoke processing dependencies.

### Per-element setup

The nominal source element size is four bytes for tag 4 and two bytes for tags 5, 6, and 7.

The nominal destination element sizes used by per-element paths are:

| Destination selector | Bytes per element |
|---|---:|
| 0, 1 | 1 |
| 2, 5, 6, 7 | 2 |
| 3 | 3 |
| 4 | 4 |

Only source tag 4 uses selector 4 in a per-element path. The table does not establish bulk-dependency output layouts.

Each per-element path explicitly reads the source-storage address before making two calls to F-082b668da333:

1. Source call: W multiplied by nominal source element size, followed by that element size.
2. Destination call: destination width multiplied by nominal destination element size, followed by input 13.

The first result is used as the source row increment; the second is used as the destination row increment. The term “pitch” describes their use, not an established alignment algorithm.

The initial source cursor combines the captured source-storage address, source vertical origin multiplied by the source row increment, and source horizontal origin multiplied by nominal source element size.

The initial destination cursor combines the destination base address, destination vertical origin multiplied by the destination row increment, and destination horizontal origin multiplied by nominal destination element size.

Neither formula validates the resulting address.

### Per-element reads and writes

Rows are processed in order, with effective-width iterations per row and effective-height rows. Each iteration calls the source reader before performing its corresponding destination operation.

| Source tag | Reader |
|---|---|
| 4 | F-62a0fbabad54 |
| 5 | F-a0d7716b0f77 |
| 6 | F-8b2bcc916975 |
| 7 | F-ddc6aa175a60 |

Each reader receives addresses of a temporary output, local reader state, and the source cursor. It can modify those addressed objects. Its decoding, actual read footprint, and cursor movement are unknown.

Selectors 0 and 1 use direct single-byte stores:

| Destination selector | Source tags | Stored byte |
|---|---|---|
| 0 | 4, 6, 7 | Byte at offset three in the four-byte reader-output temporary |
| 1 | 4, 6, 7 | Low eight numeric bits of the reader-produced 32-bit value |
| 1 | 5 | Byte explicitly extracted at offset zero in the reader-output temporary |

For selector 1 with source tags 4, 6, and 7, the stored value is the numeric reduction to eight bits. This rule does not require an endianness assumption and must not be replaced by an unconditional memory-offset-zero rule.

Source tag 5 instead uses an explicit offset-zero byte extraction. Equating that extraction with the numeric low eight bits would require a separately established representation contract.

Selector 0’s offset-three byte likewise has no established color-component meaning or numeric-high-byte interpretation here.

After each direct store, the destination cursor advances by one byte.

Other per-element destination selectors invoke a writer after the reader:

| Destination selector | Writer |
|---|---|
| 2 | F-dd8e06b4d0b5 |
| 3 | F-e2db7eabd42d |
| 4 | F-94989df6c6d2 |
| 5 | F-65573ddce6ca |
| 6 | F-d212779ab59f |
| 7 | F-2db8dd7f4e5a |

Each writer receives addresses of local writer state, the destination cursor, and the reader-output temporary. No writer result is checked. Exact encoding, store width, and cursor advancement remain dependency behavior.

Local contexts persist across iterations and rows. Selected context words are initialized to zero before processing, but a complete context layout or initialization contract is not established.

### Row transitions

After every row, including the final row, the function applies cursor corrections corresponding to:

- Source row increment minus effective width multiplied by nominal source element size.
- Destination row increment minus effective width multiplied by nominal destination element size.

These corrections operate on cursors as left by the preceding reader and writer calls. For the source-tag-5 writer paths, the source correction is prepared before the loop and reused.

A conventional next-row position is conditional on dependencies advancing their cursors by the expected amount. This advancement is not established merely by the nominal sizes.

For direct-store destinations, the one-byte advancement per element is explicit. Source advancement still depends on the reader. For writer destinations, both source and destination advancement depend on their respective dependencies.

After the selected loop completes normally, the function returns 1.

### Bulk paths

| Source tag | Destination selector | Dependency |
|---|---|---|
| 5 | 3 or 4 | F-97743e35a521 |
| 6 | 4 | F-dc9e9ffc7266 |
| 6 | 7 | F-5bbebe570c33 |
| 7 | 4 | F-01d5ec758062 |
| 7 | 6 | F-26417011e1c9 |

These paths do not execute this function’s per-element loops or its two pitch calls.

Each selected bulk path reads the source-storage-address field and calls its bulk dependency once. The visible leading arguments convey, in order:

1. Source-storage address.
2. W and H.
3. Source horizontal and vertical origins.
4. Effective width and height.
5. Destination base address.
6. Destination width.

Additional preparation includes destination height, destination origins, input 13, a nominal two-byte source step, zeroed state words, and pointers into local context storage. The complete callable interface and context boundaries are **documented_only**.

Source tag 5 with selector 3 or 4 reaches the same dependency through the same visible setup. No distinguishing selector argument is visibly forwarded. Separate three-byte and four-byte output guarantees cannot be established for those two cases.

After a bulk call returns normally, the function returns 1 without examining its result.

## Side effects

### Memory and ordering

The function explicitly reads source dimensions before deciding whether to do nothing. Active requests then read the source-format byte. Only supported processing paths explicitly read the source-storage-address field.

Per-element paths read that address before the source and destination pitch calls. Each element then invokes its reader before its direct store or writer.

The source-storage-address field is not explicitly reloaded for each element. Dimensions and the dispatch decision also use previously captured values. These facts do not imply that dependencies preserve the object, globals, or local state supplied by address.

The function contains no explicit writes to source object fields or source storage. Source immutability is nevertheless not guaranteed: destination storage may alias source memory or object fields, and dependencies have unknown effects.

There is no established overlap-safe contract, whole-region staging, or rollback. Earlier destination writes may affect later source reads when storage overlaps.

### Ownership and failures

No explicit allocation, deallocation, ownership transfer, or retained handle is shown.

Dependencies receive memory addresses and addresses of local contexts. Their allocation, release, pointer-retention, and global-state behavior are unknown. Passing an address does not establish either ownership transfer or preservation.

No dependency failure result is checked. A fault, nonlocal exit, or other interruption may occur after partial effects. No recovery or rollback path is shown.

### Widths and arithmetic

Dimensions, origins, extent comparisons, and loop counters are represented as unsigned 32-bit quantities. Masking limits source dimensions, and therefore effective dimensions, to 0–65535.

Source width multiplied by its nominal element size is at most 262140. Destination width has no corresponding 16-bit restriction; its multiplication by two, three, or four can exceed the 32-bit range.

Address calculations also include origin multiplications, vertical-origin-by-pitch products, additions, and row corrections. No explicit overflow checks or wider intermediates are shown.

The representation mixes signed address-bearing values with unsigned arithmetic. An authoritative execution model would be needed to settle every overflow interpretation. This contract does not promise safe wrapping or portable signed-overflow behavior. Valid-access preconditions include avoiding invalid address calculations.

## Dependencies

All dependency identifiers are opaque dispatch identities.

- **F-082b668da333:** Produces values used as row increments. Alignment policy, accepted pitch-policy inputs, and failure behavior are unknown.
- **F-62a0fbabad54, F-a0d7716b0f77, F-8b2bcc916975, F-ddc6aa175a60:** Source readers. Decoding, output initialization, read footprints, and cursor movement are unknown.
- **F-dd8e06b4d0b5, F-e2db7eabd42d, F-94989df6c6d2, F-65573ddce6ca, F-d212779ab59f, F-2db8dd7f4e5a:** Destination writers. Encodings, write footprints, and cursor movement are unknown.
- **F-97743e35a521, F-dc9e9ffc7266, F-5bbebe570c33, F-01d5ec758062, F-26417011e1c9:** Bulk processors with incompletely established interfaces.

No dependency is assumed to preserve globals, avoid aliasing effects, retain or release memory, or leave supplied contexts unchanged.

## Acceptance examples

These are conditional static acceptance examples, not executed tests. Active-processing examples assume valid accesses and normally returning dependencies.

1. **Origin at the source boundary.**  
   With W = 20 and source horizontal origin = 20, the result is 1 after both dimension reads. No source-format read, source-storage-address read, or explicit dependency call occurs.

2. **Zero-area precedence.**  
   With all origins valid and requested height = 0, the result is 1 even if the unread source-format tag is unsupported.

3. **Full-word dimension access with masking.**  
   A width word of 0xABCD0010 supplies W = 16. Source horizontal origin 16 triggers a no-op; the upper half does not increase W.

4. **Unsupported active conversion.**  
   With valid origins and positive requested dimensions, source tag 5 and selector 0 return 0 without reading the source-storage-address field or calling a conversion dependency.

5. **Whole-dimension reduction.**  
   With W = 10, destination width = 12, requested width = 8, source horizontal origin = 9, and destination horizontal origin = 11, effective width remains 8. It is not clipped to 1. Logical bounds alone do not establish storage safety.

6. **Numeric selector-1 extraction.**  
   For source tag 4, selector 1, and an effective region of 2 × 1, F-62a0fbabad54 is called twice. If the returned numeric values are 0x123456AB and 0xFEDCBA07, the direct stores are 0xAB and 0x07 at consecutive destination addresses. Each store occurs before the next reader call. The same low-eight-bit rule applies to tags 6 and 7 with their respective readers.

7. **Source-tag-5 selector-1 extraction.**  
   If F-a0d7716b0f77 produces a temporary whose byte at offset zero is 0x42, the direct store is 0x42. No endianness-independent claim about that temporary’s numeric low bits is required.

8. **Reader/writer alternation.**  
   For source tag 7, selector 5, and an effective region of 2 × 2, processing performs four F-ddc6aa175a60 calls alternating with four F-65573ddce6ca calls, reader first. Output bytes remain dependency-defined.

9. **Bulk selection.**  
   An active tag-6, selector-7 request calls F-5bbebe570c33 once with the reduced dimensions and prepared context. Normal return from that call leads to result 1.

10. **Shared bulk dispatch.**  
    Active tag-5 requests differing only between selectors 3 and 4 select F-97743e35a521 through the same visible preparation. Acceptance requires this dispatch equivalence, not an invented distinction between output layouts.

## Uncertainties

The following remain **documented_only**:

- Exact source and destination component encodings.
- Numeric interpretation of explicit offset-three and offset-zero byte extractions.
- Pitch computation, permitted pitch-policy values, and dependency errors.
- Reader and writer footprints, cursor advancement, and output initialization.
- Complete local-context layouts and initialization requirements.
- Complete bulk calling conventions and additional context arguments.
- Any ABI role for input 12 beyond its absent explicit use.
- Dependency effects on globals, ownership, release, and pointer retention.
- Overflow semantics where represented signed and unsigned calculations mix.
- Concurrency, reentrancy, and overlap guarantees.

These uncertainties do not weaken the established numeric selector-1 rule for source tags 4, 6, and 7: those paths store the low eight numeric bits.

Image conversion, alignment intent, and nominal-size cursor advancement are inferences, not established dependency contracts.

## Evidence

The evidence is the supplied static representation: explicit field accesses and widths, masks, unsigned comparisons, extent reductions, arithmetic/read ordering, dispatch cases, dependency calls, byte conversions and extractions, cursor corrections, and constant returns.

The representation includes a type-propagation warning. Recovered pointer types, context boundaries, and bulk interfaces therefore provide weaker evidence than explicit branches and direct stores.

The prior draft and reviewer feedback are not independent behavioral evidence. The numeric-versus-offset extraction distinction and preparation order described here are supported by the supplied operations themselves.

No dependency implementation, runtime trace, or execution result was available. No runtime tests have been performed.
