<!-- Trusted provenance: F-e1e1ebce7eec; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e1e1ebce7eec

## Purpose

F-e1e1ebce7eec performs an ordered sequence of indirect calls, computed-address reads, and 8-bit, 16-bit, and 32-bit writes. Its final phase repeats unconditionally; the supplied representation contains no normal return from that phase.

The observable contract is a state-access trace, not a bounded-buffer transformation. Addresses depend on input address bits, implicit entry state, global reads, dependency results, and values read through computed addresses. Repeated or overlapping accesses remain distinct.

[INFERENCE] Repeated clearing and paired writes could serve initialization or control-state purposes. No particular device, protocol, or higher-level service is established.

All behavior below is conditional on execution reaching the described operation, preceding dependencies returning, and the required accesses being executable. This document describes static evidence, not verified runtime behavior.

## Interface

### Explicit inputs

| Position | Represented width | Established role |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | No explicit use in the supplied body. |
| Third | 32-bit address, with a signed 16-bit pointed-to type | Direct halfword destination and numeric source for scaled addresses and payloads. |
| Fourth | 16 bits | Payload for early halfword stores. |

The absence of explicit uses of the first two positions does not establish their irrelevance to indirect callees under an unresolved machine calling convention.

### Implicit inputs

The body additionally consumes:

- An entry link-like value used to construct the first call target.
- An implicit 32-bit entry value passed after a left shift by four.
- An implicit signed 16-bit entry value used after a left shift by five.
- Global state and computed-address memory.
- Primary, paired, and secondary dependency-result state.

Origins and calling-convention interpretation of implicit inputs are **documented_only**.

For this contract, global storage receives neutral aliases:

| Alias | Established use |
|---|---|
| **Multiplier storage** | Three separate early word reads supplying scaled halfword addresses. |
| **Clear storage** | Explicitly assigned zero at several boundaries. |
| **Payload storage** | Cleared, independently reread, and used for retained payloads and an address calculation. |
| **Destination storage** | Separately read for direct byte destinations and a later retained word-read address. |
| **Shift-result storage** | Assigned an unsigned result shifted right by eighteen. |

These aliases distinguish access occurrences; they do not establish disjoint backing storage. The supplied warnings report overlapping global symbols. Exact declaration widths are unresolved where the representation does not establish them.

### Outputs, ownership, and preconditions

There is no explicit result value. Outputs are calls, memory effects, and continued execution.

No explicit allocation, release, ownership transfer, or resource-close operation is identifiable. Passing addresses to unknown dependencies establishes neither borrowing nor ownership transfer.

No validation is shown. A writable halfword at the third input address is insufficient: numeric multiples of that address, dependency-derived addresses, and low numeric addresses are also accessed. Null, bounds, alignment, overflow, and call-target checks are absent.

Invalid accesses or call targets have no represented error result or recovery path. Actual fault behavior is **documented_only**.

## Behavior

### Widths, addresses, and observable ordering

Byte and halfword stores retain the low eight and sixteen bits respectively. Word accesses operate on represented 32-bit quantities. Some 64-bit dependency results are separated into low and high 32-bit components.

Scaling an address means scaling its numeric representation, not advancing through objects of its pointed-to type. Offsets in this contract are byte offsets.

[INFERENCE] Under a 32-bit machine-bitvector interpretation, multiplication and left shifts discard bits above bit 31. Signed operations in the supplied representation do not independently establish portable overflow or signed-shift semantics. Arithmetic consequences requiring bitvector behavior are explicitly conditional below.

Access widths and order matter even when destinations alias or repeated writes have equal values. There is no established license to merge reads, eliminate repeated stores, cache memory across calls, or infer global stability.

Common layouts include a selector byte at a computed address plus 1, direct byte destinations at offsets 1, 0x11, and 0x1c, word destinations at offset 0x14, and adjacent words at offsets 0 and 4. An address twelve bytes beyond a computed base is sometimes passed onward. These patterns do not establish valid structures, object extents, or ownership.

### Opening calls and input-derived halfword stores

Four indirect calls precede the first explicit store. The first target depends on implicit entry state; its visible arguments include twice the third-input address and the implicit 32-bit entry value shifted left by four. Another opening call receives twice the third-input address in both visible argument positions. Two calls show no explicit arguments.

