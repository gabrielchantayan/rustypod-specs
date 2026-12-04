<!-- Trusted provenance: F-f8df99cadba2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f8df99cadba2

## Purpose

F-f8df99cadba2 performs an ordered sequence of indirect dispatches and memory updates, followed by an unconditional dispatch loop. Its explicit effects include byte, halfword, and word writes to numerically computed addresses; repeated clearing of shared storage; separate shared-state snapshots; and selector-controlled writes into low numeric addresses.

A domain-level purpose is **documented_only**. The supplied representation does not establish a device-initialization, buffer-processing, reset, or allocation API. Initialization and control activity are plausible interpretations, not acceptance requirements.

This contract distinguishes:

- **Established static evidence:** represented accesses, arithmetic, control structure, and data dependencies.
- **Inferred intent:** interpretations without sufficient evidence to become requirements.
- **documented_only:** unresolved executable behavior, environmental requirements, or dependency semantics.

All behavioral requirements below are conditional on reaching the relevant operation, preceding dependencies returning, and preceding accesses completing.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body use |
| Second | 32-bit opaque value | No explicit body use |
| Third | Pointer associated with 16-bit accesses | Retained and used numerically in address calculations and dispatch arguments |
| Fourth | 16-bit opaque value | Supplied to computed halfword destinations |

Absence of explicit uses does not prove that the first two arguments are irrelevant to the actual executable. Calling-convention fidelity is unresolved.

The third argument is not established as an array, allocation base, or conventional buffer. Its numeric value is multiplied and shifted rather than used only for bounded offsets. No size, capacity, terminator, or ownership descriptor is represented.

### Implicit inputs

Execution also depends on:

- Incoming control-link state determining the first indirect target.
- An incoming byte value with no represented initialization.
- Ordinary dependency results represented at 32 or 64 bits.
- Secondary result state later consumed as addresses or numeric values.
- Shared storage, selector bytes, and low-address words.
- Executability and accessibility of computed targets and addresses.

### Output and completion

There is no explicit return value, error code, or completion flag.

If the terminal loop is reached and its dependencies and memory accesses continue completing, the operation never returns. Earlier dependencies may themselves fail to return or transfer control elsewhere; their contracts are unavailable.

### Widths and address interpretation

Explicit accesses distinguish:

- Byte: 8 bits.
- Halfword: 16 bits.
- Word: 32 bits.
- Composite dependency result: 64 bits, with separately consumed low and high 32-bit portions.

Narrowed values retain the destination-width portion under the represented bit-vector interpretation. Address calculations generally use represented 32-bit quantities. They are not unlimited-precision arithmetic or portable allocation-relative pointer operations.

Signed shifts and pointer-to-integer conversions do not establish a portable overflow rule. Target wrapping, alignment, byte order, and fault behavior remain **documented_only**.

### Shared-storage labels

The following descriptive labels identify access roles, not verified physical separation:

- **Branch word:** the 32-bit shared value captured before the early conditional.
- **Clearing word:** the shared value read three times for scaled halfword clearing.
- **Reset-clear storage:** the storage explicitly assigned zero repeatedly.
- **Reset-selector storage:** the separately represented storage read for later byte destinations.
- **Auxiliary word:** the shared 32-bit value assigned, captured, cleared, and reread in later phases.
- **Final-result storage:** the shared destination receiving an unsigned dependency result shifted right by eighteen bits.

Alias relationships among these roles are unresolved. In particular, reset-clear storage and reset-selector storage must not be treated as identical or independent without additional evidence.

## Behavior

### Early dispatch and the conditional snapshot

Execution starts with an indirect call derived from incoming control-link state. A long ordered dispatch region follows. Many calls consume an earlier result shifted left by two bits. Several byte writes use a dependency result shifted left by three bits as their destination; a later early-region write instead uses a shift of twenty-three bits. Their supplied byte is the unresolved incoming byte value.

Some result-derived byte writes are followed by dispatches receiving two equal arguments formed by shifting that result left by fourteen bits. These operations do not establish allocation, validation, or buffer membership.

The early conditional has the following access-order requirements:

1. An unsigned 32-bit dependency result is obtained.
2. The branch word is read and captured unconditionally.
3. The incoming byte is written at the address derived by shifting that dependency result left by three bits.
4. The lower thirty bits of the result are tested.

The additional dispatch region is selected exactly when those thirty bits are zero. The branch-word read occurs even when that region is skipped. On the selected branch, the captured value—not a reread after the byte store or intervening calls—supplies a later dispatch argument shifted left by two bits.

