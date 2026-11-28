<!-- Trusted provenance: F-bb879b0cb3b7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bb879b0cb3b7

## Purpose

F-bb879b0cb3b7 continues a stateful, table-driven transformation. Its observable behavior includes context-dependent word updates, sixteen ordered byte placements, preservation of working words, conditional output, and preparation of further input.

This is a **continuation interface**. The four explicit inputs are insufficient to initialize the operation: execution also depends on inherited working values, addresses, selectors, and control state. In particular, the first two working lanes and part of the third lane’s calculation must already exist at entry.

The only established normal result is a 32-bit zero. It is neither an output-byte count nor evidence that output occurred.

**Inferred intent:** the four working lanes and sixteen byte placements suggest block-oriented cryptographic processing. Algorithm identity, transformation direction, mode, padding, and security properties are not established.

The requirements below describe static evidence and conditional consequences. Unresolved behavior is marked **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs and result

| Input | Representation | Role |
|---|---|---|
| First | Signed 32-bit value | Address-bearing base used for word-table accesses. |
| Second | Signed 32-bit value | A second address-bearing word-table base. |
| Third | Signed 32-bit value | An operand in the inherited, incomplete third-lane calculation. |
| Fourth | Unsigned 32-bit value | Arithmetic adjustment, also interpreted as signed in some calculations. |

These are entry values, not immutable configuration. Continued processing replaces their working equivalents before returning to the entry calculation.

The result occupies 32 bits. Zero is the only explicit normal-return value. No distinct checked error result is established.

The integer representations used for address-bearing inputs do not establish a portable pointer interface. Address interpretation and the complete calling convention are **documented_only**.

### Required inherited state

Execution requires:

- A context address and readable context metadata.
- Scratch storage and four working-word locations.
- Sixteen source selectors, current word destinations, and table addresses.
- Input, output, staging, and auxiliary addresses.
- Processing positions, loop controls, external arithmetic operands, and conditional-call operands.
- The partial calculation needed to complete the third working lane.

Every reached access requires valid storage for its entire width. No validation of bounds, alignment, capacity, selector range, or overlap is established.

The context includes a 32-bit field at byte offset 244. Its semantic meaning is unknown; its observed value participates in repeated-phase admission and context-record selection.

### Widths, layout, and selector interpretation

Bytes are eight bits. Working words, context words, selector-table entries, and full-word stores are 32 bits.

The scratch roles have these relative origins:

| Storage role | Byte displacement from working-word origin |
|---|---:|
| Working words | 0 |
| Prepared material | 16 |
| Auxiliary material | 32 |
| Byte state | 48 |
| Saved words | 64 |
| Temporary words | 80 |

These are address relationships, not six independently bounded sixteen-byte allocations. Selector-dependent accesses can overlap these nominal regions or extend beyond them.

This contract labels the inherited selectors **positions 1–16**, in the order in which substitution consumes them. The labels are not selector values. Selectors need not be consecutive, distinct, or confined to a sixteen-byte region.

| Working lane | Working-word index selector | Context and scratch byte selector |
|---|---|---|
| First | Position 1 | Position 1 |
| Second | Position 14 | Position 5 |
| Third | Position 11 | Position 9 |
| Fourth | Position 8 | Position 13 |

Working-word indices have four-byte scaling. The other selectors shown are byte displacements, even for 32-bit accesses.

Context records have sixteen-byte spacing. Where banked tables are used, byte-table banks have 256-byte spacing and word-table banks have 1024-byte spacing. One input-preparation route also uses 2048-byte groups. None of these spacings establishes allocation extent.

Unsigned 32-bit calculations retain their low 32 bits; byte stores retain their low eight bits. These rules do not make wrapped addresses valid. Signed overflow, endianness, alignment, and unresolved signed-shift behavior remain **documented_only**.

## Behavior

### Overall processing boundaries

Entry completes the third working lane and calculates the fourth. It does not initialize the first two lanes.

A repeated context-processing phase follows. Each admitted repetition performs four context/working-word combinations through the current destinations, then reconstructs all four working lanes. Rejection of that phase still leaves four final context combinations to perform.

A completed substitution body includes sixteen byte placements, four working-word updates, and four saved-word stores. A conditional staging call and an independently controlled output loop follow.

