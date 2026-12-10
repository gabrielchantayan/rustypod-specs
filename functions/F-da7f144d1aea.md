<!-- Trusted provenance: F-da7f144d1aea; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-da7f144d1aea

## Purpose

F-da7f144d1aea coordinates indirect dependency interactions, modifies dynamically selected and fixed-address storage, and concludes with an indirect interaction carrying four explicit arguments.

Its established contract concerns observable interactions rather than an application-level result. Relevant observations include access widths, the timing of captured values, intermediate memory contents, and argument values presented to dependencies. Equivalent final memory contents alone do not establish equivalent behavior.

No text-processing, serialization, allocation, or object-management purpose is established. Character-like constants and recurring offsets do not establish such meanings.

This document distinguishes static evidence from conditional deductions and unresolved behavior. No runtime tests have been performed.

## Interface

### Invocation and inputs

The supplied representation exposes no explicit parameters. Execution nevertheless depends on:

- Incoming control-link state.
- An incoming unsigned 32-bit machine value.
- Primary results and additional machine-result components associated with indirect interactions.
- Existing contents of dynamically addressed storage.
- Fixed-address storage.
- A separately observed global word used as a publication address.

Absence of displayed arguments does not establish absence of implicit inputs. Calling conventions, hidden arguments, and additional-result provenance remain **documented_only**.

### Outputs and completion

No explicit return value, success indicator, or error result is established. The observable outputs are dependency interactions and memory effects.

An exit is represented after the final indirect interaction. Whether that interaction returns normally, transfers control permanently, or uses another executable convention remains **documented_only**.

### Width and addressing rules

| Category | Established interpretation |
|---|---|
| Byte access | 8 bits |
| Halfword write | 16 bits |
| Word access | 32 bits |
| Ordinary integer arithmetic | Signed or unsigned 32-bit, according to the represented operation |
| Wide dependency-result container | 64 bits |
| Low and high result components | 32 bits each |
| Explicit unsigned-byte widening | A word value between 0 and 255 |

Offsets in this document are byte offsets. Byte and halfword writes retain the corresponding low-order bits, subject to unresolved signed character-conversion details where those conversions occur.

The fixed scalar beginning at address 0x05 is converted to unsigned 32-bit form. Its original access width is not established.

A wide result container does not establish a numeric 64-bit return convention. It may describe multiple machine-result components.

Field descriptions identify access locations, not declared structures. Overlap between fields, between regions, and with fixed storage is possible. Endianness, alignment requirements, address conversion, and valid mappings remain **documented_only**.

### Preconditions and ownership

For execution to reach a later interaction, earlier dependencies must return appropriately, reached addresses must be usable, and arithmetic must have an applicable execution model. The function establishes no validation for these conditions.

No allocation, release, ownership transfer, reference-count operation, or lifetime extension is directly established. Address-like values do not imply owned pointers. Unknown dependencies cannot be assumed to preserve globals or to retain or release resources.

## Behavior

### Observation model

A **capture** is the value obtained at a particular represented read. Subsequent uses of that capture use the saved value, not a fresh observation of its original location.

Conversely, separately represented reads remain separate observations, even when they address the same byte or word. Intervening writes, aliasing, concurrency, or access-sensitive storage can make their results differ.

The ordering requirements below describe represented interactions. They do not establish atomic transactions, synchronization, or otherwise unspecified operand-evaluation order.

### Dependency-interaction phase

The explicit memory-update phase follows an extended, fixed sequence of indirect interactions. The first target depends on incoming control-link state with displacement 0xFFE. Later target selection uses control-location-derived values with the same displacement.

The interaction sequence is not input-controlled iteration. Calls with unused results, no displayed arguments, repeated values, or explicit zero arguments are still distinct interactions.

Established argument families include:

- Logical right shifts of the incoming unsigned value by three and seven bits.
- An unsigned 22-bit left shift of that value.
- Low and high 32-bit components of wide results.
- Signed left shifts of low result components.
- Masked portions of unsigned results, including masks of differing widths.
- Logical extraction from wide results above bit 31.
- Values retained across intervening interactions.
- Repeated placement of a transformed value in multiple argument positions.
- Explicit zeros alongside additional machine-result components.

Signed operations retain their signed arithmetic qualification even when their results are subsequently assigned to unsigned storage.

The complete call-site argument schedule and numerical target schedule are **documented_only** here. This is a coverage boundary, not a claim that the sequence varies or that omitted calls are dispensable.

