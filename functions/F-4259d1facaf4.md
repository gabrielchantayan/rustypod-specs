<!-- Trusted provenance: F-4259d1facaf4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4259d1facaf4

## Purpose

F-4259d1facaf4 performs a long sequence of indirect dependency invocations, followed by mixed-width memory mutations and a final indirect transfer represented as a call.

The static evidence does not establish a higher-level purpose. Character-like constants, recurring offsets, and self-referential numeric stores do not establish formatting, serialization, allocation, or collection-management semantics.

This contract distinguishes:

- **Established static evidence:** represented widths, conversions, access ordering, arithmetic relationships, and captured-value dependencies.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** unresolved semantics and expressly unspecified trace details.

The intervening call trace and parts of the dynamic-memory trace are summarized rather than exhaustively specified. This document therefore does not define a complete executable replacement. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First argument | 32 bits, represented as signed | Passed unchanged to the entry dependency and used to derive shifted arguments. |
| Second argument | 32 uninterpreted bits | Passed unchanged to the entry dependency. |

Neither argument is established as a pointer, length, owned object, enumeration, or handle.

The first derived argument is the first input shifted left six positions. The fourth invocation receives that saved quantity shifted left another eight positions.

### Implicit inputs

Execution also depends on incoming control-address state, an incoming register value used without a represented initialization, dependency results, secondary register results, and fixed-address and computed-address memory.

Consequently, the two explicit arguments do not independently determine the function’s effects.

A particular fixed input is obtained from storage associated with address 0x05 and converted to an **unsigned 32-bit value**. The declaration of that source storage is absent. Its source access width, signedness, and extension behavior are **documented_only**. The destination conversion does not establish an unsigned byte load.

### Outputs and completion

There is no explicit return value. Observable outputs consist of dependency invocations, direct memory effects, and the final transfer.

A return follows the final represented call. Completion through that return requires the final dependency to return. No success code, failure code, exception contract, recovery path, or completion flag is established.

Every requirement below is conditional on execution reaching the relevant operation. A fault or non-returning dependency can leave only a prefix of the effects completed.

### Preconditions and ownership

Each reached control target must support execution. Each reached memory location must support its represented access, including its width and any environment-specific alignment requirements. No entry checks establish validity, null handling, bounds, or available storage.

For the source associated with 0x05, the required access extent cannot be determined without its declaration or equivalent authoritative type information.

Small numeric addresses must not automatically be rejected as invalid pointers or reinterpreted as symbolic objects.

Ownership and lifetime are **documented_only**. No direct allocation or release is established. Dependencies are not assumed to preserve globals, retain or release memory, or keep subsequently accessed storage alive.

## Behavior

### Dependency invocation boundary

The opaque dependency IDs below identify document-local roles, not verified concrete targets.

The first four invocations occur in this order:

1. F-D001 receives the first input, second input, and six-position-shifted first input.
2. F-D002 has no displayed arguments.
3. F-D003 has no displayed arguments.
4. F-D004 receives the saved shifted input shifted left eight more positions.

The entry target is resolved using incoming control-address state plus 0xFFE. Concrete target identity and target-address arithmetic semantics remain unresolved.

**documented_only — intervening call trace:** From the fifth invocation through the terminal producer F-D005, this contract does not enumerate every invocation, target-resolution step, argument position, result binding, secondary-result producer, or saved-result dependency.

Established recurring forms within that interval include:

- Shifted 32-bit scalar results.
- Low and high 32-bit portions of represented 64-bit results.
- Literal zero arguments and older saved results.
- Secondary register results.
- Full-width unsigned right shifts by 34, 36, or 44 positions before narrowing.
- Masks retaining fields of 24, 22, 21, 20, 19, 18, 17, 14, 13, 12, and 11 bits.

An early invocation receives three shifted forms of a returned scalar together with a ten-position-shifted incoming register value.

No explicit branch or loop is represented in this invocation phase. This does not establish dependency termination or success. An invocation with no displayed arguments is not established as a no-op.

F-D005 is the final no-displayed-argument producer immediately before direct memory mutation. Its represented 64-bit result supplies low and high 32-bit portions.

### Widths and arithmetic

Explicitly typed direct accesses distinguish bytes, halfwords, and words: 8, 16, and 32 bits respectively. Represented combined results can contain 64 bits.

Byte stores retain the low eight bits. Explicit unsigned byte loads used as wider values are zero-extended. **This rule does not characterize the undeclared source associated with 0x05.** For that source, only conversion of its value to unsigned 32 bits is established.

