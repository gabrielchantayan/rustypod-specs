<!-- Trusted provenance: F-566af03ca7eb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-566af03ca7eb

## Purpose

F-566af03ca7eb performs a stateful, table-driven byte transformation. Its observable work includes immediate byte publication, repeated input preparation, word-sized mixing, optional table rounds, sixteen ordered staging writes, conditional dependency calls, and feedback-storage updates.

**Established static evidence:** The first operation copies a byte between computed addresses. No validation precedes that copy. The only explicit normal return supplies the 32-bit value zero, after a block-position update and a signed termination predicate.

**Inferred intent:** Sixteen-unit block advancement, four-word state operations, and feedback-like storage suggest a block-oriented transformation. They do not establish an algorithm, operating mode, encoding, or security property.

The four explicit arguments are insufficient to determine behavior. Inherited register state, incoming stack-associated values, external words, selectors, tables, and existing working storage also participate. This contract therefore describes the observable structure and its unresolved prerequisites, not a complete standalone four-argument API.

## Interface

### Explicit arguments

| Argument | Represented width and interpretation | Established uses |
|---|---|---|
| First | Signed 32-bit value | Byte-position calculations, signed predicates, negation, and position advancement. |
| Second | Unsigned 32-bit value | Entry source-address calculation; subsequently replaced with a normalized working byte. |
| Third | Unsigned 32-bit value | Entry source-address calculation; subsequently derived from the second argument. |
| Fourth | Unsigned 32-bit value | Both entry addresses; subsequently replaced with an external word. |

These uses do not establish conventional pointer, length, or capacity meanings. In particular, the first argument must not be treated as a validated byte count.

### Implicit inputs and storage

Execution additionally requires:

- Output and source bases, an output displacement, a table-row selector, and inherited arithmetic contributions.
- A block-position counter and a current staging-source address.
- Input-preparation, auxiliary-preparation, and postprocessing selection storage, read as 32-bit words.
- A context base with a 32-bit field at byte offset 244.
- Byte lookup regions with 256-byte row contributions.
- Word lookup regions with 1,024-byte bank contributions.
- An auxiliary word lookup region with both 2,048-byte and 1,024-byte bank contributions.
- A final byte-lookup base and writable staging storage.
- Prepared, saved, mixed, accumulator, auxiliary, intermediate, and feedback-like working storage.
- Selectors used as byte offsets, word indices, and table-bank indices.
- External arithmetic words and opaque values passed to dependencies.

The initialization and calling convention for this state are **documented_only**. Missing values must not be replaced with zero or inferred from the explicit arguments.

### Result and access requirements

The sole explicit normal result is a 32-bit zero. No distinct error result, processed-byte count, or output address is shown. Zero is not independently established as a success status.

All reached addresses must support their actual access widths. The function does not establish null handling, capacity validation, alignment recovery, or overlap rejection. Some paths may fail to terminate or encounter invalid accesses.

### Widths and arithmetic boundaries

Direct byte accesses are eight bits; direct word accesses are 32 bits. Address-bearing quantities and most arithmetic operands are represented as 32-bit values. Signed interpretations affect branch predicates and several shifts.

Two low-byte properties are established:

- Adding 254 to an input byte and masking to eight bits retains the result modulo 256.
- A final lookup byte \(t\) produces the stored byte \((111t+95)\bmod256\).

These properties do **not** establish uniform modulo-\(2^{32}\) arithmetic elsewhere.

The representation includes potentially overflowing signed additions, subtractions, negations, and multiplications; signed right shifts; left shifts; and mixed signed/unsigned expressions. Their relationship to actual target execution semantics is **documented_only**. In particular:

- Signed overflow must not automatically be interpreted as wrapping.
- Negation of the most-negative signed value is not given a portable interpretation.
- Arithmetic versus logical right shift of a negative signed operand is unresolved.
- Mixed-operand conversions and later signed interpretations can affect predicates.
- Address calculation, narrowing, and target-width overflow are not fully established.

