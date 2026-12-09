<!-- Trusted provenance: F-f9d93addd613; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f9d93addd613

## Purpose

F-f9d93addd613 forwards an opaque 32-bit input to an indirect dependency, continues through an extended ordered sequence of indirect calls, and then performs interleaved computed-address and fixed-address memory accesses before an unresolved terminal transfer.

The established behavior is a trace of calls, arithmetic transformations, reads, and writes. An application-level purpose—such as parsing, formatting, initialization, or object maintenance—is not established. Numeric constants resembling character codes do not establish text output.

This contract distinguishes:

- **Established static evidence:** operations, widths, and ordering represented in the supplied material.
- **[INFERENCE]:** conclusions conditional on an additional execution-model assumption.
- **documented_only:** unresolved matters for which no executable guarantee is asserted.

No runtime tests have been performed.

## Interface

### Explicit input and result

The sole explicit input is an **opaque 32-bit value**. Its signedness, semantic range, and possible pointer interpretation are unspecified.

F-dep-001 receives the complete input bit pattern. No explicit validation, masking, or conversion precedes that call.

No explicit return value is represented. The terminal dependency receives four arguments. If that operation returns normally, F-f9d93addd613 subsequently returns without an explicit result. Normal completion is not guaranteed.

### Implicit inputs

Execution also depends on:

- An incoming return-link value used to derive the entry call target.
- Embedded location tokens used to derive later targets.
- Primary and secondary dependency-result channels.
- Results saved across intervening calls.
- Memory reached through computed addresses.
- Fixed-address globals.
- A global base loaded before the repeated-write region.
- An unresolved terminal target.

The explicit input is not directly established as a buffer address or length for the memory suffix. Dependencies could connect it to later state, but that relationship is **documented_only**.

### Widths, layout, and arithmetic

| Category | Represented width |
|---|---:|
| Explicit input | 32 bits |
| Ordinary scalar values and address calculations | 32 bits |
| Explicit byte accesses | 8 bits |
| Halfword stores | 16 bits |
| Word accesses | 32 bits |
| Some dependency-result containers | 64 bits |

The 64-bit containers are separated into low and high 32-bit portions at several call sites. Whether these represent scalar results or paired result channels is unresolved.

Offsets are in bytes. No object extent, allocation size, field type, or ownership follows from an offset.

Byte and halfword stores retain the low eight and low 16 source bits respectively. Explicit unsigned-byte reads promoted to words contribute values from 0 through 255.

**Exception:** the named global at fixed address `0x05` is converted to an unsigned 32-bit value, but its declaration is absent. Its underlying memory-access width and extension behavior are **documented_only**. This conversion does not establish an eight-bit load or a result limited to 255.

For conditional arithmetic examples, the **32-bit bit-vector model** means that intermediate arithmetic retains the low 32 bits. This is not an unconditional claim about signed overflow in the represented execution environment.

### Preconditions and errors

Each reached indirect target must be callable, and each reached memory access must be permitted at its represented width.

No explicit null, bounds, alignment, or dependency-status check is shown. No error result, recovery path, transaction, or rollback is established. Failure can leave an already executed prefix of effects in place.

Very low fixed addresses and heavily scaled computed addresses are used. Their validity in an ordinary process address space cannot be assumed.

## Behavior

### Indirect-call prefix

F-dep-001 has a target derived from the incoming return link plus `0xFFE` and receives the explicit input unchanged.

The remaining prefix is a long straight-line sequence of indirect calls, represented here by the F-dep-002 family. Call interfaces include zero through four explicit arguments, shifted results, low and high result portions, repeated argument values, literal zeros, secondary result-channel values, and saved values reused after intervening calls.

“No explicit arguments” does not mean “no implicit inputs.” Unknown targets may consume register state or modify memory and globals.

No local loop or conditional branch is represented in this prefix. Later calls and the direct-memory suffix are reached only if preceding dependencies return normally. Similar argument patterns do not establish identical targets, equivalent behavior, purity, or replaceability.

### Width-sensitive transformations

The prefix uses left shifts, logical right shifts of unsigned values, scaling, and masking. Masks select fields of 24, 22, 21, 20, 19, 18, and 17 bits, together with smaller fields including those selected by `0x3FFF`, `0x1FFF`, `0xFFF`, `0x7FF`, and `1`.

Mask placement and intermediate widths matter. **[INFERENCE] Under the 32-bit bit-vector model**, a left shift by 28 followed by another left shift by 28 produces zero; an unbounded-precision calculation would not model the same transformation.

