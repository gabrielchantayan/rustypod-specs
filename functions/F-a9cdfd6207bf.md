<!-- Trusted provenance: F-a9cdfd6207bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a9cdfd6207bf

## Purpose

F-a9cdfd6207bf performs an ordered sequence of indirect calls, externally addressed memory accesses, and shared-state assignments, then enters an unconditional repeating phase. No normal return is visible.

**Established static evidence:** explicit effects include byte, halfword, and word accesses; repeated stores to identical address expressions; separate reads of named shared locations; forwarding and splitting of dependency results; and unconditional terminal repetition.

**Inferred intent:** the opening and repeating regions may represent initialization followed by persistent servicing. No device protocol, scheduler, reset semantics, or object model is established.

This contract describes the supplied static representation. It does not establish that its recovered interface, address calculations, or omitted regions faithfully describe an executable in every respect.

## Interface

### Explicit inputs

| Input | Represented width | Visible role |
|---|---:|---|
| First argument | 32 bits | No direct use shown. |
| Second argument | 32 bits | No direct use shown. |
| Third argument | 32-bit numerical address | Halfword destination and operand in address and call-argument calculations. |
| Fourth argument | 16 bits | Payload for opening halfword stores. |

Let \(P\) denote the third argument’s numerical address and \(V\) the fourth argument.

Multiplication of \(P\) is numerical address arithmetic, not ordinary indexing into an established allocation. Supplying writable storage at \(P\) alone does not make the other calculated destinations valid.

The first two arguments’ absence from explicit expressions does not establish that their incoming machine-register contents are irrelevant to indirect dependencies.

### Additional context

The opening operations also consume:

- A control-flow-related value used to calculate the first call target.
- A register-carried value shifted left by four for the first call.
- A signed 16-bit contextual value shifted left by five for early halfword payloads.

Later accesses consume secondary call-result channels outside the ordinary represented return value. Their calling convention and validity are unresolved.

### Outputs and completion

There is no explicit return value. If the terminal phase is reached and its calls and accesses continue completing, execution repeats indefinitely.

Dependency non-return, exceptions, traps, and memory faults can prevent further progress. No recovery behavior is supplied.

### Widths and arithmetic

Explicit memory operations have widths of 8, 16, or 32 bits. Some dependency results are represented as 64 bits and separated into low and high 32-bit components.

Narrow stores retain only the low destination-width bits. Logical right shifts of unsigned 32-bit values use zero extension. Signed overflow, signed left shifts, and numerical-address overflow are **documented_only**; the representation does not establish a portable arithmetic model.

Where a consequence requires 32-bit wrapping arithmetic, this contract states that condition. Byte order, alignment requirements, permissions, and memory-mapped device behavior remain unknown.

## Behavior

### 1. Opening calls and halfword stores

Four indirect calls precede the opening stores. The first receives \(2P\) and the contextual register value shifted left by four. The third receives \(2P\) in both visible argument positions. The second and fourth show no explicit arguments. None is established as pure.

Let \(H\) be the low 16 bits of the signed contextual halfword shifted left by five, wherever that shift is meaningful.

The ordered halfword writes are:

1. \(V\) at \(2P\), then \(H\) at \(P\).
2. Eight pairs, each writing at \(128P\) before \(64P\):
   - First pair: \(V\), then \(H\).
   - Next three pairs: \(V\), then the low 16 bits of \(128P\).
   - Final four pairs: zero, then the low 16 bits of \(128P\).

Repeated writes remain part of the observable behavior even when their final contents coincide. There is no visible null, capacity, or range check.

### 2. Three shared-base reads and reset-cleared state

After the opening writes, the named shared-base location `iRam0881b084` is read **three separate times, in order, before the first clearing store**.

Call their 32-bit captured values \(B_1\), \(B_2\), and \(B_3\), in read order. Their uses differ:

| Read | Retained use |
|---|---|
| First, \(B_1\) | Supplies the final four halfword destinations. |
| Second, \(B_2\) | Supplies the second destination, multiplied by 32. |
| Third, \(B_3\) | Supplies the first destination, multiplied by 64. |

The six halfword zero stores then target, in order:

\[
64B_3,\quad 32B_2,\quad
2^{20}B_1,\quad 2^{19}B_1,\quad
2^{20}B_1,\quad 2^{19}B_1.
\]

