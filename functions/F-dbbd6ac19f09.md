<!-- Trusted provenance: F-dbbd6ac19f09; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dbbd6ac19f09

## Purpose

F-dbbd6ac19f09 performs an ordered initialization and state-update trace, then enters an unconditional loop of indirect calls and byte writes. The supplied static representation has no normal return path.

Its contract concerns memory accesses, retained values, indirect-call arguments, and their ordering—not a returned calculation. Successful progress depends on incoming execution state beyond the explicit arguments, executable indirect targets, and valid mappings for arithmetically constructed addresses, including numeric address zero.

**Established static evidence:** repeated halfword stores; separate global reads; byte and word accesses; consumption of primary and secondary call outputs; and a terminal loop without an exit condition.

**Inferred intent:** initialization followed by persistent processing is plausible. Device, protocol, application, and hardware-register semantics are not established.

**Unknown:** whether the representation accurately captures the complete executable behavior and its calling convention. This contract does not repair suspicious arithmetic or replace unresolved accesses with safer behavior.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the body. |
| Second argument | 32 bits | No explicit use in the body. |
| Address-bearing argument, **A** | 32-bit address representation | Halfword destination and numeric seed for other addresses and arguments. |
| Initial value, **V** | 16 bits | Repeated opening halfword stores. |

“No explicit use” does not establish that dependencies cannot observe residual argument state.

A is not merely an array base. Multiplying A constructs a numeric address; it does not denote an element index within a known allocation.

Additional incoming state supplies:

- A control/address value used to construct the first indirect target.
- A represented 32-bit value shifted left by four for the first call.
- A represented signed 16-bit value shifted left by five for opening stores.
- Secondary call outputs subsequently used as addresses or arguments.

Their entry conditions and ABI are **documented_only**.

### Outputs, storage, and preconditions

There is no explicit return value. If every reached access succeeds and every dependency returns, execution eventually remains in the terminal loop.

Every reached destination must permit its actual access width. Every reached call target must support the invocation actually made. Alignment, address permissions, volatility, and memory-mapped behavior are **documented_only**. Nonzero A does not establish safety.

For global dependencies, this document uses the following storage labels:

| Label | Identification |
|---|---|
| **Seed global** | Numeric global read three times immediately after the opening A-derived stores. |
| **Reset global** | Global repeatedly explicitly cleared during halfword initialization. |
| **Selector global** | Global labelled Reset_1 in the supplied data. |
| **Auxiliary global** | Global labelled _NotUsed in the supplied data. |
| **Low-word global** | Global labelled _DAT_00000044 in the supplied data. |
| **Shift-result global** | Global receiving a result logically shifted right by 18. |

These labels distinguish represented accesses, not independently verified, disjoint storage objects. Overlap warnings prevent assuming independence.

## Behavior

### Widths and arithmetic

The representation contains 8-, 16-, 32-, and 64-bit quantities. Address-bearing arithmetic is predominantly represented at 32 bits. Some results are represented as 64 bits and separated into low and high 32-bit components.

**L8(x)** and **L16(x)** mean the numerical low eight and sixteen bits. A byte or halfword store retains only those bits. A word load narrowed to a byte does not explicitly overwrite neighboring destination bytes.

Unsigned right shifts are logical:

- A 30-bit mask followed by a right shift of 20 selects ten bits.
- An unsigned 32-bit right shift of 22 selects a different ten-bit field.
- An unsigned 32-bit right shift of 18 produces at most fourteen bits; shifting that result right by 19 produces zero.

Signed shifts and signed multiplications may exceed their represented range. A 32-bit modular interpretation is conditional on the target arithmetic model; portable signed-overflow behavior is not established.

Endianness is unknown. Numerical low-byte selection must not be identified with a physical byte position without additional evidence.

### Opening calls and A-derived stores

Four indirect calls occur before the first explicit store. The first receives twice A and the additional incoming 32-bit value shifted left by four. Following an intervening call, another receives twice A in both displayed argument positions. A fourth call follows.

After those calls return, the halfword-store trace is:

1. V at 2A.
2. The incoming signed halfword shifted left by five, narrowed, at A.
3. V at 128A.
4. The same shifted incoming value, narrowed, at 64A.
5. Three consecutive pairs: V at 128A, then L16(128A) at 64A.
6. Four consecutive pairs: zero at 128A, then L16(128A) at 64A.

