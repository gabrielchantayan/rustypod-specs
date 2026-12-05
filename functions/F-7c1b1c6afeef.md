<!-- Trusted provenance: F-7c1b1c6afeef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7c1b1c6afeef

## Purpose

F-7c1b1c6afeef performs an ordered sequence of indirect calls, address calculations, mixed-width memory accesses, and shared-state updates, followed by an unconditional repeating phase. The supplied representation contains no normal return.

Established behavior includes repeated halfword stores, explicit writes at numeric address zero, selector-directed byte stores, computed word accesses, and reuse of captured values across calls. Repeated clearing suggests initialization or control activity, but that application-level purpose is **inferred intent**, not established behavior.

This contract describes the supplied static representation. Every later operation is conditional on earlier calls returning and earlier accesses completing. It does not establish that the original executable can reach every represented phase.

## Interface

### Explicit inputs

| Input | Represented form | Visible use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use |
| Second argument | 32-bit opaque value | No explicit use |
| Third argument | Pointer in a represented 32-bit address domain, nominally referencing a signed 16-bit element | Numeric address operand and write destination |
| Fourth argument | 16-bit opaque value | Initial halfword-store payload |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern. Multiples such as 128P describe numeric address arithmetic, not indexing within an established allocation.

No length, capacity, ownership descriptor, error destination, or completion callback is visible.

### Additional entry state

The initial operations also consume:

- An incoming represented 32-bit machine-state value, shifted left by four for the first call.
- An incoming represented signed 16-bit machine-state value, shifted left by five for initial stores.
- Incoming link-related state contributing to the first indirect target.

Their provenance and calling-convention roles are **documented_only**. Later operations consume ordinary dependency results, represented 64-bit results, and secondary result state not expressed as ordinary returns.

### Completion and preconditions

There is no explicit return value or normal completion path. Once the terminal loop is entered, execution continues indefinitely if calls return and accesses complete.

Progress requires executable indirect targets, compatible calling conventions, suitable entry state, and accessible computed addresses. Alignment, low-address mapping, and object lifetime requirements are environmental. No visible validation establishes them.

## Behavior

### Widths and arithmetic

Explicitly typed indirect memory accesses distinguish:

- Bytes: 8-bit reads or stores.
- Halfwords: 16-bit stores.
- Words: 32-bit reads or stores.

Store payloads are narrowed to the destination width. Represented 64-bit dependency results are sometimes separated into low and high 32-bit working values. Unsigned right shifts are logical.

**These explicit access widths do not establish the widths of named shared-storage accesses.** The excerpt supplies no declarations for those shared locations. Conversion into a signed or unsigned 32-bit working value establishes the subsequent working representation, not the underlying load width, storage size, signedness, or extension behavior. Likewise, assigning zero or a 32-bit expression to a shared location does not establish its store width.

Several address calculations use signed 32-bit working expressions. Their overflow and signed-shift interpretation remain unresolved. Examples invoking wraparound expressly assume a 32-bit modular address model. Masks retaining 24 or 30 low bits constrain particular calculations; they are not bounds checks.

### Initial calls and stores

Four indirect calls precede the first explicit store:

- The first receives twice P and the additional incoming 32-bit state shifted left by four.
- The second has no explicit arguments.
- The third receives twice P as both explicit arguments.
- The fourth has no explicit arguments.

The first target additionally depends on incoming link-related state.

Define **H** as the low 16 bits of the incoming signed 16-bit state shifted left by five, and **J** as the low 16 bits of P shifted left by seven. Subject to the arithmetic caveats, the following 18 halfword writes occur in order:

| Portion | Ordered writes |
|---|---|
| Opening pair | V at 2P; H at P |
| Second pair | V at 128P; H at 64P |
| Next three pairs | V at 128P; J at 64P, repeated three times |
| Final four pairs | Zero at 128P; J at 64P, repeated four times |

Every write is a separate event. Aliasing may change final contents, and externally observed storage may distinguish repeated equal writes. No preceding read of the original halfword at P is visible.

### Shared-location roles

The following are contract labels, not application semantics or claims of separate allocations:

| Label | Established use | Unresolved storage properties |
|---|---|---|
| **Scaling location** | Three observations feed address calculations; captured calculations use signed 32-bit working values | Storage size, load widths, declared signedness, and conversion behavior |
| **Cleared region** | Five explicit assignments of zero | Assignment widths and affected extent |
| **Scratch location** | Two explicit zero assignments and later observations used in signed or unsigned 32-bit working calculations | Storage size, load/store widths, declared signedness, and conversion behavior |
| **Shared selector** | Observations supply address bases and subsequent calculations, including unsigned 32-bit working snapshots | Storage size, load widths, and conversion behavior |
| **Shifted-result location** | Receives an unsigned 32-bit working result logically shifted right by 18 | Assignment width and resulting stored representation |

