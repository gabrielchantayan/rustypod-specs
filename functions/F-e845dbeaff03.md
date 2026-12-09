<!-- Trusted provenance: F-e845dbeaff03; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e845dbeaff03

## Purpose

F-e845dbeaff03 performs an ordered sequence of unresolved dependency interactions, integer transformations, and memory updates, followed by an unresolved control transfer.

The established behavior is side-effect-oriented. No application-level service, protocol, text output, or named data structure is established. Constants resembling character values do not establish text processing.

This contract distinguishes:

- **Established static evidence:** operations, conversions, access forms, and ordering represented in the supplied body.
- **[INFERENCE]:** conclusions requiring an additional execution-model assumption.
- **documented_only:** unresolved behavior for which declarations, dependency contracts, or execution context are missing.

Descriptions of later behavior are conditional on reaching it and on preceding interactions completing.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits, interpretation unspecified | No explicit value use in the body. |
| Second | 32 bits, interpretation unspecified | No explicit value use in the body. |
| Third | Signed 32 bits | Shifted left by eight bits for an early dependency argument; that expression is used again. |

No explicit input is established as a buffer, length, object reference, or ownership-bearing handle. Missing visible uses do not establish that the first two inputs are irrelevant to the actual calling convention.

### Implicit inputs

Execution also depends on incoming control-link state, another incoming register value, primary and additional register results from dependencies, named globals, derived-address memory, and the final transfer target.

Three explicit input values alone are insufficient to specify a reproducible invocation.

### Outputs and completion

No ordinary return value is displayed. Observable results consist of dependency interactions, memory accesses and modifications, and a final transfer with four displayed arguments.

No success flag, output length, status code, or error object is established. A return is represented after the final transfer; whether it is reachable is **documented_only**.

### Preconditions

No null, bounds, alignment, address-permission, or executable-target checks are represented.

Successful execution requires suitable targets and accessible memory for every reached operation. Required allocation extents, address interpretation, alignment, and lifetimes are **documented_only**, not checks performed by this function.

## Behavior

### Widths, conversions, and ordering

The body presents a long dependency-driven phase, direct memory updates, repeated stores, and final captures and updates.

No explicit conditional branch or loop is displayed. Repetition appears as successive stores. Dependencies may nevertheless fail, terminate, redirect control, or modify memory.

Explicit derived-address accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Dependency results represented as 64-bit quantities are often split into low and high 32-bit portions. Logical shifts by 34, 36, and 44 bits occur before narrowing; they are not shifts of an already narrowed low word.

**Named globals require a separate rule.** Their declarations are absent. A value converted to an unsigned 32-bit quantity, assigned to a 32-bit capture, or explicitly narrowed to eight bits does not establish the physical width or signedness of the global access. Global destination conversions are likewise unresolved. References below to a global “at” an address identify its nominal location, not its extent.

**[INFERENCE]:** Under truncating 32-bit arithmetic, products and left shifts retain their low 32 bits. Explicit byte and halfword stores retain their low eight and sixteen bits. Intermediate truncation matters: successive word shifts cannot generally be replaced by one unbounded-width calculation.

Signed overflow, signed shifts, address overflow, and pointer interpretation remain **documented_only**. A late signed-word right shift uses a count derived from an address-like value’s low eight bits. Count masking and behavior for counts of 32 or more are not established.

The ordering described here is the represented ordering. It does not independently establish instruction-level transactions, atomicity, or externally visible access granularity.

### Dependency-driven transformations

The first target is formed from incoming control-link state plus displacement 0xFFE. Subsequent targets use represented address-like values with the same displacement.

Interactions with no displayed arguments alternate with interactions consuming transformed results. Argument preparation includes:

- Low-word left shifts, frequently by eight or fourteen bits.
- High-word extraction and further shifts.
- Logical right shifts.
- Masks selecting fields of widths including 24, 22, 20, 19, 18, 17, 14, 13, 12, and 11 bits.
- Explicit zero arguments.
- Repeated values in multiple argument positions.
- Previously captured results reused across intervening interactions.
- Additional register results beyond the displayed primary result.

These fields have no established application meaning. Matching argument shapes do not establish matching dependency identities. Separate interactions remain separate even when their displayed arguments match.

Unknown dependencies must not be assumed to preserve globals, maintain memory lifetimes, or return normally.

### Initial direct updates

The direct-update region starts with a word store at displacement 0x14 from the final dependency result’s high-word-derived base. A byte store at displacement 9 from another derived base follows. A word store through a scaled low-result address intervenes before a second byte store to that displacement-9 location.

