<!-- Trusted provenance: F-a2b7ebe1cf3c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a2b7ebe1cf3c

## Purpose

F-a2b7ebe1cf3c performs ordered indirect calls, 32-bit memory transfers, byte-selected publications, and clears. Preparation includes two conditional blocks and an overflow-controlled intermediate loop. If execution leaves that loop, it enters an unconditional final cycle.

No application-level purpose is established. Allocation, object construction, serialization, and device initialization are not contractual interpretations.

Both loops carry an indirect-target construction basis across iterations. Their first-iteration opening calls use different represented target addresses from their repeated-iteration opening calls. These differences remain established even though the ultimate dependency implementations are unresolved.

## Interface

### Explicit inputs

| Input role | Width | Established uses |
|---|---:|---|
| Context address | 32 bits | Base of the payload destination at offset 0x14. |
| Payload | 32 bits | First dependency argument; later stored at context plus 0x14. |
| First configuration word | 32 bits | Stored at an auxiliary-derived address plus 0x24; shifted left by two for a call argument. |
| Second configuration word | 32 bits | Stored at a loaded address plus 0x24; shifted left by 25 for later arguments, stores, and selector addressing. |

These roles do not establish application types. No input validation is represented.

Additional execution dependencies include an incoming target-construction value, auxiliary outputs, paired return components, an overflow status, one 32-bit global capture, and reached memory contents. They are not established additional public parameters.

### Outputs and preconditions

No normal return or returned status is represented. After final-cycle entry, execution continues indefinitely provided all dependencies return and all reached accesses succeed.

Reached indirect targets must be callable. Reached addresses must support the specified access widths and directions. No null, bounds, alignment, or permission checks are represented. A fault or nonreturning dependency prevents subsequent effects; no recovery or rollback is shown.

## Behavior

### Widths, arithmetic, and access conventions

Word transfers are 32 bits. Selector reads and publication stores are eight bits. Selector bytes are zero-extended for addressing; byte stores retain only the low eight bits.

Arithmetic examples use a **conditional 32-bit bit-vector interpretation**: additions, multiplications, and left shifts retain their low 32 bits; unsigned right shifts introduce zeros. This does not establish machine exception behavior or resolve signed-arithmetic ambiguities.

A paired result provides separately consumed lower and upper 32-bit components. This does not establish an application-level 64-bit integer return type.

A **publication through a basis** means a byte read at that basis plus one, followed by a byte write at the zero-extended selector plus 0x11. Its selected destination lies between 0x11 and 0x110 inclusive. A **selector clear** is the same operation with a zero value. No additional destination-object base is represented.

Every publication or clear uses a fresh selector read unless a captured selector is explicitly identified. Calls can change memory, globals, or execution status. Earlier reads therefore cannot substitute for later reads. Independent argument-read evaluation order within a single call is not established.

### Opening calls and linked accesses

Five calls precede the context store. The first receives the payload; the next four have no represented explicit arguments. Only after all five return is the payload stored at context plus 0x14.

Another five-call sequence begins with four times the retained opening result. An auxiliary output supplies an address basis: the first configuration word is stored at 2048 times that output plus 0x24, followed by a word read at the same scaled basis plus 0x74.

The next five-call sequence begins with the second configuration word shifted left by 25 and the first configuration word shifted left by two. The second configuration word is then stored at the previously loaded address plus 0x24. A fresh read at that address plus 0x74 supplies the next sequence’s initial argument.

These are numerical address relationships, not established structure layouts.

### Word preparation

The following operations occur in order, with dependency calls between initial and replacement stores.

| Result or region | Required effects and arguments |
|---|---|
| First paired result | Store its upper component shifted left by 11 at 16 times its lower component plus 0x14. Retain and pass onward four times the lower component. |
| Following ordinary result | Store that retained four-times value at four times the new result plus 0x14. Pass four times the new result onward. |
| Auxiliary-derived region | Store 4096 times an auxiliary output at 16384 times that output plus 0x14. Read a word at 4096 times the output plus 0x14 and retain the load shifted left by one. |
| Region replacement | After calls beginning with the 4096-scaled value, replace the 16384-scaled destination with the second configuration word shifted left by 25. |
| First ordinary preparation result | Store four times the result at 16 times the result plus 0x14. Calls receive the result shifted left by 29, the retained shifted load shifted left by two, and a fresh word from four times the result plus 0x14 shifted left by one. Replace the initial destination with the retained shifted load shifted left by two. |
| Second ordinary preparation result | Initially store four times the result at its 16-times destination plus 0x14. Calls receive 16 times the result, the result shifted left by 29, and a word from its four-times destination plus 0x14 shifted left by one. Replace the initial destination with 16 times the result. |
| Later paired result | Initially store four times its lower component at 16 times that component plus 0x14. Calls receive the lower component shifted left by seven twice, the lower component shifted left by 29, and the upper component shifted left by 12. Replace the destination with the lower component shifted left by seven. |
| Final ordinary preparation result | Initially store four times the result at its 16-times destination plus 0x14. Calls receive the result shifted left by six twice and a word from its four-times destination plus 0x14 shifted left by one. Replace the destination with the result shifted left by six. |