The supplied material reports overlapping shared symbols. These roles therefore do not prove disjoint storage. No shared-selector observation is established to be an unsigned-byte load.

### First shared-address clearing block

Three separate observations of the scaling location occur before the first clear. Let **A**, **B**, and **C** denote their values as used in the represented 32-bit calculations, in observation order.

The ensuing six halfword-zero destinations are:

| Order | Numeric destination |
|---|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

There is no intervening indirect call. Nevertheless, the observations remain distinct: external changes, aliasing, or special storage behavior are not excluded. Replacing them with one cached observation changes the represented schedule. Their underlying load widths remain **documented_only**.

### Cleared-region schedule

The cleared region receives five separate assignments of zero:

1. After the six halfword clears above.
2. After four subsequent indirect calls.
3. After eight further indirect calls.
4. After the extended dependency-driven halfword phases and a four-store large-scale clearing block.
5. After the zero-derived halfword block described below.

These are assignments to unresolved-width shared storage, not established halfword or word clears. Their affected byte extent cannot be specified from the excerpt.

Intervening dependencies receive zeros, retained results, and shifted results. No assignment establishes that the region remains zero after a call or another potentially aliasing access.

### Dependency-driven halfword phases

Several phases derive bases from high 32-bit portions of represented 64-bit dependency results, commonly shifted left by 16. Explicit halfword writes use destinations including:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits logically shifted right by 14.
- 256 times the base.
- 256 times the base plus a dependency-produced offset.

Payloads include zero, narrowed shifts, and values retained from preceding phases. Some address-related values are captured before calls and used afterward; those captures must not be silently refreshed.

Under 32-bit modular arithmetic, shifting a base left by 16 clears its low 16 bits. Several later narrowed shifted payloads consequently become zero. This conditional simplification neither removes the associated writes nor establishes valid destinations.

A later subsection derives a smaller address from the low 24 bits of a base shifted right by eight. It updates that address and twice it, then the original base and twice it. Four subsequent halfword-zero stores alternate between scales 8,388,608 and 4,194,304 of another derived quantity. The cleared region’s fourth zero assignment follows.

### Zero-derived and secondary-result destinations

The next phase explicitly establishes zero working values, performs calls with zero-derived arguments, and issues **12 separate halfword-zero stores at numeric address zero**.

After the cleared region’s fifth zero assignment, a dependency sequence produces an ordinary address-like result. A halfword zero is stored at twice that numeric address, then at the address itself.

Four further sequences produce address-like secondary results. For each of the first three, the pair “clear twice the address, then clear the address” occurs twice. For the fourth, it occurs once. All these clears are explicitly 16-bit.

The scratch location’s first zero assignment follows. Its assignment width is unresolved.

### Byte selection and computed word updates

A substantial middle phase interleaves indirect calls with selector-directed byte stores.

In the recurring selection pattern, an explicitly unsigned byte is read from a computed source. Its value plus 17 is the byte-store destination. Such destinations range from numeric address 17 through 272 inclusive. The selecting read does not load a full-width pointer.

Selecting-byte sources include scaled quantities plus one, using scales such as 2, 4, 16, 64, 128, 1,024, 2,048, and 8,388,608 in different subsections. Payloads include zero, narrowed shifted results, low bytes of explicit word reads, and portions of retained unsigned working values.

Explicit 32-bit stores occur at computed bases plus 20, including bases formed with scales 4, 8, 16, 512, and 4,096. Repeated offset 20 does not establish a common object type.

| Byte offset | Visible use |
|---|---|
| 0 | Explicit word read |
| 1 | Selecting-byte read or direct byte store |
| 4 | Explicit word read |
| 12 | Address passed to a dependency |
| 17 | Byte store |
| 20 | Explicit word read or store |
| 28 | Byte store in one subsection |

These relationships need not describe one structure. Unaligned word access support is environmental.

Two subsections store the same retained byte first at a base plus 17 and then at that base plus one. Another writes eight at a base plus 17, executes calls, then writes five at the same destination. Final-value-only descriptions lose these transitions.

### Scratch and shared-selector observation schedule

The significant shared accesses occur in this order, with intervening activity retained:

1. **First scratch clear.** The scratch location receives zero after the secondary-result halfword sequences.

2. **First selector observation.** A later observation of the shared selector is retained as an unsigned 32-bit working value. A byte zero is stored at that value plus 17. After calls, the snapshot supplies call arguments. Later still, a fresh unsigned byte read at twice that retained value plus one selects another byte-zero destination.

3. **Scratch observation after calls.** The scratch location is observed after intervening dependencies. The resulting signed 32-bit working snapshot survives further calls, then supplies a left-five-shifted payload for an explicit word store at a dependency-selected scale-four base plus 20. It is not assumed zero.

4. **Second scratch clear.** Much later, the scratch location receives another zero assignment.

5. **Captured scratch observation.** Five calls follow. Their final result selects an explicit word destination at four times the result plus 20, which is cleared. The scratch location is then observed and captured as an unsigned 32-bit working value before the next calls.

6. **Second selector observation.** After five further calls, the shared selector is observed afresh. A byte at its observed value plus 17 receives the captured scratch working value’s low byte.

7. **Third selector observation.** Dependency sequences use shifts of the captured scratch value. The shared selector is then observed again and retained as an unsigned 32-bit working snapshot. A byte at that snapshot plus 17 receives the low byte of the captured scratch value logically shifted right by 22.

8. **Selector snapshot reuse.** Five further calls precede an explicit word read at 64 times the third selector snapshot. There is no fresh shared-selector observation for that address. The word read is stored at four times its own numeric value plus 20.

9. **Fresh scratch observation for a destination.** After that word store, the scratch location is observed again. Multiplication by 33,554,432 forms a retained destination base. After five calls, the previously read word is stored at that base plus 20.

All scratch and shared-selector access widths remain unresolved. The 32-bit qualifications describe working values, not shared-storage transactions. The direct selector-derived destinations are not subject to the 17–272 bound applicable to unsigned-byte selection.

### Fixed and computed address-68 observations

Two earlier call sequences make separate observations of the named shared location at numeric address 68:

- After the direct byte store of eight, an observation supplies an argument to the first call of a five-call sequence.
- After those calls and the direct byte store of five, a fresh observation supplies an argument to another five-call sequence.

The second is not a cached copy of the first.

Much later, another fresh observation of that fixed location supplies the payload of an explicit 32-bit store at eight times a dependency-produced quantity plus 20. **The fixed location’s load width is not established:** neither its name, its use as a call argument, nor its use as a word-store payload supplies the missing declaration.

After intervening calls, a distinct, explicitly 32-bit read occurs at a computed base plus 68. That base retains the low 30 bits of a prior unsigned 32-bit result and shifts right by 20, giving a range of zero through 1,023. Its value is stored at four times another dependency result plus 20. This computed read must not be conflated with the fixed-location observations.

### Late shared assignment and terminal loop

An unsigned 32-bit dependency result is logically shifted right by 18 and assigned to the shifted-result location. The **assigned expression** ranges from zero through 16,383; the unresolved destination width prevents an unconditional claim about the stored representation or affected extent. Subsequent calls may modify it.

A later, independently produced result is also shifted right by 18, without another visible assignment to that location.

Before terminal-loop entry, a dependency result is shifted left by two. An unsigned byte is freshly read at numeric address one, and the low byte of the shifted result is stored at that selector plus 17.

For the loop, let **X** be the current shifted working result, **B** the retained address-one byte selector, and **T** a retained unsigned 32-bit payload. Initially, T equals the pre-loop X.

| Stage | Observable behavior |
|---|---|
| First call group | Five indirect calls. The first receives X and B shifted left by 18. The other four have no explicit arguments; the fifth produces the result used next. |
| Selector refresh | Fresh unsigned-byte read at numeric address one, retained as B. |
| Byte store | Low byte of T logically shifted right by 22 stored at B plus 17. |
| Second call group | Five indirect calls. The first receives the first group’s final result shifted left by two. The other four have no explicit arguments. |
| Transition | The second group’s final result shifted left by two becomes the next X. T becomes zero. B remains retained. |

The first loop store therefore uses pre-loop X’s bits 22–29. Every subsequent loop store uses zero under the represented retained-state behavior.

The selector argument to the next iteration’s first call comes from the preceding selector read, not a new read at iteration start. No exit condition, cancellation check, iteration limit, or normal return is visible.

## Side effects

Effects include explicitly sized indirect memory accesses, unresolved-width shared accesses and assignments, indirect calls, and repeated writes of equal values. Computed addresses may alias one another or shared storage.

