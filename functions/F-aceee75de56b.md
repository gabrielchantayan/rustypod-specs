<!-- Trusted provenance: F-aceee75de56b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-aceee75de56b

## Purpose

F-aceee75de56b performs an ordered sequence of indirect calls, address-derived memory accesses, and global-state updates, followed by unconditional repetition.

The established behavior is low-level state mutation. Initialization, reset handling, device configuration, and protocol execution are possible interpretations, not established purposes.

This contract distinguishes:

- **Established static evidence:** represented access widths, calculations, call boundaries, retained values, and control flow.
- **Inferred intent:** interpretations that impose no additional requirements.
- **documented_only:** unresolved behavior that must not be replaced with assumptions.

Every behavioral requirement is conditional on execution reaching the operation and preceding dependencies returning normally. No runtime tests have been performed.

## Interface

### Apparent inputs

| Position | Represented width or form | Visible use |
|---|---|---|
| First | 32-bit untyped value | No explicit consumption in the visible body. |
| Second | 32-bit untyped value | No explicit consumption in the visible body. |
| Third | Pointer to signed 16-bit storage | Halfword destination; its numerical address also constructs addresses and values. |
| Fourth | 16-bit untyped value | Repeated halfword-store value during the initial phase. |

The third input has no established array, structure, or allocation interpretation. Multiplying its numerical address by 2, 64, or 128 is an address transformation, not a demonstrated offset within an object.

The apparent four-input interface is incomplete as a description of entry dependencies. Execution also consumes:

- Incoming machine state used to construct the first indirect-call target.
- An incoming 32-bit quantity shifted left by four.
- An incoming signed 16-bit quantity shifted left by five.
- Global storage and ordinary or secondary results of indirect calls.

The first two explicit inputs are unused in the visible representation. Their irrelevance to the actual calling convention is not established.

### Output, ownership, and continuation requirements

No explicit return value or normal return path is represented. Once final repetition is reached, execution does not return if calls and accesses continue normally.

No allocation, release, ownership transfer, or borrowed-lifetime guarantee is established. A returned address need not identify newly allocated memory. Dependencies must not be assumed to preserve globals, retain memory, or release memory.

Normal continuation requires each reached call target to be executable and each reached memory access to be permitted at its represented width. Address conversions and arithmetic also require a compatible machine interpretation.

A non-null third input is insufficient to ensure valid accesses: later phases construct address zero independently of that input.

## Behavior

### Widths, arithmetic, and aliasing

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words and numerical addresses, and 64-bit result containers whose low and high 32-bit portions are consumed separately.

Narrowing retains the low destination-width bits. Unsigned right shifts are logical. Signed shifts, signed overflow, pointer conversions, address wraparound, and alignment behavior remain **documented_only**.

Where explicitly stated below, **conditional 32-bit bit-vector interpretation** means arithmetic retains the low 32 bits and left shifts discard bits beyond that width. This interpretation supports conditional arithmetic consequences; it does not establish portable signed-arithmetic behavior.

A 64-bit result container does not establish whether a dependency returns a scalar, a register pair, or another machine-specific arrangement.

Derived destinations can coincide with one another, inputs, globals, or selector storage. A designated sequence of stores to one calculated destination is therefore not necessarily the complete write trace observed at that address.

### Initial calls and halfword stores

Four indirect calls precede the first explicit store:

- The first receives twice the numerical third-input address and the incoming 32-bit quantity shifted left by four.
- The third receives the doubled address in both represented argument positions.
- The second and fourth have no explicit arguments.

After those calls return, the function stores the fourth input as a halfword at twice the third-input address, then stores the incoming signed 16-bit quantity shifted left by five and narrowed to sixteen bits at the original address.

Eight alternating pairs of halfword stores follow. Each pair writes first at 128 times the third-input address, then at 64 times that address.

| Designated destination | Values across its eight designated stores |
|---|---|
| 128-times address | Fourth input four times, then zero four times. |
| 64-times address | Shifted incoming quantity once, then seven copies of the low sixteen bits of the third-input address shifted left by seven. |

These are ordered subsequences of the function’s accesses, not exclusive address-level traces. If destinations alias, writes from the other subsequence interleave. The two preceding stores can also reach the same storage.

Repeated stores remain separate operations even when their values and destinations coincide. There is no explicit read of the halfword initially addressed by the third input.

### Three-read global clearing phase

The **clearing-source global** is a represented 32-bit global read three times before the first clearing store:

