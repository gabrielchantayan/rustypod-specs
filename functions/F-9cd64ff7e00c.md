<!-- Trusted provenance: F-9cd64ff7e00c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9cd64ff7e00c

## Purpose

F-9cd64ff7e00c performs a stateful, table-driven transformation over successive data positions. Its visible behavior includes four-word state mixing, byte substitution and permutation, conditional auxiliary-data preparation, and position-dependent output translation.

The evidence supports an inferred block-processing purpose: several regions have 16-byte spacing, state operations use four 32-bit lanes, and table addresses include position-dependent strides. It does not establish a named cipher, protocol, operating mode, or public API.

Two distinct dataflow roles are essential:

- **Substitution/output buffer:** receives the final sixteen substitution stores and supplies bytes to output translation. Its base is an evolving address held in incoming execution state.
- **Next-position preparation region:** receives input translation results, is modified by auxiliary or saved-state combination, and supplies words for current-state initialization. Its address is frame-relative, beginning at byte offset `0x14`.

These address expressions are distinct. Their storage is not proven disjoint.

“Established” below means supported by the supplied static representation. “Inferred” identifies interpretation rather than an API guarantee. **documented_only** marks unresolved behavior. No runtime tests have been performed.

## Interface

### Explicit inputs and return

The visible interface represents four explicit 32-bit inputs:

| Input role | Established use |
|---|---|
| First address-valued word | Base for selected word-table reads; replaced internally with a derived table base before later outer iterations. |
| Second address-valued word | Base for another set of word-table reads; likewise replaced internally. |
| Third word | Participates in the first visible working-state update; later replaced by a table-derived word. |
| Fourth unsigned word | Supplies arithmetic biases and address-generation terms; later replaced by a constant-backed value. |

The sole visible normal return is the 32-bit value zero. No explicit error return is shown.

These inputs do not constitute a complete callable interface. The body also consumes incoming register-held and frame-held values whose initialization is absent. Some immediately determine addresses, indices, arithmetic state, and writable destinations.

**Precondition:** callers must supply the complete required execution context and valid memory for every admitted path. The calling convention and complete entry-state requirements are **documented_only**.

### Memory roles and layouts

The following frame-relative bases are established by the represented address expressions:

| Role | Frame byte offset | Access pattern |
|---|---:|---|
| Working-state region | `0x04` | 32-bit accesses indexed with four-byte scaling. |
| Next-position preparation region | `0x14` | Byte stores during input preparation; later 32-bit reads and writes at selected byte offsets. |
| Auxiliary-data region | `0x24` | Byte translation destination or dependency destination; later selected word reads. |
| Current-state region | `0x34` | Selected byte reads and selected 32-bit writes. |
| Saved-state region | `0x44` | Four ordered word stores; later selected word reads. |
| Word-table workspace | `0x54` | Indexed word stores, word combinations, and shifted-word extraction. |

These bases do not establish allocation boundaries or capacities.

Additional roles are:

- The substitution/output buffer, addressed through an evolving incoming base rather than the fixed preparation-region expression.
- A context base containing word material and a 32-bit field at byte displacement `0xF4`.
- Four selected word-table bases and a byte-substitution table base.
- Position-dependent input, auxiliary, and output translation tables.
- Input, auxiliary-input, and final-output bases.
- Control-array bases accessed using a selector multiplied by four.
- Four incoming writable word destinations, later reassigned to selected locations in the current-state region.
- A designated dependency-buffer address, later installed as the substitution/output base.

Role names do not establish separate allocations, non-aliasing, alignment, ownership, or accessible extents.

### Selector conventions and units

Let **P0–P15** identify the sixteen selectors in the order their current-state bytes are read during final substitution. These are contract labels, not source identifiers.

Their values are unavailable. They are not established to be distinct, contiguous, restricted to `0–15`, or eight-bit quantities. “Byte selector” describes the selected access width, not the selector’s own width.

The four principal lanes use:

| Lane order | Working-state word index | Context/current-state byte offset |
|---|---:|---:|
| First | P0 | P0 |
| Second | P13 | P4 |
| Third | P10 | P8 |
| Fourth | P7 | P12 |

A working-state access multiplies its index by four. An access described as a byte offset does not. The same selector therefore has different address units in different roles.

### Widths and representation

