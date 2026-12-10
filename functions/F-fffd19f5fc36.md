<!-- Trusted provenance: F-fffd19f5fc36; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fffd19f5fc36

## Purpose

F-fffd19f5fc36 performs an ordered chain of indirect calls and integer transformations, followed by direct memory mutations and a final unresolved indirect transfer.

No domain-level purpose is established. Repeated offsets, self-references, and character-like constants do not establish initialization, serialization, text formatting, list manipulation, or resource cleanup.

This contract distinguishes:

- **Established static evidence:** represented inputs, operations, widths, data dependencies, and access ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which this contract supplies no executable guarantee.

All later-stage requirements are conditional on execution reaching that stage. An unresolved dependency may fail, modify state, or not return.

## Interface

### Explicit inputs

| Input | Represented width | Established consumption |
|---|---:|---|
| First argument | 32 bits | No explicit consumption in the visible body. |
| Second argument | 32 bits | No explicit consumption in the visible body. |
| Third argument | Signed 32 bits | Shifted left by 29 bits; that transformed value occupies two argument positions in an early indirect call. |

The first two arguments are not established as behaviorally irrelevant. Early indirect calls have incomplete interfaces; their access to incoming register state is unresolved.

### Implicit inputs

Execution also depends on:

- Incoming control context used to derive the first indirect target.
- An incoming unsigned 32-bit register quantity consumed by logical right shifts of 3 and 7 bits.
- Primary and secondary register results from indirect calls.
- Results represented as paired 32-bit halves of 64-bit quantities.
- Memory at calculated addresses and fixed low addresses.
- A separately stored 32-bit address-like value captured during the direct-memory phase.
- An unresolved final transfer target.

The three explicit arguments therefore do not determine the complete behavior.

### Outputs and completion

No explicit return value is represented. Outputs consist of dependency interactions, memory mutations, and the final transfer.

That transfer receives four represented 32-bit arguments:

1. `0x72`.
2. A word obtained late by following a field at offset `0x64`.
3. A word saved near the beginning of the final mutation stage.
4. A word read late from offset `0x74` of another loaded base.

A return follows the represented transfer. Whether the target returns, and its complete calling convention, are **documented_only**.

### Preconditions, storage, and ownership

Successful traversal requires support for every executed access and indirect target. The direct phase includes very low addresses, calculated addresses, mixed-width accesses, and potentially unaligned word accesses.

No object schema, buffer extent, nullability rule, allocation boundary, or ownership annotation is established. Address-like values are also shifted, multiplied, narrowed, and stored as data.

No allocation or release is identifiable in the visible body. Unknown dependencies may allocate, release, retain, or invalidate storage. No preservation of globals, memory lifetimes, or ownership is assumed.

## Behavior

### 1. Indirect interactions and arithmetic

Before its first explicit data-memory write, the function executes a long straight-line sequence of indirect calls. The first target depends on incoming control context. Subsequent targets are represented using address-relative calculations with displacement `0xFFE`.

The visible body contains no conditional branch or loop controlling this sequence. Dependencies may have their own control flow. Calls without represented arguments remain substantive interactions; neither purity nor absence of implicit inputs follows from their appearance.

Earlier results feed later calls through:

- Logical right shifts of unsigned 32-bit quantities.
- Left shifts of represented 32-bit quantities.
- Masks selecting low-order portions of differing widths.
- Extraction of low and high 32-bit halves.
- Unsigned 64-bit right shifts, including 34, 36, and 44 bits, followed by narrowing.
- Repeated argument values and explicit or derived zeros.

A paired result does not establish one semantic 64-bit return object. It establishes consumption of both represented halves; the underlying result convention is unresolved.

For conditional arithmetic examples, 32-bit shifts, products, additions, and subtractions use a bit-vector interpretation: bits above bit 31 are discarded. This is not a claim that every signed expression has defined language-level behavior.

Under that interpretation:

- The third argument’s 29-bit left shift retains only its low three input bits.
- Shifting that result left by another 10 bits produces zero.
- A 32-bit quantity shifted left by 25 has 25 low zero bits.
- A quantity shifted left by 16, then masked to its low 16 bits, is zero.
- An unsigned 64-bit quantity shifted right by 44 has at most 20 significant bits.
- Byte-to-unsigned-word conversions zero-extend.

