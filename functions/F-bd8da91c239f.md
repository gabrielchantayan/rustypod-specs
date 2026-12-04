<!-- Trusted provenance: F-bd8da91c239f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bd8da91c239f

## Purpose

F-bd8da91c239f executes an extended sequence of indirect calls, shared-state observations, and memory updates, then enters an unconditional service loop with no visible return.

**Established static behavior:** the representation contains byte, halfword, and word accesses; numeric address transformations; repeated shared-state clears and reloads; conditional calls; and a terminal loop.

**Inferred intent:** initialization followed by persistent servicing is a possible interpretation. Rendering, allocation, reset handling, and device initialization are not established purposes.

This contract describes the supplied representation conditionally. It does not establish that the recovered boundary, calling conventions, or memory map describe a conventional callable routine.

## Interface

### Explicit inputs

| Position | Represented width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit reference in the body. |
| Second | 32 bits | No explicit reference in the body. |
| Third | Pointer to 16-bit storage, converted through 32-bit address expressions | Retained through early calls, transformed into call arguments, and used numerically to construct halfword destinations. |
| Fourth | 16 bits | Repeated halfword payload during the input-derived update phase. |

The third input has no associated length, capacity, or established object layout. Multiplying its numeric address is not array indexing. Supporting a two-byte object at that address is insufficient to support all accesses.

The first two inputs have no established explicit use, but incomplete calling-convention information prevents declaring their incoming machine state irrelevant to every dependency.

### Implicit inputs and shared-storage labels

Execution also consumes incoming control-flow state, an incoming eight-bit payload without visible initialization, dependency results, auxiliary outputs, and memory contents.

The following descriptive labels distinguish shared observations without assigning application meaning:

- **Branch-input word:** a 32-bit shared load immediately before the byte store preceding the low-30-bit conditional.
- **Scale word:** shared address-driving storage read during the first clearing phase.
- **Clearing cell:** shared storage explicitly cleared five times before the byte-selected phase.
- **Shared payload word:** a word assigned before the byte-selected phase, later cached across calls, subsequently cleared, and independently reread.
- **Direct-address shared value:** shared storage whose value is converted directly to an address component, rather than obtained through an unsigned-byte selector load.
- **Shifted-result word:** shared storage assigned a call result logically shifted right by 18 bits.

These labels do not establish disjoint storage. The supplied representation warns of overlapping shared symbols. The exact width of the direct-address shared value and the exact overlap relationships remain **documented_only**.

### Output, termination, and preconditions

There is no declared return value. If all required calls return and all accesses succeed, reaching the terminal loop prevents normal return.

Continuation requires executable indirect targets, compatible calling conventions, meaningful consumed auxiliary outputs, and supported accesses at every computed address and width. This includes low addresses and address zero. No visible checks enforce these conditions.

## Behavior

### Arithmetic and observable ordering

Address calculations are represented through 32-bit values. Conditional arithmetic examples below use wraparound modulo $2^{32}$; byte and halfword payloads retain their low eight and sixteen bits respectively. Logical right shifts of unsigned values insert zeros.

This interpretation does not establish portable semantics for every signed-looking expression or pointer conversion.

Each represented read, write, and intervening call is a distinct event. Repeated stores cannot be replaced merely by their final memory image. Fresh shared reads cannot be replaced by an earlier snapshot. Conversely, a value explicitly cached across calls must retain that captured value rather than silently becoming a reload.

Dependencies are not assumed to preserve shared storage or referenced memory.

### Early calls and the conditional shared observation

The first indirect target is constructed from incoming control-flow state. Subsequent targets use embedded control-flow references and arithmetic adjustments.

Many call results are shifted left by two bits before being passed onward. Early byte stores use call-result-derived addresses shifted left by three bits; another uses a left shift of 23 bits. Their payload is the incoming eight-bit value without visible initialization.

At the conditional boundary, the order is consequential:

1. An indirect call produces a 32-bit controlling result.
2. The branch-input word is loaded unconditionally.
3. The incoming byte is stored at the controlling result shifted left by three bits.
4. The low 30 bits of the controlling result determine whether an additional call sequence executes.

The shared load occurs on both paths and precedes the byte store. A store that aliases that shared storage does not retroactively change the captured value.

When the low 30 bits are zero, the additional sequence begins with a zero-argument-value call, includes further calls, and then passes the captured branch-input word shifted left by two bits. This uses the pre-store capture despite intervening calls. On the other path, the additional sequence is skipped, but the shared load is not skipped.

The upper two bits do not affect the condition. Both paths continue into further calls and stores.

### Input-derived halfword updates

Copies of the third input survive into calls receiving shifted numeric addresses. The subsequent halfword phase writes the fourth input at twice the retained address and writes the low sixteen bits of an input-derived address shifted left by fifteen at the unscaled address.

Eight alternating pairs follow:

- The destination at 128 times the retained input address receives the fourth input four times, then zero four times.
- Each write is followed by a halfword write at 64 times that address.
- The first companion payload comes from the fifteen-bit shift; the remaining seven come from an address shifted left by seven.

These are numeric destinations, not established structure fields.

### First shared clearing phase

The scale word has three represented reads before the first clear: one retained for later large-factor destinations, one supplying the 32-times destination, and one supplying the 64-times destination. No dependency call separates these reads, but they are still separate observations.

Halfword clears occur in this order: the 64-times destination, the previously formed 32-times destination, then alternating destinations at 1,048,576 and 524,288 times the first captured value, each large-factor destination receiving two clears.

The clearing cell then receives five explicit zero assignments at distinct boundaries:

| Clear | Placement |
|---|---|
| First | After the scale-derived halfword clears, before a zero-valued call group. |
| Second | After that group and its continuation calls, before another call group. |
| Third | After further calls transforming and forwarding results, before the extended paired-result halfword phase. |
| Fourth | After that phase and its concluding halfword updates, before another zero-valued call sequence. |
| Fifth | After the later zero-address halfword sequence, before additional result-driven and auxiliary-output stores. |

Calls separate successive clears. None establishes that dependencies observe zero throughout the intervening interval. Any overlap with other shared symbols or computed destinations remains unresolved.

### Result-driven halfword phases

Further dependencies produce 32-bit values and represented 64-bit results. The latter are consumed as low and high 32-bit portions, with transformed portions passed to later calls.

Halfword destinations include twice a numeric base, the base itself, the base plus an offset extracted from its low 24 bits, 256 times the base, and a dependency-produced offset added to that scaled base.

Payloads include zero, retained halfwords, truncated shifted addresses, and an extracted bit placed in halfword bit 15. Several bases are formed by shifting a 32-bit result left by sixteen. Their low sixteen bits are therefore zero under the bit-vector interpretation; some later halfword payloads necessarily truncate to zero. The stores remain required.

A subsequent sequence explicitly initializes its address-driving values to zero. Twelve halfword stores in that sequence consequently target address zero and carry zero under the literal data flow. They are not reinterpreted as object-relative accesses.

After the fifth clearing-cell assignment, further halfword stores use a nominal call result and then four successive auxiliary address outputs. Those auxiliary outputs have no independently established convention or validity guarantee.

The shared payload word is then assigned an expression derived from an explicitly zero value. Under the represented flow, that assignment writes zero. Calls occur before its later reads, so those reads are not thereby guaranteed to return zero.

### Byte-selected updates and metadata

The byte-selected phase repeatedly combines unsigned-byte selector loads, byte stores, word reads, word writes, and indirect calls.

A selector load reads exactly one unsigned byte. Its zero-extended value plus 17 forms a byte destination. Such destinations range from addresses 17 through 272. Selector-address calculations include scaled retained values, transformed dependency results, and previously loaded bytes.

Payloads include zero, low bytes of shifted results, low bytes of loaded words, and low bytes of retained words shifted right by 22 bits. Repeated selector reads after calls can select different destinations.

