<!-- Trusted provenance: F-b3edb47d3c4b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b3edb47d3c4b

## Purpose

F-b3edb47d3c4b performs an ordered sequence of indirect calls, address-derived memory writes, and shared-state accesses, then enters an unconditional repeating call-and-write sequence. The supplied representation contains no normal return.

Its established behavior is mutation and dispatch: 16-bit initialization writes, byte-selected byte writes, computed 32-bit reads and writes, and updates to shared locations. Repeated accesses remain part of the contract even when their addresses or stored values coincide.

**Inferred intent:** initialization followed by repeated servicing. No device, protocol, object model, or domain-specific role is established.

**Evidence boundary:** this contract describes static evidence from the supplied representation. Complete calling conventions, dependency behavior, memory mapping, and real-machine reachability remain unresolved. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit consumption in the visible body. |
| Second argument | 32 bits | No explicit consumption in the visible body. |
| Third argument | Address used in 32-bit calculations | Supplies numeric addresses for early calls and 16-bit stores. |
| Fourth argument | 16 bits | Supplies the repeated initial halfword pattern. |

The third argument is initially presented as an address of a signed 16-bit element. Its dominant use is nevertheless numeric address arithmetic, not ordinary array traversal. Twice its numeric address is not an advance of one element.

No length, capacity, ownership token, or access-validity indicator is supplied or checked.

The first two arguments cannot be declared irrelevant to the complete machine interface. Unresolved dependencies with incomplete displayed prototypes may observe additional incoming machine state.

### Contextual inputs

The visible behavior additionally depends on:

- An incoming control-address value used to construct the first indirect target.
- An incoming 32-bit value shifted left by four for that call.
- An incoming signed 16-bit value shifted left by five for early stores.
- Shared address and state locations.
- Primary call results, including results represented as 64-bit quantities.
- Secondary machine-result locations used as addresses or scalar values.

The validity and calling convention of these contextual inputs are **documented_only**.

### Output, errors, and preconditions

There is no represented return value or normal-return path. If all calls return and all accesses complete, execution reaches the terminal loop and remains there indefinitely.

Reaching later behavior requires every preceding call and memory access to complete. Some accesses target very low numeric addresses, including zero. No check establishes that these addresses are mapped, writable, aligned, or otherwise valid.

There is no visible error result, success test, exception translation, rollback, or recovery path. A fault or nonreturning dependency can prevent all subsequent behavior while leaving earlier effects visible.

### Width and arithmetic

The representation distinguishes 8-bit, 16-bit, and 32-bit memory accesses. Certain call results are represented as 64 bits and separated into low and high 32-bit components.

Narrow stores retain only the destination-width pattern. Unsigned right shifts are logical. Byte selectors are unsigned values from zero through 255.

Signed left shifts and signed address multiplications can exceed the signed 32-bit range. Their exact machine interpretation is **documented_only**. Statements below involving truncating address calculations are conditional on a 32-bit, low-word arithmetic interpretation; they do not establish portable signed-arithmetic semantics.

Endianness, alignment tolerance, atomicity, and access-sensitive memory behavior are unknown.

## Behavior

### Initial argument-derived halfword writes

Let **P** mean the numeric third-argument address, **V** the fourth argument’s 16-bit pattern, and **S** the additional incoming signed 16-bit value. These are contract notation.

Four indirect calls precede the first explicit store. Displayed arguments include twice P and the incoming 32-bit contextual value shifted left by four. No explicit dereference of P occurs before those calls.

The ensuing 16-bit writes occur in this order:

1. V at twice P.
2. The narrowed pattern of S shifted left by five at P.
3. V at 128 times P, then the shifted-S pattern at 64 times P.
4. Three pairs consisting of V at 128 times P, followed by the low 16 bits of P shifted left by seven at 64 times P.
5. Four pairs consisting of zero at 128 times P, followed by that same shifted-P pattern at 64 times P.

There are eighteen stores. Aliasing does not collapse their count or order.

### Three shared-seed reads and six stores

The shared address seed is read **three separate times before the first seed-derived store**:

| Read order | Captured value supplies |
|---|---|
| First | All four later large-scale destinations |
| Second | The destination at 32 times its value |
| Third | The destination at 64 times its value |

