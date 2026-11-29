<!-- Trusted provenance: F-c5213f44fcaf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c5213f44fcaf

## Purpose

F-c5213f44fcaf alternates between emitting individual output bytes and preparing another transformed group. Group preparation includes conditional input acquisition, ordered word copies, context-dependent word transformations, sixteen byte substitutions and stores, auxiliary or previous-group processing, an optional dependency call, and replacement of previous-group scratch contents.

**Established static evidence:** accesses include 8-bit bytes and 32-bit words; the processing position advances by 16 at group boundaries; context records use a 16-byte stride; and several lookup-table families participate.

**Inferred intent:** the structure resembles a block-oriented cryptographic transformation. This does not establish an algorithm, operating mode, public block size, or security property. The position increment does not establish the iteration counts of loops whose bounds depend on unavailable data words.

This is a partial behavioral contract. The supplied representation reads incoming machine state beyond its four explicit inputs, depends on data words whose values are unavailable, and consumes an intermediate value before any visible assignment. It therefore does not establish a self-contained public API or a complete numerical input-to-output mapping.

## Interface

### Explicit inputs and return

The displayed interface has four explicit 32-bit inputs.

| Input | Established use |
|---|---|
| First | Signed-typed working position, subsequently modified by subtraction and byte-position calculations. |
| Second | Unsigned working value participating in the first output lookup; later replaced with a reduced source byte. |
| Third | Unsigned working value combined bitwise into the first output lookup; later derived from the reduced byte. |
| Fourth | Unsigned adjustment subtracted from the first input and included in the initial destination and lookup addresses; later replaced with a loaded data word. |

These inputs are not established to be a conventional buffer-and-length interface. Entry begins within a byte-emission phase.

The return is 32 bits. The only explicit normal return produces zero. No nonzero return, error classification, or caller interpretation of zero is supplied.

### Required additional entry state

Execution also depends on incoming values identifying:

- Source, final destination, and temporary-output storage.
- Input, saved-input, working-word, accumulator, auxiliary, and previous-group scratch regions.
- A processing position and termination-related values.
- A context base with a 32-bit field at byte offset 244.
- Byte-table and word-table bases.
- Control-selector objects.
- An auxiliary source.
- Opaque dependency arguments.
- Byte offsets, word indices, table selectors, and other working values.

The transport and initialization of this state are **documented_only**. These roles must not be promoted to additional public parameters without further evidence.

### Widths, layouts, and notation

Established access and addressing widths include:

- 8-bit loads and stores.
- 32-bit integer loads, stores, and working values.
- Four-byte scaling for word indices.
- A 16-byte context-record stride.
- A 256-byte stride for position-dependent byte-table regions.
- A 1,024-byte stride for selected word-table regions.
- A 2,048-byte stride in auxiliary word-table selection.

The context field at offset 244 supplies a record-selection value and participates in further-processing control. Its valid range and semantic meaning are unknown.

For the ordered byte stage, \(O_0\) through \(O_{15}\) designate incoming offset roles in source-access order. They are descriptive labels, not established numeric offsets. They need not be distinct or equal to 0 through 15. The recurrent word-access offsets are \(O_0\), \(O_4\), \(O_8\), and \(O_{12}\).

Some incoming values serve as byte offsets in one operation and scaled word indices or table selectors in another. Units must follow the particular access.

### Preconditions and error limits

Every reached access requires suitable accessible storage at its calculated address. This includes the initial final-destination byte: the body does not check completion before attempting that store.

Required storage includes all selected source bytes, table entries, context words, scratch values, destination bytes, and memory required by dependencies. Word alignment requirements, exact capacities, and permitted overlap are not established.

There is no visible validation of bounds, pointers, alignment, scratch initialization, or output capacity. There is no visible error-return path for invalid storage or dependency failure. Fault handling and dependency failure behavior remain **documented_only**.

## Behavior

### Initial byte emission and control flow

The first input is reduced by the fourth input. A byte-table lookup supplies a byte written to the final destination.

