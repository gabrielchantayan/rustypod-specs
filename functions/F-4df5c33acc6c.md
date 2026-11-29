<!-- Trusted provenance: F-4df5c33acc6c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4df5c33acc6c

## Purpose

F-4df5c33acc6c combines destination traversal, lookup-weighted interpolation of three byte channels, and continuations for stream decoding, outline construction, hints, arithmetic, transient storage, and subroutines.

**Inferred intent:** Rendering, operand-stack, and outline terminology describes apparent roles, not conformance to an external format.

**Established limitation:** The two declared inputs do not initialize all effective state. Direct selector transfers enter interpreter continuations with retained interpolation state, bypassing initialization normally performed by stream dispatch. Their concrete reads, calls, and assignments are part of this contract; address validity remains separate.

## Interface

### Inputs and results

The declared inputs are two unsigned 32-bit values. The result is byte-pointer-shaped.

Before any visible bounds check or dependency call, a 32-bit destination write stores the second input OR the first input logically shifted right by 24. The second input is not masked.

Results include:

- The direct result of F-21122d06e906.
- An existing result-bearing working value.
- Pointer-shaped error values 3, 7, 129, and 130.

Nonzero results need not be dereferenceable. No returned-buffer ownership is established.

Effective inputs additionally include destination and channel addresses, coordinates, bounds, strides, descriptors, lookup storage, operand and frame storage, stream bounds, callbacks, context storage, diagnostic references, and random state. Each executed access requires accessible storage; general validation is absent.

### Representation and address provenance

The visible representation uses eight-bit bytes, four-byte operand cells and address-shaped words, signed and unsigned 32-bit arithmetic, signed 16-bit callback counts, and signed 64-bit products. Wider-pointer compatibility is not established.

Three address-bearing values are distinct:

| Value | Established provenance |
|---|---|
| Builder base | Byte reversal of a later 32-bit destination read; used by builder dependencies and relative accesses |
| Context base | The first index slot used during boundary selection, at stack-relative offset 0x20 |
| Working frame pointer | Explicitly assigned 0xFF00 after the destination read, before selector dispatch; replaced only by subsequent frame transfers |

These assignments do not prove address validity.

### Observed layouts

Context-relative fields:

| Offset | Role |
|---|---|
| 0x60 | Apparent operand-region origin in a count calculation |
| 0x124 | Published operand top |
| 0x128 | Frame origin for displacement and base-frame comparisons |
| 0x2B4 | Published frame pointer |
| 0x2F8, 0x2FC | Width-like value and base width |
| 0x300 | One-byte pending-width flag |
| 0x304 | Signed hint count |
| 0x308, 0x30C | Transient-storage base and count |
| 0x310, 0x314 | Local/global subroutine counts |
| 0x318, 0x31C | Local/global biases |
| 0x320, 0x324 | Local/global boundary-table references |
| 0x330 | One-byte finalization argument |

Builder offset 0x50 receives a byte write. Offsets 0x0C, 0x14, and 0x58 supply four-byte fields. The address obtained at 0x14 supplies a signed 16-bit count at offset two.

Stack-relative slot 0x0C contains a callback-table-shaped word whose low byte is replaced. Slot 0x10 receives a byte before interpolation and a full word afterward; it later supplies random state. Slot 0x7C is independently read for those two writes.

Callback-table-shaped storage supplies a receiver at offset zero and four-byte callback references at offsets 8, 12, 16, 20, and 24. These observations are not verified structure definitions.

## Behavior

### Traversal, selection, and weight

After the initial destination write, the inner coordinate increases by 65,536 and the destination address advances by a signed byte stride. Exceeding the signed inner bound advances the other coordinate by 65,536. Equality remains eligible. Exceeding the other signed bound calls F-21122d06e906 with a descriptor and working storage, returning its result.

Boundary calculations multiply signed 32-bit quantities into signed 64-bit products and retain bits 16–47. A signed magnitude comparison against four selects stored or interpolated boundaries. Minimum-signed-value negation has no explicit protection.

