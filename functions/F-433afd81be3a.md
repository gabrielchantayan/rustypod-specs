<!-- Trusted provenance: F-433afd81be3a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-433afd81be3a

## Purpose

F-433afd81be3a accepts one 32-bit value, forwards it unchanged to an indirect dependency, performs an extensive ordered sequence of further indirect invocations, modifies fixed-address and computed-address storage, and reaches a final unresolved invocation.

The established contract concerns interactions, arithmetic relationships, and memory accesses. No application-level purpose is established. In particular, constants resembling characters do not establish parsing, formatting, string construction, or output-stream behavior.

Evidence levels used throughout:

- **Established static evidence:** relationships directly supported by the supplied representation.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** details not established sufficiently to impose a behavioral requirement.

No runtime tests have been performed.

## Interface

### Explicit input and output

| Property | Contract |
|---|---|
| Input | One uninterpreted 32-bit bit pattern. |
| Initial forwarding | The first indirect invocation receives that pattern unchanged. |
| Validation | No explicit input validation or rejection is shown. |
| Direct input dereference | None is established. |
| Declared result | No explicit return value. |
| Observable outputs | Dependency interactions, memory accesses, fixed-address state changes, and the final invocation. |
| Completion | A return follows the final invocation in the representation; actual returnability is unresolved. |

The input has no established pointer, handle, signed-number, or ownership interpretation. Zero receives no special visible treatment. Its only separately established direct use is initial forwarding; subsequent behavior may depend on it through dependency results or side effects.

### Ambient inputs

Execution also depends on:

- An incoming continuation-related machine value used to form the initial invocation target.
- Results of subsequent indirect invocations.
- Secondary machine-result channels without supplied formal contracts.
- Fixed-address storage, including storage at numerical address `0x05`.
- Other global storage and memory reached through computed addresses.

Some results are represented as 64-bit aggregates whose low and high 32-bit portions are consumed separately. That representation does not establish a portable language-level return convention.

### Preconditions

For uninterrupted execution, every reached invocation target must be executable under the actual calling convention, and every reached memory access must be permitted at its effective address and width.

No visible null, bounds, capacity, lifetime, or alignment checks establish those conditions. Object extents and non-aliasing relationships are unknown. Low numerical addresses are explicitly accessed; conventional process-memory restrictions cannot be assumed compatible with completing the function.

## Behavior

### Invocation phase

The function begins with unchanged input forwarding, followed by a long straight-line sequence of indirect invocations. Later targets are formed using retained execution-location values and a common displacement. No explicit input-dependent branch or loop is shown within the function.

The invocation sequence includes:

- Single-word results shifted before forwarding.
- Independently transformed low and high portions of aggregate results.
- Repeated argument values in different positions.
- Explicit zeros.
- Retained earlier results.
- Values obtained through secondary machine-result channels.
- Invocations displaying no explicit arguments.

A displayed empty argument list does not prove absence of ambient inputs. Equal displayed arguments do not make separate invocations interchangeable. Dependencies may change globals, referenced memory, ownership, or external state, and may fail to return.

A complete per-invocation argument and multiplicity ledger is **documented_only** in this contract. The established sequence must not be reduced to one representative invocation or treated as side-effect-free.

### Widths and arithmetic

Working values are predominantly 32 bits. Direct memory accesses additionally use 8-bit and 16-bit widths. Aggregate extraction operates on represented 64-bit quantities.

Established relationships include low-eight-bit narrowing, zero-extension of unsigned bytes, logical right shifts of unsigned quantities, and separate extraction of aggregate bits 32 through 63. Mask placement matters, as does intermediate 32-bit truncation.

For example:

- Retaining 24 bits before shifting left six positions gives a maximum of `0x3FFFFFC0`.
- Unsigned aggregate extraction after a 36-position right shift corresponds to the high word shifted right four positions.
- Extraction after a 44-position right shift corresponds to the high word shifted right twelve positions.

Near the direct-memory transition, one address-bearing quantity is multiplied by \(2^{25}\). Another component is obtained by shifting a word left eight positions, retaining the low 15 bits, and shifting the retained unsigned result right six positions. Under the stated 32-bit interpretation, this **bounded component** is a multiple of four between 0 and 508. Its **doubled component** is a multiple of eight between 0 and 1016.