Output-loop rejection is not itself a return. The current processing position is replaced before a separate decision selects normal return or preparation of additional input.

Continuation can either resume substitution directly or reconstruct working lanes and revisit the entry calculation. No fixed iteration count or termination guarantee is established.

### Word-table transformations

Word-table lookup selection begins by adding 218 to a source byte and retaining the low eight bits. Thus a source byte of 38 produces an intermediate selector of zero.

That intermediate selector is not necessarily the final table index. Additional arithmetic and external operands contribute to the lookup displacement. A table containing only 256 words is not established as sufficient.

During a full reconstruction, source positions are grouped by working lane:

| Working lane | Source positions |
|---|---|
| First | 1–4 |
| Second | 5–8 |
| Third | 9–12 |
| Fourth | 13–16 |

Each lane incorporates four 32-bit table reads. Completed lane stores occur in lane order.

The complete word mappings depend on unresolved external data. They must not be replaced by an assumed exclusive-or, addition, or named cryptographic round.

Reads are demand-driven rather than a phase-wide snapshot. A table address can be retained while another source byte is read, with the table word fetched afterward. Earlier lane stores can therefore affect later source or table reads when storage overlaps.

### Repeated and final context combinations

Repeated-phase admission uses a signed decision that reads the context field at offset 244. The control begins from external state, and its advancement depends on external arithmetic. Consecutive traversal of context records is not established.

Each admitted repetition retains one selected record address. Four context/working-word combinations then write through the current destinations in lane order. Four lane-reconstruction stores follow, also in lane order.

Within a record, the context selectors are positions 1, 5, 9, and 13. Retention of the record address does not retain its contents: each context word is read when needed. An earlier destination store can change a later context-word read if they overlap.

At initial entry, the current destinations are inherited. They are not necessarily the byte-state locations.

After repeated-phase rejection, the four final combinations independently select the record immediately below their own observation of the context field. There is no single shared field observation for all four.

A field observation of zero therefore selects a record component sixteen bytes before the context base, before applying the intra-record selector. No checked empty-context rejection is established. If an earlier store changes the field, a subsequent combination can select a different record.

### Ordered byte substitution

A completed substitution body consumes source positions 1–16 in order and places bytes as follows:

| Source positions | Corresponding destination positions |
|---|---|
| 1, 2, 3, 4 | 1, 14, 11, 8 |
| 5, 6, 7, 8 | 5, 2, 15, 12 |
| 9, 10, 11, 12 | 9, 6, 3, 16 |
| 13, 14, 15, 16 | 13, 10, 7, 4 |

Each placement reads a byte from byte state, performs its table lookup, and stores the converted result. The stored byte is 122 minus 127 times the fetched table byte, reduced to eight bits.

Fetched table bytes 0, 1, and 255 consequently produce stored bytes 122, 251, and 249. Interpreting the fetched byte as signed instead of unsigned does not change the stored low byte.

The sixteen writes are not based on an unconditional snapshot of the sources or tables. Each placement completes before the next. Repeated selectors and overlapping state, destination, or table storage can make an early write affect a later placement.

External observations used in lookup selection are retained across some placements and renewed for others. A shared table address does not imply identical lookup arithmetic or one shared observation of every external operand.

The placement pattern alone does not establish safe in-place operation.

### Working-word updates and saved state

All sixteen substitution writes precede four working-word updates. These updates occur in lane order and read working-word storage; they do not inherently assemble words from the newly placed bytes.

For the first three updates, record selection includes an adjustment derived from two retained observations of one external operand. Under a modulo-32-bit interpretation, the adjustment is the observation used for the retained increment minus the observation used for the retained complement. Equal observations cancel that record adjustment; equality is not guaranteed.

Cancellation does not remove separate adjustments to the word operands. Each of the first three updates also observes the context field separately, permitting earlier stores to affect later record selection.

The fourth update uses a captured 32-bit result from an external right shift. Its record adjustment is zero records when that result is odd and minus two records when it is even. Its word-operand adjustment depends on more than parity. The external operand’s signedness and right-shift interpretation are **documented_only**.

After all four working-word updates, four full words are saved in lane order at saved-storage byte selectors associated with positions 1, 5, 9, and 13.

