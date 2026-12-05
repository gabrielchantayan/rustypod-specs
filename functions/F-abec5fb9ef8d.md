<!-- Trusted provenance: F-abec5fb9ef8d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-abec5fb9ef8d

## Purpose

F-abec5fb9ef8d performs an ordered sequence of indirect calls, memory reads, narrow stores, word stores, and shared-state updates, then enters an unconditional call-and-write cycle with no represented return.

Its established behavior is an effect trace rather than a conventional argument-to-result transformation. Repeated accesses, fresh reads, retained values, and call boundaries are significant: dependencies and aliasing can change memory between observations.

**Inferred intent:** some phases resemble initialization and state publication. No application purpose, device protocol, reset mechanism, or supervisory operation is established.

This contract distinguishes:

- **Established static evidence:** operations explicitly present in the supplied representation.
- **Conditional consequences:** behavior dependent on valid accesses, returning dependencies, or a particular arithmetic interpretation.
- **documented_only:** unresolved properties, not implementation requirements inferred from names.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit use. |
| Second argument | 32 bits | No explicit use. |
| Third argument | Address used through 32-bit calculations | Supplies an initial writable halfword address and the numerical basis of scaled destinations. |
| Fourth argument | 16 bits | Supplies opening halfword payloads. |

For explanatory purposes, **P** denotes the third argument’s numeric address and **V** the fourth argument’s 16-bit value. These are contract notation, not source identifiers or an asserted object layout.

The interface does not establish an array. In particular, twice P means multiplication of the numeric address, not advancement by one halfword.

### Additional entry state

The visible operations also depend on incoming machine state outside these four arguments:

- A control-related value determines the first indirect target through an added displacement.
- An incoming integer supplies an argument shifted left by four.
- An incoming signed 16-bit value supplies opening halfword payloads after a left shift by five.

The complete calling convention and entry-state requirements are **documented_only**.

### Outputs, preconditions, and completion

There is no represented return value or normal return path. Outputs are indirect-call events and memory effects.

Progress requires executable indirect targets, valid memory accesses at their represented widths, suitable alignment, and dependency results usable in subsequent calculations. No null check, bounds check, argument rejection, or recoverable error result is visible.

The nontermination claim is conditional: a dependency may fail to return, redirect execution, or fault; a direct access may also fault.

### Shared-storage terminology

The following neutral labels distinguish storage roles without assigning application semantics:

| Label | Visible role |
|---|---|
| Shared address source | Read three times for an early halfword-clearing group. |
| Shared control storage | Repeatedly assigned zero. |
| Shared state storage | Assigned zero twice and read at three distinct later boundaries. |
| Shared destination source | Read at three distinct points to obtain numeric destinations or address bases. |
| Shared status storage | Assigned an unsigned dependency result shifted right by 18. |

These labels do not establish disjoint storage. Exact declaration widths and overlap relationships are **documented_only**; subsequent calculations use the represented integer widths.

## Behavior

### Widths, arithmetic, and layout

Direct accesses include 8-bit reads and writes, 16-bit writes, and 32-bit reads and writes. Some dependency results are represented as 64 bits and separated into low and high 32-bit portions.

Narrow stores retain only the destination width. A byte store retains the low eight bits; a halfword store retains the low sixteen bits.

Unsigned selector-byte reads are zero-extended. A destination formed solely as selector plus 0x11 therefore lies between numeric addresses 0x11 and 0x110, inclusive. This range does not apply to destinations obtained directly from shared destination storage or word-derived bases.

Relevant unsigned arithmetic consequences include:

- A low-24-bit mask followed by a right shift by 14 selects a value from 0 through 1023.
- A mask of 0x3fffffff followed by a right shift by 20 also produces 0 through 1023.
- A 32-bit unsigned value shifted right by 18 is at most 16383. Shifting that reduced value right by another 19 produces zero.

A wrapping 32-bit interpretation of address multiplication and left shifts is plausible, but not independently verified. Signed shifts and overflow must not be assigned unbounded mathematical semantics or assumed to follow a particular host language. Consequences requiring wrapping arithmetic are identified below.

Endianness, alignment requirements, and ordinary-memory versus device-memory interpretation remain unresolved.

### Opening calls and halfword writes