Established access widths are eight-bit bytes and 32-bit words. Arithmetic includes word addition, multiplication, complement, conjunction, disjunction, exclusive-or, signed comparisons, and both signed and unsigned right-shift representations.

Endianness and alignment requirements are **documented_only**. Endianness matters because word-written state is subsequently read as bytes.

## Behavior

### Arithmetic constraints

A recurring word-combination family has the form

\[
M_K(x,y)=x+y+\bigl((-2x-K)\mathbin{\mathrm{OR}}(-2y-K)\bigr)+K.
\]

Occurrences may bias operands, adjust the result, or use different constant-backed values. Equality among those values is not established. The combination must not be replaced by exclusive-or without proving the relevant constants and arithmetic semantics.

Selected bytes repeatedly undergo

\[
T(b)=(b+218)\bmod 256.
\]

The low-eight-bit reduction is explicit. Subsequent subtraction from 217, complements, multiplications, and address terms are wider operations; they are not all byte arithmetic.

Word expressions are represented at 32-bit width. Exact target overflow and address-wrap semantics remain **documented_only**. A reconstruction must preserve the distinctions among byte truncation, signed interpretation, logical right shift, and arithmetic right shift rather than rely on portable signed-overflow assumptions.

### Entry and round-like processing

Execution begins in an unconditional outer repetition. There is no visible preliminary validation, empty-input check, or completion check.

Before the round-like loop, two working-state writes occur, first at word index P10 and then at P7. They depend on incoming arithmetic state and selected current-state/table data.

The round-like loop admits iterations through a compound signed predicate involving an evolving iteration value, the context field at `0xF4`, and unavailable constants. Context records are addressed with a `0x10`-byte stride. Exact iteration bounds and increments are **documented_only**.

Each admitted iteration first performs four context/working-state combinations in the lane order above. The results are written through the four destination pointers. Each lane’s source reads precede that lane’s destination write; earlier lane writes precede later lane operations.

The first visible destinations are incoming pointers. They are not initially proven to point into current state. Later restart processing explicitly assigns them to current-state locations.

After the four destination writes, selected current-state bytes drive word-table lookups and four working-state updates, ordered by working indices P0, P13, P10, and P7. Lookup addresses use prepared bytes, wider arithmetic, and four-byte entry scaling. They are not established to be direct original-byte indices.

When the round-like loop exits, another four-lane combination uses context records addressed by the context field minus one, with a 16-byte stride. The field is reloaded during these operations. There is no visible positivity guard before forming these addresses.

### Final substitution into the substitution/output buffer

The final-substitution phase performs sixteen ordered byte stores into the **substitution/output buffer**, using its currently active evolving base.

For each store, the function reads a selected current-state byte, applies \(T\), computes a byte-table address using wider constant-dependent arithmetic, reads a table byte, and stores

\[
(122-127v)\bmod 256,
\]

where \(v\) is the fetched byte’s bit pattern. Signed versus unsigned widening of that byte does not change this final modulo-256 result.

The source/destination relationship is:

| Store order | Current-state source selector | Substitution/output destination selector |
|---:|---:|---:|
| 1 | P0 | P0 |
| 2 | P1 | P13 |
| 3 | P2 | P10 |
| 4 | P3 | P7 |
| 5 | P4 | P4 |
| 6 | P5 | P1 |
| 7 | P6 | P14 |
| 8 | P7 | P11 |
| 9 | P8 | P8 |
| 10 | P9 | P5 |
| 11 | P10 | P2 |
| 12 | P11 | P15 |
| 13 | P12 | P12 |
| 14 | P13 | P9 |
| 15 | P14 | P6 |
| 16 | P15 | P3 |

The table describes selector relationships, not sixteen verified contiguous locations. Coincident selectors can cause repeated writes.

The byte-table address expressions vary across stores. A common table base does not prove a single identical reduced lookup function for every store.

Sources are not visibly gathered into a sixteen-byte snapshot before stores begin. Overlap with current state or tables can make the ordered sequence observable.

### Saved state and the first conditional dependency call

Following substitution, four working-state lanes are updated using context-derived words. Four values derived from those lanes are then stored into saved state at byte offsets P0, P4, P8, and P12, in that order.

A control-array read and signed predicate determine whether F-d2332752ccd0 is invoked.