Each saved word receives the same adjustment: none for an odd captured shifted result, or subtraction of two modulo 32 bits for an even result.

Saving is sequential. Each working lane is read when its save is reached. An earlier saved-word write that overlaps a later working lane can change the value subsequently saved.

### Staging, output, and return

A signed decision involving a selector-table word can invoke F-d2332752ccd0 with the staging address supplied as both its first and third arguments. Its returned value is ignored.

An external output-initialization operand is observed before this conditional call. If the call occurs and returns normally, that operand is observed again. The renewed observation cannot be replaced by an assumption that the dependency preserved its value.

Output admission is checked before every output byte, allowing zero iterations. Each admitted iteration reads the current transformed-byte buffer, selects a byte-table entry, and writes the fetched byte directly to output. The substitution conversion is not applied to output bytes.

Output table banks have 256-byte spacing. Output addressing also depends on the output base, current processing position, loop position, and external adjustments.

Initialization, advancement, and signed admission remain externally dependent. Sixteen substitution writes do not imply sixteen output bytes, contiguous output, or a sixteen-byte output bound.

After output rejection, the current position is replaced using a related processing position and external adjustments. This replacement is not established as adding sixteen to its previous value. A separate signed decision then determines whether the function returns zero or continues.

### Additional input and continuation

Continued processing selects one of two input-preparation routes:

| Route | Established behavior |
|---|---|
| Byte-table preparation | Selected input bytes pass through position-dependent byte tables into prepared storage. |
| Word-table preparation | Selected input bytes produce temporary words; temporary words are combined in place; adjusted bytes are extracted into prepared storage. |

The word-table route uses 1024-byte banks and 2048-byte groups. Access counts, temporary-word combinations, extraction positions, and loop bounds depend on external controls.

Extraction right-shifts an unsigned 32-bit temporary word. The shift count is reduced to its low eight bits. That reduction does not guarantee a count below 32 or establish automatic masking to five bits. Out-of-range shift behavior is **documented_only**.

Neither preparation route guarantees initialization of every byte later consumed by a full-word read.

Prepared material is subsequently combined with either auxiliary material or saved words. On the auxiliary route, a further decision selects byte-table preparation or F-d2332752ccd0. Four full-word combinations update prepared storage at byte selectors associated with positions 1, 5, 9, and 13.

Four context combinations then populate byte state. They share a retained record address whose record component is selected by the position-1 selector value. Record zero is not implied. Context contents remain demand-read.

Current destinations are redirected to byte-state addresses. Between the first and second byte-state stores, the related processing position becomes the current position plus sixteen. The second context operand has already been read before that position change.

Before the continuation-route decision, the current transformed-byte-buffer address becomes the staging address.

The shorter continuation resumes substitution without reconstructing working lanes. The longer continuation derives word-table banks from working-lane selectors, rebuilds the first two lanes, and prepares the incomplete third-lane calculation required at entry.

## Side effects

Established effects include:

- Ordered changes to working words and current destinations.
- Conditional changes to prepared, auxiliary, byte-state, saved, and temporary storage.
- Sixteen ordered byte writes per completed substitution body.
- Conditional output writes.
- Changes to processing positions, destination addresses, and the current transformed-byte-buffer address.
- Conditional calls to F-d2332752ccd0.

Aliasing can expose earlier writes to later reads of context, tables, scratch storage, input, output, selector data, or external operands. No comprehensive non-overlap requirement, snapshot guarantee, atomic update, or synchronization protocol is established.

Retained observations remain the basis of their subsequent uses. Repeated reads must not be collapsed into one assumed value. Beyond data dependencies and established store boundaries, evaluation order among independent reads within a compound calculation is **documented_only**.

No direct allocation, release, file operation, or synchronization operation is established. This does not restrict dependency behavior.

No ownership transfer is established. Supplying an address does not establish copying, exclusive access, non-retention, permission to release storage, or continued validity after a dependency acts.

No rollback or explicit error-return branch is established. Earlier effects may remain if a later access fails or a dependency does not return normally. Failure signaling and partial-effect guarantees are **documented_only**.

## Dependencies

### F-d2332752ccd0

