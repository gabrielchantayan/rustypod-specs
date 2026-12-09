<!-- Trusted provenance: F-fb33feee1a26; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fb33feee1a26

## Purpose

F-fb33feee1a26 performs an ordered sequence of indirect invocations, retains and transforms dependency results, modifies computed-address and fixed storage, and reaches an unresolved indirect transfer.

No application-level purpose is established. Repeated offsets, scaled addresses, and character-like constants do not independently establish objects, text processing, or a protocol.

This contract distinguishes:

- **Established static evidence:** represented value widths, conversions, access forms, dependencies, and local ordering.
- **[INFERENCE]:** consequences requiring explicitly stated arithmetic or memory assumptions.
- **documented_only:** unresolved behavior without an executable acceptance requirement.

Requirements apply only when execution reaches the relevant operation. No runtime tests have been performed.

## Interface

### Explicit inputs and output

| Item | Represented width | Use |
|---|---:|---|
| First input | 32 bits | Forwarded unchanged to F-dep-001. |
| Second input | 32 bits | Forwarded unchanged to F-dep-001. |
| Third input | Signed 32 bits | Forwarded to F-dep-001 and shifted left nine positions for another argument. |
| Explicit output | None | No return payload or status value is represented. |

The inputs are not established as pointers, lengths, handles, or owned resources.

### Implicit inputs

Implicit inputs include incoming return-link state, dependency results, incompletely recovered register-carried quantities, fixed storage, computed-address memory, and the final transfer target.

Some dependency results are represented as 64-bit quantities. Their low and high portions are their numerically least and most significant 32 bits, independently of memory byte order.

### Width and layout boundaries

Explicit computed-address accesses distinguish 8-bit, 16-bit, and 32-bit transfers. A represented unsigned 8-bit load subsequently converted to an unsigned 32-bit value is zero-extended.

**Named fixed-storage accesses require a separate rule.** Their declarations are absent. An 8-bit value supplied to a named global does not establish an 8-bit storage write. Likewise, conversion of a global to a 32-bit value does not establish a 32-bit or unsigned 8-bit source read.

| Fixed-storage location | Established value-level behavior | Unresolved storage behavior |
|---|---|---|
| 0x05 | Freshly evaluated and converted to unsigned 32 bits. | Original load width, signedness, and extension before conversion. |
| 0x01 | Receives a value explicitly narrowed to eight bits from the narrow base. | Store width and destination conversion. |
| 0x15 | Receives another explicitly eight-bit-narrowed narrow-base value. | Store width and destination conversion. |
| 0x54 | Receives the retained word shifted left once. | Named-global store width and conversion. |
| 0x60 | Receives numeric value 0x20. | Named-global store width and conversion. |
| 0x3a | Receives a character-conversion-based arithmetic expression. | Character signedness, destination type, and store width. |
| 0x67 | Receives an explicitly eight-bit-narrowed retained value; is freshly evaluated three times afterward. | Store width, each load width, signedness, and conversions. |
| 0x21 | Receives the value freshly evaluated from 0x67. | Source access width, destination access width, and destination conversion. |
| 0xa9 | Is evaluated into a retained 32-bit quantity. | Original load width, signedness, and conversion into that quantity. |
| Separate fixed storage supplying the loaded base | Is evaluated into a signed 32-bit quantity. | Original load width and conversion. |

These addresses identify storage references, not independently recovered object extents. Named globals may overlap smaller storage references. Explicit pointer accesses that happen to reach the same addresses retain their own represented widths.

### Preconditions and errors

No local checks validate arguments, indirect targets, arithmetic, address accessibility, alignment, storage extents, or permissions.

Progress requires reached dependencies to return compatibly and reached memory operations to succeed. These are environmental prerequisites, not checked conditions.

No rejection status, exception translation, rollback, or recovery path is established. Fault delivery, dependency failure, and nonlocal exits remain **documented_only**.

## Behavior

### Invocation phase

F-dep-001 receives four displayed 32-bit arguments: the first input, second input, third input, and the third input shifted left nine positions. Its target depends on incoming return-link state plus 0xffe.

An extended ordered invocation sequence follows. Subsequent targets are formed from embedded address-like quantities with the same displacement. No explicit input-dependent branch, loop condition, status check, or early return controls this sequence in the representation.

F-dep-002 groups these remaining pre-memory invocation sites for documentation only. It does not assert a common implementation or calling convention. Sites consume newly returned results, retained older results, low and high 32-bit portions, explicit zeros, masks, shifts, and incompletely recovered register-carried quantities.

A site without displayed arguments remains an invocation event; it does not establish a recovered zero-argument interface. Dependencies may have arbitrary unresolved effects. Older retained results must not be replaced by newer results merely because their widths match.

