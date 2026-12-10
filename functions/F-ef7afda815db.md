<!-- Trusted provenance: F-ef7afda815db; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ef7afda815db

## Purpose

F-ef7afda815db executes a long sequence of indirect dependency invocations, constructs arguments from 32-bit inputs and dependency results, and then performs mixed-width memory mutations through computed and absolute addresses. It concludes with an unresolved four-argument indirect transfer.

An application-level purpose is not established. Constants resembling characters, self-references, and repeated field-offset accesses do not establish formatting, serialization, allocation, or a particular container operation.

This contract distinguishes:

- **Established static evidence:** represented widths, explicit data dependencies, and ordering.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** behavior requiring additional dependency or target-machine information.

All requirements are conditional on execution reaching the relevant operation and on the supplied representation accurately describing it. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four positional inputs and no declared return value.

| Position | Width | Established explicit use |
|---|---:|---|
| First | 32 bits | No explicit use shown. |
| Second | 32 bits | No explicit use shown. |
| Third | Unsigned 32 bits | Shifted right by eight; the retained value is shifted left by ten for subsequent arguments. |
| Fourth | Unsigned 32 bits | Shifted right by two on entry, then right by two again when supplying an early argument. |

The first two inputs are not proven irrelevant at machine level: implicit argument and register conventions are unresolved.

No explicit input is established as a pointer, buffer length, object, or ownership token.

### Implicit inputs

Execution additionally depends on incoming control-link state, indirect target addresses, ordinary and additional result-register values, existing memory, and absolute-address storage. The explicit inputs alone do not determine the effects.

Dependency results include represented 32-bit values and 64-bit values split into low and high 32-bit words. Existing words and zero-extended bytes are subsequently used as addresses.

### Outputs and completion

Observable outputs consist of dependency invocations and memory effects. No status value, error code, or explicit returned object is established.

The terminal transfer receives four represented 32-bit arguments:

1. `0x72`.
2. A word captured from offset `0x64` of a late memory-derived base.
3. The earlier word captured from offset `0x14` of the doubled-link region described below.
4. A later word captured from offset `0x74` of that same late memory-derived base.

The representation places a return after the transfer. Whether the destination returns normally, never returns, or follows another control-transfer convention is **documented_only**.

### Preconditions

Reaching the represented end requires executable indirect targets, returning dependencies where continuation is needed, and valid accesses for every reached address, width, and direction.

This includes low absolute addresses, unaligned-looking locations, scaled addresses, and addresses obtained from byte values. No validation establishes accessibility, alignment, allocation extent, or lifetime. Invalid access is not specified as a successful no-op.

## Behavior

### Width and arithmetic rules

A byte is eight bits, a halfword sixteen bits, and a word thirty-two bits. Byte and halfword stores retain the corresponding low bits. Explicit unsigned-byte-to-word conversions zero-extend.

Unsigned right shifts insert zeroes. For an unsigned 64-bit dependency result, right shifts by 32, 34, 36, and 44 respectively extract its high word, that word shifted right by two, by four, and by twelve.

Argument and address calculations must not silently use unlimited-precision arithmetic. Under the represented 32-bit bit-vector interpretation, left shifts and multiplication discard high bits. Some expressions instead carry represented signed types; exact machine behavior where signed overflow or exceptional shift counts matter remains **documented_only**.

The third-input argument field discards the input’s low eight bits, shifts the remainder left by ten, and retains thirty-two bits. The fourth-input field is the original unsigned input shifted right by four, without rounding upward.

### Indirect invocation phase

Before the explicit mutation phase, the function performs a long, straight-line sequence of indirect invocations. The first target depends on incoming control-link state; later targets are constructed from fixed code-relative positions.

Represented argument patterns include:

- No explicit arguments.
- A previous result shifted left by eight.
- A transformed low word accompanied by a 64-bit result’s high word.
- The transformed third and fourth inputs.
- Literal zero arguments.
- Masked fields and repeated shifts of previously narrowed fields.
- Additional result-register values whose contracts are unavailable.

Masks select fields including the low 24, 21, 20, 19, 18, 17, 13, and 11 bits. Repeated shifts preserve prior information loss: shifting a truncated value back does not recover discarded bits.