No explicit call intervenes within these stores. Repetition remains observable even when addresses and values coincide.

### Three separate opening global reads

The next six halfword stores depend on **three distinct reads**, not one shared snapshot:

| Read order | Retained value and use |
|---|---|
| First | Retained seed for the final four stores. |
| Second | Captured to construct the destination scaled by 32. |
| Third | Used to construct the first destination, scaled by 64. |

All three reads precede the six stores. The store order is:

- Zero at 64 times the third read.
- Zero at 32 times the second read.
- Zero at 1,048,576 times the first read.
- Zero at 524,288 times the first read.
- The preceding two destinations again, in the same order.

There is no explicit call between these reads and stores. Nevertheless, equality of the three observations is not established: unresolved access semantics, external mutation, or overlapping storage may matter. The second address is retained; it is not reconstructed by rereading the global when its store occurs.

The Reset global is then explicitly cleared.

### Call-mediated halfword initialization

Further initialization interleaves indirect calls, repeated Reset-global clears, result extraction, and halfword stores.

Displayed arguments include zeros; duplicated results; results shifted left by eight; separated low and high result words; and values shifted by 2, 16, 18, 19, 21, 25, or 28. These are argument dependencies, not evidence of allocation, conversion, or transfer APIs.

Several groups form an address seed by shifting a high result word left by 16. Store destinations include:

- Twice that seed.
- The seed itself.
- The seed plus a field obtained by masking it to 24 bits and shifting right by 14.
- 256 times the seed.
- That scaled destination plus a later call result.

The mask-and-shift offset is at most 1,023. Stores to twice a seed may surround another store and must remain distinct.

Under a confirmed 32-bit bit-vector interpretation, a seed shifted left by 16 has zero low sixteen bits. Narrowing that seed, or further left shifts of it, therefore produces a zero halfword. This does not independently justify replacing every group value with zero: some values are carried from preceding groups or selected differently.

One halfword value is obtained from a ten-bit field selected using a 30-bit mask and right shift of 20, then shifted left by 15. After halfword narrowing, only that field’s lowest bit survives.

The phase ends with writes through narrowed or rescaled seeds, repeated clears at scaled destinations, and another Reset-global clear.

### Literal-zero and secondary-output destinations

A subsequent phase explicitly sets local numeric state to zero and calls dependencies with zero-derived arguments. It then performs twelve represented halfword-zero stores whose destinations reduce to numeric address zero.

These are actual represented accesses, not guarded null handling or a fallback. Their validity is unknown.

Later call results supply another destination, cleared first at twice the destination and then at the destination. Four subsequent groups consume secondary call outputs as halfword destinations. The first three perform two repeated pairs of stores; the fourth performs one pair.

The Auxiliary global is then explicitly assigned zero before the long byte-and-word update phase.

### Byte-selected updates and word fields

A recurring update reads an unsigned byte and stores a byte at numeric address **17 plus that byte’s value**. Such destinations lie between 17 and 272 inclusive. The selector byte is not a full-width pointer load.

Recurring forms include:

- Loading a word at a retained base plus 4 and storing L8 of that word.
- Reading selector storage at a calculated address plus 1.
- Clearing a selected byte destination after intervening calls.
- Advancing a retained base by 8.
- Storing words at calculated bases plus 20.
- Constructing distinct addresses with multipliers including 4, 8, 16, 128, 512, 1,024, and 2,048.

These offsets do not establish an object layout. A word at one scaled address plus 20 need not belong to the same object as a byte at another scaled address plus 17.

When a single represented assignment contains both a source-word read and a destination-selector read, both precede the store. Their relative machine-level order is **documented_only**. Neither may be moved across an intervening explicit call on the strength of that uncertainty.

### Selector-global observations

Three separate Selector-global observations have distinct roles.

**First observation, during the long byte-update phase.** After a five-call sequence, the global is converted to a 32-bit unsigned value and retained. A byte zero is stored at that value plus 17. Five more calls precede another word-to-byte selected update.

The retained global value subsequently supplies displayed arguments, including a left shift by two. After intervening calls, a selector byte is read at **twice that retained value plus 1**; zero is stored at the selector byte plus 17. This byte read is not a fresh Selector-global read.

