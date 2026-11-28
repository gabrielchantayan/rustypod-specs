<!-- Trusted provenance: F-217bd8dfc43a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-217bd8dfc43a

## Purpose

F-217bd8dfc43a performs a stateful, table-driven transformation across successive data positions. Its established behavior includes byte-selected word lookups, repeated four-word mixing, an ordered sixteen-store byte substitution/permutation pass, conditional calls to F-d2332752ccd0, output translation, and preparation of subsequent working states.

The apparent four-argument interface is incomplete: the supplied representation consumes additional incoming machine state. Unresolved global values prevent a complete numerical input/output specification, but do not erase the visible distinction between retained values and later global reads.

A block-oriented cryptographic transformation is **inferred intent**. Algorithm identity, mode, security properties, and conventional block-processing semantics are not established.

## Interface

### Arguments and return

The apparent interface exposes four 32-bit arguments:

| Argument | Established role |
|---|---|
| First | Address-like base for one family of word-table reads. |
| Second | Address-like base for another family of word-table reads. |
| Third | Arithmetic component of an initial word-table index. |
| Fourth | Unsigned additive adjustment to initial loaded words. |

Outer continuation replaces all four roles with newly calculated values. They are not immutable parameters throughout execution.

The only visible normal return is the 32-bit value zero. No returned buffer, processed length, or explicit error status is established. Termination is not guaranteed for arbitrary incoming state.

### Additional required state

Execution also depends on incoming:

- Context storage containing records at a 16-byte stride and a 32-bit field at byte offset 244.
- Byte-addressed working state and substitution destination.
- Word accumulator storage and four writable word destinations.
- Saved, input-preparation, auxiliary, and larger intermediate workspaces.
- Word-table and byte-table bases.
- Input/output bases, current and related positions, and termination operands.
- Control arrays selecting optional operations.
- Auxiliary source storage and opaque dependency arguments.
- Sixteen address/index offsets.

These roles do not establish separate allocations or nonaliasing.

### Position vocabulary and layouts

This document labels the sixteen incoming offsets **position 1** through **position 16**, according to the destination order of the substitution stores. These labels are not numerical byte offsets.

Their actual values are not supplied. They need not be consecutive, distinct, ordered, or restricted to 0–15.

The four principal lanes use:

| Lane | Context/workspace byte displacement | Accumulator word index |
|---|---|---|
| First | Position 1 | Position 1 |
| Second | Position 5 | Position 2 |
| Third | Position 9 | Position 3 |
| Fourth | Position 13 | Position 4 |

Accumulator indexing scales the selected index by four. Context and workspace lane accesses instead add the listed displacement directly before a 32-bit access. Interchanging these addressing forms changes behavior.

Visible table selectors include 256-byte position strides, 1,024-byte word-table row strides, and a larger collection using both 2,048-byte and 1,024-byte selectors. These strides do not establish complete table dimensions.

### Preconditions and errors

All reached addresses must support their actual byte or word access. No null, capacity, bounds, overlap, or alignment validation is visible.

No explicit error-handling path is established. Invalid addresses, unsupported alignment, dependency failure, and arithmetic exceptions have **documented_only** behavior. No rollback is visible.

## Behavior

### Numeric interpretation

Byte accesses are eight bits; word accesses and the apparent arguments are 32 bits. Selected state bytes are zero-extended, increased by 218, and masked to eight bits. This preparation wraps modulo 256.

Word expressions use arithmetic, complement, inclusive OR, XOR, and shifts. Many branches interpret a 32-bit result as signed and test its sign. Unsigned right shifts and shifts after signed interpretation must remain distinct.

Character-sized stores retain the low eight bits. The substitution output for a retrieved byte \(b\) is:

\[
(122-127b)\bmod 256.
\]

Signed versus unsigned interpretation of the retrieved character does not change that low-byte result.

The representation suggests 32-bit machine arithmetic. Complete overflow, exceptional arithmetic, and variable-shift semantics remain **documented_only**. Apparent XOR-like mixtures must not be simplified to XOR without the missing constant relationships.

### Initial preparation

Execution begins with reads and calculations, without preceding validation.