A late right shift has a signed-looking operand and a count taken from an address’s low byte. Negative-operand semantics and counts of 32 or greater remain **documented_only**. No shift-count masking rule is assumed.

### Opening memory effects

The opening suffix uses the final dependency result’s two 32-bit portions, an earlier result scaled by `2²⁵`, another result shifted left by 25, and a **small index** obtained by left-shifting a result by eight, retaining 15 low bits, then logically shifting right by six.

Under the 32-bit interpretation, the small index ranges from 0 through 508 in steps of four. The **doubled index** ranges from 0 through 1016 in steps of eight.

The initial effects have these ordering constraints:

- A word at the final high-result base plus `0x14` receives the saved 25-position-shifted value.
- A byte at the shifted-value base plus `9` receives the high-result portion’s low byte.
- A word at the final low-result portion scaled by 256, plus `0x54`, receives the earlier `2²⁵`-scaled result.
- The same offset-`9` byte destination then receives the saved shifted value’s low byte.

A zero word is written at the `2²⁵`-scaled base plus `0x14`. An explicit byte read at that base plus `5` precedes a zero word store at doubled index plus `0x14`; the saved byte is then written, zero-extended, at the scaled base plus `0x34`.

The word at the scaled base plus `0x14` is read back before another zero store at doubled index plus `0x14`. Its loaded value becomes both an address base and a byte source. It cannot unconditionally be replaced by zero because the intervening computed accesses may alias it.

Two consecutive byte stores at doubled index plus `0x15` receive that loaded word’s low byte.

### Early fixed-address boundaries and the scaling seed

The **converted fixed value** is the unsigned 32-bit conversion of the named global at `0x05`. Its load occurs after those two consecutive offset-`0x15` byte stores and before the byte store at fixed address `0x01`.

The fixed `0x01` store receives the **low byte of the doubled index**. It precedes:

- A byte store of the small index’s low byte at converted fixed value plus `0x15`.
- A byte store of a saved shifted result at the `2²⁵`-scaled base plus `0x11`.
- A word store through the word read back from offset `0x14`, at that loaded base plus `0x54`.
- A zero-byte overwrite at the scaled base plus `0x11`.

Only after these effects does the function load the **scaling seed**: the word at converted fixed value plus `0x54`. This is not necessarily an address derived from a zero-extended byte. The same word location is subsequently overwritten with the earlier offset-`0x14` result.

Further computed effects include an offset-`0x34` store through the doubled index, offset-`0x74` loads followed by stores through the loaded words at offset `0x54`, and repeated stores at scaling seed plus `0x24` and at another loaded base plus `9`.

The fixed-address word mutation at `0x54` occurs within this activity:

- A word at doubled index plus `0x14` first receives the earlier `2²⁵`-scaled result doubled.
- Fixed address `0x54` then receives **twice the saved scaling seed**, as a word.
- Doubled index plus `0x14` subsequently receives the saved scaling seed twice, as two separate word stores.

The function then performs two consecutive byte stores at doubled index plus `0x15`, each receiving the low byte of four times the scaling seed. **After both stores**, fixed address `0x15` receives the **low byte of the doubled index**. This fixed store precedes the next computed offset-`0x54` word store through four times the seed and the offset-`0x34` word store through the doubled index.

These fixed stores can alias computed accesses. Their ordering is not part of the unresolved repetition-count question.

### Computed state and literal-store phase

Subsequent operations use four times the scaling seed as a recurring base. Loaded words become new bases, sometimes after doubling. An explicit byte at offset `5` can itself become the base for an offset-`0x74` word read.

This phase includes repeated offset-`0x15` byte stores, offset-`0x44` word updates, self-address stores at offset `0x14`, and accesses through offsets `4`, `0x54`, `0x64`, and `0x74`. Repeated reads of an offset-`5` byte remain distinct reads; earlier values cannot substitute without additional aliasing guarantees.

For the remaining description:

- The **carrier value** is the word obtained by the later offset-`0x74` read through an explicitly loaded byte.
- The **doubled carrier** is twice that value.
- The **quadrupled carrier** is four times that value.
- The **adjusted seed** is four times the saved scaling seed minus decimal 150.
- The **adjusted base** is four times the adjusted seed.

These are descriptive arithmetic roles, not recovered data types.

Numeric `0x3A` is written as a byte at the quadrupled carrier, as a halfword at eight times the carrier value, and as a word at quadrupled carrier plus `0x20`.

At adjusted base plus `0x20`, four word stores occur in order: `0x20`, `0x2F`, an explicitly read unsigned byte from adjusted base plus `4`, and `0x20`. That byte read occurs after the second store and before the third. It is not an entry-state snapshot.

