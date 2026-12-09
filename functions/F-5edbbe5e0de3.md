<!-- Trusted provenance: F-5edbbe5e0de3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5edbbe5e0de3

## Purpose

F-5edbbe5e0de3 accepts three represented 32-bit inputs, executes an extensive sequence of unresolved indirect calls, modifies fixed and dependency-derived memory, and ends with an unresolved four-argument control transfer.

The static evidence establishes argument transformations, mixed-width accesses, saved values, repeated writes, and ordering dependencies. It does not establish an application-level purpose. Character-valued constants do not establish text generation; interconnected address-like values do not establish a list, tree, allocator, or ownership protocol.

This contract distinguishes:

- **Established static evidence:** behavior explicitly represented in the supplied material.
- **[INFERENCE]:** conclusions requiring an additional machine-model assumption.
- **documented_only:** unresolved semantics or explicitly bounded portions of this partial contract.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits, signed representation | Used twice after a left shift by eight in the first invocation. |
| Second | 32 bits, uninterpreted | No explicit consumption appears in the represented body. |
| Third | 32 bits, signed representation | Used unshifted and shifted in the first invocation; reused in early dependency calls. |

No input is established as a buffer, string, object, handle, or length.

The second input’s explicit nonuse does not establish whole-execution irrelevance. Unresolved calling conventions may expose machine state beyond the represented argument lists.

### Hidden inputs and outputs

Execution additionally depends on an incoming return-link value, embedded code-location references, dependency results, incompletely represented register results, fixed storage, and memory reachable through loaded or computed values.

No explicit return value is established. Observable outputs comprise dependency interactions, direct memory effects, and the terminal transfer. Normal return, nonreturning dispatch, and subsequent behavior are **documented_only**.

### Preconditions

No validation is represented. Completion requires every executed target and every accessed address to support the applicable operation.

Accesses include eight-, 16-, and 32-bit quantities, overlapping fields, potentially unaligned words, and very low numerical addresses. An ordinary protected process address space is not established as suitable.

## Behavior

### Execution and arithmetic model

The body has an indirect-call phase followed by a direct-access phase and terminal transfer. No explicit conditional branch, retry loop, rejection path, or recovery mechanism is represented. Dependencies may nevertheless branch, fail, or not return.

Ordinary words are represented as 32 bits. Byte writes retain eight bits; two-byte writes retain 16 bits. Unsigned byte reads produce values from zero through 255.

[INFERENCE] Under a 32-bit machine-word interpretation, shifts and scaling retain the low 32 bits. Several signed-represented expressions can overflow or shift negative values; portable language-level overflow semantics are not established. Address wrapping, alignment, and endianness remain **documented_only**.

Successive shifts must respect intermediate widths. A 32-bit word shifted left by 28 and then left by 28 has no surviving bits under the machine-word interpretation.

A late right shift uses a signed-represented loaded word and a count derived from an address’s low byte. The evidence does not settle negative-operand behavior or counts exceeding 31. Neither arithmetic nor logical right-shift semantics may be imposed without a target-machine basis.

### Dependency-mediated phase

The first invocation, designated F-unresolved-001, receives these represented arguments in order:

1. First input shifted left by eight.
2. The same shifted value.
3. Third input unshifted.
4. Third input shifted left by 28.

Its target is formed using the incoming return link and a displacement of 4,094 bytes.

Later invocations use embedded-location-derived targets with the same represented displacement. Their arguments include saved results, explicit zeroes, repeated equal values, left shifts, logical right shifts of unsigned quantities, masks, and portions of represented 64-bit results.

The evidence includes masks selecting low-order fields of several widths, including 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits. These establish bit selection, not an external data format.

Calls without represented arguments are not established as no-argument APIs. A represented 64-bit result does not establish a language-level 64-bit return convention. Additional register results lack complete production semantics.

Every invocation remains potentially effectful, including calls whose represented results are unused. Individual dependency identities, complete signatures, and a complete invocation-by-invocation argument ledger are **documented_only** in this partial contract.

### Direct-phase terminology

The following names describe captured values, not recovered objects:

| Name | Provenance |
|---|---|
| **Primary base** | A late dependency result scaled by \(2^{25}\). |
| **Narrow component** | A late result shifted left by eight, masked to 15 bits, then logically shifted right by six. |
| **Narrow base** | Twice the narrow component. |
| **Shifted base** | A saved dependency result shifted left by 25. |
| **Payload word** | Another saved result shifted left by eight. |
| **Final pair** | Low and high words of the last represented 64-bit dependency result. |
| **Loaded anchor** | A word later captured through a base obtained from fixed byte address 0x05. |
| **Fourfold anchor** | Four times the loaded anchor. |
| **Adjusted anchor** | Fourfold anchor minus 150. |
| **Derived base** | Four times the adjusted anchor. |
| **Publication base** | A word captured from fixed address 0x087FBBBC. |

Under the 32-bit machine-word interpretation, the narrow component ranges from zero through 508 in steps of four; the narrow base ranges from zero through 1,016 in steps of eight.

These values may alias one another, fixed storage, and later destinations.

### Opening memory effects and fixed-byte input

The opening access sequence preserves several observable dependencies:

- A word at the final pair’s high word plus 20 receives the shifted base.
- The byte at shifted base plus nine first receives the low byte of that high word. A word at 256 times the final pair’s low word plus 84 then receives the primary base, before the byte at shifted base plus nine is overwritten with the low byte of the shifted base.
- Primary base plus 20 is cleared before the unsigned byte read at primary base plus five.
- Narrow base plus 20 is cleared before that byte is written, zero-extended, to primary base plus 52.
- Primary base plus 20 is subsequently reloaded. Another clear at narrow base plus 20 precedes two identical byte writes at narrow base plus 21, using the reloaded word’s low byte.

**Only after these writes** is the byte at fixed address **0x05** read and zero-extended into an address-like base. It is not an entry-state snapshot.

The next fixed access writes the low byte of the narrow base to **0x01**. The byte-valued base plus 21 then receives the narrow component’s low byte.

Further early effects include a temporary payload-byte write and subsequent clear at primary base plus 17, a payload-word write through the reloaded primary field plus 84, and a word read at the byte-valued base plus 84. That read supplies the **loaded anchor**. The same field is then overwritten with the earlier reloaded primary field.

Aliasing can affect every intervening read. In particular, a clear followed by a reload is not automatically equivalent to substituting zero.

### Fixed-storage milestones and relinking

The direct phase contains the following additional fixed-storage obligations:

| Access | Ordering and value |
|---|---|
| Word write at **0x54** | Receives twice the loaded anchor. It follows a write of a dependency-derived shifted value to narrow base plus 20 and precedes subsequent writes of the loaded anchor to that field. |
| Byte write at **0x15** | Receives the narrow base’s low byte, after two byte writes at narrow base plus 21 using the fourfold anchor’s low byte. |
| Word read at **0x087FBBBC** | Captures the publication base after the derived-base-plus-32 constant-write sequence. |
| Word write at **0x60** | Receives 32 **after** the publication-base read and **before** the first publication group. |

The publication base is therefore the value observed before the explicit write at 0x60. It is not a fresh read during each publication group.

Between these milestones, the function performs repeated self-referential word writes, byte truncations of address-like values, scaling by two, four, and eight, and reads through unsigned-byte-derived bases. Offsets 84 and 116 participate in successive loads and writes; offset-100 loads also supply later write bases.

A byte-derived base remains an eight-bit numerical value after zero extension, not an assumed full pointer. Repeated reads of a reachable field are not generally replaceable with one cached read.

The complete intermediate relinking trace is **documented_only** in this partial contract. No abstract structure invariant, ownership change, or allocation operation is established by these accesses.

### Constants and publication groups

A late reachable word, obtained through a base selected by an unsigned byte, supplies a **selected value**. Define the **selected record base** as twice that value and the **publication payload** as four times it.

Three writes use the constant 58:

- A byte at four times the selected value.
- A two-byte quantity at eight times the selected value.
- A word at four times the selected value plus 32.

Separately, the word at derived base plus 32 receives 32, then 47, then the zero-extended byte read from derived base plus four, then 32 again. The byte read occurs after the first two word writes and before the third; the sequence is not merely a final assignment of 32.

The publication-base read and fixed word write at 0x60 follow this sequence.

Each publication group has four ordered writes. The first group differs from all subsequent groups in **both** its first destination and its fourth value:

| Position | First group | Subsequent groups |
|---|---|---|
| First: word write | At eight times the loaded anchor plus 84; value is publication payload | At eight times the adjusted anchor plus 84; same payload |
| Second: byte write | Publication base plus 25 receives the derived base’s low byte | Same |
| Third: byte write | Derived base plus 17 receives the publication base’s low byte | Same |
| Fourth: word write | Publication base plus 52 receives eight times the loaded anchor | Receives eight times the adjusted anchor |

The adjusted anchor is **four times the loaded anchor minus 150**, not simply the loaded anchor minus 150.

These two group distinctions affect possible aliasing as well as final values. Changing only the fourth write does not preserve the represented behavior.

The repetition is straight-line and input-independent, with no intervening dependency call. Its exact numerical count is **documented_only** in this partial contract; no guessed loop bound is specified. Coalescing repeated writes is not justified by final-state equality alone.

### Late fixed storage, saved words, and reloads

After publication, the represented ordering is:

- A word at fixed address **0xA9** is captured.
- A word at publication payload plus 116 is captured.
- The byte at fixed address **0x3A** is written with the low eight bits of eight times the adjusted anchor plus 48.
- A word at selected record base plus 20 and a word at derived base plus four are captured, in that order.

Thus the fixed 0xA9 read and first derived word read precede the 0x3A write, while two additional derived reads follow it.

The saved record word from selected record base plus 20 later supplies the third terminal argument. The saved derived-base-plus-four word later supplies a word write at publication base plus 116.

Before the next fixed-byte write, direct mutations include byte writes at selected record base plus 13 and derived base plus eight, 13, and nine, followed by a self-address word write at selected record base plus 84. Derived base plus eight receives 108.

The byte at **0x67** then receives the low byte of the saved 0xA9 word. Its subsequent reads are separate observations:

1. A word at selected record base plus 68 is read. The byte at 0x67 is then read for the byte write at **0x21**.
2. After further byte and word mutations, 0x67 is read again for a byte write at derived base plus nine.
3. After additional mutations and a word read at derived base plus 84, 0x67 is read again for a second byte write at derived base plus nine.

The mutations between the first and second observations include writes at derived base plus 16, publication base plus 84, selected record base plus one, publication base plus 116, and publication base plus 68. A word read at derived base plus 64 supplies a full-word replacement at derived base plus 16, overlapping the preceding byte write there.

The selected-record-plus-one byte receives the low byte of the previously loaded word shifted right by the derived base’s low byte, subject to the unresolved shift semantics.

Between the second and third observations of 0x67, selected record base plus nine receives the derived base’s low byte, derived base plus 68 receives the saved 0xA9 word, and derived base plus 84 is read into a **closing destination**.

These are not three uses of one cached byte. Aliasing through intervening destinations may change fixed address 0x67.

Subsequent writes use the saved publication-payload-plus-116 word’s low byte at closing destination plus 13 and selected record base plus 17. The saved record word is restored at selected record base plus 84. A separate word read at derived base plus 20 supplies a later byte write; it does not replace the saved third terminal argument.

Derived base plus nine and plus 68 subsequently receive, respectively, the low byte and full word of the closing destination.

### Closing accesses and transfer

A word read at selected record base plus four supplies the **closing base**. A two-byte value of 101 is written at twice the closing base before the word read at closing base plus 100.

The closing destination plus 17 receives the low byte captured from derived base plus 20. Closing destination plus 84 then receives the word constant 100.

Next, the word at closing base plus 116 is captured, followed by a word read at selected record base plus 100. After a byte write at selected record base plus nine, the latter loaded base plus 84 receives the saved closing-base-plus-100 word. Finally, a word at twice that saved word receives the base loaded from selected record base plus 100.

F-unresolved-003 is then invoked with:

1. 114.
2. The saved word from closing base plus 100.
3. The earlier saved word from selected record base plus 20.
4. The saved word from closing base plus 116.

These are captured values, not implied fresh reads at transfer time.

## Side effects

### Memory layout and ordering

Observed relative offsets include 1, 4, 5, 8, 9, 13, 16, 17, 20, 21, 25, 32, 36, 52, 64, 68, 84, 100, and 116. They are access positions, not an authoritative object layout.

