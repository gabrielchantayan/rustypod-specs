<!-- Trusted provenance: F-9c1edd8b9f64; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9c1edd8b9f64

## Purpose

F-9c1edd8b9f64 performs an ordered sequence of indirect invocations, transforms their results, and then mutates memory through computed and fixed addresses. It finishes with an unresolved indirect transfer receiving four displayed arguments.

The supplied representation does not establish an application-level purpose. Printable constant values do not establish formatting or text output; scaled addresses and regular offsets do not establish a container or record type.

This contract distinguishes:

- **Established static evidence:** represented invocation boundaries, value dependencies, access widths, and ordering.
- **[INFERENCE]:** deductions conditional on a stated arithmetic or memory model.
- **documented_only:** behavior whose meaning or guarantee remains unresolved.

No runtime execution or tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First argument | 32 bits | Forwarded unchanged as the initial invocation’s first displayed argument. |
| Second argument | Signed 32 bits | Forwarded unchanged as its second argument and shifted left by six for its third argument. |

Neither explicit argument is directly dereferenced before the initial invocation. Neither is established to denote a pointer, size, count, or ownership-bearing object.

Effective inputs additionally include incoming control state, indirect-invocation results, secondary result channels, and memory contents at computed and fixed addresses.

### Output and control flow

There is no explicit return value. Observable outputs consist of dependency activity and memory effects.

The representation ends with an indirect invocation followed by a return. Whether the final transfer actually returns, and whether execution returns normally to the original caller, remain **documented_only**.

### Preconditions

Reaching the represented end requires callable targets with compatible actual calling conventions, normally returning preceding invocations, and accessible memory for every represented access. Alignment and address-space requirements depend on the target environment.

No visible validation enforces these requirements. There is no established null policy, bounds policy, recoverable error result, or rollback guarantee.

## Behavior

### Invocation phase

The first invocation receives the unchanged first input, the unchanged second input, and the second input shifted left by six, in that order. Its target is derived from incoming control state by adding 0xFFE.

A long straight-line sequence of further indirect invocations follows. There is no visible conditional branch or loop governing this sequence. Displayed argument counts vary from zero through four.

These invocations consume single 32-bit results, low and high portions of represented 64-bit results, secondary result channels, retained earlier results, and explicit zeros. Transformations include masks, left shifts, and unsigned right shifts. Eight-bit and fourteen-bit left shifts recur, but argument positions and transformations are not uniform.

An invocation with no displayed arguments is not established to have no implicit inputs or effects. Unused displayed results do not make an invocation removable. Similar argument shapes do not establish a shared target.

Invocation order must be retained. Actual dependency identities, signatures, secondary-channel conventions, and a resolved executable invocation trace remain **documented_only**.

### Width and arithmetic model

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities.

For a represented 64-bit result, the low portion is bits 0–31 and the high portion is bits 32–63. Unsigned extraction after shifts of 34, 36, and 44 bits produces the high portion shifted right by 2, 4, and 12 respectively. These extractions do not establish memory byte order.

Unsigned right shifts insert zeros. Masks retain the indicated low-order fields; for example, 0xFFFFFF retains 24 bits, 0x3FFFFF retains 22, 0x7FFFF retains 19, 0x1FFFF retains 17, and 0x1FFF retains 13.

Byte stores retain the low eight bits of the supplied value. An unsigned byte read widened to 32 bits produces a value from 0 through 255.

**[INFERENCE]:** The address deductions below use 32-bit bit-vector arithmetic: left shifts, multiplication, addition, and subtraction retain the low 32 result bits. This is not an unconditional guarantee for every represented signed operation. Signed overflow, signed right shifts, and excessive shift counts require target semantics.

Successive shifts therefore cannot be combined using unlimited-width arithmetic. Overflow is not visibly checked, and arithmetic-derived addresses have no established allocation bounds.

### Address vocabulary

The following descriptive labels identify captured values, not object types:

- **Shifted basis:** an invocation result shifted left by 25.
- **Zeroed basis:** a separate invocation result multiplied by 0x2000000.
- **Compact value:** another result shifted left by eight, masked with 0x7FFF, then shifted right by six.
- **Small basis:** twice the compact value.
- **Forwarded word:** an earlier invocation result shifted left by eight.
- **Byte-selected basis:** the widened byte later read at fixed address 0x05.
- **Saved word:** the word captured at offset 0x54 of the byte-selected basis before replacement.

