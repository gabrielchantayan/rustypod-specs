<!-- Trusted provenance: F-ebc08fd533d5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ebc08fd533d5

## Purpose

F-ebc08fd533d5 performs a stateful, table-driven transformation using byte lookups, 32-bit word combinations, schedule-dependent state writes, a sixteen-write byte rearrangement, and position-dependent output translation. Depending on unresolved arithmetic predicates, it returns or prepares another input segment and continues processing.

The supplied representation establishes these stages, but not a conventional public API or a named algorithm. The table dimensions and repeated sixteen-position structure suggest block-oriented processing. Identifying a particular cipher, mode, direction, padding scheme, or security property would exceed the evidence.

The only explicit normal return is the 32-bit value zero. This value does not establish validation, authentication, or processing of a known number of bytes. Whether execution reaches that return depends on context values and fixed-value inputs whose contents are unavailable.

## Interface

### Explicit inputs and return

Four 32-bit input slots are visible:

| Input | Established use |
|---|---|
| First | Address-like base for indexed 32-bit table reads; later replaced internally with a derived table-row address. |
| Second | Another address-like table base; also replaced internally. |
| Third | Unsigned arithmetic input to the entry index calculation. OR with `0xFF` preserves its upper 24 bits. |
| Fourth | Unsigned arithmetic bias used in entry indexes and word combinations; later replaced internally with a fixed-value input. |

Internal replacement of these values does not establish writes to caller-owned argument variables.

The return value is a 32-bit zero on the sole explicit return path. No other normal return value or explicit error result is shown.

### Required execution context

An ordinary four-argument invocation is not established as sufficient. The body also consumes preexisting register and frame state, including:

- A schedule/context base with a 32-bit field at byte offset `0xF4`.
- Four destination addresses for word-state writes.
- Working-byte, working-word, packed-word, and temporary storage.
- Current and saved byte-buffer addresses.
- Input and final-output buffer bases.
- Byte tables, word-table banks, selector tables, and control tables.
- Segment positions, a saved position, and extent-related values.
- An incoming accumulator and arithmetic intermediates.
- Fixed-value inputs used in address arithmetic, combinations, counters, and branch predicates.

Object ownership, total sizes, allocation provenance, and the complete invocation convention are unknown.

**Initialization is required at the address level, not unconditionally for every logical lane.** Every read must obtain initialized data from the incoming context or from preceding writes that cover the bytes read. A logical lane need not have a separate incoming value if an earlier write initializes its actual storage address. Conversely, naming a location as working or temporary storage does not establish that it has already been initialized.

### Widths, layout, and selectors

The visible operations use:

- 8-bit unsigned byte reads where explicitly normalized as bytes.
- Byte writes retaining the low eight bits.
- 32-bit word reads, writes, arithmetic, and return values.
- A 16-byte schedule-row stride.
- A `0x100`-byte position-dependent byte-table stride.
- `0x400`-byte word-table row strides.
- An additional `0x800`-byte dimension in the expanded table bank.

Sixteen descriptive selector labels, P0 through P15, identify the selectors in source-selection order during the sixteen-write byte stage. These labels are not numeric values. Their values need not be consecutive or distinct.

The principal lane relationships are:

| Logical lane | Working-word index | Schedule and packed-word byte displacement |
|---|---|---|
| 0 | P0 | P0 |
| 1 | P13 | P4 |
| 2 | P10 | P8 |
| 3 | P7 | P12 |

A working-word index is multiplied by four. A byte displacement is not. Consequently, equality between selectors does not make every use of those selectors address-equivalent.

All reached addresses must support the access performed. No null, bounds, alignment, overlap, or extent validation is visible.

## Behavior

### Arithmetic interpretation

Word calculations retain 32-bit bit patterns. The width-preserving model is arithmetic modulo \(2^{32}\), with signed interpretation at explicit signed comparisons and signed right shifts. This describes the represented machine-width calculations; it does not assert portable signed-overflow behavior.

