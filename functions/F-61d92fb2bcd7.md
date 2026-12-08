<!-- Trusted provenance: F-61d92fb2bcd7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-61d92fb2bcd7

## Purpose

F-61d92fb2bcd7 performs an ordered sequence of dependency invocations, calculated memory accesses, and state mutations. Addresses and stored values depend on explicit arguments, additional incoming machine state, previously read memory, and dependency results. The represented execution ends in an unconditional loop rather than a normal return.

No application-level purpose is established. The repeated offsets and scaling operations do not establish allocation, serialization, device control, or a particular object model.

This contract distinguishes three evidence classes:

- **Established static evidence:** effects and value relationships explicitly represented in the supplied material.
- **Inferred intent:** possible interpretations that are not behavioral guarantees.
- **`documented_only`:** unresolved behavior for which the supplied material is insufficient.

The supplied representation reports invalid instruction data, removed unreachable regions, and overlapping global storage. Accordingly, this contract describes the represented execution conditionally; it does not establish that the original executable’s function boundaries or complete control flow were recovered correctly.

## Interface

### Explicit arguments

| Position | Represented width | Established role |
|---|---:|---|
| First | 32 bits | Supplied to the first indirect invocation. |
| Second | 32 bits | No explicit use is represented. |
| Third | Unsigned 32 bits | Used in address calculations and region selection; copied into an address-exposed local stack slot. |
| Fourth | Signed 32 bits | Supplies a conditionally selected value through a left shift by 10. |

The second argument’s apparent nonuse does not establish that the actual calling convention or incompletely represented dependencies ignore it.

### Additional required state

The represented operation is not determined by those four arguments alone. It also consumes:

- An incoming continuation-related value used to calculate the first indirect target.
- An incoming address-like value used as a store base and as shifted data.
- An incoming unsigned 32-bit value used in an early word store.
- Two incoming stack-associated 32-bit values used in later byte writes.
- A secondary dependency result used in large-scale address calculations.
- Memory at calculated locations and global storage associated with numeric addresses 1 and `0x3c`.

The origin, validity, and calling-convention requirements of these additional inputs are `documented_only`.

### Results and completion

No explicit return value is defined. Observable results are memory effects, dependency invocations, and effects performed by those dependencies.

If execution reaches the final loop and its calls and accesses continue to complete, the routine does not return. Dependency-induced termination, faults, exceptions, and nonlocal transfers remain unspecified.

### Widths and interpretation

Explicit byte accesses are 8 bits. Explicit word accesses are 32 bits. Several dependency results are represented as 64-bit quantities whose halves are consumed separately.

Byte stores retain the lowest eight bits of the supplied value. Unsigned right shifts are logical. The masks `0x3fffffff` and `0x7fffffff` retain the lowest 30 and 31 bits, respectively.

The global associated with address `0x3c` requires a separate distinction: its value is explicitly converted to unsigned 32 bits, but its declaration is absent. The converted value is established as 32 bits; the underlying source-memory access width is **`documented_only`**. Neither that conversion nor the later word stores proves a 32-bit read from `0x3c`.

Where examples involve potentially overflowing shifts or address calculations, they explicitly assume 32-bit machine-bitvector arithmetic. That assumption does not establish portable signed-arithmetic behavior, instruction-level overflow semantics, address wrapping, alignment, or endianness.

## Behavior

### Ordering and observation rules

The represented behavior is an effect sequence, not merely a final memory image.

Dependency invocations separate many reads and writes. Their contracts are unavailable, so they must not be assumed to preserve globals, accessible storage, or storage whose address has escaped. A dependency may also terminate execution or invalidate a later access.

Repeated selector expressions perform separate represented byte reads. Conversely, a value explicitly retained from an earlier observation remains the represented source of later calculations, rather than automatically tracking current memory contents.

Aliasing matters. A store may modify a later selector, overlap another field, or affect storage subsequently passed to a dependency. Repeated stores and intervening calls must not be collapsed solely because their displayed values or addresses match.

This ordering describes the supplied representation. Hardware transaction counts, volatile semantics, atomicity, and concurrent-observer guarantees are not established.

### Entry and early word writes

