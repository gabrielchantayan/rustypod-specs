<!-- Trusted provenance: F-8bb08bae90e2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8bb08bae90e2

## Purpose

F-8bb08bae90e2 transforms one integer input, performs a long sequence of indirect dependency interactions, mutates fixed-address and derived-address storage, and finishes with an unresolved indirect transfer.

No application-level purpose is established. Repeated offsets do not establish object types; numeric constants do not establish text output. Allocation, parsing, rendering, and traversal are not supported interpretations.

This contract distinguishes:

- **Established static evidence:** operations and value relationships represented in the supplied excerpt.
- **Conditional deductions:** consequences requiring an explicitly stated arithmetic, declaration, or memory model.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** unresolved details or schedule coverage not certified here.

Ordering means ordering in the supplied representation. Instruction-level fidelity, hardware transactions, and external visibility are not established. No runtime tests have been performed.

## Interface

### Explicit interface

| Aspect | Contract |
|---|---|
| Input | One represented signed 32-bit integer. |
| Return value | No explicit value. |
| Validation | No explicit range check, rejection, or diagnostic. |
| Observable outputs | Dependency interactions and storage changes. |
| Completion | A return follows the final represented indirect operation, if that operation returns. |

The input is shifted left by 6 bits and later by another 15 bits. One subsequent displayed argument shifts the retained result left by 9 more bits.

Under **32-bit truncating bit-vector arithmetic**, these values are the low 32 bits of the input multiplied by \(2^6\), \(2^{21}\), and \(2^{30}\). This interpretation does not establish portable signed-shift behavior. Negative operands, signed overflow, address conversion, and address wrapping require an execution model.

### Implicit inputs and preconditions

Execution also depends on incoming control-flow state, embedded target-calculation values, dependency results, additional call-associated machine values, existing memory, undeclared global storage, and an unresolved final target.

A call displaying no arguments is not evidence that it has no implicit inputs.

Normal completion requires all reached targets to be callable and returning, and all reached accesses to satisfy the execution environment’s accessibility and alignment requirements. Derived addresses can be very small. No input range is established as sufficient for safety.

### Ownership

No allocation, release, ownership transfer, exclusivity, or lifetime protocol is established. Address-like dependency results and loaded values must not be assumed to identify fresh or live storage. Unknown dependencies may modify globals or affect memory ownership.

## Behavior

### Call phase and arithmetic

The represented call phase is straight-line: no explicit input-dependent loop or branch appears. The first target uses incoming control-flow state plus displacement 0xFFE. Subsequent targets use embedded control-location values with that displacement.

Calls occur sequentially; later work depends on earlier calls returning. Calls with unused apparent results remain potentially effectful.

Displayed argument construction includes zeros, shifted 32-bit results, halves of apparent 64-bit results, masked fields, duplicate arguments, and values retained across intervening calls. Additional call-associated values are used without resolved producer or calling-convention contracts.

Relevant width-sensitive operations include:

- Frequent left shifts by 8 bits and additional width-limited shifts.
- Unsigned right shifts and masks selecting fields from 11 through 24 bits.
- Logical extraction from complete unsigned 64-bit values by 34, 36, and 44 bits. These correspond to shifts of the high 32-bit half by 2, 4, and 12 bits.
- Arithmetic that can erase retained information under truncation: left shifts by 30 and then 7 produce zero in 32 bits; a value shifted left by 16 has zero low 16 bits.

These are arithmetic relationships, not evidence of semantic zeroing intent. The exact call inventory and complete argument schedule are **documented_only** in this contract.

### Access-width boundary

Explicitly typed pointer accesses establish represented 8-, 16-, or 32-bit access widths. Undeclared global symbols do not.

The following global interactions have established ordering and value flow, but their **source or destination storage widths are documented_only**:

| Storage location or role | Established value relationship |
|---|---|
| Fixed address 0x05 | Its value is converted to unsigned 32 bits and used as a base. This does not establish an 8-bit source read. |
| Fixed address 0x01 | Receives a value explicitly narrowed to 8 bits from the doubled index base. The destination access width is unknown. |
| Fixed address 0x54 | Receives the represented signed 32-bit expression for twice the preserved word. The destination width is unknown. |
| Fixed address 0x15 | Receives an explicitly 8-bit-narrowed doubled index base. The destination width is unknown. |
| Separately stored base | Its value is captured in a signed 32-bit working value. The source read width is unknown. |
| Fixed address 0x60 | Receives numeric value 0x20. The destination width is unknown. |
| Fixed address 0xA9 | Its value is captured in a 32-bit retained value. The source read width is unknown. |
| Fixed address 0x3A | Receives a character-derived arithmetic expression. The destination width is unknown. |
| Fixed address 0x67 | Receives an explicitly 8-bit-narrowed retained value and is subsequently read three times. All global access widths remain unknown. |
| Fixed address 0x21 | Receives the value from the first subsequent 0x67 read, subject to its undeclared destination type. The write width is unknown. |