This distinction matters if the byte store aliases the branch word. The capture precedes that store. A full-width zero test is not equivalent to the represented predicate.

### Input-derived halfword writes

After further dispatches, retained copies of the third argument supply numerical address derivations. Two dispatches consume combinations of that address shifted left by one or six bits, with intervening calls.

The following halfword-write trace then occurs:

- The fourth argument is written at twice the retained input address.
- At the retained input address itself, the operation writes the low sixteen bits of that address shifted left by fifteen bits.
- A destination at 128 times the retained address receives four writes of the fourth argument, followed by four zero writes.
- Each of those eight writes is immediately followed by a halfword write at 64 times the retained address.

The first multiply-by-64 write supplies the fifteen-bit-shift-derived halfword. The remaining seven supply the low sixteen bits of the retained address shifted left by seven bits.

These are repeated accesses to computed destinations, not an eight-element traversal. Their multiplicity and interleaving are part of the represented trace.

### Three distinct reads for halfword clearing

The clearing word is read **three times**, in this order, before the first clearing store:

| Read order | Use of that read |
|---|---|
| First | Captured for the later repeated destinations scaled by 1,048,576 and 524,288 |
| Second | Captured to form the destination scaled by 32 |
| Third | Used to form the first destination scaled by 64 |

The halfword writes then supply zero in this order:

1. The third read’s value scaled by 64.
2. The second read’s value scaled by 32.
3. The first read’s value scaled by 1,048,576.
4. The first read’s value scaled by 524,288.
5. The first read’s value scaled by 1,048,576 again.
6. The first read’s value scaled by 524,288 again.

No dependency call intervenes among these three reads. Nevertheless, the representation contains three accesses, not one shared snapshot. Whether asynchronous mutation or access-specific behavior can make their values differ is **documented_only**.

### Reset-clear assignments and result-derived halfwords

Reset-clear storage receives five explicit zero assignments at distinct phase boundaries:

- After the clearing-word halfword writes.
- After the next initial dispatch group.
- Before the composite-result dispatch and halfword-write region.
- After that extensive result-derived halfword region.
- After the later literal-zero-address halfword region.

These are writes, not checks. No explicit read of reset-clear storage is established by the represented body.

Between these assignments, dispatch arguments include zeros, earlier results, and shifted values. Several 64-bit results are split arithmetically into low and high 32-bit portions. This does not establish a two-field object or ownership-bearing return type.

Numerous halfword destinations derive from a high result portion shifted left by sixteen bits. Accesses include twice that derived address, the address itself, and the address plus an offset extracted by masking its low twenty-four bits and shifting right by fourteen. Later groups also combine a fresh result with an address scaled by 256.

Under a 32-bit bit-vector interpretation, shifting a value left by sixteen bits makes its low sixteen bits zero. Several narrowed write values are consequently zero even though the originating dependency result is unknown. This does not make their addresses valid.

A subsequent region explicitly fixes its address-driving quantities at zero. It performs twelve zero halfword writes at numeric address zero. The contract must not reinterpret these as guarded null accesses or omitted work.

After the fifth reset-clear assignment, a dependency-returned address receives zero halfword writes at twice the address and at the address itself. Four later secondary-result groups use the same destination pattern: the first three repeat the pair twice each; the fourth performs it once. These secondary addresses have no represented null, bounds, or alignment checks.

### Selector updates and computed word accesses

A long later region repeatedly obtains an unsigned selector byte and writes another byte at the selector’s numeric value plus seventeen. Such destinations range from 17 through 272 inclusive.

Selector-source addresses include scaled results plus one, scaled retained addresses plus one, and addresses derived from previous selector values. Supplied values include narrowed shifted results, low bytes of loaded words, and zeros.

Several updates read a word at an address offset of four and select a byte destination through a separately loaded selector. The representation does not consistently establish the relative evaluation order of the source-word read and destination-selector read within one compound store. Both precede the resulting byte write.

Intervening dependencies separate many initial writes from later selector rereads. A subsequent zero write may therefore target a different address; it is not guaranteed to undo an earlier write.

Computed word writes commonly use byte offset twenty, with address scales including four, eight, sixteen, 512, and 4096. Other regions consume words at offsets zero and four and pass an address at offset twelve to dependencies. One computed byte destination uses offset twenty-eight. These observations do not establish a uniform record format.