The six 16-bit zero stores then occur at:

1. 64 times the third read.
2. 32 times the second read.
3. 1,048,576 times the first read.
4. 524,288 times the first read.
5. 1,048,576 times the first read.
6. 524,288 times the first read.

No indirect call separates these reads and stores. That does not establish equality of the three reads: external mutation or access-sensitive memory semantics remain possible. The four large-scale stores reuse the first capture rather than reloading the seed.

### Early shared-state clears and call chains

A separate early shared-state location receives **five explicit clears**, positioned as follows:

1. Immediately after the six seed-derived stores, before a call displaying four zero arguments.
2. After the following call-chain segment, before another four-zero call.
3. After a longer result-forwarding chain, before the first wide-result region.
4. After the derived-address halfword region and its concluding scaled zero stores.
5. Immediately after the twelve zero-address halfword stores described below, before the next indirect-call sequence.

Calls between these clears may change shared memory. A clear establishes an individual write, not a persistent zero invariant.

The early call chains pass zero arguments, forward returned 32-bit patterns, pass a result both unchanged and shifted left by eight, and split wide results into 32-bit halves. No result is visibly tested for success.

### Derived-address halfword region

Several addresses are formed by shifting a high 32-bit call-result component left by sixteen. Calls are interleaved with halfword writes through these addresses and their scaled or displaced forms.

The observable destination families include:

- Twice a derived address.
- The derived address itself.
- The derived address plus its low-24-bit portion shifted right by fourteen.
- 256 times the derived address.
- That 256-fold address plus a returned displacement.

Values include zero, narrowed shifted addresses, previously captured halfword patterns, and a masked-and-shifted pattern. The ordering includes overwrites: one doubled destination receives zero and later the narrowed pattern of four times its derived address; another doubled destination receives zero twice with an intervening displaced write.

Under 32-bit truncating arithmetic, an address formed by a sixteen-bit left shift has a zero low halfword. Further left shifts by eight or ten also have zero low halfwords. Its low-24-bit displacement shifted right by fourteen is a multiple of four between zero and 1,020. These consequences do not eliminate the accesses.

Later writes also use an address extracted from a derived address’s low 24 bits shifted right by eight. After those updates, two repeated pairs of halfword zero stores occur at scales of 8,388,608 and 4,194,304 of an extracted upper portion. The fourth early-state clear follows.

### Zero-address region and subsequent groups

A call sequence carries explicitly zero-valued operands into address formation. As represented, it is followed by **twelve distinct 16-bit zero stores at numeric address zero**, with no intervening indirect call.

Immediately after the twelfth store, the early shared-state location is cleared for the fifth time. Only then does the next indirect-call sequence begin.

These writes are not evidence that numeric address zero is safe. If the first such store faults, neither the fifth clear nor any later behavior is guaranteed.

Following calls supply addresses through primary or secondary result locations. The next halfword zero-store groups comprise:

- One doubled-address/direct-address pair.
- Three successive groups of two doubled/direct pairs each.
- One final doubled/direct pair.

No null, bounds, or alignment validation is visible.

### Middle-region byte and word accesses

The long middle region alternates indirect calls with byte and word operations.

A recurring destination-selection operation reads an unsigned byte, adds seventeen to that byte’s numeric value, and writes one byte at the resulting address. This destination form ranges from numeric address 17 through 272. It is not a full-width pointer load.

Selector-source addresses vary: some are based on call results, captured earlier values, scaled values, or earlier selectors. Repeated selector expressions remain fresh reads where explicitly shown. Calls between them may change either selector memory or destination memory.

Stored byte patterns include zero, low bytes of word reads, narrowed shifted results, logical right shifts by twenty-two, and masked portions shifted right by twenty. Only the low eight bits reach the destination.

Other writes use a full-width base plus seventeen, sometimes together with a write at that base plus one. These direct-base destinations are not restricted to 17 through 272.

Word accesses frequently use a computed base plus twenty, with different scales including four, eight, sixteen, 512, and larger factors. Those forms do not establish a uniform object type.

Later read groups establish limited layouts:

- A 32-bit value at offset zero.
- Another 32-bit value at offset four.
- An address at offset twelve passed to a dependency.

