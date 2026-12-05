<!-- Trusted provenance: F-b689055ffdab; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b689055ffdab

## Purpose

F-b689055ffdab performs a stateful sequence of indirect calls and ordered memory accesses, followed by an unconditional repeating call-and-write cycle. The supplied representation contains no reachable normal return.

Its established behavior is address derivation, dependency invocation, and storage modification. Addresses depend on explicit input bits, incoming machine state, shared storage, loaded memory, and dependency results. Writes have widths of 8, 16, or 32 bits.

**Inferred intent:** repeated clears and paired writes resemble initialization or control sequencing. No particular device, data model, or successful initialization outcome is established. Acceptance therefore concerns observable accesses and calls, not an assumed application purpose.

All behavior below is derived statically from the supplied representation. Its incomplete ABI information, overlapping shared storage, and reported removal of unreachable regions limit conclusions about the complete executable.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First input | 32 bits | No explicit use in the visible body. |
| Second input | 32 bits | No explicit use in the visible body. |
| Third input | Address used through 32-bit integer operations | Supplies both a destination and numeric address material. |
| Fourth input | 16 bits | Supplies repeated initial halfword payloads. |

The third input is presented as addressing a signed 16-bit element. Its address is also multiplied and shifted numerically. Permission to access one halfword, or even an ordinary contiguous array beginning there, does not establish permission for the derived destinations.

There is no represented length, capacity, ownership flag, checked-error output, or scalar result.

### Ambient inputs

The effective interface additionally includes:

- An incoming machine word shifted left by four for the first call.
- An incoming signed 16-bit quantity shifted left by five for early halfword payloads.
- Incoming control-related state used to derive the first call target.
- Shared values sampled at distinct points.
- Primary, paired-word, and secondary-register results of unresolved dependencies.

A displayed call without arguments may still consume ambient state.

### Completion and preconditions

The visible function has no normal completion path. Observable outputs are its memory accesses, dependency invocations, and resulting external effects.

For an execution prefix to proceed normally, all reached call targets must be executable, all accesses must be permitted, and the environment must supply meaningful ABI state and effective arithmetic semantics. The function does not visibly validate these requirements.

No allocation, release, ownership transfer, or cleanup obligation is established.

## Behavior

### Widths and descriptive notation

The following symbols describe values independently of implementation identifiers:

- **P:** the third input’s 32-bit address pattern.
- **H:** the fourth input’s 16-bit payload.
- **R:** the low 16 bits of the incoming signed halfword shifted left by five.
- **Q:** the low 16 bits of P shifted left by seven.

A narrowed write retains only the destination width. There is no saturation or overflow report.

Address calculations generally use 32-bit quantities. Some dependency results are represented as 64-bit values whose lower and upper 32-bit portions are consumed separately. This does not establish a particular numerical meaning for the combined result.

Descriptions involving wraparound are conditional on 32-bit machine arithmetic. The high-level representation alone does not establish defined signed-overflow or signed-left-shift behavior.

Unsigned masking and right shifts establish narrower bounds:

- A mask of 0x00ffffff retains 24 low bits.
- A mask of 0x3fffffff retains 30 low bits.
- An unsigned 32-bit value shifted right by 18 is at most 0x3fff; shifting that reduced value right by 19 yields zero.

### Shared-storage labels

These labels distinguish represented storage roles, not independent allocations:

| Label | Role |
|---|---|
| **Shared A** | Early 32-bit address material for six zero halfword writes. |
| **Shared B** | Repeatedly cleared during setup and halfword phases. |
| **Shared C** | Cleared before the long byte/word phase, sampled for a saved payload, later cleared and sampled again. |
| **Shared D** | Shared address material read on three distinct occasions for later byte operations. |
| **Shared E** | Receives a late unsigned dependency result shifted right by 18. |

Shared C is consumed as a 32-bit quantity. Shared D is converted to 32-bit address material, but its underlying storage width is not established by the supplied declarations. The labels do not imply non-aliasing. Reported overlapping storage and unresolved calls prevent treating different samples as equivalent.

### Initial calls and halfword sequence

Four indirect calls precede the first explicit store:

1. F-unresolved-01 receives twice P and the incoming machine word shifted left by four.
2. A call displays no arguments.
3. A call receives twice P in both displayed positions.
4. A call displays no arguments.

