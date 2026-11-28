<!-- Trusted provenance: F-ebc063a6e5db; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ebc063a6e5db

## Purpose

F-ebc063a6e5db performs a stateful, table-driven transformation of byte-oriented data. Its visible behavior includes 32-bit table lookups, combinations with records spaced 16 bytes apart, ordered byte substitution and rearrangement, destination-byte writes, and conditional preparation of subsequent input.

This is a **partial contract for an entry requiring inherited execution state**. The four explicit arguments do not determine its behavior independently. Additional addresses, selectors, working values, configuration, arithmetic controls, and position state are consumed without visible initialization.

The structure suggests block-oriented processing. No particular cipher, mode, encoding, or public API is established.

The only explicit normal return is the 32-bit value zero. It occurs after destination processing and a continuation decision, not as an initial validation or empty-input result.

## Interface

### Explicit arguments and result

| Argument | Width | Established role |
|---|---:|---|
| First | 32 bits | Address for word-table reads; later replaced internally by a selected table-bank address. |
| Second | 32 bits | Address for another set of word-table reads; later replaced internally by another selected bank address. |
| Third | 32 bits | Initial index into the second table; later replaced internally by a computed index. |
| Fourth | 32 bits, unsigned interpretation | Input to address arithmetic and word combinations; later replaced internally by an externally stored word. |
| Return | 32 bits | Zero on the only explicit returning path. |

The first two arguments are integer-valued addresses in the supplied representation. This does not establish a portable integer-to-pointer interface or a sufficient standalone calling convention.

### Inherited state

Required inherited state includes:

- A context/record base with a 32-bit field at byte displacement 244.
- Four addresses for ordered 32-bit result writes.
- An active emission-buffer base and a substitution-table base.
- A context-provided buffer address.
- Banked word tables, position-dependent byte tables, and expanded word tables.
- Source, destination, and auxiliary-input addresses.
- Configuration arrays and opaque dependency arguments.
- Current-position, saved-position, and termination-related values.
- Initialized working words, byte state, and an arithmetic accumulator.
- External arithmetic words used in addressing, combinations, predicates, and increments.

No default initialization is established.

### Selectors and storage layout

Logical selectors **A through P** identify inherited selector values; they are not fixed numeric offsets.

A, B, C, and D select byte displacements in records. A, E, F, and G select recurring word-working entries. Their lane correspondence is:

| Record lane | Word-working entry |
|---|---|
| A | A |
| B | E |
| C | F |
| D | G |

Word-working entries use four times the selector as a byte displacement. Record, staging, and byte-state accesses use the selector directly as a byte displacement.

Relative to the word-working base, the visible region bases are:

| Region | Relative byte displacement |
|---|---:|
| Word-working area | 0 |
| Source staging | 16 |
| Auxiliary staging | 32 |
| Byte state | 48 |
| Saved words | 64 |
| Expanded scratch | 80 |

These placements do not establish capacities. Computed accesses can exceed the apparent 16-byte regions. Selector distinctness and non-overlap are not checked.

### Preconditions and errors

All executed byte and word accesses require valid storage under the target’s addressing and alignment rules.

No visible validation establishes null handling, table sizes, selector bounds, buffer capacity, positive record counts, alignment, permitted overlap, or loop progress. No explicit error return, exception translation, or rollback appears.

## Behavior

### Widths and arithmetic

Bytes are eight bits. Working words and bitwise combinations use 32-bit patterns, including the high bit.

A recurring preparation adds hexadecimal DA to a source byte and retains the low eight bits:

| Source byte | Prepared byte |
|---|---|
| 00 | DA |
| 25 | FF |
| 26 | 00 |
| FF | D9 |

This truncation occurs before table-address arithmetic. It does not restrict the resulting index or address to eight bits.

An isolated recurring combination has the mathematical form

\[
C(a,b;k)=a+b+\bigl((-2a-k)\operatorname{OR}(-2b-k)\bigr)+k
\pmod {2^{32}}.
\]

Under that modular interpretation, correction 00000001 makes this isolated expression equal to XOR. Correction FFFFFFFF does not: operands 00000001 and 00000000 produce FFFFFFFF.

Actual stages can offset operands, add further terms, or use different corrections. They cannot generally be replaced by XOR.

