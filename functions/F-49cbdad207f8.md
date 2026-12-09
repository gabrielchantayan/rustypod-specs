<!-- Trusted provenance: F-49cbdad207f8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-49cbdad207f8

## Purpose

F-49cbdad207f8 accepts three 32-bit words, performs an ordered chain of indirect invocations and width-sensitive transformations, mutates memory through fixed and computed addresses, and ends with an unresolved four-argument indirect transfer.

**Established static evidence:** the supplied representation establishes explicit argument forwarding, extraction of words from wider results, mixed-width accesses, repeated overwrites, and dependencies between reads and later addresses.

**Inferred intent:** the cross-linked stores may manipulate structured state. No application domain, object model, text-formatting purpose, or ownership protocol is established.

This is a static behavioral contract, conditional on the representation and actual machine semantics. It does not establish that the routine can execute safely in an ordinary process address space.

## Interface

### Explicit and implicit inputs

The entry receives three explicit 32-bit words. Their signedness and semantic types are unspecified. The first indirect invocation receives them unchanged, in their original order, without preceding visible validation.

Additional inputs include:

- Incoming control-link state, used to construct the first invocation target.
- An incoming register word, shifted left by five for the first invocation’s fourth argument.
- Primary and secondary results of indirect invocations.
- Fixed-address globals and memory reached through computed addresses.
- A late-loaded 32-bit global base.
- The unresolved final transfer target.

The explicit inputs are not directly dereferenced by the visible entry body. Dependencies may interpret them as addresses or other values; their interpretations are unknown. Equal explicit inputs do not imply equal behavior.

### Output and completion

No explicit return value, success indicator, error number, or ownership token is established.

The final transfer receives four words:

| Position | Value |
|---|---|
| First | `0x72` |
| Second | A late word read at offset `0x64` from a terminal loaded base |
| Third | A previously saved word read at offset `0x14` from the doubled-link base defined below |
| Fourth | A later word read at offset `0x74` from that terminal loaded base |

The second and fourth arguments are read at different times, with intervening stores. They are not an atomic snapshot. A return is represented after the transfer; whether the transfer returns is **documented_only**.

### Preconditions

Completion requires executable indirect targets, readable and writable ranges of the required widths, meaningful derived addresses, and support for the observed fixed low-address accesses. Platform alignment, privilege, and device-access requirements must also hold.

No visible checks enforce these conditions.

## Behavior

### Invocation phase and arithmetic

The first target depends on incoming control-link state plus displacement `0xFFE`. Subsequent targets are predominantly formed from successive code-location tokens plus that displacement. These expressions do not establish a callback table, a shared callee, or distinct function identities.

The straight-line invocation chain includes sites with no explicit arguments shown, sites forwarding transformed results, sites forwarding saved results across intervening calls, and sites receiving explicit zeros. A site with no shown arguments does not establish that argument registers are zero or irrelevant. Unused explicit results do not make an invocation optional: dependency effects remain unknown.

Represented 64-bit results are split into low and high 32-bit words. Common forwarding patterns include the low word shifted left by eight alongside the unchanged high word, duplicated transformed low words, and masked or shifted high words. Some values derive from secondary register results rather than an explicitly declared scalar result.

For width interpretation:

- Narrowing precedes subsequent operations where shown. Discarded bits are not recoverable by a later right shift.
- Explicitly unsigned right shifts are logical.
- Shifting a represented unsigned 64-bit result right by 36 and narrowing selects its high word shifted right by four.
- Byte and halfword stores retain only the low eight and sixteen bits respectively.
- Explicitly byte-typed reads used as word values are zero-extended.
- Signed-looking shifts and multiplications may overflow. Modular 32-bit arithmetic is a conditional interpretation, not an established replacement for unknown machine semantics.
- Explicitly zeroed saved values remain zero through their shown shifts under fixed-width interpretation; invocations receiving them still occur.

The complete site-by-site invocation schedule and ABI interpretation are **documented_only** in this document. The broad forwarding patterns do not authorize reordering, merging, or omitting sites.

### Address roles

The following names describe numerical roles, not object types:

