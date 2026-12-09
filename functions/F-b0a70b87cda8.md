<!-- Trusted provenance: F-b0a70b87cda8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b0a70b87cda8

## Purpose

**Established static evidence:** F-b0a70b87cda8 invokes an ordered sequence of indirect dependencies, transforms their result channels, performs mixed-width memory accesses, and invokes an unresolved final target with four explicit arguments. The represented interface has no explicit parameters or returned value.

The evidence does not establish an application-level purpose, object model, string format, or device protocol. Character-valued constants and recurring offsets do not establish semantic field names.

**[INFERENCE] Intent:** Shifts and masks suggest packed-field manipulation; address chains suggest interconnected state updates. Neither interpretation is a behavioral requirement.

This contract describes the supplied static representation. Completion depends on executable targets, the entry convention, arithmetic semantics, and accessible memory. No runtime tests have been performed.

## Interface

### Inputs and outputs

Despite having no explicit parameters, execution depends on:

- Incoming machine state determining the first indirect target.
- An incoming register-carried value used in shifted arguments without visible initialization.
- Primary and secondary dependency result channels.
- Mutable fixed-address and computed-address storage.
- An unresolved final target without a visible assignment.

There is no explicit returned result. Observable outputs include dependency invocations, their unknown effects, direct memory accesses, and the final invocation.

For the final invocation, the **retained late base** is twice a loaded word identified below. The **nested base** is a later word captured at that retained base’s offset 4. The four explicit arguments are:

1. 0x72.
2. The word captured at the nested base’s offset 0x64.
3. An earlier word captured at the retained late base’s offset 0x14.
4. The word captured at the nested base’s offset 0x74, after a computed word store of decimal 100.

A return is represented afterward. The final target’s actual returning, faulting, terminating, or transferring behavior is **documented_only**.

### Widths, conversions, and layouts

| Quantity | Established treatment |
|---|---|
| Explicit byte access | 8 bits |
| Explicit halfword store | 16 bits |
| Explicit word access | 32 bits |
| Paired dependency result | Represented as 64 bits, with separately consumed 32-bit portions |
| Address-bearing arithmetic | Represented through 32-bit quantities |
| Explicit unsigned-byte widening | Zero extension to 32 bits |
| Byte narrowing | Low 8 bits retained |
| Fixed storage at 0x05 | Read followed by conversion to an unsigned 32-bit value; underlying declaration and access width absent |

The conversion of the value read at **0x05** does **not** establish an 8-bit load, an unsigned source type, or zero extension from a byte. Its captured unsigned 32-bit result subsequently serves as an address base. Without the missing declaration, that base cannot be constrained to 0–255.

Paired results may describe multiple machine result channels rather than a conventional scalar return.

Offsets establish accesses, not object layouts. Endianness, alignment, object extents, and memory-mapped behavior are **documented_only**.

Explicit unsigned 32-bit shifts discard bits above bit 31. Signed-looking shifts, multiplication, and address arithmetic do not establish safe overflow behavior for every input. Fixed-width examples below are conditional where necessary.

### Preconditions

Completion requires valid indirect targets, returning dependencies wherever continuation is needed, and accessible memory for every reached access at its required width. Low numerical addresses must be meaningful in the execution environment.

The access requirements for storage at 0x05 additionally depend on its unresolved declaration. No visible validation establishes these or the hidden entry-state requirements.

## Behavior

### Ordered dependency phase

The function begins with a long, straight-line sequence of indirect invocations. No explicit loop, conditional branch, or recovery exit is represented.

The first target depends on incoming machine state. Subsequent targets are constructed from code-related values using a recurring displacement of 0xFFE. Their contracts and equivalence are not established.

Observable argument relationships include:

- Primary results shifted left by 8.
- Shifted low portions accompanied by high portions of paired results.
- Additional shifted, masked, or duplicated values.
- Values captured across intervening invocations.
- Explicit zeros and transformations of captured zeros.
- Secondary result channels consumed without an explicit scalar-result assignment.

Some transformations shift the entire unsigned paired result before narrowing. A full-result right shift by 36 selects the high word shifted right by 4; it is not a right shift of only the low word.

An invocation displaying no arguments does not establish that all machine argument state is irrelevant. An unused result does not establish absence of effects. Retaining a captured value does not establish preservation of globals or dependency-accessible memory.