Five indirect invocations precede the first direct store. The first invocation receives the first explicit argument; its target depends on the incoming continuation-related state.

The first direct store writes a 32-bit word at offset `0x14` from the incoming address-like base. Its value is the incoming unsigned state shifted right logically by 5.

After further invocations, a dependency supplies an unsigned 32-bit result. Four times that result becomes a working address-like value. In order:

1. A word at offset `0x24` from that working value receives the working value itself.
2. A word at offset `0x14` receives the incoming address-like value shifted left by 1.

The same dependency result is masked to 30 bits and shifted right by 20, yielding a retained value from 0 through 1023. After intervening calls, this small value is itself used as a base:

1. Its offset-`0x24` word receives the small value.
2. Its offset-`0x14` word receives the same shifted incoming address-like value.

No address validation or special handling for small numeric bases is shown.

### Conditional working-value selection

A subsequent dependency produces a represented 64-bit result. The branch examines only its lowest 30 bits.

- If any tested bit is set, the working value becomes the fourth argument shifted left by 10.
- Otherwise, the earlier fourfold-scaled result remains selected.

Bits 30 and 31 of the lower half, and every bit of the upper half, do not affect this decision.

Before the next dependency invocation, the routine performs its first selector-directed byte write, described below. The upper 32-bit half of the 64-bit result is then supplied to a dependency. Later, the selected working value is shifted right logically by 5 and supplied alongside another dependency result.

### Selector-directed byte writes

A recurring operation reads an unsigned byte at offset 1 from a calculated base, adds `0x11` to the byte’s numeric value, and stores one byte at that numeric destination.

The destination therefore ranges from `0x11` through `0x110`, inclusive. No separate table base or pointer-sized selector is established.

The first selector base is the third argument multiplied by `0x200000`. The first stored byte is the low byte of the retained 0–1023 value. Three later occurrences using this base store zero, with dependency calls separating the occurrences.

Each occurrence rereads the selector. The later zero stores need not target the location used by the first write.

Other selector bases are derived from region contents, retained selector bytes, loaded bases, and shifted or masked dependency results. Stored data includes:

- Zero.
- The low byte of a retained word.
- The low byte after logically shifting a retained word right by 22.
- A dependency result shifted left by 2.
- A dependency result masked to 30 bits and shifted right by 20.
- Values derived from the incoming stack-associated state.

These destinations have no established ownership or application-level meaning.

### Third-argument-selected region

The routine copies the third argument into a local 32-bit stack slot. It also selects a region by retaining the argument’s lowest 11 bits and shifting left by 16.

The represented region reads occur in this order:

1. A 32-bit word at offset `0x08`.
2. A 32-bit word at offset `0x10`.
3. A 32-bit word at offset `0x00`.

The offset-zero value, multiplied by `0x400`, supplies a selector base. The offset-`0x08` value supplies a byte store and, after intervening calls, another store using that retained value shifted right by 22. The offset-`0x10` value is logically shifted right by 5 before additional scaling.

An additional direct byte write uses a small destination derived from a retained shifted value rather than the selector pattern. A nearby selector-directed write then uses another portion of that same retained value.

Only the accessed fields are established. The full region size, field meanings, and valid address range are unknown.

### Incoming stack values and the byte global

One incoming stack-associated value is retained before further calls. Later, the represented byte global at numeric address 1 is observed and retained as an unsigned value.

The routine stores the low byte of the stack-associated value shifted right by 27 at the retained global byte’s value plus `0x11`.

After intervening calls, the global byte at address 1 is explicitly read again. This new observation selects a destination receiving the low byte of the other incoming stack-associated value.

Subsequent dependency arguments and address calculations reuse the first retained observation. They do not implicitly use the second observation or a later current value of the global.

### Word-field relationships and loaded bases

The middle execution repeatedly accesses 32-bit fields at offsets `0x14`, `0x24`, and `0x74`.

Established relationships include:

- A retained selector byte is stored as a word at an address combining four times a dependency result with another calculated base.
- A word at four times that selector byte plus `0x14` receives the calculated base.
- Four times a dependency result frequently identifies a base whose offset-`0x14` word receives retained data.
- Sixteen times a dependency result frequently identifies a base whose offset-`0x14` word receives four times that same result.
- Some writes are followed by reads from a different calculated offset-`0x14` location; aliasing can affect the observed value.

