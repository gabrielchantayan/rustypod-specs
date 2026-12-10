<!-- Trusted provenance: F-a4ecff9fd71b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a4ecff9fd71b

## Purpose

F-a4ecff9fd71b performs an ordered sequence of indirect dependency invocations, transforms dependency-result words, updates memory through computed and fixed addresses, and invokes an unresolved final target with four argument words.

**Established static evidence:** the supplied representation declares no parameters and no returned scalar value. It exposes dependency calls, bit transformations, mixed-width memory accesses, repeated writes, and a final indirect invocation. No explicit validation, rollback, or error-result mechanism is visible.

**Inferred intent:** repeated offsets and cross-linked stores suggest relationships among memory regions. They do not establish a particular data structure, allocator, protocol, or application operation. Constants resembling character encodings do not establish text output.

This contract describes static evidence, not verified executable behavior. Unknown calling conventions, arithmetic semantics, storage interpretation, and dependency effects remain explicit.

## Interface

### Inputs

There are no declared arguments. Effective inputs nevertheless include:

- Incoming execution context that contributes to the first indirect target.
- An incoming unsigned 32-bit context word used in early argument transformations.
- Primary and secondary words exposed by dependency invocations.
- Memory reached through computed addresses, including addresses obtained from byte and word loads.
- Fixed-address byte and word storage.
- A publication base sampled from separate fixed storage late in the function.
- The unresolved final indirect target.

Absence of declared parameters does not establish independence from caller state.

### Outputs

No scalar return result is established. Observable outputs comprise:

- Dependency invocations and their supplied argument positions.
- Memory reads and writes, including intermediate writes later overwritten.
- The four words supplied to the final indirect invocation.

The representation shows a return after the final invocation. Whether the target returns, and what machine state is then returned to the caller, are unknown.

### Widths and arithmetic

| Quantity or operation | Established treatment |
|---|---|
| Byte access | 8 bits |
| Halfword access | 16 bits |
| Word access | 32 bits |
| Combined dependency result | 64-bit representation, often separated into low and high 32-bit words |
| Address-like intermediates | Represented using 32-bit quantities |
| Conversion to byte | Low 8 bits retained |
| Byte-to-word conversion | Zero extension where shown |
| Unsigned right shift | Logical, zero-filling |

A represented 64-bit result does not prove a true single-scalar return interface. It may describe two machine result words.

For explicitly unsigned 32-bit intermediates, left shifts discard bits above bit 31. Arithmetic involving signed-looking shifts, multiplication, subtraction, or pointer formation does not establish portable overflow behavior. Examples using modulo-\(2^{32}\) arithmetic are conditional on that machine interpretation.

Byte order, permitted alignment, address wrapping, and memory-access atomicity are not established.

### Preconditions and errors

Completion requires all reached indirect targets to execute under their actual calling conventions and all reached memory accesses to be supported by the environment. The body does not visibly enforce these requirements.

Low addresses and byte-derived addresses are used directly. A conventional non-null, aligned, heap-object pointer model cannot be imposed.

No explicit error code, exception translation, cleanup, or recovery path is established. A dependency that does not return or an unsupported access can prevent later operations.

## Behavior

### Dependency-driven preparation

Preparation is a long, statically ordered sequence of indirect calls. The first target depends on incoming execution context; later target expressions depend on execution-location-derived values. No visible condition skips a preparation segment, and no visible loop determines its length.

The calls precede the function body’s explicit data-memory writes. This does **not** mean memory remains unchanged during preparation: dependency effects are unknown.

Argument transformations include:

- Left shifts, commonly by 8 bits.
- Extraction of a combined result’s high 32-bit word.
- Logical extraction from combined-result bit positions 34, 36, and 44, corresponding to high-word shifts by 2, 4, and 12.
- Masks retaining fields of several widths, including 24, 21, 20, 19, 18, 17, 16, 15, 13, and 11 bits.
- Further shifts of already truncated intermediates.
- Explicit zero arguments and arguments that become zero through earlier transformations.
- Reuse of earlier captured results after intervening invocations.

At the opening combined-result exchange, the low word shifted left by 8 occupies two supplied positions. The other supplied words are the high result word and the incoming context word logically shifted right by 2. A later exchange uses a further right shift of the retained context value, giving a total logical shift of 4 in the visible data flow.

