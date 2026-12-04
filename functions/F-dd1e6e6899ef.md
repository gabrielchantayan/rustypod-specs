<!-- Trusted provenance: F-dd1e6e6899ef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dd1e6e6899ef

## Purpose

F-dd1e6e6899ef executes an ordered sequence of indirect calls, mixed-width memory accesses, and global-state updates, followed by unconditional repetition. No normal return is visible.

The established behavior is an access-and-call sequence, not merely a final memory state. Repeated stores, separate reads of the same global, and values retained across calls are significant. Combining them can change behavior when storage is externally observable or dependencies modify memory.

An application-level purpose is not established. Initialization, device control, and state-machine operation are possible interpretations only; none is an acceptance requirement.

This contract distinguishes:

- **Established static evidence:** accesses, widths, ordering, and value relationships visible in the supplied representation.
- **Inferred intent:** explanatory possibilities without contractual force.
- **documented_only:** unresolved behavior that must not be supplied by assumption.

## Interface

### Explicit arguments

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Pointer represented as addressing a signed 16-bit quantity | Its numeric address determines early destinations and call arguments. |
| Fourth | 16-bit opaque value | Supplies several opening halfword stores. |

The third argument is not established as the base of a conventional output buffer. Destinations include multiples of its numeric address, rather than ordinary offsets within an object. No length, capacity, ownership indicator, or error-output argument is present.

### Additional execution inputs

Execution also depends on:

- An incoming control-address value used to construct the first indirect target.
- An incoming 32-bit register-carried value, shifted left by four for that call.
- An incoming signed 16-bit register-carried value, shifted left by five for opening stores.
- Global storage and arbitrary computed-address memory.
- Ordinary dependency results, two-part results, and additional register-carried results.

The four explicit arguments therefore do not independently describe all required execution state.

### Completion and preconditions

There is no explicit return value or visible success/error result. Reaching the terminal loop does not constitute completion; the loop has no exit condition.

Continued execution requires valid call targets and accessible memory for every reached operation. The function performs no visible checks establishing those conditions. Null, low, misaligned, overflow-derived, and dependency-derived addresses are not rejected before use.

Dependency nonreturn, faults, and external control transfers remain **documented_only**. No recovery or rollback path is visible.

### Widths and arithmetic

Explicit memory accesses have widths of 8, 16, or 32 bits. Some dependency results occupy 64-bit containers whose low and high 32-bit portions are consumed independently. Additional register-carried results do not establish a conventional return ABI.

Narrow stores retain only the low destination-width bits. Byte selectors explicitly read from memory are unsigned 8-bit values.

Most address operands and arithmetic intermediates are represented as 32-bit quantities, with a mixture of signed and unsigned operations. Numeric examples below assume 32-bit truncating machine arithmetic. Portable signed-overflow behavior, negative signed left shifts, and exact target address semantics remain **documented_only**.

## Behavior

### State labels and access rules

The following descriptive labels distinguish storage roles; they do not establish application meanings or nonoverlapping allocations:

| Label | Visible role |
|---|---|
| Address-multiplier global | Read three times for the opening six global-derived destinations. |
| Clear-target global | Explicitly assigned zero five times. |
| Retained-state global | Assigned zero twice; independently read three times for later values and addresses. |
| Selector global | Separately read for byte destinations and retained call/address operands. |
| Shifted-result global | Assigned an unsigned dependency result shifted right by 18. |

The selector global is distinct in the representation from the clear-target global. Its read width is not established merely by conversion to a 32-bit unsigned value. Unlike explicit byte-memory selectors, its numeric value is not established to lie within 0–255.

Calls are ordering boundaries, not preservation guarantees. A retained value is reused where indicated; a later storage read is independent even if an earlier read or assignment concerned the same storage.

### Opening calls and halfword stores

Four indirect calls precede the first explicit store:

- The first receives twice the third argument’s numeric address and the incoming 32-bit value shifted left by four.
- The second has no explicit arguments.
- The third receives twice the numeric address in both explicit positions.
- The fourth has no explicit arguments.

An uninterrupted sequence of eighteen 16-bit stores follows:

| Portion | Ordered accesses |
|---|---|
| Initial pair | Fourth argument at twice the input address; shifted incoming signed halfword at the input address. |
| Next pair | Fourth argument at 128 times the input address; shifted incoming halfword at 64 times the input address. |
| Three subsequent pairs | Fourth argument at 128 times the input address; low 16 bits of the input address shifted left by seven at 64 times the input address. |
| Four final pairs | Zero at 128 times the input address; the same address-derived halfword at 64 times the input address. |

These stores must not be reduced to their final ordinary-memory contents.

### Three opening global reads

The address-multiplier global is evaluated **three times before the first of six zero-valued halfword stores**.

Their represented order and retained uses are:

1. The first read is retained for the final four destinations.
2. The second read determines the destination at 32 times its value.
3. The third read determines the destination at 64 times its value.

The stores then occur at:

- 64 times the **third** reading.
- 32 times the **second** reading.
- 1,048,576 times the **first** reading.
- 524,288 times the first reading.
- Again 1,048,576 times the first reading.
- Again 524,288 times the first reading.

There are no intervening calls in this region. That does not justify merging the three represented reads or requiring equal readings.

### Clear operations and dependency results

The clear-target global is assigned zero five times during the finite prefix. Three assignments occur before the principal call-derived halfword region; two occur later, around additional halfword-clearing sequences.

Calls intervene between clear operations. No assignment establishes a persistent zero value across those calls.

Dependency interactions include all-zero argument tuples, duplicated result arguments, shifted results, and separately forwarded low/high 32-bit portions of wider results. Zero-valued arguments do not establish that a call has no effects.

High result portions repeatedly supply addresses after a left shift by 16. Both result halves remain behaviorally relevant.

### Computed halfword regions

The next substantial region alternates calls with halfword stores. Address relationships include:

- Twice a call-derived address.
- The call-derived address itself.
- That address plus its low 24 bits shifted right by 14.
- 256 times that address.
- A dependency result added to 256 times that address.

Stored halfwords include zero, retained earlier halfwords, low portions of shifted addresses, low portions of later results, and a masked bit extraction.

Some addresses have their low 16 bits cleared by construction. Under 32-bit truncating arithmetic, their shifts left by eight or ten also have zero low halfwords. This explains particular zero-valued stores without establishing that every store in the region is zero.

In a later segment, an address formed from the low 24 bits of another address shifted right by eight receives stores at twice itself and at itself. Stores based on the original address follow. No contiguous-object layout is established.

Another segment explicitly zeroes the arithmetic operands before twelve halfword stores. Under the stated arithmetic interpretation, all twelve accesses write zero at numeric address zero. They remain twelve accesses; writability of address zero is unknown.

Subsequently, an ordinary call-result address receives zero at twice that address and then at the address itself. Four additional result-carried addresses follow. Each of the first three receives that ordered pair twice; the fourth receives it once. No ownership or validity check accompanies these results.

### Byte-selected destinations and word slots

The later finite prefix repeatedly reads an unsigned byte from a computed address and uses the **byte value** as a numeric destination base for an offset-17 byte store.

For these explicit byte selectors, destination addresses range from 17 through 272. The destination is not based on the selector’s source-object address.

Selector sources include numeric address one, scaled results plus one, doubled or quadrupled retained values plus one, and much larger computed scales. Some selectors are retained for later calls or calculations; others are read again after calls.

Payloads include zero, low bytes of shifted results or word reads, and truncated right-shifted or masked values. A payload retained across calls need not be read again when the destination selector is refreshed.

Interspersed word accesses use computed bases plus offset 20. Bases include scales of 4, 8, 16, and larger powers of two. Payloads include zero, retained results, scaled addresses, and independently read words. Offsets 17 and 20 do not establish a complete record layout.

Not every byte destination is byte-selected. Direct bases also occur, including bases obtained from word reads or scaled results. Two separate segments each write the same retained byte first at offset 17 and then at offset 1 of a direct base. Another direct byte store occurs at a result-derived base plus offset 28.

### Retained-state global: three independent readings

The retained-state global is first assigned zero after the result-carried halfword stores. Its subsequent reads have distinct lifetimes:

**First reading.** Much later, after a word store, the global is read and retained across dependency calls. Its retained value shifted left by five supplies a later 32-bit store at a result-derived base plus offset 20. That store is not a fresh global read and is not established to contain zero.

**Second reading.** The global is explicitly assigned zero again. Five calls and a zero-valued word store follow before another read is captured. Further calls occur before its low byte is stored using a direct reading of the selector global. This captured state value also supplies dependency arguments shifted left by two and unsigned-right by six. Its unsigned-right-by-22 value later supplies another byte payload.

**Third reading.** After a later selector-derived word read and word store, the retained-state global is independently read again. This reading multiplied by 33,554,432 captures a destination base. Following more calls, the previously read selector-derived word is written at that captured base plus offset 20.

These three readings cannot be merged with each other or replaced with either earlier zero assignment. The third captured destination is not recomputed after the intervening calls.

### Selector global: distinct readings and retention

Three separate evaluations of the selector global are visible:

- **First reading:** converted to an unsigned 32-bit value and retained. Zero is written at that value plus offset 17. After calls and another byte operation, the retained value supplies duplicated dependency arguments and a left-by-two argument. It later supplies the source address for an explicit byte read at twice the retained value plus one.
- **Second reading:** occurs much later, after the retained-state global’s second reading and more calls. This direct evaluation determines the destination for the low byte of the captured state value.
- **Third reading:** occurs after further dependency calls. It is captured for the byte store carrying the captured state value shifted right by 22. After another five calls, a word is read at 64 times this **captured selector value**.

That word is then stored at four times its own value plus offset 20. The third selector value is not refreshed before the word read.

Intervening dependencies prevent requiring equality among the three selector-global readings. The 0–255 bound for explicit byte selectors must not be applied to this global without independent width evidence.

### Fixed and computed offset-68 word reads

A retained word-based object is read before its byte at offset 17 is set to 8. The resulting shifted word is retained for a subsequent dependency argument.

The word at numeric address **68** is then read for the call following the byte write of 8. After that call and four more calls, the same object byte is set to 5. Numeric address 68 is read **again** for the call following this second byte write. The two word readings are separated by dependency execution and cannot be merged.

Much later, after additional calls and selector/state processing, numeric address 68 is read a **third** time. This reading supplies a word store at eight times a retained dependency result plus offset 20.

After another five calls, a separate word read occurs at offset 68 from a base extracted from that retained result: mask to 30 bits, then shift right by 20. The extracted base ranges from 0 through 1,023 under the stated arithmetic interpretation. Its word supplies another result-derived offset-20 store.

Even if the extracted base is zero, this fourth access remains distinct from the earlier fixed-address read.

### Final finite-prefix updates

Further operations include fresh selector reads, zero-valued word stores, scaled-result word stores, and an assignment to the shifted-result global.

That assignment uses an unsigned 32-bit call result shifted right by 18, giving a value from 0 through 16,383. Later calls may alter the global; this is an assignment event, not a final-state guarantee.

### Terminal repetition

Before entering the loop, the function captures a call result shifted left by two as a 32-bit value. It reads an unsigned selector byte from numeric address one and writes the captured value’s low byte at the selector value plus offset 17.

The loop retains three distinct pieces of state: the shifted call-result argument, the selector value, and a payload value initially equal to the pre-loop shifted result.

Each iteration contains two groups of five calls, separated by a fresh selector read and byte store:

- The first call receives the retained shifted result and the **retained selector shifted left by 18**.
- On loop entry, that selector is the pre-loop reading. On later iterations, it is the preceding iteration’s intervening reading—not a fresh read before the first call.
- After the first five calls, numeric address one is read again. Its value replaces the retained selector and selects the intervening byte destination.
- The byte payload is the retained payload value unsigned-right-shifted by 22.
- The second group begins with a call receiving the first group’s final result shifted left by two.
- Its final result, shifted left by two, becomes the next iteration’s first argument.
- The retained payload is set to zero before repetition.

Thus the intervening store may carry a nonzero payload in the first iteration, but carries zero thereafter. Calls after a selector read may change its backing memory without changing the selector retained for the next iteration’s first call.

