<!-- Trusted provenance: F-3d7dbe5ac868; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3d7dbe5ac868

## Purpose

F-3d7dbe5ac868 executes an ordered sequence of unresolved indirect invocations, derives values from their results, and performs mixed-width memory updates before a final four-argument indirect transfer.

The supplied representation establishes no domain-level purpose. It does not establish parsing, formatting, allocation, serialization, object construction, or list manipulation. Recurring offsets and character-like constants are observable details, not proof of those interpretations.

This contract distinguishes:

- **Established static evidence:** represented operations, widths, value dependencies, and ordering.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** behavior not established sufficiently to impose a requirement.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use after entry is represented. |
| Second argument | 32 bits | No explicit use after entry is represented. |
| Third argument | Unsigned 32 bits | Supplies arguments to early indirect invocations through logical right shifts and a subsequent left shift. |

The third argument contributes:

- Its original value logically shifted right by two.
- Its original value logically shifted right by three.
- That second reduced value shifted left by ten, retained at 32-bit width.

The first two arguments have no established explicit dataflow, but this does not prove machine-level irrelevance. The interfaces of the initial indirect invocations are incomplete; entry register state may remain material.

No input validation, range rejection, or null-address rejection is represented.

### Implicit inputs

Behavior also depends on:

- Entry control state used to derive the initial indirect destination.
- Further destinations formed through address-relative calculations.
- Single-word results, paired 64-bit results, and additional register outputs of unresolved invocations.
- Global and dynamically addressed memory contents at each actual read.
- The destination and behavior of the final indirect transfer.

Consequently, the three explicit arguments do not determine the complete observable behavior.

### Outputs and completion

The represented interface declares no return value. Outputs are dependency invocations and memory effects.

The final transfer receives four 32-bit arguments:

1. `0x72`.
2. A late word loaded through a dynamically reached base at offset `0x64`.
3. A previously captured word from another base at offset `0x14`.
4. A late word loaded at offset `0x74` from the same base used for the second argument.

A return is represented after the transfer. Whether the destination returns, terminates, or redirects execution is **documented_only**. No success status, error code, or final register contents are guaranteed.

### Preconditions

For execution to reach the represented completion, every executed indirect destination must support invocation, and every executed memory access must be supported at its represented width.

This includes low absolute addresses and addresses derived from shifted, multiplied, truncated, or loaded values. The evidence does not establish that these addresses identify allocated objects. Alignment, mapping, and access permissions are environmental prerequisites rather than checks performed here.

No allocation, ownership transfer, retention, or release obligation is established.

## Behavior

### 1. Dependency-driven phase

A long straight-line sequence of indirect invocations precedes the first explicit data-memory store. No local loop or conditional branch is represented.

Invocation order is material. Results may be consumed immediately, retained across other invocations, duplicated into several argument positions, or split into low and high words. Additional register outputs also become later arguments.

Early in this sequence:

- A returned word shifted left by fifteen is supplied alongside the third input shifted right by two.
- A paired result contributes its low word shifted left by eight and its unshifted high word alongside the third input shifted right by three.
- The latter input reduction is subsequently supplied after a left shift by ten.

Later invocations use masked results, shifted results, explicit zero arguments, and repeated copies of captured values. Reusing a captured result does not imply invoking its producer again.

An invocation with no explicit arguments does not necessarily have no machine-level inputs. An unused result or all-zero explicit arguments do not establish that a call is removable: its memory effects, register outputs, faults, and control behavior remain unknown.

### 2. Widths and arithmetic

The representation predominantly uses 32-bit scalar quantities and 64-bit paired results.

For established unsigned 32-bit operations:

- Right shifts are logical.
- Masks select the stated low-order bits.
- Results retained at 32-bit width discard bits above bit 31.
- Byte stores retain eight bits.
- Unsigned byte reads widened to words produce values from zero through 255.

For a 64-bit paired result, right shifts by 32, 34, 36, and 44 extract, respectively, the high word and that word logically shifted right by two, four, and twelve. These operations do not extract shifted portions of the low word.

Some calculations pass through signed-looking intermediates. Exact overflow, signed-shift, and address-wrap semantics are **documented_only** where the representation does not independently establish machine behavior. Mathematical formulas below describe the represented relationships; they do not introduce wider intermediates.

