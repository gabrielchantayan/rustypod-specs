<!-- Trusted provenance: F-cafcd577444f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cafcd577444f

## Purpose

F-cafcd577444f performs an ordered prefix of indirect calls, shared-storage accesses, and computed-address memory writes, then enters an unconditional loop with no represented normal exit.

**Established static evidence:** explicit accesses are 8, 16, or 32 bits wide. Dependency results, incoming machine context, shared values, and unsigned byte selectors influence addresses and written values. Repeated writes and reads separated by calls are individually significant.

**Inferred intent:** some groups resemble initialization or clearing. No device protocol, reset semantics, object model, or application-level success condition is established.

This contract describes the supplied static representation. It does not guarantee memory safety, dependency termination, or successful execution of the prefix.

## Interface

### Explicit inputs

| Position | Represented width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit use |
| Second | 32 bits | No explicit use |
| Third | Pointer represented by 32-bit address arithmetic | Destination and numeric operand for additional addresses |
| Fourth | 16 bits | Value for early halfword writes |

Let **P** denote the third argument’s numeric address and **D** the fourth argument’s 16-bit pattern.

The third argument is represented as pointing to a signed halfword, but the early behavior does not read that halfword. Numeric multiplication of P constructs destinations; twice P is not P plus two bytes.

The unused first two argument positions do not establish that their incoming machine-register contents are irrelevant to unresolved dependencies.

### Implicit inputs

The represented interface also requires:

- An incoming control-link value used to form the first indirect target.
- An incoming 32-bit context value used after a left shift of four.
- An incoming signed 16-bit context value used after a left shift of five.
- Shared storage described below.
- Primary, upper-half, and secondary machine-result components from dependencies.
- Memory reached through computed addresses.

The four explicit arguments therefore do not define a complete independent calling interface.

### Neutral storage identities

These names identify distinct represented storage references, not semantic roles or guarantees of non-aliasing.

| Identity | Represented access | Role in this contract |
|---|---|---|
| **S-A** | 32-bit reads | Early address seed |
| **S-B** | Five whole-scalar zero assignments | Repeatedly cleared shared location |
| **S-C** | Word assignments and 32-bit snapshots | Separately cleared shared word |
| **S-D** | Three scalar reads, converted to 32-bit address operands | Selector-related shared value |
| **S-E** | Whole-scalar assignment of a reduced unsigned result | Late shared output |
| **S-F** | 32-bit reads at numeric address 68 | Fixed-location word |

The supplied declarations do not independently establish every shared symbol’s allocation extent or declared width. In particular, S-D is not shown as an unsigned byte read and must not inherit the byte-selector range.

### Output, completion, and preconditions

No return value or normal return is represented. Once the tail is reached, execution continues indefinitely if every call returns and every access succeeds.

A successful prefix requires executable indirect targets, compatible machine calling conventions, valid implicit context, and permission for every computed access at its actual width. Valid storage at P alone is insufficient: later stores explicitly target numeric address zero.

No validation, error status, timeout, fault translation, or recovery path is visible.

## Behavior

### Widths, arithmetic, and observation

Addresses and most arithmetic operands are represented as 32-bit quantities. Halfword and byte stores retain the low 16 and low 8 bits respectively. Word accesses are 32 bits. Some dependency results are represented as 64 bits; both lower and upper 32-bit components are subsequently consumed.

Explicit byte-selector reads are unsigned, producing values from 0 through 255. A byte-selector destination formed by adding 17 therefore lies between numeric addresses 17 and 272. This bound does not apply to S-D-derived destinations.

Signed-looking overflowing arithmetic and left shifts of negative values lack an established portable interpretation. Conclusions requiring 32-bit wraparound below are conditional on that machine-arithmetic model.

The specified ordering is the represented direct-effect order, conditional on prior operations completing. It is not a claim about hardware bus ordering, atomicity, or synchronization. Dependencies may introduce additional effects at every call boundary.

### Initial calls and argument-derived halfwords

Four indirect calls occur before the first direct write. The first receives twice P and the incoming 32-bit context shifted left by four. The third receives twice P in both explicit argument positions. The other two have no explicit arguments shown.