These descriptive names identify value relationships, not object types.

Signed overflow, signed left-shift behavior, address overflow, and the late signed variable-count right shift remain **documented_only**. Conditional truncation examples do not establish a complete execution model.

### Entry into direct-memory mutation

All explicitly shown direct-memory mutations follow the invocation phase and precede the final unresolved invocation.

The opening effects connect the last aggregate result with retained scaled quantities. A 32-bit write relative to the aggregate’s high portion precedes a byte update at offset `0x09` of an earlier retained base. A further word write uses the aggregate’s scaled low portion. The earlier byte destination is then overwritten with another retained payload.

A scaled base’s word at offset `0x14` is cleared before its byte at offset `0x05` is read. A word at offset `0x14` of the doubled component is cleared before the loaded unsigned byte is promoted into a word at offset `0x34` of the scaled base. The earlier cleared word is subsequently read, followed by another clear at the doubled-component destination and two equal byte writes at offset `0x15` of the doubled component.

The later read remains part of the access contract. Replacing it with a presumed zero would require assumptions about memory behavior, aliasing, and interference not established here.

### Early fixed-address state and captured base

Immediately after those two equal computed byte writes, the function reads fixed storage at numerical address `0x05`. The obtained value, converted to a 32-bit unsigned quantity, is retained as an address base.

The declaration of that fixed symbol is not supplied. Consequently, its underlying read width and any extension preceding the 32-bit conversion are **documented_only**. Its role as an explicit fixed-address input is established; it is not merely an unspecified dependency effect.

The ordering is significant: **the read at fixed address `0x05` precedes an 8-bit write to fixed address `0x01`, which precedes the computed byte write through the captured base.** The write at `0x01` receives the low eight bits of the doubled component. The following computed write, at offset `0x15` of the captured base, receives the low eight bits of the bounded component—not its doubled form.

These accesses use different payload relationships even when their low bytes happen to agree. The captured base is not reloaded after the write to `0x01`. If that write affects the storage underlying the fixed input through an environmental alias, it does not retroactively change the retained base.

The captured base is reused later for a word load at offset `0x54`, followed by replacement of that word with an earlier retained value. Between the initial computed byte store and this word load, other computed effects occur, including byte writes at offset `0x11` of the scaled base and a word write relative to the previously loaded cleared word. Thus the word load observes memory at that later point, not an entry-time snapshot.

A separate fixed-address output occurs farther into the linked-memory region: **fixed byte storage at `0x15` receives the low eight bits of the doubled component.** This is not the earlier computed destination at offset `0x15` of the captured base or of the doubled component.

Before that fixed write, the function has already written a scaled word to fixed address `0x54`, performed further word writes at offset `0x14` of the doubled component, and issued two equal computed byte writes at offset `0x15` of the doubled component carrying the low byte of four times a retained loaded word. The fixed write to `0x15` precedes subsequent computed word writes at offsets `0x54` and `0x34` in the following region.

These ordering requirements remain relevant if fixed and computed destinations alias. Neither fixed byte output has an unconditional final-value guarantee after all later writes and the final dependency.

### Linked-memory effects

The next region follows address-bearing words through computed locations. Some words are retained before their source locations are replaced; other locations are read again later.

Established effects include:

- Self-relative storage of loaded address-bearing values.
- Scaling a retained loaded word by two, four, and eight.
- Repeated equal byte and word writes.
- Unsigned-byte-indexed selection of further word locations.
- Word-to-byte narrowing.
- Later reloads from locations accessed earlier.

Offsets `0x04`, `0x14`, `0x24`, `0x34`, `0x44`, `0x54`, `0x64`, and `0x74` participate. They do not establish one shared structure layout.

A word loaded from the previously cleared location is used as an address base for a word write at offset `0x54`. If ordinary, non-interfered memory preserves the clear, that produces a 32-bit write at numerical address `0x54`. Fixed storage at `0x54` subsequently receives a separate scaled word. Neither access may be discarded as an apparent null-pointer error.

### Constant-bearing effects

Numerical value `0x3A` is written at 8-bit, 16-bit, and 32-bit widths to destinations related by scaling and an offset. These are not established as a contiguous character buffer.