Byte order is also unspecified. Word writes followed by byte reads cannot be assigned a fixed byte arrangement.

## Behavior

### Immediate byte publication

Entry reads one byte from a computed source address and writes it to a computed output address.

The output address combines the output base, current displacement, and fourth argument. The source address incorporates a base, a row selector scaled by 256, the unsigned arguments, inherited state, and arithmetic and bitwise contributions.

The source byte is obtained before its corresponding destination write. This publication precedes position testing, block advancement, termination testing, input selection, and either dependency call.

Consequently, a path that returns zero shortly after entry still performs a byte copy. Later predicates do not protect the initial read or write. If the destination aliases subsequently read storage, that write can affect later behavior.

### Position progression and termination

After publication, a signed predicate selects either another output-byte iteration or block processing.

For another output byte, the function forms a new output displacement using the block position, byte position, and an external word. It advances the first argument by one and reads a staging-source byte at an offset selected before that advancement. The byte is normalized by adding 254 and retaining eight bits. Additional values for the next lookup address are refreshed, and execution returns to byte publication.

For block processing, the block-position counter advances by 16. A separate signed predicate can then return zero before another block is prepared.

These predicates contain external words and mixed arithmetic. They do not establish an ordinary unsigned comparison against a supplied length. Termination and boundary behavior cannot be reconstructed by substituting conventional buffer-loop conditions.

### Input preparation and saved words

A selected 32-bit control read chooses between two preparation paths.

**Table-driven preparation:** Source bytes are normalized to eight bits and used in byte-table address calculations with 256-byte row contributions. Retrieved bytes are written into prepared working storage. External words and signed predicates control iteration; a fixed iteration count is not established.

**Dependency preparation:** F-026d9bfbb983 receives, in order:

1. The source-buffer base.
2. The advanced block position plus an external adjustment.
3. An opaque incoming value.
4. The prepared-working-storage address.

The displayed caller does not consume the dependency’s return value.

Immediately after either preparation path completes, the function reads and caches one external 32-bit word. This contract calls its storage the **reference-word location**. That cache is taken **before** the four saved-word copies and before context mixing or optional rounds.

Four selected prepared words are then copied into saved working storage, in their displayed order. Each copy reads its source before writing its destination. The copies are not established as a simultaneous snapshot; selector aliasing or other overlap can make their order significant.

### Context mixing and optional rounds

Four selected prepared words are combined with context words to populate mixed working storage. Each context address includes the context base, the field at offset 244 scaled by 16, and a selected word offset.

The context field appears in repeated read expressions. It is not established as a single immutable snapshot. Context mixing uses arithmetic, complements, shifts, and inclusive-or operations. Unknown external values and unresolved arithmetic semantics prevent a universal exclusive-or interpretation.

A context-dependent signed predicate controls an extended round path. When taken, that path:

- Normalizes selected mixed-state bytes.
- Reads four word-table contributions for each of four accumulator destinations.
- Uses 1,024-byte bank contributions and four-byte entry scaling.
- Repeatedly mixes context rows and table-derived contributions while a descending round selector satisfies a predicate.
- Mixes another context row into working storage before final staging.

An input to the first contribution pair in the repeated-round body lacks established initialization in the supplied representation. This path therefore has an unresolved determinism prerequisite.

If the extended path is bypassed, the initial mixed working state proceeds to final staging. Later accumulator operations still execute, but initialization of every accumulator location they consume is not established on that path.

### Final staging: values and destination order

Every reached final-staging phase contains sixteen ordered byte writes. Each write reads a selected mixed-state byte, normalizes it, obtains a byte through the final lookup region, and stores:

\[
(111t+95)\bmod256,
\]

where \(t\) is the retrieved byte. Interpreting the retrieved character as signed rather than unsigned does not change this low-eight-bit result.

For positional description, A through P denote the sixteen selector roles in working-byte consumption order. They are abstract labels, not numeric offsets or source identifiers.

| Write number | Consumed selector | Destination selector |
|---|---|---|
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