## Side effects

Direct effects include mixed-width memory writes and global assignments. Indirect dependencies may additionally affect memory, globals, devices, or control state; their effects are unknown.

No identifiable direct allocation or release operation establishes ownership behavior. Passing an address does not establish ownership transfer. Receiving an address does not establish allocation, capacity, lifetime, or responsibility to release it.

There is no visible cleanup, transactional rollback, error return, or skipped-access policy. A fault may occur after earlier effects have already happened.

Reentrancy, thread safety, interrupt safety, atomicity, and idempotence are not established. Repeated access order must be preserved even where ordinary final memory contents would match.

## Dependencies

F-dd1e6e6899ef is the only supplied opaque function identity. No opaque IDs are available for the indirect callees; this contract does not invent identities or equate similarly formed targets.

Established interactions include calls with no explicit arguments and tuples of one through four values, ordinary results, separately consumed 32-bit halves, and additional register-carried outputs used as addresses.

Target validity, calling conventions, preservation rules, memory effects, ownership effects, and failure behavior remain **documented_only**. In particular, no dependency is assumed to preserve globals or to own or release passed memory.

## Acceptance examples

These are conditional static examples, not executed tests. They assume reached calls return and required memory accesses succeed.

### Opening stores

For input address 0x1000, fourth argument 0x1234, and incoming signed halfword 3, the first stores are 0x1234 at 0x2000, 0x0060 at 0x1000, then 0x1234 at 0x80000 and 0x0060 at 0x40000. Later address-derived halfwords are zero. All repeated stores remain required accesses.

### Three multiplier readings

If the ordered multiplier readings yield 1, 2, and 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one reading for every destination is not equivalent.

### Independent retained-state readings

If the first retained-state reading is 3, its later shifted word payload is 96 despite subsequent changes to the global.

If its second reading is 0x00C00078, the associated byte payloads are 0x78 and 3. If the third reading is 2, its captured destination base is 0x04000000. Neither value is forced to zero by an earlier assignment.

### Selector-global retention

If the first selector-global reading is 7, its initial destination is 24 and its later doubled-plus-one byte source is 15. A later direct reading of 9 selects destination 26. A third reading of 11 selects destination 28 and, after calls, word source 704. Changes after that third capture do not refresh the word-source base.

### Separate word readings

If the three fixed-address-68 readings yield different words, the respective two calls and later word store consume those different words. The subsequent computed-offset-68 read remains independent, including when its computed base is zero.

### Loop carry

For initial captured value 0x00C00000 and pre-loop selector 2, the first loop call receives 0x00C00000 and 0x00080000. If the intervening selector read yields 7, the first intervening store writes 3 at address 24. The next iteration’s selector-derived argument is 0x001C0000 even if later calls changed memory at address one. Its intervening payload is zero.

### Invalid destination

If a computed destination is unwritable, no graceful error result, rollback, or omitted write is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose, hardware mapping, and complete object layouts.
- Fidelity of the recovered boundary and explicit signature.
- Incoming register-state validity and dependency ABI.
- Target-specific signed arithmetic and address overflow semantics.
- Byte order, alignment restrictions, and access atomicity.
- Exact global widths and overlap relationships not established by explicit accesses.
- Whether low-address operations are intentional and supported.
- Effects of regions reported as unreachable and omitted.
- Dependency nonreturn and external control changes.
- Allocation, ownership, lifetime, and cleanup obligations.

These limitations prevent treating the document as a complete executable replacement specification.

## Evidence

Evidence consists solely of the supplied static function representation and dependency map. The prior draft and reviewer feedback are not independent proof.

Established observations include the ordered opening stores; three separate multiplier reads; five clear-target assignments; three retained-state readings; separate selector-global readings and retention boundaries; three fixed-address-68 word reads followed by a computed-offset-68 read; and the terminal loop’s retained selector and refreshed result argument.

Annotations report omitted unreachable regions and overlapping global symbols. They limit interpretation rather than establish runtime behavior.

No runtime tests have been performed. No dependency implementations, complete caller contract, or independent memory-layout evidence were supplied. No snapshot hash or independent provenance claim is asserted here.
