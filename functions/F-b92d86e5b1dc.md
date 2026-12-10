<!-- Trusted provenance: F-b92d86e5b1dc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b92d86e5b1dc

## Purpose

F-b92d86e5b1dc performs an ordered sequence of indirect dependency invocations, transforms incoming and dependency-produced machine words, mutates absolute and computed memory locations, and reaches a final indirect dispatch if preceding operations complete.

**Established static evidence:** the supplied representation declares no parameters or return value. Execution nevertheless consumes incoming machine state, apparent dependency results, secondary result state, and existing memory contents. Direct accesses distinguish bytes, halfwords, and words. Intermediate reads and writes—not merely final memory contents—are relevant to the represented behavior.

**Inferred intent:** masks and shifts suggest field extraction or encoding; some address-derived writes resemble links or publication. Neither interpretation establishes an application-level purpose, object model, or ownership discipline.

This is a conditional static contract. It does not establish that the represented function boundary, indirect targets, or memory accesses correspond to valid execution on a particular machine.

## Interface

### Inputs and outputs

There are no declared application-level inputs. Implicit inputs include:

- An incoming 32-bit word used in early shifted and masked arguments.
- An incoming control-flow value used to construct the first indirect target.
- Apparent 32-bit and 64-bit dependency results.
- Secondary machine-result words whose complete production and calling convention are unresolved.
- Bytes and words read from absolute and computed addresses.

No application-level return value is declared. Observable outputs comprise dependency invocations, their represented arguments and order, direct memory accesses, and the occurrence and arguments of the final dispatch. The representation ends with a return after that dispatch; actual return behavior is **documented_only**.

An implementation that ignores incoming machine state or assumes dependencies without displayed arguments are genuinely parameterless would not have established equivalence.

### Widths and arithmetic

| Item | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Paired dependency result | 64 bits |
| Address calculations | Apparently 32 bits |

Byte stores retain the low eight bits. Byte reads used in word stores or address calculations are zero-extended. Halfword stores retain the low sixteen bits.

Arithmetic descriptions below use a **conditional 32-bit machine-bit interpretation**: left shifts discard bits beyond bit 31, unsigned right shifts insert zeros, and address additions and scaling retain their low 32 bits. This interpretation is not a claim that signed overflow or signed shifts in the supplied representation have portable language semantics.

For a 64-bit dependency result, the low and high words are its lower and upper 32 bits. Unsigned extraction after shifting right by 36 yields at most 28 bits; extraction after shifting right by 44 yields at most 20 bits.

Endianness, alignment requirements, access atomicity, address-space permissions, and the late variable-count signed right shift remain unresolved.

### Preconditions

Conditional completion requires executable indirect targets, a compatible calling convention, accessible memory for every reached access, and support for the represented access widths and alignments.

The routine does not visibly validate those conditions. Low absolute addresses are accessed explicitly; ordinary null-page protection cannot be assumed compatible with successful execution. Values used as addresses are not proven pointers to allocated objects.

## Behavior

### Dependency-driven prefix

The prefix is represented as a straight-line sequence of indirect invocations, without an explicit data-dependent branch, retry, or error exit.

The first invocation receives the incoming word shifted left by ten bits. Its target depends on the incoming control-flow value plus 0xFFE. Subsequent targets are represented through address-derived calculations; their actual identities and interfaces are unresolved.

Later arguments use earlier results, often shifted left by eight bits. Apparent paired-word results contribute low words, high words, or unsigned extractions after shifts of 36 or 44 bits. Other transformations include:

- Masks selecting low fields between 11 and 24 bits.
- Unsigned right-shift extraction.
- Left shifts placing surviving bits near the high end of a word.
- The same transformed value in multiple argument positions.
- Explicit zero argument words.
- Earlier values retained across intervening calls.
- Secondary machine-result words not captured by a complete declared interface.

Calls with unused apparent results remain part of the interaction. No dependency is proven pure, globally preserving, memory preserving, returning, or ownership neutral. Calls therefore cannot be removed or regrouped merely because their displayed arithmetic seems redundant.

The exact prefix invocation trace is **documented_only** here; this contract identifies its established interaction constraints without claiming a complete resolved dependency ABI.

### Width-dependent consequences

Under the conditional machine-bit interpretation:

- A word shifted left by eight bits has a zero low byte.
- A word shifted left by 25 bits retains only seven original bits and has a zero low byte.
- A low-19-bit field shifted left twice is below \(2^{21}\); unsigned right shifts by 23 or 24 then yield zero.
- Successive left shifts can discard all bits.
- Selecting the low sixteen bits after a sixteen-bit left shift yields zero.

These are truncating bit operations, not unlimited-precision multiplication. Their zero results do not authorize deleting surrounding calls or memory accesses.

### Address roles at the memory transition

The following names describe values, not object types or ownership:

| Role | Derivation |
|---|---|
| **High-bit base** | A returned word shifted left by 25 bits |
| **Scaled base** | Another returned word multiplied by \(2^{25}\) |
| **Small base** | Twice the result of shifting a returned word left by eight, masking to fifteen bits, then shifting right by six |
| **Shifted payload** | A retained returned word shifted left by eight bits |
| **Final result words** | Low and high words of the last apparent 64-bit prefix result |

The small base equals eight times the contributing word’s low seven bits. Its range is 0 through 1016, in multiples of eight. The intermediate value before doubling ranges from 0 through 508, in multiples of four.

### Initial direct mutations

The initial memory group preserves these ordering relationships:

- A word store places the high-bit base at offset 0x14 through the final result’s high word. A subsequent byte store places that high word’s low byte at high-bit-base offset 9.
- The scaled base is stored at offset 0x54 through the final result’s low word scaled by 256.
- High-bit-base offset 9 is overwritten with the high-bit base’s own low byte, conditionally zero.
- Scaled-base offset 0x14 is cleared before reading the byte at scaled-base offset 5.
- Small-base offset 0x14 is cleared before the captured byte is stored, zero-extended, as a word at scaled-base offset 0x34.
- Scaled-base offset 0x14 is then read. Another small-base clear precedes two byte stores of that read word’s low byte at small-base offset 0x15.

The read following the scaled-base clear remains a distinct read. Aliasing or externally changing memory prevents unconditional substitution of a constant zero.

### Cross-address mutation

A fresh byte read from absolute address 0x05 supplies a zero-extended address base. The routine subsequently writes the small base’s low byte to absolute address 0x01 and writes the low byte of the pre-doubling small-base value at offset 0x15 through the byte-derived base.

This region mutates fields at offsets including 9, 0x0D, 0x11, 0x14, 0x15, 0x24, 0x34, 0x44, and 0x54. It also accesses offsets 4, 5, 0x64, and 0x74 as sources. **The represented offset-0x64 and offset-0x74 accesses in this region are reads, not field stores.** A later offset-0x74 store belongs to the final group and does not change that classification.

Important constraints include:

- Scaled-base offset 0x11 receives the shifted payload’s low byte and is subsequently cleared.
- A word at byte-derived-base offset 0x54 is captured before that field is replaced.
- Words read at offset 0x74 supply later destinations or scaled values.
- The expression using small-base offset 0x74 for both a destination base and a stored value contains separate reads; a single immutable snapshot is not established.
- Repeated stores to offset 0x24 and repeated byte stores to offset 9 remain represented events.
- Absolute address 0x54 receives a word, and absolute address 0x15 receives a byte.
- Later address chains read words at offsets 4 and 0x64 and use zero-extended bytes as bases for further offset-0x74 reads.
- Two byte reads from the same computed offset 5 occur at different points, with mutations between them.

The captured word from byte-derived-base offset 0x54 becomes a scaling seed. Several subsequent bases are fourfold or eightfold scalings of that seed. Their use does not establish list membership, self-link invariants, or valid allocation extents.

### Literal stores and publication

A later word obtained through a byte-derived offset-0x74 read supplies doubled and quadrupled address roles. The doubled value becomes the **late doubled base**; the quadrupled value becomes the **late quadrupled base**.

The routine writes 0x3A as a byte through the quadrupled address, as a halfword through the eightfold address, and as a word at offset 0x20 through the quadrupled address.

An **adjusted seed** is formed by subtracting 0x96 from the earlier fourfold scaling seed. The **derived base** is four times that adjusted seed. At derived-base offset 0x20, the ordered word values are:

- 0x20.
- 0x2F.
- A zero-extended byte freshly read from derived-base offset 4.
- 0x20 again.

