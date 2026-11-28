<!-- Trusted provenance: F-e89c7e408cde; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e89c7e408cde

## Purpose

F-e89c7e408cde performs a stateful, table-driven transformation using byte substitutions, four-word combinations, context records, optional auxiliary-buffer processing, and incremental output writes.

**Established static evidence:** execution includes nested processing cycles, position-dependent byte and word lookups, sequential state updates, two conditional call sites for F-d2332752ccd0, and an explicit normal return value of 32-bit zero on one completion branch.

**Inferred intent:** the sixteen-position transformations, four-word working state, and context records separated by sixteen bytes suggest a block-oriented cryptographic operation. The supplied material does not establish an algorithm, mode, security property, or conventional block-processing interface.

The apparent four-argument signature does not describe all required entry state. This contract therefore specifies visible behavior and its limitations rather than claiming a complete callable API.

## Interface

### Explicit inputs and inherited state

The apparent interface has four 32-bit arguments:

| Argument | Established role |
|---|---|
| First | Address base for indexed 32-bit table reads. |
| Second | Another address base for indexed 32-bit table reads. |
| Third | Arithmetic contribution to an initial table index. |
| Fourth | Unsigned contribution to initial indexing and word combinations. |

The first two argument roles are subsequently reassigned to table bases derived from another region.

Additional consumed entry state includes:

- A context address, including a 32-bit field at byte offset 244.
- Sixteen position selectors.
- Four destination-address roles for 32-bit results.
- Byte-state, working-word, saved-intermediate, input-scratch, auxiliary-scratch, expanded-word-scratch, and output regions.
- Input addresses, lookup-region addresses, processing offsets, an extent-related value, and mode-like fields.
- Global arithmetic and control words.

Several required values are consumed before this body initializes them. Their origin and complete calling convention are **documented_only**.

### Result, errors, and ownership

The only explicit normal return is 32-bit zero, reached after an output-transfer stage and an extent-related signed predicate. Zero has no established success/error interpretation.

No pointer, extent, selector, table-size, or output-capacity validation is visible. No distinct error return or recovery path is established. Arbitrary entry state need not terminate.

All executed accesses require valid readable or writable storage and target-compatible alignment. No allocation or explicit release is visible in this function. Neither that observation nor an ignored dependency return establishes ownership preservation, memory retention rules, or absence of dependency-side errors.

## Behavior

### Widths, arithmetic, and layout

Byte reads and stores are eight bits; word reads and stores are 32 bits. Address and index expressions have a 32-bit representation. Branches frequently interpret computed values as signed 32-bit quantities.

Word results and address arithmetic must retain the applicable 32-bit bit patterns. Unbounded arithmetic is not interchangeable with these operations. Explicit signed shifts must preserve their signed interpretation; signedness of other shifts is not established merely by the destination receiving their result. Portable behavior for signed overflow or unsupported shift counts remains unresolved.

Many lookup sites normalize a source byte \(b\) to

\[
(b+218)\bmod256.
\]

The sixteen-byte substitution stage converts each fetched byte \(s\) into

\[
(122-127s)\bmod256.
\]

Its stored bits do not depend on whether the fetched character is interpreted as signed before multiplication.

Four-word combinations contain sums, bitwise OR, doubled-and-negated operands, and control-word adjustments. They are not established to be XOR or any other named primitive.

Selectors are designated A through P for relationships only. Their values, distinctness, order, and range are unknown. A selector used directly is a byte displacement; a working-word access instead uses four times that selector.

| Region | Established layout feature |
|---|---|
| Context | Field at byte offset 244; selected records at sixteen-byte strides. |
| Working words | 32-bit accesses at four times selected positions. |
| Byte state | Byte reads and later 32-bit stores at selector byte offsets. |
| Byte-stage destination | Sixteen ordered byte stores at selector byte offsets. |
| Saved intermediate | Four 32-bit stores at byte offsets A, B, C, D. |
| Position-dependent byte tables | Position contributions with 256-byte strides. |
| Rebuilt word-table bases | Selector contributions with 1,024-byte strides. |
| Expanded lookup region | 2,048-byte and 1,024-byte contributions, plus four-byte element scaling. |

