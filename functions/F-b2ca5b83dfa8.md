<!-- Trusted provenance: F-b2ca5b83dfa8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b2ca5b83dfa8

## Purpose

F-b2ca5b83dfa8 executes an ordered sequence of unresolved indirect dependencies, transforms values obtained from those dependencies, performs mixed-width memory updates, and invokes a final unresolved dependency.

The supplied static representation does not establish an application-level purpose. Address-shaped values, repeated offsets, self-referential stores, and character-like constants do not establish allocation, list maintenance, formatting, initialization, or device control.

This contract distinguishes:

- **Established static evidence:** explicit operations, data dependencies, access widths where available, and ordering in the supplied representation.
- **Inferred intent:** interpretations suggested by patterns but not required behavior.
- **documented_only:** unresolved behavior requiring dependency contracts, global declarations, execution-environment information, or independent machine-level validation.

The operation is not a pure transformation of its three explicit arguments. Entry execution state, secondary dependency results, global values, and reachable memory also influence its effects.

## Interface

### Explicit inputs and result

| Element | Width and interpretation | Established use |
|---|---|---|
| First argument | Opaque 32-bit value | Forwarded unchanged to F-dep-001. |
| Second argument | Opaque 32-bit value | Forwarded unchanged to F-dep-001. |
| Third argument | Unsigned 32-bit value | Logically shifted right by four before forwarding to F-dep-001. |
| Result | No declared return value | No success code, error code, or returned object is established. |

No explicit length, capacity, ownership indicator, callback table, or error-output location is present.

Normal completion requires every preceding dependency and memory access to complete, and the terminal dependency to return. The declared interface provides no result value when that happens.

### Implicit inputs

A control-flow-related entry quantity determines the first indirect target through addition of `0xffe`. Another entry quantity supplies shifted 32-bit arguments to early dependencies.

Later calls consume secondary result state not expressed solely through ordinary declared return values. Its calling-convention meaning, preservation rules, and relationship to preceding calls are **documented_only**. It must not be replaced with zero or assumed stable.

### Widths, addresses, and layouts

The visible data path includes:

- 8-bit reads and writes;
- 16-bit writes;
- 32-bit reads, writes, address calculations, and arithmetic quantities;
- 64-bit dependency results separated into low and high 32-bit portions.

Byte stores retain the low eight bits. Explicit byte loads used numerically are zero-extended. In particular, a byte loaded at `+0x05` can select a subsequent word access through a numeric base between 0 and 255; it is not a full-width pointer load.

Observed offsets include `+0x01`, `+0x04`, `+0x05`, `+0x08`, `+0x09`, `+0x0d`, `+0x10`, `+0x11`, `+0x14`, `+0x15`, `+0x19`, `+0x20`, `+0x24`, `+0x34`, `+0x40`, `+0x44`, `+0x54`, `+0x64`, and `+0x74`.

These do not establish one structure layout. No object size, alignment guarantee, disjointness, or ownership relationship follows from the offsets.

The early global read at fixed address `0x05` is converted to an unsigned 32-bit quantity. Its underlying storage width is **documented_only** because the supplied material does not include that global’s declaration. This read is distinct from explicit byte loads at derived bases’ `+0x05`.

## Behavior

### Dependency-driven prefix

F-dep-001 receives four visible arguments, in order:

1. The first explicit input.
2. The second explicit input.
3. The unsigned third input logically shifted right by four.
4. The additional entry quantity shifted left by ten.

The third input’s low four bits do not contribute to its forwarded value. This is an argument-level property, not a guarantee of identical overall execution for otherwise similar invocations.

An extensive indirect-call prefix follows. Targets use control-flow constants or code-location references with displacement `0xffe`. Calls with no visible arguments remain distinct events and may have effects.

The call data path includes shifted low words, separately forwarded high words, logical extraction from 64-bit results by shifts of 36 and 44, masks, duplicated arguments, explicit zeros, and secondary result state. Some earlier results remain live across many intervening calls. There is no visible branch or loop controlling this prefix.

Dependency identities and application-level meanings remain unresolved. Similar argument shapes do not establish interchangeable calls.

### Arithmetic interpretation

Unsigned right shifts are logical. High/low word separation is a bit operation and does not establish memory endianness.