Several predicates test the signed interpretation of a 32-bit result. Explicit signed shifts must remain distinct from unsigned shifts. Portable signed-overflow behavior is not established for every expression. Shift interpretation not resolved by the supplied declarations remains documented_only.

### Mandatory entry work

There is no initial empty-input check.

Before the first main-round decision:

1. The third argument selects a 32-bit entry from the second explicit table. That word, the fourth argument, and inherited arithmetic state contribute to a write to word-working entry F.
2. State bytes selected by D, E, O, and P drive four word-table accesses whose staged combination is written to word-working entry G.

Immediate rejection by the first round predicate therefore does not avoid these reads and writes.

### Repeated record processing

Each main-round decision reads the context field at displacement 244 and evaluates a signed arithmetic predicate. External arithmetic controls prevent establishing a conventional round count or increment.

An admitted iteration selects a record using a 16-byte stride, then performs **four ordered lane read/combine/store operations**:

| Order | Record displacement | Working entry | Result destination |
|---:|---|---|---|
| 1 | A | A | First result address |
| 2 | B | E | Second result address |
| 3 | C | F | Third result address |
| 4 | D | G | Fourth result address |

For each lane, the record word is read, working-word references supply the other operand, and the result is stored before the next lane’s record read. The function does not collect four independent lane results before storing them.

Consequently, an earlier result store can change a later record operand or working-word operand when storage overlaps. Working-word references are repeated within the displayed combinations; this contract does not promise one snapshotted read per lane.

Only after all four result stores does the function update word-working entries A, E, F, and G, in that order:

| Destination | State-byte selectors |
|---|---|
| A | A, H, I, J |
| E | B, K, L, G |
| F | C, M, F, N |
| G | D, E, O, P |

Each update combines four word-table sources in stages. A commutative four-input operation is not established.

Address formation is distinct from dereferencing. During the F update, the second table-source entry is read before dereferencing an already formed first-source address. The other groups dereference the first source before the second.

Result stores can also change the state bytes or tables used by these subsequent updates. After the updates, externally controlled arithmetic advances round control.

### Final record combination

After the main-round predicate stops iteration, four further lane read/combine/store operations write through the same result addresses in A/B/C/D order.

For each lane, record addressing uses the context field at displacement 244 minus one, multiplied by 16. The field is read separately for each lane. Each result store precedes the next lane’s count and record reads.

An earlier store can therefore change a later count, record operand, or working operand. A cached count or four-lane operand snapshot is not generally equivalent.

Zero is not checked as an empty count. It still participates in the minus-one record calculation after mandatory entry work.

### Ordered substitution and emission

The next phase performs exactly 16 byte stores to the **active emission buffer**:

| Order | State selector read | Emission selector written |
|---:|---|---|
| 1 | A | A |
| 2 | H | E |
| 3 | I | F |
| 4 | J | G |
| 5 | B | B |
| 6 | K | H |
| 7 | L | O |
| 8 | G | N |
| 9 | C | C |
| 10 | M | K |
| 11 | F | I |
| 12 | N | P |
| 13 | D | D |
| 14 | E | M |
| 15 | O | L |
| 16 | P | J |

Each operation prepares its selected state byte, derives a substitution-table address, reads one table byte, and stores the low eight bits of that byte multiplied by negative 127 and increased by 122.

| Table byte | Stored byte |
|---|---|
| 00 | 7A |
| 01 | FB |
| FF | F9 |

These low-byte results do not depend on sign-extending versus zero-extending the table byte before conversion.

The phase does not snapshot all state bytes or table entries. Earlier stores can affect later reads through overlap. The selector mapping is a permutation only if the actual selector values support that interpretation.

### External-arithmetic capture boundaries

The emission address calculations use an external **emission-control word**. This descriptive name denotes one external arithmetic source, not a dependency or an assumed constant.

The visible capture and reload boundaries are part of the contract:

| Boundary | Established captures and reuse |
|---|---|
| Before store 1 | After reading the first state byte, capture a complemented control value. Derive a tail term by XOR with FFFFFFFE. Store 1 also references the external control directly in its lookup expression. |
| Stores 2–6 | Reuse that complement and tail. Store 2 derives another addend by subtracting one from the tail; stores 3–6 use the tail masked with FFFFFFE4. These stores do not obtain a fresh control word for those terms. |
| Around store 7 | Capture a raw control value before reading the seventh state byte. After that byte read, obtain a complement and a control-plus-one term through further external references. Store 7 additionally references the control directly in its lookup expression. |
| Stores 8–12 | Reuse the raw value, complement, and plus-one term captured around store 7. |
| Around store 13 | Repeat the refresh pattern: raw capture, thirteenth state-byte read, complement capture, plus-one capture, and a direct control reference in the lookup expression. |
| Stores 14–16 | Reuse the raw value, complement, and plus-one term captured around store 13. |

The separate external references at a refresh boundary are not established as an atomic snapshot. If intervening effects change their storage, the captured raw value, complement, plus-one term, and direct lookup reference need not describe one common value.

An emission store overlapping the external control can affect a later refresh or direct reference. It does not retroactively alter an already captured term. Neither reloading every term for every store nor taking one snapshot for the entire phase is established as equivalent.

### Post-emission working state

The complement and plus-one term captured around store 13 survive all remaining emission stores. They supply the arithmetic additions in the **first three subsequent record-index calculations**, in A/B/C lane order. The captured complement also offsets operands in those combinations.

The context count is nevertheless read separately for those calculations. Reusing the arithmetic captures does not imply reusing the count.

After the third working-word update, the function obtains a different term from an external **combination-correction word** shifted right by one. A second term is derived from it by XOR with FFFFFFFE. The fourth record-index calculation and G update use this new family of terms rather than the store-13 family.

The four updated working words are then written to saved-word storage at byte displacements A, B, C, and D, with a correction derived from the later pair of terms.

A configuration-derived signed predicate may next call F-d2332752ccd0 with the context-provided buffer as both its first and third arguments. The second argument is opaque. The return value is not visibly consumed.

An external arithmetic word is read before this optional call and reloaded after the call when taken. The dependency is not assumed to preserve external state.

### Destination processing and continuation

A subsequent loop reads the active emission buffer, transforms bytes through position-dependent tables, and writes destination bytes. The tables use a 256-byte stride between logical positions.

The predicate, destination-address corrections, and increment depend on external arithmetic. This is not established as a fixed 16-byte copy.

The optional call precedes these emission-buffer reads. Its modifications can affect destination output if the supplied buffer aliases the active buffer.

After destination processing, the current position is reassigned from the saved position plus external terms. A signed continuation predicate either returns zero or enters subsequent-input preparation. It is not a preliminary bounds check.

### Subsequent-input preparation and repetition

A configuration predicate selects one of two source-preparation paths:

- **Byte-table path:** position-dependent source bytes pass through byte tables with 256-byte position strides into source staging.
- **Expanded-word path:** source bytes select 32-bit table entries using 2048-byte and 1024-byte strides. Expanded scratch receives entries, undergoes repeated word combinations, and supplies shifted values reduced into staging bytes.

The expanded path masks a computed shift count to eight bits. That does not establish the portable 0–31 range for a 32-bit shift.

Another predicate selects saved words or auxiliary staging as the staging-combination source. Auxiliary staging is populated through position-dependent byte tables or F-d2332752ccd0. The saved-word branch does not visibly populate it.

Four ordered 32-bit staging updates occur at A, B, C, and D. Prepared staging then combines with a selected context record to populate byte state through four ordered word stores.

During this sequence, the result pointers are redirected to byte-state addresses at A, B, C, and D. The saved position becomes current position plus 16 between reading the second lane’s record operand and storing that lane’s state word. All four state stores precede the repetition decision.

Before that decision is tested, the active emission-buffer base is replaced by the context-provided buffer. This occurs whether or not the earlier optional call ran.

The next outcome is either direct substitution/emission repetition or word-table rebuilding before the outer cycle resumes. Both retain the replacement emission base. Rebuilding does not restore the entry buffer, and does not itself provide a normal exit.

## Side effects

Directly established effects include:

- Interleaved lane operand reads and result-word stores.
- Mutation of working words, staging, byte state, saved words, and expanded scratch.
- Sixteen ordered emission-byte stores per emission phase.
- Position-dependent destination-byte writes.
- Position and retained table-address changes.
- Separate redirection of result pointers and the active emission base.
- Conditional dependency calls.
- External arithmetic reads with the capture boundaries described above.

No allocation, release, or ownership transfer is directly visible. This does not establish that the dependency cannot allocate, release, retain addresses, or alter external state.

No rollback is visible. Earlier writes remain potentially observable if a later access faults or a dependency does not return.

## Dependencies

### F-d2332752ccd0

| Circumstance | First argument | Second argument | Third argument |
|---|---|---|---|
| Conditional post-emission operation | Context-provided buffer | Opaque supplied value | Same buffer as first argument |
| Auxiliary preparation | Auxiliary-input address | Another opaque supplied value | Auxiliary-staging address |

The second arguments are not established lengths. The dependency is not established as a copy, conversion, cryptographic operation, or memory-management routine.

Its access extent, overlap support, return convention, failure behavior, ownership effects, address retention, and global-state effects remain unknown.

No other explicit function call appears.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Rejected first round:** Entry updates to F and G still precede final-record processing.

2. **Cross-lane record overlap:** If the first result destination overlaps the second lane’s record word, the second lane reads that word after the first store. Four preloaded record operands are not equivalent.

3. **Cross-lane working overlap:** If the first result store changes working entry E, the second lane uses its subsequently read value, not a value captured before the first store.

4. **Separate final counts:** If the first final-record store changes the context count, the next lane’s record address uses its later count read.

5. **Low-byte preparation:** State byte 26 prepares as 00. Subsequent address arithmetic need not remain within eight bits.

6. **Converted substitution output:** A table byte of 01 emits FB, not 01.

7. **Captured emission terms:** If store 2 changes the emission-control storage, stores 3–6 still reuse their earlier captured terms. The refresh around store 7 can observe the change.

8. **Late refresh propagation:** If store 14 changes that control storage, it does not replace the store-13 captures used by stores 15–16 or the first three post-emission record-index calculations.

9. **Distinct fourth calculation:** The fourth post-emission record calculation uses the later correction-derived terms; substituting the store-13 terms requires additional equivalence evidence.

10. **Return after output:** A returning continuation decision yields zero after preceding destination processing, without subsequent-input preparation or rollback.

11. **Skipped call, redirected emission:** With distinct entry and context-provided buffers, a skipped optional call does not prevent redirection. Both direct repetition and rebuilding leave the context-provided buffer active.

12. **Zero count:** Zero does not establish a no-op or safe final-record address.

## Uncertainties

The following remain **documented_only**:

- Standalone calling convention and inherited-state initialization.
- External arithmetic values, their stability, and possible writers.
- Exact loop counts, branch reachability, progress, and termination guarantees.
- Selector ranges, capacities, distinctness, and permitted overlap.
- Target byte order, alignment, address overflow, signed overflow, and unsupported-shift behavior.
- Signedness of uncast shifts not resolved by the supplied declarations.
- Algorithm identity and semantic meaning of position and limit values.
- Dependency ownership, failure, retention, and global-state effects.

This partial contract does not specify a complete machine-level schedule for every external reference or operand evaluation within an expression. Such unresolved scheduling is excluded from equivalence claims; it is not permission to cache or reload arbitrarily. The explicit inter-lane ordering and emission capture/reload boundaries above are established, not unknown.

## Evidence

**Established static evidence:** the supplied representation exposes four 32-bit arguments, inherited state, eight-bit truncations, word-table accesses, 16-byte record strides, lane-interleaved reads and writes, the 16-store mapping, arithmetic capture/reload boundaries, conditional dependency calls, destination processing before continuation, separate pointer redirections, and an explicit zero return.

**Static arithmetic consequences:** the isolated combination identity and counterexample follow under 32-bit modular arithmetic. Byte-preparation and output-conversion examples follow from low-eight-bit truncation. These are not runtime observations.

**Inferred intent:** four lanes, repeated records, table banks, saved-state combinations, and 16 emission stores suggest block-oriented transformation. They do not identify an algorithm or mode.

**Unknown:** enclosing initialization, actual external values, dependency behavior, and target semantics not established by the supplied representation.

No runtime tests have been performed.
