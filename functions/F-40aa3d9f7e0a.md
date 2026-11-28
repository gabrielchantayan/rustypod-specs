<!-- Trusted provenance: F-40aa3d9f7e0a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-40aa3d9f7e0a

## Purpose

F-40aa3d9f7e0a performs a stateful, table-driven transformation involving byte substitution, four-word combinations, context-resident records, and position-dependent output translation. Processing can repeat through an inner substitution cycle or return to a larger table-mixing cycle.

**Established static evidence:** The supplied representation exposes byte and 32-bit word accesses, sequential writes, conditional loops, two conditional invocation sites for F-d2332752ccd0, and an explicit 32-bit zero return.

**Inferred intent:** Four-word state, 16-byte record spacing, table banks, and byte rearrangement suggest a block-oriented transformation. They do not establish an algorithm, transformation direction, operating mode, or security property.

This is a partial, source-facing contract. The displayed entry consumes substantial inherited execution state beyond its four explicit arguments. Unresolved values and execution semantics remain **documented_only**; they must not be replaced with conventional block-processing assumptions.

## Interface

### Explicit arguments and result

The displayed interface contains four 32-bit arguments.

| Argument | Established use |
|---|---|
| First | Initially a base for word-table reads; later replaced internally with a derived table-bank address. |
| Second | Initially another word-table base; later replaced internally with another derived bank address. |
| Third | Initially participates in the first computed index; later carries a state-byte-derived value. |
| Fourth | Initially participates in the first computed index; later carries an arithmetic transformation of a state byte. |

The representation displays the first, second, and fourth as signed and the third as unsigned. Signed display types do not establish a restriction to positive signed addresses.

The only explicit normal return is the 32-bit value zero. The function does not visibly return a pointer, processed extent, or dependency result.

### Inherited execution state

Additional required state includes:

- A context address and a byte-state region.
- A current byte-destination address and a substitution-table address.
- Input and output bases, a current position, a successor-position value, and extent-related values.
- Word-table and position-dependent byte-table bases.
- A working-word array and several scratch regions.
- Four word-destination pointers.
- Selectors used as byte offsets or word indices.
- Mode-selection storage and dependency arguments.
- Arithmetic values and working values consumed before initialization within the visible entry.

Their entry convention, valid values, and initialization are **documented_only**. The four displayed arguments alone do not define a safely callable standalone API.

### Widths and layouts

Established accesses and strides are:

| Region or structure | Visible layout |
|---|---|
| State and translated data | Unsigned 8-bit source reads and 8-bit stores |
| Working-word array | 32-bit accesses at four times a selector |
| Other scratch regions | Byte addressing, sometimes with 32-bit accesses |
| Context control field | 32-bit read at byte offset 244 |
| Context records | Addresses separated by 16 bytes |
| Word-table banks | 1,024-byte separation; four-byte entry addressing |
| Position-dependent byte tables | 256-byte row separation |
| Larger word-table structure | Both 2,048-byte and 1,024-byte strides |

These strides do not establish allocation sizes or bounds. A 1,024-byte bank could contain 256 words, but the unresolved computed indices are not proven to remain within it. Endianness, alignment requirements, selector ranges, and complete schemas are unknown.

### Preconditions

All reached addresses must support the access width used, including accesses before any termination decision. Inherited state must make the arithmetic, addresses, and loops valid for the intended execution.

No visible validation establishes these conditions. No non-overlap guarantee is supplied. Where regions alias, completed writes can affect later reads; arbitrary-overlap support is not established.

## Behavior

### Arithmetic and control decisions

Many byte-derived inputs undergo the explicit reduction

\[
t=(b+218)\bmod 256,
\]

where \(b\) is an unsigned byte. Subsequent address calculations combine this reduced value with multiplication by −217 and ±218, masks, complements, bitwise combinations, and unresolved 32-bit data.

The resulting addresses must not be simplified to ordinary direct byte indexing without additional evidence.

Word combinations repeatedly use addition and bitwise OR applied to adjusted operands and doubled negations. Different sites use different adjustments. A uniform XOR interpretation is not established.

Predicates commonly interpret a final word as signed and exit when it is negative. Their unresolved operands prevent reliable replacement with familiar conditions such as “before byte 16” or “before the final round.”

