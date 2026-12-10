<!-- Trusted provenance: F-b004c7d9baf0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b004c7d9baf0

## Purpose

F-b004c7d9baf0 performs an ordered population of indirect dependency calls, transforms acquired bit patterns, and then mutates memory through fixed, scaled, and memory-derived addresses. Its final two explicit memory stores precede an unresolved four-argument transfer.

No application-level purpose is established. Repeated offsets, constants, and linked accesses do not establish a particular data structure, allocation protocol, or device interface.

This contract distinguishes:

- **Established static evidence:** operations, conversions, access types, and reference order explicitly represented in the supplied body.
- **[INFERENCE]:** consequences requiring a stated arithmetic or memory interpretation.
- **documented_only:** unresolved behavior for which this contract supplies no executable guarantee.

All effects are conditional on execution reaching them. A nonreturning dependency, invalid access, or environment-specific memory effect can prevent later operations.

## Interface

### Explicit inputs and result

The represented interface accepts three 32-bit quantities and exposes no explicit return value.

| Input | Established use |
|---|---|
| First | Passed unchanged to the opening indirect dependency. |
| Second | No explicit use in the represented body. |
| Third | Interpreted as unsigned and logically shifted right by three before subsequent displayed uses. |

The reduced third input ranges from zero through 0x1FFFFFFF. Its original lowest three bits do not affect expressions derived from that reduction.

Implicit inputs include an incoming unsigned 32-bit register quantity, incoming control-flow state, dependency results, additional register outputs, and memory contents. The opening destination depends on incoming control-flow state plus 0xFFE; its second explicit argument is the incoming register quantity logically shifted right by two.

The final transfer receives four explicit 32-bit quantities:

1. 0x72.
2. **Final data**, captured late from offset 0x64 of a memory-derived base.
3. A saved word acquired earlier from offset 0x14 of the doubled linked base defined below.
4. A separately captured word from offset 0x74 of the same base that supplied Final data.

Captured arguments are not reread after the final stores. Whether the final destination returns is **documented_only**.

### Preconditions, ownership, and errors

Every reached dependency requires a callable destination. Every reached memory operation requires an address valid for its actual access type and width. No represented validation establishes either condition.

No pointer provenance, object extent, ownership transfer, allocation, retention, release, or lifetime protocol is established. Unknown dependencies must not be assumed to preserve memory, globals, registers, or resources.

No status result, error classification, rollback, or partial-completion report is represented.

## Behavior

### Widths, arithmetic, and layout limits

Explicitly typed indirect memory accesses establish 8-, 16-, or 32-bit operations. Explicit byte acquisitions used numerically are zero-extended where represented as unsigned bytes. Byte and halfword destinations retain eight and sixteen bits respectively.

**Named globals require a separate rule.** Their declarations are absent. A conversion applied to an acquired global establishes the resulting expression width, not the global’s storage width, signedness, or load width. Likewise, narrowing an assignment value does not establish the destination global’s width.

Consequently, the following named fixed-address references are described as acquisitions or assignments, not unconditionally as byte or word accesses:

| Address or role | Established expression-level behavior | Not established |
|---|---|---|
| 0x05 | Acquisition converted to unsigned 32 bits | Eight-bit load, zero-extension from a byte, or range 0–255 |
| 0x01 | Assignment value explicitly reduced to eight bits | Destination storage width |
| 0x54 | Assignment expression derived from twice a captured word | Destination storage width or signedness |
| 0x15 | Assignment value explicitly reduced to eight bits | Destination storage width |
| 0x60 | Assignment of numeric value 0x20 | Destination storage width |
| 0xA9 | Acquisition captured as a 32-bit quantity | Source load width or extension behavior |
| 0x67 | Assignment of an eight-bit-reduced value; three later acquisitions | Global storage width, signedness, or acquisition widths |
| 0x21 | Assignment from the first later 0x67 acquisition | Source and destination storage widths or conversion details |
| 0x3A | Assignment of a character-converted, scaled expression | Destination width and character signedness |
| Repeated-region global base | Acquisition captured in a signed 32-bit quantity | Global storage width or source signedness |

These qualifications apply even when the named address coincides with an explicitly typed computed access.

Composite dependency results have low and high 32-bit portions. Unsigned shifts of a complete 64-bit result by 34, 36, or 44 correspond to shifting its high word right by 2, 4, or 12.

**[INFERENCE]:** Arithmetic examples use 32-bit bit-vector arithmetic, discarding overflow above bit 31. Several represented expressions instead have signed operands; portable signed-overflow semantics and exact target address arithmetic remain unresolved.

