<!-- Trusted provenance: F-ca7aa1e7e0ed; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ca7aa1e7e0ed

## Purpose

F-ca7aa1e7e0ed performs an ordered sequence of indirect calls, computed-address memory accesses, repeated clearing writes, and global-state updates. Its visible body ends in an unconditional loop of calls and byte writes.

No application-level service is established. Initialization or control-state manipulation is **[INFERENCE]**, suggested by the clearing patterns rather than demonstrated by dependency semantics.

This contract describes the supplied static representation. It does not establish that every represented operation is reachable or executable on the original platform.

## Interface

### Explicit inputs

| Position | Represented width or form | Visible use |
|---|---|---|
| First | 32 bits | No explicit use in the visible body. |
| Second | 32 bits | No explicit use in the visible body. |
| Third | Pointer to 16-bit storage, also converted to a 32-bit numeric address | Call arguments, scaled destinations, and truncated payloads. |
| Fourth | 16 bits | Opening write payload. |

Below, **A** denotes the numeric address of the third input, and **V** denotes the fourth input.

A is not used solely as an ordinary object pointer. Destinations include multiples of A; a valid two-byte object at A does not satisfy all memory-access requirements.

The absence of explicit uses of the first two inputs does not establish their irrelevance to unresolved calling conventions.

### Implicit inputs and outputs

Execution also consumes incoming control-address state, another incoming register-carried value, global values, computed-address memory contents, indirect-call results, and secondary register-carried outputs.

Some call results are represented as 64-bit containers with separately consumed low and high 32-bit components. This does not establish a portable result convention.

No return value is declared. No normal return path is visible. If execution reaches the final loop and its calls and accesses continue to complete, execution repeats indefinitely.

### Preconditions and errors

Every reached indirect target must support execution under the required calling convention. Every reached memory location must permit the indicated access width.

The body visibly performs no validation of these requirements. Invalid accesses or targets have no represented recovery, rollback, or error-return protocol. A dependency may also block, fault, or fail to return.

Alignment, address mappings, permissions, and required incoming machine state are **documented_only**.

## Behavior

### Arithmetic and access conventions

Direct memory operations have represented widths of 8, 16, or 32 bits. Most address calculations use 32-bit quantities. Byte and halfword payloads retain the low 8 and low 16 bits, respectively.

Right shifts of represented unsigned quantities are logical. A mask followed by a shift retains that ordering.

Some signed multiplications and left shifts can exceed their represented ranges. Portable wraparound is not established. Arithmetic reductions and acceptance examples that depend on truncation are conditional on low-32-bit address arithmetic.

Repeated stores are separate represented operations, including stores with identical destinations and payloads. Their physical transaction behavior is unresolved.

### Global observations

Five neutral labels distinguish symbolic global accesses:

| Label | Established role |
|---|---|
| **G-A** | Opening 32-bit address source, read three times. |
| **G-B** | Assigned zero five times during clearing phases. |
| **G-C** | Assigned zero twice and read into three distinct retained snapshots. |
| **G-D** | Selector-related global, read at three distinct points. |
| **G-E** | Receives an unsigned call result logically shifted right eighteen. |

These labels do not establish physical non-overlap. The supplied representation warns of overlapping global symbols. G-B, G-C, and G-E participate in 32-bit scalar operations; their independent physical storage widths are not confirmed. G-D’s storage width and signedness are **documented_only**.

#### Opening observations

After the input-derived writes, G-A is read three times before the six following halfword clears:

- The first observation supplies the last four clearing destinations.
- The second supplies the destination scaled by 32.
- The third supplies the destination scaled by 64.

The six 16-bit zero stores occur at these destinations, in order:

1. Third observation multiplied by 64.
2. Second observation multiplied by 32.
3. First observation multiplied by 1,048,576.
4. First observation multiplied by 524,288.
5. First observation multiplied by 1,048,576 again.
6. First observation multiplied by 524,288 again.

No intervening call is represented, but the three reads must not be collapsed into one observation.

G-B receives zero after these stores, after the next four calls, after the next eight calls, after a later high-scaled halfword clearing group, and after the explicit zero-address clearing group. No explicit read uses the G-B label.

#### G-C snapshots and late G-D reads