A further scaled-result base receives a word zero at displacement 0x14. An **explicit unsigned-byte read** at its displacement 5 supplies a value later widened to a 32-bit word and stored at displacement 0x34. A zero word store at displacement 0x14 from a separate small derived base occurs between that byte read and widening store.

The scaled-result base’s displacement-0x14 word is then freshly read. It is not specified as reuse of the earlier zero: intervening stores can alias it. Another zero store at the small base and two identical byte stores at its displacement 0x15 follow.

The next fixed-global interactions have this order:

1. The global nominally at **0x05** is evaluated and converted to an **unsigned 32-bit value**.
2. The small derived base is explicitly narrowed to eight bits, and that value is assigned to the global nominally at **0x01**.
3. A byte store occurs at displacement 0x15 from the converted unsigned-32-bit base.
4. A byte at displacement 0x11 from the earlier scaled-result base is written; a derived word store follows; the displacement-0x11 byte is then overwritten with zero.
5. A word at displacement 0x54 from the converted base is read and replaced.

The 0x05 evaluation is **not established as an unsigned-byte read**. Its source width and signedness are **documented_only**. Consequently, the converted base is not constrained to 0–255. A negative source value or a wider positive source value can produce a different base than zero-extension of one byte would produce.

Call the word captured by the displacement-0x54 read the **seed word**. This label describes a captured value, not an object type.

Further derived accesses follow words at displacements 0x74 and 0x44, repeat self-value stores, and place truncated base values into byte destinations.

Within this sequence, the small base’s displacement-0x14 word first receives a call-derived shifted value. The global nominally at **0x54** is then assigned the signed-word expression representing twice the seed. Its physical write width and destination conversion remain unresolved. Subsequent explicit word stores overwrite the small base’s displacement-0x14 word with the seed twice.

After two explicit byte stores of the fourfold seed’s low byte at the small base’s displacement 0x15, the small base is narrowed to eight bits and assigned to the global nominally at **0x15**. This global assignment precedes the following word stores at derived displacements 0x54 and 0x34.

### Traversal and constant-store boundary

Subsequent updates use the seed scaled by two, four, and eight, alongside words read at displacements 4, 0x14, 0x44, 0x64, and 0x74.

Unlike the undeclared global at 0x05, the derived displacement-5 accesses here explicitly read unsigned bytes. Such a byte supplies a base directly for a word read at displacement 0x74. No intervening pointer-table lookup or ownership interpretation is established.

Another derived displacement-5 byte is read twice, with intervening writes. The later read supplies another displacement-0x74 word capture. Call that captured word the **traversal word**.

The sequence writes 0x3A using three explicit widths: a byte through four times the traversal word, a halfword through eight times that word, and a word at displacement 0x20 from its fourfold address.

For subsequent descriptions:

- **Adjusted value:** four times the seed minus 0x96.
- **Constant-store base:** four times the adjusted value.
- **Captured global base:** the signed 32-bit value obtained from the global evaluation described next.

At constant-store-base displacement 0x20, four ordered word stores carry 0x20, 0x2F, a freshly read unsigned byte from displacement 4 converted to a word, and 0x20 again. The byte read occurs between the second and third stores.

After the fourth store, a separate named global is evaluated into the signed 32-bit captured global base. The original global’s width and signedness are **documented_only**.

After that capture, the global nominally at **0x60** is assigned 0x20. This does not establish a 32-bit physical write. Only afterward does the first repeated-region displacement-0x54 word store occur.

If these operations overlap the global storage, preceding stores can affect the capture. The later 0x60 assignment cannot retroactively change the captured value.

### Repeated stores

The first group has four ordered accesses:

| Position | Access |
|---|---|
| First | Word store of four times the traversal word at displacement 0x54 from eight times the seed. |
| Second | Byte store of the constant-store base’s low byte at captured-global-base displacement 0x19. |
| Third | Byte store of the captured global base’s low byte at constant-store-base displacement 0x11. |
| Fourth | Word store of eight times the seed at captured-global-base displacement 0x34. |

Later groups retain these access positions, but use eight times the adjusted value for the first destination base and fourth stored value. The first stored value remains four times the traversal word.

Captured bases and prepared byte operands are not visibly reloaded between groups. Writes that alias their original storage do not substitute current memory contents for these captures.

The exact expanded repetition count remains **documented_only** in this contract. The sequence is not generally equivalent to final-state assignments: repeated stores can matter through overlap, faults, device behavior, or external observation.

### Final captures and global assignments

The final region begins with these ordered events:

- Evaluation of the global nominally at **0xA9** into a 32-bit capture.
- A word capture at displacement 0x74 from four times the traversal word.
- Assignment to the global nominally at **0x3A**.
- A word capture at displacement 0x14 from twice the traversal word.
- A word capture at displacement 4 from the constant-store base.

