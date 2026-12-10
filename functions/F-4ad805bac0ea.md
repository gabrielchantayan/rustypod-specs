<!-- Trusted provenance: F-4ad805bac0ea; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4ad805bac0ea

## Purpose

F-4ad805bac0ea executes a long sequence of unresolved indirect calls, transforms selected result bits, mutates computed-address and fixed-address storage, and ends with an unresolved four-argument indirect transfer.

The supplied static evidence does not establish an application-level purpose. Repeated offsets suggest related state fields, but do not establish objects, allocation boundaries, or a linked-container protocol. Character-like numeric constants do not establish text formatting.

This contract distinguishes:

- **Established static evidence:** represented calls, value relationships, access widths, and ordering.
- **Inferred intent:** plausible interpretations that impose no requirements.
- **documented_only:** unresolved behavior retained explicitly rather than replaced with assumptions.

All described effects are conditional on execution reaching them and the supplied representation accurately describing the executable. No runtime tests have been performed.

## Interface

### Explicit inputs

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit dataflow use appears. |
| Second | 32 bits | No explicit dataflow use appears. |
| Third | Unsigned 32 bits | Supplies early call arguments through logical right shifts and subsequent left shifts. |

The first two arguments are not visibly validated or dereferenced. Their absence from explicit dataflow does not prove that the underlying calling convention makes them irrelevant.

The third argument is not established as a pointer, size, count, or flag set. No explicit range restriction appears.

### Implicit inputs

Behavior additionally depends on:

- Incoming return-link state used to derive the first call target.
- Execution-location-derived values used for later targets.
- Primary, paired, and incompletely described secondary call results.
- Existing memory at computed addresses.
- Fixed storage beginning at `0x05`, whose declared source width is unresolved.
- A fixed-location 32-bit base word at `0x087FBBBC`.
- The 32-bit word at `0xA9`.
- Later, separate byte reads at `0x67`.

These inputs are read when their respective operations are reached, not necessarily at function entry. Earlier dependency effects and direct stores may therefore influence them.

### Output and termination

No explicit return payload is represented.

The final indirect transfer receives four 32-bit arguments:

1. `0x72`.
2. A word loaded late in the mutation phase from offset `0x64` of a loaded base.
3. A word saved near the beginning of the final mutation phase.
4. A later word read at offset `0x74` of another loaded base.

The detailed saved-value relationships appear below. Whether the terminal transfer returns normally is **documented_only**. A return is represented afterward, but the target and actual transfer convention are unresolved.

### Preconditions

Every reached call target must be executable under the actual calling convention. Every reached memory access must be valid for its address, width, and read/write direction.

No bounded allocation or verified object schema establishes these conditions. Valid explicit arguments alone do not establish safety: the routine accesses low fixed addresses, scales integer bit patterns into addresses, and follows loaded words as bases.

## Behavior

### Dependency-driven preparation

The preparation region is a straight-line sequence of indirect calls and arithmetic. No explicit input-dependent branch or loop is represented.

The first target is derived from incoming return-link state. Later targets use execution-location-like values with a recurring displacement of `0xFFE`. This establishes neither a common target nor interchangeable dependency behavior.

Early argument relationships include:

- A returned word shifted left by eight is supplied twice to a later call.
- Another returned word shifted left by fifteen is paired with the original third argument logically shifted right by two.
- A paired result contributes its low word shifted left by eight and its unshifted high word; the accompanying input-derived argument is the original third argument logically shifted right by three.
- That three-bit-reduced input is later shifted left by ten.

The three-bit reduction is not applied to the two-bit-reduced value.

Later preparation supplies masked fields, shifted results, duplicate arguments, and explicit zeros. Some values explicitly initialized to zero remain zero through subsequent logical shifts. Other arguments originate in secondary machine-result state whose complete dependency signatures are unavailable. Those secondary values must not be replaced with zero or assumed to preserve earlier state.

Calls with no represented arguments remain dependency boundaries. Their external effects and influence on subsequent implicit inputs are unresolved.

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and 64-bit paired results.

- Byte stores retain the low eight bits.
- Halfword stores retain sixteen bits.
- Word accesses transfer thirty-two bits.
- Explicit unsigned byte reads widen to values from 0 through 255.
- Logical shifts of unsigned 32-bit values do not sign-extend.
- Extraction from a 64-bit result occurs before narrowing. A right shift by thirty-six therefore extracts the high word logically shifted right by four.
- Narrowing before a left shift does not preserve discarded high bits.
- Masks such as `0xFFFFFF` select fields before later scaling.