### Address and capture relationships

The following descriptive roles identify relationships needed to state memory obligations without asserting an object model.

| Role | Relationship |
|---|---|
| Shift-derived address | Unsigned representation of a signed 32-bit value shifted left by 25 |
| Product-derived address | A separate signed 32-bit result multiplied by 2²⁵ |
| Compact index | A signed result shifted left by eight, masked with 0x7FFF as unsigned, then logically shifted right by six |
| Index base | Twice the compact index |
| Fixed-scalar capture | Unsigned conversion of the scalar observed at fixed address 0x05 |
| Saved scalar | Word captured at fixed-scalar-capture offset 0x54 before replacement |
| Fourfold region | Four times the saved scalar |
| Adjusted scalar | Fourfold region less 150 |
| Working base | Unsigned representation of four times the adjusted scalar |
| Link base | Twice a later word selected through an unsigned-byte-derived address |
| Payload base | Four times that same later word |
| Publication base | Separately captured global word |
| Late destination | Later word captured at working-base offset 0x54 |
| Terminal source | Later word captured at link-base offset 0x04 |

These are saved values or arithmetic relationships, not guarantees of address validity or distinctness.

### Arithmetic boundaries

Unsigned 32-bit arithmetic retains 32-bit width. Logical right shifts insert zeros. A mask applied after a signed operation does not remove an earlier signed-overflow or signed-shift problem.

Under defined opening signed-shift evaluation:

- The shift-derived address has a zero low byte.
- The compact index is a multiple of four between zero and 508.
- The index base is a multiple of eight between zero and 1016.

These bounds do not establish usable storage.

Signed multiplication, left shifts, fourfold and eightfold scaling, subtraction by 150, and signed address-offset arithmetic require their own definedness conditions. Negative signed left-shift operands and unrepresentable signed results cannot silently be interpreted as unsigned wrapping operations. Signed multiplication by a power of two and signed left shifting are not interchangeable for all operands.

### Opening memory obligations

The final wide result of the dependency phase supplies two independent addressing components. Its high component selects an offset-0x14 word receiving the shift-derived value. Its signed low component, multiplied by 256, selects an offset-0x54 word receiving the product-derived value.

The byte at shift-derived offset 0x09 has a required transient publication: the high component’s low byte precedes the shift-derived value’s low byte. The scaled-low-component word write lies between these byte writes. Under defined opening shift arithmetic, the replacement byte is zero; the earlier publication remains behaviorally relevant.

Product-derived offset 0x14 is cleared before the unsigned byte at product-derived offset 0x05 is captured. That byte is widened into product-derived offset 0x34. Two separate clears of index-base offset 0x14 surround the widened-byte publication and a subsequent capture of product-derived offset 0x14. The latter capture is not guaranteed to be zero because intervening writes may overlap it.

Index-base offset 0x15 receives the low byte of that word capture twice. These are distinct writes.

The fixed-scalar capture precedes the write of the index base’s low byte to fixed address 0x01. Addressing based on that scalar continues to use its captured value. Its offset-0x15 byte receives the compact index’s low byte.

Another earlier dependency result, already shifted left by eight, supplies a transient byte at product-derived offset 0x11 and a word at offset 0x54 from the product-derived offset-0x14 capture. The transient byte is subsequently cleared.

The saved scalar is captured before its source word is replaced with the product-derived offset-0x14 capture.

### Linked-region obligations

The next part establishes and repeatedly replaces links. Its observable requirements include:

- Index-base offset 0x34 first receives the compact index and later a fourfold saved-scalar value.
- A word captured at product-derived offset 0x74 selects a destination whose offset 0x54 receives first a signed 26-bit shift of the multiplication operand and later the retained eight-bit-shifted dependency result.
- Saved-scalar offset 0x24 receives the saved scalar twice. Interleaved byte writes at the preceding captured destination’s offset 0x09 also remain distinct.
- Index-base offset 0x14 receives the signed 26-bit-shift result and then the saved scalar twice. A fixed word publication at 0x54, containing the saved scalar shifted left by one, separates the first of these dynamic writes from the saved-scalar publications.
- Index-base offset 0x15 receives the fourfold region’s low byte twice before fixed address 0x15 receives the index base’s low byte.

A self-referencing publication uses two reads of index-base offset 0x74: one supplies the stored word and the other selects its offset-0x54 destination. The observations need not agree. Their relative evaluation order is not independently established.

