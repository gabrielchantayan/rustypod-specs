<!-- Trusted provenance: F-de1521d0ada2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-de1521d0ada2

## Purpose

F-de1521d0ada2 accepts three represented 32-bit inputs, executes an extensive ordered sequence of unresolved indirect calls, performs mixed-width memory reads and writes, and finishes with an unresolved four-argument control transfer.

No domain-level purpose is established. The constants, repeated offsets, and address arithmetic do not establish parsing, formatting, allocation, initialization, or collection management.

This contract distinguishes:

- **Established static evidence:** behavior directly represented in the supplied body.
- **[INFERENCE]:** an interpretation not established by those operations.
- **documented_only:** an unresolved property for which no executable guarantee is supplied.

All behavior is conditional on execution reaching the relevant operation. Reachability, address validity, and successful dependency returns are not established.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First input | 32 bits | Forwarded unchanged to the first indirect call. |
| Second input | 32 bits | No explicit use is represented. |
| Third input | 32 bits, represented as signed | Shifted left by nine and supplied to an early indirect call. |

The first two inputs have no established semantic type or signedness. The third input is not visibly compared as a signed value.

The lack of explicit use of the second input does not prove machine-interface independence. Incomplete call signatures leave open whether dependencies observe additional incoming machine state.

### Implicit inputs

Execution additionally depends on incoming control-link state, calculated call targets, primary and secondary dependency results, existing memory at calculated addresses, fixed-address storage, and the terminal transfer target.

Several results are represented as 64-bit composites whose low and high 32-bit words are consumed separately. This does not establish an eight-byte memory object.

### Outputs and completion

There is no explicit returned value. Observable effects consist of dependency invocations, represented memory accesses, and terminal control transfer.

The terminal target receives four represented arguments. Ordinary return from F-de1521d0ada2 is conditional on that target returning. No success status, error status, returned object, or output-buffer interface is established.

### Preconditions

Normal completion requires executable targets, compatible machine calling conventions, meaningful result-register contents, supported memory accesses at every reached address and width, and returning dependencies wherever subsequent execution is expected.

No visible checks establish these conditions. Nonzero addresses, heap ownership, alignment, and ordinary object layouts must not be assumed.

## Behavior

### Ordering model

The representation contains an indirect-call phase, a direct-memory phase, and a terminal unresolved transfer. No explicit conditional branch, validation path, or data-dependent loop is visible. The repeated-store region is expanded straight-line activity.

Ordering statements below describe the **abstract sequence of represented accesses and calls**. They do not require every hardware observer to see every access, establish atomicity, or specify target memory ordering.

Dependencies may fault, fail to return, or change memory subsequently consumed by the function.

### Indirect-call phase

The first call receives the first explicit input. Several calls precede the first use of the third input. That early call receives a preceding result shifted left by eight in one argument position and the third input shifted left by nine in another.

Later calls consume combinations of:

- Shifted 32-bit results.
- Separate low and high words of composite results.
- Composite results logically shifted before narrowing.
- Masked low-order fields.
- Explicit zeros.
- Secondary machine results whose production is incompletely represented.
- Previously captured values retained across intervening calls.
- Identical transformed values in multiple argument positions.

A recurring boundary supplies the low composite word shifted left by eight and the unchanged high word separately. Other boundaries transform the high word or use older results rather than the most recent result.

Explicit masks select fields of 24, 22, 21, 20, 19, 18, 17, 16, 14, 13, 12, 11, and one bit. These establish bit selection, not a protocol.

Calls with no represented arguments, unused results, or zero arguments remain calls. No visible result check establishes success before reuse.

### Widths and arithmetic

Words are principally 32 bits; composite results are 64 bits. Byte and halfword accesses are eight and 16 bits respectively.

Under a fixed-width machine interpretation, a 32-bit left shift discards bits beyond bit 31. An unsigned composite shifted right by 36 before narrowing selects its high word shifted right by four; narrowing first would produce different behavior.

Byte stores retain the low eight bits. Halfword stores retain 16 bits. Explicit unsigned byte-to-word conversions zero-extend.

**documented_only:** exact executable treatment of overflowing signed shifts, signed multiplication, address overflow, and signed right shift. Modulo-\(2^{32}\) examples below are explicitly conditional, not a claim that the supplied representation resolves every arithmetic case.

