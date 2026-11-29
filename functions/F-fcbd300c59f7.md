<!-- Trusted provenance: F-fcbd300c59f7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fcbd300c59f7

## Purpose

F-fcbd300c59f7 validates a target, level, rectangle, and format before delegating an update. A successful update of level zero can trigger sequential rebuilding of subsequent levels.

**Established static behavior:** conditional dependency calls, ordered reads of mutable global values and record fields, rectangle checks, level preparation, sample processing, destination stores, and error reporting.

**Inferred intent:** the records describe image levels, the delegated operation updates a rectangular region, and rebuilding generates mipmap-like levels. Format names, filtering mathematics, and transfer semantics are not established.

This contract describes the supplied static representation. Incomplete call interfaces and target-dependent arithmetic remain explicitly unresolved.

## Interface

The function has nine apparent arguments and no explicit return value. Success or failure is not returned directly.

| Position | Contract meaning | Width and interpretation |
|---|---|---|
| 1 | Object address | 32-bit address-bearing value |
| 2 | Target selector | 32-bit value; only `0xDE1` enters the update path |
| 3 | Selected level | Unsigned 32-bit value; initially restricted to 0–11 |
| 4 | Horizontal origin | 32-bit value checked as signed |
| 5 | Vertical origin | 32-bit value checked as signed |
| 6 | Transfer argument A | Opaque 32-bit value |
| 7 | Transfer argument B | Opaque 32-bit value |
| 8 | Rectangle width | Signed 32-bit value |
| 9 | Rectangle height | Signed 32-bit value |

The origins are used numerically, not dereferenced, despite their pointer-like representation in the supplied interface.

### Object and record layouts

| Object offset | Direct access | Meaning |
|---|---|---|
| `0xAE4` | 32-bit read | Transfer context |
| `0x90A` | One-byte read | Rebuild enablement; zero disables rebuilding |

A lookup dependency supplies a table base. Records have a 20-byte stride.

| Record offset | Direct access | Interpretation |
|---|---|---|
| `+0` | 32-bit read | Storage address |
| `+4` | 32-bit read, masked to its low eight bits | Width exponent |
| `+8` | 32-bit read, masked to its low eight bits | Height exponent |
| `+12` | Byte read during initial validation; 32-bit read narrowed during rebuilding | Signed eight-bit format value |
| `+13`–`+19` | No separately interpreted fields | Unspecified; rebuilding’s format-word read also touches `+13`–`+15` |

Dimensions are formed by shifting a 32-bit one left by the exponent. Exponents 0–30 yield positive powers of two; exponent 31 produces the high-bit pattern under the apparent 32-bit operation. Portable behavior for exponent 31 at the signed-expression boundary, and for counts of 32 or more, is **documented_only**.

### Mutable global inputs

Four opaque global values are read:

- A general-error value.
- A record/format-error value.
- An argument associated with category 5.
- An argument associated with category 4.

The error values and category arguments are 32-bit values in the supplied representation. They are not established constants. Each read supplies a snapshot at that point; dependencies may change what a later read observes.

### Preconditions and ownership

Every reached object field, record, and sample address must be valid for the corresponding access. The function supplies no general pointer, alignment, capacity, overlap, or lifetime validation.

No direct allocation, release, or ownership transfer is established. Dependencies’ allocation, replacement, retention, release, and global-state behavior are unknown. Preparation must not be assumed to preserve either existing storage or source records.

## Behavior

### Entry validation and error snapshots

An unsupported target causes F-375c8199e7c2 to receive the object and literal `0x500`, followed by return. No context or opaque-global read is visible on that path.

For target `0xDE1`, the significant order is:

1. Read the object’s transfer context at `0xAE4`.
2. Snapshot the general-error global.
3. Check whether the unsigned level is below 12.

An out-of-range level reports that general-error snapshot. No table lookup occurs.

For an accepted level, F-1411dcc31aed receives the object and target. The selected-record address is its result plus 20 times the level. The function then snapshots the record/format-error global before testing that calculated address for zero.

A zero selected-record address reports this snapshot. The lookup result itself is not separately checked: a zero table base with a nonzero level can produce a nonzero, invalid low address instead of this rejection.

For a nonzero selected-record address, the function rereads the general-error global before coordinate validation. Coordinate and bounds failures use this newer snapshot, not necessarily the entry snapshot.

### Rectangle validation

Both origins and both extents must be nonnegative under signed 32-bit interpretation. Failure reports the current general-error snapshot.

