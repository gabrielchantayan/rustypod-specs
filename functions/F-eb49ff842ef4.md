<!-- Trusted provenance: F-eb49ff842ef4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eb49ff842ef4

## Purpose

F-eb49ff842ef4 performs an ordered series of unresolved dependency invocations, transforms captured results, mutates computed-address and named-global storage, and finishes with an unresolved four-argument invocation.

No domain-level purpose is established. Repeated offsets indicate recurring access relationships, not a recovered object model. Constants resembling characters do not establish text output, formatting, or a protocol.

This contract distinguishes:

- **Established static evidence:** represented operations, explicit value conversions, access types, dependencies between values, and evaluation order.
- **[INFERENCE]:** possible interpretations that impose no behavioral requirements.
- **documented_only:** details not established here, including missing storage declarations and unresolved machine semantics.

Completion is conditional on every preceding invocation returning and every reached operation succeeding.

## Interface

### Explicit inputs

The represented interface accepts three uninterpreted 32-bit arguments.

| Argument | Established use |
|---|---|
| First | No explicit value use appears in the represented body. |
| Second | Forwarded unchanged as the initial invocation’s second argument. |
| Third | Forwarded unchanged as the initial invocation’s third argument. |

No input encoding, signedness, ownership, pointer interpretation, or admissible range is established. Absence of an explicit use does not establish invisibility through ambient machine state.

### Ambient inputs

Behavior additionally depends on:

- Two incoming machine-state quantities, shifted left by eight and five bits for the initial invocation.
- An incoming control-context quantity used to derive that invocation’s target.
- Primary, secondary, and represented 64-bit dependency results.
- Named globals and computed-address memory.
- An unresolved final target.

An invocation without displayed arguments is not established to have no ambient inputs.

### Outputs and completion

No explicit return value is established. Outputs consist of dependency interactions, memory effects, and the final invocation.

The final invocation receives, in order:

1. Numeric value `0x72`.
2. A 32-bit word captured from a late linked base at `+0x64`.
3. An earlier 32-bit word captured from the doubled indirect base at `+0x14`.
4. A later 32-bit word captured from the late linked base at `+0x74`.

These arguments use retained captures, not necessarily the fields’ contents when the target executes. A return is represented after this invocation. Its actual transfer mechanism is **documented_only**.

### Preconditions and ownership

Every reached target must support the actual calling convention and ambient state. Every reached memory operation requires accessible storage with the necessary permissions and target-supported alignment.

No allocation, release, reference-count operation, ownership transfer, or lifetime guarantee is identified. Address-like values need not identify allocated objects or disjoint storage. Dependencies must not be assumed to preserve globals, retain nothing, or own or release particular memory.

## Behavior

### Dependency interactions

The initial invocation receives the eight-bit-shifted ambient quantity, explicit arguments two and three, and the five-bit-shifted ambient quantity. Its primary result participates in later argument transformations.

A long straight-line invocation phase follows. No explicit caller-side conditional branch or loop governs the represented sequence. Dependencies can nevertheless branch, fault, fail to return, or transfer control elsewhere.

Established argument relationships include:

- Separate lower and upper 32-bit portions of represented 64-bit results.
- Shifted primary and secondary result channels.
- Unsigned right shifts and masked fields.
- Earlier captures retained across intervening invocations.
- Explicit zero arguments.
- Identical retained values supplied in multiple argument positions.
- Invocations whose displayed results are unused.

These invocations are interactions, not disposable calculations. Similar arguments do not establish equal target identities. The complete site-by-site invocation trace is **documented_only** in this contract.

### Width and storage rules

Explicit computed-address dereferences distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Explicit unsigned-byte reads yield values from zero through 255; subsequent conversion to a word preserves that range. Explicit byte destinations retain the assigned value’s low eight bits.

**Named-global accesses require a separate rule.** No declarations establishing their underlying storage types are supplied. A receiving 32-bit value, an explicitly narrowed assignment operand, or a suggestive symbol spelling does not independently establish a memory transaction’s width.

For every named global described below, the following remain **documented_only**:

- Underlying storage width and signedness.
- Read or write footprint.
- Storage-assignment conversions not explicitly represented.
- Alignment requirements and precise overlap with neighboring locations.

The represented evaluation order and explicit operand conversions remain established independently of those unknowns. This qualification applies to the globals associated with `0x01`, `0x05`, `0x15`, `0x21`, `0x3a`, `0x54`, `0x60`, `0x67`, `0xa9`, and the separate global supplying the later publication base.

