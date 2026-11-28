<!-- Trusted provenance: F-d2fdab904e8c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d2fdab904e8c

## Purpose

F-d2fdab904e8c performs a stateful, table-driven transformation involving byte substitution, four-word mixing, schedule-record reads, conditional auxiliary processing, and output-buffer writes.

The supplied static representation establishes access widths, several layout relationships, ordered stores, and control-flow relationships. It does not establish a complete standalone calling convention. Execution consumes inherited register and stack state as well as four explicit arguments; those arguments alone do not determine the result.

Sixteen-byte record spacing and four-word processing suggest a block-oriented transformation. That is **inferred intent**, not evidence of a particular algorithm, transformation direction, operating mode, or security property.

This contract uses three evidence categories:

- **Established:** directly supported by the supplied static representation.
- **Inferred intent:** a structural interpretation, not an acceptance requirement.
- **documented_only:** unresolved behavior requiring additional entry-state, constant, execution-model, or dependency information.

## Interface

### Explicit inputs and result

The visible interface has four 32-bit arguments.

| Input | Established role |
|---|---|
| First table address | Base address for indexed 32-bit table reads. Internally replaced before subsequent outer mixing. |
| Second table address | Another base address for indexed 32-bit table reads. Also internally replaced. |
| Initial selector | Supplies the first byte-normalized lookup selector. Later replaced by a working-state byte. |
| Initial arithmetic value | Affects the first lookup address and associated word arithmetic. Later replaced by an external constant. |

The address arguments are represented as 32-bit integers and used as addresses. No explicit null check, capacity check, or address validation is visible.

The sole visible normal return is the 32-bit value **zero**. There is no separate visible error result. Zero does not establish that inputs were validated or that invalid entry conditions are handled safely.

### Inherited inputs

Execution also requires:

- A schedule/context base with a 32-bit field at byte offset **244**.
- Additional word-table bases and position-dependent byte-table bases.
- Working-state, input, output, intermediate, and auxiliary addresses.
- Four word-destination pointers.
- An inherited pointer to a selected word-table entry.
- Current and saved positions and a termination bound.
- Control-array bases accessed through 32-bit reads.
- Byte-position selectors and accumulator-slot selectors.
- Existing accumulator values and temporary storage contents.
- External arithmetic constants whose values are not supplied.

Their complete ABI placement, initialization requirements, and provenance are **documented_only**. Entry is not established to initialize a fresh transformation state.

### Selector and storage notation

The contract assigns neutral role labels to sixteen inherited selectors:

- **A, B, C, D:** selectors used directly as byte offsets in schedule records and four-word blocks.
- **E, F, G:** selectors identifying the other three accumulator slots alongside A.
- **H through P:** the remaining selectors used in byte-position mappings.

An accumulator slot uses its selector multiplied by four. A schedule or block offset uses the corresponding selector directly, without that multiplication.

Selector values, uniqueness, range, and ordering are unknown. In particular, A, B, C, and D are not established to be 0, 4, 8, and 12. Sixteen byte stores do not prove sixteen distinct destination positions.

## Behavior

### Arithmetic and access model

The representation distinguishes 8-bit byte accesses from 32-bit word accesses.

Byte-derived selectors are normalized as:

\[
n=(b+218)\bmod 256.
\]

The initial selector argument is normalized in the same way, so only its low eight bits affect that normalization.

The resulting value lies between 0 and 255. Subsequent lookup-address arithmetic includes external constants, multiplication, complements, and bitwise combinations. The final table index is therefore not established to lie in that range. A 256-entry table cannot be assumed sufficient for every lookup.

Word mixing repeatedly combines adjusted words using addition, multiplication by negative two, subtraction, bitwise OR, and further addition. Missing constants prevent replacement of those expressions with XOR, addition, or a named transformation.

Unsigned word calculations have 32-bit width. Several branches interpret computed words as signed and test their sign. Signed right shifts also occur. Unbounded mathematical arithmetic would not preserve all represented behavior.

The precise execution rules for signed overflow, particular externally typed shifts, and address overflow remain **documented_only**. Any executable interpretation must preserve the represented widths rather than silently widening arithmetic.

