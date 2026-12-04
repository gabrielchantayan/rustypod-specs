<!-- Trusted provenance: F-b84c9bd3d19f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b84c9bd3d19f

## Purpose

F-b84c9bd3d19f performs an ordered prefix of indirect calls, address-derived memory accesses, and shared-state updates, then enters an unconditional repeating call-and-write sequence.

**Established static evidence:** no reachable normal return is displayed. If every reached call returns and every memory access completes, execution reaches a loop with no displayed exit.

**Inferred intent:** clearing, initialization, or device interaction could explain some access patterns. No particular device, protocol, or higher-level operation is established.

This contract describes the supplied static representation. It does not make suspicious addresses safe, infer missing dependency contracts, or treat shared-state observations separated by calls as interchangeable.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---|---|
| First | 32 bits | No explicit consumption in the body |
| Second | 32 bits | No explicit consumption in the body |
| Third | Pointer to a signed 16-bit object; repeatedly converted to a 32-bit integer | Numerical address construction and a direct 16-bit store |
| Fourth | 16 bits | Data for initial 16-bit stores |

The first two positions are not explicitly consumed, but their incoming machine-state significance remains unresolved because the indirect-call convention is incomplete.

The third input is not an ordinary buffer interface. Its numerical address is scaled to construct destinations. A valid two-byte object at the supplied pointer does not make the other accesses valid. The pointed-to input value is not explicitly read during the initial sequence.

### Implicit inputs

Execution also consumes incoming control-related state, an incoming 32-bit value, an incoming signed 16-bit value, shared state, memory at computed and absolute addresses, and primary or secondary machine results from indirect calls.

For clarity, this contract distinguishes four shared-state roles:

- **Clearing address source:** read three times before the first shared-address clearing store.
- **Reset state:** explicitly assigned zero five times.
- **Selector state:** read at three distinct points to select addresses.
- **Auxiliary state:** explicitly cleared twice and independently read three times.

These role names do not establish disjoint storage. The supplied material warns of overlapping shared symbols. Another shared location receives a call result shifted right by 18.

### Outputs, preconditions, and completion

There is no displayed return value or normal completion path. Outputs are memory accesses, shared-state changes, and dependency effects.

Successful progression requires executable call targets and valid addresses for every represented access width. Low absolute addresses must be accessible where reached. Call-produced addresses and secondary outputs must remain usable until their represented consumption.

No input validation, null rejection, bounds checking, alignment repair, permission checking, or explicit error recovery is displayed.

## Behavior

### Widths and arithmetic

Explicit memory accesses are 8, 16, or 32 bits. Narrow stores retain the low 8 or 16 bits. Some calls produce a represented 64-bit quantity subsequently separated into lower and upper 32-bit portions; this does not establish a conventional 64-bit dependency return type.

Address scaling is numerical address construction, not element indexing within an allocated object. Offsets are byte offsets except where a represented typed-pointer displacement establishes a multiple of four.

Unsigned extraction ranges include:

- Low 24 bits shifted right by 14: 0–1023.
- Low 30 bits shifted right by 20: 0–1023.
- An unsigned 32-bit value shifted right by 22: 0–1023.
- An unsigned 32-bit value shifted right by 18: 0–16,383.

Narrowing either 10-bit extraction to a byte discards its upper two bits.

Many left shifts and multiplications involve signed 32-bit representations. Negative operands, overflow, and pointer conversion prevent treating them as portable arithmetic. Examples below assume valid target arithmetic; modular 32-bit interpretation is conditional, not independently established.

### Initial calls and stores

Four indirect calls precede the first explicit store. The first receives twice the third input’s numerical address and the incoming 32-bit value shifted left by four. The second has no displayed arguments. The third receives twice the third input’s address in both displayed positions. The fourth has no displayed arguments.

The following 16-bit stores occur in order:

1. Fourth input at twice the third input’s address.
2. Incoming signed 16-bit value shifted left by five at the third input’s address.
3. Eight alternating pairs, first at 128 times and then at 64 times the third input’s address.