Under a 32-bit bit-vector interpretation, a value already shifted left by thirty becomes zero after another left shift by seven. It must not retain bits through an invented wider intermediate.

A late unsigned address reduction is tightly bounded: a word is shifted left by eight, masked to fifteen bits, shifted right by six, and doubled. The result is a multiple of eight from zero through 1,016.

### 3. Initial memory updates

The following labels describe captured values, not recovered object types:

| Label | Meaning |
|---|---|
| Packed base | A late invocation result multiplied by `0x02000000`. |
| Small base | The bounded doubled reduction described above. |
| Shifted base | A retained result word shifted left by eight. |
| Carrier base | A retained result word shifted left by twenty-five. |
| Final pair | The last represented 64-bit invocation result before explicit stores. |

The initial store sequence publishes carrier base to the word at final pair’s high word plus `0x14`, writes the high word’s low byte at carrier base plus nine, and writes packed base at final pair’s low word multiplied by 256 plus `0x54`. Carrier base plus nine then receives carrier base’s low byte.

The next region preserves an important read/write order:

- Packed base plus `0x14` receives a zero word.
- The byte at packed base plus five is captured.
- Small base plus `0x14` receives a zero word.
- The captured byte is zero-extended into the word at packed base plus `0x34`.
- The word at packed base plus `0x14` is captured.
- Small base plus `0x14` receives another zero word.
- Small base plus `0x15` receives two byte stores from that captured word.

The captured word cannot automatically be replaced by zero. Intervening accesses may overlap its storage.

A byte read from absolute address five supplies a zero-extended address base. A subsequent byte store to absolute address one receives small base’s low byte.

### 4. Cross-linked memory updates

The next region combines captured values with reads at offsets four, five, `0x14`, `0x54`, `0x64`, and `0x74`.

The word at offset `0x54` from the base obtained through absolute address five is captured before being overwritten. Call this captured word the **predecessor value**. Its multiples drive later addresses and stores.

Other established relationships include:

- A word read at packed base plus `0x74` becomes a destination base.
- Small base plus `0x74` is read twice within a later update. The representation does not justify replacing both accesses with one read.
- The predecessor value is stored to its own offset `0x24` twice, with intervening stores.
- Absolute address `0x54` receives the predecessor value shifted left by one.
- Absolute address `0x15` receives small base’s low byte.
- Repeated byte writes at offset `0x15` overlap four-byte fields beginning at offset `0x14`.
- Further address chains use a byte at offset five to select a word at offset `0x74`.

Several updates write an address-derived value into its own offset `0x14`, or repeatedly update offsets `0x44` and `0x54`. These effects do not establish a container layout or ownership relation.

For the remaining phases, define these contract-level labels:

- **Scaled predecessor:** four times the predecessor value.
- **Adjusted predecessor:** scaled predecessor minus `0x96`.
- **Adjusted base:** four times adjusted predecessor.
- **Selected word:** a later word reached through a byte-selected offset-`0x74` read.
- **Selected base:** four times selected word.
- **Doubled base:** twice selected word.

These labels preserve captured values across intervening writes. They do not imply disjoint storage.

### 5. Constants and repeated publication

Before publication, `0x3A` is stored at three widths:

- A byte at four times selected word.
- A halfword at eight times selected word.
- A word at four times selected word plus `0x20`.

Adjusted base plus `0x20` then receives, in order:

1. Word `0x20`.
2. Word `0x2F`.
3. A word containing the freshly read, zero-extended byte from adjusted base plus four.
4. Word `0x20`.

The byte read occurs after the first two stores and before the third.

**After the fourth store, a global word is loaded to supply the publication destination base. Only after that global load does absolute address `0x60` receive word `0x20`.** Reversing these accesses is unsupported: neither disjointness nor absence of read side effects is established.

The initial publication group has four ordered effects:

- A word at eight times predecessor value plus `0x54` receives selected base.
- A byte at publication destination plus `0x19` receives adjusted base’s low byte.
- A byte at adjusted base plus `0x11` receives publication destination’s low byte.
- A word at publication destination plus `0x34` receives eight times predecessor value.

Following explicit repetitions use eight times adjusted predecessor in place of eight times predecessor value for the first destination and fourth stored value. The other sources remain captured values.