### Entry and outer mixing

The outer body begins without a preliminary bound or termination check.

The first visible work finishes the accumulators selected by F and G:

- The F computation combines a lookup selected by the initial selector, an inherited selected-entry word, and further table contributions using the two explicit table addresses.
- The G computation combines four table contributions selected from working-state bytes.

The A and E accumulator values are subsequently consumed without initialization at this visible entry. Their required contents are part of the inherited context.

The initial selector and initial arithmetic argument have entry-specific roles. On a later outer cycle, their replacements come from working state and an external constant. Later cycles are not equivalent to a fresh call with unchanged explicit inputs.

### Schedule-controlled mixing

A schedule-controlled loop reads the context field at offset 244 before each iteration decision. The decision is a signed arithmetic predicate involving the field, a counter, and external constants.

The supplied data does not establish an ordinary round count, a simple comparison, or the exact number of iterations.

For an accepted iteration, one schedule-record base is formed using a **16-byte stride**. Four word destinations are then written in this order:

| Order | Accumulator slot | Schedule byte offset | Destination |
|---|---|---|---|
| 1 | A | A | First word destination |
| 2 | E | B | Second word destination |
| 3 | F | C | Third word destination |
| 4 | G | D | Fourth word destination |

Each value combines the selected accumulator with an adjusted schedule word.

Only after those destination writes does table-driven recomputation update accumulator slots A, E, F, and G, in that order. Consequently, destination writes may affect later byte selections when storage overlaps working state.

The counter is advanced using external-constant-dependent arithmetic, followed by another context-field read and predicate evaluation.

### Final scheduled destination writes

When the schedule-controlled loop exits, another group of four destination-word writes occurs in the same order and with the same slot-to-offset mapping.

Each address calculation separately rereads the context field at offset 244 and uses that field minus one as its record index, with a 16-byte stride.

These are not four accesses based on one guaranteed snapshot of the field. An earlier destination write that aliases the context can affect a later address calculation.

There is no visible positivity guard. A field value of zero still participates in the minus-one calculation; it does not request a no-op.

### Ordered byte emission

On reaching byte emission, its body executes at least once. Each pass performs sixteen sequential byte stores.

Each store consumes a working-state byte, normalizes it, reads an inherited byte table at an externally parameterized address, and emits:

\[
(122-127t)\bmod 256,
\]

where \(t\) is the table byte. Signed versus unsigned interpretation of that loaded byte does not change the stored low eight bits.

The mapping and store order are:

| Order | Destination selector | Working-state source selector |
|---|---|---|
| 1 | A | A |
| 2 | E | H |
| 3 | F | I |
| 4 | G | J |
| 5 | B | B |
| 6 | H | K |
| 7 | O | L |
| 8 | N | G |
| 9 | C | C |
| 10 | K | M |
| 11 | I | F |
| 12 | P | N |
| 13 | D | D |
| 14 | M | E |
| 15 | L | O |
| 16 | J | P |

This is not a simultaneous permutation. Working-state bytes are read as their individual stores are prepared, rather than visibly snapshotted before the group. Earlier writes may affect later reads through overlap.

Although the emission arithmetic is common, the table-address expressions contain position-specific differences. A single uniform substitution rule is not established.

### Post-emission schedule updates

After the sixteen byte stores, accumulator slots A, E, F, and G are updated sequentially from schedule words.

The first three updates share **the same retained pair of scalar index adjustments**:

- One adjustment is a retained complemented external-constant value.
- The other is a retained constant-plus-one value.
- Both retained values contribute to the record index for each of the first three updates.
- The complemented adjustment also contributes to the loaded schedule-word adjustment and accumulator arithmetic.

The context field is nevertheless reread separately for each schedule address.

| Order | Updated slot | Schedule byte offset | Record-index adjustments |
|---|---|---|---|
| 1 | A | A | First retained pair |
| 2 | E | B | Same first retained pair |
| 3 | F | C | Same first retained pair |
| 4 | G | D | Newly formed, shift-derived pair |