Under the bit-vector model, the shifted and zeroed bases each have their low 25 bits clear, but are not necessarily equal. The compact value equals four times its originating result’s low seven bits: 0–508 in multiples of four. The small basis is consequently 0–1016 in multiples of eight.

### Opening direct mutations

The direct phase opens with a word store of the shifted basis at offset 0x14 of the final 64-bit result’s high portion. A byte store at shifted-basis offset 0x09 receives that high portion’s low byte. A word store at offset 0x54 of the final low portion multiplied by 256 receives the zeroed basis. The shifted-basis byte at offset 0x09 is then overwritten with the shifted basis’s low byte.

The zeroed-basis word at offset 0x14 is cleared before an unsigned byte is read at offset 0x05 of that basis. A zero word is written at small-basis offset 0x14, and the captured byte is widened into a word store at zeroed-basis offset 0x34. The word at zeroed-basis offset 0x14 is then read.

**[INFERENCE]:** With ordinary memory, 32-bit bit-vector addressing, and no external modification, this particular word read yields zero:

- The zeroed basis is aligned to a 0x2000000 boundary.
- Its offset-0x34 word cannot overlap its offset-0x14 word.
- The intervening small-basis word store writes zero, even if it overlaps.
- No intervening store can introduce a nonzero byte into the word being read.

Arbitrary aliasing among those stores is therefore not a valid reason to leave this read unconstrained. Device behavior, read side effects, or external modification can still defeat the ordinary-memory conclusion.

Another zero word store at small-basis offset 0x14 follows. Two separate byte stores then write the captured word’s low byte at small-basis offset 0x15.

### Early fixed-address accesses and captured state

The next meaningful fixed-address access is an unsigned byte read at **0x05**, producing the byte-selected basis. It occurs after the preceding computed accesses; its value is not necessarily the function-entry byte.

A byte store at **0x01** receives the small basis’s low byte. Subsequent computed writes include:

- The compact value’s low byte at byte-selected-basis offset 0x15.
- The forwarded word’s low byte at zeroed-basis offset 0x11.
- The forwarded word at offset 0x54 of the captured zeroed-basis word.
- Zero at zeroed-basis offset 0x11.

Under the ordinary-memory zero deduction, the third access is a word store at fixed address **0x54**. Without that deduction, its destination remains computed.

The saved word is then read from byte-selected-basis offset 0x54 before that location is replaced with the earlier captured word. Later calculations retain the saved value regardless of subsequent memory changes.

Further computed accesses include word reads at offset 0x74, word stores at offsets 0x24, 0x34, and 0x54, and duplicate byte stores. One expression contains two offset-0x74 reads, one supplying a destination basis and the other a stored value. Their relative evaluation order is not independently established; externally changing or device memory need not return equal values.

An explicit word write at fixed address **0x54** later stores twice the saved word. It is preceded by a small-basis offset-0x14 word store of the earlier multiplication source shifted left by 26, and followed by two distinct stores of the saved word to that offset.

After two byte stores at small-basis offset 0x15 using the low byte of four times the saved word, fixed address **0x15** receives the small basis’s low byte.

### Computed layouts and interdependent updates

The direct phase uses the following relative offsets across different bases:

| Relative offset | Observed access |
|---|---|
| 0x01 | 8-bit write |
| 0x04 | **8-bit unsigned read and 32-bit read** |
| 0x05 | 8-bit unsigned read |
| 0x08, 0x09, 0x0D | 8-bit writes |
| 0x10 | 8-bit and 32-bit writes |
| 0x11, 0x15, 0x19 | 8-bit writes |
| 0x14 | 32-bit reads and writes |
| 0x20, 0x24, 0x34 | 32-bit writes |
| 0x40 | 32-bit read |
| 0x44, 0x54 | 32-bit reads and writes |
| 0x64 | 32-bit reads |
| 0x74 | 32-bit reads and writes |

This is an access vocabulary, not a shared record definition. It establishes neither object extent nor alignment.

The middle region derives addresses from two-, four-, and eight-times-scaled values, loads further bases from words, and uses unsigned byte reads as address components. Reads occur between writes that may alias their sources. Captured values and fresh reads are not interchangeable.

