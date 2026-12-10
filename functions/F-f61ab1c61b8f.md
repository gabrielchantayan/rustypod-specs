<!-- Trusted provenance: F-f61ab1c61b8f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f61ab1c61b8f

## Purpose

F-f61ab1c61b8f invokes an ordered sequence of indirect dependencies, transforms values obtained from those invocations, performs mixed-width memory mutations, and ends with an unresolved four-argument indirect transfer.

**Established static evidence:** The supplied body establishes input transformations, dependency ordering, computed and fixed-address accesses, retained values, repeated writes, and terminal argument provenance. It does not establish an application-level purpose.

**Inferred intent:** Shifts and masks suggest packed-field manipulation. Recurring offsets suggest related memory-resident structures. Neither inference establishes field meanings, object boundaries, or an allocation model.

This contract describes static evidence only. No runtime tests have been performed. **documented_only** marks behavior not fully resolved or enumerated by this contract; it does not permit invented validation, ownership, recovery, or aliasing guarantees.

## Interface

### Explicit inputs

| Input | Represented width | Established direct use |
|---|---:|---|
| First input | 32 bits | No explicit use in the body. |
| Second input | 32 bits | No explicit use in the body. |
| Third input | Unsigned 32 bits | Logically shifted right by four and passed as the second explicit argument of an early dependency invocation. |

The third-input transformation produces values from zero through `0x0fffffff`. Its low four bits do not contribute to that explicit argument.

The absence of explicit uses of the first two inputs does not establish their irrelevance to complete execution. Unresolved destinations may observe incoming execution state through interfaces not recovered in the supplied representation.

### Implicit inputs

Execution also depends on:

- Incoming execution state used to determine the first indirect destination.
- The identities and interfaces of subsequent indirect destinations.
- Primary results, represented 64-bit results, and secondary execution-state values.
- Fixed-address storage and memory reached through computed addresses.
- Address arithmetic, byte order, alignment, and platform-specific shift behavior.

No buffer length, allocation extent, nullability rule, or object type is established.

### Output and completion

No explicit return value is established.

The terminal destination receives four represented 32-bit arguments:

| Position | Value |
|---|---|
| First | `0x72` |
| Second | A late word read from dispatch-chain base plus `0x64` |
| Third | A word captured earlier from late base plus `0x14` |
| Fourth | A subsequent word read from dispatch-chain base plus `0x74` |

“Late base” and “dispatch-chain base” are descriptive address roles defined below, not source identifiers or declared object types.

If the terminal destination returns normally, the body returns without an explicit value. Whether that operation is an ordinary returning call remains **documented_only**.

### Preconditions and failures

Reaching completion requires every reached dependency and memory access to be valid under the actual execution environment. Each preceding dependency must return before subsequent events can occur.

The body establishes no validation, explicit error result, rollback, exception translation, or cleanup guarantee. An invalid address, incompatible destination, nonreturning dependency, or platform arithmetic failure can prevent completion. The resulting failure mechanism is **documented_only**.

## Behavior

### Execution ordering and arithmetic

The body exposes three consecutive regions: dependency invocations and transformations, direct memory mutation, and terminal indirect transfer. No explicit branch or loop controls these regions in the supplied body. Dependencies may nevertheless branch, change memory or execution state, fail, or not return.

An invocation with no recovered explicit arguments remains an observable event. Such invocations cannot be removed or reordered on an assumption that they are pure.

Early invocations pass results shifted left by eight. One such invocation also receives the third input shifted right by four. Later argument combinations include low and high 32-bit portions of represented 64-bit values, masked fields, previously retained values, repeated arguments, explicit zeros, and unresolved secondary execution-state values.

Unsigned right shifts of represented 64-bit values by 34, 36, and 44 retain their upper 30, 28, and 20 bits respectively. These operations do not establish memory byte order or prove a genuine 64-bit dependency return convention.

For conditional arithmetic examples, **32-bit bitvector interpretation** means retaining the low 32 bits after left shifts, scaled products, and address calculations. Under this interpretation:

- Left shift by eight retains only the original low 24 bits.
- Left shift by twenty-five retains only the original low seven bits.
- Left shift by thirty followed by left shift by seven produces zero.
- A value explicitly cleared to zero remains zero through later shifts.
- Truncation at an intermediate 32-bit operation cannot be deferred to a later wider calculation.

These consequences do not establish defined language-level behavior for every signed expression in the supplied representation.