The destination combines the destination base, an incoming displacement, and the fourth input. The lookup combines a table base, a position-dependent region with a 256-byte stride, the second and third inputs, another incoming working value, and the fourth input. Its effective index is not established to be a simple 0–255 substitution index.

The lookup and store precede the first visible group-boundary termination decision. An empty-work interpretation therefore does not justify moving termination ahead of the initial store.

After emission, a signed expression determines whether to emit another byte from the current group or enter group-boundary processing. On the byte-continuation path, the routine:

- Reads a byte from the current group at a calculated position.
- Adds 254 and retains eight bits, equivalent to subtracting two modulo 256.
- Derives the working values for another position-dependent lookup and destination store.

On the group-boundary path, the processing position increases by 16 before a separate termination expression is evaluated. Taking its return branch produces zero without acquiring another group.

Both boundary expressions depend on unavailable data words. Neither is established to be an ordinary position-versus-length comparison.

### Input acquisition and saving

When group preparation continues, a selected 32-bit control entry chooses one of two acquisition paths.

**Direct acquisition:** a loop reads individual source bytes using the advanced processing position. Each source byte is reduced by two modulo 256, then used in position-dependent lookup addressing. The fetched bytes are stored into input scratch. The loop count and complete lookup index remain unresolved.

**Dependency acquisition:** F-026d9bfbb983 receives four arguments, in order:

1. Source base.
2. Advanced processing position plus a loaded adjustment.
3. Opaque incoming value.
4. Input-scratch address.

Its return value is not used. Continued execution reads input scratch, but the call site alone does not establish how the dependency populates it.

After either path, four 32-bit copies transfer input-scratch words into saved-input scratch, in the recurrent lane order. Each copy reads its source and writes its destination before the next copy. These are not established to be a simultaneous snapshot: overlapping addresses can affect later reads.

### Initial context combination: separate selection per lane

The initial context transformation performs four ordered working-word stores. **Each lane separately reloads the 32-bit field at context offset 244.** Each loaded selection addresses a context record using the 16-byte stride.

The established cross-lane order is:

1. Read the first input-scratch word; reload the context-selection field; read the selected context word; store the first working word.
2. Read the second input-scratch word; reload the field again; read the selected context word; store the second working word.
3. Read the third input-scratch word; reload the field again; read the selected context word; store the third working word.
4. Reload the field again; read the selected fourth context word; read the fourth input-scratch word; store the fourth working word.

The working-word stores are therefore interleaved between context-selection reads. No supplied overlap restriction prevents a working-word store from changing the field, a later input word, a later context word, or other subsequently accessed storage.

A single cached selection reused for all four lanes is not generally equivalent. A single-record description is valid only under additional conditions establishing that all four selection reads produce the same value.

After these stores, the field at offset 244 is read again for the extended-processing decision. That fifth read need not equal any earlier read.

The word combinations contain arithmetic and bitwise expressions involving unavailable data words. The evidence does not justify replacing them with a named operation such as XOR or addition.

### Extended word-table processing

A signed condition selects an extended processing path. When selected, it reads working-state bytes, reduces them modulo 256 after adding 254, and accesses selected word-table regions. Table results are combined into accumulator words.

Further processing traverses context records while reducing a working record position by one per iteration. Ordered working-word stores and accumulator updates occur within this traversal. A final context combination writes working words before byte substitution.

The record range, iteration count, complete indices, and numerical combination functions remain unresolved. An intermediate value used in the repeated lookup-address calculations has no preceding visible assignment. This path cannot be treated as a complete executable definition.

When extended processing is skipped, byte substitution uses the initial working-word results. Subsequent accumulator processing still reads accumulator storage; skipping this path does not establish that those reads are initialized.

### Ordered byte substitution and placement

The next stage performs sixteen working-byte reads, byte-table lookups, and temporary-output byte stores. Each working byte is reduced by two modulo 256 before further lookup-address calculations.

Conditional on a fetched table byte having value \(t\), the stored byte is:

\[
(111t+95)\bmod 256.
\]

The final eight-bit result is the same for signed or unsigned interpretation of the fetched byte. This formula specifies the encoding of a fetched byte, not the unresolved lookup-selection function.