One group writes 0x3A as a byte at a four-times-loaded address, as a halfword at the corresponding eight-times-loaded address, and as a word at offset 0x20 of the four-times-loaded address.

A distinct basis is formed by subtracting 0x96 from four times the saved word, then multiplying by four. Its offset-0x20 word receives, in order:

1. 0x20.
2. 0x2F.
3. The widened unsigned byte freshly read at offset 0x04 of that basis.
4. 0x20 again.

The byte read follows the first two stores. Later word reads at offset 0x04 are separate, wider accesses; they do not reuse this byte result.

### Separately loaded basis and repeated stores

After that four-write sequence, the function separately loads an address basis from a fixed 32-bit memory location. Its numeric address is not independently established here beyond the supplied symbolic reference. This basis is not derived from the explicit inputs or substituted from a previous computed base.

The load precedes an explicit word write of **0x20 at fixed address 0x60**.

A long repeated region then performs ordered groups comprising:

- A word store at offset 0x54 of a scaled basis.
- A byte store at offset 0x19 of the separately loaded basis.
- A byte store at offset 0x11 of the four-times-adjusted basis.
- A word store at offset 0x34 of the separately loaded basis.

The two byte values are captured low bytes linking those bases. The initial group uses eight times the saved word for the scaled destination and final stored value. Subsequent groups use eight times the adjusted value instead. The offset-0x54 word value remains a retained four-times-loaded address.

There is no visible intervening invocation in this region. Repeated accesses must not be collapsed merely because their displayed values recur. Their externally visible significance depends on aliasing and memory semantics.

### Final fixed-address accesses and mutations

For the final region, **doubled loaded basis** denotes the retained two-times-loaded address; **fourfold loaded basis** denotes its corresponding four-times value. **Adjusted basis** denotes the four-times-adjusted basis used in the offset-0x20 sequence.

A word is first captured from fixed address **0xA9**. A word read at fourfold-loaded-basis offset 0x74 follows. Fixed address **0x3A** then receives one byte: the low eight bits of eight times the adjusted value plus 0x30.

Next, the function captures words at doubled-loaded-basis offset 0x14 and adjusted-basis offset 0x04. Byte stores follow at doubled-loaded-basis offset 0x0D and adjusted-basis offsets 0x08, 0x0D, and 0x09; the offset-0x08 byte is 0x6C. A word store at doubled-loaded-basis offset 0x54 receives that basis itself.

Fixed address **0x67** then receives the low byte of the word captured from 0xA9. After a word read at doubled-loaded-basis offset 0x44, fixed address **0x21** receives a fresh byte read from 0x67.

Later operations temporarily replace the separately loaded basis’s offset-0x54 word, perform a variable-distance signed right shift for a byte store, capture an adjusted-basis offset-0x40 word, and update several words and bytes.

Two later byte stores at adjusted-basis offset 0x09 each obtain their value from a **fresh read of fixed address 0x67**. Computed writes occur between these reads and the earlier initialization of 0x67, and between the two reads themselves. Such writes may alias 0x67. Neither later store is unconditionally equivalent to storing the original captured 0xA9 low byte.

By contrast, a word store at adjusted-basis offset 0x44 explicitly uses the retained full word captured from 0xA9. Subsequent writes can replace that destination without changing the captured value.

The doubled-loaded-basis offset-0x54 word later receives the word previously captured from that basis’s offset 0x14. This is not evidence of restoring its original offset-0x54 contents.

The variable shift count is masked to eight bits, not to a range below 32. Counts 32–255 remain **documented_only** pending target semantics.

Near the end, a word loaded at doubled-loaded-basis offset 0x04 becomes a further address basis. The function writes the halfword 0x65 through twice that value, reads words at its offsets 0x64 and 0x74, writes 100 at another computed offset 0x54, and loads another basis from doubled-loaded-basis offset 0x64.

The final word store writes that latter loaded basis through twice the word previously loaded at offset 0x64 of the further address basis.

### Final transfer

After the final word store, the unresolved target receives:

1. 0x72.
2. The word loaded at offset 0x64 of the further address basis, also used in the immediately preceding doubled-address destination.
3. The word captured earlier at doubled-loaded-basis offset 0x14.
4. The word loaded near the end at offset 0x74 of the further address basis.

