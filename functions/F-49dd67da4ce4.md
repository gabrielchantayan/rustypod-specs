<!-- Trusted provenance: F-49dd67da4ce4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-49dd67da4ce4

## Purpose

F-49dd67da4ce4 performs an ordered sequence of indirect calls, shared-state assignments, and calculated-address memory accesses, followed by an unconditional repeating interaction. The supplied representation contains no normal return.

**Established static evidence:** inputs include explicit arguments, incoming execution state, shared storage, memory contents, and unresolved dependency results. Explicit memory operations include unsigned 8-bit reads, 8-bit writes, 16-bit writes, and 32-bit reads and writes. Some accesses address numeric locations zero, one, and 68.

**Inferred intent:** repeated clearing and scaled-address updates could participate in initialization or control-state programming. Neither the shared-state labels nor the access patterns establish a reset operation, device protocol, allocation scheme, or successful initialization.

This contract describes the supplied static representation. Its accuracy as a complete executable interface remains unresolved.

## Interface

### Explicit inputs

| Position | Represented kind | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use is visible. |
| Second | 32-bit uninterpreted value | No explicit use is visible. |
| Third | Pointer to a signed 16-bit quantity | Supplies a direct halfword destination and a numeric address used in scaling and bit manipulation. |
| Fourth | 16-bit uninterpreted value | Supplies opening halfword-store values. |

The apparent nonuse of the first two inputs does not establish their irrelevance to the actual calling convention or unresolved dependencies.

For descriptive purposes:

- **P** is the third input’s numeric address.
- **Q** is the fourth input’s 16-bit pattern.
- **S** is an incoming signed 16-bit execution-state value.

P is not established to designate an array. Doubling P means numeric address multiplication, not advancement by one halfword.

### Ambient inputs and shared locations

Execution additionally depends on an incoming control-flow-related value used to form the first indirect target, an incoming 32-bit value used in an opening shifted argument, S, ordinary and secondary call-result channels, and readable memory at calculated and fixed addresses.

Four shared-state roles must remain distinguishable:

| Descriptive role | Visible interaction |
|---|---|
| **Reset-labelled location** | Receives five explicit zero assignments in the early halfword-update portion. |
| **Scratch storage** | Receives separate zero assignments and is later sampled at three distinct points. |
| **Shared selector** | Is sampled three times late in the body to select byte destinations and a word-load address. |
| **Late shared-result destination** | Receives a call-derived unsigned value logically shifted right 18. |

These are distinct represented roles, not a guarantee of physically disjoint storage. Their widths and overlap relationships are not fully established. In particular, the five reset-labelled assignments are not scratch clears or the late shared-result assignment.

### Preconditions, outputs, and errors

Reaching any later event requires all preceding calls to return and all preceding accesses to complete. There is no visible validation of mapping, range, alignment, lifetime, or address-space suitability. A valid halfword object at P is insufficient for the remaining accesses.

No ordinary return value is specified. The terminal interaction repeats indefinitely. A fault, non-returning dependency, or other diversion may prevent later effects. No visible error result, handler, rollback, or recovery mechanism is provided.

Address and integer calculations are represented with 32-bit quantities. Some dependency results occupy 64-bit containers whose low and high 32-bit components are consumed separately. That representation does not establish a genuine 64-bit return convention.

Narrow stores retain the low eight or 16 bits. Explicit unsigned-byte reads yield values from zero through 255. This range must not be applied to the shared selector, whose width and signedness are unresolved.

Arithmetic consequences involving overflow are conditional on 32-bit machine-width bit-vector behavior. Signed-shift validity, pointer conversions, alignment, endianness, and address-space semantics remain **documented_only**.

## Behavior

### Ordering and sampling

The represented body is predominantly straight-line before the terminal loop. No visible input-dependent branch provides normal completion.

Calls, repeated stores, and distinct reads remain separate events even when their addresses or values coincide. Dependencies may modify globals, selector sources, or destinations. Captured values retain their particular samples; explicit rereads obtain new samples.

The ordering below describes the represented interaction, not a hardware memory-order or concurrency guarantee.

### Opening halfword writes

Four indirect calls precede the first explicit store. The first target depends on incoming execution state. Opening arguments include twice P and an ambient 32-bit value shifted left four. A subsequent call receives twice P in both visible argument positions.

The opening halfword-store sequence is:

1. Q at twice P, followed by the low 16 bits of S shifted left five at P.
2. Q at 128 times P, followed by that same shifted-S halfword at 64 times P.
3. Three repetitions of Q at 128 times P followed by the low 16 bits of P shifted left seven at 64 times P.
4. Four repetitions of zero at 128 times P followed by that address-derived halfword at 64 times P.

