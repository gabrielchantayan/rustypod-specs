<!-- Trusted provenance: F-ee07bb3c48c8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ee07bb3c48c8

## Purpose

F-ee07bb3c48c8 performs a long sequence of indirect calls, calculated-address memory accesses, and global-state updates, followed by an unconditional repeating tail.

**Established static evidence:** the supplied representation contains no normal return. If execution reaches the final loop, all dependencies keep returning, and all accesses succeed, execution continues indefinitely.

**[INFERENCE]** The nonrepeating prefix may serve an initialization role before persistent processing. No particular device, protocol, service, or hardware function is established. Labels attached to storage do not establish its operational meaning.

This contract describes explicit behavior without assuming dependency semantics. It does not establish that the path is executable in an ordinary process: several destinations are zero or very low numeric addresses.

One supplied correction conflicts with the supplied body. The third-argument-derived group contains **three**, not four, seven-bit-shifted pairs carrying the fourth argument after the initial fifteen-bit-shifted pair. The table below follows the body; the discrepancy remains explicit under Uncertainties.

## Interface

### Explicit arguments

| Argument | Represented width or form | Established use |
|---|---|---|
| First | 32 bits | No explicit reference in the supplied body. |
| Second | 32 bits | No explicit reference in the supplied body. |
| Third | Pointer to 16-bit storage, used as a 32-bit numeric address | Supplies scaled destinations and truncated stored values. |
| Fourth | 16 bits | Supplies repeated early halfword writes. |

The third argument is not established as a conventional contiguous output buffer. Its numeric address is multiplied by factors including 2, 64, and 128. These are scaled addresses, not element offsets relative to an allocation.

The absence of explicit references to the first two arguments does not establish their complete observational irrelevance. The immediately reached indirect dependencies have incomplete interfaces and may consume incoming machine state.

### Implicit inputs

Additional represented entry state includes:

- A control-address value used to calculate the opening indirect target, with an added displacement of 4,094.
- An incoming 8-bit value used for two early byte stores.
- Another incoming machine-width quantity, shifted left by four for an early call.
- Secondary result state later used as addresses or scalar arguments.

The apparent four-argument interface is therefore insufficient to determine the complete execution.

### Outputs, termination, and validity requirements

There is no represented return value or successful-return condition. Outputs consist of memory accesses, global updates, and dependency interactions.

Following the represented path requires executable indirect targets, compatible calling conventions, valid storage for every reached access, and meaningful implicit state. Continuing past a call requires that dependency to return. Reaching later accesses may require mappings at address zero, address one, and other low addresses.

No explicit validation establishes these conditions. No visible error status, exception handler, recovery branch, or cleanup path is provided.

## Behavior

### Widths, arithmetic, and storage notation

The body represents 8-bit byte accesses, 16-bit halfword accesses, 32-bit word accesses, 32-bit address calculations, and selected 64-bit call results.

Byte and halfword stores retain the low 8 and low 16 bits respectively. Unsigned right shifts insert zeros. Splitting a 64-bit result produces its numeric lower and upper 32-bit halves; this does not establish an in-memory field order.

Many left shifts and multiplications involve signed-looking 32-bit expressions. Their overflow semantics are not fully established. Address examples using wraparound are conditional on a 32-bit machine-bitvector interpretation, not a portable arithmetic guarantee. No saturation or wider intermediate calculation is established.

For clarity, this contract assigns descriptive labels to global storage roles:

| Label | Role |
|---|---|
| **G-address** | Read before six zero-valued halfword stores. |
| **G-clear** | Repeatedly assigned zero during the halfword-processing prefix. |
| **G-state** | Assigned zero twice, with reads during intervening and subsequent processing. |
| **G-selector** | Separately read for byte destinations and a retained word-read base. |
| **G-shifted** | Receives a dependency result shifted right by eighteen. |

These labels do not assert disjoint storage, object types, or ownership. Exact global widths and overlap relationships are not fully resolved.

Access width alone does not establish endianness, alignment requirements, atomicity, synchronization, or memory-mapped device behavior.

### Opening dependency interactions

The opening indirect call uses implicit control-address state. A long ordered sequence of further indirect calls follows.

A recurring interaction obtains a represented 32-bit result and passes that result shifted left by two to another dependency. Calls with empty displayed argument lists occur between these interactions. They remain observable boundaries; an empty displayed list does not prove that a dependency receives no machine-level inputs.