In one ordered sequence, the routine clears the offset-`0x24` word of a base derived from a retained byte, then reads its offset-`0x74` word. The loaded value becomes another base. After intervening calls, that loaded base’s offset-`0x24` word is cleared, and its offset-`0x74` word is supplied to a dependency.

Later 64-bit represented results are divided into low and high 32-bit halves. Those halves independently supply arguments, store data, and address components. In one sequence, a low half is written at offset `0x74` from a small retained base and later at offset `0x74` from four times another dependency result.

These relationships do not establish linked-list, ownership, length, or allocation semantics.

### Exposed local storage and identified dependency

The address of the local slot initialized from the third argument is passed to unresolved dependencies more than once. One invocation also receives two zero arguments; another receives two equal calculated values.

The representation does not establish that either invocation treats the slot as read-only, avoids retaining its address, or preserves its contents. Its later contents must not be assumed to remain equal to the original third argument.

F-de87e5a99b91 is invoked once with three equal arguments. Their common value comes from a retained 30-bit-masked result:

- Shifting right by 26 yields a value from 0 through 15.
- The subsequent scaling yields eight times that value.

Thus each represented argument is a multiple of 8 from 0 through 120. No result from this invocation is explicitly consumed. Its other effects and termination behavior are unknown.

### Converted global value associated with `0x3c`

Later, the routine evaluates the global associated with numeric address `0x3c` and converts its value to unsigned 32 bits. The resulting **converted value** is retained.

A destination is calculated from an earlier retained word by logically shifting it right by 7, multiplying by 4, and adding `0x14`. The routine then:

1. Stores the retained converted value there using a 32-bit store.
2. Supplies that converted value to a dependency.
3. Performs further dependency invocations.
4. Stores the same retained converted value again at the same calculated destination.

The second store does not explicitly reevaluate the global. Changes made by intervening dependencies therefore do not replace the represented retained value.

Both destination stores are established as 32 bits. The underlying access width, layout, signedness, and overlap relationships of the global at `0x3c` remain `documented_only`. The missing declaration and overlapping-global warning preclude equating the unsigned conversion with a 32-bit source-memory read.

### Later extraction and constrained destination

Further phases perform offset-`0x14` word writes, retain words read from calculated fields, and pass shifted portions of those words to dependencies.

One retained word is progressively reduced to its highest byte. A later direct byte write uses the numeric destination `0x1c` plus that byte shifted right by 7:

- Highest byte below 128 selects `0x1c`.
- Highest byte at least 128 selects `0x1d`.

The stored byte is the low eight bits of a dependency result shifted left by 2. A selector-directed zero store immediately follows, before another dependency invocation. If these destinations alias, that ordering matters.

This two-address range follows from the represented arithmetic; it does not establish an intended two-element buffer.

### Final non-returning phase

Immediately before the loop, a dependency result is masked to 30 bits and shifted right by 25, yielding 0–31. A selector-directed zero store follows. Twice the retained 0–31 value is then supplied to a dependency, and another invocation supplies the initial loop-carried value.

Each loop iteration performs:

- An invocation receiving the loop-carried value and a retained unsigned value shifted right by 8.
- Four further invocations, the last supplying a result.
- A selector read followed by a zero-byte store.
- An invocation receiving that result shifted left by 2.
- Four further invocations, the last supplying the next retained result.
- Updates of the two loop-carried values using left shifts by 2 and 26.

The first iteration’s right-shifted argument is zero because its initial value is only 0–31. Later iterations use the newly shifted result and need not pass zero.

The loop’s selector base remains derived from a value retained before entry. The loop-carried updates do not explicitly replace that base. No loop exit is represented.

## Side effects

Established direct effects include byte and word stores, calculated-address reads, local stack initialization, and exposure of the local slot’s address.

Global observations include the represented byte at numeric address 1 and the value associated with `0x3c` converted to unsigned 32 bits. The latter global’s underlying access width is `documented_only`; only its converted value and the widths of its two destination stores are established.

No explicit allocation, release, reference-count update, or ownership transfer is shown. Dependencies may perform such operations; neither preservation nor release of storage may be assumed.

