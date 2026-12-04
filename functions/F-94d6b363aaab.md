<!-- Trusted provenance: F-94d6b363aaab; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-94d6b363aaab

## Purpose

F-94d6b363aaab performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state changes. The supplied representation ends in unconditional repetition rather than normal return.

**Established static evidence:** Direct effects include 8-bit, 16-bit, and 32-bit accesses. Destinations depend on the third argument’s numeric address, dependency results, auxiliary call-associated values, shared-state snapshots, and byte selectors. Repeated writes and separate reads are significant parts of the represented behavior.

**Inferred intent:** Some regions resemble initialization followed by ongoing servicing. No application-level role is established. Names, repeated clears, and low numeric addresses do not establish a reset routine, device interface, allocator, or rendering operation.

This contract describes static evidence, not validated machine execution. Every later effect is conditional on reaching it and on earlier calls and accesses permitting execution to continue. Unresolved behavior remains **documented_only**.

## Interface

### Explicit inputs

| Position | Represented width or layout | Observable use |
|---|---|---|
| First | 32 bits | No explicit use appears in the body. |
| Second | 32 bits | No explicit use appears in the body. |
| Third | Pointer to 16-bit storage, also converted to a represented 32-bit integer | Supplies a directly written location and numeric material for scaled addresses and call arguments. |
| Fourth | 16 bits | Supplies an early halfword-store payload. |

No array length or object extent accompanies the third argument. It is not established as an ordinary buffer: multiplying its numeric address produces destinations, rather than indexing within its pointed-to object.

The initial call has no recovered explicit arguments. Consequently, the absence of explicit uses of the first two inputs does not establish their irrelevance under the actual calling convention.

### Implicit inputs

Execution also depends on:

- Incoming control context used to form the initial indirect-call target.
- An incoming byte used by early byte stores.
- An incoming integer used in a shifted call argument.
- Auxiliary values exposed after calls.
- Shared storage and computed-address memory contents.

Their entry requirements and ABI interpretation are **documented_only**. Unknown dependencies are not assumed to preserve shared storage, memory, or auxiliary execution state.

### Outputs, completion, and access requirements

No explicit return value or completion notification is represented. The terminal region has no exit condition; normal return is not a supported outcome of that region.

Each reached access requires readable or writable storage of its represented width for execution to continue normally. No comprehensive bounds check, null check, alignment guarantee, byte order, memory map, or accessible range is supplied.

Offsets including 1, 4, 12, 17, 20, 28, and 0x44 identify access relationships only. They do not establish complete structures or minimum allocation sizes.

### Arithmetic interpretation

Halfwords and bytes retain the low 16 and low 8 bits respectively where narrowing is represented. Unsigned right shifts extract bits without sign extension.

Many address calculations instead involve represented signed 32-bit quantities. Overflow, signed left shifts, and integer-to-address conversion do not establish portable arithmetic semantics. Any example relying on wraparound explicitly assumes a 32-bit bit-vector interpretation; that assumption is not a universal execution guarantee.

## Behavior

### Observable ordering

Direct accesses retain their represented order relative to dependency calls. A final-memory snapshot is insufficient: repeated writes may be externally significant, and calls may change memory before a later read.

The descriptive terms **shared base**, **clear marker**, **shared word state**, **shared selector**, and **shifted-result state** below distinguish access roles. They are not recovered field meanings or guarantees that the underlying storage is disjoint.

### Initial call activity

An initial indirect call uses incoming control context to determine its target. A subsequent call returns a value used to form a byte destination by scaling it by eight. The stored byte comes from implicit incoming state. The same result, shifted left by fourteen, supplies two equal arguments to a later call.

Two long call-heavy regions follow. They contain repeated call groups in which selected results are shifted left by two and forwarded. A second byte store and equal-argument call separate the two regions.

These are successive represented call sites, not evidence of a bounded processing loop or one common dependency. Similar call shapes do not establish equal semantics.

### Third-argument-derived halfword writes

Two call pairs precede the direct halfword group. Their arguments include twice the third argument’s numeric address and an implicit integer shifted left by four.

Let the third argument’s numeric address be the reference address for this paragraph. The direct group first writes the fourth argument at twice that address, then writes the low 16 bits of the reference address shifted left by fifteen at the original location.

Eight alternating pairs of stores follow:

