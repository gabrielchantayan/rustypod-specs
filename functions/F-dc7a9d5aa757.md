<!-- Trusted provenance: F-dc7a9d5aa757; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dc7a9d5aa757

## Purpose

F-dc7a9d5aa757 performs an ordered sequence of indirect invocations, transforms dependency-provided bit patterns, updates memory through computed and fixed addresses, and finishes with an unresolved four-argument indirect invocation.

**Established static evidence:** the supplied representation exposes one explicit 32-bit input, implicit entry state, apparent 32-bit and 64-bit dependency results, and direct 8-bit, 16-bit, and 32-bit memory accesses. Repeated stores and fresh reloads are significant parts of the displayed behavior.

**Inferred intent:** shifts and masks suggest packed-field manipulation; computed-address writes suggest modification of interconnected state. No application format, object model, device protocol, or ownership scheme is established.

This contract describes the supplied static representation conditionally. It does not establish target architecture, executable fidelity, or successful execution in an ordinary process address space.

## Interface

### Inputs

The sole explicit input is an opaque **32-bit bit pattern**. It is forwarded as the first argument of the initial indirect invocation. No interpretation as an address, handle, count, or signed quantity is established, and no explicit validation is visible.

Implicit inputs include:

- A 32-bit unsigned entry value used for field extraction.
- Incoming linkage state used to form the first indirect destination.
- Dependency results, including apparent paired-word or 64-bit values.
- Additional post-call register contents not fully explained by formal results.
- Contents of computed-address memory and fixed-address storage.
- The destination of the final indirect invocation.

The explicit input alone therefore does not determine execution.

### Outputs

There is no declared result. Observable outputs comprise dependency interactions, ordered memory accesses, modifications to reached storage, and effects of the final indirect destination.

The final invocation receives four displayed 32-bit arguments:

1. `0x72`.
2. A word read near the end from offset `0x64` of a late-loaded base.
3. A word saved earlier from offset `0x14` of another derived base.
4. A later word read from offset `0x74` of the same late-loaded base used for the second argument.

These are bit patterns, not established typed references or ownership transfers.

### Preconditions

Reaching the final invocation requires every preceding dependency to return normally and every reached memory access to be supported at its displayed width. Computed destinations include very low addresses, scaled integer values, and bases obtained from individual bytes.

No visible checks establish callability, accessibility, bounds, alignment, lifetime, or permissions. No normal error-return protocol is established.

## Behavior

### Interpretation and ordering

The following mathematical labels describe relationships, not recovered types:

- **Scaled base:** a dependency-provided 32-bit value multiplied by \(2^{25}\).
- **Bounded component:** another dependency result shifted left by eight, masked to 15 bits, then logically shifted right by six.
- **Bounded base:** twice the bounded component.
- **Saved root:** a word loaded during the early memory-update phase, as specified below.
- **Adjusted component:** four times the saved root, minus `0x96`.
- **Field base:** four times the adjusted component.
- **Publication base:** the word read from fixed address `0x087FBBBC`.
- **Link value:** a later word obtained through a byte-selected address.
- **Doubled link** and **quadrupled link:** twice and four times that link value.

For conditional arithmetic examples, scaling and left shifts retain the low 32 bits. This bit-vector convention does not resolve target semantics for displayed signed overflow or invalid shift counts.

Ordering statements concern the displayed direct accesses and invocations. They do not assert that unknown dependencies are pure, that computed regions are disjoint, or that the environment cannot modify memory.

### Dependency-driven transformation phase

The initial indirect invocation receives the explicit input and the unsigned entry value logically shifted right by three. Its destination depends on incoming linkage state plus `0xFFE`.

Two further invocations precede the first displayed four-argument transformation. Interpreting the preceding apparent 64-bit result as low and high 32-bit words, that transformation receives:

- The low word shifted left by eight.
- The high word unchanged.
- Entry bits 25–31, positioned in bits 0–6.
- Entry bits 22–31, positioned in bits 10–19.

A long straight-line sequence follows. Displayed argument lists range from no explicit arguments to four arguments. They include shifted results, duplicated values, saved earlier fields, extra post-call register values, and explicit zeros.

Unsigned extraction includes masks of different widths and right shifts of apparent 64-bit values by 34, 36, and 44 before narrowing. A 44-bit extraction is not a shift of an already narrowed 32-bit word. Logical right shifts must not be replaced by arithmetic right shifts.

