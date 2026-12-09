<!-- Trusted provenance: F-e2e5e015deb0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e2e5e015deb0

## Purpose

F-e2e5e015deb0 performs an ordered sequence of indirect dependency invocations, transforms their outputs, mutates memory through fixed and computed addresses, and makes a final indirect transfer with four represented arguments.

No domain-level purpose is established. The available representation does not justify calling this parsing, formatting, allocation, initialization, or manipulation of a particular container. Repeated offsets and character-like constants establish access patterns, not object types or textual output.

This contract distinguishes **established static evidence**, explicitly conditional arithmetic interpretations, and **documented_only** behavior that remains unresolved. Every later effect is conditional on execution reaching it.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no explicit return value. Effective inputs nevertheless include:

- An incoming control-link value used to derive the initial invocation target.
- Primary and secondary outputs from indirect dependencies.
- Memory contents at fixed locations and dependency-derived addresses.
- Machine state consumed by dependencies whose complete calling conventions are unknown.
- An unresolved final transfer target.

Observable outputs are dependency invocations, direct memory accesses and writes, and the final transfer. A return is represented afterward, but neither return from the transfer nor normal completion is guaranteed.

### Widths and layout

| Access or quantity | Width | Required interpretation |
|---|---:|---|
| Byte access | 8 bits | Stores retain the low eight bits; explicitly unsigned loads widen without sign extension. |
| Halfword store | 16 bits | Writes only the destination halfword. |
| Word access | 32 bits | May carry an ordinary numeric value or a value subsequently used as an address. |
| Combined dependency result | 64 bits | May be separated into low and high 32-bit portions. |

Combined-result decomposition is numeric; it does not establish memory byte order.

Addresses are represented through 32-bit quantities. Exact overflow, address wrapping, alignment, and signed-shift semantics are documented_only where the representation does not establish instruction behavior. Conditional bit-vector examples below use truncating 32-bit arithmetic, not unrestricted signed-language arithmetic.

Recurring offsets describe byte displacements. They do not establish an allocation size, record layout, or disjoint objects.

### Preconditions and failure interface

Every reached indirect target must be executable, and every reached memory access must have suitable mappings and permissions. Low numeric addresses are used explicitly; ordinary high-address pointer mappings alone are insufficient.

There are no represented checks for null values, bounds, alignment, arithmetic overflow, or variable-shift validity. No explicit status, validation failure, recovery branch, or rollback interface is present.

## Behavior

### Dependency-driven prefix

The prefix is a long straight-line sequence of indirect invocations, without a represented loop or conditional branch. The initial target is derived from the incoming control link plus 4094. Later targets use embedded control-location or address-like values plus the same displacement.

Arguments include shifted primary results, high portions of combined results, secondary register outputs, retained earlier results, duplicated values, and literal zeros. Invocations with unused primary results remain observable: their side effects, secondary outputs, termination, and consumed machine state are unknown.

Frequent transformations include left shifts by eight, field masking, logical right shifts of explicitly unsigned quantities, and further shifts of retained values. Mask widths include 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits; a single low bit is also selected.

A 64-bit logical right shift by 36 selects the high portion shifted right by four; a shift by 44 selects that portion shifted right by twelve. Neither is a 32-bit shift by an excessive count. Conversely, successive represented 32-bit left shifts can discard all bits under truncating bit-vector arithmetic. Signed expressions do not independently establish that machine interpretation.

Literal zeros retain their represented argument positions. They do not establish “empty,” “disabled,” or “success.”

### Values retained for direct mutation

The following descriptive labels identify provenance, not recovered source identifiers or object types:

- **Shifted base:** a retained dependency-produced low word shifted left by 25.
- **Wide producer:** a later dependency-produced word.
- **Wide base:** wide producer multiplied by \(2^{25}\).
- **Selected field:** another primary word shifted left by eight, masked to 15 bits, then logically shifted right by six.
- **Small base:** twice the selected field.
- **Retained payload:** a separate primary word shifted left by eight.
- **Final pair:** the low and high words of the last combined dependency result before mutation.

