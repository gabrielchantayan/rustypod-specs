<!-- Trusted provenance: F-2dfc9bcff968; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2dfc9bcff968

## Purpose

F-2dfc9bcff968 performs an ordered sequence of indirect calls, global observations, and direct memory accesses, followed by an unconditional repeating phase. The supplied static representation contains no normal return.

Its established behavior is a trace over entry machine state, dependency results, global storage, and calculated addresses. It is not established to implement allocation, initialization, reset, dispatch, or a conventional data structure. Repeated clearing suggests low-level state manipulation; that is **inferred intent**, not an acceptance requirement.

This contract distinguishes:

- **Established static evidence:** represented operations, widths, ordering, and value dependencies.
- **Inferred intent:** possible explanations that impose no behavioral requirement.
- **documented_only:** unresolved properties requiring evidence beyond the supplied representation.

Every requirement concerning a later phase is conditional on execution reaching it. An earlier call, access failure, or dependency nonreturn may prevent progress.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use is visible. |
| Second | Opaque 32-bit value | No explicit use is visible. |
| Third | Pointer to 16-bit storage | Supplies a direct destination and numeric operands for calculated addresses. |
| Fourth | Opaque 16-bit value | Supplies repeated halfword-store values. |

The third input is not established to designate an array. No length, capacity, terminator, or ownership metadata accompanies it. Scaling its numeric address is not ordinary element indexing.

The absence of explicit uses for the first two inputs does not establish their irrelevance to opaque dependencies or implicit machine state.

### Implicit inputs and completion

Execution additionally depends on an incoming continuation value, an incoming 8-bit value, another incoming machine value, globals, memory contents, ordinary dependency results, and secondary register outputs.

There is no explicit result value. If all dependencies return and all accesses complete, execution reaches an infinite loop rather than returning successfully. No error result, cancellation mechanism, timeout, or cleanup completion is established.

### Widths and notation

A byte, halfword, and word mean 8, 16, and 32 bits respectively. Several results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately. Unsigned right shifts insert zeros; narrowing stores retain the destination-width low bits.

Address arithmetic is represented through 32-bit integer-like quantities. Relationships below describe that representation, not unbounded arithmetic. Exact signed-overflow, signed-left-shift, and pointer-conversion behavior remains **documented_only**. Conclusions relying on finite-width left shifts are identified accordingly.

The following document-local labels distinguish globals without asserting semantic roles:

- **G-address:** the address-like global used for the initial six halfword clears.
- **G-clear:** repeatedly assigned zero.
- **G-work:** assigned zero before middle processing and cleared again later.
- **G-base:** independently read to supply destination bases and retained address operands.
- **G-68:** the represented word at fixed numeric address 68.
- **G-status:** receives a dependency result shifted right by eighteen.

These labels do not establish disjoint storage. Global widths, except where a word observation is explicit, and overlap relationships remain unresolved.

## Behavior

### Ordering and observation model

Calls and memory accesses are interleaved. Their effects cannot generally be replaced with a final memory image: aliases, dependencies, or mapped devices may observe intermediate accesses.

A retained snapshot and a later global read are different dependencies. Unknown calls are not assumed to preserve globals, addressed memory, or resources. Retaining a represented local value across calls does not authorize replacing a subsequent memory read with that value.

Independent source-word and selector-byte reads appearing within one represented assignment have unresolved mutual evaluation order. Both precede the associated store.

### Early indirect calls

The first indirect target depends on incoming continuation state. Later targets are derived from embedded references and fixed displacements.

Repeated call groups pass a previous result shifted left by two to a subsequent dependency. At two separated points, the function stores the incoming byte at an address formed by shifting a dependency result left by three, then calls a dependency with two equal arguments formed by shifting that same result left by fourteen.

These byte stores are separated by many calls. Their destinations are not established to derive from the explicit pointer input. The semantic purposes of these calls remain **documented_only**.

### Argument-derived halfword stores

Before the stores, dependencies receive the third input’s numeric address shifted left by one, an implicit incoming value shifted left by four, and subsequently duplicated shifted pointer-derived values.

