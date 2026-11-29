<!-- Trusted provenance: F-b0eab39d9aef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b0eab39d9aef

## Purpose

F-b0eab39d9aef performs state-dependent, table-driven processing. Each iteration selects one of two activities:

- Preparing a block from source data, context records, lookup tables, and auxiliary or retained data.
- Emitting one byte from a current byte source through a position-dependent lookup table.

Strict alternation is not established. Neither a fixed number of emissions between preparations nor eventual progress toward termination follows from the available predicates and missing global values.

Block-oriented processing, possibly cryptographic, is inferred intent. Algorithm identity, direction, mode, padding, and security properties are not established.

The sole visible normal return is the 32-bit value zero, reached through a guard near the beginning of block preparation. It is not an established success or failure code.

## Interface

### Explicit inputs and result

The visible interface has three 32-bit integer inputs:

| Input | Established role |
|---|---|
| First | Position-like state, incremented during emission and reset after preparation. |
| Second | Participates in the initial activity-selection predicate; subsequently replaced by the negated position-like state. |
| Third | Participates in the initial activity-selection predicate; subsequently replaced by an arithmetic and bitwise expression. |

Preparation is selected when the signed sum of the second and third states is negative; otherwise emission is selected. Arithmetic overflow semantics remain a target-level prerequisite.

The explicit inputs do not determine execution independently of ambient state.

### Ambient inputs and storage

Required incoming state includes:

- A block-position accumulator, source-data base, and bound-like value.
- Three mode-selector bases.
- A context base with a 32-bit field at byte offset 244.
- Position-dependent byte tables, word tables, and a final byte table.
- A prepared-block destination and final-output base.
- Auxiliary source data and auxiliary lookup tables.
- Temporary, saved, working, scratch, auxiliary, expansion, and retained storage.
- A current byte-source pointer and source-position offset.
- Opaque values passed to dependencies.
- Numerous 32-bit global values.

The representation does not establish how a caller supplies all this state or whether the visible entry is independently callable.

For distinguishing global-read lifetimes, this contract calls one repeatedly used global the **mapping global**, and another the **position global**. These are descriptive names, not declarations that either global is immutable.

### Offsets and layouts

Sixteen incoming offset values are designated **A–P**:

- A–D are repeatedly used as byte offsets for 32-bit word accesses.
- E–G additionally identify scratch-word slots.
- H–P supply other byte-selection and placement offsets.

Their values, distinctness, alignment, and ranges are unknown. They are not established as a permutation of 0–15.

The context contains an observed 32-bit field at byte offset 244. Context records are addressed with a 16-byte stride, with word accesses at A–D.

Scratch-word addressing uses four times the slot value. Thus scratch slot E and byte offset E are different addressing operations. Mode words are also selected using four times A.

The visible relative storage arrangement does not establish complete allocation sizes or disjoint regions. Arbitrary incoming offsets can cause accesses outside nominal block boundaries or into neighboring storage.

### Validity requirements

Every selected read must address readable storage; every selected write must address writable storage. Word accesses must satisfy the target’s alignment and access rules. Any value consumed without a preceding visible initialization requires valid incoming state or additional representation information.

There are no visible null, table-domain, capacity, or overlap checks. Unknown global values and offsets prevent unconditional buffer-size requirements.

No pointer ownership transfer is established.

## Behavior

### Activity selection and termination

Each iteration evaluates the signed activity-selection predicate. Preparation and emission both normally lead to a common state update and another selection.

The common update:

- Replaces the second state with the negation of the current position-like state.
- Replaces the source-position offset with a value derived from that position and a fresh position-global read.
- Derives the third state through further arithmetic, bitwise operations, and global reads.

These expressions must not be replaced with an assumed sixteen-emission schedule. Repeated preparations, repeated emissions, and nontermination are not excluded by the available evidence.

### Preparation boundary

Preparation first advances the block-position accumulator by 16. A guard then combines its negation, bound-like state, and globals.