At the 128-times destination, the first four pair writes contain the fourth input and the next four contain zero. At the 64-times destination, the first contains the incoming signed value shifted left by five; the remaining seven contain the low 16 bits of the input address shifted left by seven.

These are distinct writes, not merely final memory values.

### Shared-address clearing snapshots

Three reads of the clearing address source precede this group’s first store:

| Read order | Retained use |
|---|---|
| First | Supplies all four alternating large-scale destinations |
| Second | Supplies the destination scaled by 32 |
| Third | Supplies the first destination, scaled by 64 |

The six ordered 16-bit zero stores then target:

1. 64 times the third observation.
2. 32 times the second observation.
3. 1,048,576 times the first observation.
4. 524,288 times the first observation.
5. 1,048,576 times the first observation.
6. 524,288 times the first observation.

No call separates these reads and stores in the displayed group. The four large-scale stores reuse the first retained observation; they do not reread shared state.

If a store aliases the clearing address source, that mutation occurs after all three observations have been obtained. It therefore cannot change the already selected destinations in this group. Concurrent or externally observable changes during the three reads are a separate environmental uncertainty.

### Five reset-state clearing points

The five explicit zero assignments to reset state have these positions:

| Ordinal | Position in the prefix |
|---|---|
| First | Immediately after the six shared-address clearing stores |
| Second | After the following four calls: a four-zero-argument call, a no-argument call, a two-zero-argument call, and another no-argument call |
| Third | After the next eight calls, whose dataflow includes a result shifted left by eight and reuse of later results |
| Fourth | After the long result-derived 16-bit-write section, including its final four alternating large-scale zero stores, before the zero-valued call sequence |
| Fifth | Immediately after the twelve explicit 16-bit zero stores to absolute address zero, before the next paired-result call group |

These are five separate shared writes. Their machine access width and overlap with smaller symbols are not independently established. Unknown calls can change reset state between explicit assignments.

### Result-derived 16-bit stores

Between the third and fourth reset clearings, call chains produce bases, displacements, and retained values for 16-bit writes. Destinations include twice a base, the base itself, the base plus its low-24-bit extraction shifted right by 14, 256 times a base, and a returned displacement added to that scaled base.

Several bases are constructed by shifting call results left by 16. Under a 32-bit bit-vector interpretation, their low 16 bits are clear, so additional left shifts can yield zero when narrowed to 16 bits. This does not authorize removing the represented writes.

The section includes repeated writes to the same destination with another write between them, a smaller address formed from a base’s low 24 bits shifted right by eight, and alternating stores at derived destinations. Stored values include zero, retained narrow values, low portions of scaled bases, and a bit-derived value shifted into bit 15.

After the fourth reset clearing, explicitly zeroed working values remain zero in the displayed local dataflow across calls. Twelve ensuing 16-bit stores therefore target absolute address zero and contain zero.

After the fifth reset clearing, a call-produced primary pointer receives two zero stores, first at twice the pointer and then at the pointer. Four later groups use secondary machine outputs as pointers: three groups perform two alternating pairs at twice the pointer and the pointer; the fourth performs one pair. These outputs have no established ownership or lifetime contract.

### Byte transfers and word state

A recurring transfer reads an unsigned byte and uses its value as a numerical address, then writes at that value plus 17. Such destinations range from absolute address 17 through 272. This range applies to byte-selected destinations, not necessarily to destinations selected directly from incompletely typed shared state.

Some transfers obtain data through a 32-bit read and store only its low byte. The source access remains 32 bits; replacing it with a byte read can change faults or device observations.

Repeated positions sometimes advance by eight, but other stretches replace positions with call results, extracted values, scaled positions, or shifted selector bytes. No single conventional array traversal is established.

Visible offsets include:

| Offset | Established use |
|---|---|
| 1 | Byte reads and direct byte writes |
| 4 | 32-bit reads |
| 12 | Address passed beyond three 32-bit positions |
| 17 | Frequent byte destinations |
| 20 | Frequent 32-bit destinations |
| 28 | A byte destination relative to a scaled result |

