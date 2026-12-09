<!-- Trusted provenance: F-f3557a43bbce; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f3557a43bbce

## Purpose

F-f3557a43bbce accepts three 32-bit inputs, executes a fixed sequence of indirect invocations and arithmetic transformations, modifies absolute and computed memory locations, and finishes with a four-argument indirect invocation. It supplies no explicit return value.

No application-level purpose is established. Address-bearing values and repeated displacements do not prove a particular data structure, protocol, text representation, or initialization operation.

This contract distinguishes:

- **Established static evidence:** represented widths, value relationships, capture points, and access ordering.
- **[INFERENCE]:** possible intent, excluded from acceptance requirements.
- **documented_only:** unresolved behavior or detail not exhaustively specified here.

The requirements below are conditional on the supplied static representation accurately describing executable behavior. No runtime tests have been performed.

## Interface

### Explicit inputs and output

| Item | Representation | Treatment |
|---|---|---|
| First input | 32 bits | Passed unchanged to the initial dependency. |
| Second input | 32 bits | Passed unchanged to the initial dependency. |
| Third input | Signed 32-bit representation | Passed unchanged and separately shifted left by nine positions. |
| Result | None explicitly supplied | Normal completion follows the terminal invocation. |

The initial dependency receives four argument positions: the three original inputs, followed by the shifted third input.

No input validation is visible. The signed shift does not establish defined behavior for all input bit patterns. In particular, signed overflow and negative-operand left-shift behavior remain **documented_only**. Examples using modulo-\(2^{32}\) arithmetic expressly assume a truncating machine interpretation.

### Implicit inputs

Execution also depends on:

- An incoming return-link-related machine value used to construct the initial target.
- Other address-bearing values used to construct subsequent targets.
- Dependency results, including 32-bit values, 64-bit result containers, and unresolved secondary machine results.
- Existing contents of absolute and computed memory locations.
- A symbolic-global value captured into a signed 32-bit representation and used as a repeated-write base.
- A symbolic-global value at absolute address 169 captured into a 32-bit representation.
- An unresolved terminal invocation target.

A 32-bit captured representation does not establish a four-byte read from the source symbolic global. Symbolic-global declarations and storage-access widths are unavailable.

### Preconditions

Each reached target must support the invocation made to it. Each reached memory location must support the required read or write and its applicable width.

No allocated-object boundary is established. Low absolute addresses and small computed addresses require a compatible memory map; they are not automatically valid pointers.

Alignment, byte order, address wraparound, volatility, concurrency, and alias relationships remain **documented_only**. No visible bounds check, null check, or recovery path protects inaccessible storage.

## Behavior

### Invocation phase and arithmetic model

The visible body first performs an extensive ordered sequence of indirect invocations. All those invocations precede the direct-memory phase described below. Their internal effects are unknown; they may alter memory or globals subsequently read.

The initial target is derived by adding 4094 to the incoming return-link-related value. Later targets use other address-bearing values. These constructions do not resolve target identities.

Invocations have zero through four explicit argument positions. Arguments include transformed results, explicit zeros, previously captured values, and unresolved secondary machine results. Some captures remain live across intervening invocations. A zero-argument invocation may still depend on machine state, and an unused result does not establish an effect-free invocation.

Several results occupy 64-bit containers. Their low and high 32-bit components are used separately. Logical right shifts of the full container by 34, 36, and 44 positions correspond to logical right shifts of its high word by 2, 4, and 12 positions. These are not shifts of the low word.

Other transformations include masks and shifts selecting fields of differing widths. Intermediate widths matter: under 32-bit truncation, a value shifted left by 30 and then left by seven becomes zero, rather than retaining an unbounded 37-position shift.

No explicit branch or loop appears in the visible body. Repetitions are fixed textual sequences, not established input-controlled iteration. This contract does not enumerate every invocation or every repeated access; exhaustive trace multiplicity is **documented_only** here.

### Width and conversion rules

Explicitly width-qualified byte, halfword, and word accesses cover eight, 16, and 32 bits respectively. Explicit unsigned byte reads used in word stores are zero-extended.

Narrowing to an explicitly eight-bit or 16-bit representation retains the corresponding low bits under the stated machine interpretation. A character conversion is not independently treated as an unsigned-byte conversion: character signedness and out-of-range conversion semantics remain unresolved.

Many computations use signed 32-bit representations. Neither signed overflow nor address formation receives universal wraparound semantics from this evidence. Arithmetic relationships below are exact where representable; modular examples require the truncating interpretation.

Symbolic-global access widths remain separate from both expression widths and captured-value widths. An assignment expression may be wider than eight bits even when it contains an earlier character conversion.

### Early direct-memory effects

The following descriptive names identify captured-value relationships, not source identifiers or object types:

| Name | Relationship |
|---|---|
| Shifted seed | A dependency-derived word shifted left by 25. |
| Scaled base | A separate dependency-derived signed word multiplied by \(2^{25}\). |
| Small quantity | Another result shifted left by eight, masked to 15 bits, then logically shifted right by six. |
| Small base | Twice the small quantity. |
| Shifted payload | A separately captured result shifted left by eight. |

Under 32-bit truncation, the shifted seed has 25 low zero bits. The small quantity is a multiple of four from 0 through 508; the small base is a multiple of eight from 0 through 1016.

The direct phase begins with a word store at displacement 20 from the final invocation result’s high word, carrying the shifted seed. A byte store at shifted-seed-plus-9 carries a character conversion of that high word. A word store at displacement 84 from 256 times the final low word then carries the scaled base. A second byte store at shifted-seed-plus-9 carries a character conversion of the shifted seed, whose low byte is zero under truncation.

Next come, in order:

- A zero word store at scaled-base-plus-20.
- An unsigned byte read at scaled-base-plus-5.
- A zero word store at small-base-plus-20.
- A word store at scaled-base-plus-52 carrying the zero-extended byte just read.

A word capture from scaled-base-plus-20 follows. Another zero word store at small-base-plus-20 precedes two byte stores at small-base-plus-21 carrying character conversions of that captured word.

The captured word cannot unconditionally be replaced by zero: intervening writes may alias its storage.

### Absolute-state capture and retained word

After those duplicate byte stores, the symbolic global at absolute address 5 is read and converted into an unsigned 32-bit base. Its source storage-access width is unknown.

An assignment of the small base’s low eight bits to the symbolic global at address 1 precedes a byte store at displacement 21 from the address-5-derived base, carrying a character conversion of the small quantity.

The shifted payload is then stored through two paths: a byte at scaled-base-plus-17 and a word at displacement 84 from the earlier scaled-base-plus-20 capture. The byte location is subsequently set to zero.

A word at displacement 84 from the address-5-derived base is captured before that location is overwritten with the earlier scaled-base-plus-20 capture. This newly captured value is the **retained word**. Later uses refer to the capture, not a reload of the overwritten location.

Further accesses include displacement-116 traversal, self-referential word stores, and repeated displacement-84 and displacement-9 stores.

The symbolic global at absolute address 84 receives twice the retained word. This assignment occurs after a word store at small-base-plus-20 carrying an earlier dependency-derived transformation, and before two word stores there carrying the retained word.

Two byte stores at small-base-plus-21 carry character conversions of four times the retained word. The symbolic global at address 21 then receives the small base’s low eight bits.

The ordering and supplied values at addresses 1, 84, and 21 are established. Their symbolic assignment widths are **documented_only**.

### Traversal and mixed-width access roles

Fresh word reads at displacements 4, 68, 84, 100, and 116 supply values and further bases. Unsigned byte reads also participate in address formation. A fresh read observes memory at its own position; it cannot generally be replaced by an earlier capture.

Observed displacement roles include:

| Displacements | Roles across differing bases |
|---|---|
| 1, 5, 8, 9, 13, 17, 21, 25 | Byte accesses |
| 4 | Word reads |
| 16 | Byte and word stores |
| 20, 68, 84 | Word reads and stores |
| 32, 36, 52 | Word stores |
| 64, 100, 116 | Word reads; 116 also receives word stores |

This is not one established structure layout. When bases coincide, byte displacement 21 overlaps word displacement 20. The resulting word value depends on byte order and intervening accesses.

One later traversal capture supplies a byte store of 58 at four times the captured value, a halfword store of 58 at eight times it, and a word store of 58 at displacement 32 from four times it. Below, **traversal word** denotes that captured value before its subsequent multiplication by four.

### Repeated-write region

Define the **adjusted value** as four times the retained word minus 150. Define the **companion base** as four times the adjusted value. These relationships establish arithmetic, not allocations.

At companion-base-plus-32, the operation performs word stores carrying 32, then 47, then a zero-extended byte freshly read at companion-base-plus-4, then 32 again.

Only afterward does it read a separate symbolic global and capture the result into a signed 32-bit representation. This is the **repeated-write base**. Neither that capture width nor its use establishes the source global’s storage width.

The symbolic global at address 96 next receives 32. A word store at displacement 84 from eight times the retained word carries four times the traversal word.

The repeated region then couples:

- A byte at repeated-write-base-plus-25 carrying the companion base’s low eight bits.
- A byte at companion-base-plus-17 carrying the repeated-write base’s low eight bits.
- A word at repeated-write-base-plus-52.

The first displacement-52 store carries eight times the retained word. Later repetitions carry eight times the adjusted value. Interleaved word stores at displacement 84 from eight times the adjusted value carry four times the traversal word.