### Captures entering direct mutation

For describing dataflow without assigning object meanings, this contract uses these roles:

| Role | Captured or derived value |
|---|---|
| Shifted seed | An earlier low result word shifted left by 25. |
| Scaled base | A later single-word result multiplied by \(2^{25}\). |
| Shifted payload | A further result shifted left by eight. |
| Small index | Another result shifted left by eight, masked to 15 bits, then logically shifted right by six. |
| Doubled-index base | Twice the small index. |
| Final low/high words | The two words of the last composite result before direct mutation. |

Under fixed-width arithmetic, the small index is a multiple of four from 0 through 508; the doubled-index base ranges from 0 through 1016 in multiples of eight.

The initial access sequence stores the shifted seed as a word at final-high-word plus 0x14, stores the final high word’s low byte at shifted-seed plus 9, stores the scaled base as a word at 256 times final-low-word plus 0x54, and overwrites the earlier byte with the shifted seed’s low byte.

The overwritten byte write remains part of the represented sequence.

### Early calculated and fixed storage

The scaled base’s word at offset 0x14 is cleared. A byte at scaled-base plus 5 is captured; a word clear at doubled-index-base plus 0x14 intervenes before that byte is zero-extended into the word at scaled-base plus 0x34.

The word at scaled-base plus 0x14 is then captured as the **post-clear word**. Another doubled-index clear and two byte writes at doubled-index-base plus 0x15 follow. Both byte writes use the post-clear word’s low byte.

The fixed-storage dependency then proceeds as follows:

| Fixed address | Width and access | Dataflow and ordering |
|---|---|---|
| 0x00000005 | Eight-bit read | Captured and zero-extended as the **fixed-byte base**, before the next fixed write. |
| 0x00000001 | Eight-bit write | Receives the doubled-index base’s low byte. The preceding fixed-byte capture is not reread afterward. |
| 0x00000054 | 32-bit write, later | Receives twice the retained displaced word described below. |
| 0x00000015 | Eight-bit write, later still | Receives the doubled-index base’s low byte. |

After the read at 0x05 and write at 0x01, a byte at fixed-byte-base plus 0x15 receives the small index’s low byte. The shifted payload is used in calculated-address byte and word writes, including a word at post-clear-word plus 0x54.

The word at fixed-byte-base plus 0x54 is captured as the **displaced word** before that location is overwritten with the post-clear word. This captured displaced word supplies subsequent arithmetic and addresses even if its original storage changes.

Further activity uses words loaded at offset 0x74 as bases, writes self-derived values at offset 0x24, and repeatedly updates the doubled-index word at offset 0x14. The fixed word write at 0x54 occurs after a doubled-index offset-0x14 update and before two subsequent writes of the displaced word to that calculated location.

Next, twice-repeated byte writes at doubled-index-base plus 0x15 receive the low byte of four times the displaced word. Only afterward does fixed byte 0x15 receive the doubled-index base’s low byte. Subsequent scaled-address updates follow that fixed write.

These fixed locations are not independent from calculated memory. For example, a calculated access may overlap fixed 0x54 or 0x15. Likewise, clearing a word does not guarantee that its later capture is zero if an intervening calculated write overlaps it.

### Access layouts and retained values

Calculated accesses include:

| Width | Representative offsets or forms |
|---|---|
| Eight bits | Offsets 1, 5, 8, 9, 0x0D, 0x10, 0x11, 0x15, 0x19; scaled addresses without offsets. |
| 16 bits | Scaled addresses without field offsets. |
| 32 bits | Offsets 4, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74. |

This is an access inventory, not one record layout.

The displaced word generates fourfold and eightfold scales. A word loaded through doubled-index-base plus 0x74 is doubled for later use. Other bases arise from word reads at a zero-extended byte value plus 0x74.

Separate byte reads at a calculated base plus 5 occur with intervening writes. They are not interchangeable captures. Repeated self-derived writes at offsets 0x14, 0x24, and 0x54 do not establish a linked-list invariant.

### Constants and repeated updates

A later word obtained through a byte-indexed offset-0x74 read supplies a **constant-region source**. The terminal work base is twice that captured source; the repeated-region link value is four times it.

The body writes 0x3A using an eight-bit access at four times the constant-region source, a 16-bit access at eight times that source, and a word access at the fourfold address plus 0x20.

