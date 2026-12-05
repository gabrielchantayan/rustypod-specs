<!-- Trusted provenance: F-e7681ff6eb7d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e7681ff6eb7d

## Purpose

F-e7681ff6eb7d performs an ordered sequence of indirect calls, memory accesses, and shared-state updates, followed by an unconditional repeating sequence. The supplied representation contains no normal return.

Application-level purpose is not established. The repeated clears and scaled-address writes are compatible with initialization or device-state manipulation, but neither interpretation defines the contract. No device, protocol, successful initialization condition, or coherent object model is established.

The behavior below is conditional on the supplied representation accurately describing execution and on preceding operations completing. It distinguishes:

- **Established static evidence:** represented accesses, widths, ordering, and data dependencies.
- **Inferred intent:** possible interpretations, not implementation requirements.
- **documented_only:** unresolved properties that must not be replaced with assumptions.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the supplied body. |
| Second | Opaque 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to a 16-bit location, repeatedly converted to a 32-bit integer | Initial destination and numeric basis for scaled addresses and stored values. |
| Fourth | Opaque 16-bit value | Initial halfword writes. |

Let **P** denote the represented 32-bit numeric third-input address and **V** the fourth input.

P is used as an address number, not merely as an array base. Multiplication of P must not be reinterpreted as ordinary element indexing. The initial contents at P are not explicitly read before the early writes.

The explicit interface does not account for all consumed entry state. Additional incoming state supplies:

- A control-state-relative first call target.
- A 32-bit value shifted left by four for the first call.
- A signed 16-bit value shifted left by five for early halfword stores.

The origins and validity requirements of this state are **documented_only**. The lack of explicit uses of the first two inputs does not establish their irrelevance to the actual calling convention.

### Results and completion

There is no represented return value, success indication, error code, or output length. Observable results consist of calls, memory accesses, shared-state changes, and continued execution in the terminal loop.

Some dependencies supply represented 64-bit results whose low and high 32-bit halves are consumed independently. Others supply additional result-state values without an established signature.

### Preconditions and ownership

Progress requires executable reached call targets and supported reached memory accesses. A writable two-byte object at P is insufficient: destinations also include multiplied addresses, dependency-derived addresses, byte-selected low addresses, and address zero.

No explicit allocation, release, retain, or ownership transfer is identifiable. Dependency effects may include any of these. Returned addresses have no established ownership or lifetime guarantee.

### Arithmetic and layout conventions

Access widths are 8, 16, or 32 bits where explicit. Offsets are byte offsets. Narrowed stores retain the corresponding low bits under a bit-vector interpretation.

Address formulas below describe represented arithmetic, not portable signed arithmetic. Pointer conversions use 32-bit quantities; the actual address-space width remains unresolved. Wraparound conclusions are conditional on 32-bit bit-vector semantics. Byte order, alignment, and access-fault semantics are not supplied.

## Behavior

### 1. Opening calls and initial writes

Four indirect calls precede the first explicit store:

- The first receives 2P and the additional incoming 32-bit value shifted left by four.
- The second has no explicitly represented arguments.
- The third receives 2P in both represented argument positions.
- The fourth has no explicitly represented arguments.

The first target depends on incoming control state. The other opening targets use fixed arithmetic constructions. No call is established to be pure or preserving.

Let **H** be the low 16 bits of the additional incoming signed halfword shifted left by five. The initial write trace is:

| Write positions | Destinations, in order | Stored halfwords |
|---|---|---|
| 1–2 | 2P, P | V, H |
| 3–4 | 128P, 64P | V, H |
| 5–10 | Three pairs of 128P, 64P | V, low 16 bits of 128P |
| 11–18 | Four pairs of 128P, 64P | Zero, low 16 bits of 128P |

All eighteen writes are separate effects. Aliasing or externally observable storage can make their order significant.

### 2. Opening shared-state reads and reset clears

For documentation, **shared address state** denotes the shared 32-bit quantity used immediately after those writes. **Reset state** denotes the location explicitly cleared five times. These labels do not establish distinct physical storage or application meaning.

The opening shared-address observations are distinct and ordered:

1. A first read is captured for the four later large-scale destinations.
2. A second read determines a retained destination equal to that observation multiplied by 32.
3. A third read determines the destination multiplied by 64, and a zero halfword is written there.
4. A zero halfword is written at the retained second-observation destination.
5. Four zero halfwords follow, using only the first captured observation: scales 1,048,576, 524,288, 1,048,576, and 524,288.

Thus read order and destination-write order differ. Collapsing all three observations requires an additional stability and read-effect assumption, even though no indirect call separates them.

All five explicit reset-state clears occur in this order:

| Clear | Position relative to other effects |
|---|---|
| First | Immediately after the six shared-address-derived halfword stores. |
| Second | After four calls: a four-zero-argument call, a call without represented arguments, a two-zero-argument call, and another call without represented arguments. |
| Third | After eight further calls, including zero arguments and arguments derived from intervening results. |
| Fourth | After the dependency-derived halfword phase described below, including its final four scaled zero stores. |
| Fifth | After fourteen intervening calls and the twelve address-zero halfword writes. |

After the fifth clear, dependency-returned halfword destinations are processed before the long byte-selected sequence begins.

Each clear is an independent write. Unknown calls between clears prevent treating them as redundant. The underlying storage width of reset state is **documented_only**.

### 3. Dependency-derived halfword phase

Between the third and fourth reset clears, calls transform earlier results into later arguments and addresses. Several represented 64-bit results are split into low and high 32-bit halves. Bases are repeatedly formed from a result’s high half shifted left by 16.

Halfword destinations include:

- Twice such a base.
- The base itself.
- The base plus its low 24 address bits shifted right by 14.
- A base multiplied by 256, with or without a dependency-returned offset.
- A low-24-bit masked base shifted right by eight, and twice that derived address.

Writes and dependency calls remain interleaved. Results must not be assumed to identify allocated objects or stable storage.

A shifted-by-16 base has zero low 16 bits under 32-bit bit-vector semantics. Its direct narrowing, or narrowing after further left shifts, therefore yields zero. This does not make the associated writes removable.

Not every derived halfword value is necessarily zero. One value masks such a base to 30 bits, shifts right by 20, shifts left by 15, and narrows to 16 bits. Its resulting bit pattern can be either zero or 0x8000. Dependency-returned values also provide potentially nonzero low-halfword stores.

Near the phase’s end, the function writes a dependency result’s low halfword through both masked and original bases, interleaves clears of those bases, and performs four final zero-halfword stores. Those final destinations alternate scales 8,388,608 and 4,194,304 of a captured upper-16-bit address quantity. The fourth reset clear follows.

### 4. Address-zero and returned-address writes

After fourteen calls following the fourth reset clear, explicitly zeroed address quantities produce twelve consecutive zero-halfword writes to address zero. No guard or alternate path is represented. The fifth reset clear follows immediately.

Later calls supply a primary halfword address and several secondary result-state addresses. The function writes zero at twice the primary address and then at the address itself. Subsequent groups repeat zero writes at twice a secondary address and at that address.

Address zero might be meaningful mapped storage, or the representation might be inaccurate. Neither explanation is established. Skipping the writes as null-pointer no-ops is unsupported.

### 5. Byte-selected updates and computed word storage

The long middle sequence repeatedly reads a byte, zero-extends it, adds 17, and writes one byte at the resulting address. Such destinations range from 17 through 272 inclusive.

Selector-byte sources include computed addresses with offsets of one byte and scale factors such as 2, 4, 16, 64, 128, 1,024, 2,048, and 8,388,608. A selector is a byte value used as an address quantity, not a pointer-sized load.

Stored values include:

- Zero.
- The low eight bits of shifted dependency results.
- The low eight bits of 32-bit memory reads.
- Eight-bit portions obtained after logical right shifts.

Calls separate many reads of the same selector-source address. Those later reads are fresh observations, not reuse of an earlier byte. Other selectors are explicitly captured and reused in subsequent calculations; capture and reread are distinct behaviors.

The function also accesses 32-bit quantities at computed addresses commonly ending in a 20-byte offset. Their bases have different scale factors. These accesses do not establish a single structure layout.