A narrow right-hand-side conversion does not determine how many storage bits a global assignment writes. Likewise, capturing a global in a 32-bit working value does not determine how many storage bits its source read accesses.

### Data-flow roles

The following names describe relationships, not object schemas or source identifiers:

| Role | Derivation |
|---|---|
| **Shifted base** | An earlier dependency-result component shifted left by 25 bits. |
| **Scaled base** | Another dependency result multiplied by \(2^{25}\). |
| **Small index** | A result shifted left by 8, masked with 0x7FFF, then logically shifted right by 6. |
| **Doubled index base** | Twice the small index. |
| **Retained shifted word** | Another result shifted left by 8. |
| **Global-derived base** | The value read through global storage at 0x05, converted to unsigned 32 bits. |
| **Preserved word** | A later explicit 32-bit read at global-derived-base offset 0x54. |

Under truncating 32-bit arithmetic, the small index ranges from 0 through 508 in multiples of 4. Its doubled base ranges from 0 through 1016 in multiples of 8. No comparable byte-sized bound is established for the global-derived base.

### Publication, clearing, and preservation

The memory phase initially publishes the shifted base through an explicit 32-bit store at the last apparent 64-bit result’s high half plus 0x14. An 8-bit store at shifted-base offset 9 takes that high half’s low byte. A 32-bit publication of the scaled base follows at the low half multiplied by 256 plus 0x54. Shifted-base offset 9 is then overwritten with the shifted base’s low byte.

Scaled-base offset 0x14 is cleared as 32 bits. An 8-bit read at scaled-base offset 5 precedes a 32-bit clear at doubled-index-base offset 0x14. The captured byte is zero-extended into a 32-bit store at scaled-base offset 0x34.

A 32-bit read of scaled-base offset 0x14 follows those operations. Another doubled-index-base offset-0x14 clear precedes two distinct 8-bit stores at its offset 0x15, both taking the captured word’s low byte. The post-clear read is not unconditionally zero: intervening destinations may alias it.

The global-derived base is then captured from 0x05. The assignment to global storage at 0x01 receives the narrowed doubled index base. Subsequent explicit accesses write:

- The small index’s low byte at global-derived-base offset 0x15.
- The retained shifted word’s low byte at scaled-base offset 0x11.
- The retained shifted word as 32 bits at offset 0x54 of the earlier post-clear word.

Scaled-base offset 0x11 is then cleared as one byte. Only afterward does the explicit 32-bit read at global-derived-base offset 0x54 capture the preserved word; that field is subsequently overwritten with the earlier post-clear word.

### Address-linked mutation

The preserved word participates in self-referential stores, scaling by 2, 4, and 8, and further address formation. Explicit 32-bit fields at offset 0x74 supply bases for offset-0x54 updates. A nested expression contains two reads of the same recurring offset-0x74 field; their relative operand-evaluation order is not established, and they must not automatically be merged.

This segment contains repeated explicit stores at offsets 9, 0x14, 0x15, 0x24, 0x34, 0x44, and 0x54. Some fields are reread after intervening updates. It also assigns twice the preserved word to global storage at 0x54 and a narrowed doubled index base to global storage at 0x15. Those global destination widths remain **documented_only**.

Later, an explicit byte read supplies a small address component for an explicit 32-bit offset-0x74 read. Call that resulting word the **Link source**. Its derived destinations receive constant 0x3A through three distinct explicitly typed accesses:

- 8 bits at four times the link source.
- 16 bits at eight times the link source.
- 32 bits at four times the link source plus 0x20.

For the remaining behavior, define:

- **Adjusted scale:** four times the preserved word minus 0x96.
- **Cross-link base:** four times the adjusted scale.
- **Link word:** four times the link source.
- **Doubled-link base:** twice the link source.

These relationships remain subject to the arithmetic execution model.

At cross-link-base offset 0x20, four explicit 32-bit stores occur in order: 0x20, 0x2F, a zero-extended byte read from cross-link-base offset 4, and 0x20. That byte read follows the first two stores.

The complete intervening middle-memory schedule is **documented_only** here; these relationships do not certify every access in that segment.

### Retained base and repeated publication

The separately stored base is captured into a signed 32-bit value **before** assigning 0x20 to global storage at 0x60. Call the captured value the **Loaded base**. Neither global access width is established.

