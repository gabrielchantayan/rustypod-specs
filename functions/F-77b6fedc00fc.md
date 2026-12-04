<!-- Trusted provenance: F-77b6fedc00fc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-77b6fedc00fc

## Purpose

F-77b6fedc00fc performs a long, ordered sequence of indirect calls and direct memory accesses, then enters an unconditional loop. Its visible effects include byte, halfword, and word stores, shared-state updates, selector-dependent addressing, and consumption of primary and secondary dependency results.

**Established static evidence:** four explicit inputs are insufficient to determine execution. Incoming machine state, shared-storage reads, and dependency results also control arguments, destinations, and stored values. The final visible region has no normal exit.

**Inferred intent:** repeated clearing and paired accesses could reflect initialization or device-oriented activity. Neither interpretation is established. This contract assigns no application meaning to the addresses, shared slots, or numeric byte values.

**Scope:** this is a static behavioral contract. Unknown dependency behavior and incomplete environmental information remain explicitly unresolved.

## Interface

### Explicit inputs

| Input | Visible representation | Established use |
|---|---|---|
| First scalar | 32-bit integer | Shifted left by 12 and supplied twice to the first indirect call. |
| Second scalar | 32-bit integer | Doubled to form the first byte-store destination. |
| Address-like input | Address represented through 32-bit integer transformations; associated direct storage is 16 bits wide | Retained across calls, passed in shifted forms, and used to derive halfword-store destinations and values. |
| Halfword input | 16-bit uninterpreted pattern | Stored repeatedly in the initial halfword-write region. |

There is no explicit size, capacity, ownership descriptor, or error-output argument. The address-like input is not a conventional bounded output buffer: many destinations depend on unrelated machine state, shared storage, or dependency results.

### Implicit inputs

Execution also consumes:

- An incoming byte not initialized within the operation.
- An incoming control-flow-related value used to derive the first call target.
- Shared values identified below.
- Dependency results represented as 32-bit values, paired 32-bit portions of a 64-bit result, and secondary machine results.

No conventional function signature accounting for all these machine-state dependencies is established.

### Completion and preconditions

No explicit return value or normal-return path is visible. Reaching the final loop establishes continued repetition only if its calls return and its accesses complete.

For any particular execution to proceed without fault, all selected destinations and read locations must support the indicated access widths, and all selected call targets must be executable under the actual calling convention. Some visible accesses target address zero or other low addresses. A non-null address-like input does not make the operation safe.

Endianness, alignment requirements, privilege requirements, and address validity are **documented_only** unknowns. No visible checks establish them.

## Behavior

### Widths, arithmetic, and access interpretation

The representation distinguishes 8-bit byte accesses, 16-bit halfword stores, 32-bit word accesses, and dependency results split into low and high 32-bit portions.

A narrow store preserves only its destination-width bit pattern. Byte stores derived from words retain eight bits; halfword stores retain sixteen bits. Byte selectors are zero-extended before address arithmetic.

Address multiplication and left shifts must not silently acquire a wider intermediate. The visible calculations use 32-bit representations. Where conclusions require wraparound, this contract explicitly conditions them on 32-bit modular arithmetic. Signed left-shift overflow and out-of-range signed arithmetic are not independently resolved by the supplied representation.

Logical right shifts of unsigned 32-bit values discard low bits and introduce zero high bits. These operations support the range and zero-result conclusions stated below.

### Stable shared-storage identities

The following identifiers distinguish storage dependencies without assigning application semantics.

| Identifier | Visible role |
|---|---|
| **S-01** | Shared 32-bit word snapshotted immediately before the thirty-bit branch’s byte store. |
| **S-02** | Shared 32-bit address-generating value used in an early halfword-clearing group. |
| **S-03** | Shared slot explicitly cleared at several boundaries in the halfword and call regions. |
| **S-04** | Shared word cleared before the substantial byte/word region, later snapshotted for a shifted word-store value, cleared again, and subsequently reread for other effects. |
| **S-05** | Shared address-like selector read at several later points. It is used directly as a numeric address component, not necessarily as a byte selector. |
| **S-06** | Shared 32-bit word at address `0x44`, separately read for two calls and later for a word store. |
| **S-07** | Shared slot assigned a dependency result logically shifted right by 18. |

These names identify distinct visible storage references, not a guarantee of physically disjoint storage. The supplied material reports overlapping shared storage. Derived accesses may also alias these locations.