This is an explicitly repeated store sequence, not evidence of a data-dependent loop. Stores must not be coalesced merely because consecutive groups use equal values. The exact repetition count is **documented_only** in this contract; that limitation does not make multiplicity unobservable or permit an arbitrary substitute count.

### 6. Final memory phase

#### Opening captures and the intervening low-address store

After publication, the opening access order is:

- Capture a word from absolute address `0xA9`.
- Capture a word from selected base plus `0x74`.
- Write a computed byte to absolute address `0x3A`.
- Capture the word at doubled base plus `0x14`.
- Capture the word at adjusted base plus four.

The `0x3A` byte is the low eight bits of eight times adjusted predecessor plus `0x30`, under the represented narrow arithmetic.

The `0x3A` write precedes both subsequent captures. It may overlap either read, so grouping all dynamic reads before that write changes the contract.

#### Initial final-phase stores

Doubled base plus `0x0D` receives adjusted base’s captured low byte. Adjusted base then receives byte `0x6C` at offset eight and publication destination’s captured low byte at offsets `0x0D` and nine. Doubled base plus `0x54` receives doubled base itself.

Absolute address `0x67` next receives the low byte of the word captured from `0xA9`.

A word is then read from doubled base plus `0x44`. After that read, a fresh byte read from `0x67` supplies the byte copied to absolute address `0x21`. The dynamic word read may have access side effects; the copy is not specified as direct reuse of the original `0xA9` capture.

The word from doubled base plus `0x44` subsequently supplies a byte at adjusted base plus `0x10`, a word at publication destination plus `0x54`, and a right-shift-derived byte at doubled base plus one. The shift count is adjusted base’s low byte. Large-count and signed-right-shift semantics remain **documented_only**.

Publication destination plus `0x54` is then overwritten with adjusted base.

#### Fresh reads of `0x67` and intervening updates

A word freshly read from adjusted base plus `0x40` is captured before publication destination plus `0x74` receives the earlier adjusted-base-plus-four capture. The fresh word is then written to adjusted base plus `0x10`, and publication destination plus `0x44` receives doubled base.

At this point, a fresh read of byte `0x67` supplies a store to adjusted base plus nine.

After that store:

- Doubled base plus nine receives adjusted base’s captured low byte.
- Adjusted base plus `0x44` receives the word captured from `0xA9`.
- A word is freshly captured from adjusted base plus `0x54`.
- Another fresh read of byte `0x67` supplies another store to adjusted base plus nine.

These two global-fed stores must not be specified as reusing the byte originally written to `0x67`. Intervening dynamic stores can overlap `0x67`.

The supplied representation shows **two** such global-fed stores to adjusted base plus nine, not three. A later third store to that destination instead receives the low byte of the word captured from adjusted base plus `0x54`. This distinction is established by the supplied dataflow and remains material even if all three stored bytes happen to match.

#### Remaining updates and transfer

The low byte of the earlier selected-base-plus-`0x74` capture supplies stores at offsets `0x0D` and `0x11` through dynamically selected bases. The saved doubled-base-plus-`0x14` word is restored to doubled base plus `0x54`.

A fresh word from adjusted base plus `0x14` is captured before further updates. Adjusted base plus nine and plus `0x44` then receive, respectively, the low byte and full word captured earlier from adjusted base plus `0x54`.

The final address chain starts with a word read from doubled base plus four. Twice that loaded word receives halfword `0x65`. Reads at offsets `0x64` and `0x74` from the loaded word supply late values.

Further stores include:

- A byte from the adjusted-base-plus-`0x14` capture at offset `0x11` through the earlier adjusted-base-plus-`0x54` value.
- Word 100 at that same base plus `0x54`.
- A byte at doubled base plus nine.
- A word through a base freshly loaded from doubled base plus `0x64`.
- A final word through twice the late offset-`0x64` value.

The four-argument indirect transfer follows. No local cleanup, rollback, or post-transfer repair is represented.

## Side effects

### Layout, widths, and aliasing

The representation establishes access widths and displacements, not structure definitions.

| Width | Established uses |
|---|---|
| 8 bits | Narrow fragments, constants, low-address bytes, and stores at offsets including one, eight, nine, `0x0D`, `0x11`, `0x15`, and `0x19`. |
| 16 bits | Constant stores `0x3A` and `0x65`. |
| 32 bits | Captured fields, address-like values, globals, self-valued stores, and constants. |

