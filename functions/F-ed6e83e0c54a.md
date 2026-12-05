<!-- Trusted provenance: F-ed6e83e0c54a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ed6e83e0c54a

## Purpose

F-ed6e83e0c54a performs an ordered sequence of indirect calls, arithmetic-derived memory accesses, repeated clearing operations, and global-state updates, followed by an unconditional loop.

Its established behavior is an effect trace, not a value-producing computation. The supplied representation declares no return value and shows no reachable normal return. Execution can stop earlier if a dependency does not return or a memory access cannot complete.

Initialization, reset, and device control are possible interpretations, not established requirements. Neither storage labels nor unusual address calculations prove that an access targets a device, a valid allocation, or ordinary writable memory.

This contract distinguishes:

- **Established static evidence:** represented calls, accesses, widths, ordering, and data relationships.
- **Inferred intent:** possible semantic explanations that do not constrain acceptance.
- **documented_only:** unresolved behavior requiring evidence beyond the supplied representation.

## Interface

### Explicit inputs

| Position | Represented input | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit consumption in the represented body. |
| Second | 32-bit opaque value | No explicit consumption in the represented body. |
| Third | Pointer nominally addressing a 16-bit quantity | Direct write destination and source of 32-bit numeric address calculations. |
| Fourth | 16-bit opaque value | Payload for initial halfword writes. |

Let **P** denote the third argument’s incoming address bits and **V** the fourth argument’s 16-bit payload. These are documentation labels, not additional interface parameters.

Absence of explicit consumption of the first two arguments does not establish that their incoming machine state is irrelevant to indirect calls. The complete calling convention is unavailable.

### Implicit inputs

Execution also consumes:

- Incoming control-location state used to construct the first call target.
- An incoming 32-bit execution value shifted left by four.
- An incoming signed 16-bit execution value shifted left by five.
- Global samples, dependency results, paired result components, and secondary-register outputs.
- Bytes and words at arithmetic-derived addresses.

The four arguments alone do not determine execution.

For global-access descriptions, this contract uses four descriptive labels:

- **Seed region:** the global supplying the initial clearing addresses.
- **Reset region:** the reset-labelled region directly cleared five times.
- **Shared region:** another global directly cleared twice and read three times.
- **Selector region:** a global read separately three times.
- **Reduced-result region:** a global receiving a late right-shifted dependency result.

These labels do not establish disjoint storage.

### Outputs, ownership, and preconditions

There is no represented result, status, completion flag, or output length. Outputs are calls and memory effects.

No explicit allocation, release, ownership transfer, rollback, or cleanup is established. Passing an address to a dependency does not establish borrowing, retention, release, or exclusive ownership.

Reaching any execution prefix requires executable call targets, returning dependencies where continuation is needed, and valid memory accesses of the represented widths. Alignment, mapping, and fault rules belong to the execution environment. No null, range, alignment, or target-validity checks are represented.

## Behavior

### Widths and arithmetic

Address calculations use represented 32-bit values. Direct memory operations include 8-bit, 16-bit, and 32-bit accesses. Some dependency results are represented as 64 bits and subsequently separated into low and high 32-bit components.

A byte write retains the least-significant eight bits; a halfword write retains the least-significant sixteen bits. An explicitly unsigned byte read yields a selector from 0 through 255. Its selected destination, selector plus 17, therefore lies from numeric address 17 through 272.

Unsigned 32-bit arithmetic has modulo-\(2^{32}\) behavior. Signed left shifts and signed multiplication in the representation do not establish portable overflow semantics. Overflowing signed address calculations remain **documented_only** rather than silently receiving unsigned semantics.

Numeric address formulas are not proven offsets within objects. Byte order is unavailable; this contract specifies access widths and numeric payloads, not serialization.

### Entry calls and initial halfword writes

Four indirect calls precede the first explicit memory write:

1. A call whose target depends on incoming control state, receiving twice P and the incoming 32-bit execution value shifted left by four.
2. A call with no represented explicit arguments.
3. A call receiving twice P in both represented argument positions.
4. Another call with no represented explicit arguments.

Each is a distinct observable event.

After they return, eighteen 16-bit writes occur in this order:

- V at twice P, then the truncated incoming signed execution value shifted left by five at P.
- V at 128 times P, then that shifted execution value at 64 times P.
- Three pairs comprising V at 128 times P followed by the low sixteen bits of P shifted left by seven at 64 times P.
- Four pairs comprising zero at 128 times P followed by that same P-derived halfword at 64 times P.

The intermediate V writes remain observable even though later writes clear the same numeric destination. Address formulas may alias.

### Three seed evaluations before clearing

The seed region is evaluated three separate times before the first seed-derived clearing store:

| Evaluation order | Retained use |
|---|---|
| First | Supplies all four large-scale destinations. |
| Second | Supplies the destination scaled by 32. |
| Third | Supplies the first destination, scaled by 64. |

The resulting six halfword zero writes occur at:

1. 64 times the third sample.
2. 32 times the second sample.
3. 1,048,576 times the first sample.
4. 524,288 times the first sample.
5. 1,048,576 times the first sample again.
6. 524,288 times the first sample again.

There are no represented intervening calls between these three evaluations. That does not establish stability against external changes or read-sensitive storage. Replacing the three evaluations with one requires an additional stability assumption.

### Five direct reset-region clears

The direct clears of the reset region are distinct events with these ordering anchors:

| Clear | Position in the represented trace |
|---|---|
| First | Immediately after the six seed-derived halfword stores. |
| Second | After four further indirect calls, including a four-zero-argument call and a two-zero-argument call. |
| Third | After eight more indirect calls forwarding zero values and shifted or retained results. |
| Fourth | After the long result-derived halfword-write phase, including its final repeated large-scale zero stores. |
| Fifth | After fourteen further indirect calls and twelve halfword zero writes at numeric address zero. |

The fourth and fifth clears are not repetitions of an earlier clear that may be eliminated. Dependencies and direct writes separate them.

The storage declaration needed to establish the exact width of these direct global clears is absent. Their zero assignments and relative order are established.

### Result-derived halfword phase

Between the third and fourth reset-region clears, call chains forward zero values, shifted results, and paired 32-bit components. Splitting a represented 64-bit result establishes component forwarding, not a semantic integer, pointer, or descriptor type.

Several derived bases are formed by shifting a result component left by sixteen. Under the represented 32-bit transformation, their low sixteen bits are clear. Halfword payloads obtained from such a base, or from its further left shift by eight or ten, are consequently zero wherever that bit-vector interpretation applies.

The halfword destinations include:

- Twice a derived base.
- The derived base itself.
- The base plus a selector obtained from its low 24 bits shifted right by fourteen.
- The base multiplied by 256.
- A returned value added to the base multiplied by 256.

Some groups retain a payload from an earlier group. Calls between groups must not be treated as side-effect-free merely because the retained payload is zero.

One payload masks a 32-bit quantity to thirty bits, shifts right by twenty, shifts left by fifteen, and truncates to sixteen bits. Only original bit 20 survives. The halfword is therefore either zero or 32,768. Having sixteen low zero bits does not eliminate bit 20.

The phase ends with additional halfword writes through a masked-and-shifted address, repeated writes through a derived pointer, and four large-scale zero writes based on that pointer’s upper sixteen bits.

### Zero-address and returned-pointer clearing

Before the fifth reset-region clear, values explicitly retained as zero determine twelve halfword zero writes at numeric address zero. No represented reassignment makes these destinations nonzero.

These are unconditional reached accesses, not optional clearing operations. Whether address zero is mapped, writable, device-backed, or faulting is **documented_only**.

After the fifth reset-region clear:

- Four calls produce a primary returned pointer; one zero halfword is written at twice that pointer and another at the pointer itself.
- Three subsequent secondary-register pointer groups each receive two repeated pairs of zero writes at twice the pointer and at the pointer.
- A fourth secondary-register pointer group receives one such pair.

The routine then performs the first direct clear of the shared region.

### Word slots and selector-based byte writes

The later phase interleaves calls with 32-bit reads and writes. Common word destinations are four times a result plus 20, sixteen times a result plus 20, and other scaled addresses plus 20. Payloads include zero, retained selectors, scaled results, sampled words, and transformed global samples.