These operations establish bit transformations, not unit conversions or validated pointer arithmetic. Calls with fewer supplied positions must not be treated as four-argument calls with zero-filled remaining positions.

Each invocation remains distinct even when arguments repeat. Target equivalence, side effects, register preservation, and memory preservation are unknown.

### Initial explicit memory updates

Preparation produces two address-like quantities involving a shift or multiplication by \(2^{25}\), a retained result shifted left by 8, and a compact index.

Under 32-bit bit-vector interpretation, the compact index retains the relevant result’s original low seven bits in positions 2 through 8. Its range is 0 through 508 in multiples of 4; its doubled contribution ranges from 0 through 1016 in multiples of 8. These bounds do not validate the resulting addresses.

The opening memory group has these ordering requirements:

- A retained shifted word is written at offset 0x14 from the final preparation result’s high word.
- The low byte of that high word is written at offset 9 from the first shift-derived base.
- A word containing the second scale-derived base is written at offset 0x54 from the final low result scaled by 256.
- The offset-9 byte is overwritten with the low byte of the retained \(2^{25}\)-shifted word.
- Offset 0x14 of the second scale-derived base is cleared before its offset-5 byte is sampled.
- A compact-index-derived offset-0x14 word is cleared before the sampled byte is zero-extended into a word at offset 0x34 of the second base.

The second offset-9 byte value is zero under the stated bit-vector interpretation. Its earlier value remains part of the visible trace.

The function subsequently samples the second base’s offset-0x14 word, clears the compact-index-derived field again, and performs duplicate offset-0x15 byte writes. The sampled word cannot unconditionally be replaced with zero: intervening accesses may alias, and the environment’s memory behavior is not established.

### Cross-linked accesses and early fixed storage

Subsequent operations interleave computed-address accesses with fixed storage. The meaningful access vocabulary includes word fields at offsets 0x04, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74, together with byte fields at offsets 0x05, 0x09, 0x0D, 0x11, 0x15, and 0x19.

These offsets do not define independent record fields. Different bases may alias, and byte accesses may overlap word fields.

Important observable relationships include:

- The byte at fixed address 0x05 is sampled before its zero-extended value is used as a base.
- Fixed address 0x01 receives the low byte of a compact-index-derived address.
- An offset-0x11 byte is written and later explicitly cleared.
- A word at offset 0x54 from the byte-derived base is read before that field is replaced.
- Offset-0x74 word loads provide further addresses.
- Self-address word stores at offset 0x24 and associated byte stores occur repeatedly.
- Fixed address 0x54 receives a word between writes to a computed offset-0x14 field.
- Fixed address 0x15 later receives a byte.

A byte-derived base is the byte’s numeric value after zero extension. It is not evidence of an array index followed by an implicit table lookup.

For the later phases, this contract uses descriptive names:

- **Original link word:** the word captured from offset 0x54 of the early byte-derived base before that field is replaced.
- **Adjusted quantity:** four times the original link word, less 0x96.
- **Adjusted base:** four times the adjusted quantity.
- **Later link word:** a word subsequently read at offset 0x74 from another byte-derived base.
- **Retained base:** twice the later link word.
- **Scaled link base:** four times the later link word.
- **Publication base:** the word sampled from separate fixed storage before the fixed-address write at 0x60.

These are document-local descriptions of data flow, not recovered source identifiers, object types, or ownership claims. Their arithmetic remains subject to the width and overflow limitations above.

### Constants and repeated publication

The function writes numeric 0x3A as a byte at four times the later link word, as a halfword at eight times that word, and as a word at offset 0x20 from the four-times base. Width and destination distinguish these operations.

The adjusted base’s offset-0x20 word receives, in order:

1. Numeric 0x20.
2. Numeric 0x2F.
3. A zero-extended byte sampled at offset 4 from the adjusted base.
4. Numeric 0x20 again.

The byte is sampled after the first two writes, not at entry.

**The publication base is then sampled from its fixed storage before fixed address 0x60 receives word value 0x20.** Thus, aliasing between the publication-base storage and that write does not change the already captured base. Earlier operations may still have affected the sampled storage.

