<!-- Trusted provenance: F-b58eb7c11fa4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b58eb7c11fa4

## Purpose

F-b58eb7c11fa4 interleaves unresolved dependency calls with memory publications, propagates captured values into later addresses and arguments, and ends in an unconditional repeating call-and-write sequence. The supplied representation shows no normal return.

No application-level purpose is established. Scaling, repeated offsets, and bit extraction suggest encoded-state or reference manipulation, but that is **inferred intent**, not a requirement. Allocation, serialization, container management, and device control are not established.

This contract distinguishes:

- **Established static evidence:** represented accesses, conversions, calls, ordering, and value reuse.
- **Conditional deductions:** arithmetic consequences under the stated width interpretation.
- **documented_only unknowns:** facts not resolved by the supplied material.

Warnings about instruction decoding, removed regions, and overlapping global symbols limit fidelity. This contract describes the supplied representation, not independently verified executable behavior.

## Interface

### Explicit inputs

| Position | Represented width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit use. |
| Second | 32 bits | No explicit use. |
| Third | 8 bits | Published to an early computed byte destination. |

The first two inputs’ lack of explicit use does not establish their irrelevance to the actual calling convention.

### Additional effective inputs

Behavior also depends on:

- An incoming continuation-related value used to derive the first call target.
- An incoming base-like value used for byte writes at offset 1.
- An incoming 32-bit value used in the first explicit store.
- Two additional incoming stack-resident 32-bit quantities.
- Existing memory, including the byte at absolute address 1.
- A global associated with absolute address 60, whose value is read and converted to unsigned 32 bits. Its declaration and underlying read width are **documented_only**.
- Dependency results represented as 32-bit values, split 64-bit values, and a separately consumed secondary result.

Their calling-convention meaning and required entry-state relationships are **documented_only**.

A separate stack-resident location is initialized during execution and subsequently exposed by address. It is distinct from the two incoming stack quantities.

### Outputs, termination, and errors

The represented interface returns no value. No normal return or terminating branch is shown.

Observable outputs include dependency invocations, memory writes, reads influencing subsequent behavior, and exposure of a stack address. If execution reaches the final loop and dependencies continue returning, repetition is indefinite.

No explicit error result, validation failure, rollback, or recovery path is visible. Invalid reached addresses or call targets have no specified successful fallback. Dependencies may fault, diverge, or transfer control elsewhere.

### Widths and layout

Explicitly typed memory operations establish one-byte and 32-bit accesses where described below. This does **not** establish the underlying access width of the global associated with address 60: only its conversion result is established as unsigned 32 bits.

Represented 64-bit results have separately consumed lower and upper 32-bit portions. Conditional arithmetic rules are:

- Byte stores retain the low 8 bits.
- Unsigned right shifts insert zeros.
- Under the 32-bit machine-width interpretation, multiplication and left shifts retain the low 32 bits.
- Truncation occurs at the represented operation, before subsequent shifts or other arithmetic.

Some intermediate expressions are signed. Exact signed-overflow and signed-shift behavior remains **documented_only** where machine semantics are not independently established.

Offsets are byte offsets. Repeated offsets do not establish named fields or a complete object layout. Endianness, alignment requirements, and accessible ranges are unknown. Computed addresses may alias each other, fixed-address storage, or exposed stack storage.

## Behavior

### Initial publications

Five unresolved calls precede the first explicit store. The fifth supplies an early address-generating quantity.

The routine stores the incoming auxiliary 32-bit value at four times that quantity plus 20. A dependency then receives the four-times-scaled quantity.

After further calls, a newer returned quantity supplies another base. Two consecutive byte stores follow:

- At four times the newer quantity plus 17, store the low byte of eight times the early quantity.
- At eight times the early quantity plus 13, store the explicit 8-bit input.

A derived value is formed by masking the four-times-scaled early quantity to 31 bits and shifting right by 3.

After intervening calls, the routine stores the low byte of eight times the early quantity at a destination formed by masking the newer quantity to 30 bits, shifting right by 20, and adding 17. It then overwrites the explicit-input destination with the low byte of the derived value.

The explicit input is an intermediate publication, not a promised final memory value.