Another computed word destination receives the ordered values `0x20`, `0x2F`, a zero-extended byte read from offset `0x04` of its associated base, and `0x20` again. The byte read follows the first two writes, so an alias may affect its value.

A global word is then captured as a base. After that capture, fixed word storage at `0x60` receives `0x20`, before the repeated-write region begins. The capture is therefore earlier than this fixed write, not a reload performed separately for every repetition.

### Repeated cross-location writes

Let the **original quantity** mean the retained loaded word used for this region’s scaling relationships. The **adjusted quantity** is four times that original quantity minus decimal 150. A separate byte-bearing base is four times the adjusted quantity, subject to the unresolved arithmetic model.

Each represented group preserves four ordered effects:

- A scaled destination at offset `0x54` receives a retained word payload.
- Offset `0x19` of the captured global-derived base receives the retained low byte of the byte-bearing base.
- Offset `0x11` of the byte-bearing base receives the retained low byte of the captured global-derived base.
- Offset `0x34` of the captured global-derived base receives a scaled word.

The first group uses eight times the original quantity for its scaled destination and final payload. Subsequent groups use eight times the adjusted quantity. This transition is not subtraction of 150 from the original quantity followed by multiplication by eight.

The repetition is finite and explicitly represented. Its certified numerical multiplicity remains **documented_only** here. This does not authorize collapsing its distinct observable writes into one group.

The retained base and byte payloads are not visibly reloaded per repetition. Aliasing may change the underlying global storage without changing those captures.

### Final mutations and invocation

The final region captures words before overwriting related storage and also performs later reloads.

A 32-bit read from fixed address `0xA9` supplies a retained word. Its low byte is subsequently written to fixed byte storage at `0x67`; that storage supplies a copy to fixed address `0x21`. Later computed byte writes obtain payloads from `0x67` again. Intervening aliasing writes may change those later reads.

Other established final effects include:

- A fixed byte write at `0x3A` containing the low eight bits of eight times the adjusted quantity plus `0x30`.
- An 8-bit write of `0x6C`.
- Narrowing loaded words into bytes.
- A byte payload derived from a signed right shift whose count is the low eight bits of a computed base.
- A word write at offset `0x10`, overlapping storage previously accessed at byte width.
- Later reuse of captured words.
- A 16-bit write of `0x65` at a doubled computed address.
- A word write of decimal 100 at offset `0x54`.
- A final word write at another doubled computed address.

Shift counts outside the native word range are not visibly rejected. Their semantics are unresolved.

The final invocation follows these effects:

| Argument position | Established relationship |
|---|---|
| First | `0x72`. |
| Second | A late word load from offset `0x64` of a linked base. |
| Third | A word captured earlier from offset `0x14` of another derived base. |
| Fourth | A later word load from offset `0x74` of the linked base. |

The third argument is the retained capture, not a fresh load. The second argument also supplies the base for the final doubled-address word write. The fourth argument is retained across intervening effects after its load.

No explicit status inspection, rollback, or cleanup follows the final invocation.

## Side effects

### Storage and overlap

The representation establishes access widths and offsets, not declared object layouts.

| Storage | Established effects |
|---|---|
| Fixed `0x05` | Read supplying a captured 32-bit address-bearing value; underlying read width unresolved. |
| Fixed `0x01` | Byte write of the low part of the doubled bounded component, after the fixed input read and before the captured-base byte store. |
| Fixed `0x15` | Later byte write of the same doubled-component low part. |
| Fixed `0x54` and `0x60` | Word writes in the direct-memory region. |
| Fixed `0xA9` | Word read. |
| Fixed `0x3A`, `0x67`, `0x21` | Late byte effects described above. |
| Computed storage | Byte, halfword, and word accesses through scaled, loaded, and retained bases. |

A word access at offset `0x10` covers bytes `0x10` through `0x13`. Byte representation depends on endianness. The word read at `0xA9` prevents assuming natural alignment.

Fixed-address storage, computed destinations, and other globals are not established as disjoint. An unconditional final-memory map is therefore unsupported.

### Ownership and failures

No direct allocation, release, reference-count operation, or ownership-transfer contract is established. Dependencies may allocate, release, retain, or invalidate memory. Address-like results do not establish ownership or lifetime.