The width exponent is read and the horizontal endpoint is compared unsigned against the derived width. Only if that comparison succeeds is the vertical endpoint checked against the dimension derived from the height exponent.

Equality is accepted. Neither zero extent is independently rejected. Thus an origin at a dimension’s boundary is accepted when its corresponding extent is zero. No clamping or partial update is performed.

For nonnegative signed operands, the mathematical endpoint can reach `0xFFFFFFFE`. The visible comparison is unsigned; endpoints above `0x7FFFFFFF` must not simply be treated as negative and rejected. However, the endpoint expressions involve signed addition in the supplied representation. Faithful target behavior when that addition exceeds the signed range is **documented_only**, rather than a portable signed-arithmetic guarantee.

### Format validation

After both bounds checks pass, the function reads and saves the selected record’s signed format byte, then rereads the record/format-error global.

It reads the category-5 global argument for a call to F-3fd89e053ff6 with the saved format and category 5. A nonzero result permits transfer immediately.

Only if that result is zero does it read the category-4 global argument and call the same dependency with category 4. This later argument can reflect mutations caused by the first validation call.

If both calls return zero, the function reports the record/format-error snapshot taken before validation. It does not reread that error global after the validation calls. Either call may therefore change the global without changing the saved value reported by this failure path.

### Transfer and post-transfer read

For an accepted format, F-88c9f3519397 receives the saved signed format. After that call returns, transfer staging reads the selected record in this order:

1. Height exponent.
2. Width exponent.
3. Storage address.

Consequently, transfer staging need not use the dimensions previously used for bounds validation. Dependencies may have changed the record between those observations.

The staged information also includes the format-associated dependency result, saved format, origins, rectangle height, and a value of one. F-c9bded66abe7 explicitly receives the saved context, transfer arguments A and B, and rectangle width.

The complete effective transfer interface is **documented_only**. Nearby staging does not establish an expanded argument signature. The context is not reread before transfer, and the saved format is not replaced by a fresh record-format read.

Immediately after F-c9bded66abe7 returns, the function rereads the general-error global, regardless of the transfer result.

- Zero transfer result: report this post-transfer snapshot.
- Nonzero transfer result: treat the transfer as successful.

The post-transfer global read still occurs when success is followed by immediate return. It is not conditional on reporting an error.

### Rebuild decision and counts

After successful transfer:

- A nonzero selected level returns without reading the rebuild flag.
- Level zero reads the flag at object offset `0x90A`.
- A zero flag returns.
- A nonzero flag starts rebuilding.

The flag is therefore observed after the transfer dependency has run.

Rebuilding calls F-1411dcc31aed again. No explicit arguments appear for this invocation; its effective arguments are **documented_only**. Its result becomes the rebuild table base, without a visible null check.

The function derives level zero’s width and calls F-4e8f26adb996. After that call, it derives level zero’s height and calls the same dependency again. The first call can affect the later height observation. The two returned unsigned 32-bit values are retained as width and height counts.

Interpreting these values as logarithmic dimension counts is **inferred intent**, not an established dependency contract.

### Level progression and record snapshots

Destination levels begin at one; each uses the immediately preceding record as source.

| Destination range | Requested width | Requested height |
|---|---|---|
| Through the smaller count | Half source width | Half source height |
| Remaining levels when height count is larger | Source width | Half source height |
| Remaining levels when width count is larger | Half source width | Source height |

Halving uses an unsigned right shift of the derived 32-bit dimension.

Each step calls F-97c64eb78487 with the destination record, requested dimensions, and signed source format. No preparation result is checked. The order of evaluation among preparation arguments is not established.

After preparation, the function captures the destination width, then destination height, from its exponents. It then reads the source format for dispatch. Preparation can therefore affect both actual traversal dimensions and the selected format case. Requested dimensions are not checked against actual dimensions.

For implemented cases, storage addresses are captured before traversal:

| Phase | Formats | Storage-field read order |
|---|---|---|
| Both dimensions reduced | 0, 1 | Destination, then source |
| Both dimensions reduced | 2, 5, 6, 7 | Source, then destination |
| Height only reduced | 0, 1 | Source, then destination |
| Height only reduced | 2, 5, 6, 7 | Destination, then source |
| Width only reduced | 0, 1, 2, 5, 6, 7 | Source, then destination |

