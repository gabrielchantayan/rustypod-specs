<!-- Trusted provenance: F-6c6590bc7dce; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6c6590bc7dce

## Purpose

F-6c6590bc7dce performs a stateful, table-driven transformation using byte-addressed working state, four-word intermediate state, context records, temporary storage, and caller-associated output storage.

Established behavior includes word-table lookups, ordered word combinations, sixteen routed byte substitutions, conditional dependency calls, position-dependent output emission, and preparation of subsequent state.

The visible entry begins within an existing transformation sequence. It requires execution state beyond its four explicit arguments and does not visibly initialize all values it consumes. The evidence therefore does not establish a standalone four-argument API.

Repeated 16-byte strides suggest block-oriented processing. This is **inferred intent**, not identification of an algorithm, cryptographic mode, or fixed input/output size.

This contract distinguishes established static behavior from unresolved behavior marked **documented_only**. No runtime tests have been performed.

## Interface

### Explicit arguments and return

The represented interface has four 32-bit arguments and a 32-bit result.

| Argument | Established entry role |
|---|---|
| First | Base address for four-byte table reads. |
| Second | Another base address for four-byte table reads. |
| Third | Unsigned value contributing to the first visible table-index calculation. |
| Fourth | Unsigned arithmetic and index adjustment. |

On a later continuation, the first two roles receive derived table bases, the third receives a value derived from a working-state byte, and the fourth receives externally read data.

The only visible normal return is the 32-bit value zero. No nonzero result, explicit validation failure, recovery path, or exception handler is established. Zero does not imply that inputs were validated or that earlier writes can be disregarded.

### Required implicit state

Execution additionally requires:

- A context base with a four-byte field at byte offset 244.
- Word-table and byte-table bases.
- Byte-addressed working state.
- Four-word intermediate storage.
- Four writable word destinations.
- A transformed-byte destination.
- Output storage and carried displacements.
- Input-like storage and temporary preparation regions.
- Control-word storage selecting alternative paths.
- Dependency arguments.
- External 32-bit data used in address arithmetic, combinations, and signed predicates.

Several values are consumed before assignment within the visible entry. They are required entry state, not implicitly zero-initialized data.

### Layout and widths

This contract uses logical position labels A through P. Each names an offset role; their numerical offsets and numerical distinctness are unknown.

Four intermediate word slots use logical indices A, E, M, and K, scaled by four. In contrast, word accesses within byte-addressed state and temporary regions use byte offsets directly.

Established layout factors include:

- Four-byte word accesses and one-byte byte accesses.
- Context-record stride: 16 bytes.
- Derived word-table base stride: 1,024 bytes.
- Position-dependent byte-table stride: 256 bytes.
- Expanded lookup selector strides: 2,048 and 1,024 bytes, followed by four-byte entry scaling.

A stride does not establish allocation size, record count, or index validity. Byte order and alignment requirements remain **documented_only**.

### Preconditions and arithmetic

Every reached address must designate valid storage for the access width, including addresses produced by intermediate arithmetic. Required entry values and subsequently read temporary contents must be initialized.

No general null allowance, bounds check, overlap prohibition, or invalid-address response is established.

Unsigned 32-bit arithmetic has its represented modular width. Signed interpretation matters for branch decisions and some shifts. Exact target handling of signed overflow and out-of-range shifts remains **documented_only**; the contract does not replace those operations with portable mathematical integers.

## Behavior

### Entry continuation and word rounds

The entry completes existing word-table calculations using explicit arguments, implicit table bases, working-state bytes, and carried intermediate values. It writes intermediate word slots M and K, in that order, before testing the first visible round-loop condition.

The round-control initializer is read from external data. Each loop decision uses a signed interpretation of a compound arithmetic and bitwise expression and reads the context field at offset 244. Exact iteration counts cannot be resolved without the external values.

Each entered round:

- Combines context-record and intermediate-state words and writes the four carried destinations in first-through-fourth order.
- Performs byte-selected word-table calculations and updates intermediate slots A, E, M, and K, in that order.
- Advances the round control using external arithmetic adjustments.

