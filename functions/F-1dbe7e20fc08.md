<!-- Trusted provenance: F-1dbe7e20fc08; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1dbe7e20fc08

## Purpose

F-1dbe7e20fc08 performs a stateful, table-driven transformation with output progress advanced in 16-byte increments. Visible operations include four-word mixing, byte substitution and rearrangement, auxiliary-state processing, conditional dependency calls, and output serialization.

The supplied static representation does not establish a self-contained four-argument service. Execution also requires incoming machine state, populated contextual storage, external values, and previously established pointers. It does not establish a particular cipher, mode, input format, or standard-compatible result.

This contract distinguishes directly supported behavior from inferred intent and unresolved behavior. In particular, externally stored values are not treated as immutable constants: their explicit reads and the retention of previously computed values are part of the behavior.

## Interface

### Explicit arguments and result

The displayed boundary has four 32-bit arguments.

| Argument | Established role |
|---|---|
| First | Address used for indexed four-byte table reads. Replaced internally on an outer continuation path. |
| Second | Another address used for indexed four-byte table reads, also replaced internally. |
| Third | Another address used for indexed four-byte table reads, also replaced internally. |
| Fourth | Unsigned 32-bit value used in arithmetic, address formation, bitwise operations, and signed interpretations. Replaced internally on an outer continuation path. |

The sole visible normal return is the 32-bit value zero. There is no visible nonzero status return, preliminary validation result, or explicit graceful-error path.

### Required context and layout

Execution additionally depends on:

- Working-word and working-byte regions.
- Input staging and saved-input regions.
- Generated-byte and retained auxiliary-state regions.
- Word scratch storage.
- Temporary output and final output storage.
- A schedule base supporting 16-byte row addressing and a four-byte field at byte offset 244.
- Word tables selected using 1,024-byte strides.
- Additional word tables selected using 2,048-byte and 1,024-byte strides.
- Position-dependent byte tables with 256-byte row strides.
- Progress, continuation controls, branch controls, dependency arguments, and source and destination pointers.

These requirements do not establish additional public arguments or a complete callable ABI. Nominally separate regions are not proven disjoint.

For layout descriptions, sixteen incoming selectors are assigned semantic labels **A through P**. They are not assumed distinct or restricted to the range 0–15.

- A, B, C, and D select principal working words using four times the selector as a byte displacement.
- A, E, F, and G select word locations in several byte-addressed regions using the selector directly as a byte displacement.
- H through P provide other selected byte positions.

A word at a scaled selector and a word at the same unscaled selector are not interchangeable.

### External-value terminology

The following names identify storage roles, not source identifiers:

- **Primary control:** the external 32-bit value captured during temporary-byte production and read elsewhere during initial processing, continuation, and input preparation.
- **Round control:** a distinct external 32-bit value used during repeated word processing, generated-state processing, serialization, and some input lookups.
- **Lookup correction:** another external value directly referenced by temporary stores 1, 7, and 13.
- **Schedule field:** the four-byte field at schedule-base byte offset 244.
- **Predicate controls:** other externally stored values used in loop bounds, masks, arithmetic predicates, and continuation decisions.

Their values, writability, and stability are not supplied. A retained calculation derived from one of these values is distinct from a later read of its storage.

### Preconditions and ownership

Every selected address must support its observed one-byte or four-byte access. Context values must be initialized before use, and selected addresses must be valid under the execution model.

No visible bounds checking, null checking, alignment repair, allocation, or release establishes a safer fallback. No ownership transfer is established. Dependencies may impose further requirements, but their bodies are unavailable.

## Behavior

### Widths, arithmetic, and read ordering

Bytes are eight bits; working arithmetic and displayed addresses are 32 bits. Byte normalization adds 254 and retains the low eight bits, equivalent to subtracting two modulo 256.

Lookup addressing also uses unresolved arithmetic, complements, shifts, and bitwise combinations. Normalization alone does not establish that the resulting byte directly indexes a table.

