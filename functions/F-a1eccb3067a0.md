<!-- Trusted provenance: F-a1eccb3067a0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a1eccb3067a0

## Purpose

F-a1eccb3067a0 performs an ordered sequence of indirect dependency calls and memory updates, followed by an unconditional repeating call-and-write cycle. The supplied representation contains no normal return path.

The behavior is not a conventional transformation of four arguments into a result. Explicit memory effects include 8-bit, 16-bit, and 32-bit accesses at argument-derived, dependency-derived, global-derived, and absolute low addresses.

Initialization or device-control intent is **inferred**, not established. No particular device, protocol, or successfully initialized state is identifiable.

This contract distinguishes:

- **Established static evidence:** represented calls, memory accesses, retained values, and sequencing.
- **Conditional arithmetic consequences:** results under the 32-bit machine-arithmetic interpretation below.
- **documented_only:** unresolved behavior that cannot support an executable acceptance requirement.

No runtime tests have been performed.

## Interface

### Declared arguments

| Position | Visible width or form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body use |
| Second | 32-bit opaque value | No explicit body use |
| Third | Address of 16-bit storage | Dereferenced and used numerically in shifts and multiplication |
| Fourth | 16-bit value | Repeatedly stored at argument-derived addresses |

The third argument is not established to designate an array. Doubling its numeric address forms a scaled absolute address, not the address of the next 16-bit element.

The first two arguments’ lack of explicit use does not establish their irrelevance to the actual calling convention. Dependency interfaces and ambient machine inputs are incomplete.

### Ambient inputs and global labels

Execution also consumes an incoming continuation-related machine value, an ambient byte, an ambient 32-bit value, dependency results, secondary dependency outputs, and memory contents.

Neutral labels distinguish global access histories without assigning application meaning:

| Label | Explicit role |
|---|---|
| Address global | Evaluated three times before six address-derived clearing stores |
| Clearing global | Explicitly assigned zero five times |
| Second global | Cleared twice, with retained snapshots and a later independent read |
| Selector global | Evaluated three times for destinations and retained address calculations |
| Shift-result global | Assigned an unsigned dependency result shifted right by eighteen |

These labels do not establish disjoint storage. Global overlap, layouts, and incompletely represented storage widths remain **documented_only**.

### Outputs, ownership, and preconditions

There is no declared result, status code, or finite completion criterion. The body contains no explicit success notification; notifications from dependencies are not excluded.

Progress requires executable indirect targets and supported accesses at every calculated address and width. No visible validation enforces those requirements.

No allocation, release, ownership transfer, or lifetime guarantee is established. Passing an address to a dependency establishes neither ownership transfer nor preservation. Dependencies are not assumed to preserve globals, retain memory, or release memory.

## Behavior

### Arithmetic and access model

Address calculations and most scalar operations are represented at 32 bits. Halfword and byte stores retain the low 16 and low 8 bits respectively. Some dependency results are represented at 64 bits and separated into low and high 32-bit halves.

Conditional examples use modulo-\(2^{32}\) address arithmetic. Left shifts and multiplication retain the low 32 bits. This interpretation does not establish portable signed-overflow behavior.

Explicitly unsigned right shifts are logical. High-word extraction retains bits 32–63 of a represented 64-bit result.

Offsets are measured in bytes. Endianness, alignment requirements, access atomicity, volatility, and memory-mapped effects remain **documented_only**. Distinct calculated addresses may alias; repeated equal-address accesses remain separate represented events.

### Early dependency interactions

The first indirect target depends on incoming machine state. Subsequent targets largely use fixed target-relative calculations.

Recurring dependency groups obtain a 32-bit result and pass that result shifted left by two to a later call. Intervening calls without explicit arguments or consumed results remain observable; they are not established to be effect-free.

Two early groups each write the ambient byte at an address formed by shifting a dependency result left by three. Each write precedes a call receiving two copies of that result shifted left by fourteen.

Before the argument-derived stores, further calls receive twice the third argument’s numeric address and the ambient 32-bit value shifted left by four. A later call receives two copies of twice the argument address.

These are unchecked absolute-address calculations, not established buffer indexing.

### Argument-derived halfword stores

Let \(P\) denote the third argument’s numeric address and \(V\) the fourth argument. The 16-bit store sequence is:

| Destination sequence | Values | Repetition |
|---|---|---|
| \(2P\), then \(P\) | \(V\), then low 16 bits of \(P \times 2^{15}\) | Once |
| \(128P\), then \(64P\) | \(V\), then the preceding fifteen-bit-shift-derived value | Once |
| \(128P\), then \(64P\) | \(V\), then low 16 bits of \(P \times 2^7\) | Three times |
| \(128P\), then \(64P\) | Zero, then the seven-bit-shift-derived value | Four times |