The first accumulator result combines an indexed word from an incoming table, a word through an incoming pointer, and lookups selected by working-state positions 3 and 8 through the first and second argument bases. It is stored at accumulator index position 3.

The next result combines lookups selected by positions 13, 2, 7, and 12, through two additional table bases and then the first and second argument bases. It is stored at accumulator index position 4.

The pointed word in the first preparation is referenced more than once; this contract does not replace those references with a single memory snapshot. Numerical results depend on unresolved globals.

### Repeated word mixing

A counter starts from a global read. Before each mixing body, the context field at byte offset 244 is read and a signed termination predicate is evaluated.

An admitted iteration selects a context record using an adjusted counter and a 16-byte stride. The four word destinations are written sequentially in lane order. Each write mixes its accumulator lane with the corresponding context word.

The accumulator is then recomputed in this order:

| Accumulator destination | Contributing state positions |
|---|---|
| Position 1 | 1, 6, 11, 16 |
| Position 2 | 5, 10, 15, 4 |
| Position 3 | 9, 14, 3, 8 |
| Position 4 | 13, 2, 7, 12 |

Each result combines four table-selected words. Address preparation and dereferences are interleaved; the table records contribution grouping, not an additional total read order.

The counter adjustment contains unresolved globals. It is not established to be a unit increment.

A global-derived right-shift result is retained across several later mixtures within an iteration. Consequently, this phase also cannot be treated as though every global-derived component were freshly read at every use.

### Final destination update

After the iterative mixing loop exits, another four sequential destination writes occur in lane order.

Each lane independently rereads the context field at offset 244 and selects a record using that field minus one, multiplied by 16. There is no single captured field value for all four stores.

Zero or negative field values do not cause explicit rejection. They may derive accesses before the nominal context base.

### Sixteen-store substitution/permutation

This phase executes at least once when reached. It reads selected working-state bytes, accesses a byte lookup table, applies the low-byte transformation above, and stores to the substitution destination.

| Destination positions, in store order | Selected state positions |
|---|---|
| 1–4 | 1, 6, 11, 16 |
| 5–8 | 5, 10, 15, 4 |
| 9–12 | 9, 14, 3, 8 |
| 13–16 | 13, 2, 7, 12 |

There is no complete state snapshot before the stores. An earlier destination write may affect later state, lookup, context, or global reads through aliasing.

#### Global reads and retained substitution components

For this schedule, **substitution-control global** names the unresolved 32-bit global repeatedly used in substitution address formation. It is a document label, not an additional input.

The following captures are established separately from the unknown numerical value of that global:

| Boundary | Established reads, captures, and later use |
|---|---|
| Before store 1 | The selected state byte is read first. The complement of a global read is retained. An adjusted component is derived from that retained complement by XOR with `0xFFFFFFFE`. |
| Store 1 | Its address uses both retained components and a separate direct reference to the substitution-control global. |
| Stores 2–6 | Their addresses reuse the first retained complement and adjusted component. Store 2 uses the adjusted component minus one in one address term; stores 3–6 use that component masked with `0xFFFFFFE4`. These terms are not fresh global reads. |
| After store 6, before store 7 | A direct global value is captured before the selected state-byte read. After that state-byte read, a complement is captured from another global reference, followed by a separately read global-plus-one component. |
| Store 7 | Its address uses the newly retained complement and global-plus-one component, together with another direct reference to the global. The earlier direct capture remains available for subsequent stores. |
| Stores 8–12 | Their addresses reuse the direct value, complement, and global-plus-one captures established at the store-7 boundary. They do not refresh those components for each store. |
| After store 12, before store 13 | The same pattern is repeated: direct global capture, selected state-byte read, separate complement capture, then separate global-plus-one capture. |
| Store 13 | Its address uses the newest complement and global-plus-one captures and another direct global reference. |
| Stores 14–16 | Their addresses reuse the captures established at the store-13 boundary. |

Thus there are three capture groups, not one pass-wide global snapshot and not sixteen independently refreshed sets of components.

A write that changes the global after a capture does not retroactively change retained components. Conversely, a later direct reference is not contractually interchangeable with an earlier capture.

This schedule states the ordering exposed by separate operations in the supplied representation. It does not claim a total ordering among operands within one compound address expression, nor establish volatile or concurrent-access semantics.