Byte accesses at offsets 16 and 17 overlap a word at 16; offset 21 overlaps a word at 20. Fixed storage can also overlap dependency-derived destinations.

Loads observe memory at their represented stage, after preceding effects. Reconstructing every read from entry-state memory would not preserve that behavior. Endianness determines how overlapping byte writes affect numerical word values.

Repeated writes can matter to tracing, mapped devices, fault boundaries, or concurrent observers. The applicable environment and hardware ordering guarantees are **documented_only**.

### Ownership and failures

No explicit allocation, release, retain, or ownership transfer is established in the direct phase. Dependencies may perform such operations; their ownership effects are unknown.

No status code, diagnostic protocol, rollback, locking, or transactional guarantee is represented. Failure or nonreturn can leave earlier effects in place. Reentrancy and thread safety are not established.

## Dependencies

Only F-5edbbe5e0de3 has a resolved opaque identity in the supplied map.

| Opaque reference | Meaning and unresolved contract |
|---|---|
| **F-unresolved-001** | Return-link-derived entry target; signature, effects, and return behavior unknown. |
| **F-unresolved-002** | Document-local family of embedded-location-derived targets; not an assertion that all calls reach one function. Individual identities and conventions remain unresolved. |
| **F-unresolved-003** | Terminal transfer target; destination, argument interpretation, and return behavior unknown. |

Dependencies must not be assumed pure, globally preserving, interchangeable, memory-owning, or memory-releasing. Unused represented results do not make calls removable.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Entry transformation

For first input 1 and third input 2, assuming 32-bit machine shifts, F-unresolved-001 receives 256, 256, 2, and 536,870,912. Its result is not predicted.

### Fixed-byte timing

If preceding direct writes alias address 0x05, the later fixed-byte read observes the resulting byte under the applicable memory model. Reading 0x05 at entry instead is not equivalent without an aliasing proof.

### Unsigned propagation

If primary base plus five yields 255, the following word write at primary base plus 52 contains 255, not negative one.

### Publication-base capture

If a derived-base-plus-32 write changes fixed publication storage, the publication-base read observes that earlier effect. The explicit write at 0x60 occurs afterward and cannot retroactively alter the captured base.

### Distinct publication destinations

If the loaded anchor is 200 and arithmetic does not wrap, the fourfold anchor is 800 and the adjusted anchor is 650. The first publication group’s first word destination is 1,684 and fourth value is 1,600. Subsequent groups use destination 5,284 and fourth value 5,200.

### Independent 0x67 observations

If an intervening aliased mutation changes address 0x67, a later derived-base-plus-nine write uses the newly observed byte. Reusing the byte previously copied to 0x21 fails this obligation.

### Intermediate constants and terminal values

An access-trace observer must distinguish the derived-base-plus-32 writes of 32, 47, the loaded byte, and 32. Similarly, terminal arguments retain their captured values even if later memory differs.

### Partial failure

If a dependency does not return or an access faults before the terminal transfer, completion is not guaranteed and earlier effects need not be undone.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid caller domain, and complete machine interface.
- Dependency identities, complete call ledger, register conventions, and effects.
- Whether represented 64-bit results correspond to paired registers or another convention.
- Endianness, alignment, address wrapping, signed overflow, and right-shift behavior.
- Meaning and accessibility of low-address storage.
- Object boundaries, lifetimes, ownership, and concurrency guarantees.
- The complete intermediate relinking trace and numerical publication repetition count omitted from this partial contract.
- Whether the terminal transfer returns.
- Runtime success, failure, timing, and observability.

[INFERENCE] The unusual indirect-call sequence and low-address accesses may depend on execution machinery not fully represented here. That possibility does not justify discarding visible accesses or inventing an application purpose.

## Evidence

The evidence is the supplied static representation of F-5edbbe5e0de3, evaluated independently of the prior draft’s claims and reviewer wording.

It supports the represented input widths, initial argument transformation, indirect dependencies, mixed-width direct effects, fixed-storage milestones, two distinct first-publication differences, late fixed-byte reloads, and saved terminal arguments.

It does not supply dependency bodies, an authoritative memory map, a complete target-machine model, or runtime observations. This is a source-facing partial behavioral contract with explicit documented-only boundaries, not a claim of runtime-verified equivalence.