An **adjusted scale** is formed by subtracting 0x96 from four times the displaced word. The **terminal field base** is four times this adjusted scale.

At terminal-field-base plus 0x20, word writes supply 0x20, then 0x2F. A byte read at terminal-field-base plus 4 supplies a zero-extended word overwrite, followed by another word write of 0x20.

After those overwrites, the function captures a 32-bit word from fixed address **0x087FBBBC** as the **repeated-update base**. This read precedes a 32-bit write of **0x20 to fixed address 0x00000060**.

The captured repeated-update base is retained for subsequent calculated writes; it is not implicitly reloaded after the fixed write or repeated activity. Overlap between fixed 0x60 and calculated destinations remains possible.

The repeated region’s four-access groups write:

- A link word at a scaled destination plus 0x54.
- The terminal field base’s low byte at repeated-update-base plus 0x19.
- The repeated-update base’s low byte at terminal-field-base plus 0x11.
- A scaled word at repeated-update-base plus 0x34.

The initial group uses eight times the displaced word. Subsequent groups use eight times the adjusted scale. Repeated stores cannot be collapsed into final-state assignments without additional assumptions about aliasing and observability.

Exact expanded multiplicity is **documented_only** in this contract; the representation establishes fixed repetition, not a runtime loop bound.

### Terminal fixed-storage dependencies

After the repeated region:

1. A 32-bit word at fixed **0x000000A9** is captured as the **fixed terminal word**.
2. A word at repeated-region-link-value plus 0x74 is captured.
3. Fixed byte **0x0000003A** receives the low eight bits of eight times the adjusted scale plus 0x30.
4. Words at terminal-work-base plus 0x14 and terminal-field-base plus 4 are captured.
5. Several calculated byte writes and a self-derived word write at terminal-work-base plus 0x54 occur.
6. Fixed byte **0x00000067** receives the fixed terminal word’s low byte.

The fixed terminal word is therefore captured before the write at 0x3A and subsequent calculated activity. Later use of its full 32-bit value, including a word write at terminal-field-base plus 0x44, uses the capture rather than a fresh read at 0xA9.

After writing 0x67, the function reads the word at terminal-work-base plus 0x44. It then reads fixed byte 0x67 and writes that byte to fixed **0x00000021**.

Two later byte stores at terminal-field-base plus 9 each obtain their value from a **separate read of fixed 0x67**. Numerous calculated writes intervene between the initial write at 0x67 and these later reads; further writes intervene between the reads themselves.

Consequently, the three reads of 0x67 need not return the initially stored byte or agree with one another. Calculated-address overlap or external mutation may change that storage. The write at 0x21 is also a real intervening access, not an alias-free global assignment.

### Remaining terminal activity and transfer

Terminal activity includes an eight-bit write of 0x6C at terminal-field-base plus 8, captured-byte writes, word updates at offsets 0x10, 0x44, 0x54, and 0x74, and a variable right shift whose count is the terminal field base’s low byte.

The shifted operand comes from the word captured at terminal-work-base plus 0x44. Its shifted result is narrowed to a byte for a store at terminal-work-base plus 1. Signed-shift behavior and counts of 32 or greater remain **documented_only**.

The word captured from terminal-work-base plus 0x14 is later written at that base plus 0x54 and retained for the terminal third argument.

A later word from terminal-work-base plus 4 becomes a final source base. The function writes halfword 0x65 at twice that source base, captures its word at offset 0x64, writes decimal 100 at another calculated offset-0x54 location, and captures the final source base’s word at offset 0x74.

A further word from terminal-work-base plus 0x64 selects another destination. The last two word stores place the captured final-source offset-0x64 word at that destination plus 0x54, then place the destination value at twice the captured word’s address value.

The terminal transfer receives:

| Position | Represented value |
|---|---|
| First | 0x72 |
| Second | Captured word from final-source-base plus 0x64 |
| Third | Earlier captured word from terminal-work-base plus 0x14 |
| Fourth | Later captured word from final-source-base plus 0x74 |

## Side effects

Direct effects include calculated and fixed-address reads and writes, overlapping mixed-width updates, dependency calls, and terminal control transfer.

No endianness is established. A word value does not determine the ordering of its constituent bytes for overlap analysis. No alignment or address-mapping guarantee is available, including for low fixed addresses.

