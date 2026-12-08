<!-- Trusted provenance: F-1cc504acaeaf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1cc504acaeaf

## Purpose

F-1cc504acaeaf is represented as a state-mutating operation that interleaves external calls with byte and 32-bit memory accesses and ultimately enters an unconditional repeating region.

Its application-level purpose is not established. Repeated offsets and scaled addresses suggest structured-state manipulation, but do not establish allocation, initialization, traversal, serialization, destruction, or resource release.

This contract describes relationships supported by the supplied static representation. That representation includes warnings concerning invalid instruction data, omitted control-flow regions, and overlapping global storage. Actual executable reachability and calling conventions remain unresolved. No runtime execution or tests have been performed.

## Interface

### Explicit inputs

The represented interface accepts three arguments and declares no return value.

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits, interpretation unspecified | No explicit use appears. |
| Second | 32 bits, interpretation unspecified | No explicit use appears. |
| Third | Unsigned 32 bits | Determines two address bases and is copied, without masking, into a 32-bit stack-backed slot whose address is later passed to external calls. |

The absence of explicit uses of the first two arguments does not establish their semantic irrelevance. Implicit machine-state inputs and unresolved calling conventions prevent a complete caller contract.

The third argument determines:

- A **selector base**, obtained by multiplication by \(2^{21}\), retaining the low 32 bits.
- A **word-region base**, obtained by retaining its low 11 bits and shifting left by 16.

Both calculations depend on exactly the third argument’s low 11 bits. Multiplication by \(2^{21}\) discards all contributions from higher input bits. Equal low-11-bit selections therefore produce equal corresponding bases.

This equivalence does not apply to the complete operation. The full third argument is copied into exposed stack-backed storage, so arguments with equal selections can remain distinguishable.

### Implicit inputs

The represented operation also depends on:

- Entry machine-register values not defined by the displayed interface.
- An entry return-link value used to construct an early call target.
- Stack-backed words whose initialization is not shown.
- Results and side effects of unresolved external calls.
- Memory at computed addresses.
- A byte at absolute address 1.
- Storage associated with absolute address 0x3c.
- A secondary machine result associated with a late external call.

Preparation, validity, and interpretation of these implicit inputs are documented_only.

### Outputs and preconditions

No explicit result value, status code, or ordinary return is visible.

Conditional execution requires accessible memory, valid call targets, compatible calling conventions, and satisfaction of applicable alignment requirements. No visible checks reject zero bases, low addresses, unsuitable implicit state, or invalid memory mappings.

If the final repeating region is reached and its calls continue returning normally, the represented operation repeats indefinitely. There is no established completion, cancellation, or bounded-work guarantee.

## Behavior

### Widths and arithmetic

Byte accesses are 8 bits. Ordinary word accesses and unsigned arithmetic are represented as 32 bits. Some external results are represented as 64 bits, with their low and high 32-bit halves consumed separately.

Unsigned multiplication and unsigned left shifts retain the low 32 bits. Unsigned right shifts are logical. Byte stores retain the low eight bits. Separating a result into high and low halves does not establish memory endianness or the actual return convention.

Some calculations are represented as signed 32-bit arithmetic. Behavior involving signed overflow, negative left operands, overflowing signed shifts, or conversion of out-of-range values is not established as portable arithmetic. Simplifications of those calculations are conditional on a corresponding 32-bit machine interpretation.

All offsets below are byte offsets, including offsets used for 32-bit accesses. Repeated offsets do not establish object boundaries or a complete record layout.

### Ordering and external interference

An external-call chain precedes the first visible memory write. Further calls are interleaved throughout the operation.

The order of represented accesses is part of the contract:

- Calls can change memory observed by subsequent reads.
- Repeated stores remain distinct events, including stores of identical retained values.
- Calls can observe preceding writes.
- Computed addresses can alias other accessed storage.
- A call that does not return can prevent every subsequent event.

No unresolved dependency is assumed to preserve globals, avoid aliased storage, preserve exposed stack contents, or implement an ownership protocol. Descriptions of retained values distinguish them from fresh memory reads; they do not assert undocumented calling-convention guarantees.

### Early byte and word updates

The early writes use implicit entry-derived values and call results, not explicit argument-derived addresses.

Five related stages are represented:

1. A byte at offset 1 from an entry-derived destination base receives the low byte of a separate entry-derived word. A word at offset 0x34 from that separate word’s value receives a 64-bit result’s high half.
2. After calls, the same byte destination receives the low byte of twice the separate entry-derived word. A word at offset 0x34 from that doubled value receives a call result shifted left by two.
3. After further calls, the doubled-value byte store repeats, and its corresponding offset-0x34 destination receives another result’s high half.
4. A corresponding pair uses four times the original separate entry-derived word and a result shifted left by two.
5. A later byte destination instead uses an unsigned entry word logically shifted right by 26, plus 1. The byte value remains based on four times the earlier word; the word destination at that value plus 0x34 receives another high half.

Calls separate these stages. The accesses are not established to belong to a common object.

A subsequent word destination is formed from a call result multiplied by 16, plus 0x14. It first receives another implicit entry word. After calls, that same retained destination receives the top bit of an unsigned entry word, represented as 0 or 1.

### Scaled writes and masked branch

An unsigned call result supplies a base equal to four times that result. Two consecutive word stores write:

- The scaled base at its own offset 0x24.
- An earlier retained result shifted left by five at offset 0x14.

The unsigned result also supplies a field obtained by retaining its low 30 bits and shifting right by 20. This field ranges from 0 through 1023. After additional calls, analogous stores use the field itself as the base: the field is written at field-plus-0x24, and the earlier shifted result at field-plus-0x14.

A later 64-bit result controls a branch that tests only its low 30 bits:

- A nonzero tested field replaces a later argument source with an unsigned entry-derived value previously shifted right by four, then shifted left by ten.
- A zero tested field retains the existing source, which was the earlier four-times-result base.

Bits 30 and 31 of the low word, and every bit of the high word, do not affect this decision.

### Third-argument selector accesses and stack-copy interleaving

For a selector access, the operation reads an unsigned byte at selector-base-plus-1, zero-extends it, adds 0x11, and writes one byte at that resulting address.

The destination is **not** selector-base-plus-0x11. It lies between absolute addresses 0x11 and 0x110 inclusive.

Four stores use the third-argument-derived selector base: an initial field-byte store followed by three zero stores. Their interleaving is:

1. Read the selector byte and write the low byte of the previously derived 0-through-1023 field.
2. Perform intervening calls.
3. Reread the selector byte and perform the **first zero store**.
4. Perform another call chain, retaining its final word result.
5. Reread the selector byte and perform the **second zero store**.
6. Derive a scaled value from the retained result, then copy the **full, unmasked third argument** into the 32-bit stack-backed slot. No external call is shown between the second zero store and this copy.
7. Make a three-argument external call. Its first two displayed arguments are the retained result shifted left by five; its third is that result shifted left by two.
8. Make another external call and retain its result.
9. Construct the word-region base from the third argument’s low 11 bits shifted left by 16.
10. Perform further calls, including a call receiving the result retained in step 8.
11. Reread the original selector byte and perform the **third zero store**.
12. Perform another call chain before reading the selected word region.

Thus the stack copy occurs **after the second zero store but before the following three-argument call, word-region-base construction, and third zero store**. Constructing the word-region base is not itself a read of that region.

Every selector occurrence performs a fresh byte read. Neither selectors nor destinations may be cached across calls as an equivalent behavior. The stack copy likewise cannot be moved after the third zero store or across the intervening calls and accesses.

Later calls receive the stack slot’s address. The representation supplies no contract preventing them from reading, changing, or retaining that address. The copied value is not guaranteed to remain unchanged until those calls.

### Selected word region

After the third zero store and the following call chain, three 32-bit reads from the word-region base occur in this order:

1. Offset 8.
2. Offset 16.
3. Offset 0.

No external call is shown between these reads.

The offset-0 word is multiplied by 1024 to form another selector base. Fresh selector reads at that base plus 1 direct successive byte stores of:

- The retained offset-8 word’s low byte.
- The low byte of that word logically shifted right by 22.
- A separately derived small field.

Calls intervene between these selector-directed stores. The offset-16 word is logically shifted right by five before later scaling and call use.

Successive shifts of an earlier call result derive the small field. Under a 32-bit machine interpretation, it selects bits 2 through 6 of that result and ranges from 0 through 31. It determines both a byte destination at field-plus-3 and a selector base equal to twice the field. The contributing signed operations retain the arithmetic qualification above.

### Absolute selector and linked word relationships