Some direct byte pairs write at offsets seventeen and one from a retained base, in that order. They are distinct from selector-based destinations.

### Distinct auxiliary-word snapshots

The auxiliary word has the following ordered lifecycle across the later phases:

**Early assignment.** After the secondary-result halfword groups and before the long selector-update region, the auxiliary word is assigned an expression whose represented input is explicitly zero. Its assigned value is therefore zero under the represented arithmetic.

**Captured read for a five-bit shift.** Much later, after a computed word store and before another dispatch group, the auxiliary word is read and retained. Following intervening dependencies, that captured value shifted left by five bits is written to a fresh dependency-derived destination scaled by four, plus twenty. No intervening dependency is assumed to preserve the auxiliary word.

**Subsequent zero assignment.** After further computed-word, selector, direct-byte, low-address-call, and record-access activity, the auxiliary word is explicitly assigned zero again.

**Post-call capture.** A dispatch with four zero arguments and four further calls follow that assignment. A zero word is then written at a fresh result scaled by four, plus twenty. Only after this store is the auxiliary word read again and captured. This capture is not guaranteed to equal the earlier zero assignment.

The captured value supplies:

- A low-byte write using a fresh reset-selector read plus seventeen.
- Dispatch arguments shifted left by two bits and right by six bits.
- A later byte value obtained by shifting the captured value right by twenty-two bits.

**Still later scaling read.** After another reset-selector read and subsequent dispatches, a word is loaded at 64 times the retained reset-selector value. That loaded word is written at four times its own value, plus twenty. The auxiliary word is then freshly read and scaled by 33,554,432 to capture a later destination base.

After intervening calls, the previously loaded word is written at that captured base plus twenty. This address-driving read must not be replaced by the earlier post-call snapshot.

### Reset-selector reads

Three distinct reset-selector accesses are represented:

- During the long selector-update region, a read supplies a destination for a zero byte write at its value plus seventeen. Its captured value also feeds later dispatch arguments and a subsequent selector read at twice that value plus one.
- After the auxiliary word’s second zero assignment and post-call capture, a fresh reset-selector read supplies the destination for the captured auxiliary word’s low byte.
- After further calls, another fresh reset-selector read is retained. It selects the destination for the captured auxiliary word shifted right by twenty-two bits and later supplies the multiply-by-64 address for a word load.

The source does not independently declare the width of reset-selector storage. Its reads are numerically widened or used as addresses. The established 8-bit widths of explicit selector-byte loads elsewhere must not be assigned to this storage without evidence.

### Separate low-address word reads

Numeric address 68 participates in three distinct direct word reads, followed by a separate indexed read:

- A retained base receives byte value 8 at offset seventeen. A word is then read at address 68 and supplied as a dispatch argument alongside a retained shifted value.
- After intervening dependencies, the same retained base receives byte value 5 at offset seventeen. Address 68 is read again for a later dispatch argument.
- Much later, after the auxiliary-word and reset-selector activity described above, address 68 is freshly read to supply a word store at eight times an unsigned dependency result, plus twenty.
- Following intervening dependencies, a word is read at address 68 plus an index extracted from that unsigned result: mask to the lower thirty bits, then shift right by twenty. This loaded word supplies another result-derived word destination scaled by four, plus twenty.

The index ranges from 0 through 1023, making the indexed address range 68 through 1091. It is a byte-address increment, not an established four-byte element index. Alignment requirements remain unresolved.

None of these word reads may be replaced by a common snapshot. The two call arguments, later store source, and indexed source may all differ.

### Final shared write and terminal loop

Near the end, an unsigned dependency result is shifted right by eighteen bits and written to final-result storage. The resulting value is at most 16,383. It also feeds subsequent dispatch arguments. Later computed word writes consume retained selector state, secondary-result addresses, zeros, and shifted fresh results.

Immediately before the terminal loop, a dependency result shifted left by two bits is retained. The operation reads an unsigned selector byte at numeric address one and writes the low byte of that shifted result at the selector plus seventeen.

Each terminal iteration performs dispatches, rereads the selector at address one, writes a byte at the newly selected destination, and performs further dispatches.

The first loop-body write supplies bits 22 through 29 of the retained pre-loop shifted 32-bit value. At the end of that iteration, its retained write-value source is explicitly cleared. Every subsequent loop-body write supplies zero.

A separate shifted result is refreshed for dispatch arguments, and the selector is refreshed for later dispatch and destination selection. Neither is the retained value cleared after the first iteration. There is no represented exit condition.