A displacement of 20 does not establish a coherent record layout.

A recurring byte operation reads an unsigned byte from a computed address and writes one byte at numeric address selector plus 17. Selector-source addresses include scaled bases plus one. Payloads include:

- Low eight bits of a word or scaled result.
- Zero.
- Low eight bits after a right shift by twenty or twenty-two.

Each represented selector read is fresh. Calls and direct writes may separate two reads from the same address.

Other byte writes use computed bases directly at displacements one, 17, or 28. Word reads also occur at a base and at displacements four and 20. One sequence advances a word pointer by twelve bytes and passes that address to dependencies. These observations establish individual accesses, not allocation boundaries or ownership.

### Shared-region and selector-region sampling order

The recoverable direct-access order is more specific than “clear and later sample”:

| Event | Established use and ordering |
|---|---|
| First shared-region clear | Writes zero after the returned-pointer clearing phase. |
| First selector-region read | Occurs during the long byte-update phase. Its converted value selects a byte destination at sample plus 17 for a zero write. The retained sample also participates in subsequent calls and a later unsigned-byte selector read. |
| First shared-region read | Occurs later, after a result-derived word store. Its retained value is shifted left by five for a later word payload, across intervening dependencies. |
| Second shared-region clear | Occurs after later pointer-based word reads and selector-byte writes. |
| Second shared-region read | Occurs after five calls and a zero word store. This sample is retained for subsequent byte payloads and call arguments. |
| Second selector-region read | Occurs after another five-call group. It selects the byte destination receiving the low eight bits of the retained second shared-region sample. |
| Third selector-region read | Occurs after intervening dependency chains. It selects a byte destination receiving the retained shared-region sample shifted right by twenty-two and truncated to eight bits. |
| Scaled-address word read | After five further calls, a word is read at 64 times the retained third selector sample. That word is then written at four times its own value plus 20. |
| Third shared-region read | Occurs after that word store. This fresh sample is multiplied by 33,554,432 and retained as the base for a later word destination at base plus 20. |

The second selector sample does not supply the later scaled-address word read. The third sample supplies that read, as well as its immediately associated shifted-payload byte destination.

Neither shared-region clear proves a later read returns zero. Unknown dependency effects and possible aliasing remain relevant. Likewise, the three selector samples must not be merged. The selector region’s declaration does not establish the 0–255 bound applicable to explicit unsigned byte reads.

### Fixed-address and transformed-address word reads

A separate sequence has these ordered effects:

- A word is sampled through a retained pointer and transformed by a left shift of ten.
- Byte value 8 is written at that pointer plus 17.
- A 32-bit word is read at numeric address 68 for a call argument.
- Four further indirect calls occur after that consuming call.
- Byte value 5 is written at the same retained pointer plus 17.
- The word at numeric address 68 is read again for another call argument.

The two fixed-address samples are separate and may differ.

Much later, after the shared-region and selector-region sequence described above, a dependency result determines another word destination. A third 32-bit read at numeric address 68 supplies the payload stored at eight times that result plus 20.

That result is also transformed by retaining its low thirty bits and shifting right by twenty. Call the retained transformed value **T**; it lies from zero through 1,023. After five intervening calls, a word is read at numeric address T plus 68 and stored at four times a later result plus 20.

The transformed-address read is distinct from all three fixed-address reads. It accesses address 68 only when T is zero; its numeric address otherwise lies above 68, up to 1,091. No alignment guarantee follows.

### Late reduced result and terminal loop

Near the end, an unsigned 32-bit dependency result is shifted right by eighteen and assigned to the reduced-result region. The directly assigned value lies from zero through 16,383. A subsequent argument shifts the retained reduced value right by nineteen, necessarily producing zero. This uses the retained value, not a proven reread of the global.

Another dependency result is independently reduced by eighteen bits later. It is not represented as a second assignment to that global.

Before the terminal loop, a retained zero selector base makes the selector-source address equal to one. A dependency result scaled by four supplies the initial byte payload written at the freshly read selector plus 17.

Every loop iteration contains:

- Five indirect calls, the first consuming the retained scaled result and the preceding selector shifted left by eighteen.
- A fresh unsigned byte read at numeric address one.
- A byte write at the new selector plus 17, using a retained 32-bit payload shifted right by twenty-two and truncated to eight bits.
- Five further calls, beginning with the preceding group’s result shifted left by two.

The last result, scaled by four, feeds the next iteration. At the end of the first iteration, the retained right-shift payload is set to zero. Thus the first loop-body payload may be nonzero; every later loop-body payload is zero. Destinations can still change.

No exit condition is represented.

## Side effects

Direct effects include repeated halfword stores, byte-selector reads, byte writes, word reads and writes, global evaluations, five reset-region clears, two shared-region clears, and the reduced-result assignment.

Multiplicity and ordering matter. Repeated stores cannot be replaced by final-state assignments where accesses are observable. Distinct formulas may alias, including with global storage.

Dependencies may add arbitrary effects consistent with their unknown contracts. No synchronization, global preservation, exception handling, error reporting, or failure atomicity is established. A fault or nonreturning dependency can leave an already-modified execution prefix.

## Dependencies

**F-opaque-001** is an opaque documentation identifier for the unresolved indirect-call dependency set. It does not claim that all call sites reach one function.

Represented call interfaces include zero through four explicit arguments, ignored results, 32-bit primary results, paired 32-bit components, and secondary-register outputs used as addresses or arithmetic inputs.

No resolved dependency contract establishes memory ownership, global preservation, failure signaling, exception behavior, reentrancy, or termination. Similar target-construction patterns do not justify merging calls or assuming equivalent effects.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Distinct seed samples.** If the three ordered seed evaluations produce 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, assuming those accesses complete.

2. **Initial transient writes.** If the entry calls return, V writes at 128 times P precede the final four zero writes there. Final-state equality alone does not preserve this behavior.

3. **Zero-address boundary.** If numeric address zero cannot accept a halfword write, the twelve-write clearing segment need not complete. No recovery or returned error is represented.

4. **Fresh shared-region sample.** If a dependency changes the shared region after its second clear but before its next read, the subsequent byte payloads use that later sample, not the earlier zero.

5. **Separate selector samples.** If the second selector sample is 7 and the third is 9, the low-byte shared-region payload targets address 24. The later shifted payload targets address 26, and the later word read uses address 576, subject to the represented conversions and valid accesses.

6. **Independent fixed-address samples.** If address 68 yields different words at its three reads, the two consuming calls and the later word store receive their respective samples. One cached sample is not equivalent.

7. **Nonzero transformed address.** If T is 5, the later word read accesses address 73, not 68. Completion depends on whether that word access is valid, including alignment.

8. **Byte-selector bounds.** An explicit unsigned selector byte of 255 selects address 272; zero selects address 17. No equivalent bound is promised for selector-region samples.

9. **Loop transition.** With returning dependencies and valid accesses, the first loop-body payload may be nonzero, subsequent payloads are zero, and selector destinations remain freshly sampled. Execution does not normally return.

## Uncertainties

The following remain **documented_only**:

- Semantic purpose, intended callers, and complete calling convention.
- Resolved dependency identities and contracts.
- Machine-level treatment of overflowing signed arithmetic.
- Endianness, alignment, mapping, and access-failure behavior.
- Exact declared widths of incompletely described globals.
- Global overlap and aliasing with computed destinations.
- External mutation, read-sensitive storage, concurrency, and interrupts.
- Pointer lifetime, retention, release, and ownership.
- Whether omitted unreachable regions affect interpretation of the original executable.

Reset or initialization intent remains an inference. It cannot replace the established access order or justify assuming stable globals.

## Evidence

The contract derives from the supplied static representation: interface widths, explicit accesses, repeated global evaluations, retained samples across calls, arithmetic dependencies, paired results, secondary-register uses, and the unconditional terminal loop.

The three seed evaluations, five reset-region clears, shared-region access sequence, three selector-region reads, three fixed-address word reads, and subsequent transformed-address word read are separately represented events.

Warnings concerning removed unreachable regions and overlapping global storage limit original-program interpretation; they do not establish additional reachable behavior.

No runtime execution or runtime tests have been performed. The acceptance examples are conditional consequences of static evidence, not observed outcomes.