A middle stage reads the byte at absolute address 1 and writes the upper five bits of a retained stack-backed word at selector-plus-0x11.

After calls, another occurrence rereads absolute address 1 and writes the low byte of a different stack-backed value. The second selector need not equal the first. The first selector is also retained for later calculations; later use of that retained value is distinct from rereading absolute address 1.

Subsequent stages perform repeated selector-directed zero stores and word updates, including:

- Writing a retained selector at an address formed from four times a call result plus a retained base.
- Writing that retained base at four times the selector plus 0x14.
- Writing a retained selector at four times another call result plus 0x14.
- Writing four times a result at sixteen times that result plus 0x14, then reading at four times that result plus 0x14.
- Using retained or shifted words in calls before later stores.

The sixteen-times-result destination and four-times-result read address are not generally equal. If computed accesses alias, represented order determines what the read can observe.

These relationships do not establish ownership links, allocated objects, or release operations.

### Offset-0x24 and offset-0x74 updates

A retained byte selector multiplied by \(2^{21}\) supplies another base. The operation:

1. Writes a zero word at that base plus 0x24.
2. Reads a word at that base plus 0x74.
3. Makes calls using the retained word and another shifted value.
4. Writes a zero word at the retained word plus 0x24.
5. Reads at the retained word plus 0x74 for another call.

The retained word is used as an address base without visible validation.

Later, a result represented as two 32-bit halves supplies a low half that is written at offset 0x74 from a small derived base. After further calls, the same retained low half is written at offset 0x74 from four times a different call result. No fresh result-half extraction replaces that retained value between the two stores.

### Late transformations and retained reads

Later stages continue interleaving calls, selector-directed byte stores, and word updates. Established transformations include low-30-bit masking, logical right shifts, multiplication by four or sixteen, and repeated offset-0x14 stores.

Several selector sequences separately store:

- The low byte of a returned word shifted left by two.
- The low byte of its low-30-bit field shifted right by 20.

Each store has a fresh selector read, with intervening calls. A different sequence stores the low byte of a shifted result and later the upper four bits of that retained shifted 32-bit value.

Two later calls receive the address of the stack-backed slot containing the earlier third-argument copy. One has two displayed zero-valued leading arguments; another has two equal scaled leading arguments. These calls do not establish that the slot still contains its initially copied value.

A value associated with absolute address 0x3c is retained in 32-bit form and written twice to the same computed offset-0x14 destination. Calls intervene, but no reload from 0x3c is shown between those stores. The underlying absolute storage width is unresolved.

Other late relationships include:

- Reading words from computed offset-0x14 locations and later using logical shifts by eight or sixteen.
- Rewriting retained destinations after calls.
- Forming a base from a retained unsigned word shifted right by eight and multiplied by eight.
- Using a secondary machine result with scale factors \(2^{24}\) and \(2^{26}\).
- Writing one byte at offset 0x1c from a separately derived base.
- Performing additional fresh-selector zero stores before loop entry.

These accesses establish particular address/value relationships, not a conventional object layout.

### Final repeating region

Before loop entry, a call result is masked to 30 bits and shifted right by 25, producing an unsigned control value from 0 through 31. Twice that value is passed to an external call. Another call supplies the initial retained loop argument.

Each represented iteration:

- Calls a dependency with the retained argument and the control value logically shifted right by eight.
- Performs further calls.
- Rereads a selector at a retained computed base plus 1 and writes zero at selector-plus-0x11.
- Performs another call chain.
- Replaces the retained argument with a returned word shifted left by two.
- Replaces the control value with that word shifted left by 26.

The first iteration’s right-shifted control argument is zero. Under 32-bit machine shift semantics, later control arguments equal the most recent returned word’s low six bits shifted left by 18.

This is not an increasing iteration counter. No exit condition or delay guarantee is visible.

## Side effects

Direct effects include byte and 32-bit writes at computed addresses, potentially including low absolute memory, and the unmasked 32-bit stack-slot write. Implicit state and call results prevent bounding the memory footprint solely from explicit arguments.

The stack write’s position is observable: it follows the second third-argument-selector zero store and precedes the subsequent calls and third zero store. Unknown call effects and potential aliasing prohibit treating it as a freely movable initialization.

No allocation, deallocation, reference-counting, synchronization, or ownership-transfer protocol is established. Exposing a stack address does not establish permitted retention or release responsibility.

