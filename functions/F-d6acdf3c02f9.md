<!-- Trusted provenance: F-d6acdf3c02f9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d6acdf3c02f9

## Purpose

F-d6acdf3c02f9 performs an ordered sequence of dependency calls, global observations, and computed-address memory writes, then enters an unconditional repeating call-and-byte-write cycle.

**Established static evidence:** no normal return or bounded completion path is displayed. If execution reaches the terminal cycle, its dependencies keep returning, and its memory accesses succeed, execution continues indefinitely.

**Inferred intent:** repeated clears and narrow writes could support initialization or device control. Neither a particular device nor a successful initialization state is established.

This contract describes the supplied static representation. It does not establish independently verified machine behavior or assign undocumented contracts to dependencies.

## Interface

### Explicit inputs

| Position | Represented width or form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit value use is displayed. |
| Second | 32-bit uninterpreted value | No explicit value use is displayed. |
| Third | Pointer to 16-bit storage, with its numerical address transformed through 32-bit quantities | Supplies computed destinations, shifted call arguments, and address-derived halfword payloads. |
| Fourth | 16-bit uninterpreted value | Supplies repeated halfword-store payloads in the argument-derived phase. |

The third argument is not established as an ordinary buffer. No length, capacity, terminator, or bounded element traversal accompanies it. Scaling its numerical address is not equivalent to advancing through successive halfword elements.

The first two arguments’ lack of displayed uses does not resolve hidden calling-convention inputs.

### Ambient inputs and outputs

Ambient inputs include:

- Incoming return-link state, used to form the first call target by adding 4,094.
- An incoming 8-bit machine-state value used by early byte stores.
- Global storage, including repeated independent observations.
- Dependency results represented as 32-bit or 64-bit quantities.
- Secondary call outputs with unresolved production rules.
- Memory words and unsigned bytes used as payloads, selectors, or addresses.

No return value is displayed. Observable outputs consist of calls, reads, writes, global changes, and continuing execution.

Traversing a prefix successfully requires executable call targets and readable or writable locations of the required widths, subject to target alignment and memory-mapping rules. No explicit null, bounds, capacity, or ownership validation is displayed.

### Width and address conventions

A **byte**, **halfword**, and **word** mean 8, 16, and 32 bits. Explicit narrowing retains the low bits. Right shifts of unsigned words are logical. Unsigned 32-bit arithmetic discards overflow beyond bit 31.

Several address expressions instead involve represented signed 32-bit values or pointer-to-integer conversions. This contract does not assign universal wrapping semantics to those expressions. Numerical acceptance examples below use values that avoid the relevant signed-overflow ambiguity.

All stated displacements are in bytes. A word read whose result is narrowed for a byte store remains a word-width source access.

### Neutral storage labels

| Label | Established role |
|---|---|
| Storage A | Word captured immediately after the branch-controlling dependency returns. |
| Storage B | Global observed three times before six halfword clears. |
| Storage C | Global assigned zero five times across clearing phases. |
| Storage D | Global initially assigned zero, subsequently read three times, and explicitly cleared between its first and second reads. |
| Storage E | Pointer-valued global observed three times for direct byte destinations and later address derivation. |
| Storage F | Fixed word at numerical address 0x44. |
| Storage G | Global assigned an unsigned dependency result logically shifted right by eighteen bits. |

These labels identify recurring references, not necessarily disjoint physical objects. Some global widths and overlapping storage relationships remain unresolved.

## Behavior

### 1. Initial calls and ambient-byte stores

The first dependency invocation uses the return-link-derived target. Its returned 32-bit quantity, shifted left by three, supplies the first ambient-byte destination.

A long ordered call sequence follows. Displayed argument forms include:

- A preceding result shifted left by two.
- Two copies of a result shifted left by fourteen.
- An unshifted result paired with its four-times-scaled form.
- Explicit zero arguments.

Calls with no displayed arguments are not established as independent of ambient machine state.

Further ambient-byte stores use results shifted left by three. One later store instead uses a twenty-three-bit shift. These stores and the intervening calls remain distinct effects; identical resulting addresses would not justify collapsing them.

### 2. Branch capture and selection

The early conditional region establishes this order:

1. A dependency returns an unsigned word.
2. Storage A is captured as a word.
3. The incoming ambient byte is stored at the returned word shifted left by three.
4. The low thirty bits of that returned word are tested.

The additional call sequence is selected exactly when those thirty bits are zero. It begins with an explicit zero argument. After intervening calls, another invocation receives the captured Storage A word shifted left by two.