A candidate start is rounded upward by adding 65,535, shifting arithmetically by 16, and rescaling by 65,536. Clipping follows; empty spans are skipped. Destination reconstruction combines a descriptor base, an integer-coordinate stride product, and a four-byte element offset. Overflow and address validity are unchecked.

At an eligible position, F-c5a3e2a1a1d4 receives working storage, a fixed data reference, and two arguments equal to four. Four signed boundary quantities are then written. Indices begin as 0, 1, 2, 3. Five signed comparisons can call F-6c06d90c8f0e on index-slot pairs, in order: first/second, third/fourth, first/third, second/fourth, second/third. Later comparisons use current indices; no resulting-index range check is visible.

**Conditional inference:** If that dependency exchanges the referenced indices and preserves relevant state, the network selects the greatest and second-greatest quantities.

For those selected quantities, the first reaching the exclusion threshold skips interpolation. Otherwise weight begins at a default value. A first quantity no greater than the lower threshold retains that default. Above the lower threshold:

- If the second quantity is below the lower threshold, the first is limited from below by the lower threshold, then from above by the default. Its signed arithmetic-right-shift-by-eight selects a lookup byte; that byte shifted left eight becomes the weight.
- Otherwise both quantities are limited in that order and their lookup bytes are multiplied.

The limiting order matters when the lower threshold exceeds the default. Lookup extent and valid signed offsets are unresolved.

### Interpolation and retained state

The function reads the current 32-bit destination word, assigns the working frame pointer 0xFF00, and byte-reverses the word into the builder base.

Before reading channels, it reads the low byte of slot 0x7C, writes that byte to slot 0x10, and replaces only the callback word’s low byte with it. The upper 24 callback bits remain unchanged. This is not a full seed initialization.

For offsets 1, 2, and 3, in order, it reads a first-source byte, reads a second-source byte, computes the weighted sum using the selected weight and default-minus-weight, and writes one output byte. The 32-bit result pattern undergoes signed arithmetic right shift by 16, followed by an unsigned comparison against 254. Results above 254 become 255; otherwise the low byte is stored. A negative shifted result therefore becomes 255. This loop does not write offset zero.

After the stores, it reads the selector, independently rereads slot 0x7C, and copies that full word to slot 0x10 before dispatch. Aliasing stores may change the second read without changing the earlier callback-byte replacement.

### Direct selector dispatch

These transfers are not ordinary decoded stem operations.

| Selector | Entry |
|---|---|
| 0, 4 | Boolean-OR continuation |
| 1, 5 | Stem continuation including its initial diagnostic-level check |
| 2, 6 | Stem diagnostic-selection continuation, bypassing that check |
| 3, 7 | Stem callback continuation, bypassing callback setup |
| 8–255 | No case; traversal resumes |

Selectors 0 and 4 treat two four-byte cells at the channel-output base as Boolean inputs, store zero or 65,536 at that base, advance the working top by one cell, and enter stream processing.

**Selectors 1 and 5:** The diagnostic-base working value still contains the selector. The initial signed 32-bit level read therefore uses address **0xA1 or 0xA5**, respectively. A value above three enables the diagnostic call. Diagnostic selection compares the retained second-source address with 0x13, 0x14, and 0x15 to choose horizontal-stem, vertical-stem, horizontal masked-stem, or vertical masked-stem diagnostics.

**Selectors 2 and 6:** These bypass the level read. The retained Boolean is false, so they select the **vertical masked-stem diagnostic** and call F-4457a9a44a68 unconditionally.

Both groups then enter optional callback handling. If the modified callback word is nonzero, callback setup uses that word as the table base, signed division by two of the retained first-source address as the count-shaped argument, and the channel-output base as the pointer argument. Orientation is true when the retained second-source address equals 0x13 or 0x15.

**Selectors 3 and 7:** These bypass callback-table initialization, the null check, and half-count calculation. They invoke the callback referenced at offset 12 through a table-shaped address equal to the **zero-extended final first-source channel byte**. The receiver comes from offset zero of that same address. The count-shaped argument is the **final clamped interpolation result**, and the pointer argument is the **channel-output base**. Orientation is true for selector 7; for selector 3, it is true exactly when the retained second-source address equals 0x15.

