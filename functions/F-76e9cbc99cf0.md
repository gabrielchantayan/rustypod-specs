<!-- Trusted provenance: F-76e9cbc99cf0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-76e9cbc99cf0

## Purpose

F-76e9cbc99cf0 performs a stateful, table-driven transformation involving byte selection, four-word combinations, context records, byte emission, external output, and preparation of subsequent input. It conditionally invokes F-d2332752ccd0.

The supplied static evidence establishes access widths, address strides, ordered stores, control-flow relationships, an emission-destination reassignment, and the only explicit normal return value. It does not establish a complete standalone calling convention, concrete table contents, exact iteration counts, or a named algorithm.

**Inferred intent:** the four-word operations, sixteen emission sites, and 16-byte context-record spacing suggest block-oriented processing. They do not establish a particular algorithm, block mode, fixed output length, or security property.

This contract separates established behavior from inferred intent and **documented_only** unknowns. Unknown constants and incoming state are not replaced with conventional values.

## Interface

### Explicit inputs and result

The visible interface contains four explicit 32-bit inputs:

| Input role | Established use |
|---|---|
| First address-valued input | Base for 32-bit table reads; later replaced by a derived table base. |
| Second address-valued input | Base for further 32-bit table reads; later replaced by another derived table base. |
| Initial selector | Its low eight bits determine the first transformed selector. |
| Arithmetic adjustment | Participates in address calculations, loaded-word adjustments, complements, and signed arithmetic; later replaced by a static-storage value. |

The result is 32 bits wide. The only explicit normal return is zero. No nonzero status, output count, or checked-error result is established.

### Additional incoming state

The four explicit inputs are insufficient to initialize the visible computation. Additional incoming machine state and stack-backed storage supply:

- A context base with 16-byte record spacing and a 32-bit control field at byte displacement 244.
- Four writable word destinations.
- Byte state and a word workspace.
- Word-table and byte-table bases.
- An incoming emission-buffer base.
- A separate supplied buffer address used as both the first and third arguments of the post-emission F-d2332752ccd0 call.
- External input and output bases.
- Output displacement, progression state, and termination-related values.
- Control-array bases accessed through 32-bit indexed reads.
- An auxiliary source and dependency arguments.
- Selector positions used for byte offsets, word indices, and table segments.
- Intermediate arithmetic state consumed before any visible initialization.

The calling convention, complete initialization requirements, and valid ranges of these values remain **documented_only**.

### Storage roles and emission-base state

The following names describe access roles, not necessarily separate allocations:

| Storage role | Use |
|---|---|
| Byte state | Source of byte selectors and destination of four-word state updates. |
| Word workspace | Intermediate 32-bit transformation results. |
| Primary preparation buffer | Subsequent-input bytes and later four-word merges. |
| Auxiliary preparation buffer | Alternative merge source populated by lookup or dependency call. |
| Saved-word buffer | Four adjusted workspace words retained for a later merge. |
| Emission buffer | Byte region addressed by the current emission-buffer base. |
| Post-emission call buffer | Supplied address passed as both the first and third arguments of one dependency-call form. |

The **current emission-buffer base** initially has the incoming emission-buffer value. Its initial equality with the post-emission call-buffer address is not established.

After a nonterminating pass prepares subsequent state, the function replaces the current emission-buffer base with the post-emission call-buffer address. This replacement occurs before the emission-loop continuation predicate is evaluated, regardless of that predicate’s outcome. Later emission stores use the replacement base; no restoration of the incoming base is visible.

Sixteen unresolved selector positions are named **A through P**, following their grouping in the repeated four-source lookup stage. Their numeric values are unavailable. They are not established to be distinct or to form a permutation of 0 through 15.

### Preconditions

Normal execution requires every reached address to support its specified access:

- Byte reads and writes require the corresponding readable or writable extent.
- Word accesses require four-byte extent and whatever alignment the target requires.
- Context, tables, buffers, and controls must cover all computed addresses.
- Incoming intermediate state must be valid for this entry continuation.
- Control values must permit valid progression and termination where the caller requires termination.

The body supplies no visible validation for these conditions. A buffer sufficient for the initial emission base is not necessarily sufficient for later emission stores through the replacement base.

## Behavior

### Widths and arithmetic