Selector distinctness is unknown. The sequence is permutation-like only if the relevant selectors identify distinct positions.

The sixteen results are not collected into an immutable byte array before these writes. Each lookup precedes its associated store, and each store precedes preparation of the next staging byte. Earlier writes can therefore affect later working-byte or lookup reads when addresses overlap.

### Final staging: external-word snapshots and rereads

The reference-word reads have a meaningful lifecycle separate from staging-byte consumption:

| Snapshot point | Established later uses of the cached value |
|---|---|
| Immediately after input preparation, before the four saved-word copies | Lookup-address calculations for staging writes 2–6 |
| After staging write 6, before preparation of write 7 | Lookup-address calculations for writes 8–12; an output-displacement update before write 9 |
| After staging write 12, before preparation of write 13 | Lookup-address calculations for writes 14–16; subsequent accumulator/context mixing |

Writes 1, 7, and 13 instead contain independent read expressions for the reference-word location in their lookup-address calculations. Those expressions also read a separate external lookup-adjustment word.

Thus, the refresh before write 7 does not make write 7’s lookup a pure consumer of that cache. The same distinction applies to the refresh before write 13 and write 13’s lookup.

The initial cache remains in use for writes 2–6 despite the intervening saved-word copies, mixing writes, optional rounds, and first staging write. Similarly, the middle cache remains in use for writes 8–12 despite intervening staging writes.

These distinctions matter without any dependency call. Staging, saved, working, or other writable addresses are not established as disjoint from external data. A direct write can change the reference-word location while an earlier cached value remains in use. Replacing caches with fresh reads, or replacing all independent reads with one snapshot, can therefore change behavior.

The representation establishes these snapshot boundaries and read-expression sites. It does not establish a total machine-level ordering or distinct physical load count for multiple external references within one address expression.

### Accumulator combination and auxiliary processing

After staging, four accumulator words are combined with a selected context row. The most recent reference-word cache participates in this phase; subsequent arithmetic derives further values from it.

A signed predicate then selects between combining existing feedback-like storage and preparing an auxiliary block.

Auxiliary preparation has two forms:

- Position-specific byte-table transformation.
- Nested word-table lookup, intermediate accumulation, and byte extraction into auxiliary storage.

The nested form includes 2,048-byte and 1,024-byte bank contributions, four-byte entry contributions, and eight-byte working-address contributions. Complete table extents and iteration counts are not established.

One extraction shift uses a count masked to eight bits. That permits counts above 31. The shifted value is represented as unsigned at that operation, but behavior for an oversized count remains **documented_only**.

The auxiliary or feedback combination modifies accumulator storage after the sixteen staging writes. The evidence does not establish that these modifications are incorporated into the already-written staging bytes through an ordinary feedback-mode formula.

### Optional postprocessing and rollover

A selected 32-bit read and signed arithmetic predicate control a call to F-d2332752ccd0. Its arguments are:

1. The staging-buffer address.
2. An opaque incoming value.
3. The same staging-buffer address.

The first and third addresses are equal at call entry. The dependency’s internal behavior is unknown, and its return value is not consumed here.

After the optional call returns, or immediately when it is skipped, four selected saved words are copied into feedback-like storage in order. The function then resets the byte position using an external word and a signed high-bit contribution, selects the staging buffer as the current staging source, and resumes the position/output cycle.

Feedback rollover follows postprocessing. The saved words are read at rollover time; their preservation across the dependency is not guaranteed.

## Side effects

Established direct effects include:

- Incremental single-byte output writes.
- Sixteen ordered staging-byte writes per reached staging phase.
- Byte and word writes to prepared, saved, mixed, accumulator, auxiliary, intermediate, and feedback-like storage.
- Repeated source, table, context, selection, and external-word reads.
- Conditional invocation of two dependencies.

No direct allocation, release, explicit ownership transfer, logging, or synchronization operation is visible. This does not constrain dependency behavior or establish that passed pointers are borrowed.

No rollback, atomic publication, transactional boundary, or clean invalid-access recovery is shown. Earlier output and working-storage writes can remain observable when a later access fails.