Explicit unsigned 32-bit calculations retain word-width behavior; byte stores retain only eight bits. Signed overflow, address arithmetic, and shifts require the target execution model. In particular, a shift count masked to eight bits is not thereby proven to be restricted to 0–31.

### Initial mixing and context-record processing

Execution begins with word-table reads, not an empty-input check.

The first read uses the first argument together with inherited arithmetic state and the third and fourth arguments. Its result contributes to a working value. A state-byte-selected read relative to the second argument then contributes to a selected working-word store.

Another visible combination reads two inherited table banks and the two explicit table bases before storing another selected working word. Complete initialization of the other consumed working words is not visible before entry.

A subsequent loop reads the context control field at byte offset 244 to decide whether to proceed. Every executed iteration:

1. Combines four working words with context-record words and performs four sequential word-destination stores.
2. Calculates four replacement working words using state-byte-selected table reads.

Record addressing has a 16-byte stride. Context words are read as their individual destinations are processed, rather than captured together before all four stores.

After loop exit, four further word-destination stores use record addresses derived from the context control field minus one. The field is read separately for each operation. An earlier aliased destination write can therefore affect a later record selection.

The loop's entry value, increment, effective record count, and termination guarantee remain unresolved.

### Sixteen substitution stores

The substitution phase performs 16 sequential byte stores. For the following table, A through P are contract labels for inherited selectors, not fixed numeric offsets. A–D are also the four context-word offsets; A, E, F, and G select the four working-word positions.

| Store | Destination selector | State-byte selector |
|---:|---|---|
| 1 | A | A |
| 2 | E | H |
| 3 | F | I |
| 4 | G | J |
| 5 | B | B |
| 6 | H | K |
| 7 | O | L |
| 8 | N | G |
| 9 | C | C |
| 10 | K | M |
| 11 | I | F |
| 12 | P | N |
| 13 | D | D |
| 14 | M | E |
| 15 | L | O |
| 16 | J | P |

Each operation reads its state byte, obtains a byte through its computed substitution-table address, and stores the encoded result. If the fetched byte has bit pattern \(s\), the stored byte is

\[
(122-127s)\bmod 256.
\]

Interpreting the fetched byte as signed rather than unsigned does not change this stored bit pattern.

Selectors are not proven distinct or confined to 0–15. These are 16 store operations, not necessarily writes to 16 distinct bytes. State bytes and substitution bytes are read during their respective operations; they are not all captured before the phase.

### Address-adjustment capture and reload boundaries

Substitution addressing depends on one unresolved 32-bit data word, called **the adjustment word** here. Its value, storage attributes, and mutability remain **documented_only**, but its visible capture boundaries are significant.

A retained adjustment below means the value already obtained, not a request to reread its backing word.

| Boundary | Established capture and use |
|---|---|
| Store 1 preparation | After reading the first state byte, capture the adjustment word's 32-bit complement. Derive and retain a second adjustment by XORing that complement with `0xfffffffe`. Store 1 also directly uses the adjustment word in its lookup expression. |
| Stores 2–6 | Reuse the retained complement and second adjustment from store 1. Store 2 uses the second adjustment minus one in one address component. Stores 3–6 instead use that adjustment masked with `0xffffffe4`. These operations do not replace the retained pair with fresh captures. |
| Store 7 preparation | After store 6, capture the adjustment word itself. Then read store 7's state byte. Subsequently capture a fresh complement and a fresh adjustment-word-plus-one value. Store 7 additionally directly uses the adjustment word in its lookup expression. |
| Stores 8–12 | Reuse the raw value, complement, and plus-one value captured around store 7. Their address calculations do not refresh these retained values after each store. |
| Store 13 preparation | After store 12, capture the adjustment word again. Then read store 13's state byte. Subsequently capture another complement and another adjustment-word-plus-one value. Store 13 additionally directly uses the adjustment word in its lookup expression. |
| Stores 14–16 | Reuse the raw value, complement, and plus-one value captured around store 13. |

The direct adjustment-word uses at stores 1, 7, and 13 are distinct from the preceding retained values. The representation does not justify collapsing all these uses into a single phase-wide snapshot, nor replacing retained values with per-store rereads. Ordering among operands within a single lookup expression is not independently established.

