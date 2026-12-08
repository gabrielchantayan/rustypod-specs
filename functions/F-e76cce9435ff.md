<!-- Trusted provenance: F-e76cce9435ff; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e76cce9435ff

## Purpose

F-e76cce9435ff specifies a stateful operation that interleaves dependency calls with byte writes, 32-bit word accesses, field extraction, and propagation of captured values between computed addresses. Its application-level purpose is not established.

The represented terminal control flow is an unconditional loop, not a normal return. This is therefore a **conditional, ordered trace contract**: each later effect depends on execution reaching it, dependencies returning, and the required memory accesses succeeding.

Compact-state or encoded-reference manipulation is plausible inferred intent, not required behavior. Warnings accompanying the supplied representation limit confidence in its correspondence to executable control flow.

## Interface

### Inputs

The explicit input is one opaque 32-bit value. It is forwarded to the first indirect dependency without represented validation or direct dereference.

Ambient inputs include:

- An unsigned 32-bit seed.
- A second unsigned 32-bit value used to address the first byte write.
- An ambient address used for early byte-field writes.
- An opaque 32-bit value temporarily stored in memory.
- An incoming control-flow address used to select the initial indirect target.
- Two incoming stack-resident 32-bit values, consumed at different times.
- A further stack slot that is initialized and subsequently exposed by address.
- An additional signed register result attributed to a late dependency call.
- Existing memory contents and dependency results.

These observations do not establish a complete calling convention or any relationship between the explicit argument and ambient inputs.

### Outputs and representation

No normal return or return value is represented. Outputs are memory mutations and dependency interactions.

Direct pointer-based accesses use 8-bit bytes and 32-bit words. Computed addresses use represented 32-bit quantities. Several dependency results are represented as 64-bit values whose low and high 32-bit portions are used separately; whether these are genuine wide returns remains unresolved.

Unsigned 32-bit arithmetic wraps modulo 2³². Unsigned right shifts are logical. Signed multiplication, signed left shifts, and conversions from unsigned to signed quantities also occur. Their overflow and conversion semantics are not independently established. In particular, assigning a signed shift result to an unsigned destination does not make the preceding shift unsigned.

Byte writes retain an 8-bit representation. Character signedness and promotion are unresolved for the character-valued dependency result that is shifted before storage.

Offsets such as 20, 36, 52, and 116 are observable displacements, not proof of an object layout. Endianness, alignment requirements, allocation boundaries, and valid address ranges are unknown.

An expression associated with absolute address 60 is converted to unsigned 32 bits. Its underlying declaration and access width are unavailable; an exactly 32-bit global read is not established.

### Preconditions and failures

Continuation requires accessible memory, callable dependency targets with compatible execution conventions, and returning dependencies. No validation of these conditions is represented. Absolute low addresses and zero-derived addresses receive no special rejection.

No error result, rollback, recovery branch, or exception translation is represented. A failure may interrupt execution after partial mutation. Its concrete manifestation is documented_only.

## Behavior

### Ordering and selector semantics

A **selected-byte write using a base** consists of an unsigned byte read at base plus 1, followed by a byte write at the captured selector plus 17. Its destination is therefore address 17–272 inclusive.

Every such operation rereads the selector unless a retained snapshot is explicitly identified. A dependency between operations may change the selector, destination memory, or other ambient state. A captured value is not automatically refreshed when its original location changes.

The phases below preserve direct memory ordering and significant capture relationships. Summarized call groups do not imply interchangeable targets, signatures, or effects, and are not a complete dependency ABI trace.

### Initial bytes and scaled-seed fields

The seed shifted right by 4 is captured before the first call. The explicit input is passed to the initial indirect target, followed by four more indirect calls.

Two byte stores then occur, in order:

1. The seed’s low byte is stored at 17 plus the second ambient unsigned value shifted right by 22.
2. The captured seed-shift value’s low byte is stored at seed plus 13.

After further calls, four phases use seed multiples 2, 4, 8, and 16. Each phase first writes the scaled seed’s low byte, then stores a dependency result shifted left by 2 at scaled seed plus 52. After intervening calls, the scaled byte is written again and the word is replaced with the high 32 bits of an apparent wide result. That result’s signed low portion, shifted left by 2, is forwarded.

For scales 2, 4, and 8, both byte stores directly target the ambient byte-field address plus 1; these are not selected-byte operations. At scale 16, the first does likewise, but the second targets absolute address 1.

One intervening call receives the seed masked with 0x7FFFFFFF and shifted right by 29. This argument is 0–3, not the unmasked seed’s top three bits.