Under truncating 32-bit arithmetic, the selected field ranges over 0, 4, 8, …, 508; the small base ranges over 0, 8, 16, …, 1016.

### Initial stores and the first fixed-location accesses

The initial mutation group writes the shifted base as a word at final-pair-high offset 0x14, then writes the low byte of final-pair-high at shifted-base offset 9. Next, it writes the wide base at the address formed from final-pair-low multiplied by 256 plus 0x54. It then overwrites shifted-base offset 9 with the low byte of the shifted base. Both byte writes are observable events.

The function clears wide-base offset 0x14, reads an unsigned byte at wide-base offset 5, clears small-base offset 0x14, and widens the byte into a word at wide-base offset 0x34. It subsequently reads the word at wide-base offset 0x14; call this the **cleared-field observation**. Another clear of small-base offset 0x14 precedes two consecutive byte stores of that observation’s low byte at small-base offset 0x15.

The fixed-location behavior then occurs in this order:

- An unsigned byte is read from **0x05** and retained as a numeric address base.
- The low byte of the small base is written to **0x01**.
- The low byte of the selected field is written at the retained byte-derived base plus 0x15.
- The low byte of the retained payload is written at wide-base offset 0x11.
- The retained payload is written as a word at cleared-field-observation offset 0x54.
- Wide-base offset 0x11 is overwritten with zero.

The word at byte-derived-base offset 0x54 is then read and retained as the **saved link**. That field is overwritten with the cleared-field observation, and the selected field is published as a word at small-base offset 0x34.

The earlier clear does not authorize replacing the cleared-field observation with a constant throughout the contract. Aliasing and memory semantics remain relevant.

### Saved-link updates and the remaining early fixed writes

A word read from wide-base offset 0x74 supplies another base. Its offset 0x54 first receives wide producer shifted left by 26. A separate operation reads small-base offset 0x74 twice, using one observation as an address base and the other as the word written at offset 0x54. The representation does not resolve the relative evaluation order of those two reads.

Two occurrences of a saved-link publication pair surround another write of the retained payload to the wide-derived offset-0x54 destination: each pair writes the saved link to its own offset 0x24, then writes its low byte at wide-derived-base offset 9.

Small-base offset 0x14 next receives wide producer shifted left by 26. **Between that store and the following word store of the saved link to the same offset**, the function writes saved link shifted left by one as a **32-bit word at fixed location 0x54**. A second word store of the saved link to small-base offset 0x14 follows.

Let **quadrupled link** denote four times the saved link. Two consecutive byte writes place its low byte at small-base offset 0x15. **Immediately after those writes**, fixed location **0x15** receives the low byte of the small base. The following computed-address word writes place the retained payload at quadrupled-link offset 0x54 and saved link shifted left by two at small-base offset 0x34.

These fixed accesses have explicit widths and positions. Their domain meanings are unknown; their existence is not.

### Further computed-address mutation

The next region derives a **doubled branch** from twice a word loaded at small-base offset 0x74. It publishes the quadrupled link at its own offset 0x54, interleaves byte writes at offset 0x15, and writes the doubled branch at saved-link offset 0x44.

A byte read at quadrupled-link offset 5 is zero-extended and used as a base for a word read at offset 0x74. The resulting base receives an offset-0x44 word write. Its low byte is also written into computed offset-0x0d destinations, including one reached through a word read at quadrupled-link offset 0x64. Self-valued word stores occur at offset 0x14.

A word loaded at quadrupled-link offset 4 supplies another base. Its offset-5 byte is read on two distinct occasions, separated by computed byte and word writes. The first observation is widened into an offset-0x44 word store. The second supplies another byte-derived offset-0x74 word read. Call that latter word the **terminal branch** and twice it the **terminal doubled base**.

The region retains repeated writes, including publications at offsets 9, 0x14, 0x15, 0x44, and 0x54. No traversal, ownership protocol, or common object layout is established.

### Constants and repeated publication

The terminal branch determines three ordered constant stores:

- Byte 0x3a at four times the terminal branch.
- Halfword 0x003a at eight times the terminal branch.
- Word 0x0000003a at four times the terminal branch plus 0x20.

