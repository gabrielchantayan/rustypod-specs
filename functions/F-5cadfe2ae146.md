<!-- Trusted provenance: F-5cadfe2ae146; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5cadfe2ae146

## Purpose

F-5cadfe2ae146 performs an ordered sequence of indirect calls, mixed-width memory accesses, and shared-state updates, followed by a loop with no represented exit.

No application-level purpose is established. Repeated clearing suggests state manipulation, but does not establish initialization, reset, allocation, serialization, or exception handling.

This contract describes static evidence in the supplied representation. Every effect is conditional on execution reaching it, preceding calls returning, and intervening accesses permitting continuation. Explicit arguments alone do not determine behavior: incoming register state, dependency results, and fresh shared-memory reads also contribute.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First | 32-bit value | No explicit use appears. |
| Second | 32-bit value | No explicit use appears. |
| Third | Pointer to a signed 16-bit quantity | Write destination and numeric address used in arithmetic. |
| Fourth | 16-bit bit pattern | Data for early 16-bit stores. |

Here, **P** denotes the third input’s numeric address and **V** the fourth input’s bit pattern. These are descriptive labels.

No initial read of the quantity at P is represented. Apparent non-use of the first two inputs does not establish their irrelevance to the actual machine interface.

### Additional entry state

Early operations consume an incoming control-location value, an incoming 32-bit register value shifted left by four, and an incoming signed 16-bit register value shifted left by five. Their origins are not established by the explicit interface.

Later operations consume primary call results, secondary register outputs, and represented 64-bit results separated into low and high 32-bit portions. These forms do not establish actual dependency calling conventions.

### Outputs and preconditions

Observable outputs are calls, memory writes, and shared-state changes. No ordinary return value, success status, error status, or normal return is represented.

No validation is shown. Continuing execution requires compatible executable targets, usable result channels, permitted accesses at every reached address, and applicable arithmetic semantics.

A writable 16-bit object at P is insufficient: accesses also reach scaled numeric addresses, dependency-derived addresses, shared storage, address zero, and other low addresses. Null P is not established as safe.

## Behavior

### Widths, arithmetic, and ordering

Explicit dereferences establish 8-, 16-, or 32-bit accesses where those widths appear. A conversion into a 32-bit value, a 32-bit consumer, or a 32-bit destination store does **not** establish the width of a preceding read through an undeclared shared symbol.

For every undeclared shared reference in this contract, its source access width remains **documented_only** unless separately established. This includes the early three-read reference, the fixed-address shared reference associated with hexadecimal 44, and the shared references designated below as **W** and **R**.

Narrow stores retain the destination-width portion of the represented value. Byte stores of unmodified 32-bit data therefore use its low eight bits.

Address scaling transforms the numeric address: 64P is not the address of the sixty-fourth 16-bit element after P. Unsigned masks and logical right shifts support exact bit deductions. Signed left shifts, signed multiplication, and pointer-to-integer conversion do not establish portable wraparound.

Repeated accesses remain separate events. Aliasing, device memory, environmental changes, and dependency effects can distinguish them. Independent reads within one compound expression have no established evaluation order beyond their data dependencies.

### Entry calls and initial stores

Four indirect calls precede the first direct store:

- The first receives 2P and the incoming 32-bit register value shifted left by four.
- The third receives 2P and the doubled address retained from before the first call.
- The second and fourth have no displayed explicit arguments.

The routine writes V as 16 bits at 2P, then writes the narrowed, five-bit-left-shifted incoming signed 16-bit value at P.

Eight interleaved pairs follow, each writing first at 128P and then at 64P, without intervening calls:

| Pair | Data at 128P | Data at 64P |
|---|---|---|
| First | V | Narrowed shifted incoming 16-bit value |
| Second through fourth | V | P shifted left by seven, narrowed to 16 bits |
| Fifth through eighth | Zero | P shifted left by seven, narrowed to 16 bits |

Overlapping destinations preserve this overwrite order. Matching final contents alone does not preserve the represented effects.

### Three shared reads and six dependent clears

The same undeclared shared reference is read three separate times. Label the values used from these events **A**, **B**, and **C**, in read order.

The first value is captured in a represented signed 32-bit scalar. The later two reads participate in scaled-address calculations. These scalar and address uses do not prove three 32-bit source memory accesses: the shared declaration is absent, and its read width is **documented_only**. Any source-width-dependent conversion behavior also remains unresolved.

Using A, B, and C for the numeric values consumed by the represented arithmetic, six 16-bit zero stores occur in this order:

| Store | Numeric destination |
|---|---|
| First | 64C |
| Second | 32B |
| Third | \(2^{20}A\) |
| Fourth | \(2^{19}A\) |
| Fifth | \(2^{20}A\) |
| Sixth | \(2^{19}A\) |

The third shared read supplies the first store’s address. That store precedes the store using the second capture. No calls separate these events. Equality of A, B, and C requires additional environmental assumptions; the reads cannot be replaced by one capture.

### Five clears of a designated shared reference

A designated clearing reference receives five direct zero writes:

1. After the six dependent clears.
2. After an initial pair of call chains carrying zero arguments.
3. After further chains propagating primary and shifted results.
4. After the long derived-address 16-bit phase.
5. After the twelve address-zero stores described below.

The reference’s storage width and semantic role are **documented_only**. Calls separate these clears and may change its contents; the five direct writes do not establish persistent zero state.

### Derived-address 16-bit processing

The intervening phase passes zeros, shifted values, primary results, and high result portions through indirect calls. Some calls receive both portions of a represented 64-bit result and an additional retained value.

Several bases are formed by shifting high 32-bit result portions left by sixteen. Recurring 16-bit destinations include:

- Twice such a base.
- The base itself.
- The base plus its masked low 24 bits logically shifted right by fourteen.
- 256 times the base.
- 256 times the base plus a call-produced displacement.

Calls separate different groups. Similar address shapes do not permit merging groups, reusing dependency results, or moving reads across calls.

Under a fixed-width bit interpretation, shifting left by sixteen leaves zero low 16 bits; further left shifts narrowed to 16 bits can consequently write zero. A separately masked, right-shifted, then left-shifted value can retain a bit in a 16-bit store. The phase is therefore not uniformly established as clearing.

Later accesses also use a base formed from a pointer-like quantity’s masked low 24 bits shifted right by eight. Other clear destinations scale its upper 16 bits. These relationships establish numeric address calculations, not object layouts or allocation boundaries.

### Address-zero stores and returned-address clears

A subsequent phase explicitly sets the quantities supplying several bases and data values to zero. Their represented data flow produces **twelve consecutive 16-bit zero stores at numeric address zero**, without intervening calls.

No null check is represented. The accesses are established; their permissibility is not.

After further calls, a primary pointer-like result supplies a pair of 16-bit zero stores, first at twice its numeric address and then at that address. Three later secondary-result groups each perform two such pairs; a final secondary-result group performs one pair.

No result is established as newly allocated or live storage.

The routine then clears a shared reference designated **W**. Its declaration and access width are unavailable. This clear does not determine later W captures.

### Byte routing and word fields

A recurring shape reads an explicitly unsigned 8-bit value at a computed source address and writes one byte at that value’s numeric address plus 17. Destinations for this exact shape range from 17 through 272 inclusive.

Data includes zero, narrowed shifted call results, low bytes of explicit 32-bit memory reads, and extracted higher bits of retained words. Routing sources use several numeric scalings.

Calls frequently separate a data write from a later zero write. A fresh routing-byte read can select a different destination even when its source address is unchanged.

Numerous explicit 32-bit fields occur 20 bytes beyond scaled numeric bases. Some loads are retained across calls; others occur only after intervening stores and calls. These positions do not establish a complete record layout.

A separate undeclared shared reference, **R**, sometimes supplies destinations directly. Its access width and range must not be equated with those of the explicitly unsigned-byte routing reads.

### Earlier R capture

Before the late two-read R sequence, a fresh R read is converted to an unsigned 32-bit capture. That conversion does not establish R’s source access width.

The capture first selects a byte-zero destination at its numeric value plus 17. Calls and another routed write follow. A subsequent call receives the retained capture in its first, second, and fourth displayed argument positions; another later call receives four times that capture.

After additional calls, an unsigned byte is freshly read at **twice the original R capture plus one**. That byte selects another zero-store destination at its numeric value plus 17.

Changes to R during intervening calls do not replace the original capture. Memory at the derived routing source is nevertheless read afresh. The original R-derived destination need not lie within 17–272.

### Earlier W capture

Later, but before the late explicit W clear, an explicit 32-bit store targets four times a represented high result portion plus 20.

Its data comes from a retained unsigned 32-bit call result: retain the low 30 bits, logically shift right by twenty, then shift left by five. The resulting data lies between zero and 32736 inclusive.

**Immediately after this store, W is freshly read into a represented signed 32-bit capture.** W’s source access width remains **documented_only**.

The capture survives intervening calls. A later destination at four times a call result plus 20 receives an explicit 32-bit store of that earlier capture shifted left by five. No replacement W read supplies this consumer.