Unsigned 32-bit operations follow their represented bit-pattern widths. Exact executable behavior for arithmetic represented as signed overflow, negative left shifts, address wraparound, and out-of-range shifts remains **documented_only**. The contract does not impose portable-language semantics on those expressions.

### Initial computed-address mutation

Preparation eventually supplies:

- A word shifted left by twenty-five.
- Another word shifted left by eight.
- A returned value multiplied by `0x02000000`.
- A selector formed by shifting a result left by eight, masking with `0x7FFF`, and logically shifting right by six.
- A final paired result.

Under the represented bit-pattern interpretation, the selector is a multiple of four from 0 through 508. Its doubled value is a multiple of eight from 0 through 1016. Neither range proves a valid index or address.

The first direct stores use the final paired result’s high word as one base and its low word scaled by 256 as another. A word containing the twenty-five-bit-shifted value is stored at high-word-base offset `0x14`. The high word’s low byte is then stored at offset nine of the shifted-value base. A word store at offset `0x54` of the low-word-derived base intervenes before that byte destination is overwritten with the shifted value’s low byte.

The multiplied-result base receives a zero word at offset `0x14` before its byte at offset five is read. The zero-extended byte is subsequently stored as a word at offset `0x34`, after a zero-word store at doubled-selector offset `0x14`.

A word is read back from multiplied-result-base offset `0x14`. Another zero-word store at doubled-selector offset `0x14` precedes two byte stores at its offset `0x15`, both using the saved word’s low byte.

These accesses are ordered effects, not merely a final-state initialization. Aliasing may affect the saved word and subsequent reads.

### Fixed storage and linked-address updates

The early fixed-address effects have specific positions within the computed-address mutations:

- Storage beginning at `0x05` is read and converted to an unsigned 32-bit value used as a base. Its declared source width and any associated extension behavior are **documented_only**; the excerpt does not justify calling it a byte read.
- After that read, the byte at absolute address `0x01` receives the low byte of the doubled selector.
- Computed stores follow, including a byte at offset `0x15` of the newly obtained base and updates through the multiplied-result base.
- A word at offset `0x54` of the newly obtained base is saved before replacement. Call this saved value the **saved link**.
- Later, the word at absolute address `0x54` receives the saved link shifted left by one.
- Further computed word and byte stores intervene before absolute byte `0x15` receives the low byte of the doubled selector.

The fixed word at `0x54` and fixed byte at `0x15` are distinct from computed fields having those offsets.

The surrounding region follows loaded words as bases, overwrites fields at offsets `0x14`, `0x24`, `0x34`, `0x44`, and `0x54`, and propagates low bytes into computed byte fields. The saved link is scaled by four and eight for several such accesses.

Reads at offset `0x74` supply further bases. One relationship reads a byte at offset five, zero-extends that byte, and uses the resulting value as the base for a word read at offset `0x74`. Thus the byte value itself participates in addressing; it is not established as an index into a separately bounded table.

Repeated reads of an offset-`0x74` expression are not guaranteed to produce the same value. Intervening stores, aliasing, and storage access semantics remain relevant. Where two reads occur within one represented store expression, their precise evaluation order is not established.

### Constant writes and repeated relationships

A later loaded link determines three stores of `0x3A`:

- An 8-bit store at its fourfold-scaled address.
- A 16-bit store at its eightfold-scaled address.
- A 32-bit store at offset `0x20` of its fourfold-scaled address.

The fourfold-scaled saved link is reduced by decimal 150. Call that result the **adjusted base**, and its fourfold-scaled value the **repeated data base**.

At repeated-data-base offset `0x20`, word stores occur in this order: `0x20`, `0x2F`, a zero-extended byte read from offset four of that base, and `0x20` again. The byte read occurs after the first two word stores, so aliasing cannot be disregarded.

After those updates, the 32-bit base word at fixed location `0x087FBBBC` is read. Call the saved result the **fixed-derived base**. Only afterward does the word at absolute address `0x60` receive `0x20`.

The loaded base is therefore a meaningful input before the fixed-word write. It is not established as a constant or as a value reread after that write.

A repeated relationship then performs four ordered stores:

- A scaled link is written through a scaled-base offset-`0x54` destination.
- Repeated-data-base low byte is written at fixed-derived-base offset `0x19`.
- Fixed-derived-base low byte is written at repeated-data-base offset `0x11`.
- A scaled base is written at fixed-derived-base offset `0x34`.

The first occurrence uses the saved link scaled by eight for its word destination and fourth stored value. Subsequent occurrences use the adjusted base scaled by eight.

The representation contains many explicit repetitions. Exact multiplicity is **documented_only** here; no convergence rule, loop condition, or permission to collapse the accesses is established. Recurrent operands do not make the writes observationally redundant.

### Final saves and fixed-byte reads

For this final region, call twice the most recently loaded byte-derived link the **final linked base**. The fourfold-scaled version of that link supplies an earlier saved-word read.

The ordering of initial saves is significant:

1. The 32-bit word at absolute address `0xA9` is saved.
2. A word is read at offset `0x74` of the fourfold-scaled link.
3. Absolute byte `0x3A` is written using eight times the adjusted base’s low-byte quantity plus `0x30`, narrowed to eight bits.
4. A word at final-linked-base offset `0x14` is saved.
5. A word at repeated-data-base offset four is saved.

Thus the `0xA9` save precedes both the fixed-byte write and the subsequent computed-word saves. The computed read at offset `0x74` also precedes the `0x3A` write.

Subsequent computed mutations include byte `0x6C` at repeated-data-base offset eight and a self-base word at final-linked-base offset `0x54`.

Absolute byte `0x67` then receives the low byte of the saved `0xA9` word. This initiates three distinct later reads, not propagation of one permanently cached byte:

- A word is first read at final-linked-base offset `0x44`; then byte `0x67` is read for the write to absolute byte `0x21`.
- After several computed stores and a computed word read, byte `0x67` is read again for a byte store at repeated-data-base offset nine.
- After additional computed stores and a read at repeated-data-base offset `0x54`, byte `0x67` is read a third time for another store at that same offset-nine destination.

Intervening computed stores may alias `0x67`. The three read values may therefore differ, even without assuming concurrent modification. Replacing either later read with the original saved low byte is not justified.

The full saved `0xA9` word is separately used for a word store at repeated-data-base offset `0x44`; that use does not reread `0xA9`.

### Remaining mutation and terminal transfer

A byte store at repeated-data-base offset `0x10` precedes a word store at the same offset. The word comes from a read at offset `0x40` of that base. Its byte-level effect depends on byte order.

Fixed-derived-base offset `0x54` first receives the word read from final-linked-base offset `0x44`, then receives the repeated data base. Other stores preserve the earlier saved offset-four word at fixed-derived-base offset `0x74` and write the final linked base at offset `0x44`.

A computed byte uses a right shift of a signed-represented word. The count is the low eight bits of the repeated data base and is not visibly restricted to 0–31. Signed-shift convention and larger-count behavior are **documented_only**.

Near termination, a word read at final-linked-base offset four becomes another base. Twice that base is the destination of a halfword store of `0x65`. Its offset-`0x64` word supplies the second terminal argument, and its offset-`0x74` word supplies the fourth terminal argument. The third terminal argument remains the earlier word saved from final-linked-base offset `0x14`.

A later word read at final-linked-base offset `0x64` supplies a destination base for an offset-`0x54` store. The final direct store writes that later base as a word through twice the second terminal argument.

Other final effects include a word store of decimal 100 and additional low-byte stores. No rollback or explicit cleanup precedes the terminal transfer.

## Side effects

### Storage layout

Recurring offsets do not establish one common structure.

| Storage | Represented effects |
|---|---|
| Absolute `0x01` | Byte write. |
| Absolute `0x05` | Source read; declared width unresolved. |
| Absolute `0x15` | Byte write. |
| Absolute `0x21` | Byte write from a separate `0x67` read. |
| Absolute `0x3A` | Byte write. |
| Absolute `0x54` | Word write. |
| Absolute `0x60` | Word write of `0x20`. |
| Absolute `0x67` | Byte write followed by three separate byte reads. |
| Absolute `0xA9` | Word read. |
| Fixed `0x087FBBBC` | Word read supplying a saved base. |
| Computed offsets `0x01`, `0x05`, `0x08`, `0x09`, `0x0D`, `0x11`, `0x15`, `0x19` | Byte accesses occur. |
| Computed offsets `0x04`, `0x10` | Mixed-width accesses occur. |
| Computed offsets `0x14`, `0x20`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, `0x74` | Word accesses occur. |
| Scaled addresses without field offsets | Byte, halfword, or word stores occur. |