| Access order | Working-byte offset | Temporary-output offset |
|---:|---:|---:|
| 1 | \(O_0\) | \(O_0\) |
| 2 | \(O_1\) | \(O_5\) |
| 3 | \(O_2\) | \(O_{10}\) |
| 4 | \(O_3\) | \(O_{15}\) |
| 5 | \(O_4\) | \(O_4\) |
| 6 | \(O_5\) | \(O_9\) |
| 7 | \(O_6\) | \(O_{14}\) |
| 8 | \(O_7\) | \(O_3\) |
| 9 | \(O_8\) | \(O_8\) |
| 10 | \(O_9\) | \(O_{13}\) |
| 11 | \(O_{10}\) | \(O_2\) |
| 12 | \(O_{11}\) | \(O_7\) |
| 13 | \(O_{12}\) | \(O_{12}\) |
| 14 | \(O_{13}\) | \(O_1\) |
| 15 | \(O_{14}\) | \(O_6\) |
| 16 | \(O_{15}\) | \(O_{11}\) |

This establishes sixteen ordered stores, not sixteen distinct destination addresses. Coincident offsets permit overwriting. Overlap with working state or tables can let an earlier store change a later read, so precomputing all sixteen results is not generally equivalent.

### Accumulator and auxiliary processing

After the byte stage, four accumulator-word updates combine accumulator contents with words from another context-record selection.

A subsequent branch chooses between:

- Generating auxiliary scratch and combining its four words into the accumulators.
- Combining four previous-group scratch words into the accumulators.

Auxiliary generation itself selects either position-dependent byte lookups from the auxiliary source or a larger word-table path. The latter loads scratch words, combines them through nested processing, and extracts bytes using calculated shifts.

The extraction shift count is masked to eight bits. That mask permits values above 31; it does not establish valid 32-bit shift counts or a target rule that reduces counts modulo 32.

**No direct store through the temporary-output base is shown in this accumulator/auxiliary stage.** Nevertheless, accumulator stores, auxiliary-byte stores, and auxiliary word-scratch stores can change temporary-output bytes through overlapping addresses. The generated bytes are not guaranteed to remain unchanged before the optional dependency call. Preservation requires an external non-overlap or equivalent preservation condition.

### Optional processing and previous-group replacement

A selected control word is tested against an expression derived from a loaded data word. When the condition holds, F-d2332752ccd0 receives:

1. Temporary-output address.
2. Opaque incoming value.
3. The same temporary-output address.

The first and third arguments alias exactly. The caller does not use the return value.

After the optional call returns, or immediately when it is skipped, four ordered copies transfer the then-current saved-input words into previous-group scratch. The direct copy sources are saved-input storage, not temporary output. Their contents need not still equal the originally acquired input if intervening aliasing stores or a dependency changed them.

Finally, the routine resets the byte-emission working position using a loaded data word and selects temporary output as the current group. Processing then resumes through the byte-emission control flow.

## Side effects

Established direct effects include:

- Byte stores to the final destination.
- Byte and word stores to scratch regions.
- Sixteen ordered temporary-output byte stores per reached substitution stage.
- Processing-position and working-state changes.
- Four ordered previous-group word replacements.
- Conditional calls to two dependencies.

The body shows no explicit allocation, release, ownership transfer, erasure, rollback, or fault-recovery operation. This does not establish corresponding restrictions on either dependency.

The static ordering establishes that certain stores precede later accesses or calls. **It does not guarantee their visibility or persistence after a fault or nonreturning dependency.** Fault-observation rules are unavailable; subsequent overlapping stores or dependency effects may overwrite earlier values. No transactional or durable-output guarantee follows from the absence of explicit rollback.

Referenced data words are loaded at multiple points. Their values must not be assumed immutable across calls or overlapping writes. Dependencies are not established to preserve context, tables, scratch, output, or other reachable state.

No thread-safety, reentrancy, or interrupt-safety guarantee is established.

## Dependencies

