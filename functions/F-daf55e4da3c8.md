<!-- Trusted provenance: F-daf55e4da3c8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-daf55e4da3c8

## Purpose

F-daf55e4da3c8 performs an ordered sequence of indirect calls, arithmetic-derived memory accesses, and global-state changes, then enters an unconditional repetition containing further calls and byte accesses. No normal return is represented.

Initialization or device control is plausible intent, not established behavior. The supplied representation does not identify the accessed regions as buffers, device registers, dispatch tables, or executable storage. This contract therefore describes access events and value relationships without assigning application semantics.

The observable contract includes repeated accesses, not just final memory contents. Calls separate many reads and writes; unresolved dependencies may change memory between those events. Neither preceding clears nor recurring address expressions establish stable global values.

All behavior below is based on static evidence. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width and interpretation | Visible use |
|---|---|---|
| First input | 32-bit uninterpreted value | No explicit use. |
| Second input | 32-bit uninterpreted value | No explicit use. |
| Address input | Pointer represented using 32-bit address arithmetic, nominally addressing 16-bit elements | Numeric address arithmetic, indirect-call arguments, and write destinations. |
| Halfword input | 16-bit uninterpreted value | Repeated opening halfword payload. |

The absence of explicit uses of the first two inputs does not establish their irrelevance to the complete machine-level calling convention. Some argument and result channels are incompletely represented.

The address input has no accompanying length, capacity, alignment guarantee, or ownership declaration. It is not established to designate a conventional buffer.

### Implicit inputs

Execution also depends on:

- An incoming control-location value used to construct the first indirect-call destination.
- An incoming 32-bit quantity shifted left by four for that call.
- An incoming signed 16-bit quantity used in opening stores.
- Global values and memory contents.
- Dependency results consumed as 32-bit values or two 32-bit components of a represented 64-bit result.
- Additional result-channel values whose exact producing relationships are unresolved.

A standalone invocation therefore requires an environment supplying more state than the four explicit inputs describe.

### Outputs, completion, and errors

There is no declared result or output object. Direct memory mutations and dependency effects are the visible outputs.

If every reached dependency returns and every reached access completes, execution eventually remains in the terminal repetition indefinitely. There is no represented normal exit, returned error, rollback, or recovery path.

A dependency may fail to return or may transfer control exceptionally. An invalid memory access may fault. The concrete behavior of either event is **documented_only**, not a promised error-handling interface.

### Preconditions and ownership

All reached indirect-call destinations must support the actual calling convention. Every reached memory address must permit its access width and direction.

Validity of the address input alone is insufficient: accesses also target scaled addresses, result-derived addresses, global-derived addresses, and low absolute addresses, including zero.

No input ownership transfer is established. Dependencies are not assumed to preserve, retain, consume, or release passed memory.

## Behavior

### Arithmetic, widths, and notation

Let \(P\) denote the numeric address input, \(H\) the 16-bit explicit payload, and \(S\) the incoming signed 16-bit implicit value. These are contract notation, not implementation identifiers.

Direct accesses use 8-, 16-, and 32-bit widths. Address and scalar calculations predominantly use 32-bit quantities. A narrow store retains the low destination-width bits under the represented bit-vector interpretation.

Multiplying \(P\) means multiplying its numeric address. A store at \(64P\) is not a store 64 elements beyond \(P\).

Logical right shifts apply to unsigned operands. Signed left shifts and signed multiplications do not establish portable language-level overflow semantics. Any modular arithmetic examples below explicitly assume 32-bit bit-vector arithmetic. Endianness, alignment requirements, and exact address-wrap behavior remain unresolved.

For global ordering, this contract uses descriptive roles:

- **Address-generating global:** supplies the six early scaled destinations.
- **Clear-state global:** receives several explicit zero assignments.
- **Payload global:** initially receives zero, is later captured for word payloads, and is subsequently cleared and read again.
- **Global selector:** supplies several late destinations and a captured address operand.
- **Publication global:** receives a right-shifted dependency result.

These labels distinguish represented roles, not proven disjoint storage. Global declarations and overlap relationships are incomplete.

### Opening calls and halfword stores

Four indirect calls precede the first direct write.

The first call receives \(2P\) and the implicit 32-bit quantity shifted left by four. Its destination depends on incoming control state. The third receives \(2P\) in both shown argument positions. The second and fourth have no explicit arguments shown; that does not establish absence of machine-level arguments.