If all return, the first two halfword writes are H at twice P, then R at P.

The next sixteen halfword writes alternate between 128P and 64P:

| Ordered group | Payload at 128P, then payload at 64P | Write count |
|---|---|---:|
| Initial scaled pair | H, R | 2 |
| Three further pairs | H, Q for each pair | 6 |
| Four final pairs | Zero, Q for each pair | 8 |

Thus there are fourteen writes after the initial scaled pair, sixteen writes to these scaled destinations overall, and eighteen halfword writes including the first writes at twice P and P.

Every repetition is a separate event. Aliasing or device-backed storage can make intermediate writes observable.

### Early shared reads and exact zero-write destinations

The next six halfword writes use Shared A. The representation contains three explicit references to its value before the first of these writes:

- A value is saved for the later large-scale destinations.
- Another read supplies the destination multiplied by 32.
- Another read supplies the destination multiplied by 64.

The zero stores then occur at:

1. 64 times the value used for that destination.
2. 32 times the value used for that destination.
3. 1,048,576 times the saved value.
4. 524,288 times the saved value.
5. 1,048,576 times the saved value.
6. 524,288 times the saved value.

The exact large factors are \(2^{20}\) and \(2^{19}\), not approximate decimal factors. No dependency call intervenes among these reads and writes, but the representation does not justify replacing the distinct references with a universal shared-state snapshot.

### Shared clears and dependency-derived halfword destinations

Shared B is repeatedly cleared before setup groups. Calls include all-zero arguments, forwarding of earlier results, eight-bit left shifts, and separate forwarding of both halves of paired-word results.

Later address bases frequently come from an upper-word result shifted left by 16. Halfword destinations include:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- 256 times the base.
- A dependency-provided offset plus 256 times the base.

An early group writes zero at twice the base, zero at the fragment-adjusted destination, a narrowed fourfold-base payload at twice the base, then a narrowed 256-fold-base payload at the base. Later groups preserve earlier halfword payloads across calls and use them at fragment-adjusted destinations. Some groups place calls between the first stores and the dependency-offset store.

Under wrapping 32-bit arithmetic, a base formed by a 16-bit left shift has zero low 16 bits. Its direct narrowing, or narrowing after further eight- or ten-bit left shifts, produces zero. Its addresses need not be zero.

Not every transformed payload is zero: masking such a base to 30 bits, shifting right by 20, shifting left by 15, and narrowing to 16 bits can produce either zero or 0x8000.

Additional groups derive destinations from the base’s low 24 bits shifted right by eight, and from its unsigned upper half multiplied by 8,388,608 and 4,194,304.

### Explicit zero-address writes

A later phase explicitly establishes zero working values. Their literal data flow produces twelve consecutive zero halfword writes to address zero, without intervening calls.

These are not null checks. No skip, checked error, or recovery path is represented.

Subsequent groups use primary or secondary dependency results as halfword addresses. One group writes zero at twice a returned address and then at the address itself. Three secondary-result groups repeat that pair twice; a fourth performs it once. None of these addresses is established to be an allocation.

Shared C is then assigned zero before the long byte/word sequence begins.

### Long byte/word sequence and access layouts

A recurring byte-directed operation obtains an unsigned selector byte and writes one byte at the selector value plus 17. For these operations alone, destinations range from 17 through 272.

Selector locations include address 1 and computed addresses with offsets of one. Address material is repeatedly doubled, quadrupled, or scaled by factors including 1,024 and 2,048. Other byte writes instead use direct calculated addresses; the small destination range does not apply to them.

Payloads include zero, narrowed shifted dependency results, low bytes of word loads, and low bytes after unsigned right shifts. Repeated selector reads remain separate events even when their address expression is unchanged.

Word stores commonly use a computed base plus 20. Bases include fourfold and sixteenfold dependency results and larger scaled values. Payloads include zero, scaled results, saved addresses, and separately loaded words.

Some later accesses treat memory as successive 32-bit words: words at offsets zero and four are read, while the address at offset twelve is passed to dependencies. Other direct byte offsets include 1, 17, and 28. These offsets do not establish one coherent record layout.

Where both a selector read and payload read occur within one represented assignment, both precede the destination write; their mutual runtime evaluation order is not established merely by the expression’s presentation.