After any direct stem callback path, the shared continuation reads the context hint field and adds signed division by two of the retained first-source address, rounding toward zero. It then replaces the working operand top with the retained outer traversal coordinate and publishes that top before stream processing. The callback’s count-shaped argument on selectors 3 and 7 is therefore not the quantity added to the hint count.

These are established accesses and calls. Invalid table addresses, including zero, are not converted into a safe no-callback result on selectors 3 and 7.

### Stream decoding and operand publication

Stream processing publishes the working top at context offset 0x124 before checking exhaustion. A cursor at or beyond the end returns the existing result-bearing value, optionally after diagnostics.

| Leading byte | Decoded 32-bit pattern |
|---|---|
| 28 | Two following bytes, most-significant first, shifted left 16 |
| 32–246 | Leading byte minus 139, shifted left 16 |
| 247–250 | Following byte plus 108 plus 256 times displacement from 247, shifted left 16 |
| 251–254 | Negative analogous magnitude, shifted left 16 |
| 255 | Four following bytes, most-significant first, without further shift |

Missing continuation bytes return 3. The two-byte form retains its 16-bit pattern in the upper half.

Decoding and cursor advancement precede capacity checking. An apparent existing-cell count greater than 47 returns 130. Under the intended stack-base interpretation, 47 permits a push to 48 cells.

A successful push first publishes the incremented top, then captures the numeric diagnostic-base global, writes the operand cell, and reads the signed diagnostic level at captured-base offset 0xA0. Enabled diagnostics follow. An operand write that aliases the global reference does not redirect that captured-base check.

Other bytes below 32 select operators; byte 12 requires another opcode byte. Unsupported encodings return 3. Recognized but unimplemented operations return 7 after diagnostics.

Metadata is read separately for its initial requirement and high-bit test. A clear high bit makes the requirement the first read’s low nibble. A set high bit resets the working pointer to the apparent stack base and allows optional width extraction when count is positive and the pending-width flag is nonzero:

- Stems, masks, and two-axis movement test count parity.
- One-axis movement tests count bit 1.
- Termination recognizes counts one or five.

Consumption removes one count, adds the first operand’s signed integer portion to the base width, and advances the pointer one cell. The high-bit branch always clears the pending-width flag and makes the effective requirement zero. Insufficient operands return 129. Subsequent pointer subtraction does not establish conventional stack effects for every variable-argument path.

### Outline construction

Outline operations use the byte-reversed destination value as builder base. Movement calls F-e9d66d4e2d57, clears builder byte 0x50, applies relative deltas, and resets the working top.

Visible forms include paired lines with even counts of at least two; alternating-axis lines; six-delta curves; horizontal-only or vertical-only curves with optional initial orthogonal adjustment; alternating-axis curves with at least four operands and remainder zero or one modulo four; curve-then-line and line-then-curve forms with at least eight operands; and flex-like forms requesting six points.

Curve divisibility decisions partly depend on F-870c4fcf7295. Some flex forms restore an initial axis; another compares displacement magnitudes to choose a closing axis. Some point submissions omit an explicit point-kind argument; their classification is **documented_only**.

F-dced64911a74 performs checked preparation; F-25f41314de41 makes capacity-like requests. F-a8e5fa926d00 submits points; F-f6182496e0f3 performs checked endpoint submission.

Checked preparation, ordinary capacity, and endpoint failures return the existing result-bearing value. Alternating-curve capacity failure after a valid count instead reaches 129. Invalid operand counts also return 129. Preparation, capacity requests, and coordinate changes may precede rejection; no rollback is visible.

Paired-line, alternating-line, general-curve, and horizontal-only/vertical-only curve loops reread the published top after submissions. Local cursors advance independently, without repeating validation or capacity requests. Dependency mutations can shorten or extend processing. Mixed forms, alternating-axis curves, and flex forms instead use local or fixed iteration counts.