There is no intervening call among these three reads or these six stores. Nevertheless, collapsing the reads into one snapshot requires an additional stability and read-observability assumption not established here.

The function next assigns zero to `_Reset`. This reset-cleared location is not interchangeable with `_NotUsed`.

Five explicit zero assignments to `_Reset` appear across the supplied sequence:

- After these six stores.
- After the first following zero-seeded call groups.
- After the next result-forwarding call groups.
- After the large dependency-derived halfword region.
- After the later zero-derived halfword region.

Their storage width and overlap with other symbols are not fully declared. No explicit read of `_Reset` is shown. The assignments do not establish that dependencies preserve its value.

### 3. Dependency-derived halfword updates

Following the early reset-cleared boundaries, a large region uses dependency results to construct destinations and subsequent arguments. High halves of represented 64-bit results materially contribute to these calculations.

Recurring halfword destinations include:

- Twice a derived numerical base.
- The base itself.
- The base plus \((B \mathbin{\&} 0xFFFFFF) \mathbin{\gg} 14\).
- The base multiplied by 256, with or without a result-derived displacement.

Calls separate several update groups. Values captured before those calls remain operands afterward; this does not imply preservation of the memory from which other values will later be read.

Several bases are formed by shifting a result left by 16. Under 32-bit wrapping arithmetic, their low 16 bits are zero, and narrowing certain further left-shifted values to 16 bits produces zero. Such simplifications concern payloads, not permission to omit stores.

The region ends with additional halfword updates and repeated clearing pairs. A later zero-seeded region explicitly keeps its destination-producing values at zero. Its twelve halfword stores consequently address numerical zero in the representation. These are not validation failures or null-rejection branches.

### 4. Secondary-result clearing and initial `_NotUsed` assignment

A subsequent region obtains one base through an ordinary represented result and four more through secondary result channels.

For each base, the function writes a halfword zero at twice the numerical base before writing a halfword zero at the base. The three middle secondary-result groups repeat that pair; the last does not.

After the final pair, `_NotUsed` receives an expression derived from an explicitly zero value, so the represented assignment writes zero. This is a separate state assignment from all preceding `_Reset` clears.

The following calls may change `_NotUsed`. None of its later reads may be replaced with the initial zero merely because this assignment occurred.

### 5. Selector-addressed bytes and word payloads

The largest middle region alternates indirect calls with byte and word accesses.

A common byte operation first loads an unsigned 8-bit selector \(s\), then writes at numerical address \(s+0x11\). For these explicit byte selectors, destinations range from 17 through 272 inclusive.

Selector-read addresses vary substantially: doubling, quadrupling, scaling by 1024 or 2048, larger shifts, and addition of one all occur. There is no established object-table base or uniform record size.

Byte payloads include:

- The low byte of a word read.
- The low byte of a shifted dependency result.
- The low byte remaining after a logical right shift by 22.
- Zero.

Many payload writes are followed by calls and a later selector reload before another write. Equal selector-address expressions do not imply equal loaded selectors.

Word stores commonly add displacement \(0x14\) after different scaling operations. That recurrence alone does not establish a common structure field. Word reads may themselves supply later payloads or address operands.

### 6. First `Reset_1` snapshot and first `_NotUsed` snapshot

The following named-global events occur within and after the selector-heavy region.

**First `Reset_1` read.** After a call group, the function reads `Reset_1`, converts it to an unsigned numerical value, and writes a zero byte at that value plus \(0x11\).

This captured value is retained across further calls and a separate payload-byte update. It supplies repeated arguments to a later call and then a left-shift-by-two argument to another call. After another call group, the retained value supplies the selector-read address \(2R+1\); the newly loaded selector then replaces it for subsequent operations.

There is no second `Reset_1` read during that retained-value chain.

**First `_NotUsed` read.** Later, after paired byte updates and a word store based on the high half of a dependency result, the function reads `_NotUsed` into a represented 32-bit captured value.

Calls then intervene. A subsequent dependency-derived destination receives a word containing that captured value shifted left by five. The function does not reload `_NotUsed` for this payload.

### 7. Byte assignments of 8 and 5; first two fixed-location word reads

Later, the function retains a computed word-region base across calls and selector writes. It reads a word at that base and shifts the read value left by ten.

