<!-- Trusted provenance: F-2da9cee1553b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2da9cee1553b

## Purpose

F-2da9cee1553b performs an ordered sequence of indirect calls and byte, halfword, word, and global-memory writes. Its final represented region repeats indefinitely without an exit condition. No normal return path is represented.

The established behavior concerns execution state, numeric address transformations, and externally observable memory accesses. A device-initialization, reset, buffer-processing, or protocol interpretation is not established.

This contract distinguishes:

- **Established:** directly supported by the supplied static representation.
- **Inferred intent:** an interpretation, not an acceptance requirement.
- **documented_only:** an unresolved property or an explicitly identified limit of this document’s coverage.

All later behavior is conditional on preceding accesses completing and preceding calls returning. This document specifies the initial sequence, halfword stages, meaningful global-access distinctions, and final loop in detail. The extended finite selector-copy and word-state region has an explicit coverage limitation below; that limitation does not imply that its represented operations are unknown.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use. |
| Second | Opaque 32-bit value | No explicit body use. |
| Third | Address represented as a pointer to a signed 16-bit element | Used as a numeric address, as a direct halfword destination, and as the basis of scaled destinations. |
| Fourth | Opaque 16-bit value | Supplies initial halfword writes. |

The third input is not established to reference an array. Multiplying its numeric address by 64 or 128 is not equivalent to adding an element offset.

Additional entry-state inputs are required:

- An execution-address value used to construct the first call target.
- A 32-bit incoming value passed to that call after a left shift of four.
- A signed 16-bit incoming value used in early writes after a left shift of five.

The four explicit inputs therefore do not completely determine execution.

### Outputs, validity, and ownership

There is no represented explicit return value. Outputs are memory effects and dependency effects.

Every reached call target must support execution, and every reached memory address must support the represented access. A valid third-input pointer alone is insufficient: the sequence includes accesses to numeric addresses zero and one and reads of a word at numeric address 68.

No null, bounds, alignment, or dependency-success checks are represented. Fault handling, alignment requirements, and actual calling convention are **documented_only**.

No allocation, release, ownership transfer, or lifetime guarantee is established. Unknown dependencies must not be assumed to preserve globals, retain pointers, or release memory.

## Behavior

### Width and notation

Addresses and ordinary arithmetic results are represented through 32-bit quantities. Stores transfer:

- Eight bits for a byte.
- Sixteen bits for a halfword.
- Thirty-two bits for a word.

Narrowing retains the destination width’s low bits. Represented paired results contain low and high 32-bit portions; these are distinct dependency channels.

In this document, “low halfword” and “low byte” mean those explicit narrowings. Logical right shifts apply where the represented operand is unsigned. Signed-left-shift and signed-overflow semantics are not resolved by the supplied material. Examples requiring ordinary 32-bit bit-pattern arithmetic state that condition.

For halfword-stage descriptions:

- \(M(b)=((b\mathbin{\&}0x00FFFFFF)\mathbin{\gg}14)\).
- A destination \(b+M(b)\) is a numeric byte address, not a halfword-element offset.
- A call listed without arguments has no represented explicit arguments; this does not establish an argument-free machine interface.

### Initial calls and input-derived stores

Four calls precede the first explicit store:

1. A call to the entry-state-derived target, receiving the third input’s numeric address shifted left one and the additional incoming 32-bit value shifted left four.
2. A call without represented arguments.
3. A call receiving twice the third input’s numeric address in both argument positions.
4. A call without represented arguments.

The first target is formed by adding 0xFD8 to the incoming execution address. Later targets are constructed from embedded control values; dependency identities are unresolved.

Let \(p\) denote the third input’s numeric address, \(v\) the fourth input, and \(h\) the low halfword of the incoming signed 16-bit value shifted left five. The following halfword stores occur without intervening calls:

| Order | Destination | Value |
|---|---:|---|
| First | \(2p\) | \(v\) |
| Second | \(p\) | \(h\) |
| First scaled pair | \(128p\), then \(64p\) | \(v\), then \(h\) |
| Next three scaled pairs | \(128p\), then \(64p\), for each pair | \(v\), then low halfword of \(p\ll7\) |
| Final four scaled pairs | \(128p\), then \(64p\), for each pair | Zero, then low halfword of \(p\ll7\) |