| Role | Origin |
|---|---|
| **Shifted base** | A low result word shifted left by 25 |
| **Scaled base** | A separate result multiplied by `0x02000000` |
| **Compact index** | Another result shifted left by eight, masked with `0x7FFF`, then logically shifted right by six |
| **Compact base** | Twice the compact index |
| **Saved shifted word** | A separate result shifted left by eight |
| **Initial pair** | Low and high words of the final represented 64-bit result before direct mutation |
| **Global-derived base** | The value of the global at `0x05`, converted to an unsigned 32-bit quantity |
| **Earlier loaded base** | A word read at global-derived-base offset `0x54`, before that location is overwritten |
| **Fourfold base** | Four times the earlier loaded base |
| **Adjusted value** | Fourfold base minus `0x96` |
| **Derived base** | Four times the adjusted value |
| **Late base** | The 32-bit base loaded from a separate global after the constant-store region |

Under 32-bit bit-vector interpretation, the compact index ranges from 0 to 508 in multiples of four, and the compact base from 0 to 1016 in multiples of eight.

**The access width of the global at `0x05` is unresolved.** Its declaration is absent. Conversion of its value to unsigned 32 bits establishes the converted value’s width, not the underlying memory-access width or a byte-sized range. This differs from the explicitly byte-typed derived-address reads.

### Opening mutation and early fixed-address accesses

The initial pair’s high word first addresses a word store at offset `0x14`, containing the shifted base. The shifted base’s offset `0x09` then receives the high word’s low byte. A word store through 256 times the initial pair’s low word, at offset `0x54`, contains the scaled base. The shifted-base byte location is then overwritten with the shifted base’s own low byte.

Next, scaled-base offset `0x14` receives a zero word. An explicit byte read at scaled-base offset `0x05` supplies a zero-extended word store at scaled-base offset `0x34`; between that read and store, compact-base offset `0x14` receives zero. A subsequent word read at scaled-base offset `0x14` is retained. Compact-base offset `0x14` receives zero again, followed by two byte stores at compact-base offset `0x15`, both containing the retained word’s low byte.

These accesses precede the global read at fixed address `0x05`. The meaningful fixed-address ordering is:

| Fixed access | Position and dependency |
|---|---|
| Read global at `0x05`, width unresolved | After the two opening byte stores at compact-base offset `0x15`; its converted value establishes the global-derived base |
| Byte write at `0x01` | Immediately after that global read; contains the compact base’s low byte, before the write at global-derived-base offset `0x15` |
| Word write at `0x54` | Later, between a word store at compact-base offset `0x14` containing a shifted result and two word stores there containing the earlier loaded base; fixed `0x54` receives twice the earlier loaded base |
| Byte write at `0x15` | After those two word stores and two byte stores at compact-base offset `0x15` containing the fourfold base’s low byte; contains the compact base’s low byte, before the next store at fourfold-base offset `0x54` |

After the fixed `0x01` write, global-derived-base offset `0x15` receives the compact index’s low byte. The routine writes the saved shifted word’s low byte at scaled-base offset `0x11`, writes the full saved shifted word through the retained opening word at offset `0x54`, and overwrites scaled-base offset `0x11` with zero.

Only then is the earlier loaded base read from global-derived-base offset `0x54`. That location is subsequently overwritten with the retained opening word. Thus, the earlier loaded base is not an entry-state snapshot and may reflect preceding aliases.

### Cross-linked mutation

The routine next combines words loaded at offsets `0x74`, `0x64`, and `0x04` with explicitly byte-typed reads at offset `0x05`.

Important dependencies include:

- A word from scaled-base offset `0x74` becomes a destination base for offset `0x54` and byte offset `0x09`.
- Compact-base offset `0x74` supplies further destinations and a doubled value. An expression using that location both as destination-base source and stored-value source contains separate reads; their intra-expression evaluation order is not resolved here.
- The earlier loaded base is stored into its own offset `0x24` twice, with intervening writes.
- Fourfold-base offset `0x54` is overwritten repeatedly with saved and scaled values.
- A byte read at fourfold-base offset `0x05` becomes a base for a word read at offset `0x74`.
- A word read at fourfold-base offset `0x04` becomes another base whose offset `0x05` is read twice as a byte. Writes separate these byte reads; their values need not match.
- The second of those byte reads supplies the base for another word read at offset `0x74`.

Call the result of that last word read the **link value**. Twice the link value is the **doubled-link base**; four times the link value is the **quadrupled-link base**. Both remain relevant after the repeated-update region.

The intervening accesses include self-value word stores at offsets `0x14` and `0x24`, byte writes at offsets `0x09`, `0x0D`, and `0x15`, and word writes at offsets `0x34`, `0x44`, and `0x54`. These are not evidence of reference counts, list links, lengths, or ownership fields.

