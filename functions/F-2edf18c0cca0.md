<!-- Trusted provenance: F-2edf18c0cca0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2edf18c0cca0

## Purpose

F-2edf18c0cca0 performs an ordered sequence of unresolved indirect invocations, derives width-sensitive values, mutates addressed memory using several access widths, and finishes with a four-argument indirect invocation.

**Established static evidence:** behavior depends on both explicit inputs, additional incoming machine state, dependency behavior, and memory sampled during execution. No application-level operation or meaningful conventional return value is established.

The explicit inputs reach the first unresolved invocation. Its behavior may influence subsequent invocations, addresses, and mutations through dependency side effects and machine state. The representation does not establish independence from either input.

**Inferred intent:** recurring offsets suggest record-like storage, and several constants resemble character values. Neither observation establishes a record schema, text operation, or protocol.

This contract describes represented accesses and capture dependencies. Unresolved execution semantics and dependency contracts remain **documented_only**.

## Interface

### Inputs and output

| Element | Width | Established use |
|---|---:|---|
| First explicit input | 32 bits | Passed unchanged as the initial invocation’s first argument. |
| Second explicit input | 32 bits | Passed unchanged as its second argument. |
| Additional incoming data word | 32 bits | Logically shifted right by three to form its third argument. |
| Other incoming machine state | Incompletely specified | Supplies control targets, transformed data, and incompletely specified secondary results. |
| Conventional return value | None declared | No status, length, output pointer, or error code is established. |

Neither explicit input is directly dereferenced or independently validated in the supplied representation. **The explicit inputs alone are insufficient to determine subsequent memory effects. Their downstream influence through unresolved dependencies remains unknown.** Equal explicit inputs do not establish equal execution traces; different explicit inputs do not establish either equal or different later mutations.

The initial target is derived from incoming control state plus displacement `0xffe`. Later preparation targets derive from fixed continuation-like locations with the same displacement. Complete target identities and calling conventions are unresolved.

### Preconditions, widths, and layout

Completion requires executable reached targets, returning dependencies where continuation is necessary, and supported reached memory accesses. Accesses include fixed low addresses, computed addresses, pointer-chasing destinations, and potentially overlapping or unaligned locations. These are environmental requirements, not enforced checks.

No null, range, alignment, capacity, lifetime, or dependency-result validation is visible. No input is established as a conventional buffer.

Access widths are 8, 16, and 32 bits; some preparation results are represented as 64 bits. Byte stores retain the low eight bits. Byte samples published as words are zero-extended.

Arithmetic consequences below use a **conditional 32-bit bit-vector model**: word and address additions, subtractions, multiplications, and left shifts retain their low 32 bits. This model does not resolve signed overflow, pointer conversion, alignment, byte order, or excessive shift counts. Explicit 64-bit shifts precede any indicated narrowing.

Offsets do not imply disjoint fields. A byte at offset `0x15` overlaps a word beginning at `0x14`; a byte at `0x11` overlaps a word beginning at `0x10`. Different descriptive bases may also alias.

## Behavior

### Preparation and captured values

Preparation contains a long ordered sequence of indirect invocations with zero through four represented arguments. Arguments include transformed incoming state, returned words, halves of 64-bit results, zeros, and unresolved secondary-result state. Zero represented arguments does not mean absence of hidden inputs or side effects.

No visible result-dependent branch selects a different preparation path. The addressed-memory phase is reached only if preceding invocations return. Nothing establishes that dependencies ignore the initial explicit inputs or preserve globals, hidden state, or addressed memory.

Transformations include masking, narrowing, left shifts, logical right shifts, and extraction from 64-bit results. Important width consequences include:

- A 32-bit word shifted left by eight and subsequently logically right by eight retains its original low 24 bits.
- Shifts by 34, 36, and 44 operate on represented 64-bit results before narrowing.
- A captured 32-bit intermediate may lose bits that a wider combined expression would retain.
- Locally established zeros remain zero through their represented local shifts; this is not a preservation guarantee for dependency-accessible storage.

The following descriptive names identify captured values, not declared application fields:

| Name | Definition |
|---|---|
| Shift-derived base | A preparation result’s low word shifted left by 25. |
| Large-base seed | A separate returned word. |
| Initial large base | Large-base seed multiplied by `0x02000000`. |
| Forwarded word | Another returned word shifted left by eight. |
| Compact value | A returned word shifted left by eight, masked to `0x7fff`, then logically shifted right by six. |
| Doubled compact base | Twice the compact value. |
| Anchor | A later addressed word capture. |
| Quadrupled anchor | Four times the anchor. |
| Octupled anchor | Eight times the anchor. |

Under the conditional arithmetic model, the shift-derived base depends only on seven low result bits. The compact value is a multiple of four from 0 through 508. Its doubled base is a multiple of eight from 0 through 1016.