These distinctions matter under aliasing:

- A store before the next capture boundary can affect that boundary's later reads.
- A store after a capture does not retroactively change the retained adjustment.
- A later state-byte or table-byte read still observes memory at its own point in the sequence.

The final retained complement and plus-one adjustment also participate in the context processing immediately following substitution. Their lifetime is not limited to the final byte store.

### Post-substitution state and first dependency site

After the 16 byte stores, four working words are updated through context-derived word reads. The context control field is reread for the corresponding operations. Retained substitution adjustments contribute to the first three record-address calculations; the fourth uses a separately derived adjustment involving another unresolved word. Uniform record selection must not be assumed.

Four adjusted working-word values are then stored into a saved scratch region, in A, B, C, D order.

A mode-related word is read and tested. When its predicate succeeds, F-d2332752ccd0 is called with identical first and third address arguments and an inherited second argument.

The return value is ignored. An unresolved data value used for subsequent loop initialization is reloaded after the call. No dependency preservation guarantee permits moving that reload before the call or assuming shared storage is unchanged.

### External output translation and return boundary

A loop reads bytes from the **current byte destination**, translates them through a position-dependent byte table, and writes external output bytes.

Each iteration reads a current source byte and the selected table byte before its output store. The table address includes a 256-byte position stride. The output address combines the output base, current position, loop-dependent offset, and unresolved adjustments.

The exact iteration count is unknown.

After this loop, the current position is assigned from the successor-position value plus unresolved adjustments. A termination predicate is then evaluated. If its signed result is negative, the function returns 32-bit zero immediately.

That path does not prepare subsequent input or perform the later state-refresh destination replacement. Earlier scratch, destination, and output writes remain effective.

### Subsequent-input preparation and companion selection

If execution continues, a mode predicate selects either:

- Position-dependent byte-table translation of subsequent input into scratch storage; or
- A multi-stage transformation that loads word tables into larger scratch storage, combines scratch words through nested loops, and extracts bytes into the input scratch region.

The extraction path contains the eight-bit-masked shift count discussed above.

A later predicate selects companion words from either a second scratch region or the saved scratch region. When the second scratch region is selected, it is populated by byte-table translation or by the second conditional invocation of F-d2332752ccd0.

Four input-scratch words are combined with the selected companion region in A, B, C, D order. The fourth uses the same companion-region choice as the first three; branch convergence does not switch it to the other region.

### State refresh and destination transitions

The next refresh writes four context-combined words into the byte-state region at selectors A, B, C, and D.

The four word-destination pointers are redirected to these state locations. Redirection is incremental: the first pointer is redirected before completion of the fourth companion-word combination; the remaining pointers are redirected before their respective state stores. Later context-processing writes therefore need not target the original inherited word destinations.

During this refresh, the successor-position value is assigned the current position plus 16, before the second state-word store. This does not prove that every output cycle advances the effective output position by exactly 16.

**A separate byte-destination transition follows.** After all four state-word writes, and after preliminary context-dependent predicate calculations, the current byte destination is unconditionally replaced with the then-current inherited address used as both the first and third arguments at the post-substitution dependency site. This replacement occurs before the inner-cycle predicate is tested.

Consequences:

- Replacement does not depend on whether that dependency call executed.
- Replacement is an address reassignment, not a visible buffer copy.
- If the inner cycle repeats, the next 16 substitution stores use the replacement destination.
- Subsequent output-translation reads also use that replacement destination.
- If the inner cycle exits, the replacement has still occurred; the incoming byte destination is not visibly restored.

On inner-cycle exit, table-bank bases and working words are recalculated. The first two explicit argument values are replaced internally by derived bank addresses, and the outer cycle repeats.

## Side effects

Writes affect working words, scratch storage, the current byte destination, external output, and the four word destinations. Both word-destination pointers and the current byte-destination address change during refresh.

Writes are incremental, without visible transaction, rollback, or final commit. Invalid access or nontermination can occur after prior externally visible modifications.

Aliasing can expose both sequential reads and retained captures. In particular, adjustment-word aliasing must preserve the capture schedule rather than merely the final sequence of destination offsets.

