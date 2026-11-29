<!-- Trusted provenance: F-ffaf8af0cd9b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ffaf8af0cd9b

## Purpose

F-ffaf8af0cd9b has an outer structure consistent with preparing an antialiased, finite-width line on a 32-bit image surface. It selects a traversal axis, orders and translates endpoints, establishes clipping and candidate bounds, evaluates coverage, reads destination pixels, and prepares blended bytes.

**Successful line rendering is not established.** Pixel-format dispatch transfers into a discontinuous operand-stack and outline-processing region rather than an identifiable destination-pixel store. Rendering quantities are then reused as pointers and processing state.

This contract distinguishes:

- **Established static evidence:** accesses, arithmetic, calls, control transfers, and returns visible in the supplied representation.
- **Inferred intent:** line rasterization, rectangle translation, antialiasing, and surface-update notification.
- **documented_only unknowns:** dependency semantics, incomplete calling conventions, and valid state interpretations for discontinuous paths.

Neither a safe renderer nor a coherent interpreter is established end to end.

## Interface

### Arguments and result

The displayed interface has nine arguments and a 32-bit result.

| Position | Width | Supported interpretation |
|---|---:|---|
| 1 | 32-bit address | Surface-like descriptor, dereferenced without a null check. |
| 2–5 | 32 bits each | Two coordinate pairs; signed 16.16 interpretation is inferred. |
| 6 | 32 bits | Signed width-like quantity, clamped below at zero in working state. |
| 7 | 32 bits | Color-like value supplied to F-0c2e570de7fe. |
| 8 | 32 bits | Argument storage whose address is supplied to F-4e9bdab369e8; its first byte later controls dispatch. |
| 9 | 32-bit address or zero | Optional address of four consecutive 32-bit clipping components. |

The coordinate and width mapping follows saved argument storage and subsequent accesses. The physical ABI and original parameter meanings remain documented_only.

The result is not uniformly a status code. Visible returns include a descriptor value, zero, a computed geometric bound, processing-state values, fixed numeric errors, and a dependency result.

### Descriptor layout

| Byte offset | Width | Observed use |
|---|---:|---|
| 0 | 32 bits | Pixel-buffer address; tested at entry and reloaded for span addressing. |
| 4 | 32 bits | Stride-like value; saved at entry and separately reloaded for span addressing. |
| 8 | 32 bits | Initial format gate and later input to F-4e9bdab369e8. |
| 16 | 16 bits | Input to F-0c2e570de7fe. |
| 20 | 32 bits | Vertical translation and first default clipping component. |
| 24 | 32 bits | Horizontal translation and second default clipping component. |
| 28 | 32 bits | Third default clipping component. |
| 32 | 32 bits | Fourth default clipping component. |

Later comparisons support interpreting clipping components as top, left, bottom, and right. No external rectangle contract is available.

All applicable descriptor, rectangle, pixel, and global accesses require readable storage. A nonzero buffer address does not establish adequate allocation, alignment, or valid computed addresses.

### Numeric model

One fixed-point pixel unit is 65,536. Relevant products use signed 64-bit intermediates and retain product bits 16–47 as a 32-bit result. This discards fractional bits and higher result bits; it does not saturate.

Arithmetic right shifts preserve the sign interpretation shown in the representation. Ordinary coordinate arithmetic, squared-distance accumulation, address arithmetic, and many state values remain 32-bit operations. Unbounded mathematical arithmetic must not replace them.

## Behavior

### Entry gates

The first descriptor access reads and saves the 32-bit stride at offset 4. After local constant initialization, the routine reads offset 8.

- If the format value is not 32, that exact value is returned. No subsequent buffer test, rectangle processing, or rendering dependency call is shown.
- If the format is 32, offset 0 is tested. A zero buffer address returns zero before width processing, endpoint processing, clipping, and color calls.

A null descriptor is not handled. The initial stride read occurs even on either early-return path.

### Width arithmetic: coverage and bounds are different

After the entry gates, the signed width-like input is replaced by zero if negative.

Two distinct quantities are derived from this clamped width:

1. **Saved coverage subtraction.** Before endpoint-ordering calls and geometry-helper calls, the clamped width is multiplied by 32,768 using a signed 64-bit intermediate. Product bits 16–47 form a signed 32-bit value, which is then arithmetically shifted right once. The resulting saved value is subtracted from **each of the four coverage constraints** in either traversal branch.
2. **Bound-expansion input.** Candidate-bound calculations instead use the clamped width arithmetically shifted right once, then add 131,072. This quantity participates in a fixed-point product with geometry-derived values.

For a nonnegative signed 32-bit width, the saved coverage subtraction equals the integer floor of one quarter of the raw width. The bound-expansion input equals the integer floor of half the raw width, plus two fixed-point pixels.

