<!-- Trusted provenance: F-8e124b1ca6bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8e124b1ca6bf

## Purpose

F-8e124b1ca6bf performs an ordered sequence of indirect calls, numeric-address calculations, memory reads and writes, and global-state updates, then enters an unconditional active loop.

**Established static behavior:** no normal return path is visible. If execution reaches the terminal loop, all dependencies return, and all accesses succeed, execution continues indefinitely. Each iteration makes ten indirect calls, reads a byte selector, and writes a byte.

**Inferred intent:** repeated clearing and staged calls may represent initialization or state programming. No subsystem, object model, or application-level success condition is established. The affected addresses cannot reliably be classified as ordinary memory or device registers.

The contract describes the supplied static representation. It does not establish a complete machine calling convention or guarantee that the represented execution is safe.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit consumption in the visible body. |
| Second | 32-bit uninterpreted value | No explicit consumption in the visible body. |
| Third | Pointer to a signed 16-bit element | Used directly for a halfword store and numerically in shifts and address multiplication. |
| Fourth | 16-bit uninterpreted value | Supplies opening halfword-store contents. |

The third input is not established as an array or bounded buffer. Multiplication of its numeric address produces other absolute destinations; it is not ordinary element indexing. There is no visible length, bounds check, or address validation.

The absence of explicit uses of the first two inputs does not establish that unresolved dependencies ignore their incoming machine state.

### Additional entry and result state

Opening behavior also requires:

- An incoming control-address value contributing to the first indirect target.
- An incoming machine word shifted left by four for a call argument.
- An incoming signed halfword shifted left by five for early stores.
- Primary, composite, and secondary call-result state used by later operations.

The complete convention for supplying this state is **documented_only**. The four explicit inputs alone do not determine behavior.

### Outputs and preconditions

No explicit result value, completion callback, or success status is established. Outputs are memory accesses, global changes, and dependency invocations.

Progress requires executable call targets, valid addresses for each access width, any required alignment, defined incoming/result state, and returning dependencies. These conditions are not checked visibly. Literal low addresses, including zero, one, and 68, are accessed.

A fault, nonreturning dependency, invalid target, or external interruption may prevent further progress. None is represented as a handled result.

## Behavior

### Widths and interpretation

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and composite 64-bit results whose low and high 32-bit portions are used separately.

Byte and halfword stores retain the low eight and sixteen bits respectively. Unsigned right shifts are logical. Address arithmetic is predominantly represented at 32-bit width.

Numerical consequences involving signed overflow, signed left shifts, or pointer-to-integer conversions are conditional on the represented machine interpretation. Where examples require truncation, they assume retention of the low 32-bit arithmetic result, not unbounded integer arithmetic.

Offsets identify access relationships, not object fields or allocation sizes. Global-role labels below are descriptive; overlapping storage is possible.

### Opening calls and halfword writes

Four indirect calls precede the first explicit store. Two calls with displayed arguments are each followed by a call without displayed arguments.

The first argument-bearing call receives twice the third input’s numeric address and the additional incoming word shifted left by four. The second receives twice the third input’s numeric address in both displayed positions.

If those calls return, stores occur in this order:

1. A halfword containing the fourth input at twice the third input’s address.
2. A halfword containing the incoming signed halfword shifted left by five at the third input’s address.
3. Sixteen halfword stores alternating between 128 times and 64 times that address.

Across the eight visits to the destination scaled by 128, the first four contain the fourth input and the last four contain zero. Across the eight visits to the destination scaled by 64, the first contains the incoming-halfword-derived contents; the remaining seven contain the low halfword of the third input’s numeric address shifted left by seven.

These are separate write events even if destinations or contents coincide.

### Opening address-producing global: three observations

The opening address-producing global is observed three times before any of the next six clearing stores:

| Observation | Retained use |
|---|---|
| First | Captured for the final four clearing destinations. |
| Second | Determines the second clearing destination, scaled by 32. |
| Third | Determines the first clearing destination, scaled by 64. |