| Opaque function ID | Established call-site behavior | Unresolved contract |
|---|---|---|
| F-026d9bfbb983 | Conditional acquisition call with four ordered arguments; input scratch is the fourth; return value unused. | Transformation, write extent, required initialization, ownership, pointer retention, global effects, errors, and return behavior. |
| F-d2332752ccd0 | Conditional three-argument call with identical first and third temporary-output addresses; return value unused. | Overlap support, transformation, write extent, ownership, pointer retention, global effects, errors, and return behavior. |

Subsequent caller execution is conditional on a dependency returning and leaving every later accessed address valid. The call sites do not prove either condition.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

1. **Store before boundary return.** Given valid selected addresses and a path returning at the first group-boundary termination check, an initial destination-byte store precedes that check. Checking termination before attempting any store changes the established order. No post-fault persistence is implied.

2. **Byte reduction.** A selected source byte of 0 reduces to 254; 1 reduces to 255; 2 reduces to 0. Saturation or checked-underflow failure would not match.

3. **Fetched-byte encoding.** Conditional on lookup results of 0, 1, and 2, the corresponding stored bytes are 95, 206, and 61. These examples do not determine the lookup addresses.

4. **Repeated context selection.** Suppose the first working-word store overlaps the selection field at offset 244 and changes it from a value selecting record A to one selecting record B, with all accesses otherwise valid. The second lane reloads the field and selects using its new value. Reusing record A solely because the first lane selected it is not equivalent.

5. **Acquisition order.** When F-026d9bfbb983 is selected and returns, its call precedes the four saved-input copies. Its return value does not control a visible status branch.

6. **Permutation placement.** With distinct offsets and non-overlapping storage, the lookup associated with \(O_1\) stores at \(O_5\), while that associated with \(O_{13}\) stores at \(O_1\).

7. **Repeated destinations.** If two listed destination offsets coincide, the later listed store overwrites the earlier byte at that address at that point in execution. Later stores or dependency effects may change it again.

8. **Auxiliary-stage overlap.** If a reached accumulator or auxiliary-scratch store overlaps a generated temporary-output byte, that byte can change before F-d2332752ccd0. If no reached store overlaps it and no other mutation occurs, the absence of direct temporary-output stores in that stage preserves it.

9. **Optional call and replacement.** When selected, F-d2332752ccd0 receives identical first and third addresses. After it returns, previous-group replacement reads saved-input storage as it then exists, including any changes the dependency made there.

10. **Normal return.** Reaching the explicit return yields the 32-bit value zero. This does not classify the operation as successful.

## Uncertainties

The following remain **documented_only**:

- Referenced data-word values and mutability.
- Complete entry-state layout and calling convention.
- Exact boundary predicates, iteration counts, and valid position ranges.
- Full lookup indices and required table capacities.
- Numerical offsets, distinctness, and permitted overlap.
- Scratch initialization, including accumulator reads on paths skipping extended processing.
- The missing initialization of an intermediate used in repeated table addressing.
- Byte order, alignment requirements, and target fault behavior.
- Signed overflow, negation, right-shift, and out-of-range shift semantics.
- Dependency contracts, ownership effects, and preservation guarantees.
- Algorithm identity and context-record meaning.
- Visibility or persistence after faults, nonreturning calls, or later mutation.

Explicit eight-bit reductions and stores establish the stated modulo-256 byte behavior. They do not justify replacing all mixed signed/unsigned 32-bit expressions with unbounded arithmetic or assuming every signed operation wraps.

## Evidence

This contract derives from static inspection of the supplied representation. No runtime tests have been performed; no dependency body or additional implementation material has been inspected.

Direct evidence supports the access widths and strides, context-field offset, four separate initial lane-selection reloads with intervening working stores, subsequent control-field reload, ordered byte placement, dependency argument order, saved-input copy sources, and sole explicit return value.

The accumulator/auxiliary stage contains no direct temporary-output-base stores, but its other stores lack a supplied non-overlap guarantee. Likewise, preceding stores and the absence of explicit rollback establish execution order, not persistence or fault visibility.

Cryptographic purpose remains inferred intent. Missing constants, incomplete incoming state, arithmetic ambiguities, and dependency effects remain explicit limits rather than assumed behavior.