Each repeated store is a separate represented event. Destinations need not be disjoint.

### Initial global-seed reads and clearing

Independent role labels identify globals without assigning application meaning:

- **Scaling seed:** the global used for the next six halfword destinations.
- **Clear marker:** the global explicitly cleared five times.
- **Word-state global:** another global initially assigned zero and used later.
- **Address-seed global:** a separately accessed global used for selected destinations and a retained address snapshot.
- **Shifted-result global:** the global later assigned a logically shifted call result.

The scaling seed is evaluated **three times before the first of the six stores**, in this order:

1. A read retained for the final four destinations.
2. A fresh read used to form the 32-times destination.
3. A fresh read used to form the first, 64-times destination.

The six halfword zero stores then target, in order:

1. 64 times the third read.
2. 32 times the second read.
3. 1,048,576 times the first read.
4. 524,288 times the first read.
5. 1,048,576 times the first read.
6. 524,288 times the first read.

These are distinct represented evaluations. This distinction does not assert volatility, concurrency, or that the three reads necessarily return different values.

### Early call boundaries and the first three marker clears

The clear marker’s first zero assignment follows those six stores.

Four calls follow: a four-zero-argument call, an argument-unspecified call, a two-zero-argument call, and an argument-unspecified call. The clear marker is then assigned zero a second time.

The next eight calls have these dependencies:

- A four-zero-argument call, followed by an argument-unspecified call producing a 32-bit result.
- A call receiving that result shifted left eight, zero, the unshifted result, and zero; an argument-unspecified call produces the next result.
- A call receiving zero, zero, that next result, and zero; an argument-unspecified call produces another result.
- A call receiving the latest result, zero, the same result, and zero; an argument-unspecified call follows.

The clear marker’s third zero assignment occurs after these eight calls and before the halfword stages. None of these assignments guarantees that the marker remains zero across calls.

### Six ordered halfword stages

The stages below use a recurring **four-call exchange**:

1. A call with the listed arguments.
2. A call without represented arguments, producing a paired result.
3. A call receiving that result’s low portion, high portion, and a listed carry argument.
4. A call without represented arguments.

This describes caller-side event ordering, not a shared callee identity.

Each stage contains two such exchanges and then four more calls:

- A call receiving the second exchange’s high result shifted left 19 and shifted left 16.
- An argument-unspecified call producing a result.
- A call receiving that result.
- An argument-unspecified call.

The stage’s write base is the second exchange’s high result shifted left 16. Thus each stage has twelve calls before its initial store cluster.

| Stage | First exchange’s arguments | First carry |
|---|---|---|
| 1 | Four zeros | Zero |
| 2 | Base 1 shifted left 21, 18, 8, and 18 | Base 1 shifted left 18 |
| 3 | Base 2 shifted left 19, 16, 8, and 16 | Base 2 shifted left 16 |
| 4 | Displacement 3 shifted left 19 and 16; base 3 shifted left 8; displacement 3 shifted left 16 | Displacement 3 shifted left 16 |
| 5 | Displacement 4 shifted left 19 and 16; base 4 shifted left 8; displacement 4 shifted left 16 | Displacement 4 shifted left 16 |
| 6 | Displacement 5 shifted left 19 and 16; base 5 shifted left 8; displacement 5 shifted left 16 | Displacement 5 shifted left 16 |

For odd-numbered stages, the second exchange receives the first exchange’s high result shifted left 19 and shifted left two. Its carry is that same high result shifted left 16.

For even-numbered stages, the second exchange receives the first carry shifted left 28 and the first exchange’s high result shifted left 16. Its carry is the first carry shifted left 25. Successive shifts must not be silently replaced by wider arithmetic.

The halfword effects are:

| Stage | Ordered effects |
|---|---|
| 1 | At twice base 1: zero. At base 1 plus \(M(\text{base 1})\): zero. At twice base 1: low halfword of base 1 shifted left two. At base 1: low halfword of base 1 shifted left eight, retained for stage 2. |
| 2 | At twice base 2: zero. At base 2 plus its masked offset: the halfword retained from stage 1. At twice base 2: zero again. At base 2: low halfword of base 2 shifted left eight, retained for stage 3. |
| 3 | At twice base 3: low halfword of base 3. At base 3 plus its masked offset: the halfword retained from stage 2. Two calls intervene before the remaining stores. |
| 4 | At twice base 4: zero. At base 4 plus its masked offset: the halfword retained from stage 3. Two calls intervene before the remaining stores. |
| 5 | At twice base 5: zero. At base 5 plus its masked offset: the halfword retained from stage 4. Two calls intervene before the remaining stores. |
| 6 | At twice base 6: zero. At base 6 plus its masked offset: the halfword retained from stage 5. Two calls intervene before the remaining stores. |

For each of stages 3–6, the intervening calls are a call receiving that stage’s base and an argument-unspecified call producing its displacement. The subsequent stores target the displacement plus 256 times the base, then 256 times the base:

| Stage | First value | Second value, also retained |
|---|---|---|
| 3 | Low halfword of \((((b\mathbin{\&}0x3FFFFFFF)\gg20)\ll15)\), using base 3 | Low halfword of base 3 shifted left eight |
| 4 | Zero | Low halfword of base 4 shifted left ten |
| 5 | Zero | Low halfword of base 5 shifted left eight |
| 6 | Zero | Low halfword of base 6 shifted left eight |

The displacement is a returned numeric value, not a validated offset.

After stage 6, a further base is formed by masking base 6 to 24 bits and logically shifting right eight. The ordered halfword writes are:

- At twice that further base: low halfword of displacement 6.
- At that further base: the halfword retained from stage 6.
- At twice base 6: low halfword of displacement 6.
- At base 6: zero.
- The preceding two writes repeated in the same order.

Finally, using base 6 logically shifted right 16 as a seed, four halfword zero stores target 8,388,608 times the seed, 4,194,304 times the seed, and those two destinations again.

The clear marker’s **fourth** zero assignment follows this tail.

### Zero-derived and result-derived clearing

Seven call pairs follow the fourth marker clear. Each pair contains an argument-bearing call and an argument-unspecified call. Their represented argument counts are respectively four, two, two, four, four, four, and two. Every supplied argument reduces to zero through locally established values.

Twelve consecutive halfword zero stores follow. Every destination reduces to numeric address zero, with no intervening calls. The clear marker’s **fifth** zero assignment follows this cluster.

Next:

- A four-zero-argument call and an argument-unspecified paired-result call occur.
- A call receives the pair’s low portion, high portion, and zero.
- An argument-unspecified call supplies a destination seed.
- Halfword zero stores target twice that seed and then the seed.

Four more groups each contain a three-zero-argument call and an argument-unspecified call. A secondary result-channel address supplies the following stores:

- First group: twice the address, the address, twice the address, the address.
- Second group: the same four-destination ordering.
- Third group: the same four-destination ordering.
- Fourth group: twice the address, then the address.

All these values are zero. The word-state global is then explicitly assigned zero.

### Finite byte/word region: coverage and established distinctions

**documented_only — coverage limitation:** this document does not enumerate every call, selector-copy round, or word-state transition between the word-state global’s first zero assignment and its second zero assignment. Within that interval, the complete per-call argument sequence, every selector origin, every retained snapshot, and every read/write ordering are unspecified **by this document**. They are represented in the supplied source; they are not unresolved merely because the callees are unknown. The observations below do not constitute an exhaustive replacement for that sequence.

Established distinctions retained here include:

- After the first word-state clear, five calls precede a word zero store at four times a result plus 20. Five more calls precede a selected-byte write.
- A selected-byte operation reads an unsigned byte and writes at its numeric value plus 17. Such destinations range from 17 through 272.
- Repeated selector reads separated by calls are fresh reads, not reuse of an earlier selector.
- Some copies transfer the low byte of a 32-bit read. Other writes use shifted or masked retained values.
- Word destinations include scaled values plus 20. Other accesses use offsets four and 68.
- Two record-like sequences read words at offsets zero and four and use an address 12 bytes beyond the record base in later calls. These accesses do not establish a complete object layout.

The meaningful global and fixed-location accesses in this interval are individually distinguished:

| Access | Established dependency |
|---|---|
| First address-seed-global read | Its freshly read numeric value selects a byte-zero destination at that value plus 17; that read is not a prior byte selector. |
| First word-state-global read | Captured after a word-state store, retained across calls, and later written shifted left five to a result-derived word destination. |
| First fixed-address-68 word read | Supplied to a call after a byte value of eight is written at offset 17 in a retained address-derived region. |
| Second fixed-address-68 word read | Performed for a later call, after intervening calls and after the region’s offset-17 byte changes to five. It is not reuse of the first fixed-word snapshot. |

### Later finite snapshots and global accesses

The second explicit word-state-global clear follows the later record-oriented selected-byte operations.

Five calls follow that clear; a word zero is stored at four times their final result plus 20. The word-state global is then read into a retained snapshot. Five more calls occur before a byte write of that snapshot’s low byte to a destination formed using a **fresh second read** of the address-seed global plus 17.

Subsequent calls consume the retained word-state snapshot, including a left-shifted argument and a logically right-shifted-by-six argument. A **third fresh address-seed-global read** supplies another destination, where the low byte of the retained word-state snapshot logically shifted right 22 is written.

That third address-seed value is itself retained across five calls. Only afterward is a word read at 64 times the retained value. The current global must not be substituted for this retained address snapshot.

The word just read is stored at four times its own numeric value plus 20. A fresh word-state-global read forms a destination seed by multiplication by 33,554,432. That destination seed is retained across another five calls, after which the previously read word is stored at the retained seed plus 20.

Later established effects include:

- Two selected-byte writes based on a retained address plus one: first a shifted call result’s low byte, then a masked-and-right-shifted value. Calls intervene, and the selector is reread.
- A **third separate read** of the fixed word at numeric address 68, stored at eight times a call result plus 20.
- After intervening calls, a different word read at a masked-result-derived value plus 68. This is not necessarily the fixed address 68 and is not reuse of its snapshot.
- Further selected-byte writes whose selector locations are reread after calls.

A call result logically shifted right 18 is explicitly assigned to the shifted-result global. A call receiving that shifted value three times and an argument-unspecified call follow; a selector is then read from address one for a byte-zero write.

Five more calls begin with arguments consisting of the shifted value shifted left three and logically shifted right 19. Address one is reread, and zero is written at the new selector plus 17. This selector is retained for a subsequent result-derived word store.

Later, another result is logically shifted right 18 and supplied to a call, followed by an argument-unspecified call. A secondary result-channel value selects the destination at four times that value plus 20; the stored word is the previously retained selector.

Further represented word stores propagate retained scaled results through destinations of the forms four times a result plus 20 and sixteen times a result plus 20. Their complete intervening call ledger is **unspecified by this document**, rather than treated as unknown dependency behavior.

### Final unconditional repetition

Immediately before the loop:

- A final result shifted left two establishes the current shifted-result value.
- Address one is read as an unsigned selector byte.
- The shifted result’s low byte is written at the selector plus 17.
- A separate retained byte-source value initially equals that shifted result.

Each iteration has **ten calls**, divided by a selector read and byte write.

The first five calls are:

1. A call receiving the current shifted result and the **previously retained selector shifted left 18**.
2. Three successive calls without represented arguments.
3. A fifth call without represented arguments, whose result supplies the next group’s first argument.

Only after these five calls is address one reread. The new selector determines the byte-write destination, selector plus 17. The value written is the low byte of the retained byte source logically shifted right 22.

The next five calls are:

1. A call receiving the fifth call’s result shifted left two.
2. Three successive calls without represented arguments.
3. A fifth call without represented arguments.

The last result shifted left two supplies the next iteration’s current shifted result. The retained byte source becomes zero. The newly read selector remains retained for the next iteration’s first call.

Consequently:

- The first loop-body write uses the initial byte source shifted right 22.
- Every subsequent loop-body write supplies zero.
- The first call’s selector argument uses the retained selector from before that iteration’s five-call prefix.
- The write uses the fresh selector read after that prefix.

There is no represented exit test.

## Side effects

The explicit memory footprint is not bounded by the third input’s reachable objects. Numeric transformations, low addresses, globals, primary results, and secondary results all contribute destinations.

