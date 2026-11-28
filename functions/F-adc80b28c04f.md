<!-- Trusted provenance: F-adc80b28c04f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-adc80b28c04f

## Purpose

F-adc80b28c04f performs a stateful, table-driven transformation using byte substitutions, combinations of four-word groups, context records, and position-dependent input and output tables.

**Established static behavior:** execution updates working storage, optionally invokes F-d2332752ccd0, writes output bytes, and either returns the 32-bit value zero or prepares further processing. The visible entry requires substantial incoming state beyond its four explicit arguments.

**Inferred intent:** the transformation resembles block-oriented cryptographic processing. No particular algorithm, direction, mode, padding scheme, or security property is established.

This contract preserves visible sequencing and reload boundaries. It does not treat external control data, context fields, or overlapping buffers as immutable snapshots. No runtime tests have been performed.

## Interface

### Explicit arguments

The visible interface contains four 32-bit arguments.

| Argument | Established role |
|---|---|
| First | Initially a base address for word-table reads; later replaced internally by a derived table-bank address. |
| Second | Initially another word-table base; later replaced internally by another derived table-bank address. |
| Third | Supplies the initial byte-derived selector. Only its low eight bits affect that prepared selector. Later replaced by an unsigned state byte. |
| Fourth | Participates in initial address arithmetic and word adjustments. It is not limited to eight bits. Later replaced by an external control value. |

The signed presentation of the first two arguments does not make the addressed words signed numerical inputs in every expression.

### Additional required state

The operation also consumes incoming pointers, selectors, progress values, and controls that are not initialized by the visible entry. Required roles include:

- A context base, with a 32-bit field at byte offset 244.
- Four context-record byte offsets and four accumulator-element indices.
- Sixteen state-byte selectors.
- Four writable word-destination pointers.
- Byte-table and word-table bases.
- Input, output, auxiliary-data, and intermediate-buffer addresses.
- Current and saved progress.
- External arithmetic and branch-control values.

Their complete calling convention and initialization protocol are **documented_only**.

This contract distinguishes the following storage roles:

- **State storage:** working bytes, also written as words.
- **Accumulators:** words addressed using four-byte-scaled indices.
- **Primary block:** intermediate bytes also accessed as words.
- **Auxiliary block:** an alternative source for primary-block combinations.
- **Saved words:** four accumulator-derived words.
- **Workspace:** word storage populated and reduced on one input route.
- **Intermediate bytes:** destinations of the sixteen substitution writes.

These roles do not establish separate allocations or nonoverlap.

### Return, validity, and ownership

The sole explicit normal return is the 32-bit value zero. No nonzero status, partial count, or error result is visible.

Every reached address must support its byte or 32-bit access. No null, bounds, alignment, table-index, selector-uniqueness, or overlap validation is established. The caller must supply valid incoming state for the path actually taken.

No direct allocation, release, or ownership transfer is shown. Ownership and lifetime effects of F-d2332752ccd0 remain unknown. The visible interface alone is insufficient to define a portable ordinary-function invocation.

## Behavior

### Widths and layouts

Prepared byte selectors use addition of 218 followed by retention of the low eight bits. Thus source bytes 38 and 255 produce prepared selectors 0 and 217.

Word-table addressing uses four-byte entry scaling. Later bank selection uses 1,024-byte strides. Other visible layouts include:

- Position-dependent byte tables with 256-byte position strides.
- Word-table dimensions with 2,048-byte and 1,024-byte strides.
- Context records with 16-byte strides.
- The context field at byte offset 244.

These dimensions do not prove that effective indices stay within any particular allocation.

Arithmetic uses 32-bit values, signed-negative predicates, bitwise operations, and shifts. Explicit signed right shifts must not be replaced with unsigned shifts. Where unsigned 32-bit arithmetic applies, overflow retains the low 32 bits. Exact treatment of problematic signed overflow and target-dependent shifts is **documented_only**.

Repeated word combinations add adjusted operands and constants to a bitwise OR of negated, doubled, constant-adjusted operands. The adjustments differ between occurrences. Neither universal XOR equivalence nor a common set of constants is established.