The contract preserves represented ordering. It establishes no atomicity, synchronization, rollback, transaction, or hardware-level ordering guarantee. In particular, a shared zero assignment does not establish a four-byte clear or preservation of neighboring bytes.

No ownership transfer, allocation, or release is explicitly established. Dependency-produced address-like values are not proven live allocations. Unknown dependencies may retain, modify, invalidate, allocate, or release storage.

No explicit error result, diagnostic, exception handler, or recovery path is visible. Faults or nonreturning dependencies may leave earlier effects intact. Environmental interruption is not successful completion.

## Dependencies

F-7c1b1c6afeef is the only supplied opaque function ID. No mapped opaque IDs are available for its indirect dependencies; none are invented.

Targets depend on incoming state or embedded target arithmetic. Similar target calculations do not independently establish identical dependency identity.

For each unresolved dependency, identity, ABI, secondary-result meaning, memory effects, ownership effects, shared-state preservation, and return behavior remain **documented_only**.

“No explicit arguments” describes the visible call form, not an assurance that no incoming machine state is observed. Unused ordinary results do not make a call side-effect-free.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Independent scaling observations.** If the three observations produce working values 1, 2, and 3, the six halfword-zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in order. This does not specify the widths of the shared loads.

2. **Initial aliasing.** With P equal to zero, all 18 initial destinations coincide at zero. Every write remains required; the final halfword payload is zero.

3. **Halfword narrowing.** Incoming 16-bit state pattern 0x0800 produces H equal to zero after shifting left by five and retaining 16 bits. A wider store is not equivalent.

4. **Selector distinction.** An unsigned selecting-byte value of 255 selects address 272. No equivalent bound follows for the shared selector.

5. **Scratch snapshot reuse.** If the captured unsigned 32-bit scratch working value is 0xC04000AB, its low-byte store uses 0xAB and its right-22 byte store uses 0x01. An intervening change to shared storage does not refresh that snapshot. This example asserts no scratch load width.

6. **Shared assignment width.** Observing a zero assignment to the scratch location is insufficient to require a 32-bit zero transaction or unchanged adjacent bytes. Those properties remain **documented_only**.

7. **Selector snapshot reuse.** If the third selector working snapshot is three, the later word-read address is 192. An intervening shared-selector change does not replace the retained address operand.

8. **Fresh fixed-location observations.** If successive address-68 observations supply argument values seven and nine, the respective calls receive seven and nine. Caching seven for both changes behavior; neither observation is thereby proven 32-bit.

9. **Terminal ordering.** A refreshed address-one byte of nine selects destination 26. The byte store follows the first five calls and precedes the second five. The next iteration’s selector argument is nine shifted left by 18.

10. **Terminal payload.** A pre-loop X of 0x00C00000 yields three for the first loop store and zero thereafter. Continued successful calls and accesses do not produce normal completion.

## Uncertainties

The following remain **documented_only**:

- Original function boundary, calling convention, and additional entry-state provenance.
- Indirect dependency identities, executable-target interpretation, and secondary-result semantics.
- Signed overflow and reconstructed signed-shift behavior.
- Shared-storage declarations, sizes, access widths, signedness, and conversion rules, including the scaling, scratch, selector, cleared, shifted-result, and fixed-address-68 locations.
- Shared-storage overlap and aliasing relationships.
- Endianness, alignment, memory mapping, low-address validity, and lifetime.
- Concurrency, hardware observability, and ordering guarantees.
- Original-executable reachability and application purpose.

Reported unreachable-region removal and overlapping symbols limit structural confidence. They neither establish omitted behavior nor justify assuming separate allocations.

## Evidence

**Established static evidence:** explicit argument representations; explicitly typed byte, halfword, and word accesses; separate scaling observations; ordered shared assignments; fresh versus retained snapshots; distinct fixed and computed address-68 observations; and the terminal loop’s two five-call groups.

**Width boundary:** represented 32-bit working values and expressions are visible. Declarations establishing the underlying named shared-storage types or transaction widths are absent. Explicit indirect access widths do not repair that gap.

**Inferred intent:** repeated clearing and staged updates resemble initialization or control activity. No subsystem, hardware protocol, reset operation, or allocation discipline is established.

**Unknown:** dependency implementations, original instructions, complete shared-storage declarations, memory-map documentation, and runtime reachability.

No runtime tests have been performed. The acceptance examples are conditional reasoning from static evidence, not observed execution.