A later index-base offset-0x74 observation, doubled, supplies an initial link value. This value is published at saved-scalar offset 0x44 and at offset 0x44 of a region selected through the unsigned byte at fourfold-region offset 0x05.

That byte-derived region also supplies low-byte publications. A separate word captured at fourfold-region offset 0x64 selects another region receiving a byte at offset 0x0D and a self-reference at offset 0x14.

A word captured at fourfold-region offset 0x04 selects a further byte source. Its offset-0x05 byte is observed twice, with intervening mutations. The first observation is widened into the earlier byte-derived region’s offset 0x44. The second selects an offset-0x74 word whose doubled and fourfold values become the link base and payload base.

Thus these later byte observations do **not** necessarily read directly from the fourfold region. They read from a separately captured base.

The fourfold region has temporary word links at offsets 0x14 and 0x54, and repeated byte publications at offsets 0x09 and 0x15. Their values include retained dependency results, the fourfold region itself, eight times the saved scalar, and low bytes of captured link values. No stable final object layout can replace these intermediate obligations.

### Width-specific constants and repeated publication

The value 0x3A is published as:

- A byte at the payload base.
- A halfword at twice the payload base.
- A word at payload-base offset 0x20.

These are three independently significant destinations and widths.

Working-base offset 0x20 has four represented word publications: 0x20, 0x2F, the widened unsigned byte subsequently observed at working-base offset 0x04, and 0x20 again. The byte observation follows the first two writes.

The publication base is captured before the fixed word at 0x60 receives 0x20. Its later uses retain that capture.

A recurring publication group connects three destinations. Each occurrence publishes the payload base to a scaled-source offset-0x54 word, publishes the working base’s low byte at publication-base offset 0x19, publishes the publication base’s low byte at working-base offset 0x11, and finally publishes the scaled source at publication-base offset 0x34. This ordering within each occurrence is established.

The first occurrence uses eight times the saved scalar as its scaled source. Subsequent occurrences use eight times the adjusted scalar. The sequence is fixed and finite. Its exact numerical multiplicity is **documented_only** in this specification; no input-controlled repetition or permission to collapse occurrences follows.

### Late observations and mutation boundaries

The fixed word at 0xA9 is captured before the word at payload-base offset 0x74. Fixed address 0x3A then receives a character-converted expression corresponding to eight times the adjusted scalar plus 0x30. Signed character conversion remains qualified by the execution model.

Link-base offset 0x14 and working-base offset 0x04 are captured before the following late mutations. Publications include:

- The working base’s low byte at link-base offset 0x0D.
- 0x6C at working-base offset 0x08.
- The publication base’s low byte at working-base offsets 0x0D and 0x09.
- A link-base self-reference at link-base offset 0x54.

Fixed address 0x67 receives the saved 0xA9 word’s low byte. There are subsequently three distinct byte observations of 0x67.

The first supplies fixed address 0x21, after a signed word capture at link-base offset 0x44. That signed capture also supplies a transient byte at working-base offset 0x10, a transient word at publication-base offset 0x54, and a variable-right-shift result truncated into link-base offset 0x01. Publication-base offset 0x54 is then replaced with the working base.

The shift count is the working base’s low byte. The operand is signed 32-bit. Negative operands require a signed-right-shift convention, and counts of at least 32 require an oversized-count convention. Neither logical shifting nor hardware count masking is established. Under defined scaling, the count is congruent to eight modulo sixteen; eight and 24 are its only possibilities below 32.

Between the first and second 0x67 observations, a working-base offset-0x40 word is captured and published at offset 0x10. Publication-base offsets 0x74 and 0x44 receive, respectively, the saved working-base offset-0x04 value and the link base.

The second 0x67 observation supplies working-base offset 0x09. Before the third observation, link-base offset 0x09 is modified, working-base offset 0x44 receives the saved 0xA9 word, and working-base offset 0x54 is captured as the late destination. The third observation supplies working-base offset 0x09 again.

### Terminal interaction contract

The late destination receives the low byte of the earlier payload-base offset-0x74 capture at offset 0x0D. That byte also reaches link-base offset 0x11. The saved link-base offset-0x14 word replaces the link-base self-reference at offset 0x54.

A subsequent working-base offset-0x14 capture supplies a byte at late-destination offset 0x11. Working-base offset 0x09 receives the late destination’s low byte, and offset 0x44 receives the late destination as a word.

