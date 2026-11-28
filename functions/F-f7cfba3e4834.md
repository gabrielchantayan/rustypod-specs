<!-- Trusted provenance: F-f7cfba3e4834; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f7cfba3e4834

## Purpose

F-f7cfba3e4834 performs a stateful, table-driven transformation involving byte substitutions, four-word combinations, a schedule organized at a 16-byte stride, and conditional preparation of subsequent input.

Its observable behavior includes writes to working-state words, sixteen ordered byte writes, position-dependent output-table reads, output-byte writes, and conditional calls to F-d2332752ccd0. The only explicit normal return produces the 32-bit value zero.

**Inferred intent:** the structure resembles a block-oriented, encoded transformation with repeated rounds and optional chaining. The evidence does not establish a named algorithm, encryption or decryption direction, mode, padding rule, or public API.

**Scope limitation:** the four visible arguments are not a complete invocation interface. The supplied representation also consumes substantial incoming machine and stack state before establishing it locally. This contract describes the exposed behavior without inventing the missing initialization or reducing unresolved predicates to conventional loop bounds.

## Interface

### Explicit arguments

| Argument | Width and interpretation | Established use |
|---|---|---|
| First table address | 32-bit address-bearing value | Base for indexed 32-bit reads during the initial transformation |
| Second table address | 32-bit address-bearing value | Base for another family of indexed 32-bit reads |
| Initial word reference | Pointer to a 32-bit word | Dereferenced during the initial transformation |
| Initial adjustment | Unsigned 32-bit value | Participates in initial address calculations and arithmetic |

These roles describe initial use, not immutable bindings. On an outer-loop continuation, both table addresses are replaced by addresses derived from another table family, the word reference is replaced by a computed table-entry reference, and the adjustment is replaced by a value obtained from external data.

The initial word reference is read, not directly written through in its argument role. Aliasing can nevertheless make its referent writable through another address.

### Additional incoming context

The behavior also requires:

- A schedule/context address with a 32-bit field at byte offset 244.
- Multiple table bases for word lookup, byte substitution, input preparation, auxiliary preparation, and output mapping.
- A byte-addressable substitution source and destination.
- Four writable word destinations.
- Input, output, auxiliary, and control-data addresses.
- Current and saved position values, boundary values, and sixteen byte-position selectors.
- Existing contents of several working regions.
- Values obtained from external constant or data locations.

The allocation boundaries, initialization procedure, calling convention, and full relationship between this context and the explicit arguments are **documented_only**.

### Return and errors

The sole explicit normal return is a 32-bit zero, reached after an output-mapping phase and a subsequent continuation decision.

No distinct error return, null check, allocation failure path, or explicit validation is established. Zero must not be interpreted as proof that pointers, sizes, selectors, or table contents were validated.

Termination for arbitrary incoming context is not established.

### Preconditions

For a defined execution of the represented operations:

- Every evaluated byte address must be readable or writable as required.
- Every evaluated word address must support the required 32-bit access under the target’s alignment rules.
- The incoming context must initialize all consumed state.
- Table and buffer extents must cover the actual computed addresses.
- The environment must supply the required external values.

These are execution requirements, not checks performed by the function. No supported empty-input case or minimum buffer size can be derived solely from the visible arguments.

## Behavior

### Numeric model

The representation distinguishes 8-bit byte accesses from 32-bit word accesses. Address calculations are expressed using 32-bit quantities.

Byte-derived selectors repeatedly undergo the normalization

\[
n=(b+218)\bmod 256,
\]

where \(b\) is an unsigned byte. The mask applies to the adjusted byte, not to the entire later address calculation. It therefore does not prove that the final lookup remains within 256 entries.

Word combinations use addition, multiplication by negative constants, complement, bitwise OR, and bitwise XOR. Branches commonly test whether a resulting 32-bit quantity is negative after signed interpretation. Signed casts preceding some right shifts also affect the predicates.