These conclusions do not establish whole-function equivalence for inputs sharing selected bits: implicit inputs and dependency effects remain unresolved.

### 2. Entry into direct memory mutation

The following descriptive terms identify captured values, not object types:

| Term | Meaning |
|---|---|
| **Shifted base** | An earlier call result multiplied by `0x02000000`. |
| **Packed base** | The low half of another paired result shifted left by 25. |
| **Compact index** | A call result shifted left by 8, masked to `0x7FFF`, then logically shifted right by 6. |
| **Compact base** | Twice the compact index. |
| **Shifted payload** | A separately retained call result shifted left by 8. |
| **Final pair** | The last paired result before direct writes begin. |

The compact index is a multiple of four from 0 through 508. The compact base is a multiple of eight from 0 through 1016. These ranges follow from the stated bit-vector interpretation, not from a heap-layout assumption.

The opening mutation phase establishes these ordered access boundaries:

- A word containing the packed base is written at the final pair’s high half plus `0x14`. A byte containing that high half’s low byte is then written at packed base plus `0x09`.
- A word containing the shifted base is written at 256 times the final pair’s low half plus `0x54`. The byte at packed base plus `0x09` is then overwritten with the packed base’s low byte.
- A zero word is written at shifted base plus `0x14`, followed by a byte read at shifted base plus `0x05`.
- After a zero word write at compact base plus `0x14`, the captured byte is published as a zero-extended word at shifted base plus `0x34`.
- The word at shifted base plus `0x14` is then captured. Another zero word write at compact base plus `0x14` precedes two byte writes at compact base plus `0x15`, both containing the captured word’s low byte.

The word read is not replaced contractually by a known zero. Intervening writes may overlap its storage. Likewise, identical repeated writes remain distinct represented accesses.

### 3. Linked and scaled mutations

A byte read at absolute address `0x05` is interpreted as an unsigned address base. After that read, the function writes the compact base’s low byte to absolute address `0x01` and performs further calculated byte writes.

The word at the byte-derived base plus `0x54` is captured before that location is replaced. Call this captured word the **root value**. Its doubled, quadrupled, and eightfold forms subsequently serve as addresses or stored values.

This phase includes:

- Publication of the shifted payload through a previously captured word plus `0x54`.
- A byte write at shifted base plus `0x11`, later replaced by zero.
- Reads through offsets `0x74`, followed by writes through offset `0x54`.
- Two separated self-reference writes at root value plus `0x24`.
- Repeated replacement of compact base plus `0x14`.
- A word write of twice the root value at absolute address `0x54`.
- A byte write at absolute address `0x15`.
- Byte publications at offsets `0x09`, `0x0D`, and `0x15`.
- Word publications at offsets `0x14`, `0x34`, `0x44`, and `0x54`.

Repeated reads of a field are not generally interchangeable with reuse of a saved value. One represented self-reference assignment uses the compact base’s `0x74` field both to obtain a destination base and as stored data. The representation does not resolve the evaluation order between those expression-level reads.

Later accesses use the quadrupled root value, follow a field at offset `0x64`, and load another base from offset `0x04`. Byte reads at that loaded base plus `0x05` occur at separate points, with intervening stores.

The later of these bytes addresses a word at byte-value plus `0x74`, without a visible table-index scale. Call that captured word the **link value**. Its doubled form becomes the **doubled-link base**; its quadrupled form becomes the **scaled working base**.

No structure schema follows from these offset patterns.

### 4. Constants, captured stored base, and repeated publication

The constant `0x3A` is written with three distinct widths:

- One byte at four times the link value.
- One halfword at eight times the link value.
- One word at four times the link value plus `0x20`.

The quadrupled root value is reduced by `0x96`; call the result the **adjusted value**. Four times that adjusted value is the **derived base**.

At derived base plus `0x20`, word writes publish `0x20`, then `0x2F`, then a zero-extended byte read from derived base plus `0x04`, then `0x20` again. The byte read occurs after the first two word writes.