### Ordinary stems, masks, and termination

Ordinary decoded stems initialize callback state and calculate half the operand count. Their optional callback receives orientation, that pair count, and the operand pointer. The hint field is read after the callback and increased by the pair count. This description does not apply to direct selectors 3 and 7.

Masks may first submit additional vertical stems. Mask callbacks receive the current hint count and cursor before complete visible bounds checking; one also receives the signed 16-bit builder-associated count.

Every mask-loop condition rereads the signed hint count, adds seven, shifts arithmetically right three, and converts to unsigned for comparison with an unsigned index. A negative result can become a large limit. A diagnostic base captured before the loop and optional prefix diagnostic is retained; each iteration rereads its level and, when enabled, the current mask byte. Cursor advancement to or beyond the end returns 3. No preflight guarantees callback-visible or diagnostic-read bytes exist.

Termination’s initial level check reads the current global diagnostic base. Its final check uses the earlier operator-base capture, rereading offset 0xA0 after dependencies and callbacks.

With four remaining operands, termination saves the width-like field, calls F-fd2427b753bc, stores its result, and restores the saved width. Only three operand-derived arguments are explicit after the context argument.

Otherwise it calls F-e9d66d4e2d57, optionally invokes close and apply callbacks using builder fields, and calls F-3c4d89a1b06c with builder offset 0x0C. A nonzero close result returns 3.

### Arithmetic, storage, and subroutines

Addition, subtraction, negation, and absolute value operate on 32-bit patterns without saturation. Division and multiplication delegate. Boolean results are zero or 65,536; NOT is true only for raw zero. Conditional selection uses signed comparison.

Stack operations include drop, exchange, duplication-shaped writes, indexed selection, and rotation. Indexed selection clamps a signed integer index against an apparent remaining-count boundary. Rotation clamps its element count to at least one, rejects a range below the apparent base with 129, and repeats single-position rotations without visible modulo reduction.

Nonpositive signed square-root inputs become zero. Positive inputs repeatedly divide and average using 32-bit addition, an added one, and arithmetic right shift. Equality ends iteration; convergence and overflow safety are unresolved.

For nonnegative transient counts, indices zero through count minus one are accepted. Rejected reads produce zero; rejected writes do nothing. Indices use signed integer portions.

Random generation writes the full seed from slot 0x10, incrementing it first if its signed value exceeds 32,767. The seed is then updated through F-74efb2674226 using seed and 65,536-minus-seed. Zero is replaced by an unavailable constant.

Subroutine calls add a signed operand integer portion to a bias, then compare the resulting unsigned index with the applicable count. They use the working frame pointer, initially 0xFF00, not an initial load from context offset 0x2B4. After index and displacement checks, writes occupy frame-relative offsets 8, 12, 16, and 20; the new frame starts at offset 12. A nonzero start permits publication and frame replacement.

Invalid indices, null starts, and excessive displacement return 3, potentially after writes. Return reads the published frame, rejects a frame at or below the context-relative origin, and otherwise restores the preceding frame, cursor, and end. Frames are 12 bytes apart. Boundary ordering, body validity, and a general lower address bound are unchecked.

## Side effects

Observable effects include destination and channel accesses, callback-word byte replacement, distinct byte and word writes to slot 0x10, operand publication, diagnostic reads and calls, width and flag changes, hint updates, transient writes, frame writes, seed updates, and builder/callback operations.

Direct selectors additionally expose low-address diagnostic reads and unchecked byte-derived callback-table accesses. Errors may follow partial mutation.

No explicit allocation, release, ownership transfer, or retained-reference policy is established. F-3c4d89a1b06c is not proven to destroy its argument. Diagnostics and other dependencies are not assumed inert or state-preserving.

## Dependencies