Offsets are addressable-byte offsets. Recurring offsets identify locations, not declared structures. An explicit byte store at offset 0x15 overlaps an explicit word beginning at offset 0x14. Endianness, alignment requirements, and atomicity are **documented_only**.

### Dependency-driven phase

The opening dependency receives the first input and the incoming register quantity shifted right by two. Two calls follow, with the latter supplying a composite result. The next call receives that result’s low word shifted left by eight, its high word, and the reduced third input.

Two intervening calls precede a call receiving the reduced input masked to 22 bits and shifted left by eight. Two further calls precede a call receiving a returned word shifted left by fifteen and the reduced input shifted right by two.

The remaining straight-line population combines returned words, composite-result slices, additional register outputs, explicit zeros, and saved intermediates. Masks and shifts select or reposition fields. No visible branch classifies an error-like result before further processing.

Calls with no displayed arguments may still consume ambient machine state. Calls whose displayed results are unused may still have effects. Neither category is dispensable.

The exhaustive call trace and complete register contracts are **documented_only** here; no conventional algorithm is substituted for them.

### Entry into direct mutation

The following names identify captured values, not object types:

- **High base:** a returned word multiplied by 2²⁵.
- **Second high base:** another returned low word shifted left by 25.
- **Selector:** a returned word shifted left by eight, masked to fifteen bits, then logically shifted right by six.
- **Doubled selector:** twice Selector.
- **Aligned value:** an earlier returned word shifted left by eight.
- **Terminal pair:** the last composite result before explicit memory mutation.

Under bit-vector arithmetic, Selector is four times its source’s low seven bits: 0–508. Doubled selector ranges from 0–1,016.

The opening mutations store Second high base as a word at Terminal pair’s high-word offset 0x14, then its high word’s low byte at Second high base offset 9. A word store at offset 0x54 from 256 times Terminal pair’s low word contains High base. A second byte store at Second high base offset 9 contains Second high base’s low byte, zero under bit-vector arithmetic.

A word clear at High base offset 0x14 precedes an explicit unsigned-byte acquisition at offset 5. After a word clear at Doubled selector offset 0x14, the acquired byte is zero-extended into a word store at High base offset 0x34. High base offset 0x14 is then captured. Another Doubled selector offset-0x14 clear precedes two byte stores of that capture’s low byte at Doubled selector offset 0x15.

**[INFERENCE]:** With stable ordinary memory, conventional nonwrapping access ranges, and no external modification, the captured cleared word is zero. Device-memory or externally changing behavior does not support an unconditional zero guarantee.

### Fixed-global acquisition and linked updates

The named global at address 5 is acquired and converted to unsigned 32 bits. Call the resulting value **Fixed-derived base**. It is not established to be byte-sized or zero-extended from a byte.

The next named assignment, at address 1, receives Doubled selector reduced to eight bits. Subsequent explicit byte stores place Selector’s low byte at Fixed-derived base offset 0x15 and Aligned value’s low byte at High base offset 0x11. Aligned value is stored as a word at offset 0x54 from the captured cleared word; High base offset 0x11 is then cleared.

The word at Fixed-derived base offset 0x54 is captured before that field is replaced with the captured cleared word. Call this capture **Previous field**.

Linked updates follow words at High base offset 0x74 and Doubled selector offset 0x74. One assignment separately references the latter field for destination selection and stored data. Both references matter; their within-expression evaluation order is unresolved.

Repeated effects include self-value word stores at Previous field offset 0x24 and low-byte stores at offset 9 of the base obtained through High base offset 0x74.

Two named fixed assignments have established positions:

- A word store at Doubled selector offset 0x14 contains an earlier returned word shifted left by 26. The named assignment at 0x54 then uses twice Previous field. Two subsequent word stores at Doubled selector offset 0x14 contain unshifted Previous field.
- Two byte stores at Doubled selector offset 0x15 contain the low byte of four times Previous field. The named assignment at 0x15 then receives Doubled selector reduced to eight bits, before the next scaled offset-0x54 word store.

Neither named assignment has an established destination width. Computed destinations may alias their storage.

The subsequent linked region scales captured words by two, four, and eight, follows offset-0x64 and offset-0x74 fields, and forwards words and truncated address-derived bytes. Explicit byte acquisitions at derived offset 5 occur separately across intervening mutations; equality cannot be assumed.

A later such byte acquisition selects an offset-0x74 word. Twice that word becomes **Doubled linked base**; four times it becomes **Constant base**. Both are saved calculated values.

### Constants and repeated updates

The selected word supplies destinations for three explicit stores of numeric 0x3A: an eight-bit store at four times the word, a sixteen-bit store at eight times the word, and a 32-bit store at Constant base offset 0x20.

