<!-- Trusted provenance: F-dc9f712a3ab5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dc9f712a3ab5

## Purpose

F-dc9f712a3ab5 is a stateful, table-driven byte transformation with block-oriented processing and byte-at-a-time output emission.

**Established static evidence:** the supplied representation shows input-byte reads, position-dependent lookup tables, four-word intermediate state, optional repeated transformation stages, a sixteen-write byte-output stage, conditional dependency calls, and a single explicit return value of zero. Processing advances a working position by 16 before testing an exit condition.

**Inferred intent:** the structure resembles a block transformation with a schedule and inter-block mixing. That resemblance does not establish a particular algorithm, encryption or decryption direction, mode, padding scheme, or security property.

**Contract boundary:** the four declared arguments are insufficient to describe execution. The representation also consumes incoming machine state and numerous pre-existing stack values. Their initialization is absent. This document therefore specifies visible behavior and ordering, while marking unresolved entry conditions, predicates, and transformations as **documented_only**.

## Interface

### Declared arguments and result

The visible interface has four 32-bit argument slots:

| Argument | Visible interpretation | Established use |
|---|---|---|
| First | Signed 32-bit working value | Adjusted before the initial byte transfer; subsequently controls byte-emission progression and processing transitions. |
| Second | Signed 32-bit address contribution | Contributes to the initial lookup address; later replaced by a byte-derived arithmetic contribution. |
| Third | Unsigned 32-bit address contribution | Contributes twice its value to the initial lookup address; later replaced by a byte-derived bitwise expression. |
| Fourth | Unsigned 32-bit adjustment | Subtracted from the first argument and added to both initial transfer addresses; later replaced by a value read from global storage. |

The result occupies 32 bits. The only explicit normal return shown is **zero**. There is no established success/failure interpretation for that value, no distinct error result, and no visible successful-return path carrying an output length.

The function may continue indefinitely if its exit predicate never selects the return path. Termination for arbitrary entry states is not established.

### Additional required entry state

The following conceptual resources are consumed, although their binding to a supported caller interface is unknown:

- A destination byte-buffer base.
- A lookup-source base, a lookup-row selector, and an additional address contribution.
- A current processing position and limit-related values.
- An input byte-buffer base.
- A schedule/context base with a 32-bit field at byte offset **244**.
- Bases for byte lookup tables and word lookup tables.
- Sixteen byte-position offsets and four accumulator indices.
- A writable byte-stage buffer.
- A prior-state workspace.
- A secondary-input base and secondary transformation tables.
- Three selector-storage bases.
- Opaque values passed to dependencies.
- Global words used in address calculations, arithmetic, and branch decisions.

These resources are not automatically interchangeable with the four declared arguments.

### Widths, layouts, and access requirements

Visible accesses distinguish:

- **8-bit bytes** for input, output, and byte-table entries.
- **32-bit words** for schedule entries, accumulators, selector values, and word-table entries.
- **16-byte stride** for schedule rows.
- **256-byte stride** for position-specific byte-table rows.
- **1,024-byte stride** for word-table banks.
- **2,048-byte stride** for one level of secondary-table grouping.

The sixteen byte positions are referred to here as **A through P**, assigned according to their roles in the byte-stage traversal. These are specification labels, not numeric offsets. The supplied evidence does not establish that their offsets are distinct or cover exactly 0 through 15.

Four word accesses use the offsets associated with A, E, I, and M. Separately, four accumulator locations are selected through scaled indices associated with A, F, K, and P. Confusing byte offsets with word indices would change the memory layout.

Valid execution requires every selected address to support the indicated access width. The visible body does not validate null pointers, buffer bounds, table extents, selector ranges, or word alignment.

## Behavior

### 1. Entry performs a byte transfer before checking termination

The first visible action adjusts the first argument by subtracting the fourth argument. A byte is then read through the lookup-source address and written through the destination address.

The source address combines:

- The lookup-source base.
- The incoming row selector multiplied by 256.
- Twice the incoming third argument.
- A fixed displacement of −252.
- An incoming extra address contribution.
- The incoming second and fourth arguments.

The destination address combines its buffer base, an incoming destination-position contribution, and the incoming fourth argument.

The initial transfer is not preceded by a visible length, pointer, or termination check. Consequently, a call that immediately reaches the zero-return path can still have performed an output write.

The validity of this entry operation depends on state not initialized within the supplied representation.

### 2. Control alternates between emission and block preparation

After a byte transfer, a computed predicate determines whether execution can prepare the next byte directly or must enter the block-processing path.

The predicate uses 32-bit arithmetic, bitwise operations, and global words. Its exact numeric meaning is **documented_only**. It is not established as a simple comparison against 16, even though sixteen-position processing is evident elsewhere.

On the block-processing path:

1. The working processing position increases by **16**.
2. A limit-related predicate is evaluated.
3. If that predicate selects termination, the function returns zero.
4. Otherwise, the next block’s state is prepared.

The increment precedes the return decision. No block input reads or dependency calls from the following preparation stage occur on that terminating branch.