No locking, transaction boundary, rollback, or cleanup path is visible. A fault or nonreturning dependency may leave earlier effects in place.

No allocation, release, retention, reference-count, or ownership-transfer contract is established. Unknown dependencies may perform any of these operations. Their absence as named operations does not prove their absence at runtime.

Reentrancy and concurrency safety are not established.

## Dependencies

Dependency references below are opaque document-local boundary IDs, not recovered identities.

| Reference | Established boundary | Unresolved properties |
|---|---|---|
| F-000000000001 | First indirect call; receives the first input; target depends on incoming control-link state. | Identity, calling convention, results, side effects, ownership, return behavior. |
| F-000000000003 | Collective reference for intervening unresolved indirect-call boundaries. | Individual identities, identity sharing, complete arguments, secondary results, memory effects, failures. |
| F-000000000002 | Terminal transfer receiving the four arguments specified above. | Target identity, ordinary-call versus other transfer semantics, return behavior. |

No global-memory preservation, memory ownership, or secondary-result preservation is assumed across these boundaries.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Input transformation

If F-000000000001 is reached, its first represented argument equals the first input word.

Assuming modulo-\(2^{32}\) shifting, third input 1 supplies 0x200 in its early argument position; third input 0x00800000 supplies zero after the nine-bit shift.

### Composite extraction and index bounds

For composite low word 0x12345678 and high word 0x89ABCDEF, a boundary using low-word-left-eight and unchanged-high-word receives 0x34567800 and 0x89ABCDEF respectively.

The small index remains a multiple of four no greater than 508 under the stated fixed-width interpretation.

### Fixed-byte capture precedes mutation

If the read at fixed 0x05 returns 0xE7, the fixed-byte base is 0x000000E7 even if the subsequent write at fixed 0x01, or another later access, changes overlapping storage.

A displaced-word capture of 0x12345678 supplies word 0x2468ACF0 to fixed 0x54 under modulo-\(2^{32}\) arithmetic. The later fixed 0x15 write uses the doubled-index base, not that displaced word.

### Repeated-update base is captured first

The abstract access sequence must place the word read at fixed 0x087FBBBC before the word write of 0x20 at fixed 0x60. Later repeated-update addresses use the captured base, including if subsequent writes alter its original storage.

### Terminal capture versus fresh reads

If fixed 0xA9 supplies 0x123456E7, the later initial byte write at fixed 0x67 supplies 0xE7, and the full-word reuse supplies 0x123456E7.

If an intervening overlapping write changes byte 0x67 to 0xD2 before a later represented read, that read may supply 0xD2. Substituting the original 0xE7 unconditionally would violate the read dependency.

### Ordered overwrites

At terminal-field-base plus 0x20, the abstract sequence contains word writes of 0x20, 0x2F, the freshly loaded unsigned byte value, and 0x20, with the byte read before its word overwrite.

This criterion concerns represented access order, not visibility of every write to every external observer. Final memory alone cannot prove the sequence.

### Partial execution

A nonreturning dependency does not guarantee subsequent writes. A faulting access has no represented rollback. Reaching the terminal transfer requires the specified argument sources, not a numeric success return.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose, reachability, and executable fidelity of the representation.
- Complete machine argument/result conventions and unresolved dependency behavior.
- Signed overflow, target-specific shifts, and address arithmetic.
- Endianness, alignment, memory mapping, and device-memory semantics.
- Object extents, aliasing, external mutation, and concurrency behavior.
- Exact expanded call/access multiplicities not enumerated here.
- Error signaling, exceptions, dependency ownership effects, and terminal return behavior.

Unusual addresses and repetition justify retaining uncertainty, not replacing the represented behavior with a familiar algorithm.

## Evidence

This contract derives from static inspection of the supplied representation. Prior prose, comments, and reviewer statements are not independent behavioral authority.

Static evidence supports the explicit input uses, indirect-call transformations, fixed-address dependencies, mixed-width access patterns, capture-versus-reread distinctions, ordered overwrites, and terminal argument sources.

The accompanying provenance envelope includes a snapshot hash. That is host-supplied provenance metadata, not a hash generated or independently authenticated by this author; its value is not reproduced here.

No runtime tests, execution traces, additional implementation access, or target-platform validation have been performed. Acceptance examples are conditional deductions, not observed execution results.