Writes are not transactional. A fault, exception, or nonreturning call can occur after earlier mutations. No rollback, cleanup, error translation, or recovery guarantee is visible.

## Dependencies

**F-de87e5a99b91** is the only external dependency with a supplied opaque identity.

One direct call is visible. Its three displayed arguments are identical unsigned 32-bit values. Their derivation starts with a low-30-bit field shifted right by 26, yielding 0 through 15, then shifts left by ten and right by seven. Each final argument is eight times that field, ranging from 0 through 120 without unsigned overflow.

Its return value is not explicitly consumed. Its memory effects, ownership behavior, failure behavior, and termination are unknown.

Other dependency identities and contracts are unresolved and documented_only. No opaque identities are invented for them. Displayed argument counts, primary results, and secondary results do not independently establish actual calling conventions.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes the relevant region is reached and required calls and memory accesses are valid.

1. **Equal selections.** Third arguments 0x00000005 and 0x00000805 both produce selector base 0x00a00000 and word-region base 0x00050000. Their selected word reads use addresses 0x00050008, 0x00050010, and 0x00050000, in that order.

2. **Distinct stack copies.** At the represented stack-copy event, those invocations write 0x00000005 and 0x00000805 respectively. A later dependency can distinguish them if it reads the slot before intervening modification. Equal bases do not establish equal complete traces.

3. **Required interleaving.** In a trace reaching all four third-argument-selector stores, the full stack copy must occur between the second and third zero stores. The three-argument call follows that copy; word-region-base construction follows that call and another call. A trace placing the copy after the third zero store does not match the represented order.

4. **Construction versus access.** Constructing the word-region base before the third zero store does not authorize moving the offset-8, offset-16, or offset-0 reads before that store or its following call chain.

5. **Discarded high input bits.** Third arguments zero and 0x00000800 produce zero for both bases. Their selector reads use address 1, and their selected word reads use addresses 8, 16, and 0. Their unmasked stack copies differ.

6. **Fresh selectors.** Selector 0x7f directs a byte store to address 0x90. If a dependency changes the selector to 0x80, the next occurrence targets 0x91. Selector 0xff targets 0x110, not 0x10.

7. **Byte truncation and masked branch.** A byte store receiving 0x123 writes 0x23. Separately, a 64-bit result with low word 0x40000000 takes the low-30-bit-zero branch; low word 1 takes the nonzero branch, regardless of the high half.

8. **Retained absolute value.** If 0x11223344 is retained from storage associated with 0x3c, both corresponding stores use that value even if an intervening dependency changes the absolute storage.

9. **Identified dependency.** A relevant extracted field of 15 makes F-de87e5a99b91 receive three arguments equal to 120.

10. **Loop behavior.** The first loop control argument is zero. Under machine-width shifts, a later returned word whose low six bits equal 3 supplies control argument 0x000c0000 on the next iteration. Continued normal call returns do not produce an ordinary return.

## Uncertainties

The following remain documented_only:

- Application-level purpose and valid callers.
- Accuracy, completeness, and executable reachability of the represented control flow.
- Actual calling conventions, implicit entry state, and secondary-result conventions.
- Unresolved dependency identities, memory effects, and failure behavior.
- Signed arithmetic and address semantics beyond safely representable calculations.
- Memory mappings, alignment, endianness, and memory-mapped I/O effects.
- Underlying storage width associated with 0x3c.
- Object boundaries and meanings of repeated offsets.
- Ownership and escaped stack-address lifetime rules.
- Concurrency, reentrancy, and permitted interference.
- Whether the unconditional final loop accurately represents executable behavior.

The shared low-11-bit dependence and the stack-copy interleaving are established static relationships, not unresolved alternatives. Complete behavioral equivalence for equal selections remains unestablished.

## Evidence

This contract uses the supplied static representation and opaque dependency mapping as evidence, not as authoritative statements of application intent. No runtime execution or tests have been performed.

Established static evidence includes access widths, arithmetic constants, fresh selector reads, retained values, represented call/access ordering, the identified dependency call, and the unconditional final loop.

The unmasked third-argument stack write appears after the second selector-directed zero store and before the next three-argument call. Word-region-base construction and the third zero store occur later; selected-region reads occur later still. These events are not collapsed into a single initialization phase.

Structured-state manipulation is inferred intent only. Resource semantics, ownership guarantees, and executable behavior beyond the qualified static relationships remain unknown.
