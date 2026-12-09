<!-- Trusted provenance: F-b6dd3b87dc2a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b6dd3b87dc2a

## Purpose

F-b6dd3b87dc2a performs an ordered sequence of indirect dependency invocations and integer transformations, followed by mixed-width memory mutations and a final unresolved indirect transfer.

No application-level purpose is established. The visible operations do not establish initialization, text output, decoding, collection management, or memory management. Character-like constants and recurring offsets are insufficient to assign those meanings.

This contract distinguishes:

- **Established static evidence:** represented operations, data dependencies, access widths where recoverable, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior requiring additional interface, machine, memory-map, or execution evidence.

All behavioral requirements are conditional on the supplied representation accurately describing the executable behavior. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Treatment |
|---|---:|---|
| First argument | 32 bits | Forwarded unchanged to the first indirect dependency. No direct dereference is established. |
| Second argument | Signed 32 bits | Forwarded unchanged and separately shifted left by six positions for the first invocation. |

No explicit length, capacity, ownership flag, output buffer, or error destination is represented.

### Implicit inputs

Execution additionally depends on:

- Incoming return-link state, which determines the first indirect target.
- Successive embedded control locations used to compute later targets.
- Primary results, represented two-word results, and incompletely specified secondary-register results.
- Existing fixed-address and computed-address storage.
- Arithmetic, address, alignment, byte-order, and access semantics of the execution environment.

The explicit arguments alone do not determine the effects.

### Outputs and completion

The represented interface has no explicit return value. Observable outputs include dependency invocations, reads, stores, and control transfer.

The terminal invocation receives four represented 32-bit arguments:

1. `0x72`.
2. A word captured late from offset `0x64` of a loaded base.
3. A word captured earlier in the final region from offset `0x14` of another base.
4. A later word read from offset `0x74` of the base supplying the second argument.

A return is represented after that invocation. Whether its target returns normally is **documented_only**.

### Preconditions and ownership

Every reached indirect target must be callable, and every reached memory access must be permitted for execution to continue. These are environmental preconditions, not validations performed here.

No input rejection, null check, bounds check, alignment check, dependency-status check, or allocation-size check is represented.

No ownership transfer is established. Address-like words are not proven to denote allocations, and dependencies are not assumed to preserve globals, retain nothing, or release memory.

## Behavior

### Indirect-call phase

The first target is formed from incoming return-link state plus `0xFFE`. It receives the first argument, the unchanged second argument, and the second argument shifted left by six positions.

Further targets are formed from successive embedded control locations plus `0xFFE`. Some bases are represented as code-location references rather than ordinary integer values.

The phase has these established properties:

- Invocations occur in the represented sequence.
- Some have no represented explicit arguments; this does not establish a machine-level zero-input interface.
- Some results are discarded.
- Other results feed later invocations immediately or survive across intervening calls.
- Two-word results are separated into low and high 32-bit portions.
- Secondary-register values are consumed despite incomplete producer interfaces.
- Zero arguments recur, including invocations with several zero arguments.
- No represented conditional branch rejects either explicit input or bypasses the subsequent direct-memory phase.

A represented two-word result need not be one semantic 64-bit number. It may encode independent result words.

Unknown dependencies may modify shared storage, invalidate address-like values, retain arguments, perform external effects, fault, or fail to return. Consequently, this phase cannot be replaced by a pure aggregate calculation merely because its explicit transformations appear arithmetic.

### Width and arithmetic requirements

Most calculations use 32-bit intermediates. Direct stores later use 8, 16, and 32 bits.

Transformations include left shifts through 31 positions, unsigned right shifts, low-bit masks, scaling by two, four, eight, and `0x02000000`, and subtraction of `0x96` before address scaling.

Masks retain portions ranging from individual bits through 24 bits; represented masks also include 11-, 12-, 13-, 14-, 16-, 17-, 18-, 19-, 20-, 21-, and 22-bit portions.

Unsigned extraction from represented 64-bit results includes shifts by 32, 34, 36, and 44 positions. A shift by 34 extracts the high word shifted right by two; shifts by 36 and 44 extract that word shifted right by four and twelve. The low word does not contribute.

Intermediate width matters. Under a truncating 32-bit word interpretation, a left shift by eight followed by an unsigned right shift by eight retains only the original low 24 bits.

Signed left shifts, signed multiplication, and potentially overflowing address calculations are present. Portable signed-overflow behavior is not established. Arithmetic examples involving truncation are conditional on a 32-bit machine-word interpretation, not unrestricted mathematical arithmetic.

