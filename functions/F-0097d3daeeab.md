<!-- Trusted provenance: F-0097d3daeeab; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0097d3daeeab

## Purpose

F-0097d3daeeab performs a stateful, table-driven transformation using byte substitutions, four-word combinations, context records, retained intermediate state, optional dependency calls, and positional output translation. Continuation paths prepare another input region and either repeat substitution processing or rebuild table-driven working state.

The supplied static representation establishes access widths, store order, selected capture boundaries, address strides, and control-flow relationships. It does not establish a complete independently callable interface: execution consumes substantial incoming state beyond the four declared arguments, including values used before any visible initialization.

A block-oriented encoding or cryptographic transformation is **inferred intent**, not an established algorithm identification. No cipher mode, security property, standard format, or fixed processing length is established.

The sole explicit normal return is the 32-bit value zero. It follows output translation and a completion decision; it is not an established validation or success-status convention.

## Interface

### Declared arguments and additional state

The visible interface has four 32-bit arguments.

| Argument | Established initial use |
|---|---|
| First | Base address for indexed 32-bit table reads. |
| Second | Another base address for indexed 32-bit table reads. |
| Third | Arithmetic component of an index through the second argument. |
| Fourth | Unsigned arithmetic input affecting table addresses and fetched values. |

These roles are mutable. Table-driven rebuilding replaces the argument values before a subsequent outer pass.

Additional incoming state supplies:

- A context address with a 32-bit field at byte displacement 244 and records addressed with a 16-byte stride.
- A byte-addressed working-state region and a separately word-indexed working region.
- Four writable word destinations.
- A current byte-destination base, substitution-table base, output region, and positional translation tables.
- Input storage, expanded tables, input scratch, auxiliary scratch, and retained-state storage.
- Current and saved positions, bound-related values, and branch-control storage.
- Dependency arguments and external numeric data.
- Intermediate arithmetic values consumed before visible assignment.

The current byte-destination base is distinct from the working-state base. Their storage may overlap, but equality is not established.

A supplied address used as both the first and third arguments of the pre-output dependency call also becomes the current byte-destination base after next-input preparation. This transition occurs whether that dependency was called or skipped.

### Layout terminology

Selectors **A through P** name observable offset roles, not source identifiers. Their numeric values are unavailable. Different labels do not guarantee different addresses, consecutive offsets, or non-overlapping accesses.

Selector units depend on the region:

- Working-state byte selection: byte displacement.
- Working-word selection: word index, scaled by four.
- Context fields and packed scratch words: byte displacement.

The principal working-word indices are A, B, C, and D. Their corresponding context-word displacements are A, E, I, and M.

### Preconditions, output, and ownership

Every effective address must designate accessible storage of the required width. This applies to addresses derived from signed values, external numeric data, previous stores, and dependency effects. No visible null, bounds, alignment, or overflow validation enforces these requirements.

Required sizes, initialization, alignment, and storage lifetimes are **documented_only**. Normal termination is not established.

No ownership transfer, allocation, release, or retention policy is established. Direct operations perform reads and writes without visible allocation or release. Dependency ownership and lifetime effects are unknown.

## Behavior

### Widths and arithmetic

Byte accesses are 8-bit; word accesses and principal arithmetic are 32-bit.

A recurring byte adjustment adds 218 to an unsigned byte and keeps the low eight bits. Thus 38 becomes zero, and 255 becomes 217. Subsequent address arithmetic is not necessarily confined to the byte range.

Word combinations use addition, negative multiples, negation, bitwise operations, and shifts. A recurring family combines adjusted operands through their sum and the bitwise OR of separately biased negative doubles. Biases differ between sites. A universal exclusive-or interpretation is not established.

Signed interpretations affect sign predicates and arithmetic right shifts. Unsigned right shifts are logical. Some variable shift counts are reduced to eight bits without a visible restriction below 32; oversized-shift behavior is unresolved.

A 32-bit bit-vector account describes much of the visible dataflow. It does not establish portable signed-overflow or invalid-shift behavior for another implementation language.

### External numeric data and capture boundaries

External numeric data influences addresses, arithmetic biases, counters, branch decisions, and positions. Its contents and mutability are unavailable.

This contract distinguishes these roles:

- **Substitution datum:** external data used in substitution addressing and rebuilding.
- **Mixing data:** biases and related word-combination terms.
- **Output initializer:** external value supplying the output counter.
- **Output address datum:** external data used in output addressing and advancement.
- **Position-adjustment data:** external terms used when replacing the current position.

Roles do not imply independent storage or unequal values.

A captured value persists until visibly replaced. Later explicit reads are distinct observations, not interchangeable with an earlier capture. Stores may affect external numeric data through overlap. Dependencies have no established global-state preservation guarantee.

Significant boundaries include:

- Context-loop initialization, condition evaluation, and advancement contain separate external reads.
- A shifted mixing value captured during the first working-word recomputation remains in use during later combinations.
- Sixteen substitutions use three capture groups, not one numeric-data snapshot.
- New mixing captures after the third post-substitution update feed the fourth update and retained-state writes.
- The output initializer is captured before the optional dependency decision and reloaded if that call executes and returns.
- Output iterations retain a complemented address datum and a signed-shift-derived term while also explicitly rereading numeric data.
- Input preparation captures a loop initializer and a signed upper-bit shift used later in expanded-table processing.
- Rebuilding captures a complement of the substitution datum before replacing table bases. That complement survives the first rebuilt working-word store and remains an input to addressing for the next word.

Separate statements establish sequencing. The order of independent reads within one expression is not established.

### Entry and context-controlled mixing

The outer loop begins unconditionally. Before its context-controlled loop, execution updates working-word C using an incoming intermediate and a table read through the second argument. It then updates working-word D through combinations involving four byte-selected table values.

These updates are not complete initialization: existing working bytes, addresses, selectors, and intermediates are consumed.

The context loop uses the context field at displacement 244 in an arithmetic sign predicate. Its first check may exit immediately, but only after the entry updates.

Each executed iteration writes four destination words in order:

| Destination order | Working-word index | Context displacement |
|---:|---|---|
| 1 | A | A |
| 2 | B | E |
| 3 | C | I |
| 4 | D | M |

The context record has a 16-byte stride. Its counter-dependent base is calculated once for that iteration before these writes. Destinations are not established to be disjoint.

Four working-word recomputations follow:

| Working-word index | Working-state byte selectors |
|---|---|
| A | A, F, G, H |
| B | E, J, K, D |
| C | I, N, C, L |
| D | M, B, O, P |

Each combines four word-table contributions with site-specific arithmetic adjustments. The counter then advances using external numeric data. A unit increment and fixed iteration count are not established.

### Final context-record writes

On context-loop exit, all four destination words are written again in the same order.

Each record calculation separately rereads the context field and uses a record index equal to that field minus one, with a 16-byte stride. There is no common field snapshot for all four writes. A preceding destination store that changes the field can affect later record selection.

Zero, negative, or excessive field values are not visibly rejected. A zero field contributes a record index of minus one; safe access is not thereby established.

### Ordered byte substitutions

The substitution body executes sixteen byte stores through the **current byte-destination base**. Each reads a selected working-state byte, calculates a substitution address, fetches one byte, and stores the low eight bits of \(122-127t\), where \(t\) is the fetched byte.

| Store order | Destination selector | Working-state source selector |
|---:|---|---|
| 1 | A | A |
| 2 | B | F |
| 3 | C | G |
| 4 | D | H |
| 5 | E | E |
| 6 | F | J |
| 7 | O | K |
| 8 | L | D |
| 9 | I | I |
| 10 | J | N |
| 11 | G | C |
| 12 | P | L |
| 13 | M | M |
| 14 | N | B |
| 15 | K | O |
| 16 | H | P |

This mapping does not establish a consecutive sixteen-byte destination.

Substitution-address captures have three groups:

- **Stores 1–6:** After reading source A, execution captures the complement of the substitution datum and derives a value by XOR with `0xfffffffe`. Store 1 additionally reads the datum explicitly. Store 2 uses the derived capture minus one; stores 3–6 use it masked with `0xffffffe4`. The captures persist across these stores.
- **Stores 7–12:** After store 6, execution captures the datum, reads source K, separately rereads the datum for its complement, and separately rereads it for a plus-one capture. Store 7 includes another explicit datum read. Stores 8–12 use the designated captures.
- **Stores 13–16:** After store 12, the same capture pattern occurs around source M. Store 13 includes another explicit datum read; stores 14–16 retain this group’s captures.

Separately captured complement and plus-one terms need not originate from the same datum value and cannot unconditionally be cancelled.

