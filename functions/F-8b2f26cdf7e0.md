<!-- Trusted provenance: F-8b2f26cdf7e0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8b2f26cdf7e0

## Purpose

F-8b2f26cdf7e0 initializes caller-supplied output storage, optionally expands its contents through byte recurrences, transforms selected output groups through word-table lookups, and invokes a final dependency.

Three initialization and expansion families are visible:

- Repeated initialization at calculated 16-byte strides, without a subsequent recurrence in that family.
- Initialization of two output areas, followed by a recurrence with two subroutes.
- Initialization of one output area, followed by a recurrence using a calculated source record.

All three families reach the shared in-place word-table conversion stage if their preceding processing terminates normally. Normal completion returns a 32-bit zero after the final dependency returns.

**Inferred intent:** the record layout, rotated byte selections, chained four-byte groups, and word-table conversion resemble construction of a cryptographic schedule. No particular algorithm, conventional mode numbering, supported size, or security property is established.

Global values and dependency implementations are absent. They materially affect routing, addresses, bounds, and results. Unresolved behavior is identified as **documented_only**, rather than replaced with conventional algorithm assumptions.

## Interface

The function has eleven arguments. Positions are established; the descriptive roles below are not verified external API names.

| Position | Role | Representation and observed use |
|---|---|---|
| 1 | Input base | 32-bit address-valued argument used for byte reads and forwarded to initialization dependencies. |
| 2 | Route control | 32-bit integer adjusted at entry and used in route selection. |
| 3 | Extent control | 32-bit integer adjusted at entry; contributes to loop bounds and the final dependency’s second argument. |
| 4 | Referenced control | Address of a readable 32-bit word used in the initialization-mechanism decision. |
| 5 | Initialization table base | 32-bit address-valued argument used for byte lookups, including byte-position-dependent 256-byte strides. |
| 6 | Opaque dependency value | 32-bit value forwarded unchanged by this function to initialization dependencies. |
| 7 | Primary expansion table base | 32-bit address-valued argument used for byte lookups with a record-dependent 256-byte stride in the one-area recurrence. |
| 8 | Alternate expansion table base | 32-bit address-valued argument used in the rotated two-area subroute, including a signed-division-dependent 256-byte stride. |
| 9 | Shared substitution table base | 32-bit address-valued argument used for expansion byte lookups. |
| 10 | Word-table base | 32-bit address-valued argument used for 32-bit reads with base displacements of 0, 1024, 2048, and 3072 bytes. |
| 11 | Output base | 32-bit address-valued argument used for byte reads and writes, in-place 32-bit writes, and dependency calls. |

### Return and errors

Every visible normal-return path returns a 32-bit zero. Dependency return values are not visibly checked or propagated.

There is no visible validation error interface. Inaccessible memory, insufficient capacity, invalid alignment, arithmetic boundary behavior, or dependency failure does not have an established clean error result. Zero does not certify input validity or successful validation.

### Preconditions and storage

Every address actually reached must support its corresponding access. This includes the referenced control word, input bytes, reached table entries, output bytes, output word stores, and storage accessed by dependencies.

Exact minimum capacities are **documented_only** because loop bounds, address calculations, and dependency footprints remain unresolved. A 16-byte addressing stride does not imply that one record, or any particular number of records, is sufficient.

No null, capacity, alignment, or overlap checks are visible. Word byte order and alignment requirements are not supplied.

The function receives access to caller-provided regions; no visible operation establishes ownership transfer. Dependency ownership rules remain unknown.

## Behavior

### Numeric and memory model

The supplied representation distinguishes 8-bit byte accesses and intermediates from 32-bit integers, addresses, and word accesses.

Unsigned 32-bit arithmetic retains the low 32 bits. Some calculated 32-bit results are interpreted as signed for negative/nonnegative decisions. Those decisions must not be replaced with unsigned comparisons.

Signed arithmetic, signed right shifts, conversions, and byte-sized truncations also occur. Target behavior at signed-overflow boundaries, signed-shift behavior, and character extension are **documented_only**. A portable mathematical-integer interpretation is not sufficient to determine all results.

A repeated byte-normalization operation adds 206 to a byte and masks to eight bits:

\[
N(b)=(b+206)\bmod 256.
\]

This is an intermediate value, not generally a complete table index. Further arithmetic and global values contribute to the lookup address.

Byte-sized intermediate assignments and byte stores introduce truncation boundaries. Preserving only the final low byte of an otherwise widened calculation is not established as equivalent.

### Entry ordering and control selection

Entry processing has an established order:

1. The third argument is adjusted by reading and adding a global word.
2. The second argument is adjusted by a separate read and addition from the same global location.
3. The referenced-control expression is evaluated afterward.

The two adjustments are not established to use one captured global value. If that location changes between reads, the extent and route controls can receive different adjustments.

The referenced-control expression contains multiple occurrences of the fourth argument’s dereferenced word, along with additional global references. The representation does not establish one captured control-word value or an evaluation order among occurrences inside that expression.

Subsequent arithmetic and bitwise predicates select the three route families. The sign of the referenced-control expression selects direct table initialization versus delegated initialization within the selected family. Numeric mode meanings and concrete route-selection values remain **documented_only**.

The referenced-control decision is computed before initialization. It is not visibly recomputed after initialization dependencies execute.

### Initialization

**Direct initialization** reads an input byte, normalizes it, calculates a byte-table address from the fifth argument and other arithmetic, reads the table byte, and stores a byte to output. The next produced byte is not established to use an entry snapshot of input, tables, or globals.

The route families differ:

- **Repeated initialization:** an outer loop selects calculated output areas at a 16-byte stride. An inner byte loop performs direct lookup initialization within each selected area. Input addressing also depends on the outer iteration.
- **Two-area initialization:** each admitted byte-loop iteration writes a byte in the first output area, then reads the second input byte and writes the corresponding byte in an area displaced by 16 bytes. The first store therefore precedes the second input read.
- **One-area initialization:** one byte loop initializes a calculated output area.

Starting positions, increments, and exact iteration counts depend on absent global values. The loops are not established to produce a conventional fixed-size key or schedule.

**Delegated initialization** has these call relationships:

- Repeated initialization calls F-026d9bfbb983 for each admitted outer iteration, forwarding the input base and opaque sixth argument, with a calculated second argument and calculated output address.
- Two-area initialization calls F-d2332752ccd0 with the input base, opaque value, and output base. After it returns, F-026d9bfbb983 receives the input base, a global-derived second argument, the opaque value, and output base plus 16 bytes.
- One-area initialization calls F-d2332752ccd0 with the input base, opaque value, and output base.

A later call’s global-derived argument can observe changes made by an earlier dependency. No dependency contract limits effects to the explicitly passed output region.

### Expansion layout and observation order

The two recurrence families address output in 16-byte units. Each destination unit contains four consecutive four-byte groups.

Within an admitted recurrence iteration, destination byte stores occur in ascending order, offsets 0 through 15. The first four stores are completed before the remaining groups are generated.

For offsets 4 through 15, the recurrence reads corresponding bytes from a calculated output-region source and rereads destination bytes four positions earlier:

- Offsets 4–7 depend on destination offsets 0–3.
- Offsets 8–11 depend on destination offsets 4–7.
- Offsets 12–15 depend on destination offsets 8–11.

These are incremental memory dependencies, not an atomic record replacement. The source bytes are likewise read as processing advances, not all captured before the first destination store.

The transformations combine byte-sized arithmetic and bitwise expressions. Similar-looking occurrences use different global words or different truncation points. A universal exclusive-or or standard substitution operation is not established.

### Two-area recurrence: first four bytes

Each iteration retains a calculated destination displacement before choosing its recurrence subroute.

In the **rotated subroute**, the table-input source uses byte positions 13, 14, 15, and 12, in that order. Position 13 feeds a lookup through the eighth argument; its address includes a 256-byte stride derived partly from signed division by two. The remaining positions feed lookups through the ninth argument.

Each table-derived value is combined with a corresponding byte at positions 0–3 of another calculated output-region source.

Under stable global values and ordinary nonwrapping address arithmetic, the rotated subroute’s address relationships correspond to:

- Destination at the current displaced record.
- Table-input source one record before that destination.
- Other source two records before that destination.