A recurring word combination is:

\[
M_K(x,y)=x+y+\bigl((-2x-K)\mathbin{\mathrm{OR}}(-2y-K)\bigr)+K
\pmod {2^{32}}.
\]

Operands often receive biases before combination. Some occurrences use a different final additive correction. These variants must remain distinct unless the missing fixed values justify their equivalence. In particular, the available evidence does not establish that every such combination is XOR.

Many byte-derived addresses begin with:

\[
t=(b+218)\bmod256,
\]

where \(b\) is an unsigned byte. Later calculations involve 32-bit products, subtraction from 217, complement, XOR, and OR with `0xFF`. The reduction to eight bits applies to this normalization step, not automatically to the resulting index or address displacement.

Fixed-value inputs are not established as immutable. A value already retained for later use and a subsequent read of the same fixed-value storage must not be treated as interchangeable if intervening stores or a dependency call could modify that storage.

### Entry and initial word completion

Execution begins in the middle of an existing computation. It consumes an incoming accumulator and arithmetic context rather than initializing an independent block.

The first visible table read uses the first explicit base and an index incorporating the third explicit input ORed with `0xFF`. Its biased result is combined with the incoming accumulator. A selected working byte then determines a read through the second explicit table base. The resulting combination is written to the working-word address designated as lane 2.

Further byte-selected reads use two additional table bases and the first and second explicit bases. Their combinations produce the next working-word write, designated as lane 3.

These are two ordered writes, not proof that four independent lane locations exist. If the lane-2 or lane-3 address coincides with an address subsequently read as lane 0 or lane 1, the preceding write can supply that later read. Incoming initialization is required only for bytes read before any preceding write has initialized them.

If the two entry writes themselves address the same word, the second replaces the first there. Any intervening alias-sensitive reads still occur in their established sequence.

### Schedule-driven word phase

A counter starts from a fixed-value input. A signed arithmetic predicate involving that counter, the context field at offset `0xF4`, and other fixed inputs determines whether each iteration proceeds.

For an admitted iteration:

1. A schedule-row address is formed using a 16-byte stride.
2. Four word destinations are written in logical lane order 0, 1, 2, 3. Each result combines the corresponding working word with a schedule word, including the visible biases.
3. Four working words are recalculated in lane order 0, 1, 2, 3 through byte-selected word-table reads and successive combinations.
4. The counter advances using a fixed-input-dependent expression.

The four destination writes precede the working-word recalculations. They are not a simultaneous state update. Aliased destinations, working words, schedule storage, or tables can therefore make an earlier write affect a later read.

When the loop exits, four more destination writes occur in lane order. Their schedule addressing uses the context field minus one. That field is read again for successive accesses; the evidence does not establish one immutable snapshot for all four writes.

A zero field is not rejected before subtraction. The loop count, minimum valid schedule size, and termination guarantee remain unresolved.

### Sixteen-write byte lookup and rearrangement

The next repeated phase starts with sixteen ordered byte writes. Each selects a working byte, derives a lookup address, reads a lookup byte, and stores:

\[
(122-127v)\bmod256,
\]

where \(v\) is the lookup value. Signed versus unsigned extension of that lookup byte does not change the final low eight bits of this conversion.

The selector relationships are:

| Write order | Source selector | Destination selector |
|---:|---|---|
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

Sources are relative to the working-byte region; destinations are relative to the current byte-output base.

This is a sequence of sixteen writes, not necessarily a permutation of sixteen distinct addresses. Source and destination selectors may repeat, and the regions may overlap. The routine does not first snapshot all sixteen source bytes.

Lookup-address expressions differ across the sequence. Their common shape does not establish equivalence, so replacing them with one uniform lookup calculation is not justified.

### Word updates and packed state

After the sixteen byte writes:

- Four working words are updated in lane order using schedule reads and biased combinations.
- Four derived words are written to packed storage at byte displacements P0, P4, P8, and P12, in that order.
- A control-table word is read using P0 as a word index.
- A signed arithmetic predicate determines whether F-d2332752ccd0 is called.