Byte-state reads produce unsigned eight-bit selectors. A recurring transformation adds 218 and retains the low eight bits:

\[
s=(b+218)\bmod 256.
\]

Thus bytes 0, 38, and 255 produce selectors 218, 0, and 217. The initial explicit selector is reduced in the same manner; its upper 24 bits do not affect that first transformed selector.

Word loads, intermediate word results, and word stores are 32 bits wide. Word-table indices are scaled by four. Other address expressions use explicit segment strides of 256, 1,024, or 2,048 bytes.

Arithmetic includes addition, subtraction, multiplication, complement, bitwise operations, and right shifts. Some predicates interpret a computed word as signed and test its sign. Signed and unsigned right shifts both occur; they must not be collapsed into one convention.

A recurring combination has the mathematical core

\[
x+y+k+\bigl((-2x-k)\mathbin{\mathrm{OR}}(-2y-k)\bigr),
\]

with 32-bit intermediate values. Individual sites adjust operands or use different final corrections. The evidence does not justify replacing all such combinations with one operation, including ordinary XOR.

Unbounded arithmetic is not equivalent to the visible 32-bit computation. Exceptional shift behavior and the exact target treatment of signed arithmetic remain unresolved where the supplied representation is insufficient.

### Entry continuation

The first visible work depends on intermediate state supplied at entry.

An initial table read through the second address-valued input uses the transformed explicit selector. The adjusted loaded word is combined with a pre-existing intermediate value, and the result is stored into a selected workspace word.

A subsequent four-source table combination reads selected byte-state values and writes another workspace word. There is no preceding visible initialization that makes this a fresh transformation of only the four explicit inputs.

### Repeated word-round stage

A round-control value is initialized from static storage. Before each round body, a signed predicate involving that value and the context control field determines whether the stage exits.

Each entered round:

- Derives a context-record address using a 16-byte stride.
- Combines four context words with four workspace words.
- Writes four results, in order, through the current word destinations.
- Updates four selected workspace slots through table-driven combinations.
- Advances the round-control value using static-storage values.

The context-word offsets are A, E, I, and M, expressed as byte displacements. The corresponding workspace indices are A, N, K, and H, scaled by four. These addressing units are different.

The four table-mixing groups depend on byte-state selectors as follows:

| Result order | Selector sources by table role |
|---|---|
| First | A, B, C, D |
| Second | E, F, G, H |
| Third | I, J, K, L |
| Fourth | M, N, O, P |

This table describes dependencies, not a universal read order. At least one group loads its second-role table word before its first-role table word.

The initial round value, number of rounds, and progression are **documented_only**, because the controlling static values are absent.

### Terminal context combination

After the round stage exits, four further combinations are written through the same current word destinations.

Each terminal record number comes from a fresh read of the context control field, minus one. Each destination is written before the next terminal word is processed.

Consequently, replacing these reads with one cached control-field value requires an independent immutability and aliasing guarantee. No such guarantee is supplied.

A zero control field does not select a visible empty-context case. It participates in subtraction and record-address calculation.

### Sixteen-store emission stage

The emission-oriented stage executes its body at least once when reached. It performs sixteen byte stores before evaluating its continuation predicate.

Each emission operation reads a byte-state selector, derives a lookup address, reads a lookup byte, transforms that byte, and stores the low eight bits at the current emission base plus a selector displacement.

For lookup-byte value \(t\), the stored byte is

\[
(122-127t)\bmod 256.
\]

Signed versus unsigned interpretation of the lookup byte does not change these final eight bits.

The source-to-destination pairing and store order are:

| Store | Byte-state selector | Emission displacement |
|---|---|---|
| 1 | A | A |
| 2 | B | N |
| 3 | C | K |
| 4 | D | H |
| 5 | E | E |
| 6 | F | B |
| 7 | G | O |
| 8 | H | L |
| 9 | I | I |
| 10 | J | F |
| 11 | K | C |
| 12 | L | P |
| 13 | M | M |
| 14 | N | J |
| 15 | O | G |
| 16 | P | D |

These are incremental stores, not an established bulk write. Coincident destination displacements cause later stores to overwrite earlier ones. Aliasing with byte state or lookup storage may also make earlier stores affect later reads.

The sixteen lookup-address expressions contain differences that cannot be discarded solely because their surrounding structure is similar.

