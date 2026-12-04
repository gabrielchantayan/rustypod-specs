<!-- Trusted provenance: F-0f5eaafe6f00; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0f5eaafe6f00

## Purpose

F-0f5eaafe6f00 produces an ordered sequence of indirect calls, memory reads, and byte, halfword, and word writes, followed by an unconditional repeating call-and-write sequence. No normal return path is represented.

Its observable behavior depends on explicit arguments, incoming machine state, dependency results, and fresh observations of shared memory. Repeated reads across dependency calls are material inputs; they are not interchangeable with earlier snapshots or explicit zero assignments.

**Inferred intent:** some phases resemble initialization followed by persistent servicing. No application role, device type, protocol, or success condition is established.

This contract describes established properties of the supplied static representation. It does not establish that every displayed operation is reachable in executable behavior or that calculated addresses are valid.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit untyped value | No explicit body use is shown. |
| Second argument | 32-bit untyped value | No explicit body use is shown. |
| Third argument | Pointer in a 32-bit address domain, with a 16-bit pointee type | Its numeric address supplies call arguments, calculated destinations, and narrowed halfword values. |
| Fourth argument | 16-bit value | Supplies repeated halfword stores at destinations derived from the third argument. |

The apparent lack of use of the first two arguments does not establish their irrelevance to the actual calling convention. Several indirect-call interfaces are incomplete.

The third argument is not established to identify an array or ordinary output buffer. There is no supplied extent, element count, terminator, or allocation size.

### Additional inputs and shared views

Additional inputs include incoming return-control state, an incoming byte, another incoming machine value, indirect-call results, secondary result channels, and shared storage.

For clarity, this contract assigns descriptive names to three shared views:

- **Reset-clear storage:** the location repeatedly assigned zero between call groups.
- **Snapshot word:** a shared 32-bit location explicitly assigned zero and later sampled for retained values and destinations.
- **Address-like view:** a separately referenced shared value used directly in address calculations.

These names do not assert application meaning or disjoint storage. The address-like view is not assumed independent of, or equivalent to, reset-clear storage. Its original storage width is **documented_only**; its relevant effective address values are represented in a 32-bit domain.

A further shared input is the 32-bit word at numeric address `0x44`.

### Output, ownership, and preconditions

No returned value, status, output length, or success indicator is represented. Reaching the final loop does not produce normal completion.

No allocation, release, ownership transfer, reference-count change, or lifetime extension is established. Passing an address to a dependency establishes neither retention nor release.

Progress through a segment requires executable indirect targets, compatible calling conventions, permitted memory accesses at the displayed widths, and preceding dependencies returning. The function visibly performs no general validation of these conditions. Failure recovery is unspecified.

## Behavior

### Widths, arithmetic, and layout

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Narrowing retains the corresponding low bits. Some dependency results are represented as 64-bit values split into lower and upper 32-bit components; this does not establish their in-memory byte order.

Unsigned right shifts are logical. Explicit unsigned arithmetic follows its represented 32-bit width. Signed left shifts, signed multiplication, and pointer/integer conversions do not establish a portable overflow rule; their exact executable interpretation remains **documented_only**.

Addresses are numeric byte addresses. Multiplying an address by 64 is not adding a 64-byte field displacement. Word-pointer displacements of one and three elements correspond to four and twelve bytes in the representation.

Where a 32-bit bit-pattern interpretation is stated, shifting an address left by fifteen and narrowing to sixteen bits leaves either zero or `0x8000`, depending on its original low bit. Bases formed by a 32-bit left shift of sixteen have zero low sixteen bits, which makes several later narrowed halfword values zero.

Endianness, alignment, atomicity, permissions, object boundaries, and memory-region semantics are unknown. Repeated accesses can remain observable even when final contents match.

### Opening calls and argument-derived writes

The opening phase contains a long ordered sequence of indirect calls. The first target depends on incoming return-control state. Subsequent targets use fixed code-position values plus offsets. Repeated call groups consume preceding results shifted left by two.