For the third update, the storage previously holding one retained scalar is reused for the loaded-and-adjusted schedule value. That replacement occurs **after the third address has been evaluated using the retained scalar**. The third address does not depend on the schedule value being loaded by that same update.

Sharing the first pair does not guarantee that the first three accesses select the same record. An earlier accumulator write can alias the context field, changing a later field read. Their within-record offsets also differ according to A, B, and C.

Only the fourth update introduces a new pair: a value obtained by right-shifting an external constant by one bit, and that value XORed with the 32-bit pattern **0xFFFFFFFE**. Its context-field read is also separate. This establishes a different adjustment construction, not necessarily a numerically different record.

Following all four accumulator updates, four 32-bit stores populate a retained temporary block at byte offsets A, B, C, and D, in that order. Each stored accumulator is additionally adjusted by the sum of the fourth update’s retained pair.

### Conditional intermediate-buffer processing

A control-array word is read using a selector scaled by four. A signed arithmetic predicate conditionally invokes **F-d2332752ccd0**.

For this call:

- The first and third arguments are the same inherited intermediate-buffer address.
- The second argument is an inherited 32-bit value.
- No returned value is visibly consumed.
- An external constant is read again after the call.

The dependency must not be assumed to preserve globals or memory. In particular, the post-call read cannot be replaced by a claim that the earlier constant value remains valid.

### Output translation and termination

An output loop reads emitted bytes and writes translated bytes to external output storage.

Its table address includes a position-dependent **256-byte stride**. The table byte is copied directly to the computed output address; this stage does not apply the emission formula again.

Loop initialization, termination, increments, and output-address adjustments depend on missing constants. Unlike the byte-emission body, this loop may stop before performing a byte copy.

After the output loop, the current position is recomputed from the saved position and external constants. Only then is the outer termination predicate evaluated.

If that predicate selects return, the routine returns zero without preparing another input block. All preceding writes remain completed. A zero or small bound is not established to suppress the initial transformation or output work.

### Preparation for continuing execution

If execution continues, a control-array read and signed arithmetic predicate select one of two input-preparation paths.

**Byte-table path:** input bytes are translated through position-dependent byte tables with 256-byte spacing and stored in a prepared temporary byte block.

**Word-table path:** input bytes select 32-bit table entries. Address construction includes **2,048-byte** and **1,024-byte** spacing. Intermediate word storage is populated and mixed, and selected bytes are extracted into the prepared block. Exact iteration counts, extraction positions, and required capacities remain **documented_only**.

A later predicate selects a second block to combine with the prepared block:

- One branch uses the retained temporary block from the post-emission stage.
- The other prepares an auxiliary block, either through position-dependent byte-table translation or through F-d2332752ccd0.

Four ordered word updates combine the selected second block into the prepared block at byte offsets A, B, C, and D.

The routine then redirects the four word destinations into working-state storage and performs four ordered schedule-based state writes. Their schedule-record base uses a 16-byte stride selected by A.

During this state-write sequence, the saved position is set to current position plus **16**, before the second destination-word store completes. After the four state writes, the byte-emission destination is redirected to the inherited intermediate buffer.

A context-derived predicate then either:

- Repeats byte emission immediately; or
- Resumes outer table mixing.

On resuming outer mixing, word-table banks are rebuilt with **1,024-byte spacing**, A and E accumulators are recomputed, and the next initial selector is taken from working state. The arithmetic argument is replaced by an external constant.

## Side effects

Established direct effects include:

- Indexed byte-table and word-table reads.
- Repeated context-field and schedule-word reads.
- Ordered destination-word, accumulator-word, temporary-word, and byte writes.
- External output-buffer writes.
- Mutation of working state and prepared or retained temporary storage.
- Updates to pointer roles, positions, and table-bank selections.
- Conditional dependency calls.

Observable ordering includes the ordering of successive stores and the placement of later reads after those stores. The representation does not establish a complete machine-level order for every operand read within a single compound expression.

No direct allocation, release, external I/O, locking, or error-reporting operation is visible. Their absence inside F-d2332752ccd0 is not established.