High-half extraction from a 64-bit result is distinct from shifting its low word. Mask placement is significant.

Examples involving signed left shifts, multiplication, and address wrapping use a conditional **32-bit truncating target interpretation**, not a claim of portable signed-overflow semantics. Under that interpretation, discarded bits remain discarded; successive left shifts totaling at least 32 positions yield zero.

One late scalar is shifted left eight positions, masked to its low 15 bits, then shifted logically right six positions. The resulting **bounded quantity** ranges from 0 through 508 in multiples of four. Its double ranges from 0 through 1016 in multiples of eight.

### Initial direct-memory effects

The following descriptive quantities identify saved values, not object types:

- **Scaled-result base:** a saved scalar multiplied by \(2^{25}\).
- **Shifted-result base:** another saved value shifted left 25 positions.
- **Saved eight-shift value:** another scalar shifted left eight positions.
- **Bounded doubled base:** twice the bounded quantity.
- **Terminal halves:** the low and high 32-bit portions returned by F-D005.

Their complete producer bindings remain within the unspecified call interval.

The initial effects have this ordering:

- A word at terminal-high-half plus 0x14 receives the shifted-result base.
- A byte at shifted-result-base plus 9 receives the terminal high half’s low byte.
- A word at terminal-low-half multiplied by 256, plus 0x54, receives the scaled-result base.
- The earlier offset-9 byte then receives the shifted-result base’s low byte.

Next, a word at scaled-result-base plus 0x14 is cleared, and an unsigned byte is read at scaled-result-base plus 5. A word clear at bounded-doubled-base plus 0x14 precedes publication of that widened byte at scaled-result-base plus 0x34.

The word at scaled-result-base plus 0x14 is then read. Another clear of the bounded-base word follows, followed by two identical byte stores at bounded-doubled-base plus 0x15 using the captured word’s low byte.

A read after a clear remains a represented read. Potential overlap among intervening accesses prevents assuming its result without an applicable memory interpretation.

### Fixed storage and the converted fixed input

Fixed and computed addresses occupy the same potentially overlapping address space. Symbolic storage names do not establish disjointness.

These landmarks are chronological, but not necessarily adjacent; dynamic accesses intervene.

| Landmark | Established behavior |
|---|---|
| Converted fixed input | The value of storage associated with **0x05** is obtained and converted to **unsigned 32 bits**, before a **byte store at 0x01**. The source declaration, access width, signedness, and extension behavior are **documented_only**. The converted value is saved as a numeric base. |
| Fixed byte at 0x01 | Receives the low byte of the bounded doubled base. It does not retroactively change the captured converted input. |
| Fixed word publication | A **32-bit store at 0x54** receives twice the captured link described below. It follows an initial store to bounded-doubled-base plus 0x14 and precedes later stores to that computed word destination. |
| Fixed byte publication | A **byte store at 0x15** receives the bounded doubled base’s low byte. Before it, two byte stores at bounded-doubled-base plus 0x15 receive the low byte of four times the captured link. |
| Repetition-base capture | A **32-bit word read at 0x087FBBBC** follows the work-base-plus-0x20 write sequence described below. It precedes the **32-bit store of 0x20 at 0x60** and the repeated region. |
| Post-repetition capture | A **32-bit read at 0xA9** follows the repeated region and precedes the fixed byte stores at 0x3A, 0x67, and 0x21. |
| Post-repetition publications | A byte is written at **0x3A**, later at **0x67**, and then the byte at 0x67 is read for a byte store at **0x21**. The 0x67 store uses the saved 0xA9 word’s low byte. |
| Later fresh reads | After intervening dynamic mutations, the byte at **0x67** is read twice more, separately, for two stores to the same computed offset-9 byte destination. |

Call the saved unsigned 32-bit conversion result from 0x05 the **converted fixed-input base**. It is not established to lie between 0 and 255.

The **captured link** is a 32-bit word loaded at converted-fixed-input-base plus 0x54. This follows a byte store at that base plus 0x15 and other dynamic effects. The loaded link is captured before its source is overwritten. The later fixed store at 0x54 uses twice the captured link, not a new load.

Nothing establishes that the converted base was obtained by reading exactly one byte or by zero-extending an 8-bit source.

The word captured at 0x087FBBBC becomes the **repetition base**. Later uses retain that numeric value even if writes overlap its original source. Conversely, its initial read cannot be moved before preceding dependencies or dynamic mutations on an assumption that the storage is constant.