Under a conditional 32-bit bit-vector model, left shifts and address scaling discard bits above bit 31. Intermediate truncation remains significant; successive shifts must not be interpreted as unbounded arithmetic.

The representation also uses signed 32-bit shifts and multiplication. Portable semantics for signed overflow, left shifts of negative values, and exceptional right-shift counts are not established. Machine-level resolution is **documented_only**.

A selector near the end of the prefix is obtained by shifting a 32-bit result left by eight, retaining the low 15 bits, and logically shifting right by six. Under the bit-vector model, it ranges from 0 through 508 in multiples of four. Twice that selector ranges from 0 through 1016 in multiples of eight.

### Direct-memory phase: initial bases and ordering

The following descriptive labels identify values, not application objects:

| Label | Derivation |
|---|---|
| High-result base | High 32 bits of the final 64-bit prefix result. |
| Low-result base | Low 32 bits of that result, scaled by 256. |
| Tag base | An earlier result shifted left by 25. |
| Shift-derived base | Another earlier result multiplied by \(2^{25}\). |
| Selector base | Twice the bounded selector. |
| Saved prefix value | An earlier 32-bit result shifted left by eight and retained into the memory phase. |

The first direct effects preserve this order:

- A word at the high-result base’s `+0x14` receives the tag-derived value.
- A byte at the tag base’s `+0x09` receives the low byte of the high-result base.
- A word at the low-result base’s `+0x54` receives the shift-derived base.
- The tag base’s `+0x09` receives a second byte write, now from the tag-derived value.

Under the stated bit-vector model, the second byte is zero. The first write remains a separate observable event.

The shift-derived `+0x14` word is cleared before a byte is read from its `+0x05`. The selector-based `+0x14` word is then cleared before that byte, zero-extended, is stored as a word at the shift-derived `+0x34`. A later read obtains the shift-derived `+0x14` word, followed by another selector-based clear and two byte stores at selector base `+0x15`.

The read of the cleared word must not automatically be treated as zero. Intervening storage may overlap it, or the environment may give accesses side effects.

### Early global sampling and linked updates

After those selector-based byte stores, the operation reads the global at fixed address `0x05` and retains its unsigned 32-bit conversion as an **early global-derived base**.

The ordering is significant:

**Global read at `0x05` → byte write at fixed `0x01` → byte write at early global-derived base `+0x15`.**

The fixed `0x01` store carries the low byte of the selector base. The derived `+0x15` store carries the low byte of the selector. The global-derived base is already captured before either store; it is not resampled afterward.

Subsequent accesses use this same captured base at `+0x54`: a word is read and saved before that location is replaced with the previously obtained shift-derived `+0x14` value. Call the saved word the **link value**. Other intervening effects include a byte publication of the saved prefix value at shift-derived `+0x11`, a word publication through the earlier loaded value’s `+0x54`, and clearing that `+0x11` byte.

The following linked/scaled phase includes:

- Reads at `+0x74` selecting destinations for `+0x54` writes.
- Self-referential word stores at the link value’s `+0x24`.
- Repeated byte stores at a selected base’s `+0x09`.
- Multiple replacements of selector-based `+0x14`.
- A fixed word write at `0x54` carrying twice the link value.
- A fixed byte write at `0x15` carrying the low byte of the selector base.
- Writes through fourfold- and eightfold-scaled link values.

One nested update reads selector base `+0x74` for a destination and reads the same field again for the value written at that destination’s `+0x54`. Both reads are present. Stable-memory equivalence is not established, nor is the evaluation order between the two reads independently resolved.

Further traversal combines full-word reads at `+0x04`, `+0x64`, and `+0x74` with explicit byte reads at `+0x05`. A byte-derived base plus `0x74` supplies another word. Stores then affect `+0x09`, `+0x0d`, `+0x14`, `+0x15`, `+0x44`, and `+0x54`, including self-reference and repeated replacement.

Byte writes at `+0x15` overlap the address range of a word at `+0x14`. Endianness determines which word bits change. These effects cannot generally be treated as independent field assignments.

### Constant-bearing writes and publication

For the remaining description:

- **Fourfold link base** is four times the saved link value.
- **Adjusted base** is the fourfold link base minus `0x96`.
- **Companion base** is four times the adjusted base.
- **Traversal value** is the later word selected through a byte-derived `+0x74` access.
- **Doubled traversal base** is twice that traversal value.
- **Fourfold traversal base** is four times that traversal value.