Let **H** be the low 16 bits of the incoming signed halfword shifted left by five, and **J** the low 16 bits of P shifted left by seven. The early halfword-write order is:

1. D at twice P, followed by H at P.
2. D at 128 times P, followed by H at 64 times P.
3. Three pairs, each writing D at 128 times P and then J at 64 times P.
4. Four pairs, each writing zero at 128 times P and then J at 64 times P.

Thus the destination 128 times P receives four D-valued writes and four zero-valued writes. Replacing these with only the final contents would omit observable operations.

Aliasing changes the resulting contents, not the represented order. No original halfword value at P is required by this sequence.

### Early seed reads and the five S-B assignments

The early clearing group contains three represented evaluations of S-A before its first store: one supplies a retained snapshot, one constructs the destination at 32 times the value read, and one constructs the destination at 64 times the value read.

The stores occur first at the latter 64-times destination, then at the separately constructed 32-times destination. Four more zero halfword stores use the retained first snapshot: 1,048,576 times it, 524,288 times it, then the same pair again.

No dependency intervenes in this group. That does not establish atomic sampling or justify merging the three shared reads, particularly with concurrent mutation or externally observable storage.

S-B receives exactly five explicit zero assignments in the represented prefix:

| Assignment | Position and following operations |
|---|---|
| **B1** | Immediately after the six seed-derived halfword stores. Followed by four calls: a four-zero-argument invocation, a no-explicit-argument invocation, a two-zero-argument invocation, and another no-explicit-argument invocation. |
| **B2** | After that four-call chain. Followed by eight calls propagating a result shifted left by eight, zero arguments, and duplicated earlier results. |
| **B3** | After the eight-call chain, before the extensive 64-bit-result propagation and result-derived halfword section. |
| **B4** | After that halfword section, including its final scaled clearing pairs. Followed by fourteen calls whose explicit numeric arguments reduce to zero from locally established zero values. |
| **B5** | After the ensuing twelve zero halfword stores at numeric address zero. Followed by a four-call chain that propagates both halves of a represented 64-bit result and obtains the next halfword destination. |

These are separate assignments, not one lasting cleared state. No explicit S-B read appears. Calls and aliased accesses may change its contents between assignments.

### Result-derived halfwords

Between B3 and B4, call chains repeatedly consume lower and upper halves of 64-bit results. Upper components shifted left by 16 form successive halfword bases.

For a base **B**, recurring destinations include twice B, B itself, and B plus the offset obtained by masking B to 24 low bits and shifting right by 14. Later groups also write at 256 times B and at that scaled address plus a separately obtained dependency result.

Values include zero, narrowed shifted bases, and halfwords retained from preceding groups. Calls separate the address preparation from some stores and separate the first stores from the scaled-destination stores. Their results and side effects must not be discarded merely because the arithmetic patterns repeat.

Under 32-bit modular arithmetic, a base formed by shifting left by 16 has a zero low halfword. Many subsequent narrowed shifted values consequently become zero. Not every extracted value does: a halfword formed by masking such a base to 30 bits, shifting right by 20, and then left by 15 can be either zero or 32,768.

The end of this section also writes through an address extracted from a base’s low 24 bits, repeats doubled-base/base writes, and performs two clearing pairs at scales of 8,388,608 and 4,194,304 times an extracted upper portion. These operations precede B4.

### Explicit zero destinations and secondary-result clearing

After B4, locally established zeros remain the address operands across the following calls; no represented result assignment replaces them. Twelve halfword writes therefore deposit zero at numeric address zero.

B5 follows those writes. Its subsequent four-call chain obtains an address at which the function clears the doubled address and then the base address.

Four more groups use secondary machine-result state as halfword addresses. The first three each perform two doubled-address/base-address clearing pairs; the fourth performs one pair. These addresses have no established allocation, alignment, extent, or ownership.

Immediately after the fourth group, S-C receives its first explicit zero assignment.

### Long selector and word-update section

The long selector section starts after the initial S-C assignment. Its early operations include a zero word store at four times a dependency result plus 20, followed later by a byte-selector read at numeric address 1 and a byte write to the selected value plus 17.

Subsequent groups interleave calls with:

- Unsigned selector reads from computed addresses.
- Writes of low bytes of computed or loaded words.
- Separate selector reads followed by zero writes.
- Word stores at scaled addresses plus 20.
- Word reads whose captured values supply later stores or calls.

Common scales include 2, 4, 16, 64, 128, 512, 1,024, and larger powers of two. These do not establish a common record layout. In particular, four times a value plus 20 and sixteen times that value plus 20 are distinct address constructions.

Selector reads repeated after calls remain separate operations. A previous selector value is not a substitute for the later read. Direct byte writes may themselves alter subsequent inputs if addresses overlap.

S-D is first read within this long section. Its captured value supplies a direct zero-byte destination at that value plus 17 and later call arguments. After intervening calls, a separate unsigned byte is read at twice the captured value plus one, and zero is written at that byte’s value plus 17. The latter operation uses a byte selector; the earlier S-D-based write does not.

Later groups include direct paired byte stores at computed base plus 17 and base plus one, and a direct byte store at a computed base plus 28.

### Complete S-C write/read and snapshot sequence

S-C’s ordered visible accesses are:

1. **Initial zero assignment:** after the final secondary-result halfword pair and before the long selector section.
2. **First snapshot:** during the subsequent word-update section, immediately after a result-derived word store. After dependency calls, the captured 32-bit value shifted left by five supplies a word store at four times a later result plus 20.
3. **Second zero assignment:** much later, after selector writes using a captured word’s low byte and its bits shifted right by 22.
4. **Second snapshot:** after intervening calls and a zero word store at four times a result plus 20. This captured value supplies later selector-related byte values and call arguments.
5. **Third snapshot:** after additional calls, two further S-D reads, a computed word read, and a word store. This new S-C read is multiplied by 33,554,432 to form a retained destination base for a later word store at that base plus 20.

The first snapshot is not re-read for its delayed shifted store. The second snapshot is likewise retained across calls: its low byte supplies one S-D-directed write, and the low byte of its unsigned right shift by 22 supplies another. Explicit call arguments include that snapshot shifted left by two and unsigned-shifted right by six.

The third snapshot is independent of the second. It must not be replaced with the earlier value or with zero from the second assignment.

### Late S-D snapshots and dependent word transfers

After S-C’s second snapshot:

- Calls occur before the **second overall S-D read**. That newly read value plus 17 is the destination for the low byte of the retained S-C snapshot.
- More calls occur before the **third overall S-D read**. That separately captured value plus 17 receives the low byte of the same S-C snapshot shifted right by 22.
- After further calls, a word is read at **64 times the third S-D snapshot**.

The last address uses the retained third snapshot, not a fourth S-D read. Conversely, the third read cannot be replaced by the second across the intervening calls.

Let **W** denote the word read at 64 times that snapshot. W is stored at four times W plus 20. S-C is then separately read to construct the destination base scaled by 33,554,432. Following another call chain, W is stored at that retained base plus 20.

No intervening dependency is assumed to preserve S-C, S-D, or the memory from which W was obtained.

### Fixed-location word and extracted-address word

S-F has three distinct visible reads:

1. After a direct byte assignment of 8 at a computed base plus 17, S-F supplies an argument to a call.
2. After intervening calls and a direct assignment of 5 at the same base plus 17, S-F is read again for another call.
3. Much later, a fresh S-F read supplies a word store at eight times a dependency result plus 20.

The intermediate byte value 8 is observable; it is not merely an overwritten implementation detail. The two nearby S-F reads cannot be cached across the intervening calls.

After the third S-F read and store, a separate word read uses an extracted address. A dependency result is masked to its low 30 bits and shifted right by 20, producing a value from 0 through 1,023. After calls, the word at that value plus 68 supplies another word store.

This computed read ranges from numeric address 68 through 1,091. It is distinct from S-F even when the extracted value happens to be zero.

### Late reduced output and infinite tail

A late unsigned dependency result is shifted right by 18 and assigned to S-E. At that assignment, the value is between 0 and 16,383. Later calls use the retained reduced value; shifting it right by a further 19 yields zero. This does not establish that S-E itself remains unchanged after calls.