### Dynamic layout and literal effects

Representative byte offsets include 1, 4, 5, 8, 9, 0x0D, 0x10, 0x11, 0x15, and 0x19. Representative word offsets include 4, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. Halfword destinations include scaled loaded values.

These fragments do not establish a single structure, array, or valid object extent.

Dynamic effects include self-referential numeric stores, word clears, widened byte publications, captures before source overwrite, and scaling loaded values by two, four, or eight. Some address-producing expressions contain multiple represented reads; no universal read-once rule is established.

Define:

- **Adjusted coordinate:** four times the captured link, minus 0x96.
- **Work base:** four times the adjusted coordinate.
- **Colon-link value:** a later word loaded through offset 0x74 from an explicitly unsigned-byte-derived base.
- **Doubled colon base:** twice the colon-link value.

The explicitly byte-derived base used for the colon-link load is distinct from the converted fixed-input base.

The colon-link value supplies three literal effects in order:

- A byte value of 0x3A at four times the colon-link value.
- A halfword value of 0x3A at eight times that value.
- A word value of 0x3A at four times that value plus 0x20.

At work-base plus 0x20, word publications occur in the order 0x20, 0x2F, a freshly loaded unsigned byte from work-base plus 4 widened to 32 bits, then 0x20 again. The byte read occurs after the first two stores.

### Repeated-store region

The repeated region reuses saved bases rather than advancing through successive collection elements.

Its recurring access order is:

- A byte store at repetition-base plus 0x19.
- A byte store at work-base plus 0x11.
- A word store at repetition-base plus 0x34.
- A word store at eight-times-adjusted-coordinate plus 0x54.

The first byte receives the work base’s low byte; the second receives the repetition base’s low byte. The recurring offset-0x54 word receives four times the colon-link value.

The initial offset-0x34 word publication uses eight times the captured link; later repetitions use eight times the adjusted coordinate. A preceding word store at eight-times-captured-link plus 0x54 also receives four times the colon-link value.

The region ends with a partial group before the 0xA9 read. Exact repetition cardinality is **documented_only** in this contract. The repeated region is not specified as a single final-state assignment.

### Post-repetition captures and fresh reads

The read at 0xA9 precedes a word read at four-times-colon-link plus 0x74, which precedes the byte store at 0x3A. That byte receives the low eight bits of eight-times-adjusted-coordinate plus 0x30.

Captures at doubled-colon-base plus 0x14 and work-base plus 4, together with further dynamic mutations, precede the 0x67 store.

After that store, a word at doubled-colon-base plus 0x44 is read before the byte at 0x67 is read for the 0x21 publication.

The next two reads at 0x67 are fresh accesses. Mixed-width writes through work-base, repetition-base, and doubled-colon-base destinations intervene. Further dynamic effects, including a word read at work-base plus 0x54, separate the last two reads.

Any computed destination may overlap fixed storage. None of these three byte reads is therefore contractually replaceable with the byte originally stored at 0x67.

The word captured at doubled-colon-base plus 0x44 also supplies a byte store using a signed right shift. Its count is the work base’s low eight bits. Oversized-count behavior is **documented_only**; modulo-32 reduction is not established.

### Final captures and transfer

The word captured after repetition at doubled-colon-base plus 0x14 is retained for F-D006. A later restoration store at doubled-colon-base plus 0x54 uses this same capture.

Near completion, a word loaded at doubled-colon-base plus 4 determines a halfword destination at twice the loaded value. The halfword published there is 0x65.

A subsequent word read at that loaded value plus 0x64 supplies the final transfer’s second argument. A later word read at the same loaded value plus 0x74 supplies its fourth argument.

A separate word read at doubled-colon-base plus 0x64 supplies another destination base. Additional byte and word stores precede the final transfer, including a word store at twice the second transfer argument.

F-D006 receives four displayed arguments, in order:

1. 0x72.
2. The captured word from the loaded-value-plus-0x64 read.
3. The earlier capture from doubled-colon-base plus 0x14.
4. The later capture from the corresponding loaded-value-plus-0x74 read.

These are captured values, not fresh reads at transfer time.

## Side effects

Established effects include indirect invocations, fixed-storage accesses, and dynamic mixed-width reads and writes. Dependency effects are unknown and may alter storage used later.

No transaction, rollback, synchronization protocol, or local recovery mechanism is established. Partial completion is possible.