### Repeated-write region

A word-sized **global base** is loaded once. Fixed address `0x60` then receives the word `0x20`, before the repeated groups begin.

Each represented group orders four stores:

1. A word at an eight-times-seed destination plus `0x54`, receiving the quadrupled carrier.
2. A byte at global base plus `0x19`, receiving the adjusted base’s low byte.
3. A byte at adjusted base plus `0x11`, receiving the saved global base’s low byte.
4. A word at global base plus `0x34`, receiving the corresponding eight-times-seed value.

The first group uses the **original scaling seed** for its destination and fourth-store value. Subsequent groups use the **adjusted seed**. These are different arithmetic derivations, not guaranteed different addresses or values.

For scaling seed 50, the adjusted seed is also 50. Both fourth-store derivations produce 400. The events remain separate despite equal values and destinations.

The global base is not reloaded within the pattern. Aliasing a store with its backing global location does not replace the saved base.

The independently verified repetition count remains **documented_only**. The repeated events are not reduced to their final memory state.

### Post-repetition fixed-address interleavings

The first post-repetition memory boundaries are specifically:

- A word read at fixed address `0xA9`.
- A word read at quadrupled carrier plus `0x74`.
- A byte store at fixed address `0x3A`.
- A word read at doubled carrier plus `0x14`.
- A word read at adjusted base plus `4`.

The fixed `0x3A` byte receives the **low byte of eight times the adjusted seed plus `0x30`**. Thus the `0xA9` and offset-`0x74` reads precede this mutation, while the saved offset-`0x14` and offset-`4` reads follow it. Moving the fixed store across these reads changes the represented behavior when addresses overlap.

The next mutation group writes the adjusted base’s low byte at doubled carrier plus `0x0D`, `0x6C` at adjusted base plus `8`, and the saved global base’s low byte at adjusted base plus `0x0D` and then plus `9`. A self-address word store at doubled carrier plus `0x54` follows.

The low byte of the saved `0xA9` word is then written to fixed address `0x67`. **Before `0x67` is read for the copy to fixed address `0x21`, a word is read at doubled carrier plus `0x44`.** That intervening read must remain between the fixed write and fixed read.

The offset-`0x44` result supplies a byte at adjusted base plus `0x10`, a word at global base plus `0x54`, and the variable-right-shift byte at doubled carrier plus `1`. Global base plus `0x54` is subsequently overwritten with the adjusted base.

### Later fixed reads and terminal state

An adjusted-base offset-`0x40` word read precedes a store of the saved offset-`4` word at global base plus `0x74`. The offset-`0x40` result is then stored at adjusted base plus `0x10`, overlapping the earlier byte there. Global base plus `0x44` next receives the doubled carrier.

There are **two further reads of fixed address `0x67`**, each supplying a separate byte store at adjusted base plus `9`:

- The first follows the global-base offset-`0x44` store.
- Between the two reads, a byte at doubled carrier plus `9` receives the adjusted base’s low byte; adjusted base plus `0x44` receives the saved `0xA9` word; and a word is read at adjusted base plus `0x54`.
- The second read occurs after that offset-`0x54` load and supplies the second offset-`9` store.

Neither read is replaced by the byte originally written to `0x67`; intervening computed stores may alias it.

The loaded offset-`0x54` word becomes another base. Its offset-`0x0D` receives the saved post-repetition offset-`0x74` word’s low byte. Doubled carrier plus `0x54` receives the saved post-repetition offset-`0x14` word.

After a word read at adjusted base plus `0x14`, further byte and word updates affect offsets `0x11`, `9`, and `0x44`. A word read at doubled carrier plus `4` supplies the **late base**. A halfword `0x65` is stored at twice that base before its offset-`0x64` word is read.

The later loaded base receives the low byte of the adjusted-base offset-`0x14` word at offset `0x11`, then decimal 100 at offset `0x54`. A word is read at late base plus `0x74`, followed by a word read at doubled carrier plus `0x64`. Final writes include a byte at doubled carrier plus `9`, a word through the latter loaded base at offset `0x54`, and a word at twice the late-base offset-`0x64` result.

F-dep-003 receives, in order:

1. `0x72`.
2. The word read at late base plus `0x64`.
3. The saved post-repetition word read at doubled carrier plus `0x14`.
4. The word read at late base plus `0x74`.

## Side effects

All indirect calls are potential memory, global-state, ownership, and control-flow boundaries. Their implementations are unknown.