The six halfword-zero destinations, in order, are:

1. 64 times the third observation.
2. 32 times the second observation.
3. 1,048,576 times the first observation.
4. 524,288 times the first observation.
5. Again 1,048,576 times the first observation.
6. Again 524,288 times the first observation.

No call intervenes between these reads or among these stores. That does not prove equal read results: external modification and special-memory semantics remain unresolved.

All three observations precede the first store. Even if a clearing destination aliases the global, the remaining destinations use already captured observations rather than rereading it.

### Staged halfword processing

The next region interleaves calls, halfword stores, and zero assignments to a reset-associated global. Five such global assignments occur across the broader halfword-processing region; they are distinct events.

Composite-result halves are passed onward separately. High result portions shifted left by sixteen form numeric destinations. Access relationships include:

- Halfword stores at a destination and twice that destination.
- Stores at a destination plus its low twenty-four bits logically shifted right by fourteen.
- Destinations scaled by 256.
- A returned word added to a scaled destination before a halfword store.

Under the conditional 32-bit interpretation, a word shifted left by sixteen has a zero low halfword. Its full address can nevertheless be nonzero. Further left shifts preserve the zero low-halfword property, but extracted-and-repositioned bit ranges require separate analysis: shifting an extracted range into bit fifteen can produce nonzero halfword contents.

A later zero-derived group performs twelve consecutive halfword-zero stores at address zero. A further reset-associated assignment and calls follow.

The subsequent clearing stage uses one primary-result-derived destination and then four secondary-result-derived destinations. Each pair writes zero first at twice the numeric destination and then at the destination itself. The primary group contains one pair; the next three groups contain two pairs each; the final group contains one pair. Calls separate the groups.

### Byte routing and word relationships

A second global, called the **cleared-word global** here, is assigned zero before a long byte-routing region.

A recurring routing operation reads an unsigned byte selector and writes a byte at its numeric value plus seventeen. Such routed destinations range from 17 through 272 inclusive. The selector is not a word-sized pointer.

Routed contents include zero, low bytes of shifted results or word observations, and bits 22 through 29 of captured words. Selector addresses include scaled results, captured bases, and previous selectors multiplied by two or four plus one.

Other accesses include:

- Word stores twenty bytes beyond scaled values.
- Word reads at computed bases and four bytes beyond them.
- Byte stores one and seventeen bytes above full-width bases.
- A byte store twenty-eight bytes above a computed base.
- Dependency arguments referring twelve bytes beyond a word-oriented base.
- A call receiving the literal value 100,663,296.

These relationships do not establish structures or ownership-bearing pointers. When a compound routing expression needs both a selector read and a word-content read, both precede the store; their relative physical order is not established by the representation alone.

### Cleared-word global: two assignments and three observations

The two zero assignments do not determine the three later observations, because calls and other accesses intervene.

| Observation | Position and retained behavior |
|---|---|
| First | Occurs during word-state processing after the first zero assignment. Its word value is captured before intervening calls. Later, that captured value shifted left by five supplies a word store twenty bytes beyond four times a call result. |
| Second | Occurs after the second zero assignment, a call group, and a word-zero store. Its captured value supplies byte contents and dependency arguments across later calls. |
| Third | Occurs later, after additional calls, a word read derived from a captured base-global observation, and a word store. It independently determines a scaled destination captured before the subsequent call group. |

The second observation supplies:

- Its low byte for a byte store seventeen bytes above a direct observation of the base-producing global.
- Its value shifted left by two for a dependency argument.
- Its value logically shifted right by six for a later dependency argument.
- Its value logically shifted right by twenty-two, narrowed to a byte, for another byte store using the final captured base-global observation.

No reread of the cleared-word global is implied by those uses.

For the third observation, the destination is 33,554,432 times the observed value, plus twenty bytes, under the conditional 32-bit interpretation. The scaled component is captured before five subsequent indirect calls. The eventual word-store contents come from the previously captured base-derived word read, not from the cleared-word global.