G-C first receives zero before the long selector-update phase. Later, immediately after a word store addressed using a paired result’s high component, G-C is read into **C-first**. Calls intervene before a word store uses C-first shifted left five as its payload.

After the late byte-update phases, G-C receives zero again. The subsequent order is:

- Five indirect calls precede a call-derived word destination receiving zero.
- G-C is read into **C-second**.
- Five calls precede a fresh G-D read and a byte store at that observation plus 17, containing the low byte of C-second.
- **Nine indirect calls** precede the next fresh G-D read.
- That second late observation plus 17 receives the low byte of C-second logically shifted right twenty-two.
- Five calls precede a word read at 64 times that second late G-D observation.
- The resulting word, **K**, is stored at four times K plus 20.
- G-C is freshly read into **C-third**; C-third multiplied by 33,554,432 is retained.
- Five calls precede a word store at that retained destination plus 20, containing K.

The nine-call interval consists of two call/result pairs, followed by five further calls: two plus two plus five. The final five-call group begins with a call consuming the preceding result and C-second logically shifted right six. The second late G-D read occurs only after all nine calls complete.

Unknown callees may change G-D during any part of that interval. Neither its earlier observation nor a presumed preserved value may replace the second late read.

G-D also has an earlier read in the long selector phase. That observation supplies a byte-clearing destination at its value plus 17 and participates in later calls and selector addressing. All three G-D observations are distinct.

C-first, C-second, and C-third likewise remain distinct. A preceding zero assignment does not justify substituting zero for a later read.

### Opening calls and input-derived halfword writes

Before the first direct stores, indirect calls consume incoming control-address state, two separately obtained results scaled by four, doubled forms of A, and an incoming register-carried value scaled by sixteen. Dependency effects and preservation rules are unresolved.

The first direct operations are:

- A 16-bit store of V at twice A.
- A 16-bit store at A containing the low sixteen bits of A shifted left fifteen.
- Eight ordered pairs of halfword stores, each first addressing 128 times A and then 64 times A.

At 128 times A, the first four payloads are V and the last four are zero. At 64 times A, the first payload is the fifteen-bit-shift-derived value; the remaining seven are the low sixteen bits of A shifted left seven.

The three G-A observations and six clearing stores follow.

### Call-interleaved halfword updates

Later call groups consume zeros, repeated results, shifted results, paired-result components, and retained values without visible status checks.

Several groups construct a base by shifting a call-result component left sixteen. Their direct destinations include twice the base, the base itself, and the base plus its masked low 24 bits logically shifted right fourteen.

The first two such groups each write twice to the doubled-base destination before storing at the base. Their offset destinations can receive a halfword retained from the preceding group. In the first group, the second doubled-base payload is the truncated base shifted left two; the following base payload is the truncated base shifted left eight.

Four subsequent groups also use the base multiplied by 256:

- Initial doubled-base and masked-offset stores precede additional calls.
- A newer call result offsets the multiplied-base destination.
- The result-offset store precedes the unoffset multiplied-base store.
- The first result-offset payload comes from masked base bits, logically shifted right twenty and then left fifteen.
- The next three result-offset payloads are zero.
- Unoffset payloads are truncated shifted-base values, using a left shift of eight except for one group using ten.

Under low-32-bit arithmetic, the sixteen zero low bits of these bases force several truncated payloads to zero. The accesses themselves remain represented effects.

A following expansion writes the low halfword of a call result through several derived destinations, alternating with zeros. It ends with four high-scaled halfword clears and the fourth G-B zero assignment.

Another group derives all destinations and payloads from retained zero-valued scalars. It performs **twelve separate 16-bit zero stores at address zero**, then the fifth G-B zero assignment.

Subsequent operations write zeros at twice a returned address and at that address. Four secondary-result address groups follow: the first three repeat this two-store pair twice; the fourth performs it once. Returned addresses do not establish allocation or ownership.

### Selector-driven byte updates

A recurring relationship reads an unsigned byte and writes a byte at that selector’s numeric value plus 17. Such destinations range from 17 through 272 inclusive.

This range applies to explicit unsigned-byte selectors, not automatically to G-D.

Selector-source addresses include scaled values plus one, with represented scales including 2, 4, 16, 64, 128, 1,024, 2,048, and 8,388,608. Payloads include zero, truncated shifted results, the low byte of a word read, and the low byte of a retained word shifted right twenty-two.

