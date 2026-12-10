<!-- Trusted provenance: F-12a544e3eafa; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-12a544e3eafa

## Purpose

F-12a544e3eafa performs an ordered sequence of unresolved indirect calls, transforms values obtained through those calls, mutates computed-address and fixed-address state, and reaches a final unresolved four-argument interaction.

**Established static evidence:** The supplied representation exposes three 32-bit input slots, no declared return value, mixed-width memory accesses, overlapping destinations, repeated stores, and dependencies between earlier reads and later addresses.

**Inferred intent:** Masks, shifts, scaled addresses, and reciprocal-looking stores suggest manipulation of encoded state. They do not establish an application domain, record type, collection, or success condition.

This contract describes represented behavioral constraints, not a recovered high-level algorithm. Where the supplied material does not establish a dependency contract, storage declaration, or platform rule, that behavior remains **documented_only**.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First slot | 32 bits | No explicit expression in the body consumes it. |
| Second slot | 32 bits | No explicit expression in the body consumes it. |
| Third slot | Unsigned 32 bits | Supplies logical right shifts by two and three bits to early calls. The right-shift-by-three result also supplies a later left shift by ten. |

The first two inputs are not established as addresses, lengths, flags, or handles. Their absence from explicit expressions does not establish irrelevance to machine-level state consumed by unresolved calls.

The third input is not directly dereferenced. No explicit validation restricts its range.

### Implicit inputs

Execution additionally depends on:

- Incoming return-link state used to form the first call target.
- Other unresolved indirect targets formed using embedded references and a fixed displacement.
- Primary results, represented 64-bit combined results, and secondary result channels.
- Memory reached through result-derived addresses and subsequent loads.
- Fixed-address state, including reads at `0x05` and `0xa9`.
- A stored global base captured before the fixed word assignment at `0x60`.
- The unresolved terminal target.

These dependencies are part of the effective interface. No guarantee that unknown callees preserve globals, memory, or secondary result channels is established.

### Outputs and completion

There is no declared return value. Outputs comprise call interactions and memory effects.

The terminal interaction has four represented arguments:

1. `0x72`;
2. a late loaded 32-bit value;
3. a 32-bit word captured earlier from a computed address;
4. another late loaded 32-bit word.

A return follows in the supplied representation. Normal completion requires all preceding calls and accesses to complete and the terminal target to return. There is no established success code, error code, output-buffer convention, or recovery protocol.

### Preconditions and ownership

Normal execution requires executable reached targets and accessible storage for every reached access, at its actual width and required alignment. No sufficient precondition expressible solely through the three explicit inputs is established.

No allocation, release, retain, or ownership transfer is identified. Passing an address-like value to an unresolved target does not establish borrowing, ownership, retention, or release.

## Behavior

### Ordering and arithmetic model

The represented order of calls and memory effects is significant. A loaded value is a captured value; a later load from the same address is a separate observation. Computed destinations may alias fixed state or other computed destinations.

Widths are distinguished as follows:

- Bytes occupy eight bits.
- Halfwords occupy 16 bits.
- Words occupy 32 bits.
- Combined call results are represented as 64 bits.
- Unsigned right shifts are logical.
- Narrow byte stores retain the low eight bits.
- Explicit unsigned conversions of byte loads produce zero-extended 32-bit values.
- Extraction from a 64-bit result occurs before subsequent narrowing.

Unsigned 32-bit calculations discard bits beyond their width. Several other shifts, multiplications, and address calculations are represented using signed 32-bit quantities. Their overflow and address-wrap behavior are not established by the supplied material. Bit-vector examples below are conditional on that interpretation rather than assertions of portable signed arithmetic.

### Indirect-call phase

A long straight-line sequence of indirect calls precedes the first explicit data-memory store. Calls show between zero and four explicit argument positions, but those displayed counts are not established as complete machine-level signatures.

The sequence carries information through:

- Earlier primary results.
- Lower words shifted left, commonly by eight bits.
- Upper words of represented combined results.
- Masks selecting low 24-bit and smaller fields.
- Logical right shifts and further scaled fields.
- Explicit zeros.
- Secondary result channels with unresolved producing interfaces.

Calls whose results are unused still occur and may have effects. This phase cannot be replaced by a pure numerical mapping without additional dependency contracts.