Near the memory phase, a dependency result is shifted left by eight, masked with `0x7fff`, and logically shifted right by six. The resulting **constrained index** is a multiple of four from 0 through 508. Twice that value is the **index base**, a multiple of eight from 0 through 1016. The index base is used as an address; no implicit allocation beneath it is established.

The complete invocation-by-invocation argument inventory remains **documented_only** here. This limitation does not permit merging or reordering invocation sites.

### Entry into direct memory mutation

The last represented 64-bit dependency result provides a high-word base and a low-word-derived base. The initial writes include:

- A retained shifted word at high-word base plus `0x14`.
- The high word’s low byte at another shifted base plus `9`.
- A retained scaled word at 256 times the low word, plus `0x54`.
- A second byte write to the same shifted-base offset `9`, overwriting the first byte value.

Call the base supplied by the retained scaled word the **scaled base**. Its offset-`0x14` word is cleared, and its offset-`5` byte is then read. The index base’s offset-`0x14` word is cleared before the byte just read is zero-extended into a word write at scaled base plus `0x34`.

The scaled-base offset-`0x14` word is subsequently captured. Another clearing of index base plus `0x14` precedes two distinct byte writes at index base plus `0x15`, both using the captured word’s low byte.

Under ordinary memory semantics, without external mutation or special read behavior, that captured cleared word is zero. Later accesses through it can consequently reach low absolute addresses. This does not establish that those addresses are mapped.

### Early fixed-address events and link capture

Fixed byte `0x05` is read after the two index-base offset-`0x15` byte writes. Its unsigned value is retained as an address component. Fixed byte `0x01` is then written with the index base’s low byte.

Subsequent addressing through the captured byte uses the earlier value; it does not reread fixed byte `0x05`.

Intervening computed accesses include writes through that byte-derived base, a word capture at its offset `0x54`, replacement of that location, and following offset-`0x74` links. The captured offset-`0x54` word is the **earlier link word**. This name denotes a retained 32-bit value, not an ownership-bearing pointer.

Later in this region, index base plus `0x14` receives a computed shifted word. Fixed word `0x54` then receives twice the earlier link word. Two further writes of the earlier link word to index base plus `0x14`, followed by two byte writes at index base plus `0x15`, precede a write to fixed byte `0x15`. That fixed byte receives the index base’s low byte.

These are separate accesses even where values repeat or destinations can alias.

### Chained computed accesses

The chained region uses two, four, and eight times retained words as addresses or values. Established widths and offsets include:

| Width | Accesses represented in this region |
|---|---|
| Byte | Writes at offsets `1`, `9`, `0x0d`, `0x11`, and `0x15`; reads at offset `5` |
| Word | Reads or writes at offsets including `4`, `0x14`, `0x24`, `0x34`, `0x44`, `0x54`, `0x64`, and `0x74` |

There is no explicit offset-`5` byte write in this region. A computed write may alias an offset-`5` read location, but aliasing does not change the operation’s represented offset.

One chain reads a byte at four times the earlier link word plus `5`, then reads a word at that unsigned byte value plus `0x74`. Later offset-`5` reads use another loaded base. Those later reads are distinct, with intervening writes capable of changing their results.

The word obtained from the later byte-derived offset-`0x74` access is the **late link word**. Twice that word is the **late base**.

Aliasing is unrestricted by the evidence. A byte write may alter part of a later word source; a word write may affect a later byte read. Matching final memory alone is therefore insufficient to preserve the exposed behavior.

### Constant writes and repeated mutation

The constant `0x3a` is written at three widths:

- As a byte at four times the late link word.
- As a halfword at eight times the late link word.
- As a word at four times the late link word plus `0x20`.

The **adjusted value** is four times the earlier link word minus `0x96`. Four times the adjusted value is the **working base**.

Working base plus `0x20` receives four successive word values: `0x20`, `0x2f`, a zero-extended byte read from working base plus `4`, and `0x20`. The intervening read and overwritten values remain part of the exposed access order.

A separate fixed global word is then read and retained as the **global-derived base**. Only after that capture is fixed word `0x60` written with `0x20`.

The repeated region preserves the recurring order of:

- A computed offset-`0x54` word write.
- A byte write at global-derived base plus `0x19`.
- A byte write at working base plus `0x11`.
- A word write at global-derived base plus `0x34`.