A repeated relationship combines a word read at an address plus four with a selector read at a related address plus eight, multiplied by 1,024, plus one. These offsets do not establish a common object type or uniform layout.

Calls frequently intervene before clearing writes or shifted-payload writes. Each explicit later selector read is fresh, even when it uses the same address formula.

When payload and selector reads occur within a single represented expression, both supply the dependent store. Their relative machine order is not independently established.

### Retained word payloads and destinations

Late word stores preserve earlier operands across calls. They are not uniformly stores of the latest result.

| Family | Established relationship |
|---|---|
| Retained selector | An unsigned-byte selector is stored at four times itself plus 20. After calls, a newer result supplies a four-times-result-plus-20 destination receiving the same selector. |
| First retained scale | A result supplies four times itself as payload at sixteen times itself plus 20. A later four-times-result-plus-20 destination receives that earlier scale. |
| Memory-derived scale | A word read through a paired-result-derived address is multiplied by 1,024. This retained scale is stored first at sixteen times a newer result plus 20, then at four times another result plus 20. |
| Masked result | A retained result **Q** is masked to thirty low bits, shifted right twenty, then left five. A newer paired result’s high component supplies the four-times-component-plus-20 destination. |
| Global snapshot | C-first shifted left five is stored at four times a newer result plus 20. |
| Scale of Q | 128 times Q is stored at 512 times Q plus 20, then retained for a later four-times-result-plus-20 destination. |
| Retained result N | Four times **N** is stored at 4,096 times that scale plus 20. Two later four-times-result-plus-20 destinations receive N shifted left twelve. A separate self-derived scale store occurs between them. |
| Larger scale of N | After the byte assignments of 8 and 5, N shifted left seventeen is stored at sixteen times one newer result plus 20, then at four times another newer result plus 20. |
| Further retained scale | Four times a result is stored at sixteen times itself plus 20, then retained for a newer-result destination scaled by four and offset by 20. |

Independent word reads in this region include:

- An earlier result masked to thirty bits, shifted right twenty, then increased by 20.
- The memory-derived scale plus 20.
- The word obtained there, logically shifted right twenty-two, then increased by 20.

Calls may change these memory locations before their reads. A retained address or payload does not imply retained memory contents.

After the second G-C clearing and associated snapshots, additional word effects include:

- K at four times K plus 20, and later the same K at C-third multiplied by 33,554,432 plus 20.
- A fresh word from address 68 at eight times a newer result plus 20.
- After calls, a fresh word from address 68 plus that earlier result masked to thirty bits and shifted right twenty, stored at four times another result plus 20.
- A selector retained from an earlier byte read at address one, stored at four times a secondary output plus 20.
- Zero at four times a newer result plus 20.
- Two successive retained-scale families, each storing four times a result at sixteen times itself plus 20, then storing that same scale at four times a newer result plus 20.

All listed stores are 32-bit. Shared offset 20 establishes neither common ownership nor object identity.

### Other late byte effects

Two groups each perform consecutive byte stores at a computed base plus 17 and then that base plus one, using one retained payload per group. The first payload is the low byte of the memory-derived scale. The second is the low byte of an earlier result shifted left three.

At another retained base, offset 17 receives 8. Calls intervene before the same destination receives 5. Word reads at address 68 also supply call arguments in this region.

Later, a computed base supplies word reads at the base and base plus four. The first word, multiplied by 1,024 and increased by one, selects a byte source; the second supplies a byte payload. Calls intervene before that selector source is reread for clearing.

A distinct effect uses a new result scaled by four, **B**:

- B plus 28 receives the low byte of B.
- Without an intervening call, a selector is read at 8,388,608 times the unscaled result plus one; selector plus 17 receives zero.
- Calls intervene before that selector source is freshly read for another clearing store.

The offset-28 payload is calculated from B, not loaded from memory at B.

G-E later receives a separate unsigned 32-bit result logically shifted right eighteen. The assigned value is between 0 and 16,383. A subsequent logical right shift of that retained value by nineteen is zero. Another call result undergoes the same two-shift relationship without a second visible G-E assignment.

### Unconditional tail

Before the loop, a new result is scaled by four. A selector byte is read at address one, and selector plus 17 receives the low byte of that scaled result.

