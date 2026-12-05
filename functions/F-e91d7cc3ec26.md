<!-- Trusted provenance: F-e91d7cc3ec26; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e91d7cc3ec26

## Purpose

F-e91d7cc3ec26 performs a long, ordered sequence of indirect calls and address-derived memory accesses, followed by an unconditional repeating call-and-byte-write cycle.

The supplied representation establishes no application-level purpose. Initialization or state programming is a possible interpretation, not an acceptance requirement. Names attached to storage or call targets do not establish processor reset, supervisor invocation, or unused memory.

The supported contract comprises:

- Four explicit inputs, supplemented by execution-context inputs absent from the declared interface.
- Distinct 16-bit, 8-bit, and 32-bit accesses.
- Address calculations using input addresses, call results, secondary result channels, global reads, and memory contents.
- Captured values retained across calls, alongside separate fresh reads that must not be merged.
- No visible validation, recovery protocol, or normal return on the terminal path.

All behavioral claims below describe static evidence. Acceptance examples are conditional; no runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Representation | Direct use |
|---|---|---|
| First | 32-bit value | None visible. |
| Second | 32-bit value | None visible. |
| Third | Address of a signed 16-bit element, used in 32-bit address calculations | Supplies initial store addresses and call arguments. |
| Fourth | 16-bit pattern | Supplies several opening stores. |

Let **A** denote the third input’s numeric address and **D** the fourth input’s bit pattern. These are specification notation.

Scaling A denotes multiplication of its numeric address, not ordinary array indexing. For example, 128A does not mean 128 elements beyond A.

### Additional inputs

The visible body consumes:

- An incoming control-context value used to derive the first indirect target.
- An incoming 32-bit value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for early stores.
- Secondary call-result channels subsequently interpreted as addresses or integers.

The four explicit inputs therefore do not establish a complete callable ABI.

### Output, completion, and preconditions

No explicit return value is exposed. If execution reaches the terminal cycle and its calls and accesses continue completing normally, the function does not return.

Progress requires each reached call target, calling convention, address mapping, alignment, and access width to be supported. No visible check enforces these requirements. Null input is not rejected; numeric address zero is also reached independently of the input.

There is no visible success indicator, error result, exception translation, or rollback. A dependency may fail, transfer control elsewhere, or never return.

### Storage notation

The following labels identify observable storage roles without assigning semantic meaning:

| Label | Role |
|---|---|
| **G** | Opening global read three times before six halfword clears. |
| **H** | Global explicitly cleared five times before record-like processing. |
| **J** | Global cleared twice and subsequently read at three distinct points. |
| **K** | Global read directly as an address base at three distinct points. |
| **L** | Location at numeric address 68, explicitly read as a 32-bit value three times. |
| **M** | Global assigned an unsigned call result shifted right by eighteen. |

These labels do not establish disjoint storage. Reported global overlap prevents assuming that writes through other names or calculated addresses leave them unchanged.

## Behavior

### Widths and ordering

A byte store retains eight low bits; a halfword store retains sixteen. Word accesses have 32-bit width. Some call results are represented as 64-bit quantities, with low and high 32-bit portions used separately. Unsigned right shifts insert zeros.

Address calculations predominantly use 32-bit quantities. Where examples require overflow behavior, they explicitly assume wrapping modulo \(2^{32}\). That model does not establish portable semantics for every signed shift or multiplication in the representation.

Byte order, atomicity, and physical bus transactions are unknown. A halfword store is specified as a 16-bit access, not two ordered byte stores.

The sequencing below follows the supplied representation. It does not establish an otherwise unspecified evaluation order between multiple reads within one expression.

### Opening calls and halfword stores

Four indirect calls precede the first visible store. The first receives 2A and the incoming 32-bit context value shifted left by four. The second has no explicit arguments. The third receives 2A twice; the fourth has no explicit arguments.

After normal completion, eighteen halfword stores occur:

| Group | Ordered destinations | Stored patterns |
|---|---|---|
| Initial pair | 2A, A | D; narrowed context value shifted left by five |
| Next pair | 128A, 64A | D; same shifted context pattern |
| Three further pairs | 128A, 64A | D; low sixteen bits of A shifted left by seven |
| Final four pairs | 128A, 64A | Zero; same narrowed address-derived pattern |

