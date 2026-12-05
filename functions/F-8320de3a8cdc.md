<!-- Trusted provenance: F-8320de3a8cdc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8320de3a8cdc

## Purpose

F-8320de3a8cdc performs an ordered sequence of indirect calls, shared-state reads, and byte, halfword, and word writes, followed by an unconditional loop with continuing calls and memory accesses.

**Established static evidence:** addresses and stored values depend on explicit arguments, hidden entry state, shared memory, ordinary call results, paired result components, and secondary register-derived outputs. The representation includes accesses to numerical address zero and other small addresses. It contains no normal return.

**Inferred intent:** some sequences resemble initialization or low-level state programming. No device, protocol, service, or application-level operation is established.

This is a trace-oriented contract. Repeated stores, fresh reads, and calls between related accesses remain significant even when their numerical results might coincide. A final-memory-state description would omit observable behavior.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the represented body. |
| Second | Opaque 32-bit value | No explicit use in the represented body. |
| Third | Pointer to a signed 16-bit quantity, with 32-bit numerical address calculations | Supplies write destinations and numerical operands for address construction. Its initial pointed-to value is not explicitly read. |
| Fourth | Opaque 16-bit pattern | Supplies several initial halfword stores. |

Let \(P\) denote the numerical third-argument address and \(V\) the fourth-argument pattern. These are specification labels, not implementation identifiers.

The third argument is not established as an ordinary array pointer. Multiplication of its numerical address produces destinations elsewhere in the address space. One writable halfword at \(P\) is insufficient to satisfy the access requirements.

### Hidden inputs

Execution additionally depends on:

- An incoming control-address quantity selecting the first indirect-call target.
- An incoming 32-bit register-derived quantity used after a four-place left shift.
- An incoming signed 16-bit register-derived quantity, denoted \(H\), used in initial stores.
- Shared locations and computed memory contents.
- Outputs of unresolved indirect calls, including secondary register-derived quantities.

Consequently, the supplied evidence does not establish a complete portable four-argument calling interface.

### Output, completion, and preconditions

There is no explicit returned value. If the terminal loop is reached and its calls and accesses continue normally, execution does not return.

Uninterrupted progress requires executable indirect-call targets, readable sources, writable destinations, and support for the represented widths and alignment. These requirements apply to literal, argument-derived, shared-state-derived, and call-derived addresses.

There are no visible null, range, alignment, permission, or status checks. Zero is used as an address rather than recognized as an error sentinel. A fault or nonreturning callee can stop progress after partial effects; no recovery or rollback is represented.

## Behavior

### Widths, arithmetic, and memory layout

Explicit accesses include unsigned 8-bit reads, 8-bit stores, 16-bit stores, and 32-bit reads and stores. Address arithmetic is represented through 32-bit quantities. Some call results occupy a represented 64-bit container whose lower and upper 32-bit components are separately consumed; this does not independently verify a 64-bit return convention.

Narrow stores retain the low 8 or 16 bits. Unsigned right shifts are logical. Two recurring extractions are:

- Low 24 bits, then a 14-place right shift.
- Low 30 bits, then a 20-place right shift, producing a value from zero through `0x3FF`.

Where signed multiplication or left shifting is involved, low-32-bit machine arithmetic is a conditional interpretation, not an independently established signed-language guarantee. Algebraic consequences and examples involving such operations are conditional on that interpretation.

No contiguous object layout is established. Observed relationships include:

| Width | Address relationship |
|---|---|
| Byte read | Computed address plus `0x01`; sometimes literal address `0x01`. |
| Byte store | Selector value plus `0x11`, or computed base plus `0x01`, `0x11`, or `0x1C`. |
| Word read or store | Computed address plus `0x14`. |
| Other word reads | Computed offsets including `0x04` and `0x44`, and literal address `0x44`. |
| Captured address | Twelve bytes beyond a base whose first two words are read. |

An explicitly read selector byte is zero-extended. Its value plus `0x11` therefore addresses `0x11` through `0x110`, not a separately supplied buffer.

For compound expressions without an explicit intermediate capture, relative evaluation order between independent operand reads is not established merely by their written placement. Separately captured reads and intervening statement-level operations provide stronger ordering evidence.

### Initial call boundary and halfword stores

Four indirect calls precede the first explicit store. Visible arguments include \(2P\), the hidden 32-bit entry quantity shifted left four places, and a retained \(2P\). Calls represented without arguments do not prove the absence of additional calling-convention inputs.