Let **P** denote the third input’s numeric address and **V** the fourth input’s halfword value. The ensuing halfword-store phase has these ordered properties:

1. Store V at 2P, then the low halfword of P shifted left by fifteen at P.
2. Perform eight alternating pairs, each targeting 128P and then 64P.
3. The first four stores at 128P contain V; the remaining four contain zero.
4. The first store at 64P contains the low halfword of P shifted left by fifteen; its remaining seven stores contain the low halfword of P shifted left by seven.

These are repeated calculated-address accesses, not sixteen distinct fields. Aliasing does not remove their ordering.

### Initial global snapshots and six clears

The six following halfword clears depend on **three represented reads of G-address**, not one preserved observation.

Before the first clear:

- The first read is retained for all four large-multiple destinations.
- The second read determines the multiple-of-32 destination.
- The third read determines the multiple-of-64 destination.

The zero stores then occur at: 64 times the third observation; 32 times the second observation; and 1,048,576, 524,288, 1,048,576, and 524,288 times the first observation, respectively.

No dependency call separates these three represented reads. Nevertheless, the representation does not establish one atomic observation or permit collapsing them into a single read. The last four destinations share the retained first snapshot.

### Clearing and wide-result propagation

G-clear is explicitly zeroed at several points before further calls. Nearby dependencies receive combinations of four zeros, duplicated values, shifted earlier results, and low/high halves of represented 64-bit results.

A clearing store establishes the global’s value at that event only. Later calls or overlapping writes may change it.

### Derived-address halfword groups

Several groups form a 32-bit address **B** from a dependency result’s high word shifted left by sixteen.

The first relevant group performs four halfword stores in this order:

| Order | Destination | Value |
|---|---|---|
| First | 2B | Zero |
| Second | B plus the low 24 bits of B shifted right by fourteen | Zero |
| Third | 2B | Low halfword of B shifted left by two |
| Fourth | B | Low halfword of B shifted left by eight |

The displacement-addressed store therefore intervenes between the two stores at 2B. It must remain present, including when it aliases another destination.

A following group has the same destination order. Its first and third values are zero; the displacement-addressed store uses a halfword retained from the preceding group; the final store uses the low halfword of the current base shifted left by eight.

Under finite-width 32-bit left-shift interpretation, B has sixteen zero low bits. Its low halfword, and the low halfwords after further left shifts by two, eight, or ten, are consequently zero. This does not eliminate access multiplicity or destinations.

Other groups store at 2B and the displacement-addressed destination, invoke dependencies, then store at 256B plus a returned quantity and at 256B. One value is formed by masking B to thirty bits, shifting right by twenty, shifting left by fifteen, and narrowing to a halfword. Under the same finite-width interpretation, that value can be either zero or 0x8000; it is not necessarily zero merely because B’s low halfword is zero.

Later groups combine these relationships with further repeated halfword writes. A subsequent phase has twelve represented zero halfword stores whose calculated destinations all reduce to numeric address zero under the represented zero-valued arithmetic. Their multiplicity remains observable.

Additional groups use ordinary or secondary dependency outputs as addresses. They clear twice an address and then the address itself, with some groups repeating that pair. Secondary outputs are not assumed to have ordinary return-value contracts.

### Selector-byte and word processing

After an explicit zero store to G-work, a substantial middle phase alternates dependency calls, byte operations, and word operations.

A recurring selector operation reads an unsigned byte from a calculated address, then stores a byte at that selector plus seventeen. Its destination is therefore between numeric addresses 17 and 272 inclusive. The selector is the destination basis itself, not an index into a pointer table.

Values include zero, low bytes of scaled dependency results, low bytes of words, bytes obtained after unsigned right shifts by twenty-two, and explicit values eight and five. Selector locations commonly use scaled bases plus one. Repeated reads of the same selector location occur after calls and must remain fresh observations.

Word accesses commonly use calculated bases plus twenty. Stored values include zero, scaled results, retained words, and global-derived values. Some word reads determine subsequent destinations. Other byte pairs target a calculated base plus seventeen and then that base plus one directly, without selector lookup.