Thus \(128P\) receives \(V\) four times, followed by zero four times. Repetitions are not replaceable by their final stored values, including when destinations coincide.

### Address-global evaluations

The address global is evaluated three times before the first of six 16-bit zero stores:

1. The first observed value is retained for the final four stores.
2. The second observed value determines the second store’s destination.
3. The third observed value determines the first store’s destination.

The stores target, in order:

| Store | Destination |
|---|---|
| First | Third observed value multiplied by 64 |
| Second | Second observed value multiplied by 32 |
| Third | First observed value multiplied by 1,048,576 |
| Fourth | First observed value multiplied by 524,288 |
| Fifth | Same calculation as the third |
| Sixth | Same calculation as the fourth |

No dependency call intervenes between those three global evaluations. Equal observations are nevertheless not guaranteed: volatility and concurrent modification are unresolved. One cached evaluation is not equivalent to the three represented evaluations.

### Complete clearing-global write history

The body explicitly assigns the clearing global zero **five times**, in the following order and at distinct boundaries:

| Assignment | Position |
|---|---|
| First | Immediately after the six address-global-derived halfword-zero stores |
| Second | After the initial dependency group using four zero arguments, intervening calls, and a later call using two retained zeros |
| Third | After the next dependency sequence that passes zeros and returned values, including shifted and duplicated returned values; before the main 64-bit-result-derived halfword-update sequence |
| Fourth | After that halfword-update sequence’s final four scaled-address zero stores; before the dependency sequence establishing the explicitly zero-derived addresses |
| Fifth | Immediately after the twelve zero-address halfword stores; before the dependency chain producing the address for the next halfword-zero pair |

The fifth assignment has no intervening dependency call between it and the twelfth zero-address halfword store. It precedes the next call with four explicit zero arguments.

These are five separate writes, not one persistent cleared state. Intervening dependencies may change the clearing global. Its assignment width is not independently established by the supplied global declaration information and remains **documented_only**.

The history counts explicit assignments to this global label. It does not exclude additional changes through dependencies or aliasing direct stores.

### Dependency-derived halfword updates

The middle portion repeatedly splits represented 64-bit dependency results. High-word-derived values, often shifted left by sixteen, form later addresses and arguments.

Interleaved 16-bit destinations include:

- Twice a derived address.
- The derived address itself.
- That address plus its low 24 bits shifted right by fourteen.
- That address multiplied by 256.
- A returned displacement plus the 256-times address.

Under the stated arithmetic interpretation, shifting an address-forming value left by sixteen clears its low sixteen bits. Narrowing that address, or a further left-shifted form, therefore yields zero. This does not remove the corresponding access.

One displacement-addressed store constructs its value by retaining thirty bits, shifting right by twenty, shifting left by fifteen, and narrowing to sixteen bits. Only one bit survives: the value is zero or `0x8000`.

Later stores include repeated updates at derived addresses, updates using a low-24-bit-derived address, and two repetitions of a scaled-address zero-store pair. The fourth clearing-global assignment follows those final four scaled-address stores.

### Explicit zero-derived stores and following boundary

A subsequent sequence explicitly establishes zero-valued retained address-forming values. After intervening dependency calls, twelve 16-bit stores each write zero to calculated address zero under the stated arithmetic interpretation.

These are twelve separate accesses. Writable address zero is not established. There is no represented null-address rejection or clean error return.

**Immediately after the twelfth store, the clearing global is assigned zero for the fifth time.** Only then does the next dependency chain begin. Consequently:

- Failure before completion of the twelve stores does not establish that the fifth clearing assignment occurred.
- Successful completion of the stores does not permit omission of that assignment.
- A dependency mutation since the fourth clearing is overwritten at this boundary, assuming the assignment itself completes.
- The next dependencies are not assumed to preserve the newly written zero.

The following chain produces an address used for zero stores first at twice that address, then at the address itself. Four later secondary address-like outputs supply additional pairs: the first three each receive two repetitions; the fourth receives one pair.

The second global is then assigned zero, before the long byte-update phase.

### Long byte-update and word-update phase

This phase interleaves dependencies with word stores at scaled destinations plus `0x14`, unsigned byte reads, byte writes, and word loads whose low bytes are stored elsewhere.

For a byte-mediated destination, the address is the unsigned byte actually read plus `0x11`. Its range is `0x11` through `0x110`. That range does not automatically apply to destinations derived directly from a global or a word load.