These arithmetic relationships use the conditional 32-bit model where overflow would otherwise be unresolved.

The constant `0x3a` is written at three widths: a byte through the fourfold traversal base, a halfword through the eightfold traversal base, and a word at fourfold traversal base `+0x20`.

The companion base’s `+0x20` then receives four ordered word writes:

- `0x20`;
- `0x2f`;
- a zero-extended byte read from companion base `+0x04`;
- `0x20` again.

The byte read occurs between the second and third writes.

Next, a global word is sampled as the **publication base**. **This global read precedes the fixed word write of `0x20` at address `0x60`.** The publication base remains the sampled value, even if the fixed write or subsequent accesses could overlap its source.

A repeated four-effect publication pattern follows:

- A destination’s `+0x54` receives the fourfold traversal base.
- Publication base `+0x19` receives the low byte of the companion base.
- Companion base `+0x11` receives the low byte of the publication base.
- Publication base `+0x34` receives the destination base.

The first destination base is eight times the original link value. Later groups use eight times the adjusted base. The byte values and base quantities are retained values, not fresh global reads for each group.

The representation contains explicit repeated groups without a conditional repetition test. Their ordered writes must not be collapsed where access count or order is observable. A separately validated total repetition count is **documented_only**; this contract does not provide an exact whole-trace count oracle.

### Final saved reads and fixed-address effects

At the final-phase boundary, the operation reads a word at fixed address `0xa9`, then a word at fourfold traversal base `+0x74`.

**After both reads, but before reading doubled traversal base `+0x14` or companion base `+0x04`, it writes a byte at fixed address `0x3a`.**

That byte is the low eight bits of eight times the adjusted base plus `0x30`. The offset is numeric addition, not text formatting. The subsequent `+0x14` and `+0x04` reads capture values used later; they must not be moved before the fixed `0x3a` store without an established absence of interference.

The phase also publishes low bytes at `+0x0d`, stores `0x6c` at companion base `+0x08`, updates companion `+0x09`, and writes a self-reference to doubled traversal base `+0x54`.

The low byte of the saved fixed-`0xa9` word is written to fixed address `0x67`. A derived word read at doubled traversal base `+0x44` occurs next. The assignment to fixed address `0x21` then **freshly reads the byte at `0x67`**. It does not simply reuse the byte previously published there.

There are two further fresh byte reads at fixed `0x67`, each supplying a companion-base `+0x09` store:

- The first follows intervening derived writes involving `+0x10`, `+0x44`, `+0x54`, and `+0x74`.
- Before the second, additional writes affect doubled traversal base `+0x09` and companion base `+0x44`, and a word is read from companion base `+0x54`.

Neither later read may be replaced by the initial publication value without established non-aliasing and stable-memory behavior.

### Remaining finalization and terminal dependency

The word obtained from doubled traversal base `+0x44` supplies a companion `+0x10` byte, publication-base `+0x54` updates, and a shifted byte at doubled traversal base `+0x01`.

The shift is a signed right shift whose count comes from the companion base’s low byte. Negative-value behavior and counts outside 0–31 are **documented_only**.

A word read from companion base `+0x40` later replaces the earlier byte publication at companion `+0x10` with a full-width store. The saved companion `+0x04` word is published at publication base `+0x74`. The saved doubled-traversal `+0x14` word later replaces its `+0x54` self-reference.

Additional final effects include:

- Byte publications from the saved fourfold-traversal `+0x74` word.
- A word read at companion `+0x14`, later used through its low byte.
- A halfword write of `0x65` through twice a value loaded from doubled traversal base `+0x04`.
- A word write of decimal 100 to a derived `+0x54`.
- Further reads at `+0x64` and `+0x74`.
- A word store through twice a value loaded from `+0x64`.

F-dep-004 receives four visible arguments: `0x72`, the later selected `+0x64` word, the saved doubled-traversal `+0x14` word, and the later selected `+0x74` word. Target identity and return behavior remain unresolved.

## Side effects

The operation is not pure, read-only, atomic, or transactional. Dependencies may add effects beyond the direct accesses described here.

Repeated writes, overlapping widths, captured values, and fresh reads are separate obligations. Final-state equivalence alone does not preserve the represented behavior for side-effecting memory or observers of intermediate accesses. Physical visibility, compiler ordering guarantees, and concurrency semantics are **documented_only**.