Those relationships are conditional. Their address calculations contain separate global reads.

In the **unrotated subroute**, the table inputs use positions 12, 13, 14, and 15 of a separately calculated output-region source. All four lookups use the ninth argument.

Crucially, this table-input source uses a different global-derived displacement from the displacement used for the destination and the other source. Its position relative to the destination is unknown without the global values. It is not unconditionally an earlier record, the preceding record, or distinct from the destination.

Under the required global stability and nonwrapping assumptions, the other source for the first four bytes remains two records before the destination. This does not establish the unrotated table-input source’s position.

### Two-area recurrence: address-recalculation boundary

After destination offsets 0–3 have been written, the function recalculates the source address used for offsets 4–15. This calculation freshly reads the global displacement word. The destination displacement calculated before the subroute remains retained.

This boundary is observable:

- The source used for offsets 4–15 need not equal the source used for the corresponding combinations at offsets 0–3.
- The first four output stores can change the displacement word if output aliases its storage.
- Such a change can move the later source address without moving the retained destination.
- Other global-dependent arithmetic after the stores can also observe changed memory.

Consequently, “one unchanged earlier-source record throughout the iteration” is not an unconditional contract.

If the relevant global reads agree and address arithmetic does not wrap, the recalculated source has the expected two-record-back relationship to the destination. Even then, stable addresses do not imply snapshot contents: overlapping output writes can affect subsequent source reads.

The unconditional properties are the ascending destination-store order, the retained destination displacement, the fresh source-address calculation after offset 3, and the reads of newly written destination groups.

### One-area recurrence

The source address is calculated for each iteration. The table inputs use source byte positions 13, 14, 15, and 12 in order:

- Position 13 feeds a lookup through the seventh argument, with a source-record-dependent 256-byte stride.
- Positions 14, 15, and 12 feed lookups through the ninth argument.

The results are combined with source positions 0–3. The later groups use source positions 4–15 and the newly written destination group immediately preceding them.

The source pointer is retained through these accesses. The destination address is calculated separately. If the relevant displacement reads agree and arithmetic does not wrap, source and destination are adjacent 16-byte records, with the source preceding the destination. Without those assumptions, the separately evaluated global contributions must not be collapsed into an unconditional adjacency guarantee.

Even a retained source pointer does not freeze source contents when regions overlap or memory changes externally.

### Shared in-place word-table conversion

After initialization and any recurrence terminate, all route families enter the shared conversion stage.

Each admitted iteration selects a 16-byte output unit and processes its four four-byte groups in order. For each group:

- Its four current bytes contribute to table-address calculations.
- Four 32-bit words are read, in order, through base displacements 0, 1024, 2048, and 3072 bytes from the tenth argument.
- Arithmetic and bitwise expressions combine the words using global-dependent adjustments.
- One 32-bit result overwrites that group.

The word stores occur at destination offsets 0, 4, 8, and 12. Each group’s input bytes and table reads precede its own store. Later groups are processed after earlier stores; the stage does not snapshot the whole record or all selected records first.

Indices are scaled by four for word addressing. The 1024-byte spacing is consistent with four regions of 256 four-byte entries, but the unresolved index arithmetic does not establish confinement to those regions.

Conversion mixes retained global values with later fresh global reads. Aliasing stores can therefore affect later calculations without changing values already retained.

The loop’s start, increment, and termination depend on globals and the adjusted third argument. Neither a zero nor a negative original extent establishes that conversion or earlier output activity is skipped.

### Final processing

After conversion terminates, F-22d72f1ec54a receives:

- The output base.
- The adjusted third argument plus a freshly referenced global word.
- The literal integer 8.

The units and interpretation of the latter arguments are unknown. In particular, 8 is not established as a byte count.

If this dependency returns normally, F-8b2f26cdf7e0 returns 32-bit zero.

## Side effects

The visible body performs byte writes during initialization and expansion, followed by 32-bit in-place stores during conversion.

It directly reads globals without an explicit global assignment. That does not establish global preservation: output can alias global storage, and dependencies may mutate globals. Retained calculations and later reads can consequently reflect different states.

