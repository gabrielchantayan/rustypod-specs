<!-- Trusted provenance: F-c7ef2ecaf123; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c7ef2ecaf123

## Purpose

F-c7ef2ecaf123 performs computed-address memory updates interleaved with unresolved indirect calls. Its visible execution consists of an initialization sequence, conditional updates, an overflow-controlled loop, and an unconditional repeating body. No normal return is represented.

An application-level purpose is not established. Scaled addresses, recurring offsets, and captured words do not establish allocation, serialization, device initialization, collection traversal, or destruction.

This contract distinguishes three kinds of claim:

- **Established static evidence:** explicit accesses, call ordering, branches, and state transitions in the supplied representation.
- **Conditional arithmetic conclusions:** exact consequences under the 32-bit interpretation defined below.
- **documented_only unknowns:** interfaces, execution rules, or meanings not recoverable from the supplied material.

Every described operation is conditional on execution reaching it. An invalid access or a dependency that does not return can prevent subsequent operations.

## Interface

### Explicit arguments

The represented interface has three four-byte argument positions:

| Position | Contract name | Visible use |
|---|---|---|
| First | A | Stored as a word; used in address arithmetic and shifted call arguments. |
| Second | B | No explicit use appears. |
| Third | C | Shifted left by two for an early call argument and a later word store. |

A and C are represented as signed 32-bit integers. B is an uninterpreted 32-bit value. No valid range, nullability rule, object type, or handle interpretation is established.

The lack of an explicit use of B does not establish that unresolved dependencies cannot observe incoming machine state associated with it.

### Additional entry state

Execution also depends on:

- An incoming link-like value used to form the first indirect target.
- An incoming register-derived base used for an early selector-byte read.
- An overflow-condition value controlling the first loop.
- A global word captured after that loop.
- A secondary call-result component later forwarded to another call.
- The contents of addressed memory and the behavior of every reached dependency.

A, B, and C alone therefore do not determine the execution trace.

### Result, failure, and preconditions

No result value is represented. The final body repeats unconditionally, so no normal completion, success status, or error return is established.

The visible operations do not validate addresses or call targets. For any execution prefix to complete, its accessed memory and indirect targets must support the represented operations. Whether failure causes a trap, exception, external transfer, or other effect is **documented_only**.

### Width and arithmetic interpretation

The representation distinguishes unsigned eight-bit selector reads, eight-bit stores, 32-bit word accesses, and dependency results used either as 32-bit words or as two halves of a 64-bit result.

For the conditional arithmetic conclusions in this contract:

- Addition, multiplication, and left shifts retain the low 32 bits.
- A right shift explicitly applied to an unsigned word is logical.
- Byte stores retain only the low eight bits.
- A split 64-bit result supplies its low 32 bits and high 32 bits separately.

This interpretation does not establish that overflowing signed expressions have defined source-level behavior. Pointer width, instruction-level arithmetic, byte order, alignment requirements, and fault handling remain unresolved.

## Behavior

### Access forms and layout limits

A **selector-based byte write** first reads an unsigned byte at a computed selector address, then writes one byte at the numeric address equal to that selector plus 0x11. The destination therefore ranges from 0x11 through 0x110. No additional object base is represented.

A **shift-indexed word read** uses an unsigned word shifted right by 22 bits, adds 0x14, and reads four bytes at that address. The resulting starting address ranges from 0x14 through 0x413. There is no multiplication by four after the shift.

Offsets 0x14, 0x24, and 0x74 describe access locations, not an established structure layout. Computed regions may overlap. All ordering requirements below apply even when accesses alias.

### Initial argument-dependent effects

The first visible effect is a word store of A at four times A plus 0x14.

The first indirect call follows that store. Its three explicit argument words are:

- A shifted left by 27.
- C shifted left by two.
- The word read at A plus 0x14, shifted left by one.

The argument read is not from four times A plus 0x14. The preceding store and the argument read must remain distinct. No relative evaluation order among the call’s argument expressions is independently established.