After that assignment, the initial explicit cross-link group publishes the link word as 32 bits at eight times the preserved word plus 0x54. It then writes the cross-link base’s low byte at loaded-base offset 0x19, the loaded base’s low byte at cross-link-base offset 0x11, and eight times the preserved word as 32 bits at loaded-base offset 0x34.

Subsequent repeated groups instead use eight times the adjusted scale. Each preserves the same order: scaled-destination 32-bit publication, offset-0x19 byte publication, offset-0x11 byte publication, then loaded-base offset-0x34 32-bit publication.

The loaded base remains retained; the 0x60 assignment does not trigger a reload. Repetition count is **documented_only** in this contract. Repeated accesses are not equivalent to one final-state update without additional memory and aliasing guarantees.

### Final captures and global interactions

After the repeated groups, the value of global storage at 0xA9 is captured into a retained 32-bit value. Call this the **Retained global value**; its source access width remains unknown.

An explicit 32-bit read at link-word offset 0x74 follows. Next, global storage at 0x3A receives an expression formed by converting the adjusted scale to a character-sized value, multiplying by 8, and adding 0x30. Character signedness, arithmetic conversion details, and the undeclared destination type affect the full assigned value. Only with an 8-bit destination and compatible truncating conversions is the stored byte necessarily the low 8 bits of eight times the adjusted scale plus 0x30.

After that assignment, two explicit 32-bit captures occur: first at doubled-link-base offset 0x14, then at cross-link-base offset 4. Call them the **Saved field** and **Saved link**.

Before the next global assignments, explicit byte stores publish the cross-link base’s low byte at doubled-link-base offset 0x0D, constant 0x6C at cross-link-base offset 8, and the loaded base’s low byte at cross-link-base offsets 0x0D and 9. A 32-bit self-publication of the doubled-link base at its offset 0x54 follows.

Global storage at 0x67 then receives the Retained global value narrowed to 8 bits. An explicit 32-bit read at doubled-link-base offset 0x44 captures the **Shift word**. Only afterward is global storage at 0x67 freshly read for assignment to global storage at 0x21.

The 0x21 assignment therefore uses a fresh global value, not a guaranteed copy of the originally retained low byte. Its complete stored value depends on both missing global declarations.

### Final rereads, overwrites, and transfer

The shift word supplies an explicit byte store at cross-link-base offset 0x10 and a 32-bit store at loaded-base offset 0x54. A byte at doubled-link-base offset 1 receives the narrowed result of right-shifting the signed shift word by the cross-link base’s low 8 bits. Counts above 31 and right shifts of negative values are **documented_only**.

Loaded-base offset 0x54 is then overwritten with the cross-link base as 32 bits. After an explicit 32-bit capture from cross-link-base offset 0x40, the Saved link is written at loaded-base offset 0x74, the newly captured word at cross-link-base offset 0x10, and the doubled-link base at loaded-base offset 0x44, in that order.

A second fresh global read at 0x67 supplies an explicit 8-bit store at cross-link-base offset 9. The operation then writes the cross-link base’s low byte at doubled-link-base offset 9, writes the full Retained global value through an explicit 32-bit store at cross-link-base offset 0x44, and reads a 32-bit **Late base** from cross-link-base offset 0x54.

A third fresh global read at 0x67 supplies another explicit 8-bit store at cross-link-base offset 9. Although these two destinations are byte-sized, the source global read widths remain unknown.

The earlier link-word offset-0x74 capture supplies its low byte at late-base offset 0x0D. The Saved field is restored as 32 bits at doubled-link-base offset 0x54. An explicit 32-bit capture at cross-link-base offset 0x14 precedes another publication of that earlier captured byte at doubled-link-base offset 0x11.

Cross-link-base offset 9 is subsequently overwritten with the Late base’s low byte, and its offset 0x44 receives the Late base as 32 bits. Thus the earlier full Retained global value is not necessarily that field’s final content.

The closing chain starts with an explicit 32-bit read at doubled-link-base offset 4. Call its result the **Closing base**. A 16-bit constant 0x65 is stored at twice the Closing base. An explicit 32-bit read at closing-base offset 0x64 supplies the **Final address value**.

The retained cross-link-base offset-0x14 capture supplies a byte at late-base offset 0x11. Decimal 100 is written as 32 bits at late-base offset 0x54. A 32-bit read at closing-base offset 0x74 precedes another 32-bit read at doubled-link-base offset 0x64.

The Closing base’s low byte is written at doubled-link-base offset 9. The Final address value is then stored as 32 bits at offset 0x54 of the most recently loaded base; that base is stored as 32 bits at twice the Final address value.

The unresolved final dependency receives four displayed arguments, in order:

1. 0x72.
2. The Final address value.
3. The Saved field.
4. The closing-base offset-0x74 capture.