No ownership transfer is established. Temporary addresses passed to the dependency require a separate retention and lifetime contract.

No rollback mechanism is visible. A memory fault or non-returning dependency may occur after earlier writes. Concurrent mutation is not synchronized by any visible operation.

## Dependencies

### F-d2332752ccd0

Two call forms are visible:

| Form | First argument | Second argument | Third argument |
|---|---|---|---|
| Same-buffer processing | Inherited intermediate buffer | Inherited 32-bit value | Same address as first argument |
| Auxiliary preparation | External auxiliary source | Another inherited 32-bit value | Temporary destination storage |

Its operation is **documented_only**. Neither second argument is established to be a byte count.

Unknowns include accessed memory ranges, overlap support, global-state changes, address retention, ownership effects, normal-return guarantees, and failure signaling. The routine does not visibly interpret a dependency result as an error code.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

1. **Selector truncation.** With otherwise identical entry state, initial selectors with equal low eight bits produce the same first normalized selector. This does not establish complete-call equivalence under changing external state.

2. **Emission arithmetic.** A table byte of 0 emits 122; a table byte of 1 emits 251. These examples do not determine the table address.

3. **Shared first-three adjustments.** If the context field remains unchanged across the first three post-emission updates, their record-index expressions use that same field value and the same retained adjustment pair. Their byte offsets remain A, B, and C.

4. **Alias-sensitive context reads.** If the first post-emission accumulator write changes the context field from 5 to 6, the second address uses 6, not a cached 5. With unchanged retained adjustments, the record-base displacement changes by 16 bytes, subject to the execution model’s address arithmetic.

5. **No third-update self-dependency.** Changing the schedule word loaded by the third post-emission update can change its accumulator result. It does not retroactively change the address of that load, which was formed using the retained first pair.

6. **Fourth-update distinction.** The fourth post-emission update uses the shift-derived adjustment pair. Acceptance must not substitute the first pair merely because some particular constant values make the record indices equal.

7. **Overlapping byte storage.** If an early emitted-byte destination overlaps a working-state byte read later, the later read occurs after that store. It is not required to observe the original byte.

8. **Termination after output.** If output translation finishes and the following termination predicate selects return, the result is zero, earlier writes remain, and continuing-input preparation is skipped.

9. **Dependency call shape.** If the same-buffer predicate selects its call branch, the first and third arguments are equal. Post-call contents cannot be prescribed without the dependency contract.

10. **Zero context field.** A zero field does not establish safe skipping. Final scheduled destination writes still form the field-minus-one record expression.

## Uncertainties

The following remain **documented_only**:

- Whether the visible entry is independently callable and its complete ABI.
- External constant values, types where unresolved, and mutability.
- Exact predicate meanings, loop counts, and progress guarantees.
- Selector values, uniqueness, and valid ranges.
- Buffer capacities, padding, alignment, and byte order.
- Signed-overflow, shift, and address-overflow execution details.
- Supported overlaps among tables, context, working state, temporaries, and output.
- Exact output bytes for ordinary inputs.
- Dependency effects, lifetime requirements, and failure behavior.
- Algorithm identity and cryptographic properties.

Readable sources, writable destinations, and valid inherited state are operational preconditions, not checks performed by this routine. Null pointers, inaccessible memory, malformed fields, and concurrent mutation have no established safe behavior.

## Evidence

This contract derives solely from the supplied static representation, not from the authority of prior prose or feedback.

Established structural evidence includes 8-bit and 32-bit accesses, 16-byte schedule strides, 256-byte position-table strides, 1,024-byte table-bank spacing, ordered stores, separate context-field reads, two conditional dependency call forms, and a single visible zero-valued normal return.

The post-emission assignment dependencies establish that the first three schedule addresses use one retained scalar pair. The third loaded-and-adjusted value replaces a scalar only after its address is evaluated. The fourth address follows construction of the shift-derived pair. Separate context reads prevent treating the first three record selections as an unconditional shared snapshot.

The block-oriented interpretation is inferred intent only. No runtime execution, smoke tests, or acceptance tests have been performed.