Input, control, and table regions are directly read rather than explicitly written through their own arguments. Overlap with output can nevertheless modify them. Overlap is neither rejected nor established as safe.

No explicit allocation, release, ownership transfer, file operation, or synchronization appears in the visible body. Their absence here places no such restriction on dependencies.

There is no visible rollback. Invalid access, nontermination, or a failing or nonreturning dependency can leave partially modified output.

## Dependencies

| Opaque ID | Visible role | Established arguments |
|---|---|---|
| F-d2332752ccd0 | Delegated initialization | Input base, opaque sixth argument, output base. |
| F-026d9bfbb983 | Delegated initialization at a calculated output position | Input base, calculated scalar, opaque sixth argument, calculated output address. |
| F-22d72f1ec54a | Final processing after conversion | Output base, calculated extent-related scalar, literal 8. |

For every dependency, memory footprint, ownership effects, global mutations, failure behavior, termination, and return-value meaning are **documented_only**.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Separate entry adjustments.** If the third argument is 20 and its adjustment read yields 4, its adjusted value is 24. If the subsequent adjustment read yields 9 and the second argument is 30, its adjusted value is 39. The referenced-control expression follows both adjustments. Using 4 for both adjustments is not established.

2. **Delegated two-area ordering.** If that family and delegated initialization are selected, F-d2332752ccd0 precedes F-026d9bfbb983. The latter receives output base plus 16 bytes.

3. **Repeated delegation.** If the repeated family admits three outer iterations, three corresponding F-026d9bfbb983 calls occur before conversion. No concrete route or extent value is asserted to admit three iterations.

4. **Normalization boundary.** Normalizing byte 49 yields 255; normalizing byte 50 yields 0. These values alone do not determine final lookup addresses.

5. **Unrotated source position.** If resolved address calculations place the unrotated table-input source at the destination, it must be treated as that output location, not forcibly replaced by a preceding-record address.

6. **Source recalculation after four stores.** Suppose the first four two-area recurrence stores change the displacement word so that its fresh value is one greater. With other inputs fixed and no arithmetic wrap, the recalculated source for offsets 4–15 moves forward 16 bytes. The retained destination does not move.

7. **Incremental recurrence.** Generating destination offset 8 rereads destination offset 4 after offset 4 has been written. An implementation using only the destination’s pre-iteration contents would not preserve this dependency.

8. **Rotated input order.** The one-area recurrence uses table-input positions 13, 14, 15, 12. Substituting 12, 13, 14, 15 changes the established dependencies.

9. **Conversion visibility.** The word store at offset 0 precedes processing and storing the group at offset 4. If that first store aliases table or global storage, later reads may observe the modification.

10. **Completion and invalid memory.** Normal return from the final dependency is followed by a zero return. An inaccessible referenced-control word instead has no specified clean error result.

## Uncertainties

The following remain **documented_only**:

- Global values, stability, and aliasing with caller-provided regions.
- Concrete route predicates, mode meanings, iteration counts, and termination guarantees.
- Exact capacities and complete table-index and combination functions.
- The unrotated two-area table-input source’s position relative to the destination.
- Whether separate displacement reads agree, including across the two-area recalculation boundary.
- Target signed-overflow, signed-shift, character-extension, alignment, and byte-order semantics.
- Safe overlap arrangements and concurrency requirements.
- Dependency memory effects, ownership, failure behavior, and termination.
- Final argument units and any cryptographic identity or security property.

## Evidence

**Established static evidence:** eleven arguments; ordered, separate entry adjustment reads; subsequent referenced-control evaluation; three route families; direct and delegated initialization; 16-byte-stride addressing; ascending recurrence stores; distinct unrotated source-displacement arithmetic; fresh two-area source-address calculation after the first four stores while retaining the destination displacement; four ordered word-table reads per converted group; final dependency invocation; and zero on normal return.

**Inferred intent:** structured byte-schedule expansion followed by word-oriented conversion, possibly cryptographic.

**Evidence limits:** this contract derives from the supplied function representation and opaque dependency mapping. Prior prose and review feedback are not independent evidence. Global definitions, dependency implementations, callers, and target execution details were not supplied. No runtime tests have been performed.