A statically expanded publication block follows. Each group writes a destination word at offset 0x54, a byte at publication-base offset 0x19, a byte at adjusted-base offset 0x11, and a word at publication-base offset 0x34, in that order.

The first group uses eight times the original link word as its destination base and published offset-0x34 value. Later groups use eight times the adjusted quantity instead. The destination offset-0x54 word receives the scaled link base. The two byte values come from the low bytes of the adjusted base and publication base respectively.

These are repeated writes to retained computed addresses, not established iteration over distinct elements. The publication base is not visibly resampled within this block. Exact repetition cardinality is **documented_only** in this contract; no runtime loop or application-level count is inferred.

### Late sampling boundary

After publication, the following order is established:

1. The word at fixed address 0xA9 is sampled.
2. The word at offset 0x74 from the scaled link base is sampled.
3. Fixed address 0x3A receives a byte derived from eight times the adjusted quantity plus 0x30, truncated to 8 bits.
4. The word at retained-base offset 0x14 is sampled.
5. The word at adjusted-base offset 4 is sampled.

The fixed-address byte write therefore lies **between** the first pair of word loads and the second pair. The retained-base offset-0x14 and adjusted-base offset-4 captures must reflect any aliasing effect of that write. They are not pre-write snapshots.

Later stores use the two latter captures as follows:

| Captured source | Later destination |
|---|---|
| Retained-base offset 0x14 | Retained-base offset 0x54 |
| Adjusted-base offset 4 | Publication-base offset 0x74 |

These are cross-field transfers. Neither establishes restoration of a destination’s former contents.

### Fixed-address 0x67 sampling and subsequent updates

After the late captures, byte writes occur at retained-base offset 0x0D and adjusted-base offsets 8, 0x0D, and 9. The offset-8 value is numeric 0x6C. A self-address word is then written at retained-base offset 0x54.

The interaction with fixed address 0x67 has three distinct sampling points:

- Fixed address 0x67 first receives the low byte of the captured fixed-address 0xA9 word.
- **A word is then read at retained-base offset 0x44 before fixed address 0x67 is sampled for the byte write at fixed address 0x21.**
- Much later, fixed address 0x67 is sampled separately for each of two adjusted-base offset-9 writes.

The offset-0x44 word read must not be moved after the fixed-address 0x21 write. Its read behavior and any aliasing effects remain relevant.

Between the fixed-address 0x21 write and the first later offset-9 sample, the function performs additional byte and word stores, a variable-shift-derived byte write, an adjusted-base offset-0x40 word load, the cross-field transfer into publication-base offset 0x74, and further field updates.

Between the two later samples of fixed address 0x67, it writes at retained-base offset 9, writes the captured 0xA9 word at adjusted-base offset 0x44, and reads a word at adjusted-base offset 0x54.

Consequently, no single captured byte is established as the source for all three destination writes. Intervening stores can overlap fixed address 0x67, and intervening reads may have environment-specific effects.

The variable-shift byte comes from a signed-looking right shift of the sampled retained-base offset-0x44 word. Its count is the adjusted base’s low byte. Behavior for negative operands and counts outside the ordinary word range is **documented_only**; no count-masking rule is assumed.

A byte write at adjusted-base offset 0x10 is later overlapped by a word write at that offset using the word sampled from adjusted-base offset 0x40. Width and order both matter.

### Final updates and invocation

The late phase also includes:

- Use of the sampled scaled-link-base offset-0x74 word’s low byte in further offset-0x0D and offset-0x11 writes.
- The retained-base offset-0x14 capture being written to retained-base offset 0x54.
- A new word load at adjusted-base offset 0x14.
- Further adjusted-base offset-9 and offset-0x44 writes using a recently loaded address-like word.
- A word load at retained-base offset 4, followed by a halfword write of numeric 0x65 at twice that loaded value.
- Word loads at offsets 0x64 and 0x74 from that loaded base.
- A byte write at another computed offset 0x11 and a word write of decimal 100 at its offset 0x54.
- A later retained-base offset-0x64 load, followed by additional byte and word writes.
- A final word write at twice the word loaded from offset 0x64 of the base obtained through retained-base offset 4.

The final indirect invocation receives, in supplied-position order:

| Position | Word |
|---|---|
| First | Numeric 0x72 |
| Second | The word loaded at offset 0x64 from the base obtained through retained-base offset 4 |
| Third | The earlier retained-base offset-0x14 capture |
| Fourth | The word loaded at offset 0x74 from the base obtained through retained-base offset 4 |

No visible condition guards this invocation once all earlier operations complete.

## Side effects

The visible trace is nontransactional. Earlier dependency effects and memory writes may remain observable if a later operation faults or fails to return.

Duplicate stores, overlapping widths, and intermediate values are part of the static behavior. A final-memory image alone is insufficient to characterize equivalence.

No allocation or release operation is identified directly in the body. Dependencies may allocate, release, retain references, or transfer ownership; none of those possibilities is excluded.

Ownership, lifetime, synchronization, atomicity, reentrancy, and thread safety are unknown. No dependency is assumed to preserve globals or reached memory.

## Dependencies

Only F-a4ecff9fd71b has a supplied resolved opaque identity.

| Opaque reference | Established role | Unresolved properties |
|---|---|---|
| F-000000000001 | Document-local reference to the preparation-call family | Individual identities, target equivalence, signatures, clobbers, memory effects, ownership |
| F-000000000002 | Document-local reference to the final indirect target | Identity, calling convention, interpretation of arguments, effects, return behavior |

The preparation-family reference does not assert a single common callee. Neither reference grants preservation or memory-management guarantees.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Truncation before extraction.** Under 32-bit bit-vector semantics, shifting 0xAB123456 left by 8 yields 0x12345600. A subsequent logical right shift by 8 yields 0x00123456, not the original word.

2. **Compact-index boundaries.** If the relevant result’s low seven bits are all set, the compact index is 508 and its doubled contribution is 1016. If those bits are clear, both are zero.

3. **Intermediate byte visibility.** If the final preparation high word ends in 0x5A, the first described offset-9 store supplies 0x5A. The subsequent store supplies zero under the stated shift interpretation. Both writes belong to the trace.

4. **Publication-base snapshot.** If publication-base storage overlaps the word destination at fixed address 0x60, publication uses the value sampled before the 0x20 write, not a value reconstructed afterward.

5. **Late aliasing boundary.** If fixed address 0x3A overlaps a byte of retained-base offset 0x14, that capture reflects the intervening byte write according to actual byte order. The preceding 0xA9 and scaled-link-base offset-0x74 captures are not retroactively changed.

6. **Independent 0x67 samples.** If an intervening computed store changes fixed address 0x67 between the two later adjusted-base offset-9 stores, the second store uses the newly sampled byte. Reusing the first sample is not equivalent.

7. **Cross-field transfer, not restoration.** If retained-base offsets 0x14 and 0x54 initially differ, the later offset-0x54 write uses the captured offset-0x14 word. Acceptance does not require recovery of the former offset-0x54 contents. The corresponding publication-base offset-0x74 write uses the adjusted-base offset-4 capture.

8. **Late failure.** If a late address is unsupported, no rollback or explicit error result is promised. If all prior operations complete, the final target receives 0x72 in its first supplied position.

## Uncertainties

The following remain **documented_only**:

- Executable fidelity of the supplied representation.
- Dependency identities, calling conventions, unspecified argument positions, and secondary-result interpretation.
- Signed arithmetic, overflow, address wrapping, alignment, byte order, and variable-shift semantics.
- Validity and special behavior of low-address storage.
- Aliasing, external modification, and memory-mapped read/write effects.
- Exact repeated-publication cardinality within this contract.
- Record layouts, ownership, lifetime, and application purpose.
- Fault handling and final-target return behavior.

These limitations do not justify adding validation, assuming independent fields, coalescing repeated writes, treating cross-field copies as restoration, or replacing separate fixed-storage samples with one cached value.

## Evidence

Evidence consists solely of the supplied static representation. The prior draft, reviewer feedback, and embedded comments are not independent authority.

The visible operations support the described widths, transformations, call ordering, fixed-storage sampling boundaries, cross-field source provenance, repeated writes, and final four-word invocation.

The critical late ordering is directly visible: the fixed-address 0x3A write precedes both later field captures; publication-base sampling precedes the fixed-address 0x60 write; and fixed-address 0x67 is sampled separately at three distinct points with intervening accesses.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed. No independently verified provenance or snapshot hash is asserted.
