<!-- Trusted provenance: F-902abdc7bf4a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-902abdc7bf4a

## Purpose

F-902abdc7bf4a invokes an ordered chain of indirect dependencies, transforms their explicit and implicit results, modifies result-dependent storage, and invokes an unresolved terminal dependency.

The supplied representation does not establish an application-level purpose. Numeric constants, address arithmetic, and repeated offsets do not establish initialization, serialization, rendering, allocation, or any particular data structure.

This contract distinguishes:

- **Established static evidence:** represented dependencies, value conversions, explicit memory-access widths, arithmetic relationships, and access ordering.
- **Inferred interpretation:** consequences conditional on 32-bit bit-vector arithmetic or other stated assumptions.
- **documented_only:** properties not established sufficiently to impose unconditional behavioral requirements.

All later behavior depends on earlier dependencies returning and earlier accesses succeeding. No runtime tests have been performed.

## Interface

### Inputs

The represented interface has no explicit parameters. Effective inputs include:

- Incoming machine state supplying the first indirect target and an early preserved-register value.
- Primary dependency results, represented 64-bit results, and secondary machine-result channels.
- Existing storage reached through result-derived addresses.
- Fixed-address global storage whose declarations are not supplied.
- A global value captured as a 32-bit signed quantity before repeated updates.
- Machine state supplying the terminal indirect target.

An empty represented argument list does not prove that a dependency consumes no implicit inputs.

### Outputs and completion

No scalar return value is established. Observable outputs include dependency invocations, their represented arguments, direct memory accesses, and any effects produced by dependencies.

The terminal dependency receives four represented word arguments, in this order:

1. Constant 0x72.
2. A saved word from offset 0x64 of a late pointer-derived base.
3. A word saved earlier from offset 0x14 of the double-selected base defined below.
4. A separately saved word from offset 0x74 of the late base used for the second argument.

An ordinary return is represented after that dependency returns. Target selection, whether the dependency returns, and whether ordinary return is reachable remain **documented_only**.

### Widths and layout

Explicitly typed indirect accesses establish these represented widths:

| Quantity or operation | Width |
|---|---:|
| Explicit byte access | 8 bits |
| Explicit halfword store | 16 bits |
| Explicit word access | 32 bits |
| Address-bearing arithmetic quantity | 32 bits |
| Selected dependency result | 64 bits |
| Low or high half of that result | 32 bits |

Explicit byte and halfword stores retain the low eight or sixteen source bits. Explicit unsigned-byte loads produce values from 0 through 255 and are zero-extended when converted to a word.

**These rules do not establish the storage-access width of an undeclared global.** A conversion to an unsigned word establishes a 32-bit expression result, not an 8-bit load, a 32-bit load, or zero-extension from storage.

In particular:

- The global at 0x05 is converted to an unsigned 32-bit value used as a base. Its source width, signedness, extension behavior, and resulting base range are **documented_only**. It is not established to be byte-derived.
- The global at 0xa9 supplies a captured 32-bit quantity. That capture does not establish a 32-bit storage read.
- The repeated-update global supplies a captured signed 32-bit quantity. Its backing storage width and source conversion are unresolved.
- Global destinations at 0x01, 0x15, 0x54, 0x60, 0x3a, 0x67, and 0x21 have no supplied declarations. Narrowing a source before assignment does not establish a narrow destination write.
- Each read of the global at 0x67 is distinct. Its storage width and signedness are unresolved; conversion into an explicit byte destination retains only the resulting low eight bits.

Offsets are byte displacements, not established structure members. Common word offsets include 0x04, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. No object extent or non-overlap guarantee follows.

Endianness, alignment requirements, atomicity, address mapping, and volatile semantics remain **documented_only**.

### Preconditions and errors

Successful progression requires executable targets, compatible calling conventions, usable implicit result channels, readable sources, and writable destinations. The environment must support the executed low-address accesses.

No explicit validation, error return, rollback, or recovery branch is represented. An invalid access does not imply clean rejection or a particular exception.

## Behavior

### Dependency chain and arithmetic

The initial phase is a long straight-line sequence of indirect calls. Most targets are formed from embedded location values displaced by 0xffe; the first instead uses an incoming return-link value with that displacement. No explicit conditional bypass is represented.

Arguments depend on recent results, retained earlier results, incoming preserved state, and secondary result channels. Transformations include:

- Word left shifts, often by eight.
- Splitting represented 64-bit results into low and high words.
- Shifting a high word before passing it.
- Extracting bits above bit 32 of a 64-bit result.
- Masking low bits before further shifts.
- Logical right shifts of unsigned quantities.
- Repeating one transformed value in several argument positions.
- Passing explicit zeros and shifted zero intermediates.
- Reusing results after intervening dependencies.

A 64-bit extraction above bit 32 is not necessarily the unchanged high word. Likewise, a retained result cannot be replaced by a newer result merely because their widths match.

Under a 32-bit bit-vector interpretation, left shifts and multiplication retain the low 32 bits, and address arithmetic can wrap. Successive shifts can discard all original bits. These are conditional machine interpretations, not portable signed-arithmetic guarantees.

A late variable-count right shift uses a signed-looking word and the low byte of the adjusted base as its count. Counts above 31 are not excluded. Sign propagation and oversized-count behavior remain **documented_only**.

The complete call-by-call interface catalog is not established by this contract. Individual target identities, implicit arguments, and dependency semantics remain unresolved.

### Entry into direct mutation

Late preparation produces a primary result multiplied by 0x02000000, another retained result shifted left by eight, a saved result shifted left by 25, a small index, and a final represented 64-bit result.

The small index comes from a word shifted left by eight, masked to fifteen low bits, and logically shifted right by six. Under 32-bit bit-vector semantics it ranges from 0 through 508 in steps of four; its double ranges from 0 through 1016 in steps of eight. These are arithmetic ranges, not valid-storage guarantees.

Direct mutation starts with a word store of the saved 25-bit-shifted value at offset 0x14 from the final result’s high word. An explicit byte at offset 9 from that saved shifted value receives the high word’s low byte. Before that byte is overwritten with the saved shifted value’s low byte, a word store places the scaled primary result at offset 0x54 from 256 times the final result’s low word.

The scaled primary base’s offset-0x14 word is cleared before its offset-5 unsigned byte is read. The doubled-index base’s offset-0x14 word is then cleared. The captured byte is zero-extended into the scaled base’s offset-0x34 word, after which the scaled base’s offset-0x14 word is read. A further clear at the doubled-index destination precedes two identical byte stores at its offset 0x15.

These access boundaries matter even when later writes overwrite earlier values. Aliasing can change the word read after the clears.

### Global-derived and pointer-dependent mutation

The global at 0x05 is read and converted to an unsigned 32-bit base. No 0–255 range is established for this base. Subsequent behavior uses that converted value for an explicit byte destination at offset 0x15 and an explicit word source and destination at offset 0x54.

A word from the converted base’s offset 0x54 is captured before that location is overwritten. This retained **saved field word** supplies later doubled, fourfold, and eightfold relationships.

Nearby global assignments include:

- At 0x01, an eight-bit-narrowed doubled-index value.
- At 0x54, a 32-bit shifted expression derived from the saved field word.
- At 0x15, an eight-bit-narrowed doubled-index value.

The destination access widths and assignment conversions of these globals remain unresolved.

The intervening pointer-dependent phase follows offset-0x74 words, performs self-derived word stores at offsets 0x14, 0x24, and 0x54, repeats byte and word stores, and replaces shifted values with retained words.

One assignment contains two reads of the same offset-0x74 expression: one supplies a destination base and the other the stored value. Their relative evaluation order is not established. A single cached read is not justified.

Later, an explicitly loaded unsigned byte at offset 5 selects an offset-0x74 word. Another offset-5 byte is read after intervening writes; these captures need not agree.

The remaining phases use these descriptive relationships:

| Contract term | Meaning |
|---|---|
| Saved field word | Retained offset-0x54 word from the converted 0x05 base |
| Adjusted value | Four times the saved field word, minus 0x96 |
| Adjusted base | Four times the adjusted value |
| Global base | Value captured as a signed 32-bit quantity before repeated updates |
| Selected word | Later offset-0x74 word selected through an explicit unsigned-byte load |
| Double-selected base | Twice the selected word |
| Fourfold-selected base | Four times the selected word |

These terms imply no allocation, ownership, valid extent, or independence.

### Constants and repeated updates

Explicit stores place byte constant 0x3a at four times the selected word, halfword constant 0x3a at eight times that word, and word constant 0x3a at offset 0x20 from the fourfold-selected base.

