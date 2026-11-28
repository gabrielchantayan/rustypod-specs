<!-- Trusted provenance: F-0f1d49e0efaf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0f1d49e0efaf

## Purpose

F-0f1d49e0efaf performs a stateful, table-driven transformation involving byte-selected word lookups, ordered four-word transfers, sixteen ordered byte substitutions, conditional dependency calls, and position-dependent output encoding.

The supplied body begins with substantial execution state already established. This contract therefore describes a **visible continuation**, not a complete independently callable interface. The four explicit inputs do not determine its behavior without the inherited state, external constants, and table contents.

**Established static evidence:** byte and 32-bit word accesses, 16-byte context-record strides, four accumulator-lane updates, ordered output writes, two conditional calls to F-d2332752ccd0, and a sole visible normal return of zero.

**Inferred intent:** the structure resembles a block-oriented transformation with intermediate processing, a distinct terminal byte stage, and preparation of subsequent input. Algorithm identity, direction, mode, and security properties are not established.

**documented_only:** exact output values, normal iteration counts, and the complete entry convention remain unresolved.

## Interface

### Explicit inputs and return

| Input | Width and interpretation | Visible role |
|---|---|---|
| First table address | 32-bit, presented as signed; used as an address | Base for selected word reads; replaced when the outer transformation restarts. |
| Second table address | 32-bit, presented as signed; used as an address | Another word-table base; also replaced on restart. |
| Initial index contribution | Signed 32-bit | Contributes to the first visible word-table address; replaced before later outer iterations. |
| Initial word adjustment | Unsigned 32-bit | Adjusts the initial table word and an inherited pointed-to word; replaced before later iterations. |

The only visible normal return is a 32-bit zero. No nonzero error return, validation result, or dependency-status propagation is visible.

### Inherited state

Execution additionally requires:

- A context address with word-oriented records and a 32-bit control field at byte offset 244.
- Sixteen selector values used for byte positions and accumulator indexing.
- Initialized state bytes, accumulator words, and other scratch contents.
- Four writable word destinations and a preselected readable word address.
- Word-table, substitution-table, position-table, input, output, and auxiliary addresses.
- Position, progress, and termination-control state.
- Selector-indexed word flags.
- Two opaque values passed to F-d2332752ccd0 at different call sites.
- External values used in address arithmetic, word combinations, and branch predicates.

These are requirements of the visible continuation, not a recovered public argument list.

### Selector and layout terminology

A–P are documentation labels for inherited selector values. Their numerical values and distinctness are unknown.

| Role | Selectors |
|---|---|
| Context and buffer word offsets, measured in bytes | A, B, C, D |
| Accumulator word indices | A, E, M, I |
| First four-source lookup group | A, F, G, H |
| Second four-source lookup group | B, J, K, I |
| Third four-source lookup group | C, L, M, N |
| Fourth four-source lookup group | D, E, O, P |

An accumulator index selects a word at four times the selector value in bytes. A context or buffer offset selects the byte displacement directly. These units must not be interchanged.

Visible address strides include four bytes per word-table entry, sixteen bytes per context record, 256 bytes between position-specific byte-table regions, and 1,024- and 2,048-byte word-table group offsets. These strides do not establish allocation extents.

### Preconditions and errors

Every reached address must support the indicated byte or word access, including reads of inherited contents before visible initialization. No bounds, alignment, null-pointer, or buffer-size validation is visible.

No disjointness guarantee is supplied. Equal selectors, overlapping word ranges, or overlap between output, state, context, tables, and externally read constant storage can make access order observable. This is not evidence that every such arrangement executes successfully.

Invalid memory, unresolved arithmetic behavior, or abnormal dependency execution has no specified recovery or rollback.

## Behavior

### Width and arithmetic rules

State-byte selections are unsigned 8-bit reads. Their initial normalization is:

\[
n=(b+218)\bmod256.
\]

This bounds only the normalized byte value. Later index expressions include external adjustments, multiplication, complements, and bitwise operations; the final table address is not established to lie within a 256-entry table.

Word combinations use 32-bit additions and bitwise ORs of adjusted operands. Stage-specific adjustments differ. Their structure alone does not justify replacing them with XOR or another familiar primitive.