### Post-substitution mixing and saved state

The accumulator receives four sequential lane updates using additional context words.

The first three updates reuse the complement and global-plus-one components captured before store 13. Their context-field reads remain separate. These retained components must not be recalculated from the substitution-control global after store 16.

Before the fourth lane update, a different mixing global is read and logically shifted right by one. That shifted value is retained, and an adjusted component is derived by XOR with `0xFFFFFFFE`. The fourth lane uses this newer pair rather than the substitution pair.

Four saved-workspace words are then written in lane order at byte displacements positions 1, 5, 9, and 13. Their additive adjustment uses the retained shifted value and its derived component. Other references to the mixing global in the surrounding mixture remain distinct from that retained shifted value.

### Optional call and output-loop seed

After saving the four words:

1. A selected control word is read and adjusted using the retained component.
2. The **output-seed global**, another unresolved 32-bit global, is read into the output-loop seed.
3. The optional-call predicate is evaluated using the control-derived value and direct substitution-control-global references.
4. If enabled, F-d2332752ccd0 is called.
5. On return from that call, the output-seed global is read again, replacing the earlier seed.

The call receives the same incoming buffer address as its first and third arguments, with an opaque second argument. Its result is ignored.

If the call is skipped, the output loop uses the pre-predicate seed capture. If the call returns, it uses the post-call replacement. These are not equivalent to an unconditional read after the branch, or to retaining the pre-call seed across the dependency call.

The dependency is not assumed to preserve globals or pointed storage.

### Output translation

The output loop evaluates its signed termination predicate before each body. Its exact iteration count is unresolved; sixteen preceding substitution stores do not prove sixteen output writes.

Each admitted iteration:

- Reads a byte from the substitution destination at a calculated displacement.
- Selects a position-specific byte-table region with a 256-byte stride.
- Writes the translated byte into the output region at the current data position plus calculated displacements.

Within each iteration, the source byte is read before a complement is captured from an output-translation global. A signed right-shift-derived component is then calculated from that capture. The retained components participate in the destination displacement, table addressing, and subsequent loop increment.

The lookup expression also directly references the output-translation global. That reference is distinct from the retained complement. An output write does not cause the increment to refresh the components captured earlier in that iteration.

The seed global is not reread merely because another output iteration begins. Loop control advances from the captured seed and subsequent calculated increments.

### Return decision and next-state preparation

After output translation, the current position is replaced using the related position and global values. A signed predicate then either returns zero or permits preparation of another state.

The return decision follows the output writes and precedes next-input preparation.

Continuation selects one of two input paths:

- **Direct translation:** input bytes at calculated updated-position addresses are translated through position-specific byte tables into an input workspace.
- **Expanded preparation:** input bytes select word tables using 2,048-byte and 1,024-byte selectors; intermediate words are stored and repeatedly combined; shifted word portions and character-sized arithmetic produce workspace bytes.

The counts, full index formulas, and extracted-byte arrangement remain **documented_only**.

Another predicate chooses an auxiliary source. One branch prepares an auxiliary workspace through byte tables or F-d2332752ccd0. The other uses the saved four-word workspace.

The input workspace is combined with that source through four sequential word updates at byte displacements positions 1, 5, 9, and 13. New working-state words are then derived from the combined workspace and a context record.

The function redirects the four word destinations into working-state storage, sets the related position to the current position plus 16, changes the substitution destination to an incoming buffer, and chooses between another substitution pass and outer preparation.

### Outer continuation

Outer preparation selects new word-table bases at 1,024-byte row spacing, computes the first two accumulator results, and replaces the four apparent argument roles.

Execution then returns to initial preparation. No independent outer-loop return is visible.

## Side effects

Established effects include:

- Ordered writes through four word-destination pointers.
- Accumulator, input-workspace, auxiliary-workspace, intermediate-workspace, and saved-workspace updates.
- Sixteen ordered byte stores per substitution pass.
- Conditional output byte writes.
- Changes to internal positions, selected bases, and destination pointers.
- Conditional dependency calls with ignored results.

The supplied body contains no explicit allocation, release, ownership transfer, locking, logging, or file access. This does not constrain effects of F-d2332752ccd0.