These strides do not establish allocation sizes, ordinary position ordering, or native byte order.

### Global reads and retained values

Global data is not one undifferentiated constant set. Meaningful roles include:

- A **substitution control word**, used directly and through retained complements, adjustments, and masks.
- Distinct **entry-path** and **record-path additive words**.
- Distinct **entry-path**, **record-path**, and **final-stage combination controls**.
- Lookup-index origin adjustments.
- Record-loop initialization, record displacement, and predicate controls.
- Output-loop, input-loop, extent, and continuation predicate controls.

These labels identify roles, not verified semantic meanings. Distinct named roles must not be equated without additional evidence.

The body mixes fresh global references with explicitly retained derived values. A retained value continues to influence later operations even if intervening stores alter its source global. Conversely, later direct references are not replaced by an earlier snapshot.

Ordering below describes sequencing established across operations and stores. It does not claim an evaluation order among separate reads contained within one expression where the representation does not establish one. Concurrent mutation and synchronization guarantees are also unknown.

### Initial working-state completion

The entry sequence completes two working-word results, storing first at working selector M and then at K. Each depends on multiple table reads and chained 32-bit combinations.

The M store precedes the subsequent accesses completing K. The entry sequence does not visibly initialize every working word later consumed.

### Repeated record processing

A record-loop control value is initialized from a global word. Each iteration tests a signed expression involving the context field at offset 244 and separately referenced predicate controls.

For an admitted iteration, one record base is derived using a sixteen-byte stride. Four results are stored in this order:

| Result order | Working selector | Record byte-offset selector |
|---|---|---|
| First | A | A |
| Second | E | B |
| Third | M | C |
| Fourth | K | D |

Each result uses the applicable working word, record word, additive data, and combination control. These are sequential stores, not an atomic four-word update. An early destination can affect a later record or working-word read if storage aliases.

Table-driven replacement of working words follows, in order A, E, M, K. Input bytes and lookup words are fetched as each replacement is constructed. No complete input snapshot is established.

Within this work, a right-shifted record-path combination control is retained across several intermediate combinations, including combinations for later working-word replacements. Other expressions still reference global controls directly. The retained shift result is not evidence that all subsequent references use its original source value.

The loop advance also references the record-path additive word and a signed-shift-derived adjustment. Its increment and termination cannot be assigned conventional round-count meanings without resolving those values.

After loop rejection, four further stores occur through the same destination roles. Each corresponding record address separately rereads the context field at offset 244 and uses that field minus one with a sixteen-byte stride. No preceding rejection of a zero field is visible.

### Sixteen-byte substitution and routing

The substitution stage performs the following ordered byte operations:

| Store | Source selector | Destination selector |
|---|---|---|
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

Each row reads a source byte, obtains a lookup byte, transforms it, and stores the destination byte before the next row.

Lookup addresses contain normalized-byte arithmetic, masks, and substitution-control contributions. Their control-read boundaries are part of the behavior:

| Stores | Retained control-derived values | Additional direct reads |
|---|---|---|
| 1–6 | Before store 1, a complement is captured; its XOR with `0xfffffffe` supplies a retained trailing adjustment. Both persist through store 6. | Store 1 also directly references the substitution control in its lookup expression. |
| 7–12 | Before store 7, a raw control snapshot is captured. After that row’s source-byte read, a fresh complement and a separately read control-plus-one adjustment are captured. These values persist through store 12. | Store 7 additionally references the control directly in its lookup expression. |
| 13–16 | Before store 13, another raw snapshot is captured. After its source-byte read, another fresh complement and separately read control-plus-one adjustment are captured. These persist through store 16. | Store 13 additionally references the control directly in its lookup expression. |

Within stores 1–6, the complement supplies one lookup-address contribution throughout. The retained trailing adjustment supplies another. A separate contribution uses:

- A direct control reference for store 1.
- The retained trailing adjustment minus one for store 2.
- The retained trailing adjustment masked with `0xffffffe4` for stores 3–6.

Within stores 7–12, the refreshed complement and plus-one adjustment persist. Store 7 uses a direct control reference for the remaining contribution; stores 8–12 use the raw snapshot captured before store 7. Stores 13–16 have the analogous boundary: store 13 reads directly, while stores 14–16 use the raw snapshot captured before store 13.

Thus even a single group need not represent one coherent control-word value. The separately read raw value, complement source, plus-one source, and direct reference must not be assumed equal. Earlier byte stores may alias global storage read at later boundaries.

Likewise, overlapping source and destination buffers do not acquire snapshot semantics. A later source read can observe an earlier destination store.

### Context combination and saved intermediate

After substitution, four working words are updated in order A, E, M, K using context-derived word reads.

The first three record-index adjustments use the complement and plus-one adjustment retained from the refresh before store 13. Those values remain cached through the relevant updates; the context field is separately reread for each record address.

The fourth update instead uses a freshly formed shift-derived adjustment from the final-stage combination control. It must not automatically be assigned the same record as the first three.

Four saved-intermediate stores then occur at byte offsets A, B, C, D. Their values include the updated working words and the final shift-derived additive adjustment; they are not established to be unadjusted copies.

### Optional same-buffer dependency call

A signed predicate involving a supplied mode-like word and substitution-control expressions selects a call to F-d2332752ccd0.

The call receives the same supplied buffer address as its first and third arguments and another supplied value as its second. Its return value is unused.

The output-loop initializer is loaded from the record-path additive global before the conditional call and reloaded after the call when the call occurs. The pre-call value must not substitute for this explicit post-call reload. Other dependency effects remain unknown.

### Output transfer and completion

The output loop reads bytes from the byte-stage destination, performs position-dependent lookups, and stores bytes in the final output region.

Its lookup addressing includes a 256-byte positional stride. Destination addressing includes the current processing offset, loop-position contributions, and arithmetic adjustments.

Within each admitted iteration, a complemented lookup-control value and its signed-shift-derived adjustment are retained for both addressing and loop advance. Other loop-predicate controls are referenced again during subsequent tests.

The starting position and iteration count depend on unresolved controls. Sixteen-position work elsewhere does not prove sixteen output stores here.

After output transfer, the current processing offset is assigned from saved-offset state and global additions. An extent-related signed predicate then either returns zero or continues into preparation. There is no established initial empty-input guard.

### Preparation and interleaved state installation

Preparation first produces input scratch through either:

- Position-dependent byte lookups from supplied input storage; or
- Expanded word-table lookups, nested word combinations, and byte extraction into input scratch.

Loop bounds and extraction shifts depend on control data. The expanded path does not establish conventional dimensions beyond the visible strides.

A later predicate selects a second operand: saved intermediate, or auxiliary scratch. Auxiliary scratch is produced by byte lookups or by F-d2332752ccd0. Four input-scratch words are combined sequentially at byte offsets A, B, C, D.

Destination redirection and byte-state installation are interleaved, not completed as separate phases:

- After the initial read for the fourth input-scratch combination, the first destination role is redirected to byte state at A, before that fourth scratch update finishes.
- A context record base is formed using sixteen times selector A. The first context word is loaded and combined into the first byte-state store.
- The second destination role is redirected to byte state at B. The second context word is loaded.
- **After that second context-word load, saved offset is assigned current processing offset plus sixteen, before the second byte-state word store.** Scratch reads and arithmetic forming that store follow this assignment.
- The third destination role is redirected to byte state at C, followed by its context load and word store.
- The fourth destination role is redirected to byte state at D, followed by its context load and word store.

The record base is retained across these four loads, but the word loads themselves are separated by stores and pointer-state changes. No nonaliasing guarantee permits moving the saved-offset assignment after all four stores.

After the four stores, the context field at offset 244 is read for a continuation decision. The byte-stage destination is redirected to a supplied buffer before the predicate selects the next path.