The next 18 direct accesses are halfword stores:

| Store positions | Destinations, in order | Payloads, in order |
|---|---|---|
| 1–2 | \(2P,\ P\) | \(H,\ \operatorname{low}_{16}(32S)\) |
| 3–4 | \(128P,\ 64P\) | \(H,\ \operatorname{low}_{16}(32S)\) |
| 5–10 | Three repetitions of \(128P,\ 64P\) | \(H,\ \operatorname{low}_{16}(128P)\) |
| 11–18 | Four repetitions of \(128P,\ 64P\) | \(0,\ \operatorname{low}_{16}(128P)\) |

Repeated writes remain separate events even when addresses coincide.

### Three early global reads and six stores

After those 18 stores, the address-generating global is read **three separate times**, before any of the next six stores:

1. The first read captures the operand supplying the final four destinations.
2. The second read captures the operand supplying the second destination.
3. The third read supplies the first destination.

Writing \(g_1,g_2,g_3\) for these chronologically ordered read values, the six zero-valued halfword stores target:

| Store order | Destination |
|---|---:|
| 1 | \(64g_3\) |
| 2 | \(32g_2\) |
| 3 | \(1{,}048{,}576g_1\) |
| 4 | \(524{,}288g_1\) |
| 5 | \(1{,}048{,}576g_1\) |
| 6 | \(524{,}288g_1\) |

There is no intervening call in this block, but that alone does not prove equal reads: asynchronous changes and memory-region semantics are unresolved. Consolidating the reads requires an additional environmental contract establishing both value stability and the unobservability of removing read events.

### Early clearing and result processing

The clear-state global is assigned zero after the six stores. Further zero assignments occur at separate boundaries: after an initial zero-argument call sequence, before the result-derived halfword phase, after that phase, and after the twelve-store zero-address block described below. These are five represented clearing events, not one initialization event.

Early dependency chains receive explicit zero arguments, propagate results unchanged and shifted left by eight, and forward paired 32-bit result components. Some calls reuse a result in multiple argument positions.

No clear establishes the value seen by a later read across unresolved calls. Dependencies have no established global-preservation contract.

### Result-derived halfword phase

This phase repeatedly constructs 32-bit addresses from dependency results, often by shifting a result component left by 16.

The resulting halfword access groups include:

- Stores at twice a derived address.
- Stores at the derived address plus an extracted bit-field offset.
- Repeated stores at twice the same address.
- Stores at the derived address itself.
- Stores at 256 times a derived address, with and without a dependency-provided displacement.

For a derived address \(A\), the visible extracted offset is

\[
((A \mathbin{\&} 0x00ffffff)\gg14).
\]

It is value-dependent, not a fixed structure-field displacement.

Under 32-bit bit-vector arithmetic, an address formed by a left shift of 16 has zero low 16 bits. Narrowing that address, or that address shifted left by two, eight, or ten, to 16 bits therefore yields zero. These simplifications affect payload values, not access counts or call ordering.

One displacement-bearing store instead uses the narrowed payload

\[
\operatorname{low}_{16}\!\left(
((A\mathbin{\&}0x3fffffff)\gg20)\ll15
\right).
\]

That payload is not generally zero: the final halfword can retain bit 15.

Where a displaced destination is written before its undisplaced counterpart, both events remain required even when the displacement is zero. Calls that obtain the displacement remain between the surrounding access groups.

The phase ends with related halfword stores, repeated large-scale zero stores, and another clear-state assignment.

### Twelve consecutive stores to address zero

Following further calls, explicitly zero-valued working quantities determine a block of **twelve consecutive zero-valued halfword stores to numeric address zero**:

- Four stores through a zero-valued derived pointer: twice the pointer, the pointer itself, then the same pair again.
- Four stores through subsequently listed address scales: 256, 128, 134,217,728, and 67,108,864 times a zero-valued operand.
- Four final stores repeating the 256-times and 128-times destinations twice.

There are no calls interleaved within these twelve stores. Calls precede the block, and a clear-state assignment follows it.

This is not a safe-null-input guarantee. Address zero must support the accesses for successful continuation; no visible check rejects or bypasses them.

Later halfword groups use a returned address and additional result-channel addresses. Some repeat zero-store pairs without intervening calls. Those repetitions are also distinct events.