All scaling applies to numeric addresses. Target-width arithmetic may make destinations alias. No null, alignment, or range checks intervene.

A shared 32-bit address source then appears in three separate read expressions: one captures a value for later large scales, another determines a retained address scaled by 32, and another determines the first destination scaled by 64. No call intervenes between these expressions. Their physical sampling behavior is unresolved; the representation does not derive all destinations from one retained read.

Six zero halfword stores follow: first at the scale-64 destination, then at the retained scale-32 destination, then twice through the ordered pair of destinations obtained by scaling the first captured value by 1,048,576 and 524,288.

### Five reset-labelled zero assignments

There are **five explicit assignments of zero to the reset-labelled shared location**. If execution reaches all five, each remains a separate effect. Their physical store width is unresolved; they must not be described as established byte, halfword, or word stores.

| Assignment | Represented position |
|---|---|
| First | Immediately after the six opening shared-address-derived zero halfword stores. |
| Second | After the following four indirect calls. No explicit halfword store separates these first two assignments. |
| Third | After the next eight indirect calls, before the long call-derived halfword-update phase. |
| Fourth | After that long phase, including its final repeated scaled-address halfword stores, and before the calls leading to the twelve zero-address halfword stores. |
| Fifth | Immediately after those twelve stores, with no intervening call or explicit memory access. |

The first four intervening calls include a four-argument all-zero call and a later two-argument zero call, each followed by another indirect call. The next eight calls include shifted and forwarded dependency results before the third assignment.

Between the fourth assignment and the twelve-store group, fourteen indirect calls are represented. The relevant retained numeric quantities are explicitly zero, making all twelve halfword destinations numeric address zero and all twelve stored halfwords zero.

The fifth assignment precedes further indirect calls and additional call-result-derived halfword writes. The initial scratch zero assignment occurs later; it is not one of these five effects.

No visible direct read of the reset-labelled location establishes its value between assignments. Dependencies and aliases may observe or modify it. A zero assignment establishes an effect at that point, not a persistent zero invariant. Its label does not establish a reset, synchronization action, or completion signal.

### Call-derived halfword updates

Between the third and fourth reset-labelled assignments, calls alternate with calculated-address halfword updates.

A recurring address is formed from a call-derived 32-bit component shifted left 16. Destinations include:

- Twice that address.
- The address itself.
- The address plus its low 24 bits logically shifted right 14.
- The address multiplied by 256, sometimes plus a separately obtained call-derived displacement.

Stored halfwords include zero, retained halfwords, truncated shifted values, and a masked-and-shifted quantity that need not be zero.

Under 32-bit bit-vector arithmetic, an address formed by shifting left 16 has zero low 16 bits. Narrowing it or further left shifts of it to a halfword therefore produces zero. Multiplying the address by 256 does not necessarily produce address zero: the original component’s low eight bits may survive in the top byte.

The phase ends with further masked-address writes, repeated writes at the doubled retained address and the address itself, and four zero halfword stores alternating between two scaled destinations. The fourth reset-labelled assignment follows these effects.

After the fifth assignment, further halfword destinations come from ordinary results and secondary result channels. Some destinations receive repeated zero stores at twice a result-derived address and at the address itself. Neither pointer ownership nor a conventional owned-pointer return is established.

### Byte-selected destinations and word updates

Many later updates read an unsigned byte at a calculated source address and use that byte’s value as a numeric destination base. The following byte store addresses that value plus 17. Such destinations lie between numeric addresses 17 and 272 inclusive.

Selector-source calculations include factors of two, four, 64, 128, 1,024, and larger powers of two, commonly followed by offset one. Repeated reads of the same retained source address can be separated by calls and must remain distinct.

Written bytes include zero, low bytes of shifted call results, low bytes of loaded words, and bytes extracted using logical right shifts or masks. These selector reads are not pointer-width loads.

The body also writes 32-bit words at calculated bases plus 20. Bases include dependency results scaled by four, eight, 16, and larger powers of two. Values include zero, scaled quantities, retained shared snapshots, and newly loaded words.

Direct byte writes also occur at offsets one and 17 from retained bases without an unsigned-byte selector. One later direct write stores the low byte of a call-derived quantity multiplied by four at that scaled quantity plus 28. These accesses must not be conflated with byte-selected destinations.

Offsets alone do not establish flags, ownership metadata, or a common structure type.

### Three shared-selector samples