Signed and unsigned interpretations both matter. Several predicates test the sign of a 32-bit composite expression. Some right shifts explicitly use signed interpretations. Byte-extraction shift counts are reduced to eight bits, not demonstrably to the range 0–31.

Low-byte output arithmetic is established where values are stored as bytes. A complete bit-exact model of all word and address expressions still requires the target’s signed-overflow, address, and oversized-shift semantics.

### Entry-stage completion

The continuation first reads a word from an inherited table using the initial index contribution and other inherited arithmetic state. It combines the adjusted result with an inherited pointed-to word. That pointed-to word occurs in multiple read expressions; a single cached read is not established.

State-byte selections M and N then drive reads through the first and second explicit table bases. Their results complete a word written to accumulator lane M.

Selections D, E, O, and P drive four table-source contributions whose combination is subsequently written to accumulator lane I.

Accumulator lanes A and E are **not independently targeted** during this entry-stage completion. Their subsequent values are inherited only insofar as the ordered writes to M and I, or other permitted storage overlap, do not affect them. In particular:

- If A or E equals M, the write targeting M also updates that lane.
- If A or E equals I, the later write targeting I also updates that lane.
- If M equals I, both writes target the same accumulator word, with the I-targeted write occurring later.

The two entry writes must not be modeled as independent simultaneous assignments.

### Repeated context-record processing

A constant-derived counter controls a repeated stage. Before each possible body execution, the context control field at byte offset 244 is read and incorporated into a sign-based predicate.

An admitted body selects a context record using a constant-adjusted counter and a 16-byte stride. It performs these word transfers in order:

| Order | Accumulator source | Context byte offset | Destination |
|---:|---|---|---|
| 1 | A | A | First inherited word destination |
| 2 | E | B | Second inherited word destination |
| 3 | M | C | Third inherited word destination |
| 4 | I | D | Fourth inherited word destination |

Each transfer combines the accumulator and context words using the stage’s adjusted word arithmetic.

The body then recomputes accumulator lanes A, E, M, and I in that order. The four lookup groups are those listed under Interface. Their sources are two inherited word-table bases followed by the two explicit table bases.

Reads and writes occur progressively. Earlier destination writes or accumulator updates may affect later reads through overlap. Neither a snapshot of all source words nor simultaneous accumulator replacement is established.

The counter advances by a constant-derived expression. The next admission check rereads the control field. Zero body executions are possible; a conventional round count or unit increment is not established.

### Terminal four-word transfer

After the repeated stage exits, another four-word transfer occurs, even if no repeated body executed.

The order and pairings remain A/A, E/B, M/C, and I/D. Each context address uses a record index formed from the control field minus one, with a sixteen-byte stride.

The control field is read separately for all four addresses. A write affecting that field can therefore change later address calculations.

A zero control value is not rejected. Its corresponding expression selects record index minus one; successful execution requires the resulting address to be valid.

### Ordered sixteen-byte substitution stage

The next stage performs sixteen byte writes to the working output buffer:

| Write | Destination selector | State-byte selector |
|---:|---|---|
| 1 | A | A |
| 2 | E | F |
| 3 | M | G |
| 4 | I | H |
| 5 | B | B |
| 6 | F | J |
| 7 | O | K |
| 8 | N | I |
| 9 | C | C |
| 10 | J | L |
| 11 | G | M |
| 12 | P | N |
| 13 | D | D |
| 14 | L | E |
| 15 | K | O |
| 16 | H | P |

Each write depends on a selected state byte, a computed substitution-table address, and a byte read at that address. If the substitution byte has bit pattern \(s\), the stored byte is:

\[
(122-127s)\bmod256.
\]

Address adjustments differ between writes. Similar-looking expressions are not evidence of one identical substitution mapping.

Repeated destinations retain the listed order. Overlap with state or substitution storage may make an earlier write affect a later read.

#### External-value read and cache boundaries

For this subsection, **S** denotes one external 32-bit value used repeatedly in substitution addressing. This is a documentation label, not an additional input or a claim that the value is immutable.

The source establishes three cache groups:

| Writes | Established caching boundary |
|---|---|
| 1–6 | After selecting the first state byte, a read of S supplies a cached complement. A further cached adjustment is derived from that complement. These cached values are reused through write 6. Write 1 also refers separately to S in its address expression. |
| 7–12 | Before selecting the seventh state byte, S is read into a raw-value cache. After that byte selection, S is read again for a complement cache, and separately for an incremented adjustment. Write 7 also refers separately to S in its address expression. Writes 8–12 reuse the group’s cached values. |
| 13–16 | Before selecting the thirteenth state byte, S is read into a new raw-value cache. After that selection, separate reads supply a new complement and incremented adjustment. Write 13 also refers separately to S in its address expression. Writes 14–16 reuse these caches. |

Thus, neither “read S once for all sixteen writes” nor “reread S at every use” matches the visible behavior.

Writes that modify S’s storage do not retroactively change cached values. They can affect subsequent explicit reads, including group refreshes. Within a compound address expression, this contract does not invent a finer evaluation order than the supplied representation establishes.

### Accumulator update and saved words

After write 16, the function updates accumulator lanes A, E, M, and I in order using context words. Control-field reads remain separate.

The first three record addresses use the final substitution group’s cached complement and incremented adjustment. If the reads supplying those two caches observed the same 32-bit value, their sum cancels modulo \(2^{32}\), so each address uses its then-current context control value as the record index.

That cancellation is conditional. The caches originate from separate reads; an unconditional single-value substitution would conceal their read boundary.

The fourth accumulator update derives a different adjustment from another external value. It is not established to select the same record as the first three.

Four adjusted accumulator words are then written to the saved-word region at byte offsets A, B, C, and D, in that order. Equal or overlapping destinations remain significant.

### First optional dependency call and encoded output

A word flag at selector A scaled by four controls an optional call to F-d2332752ccd0. Its first and third arguments are the same auxiliary-buffer address; its middle argument is an inherited opaque value.

The encoded-output counter is assigned from an external-value read before this conditional call. **If the call occurs, the counter is reassigned from a fresh read of that external value after the call returns.** Consequently, the called dependency may change the value that initializes the encoding loop. On the no-call path, the earlier read supplies the counter.

The encoding loop performs, per admitted iteration:

- A byte read from the working output buffer.
- A read from a position-specific byte table.
- A byte write to the external output buffer.

Position-table regions use a 256-byte stride. Both source and destination addressing contain external adjustments. The surrounding sixteen-byte structure does not establish exactly sixteen encoding iterations.

After encoding, output-position state is replaced by an expression involving saved progress and externally read values. A termination predicate is evaluated. If it selects return, the function returns zero without preparing another input.

### Preparation of subsequent input

On continuation, a selector-indexed word flag chooses between:

- **Direct byte-table preparation:** external input bytes are translated through position-specific byte tables into prepared-input storage.
- **Word-table preparation:** grouped word lookups populate larger scratch storage; selected scratch words are combined; extracted bytes populate prepared-input storage.

The second path uses 1,024- and 2,048-byte table-group strides. Exact loop bounds, extraction positions, and valid shift counts remain unresolved.

A further condition selects the material combined with prepared input:

- One branch prepares auxiliary bytes, either by position-table translation or by F-d2332752ccd0.
- The other branch uses the previously saved words without that auxiliary-preparation call.

Four word combinations update prepared input at byte offsets A, B, C, and D, in order.

For the auxiliary-preparation dependency call, the first argument is an auxiliary-input address, the second is a different inherited opaque value, and the third is auxiliary scratch.

### State restart

Prepared input is combined with context words and written into the state-byte region at offsets A, B, C, and D. The context record used here is selected by A with a sixteen-byte stride; it must not be assumed to be record zero.

Progress is recorded as the current output position plus sixteen. Subsequent working byte output is redirected to the auxiliary buffer.

A context-dependent predicate then either repeats the sixteen-byte substitution stage directly or rebuilds four word-table bases and resumes outer word processing.

Rebuilt bases use selector-scaled 1,024-byte offsets. The rebuild path completes accumulator lanes A and E before restarting; M and I are completed at the beginning of the next outer iteration. These remain ordered, potentially aliasing writes.