Each iteration then:

- Makes five indirect calls, initially consuming the current scaled result and the retained selector shifted left eighteen.
- Freshly reads the selector byte at address one.
- Writes at that new selector plus 17.
- Makes five further calls and obtains the next result to scale by four.

The first loop payload is the low byte of the initial scaled result logically shifted right twenty-two. The retained payload state is then set to zero. Every subsequent loop store contains zero, irrespective of later results.

No exit condition, iteration limit, normal return, or explicit delay is represented.

## Side effects

Direct effects include global accesses, repeated halfword stores, selector-byte reads, byte stores, word reads and stores, and indefinitely repeated indirect calls.

Computed destinations may alias one another, globals, selectors, or later payload sources. Narrow writes can therefore affect later wider reads; the resulting interpretation depends on unresolved layout and endianness.

No ownership acquisition, transfer, allocation, or release is established. An address returned by a dependency is not evidence of owned storage.

Atomicity, volatile semantics, concurrency safety, reentrancy, hardware transaction behavior, and rollback are **documented_only**. Unknown callees may independently mutate globals and accessible memory.

## Dependencies

F-ca7aa1e7e0ed is the only supplied opaque function identity. No dependency has an established opaque identity; assigning one would invent provenance.

Indirect-call boundaries establish represented ordering, arguments, consumed result components, and secondary outputs. Dependency behavior remains **documented_only**.

No dependency is assumed to preserve globals or pointed-to memory, own or release storage, return status, or return normally. In particular, all nine calls between the two late G-D observations remain possible mutation boundaries.

## Acceptance examples

These are conditional static examples, not executed tests. They assume the relevant operations are reached and complete. Numeric address examples assume low-32-bit arithmetic.

1. **Opening payloads.** With A equal to 2 and V equal to 0x1234, the first halfword stores write 0x1234 at address 4 and zero at address 2. Paired destinations are 256 and 128. Address 128 receives zero first, then seven payloads of 0x0100.

2. **Distinct opening reads.** If G-A’s three observations are 1, 2, and 3, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

3. **Retained global payload.** If C-first is 3 and a later callee changes G-C to 7, the C-first-derived word payload remains 96, not 224.

4. **Nine-call mutation boundary.** Suppose C-second is 0x004000AB and the first late G-D observation is 3. Its byte store writes 0xAB at address 20. If the ninth intervening call changes G-D to 9 and the fresh read observes 9, the second store writes 1 at address 26. The later G-D-derived word source is address 576, not 192.

5. **Retained scale.** If an earlier result yields a retained scale of 20 and the newer destination calculation yields address 48, that store writes 20 at 48. It does not recompute the payload from the newer result.

6. **Offset 28.** With B equal to 0x104, address 0x120 receives byte 0x04 before the following selector-derived clearing store.

7. **Selector bounds.** An explicit unsigned-byte selector of 255 selects address 272. G-D requires separate width and signedness information.

8. **Tail transition.** An initial scaled tail value of 0x00400000 supplies first-loop payload 1. Later loop payloads are zero, although selectors and call results can change.

9. **Invalid low addresses.** A fault at address zero or one has no specified graceful return or rollback behavior.

## Uncertainties

The following remain **documented_only**:

- Original function boundaries, reachability, and omitted regions.
- Complete calling conventions and dependency identities.
- Secondary register-output semantics.
- Signed overflow, left-shift behavior, and original-platform address wrapping.
- Endianness, alignment, mappings, permissions, and fault handling.
- Physical global widths, G-D signedness, and overlapping-symbol aliasing.
- Hardware significance of repeated writes and low-address accesses.
- Higher-level meanings of offsets 1, 17, 20, and 28.
- Ownership, lifetime, synchronization, and external protocol requirements.

Initialization or device-control interpretations remain **[INFERENCE]**, not acceptance requirements.

## Evidence

The supplied static representation establishes the described access widths, separate global observations, retained operands, arithmetic dependencies, call boundaries, and unconditional loop.

The late G-D interval contains two call/result pairs followed by five calls, establishing nine intervening indirect calls. Its second G-D read follows the entire interval; dependency preservation is not established.

Static warnings limit confidence in original reachability and physical global separation. Higher-level dependency semantics are unavailable.

No runtime tests have been performed.