Word mixing includes addition, subtraction, negative multipliers, complement, OR, XOR, AND, and signed and unsigned shifts. Branches inspect signed 32-bit results. The evidence does not justify replacing these expressions with ordinary XOR or identifying them with a standard algorithm.

Some shifts explicitly use signed interpretations. One extraction count is masked to eight bits, which does not prove a count below 32. Portable signed-overflow, address-overflow, and out-of-range shift behavior remain unresolved.

Ordering between successive visible stores and phases is established. Within a compound expression, the precise machine ordering of multiple memory reads is not established. Repeated external references therefore must not be silently collapsed into a single snapshot, but neither does this contract prescribe an unsupported instruction-by-instruction load order.

### Entry and schedule processing

Entry begins with table-driven computation using incoming state. It does not visibly initialize the complete context or load an initial input block from an explicit argument. The first visible principal working-word stores target B, then C, then D; earlier preparation of A is not established here.

A schedule-field read contributes to the initial repetition control. Each executed repeated pass selects a schedule row with a 16-byte stride and performs four pointer-directed word writes in A/B/C/D role order. The destination pointers are supplied through context; their equality to particular working-region addresses is not universally established.

These writes combine schedule words and working words. They are followed by byte-driven word-table processing and principal working-word updates. Later reads can observe earlier stores where addresses overlap. The repetition control decreases by one before the next test, but the exit predicate is not established as an ordinary comparison with zero.

After repetition, a terminal four-word write sequence occurs in the same role order. Its schedule row is selected using B. This does not establish a conventional final-round number.

### Temporary-byte production

Each output-production pass performs sixteen ordered byte stores. Each reads a selected working byte, normalizes it, calculates a lookup address, reads a table byte, and stores the low eight bits of 111 times that byte plus 95.

| Store | Working-byte source | Temporary destination |
|---:|---|---|
| 1 | A | A |
| 2 | H | B |
| 3 | I | C |
| 4 | J | D |
| 5 | E | E |
| 6 | B | M |
| 7 | K | P |
| 8 | L | J |
| 9 | F | F |
| 10 | M | O |
| 11 | C | I |
| 12 | N | L |
| 13 | G | G |
| 14 | O | H |
| 15 | P | K |
| 16 | D | N |

These are sixteen stores, not a proven permutation of sixteen distinct addresses.

The primary control has three separate capture points:

- Before reading the source byte for store 1, its current value is captured for stores 2–6.
- Before reading the source byte for store 7, it is captured again for stores 8–12.
- Before reading the source byte for store 13, it is captured again for stores 14–16 and subsequent processing.

Stores 1, 7, and 13 do **not** exclusively use the corresponding capture. Their address expressions directly reference primary-control storage and lookup-correction storage. Following stores instead use the captured primary value and derived arithmetic: stores 2–6 use a subtraction from one; stores 8–12 and 14–16 use a signed upper-bit-derived correction.

Consequently, an intervening aliased write can change a later direct external read without changing an already captured value. For example, store 6 may alter primary-control storage before the capture preceding store 7. Store 7 itself can then alter that storage while stores 8–12 continue using the value captured before store 7.

Multiple direct primary-control references within store 1, 7, or 13 are not proven to be one atomic snapshot. Actual mutability and intra-expression load ordering remain documented_only.

Before store 9, a progress-related value is computed using the capture preceding store 7. That retained calculation is not refreshed by the later capture preceding store 13.

### Schedule and auxiliary mixing

After all sixteen temporary stores, four principal working words are mixed with schedule words. This phase initially uses the primary-control capture preceding store 13 and values derived from it, rather than refreshing primary-control storage for every use.

The auxiliary-path predicate combines retained progress-related data with subsequently derived arithmetic. It must not be reduced to an ordinary block-position comparison without the external values.

One path constructs generated scratch bytes; the other reads retained auxiliary words.

Generated scratch construction has two alternatives:

- Position-dependent byte lookup from a separate source.
- Multi-dimensional four-byte table lookup, scratch-word accumulation, and byte extraction.