The four destination writes precede the intermediate-state updates. They are not a simultaneous four-word replacement. Aliasing can make an earlier write affect a later read.

After round-loop exit, four more destination writes occur in the same order. Each associated record address uses the context field minus one as its record index, with a 16-byte stride. The context field is read again for each record-address calculation, rather than captured once for all four writes.

The word-combination expressions contain arithmetic and bitwise operations with unresolved external operands. No familiar primitive, including exclusive-or, is assumed to replace them.

### Established byte normalization

The repeated byte-selected lookup paths first read a state or input byte **unsigned**, add 218, and retain only the low eight bits:

\[
N(b)=(b+218)\bmod256,\qquad 0\leq b\leq255.
\]

This narrowing occurs **before** subsequent index construction. The addition itself ranges from 218 through 473 and needs no overflow assumption.

The normalized value is then used in larger arithmetic and bitwise expressions involving external adjustments. Consequently:

- The normalized value is established even when the final index is unresolved.
- The final index is not necessarily confined to 0 through 255.
- Byte-table expressions produce byte offsets.
- Word-table expressions produce indices subsequently multiplied by four.
- Position and selector strides are additional address components.

This normalization appears in the visible byte-selected word rounds, substitution, output emission, direct input preparation, expanded input lookup, companion-table preparation, and table-driven continuation setup.

The first visible entry lookup instead consumes an already-carried partial index. Its unseen construction must not be assumed to include this normalization.

### Sixteen-byte substitution

A reached substitution phase performs sixteen sequential byte stores. Each reads a working-state byte, normalizes it, constructs a byte-table address, reads one table byte, and stores a narrowed arithmetic result.

For selected table-byte value \(t\), the stored byte is:

\[
(122-127t)\bmod256.
\]

The low-byte result is the same whether the table byte is interpreted as signed or unsigned. This equivalence does not resolve surrounding address arithmetic.

| Store | Source position | Destination position |
|---:|---|---|
| 1 | A | A |
| 2 | F | E |
| 3 | G | M |
| 4 | H | K |
| 5 | B | B |
| 6 | I | F |
| 7 | J | O |
| 8 | K | N |
| 9 | C | C |
| 10 | L | I |
| 11 | M | G |
| 12 | N | P |
| 13 | D | D |
| 14 | E | L |
| 15 | O | J |
| 16 | P | H |

Reads and stores occur sequentially, not as a demonstrated snapshot permutation. Overlap between working state, destination, tables, or external-data storage can affect later accesses.

#### External-adjustment read boundaries

The substitution phase does **not** use one phase-wide snapshot of its external index adjustment.

For stores 1–6:

- After normalizing the first source byte, the function captures the complement of an external adjustment and derives another adjustment by exclusive-or with the 32-bit pattern `FFFFFFFE`.
- Store 1 also references the external adjustment directly.
- Store 2 uses the carried derived adjustment minus one.
- Stores 3–6 use the carried derived adjustment masked with the 32-bit pattern `FFFFFFE4`.
- Those later stores retain the earlier captured complement.

After store 6, the function captures a raw adjustment value before normalizing the source byte for store 7. It separately references the external adjustment to form a new complement and a plus-one value. Store 7 also includes a direct external reference. Stores 8–12 use the carried raw, complemented, and plus-one values rather than reacquiring all three for each store.

After store 12, another raw capture occurs before normalization for store 13. New complement and plus-one values are formed from external references, and store 13 again includes a direct reference. Stores 14–16 retain this final group’s carried values.

These are distinct read sites, not proof that every component observes the same value. No total evaluation order among operands within a single expression is established. The surrounding boundaries—earlier stores, later captures, and reuse of captured values—are established and consequential if writes can affect external-data storage.

### Intermediate update and saved state

After substitution, the function updates intermediate slots A, E, M, and K in order.

The first three context-record index calculations use the carried complement and plus-one adjustment from the final substitution group, together with separate reads of the context field. Thus those index components remain snapshots even though the context field is reacquired.