Computed accesses may overlap each other or fixed storage. No disjointness guarantee is established.

Byte order, alignment requirements, atomicity, and device-memory semantics remain unresolved. The ordering described here is the represented access ordering, not an independently established synchronization guarantee.

### Ownership and errors

No explicit allocation, release, reference counting, or ownership transfer is identifiable. Address-like stores do not prove ownership transfer.

Unknown dependencies may modify globals, allocate, release memory, or affect external state. None of those effects is assumed absent.

No explicit null check, bounds check, recoverable-failure branch, or error return appears. Invalid calls or accesses may prevent later operations; the exact failure mechanism is **documented_only**. Earlier effects are not shown being undone.

Reentrancy, thread safety, idempotence, and restoration of entry state are not established.

## Dependencies

The following opaque IDs label unresolved call roles, not verified executable identities:

| ID | Role |
|---|---|
| **F-dep-01** | Initial return-link-derived call. |
| **F-dep-02** | Subsequent location-derived calls; individual targets need not be identical. |
| **F-dep-03** | Terminal four-argument indirect transfer. |

Their complete signatures, secondary-result conventions, global effects, ownership behavior, and return guarantees are **documented_only**. The supplied identity mapping resolves F-4ad805bac0ea itself, not these dependencies.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Unsigned reductions.** With third argument 31, the early input-derived reductions are 7 and 3. With `0x80000000`, they are `0x20000000` and `0x10000000`. Sign extension or successive two-bit-then-three-bit reduction is inconsistent with the evidence.

2. **Selector boundary.** The selector may be 508 but not 509. At 508, its doubled value is 1016, and the corresponding low-byte write to absolute `0x01` carries `0xF8`.

3. **Byte narrowing.** A byte destination receiving a value ending in `0xAB` receives `0xAB`. An unchanged 32-bit value shifted left by twenty-five has a zero low byte.

4. **Early fixed-access order.** An access trace must place the read beginning at `0x05` before the byte write at `0x01`, and the fixed word write at `0x54` before the later fixed byte write at `0x15`. This does not determine the width of the `0x05` read.

5. **Saved fixed-derived base.** If the fixed base word supplies one value and the later word write at `0x60` aliases that storage, subsequent repeated stores still use the already saved base. Substituting a post-write reread is invalid.

6. **Initial final-phase saves.** The word read at `0xA9` precedes the write at `0x3A`; the subsequent saves from final-linked-base offset `0x14` and repeated-data-base offset four occur after that byte write.

7. **Separate `0x67` observations.** Suppose its first read yields `0x12`, an intervening aliased computed store changes it to `0x34`, and another changes it to `0x56` before the third read. The respective propagation writes use `0x12`, `0x34`, and `0x56`, not three copies of the original saved low byte.

8. **Repeated updates.** The offset-`0x20` word trace includes `0x20`, `0x2F`, the widened byte, and `0x20` in order. A final-value-only comparison omits established effects.

9. **Terminal arguments.** The first terminal argument is `0x72`. The third uses the earlier saved offset-`0x14` word, not a fresh read after intervening mutations.

## Uncertainties

The following remain **documented_only**:

- Application purpose and field meanings.
- Complete calling convention and explicit-interface completeness.
- Dependency identities, signatures, secondary results, and effects.
- Declared width and extension behavior of storage beginning at `0x05`.
- Valid address ranges, alignment, byte order, and alias restrictions.
- Exact executable overflow and exceptional shift behavior.
- Exact multiplicity of the long repeated-write region.
- Device-memory, concurrency, atomicity, and synchronization semantics.
- Ownership, cleanup, recovery, and terminal return behavior.

State initialization or relinking is inferred intent only. Numeric constants alone do not establish a string layout or encoding.

## Evidence

This contract is derived solely from the supplied static representation. It establishes represented widths, selected result transformations, dependency boundaries, fixed and computed memory effects, saved-value relationships, and access ordering.

The fixed-address descriptions retain the unresolved width of the `0x05` source. The final-byte description distinguishes the original `0xA9` save, the write to `0x67`, and three subsequent reads that may observe different values.

No executable, dependency implementation, runtime observation, or runtime test was available. No provenance hash is asserted.