No direct allocation or release is visible. The function does not visibly transfer ownership through its result. Dependency retention, mutation, allocation, release, and lifetime effects are unknown.

No explicit null, extent, alignment, selector, or overlap validation is visible. There is no explicit error status. Zero must not be interpreted as validation success or proof of a conventional processed length. Invalid memory behavior and exceptional dependency termination are **documented_only**.

## Dependencies

### F-d2332752ccd0

| Conditional site | Argument relationship | Follow-on use |
|---|---|---|
| After substitution and saved-word stores | First and third arguments are the same inherited address; second is inherited | Return ignored; unresolved loop-initialization data reloaded afterward |
| Subsequent-state preparation | Inherited source address, inherited second argument, second scratch destination | Return ignored; destination scratch words subsequently consumed |

Unknowns include argument meanings, access extents, overlap support, mutation footprint, shared-state preservation, ownership, and failure behavior.

The address shared by the first site's first and third arguments also supplies the later byte-destination replacement. This relationship does not establish copy-like semantics or memory validity after the dependency call.

No other explicit callable dependency is established.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Byte reduction:** A source byte of 255 produces reduced input 217. The unreduced sum 473 is not the reduced byte input.

2. **Stored-byte encoding:** Substitution bytes 0, 1, and 255 produce stored bytes 122, 251, and 249, respectively.

3. **No initial empty-input shortcut:** An inherited state interpreted as “no remaining input” does not alone authorize skipping initial table reads. The visible return decision follows transformation and output activity.

4. **Permutation:** With distinct selectors and disjoint storage, store 2 writes destination E using state selector H; store 14 writes destination M using state selector E.

5. **Sequential source observation:** If an early substitution store aliases a later state byte or table entry, that later read observes the completed store. Preloading every source is not equivalent.

6. **Retained first-group adjustments:** If store 2 modifies the adjustment word, stores 3–6 retain the complement and second adjustment captured around store 1. Recomputing them after store 2 changes the contract.

7. **Seventh-store reload:** If store 6 modifies the adjustment word, the captures around store 7 occur afterward. Stores 8–12 use that group's retained captures, even if store 7 or a subsequent store modifies the backing word again.

8. **Thirteenth-store reload:** A modification by store 12 can affect captures around store 13. A modification by store 13 does not refresh the retained values used by stores 14–16.

9. **Repeated context reads:** If a final-record destination store changes the context control field, a later final-record operation uses its later field read, not a phase-wide cached index.

10. **Destination replacement without a call:** If the first dependency predicate fails but execution reaches refresh, the byte destination is still replaced. If the inner cycle repeats, substitution writes and output-translation reads use that replacement address.

11. **Return boundary:** If the post-output termination predicate is negative, return zero without subsequent-input preparation or refresh-time destination replacement. Do not undo completed writes.

## Uncertainties

The following remain **documented_only**:

- Complete entry convention and inherited-state initialization.
- Unresolved data values, storage attributes, and mutability.
- Selector values, distinctness, bounds, and alignment.
- Exact loop counts, effective strides, and termination guarantees.
- Context-field meaning and complete record schema.
- Table dimensions and legal computed indices.
- Target endianness, signed overflow, address arithmetic, and shift semantics.
- Permitted aliasing and external mutation.
- Operand-level read ordering within individual expressions.
- F-d2332752ccd0 behavior, preservation guarantees, ownership, and failures.
- Algorithm identity, direction, and security properties.
- Invalid-access and exceptional-exit behavior.

These unknowns do not erase established capture boundaries, store order, pointer transitions, or return boundaries.

## Evidence

**Established static evidence:** Explicit access widths, address strides, ordered substitution stores, adjustment captures before stores 1, 7, and 13, retained cross-store adjustments, repeated context-field reads, two conditional dependency sites, incremental word-pointer redirection, unconditional refresh-time byte-destination replacement, and the zero return support this contract.

**Inferred intent:** Block-oriented processing and round-like context use are structural interpretations only.

**Unverified:** No runtime tests have been performed. No dependency implementation, concrete table contents, complete entry convention, target execution specification, or independently verified allocation layout was supplied. Acceptance examples are conditional requirements, not observed executions.