| Read | Retained use |
|---|---|
| First | Four later destinations scaled by 1,048,576 and 524,288. |
| Second | Destination scaled by 32. |
| Third | Destination scaled by 64. |

Six halfword-zero stores then occur in this order:

1. At 64 times the third read.
2. At 32 times the second read.
3. At 1,048,576 times the first read.
4. At 524,288 times the first read.
5. Again at 1,048,576 times the first read.
6. Again at 524,288 times the first read.

No dependency call separates the three reads. They nevertheless remain distinct represented accesses; describing them as one cached read loses that distinction.

A separate **reset-associated global** is assigned zero afterward. Further zero assignments to that global divide subsequent call and halfword-store phases. They do not establish its value after intervening dependencies or potentially aliasing stores.

### Call-driven halfword phases

Subsequent call groups consume zeros, retained results, shifted results, and separately extracted halves of paired results. Call boundaries remain significant because no dependency is established as pure.

Repeated halfword groups construct bases from result portions shifted left by sixteen. Destinations include:

- Twice a constructed base.
- The base itself.
- The base plus a displacement derived from its low 24 bits shifted logically right by fourteen.
- 256 times the base.
- A call-produced displacement plus 256 times the base.

For an unrestricted 32-bit operand, masking to 24 bits and shifting right by fourteen yields an integer from zero through 1,023. **That generic bound is not the attainable set in these groups.**

Under the conditional 32-bit bit-vector interpretation, each relevant base has sixteen low zero bits. Its low 24 bits therefore contain only eight potentially nonzero bits, at positions sixteen through twenty-three. The resulting displacement is consequently **a multiple of four from zero through 1,020 inclusive**. Values 1,021 through 1,023, and nonmultiples of four, are not attainable from these constructed bases. The displacement is measured in bytes, not established halfword elements.

Stored halfwords include zeros, narrowed shifts, and retained values from earlier groups. Some destinations receive multiple stores before execution advances.

Under the same conditional interpretation, several narrowed shifts of these bases yield zero because the bases already have sixteen low zero bits. A separate masked calculation shifts selected upper bits left by fifteen before narrowing; that halfword can be 32,768 and is not uniformly zero.

A later base is formed by masking another base to 24 bits and shifting right by eight. Stores then use this reduced base, the original base, and destinations scaled from the original base’s upper sixteen bits.

A subsequent phase explicitly sets its relevant arithmetic quantities to zero and performs **twelve halfword-zero stores at address zero**. Those destinations are internally constructed, independent of input nullness.

After further calls, an ordinary-result address receives halfword zeros first at twice its numerical value, then at the address itself. Four later secondary-result address groups follow: the first three perform that ordered pair twice; the last performs it once.

### Byte-directed and word-state phase

The **auxiliary global** is explicitly assigned zero immediately before the long byte-directed phase. Its assigned expression is zero because its retained unsigned input was already set to zero.

This phase combines the following relationships:

| Access | Address or value relationship |
|---|---|
| Word-state store | Constructed or scaled base plus 20 bytes. |
| Selected byte store | Unsigned selector-byte value plus 17 bytes. |
| Selector-byte read | Constructed address plus 1 byte. |
| Direct companion-byte store | Derived base plus 1 byte. |
| Word-derived byte value | A loaded word, often at base plus 4 bytes, narrowed to eight bits. |

When an unsigned selector byte is the sole address contribution, the selected destination is between numerical addresses 17 and 272 inclusive. The selector is used numerically; it is not established as an entry in a pointer table.

The phase repeatedly stores a derived byte, crosses dependency boundaries, rereads selector storage, and stores zero or another derived byte. Fresh selector reads cannot be replaced with cached selectors.

Some operations store the same retained byte directly at a derived base plus 17 and then at that base plus 1. Another operation stores the low byte of a constructed address at that address plus 28.

Later accesses consume words at a constructed base and base plus 4, and pass base plus 12 to dependencies. These offsets establish access relationships only. They do not validate a structure layout, allocation extent, or ownership model.

### Ordered global reads and retained values

The following descriptive roles remain distinct unless actual storage overlap is established:

- **Reset-companion global:** read three times and consumed as a numerical base.
- **Shared argument/value global:** read twice for dependency arguments and later for a word-store value.
- **Auxiliary global:** explicitly cleared twice and read at three separate capture points.
- **Published-result global:** assigned a shifted unsigned call result.

The reset-companion global’s storage width is not independently resolved by the supplied declarations. Numerical use of its value does not establish that its storage is an eight-bit selector.

