<!-- Trusted provenance: F-d8dd978d8ab4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d8dd978d8ab4

## Purpose

F-d8dd978d8ab4 makes an ordered sequence of unresolved indirect calls, transforms dependency-produced values, updates memory through fixed and computed addresses, and finishes with a four-argument indirect transfer.

**Established static evidence:** three explicit 32-bit inputs, no explicit scalar result, represented 32-bit and 64-bit dependency results, mixed-width memory operations, repeated stores, and a final indirect destination.

**Inferred intent:** recurring offsets and addresses obtained from loaded words suggest linked state. They do not establish an object model, data format, ownership protocol, or application-level purpose.

This contract describes the supplied static representation, not verified runtime behavior. Unresolved matters are classified as **documented_only** rather than assigned executable guarantees.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First input | 32 bits | Passed unchanged to F-000000000001; also supplies its fourth argument after a left shift by 14. |
| Second input | 32 bits | Passed unchanged to F-000000000001. |
| Third input | 32 bits | Passed unchanged to F-000000000001; a subsequent call receives its left-shifted-by-28 form. |

The first and third inputs are represented as signed quantities. Their declarations do not establish safe ranges for signed shifts or portable behavior when a shift overflows.

The visible body does not directly dereference an explicit input.

### Implicit inputs

Execution also depends on:

- Incoming control context used to construct the initial indirect destination.
- Dependency results, including represented wide results.
- Post-call register values without supplied definitions.
- Existing memory at computed addresses, fixed low addresses, and a separate global address slot.
- Calling conventions, address widths, memory mapping, and arithmetic semantics.

The three explicit input words therefore do not determine the function’s effects.

### Outputs and completion

No scalar return value or status code is displayed. Outputs consist of dependency interactions, incremental memory updates, and the final transfer to F-000000000003.

That transfer has four displayed arguments:

1. Constant 0x72.
2. A 32-bit word loaded from offset 0x64 of the final argument-producing base.
3. A previously captured 32-bit word from offset 0x14 of a doubled linked address.
4. A later 32-bit word loaded from offset 0x74 of the final argument-producing base.

The word captured at fixed address 0xa9 is not the fourth argument. Later reuse of saved storage does not change the fourth argument’s load origin.

A return is displayed after the transfer. Whether the destination returns, and what state it preserves, are **documented_only**.

### Preconditions and errors

Every reached indirect destination must support the actual calling convention. Every reached memory address must permit its access width, including addresses formed from zero-extended bytes, scaled words, doubled words, and fixed low constants.

No visible checks establish address validity, alignment, lifetime, ownership, or sufficient accessible extent. There are no explicit error results, rollback paths, or recovery branches. Fault handling, arithmetic failure, dependency failure, and nontermination are unresolved.

## Behavior

### 1. Dependency preparation

A long straight-line preparation phase precedes the direct-memory phase. F-000000000001 receives the three explicit inputs followed by the first input shifted left by 14. Subsequent interactions fall under F-000000000002.

The preparation calls consume prior results, saved values, transformed result portions, explicit zeroes, and unresolved post-call values. Displayed argument counts vary. A call with no displayed arguments is not established to have no implicit inputs or effects.

Established transformations include:

- Extracting low and high 32-bit portions of represented 64-bit results.
- Unsigned right shifts of a whole represented 64-bit result before narrowing.
- Left shifts of 32-bit values, including counts up to 31.
- Selecting low-bit fields before shifting.
- Reusing one transformed value in multiple argument positions.
- Retaining results across intervening calls.
- Passing zeroes derived from quantities explicitly set to zero.

Selected fields include widths of 24, 22, 21, 20, 19, 18, 17, 14, 13, 12, 11, and one bit. These operations do not establish a function-wide 24-bit truncation rule or a semantic packed-data layout.

Call order is material. No dependency is assumed to preserve globals, leave memory unchanged, return normally, or avoid retaining arguments.

### 2. Width and arithmetic rules

Explicit byte, halfword, and word accesses transfer 8, 16, and 32 bits respectively. Represented wide results occupy 64 bits. Explicit unsigned-byte loads widened to words are zero-extended. Narrow stores retain the corresponding low bits under ordinary fixed-width interpretation.