After further indirect calls, a returned word is captured. The function then stores C shifted left by two at the initial store’s destination and passes the captured result shifted left by two into another call sequence.

The intervening calls prevent treating the two stores as one final assignment: dependencies may observe or change the destination.

### Scaled-word update groups

Several subsequent call-result groups share a pattern, but they remain separate operations with calls between them:

- For one returned word, four times the word is stored at sixteen times the word plus 0x14. A following call receives shifted forms of that word and a freshly read word from four times the word plus 0x14, shifted left by one. After more calls, the original destination receives the original word shifted left by four.
- For a 64-bit result, the low half determines a destination at sixteen times that half plus 0x14. Four times the low half is stored there. A call receives the low half shifted left by seven twice, the low half shifted left by 29, and the high half shifted left by 12. After intervening calls, the original destination receives the low half shifted left by seven.
- A following group stores four times another returned word at sixteen times that word plus 0x14, then later replaces it with that original word shifted left by six. The intervening call includes a separate read from four times the original word plus 0x14.

No bounds, alignment, or validity checks are represented.

### Selector-based byte updates

The first selector-based write reads from the incoming register-derived base plus one. Its stored byte is the low byte of four times a returned word.

After calls, a fresh selector is read from four times that same returned word plus one. The selected destination receives the low byte of the returned word masked by 0x3FFFFFFF and shifted right by 20.

Further writes include:

- A zero byte selected by a read at a dependency result times 0x4000, plus one.
- A byte selected by a read at address one, carrying the low byte of an earlier selector masked by 0x7F and shifted left by three.
- Another fresh read at address one, followed by a selected zero store.
- Writes selected through an earlier selector scaled by 0x02000000.
- Writes carrying masked fields of retained words and values derived from fixed arithmetic.

The reads at address one follow from an explicitly zero-valued local address component. They must not be interpreted as implicitly relative to an omitted object.

Each represented selector read is fresh. In particular, a later zero store using the same selector-address expression does not reuse the earlier selector value. Calls and prior writes may have changed that memory.

### Conditional retained word and branch-dependent byte

Before the first relevant branch, the fixed value 0x441632C0 supplies two distinct shifted values under the conditional width model:

| Derivation | Result |
|---|---|
| Shift left by 12 | 0x632C0000 |
| Shift left by 16 | 0x32C00000 |

A dependency result shifted left by two is tested against zero.

- **Zero path:** the retained word remains 0x632C0000, and an unsigned byte-producing candidate remains zero.
- **Nonzero path:** the retained word becomes the shifted dependency result. The candidate is formed from the previous fixed-derived retained word: 0x632C0000 shifted left by ten is 0xB0000000.

After intervening calls, the candidate is logically shifted right by 22 and stored as a byte through a fresh selector. Consequently:

- The zero path stores 0x00.
- The nonzero path produces 0x2C0 before byte truncation and stores 0xC0.

The selector for this write is read at 0x2C000001 under the same arithmetic model. Its numeric value plus 0x11 determines the destination; the write is not directly to 0x2C000011.

The branch therefore affects both the retained word and the later byte value.

### Second conditional region and offset accesses

A later dependency result multiplied by four controls a separate region.

If the scaled result is zero, the region’s stores and calls are skipped, the retained word is unchanged, and a 64-bit carrier remains zero. Otherwise:

- The scaled result becomes the retained word.
- It is stored at sixteen times the unscaled result plus 0x14.
- Following calls, it is stored at four times another returned word plus 0x14.
- A dependency result becomes the 64-bit carrier.

Both carrier halves are passed onward, including two zero halves on the skipped path. The subsequent target expression differs according to which path was taken; the two paths must not be assumed to reach the same dependency.

The fixed-derived base for the next offset sequence is **0x2C000000**: shifting 0x441632C0 left by 16 gives 0x32C00000, and multiplying that by 16 gives 0x2C000000.

The represented order is:

1. Store a zero word at 0x2C000024.
2. Read a word at 0x2C000074.
3. Pass that captured word and a dependency result shifted left by 29 to a call.
4. After additional calls, store the retained word at the captured word plus 0x24.
5. Read a word at the captured word plus 0x74 and pass it onward.

The first stored value is zero because its successive shifts discard all remaining bits under the stated model. Its address is not 0x24. Likewise, the first read is not at 0x74.

The later accesses use the captured word as a base. They do not reread 0x2C000074 to obtain a replacement base. Link manipulation is possible intent, not an established ownership or data-structure contract.

### Further word updates and dependent reads

Additional result-driven stores include repeated writes to a retained destination, a store using a factor of 64, and distinct destinations using factors of sixteen and four. Equal stored values do not remove intervening calls or repeated writes.

A later read sequence captures a word at four times a dependency result plus 0x14. After calls and another word store, that captured word supplies a shift-indexed word read. The low byte of the newly read word is written through a fresh selector. Calls follow, and the newly read word shifted right by 22 becomes the first loop’s initial byte value.

### Overflow-controlled loop

The first loop executes at least once. Its body contains calls before its first selector read. Each iteration then performs three distinct selector-based writes, separated by calls:

- A write of the current loop value.
- A zero store using a fresh selector.
- Another zero store using another fresh selector.

A later dependency result is shifted left by two. Before the continuation condition is evaluated, the next iteration’s loop value is reset to zero.

Thus only the first iteration uses the value derived from the preceding word read; later iterations write zero at their first selected destination. Their addresses can still differ because selector reads remain fresh.

Continuation depends on the represented overflow condition. Its origin and evolution are not established, so no finite iteration count follows from the explicit arguments.

### Entry to the unconditional loop

If the first loop exits, its last shifted dependency result is stored at a destination formed from a captured selector times 0x1000, plus 0x14.

The global word is then captured once, before additional dependency calls. Those calls can change global memory, but no refresh of this captured local value is represented.

Another result shifted left by two supplies the first iteration’s initial word-store base and a carried call argument.

### Unconditional loop effects and boundary transition

Every iteration begins with a word store at a carried base plus 0x14, followed by a shift-indexed word read. Calls then produce a two-half result, and a fresh selector-based byte write stores the low byte of the newly read word shifted right by 22.

The remaining body interleaves calls with:

- A fresh selector-based zero store.
- Word stores using factors of 0x1000 and four.
- Selector-based writes carrying masked fields shifted right by 20.
- Further fresh selector-based zero stores.
- Additional scaled-word updates, including paired stores separated by calls.

Later, a returned word multiplied by 0x40000000 supplies a direct byte-clear base. Under the width model this base is one of 0, 0x40000000, 0x80000000, or 0xC0000000. The function clears the byte at that base plus 0x11, then the byte at that base plus one. After calls, it clears those same locations again in the same order. These four stores do not use selectors.

The tail contains another scaled-word store, a separate masked-index word read, an explicit zero word store, and two selector-based writes. The masked-index read uses a retained result masked by 0x3FFFFFFF, shifted right by 20, plus 0x14; its starting address is between 0x14 and 0x413.

The exact initial-read transition across iterations is established:

- **First iteration:** the global word captured before the loop supplies the shift-indexed address.
- **Every completed iteration:** the local word used for that initial address calculation is explicitly reset to zero.
- **Every later iteration:** the initial shift-indexed read therefore starts at address **0x14**.

There is no intervening dependency call between that reset and the next iteration’s initial read. There is, however, the next iteration’s initial word store before the read; it remains observable and can alias the read location.

The read at 0x14 is fresh on every later iteration. Dependencies during the preceding body may have changed its contents. Resetting the address carrier does not imply that the word read, or its downstream effects, becomes constant.

Other carried state does change: a late selector becomes the next initial word-store base, a returned word scaled by four becomes a carried call argument, and another saved result shifted left by two supplies the next initial stored word. There is no represented exit from this loop.