**Adjusted base** is four times Previous field minus decimal 150. **Working base** is four times Adjusted base.

Working base offset 0x20 receives four ordered word stores: 0x20, 0x2F, a freshly acquired and zero-extended byte from Working base offset 4, then 0x20 again. Intermediate stores remain observable events.

The repeated-region global is acquired into a signed 32-bit capture **before** the named assignment of 0x20 at address 0x60. Call the capture **Global base**. Neither global’s storage width is established. If their actual storage overlaps, the assignment may modify memory without changing the saved Global base.

The initial update group has word, byte, byte, word order:

- Constant base to offset 0x54 from eight times Previous field.
- Working base’s low byte to Global base offset 0x19.
- Global base’s low byte to Working base offset 0x11.
- Eight times Previous field to Global base offset 0x34.

Subsequent groups retain that order but substitute eight times Adjusted base for eight times Previous field. Global base is not reacquired between groups.

This is a fixed straight-line repetition, not an established variable-length traversal. Exact repetition multiplicity is not enumerated in this contract and remains **documented_only** at that granularity.

### Late global references and three acquisitions at 0x67

After the repeated region, the named global at 0xA9 is acquired into a 32-bit capture, followed by an explicit word acquisition at Constant base offset 0x74.

The named assignment at 0x3A uses eight times a character conversion of Adjusted base, plus 0x30. The conversion to a character occurs before scaling. Character signedness and destination conversion are unresolved; this is not unconditionally an eight-bit store of the complete expression.

Words are then saved from Doubled linked base offset 0x14 and Working base offset 4. Explicit byte writes affect offsets 0x0D, 8, and 9, including 0x6C at Working base offset 8. A self-value word store follows at Doubled linked base offset 0x54.

The next reference order is established:

1. The saved 0xA9 capture, reduced to eight bits, is assigned to the named global at 0x67.
2. A word is acquired at Doubled linked base offset 0x44.
3. The named global at 0x67 is acquired and assigned to the named global at 0x21.

These are global references with unspecified storage widths, not established byte accesses.

Computed writes then affect Working base offset 0x10, Global base offset 0x54, and Doubled linked base offset 1. The last is an explicit byte store derived from shifting the acquired signed word right by Working base’s low eight bits. Negative-value and large-count behavior are **documented_only**.

Another word store replaces Global base offset 0x54 with Working base. An acquisition at Working base offset 0x40 precedes forwarding stores at Global base offset 0x74, Working base offset 0x10, and Global base offset 0x44.

A second acquisition of the named 0x67 global supplies an explicit byte store at Working base offset 9. After a byte store at Doubled linked base offset 9 and a word store of the saved 0xA9 capture at Working base offset 0x44, the word at Working base offset 0x54 is captured. A third acquisition of the named 0x67 global supplies another explicit byte store at Working base offset 9.

Thus there are **three distinct 0x67 acquisitions**: one for the named 0x21 assignment and two for explicit byte destinations. Their source widths are unresolved. Intervening computed writes may overlap the global’s actual storage, so these acquisitions cannot unconditionally be replaced with the earlier saved value.

### Final forwarding and transfer

Later updates restore the saved Doubled linked base offset-0x14 word into its offset 0x54, acquire Working base offset 0x14, forward captured bytes, and replace Working base offset 0x44 with the captured Working base offset-0x54 word.

A word from Doubled linked base offset 4 becomes **Late base**. A halfword store of 0x65 targets twice Late base. The following word acquisition at Late base offset 0x64 supplies **Final data**. Its source is not offset 0x64 from the doubled halfword destination.

Two intervening writes target the base captured from Working base offset 0x54: its offset-0x11 byte receives the saved Working base offset-0x14 word’s low byte, and its offset-0x54 word receives decimal 100.

A fresh word from Late base offset 0x74 supplies the final fourth argument. A subsequent word from Doubled linked base offset 0x64 supplies **Final link**. An explicit byte store at Doubled linked base offset 9 receives Late base’s low byte.

The final two explicit memory mutations are 32-bit stores, in order:

- Final data at Final link + 0x54.
- Final link at twice Final data.

The unresolved transfer follows with 0x72, Final data, the saved Doubled linked base offset-0x14 word, and the saved Late base offset-0x74 word. Neither Final data nor Final link is reread.

## Side effects

Effects are nontransactional. Dependency effects precede the explicit mutation phase. Writes can target low fixed addresses, scaled addresses, and memory-derived destinations.