Observed offsets and access widths do not establish a conventional object layout or ownership scheme.

### G-base observations: direct bases, not selectors

G-base has meaningful dependencies separate from selector-byte reads:

- In the middle phase, one observation supplies the destination base for a zero byte store at that value plus seventeen. The retained observation also supplies repeated call arguments, a later argument scaled by four, and the address basis for a subsequent selector read at twice the retained value plus one.
- Much later, after the second clearing of G-work, a **fresh direct read of G-base** supplies the destination for a byte store at its value plus seventeen. The stored byte comes from a retained G-work snapshot. This destination does not involve reading a selector byte.
- Following intervening calls, another **fresh G-base observation is retained**. It supplies the destination for another byte store at snapshot plus seventeen. After more calls, that same retained snapshot supplies a word-read address scaled by 64.

The last word-read address uses the retained G-base snapshot, not a new global read. Changes to G-base during the intervening calls do not redirect that access. Changes to memory at the calculated word address may still affect the word obtained.

G-base’s declaration width and signedness are not supplied. Unlike an explicitly unsigned selector byte, its observations cannot be assigned a proven range of 0–255.

### G-work snapshots and fresh destination observations

The initial zeroing of G-work precedes many unknown calls. Later, after a word store derived from a wide dependency result, G-work is read and retained before further calls. A subsequent word store at a dependency-selected address scaled by four plus twenty receives this retained value shifted left by five. It does not re-read G-work for its value.

Later, G-work is explicitly cleared again. Calls follow, then a zero word store to a dependency-selected address scaled by four plus twenty. **After that store and before another call group**, G-work is read into a new snapshot.

That snapshot supplies:

- The low byte stored through the next direct G-base observation.
- A call argument shifted left by two.
- A later call argument unsigned-shifted right by six.
- The byte obtained after unsigned right shift by twenty-two, stored through the subsequent retained G-base observation.

Following the word read at 64 times that retained G-base snapshot, the obtained word is stored at four times itself plus twenty. **Only then is G-work read afresh** to form another destination basis, scaled by 33,554,432. After intervening calls, the obtained word is stored at that retained basis plus twenty.

The fresh destination observation is neither the earlier G-work snapshot nor necessarily zero.

### Fixed address 68 versus calculated offset 68

G-68 is observed separately at three points:

- After a direct byte store of eight, a word read of G-68 supplies an argument to one dependency.
- After intervening unknown dependencies and a direct byte store of five, a second word read of G-68 supplies an argument to a different dependency.
- Later, a third word read of G-68 supplies the value stored at eight times a dependency result plus twenty.

These observations need not agree.

Subsequently, a word is read at **68 plus a calculated displacement** obtained by masking a result to thirty bits and shifting right by twenty. That displacement ranges from zero to 1,023, giving numeric source addresses 68–1,091. This is not generally another read of fixed G-68, although it coincides when the displacement is zero.

### Late updates and infinite repetition

G-status receives an unsigned 32-bit dependency result shifted right by eighteen, giving a value from zero through 16,383. Nearby, a separately obtained result undergoes the same shift. A further unsigned right shift by nineteen of either bounded quantity produces zero; this does not equate their original results.

Before the loop, a zero-valued address basis makes the selector source numeric address one. A dependency result shifted left by two supplies a byte store at selector plus seventeen. That shifted result is retained separately for the first loop iteration.

Each iteration contains two groups of five indirect calls. Between them, the function freshly reads the selector byte at address one and stores a byte at selector plus seventeen.

The first iteration’s stored value is the low byte of the retained pre-loop shifted quantity unsigned-shifted right by twenty-two. After the second call group, a new result shifted left by two supplies the next iteration’s call argument, while the separately retained byte-value quantity becomes zero.

Consequently, the loop’s direct byte store writes zero from its second iteration onward. Its destination remains dynamic. The first call group also receives the most recently retained selector shifted left by eighteen. There is no represented exit condition.

## Side effects

Direct effects include byte, halfword, and word stores; repeated accesses to identical or aliased destinations; global clearing; and the G-status update. Reads include fixed low addresses, globals, selectors, and dependency-derived word locations.