The upper-component shifts by 11 and 12 concern different paired results. Additional intervening sequences begin with four times newly obtained results.

### Byte-selected preparation

A subsequent result supports two publications separated by calls:

- Through the second configuration word shifted left by 25, publish four times the result.
- Through four times that result, publish the result masked with 0x3FFFFFFF and unsigned-shifted right by 20.

Another result supplies a retained four-times value. Capture a selector at 16384 times that result plus one and clear the captured selector’s destination.

A separate basis is explicitly zero. Through fresh selector reads at address one, first publish the captured selector masked with 0x7F and shifted left by three, then later publish zero. Retain the latter selector shifted left by 25 as another basis. Through it, publish the retained four-times value masked with 0x003FFFFF and shifted right by 12; after calls, clear through a fresh selector read.

Two fixed numerical seeds, 0x441632C0 and 0x0882C658, contribute later arithmetic. Through 1024 times the second seed, publish that seed masked with 0x003FFFFF and shifted right by 12, then later clear through a fresh read. The first seed supplies retained shifted words and a linked-access basis. Neither constant establishes a valid memory mapping.

### Conditional preparation and linked updates

The first condition tests a returned word **after** shifting it left by two. If nonzero, that scaled result replaces the retained linked-update value, and a separate retained word receives another shifted value. Otherwise, the previous linked-update value remains and the separate word is zero. A later publication uses the separate word unsigned-shifted right by 22.

After intervening calls, the second condition also tests a four-times-scaled result:

- **Zero:** skip the optional block; a paired value remains zero.
- **Nonzero:** store the scaled result at 16 times its unscaled result plus 0x14 and retain it as the linked-update value. Calls begin with a seed-derived word masked with 0x0FFFFFFF and shifted right by 11. A later result supplies a four-times destination plus 0x14, where the scaled conditional result is stored. A call receiving that four-times basis obtains a paired result.

The following call receives both paired components. Its represented target basis is 0x0882C797 on the skipped path and 0x0882C827 on the taken path; adding 0xFFE produces different targets.

Next, store a shifted seed-derived word at a retained base plus 0x24 and read a word at that base plus 0x74. A call receives the loaded address and another result shifted left by 29. After further calls, store the retained linked-update value at the loaded address plus 0x24. A fresh read at its offset 0x74 supplies another argument.

### Remaining preparation and cross-stage input

Three preparation groups follow:

1. A result’s 16-times destination plus 0x14 receives the retained left-by-29 word twice, with calls between stores. **Retain four times this destination-producing result as a cross-stage argument value.**
2. A new result’s 16-times destination plus 0x14 receives four times that result. After calls, its 64-times destination plus 0x14 receives the result shifted left by 30.
3. Another result’s 16-times destination plus 0x14 receives four times that result. Between this store and the later store at its four-times destination plus 0x14, a dependency receives **the cross-stage argument value from group 1 shifted left by 28**. After further calls, the later destination receives four times the group-3 result.

The group-3 result is the **selector-anchor preparation result**. Sixteen times it initializes the final cycle’s opening selector basis and remains available through the intermediate loop. The cross-stage argument is not derived from this selector-anchor result or merely from the most recently obtained result.

A later result’s 16-times destination plus 0x14 receives its four-times value. Read a word at its four-times destination plus 0x14. Calls receive the four-times value three times and the result shifted left by 30. Afterwards, store the retained four-times value at four times a newly obtained result plus 0x14.

The earlier loaded word supplies another read address: unsigned-shift it right by 22 and add 0x14. Publish the newly loaded word through the selector-anchor basis. Calls consume shifted forms of that word before intermediate-loop entry.

### Intermediate loop

The loop executes at least once. Its opening dependency operation is iteration-dependent:

| Opening call | Target-construction basis | Added displacement | Represented target |
|---|---:|---:|---:|
| First iteration | 0x0882CB75 | 0xFFE | 0x0882DB73 |
| Repeated iteration | 0x0882CC27 | 0xFFE | 0x0882DC25 |

The first basis is established immediately before loop entry. The repeated basis is established near the preceding iteration’s end. The opening call has no represented explicit arguments; equal argument lists do not make these target addresses equivalent.

Each iteration then:

- Obtains results through further calls.
- Captures a fresh selector through the selector-anchor basis and publishes the retained word through that captured selector.
- Clears through a fresh selector read after calls.
- Passes the captured selector to a dependency.
- Clears again through another fresh selector read after additional calls.
- Obtains a final result and retains four times it.
- Explicitly resets both the publication word and a separate ordinary-result state to zero.