The terminal source is captured from link-base offset 0x04. A halfword 0x65 is published at twice that source before terminal-source offset 0x64 is captured. The word at terminal-source offset 0x74 is captured later, after intervening mutations including a word publication of decimal 100 at late-destination offset 0x54.

The final indirect interaction receives:

1. 0x72.
2. The captured terminal-source offset-0x64 word.
3. The previously saved link-base offset-0x14 word.
4. The separately captured terminal-source offset-0x74 word.

Before that interaction, a further link-base offset-0x64 capture selects an offset-0x54 word destination for the second argument. A word at twice the second argument’s value receives the further capture. Link-base offset 0x09 receives the terminal source’s low byte.

These final writes may affect memory visible to the dependency. They do not replace already captured arguments with fresh reads.

## Side effects

Directly established effects are indirect dependency interactions and 8-, 16-, and 32-bit memory writes.

Fixed write locations include 0x01, 0x15, 0x21, 0x3A, 0x54, 0x60, and 0x67. Fixed observations include the scalar beginning at 0x05, the word at 0xA9, and three distinct byte reads at 0x67. The publication-address global is observed separately.

No transaction, rollback, synchronization, isolation, or reentrancy guarantee is established. A later failure does not imply restoration of earlier state. Access-sensitive storage may distinguish repeated writes even when ordinary final contents match.

Unknown dependencies may have additional resource and global-state effects.

## Dependencies

F-da7f144d1aea is the only supplied mapped opaque function identity. No mapped opaque IDs are available for the indirect targets; none are invented.

Target identities, hidden inputs, result conventions, global preservation, ownership effects, errors, and return guarantees remain **documented_only**. Separate call sites do not establish either equal or distinct dependency identities.

## Acceptance examples

These are conditional static deductions, not executed tests.

- **Defined opening shift:** A signed operand of one produces shift-derived value 0x02000000. Its replacement byte at offset 0x09 is zero. A preceding high-component byte of 0xAB must still be published first.
- **Index boundary:** A compact-index operand of 0x7F produces compact index 508 and index base 1016, provided the signed shift is defined. Neither value establishes a valid address.
- **Widening:** An unsigned byte capture of 0xE3 supplies word value 227, not a sign-extended negative value.
- **Captured scalar:** If later writes alter storage beginning at 0x05, addressing based on the earlier fixed-scalar capture still uses the captured value.
- **Independent byte sources:** If the base captured from fourfold-region offset 0x04 differs from the fourfold region, its offset-0x05 observations use that captured base. Substituting the fourfold region changes behavior.
- **Repeated observations:** If an intervening overlapping write changes 0x67 from 0xAB to 0xCD, a later represented observation may return 0xCD under coherent-memory assumptions. Reusing the initial byte for all three observations is unjustified.
- **Transient state:** Retaining only the final 0x20 at working-base offset 0x20 omits three preceding word publications.
- **Terminal capture:** Changes to terminal-source fields after their respective captures do not change the four explicit argument values.
- **Unsupported arithmetic:** A negative signed shift operand or a right-shift count of 40 does not authorize silently selecting wrapping, logical-shift, or masked-count behavior.
- **Interrupted execution:** A nonreturning dependency or invalid reached access does not imply normal completion or rollback.

## Uncertainties

The following remain **documented_only**:

- Application meaning and executable calling convention.
- Complete indirect-interaction schedule and exact repeated-publication count.
- Dependency identities and additional-result provenance.
- Signed conversions, overflow, negative right shifts, and oversized shift counts.
- Address conversion, alignment, mappings, endianness, and storage lifetime.
- Original access width of the fixed scalar at 0x05.
- Alias relationships, concurrency, and access-sensitive semantics.
- Operand-evaluation order where not independently established.
- Ownership changes, dependency errors, and terminal-return behavior.
- Executable fidelity of the unusual low-address interactions.

**Inferred intent:** recurring offsets may reflect structured storage. That inference establishes neither types nor ownership boundaries and is not an acceptance requirement.

## Evidence

Established claims come from the supplied static representation’s explicit access widths, arithmetic distinctions, captured-value relationships, arguments, and represented ordering. Embedded comments, the prior draft, and reviewer feedback are not independent behavioral authority.

The descriptive roles express interaction and state obligations without reproducing implementation statements or assigning private dependency names.

Arithmetic examples are conditional deductions. No tools, external implementation access, runtime tests, or execution traces were used. No snapshot hash or independently verified provenance is asserted.