The capture occurs before the byte store. If the store overlaps Storage A, the later call still consumes the earlier capture. Neither the store nor an intervening dependency implicitly refreshes it.

Both branch outcomes continue through further dependency calls and computed writes. Their subsequent call-target state need not be identical merely because control reaches the same displayed continuation.

### 3. Argument-derived halfword writes

Saved address snapshots originate from the third argument. Dependencies consume doubled numerical addresses and an address shifted left by six before the following halfword phase.

The first halfword store writes the fourth argument at twice a saved address. The next writes, at an unscaled snapshot, the low sixteen bits of a saved address shifted left by fifteen.

Eight alternating pairs follow:

| Pair range | Destination scaled by 128 | Following destination scaled by 64 |
|---|---|---|
| First pair | Fourth argument | Fifteen-bit-shift-derived halfword |
| Next three pairs | Fourth argument | Low sixteen bits of a saved address shifted left by seven |
| Final four pairs | Zero | Same seven-bit-shift-derived halfword |

The scaled destinations derive from the retained argument-address snapshot. Thus the 128-times-scaled destination receives four input halfwords followed by four zero halfwords, each interleaved with a 64-times-scaled store.

No intervening dependency call is displayed within this store group. Repetition remains observable where memory mapping, aliasing, or external observation makes each write significant.

### 4. Storage B clears and dependency-derived halfwords

Storage B has **three separate displayed reads** before the next clear group:

| Observation | Retained use |
|---|---|
| First | Destinations scaled by 1,048,576 and 524,288 |
| Second | Destination scaled by 32 |
| Third | First clear destination, scaled by 64 |

No call or store is displayed between these reads. They are nevertheless separate observations, not one shared capture.

The six halfword clears occur in this order: third observation scaled by 64; second scaled by 32; first scaled by 1,048,576; first scaled by 524,288; then those final two destinations again. None of the later clears reloads Storage B.

Storage C is assigned zero three times during the ensuing dependency setup, with calls between assignments. Its fourth zero assignment follows the long dependency-derived halfword phase. Its fifth follows the explicitly zero-derived halfword phase.

Some dependencies supply represented 64-bit results. Their low and high 32-bit components are separated; high components feed later shifts and destinations. Other invocations receive both components and additional transformed values.

The halfword phase includes destinations at:

- Twice a computed base.
- The computed base itself.
- The base plus its low twenty-four bits logically shifted right by fourteen.
- The base scaled by 256.
- A dependency-produced offset added to that 256-times-scaled base.

Payloads include zero, narrowed shifted addresses, and halfwords retained from preceding groups. Some doubled destinations are written twice with a different destination written between them. Calls separate groups and sometimes separate address derivation from the ensuing writes.

Later operations also clear destinations obtained from a retained base’s upper sixteen bits scaled by 8,388,608 and 4,194,304, alternating twice. These expressions do not establish a contiguous array, record, or allocated extent.

### 5. Explicit zero-derived and secondary-output clears

A subsequent phase explicitly establishes unsigned zero address-forming quantities. Dependencies are called, but no displayed assignment replaces those retained quantities before their address uses.

The resulting group contains twelve halfword stores of zero at numerical address zero. There is no null rejection or substitute address. Dependencies are not assumed to preserve global memory; the zero-address conclusion concerns the retained quantities explicitly represented in this phase.

A following dependency chain supplies an ordinary pointer-like result. The routine clears a halfword at twice its numerical address, then a halfword at the pointer itself.

Four later groups use separate pointer-like secondary outputs:

- The first three groups each perform four halfword clears, alternating doubled and unscaled addresses.
- The final group performs two clears, doubled address first.

The production, validity, lifetime, and ownership of these secondary outputs are unresolved.

Storage D is then assigned a value derived from an explicitly zero unsigned quantity. The represented assignment is zero. This write does not imply that Storage D stays zero across later dependencies or computed-address writes.

### 6. Selector-directed bytes and word updates

A large subsequent region reads unsigned byte selectors and writes a byte at the numerical address equal to the selector plus seventeen. Such destinations range from 17 through 272 inclusive.

Selector sources include addresses derived using scales of two, four, sixteen, sixty-four, 128, 1,024, 2,048, and 8,388,608, often followed by a one-byte displacement. Some source addresses depend on earlier selector values; others depend on words, dependency results, or retained addresses.

Payloads include zero, low bytes of word reads, shifted word fragments, and narrowed dependency results. Intervening calls separate many selector observations. Reusing a source-address expression later does not reuse the earlier selector value.

For compound stores containing both a selector read and a payload read, the representation establishes that both supply the store, but does not independently settle their relative machine-level read order.