### Direct-memory roles

The following names describe captured values, not validated objects:

| Role | Meaning |
|---|---|
| Shifted base | A late dependency result scaled by `0x02000000`. |
| Link base | An earlier low result word shifted left by 25 positions. |
| Saved shifted word | Another result shifted left by eight positions. |
| Selector | A result shifted left by eight, masked with `0x7FFF`, then logically shifted right by six. |
| Doubled selector | Twice the selector. |
| Paired result | The final represented two-word result before direct mutation. |

Under truncating 32-bit shifts, the selector is a multiple of four from zero through 508. Its double is a multiple of eight from zero through 1016.

### Initial mutations and fixed-storage input

The initial mutation order is significant:

- The paired result’s high word supplies a base whose offset `0x14` receives the link base.
- Link-base offset `9` receives the low byte of that high word.
- A word at 256 times the paired result’s low word, plus `0x54`, receives the shifted base.
- Link-base offset `9` then receives the low byte of the link base.

These byte stores are separate observable events.

Next, shifted-base offset `0x14` is cleared, followed by a byte read at shifted-base offset `5`. Doubled-selector offset `0x14` is cleared. The byte read is zero-extended into a word at shifted-base offset `0x34`. Shifted-base offset `0x14` is then reread.

Another clear at doubled-selector offset `0x14` precedes two byte stores at its offset `0x15`, both using the low byte of the captured reread. That reread must not be replaced unconditionally by zero: intervening storage may overlap it.

The next fixed-storage input is the value read at address `0x05`, converted to an unsigned 32-bit base. After this read, address `0x01` receives the low byte of the doubled selector. The captured base from `0x05`, rather than a later reread, determines a byte destination at offset `0x15` and a word destination at offset `0x54`.

The former receives the selector’s low byte. The latter is read before replacement with the previously captured shifted-base-offset-`0x14` word. Call the word obtained before that replacement the **root word**.

The declaration of the fixed symbol at `0x05` is absent; its physical read width is **documented_only**. Its read timing, conversion, and subsequent address use are established.

### Linked mutations and fixed stores

Subsequent effects follow words at offsets including `0x74`, `0x64`, and `4`. They include self-referential stores, repeated replacements, and byte truncation of address-like values.

The fixed word store at `0x54` receives twice the root word. It occurs between a word store at doubled-selector offset `0x14` using a dependency-derived shifted value and later replacements of that destination with the root word.

After those replacements, two byte stores at doubled-selector offset `0x15` use the low byte of four times the root word. Only then does fixed address `0x15` receive the low byte of the doubled selector.

This ordering is required even if the computed destinations overlap fixed storage. The word store at `0x54` and byte store at `0x15` are distinct effects, not fields of an established object.

Further mutations use four and eight times the root word. A byte read at offset `5` is zero-extended and used as an address base for a word read at offset `0x74`. That pattern occurs again after intervening stores; the later read is not an earlier snapshot.

For the following regions, define these additional roles:

- **Leaf word:** the word obtained by the later byte-based lookup at offset `0x74`.
- **Leaf pair:** twice the leaf word.
- **Adjusted base:** four times the root word minus `0x96`.
- **Lane base:** four times the adjusted base.

The function stores `0x3A` as a byte at four times the leaf word, as a halfword at eight times the leaf word, and as a word at four times the leaf word plus `0x20`.

At lane-base offset `0x20`, four successive word stores contain:

1. `0x20`.
2. `0x2F`.
3. The zero-extended byte read at lane-base offset `4`, read at this point.
4. `0x20`.

These are memory mutations, not established character output.

### Fixed anchor and repeated region

Immediately after those four word stores, the function reads a 32-bit **anchor word from fixed address `0x087FBBBC`**. This is a direct memory input, not an unresolved dependency result.

After capturing the anchor, it stores the word `0x20` at fixed address `0x60`. Thus, even if `0x60` overlaps storage supplying the anchor, the repeated region uses the already captured anchor.

The repeated region uses four relationships:

| Destination | Stored value |
|---|---|
| Scaled word destination at offset `0x54` | Four times the leaf word |
| Anchor offset `0x19`, byte | Low byte of the lane base |
| Lane-base offset `0x11`, byte | Low byte of the captured anchor |
| Anchor offset `0x34`, word | A scaled base |