Neither the initial W clear nor assumptions about dependency preservation establish the capture’s value. Signed-shift uncertainty applies.

### Fixed-address reads and their consumers

Four distinct read events concern hexadecimal address 44. The first three use an undeclared shared symbol associated with that address. Only the fourth is an explicit 32-bit dereference.

| Event | Source-width evidence | Ordering and consumer |
|---|---|---|
| First fixed-address shared read | **documented_only** | After a byte store of 8 at a retained base plus 17; supplies the second argument of the following indirect call. |
| Second fixed-address shared read | **documented_only** | After intervening calls and a byte store of 5 at the same retained base plus 17; supplies the second argument of another indirect call. |
| Third fixed-address shared read | **documented_only** | Much later, supplies data converted as necessary for an explicit 32-bit store at eight times an unsigned call result plus 20. |
| Offset-address read | Explicitly 32 bits | After more calls, reads at hexadecimal 44 plus a retained offset; supplies an explicit 32-bit store at four times a later call result plus 20. |

The first call’s other displayed arguments include a word previously read from the retained base and shifted left by ten. The second call’s first argument is a newer call result shifted left by two. The undeclared shared source and unspecified dependency signatures do not establish argument-conversion details.

The fourth read’s offset comes from the same unsigned result that selects the third event’s destination: retain its low 30 bits and logically shift right by twenty. The offset ranges from zero through 1023 and survives intervening calls.

The fourth event reads memory at the **offset address**. It does not add the offset to a previously read value. With offset zero, it remains a separate fresh read at hexadecimal 44. Even then, its explicit 32-bit width must not be retroactively assigned to the preceding shared-symbol reads.

### Record-shaped reads and direct byte updates

Later processing explicitly reads 32-bit quantities at offsets zero and four from a derived region and passes an address twelve bytes into that region to calls.

The first word supplies arithmetic for a routing-byte source; the second supplies byte data. In one sequence, the second word survives calls: one routed write uses its low byte, and a later write uses its logical right shift by twenty-two, narrowed to a byte. The later routing-byte read is fresh.

Other direct byte effects include writes at retained bases plus one and plus 17, and at a derived base plus 28. These offsets establish neither region size nor ownership.

### Late W clear, captures, and R rereads

A later explicit zero write to W begins a distinct sequence:

- Calls follow the clear.
- A call-derived destination receives an explicit 32-bit zero at four times the result plus 20.
- Only afterward is W freshly captured as unsigned 32-bit data.

After further calls, a fresh R read selects a byte destination at its numeric value plus 17. The data is the low byte of this W capture.

More calls precede a **second fresh R read**, converted to unsigned 32-bit data. A byte store at this second capture plus 17 uses the retained W capture logically shifted right by twenty-two and narrowed to a byte. W is not reread for that write.

The second R capture survives another call chain and selects an explicit 32-bit read at 64 times its captured value. Call the resulting word **X**.

X is stored as 32 bits at four times X plus 20. **After that store**, W is read afresh and multiplied by \(2^{25}\) to form a retained destination base. Further calls intervene before X is stored as 32 bits at that base plus 20.

The two byte writes share one converted W capture but use different R reads. The scaled word read reuses the second R capture. The final destination uses another W read. None of these conversions or explicit word accesses resolves W’s or R’s source access width.

### Final shared update and terminal loop

A late unsigned 32-bit call result is logically shifted right by eighteen and written to another undeclared shared reference. The retained quantity ranges from zero through 16383; its later logical right shift by nineteen is necessarily zero. The shared destination’s width remains **documented_only**.

Further calls, fresh routing-byte reads at address one, and explicit word-field stores precede the terminal loop.

Immediately before the loop, an unsigned byte read at address one selects a destination plus 17. The stored byte is the low byte of a call-derived quantity shifted left by two.

Each iteration performs call chains, freshly reads the routing byte at address one, and writes at that byte plus 17. The first iteration uses the retained pre-loop quantity logically shifted right by twenty-two and narrowed to a byte. At iteration end, the retained byte-data quantity becomes zero; subsequent iterations write zero through this shape.

A call argument derived from a later result is refreshed between iterations. Routing destinations may also change. No termination condition or ordinary return is represented.

## Side effects

The write set is not bounded by explicit arguments. It includes argument-derived addresses, shared references, dependency-derived destinations, zero, and other low addresses.

Distinct symbolic references do not establish distinct storage. Supplied annotations report overlapping shared symbols; direct writes can therefore affect later shared reads without dependency intervention.

No direct allocation or release operation is identified. Dependencies may allocate, retain, invalidate, or release storage. No ownership transfer, lifetime guarantee, or global-preservation guarantee is established.