These addresses and loop dimensions are not reread during that step’s per-pixel dependency calls. Changes to record fields do not redirect an already-started traversal. Changes to the captured buffers’ contents can still affect later sample loads.

There is no visible rebuild limit of 11, table-capacity check, or rebuild-time bounds validation. Counts can cause accesses beyond the initially accepted level range. A count of `0xFFFFFFFF` can also prevent ordinary loop termination through unsigned counter wraparound.

### Sample traversal and addressing

Implemented cases traverse destination rows in increasing order, with increasing horizontal position within each row.

For destination coordinate \((x,y)\), captured destination width \(W\), and destination index \(yW+x\), the source element indices are:

| Phase | Source indices in processing order |
|---|---|
| Both dimensions reduced | \(4yW+2x\), \(4yW+2x+1\), \((4y+2)W+2x\), \((4y+2)W+2x+1\) |
| Height only reduced | \(2yW+x\), \((2y+1)W+x\) |
| Width only reduced | \(2yW+2x\), \(2yW+2x+1\) |

Element indices are multiplied by one or two bytes according to format. No independent row stride is used. These formulas depend on actual destination dimensions, not separately captured source dimensions.

Each output is constructed and stored before advancing to the next destination element. There is no full-image snapshot. Overlapping buffers or dependency writes can affect subsequent source reads.

Index multiplication, address addition, and record arithmetic use apparent 32-bit quantities without explicit overflow checks. The mathematical formulas describe nonwrapping cases; safe behavior for overflowing arithmetic or invalid resulting addresses is not established.

### Format-specific construction and output

Intermediate samples occupy four bytes, numbered by increasing memory address from 0 through 3. Channel meanings are unknown.

| Format | Source element | Construction or decoder | Destination |
|---|---|---|---|
| 0 | One byte | Normally sample in byte 3, other bytes `0xFF`; width-only exception below | Combined byte 3 |
| 1 | One byte | Normally sample in byte 0, other bytes `0xFF`; width-only exception below | Combined byte 0 |
| 2 | 16-bit value | F-f339059eb412 | Numeric 16-bit value: combined byte 0 in bits 0–7, byte 3 in bits 8–15 |
| 5 | 16-bit value | F-f8f71a41aea5 | 16-bit result of F-6b28779cd5df |
| 6 | 16-bit value | F-231b16b6ddfa | 16-bit result of F-65630a061053 |
| 7 | 16-bit value | F-76da787533d2 | 16-bit result of F-b2ea4f0ce539 |

For width-only reduction, the first format-0 sample is instead constructed as the numeric 32-bit value

\[
s \times 2^{24} + \texttt{0x00FFFFFF}.
\]

The first format-1 sample is constructed as

\[
\texttt{0xFFFFFF00} + s.
\]

Their in-memory layouts depend on target endianness. On little-endian storage they match the normal byte descriptions; that equivalence is not unconditional. The second sample still uses explicit byte assignments, and output selection remains byte 3 for format 0 and byte 0 for format 1.

Both-dimension reduction prepares four samples, then calls F-948d9970c429. The visible interface exposes an output pointer and only the first three input pointers. Delivery or use of the fourth prepared sample is **documented_only**; a four-input filter is inferred intent.

Single-dimension reduction prepares two samples and calls F-6791937fd22b with an output pointer and both input pointers.

For 16-bit formats, each sample load is followed by its decoding call before the next sample load and decode. Combining follows decoding, encoding follows combining where applicable, and the destination store follows encoding.

Formats 3 and 4, and other unmatched signed format values, perform no explicit pixel processing after preparation. They do not cause an error report here; later levels can still be prepared.

## Side effects

Direct effects include object, global, record, and sample reads; dependency calls; temporary sample writes; and one-byte or two-byte destination stores in implemented rebuild cases.

The initial rectangle update is delegated. The function does not directly assign the object context or rebuild flag.

Error paths call F-375c8199e7c2 once and return, assuming that dependency returns normally. No rollback is visible. Mutations performed before a reported failure are not undone.

Rebuilding has no checked failure result or explicit transactional boundary. Dependency mutation, buffer overlap, and live sample reads can influence output despite fixed traversal addresses and dimensions.

No thread-safety, synchronization, reentrancy, ownership, or global-preservation guarantee is established.

## Dependencies