#### First reset-companion read

During the byte-directed phase, the reset-companion global is read and captured. A byte zero is stored at its captured numerical value plus 17.

That capture subsequently supplies dependency arguments. After further calls, a selector byte is freshly read at twice the captured value plus 1, and zero is stored at the selector plus 17.

The selector read is separate from the earlier global read. A dependency changing the global does not automatically refresh the retained base.

#### First auxiliary capture

After a word-state store, the auxiliary global is read and retained. Seven indirect calls intervene before a word store at four times a newly returned quantity plus 20.

The delayed store receives the retained auxiliary value shifted left by five. It does not reread the auxiliary global at the store.

#### First two shared argument/value reads

A derived word is loaded and shifted, and a direct byte destination receives **8**. The shared argument/value global is then read for the second argument of a dependency call.

After that call and four further calls, the same direct byte destination receives **5**. The shared argument/value global is read again for another dependency’s second argument.

These argument reads are independent. The second read and both direct byte writes remain part of the represented behavior even if their values or destinations appear redundant.

#### Second auxiliary clear and capture

After additional calls and byte-directed accesses, the auxiliary global is explicitly cleared again.

Five indirect calls follow. A word zero is stored at four times the latest returned quantity plus 20. **After that store**, the auxiliary global is read and captured anew.

Five more calls precede the second reset-companion read. That newly read base plus 17 receives the low eight bits of the retained auxiliary capture.

The same auxiliary capture supplies dependency arguments shifted left by two and logically right by six. Intervening dependencies do not replace this retained value with a fresh global read.

#### Third reset-companion read and third auxiliary read

Nine calls separate the preceding auxiliary low-byte store from the third reset-companion read. The third captured base plus 17 receives the low eight bits of the retained auxiliary value logically shifted right by 22.

Five further calls precede a word read at 64 times that captured reset-companion value. The loaded word is then stored at four times its own numerical value plus 20.

Only afterward is the auxiliary global read for the third time. Its newly read value is multiplied by 33,554,432 to capture another word-store base.

Five calls intervene before a word store at that captured base plus 20. Its value is the previously loaded word. Neither the reset-companion-derived read address nor the auxiliary-derived destination is refreshed from the globals after those calls.

#### Third shared argument/value read

Later, the shared argument/value global is read a third time. Its current word value is stored at eight times a call-produced quantity plus 20.

A subsequent operation loads a word at a reduced derived quantity plus 68 and stores it elsewhere. That dynamic load is not established as another read of the shared argument/value global, although particular addresses might coincide.

### Published result and final repetition

An unsigned 32-bit call result is logically shifted right by eighteen and assigned to the published-result global. The assigned value ranges from zero through 16,383. Its retained value also supplies later dependency arguments. No status-code meaning is established.

Later accesses include repeated selector-byte reads from address 1, selected byte-zero stores, and word-state stores using retained values, zeros, and scaled call results.

Immediately before final repetition, the function reads a selector byte from address 1 and stores the low byte of a call result shifted left by two at selector plus 17.

Every iteration contains, in order:

- Five indirect calls.
- A fresh selector-byte read from address 1.
- A byte store at selector plus 17.
- Five more indirect calls.
- Preparation of another call result shifted left by two for the next iteration’s arguments.

The first in-loop byte store receives the retained pre-loop shifted quantity logically shifted right by 22 and narrowed to eight bits. Before the next iteration, the retained store-value quantity is set to zero. All subsequent in-loop byte stores therefore contain zero in the visible data flow.

New call results continue to supply loop arguments; they do not replace that zeroed store-value quantity. Each iteration retains its fresh selector read and both five-call groups. No exit condition is represented.

## Side effects

Established effects are ordered byte, halfword, and word accesses; repeated stores; distinct global reads and writes; consumption of ordinary and secondary call results; and nontermination on the normally continuing final path.

Equal values do not make separate reads interchangeable. Conversely, a value captured before a call is not automatically refreshed when the dependency changes its original storage.

Global roles do not establish disjoint storage. Derived destinations can also alias globals, inputs, selector storage, or one another. Consequently:

- Explicit clears do not guarantee later global values.
- An address-level observer can see additional writes between designated stores.
- No phase implies exclusive ownership of its destinations.

No explicit validation, rollback, cleanup, cancellation, or recoverable error path is visible. Invalid accesses or dependency behavior may prevent continuation; fault and recovery mechanisms remain **documented_only**.

Thread safety, atomicity, device ordering, durability, and reentrancy are not established.