Substitution results are stored as bytes with value:

**122 − 127 × substituted byte, modulo 256.**

Substitution bytes 0, 1, 2, and 255 therefore produce stored bytes 122, 251, 124, and 249. Signed versus unsigned interpretation of the loaded character does not change these final low-eight-bit results.

Endianness is unresolved and can matter because storage is accessed through both bytes and words.

The ordering below concerns visibly separated operations. It does not establish an additional total order among reads appearing within one arithmetic expression.

### Entry and context-mixing loop

Before any visible termination check, the operation prepares the third argument’s selector and combines four table contributions. Three contributions depend on selected state bytes. The result is stored into one accumulator element. Other accumulator elements require incoming values.

An external control initializes the context-mixing counter. **Every evaluation of the mixing guard rereads the context field at offset 244.** The guard also uses external controls; no fixed round count is established.

Each executed body:

- Computes a context-record base using the current counter and an external adjustment.
- Updates the four word destinations in first-through-fourth order.
- Subsequently computes and stores four accumulator results in order.
- Updates the counter using a control-dependent expression.

The context operand for each destination update is read for that update; the four operands are not established as a prefetched group. The body’s computed record base is distinct from the context-field value read by the guard. Changing the field during a body can affect the next guard without retroactively replacing the already computed base.

Accumulator stores are also sequential. Earlier writes can affect later reads when storage overlaps. The counter update must not be interpreted as an unconditional increment by one.

### Four final-record destination updates

After the mixing loop exits, four further destination updates occur, including when the first mixing guard exits immediately.

For **each update separately**, execution:

- Rereads the context field at offset 244.
- Uses that read minus one to select a 16-byte-stride record.
- Reads the context word at the corresponding supplied byte offset.
- Combines it with the appropriate accumulator value and writes that destination.

The four updates have **no established shared snapshot** of the field or context operands. The first destination write precedes the second field read; the second write precedes the third field read; the third write precedes the fourth field read.

Consequently, a destination overlapping the field can change the record selected for a later update. A destination overlapping a later context operand can change that operand without changing record selection.

No check rejects a zero field before the subtraction by one.

### Sixteen substitutions

The substitution-oriented body performs sixteen ordered byte writes before its bottom-of-body continuation decision.

Let **P0 through P15** identify the supplied destination selectors in write order. They are not proven consecutive or distinct.

| Destination | State source | Destination | State source |
|---|---|---|---|
| P0 | P0 | P8 | P8 |
| P1 | P5 | P9 | P13 |
| P2 | P10 | P10 | P2 |
| P3 | P15 | P11 | P7 |
| P4 | P4 | P12 | P12 |
| P5 | P9 | P13 | P1 |
| P6 | P14 | P14 | P6 |
| P7 | P3 | P15 | P11 |

For each destination, a selected state byte supplies a prepared selector, a byte-table address is constructed, a table byte is read, and the transformed byte is stored.

The sixteen address expressions have different adjustments. They must not be collapsed into one substitution function without additional evidence.

External substitution-control values are captured and reused within groups, with fresh captures around the seventh and thirteenth substitutions. This is not one immutable control snapshot for the whole body. The external reads used to form a group’s adjustments are not established as an atomic multi-value capture.

Source bytes and table contents are not snapshotted before all writes. An earlier intermediate-byte store can affect a later state-byte or table read when addresses overlap.

### Accumulators, saved words, and optional call

Four accumulator updates follow the substitutions. Each separately rereads the context field and reads its context operand before its accumulator store.

For the first three, captured adjustment terms cancel in the record index under 32-bit modular arithmetic. The fourth uses different terms; a common record index for all four is not established. The field itself remains a fresh read for each update.

Four saved-word writes then copy adjusted accumulator results using supplied **byte offsets**, rather than four-byte-scaled accumulator indices. They occur individually.

A separate control-region word is subsequently read and adjusted. An output-loop starting control is captured from external data **before** the conditional dependency decision.