The first two stores write:

1. The fourth input as a halfword at twice the third-input address.
2. The narrowed implicit signed entry value shifted left by five at the third-input address.

An alternating sequence then targets 128 times and 64 times the third-input address. The destination scaled by 128 receives the fourth input four times, then zero four times. Each is followed by a store to the destination scaled by 64. That destination first receives the shifted implicit entry value, then receives the narrowed third-input address shifted left by seven on the remaining seven occasions.

These are sixteen ordered stores after the first pair, not merely two final memory values.

### Three-read global-derived clearing

The multiplier phase performs **three distinct reads before its first store**:

| Read occurrence | Retained relationship |
|---|---|
| First | Retained for the subsequent four large-scale destinations. |
| Second | Forms the destination scaled by 32. |
| Third | Forms the first store destination, scaled by 64. |

The halfword clearing order is:

- Zero at 64 times the **third** read.
- Zero at 32 times the **second** read.
- Zero at 1,048,576 times the **first** read.
- Zero at 524,288 times the first read.
- The same two first-read-derived destinations again, in that order.

No dependency call intervenes among these reads and stores, but the representation still contains three reads. Their equality is not a precondition or an established fact.

Clear storage is then assigned zero. Subsequent indirect-call sequences include all-zero argument tuples, values retained from preceding calls, shifted results, and separated 64-bit components. Clear storage is explicitly cleared again at later boundaries. A clear before a dependency does not establish the value after that dependency.

### Dependency-derived halfword phases

A substantial middle phase forms bases by shifting 32-bit result components left by sixteen. Its recurring destinations include:

- Twice the numeric base.
- The base plus its low 24 bits shifted right by fourteen.
- The base itself.
- 256 times the base.
- A dependency result added to 256 times the base.

The masked offset ranges from zero through 1023; this does not establish object validity.

The first such group writes zero at twice its base, zero at the masked-offset destination, a narrowed base shifted left by two at twice the base, and a narrowed base shifted left by eight at the base. Later groups reuse retained halfword payloads, perform paired zero stores, and place stores on both sides of dependency boundaries. Some groups write a result-relative destination before the destination at 256 times the base.

Under 32-bit bitvector arithmetic, these bases have zero low sixteen bits. Several narrowed shifted payloads are consequently zero. One retained halfword is instead formed by masking an unsigned base to thirty bits, shifting right by twenty, then left by fifteen; its low sixteen bits need not be zero.

The later halfword phase also extracts smaller address fragments, writes paired locations at a numeric address and twice that address, and repeatedly clears destinations scaled from extracted upper bits. Explicit returns and secondary result state both supply addresses.

One section establishes zero arithmetic inputs and then issues **twelve halfword stores at address zero**, each with zero payload under the literal arithmetic shown. There is no guard or alternate null-handling path.

After another clear-storage boundary, a returned address receives zero at twice that address and at the address itself. Further call-separated groups use secondary result addresses for repeated paired clears. Payload storage is then explicitly assigned zero.

### Byte routing and word updates

The byte-oriented portion repeatedly reads an unsigned selector byte and writes a narrowed payload at the selector’s numeric value plus 0x11. A directly byte-selected destination therefore lies from 0x11 through 0x110 inclusive.

Selectors come from computed locations, including addresses of the form a scaled base plus 1. Payloads include narrowed shifted results, narrowed words read from other computed locations, zero, and narrowed words shifted right by twenty-two.

Across intervening calls, selectors are read again. Even when the selector-source address is unchanged, a later store need not target the earlier destination. Some later selector reads instead use twice or four times a retained selector plus 1.

Word stores interspersed with this routing use destinations with offset 0x14 and scale factors including 4, 8, 16, and larger powers of two. Payloads include retained selectors, scaled results, shifted values, zero, and words read elsewhere. An intervening dependency may change memory before a later read.

A later record-like access reads a word at a computed base and a payload word four bytes later, routes that payload through a selector derived from the first word, and passes the address twelve bytes beyond the base to dependencies. This establishes access relationships, not a record ownership model.

### Direct paired byte stores

Two byte-store pairs are distinct from selector-based routing.