### Post-emission workspace, dependency call, and output

After emission, four workspace words are updated using context-derived words. Four adjusted words are then stored into the saved-word buffer in order.

For the first three context-record calculations, an adjustment contains the complement of a static word plus that word incremented by one. This adjustment is zero under 32-bit modular arithmetic. The fourth calculation uses a different adjustment and is not established to select the same record.

A control-array read and signed predicate may invoke F-d2332752ccd0. Its first and third arguments are the post-emission call-buffer address.

This call does **not** itself establish that the current emission base equals that address. During an initial pass, the call buffer and incoming emission buffer may differ.

After the optional call, a position-dependent lookup loop reads bytes through the **current emission base** and writes external output. Its addresses incorporate:

- An emission-buffer byte.
- A table-position stride of 256 bytes.
- A derived lookup index.
- The external output base and current displacement.

The derived index is not proven to remain inside a 256-byte segment. The loop is not proven to execute exactly sixteen times.

A new displacement is computed from progression state and static adjustments. A signed termination predicate can then return zero. That return precedes subsequent-input preparation and the emission-base replacement.

### Subsequent-input preparation

If execution does not return, a control-array predicate selects one of two preparation paths:

- **Direct byte-table path:** reads external input bytes, uses position-dependent byte tables with 256-byte spacing, and writes the primary preparation buffer.
- **Word-table path:** performs nested word-table reads using 2,048-byte and 1,024-byte spacing, stores temporary words, combines them, and extracts bytes into the primary preparation buffer.

The extraction path masks a shift count to eight bits. This does not prove that the resulting count is below 32. Behavior for larger reached counts is **documented_only**.

A later predicate selects a merge source:

- The auxiliary preparation buffer, populated by position-dependent lookups or F-d2332752ccd0.
- The saved-word buffer.

The primary buffer receives four ordered 32-bit merge writes at byte offsets A, E, I, and M. The first three occur within the selected branch; the fourth uses the source selected by that branch.

Four subsequent context combinations write 32-bit values into byte state at offsets A, E, I, and M. These destinations become the current word destinations for later rounds.

The progression value is assigned the current displacement plus 16 during this preparation sequence, after the first byte-state word store and before the remaining three stores.

### Emission-base replacement and continuation

After the four byte-state word stores, the function reads the context control field and computes intermediate values for the continuation decision.

It then **unconditionally assigns the post-emission call-buffer address to the current emission-buffer base**, before evaluating the continuation predicate.

This establishes all of the following:

- Replacement occurs whether the earlier post-emission dependency call executed or was skipped.
- Replacement occurs whether the continuation predicate repeats emission or exits toward outer table mixing.
- Replacement changes the address used for later emission stores and emission-buffer reads.
- The assignment does not itself copy bytes, emit output, or invoke the dependency.
- No equality between the old and replacement bases is required by the visible control flow.
- A return at the earlier termination predicate bypasses this assignment.

If the continuation predicate selects repetition, the next sixteen emission stores use the replacement base immediately.

If it selects outer table mixing, the replacement base remains current. No reset to the incoming base is visible before the later emission stage reached through outer continuation.

### Outer continuation

On leaving the emission-oriented loop, table bases are derived using 1,024-byte segment spacing. Further combinations update workspace and retained intermediate state.

The explicit inputs are repurposed: the first two become derived table bases, the selector becomes a selected byte-state byte, and the arithmetic adjustment becomes a static value. Another incoming arithmetic value is replaced by −218.

Execution then returns to the outer repetition. This boundary has no unconditional return and does not restore the incoming emission-buffer base.

## Side effects

Established effects include:

- Ordered byte writes through the current emission-buffer base.
- Byte writes to external output.
- Word writes through supplied and later rebound destinations.
- Byte and word updates to preparation buffers and workspace.
- Rebinding of the four word destinations into byte state.
- Replacement of the current emission-buffer base with the post-emission call-buffer address.
- Conditional calls to F-d2332752ccd0.
- Repeated reads from context, controls, tables, and static storage.

The emission-base replacement is a change to retained execution state, not a direct write to buffer contents. It redirects subsequent accesses even when execution leaves the emission loop.

No allocation, release, or ownership transfer is explicitly shown. This does not establish that F-d2332752ccd0 preserves ownership, memory, or global state.