- Each pair first writes the destination at 128 times the reference address.
- Each pair then writes the destination at 64 times the reference address.
- The first four writes to the 128-times destination contain the fourth argument; the remaining four contain zero.
- The first write to the 64-times destination contains the earlier fifteen-bit-shift-derived halfword.
- The remaining seven writes there contain the low 16 bits of the reference address shifted left by seven.

No dependency call intervenes within this direct-store group. Multipliers describe numeric addresses, not object-relative offsets. Aliasing must be resolved in store order.

### Three shared-base reads and clearing order

The shared base is read **three separate times before the first clearing store**:

1. The first snapshot supplies the later destinations at 1,048,576 and 524,288 times its value.
2. The second snapshot supplies the destination at 32 times its value.
3. The third snapshot supplies the destination at 64 times its value.

The halfword clears then occur in this order:

- The 64-times destination from the third snapshot.
- The 32-times destination from the second snapshot.
- The 1,048,576-times destination from the first snapshot.
- The 524,288-times destination from the first snapshot.
- Those same two first-snapshot destinations again, in the same order.

No dependency call separates these three reads. Nevertheless, equivalence to one captured base requires a read-stability assumption not established here. Concurrent mutation, access-sensitive storage, or other platform behavior cannot be excluded.

The clear marker is then assigned zero. Additional calls consume zeros, shifted results, and forwarded results; further assignments clear that marker again. Its width and overlap relationships are not established solely by its symbolic presentation. A clear establishes a value at that write event, not preservation across calls.

### Dependency-derived halfword activity

The middle region repeatedly splits represented 64-bit results into low and high 32-bit portions. Both portions feed calls. High portions also provide address material after a left shift by sixteen.

Recurring direct effects include halfword writes:

- At twice a derived address and at the address itself.
- At the address plus its masked low 24 bits shifted right by fourteen.
- At 256 times the address.
- At that 256-times destination plus another dependency result.

Values include zero, low-width truncations, and extracted bit fields. Some groups write the doubled destination more than once before writing the original destination. Later groups also derive a smaller address from masked address bits, perform further doubled/original-address stores, and clear larger scaled destinations in repeated alternating order.

The masked displacement ranges from 0 through 1,023 for an arbitrary 32-bit input and need not be even. Where an address has just been formed by a sixteen-bit left shift, a 32-bit bit-vector interpretation gives it zero low sixteen bits. Consequently, several subsequent halfword values obtained by further left shifts truncate to zero. This arithmetic fact does not establish address validity or justify deleting writes.

### Literal-zero and auxiliary-address groups

One region fixes its numeric address material to zero and derives further values through shifts and masks without visible nonzero reassignment. Taken literally, it performs twelve consecutive zero-valued halfword stores at numeric address zero.

Calls intervene before that direct-store group, but the representation does not show those calls reassigning the captured zero values. Whether the zero-address accesses are valid, unreachable, or representation artifacts remains **documented_only**.

Subsequent groups clear halfwords at dependency-derived or auxiliary-output-derived addresses and their doubled numeric addresses. Some repeat the doubled/original pair. An auxiliary value is not established as an allocated pointer, a stable pointer, or an ownership-bearing result.

The shared word state is then assigned a zero-valued expression before the extensive byte/word activity.

### Byte selectors and word fields

Many later operations read an unsigned byte from a computed address, add 17 to its zero-extended value, and write a byte at the selected numeric destination. Such destinations range from 17 through 272 inclusive.

Stores contain zero, low bytes of dependency-derived quantities, low bytes of 32-bit memory reads, or extracted upper bits. Selector sources include scaled dependency results, prior selectors, derived record values, and numeric address 1.

A repeated selector address is read again after intervening calls. The selected destination may therefore change. Some computed word values are captured before intervening calls and subsequently used; those captured values must not be replaced by later rereads either.

Word stores at computed destinations plus 20 include:

- Clearing a destination selected by a result scaled by four.
- Writing a zero-extended byte selector to a selected word.
- Writing scaled intermediate quantities.
- Writing values at larger-scale destinations, including scales of 8, 16, 512, and 4,096.

The common offset 20 does not establish one record type.

### Distinct shared-word-state snapshots

The shared word state has three explicit read events after its earlier zero assignment:

| Read event | Position and downstream use |
|---|---|
| First snapshot | Before its later clear, after intervening calls. Shifted left by five, it becomes a value stored at a dependency-selected word destination plus 20. |
| Second snapshot | After the later clear, after calls and a direct word clear. Supplies byte-write values and call arguments, including left shifts and unsigned right-shift extractions. |
| Third snapshot | After further dependency calls and byte activity. Multiplied by 33,554,432, it supplies a later word-store destination base; the store occurs at that base plus 20 after more calls. |

The second and third snapshots are distinct reads separated by calls. The third is not the second snapshot reused, and neither is guaranteed to be zero because of the preceding clear.

The later store using the third snapshot writes a separately captured word value obtained through shared-selector-derived addressing. Calls between destination capture and the store do not establish that the shared word state remains unchanged.

### Three shared-selector reads

The shared selector is read on three occasions across dependency calls:

1. During the long byte/word region, its first snapshot selects a zero-byte destination by adding 17. That captured snapshot also feeds later call arguments and a subsequent byte-selector read from twice the snapshot plus 1.
2. After the shared word state’s later clear and second snapshot, a fresh shared-selector read selects the destination receiving the low byte of that second word-state snapshot.
3. After further calls, another fresh shared-selector snapshot selects the destination receiving bits 22 through 29 of the same captured word-state snapshot. This selector snapshot is retained to select a subsequent 32-bit read at 64 times its value.

That subsequent word read supplies a value written at four times itself plus 20 and forwarded to calls. It also supplies the value later stored through the third shared-word-state snapshot.

The shared selector’s storage width is unresolved. The 17-through-272 destination bound applies to explicit unsigned-byte selectors, not automatically to these shared-selector accesses. No dependency-preservation guarantee permits merging their three read events.

### Records and additional byte effects

Later record-like activity reads a 32-bit value at a derived base and another at base plus 4. A base-plus-12 address is passed to dependencies. Only those relationships are established; field meanings, total size, and ownership are unknown.

Other direct effects include:

- Paired byte writes at a derived base plus 17 and plus 1, in that order.
- A byte write at a scaled base plus 28.
- A byte value of 8 at a retained base plus 17, followed by calls, then a byte value of 5 at that same destination.
- Fresh selector reads before later selected stores, even where earlier selector sources recur.

### Fixed 0x44 reads versus a displaced read

Numeric address 0x44 is read as a 32-bit memory location **three separate times**:

1. After the byte assignment of 8, its contents supply a call argument.
2. After intervening dependency calls and the byte assignment of 5, its contents supply another call argument.
3. Much later, after additional calls and memory activity, its contents supply a word store at eight times a dependency result plus 20.

These are fresh reads, not repeated use of one captured value. A dependency may alter the fixed location between them. Caching one value for all three requires an unestablished preservation or read-stability guarantee.

After the third fixed-location read and further calls, a different 32-bit read uses **a computed displacement plus 0x44**. The displacement is obtained from a dependency result by retaining its low thirty bits and shifting right by twenty. Its range is 0 through 1,023; the resulting numeric source range is 0x44 through 0x443.

This displaced read is not established to access the fixed location. It aliases address 0x44 only when the displacement is zero. Its contents are stored at another dependency-selected word destination plus 20.

### Shifted-result state and terminal repetition

A later unsigned 32-bit dependency result is logically shifted right by eighteen and assigned to shifted-result state. The assigned value ranges from 0 through 16,383. Further calls and byte/word effects follow, including fresh byte reads from numeric address 1.

Immediately before terminal repetition, a dependency result shifted left by two establishes a word. A selector read from address 1 chooses a destination receiving its low byte.

Each terminal iteration contains dependency calls, a fresh selector read from address 1, and a selected byte store. The first iteration stores bits 22 through 29 of the pre-entry word. Before the next iteration, the captured extraction source is explicitly replaced with zero; later iterations therefore store zero, conditional on the represented value flow.

A separate call-argument word is refreshed from dependency results each iteration. Thus the later zero byte stores do not make the loop’s calls or arguments constant. No loop exit is represented.

## Side effects

The direct write set includes argument-address-derived storage, dependency-derived storage, low numeric byte destinations, word destinations at computed bases plus 20, and shared state. Dependency effects are additional and unknown.

No complete write-set bound follows from the explicit inputs. Nor is there an established allocation, release, retention, borrowing, or ownership-transfer protocol. Returned addresses are not proven newly allocated, writable, or stable across calls.

No rollback, cleanup path, explicit error return, validation failure, or recovery handler is visible. A fault or nonreturning dependency may leave all earlier effects observable.