The detailed trace of this cross-linked subsection is **documented_only** beyond the dependencies and fixed-address ordering stated here. It must not be reconstructed by assuming non-aliasing or substituting final values for intermediate accesses.

### Constants and repeated updates

The link value determines three constant-store destinations: a byte `0x3A` at four times the link value, a halfword `0x003A` at eight times it, and a word `0x0000003A` at four times it plus `0x20`. They occur in that order.

Derived-base offset `0x20` then receives, in order, word values `0x20`, `0x2F`, the zero-extended byte read at derived-base offset `0x04`, and `0x20`. For ordinary memory without interference, the last successful store leaves `0x20`; the intermediate operations remain part of the visible trace.

After these stores, the late base is loaded from its global, and fixed address `0x60` receives word `0x20`.

The repeated region has an exceptional first group:

| Group | Initial word destination | Initial word value | Final word at late-base offset `0x34` |
|---|---|---|---|
| First | Eight times the earlier loaded base, plus `0x54` | Quadrupled-link base | Eight times the earlier loaded base |
| Subsequent | Eight times the adjusted value, plus `0x54` | Quadrupled-link base | Eight times the adjusted value |

Between each group’s initial and final word stores, late-base offset `0x19` receives the derived base’s low byte, followed by derived-base offset `0x11` receiving the late base’s low byte.

Both destination and final stored value distinguish the first group. The repetition does not visibly advance an array index. Its exact multiplicity is **documented_only** here; the excerpt contains fixed repeated accesses, not an established data-dependent loop. Collapsing them to final memory contents is not trace-equivalent.

### Late fixed-address observations

After the repeated region, a 32-bit word is read at fixed address `0xA9`, followed by a word at quadrupled-link-base offset `0x74`. The latter word’s low byte is used later.

Fixed address `0x3A` then receives the low byte of eight times the adjusted value plus `0x30`. Words are subsequently saved from doubled-link-base offset `0x14` and derived-base offset `0x04`.

Before fixed address `0x67` is written, byte stores update doubled-link-base offset `0x0D` and derived-base offsets `0x08`, `0x0D`, and `0x09`; the offset `0x08` value is `0x6C`. A word store at doubled-link-base offset `0x54` contains the doubled-link base itself. Fixed `0x67` then receives the low byte of the saved `0xA9` word.

**Three later reads of byte `0x67` are distinct observations:**

| Observation | Use | Relevant ordering |
|---|---|---|
| First | Supplies the byte assignment to fixed `0x21` | After the word read at doubled-link-base offset `0x44`; before the following byte and word mutation interval |
| Second | Supplies a byte store at derived-base offset `0x09` | After the interval described below; before a byte write at doubled-link-base offset `0x09` |
| Third | Supplies another byte store at derived-base offset `0x09` | After that doubled-link-base byte write, a word write at derived-base offset `0x44`, and a word read at derived-base offset `0x54` |

Between the first and second observations, the routine writes a byte at derived-base offset `0x10`, writes a word at late-base offset `0x54`, writes a shifted byte at doubled-link-base offset `0x01`, and overwrites late-base offset `0x54` with the derived base. It then reads a word at derived-base offset `0x40` and writes words at late-base offset `0x74`, derived-base offset `0x10`, and late-base offset `0x44`.

Between the second and third observations, doubled-link-base offset `0x09` receives the derived base’s low byte, derived-base offset `0x44` receives the saved `0xA9` word, and derived-base offset `0x54` is read as a word to establish a **terminal destination**.

Potential aliases in either interval can change `0x67`. None of these three reads may be replaced by the saved low byte from `0xA9`, or by an earlier observation of `0x67`.

The shifted-byte store uses a signed-looking right shift of the word read at doubled-link-base offset `0x44`, with a count taken from the derived base’s low eight bits. Counts outside 0–31 are possible; their execution semantics are **documented_only**.

### Final mutation and transfer

Following the third `0x67` observation, the terminal destination receives a byte at offset `0x0D` from the saved quadrupled-link-base word’s low byte. Doubled-link-base offset `0x54` is restored to the earlier saved offset-`0x14` word. A fresh word read at derived-base offset `0x14` supplies a later byte store.

Further mutations write that saved quadrupled-link-base byte at doubled-link-base offset `0x11`, then overwrite derived-base offset `0x09` and word offset `0x44` using the terminal destination.

A word read at doubled-link-base offset `0x04` establishes the **terminal loaded base**. A halfword `0x0065` is stored at twice that base before its offset `0x64` word is read for the second dispatch argument. The terminal destination then receives the fresh derived-base word’s low byte at offset `0x11` and word value 100 at offset `0x54`.

