<!-- Trusted provenance: F-d9f2bd2d6c22; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d9f2bd2d6c22

## Purpose

This routine performs an extended sequence of indirect calls, shared-memory accesses, and computed-address writes, then enters an unconditional update loop. The supplied representation establishes no normal return.

No application-level purpose is established. Clearing and initialization followed by ongoing control activity are **inferred intent**, not acceptance requirements.

The supported behavioral contract is an ordered, externally stateful trace, conditional on preceding calls returning and memory accesses completing. Explicit arguments are only part of its inputs: incoming machine state, shared-memory samples, call results, and secondary result channels also affect execution.

All claims below concern the supplied static representation. They are not runtime observations.

## Interface

### Explicit inputs

| Position | Represented type or width | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the body. |
| Second | Opaque 32-bit value | No explicit use in the body. |
| Third | Pointer represented through 32-bit address calculations; nominal element width 16 bits | Direct write destination and numeric input to address construction and calls. |
| Fourth | Opaque 16-bit value | Repeated initial halfword stores. |

Let \(A\) denote the third input’s numeric address and \(V\) the fourth input’s bit pattern.

Address scaling is numeric address construction, not ordinary indexing from \(A\). A writable halfword at \(A\) alone is insufficient to execute the routine.

The first two inputs’ relevance to hidden calling-convention state remains **documented_only**.

### Implicit inputs and shared locations

Execution also consumes:

- Incoming control state for the first indirect target.
- An incoming 32-bit value used in an early left-shifted call argument.
- An incoming signed 16-bit value used in early stores.
- Ordinary and paired call results, including represented 64-bit containers with independently consumed 32-bit halves.
- Secondary result-channel values used as addresses and arithmetic inputs.
- Shared-memory values and computed-address memory contents.

This contract assigns independent descriptive labels to shared locations:

| Label | Meaning in this contract |
|---|---|
| Address seed | Shared value sampled three times before six early clearing stores. |
| Reset slot | Shared location explicitly assigned zero five times. |
| Auxiliary slot | Shared location with two explicit zero assignments and three explicit reads. |
| Pointer slot | Pointer-like shared value explicitly read three times. |
| Fixed word | 32-bit memory input at numeric address 0x44, explicitly read three times through the fixed-word reference. |
| Shifted-result slot | Shared location assigned an unsigned call result shifted right by 18. |

These labels do not establish distinct allocations or non-overlap. Shared declarations and overlap information are incomplete.

### Outputs, ownership, and errors

There is no established return value, checked error result, cancellation mechanism, or completion notification. Observable outputs are calls, reads, writes, and dependency effects.

No explicit allocation, release, or ownership transfer is identifiable. Dependency ownership and lifetime effects are **documented_only**.

Required executable targets and readable or writable destinations must exist in the execution environment. No visible validation protects computed addresses, including zero and other low addresses. Fault behavior, alignment requirements, and recovery are **documented_only**.

## Behavior

### Numeric and access model

Addresses and most arithmetic inputs are represented as 32-bit quantities. Explicit memory operations include 8-, 16-, and 32-bit accesses. Halfword and byte stores retain the low 16 or eight bits respectively. Unsigned right shifts are logical.

Some address expressions use signed operands with potentially overflowing multiplication or left shifts. Exact machine overflow semantics are not established by this representation. Arithmetic examples using wraparound are conditional on a 32-bit bit-vector interpretation.

Access widths do not establish endianness, atomicity, or individual byte-write ordering. Where shared declarations are absent, a value’s 32-bit consumption does not independently prove the backing object’s declared width.

Repeated accesses remain separate events. Calls, concurrent activity, memory-mapped behavior, and aliasing can make fresh reads differ. A retained sample is not a later reread.

### Opening calls and argument-derived stores

Four indirect calls precede the first explicit store:

1. A call receiving \(2A\) and the incoming implicit 32-bit value shifted left by four.
2. A call without explicit arguments.
3. A call receiving \(2A\) in both explicit positions.
4. Another call without explicit arguments.

The first target depends on incoming control state. No purity or shared-state preservation follows from ignored results.

Let \(H\) be the low 16 bits of the incoming implicit signed halfword shifted left by five. The next 18 halfword stores occur without intervening calls:

| Ordered group | Destinations, in order | Stored values |
|---|---|---|
| Opening two stores | \(2A\), then \(A\) | \(V\), then \(H\) |
| First scaled pair | \(128A\), then \(64A\) | \(V\), then \(H\) |
| Three further pairs | \(128A\), then \(64A\), repeated three times | \(V\), then low 16 bits of \(128A\) |
| Four final pairs | \(128A\), then \(64A\), repeated four times | Zero, then low 16 bits of \(128A\) |

Aliasing may combine destinations. Acceptance must preserve the ordered accesses, not merely final memory contents.

### Three address-seed samples

After those stores, the address seed is read **three separate times**, in this order:

- The first sample is retained for the final four clearing stores.
- The second sample constructs the second clearing destination.
- The third sample constructs the first clearing destination.

All three reads precede all six stores. If their sampled values are \(S_1,S_2,S_3\), the six halfword zero-store destinations are:

| Store order | Destination |
|---|---:|
| 1 | \(64S_3\) |
| 2 | \(32S_2\) |
| 3 | \(2^{20}S_1\) |
| 4 | \(2^{19}S_1\) |
| 5 | \(2^{20}S_1\) |
| 6 | \(2^{19}S_1\) |

There is no intervening indirect call in this read/store group. That does not establish identical samples. Collapsing the reads requires an additional stability and read-side-effect assumption absent from the evidence.

### Five reset-slot assignments

The reset slot receives five explicit zero assignments. Its declaration does not independently establish store width.

| Assignment | Position and surrounding activity |
|---|---|
| First | Immediately after the six seed-derived stores. Four calls follow: an all-zero four-argument call, a no-explicit-argument call, a two-zero-argument call, and another no-explicit-argument call. |
| Second | After those four calls. Eight calls follow; consumed results feed later arguments, including a left shift by eight and repeated result arguments. |
| Third | After those eight calls, before the long result-derived halfword phase. |
| Fourth | After that phase’s final clearing stores at two alternating scaled destinations. Fourteen calls follow, arranged as seven call pairs, before twelve explicit halfword zero stores at numeric address zero. |
| Fifth | After the twelve address-zero stores and before a four-call result-producing chain leading to a halfword zero-store pair. |

These assignments do not guarantee that the slot remains zero across calls or aliasing accesses.

### Result-derived halfword phase

Between the third and fourth reset assignments, call-result halves and retained values determine halfword destinations and call arguments.

Established access patterns include:

- Bases formed from a result’s high 32 bits shifted left by 16.
- Writes at a base, twice a base, and an adjusted base.
- Adjusted destinations of the form
  \[
  B+((B\mathbin{\&}\text{0x00FFFFFF})\gg14).
  \]
- Destinations combining a later call result with \(256B\).
- Stored zeros, truncated shifted addresses, and retained halfwords from preceding groups.

Under 32-bit bit-vector arithmetic, a base shifted left by 16 has sixteen low zero bits. Several subsequent shifted-base halfword values therefore reduce to zero. The store events remain required.

The phase ends with further halfword writes through retained and reduced bases, followed by four zero stores alternating between two destinations scaled from an unsigned upper-half extraction. No record size, allocation boundary, or bulk-clear equivalence is established.

After the fifth reset assignment, four calls produce an ordinary returned destination, followed by halfword zero stores at twice that address and at the address itself.

Four further call pairs expose secondary-channel destinations. Each pair is followed by zero stores at twice its destination and at its destination. The first three groups repeat this store pair twice; the fourth performs it once. The first auxiliary-slot zero assignment follows.

### Byte selectors and word fields

The subsequent activity interleaves indirect calls, byte-selected writes, and computed word accesses.

A common selector operation reads an unsigned byte, zero-extends it, and writes one byte at the selector value plus 17. Such destinations range from numeric address 17 through 272. This is not a full-pointer load.

Selector sources include scaled addresses plus one. Many are reread after calls; the destination must be selected from the fresh byte, not a previous sample.

Word stores commonly use a displacement of 20 with numeric scales including four, eight, and sixteen, as well as larger scales. Stored values include zeros, scaled results, retained values, and memory samples. Other visible layouts include:

- Word reads at a computed base and base plus four.
- A derived address twelve bytes beyond a word base passed to calls.
- Paired byte stores at retained bases plus 17 and plus one.
- A byte store at a computed base plus 28.
- Byte value 8, then byte value 5, at one retained base plus 17, separated by calls.

These offsets establish individual accesses, not a complete object layout.

### Shared-access chronology during the byte and word phases