These accesses do not establish a complete structure layout.

### Selector-state observations

The three selector-state reads have different lifetimes:

1. **First observation, during the extended byte-transfer section.** Its converted value selects an immediate zero-byte destination at observation plus 17. The same retained value subsequently supplies call arguments and, after intervening calls and another transfer, the address of a byte read at twice the observation plus one. That byte then selects a further zero-byte destination. The selector state is not freshly read for these retained uses.

2. **Second observation, after the auxiliary state’s second clearing and subsequent capture.** It selects a destination at observation plus 17, receiving the low byte of the captured auxiliary value. This selector observation is separate from the first and third.

3. **Third observation, after further indirect calls.** It selects a destination at observation plus 17, receiving the low byte of the captured auxiliary value shifted right by 22. The selector observation is retained across five further calls and then supplies a 32-bit read address at 64 times that observation.

The word read using the third observation subsequently determines a 32-bit store at four times the read word plus 20, with the read word itself as data.

The three observations need not agree. In particular, the later 64-times read uses the retained third observation, not a fresh shared read after the intervening calls.

### Auxiliary-state observations

The first explicit auxiliary clearing follows the secondary-pointer clearing groups and represents a zero assignment.

The first subsequent auxiliary read occurs much later, after a 32-bit store based on an upper portion of a paired call result. Its value is retained across calls and supplies a later 32-bit store after being shifted left by five. The earlier zero assignment does not establish that this observation is zero.

The second explicit auxiliary clearing occurs after later word-backed byte transfers. Five calls follow; their final result selects a 32-bit zero store at four times that result plus 20. Only after that store is auxiliary state read again.

This **second observation** is retained across further calls and supplies:

- The byte written through the second selector-state observation.
- Shifted call arguments, including left shifts by two and a right shift by six.
- The byte written through the third selector-state observation after a right shift by 22.

After the 32-bit read at 64 times the retained third selector observation and its dependent self-indexed word store, auxiliary state is read a **third** time. This fresh observation is multiplied by 33,554,432 to construct a destination base. That computed base is retained across five calls, then receives a 32-bit store at offset 20 containing the earlier selector-derived word.

Neither the first retained observation nor the second retained observation substitutes for this third read. None is guaranteed to equal either explicit clearing value.

### Independent reads at absolute address 68

Three distinct 32-bit reads use absolute address 68; another uses an extracted value plus 68.

Their ordering and consumers are:

1. A retained base first supplies a 32-bit read whose result is shifted left by ten. A byte value of 8 is then stored at that base plus 17. **After that byte store**, the first absolute-68 read supplies an argument to the first call of a five-call chain, alongside the shifted retained word.

2. After those five calls, byte value 5 is stored at the same retained base plus 17. **After the value-5 store**, a fresh absolute-68 read supplies an argument to a separate five-call chain, alongside a scaled result from the preceding chain.

3. Much later, a call result selects a 32-bit destination at eight times that result plus 20. A new absolute-68 read supplies that store’s data. The result is also reduced using the low-30-bit extraction shifted right by 20.

4. After five more calls, a separate 32-bit read at the retained extraction plus 68 supplies a store at four times the latest result plus 20.

The calls between observations have unknown effects. Caching an earlier absolute-68 value across them is unsupported. Even when the extraction is zero, the final access remains a separate read of address 68.

### Late state and terminal loop

A later shared assignment stores an unsigned call result shifted right by 18, giving a represented value from 0 through 16,383. Subsequent calls can change that shared location.

The remaining prefix includes selector rereads from absolute address one and 32-bit stores at offset 20 from scaled results. Immediately before the loop, a byte read from absolute address one selects a destination at byte value plus 17, receiving the low byte of a call result shifted left by two.

Each loop iteration contains two ordered chains of five indirect calls. Between them, execution rereads an unsigned byte from absolute address one and writes at that byte plus 17.