These are sequential updates. A later working-word read may observe an earlier lane update when lane addresses coincide.

At this call site, the dependency receives the saved byte-buffer address as both its first and third arguments, with an opaque 32-bit second argument. This proves argument-address equality, not that the call is an in-place copy or that it preserves any data.

### Position-dependent final-output translation

An arithmetic-controlled loop subsequently translates bytes from the current byte-output region into the final destination.

Each admitted iteration:

- Reads an unsigned byte from a counter-derived position.
- Applies the normalization \((b+218)\bmod256\).
- Reads a byte from a position-dependent table with `0x100`-byte row spacing.
- Writes the translated byte to an address formed from the final-output base, current segment position, loop position, and a fixed-derived correction.

The optional dependency call precedes these reads. Its effects may therefore change subsequent data, table contents, or fixed inputs. No preservation assumption is permitted merely because the caller continues to use related addresses.

The predicates contain literals suggestive of sixteen-position processing. Missing fixed values prevent establishing an exact iteration count.

### Termination and next-segment preparation

After output translation, the current segment position is reassigned using the saved position and fixed-derived corrections. An extent-related signed predicate then selects return or continuation.

On the return path, the routine immediately returns zero. Earlier writes remain observable; no next-segment preparation occurs.

Continuation prepares another segment by one of two routes:

- **Byte-table route:** selected input bytes are translated through position-dependent byte-table rows into temporary byte storage.
- **Expanded-word route:** byte-selected reads from a larger table bank populate temporary words. Nested loops combine words in place, then derive temporary bytes using right shifts and additional byte-level arithmetic.

The expanded bank uses `0x800`- and `0x400`-byte dimensions. A calculated extraction shift count is masked to eight bits. Counts outside 0–31 require target-instruction evidence; portable 32-bit shift semantics must not be invented.

A later branch selects auxiliary material:

- One route prepares an auxiliary temporary region through byte-table translation or F-d2332752ccd0.
- The other route uses the earlier packed-word region.

Four ordered combinations update the prepared segment using the selected auxiliary region. Four further combinations with schedule words populate the working-byte-state region through word writes, in lane order.

During this preparation, the four destination pointers are redirected to working-state addresses. The saved position becomes the current segment position plus 16, preserving 32-bit arithmetic. The current byte-output base becomes the saved byte-buffer address.

A final predicate either repeats the byte-lookup stage or returns to word-table processing. The latter route derives new table-row bases, writes initial working words, prepares the remaining entry arithmetic, and resumes the outer cycle.

## Side effects

Direct writes affect word destinations, working state, packed storage, byte output, final output, temporary byte and word regions, and internal pointer, position, accumulator, and counter state.

No direct allocation, release, logging, exception construction, or explicit error-reporting operation is visible. This does not constrain the dependency’s behavior.

There is no established ownership transfer for directly accessed objects. Nor is there a guarantee that the dependency preserves, retains, allocates, or releases any particular object.

Reads and writes are interleaved without transactional rollback. An invalid access, unresolved dependency failure, or nonterminating predicate can occur after partial output.

Aliasing must be assessed using actual byte ranges and access order. Logical lane names and descriptive region names do not establish disjoint storage. Earlier writes can initialize later-read storage, replace an earlier result, or alter subsequent address calculations. Partial overlap requires accounting for which bytes have actually been written and for the unresolved byte order of word accesses.

## Dependencies

### F-d2332752ccd0

Two call sites are visible:

| Call site | Arguments |
|---|---|
| Conditional post-permutation call | Saved byte-buffer address; opaque 32-bit value; the same saved byte-buffer address. |
| Alternative auxiliary-preparation call | Auxiliary source address; another opaque 32-bit value; auxiliary temporary-region address. |

Neither return value is consumed.

The dependency’s full signature, length interpretation, overlap support, error behavior, ownership effects, retained references, and global mutations are **documented_only**. It must not be classified as a copy routine on this evidence.