At this call site:

- The first and third arguments have equal address-valued bit patterns.
- The second argument is an incoming word of unknown meaning.
- No returned result is visibly checked.

The equal arguments identify the designated dependency buffer, not necessarily the active substitution/output base on the initial pass. Later restart processing installs that designated address as the active base. No copy operation or byte count is established.

### Output translation and completion

After the optional call, output translation reads bytes from the **active substitution/output buffer**. Each fetched byte undergoes the explicit preparation \(T\), then selects a byte from position-dependent translation material.

The translation-table address contains a `0x100`-byte position stride. The destination address combines the final-output base, current data position, loop position, and constant-dependent biases.

The loop resembles a sixteen-position translation, but its exact admitted positions and increment remain **documented_only**. It must not be specified as exactly sixteen output writes merely because substitution has sixteen stores.

Output translation precedes the overall completion decision.

The function then derives a current position from retained position state and constant-backed terms. A compound signed predicate either returns zero or admits next-position preparation. It cannot be reduced to a conventional offset-versus-length test from the available evidence.

### Next-position input preparation

If processing continues, a control-array value selects one of two paths. **Both populate the frame-relative next-position preparation region beginning at `0x14`, not the substitution/output buffer by virtue of its role.**

- **Byte-table path:** reads input bytes using the input base, current position, loop position, and biases; translates them through position-dependent byte tables; stores bytes into the preparation region.
- **Word-table path:** reads selected input bytes, performs word-table lookups into the workspace, combines workspace words through nested loops, and extracts bytes into the preparation region.

Word-table addresses include `0x800`-byte and `0x400`-byte contributions plus four-byte entry scaling. Extraction includes a 32-bit workspace right shift and further byte-level arithmetic.

Exact loop counts, table extents, and extraction indices are **documented_only**. A shift count masked to eight bits is not necessarily within `0–31`; behavior for wider counts requires target semantics.

### Auxiliary combination and state restart

A further predicate selects either auxiliary data or saved state as the combination source.

When auxiliary data is selected, it is prepared by either:

- Translating auxiliary-input bytes through position-dependent byte tables into the auxiliary-data region; or
- Calling F-d2332752ccd0 with the auxiliary-input address, an incoming middle argument, and the auxiliary-data region as destination.

Otherwise, the saved-state region supplies the source words directly.

The selected source is combined into the **next-position preparation region** in four 32-bit lanes at byte offsets P0, P4, P8, and P12. The writes occur in that order. The fourth lane uses the same source-region choice as the first three, although its operation appears after the branch merge.

The modified preparation-region words then feed four context-word combinations that write current state. Their current-state destination offsets are P0, P4, P8, and P12. The context record base for this initialization includes a selector-derived 16-byte record contribution; it is not established to be context record zero.

During restart:

- The four destination pointers are reassigned to these current-state locations.
- Retained position state receives the current position plus an explicit `0x10`.
- The substitution/output base is reassigned to the designated incoming dependency-buffer address.

That base reassignment does not redirect the earlier preparation-region stores or establish a copy from preparation storage.

A context-dependent predicate then either returns directly to final substitution or admits further table-based working-state preparation before the next outer repetition. The latter path derives table bases with `0x400`-byte selector contributions and updates the explicit inputs’ internal roles.

## Side effects

### Memory and state changes

Established writes include:

- Working-state words and four pointer-selected word destinations.
- Sixteen ordered substitution bytes through the evolving substitution/output base.
- Saved-state words.
- Next-position preparation bytes from either input path.
- Workspace words on the word-table path.
- Auxiliary-region bytes or dependency-produced data.
- Four preparation-region word combinations using auxiliary or saved-state source words.
- Current-state initialization words derived from preparation storage.
- Final-output bytes produced by translating substitution/output-buffer bytes.
- Position, destination-pointer, table-base, and arithmetic-state updates.

The substitution/output buffer and preparation region have different address derivations and different consumers. Neither equality nor non-overlap is established.

Some expressions represent repeated reads of the same word. A single-read snapshot is not universally supported. Ordering among independent reads inside one expression is not fully established, but sequential stores and phase boundaries must be retained.

Context and constant-backed values are reloaded. They must not be assumed invariant across dependency calls.

### Ownership and failures