### Initial memory effects and anchor capture

The final preparation result supplies low and high 32-bit words. First, the shift-derived base is stored as a word at the high word plus `0x14`. The shift-derived base’s byte at `0x09` receives the high word’s low byte. A word store publishes the initial large base at 256 times the low word plus `0x54`. The shift-derived base’s byte at `0x09` is then overwritten with that base’s own low byte.

The initial large base’s word at `0x14` is cleared before its byte at `0x05` is sampled. The doubled compact base’s word at `0x14` is cleared next; the sampled byte is then published as a zero-extended word at the initial large base plus `0x34`.

A separate word capture occurs at the initial large base plus `0x14`. That capture must not be replaced by a presumed zero: intervening accesses may alias it. Another clear at the doubled compact base plus `0x14` precedes two distinct byte stores of the capture’s low byte at that base plus `0x15`.

A byte read at fixed address `0x05` selects a base. Fixed byte `0x01` receives the doubled compact base’s low byte, followed by a byte store of the compact value at the selected base plus `0x15`.

The initial large base plus `0x11` receives the forwarded word’s low byte. Before clearing that byte, the full forwarded word is stored at the earlier `0x14` capture plus `0x54`.

The word at the byte-selected base plus `0x54` is captured as the **anchor**, then replaced with the earlier `0x14` capture. The doubled compact base plus `0x34` next receives the compact value as a word. Only after that publication is the initial large base plus `0x74` read. Aliasing may therefore affect this read and its dependent destinations.

### Anchor-linked mutations

The initial-large-base `0x74` capture supplies a destination whose offset `0x54` receives the large-base seed shifted left by 26.

A separate operation reads the doubled compact base plus `0x74` twice. One read selects a destination base; the other supplies the word stored at that destination plus `0x54`. Their relative evaluation order is unresolved. Identical read addresses do not guarantee identical sampled values.

The anchor plus `0x24` receives the anchor itself. The earlier initial-large-base `0x74` capture plus `0x09` receives the anchor’s low byte, and its offset `0x54` receives the forwarded word. The anchor self-store and byte store are then separately repeated.

The doubled compact base plus `0x14` receives the large-base seed shifted left by 26. Fixed word `0x54` receives twice the anchor. Two separate stores then place the anchor at the doubled compact base plus `0x14`.

Two distinct byte stores publish the quadrupled anchor’s low byte at the doubled compact base plus `0x15`. Only afterward does fixed byte `0x15` receive the doubled compact base’s low byte.

### Address chasing and subsequent samples

The quadrupled anchor plus `0x54` first receives the forwarded word. The doubled compact base plus `0x34` receives the quadrupled anchor. A word sampled at the doubled compact base plus `0x74`, multiplied by two, becomes the **chased base**. The quadrupled anchor plus `0x54` is then overwritten with the quadrupled anchor.

The quadrupled anchor’s byte at `0x15` receives the octupled anchor’s low byte. The anchor plus `0x44` receives the chased base.

A byte sampled at the quadrupled anchor plus `0x05` selects a word read at that byte value plus `0x74`. This word is the **lookup base**. Its offset `0x44` receives the chased base. At the quadrupled anchor, subsequent stores publish its own low byte at `0x15`, the lookup base’s low byte at `0x0d`, and the quadrupled anchor as words at `0x14` and `0x54`.

A word captured at the quadrupled anchor plus `0x64` supplies the **intermediate base**. That base’s byte at `0x0d` receives the lookup base’s low byte; its word at `0x14` receives the intermediate base itself. Both writes precede the word read at the quadrupled anchor plus `0x04`. Their possible effect through aliasing must be retained.

The `0x04` capture supplies the **sample base**. Before sampling its byte at `0x05`, the chased base’s byte at `0x09` receives the lookup base’s low byte, and its word at `0x44` receives the octupled anchor.

After the first sample-base byte read:

- The quadrupled anchor’s byte at `0x09` receives the chased base’s low byte.
- The lookup base plus `0x44` receives the sampled byte as a zero-extended word.
- The quadrupled anchor plus `0x14` receives the octupled anchor.
- The chased base’s byte at `0x15` receives the sample base’s low byte, followed by a word store of the quadrupled anchor at `0x44`.

A fresh sample-base byte read follows. After another byte store of the octupled anchor at the quadrupled anchor plus `0x15`, this later sample selects a word read at offset `0x74`. That word is the **publication source**; twice it is the **late record base**.

The quadrupled anchor then receives, in order: the sample base’s low byte at `0x15`, the quadrupled anchor as a word at `0x54`, the late record base’s low byte at `0x09`, and the octupled anchor as a word at `0x14`.