The following boundaries distinguish fresh shared reads from retained samples.

#### First auxiliary assignment and first pointer sample

The **first auxiliary zero assignment** follows the final secondary-channel halfword pair. Its expression is zero-valued before any intervening call.

Many selector updates and calls follow before the **first pointer-slot read**. This sample is consumed as a 32-bit address value and immediately receives a byte zero store at sample plus 17. It is not restricted to the byte-selector destination range.

The retained pointer sample then crosses calls and participates in call arguments. After a selected-byte update and further calls, a fresh selector byte is read at twice that retained sample plus one; zero is written at the selected address plus 17. This is not another pointer-slot read.

#### First auxiliary read

Later, following computed word and byte activity, the **first auxiliary-slot read** occurs immediately after a word store whose destination uses a paired result’s high half.

That sample is retained across seven indirect calls. A subsequent word store writes the retained sample shifted left by five at four times the last relevant call result plus 20.

This read precedes the second auxiliary zero assignment. Its value cannot be inferred from the earlier zero assignment because many calls and memory operations intervene.

#### First and second fixed-word reads

Later still, a retained word base is read and shifted left by ten, and byte value 8 is stored at that base plus 17.

The **first fixed-word read** then supplies the second argument of the next indirect call. That call and four further calls precede the byte store of 5 at the same retained base plus 17.

The **second fixed-word read** supplies the second argument of the call immediately following the byte-5 store. Its first argument derives from the preceding call result shifted left by two. Four further calls follow.

These are distinct samples separated by calls and the byte transition. Reusing the first sample for the second call is unsupported.

#### Second auxiliary assignment and second auxiliary read

Further calls and computed memory activity precede the **second auxiliary zero assignment**.

Five calls then occur, beginning with four zero arguments. A word zero is stored at four times the resulting value plus 20. Only then does the **second auxiliary-slot read** occur.

This second sample is retained:

- Across five calls before a byte store using its low eight bits.
- As call input shifted left by two and logically right by six.
- Through later calls before a byte store using the low eight bits of its logical right shift by 22.

The sample is not established as zero: five calls intervene between its zero assignment and its read.

#### Second and third pointer samples

The **second pointer-slot read** occurs after the five calls following the second auxiliary read. A byte store at this fresh pointer sample plus 17 receives the auxiliary sample’s low eight bits.

Nine calls follow, including calls consuming shifted forms of the retained auxiliary sample. The **third pointer-slot read** then supplies a fresh destination base. A byte store at this third sample plus 17 receives the low eight bits of the retained auxiliary sample shifted right by 22.

The third pointer sample remains retained across five more calls. A word is then read at 64 times that sample. Let this word be \(W\). The next explicit word store writes \(W\) at \(4W+20\).

Neither the second nor third pointer read can be replaced by the first. The third sample, not the second, determines the scaled word-read address.

#### Third auxiliary read and third fixed-word read

Immediately after the store at \(4W+20\), the **third auxiliary-slot read** constructs a retained destination base by multiplication by \(2^{25}\).

Five calls intervene before a word store writes the retained \(W\) at that destination base plus 20. Later changes to the auxiliary slot do not change this already-constructed destination.

After further calls and byte updates, the **third fixed-word read** supplies a word store at eight times a fresh call result plus 20.

A subsequent, separate word read uses a computed address:
\[
\text{0x44}+((Q\mathbin{\&}\text{0x3FFFFFFF})\gg20),
\]
where \(Q\) is the retained result used for the preceding scaled destination. Its value is copied to another computed word destination after intervening calls. This is a computed-address read, not a fourth syntactically fixed-word reference; its address can nevertheless equal 0x44 when the added term is zero.

### Shifted shared assignment and terminal loop

Later, an unsigned 32-bit call result shifted right by 18 is assigned to the shifted-result slot. The assigned numeric value is between zero and 16383. Calls follow immediately, so this bounds the assignment, not later shared contents.

Subsequent activity includes fresh selector reads at numeric address one, byte zero stores, and result-derived word stores.

Immediately before the terminal loop, a call result shifted left by two is retained as \(X\). An unsigned byte is read at address one, and the low byte of \(X\) is written at selector plus 17.

Each loop iteration contains:

- Five indirect calls, beginning with arguments containing the current shifted result and the preceding selector shifted left by 18.
- A fresh selector-byte read at address one.
- A byte store at selector plus 17.
- Five further calls, beginning with the preceding group’s result shifted left by two.

