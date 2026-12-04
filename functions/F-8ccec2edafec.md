<!-- Trusted provenance: F-8ccec2edafec; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8ccec2edafec

## Purpose

F-8ccec2edafec defines an interaction with memory, unresolved dependencies, and implicit execution state. It has no represented normal return. If execution reaches its terminal repetition and every subsequent call and memory access completes, execution continues indefinitely.

**Established static evidence:** byte, halfword, and word accesses occur at numerically computed addresses; dependency calls separate many accesses; several symbolic globals are explicitly cleared; the final repetition has no exit condition.

**Inferred intent:** some regions resemble clearing or staged state manipulation. No application, device, protocol, or service identity is established.

**Contract coverage:** this document specifies the relationships expressly described below. It is not a complete interaction trace. In particular, some intervening call sequences, computed halfword phases, and middle-region word-state transitions are summarized rather than exhaustively ordered. Their omitted details are **documented_only**, not permission to remove or reorder the corresponding implementation operations. Acceptance examples cover the stated relationships, not whole-function equivalence.

## Interface

### Explicit inputs

| Input | Represented width | Meaning at this boundary |
|---|---:|---|
| First argument | 32 bits | Integer shifted left by 12 for both displayed arguments of the first call. |
| Second argument | 32 bits | Integer doubled to obtain the first byte-write address. |
| Third argument | 32-bit address representation | Address of nominally 16-bit storage, also used as a numeric value in scaling and shifts. |
| Fourth argument | 16 bits | Uninterpreted halfword payload used in early stores. |

Below, **P** denotes the third argument’s numeric address, and **H** denotes the fourth argument’s bit pattern. These are specification labels.

P is not established as a bounded output buffer. Address factors such as 64 and 128 multiply P itself; they are not offsets from P. No length or accessible address range accompanies any argument.

### Implicit inputs and outputs

Additional consumed state includes:

- An incoming byte with no represented initialization.
- An additional incoming machine value.
- Incoming control-flow state determining the first indirect target.
- Dependency results, including apparent 64-bit results and additional output channels.
- Global, absolute-address, selector, and computed-address memory contents.

The four explicit arguments are insufficient to predict the interaction.

There is no explicit return value, success indicator, error code, or completion notification. Observable outputs are writes, dependency invocations and arguments, and continued execution.

### Widths and arithmetic

The representation distinguishes 8-bit, 16-bit, and 32-bit accesses. Apparent 64-bit dependency results are sometimes separated into low and high 32-bit portions.

Narrow stores retain the low 8 or 16 bits. Unsigned right shifts zero-fill. For example, narrowing a left shift by 16 to a halfword produces zero under the represented fixed-width interpretation.

Signed left shifts and signed multiplication do not independently establish portable overflow semantics. Examples involving overflow, address wrapping, or chained shifts are conditional on 32-bit machine arithmetic retaining the low 32 bits. Endianness, alignment requirements, and fault behavior are unknown.

### Opaque global labels

| Label | Visible role |
|---|---|
| **G-01** | Initial global-derived halfword clearing addresses. Reads are represented as 32-bit integers. |
| **G-02** | Repeated explicit zero assignments during early and middle phases. |
| **G-03** | Initially cleared, later captured and reloaded in distinct streams. Its visible uses are word-valued. |
| **G-04** | Directly read to form byte-write addresses and, from a captured value, a factor-64 word-read address. |
| **G-05** | Receives an unsigned dependency result shifted right by 18. |

These labels distinguish symbolic access streams, not proven independent objects. Exact storage extents and overlap remain unresolved. In particular, conversion of G-04 to a 32-bit calculation does **not** establish that its underlying read is an unsigned-byte access.

## Behavior

### Entry and initial dependency propagation

The first visible effect is an 8-bit store at twice the second argument. Its payload is the uninitialized-at-this-boundary incoming byte. This precedes any dependency invocation; no validation is represented.

The first dependency target depends on incoming control-flow state. Its two displayed arguments are identical: the first explicit argument shifted left by 12.

Long call sequences follow. Selected 32-bit results are shifted left by two and supplied to later calls. Most intervening calls have no displayed arguments; this does not establish that they lack implicit inputs or side effects.

A later selected result determines another byte-write address by a left shift of three. The same incoming byte is stored there before a call receiving that selected result shifted left by 14 in both displayed argument positions.

Further calls precede the P-derived halfword phase. Exact identities and complete ordering of these initial call chains are not enumerated here.