For the first pair, a retained word read through an earlier dependency-derived address is multiplied by 1024. This **scaled word value** is stored through computed word destinations and retained. A word is read at the scaled value plus 0x14. That word, shifted right by twenty-two, selects another word-read address by adding 0x14. The word read there supplies the **first direct base**.

After intervening calls, two consecutive byte stores target the first direct base plus 0x11, then the first direct base plus 1. Both receive the same retained low byte of the scaled word value. No selector-byte read determines these two destinations.

A different retained payload is the low byte of eight times the dependency result associated with an earlier word destination. After an intervening call group, a **second direct base**, equal to 128 times another retained dependency result, receives that payload at offset 0x11 and then offset 1.

Thus each pair shares a payload internally; the two pairs do not have an established equal payload. Under 32-bit bitvector arithmetic, the first payload is zero because its source is a multiple of 1024.

Later, a dependency result multiplied by four supplies another direct address. The low byte of that computed address is stored at the address plus **0x1c**. This occurs before a selector read at the original result scaled by 0x800000 plus 1 and a selector-directed zero store. Following intervening calls, that selector-source address is read again for another zero store.

### Retained payload-storage read

After the paired direct byte stores and another derived word store, **Payload storage is read once and retained across calls**. Its retained value shifted left by five becomes the payload of a word store at four times a later dependency result plus 0x14.

That payload comes from the retained read, not from a fresh read at store time. The earlier explicit clear of Payload storage does not establish this retained value because dependencies intervene.

Other direct stores write byte literals 8 and, after a call group, 5 at offset 0x11 of the same retained full-width base. These destinations are not restricted to the byte-selector range.

A fixed word at numeric address 0x44 is read for calls and later storage. Reads through related computed addresses are separate events, not established aliases of one cached value.

### Distinct destination-storage and late payload-storage reads

Destination storage has three distinguishable read occurrences.

**First read: early destination selection.** Its converted value directly selects a zero-byte destination at that value plus 0x11. After intervening calls, the retained value also supplies a selector-source address at twice that value plus 1. The byte read there selects another zero-byte destination. The global read itself is not established as a byte-selector read.

Much later, Payload storage is explicitly cleared again. Five indirect calls follow; a word zero is then stored at four times the last result plus 0x14. **Payload storage is reread after those calls**, and this new value is retained.

After another call group, the **second Destination-storage read** supplies a direct destination at its value plus 0x11. The stored byte is the low byte of the retained post-clear Payload-storage read. The destination is not derived from the first Destination-storage read.

Further calls consume forms of the retained payload, including a left shift by two and an unsigned right shift by six. The **third Destination-storage read** then supplies a new direct destination at its value plus 0x11. Its payload is the low byte of the retained Payload-storage value shifted right by twenty-two.

After another call group, the retained **third** Destination-storage value—not a fourth global read—is multiplied by 64 to form a word-read address. The word obtained there is retained and also stored at four times its own numeric value plus 0x14.

Next, **Payload storage is independently read again**. This read is multiplied by 0x2000000 to form a retained destination base. After intervening calls, the retained word obtained through the Destination-storage-derived address is stored at that base plus 0x14.

The shifted payload read, the post-clear payload read, and this independent address-forming read are distinct. Neither earlier clears nor earlier reads determine later values.

### Shifted global assignment and final repeating phase

A 32-bit unsigned dependency result shifted right by eighteen is assigned to Shift-result storage. Its assigned numeric value lies from zero through 16,383. Later arguments shift an already eighteen-bit-right-shifted unsigned value right by nineteen again; those arguments are zero under represented 32-bit unsigned arithmetic.

Before loop entry, the function establishes a zero selector-source index, obtains a result shifted left by two, reads the byte at address 1, and stores the low byte of the shifted result at the selected destination plus 0x11.

Each unconditional loop iteration has two groups of five indirect calls, separated by a byte read and store:

- The first group begins with the current shifted result and the retained selector shifted left by eighteen.
- The byte at address 1 is reread. Its new value selects the destination plus 0x11.
- The payload is the low byte of a retained unsigned word shifted right by twenty-two.
- The second group begins with the first group’s last result shifted left by two. Its last result, shifted left by two, supplies the next iteration’s current value.