The byte read occurs after the first two word stores.

**After the final offset-0x20 store, the routine reads the separate word supplying the publication base. Only after that read does it store word 0x20 at absolute address 0x60.** The publication-base read must not be moved after the absolute store: disjointness is not established.

The publication region repeatedly writes across a scaled destination, publication-base offsets 0x19 and 0x34, and derived-base offset 0x11. Within each represented group, the destination word store precedes the publication-base byte store, then the derived-base byte store, then the publication-base word store.

The first group uses the original scaling seed multiplied by eight. Later groups use the adjusted seed multiplied by eight. Byte values are the low bytes of the derived and publication bases; destination word values use the late quadrupled base.

Repeated stores are not summarized as a single final assignment. Their exact multiplicity remains **documented_only** in this contract.

### Final mutation and dispatch

The beginning of the final group has this specific order:

1. Read the word at absolute address 0xA9.
2. Read the word at late-quadrupled-base offset 0x74.
3. Write absolute byte 0x3A with the low byte of eight times the adjusted seed plus 0x30.
4. Read the word at late-doubled-base offset 0x14.
5. Read the word at derived-base offset 4.

Thus, the latter two reads are not snapshots taken before the absolute-0x3A mutation. Their values are determined at their actual read points, subject to address overlap and the memory model.

Subsequent mutations write low-byte address values through the late doubled and derived bases, including byte 0x6C at derived-base offset 8. Late-doubled-base offset 0x54 receives that base itself.

The low byte of the saved absolute-0xA9 word is then written to absolute address 0x67. **A word read from late-doubled-base offset 0x44 occurs next, before a fresh read of absolute byte 0x67 supplies the byte written to absolute address 0x21.** The latter write does not necessarily reproduce the original absolute-0xA9 snapshot’s low byte.

Further ordering and data relationships include:

- Derived-base offset 0x10 receives the low byte of the offset-0x44 word before a later word store replaces the overlapping field.
- Publication-base offset 0x54 first receives that word and later the derived base.
- A byte store through late-doubled-base offset 1 uses a signed right-shift expression with the derived base’s low byte as its shift count. Its exact machine semantics are unresolved.
- Derived-base offset 0x40 is read before its captured word is stored at derived-base offset 0x10.
- The earlier derived-offset-4 snapshot is stored at publication-base offset 0x74.
- Publication-base offset 0x44 receives the late doubled base.

There are then **two additional fresh reads of absolute byte 0x67**, each supplying a separate byte store to derived-base offset 9. They are not reuse of the earlier read for absolute address 0x21:

- The first occurs after the publication-base offset-0x44 store.
- Between the two, the routine writes late-doubled-base offset 9, stores the saved absolute-0xA9 word at derived-base offset 0x44, and reads derived-base offset 0x54.

Any overlapping mutation may therefore change the byte observed by a later 0x67 read.

The captured derived-offset-0x54 word becomes another destination base. The routine writes through it, restores the saved late-doubled-offset-0x14 word to late-doubled-base offset 0x54, and reads derived-base offset 0x14 before further byte and word overwrites.

Near completion, a word read from late-doubled-base offset 4 supplies another base. The routine writes halfword 0x65 through twice that value, reads its offset 0x64, writes word 100 through the previously captured destination’s offset 0x54, and reads its offset 0x74. A later word read from late-doubled-base offset 0x64 supplies a further destination.

Before dispatch, a word store through twice the newly captured offset-0x64 value stores that further destination value.

The final invocation receives four represented argument words:

| Position | Value |
|---|---|
| 1 | 0x72 |
| 2 | The word read at offset 0x64 through the base obtained from late-doubled-base offset 4 |
| 3 | The earlier saved late-doubled-base offset-0x14 word |
| 4 | The later offset-0x74 word read through the base obtained from late-doubled-base offset 4 |

No result from this invocation is explicitly consumed.

## Side effects

### Memory visibility and aliasing

The routine directly reads and writes absolute and computed addresses at mixed widths. No disjointness guarantee is established.

Consequently, byte stores can affect later word reads, word stores can overwrite earlier bytes, and computed fields can overlap absolute locations. Repeated reads need not agree. Captured values remain distinct from subsequent fresh reads of their original locations.