Two separated groups additionally obtain a result, store the incoming 8-bit entry value at that result shifted left by three, and subsequently call a dependency with two equal arguments formed by shifting the result left by fourteen.

Each byte store precedes its corresponding two-argument call. Neither destination is visibly checked.

Before the third-argument-derived writes, dependencies receive doubled versions of the third argument and a shifted implicit entry value. Further calls occur before the concentrated store group begins.

### Third-argument-derived halfword writes

Let **P** be the third argument’s numeric address and **H** the fourth argument. Define the two stored address-derived values as the low 16 bits of P shifted left by fifteen and by seven, respectively.

The explicit order is:

| Position | Numeric destination | Halfword value |
|---|---:|---|
| First | 2 × P | H |
| Second | P | Low 16 bits of P shifted left by fifteen |
| Initial pair | 128 × P, then 64 × P | H, then the fifteen-bit-shifted value |
| Three subsequent pairs | 128 × P, then 64 × P, for each pair | H, then the seven-bit-shifted value |
| Four final pairs | 128 × P, then 64 × P, for each pair | Zero, then the seven-bit-shifted value |

The supplied body establishes **18 halfword stores** in this group. In particular, it shows three H/seven-bit-shifted pairs following the initial H/fifteen-bit-shifted pair. A fourth subsequent H pair is not present in the supplied evidence.

No dependency call intervenes within this group. Aliased destinations therefore receive the stores in the stated order. Repeated writes remain distinct access events even if their addresses and values match.

### Three global reads followed by six halfword stores

The next group contains **three separate reads** of G-address before the six writes:

1. The earliest read retains a value used by the final four stores.
2. The next read supplies the destination for the second store.
3. The latest read supplies the destination for the first store.

The stores then write zero-valued halfwords in this order:

| Store | Destination |
|---|---|
| First | 64 × the latest read |
| Second | 32 × the middle read |
| Third | 1,048,576 × the earliest retained read |
| Fourth | 524,288 × the earliest retained read |
| Fifth | 1,048,576 × the earliest retained read |
| Sixth | 524,288 × the earliest retained read |

No dependency call intervenes among these reads and stores. Nevertheless, their values cannot be merged without additional storage and concurrency guarantees. The representation explicitly contains separate reads.

### Global clearing and result-dependent halfword processing

G-clear is explicitly assigned zero five times across the prefix: three times before the extended result-dependent halfword processing, once after that processing, and once after the later literal-zero store group.

Between these clears, dependencies receive zero-valued arguments, shifted results, and combinations of retained results. Selected calls yield represented 64-bit results whose lower and upper 32-bit halves are forwarded separately.

Upper result halves also supply bases shifted left by sixteen. Result-dependent halfword accesses include:

- Stores at twice such a base.
- Stores at the base plus an offset obtained by retaining its low 24 bits and shifting right by fourteen.
- Stores at the base itself.
- Stores at a returned numeric offset plus 256 times a retained base.
- Stores at 256 times that base alone.

Calls occur between several of these accesses. Their positions matter even when explicit stored values simplify to zero.

Under a 32-bit bitvector interpretation, a base formed by shifting left by sixteen has sixteen low zero bits. Several subsequent halfword values therefore truncate to zero. Other expressions select higher bits before truncation and must be evaluated separately. Zero-valued data does not make a destination safe or remove the access.

The end of this region includes further halfword writes using a masked-and-shifted address, retained result values, and large scaled destinations.

### Literal zero-address and secondary-result groups

A subsequent group explicitly establishes zero-valued quantities and performs **twelve zero-valued halfword stores at address zero**, with no dependency call inside that store group.

These destinations do not depend on P being zero. If address zero rejects writes, execution may stop at the first access. There is no visible recovery.

After another G-clear assignment, a primary call result supplies a base for two zero halfword stores: first at twice the base, then at the base.

Four subsequent groups use unresolved secondary result state. They contain four, four, four, and two zero halfword stores respectively, alternating between twice the supplied base and the base itself.

Immediately after the last secondary-result group, **G-state is explicitly assigned zero**. This is its earlier clear, not its later clear near the end of the word-processing region.

### Byte-selected destinations and word-backed processing