No restriction confines writes to caller-owned storage. Supplying one writable halfword pointer is insufficient to establish safe execution.

No explicit allocation, release, ownership transfer, or lifetime extension is established. Dependencies may retain, modify, allocate, or release resources; their contracts remain **documented_only**. No cleanup or rollback is established.

No explicit null, alignment, bounds, overflow, or dependency-result validation is visible. Continued execution requires callable reached targets and supported reached accesses. Failure behavior—including trapping, recovery, and partial effects—is **documented_only**.

## Dependencies

Only F-2dfc9bcff968 has an authoritative opaque identity in the supplied map.

| Opaque reference | Established interaction | Unresolved properties |
|---|---|---|
| F-unresolved-01 | Entry-continuation-derived indirect call; result feeds later arithmetic. | Identity, signature, implicit arguments, effects, termination. |
| F-unresolved-02 | Document-local reference for later unresolved indirect targets, receiving zero, duplicated, shifted, address-like, and split-result arguments. | Individual identities, preservation, ownership, errors, termination. |

F-unresolved-02 denotes a family, not evidence that all call sites invoke one function. Represented 64-bit results may be genuine wide results or reconstructed multiple outputs.

## Acceptance examples

These are conditional static examples, not executed tests. All require the relevant calls and accesses to complete.

1. **Repeated pointer-derived writes.** With V = 0x1234, the eight stores at 128P contain 0x1234 four times, then zero four times, alternating with stores at 64P. Final memory alone is insufficient.

2. **Halfword truncation.** For numeric P = 3, narrowing P shifted left by fifteen and seven gives 0x8000 and 0x0180. This does not establish address validity or alignment.

3. **Three initial snapshots.** If the successive G-address observations are 1, 2, and 3, the six clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

4. **Intervening derived store.** If a derived base is zero, all four destinations in the first derived-address group coincide. Four halfword stores remain required, including the displacement-addressed second store.

5. **Selector destination.** A selector byte of 0xFF selects numeric address 272. A direct G-base observation is not this selector operation.

6. **Retained G-base.** If the later retained G-base observation is 2, the byte destination is 19 and the subsequent word-read address is 128, even if calls change G-base to 3 meanwhile.

7. **Independent G-work observations.** If the post-clear G-work snapshot is 0x00400001, its two byte values are 1 and 1. If the later fresh destination observation is 2, the corresponding word-store destination is 67,108,884 under finite-width address arithmetic.

8. **Independent address-68 reads.** If the three fixed observations produce 10, 20, and 30, the two calls receive 10 and 20 at their respective argument positions, and the later word store receives 30. A subsequent displacement of four reads a word at address 72 instead.

9. **Loop transition.** If the retained pre-loop shifted quantity is 0x00C00000, the first loop byte store contains 3; subsequent loop byte stores contain zero. Selector observations of 2 and 7 select destinations 19 and 24.

10. **Completion.** If execution continues without faults or nonreturning dependencies, acceptance requires repetition, not normal return.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and implicit entry state.
- Dependency identities, signatures, effects, and preservation guarantees.
- Exact signed arithmetic and pointer-conversion semantics.
- Endianness, alignment, supported addresses, and device-memory behavior.
- Global declaration widths, signedness, and overlap.
- Interpretation and reliability of secondary register outputs.
- Mutual ordering of independent reads within one represented assignment.
- Concurrency, interrupts, reentrancy, and external observation guarantees.
- Effects on confidence from reported omitted unreachable regions.
- Any higher-level semantic purpose.

These unknowns prevent a claim of complete executable equivalence. They do not justify merging distinct observations or replacing the trace with a guessed operation.

## Evidence

The supplied static representation establishes the access widths, local ordering, retained-value relationships, separate global observations, dependency-result propagation, and unconditional final loop described above.

It also reports omitted unreachable regions and overlapping global symbols. Those reports limit confidence; they do not establish additional runtime behavior.

No dependency implementations, instruction-level validation, calling-convention documentation, memory map, or runtime observations were supplied. No runtime tests have been performed.