**Second observation, after the later Auxiliary-global clear.** A fresh Selector-global read supplies the destination for a byte store of L8 of a retained Auxiliary-global observation. This occurs after the Auxiliary read and five intervening calls.

**Third observation.** Nine calls follow the preceding byte store. The Selector global is then read afresh and retained. At this new value plus 17, the function stores L8 of the retained Auxiliary value logically shifted right by 22.

Five further calls precede a word load at **64 times the third Selector-global observation**. That word is retained and stored at four times its own numerical value plus 20.

The third observation is reused for this address construction; there is no additional Selector-global read at the word load. Its value need not equal either earlier observation. Because the declaration width of this global is absent, the 17–272 bound for byte-loaded selectors must not be applied to these direct global-derived destinations.

### Auxiliary-global observations and retention

The Auxiliary global has three meaningful reads, separated from its explicit zeroing and from one another.

**First read.** During later word-state construction, immediately after a word store derived from a masked call result, the function captures the Auxiliary global. Seven indirect calls follow. A word is then stored at four times the final result plus 20, using the captured Auxiliary value shifted left by five.

The capture precedes those calls. A dependency mutation does not replace the captured value used by that store.

**Later clear and second read.** After descriptor-related updates, the function explicitly writes zero to the Auxiliary global. Five calls follow, then a word-zero store at four times a result plus 20. Only afterward does it read the Auxiliary global again.

This fresh observation is retained across subsequent calls. It supplies:

- The first later Selector-global-derived byte write.
- Shifted arguments, including a left shift by two and a logical right shift by six.
- The later byte write using its logical right shift by 22.

It is not guaranteed to be zero: dependencies intervene between the explicit clear and this read, and the intervening word store may alias relevant storage.

**Third read.** After the retained third Selector-global observation has supplied a word load and that loaded word has been stored at four times itself plus 20, the Auxiliary global is read again. This new value constructs an address scaled by 33,554,432.

That address is retained across five calls. The previously loaded word is then stored at the retained address plus 20. Neither the earlier Auxiliary observation nor a reread after those calls substitutes for this address seed.

### Low-word-global and low-address reads

The Low-word global is observed separately at three points:

1. A retained pointer-like value supplies a word load, shifted left by ten. The function writes byte 8 at that pointer plus 17, then reads the Low-word global as an argument to the following call.
2. After five calls, byte 5 is written at the same retained pointer plus 17. The Low-word global is read afresh as an argument to the next call.
3. Much later, following further calls and byte updates, a fresh Low-word-global read supplies a word store at eight times a newly returned value plus 20.

The first two argument values are not one cached observation. The byte writes occur before their respective global reads and may matter if storage overlaps.

For the third use, the returned value is retained in two derived forms: four times that value for subsequent addressing, and a ten-bit field selected by masking to thirty bits and shifting right by 20.

Five calls follow the direct global-to-word update. A separate **32-bit load at numeric address 0x44 plus the retained ten-bit field** then supplies a word store at four times the latest result plus 20. This is a new memory access, not reuse of the previously loaded global value.

Its starting address ranges from 68 through 1,091. Even when the selected field is zero, intervening calls prevent assuming equality with an earlier Low-word-global observation. Exact symbolic-storage aliasing remains unresolved.

### Other later state construction

Other groups store words at scaled addresses plus 20 and write bytes at offsets 17 and 1. Two successive byte-pair groups each write the same retained byte first at offset 17 and then at offset 1.

Descriptor-like accesses read words at offsets 0 and 4 and pass an address advanced by 12 to a dependency. One sequence retains the first word across calls while rereading selector storage derived from it. These accesses establish neither a complete descriptor format nor ownership.

Another explicit byte store targets a derived base plus 28.

A later unsigned result is shifted right by 18 and written to the Shift-result global before being passed onward. Another result is shifted right by 18 without the same explicit global assignment. Subsequent right shifts of these fourteen-bit-or-smaller values by 19 produce zero.

### Terminal repeating behavior

Before the loop, a numeric selector base is zero. An initial unsigned payload is formed by shifting a call result left by two. The function reads a selector byte at numeric address 1 and stores L8 of the payload at that selector plus 17.

Each iteration contains two five-call groups:

- The first begins with the current payload and the current selector shifted left by 18. After five calls, address 1 is read again, and a byte is stored at the newly read selector plus 17.
- The second begins with a preceding result shifted left by two. Its final result, shifted left by two, becomes the next payload.