Each store precedes the next working-state source-byte read. Overlap with working state, substitution storage, or numeric-data storage can therefore alter later observations. A simultaneous substitution is not equivalent in general.

### Post-substitution working and retained state

Four working words are updated after the substitutions.

The first three updates reuse the complement and plus-one captures preceding store 13 in their context-record addressing. Each calculation separately rereads the context field.

After the third update, execution captures a right-shifted mixing value and an XOR-derived value using `0xfffffffe`. The fourth update uses these newer captures. Four retained-state words are then written at byte displacements A, E, I, and M.

These context-record expressions are not uniformly identical to the earlier field-minus-one expressions. Equivalence is not established.

### Optional dependency and output translation

A control-word read contributes to an arithmetic predicate selecting whether to call F-d2332752ccd0.

The output initializer is read before that decision. At this call site, the dependency receives the same supplied address as its first and third arguments and a supplied 32-bit middle argument. No returned result is visibly consumed.

If the call executes and returns, the output initializer is explicitly reloaded. Otherwise, the earlier capture supplies the initial output counter.

The output loop checks its predicate before each translation. An executed iteration:

- Reads a byte through the current byte-destination base.
- Uses that byte in a lookup with a position-dependent 256-byte stride.
- Writes one byte into the output region using the current position and numeric adjustments.
- Advances its counter using captured address-related terms.

There is no established sixteen-iteration bound or guarantee that lookup arithmetic stays within one 256-byte row.

After the base transition described below, these source-byte reads use the replacement base. They do not automatically return to the incoming base.

### Completion and next-input preparation

After output translation, execution replaces the current position using the saved position and explicit position-adjustment data. A bound-related sign predicate either returns zero or continues.

Continuation prepares input through one of two branches:

- **Direct translation:** Position-dependent input bytes pass through tables with 256-byte positional strides into input scratch.
- **Expanded-table processing:** Input bytes select 32-bit entries with visible 2,048-byte and 1,024-byte table strides. Word scratch receives these entries, undergoes repeated combinations, and supplies shifted byte portions to input scratch.

Exact bounds and complete dimensions are unresolved. Expanded processing reuses a previously captured signed upper-bit shift while other terms explicitly reread numeric data.

Another predicate selects retained state or separately prepared auxiliary scratch. Auxiliary preparation either translates auxiliary bytes or calls F-d2332752ccd0 with an auxiliary source, supplied middle argument, and auxiliary scratch destination.

Three input-scratch words are combined with selected auxiliary words within the branch; the fourth combination follows on the common path. Explicit numeric-data reads after a dependency call are not established to equal pre-call values.

### Working-state writes and byte-base transition

Prepared input words are combined with context values and written into working-state storage. The visible order is consequential:

1. The first working-state word is stored.
2. The second destination is redirected into working-state storage, and its context-word contribution is read and adjusted.
3. The saved position becomes **current position plus 16**.
4. The second working-state word is stored.
5. The third and fourth destinations are redirected and their working-state words are stored.

The saved-position assignment precedes the second store and its later input-scratch and numeric-data reads. It is not an increment of the previous saved position.

After all four stores, execution calculates context-related inputs to the final repeat predicate. It then **unconditionally replaces the current byte-destination base** with the supplied address used as both the first and third arguments of the pre-output dependency call.

This replacement occurs before evaluating the repeat predicate and survives either outcome:

- If the body repeats immediately, its sixteen substitutions use the replacement base, and subsequent output-source reads use it.
- If the body exits to table-driven rebuilding, rebuilding does not visibly restore the incoming base. Later substitutions and output-source reads still use the replacement base.

The replacement is independent of whether the optional pre-output dependency call actually executed. It redirects a base; it is not a buffer-copy operation.

### Table-driven rebuilding

When the substitution body exits, execution reads working-state source A, captures the complement of the substitution datum, and then begins replacing table bases.

Rebuilt bases use a supplied table region and selector-scaled 1,024-byte displacements. The first rebuilt working-word calculation combines contributions associated with sources A, F, G, and H and writes working-word A.

The captured complement participates in that calculation’s address arithmetic and value adjustments. It is **not refreshed by the working-word A store**.

After that store, rebuilding reads further working-state bytes. Addressing for the next working word, B, still uses the retained complement for its first table contribution. Other address and combination terms explicitly read external numeric data.