## Dependencies

F-aceee75de56b is the only function with an established opaque identity in the supplied mapping.

All visible calls are indirect. No dependency identities are supplied. This contract therefore assigns no invented dependency IDs and does not equate targets merely because their address calculations look similar.

For every unresolved dependency, identity, complete signature, global effects, machine-state preservation, memory ownership, error reporting, and normal-return behavior remain **documented_only**.

Represented call order, argument positions, and later consumption of results are static evidence. A call without explicit arguments may still consume machine state not represented as arguments.

## Acceptance examples

These are conditional consequences of static evidence, not executed tests. Arithmetic examples require the stated width interpretation and permitted accesses.

1. **Initial order.** If the first four calls return, the halfword store at the doubled third-input address precedes the store at the original address, including when those addresses coincide.

2. **Designated stores and aliasing.** The eight designated stores at the 128-times destination form an ordered subsequence: four fourth-input stores, then four zeros. They need not be the complete trace at that address. If the third-input numerical address is zero, the original, doubled, 64-times, and 128-times destinations coincide. The initial fourth-input and shifted-input stores, followed by interleaved 64-times stores, must also remain observable if address-zero accesses continue normally.

3. **Constrained displacement.** Under 32-bit bit-vector interpretation, a constructed base of 65,536 produces displacement 4. A base of 16,711,680 produces displacement 1,020. No such shifted-base group produces displacement 1,023, although the unrestricted masked expression can do so.

4. **Three clearing-source values.** If the three reads yield 1, 2, and 3, the six clearing destinations are 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288, in that order.

5. **Narrowing.** A third-input numerical address of 512, shifted left seven and narrowed to sixteen bits, supplies zero to its designated halfword stores.

6. **Internal zero destination.** If address zero is inaccessible, reaching the twelve-store zero-address phase need not allow continuation. Skipping those stores is unsupported.

7. **Selector refresh.** If a selector reread yields 9 instead of an earlier 3, its selected destination is 26 rather than 20. Caching the earlier selector would change behavior.

8. **First auxiliary capture.** If the first auxiliary capture is 3 and a dependency later changes the global to 9, the delayed shifted-value word store still receives 96.

9. **Second auxiliary capture.** If the later capture is 64, it supplies byte value 64, left-shifted argument 256, and right-shifted argument 1. The earlier explicit clear does not substitute for this read.

10. **Independent global reads.** Reset-companion reads of 3 and 9 produce respective byte destinations 20 and 26; the third capture also supplies word-read address 576. Shared argument/value reads of 10, 20, and 30 supply two arguments of 10 and 20, then a word-store value of 30. The direct byte writes remain 8 and then 5.

11. **Final repetition.** If all operations continue normally, execution never returns. After the first iteration, the designated in-loop byte stores contain zero, while fresh selector reads and both call groups continue.

## Uncertainties

- **documented_only — Entry interface:** additional incoming machine state prevents confirmation of a complete four-input calling contract.
- **documented_only — Arithmetic:** signed shifts, overflow, pointer conversions, and machine address wrap require further evidence. Constrained displacement conclusions are conditional on 32-bit bit-vector interpretation.
- **documented_only — Storage layout:** some global widths and overlap relationships remain unresolved, especially reset-companion storage width.
- **documented_only — Memory model:** mapped ranges, allocation extents, endianness, alignment, and address-zero behavior are unavailable.
- **documented_only — Dependencies and errors:** callee semantics, ownership effects, faults, and recovery behavior are unknown.
- **documented_only — Removed regions:** warnings identify omitted unreachable regions whose behavior is unavailable.
- **Inferred intent only:** repeated narrow stores may suggest setup or protocol activity, but neither interpretation is established.

## Evidence

This contract is based on the supplied static representation of F-aceee75de56b. The prior draft and reviewer feedback are not independent evidence.

The represented operations establish access widths, initial alternating store order, three clearing-source reads, two auxiliary clears and three auxiliary captures, three reset-companion reads, three shared argument/value reads, retained-value uses across calls, and unconditional final repetition.

The sixteen-bit left-shift construction of the relevant bases establishes the conditional displacement restriction: only multiples of four from zero through 1,020. The initial address transformations establish possible aliasing, including complete coincidence when the third-input numerical address is zero.

Warnings about overlapping globals and removed regions limit conclusions about storage separation and completeness.

No dependency inspection, runtime execution, or runtime tests have been performed. Acceptance examples are conditional static requirements, not observed outcomes.