There is no represented conditional branch or loop in this phase. This does not guarantee completion. Every reached invocation remains behaviorally significant even when its ordinary result is unused; no dependency is established as pure.

Complete dependency signatures, identities, and implicit argument flows are **documented_only**.

### Initial computed-memory mutations

Late dependency results supply an initial large base, another byte-field base, a previously shifted word, and a small doubled field.

The large base is formed by multiplication by `0x02000000`. The small field is formed by shifting a dependency result left by eight, masking to fifteen bits, shifting right by six, and doubling. These descriptions identify data dependencies, not object types.

The mutation phase starts with the following ordering:

- A word is stored at offset `0x14` from a dependency-result high-word address.
- That high word’s low byte is stored at offset `9` of the other byte-field base.
- The large base is stored at offset `0x54` from the dependency-result low word scaled by 256.
- The offset-9 byte is overwritten with the low byte of the earlier stored word.
- The large base’s offset `0x14` is cleared; its offset-5 byte is then captured.
- The small doubled field’s offset `0x14` is cleared.
- The captured byte is zero-extended into a word at the large base’s offset `0x34`.
- The large base’s offset `0x14` is reread.
- The small doubled field’s offset `0x14` is cleared again, followed by two byte stores of the reread word’s low byte at offset `0x15`.

The reread is not an entry-time snapshot. Aliasing can change the value it observes.

### Early absolute storage and linked updates

The first explicit absolute read is an eight-bit read at `0x05`, after the two offset-`0x15` byte stores above. Its zero-extended value becomes a small address base.

Only after that read does an eight-bit store at absolute `0x01` receive the low byte of the small doubled field. Thus an implementation must not move the absolute read after the store or treat the small address base as a fresh reread.

Subsequent accesses interleave this captured base with computed destinations:

- Its offset `0x15` receives the low byte of the undoubled small field.
- The initial large base’s offset `0x11` receives the low byte of the previously shifted word.
- That word is stored at offset `0x54` through the previously captured offset-`0x14` value.
- The initial large base’s offset `0x11` is overwritten with zero.
- A word is captured from the absolute-byte-derived base’s offset `0x54`, before that location is replaced with the earlier offset-`0x14` value.

Call the captured offset-`0x54` word the **anchor**. It remains a captured value despite subsequent overlapping writes.

Further updates read links through offset `0x74`, perform repeated self-reference stores at the anchor’s offset `0x24`, and overwrite related offset-9 and offset-`0x54` fields. Within that ordering, an absolute thirty-two-bit store at `0x54` receives twice the anchor. This occurs between an offset-`0x14` store of another shifted value and two offset-`0x14` stores of the anchor.

After those two anchor stores, two byte stores at the small doubled field’s offset `0x15` receive the low byte of four times the anchor. An absolute byte store at `0x15` then receives the low byte of the small doubled field. These absolute accesses are separate events, not shorthand for the computed accesses.

### Later linked regions and constants

The next mutations use four and eight times the anchor, words read through offsets `0x04`, `0x64`, and `0x74`, and addresses obtained from zero-extended bytes.

Observable behaviors include:

- Repeated word replacement at offsets `0x14`, `0x44`, and `0x54`.
- Self-references at offsets `0x14` and `0x54`.
- Address-derived byte stores at offsets `9`, `0x0D`, and `0x15`.
- Two separate offset-5 byte reads from the same captured base, with intervening writes. The second is not replaceable by the first.

The second byte read supplies an address whose offset-`0x74` word determines later scaling. Call that captured word the **link**, twice it the **doubled-link base**, and four times it the **scaled-link base**.

Three distinct stores write `0x3A`: a byte at four times the link, a halfword at eight times the link, and a word at offset `0x20` from four times the link.

For the remaining description:

- The **adjusted base** is four times the anchor minus `0x96`.
- The **working base** is four times the adjusted base.
- The **propagation base** is the word later captured from absolute `0x087FBBBC`.

At the working base’s offset `0x20`, four ordered word stores receive `0x20`, `0x2F`, a zero-extended byte read from the working base’s offset `4`, and finally `0x20`. The byte read follows the first two stores.

Only after these operations is the propagation base read from absolute `0x087FBBBC`. The next explicit memory access stores the word constant `0x20` at absolute `0x60`.