Additional selector clears and word transfers precede the final loop.

Before the loop, the selector-base quantity is explicitly zero. An unsigned byte is read at numeric address 1, and a shifted dependency result’s low byte is written at the selected value plus 17.

Each iteration contains a five-call chain, a fresh selector read at address 1, a byte write, and another five-call chain. The first loop-body write uses bits 22 through 29 of the carried 32-bit value. At the end of that iteration, the carried value is explicitly zeroed. Every later loop-body write is therefore zero in the represented flow.

The selector is still re-read each iteration, so later zero writes may target different addresses. There is no exit condition.

## Side effects

Direct effects comprise the ordered memory accesses described above. Dependencies may add effects not characterized here.

No allocation, release, ownership transfer, or borrowing duration is established. An address passed to a dependency does not prove any of these properties.

No rollback, atomic publication, synchronization, or preservation of shared storage across calls is shown. Faults or dependency nonreturn may interrupt any execution prefix; earlier completed effects are not visibly undone.

Repeated writes may matter to externally observed storage. Whether the address space is ordinary memory, device-visible memory, or something else remains unresolved.

## Dependencies

**F-dep-unknown** denotes the unresolved indirect-call collection. It is an opaque documentation identifier, not a claim that all calls reach one function.

Targets are formed from incoming control context or numeric target arithmetic. Visible invocations have zero to four explicit arguments and propagate addresses, zeros, shifted values, primary results, both halves of 64-bit results, and secondary machine-result state.

Exact identities, calling conventions, effective arities, clobbers, termination, memory effects, and ownership behavior are unknown. Similar target construction does not establish interchangeable dependencies. No resolved self-call is established.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Early ordering:** if the initial calls return and accesses succeed, D is written at twice P before H is written at P. Reading the original halfword at P is unnecessary.
- **Repeated writes:** observing only a final zero at 128 times P is insufficient. Four D writes followed by four zero writes are represented there.
- **S-B mutation:** if a dependency changes S-B between B1 and B2, acceptance permits that intermediate value. B2 still performs a new explicit zero assignment.
- **Retained S-C snapshot:** if its first snapshot is 3, a later mutation to 9 does not change that snapshot-derived shifted store: its value is 96, assuming defined arithmetic.
- **Independent S-C reads:** under 32-bit modular arithmetic, a third snapshot of 2 constructs destination address 67,108,884 after adding 20, regardless of the second snapshot.
- **S-D is not byte-bounded:** if an S-D read yields 1,000, its direct plus-17 byte destination is 1,017. The 17–272 bound applies only to explicit unsigned-byte selectors.
- **Fresh S-F inputs:** if its first two reads yield different words, the corresponding calls receive those separately read values.
- **Computed read distinction:** an extracted value of 3 selects a word read at numeric address 71, not at S-F’s address 68.
- **Tail transition:** if the initial carried value’s bits 22–29 equal 165, the first loop-body write deposits 165. Later loop-body writes deposit zero, with destinations determined by fresh selectors.
- **No normal completion:** indefinite successful calls and accesses require continued tail execution, not a successful return.

## Uncertainties

The following remain **documented_only**:

- Completeness of the represented interface and incoming machine context.
- Overflow and negative-shift semantics outside an explicitly conditional modular model.
- Byte order, alignment requirements, address-space permissions, and concurrency.
- Exact shared-symbol widths and overlap where metadata is insufficient.
- Whether low-address operations are intentional or reflect recovery limitations.
- All unresolved dependency contracts and ownership effects.
- External control transfer through faults, interrupts, or dependencies.

The annotations report removal of blocks classified as unreachable and a recovery-process restart affecting dead-code handling. They do not establish omitted reachable execution or additional hidden runtime effects. Independent validation of those reachability classifications is unavailable.

## Evidence

This contract uses only the supplied static representation of F-cafcd577444f.

Established evidence includes explicit access widths, ordered calls and stores, five S-B assignments, distinct S-C snapshots, three S-D reads, three fixed-address S-F reads, the separate extracted-address read, result-component propagation, and the unconditional tail.

Higher-level initialization intent is inference only. Shared-state preservation, ownership, and unknown dependency effects are not inferred.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