### Temporary state and paired fields

A dependency-derived index selects sixteen times that index plus 20. The opaque ambient value is stored there. After calls, zero replaces it at the same captured-index address.

A later unsigned result supplies two bases: four times the result, calculated unsigned, and the result masked with 0x3FFFFFFF then shifted right by 20.

For each base, execution stores the base itself at base plus 36, then the earlier index shifted left by 5 at base plus 20. Calls separate the two pairs.

An apparent unsigned 64-bit result determines retention of the first base. The base is retained if the result’s low 30 bits are zero; otherwise it becomes zero. The wide result’s high word is forwarded, and a later call receives the retained base shifted right by 5.

### Seed-derived selection and block reads

The captured seed-shift value multiplied by 2²¹ supplies a selected-byte base. The first selected-byte write emits the second base above; only its low byte is stored. Three later selected-byte writes emit zero, with calls between them.

A dependency result supplies two arguments shifted left by 5 and a third shifted left by 2. Its signed value shifted left by 4 is retained. The captured seed-shift value is also placed in the stack slot whose address is exposed later.

The block address is the captured seed-shift value masked with 0x7FF, then shifted left by 16. After calls, word reads occur at block offsets **8, 16, and 0**, in that order.

The signed offset-0 word multiplied by 1024 becomes a selected-byte base. The captured offset-8 word supplies first its low byte and, after calls, the low byte of its logical right shift by 22. Each operation rereads the selector.

The retained signed shifted result undergoes a signed left shift by 21. Only afterward is the result assigned to an unsigned quantity and shifted right by 27. Under a 32-bit bit-vector interpretation, this extracts bits 6–10 of the retained value, yielding 0–31. This interpretation remains conditional on the signed-shift uncertainty.

The extraction selects a direct byte destination at extraction plus 3, is emitted through the current selected-byte base, and is doubled to form the next selected-byte base. The direct byte value comes from a character-valued dependency result shifted left by 2.

The captured offset-16 word shifted right by 5 supplies subsequent scaled arguments.

### Stack capture and distinct absolute selectors

After selected-byte zero writes and intervening calls, the first incoming stack value is captured. Another selected-byte zero write and further calls occur before that capture is used.

Execution then reads and retains the byte at absolute address 1 as the **first absolute selector snapshot**. At snapshot plus 17, it stores bits 27–31 of the captured first stack value. This does not reread the first stack location.

After another call group, the second incoming stack value supplies a low-byte store. This operation rereads the selector at absolute address 1 and may therefore select a different destination.

The first absolute selector snapshot remains independently significant. A dependency receives the snapshot, twice the snapshot, the snapshot again, and four times the snapshot. A later base is that snapshot masked with 0x3FFFFF and multiplied by 32. Because the snapshot is an unsigned byte, this base is 0–8160. Neither use substitutes the selector reread associated with the second stack value.

### Cross-reference stores and captured propagation

Another base is formed from an earlier shifted block-derived quantity masked with 0x3FFFFF and multiplied by 32. It supplies selected-byte zero writes between calls.

A later selector read from this base is retained as the **cross-reference selector**, followed by zero at selector plus 17. It is distinct from the first absolute selector snapshot.

After calls, consecutive word stores place:

- The cross-reference selector at four times a dependency-derived index plus the base derived from the first absolute selector.
- That base at four times the cross-reference selector plus 20.

Further calls precede another store of the cross-reference selector at a new dependency-indexed address scaled by 4 plus 20.

For a subsequent index, execution stores four times the index at sixteen times the index plus 20, then immediately reads the word at four times the index plus 20. These expressions may alias. After calls, the captured word shifted right by 22 and then left by 2 is stored at another dependency-indexed offset-20 destination.

Additional phases store four times a captured index at its sixteen-times-index offset-20 address, then propagate the captured scaled value to a later dependency-indexed offset-20 destination.

### Offset-36 clearing and offset-116 propagation

The cross-reference selector multiplied by 2²¹ supplies a base. Execution clears its offset-36 word, then reads its offset-116 word as a second base.

After calls, the second base’s offset-36 word is cleared. Its offset-116 word is then read and passed to a dependency.

An apparent wide result supplies a high-word index selecting four times that index plus 20. The stored value is a previously captured index shifted left by 23. The low word is forwarded separately. After calls, another dependency-indexed word receives the same captured shifted value.

