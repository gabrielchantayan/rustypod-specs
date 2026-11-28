<!-- Trusted provenance: F-ebc1c7c3943f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ebc1c7c3943f

## Purpose

F-ebc1c7c3943f performs a stateful, table-driven transformation involving byte substitution, four-word combinations, context records, conditional auxiliary processing, and position-dependent output conversion.

**Established static evidence:** the supplied representation contains 8-bit and 32-bit memory accesses, repeated four-word processing groups, sixteen ordered substitution writes, context addressing with a 16-byte record stride, and byte-table addressing with a 256-byte row stride. Its only explicit normal return produces zero.

**Inferred intent:** the structure resembles a block-oriented encoded transformation with round-dependent state and optional combination with saved or auxiliary data. This does not establish a particular algorithm, direction, operating mode, standard-compatible result, or fixed output length.

The four displayed arguments are not a complete standalone interface. Substantial additional machine state is consumed before being initialized within the supplied body. This contract describes established behavior and ordering constraints while retaining unresolved behavior as `documented_only`.

## Interface

### Displayed arguments and return

The displayed interface has four 32-bit arguments:

| Argument role | Established use |
|---|---|
| First | Initially a base for indexed 32-bit table reads; later replaced internally by a derived table-region base. |
| Second | Another indexed 32-bit table base, also replaced internally. |
| Third | Initially an unsigned operand in table-address arithmetic; later replaced by a byte-derived value between 0 and 255. |
| Fourth | Initially an unsigned arithmetic and address-calculation operand; later replaced by externally read data. |

The return is 32 bits. The only explicit normal return is zero. The body does not expose a processed-byte count, separate success indication, or explicit error code.

### Additional required entry state

The visible body consumes externally established state including:

- A context base and its 32-bit field at byte offset 244.
- Byte selectors, word selectors, and four writable word destinations.
- Existing scratch bytes and words.
- An initial substitution destination base and a later replacement base.
- Substitution, word-lookup, and position-dependent byte-table bases.
- Input and output bases.
- Current and saved positions and a termination quantity.
- Indirectly read flags or mode quantities.
- Auxiliary source and destination addresses.
- Two opaque arguments used at dependency call sites.
- External arithmetic values that influence addresses, predicates, increments, and shifts.

Their complete calling convention, initialization procedure, numerical values, and valid ranges are `documented_only`. In particular, ordinary invocation with four arguments alone is not established as sufficient.

### Widths, layouts, and preconditions

Byte accesses are 8 bits. Word accesses and displayed pointer-like quantities are 32 bits. Address relationships include:

- Context records separated by 16 bytes.
- Position-dependent byte-table rows separated by 256 bytes.
- Word-table regions selected with 1,024-byte scaling.
- Larger lookup addressing containing both 1,024-byte and 2,048-byte components.
- Scratch accesses that sometimes scale selectors by four and sometimes use them directly as byte offsets.

A selector used in both forms must not automatically be interpreted as one uniform array index. The strides establish address relationships, not allocation sizes or checked bounds.

All accessed locations must remain valid for their actual read or write widths. No visible null, length, allocation, alignment, or overlap checks enforce this requirement. Word byte order, required alignment, and misalignment behavior are `documented_only`.

No explicit allocation or release appears in this body. Neither ownership transfer nor copying of caller storage is established. The dependency’s ownership effects are independently unknown.

## Behavior

### Arithmetic and control interpretation

The transformation uses width-sensitive 32-bit addition, subtraction, multiplication, negation, complement, AND, OR, and exclusive OR. Many branch decisions interpret a computed 32-bit result as signed and compare it with zero.

Equivalence must preserve the relevant 32-bit results and signed branch interpretation. Unbounded arithmetic or assumptions based on language-level signed overflow are not substitutes for the represented operations.

A recurring byte preprocessing step adds 218 and retains the low eight bits. Its result is therefore between 0 and 255. That bound applies only to the preprocessed byte: subsequent table-address expressions include additional arithmetic and unavailable external values.

The word combinations use doubled and negated operands, OR, and external additive terms. Without the external values, these combinations are not established to be ordinary exclusive OR or any other familiar operation.

Some right shifts explicitly follow signed interpretation and are sign-sensitive. Other shift interpretations depend on unavailable external types. One extraction masks its computed shift count to eight bits; this does not establish a count below 32. Out-of-range word-shift behavior is `documented_only`.

### Entry work and intermediate rounds

The broader processing cycle begins by computing two table-derived word results and writing selected word-scratch positions. These computations consume existing scratch bytes and incoming state. They do not initialize the entire working state.

An intermediate-round control value is then obtained from external data. A signed arithmetic predicate determines whether each intermediate iteration executes.

For an admitted iteration, the context-record base is derived using the round control and a 16-byte stride. Four context/scratch combinations follow.

**These combinations are lane-sequential, not a four-lane snapshot.** The first lane’s context and scratch operands are read and combined, and its destination is written before the second lane’s operands are read. The same ordering continues through the third and fourth lanes.

Consequently:

- Later context reads occur after earlier destination writes.
- Later scratch reads also occur after earlier destination writes.
- A destination that overlaps a later operand can change that later lane’s result.
- Preserving only the order of four stores is insufficient if all operands were instead prefetched before the first store.

The record base is established for the iteration, but the four context words are not all read in advance. The body also contains repeated scratch reads within individual calculations; it does not justify a general snapshot rule for the working state.

After the fourth destination write, table-derived replacement processing produces four selected scratch words. These replacement calculations and stores are ordered; later calculations can observe earlier writes where addresses overlap.

The replacement stage draws contributions from four word-table regions. Lookup ordering is not uniformly “region one, then two, then three, then four.” At least one calculation reads the second region before dereferencing an already prepared first-region address.

The round control advances using external-data-dependent arithmetic. A positive increment, an increment of one, a fixed iteration count, and eventual termination are not established.

### Final context combinations

After the intermediate loop exits, four final context-combination destination writes execute unconditionally.

Their record addresses use the context field at byte offset 244 minus one, with a 16-byte record stride. That field is read again for successive lane calculations rather than captured once for the entire group.

The lane calculations and writes are sequential. Earlier writes can affect later context-field reads, context words, or scratch operands if addresses overlap. No visible validation rejects zero, negative-looking, or otherwise unsuitable field values before address calculation.

Skipping intermediate iterations therefore does not skip this final four-write group.

### Sixteen ordered substitutions

The next phase performs sixteen substitution writes. Define selector roles P0 through P15 by the order of scratch-byte reads in this phase. These are descriptive roles, not established numerical offsets.

| Ordinal | Source role | Destination role |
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

Each substitution reads its scratch byte, applies the low-eight-bit preprocessing, reads a byte from an externally parameterized substitution-table address, and stores the low byte of 122 minus 127 times the loaded table value.

The stored low byte is independent of whether the loaded table byte is interpreted as signed or unsigned: the interpretations differ by 256, which does not change the truncated result.

Each destination write precedes the next ordinal’s scratch-byte read. The substitutions are not simultaneous. Distinct selector roles need not denote distinct addresses, and source storage, destination storage, or tables may overlap unless an external contract excludes that overlap.

The table-address expressions vary across ordinals. A single common lookup formula is not established without resolving their external arithmetic inputs.

### Post-substitution combinations and preservation

Four scratch-word updates follow the substitutions, again with intervening writes rather than a guaranteed four-word snapshot.

For the first three updates, the record-index adjustment is an external value’s complement plus that same value plus one. At 32-bit width, this adjustment is zero. Each calculation therefore selects the record indicated by its then-read context field.

The fourth update uses a different shifted-value adjustment. If the shifted 32-bit value is considered as a bit pattern, the adjustment is either zero or minus two modulo \(2^{32}\), according to its low bit. The fourth update is therefore not unconditionally established to use the same record as the preceding three.

The updated words are then written into a separate preservation region, with an adjustment derived from that shifted value. These writes occur individually and must not be assumed to be a simultaneous copy.

A flag-derived signed predicate may then invoke F-d2332752ccd0. Its first and third arguments are the same auxiliary address; its middle argument is an opaque incoming quantity. No return value is used.

An external loop-control value is loaded after the call when it executes. Neither this reload nor the unused return establishes that the dependency preserves any other external state.

### Output conversion and completion

A predicate-controlled loop reads bytes from the current substitution/output base, performs position-dependent byte-table lookups using 256-byte row scaling, and writes bytes into the external output region.

Its starting value, address adjustments, progress, and bounds depend on external data. Sixteen preceding substitutions do not establish sixteen output writes.

After this loop, the current position is assigned from the saved position plus an external-data-dependent adjustment. It is not necessarily an increment of its previous value.

The completion predicate is evaluated after output conversion and this position assignment. If it selects completion, the function returns zero immediately. Otherwise, continuation preparation begins.

There is no visible entry guard establishing that an empty requested extent avoids processing or writes.

### Continued input and auxiliary preparation

Continuation selects between two input-preparation paths:

- A direct path converts input bytes through position-dependent byte tables into input scratch.
- A word-table path populates intermediate words from larger lookup tables, combines them through nested loops, and extracts bytes into input scratch.

The second path contains 1,024-byte and 2,048-byte lookup components and computed shifts. Its exact iteration counts and extraction results require unavailable external values.

A later predicate selects an operand for combining with the prepared input. One branch uses the preservation region. The other prepares auxiliary scratch either through position-dependent byte conversion or through F-d2332752ccd0, supplied with an auxiliary source, an opaque middle argument, and the auxiliary scratch destination.

The selected operand is combined with input scratch in four ordered word updates. Later reads can observe earlier updates under overlap.

### Continuation context writes and position interleaving

Context words are next combined with the prepared input and written into the scratch-byte region used by later processing. Their shared record base is derived using a selector with 16-byte scaling; this group is distinct from the final-round addressing described above.

The saved-position assignment occurs **inside** this four-lane group:

- The first context-combination destination is written.
- The second context word is read and its adjusted value retained.
- The saved position is assigned the then-current position plus 16, at 32-bit width.
- The second lane’s remaining scratch reads and destination write occur.
- The third and fourth context-combination lanes follow.