For the third explicit input, the right-shift-by-two argument occurs before the right-shift-by-three argument. The latter appears alongside transformed portions of a preceding combined result. Its left-shift-by-ten use occurs subsequently.

Representative field relationships include:

| Transformation | Retained information |
|---|---|
| Low 24 bits, shifted right by 20 | Original bits 20–23; range 0–15 |
| Low 24 bits, shifted right by 14 | Original bits 14–23; range 0–1023 |
| Low 24 bits, shifted right by 19 | Original bits 19–23; range 0–31 |
| Unsigned 64-bit shift right by 34 | Original bits 34–63 |
| Unsigned 64-bit shift right by 36 | Original bits 36–63 |
| Unsigned 64-bit shift right by 44 | Original bits 44–63 |

No explicit conditional branch or loop governs this phase in the supplied body. Dependencies may nevertheless branch, repeat, fail, or never return.

### Entry into direct mutation

Near the end of the call phase, a small field is formed by shifting a call result left by eight, masking with `0x7fff`, and logically shifting right by six. Under a 32-bit bit-vector interpretation, this field is a multiple of four from zero through 508. Its doubled value is a multiple of eight from zero through 1016.

Other retained values include a call result scaled by \(2^{25}\), a separate result shifted left by eight, and the upper and lower words of the final combined result. These are address operands or store sources, not established pointer types.

The first direct mutation has these ordering constraints:

- A retained 32-bit derived value is stored at the final upper-word value plus `0x14`.
- Its associated offset-nine byte destination first receives the low byte of that upper word.
- A word destination formed from the final lower word scaled by 256, plus `0x54`, receives the separately scaled call result.
- The offset-nine byte destination is overwritten with the low byte of the retained derived value.
- The large scaled base plus `0x14` receives a zero word.
- A byte is captured from that large base plus five.
- The doubled small-field base plus `0x14` receives a zero word.
- The captured byte is stored, zero-extended, at the large base plus `0x34`.
- A word is read from the large base plus `0x14`.

The final read is not unconditionally zero: intervening destinations may overlap it. Another zero-word store through the doubled small-field base follows, then two byte stores at that base plus `0x15`, both narrowing the captured word.

### Early fixed-state dependencies

The read at fixed address `0x05` occurs after those duplicate byte stores and before the fixed byte assignment at `0x01`.

Its value is converted to an unsigned 32-bit quantity and retained as an address base. The supplied excerpt does not furnish the fixed symbol’s declaration; the conversion width is established, while its underlying storage width remains **documented_only**.

The early fixed-address interactions are interleaved with computed accesses:

| Fixed interaction | Value dependency and ordering |
|---|---|
| Read at `0x05` | Captured and converted to unsigned 32 bits before the following fixed byte write and accesses through the captured base. |
| Byte write at `0x01` | Receives the low byte of the doubled small-field base. |
| Word write at `0x54` | Receives a word loaded earlier through the captured `0x05`-derived base, shifted left by one. |
| Byte write at `0x15` | Later receives the low byte of the doubled small-field base, after further computed writes. |

Immediately after the `0x01` assignment, the captured `0x05`-derived base is used for a byte store at offset `0x15`, narrowing the small field. Other computed stores follow before a word is read at that captured base plus `0x54`. That word is retained even though its source location is then overwritten with an earlier captured word.

Subsequent computed operations use the retained word as a base and as the source of scaled values. Before the fixed word write at `0x54`, these operations include self-referential word writes, byte writes at offset nine, and writes through bases loaded from offset `0x74`.

After fixed `0x54` receives the left-shifted retained word, computed word stores at the doubled small-field base plus `0x14` write the unshifted retained word. Two later byte stores at that base plus `0x15` receive the low byte of four times the retained word. Only then does fixed byte `0x15` receive the narrowed doubled small-field base.

All these interactions precede the later global-base capture and fixed word assignment at `0x60`. Neither the `0x05` read nor the fixed writes may be moved wholesale into a separate initialization phase without changing the represented ordering.

### Computed-address update region

Further accesses use loaded words, zero-extended bytes, and quantities scaled by two, four, and eight. A zero-extended byte can itself become the base of a word read at offset `0x74`.

Represented offsets include:

| Access width | Offsets |
|---|---|
| Byte | `0x01`, `0x05`, `0x09`, `0x0d`, `0x11`, `0x15`, `0x19` |
| Word | `0x04`, `0x14`, `0x24`, `0x34`, `0x44`, `0x54`, `0x64`, `0x74` |

These are access offsets, not a proven record layout. For example, a byte at offset `0x15` overlaps a word beginning at `0x14`. Byte order determines its contribution to a later word value.

The region includes repeated identical-looking stores, stores of low bytes of address-like values, and words written through bases obtained from preceding reads. No null, bounds, alignment, or cycle checks are shown. The reciprocal appearance of some writes does not establish a maintained link invariant.

### Constants, global capture, and repeated writes

A later group writes `0x3a` as:

- A byte at four times a loaded quantity.
- A halfword at eight times that quantity.
- A word at the first destination plus `0x20`.

Separately, a derived quantity is reduced by decimal 150 and then scaled by four. At that resulting base plus `0x20`, the ordered word values are `0x20`, `0x2f`, a zero-extended byte read from the base plus four, and `0x20` again.

**The global-derived base is loaded next, before fixed word address `0x60` is assigned `0x20`.** Later writes use this captured base; the representation does not reload it after the fixed assignment.

The repeated-write region preserves this within-group order:

1. A computed word store at offset `0x54`.
2. A byte store at the captured global base plus `0x19`.
3. A byte store at another computed base plus `0x11`.
4. A word store at the captured global base plus `0x34`.

The two byte sources are narrowed derived bases. The first group uses a different scaled base for both its first destination and final word value than subsequent groups use. Later groups repeat the adjusted-base form.

The repetition is explicit, not evidence of a collection length or runtime loop. Its exact independently validated multiplicity remains **documented_only**.

### Final fixed-state reads and propagation

After the repeated groups, **the word at fixed address `0xa9` is captured first**. A computed-address word read at offset `0x74` follows. Only afterward does fixed byte `0x3a` receive the low byte of the adjusted quantity scaled by eight and increased by `0x30`.

Two more computed words are captured: one from a working paired base plus `0x14`, and another from the working base plus four. The former supplies the third terminal argument.

Computed byte and word writes then precede the assignment of the captured `0xa9` word’s low byte to fixed byte `0x67`. The next computed operation reads a word at the paired base plus `0x44`. Fixed byte `0x21` is then assigned from **a read of `0x67`**, not directly from the captured word.

Two later byte stores at the working base plus nine also obtain their values through **separate reads of `0x67`**:

- The first occurs after additional computed word and byte writes.
- More computed writes intervene, including a byte store through the paired base and a word store of the captured `0xa9` value.
- A computed word is read at the working base plus `0x54`.
- The second offset-nine byte store reads `0x67` again.

Those intervening computed destinations may alias `0x67`. Consequently, neither later byte source is unconditionally the captured word’s low byte. The captured word itself remains available separately and is used for a word store; memory rereads and captured-value reuse are distinct dependencies.

### Final mutations and terminal interaction

Other final effects include:

- A byte store of `0x6c`.
- A byte store derived from a loaded word shifted right by a count from the low eight bits of a computed base.
- A word read at offset `0x40`, later stored at offset `0x10`, overlapping an earlier byte store there.
- A halfword store of `0x65` at twice a late loaded base.
- A word store of decimal 100.
- Further byte stores narrowing loaded or captured words.
- Reciprocal-looking word writes through late loaded bases.

The variable right shift operates on a quantity represented as signed 32-bit. Its result for negative operands, and its behavior for counts of 32 or greater, are not established as portable rules.

The second terminal argument is loaded from offset `0x64` of a late base. The fourth is subsequently loaded from that base plus `0x74`; intervening effects must be respected. The third remains the earlier captured word from the paired base plus `0x14`, not the captured fixed word from `0xa9`.

## Side effects

Direct effects include byte, halfword, and word writes to computed addresses and fixed state. Explicit fixed destinations include byte addresses `0x01`, `0x15`, `0x21`, `0x3a`, and `0x67`, and word addresses `0x54` and `0x60`. Fixed reads at `0x05`, `0x67`, and `0xa9` are meaningful data dependencies.