### Byte-selected writes and word accesses

A large subsequent phase interleaves dependency chains with byte-selector accesses and word-state updates.

For an actual unsigned byte read yielding \(b\), the recurring byte destination is numeric address \(b+17\), spanning addresses 17 through 272 inclusive. It is not established to be an offset within a larger object.

Selector sources include:

- Scaled dependency-derived quantities plus one.
- Quantities advanced by eight and scaled by 1,024.
- Twice or four times previously captured selectors, plus one.
- Other large-scale address expressions.

Payloads include zero, narrowed shifted results, low bytes of captured word loads, and bytes extracted by logical shifts.

Repeated reads of the same selector address occur across calls. A fresh read can choose a different destination. Conversely, where a selector or payload is explicitly captured, later uses consume that capture rather than implying a fresh read of its origin.

Word accesses frequently use a displacement of 20 from bases scaled by 4, 8, 16, or larger factors. Stored values include zero, captured selectors, scaled results, and loaded words. These expressions do not establish a uniform object layout.

### Later global capture boundaries

The payload global and global selector have specific observable read positions.

**First payload-global capture.** The payload global is initially assigned zero after earlier result-channel halfword stores. Much later, a word store using a dependency-result component completes, and the payload global is read before the next dependency chain. That captured value survives across the represented chain and supplies a subsequent 32-bit store payload shifted left by five. The store destination comes from a later dependency result.

Thus the shifted word payload uses the earlier capture, not the global’s value at the store. The initial zero assignment does not prove this capture is zero.

**Later clear and payload capture.** Still later, the payload global is explicitly cleared again. Five calls follow, then a zero-valued 32-bit store at a result-derived destination with displacement 20. Only after that store is the payload global read again.

This new capture supplies byte payloads across further calls:

- Its low byte is written to a destination selected by a then-current global-selector read.
- After additional calls, its value logically shifted right by 22 is narrowed to a byte and written using another global-selector read.

Changes to the payload global after this capture do not retroactively replace those represented payloads.

**Fresh destination capture.** After the second byte write, further calls precede a word read at 64 times the captured global selector. The loaded word is stored at four times its own numeric value plus 20. The payload global is then read afresh and multiplied by 33,554,432 to capture a later destination base.

Another call chain follows. The loaded word is then stored at that captured base plus 20. This fresh payload-global read supplies the destination, whereas the earlier capture supplied byte payloads.

**Distinct global-selector reads.** Three late reads must remain separate:

1. An earlier read chooses a zero-byte destination at the read value plus 17. Its captured value also feeds subsequent dependency arguments.
2. After the later payload-global clear and capture, another read chooses the destination for the captured payload’s low byte.
3. Following more calls, a fresh read is captured for the shifted payload’s byte destination. That same capture is reused after further calls as the operand for the word-read address scaled by 64.

These global-selector reads are not established to have byte-width storage or byte-range values. The 17–272 destination bound applies to actual unsigned byte selectors, not automatically to this global.

### Other late state changes

Other visible late behavior includes:

- Two separate pairs of equal byte payloads written first at a base plus 17 and then at that base plus one.
- Byte value 8 and later byte value 5 written at the same captured base plus 17, with calls between them.
- Separate word reads from numeric address 68, including reads used for dependency arguments and a later word-store payload.
- Word reads at derived-base displacements zero and four.
- Dependency arguments formed at byte displacement 12 from derived bases.
- A byte store at a result-derived base plus 28.
- Further selector reads, byte writes, and word-state stores.

The publication global receives an unsigned 32-bit dependency result logically shifted right by 18. Its assigned value is consequently between zero and 16,383. Subsequent dependencies may modify the global; the assignment does not establish a persistent invariant.

### Terminal repetition

Immediately before the loop, an unsigned byte is read from numeric address one. Its value selects a byte destination at selector plus 17, receiving the low byte of a dependency-derived 32-bit value shifted left by two.

Each iteration contains two five-call chains, separated by a fresh selector read and a byte store.

The first chain receives the carried 32-bit value and the current captured selector shifted left by 18. After this chain, address one is read again. That fresh selector determines the byte-store destination.

The first iteration’s payload is the pre-loop shifted value logically shifted right by 22 and narrowed to a byte. At the end of the iteration, the separate payload carrier is explicitly set to zero. Later iterations therefore write zero through this particular store, while continuing to refresh the destination selector.