Repeated writes are distinct events, including when destinations alias.

Next, **G is read three times before any of the following six stores**. Let the read results, in read order, be \(g_1,g_2,g_3\). The second read establishes an address retained for the second store; the third read supplies the first store’s address.

The six halfword zero stores target, in order:

| Store | Destination |
|---|---|
| 1 | \(64g_3\) |
| 2 | \(32g_2\) |
| 3 | \(1{,}048{,}576g_1\) |
| 4 | \(524{,}288g_1\) |
| 5 | \(1{,}048{,}576g_1\) |
| 6 | \(524{,}288g_1\) |

Only the final four stores demonstrably reuse the first captured value. There is no intervening visible dependency call among these three reads, but equality of their results is not an established requirement.

### Repeated global clears and call-derived halfword groups

H is explicitly cleared five times: three during the early call chains, once after the substantial call-derived halfword region, and once after the explicit zero-address region. Calls separate these events; they are not redundant under an unknown dependency contract.

Call chains include four zero arguments, paired zeros, a returned word forwarded both unchanged and shifted left by eight, and separately forwarded halves of paired-word results. No visible status test treats zero or another returned pattern as failure.

Six successive halfword groups use bases formed by shifting a returned high word left by sixteen. For a base **B**, define its masked-offset destination as:

\[
B + ((B \mathbin{\&} 0x00ffffff) \mathbin{\text{ unsigned-right-shift }} 14).
\]

Their distinctions are observable:

- **First group:** zero at 2B; zero at the masked-offset destination; narrowed 4B at 2B; narrowed 256B at B.
- **Second group:** zero at 2B; the preceding group’s retained pattern at the masked-offset destination; zero again at 2B; narrowed 256B at B.
- **Third group:** narrowed B at 2B; the preceding retained pattern at the masked-offset destination; intervening calls; a specially formed pattern at a returned offset plus 256B; narrowed 256B at 256B.
- **Fourth through sixth groups:** zero at 2B; the preceding retained pattern at the masked-offset destination; intervening calls; zero at a returned offset plus 256B; a newly narrowed shifted pattern at 256B. The fourth uses B shifted left by ten for that pattern; the fifth and sixth use B shifted left by eight.

The third group’s special pattern masks a word to thirty bits, shifts right by twenty, shifts left by fifteen, then narrows to sixteen bits. Only the selected word’s bit twenty can survive as bit fifteen.

Under wrapping 32-bit arithmetic, a base formed by a sixteen-bit left shift has sixteen zero low bits. Many of these stored patterns consequently become zero, and further scaling can wrap an address to zero. Neither observation permits eliminating accesses.

After the sixth group, the body derives a smaller base from its low 24 bits shifted right by eight. It writes a narrowed call result at twice that smaller base, then the retained pattern at the smaller base. It then performs two pairs through twice the larger base and the larger base, followed by four halfword zero stores alternating between its upper-word portion scaled by 8,388,608 and by 4,194,304.

### Explicit zero-address and secondary-result stores

A subsequent region explicitly zeroes the quantities forming its destinations. Its visible data flow produces twelve halfword zero stores at numeric address zero. There is no validity check or recovery branch.

After further calls, a returned pointer-like value receives a zero store at twice its numeric address, then at its own address.

Four later groups obtain pointer-like values through secondary result channels. The first three each perform four halfword zero stores, alternating between twice the pointer address and the pointer address. The fourth performs one such pair.

J is then assigned a value that is zero on the visible local data flow. This is its first clear; intervening dependencies may change it before later reads.

### Selector-driven and record-like accesses

The long following region interleaves calls with byte and word accesses.

A recurring selector operation reads an unsigned byte at a calculated location and writes at **the byte value plus seventeen**. Such destinations lie between numeric addresses 17 and 272. This does not mean seventeen bytes beyond the location holding the selector.

Payloads include narrowed call results, narrowed word reads, shifted retained words, and zero. Selectors are read again after calls; a later clear may target a different destination from an earlier write.

