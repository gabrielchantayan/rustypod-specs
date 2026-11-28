<!-- Trusted provenance: F-34efc7fef21b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-34efc7fef21b

## Purpose

F-34efc7fef21b performs a state-dependent sequence of word transfers, byte-table substitutions, context-dependent word transformations, ordered byte rearrangement, and optional dependency calls. A progress value advances by 16 during each entered outer iteration. The only visible normal return produces the 32-bit value zero.

The supplied static representation does not establish a complete independently callable interface. Execution depends on incoming register and stack state beyond the three explicit arguments, together with external data whose values are unavailable.

A block-oriented, table-driven transformation is inferred intent. No particular cipher, encoding, chaining mode, or application-level purpose is established.

A significant ordering requirement concerns carry storage: continuation preparation performs **three** saved-word transfers. The fourth saved-word source is read only at the beginning of the next outer iteration, through a retained pointer. It is not a value cached during continuation preparation.

## Interface

### Explicit inputs and result

| Item | Representation | Established use |
|---|---|---|
| Destination displacement | Signed 32-bit integer | Byte displacement from the destination base for the first word store of an outer iteration. Replaced during continuation by the fourth selected word position. |
| Initial control word | Unsigned 32-bit word | Determines the initial byte-loop cursor through subtraction involving its signed interpretation and arithmetic right shift by 31. Not established as a length. |
| Destination base | Byte-addressed pointer | Receives the first outer iteration’s opening word store. Redirected to internal carry storage before subsequent iterations. |
| Return value | 32-bit word | Zero at the only visible normal exit. Dependency results are not propagated. |

There is no visible validation of destination nullness, capacity, alignment, or overlap.

### Hidden inputs and storage

Execution additionally requires:

- An incoming pointer supplying the opening 32-bit source word.
- Progress, extent-related, and outer-loop control values.
- Byte-input, byte-output, selector-array, context, and table bases.
- Position selectors used both as byte displacements and, in some accesses, as indices scaled by four.
- A context containing a 32-bit control field at byte offset 244 and rows addressed with a 16-byte stride.
- Internal input, saved, working, accumulator, auxiliary, expansion, and carry storage.
- Opaque arguments forwarded to dependencies.

These are descriptive roles, not a recovered calling convention. Their initialization, capacities, ownership, lifetime, and permitted overlap remain documented_only.

After input staging, the function retains a pointer to the fourth selected word in saved storage. Later continuation uses that pointer as the next outer iteration’s opening source. Retaining the address does not preserve the word’s contents against intervening writes.

### Widths and layout

Established accesses include unsigned eight-bit loads, eight-bit stores, and 32-bit word loads and stores. Relevant address strides are:

| Stride | Observed role |
|---:|---|
| 4 bytes | Word indexing and selected accumulator accesses |
| 16 bytes | Context-row selection |
| 256 bytes | Position-dependent byte-table regions |
| 1,024 bytes | Position-dependent word-table regions |
| 2,048 bytes | Additional expansion-table dimension |
| 8 bytes | Paired expansion-storage entries |

A stride does not prove an index bound. Four selected word accesses do not establish contiguous, distinct, aligned, or nonoverlapping positions.

The target byte order is unavailable. It matters because stored working words are subsequently read as individual bytes. Pointer width, address-overflow behavior, and unaligned-access behavior are not independently established.

## Behavior

### Entry, byte processing, and exit decision

The outer loop has no visible preceding termination check.

Every entered outer iteration begins with a 32-bit source read through the current source pointer, followed by a 32-bit store at the current destination base plus displacement. On initial entry, the source pointer is hidden incoming state. On subsequent iterations, it is the retained address of the fourth selected saved word.

The initial byte-loop cursor is the difference between:

- The control word interpreted as signed 32-bit and arithmetically shifted right by 31.
- The original unsigned control word.

This is width-sensitive arithmetic, not ordinary unbounded subtraction and not a proven length interpretation.

An external-data-dependent signed predicate controls the byte loop. Each executed iteration reads an unsigned input byte, subtracts two modulo 256, uses the result in an external-data-dependent lookup calculation, and stores the selected byte at a progress-dependent output address. Position-dependent table regions use a 256-byte stride.