No visible branch treats a dependency result as success or failure. Conventional error-like values are transformed and forwarded unless the dependency changes control flow. Calls cannot be removed or reordered merely because their displayed result is unused or a displayed argument is zero.

The complete dependency trace is **documented_only** at this level: the evidence establishes many ordered invocations, but their identities, signatures, implicit arguments, and semantics remain unresolved.

### Initial computed-address updates

Under the 32-bit bit-vector interpretation, the bounded component equals four times the low seven bits of its provider. Its range is 0–508 in multiples of four. The bounded base ranges from 0–1016 in multiples of eight. Only seven input bits survive formation of the scaled base.

The first direct-update group has these significant ordering properties:

- A word is written at offset `0x14` of the last apparent result’s high-word base.
- A byte at another dependency-derived base plus `0x09` receives that high word’s low byte.
- A word at the last result’s low word scaled by 256, plus `0x54`, receives the scaled base.
- The earlier byte destination is written again, now from the saved dependency-derived value.
- Zero is written at scaled-base offset `0x14`; a byte is then read at its offset `0x05`.
- Zero is written at bounded-base offset `0x14`.
- The byte just read is zero-extended and written as a word at scaled-base offset `0x34`.
- A word is read at scaled-base offset `0x14`.
- Bounded-base offset `0x14` receives another zero word, followed by two byte stores at offset `0x15`, both using the low byte of the saved word read.

Repeated stores remain separate accesses. A prior zero store is not permission to replace a later read with a constant, especially where aliasing or special memory behavior is unresolved.

### Early fixed storage and saved-root derivation

After those duplicate byte stores, the routine reads the unsigned byte at fixed address `0x05`. Its zero-extended value becomes an address base.

The next fixed write is an **8-bit write at `0x01`**, containing the low byte of the bounded base. It occurs after the `0x05` read and before the byte write at offset `0x15` of the byte-selected base.

Before the saved root is loaded, further computed writes include:

- The bounded component’s low byte at byte-selected-base offset `0x15`.
- A dependency-derived byte at scaled-base offset `0x11`.
- A dependency-derived word at offset `0x54` of the previously saved word used as a base.
- Zero at scaled-base offset `0x11`.

The **saved root** is then read as a 32-bit word at offset `0x54` of the base selected by fixed byte `0x05`. That location is subsequently overwritten with the earlier saved word. Thus the saved root is the value present at this particular read, not necessarily an entry-state value.

Later in this phase, bounded-base offset `0x14` receives a derived scaled word. The routine then performs a **32-bit fixed write at `0x54`**, containing twice the saved root. Two subsequent word stores at bounded-base offset `0x14` each contain the saved root.

Two byte stores at bounded-base offset `0x15` then contain the low byte of four times the saved root. After them, an **8-bit fixed write at `0x15`** contains the low byte of the bounded base.

The writes at `0x01` and `0x15` therefore share a derivation, but not a position in the access sequence. Computed writes between them may overlap either fixed location.

### Linked updates and constant-write region

Subsequent accesses derive bases from the saved root, words at offsets `0x04`, `0x64`, and `0x74`, and bytes at offset `0x05`. Stores include self-valued words, scaled values, low-byte fragments, and repeated byte writes at offset `0x15`.

A byte loaded at offset `0x05` of a previously loaded base is zero-extended and used as the base of a word read at offset `0x74`. This particular read supplies the **link value** used in the later regions.

The constant-write region writes `0x3A` as:

- A byte at the quadrupled link.
- A halfword at eight times the link value.
- A word at quadrupled-link offset `0x20`.

The adjusted component and field base are then formed. At field-base offset `0x20`, the word-write sequence is:

1. `0x20`.
2. `0x2F`.
3. The zero-extended byte freshly read from field-base offset `0x04`.
4. `0x20`.

That byte read lies between the second and third writes. Neither the read nor the intermediate writes may be replaced with an equivalent final-state store when access traces matter.

### Fixed base load and repeated publication

**After** the entire offset-`0x20` sequence, the routine reads the 32-bit word at fixed address **`0x087FBBBC`**. This supplies the publication base.

**After that read**, it writes the 32-bit constant `0x20` at fixed address **`0x60`**. The repeated publication region follows.

Each publication group contains, in order:

- A word store at a scaled destination plus `0x54`, containing the quadrupled link.
- A byte store at publication-base offset `0x19`, containing the field base’s low byte.
- A byte store at field-base offset `0x11`, containing the publication base’s low byte.
- A word store at publication-base offset `0x34`.