### 3. Input preparation selects one of two paths

A 32-bit selector is read through selector storage.

One branch constructs a scratch byte sequence through position-dependent byte tables. Each visible source-byte use first forms the unsigned 8-bit value:

**(source byte + 254) modulo 256.**

The transformed byte contributes to a computed index in a table row spaced 256 bytes from adjacent position rows. The full index also depends on global words and bitwise arithmetic. A direct identity or substitution-table interpretation is not established.

The alternative branch calls **F-026d9bfbb983** with four arguments, in this order:

1. The input-buffer base.
2. The current processing position plus a global-word contribution.
3. An opaque 32-bit value.
4. The scratch destination address.

The visible caller does not consume a return value from this dependency.

The branch predicate must not be replaced with an assumed Boolean flag test. Its simplification depends on unresolved global values.

### 4. Prepared input is saved and combined with schedule data

After either preparation path, four 32-bit values are copied from the prepared scratch region to a saved-input region, in A, E, I, M order.

A separate four-word working state is then formed. For each lane, the function reads:

- A prepared-input word.
- The schedule/context field at byte offset 244.
- A word from the schedule row selected by that field, using a 16-byte row stride.

The context field is read separately for the visible lane calculations. The body does not establish one immutable snapshot of that field.

The combining expressions use subtraction, doubling, complement, bitwise OR, addition, and sign-derived contributions. Their resemblance to simpler logical operations is not sufficient to specify them as XOR without resolving their constants and arithmetic assumptions.

### 5. A context-dependent branch performs additional word-table processing

A predicate involving the context field at offset 244 selects whether an additional transformation sequence runs.

When selected, the sequence:

- Reads bytes from the four-word working state.
- Applies the unsigned 8-bit adjustment described above.
- Uses the adjusted values in computed word-table indices.
- Reads four word-table contributions for each output accumulator.
- Combines those contributions in a defined arithmetic sequence.
- Stores the resulting four accumulators in order.

The visible bank-address structure includes a bank index multiplied by 1,024 and an entry index multiplied by four. This establishes address spacing, not bounds on the computed entry index.

A nested stage then selects schedule rows through a decreasing working counter. Each iteration first updates the four-word working state from accumulators and schedule words, then performs another set of word-table reads and accumulator updates.

The number of iterations, legal context-field range, and numeric exit boundary are **documented_only**.

After this repetition, another schedule-row combination updates the working state. The row is selected through an incoming index; it is not established as a fixed row number.

Some values used in this portion of the supplied representation have no visible initialization before use. Accordingly, complete numeric outputs for this branch cannot be derived from the supplied evidence alone.

### 6. Sixteen ordered byte writes produce the byte-stage buffer

The function performs sixteen byte writes to the byte-stage buffer. Each write obtains a byte through a computed lookup address and stores the low eight bits of:

**111 × lookup byte + 95.**

The destination traversal is a permutation of the position labels:

| Write order | Working-state byte position | Destination position |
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

This table specifies position relationships and write order, not concrete byte offsets.

The lookup-address expressions are not all textually identical. Several use different sign-derived or global-word contributions. Treating them as one uniform substitution requires additional evidence.

The stored byte is determined modulo 256. Whether the intermediate lookup byte is treated as signed or unsigned does not change that final residue, although signedness can matter elsewhere in the computation.

### 7. Accumulators are mixed with schedule and secondary or prior state

After the sixteen byte writes, four accumulators are updated using words from another selected schedule row.

A subsequent predicate chooses between two state-mixing paths.

**Secondary-input path:**

- Reads another selector.
- Either constructs secondary bytes through position-specific byte tables, or builds word intermediates from grouped lookup tables and combines them.
- In the grouped-table branch, extracts byte results using computed right shifts and byte-width conversions.
- Combines four words from the resulting secondary scratch region with the accumulators.

The displayed shift-count expression is masked to eight bits. That does not establish that every possible count lies between zero and 31. Larger-count behavior requires the actual execution semantics and is **documented_only**.

**Prior-state path:**

- Reads four words from the existing prior-state workspace.
- Combines those words with the accumulators.

The scratch region constructed in the secondary-input path is distinct from the prior-state region used by the alternative path. They must not be collapsed into one conceptual buffer.

The fourth accumulator result is retained until the branch join and then stored.

### 8. An optional in-place dependency call precedes prior-state replacement

Another selector is read and tested using a 32-bit arithmetic predicate.

If selected, the function calls **F-d2332752ccd0** with:

1. The byte-stage buffer address.
2. An opaque argument.
3. The same byte-stage buffer address.

The first and third arguments are exactly aliased. The dependency’s return value is not consumed.

After that call, or immediately when it is skipped, four saved-input words replace the prior-state workspace in A, E, I, M order. Thus the new prior state comes from prepared input saved earlier, not from the byte-stage output.

A byte-emission counter is reset using global-word arithmetic, and the byte-stage buffer becomes the source for subsequent emission.

### 9. Emission is itself table-driven

For an emitted byte, the function reads a byte from the current byte-stage source, applies the unsigned 8-bit adjustment, and computes contributions for the next lookup address.