Visible layouts include word loads at a calculated base and base plus four. Some dependency arguments point twelve bytes beyond a word-oriented base. These observations do not establish a complete object layout.

A recurring update loads a word from a base plus four, reads a destination-selecting byte from a differently scaled address, and stores the word’s low byte at the selected address plus `0x11`. Represented rereads remain fresh observations. Where the two source reads belong to one compound update, both precede its store; their relative evaluation order is not independently established unless one was explicitly retained earlier.

Word-store destinations use scales including four, eight, sixteen, 512, and 4096, with offset `0x14`. They must not be collapsed into one inferred structure.

### Selector-global history

The selector global has three explicit evaluations:

1. During the long byte-update sequence, it is converted to an unsigned 32-bit retained snapshot. A zero byte is stored at that snapshot plus `0x11`. Later calls and a byte read at twice that snapshot plus one use the retained value, not a fresh global evaluation.
2. After the second global’s later clearing and a dependency chain, the selector is evaluated again for a destination plus `0x11`. The stored byte is the low byte of the newer second-global snapshot.
3. After further dependencies, a new unsigned selector snapshot is retained. A byte containing bits 22–29 of that same second-global snapshot is stored at this selector snapshot plus `0x11`. Additional calls precede a word load from 64 times this retained selector value.

The three evaluations are not interchangeable. The selector global’s original storage width and full range remain **documented_only**.

### Second-global history

The complete explicit history of the second global is:

- It is assigned zero before the long byte-update phase.
- Much later, after a derived word store, it is read into a retained snapshot.
- Dependencies intervene before that snapshot shifted left by five is stored as a word at a dependency-derived four-times destination plus `0x14`.
- Much later, it is assigned zero again.
- A dependency chain and another word-zero store precede a newer retained snapshot.
- Further calls precede byte stores containing that newer snapshot’s low byte and bits 22–29, using the second and third selector evaluations respectively.
- After additional calls, a word is loaded from 64 times the latest retained selector snapshot. That word is stored at four times its own value plus `0x14`.
- The second global is independently reread. This fresh value multiplied by 33,554,432 forms a retained destination displacement.
- After another dependency chain, the previously loaded word is stored at that displacement plus `0x14`.

Neither clearing proves a later observed value is zero. Retained snapshots remain distinct from the final fresh read.

### Absolute and displaced word reads

Three separate word reads occur at absolute `0x44`:

1. A dependency-derived word is loaded and shifted left by ten. A byte containing eight is then stored at the same base plus `0x11`. The first absolute `0x44` word supplies a subsequent dependency argument.
2. After intervening dependencies, five is stored at that base plus `0x11`. A fresh absolute `0x44` word supplies another call.
3. Much later, a third absolute `0x44` word is stored at eight times a dependency result plus `0x14`.

A displacement is then formed from that result by retaining thirty bits and shifting right by twenty. After another dependency chain, a fresh word is read at that displacement plus `0x44` and stored at four times another result plus `0x14`.

The displacement ranges from zero through 1023; the displaced source address therefore ranges from `0x44` through `0x443`. Alignment remains unresolved. Zero displacement does not authorize reuse of an earlier read.

### Remaining finite effects

Other direct effects include byte-store pairs at a derived base plus `0x11`, then plus one, and a later byte store at a calculated base plus `0x1c`.

The shift-result global receives an unsigned 32-bit dependency result shifted right by eighteen, giving a retained value from zero through 16,383. Later calls consume that value. No processor-mode semantics are established.

Before the terminal cycle, separate groups repeatedly read an unsigned byte from absolute address one, with dependencies between observations.

### Terminal repeating cycle

A dependency result shifted left by two establishes a retained 32-bit call value. An unsigned byte is read from absolute address one; the call value’s low byte is written at that byte plus `0x11`.

Each unconditional repetition then:

- Begins with dependency interactions receiving the retained call value and the previously observed byte shifted left by eighteen.
- Performs a fresh unsigned byte read from absolute address one and a byte store at the newly selected destination.
- Passes another dependency result shifted left by two onward.
- Establishes the next repetition’s retained call value from a later result shifted left by two.

The first in-cycle store writes bits 22–29 of the value retained before the cycle. Its extraction source is explicitly replaced with zero at the end of the first repetition and remains zero thereafter. Subsequent cycle stores therefore write zero under the represented retained-value relationships.

If all dependencies return and accesses succeed indefinitely, the cycle does not return.

## Side effects