The complete invocation-by-invocation ABI and target correspondence remain **documented_only**.

### Early direct memory

The final paired dependency result supplies two immediate address calculations. Its high word supplies a base for a word store at offset 0x14. Its low word, multiplied by 256, supplies a base for a word store at offset 0x54. Between those stores, a byte is written at offset 9 from an earlier shifted-result base. That byte destination is written again afterward with another captured value.

The following labels describe captured arithmetic values, not semantic fields:

- **Shifted base:** an earlier primary result shifted left by 25.
- **Large base:** another retained primary result multiplied by 0x02000000.
- **Small field:** a result shifted left by 8, masked to 15 bits, then logically shifted right by 6.
- **Small base:** twice the small field.
- **Shifted argument:** an earlier captured primary result shifted left by 8.

Under 32-bit bit-pattern semantics, the small field ranges from 0 through 508 in steps of 4. The small base ranges from 0 through 1016 in steps of 8.

The function clears the large-base word at offset 0x14, reads an unsigned byte at offset 5, clears the small-base word at offset 0x14, and stores the captured byte as a zero-extended word at the large base’s offset 0x34. It then reloads the large-base word at offset 0x14.

That reload yields zero only if aliasing or environmental effects have not altered the relevant bytes. The function clears the small-base word again and performs two distinct identical byte stores at its offset 0x15, using the reload’s low byte.

### Early fixed storage and captured-link updates

The following fixed accesses occur in this order. Computed accesses intervene and may alias them.

| Order | Fixed access | Established value treatment |
|---|---|---|
| 1 | Read storage at 0x05 | Read value converted to unsigned 32 bits and retained as an address base; source width and signedness unresolved |
| 2 | Write 0x01 | Byte containing the small base’s low 8 bits |
| 3 | Write 0x54 | Word containing a captured link word shifted left by 1 |
| 4 | Write 0x15 | Byte containing the small base’s low 8 bits |

The read at 0x05 and its conversion precede the byte write at 0x01. Subsequent calculations use the captured conversion result, not a fresh read of 0x05. This **converted fixed-read base** is not established to be a zero-extended byte.

The **captured link word** is read at the converted fixed-read base’s offset 0x54. Before that capture, the function stores a byte at that base’s offset 0x15 and performs two byte stores at the large base’s offset 0x11, separated by a computed word store. The captured-link location is then overwritten with the earlier cleared-word reload.

The captured link word subsequently serves as both data and an address base. Updates include self-valued word stores at its offset 0x24, low-byte stores through loaded bases, and stores through words read at offset 0x74. Where the small base’s offset-0x74 location appears in both a destination chain and stored value, the evidence does not justify collapsing its reads into one stable capture.

The fixed word store at 0x54 lies between two small-base offset-0x14 stores: first a value derived from the result underlying the large base, then the captured link word. Another identical captured-link store follows.

Before the fixed byte store at 0x15, two separate byte stores at the small base’s offset 0x15 receive the low byte of four times the captured link word.

### Interconnected computed storage

Four times the captured link word becomes the **quarter base**. Accesses repeatedly use this base, the captured link word itself, and values loaded through their offsets.

The represented effects include word stores at offsets 0x14, 0x34, 0x44, and 0x54; byte stores at offsets 9, 0x0D, and 0x15; and word loads through offsets 4, 0x64, and 0x74. Captured unsigned bytes are also widened into word stores.

A base captured from the quarter base’s offset 4 supplies two distinct unsigned-byte reads at offset 5, separated by writes. The second supplies a byte-derived address whose offset-0x74 word is loaded. This capture is the **late source word**.

Twice the late source word becomes the **retained late base**, used through the final invocation. Four times that word becomes the **publication value**. These arithmetic relationships do not establish allocation, ownership, or disjoint storage.

### Constants and repeated publication

Three distinct stores use 0x3A:

- A byte at four times the late source word.
- A halfword at eight times that word.
- A word at offset 0x20 from four times that word.

Subtracting 0x96 from the quarter base produces the **adjusted arithmetic base**. Four times this adjusted base produces the **scaled base**.

At the scaled base’s offset 0x20, four word stores occur in order: 0x20, 0x2F, a freshly read unsigned byte from the scaled base’s offset 4 widened to a word, and 0x20. The byte read occurs between the second and third stores. The last store does not erase the preceding observable accesses.