These explicit operations are established independently of unknown geometry-helper contracts. They must not be conflated into a single half-width value.

### Axis selection, endpoint ordering, and translation

Absolute horizontal and vertical differences select traversal direction. Equal magnitudes select horizontal-major traversal.

Endpoints are ordered by increasing major-axis coordinate. Reversal invokes F-6c06d90c8f0e twice, once for each coordinate component. Exchange is inferred from use, not verified from its body. Differences are recomputed afterward.

Translation reads descriptor offsets in this order:

1. Horizontal translation for the first endpoint.
2. Vertical translation for the first endpoint.
3. Horizontal translation again for the second endpoint.
4. Vertical translation again for the second endpoint.

Each translation is scaled by 65,536 before addition. Thus, the two endpoints do not necessarily use one descriptor snapshot.

### Clipping and color preparation

When argument 9 is zero, the displayed read sequence obtains descriptor offsets 24, 28, and 32, then offset 20, and assembles the working four-component rectangle.

When argument 9 is nonzero, the displayed sequence reads its second, third, and fourth words, then its first word. The components are copied to working storage. F-d156b0b83eb3 receives that working rectangle and descriptor translation values. The relative evaluation order of those translation arguments is not established.

The resulting rectangle components are scaled by 65,536. Upper clipping limits are reduced by one pixel when limiting candidate pixel origins. There is no explicit rectangle normalization or general overflow validation.

Next:

- F-0c2e570de7fe receives argument 7 and the descriptor’s 16-bit offset-16 field.
- Its 32-bit result becomes working source-color storage.
- F-4e9bdab369e8 receives a **new read** of descriptor offset 8, the working-color address, the argument-8 storage address, and one.

The format supplied to the latter call can therefore differ from the value that passed the entry gate. No second format gate is shown.

These calls precede the major-axis zero-difference check. Identical endpoints consequently do not bypass clipping and color preparation.

### Geometry and candidate bounds

The selected branch returns zero when its major-axis difference equals the initialized zero boundary.

Otherwise, F-b6d5b325ab94, F-829ee7540d02, and F-293d7334961b participate in slope-like, reciprocal-like, and normalization-like calculations. Some displayed calls omit arguments apparently supplied through other machine state; exact helper contracts remain documented_only.

Each squared coordinate difference is a fixed-point product. Their accumulated sum is supplied to F-293d7334961b as a 32-bit quantity, not an unbounded sum of squares.

Candidate extents use the distinct bound-expansion input described above. Lower bounds are rounded upward using addition of 65,535 followed by arithmetic shifting; upper bounds are rounded downward. Results are clipped to allowable pixel origins. Additional geometry-derived limits restrict individual inner spans.

Strictly inverted overall intervals return a computed bound before the region callback. Equality is accepted; a single-origin interval is not rejected merely for having equal endpoints.

For surviving bounds, F-796b82d1c424 receives the descriptor and a four-word integer rectangle ordered consistently with top, left, bottom, and right. “Begin update” is inferred intent only.

### Traversal and observable descriptor reloads

Horizontal-major traversal visits columns in its outer loop and rows within each column. Vertical-major traversal visits rows in its outer loop and columns within each row. Coordinate steps are 65,536, with inclusive comparisons against the selected upper bounds.

For **each nonempty inner span**, its initial destination address uses newly read descriptor fields:

**current buffer address + integer row × current stride + integer column × 4**

These reads occur after preceding dependencies, including F-796b82d1c424. The entry buffer check does not freeze the buffer address or revalidate later values. The relative order of the buffer and stride reads within this address expression is unresolved.

Address advancement then differs by branch:

- **Horizontal-major:** successive destination addresses add the stride saved at entry.
- **Vertical-major:** successive destination addresses add four bytes.

Neither branch reloads the buffer and stride for every pixel within an already initialized span. A dependency mutation during a span can affect a later span’s initial address without changing that span’s established base. In horizontal-major traversal, a newly loaded stride can determine the span’s starting address while the older, entry-saved stride determines its subsequent row increments.

No synchronization or immutable descriptor snapshot is established.

### Per-candidate initialization and coverage

Every candidate reads a global data-reference value before calling F-c5a3e2a1a1d4. That dependency receives local four-word storage, the loaded reference, and two size values of four. This initialization occurs even for candidates subsequently excluded by coverage.

The routine computes four signed constraints. In both traversal branches, every constraint subtracts the saved coverage-width quantity. Calls to F-6c06d90c8f0e rank constraint indices.

Conditional on exchange behavior and preservation of the relevant working values, the largest and second-largest constraints select coverage:

| Condition | Observable preparation |
|---|---|
| Largest at least 65,536 | Skip the displayed destination read and blend preparation. |
| Largest at most zero | Weight is 65,535; no coverage-table lookup. |
| Largest between zero and 65,536; second-largest below zero | Clamp largest to 0–65,535, shift right by eight, read one table byte, multiply it by 256. |
| Remaining partial-coverage case | Clamp both selected constraints, obtain their shifted indices, read two table bytes, and multiply the byte values. |

Partial coverage reads a global lookup-table base at the lookup expressions, then selected bytes from the referenced storage. Clamped indices range from 0 through 255; byte values range from 0 through 255. Two-byte multiplication therefore produces at most 65,025.

Table values are not established as an immutable antialiasing curve. No base is cached for the entire traversal, and no global-preservation contract is known for preceding calls. The relative evaluation order of the two operands in the two-lookup expression is unresolved.

### Destination read, byte preparation, and dispatch

A candidate passing coverage reads one 32-bit destination word and constructs a byte-reversed representation.

The prepared four-byte result has:

- Byte zero copied directly from byte zero of working source-color storage.
- Bytes one through three formed from source and reversed-destination bytes, the coverage weight, and its complement relative to 65,535.
- Each channel sum shifted right by 16.
- An unsigned shifted result greater than 254 replaced by 255.

This is not a proven conventional alpha-compositing contract. In particular, byte zero is copied rather than coverage-blended.

The first byte of argument-8 storage then controls dispatch. Values 0–7 are paired, but their destinations enter operand-stack, hint, or outline-processing logic. The vertical-major destinations differ from the horizontal-major destinations.

**No ordinary store of the prepared pixel to the destination buffer is established.** Values outside 0–7 have no displayed case body and can proceed to the traversal increment.

If traversal reaches normal completion, F-21122d06e906 receives the descriptor and working rectangle; its result is returned. Earlier exits do not show that completion call.

## Side effects

Established outer-region effects include descriptor reads, optional rectangle reads, global-reference and lookup reads, destination-pixel reads, working-storage writes, and dependency calls.

The optional rectangle is copied before its working representation is supplied to a dependency. No direct write to the caller’s rectangle is shown. This does not prohibit indirect mutation through aliasing or unknown callees.

No allocation, release, or ownership transfer is directly established in the coherent outer region. Dependency ownership, global preservation, descriptor preservation, and nonlocal exits are unknown.

### Global-state dependencies

The supplied representation also exposes these global reads:

| Global role | Read behavior |
|---|---|
| Per-candidate initialization reference | Read before each F-c5a3e2a1a1d4 call. |
| Coverage-table base and bytes | Read only in partial-coverage branches, after initialization and ranking calls, before the destination read. |
| Two diagnostic-control references | Repeatedly loaded in the discontinuous region; signed 32-bit levels are read at offset 160 from referenced objects. Some paths retain a reference across calls and later read its level again. |
| Opcode-metadata table reference and bytes | Read after opcode identification, before operand-count handling; the displayed metadata byte is accessed separately for its value and high-bit test. |
| Fallback arithmetic-state word | Read when a pseudo-random-like arithmetic operation produces zero state. |

Diagnostic levels greater than three commonly enable F-4457a9a44a68. They are not the only cause of diagnostic calls: unsupported-operation reporting and some subroutine-error reporting call it unconditionally.

Neither diagnostic controls nor metadata are established as immutable. Separate accesses cannot be merged into one snapshot without additional evidence. A complete valid execution-state model and total read order for the discontinuous region remain documented_only.

That region also displays writes to stack pointers, width state, outline flags, hint counts, transient storage, subroutine frames, and callback-managed objects. It invokes indirect callbacks and F-3c4d89a1b06c. These effects prevent a claim that the routine only touches image pixels.

No rollback, atomicity, or cleanup-on-every-exit guarantee is established.

## Dependencies

Roles below describe visible use, not verified implementations.

| Dependency | Visible use |
|---|---|
| F-6c06d90c8f0e | Address-pair operations during endpoint ordering and constraint ranking; exchange inferred. |
| F-d156b0b83eb3 | Working rectangle and translation components. |
| F-0c2e570de7fe | Color-like input and 16-bit descriptor field. |
| F-4e9bdab369e8 | Working-color and dispatch-storage addresses. |
| F-b6d5b325ab94 | Geometry operations with incomplete argument information. |
| F-829ee7540d02 | Reciprocal-like geometry operations. |
| F-293d7334961b | Fixed-point squared-difference accumulation. |
| F-796b82d1c424 | Descriptor and candidate integer rectangle before traversal. |
| F-c5a3e2a1a1d4 | Per-candidate initialization using a loaded global reference. |
| F-21122d06e906 | Normal completion; result forwarded. |