The declaration width of S-05 is not supplied. Its uses include conversion to an unsigned 32-bit value and direct address arithmetic; treating it as an 8-bit selector is unsupported.

### Entry and early dependency chain

The first direct memory effect stores the implicit incoming byte at twice the second scalar. It precedes the first indirect call, whose two explicit arguments both equal the first scalar shifted left by 12.

A long ordered dependency chain follows. Many boundaries forward a preceding result shifted left by two. Some calls instead receive an unshifted result together with its shifted form.

Several early byte stores use a dependency result shifted left by three as their destination and the implicit incoming byte as their payload. Associated calls receive two copies of a result shifted left by 14. A later byte destination uses a left shift of 23, followed by a call with two zero arguments.

These transformations are distinct. They do not establish buffer indexing, lengths, or a uniform record layout. Intervening calls remain part of the observable ordering.

### Thirty-bit branch and its shared snapshot

After obtaining the controlling 32-bit unsigned dependency result, the operation **unconditionally reads S-01 into a saved value**. This read occurs before storing the implicit byte at the controlling result shifted left by three. Only after that store does it test whether the controlling result masked with `0x3fffffff` equals zero.

The additional call sequence is selected exactly when all low thirty bits are zero. Thus zero, `0x40000000`, `0x80000000`, and `0xc0000000` select it; a set bit anywhere in the low thirty bits bypasses it.

On the selected branch, a call with a zero argument and four intervening calls precede a call receiving the **saved S-01 value shifted left by two**. This is the pre-store snapshot, not a fresh shared read.

That distinction survives both possible sources of mutation:

- The intervening byte store may alias S-01.
- Dependencies may modify S-01 before the saved value is passed onward.

S-01 is read even when the additional sequence is bypassed. Neither branch is a visible error handler or return path. Subsequent call-target selection remains dependent on the branch’s control-flow state.

### Initial halfword writes and shared clearing

Calls preceding the initial halfword group receive retained address-input forms, including twice the address and the address shifted left by six.

Let the retained address-like input be the numeric address basis for this group. The direct stores begin with:

- The halfword input at twice that basis.
- The low sixteen bits of that basis shifted left by 15 at the undoubled address.

Eight ordered pairs follow, each writing first to the basis multiplied by 128 and then to the basis multiplied by 64. The first four times-128 stores use the halfword input; the remaining four use zero. The first times-64 store uses the earlier shift-by-15 halfword; the remaining seven use the low sixteen bits of the basis shifted left by seven.

These are eighteen separate halfword stores. Repeated identical writes must not be collapsed merely because ordinary memory would retain only the last value.

The next clearing group has three separately represented reads of S-02:

- The first supplies a saved basis for four later stores.
- The second supplies the times-32 destination.
- The third supplies the times-64 destination.

The times-64 clear occurs before the times-32 clear. Four further halfword clears use the first saved basis, at multipliers `0x100000`, `0x80000`, `0x100000`, and `0x80000`, in that order. Equality among the three read values is not guaranteed by a synchronization contract.

S-03 is then explicitly cleared. Two further explicit clears of S-03 occur after intervening call groups and before the extended dependency-derived halfword region. Two more occur later: after another derived halfword-clearing group, and after the group whose retained numeric bases are zero. These are separate writes, not a promise that S-03 remains zero between them.

### Dependency-derived halfword regions

Several dependencies yield 64-bit represented results whose low and high 32-bit portions are both consumed. High portions contribute to subsequent shifts and address bases; discarding them changes visible behavior.

Recurring halfword groups form a base by shifting a dependency-derived value left by 16. Destinations include twice that base, the base itself, and the base plus its low 24 bits logically shifted right by 14.

Later groups also store at the base multiplied by 256 and at that scaled destination plus a dependency-derived offset. Calls intervene before some offset-dependent stores. Payloads include zero, retained halfwords, and truncated shifted values.

Under 32-bit modular arithmetic, a shift-by-16 base has sixteen zero low bits. Halfword truncations of that base, or of further left-shifted forms, are consequently zero. Not every derived payload is zero: one expression extracts bits from a masked retained value before shifting and truncating.

Other retained numeric bases are explicitly zero before use. The corresponding halfword stores target address zero, repeatedly and without a local avoidance branch.

Subsequent clearing groups use secondary machine results as halfword-address bases. Those results cannot be replaced with the declared primary return value.

### Byte-selected transfers and word-associated state

Before the substantial byte/word region, S-04 receives an expression whose retained source value is explicitly zero; the assigned word is therefore zero.