Consequently, changes to this global during that call group do not change this store’s already determined destination. The second and third observations cannot be merged, substituted for one another, or assumed zero.

### Base-producing global: three observations and capture lifetimes

A separate **base-producing global** supplies full-width numeric bases, not eight-bit routing selectors.

| Observation | Uses |
|---|---|
| First, captured | Supplies a zero-byte destination seventeen bytes above its value, later dependency arguments, and a subsequent selector-address calculation. |
| Second, direct | Supplies the destination seventeen bytes above its freshly observed value for a byte containing the low byte of the cleared-word global’s second observation. |
| Third, captured | Supplies another byte destination seventeen bytes above its value and, after intervening calls, the address of a word read at sixty-four times the same captured value. |

For the first observation, the captured numeric value is reused in a four-argument call in its first, second, and fourth displayed positions. After further calls, its value shifted left by two is passed as an argument. Still later, a selector is read at twice that original captured value plus one, and zero is routed to that selector plus seventeen. Those uses do not reread the global.

The second observation is made directly for its byte destination. It is not a reuse of the first observation.

The third observation is captured before writing the byte obtained by shifting the cleared-word global’s second observation right by twenty-two. Five calls then precede the word read at sixty-four times this captured base. A global change during those calls does not replace the captured base.

The resulting word is stored at four times its own numeric value plus twenty. After that store, the cleared-word global’s third observation determines the separately captured scaled destination described above; the same captured word later supplies that destination’s store contents.

### Fixed address 68 and a distinct computed read

There are three separate word observations at literal address 68:

1. A byte containing 8 is written seventeen bytes above a computed full-width base. The first word observation at address 68 then supplies the second displayed argument of a three-argument indirect call.
2. After that call group, a byte containing 5 is written to the same base-plus-seventeen destination. The second word observation at address 68 then supplies the second displayed argument of another indirect call.
3. Much later, following additional calls and routing operations, the third observation at address 68 supplies word-store contents at eight times a newly returned numeric value plus twenty.

For the first call, the other two displayed arguments use the same captured base-word value shifted left by ten. The second call also receives a newly returned value shifted left by two.

The third fixed-address observation is followed by extraction of bits 20 through 29 of the result used for its destination. This extracted value is between 0 and 1,023. After another call group, a **different word read** occurs at that extracted value plus 68. Its contents are stored twenty bytes beyond four times a later call result.

The computed read is not necessarily at literal address 68. Even when its computed address equals 68, it is a separate later observation. Unknown call effects, external changes, and aliasing prevent treating any of these observations as interchangeable.

### Extracted state and terminal loop

Near the terminal region, a 32-bit dependency result is logically shifted right by eighteen and assigned to a further global. The assigned value ranges from 0 through 16,383. A later result is independently shifted right by eighteen. Shifting either extracted value right by nineteen, without replacement, produces zero.

Immediately before the loop, address one is read as a byte selector. The low byte of a captured result shifted left by two is written at that selector plus seventeen.

Each iteration then performs:

- Five indirect calls.
- A fresh byte read at address one and a store at the newly observed selector plus seventeen.
- Five further indirect calls.

The first loop-body store contains bits 22 through 29 of the captured pre-loop write source. That source is subsequently replaced with zero, so later loop-body stores contain zero.

A separate result-derived value is refreshed at iteration end and supplies an argument to the next iteration’s opening call. The preceding selector also contributes to that call’s arguments.

There is no visible exit condition. Later iterations remain observable even when storing zero.

## Side effects

The function directly performs byte, halfword, and word accesses at input-derived, global-derived, result-derived, selector-derived, and literal addresses.

Explicit global activity includes five zero assignments to the reset-associated location, two zero assignments and three observations of the cleared-word global, three observations of the base-producing global, three opening address-global observations, and assignment of a fourteen-bit extracted result to another global. Global labels do not prove independent storage or exact physical load/store widths.

No explicit allocation or release operation is identifiable. Dependencies may allocate, release, retain, or mutate memory; no ownership transfer or lifetime guarantee is established.