The word-table alternative uses 2,048-byte and 1,024-byte selection strides. Its loop extents and extraction shifts are unresolved.

Both auxiliary paths consume selected **four-byte words** from their respective byte-addressed regions. Replacing these with byte reads would change behavior. The final principal-word update is completed before the optional output dependency is considered.

### Optional output dependency and subsequent reads

A contextual word and round-control-derived arithmetic determine whether F-d2332752ccd0 is called. The decision precedes the call and is not reevaluated afterward.

The call receives temporary output as both its first and third arguments, with an unresolved contextual value second.

After the call, or immediately if it is skipped, four source words are read and copied into retained auxiliary storage in A/E/F/G order. These are post-call memory reads, not preserved pre-call word values.

Serialization preparation then freshly references round-control storage to form its initial loop position. Serialization subsequently references:

- Round-control storage for index adjustment, bounds arithmetic, destination adjustment, and lookup addressing.
- Separate external serialization-bound and predicate-mask controls.
- Temporary-output bytes and position-dependent output-table bytes.

Thus a dependency change to these external values or table contents can affect serialization. The round-derived call-selection calculation is not reused as a serialization snapshot.

Conversely, established contextual addresses, selectors, progress, and other previously computed values are not automatically reconstructed from external storage merely because the call returned. A table base already held in context remains that address unless affected through behavior not established here; bytes read from the table afterward are fresh reads.

### Serialization and continuation

Serialization uses temporary bytes and 256-byte-stride table rows to write final-output bytes. Within an iteration, a computed temporary position is retained for the temporary-byte access and table-row selection. Other expressions still directly reference round-control storage; sharing that computed position does not make every round-control use a shared capture.

Destination formation incorporates progress, the loop position, and round-control-related additive terms. The termination predicate depends on external values. Exactly sixteen contiguous output writes per pass are not proven.

After serialization, progress increases by 16, negative-progress state is updated, and a signed predicate using additional external controls is evaluated. If negative, the function returns zero without staging further input.

Completion is tested after output activity. No preliminary empty-request no-op is established.

### Continuing-input staging and post-dependency state

If continuing, a contextual word and fresh primary-control references select either position-dependent input lookup or F-026d9bfbb983.

The dependency receives an input-related base, current progress plus an external displacement, an unresolved contextual argument, and the staging destination. The displacement is read while forming the call argument; that already formed argument is not retroactively changed by dependency effects.

After either staging mechanism, four staging words are freshly read and copied to saved-input storage in A/E/F/G order. Associated retained-source pointers are redirected to those saved locations.

Four working-byte-region words are then updated in A/E/F/G order. Their schedule selections are **not** one captured row:

1. The A update reads the schedule field to select its schedule word.
2. After the A store, the E update reads the field again.
3. After the E store, the F update reads it again.
4. After the F store, the G update reads it again.
5. After the G store, path selection reads the field a fifth time.

All five reads follow staging and the four saved-input copies. Dependencies or preceding aliased stores can therefore affect the values observed. The earlier schedule-field read at initial repetition setup is not reused here.

Following F-026d9bfbb983, primary-control storage is freshly referenced in the staged-word and schedule-word adjustments. During the first update, a complement of twice a newly read primary value and a signed top-bit value from another primary reference are computed. Those two derived values are retained across all four updates. The later updates still directly reference primary-control storage for their word adjustments; they do not refresh the retained complement and sign.

For the first three updates, the staged-word adjustment precedes the selected schedule-word adjustment in the visible sequence. For the fourth, the schedule-word adjustment precedes the staged-word adjustment.

The subsequent path-selection calculation freshly references primary-control storage and external predicate controls, while also using the retained complement. It may repeat output production directly or enter the outer table-processing path.

The outer path rebuilds table bases with 1,024-byte strides, performs further state mixing, replaces the explicit table-address arguments and fourth argument, and returns to the beginning. Table bytes and words accessed there are subsequent memory reads, not snapshots preserved across either dependency.

## Side effects

Direct effects include ordered writes to working state, staging, saved input, scratch, retained auxiliary state, temporary output, final output, and progress-related state.