Word accesses establish offsets, not a complete record layout. Visible forms include:

- Word writes at scaled addresses plus 20 bytes.
- Word loads at a retained base and at base plus four bytes.
- Addresses twelve bytes beyond selected bases passed to calls.
- Later byte writes at offsets one, seventeen, and twenty-eight.

One word-driven group loads a word at a retained pointer, scales it by 1,024, writes that scaled value into metadata, and loads a word at the scaled value plus 20. After calls and another metadata write, a further word load uses the preceding word shifted right by 22 bits, plus 20. That last load supplies a direct address base for byte stores at offsets seventeen and one. It is not an unsigned-byte selector.

### Shared reads retained across the byte phases

The shared payload word and direct-address shared value participate in this ordered progression:

1. During the long byte-selected sequence, the direct-address shared value is read and converted to a numeric address component. Zero is stored at that value plus seventeen. Calls and further selected updates follow.
2. Later, after a word metadata write, the shared payload word is read and cached. Calls intervene before the captured value shifted left by five is written to another dependency-derived word destination.
3. After further phases, the shared payload word is explicitly cleared again. A call group executes, followed by a zero word metadata store. Only then is the shared payload word read again and cached.
4. After additional calls, the direct-address shared value is freshly read for a direct byte destination at its value plus seventeen. That byte receives the low byte of the newly cached payload word.
5. More calls consume transformations of the cached payload. The direct-address shared value is then read separately again. Its newly captured value plus seventeen receives the low byte of the same cached payload shifted right by 22.
6. After another call group, a word is loaded from 64 times that last captured direct-address value. The loaded word is written to a destination at four times itself plus twenty.
7. The shared payload word is then read independently again. Its value multiplied by 33,554,432 determines another word destination, with twenty added. That destination is retained across calls before receiving the previously loaded word.

The payload read before the later clear, the read after calls following that clear, and the separate address-driving read are not interchangeable. Nor are the three direct-address observations interchangeable. Dependencies, overlapping writes, or environmental mutation may make their values differ.

### Address-68 observations

At an earlier point in the byte-selected phases, a retained base receives byte value 8 at offset seventeen. The following call receives a word freshly read at absolute address 68.

After intervening calls, the same retained base receives byte value 5 at offset seventeen. The next call receives a second, separate word read at address 68. The first observation cannot substitute for the second.

Later, after the shared-state progression above and further selected updates, address 68 is read again. This third fixed-address word supplies a metadata store at eight times a call-derived value plus twenty.

That call-derived value is also masked to its low thirty bits and shifted right by twenty. After intervening calls, a word is read at address 68 plus that extracted offset and copied to another dependency-derived word destination. This is a fresh computed-address read, not reuse of any fixed-address snapshot. The offset ranges from zero through 1,023 and need not provide word alignment.

### Final shared assignment and terminal loop

A later 32-bit call result is logically shifted right by eighteen and assigned to the shifted-result word. The assigned value is between zero and 16,383. Calls and memory updates continue afterward; this is not a returned completion status.

Before terminal-loop entry, an explicitly zero selector-driving value makes the selector address equal to one. A fresh unsigned byte there selects a destination at its value plus seventeen. The low byte of a call result shifted left by two is stored before entry.

Each iteration performs calls using the current transformed result and retained selector value, rereads the selector byte at address one, and stores the low byte of the retained payload shifted right by twenty-two at the newly selected destination. Further calls produce the transformed result for the next iteration, and the retained payload is set to zero.

The first iteration uses the pre-entry payload. Every subsequent iteration uses zero for that payload under the visible flow. Destinations can continue changing because the selector is reread each iteration.

There is no visible exit condition, delay guarantee, iteration bound, or normal-return path.

## Side effects

Direct effects include eight-, sixteen-, and thirty-two-bit stores; repeated shared assignments; shared reloads after calls; low-address accesses; metadata updates; and indefinitely repeated calls and byte stores if the terminal loop remains operational.