There is no represented validation failure, error result, recovery, rollback, or cleanup path. A fault, interruption, or nonreturning dependency can stop execution after a completed prefix. Atomicity and restoration are not guaranteed. Actual failure mechanisms remain **documented_only**.

## Dependencies

The supplied identity mapping establishes only **F-5cadfe2ae146**. No opaque IDs are available for its indirect dependencies; their identities remain **documented_only**, rather than receiving invented IDs.

Dependencies receive zero through four displayed arguments and provide primary results, secondary register outputs, or paired result portions. Targets depend on incoming control state or arithmetic on retained control-location values.

Actual signatures, hidden inputs, result conventions, memory effects, ownership effects, global preservation, and termination behavior are unknown. No displayed arguments does not prove a parameterless interface; a represented paired result does not prove an actual 64-bit return convention.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes the stated phase is reached and accesses and arithmetic permit continuation.

1. **Initial interleaving.** All eight scaled-address pairs preserve their individual writes and order, even where final contents coincide.

2. **Narrowing.** For P equal to hexadecimal 00001234, shifting left by seven and narrowing to 16 bits produces hexadecimal 1A00.

3. **Independent shared captures.** If the numeric values consumed as A, B, and C are 1, 2, and 3, the six clear destinations are 192, 64, 1048576, 524288, 1048576, and 524288. These values do not imply any source read width.

4. **Direct clear counts.** A sufficiently long prefix contains five direct clears of the designated clearing reference and twelve consecutive 16-bit zero stores at address zero.

5. **Earlier R retention.** If the converted R capture is 7, the initial byte-zero destination is 24. A later change of R to 100 does not change the derived routing-byte source from address 15.

6. **Earlier W retention.** If the earlier converted W capture is 3, its shifted word consumer receives 96. An intervening change of W to 9 does not replace that retained value.

7. **Distinct fixed-address consumers.** If the first two shared-read events supply argument values 11 and 22 under the applicable conversion rules, their respective calls receive those values separately. Their equality or small magnitude would not establish 32-bit source reads.

8. **Offset read, not value addition.** If the later unsigned result is hexadecimal 00300002, the retained offset is 3. The subsequent explicit 32-bit read is at hexadecimal 47, not a reuse of the earlier shared value plus 3. Alignment permissibility is assumed.

9. **Late byte data.** If the converted W capture is hexadecimal 12C000AB and the two R reads supply destination values 7 and 9, the byte stores target 24 and 26 with hexadecimal AB and 4B.

10. **Retained R and fresh W.** Continuing that example, the scaled word read uses address 576. If X is 5, it is stored at 40. If the subsequent fresh W value consumed by multiplication is 1, a later store writes 5 at 33554452.

11. **Continuation.** Continued terminal-loop execution writes zero after its first iteration through the described routing shape. A nonreturning dependency instead ends the required trace at that call, without rolling back earlier effects.

## Uncertainties

The following remain **documented_only**:

- Actual machine interface, function boundary, and calling convention.
- Origins and completeness of incoming register state.
- Dependency identities and contracts.
- Signed arithmetic, overflow, and pointer-conversion semantics.
- Undeclared shared-reference widths, signedness, conversions, and alias relationships.
- In particular, the early three shared source-read widths and the first three fixed-address shared source-read widths.
- Endianness, alignment, permissions, and device-memory behavior.
- Ordering of independent reads within compound expressions.
- Executable significance of removed regions and representation-processing changes.
- Real-environment reachability and application-level meaning.

No global postcondition such as “all state is cleared” is supported.

## Evidence

**Established static evidence:** explicit dereferences support the stated byte, halfword, and word widths where identified. The representation also supports initial interleaving, three distinct early shared reads, six dependent halfword clears, direct clear counts, retained captures, separate fixed-address consumers, late capture ordering, and an unconditional terminal loop.

**Width limitations:** the early shared reads feed represented scalar or address computations, but their undeclared source width is not established. Likewise, the first three fixed-address events use an undeclared shared symbol; only the fourth explicitly dereferences 32 bits. Subsequent conversions, call consumers, and 32-bit stores do not resolve those source widths.

**Inferred intent:** repeated clearing may indicate initialization or state management. This interpretation is not an acceptance requirement.

**Representation limitations:** supplied annotations report removed regions, overlapping shared symbols, and processing changes. They constrain conclusions about recovered interfaces and whole-program meaning.

No implementation access, dependency inspection, binary inspection, or runtime tests have been performed. Acceptance examples are arithmetic and ordering deductions conditional on the supplied static representation.