These low addresses are not proof of valid ordinary process storage. A specialized memory model or incomplete recovery could explain them, but neither explanation is established.

Indirect effects include all behavior of unresolved calls. No preservation guarantee limits their effects before later direct reads.

There is no established transaction, rollback, synchronization, or atomic publication boundary. Earlier effects may remain if execution fails. Repeated stores and intervening reads must not be collapsed merely because a final-memory image appears unchanged. Access atomicity, device semantics, concurrency, and fault visibility remain environment-dependent.

## Dependencies

Only F-12a544e3eafa has a supplied opaque function ID. No additional function IDs or callable identities are invented.

| Boundary | Established interaction | Unresolved contract |
|---|---|---|
| Entry-derived indirect target | First represented call | Signature, result convention, effects |
| Intermediate indirect targets | Ordered calls consuming transformed values and result channels | Identity, preservation, ownership, failures |
| Fixed-address storage | Reads and mixed-width writes, including separate `0x67` observations | Validity, declarations, byte order |
| Stored global base | Captured before the `0x60` assignment | Provenance, lifetime, ownership |
| Terminal indirect target | Four represented arguments beginning with `0x72` | Meaning, effects, return behavior |

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Input boundaries.** Third-input values seven and eight produce right-shift-by-two arguments one and two, and right-shift-by-three arguments zero and one. `0xffffffff` produces `0x3fffffff` and `0x1fffffff`.

2. **Width-sensitive shift.** Under unsigned 32-bit arithmetic, shifting `0x1fffffff` left by ten produces `0xfffffc00`, not an unbounded integer.

3. **Small field.** A relevant call result of `0x7f` produces field 508 and doubled base 1016. A result of `0x80` produces zero.

4. **Fixed-input capture.** If the `0x05` read converts to `0x20`, the subsequent base-relative byte store is at `0x35` and the word read at offset `0x54` is at `0x74`. Later changes to `0x05` do not themselves replace the captured base.

5. **Early fixed writes.** If the doubled small-field base is `0x108`, fixed byte `0x01`, and later fixed byte `0x15`, each receive `0x08`. If the retained loaded word is three, fixed word `0x54` receives six. These writes retain their intervening computed accesses.

6. **Global-read ordering.** The stored global base is observed before the word assignment at `0x60`. If their storage overlaps, the repeated region uses the pre-assignment captured base.

7. **Captured fixed word.** If `0xa9` yields `0x123456ab`, the later assignment to `0x67` writes `0xab`, regardless of subsequent changes to `0xa9`. Capture precedes the following computed word read and fixed `0x3a` write.

8. **Separate fixed-byte observations.** If an intervening computed store changes `0x67` to `0xcd` before a later read, the corresponding offset-nine store uses `0xcd`, not unconditionally `0xab`. Each subsequent read must account for intervening aliases independently.

9. **Unsigned byte conversion.** An explicitly unsigned conversion of a loaded byte `0xff` produces word `0x000000ff`.

10. **Terminal boundary.** Reaching the terminal target establishes first argument `0x72` and the specified captured-versus-loaded argument dependencies. It does not establish success or return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and semantic record types.
- Indirect target identities and complete signatures.
- Combined-result and secondary-channel conventions.
- Underlying declaration width of the fixed input at `0x05`.
- Byte order, alignment requirements, and low-address memory validity.
- Signed overflow, address wrapping, negative right shifts, and oversized shift counts.
- Address ownership and lifetime.
- Exact independently validated repetition count.
- Completeness of represented control flow.
- Terminal return behavior, error reporting, and recovery.

No runtime tests have been performed.

## Evidence

This contract is based solely on the supplied static representation. The prior draft and reviewer feedback are not independent behavioral evidence.

Established constraints derive from represented widths, argument dataflow, masks, shifts, access offsets, constants, and ordering. In particular, the representation places the `0x05` capture before fixed `0x01`, the early fixed writes before global capture, global capture before fixed `0x60`, and fixed `0xa9` capture before the following computed read and fixed `0x3a` assignment. It also shows distinct later reads of `0x67`.

The supplied material indicates overlapping global storage and an unresolved final control transfer. These limitations do not authorize guessed layouts, dependency guarantees, or missing behavior. No runtime trace, dependency bodies, external layout definition, or execution evidence was available.
