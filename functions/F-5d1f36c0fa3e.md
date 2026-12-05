<!-- Trusted provenance: F-5d1f36c0fa3e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5d1f36c0fa3e

## Purpose

F-5d1f36c0fa3e executes an ordered prefix of indirect calls and memory accesses, then enters an unconditional repeating sequence. The supplied representation contains no normal return.

**Established static evidence:** observable operations include 8-, 16-, and 32-bit accesses, numerical address calculations, repeated shared-state clears, consumption of dependency results, and an infinite loop containing further calls and byte writes.

**Inferred intent:** initialization or device-control activity is plausible, but not established. No device, protocol, application object, success condition, or useful completion state is identified.

This is a contract for the behavior visible in the supplied representation, not a verified executable calling convention. Explicit arguments alone do not determine execution: implicit entry state, shared storage, dependency results, and incompletely described call-produced state also participate.

## Interface

### Explicit inputs

| Input | Displayed width | Established use |
|---|---|---|
| First argument | 32 bits | No explicit use is visible. |
| Second argument | 32 bits | No explicit use is visible. |
| Third argument | Pointer to a signed 16-bit quantity | Supplies a write address and a numerical operand for further addresses. No initial read through it is shown. |
| Fourth argument | 16 bits | Supplies repeated halfword payloads. |

In this contract, **P** denotes the third argument’s numerical address and **V** the fourth argument’s 16-bit pattern. These are descriptive notation.

No extent, ownership token, timeout, cancellation input, or error-output parameter is displayed.

### Implicit inputs and shared state

Execution additionally depends on:

- Entry state determining the first indirect-call target.
- An implicit integer shifted left four bits for the first call.
- An implicit signed 16-bit quantity shifted left five bits for early writes.
- An early shared integer read three separate times.
- Dependency results represented as 32-bit quantities or as 64-bit quantities with separately consumed lower and upper 32-bit halves.
- Additional call-produced state used as pointers or integers despite incomplete displayed result signatures.
- Shared symbols `_Reset`, `_NotUsed`, `Reset_1`, and `_SupervisorCall`.
- Three separate direct 32-bit reads at numerical address 0x44, plus a later read at a calculated address having displacement 0x44.

The shared-symbol names identify storage, not established domain roles. Their exact declared widths and overlap relationships remain **documented_only** where the representation does not resolve them.

### Output, errors, and preconditions

No return value or normal-return path is visible. If every prefix operation completes, execution enters the terminal loop.

There is no explicit success result, error result, validation path, rollback, or recovery handler. A non-returning dependency or an invalid access can prevent subsequent operations. The representation does not establish the resulting fault mechanism.

Continuing execution requires every reached call target and memory access to be supported by the environment. Validity of P alone is insufficient: scaled addresses, low numerical addresses, shared storage, and dependency-derived addresses must also be usable.

No allocation, release, or ownership transfer is explicitly shown. Dependency ownership and lifetime effects are unknown; neither preservation nor release may be assumed.

## Behavior

### Widths and address interpretation

Address relationships below describe the displayed 32-bit arithmetic dataflow, subject to unresolved target semantics.

- A halfword write transfers 16 bits; a byte write transfers eight; a word access transfers 32.
- Numerical multiplication of P by two does not mean advancing to the next halfword.
- Displacements such as 0x11, 0x14, and twelve are byte displacements.
- Narrowing retains the low destination-width pattern under the displayed machine-level interpretation.
- Unsigned right shifts introduce zeros.
- Several left shifts and multiplications have signed operands. Their overflow and negative-input behavior cannot be established through portable-language rules.

Examples assuming 32-bit bit-vector arithmetic are explicitly conditional. They do not establish address validity, alignment tolerance, or fault behavior.

Endianness is unresolved. Taking the low eight bits of a word read is a numerical narrowing operation, not necessarily a read of the byte at the word’s lowest address.

### Opening calls and eighteen halfword writes

Four indirect calls precede the first explicit store:

1. A call receiving twice P and the implicit integer shifted left four.
2. A call with no displayed arguments.
3. A call receiving twice P in both displayed positions.
4. Another call with no displayed arguments.

The first target depends on implicit entry state. Later targets are calculated in the representation. No callee behavior is supplied.

After these calls return, the following halfword trace occurs without intervening displayed calls:

| Store positions | Numerical destinations, in order | Payloads |
|---|---|---|
| 1–2 | 2P, P | V; narrowed implicit signed quantity shifted left five |
| 3–4 | 128P, 64P | V; the same narrowed shifted implicit quantity |
| 5–10 | 128P, 64P, repeated three times | V; low 16 bits of P shifted left seven |
| 11–18 | 128P, 64P, repeated four times | Zero; low 16 bits of P shifted left seven |