Effects are ordered, not transactional. Calls may observe earlier writes and alter memory read later. A fault or nonreturning dependency can leave an executed prefix visible. No rollback or cleanup is represented.

Repeated stores remain distinct events even when their addresses and values coincide. Whether they correspond to volatile, device, atomic, or ordinary memory accesses is **documented_only**. Synchronization, reentrancy, and concurrent behavior are likewise unresolved.

## Dependencies

The supplied opaque mapping identifies only F-2da9cee1553b. No opaque IDs for its indirect dependencies are supplied. Inventing dependency IDs or merging similarly constructed call sites would assert unsupported identity.

The exchange and call-group descriptions above identify caller-side ordering only. They do not identify functions.

For every indirect dependency, identity, actual calling convention, entry requirements, argument interpretation, memory effects, global effects, ownership effects, and return behavior remain **documented_only**. Represented result use does not establish a conventional success status or a validated pointer. No caller-side error translation is represented.

## Acceptance examples

These are conditional static examples, not executed tests.

### Separate scaling-seed evaluations

Suppose the three ordered scaling-seed evaluations yield 1, 2, and 3, and all resulting accesses are supported. The first six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

Replacing these evaluations with one captured read would not preserve this conditional trace. No claim is made about how an execution environment could produce those differing read values.

### Initial values and narrowing

With fourth input 0x1234 and additional signed 16-bit input three, the first store supplies 0x1234 at twice the third input’s address, and the second supplies 0x0060 directly at that address.

Under ordinary 32-bit bit-pattern arithmetic, a third-input address of 0x00010200 shifted left seven yields 0x00810000. Its corresponding halfword stores supply zero, not the full address-derived value.

### Calls between halfword stores

If stage 3 reaches its displacement-producing calls, its first two halfword stores have already occurred. Its displacement-plus-scaled-base store has not. A nonreturning call at that boundary leaves that distinction observable.

### Global snapshot preservation

If the third address-seed-global read yields four and intervening calls change the global to nine, the later retained-snapshot word read is at address 256, not 576.

### Zero-address cluster

If address zero supports halfword writes and the cluster is reached, twelve zero-store events occur there. Skipping them as null-pointer writes changes the represented sequence.

### Distinct fixed-word reads

If the first and second reads at numeric address 68 yield different words, the respective calls receive those different words. Reusing the first snapshot is not equivalent.

### Retained versus fresh loop selector

Suppose the retained selector is seven and the five-call prefix changes address one so that its fresh read yields nine. The iteration’s first call receives \(7\ll18\) as its second argument; the byte write targets address 26. The next iteration retains nine for its first-call argument.

### First and later loop values

If the initial retained byte source is 0x00C00000, the first loop-body selected write supplies three. Later loop-body selected writes supply zero, each using a fresh selector.

## Uncertainties

The following remain **documented_only**:

- Actual function boundary, signature, and machine calling convention.
- Architectural meaning of the additional entry state.
- Signed-shift and overflow behavior.
- Byte order, access alignment, and fault behavior.
- Global storage widths where declarations are absent, despite represented 32-bit value uses.
- Aliasing among globals, low locations, and computed destinations.
- Dependency identities, effects, and completion behavior.
- Actual reachability of all represented operations.
- Whether the unconditional repetition reflects intended executable control flow.

**Coverage limitations, not source uncertainties:** the extended finite selector-copy sequence and portions of the later word-propagation sequence are not exhaustively specified here. Their omitted caller-side effects must not be assumed absent, interchangeable, or unconstrained in the supplied representation.

**Inferred intent:** repeated clears and interleaved calls could participate in state establishment. This does not justify naming locations as hardware registers or dependencies as initializers.

## Evidence

The evidence is the supplied static representation: explicit widths, arithmetic dependencies, access ordering, repeated stores, call-result channels, global evaluations, and the unconditional loop.

The supplied notices report omitted unreachable regions and overlapping global symbols. They limit conclusions about completeness and symbol identity; they do not establish behavior for omitted regions.

No tools, external implementation access, dependency resolution, machine-level validation, or runtime tests were used. All acceptance examples are conditional deductions from static evidence, not observed executions.
