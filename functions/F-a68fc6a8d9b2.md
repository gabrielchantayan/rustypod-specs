<!-- Trusted provenance: F-a68fc6a8d9b2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a68fc6a8d9b2

## Purpose

F-a68fc6a8d9b2 performs an ordered, environment-dependent sequence of indirect calls, memory mutations, and global accesses, followed by an unconditional loop. No normal return is represented.

An application-level purpose is not established. Repeated clears and field-like updates suggest setup activity, but that is **inferred intent**, not a reset, initialization, or device-control guarantee.

This contract describes the supplied static representation. It does not establish that the apparent function boundary, calling convention, or reconstructed control flow matches executable behavior.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque quantity | No explicit use in the body. |
| Second argument | 32-bit opaque quantity | No explicit use in the body. |
| Third argument | Address of a signed 16-bit quantity, represented through 32-bit address arithmetic | Used as a numeric address, repeatedly scaled; also receives a direct 16-bit store. |
| Fourth argument | 16-bit opaque bit pattern | Supplies several opening 16-bit stores. |

The absence of explicit uses of the first two arguments does not prove machine-level irrelevance. Unresolved dependencies might observe retained incoming state under an unknown calling convention.

The following are specification labels, not implementation identifiers:

- **P:** the numeric address supplied by the third argument.
- **V:** the fourth argument’s 16-bit bit pattern.
- **Address-generating global:** the global read three times before the first global-derived clearing store.
- **Clear-only global:** the reset-labeled location explicitly cleared five times.
- **State global:** a different location written with zero twice and read at three later points.
- **Address-like global:** the location independently read three times to obtain byte-write destinations.
- **Shift-result global:** the location receiving one later right-shifted call result.

These labels distinguish represented access sites. They do not establish disjoint storage.

### Implicit inputs

The opening calls explicitly consume:

- An incoming 32-bit quantity shifted left by four, passed to the first call.
- An incoming control-flow-related value used to construct that call’s target.

A separate incoming **signed 16-bit quantity** supplies opening direct stores after a left shift by five and narrowing to 16 bits. It is **not an explicitly represented argument to the opening calls**. Whether those calls additionally observe its retained machine state is unknown.

Later inputs include global reads, memory reads, ordinary call results, paired 32-bit result components, and secondary result channels whose interfaces are unresolved.

### Outputs, preconditions, and ownership

There is no explicit return value or normal return path.

All reached memory accesses require suitable mappings and permissions at their represented widths. All reached indirect targets require executable destinations and compatible calling conventions. A writable object at P alone is insufficient: accessed addresses include 2P, 64P, 128P, low absolute addresses, and addresses derived from globals and call results.

No allocation, release, ownership transfer, borrowing duration, or retention policy is established. Passing an address to an unresolved dependency does not establish what that dependency does with it.

No explicit validation, error status, exception handling, or recovery path is represented.

## Behavior

### Widths, arithmetic, and layout

The representation contains 8-, 16-, and 32-bit memory accesses, 32-bit address calculations, and 64-bit containers used to expose paired 32-bit call results.

Narrowing retains the low-order 8 or 16 bits. A 32-bit source read followed by a byte store remains a **32-bit read**; it is not equivalent to reading only one byte.

Unsigned right shifts are logical. Upper-half extraction from a 64-bit result identifies a numeric 32-bit component, not an in-memory byte order.

Signed multiplication and signed left shifts occur throughout address formation. Portable overflow behavior, negative-operand shifts, and the underlying machine interpretation are not established. Arithmetic examples below require representable calculations or an independently established target arithmetic model. Wraparound is not an unconditional guarantee.

Offsets such as +1, +4, +12, +0x11, +0x14, and +0x1C are represented address displacements. They do not establish a common structure type. Endianness, alignment requirements, atomicity, and memory-mapped device semantics are **documented_only**.

### Opening calls and direct stores

Four indirect calls precede the first explicit memory store:

- F-unresolved-001 receives 2P and the incoming 32-bit quantity shifted left by four.
- F-unresolved-002 has no explicit arguments.
- F-unresolved-003 receives 2P and the retained doubled-address quantity.
- F-unresolved-004 has no explicit arguments.

Subject to those calls returning, the opening 16-bit stores occur in this order:

| Store positions | Destination and value |
|---|---|
| 1 | 2P receives V. |
| 2 | P receives the low 16 bits of the incoming signed 16-bit quantity shifted left by five. |
| 3 | 128P receives V. |
| 4 | 64P receives the same narrowed incoming-state value. |
| 5–10 | Three pairs: 128P receives V, then 64P receives the low 16 bits of P shifted left by seven. |
| 11–18 | Four pairs: 128P receives zero, then 64P receives that same narrowed shifted-P value. |

The scaled destinations are numeric addresses, not element offsets from P. No represented null check, bounds check, or conditional selection guards these writes.

Repeated stores remain separate access events. If destinations alias, ordinary final contents follow store order; earlier observable writes are not erased from the access history.

### Three global observations before clearing

After the opening stores, the address-generating global is read **three times before any of the following six stores**:

1. The first observation is retained for the final four destinations.
2. The second observation supplies the destination scaled by 32.
3. The third observation supplies the first destination, scaled by 64.

Writing “first observation” as G₁, “second” as G₂, and “third” as G₃, the six 16-bit zero stores are:

| Order | Destination |
|---|---|
| 1 | 64G₃ |
| 2 | 32G₂ |
| 3 | 1,048,576G₁ |
| 4 | 524,288G₁ |
| 5 | 1,048,576G₁ |
| 6 | 524,288G₁ |

No intervening call is represented between these three reads, but stability or equality of the observations is not established. Conversely, the final four destinations use the retained first observation rather than rereading the global.

### Five clear-only-global writes

The five explicit clears are distinct events:

| Clear | Position and intervening behavior |
|---|---|
| 1 | Immediately after the six global-derived halfword stores. |
| 2 | After four indirect calls following clear 1. The first receives four zeros; another receives two retained zero values. |
| 3 | After eight further indirect calls. This chain begins with zero arguments and forwards returned quantities, including one shifted left by eight. |
| 4 | After the long result-derived halfword phases and their final small-address and scaled-address stores. |
| 5 | After the subsequent zero-argument call groups and twelve explicit halfword stores at address zero. |

These are writes of zero to a location, not established reset operations. Unknown calls, aliasing stores, or external activity may change the location between clears.

### Result-derived halfword phases

Following clear 3, indirect-call chains forward lower and upper result components and shifted versions of them. No result is visibly checked for success, nullness, or address validity.

Several phases obtain a base by shifting an upper 32-bit result component left by 16. Their mutations include:

- Halfword stores at twice the base.
- Halfword stores at the base itself.
- Halfword stores at the base plus a displacement formed by masking the base to 24 bits and logically shifting right by 14.
- Halfword stores at 256 times the base.
- Halfword stores at that scaled base plus a call-returned displacement.

The first such base receives, in order, zero at twice the base, zero at the masked-displacement destination, a narrowed base-shift value at twice the base, and another narrowed shifted-base value at the base. A later phase similarly writes twice its new base twice, with a masked-displacement store between them.

Four subsequent displacement-producing phases each perform two halfword stores before the calls that supply a displacement, then a displaced scaled-base store, then a scaled-base store. Moving the earlier stores across those calls is not equivalent: the dependencies may observe or modify the affected memory.

One displaced-store value is formed by masking to 30 bits, shifting right by 20, shifting left by 15, and narrowing to 16 bits. Only original bit 20 survives, as destination bit 15.

Under a 32-bit bit-vector interpretation, a base formed by a left shift of 16 has zero low 16 bits. Narrowing that base, or the base after a further left shift by eight or ten, therefore yields zero. This conditional arithmetic simplification does not eliminate the calls or their effects.

The final halfword phase also derives a smaller address from a masked base shifted right by eight, writes at that address and its double, writes repeatedly at the larger base and its double, and performs four zero stores at destinations scaled from the larger base’s upper 16 bits. Clear 4 follows.

### Literal-zero and secondary-result destinations

After clear 4, retained quantities are explicitly fixed to zero while further indirect calls execute. Twelve subsequent halfword stores all have destination expressions evaluating to address zero and all store zero.

These stores are not guarded. An environment rejecting address-zero writes may stop at the first one. An environment permitting them may expose all twelve write events. Clear 5 follows only if execution progresses through them.