Let **adjusted link** be quadrupled link minus decimal 150, and **publication base** be four times the adjusted link. Publication-base offset 0x20 receives four successive word stores: 0x20, 0x2f, a widened unsigned byte read from publication-base offset 4, and 0x20. The byte read occurs after the second store and before the third.

**After the fourth store**, the function reads a word at fixed location **0x087fbbbc** and retains it as the **fixed-held base**. **Only then** does it write word **0x00000020 at fixed location 0x60**. That write precedes the first publication group.

Each publication group performs four writes in order:

1. A word value of four times the terminal branch at a scaled-base offset 0x54.
2. The low byte of the publication base at fixed-held-base offset 0x19.
3. The low byte of the fixed-held base at publication-base offset 0x11.
4. The scaled base as a word at fixed-held-base offset 0x34.

The first group’s scaled base is eight times the saved link. Subsequent groups use eight times the adjusted link. The fixed-held base is retained, not reloaded for each group. Repetition is established; its exact count remains documented_only in this contract. Individual writes must not be collapsed into final-state assignments.

### Final fixed-location observations and publications

After the publication region, the function reads a word at **0xa9**, retaining the **saved fixed word**, and then reads a word at four-times-terminal-branch offset 0x74, retaining the **saved terminal link**.

It next writes a byte at fixed location **0x3a**. Its low-eight-bit value is eight times the adjusted link plus 0x30. This write occurs **before** the reads of terminal-doubled-base offset 0x14 and publication-base offset 4. Those two word observations are retained as the **saved terminal field** and **saved publication field**, respectively.

The following computed writes place the low byte of the publication base at terminal-doubled-base offset 0x0d, byte 0x6c at publication-base offset 8, and the low byte of the fixed-held base at publication-base offsets 0x0d and 9. A word self-publication at terminal-doubled-base offset 0x54 follows.

The low byte of the saved fixed word is then written to **0x67**. The function subsequently reads a word at terminal-doubled-base offset 0x44, retaining the **shift operand**, and only afterward reads a byte from **0x67** to supply the byte write at **0x21**.

That byte read is a distinct memory observation, not merely a forwarding alias for the saved fixed word.

### Final interleaving and transfer

After the 0x21 write, the shift operand’s low byte is written at publication-base offset 0x10, and the full operand is written at fixed-held-base offset 0x54. A byte derived from its represented signed right shift is written at terminal-doubled-base offset 1; the shift count is the low eight bits of the publication base. Fixed-held-base offset 0x54 is then overwritten with the publication base.

A word read at publication-base offset 0x40 supplies a subsequent word write at publication-base offset 0x10. Between that read and write, the saved publication field is written at fixed-held-base offset 0x74. Fixed-held-base offset 0x44 then receives the terminal doubled base.

The function now **reads 0x67 again** to supply a byte write at publication-base offset 9. It next writes the low byte of the publication base at terminal-doubled-base offset 9 and the saved fixed word at publication-base offset 0x44. After reading a word at publication-base offset 0x54 as the **late base**, it **independently reads 0x67 a third time** to supply another byte write at publication-base offset 9.

The three reads of 0x67 have separate obligations. Intervening computed writes may overlap 0x67, so equality of their values is not guaranteed.

Remaining effects include:

- Publishing the saved terminal link’s low byte at late-base offset 0x0d and terminal-doubled-base offset 0x11.
- Restoring the saved terminal field at terminal-doubled-base offset 0x54.
- Reading publication-base offset 0x14, then forwarding its low byte to late-base offset 0x11 after intervening accesses.
- Replacing publication-base offset 9 with the late base’s low byte and offset 0x44 with the full late base.
- Loading a word at terminal-doubled-base offset 4 and writing halfword 0x0065 at twice that loaded value.
- Loading that value’s offset-0x64 word, writing decimal 100 at late-base offset 0x54, and subsequently loading its offset-0x74 word.
- Loading terminal-doubled-base offset 0x64, publishing the offset-4 observation’s low byte at terminal-doubled-base offset 9, and writing the first offset-0x64 observation at the second observation’s offset 0x54.
- Writing the second offset-0x64 observation as a word at twice the first observation.