Four indirect calls precede the first direct store. Their arguments include twice P, the incoming integer shifted left by four, and a later call receiving twice P in both visible argument positions.

The opening stores occur in this order:

1. V at twice P.
2. The low sixteen bits of the incoming signed short shifted left by five, at P.
3. V at 128 times P.
4. The shifted incoming-short payload at 64 times P.
5. Three further pairs: V at 128 times P, then the low sixteen bits of P shifted left by seven at 64 times P.
6. Four further pairs: zero at 128 times P, then that same address-derived halfword at 64 times P.

These are separate accesses. Collisions between destinations can change final contents but do not remove earlier events.

### Three-read shared-address clearing boundary

The early clearing group observes the shared address source **three times before its first store**:

| Observation order | Use |
|---|---|
| First read | Retained for the four later large-scale destinations. |
| Second read | Captured as the basis of the 32-times destination. |
| Third read | Supplies the first, 64-times destination. |

The six zero-valued halfword stores then target, in order:

1. 64 times the third observation.
2. 32 times the second observation.
3. 1,048,576 times the first observation.
4. 524,288 times the first observation.
5. 1,048,576 times the first observation again.
6. 524,288 times the first observation again.

There is no intervening visible call or direct store among the three reads. Nevertheless, treating them as one observation requires an additional stability assumption, such as no asynchronous changes and no read-sensitive storage behavior.

All three observations precede all six stores. If a destination aliases the shared address source, a store cannot retroactively change these already captured values.

### Initial call chains and result-derived halfword stores

Shared control storage is repeatedly assigned zero at phase boundaries. Between assignments, call chains receive zeros, earlier results, shifted results, and separated low/high result portions. No visible status check conditionally skips subsequent work.

The next phase contains six principal result-derived halfword groups. Recurring destination forms are:

- Twice a derived address.
- The derived address itself.
- The derived address plus its low 24 bits shifted right by 14.
- 256 times the derived address.
- A returned displacement plus that 256-times address.

Several bases are formed from a result’s upper 32 bits shifted left by sixteen.

The first two groups each contain four ordered stores, including repeated writes at twice the base and a final write at the base. The following groups perform initial stores at twice the base and at the masked-offset destination, obtain a displacement through calls, then write at the displaced destination followed by the undisplaced 256-times destination. Carried halfword payloads connect groups.

Under wrapping 32-bit arithmetic, bases formed by shifting left sixteen have sixteen low zero bits. Some later shifted halfword payloads consequently become zero. That numerical simplification does not eliminate store events or dependency calls.

A following group performs further halfword writes using a masked-and-shifted base, the retained larger base, and destinations scaled by 8,388,608 and 4,194,304. Values are used numerically; no allocation, register-block layout, or ownership meaning is established.

### Explicit zero and secondary-result destinations

A subsequent region explicitly establishes zero-valued address bases, performs calls, then issues **twelve zero-valued halfword stores at numeric address zero**.

These are not an abstract clear operation or a no-op. Whether address zero is writable, device-backed, faulting, or an artifact of an inaccurate representation is **documented_only**.

Another chain supplies a destination for zero halfword writes at twice that address and at the address itself.

Four following groups use secondary machine-result values as destinations. The first three each issue two pairs of zero stores, alternating twice the supplied address and the address itself. The fourth issues one pair. Their result-channel convention is unresolved.

Shared state storage is then assigned zero. This assignment does not establish that later reads still observe zero.

### Byte-selected writes and interleaved word effects

A long, statically expanded sequence alternates byte writes with call chains. It is not established as one uniform traversal.

A recurring behavior reads an unsigned selector byte, adds 0x11 to that byte’s numeric value, and writes a byte there. Selector sources differ materially: scaled results, retained bases, doubled or quadrupled earlier selectors, and expressions involving an increment of eight followed by multiplication by 1024 or 2048.

Payloads include zero, low bytes of shifted call results, low bytes of word reads, and bits obtained by shifting retained unsigned words. Fresh selector reads remain fresh even where their address expression repeats across calls.

Interleaved word stores use destinations including four, eight, sixteen, and larger multiples of a base plus 0x14. These expressions do not establish a common structure.

Some later groups read words at offsets zero and four from a computed base and pass the address at offset twelve to a dependency. This establishes individual accesses, not a complete record layout. Another explicit byte store uses a destination at four times a result plus 0x1c.