The second chain produces the next carried argument by shifting its final result left by two. The loop has no represented exit condition.

## Side effects

Direct side effects comprise ordered byte, halfword, and word accesses, plus global assignments whose declarations are incomplete. Indirect calls introduce additional unresolved effects.

No visible allocation, release, transaction, synchronization operation, or rollback mechanism is identified. This does not establish their absence inside dependencies.

Ownership, lifetime, concurrency, reentrancy, atomicity, and memory-ordering guarantees are **documented_only**. Global overlap or aliasing with arithmetic-derived accesses may affect outcomes and is not resolved by the descriptive global roles.

## Dependencies

F-daf55e4da3c8 is the only supplied opaque function ID. No separate opaque IDs are supplied for its indirect dependencies; none are invented here.

Established call-site facts are:

- Destinations are computed from incoming control state or embedded control-location arithmetic.
- Calls show zero through four explicit arguments.
- Results are consumed as individual 32-bit quantities, paired 32-bit components, or additional result-channel values.
- Captured arguments and results cross later call boundaries as described above.

Similar destination arithmetic does not establish shared callee identity. No dependency is assumed pure, total, memory-preserving, ownership-preserving, or guaranteed to return.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening trace.** If the first four calls return and accesses complete, the next 18 halfword stores follow the opening table. Equal final memory contents do not justify eliminating repeated events.

2. **Halfword narrowing.** For \(S=2\), the opening shifted payload is 64. For \(S=-1\), it is `0xffe0` under two’s-complement bit-vector interpretation; portable signed-shift behavior is not asserted.

3. **Three different early reads.** If the address-generating reads yield 1, 2, and 3, respectively, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, assuming those accesses are supported.

4. **Selector endpoints.** An actual byte selector of zero selects address 17; 255 selects address 272. These bounds do not constrain the unresolved-width global selector.

5. **Captured word payload.** If the first payload-global capture is 3 and a later dependency changes the global to 9, the specified later word payload is 96, not 288, assuming the shifts and accesses complete.

6. **Twelve zero-address stores.** Reaching the zero-address block with supported halfword accesses produces twelve zero-valued halfword write events. A single consolidated write does not satisfy an access-trace-sensitive contract.

7. **Post-clear capture.** If calls or the intervening word store change the payload global to `0x004000ab` before its post-clear read, the two captured byte payloads are `0xab` and 1. Their destinations depend on separate global-selector reads.

8. **Captured destination across calls.** If the later fresh payload-global read yields 2, its captured destination base is 67,108,864 under 32-bit arithmetic. A subsequent global change does not alter the specified word destination at that base plus 20.

9. **Captured selector reuse.** If the third late global-selector read yields 7, its immediate byte destination is 24. After the intervening calls, the specified word read uses address 448, even if the global selector has changed.

10. **Terminal continuation.** If calls return and accesses complete indefinitely, there is no normal return. After the first iteration, the terminal shifted-payload store writes zero, but fresh reads may keep changing its destination.

11. **Access failure.** A rejected reached access does not require continuation, rollback, or a returned error. Concrete fault behavior remains unresolved.

## Uncertainties

The following remain **documented_only**:

- Complete machine-level inputs, calling convention, and additional result channels.
- Dependency identities, signatures, side effects, ownership effects, and exceptional behavior.
- Exact access widths for globals whose declarations are absent.
- Signed-overflow, address-wrap, alignment, unaligned-access, and endianness rules.
- Memory-region classification, asynchronous mutation, and observable-access semantics.
- Aliasing among globals and direct addresses.
- Whether represented 64-bit results are aggregate returns or paired channels.
- Semantics of regions omitted from the supplied representation.
- Operational intent and the reason for low-address accesses.

Annotations about omitted regions and overlapping storage do not independently establish application behavior.

## Evidence

Evidence consists solely of the supplied static function representation. The previous draft and reviewer feedback are not treated as independent proof.

Established observations include the four explicit inputs, implicit entry-state dependencies, 18 opening halfword stores, three early address-generating global reads, twelve consecutive zero-address halfword stores, mixed access widths, later global capture boundaries, distinct selector reads, and unconditional terminal repetition.

Initialization or device-control intent is inference only. No independent implementation inspection, runtime execution, memory trace, or runtime test has been performed.