The final dependency receives, in order: decimal 114, the first offset-0x64 observation, the saved terminal field, and the later offset-0x74 observation. No explicit completion-status check precedes it.

## Side effects

Direct effects include 8-, 16-, and 32-bit accesses through computed addresses and concrete fixed locations: 0x01, 0x05, 0x15, 0x21, 0x3a, 0x54, 0x60, 0x67, 0xa9, and 0x087fbbbc.

Storage may overlap. Fixed locations are not assumed independent of computed destinations. Repeated reads cannot generally be cached, and repeated writes cannot generally be removed. Byte order affects partial overlaps but does not change the specified access widths.

No allocation, release, reference counting, ownership transfer, locking, atomic transaction, or rollback is established. Pointer-like publications do not establish ownership. Dependencies may alter memory or globals; no preservation or lifetime guarantee is assumed.

Invalid accesses or targets, dependency interruption, or a non-returning final transfer may prevent later effects. The resulting exception or termination mechanism is documented_only.

## Dependencies

| Opaque ID | Role | Unresolved contract |
|---|---|---|
| F-U001 | Initial control-link-derived invocation | Identity, consumed state, outputs, termination, side effects |
| F-U002 | Subsequent indirect invocation family | Individual identities, signatures, secondary outputs, preservation and ownership |
| F-U003 | Final four-argument transfer | Target origin, argument meanings, return behavior |

F-U002 is a collective label, not a claim that the invocations share an implementation. Secondary outputs are consumed even where an ordinary return assignment is absent; their full calling-convention basis remains unresolved.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Combined result:** At a site forwarding shifted-low and unchanged-high words, low 0x12 and high 3 yield represented arguments 0x1200 and 3.
- **Unsigned widening:** A reached unsigned byte observation of 0xfe supplies word value 254, not a sign-extended negative value.
- **Early fixed order:** With selected field 4 and small base 8, the 0x05 read precedes the byte write of 8 to 0x01. If that read yields 0x80, the subsequent selected-field publication targets 0x95 and writes 4, assuming valid addresses and the conditional arithmetic model.
- **Fixed word publication:** A saved link of 0x1234 produces word value 0x2468 at fixed 0x54, between the specified small-base offset-0x14 writes. Later computed stores may overwrite it.
- **Publication boundary:** The word read at 0x087fbbbc must occur after the four-store offset-0x20 sequence and before the word write of 0x20 at 0x60; the first publication group follows.
- **Final fixed order:** The saved 0xa9 word and terminal-link read precede the byte write at 0x3a. The retained offset-0x14 and offset-4 reads follow that write.
- **Independent 0x67 reads:** If an intervening computed write changes 0x67 from 0xab to 0x34, a later reached read supplies 0x34, not the saved 0xab. Each of the three reads uses memory at its own position.
- **Invalid address:** An unmapped derived destination does not require a clean error return or eventual F-U003 invocation.

## Uncertainties

**documented_only:** domain purpose; complete calling convention; dependency identities and contracts; architecture-specific overflow, alignment, endianness, and shift behavior; computed-address validity and aliasing; exact publication repetition count; concurrency and special-memory semantics; final target origin and return behavior.

The signed variable shift is especially unresolved for counts outside 0–31. Its represented signedness does not establish an instruction-level result.

**Inferred intent:** repeated publications may connect state. This supplies no container, consistency, ownership, or lifetime guarantee.

## Evidence

Established static evidence consists of the represented interface, indirect invocation ordering, result widths and transformations, concrete fixed-location accesses, computed-address mutations, distinct 0x67 observations, and final four-argument transfer.

Comments, prior prose, and reviewer assertions are not independent behavioral authority. The fixed-location and ordering obligations above follow from the supplied operations; unresolved domain meanings do not weaken them.

No implementation access, dependency inspection, instruction-level validation, or runtime tests have been performed. Acceptance examples are conditional obligations, not observed execution.