Repeated writes are separate operations, even when destinations coincide. No null, bounds, alignment, or multiplied-address check is visible.

### Three early shared-integer reads

The early shared integer is read **three times**, in this order:

| Read | Captured value’s use |
|---|---|
| First | Supplies all four later destinations using scale factors 1,048,576 and 524,288 |
| Second | Supplies the destination using scale factor 32 |
| Third | Supplies the destination using scale factor 64 |

All three reads precede the first of the following six halfword writes. All six payloads are zero.

| Write order | Destination |
|---|---|
| 1 | 64 times the third captured value |
| 2 | 32 times the second captured value |
| 3 | 1,048,576 times the first captured value |
| 4 | 524,288 times the first captured value |
| 5 | Same formula and capture as write 3 |
| 6 | Same formula and capture as write 4 |

No displayed call intervenes in this read/write group. Nevertheless, the reads are not one capture: equality requires an additional environmental assumption, such as stable ordinary storage with no concurrent or read-sensitive changes.

### Five explicit `_Reset` clears

Exactly five explicit clears of `_Reset` are visible:

| Clear | Position in the operation sequence |
|---|---|
| First | Immediately after the six early shared-integer-derived writes |
| Second | After the following four calls: an all-zero four-argument call, a no-argument call, a two-zero-argument call, and a no-argument call |
| Third | After eight further calls involving zeros, a result shifted left eight alongside its unshifted form, and forwarded results; before the long call-derived halfword region |
| Fourth | After that region’s concluding halfword writes, including alternating zero writes at scale factors 8,388,608 and 4,194,304 of a retained unsigned quantity |
| Fifth | After the subsequent zero-derived halfword region, before calls producing an explicit pointer result |

Each clear establishes zero at that store event only. Intervening dependencies and potentially aliasing accesses may change the storage. The representation does not establish five successful resets of a subsystem, nor a persistent zero invariant.

### Call-derived halfword region

The middle prefix interleaves calls with halfword writes. Dependency-result halves and shifted forms participate in argument and address calculations, including shifts by 2, 8, 16, 18, 19, 21, 25, and 28 bits.

Several address bases are formed by shifting a 32-bit result left sixteen. For such a base **B**, recurring destinations include:

- 2B.
- B plus the low twenty-four bits of B shifted right fourteen.
- B itself.
- 256B.
- 256B plus a separately returned dependency value.

Payloads include zero, narrowed shifted bases, patterns retained from preceding groups, and a narrowed field obtained by masking to thirty bits, shifting right twenty, then shifting left fifteen.

Calls sometimes occur between preparation of an address or payload and its use. Captured values remain inputs to later operations; shared memory must not be presumed unchanged across those calls.

Under conditional 32-bit bit-vector semantics, shifting left sixteen makes the low sixteen bits zero. Several later narrowed payloads consequently become zero. That arithmetic observation does not validate their destinations.

The region concludes with additional halfword writes through masked or shifted forms of a retained base, repeated writes at that base and twice it, and the high-scale zero writes preceding the fourth `_Reset` clear.

### Zero-derived and output-derived halfword accesses

After the fourth clear, working quantities explicitly set to zero feed later calculations across intervening calls. On the displayed dataflow, twelve consecutive halfword writes have numerical destination zero and payload zero. The fifth `_Reset` clear follows.

The next call sequence produces an explicit pointer result, followed by zero halfword writes at twice its numerical address and at the address itself.

Four further call groups supply pointers through incompletely described output state. Each group is followed by writes in the order “twice the address, then the address.” The first three groups repeat that pair; the fourth performs one pair. All payloads are zero.

These operations are not replaceable by null rejection or omission. Whether zero addresses are executable ordinary-memory accesses, special-address-space accesses, or consequences of an inaccurate recovered interface is unresolved.

### Byte-indirected and word-access region

A large later region alternates calls, byte-indirected writes, and word accesses.

A recurring byte destination comes from reading an unsigned byte, interpreting its value numerically, and adding 0x11. Such destinations range from 0x11 through 0x110. This bound applies only where the base comes directly from an unsigned byte; it does not apply to arbitrary shared-state-derived destinations.

Source addresses include scaled values plus one. Visible scale factors include 2, 4, 16, 32, 64, 128, 1,024, 2,048, and 8,388,608. Payloads include zero, narrowed shifted results, low bytes of word reads, and right-shifted portions of retained unsigned words.