The complete site-by-site invocation contract remains **documented_only**.

### Arithmetic and memory anchors

Under **[INFERENCE: compatible wrapping 32-bit arithmetic]**, address scaling and shifts retain 32-bit results. An eight-position left shift followed by an unsigned eight-position right shift retains the original low 24 bits.

Signed multiplication, signed left shifts, integer-to-address conversion, and overflowing address calculations have no established portable interpretation. Numerical consequences requiring wrapping arithmetic are conditional.

The following descriptive anchors are numerical values, not recovered allocations:

| Anchor | Derivation |
|---|---|
| High-result base | High 32 bits of the final dependency result before direct mutation. |
| Scaled-result base | Low 32 bits of that result multiplied by 256. |
| Shifted base | An earlier primary result multiplied by 2²⁵. |
| Retained shifted value | A different earlier result shifted left 25 positions. |
| Narrow field | An earlier result shifted left eight positions, masked with 0x7fff, then logically shifted right six positions. |
| Narrow base | Twice the narrow field. |
| Converted fixed-storage base | Fresh evaluation of fixed storage at 0x05, converted to unsigned 32 bits. |
| Retained word | Explicit 32-bit read at converted fixed-storage base plus 0x54, captured before overwrite. |
| Reduced quantity | Four times the retained word, minus 0x96. |
| Derived base | Four times the reduced quantity. |
| Loaded base | Signed 32-bit value obtained from separate fixed storage before repeated writes. |
| Doubled base | Twice a later explicit 32-bit read through an explicitly unsigned-byte-derived address plus 0x74. |
| Four-scaled base | Four times that same later 32-bit value. |

The converted fixed-storage base is **not** established as byte-derived or restricted to 0–255. Later explicitly unsigned-byte-derived bases are distinct.

Under compatible fixed-width shifts, the narrow field ranges from zero through 508 in multiples of four; the narrow base ranges from zero through 1,016 in multiples of eight. These ranges do not establish accessible storage.

### Opening mutations

The opening writes retain the shifted value at high-result base plus 0x14, copy the high-result base’s low byte to retained shifted value plus 9, and place the shifted base at scaled-result base plus 0x54. The byte at retained shifted value plus 9 is then overwritten with the retained shifted value’s own low byte.

The shifted-base offset-0x14 word is cleared before an explicit unsigned byte is read at shifted base plus 5. A narrow-base offset-0x14 word clear intervenes before that byte is zero-extended into a word at shifted base plus 0x34. The shifted-base offset-0x14 word is then read.

**[INFERENCE: ordinary stable memory and compatible addressing]** this read yields zero. The intervening potentially overlapping clear cannot introduce nonzero bytes, and the offset-0x34 word write does not overlap the offset-0x14 word.

That read remains a distinct access event. After another narrow-base offset-0x14 clear, two successive explicit byte writes at narrow base plus 0x15 use the read word’s low byte. Under the same assumptions, both write zero.

### Middle mutation region

The evaluation at fixed storage 0x05 occurs after the opening mutations. Its unsigned 32-bit conversion is retained as the converted fixed-storage base. Neither its original width nor its extension behavior is established.

The subsequent named-global assignment at 0x01 supplies the narrowed narrow-base value. An explicit byte write at converted fixed-storage base plus 0x15 supplies the narrow field’s low byte. The function then captures the explicit offset-0x54 word as the retained word and overwrites that storage with the opening cleared-word result.

Other early effects include temporary and replacement byte writes at shifted base plus 0x11, and an explicit word write at the cleared-word result plus 0x54. Under the stable-memory zero conclusion, that latter destination is address 0x54; this explicit word access is distinct from the later named-global assignment there.

The region combines retained values with fresh explicit byte and word reads. Duplicate self-value writes and repeated low-byte writes remain distinct events. A retained word remains available after its source storage is overwritten.

Important value relationships include:

- Retained-word-plus-0x24 storage repeatedly receives the retained word itself.
- Narrow-base offset-0x14 storage receives temporary scaled values and repeated retained-word replacements.
- The named global at 0x54 receives the retained word shifted left once.
- The named global at 0x15 receives the explicitly narrowed narrow base.
- Four times the retained word becomes a recurring address and stored value.
- Fresh unsigned-byte reads lead to separate offset-0x74 word reads; the later of these supplies the doubled and four-scaled bases.

Explicit accesses include byte offsets 1, 5, 8, 9, 0x0d, 0x10, 0x11, 0x15, and 0x19; word offsets include 4, 0x14, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These are access descriptions, not established fields.

### Constants and repeated writes

A constant group writes 0x3a through an explicit byte access at the four-scaled base, a halfword access at the corresponding eight-scaled value, and a word access at four-scaled base plus 0x20.