Fixed-value storage is read after calls. The dependency cannot be assumed to preserve it. Safe continuation also cannot be inferred to prove that all passed or related buffers remain valid.

## Acceptance examples

These are conditional static cases, not runtime results.

1. **Affine byte conversion.** If a particular lookup returns zero, its byte write stores 122. A lookup value of one stores 251. These results do not depend on simplifying the lookup address.

2. **Normalization boundary.** An input byte of 38 normalizes to zero. The eventual table displacement still depends on the remaining 32-bit arithmetic and fixed inputs.

3. **Upper bits of the third input.** Contexts differing only in upper bits of the third explicit input are not generally equivalent: OR with `0xFF` retains those bits.

4. **Entry writes satisfy later initialization.** Suppose P0 equals P10, P13 equals P7, and those two working-word addresses are distinct. If no earlier read requires their incoming contents, the entry lane-2 and lane-3 writes initialize the storage subsequently read as lanes 0 and 1. Requiring separate incoming word values for those logical lanes would be incorrect.

5. **Distinct later-read storage.** If a later working-word read reaches bytes not initialized by any preceding write, those bytes must be initialized in the incoming context. Entry writes to other addresses do not satisfy this requirement.

6. **Coincident entry destinations.** If the lane-2 and lane-3 writes target the same word, the lane-3 write is the last of those two writes there. This does not imply that intervening reads are unaffected.

7. **Repeated byte destinations.** If two listed byte destinations coincide, the later write replaces the earlier byte, subject to any intervening alias-sensitive reads. A simultaneous-permutation model is unacceptable.

8. **Conditional dependency call.** If its predicate admits the post-permutation call, that call precedes final-output translation and receives equal first and third argument addresses.

9. **Return after output.** If the extent predicate selects return, the result is zero, previous output remains, and next-segment preparation is skipped.

10. **Zero schedule field.** A zero context field is not established to mean empty processing or a validation error. The visible exit sequence can address a row using that field minus one.

11. **Saved-position update.** On next-segment preparation, the saved position becomes current position plus 16 modulo \(2^{32}\). This does not establish that every position or loop counter advances by 16.

## Uncertainties

The following remain **documented_only**:

- Complete invocation convention and caller initialization.
- Fixed-value contents and their permitted mutation.
- Exact arithmetic branch meanings, loop bounds, and termination conditions.
- Numeric selector values, distinctness, and required storage extents.
- Intended aliasing relationships between regions and lanes.
- Byte order, unaligned-access behavior, and unusual shift behavior.
- Dependency semantics, errors, ownership, and global effects.
- Behavior after invalid addresses or arithmetic-derived out-of-range accesses.
- Algorithm identity, guaranteed block size, mode, padding, and security properties.

In particular, unresolved selector distinctness prevents prescribing a fixed number of independently initialized incoming lane words. The applicable requirement is initialized data at each actual read, considering all preceding writes.

These unknowns prevent a unique executable replacement from being specified solely from this material. They do not justify familiar loop counts, conventional cryptographic assumptions, or invented helper semantics.

## Evidence

**Established static evidence:** four explicit 32-bit inputs; consumption of additional preexisting execution state; byte and word access widths; the listed table strides; ordered entry writes to lane-2 and lane-3 addresses; subsequent lane reads and writes; sixteen ordered byte conversions with the listed selector relationships; two dependency call sites; and one explicit return of zero.

**Address-level consequence:** the entry writes precede later working-word reads. Because selector distinctness is not established, those writes may initialize storage used by other logical lanes. Incoming initialization is therefore conditional on actual read-before-write relationships.

**Inferred intent:** repeated schedule rows, table dimensions, and sixteen-position structure suggest staged block-oriented processing. This inference does not identify an algorithm or external API.

**Unavailable evidence:** dependency implementation, fixed-value contents, caller setup, target-instruction resolution of ambiguous operations, and runtime observations.

No runtime tests have been performed.