The first group’s scaled destination and final stored word use eight times the saved root. Subsequent groups use eight times the adjusted component instead.

The region contains literal repeated groups, not a visible conditional loop. The publication base is the saved word from `0x087FBBBC`; the groups do not display fresh reads of that fixed location. This differs from the later treatment of fixed byte `0x67`.

This contract does not assert a numerical total for the repeated groups. It does establish their order and prohibits collapsing them into a single final-state update.

### Post-publication fixed write and saved reads

Immediately after the repeated publication region, the following direct-access order is established:

| Order | Access |
|---|---|
| First | Read a 32-bit word at fixed address `0xA9`; retain it as the **fixed saved word**. |
| Second | Read a 32-bit word at quadrupled-link offset `0x74`; retain it as the **linked saved word**. |
| Third | Write one byte at fixed address `0x3A`. |
| Fourth | Read and save a word at doubled-link offset `0x14`. |
| Fifth | Read and save a word at field-base offset `0x04`. |

The fixed byte write at `0x3A` contains the low eight bits of **eight times the adjusted component plus `0x30`**. Since the adjusted component is four times the saved root minus `0x96`, this is equivalently the low byte of \(32\) times the saved root plus `0x80`, under the stated bit-vector interpretation.

The write is not simply the constant `0x3A`; `0x3A` is its destination address. Its position between the two earlier word reads and two later saved-word reads is significant.

### Fixed byte `0x67`: distinct reloads

The routine next writes the field base’s low byte at doubled-link offset `0x0D`, `0x6C` at field-base offset `0x08`, and the publication base’s low byte at field-base offsets `0x0D` and `0x09`. A word at doubled-link offset `0x54` receives the doubled link.

It then writes the **low byte of the fixed saved word to fixed address `0x67`**.

There are three subsequent displayed reads of `0x67`, not one cached-byte reuse:

| Fresh read | Position and use |
|---|---|
| First | After a word read at doubled-link offset `0x44`; its byte supplies the fixed byte write at `0x21`. |
| Second | After the intervening computed updates described below; its byte supplies a store at field-base offset `0x09`. |
| Third | After further computed updates and a word read at field-base offset `0x54`; its byte supplies another store at field-base offset `0x09`. |

Between the first and second reloads, computed accesses include a byte store at field-base offset `0x10`, word stores at publication-base offset `0x54`, a variable-shift-derived byte store at doubled-link offset `0x01`, a word read at field-base offset `0x40`, and word replacements at publication-base offsets `0x74` and `0x44` and field-base offset `0x10`.

Between the second and third reloads, the routine writes a byte at doubled-link offset `0x09`, writes the fixed saved word at field-base offset `0x44`, and reads the word at field-base offset `0x54`.

Those computed destinations may alias `0x67`. Consequently, the bytes written to `0x21` and to the two field-base offset-`0x09` destinations need not match each other or the byte originally written at `0x67`. Each reload observes storage at its own position in the sequence.

The variable shift uses the low eight bits of the field base as its count. The shifted word is represented as signed; behavior for counts outside 0–31 remains unresolved.

### Final updates and invocation

The word read at field-base offset `0x54` becomes another destination base. The linked saved word’s low byte is written at that base’s offset `0x0D` and later at doubled-link offset `0x11`.

The word saved from doubled-link offset `0x14` is written to doubled-link offset `0x54` and remains the third argument of the final invocation. A fresh word read at field-base offset `0x14` supplies a later byte store. Other updates replace field-base offsets `0x09` and `0x44`.

A word read at doubled-link offset `0x04` supplies a **late base**. The routine writes the 16-bit constant `0x65` at twice that base, then reads its offset `0x64`. That latter word supplies the final invocation’s second argument.

Before the final invocation, the routine also:

- Writes decimal `100` as a word at offset `0x54` of the base loaded from field-base offset `0x54`.
- Reads the late base’s offset `0x74` for the fourth argument.
- Reads doubled-link offset `0x64` for another destination base.
- Performs a byte update at doubled-link offset `0x09` and two dependent word stores.

The final indirect invocation receives `0x72` and the three specific saved or loaded words. No validation or substitution is displayed.

## Side effects

### Memory layout and overlap

The evidence establishes access widths and offsets, not structures.

