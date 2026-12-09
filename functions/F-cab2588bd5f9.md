<!-- Trusted provenance: F-cab2588bd5f9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cab2588bd5f9

## Purpose

F-cab2588bd5f9 invokes an extended sequence of indirect dependencies, performs ordered mixed-width memory accesses, and finishes with another indirect invocation.

The supplied static representation does not establish an application-level purpose. Packed-field processing and linkage manipulation are possible interpretations, not established requirements. Constants resembling character encodings do not establish formatting or textual output.

This contract distinguishes:

- **Established static evidence:** represented calls, arithmetic, memory widths, data dependencies, and ordering.
- **[INFERENCE]:** interpretations not required for acceptance.
- **documented_only:** unresolved behavior that must not be replaced with an assumed implementation.

All requirements are conditional on the supplied representation faithfully describing executable behavior. No runtime tests have been performed.

## Interface

### Explicit inputs and completion

| Item | Width and interpretation | Established behavior |
|---|---|---|
| First input | Signed 32-bit integer | Forwarded unchanged to the first dependency and also supplied shifted left by six positions. |
| Second input | Opaque 32-bit value | Forwarded unchanged to the first dependency. No subsequent explicit use is established. |
| Ordinary result | No declared value | No success code, error code, or meaningful returned value is established. |
| Final invocation | Four visible arguments | Receives `0x72`, a loaded 32-bit value, an earlier saved 32-bit value, and a later loaded 32-bit value. |

Neither explicit input is directly dereferenced by the visible body. A dependency may nevertheless interpret either input as an address, handle, or scalar.

The first invocation receives three visible arguments despite the enclosing function’s two-input interface. Other invocations show zero through four arguments. These displayed arguments do not establish complete calling conventions.

### Implicit inputs

Execution additionally depends on entry control state, embedded target-forming values, primary and secondary dependency outputs, ambient memory, a global 32-bit word, and an unresolved final target.

The first target is derived from entry control state using displacement `0xFFE`. Subsequent targets are formed from embedded address-like values using the same displacement. Their actual identities and executable validity are unresolved.

### Widths, arithmetic, and layout

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and 64-bit result containers.

- Byte stores retain the low eight bits.
- Halfword stores retain the low sixteen bits and affect two bytes, regardless of whether the payload fits in one byte.
- Explicitly unsigned byte loads become zero-extended integer values.
- Some 64-bit containers contribute separate lower and upper 32-bit halves. This does not establish an ordinary 64-bit return ABI.
- Secondary outputs are also consumed without complete dependency interfaces.

For conditional numerical examples, the **32-bit bit-vector interpretation** retains the low 32 bits of additions, multiplications, and left shifts. Signed arithmetic also appears in the representation. Signed overflow, signed right shifts, and oversized shift counts are not assigned portable semantics here.

Displacements describe individual accesses, not a recovered structure. Byte and word fields may overlap. Target byte order and alignment requirements remain documented_only.

### Preconditions and ownership

Normal completion requires all reached targets and memory accesses to be valid. No null, range, alignment, lifetime, or allocation-size checks are visible.

Explicit low-address accesses prevent assuming that a conventional process with inaccessible low memory can execute the function successfully.

No ownership transfer, allocation, retention, or release is established. Dependency-produced values used as addresses must remain usable when accessed, but the representation provides no lifetime enforcement. Unknown dependencies are not assumed to preserve globals or memory.

## Behavior

### Indirect dependency phase

Before the first explicit data-memory store, the function performs a long, ordered sequence of indirect invocations.

The initial invocation forwards the two inputs and the first input shifted left by six. Later argument formation includes:

- Lower 32-bit outputs shifted left by eight while corresponding upper halves are forwarded.
- Masked fields, truncations, unsigned right shifts, and duplicated arguments.
- Explicit zero arguments.
- Values retained across many intervening invocations.

Represented masks include fields of 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits. Several explicitly zeroed quantities are subsequently shifted; under the bit-vector interpretation they remain zero.

Invocation order and saved-output dependencies are significant. A saved value cannot be replaced with a fresh dependency query. Calls without visible arguments are not established to be pure. Repeated argument shapes do not establish identical targets.

No visible status-based branch, retry, rollback, or early success return separates this sequence.

### Values entering the memory phase

The final calls provide or contribute:

- A **packed base**, formed by shifting an earlier 32-bit output left by 25.
- A **shifted base**, formed from another output shifted left by eight.
- A **multiplication-derived base**, formed by multiplying a further signed output by `0x02000000`.
- A **selector**, formed by shifting an output left by eight, retaining the low fifteen bits, then shifting right by six.
- The lower and upper 32-bit halves of the final paired result.

Under the bit-vector interpretation, the selector is a multiple of four in the inclusive range 0–508. The **doubled selector** is therefore a multiple of eight in the range 0–1016. These constraints do not make the corresponding addresses valid.

### Initial mutations and the first low-address read

The opening memory accesses establish the following order:

- A word at upper-result displacement `0x14` receives the packed base.
- The byte at packed-base displacement `9` receives the low byte of the upper result.
- A word at the lower result scaled by 256, displacement `0x54`, receives the multiplication-derived base.
- The same packed-base byte at displacement `9` receives the packed base’s low byte.

Under the bit-vector interpretation, that last payload is zero. Both byte writes remain observable events.

The word at multiplication-derived-base displacement `0x14` is then cleared. A byte is read from that base at displacement `5`. After clearing a word at doubled-selector displacement `0x14`, the loaded byte is zero-extended into a word store at multiplication-derived-base displacement `0x34`.

The cleared multiplication-derived `+0x14` word is subsequently read. Another clear of doubled-selector `+0x14` follows, then two byte stores to doubled-selector displacement `0x15`, each using the low byte of the word just read.

That read is not unconditionally zero: intervening computed writes may overlap the cleared word.

Next, the body reads one byte at absolute address `0x05`. **This read precedes the byte write at absolute address `0x01`, whose payload is the truncated doubled selector.** The saved byte from `0x05` is zero-extended and subsequently used as a base; it is not refreshed after the `0x01` write.

The saved low-address byte’s base-relative `+0x15` byte receives the selector’s low byte. The multiplication-derived `+0x11` byte receives the shifted base’s low byte. A word store using the previously read `+0x14` value as its base, displacement `0x54`, receives the shifted base. The multiplication-derived `+0x11` byte is then overwritten with zero.

Consequently, if the earlier cleared word still reads as zero, that computed word store reaches absolute address `0x54`. This is separate from the later explicitly represented word write at `0x54`.

### Loaded anchors and later early low-address mutations

A word is read at displacement `0x54` from the zero-extended byte saved from `0x05`. Call this saved word the **loaded anchor**. The same location is then overwritten using the earlier read from multiplication-derived `+0x14`.

Subsequent operations use the loaded anchor, its fourfold and eightfold scalings, the doubled selector, and further loaded links. They include repeated self-referential word stores at anchor displacement `0x24`, byte stores at link displacement `9`, and overwrites at link displacement `0x54`.

Two explicit low-address mutations have distinct payloads and positions:

- The word at absolute `0x54` receives the loaded anchor shifted left by one. This follows a word write to doubled-selector `+0x14` carrying the earlier multiplication-source output shifted left by 26, and precedes two writes of the loaded anchor to doubled-selector `+0x14`.
- Later, after two byte writes to doubled-selector `+0x15` carrying the low byte of four times the loaded anchor, the byte at absolute `0x15` receives the truncated doubled selector.

These accesses must not be collapsed into a low-address final-state inventory. Their payloads differ, and computed destinations may overlap them.

### Central offset-based updates

The central region follows values loaded through displacements `0x74`, `0x64`, and `4`, including links selected through zero-extended bytes read at displacement `5`.

Observed updates include:

- Word and byte fields based on the loaded anchor and its fourfold scaling.
- Word updates through displacements `0x44` and `0x54`.
- Byte updates through `9`, `0xD`, and `0x15`.
- Self-valued word writes at displacement `0x14`.
- Repeated byte reads from a previously loaded base at displacement `5`.

Fresh reads cannot be replaced by earlier saved bytes merely because their addresses appear identical. Intervening writes may alias those addresses.

One word store depends on two reads of the same doubled-selector `+0x74` word: one determines the destination base, and another supplies the payload. Both read dependencies are established; their subexpression evaluation order is documented_only.

No list, tree, object ownership model, or safe array-indexing interpretation is established.

### Literal writes and repeated updates

A later loaded link supplies scaled destinations for three writes of `0x3A`: a byte at four times the link, a halfword at eight times the link, and a word at four times the link plus `0x20`.

For the following region, define:

- The **adjusted anchor** as four times the loaded anchor minus `0x96`.
- The **working base** as four times the adjusted anchor.
- The **terminal link base** as twice the later link used for those `0x3A` writes.

At working-base displacement `0x20`, successive word payloads are `0x20`, `0x2F`, a freshly read and zero-extended byte from working-base displacement `4`, and `0x20` again. The byte read occurs after the first two stores.

The function then loads the global word supplying the **global base**. **That global read precedes the word store of `0x20` at absolute `0x60`; the `0x60` store precedes the repeated updates.** If `0x60` overlaps the global word, the repeated region still uses the already loaded base.

Each repeated group contains, in order:

1. A scaled-destination word write carrying four times the later link.
2. A byte write at global-base displacement `0x19`, carrying the working base’s low byte.
3. A byte write at working-base displacement `0x11`, carrying the global base’s low byte.
4. A word write at global-base displacement `0x34`.

The first group’s scaled destination uses eight times the loaded anchor plus `0x54`; its final word payload is eight times the loaded anchor. Subsequent groups use eight times the adjusted anchor for that scaled destination and final payload. The first group does not have a distinct payload for its opening word store.

The explicit repetitions revisit destinations rather than establish distinct-element initialization. Exact repetition multiplicity is documented_only in this contract; individual represented accesses must not be silently reduced to one write.

### Post-repetition low-address ordering

After the repeated updates, the function reads a word at absolute `0xA9`. It next reads a computed word at displacement `0x74` from four times the later link. **Only after that computed read does it write the byte at absolute `0x3A`.**

The `0x3A` payload is the low byte of eight times the adjusted anchor plus `0x30`. This is an arithmetic byte write, not established textual output.

The function then saves a word from terminal-link-base displacement `0x14` and another from working-base displacement `4`. Further mutations write:

- The working base’s low byte to terminal-link-base `+0xD`.
- `0x6C` to working-base `+8`.
- The global base’s low byte to working-base `+0xD` and `+9`.
- The terminal link base itself as a word to terminal-link-base `+0x54`.

The byte at absolute `0x67` then receives the low byte of the saved word read from `0xA9`.

### Three fresh reads at `0x67`

The body does not simply reuse that stored byte three times.

**First read:** after writing `0x67`, it reads a word from terminal-link-base displacement `0x44`. Only then does it freshly read `0x67` and write the resulting byte to absolute `0x21`.

Between this first read and the second, the function performs a byte write to working-base `+0x10`, word writes to global-base `+0x54`, and a byte write to terminal-link-base `+1`. It also reads working-base `+0x40`, copies the saved working-base `+4` word to global-base `+0x74`, writes the newly read word to working-base `+0x10`, and writes the terminal link base to global-base `+0x44`.

**Second read:** it freshly reads `0x67` to supply a byte store to working-base displacement `9`.

Thereafter, a byte store to terminal-link-base `+9` and a word store to working-base `+0x44` occur. The latter carries the saved full word from `0xA9`. A word is then read from working-base `+0x54`.

**Third read:** it again freshly reads `0x67` to supply another byte store to working-base displacement `9`.

Thus the `0x21` byte and the two computed `+9` bytes need not equal one another or the byte originally written to `0x67`. Intervening computed stores may overlap `0x67`; memory-backed devices or external mutation may also affect read results. The intervening word read before the first fresh byte read is itself part of the required access order.

### Remaining mutations and final invocation

The terminal-link-base `+1` byte mentioned above uses a signed right shift of the loaded `+0x44` word. Its count is the working base’s low byte and can exceed 31. No portable result is established for an oversized count.

After the third `0x67` read, further effects include:

- Writing the low byte of the earlier computed `+0x74` word into fields of newly loaded and terminal-link bases.
- Writing the saved terminal-link-base `+0x14` word to terminal-link-base `+0x54`. This is not a restoration of a word originally saved from `+0x54`.
- Reading working-base `+0x14`, followed by additional byte and word updates.
- Loading a word from terminal-link-base `+4` and storing halfword `0x65` at twice that loaded value.
- Reading words at loaded-base `+0x64` and `+0x74`.
- Writing word `100` at another loaded-base `+0x54`.
- Writing a later loaded word at twice the value read through `+0x64`.

The final unresolved dependency receives `0x72`, the value obtained through that `+0x64` read, the saved terminal-link-base `+0x14` word, and the later `+0x74` word. If this invocation returns normally, the represented body returns without a declared value.