The first iteration’s byte store uses L8 of the initial payload logically shifted right by 22. At every iteration end, the separately retained extraction value becomes zero. Consequently, all subsequent loop byte stores have explicitly computed value zero, regardless of later payloads.

There is no visible exit, delay, normal return, or recovery branch.

## Side effects

Explicit effects include halfword initialization stores, byte stores, word stores and loads, separate global observations, repeated global clears, and the Shift-result-global assignment.

The original halfword at A is not explicitly read before replacement.

Arithmetic destinations may alias each other, globals, selector storage, or dependency-visible memory. Repeated equal stores remain part of the trace. No transaction, rollback, lock, atomicity, or synchronization guarantee is established.

No allocation, ownership transfer, release, lifetime extension, or callee memory-preservation guarantee is established.

There is no structured error result or validation path. A fault or nonreturning dependency may leave any completed prefix of effects in place.

## Dependencies

**F-000000000001** is a documentary opaque reference for the unresolved indirect-call dependency set. It is not a resolved implementation identity and does not imply a common target.

Its represented invocations have zero through four displayed arguments. Results may be ignored, represented as 32 bits, represented as 64 bits split into two words, or accompanied by secondary outputs later consumed as destinations or arguments.

Omitted arguments are not established as zero. Similar target-construction patterns do not prove identical targets.

Calling convention, secondary-output validity, memory effects, global preservation, allocation behavior, and nonreturning behavior are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Distinct opening observations.** If the Seed-global reads yield 3, 5, and 7 in order, the first two halfword clears target 448 and 160. The remaining four target 3,145,728 and 1,572,864 alternately. Using one seed for all six is incompatible.

2. **Halfword narrowing.** For an incoming halfword of 0x1234, the shift-left-by-five store contributes 0x4680.

3. **Retained Auxiliary value.** If its first read yields 3 and a dependency subsequently changes the global to 9, the later captured-value word store uses 96, assuming the indicated arithmetic interpretation.

4. **Post-clear reread.** If calls change the Auxiliary global to 0x00400003 after its later clear, its second read captures that value. The later direct-selector byte writes use 0x03 and 0x01, not presumed zeros.

5. **Separate selector observations.** If the second and third Selector-global reads yield 32 and 48, their byte destinations are 49 and 65. The subsequent retained-selector word load starts at 3,072.

6. **Fresh scaled-address seed.** If the third Auxiliary read yields 2, the retained scaled destination is 67,108,864 plus 20. Mutating the global during the following calls does not reconstruct that destination.

7. **Fresh low-word observations.** If the Low-word global changes between its two call-argument reads, each call receives its respective observation. If a later retained ten-bit field is 7, the separate derived word load starts at address 75.

8. **Byte-selected addressing.** A selector-byte read of 0xFF produces destination 272. A numerical word of 0x123456AB narrowed for that store contributes 0xAB only.

9. **Terminal evolution.** With initial payload 0x00400000, the first loop extraction byte is 1. Later extraction bytes are zero; dependencies may independently modify memory between these stores.

10. **Failure and termination.** An unmapped zero destination has no specified error return. With valid accesses and returning dependencies, acceptance is ongoing terminal-loop activity, not completion.

## Uncertainties

The following remain **documented_only**:

- ABI, hidden inputs, secondary-output conventions, and function-boundary accuracy.
- Signed-overflow and signed-shift interpretation.
- Global declaration widths where omitted.
- Endianness, alignment, permissions, volatility, and external mutation.
- Symbol overlap and aliasing, including the Low-word global’s exact storage mapping.
- Indirect target identities and all unprovided dependency contracts.
- Relative read order within compound assignments.
- Address provenance, ownership, and lifetime.
- Hardware meaning and application intent.
- Behavior in omitted regions flagged as unreachable.

These gaps prevent treating the explicit arguments as a complete standalone invocation contract.

## Evidence

This contract is based only on the supplied static representation. Established evidence includes access widths, distinct global-read occurrences, captured-value reuse, numeric scaling, narrowing, call boundaries, secondary-output consumption, and unconditional repetition.

Warnings concerning removed regions and overlapping symbols limit completeness and storage interpretation; they do not establish replacement behavior.

No implementation access, runtime execution, memory tracing, ABI validation, or runtime tests have been performed. All acceptance examples are conditional.