Intermediate and repeated writes remain part of the represented sequence. Collapsing them requires independently established observability and optimization rules.

Byte order is **documented_only**. Numeric multibyte store values do not by themselves determine the bytewise consequences of overlap.

The unknown source width at 0x05 also prevents specifying its complete byte footprint or its overlap behavior with nearby accesses.

## Dependencies

All IDs are document-local opaque labels, not verified canonical identities.

| ID | Established role | Unresolved properties |
|---|---|---|
| F-D001 | Entry invocation with three displayed arguments. | Identity, formal signature, effects, ownership, return convention. |
| F-D002 | Second invocation; no displayed arguments. | Identity, effects, results. |
| F-D003 | Third invocation; no displayed arguments. | Identity, effects, results. |
| F-D004 | Fourth invocation; receives the further-shifted input. | Identity, effects, results. |
| F-D005 | Terminal producer before direct mutations; represented 64-bit result. | Identity, effects, full preceding dataflow. |
| F-D006 | Final transfer with four displayed arguments. | Target, protocol, effects, errors, termination. |

Other indirect dependencies and their complete ordered interfaces remain **documented_only** as delimited above. Matching argument shapes do not establish matching targets.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Entry widths

For a first input of 1, F-D001 receives 64 as its third argument. Under 32-bit truncating arithmetic, F-D004 receives 16,384.

For a first input of 0x04000000, the six-position shift produces zero under that interpretation. Unbounded arithmetic would not preserve this behavior.

### Bounded extraction

If the relevant scalar’s low seven bits are 0x7F, the bounded quantity is 508 and its double is 1016. Higher bits do not affect this extraction under the stated interpretation.

### Converted fixed-input capture

**If authoritative type information establishes an unsigned 8-bit source at 0x05**, and that source yields 0xFE, conversion produces the saved numeric value 254. With supported ordinary address arithmetic, the captured-link source is then 0x152.

Without that unsigned 8-bit premise, a byte pattern of 0xFE does not establish the saved numeric value. Source width, signedness, and extension must remain **documented_only**.

More generally, if the conversion result is established to be 254 independently of source type, subsequent base-relative accesses use 254. A later store affecting the source does not retroactively change that capture.

### Saved repetition base

If the word read at 0x087FBBBC yields a particular base, later repetition destinations use that capture even if stores alter the original source. The read precedes the 0x60 store and repeated region.

### Fresh fixed reads

If supported ordinary memory yields 0xAB at 0x67 for the 0x21 publication, that publication receives 0xAB. If intervening dynamic effects change 0x67 to 0xCD, the next read for work-base plus 9 receives 0xCD. Reusing the earlier capture would violate the fresh-read distinction.

### Intermediate values

For observable memory, work-base plus 0x20 receives 0x20, 0x2F, the widened loaded byte, then 0x20. Observing only the final value does not establish the required sequence.

### Transfer and interruption

If F-D006 is reached, its first argument is 0x72, and its remaining arguments use the specified captures despite intervening source mutations.

If an earlier dependency does not return, later effects need not occur. No compensating action is established.

## Uncertainties

The following remain **documented_only**:

- High-level purpose and reachability of all represented operations.
- Complete calling convention and implicit-register contract.
- The expressly unspecified call ordering, result bindings, and secondary-result dataflow.
- Dependency identities, effects, ownership, and termination.
- Source declaration, access width, signedness, extension behavior, and byte footprint for the storage associated with 0x05.
- Dynamic-memory details not expressly specified here.
- Exact repeated-store cardinality.
- Valid mappings, alignment, endianness, and special-memory observability.
- Signed overflow, address wrapping, and oversized-shift semantics.
- Object layouts, storage lifetimes, and final-transfer protocol.

Formatting or linkage-management interpretations are inference only.

## Evidence

The supplied static representation is the behavioral evidence. Prior prose, comments, and reviewer feedback are not independent authority.

The representation supports the stated explicit argument widths, invocation prefix, arithmetic forms, explicit memory-access widths, fixed-storage chronology, saved-versus-fresh distinctions, literal publications, and final transfer arguments.

For the source associated with 0x05, the evidence establishes conversion to an unsigned 32-bit result but supplies no source declaration. It therefore does not establish a byte access or zero-extension.

No dependency implementations, authoritative memory map, verified object model, or runtime observations are supplied. The documented_only boundaries identify both missing information and trace detail not exhaustively specified by this contract.

No runtime tests have been performed.