Word stores commonly target four times a returned quantity plus twenty. Other scaling factors include eight, sixteen, 512, and 4096. Visible access offsets include:

| Offset | Observed role |
|---|---|
| 0 | Word used in subsequent addressing |
| 1 | Selector byte or directly written byte |
| 4 | Word payload, sometimes narrowed |
| 12 | Interior address passed to dependencies |
| 17 | Direct byte destination |
| 20 | Word destination or word source |
| 28 | Direct byte destination in one group |
| 68 | Later calculated-address word source |

This is not an established structure definition. Addresses can alias after scaling.

Some direct byte stores occur at offsets seventeen and one, in that order. Another retained location receives eight and later five, with calls between them. An interior address at offset twelve is passed repeatedly to dependencies; no ownership transfer follows from that use.

### Direct global reads and retained values

The following accesses are distinct from unsigned-byte selector reads. Their read points and snapshot lifetimes are part of the contract.

**Earlier direct read of K.** During the selector-processing region, K is read directly and converted to an unsigned 32-bit address-bearing value. The body writes a zero byte at that value plus seventeen. The captured value also supplies later call arguments and, after calls, the address of a selector read at twice that captured value plus one.

The direct K-based destination is not constrained to 17–272 merely because surrounding operations use byte selectors.

**First later read of J.** After further calls and word stores, J is captured before another call chain. A later word store at four times a returned quantity plus twenty receives this captured value shifted left by five. Calls between capture and consumption do not cause J to be reread for that store.

**First two reads of L.** Later, a word at a retained base is read and shifted left by ten. A byte value eight is written at that base plus seventeen. L is then read as a 32-bit argument to a call receiving the shifted word in two other positions.

After intervening calls, the same base-plus-seventeen location receives five. A fresh 32-bit read of L supplies an argument to a different call, alongside a shifted call result. The two L values are not required to agree.

**Second clear and second later read of J.** Much later, J is cleared again. Calls follow, then a word zero store at four times a returned quantity plus twenty. Only after that store is J freshly read. Call activity after the clear means this captured value need not be zero.

That second snapshot supplies:

- The narrowed value for a subsequent direct K-based byte store.
- A call argument shifted left by two.
- A later unsigned-right-shifted-by-six call argument.
- A later byte value obtained by unsigned right shift by twenty-two.

**Second direct read of K.** Following the second J snapshot and another call chain, K is freshly read for the byte destination receiving the low eight bits of that J snapshot. This is not reuse of the earlier K capture.

**Third direct read of K.** After further calls, K is read again and captured separately. A byte store at this new value plus seventeen receives the second J snapshot shifted right by twenty-two and narrowed.

Additional calls follow. The same third K snapshot—not a fourth read—then supplies the address of a word read at 64 times its numeric value. Let that word be **X**. The body writes X to address \(4X+20\).

**Third later read of J.** After that word read and store, J is freshly read and scaled by 33,554,432. The resulting destination base is retained across another call chain. A word store at that retained base plus twenty receives X. Neither J’s earlier snapshots nor either clear substitutes for this read.

**Third read of L and separate calculated read.** After additional calls and selector-driven byte stores, a fresh 32-bit read of L supplies the value stored at eight times a returned word plus twenty.

The returned word is separately reduced by masking to thirty bits and shifting right by twenty. After another call chain, a word is read from that reduced value plus 68 and stored at four times a newer returned value plus twenty.

This calculated-address read is distinct from the three direct reads of L. Even when its calculated address happens to equal 68, it remains a later access whose value need not equal any earlier read.

### Final state changes and terminal cycle

A later unsigned call result shifted right by eighteen is assigned to M. Its range is 0–16,383; shifting that retained reduced quantity right by nineteen yields zero. No success or failure interpretation is visible.

More selector clears and word stores follow. Immediately before the terminal cycle, the body reads a selector byte from numeric address one and writes the low byte of a call-derived value shifted left by two at selector-plus-seventeen.

Each cycle then:

- Passes the current call-derived value and the retained selector shifted left by eighteen into a call chain.
- Freshly reads the byte at numeric address one.
- Writes a byte at that fresh selector plus seventeen.
- Executes another call chain to obtain the next iteration’s shifted call-derived value.