The following large region interleaves dependencies with byte reads, byte writes, and word accesses.

A recurring pattern reads an unsigned byte from calculated storage and adds seventeen to select a byte-write destination. These byte-derived destinations lie in the inclusive range **17 through 272**.

Values written include zero, truncated shifted results, low bytes of words, and truncated values obtained by unsigned right shifts of twenty-two. Selector storage is often reread after dependencies. Such writes need not revisit the same destination.

Word operations include:

- Stores at scaled numeric addresses plus twenty, including scales of four and sixteen.
- Stores using larger scales, including 512 and 4,096.
- Reads at calculated bases plus twenty that influence later calls or writes.
- Retained bases with word accesses at byte offsets zero and four.
- Addresses at byte offset twelve passed to dependencies.

These relationships establish partial layouts only. They do not establish complete objects, allocation extents, or ownership.

Other explicit byte offsets include one, seventeen, and twenty-eight. One retained base receives byte values eight and then five at offset seventeen, with dependencies between those writes.

The body reads a word at fixed address 68 for dependency arguments and a later word store. It also reads words at calculated offsets from address 68. Separate reads must not be treated as a stable constant.

Where multiple reads appear inside a single compound access expression, their necessary occurrence before the resulting write is established; a stronger relative read order is not assumed without separate sequencing evidence.

### G-state and G-selector chronology

The chronology across the word-processing region is material:

1. **Earlier G-state clear:** occurs immediately after the last secondary-result halfword group.
2. **Intervening G-selector read:** supplies a byte-clear destination at the observed numeric value plus seventeen. That captured value also influences subsequent arguments and selector-address calculations.
3. **Intervening G-state read:** occurs later during word processing. Its captured value, shifted left by five, is eventually written to a dependency-result-derived word destination after intervening calls.
4. **Later G-state clear:** explicitly assigns zero again, after further byte and word processing.
5. **First post-clear G-state read:** follows dependencies and a zero word store. Its captured 32-bit value supplies a low-byte write, a byte derived by shifting right by twenty-two, and shifted dependency arguments.
6. **Later G-selector read:** supplies the destination for that low-byte write, at the newly observed numeric value plus seventeen.
7. **Subsequent G-selector reread:** occurs after dependencies. It supplies the destination for the right-shift-derived byte and is retained as the base operand of a later word read at 64 times that captured value.
8. **Second post-clear G-state read:** occurs after further dependencies and the retained-base word processing. Its value is scaled by 33,554,432 to form a word-store destination base. Dependencies intervene before the store at that base plus twenty.

The word read using the retained G-selector value supplies a value that is stored at four times itself plus twenty and later at the second post-clear G-state-derived destination.

None of these global reads may be substituted with an earlier captured value or presumed zero. Dependencies intervene at relevant points and have unknown global effects. Unlike selectors explicitly loaded as bytes, the numeric G-selector observations are not established here as restricted to 0–255.

### Final prefix updates and repeating tail

Later, a represented unsigned 32-bit dependency result is shifted right by eighteen and assigned to G-shifted. The assigned value is between zero and 16,383. Subsequent dependencies are not assumed to preserve it.

Further byte clears, word stores, and calls occur before the tail. Some word destinations use unresolved secondary result state. An address-base quantity used by the tail is explicitly zero.

Immediately before the loop, a dependency result shifted left by two supplies a 32-bit value. The function reads the unsigned byte at address one and writes the low byte of that shifted result at the selector plus seventeen.

Each loop iteration has ten represented indirect calls, divided around its byte write:

- Five calls precede the selector reread and write. The first receives the current shifted result and the retained selector shifted left by eighteen.
- The unsigned byte at address one is reread.
- The byte written at the new selector plus seventeen is the low byte of retained state shifted right by twenty-two.
- Five more calls follow. The first receives a result shifted left by two; the final result supplies the next iteration’s shifted value.
- The retained state supplying the right-shift-derived byte is explicitly cleared.

The first loop-body store can therefore be nonzero. Every subsequent loop-body store explicitly writes zero, assuming execution continues. Dependencies may independently modify the same storage.

The selector is reread on every iteration. There is no represented termination condition.

## Side effects

The function is not pure, transactional, or confined to caller-provided storage.