Three interspersed byte stores use the incoming byte: one destination comes from a result shifted left by twenty-three, and two later destinations come from results shifted left by three. The incoming byte is not established to be zero. Other calls explicitly receive two zeros or two equal arguments formed by shifting a result left by fourteen.

After calls involving the third argument’s address shifted left by one and the additional incoming machine value shifted left by four, eighteen halfword stores use the third argument’s numeric address as their common base:

- First, the fourth argument is written at twice the base.
- Next, the base shifted left by fifteen, narrowed to sixteen bits, is written at the base.
- Four alternating pairs write the fourth argument at 128 times the base and a companion halfword at 64 times the base.
- The first companion uses the left-shift-by-fifteen value; the other three use the base shifted left by seven, narrowed to sixteen bits.
- Four more alternating pairs write zero at 128 times the base and the left-shift-by-seven halfword at 64 times the base.

This is not a contiguous eighteen-element fill. Aliasing can cause later stores to overwrite bytes written earlier.

### Shared-base clearing and halfword setup

A shared address-like word supplies a clearing phase. The representation shows three observations before the first store: one retained for the later large-scale destinations, another for the destination scaled by 32, and another for the first destination scaled by 64. No dependency call separates those observations.

Halfword zeros are then written in destination order: the separately calculated 64-times destination, the separately calculated 32-times destination, and retained-base multiples of 1,048,576, 524,288, 1,048,576, and 524,288.

Reset-clear storage is cleared afterward and repeatedly between later call groups. Subsequent calls accept zeros, retained results, shifted values, and components of combined results.

Further halfword setup includes writes at:

- Twice a derived base.
- A derived base plus an offset obtained from its low twenty-four bits shifted right by fourteen.
- The derived base itself.
- A dependency-result displacement from 256 times a derived base, followed by a write at that scaled base.

Some values are retained across calls and reused in later stores. These are data dependencies, not permission to recompute from shared memory.

A later zero-derived phase retains explicit zeros across calls. Its following twelve halfword stores all target numeric address zero on the literal represented arithmetic. They are attempted accesses, not omitted operations or implicitly harmless clears.

Additional halfword clears use an explicit pointer-valued result and several secondary machine-result channels, often alternating between twice an address and the address itself. Their validity depends on unknown dependency behavior.

### Byte-selected writes and word slots

A substantial phase reads unsigned selector bytes and writes at the selector’s zero-extended value plus seventeen. These destinations range from numeric address 17 through 272 inclusive.

Selector-source addresses vary. They include derived bases plus one, scaled earlier selector values plus one, and dependency-derived addresses. The selected destination is not a pointer loaded from memory.

Stored bytes include low bytes of calculated values, low bytes of loaded words, zeros, and narrowed right-shifted values. A frequent pattern writes through one selector, invokes dependencies, rereads selector storage, and writes through the newly selected destination. The later write need not address the earlier destination.

Word stores commonly use scaled values plus twenty bytes. Values include zero, retained address-like values, scaled results, shared snapshots, and freshly loaded words. Direct byte writes also occur at offsets one, seventeen, and twenty-eight. Some dependencies receive an address twelve bytes into a word-addressed region. These displacements establish no coherent application-level object layout.

### Snapshot-word observations

The snapshot word has three distinct read events after its initial assignment. Their order and retained uses are material.

| Event | Established observation and use |
|---|---|
| Initial assignment | An explicitly retained zero is shifted into a 32-bit value and assigned to the snapshot word. Dependency calls and extensive other effects follow. |
| First snapshot | A later read is retained across dependency calls. Its value shifted left by five supplies a word store at four times a later dependency result plus twenty. |
| Explicit clear | Much later, the snapshot word is directly assigned zero again. |
| Second snapshot | Dependencies run, then a direct word store writes zero at four times a dependency result plus twenty. Only afterward is the snapshot word freshly read and retained as an unsigned 32-bit value. |
| Uses of second snapshot | Across subsequent calls, that retained value supplies a low-byte write, a call argument shifted left by two, a call argument shifted right by six, and another byte write after logical right shift by twenty-two. |
| Third snapshot | After the address-like-view path described below performs a word load and a direct word store, the snapshot word is freshly read again. Its value multiplied by 33,554,432 supplies a destination base retained across calls. A later word store uses that base plus twenty. |