Continuation depends on the represented overflow status. Its producer and evolution remain unresolved. Repeated iterations publish a zero retained word, but calls can still change selectors and other state. Neither eventual exit nor exactly one iteration is established.

### Final-cycle entry and carried state

On intermediate-loop exit, store its final four-times result at 4096 times its last captured selector plus 0x14. Then capture the 32-bit global.

Further calls receive selector-derived and retained-result-derived shifted arguments. A final entry result supplies the initial opening word-store basis and opening call argument.

The final cycle carries **seven distinct roles**:

| Role | First iteration | Subsequent iterations |
|---|---|---|
| Opening word-store basis | Four times the final entry result | Previous final captured selector, zero-extended |
| Opening stored word | Four-times result retained on intermediate-loop exit | Four times the previous late ordinary result |
| Opening dependent-read seed | Captured global | Zero |
| Opening call argument | Four times the final entry result | Four times the previous late 16-times-destination result |
| Opening selector basis | Sixteen times the selector-anchor preparation result | Previous direct-clear base |
| Carried late ordinary result | Zero from the intermediate-loop reset | Previous late ordinary result captured after the masked read |
| Opening indirect-target basis | 0x0882CCA7, assigned before cycle entry | 0x0882D41F, assigned near the previous iteration’s tail |

The opening call adds 0xFFE to the carried target basis: its first represented target is **0x0882DCA5**, and its repeated-iteration target is **0x0882E41D**. This transition is independent of the opening argument and memory-address transitions.

### Final-cycle effects

**Opening accesses and pair.** First store the carried word at the carried word-store basis plus 0x14. Next read a word at the carried read seed unsigned-shifted right by 22, plus 0x14. Only then make the opening call using the carried target basis and argument. A subsequent call sequence obtains a pair.

Four times the pair’s lower component forms the early scaled basis. Publish the opening loaded word unsigned-shifted right by 22 through the carried selector basis. Consume the pair’s upper component separately. Another call receives a dependency result and the early scaled basis shifted left by 28. After calls, clear through a fresh selector read from the carried selector basis.

**First scaled transfer.** Calls include a duplicated four-times-result argument. A later result shifted left by two is stored at 4096 times the early scaled basis plus 0x14. Calls begin with the early scaled basis shifted left by 14. Subsequently store the same word at four times another result plus 0x14.

A new pair supplies a second scaled lower component. Through 16384 times the early scaled basis, publish the preceding stored word masked with 0x3FFFFFFF and shifted right by 20. Consume the new upper component separately and later forward another pair’s components.

**Second scaled clears and middle transfer.** Clear through a basis equal to the second scaled lower component multiplied by 0x10000000. Through four times that scaled lower component, clear twice with calls and fresh selector reads between clears.

Intervening calls consume the second scaled lower component shifted left by ten and, later, the **carried late ordinary result shifted left by 28**. The latter is zero initially, not permanently zero.

A middle result supplies a word shifted left by 14. Store it at 4096 times that result’s four-times value plus 0x14. Calls consume the four-times value shifted left by 14, followed by the stored word shifted left by 28 and an auxiliary output. Subsequently store the word at four times a new result plus 0x14.

**Further publications and transfers.** Through the preceding selector basis, publish the middle shifted word masked with 0x3FFFFFFF and shifted right by 20. Calls consume the middle result shifted left by 26 and a later four-times result shifted left by 28. Forward paired components separately, then clear through a fresh selector read.

Store a new four-times result at 4096 times that later four-times result plus 0x14. The following call receives the later four-times result multiplied by 1024 twice, its underlying result shifted left by 14, and the stored value. Later write that value at four times another result plus 0x14.

Two further result groups each store four times a result at 16 times that result plus 0x14, pass the four-times value three times, and subsequently store it at four times another result plus 0x14.

**Direct clears and masked dependent read.** The second group establishes the **direct-clear base** as its unscaled result multiplied by 0x40000000. Write byte zero directly at this base plus 0x11, then at this base plus one. After calls, repeat those writes in the same order. These are direct writes, not selector publications.

A later result supplies the next opening call argument as four times itself. At 16 times this result plus 0x14, store an earlier destination-producing result shifted left by 31.

A separate read address uses a previously returned word masked with 0x3FFFFFFF, unsigned-shifted right by 20, and increased by 0x14. Calls consume the next opening argument. The immediately following ordinary call result becomes the **late ordinary result** carried across the back edge. The newly loaded word, unsigned-shifted right by 22 and then left by 28, supplies a subsequent argument.

**Tail and back edge.** Clear a derived four-times destination with a 32-bit zero store. Later calls produce a tail word. Publish four times it through the direct-clear base’s selector. Calls consume its four-times value and its left-by-30 value.

