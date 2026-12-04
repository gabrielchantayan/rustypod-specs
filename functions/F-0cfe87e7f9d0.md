<!-- Trusted provenance: F-0cfe87e7f9d0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0cfe87e7f9d0

## Purpose

F-0cfe87e7f9d0 performs an ordered sequence of indirect calls, memory reads, memory writes, and shared-state updates, followed by an unconditional repeating call-and-write cycle. No normal return is represented.

Its application-level purpose is not established. Initialization, device control, and command submission are possible interpretations, not requirements. Shared-storage names do not establish reset, exception, or supervisor semantics.

This contract distinguishes **established static evidence**, arithmetic consequences conditional on a stated numeric model, and **documented_only** unknowns. It does not assign semantic meaning to unresolved dependencies. No runtime tests have been performed.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use is visible. |
| Second | 32-bit uninterpreted value | No explicit use is visible. |
| Third | Pointer to a signed 16-bit quantity | Directly written through and repeatedly transformed as a numeric address. |
| Fourth | 16-bit uninterpreted value | Stored at addresses derived from the third argument. |

Let **P** denote the third argument’s numeric address representation and **V** the fourth argument’s 16-bit pattern. These are specification notation.

P is not established as an array, allocation, handle, or count. Multiplying P changes the numeric destination address; it is not ordinary element indexing.

### Effective entry-state inputs

Behavior also depends on:

- An incoming control-flow-related value used to derive the first call destination.
- An incoming 32-bit represented value shifted left by four for that call.
- An incoming signed 16-bit quantity shifted left by five for early stores.
- Secondary result state from indirect calls, subsequently used as addresses and arithmetic operands.
- Shared storage and memory reached through calculated addresses.

The calling convention, initialization requirements, and preservation rules for these additional inputs are **documented_only**.

### Shared-storage notation

The following labels identify source-visible storage roles without claiming application semantics or disjoint physical storage:

| Label | Role |
|---|---|
| **Address state** | Shared quantity read three times before the first six clearing stores. |
| **Clear state** | Shared location repeatedly assigned zero during early setup. |
| **Transfer state** | Shared location initially assigned a zero-valued expression, later read for transfers and address formation, and explicitly cleared near the end. |
| **Shared selector** | Shared scalar independently read at three later stages for destinations offset by 17. |
| **Published state** | Shared location assigned an unsigned dependency result shifted right by 18. |

Address state and Transfer state are consumed as 32-bit represented quantities. The supplied material does not establish complete storage declarations, overlap relationships, or the Shared selector’s declared width and signedness. Its reads must not automatically be replaced with unsigned-byte loads.

### Outputs, errors, and preconditions

No return value, status code, rollback interface, or normal exit is represented. If all reached accesses succeed and all terminal-loop calls return, execution remains in that loop.

Successful progression requires supported reads, writable destinations, and executable indirect-call targets throughout the reached path. Writable memory at P alone is insufficient. There are no visible null, alignment, permission, range, or dependency-result checks.

Fault delivery, nonreturning calls, and external control transfers are environment-dependent. No conventional ownership transfer is established.

## Behavior

### Widths and address interpretation

Direct accesses have widths of 8, 16, or 32 bits. Some calls produce a represented 64-bit result whose low and high 32-bit halves are separately consumed.

A 16-bit store retains the low 16 bits; an 8-bit store retains the low eight bits. Explicit unsigned-byte loads produce values from 0 through 255. Unsigned right shifts do not sign-extend.

Address formulas below use a **conditional 32-bit bit-vector interpretation**: scaling and left shifting retain the low 32 bits. This makes truncation consequences precise, but does not establish portable behavior for the represented signed arithmetic, pointer conversions, overflowing operations, or alignment. Those target-specific matters remain **documented_only**. Byte order is unspecified.

Ordering means the order represented in the supplied body. It does not establish hardware bus ordering or concurrent visibility guarantees.

### Entry calls and initial stores

Four indirect calls precede the first direct store:

- The first receives twice P and the incoming 32-bit value shifted left by four.
- A call with no explicit arguments follows.
- The third receives twice P in both explicit positions.
- Another call with no explicit arguments follows.

After they return, the function performs these separate 16-bit stores:

| Store positions | Destinations and values, in order |
|---|---|
| 1–4 | V at 2P; narrowed incoming signed quantity shifted left by five at P; V at 128P; the same narrowed shifted quantity at 64P. |
| 5–10 | Three pairs: V at 128P, then the low 16 bits of 128P at 64P. |
| 11–18 | Four pairs: zero at 128P, then the low 16 bits of 128P at 64P. |

All 18 writes remain part of the behavior, including repeated identical writes. The original 16-bit contents at P are not visibly read.

### Three reads before shared-address clearing

After those stores, Address state is read **three separate times before any of the following six clearing stores**.

Call the read results **A₁**, **A₂**, and **A₃**, in read order:

- A₁ is retained for the final four destinations.
- A₂ supplies the second destination.
- A₃ supplies the first destination.

The six 16-bit zero stores then occur in this order:

| Position | Numeric destination |
|---|---:|
| 1 | 64A₃ |
| 2 | 32A₂ |
| 3 | 2²⁰A₁ |
| 4 | 2¹⁹A₁ |
| 5 | 2²⁰A₁ |
| 6 | 2¹⁹A₁ |

There is no intervening indirect call among these three reads and six stores. Nevertheless, the three read events are distinct. Treating their results as equal requires an explicit stability assumption about the environment and storage; equality is not established by the body.

### Early shared clearing and call-mediated setup

Clear state is assigned zero after these six stores. Four indirect calls follow, then another zero assignment. Eight further calls follow, then another zero assignment.

These call groups pass zero values, retained scalar results, shifted results, and subsequently both halves of represented 64-bit results. No visible comparison treats a returned value as success or failure.

The following derived-address region contains further calls and 16-bit stores. Clear state is assigned zero again after that region, and once more after the later block of twelve address-zero stores.

These assignments are observable writes, not assertions that Clear state remains zero across unknown calls.

### Derived 16-bit updates and explicit address-zero stores

The derived-address region repeatedly constructs bases from high halves of wide call results shifted left by 16. Its direct stores include ordered groups at:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- The base multiplied by 256.
- That multiplied base plus an independently returned offset.

Stores may repeat at twice the same base before a store through the base itself. Narrowed values are also retained across intervening calls for later stores.

Under the conditional 32-bit model, a base formed by shifting left by 16 has zero low 16 bits. Narrowing that base after a further left shift by eight or ten therefore gives zero. This constrains the stored value, not necessarily the destination. Another retained expression masks a value to 30 bits, shifts right by 20, then left by 15 before narrowing; it must not be replaced indiscriminately with zero.

The region ends with writes through another masked-and-shifted base, repeated writes through a retained base and twice that base, and repeated zero stores at addresses scaled by 2²³ and 2²².

Later, zero-valued working quantities pass through several call groups. The function then performs **twelve separate 16-bit zero stores whose represented destinations all evaluate to numeric address zero** under the conditional model. No null check guards them.

Further call-produced pointers and secondary result state supply paired zero stores at twice a pointer and at the pointer itself. Several pairs repeat. No allocation extent or ownership guarantee is established for those addresses.

After the final pair in this stage, Transfer state receives an expression that evaluates to zero from the explicitly zero-valued working quantity.

### Byte-selected transfers and word records

A long middle region interleaves indirect calls with explicit unsigned-byte selector loads. For these accesses, the selector’s numeric value plus 17 is the destination of an 8-bit store. Such destinations lie between numeric addresses 17 and 272.

Selector-source addresses vary. They include numeric address one, scaled dependency results plus one, and transformed retained selectors plus one. The destination is not an offset into an independently supplied buffer.

Stored bytes include zero, low bytes of shifted results, low bytes of loaded words, and narrowed values obtained by unsigned right shifts of retained words. Selector loads occur again after intervening call groups. A later write may therefore target a different address even where the selector-source address is unchanged.

The same region writes 32-bit quantities at calculated addresses with an added offset of 20. Scale factors include four, eight, sixteen, and larger powers of two. Values include zero, retained selectors, shifted dependency results, address-like scalars, and freshly loaded words. Repeated offsets do not establish a common object type.

Two locations receive paired direct byte writes at offsets 17 and 1, **in that order**. One pair uses the low byte of a retained value scaled by 1,024, which is zero under the conditional model; another uses a narrowed shifted result.

### Transfer-state reads are distinct snapshots