A faithful machine-level interpretation must preserve 32-bit intermediate results and the distinction between signed and unsigned interpretation. Replacing these expressions with unbounded integer arithmetic can change addresses and branch outcomes. Exact overflow and shift semantics remain subject to confirmation of the target instruction behavior.

A recurring word-combination family has the mathematical shape

\[
a+b+\bigl((-2a-c)\mathbin{\mathrm{OR}}(-2b-c)\bigr)+c
\]

over 32-bit bit patterns. Some instances use different additive adjustments. Without the external values, this family must not be treated as established XOR or another familiar operation.

### Working-region layout

Relative to the beginning of the word-work region, the representation locates other working-region bases as follows:

| Relative byte displacement | Role |
|---:|---|
| 0 | Word-work region |
| 16 | Prepared-input byte region |
| 32 | Auxiliary byte region |
| 48 | State-byte region |
| 64 | Saved-state word region |
| 80 | Expanded word-work region |

These are base relationships, not proven allocation sizes. In particular, a word-work access scales its selector by four, while a byte-region access does not. Depending on selector values, regions described separately here may overlap.

No byte order is established. Word writes subsequently observed as bytes must follow the target’s actual memory layout.

### Entry transformation

Execution enters the transformation body without a preliminary boundary check.

The first visible phase computes and stores two word-work results. It uses:

1. Bytes from the state-byte region to derive lookup addresses.
2. A word from one incoming lookup base and a word through the initial word reference.
3. Indexed reads through the first and second explicit table addresses.
4. A second word-combination chain involving the other incoming lookup base.

Thus, a context that eventually requests no continuation can still cause lookup reads and working-state writes before returning.

Two other word-work lanes are consumed later without initial establishment in this first visible phase. Their incoming contents, or initialization outside the supplied representation, matter.

### Schedule-controlled repetition

The next phase repeatedly evaluates an arithmetic sign predicate involving a loop-control value and the context field at offset 244.

When the predicate permits an iteration:

- A schedule address is formed with a 16-byte record stride.
- Four word results are written to the current word destinations, in destination order.
- Those writes occur before the following recomputation of four word-work lanes.
- The recomputation uses state-byte selectors and four word-table families.
- The loop-control value advances using an expression involving external data, not an established unconditional increment of one.

After the loop exits, four more destination-word writes occur. Their schedule addresses are based on the context field minus one, multiplied by 16, plus the respective lane displacement.

This final group is present even when the preceding repetition executes zero times. Whether a zero or negative context field is valid cannot be established.

The four word destinations are assigned to addresses within the state-byte region during later continuation processing. Their initial provenance is not shown. It is therefore unsafe to classify all destination writes as local-only or all as caller-visible.

### Sixteen-byte substitution phase

After the final schedule-word writes, execution enters a body that runs at least once.

For describing its byte order, let **A–P** denote sixteen semantic selectors. Their numeric values are unresolved. The labels do not imply consecutive offsets, uniqueness, or ascending order.

Each row below performs a state-byte read, a substitution-table byte read through a computed address, and a destination-byte write. Rows occur in the listed order.

| Order | State-byte selector | Destination selector |
|---:|---|---|
| 1 | A | A |
| 2 | F | E |
| 3 | G | M |
| 4 | H | I |
| 5 | B | B |
| 6 | J | F |
| 7 | K | O |
| 8 | I | N |
| 9 | C | C |
| 10 | L | J |
| 11 | M | G |
| 12 | N | P |
| 13 | D | D |
| 14 | E | L |
| 15 | O | K |
| 16 | P | H |

The byte written is the low eight bits of

\[
122-127t,
\]

where \(t\) is the selected substitution-table byte. The address expressions differ among some rows; a single uniform table-index rule is not established.

The rows are not an atomic permutation of a captured input block. A prior destination write can affect a later read if the corresponding regions alias.