There is no visible validation, error branch, rollback, diagnostic, or exception handler. Earlier effects are not visibly undone if progress stops.

No locking, atomicity, synchronization, reentrancy, idempotence, or safe-retry guarantee is established.

## Dependencies

F-8e124b1ca6bf is the only supplied opaque function identity. No opaque identities are available for the indirect callees; none are invented here.

Visible invocations have zero through four displayed arguments. Inputs include zeros, scaled addresses, shifts, interior addresses, captured observations, and portions of composite results. Primary and secondary result state affect later accesses.

Similar target-calculation forms do not establish identical callees. Complete calling conventions, termination, global preservation, exception behavior, ownership, allocation, and release remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes the relevant region is reached and required calls and accesses succeed.

1. **Opening address arithmetic.** With third-input address 512 and fourth input 43,981, the first halfword store targets 1,024 and contains 43,981. Alternating destinations are 65,536 and 32,768, retaining the stated sixteen-event order.

2. **Unequal opening observations.** Opening address-global observations of 1, 2, and 3 require clearing destinations 192; 64; 1,048,576; 524,288; 1,048,576; 524,288. Failure of the third read occurs before all six stores.

3. **First cleared-word capture.** If its first observation is 3, the later shifted word-store contents are 96, even if intervening calls change the global.

4. **Independent second and third observations.** If the second cleared-word observation is 12,582,913, its low-byte contents are 1 and its right-by-twenty-two byte contents are 3. If the third observation is 2, its separately captured destination is 67,108,884. A subsequent call changing the global does not retarget that store.

5. **Three base observations.** Suppose the base-global observations are 10, 100, and 200. The first immediately selects zero-byte destination 27 and later selector address 21. The second selects byte destination 117. The third selects byte destination 217 and, after calls, word-read address 12,800—not an address based on a refreshed global value.

6. **Independent fixed-address contents.** If address 68 yields words 11, 22, and 33 at the three fixed observations, the calls following writes of 8 and 5 receive 11 and 22 respectively; the later word store receives 33. If its associated extraction is 3, the subsequent computed word read is at address 71, subject to the environment permitting that access.

7. **Selector and extraction widths.** A selector of 255 selects destination 272. A 32-bit all-ones result shifted right by eighteen produces 16,383; shifting that extracted value right by nineteen produces zero.

8. **Loop transition.** A captured pre-loop write source of 12,582,912 produces first loop-body byte 3. Later iterations store zero, continue making ten calls, and reread address one. Normal return is inconsistent with the visible terminal flow.

## Uncertainties

The following remain **documented_only**:

- Complete entry-state and secondary-result conventions.
- Accuracy of represented argument and result types.
- Endianness, alignment requirements, atomicity, and special-memory behavior.
- Exact global storage widths and overlap relationships.
- Dependency identities and effects on memory, globals, and ownership.
- Whether low-address accesses are intentional.
- Behavior outside the retained representation, including omitted regions.
- Higher-level purpose, object layouts, lifetime, and interruption semantics.

No stability assumption makes distinct global or fixed-address observations interchangeable. Captured-value reuse establishes a represented data dependency, not a general guarantee that dependencies preserve registers, globals, or memory.

## Evidence

The supplied static representation establishes the access-width distinctions, numeric address relationships, explicit sequencing, retained observations, indirect calls, global assignments, and unconditional terminal loop described here. Prior prose and reviewer feedback are not independent evidence.

The cleared-word global has three distinct value observations: one retained for a later left-by-five store, one retained for byte contents and arguments, and one retained as a scaled destination before calls.

The base-producing global has three observations, with the final capture reused after calls for a word read at sixty-four times its value. The fixed-address evidence distinguishes three word observations at 68 from the subsequent extracted-value-plus-68 read.

Warnings concerning omitted regions, overlapping global descriptions, and analysis recovery limit interpretation; they do not supply missing behavior.

**No runtime tests have been performed.** Acceptance examples are conditional consequences of static evidence, not observed execution results.