### Constants and repeated publication

Three distinct stores depend on the publication source: byte `0x3a` at four times the source, halfword `0x3a` at eight times the source, and word `0x3a` at four times the source plus `0x20`.

The **adjusted anchor** is the quadrupled anchor minus `0x96`. Four times the adjusted anchor is the **computed publication base**.

At the computed publication base plus `0x20`, successive word stores publish `0x20`, `0x2f`, a freshly sampled byte from that base plus `0x04` zero-extended to a word, and finally `0x20`. These are distinct writes, not merely a final constant assignment.

Only afterward is a global word sampled as the **captured publication base**. This capture precedes the word store of `0x20` at fixed `0x60`.

Each publication has four ordered stores:

| Destination | Value and width |
|---|---|
| Scaled anchor plus `0x54` | Four times the publication source, 32 bits. |
| Captured publication base plus `0x19` | Computed publication base’s low byte. |
| Computed publication base plus `0x11` | Captured publication base’s low byte. |
| Captured publication base plus `0x34` | Scaled anchor, 32 bits. |

The first publication uses the octupled anchor. Subsequent publications use eight times the adjusted anchor. The supplied representation contains a finite explicit repeated run. Exact counted multiplicity is **documented_only** in this contract; this limitation does not authorize collapsing the run into one publication.

The captured publication base remains a snapshot. A publication that aliases its originating global storage does not turn later uses into fresh global reads.

### Late snapshots and overlapping updates

After publication, fixed word `0xa9` is captured. A word at four times the publication source plus `0x74` is captured next as the **late byte source**. Fixed byte `0x3a` then receives the low byte of eight times the adjusted anchor plus `0x30`.

Two further word snapshots follow: first the late record base plus `0x14`, saved as the final invocation’s third argument; then the computed publication base plus `0x04`, saved for later publication.

The late record base’s byte at `0x0d` receives the computed publication base’s low byte. At the computed publication base, byte `0x08` receives `0x6c`, then bytes `0x0d` and `0x09` receive the captured publication base’s low byte. The late record base plus `0x54` receives that base itself.

Fixed byte `0x67` receives the `0xa9` snapshot’s low byte. The late record base plus `0x44` is captured as a word before a fresh byte read from `0x67` is copied to fixed `0x21`.

The `0x44` capture supplies a byte at the computed publication base plus `0x10`, then a word at the captured publication base plus `0x54`. Its represented signed-right-shift result supplies a byte at the late record base plus `0x01`; the shift count is the computed publication base’s low eight bits. Signed-shift semantics and unsupported counts remain unresolved.

The captured publication base plus `0x54` is overwritten with the computed publication base. A word is sampled at the computed publication base plus `0x40`. The saved `0x04` snapshot is stored at the captured publication base plus `0x74`, followed by the `0x40` capture at the computed publication base plus `0x10`. This word store overlaps the earlier byte store. The captured publication base plus `0x44` then receives the late record base.

A fresh fixed-byte `0x67` sample is stored at the computed publication base plus `0x09`. The late record base plus `0x09` receives the computed publication base’s low byte, and the computed publication base plus `0x44` receives the full `0xa9` snapshot.

A word read at the computed publication base plus `0x54` supplies the **captured late base**. Another fresh `0x67` sample is stored at the computed publication base plus `0x09`.

The remaining mutations before the final address capture occur in this order: the captured late base’s byte at `0x0d` receives the late byte source’s low byte; the saved third argument is stored at the late record base plus `0x54`; a separate word snapshot is taken at the computed publication base plus `0x14`; the late record base’s byte at `0x11` receives the late byte source’s low byte; and the computed publication base receives the captured late base’s low byte at `0x09`, then its full word at `0x44`.

Only afterward is the late record base plus `0x04` read. The three fixed-byte `0x67` rereads are distinct samples and need not equal one another.

### Final captures and invocation

The late-record `0x04` capture supplies the **final addressed base**. Halfword `0x65` is stored at twice that base.

The final invocation’s second argument is captured from the final addressed base plus `0x64`. The captured late base’s byte at `0x11` receives the separate computed-publication `0x14` snapshot’s low byte. Its word at `0x54` then receives decimal 100.

Only after the decimal-100 store is the fourth argument captured from the final addressed base plus `0x74`.

A word read at the late record base plus `0x64` supplies the **final destination base**. The late record base’s byte at `0x09` receives the final addressed base’s low byte. The saved second argument is stored at the final destination base plus `0x54`; the final destination base is then stored as a word at twice the saved second argument.

The final unresolved invocation receives:

| Position | Value |
|---|---|
| First | `0x72`. |
| Second | Saved final-addressed-base `0x64` capture. |
| Third | Earlier late-record `0x14` capture, saved before late mutations. |
| Fourth | Final-addressed-base `0x74` capture, taken after the decimal-100 store. |