The function next captures a word from fixed address **0x087FBBBC** as the **publication base**, then writes word 0x20 to fixed address **0x60**. The publication base is retained rather than reloaded during the following repetition.

A finite straight-line publication sequence follows. Each complete group contains, in order:

- A word store at an eightfold-scaled base’s offset 0x54, containing the publication value.
- A byte store at the publication base’s offset 0x19, containing the scaled base’s low byte.
- A byte store at the scaled base’s offset 0x11, containing the publication base’s low byte.
- A word store at the publication base’s offset 0x34, containing the eightfold-scaled base.

The first group scales the captured link word by eight. Subsequent groups scale the adjusted arithmetic base by eight. These accesses must not be reduced to final-state assignments or interpreted as an unbounded loop. The exact repetition tally is **documented_only** in this contract.

### Late fixed storage and fresh reads

After publication, the function reads a **32-bit word at 0xA9**, then a word at the publication value’s offset 0x74.

It next writes a byte at fixed address **0x3A**. The stored value is eight times the adjusted arithmetic base plus 0x30, narrowed to eight bits—not the constant 0x3A.

The function captures the **retained early word** from the retained late base’s offset 0x14 and another word from the scaled base’s offset 4. Subsequent computed stores include byte 0x6C at the scaled base’s offset 8 and the retained late base as a word at its own offset 0x54.

The late fixed-byte accesses have these ordering constraints:

1. The low byte of the word captured at 0xA9 is written to **0x67**.
2. A signed 32-bit word is read at the retained late base’s offset 0x44.
3. A byte is read from **0x67** and written to **0x21**.
4. After intervening computed accesses, **0x67** is read again for a byte store at the scaled base’s offset 9.
5. After further computed accesses, **0x67** is read a third time for another byte store at that computed destination.

All three reads at 0x67 are separate. The intervening word read may have environment-specific effects, and computed writes may alias 0x67. None of these reads is unconditionally replaceable by the original low-byte capture.

The full word captured from 0xA9 is also stored at the scaled base’s offset 0x44.

### Signed variable-count shift

The signed 32-bit word captured at the retained late base’s offset 0x44 supplies the left operand of a variable-count right shift. The count is the scaled base’s low byte. The shifted result’s low byte is stored at the retained late base’s offset 1.

For negative operands, signed-right-shift semantics are **documented_only**. Neither sign propagation nor zero filling is established as a portable requirement.

Counts at or above 32 are separately unresolved. Count masking, zero production, or faulting must not be assumed.

### Final captures, writes, and invocation

The publication base’s offset-0x54 word is written first with the signed word and then with the scaled base. A word captured at the scaled base’s offset 0x40 is stored at its offset 0x10, after an earlier byte store there.

Later effects restore the retained early word to the retained late base’s offset 0x54. A word captured at the scaled base’s offset 0x14 supplies a low byte for another computed store.

The final dataflow distinguishes these captures and writes:

- The nested base is freshly captured from the retained late base’s offset 4.
- Halfword 0x0065 is stored at twice the nested base.
- The eventual second argument is captured at the nested base’s offset 0x64.
- A computed byte store uses the earlier scaled-base offset-0x14 capture’s low byte.
- A computed word destination at offset 0x54 receives decimal 100.
- Only afterward is the eventual fourth argument captured at the nested base’s offset 0x74.
- A further word is freshly captured at the retained late base’s offset 0x64.
- The nested base’s low byte is stored at the retained late base’s offset 9.
- The further word supplies a base whose offset 0x54 receives the second argument.
- The final direct store writes that further word at twice the second argument.

The final invocation receives 0x72, the second-argument capture, the retained early word, and the fourth-argument capture. Later aliasing does not retroactively change captured arguments.

## Side effects

Direct effects include intermediate values later overwritten, repeated identical stores, fresh reads of recurring addresses, and overlapping access widths. Their represented order must not be replaced by final-state assignments without additional memory-model evidence.

Computed locations may alias each other, fixed storage, or dependency-accessible memory. Different arithmetic bases do not establish non-aliasing.

No locking, transaction boundary, rollback, allocation, release, reference counting, or ownership transfer is visible. Unknown dependencies may nevertheless mutate globals, retain values, allocate, or release resources; their behavior is **documented_only**.