## Side effects

Direct side effects are byte stores, word stores, byte reads, word reads, and indirect calls in the represented order. The global word is explicitly read once after the first loop.

No atomicity, synchronization, rollback, diagnostics, ownership transfer, allocation, or deallocation is established. A stored word is not necessarily a pointer, and passing a word does not establish acquisition or release of a resource.

Unresolved dependencies may modify globals and addressed memory. They must not be assumed to preserve either. Repeated stores and fresh reads remain separate observable operations, even when their addresses or values coincide.

## Dependencies

The supplied identity map establishes only F-c7ef2ecaf123. No callee has an established opaque function ID; dependency identities and interfaces remain **documented_only** rather than receiving fabricated IDs.

Visible call characteristics include:

- A first target derived from incoming link-like state.
- Numerous targets derived from fixed address arithmetic.
- Multiple target adjustments, not one uniform dispatch rule.
- Zero through four represented explicit argument words.
- Results consumed as words, split 64-bit values, or a secondary result component.

No-explicit-argument calls do not establish that callees observe no incoming state. Apparent result widths do not independently establish complete calling conventions.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Distinct initial addresses.** With A equal to one, the first store writes one at 0x18. The first call’s third argument instead reads at 0x15 and shifts that word left by one.

2. **Coincident initial addresses.** With A equal to zero and valid memory, the initial store writes zero at 0x14 before the argument read at 0x14. With no external modification, the third explicit argument is zero.

3. **Byte truncation and selection.** A returned word of 0x43 produces a four-times value of 0x10C; the associated byte store writes 0x0C. A selector of 0xFF chooses address 0x110; zero chooses 0x11.

4. **First branch differs by path.** A shifted result of zero leaves the retained fixed-derived word at 0x632C0000 and later writes byte zero. A shifted result of four makes the retained word four and later writes 0xC0, using the candidate formed from the earlier fixed-derived word.

5. **Fixed-base offset sequence.** Under the width model, execution stores zero at 0x2C000024, then reads 0x2C000074. If the captured word is P, later accesses use P plus 0x24 and P plus 0x74 despite intervening calls.

6. **Scaled zero test.** A second-region result of 0x40000000 becomes zero when multiplied by four. The guarded region is skipped and the forwarded carrier halves are both zero.

7. **Unscaled index.** A shift-index value of three selects a word beginning at 0x17, not 0x20, conditional on that access being supported.

8. **Global-to-zero transition.** If the captured global word is 0x00C00000, the first unconditional iteration reads at 0x17. Every later iteration reads at 0x14. If prior calls or the initial store change 0x14, the fresh read observes the then-current word.

9. **Termination.** The first loop runs once even when its continuation condition is false. If execution subsequently reaches the final loop and operations continue normally, that loop has no normal exit.

## Uncertainties

The following remain **documented_only**:

- Intended application purpose and valid entry-state domain.
- Actual machine arithmetic, pointer, alignment, byte-order, and fault rules.
- Validity or device significance of low numerical addresses.
- Dependency identities, complete interfaces, and side effects.
- Origin and evolution of the overflow condition.
- Meaning and initialization of the global word.
- Ownership, lifetime, concurrency, and aliasing guarantees.
- Fidelity and completeness of the supplied representation.

These uncertainties do not erase the conditional arithmetic results or explicit loop-boundary reset documented above.

## Evidence

This contract is based solely on static inspection of the supplied representation. No tools, external implementation inspection, execution, or runtime tests have been performed.

Evidence consists of explicit access widths, arithmetic expressions, ordered stores and calls, conditional regions, the global capture, and the unconditional final back edge. The branch-dependent 0xC0 byte, fixed base 0x2C000000, and later-iteration read address 0x14 follow directly under the stated width model.

Warnings about overlapping global symbols and omitted unreachable material limit confidence in symbol boundaries and representation completeness. They do not establish missing semantics. No snapshot identifier or independently verified provenance is asserted.