Masks retain fields of several widths, including 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, 11, and one bit. Their placement before or after shifts matters.

Under a **32-bit bit-vector interpretation**, arithmetic retains the low 32 bits and left shifts discard bits above bit 31. Successive left shifts by 28 bits erase all information; so do a left shift by 31 followed by one by 30. These are conditional analytical consequences, not guarantees for overflowing signed arithmetic.

Actual address width, wrapping, byte order, and signed-shift behavior are **documented_only**.

### Opening direct mutations

The final combined dependency result supplies separate upper and lower words. Other retained results supply a shifted base, a scaled base, a stored quantity, and a compact index.

The opening access order establishes:

- A word store at the final upper word plus `0x14`.
- A byte store at the retained shifted base plus nine, using the final upper word’s low byte.
- A word store at 256 times the final lower word plus `0x54`.
- Another byte store at the same shifted-base-plus-nine destination, using a different retained quantity.
- A zero-word store at the scaled base plus `0x14`, followed by an unsigned-byte read at that base plus five.
- A zero-word store at twice the compact index plus `0x14`.
- A word store of the captured unsigned byte at the scaled base plus `0x34`.
- A fresh word read at the scaled base plus `0x14`.

The fresh word cannot unconditionally be replaced with zero: intervening computed destinations may overlap it.

The compact index derives from a dependency result shifted left eight bits, restricted to its low fifteen bits, and shifted right six bits. Under 32-bit bit-vector semantics, it is a multiple of four from zero through 508. Its doubled value is a multiple of eight from zero through 1016. These may denote low addresses, not offsets within an established object.

Another zero-word store to the doubled-index `+0x14` field precedes two repeated byte stores at its `+0x15` field.

Next, the global associated with `0x05` is evaluated and explicitly converted to an unsigned 32-bit quantity. An explicitly eight-bit-narrowed doubled-index value is assigned to the global associated with `0x01`. Only afterward is the captured `0x05` conversion used as the base for a byte store at `+0x15`.

The `0x05` conversion does not establish an eight-bit source or a result limited to 255. The `0x01` operand narrowing does not establish one-byte storage.

### Intermediate propagation and layout

Recurring explicit byte offsets include `+1`, `+5`, `+8`, `+9`, `+0x0d`, `+0x10`, `+0x11`, `+0x15`, and `+0x19`. Word offsets include `+4`, `+0x14`, `+0x20`, `+0x24`, `+0x34`, `+0x40`, `+0x44`, `+0x54`, `+0x64`, and `+0x74`.

These patterns do not establish structures or non-aliasing. For the same base, an explicit byte at `+0x15` lies within an explicit word beginning at `+0x14`. A word at `+0x10` covers an earlier explicit byte at that offset. These explicit-dereference footprint relationships do not establish any named global’s footprint.

Intermediate effects propagate captured words into further destinations, store bases into their own relative fields, and scale quantities by two, four, and eight. Repeated unsigned-byte reads at computed bases plus five are separate evaluations.

A word captured from the `0x05`-derived base’s `+0x54` field becomes an important scaling source. Its doubled value is assigned to the named global associated with `0x54`, between stores to the doubled-index `+0x14` field. The assignment expression is word-sized; the global’s storage width remains unknown.

Later, two repeated explicit byte stores precede assignment of an explicitly eight-bit-narrowed doubled-index value to the named global associated with `0x15`.

Further computed accesses use a fourfold-scaled version of the captured scaling source, indirect `+0x74` links, and unsigned-byte-derived addresses. Captured values must remain distinct from later reads even where addresses coincide.

### Reduction and publication

The following descriptive roles identify data relationships, not owned objects:

- **Unreduced quantity:** four times the captured scaling source.
- **Reduced quantity:** the unreduced quantity minus `0x96`.
- **Publication base:** four times the reduced quantity.
- **Indirect quantity:** a word obtained through a fresh unsigned-byte-derived `+0x74` access.
- **Doubled indirect base:** twice the indirect quantity.
- **Global-loaded base:** the 32-bit capture of a separate named global, obtained after the four publication-field stores below.

An explicit byte value `0x3a` is stored at four times the indirect quantity. The reduction occurs next, before an explicit halfword store of `0x3a` at eight times the indirect quantity and a word store of `0x3a` at four times that quantity plus `0x20`.

The reduction does not determine those three destinations. It does determine the publication base. Four word stores then target publication base plus `0x20`, with values:

1. `0x20`.
2. `0x2f`.
3. A freshly read unsigned byte from publication base plus four, converted to a word.
4. `0x20`.

The unsigned-byte read occurs between the second and third stores and observes memory at that point.

The separate named global is then captured into a 32-bit signed quantity used as the global-loaded base. This receiving width does not establish the underlying global-read width. The named global associated with `0x60` is assigned `0x20` before repeated publication begins; no word-sized global store is independently established.

Each publication group performs, in order:

- A word store whose value is four times the indirect quantity.
- A byte store at global-loaded base plus `0x19`, using the publication base’s retained low byte.
- A byte store at publication base plus `0x11`, using the global-loaded base’s retained low byte.
- A word store at global-loaded base plus `0x34`.

The first group uses eight times the earlier scaling source for its first destination base and final stored value. Subsequent groups use eight times the reduced quantity instead. Each first destination adds `0x54`.

The global-loaded base is not refreshed between groups. Order and multiplicity matter where writes are observable. The numerical repetition count is **documented_only** here; grouping does not authorize collapsing repeated writes.

### Late captures and named-global reevaluations

After publication, the named global associated with `0xa9` is evaluated and captured as a 32-bit value. This establishes the capture width, not a four-byte memory read or an unaligned word access.

A separate explicit word is captured from four times the indirect quantity plus `0x74`.

The named global associated with `0x3a` is then assigned an expression formed by first converting the reduced quantity to an eight-bit character value, multiplying that character value by eight, and adding `0x30`. Character signedness and the destination declaration are unavailable. Therefore neither the expression’s interpretation as an unsigned byte nor final truncation to one-byte storage is established.

Words are next captured from doubled indirect base plus `0x14` and publication base plus four. Subsequent explicit mutations include byte value `0x6c` at publication base plus eight and a word self-base store at doubled indirect base plus `0x54`.

The `0xa9` capture is explicitly narrowed to eight bits and assigned to the named global associated with `0x67`. That assignment does not establish an eight-bit global declaration.

Three later evaluations of `0x67` are distinct:

| Evaluation | Consumer | Established timing |
|---|---|---|
| First | Assignment to the named global associated with `0x21` | After a word read at doubled indirect base plus `0x44`. |
| Second | Explicit byte store at publication base plus nine | After intervening mutations, the variable-count shifted-byte store, a publication-base `+0x40` read, and captured-word publication. |
| Third | Another explicit byte store at publication base plus nine | After a byte store at doubled indirect base plus nine, publication of the `0xa9` capture at publication base plus `0x44`, and a publication-base `+0x54` word read. |

The first consumer is a named-global assignment with unresolved destination conversion and footprint. The second and third consumers have explicit eight-bit destinations. None is specified as reuse of the original assignment operand or a preceding evaluation. Equal values are not guaranteed.

The shifted-byte store uses a signed word read from doubled indirect base plus `0x44`, shifted right by the publication base’s low byte. No restriction to counts below 32 is visible. Negative operands and excessive counts remain **documented_only**.

### Final mutations and invocation

The earlier doubled-indirect-base `+0x14` capture is restored to that base’s `+0x54` field after the intervening self-base store. Restoration need not change the value.

Other late relationships include:

- The captured publication-base `+4` word is stored at global-loaded base plus `0x74`.
- A fresh publication-base `+0x40` word is stored at publication base plus `0x10`.
- A publication-base `+0x54` word supplies a base for subsequent byte and word stores.
- The indirect `+0x74` capture supplies later byte values.
- A publication-base `+0x14` capture supplies another later byte value.
- A word read at doubled indirect base plus four supplies the late linked base.

An explicit halfword value `0x65` is stored at twice the linked base. Its `+0x64` word is captured before a subsequent byte mutation and word store of 100 through the publication-derived base. Its `+0x74` word is captured afterward.

A later word read at doubled indirect base plus `0x64` supplies another destination base. Before the final invocation, that base’s `+0x54` field receives the linked-base `+0x64` capture. A word at twice that captured value receives the newly loaded destination base.

These effects are incremental, not atomic state replacement.

## Side effects

### Named-global effects

Every underlying access width, signedness, and footprint in this table is **documented_only**.