Next, terminal-loaded-base offset `0x74` is read for the fourth dispatch argument, followed by doubled-link-base offset `0x64`, which establishes the **final store base**. After a byte write at doubled-link-base offset `0x09`, the final two direct operations are word stores:

- The second dispatch argument at final-store-base offset `0x54`.
- The final store base at twice the second dispatch argument.

The indirect transfer follows both stores.

## Side effects

The visible body performs 8-, 16-, and 32-bit memory accesses, plus a global read at `0x05` whose access width is unresolved. Unknown dependencies can add further effects.

Accesses may overlap. In particular, byte offset `0x15` lies inside a word starting at offset `0x14`. Endianness determines which numerical byte is affected. No atomicity, locking, memory barrier, transaction boundary, or rollback is established.

No allocator or release dependency is identified. Address-valued results do not establish ownership, validity, lifetime, or permission to release memory. Unknown callees may allocate, release, retain, or mutate state; global preservation must not be assumed.

There is no visible validation branch, bounds check, null check, translated error result, or cleanup path. Failure at an invalid target or inaccessible address has no established recovery behavior. Earlier successful effects are not visibly undone.

## Dependencies

Only F-49cbdad207f8 has a resolved supplied identity. The following opaque IDs describe unresolved roles, not verified functions:

| Opaque ID | Visible responsibility | Unresolved behavior |
|---|---|---|
| F-unknown-entry | Receives the three input words and shifted implicit word | Identity, ABI, results, memory and register effects |
| F-unknown-chain | Denotes intermediate indirect invocation sites | Site identities, target aliasing, result interpretation, state effects |
| F-unknown-dispatch | Receives the final four words | Identity, return behavior, ownership, failures |

Different sites may reach the same function. Different target expressions do not prove different callees.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry forwarding.** Inputs `0x11223344`, `0x55667788`, and `0x99AABBCC` reach F-unknown-entry in that order. An implicit register word of 3 supplies fourth argument 96.

2. **Word separation.** For a represented result with low word `0x12345678` and high word `0x9ABCDEF0`, a site forwarding the low word shifted left by eight and the unchanged high word receives `0x34567800` and `0x9ABCDEF0`, under 32-bit bit-vector semantics.

3. **Compact boundary.** A compact-index source whose low seven bits are `0x7F` yields compact index 508 and compact base 1016 under that interpretation. No bounds check is established.

4. **Unknown global width.** The unsigned-32-bit conversion of the global at `0x05` does not justify accepting only a byte read or restricting its converted value to 0–255.

5. **First-group distinction.** If the earlier loaded base is `0x100`, then the adjusted value is `0x36A`. Without overflow, the first initial word destination is `0x854`, while subsequent groups use `0x1BA4`. The final word at late-base offset `0x34` contains `0x800` in the first group and `0x1B50` subsequently.

6. **Fresh `0x67` observations.** If intervening aliasing stores change byte `0x67`, fixed `0x21` and the two later derived-base byte stores may receive different values. Reusing the saved `0xA9` byte fails this criterion.

7. **Intermediate visibility.** Observing only the final `0x20` at derived-base offset `0x20` does not validate the ordered preceding writes and byte read.

8. **Partial failure and dispatch.** A later access failure has no established rollback. If final dispatch is reached, both final direct word stores have already occurred and its first argument is `0x72`.

## Uncertainties

The following remain **documented_only**:

- Application intent, semantic input types, valid layouts, ownership, and lifetime.
- Actual ABI, indirect identities, secondary-register semantics, and dependency effects.
- Overflow, address wrapping, signed shifts, and oversized shift-count behavior.
- Endianness, alignment, privileges, and fixed-address mappings.
- The underlying width and type of the global at `0x05`.
- Ordinary-memory versus device or externally changing storage semantics.
- Exact invocation-site schedule, detailed cross-linked access trace, and repetition multiplicity not enumerated here.
- Allowed aliasing, concurrency, reentrancy, and global preservation.
- Final-transfer return behavior.

These limits do not authorize invented validation, non-aliasing guarantees, cleanup, or dependency preservation.

## Evidence

This contract is based solely on static inspection of the supplied representation. Comments, prior prose, and feedback are not independent proof of behavior.

Explicit widths, constants, data dependencies, and represented ordering support the established claims. Arithmetic examples are conditional where machine semantics are unresolved. Intent is identified separately from observed structure.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed. No snapshot hash or independently verified provenance is asserted.