No locking, atomicity, synchronization, reentrancy, or inter-thread visibility guarantee is established. The stated access order is not a transactional guarantee.

## Dependencies

**F-94d6b363aaab** is the only supplied mapped opaque function ID. No opaque IDs are supplied for the indirect callees; their identities remain **documented_only**. No dependency IDs or semantic API names are invented.

Visible boundaries include calls with no recovered explicit arguments, calls with one through four represented arguments, result forwarding, represented 32-bit and split 64-bit results, and auxiliary call-associated outputs.

For every unresolved dependency, memory effects, global preservation, ownership behavior, failure signaling, and termination are unknown. Equal-looking call sites do not establish a common callee or interchangeable behavior.

## Acceptance examples

These are conditional criteria, not executed tests. All require that execution reaches the relevant region and that necessary accesses and calls permit continuation.

1. **Halfword payload and order.** With fourth argument 0xABCD and distinct valid destinations, the doubled-address store contains 0xABCD. The 128-times destination receives four 0xABCD writes followed by four zero writes, interleaved with the eight 64-times-destination writes.

2. **Narrowing.** Under 32-bit bit-vector arithmetic, an odd third-argument address shifted left by fifteen has low halfword 0x8000; an even address yields zero. This is an arithmetic criterion, not permission for an unaligned access.

3. **Different shared-base snapshots.** If the three shared-base reads return 1, 2, and 3 respectively, the first two clear destinations are 192 and 64. The remaining clears target 1,048,576 and 524,288 twice in alternating order. Using one base snapshot would differ.

4. **Selector endpoints and freshness.** An explicit byte selector of 255 selects address 272, not an eight-bit-wrapped address. If a later reread returns 9 instead of 3, that later destination is 26 rather than 20.

5. **Different word-state snapshots.** If the pre-clear snapshot is 3, its five-bit-shift-derived stored value is 96. If the two post-clear reads return 0x004000A5 and 2, the relevant byte values are 0xA5 and 1, while the later scaled word destination is 0x04000014. The destination must not be derived from the earlier post-clear snapshot.

6. **Different shared-selector snapshots.** If its three reads return 3, 9, and 12, their immediate destinations are 20, 26, and 29. The retained third snapshot selects the subsequent word read at address 768. Intervening calls do not authorize reuse of the first selector.

7. **Independent fixed-location reads.** If the three reads at 0x44 return 11, 22, and 33, the two call arguments use 11 and 22 respectively, and the later word store uses 33. A subsequent displaced read with displacement 7 accesses 0x4B, not 0x44.

8. **Unsigned extraction and terminal distinction.** A result of 0xFFFFFFFF shifted right by eighteen yields 0x3FFF. Separately, a terminal pre-entry word of 0x00400000 produces a pre-loop byte value of zero, a first-loop byte value of one, and later loop byte values of zero.

9. **Interrupted execution.** If a dependency does not return, later direct effects are not required to occur. Earlier effects are not required to be undone.

## Uncertainties

The following remain **documented_only**:

- Application purpose and fidelity of the represented control flow.
- Actual calling convention and implicit entry requirements.
- Dependency identities, contracts, and auxiliary-output interpretation.
- Whether split wide results are true wide returns or register-pair representations.
- Ambiguously typed shared-storage widths and overlapping storage relationships.
- Shared-base read stability, including the three adjacent reads.
- Address validity, alignment, byte order, and ordinary-memory versus device semantics.
- Signed overflow, signed shifts, pointer conversion, and universal wraparound behavior.
- Ownership, lifetime, concurrency, error handling, and recovery.

Separate reads are established statically; an execution model that exposes different values at those reads is not established. Neither stability nor instability is assumed.

## Evidence

This contract derives from the supplied static representation, independently of the prior draft’s claims. No runtime execution or tests have been performed.

Evidence includes explicit access widths, the three shared-base reads before clearing, distinct shared-word-state and shared-selector reads, three fixed-location 0x44 reads, the separate displaced read, call boundaries, truncations, shifts, and terminal repetition.

The supplied representation reports omitted unreachable regions, overlapping symbols, and delayed elimination of unused operations. Those reports limit confidence in completeness; they do not establish behavior for omitted regions.

Application intent remains inference. Unresolved behavior is documented rather than replaced with conventional buffer semantics, cached shared state, assumed dependency preservation, invented ownership, or a normal-return path.