Unsigned extraction permits direct bit-pattern reasoning. Signed multiplication, overflowing signed left shifts, negative signed right shifts, pointer conversion, and oversized shift counts require execution-model qualifications. Host-pointer-width arithmetic must not silently replace the represented 32-bit calculations.

One preparation-derived small index is obtained by shifting a result left by eight, selecting the low 15 bits, and shifting right by six. Under ordinary 32-bit bit-pattern semantics, this is four times the result’s low seven bits. Its possible values are multiples of four from 0 through 508; the doubled index ranges from 0 through 1016.

These bounds establish neither valid addresses nor accessible storage.

### 3. Opening direct-memory effects

After the last preparation result, the opening access order is:

- A word store at offset 0x14 from the last result’s high 32-bit portion.
- A byte store at offset 0x09 from an earlier result shifted left by 25.
- A word store at offset 0x54 from the last result’s low portion multiplied by 256.
- Another byte store to the preceding offset-0x09 destination.

Both byte stores are distinct represented events.

The following linked updates include clearing an offset-0x14 word before reading it, loading an offset-0x05 byte and storing its zero-extended value at offset 0x34, clearing a doubled-index offset-0x14 word repeatedly, and writing an offset-0x15 byte twice through the doubled-index base.

Recurring offsets describe access locations, not validated fields of a common structure. Bases include scaled results, loaded words, and zero-extended bytes. Earlier stores may affect later loads when their actual address ranges overlap. A captured word and a later reread are not interchangeable.

The complete intervening linked-access trace beyond the relationships specified here remains **documented_only**.

### 4. Fixed-address operations and linked transitions

The following fixed-address accesses are distinct from computed fields having the same numerical offsets:

| Fixed address | Established operation and ordering |
|---|---|
| 0x05 | Read and widened to 32 bits before the write at 0x01. The resulting value supplies a base for an offset-0x15 byte store and an offset-0x54 word load and replacement. |
| 0x01 | Receives the low byte of the doubled small index. |
| 0x54 | Receives twice a previously captured link. This lies between a computed offset-0x14 word store of an earlier result shifted left by 26 and its replacement with that captured link. |
| 0x15 | Receives the low byte of the doubled small index after two computed offset-0x15 byte stores through that index-derived base. |
| 0x60 | Receives the 32-bit constant 0x20 after a separate global address slot has been read, but before the repeated-store region. |

The declaration for the fixed-address value at 0x05 is absent. Its read and widening are established; its underlying storage width is **documented_only**.

The offset-0x54 load through the base obtained from 0x05 captures a link before replacing that word. Subsequent updates use both this captured link and additional links obtained through offsets 0x64 and 0x74. Some accesses use an explicitly zero-extended byte as an address base.

The global address is captured before the store at 0x60. Even if the actual mapping makes that store affect the global slot, the repeated region uses the already captured address rather than visibly reloading the slot.

### 5. Constant stores and constrained bases

A later loaded link supplies three destinations for the value 0x3a:

- An 8-bit store at four times the link.
- A 16-bit store at eight times the link.
- A 32-bit store at offset 0x20 from four times the link.

For the remaining description, these terms identify saved values, not source identifiers:

| Term | Meaning |
|---|---|
| Captured link | The earlier word loaded through the base derived from the read at 0x05. |
| Adjusted base | Four times the captured link, less 0x96. |
| Scaled base | Four times the adjusted base. |
| Scaled linked value | Four times the later loaded link used for the 0x3a stores. |
| Doubled linked address | Twice that later loaded link. |
| Global base | The address captured from the separate global slot. |

Under ordinary 32-bit modular bit-pattern arithmetic, the scaled base equals 16 times the captured link minus 0x258. Consequently:

- The adjusted base is congruent to 2 modulo 4.
- The scaled base is congruent to 8 modulo 16.
- The scaled base cannot equal 0x23 or 0x1000.
- A word starting at scaled-base offset 0x44 begins at an address congruent to 0xc modulo 16 and covers residues 0xc through 0xf.

These are conditional arithmetic invariants, not claims that overflowing signed arithmetic has portable modular semantics.

At scaled-base offset 0x20, four word stores occur in this order: 0x20, 0x2f, a zero-extended byte read from scaled-base offset 0x04, and 0x20 again. The byte read occurs between the second and third stores.