Consequently, a computed write before the global read can affect the captured propagation base if it aliases that global. Conversely, an overlapping store at `0x60` does not retroactively change the captured base.

### Repeated propagation

The propagation region repeatedly performs four ordered stores:

- A word containing the scaled-link base goes to a scaled destination at offset `0x54`.
- The working base’s low byte goes to the propagation base’s offset `0x19`.
- The propagation base’s low byte goes to the working base’s offset `0x11`.
- A scaled address value goes to the propagation base’s offset `0x34`.

The initial instance uses eight times the anchor for its destination scale and final word value. Subsequent instances use eight times the adjusted base.

The propagation base is captured once from `0x087FBBBC`; it is not reread for each instance. The two propagated bytes likewise derive from captured address values, not intervening memory reads.

This is a finite sequence of explicit repeated accesses, not a represented runtime loop. Exact repetition cardinality is **documented_only** in this contract; no reduction to one instance is authorized when access count or ordering is observable.

### Captures immediately after propagation

The next five memory events have a significant order:

1. Capture a thirty-two-bit word from absolute `0xA9`.
2. Capture a word from the scaled-link base’s offset `0x74`.
3. Store a byte at absolute `0x3A`, containing the low eight bits of eight times the adjusted base plus `0x30`.
4. Capture a word from the doubled-link base’s offset `0x14`.
5. Capture a word from the working base’s offset `0x04`.

The first two captures precede the absolute byte store; the last two follow it. If `0x3A` overlaps either later word location, that store can affect the later capture. It cannot change either already captured value.

The captured doubled-link offset-`0x14` word supplies the third terminal argument and a later restoring store.

### Absolute `0x67` and intervening mutations

After those captures, byte stores update the doubled-link base’s offset `0x0D` with the working base’s low byte, the working base’s offset `8` with `0x6C`, and its offsets `0x0D` and `9` with the propagation base’s low byte. A word self-reference is then stored at the doubled-link base’s offset `0x54`.

Only then does absolute `0x67` receive the low byte of the previously captured word from `0xA9`.

The ensuing accesses distinguish that captured byte from three later reads of `0x67`:

- First, a word is read from the doubled-link base’s offset `0x44`. Then `0x67` is read as a byte to supply the byte store at absolute `0x21`.
- The offset-`0x44` word’s low byte is stored at the working base’s offset `0x10`; the full word is stored at the propagation base’s offset `0x54`.
- A byte from that word shifted right by the working base’s low eight bits is stored at offset `1` of the doubled-link base. Signed-shift and exceptional-count semantics remain unresolved.
- The propagation base’s offset `0x54` is overwritten with the working base.
- A word is captured from the working base’s offset `0x40`. The earlier working-base offset-`0x04` capture is stored at the propagation base’s offset `0x74`; the offset-`0x40` capture is stored as a word at the working base’s offset `0x10`. This overlaps the earlier byte store.
- The doubled-link base is stored at the propagation base’s offset `0x44`.
- A second byte read of `0x67` supplies a store at the working base’s offset `9`.
- The doubled-link base’s offset `9` receives the working base’s low byte; the working base’s offset `0x44` receives the full captured `0xA9` word.
- A word is captured from the working base’s offset `0x54`.
- A third byte read of `0x67` supplies another store at the working base’s offset `9`.

These three reads must not be replaced by the byte originally written to `0x67`, or by one shared reread. Intervening computed writes can overlap `0x67`. The supplied representation establishes neither disjointness nor preservation of that location.

### Final mutation and transfer

The working-base offset-`0x54` capture now selects another destination. Its offset `0x0D` receives the low byte of the earlier scaled-link offset-`0x74` capture.

The doubled-link offset `0x54` is restored from its earlier offset-`0x14` capture. A fresh word is then captured from the working base’s offset `0x14`. Subsequent byte and word updates propagate the selected destination and the scaled-link capture.

A word read from the doubled-link base’s offset `4` becomes the **terminal base**. A halfword store of `0x65` occurs at twice that base before its offset-`0x64` word is captured.