Word destinations frequently have the form “four times a result plus 0x14.” Other writes use scale factors including 8, 16, 512, and 4,096. These similarities do not establish a common object layout.

Additional established accesses include:

- Paired byte writes at displacements 0x11 and one from a retained base, in that order.
- A byte write at a calculated base plus 0x1C.
- Word reads at offsets zero and four from calculated addresses.
- Calls receiving addresses advanced by twelve bytes.
- A call receiving the constant 0x06000000.

Where a destination byte read and a payload word read occur within one displayed assignment, both precede the resulting store. Their relative executable evaluation order is not independently established.

### `_NotUsed` and `Reset_1`: distinct captures and later uses

The meaningful shared-state accesses occur in the following order. This ordering supplements, rather than replaces, the intervening ordinary-memory accesses described above.

**Initial `_NotUsed` assignment.** After the final output-state-derived halfword pair, `_NotUsed` receives an expression derived from an explicitly zero quantity. Its assigned numerical value is zero on the displayed dataflow. Calls and many accesses follow.

**First `Reset_1` read.** During the byte-access region, a fresh read of `Reset_1` supplies a numerical base for a zero byte write at that base plus 0x11. The captured value also participates in subsequent call arguments and a later byte-source calculation using twice the capture plus one. It is not established to be an unsigned-byte-sized value.

**Later `_NotUsed` read.** Farther into the prefix, `_NotUsed` is read after a word write derived from an upper result half. That capture survives intervening calls and supplies a later word payload: the captured value shifted left five, written at four times a newly returned result plus 0x14. The earlier zero assignment cannot substitute for this read.

**Subsequent `_NotUsed` clear.** Much later, after a byte write using a retained word shifted right twenty-two and another call group, `_NotUsed` is explicitly cleared.

The post-clear sequence preserves two distinct `_NotUsed` reads and two distinct `Reset_1` reads:

| Ordered stage | Established capture and effect |
|---|---|
| 1 | Five calls occur after the clear. A returned result supplies a word destination at four times that result plus 0x14; zero is stored there. |
| 2 | `_NotUsed` is read. This first post-clear capture becomes a retained payload source. |
| 3 | Five more calls occur. `Reset_1` is freshly read to supply the destination base for a byte write at base plus 0x11. The payload is the low eight bits of the retained `_NotUsed` capture. |
| 4 | Nine calls occur. `Reset_1` is read again, independently. A byte is written at this new base plus 0x11, carrying the low eight bits of the retained `_NotUsed` capture shifted unsigned-right twenty-two. |
| 5 | Five calls occur. A word is read at sixty-four times the second post-clear `Reset_1` capture. That word supplies both the destination operand and payload of a word write at four times its value plus 0x14. |
| 6 | `_NotUsed` is freshly read again. This second post-clear capture, multiplied by 33,554,432, supplies a retained address base. |
| 7 | Five calls occur. The previously read word is stored at that retained address base plus 0x14. |

Thus the first post-clear `_NotUsed` capture supplies payloads; the second supplies a scaled destination. The two `Reset_1` reads supply separate byte destinations, and the second capture additionally supplies the scaled word-read address. None may be merged merely because an earlier store wrote zero.

### Separate reads at address 0x44

Three direct word reads at numerical address 0x44 occur:

1. A retained pointer is dereferenced and the result shifted left ten. After writing byte value eight at that pointer’s numerical address plus 0x11, the first 0x44 read supplies a call argument.
2. Following that call and four more calls, byte value five is written at the same retained destination. A fresh 0x44 read supplies another call argument.
3. Later, after the post-clear `_NotUsed` sequence and further calls and accesses, a fresh 0x44 read supplies the payload of a word write at eight times a dependency result plus 0x14.

The first two reads are separated by calls and a byte write. The third is not a reuse of either earlier capture.

After the third direct read, a field derived from the relevant unsigned dependency result by masking to thirty bits and shifting right twenty supplies another source address: that field plus 0x44. A new word read there supplies a later word payload. This is a calculated-address read, not necessarily a fourth read of numerical address 0x44.

### Published state and terminal loop

Near the end of the prefix, an unsigned dependency result shifted right eighteen is assigned to `_SupervisorCall` and passed to subsequent calls. No later explicit read of that symbol is shown.

Further accesses include fresh byte reads at numerical address one, byte writes through those values plus 0x11, and word writes using incompletely described output state. Explicit zero-derived quantities remain zero in the displayed dataflow; unknown dependencies must not be assumed to preserve unrelated shared memory.