The first scaled word destination is eight times the root word plus `0x54`, and the first anchor-offset-`0x34` value is eight times the root word. Subsequent repeated groups use eight times the adjusted base for both corresponding relationships.

Within each group, the scaled word store precedes the anchor byte store, then the lane byte store, then the anchor word store. No intervening indirect calls are represented.

The anchor is not reread for each group. Earlier dependencies or preceding stores may affect its fixed source before capture; later aliasing writes do not retroactively change the captured word.

Repetition remains observable. Identical nominal destinations and values do not justify merging stores where overlapping storage, device behavior, or external observation matters. Numeric multiplicity is **documented_only** in this contract.

### Final region: captured words and fixed-byte traffic

After the repeated region, a word is read from fixed address `0xA9`. Next, a word is captured from offset `0x74` of four times the leaf word.

The following fixed byte store at `0x3A` receives the low eight bits of eight times the adjusted base plus `0x30`. Words are then captured from leaf-pair offset `0x14` and lane-base offset `4`.

Before writing fixed address `0x67`, the function performs byte stores at leaf-pair offset `0x0D` and lane-base offsets `8`, `0x0D`, and `9`, followed by a self-referential word store at leaf-pair offset `0x54`. The lane-base-offset-`8` byte is `0x6C`; the other bytes derive from the captured lane base or anchor.

Fixed address `0x67` then receives the low byte of the word previously read at `0xA9`.

A word read at leaf-pair offset `0x44` occurs before a fresh byte read from `0x67` supplies the store at fixed address `0x21`. The fixed-byte read cannot be replaced merely by the low byte of the earlier `0xA9` snapshot.

The captured offset-`0x44` word then supplies a byte at lane-base offset `0x10`, a word at anchor offset `0x54`, and a shifted byte at leaf-pair offset `1`. The shift count is the low byte of the lane base. This is a signed-word right-shift expression; negative-value behavior and counts exceeding 31 remain **documented_only**.

Anchor offset `0x54` is subsequently overwritten with the lane base. A fresh word read at lane-base offset `0x40` precedes:

- A word store at **anchor offset `0x74`**, containing the previously captured word from lane-base offset `4`.
- A word store at lane-base offset `0x10`, containing the fresh offset-`0x40` word.
- A word store at anchor offset `0x44`, containing the leaf pair.

A second fresh read of byte storage at `0x67` supplies a byte store at lane-base offset `9`. After a byte store at leaf-pair offset `9` and a word store at lane-base offset `0x44`, the function reads lane-base offset `0x54`. A third fresh read from `0x67` then supplies another byte store at lane-base offset `9`.

These three reads from `0x67` are separate events: one supplies `0x21`, and two supply computed-address stores. Intervening writes may alias `0x67`, so the values need not agree.

### Final linked writes and transfer

The captured lane-base-offset-`0x54` word becomes another destination base. Its offset `0x0D` receives the low byte of the earlier captured leaf-related offset-`0x74` word.

Leaf-pair offset `0x54` is restored from the captured leaf-pair-offset-`0x14` word. A fresh word read at lane-base offset `0x14` supplies a later byte store. Additional writes replace leaf-pair offset `0x11`, lane-base offset `9`, and lane-base offset `0x44`.

A word read at leaf-pair offset `4` supplies a new base. A halfword at twice that base receives `0x65`. A word is captured from its offset `0x64`; intervening byte and word stores include decimal `100` at the other destination base’s offset `0x54`.

The function then captures the new base’s offset-`0x74` word and separately reads leaf-pair offset `0x64`. Final mutations include a byte at leaf-pair offset `9`, a word at offset `0x54` of the latter loaded destination, and a word at twice the captured offset-`0x64` value.

Only after these effects does the terminal invocation occur. Its second argument is that captured offset-`0x64` value; its third is the saved leaf-pair-offset-`0x14` word; its fourth is the later offset-`0x74` capture.

## Side effects

### Access vocabulary

Offsets are byte offsets. They do not establish a common structure or allocation boundary.

| Offset or region | Represented access |
|---|---|
| `1`, `5` | Byte accesses |
| `8`, `9`, `0x0D`, `0x10`, `0x11`, `0x15`, `0x19` | Byte writes at selected bases |
| `4` | Word reads; also a byte read at a selected base |
| `0x14`, `0x24`, `0x34`, `0x44`, `0x54` | Word reads or writes |
| `0x40`, `0x64` | Word reads |
| `0x74` | Word reads and a word write at anchor offset `0x74` |
| Scaled addresses | Byte, halfword, and word stores |