Observable effects include represented dependency calls, repeated reads, and ordered writes. Effects extend beyond memory reachable through the declared arguments.

A retained snapshot does not promise that its source remains unchanged. An explicit fresh read cannot be replaced by an earlier snapshot. In particular, the five clearing-global assignments remain distinct writes despite their equal values.

No rollback, transaction, synchronization, reentrancy, or thread-safety guarantee is established. Earlier effects are not explicitly undone following later failure.

Traps, exceptions, nonlocal transfers, dependency nonreturn, and external interruption remain **documented_only**. No clean error result or recovery path is represented.

## Dependencies

**F-opaque-01** denotes the unresolved indirect-dependency set for documentation only. It does not assert a shared target or signature across call sites.

Visible interactions include:

- Zero through four explicit arguments.
- Ignored results and consumed 32-bit results.
- Represented 64-bit results split into two 32-bit halves.
- Secondary address-like outputs.
- Zero, duplicated, shifted, retained, and calculated-address arguments.
- An initial target derived from incoming machine state.

Individual identities, ABI details, preservation rules, memory effects, ownership effects, notifications, failure delivery, and return behavior remain **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Argument parity.** For odd \(P\), the fifteen-bit-shift-derived halfword is `0x8000`; for even \(P\), it is zero. The store at \(P\) occurs in either case.

2. **Repeated writes.** With writable, distinct argument-derived destinations, \(128P\) receives \(V\) four times and then zero four times. Final contents alone do not establish conformity.

3. **Three address-global evaluations.** Observations of one, two, and three produce first destinations 192 and 64. The remaining four alternate between 1,048,576 and 524,288.

4. **Fifth clearing boundary.** Suppose a dependency changes the clearing global to nine after its fourth explicit clearing. If execution completes all twelve zero-address halfword stores, the next explicit global assignment writes zero before the next dependency call. Omitting it because an earlier clearing occurred is incorrect.

5. **Failure before the fifth clearing.** If the first zero-address store traps, the represented order does not establish completion of the remaining eleven stores or the fifth clearing-global assignment. No clean error return is promised.

6. **Retained second-global value.** If the first retained snapshot is three, its later shifted word store writes 96 even if a dependency meanwhile changes the global.

7. **Snapshot versus fresh read.** A newer second-global snapshot of `0x00400007` supplies byte values seven and one. A later independent read of three selects word destination `0x06000014`, not a destination based on that snapshot.

8. **Fresh selector evaluations.** Second and third selector observations of three and seven select byte destinations `0x14` and `0x18`. Specified later calculations use the third retained observation.

9. **Fresh word reads.** Distinct values observed by the three absolute `0x44` reads feed their respective calls or store. A subsequent displaced read remains fresh even at zero displacement.

10. **Terminal values.** A pre-cycle retained value of `0x00c00000` produces three for the first in-cycle write; later cycle writes produce zero. Byte observations of three and seven select destinations `0x14` and `0x18`.

11. **Conditional nonreturn.** Indefinitely returning dependencies and successful accesses do not produce normal completion after entry to the terminal cycle.

## Uncertainties

The following remain **documented_only**:

- Application intent and global meanings.
- Dependency targets, signatures, and ambient calling convention.
- Incompletely represented global widths, including the clearing and selector globals.
- Global overlap, volatility, concurrent mutation, and hardware semantics.
- Memory map, endianness, alignment, permissions, and atomicity.
- Fidelity of represented retained values, secondary outputs, and control flow.
- Failure delivery, notifications, resource lifetimes, and ownership effects.
- Safe repeated invocation, reentrancy, and concurrency behavior.

These uncertainties prevent an argument-only executable conformance oracle. They do not justify removing repeated writes, caching explicit rereads, assuming cleared globals stay zero, adding validation, or inventing normal completion.

## Evidence

This contract is based on static inspection of the supplied function representation. Prior prose and reviewer feedback are not independent behavioral authority.

The body explicitly represents five clearing-global zero assignments. The fifth is immediately after the twelve zero-address halfword stores and before the dependency chain producing the next address for a halfword-zero pair. This supports both the complete five-write history and the acceptance boundary distinguishing failure during those stores from reaching the fifth assignment.

The representation also supports the three address-global evaluations, three selector-global evaluations, distinct retained and fresh second-global reads, separate absolute and displaced word reads, explicit access widths, and unconditional terminal cycle.

Supplied warnings about removed regions and overlapping symbols are untrusted metadata. They do not establish omitted behavior or exact aliasing.

No dependency implementations, caller contracts, memory-map definitions, runtime traces, or executable observations were supplied. No runtime tests have been performed.