No fixed iteration count is established. Constants involving 16 do not prove that this loop processes exactly 16 bytes.

After the byte loop, progress increases by 16. Only then is the outer termination predicate evaluated. If it selects exit, the function returns zero without executing the remaining transformation stages for that iteration.

Thus an opening word transfer and progress increment precede every visible normal exit.

### Input loading and saved-word staging

If processing continues, a selected 32-bit word from an input-path selector array chooses between two loading paths through a fixed-width arithmetic predicate.

One path performs byte-table substitution into internal input storage. Source addresses depend on the updated progress value and external data.

The other calls F-026d9bfbb983 with:

1. The input-source base.
2. Updated progress plus an external-data-derived adjustment.
3. An opaque hidden argument.
4. The internal input-storage address.

The result is ignored. There is no intervening dependency-result error check before the caller consumes input storage. The dependency’s write extent and initialization guarantees are unknown.

After either path, four selected 32-bit words are transferred from input storage into saved storage in order. Before the fourth transfer, the function establishes the retained pointer to that fourth saved-word position.

These are four individual word transfers, not a proven snapshot copy of a contiguous 16-byte block. With overlap, earlier stores can affect later source reads. The retained fourth-word address remains relevant after subsequent transformations and the optional final dependency call.

### Initial context incorporation

Four working words are formed from selected input words, context words, and external arithmetic data. Context-word addresses use the control field at byte offset 244 multiplied by 16, plus selected byte displacements.

The context control field is visibly read again for successive working-word calculations. A single stable snapshot across all four calculations is not guaranteed when memory aliases or changes externally.

The combinations involve subtraction, multiplication by negative two, complement, shifts, addition, and bitwise OR. Without the external values, they cannot unconditionally be replaced by exclusive OR or another familiar logical operation.

Working-word stores occur in sequence. The contract does not impose a total order on operand reads within a single compound expression where the supplied representation does not establish one.

### Optional repeated word transformation

A predicate derived from the context control field selects an additional transformation stage.

When selected, the stage initially produces four accumulator words. Each combines four 32-bit table loads selected using working-block bytes. Position-dependent word-table regions use a 1,024-byte stride.

A further predicate controls repetition. Each entered repetition:

- Combines accumulator words with four words from a context row.
- Writes four working words.
- Performs another byte-selected table transformation into accumulator storage.
- Decrements the row cursor by one.

Neither the exact repetition count nor termination for arbitrary hidden state is established.

After repetition ends, another context-row combination updates the working words. If the entire additional stage is skipped, those extra transformations and that final combination do not occur.

One intermediate used in repeated-stage lookup addressing has no established initial value in the supplied representation. Its later assignment does not establish its value on the first affected use. No invented seed is part of this contract.

Skipping this stage also does not establish fresh initialization of accumulator storage. Later accumulator operations may depend on prior hidden state.

### Ordered byte rearrangement

The function next performs 16 table-derived byte stores into intermediate output storage.

Let A through P denote the hidden byte-position selectors in the working-block order below. Letters name roles only; they do not imply numeric order, distinctness, or contiguous positions.

| Store order | Working-byte position | Output position |
|---:|---|---|
| 1 | A | A |
| 2 | B | F |
| 3 | C | K |
| 4 | D | P |
| 5 | E | E |
| 6 | F | J |
| 7 | G | O |
| 8 | H | D |
| 9 | I | I |
| 10 | J | N |
| 11 | K | C |
| 12 | L | H |
| 13 | M | M |
| 14 | N | B |
| 15 | O | G |
| 16 | P | L |

For each store, the selected unsigned working byte is reduced by two modulo 256. An external-data-dependent address calculation selects a table character. That character is multiplied by 111 and increased by 95; the low eight bits are stored.

Signed versus unsigned interpretation of the fetched character does not change those low eight bits.

The lookup calculations differ and include unresolved external values, including values retained from earlier reads. They are not established as one common substitution function or as using one immutable global snapshot.