The region contains repeated selector-driven byte transfers separated by calls. A typical relationship combines a word read at a derived basis plus four with a selector read at a differently scaled address, then stores the word’s low byte at the zero-extended selector plus `0x11`.

Selectors also come from addresses formed with factors such as two, four, `0x400`, and `0x800`. Some derive from previous byte selectors; others derive from retained dependency values or high result portions. Similar appearance does not justify replacing these relationships with one array traversal.

A byte selector ranges from zero through 255, so adding `0x11` gives byte destinations from `0x11` through `0x110`. This range does not apply to direct uses of S-05.

Word stores use destinations including a dependency value multiplied by four plus `0x14`, and other values multiplied by eight, sixteen, or larger factors plus that displacement. Payloads include zero, retained selectors, scaled dependency values, and words read from other locations.

Further groups read adjacent words at a dependency-derived basis and basis plus four, while passing the address at basis plus twelve to a call. This establishes those individual offsets, not a complete record type or ownership model.

### Ordered S-04 and S-05 dependencies

S-04’s early clear does not determine its later snapshots.

After a later dependency-derived word store, the operation reads S-04 into a saved value **before another call group**. A subsequent word store at four times a dependency result plus `0x14` receives that saved value shifted left by five. Mutations of S-04 during the calls do not replace the saved payload.

S-05 is first read much earlier in the byte-transfer region. Its widened value selects a direct byte destination at that value plus `0x11`, receiving zero, and also feeds subsequent call arguments and address calculations.

Still later, the operation clears S-04 again. Calls follow; then a direct word store writes zero at four times a dependency result plus `0x14`. **Only after that store is S-04 reread and saved.** Further calls precede a fresh S-05 read used as a direct destination basis. The stored byte is the low byte of the saved S-04 word.

Additional calls consume shifted forms of that saved word. After those calls, S-05 is read again. This new S-05 value selects the destination receiving the low byte of the saved S-04 word logically shifted right by 22. Reusing the preceding S-05 snapshot would erase a visible dependency.

After another call group, the most recently saved S-05 value, multiplied by 64, supplies a word-read address. The resulting word is stored at four times itself plus `0x14`. **S-04 is then read again**, multiplied by `0x2000000`, and retained as a destination basis. Following more calls, the earlier word is stored at that retained basis plus `0x14`.

Thus S-04 supplies different snapshots for a shifted payload, later byte payloads, and a later destination. S-05 likewise has separate reads across call boundaries.

### S-06, literal byte writes, and S-07

A later region writes matching byte payloads at offsets `0x11` and one from a common derived basis, in that order.

In another group, a word read from a retained basis is shifted left by ten. The operation writes eight at that basis plus `0x11`, then calls a dependency using the shifted word, a **fresh S-06 read**, and the shifted word again.

After intervening calls, it writes five at the same basis plus `0x11`. The next call uses a newly derived shifted result and **another S-06 read**. The two reads must not be treated as one snapshot.

Still later, a further S-06 read supplies a direct word store at eight times a dependency result plus `0x14`. A subsequent word transfer reads at an extracted numeric offset plus `0x44`; this is a derived memory read, not unconditionally another S-06 read. It aliases S-06 when that offset is zero.

Separately, S-07 receives an unsigned dependency result logically shifted right by 18. Its assigned value is at most 16,383. A subsequent logical right shift of that retained value by 19 is necessarily zero. This does not establish that S-07 itself remains unchanged after calls.

### Final unconditional loop

Immediately before loop entry, a dependency-derived 32-bit value is shifted left by two. The operation reads a byte at address one and writes the low byte of the shifted value at the selector plus `0x11`. It retains both that shifted value and the selector.

Each iteration has two ordered call groups separated by a selector read and byte store:

- The first call receives the **current shifted dependency value** and the **previously read selector shifted left by 18**. For the first iteration, that selector is the pre-loop read. For later iterations, it is the preceding iteration’s reread.
- Four further calls complete the first group.
- The byte at address one is then reread. The resulting selector determines the destination at selector plus `0x11`.
- The second group begins with a call receiving the preceding group’s result shifted left by two. Four further calls produce the value that, shifted left by two, becomes the next iteration’s current dependency value.

The first loop store uses the low byte of the initially retained shifted value logically shifted right by 22. Every later loop store uses zero. Newly produced dependency values continue to feed calls; they do not refresh that first-iteration payload.