**After the last of those writes, the separately stored address-like word is captured. Only then is the word `0x20` written at absolute address `0x60`.** Call the captured value the **stored base**. Subsequent publications use this capture, not a reload after the `0x60` write. If the write overlaps the storage from which the value was loaded, it does not retroactively change the capture.

A finite straight-line run then repeats a four-access publication pattern:

- A word publication of the scaled working base through a scaled destination plus `0x54`.
- A byte publication of the derived base’s low byte at stored base plus `0x19`.
- A byte publication of the stored base’s low byte at derived base plus `0x11`.
- A word publication of a scaled value at stored base plus `0x34`.

The first group uses eight times the root value for its scaled destination and final stored value. Later groups use eight times the adjusted value. The captured stored base remains the addressing input throughout.

The repetition is not an inferred loop, variable iteration count, or retry mechanism. Exact multiplicity is **documented_only** here; repeated accesses must not be collapsed into one final-state update.

### 5. Final-stage captures and mutation ordering

The beginning of this stage has a definite cross-access order:

1. The word at absolute address `0xA9` is captured.
2. The word at scaled working base plus `0x74` is captured.
3. A byte is written at absolute address `0x3A`, containing the low eight bits of eight times the adjusted value plus `0x30`.
4. The word at doubled-link base plus `0x14` is captured.
5. The word at derived base plus `0x04` is captured.

The last two captures therefore occur after the byte write at `0x3A`. They cannot be moved before it where overlap would change the observed values.

Subsequent byte publications use the previously retained low bytes of the derived and stored bases. These include a byte at doubled-link base plus `0x0D`, `0x6C` at derived base plus `0x08`, and the stored base’s low byte at derived base plus `0x0D` and plus `0x09`. A self-reference word write at doubled-link base plus `0x54` follows.

The saved `0xA9` word’s low byte is then written to absolute address `0x67`. **Three subsequent reads of `0x67` are distinct:**

- After a word is captured from doubled-link base plus `0x44`, a byte read of `0x67` supplies the byte write at absolute address `0x21`.
- After further calculated stores and a word read at derived base plus `0x40`, another byte read of `0x67` supplies a write at derived base plus `0x09`.
- After a byte write at doubled-link base plus `0x09`, a word write of the saved `0xA9` value at derived base plus `0x44`, and a word capture at derived base plus `0x54`, a third byte read of `0x67` supplies another write at derived base plus `0x09`.

These are not reuse of the initially published byte. Intervening calculated stores may overlap `0x67`.

Between the first and second reads, the captured `0x44` word supplies a byte write at derived base plus `0x10` and a word write at stored base plus `0x54`. A signed right shift of that word supplies a byte at doubled-link base plus `0x01`; its count is the derived base masked to eight bits. The stored base’s `0x54` field is then overwritten with the derived base.

The word read from derived base plus `0x40` later replaces the earlier byte at derived base plus `0x10`. The initially saved derived-base `0x04` word is published at stored base plus `0x74`, and the doubled-link base at stored base plus `0x44`.

After the third read of `0x67`, further publications include:

- The low byte of the saved scaled-working-base `0x74` word at offsets `0x0D` and `0x11` of calculated bases.
- Restoration of the saved doubled-link `0x14` word to doubled-link base plus `0x54`.
- A word capture at derived base plus `0x14`.
- Replacement of derived base plus `0x09` and plus `0x44` using the base captured from derived base plus `0x54`.

The low-byte-masked shift count can represent 32 through 255. Behavior for such oversized counts is **documented_only**; modulo-32 reduction is not established.

### 6. Final transfer preparation

A fresh word read at doubled-link base plus `0x04` supplies an address-like value. A halfword containing `0x65` is written at twice that value.

A word is then read at that loaded value plus `0x64`. This becomes the final transfer’s second argument. Before the final argument capture, calculated writes publish a saved low byte at offset `0x11` and the word 100 at offset `0x54`.

A fresh word read at the loaded value plus `0x74` supplies the fourth transfer argument. Another word is read at doubled-link base plus `0x64`. Remaining writes publish the loaded value’s low byte at doubled-link base plus `0x09`, update a calculated `0x54` field, and write through twice the second transfer argument.