Byte accesses include offsets `0x01`, `0x05`, `0x08`, `0x09`, `0x0D`, `0x10`, `0x11`, `0x15`, and `0x19`. Word accesses include offsets `0x04`, `0x10`, `0x14`, `0x20`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, and `0x74`. Halfword stores use scaled destinations.

Byte stores retain eight bits; halfword stores retain 16; word stores retain 32. Unsigned byte reads are zero-extended where used as word values.

A byte store can overlap a word access. Numerically distinct derived bases do not establish disjoint storage. Fixed-address storage is not exempt from computed-address aliasing.

No locking, barriers, atomicity, or interrupt protection is visible.

### Ownership, lifetime, and failure

No identifiable allocation or release contract is available. Writing through an address does not establish ownership. Unknown dependencies may modify globals, retain values, allocate, release, or invalidate memory.

There is no displayed rollback, cleanup handler, or structured error result. A fault or nonreturning dependency can prevent subsequent operations after earlier effects have occurred. Recovery semantics belong to the unspecified environment.

## Dependencies

Only **F-dc7a9d5aa757** has a supplied opaque function identity.

All indirect dependencies are **documented_only: unresolved dependency identity**. No additional opaque IDs are supplied, so none are invented.

The unresolved surface includes the linkage-derived initial destination, subsequent calculated destinations, result providers, sources of extra post-call register state, and final indirect destination.

No dependency is assumed to preserve globals or address validity, own or release memory, validate arguments, or return normally.

## Acceptance examples

These are conditional static examples. **No runtime tests have been performed.**

### Unsigned entry extraction

For explicit input `0x12345678` and unsigned entry value `0x80000008`, the initial invocation receives `0x12345678` and `0x10000001`.

For entry value `0xFFFFFFFF`, the early entry-field arguments are `0x7F` and `0x000FFC00`.

### Bounded and fixed-write derivations

If the bounded-component provider has low seven bits `0x7F`, the bounded component is `0x1FC` and the bounded base is `0x3F8`. Both fixed byte writes at `0x01` and `0x15` therefore receive `0xF8`, at their distinct specified positions.

If the saved root is `0x12345678`, the fixed word write at `0x54` receives `0x2468ACF0`. The later fixed byte write at `0x3A` receives `0x80`.

### Publication boundary

An access trace must place the word read at `0x087FBBBC` after the final field-base offset-`0x20` write, before the fixed word write at `0x60`, and before the publication groups.

Reading the publication base earlier can change behavior if preceding computed stores overlap that fixed word.

### Post-publication interleaving

The fixed `0xA9` word read and quadrupled-link offset-`0x74` read precede the byte write at `0x3A`. The doubled-link offset-`0x14` and field-base offset-`0x04` saved reads follow it. Moving the byte write past those saved reads does not preserve this ordering.

### Fresh-byte observation

Suppose `0x67` initially receives `0xAB`. If a later computed store aliases it and changes it to `0xCD` before the second reload, that reload supplies `0xCD`. If another intervening store changes it to `0xEF` before the third reload, the third supplies `0xEF`.

Forwarding the original `0xAB` to every destination would violate the reload behavior.

### Partial execution

If a reached address is inaccessible, no ordinary error return is promised. Earlier calls and stores may already have taken effect. Reaching the end requires making the final invocation with the specified argument provenance.

## Uncertainties

The following remain **documented_only**:

- Target architecture, byte order, alignment rules, and memory-map meaning.
- Completeness and executable fidelity of the supplied representation.
- Dependency identities, calling conventions, signatures, and side effects.
- Meaning of implicit entry and extra post-call state.
- Whether apparent 64-bit results are scalar values or paired registers.
- Signed-overflow and out-of-range variable-shift semantics.
- Accessibility, alias relationships, volatility, and concurrent modification.
- Application-level layouts, ownership, lifetime, and error protocols.
- Whether the final destination returns normally.

These uncertainties do not make the displayed fixed-access locations, value derivations, or interleavings unknown. They also do not justify treating fresh loads as cached values.

## Evidence

Established observations come solely from the supplied static representation: explicit and implicit inputs, ordered indirect invocations, fixed-width transformations, computed and fixed-address accesses, repeated publication groups, saved-word provenance, three distinct reloads of `0x67`, and the final four-argument invocation.

No dependency bodies, target documentation, runtime observations, or implementation access were available. No tools or runtime tests were used. Inferred intent is labeled separately; unresolved semantics remain documented_only.