Overlap effects are not limited to buffers: external-word storage may also alias writable addresses. Concurrent access, reentrancy, memory ordering, and lifetime requirements beyond validity of reached accesses are **documented_only**.

## Dependencies

### F-026d9bfbb983

Conditionally prepares input working storage. Receives the source base, adjusted advanced block position, opaque value, and working-storage address.

Its read/write extent, failure behavior, global mutations, retained pointers, ownership effects, and preservation of other storage are unknown. The reference-word snapshot occurs after this call if this preparation path is selected and the call returns.

### F-d2332752ccd0

Conditionally processes staging storage. Receives the same staging address in its first and third positions and an opaque second argument.

Its in-place transformation, failure behavior, retention, ownership effects, and global or working-storage mutations are unknown. No preservation guarantee applies to saved words or external data used after the call.

## Acceptance examples

These are conditional static acceptance criteria. No runtime tests have been performed.

1. **Immediate return still publishes a byte.**  
   Given valid entry addresses, a position predicate selecting block processing, and a termination predicate selecting return after the 16-unit advancement, one byte copy precedes the zero return. Neither dependency is reached.

2. **Preparation snapshot precedes saved copies.**  
   If preparation completes with reference-word value \(a\), and a subsequent saved-word write changes that location to \(b\), staging writes 2–6 still use cached \(a\) in their stated lookup calculations. Write 1’s independent reads are not required to observe \(a\).

3. **A staging write can separate cache from current storage.**  
   If write 2 changes the reference-word location, writes 3–6 retain the preparation-time cache. The refresh after write 6 reads the then-current location rather than reusing that cache.

4. **Refreshes do not replace independent reads.**  
   The snapshots before writes 7 and 13 supply their following cached groups. Those writes’ own lookup expressions retain independent external reads. Equal values are not guaranteed merely because the snapshot occurred nearby.

5. **Final lookup arithmetic.**  
   A retrieved lookup byte of 0 stores 95; 1 stores 206; 255 stores 240, conditional on reaching the respective write.

6. **Selector aliasing preserves store order.**  
   If A and F denote the same destination offset, staging writes 1 and 2 target the same byte. Write 2 occurs later, and its value may depend on alias-sensitive reads after write 1.

7. **Postprocessing precedes rollover.**  
   When selected, F-d2332752ccd0 receives equal first and third addresses. Feedback copies occur only after it returns and read saved storage as it then exists.

8. **Normalization is local, not a global arithmetic rule.**  
   Input bytes 0, 1, and 2 normalize to 254, 255, and 0. This does not determine a final lookup address or justify wrapping signed position arithmetic.

9. **Invalid entry storage has no promised clean result.**  
   An invalid initial source can prevent any normal return. The later termination predicate does not suppress that initial read.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and initialization of inherited state.
- External values, selector offsets, distinctness, alignment, and table extents.
- Initialization of all accumulator and repeated-round address inputs.
- Exact loop bounds and termination conditions.
- Signed-overflow, negation, multiplication, shift, conversion, and address-calculation semantics.
- Byte order and oversized-shift behavior.
- Machine-level load ordering within compound expressions.
- Buffer capacities, legal overlap, and input/output size relationships.
- Dependency failure, lifetime, ownership, retention, and preservation behavior.
- Concurrency and reentrancy guarantees.
- Algorithm identity and security properties.

These gaps prevent a fully determined executable specification. They do not authorize conventional block-transform assumptions.

## Evidence

This contract uses the supplied static representation only.

Established observations include the entry byte copy, 16-unit block advancement, sole explicit zero return, conditional dependency calls, repeated context-field accesses, byte normalization, table-stride contributions, four-word operations, sixteen ordered staging writes, three reference-word snapshot points, independent staging lookup reads, and feedback rollover after optional postprocessing.

Block-oriented intent and feedback-like terminology are interpretations. No external-value inspection, dependency inspection, instruction-level validation, or runtime testing has been performed.