The first snapshot is not necessarily zero despite the initial assignment. The second is not necessarily zero despite the later clear: dependencies and a direct store intervene. The third is not necessarily equal to either earlier snapshot.

The multiplication forming the third destination is represented with signed 32-bit arithmetic. Overflow and address interpretation remain **documented_only** where that multiplication is not representable.

### Address-like-view observations

The separately referenced address-like view supplies three observations, with dependencies intervening:

1. **Earlier clear destination.** A read supplies an effective 32-bit value, and a byte zero is written at that value plus seventeen. The retained value also supplies later call arguments. After calls, a selector byte is read at twice that retained value plus one, and zero is written at the selector plus seventeen.

2. **Later low-byte destination.** Following the second snapshot-word observation and further calls, a fresh address-like-view read supplies the destination for the low byte of that retained snapshot, again with seventeen added. This is direct global-derived addressing, not selector-byte-derived addressing.

3. **Retained later destination and load base.** After more calls, another fresh address-like-view read is retained. The snapshot value logically shifted right by twenty-two and narrowed to a byte is written at this address-like value plus seventeen. Dependencies then run before a 32-bit word is loaded from sixty-four times the retained address-like value. The load uses the retained value, not an additional read of the global view.

The loaded word is written to four times its own value plus twenty. The third snapshot-word observation then determines another destination; after dependencies, the same retained loaded word is written there with twenty added.

None of the three address-like observations can be replaced by another merely because the same shared view is referenced. Conversely, clearing reset-clear storage does not prove any particular address-like value because their overlapping-view relationship is unresolved.

### Three fixed-address word reads and a separate displaced load

The 32-bit word at numeric address `0x44` is read three times at distinct events:

- After a word has been loaded through a retained pointer and shifted left by ten, byte eight is directly written at that pointer plus seventeen. A subsequent dependency call receives the shifted value, a fresh word read from `0x44`, and the shifted value again.
- After intervening calls, byte five is directly written at the same retained pointer plus seventeen. The next relevant dependency call receives a shifted dependency result and another fresh word read from `0x44`.
- Much later, after the snapshot-word and address-like-view operations above and additional calls, a fresh word read from `0x44` supplies a word store at eight times an unsigned dependency result plus twenty.

The third read is not a retained copy of either call argument. Intervening dependencies may change the word. Direct stores may also alias it.

A separate later load uses a different addressing rule. From the unsigned result used for the third read’s destination, the function retains the low thirty bits and shifts them right by twenty. After further dependencies, a word is loaded from that component plus `0x44` and stored at four times a later dependency result plus twenty.

That component ranges from zero through 1,023. Thus the displaced load can coincide numerically with `0x44` when the component is zero, but it remains a separate, later read.

### Late publication and terminal loop

A late shared 32-bit location receives an unsigned dependency result logically shifted right by eighteen. Its direct assigned value ranges from zero through 16,383. Calls and other writes continue afterward; preservation is not guaranteed.

Additional selector reads at numeric address one and word stores precede the loop. Some word stores publish retained selector values or explicitly zero-derived values.

Immediately before loop entry, a dependency result is shifted left by two. A selector byte is read at numeric address one, and the shifted result’s low byte is stored at the selector plus seventeen.

Each unconditional iteration:

- Begins with calls whose arguments include a loop-carried shifted result and the previously observed selector shifted left by eighteen.
- Freshly reads the selector byte at numeric address one.
- Writes a byte at that selector plus seventeen.
- Makes further calls, including a call receiving a result shifted left by two.
- Retains a later result shifted left by two for the next iteration.

The first iteration’s selected byte is the initially retained shifted value logically shifted right by twenty-two and narrowed to eight bits. At iteration end, the retained value supplying this byte site becomes zero. Subsequent iterations therefore write zero there, using freshly read selectors.

No loop exit or normal return is represented. Continued progress remains conditional on calls returning and accesses succeeding.

## Side effects