The next outer iteration performs a position-dependent byte-table read and writes one byte to the destination.

The counter progression and destination-position arithmetic depend on global words. The evidence supports bytewise emission following block processing, but not a fully resolved output length or conventional contiguous-output contract.

## Side effects

- Destination-buffer writes begin before the first visible termination decision.
- Byte-stage-buffer writes occur before the optional call to F-d2332752ccd0.
- Prior-state replacement occurs after that optional call.
- Scratch memory holds prepared input, saved input, working state, accumulators, secondary bytes, prior state, and grouped-table intermediates.
- No explicit allocation or release operation appears in the visible body.
- No ownership transfer is established for any buffer or table.
- Dependency-induced mutation, allocation, release, exceptions, or other effects remain unknown.
- Global storage is read repeatedly. No explicit global write appears in the visible body, but dependencies must not be assumed to preserve globals.
- No rollback is visible. Writes performed before a return or an abnormal memory access are not visibly undone.
- No direct logging, filesystem, network, or diagnostic operation is established.

Aliasing matters. The evidence does not provide a general non-overlap guarantee among input, output, tables, contexts, and workspaces. Earlier writes can affect later reads when addresses overlap. Only the deliberate same-buffer dependency call is explicitly established as an aliasing relationship.

## Dependencies

| Opaque ID | Visible invocation contract | Unknown behavior |
|---|---|---|
| F-026d9bfbb983 | Four arguments; input base, adjusted position, opaque word, scratch address. Called on one input-preparation branch. Return value unused. | Bytes produced, memory extents, global mutation, ownership effects, failure and termination behavior. |
| F-d2332752ccd0 | Three arguments; byte-stage buffer, opaque value, same byte-stage buffer. Called conditionally after accumulator mixing and before prior-state replacement. Return value unused. | In-place transformation, memory extents, global mutation, ownership effects, failure and termination behavior. |

Neither dependency may be assumed pure, infallible, memory-preserving, or ownership-neutral.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Immediate limit termination still permits an initial write.**  
   Given valid entry addresses and state selecting the terminating limit branch, the initial byte transfer occurs, the processing position advances by 16, and the result is zero. A replacement that checks the limit before any destination write changes visible behavior.

2. **Input preparation paths remain distinct.**  
   Given a selector choosing F-026d9bfbb983, the direct byte-table preparation path is not also performed by the caller. The dependency receives the four arguments in the stated order.

3. **Byte-stage affine conversion wraps.**  
   If one selected lookup returns a byte with numeric value 0, its stored byte is 95. A lookup value of 1 produces 206; a value of 2 produces 61. These examples depend on the lookup result, not on unresolved lookup indices.

4. **Permutation is preserved.**  
   If a working-state byte at B is selected for the second byte-stage write, the destination is F. A position-preserving rewrite would not match the visible mapping.

5. **Optional dependency observes old prior state.**  
   If F-d2332752ccd0 is selected and can observe the prior-state region, the caller has not yet replaced that region with saved input. The replacement follows the call.

6. **Previous state is saved input, not produced output.**  
   Assuming distinct regions and no dependency mutation of saved input, the four replacement prior-state words equal the prepared-input words saved before transformation.

7. **In-place call aliasing is exact.**  
   Whenever F-d2332752ccd0 is invoked, its first and third pointer values are equal.

8. **Bounds are a precondition, not a reported error.**  
   An invalid selected table address has no established error-return behavior. It is outside the valid-memory contract; zero must not be specified as an invalid-pointer result.

## Uncertainties

The following remain **documented_only**:

- The supported entry convention and initialization of additional incoming state.
- Numeric global-word values and whether they are stable during execution.
- Concrete position offsets, accumulator indices, and their distinctness.
- Exact branch predicates, selector meanings, loop bounds, and output length.
- Complete arithmetic transformation semantics after resolving global values.
- Byte order for interpreting groups of bytes as words.
- Required alignment and handling of unaligned word accesses.
- Behavior of address overflow and oversized shifts in the actual execution environment.
- Whether apparent block layouts always occupy sixteen contiguous bytes.
- Dependency ownership, mutation, failure, and termination behavior.
- Safety under overlap, concurrency, reentrancy, or asynchronous mutation.
- Any cryptographic identity or security property.

Arithmetic should be interpreted with explicit attention to 32-bit widths, signed sign tests, logical versus arithmetic shifts, and byte truncation. Unbounded mathematical-integer simplification is not an adequate substitute for those distinctions.

## Evidence

This contract is based exclusively on the supplied static representation and opaque dependency mapping.

Established observations include the initial byte write, processing-position increment of 16, sole explicit zero return, access widths and strides, context field at offset 244, conditional dependency calls, sixteen byte-stage writes and their ordering, affine byte conversion, and replacement of prior state from saved prepared input.

Algorithmic purpose beyond table-driven block processing is inferred, not established. Unresolved constants and missing entry-state initialization prevent a complete numeric input-to-output specification.

No runtime tests have been performed.
