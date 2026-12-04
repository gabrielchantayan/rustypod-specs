<!-- Trusted provenance: F-ee01f3cedd7a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ee01f3cedd7a

## Purpose

F-ee01f3cedd7a performs a long, ordered sequence of indirect calls, shared-state observations, and memory updates, followed by unconditional repetition. No normal return is visible.

**Established static evidence:** the supplied representation establishes access widths, address relationships, data dependencies, and ordering along its represented execution path.

**Inferred intent:** repeated clears and paired writes resemble initialization or control-state programming. No particular device, protocol, or application purpose is established.

**documented_only:** calling-convention details, dependency semantics, storage validity, and the relationship between the represented path and actual executable behavior remain unresolved.

Every later effect described here is conditional on preceding calls returning and preceding accesses completing.

## Interface

### Explicit inputs

| Argument position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit consumption is visible. |
| Second | 32-bit opaque value | No explicit consumption is visible. |
| Third | Pointer-sized value in a represented 32-bit address space, nominally addressing a signed 16-bit element | Supplies a writable address and numeric operands for address generation and calls. |
| Fourth | 16-bit opaque value | Supplies initial halfword-store payloads. |

The third argument is not established as an array interface. Most derived destinations multiply its numeric address rather than add element offsets.

There is no visible length, capacity, status-output argument, or explicit execution context.

### Implicit inputs

The routine additionally consumes:

- Incoming control-address state used to construct the first indirect target.
- An incoming 32-bit value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for initial stores.
- Secondary result channels subsequently interpreted as values or addresses.

The four explicit arguments therefore do not establish a complete standalone invocation interface. Required incoming execution state and the actual calling convention are **documented_only**.

### Outputs, completion, and preconditions

Observable outputs are memory writes, shared-state changes, dependency-call arguments, and continuing interactions in the terminal loop. No ordinary return value, completion status, or cancellation acknowledgement is visible.

For any execution prefix to complete:

- Reached indirect targets must be executable under the actual calling convention.
- Reached addresses must permit their represented access widths.
- Applicable alignment requirements must hold.
- Result-derived addresses must remain valid when used.

A writable two-byte object at the third argument is insufficient. Numerically scaled destinations and low numeric addresses are also accessed. No visible validation establishes these preconditions.

## Behavior

### Widths and descriptive notation

This contract uses these independent specification labels:

- **A:** the numeric address supplied by the third argument.
- **Shared base:** the shared value read three times before the first shared-base clearing sequence.
- **Reset state:** the location explicitly cleared at five phase boundaries.
- **Auxiliary state:** the shared location initially assigned zero, later sampled, explicitly cleared again, and sampled twice more.
- **Destination base:** another shared value freshly read at three distinct points.
- **Supervisor state:** the location assigned a logically shifted dependency result.

These labels do not establish hardware roles, object boundaries, or disjoint storage.

Addresses and ordinary result values are represented with 32-bit arithmetic. Memory accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented as 64-bit carriers split into lower and upper 32-bit halves.

A halfword write retains the low 16 payload bits; a byte write retains the low eight. Unsigned byte reads produce values from zero through 255.

Address formulas describe represented 32-bit bit-pattern relationships, not unbounded arithmetic. Exact signed-overflow and signed-left-shift semantics are **documented_only**. No saturation behavior is established. Byte order and architectural alignment requirements are also unresolved.

### Initial calls and caller-derived halfword writes

Four indirect calls precede the first explicit store:

1. A two-argument call receives twice A and the implicit incoming 32-bit value shifted left by four.
2. A call has no represented explicit arguments.
3. A two-argument call receives twice A in both positions.
4. Another call has no represented explicit arguments.

The following 18 halfword writes occur without intervening represented calls:

- The fourth argument is written at twice A.
- The narrowed, left-by-five shifted implicit 16-bit input is written at A.
- Eight ordered pairs follow, each writing first at 128 times A and then at 64 times A.

The first four writes at 128 times A contain the fourth argument; the remaining four contain zero. The first write at 64 times A contains the shifted implicit input; its remaining seven writes contain the low 16 bits of A shifted left by seven.

Repeated writes are separate events, including when addresses alias or payloads repeat.

### Three shared-base reads and six clears

After those initial stores, shared base is read **three times before any of the following six stores**:

| Read order | Captured value’s use |
|---|---|
| First | Retained for the final four stores. |
| Second | Determines the second store’s destination. |
| Third | Determines the first store’s destination. |

The six halfword-zero stores then occur in this order:

| Store order | Numeric destination |
|---|---|
| First | 64 times the third observed value |
| Second | 32 times the second observed value |
| Third | 1,048,576 times the first observed value |
| Fourth | 524,288 times the first observed value |
| Fifth | 1,048,576 times the first observed value |
| Sixth | 524,288 times the first observed value |

There is no established common snapshot. Even without intervening calls, distinct shared reads must remain distinct observations. Conversely, the last four stores use the first captured value rather than rereading shared base.

### Preparation and the five reset-state clears

The complete ordered set of explicit reset-state clear events is:

1. **After shared-base clearing:** immediately after the six stores above.
2. **Between preparation sequences:** after a four-zero-argument call and a no-explicit-argument call, followed by a two-zero-argument call and another no-explicit-argument call.
3. **Before return-derived halfword programming:** after the next preparation sequence, which shifts and forwards dependency results through further calls.
4. **After return-derived halfword programming:** after that phase’s final halfword-clearing sequence.
5. **After locally zero-derived halfword stores:** after the later block of 12 halfword-zero writes at numeric address zero.

These are five explicit stores, not inferred dependency effects. Their ordering is established even though reset-state access width and symbolic storage boundaries are not independently settled.

The preparation calls do not visibly interpret results as success flags, error codes, bounds, or null checks. A clear does not establish that reset state remains zero across subsequent calls or aliasing writes.

### Return-derived halfword programming

This phase repeatedly derives a 32-bit address-like quantity by shifting an upper 32-bit result half left by 16. Six successive such quantities participate in direct halfword programming, separated by dependency sequences that receive result halves, shifted values, and earlier results.

For each such quantity, its low 16 bits are zero under the represented bit-pattern model. Relevant destinations include:

- Twice the quantity.
- The quantity itself.
- The quantity plus its low 24 bits logically shifted right by 14.
- A dependency return plus 256 times the quantity.
- Separately, 256 times the quantity.

The first two groups each make four direct halfword writes: twice the derived quantity, the low-24-bit-offset destination, twice the quantity again, and the quantity itself. Their payloads narrow to zero under the represented width model.

Each of the following four groups first writes at twice its derived quantity and at the corresponding low-24-bit-offset destination. After further calls, it writes at a return-offset destination and then at the separately scaled destination.

One return-offset write has a potentially nonzero payload: the low halfword obtained by masking a quantity to 30 bits, shifting right by 20, and shifting left by 15. Only bit 20 of the masked quantity survives into halfword bit 15. The payload is therefore either zero or 0x8000, not an intact ten-bit field. The corresponding return-offset payloads in the remaining three groups are explicitly zero.

The final group is followed by additional halfword writes using:

- A destination derived from the final quantity’s low 24 bits shifted right by eight.
- The final quantity and twice that quantity.
- The final dependency return narrowed to 16 bits as a payload.

Four final halfword-zero stores alternate between 8,388,608 and 4,194,304 times the upper 16 bits of the final derived quantity. The fourth reset-state clear follows.

### Zero-derived and returned-address clearing

A subsequent call sequence uses locally fixed zero quantities. Its resulting direct store block consists of **12 halfword-zero writes at numeric address zero**, with no represented calls between those writes. The fifth reset-state clear follows.

This is evidence of repeated address-zero accesses, not evidence that address zero is valid or harmless.

Further dependency sequences provide an ordinary result-derived address and four secondary-channel addresses. The ordinary address receives halfword-zero writes at twice its value and at its value. The first three secondary-channel addresses each receive two ordered repetitions of that pair; the fourth receives one pair.

Auxiliary state is then explicitly assigned zero through an expression whose local inputs are fixed zero. This is its initial visible assignment, not a guarantee about later observations.

### Word records and byte-selected writes

The next long phase interleaves calls with word stores and byte updates.

Word destinations include four, eight, 16, 512, and other scaled multiples of result-derived quantities, generally with a 20-byte displacement. These access formulas do not establish an array, allocated record size, or named field.

A recurring byte interaction reads an unsigned selector byte and writes at the **numeric address selector plus 17**. Such destinations range from 17 through 272 inclusive. The selector is not a full-width pointer.