Writes are incremental, with no visible rollback. Faults or nonreturning dependency calls may occur after partial modification.

Permitted aliasing is unknown. Neither general in-place operation nor interchangeability of the incoming emission buffer and replacement buffer is established.

## Dependencies

### F-d2332752ccd0

| Call form | Arguments and timing |
|---|---|
| Post-emission conditional call | First and third arguments are the same supplied call-buffer address; the second is unresolved. Occurs after saved-word stores and before external output processing. |
| Auxiliary preparation alternative | Auxiliary source, unresolved second argument, and auxiliary preparation buffer. Occurs before the auxiliary merge. |

Neither return value is used.

Operation, argument meaning, overlap support, ownership, global mutation, and failure behavior are **documented_only**. Neither call is established to be a copy operation.

The post-emission call-buffer address also supplies the later emission-base replacement, even when that call is skipped. The replacement is not derived from a dependency return value.

Reads after either call must not be assumed to reproduce pre-call values without an independent dependency contract.

## Acceptance examples

These are conditional static acceptance examples, not executed tests.

1. **Initial selector truncation.** Selectors differing only above bit 7 produce the same first transformed selector, with other relevant state equal.

2. **Selector wraparound.** A selected byte of 38 produces selector zero, not 256 or a clamped value.

3. **Emission arithmetic.** Lookup bytes 0, 1, and 2 produce stored bytes 122, 251, and 124.

4. **Overlapping emission destinations.** If A and N resolve to the same destination, the second emission store overwrites the first, assuming normal completion of both.

5. **Skipped round body.** An initial round predicate selecting exit produces no round-body iteration; terminal context combinations still follow.

6. **Zero context control.** A terminal read of zero participates in the record-number calculation as zero minus one. No checked empty-context return is established.

7. **Distinct initial and replacement bases.** Suppose the incoming emission buffer and post-emission call buffer are disjoint. The first reached emission pass writes the incoming buffer. If subsequent preparation completes and emission repeats, the next pass writes the call buffer.

8. **Skipped call, retained replacement.** Suppose the post-emission dependency predicate skips its call. If execution nevertheless reaches completed preparation, the emission-base replacement still occurs.

9. **Exit toward outer mixing.** Suppose preparation completes and the continuation predicate exits the emission loop. The base is already replaced. If later outer processing reaches emission, those stores use the replacement address, absent unrelated external mutation.

10. **Return before replacement.** If the post-output termination predicate selects return, the result is zero. Subsequent preparation and that pass’s emission-base replacement do not occur; earlier writes remain observable.

11. **Dependency mutation.** If F-d2332752ccd0 changes memory read afterward, subsequent reads must reflect that storage. A preserved pre-call snapshot is unsupported.

12. **Insufficient buffer extent.** Storage valid for initial emission but invalid for reached replacement-buffer accesses has no specified checked-error response.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and intended external entry point.
- Initialization of incoming intermediate state.
- Numeric selector positions A through P.
- Static constants governing predicates, corrections, and increments.
- Exact iteration counts, output extent, and termination guarantees.
- Table contents, extents, and semantic meaning.
- Word byte order and target alignment requirements.
- Permitted overlap among context, tables, buffers, and controls.
- Initial equality or inequality of the incoming emission base and post-emission call-buffer address.
- Target semantics for exceptional shifts and insufficiently resolved signed operations.
- Dependency effects on globals, memory validity, and ownership.
- Fault handling, synchronization, and interruption behavior.
- Any named algorithm or cryptographic property.

The initial relationship between the two buffer addresses is unresolved; the later unconditional base replacement is established. Unknown layout must not erase that state transition.

## Evidence

Established claims derive from the supplied static body: access widths, address expressions, ordered stores, repeated control-field reads, dependency-call arguments, explicit zero return, and the assignment of the post-emission call-buffer address to the emission base before the continuation test.

The replacement appears after subsequent-state preparation and before either continuation outcome. Neither the skipped-call branch nor the outer-mixing outcome bypasses it once that point is reached. The earlier explicit return does bypass it.

No dependency implementation, static-storage contents, calling context, target instruction trace, or runtime observations were supplied. No runtime tests have been performed.

Block-oriented processing is inferred intent. Unresolved constants, layouts, target semantics, and dependency behavior remain documented rather than converted into unsupported guarantees.