Its target and actual return behavior remain unresolved.

## Side effects

Explicit pointer accesses include 8-, 16-, and 32-bit storage. Narrow writes can overlap wider fields—for example, byte offset 0x15 lies within a 32-bit field beginning at offset 0x14.

Global storage widths, including those at 0x54 and the separately stored base, require missing declarations. Symbol spelling, numeric constants, and right-hand-side casts do not resolve them.

No disjointness guarantee exists between globals, fixed locations, derived destinations, or dependency-managed storage. Endianness, alignment, volatility, concurrency, and device-memory behavior are unresolved.

No rollback, synchronization, atomic publication, or all-or-nothing update is represented. A fault or nonreturning dependency prevents subsequent work; earlier effects are not shown as undone. There is no explicit recovery or error-result channel.

## Dependencies

| Opaque ID | Role |
|---|---|
| F-DEP-001 | Initial indirect target derived from incoming control-flow state. |
| F-DEP-002 | Documentary family for subsequent unresolved call-phase targets; not one asserted shared function. |
| F-DEP-003 | Final unresolved indirect target. |

Concrete identities, calling conventions, companion outputs, global preservation, ownership effects, error behavior, and return guarantees are **documented_only**.

## Acceptance examples

These are conditional static acceptance examples, not executed tests.

### Truncating input and index arithmetic

With 32-bit truncating shifts, input 1 produces 0x40, then 0x00200000, and later argument 0x40000000. Input 4 produces zero at the last stage.

With an all-ones relevant index-producing result, the small index is 508 and its doubled base is 1016—not 511 and 1022.

### Global-derived base width

If the declaration at 0x05 specifies an unsigned 8-bit source, value 0xFE produces base 254. If it instead specifies an unsigned 32-bit source holding 0x123456FE, the converted base is 0x123456FE. The excerpt alone does not select between those declarations.

### Retained base before 0x60

If the separately stored base overlaps storage modified by the 0x60 assignment, the Loaded base must reflect the preceding capture, not a reload afterward. The affected overlap extent depends on both missing declarations.

Only if the 0x60 destination is declared 32 bits does the assignment establish a 32-bit store of 0x20.

### Fresh 0x67 reads

The first post-assignment 0x67 read follows the Shift word capture and supplies the 0x21 assignment. Two later distinct reads supply explicit byte destinations.

If 0x67 and 0x21 are unsigned 8-bit globals in ordinary memory, the first assignment copies a byte. Without those declarations, the global-to-global operation is not specified as a byte copy. The later pointer destinations remain 8-bit stores regardless of the source declaration.

Intervening aliasing writes can make later reads differ; retaining the original byte is not generally equivalent.

### Captured value versus source width

If 0xA9 is declared unsigned 32 bits and contains 0x12345678, the Retained global value is 0x12345678, and the explicit cross-link-base offset-0x44 store writes that full 32-bit value.

Without the declaration, the capture still produces a retained 32-bit value, but it does not establish a 32-bit source read. The later store uses that retained value, not a reread from 0x67.

### Mixed widths and partial completion

The explicit 0x3A stores retain their distinct 8-, 16-, and 32-bit widths. They are separate from the undeclared global assignment at address 0x3A.

If that global assignment faults, the subsequent Saved field and Saved link captures are not reached. Reaching F-DEP-003 does not prove that it returns.

## Uncertainties

- **documented_only — Global declarations:** all source and destination widths, signedness, and conversion consequences for undeclared globals.
- **documented_only — Executable fidelity:** instruction-level correspondence and transaction ordering.
- **documented_only — Dependencies:** targets, calling conventions, additional outputs, state preservation, ownership, and errors.
- **documented_only — Arithmetic:** signed overflow, character conversions, address wrapping, signed right shifts, and oversized counts.
- **documented_only — Memory:** accessibility, alignment, endianness, aliasing, volatility, concurrency, and device semantics.
- **documented_only — Coverage:** exact call inventory, complete middle-memory schedule, and repetition count are not certified here.
- **documented_only — Final control flow:** the final transfer may not return normally.
- **Inferred intent only:** recurring offsets may resemble structured storage; some constants may resemble character codes. Neither interpretation is contractual.

## Evidence

The supplied static excerpt supports the displayed interface, indirect interactions, explicit pointer-access widths, arithmetic relationships, retained captures, distinct global rereads, relative sequencing, and final four arguments.

Missing global declarations prevent certification of global access widths. Conversions on assigned or captured values establish working-value relationships, not storage transaction sizes.

Prior prose, comments, and reviewer feedback are not independent evidence. Arithmetic and declaration-specific examples above are conditional deductions. No dependency inspection, instruction-level verification, memory-map validation, or runtime testing has been performed.