For the fourth update, the function reads another external word-combination adjustment, shifts it right by one, and derives a different index adjustment using exclusive-or with `FFFFFFFE`. The fourth record index is not established as equivalent to the preceding three.

Four subsequent four-byte stores save derived intermediate values into a separate temporary region at byte offsets A, B, C, and D. These use the newly derived adjustments, not an assumed refresh of the earlier substitution snapshots.

### Conditional pre-emission call and initializer reload

A control-word read contributes to a signed predicate governing a call to F-d2332752ccd0.

The relevant ordering is:

1. Complete substitution, intermediate updates, and all four saved-state stores.
2. Read the control word and form a carried gate value.
3. Read the external output-loop initializer.
4. Evaluate the call predicate, which includes further external adjustment references.
5. If selected, invoke F-d2332752ccd0 with three arguments, the first and third equal.
6. After that call returns, **reload the output-loop initializer from external storage**.
7. Begin output-loop evaluation.

If the call is skipped, the initializer acquired before the predicate is retained. If the call occurs, the post-call read supplies the initializer actually used.

The dependency return value is not visibly inspected. Neither global preservation nor preservation of argument regions is established. Retaining the pre-call initializer on the taken path would erase an established read boundary.

### Position-dependent output emission

Each entered output iteration reads a byte from the transformed-byte destination, applies the eight-bit normalization, selects a position-dependent byte table using a 256-byte stride, and stores the selected table byte into output storage.

This store does **not** apply the substitution phase’s \(122-127t\) transformation.

Loop predicates and position adjustments contain further external references. Within an iteration, the complement of an external output-index adjustment is captured and a signed-shift-derived adjustment is computed from it. These carried values participate in the table address, output address, and loop advance, while other address components still reference external data directly.

Accordingly, output emission is not established as reading either all external controls once or all of them afresh for every use. Output writes that alias later-read data can matter.

After loop exit, the current output displacement is replaced using a carried displacement and external adjustments. A signed termination predicate follows.

When it selects return, the result is zero immediately. No subsequent input preparation or later dependency call occurs on that path. Earlier state and output writes remain effective.

### Subsequent input preparation

If processing continues, a control-word predicate selects one of two paths. Before that selection, an external value is shifted right by 28 and the result is carried into later control and loop arithmetic; it is not recomputed at every later use.

**Direct byte-table path:** Input-like bytes are normalized, used in position-dependent byte lookups with a 256-byte stride, and written to temporary input-state storage.

**Expanded word-table path:** Normalized input bytes select four-byte entries using 2,048-byte and 1,024-byte selector strides plus four-byte entry scaling. Selected words are stored in expanded temporary storage, combined through nested loops, and converted into bytes in temporary input-state storage.

Computed extraction shift counts are masked to eight bits. That does not prove that every resulting count is below the 32-bit operand width. Target behavior for larger counts remains **documented_only**.

The two preparation paths are alternatives. Their mathematical equivalence and exact iteration counts are not established.

### Companion selection, combination, and continuation

A further signed predicate selects either:

- The saved four-word state from before output emission; or
- A separately prepared temporary companion state.

The latter is prepared either through position-dependent byte-table reads, including normalization, or through F-d2332752ccd0. That call receives a source-like address, an opaque 32-bit argument, and a temporary destination.

Input-state preparation precedes this call. The caller does not visibly repeat preparation afterward. No dependency guarantee protects the prepared state or external controls from mutation.

The prepared input words and selected companion words are combined in four ordered four-byte stores at byte offsets A, B, C, and D. The first three writes occur within the selected branch; the fourth follows using that branch’s companion region.

The combined state is then mixed with context-record words and written into four word locations in the byte-addressed working state. During reseeding:

- The four carried destination pointers are rebound to those locations.
- A carried displacement is assigned the current displacement plus 16.
- The transformed-byte destination is rebound to a carried buffer address.

A signed predicate using a newly read context field selects another substitution/output cycle or further table-driven setup.

The latter derives new word-table bases with 1,024-byte multipliers, prepares intermediate state, replaces the four explicit argument roles, and returns to the outer continuation. No general termination guarantee is established.

## Side effects