### P-derived halfword writes

Calls preceding these stores receive shifted forms of P and of the additional incoming machine value. The represented address aliases remain based on P.

The halfword interaction has the following ordered groups:

| Group | Required halfword effects |
|---|---|
| Opening | H at twice P, then the low 16 bits of P shifted left by 15 at P. |
| First scaled pair | H at 128P, then the same shift-by-15 halfword at 64P. |
| Next three pairs | Each pair writes H at 128P, then the low 16 bits of P shifted left by seven at 64P. |
| Final four pairs | Each pair writes zero at 128P, then the shift-by-seven halfword at 64P. |

Repeated stores remain distinct represented events. Address aliasing, including aliasing caused by wrapping, does not by itself eliminate any event.

### G-01 read streams and early clearing

Three successive G-01 evaluations serve different purposes:

1. An initial 32-bit snapshot is retained for the large-factor clearing pairs.
2. A subsequent evaluation supplies a factor-32 destination.
3. Another evaluation supplies a factor-64 destination.

The factor-64 halfword is cleared first, followed by the factor-32 halfword. Next, using the **initial snapshot**, the function clears the factor-1048576 destination and then the factor-524288 destination. That large-factor pair occurs twice.

No dependency call is represented between these reads and stores. Nevertheless, this description distinguishes the evaluations rather than asserting that separate memory reads must always agree.

G-02 is then assigned zero. Calls with zero arguments or zero-valued displayed payloads follow. Another G-02 clearing precedes a call sequence that propagates selected results through four-argument boundaries. A further clearing precedes the apparent-wide-result phases.

The zero assignments establish values only at their respective points. They do not constrain intervening dependency behavior.

### Computed halfword phases

Six successive principal bases are formed from selected high 32-bit result portions shifted left by 16. Each is a separate captured value, even when arithmetic makes particular payloads equal.

A recurring secondary address is the current base plus its low 24 bits shifted right by 14.

The first base produces four ordered halfword stores: zero at twice the base; zero at the secondary address; the low halfword of the base shifted left by two at twice the base again; and the low halfword of the base shifted left by eight at the base.

After intervening calls, the second base produces another four-store group. Twice the base receives zero, the secondary address receives the retained shift-by-eight halfword from the first group, twice the base receives zero again, and the base receives its own shift-by-eight halfword.

The remaining four base groups share a broader relationship:

- A store at twice the current base precedes a store at its secondary address.
- The secondary-address payload is retained from the preceding group.
- Calls then receive the current base and produce a further result.
- A halfword store at that result plus 256 times the base precedes another at 256 times the base itself.

For the third base, the initial twice-base payload is the base’s low halfword. Its result-plus-scaled-base payload is obtained by masking the base to 30 low bits, shifting right by 20, then left by 15 and narrowing to 16 bits. The scaled-base-only payload is the base shifted left by eight and narrowed.

For the fourth through sixth bases, the initial twice-base payload and the result-plus-scaled-base payload are zero. The scaled-base-only payload uses a left shift by ten for the fourth base and by eight for the fifth and sixth.

Under low-32-bit arithmetic, each principal base has its low 16 bits clear. Consequently, several retained and shifted halfword payloads are zero. This does not make their destination calculations or repeated writes disappear.

After the sixth group, additional halfword writes use:

- A reduced address obtained from the sixth base’s low 24 bits shifted right by eight.
- The low halfword of the latest result.
- Twice the sixth base and the sixth base itself, including repeated stores.

Finally, the sixth base shifted unsigned-right by 16 supplies two clearing destinations, scaled by 8388608 and 4194304. The first destination is cleared before the second; that pair is repeated. G-02 is cleared afterward.

The complete arguments and ordering of all calls between these groups, and the full additional halfword trace after the sixth group, are **documented_only** here.

### Explicit-zero and additional-output phases

The next region starts with explicitly zero-valued intermediates. Under literal numeric-address interpretation, its twelve halfword stores target address zero and carry zero. No null-address exception or special handling is represented. G-02 is then cleared again.

A later call sequence returns a pointer-derived value. Halfwords at twice that numeric address and at the address itself are cleared, in that order.

Four subsequent call pairs expose additional pointer-valued outputs. For each of the first three outputs, the doubled-address/base-address clearing pair occurs twice. For the fourth, the pair occurs once. These are separate output channels; their addresses need not agree.

G-03 is next explicitly assigned zero. This begins the first G-03 stream described below.