Derived base plus 0x20 then receives four ordered word writes: 0x20, 0x2f, a freshly zero-extended unsigned byte from derived base plus 4, and 0x20 again. The byte read occurs after the first two writes.

After obtaining the loaded base from separate fixed storage, the named global at 0x60 receives 0x20. Its storage width is unresolved.

Repeated groups then perform four explicit writes in destination order:

1. Word at an eight-scaled quantity plus 0x54.
2. Byte at loaded base plus 0x19.
3. Byte at derived base plus 0x11.
4. Word at loaded base plus 0x34.

The first word value is the four-scaled base. The byte values are the retained low bytes of the derived base and loaded base, respectively. The initial group uses eight times the retained word for the first address and final value. Following groups use eight times the reduced quantity instead.

No advancing index or intervening load is represented within these groups. This contract does not enumerate their exact multiplicity; repetition-count acceptance remains **documented_only**.

### Final-region retention boundary

The final region begins in this represented order:

| Position | Event |
|---:|---|
| 1 | Evaluate fixed storage 0xa9 into a retained 32-bit quantity. |
| 2 | Explicitly read and retain the word at four-scaled base plus 0x74. |
| 3 | Assign the arithmetic result to named fixed storage 0x3a. |
| 4 | Explicitly read and retain the word at doubled base plus 0x14. |
| 5 | Explicitly read and retain the word at derived base plus 4. |

The 0x3a expression first converts the reduced quantity to a character-width value, then multiplies that converted value by eight and adds 0x30. The character interpretation and destination conversion are unresolved. It is not established as an unconditional byte write of the final expression’s low eight bits.

The first two retained values precede this assignment; the next two follow it. Any overlap consequence depends on the actual fixed-global access width, byte order, addressing, and reachability. A previously retained value is not retroactively changed by a later write.

Before assigning 0x67, explicit writes place the derived base’s retained low byte at doubled base plus 0x0d, 0x6c at derived base plus 8, and the loaded base’s retained low byte at derived base plus 0x0d and plus 9. Doubled base plus 0x54 receives the doubled base as a word.

### Three fresh evaluations of 0x67

The named global at 0x67 receives the low eight bits of the retained 32-bit quantity obtained from 0xa9. This establishes narrowing of the supplied value, not the global’s write width.

An explicit word read at doubled base plus 0x44 follows. The first fresh evaluation of 0x67 then supplies the assignment to named global 0x21. Neither side’s storage width is established.

Before the second evaluation:

- The newly read word supplies an explicit byte at derived base plus 0x10 and a word at loaded base plus 0x54.
- Its signed right-shift result supplies a byte at doubled base plus 1.
- Loaded base plus 0x54 is overwritten with the derived base.
- A fresh word from derived base plus 0x40 is retained before the retained derived-base offset-4 word is written at loaded base plus 0x74.
- That fresh word is written at derived base plus 0x10, and loaded base plus 0x44 receives the doubled base.

The shift count is the derived base’s low eight bits and may exceed 31. Signed-shift and oversized-count behavior remain **documented_only**.

The second fresh evaluation of 0x67 supplies an explicit byte write at derived base plus 9. Doubled base plus 9 then receives the derived base’s retained low byte, and derived base plus 0x44 receives the retained 32-bit quantity from 0xa9. After a fresh word read at derived base plus 0x54, the third evaluation of 0x67 supplies another explicit byte write at derived base plus 9.

The two byte destinations retain the low eight bits after the relevant source conversion. Computed writes may overlap the actual storage read at 0x67. Therefore the three evaluations cannot be replaced by one retained value. Their widths and numerical results remain separately qualified.

### Remaining updates and transfer

The word read at derived base plus 0x54 becomes a destination base. Its offset 0x0d receives the low byte retained from four-scaled base plus 0x74.

The retained doubled-base offset-0x14 word restores doubled base plus 0x54. A fresh derived-base offset-0x14 word is retained. Subsequent explicit writes propagate the retained four-scaled-base word’s low byte, the destination base’s low byte, and the complete destination base.

A fresh doubled-base offset-4 word supplies another base. Twice that base receives halfword 0x65. Its offset-0x64 word is read before the destination-base offset-0x11 byte update. Destination base plus 0x54 receives word value 100, followed by a read of the other base’s offset-0x74 word.

A fresh doubled-base offset-0x64 word supplies a further destination. After a doubled-base offset-9 byte update, that destination’s offset 0x54 receives the earlier offset-0x64 word. Twice that earlier word is the final direct word-write address and receives the newly loaded destination.

F-dep-003 receives four displayed 32-bit arguments: 0x72, the earlier offset-0x64 word, the retained doubled-base offset-0x14 word, and the offset-0x74 word. A return is represented afterward; actual transfer mechanics and normal-return reachability are unresolved.