## Side effects

Explicit absolute-address accesses include:

| Address | Established access |
|---|---|
| `0x01` | Byte write of truncated doubled selector |
| `0x05` | Byte read, saved for subsequent address formation |
| `0x15` | Byte write of truncated doubled selector |
| `0x21` | Byte write supplied by the first fresh `0x67` read |
| `0x3A` | Arithmetic byte write after the `0xA9` and intervening computed word reads |
| `0x54` | Word write of the loaded anchor shifted left by one |
| `0x60` | Word write of `0x20`, after the global-base read |
| `0x67` | Byte write from the `0xA9` word, followed by three distinct byte reads |
| `0xA9` | Word read retained for later byte and word payloads |

Computed accesses may reach these same addresses or overlap their byte ranges.

Dependencies may have additional memory, allocation, release, I/O, or control-flow effects. Their implementations are unavailable. No rollback, transaction boundary, atomicity, thread-safety guarantee, or reentrancy guarantee is established. A fault or non-returning dependency can leave earlier effects observable.

## Dependencies

The following opaque IDs are document-local references, not recovered identities:

| ID | Reference |
|---|---|
| F-opaque-001 | Entry-control-state-derived first indirect target |
| F-opaque-002 | Collective reference for subsequent indirect targets |
| F-opaque-003 | Final unresolved indirect target |

F-opaque-002 does not imply that its invocation sites share one implementation.

Complete calling conventions, secondary-output meanings, global preservation, ownership, failure behavior, and return behavior are documented_only. No dependency is established to allocate, release, format, log, or recurse.

## Acceptance examples

These are conditional static examples, not executed tests.

### Input forwarding and truncation

With first input `3` and second input `0x89ABCDEF`, F-opaque-001 receives visible arguments `3`, `0x89ABCDEF`, and `192`.

A byte store supplied with `0xABCD1234` writes `0x34`. A halfword store of `0x65` still affects two bytes according to target byte order.

### Early low-address sequence

Suppose the selector is `0x104` under the bit-vector interpretation. Its doubled value is `0x208`; the explicit writes at `0x01` and later `0x15` each receive `0x08`.

The `0x05` read must occur before the `0x01` write. A consumer must not refresh that saved byte merely because the later write overlaps some surrounding storage.

If the loaded anchor is `0x12345678`, the explicit word write at `0x54` receives `0x2468ACF0`.

### Saved global base

If writing `0x20` at `0x60` changes storage overlapping the global base source, the repeated region nevertheless uses the base loaded before that write. Reloading the global after `0x60` would change the represented behavior.

### Fresh `0x67` observations

If the saved `0xA9` word ends in `0xAA`, the initial `0x67` write supplies `0xAA`. With ordinary memory and no overlapping or external changes, all three later reads also obtain `0xAA`.

Alternatively, if a permitted intervening computed store changes `0x67` to `0xBB` before the second read, the second read supplies `0xBB` to working-base `+9`. The first read’s value is not a substitute. Another intervening change may independently affect the third read.

### Partial progress and completion

If a cleared word remains zero until reused as a base, its computed `+0x54` store targets absolute `0x54`; no guard or skip is established.

If a later access faults, earlier completed effects may remain. If F-opaque-003 returns, the enclosing function reaches its no-value return; otherwise normal completion is not established.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended valid-input domain.
- Actual target identities and complete dependency interfaces.
- Whether paired results represent scalar returns or multiple ABI outputs.
- Byte order, memory mapping, alignment, and device-memory semantics.
- Signed overflow, signed right-shift details, and oversized-shift behavior.
- Exact repeated-store multiplicity.
- Aliasing, external mutation, and address lifetimes.
- Whether the final target returns.
- Whether unusual low-address and scaled-address operations faithfully describe execution.

**[INFERENCE]** Repeated masks may indicate packed-field processing, and offset-based updates may indicate linkage manipulation. Neither interpretation establishes an object model or stronger invariants.

## Evidence

This contract derives from the supplied static body, not from comments, prior prose, or reviewer assertions as independent authority.

The body directly supports the low-address payloads and order, the global read before `0x60`, the `0xA9` read followed by a computed word read before `0x3A`, and three separate reads of `0x67` separated by the specified accesses.

No dependency bodies, executable observations, runtime environment, or independent behavioral measurements were available. No runtime tests have been performed.