Repeated stores, overlaps, and acquisition-dependent addressing are significant. Comparing only final memory contents is insufficient where accesses are externally observable.

Named-global width uncertainty also limits alias analysis: an eight-bit assignment value does not prove that only one byte of memory changes.

No restoration or cleanup protocol is visible. Synchronization, reentrancy, device-memory semantics, and fault delivery are **documented_only**.

**[INFERENCE]:** Many hosted environments do not permit these low-address accesses. This does not establish invalidity in the intended address space.

## Dependencies

| Opaque ID | Role | Established information |
|---|---|---|
| F-unresolved-01 | Opening indirect destination | Two explicit 32-bit arguments; destination depends on incoming control-flow state |
| F-unresolved-02 | Remaining pre-mutation dependency population | Multiple occurrences with varying displayed arguments and results; not necessarily one target |
| F-unresolved-03 | Final unresolved destination | Four explicit 32-bit arguments after the final two word stores |

These handles assert roles, not target equality, full prototypes, preservation guarantees, ownership, or recursion.

## Acceptance examples

These are conditional static obligations, not runtime observations.

1. **Input reduction.** Third inputs 0–7 reduce to zero; 8–15 reduce to one. Input 0xFFFFFFFF reduces to 0x1FFFFFFF; masking that result to 22 bits and shifting left by eight gives 0x3FFFFF00.

2. **Selector boundary.** A selector source whose low seven bits are 0x7F produces Selector 508 and Doubled selector 1,016 under bit-vector arithmetic.

3. **Address-5 conversion.** If conversion of the address-5 global yields 0x1234, Fixed-derived base is 0x1234. The contract must not truncate it to 0x34 merely because the address is low or a later destination is byte-sized.

4. **Named 0x54 assignment.** If Previous field is 0x12345678, the assignment expression is 0x2468ACF0 under bit-vector arithmetic. It occurs before the two subsequent unshifted-value word stores. A four-byte destination effect requires an additional global-width premise.

5. **Named 0x15 assignment.** With Selector 508, its explicitly narrowed assignment value is 0xF8. The assignment follows both computed offset-0x15 byte stores. The number of bytes modified by the named assignment remains unresolved.

6. **Global capture ordering.** If the repeated-region global’s actual storage overlaps the 0x60 assignment, addressing still uses the earlier 32-bit capture. Neither reference’s storage width follows from this ordering.

7. **Changing 0x67.** If the second and third 0x67 acquisitions produce values with different low bytes, the corresponding Working base offset-9 byte stores use those respective low bytes. No eight-bit source-load premise is required.

8. **Final forwarding roles.** If Final data is 0x1000 and Final link is 0x3000, the penultimate explicit store writes 0x1000 at 0x3054; the last writes 0x3000 at 0x2000. The final second argument remains 0x1000.

9. **Aliased final destinations.** If valid addresses satisfy Final link + 0x54 = twice Final data, that word location receives Final data and then Final link. With stable ordinary-memory semantics, its final value is Final link.

10. **Interrupted execution.** If an early dependency does not return, subsequent mutations and the final transfer need not occur.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid callers, and interface completeness.
- Complete dependency trace, identities, register contracts, and effects.
- Repetition multiplicity not enumerated here.
- Named-global declarations, storage widths, signedness, and conversion-dependent acquisition or assignment effects.
- Address validity, alignment, endianness, atomicity, and target arithmetic.
- Signed overflow, character signedness, signed right shifts, and large shift counts.
- Memory versus device interpretation, concurrency, ownership, and resource lifetimes.
- Final destination, termination, and return behavior.

The variable-shift count comes from Working base’s low eight bits, not a fresh memory byte.

Final data and Final link have established, distinct roles. Width uncertainty for named globals does not justify swapping those roles or weakening the explicitly typed final stores.

## Evidence

The supplied static body supports the represented dependency order, explicit indirect-access widths, arithmetic conversions, saved-value dataflow, and final transfer arguments.

It separately supports the order of named fixed-address references, including the repeated-region global capture before the 0x60 assignment and the three distinct 0x67 acquisitions. It does **not** supply the declarations needed to establish those globals’ storage widths or signedness.

Explicit unsigned-byte dereferences support byte acquisition and zero-extension claims. Conversion of the named address-5 global to unsigned 32 bits does not provide equivalent evidence.

The final acquisitions establish Final data from Late base offset 0x64 and Final link from Doubled linked base offset 0x64. The explicit destinations establish the ordered stores of Final data at Final link + 0x54 and Final link at twice Final data.

Prior prose, comments, and reviewer feedback are not independent behavioral authority. No implementation access, binary inspection, runtime execution, or tests have been performed.