Established effects include byte, halfword, and word writes; reads from globals and calculated or fixed addresses; repeated global clears; result-derived global assignments; and an unbounded dependency-call sequence after reaching the tail.

Aliasing can connect nominally separate destinations, globals, selector storage, or dependency-visible memory. No non-aliasing guarantee is established. Repeated accesses cannot be reduced to a final memory image where device behavior, concurrency, or intervening dependencies matter.

No explicit allocation or deallocation operation is identifiable. This does not establish that dependencies allocate, retain, transfer, or release nothing.

Ownership, lifetime, concurrency, reentrancy, synchronization, and fault recovery remain **documented_only** unknowns. No dependency is assumed to preserve globals or memory.

## Dependencies

F-ee07bb3c48c8 is the only resolved opaque function ID supplied. All invoked dependencies remain unresolved indirect calls; no additional function identity is asserted.

Represented interface shapes include:

- Zero through four displayed arguments.
- Ignored results.
- 32-bit results.
- 64-bit results split into numeric halves.
- Secondary result state consumed after calls.

Similar-looking target calculations do not establish identical callees or behavior. Empty argument lists do not establish complete interfaces. No dependency contract establishes normal return, address validation, ownership handling, or preservation of incoming state.

## Acceptance examples

These are conditional static expectations, not executed tests. Each assumes successful preceding accesses and returning dependencies where needed.

1. **Third-argument group count.** For valid calculated destinations, the supplied body performs 18 halfword stores: the first two stores, one H/fifteen-bit-shifted pair, three H/seven-bit-shifted pairs, and four zero/seven-bit-shifted pairs.

2. **Aliasing when P is zero.** If address zero accepts all writes, every destination in that group is zero, and the final explicit value is zero. Earlier stores still occur. They include nonzero values only if H is nonzero; if H is zero, every value in the group is zero.

3. **Distinct global observations.** If the three G-address reads observe 1, 2, and 3 respectively, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

4. **Literal zero stores.** Reaching the twelve-store literal-zero group attempts twelve halfword writes at address zero regardless of P. Adding a null check would change the represented behavior.

5. **Intervening G-state change.** If dependencies change G-state after its earlier clear, the intervening read captures the changed value for the later shift-by-five word value.

6. **Separate post-clear G-state reads.** If the first post-clear read observes 1 and the second observes 2, the byte-value processing uses the first observation, while the later word destination is 67,108,884: 2 × 33,554,432 plus twenty.

7. **Separate G-selector observations.** If the two later reads observe 7 and 9, the corresponding byte destinations are 24 and 26. The retained word-read address uses the second observation: 576.

8. **Tail transitions.** If successive tail selector reads observe 7 and 9, their corresponding destinations are 24 and 26. If the initial retained state has only bit twenty-two set, the first loop-body byte is one; subsequent loop-body bytes are zero.

9. **Shifted global boundary.** An all-one unsigned 32-bit result produces 16,383 for the G-shifted assignment.

10. **No normal completion.** Successful accesses and continually returning dependencies do not cause the final loop to return.

## Uncertainties

The following remain **documented_only**:

- The complete calling convention, implicit inputs, and validity of the represented function boundary.
- Dependency identities, semantics, secondary results, and ownership effects.
- Signed shift and overflow behavior.
- Global widths, overlap, and concurrent modification semantics.
- Endianness, alignment, atomicity, and memory-mapped behavior.
- Whether calculated addresses denote valid storage, devices, or inaccessible memory.
- External fault, error, recovery, and lifetime behavior.
- Behavior of omitted regions described as unreachable.
- The discrepancy between feedback requesting four subsequent H/seven-bit-shifted pairs and the supplied body showing three. No alternative source evidence resolves it.

Unusual addresses and control transfers do not justify replacing the path with a conventional initialization routine.

## Evidence

This contract uses only the supplied static body. Prior prose, feedback, storage labels, and embedded warnings are not independent behavioral authority.

Direct evidence supports the represented widths, explicit call and access ordering, three G-address reads, 18-store third-argument group, twelve literal zero-address stores, secondary-result store groups, both G-state clears, distinct global rereads, result splitting, and unconditional tail.

The arithmetic examples are static derivations under their stated assumptions. Initialization intent and complete dependency or object semantics are not established.

No runtime tests, execution traces, external dependency inspection, or implementation access beyond the supplied representation were performed.