Consequently, if the working-word A store aliases the substitution datum or other numeric storage:

- The retained complement still represents its earlier capture.
- Later explicit reads may observe changed data.
- Neither a full refresh nor a wholly unchanged numeric snapshot is equivalent in general.

Rebuilding completes working-word B and prepares contributions and argument roles for the next outer pass. Entry processing then completes the visible C and D updates before the next context-loop decision.

## Side effects

Established direct effects include ordered word stores, sixteen ordered substitution stores per body execution, output-byte writes, scratch and retained-state updates, position changes, destination redirections, table-base replacement, and the unconditional byte-destination-base transition.

There is no visible rollback, clearing, direct allocation, release, logging, or external I/O. An invalid access or non-returning dependency may occur after earlier effects.

Aliasing is unchecked. Word-access atomicity and concurrent memory-order guarantees are not established. Sequential overlap can affect context fields, working bytes, lookup data, and external numeric data.

## Dependencies

### F-d2332752ccd0

| Call site | Established argument relationship |
|---|---|
| Before output translation | First and third arguments are the same supplied address; middle argument is supplied as 32 bits. |
| Auxiliary preparation | Auxiliary source, supplied 32-bit middle argument, auxiliary scratch destination. |

Transformation semantics, sizes, alignment, overlap support, ownership, allocation, release, retention, failure signaling, termination, and global-state effects are **documented_only**.

No returned result is visibly checked. The explicit output-initializer reload establishes caller behavior, not dependency preservation of other state.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Immediate context exit:** If the first context-loop predicate selects exit, working-word C and D entry updates have already occurred. Iteration writes are skipped, but final context-record writes still follow.

2. **Context-field aliasing:** If the first final destination store changes the field at displacement 244, the second final record calculation uses a fresh field read.

3. **Substitution capture retention:** If store 1 changes the substitution datum, stores 2–6 retain their earlier complemented and XOR-derived terms.

4. **Independent reads:** If the datum changes between captures preceding store 7, later addressing can combine terms from different versions. No common snapshot may be substituted without additional preconditions.

5. **Byte reduction:** A fetched substitution byte of zero produces 122; one produces 251 after reduction to eight bits.

6. **Selector order:** The seventh substitution targets O from source K; the fifteenth targets K from source O. Their ordering must remain observable under overlap.

7. **Dependency reload:** If the pre-output call changes the output initializer and returns, output translation starts from its reloaded value. If skipped, the earlier initializer remains in use.

8. **Saved position:** With current position 48, the saved-position assignment produces 64 under the 32-bit interpretation, regardless of its previous value. That assignment precedes the second working-state store.

9. **Immediate repeat after redirection:** If incoming and replacement byte bases differ and the final predicate repeats the body, the next substitution destinations use the replacement base.

10. **Exit after redirection:** If the final predicate instead selects rebuilding, the replacement base remains current. Subsequent output-source reads are not permitted to use the incoming base merely because rebuilding occurred.

11. **Redirection without a call:** Skipping the pre-output dependency does not suppress the later byte-base replacement.

12. **Rebuilding alias:** If the first rebuilt working-word store changes numeric storage, the next word’s applicable address calculation retains the earlier complement while explicit numeric reads may observe the change.

13. **Completion:** If the completion predicate selects return, current-pass output translation has finished. Next-input preparation and its later base transition do not occur before that zero return.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, initialization, and incoming-state requirements.
- External numeric values, mutability, storage relationships, and aliasing.
- Selector values, uniqueness, alignment, and region extents.
- Exact lookup-address reductions, loop bounds, increments, and termination.
- Byte order for word-to-byte observations.
- Invalid-access, signed-overflow, and oversized-shift behavior.
- Dependency semantics, failures, ownership, and global-state effects.
- Algorithm identity, intended processing unit, and security properties.

These unknowns do not erase the established store order, capture boundaries, initializer reload, saved-position placement, or persistent byte-base transition.

## Evidence

Established behavior derives solely from the supplied static representation: access widths, literal address strides, ordered stores, capture and reload boundaries, branch relationships, two dependency call sites, base redirection, rebuilding dataflow, and the explicit zero return.

The declaration does not account for all state consumed before assignment. External numeric-data contents and dependency bodies are unavailable.

The block-transformation interpretation is inferred intent only. No runtime tests, execution traces, memory observations, or known-answer comparisons have been performed.