### State update and saved-state construction

After the sixteen byte writes:

- Four word-work lanes are updated in order using further schedule reads.
- Four words are written into the saved-state region.
- Each saved word includes external-value-dependent arithmetic adjustments.
- A control-data word is read and used in a signed predicate.

The first three schedule addresses in this update use one family of adjustments. The fourth uses an adjustment derived from a shifted external value. Their record indices must not be assumed equal.

If the control predicate permits it, F-d2332752ccd0 is called with three arguments, the first and third being the same working-buffer address.

### Output mapping

A subsequent predicate-controlled loop:

- Reads a byte from the substitution destination.
- Computes an index into a position-dependent byte table.
- Uses a 256-byte stride between position tables.
- Writes the selected table byte to a computed output address.

A 256-byte position stride establishes table organization, not a bound on the complete computed address. Neither a sixteen-iteration count nor a conventional contiguous output slice is proven without resolving the constants and loop predicate.

Any preceding dependency call occurs before this output mapping. Its possible effects on buffers and external state must therefore be included when determining the actual output.

### Boundary decision and next-input preparation

After output mapping, the function derives a new position from saved position state and external values. It then evaluates a signed continuation predicate.

If that predicate selects return, the function returns zero immediately. No subsequent input-preparation or auxiliary-preparation operation occurs on that path.

Otherwise, a control-data predicate selects one of two input-preparation paths:

- **Byte-table preparation:** source bytes are mapped through position-specific byte tables into the prepared-input region.
- **Expanded-word preparation:** source bytes select 32-bit entries from a multidimensional table. The address layout includes strides of 2048 bytes and 1024 bytes, followed by four-byte entry scaling. Nested word combinations and byte extraction then populate the prepared-input region.

The extraction path includes a computed shift count masked to eight bits. A mask to eight bits is not proof that the count is below 32. Exact behavior for larger counts requires the target’s shift semantics.

### Auxiliary selection and continuation

Another position-dependent predicate selects the companion data to combine with prepared input:

- One branch prepares the auxiliary region through byte tables or a call to F-d2332752ccd0.
- The other uses the saved-state region without that auxiliary preparation.

Four prepared-input words are then combined with the chosen companion region, in lane order.

Next, four new state words are derived from prepared input and schedule reads. During this process:

- The four word destinations are rebound to the state-byte region.
- A saved position is assigned the current position plus 16.
- The substitution-destination binding is replaced by a working-buffer address.

A further predicate either repeats the inner body or transfers control to an outer continuation.

On outer continuation, the function derives word-table bases with 1024-byte strides, recomputes two word-work lanes, replaces the explicit argument bindings described above, and re-enters the initial transformation phase.

## Side effects

### Direct effects

Established direct writes include:

- Word-work and expanded word-work updates.
- Four ordered word-destination writes during each permitted schedule iteration.
- Another four word-destination writes after that loop.
- Sixteen ordered substitution-destination byte writes per substitution phase.
- Saved-state word writes.
- Output-byte writes during output mapping.
- Prepared-input and auxiliary-region writes on their respective branches.
- Position and address-binding changes retained across internal iterations.

There is no explicit allocation, release, file operation, logging operation, or synchronization operation in the visible body.

### Ordering and aliasing

No general non-aliasing guarantee is established.

Schedule fields and external data appear in multiple read expressions. They are not uniformly captured as one immutable snapshot. In particular, the context field at offset 244 is referenced separately when forming successive final schedule addresses.

If a destination aliases schedule storage, a prior write may affect a later schedule read. Likewise, substitution writes may affect subsequent state or lookup reads when regions overlap.

The contract must preserve the displayed ordering between completed writes, subsequent statement-level reads, and calls. Exact machine-load order inside a compound arithmetic expression is not established by this evidence.

### Ownership

No ownership transfer is established for any argument or context address. The visible body performs no explicit release.