The first iteration’s byte value is the low eight bits of \(X\gg22\). The retained value supplying this store is then explicitly replaced with zero; subsequent iterations therefore explicitly store zero.

The last call of each iteration supplies the shifted result for the next iteration. The fresh selector also becomes input to the next iteration. No exit condition appears.

## Side effects

Visible effects extend beyond the nominal pointed-to halfword:

- Numerically scaled input-address writes.
- Shared reads and assignments with distinct sampling boundaries.
- Result-derived byte, halfword, and word accesses.
- Unguarded address-zero halfword stores.
- Low-address selectors and fixed or computed word reads.
- Indirect calls throughout the finite prefix and infinite loop.

No locking, rollback, transaction boundary, or checked recovery path is visible. Concurrency safety, reentrancy, access atomicity, and device semantics are **documented_only**.

Dependencies may alter globals, selectors, destinations, memory ownership, or control flow. No preservation assumption is part of this contract.

## Dependencies

The only supplied opaque function identity is **F-d9f2bd2d6c22**. No opaque IDs resolve its indirect callees. Those dependencies remain **documented_only** rather than receiving invented identities or application roles.

Visible dependency interfaces include zero through four explicit 32-bit arguments, ignored results, consumed 32-bit results, paired low/high results, and secondary result channels. Hidden arguments, clobbers, errors, memory management, and normal return are unresolved.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering.** With \(H=96\) and \(V=\text{0xBEEF}\), preserve all 18 stores, including four \(V\) writes followed by four zero writes at \(128A\), interleaved with the specified \(64A\) stores.

2. **Distinct seed samples.** If the three seed reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1048576, 524288, 1048576, and 524288. One shared sample cannot reproduce this trace.

3. **Address truncation.** Under bit-vector arithmetic, \(A=\text{0x00010002}\) gives low 16 bits of \(128A\) equal to 0x0100.

4. **Retained first auxiliary sample.** If its first read yields 3, the later designated word store receives 96 even if an intervening call changes the auxiliary slot to 9.

5. **Fresh pointer destinations.** If the second and third pointer reads yield 0x100 and 0x200, their byte destinations are 0x111 and 0x211. The later word read uses address 0x8000 from the retained third sample.

6. **Third auxiliary destination.** Under bit-vector arithmetic, a third auxiliary sample of 1 constructs destination 0x02000014. The stored value is the retained \(W\), despite intervening calls.

7. **Fresh fixed-word samples.** Different values observed at the first two fixed-word reads must reach their respective call arguments. The third fixed-word sample supplies the later word store, not either earlier sample.

8. **Unsigned selector.** A selector byte of 0xFE selects numeric destination 271. A later reread may select another destination.

9. **Terminal transition.** If \(X=\text{0xFFC00000}\), the first loop store writes 0xFF; subsequent loop stores explicitly write zero.

10. **Inaccessible address.** An inaccessible computed destination has no specified checked-error return. Replacing the access with a successful no-op does not preserve the represented behavior.

## Uncertainties

The following remain **documented_only**:

- Application purpose and correctness of the represented function boundary.
- Exact signed-overflow and shift semantics.
- Shared declarations, ambiguous store widths, and overlap relationships.
- Endianness, alignment, atomicity, permissions, and memory-map validity.
- Dependency identities, hidden inputs, clobbers, errors, ownership, and termination.
- Effects of omitted regions on reconstruction confidence.
- Whether the unconditional loop accurately represents executable behavior.
- A safe finite host-memory setup supporting the entire trace.

No shared-location stability, non-aliasing, or ordinary-memory assumption is silently added.

## Evidence

**Established static evidence:** explicit calls and memory operations; the 18 initial halfword stores; three seed reads before six clearing stores; five reset-slot zero assignments; two auxiliary zero assignments and three auxiliary reads; three pointer-slot reads; three fixed-word references; retained-value propagation; and the unconditional terminal loop.

**Inferred intent:** clearing or initialization followed by continuing updates. Acceptance does not depend on this interpretation.

**Evidence limits:** the supplied representation reports omitted unreachable regions and overlapping shared symbols, and exposes incomplete incoming-state and secondary-channel information. It does not establish a complete ABI, dependency contract, or memory model.

No runtime tests have been performed. All acceptance examples are conditional consequences of the static representation.