It then performs this ordered sequence:

- Writes byte value 8 at the retained base plus \(0x11\).
- Reads the fixed 32-bit location `_DAT_00000044`, at numerical address \(0x44\), for an ensuing indirect call. That call also receives the previously computed shifted word value.
- Executes further calls.
- Writes byte value 5 at the same retained base plus \(0x11\).
- Reads `_DAT_00000044` again for the next indirect call, alongside a shifted dependency result.

These are two distinct fixed-location reads. Both occur **after** their respective byte assignments and **before** the calls consuming them. The first read is not reusable for the second without an unsupported stability assumption.

Further word stores and calls follow.

### 8. Word-region accesses and final `_NotUsed` clear

Later word-oriented regions are accessed at byte offsets zero and four. An address twelve bytes into a region is passed to a dependency. The representation does not establish allocation bounds, ownership, or a formal record layout.

Payload writes derived from these word reads are separated from later selector reloads by calls. A captured word payload can therefore remain fixed while its eventual selector-derived destination changes.

After one such chain, including a byte payload derived by right shift by 22 and additional calls, the function explicitly assigns zero to `_NotUsed` for the final time shown.

### 9. Second and third `_NotUsed` reads; remaining `Reset_1` reads

**Second `_NotUsed` read.** Following that final clear, five indirect calls execute. A result-derived word destination then receives zero. Only afterward does the function read `_NotUsed` again.

Thus this read occurs after both the clear and intervening dependencies; its value is not established as zero.

Additional calls occur before the **second `Reset_1` read**. The function then writes the low byte of the captured `_NotUsed` value at the newly read `Reset_1` numerical value plus \(0x11\). The destination does not use the first `Reset_1` snapshot.

The same captured `_NotUsed` value remains live across subsequent calls. It supplies shifted call arguments, including a logical right shift by six.

After those calls, the **third `Reset_1` read** supplies a new captured numerical value. At that value plus \(0x11\), the function writes the low byte of the captured `_NotUsed` value logically shifted right by 22.

The third `Reset_1` snapshot is retained across another call group. It then supplies the address of a word read at 64 times that snapshot. The loaded word is written to a destination formed as four times its own numerical value plus \(0x14\).

**Third `_NotUsed` read.** After that word store, `_NotUsed` is read again. This new snapshot, multiplied by \(2^{25}\), supplies a destination base. Calls intervene before the earlier loaded word is stored at that base plus \(0x14\).

The three `_NotUsed` snapshots have different uses and must remain distinct:

1. Captured payload shifted left by five.
2. Captured byte payloads and shifted call arguments after the final clear.
3. Captured destination base multiplied by \(2^{25}\).

### 10. Third fixed-location read, computed-address read, and supervisor state

After further selector writes and dependency calls, a fresh result \(Q\) determines a word destination \(8Q+0x14\). The function reads `_DAT_00000044` for the **third** time and stores that word there.

It also retains:

\[
K=(Q \mathbin{\&} 0x3FFFFFFF)\mathbin{\gg}20.
\]

After intervening calls, it performs a separate word read at \(K+0x44\), then stores that word at another result-derived destination ending in \(0x14\).

This computed-address read is not a fourth fixed-location read. Its address lies from \(0x44\) through \(0x443\); it equals \(0x44\) only when \(K=0\). Even then, its later read event cannot be merged with the earlier fixed-location read.

Subsequently, a dependency result logically shifted right by 18 is assigned to `_SupervisorCall`. Its represented value lies from 0 through 16383. A later logical right shift of that captured value by 19 yields zero; this does not establish what dependencies do to `_SupervisorCall`.

Two later selector clears explicitly read their selectors from numerical address one because the retained address-producing index is zero.

### 11. Unconditional repeating phase

Before entering the loop, the function captures a result shifted left by two, loads a byte selector from address one, and writes the shifted result’s low byte at selector plus \(0x11\).

Each iteration:

- Executes five indirect calls. The first consumes the current shifted result and the previously captured selector shifted left by 18.
- Reloads the selector from address one.
- Writes a byte at the newly selected destination.
- Executes five more calls, obtaining the result shifted left by two for the next iteration.

The first in-loop payload is the low byte of the initially captured shifted result logically shifted right by 22. After the first iteration, its separate payload source is explicitly zero and remains zero. Later iterations therefore write zero, while their selector destinations remain dynamic.