No explicit error result, retry policy, exception translation, synchronization, or transactional recovery is shown. A fault or nonreturning dependency may prevent later effects; earlier effects have no visible rollback guarantee.

Atomicity, thread safety, reentrancy, and hardware memory-order guarantees are **documented_only**. Described ordering is the visible static access order.

## Dependencies

The supplied opaque-ID map resolves only F-433afd81be3a itself. It supplies no dependency IDs. No additional identity is invented.

Unresolved boundaries comprise the initial continuation-derived invocation, the extensive subsequent indirect sequence, and the final invocation.

Their identities, complete signatures, calling conventions, global preservation, ownership effects, errors, and termination remain **documented_only**. None is assumed to preserve globals or retain the validity of referenced storage.

## Acceptance examples

These are conditional static acceptance examples, not executed tests.

### Initial forwarding

Input `0x89ABCDEF` reaches the initial dependency with exactly that 32-bit pattern. Input zero follows the same rule. Neither example establishes successful completion.

### Aggregate transformation

For low aggregate portion `0x12345678` and high portion `0x00000003`, a site requiring low-left-eight, unchanged high, and high-left-six supplies `0x34567800`, `0x00000003`, and `0x000000C0`, conditional on 32-bit truncation.

Retaining 24 bits of `0xFF123456` before a six-position left shift yields `0x048D1580`.

### Bounded component and early fixed outputs

If the word entering the bounded transformation has low seven bits all set, the bounded component is 508 and its doubled component is 1016.

Assuming all accesses complete, the early fixed write to `0x01` carries `0xF8`, while the following computed byte write at captured-base offset `0x15` carries `0xFC`. The later fixed write to `0x15` carries `0xF8`.

Using `0xFC` for both fixed outputs would confuse the bounded and doubled quantities.

### Fixed-input timing and aliasing

If the read at fixed `0x05` yields address-bearing value `0x2000`, the subsequent captured-base byte destination is `0x2015`. The write to fixed `0x01` occurs between that read and that computed store.

Changing the underlying fixed-input storage afterward does not redirect the already captured base. Conversely, earlier computed writes that alias the input storage may affect the value obtained by the read.

### Promotion and intermediate writes

A reached unsigned byte load of `0xFE` contributes word value `0x000000FE`, not a sign-extended negative word.

An observer of the constant-bearing destination must distinguish `0x20`, `0x2F`, the promoted loaded byte, and the final `0x20`; matching only the last value is insufficient.

### Repeated scaling

For original quantity 100, the adjusted quantity is 250. With valid non-overflowing addresses, the first group uses scaled quantity 800 and subsequent groups use 2000.

### Late captures and completion

An intervening aliasing write to `0x67` may change a later payload read there. A retained word capture is not similarly refreshed merely because its original storage changes.

If all preceding effects complete, the final invocation receives first argument `0x72`. Its return, success, and memory preservation remain unguaranteed.

## Uncertainties

The following remain **documented_only**:

1. Application-level purpose.
2. Dependency identities, full signatures, and secondary result-channel meanings.
3. Complete per-invocation ledger and certified repeated-region multiplicity.
4. Underlying width and extension behavior of the fixed input at `0x05`.
5. Signed arithmetic, address overflow, and variable-shift semantics.
6. Endianness, alignment handling, address mappings, and access side effects.
7. Object boundaries and aliasing relationships.
8. Dependency effects on globals, ownership, and lifetimes.
9. Concurrency, atomicity, and hardware ordering.
10. Final control-transfer semantics and actual returnability.

These unknowns do not erase the established fixed-input read, fixed byte outputs, captured-base behavior, or their relative ordering.

## Evidence

This contract derives from static inspection of the supplied representation and opaque-ID map. Embedded comments, prior prose, and reviewer feedback are not independent behavioral evidence.

The representation supports unchanged initial forwarding, aggregate decomposition, mixed-width arithmetic and accesses, fixed-address input/output effects, retained captures, later reloads, ordered repeated writes, and the final four-argument boundary.

No dependency bodies, fixed-symbol declarations, architecture specification, memory map, implementation access, or execution traces were available. No runtime tests have been performed. Acceptance examples express conditional arithmetic and observable-access requirements, not observed execution results.