The direct suffix performs byte, halfword, and word mutations, including overlapping, repeated, and later-overwritten stores. The contract preserves represented access order, not merely final contents. It does not establish hardware atomicity or synchronization guarantees.

| Fixed address | Represented activity |
|---|---|
| `0x01` | Byte store: low byte of doubled index |
| `0x05` | Named-global read converted to unsigned 32 bits; underlying width and extension documented_only |
| `0x15` | Byte store: low byte of doubled index |
| `0x21` | Byte store supplied by a fresh `0x67` read |
| `0x3A` | Byte store: low byte of eight times adjusted seed plus `0x30` |
| `0x54` | Word store: twice saved scaling seed |
| `0x60` | Word store: `0x20` |
| `0x67` | Byte store, copy-source read, and two later separate byte reads |
| `0xA9` | Word read |

These addresses are not established as disjoint from computed accesses.

No allocation or release is directly identified. Passing or storing a value does not establish ownership transfer, retention, release, or lifetime extension.

## Dependencies

The dependency IDs below are document-local opaque identifiers, not recovered target identities.

| ID | Role | Established interface |
|---|---|---|
| F-dep-001 | Entry indirect dependency | Unchanged explicit 32-bit input |
| F-dep-002 | Remaining prefix dependency family | Ordered sites with zero through four explicit arguments; primary and secondary results consumed |
| F-dep-003 | Terminal unresolved dependency | Four ordered arguments specified above |

F-dep-002 does not imply one shared implementation. Global preservation, memory ownership, error signaling, and termination behavior are **documented_only** for every dependency.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Input preservation.** Input `0x89ABCDEF` reaches F-dep-001 unchanged.

2. **Width and masks.** Under the 32-bit model, `0x01000001` shifted left eight becomes `0x00000100`. Masking `0xFFFFFFFF` to 24 bits before shifting left six produces `0x3FFFFFC0`.

3. **Explicit byte promotion.** An explicit unsigned offset-`5` byte read yielding `0xFE` produces word `0x000000FE` when copied as a word. This criterion does not establish the width of the named `0x05` global.

4. **Doubled-index fixed bytes.** If the small index is 132, the doubled index is 264. Fixed `0x01` and fixed `0x15` each receive `0x08`, at their distinct positions described above.

5. **Saved seed mutation.** For scaling seed 51, fixed `0x54` receives word 102 between the surrounding doubled-index offset-`0x14` stores.

6. **Equal and unequal derivations.** Seed 50 yields adjusted seed 50 and repeated-region fourth-store value 400 throughout. Seed 51 yields adjusted seed 54: the first value is 408 and later values are 432.

7. **Post-repetition fixed byte.** Adjusted seed 54 yields fixed `0x3A` byte `0xE0`, the low byte of 480. The `0xA9` and quadrupled-carrier offset-`0x74` reads precede it; the saved offset-`0x14` and offset-`4` reads follow it.

8. **Fresh fixed reads.** If an intervening computed store changes `0x67`, a later offset-`9` copy consumes the changed byte. The three represented source reads of `0x67` are not one snapshot.

9. **Failure and terminal arguments.** A non-returning dependency prevents guarantees about later effects. If F-dep-003 is reached, its first argument is `0x72`, not the recently stored decimal 100.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and data model.
- Exact calling convention and implicit state.
- Dependency identities, implementations, preservation rules, and ownership effects.
- Scalar versus paired-channel interpretation of 64-bit result containers.
- Signed overflow, negative right shifts, and oversized shift counts.
- Endianness, alignment, memory volatility, and external observers.
- Underlying access width and extension of the named `0x05` global.
- Validity of low addresses, alias relationships, and object boundaries.
- Independently verified repeated-group multiplicity.
- Returning-call versus other-transfer semantics of the terminal operation.
- Correspondence between the supplied static representation and executable behavior.

**[INFERENCE]** Recurring offsets may suggest structured state. Neither those offsets nor character-like constants establish object types or an output format.

## Evidence

The supplied static representation establishes the explicit 32-bit input, indirect-call prefix, width-sensitive transformations, direct-memory suffix, and unresolved terminal operation.

The fixed-address values and boundaries follow from their represented data flow: doubled-index truncation at `0x01` and `0x15`; doubled saved seed at `0x54`; adjusted-seed arithmetic at `0x3A`; and separately positioned reads of `0x67`.

The `0x05` expression establishes conversion to an unsigned word, but the missing global declaration prevents a load-width or zero-extension guarantee.

No dependency implementations, authoritative machine-interface specification, complete memory map, runtime traces, tools, or runtime tests were used. Acceptance examples are conditional deductions, not observed execution results.