Decimal 100 and hexadecimal `0x64` designate the same displacement.

Distinct labels do not establish distinct memory regions. Absolute globals can overlap dynamically addressed accesses. Offset `0x15` lies within the four-byte region beginning at offset `0x14`; endianness is not established, so its numeric contribution to that word is unspecified.

Repeated reads, intermediate stores, and access widths remain part of the supported observable sequence. Optimization requires additional environmental evidence, not assumed ordinary-memory behavior.

### Ownership and failures

No explicit allocation or release operation is identified. Unknown dependencies may nevertheless allocate, release, retain references, modify globals, fault, or terminate.

There is no represented local error reporting or rollback. Failure after completed effects does not establish that those effects are undone. Fault delivery, exception propagation, and recovery are **documented_only**.

Thread safety, reentrancy, interrupt safety, and atomicity are not established.

## Dependencies

The supplied identity map identifies only F-3d7dbe5ac868. No opaque function IDs are supplied for the indirect dependencies.

Accordingly, this contract assigns no invented dependency identities or API names. Dependency identities, complete signatures, memory contracts, global preservation, ownership effects, and failure behavior remain **documented_only**.

The initial destination depends on entry control state. Further destinations are formed through address-relative calculations. The final destination is unresolved.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Unsigned input reduction

For third input seven, the two early right-shift reductions yield one and zero. For input eight, they yield two and one. These examples do not determine complete behavior because dependency results and memory remain implicit inputs.

### Paired-result extraction

For represented paired result `0x123456789ABCDEF0`, a logical right shift by 36 yields `0x01234567`. Extraction from the low word is not equivalent.

### Byte widening

If packed base plus five yields byte `0xFE`, the subsequent word store at packed base plus `0x34` receives 254, not a sign-extended negative value.

### Publication ordering

If memory accesses are individually observable, the final adjusted-base-plus-`0x20` store precedes the publication global read, which precedes the word store to `0x60`. A trace with the global read after the `0x60` store violates the represented order.

### Opening final-phase alias

If either upcoming word capture overlaps absolute address `0x3A`, and the byte store changes that storage, the capture observes memory after that store. An earlier prefetched word is not an acceptable substitute.

### Changing `0x67`

If intervening dynamic stores change byte `0x67` between its copy to `0x21` and the two later global-fed stores to adjusted base plus nine, each later store uses its own fresh read. Equal bytes are not required.

The subsequent store to adjusted base plus nine uses the captured dynamic word’s low byte, not a third fresh `0x67` read.

### Intermediate constants and interruption

When every access is observable, adjusted base plus `0x20` exposes `0x20`, then `0x2F`, then the widened byte, then `0x20`. Final-state equality alone is insufficient.

If execution fails after earlier stores complete, no rollback is established; the failure mechanism remains unspecified.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and intended caller.
- Complete calling convention and implicit register inputs and outputs.
- Dependency identities, contracts, global preservation, and ownership effects.
- Signed-looking overflow, address wrapping, and large-count shifts.
- Endianness, alignment, mapping, and device-memory semantics.
- Address validity and lifetime.
- Exact publication repetition count as an acceptance requirement.
- Final destination and reachability of normal return.

The feedback’s claim of three separate `0x67`-fed stores to adjusted base plus nine is not supported by the supplied representation. It shows two fresh global-fed stores there, plus a later store from a captured dynamic word. Whether another authoritative representation contains an additional global read is **documented_only**.

**Inferred intent:** recurring offsets may reflect structured state manipulation, and constants may carry textual or encoded meaning. Neither interpretation is an acceptance requirement.

## Evidence

This contract uses the supplied static representation of F-3d7dbe5ac868. Prior prose and feedback are not independent proof.

Established evidence includes the represented input widths, ordered indirect invocations, paired-result extraction, mixed-width accesses, low-address accesses, intervening reads and writes, and final four-argument transfer.

The publication-global ordering, the intervening `0x3A` store, and the separate `0x67` reads are supported by their represented positions and value dependencies. The later dynamic-word-fed byte store is distinguished from those global reads.

No dependency bodies, authoritative layouts, execution traces, or runtime results were supplied. No runtime tests have been performed.