The shared selector is not interchangeable with an explicit unsigned-byte load. Its source width and signedness remain unresolved.

**First sample:** after an indirect-call sequence, the selector is explicitly converted to an unsigned 32-bit quantity. A zero byte is written at that captured value plus 17. Subsequent calls receive the captured value, including a form shifted left two. A later unsigned-byte read uses twice this retained selector plus one as its source address; that is not another shared-selector sample.

**Second sample:** much later, after the second scratch snapshot and another call sequence, the shared selector is evaluated again for the destination of the scratch snapshot’s low byte. That destination is the then-sampled selector plus 17.

**Third sample:** after further calls, the selector is sampled again and explicitly converted to unsigned 32 bits. The low byte of the retained scratch snapshot logically shifted right 22 is written at this new selector plus 17. This third selector value survives further calls and determines a 32-bit load at 64 times its captured value.

The ordinary byte-selector destination bound does not resolve these shared-selector destinations. None of the three samples may be substituted for another.

### Scratch clears, snapshots, and reread

Scratch storage receives an initial explicit zero assignment after the post-fifth-assignment halfword updates. A second explicit zero assignment occurs much later. Calls may change scratch storage after either clear.

Its relevant later observations are:

| Observation | Position and use |
|---|---|
| First snapshot | Taken immediately after a call-derived word store, after the initial clear and many calls. Retained across another call sequence, shifted left five, and stored as a word at a later call-derived base scaled by four plus 20. |
| Second snapshot | Taken after the later clear, five indirect calls, and a zero word store at a call-derived base scaled by four plus 20. Retained for byte stores and call arguments. |
| Independent reread | Taken after use of the third shared-selector sample, a word load, and a word store. Multiplied by 33,554,432 to retain a later word-store base. |

The second snapshot’s low byte supplies the second shared-selector-based update. Its left shift two and logical right shift six supply call arguments. Its logical right shift 22 supplies the update using the third selector sample.

The third selector later determines a word load at 64 times its retained value. The loaded word is stored at four times its own numeric value plus 20. Scratch is then independently reread. After another call sequence, the previously loaded word is stored at 33,554,432 times this new scratch sample plus 20.

The latter destination is not derived from either earlier snapshot.

### Three word reads at numeric address 68

Numeric address 68 is sampled three separate times.

For the first two samples, a retained base participates in the following order:

- A word at the base is loaded and shifted left ten.
- Byte value 8 is written at base plus 17.
- The first address-68 word sample supplies an indirect-call argument alongside the shifted word.
- Further calls occur.
- Byte value 5 is written at the same base plus 17.
- The second address-68 sample supplies a separate call alongside a newly call-derived shifted quantity.

Much later, following the scratch and selector interactions and further calls, a third address-68 sample supplies a word store at a newly call-derived quantity multiplied by eight plus 20.

A subsequent word read instead uses a calculated base plus 68. That base is a retained unsigned call-derived quantity masked to 30 bits and logically shifted right 20. The loaded word is stored at another call-derived base scaled by four plus 20. Even if this calculated base is zero, this remains a separate read event.

### Late layouts and shared result

Two late regions read calculated layouts containing 32-bit quantities at offsets zero and four. The first word influences selector-source addresses; the second supplies low or shifted bytes. An interior address at offset 12 is passed to an indirect dependency. Total size, contents at offset eight, ownership, and retained lifetime are unresolved.

Near the end, an unsigned 32-bit dependency result logically shifted right 18 is assigned to the late shared-result destination. Its value at assignment is between zero and 16,383. This assignment is neither a reset-labelled clear nor a scratch assignment. Later dependency behavior may change the destination.

Further updates select through numeric address one and write words using retained selectors or call-derived bases.

### Terminal repeating interaction

Before the loop, a dependency-derived quantity is shifted left two. An unsigned byte is read at numeric address one, and the low byte of the shifted quantity is written at that selector plus 17.

Each iteration has five indirect calls before a new address-one selector read and five afterward. The opening call receives the current shifted call-argument quantity and the current selector shifted left 18.

After the first five calls, address one is reread and a byte is written at the newly selected destination plus 17. The first iteration’s byte is the low byte of the initial shifted quantity logically shifted right 22.

The retained byte-source quantity is then set to zero. Consequently, subsequent loop-body stores write zero. A separate call-argument quantity continues to be updated from dependency results and need not become zero.

Each iteration resamples address one. Destinations may change indefinitely. No loop exit is represented.

## Side effects

Visible effects include the ordered memory accesses, five reset-labelled zero assignments, separate scratch assignments, late shared-result assignment, and indirect calls.