Two later groups write a captured byte at offsets 17 and 1 of a directly calculated base. Elsewhere, a directly calculated offset 17 receives byte value 8 and, after intervening calls, byte value 5.

Independent source reads within one assignment have no established relative evaluation order. Their values must be available before the corresponding store.

### 6. Complete trace of the second cleared shared location

**Auxiliary shared state** denotes the second explicitly cleared shared location. Its observations are represented in 32-bit quantities; its native storage width and overlap remain unresolved.

Its explicit access sequence is:

| Access | Timing and use |
|---|---|
| First clear | Before the long byte-selected update sequence, after the returned-address halfword groups. The assigned expression evaluates to zero. |
| First read | Much later, after a computed 32-bit store. Captured before intervening calls; its value is subsequently shifted left by five and stored as a 32-bit quantity at a dependency-selected address scaled by four plus 20. |
| Second clear | In the later phase, after descriptor-like accesses, a shifted-value byte write, and further calls. |
| Second read | After five calls following that clear and a computed 32-bit zero store. Captured for later byte values and call arguments. |
| Third read | Later still, after a selector-derived 32-bit read and store. This fresh observation determines a destination base scaled by 33,554,432. |

The second capture crosses another five calls before its low byte is written at a shared-selector-derived destination. It also supplies shifted call arguments and, later, its bits 22–29 for another byte store. It is not refreshed merely because dependencies execute.

For the third read, the scaled destination base is retained across calls. A later 32-bit store at that base plus 20 contains the previously captured selector-derived memory value.

Neither the first clear nor the second clear guarantees any later read observes zero. Dependencies or aliases can modify the storage. Conversely, later modifications do not change an already captured value.

### 7. Shared selector, address 68, and descriptor-like accesses

A **shared selector** is separately read three times and used directly as a destination base. These are not the computed byte-selector reads described above:

1. The first observation supplies a base for a zero-byte store at offset 17. Its captured value also participates in later call arguments and a computed selector-byte read.
2. The second observation, much later, supplies the base for a byte store containing the low eight bits of the second auxiliary-state capture.
3. After further calls, the third observation is captured. At its offset 17, the function writes the low eight bits of that auxiliary capture logically shifted right by 22.

Following the third selector observation and more calls, its retained value determines a 32-bit read at an address scaled by 64. That memory result is then stored at four times its own value plus 20. It is also retained for the later auxiliary-state-derived destination store.

The shared selector’s native width is **documented_only**. Unlike explicit selector-byte reads, these shared observations do not establish the 17–272 destination range.

Separately, the represented **32-bit storage at absolute address 68** has three fresh reads:

- One supplies an argument to a call following the byte-value-8 write.
- Another supplies an argument to a later call following the byte-value-5 write, with intervening calls separating the reads.
- Much later, another supplies a 32-bit store at eight times a dependency result plus 20.

A subsequent 32-bit read at a computed base plus 68 is a different access. Its base is derived by masking a result to 30 bits and shifting right by 20. It must not be described as an unconditional read of absolute address 68, even though the addresses can coincide when the base is zero.

Other later accesses read adjacent 32-bit quantities, use one as an address basis and another as a byte-store value, and pass an address 12 bytes beyond a computed basis to dependencies. Descriptor processing is inferred intent only.

A further shared location receives a dependency result logically shifted right by 18 before additional calls.

### 8. Terminal repeating behavior

Before entering the loop, a dependency result shifted left by two supplies a captured 32-bit quantity. The function reads the byte at address 1 and writes that quantity’s low eight bits at the selected address plus 17.

Each iteration then contains:

- Five ordered calls before the next selector read and byte write.
- A fresh byte read at address 1.
- One byte write at the newly selected address plus 17.
- Five further ordered calls, culminating in a result shifted left by two for the next iteration’s call arguments.

The first call of an iteration receives the current shifted result and the preceding captured selector shifted left by 18.

The first in-loop store contains bits 22–29 of the pre-loop captured quantity. At the end of that iteration, the quantity supplying this store is explicitly set to zero. Every subsequent iteration therefore supplies zero for this byte write, provided execution continues as represented.

The destination can change every iteration because address 1 is reread. There is no represented loop exit.

## Side effects