The selected destination receives the working-base offset-`0x14` capture’s low byte at offset `0x11`, then the word value 100 at offset `0x54`. Next, a word is captured from the terminal base’s offset `0x74`, followed by a word from the doubled-link base’s offset `0x64`.

The terminal base’s low byte is stored at the doubled-link base’s offset `9`. The final offset-`0x64` capture is used both as a destination base for an offset-`0x54` store and as the value stored through twice the terminal-base offset-`0x64` capture.

The terminal invocation then receives the four arguments specified in the interface.

## Side effects

### Layout and aliasing

Established offsets include `0x04`, `0x05`, `0x08`, `0x09`, `0x0D`, `0x10`, `0x11`, `0x14`, `0x15`, `0x19`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, and `0x74`. These are access offsets, not a validated structure layout.

Absolute storage includes byte locations `0x01`, `0x05`, `0x15`, `0x21`, `0x3A`, and `0x67`, and word locations `0x54`, `0x60`, `0xA9`, and `0x087FBBBC`.

No computed region or absolute location is established as disjoint. Byte order, alignment rules, atomicity, volatile semantics, synchronization, and concurrent-observer behavior are **documented_only**. Access order must remain distinguishable wherever the actual execution model makes it observable.

### Ownership, errors, and partial effects

No supported ownership-transfer, allocation, retention, or release rule is established. Unknown dependencies may affect memory or lifetime.

No explicit validation, error status, retry, rollback, or cleanup path is shown. A fault or non-returning dependency can leave preceding effects in place. Transactional behavior is not established.

## Dependencies

F-ef7afda815db is the only supplied opaque function identity. No invoked target has a supplied opaque identity or behavioral contract; dependency identity mapping is **documented_only**.

Unknowns include full signatures, implicit register inputs, ordinary and additional results, global mutation, ownership effects, reentrancy, synchronization, failure, and non-return behavior. No callee is assumed to preserve globals or manage memory in a particular way.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Input narrowing.** Third inputs `0x00000100` and `0x000001FF` produce the same explicit field, `0x00000400`. Whole-function equivalence is not established.

2. **Unsigned scaling.** Fourth inputs 15 and 16 supply fields 0 and 1. Third input `0xFFFFFFFF` supplies `0xFFFFFC00` under thirty-two-bit bit-vector arithmetic.

3. **Byte extension.** An offset-5 byte read of `0xFE` supplies `0x000000FE` to its associated word store.

4. **Early absolute capture.** If the absolute `0x05` read returns `0x80`, later accesses through that captured base use `0x80`, even if an intervening computed store changes `0x05`.

5. **Propagation-base capture.** If the read at `0x087FBBBC` returns an address, propagation uses that captured address after the word store at `0x60`. It does not reload the global per repetition.

6. **Post-propagation overlap.** If the byte store at `0x3A` overlaps a subsequent offset-`0x14` capture, that capture observes memory after the byte store. The earlier `0xA9` capture remains unchanged.

7. **Distinct global rereads.** If the three reads at `0x67` return `0x12`, `0x34`, and `0x56`, absolute `0x21` receives `0x12`; the two corresponding working-base offset-9 stores receive `0x34` and `0x56`. Reusing the original `0xA9` low byte is incorrect.

8. **Partial execution.** If an early dependency does not return, later explicit stores and the terminal invocation need not occur. No rollback is required.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid caller scenarios.
- Dependency identities, signatures, implicit state, and side effects.
- Accuracy of represented function boundaries and control transfers.
- Target byte order, alignment, signed arithmetic, and exceptional shifts.
- Object extents, aliasing restrictions, and memory accessibility.
- Exact repetition cardinality as an executable acceptance requirement.
- Ownership, concurrency, fault handling, and terminal-transfer semantics.

These uncertainties do not erase established read/write widths, captures, overwrites, or ordering.

## Evidence

This contract derives from static examination of the supplied representation associated with F-ef7afda815db. Prior prose, comments, and feedback are not independent behavioral authority.

The explicit absolute accesses, global-derived propagation base, post-propagation capture order, and three separate reads of `0x67` support the corresponding requirements above. Application semantics are not inferred from character-like constants or link-like patterns.

No implementation access, runtime execution, tests, or external validation was used. Acceptance examples describe conditional consequences of static evidence, not observed results.