This assignment must not be moved after the four destination writes or before the second context-word read.

Without established non-aliasing, the first destination write can affect the current position used by the assignment. The assignment can affect scratch operands subsequently read for lane two, or operands and context words read for later lanes. Conversely, the second context-word value has already been obtained before the assignment; an overlapping assignment does not retroactively change that retained value.

After the group, the context field is read for another signed predicate, and the current substitution/output base is replaced by the auxiliary address used earlier.

That predicate chooses between repeating the substitution/output cycle and returning to the broader table-mixing cycle. The broader path updates word-table bases, computes further scratch words, and replaces the third and fourth displayed argument values before re-entering the outer cycle.

## Side effects

Visible writes affect configured word destinations, byte and word scratch regions, the preservation region, substitution destinations, external output bytes, position state, and internal addresses used in later cycles.

Reads and writes are interleaved. No established contract makes the context immutable, tables read-only, selectors distinct, or buffers non-overlapping. Behavioral equivalence under permitted overlap requires preserving the read/write dependencies, not merely final destination order.

No transactional boundary or rollback is visible. A memory fault or dependency failure may occur after partial writes. The body shows no explicit recovery or dependency-status propagation.

No direct global write is identifiable, but indirect destinations or F-d2332752ccd0 may modify external data subsequently consumed. Global preservation, concurrency guarantees, reentrancy, and interruption safety are `documented_only`.

## Dependencies

### F-d2332752ccd0

Two conditional call sites are established:

| Call site | Argument relationship | Subsequent use |
|---|---|---|
| After substitution-state preservation | First and third arguments are the same auxiliary address. | An external control value is reloaded before output conversion. |
| During continuation auxiliary preparation | Auxiliary source and scratch destination are supplied separately. | Auxiliary scratch words are consumed by subsequent combinations. |

The dependency’s transformation, middle-argument meaning, access widths, buffer extents, overlap support, ownership behavior, allocation or release effects, failure reporting, and termination are `documented_only`.

No used return value establishes its success. Neither call may be replaced with assumed copy semantics. No assumption that it preserves globals, context, tables, or unrelated storage follows from the visible call sites.

No other explicit function dependency appears in the supplied body.

## Acceptance examples

These are conditional acceptance criteria, not executed tests.

1. **Preprocessing wraparound.** Scratch bytes 38, 37, and 255 preprocess to 0, 255, and 217 respectively. These are not claims about final table offsets.

2. **Substitution truncation.** An accessed table byte of zero produces stored byte 122. A table byte of one produces 251.

3. **Substitution ordering.** With distinct destinations and no overlap, the first four writes target P0, P13, P10, and P7. With overlap, each write remains observable before the next scratch read.

4. **Intermediate operand overlap.** If the first intermediate destination overlaps a context or scratch operand of lane two, lane two reads that operand after the first write. An implementation that preloads all four lanes does not satisfy this condition merely by preserving store order.

5. **No intermediate iterations.** If the initial intermediate predicate exits, the final four context-combination writes still execute.

6. **Repeated context-field reads.** If a final-group destination changes the context field at offset 244, subsequent lane address calculations use their later field reads, not a cached group-entry value.

7. **Saved-position interleaving.** During continuation context processing, observing the second destination write implies that the saved-position assignment has already occurred. Observing the first destination write alone does not imply that assignment has occurred.

8. **Retained second context operand.** If the saved-position assignment overlaps the second context word, lane two uses the value read before the assignment. If it overlaps a lane-two scratch operand read afterward, that later scratch read observes the assignment’s effect.

9. **Completion after output.** When completion is selected after an output-conversion pass, the return is zero, preceding writes remain observable, and continuation preparation does not execute.

10. **Conditional dependency call.** When the post-preservation predicate admits the call, F-d2332752ccd0 executes before output conversion with identical first and third arguments. Its effects remain governed by its unresolved contract.

## Uncertainties

The following remain `documented_only`:

- Complete calling convention and valid incoming machine state.
- Values, types, stability, and permitted mutation of external arithmetic data.
- Exact predicates, loop counts, progress, and termination for a concrete invocation.
- Selector values and permitted address overlaps.
- Buffer extents, allocation layouts, alignment, and word byte order.
- Exact word-combination identities and algorithm identification.
- Valid context-field range and available context records.
- Flag meanings, requested-extent interpretation, and partial-request behavior.
- Exact input/output counts.
- Out-of-range shift semantics.
- Dependency ownership, preservation, and failure behavior.

These unknowns prevent treating this document as a complete independently callable four-argument API or a specification of a named cryptographic algorithm.

## Evidence

This contract is based solely on static inspection of the supplied representation. Established evidence covers access widths, addressing strides, ordered substitutions, interleaved lane reads and writes, the saved-position assignment between the second context read and second destination write, conditional dependency argument relationships, continuation transitions, and the explicit zero return.

No runtime tests have been performed. No dependency implementation, external-data contents, complete caller setup, authoritative memory layout, or independent algorithm description was supplied. Inferred intent is not an acceptance requirement.