Word stores frequently use a twenty-byte displacement from a computed base. Payloads include:

- Zero or a widened selector.
- Four-times-scaled dependency results.
- Previously derived numerical addresses.
- Shifted captures of global values.
- Words read from other computed locations.

Some word destinations derive from the very word subsequently stored there. These are address computations, not evidence of a validated data structure.

Descriptor-like groups read a word at a base and another at base plus four, then pass base plus twelve to a dependency. No complete record layout, allocation size, or ownership model follows from these offsets.

Direct byte writes must remain distinct from selector-directed writes:

- Some groups write first at base plus seventeen, then at base plus one.
- One retained pointer-relative location at displacement seventeen receives 8 and later 5, with calls intervening.
- Another computed destination at displacement twenty-eight receives a narrowed address-derived byte.
- Storage E supplies direct pointer-relative destinations, not unsigned-byte selectors.

### 7. Explicit global reload chronology

#### Storage D

Storage D has **three displayed reads** after its initial zero-derived assignment. Its later explicit clear is a write, not a fourth read.

| Read | Ordering and use |
|---|---|
| First | Captured after preceding word updates and before another dependency sequence. Its value shifted left by five becomes a later word-store payload. |
| Second | Occurs after Storage D is explicitly cleared, five dependency calls return, and a computed word destination is cleared. Supplies a retained unsigned word for byte payloads and call arguments. |
| Third | Occurs after further calls, later Storage E observations, and a computed self-derived word update. Its value scaled by 33,554,432 supplies a later destination base with a twenty-byte displacement. |

The second read is not necessarily zero. Dependencies and computed writes occur between the explicit clear and that read.

Its retained value supplies a low-byte store, an argument shifted left by two, an argument logically shifted right by six, and a later byte obtained after a logical right shift by twenty-two.

The third read changes the source of the later destination base; it does not replace the retained second-read payloads. Further calls occur after capturing that base and before the associated word store.

#### Storage E

Storage E has three displayed observations:

1. The first pointer-valued capture supplies a direct zero-byte store at displacement seventeen. Later operations use the retained value in shifted arguments and a selector-source address.
2. After Storage D’s clear and second read, another dependency sequence precedes a fresh Storage E observation. The direct destination at displacement seventeen receives the low byte of the retained second Storage D capture.
3. Following further calls, Storage E is observed again. The direct destination at displacement seventeen receives the low byte of that same Storage D capture shifted right by twenty-two.

After additional calls, the third Storage E capture is scaled by 64 to address a word read. The resulting word supplies a self-derived word destination and the payload later stored through the third Storage D-derived base.

These direct destinations are not restricted to addresses 17–272.

#### Storage F

The word at 0x44 has three separate displayed reads:

- As a call argument after the retained pointer-relative byte receives 8.
- As another call argument after intervening calls and the write of 5.
- Much later, as a word-store payload at eight times a fresh dependency result plus twenty.

The third read is not a cached earlier argument.

A subsequent word store reads from an address formed by adding 0x44 to a masked-and-shifted dependency result. This may coincide with 0x44 for some inputs, but is a separate address expression and observation.

### 8. Late state and terminal cycle

Storage G receives an unsigned dependency result logically shifted right by eighteen. The assigned value is therefore between zero and 16,383 inclusive. This is not a persistent invariant: further dependencies and writes follow.

Later operations include fresh selector reads from address one, selector-directed zero-byte stores, a word store using a secondary output, and more dependency-derived word updates.

Immediately before the terminal cycle:

- A retained zero address-forming quantity makes the selector source address one.
- A dependency result shifted left by two supplies a retained unsigned word.
- A selector is read from address one.
- The word’s low byte is stored at selector plus seventeen.

Each terminal iteration contains ten displayed calls:

- The first receives the current four-times-scaled word and the preceding selector shifted left by eighteen.
- Four more calls follow.
- Address one is reread; selector plus seventeen receives the low byte of the retained payload word logically shifted right by twenty-two.
- The next call receives a preceding dependency result shifted left by two.
- Four more calls follow.
- A new four-times-scaled word is prepared for the next iteration, while the retained byte-payload word becomes zero.

The first iteration can therefore write a nonzero shifted byte. Every subsequent iteration’s explicit byte store writes zero, using a freshly read selector. The next iteration’s first call still receives the newly prepared word; zeroing the retained byte payload does not zero that call argument.

No exit condition, iteration limit, return, or recovery branch is displayed.

## Side effects

The routine explicitly performs byte, halfword, and word accesses, together with global accesses whose exact storage widths are not all established.