One path repeats the byte-oriented cycle. The other rebuilds word-table bases using 1,024-byte selector strides, computes working words A and E, and prepares arithmetic state consumed by the next outer-cycle completion of M and K.

## Side effects

Direct writes affect output, byte-stage destination, working words, byte state, saved intermediate, and scratch regions. Destination-address roles, table bases, offsets, and loop-control state also change.

Writes are incremental. No rollback, transactional commit, scratch erasure, or output restoration is visible. Byte and word views overlap in several regions, making native byte order relevant.

No direct allocation, release, file operation, logging, or synchronization is visible. These effects through F-d2332752ccd0 remain unknown.

## Dependencies

### F-d2332752ccd0

Two three-argument call configurations are established:

| Configuration | Arguments | Subsequent caller behavior |
|---|---|---|
| Same-buffer | Supplied buffer, supplied value, same buffer | Return ignored; additive global explicitly reloaded. |
| Auxiliary-producing | Supplied auxiliary input, supplied value, local auxiliary scratch | Return ignored; later combinations read scratch words. |

The second argument is not established to be a length. The call shape does not establish copying.

**documented_only:** operation, argument interpretation, error reporting, initialization guarantees, overlap support, ownership, address retention, and modifications to globals or other reachable memory. A local scratch address has only the caller invocation’s established lifetime; dependency compliance with that lifetime is unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Eight-bit normalization:** source bytes 0, 37, 38, and 255 normalize to 218, 255, 0, and 217.

2. **Stored substitution bits:** fetched bytes 0, 1, 2, and 255 produce stored bytes 122, 251, 124, and 249.

3. **Cached versus refreshed control:** if store 2 changes the substitution control through aliasing, stores 3–6 retain their previously captured complement and trailing adjustment. The reads before store 7 can observe the modification.

4. **Distinct reads within a refresh:** if separate control reads before store 7 differ, stores 8–12 use the captured raw snapshot for one contribution and independently captured complement and plus-one values for others. A single replacement snapshot is not justified.

5. **Routing and overlap:** store 2 routes F to E; store 16 routes P to H. If an earlier destination aliases a later source, the later operation reads the modified storage.

6. **Rejected record loop:** rejection before the first loop body still leads to the four final combinations using separately read context-field-minus-one addresses, provided those accesses are valid.

7. **Repeated context reads:** a store aliasing the context field can change a later final-record address. Entry-time caching is not equivalent.

8. **Saved-offset interleaving:** during preparation, the first byte-state store precedes the saved-offset assignment; the second context-word load also precedes it; the second byte-state store follows it.

9. **Completion:** reaching the zero-return branch means the current output-transfer loop has already completed. This does not prove that the loop wrote any particular number of bytes or that zero denotes success.

10. **Dependency mutation:** selected dependency calls may change subsequently read state. The explicit post-call global reload must remain distinguishable from its pre-call load.

## Uncertainties

The following remain **documented_only**:

- Complete entry-state convention and safe external calling interface.
- Global values, mutability, and stability between distinct reads.
- Exact loop bounds, branch meanings, record counts, and termination.
- Selector validity, distinctness, alignment, and ordering.
- Table contents, allocation sizes, output capacity, and native endianness.
- Target behavior for invalid memory, unsupported alignment, overflow, and unusual shifts.
- Dependency semantics, ownership, retained addresses, errors, and shared-state effects.
- External validation or error translation.
- Algorithm identity and security properties.

The material does not establish general empty-input safety, in-place safety, bounded execution, or recoverable failure.

## Evidence

This contract uses static inspection of the supplied function representation only.

Established evidence includes access widths, literal strides, ordered routing and stores, explicit global caching and refresh boundaries, repeated context-field reads, interleaved saved-offset assignment and destination redirection, conditional dependency calls, and the normal zero return.

Cryptographic purpose is inferred intent only. Missing interface, data, layout, target, and dependency information remains unresolved.

No runtime tests have been performed.