If the guard is negative, the function immediately returns zero. The accumulator advance precedes that return. This path performs no subsequent acquisition, dependency call, prepared-block store, or emission.

The guard is not established as an ordinary length comparison.

### Source acquisition and saving

A 32-bit mode word is read at selector-base plus four times A. Its derived predicate selects inline acquisition or F-026d9bfbb983.

Inline acquisition traverses source positions derived from the advanced block position, a loop index, and globals. Each source byte is read as an unsigned 8-bit value and reduced by two modulo 256. Arithmetic and bitwise index calculations select a byte from a table with 256-byte position spacing. That byte is written to temporary storage.

The loop’s starting position, extent, and exact table domain depend on unavailable globals. Sixteen acquired bytes cannot be assumed solely from the block-oriented structure.

The dependency path calls F-026d9bfbb983 with:

1. Source-data base.
2. Advanced block position plus a global-derived displacement.
3. An opaque incoming value.
4. Temporary destination.

No result check follows.

After acquisition, the mapping global is captured. Four 32-bit transfers then copy temporary words into saved storage, in A, B, C, D order. These are ordered individual transfers, not an established atomic snapshot or general contiguous block copy. With overlap, an earlier write can affect a later read.

### Initial context combination

Four working words are produced in A, B, C, D order.

For each word, the context field at byte offset 244 selects a 16-byte-stride record. A word at the corresponding offset is combined with an acquired word through arithmetic and bitwise expressions.

The context field is read separately for these accesses. The evidence does not authorize replacing those reads with one cached field value.

Some global-derived values are cached, while other global occurrences are fresh reads. An exclusive-or interpretation is not unconditional: it would require additional facts about the globals and arithmetic.

### Conditional word-table processing

A predicate using the context field and globals determines whether a larger word-table stage runs.

When selected, this stage reads working bytes, reduces each by two modulo 256, computes indices, and reads 32-bit table entries. Bank bases are spaced 1,024 bytes apart.

Groups of entries are combined into scratch words. The scratch stores occur in slot order A, E, F, G.

A subsequent guarded loop combines scratch words with context records, writes working words in A–D order, and repeats table processing into scratch slots A, E, F, G. The record-selection state decreases by one per completed iteration. Missing globals prevent a fixed iteration count or conventional round schedule.

After the loop, another context record, selected using E with a 16-byte stride, is combined into the working words.

An intermediate value used in the first repeated lookup calculations lacks a visible preceding assignment. That path requires additional entry-state or representation information. Assigning it an assumed value is not justified.

If this larger stage is skipped, scratch storage is nevertheless consumed later. Its initialization is therefore a separate unresolved prerequisite.

### Prepared-block stores

Sixteen ordered byte stores are made to the prepared-block destination. Each operation selects a working byte, reduces it by two modulo 256, obtains a byte from the final table through an arithmetic index, and stores the low eight bits of 111 times that table value plus 95.

The visible source/destination relationship is:

| Store | Working source offset | Prepared destination offset |
|---:|---|---|
| 1 | A | A |
| 2 | H | E |
| 3 | I | F |
| 4 | J | G |
| 5 | B | B |
| 6 | E | M |
| 7 | K | P |
| 8 | L | J |
| 9 | C | C |
| 10 | M | O |
| 11 | F | I |
| 12 | N | L |
| 13 | D | D |
| 14 | O | H |
| 15 | P | K |
| 16 | G | N |

Each selected working-byte read precedes its corresponding final-table lookup, which precedes its prepared-byte store. There is no established snapshot of the working block or table across all sixteen stores. Aliasing can make earlier writes affect later reads.

Offset coincidence permits overwrites but does not establish which store determines the eventual byte. Later preparation stages and dependencies can also affect the same address through aliasing.

### Mapping-global capture lifetimes

The final-table address calculations distinguish cached values from fresh reads:

| Stores | Established mapping-global usage |
|---|---|
| 1 | Direct reads, not the earlier captured value. |
| 2–6 | Reuse the value captured before the saved-word copies. |
| 7 | Preceded by a fresh capture, but the store’s own index expression directly reads the global. |
| 8–12 | Reuse the capture made before store 7. |
| 13 | Preceded by another fresh capture, but the store’s own index expression directly reads the global. |
| 14–16 | Reuse the capture made before store 13. |

The earliest captured value survives the saved copies, initial context processing, and any selected word-table processing before its use in stores 2–6. Writes during those intervening phases do not replace that captured value merely because they alias the global’s storage.

The capture before store 13 also contributes to subsequent scratch processing. A position-derived value used by the auxiliary-selection predicate is formed between stores 8 and 9 using the earlier capture.

These lifetimes prohibit treating every occurrence as one stable constant. They do not establish an evaluation order among separate reads within a single expression.

### Auxiliary processing

After all sixteen prepared-byte stores, four scratch words are modified using a context record selected by A with a 16-byte stride.

A later predicate selects newly derived auxiliary data or retained data.

For newly derived data, another mode word selects between:

- Byte-table construction into temporary auxiliary storage, using 256-byte position spacing.
- Expansion of auxiliary bytes into table-derived 32-bit values, combination of intermediate words, and extraction of bytes into temporary auxiliary storage.

The expansion path uses 2,048-byte region spacing and 1,024-byte bank spacing. Extraction includes unsigned word shifts whose computed counts are masked to eight bits. That mask alone does not establish that every count is below 32; valid target semantics remain required.

Loop extents and exact indices depend on globals.

The selected contribution is read as words at A–D and combined into scratch slots A, E, F, G, in that order. The final scratch result is calculated and then stored after the branch rejoins.

There is no second visible set of prepared-block byte stores from these modified scratch words. A direct replacement of the already prepared block is therefore not established. Effects through aliasing remain possible.

### Optional dependency and retention

A final mode word and position-global reads produce two derived 32-bit values. The optional-call predicate tests whether the bitwise union of their opposite differences is signed-nonnegative.

**Under wrapping 32-bit arithmetic, this predicate is exactly equality of the two derived values.** For unequal values, at least one opposite difference has its sign bit set. A difference of \(2^{31}\) makes both differences negative and does not create an exception.

This equivalence does not establish an ordinary zero test of the original mode word. The compared values contain global-dependent arithmetic, shifts, and separate global reads.

When equality holds, F-d2332752ccd0 receives:

1. Prepared-block address.
2. An opaque incoming value.
3. The same prepared-block address.

Its result is ignored.

After the call returns, or immediately if it is skipped, four saved words are transferred to retained storage in A, B, C, D order. These transfers read saved storage at that time; preservation across the dependency is not guaranteed.

The position-like state is then reset through a position-global expression, and the current byte-source pointer becomes the prepared-block pointer.

### Byte emission

Emission produces one mapped output byte.

First, a saved output-position calculation combines the block-position accumulator, the current position-like state, and a position-global read. The position-like state is then incremented.

Next, a source byte is read through the current byte-source pointer and the existing source-position offset. It is reduced by two modulo 256.

The output operation maps that byte through a table with 256-byte source-position spacing and stores the selected byte at the output base plus the saved position calculation plus another position-global read.

The two position-global contributions have different lifetimes. The first is captured before the increment and source-byte read; the later contribution is read in the eventual output expression. They cannot be replaced unconditionally by twice one stable value.

The table value must be obtained before its output store, but the supplied expression does not establish a total order among the destination calculation and all right-hand-side reads.

Only the common iteration update replaces the source-position offset. The first emission after arbitrary entry therefore depends on its incoming value, not just the first explicit input.

## Side effects

Established direct effects include:

- Advancing block-position state before the preparation guard.
- Writing temporary, saved, working, scratch, auxiliary, expansion, and retained storage.
- Performing sixteen ordered prepared-byte stores on each preparation reaching that phase.
- Performing one output-byte store per emission.
- Updating position-like state, selection state, source-position offset, and current source pointer.
- Repeatedly reading context fields, mode words, tables, and globals, with the capture lifetimes described above.