No explicit allocation or release operation appears in this function. Passing an address to F-d2332752ccd0 does not establish ownership transfer or retention rights.

There is no visible handling for invalid addresses, insufficient capacity, misalignment, invalid selectors, invalid context counts, address overflow, dependency failure, or nontermination.

Such cases are not specified to return zero safely. Faults, corruption, or nontermination are possible; exact platform outcomes are **documented_only**.

Updates are incremental. No rollback, atomic completion, or all-or-nothing output guarantee is established.

## Dependencies

### F-d2332752ccd0

Two conditional call sites are established:

| Site | Arguments | Result handling |
|---|---|---|
| Before output translation | Designated buffer address; incoming word; same designated buffer address | No visible result check |
| Auxiliary preparation | Auxiliary-input address; incoming word; frame-relative auxiliary-data address | No visible result check |

The argument values occupy represented word-sized positions. Their API types, meanings, read/write extents, overlap guarantees, allocation behavior, release behavior, failure signaling, and normal-return guarantees are **documented_only**.

The dependency must not be presumed to preserve globals, context, tables, buffers, or externally owned memory. Its name and repeated-address call pattern do not establish copying semantics.

No other direct dependency call is visible.

## Acceptance examples

These are conditional static acceptance examples, not executed tests.

1. **Byte-preparation wrap.** A selected byte `0x26` prepares to zero; a selected byte zero prepares to `0xDA`. Later address arithmetic uses that prepared value without universally truncating wider terms.

2. **Substitution result boundaries.** If a lookup yields `0x00`, `0x01`, or `0xFF`, the corresponding stored byte is `0x7A`, `0xFB`, or `0xF9`.

3. **Permutation and destination role.** With distinct selectors, substitution store two reads current state at P1 and writes the active substitution/output buffer at P13. This is not a preparation-region store merely because that region will later hold transformed input.

4. **Distinct-storage dataflow.** If the active substitution/output buffer and preparation region are disjoint, next-position input translation and auxiliary/saved-state combination modify preparation storage, not that active buffer. Current-state initialization consumes the modified preparation words. Subsequent substitution writes through the newly active substitution/output base.

5. **Possible overlap.** If those two address expressions resolve to overlapping storage, their accesses can interact. The role distinction does not authorize an implementation to assume disjoint buffers or introduce snapshot reads.

6. **Duplicate destination selectors.** If two substitution destinations coincide, the later store determines the final byte, subject to intervening overlapping reads and writes.

7. **First dependency call admitted.** The dependency receives equal first and third arguments. Output translation follows the call and reads the active substitution/output base, which is not proven equal to that argument on the initial pass.

8. **Completion after emission.** When completion selects return, prior output and state writes remain observable. The result is zero, and subsequent next-position preparation is not entered.

9. **Saved-state combination.** When saved state is selected, all four preparation-region lanes use saved-state source words. The fourth lane must not switch to auxiliary storage.

10. **Zero context field.** Zero is not established as a safe empty case. The final-record address calculation includes subtracting one record before dereference; address validity remains a caller obligation.

## Uncertainties

The following remain **documented_only**:

- Complete entry context and callable ABI.
- Constant values, their stability, and possible aliasing.
- Exact loop predicates, bounds, increments, and termination conditions.
- Reduced table-index functions and full table dimensions.
- Selector values, ranges, distinctness, and contiguity.
- Buffer capacities, alignment, and supported overlap.
- Whether particular incoming addresses equal frame-region addresses.
- Endianness, overflow, address-wrap, and out-of-range shift semantics.
- Context-field meaning and valid range.
- Dependency semantics and ownership effects.
- Intended algorithm and security properties.

Four-lane organization does not establish partial-block handling, padding, authentication, or any named cryptographic construction.

## Evidence

This contract uses only the supplied static representation and opaque dependency mapping.

Established evidence includes the represented four-word interface, zero return, byte and word widths, frame-relative memory bases, evolving substitution/output address, ordered substitution stores, distinct preparation-region writes, preparation-to-current-state flow, conditional dependency calls, table strides, and output-before-completion ordering.

“Round-like,” “block-processing,” “preparation,” and “saved state” are behavioral role descriptions, not recovered public guarantees.

No runtime execution, tests, dependency inspection, or external validation has been performed.