On the first iteration, the written data is the retained loop-entry value shifted right by 22 and narrowed to eight bits. Subsequent iterations write zero from the displayed local dataflow.

The first chain receives the current retained call-derived value and the most recently retained selector byte shifted left by 18. The second chain produces a result shifted left by two for the next iteration. Selector memory is reread each iteration; it is not cached across calls.

## Side effects

Explicit effects include 8-, 16-, and 32-bit memory accesses; shared reads and writes; indirect calls; low-address accesses; and indefinite repetition.

No allocation, release, ownership transfer, rollback, locking, or cleanup is explicitly identifiable. This does not establish that dependencies perform none of those operations.

No preservation guarantee applies to shared state across unknown calls. Conversely, a represented retained snapshot must not be replaced by a fresh shared read merely because calls intervene.

Effects are nontransactional. A fault or nonreturning call can leave an arbitrary completed prefix of effects. No error code, restoration, or exception translation is displayed. Thread safety and reentrancy are not established.

## Dependencies

The supplied mapping identifies only **F-b84c9bd3d19f**. No opaque IDs are supplied for its indirect callees; assigning identities would fabricate dependency information.

Indirect dependencies therefore remain **documented_only**. Unresolved contracts include calling conventions, argument widths, primary and secondary results, memory effects, shared-state mutation, ownership, pointer lifetime, failure, and nonreturn behavior.

Similar target-construction patterns do not prove identical dependencies.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial data:** with fourth input `0xBEEF`, the first input-derived store and first four 128-times stores contain `0xBEEF`; the remaining four 128-times stores contain zero.

2. **Clearing snapshots:** if the three clearing-source observations are respectively 1, 2, and 3, destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Mutation caused by the first store does not revise later retained destinations.

3. **Selector lifetime:** if the third selector observation is 3 and calls subsequently change selector state to 7, the dependent word read still targets 192, not 448.

4. **Auxiliary freshness:** if the second auxiliary observation is 1 but the third is 2, the later scaled destination is 67,108,864 plus 20. The captured byte-transfer data still derives from the second observation.

5. **Absolute-68 freshness:** if address 68 contains different words after the byte writes of 8 and 5, the two call chains receive their respective observations, not one cached word.

6. **Coincident addresses:** an extraction of zero makes the extracted-plus-68 read target address 68, but does not merge it with the preceding absolute-68 read.

7. **Byte boundaries and width:** selector bytes 0 and 255 select addresses 17 and 272. A 32-bit source value `0x123456AB` contributes byte `0xAB` without reducing its source access width.

8. **Loop transition:** entry value `0x00400000` contributes byte 1 on the first loop iteration; subsequent iterations contribute zero. Successful calls and accesses do not cause normal return.

9. **Partial failure:** a fault on a zero-address store does not undo earlier completed effects through any displayed recovery path.

## Uncertainties

The following remain **documented_only**:

- Semantic purpose and reliability of the represented interface boundary.
- Target arithmetic, pointer conversion, endianness, and alignment rules.
- Exact shared-symbol widths and overlap relationships.
- Whether low addresses represent memory, device mappings, or representation artifacts.
- Indirect dependency identities, effects, ownership, and calling conventions.
- Real-machine preservation of retained state exposed incompletely by the interface.
- Behavior outside the supplied representation.
- Whether faults, interrupts, or dependencies prevent reaching or continuing the loop.

These limitations do not justify omitting accesses or conflating independent observations.

## Evidence

**Established static evidence:** the supplied representation supports the ordered initial stores, three pre-store clearing-source observations, five reset clearings, three selector-state observations, three auxiliary-state observations, independent absolute-68 reads, explicit access widths, and terminal unconditional loop described above.

**Inferred intent:** initialization and device-oriented interaction are plausible interpretations only.

**Evidence limitations:** supplied annotations report excluded unreachable regions and overlapping shared symbols. Dependency implementations, instruction-level validation, and independent provenance verification are unavailable.

No runtime tests have been performed. Acceptance examples state conditional consequences of the static representation, not observed execution results.