If the signed predicate selects the call, F-d2332752ccd0 receives a supplied buffer address, an opaque second argument, and the same buffer address again. Its return value is unused. **After the call returns, the output-loop starting control is read again from external data and replaces the earlier capture.**

If the call is skipped, the earlier captured starting control remains in use. The post-call read is therefore a meaningful boundary, not a redundant assumption that the dependency preserves external data. The already evaluated call predicate is not reevaluated afterward.

### Output and return decision

An output loop uses the selected starting control. Each executed iteration reads an intermediate byte, performs a position-dependent table lookup, and stores one output byte. Position-table stride is 256 bytes.

The loop’s guards and address calculations use further external reads. A captured starting value does not freeze those later controls. Start, step, count, and output displacement remain unresolved; exactly sixteen output writes are not established.

After the loop, current progress is recomputed from saved progress and external adjustments. A signed predicate then either returns zero or selects continued processing.

There is no entry-level zero-length bypass. Substantial reads, writes, and a possible dependency call precede this return decision.

### Continued input and combination source

Continued processing reads an input-route control word. A signed shifted external value is also captured before the route executes.

The direct route reads input bytes using current progress and control-dependent displacement, applies position-dependent byte tables, and writes the primary block.

The alternative route populates a word workspace through nested table-lookup loops, reduces workspace words in place, and extracts bytes into the primary block. One extraction shift count is masked to eight bits, which does not establish a count below 32. Reached oversized-shift behavior remains **documented_only**.

Another predicate selects either saved words or a newly prepared auxiliary block as the primary-block combination source.

On the auxiliary path, a separate control-word read and signed predicate select between byte-table preparation and F-d2332752ccd0. The dependency receives auxiliary-data storage, an opaque second argument, and auxiliary-block storage. The return value is unused.

The auxiliary-path decision and call arguments are formed before the call. **After return, primary-block words, auxiliary-block words, and external adjustment and combination controls are read by the subsequent combination operations.** Those reads are not replaced by pre-call captures. Dependency changes to reachable blocks or external controls can therefore affect the combinations. Conversely, the already selected preparation route is not reconsidered.

### Interleaved primary-block completion and state reconstruction

The first three primary-block word updates occur within the selected source branch. Their writes are sequential.

Completion of the fourth primary word and reconstruction of state have the following established interleaving:

1. The fourth primary-word value is read and adjusted.
2. The **first destination pointer is redirected into state storage**.
3. The fourth primary-block word update is completed using the selected source storage.
4. A context-record base is formed for reconstruction, and the first state-word write occurs through the redirected first pointer.
5. The **second destination pointer is redirected**. Its context operand is read.
6. **Saved progress is assigned current progress plus 16.**
7. The second state-word write occurs.
8. The **third destination pointer is redirected**, followed by its context read and state-word write.
9. The **fourth destination pointer is redirected**, followed by its context read and state-word write.

The reconstruction record base uses the context base and a supplied selector multiplied by 16; it is not selected by rereading the field at offset 244.

This is not a simultaneous pointer redirection followed by a four-word write phase. In particular, the first redirection precedes the fourth primary-block write, and the saved-progress assignment lies between the first and second state-word writes, after the second context operand has been read.

No aliasing guarantee permits these changes to be moved across intervening reads or writes.

After the fourth state write, the context field is read again for the continuation predicate. The intermediate-byte destination base is reassigned to another supplied buffer before that predicate’s continuation decision.

If the predicate repeats the substitution body, that body uses the reassigned buffer. Otherwise, execution derives 1,024-byte-stride table-bank addresses, computes three accumulator results, replaces the third argument with a state byte and the fourth with an external value, and begins another outer iteration with the remaining accumulator calculation.

## Side effects

Direct effects include ordered byte and word reads and writes across context, tables, input, output, accumulators, saved words, primary and auxiliary blocks, workspace, and state storage.

Working execution state changes include individual destination-pointer redirections, progress assignments, table-base replacement, and intermediate-buffer reassignment. These changes occur at the boundaries specified above, not merely at phase completion.