| Associated location | Established evaluation or assignment |
|---|---|
| `0x01` | Assignment with an explicitly eight-bit-narrowed doubled-index operand. |
| `0x05` | Evaluation followed by explicit unsigned 32-bit conversion. |
| `0x15` | Assignment with an explicitly eight-bit-narrowed doubled-index operand. |
| `0x21` | Assignment consuming the first fresh `0x67` evaluation; no explicit byte narrowing at this assignment. |
| `0x3a` | Assignment of the character-narrowing, multiply-by-eight, add-`0x30` expression. |
| `0x54` | Assignment of a captured signed quantity shifted left one bit. |
| `0x60` | Assignment of `0x20`. |
| `0x67` | Assignment with an explicitly eight-bit-narrowed operand, followed by three distinct evaluations. |
| `0xa9` | Evaluation captured into a 32-bit value. |
| Separate publication global | Evaluation captured into a signed 32-bit base. |

Named storage must not automatically be modeled as disjoint variables. Computed accesses may overlap it, but specific overlap and alignment claims require the missing declarations and target memory model.

Dependencies can add unresolved effects. No validation, synchronization, rollback, retry, cleanup, diagnostic, or failure-result conversion is established. Faults or nonreturning dependencies may leave earlier effects intact.

## Dependencies

Opaque references identify roles, not resolved target identities:

- **F-unknown-01:** initial invocation with four displayed arguments.
- **F-unknown-02:** final invocation with the four arguments specified under Interface.
- **F-unknown-03:** collective reference for the remaining unresolved invocation sites, not a claim that they share a target.

No equality or inequality between targets is established. No dependency is identified as an allocator, destructor, formatter, validator, or state-preserving accessor.

## Acceptance examples

These are conditional static criteria, not runtime results.

1. **Input forwarding.** If the initial invocation is reached, explicit arguments two and three occupy positions two and three unchanged.

2. **Unsigned-byte propagation.** An explicit unsigned-byte read yielding `0xff` contributes word value 255. This does not characterize any undeclared named-global read.

3. **Wider global conversion.** If metadata establishes an unsigned 16-bit `0x05` global holding `0x1234`, its unsigned 32-bit conversion yields `0x1234`. Under nonwrapping address addition, its subsequent `+0x15` byte destination is `0x1249`.

4. **Narrow operand, wider storage.** An eight-bit operand assigned to `0x67` does not justify accepting an implementation that always performs a one-byte store. Acceptance requires the actual global declaration and its assignment semantics.

5. **Capture versus load width.** Capturing `0xa9` into 32 bits does not alone justify a four-byte read or an unaligned-word-access requirement.

6. **Reduction destination.** With unreduced quantity `0x100`, the reduced quantity is `0x6a` and publication base is `0x1a8`. The four publication-field word stores target `0x1c8`; their third value comes from the intervening unsigned-byte read at `0x1ac`.

7. **Fresh global evaluations.** If metadata establishes one-byte storage at `0x67`, ordinary coherent memory, and doubled indirect base `0x5e`, the intervening explicit `+9` byte store targets `0x67`. If it changes the stored value, the third evaluation observes that change. Without those prerequisites, the footprint and resulting value remain unresolved.

8. **Character-expression assignment.** If the narrowed character value is one, the expression supplied to `0x3a` is 56. If metadata establishes wider integer storage, that assignment must not be described as an inherently one-byte transaction.

9. **Equal restoration.** If the restoration capture equals the doubled indirect base, self-publication and restoration may write equal values while remaining separate ordered operations.

10. **Partial execution.** A nonreturning dependency or faulting access prevents guarantees about later operations. No rollback is promised.

## Uncertainties

The following remain **documented_only**:

- Dependency identities, complete invocation trace, calling conventions, and ambient-state relationships.
- Numerical publication repetition count within this contract.
- All named-global declarations, access widths, signedness, footprints, and unresolved assignment conversions.
- Character signedness, byte order, address width, alignment support, overflow, wrapping, and signed-shift semantics.
- Memory validity, aliasing permissions, concurrency, reentrancy, and device-memory behavior.
- Domain layouts, ownership, lifetimes, fault handling, and final transfer mechanics.

[INFERENCE] Record manipulation or character-oriented publication are possible interpretations, not established requirements.

## Evidence

The supplied static representation supports explicit computed-dereference widths, represented value conversions, captures, arithmetic relationships, and ordered interactions.

For named globals, it supports evaluation and assignment expressions but supplies no underlying declarations. Receiving-value widths and narrowed operands do not fill that evidentiary gap.

Prior prose, reviewer feedback, and embedded comments are not independent behavioral evidence. No dependency bodies, target architecture specification, memory map, or supporting global type metadata were supplied. No runtime tests have been performed. Acceptance examples are analytical consequences of their stated assumptions.