No locking, atomicity, synchronization, or concurrency guarantee is established. Dependencies may additionally affect memory, shared state, devices, or control flow.

No allocation, release, ownership transfer, retention policy, or lifetime extension is established for the third input or dependency-produced addresses. Unknown dependencies must not be assumed either to retain or to release them.

There is no explicit error result, rollback, validation, or recovery path. Unsupported accesses or invalid targets may stop execution according to the environment. Earlier effects have no visible undo mechanism.

## Dependencies

The supplied opaque mapping identifies only F-bd8da91c239f. All other calls are **documented_only: unresolved indirect dependencies**; no dependency IDs or domain roles are invented.

Visible interactions include calls without represented explicit arguments, calls receiving transformed words or repeated zeros, nominal 32-bit results, represented 64-bit results split into two words, and consumed auxiliary outputs.

Their identities, conventions, memory effects, ownership behavior, and failure behavior remain unresolved. They cannot safely be replaced by pure helpers, no-ops, or assumed allocators.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Branch boundary and unconditional load.** Results 0, 1,073,741,824, 2,147,483,648, and 3,221,225,472 select the additional sequence; result 1 skips it. Both paths load the branch-input word before the associated byte store.

2. **Pre-store capture.** If that shared load captures 3 and the byte store or subsequent dependencies change the shared storage, the selected additional sequence still passes 12 from the original capture. Reloading afterward is not equivalent.

3. **Halfword truncation and fidelity.** A fourth input of 43,981 remains 43,981 at its designated stores. An address value of 1 shifted left by fifteen gives halfword 32,768; address value 2 gives zero after truncation. Later clears do not permit omission of earlier stores.

4. **Fresh payload observations.** If the payload cache taken before its later clear contains 7, its designated shifted metadata payload is 224 despite subsequent dependency mutation. A later read following the clear and intervening calls may independently capture 9. A still later address-driving read may capture 2, giving a scaled destination of 67,108,884 after adding twenty.

5. **Direct address versus byte selection.** A direct-address shared value of 4,096 selects address 4,113. An unsigned-byte selector of 200 selects address 217. The direct-address case is not constrained to the byte-selector range.

6. **Address-68 rereads.** If the first two fixed-address reads yield 10 and 20, the respective calls receive those distinct observations. If the later extracted offset is 3, the computed word read occurs at address 71, subject to environmental support.

7. **Selector mutation and looping.** Selector values 200 and 201 on successive reads select addresses 217 and 218. A first-loop payload containing only bit 22 produces byte 1; later loop payloads produce zero. Continued supported execution never returns normally.

## Uncertainties

The following remain **documented_only**:

- Recovered boundary and control-flow accuracy.
- Application purpose and dependency identities.
- Calling conventions, auxiliary outputs, and incoming implicit state.
- Shared-symbol widths where ambiguous, overlaps, and aliasing with computed destinations.
- Endianness, cross-width effects, alignment requirements, and faults.
- Mapping and meaning of low addresses.
- Dependency allocation, mutation, retention, and release behavior.
- Device significance, reentrancy, interruption, and thread safety.
- Exact machine interpretation of signed-looking arithmetic and pointer conversions.

These unknowns do not justify merging distinct reads, discarding repeated writes, replacing cached values with reloads, or assuming a prior clear remains effective.

## Evidence

**Established static evidence:** the supplied body supports the explicit input widths, unconditional pre-branch shared load, low-30-bit condition, ordered shared assignments and distinct reloads, direct-address and unsigned-byte-selected destinations, separate address-68 observations, access widths, arithmetic transformations, and unconditional terminal loop described above.

**Inferred intent:** initialization followed by persistent servicing remains a possible interpretation only.

**Limitations:** the supplied material reports removed unreachable regions and overlapping shared symbols. Several consumed values lack visible entry definitions or complete nominal return contracts.

No runtime tests have been performed. No execution trace, dependency implementation, memory-map validation, or hardware observation is available.