Pairs of byte stores also occur at a retained base plus 0x11 and then that base plus one, with no intervening visible call.

### First reads of shared destination and shared state storage

The **first shared destination-source read** occurs after a call chain in the expanded byte-writing phase. Its value is retained and used immediately as the numeric base for a zero-byte store at base plus 0x11.

Calls and another byte-selected write follow. The retained value supplies call arguments and subsequently the address of a fresh selector read at twice that value plus one. That selector replaces the retained numeric value for later uses. This is not another read of shared destination storage.

The **first later shared-state read** occurs after a word store whose destination derives from the high portion of a paired result. The shared-state value is captured before an intervening call chain. The eventual word store writes that captured value shifted left by five at four times a later result plus 0x14.

Changing shared state during those calls does not change this already captured payload. Conversely, the earlier zero assignment does not justify replacing the captured read with zero.

### Retained-base updates and separate reads at 0x44

A later region reads a word through a retained base and shifts it left by ten. It then writes byte value **8** at that retained base plus 0x11.

The following call receives a **fresh 32-bit read at numeric address 0x44**, together with arguments derived from the retained word. Additional dependency calls follow.

Next, byte value **5** is written at the same retained base plus 0x11. Its following call receives a **second, separate 32-bit read at 0x44**.

The two reads are separated by calls and the byte write of 5. Their equality is not guaranteed. Dependencies may observe the intermediate byte value 8 and may modify the word at 0x44 before its second observation.

Further calls, word stores, and byte-selected writes follow before the next direct zero assignment to shared state storage.

### Second and third shared-state and destination-source reads

After the later shared-state zero assignment:

1. Five indirect calls occur.
2. A zero word is written at four times the final result plus 0x14.
3. Shared state is read again and retained.

This **second shared-state observation** may differ from zero because of intervening calls or aliasing.

Another five-call chain follows before the **second shared destination-source read**. The function writes the low byte of the retained second shared-state observation at this newly obtained destination plus 0x11.

More dependency calls follow, including arguments derived from the retained shared-state observation. The **third shared destination-source read** then supplies a fresh destination for a byte write containing the retained shared-state observation shifted right by 22.

The second and third destination observations need not match. The payload remains tied to the second shared-state observation; the destination does not.

After another five calls, the third destination observation is reused as the base of a word read at 64 times that observation. The word read supplies both a payload and the base of an immediate word store at four times that payload plus 0x14.

Only after this store does the **third shared-state read** occur. Its value, multiplied by 33,554,432, is retained across another five-call chain. A subsequent word store writes the previously read word at this captured scaled destination plus 0x14.

Thus the three shared-state reads have distinct roles: shifted word payload, retained byte payload, and scaled word destination.

### Later fixed and offset word reads

After additional selector writes and calls, a later result determines a word-store destination at eight times that result plus 0x14. The payload is a **third fresh word read at numeric address 0x44**.

The result is also masked with 0x3fffffff and shifted right by twenty. This retained quantity lies between zero and 1023.

Following another call chain, a different word store obtains its payload from a **separate word read at 0x44 plus that retained masked-and-shifted quantity**. Its destination is four times the new result plus 0x14.

The latter read address therefore ranges from 0x44 through 0x443. Alignment is not guaranteed by the expression. Even when the offset is zero, this is a later observation, not reuse of the preceding word.

### Status publication and terminal preparation

A late unsigned dependency result is shifted right by eighteen and assigned to shared status storage. Calls receive the reduced value. Its further right shift by nineteen is zero under the represented unsigned width.

Later selector reads use numeric address one because their address basis is explicitly zero. Additional word stores include a destination derived from a secondary machine-result channel.

Final preparation retains a dependency result shifted left by two, reads an unsigned selector byte at numeric address one, and writes the retained result’s low byte at selector plus 0x11.

### Unconditional terminal cycle

Each cycle contains two ordered groups of five indirect calls. Between them, the function freshly reads the selector byte at numeric address one and writes a byte at selector plus 0x11.

The first cycle’s payload is the low byte of the initially retained terminal payload shifted right by 22. At the end of that cycle, the retained payload is explicitly replaced with zero. Every subsequent cycle therefore writes zero, while continuing to read the selector afresh.