Its footprint is not bounded by the third argument. Destinations depend on arguments, globals, dependency results, secondary outputs, selectors, and transformed numerical addresses. Null-address writes are explicitly represented.

No final memory image is promised. Destinations may overlap each other or globals, dependencies may modify memory, and execution continues in the terminal cycle.

No allocation, release, ownership transfer, or retention guarantee is established. Supplying a pointer-like value to a dependency does not establish whether that dependency retains, preserves, or releases it.

No explicit error result, diagnostic, rollback, synchronization, or reentrancy protection is displayed. Access faults and dependency failures have unresolved handling; the representation supplies no local recovery contract.

## Dependencies

| Opaque function ID | Established interaction | Unresolved contract |
|---|---|---|
| F-unresolved-01 | Initial return-link-derived invocation; its result forms the first byte-store address. | Identity, complete inputs, memory effects, errors, and return guarantees. |
| F-unresolved-02 | Documentation handle for the remaining unresolved call population; consumes transformed values and supplies ordinary or secondary outputs. | Target equivalence, calling conventions, preservation, ownership, failures, and termination. |

F-unresolved-02 denotes a population, not a claim that all remaining calls invoke one function. Both IDs are documentation handles rather than independently resolved dependency identities.

No dependency is assumed to preserve globals, selectors, pointed-to storage, or shared state.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests. Each requires the preceding path to be reached, required dependencies to return, and relevant accesses to be permitted.

1. **Branch capture survives an overlapping store.** If Storage A contains 0x12345678 when captured, a following overlapping byte store does not refresh the captured value. When the conditional sequence is selected, its shifted argument derives from that earlier capture.

2. **Low-thirty-bit selection.** Controlling results 0, 0x40000000, 0x80000000, and 0xC0000000 select the additional sequence. Results 1 and 0x40000001 skip it.

3. **Independent Storage B observations.** If its three reads produce 2, 3, and 4, the clear destinations are 256, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576, in order. Differing adjacent observations require an environment that permits them.

4. **Input-halfword ordering.** With fourth argument 0xBEEF, the 128-times-scaled destination receives four 0xBEEF halfwords followed by four zero halfwords, interleaved with the eight 64-times-scaled stores.

5. **Zero-address phase.** With the explicitly established zero quantities unchanged as represented, the twelve-store halfword group targets numerical address zero. A contract that rejects or redirects null instead would not match this displayed behavior.

6. **Exactly three Storage D reads.** If dependencies change Storage D to 0x004000AB after its explicit clear but before its second read, the retained low-byte payload is 0xAB and its later twenty-two-bit-shift-derived byte is 1. The third read may independently select another word-store base. The clear itself contributes no read.

7. **Independent reloads.** Changes to Storage E between its later observations can produce different direct byte destinations. Changes to Storage F between its three reads can produce different call arguments and a different later word payload.

8. **Selector bounds and narrowing.** Selector 0xFE directs a byte store to address 271. Selectors 0 and 0xFF direct stores to 17 and 272. Narrowing source word 0x123456AB contributes byte 0xAB without reducing the source read width.

9. **Terminal transition.** Retained initial payload word 0x0AC00000 produces first-iteration byte 0x2B. Subsequent iterations explicitly store zero through freshly loaded selectors, while their initial call arguments continue to depend on newly prepared words.

## Uncertainties

The following remain **documented_only**:

- Complete routine boundaries and fidelity of the supplied representation.
- Hidden inputs, full calling conventions, and secondary-output definitions.
- Exact widths, overlap, volatility, and meaning of global storage.
- Endianness, address mapping, alignment requirements, and access-fault behavior.
- Signed shifts, signed overflow, and pointer-to-integer conversion semantics.
- Machine-level read ordering within compound expressions.
- Dependency ownership, preservation, asynchronous effects, errors, and termination.
- Any initialization, device-control, or protocol interpretation.

Reported omitted unreachable regions and overlapping symbols limit confidence. They do not establish additional behavior or justify discarding displayed accesses.

## Evidence

Established evidence comes from the supplied static representation. The prior draft, reviewer feedback, and embedded comments do not independently establish behavior.

The displayed accesses support the capture-before-store ordering for Storage A, three Storage B observations, **three Storage D reads separated by an explicit clear write**, three Storage E observations, three fixed-address Storage F reads, explicit narrow-memory operations, and the unconditional terminal cycle.

Domain purpose remains inferred. Unresolved dependency and machine contracts remain documented rather than assumed.

No runtime tests, dependency execution, or independent memory-map validation have been performed.