Established effects include ordered byte and four-byte writes to destinations, intermediates, working state, saved state, preparation storage, and output storage; carried pointer and displacement changes; and conditional dependency calls.

External-data reads are behaviorally significant. Some are reacquired between writes or after a call; others remain carried snapshots. Neither whole-phase hoisting nor unconditional reloading is established as equivalent.

No direct allocation, release, ownership transfer, or temporary-state clearing is visible. This observation does not constrain allocation, release, or ownership effects inside F-d2332752ccd0.

The operation is not transactional. No rollback of completed writes is shown.

## Dependencies

### F-d2332752ccd0

Two conditional three-argument forms are visible:

| Call point | Established argument relationship |
|---|---|
| After saved-state stores, before output emission | First and third arguments are equal. |
| During temporary companion preparation | Source-like address, opaque 32-bit value, temporary destination. |

Argument semantics, return behavior, access extent, overlap support, global effects, and ownership behavior are **documented_only**.

The calls must retain their ordering relative to surrounding writes and reads. In particular, the first call is followed by an explicit initializer reload; the second occurs after input preparation and before companion-word combination.

### External data and environment

Table contents, context contents, external adjustments, and implicit entry state determine exact outputs and reachable paths. Read sites do not establish immutability. Any guarantee of stable external data must come from the environment, not this function.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Eight-bit normalization

For a reached normalized byte read:

| Loaded unsigned byte | Normalized value |
|---:|---:|
| 0 | 218 |
| 37 | 255 |
| 38 | 0 |
| 255 | 217 |

The normalized value enters further index construction. For a word-table lookup, the resulting full index—not necessarily this normalized value alone—is multiplied by four.

### Substitution narrowing

If the selected substitution-table byte is 0, 1, 2, or 255, the stored byte is respectively 122, 251, 124, or 249.

These examples constrain the final narrowing, not which table entry is selected.

### Routing and overlap

With disjoint storage, store 7 reads position J and writes position O; store 15 reads position O and writes position J.

If an earlier destination write aliases a later source, lookup entry, or external adjustment, later behavior must reflect the applicable later read or carried snapshot. A snapshot permutation is not an acceptable unconditional replacement.

### Adjustment snapshots

If an external adjustment changes after store 6 but before the next group’s captures, stores 8–12 use their newly captured group values. A change after those captures does not itself refresh the carried raw, complemented, or plus-one values.

The exact table entries remain conditional on the other operands.

### Dependency-modified initializer

If the pre-emission call is selected, returns normally, and changes the external output initializer, the caller reloads that storage before evaluating the output loop. If the call is skipped, the earlier initializer snapshot is retained.

This criterion does not constrain other dependency effects.

### Return and invalid storage

If the post-emission termination predicate selects return, the result is zero with prior writes preserved and no subsequent preparation.

If a reached address is invalid, no defined error result or recovery is established. Zero is not specified as an invalid-storage response.

## Uncertainties

The following remain **documented_only**:

- Complete entry-state initialization and calling convention.
- Numerical external values, logical offsets, and table contents.
- Exact loop bounds, output counts, supported sizes, and termination.
- Buffer capacities, valid overlaps, alignment, and byte order.
- Target signed-overflow and large-shift behavior.
- Numerical meaning of unresolved combination and index expressions.
- Equivalence of alternative preparation paths.
- Dependency effects, including global mutation and memory ownership.
- Reentrancy, concurrency behavior, and fault behavior.
- Algorithm identity and security properties.

Unknown external values do not make the eight-bit normalization, literal scaling factors, or observed snapshot/reload boundaries unknown.

## Evidence

This contract is based solely on the supplied static representation and opaque dependency mapping.

Direct evidence establishes access widths, context offset, literal strides, byte normalization, sixteen-store routing, substitution narrowing, ordered state updates, external-data capture and reread boundaries, two conditional call forms, the post-call initializer reload, continuation structure, and the sole visible normal return of zero.

The supplied material does not establish dependency implementation, complete entry setup, external-data values, or runtime behavior. No runtime tests, traces, or executable checks have been performed.