### Ordered shared reads, saved values, and refresh boundaries

The following sampling boundaries are significant.

**First Shared C lifetime.** Shared C is cleared before the long byte/word sequence. Much later, after numerous calls and accesses, it is sampled following a derived word store and before another dependency group. That sample is saved across calls. A later word store writes the saved sample shifted left by five at a dependency-derived fourfold address plus 20.

That payload comes from the saved sample, not a fresh Shared C read and not the earlier explicit zero.

**Three Shared D reads.**

| Read | Position and use |
|---|---|
| First | During the long byte sequence, supplies an address for a zero byte write at the sampled value plus 17. The sample is also used in subsequent calls and address derivation. |
| Second | After Shared C’s later clear, subsequent calls, a zero word store, and a new Shared C sample; supplies the address for writing the low byte of that saved Shared C sample at the address plus 17. |
| Third | After further calls; supplies a refreshed address for writing the low byte of the saved Shared C sample shifted right by 22 at the address plus 17. |

The second read is not reused for the third write. The third sample is retained for a later word read at 64 times that sample, after another intervening call group.

**Later Shared C lifetime.** Shared C is explicitly cleared again. Calls follow, then a zero word store at a dependency-derived fourfold address plus 20. Only then is Shared C sampled. This saved sample supplies the two byte payloads associated with the second and third Shared D reads and arguments involving left shifts and an unsigned right shift by six.

After more calls, the function reads a word at 64 times the third Shared D sample. It stores that loaded word at four times its own value plus 20. It then independently rereads Shared C and saves an address equal to the refreshed value multiplied by 33,554,432, exactly \(2^{25}\). Calls intervene before the loaded word is stored at this saved address plus 20.

The earlier saved Shared C payload and this refreshed address-producing sample must remain distinct.

### Fixed byte writes and separate word reads at 0x44

A later derived address receives byte value 8 at offset 17. After that write, a 32-bit word at absolute address 0x44 is read for a dependency argument.

Calls follow. The same saved derived address receives byte value 5 at offset 17. The word at absolute address 0x44 is read again for the following call. This is a new read, not reuse of the value passed after the byte write of 8.

Still later, after further operations, a third read of the word at absolute address 0x44 supplies a word store at eight times a dependency result plus 20.

A different later operation reads a word at a **computed address plus 0x44** and forwards it into a word store at a dependency-derived fourfold address plus 20. Its computed component is a previous unsigned result masked to 30 bits and shifted right by 20.

This computed-address read is distinct from all three absolute-address reads. Even if its computed component happens to be zero, neither its sampling time nor its role becomes interchangeable with them.

### Late reduced results and terminal cycle

A late unsigned dependency result is shifted right by 18 and assigned to Shared E. The saved reduced value is also used in calls. Any argument obtained by shifting that reduced value right by 19 is zero.

Further selector reads, calls, and word stores precede the terminal cycle. A separate dependency result is also reduced by an unsigned right shift of 18; the same bound applies without establishing equality to the Shared E value.

Immediately before the loop:

- A selection index is zero.
- A dependency-derived 32-bit seed is formed by a two-bit left shift.
- The byte at address 1 is read.
- The seed’s low byte is written at that selector plus 17.

Each iteration contains five calls before another read of the byte at address 1 and its selected byte write. The first call receives the current argument seed and the previously sampled selector shifted left by 18.

The newly sampled selector determines the destination of the iteration’s write. Five further calls follow; the final result supplies the next argument seed after a two-bit left shift.

The first iteration’s byte payload is the initial seed shifted right by 22 and narrowed to eight bits. At the end of that iteration, the separate payload accumulator becomes zero. Every subsequent iteration therefore writes zero, although the call-argument seed can continue changing.

There is no exit condition or iteration bound.

## Side effects

The represented behavior includes:

- Ordered byte, halfword, and word writes.
- Distinct reads of selectors, computed words, shared storage, and the word at absolute address 0x44.
- Explicit shared-state clears and a late reduced-result assignment.
- Indirect calls interleaved with accesses.
- Low absolute-address accesses, including addresses zero and one.
- Repeated accesses to potentially identical or overlapping destinations.
- Indefinite activity in the terminal cycle if execution continues.