## Side effects

The contract concerns an ordered access trace, not merely final memory contents. Repeated identical writes, unconditional reads on skipped branches, captures preceding potentially aliasing stores, and rereads after calls are significant.

Dependencies may observe prior writes or alter storage subsequently read. No dependency is assumed globally preserving, pure, nonallocating, nonreleasing, or guaranteed to return.

No allocation or release primitive is identified in the body. Ownership of the third argument, retention duration, dependency ownership changes, and resource lifetime are **documented_only**.

No validation, bounds rejection, rollback, cleanup, error return, or exception translation is represented. Zero results are not established error sentinels. Access faults and dependency failures may occur after partial effects; their handling is unknown.

Atomicity, synchronization, reentrancy, and concurrent-access guarantees are not established. Access ordering here describes the supplied static representation, not an independently verified memory-ordering implementation.

## Dependencies

F-f8df99cadba2 is the only supplied opaque function identity. No separate opaque IDs or contracts are available for its indirect dependencies. Their identities are **documented_only**; source labels and calculated target expressions are not promoted into verified function identities.

The dependencies provide ordered control transfers, ordinary results, composite results, and incompletely specified secondary-result state. Similar-looking call expressions do not establish identical callees or interchangeable effects.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Skipped branch still reads.** With the conditional result equal to one, the branch word is still read before the result-derived byte store. The additional dispatch region is skipped.

2. **Aliasing conditional store.** If that byte store changes the branch word, a selected branch still uses the value captured before the store for its later two-bit-shifted argument.

3. **Thirty-bit predicate.** Results zero, 0x40000000, 0x80000000, and 0xC0000000 select the additional region. A result of one does not.

4. **Three clearing reads.** If the three clearing-word reads yield 1, 2, and 3, respectively, the zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. This example presumes an environment permitting those differing read values and accesses.

5. **Input narrowing and repetition.** An odd retained input address supplies 0x8000 for its fifteen-bit-shift-derived halfword; an even address supplies zero. With fourth argument 0x1234, the multiply-by-128 destination receives four 0x1234 writes and four zero writes, with all specified intervening writes.

6. **Auxiliary capture survives mutation.** If the five-bit-shift snapshot is three and an intervening dependency changes the auxiliary word to seven, the later store supplies 96 under compatible 32-bit arithmetic, not 224.

7. **Reset-selector refresh.** If the second and third reset-selector reads yield seven and nine, their respective byte destinations are 24 and 26. Earlier reset-clear assignments do not establish either read’s value.

8. **Fresh low-address values.** If successive direct reads at address 68 yield distinct words, each call or store receives its corresponding fresh word. The indexed read uses its separately computed address and later contents.

9. **Observable intermediate state.** The retained offset-seventeen destination receives 8 before 5, with calls between them. Exposing only the final 5 does not preserve the represented trace.

10. **Terminal progression.** If the retained pre-loop shifted value is 0x00400000, the first loop-body write supplies one; later loop-body writes supply zero. Selector changes may still change destinations. Successful indefinite execution never returns.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and intended callers.
- Executable fidelity of the represented interface and control flow.
- Initialization and meaning of incoming control and byte state.
- Indirect dependency identities, calling conventions, secondary results, and ownership effects.
- Target arithmetic, address wrapping, alignment, byte order, and fault outcomes.
- Declared widths where shared-symbol declarations are absent.
- Physical aliasing among shared labels and computed accesses.
- Whether low addresses represent ordinary memory, mapped controls, or representation artifacts.
- Concurrency semantics and visibility guarantees.
- Effects of omitted regions on executable reachability.

These uncertainties do not erase explicit reads, stores, snapshots, or their represented order.

## Evidence

This contract derives solely from the supplied static representation of F-f8df99cadba2. The prior draft and feedback are not independent behavioral evidence.

Established evidence includes the four represented arguments, explicit access widths, early unconditional branch-word capture, lower-thirty-bit predicate, three clearing-word reads, repeated halfword traces, five reset-clear assignments, distinct reset-selector reads, auxiliary-word lifecycle, separate low-address word reads, and unconditional terminal loop.

The supplied material reports omitted unreachable regions and overlapping shared symbols. Those notices limit interpretation; they do not resolve aliasing or supply missing dependency contracts.

No implementation inspection beyond the supplied representation, runtime execution, smoke run, or runtime test has been performed. Acceptance examples express conditional static consequences, not observed results.