No termination condition, cancellation check, explicit delay, or normal-return branch is visible.

## Side effects

The observable contract includes explicit memory accesses and dependency effects. Repeated reads, repeated writes, and calls between them are material—not merely final memory contents.

Distinct numerical address expressions may alias each other or named globals. The supplied overlap warning prevents assuming that `_Reset`, `_NotUsed`, `Reset_1`, and other named storage have independent, nonoverlapping backing memory. They nevertheless identify distinct represented accesses and must not be conflated.

No allocation, release, reference-count adjustment, or ownership transfer is explicitly established. Passing an address does not establish borrowing, retention, release authority, or even that a dependency interprets it as memory.

There is no visible error status, validation branch, rollback, or recovery. Earlier effects remain possible if a later access faults or a dependency does not return. Atomicity, synchronization, thread safety, and reentrancy are unresolved.

## Dependencies

F-a9cdfd6207bf is the only supplied resolved opaque function identity. All visible calls are indirect; no additional resolved dependency IDs are available.

Unresolved dependencies consume zero-seeded groups, shifted values, numerical addresses, split 64-bit results, and addresses into word-oriented regions. They provide ordinary results and secondary result channels.

Their identities, complete signatures, memory effects, ownership behavior, failure modes, and termination are **documented_only**. No dependency is assumed to preserve globals, selector storage, payload storage, or ownership state.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Opening ordering.** With valid destinations, returning calls, \(P=0x100\), \(V=0xBEEF\), and contextual halfword 3, the first halfword writes are `0xBEEF` at `0x200`, then `0x0060` at `0x100`. The eight pairs address `0x8000` before `0x4000`.

2. **Independent shared-base snapshots.** If the three base reads return 1, 2, and 3, the six clearing destinations are `0xC0`, `0x40`, `0x100000`, `0x80000`, `0x100000`, and `0x80000`. Using one captured value for all six is incorrect.

3. **Selector redirection.** A selector of 7 targets address 24. If calls change the selector to 9 before a reload, the later clear targets address 26, not necessarily 24.

4. **Captured `_NotUsed` payload.** If its first read returns 3, the later word payload is 96, provided that shift is valid. A dependency’s intervening change to the global does not change this captured payload.

5. **Read after final clear.** If a dependency changes `_NotUsed` to `0x004000AB` after its final clear but before its second read, the ensuing byte payloads are `0xAB` and 1. Treating them as zero would omit the later snapshot.

6. **Independent `Reset_1` destinations.** If the second and third reads return 7 and 9, their byte destinations are 24 and 26. The subsequent word-read address retained from the third snapshot is 576.

7. **Fixed versus computed reads.** The reads following assignments of 8 and 5 must observe their respective post-store states. If \(Q=0x00100000\) later, \(K=1\): the computed word read is at `0x45`, not `0x44`.

8. **Loop transition.** If the initial shifted loop value is `0x00400000`, the first in-loop payload is 1. Later iterations write zero at each freshly selected destination. Returning after a fixed iteration count would contradict the visible control flow.

## Uncertainties

The following remain **documented_only**:

- Complete machine-level inputs, calling convention, and secondary result channels.
- Accuracy of recovered control flow and numerical address arithmetic.
- Dependency contracts and effects.
- Declared storage widths of named globals where absent, including `Reset_1`; byte-selector bounds are not automatically applicable to every named-global conversion.
- Global overlap, byte order, alignment, mapping, and device semantics.
- Signed overflow and left-shift behavior.
- Meaning and validity of low-address accesses.
- Behavior of removed unreachable regions.
- Timing, interruption, faults, and runtime termination.

Initialization and servicing remain inferred intent, not acceptance requirements.

## Evidence

This specification derives from static inspection of the supplied representation, not from the prior draft’s assertions.

The three shared-base reads, three `_NotUsed` reads, three `Reset_1` reads, three fixed-location word reads, and separate later computed-address word read have individually identifiable consumers and ordering boundaries. Their distinction does not require assuming dependency purity or global stability.

The supplied notices identify omitted unreachable regions and overlapping shared symbols but do not establish omitted behavior or precise storage layouts.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed. All acceptance examples are conditional consequences of the static representation.