The unresolved transfer then receives `0x72`, the captured `0x64` word, the saved doubled-link `0x14` word, and the freshly captured `0x74` word. No explicit validation or error branch intervenes.

## Side effects

Observable interactions include indirect calls, byte/halfword/word accesses, fixed low-address accesses, repeated stores, overlapping-width stores, and the final transfer.

No rollback, recovery, status return, transactional boundary, atomicity guarantee, reentrancy guarantee, or thread-safety guarantee is established. A fault or dependency failure may occur after earlier effects.

The supplied material reports overlapping global-like symbols. Their independence is therefore not assumed; physical overlap details remain unresolved. Endianness, alignment requirements, volatile treatment, device-memory behavior, and concurrent access semantics are **documented_only**.

## Dependencies

Only F-fffd19f5fc36 has a supplied opaque function identity. No additional dependency IDs are invented.

| Dependency interaction | Established evidence | Unresolved contract |
|---|---|---|
| Entry-context-derived indirect call | Occurs first | Full inputs, results, state effects, return behavior |
| Address-relative indirect calls | Fixed represented sequence | Identities, semantics, preservation rules |
| Primary and secondary result production | Values feed later transformations | Complete result convention |
| Paired-result production | Both 32-bit halves are consumed | Whether they form one semantic result |
| Final indirect transfer | Four represented arguments, beginning with `0x72` | Target selection, ownership effects, return behavior |

No dependency is assumed to preserve globals or own or release any particular memory.

## Acceptance examples

These are conditional review criteria, not executed tests.

1. **Argument narrowing:** Under 32-bit bit-vector semantics, third arguments 1 and 9 both produce `0x20000000` at the 29-bit shift. Whole-function equivalence does not follow.

2. **Unsigned byte publication:** A captured byte `0xFE` from shifted base plus `0x05` produces word `0x000000FE` at shifted base plus `0x34`.

3. **Stored-base capture survives overlap:** If the separately stored word contains a supported base and its storage overlaps the later word write at `0x60`, repeated publications still address through the value captured before that write.

4. **Final-stage capture boundary:** If the byte write at `0x3A` overlaps either later-captured field, that capture observes memory after the write. The `0xA9` and scaled-working-base `0x74` captures precede it.

5. **Independent `0x67` observations:** If an intervening calculated store changes `0x67`, a later derived-base `0x09` publication uses its own subsequent byte read. It need not match the byte previously written to `0x21` or the earlier `0x09` publication.

6. **Access multiplicity and width:** Both compact-base `0x15` byte writes remain represented. The three `0x3A` publications retain their respective 8-, 16-, and 32-bit widths.

7. **Partial failure:** An inaccessible calculated destination does not imply a skipped access, rollback, or defined error return. Earlier effects may already exist.

8. **Final arguments:** If the final transfer is reached, its third argument is the earlier saved doubled-link `0x14` word, not a fresh read of the later-mutated field.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and object model.
- Complete calling convention and implicit entry inputs.
- Dependency identities, contracts, and preservation behavior.
- Exact repeated-publication multiplicity.
- Valid address ranges, storage extents, and lifetimes.
- Endianness, alignment, and low-address legitimacy.
- Signed arithmetic fidelity and oversized-shift behavior.
- Expression-level ordering where multiple reads occur within one assignment.
- Global-storage overlap relationships.
- Concurrency, atomicity, and device-memory semantics.
- Whether the final transfer returns.
- Fidelity of the supplied representation to executable behavior.

**Inferred intent:** repeated self-references and cross-publications may encode relationships among address-like values. Character-like constants may encode data. Neither interpretation is a requirement.

## Evidence

This contract is based on static inspection of the supplied restricted representation. Prior prose, reviewer claims, and embedded warnings are not independent execution evidence.

The capture before the `0x60` write, the three distinct reads of `0x67`, and the ordered opening final-stage captures are directly represented access relationships. Arithmetic deductions are conditional where target semantics are unresolved.

No dependency bodies, executable behavior, instruction trace, or runtime observations establish the remaining unknowns. No runtime tests have been performed.