Fixed low addresses are part of the representation. They are not automatically valid RAM, null-pointer errors, or device registers.

Successful completion requires valid dependency targets and valid reached accesses with suitable permissions, alignment, mapping, and lifetime. No explicit null checks, bounds validation, retry, rollback, or error translation are visible. Faults or nonreturning dependencies can leave earlier effects committed.

No allocation, release, ownership transfer, or reference-count protocol is established. Unknown dependencies must not be assumed to preserve globals or to own or release memory.

## Dependencies

The dependency map resolves no external dependency identities. These opaque IDs are document-local references.

| ID | Role | Established contract |
|---|---|---|
| F-dep-001 | Entry indirect dependency | Four visible arguments; target depends on entry control-flow state. |
| F-dep-002 | Prefix dependency family | Ordered unresolved calls consuming transformed and secondary-result values. |
| F-dep-003 | Final prefix dependency | Supplies the 64-bit result immediately before direct memory effects. |
| F-dep-004 | Terminal dependency | Four visible arguments beginning with `0x72`; return behavior unresolved. |

F-dep-002 groups call sites for discussion. It does not imply one shared implementation, preservation convention, or ownership contract.

## Acceptance examples

These are conditional static requirements, not observed executions.

1. **Unsigned input reduction.** Third inputs `0x12345670` and `0x1234567f` both forward `0x01234567` to F-dep-001. Input `0xffffffff` forwards `0x0fffffff`. Overall execution equivalence is not implied.

2. **Selector boundary.** Under 32-bit bit-vector arithmetic, selector-source value `0x7f` produces selector 508 and selector base 1016.

3. **Initial byte replacement.** If the high-result base ends in `0xab`, the first tag-base `+0x09` store carries `0xab`; the second carries zero under the shift model. Both events remain in the trace.

4. **Early global capture.** If the read at `0x05` yields converted base `0x40`, the later derived byte store targets `0x55`. The fixed `0x01` byte store occurs between that read and derived store. A potentially overlapping fixed write does not cause the base to be resampled.

5. **Publication-base sampling.** If the publication global yields base `0x200`, subsequent publication uses that captured base even if the later fixed `0x60` word write could alter the global’s storage.

6. **Final fixed-byte arithmetic.** Under the bit-vector model, an adjusted base of `0x1234` produces byte `0xd0` at fixed `0x3a`. The write occurs after the fixed `0xa9` and derived `+0x74` reads, but before the saved `+0x14` and companion `+0x04` reads.

7. **Fresh fixed-byte reads.** If an admissible memory model returns different bytes on successive reads of `0x67`, fixed `0x21` and the later companion `+0x09` stores receive their respective freshly read bytes. Reusing the initial publication byte is not equivalent.

8. **Intermediate constants.** The companion `+0x20` trace retains all four word writes, including `0x2f` and the byte-derived word.

9. **Partial completion.** An inaccessible derived destination can stop execution after earlier writes. No rollback or error result is established. Reaching F-dep-004 alone does not prove normal completion.

## Uncertainties

The following remain **documented_only**:

- Application purpose and field meanings.
- Exact dependency identities, contracts, and secondary-result conventions.
- Entry-state requirements and complete calling convention.
- Underlying declaration and access width of the global at `0x05`.
- Endianness, alignment requirements, and low-address mapping.
- Machine semantics for signed overflow and exceptional shifts.
- Alias relationships, concurrency, and side-effecting memory.
- Evaluation ordering within expressions containing multiple reads.
- Dependency ownership and lifetime effects.
- Independently validated publication repetition count.
- Fidelity of unusual control-flow representation.
- Terminal target and reachability of normal return.

## Evidence

This contract uses only the supplied static representation and dependency map. Prior prose, reviewer claims, and source comments are not independent proof.

The representation establishes the early `0x05` global sampling and its position before fixed `0x01` and derived `+0x15` writes; publication-global sampling before the fixed `0x60` write; the fixed `0x3a` byte store between the specified saved reads; and fresh `0x67` reads after intervening accesses.

It also establishes explicit input widths, bit extractions, mixed-width accesses, repeated stores, fixed-address effects, and the terminal argument tuple. Dependency implementations, complete global declarations, memory-map documentation, and independent machine-level validation were not supplied.

No runtime tests have been performed.