At the adjusted base’s offset 0x20, the word-write history is 0x20, then 0x2f, then a zero-extended explicit byte read from offset 4 of that base, then 0x20 again. The byte read follows the first two stores.

Next, the global base is captured. The global at 0x60 is then assigned numeric constant 0x20 before the first repeated-update group. **This is not an established 32-bit store at 0x60.** Its destination width and conversion require the missing declaration.

The captured global base is not refreshed after this assignment, even if the assignment overlaps its backing storage.

Each repeated group has four ordered effects:

1. A word store at offset 0x54 from an eightfold-derived base, containing the fourfold-selected base.
2. A byte store at global-base offset 0x19, containing the adjusted base’s low byte.
3. A byte store at adjusted-base offset 0x11, containing the global base’s low byte.
4. A word store at global-base offset 0x34, containing the eightfold-derived base.

The first group uses eight times the saved field word. Later groups use eight times the adjusted value. Thus the first group differs in its first destination and fourth stored value.

Later groups repeatedly use unchanged destinations and values; they do not advance through objects. Exact multiplicity is not cataloged here and remains **documented_only** for this contract. This omission does not authorize collapsing represented accesses.

### Finalization boundaries

After the repeated region, the function captures the global at 0xa9 into a 32-bit quantity, then reads the explicit word at fourfold-selected-base offset 0x74. It next assigns the global at 0x3a, before reading words at double-selected-base offset 0x14 and adjusted-base offset 4.

The expression assigned at 0x3a narrows the adjusted value to a character-sized quantity, multiplies by eight, and adds 0x30. Its low eight bits match eight times the adjusted value plus 0x30. The full expression value depends on character signedness; the stored extent and destination conversion depend on the missing declaration. Neither a byte store nor its complete stored representation is established.

The following two word reads must retain their position after that global assignment. Any overlap must be evaluated using the actual destination extent once known.

Subsequent explicit byte writes place the adjusted base’s low byte at double-selected-base offset 0x0d, constant 0x6c at adjusted-base offset 8, and the global base’s low byte at adjusted-base offsets 0x0d and 9. A word store places the double-selected base at its own offset 0x54.

### Distinct observations of 0x67

The low eight bits of the captured 0xa9 quantity supply an assignment to the global at 0x67. Its destination width is unresolved.

The double-selected base’s offset-0x44 word is read before the global at 0x67 is read for assignment to the global at 0x21. Neither global access is established to be byte-wide. The 0x67 read cannot be replaced by the previously assigned narrow source.

The captured offset-0x44 word supplies:

- A byte store at adjusted-base offset 0x10.
- A word store at global-base offset 0x54.
- The variable-count shift whose low byte is stored at double-selected-base offset 1.

Global-base offset 0x54 is then overwritten with the adjusted base.

Two further, separate reads of the global at 0x67 each supply an explicit byte store at adjusted-base offset 9:

- The first follows the offset-0x40 capture and ordered word stores described below, and a word store at global-base offset 0x44.
- Between the two reads are a byte store at double-selected-base offset 9, a word store of the captured 0xa9 quantity at adjusted-base offset 0x44, and a word read at adjusted-base offset 0x54.

Intervening writes may overlap the unresolved storage extent of the 0x67 global. All three observations must remain distinct.

### Ordered final stores and terminal arguments

After global-base offset 0x54 receives the adjusted base, the adjusted base’s offset-0x40 word is captured. The earlier adjusted-base offset-4 capture is stored at global-base offset 0x74 **before** the offset-0x40 capture is stored at adjusted-base offset 0x10. The second store does not perform a fresh read.

The word captured from adjusted-base offset 0x54 becomes a further base. Narrow writes use this base and the low byte of the saved fourfold-selected offset-0x74 word. The saved double-selected offset-0x14 word is restored to double-selected-base offset 0x54. A fresh adjusted-base offset-0x14 word is also captured.

A later word read at double-selected-base offset 4 supplies the late base. A halfword constant 0x65 is stored at twice that base before its offset-0x64 word is read and saved. Through the earlier offset-0x54-derived base, the function stores a byte from the adjusted-base offset-0x14 capture and word constant 100 at offset 0x54.

The late base’s offset-0x74 word is saved. Another word, from double-selected-base offset 0x64, supplies the last base. A byte store at double-selected-base offset 9 precedes the final two word stores:

- The saved late-base offset-0x64 word goes to last-base offset 0x54.
- The last base goes to twice the saved late-base offset-0x64 word.

The terminal dependency then receives the four arguments specified under Interface.

## Side effects

Direct effects include indirect dependency invocation, mixed-width explicitly typed accesses, undeclared-global accesses, pointer chasing, low-address accesses, repeated writes, and overwrites.

No allocation, deallocation, ownership transfer, reference counting, or resource release is established. Receiving an address does not establish its ownership or lifetime.

Dependencies may modify globals, invalidate storage, fail, or transfer control elsewhere. No preservation guarantee is assumed.

There is no represented transaction or restoration path. Failure after an access can leave earlier effects intact. Aliasing, devices, observers, or faults may distinguish repeated and overwritten accesses; the applicable execution model remains unresolved.

## Dependencies

| Opaque ID | Established role | Unresolved properties |
|---|---|---|
| F-U001 | Ordered family of ordinary indirect invocations supplying explicit or implicit results | Individual identities, complete interfaces, effects, errors, preservation, ownership |
| F-U002 | Terminal indirect invocation with four represented word arguments | Target selection, calling convention, effects, return behavior |

F-U001 is a document-local family reference, not a claim that all invocations share one target.

## Acceptance examples

These are conditional static expectations, not executed tests.

### Result width versus source width

If the undeclared 0x05 source were unsigned eight-bit storage containing 0xff, conversion would produce base 0x000000ff.

If it were signed eight-bit storage containing −1, conversion to an unsigned 32-bit value would instead produce 0xffffffff.

Neither declaration is supplied. Acceptance must not impose the first interpretation or a 0–255 base range.

Likewise, capturing the 0xa9 global into 32 bits does not establish that exactly four storage bytes were read.

### Explicit narrowing

Under 32-bit bit-vector semantics, shifting word 0x12345678 left by eight produces 0x34567800. An unchanged high word 0x9abcdef0 remains unchanged.

An explicit byte destination sourced from 0x1234abcd receives 0xcd. An explicit halfword store of 0x65 stores 0x0065; byte placement depends on endianness.

### Small-index boundary

An all-ones source produces index 508 and doubled index 1016. Accessibility does not follow.

### Global-assignment ordering

The global-base capture precedes assignment of 0x20 to the global at 0x60, which precedes the first repeated group. The declaration is required before acceptance can prescribe the 0x60 write’s byte extent.

### Finalization overlap

If the assignment at 0x3a modifies bytes used by either following word read, those reads use post-assignment contents. Moving both reads earlier is not justified.

### Independent 0x67 observations

If intervening writes alter the 0x67 source storage, the value assigned to 0x21 and the low bytes written by the two later explicit byte stores may differ. Acceptance requires their corresponding reads, not one cached value.

### Overlapping stores and failure

If global-base offset 0x74 overlaps adjusted-base offset 0x10, the saved offset-4 word is stored first and the offset-0x40 capture second.

An invalid executed access carries no promise of successful completion, rollback, or a particular error result.

## Uncertainties

The following remain **documented_only**:

- Application purpose, semantic types, object extents, ownership, and lifetime.
- Complete dependency interfaces, effects, implicit inputs, and preservation.
- Signed overflow, signed shifts, character signedness, and oversized shifts.
- Source widths, signedness, conversions, and destination extents of undeclared globals.
- Specifically, the source interpretation and resulting base range at 0x05.
- Endianness, alignment, atomicity, concurrency, and device semantics.
- Address validity and aliasing, including unresolved global extents.
- Complete call-by-call catalog and exact repeated-region multiplicity.
- Terminal target selection and reachable return behavior.

These limitations preclude an unconditional safety guarantee or complete application-level replacement specification.

## Evidence

The supplied static representation establishes explicit typed indirect accesses, represented arithmetic and conversions, retained values, and the ordering boundaries described above.

It does not supply declarations for the fixed-address globals. Conversion into a 32-bit quantity, narrowing a source to eight bits, or assigning a small constant cannot independently establish the corresponding storage-access width.

The ordering evidence includes the global-base capture before the 0x60 assignment; the 0x3a assignment between finalization reads; three distinct reads of 0x67; and the global-base offset-0x74 store before the adjusted-base offset-0x10 word store.

Prior prose, comments, and feedback are not independent evidence of intent. No runtime tests, execution traces, external implementation inspection, or successful-access observations have been performed.