### Four scaled update groups

Four successive groups scale the early quantity by 16, 32, 64, and 128.

Each group contains two publication stages separated by unresolved calls:

1. A byte store followed by a 32-bit store at the scaled base plus 52. The word value is a dependency result shifted left by 2.
2. Another byte store followed by a replacement 32-bit store at the same word destination. The replacement is the upper 32 bits of a represented 64-bit result.

Both byte stores publish the low byte of the scaled base.

For scales 16, 32, and 64, both byte destinations are the incoming base-like value plus 1. For scale 128, the first uses that destination; the second writes to **absolute address 1**.

Both word stores remain distinct events. Intervening calls may observe or modify memory.

One dependency in this phase receives the early quantity masked to 28 bits and shifted right by 26. Under unsigned interpretation, the argument ranges from 0 through 3.

### Offset-20 propagation and conditional adjustment

A destination formed from a returned quantity scaled by 16, plus 20, first receives a previously captured four-times-scaled value and later receives zero. Calls separate these stores.

Another returned quantity produces two consecutive 32-bit publications:

- Its four-times-scaled value is stored at that value’s own offset 36.
- A previously captured quantity scaled by 32 is stored at offset 20.

After calls, an analogous pair uses a smaller base obtained by masking the returned quantity to 30 bits and shifting right by 20. The offset-36 store publishes this smaller base itself; the offset-20 store publishes the same captured scaled value.

A represented 64-bit result then controls an adjustment using only its low 30 bits:

- Nonzero low 30 bits replace a retained four-times-scaled value with zero.
- Zero low 30 bits leave that retained value unchanged.

The replacement is zero because its represented source was explicitly initialized to zero and has no intervening represented assignment. The upper 32 bits do not affect this condition and are passed separately to a dependency.

The retained-or-zero value later supplies an argument after an unsigned right shift of 5.

### Selector-based publications and indexed reads

A recurring operation reads one byte at a computed base plus 1, zero-extends it, adds 17, and stores one byte at that resulting address. Such destinations range from absolute address 17 through 272.

Each selector read is a separate event unless explicitly captured. Repeated address expressions do not permit reuse across intervening calls.

Several zero publications surround initialization of the exposed stack location with the earlier derived value. That value also selects an indexed read base: retain its low 11 bits and shift left by 16.

The routine then reads three explicitly represented 32-bit quantities in this order:

1. Base plus 8.
2. Base plus 16.
3. Base plus 0.

The first supplies an initial low-byte publication and a later publication after an unsigned right shift of 22. The second is shifted right by 5 before further scaling and argument construction. The third is scaled by 1024 to select another byte read at offset 1; that selector determines a byte-store destination at selector plus 17.

Another phase stores a dependency-produced byte shifted left by 2 at a small destination formed by adding 3 to a derived quantity. It then publishes that derived quantity through a separately read selector. Subsequent selector reads and zero stores remain separated by calls.

### Two later reads of absolute address 1

The earlier scale-128 write to address 1 does not determine either later read: dependencies may change that storage.

The first additional stack quantity is captured before a sequence of unresolved calls. After those calls:

- The byte at absolute address 1 is read and captured as the **first selector**.
- Its zero-extended value plus 17 selects a byte-store destination.
- The stored byte is the captured stack quantity shifted right by 27, giving a value from 0 through 31.

After further calls, a **fresh second read** of absolute address 1 selects the destination for publishing the low byte of the second additional stack quantity.

The second selector does not replace the first captured selector. A later four-argument call uses the first selector in this order: original value, twice that value, original value, four times that value.

A later base also uses the first selector masked to 22 bits and scaled by 32. Because the selector is byte-sized, this mask does not change it; the base ranges from 0 through 8160 in steps of 32.

Preserving the first capture, refreshing the second read, and continuing to use the first capture are separate obligations.

### Later propagation, clearing, and stack exposure

Later phases interleave calls with indexed word stores, offset-20 publications, selector-based byte publications, and zero stores.

One selector is captured and reused both as a stored 32-bit value and as an address-generating quantity. Other phases publish four-times-scaled dependency results at sixteen-times-scaled destinations plus 20, then propagate those captured values to newly computed four-times-scaled destinations plus 20.