The reread selector determines the current store and the following iteration’s selector-derived call argument. It cannot replace the prior selector in the current iteration’s first call.

There is no visible exit, iteration limit, delay guarantee, or normal completion.

## Side effects

All direct accesses and shared assignments described above are observable ordering constraints. Unknown calls remain between their surrounding accesses.

The operation is not visibly transactional. Earlier writes are not rolled back when a later call fails to return or an access faults. No explicit validation or local recovery handles invalid addresses, misalignment, arithmetic overflow, or unavailable call targets.

No allocation, release, or ownership-transfer protocol is established. The address-like input must not be described as consumed, freed, or retained by a known owner. Dependency memory-management effects remain **documented_only**.

Shared-state reads, aliasing, and repeated selectors permit sensitivity to external mutation. Atomicity, synchronization, reentrancy, and thread safety are unresolved.

## Dependencies

The supplied map identifies F-77b6fedc00fc but provides no verified opaque identities for its indirect callees.

**F-UNRESOLVED-01** is a collective documentation handle for unresolved call targets, not a claim that all call sites invoke one function.

Visible interactions include zero through four explicit arguments, duplicated arguments, shifted scalar and address values, primary results, paired result portions, and secondary machine results.

Actual targets, signatures, ownership effects, global preservation, failure behavior, and nonlocal control transfers are **documented_only**. No dependency is assumed pure, returning, or memory preserving.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Entry ordering.** With valid memory and executable targets, the implicit incoming byte is stored at twice the second scalar before the first call. The halfword input is not its payload.

2. **Branch snapshot.** Suppose S-01 is read as three and the controlling result is `0x40000000`. The additional sequence is selected. Its saved-value argument is twelve, even if the intervening byte store or calls change S-01 to seven.

3. **Bypassed branch read.** A controlling result of `0x40000001` bypasses the additional sequence, but the preceding S-01 read still occurs.

4. **Repeated halfword events.** With individually observable stores, all eighteen initial halfword stores remain distinct, including repeated writes with identical destinations and payloads.

5. **Saved versus fresh S-04.** If the first later S-04 snapshot is three, its shifted word-store payload is 96. A call changing S-04 to seven does not change that saved payload.

6. **Later S-04 reread.** If the second explicit clear is followed by calls or an aliasing direct store that changes S-04, the read after the direct zero word store observes the resulting value rather than an assumed zero.

7. **Separate S-05 reads.** If the two late S-05 reads produce three and seven, their associated byte destinations are `0x14` and `0x18`.

8. **Separate S-06 reads.** If S-06 is one for the call following the byte write of eight and two for the call following the write of five, those calls receive one and two respectively.

9. **Selector range.** A byte selector of `0xff` selects destination `0x110`. A direct S-05 value is not constrained to that range.

10. **Loop carry.** If the pre-loop selector is three and the first iteration rereads seven, the first iteration’s opening call receives `0x000c0000` as its selector argument. Its store targets `0x18`; the next iteration’s opening selector argument is `0x001c0000`.

11. **Loop payload.** Under 32-bit modular shifting, a pre-loop dependency result of `0x03c00000` produces an initial shifted value of `0x0f000000`. The pre-loop byte payload is zero, the first loop payload is `0x3c`, and later loop payloads are zero.

12. **Noncompletion.** If the final loop is reached and every call and access completes, no finite iteration count produces a normal return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and shared-state meanings.
- Exact call targets, calling conventions, and completeness of implicit inputs.
- Signed overflow rules, definitive address width, endianness, and alignment.
- S-05’s underlying declaration width.
- Validity and interpretation of zero and low addresses.
- Physical overlap among shared slots and derived destinations.
- Dependency allocation, release, mutation, and control-transfer effects.
- Whether omitted regions or overlapping storage limit the recovered control-flow model.

These unknowns do not justify discarding visible snapshots, merging fresh reads, or replacing dependency behavior with assumed preservation.

## Evidence

The contract derives solely from the supplied static representation. Established support includes access widths, explicit arithmetic, the unconditional S-01 snapshot before the branch-associated store, distinct shared-state read/write ordering, paired-result consumption, and the final loop’s prior-selector dependency.

The supplied material reports omitted unreachable regions and overlapping shared storage. Those reports limit interpretation; they do not establish additional executable behavior.

No implementation access, dependency inspection, runtime execution, smoke run, or runtime tests have been performed. The acceptance examples express conditional static obligations, not observed outcomes.