The contract does not assert volatile memory or memory-mapped devices. It also does not exclude externally observable accesses. Final memory equality alone is insufficient evidence of equivalent behavior.

### Ownership and lifetime

No direct allocation, release, or explicit ownership transfer is established.

Unknown dependencies may allocate, release, retain references, or mutate globals and referenced memory. Nothing here assumes those effects are absent. Address-shaped words do not establish owned objects or valid lifetimes.

### Errors and partial completion

No explicit validation, status result, diagnostic, rollback, or cleanup path appears.

A nonreturning invocation prevents establishment of later events. An access fault has no represented recovery path; earlier effects may remain visible. Atomicity, transactional behavior, reentrancy, and thread safety are not established.

## Dependencies

Only the routine’s own opaque identity is resolved. The following dependency IDs are editorial labels, not verified target identities.

| Opaque ID | Established interaction | Unresolved behavior |
|---|---|---|
| F-dep-001 | Ordered prefix invocation family; transformed word arguments; apparent word and paired-word results | Individual targets, full signatures, secondary results, memory effects, ownership, failure and return behavior |
| F-dep-002 | Final indirect dispatch with four represented argument words | Target selection, complete calling convention, side effects, ownership, and whether control returns |

F-dep-001 does not imply that all prefix invocations share an implementation. Neither dependency is assumed to preserve globals or memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial truncation.** For incoming word 0x00400001, the first shifted argument is 0x00000400 under the stated 32-bit interpretation.

2. **Small-base boundary.** A contributing word whose low seven bits are 0x7F produces small base 1016. Higher bits do not affect that derivation.

3. **Unsigned widening.** If the scaled-offset-5 byte read yields 0xE3, the later offset-0x34 word store carries 0x000000E3.

4. **Transient literal values.** Observable memory must expose the derived-offset-0x20 stores in order: 0x20, 0x2F, the intervening byte-read value, then 0x20. Keeping only the final store is insufficient.

5. **Publication-base timing.** If the publication-base source overlaps absolute address 0x60, the captured base reflects memory before the word-0x20 store there, but after the final derived-offset-0x20 store.

6. **Snapshot timing.** If absolute byte 0x3A overlaps the late-doubled-offset-0x14 word, that saved word incorporates the preceding byte mutation according to the target’s byte order. It is not a pre-mutation snapshot.

7. **Fresh absolute-byte reads.** If intervening overlapping stores change absolute byte 0x67, the absolute-0x21 store and the two later derived-offset-9 stores use their respective fresh read values. Acceptance does not require those three values to match.

8. **Read-only field offsets within a region.** Cross-address offset-0x64 and offset-0x74 reads must remain reads; replacing them with field updates introduces behavior not established for that region.

9. **Overlapping replacement.** The final derived-offset-0x10 byte store precedes its word replacement. Both events matter when writes are observable.

10. **Dispatch or partial failure.** If all prior operations complete, F-dep-002 receives the four specified words. If an earlier access faults, neither rollback nor dispatch is required by the represented behavior.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the function boundary and represented straight-line control flow.
- Complete prefix event trace, dependency target resolution, and calling convention.
- Production and meaning of secondary machine-result state.
- Signed arithmetic, overflow, variable-count shift, and address semantics.
- Endianness, alignment, permissions, and access atomicity.
- Exact publication-store multiplicity.
- Validity and meaning of low-address accesses.
- Whether address-shaped values denote objects, encoded data, devices, or representation artifacts.
- Ownership, lifetime, concurrency, and higher-level error policy.
- Final dispatch target and actual return behavior.

## Evidence

This contract is based solely on the supplied static representation and opaque identity mapping. Embedded comments, prior prose, and reviewer feedback are not independent proof of behavior.

Static support establishes the displayed interface shape, implicit state use, indirect interactions, width-specific accesses, arithmetic relationships, and the ordering constraints described above. In particular, the publication-base read precedes the absolute-0x60 store; the absolute-0x3A write separates final-group reads; absolute byte 0x67 is freshly read three times after its assignment; and cross-address offsets 0x64 and 0x74 are source accesses.

Arithmetic conclusions are conditional on the stated machine-bit interpretation. Inferred intent and unresolved dependency behavior are not promoted to established facts.

No tools, implementation access, runtime execution, memory tracing, or tests were available or performed.