There is no explicit error result or recovery path. Invalid targets, inaccessible memory, nonreturning dependencies, or arithmetic-related execution failures may prevent later effects. Earlier effects have no visible rollback guarantee.

## Dependencies

The only supplied opaque function identity is **F-b0a70b87cda8**. The indirect dependencies and final target have no supplied opaque identities; none are invented here.

Their argument conventions, result channels, memory and global mutations, ownership behavior, error signaling, and returning behavior remain **documented_only**. Similar target-construction patterns do not establish identical targets or contracts.

An executable replacement would require the actual entry convention, dependency resolution, memory map, missing fixed-storage declarations, and arithmetic semantics.

## Acceptance examples

These are conditional static consequences, not observed executions.

- **Unsigned shift:** A 32-bit unsigned value 0x12345678 shifted left by 8 becomes 0x34567800.
- **Masked extraction:** Masking 0xAB123456 to 24 bits and shifting left by 6 yields 0x048D1580.
- **Small address:** Under 32-bit bit-pattern semantics, contributing result 0x7F produces small field 508 and small base 1016. Its offset-0x14 word destination is address 1036; accessibility remains required.
- **Established byte widening:** An explicitly unsigned-byte capture of 0xFE widened to a word becomes 0x000000FE. This example does not determine the undeclared source type at 0x05.
- **Fixed-read conversion:** If storage at 0x05 were declared unsigned 8-bit and supplied 0xFE, its converted base would be 254. If instead it were signed 8-bit with value −2, conversion to unsigned 32 bits would yield 0xFFFFFFFE. These are alternative declaration-dependent examples, not established declarations.
- **Fixed ordering:** The read of storage at 0x05 and its unsigned 32-bit conversion precede the byte write at 0x01. The word read at 0x087FBBBC precedes the word write of 0x20 at 0x60.
- **Arithmetic byte:** Adjusted arithmetic base 2 produces byte 0x40 at 0x3A. Adjusted base 0x20 produces 0x30 after byte truncation.
- **Fresh read:** If an intervening computed store changes 0x67 from 0x12 to 0xAB, a later read supplying the scaled-base offset-9 store obtains 0xAB in ordinary stable memory.
- **Signed shift:** A negative operand with count 4 does not justify requiring zero filling. The signed-shift rule must be resolved first. Count 32 requires a separate rule.
- **Final dataflow:** If the second argument is captured as 0x200 and the later retained-base offset-0x64 capture is 0x300, the final direct store writes word 0x300 at address 0x400. The second argument remains 0x200.
- **Partial execution:** A dependency that never returns prevents the later accesses and final invocation. Earlier effects remain outside any rollback guarantee.

## Uncertainties

The following remain **documented_only**:

- Application purpose, semantic fields, and object boundaries.
- Entry-state requirements and completeness of the apparent interface.
- Dependency identities, ABIs, effects, and ownership.
- Interpretation of paired result channels.
- The declaration, signedness, and underlying read width of storage at 0x05; consequently, any byte-range restriction or zero-extension interpretation of its converted address base.
- Endianness, alignment, low-address validity, concurrency, and volatility.
- Signed overflow, negative signed right shift, oversized counts, and address wrapping.
- Exact publication repetition tally.
- Final-target identity and returning behavior.
- Fidelity of the unusual represented control flow to executable behavior.

These limitations do not erase established explicit access widths, capture relationships, or ordering.

## Evidence

This contract is grounded in the supplied static representation, not the prior draft’s assertions.

The fixed read at 0x05 visibly feeds an unsigned 32-bit conversion and subsequent address calculations. Its declaration is absent. Accordingly, only the conversion’s destination type is established; the underlying load width, source signedness, and unsigned-byte interpretation are not.

Explicit unsigned-byte reads elsewhere independently support the stated zero-extension behavior. Explicit word and halfword accesses support their respective widths. The representation also establishes separate late reads at 0x67, the signed variable-shift operand, final nested-base captures, and the final direct-store relationship.

Embedded warnings are cautions, not proof of a particular runtime memory model or final destination.

No external implementation inspection, dependency inspection, memory-map inspection, or runtime testing has been performed. No snapshot hash is asserted.