Selectors are read from several distinct formulas, including scaled bases plus one. Some updates combine:

- A word read four bytes beyond a derived base.
- A selector read at 1,024 times that base advanced by eight, plus one.
- A byte write containing the low byte of the word.

Later updates may use a reread selector, a changed address formula, or a different captured quantity. They are not necessarily writes to the same location. The source does not independently settle operand-read order within every combined expression; it does establish their placement relative to surrounding calls and stores.

Additional visible structures include word reads at offsets zero and four of return-derived regions, passing an address 12 bytes beyond such a region to a dependency, direct byte writes at offsets one and 17, and a byte write 28 bytes beyond another derived base. These do not establish ownership or allocation boundaries.

### Meaningful shared-state observations

The following observations must not be collapsed into cached values.

#### Destination-base read 1

During the earlier byte/word-processing phase, destination base is freshly read. Zero is written as a byte at that observed numeric value plus 17.

The captured value is then used in call arguments across additional calls. A later selector read uses twice that captured value plus one; zero is written at the resulting selector plus 17. This selector read does not reread destination base.

#### Auxiliary-state read 1

Later in the word-processing phase, auxiliary state is read once, after a result-half-derived word store.

The observed value is retained across additional calls and then shifted left by five for a word store at four times a newly returned value plus 20. The earlier assignment of zero does not establish this read’s value.

#### Separate address-68 reads around byte values eight and five

A word is read from the beginning of a derived region and shifted left by ten. Byte value eight is then written at that region plus 17.

A **fresh word read at numeric address 68** supplies an argument to the following call sequence, together with the captured shifted region value.

After intervening calls, byte value five is written at the same captured region plus 17. A **second word read at numeric address 68** supplies an argument to the next call sequence. This is not reuse of the first address-68 observation.

#### Auxiliary-state read 2 and destination-base reads 2 and 3

Much later:

1. Auxiliary state is explicitly cleared.
2. Five indirect calls occur.
3. A word-zero store occurs at four times the latest return plus 20.
4. Auxiliary state is read again and captured.
5. Further calls occur.
6. Destination base is freshly read a second time; a byte containing the captured auxiliary value’s low eight bits is written at that observed base plus 17.

Additional calls consume that same captured auxiliary value, including shifted forms. After these calls, destination base is freshly read a **third** time. A byte containing the captured auxiliary value logically shifted right by 22 and narrowed to eight bits is written at this third observed base plus 17.

After another intervening call sequence, a word is read at **64 times the third captured destination-base value**. The routine does not reread destination base for this address. That word is written as a word at four times its own value plus 20.

#### Auxiliary-state read 3

After that self-derived word store, auxiliary state is read a third time. Its newly observed value, multiplied by 33,554,432, is captured as a destination component.

Following additional calls, the previously read word is written at that captured component plus 20. The payload still comes from the earlier word read; the destination comes from the third auxiliary-state observation.

### Late word reads and supervisor update

A **third distinct word read at numeric address 68** occurs later. Its value is stored at eight times a dependency result plus 20.

An extracted quantity subsequently determines a different word-read address: the extracted value plus 68. That read supplies another word-store payload. It is not interchangeable with any direct address-68 read, even if a particular input makes their numeric addresses equal.

Supervisor state receives a 32-bit unsigned dependency result logically shifted right by 18. The assigned numeric value lies between zero and 16,383. A subsequent right shift by 19 of the captured reduced value yields zero; it is not a reread of supervisor state.

Further selector updates and word stores precede terminal repetition. Another result is separately reduced by a logical right shift of 18; this does not constitute another visible supervisor-state assignment.

### Terminal repetition

Immediately before the unconditional loop:

- A dependency result is scaled by four.
- An unsigned selector byte is read at numeric address one.
- The scaled result’s low byte is written at selector plus 17.
- The scaled result is retained separately for extraction.

Each iteration performs five indirect calls before rereading the selector at address one. The first of those calls receives the current scaled result and the previously observed selector shifted left by 18.

The reread selector determines a byte destination at selector plus 17. Its payload is the retained extraction value logically shifted right by 22, narrowed to eight bits.

Five further calls occur, the first receiving four times the preceding call result. The final result is scaled by four for the next iteration. The retained extraction value is then explicitly set to zero.