| Opaque ID | Established call-site role |
|---|---|
| F-1411dcc31aed | Supplies table bases; second invocation’s arguments unresolved |
| F-375c8199e7c2 | Receives object and selected error snapshot or literal |
| F-3fd89e053ff6 | Tests format with category 5, then conditionally category 4 |
| F-88c9f3519397 | Produces a format-associated value before transfer staging |
| F-c9bded66abe7 | Delegated update; zero selects failure |
| F-4e8f26adb996 | Produces unsigned rebuild counts from dimensions |
| F-97c64eb78487 | Prepares each destination record |
| F-f339059eb412 | Decodes format 2 |
| F-f8f71a41aea5 | Decodes format 5 |
| F-231b16b6ddfa | Decodes format 6 |
| F-76da787533d2 | Decodes format 7 |
| F-948d9970c429 | Combines samples for both-dimension reduction; complete interface unresolved |
| F-6791937fd22b | Combines two samples for single-dimension reduction |
| F-6b28779cd5df | Encodes format 5 output |
| F-65630a061053 | Encodes format 6 output |
| F-b2ea4f0ce539 | Encodes format 7 output |

These roles do not establish complete callee behavior, purity, memory ownership, or preservation of globals and records.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

1. **Unsupported target:** Any selector other than `0xDE1` reports literal `0x500` without first reading the context or opaque globals.

2. **Out-of-range level:** Level 12 reads the context, snapshots the general-error global, and reports that snapshot without a lookup.

3. **Lookup mutation:** If the first lookup changes both error globals, a null selected-record rejection uses the post-lookup record/format snapshot. A negative-coordinate rejection instead uses the general-error reread made for a nonnull record.

4. **Empty boundary rectangle:** With dimensions 8 by 4, origin \((8,4)\), and extent \((0,0)\), bounds pass. Format validation and transfer still occur.

5. **Horizontal rejection:** With width 8, horizontal origin 7, and extent 2, horizontal bounds fail. The height-exponent read for vertical bounds is omitted.

6. **Category mutation:** If category-5 validation returns zero after changing the category-4 global, the second call receives the changed value. If both validations fail, error reporting still uses the earlier record/format-error snapshot.

7. **Post-transfer observation:** A successful level-2 transfer rereads the general-error global before returning, but does not read the rebuild flag. A failed transfer reports that post-transfer snapshot.

8. **Transfer-field mutation:** If F-88c9f3519397 changes the record, staging reads the changed height exponent, then width exponent, then storage address. Earlier bounds are not repeated.

9. **Fixed traversal snapshots:** If a per-pixel decoder changes destination record dimensions and storage, the current step continues with its captured dimensions and address. Mutations to the captured source buffer can affect later loads.

10. **Rectangular progression:** Given width count 3 and height count 1, rebuilding performs one both-dimension step followed by two width-only steps. This does not establish which dimensions produce those counts.

11. **Packed first sample:** For width-only format 0 with sample `0x12`, the first intermediate’s numeric value is `0x12FFFFFF`. Its address-order bytes are `FF FF FF 12` on little-endian storage and `12 FF FF FF` on big-endian storage.

12. **Output and unsupported cases:** Combined format-2 bytes 0=`0x34` and 3=`0xAB` produce numeric output `0xAB34`. A rebuild step dispatching format 3 performs preparation but no explicit pixel processing or error report.

## Uncertainties

The following remain **documented_only**:

- Complete transfer interface and meanings of transfer arguments A and B.
- Effective arguments of the second table lookup.
- Global addresses, numeric error values, and public error meanings.
- Category and format semantics.
- Exact rebuild-count computation.
- Fourth-sample delivery to F-948d9970c429.
- Combining, conversion, rounding, saturation, and channel mathematics.
- Allocation, replacement, retention, release, and dependency mutation behavior.
- Target endianness, alignment requirements, exceptional shifts, signed-overflow behavior, and overflowing address calculations.
- Validity under table exhaustion, buffer overlap, concurrency, or dependency invalidation of captured addresses.

Image-level and mipmap terminology is inferred intent. Arithmetic averaging and complete four-sample combination are not established.

## Evidence

The behavioral evidence is the supplied static function representation: its branches, ordered global reads, dependency call sites, operand widths, field accesses, record stride, sample-address expressions, and stores.

The supplied provenance envelope includes a snapshot digest. That provenance metadata is separate from behavioral evidence; it does not supply execution traces, dependency implementations, or runtime verification. The digest is not reproduced here.

No runtime tests have been performed. Complete calling conventions, dependency contracts, and behavior under invalid memory conditions remain unverified.