These are captured arguments, not requirements that their source memory still contain the same values.

## Side effects

Direct effects include byte, halfword, and word accesses through computed addresses and meaningful fixed-address accesses at 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, and 0xA9.

Byte and word ranges may overlap. Cross-width effects depend on byte order, actual addresses, and memory semantics. Represented ordering does not establish hardware barriers, atomicity, or synchronization.

Indirect dependencies may mutate globals, allocate, release storage, or produce other external effects. No preservation or ownership contract is available.

No explicit allocation, release, or ownership transfer is identified in this function. That does not establish that dependencies perform none.

There is no visible failure branch, status result, exception handler, or rollback. A faulting access or nonreturning dependency prevents any guarantee of later effects; completed earlier effects are not visibly undone.

## Dependencies

These opaque IDs identify boundary roles, not resolved target identities.

| Opaque ID | Role | Established boundary |
|---|---|---|
| F-000000000001 | Initial indirect invocation | Three displayed 32-bit arguments; target derived from incoming control state. |
| F-000000000002 | Intermediate invocation family | Ordered sites with varying arguments, retained results, and secondary result channels. |
| F-000000000003 | Final unresolved transfer | Four displayed arguments beginning with 0x72. |

The family ID does not imply one shared callee. Signatures, implicit inputs, global preservation, memory ownership, allocation, release, and failure behavior remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Initial forwarding

For a second input of 3, the initial invocation receives the unchanged first input, 3, and 192. This example requires no overflow assumption.

### Compact range

Under 32-bit bit-vector shifts, originating low seven bits of 127 produce compact value 508 and small basis 1016. Values 511 and 1022 would not match the mask-and-shift derivation.

### Early zero read

With ordinary memory and no external modification, the early zeroed-basis offset-0x14 read returns zero, even if the intervening small-basis zero store overlaps it. A nonzero result requires an additional effect outside those ordinary stores, such as device semantics or external modification.

### Width distinction at offset 0x04

If the offset-0x20 sequence reads byte 0xAB at its basis’s offset 0x04, its third word store writes 171. A later 32-bit read at that offset is a distinct access and need not yield 171.

### Ordered fixed initialization

If execution reaches the early fixed byte read, its captured value determines the byte-selected basis. The subsequent store at 0x01 cannot retroactively change that capture. The separately loaded later basis likewise comes from its own word load before the word write at 0x60.

### Captured word versus fresh byte

Suppose 0xA9 supplies a word whose low byte is 0x12. The explicit write at 0x67 initially writes 0x12. If an intervening computed write changes 0x67 to 0x34 before a later computed byte store reads it, that store uses 0x34. The retained full word from 0xA9 remains unchanged.

### Width-specific constants

For valid distinct destinations, the 0x3A group performs an 8-bit, a 16-bit, and a 32-bit store. Three byte stores are not equivalent.

### Final ordering

Reaching F-000000000003 requires the preceding doubled-address word store to occur first. The transfer’s captured arguments do not become fresh memory reads.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and interpretation of stored character-like constants.
- Resolved invocation identities, actual signatures, and secondary-channel meaning.
- Signed-overflow, signed-shift, and excessive-count behavior.
- Endianness, alignment, memory mappings, and device semantics.
- Storage validity, extent, ownership, and lifetime.
- Aliasing except where the stated arithmetic proves a particular non-overlap.
- External modification and observability of repeated accesses.
- A fully enumerated independent invocation and repeated-access conformance trace.
- Failure propagation and the final transfer’s actual control-flow role.

**[INFERENCE]:** Regular offsets and repeated low-byte links suggest structured state manipulation, but do not justify replacing the represented behavior with a named higher-level operation.

## Evidence

This contract is based on static examination of the supplied representation. Prior prose, comments, and annotations are not treated as authoritative explanations.

Established evidence includes the explicit inputs, ordered indirect boundaries, masks and shifts, result-width extractions, access widths, fixed-address dependencies, repeated writes, and final four-argument transfer.

Arithmetic range and non-overlap conclusions are explicitly conditional on the 32-bit bit-vector model. Memory-value conclusions additionally state ordinary-memory and external-modification assumptions.

No dependency implementation was resolved, and no runtime execution or tests were performed.