The original 0xA9 access width and signedness are unresolved. The resulting capture is 32 bits.

The 0x3A assignment requires particular care: the adjusted value is first converted to an eight-bit plain-character value, then multiplied by eight and increased by 0x30 after integer promotion. Plain-character signedness and the undeclared global’s destination conversion are unresolved. The expression is **not established as a byte store** or as an eight-bit final result.

The displacement-0x14 capture after this assignment eventually becomes the third transfer argument. Any overlap with the global assignment must therefore respect that ordering.

Explicit derived byte writes follow, including 0x6C at constant-store-base displacement 8 and prepared low-byte values at displacements 0x0D and 9. A self-base word store at displacement 0x54 from twice the traversal word precedes the next global assignment.

The low eight bits of the 0xA9-derived capture are assigned to the global nominally at **0x67**. This establishes the assignment operand’s width, not the global’s physical write width.

A word at displacement 0x44 from twice the traversal word is then read. After that read, the 0x67 global is evaluated for assignment to the global nominally at **0x21**. Neither global’s declaration is supplied; this is not independently established as a physical byte-to-byte copy.

The displacement-0x44 capture supplies a derived byte write and a word store at captured-global-base displacement 0x54. A variable-count signed right shift supplies another derived byte write. The captured-global-base displacement-0x54 word is subsequently overwritten with the constant-store base.

A word at constant-store-base displacement 0x40 is captured before being stored at that base’s displacement 0x10. Intervening stores also update captured-global-base displacements 0x74 and 0x44.

The 0x67 global is freshly evaluated for an explicit byte store at constant-store-base displacement 9. A byte store at twice-the-traversal-word displacement 9 and a word store at constant-store-base displacement 0x44 follow. The word at constant-store-base displacement 0x54 is then captured as the **intermediate destination base**. After this capture, the 0x67 global is freshly evaluated again for another explicit byte store at constant-store-base displacement 9.

Thus three separate 0x67 evaluations are represented: one for the 0x21 global assignment and two for explicit derived byte stores. They are not reuse of one initial low-byte capture. The derived destinations retain eight bits; source-global access widths and conversions remain unresolved.

### Late updates and transfer

The earlier displacement-0x74 capture’s low byte is written at intermediate-destination displacement 0x0D. The earlier displacement-0x14 capture is stored at displacement 0x54 from twice the traversal word.

A separate word is captured at constant-store-base displacement 0x14. Its low byte is used later; this capture is **not** the third transfer argument.

Further writes place the earlier displacement-0x74 capture’s low byte at twice-the-traversal-word displacement 0x11, then place the intermediate destination base’s low byte and full word into the constant-store-base region.

A fresh word at displacement 4 from twice the traversal word becomes the **late traversal base**. A halfword 0x65 is stored through twice that base.

The late-traversal-base displacement-0x64 word is captured. The intermediate destination then receives a byte at displacement 0x11 and the word value 100 at displacement 0x54. Next, the late-traversal-base displacement-0x74 word is captured.

A separate destination base is freshly loaded from displacement 0x64 of twice the traversal word. A byte at twice-the-traversal-word displacement 9 receives the late traversal base’s low byte.

The final two memory writes are explicit word stores, in this order:

- The captured late-traversal-base displacement-0x64 value is stored at displacement 0x54 from the freshly loaded destination base.
- That destination base is stored through twice the captured displacement-0x64 value.

The final unresolved transfer receives captured values:

| Argument | Value |
|---|---|
| First | 0x72 |
| Second | Late-traversal-base displacement-0x64 capture |
| Third | Earlier displacement-0x14 capture from twice the traversal word |
| Fourth | Late-traversal-base displacement-0x74 capture |

The last writes do not cause argument-source rereads.

## Side effects

### Access layouts

| Access category | Established representation | Unresolved properties |
|---|---|---|
| Explicit derived byte accesses | Eight-bit destinations; explicitly unsigned eight-bit sources where stated | Native instruction realization and plain-character interpretation |
| Explicit derived halfword stores | Sixteen-bit stores of 0x3A and 0x65 | Alignment and byte order |
| Explicit derived word accesses | Thirty-two-bit reads and writes | Alignment, byte order, atomicity |
| Dependency results | Thirty-two- and sixty-four-bit captured quantities | Complete calling convention |
| Named globals | Conversions and assignment ordering described below | Physical access width, declaration signedness, extent, destination conversion |

For named fixed-location globals:

| Nominal location | Established expression or use |
|---|---|
| 0x01 | Assignment operand explicitly narrowed to eight bits |
| 0x05 | Source evaluated and converted to unsigned 32 bits |
| 0x15 | Assignment operand explicitly narrowed to eight bits |
| 0x21 | Assignment from a separate evaluation of the 0x67 global |
| 0x3A | Assignment of the promoted arithmetic expression following plain-character conversion |
| 0x54 | Assignment of a signed-word doubling expression |
| 0x60 | Assignment of constant 0x20 |
| 0x67 | Assignment of an explicitly narrowed eight-bit operand; three later evaluations |
| 0xA9 | Source evaluated into a 32-bit capture |

**Every row’s original global-access width and signedness is documented_only.** Neither nominal address nor operand width supplies the missing declaration.

Derived displacements include 1, 4, 5, 8, 9, 0x0D, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These do not establish structure fields or object boundaries.

### Ownership, state, and errors

No direct allocation or release is identifiable. Dependencies may allocate, retain, release, or invalidate memory. No input or derived value has an established ownership transfer.

No rollback, lock, transaction boundary, global restoration, or explicit recovery is represented. Earlier effects may remain after a later failure.

Fault signaling, exception behavior, concurrency, reentrancy, and atomicity are **documented_only**.

## Dependencies

Only F-e845dbeaff03 has a supplied opaque function identity. No opaque IDs are supplied for the unresolved dependencies or final target; none are invented here.

Target identity, complete calling convention, ownership effects, global preservation, failure behavior, and return behavior remain **documented_only**, except for the displayed argument preparation and result uses.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Truncating input arithmetic.** Under a truncating 32-bit execution model, third input 0x01000001 supplies 0x00000100 at its early eight-bit-shifted argument position. This does not establish signed-overflow behavior independently.

2. **Wide extraction.** Logical right shift of the 64-bit value 0x1234567887654321 by 36 produces 0x01234567. Narrowing to its low word first is not equivalent.

3. **Explicit unsigned-byte widening.** If the explicitly addressed derived displacement-5 byte is 0xE1, its widening word store receives 0x000000E1.

4. **Undeclared 0x05 source.** If its source value is unsigned 0xE1, conversion produces base 0x000000E1. If the declaration instead supplies signed value −31, conversion produces 0xFFFFFFE1. If it supplies unsigned 0x1E1, the base is 0x000001E1. The body alone does not select among these declarations or constrain the base to eight bits.

5. **Capture boundary.** If the 0x60 global assignment overlaps captured-global-base storage, repeated stores still use the value captured before that assignment. Overlap with the preceding fourth constant store can affect the capture.

6. **Fresh 0x67 evaluations.** If successive evaluations convert to low-byte values 0xAB, 0xCD, and 0xEF, the two derived byte destinations receive 0xCD and 0xEF. The earlier 0x21 assignment follows its own source and destination conversions; its physical extent is not prescribed.

7. **0x3A expression distinction.** For adjusted value 1, the represented assignment expression is 0x38. For a plain-character conversion yielding −1, it is 0x28; for one yielding 255, it is 0x828. Whether the global retains only eight bits is unresolved.

8. **Last writes and captures.** If the late displacement-0x64 capture is 0x1000 and the final destination base is 0x2000, the last word writes place 0x1000 at 0x2054, then 0x2000 at 0x2000. The second transfer argument remains 0x1000.

9. **Interrupted dependency.** A nonreturning early dependency prevents any guarantee of later direct writes. No rollback of prior effects is required.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended data model.
- Complete incoming state and dependency contracts.
- Original declarations, physical widths, signedness, and extents of all named globals.
- Global-source and global-destination conversions not fixed by explicit surrounding conversions.
- Reachability and fidelity of the represented control flow.
- Signed overflow, plain-character signedness, address overflow, byte order, alignment, and variable-shift behavior.
- Validity of low-address accesses and allocation boundaries.
- Exact expanded repeated-store count.
- Ownership, lifetimes, concurrency, and error signaling.
- Final target identity and eventual return behavior.

**[INFERENCE]:** Repeated offsets and self-value stores suggest structured state manipulation, but do not establish a list, tree, reference-counting scheme, or other named structure.

## Evidence

This contract uses static inspection of the supplied body only. Prior prose, comments, and reviewer assertions are not independent behavioral evidence.

Explicit access types support the represented derived-access widths. Surrounding conversions support result widths for named-global uses, but absent declarations do not support claims about those globals’ physical access widths or signedness.

Separate source evaluations and captured-value dependencies establish the stated ordering, including the global-capture boundary, three 0x67 evaluations, final two word writes, and transfer arguments.

No tools, dependency inspection, implementation execution, runtime tests, traces, or architecture validation were available. Acceptance examples have not been run. No snapshot hash or independently verified provenance is asserted.