Immediately before the terminal loop, a 32-bit dependency result shifted left two supplies an initial quantity. A fresh unsigned byte read at address one supplies a destination base; the initial quantity’s low eight bits are written at that base plus 0x11.

Each loop iteration then has:

- Five calls, the first receiving the current shifted quantity and the retained byte value shifted left eighteen.
- A fresh unsigned byte read at address one.
- A byte write at the newly read value plus 0x11.
- Five more calls, the first receiving the preceding group’s final result shifted left two.
- Retention of the final result shifted left two for the next iteration.

The loop’s byte payload is initially the low eight bits of the initial quantity shifted unsigned-right twenty-two. Its retained source is explicitly set to zero at each iteration’s end, so this payload is zero from the second iteration onward.

There is no exit test. Destinations can change because each iteration performs a fresh byte read.

## Side effects

Visible effects comprise ordered calls, repeated halfword writes, byte-indirected reads and writes, word accesses, five `_Reset` clears, the distinct `_NotUsed` and `Reset_1` access sequences, and publication to `_SupervisorCall`.

Repeated writes and fresh reads are part of the trace, not merely a description of final memory contents. Aliasing can make ordinary-memory writes affect storage read later as shared state.

No explicit allocation, deallocation, synchronization, exception handling, logging, or rollback is shown. Dependencies may perform such actions. Reentrancy, thread safety, and idempotence are not established.

## Dependencies

No callee identity is supplied beyond F-5d1f36c0fa3e itself.

**F-unknown** is an opaque unresolved-dependency label. It does not identify one common callee: separate call sites remain distinct.

Observed interfaces include zero through four displayed arguments, 32-bit results, represented 64-bit results, and additional output machine state lacking a complete signature. Arguments include zeros, constants, addresses, shifts, and earlier results.

For each dependency, hidden inputs, global mutation, ownership, errors, return guarantees, and synchronization are **documented_only**. A no-argument call is not evidence of purity.

## Acceptance examples

These are conditional static examples, not executed tests.

### Independent early captures

Assume the early shared integer’s three reads yield 1, 2, and 3, and every destination is writable. The six zero halfword destinations are, in order:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using any single capture for all six destinations fails this trace.

### Entry narrowing and aliasing

Under 32-bit bit-vector arithmetic, P = 0x00000201 makes the narrowed P-shifted-left-seven payload 0x0080.

If P is instead zero and numerical address zero is writable, all eighteen opening destinations coincide. Eighteen writes still occur; their final payload is zero.

### Post-clear capture separation

Assume the first post-clear `_NotUsed` read yields 0x004000AB and the two subsequent `Reset_1` reads yield 0x1000 and 0x2000. Subject to successful calls and accesses, the corresponding byte writes are 0xAB at 0x1011 and 0x01 at 0x2011.

If the later fresh `_NotUsed` read yields 3, the subsequent scaled word destination is 0x06000014 under 32-bit bit-vector arithmetic. It is not derived from 0x004000AB.

### Fresh 0x44 reads

If the first two direct reads at 0x44 return different words, their respective calls receive those different words. Reusing the first read for the second is not accepted.

### Terminal transition and interruption

If all loop operations succeed indefinitely, the first loop payload depends on the initial shifted quantity; later loop payloads are zero. Byte-derived destinations may continue changing.

If a dependency does not return, later operations need not occur. No rollback or normal error return is established.

## Uncertainties

The following remain **documented_only**:

- Authentic entry ABI and implicit machine-state inputs.
- Accuracy of the displayed routine boundary and recovered call interfaces.
- Exact dependency identities and effects.
- Signed-overflow, pointer-representation, alignment, and fault semantics.
- Shared-symbol widths, overlap, and alias relationships.
- Ordinary-memory versus special-address-space interpretation.
- Executable evaluation order within incompletely specified compound expressions.
- Ownership and lifetime effects inside dependencies.
- Behavior outside the supplied representation.
- Domain purpose and any meaningful completion condition.

The terminal loop is explicit evidence, not proof of an intentional idle state, watchdog, scheduler, or shutdown protocol.

## Evidence

This contract uses only the supplied textual representation. No implementation access, independent instruction inspection, or runtime tests have been performed.

Established evidence includes explicit access widths, three ordered early shared-integer reads, six dependent stores, five `_Reset` clears, distinct `_NotUsed` captures, three `Reset_1` reads, three direct 0x44 reads, the separate calculated-offset read, dependency-result dataflow, and unconditional terminal repetition.

The supplied representation reports omitted regions and overlapping shared symbols. Those reports indicate limitations; they do not establish additional behavior or a verified executable ABI.