Capture a final fresh selector from the direct-clear base plus one. Through that captured selector, publish the tail word masked with 0x3FFFFFFF and shifted right by 20. Further calls establish the repeated-iteration target basis. Reset the read seed to zero and establish the next opening stored word as four times the retained late ordinary result.

The captured selector becomes the next word-store basis; the direct-clear base becomes the next selector basis. The cycle has no represented exit.

## Side effects

Direct effects are ordered eight-bit and 32-bit accesses, indirect calls, one explicit global capture, and potentially indefinite execution.

No allocation, release, logging, file access, synchronization, or error-reporting operation is directly identified. Dependencies may perform such operations.

Ownership, lifetimes, atomicity, volatility, concurrency safety, and reentrancy are **documented_only**. Passing or storing a word establishes neither ownership transfer nor borrowing or release obligations. No dependency is assumed to preserve globals or memory.

## Dependencies

**F-000000000001** denotes the unresolved indirect dependency family, not one proven shared implementation.

Calls consume explicit inputs, loaded words, scaled results, paired components, captured selectors, and auxiliary execution state. Their results influence addresses, stores, branch conditions, and carried state.

The opening call uses an incoming execution-state basis plus 0xFFE. Other calls use represented bases and several displacements. The two loop-transition tables and the conditional-path description identify known target constructions; unresolved dependency identity does not erase those address distinctions.

Ultimate implementations, calling conventions, auxiliary-output contracts, preservation rules, ownership, failure behavior, and status effects remain **documented_only**. No equivalence between different represented target addresses is assumed.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Delayed payload store:** a nonreturning opening call prevents the payload store at context plus 0x14.

2. **Scaled condition:** under 32-bit truncation, 0x40000000 shifted left by two becomes zero and takes a scaled condition’s zero path.

3. **Byte selection:** selector 0xFF selects address 0x110. Publishing 0x1234 stores byte 0x34.

4. **Pair separation:** first preparation-pair components lower two and upper three produce a store at 0x34 containing 0x1800. The later upper-component shift by 12 concerns a different pair.

5. **Fresh selectors:** if calls change a selector from three to nine, a later fresh selector operation uses destination 0x1A, not 0x14.

6. **Cross-stage argument:** if the double-store destination-producing result is three, its retained four-times value is 12 and the later cross-stage call argument is 0xC0000000. With selector-anchor result five, that call occurs between stores of 20 at 0x64 and 0x28; five does not replace the earlier argument’s basis.

7. **Intermediate target transition:** if overflow permits repetition, the first body-opening call targets represented address 0x0882DB73; the next targets 0x0882DC25. Identical unresolved callee behavior is not required.

8. **Opening read transition:** captured global 0xFFC00000 gives first opening read address 0x413. Later opening reads use 0x14, without requiring the loaded word to be zero.

9. **Distinct final bases:** entry result two gives first opening word-store address 0x1C. Selector-anchor result three gives first opening selector-read address 0x31. The first opening call separately uses target 0x0882DCA5.

10. **Final back edge:** a direct-clear-producing result of one gives base 0x40000000. The next opening selector read is at 0x40000001. Final captured selector nine instead gives next word-store address 0x1D. The repeated opening call uses target 0x0882E41D.

11. **Late-result carry:** late ordinary result one produces next opening stored word four and next mid-cycle carried argument 0x10000000.

12. **Masked read and noncompletion:** relevant return value 0xFFF00000 gives masked index 0x3FF and read address 0x413. Its loaded word supplies the later shifted argument. Successful accesses and returning dependencies do not permit normal completion after that iteration.

## Uncertainties

The following remain **documented_only**: domain intent; authoritative ABI; auxiliary-output semantics; application interpretation of paired returns; overflow-status production and evolution; ultimate dependency implementations; ownership; endianness; alignment and fault behavior; address mapping; hardware-register interpretation; and the significance of an annotation concerning removed unreachable material.

The arithmetic model is conditional. No runtime evidence establishes valid mappings for low selected destinations, scaled addresses, or represented indirect targets. Whether distinct target addresses ultimately reach equivalent implementations is unresolved.

## Evidence

Established static evidence includes access widths, explicit offsets and scaling, call/result relationships, conditional paths, intermediate-loop resets, the global capture, and the unconditional final back edge.

The intermediate loop’s pre-entry and tail basis assignments establish its two opening targets. The corresponding final-cycle assignments establish a separate seventh carried role and its first-versus-repeated target transition.

The four-times value retained before the double-store preparation group survives to the call between the selector-anchor stores, where it is shifted left by 28. This establishes the cross-stage argument independently of the selector-anchor result.

The intermediate reset establishes the initial zero late-result state; the later capture and back-edge survival establish subsequent nonconstant use. Application intent remains inferred or unknown. No dependency resolution, runtime execution, or tests have been performed.