The body establishes three separate reads of Transfer state after its initial zero-valued assignment:

1. **Earlier shifted-value transfer.** After a word store derived from a wide result, Transfer state is freshly read. Two calls followed by a five-call group intervene before that retained snapshot, shifted left by five, is stored as 32 bits at four times a dependency result plus 20.

2. **Read after a later explicit clear.** Much later, Transfer state is assigned zero again. Five calls follow, then a 32-bit zero store at four times their final result plus 20. Transfer state is then freshly read. Five more calls precede a byte transfer of that snapshot’s low byte through a fresh Shared selector read. Further calls precede a transfer of the same retained snapshot shifted right by 22, narrowed to eight bits.

3. **Read for a scaled destination.** After that second byte transfer, five calls occur. A word is loaded using the retained Shared selector scaled by 64, and that word is stored at four times itself plus 20. Transfer state is then freshly read again and scaled by 2²⁵. Five calls intervene before the retained destination plus 20 receives the previously loaded word as 32 bits.

The second and third snapshots need not agree. Nor does the explicit zero assignment establish the second snapshot’s value: unknown calls intervene before the read.

### Independent Shared selector reads

Three source-visible Shared selector reads occur at distinct stages:

- In the late part of the long middle transfer region, after five calls, a fresh read supplies a destination offset by 17 for a zero-byte store. Later transformed selectors in that region derive from retained values and explicit byte loads, not repeated reads of Shared selector.
- After Transfer state’s later clear and fresh snapshot, and after the subsequent five calls, Shared selector is freshly read for the low-byte transfer described above.
- After further intervening call groups, Shared selector is freshly read again for the right-shift-by-22 transfer. This last snapshot is retained for the subsequent word load at 64 times its value.

These reads are established events. Unknown callee side effects make their values unconstrained, not their occurrence or position unknown.

### Direct byte transition: 8, then 5

Before the later Transfer-state clear, the function retains a base equal to 128 times an earlier dependency result. After preceding selector-mediated transfers and calls:

- A 32-bit word is read directly at that retained base and shifted left by ten.
- The byte value **8** is written directly at the retained base plus 17.
- The 32-bit word at numeric address **68** is freshly read for a call receiving the shifted word, the address-68 value, and the shifted word again. Four further calls with no explicit arguments follow.
- The byte value **5** is written directly at the **same retained base plus 17**.
- Address 68 is freshly read again for a call receiving the preceding group’s final result shifted left by two and this new word value. Four further calls follow.

The base is retained; neither destination is selected through a byte load. The five calls separating the writes are observable boundaries. They may modify memory or cease returning, but they do not erase the represented ordered transition from 8 to 5.

### Further word reads and publication

Later accesses include word reads at offsets zero and four from derived bases, followed by calls receiving an address 12 bytes beyond a base. A separate byte store writes a narrowed derived address at that address plus 28.

Address 68 is read again later, after additional call groups, as the value of a 32-bit store at eight times a dependency result plus 20. Following five further calls, a separate word read occurs at **68 plus a retained masked-and-shifted result**, and supplies another 32-bit store at four times a new result plus 20. The latter address can equal 68 when its added offset is zero, but it remains a separate read event.

Near the end, an unsigned 32-bit result shifted right by 18 is written to Published state and retained. The published value is between zero and 16,383. A subsequent call receives that retained value shifted right by 19, necessarily zero.

A later, independently obtained result is also shifted right by 18. It is passed to dependencies but is not visibly published to the same shared location. Its later right shift by 19 is likewise zero.

### Terminal repeating behavior

Before loop entry, the function obtains a result, shifts it left by two, loads an unsigned byte from numeric address one, and stores the shifted result’s low byte at the selector plus 17. The shifted result is retained as both initial call state and the initial extraction source.

Each iteration has:

- Five indirect calls, the first receiving the current shifted result and the retained selector shifted left by 18.
- A fresh unsigned-byte read at numeric address one.
- A byte store at the freshly read selector plus 17.
- Five more indirect calls, the first receiving the preceding group’s final result shifted left by two.
- A new shifted result for the next iteration.

The first iteration’s byte store uses the initial extraction source shifted right by 22 and narrowed. At iteration end, the extraction source becomes zero. Subsequent iterations therefore write zero at that point, while continuing to reload the selector and update the separately retained call state.