| Conditional use | First argument | Second argument | Third argument |
|---|---|---|---|
| Staging | Staging address | Opaque 32-bit operand | Same staging address |
| Auxiliary preparation | Auxiliary-source address | Opaque 32-bit operand | Auxiliary destination |

Neither returned value is inspected. The two second arguments are not established as equal.

The dependency’s transformation, access extent, global effects, retention, ownership, allocation, release, overlap support, failure behavior, and normal-return guarantees are **documented_only**.

Equal first and third arguments in the staging use establish only the supplied addresses. They do not establish copying semantics or safe in-place operation.

Neither call may be assumed to preserve globals, arithmetic operands, selectors, loop controls, or other reachable storage. Subsequent behavior must account for the observations actually made after a normally returning call.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes valid reached storage and applicable arithmetic semantics.

1. **Preliminary selector wraparound.** A source byte of 38 produces intermediate selector zero after the byte adjustment. The complete lookup address remains externally dependent.

2. **Different substitution and output conversions.** A substitution lookup fetching byte 1 stores byte 251. An output lookup fetching byte 1 stores byte 1.

3. **Placement order.** With distinct, noninterfering selectors, source position 2 writes destination position 14 before source position 3 writes destination position 11.

4. **Aliased substitution state.** If an early placement overwrites a later source byte, the later placement consumes the byte present when reached, not an unconditional pre-substitution value.

5. **Coincident word destinations.** Coincident destinations still receive lane-order stores. Later stores can overwrite earlier results, and intervening reads can observe earlier writes.

6. **Immediate repeated-phase rejection.** Rejecting the first repeated iteration does not suppress the four final context combinations.

7. **Zero or changing context field.** A final combination observing zero selects the record component sixteen bytes before the context base. If its store changes the field, the next combination uses its own subsequent observation.

8. **Conditional record-adjustment cancellation.** Equal retained observations cancel the first three post-substitution record adjustments. Separate word-operand adjustments remain.

9. **Parity-dependent adjustments.** A captured shifted result of 2 selects a minus-two-record adjustment for the fourth update and subtraction of two from every saved word. A result of 3 gives zero for those adjustments. This does not make the complete fourth-lane transformations otherwise identical.

10. **Dependency mutation.** An arbitrary normally returned dependency value does not itself select an error branch. Dependency memory changes can affect later reads, including the renewed output-initialization observation.

11. **No output iterations.** Immediate output rejection followed by normal return yields zero without an output-loop write. Earlier transformation, saving, and current-position replacement still occur.

12. **Extraction count 32.** Low-eight-bit reduction leaves a count of 32 unchanged. Neither an extracted value nor modulo-32 shift masking is established.

13. **Continuation record selection.** A position-1 selector value of 2 selects record component 2 during byte-state preparation, not an assumed record zero.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, initialization, and independent callability.
- External operand values, mutation permissions, and concurrency assumptions.
- Fully evaluated lookup mappings, word transformations, and decision meanings.
- Loop extents, output extent, and termination.
- Meaning and valid range of the context field.
- Selector ranges, capacities, alignment, and overlap restrictions.
- Endianness, integer-to-address interpretation, address overflow, and exceptional-access behavior.
- Signed-overflow behavior and unresolved shift semantics.
- Dependency behavior, retention, ownership, and failures.
- Algorithm identity, padding, and security properties.

Width-derived consequences do not authorize invalid accesses or override unresolved signed arithmetic. The unknown mappings and control decisions prevent this contract from defining an independently executable transformation for arbitrary inputs.

## Evidence

**Established static evidence:** explicit operand widths; inherited continuation state; byte and word access widths; relative scratch origins; context-field offset; selector scaling; context and table spacing; ordered stores; byte placement; conditional dependency calls; continuation alternatives; and the explicit zero return.

**Derived static consequences:** preliminary byte wraparound; substitution-byte conversion; cancellation under equal retained observations; parity-dependent fourth-update record selection; and parity-dependent saved-word adjustment.

**Inferred intent:** block-oriented cryptographic processing, suggested by organization rather than established by the interface.

**Unavailable evidence:** caller initialization, external-data contents, dependency implementation, machine-level confirmation, and runtime observations.

No runtime tests have been performed. The acceptance examples describe conditional consequences of static evidence, not observed executions.