Calculated accesses may alias any shared location or call-visible memory. Logical distinctions between shared roles do not establish physical separation. Repeated assignments and stores must not be merged merely because they write the same value.

Dependencies may observe or overwrite earlier effects. Earlier writes are not undone by a later fault or non-returning call. No transaction boundary is visible.

No allocation or release operation is independently identifiable. Dependency allocation, release, ownership transfer, reference counting, and lifetime changes remain unknown.

No explicit locking, atomic protocol, or memory barrier is established. Volatility, concurrency visibility, device effects, and physical treatment of repeated accesses remain **documented_only**.

## Dependencies

F-49dd67da4ce4 is the only supplied opaque function identity. The indirect dependencies have no supplied opaque IDs; none are invented here.

Visible calls have zero through four explicit arguments. Results include 32-bit quantities, separately consumed low and high 32-bit components, and secondary outputs used as addresses or integers.

Arguments include zero values, numeric addresses, layout-interior addresses, shifted dependency results, fixed-address word samples, and captured shared values.

Dependency contracts remain **documented_only**: target identity, global preservation or mutation, ownership, result-channel interpretation, lifetime effects, exceptions, and non-returning behavior. Similar call patterns do not prove identical targets.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Numeric address scaling.** With P equal to 4,096, the first halfword destination is 8,192, not 4,098. Q is stored before the shifted-S halfword at P.

2. **Five separate reset-labelled assignments.** If execution reaches the fifth assignment, the explicit trace contains five zero assignments to that represented location: after the shared-address stores, after four calls, after eight more calls, after the long halfword phase, and immediately after the twelve address-zero stores. Counting scratch clears instead is incorrect.

3. **No persistent-zero assumption.** If a dependency changes the reset-labelled location after its first assignment, the second assignment still explicitly writes zero after the four-call interval. Assuming the first zero survives those calls changes the contract.

4. **Zero-address repetition.** Reaching the explicit zero-base group entails twelve consecutive zero halfword stores at numeric address zero, followed immediately by the fifth reset-labelled zero assignment. Replacing the twelve stores with one or inserting a validation failure changes the represented interaction.

5. **Unsigned-byte selection.** An ordinary selector byte of 255 selects destination 272. Sign-extending it to −1 is incorrect. This example does not establish the shared selector’s width.

6. **Retained scratch value.** If the first scratch snapshot is 3 and a later call changes scratch to 9, the retained shifted word-store value remains 96, not 288.

7. **Snapshot versus reread.** A second scratch snapshot of 0x0040007F supplies low byte 0x7F, right-shift-22 byte 1, and right-shift-six argument 0x00010001. A later independent scratch sample of 2 selects word-store address 67,108,884, including offset 20.

8. **Separate shared-selector samples.** Samples of 10, 20, and 30 select byte destinations 27, 37, and 47. The third also selects a later word load at 1,920.

9. **Independent address-68 observations.** Different values at the first two reads supply their respective calls. The third fixed-address read and later calculated-base-plus-68 read remain independent.

10. **Terminal state transition.** If execution continues, only the first loop-body byte may be nonzero. Later loop-body stores write zero, but their destinations and call arguments can continue changing. There is no normal return.

## Uncertainties

The following remain **documented_only**:

- Accuracy and completeness of the represented boundary and calling convention.
- Incoming execution-state requirements.
- Indirect dependency identities and contracts.
- Interpretation of paired and secondary results.
- Physical width of the five reset-labelled assignments.
- Shared-selector width, signedness, and conversion behavior.
- Shared-storage widths, overlap, and alias relationships.
- Overflow, signed shifts, pointer conversion, mapping, alignment, and endianness.
- Ownership, lifetime, volatility, concurrency, device semantics, and error policy.
- Executability of all represented accesses and completeness of omitted material.

These unknowns do not justify merging samples, assuming globals survive calls unchanged, repairing suspicious addresses, or deleting repeated effects.

## Evidence

Evidence is limited to the supplied static representation. Prior prose, comments, and symbolic labels are not independent evidence of semantics.

The five reset-labelled assignments are established by five distinct explicit zero assignments at the phase boundaries documented above. Their identity is represented consistently, but their physical width and separation from overlapping storage are not established.

Other established evidence comprises explicit access widths, address arithmetic, call boundaries, capture and reread points, fixed numeric addresses, narrow stores, and unconditional terminal repetition. Notices about omitted unreachable material and overlapping symbols limit completeness.

No implementation access, dependency inspection, or runtime tests have been performed. Acceptance examples express conditional consequences of static evidence, not observed execution.