A separate result shifted left by two continues into the next cycle’s call arguments. This continuing call dataflow is not the payload that becomes zero.

No exit condition, timeout, cleanup, or normal return is represented.

## Side effects

Calls and direct accesses form an ordered trace. Unknown dependencies may observe previous stores, alter later-read memory, change shared storage, or fail to return.

Repeated stores must not be collapsed solely because their addresses and payloads match. Repeated reads must not be merged solely because they name the same storage.

Aliasing is unrestricted by the visible interface. Destinations may overlap arguments, shared storage, selector sources, or fixed-location data.

No direct allocation, release, or ownership transfer is established. Passing an address to a dependency proves neither retention nor preservation, and does not exclude release by that dependency.

There is no explicit rollback or error return. Failure can leave earlier effects observable. Atomicity, barriers, concurrency guarantees, interrupt exclusion, and reentrancy are **documented_only**.

## Dependencies

No dependency body or resolved target identity is supplied. These opaque IDs classify observed roles, not proven shared callees:

| Opaque ID | Observed role |
|---|---|
| F-unknown-001 | Entry-state-derived indirect invocation. |
| F-unknown-002 | Calls interleaved with direct memory effects. |
| F-unknown-003 | Calls supplying address-bearing or payload-bearing 32-bit values. |
| F-unknown-004 | Calls represented as supplying paired 32-bit result portions. |
| F-unknown-005 | Calls associated with secondary machine-result values. |

For every class, target identity, calling convention, side effects, failure encoding, ownership behavior, and preservation guarantees remain unresolved. Similar target displacements do not establish identical targets.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening trace:** with valid destinations and V equal to 0xa55a, the first direct halfword store writes 0xa55a at twice P. The next uses the shifted incoming-short payload at P.

2. **Three early observations:** if the shared address reads yield 2, 3, and 4 respectively, the clearing destinations are 256, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576. All three reads precede the first store.

3. **Narrowing:** a payload whose low sixteen bits are 0x8000 writes halfword value 0x8000 regardless of higher bits.

4. **Selector width:** selector byte 0xff selects destination 0x110, not a negative address.

5. **Captured state:** if the first later shared-state read observes 7 and a dependency changes the storage afterward, the associated shifted word payload remains 224, assuming the subsequent path completes.

6. **Fresh destinations:** if the second and third shared destination reads yield 0x100 and 0x200, their byte writes target 0x111 and 0x211 respectively, while both payloads derive from the same retained second shared-state observation.

7. **Independent fixed reads:** if the word at 0x44 changes between the calls following byte values 8 and 5, each call receives its own observation. The later word-store payload also uses a fresh read.

8. **Offset payload:** if the retained masked-and-shifted quantity is 3, the offset word-store payload is read at 0x47. Whether that unaligned access succeeds is environment-dependent.

9. **Zero-address failure:** a fault on the explicit zero-address halfword stores has no represented rollback or recoverable result.

10. **Terminal transition:** an initial terminal payload of 0x00c00000 produces first-cycle byte value 3. Later cycles write zero using fresh selectors. If all calls return and accesses succeed, execution never returns normally.

## Uncertainties

The following remain **documented_only**:

- Actual signature, entry-state requirements, and result-channel conventions.
- Completeness and accuracy of represented control-flow boundaries.
- Overflow and signed-shift semantics.
- Shared-storage widths, overlap, and asynchronous behavior.
- Endianness, alignment, and memory-map permissions.
- Meaning of low addresses, including zero, one, and 0x44.
- Dependency identities, effects, and memory-lifetime behavior.
- Whether accesses concern ordinary memory or device registers.
- Application intent and the purpose of the terminal cycle.

These gaps do not justify suppressing direct effects, merging fresh observations, or assuming dependency preservation.

## Evidence

Evidence consists solely of the supplied static representation and the opaque identity mapping for F-abec5fb9ef8d.

The representation explicitly supports the three early shared-address reads, the three later shared-state reads, the three shared destination-source reads, the separate fixed and offset word reads, access widths, retained-value relationships, and unconditional terminal cycle described here.

Warnings concerning removed regions and overlapping shared symbols limit completeness and layout confidence. They do not establish additional behavior.

No dependency implementations, verified calling convention, memory map, executable trace, or runtime observations were supplied. No runtime tests have been performed.