A dependency may mutate shared storage or memory reachable through passed addresses. No preservation, borrowing, retention, release, or ownership rule is established.

There is no rollback. Earlier effects may remain if a later call blocks, faults, transfers control, or fails to return.

Represented sequential ordering does not establish hardware barriers, atomic transactions, thread safety, reentrancy, or interrupt safety.

## Dependencies

Only the enclosing function has a supplied authoritative function ID. The following opaque IDs are descriptive unresolved references, not authenticated identities or proof of distinct implementations.

| Opaque ID | Represented role |
|---|---|
| F-unresolved-01 | Initial target derived from incoming control-related state. |
| F-unresolved-02 | Calls whose primary results become payloads, indices, or address material. |
| F-unresolved-03 | Calls represented as producing paired 32-bit results. |
| F-unresolved-04 | Calls after which secondary-register contents are consumed. |
| F-unresolved-05 | Calls interleaved with later byte/word operations and the terminal cycle. |

Calling conventions, complete argument lists, memory effects, ownership effects, exceptional behavior, and termination remain unresolved. Role overlap does not establish target equivalence.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering and counts.** If execution reaches the initial stores normally, H at twice P precedes R at P. At 128P and 64P, the scaled H/R pair is followed by fourteen writes: three H/Q pairs, then four zero/Q pairs. Preserving only final contents is insufficient.

2. **Exact early scaling.** If the three early Shared A reads all yield one, the six zero halfword destinations are 64, 32, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

3. **Saved Shared C payload.** If the first Shared C sample is three, its later saved-sample word payload is 96 under the stated width model, even if a dependency subsequently changes Shared C.

4. **Refreshed Shared C address.** If the sample after the later clear is three, but the independent address-producing reread is five, the saved payload remains derived from three. The later saved address base is 167,772,160, derived from five times \(2^{25}\).

5. **Independent Shared D samples.** If the second and third Shared D reads yield 100 and 200, their byte writes target 117 and 217. The subsequent word read uses address 12,800, derived from the retained third sample.

6. **Separate absolute word reads.** If the word at 0x44 changes between the writes of 8 and 5, the following calls receive their respective fresh samples. The third absolute read and later computed-address read also remain distinct.

7. **Narrowing.** A halfword carrying Q retains only 16 bits. A byte-selected destination uses the full unsigned selector value plus 17, not an eight-bit-wrapped address.

8. **Terminal transition.** If the initial seed is 0x00400000, the first loop iteration’s payload is one. Later iterations write zero regardless of nonzero subsequent argument seeds.

9. **Reduced unsigned result.** An unsigned result of 0xffffffff becomes 0x3fff after shifting right by 18. A subsequent right shift by 19 produces zero.

10. **Inaccessible destination.** If a reached access is prohibited, no checked error return, skipped operation, or recovery guarantee is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose and hardware meanings.
- Complete function boundary and ABI fidelity.
- Dependency identities, effects, and termination.
- Effective signed arithmetic and left-shift semantics.
- Endianness, alignment requirements, and access-fault behavior.
- Underlying widths of incompletely declared shared symbols.
- Shared-storage overlap and alias relationships.
- Validity and meaning of low-address accesses.
- Volatility, concurrency, and externally induced changes between reads.
- Ownership or lifetime effects of passed addresses.
- Runtime evaluation order within expressions containing multiple reads.
- Behavior of removed or absent regions.
- Hidden ABI uses of the two explicitly unused inputs.

These gaps do not authorize replacing refreshed reads with saved values, assuming cleared storage stays zero, or assigning conventional initialization semantics.

## Evidence

**Established static evidence:** the supplied representation shows the access widths, initial write counts, exact scaling factors, indirect-call boundaries, paired and secondary-register results, explicit shared assignments, distinct shared samples, separate absolute and computed 0x44 reads, narrowing operations, and unconditional terminal loop.

**Inferred intent:** initialization or control sequencing is plausible but is not an acceptance requirement.

**Evidence limitations:** the supplied material reports removed unreachable regions and overlapping shared storage. Incoming and post-call machine state is not fully described by the explicit interface. Expression presentation alone does not establish every machine-level ordering detail.

No implementation access, independent executable inspection, runtime execution, or runtime tests have been performed.