Selected-byte operations subsequently emit shifted-result low bytes, masked extractions, and zero. A new selector base is twice an unsigned result masked with 0x3FFFFFFF and shifted right by 21.

### Stack exposure and identified dependency

Two calls receive the address of the stack slot initialized with the seed shifted right by 4. One receives two zero arguments alongside the address; the other receives two copies of a captured scaled result alongside it. No established contract says whether either dependency reads, modifies, or retains that address.

Further scaled-index word propagation and selected-byte writes follow. A retained extraction from an unsigned result masked with 0x3FFFFFFF and shifted right by 26 is shifted left by 10, then right by 7.

F-de87e5a99b91 receives three copies of the resulting value. The extraction is 0–15, so each argument is a multiple of 8 from 0 through 120. These particular shifts do not overflow.

After further calls, an apparent wide result supplies a low word stored first at the common argument plus 116, then at another dependency-indexed address scaled by 4 plus 116. Its signed high portion shifted left by 3 supplies subsequent arguments.

A later unsigned result masked with 0x3FFFFFFF and shifted right by 5 is stored at two offset-20 destinations separated by calls. The same masked result shifted right by 6 supplies the base for two selected-byte writes.

### Global snapshot and late word transitions

The address-60-associated expression is converted to an unsigned 32-bit **global snapshot**. It is stored at four times an earlier retained wide-result low word shifted right by 7, plus 20. Calls intervene before the same destination receives the same snapshot again. The second store does not reevaluate the global expression.

The following transitions are order-sensitive:

1. **Primary word capture.** A new index supplies a store of four times itself at sixteen times itself plus 20, immediately followed by a read at four times itself plus 20. This read captures the **primary late word**. A signed left shift of the index by 26 is captured into an unsigned quantity. After calls, the original sixteen-times-index destination is rewritten with the original four-times-index value.

2. **Second word capture.** Another index supplies the same store/read pattern. After calls, this second captured word shifted right by 8 is stored at its captured four-times-index address plus 20. No reread supplies the shifted value.

3. **Captured-index rewrites.** Another index supplies the sixteen-times-index store; after calls using the primary late word shifted right by 16, its four-times-index address plus 20 receives four times that captured index. A following phase writes and later rewrites a different sixteen-times-index destination using its captured four-times-index value.

4. **Primary-word-derived base.** A new sixteen-times-index store precedes retention of eight times the primary late word shifted right by 8. After calls, this base plus 20 receives the captured four-times-index value. A later sixteen-times-index store and further calls precede a store of the base itself at base plus 20.

5. **Additional register result.** A signed register result attributed to a dependency is multiplied by 2²⁴ and stored at that result multiplied by 2²⁶ plus 20. After calls, the captured scaled value is propagated to another dependency-indexed offset-20 destination. Signed-arithmetic uncertainty applies.

6. **Final propagation.** Further sixteen-times-index stores propagate captured four-times-index values to later four-times-index destinations. One later destination instead receives the primary late word shifted right by 24. A final captured sixteen-times-index destination first receives four times its index, then, after calls, sixteen times that same index.

The unsigned quantity obtained from the first signed left shift is progressively shifted right by 7 for later arguments. The primary late word also supplies arguments shifted right by 16 and 23.

Immediate reads observe preceding stores when addresses alias, assuming ordinary memory without external interference. Later stores based on captured words do not automatically reflect dependency mutations.

### Final bytes and terminal loop

A captured four-times-index value masked with 0x7FFFFFFF and shifted right by 7 supplies a selected-byte base. Calls separate writes containing a result shifted left by 2, a masked extraction shifted right by 20, and zero. A further zero write follows another call group.

A newer result shifted left by 2 supplies a direct byte write at 28 plus the primary late word’s top byte shifted right by 7. The direct destination is therefore address 28 or 29. That captured shifted result multiplied by 1024 supplies the fixed selector base used immediately before and throughout the loop, subject to signed-address arithmetic uncertainty.

Before loop entry, another unsigned result is masked with 0x3FFFFFFF and shifted right by 25, yielding 0–31. A dependency receives twice that value.

Each iteration calls dependencies using a carried result and the carried unsigned value shifted right by 8, performs a selected-byte zero write using the fixed base, makes further calls, and replaces the carried values using a new signed result shifted left by 2 and by 26 respectively.

The first right-shift-by-8 argument is zero. Later arguments depend on the signed-shift interpretation and need not be zero. The base remains fixed, but the selector byte is reread for every write. No exit or iteration bound is represented.

## Side effects