Aliasing is not excluded. A destination may overlap another source, a table, schedule storage, or external control storage. A preceding store can therefore alter a later read, while leaving an already computed value unchanged. No simultaneous four-word snapshot or immutable-input guarantee is established.

No rollback is visible. Earlier writes can remain effective if a later access faults or a dependency does not return normally.

No explicit allocation, release, I/O, synchronization, exception handling, or nonzero error reporting appears in the body. These observations do not constrain hidden dependency behavior.

## Dependencies

### F-d2332752ccd0

Conditionally receives temporary-output address, contextual value, and the same temporary-output address.

Its return value is not visibly consumed. Read/write extent, transformation, global effects, ownership behavior, allocation, and failure semantics are documented_only.

Post-call retained-word reads, serialization controls, temporary bytes, and output-table reads must be evaluated at their subsequent read points. Preservation of their pre-call contents is not guaranteed.

### F-026d9bfbb983

Receives input-related base, pre-call-computed progress-plus-displacement, contextual value, and staging destination.

The caller subsequently reads staging words, primary-control storage, schedule-field storage, selected schedule words, and path-selection controls. Its contract cannot be inferred to preserve those external objects.

Previously held contextual values and the already passed displacement are distinct from these later reads. No dependency return meaning or complete ownership contract is established.

### External storage

Control cells, schedule storage, and lookup tables are dependencies in their own right. Missing numeric values prevent determination of exact addresses, loop counts, branch outcomes, or complete output bytes.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Normalization:** source bytes 0, 1, 2, and 255 normalize to 254, 255, 0, and 253. This does not determine their final lookup addresses.

2. **Temporary arithmetic:** fetched bytes 0, 1, and 255 produce stored bytes 95, 206, and 240, respectively, after low-byte truncation.

3. **Capture survives a store:** if store 7 changes primary-control storage through aliasing, stores 8–12 still use the capture taken before store 7. Other aliased source changes can independently affect their results.

4. **Later capture sees changed storage:** if store 6 changes primary-control storage, the capture preceding store 7 observes the changed value, assuming no other intervening modification.

5. **Post-call output reads:** if F-d2332752ccd0 changes a later-read output-table byte or serialization control, serialization reads the changed storage. Its pre-call contents are not required inputs to that later computation.

6. **Five schedule selections:** if the A working-byte-region store changes the schedule field, the E update reads the changed field. The F and G updates and final path decision each perform their own subsequent field read.

7. **Mixed retained and fresh controls:** if an earlier working-byte-region store changes primary-control storage during continuing-input preparation, later direct word adjustments can observe it while the previously computed complement and sign remain unchanged.

8. **Completion timing:** a negative post-increment completion predicate returns zero after serialization and progress advancement, without further input staging.

9. **Invalid storage:** an inaccessible selected address has no established graceful-error result. Clamping, skipping, or returning a nonzero status would add unsupported behavior.

## Uncertainties

The following remain **documented_only**:

- True callable boundary and incoming-state initialization obligations.
- Numeric external values, selectors, and table contents.
- External-storage mutability and intra-expression read ordering.
- Exact iteration counts, output extent, and termination guarantees.
- Endianness and alignment requirements.
- Overflow and out-of-range shift semantics.
- Buffer capacities, permitted overlap, and selector distinctness.
- Complete dependency effects, ownership rules, and failure behavior.
- Initial value of a temporary consumed during repeated table addressing before a visible assignment establishes it.

**Inferred intent:** four principal words, substitution tables, schedule-like rows, and 16-byte progress increments suggest block-oriented processing. They do not establish an algorithm identity.

## Evidence

This contract derives from the supplied static representation and opaque dependency mapping. Supported observations include access widths, table strides, store ordering, explicit capture points, subsequent external references, five separate continuing-path schedule-field reads, dependency argument relationships, progress advancement, and the sole visible normal return.

No implementation access, dependency bodies, external-value definitions, or runtime observations were available. **No runtime tests have been performed.** No snapshot identifier is asserted.