Established direct effects are memory reads and writes at 8-, 16-, and 32-bit widths, repeated shared clears, distinct shared snapshots, and an unbounded repeating effect sequence if execution reaches and continues through the loop.

The footprint is not bounded by the third argument’s pointee. Calculated addresses can overlap one another, shared views, selector storage, or fixed-address inputs. No independence is promised without additional memory-layout evidence.

Indirect calls are observable ordering boundaries with unknown effects. The contract does not treat them as inert separators.

No rollback, lock, barrier, transaction boundary, error cleanup, or ownership management is established.

## Dependencies

The supplied identity mapping establishes only F-0f5eaafe6f00. No opaque function IDs are supplied for its indirect dependencies; their identities remain **documented_only**, rather than receiving invented IDs.

Unknown dependency contracts include argument conventions, primary and secondary results, global modifications, address retention or release, termination, faults, and nonlocal transfers.

Similar target-construction patterns do not establish equivalent functions. Calls without displayed arguments are not established to be independent of incoming machine state.

Every guarantee concerning a later event is conditional on preceding dependencies returning with compatible execution state.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Repeated halfword stores

With a writable argument-derived segment, third-argument address `0x100`, and fourth argument `0x1234`, the first two halfwords are `0x1234` at `0x200` and zero at `0x100`.

The alternating destinations are `0x8000` and `0x4000`. The companion at `0x4000` is initially zero and subsequently `0x8000`. The final four pairs write zero at `0x8000` and `0x8000` at `0x4000`. Matching only final contents is insufficient.

### Fresh fixed-address inputs

Suppose the three word reads at `0x44` observe `0x11111111`, `0x22222222`, and `0x33333333`.

The call following byte eight receives the first value; the call following byte five receives the second; the later word store receives the third. Reusing the first observation fails this criterion.

If the retained displaced-load component is zero, its later load still requires a fresh observation at `0x44`, not reuse of the third value.

### Independent snapshot-word observations

Suppose the first snapshot is three. Its later shifted word-store value is 96, assuming representable arithmetic.

Suppose the second snapshot is `0x00400085`. Its relevant values are byte `0x85`, left-shift-by-two argument `0x01000214`, right-shift-by-six argument `0x00010002`, and right-shift-by-twenty-two byte one.

If the third snapshot is one, its later destination is `0x02000014`. Neither explicit clear requires these snapshots to be zero.

### Fresh address-like observations with retained later use

Suppose the three address-like observations yield `0x100`, `0x200`, and `0x300`.

The direct byte destinations are respectively `0x111`, `0x211`, and `0x311`. The later word load uses `0xC000`, even if dependencies have since changed the shared address-like view. Its base is the retained third observation.

### Selector and loop transitions

Selector observations of six and nine select destinations 23 and 26, not necessarily one destination followed by its clear.

Under a 32-bit bit-pattern interpretation, an initial retained shifted loop value `0x00400000` and selector seven produce byte one at address 24 in the first iteration. Subsequent iterations write zero at their freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- Correspondence between the representation and actual executable behavior.
- Completeness of the recovered interface, reachability, and incoming machine state.
- Dependency identities, conventions, side effects, and ownership behavior.
- Signed overflow, pointer conversions, and exceptional control flow.
- Endianness, alignment, access permissions, atomicity, and memory-region semantics.
- Exact widths and overlap relationships of incompletely typed shared views.
- Validity and lifetime of calculated addresses.
- Concurrency, reentrancy, and application-level meaning.

No visible failure is converted into a status result. Unknown failures must not be replaced by a guessed success path, and zero-address stores must not be silently discarded.

## Evidence

Evidence is limited to the supplied static representation: explicit access widths, arithmetic, retained values, fresh shared reads, indirect-call boundaries, direct assignments, and unconditional loop control.

Annotations describe omitted unreachable regions and overlapping shared symbols. They limit completeness and storage-identity claims; they do not establish runtime behavior.

The shared-word timelines and fixed-address inputs above follow their displayed read/write ordering. Initialization and persistent servicing remain inferred intent only.

No runtime tests, execution traces, dependency implementations, or independent executable verification have been provided or performed.