A base formed by scaling a captured selector by 2,097,152 has its offset-36 word cleared before its offset-116 word is read. That captured offset-116 value becomes a second base. Later, the second base’s offset-36 word is cleared before its offset-116 word is read for a dependency argument.

No null or range checks are shown.

The initialized stack location is passed by address twice:

- One call receives two zeros and that address.
- Another receives two equal computed values and the same address.

The visible body does not reread the location afterward. Callee mutation, retention, lifetime requirements, and ownership remain unknown.

### F-de87e5a99b91 and subsequent stores

F-de87e5a99b91 is invoked once before the final loop with three equal explicit arguments.

The common argument originates from a dependency result masked to 30 bits. The represented transformation first shifts right by 26, then left by 10, then right by 7.

The first shift retains a value from 0 through 15. The remaining shifts multiply it by 8 without overflow under the stated 32-bit interpretation. Possible arguments are therefore **0, 8, 16, …, 120**.

This is not equivalent to shifting the masked quantity right by 23: that would retain bits already discarded by the first shift.

The same derived multiple of 8 later selects a 32-bit store at offset 116, giving possible destinations 116, 124, …, 236.

After the mapped call and further dependencies, another represented 64-bit result is split:

- Its lower 32 bits are stored at that destination.
- Its upper 32 bits shifted left by 3 supply the first two arguments of a four-argument call.
- Its lower 32 bits supply the final two arguments.

After more calls, the same captured lower portion is stored at a newly returned quantity scaled by 4, plus 116.

### Global capture associated with address 60

A later phase reads the global associated with absolute address 60 and converts its value to unsigned 32 bits. The supplied material does not provide the global’s declaration or establish its underlying memory-read width.

The **converted 32-bit value** is captured once. It is stored through two explicitly represented 32-bit writes to the same computed offset-20 destination, with dependency calls between them. A dependency also receives the captured value after the first store.

The second store reuses the converted capture; it does not reread the global. Changes to that global between the stores therefore do not, by themselves, change the second stored value.

The capture’s 32-bit width establishes neither a four-byte source access nor the source storage’s complete layout.

### Final pre-loop propagation

Further phases capture explicitly represented words from computed offset-20 locations and propagate portions obtained through right shifts of 8, 16, and 24. Some portions become dependency arguments; others determine scaled destinations. Repeated stores separated by calls remain distinct events.

A separately consumed secondary result determines a late word publication involving scales of 16,777,216 and 67,108,864. Its production convention is unresolved.

Near loop entry, a byte is stored at a destination formed by adding 28 to a shifted captured quantity. Additional selector-based zero publications and calls follow.

### Final unconditional repetition

Before the loop, a dependency result is masked to 30 bits and shifted right by 25, yielding 0 through 31. A dependency receives twice that value. A subsequent result supplies the initial carried argument.

Each represented iteration:

- Calls a dependency with the carried argument and the shift-source value unsigned-shifted right by 8.
- Performs further calls.
- Reads a selector byte at a fixed-for-the-loop computed base plus 1 and stores zero at selector plus 17.
- Performs more calls.
- Uses a newly returned result to form the next carried argument by shifting left by 2 and the next shift source by shifting left by 26.

The first iteration’s second argument is zero because the initial shift source is at most 31.

Later iterations truncate the left shift by 26 to 32 bits before shifting right by 8. Only the producing result’s low six bits survive. A producing result of 64 therefore gives a zero second argument.

No completion test, exit, cleanup path, or loop counter is shown.

## Side effects

The routine is not represented as pure, atomic, transactional, or synchronized.

Behavioral preservation requires retaining:

- Established byte and 32-bit access widths.
- The global-read-and-conversion event without inventing its underlying width.
- Ordering of explicit accesses relative to intervening calls.
- Fresh selector reads where shown.
- Captured-value reuse where no reread occurs.
- Both later reads of absolute address 1 and subsequent reuse of the first capture.
- Separate stores even when destination and value match.

Explicit writes and dependency effects may influence later reads through aliasing. Earlier publications are not generally stable state.