The repeated-write base is captured once. Aliasing writes may change its source storage without changing the captured base. Matching repeated values do not justify merging their accesses.

### Final absolute-state dependencies

After the repeated region, the symbolic global at address 169 is read and captured into a 32-bit representation. Its underlying storage-access width remains unknown. This capture precedes a word read at displacement 116 from four times the traversal word.

The next absolute assignment targets address 58. Its value has a materially different conversion order from an unconditional low-byte calculation:

**The adjusted value is first converted to a character representation. That converted value undergoes integer promotion, multiplication by eight, and addition of 48. The resulting promoted expression is supplied to the symbolic-global assignment.**

There is no separate explicit eight-bit narrowing of the completed arithmetic expression before assignment. Character signedness, out-of-range character conversion, destination storage width, and destination conversion remain **documented_only**. Consequently, the assigned expression must not unconditionally be described as the low byte of eight times the adjusted value plus 48.

If the character conversion preserves the adjusted value, the promoted expression is eight times that value plus 48. If the destination is eight bits wide, or an explicit truncating interpretation applies, its stored low-byte consequence is conditional on that narrowing. A sufficiently wide destination can instead retain the promoted expression’s value.

After the address-58 assignment, the operation captures a word at displacement 20 from twice the traversal word and a word at companion-base-plus-4. Computed byte stores follow at displacements 13, 8, 13, and 9 from their respective bases, including value 108 at companion-base-plus-8. A word store at displacement 84 from twice the traversal word establishes a self-reference there.

The symbolic global at address 103 then receives the low eight bits of the captured address-169-derived value. Its assignment width is unknown.

A signed 32-bit word is subsequently read at displacement 68 from twice the traversal word. Only after that read is symbolic address 103 read again to supply an assignment to symbolic address 33. Both symbolic access widths remain unknown. The address-33 assignment therefore uses that fresh read, not an unconditional direct transfer from the address-169 capture.

### Signed shift and fresh reads

The captured signed word supplies a byte store at companion-base-plus-16 and a word store at repeated-write-base-plus-84. It also undergoes a variable right shift whose count is the companion base’s low eight bits. The result is converted to a character representation for a byte store at displacement 1 from twice the traversal word.

Negative signed right shifts and counts of 32 or greater are independently unresolved. Subsequent narrowing does not justify substituting an unsigned logical shift.

Under 32-bit truncation, the companion base is 16 times the retained word minus 600. Its low-byte shift count is therefore congruent to 8 modulo 16 and ranges from 8 through 248. This arithmetic does not determine how excessive counts execute.

Later accesses overwrite repeated-write-base-plus-84, capture a word at companion-base-plus-64, update displacements 116 and 68 from the repeated-write base, and perform a word store at companion-base-plus-16.

Symbolic address 103 is reread for a byte store at companion-base-plus-9. Subsequent stores include a word at companion-base-plus-68 carrying the captured address-169-derived 32-bit value. After a word read at companion-base-plus-84, symbolic address 103 is reread again for another byte store at companion-base-plus-9.

These reads use their respective current memory states. Neither may unconditionally reuse the initial address-103 assignment or the earlier address-33 transfer.

### Terminal traversal and invocation

The final traversal restores the earlier displacement-20 capture at displacement 84 from twice the traversal word, captures a word at companion-base-plus-20, and performs further computed byte and word stores.

Near completion, a halfword store writes 101 at twice a freshly loaded word. Displacement-100 and displacement-116 reads supply further addresses and arguments. A word value of 100 is written at displacement 84 from a late derived base. Additional word stores connect late traversal-derived locations before the final invocation.

The terminal dependency receives:

1. Constant 114.
2. A late 32-bit word obtained through displacement 100.
3. The word captured earlier at displacement 20 from twice the traversal word.
4. A late 32-bit word obtained through displacement 116.

Normal completion requires all preceding accesses and invocations to complete. No explicit result is returned.

## Side effects

The established effect is an ordered access trace, not an atomic update to a proven application object.

Absolute and computed locations may overlap. Symbolic-global widths prevent determining complete access footprints, including the footprint and narrowing behavior of the address-58 assignment.

No lock, barrier, transaction, rollback, or failure-atomicity mechanism is visible. Volatility is not established, but repeated accesses are not assumed behaviorally redundant.

No direct allocation or release operation is identifiable. Dependencies may allocate, release, retain arguments, or mutate globals. No ownership transfer, borrowing guarantee, lifetime extension, or global-preservation guarantee is established.

There is no visible error result, exception handler, retry, or cleanup branch. A fault or nonreturning dependency may prevent later effects. Earlier effects are not visibly undone.

## Dependencies