Another call chain then supplies an address receiving zero at its double and at itself.

Four further groups consume secondary result-channel addresses. The first three groups each make four zero-valued halfword stores, alternating the doubled address and the address itself. The fourth makes two. The existence of these represented consumers does not establish valid callee signatures or valid returned addresses.

### Central byte-selected and word-field mutations

The central region alternates indirect calls with direct memory updates.

A recurring pattern reads an **unsigned byte selector**, uses its numeric value as an address, and writes a byte at selector +0x11. Such destinations range from 0x11 through 0x110 inclusive. The selector is not a pointer-sized field.

Other source values are full 32-bit reads whose low bytes are stored through those destinations. Some later stores select bits 22–29 instead. A field obtained by masking to 30 bits and shifting right by 20 contains up to ten bits before byte narrowing.

Selectors are frequently reread after calls. A retained selector and a later read are distinct inputs. Dependencies may modify either selector storage or destination storage.

Repeated record-like accesses include:

| Displacement | Represented use |
|---|---|
| +1 | Byte selector reads and some direct byte writes. |
| +4 | 32-bit source reads, sometimes narrowed to a byte. |
| +12 | Interior addresses passed to dependencies. |
| +0x11 | Selected or directly addressed byte stores. |
| +0x14 | 32-bit reads and writes. |
| +0x1C | A later byte store. |

Some bases advance by eight, but others are replaced by call results, upper result components, selectors, or masked fields. A uniform table traversal is not established.

### State-global and address-like-global chronology

The following observations are separate and ordered, not a shared snapshot:

1. **Initial state-global clear.** After the secondary-result halfword groups, the state global receives zero. Call chains then begin the central word-field and selector updates.
2. **First address-like-global read.** Late in the central selector region, its observed value supplies a direct byte-zero destination at that value +0x11. Calls and further selector operations follow.
3. **First state-global read.** During later word-field processing, a 32-bit store occurs at a result-derived address scaled by four, plus 0x14. The state global is then read and retained. After intervening calls, a later 32-bit store receives that retained value shifted left by five.
4. **Second state-global clear.** After additional word-field, selector, and record-like processing, the state global receives zero again.
5. **Second state-global read.** Calls follow that clear; then a call-derived 32-bit field at a scaled address +0x14 is cleared. Only then is the state global reread. It cannot be replaced by the earlier explicit zero.
6. **Second address-like-global read.** Further calls produce a paired result. A fresh address-like-global observation supplies a byte destination at +0x11, receiving the low byte of the retained second state-global observation.
7. **Third address-like-global read.** After additional calls, this global is read again. Its value supplies a byte destination at +0x11, receiving bits 22–29 of that same retained state observation. This third address-like value is retained for later use.
8. **Third state-global read.** Following more calls, a 32-bit quantity is read at 64 times the retained third address-like value. That quantity is stored at four times itself +0x14. The state global is then read again, and its observed value, multiplied by 33,554,432, supplies the base for a later 32-bit destination at +0x14. Calls occur before that later store.

The three address-like reads and three state reads may yield different values. Exact global storage widths and overlap are unresolved; their uses here participate in represented 32-bit calculations.

### Byte states and separate observations at 0x44

During the later record-like processing, a retained address receives explicit byte states at displacement +0x11:

- A byte value of **8** is stored.
- A separate 32-bit read at absolute address **0x44** supplies an argument to the following indirect call.
- Further calls execute.
- A byte value of **5** is stored at the same retained address +0x11.
- Another 32-bit read at absolute address **0x44** supplies an argument to the next call.
- Additional calls and memory mutations follow.

Neither read is an established retained copy of the other.

Much later, after the state-global chronology above and further selector processing, a **third** 32-bit read at absolute address 0x44 supplies a 32-bit store at eight times a call-returned quantity +0x14.

After more calls, another 32-bit source read occurs at a masked-field-derived address +0x44 and supplies a different 32-bit store. This is a computed-address read, not necessarily a fourth access to absolute 0x44. It coincides with that absolute address only if the computed displacement is zero.

### Shift-result update and terminal loop

Two later call results are independently treated as unsigned 32-bit values and logically shifted right by 18. The first shifted result is written to the shift-result global. The second is used later without a corresponding explicit write to that global.