The byte values are respectively the working base’s low byte and the global-derived base’s low byte. The computed offset-`0x54` destination receives four times the late link word. The first group uses eight times the earlier link word for its scaled destination and corresponding offset-`0x34` value; later groups use eight times the adjusted value.

The global-derived base is captured once, not reread for each group. Aliasing writes to its original storage do not replace the retained value.

The exact repetition count is **documented_only** in this contract. Explicit repetitions cannot be collapsed merely because they appear to leave the same final state.

### Late captures and fixed-byte rereads

After the repeated region, fixed word `0xa9` is captured. A word is then captured at four times the late link word plus `0x74`. This second capture supplies low-byte values for later mutations; it is not terminal argument four.

Fixed byte `0x3a` next receives the low eight bits of eight times the adjusted value plus `0x30`. Words are subsequently captured from late base plus `0x14` and working base plus `4`. The late-base offset-`0x14` capture is retained for both a later cross-offset copy and terminal argument three.

Following computed writes—including byte `0x6c` at working base plus `8` and a self-valued word write at late base plus `0x54`—fixed byte `0x67` receives the low byte of the captured fixed word.

The word at late base plus `0x44` is then read. Fixed byte `0x21` receives a read of fixed byte `0x67`, not merely reuse of the earlier word capture.

Later writes include a byte derived from that offset-`0x44` word, mutations through the global-derived base, and a byte at late base plus `1` derived from a signed right shift. The shift count is the working base’s low byte. Oversized-count behavior remains **documented_only**.

Two additional, distinct reads of fixed byte `0x67` subsequently supply writes at working base plus `9`. Between those reads are computed writes and a capture of the word at working base plus `0x54`. Call this retained word the **captured destination**.

Those rereads cannot be replaced with the original captured fixed word’s low byte: intervening computed writes may alias fixed byte `0x67`. Conversely, a word write at working base plus `0x44` still uses the originally captured fixed word, even if its fixed source storage has changed.

### Cross-offset copy and final dispatch

The word captured from late base plus `0x14` is written to late base plus `0x54`. This is a cross-offset copy, not restoration of the destination’s previous contents. Its earlier self-valued write establishes no equality with the captured source.

A word is then captured from working base plus `0x14`; call it the **final payload word**. Further writes include a byte at late base plus `0x11`, and byte and word writes based on the captured destination at working-base offsets `9` and `0x44`.

A word read from late base plus `4` supplies the **dispatch-chain base**. The final region has the following ordering constraints:

- Halfword `0x65` is written at twice the dispatch-chain base before the dispatch-chain offset-`0x64` word is read.
- That offset-`0x64` read supplies terminal argument two.
- The captured destination’s offset-`0x11` byte receives the low eight bits of the final payload word.
- The captured destination’s offset-`0x54` word then receives decimal `100`, represented as `0x00000064`.
- Only after both destination writes is the dispatch-chain offset-`0x74` word read to obtain terminal argument four.

The destination for both writes is the word captured earlier from working base plus `0x54`. It is not reread from that location at the time of either write. The byte write uses offset `0x11` and the final payload word’s low byte; neither its offset nor its value is supplied by the subsequent word write of `100`.

After terminal argument four is captured, a word read from late base plus `0x64` supplies a further destination base. A byte write at late base plus `9` uses the dispatch-chain base’s low byte. The further destination’s offset-`0x54` word receives terminal argument two, and twice terminal argument two receives the captured further destination base as a word.

The terminal transfer follows these writes. No rollback or cleanup is visible.

## Side effects

### Widths, layouts, and observability

Byte, halfword, and word accesses retain 8, 16, and 32 bits respectively. A narrow write does not imply a wider write. Byte-derived address components are zero-extended to values from 0 through 255.

Offsets establish access locations, not named fields or object layouts. No allocation size, alignment guarantee, string encoding, or termination rule is established. Character-like constants do not prove text construction.

Fixed storage includes byte accesses at `0x01`, `0x05`, `0x15`, `0x21`, `0x3a`, and `0x67`; word accesses at `0x54`, `0x60`, and `0xa9`; and the separate global word supplying the global-derived base.

Distinct storage views must not be presumed disjoint. Computed accesses may overlap fixed storage or one another. Captures, rereads, repeated writes, and intermediate overwritten values remain distinguishable events.

The described order is the order exposed by the supplied representation. Hardware atomicity, barriers, volatile semantics, and cross-thread visibility are not established.