| Opaque ID | Established call-site role |
|---|---|
| F-21122d06e906 | Traversal completion; result returned |
| F-c5a3e2a1a1d4 | Working-storage preparation |
| F-6c06d90c8f0e | Conditional index-pair calls |
| F-4457a9a44a68 | Diagnostics |
| F-b3a54d881220, F-9f634613286e | Diagnostic numeric conversion |
| F-e9d66d4e2d57 | Contour transition |
| F-dced64911a74 | Checked outline preparation |
| F-25f41314de41 | Capacity-like requests |
| F-a8e5fa926d00 | Point submission |
| F-f6182496e0f3 | Checked endpoint submission |
| F-870c4fcf7295 | Quotient/remainder-shaped arithmetic |
| F-fd2427b753bc | Four-operand termination |
| F-3c4d89a1b06c | Final builder-associated operation |
| F-73d099a86adb | Division-shaped arithmetic |
| F-74efb2674226 | Multiplication-shaped arithmetic and seed update |
| F-10e2de1bbd1a | Diagnostic target reference, not a direct call |

Indirect callbacks remain unidentified. No dependency contract establishes preservation, ownership, release, or retention.

## Acceptance examples

These are conditional static obligations, not execution results.

- **Initial write:** Inputs 0xAB000000 and 0x12345600 store 0x123456AB.
- **Builder/frame provenance:** A destination read of 0x44332211 gives builder base 0x11223344. The working frame pointer is independently assigned 0xFF00.
- **Separated state reads:** Initial slot 0x7C value 0x11223344 and callback word 0xAABBCCDD produce callback word 0xAABBCC44. If channel-store aliasing changes slot 0x7C to 0x55667788, the later full-word copy uses that value without repeating callback-byte replacement.
- **Direct diagnostic reads:** Selector 1 reads the signed level at 0xA1; selector 5 reads 0xA5. Accessible storage is a precondition, not an omitted behavior.
- **Unconditional diagnostic:** Selector 2 or 6 calls the vertical masked-stem diagnostic without first testing a level.
- **Direct callback:** With selector 7, final first-source byte 0x40, and final clamped result 200, the callback table base is 0x40, orientation is true, count-shaped argument is 200, and pointer argument is the channel-output base.
- **Distinct hint update:** If that retained first-source address is 0x1000, the shared hint increment is 2048, not 200. The working top then becomes the retained traversal coordinate.
- **Selector 3 orientation:** Retained second-source address 0x15 makes orientation true; 0x13 does not.
- **Fallthrough:** Selector 255 resumes traversal after channel stores and the full-word state copy.
- **Numeric decoding:** Byte 139 produces zero; 138 produces 0xFFFF0000. Byte 255 followed by 00, 01, 80, 00 produces 0x00018000. Missing continuation bytes return 3.
- **Captured identity:** Replacing a diagnostic global during an operand write or termination callback does not redirect a subsequent check through an already captured base.
- **Boundaries:** Under the intended stack interpretation, 48 existing cells reject another numeric push with 130. Coordinate equality remains eligible. Mask advancement exactly to stream end returns 3. Transient count four accepts index three and rejects four. Nonpositive square-root input becomes zero.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and effective entry-state initialization.
- Validity of destination-derived, index-derived, low-address, byte-derived, and 0xFF00-based accesses.
- Metadata contents, lookup extent, and permitted selection indices.
- Complete operand-pointer interpretation and conventional stack effects.
- Ordinary-dispatch reachability of every arithmetic continuation.
- Dependency/callback mutations, errors, ownership, and retention.
- Accessible ranges, aliasing restrictions, physical byte order, and unresolved overflow semantics.
- Positive square-root convergence and malformed-state termination.
- Flex point kinds where omitted, existing result meanings, and the random replacement constant.

These unknowns do not erase the established direct-selector diagnostic addresses, unconditional diagnostics, callback arguments, hint increment, or operand-top replacement.

## Evidence

The supplied static representation and opaque dependency mapping support this contract. Prior prose and reviewer feedback are not independent behavioral evidence.

Established observations include widths, offsets, independent reads, captured-base identities, comparisons, ordered writes and calls, continuation entry points, and returns. Semantic role names and intended-format interpretations are inferences.

No runtime tests, implementation execution, or external dependency inspection have been performed. Acceptance examples state conditional consequences of static evidence only.