No direct allocation, deallocation, logging, explicit exception reporting, or external I/O is visible. This says nothing about F-d2332752ccd0.

No rollback is established. Invalid memory, unsupported arithmetic behavior, or a failing or nonreturning dependency may leave earlier writes in effect. No thread-safety or concurrent-mutation contract is established.

## Dependencies

### F-d2332752ccd0

Two conditional call shapes are established:

| Call site role | Arguments |
|---|---|
| Before output | Supplied buffer address; opaque 32-bit argument; the same buffer address. |
| Auxiliary preparation | Auxiliary-data address; opaque 32-bit argument; auxiliary-block address. |

Neither second argument is established as a count, length, flag, or handle. Neither return value controls visible execution.

Ownership, overlap support, global effects, error behavior, and termination are **documented_only**. The dependency must not be assumed to preserve external controls, retain storage, release storage, or leave unrelated reachable memory unchanged.

The first path explicitly reloads the output starting control after return. The auxiliary path subsequently reads combination operands and controls rather than treating their pre-call contents as preserved.

### External data

External data supplies arithmetic adjustments, selectors, addresses, and predicates. Unknown numeric values do not erase established read boundaries.

Distinct reads of the context field, post-call controls, and later operands must remain distinct. Equally, explicitly captured values must not be replaced by arbitrary fresh reads.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Selector truncation.** With otherwise identical required state, changing only the upper 24 bits of the third argument leaves the initial prepared selector unchanged.

2. **Byte result.** A substitution lookup yielding 255 produces the one-byte value 249.

3. **Final-record reload.** If the first final-record destination overlaps the context field and changes it, the second update selects its record using the changed field, provided the resulting accesses are valid. Reusing the first field value is not equivalent.

4. **Later operand overlap.** If an earlier destination write replaces a later context operand, the later update reads the replacement. Prefetching all four operands would change behavior.

5. **Immediate mixing exit.** A first-guard exit skips the mixing body but still reaches the four final-record updates, each with its own field read.

6. **Substitution overlap.** An intermediate-byte write overlapping a later selected state byte affects that later source read. A sixteen-byte source snapshot is equivalent only under suitable noninterference conditions.

7. **Output-call reload.** If the first dependency call returns after changing the external starting control, output-loop initialization uses the reread value. If the call is skipped, initialization uses the earlier capture.

8. **Auxiliary-call effects.** If the auxiliary dependency returns after changing an auxiliary word or a subsequently read combination control, later primary-block combinations use those changed values. No particular dependency behavior is required by this example.

9. **Reconstruction ordering.** At the fourth primary-word write, the first destination pointer has already been redirected. The first state write precedes saved-progress assignment; the second follows it. Moving saved-progress assignment after all four state writes violates the established order.

10. **Return timing.** When the post-output predicate selects return, the result is zero and no continued input route executes. Earlier effects remain.

## Uncertainties

The following remain **documented_only**:

- Complete ABI and incoming execution-state layout.
- Concrete selectors, table contents, constants, and admissible ranges.
- Exact iteration counts, input/output extents, and termination.
- Endianness, unaligned-access behavior, and problematic shift semantics.
- Exact machine treatment of ambiguous signed arithmetic.
- Dependency behavior, ownership, and failure handling.
- Whether the visible entry requires a larger execution context.
- Algorithm identity, intended mode, and security properties.

No nonoverlap, memory-safety, constant-time, or thread-safety guarantee is established. Observable sequencing is established even where numeric results remain unresolved.

## Evidence

This contract derives from static inspection of the supplied restricted representation and dependency mapping, not from the prior draft or feedback as authority.

Static evidence establishes access widths and strides, ordered stores, repeated context-field reads, conditional calls, captured-versus-reloaded controls, interleaved reconstruction updates, and the sole explicit zero return.

Cryptographic interpretation remains inferred intent. Missing constants, target semantics, and dependency effects remain unresolved.

No runtime execution, smoke run, or test result supports this document.