No direct allocation, release, external I/O, or explicit named-global assignment is visible. Pointer-based writes may nevertheless alias globals or other input storage.

No synchronization, rollback, or recoverable memory-error protocol is established. A fault or dependency failure need not undo earlier writes.

## Dependencies

### F-026d9bfbb983

Conditionally receives a source base, derived position, opaque value, and temporary destination.

Its destination extent, transformation, overlap support, failure reporting, ownership effects, retained pointers, and global effects are unknown. Downstream initialization is a validity requirement, not an established guarantee of this dependency.

### F-d2332752ccd0

Conditionally receives identical first and third addresses identifying prepared storage.

Its transformation, mutation extent, in-place support, errors, ownership, and global effects are unknown. The caller visibly supplies overlapping arguments; this does not prove that the dependency supports them.

Neither dependency may be assumed to preserve globals, context, saved storage, retained storage, output storage, or memory lifetime.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Boundary return.** If preparation is selected and the post-advance guard is negative, the block-position accumulator advances by 16 and the function returns zero before acquisition or either dependency call.

2. **Acquisition dependency.** If F-026d9bfbb983 is selected and returns with all subsequently consumed temporary words initialized, saved-word transfers follow in A–D order without a caller-side result check.

3. **Final-byte arithmetic.** A final-table byte with bit pattern 0 produces stored byte 95; bit pattern 1 produces 206; bit pattern 2 produces 61 after eight-bit truncation.

4. **Coincident destinations.** If stores 2 and 14 address the same byte and preparation reaches store 14, store 14 writes over that address at that point. It determines the eventual byte only if no subsequent write affects the address, including stores 15–16, scratch or retention writes, and dependency effects.

5. **Cached mapping value.** If the mapping global changes after its pre-save capture, stores 2–6 still use the captured value in the specified index calculations. Direct reads and later captures are not required to match it.

6. **Optional-call equality.** Under wrapping 32-bit arithmetic, equal derived comparison values select F-d2332752ccd0. Derived values differing by \(2^{31}\) do not. Neither case alone identifies the original mode word as zero or nonzero.

7. **Emission read lifetimes.** If the position global differs between the initial saved-position calculation and the eventual destination calculation, those two observed values contribute separately. The source read occurs after the position increment and before the output operation.

8. **Retained contribution.** If retained data is selected, auxiliary construction is skipped and retained words are consumed. This does not require a new prepared-byte store from the resulting scratch values.

9. **Invalid address.** An invalid computed address has no specified checked error return. Earlier writes are not guaranteed to be reversed.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and ambient-state initialization.
- Global values, mutability, and permitted aliases.
- Offset values, alignment, distinctness, and buffer capacities.
- Word endianness and target access requirements.
- Signed-overflow, right-shift, and excessive-shift semantics.
- Initialization of scratch values on skipped-stage paths.
- The intermediate read lacking a visible prior assignment.
- Exact loop extents and branch meanings beyond established predicates.
- Dependency transformations, errors, ownership, lifetime, and preservation.
- Whether the visible representation contains a complete callable entry.
- Termination, progress, and any fixed preparation/emission schedule.
- Algorithm identity and security properties.

These gaps prevent unconditional numeric block vectors or a fully executable replacement contract.

## Evidence

Established evidence is static: explicit byte and word accesses, literal strides, branch structure, ordered stores, global captures and refreshes, dependency argument relationships, and the sole zero-valued return.

The optional-call equality equivalence is an arithmetic deduction conditional on wrapping 32-bit differences. It does not resolve missing globals or justify simplifying the original mode word to a zero test.

Block-processing and possible cryptographic purpose are inferred intent only.

No runtime tests, dependency executions, target-memory observations, or independent algorithm comparisons have been performed.