## Side effects

The visible body writes inherited word destinations, accumulator storage, state bytes, prepared input, auxiliary storage, saved words, larger word scratch, working byte output, external encoded output, and continuation position/progress state.

Some initial destinations are inherited addresses and are later redirected into state storage. They are not all established as private scratch at entry.

There is no visible allocation or release operation. No ownership transfer is established.

F-d2332752ccd0 may have additional effects. Equal first and third arguments do not establish an in-place-copy contract. Neither call site proves preservation of context, tables, external values, or other memory.

External reads must retain their established cache boundaries when overlap or dependency effects are relevant. No rollback is visible after earlier writes.

## Dependencies

### F-d2332752ccd0

| Call site | First argument | Second argument | Third argument |
|---|---|---|---|
| After saved-word generation | Auxiliary buffer | First opaque inherited value | Same auxiliary buffer |
| Auxiliary preparation | Auxiliary input | Second opaque inherited value | Auxiliary scratch |

Neither return value is visibly consumed.

Operation, argument meanings, access extents, overlap restrictions, failure behavior, pointer retention, allocation/release behavior, and global effects are **documented_only**.

External tables, constants, and inherited execution state are additional prerequisites, not identified callable dependencies.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Byte normalization wraps.** A selected byte of 38 normalizes to zero; 255 normalizes to 217. Subsequent address arithmetic still applies.

2. **Output arithmetic is byte-limited.** Substitution bytes 0, 1, and 255 produce stored bytes 122, 251, and 249, respectively.

3. **Entry aliasing updates other named lanes.** If A equals M but differs from I, and no other overlap affects the word, the initial M-targeted write determines lane A’s subsequent value. It does not retain its prior contents merely because A was not independently targeted.

4. **Two entry targets may coincide.** If M equals I, both entry writes reach the same accumulator word. The later I-targeted write is the final write from that pair.

5. **No repeated body still permits terminal writes.** Immediate rejection of the first repeated-stage admission check does not skip the terminal four-word transfer.

6. **Substitution caches survive intervening writes.** If write 2 changes S’s storage, the established cached values used by writes 3–6 remain unchanged. Later group-refresh reads can observe the modified storage.

7. **A refresh is not one atomic snapshot.** If separate reads supplying a group’s raw value, complement, and incremented adjustment observe different values, those contributions remain distinct. Replacing them with one common value is not justified.

8. **Dependency changes can initialize encoding.** If the first optional call executes and changes the external value used for the encoding counter, the post-call read—not the pre-call cached value—supplies that counter.

9. **Termination skips preparation.** A return-selected post-encoding predicate prevents subsequent input preparation and its dependency call.

10. **Zero control is not a validation error.** A terminal address calculated from a zero control value uses record index minus one. Successful execution remains conditional on valid storage.

## Uncertainties

The following remain **documented_only**:

- Complete entry ABI and initialization requirements.
- External-value contents, types where unresolved, and stability between distinct reads.
- Selector values, distinctness, and legal ranges.
- Table contents, allocation extents, and valid input domain.
- Exact numeric loop bounds and mode predicates.
- Endianness connecting word writes with byte reads.
- Signed-overflow, address-overflow, and oversized-shift behavior.
- Alignment requirements.
- Dependency behavior and permitted memory effects.
- Allowed aliasing and concurrency.
- Algorithm identity and security properties.
- Termination for all reachable states.

These unknowns do not erase established ordering or cache lifetimes. Conversely, established cache lifetimes do not prove that separate external reads observe equal values.

## Evidence

This contract derives from static inspection of the supplied body and the opaque dependency mapping. The prior draft and reviewer feedback are not independent behavioral evidence.

The supplied body establishes the access widths, selector-scaled layouts, ordered entry writes, context-control rereads, sixteen-byte write order, three substitution cache groups, conditional post-dependency counter refresh, preparation branches, restart structure, and sole visible normal return.

Block-oriented intent is inferred, not identified as a specific algorithm.

No implementation access, runtime execution, smoke run, or tests were available or performed. The acceptance examples express static consequences and conditional obligations, not observed runtime results.