After these calls, eighteen halfword stores occur in this order:

| Store positions | Destinations, in order | Stored patterns |
|---|---|---|
| 1–2 | \(2P,\ P\) | \(V\), then low 16 bits of \(H\) shifted left five places |
| 3–4 | \(128P,\ 64P\) | \(V\), then the same shifted-\(H\) halfword |
| 5–10 | Three pairs of \(128P,\ 64P\) | \(V\), then low 16 bits of \(P\) shifted left seven places |
| 11–18 | Four pairs of \(128P,\ 64P\) | Zero, then the same shifted-\(P\) halfword |

Scaling is numerical address scaling, not an element displacement. Aliasing does not eliminate stores or change their order.

### Three shared-base reads before six clears

The shared base is read **three separate times before the six halfword clears**. Their order and uses are:

1. The first read captures a value for the final four destinations.
2. The second read determines and retains the second destination, by multiplication by 32.
3. The third read determines the first destination, by multiplication by 64, immediately before its store.

Denote these successive observations \(B_1,B_2,B_3\). The six zero-store destinations are, in order:

\[
64B_3,\quad32B_2,\quad
1{,}048{,}576B_1,\quad524{,}288B_1,\quad
1{,}048{,}576B_1,\quad524{,}288B_1.
\]

All three reads precede the first clear. The representation does not establish that they necessarily agree. In particular, the absence of an intervening represented call does not prove that externally observable shared-memory reads are interchangeable.

### Shared clears and call-driven halfword programming

A shared reset-like location is cleared after the six stores. Five explicit clears of this location occur across the represented pre-byte-programming sequence. Their application-level meaning is unknown.

Between clears, calls receive zeros, earlier results, shifted results, and lower or upper result components. Returned quantities become address operands without visible success interpretation.

The ensuing halfword programming uses several bases formed by shifting call-produced quantities left 16 places. Recurring destinations are:

- Twice a base.
- The base itself.
- The base plus its low 24 bits shifted right 14 places.
- The base multiplied by 256.
- A call-produced offset added to that multiplied base.

One stage stores zero at twice the base, zero at the masked-offset destination, a shifted halfword at twice the base, and another shifted halfword at the base. Later stages carry a preceding stage’s halfword into the masked-offset store. Calls separate some stores and produce later offsets.

Under low-32-bit machine arithmetic, a base formed by a 16-place left shift has zero low 16 bits. Its products and further left shifts can therefore yield zero when narrowed to a halfword. These value identities do not authorize removal or reordering of accesses.

Another halfword comes from masking to 30 bits, shifting right 20 places, then left 15 places. Only one extracted bit can survive 16-bit narrowing; the full extracted field is not preserved.

A later call-free span contains twelve halfword zero stores to numerical address zero, resulting from explicitly zero-valued address operands. Successful execution of these stores is conditional on the address mapping.

After another reset-like clear, a call-produced address receives zero stores at twice the address and at the address. Three subsequent secondary-output groups each contain two such pairs; a fourth contains one pair. The calling-convention meaning of those secondary outputs remains unresolved.

### Byte selection and word-state programming

The large following region alternates calls with selector-based byte stores and word stores.

A common pattern reads a byte at a computed address plus one and writes to that byte’s numerical value plus `0x11`. Stored values include zero, low bytes of shifted results, low bytes of word reads, and retained word fields shifted right 22 places.

Fresh selector reads after intervening calls remain fresh. A later clear can target a different address from an earlier write, even when both selectors are read from the same source address. Other stages derive a new selector-read address from an earlier selector multiplied by two or four.

Word stores frequently target a scaled numerical quantity plus `0x14`. Values include captured selectors, zeros, scaled results, earlier word reads, and shifted shared-state snapshots.

Some stages read the first two words at a computed base and retain the address twelve bytes beyond that base for a subsequent call. This establishes accesses and address propagation, not a record type or ownership relationship.

Additional explicit byte effects include paired stores at offsets `0x11` and `0x01`, and a store of the low byte of a scaled address at that address plus `0x1C`.

### Reset-selector shared-state observations

A reset-selector shared location introduces three explicit shared-state dependencies distinct from ordinary byte lookups:

1. **Earlier byte clear:** during the large byte-selection region, a fresh read is converted to an unsigned 32-bit quantity. Zero is stored at that observed value plus `0x11`. The captured value also supplies subsequent call arguments, including a four-place scaling, before a later byte lookup derives a replacement selector from twice that captured value plus one.