In ordinary byte-addressed memory, offset 0x04 does not overlap the word at offset 0x20. This remains true under ordinary 32-bit modular address arithmetic. Those stores therefore do not change the intervening byte by ordinary address overlap. Unusual physical mappings, concurrent mutation, faults, or device behavior remain separate unresolved considerations.

### 6. Repeated-store region

Each represented group has the following internal order:

1. Word store at a computed offset-0x54 destination.
2. Byte store at global-base offset 0x19.
3. Byte store at scaled-base offset 0x11.
4. Word store at global-base offset 0x34.

The first group differs from subsequent groups in both the first destination and the fourth value:

| Component | First group | Subsequent groups |
|---|---|---|
| Offset-0x54 destination | Eight times the captured link, plus 0x54 | Eight times the adjusted base, plus 0x54 |
| Word value there | Scaled linked value | Scaled linked value |
| Global-base offset-0x34 value | Eight times the captured link | Eight times the adjusted base |

Every group writes the low byte of the scaled base at global-base offset 0x19 and the low byte of the global base at scaled-base offset 0x11.

The supplied representation contains explicit repetition, not a demonstrated runtime loop. This contract leaves the exact repetition count **documented_only**; it does not authorize replacing the region with one group or inventing an iteration bound.

### 7. Concluding captures and fresh reads

After the repeated region, the function captures a 32-bit word at fixed address 0xa9. It then loads a word at scaled-linked-value offset 0x74 before writing a byte at fixed address 0x3a. Under fixed-width interpretation, that byte is the low eight bits of eight times the adjusted base plus 0x30.

The function next captures words at doubled-linked-address offset 0x14 and scaled-base offset 0x04. These captures precede further computed stores, including byte constant 0x6c at scaled-base offset 0x08 and a self-address word at doubled-linked-address offset 0x54.

Fixed address 0x67 receives the low byte of the saved 0xa9 word. Three distinct reads of 0x67 follow:

| Read | Ordering and consumer |
|---|---|
| First | After a word load at doubled-linked-address offset 0x44; supplies the byte written at fixed address 0x21. |
| Second | After computed writes including two replacements of global-base offset 0x54, a variable-shift-derived byte, a scaled-base offset-0x40 word copy, and a global-base offset-0x44 word store; supplies a byte at scaled-base offset 0x09. |
| Third | After a computed byte store, a word store of the saved 0xa9 value at scaled-base offset 0x44, and a word load at scaled-base offset 0x54; again supplies a byte at scaled-base offset 0x09. |

The three reads must not be described as one preserved byte. Their values need not differ, and no change between them is established.

In particular, the word store at scaled-base offset 0x44 cannot cover 0x67 under ordinary 32-bit byte-addressed semantics: its four-byte range has low-nibble residues 0xc through 0xf, whereas 0x67 has residue 7. That store is not an established mechanism for changing 0x67. Other actual alias relationships and external memory changes remain unresolved.

Conversely, 0xa9 is captured once in this phase. Later uses employ that saved word, not fresh reads of 0xa9.

One computed byte store uses a signed right shift whose count is the scaled base’s low eight bits. Under the modular interpretation above, possible counts are 8, 24, 40, and so on through 248. Counts beyond the 32-bit operand width remain possible; neither five-bit masking nor any particular oversized-shift result is established.

### 8. Final updates and transfer

Remaining updates restore the saved doubled-linked-address offset-0x14 word into its offset-0x54 location and perform further byte and word replacements.

The final argument-producing base is loaded from doubled-linked-address offset 0x04. A halfword constant 0x65 is stored at twice that loaded base. Its offset-0x64 word is captured before its offset-0x74 word is loaded.

A word constant of decimal 100 is stored at another indirectly obtained base plus 0x54. A separate load from doubled-linked-address offset 0x64 obtains a destination base.

Before F-000000000003 is reached:

- The captured second-argument value is stored at offset 0x54 from that separate destination base.
- The separate destination base is stored through an address formed by doubling the second-argument value.

The final four-argument transfer follows these accesses.

## Side effects

Memory updates are incremental, not transactional. No visible rollback restores earlier writes after a later fault or nonreturning dependency.

Repeated stores and overwritten values remain distinct static operations. Their external observability depends on the executable model, memory type, optimization, concurrency, and mapping. Universal volatility, atomicity, ordering barriers, and thread safety are not established.