### Byte-selected accesses and middle word state

A substantial middle region interleaves calls, byte reads, byte writes, word reads, and word writes.

For an **actual unsigned-byte selector**, its value plus 17 supplies a byte-write address. Only these byte-derived destinations are bounded by 17 through 272. Payloads include zero, low bytes of shifted results, low bytes of words, and narrowed unsigned-right-shifted values.

Selector sources include computed addresses with a one-byte displacement. Some are read again after calls. A later read is not a reuse of an earlier selector merely because the address expression is unchanged.

Other recurring access relationships include:

- A word read at a four-byte displacement supplies a byte payload.
- A selector reached through a factor-1024 address supplies the destination for that payload.
- Word destinations use factors including four and sixteen, followed by a 20-byte displacement.
- Captured word values survive calls and are later stored or used for address derivation.
- A word through a captured pointer is scaled to derive later state.

The representation does not establish the relative evaluation order of independent read operands within one compound expression. Both required reads precede the resulting store.

An early portion of this region also reads G-04 directly, converts the obtained value for numeric address calculation, and writes zero at that value plus 17. This is **not** established as a byte-selector operation.

The complete middle-region selector sequence, word-state transitions, and interleaved call trace are **documented_only**. The relationships above do not claim exhaustive ordering throughout that region.

### Distinct G-03 snapshots and G-04 reloads

Three G-03 reads must remain distinct:

| Snapshot | Capture point | Later use |
|---|---|---|
| **G-03-A** | After preceding word-state writes, before another call sequence | Shifted left by five for a word store at a later result-derived factor-four-plus-20 address. |
| **G-03-B** | After a second explicit G-03 clearing, intervening calls, and a result-derived word clearing | Supplies byte payloads and shifted dependency arguments across further calls. |
| **G-03-C** | After later G-04-derived word processing | Multiplied by 33554432 to retain a separate destination base for a word store after calls. |

G-03-A is not a constant-zero substitute for the first clearing. Likewise, G-03-B is not guaranteed zero merely because its capture follows the second clearing: calls intervene. G-03-C is a fresh read, not a reuse of either earlier snapshot.

The later G-04 interaction is ordered as follows:

- After G-03-B has been captured and calls have occurred, a fresh G-04 evaluation supplies a direct address-plus-17 byte destination. The payload is G-03-B’s low byte.
- More calls occur.
- Another fresh G-04 evaluation is captured separately. Its value plus 17 receives the low byte of G-03-B shifted unsigned-right by 22.
- More calls occur before a 32-bit word is read at 64 times that **captured G-04 value**.

That word supplies both a value and an address component: it is stored at four times itself plus 20. G-03-C is then read and scaled. Following another call sequence, the same retained word is stored at the G-03-C-derived base plus 20.

Thus, the later byte destination uses a fresh G-04 evaluation, while the factor-64 word read uses that evaluation’s captured value across calls. Neither is an unsigned-byte selector read. G-04’s underlying width, conversion behavior, and overlap with other globals remain unresolved.

### Absolute reads and record-shaped accesses

The function separately reads a 32-bit word at absolute numeric address 68 on multiple occasions:

- Following a byte assignment of eight at a captured pointer plus 17, one read supplies a dependency argument.
- After calls and a byte assignment of five to that represented field, another read supplies a later dependency argument.
- Substantially later, a fresh read supplies a word store at eight times a selected result plus 20.

These reads are not one cached absolute value. Dependencies intervene.

After the last of those accesses, another word is read at address 68 plus an unsigned offset formed by masking a selected result to 30 bits and shifting right by 20. That read supplies a separate result-derived factor-four-plus-20 word store.

Other late accesses read apparent record words at offsets zero and four. A dependency receives an address 12 bytes into such a record. Calls separate a selector-directed payload write from a later selector reload and write. These facts establish access shapes, not record ownership, size, or semantic field names.

### Late state and terminal repetition

A selected unsigned 32-bit result is shifted right by 18 and stored in G-05. The stored value is in 0 through 16383 and is passed to subsequent dependencies.

Further selector writes and word-state operations precede the terminal repetition. These include zero-valued stores and pairs of word-state writes separated by calls. Their complete trace is **documented_only**.

Immediately before repetition, a selected result shifted left by two supplies a retained 32-bit value. A selector is read from numeric address one, and the retained value’s low byte is written at selector plus 17.

Each terminal iteration contains:

- A call receiving the current shifted value and the previously captured selector shifted left by 18, followed by four further calls.
- A fresh unsigned-byte read at numeric address one.
- A byte write at that fresh selector plus 17.
- A call receiving the selected result of the preceding five-call sequence shifted left by two, followed by four further calls.
- Derivation of the next current value from the last result shifted left by two.

The iteration’s byte payload is the low byte of a separate retained value shifted unsigned-right by 22. That retained value initially equals the pre-repetition shifted value. At the end of the first iteration it becomes zero and remains zero in subsequent represented iterations.

There is no exit condition. Constant later payloads do not eliminate calls or fresh selector reads.

## Side effects

Direct writes are not confined to P or any established object. They may alias globals, dependency-visible storage, or each other.

The expressly ordered groups above retain repeated stores and distinguish captures from reloads. No blanket preservation claim is made for portions whose complete trace is marked **documented_only**.

No allocation, release, ownership transfer, pointer retention policy, or lifetime guarantee is established. Dependencies may change globals or other memory; their preservation must not be assumed.

No rollback or recovery path is represented. Earlier effects may remain if a later access or dependency fails. Atomicity, concurrency safety, reentrancy, and interrupt safety are unknown.

## Dependencies

**F-DEP-01** denotes the unresolved indirect-call boundaries collectively. It is a documentation-only opaque identifier, not evidence that the call sites share one target.

These boundaries include calls with zero through four displayed arguments, apparent 32-bit and 64-bit results, and additional output channels. Target selection uses incoming control-flow state or embedded control-flow references.

All dependency semantics are **documented_only**: termination, failures, memory effects, global preservation, ownership, allocation, release, and argument retention are unknown.

Successful continuation requires valid executable targets and suitable mappings for every reached access. The explicit arguments cannot establish those prerequisites.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Entry order:** if the doubled second-argument address is writable, the incoming byte is stored before the first dependency call.

2. **First payload:** with first argument one and the represented shift interpretation, both displayed first-call arguments are 4096.

3. **Halfword narrowing:** P shifted left by 15 contributes halfword zero when P is even and 32768 when P is odd. Destination validity is a separate condition.

4. **Large-factor clearing:** if the initial G-01 snapshot is two, the retained-snapshot clearing pair targets numeric addresses 2097152 and 1048576, in that order, twice. Later G-01 evaluations do not replace that snapshot.

5. **Actual selector bound:** an unsigned-byte selector of 255 produces destination 272. A direct G-04 value of 1000 instead produces destination 1017, if that value is representable by the unresolved G-04 access and conversion.

6. **Separated G-03 streams:** if G-03-A is three and G-03-B later becomes seven through intervening effects, the earlier snapshot-derived word payload is 96; the later low-byte payload is seven.

7. **Captured G-04 address:** if the later captured G-04 value is nine, the factor-64 word read uses address 576 even if a dependency subsequently changes G-04.

8. **Fresh destination stream:** G-03-C equal to one produces destination 33554452 for its described later word store under nonwrapping arithmetic. G-03-B does not determine that destination.

9. **Separate absolute reads:** if address 68 changes between the described call-separated reads, each use takes its own read value.

10. **Terminal behavior:** if all terminal calls return and accesses succeed, execution never returns. After the first iteration, the retained-value-derived byte payload is zero, while fresh reads and calls continue.

## Uncertainties

The following remain **documented_only**:

- Function-boundary and calling-convention accuracy.
- Origins of implicit incoming values.
- Dependency identities and contracts.
- Signed overflow, address wrapping, alignment, and endianness.
- Global storage widths beyond represented access evidence, and all unresolved overlaps.
- Whether apparent wide results are scalar returns or multiple register outputs.
- Mapping and meaning of small, absolute, and heavily scaled addresses.
- Whether repeated writes reach ordinary memory or externally observable mapped state.
- Ownership, lifetime, and retention.
- Reachability of the terminal repetition in a valid environment.
- Complete ordering and arguments in the explicitly non-exhaustive trace regions.

Annotations about omitted unreachable regions and overlapping symbols are not independent proof of reachability or object layout.

## Evidence

This contract derives from the supplied static representation only. No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.

Static evidence supports the described widths, arithmetic relationships, selected access orderings, separate global snapshots and reloads, direct-global versus byte-selector distinction, absolute reads, explicit global writes, and unconditional repetition.

Application intent and successful execution are not established. No snapshot hash or independently verified provenance is asserted.