Each shifted result is at most 0x3FFF. A subsequent logical right shift by 19 therefore yields zero. Dependencies remain observable despite that arithmetic fact.

Before the terminal loop, an unsigned byte is read from address 1. Its numeric value +0x11 receives the low byte of a call-derived quantity.

Each loop iteration executes one indirect-call chain, rereads address 1, performs a selector-directed byte store, executes another call chain, and obtains a new result-derived quantity for the next iteration. The first chain uses retained state and a selector-derived argument shifted left by 18.

The first iteration’s selected byte comes from bits 22–29 of the retained pre-loop 32-bit quantity. At the end of that iteration, the source for this selection is explicitly set to zero; subsequent iterations therefore store zero through their freshly read selectors.

There is no represented exit condition. Continued normal completion of calls and accesses implies continued looping, not return.

## Side effects

Direct effects include byte, halfword, and word memory accesses; five clear-only-global writes; two state-global clears; later global observations; one shift-result-global update; and repeated low-address accesses.

Indirect effects are unknown. Dependencies may modify globals, selectors, addressed records, previously written memory, or external state. No preservation, synchronization, allocation, or release guarantee is available.

No transaction or rollback is represented. A fault, exception, interruption, or nonreturning dependency may leave a completed prefix of the mutations. No explicit error reporting, timeout, cancellation, or retry policy is established.

## Dependencies

Only F-a68fc6a8d9b2 has a resolved opaque identity.

Unresolved call occurrences are designated **F-unresolved-001**, **F-unresolved-002**, and onward in static encounter order, counting the represented loop body once. These are occurrence IDs, not assertions of distinct targets.

The dependencies include targets derived from incoming control-flow state and targets constructed from fixed quantities and offsets. Represented results include 32-bit values, paired 32-bit components, and secondary result channels.

Exact signatures, target equivalence, calling conventions, ownership behavior, failure conventions, and side effects are **documented_only**. No dependency is established as an allocator, releaser, hardware service, or recursive invocation.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Independent clearing observations.** If the three address-generating-global reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Replacing all three observations with one snapshot fails this access contract.

2. **Store-consumed implicit input.** If the incoming signed 16-bit value is 0x0123 and the initial calls return, its opening halfword stores receive 0x2460. This does not establish that 0x0123 was passed to those calls.

3. **Observable repetition.** If repeated destinations are device-mapped, keeping only their final values is insufficient. All represented write events remain significant.

4. **Global changed after clear.** If a dependency changes the state global after its second clear but before its second read, later operations use the reread value. Substituting zero is not justified.

5. **Three address-like observations.** If the second and third address-like reads yield 3 and 9, their corresponding byte stores target 0x14 and 0x1A. Later base formation uses the retained third observation, not the second.

6. **Independent absolute reads.** If the observations at 0x44 after byte states 8 and 5 differ, the associated calls receive different values. The later store-supplying read is independent again.

7. **Read width preserved.** A represented 32-bit read yielding 0x123456AB supplies byte value 0xAB when narrowed. A byte-only source read is not an equivalent access.

8. **Address-zero rejection.** If the literal-zero phase is reached and zero is unwritable, a fault at its first store is compatible. A clean error return is not established.

9. **Terminal progression.** If execution reaches and continues through the loop, its first selected-byte store uses the retained pre-loop field; later ones use zero, while rereading address 1 each time.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and implicit-input capture.
- Accuracy and completeness of reconstructed control flow.
- Signed-overflow, signed-shift, and address-conversion semantics.
- Global declarations, access widths, overlap, and asynchronous changes.
- Memory mappings, endianness, alignment, atomicity, and device behavior.
- Secondary result-channel validity and dependency effects.
- Ownership and lifetime of every passed or returned address.
- Stable object layouts and real reachability of later phases.

Warnings about omitted unreachable regions and overlapping globals limit confidence in a complete machine-level interpretation. They do not establish missing behavior.

## Evidence

Established claims come from represented accesses, widths, arithmetic, call ordering, global observations, explicit stores, and the unconditional terminal loop.

Setup activity is inferred intent only. Callee behavior, memory-map semantics, and executable safety are not established.

No implementation access, independent calling-convention evidence, dependency implementations, or runtime observations were available. **No runtime tests have been performed.**