There is no visible exit condition, iteration limit, or cancellation check.

## Side effects

The function is non-transactional. Its direct effects include ordered reads and writes of different widths, repeated writes, shared-state clearing and publication, and indefinite indirect-call activity.

Earlier effects are not visibly rolled back when a later operation faults or a dependency does not return. Aliasing can make even apparently redundant stores significant. Accesses may also denote memory-mapped devices.

No explicit allocation or release operation is identified. Dependencies may nevertheless allocate, release, retain pointers, or invalidate storage. Neither ownership nor lifetime preservation across calls is guaranteed.

Reentrancy, thread safety, atomicity, synchronization, barriers, interrupt exclusion, and physical ordering are **documented_only**.

## Dependencies

| Opaque ID | Established interaction | Unresolved contract |
|---|---|---|
| **F-D01** | Entry-state-relative indirect call receiving values derived from P and incoming machine state. | Identity, complete calling convention, return behavior, side effects. |
| **F-D02** | Documentation label for subsequent unresolved indirect-call sites receiving scalars, zeros, shifted values, addresses, and halves of wide results. | Individual identities, result semantics, preservation, ownership, failures, termination. |

F-D02 denotes a set of unresolved sites, not a claim that they share one target. Calls showing no explicit arguments are not established as pure or independent of machine state.

No dependency is assumed to preserve globals or memory, preserve lifetimes, return normally, or use only a conventional single-result interface.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Initial trace:** With returning calls and supported accesses, V is first stored as 16 bits at 2P, followed by the shifted incoming quantity at P. All 18 initial stores remain observable.

2. **Changing Address state:** If its three ordered reads produce 1, 2, and 3, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing the first read for every destination is incorrect.

3. **Explicit stability assumption:** If Address state is stable across all three reads, their values may be equal. This permits equal arithmetic results, not omission of read events where reads themselves are observable.

4. **Transfer-state mutation:** If the earlier fresh snapshot is 1, its left-shift-by-five transfer stores 32. A later explicit clear does not determine a later snapshot taken after calls.

5. **Fresh scaled destination:** If the final Transfer-state read yields 2, its retained scaled destination plus 20 is 67,108,884 under the conditional model, regardless of the previous snapshot.

6. **Byte transition and word reloads:** If the address-68 reads surrounding the two call groups yield different words, the groups receive those respective words. The direct byte stores remain 8 then 5 at the retained base plus 17.

7. **Changed byte selector:** Explicit selector loads yielding 3 and 7 select addresses 20 and 24. Reusing the earlier selector changes behavior.

8. **Publication bound:** A result of 0xFFFFFFFF publishes 16,383 after shifting right by 18. The retained value shifted right by 19 is zero.

9. **Loop transition:** With returning calls, the first loop extraction uses the pre-loop retained value. Later extraction writes are zero, but selector reads and both five-call groups continue.

10. **Interrupted execution:** If a later access faults, no visible rollback restores earlier writes. Fault delivery remains environment-dependent.

## Uncertainties

The following remain **documented_only**:

- Application purpose and actual machine calling convention.
- Hidden entry-state requirements and secondary-result conventions.
- Dependency identities, lifetimes, ownership, failures, and termination.
- Complete shared-storage widths, signedness, and overlap relationships.
- Memory map, address-zero validity, alignment, byte order, and device semantics.
- Target behavior for signed shifts, overflow, and pointer conversion.
- Concurrent visibility and read stability.
- Runtime reachability of the entire represented sequence.
- Behavior of material reported as omitted or unreachable.

These unknowns do not weaken established read events, store widths, explicit constants, retained-versus-fresh dependencies, or represented ordering.

## Evidence

The evidence is the supplied static representation of F-0cfe87e7f9d0. It establishes the explicit interface, additional machine-state dependencies, ordered memory operations, three initial Address-state reads, distinct later shared-state snapshots, separate address-68 reads, direct 8-to-5 byte transition, unsigned shift bounds, and unconditional terminal loop.

Notices concerning omitted unreachable material and overlapping shared symbols limit completeness and storage interpretation; they do not establish omitted behavior.

No executable, dependency implementation, independent calling-convention description, memory-map specification, or runtime trace was available. No runtime tests have been performed.