Direct effects include ordered 8-, 16-, and 32-bit stores; computed and low-address reads; five reset clears; two auxiliary-state clears; later shared-state updates; and an unconditional terminal cycle.

No rollback is represented. If a call does not return or an access prevents further execution, previously completed effects remain without an explicit undo operation.

No locking, atomicity, barriers, interrupt exclusion, or reentrancy protection is established. Repeated reads must not be collapsed on an unstated stability assumption. Final shared values cannot generally be guaranteed because later dependencies may modify them.

## Dependencies

Only F-e7681ff6eb7d has an established supplied function identity.

| Opaque reference | Meaning | Established interaction |
|---|---|---|
| F-unknown-01 | Unresolved entry-state-relative target | First call, with two represented 32-bit arguments. |
| F-unknown-02 | Documentation grouping for the remaining unresolved targets | Ordered calls with varying represented arguments, primary results, split 64-bit results, and secondary result state. |

F-unknown-02 does not assert a single actual callee. Each invocation remains a separate interaction; repeated construction patterns do not establish target identity.

Dependency signatures, failure behavior, ownership effects, memory effects, and preservation rules are **documented_only**. Calls without represented arguments may still consume registers or shared state. No dependency is assumed to preserve globals, retain or release memory, or return normally.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Initial writes.** With returning opening calls and supported destinations, V = 0xBEEF produces that exact halfword bit pattern in the applicable initial writes. All eighteen writes remain ordered even when destinations alias.

2. **Three opening observations.** If the shared-address reads observe 1, 2, and 3 respectively, the first two clearing destinations are 192 and 64. The four large-scale destinations use the first observation, not either later value.

3. **Five reset transitions.** A trace reaching the byte-selected phase includes all five reset clears at the stated boundaries. Dependency changes between clears do not justify omitting a later clear.

4. **Auxiliary capture versus freshness.** If the first auxiliary capture is 7 and a dependency subsequently changes the location to 9, the associated shifted word store uses 7 shifted left by five. Later explicit reads observe their own then-current values.

5. **Second clear does not freeze state.** If dependencies change auxiliary state after its second clear but before its second read, the second capture need not be zero. A further change before the third read can independently change the destination scaled by 33,554,432.

6. **Three shared-selector reads.** If those observations are 3, 9, and 12, their direct byte-store destinations are 20, 26, and 29. The later scale-by-64 memory read uses the retained third observation, giving address 768.

7. **Absolute versus computed address 68.** Dependency changes may make the three absolute-address reads differ. A later computed-base-plus-68 read with base 5 accesses address 73 instead.

8. **Zero-address writes.** If supported and reached, the zero-derived region performs twelve zero-halfword writes at address zero before the fifth reset clear. Skipping them changes the access trace.

9. **Fresh byte selection.** If an intervening call changes a reread selector byte from 3 to 9, the later byte-selected destination changes from 20 to 26.

10. **Terminal transition.** With continuing calls and accesses, the first loop write may be nonzero; subsequent loop writes supply zero while continuing to reread address 1. Returning success instead is incompatible.

## Uncertainties

The following remain **documented_only**:

- Actual function boundary, calling convention, additional entry state, and secondary-result validity.
- Accuracy of removed-region and unconditional-loop recovery.
- Indirect-target identities and complete signatures.
- Native widths and overlap of shared storage where explicit types do not resolve them.
- Address mapping, alignment, byte order, faults, and integer-to-address conversion.
- Signed left-shift and overflow semantics.
- Aliasing, concurrency, ownership, and lifetime.
- Application purpose, success criteria, and error semantics.

No represented validation, recovery path, or error reporting is established. An unsupported access does not imply a particular exception or returned failure.

## Evidence

This contract uses only the supplied static representation. Established evidence includes explicit access widths, the eighteen initial writes, three opening shared-address reads, five reset clears, distinct auxiliary-state captures, three shared-selector observations, three absolute-address-68 reads, and the unconditional terminal cycle.

Warnings report removed unreachable regions and overlapping global symbols. They limit confidence in recovered control flow and storage interpretation without establishing replacement behavior.

No implementation access, dependency bodies, machine-code inspection, memory-map documentation, or runtime observations were available. **No runtime tests have been performed.**