Direct effects include byte and word mutations at ambient, computed, dependency-derived, and absolute low addresses. Dependencies receive the explicit input, captured values, loaded words, repeated arguments, and an exposed stack address.

No direct allocation or release is identified. Ownership transfer, retention permission, release obligations, and lifetime guarantees are not established for the explicit input, referenced memory, or stack slot.

Dependency effects are unknown. No preservation of globals, selectors, stack-resident inputs, or referenced memory is assumed. No atomicity, concurrency, or reentrancy guarantee is established.

## Dependencies

| Dependency | Established interaction | Unresolved behavior |
|---|---|---|
| F-de87e5a99b91 | One call with three equal 32-bit arguments, each a multiple of 8 in 0–120. | Meaning, effects, ownership, preservation, and return behavior. |
| Unresolved indirect dependencies | Ordered calls involving captured values, selectors, words, stack addresses, and apparent byte, word, or wide results. | Identities, signatures, target validity, result conventions, effects, and termination. |
| Unresolved fixed-target dependency | One call with two zeros and a shifted result. | Identity, signature, effects, and termination. |

No additional opaque function IDs are supplied. None are invented.

## Acceptance examples

These are conditional static criteria, not executed tests. Calls must return and relevant accesses must succeed.

1. **Initial byte values.** A seed of 0x12345678 produces initial stored bytes 0x78 and 0x67, in that order, at their respective computed destinations.

2. **Fresh selection.** A selector read of 9 selects address 26. If an intervening dependency changes that selector to 12, the next selected-byte operation selects address 29.

3. **Retention boundary.** A relevant wide-result low word of 0x40000000 preserves the retained base because its low 30 bits are zero. A low word of 1 causes the retained value to become zero.

4. **Block access order.** If the captured seed shifted right by 4 is 0x1234, the block address is 0x02340000. Reads occur at offsets 8, 16, and 0.

5. **Qualified signed extraction.** Under 32-bit bit-vector interpretation, a retained value of 0x10 shifted left by 21 becomes 0x02000000. Its unsigned right shift by 27 is **0**, selecting direct address **3** and doubled selector base **0**. A retained value of 0x40 instead becomes 0x08000000 and yields extraction **1**, direct address **4**, and doubled base **2**. Neither case resolves signed-language shift semantics.

6. **Stack and selector snapshots.** If the first stack value is captured as 0xF8000000, later changes to its original slot do not replace the emitted value 31. If the first absolute selector snapshot is 9 and the second selector read is 12, the two stores target addresses 26 and 29. Later arguments remain 9, 18, 9, and 36, and the snapshot-derived base remains 288.

7. **Immediate aliasing.** For an index of zero in a store/read pair, both addresses equal 20. The immediate read observes the preceding zero word store, assuming ordinary memory without external interference.

8. **Global snapshot reuse.** If conversion of the address-60-associated expression yields 0x89ABCDEF, both stores use that snapshot despite intervening changes to the global. This does not establish the global’s access width.

9. **Loop entry.** With an initial carried extraction of 31, the first loop right-shift-by-8 argument is zero. If calls continue returning and accesses succeed, the loop has no represented normal completion.

## Uncertainties

The following remain documented_only:

- Application purpose, actual calling convention, and required ambient initialization.
- Executable validity of recovered control flow and omitted regions.
- Dependency identities, signatures, preservation, ownership, and termination.
- Signed overflow, signed shifts, unsigned-to-signed conversions, and character signedness.
- The address-60-associated global’s declaration and underlying access width.
- Endianness, alignment, memory mapping, fault behavior, and low-address meaning.
- Whether apparent wide results are genuine 64-bit returns.
- Whether exposed stack addresses are read, modified, or retained.
- Whether execution reaches the terminal loop.

Summarized call groups do not establish a complete dependency-by-dependency ABI trace.

## Evidence

**Established static evidence:** the supplied representation supports the explicit argument width, ambient inputs, ordered direct memory transitions, capture timing, distinct selector snapshots, signed operand in the extraction, converted global snapshot reuse, stack-address exposure, identified dependency invocation, and unconditional terminal loop.

**Arithmetic deduction:** under the explicitly conditional 32-bit bit-vector model, the left-21/right-27 extraction selects bits 6–10. Consequently, retained values 0x10 and 0x40 produce 0 and 1 respectively.

**Inferred intent:** compact-state or encoded-reference manipulation is plausible but unproven.

**Evidence limits:** the supplied representation reports invalid instruction data, removed unreachable regions, and overlapping globals. No independent implementation inspection, runtime execution, or tests have been performed.