The first cycle’s byte payload is the pre-cycle retained value shifted right by twenty-two and narrowed. That retained payload source is then set to zero. Every later cycle therefore writes zero on the visible local data flow, while still obtaining its destination from a fresh selector read. No visible exit condition exists.

## Side effects

Established effects include ordered memory reads and writes, repeated writes to identical destinations, explicit global assignments, and indirect calls with unavailable effects.

A captured value remains the operand of its later specified use; this does not imply that its source global or pointed-to memory remains unchanged. Conversely, a fresh read must not be replaced by an earlier capture.

No allocation or release is visible in the body. Dependencies may allocate, release, mutate globals, alter mappings, or change pointed-to storage; their contracts establish none of these behaviors or their absence.

There is no visible synchronization, transaction, or recovery action. An access fault or nonreturning call can leave all preceding effects completed without later effects occurring.

## Dependencies

F-e91d7cc3ec26 is the only supplied opaque function identity. No opaque identities or contracts are provided for individual indirect targets; their identities are **documented_only**.

Visible dependency interfaces include zero through four explicit arguments, single-word results, paired-word results, and secondary result channels. Similar target calculations do not establish equivalent dependencies.

Calling conventions, preservation guarantees, ownership, failure behavior, and nonlocal control effects remain **documented_only**. No dependency may be assumed to preserve globals or release memory.

## Acceptance examples

These are conditional checks, not observed executions. All require preceding operations to complete normally.

1. **Opening order.** With separately mapped A, 2A, 64A, and 128A, the first store writes D at 2A, followed by the shifted context pattern at A. All eighteen stores remain observable.

2. **Narrowing.** A context pattern of 0x0801 shifted left by five and narrowed to sixteen bits produces 0x0020, not a saturated value.

3. **Three opening global reads.** If G’s successive reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one snapshot for all six does not satisfy the contract.

4. **Selector versus direct base.** A selector byte of 0xFE selects address 271. A direct K read yielding 0x1000 instead selects 0x1011 for its associated direct byte store, assuming that converted value and mapping are supported.

5. **Separate K snapshots.** If the second and third direct K reads yield different values, their byte stores use different bases. The later scaled word read uses the third captured base even if a dependency subsequently changes K.

6. **J snapshot lifetimes.** A change to J after its first later capture does not change the value used by the subsequent shifted-by-five store. A later fresh capture can differ and must supply its own byte values and call arguments.

7. **Delayed J-based destination.** Under wrapping 32-bit arithmetic, a third J snapshot of 3 forms base 100,663,296. The delayed word store targets 100,663,316, regardless of a subsequent change to J.

8. **Independent L reads.** If L’s three reads return distinct words, the first two feed their respective call sites and the third supplies the later word-store value. The subsequent calculated-address read remains separate.

9. **Aliasing and faults.** Coincident destinations do not remove writes. If address zero is inaccessible, the zero-address region has no visible recovery path; the environment’s particular fault response is unspecified.

10. **Terminal behavior.** If reached, the first cycle writes its narrowed shifted payload; later cycles write zero using fresh reads of address one. No normal exit is visible.

## Uncertainties

The following remain **documented_only**:

- Complete ABI, incoming context channels, and secondary result conventions.
- Architecture, endianness, alignment rules, and exact machine arithmetic.
- Original width and signedness of globals where only a converted use is established, particularly K.
- Storage overlap, memory mapping, device semantics, and access atomicity.
- Dependency identity, mutation, ownership, failure, and control-transfer behavior.
- Whether record-like accesses correspond to actual objects.
- Accuracy and completeness of the supplied recovered control flow.

Possible initialization followed by sustained operation is inferred intent only.

## Evidence

Established static evidence comprises explicit access widths, ordered assignments and calls, three opening reads of G, three direct reads of K, three later reads of J with distinct retained uses, three word reads of L, the separate calculated read at offset 68, and the unconditional terminal cycle.

The supplied material reports omitted unreachable regions and overlapping global symbols. These reports limit reconstruction confidence; they do not establish behavior for omitted regions or preservation of overlapping storage.

No runtime tests, executable inspection, dependency resolution, or independent instruction-level verification have been performed.