No explicit error result, diagnostic, rollback, success notification, or recovery protocol appears. Mutations already performed may remain observable if a later access faults or a dependency fails. Transactional behavior is not established.

## Dependencies

- **F-de87e5a99b91:** One represented invocation with three equal arguments, each a multiple of 8 in the range 0–120. No supplied contract establishes memory effects, ownership, result conventions, or return behavior.
- **Unidentified dependencies — `documented_only`:** Numerous calculated indirect invocations and one additional explicitly targeted invocation lack supplied opaque identities. Their identities and contracts remain unresolved; no identities are invented.

Most indirect targets use fixed arithmetic in the representation; the first depends on incoming continuation-related state. Proximity or similar target construction does not establish identical behavior.

An invocation displayed without arguments does not prove that the underlying machine operation observes no argument registers or stack state.

## Acceptance examples

These are conditional static examples, not executed tests. Calls must return and required accesses must be valid for the described effects to occur.

1. **Branch boundary.** A 64-bit result with lower half `0x40000000` leaves the earlier working value selected. Lower half `0x40000001` selects the fourth argument shifted left by 10. A nonzero upper half alone does not select replacement.

2. **Region selection.** Third arguments 1 and `0x801` both select region base `0x00010000`. Their complete executions need not match because other calculations use the original argument.

3. **Selector range.** Selector byte zero directs a byte store to `0x11`; selector byte `0xff` directs it to `0x110`.

4. **Selector rereading.** If a dependency changes a selector from 2 to 7, successive occurrences can write to `0x13` and `0x18`. A later zero write need not clear the earlier destination.

5. **Byte truncation.** A dependency result of `0x123`, shifted left by 2 and stored as a byte, writes `0x8c`.

6. **Identified invocation.** If bits 26–29 of the relevant retained masked result are all set, F-de87e5a99b91 receives 120 in each of its three represented argument positions.

7. **Converted global retention.** Suppose the evaluation associated with `0x3c` produces converted unsigned value `0x12345678`. Both described destination stores use that value, even if an intervening dependency changes the global. This example establishes two 32-bit destination stores, not the global’s underlying read width.

8. **Highest-byte boundary.** A retained word whose highest byte is `0x7f` selects `0x1c`; highest byte `0x80` selects `0x1d`.

9. **Loop transition.** The first iteration’s described right-shifted argument is zero. Under 32-bit bitvector arithmetic, a later retained result of 1 produces `0x00040000` after left shift by 26 followed by logical right shift by 8.

10. **Noncompletion.** Indefinitely returning dependencies and completing accesses in the final loop produce continued calls and writes, not normal success or return.

## Uncertainties

The following remain `documented_only`:

- Accuracy of recovered function boundaries, removed regions, and complete control flow.
- Actual calling convention and additional incoming-state requirements.
- Exact instruction-level overflow, address wrapping, alignment, endianness, and fault behavior.
- Whether low numeric addresses represent ordinary memory, mapped devices, or reconstruction artifacts.
- The declaration and underlying source-memory access width of the global associated with `0x3c`.
- Global overlap and alias relationships beyond explicitly represented accesses.
- Dependency identities and contracts not supplied by opaque mapping.
- Dependency preservation, mutation, retention, release, exception, and termination behavior.
- Whether represented 64-bit results are scalar values or paired machine results.
- Full extents and semantic meanings of apparent records.
- Atomicity, concurrency, and hardware-visible transaction behavior.

No validation, memory ownership rule, or error recovery may be inferred to fill these gaps.

## Evidence

This contract rests solely on static inspection of the supplied restricted representation.

Established evidence includes explicit byte and word access forms, masks and shifts, argument flow, retained-value relationships, displayed effect ordering, the lowest-30-bit branch, the mapped F-de87e5a99b91 invocation, and the unconditional final loop.

For the global associated with `0x3c`, the evidence establishes an unsigned 32-bit conversion, retention of that converted value, and two subsequent 32-bit stores. Its absent declaration does not establish the source-memory access width. The overlapping-global warning further limits layout claims.

No runtime tests, executable inspection, dependency implementation analysis, or implementation verification have been performed.