Intervening writes do not convert saved arguments into rereads. A return is represented afterward, conditional on this invocation returning.

## Side effects

Direct side effects are the ordered mixed-width writes described above. Fixed byte destinations include `0x01`, `0x15`, `0x21`, `0x3a`, and `0x67`; fixed word destinations include `0x54` and `0x60`.

Dependencies may add side effects influenced by either explicit input. No dependency is assumed to preserve globals, memory, hidden state, address validity, or ownership.

No direct allocation or release operation is identified. This does not establish absence of dependency-mediated allocation, release, ownership transfer, or I/O. Address-like values have no established ownership or lifetime classification.

No synchronization, rollback, transaction, or explicit error translation is visible. Faults or nonreturning dependencies may leave partial mutation. Atomicity, purity, idempotence, reentrancy, and thread safety are not established. Representational order is not a hardware-bus or cross-thread visibility guarantee.

## Dependencies

F-2edf18c0cca0 is the only supplied opaque function identity. No resolved opaque IDs are available for its callees; their identities remain **documented_only** rather than receiving invented IDs.

Dependency roles comprise the incoming-control-derived initial invocation, continuation-derived preparation invocations, and final four-argument invocation.

Their contracts, hidden inputs, secondary results, preservation guarantees, failure behavior, termination, and nonlocal-exit conventions are unknown. In particular, forwarding both explicit inputs into the initial dependency establishes a possible downstream influence channel; it does not establish how that channel behaves.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Initial forwarding:** with additional incoming data word `0x18`, the initial invocation receives third argument `0x03`; its first two arguments retain the explicit inputs’ 32-bit patterns.
- **Input influence:** if the initial dependency behaves differently for different first or second arguments and changes state later dependencies observe, this contract permits different later addresses and mutations. It imposes no input-independence requirement.
- **Insufficient explicit inputs:** equal explicit inputs with different incoming machine state or dependency behavior need not produce equal memory traces.
- **Narrowing:** under the bit-vector model, left-shifting `0xAB123456` by eight and subsequently logically right-shifting by eight produces `0x00123456`.
- **Compact boundary:** a preparation word whose seven low bits are set produces compact value 508 and doubled base 1016, not compact value 511.
- **Early aliasing:** if compact value is `0x20`, doubled compact base is `0x40`, and initial large base is zero, the compact-value publication targets word `0x74`. Under ordinary stable memory, the immediately following initial-large-base `0x74` read obtains `0x20`.
- **Intermediate writes:** if the intermediate base’s `0x14` destination overlaps the following quadrupled-anchor `0x04` sample, that sample accounts for the intervening self-address store.
- **Fixed publication:** anchor `0x12345678` produces word `0x2468acf0` at fixed `0x54`, between the specified doubled-compact `0x14` stores.
- **Distinct late sources:** late byte source ending in `0xab` supplies byte `0xab` at the captured late base plus `0x0d` and late record base plus `0x11`. The later captured-late-base `0x11` write instead uses the separate computed-publication `0x14` snapshot.
- **Argument capture and failure:** later changes to the late record’s `0x14` do not change the saved third argument. If the decimal-100 store aliases the fourth-argument location, the subsequent capture reflects resulting memory under the applicable memory model. No rollback is promised after a later fault.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, hidden inputs, and secondary-result interfaces.
- Dependency identities, input-sensitive behavior, preservation, and termination.
- Exact downstream influence of either explicit input.
- Accuracy of represented boundaries and continuation-derived control targets.
- Application purpose, memory map, ownership, and lifetime.
- Byte order, alignment, alias relationships, atomicity, and concurrency.
- Signed arithmetic, pointer conversions, and excessive shift counts.
- Exact counted publication multiplicity, not enumerated here.
- Relative evaluation order within operations containing multiple reads.
- Fault handling, nonlocal exits, and return from the final invocation.

These limitations do not erase established access widths, capture points, or ordering, and do not justify replacing distinct accesses with final-state summaries.

## Evidence

Evidence is limited to the supplied static representation. Prior prose, comments, and reviewer feedback are not independent behavioral authority.

Established observations include unchanged forwarding of both explicit inputs into the first unresolved invocation, additional incoming-state dependence, width-sensitive transformations, addressed capture dependencies, mixed-width mutations, repeated publication, distinct byte rereads, and final argument-capture order.

No dependency contract establishes that the forwarded inputs are ignored or that dependency-accessible state is preserved. Consequently, insufficient information to determine later effects is not evidence that those effects are independent of the inputs.

Higher-level intent remains inferential. **No runtime tests have been performed.** Acceptance examples describe conditional static consequences, not demonstrated execution or verified memory mappings.