Direct effects include fixed storage at `0x01`, `0x05`, `0x15`, `0x21`, `0x3A`, `0x54`, `0x60`, `0x67`, `0xA9`, and `0x087FBBBC`.

### Aliasing and observation

Reads observe preceding overlapping writes under the environment’s byte-order rules. Byte stores affect one byte; halfword and word stores affect their represented widths. Unsigned byte-to-word conversions zero-extend.

Captured values and later rereads are distinct. Neither snapshot isolation nor transactional updates are established. Fixed addresses must not be silently relocated into ordinary objects.

No identifiable direct allocation or release occurs. Dependencies may nevertheless change ownership or lifetime. Reentrancy, atomicity, and thread safety are **documented_only**.

### Errors

No explicit error result, rollback, retry, cleanup path, or exception handler is represented. A fault or nonreturning dependency prevents assertions about later effects. Earlier effects are not established to be undone.

## Dependencies

These opaque IDs describe unresolved roles, not recovered target identities.

| Opaque ID | Role |
|---|---|
| F-00000001 | Entry indirect dependency; receives both arguments and the six-position shifted second argument. |
| F-00000002 | Subsequent indirect-dependency family; consumes transformed words, constants, and incompletely specified secondary results. |
| F-00000003 | Terminal indirect dependency; receives four words after direct mutation. |

Grouping under F-00000002 does not imply a shared target. Individual interfaces, preservation rules, side effects, and ownership behavior are unavailable.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Initial forwarding.** Arguments `0x12345678` and `3` produce an initial invocation with those unchanged words and a third word of `192`.

2. **Truncating shift.** Under 32-bit truncation, second argument `0x04000000` produces zero as the shifted third argument while remaining unchanged as the second argument.

3. **High-word extraction.** A paired result with high word `0x80000004`, logically shifted right by 34 as an unsigned 64-bit quantity, yields `0x20000001`, independently of its low word.

4. **Unsigned byte extension.** A shifted-base-offset-`5` byte of `0xE1` supplies word value `225` at offset `0x34`.

5. **Fixed-input capture.** If the read at `0x05` supplies base `0x200`, later access at its offset `0x54` uses `0x254`, even if a subsequent store changes fixed storage at `0x05`.

6. **Anchor timing.** If the anchor read obtains `0x1000`, repeated anchor-byte destinations use `0x1019`. A later aliasing store does not cause an implicit anchor reread.

7. **Anchor mutation.** With nonoverlapping memory, a captured lane-offset-`4` word of `0x11223344` is stored as a word at captured-anchor offset `0x74`.

8. **Fresh fixed-byte reads.** If the first read from `0x67` observes `0x12` and an intervening aliasing write changes it to `0x34`, the store at `0x21` may contain `0x12` while a later computed-address byte store contains `0x34`.

9. **Observable overwrites.** With nonaliasing ordinary memory, the four lane-offset-`0x20` word stores leave `0x20`; their intermediate stores and intervening byte read remain distinct events.

10. **Interrupted execution.** A fault after earlier stores does not imply rollback or execution of the terminal dependency.

## Uncertainties

The following remain **documented_only**:

- Application purpose and accuracy of the represented function boundary.
- Individual dependency interfaces and secondary-result provenance.
- Signed overflow, signed shifts, address wrapping, and oversized shift counts.
- Byte order, alignment, memory permissions, and volatility.
- Physical read width of the undeclared fixed symbol at `0x05`.
- Object boundaries, allocation sizes, ownership, and lifetimes.
- Numeric repeated-store multiplicity in this contract.
- Terminal-target behavior and normal-return guarantees.

Recurring offsets may suggest structured state, but that is inferred intent only. Unusual low addresses may reflect a special execution environment or representation artifacts. Neither interpretation removes the established accesses or their ordering.

## Evidence

The supplied static representation supports the explicit input widths, indirect-call sequence, integer transformations, mixed-width mutations, fixed anchor read, anchor-offset-`0x74` word write, and separately timed fixed-byte reads described above.

The operation at `0x087FBBBC` visibly supplies the anchor after the four recurring-destination stores and before the word store at `0x60`. The final region separately represents the read at `0xA9`, store at `0x3A`, store at `0x67`, and three subsequent reads from `0x67`.

Dependency bodies, verified symbol declarations, a memory map, and a machine-semantics contract are unavailable. Embedded comments and prior documents are not independent proof. No runtime tests have been performed.