The discontinuous region additionally uses:

- F-4457a9a44a68 for diagnostics, sometimes unconditionally.
- F-870c4fcf7295 for quotient/remainder-like results.
- F-73d099a86adb and F-74efb2674226 for arithmetic.
- F-b3a54d881220 and F-9f634613286e for diagnostic numeric conversion.
- F-e9d66d4e2d57, F-dced64911a74, F-25f41314de41, F-a8e5fa926d00, and F-f6182496e0f3 for outline-related processing.
- F-fd2427b753bc for a composite-like operation.
- F-3c4d89a1b06c on a completion path.
- F-10e2de1bbd1a as an address supplied to diagnostics.

No dependency is assumed to preserve globals, preserve reachable objects, or own or release supplied memory.

## Acceptance examples

These are conditional static criteria, not executed tests. Geometry examples assume valid accesses, representable arithmetic, and dependency behavior consistent with the stated conditions.

1. **Rejected format:** offset 8 contains 24. Return 24 after the initial offset-4 read, without color conversion.

2. **Absent buffer:** format is 32 and the entry buffer value is zero. Return zero without reading the optional rectangle.

3. **Identical endpoints:** after applicable ordering, the selected difference is zero. Return zero after clipping and color preparation, without candidate traversal.

4. **Major-axis tie:** equal representable horizontal and vertical magnitudes select horizontal-major traversal.

5. **Negative width:** width −1 supplies zero to both width derivations. This does not establish invisible output.

6. **One-pixel raw width:** width 65,536 produces coverage subtraction 16,384 and bound-expansion input 163,840. Each coverage constraint subtracts 16,384, not 32,768.

7. **Small raw width:** width 3 produces coverage subtraction zero and bound-expansion input 131,073. The two derivations are observably distinct even before helper semantics are known.

8. **Descriptor mutation before traversal:** entry stride is 100; the region callback changes stride to 200 and buffer to a new valid address. A subsequent span starts using the new buffer and stride 200. Horizontal-major row increments still use 100; vertical-major column increments use four.

9. **Mutation during a span:** a per-candidate dependency changes the descriptor buffer. Remaining addresses in that span retain their established base; a later span reloads the descriptor.

10. **Coverage exclusion:** largest constraint is 65,536. Per-candidate initialization has already occurred, but the displayed destination read and blend preparation are skipped.

11. **Full weight:** largest constraint is zero. Weight is 65,535 without reading the coverage-table base or bytes.

12. **Single lookup:** largest constraint is 256 and second-largest is −1. Index one selects a byte from the then-loaded table base; weight is that byte multiplied by 256.

13. **Changing global reference:** successive candidates encounter different initialization-reference values. Each F-c5a3e2a1a1d4 call receives its candidate’s loaded value, not a function-entry snapshot.

14. **Normal completion:** if F-21122d06e906 is reached and returns 37, this routine returns 37. This alone does not prove pixel mutation.

## Uncertainties

The following remain **documented_only**:

- Physical ABI, hidden arguments, and exact geometry-helper mathematics.
- A valid final destination-pixel store and intended packed-channel formats.
- Whether discontinuous transfers represent genuine execution or defects in the supplied representation.
- Valid pointer, stack, outline, and callback state at those destinations.
- Complete discontinuous-region semantics and total global-read ordering.
- Global data contents, metadata contents, lookup-table validity, and mutation rules.
- Overflow behavior sufficient to guarantee valid bounds, addresses, and loop termination.
- Negative-stride support, alignment, aliasing, concurrency, and reentrancy.
- Ownership, allocation, release, and nonlocal-exit behavior of dependencies.

Visible discontinuous-region returns include 3 for invalid processing, 7 for unsupported operations, 129 for operand shortages, and 130 for stack overflow. They are not established as ordinary renderer errors.

Minimum signed integers, overflowing coordinate differences, and other extreme values have no established safe contract. Unknown helper semantics do not obscure the explicit width arithmetic, descriptor reloads, or global accesses documented above.

## Evidence

This contract is based only on the supplied static representation and opaque dependency mapping. No dependency bodies, implementation access, runtime traces, or external ABI definitions were available.

Static evidence establishes entry-read order, gates, the two width derivations, endpoint and clipping accesses, call ordering, saved-versus-reloaded stride behavior, candidate initialization, partial-coverage global reads, destination reads, byte preparation, discontinuous dispatch, and visible returns.

Rasterization, antialiasing, rectangle semantics, and update notifications are inferred intent. Successful pixel writes, memory safety, dependency ownership, and coherent execution through discontinuous paths remain unestablished.

No runtime tests have been performed.