2. **Write following the later auxiliary snapshot:** after the second auxiliary snapshot described below and intervening calls, the reset-selector is read again for a byte store at its current value plus `0x11`. The stored byte comes from the retained auxiliary snapshot, not from the reset-selector.

3. **Later reread and address propagation:** after further calls, another reset-selector read is captured. Its value plus `0x11` receives the auxiliary snapshot shifted right 22 places and narrowed to a byte. Following additional calls, **this last captured selector**, multiplied by 64, supplies a word-read address.

The word obtained through that final address is then stored at four times its own numerical value plus `0x14`.

The declared width and signedness of the reset-selector location are not supplied. The representation shows conversion to, or use within, 32-bit address arithmetic; it does not justify treating this location as an explicitly established 8-bit lookup. Its three reads must not be replaced by one cached observation.

### Three auxiliary-state snapshots

The auxiliary shared location is explicitly cleared twice, at separated points. Three later reads have distinct capture boundaries and uses:

| Snapshot | Read boundary | Retained uses |
|---|---|---|
| First | After the first clear, many intervening calls, and a word store of an extracted field shifted left five places | Supplies a later word-store value after a five-place left shift. Further calls occur between capture and use. |
| Second | After the second explicit clear, an intervening call group, and a zero word store to a call-derived destination | Supplies the later reset-selector-directed byte stores and call arguments. |
| Third | After the last reset-selector capture has produced a word-read address and the resulting word has been stored | Multiplied by `0x02000000` to capture a destination base for a later word store at offset `0x14`. |

For the second snapshot, the first reset-selector-directed store receives its low byte. The later store receives its bits selected by a logical 22-place right shift and byte narrowing. Call arguments include the snapshot shifted left two places and shifted right six places.

For the third snapshot, the destination is captured before an intervening call group. The subsequent word store uses that captured destination and the previously obtained word value; it does not reread the auxiliary location at store time.

Under low-32-bit multiplication, only the low seven bits of the third snapshot affect its product by `0x02000000`. Nevertheless, the fresh read and destination capture remain observable dependencies.

Neither explicit clear guarantees that a later snapshot is zero. Nor does one snapshot establish another’s value: calls separate these boundaries, and unknown callees are not assumed to preserve shared state.

### Literal `0x44` reads and a separate computed read

Three distinct 32-bit reads access **numerical address `0x44`**:

- After a byte store of 8 at a retained base plus `0x11`, the first read supplies an argument to an indirect call.
- After intervening calls and a byte store of 5 to that same retained destination, the second read supplies an argument to a different call.
- Much later, after additional calls and writes, a third read supplies a word store at eight times a newly returned quantity plus `0x14`.

These are separate observations. No equality among them is guaranteed.

After the third literal-address read and its store, the returned quantity is masked to 30 bits and shifted right 20 places. Denote that extraction \(E\). Following another call group, a word is read from **computed address \(E+\texttt{0x44}\)** and stored at a separate call-derived address plus `0x14`.

This last access is not inherently another read of numerical `0x44`: its possible numerical source addresses range from `0x44` through `0x443`. It coincides with `0x44` only when \(E=0\).

### Final shared assignment and terminal repetition

A later unsigned 32-bit call result is shifted right 18 places and assigned to another shared location. Its value is therefore at most `0x3FFF`. Subsequent calls consume that value and derived arguments; no service semantics are established by the shared location’s role.

Before terminal repetition, additional calls and word stores occur. The function then reads an unsigned selector byte from numerical address `0x01` and stores the low byte of a call-derived quantity shifted left two places at selector plus `0x11`.

Each completed loop iteration contains:

- A call group using a retained 32-bit quantity and the preceding selector shifted left 18 places.
- A fresh selector-byte read from numerical address `0x01`.
- A byte store to the newly selected address plus `0x11`.
- A further call group producing the next retained quantity after a two-place left shift.
- Clearing of the separate retained source for the next iteration’s byte value.

The first in-loop byte store receives the pre-loop retained quantity shifted right 22 places and narrowed to eight bits. Every later completed iteration stores zero through that path.

The loop has no represented exit. Zero byte values do not make it inert: calls, fresh reads, and stores continue.

## Side effects