Each store follows its associated reads and precedes the next listed transfer. This is not a snapshot permutation. Output overlap with working storage, lookup storage, or other later-read state can change subsequent results.

### Accumulator and auxiliary processing

After the 16 output-byte stores, four accumulator words are combined with context words from another hidden-position-selected row.

A subsequent predicate chooses between newly constructed auxiliary storage and existing carry storage.

On the construction branch, another selected word chooses between:

- Byte-table substitution from an auxiliary input base.
- Nested expansion, accumulation, and byte-extraction loops.

The expansion path reads 32-bit entries from multidimensional table regions, writes internal expansion storage, combines stored entries, and extracts bytes with computed right shifts. Its shift quantity is masked to eight bits. That mask alone does not establish behavior for shift quantities of 32 or greater.

On the other branch, the function reads existing carry storage without constructing the auxiliary block.

Four word combinations then update accumulator storage. The first three results are stored in sequence; the fourth is calculated and subsequently stored at its selected accumulator position.

No conventional padding rule, final-block rule, or chaining mode is established.

### Optional dependency and split carry update

A final selector is compared with an external-data-derived target using a signed predicate on the bitwise OR of two opposite differences.

Under 32-bit two’s-complement bit-vector evaluation, this predicate selects the call exactly when the differences are zero. When selected, F-d2332752ccd0 receives:

1. The intermediate output base.
2. An opaque hidden argument.
3. The same intermediate output base.

The first and third pointers are identical. The dependency result is ignored.

Continuation then redirects the destination base to carry storage and transfers **only the first three selected saved words** there, in sequence. Each transfer reads its source when that transfer executes; these are not a previously captured three-word snapshot.

After those transfers:

- The destination displacement is replaced by the fourth selected word position.
- The control word is reloaded from external data.
- The byte-input base is redirected to intermediate output storage.

Execution then enters the next outer iteration. Its opening transfer reads the fourth saved word through the retained pointer and writes it to the redirected carry destination plus the replaced displacement.

The fourth source read is therefore **deferred until after the three carry transfers and control reload**. No fourth-word value is cached during continuation preparation.

Consequences include:

- A preceding carry store that overlaps the fourth saved-word source can change the value subsequently read.
- The optional dependency executes before all three continuation transfers and the deferred fourth read.
- A fault on the deferred read occurs after the first three carry transfers have taken effect.
- The fourth store occurs before the next byte-processing loop and next outer exit decision.
- If the deferred store overlaps the external control-word location, the control argument has already been reloaded; the store does not retroactively change that captured argument.

Later outer iterations therefore do not necessarily store through the original explicit destination pointer.

## Side effects

Established direct effects include:

- One opening 32-bit transfer per entered outer iteration.
- Progress-dependent byte-output stores.
- Updates to input, saved, working, accumulator, auxiliary, expansion, and carry storage.
- Sixteen ordered intermediate-output byte stores on each path reaching rearrangement.
- Conditional calls to two dependencies.
- Three immediate carry transfers during continuation, followed by the deferred fourth transfer at the next iteration’s opening.

The initial four-word input-to-saved staging and the split saved-to-carry transfer are distinct operations with different timing.

No direct allocation, release, logging, locking, or persistent-storage operation is identifiable in the visible body. Such effects remain possible inside dependencies.

No ownership transfer is established. Passing internal storage does not establish that a dependency preserves, retains, releases, or exclusively accesses it.

There is no visible rollback or error-status construction. Invalid memory, nontermination, or dependency failure can leave earlier writes effective. Zero return establishes only arrival at the visible normal exit.

## Dependencies

| Opaque function ID | Established interaction | Unknown contract |
|---|---|---|
| F-026d9bfbb983 | Conditional four-argument call receiving an input base, adjusted progress, opaque argument, and internal destination. Result ignored. | Transformation, accessed extent, initialization guarantees, global mutations, ownership, retention, and failure behavior. |
| F-d2332752ccd0 | Conditional three-argument call with identical first and third intermediate-output pointers. Result ignored. | In-place behavior, accessed extent, shared-state mutations, ownership, retention, and failure behavior. |