## Side effects

Effects include ordered invocations, explicit memory accesses, named fixed-storage evaluations and assignments, and the terminal transfer.

Computed addresses may alias each other or fixed storage. Explicit byte writes may partially overlap words. For named globals, overlap extent cannot be determined without their declarations or equivalent access evidence.

Duplicate and overwritten writes remain events, not merely final-state changes. Separate evaluations remain separate observations.

No allocation, release, ownership transfer, lifetime extension, synchronization, or rollback is independently established. Unknown dependencies are not assumed to preserve globals, preserve storage lifetimes, or manage memory.

## Dependencies

| Opaque ID | Role | Established boundary |
|---|---|---|
| F-dep-001 | Initial indirect invocation | Four displayed arguments; target depends on incoming return-link state. |
| F-dep-002 | Remaining pre-memory invocation family | Ordered sites consume transformed, retained, zero, and incompletely recovered quantities. |
| F-dep-003 | Terminal indirect transfer | Four displayed 32-bit arguments beginning with 0x72. |

The F-dep-002 grouping does not establish shared targets or a shared interface.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial forwarding.** Third input 3 supplies third argument 3 and fourth argument 0x600 to F-dep-001. The first two argument bit patterns remain unchanged.

2. **Fixed-width shift.** Under compatible wrapping 32-bit shifts, third-input bit pattern 0x00800000 supplies fourth argument zero.

3. **Explicit byte widening.** An opening unsigned-byte read yielding 0xfe supplies word value 0x000000fe at shifted base plus 0x34. This does not establish equivalent widening for the named global at 0x05.

4. **Converted fixed-storage base.** If the environment’s evaluation and conversion of 0x05 yields 0xfffffffe, that complete unsigned 32-bit value supplies the base. Substituting 0xfe is not justified. Whether such a value is obtainable remains conditional on the missing declaration.

5. **Cleared-word result.** With ordinary stable memory, compatible addressing, and successful accesses, the opening cleared-word read yields zero and both following narrow-base offset-0x15 byte writes supply zero.

6. **Conditional 0x3a overlap.** Assume wrapping addresses, little-endian stable memory, and an eight-bit destination global at 0x3a. Let four-scaled base be 0xffffffc4 and reduced quantity 0x402. The retained word at address 0x38 may be 0x22114455; the subsequent 0x3a assignment then writes 0x40 and changes memory to 0x22404455. The retained word remains 0x22114455. This example does not apply unconditionally to a wider global.

7. **Ordering independent of overlap.** Moving the doubled-base offset-0x14 read before the 0x3a assignment violates the represented order even when a particular execution would produce identical values.

8. **Conditional first copy.** Assume ordinary stable memory and compatible unsigned eight-bit globals at 0x67 and 0x21. If the retained 32-bit value from 0xa9 has low byte 0xaa, the first evaluation of 0x67 supplies 0xaa to 0x21. Wider or differently converted globals require their own interpretation.

9. **Conditional later divergence.** Under an unsigned eight-bit 0x67 declaration, let doubled base be 0x5e and derived base 0x1008. If the second evaluation yields 0xaa and no other intervening write changes 0x67, the following doubled-base-plus-9 byte write changes it to 0x08. The third evaluation then yields 0x08.

10. **Failure boundary.** An inaccessible reached destination has no established graceful rejection contract. A normal return, if reached, has no represented success payload.

## Uncertainties

The following remain **documented_only**:

- Application purpose and semantic input types.
- Complete invocation interfaces, targets, and register preservation.
- Function boundaries and terminal control flow.
- Named-global declarations, access widths, signedness, and conversions.
- Byte order, alignment, address validity, and reachable aliases.
- Signed overflow, address conversion, and oversized shifts.
- Storage extents, ownership, and lifetime.
- Dependency failures, device effects, concurrency, and external error reporting.
- Complete invocation traces and exact repeated-group multiplicity.

The 32-bit conversion at 0x05, the ordering around the 0x3a assignment, and the three fresh evaluations of 0x67 are established. Their underlying fixed-storage widths are not.

## Evidence

This contract uses only the supplied static representation. No tools, dependency resolution, instrumentation, execution, or runtime tests were used.

Explicit pointer access forms support the stated byte, halfword, and word distinctions. Missing named-global declarations do not support equivalent storage-width conclusions from receiving-value widths or narrowing conversions alone.

The final-region ordering establishes retention from 0xa9 and four-scaled base plus 0x74 before the 0x3a assignment, followed by the two specified word reads. The representation separately establishes three evaluations of 0x67 with intervening computed mutations. Those observations support ordering and value-dependency requirements, while leaving fixed-global access extents unresolved.