No input-preservation, overlap-safety, reentrancy, or thread-safety guarantee is established. Partial writes may remain after a fault, non-returning dependency, or nonterminating loop.

Aliasing can affect later reads, including direct global references. Retained scalar components remain captured values rather than automatic views of changed storage.

## Dependencies

### F-d2332752ccd0

Two conditional three-argument call sites are visible:

| Site | First argument | Second argument | Third argument |
|---|---|---|---|
| After saved-state preparation | Incoming buffer address | Incoming opaque value | Same address as first argument |
| Auxiliary preparation | Auxiliary source address | Incoming opaque value | Auxiliary-workspace address |

Both results are ignored.

Access direction, extent, error signaling, global mutation, allocation, release, pointer retention, and ownership behavior are unknown. Argument equality at the first site establishes neither a copy operation nor safe in-place behavior.

### Data dependencies

Results depend on context words, tables, workspaces, incoming offsets, position/control state, and unresolved global words. No consistency validation is visible.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Byte wrapping.** A selected state byte of 38 becomes index-preparation value zero after adding 218 and retaining eight bits.

2. **Substitution result.** A lookup byte of 1 produces destination byte 251; a lookup byte of 2 produces 124.

3. **Permutation.** With distinct valid offsets and nonoverlapping storage, stores 1–4 select state positions 1, 6, 11, and 16 respectively.

4. **Captured substitution components.** If store 1 changes the substitution-control global through aliasing, stores 2–6 still use the complement and adjusted component captured before store 1. Rebuilding those components from the modified global would violate the schedule.

5. **Later capture boundary.** If store 6 changes that global, the captures before store 7 use the subsequently read value. Reusing the first capture group for stores 7–12 would violate the schedule.

6. **Separate direct reference.** Store 7’s direct global reference is not specified as an alias for the direct value captured before its state-byte read. Those are distinct observations even where stable storage makes their values equal.

7. **Post-pass retention.** If store 16 changes the substitution-control global, the first three post-substitution lane updates still use the retained complement and global-plus-one components from the store-13 boundary.

8. **Dependency changes the seed.** If the optional post-save call executes and changes the output-seed global, the output loop begins with the value read after the dependency returns, not the earlier capture.

9. **Skipped dependency.** If that call is skipped, no replacement seed read is established. The pre-predicate capture remains the seed.

10. **Skipped mixing body.** If the initial mixing predicate terminates the loop, its iterative body performs no writes; the final four destination updates still follow.

11. **Return timing.** If position termination selects return, preceding output writes remain observable and next-input preparation does not occur.

12. **Aliased word destinations.** If two destinations identify the same word, the later store follows and overwrites the earlier one, subject to intervening alias-sensitive reads. Atomic or parallel replacement is not established.

13. **Zero context field.** Zero does not cause an explicit validation error or guaranteed no-op. Valid storage is still required for derived accesses.

## Uncertainties

The following are **documented_only**:

- Complete calling convention and validity of the apparent entry boundary.
- Global values and their numerical relationships.
- Exact numerical predicates, iteration counts, total extents, and termination guarantees.
- Actual position offsets and their distinctness.
- Complete table formulas, dimensions, and valid index ranges.
- Endianness, alignment requirements, overflow behavior, and exceptional-access behavior.
- Dependency semantics, ownership, retained pointers, and mutations.
- Concurrency and global-stability guarantees.
- Algorithm identity and intended security properties.

This document specifies the meaningful capture boundaries above, but **does not specify an exhaustive global-read schedule for every remaining compound expression and preparation loop**. That omitted schedule is a limitation of this document, not evidence that the source has no visible read/capture order.

In particular, unspecified scheduling here does not authorize global snapshotting, repeated refreshing of retained values, or arithmetic simplification. A complete execution-equivalence contract would additionally require those remaining read relationships and numerical prerequisites.

## Evidence

Established claims derive from the supplied static representation: byte and word widths, explicit strides and context offset, sequential stores, state-selector groupings, retained global-derived components, later direct global references, conditional seed replacement, dependency argument relationships, and the sole visible return value.

Cryptographic interpretation is inferred intent only. No dependency body, resolved constant listing, external implementation, or runtime trace establishes the unresolved behavior.

No runtime tests have been performed.