No preservation of globals or shared memory is assumed. Both calls precede later memory accesses. In particular, the final call precedes the saved-to-carry reads; the contract does not freeze saved contents before that call.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **First exit decision.**  
   Given valid incoming memory and predicates selecting exit after the first byte loop, the opening word transfer occurs, progress increases by 16, and zero is returned. Neither dependency is called on that path.

2. **Byte normalization.**  
   Input bytes 0, 1, 2, and 255 reduce to 254, 255, 0, and 253 respectively. These values alone do not determine lookup addresses.

3. **Affine output.**  
   Final-stage table bytes 0, 1, and 255 produce stored bytes 95, 206, and 240 respectively.

4. **Rearrangement ordering.**  
   With distinct positions and no relevant overlap, the second store reads position B and writes position F; the sixteenth reads P and writes L.

5. **Input dependency path.**  
   When F-026d9bfbb983 is selected and returns, the caller proceeds to four selected input-word transfers without checking its result.

6. **Final dependency selection.**  
   Under 32-bit bit-vector evaluation, equality with the derived target selects F-d2332752ccd0; inequality skips it. Its first and third pointer arguments are identical.

7. **Split carry transfer without overlap.**  
   With stable, disjoint saved and carry positions, continuation transfers saved words one through three. After argument updates and the external control reload, the next iteration reads and transfers saved word four. Treating all four source reads as occurring during continuation is unacceptable.

8. **Deferred source changed by an earlier transfer.**  
   Suppose the first carry destination exactly aliases the fourth saved-word source, other relevant accesses do not interfere, and that source initially contains X. If the first carry transfer writes Y there, the next iteration’s deferred read obtains Y, not X.

9. **Coincident carry destinations.**  
   If a continuation destination and the fourth destination coincide, and no other effects intervene, the next iteration’s fourth store overwrites the earlier store. Its value still comes from the deferred source read.

10. **Fault at the deferred source.**  
    If the first three continuation transfers complete but the next opening source read faults, those three stores have already occurred. No normal zero return or rollback is established.

11. **Invalid initial destination.**  
    An invalid initial destination is not converted into a documented error return. The opening transfer attempts access before the outer termination decision.

## Uncertainties

The following remain documented_only:

- Complete entry calling convention and hidden-state initialization.
- External data values, stability, and intended signedness.
- Numeric selectors, capacities, alignment, and allowed aliasing.
- Target byte order and address-arithmetic behavior.
- Exact loop counts and termination for arbitrary hidden inputs.
- The unresolved repeated-stage intermediate’s initial value.
- Incoming accumulator state when additional transformation is skipped.
- Dependency semantics, ownership, shared-state effects, and failures.
- Behavior of computed right shifts of 32 or more.
- Algorithm identity and application-level meaning.
- Whether accumulator state has additional externally visible consumers.

Arithmetic mixes signed and unsigned 32-bit interpretations. Unbounded integer arithmetic is not an adequate replacement. Overflow-sensitive simplifications require target-width justification.

The deferred fourth-read timing is established; the value it obtains is not independently known without aliasing, dependency, and memory-state information.

## Evidence

**Established static evidence:** The supplied representation supports the stated access widths, opening transfer before termination testing, progress increment of 16, four input-to-saved transfers, retained fourth saved-word pointer, ordered byte rearrangement, dependency argument relationships, and zero normal return.

The continuation tail contains three saved-to-carry word transfers, followed by displacement replacement, external control reload, and byte-input redirection. The next outer iteration begins by dereferencing the retained fourth-word pointer and storing through the redirected destination. This establishes the split transfer and deferred source-read semantics.

**Inferred intent:** Context rows, table dimensions, working storage, and carry state suggest block-oriented transformation. That interpretation adds no algorithm-specific requirements.

**Unknowns:** Missing external values, hidden-entry state, dependency bodies, and the unresolved intermediate prevent a complete deterministic input/output oracle.

No runtime tests have been performed. All acceptance examples are conditional deductions from static evidence, not observed executions.