### Ownership and lifetime

No identifiable allocation, release, retain, or ownership transfer is established. Passing a value to a dependency proves neither acquisition nor release. No unresolved dependency is assumed to preserve globals, memory, or resource ownership.

## Dependencies

Only F-f61ab1c61b8f has a resolved identity. The following opaque IDs describe unresolved invocation categories, not proven distinct functions:

| Opaque ID | Role | Unresolved properties |
|---|---|---|
| F-U01 | Initial execution-state-derived destination | Interface, result convention, side effects, return behavior |
| F-U02 | Subsequent destinations before direct mutation | Individual identities, complete argument inventories, secondary-state meanings, memory and ownership effects |
| F-U03 | Terminal four-argument destination | Transfer semantics, return behavior, memory and ownership effects |

F-U02 sites remain distinguishable by their position in the invocation trace. Category membership does not establish target equality.

## Acceptance examples

These are conditional specification examples, not executed tests.

1. **Unsigned input transformation.** Third inputs `0x12345670` and `0x1234567f` both contribute `0x01234567` to the established early argument. Input `0xffffffff` contributes `0x0fffffff`. Identical transformed arguments do not prove identical complete execution.

2. **Index boundary.** Under 32-bit bitvector interpretation, an all-ones index-source result produces constrained index 508 and index base 1016. A constrained index of 511 is inconsistent with the established mask-and-shift relationship.

3. **Unsigned byte-derived addressing.** If an offset-`5` byte read yields `0xfe`, its unsigned contribution is 254. No explicit write at that offset is required.

4. **Captured fixed byte.** If fixed byte `0x05` yields `0x80`, subsequent early accesses through the retained value use base 128 even if later writes alter fixed byte `0x05`.

5. **Observable intermediate writes.** Working base plus `0x20` receives the four specified word values in order. Preserving only its final `0x20` does not preserve the exposed trace.

6. **Cross-offset copy.** If late base plus `0x14` yields `0x11223344` when captured, the later copy to late base plus `0x54` uses that word, regardless of the destination’s earlier contents.

7. **Captured word versus reread byte.** If the captured fixed word has low byte `0xaa`, but an intervening aliasing write changes fixed byte `0x67` to `0xbb`, a subsequent explicit read of that byte yields `0xbb` under ordinary memory semantics. Writes using the captured word still use the original word.

8. **Distinct final destination writes.** Suppose the earlier working-base offset-`0x54` capture yields address `0x2000`, and the final payload word is `0x123456ab`. If execution reaches the writes, byte address `0x2011` receives `0xab`; word address `0x2054` subsequently receives `0x00000064`. Both writes occur before the dispatch-chain offset-`0x74` read. Writing byte `100` at offset `0x54` is not equivalent.

9. **Retained destination.** If working base plus `0x54` changes after the captured destination is obtained, the final offset-`0x11` and offset-`0x54` writes still use the captured destination, not a fresh read.

10. **Completion dependency.** A nonreturning early dependency prevents later events. If terminal dispatch is reached, its first argument is `0x72`; no success status or string semantics follow from that constant.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and fidelity of the supplied representation.
- Complete indirect-call inventory, interfaces, and secondary-state meanings.
- Whether represented 64-bit values are genuine dependency returns.
- Exact repetition count and computed-access details not enumerated here.
- Signed overflow, address wraparound, oversized shifts, alignment, and byte order.
- Validity and extent of fixed and computed memory.
- Complete alias relationships, concurrency, and device-memory behavior.
- Ownership, resource lifetime, cleanup, and terminal return semantics.

The final destination-write provenance is established, not unresolved: the retained working-base offset-`0x54` value supplies the destination; its offset-`0x11` byte receives the low byte captured from working base plus `0x14`; its offset-`0x54` word receives `100`. Both precede the read supplying terminal argument four.

## Evidence

This contract derives solely from static inspection of the supplied body. Embedded comments, prior prose, and reviewer feedback are not independent evidence of behavior.

Established observations include three represented 32-bit inputs, the unsigned transformation of the third input, ordered indirect invocations, mixed-width accesses, offset-`5` byte reads, fixed-address captures and rereads, cross-offset copying from `0x14` to `0x54`, separate final byte and word writes, and terminal four-argument dispatch.

Packed-field and record-like interpretations remain inferences. No runtime tests have been performed. No dependency implementations, execution results, platform specification, or independently verified memory layout were available.