- **Memory:** byte, halfword, and word mutations at literal and computed addresses, including repeated and potentially aliasing stores.
- **Shared state:** five reset-like clears, two auxiliary clears, fresh shared observations, and a shifted-result assignment to another shared location.
- **Indirect dependencies:** effects are unknown and may include memory mutation, invalidation of previously obtained addresses, ownership changes, or nonreturn.
- **Ownership:** no explicit allocation or release is identified in this body. Address-like results are used without visible lifetime or ownership validation.
- **Partial execution:** earlier effects remain possible when a later access faults or a callee does not return. No rollback is visible.
- **Concurrency:** no explicit lock, atomic operation, barrier, or interrupt-control operation is established. Thread safety and reentrancy are unknown.

Shared-location descriptions do not establish disjoint storage. The supplied overlap notice leaves possible aliasing unresolved.

## Dependencies

F-8320de3a8cdc is the only mapped opaque function ID supplied. No mapped opaque IDs identify the indirect callees; none are invented here.

**documented_only:** callee identities, signatures, return conventions, secondary-output meanings, error conventions, ownership effects, and shared-state effects remain unresolved. Similar target-construction arithmetic does not establish dependency identity or equivalent behavior.

Execution also depends on address mapping, permissions, alignment behavior, endianness, calling conventions, and any externally observable effects of memory accesses.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial ordering:** with valid destinations and returning calls, all eighteen initial halfword stores occur in the tabulated order. Keeping only their final values is insufficient.

2. **Initial aliasing:** if \(P=0\) and address zero permits the stores, all eighteen initial stores target zero. The last stores zero.

3. **Narrowing:** if \(H=2048\), the five-place shift produces 65,536 mathematically; halfword narrowing retains zero under the machine-bit interpretation.

4. **Three base observations:** if successive base reads yield 1, 2, and 3, the first two clear destinations are 192 and 64. The last four alternate between 1,048,576 and 524,288. A single snapshot cannot reproduce this trace.

5. **Unsigned byte selector:** an explicitly read byte of `0xFF` selects destination `0x110`, not `0x10`.

6. **Independent auxiliary snapshots:** suppose the three auxiliary snapshots yield 3, `0x00400001`, and 1. Under the stated arithmetic interpretation, the first supplies word value 96; the second supplies byte values 1 and 1 at its two reset-selector-directed stores; the third supplies destination `0x02000014`. Earlier clears do not override these observations.

7. **Reset-selector address propagation:** if the last reset-selector capture is 9, its byte destination is `0x1A`, and its later word-read address is `0x240`. A subsequent change to the shared selector does not replace that already captured address operand.

8. **Fresh literal-word reads:** if the three reads at `0x44` observe different words, the two calls receive their respective observations and the later word store receives the third. The computed read at \(E+\texttt{0x44}\) remains separate.

9. **Selector mutation:** if intervening calls change selector memory, a later explicit reread can direct a clearing store elsewhere. Clearing the original destination is not guaranteed.

10. **Terminal transition:** if the loop proceeds normally, its first byte value may be nonzero; later values on that path are zero while fresh selectors and calls continue indefinitely.

11. **Invalid destination:** if a reached destination is unmapped, no explicit error result, recovery, or undo of earlier writes is established.

## Uncertainties

- **documented_only — purpose:** no application-level interpretation is established.
- **documented_only — interface:** hidden entry state and unresolved call outputs prevent a complete ABI contract.
- **documented_only — arithmetic:** signed overflow and signed left-shift behavior are not independently verified.
- **documented_only — shared declarations:** exact declared access widths for some named shared locations, particularly the reset-selector, are absent.
- **documented_only — memory model:** endianness, alignment tolerance, address-space mapping, and device-access semantics are unknown.
- **documented_only — aliasing:** shared symbols and computed destinations may overlap.
- **documented_only — omitted regions:** removal notices do not establish omitted behavior or independently verify reachability.
- **documented_only — execution:** unresolved callees and environmental faults prevent prediction of a complete successful trace, timing, or external termination.

## Evidence

This contract is based solely on the supplied static representation. No implementation access, dependency-body inspection, independent instruction analysis, or runtime tests have been performed.

The strongest evidence is explicit access width, ordering across separately represented operations, captured-value reuse, fresh shared reads, masks, narrowing, and the unconditional terminal loop.

The three shared-base observations, three reset-selector observations, three auxiliary snapshots, and three literal `0x44` reads are explicit dataflow distinctions. Their freshness is not an inference about callee behavior.

Initialization-like intent, recovered calling conventions, shared-location roles, and successful execution remain weaker or unresolved interpretations rather than behavioral guarantees.