Consequently, the first loop-body extraction store uses the initially retained scaled result; subsequent extraction stores contain zero. Calls, selector rereads, and changing loop-carried call arguments continue. There is no visible exit, iteration limit, timeout, delay requirement, or cancellation check.

## Side effects

Direct effects include byte, halfword, and word stores; byte and word reads; the three shared-base reads; five reset-state clears; three auxiliary-state reads; three destination-base reads; and separate reads at numeric address 68.

Ordering matters. Repeated stores cannot be replaced by a final-memory snapshot. Calls may observe intermediate values, change shared state, or invalidate storage. No visible barrier, locking, atomicity, interrupt-control, or reentrancy guarantee is established.

No direct allocation or release is identified. Dependency allocation, release, retention, and ownership transfer are **documented_only**. Supplying an address does not establish borrowed-storage semantics or continued validity.

There is no visible validation, rollback, exception translation, or error-status propagation. A nonreturning call prevents later effects. An inaccessible address has no specified recovery path; earlier effects may already have occurred.

## Dependencies

**F-unresolved-01** is an opaque documentation reference for the unresolved indirect-dependency collection. It does not assert a single shared target.

Established interactions include zero through four represented argument positions; shifted inputs; captured shared values; addresses; ordinary results; paired 32-bit result halves; and secondary result channels.

Individual identities, signatures, calling conventions, global-preservation rules, storage effects, ownership rules, and failure behavior are **documented_only**. Similar target-construction patterns do not prove identical targets or equivalent behavior.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

1. **Different shared-base observations.** If the three ordered reads produce one, two, and three, the six halfword-zero destinations are respectively 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. One common sampled value is not equivalent.

2. **Initial narrowing.** If A is 0x00000123, the seven later payloads at 64 times A are 0x9180. If the fourth argument is 0xABCD, the eight writes at 128 times A contain four instances of 0xABCD followed by four zeros.

3. **Reset events.** If all preceding operations complete, all five explicit reset-state clears occur at their stated boundaries. A dependency changing reset state between them does not remove any clear event.

4. **Auxiliary snapshots.** If the second auxiliary observation is nonzero despite its earlier clear, its actual value supplies the late byte payloads. A different third observation determines the later scaled word-store destination without changing the earlier captured payload.

5. **Destination-base capture.** If the second and third destination-base reads differ, the associated byte destinations may differ. Mutation after the third read does not change the later word-read address derived from that captured value.

6. **Address-68 mutation.** If intervening calls change the word at address 68, the sequences following byte values eight and five receive their respective observations. The later word store uses a third observation.

7. **Selector width and transience.** Selector 0xFE selects numeric address 271. A subsequent clear using a reread selector may target somewhere else; it does not erase the earlier write’s observability.

8. **Terminal progression.** If calls and accesses keep completing, no normal return occurs. After the first extraction store, subsequent loop extraction payloads are zero while selector reads and calls continue.

9. **Invalid access.** An inaccessible derived address does not authorize skipping the access, inventing a fallback, or reporting successful completion.

## Uncertainties

The following remain **documented_only**:

- Application purpose and hardware interpretation.
- Completeness of recovered control flow and the apparent interface.
- Implicit input state and secondary-channel conventions.
- Individual dependency identities and behavior.
- Signed arithmetic, endianness, alignment, and fault behavior.
- Exact widths of symbolically named shared locations where not independently established.
- Aliasing, overlapping storage, concurrency, timing, and reentrancy.
- Ownership, lifetime, and dependency effects on globals or storage validity.
- Operand-read ordering not independently resolved within combined expressions.

These unknowns do not weaken explicitly represented reads, captured-value relationships, or ordered clear events.

## Evidence

This contract derives from the supplied static representation, independently of the prior draft’s interpretations.

Static support includes the explicit three-read shared-base sequence, six following stores, five reset-state clear sites, three auxiliary-state observations, three destination-base observations, distinct address-68 reads, width-sensitive extraction, and unconditional terminal repetition.

Warnings concerning removed unreachable regions and overlapping symbolic globals limit confidence in recovered reachability and object boundaries. They do not establish additional behavior.

No runtime execution or runtime tests have been performed. The acceptance examples are conditional requirements derived from static evidence, not observed results.