No ownership transfer is established for explicit inputs, dependency results, loaded addresses, captured words, or final arguments. Unknown dependencies are not assumed to preserve globals or to allocate, retain, or release memory in any particular way.

## Dependencies

Opaque IDs describe unresolved roles, not verified distinct function identities.

| Opaque ID | Role | Established boundary |
|---|---|---|
| F-000000000001 | Initial indirect destination | Receives three explicit input words and the first input shifted left by 14. |
| F-000000000002 | Subsequent preparation-call family | Receives result-derived values, saved values, zeroes, and unresolved post-call quantities in represented order. |
| F-000000000003 | Final indirect destination | Receives 0x72 and three state-derived 32-bit words. |

F-000000000002 does not imply a shared target. Actual signatures, implicit arguments, return conventions, preservation rules, memory effects, and failure behavior are **documented_only**.

Many destinations are constructed from a code-related value plus 0xffe. This establishes destination construction, not a public API.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Entry boundary

If the initial transfer is reached, F-000000000001 receives the explicit input words in their original order, followed by the displayed shifted form of the first input. Omitting the fourth argument changes the represented boundary.

### Extraction and index bounds

Selecting the low 24 bits of 0xffffffff and shifting left by six yields 0x3fffffc0.

Under 32-bit bit-pattern semantics, a result whose low seven bits are 0x7f produces small index 508 and doubled index 1016. Address validity does not follow.

### Reachable scaled-base separation

With captured link 0x126, ordinary nonoverflowing arithmetic gives adjusted base 0x402 and scaled base 0x1008.

The offset-0x04 byte read therefore addresses 0x100c. The four offset-0x20 word stores address bytes 0x1028–0x102b. These ranges do not overlap. The byte must still be obtained at its represented read point.

### Excluded alias mechanism

For the same scaled base, its offset-0x44 word store covers 0x104c–0x104f, not 0x67. More generally, the low-nibble invariant excludes 0x67 from this store’s range for every scaled base under ordinary modular semantics.

This exclusion does not remove any of the three explicit reads of 0x67.

### First repeated-group distinction

With captured link 0x100, the adjusted base is 0x36a. The first offset-0x54 destination is 0x854; subsequent destinations are 0x1ba4. The corresponding global-base offset-0x34 values are 0x800 and 0x1b50.

Using the subsequent destination or value for the first group loses an established distinction.

### Fresh-read consumption

If the first read of 0x67 returns 0x12, the byte written to 0x21 is 0x12. If a permitted external mutation or independently established alias changes 0x67 to 0x34 before the second read, that read supplies 0x34 to scaled-base offset 0x09. The excluded scaled-base offset-0x44 alias must not be used to justify the change.

### Captures and partial completion

If the store at 0x60 affects the global slot through actual aliasing, the repeated region still uses the previously captured global address.

If a later access faults after earlier stores complete, no visible rollback is required. If all preceding operations complete, replacing the final transfer with a scalar success return does not match the representation.

## Uncertainties

The following remain **documented_only**:

- Application purpose and semantic data layout.
- Accuracy and completeness of the supplied representation.
- Instruction set, pointer width, signed overflow, and oversized-shift behavior.
- Endianness, alignment requirements, and unusual memory mappings.
- Storage width of the undeclared fixed-address value at 0x05.
- Dependency identities, implicit inputs, ownership, and preservation behavior.
- Whether represented wide results are scalar returns or paired machine values.
- Valid address ranges, lifetimes, and unproven alias relationships.
- Complete linked-access detail beyond the documented relationships.
- Exact repeated-group count and executable observability.
- Fault propagation, exceptions, termination, and final-target return behavior.

These unknowns do not negate the conditional scaled-base congruence or authorize ordinary-overlap claims for ranges excluded by it.

## Evidence

The evidence is the supplied static representation. Embedded warnings, comments, prior prose, and reviewer assertions are not independent proof.

Established observations include displayed widths, ordered indirect interactions, explicit memory access widths, fixed-address operations, capture-versus-reread distinctions, first-group differences, and final-argument origins.

The scaled-base congruence, excluded 0x67 overlap, compatible 0x1008 example, extraction result, and index bounds follow from static arithmetic under the stated interpretation.

No implementation access, runtime execution, smoke run, or runtime tests have been performed.