For the first iteration, the retained payload word is the shifted result established before loop entry. At iteration end it is explicitly set to zero. Subsequent loop payload stores therefore carry zero. Their destinations still depend on fresh selector reads.

No condition, cancellation check, or normal return ends the loop.

## Side effects

Direct effects include computed-address memory reads and writes, repeated global clears, one shifted global assignment, and indirect calls. Low-address accesses and overlapping destinations are possible.

Unknown dependencies may modify globals or reachable memory, retain addresses, release resources, fail, or not return. None of these behaviors is established or excluded by their visible call syntax.

No locking, atomic protocol, rollback, or recovery is shown. Reentrancy and concurrency guarantees are **documented_only**. A fault or interruption may leave the completed prefix of writes observable.

## Dependencies

The supplied identity map establishes only **F-e1e1ebce7eec**. No opaque IDs or contracts are supplied for its indirect callees; their identities remain **documented_only** rather than receiving invented identifiers.

Visible calls have zero through four explicit arguments and represented 32-bit, 64-bit, or secondary results. A call without displayed arguments may still consume machine-state inputs.

Similar target-construction patterns do not prove shared identity or behavior. No dependency is assumed to preserve globals, preserve pointed-to memory, or have any particular ownership contract.

## Acceptance examples

These are conditional criteria, not executed tests.

1. **Opening trace.** If the four opening calls return, the first halfword store writes the fourth input at twice the third-input address; the next writes the narrowed shifted implicit entry value at the original address.

2. **Three multiplier reads.** If the three reads yield 1, 2, and 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

3. **Repeated writes.** An observer of the early destination scaled by 128 sees four fourth-input writes followed by four zero writes, with the alternating stores preserved.

4. **Selector width.** A selector byte of 255 selects destination 0x110, not a pointer assembled from adjacent bytes.

5. **Selector reread.** Separate reads yielding 3 and 7 select 0x14 and 0x18. A dependency-induced change must not be hidden by caching.

6. **Direct pairs.** If the first direct base is 0x2000 and its retained byte is zero, the ordered destinations are 0x2011 then 0x2001. For a second base of 0x3000 and retained byte 0xA8, they are 0x3011 then 0x3001, both receiving 0xA8.

7. **Address-derived byte.** If the later result multiplied by four is 0x12AC, the direct offset-0x1c store writes 0xAC at 0x12C8.

8. **Independent late global reads.** If the second and third Destination-storage reads yield 0x2000 and 0x3000, their byte stores target 0x2011 and 0x3011. The later retained-value word read uses 0xC0000, even if the global subsequently changes.

9. **Retained versus fresh payload.** A retained Payload-storage read of 3 supplies shifted word payload 96 despite a later global change. A subsequent independent read of 1 supplies address base 0x2000000, not the earlier read’s scaled base.

10. **Loop transition.** If the pre-loop shifted result is 0x004000AC, its initial byte store carries 0xAC and the first loop payload store carries 1. Later loop payload stores carry zero.

11. **Completion and faults.** Returning dependencies and successful accesses imply indefinite loop repetition, not success return. An environment rejecting address-zero halfword writes has no represented validation or recovery outcome.

## Uncertainties

The following remain **documented_only**:

- Function-boundary accuracy and actual calling convention.
- Origins of implicit entry and secondary-result state.
- Indirect dependency identities, effects, and ownership contracts.
- Architectural overflow, signed shifts, alignment, address interpretation, and byte order.
- Global declaration widths, signedness conversions, and overlap relationships not established by the shown accesses.
- Whether destinations are ordinary memory, mapped control storage, or invalid addresses.
- Effects of omitted unreachable regions on completeness.

[INFERENCE] Implicit entry state, extensive computed calls, low-address accesses, and overlapping-symbol warnings limit confidence in interpreting this as an ordinary source-level function. They do not justify replacing its visible behavior with a guessed higher-level operation.

## Evidence

Established evidence is limited to the supplied static representation: apparent inputs, explicit arithmetic, access widths, separate global-read occurrences, retained-value relationships, ordered calls and stores, and the unconditional final loop.

Accompanying warnings report removed unreachable regions and overlapping global symbols. They are evidence limitations, not runtime observations.

No runtime tests have been performed. No dependency implementations, executable trace, or independent architecture evidence was supplied. Acceptance examples describe conditional observations only.