These opaque IDs describe document-local invocation roles, not resolved executable identities.

| Opaque ID | Role | Unresolved behavior |
|---|---|---|
| F-000000000001 | Initial four-argument invocation | Target identity, calling convention, effects, ownership, result and return behavior |
| F-000000000002 | Subsequent indirect-invocation family | Individual identities, result conventions, secondary results, effects, ownership |
| F-000000000003 | Terminal four-argument invocation | Identity, effects, ownership, return behavior |

F-000000000002 does not assert that the subsequent invocations all target one function. No dependency is assumed to preserve globals or own or release memory.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Initial transformation.** Under 32-bit truncating shifts, third input 1 supplies fourth argument 512 to F-000000000001 while the third argument remains 1. Input bit pattern hexadecimal 00800000 instead supplies fourth argument zero.

2. **High-word extraction.** A 64-bit result with high word hexadecimal 80000000 yields hexadecimal 08000000 after a logical right shift by 36 and narrowing to 32 bits.

3. **Small-base boundary.** Under truncation, extraction input hexadecimal 0000007F gives small quantity 508 and small base 1016. Accessibility of those computed addresses is a separate precondition.

4. **Retained capture.** If the address-5-derived base is 4096 and its displacement-84 word contains 8192 when read, the retained word is 8192. The following overwrite does not alter that capture.

5. **Captured-base independence.** If the symbolic-global read supplies repeated-write base 4096, later repeated destinations use that capture even if its source storage changes. This requires no particular source-global read width.

6. **Address-58 expression versus storage.** Retained word 64 gives adjusted value 106 without arithmetic overflow. If character conversion preserves 106, the promoted expression supplied to address 58 is 896. A sufficiently wide destination capable of preserving 896 receives 896; an eight-bit destination using truncating conversion stores 128. The evidence does not select between those destination contracts.

7. **Character interpretation.** Retained word 96 gives adjusted value 234. Conditional on an eight-bit unsigned character conversion preserving 234, the promoted expression is 1920. Conditional instead on conversion to signed character value −22, it is −128. Both have low byte 128 under truncation, but they differ before destination conversion. Neither character interpretation is established.

8. **Address-169 capture.** If the symbolic read produces captured 32-bit pattern hexadecimal 123456AB, the address-103 assignment carries hexadecimal AB, while the later companion-base-plus-68 word store carries hexadecimal 123456AB. The source-global read width remains unresolved.

9. **Fresh absolute reads.** If an aliasing write changes symbolic address 103 after the address-33 transfer, a later byte store sourced by a reread uses the later read’s value, subject to its destination conversion. An intervening alias may change the following reread again.

10. **Shift boundary.** Under truncation, retained word 7 gives shift count 24. Arithmetic and logical 32-bit right shifts of −1 by 24 both have low byte 255, so that byte alone would not resolve shift semantics. Retained word 8 gives count 40, whose execution remains **documented_only**.

11. **Partial completion.** If a late access faults after the address-103 assignment, no visible rollback requirement applies, and the terminal invocation is not guaranteed to occur.

## Uncertainties

The following remain **documented_only**:

- Application purpose, semantic input domains, and accuracy of the executable representation.
- Complete target identities, calling conventions, and secondary-result interpretation.
- Signed overflow, address wraparound, negative signed shifts, and excessive shift counts.
- Character signedness and out-of-range character conversion.
- Symbolic-global storage and access widths, including the sources of the address-5-derived base, repeated-write base, and address-169 capture.
- Destination conversion at address 58: the promoted expression is established, but unconditional eight-bit destination narrowing is not.
- Widths and conversion behavior of other symbolic assignments and rereads.
- Byte order, alignment, mapping, volatility, aliasing, and concurrency.
- Exhaustive invocation-by-invocation and repetition-count fidelity.
- Ownership, retention, allocation, release, and failure behavior inside dependencies.

**[INFERENCE]** Address-bearing traversal suggests linked state. It does not establish object identities, boundaries, or ownership.

## Evidence

The supplied static representation is the sole behavioral evidence. Prior prose, reviewer feedback, comments, and embedded labels are not independent proof.

Explicitly width-qualified accesses support the byte, halfword, and word distinctions. Capture destinations establish 32-bit retained representations without resolving symbolic-global source-access widths.

For address 58, the represented conversion precedes multiplication and addition. Those arithmetic operations follow integer promotion, and no separate eight-bit conversion of their completed result is shown before symbolic assignment. This establishes the expression order while leaving character interpretation and destination narrowing unresolved.

Capture positions, later reuse, and intervening reads and writes support the ordering requirements above. No target resolution, memory-map inspection, compilation, emulation, or runtime testing has been performed. Acceptance examples are conditional arithmetic and ordering consequences, not observed execution.