This does not establish that F-d2332752ccd0 preserves allocations, external data, buffers, or global state. Its behavior is unknown.

## Dependencies

### F-d2332752ccd0

Two conditional call forms are visible:

| Call form | Argument relationship |
|---|---|
| Working-buffer operation | Working-buffer address, opaque descriptor, same working-buffer address |
| Auxiliary preparation | Auxiliary-source address, opaque descriptor, auxiliary-region address |

Both use three arguments. No return value is visibly consumed.

**documented_only:** argument meanings, descriptor width and layout, valid overlap, bytes accessed, failure behavior, ownership effects, global mutation, and preservation guarantees.

The first form establishes that the caller can pass identical first and third addresses. It does not establish that the dependency supports arbitrary overlap.

### External data

Numerous external values influence address arithmetic, data adjustment, signed predicates, shift counts, and loop progression. Their values and mutability are not supplied.

Consequently, fixed round counts, complete table extents, exact block bounds, and specific mode-selection conditions remain unresolved.

## Acceptance examples

These are conditional review criteria, not executed tests.

1. **Byte normalization boundary.** A state byte of 38 normalizes to zero; a state byte of 255 normalizes to 217. Later address arithmetic still applies.

2. **Substitution-byte truncation.** If a lookup selects byte value zero, the destination byte is 122. If it selects one, the destination byte is 251. If it selects 255, the destination byte is 249. These examples do not determine the lookup address.

3. **Skipped schedule repetition.** If the schedule-loop predicate rejects its first iteration, no repeated-iteration destination writes occur. The subsequent four final schedule-word writes still occur.

4. **Aliased substitution storage.** If substitution source state and destination overlap, earlier byte writes must be visible to later reads that reach the same addresses. Capturing all sixteen source bytes in advance is not equivalent unless non-aliasing or equivalent contents are established.

5. **Permitted working-buffer call.** If its control predicate succeeds, F-d2332752ccd0 receives identical first and third addresses before output mapping begins.

6. **Immediate post-output return.** If the continuation predicate selects return, the result is zero after the preceding output operations. Next-input preparation and auxiliary preparation are not executed.

7. **Saved-state companion branch.** If the companion-selection predicate chooses saved state, the combination uses that region; auxiliary preparation is not performed on that branch.

8. **Externally changed context.** If a dependency changes data read later by the function, subsequent behavior must reflect those later reads. Preserving the pre-call value is acceptable only with independent evidence that the value is unchanged or already captured.

## Uncertainties

The following are **documented_only**:

- Complete entry interface and initialization.
- Numeric selector values, selector uniqueness, and valid selector ranges.
- External data values and their stability.
- Endianness, alignment guarantees, and exact target shift behavior.
- Buffer sizes, overlap restrictions, and complete table bounds.
- Simplified meanings of the arithmetic predicates.
- Fixed iteration counts and supported context-field values.
- Dependency behavior and failure propagation.
- A named algorithm or public cryptographic contract.
- Invalid-input behavior, concurrency safety, and reentrancy.
- Termination for arbitrary incoming state.

The 16-byte schedule stride and sixteen-byte-write phase support a block-oriented interpretation. They do not independently establish a public 16-byte-block interface or tail-handling policy.

## Evidence

**Established static evidence:** the supplied representation contains byte and 32-bit word accesses; external-value-dependent arithmetic; a context field at byte offset 244; 16-byte schedule strides; sixteen ordered substitution writes; conditional calls to F-d2332752ccd0; input-preparation alternatives; saved-state and auxiliary companion paths; nested continuation; and one explicit zero return.

**Inferred intent:** repeated table-driven block transformation with encoded state and optional chaining.

**Unavailable evidence:** dependency implementation, caller initialization, resolved external data, target-instruction confirmation, and execution observations.

No runtime tests have been performed. Acceptance examples express conditional behavioral obligations and arithmetic consequences, not observed execution results.