No allocation, deallocation, ownership transfer, or release operation is established. Address-producing results do not establish allocator behavior. Dependencies cannot be assumed to preserve globals, leave exposed storage unchanged, or own or release referenced memory.

## Dependencies

### F-de87e5a99b91

Established call-boundary behavior:

- One represented invocation before the final loop.
- Three equal explicit arguments.
- Each argument is a multiple of 8 from 0 through 120.
- No return value is explicitly captured at this call site.

Its result convention, memory effects, global effects, ownership behavior, errors, and termination are **documented_only**.

### Unidentified dependencies

No supplied opaque identity is available for the remaining dependencies. Their targets include continuation-relative and other computed targets, plus a separately represented direct target.

Visible boundaries include zero through four explicit arguments, repeated arguments, scalar forwarding, split 64-bit results, stack-address arguments, and a secondary result.

No purity, preservation, successful-return, or memory-lifetime guarantees are established.

## Acceptance examples

These are conditional static examples, not runtime observations. They assume the relevant events are reached and accesses are valid.

1. **Temporary explicit-input publication.** An explicit byte input of 165 is initially stored as 165. A later store targets the same represented destination with a derived byte. Both events must remain observable.

2. **Byte truncation.** If the early address-generating quantity is 33, eight times it is 264. A byte publication of that scaled value stores 8.

3. **Conditional low-bit test.** A 64-bit result with zero low 30 bits and a nonzero upper half does not trigger zero replacement. Its upper half may still be passed onward.

4. **Fresh selectors.** Selector reads yielding 4 and then 9 select addresses 21 and 26. Reusing the first read for the second publication violates the contract.

5. **Converted global capture.** If reading the global associated with address 60 and converting it to unsigned 32 bits yields 305419896, both associated 32-bit stores use 305419896, even if a dependency changes the global between them. This example imposes no underlying global-read width or byte layout.

6. **Mapped-call derivation.** A masked quantity of 335544320 becomes 5 after the right shift by 26, then 40 after the remaining shifts. F-de87e5a99b91 receives 40 in all three positions. Arguments 37 and 127 are excluded.

7. **Capture versus refresh at address 1.** Suppose the first later read yields 4, the captured first stack quantity is 2818572288, the second read yields 9, and the second stack quantity has low byte 171. The publications write 21 at address 21 and 171 at address 26. The later argument tuple remains 4, 8, 4, 16; the later first-selector-derived base remains 128.

8. **Loop truncation.** The first iteration’s shifted argument is zero. On later iterations, producing results of 1 and 64 yield shifted arguments of 262144 and zero, respectively, under 32-bit truncation.

9. **Invalid access.** An invalid reached address or target has no specified error return, rollback, or successful no-op behavior.

## Uncertainties

The following remain **documented_only**:

- Instruction-decoding fidelity, removed regions, and complete executable control flow.
- Exact calling convention, hidden entry state, and secondary-result convention.
- Any executable return path absent from the representation.
- Application meaning of inputs, scaled values, and fixed-address storage.
- The declaration, underlying read width, and source representation of the global associated with address 60.
- Endianness, alignment, accessible ranges, and memory-map interpretation.
- Ambiguous signed arithmetic and overflow behavior.
- Unidentified dependency contracts and effects on globals or exposed storage.
- Ownership, lifetime, retention, and release.
- Faults, exceptions, interruption, recovery, reentrancy, and thread safety.

Safe execution requires valid reached call targets and accessible storage for every reached access. The evidence is insufficient to express complete caller preconditions.

## Evidence

The supplied static representation supports the interface widths, explicitly typed byte and word accesses, publication ordering, captured-value reuse, distinct later reads of address 1, stack-address exposure, mapped dependency call, and unconditional final loop.

For the global associated with address 60, the evidence establishes a read followed by conversion to unsigned 32 bits, capture of that converted value, and two subsequent 32-bit stores without a second global read. It does **not** establish the source access width.

The mapped argument range follows from the ordered right-by-26, left-by-10, right-by-7 transformations. Loop examples depend on 32-bit truncation before the later unsigned right shift.

The supplied representation reports decoding problems, removed unreachable regions, and overlapping global symbols. No runtime tests, execution traces, memory snapshots, or independent implementation inspection have been performed.