Other accesses use offsets one, seventeen, twenty, and twenty-eight. Field meanings, object extents, and ownership are not established.

### Separate shared word: two clears and three reads

A separate shared word is explicitly initialized to zero after the final halfword initialization group. It is explicitly cleared again much later.

Its three reads have distinct lifetimes and uses:

1. **Before the second clear:** a word is captured after many intervening calls and computed accesses. Further calls occur before the captured pattern, shifted left by five, becomes the value of a 32-bit store at a call-derived base plus twenty.
2. **After the second clear:** calls run first, followed by a computed 32-bit zero store. The shared word is then read and captured. Across further calls, this capture supplies a low-byte write, arguments shifted left by two and logically right by six, and a later byte write derived by logical right shift by twenty-two.
3. **After additional calls:** a fresh read is multiplied by **33,554,432** to form the base of a later 32-bit destination at offset twenty. The stored value is a separately captured word, not necessarily this shared-word read.

These reads cannot be merged or replaced by either explicit zero assignment. The first and second captures remain the values used across their intervening calls; the third read observes shared memory again at its own point.

### Shared address-bearing value: three reads

Another shared location supplies three separately observed address-bearing values:

1. **During the long middle region:** the first read selects a direct destination at its captured value plus seventeen, where zero is written. The capture also feeds later arguments and a selector-source calculation.
2. **After the late shared-word capture:** a fresh read selects the direct destination at value plus seventeen for the low byte of that captured shared word.
3. **After further calls:** a third read is captured. It selects the direct destination at value plus seventeen for the shared-word capture logically shifted right by twenty-two and narrowed to a byte. Additional calls intervene before a 32-bit read at **64 times this third captured address value**.

The word obtained from that last computed read supplies a word store at four times its value plus twenty. It also supplies the value later stored at the destination based on the fresh shared-word read multiplied by 33,554,432.

The third address capture is reused for the 64-fold word read; it is not reloaded there. Conversely, neither the second nor the third shared-address read may be replaced by the first capture.

### Byte transition and fixed-address reads

At one captured full-width base plus seventeen, an explicit byte write of **8** precedes a later explicit byte write of **5**. Calls intervene; the function does not establish that the byte remains 8 throughout the interval.

Numeric address **68** is read as a 32-bit word **three separate times**:

| Access | Ordering and use |
|---|---|
| First | After the byte write of 8, as an argument to the following indirect call |
| Second | After the byte write of 5, as an argument to a later indirect call |
| Third | Much later, as the value stored at eight times a returned value plus twenty |

Calls separate these reads. None is a cached substitute for another.

After the third fixed-address read and additional calls, another 32-bit read occurs at a **computed address plus 68**. Its computed base comes from clearing the top two bits of a returned unsigned value and shifting right by twenty. The read value is written to a different computed word destination. This is a fourth access, not the earlier fixed-address read reused.

### Late shared update and loop preparation

A late unsigned 32-bit call result is logically shifted right by eighteen and written to a third shared state location. The explicitly written value ranges from zero through 16,383. Subsequent calls receive that shifted value and derived arguments.

A separate later result is also logically shifted right by eighteen. Either shifted value, when logically shifted right by another nineteen, yields zero at 32-bit width.

The remaining preparation includes fresh byte-selector reads from numeric address one, computed word writes using primary or secondary result values, and additional call chains. Immediately before the terminal loop, a returned value shifted left by two is narrowed to a byte and written at seventeen plus a freshly read unsigned byte from numeric address one.

### Terminal repeating sequence

Every loop iteration contains ten indirect calls, in two groups of five.

The first group begins with the current shifted result and the last captured selector shifted left by eighteen. After that group:

- Numeric address one is read again as an unsigned byte.
- A byte is written at that selector plus seventeen.
- On the first iteration, the written byte is the low eight bits of the initial shifted result logically shifted right by twenty-two.
- On subsequent iterations, this explicit write stores zero.

The second five-call group produces the next returned value, which is shifted left by two for the next iteration. The distinct value used for the shifted-right byte write is set to zero at the end of the first iteration and remains zero.

The selector read is fresh each iteration. A callee or external actor can change the destination by changing numeric address one.

No exit condition, bound, sleep, explicit wait, or normal return is represented.

## Side effects

- Ordered 8-bit, 16-bit, and 32-bit memory reads and writes.
- Five explicit clears of the early shared-state location.
- Two explicit clears and three distinct reads of the separate shared word.
- Three distinct reads of the shared address-bearing location.
- Three fixed-address word reads at numeric address 68, followed later by a separate computed-plus-68 read.
- Indirect calls whose additional effects are unknown.
- Potentially observable repeated writes, aliasing, and partial completion.

No synchronization, barrier, transaction, or concurrency guarantee is established.

**Ownership:** no allocation, release, transfer, retention period, or borrowing obligation can be identified. Passing an address to an unresolved dependency does not establish whether it reads, writes, retains, copies, owns, or releases the referenced memory.

## Dependencies

F-b3edb47d3c4b is the only supplied verified opaque function identity. No verified opaque IDs are available for the indirect targets; their identities remain **documented_only**.

The first target depends on incoming control state. Later targets predominantly use fixed numeric control-address arithmetic. Displayed argument counts vary. Results are used as 32-bit patterns, split 64-bit quantities, and secondary machine-result values.

Complete prototypes, target equivalence, global preservation, memory effects, ownership behavior, failure signaling, and return behavior are unknown. Similar-looking call sites must not be merged into an invented dependency API.

## Acceptance examples

These are conditional static cases, not executed tests.

1. **Initial ordering:** with valid destinations, V = 0xBEEF and S = 3, the first stores after four calls write 0xBEEF at twice P, then 0x0060 at P.

2. **Halfword narrowing:** with P = 0x00001234 and the represented shift interpretation, the shifted-P halfword pattern is 0x1A00.

3. **Distinct seed observations:** if the three seed reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

4. **Fifth clear:** if all twelve zero-address stores complete, the next explicit shared-state mutation is the fifth early-state clear, before the following call sequence.

5. **Captured shared word:** if its first read yields 3, later calls changing the shared word do not replace the captured value used for the shifted word store. That store receives 96 under the applicable shift interpretation.

6. **Fresh destination-base read:** if the third shared-word read yields 2, its scaled destination base is 67,108,864 and the word-store address is 67,108,884, assuming those addresses are valid.

7. **Shared-address reloads:** if the second and third address-bearing reads yield 100 and 200, their byte destinations are 117 and 217. The subsequent word read uses address 12,800 from the third capture, despite intervening calls.

8. **Fixed-address freshness:** if the three reads at address 68 yield different words, the two call arguments and the later stored word use their respective observations, not the first observation throughout.

9. **Unsigned selection:** a selector byte of 255 selects numeric destination 272.

10. **Reachability:** if the first zero-address halfword store faults, later stores, the fifth clear, and terminal-loop entry are not required.

11. **Terminal behavior:** if execution reaches the loop and calls return, each completed iteration contains ten calls and a fresh selector read. From the second iteration onward, its recurring explicit byte write stores zero.

## Uncertainties

The following remain **documented_only**:

- Complete entry ABI and validity of the represented function boundary.
- Indirect target identities and complete calling conventions.
- Validity of secondary machine-result locations.
- Overflowing signed arithmetic and exact machine address semantics.
- Endianness, alignment, atomicity, and address-space mapping.
- Physical overlap and original declared widths of shared symbols.
- Dependency effects on globals, referenced memory, ownership, or control flow.
- Semantic meanings of offsets and state values.
- Real-machine reachability of later regions and the terminal loop.
- Behavior of regions absent from the supplied representation.

No unresolved property is replaced by assumptions of benign callees, ordinary heap objects, safe low addresses, or conventional hardware layouts.

## Evidence

**Established static evidence:** explicit access widths, ordered repeated stores, three separate seed reads, five early-state clears, the shared-word and shared-address read schedules, repeated fixed-address word reads, result forwarding, and an unconditional terminal loop.

**Inferred intent:** initialization-like mutation followed by repeated servicing; no domain-specific purpose is established.

**Representation limitations:** the supplied material reports omitted unreachable regions and overlapping shared symbols. These reports qualify the representation; they do not validate missing layouts or APIs.

**Verification status:** static review only. No execution, tests, memory trace, dependency inspection, or ABI validation has been performed.
