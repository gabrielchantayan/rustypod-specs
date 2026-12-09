<!-- Trusted provenance: F-64aa1c79fcc3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-64aa1c79fcc3

## Purpose

F-64aa1c79fcc3 performs an ordered sequence of indirect calls, transforms returned bit patterns, updates memory through computed and fixed addresses, and ends with an unresolved indirect transfer.

The supplied static representation does not establish a domain-level purpose. Repeated offsets and character-like constants do not establish formatting, parsing, allocation, initialization, or collection semantics.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, transformations, arguments, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** behavior not resolved by the supplied evidence.

All behavioral requirements are conditional on the static representation accurately reflecting execution. No runtime tests have been performed.

## Interface

### Entry and completion

The represented interface has no explicit parameters and no explicit return value. Implicit inputs include incoming control-flow state, dependency results, additional post-call register contents, fixed storage, and memory reachable through derived addresses.

The first indirect target depends on incoming control-flow state. The final operation receives four represented arguments. A return is represented after that operation, but whether the operation actually returns is **documented_only**.

There is no explicit success indicator or error result.

### Widths and layout

| Quantity | Established representation |
|---|---|
| Explicit byte access | 8 bits |
| Explicit halfword store | 16 bits |
| Explicit word access and principal address values | 32 bits |
| Composite dependency result | 64 bits |
| Value converted from fixed storage at 0x05 | Unsigned 32-bit value after conversion; underlying load width unresolved |

Composite results are numerically separated into low and high 32-bit words. This does not establish memory byte order or a serialized layout.

Byte stores retain the low eight payload bits. Explicit unsigned byte loads produce values from 0 through 255; conversion to a word zero-extends them. A halfword store affects two bytes, and a word store affects four bytes, subject to platform access rules.

Offsets are byte displacements. Repeated offsets do not establish a common structure type. Bases may originate from calls, word loads, byte loads, scaling, or fixed storage.

### Preconditions

No visible validation checks indirect targets, addresses, alignment, access permissions, arithmetic ranges, or storage extent.

Completion requires every reached call target and memory access to be valid in the execution environment. These are environmental preconditions, not checks performed by this function. No ownership or lifetime guarantee is established for any address.

## Behavior

### Indirect-call phase

An extensive straight-line sequence of unresolved indirect calls precedes the direct memory-update phase. The first target is formed from incoming control-flow state with a displacement of 0xFFE. Later targets predominantly use embedded control-flow references with the same displacement.

Represented boundaries include:

- Calls with no explicit arguments.
- Calls with one through four explicit word arguments.
- Single-word results.
- Composite 64-bit results.
- Additional post-call register values consumed without a complete established interface.

Calls without explicit arguments are not assumed pure or independent of machine state. Earlier results remain relevant across intervening calls; nearby newer results are not interchangeable with retained ones.

No visible branch or loop controls this phase. Dependencies can nevertheless fault, fail to return, or change memory and global state.

### Bit transformations and arithmetic

Arguments commonly use 32-bit left shifts by 8 or 14 bits. Other represented left shifts extend through 31 bits. Masks retain fields of widths including 1, 11–22, and 24 bits. Unsigned right shifts zero-fill.

Some composite results undergo unsigned shifts by 32, 34, 36, or 44 bits before a word-sized result is used. Shifting a composite by 34, for example, differs from shifting its low word by two.

The contract preserves:

- Whether masking occurs before or after a shift.
- Whether an intermediate has already been reduced to 32 bits.
- Distinctions between signed and unsigned right shifts.
- Explicit zeros, argument positions, and duplicated arguments.
- The identity of retained results used in later transformations.

For unsigned 32-bit operations, discarded high bits are not recovered by later shifts. Under a 32-bit logical bit-vector interpretation, successive left shifts totaling at least 32 discard all original bits. Signed overflow, signed left shifts outside their portable arithmetic domain, and exceptional shift counts remain **documented_only** at the machine level.

### Initial direct effects and the fixed read at 0x05

The first explicit direct write places a retained word at offset 0x14 from the high word of the final composite result. A byte store to another derived base plus 9 follows. A word store then targets the final low result word scaled by 256, plus 0x54, before a second byte store reaches the earlier offset-9 destination.

Both byte stores belong to the represented trace.

Early subsequent effects clear a derived word at offset 0x14, load a byte at offset 5, and store that byte as a zero-extended word at offset 0x34. Another small derived base receives repeated word clears at offset 0x14 and repeated byte stores at offset 0x15. These ranges overlap.

A word loaded from a previously cleared offset-0x14 location becomes an address base. It is zero only if intervening aliases and environmental behavior leave that word unchanged.

**After the two early repeated offset-0x15 byte stores, the function reads fixed storage at 0x05 and converts its value to unsigned 32 bits. It retains that converted value as an address base before writing the byte at fixed address 0x01.** The excerpt does not declare the storage type at 0x05. Neither an 8-bit load nor a 32-bit load is established merely by the conversion.

The retained base controls:

- A byte store at offset 0x15, carrying the low byte of the earlier small retained quantity.
- A later word load at offset 0x54, whose old value is retained.
- A word replacement at that same offset 0x54, using the earlier loaded clear-derived value.

Intervening writes include an offset-0x11 byte update, an offset-0x54 word update through another base, and an offset-0x11 byte clear. The retained base is not reloaded from 0x05 for its later accesses.

### Retained values and scaling relationships

The following descriptive roles identify values without implying object types or ownership:

| Role | Meaning |
|---|---|
| Retained loaded word | Old word read at offset 0x54 of the unsigned base obtained from 0x05 |
| Adjusted quantity | Four times the retained loaded word, reduced by 150 |
| Staging base | Four times the adjusted quantity |
| Linked word | Later offset-0x74 word obtained through an explicitly loaded byte-derived base |
| Doubled linked base | Twice the linked word |
| Fourfold linked base | Four times the linked word |
| Publication base | Word read from the separate designated publication-base global |

These scaling relationships describe represented word-sized calculations, not unbounded mathematical integers. Signed arithmetic portability remains subject to the uncertainty stated above.

Before the subtraction, direct effects follow references at offsets 0x74 and 0x64, publish addresses into their own offset-based fields, and repeatedly overwrite fields at offsets 9, 0x14, 0x15, 0x24, 0x44, and 0x54.

Some word loads use a zero-extended byte as their base and add 0x74. Such a byte has address significance, not merely character significance. Repeated byte loads cannot generally be replaced with a cached byte when intervening stores might alias them.

### Meaningful fixed-storage writes

The fixed locations have established payload relationships, not merely established destinations:

- **0x01, byte:** low byte of the early doubled small derived base, after the read and unsigned conversion from 0x05.
- **0x54, word:** twice the retained loaded word. This occurs between an offset-0x14 store of an earlier transformed value and subsequent offset-0x14 stores of the retained loaded word.
- **0x15, byte:** low byte of the same doubled small derived base used for 0x01. Before this fixed write, two derived offset-0x15 stores carry the low byte of four times the retained loaded word.
- **0x60, word:** 0x20, after the publication-base global has been loaded.
- **0x3A, byte:** low eight bits of eight times the retained adjusted quantity plus 0x30, after the repeated publication block.
- **0x67, byte:** low byte of a retained word read at fixed address 0xA9.
- **0x21, byte:** a fresh read from byte storage at 0x67, not a guaranteed copy of the original retained 0xA9 low byte.

Other computed accesses can alias these fixed locations.

### Constant writes and publication block

Before publication, the function stores 0x3A using three widths:

- One byte at four times the linked word.
- One halfword at eight times the linked word.
- One word at the fourfold linked base plus 0x20.

At the staging base plus 0x20, four word writes carry, in order, 0x20, 0x2F, a zero-extended byte read from the staging base plus 4, and 0x20 again. The byte read occurs after the 0x2F write and before its own word publication.

The separate publication-base global is loaded after this four-write sequence and **before** the fixed word write of 0x20 at 0x60. The loaded publication base is retained across the repeated block.

Each publication consists of this ordered access pattern:

1. A word store of the fourfold linked base at a scaled destination plus 0x54.
2. A byte store of the staging base’s low byte at publication base plus 0x19.
3. A byte store of the publication base’s low byte at staging base plus 0x11.
4. A word store of the scaled destination at publication base plus 0x34.

The first scaled destination is eight times the retained loaded word. Later repetitions use eight times the adjusted quantity.

Destinations do not visibly advance as an array traversal. The exact publication multiplicity is **documented_only** here; the represented repetition is not permission to collapse the block into one final-state update.

### Post-publication reads and fixed write at 0x3A

The post-publication boundary has an established order:

- The fixed word read beginning at 0xA9 occurs first.
- A word read at fourfold linked base plus 0x74 follows.
- The fixed byte write at 0x3A then receives the low byte of eight times the adjusted quantity plus 0x30.
- Only afterward are words retained from doubled linked base plus 0x14 and staging base plus 4, in that order.

Thus neither of the latter two reads may be moved before the 0x3A write without an aliasing proof. The fixed 0xA9 word remains a retained value for later uses.

Subsequent updates include byte stores at doubled linked base plus 0x0D and staging base plus 8, 0x0D, and 9. The offset-8 payload is 0x6C. A word store at doubled linked base plus 0x54 precedes the fixed byte store at 0x67.

### Fixed byte storage at 0x67 is reloaded

The function stores the retained 0xA9 word’s low byte at 0x67. Its later consumers use **three distinct byte reads** of that location.

**First read: fixed destination 0x21.** A word load at doubled linked base plus 0x44 intervenes between the store to 0x67 and the read from 0x67. The read supplies the byte written to 0x21.

**Second read: first later staging offset-9 store.** Before this read, the function:

- Writes the low byte of the offset-0x44 loaded word at staging base plus 0x10.
- Replaces publication base plus 0x54 first with that loaded word and later with the staging base.
- Performs a byte store at doubled linked base plus 1 using a signed right shift.
- Loads a word at staging base plus 0x40, copies the previously retained staging offset-4 word to publication base plus 0x74, and stores the offset-0x40 word at staging base plus 0x10.
- Stores the doubled linked base at publication base plus 0x44.

The function then reads 0x67 anew for the byte store at staging base plus 9. These intervening writes may alias 0x67.

**Third read: second later staging offset-9 store.** After the second read’s destination write, the function writes a retained low-byte payload at doubled linked base plus 9, stores the retained 0xA9 word at staging base plus 0x44, and loads a word at staging base plus 0x54. It then reads 0x67 again for another byte store at staging base plus 9.

The original low byte, the value read for 0x21, and the value read for the first later offset-9 store are not safe substitutes for subsequent reads. The final staging offset-9 value is also not necessarily this third read’s value: a later byte store replaces it with the low byte of the loaded offset-0x54 word.

### Final updates and transfer

The loaded staging offset-0x54 word becomes another base. The function updates its offsets 0x0D and 0x11 with low-byte payloads and writes the word value 100 at its offset 0x54.

The doubled linked base’s offset-0x54 word is restored from the word retained immediately after the 0x3A write. Further reads include staging base plus 0x14, doubled linked base plus 4, and offsets 0x64 and 0x74 of the latter loaded base.

A halfword value 0x65 is written at twice the word loaded from doubled linked base plus 4. Near the end, a loaded word is published at another derived base plus 0x54, and that derived base is written as a word at twice the published word.

The final unresolved transfer receives:

1. 0x72.
2. The word loaded at offset 0x64 from the base obtained through doubled linked base plus 4.
3. The retained post-publication word from doubled linked base plus 0x14.
4. The later word loaded at offset 0x74 from the base obtained through doubled linked base plus 4.

No explicit direct memory access follows the transfer.

## Side effects

The function performs mixed-width reads and writes through computed addresses and fixed storage. Aliasing is unrestricted by the evidence.

A byte store can alter a later word load; a word store can overwrite earlier byte fields. In particular, offset 0x15 overlaps the word beginning at offset 0x14. Numerical interpretation of overlapping stores depends on byte order.

The ordering described here is the represented access order. It does not establish hardware atomicity, barriers, synchronization, or observability of every access to concurrent ordinary-memory readers.

There is no visible transaction boundary, rollback, or recovery path. Invalid targets, invalid accesses, or nonreturning dependencies can leave partial effects.

No allocation, release, reference-count operation, or ownership transfer is established. Dependencies may have additional resource and global-state effects.

## Dependencies

| Opaque ID | Scope | Established boundary |
|---|---|---|
| F-U01 | Indirect sites preceding direct memory effects | Ordered calls with varying represented arguments and result widths |
| F-U02 | Final unresolved transfer | Four represented arguments; return behavior unresolved |

F-U01 identifies a family of unresolved sites, not one known function. F-U02 is not established as distinct from all possible F-U01 targets.

Neither ID implies purity, global preservation, a standard calling convention, memory ownership, or successful return.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Fixed read and retained address base

If conversion of the value read at 0x05 yields 0x00001200, the dependent accesses use addresses 0x1215 and 0x1254. The read precedes the byte write at 0x01. Changing storage at 0x05 afterward does not itself change the retained base.

This criterion does not determine how many bytes were loaded at 0x05.

### Fixed payloads

If the retained loaded word is 7, the fixed word write at 0x54 carries 14. If the doubled small derived base is 0x1A8, the fixed byte writes at 0x01 and 0x15 carry 0xA8.

If the adjusted quantity is 3, the fixed byte write at 0x3A carries 0x48. It follows the 0xA9 and fourfold-linked offset-0x74 reads and precedes the retained doubled-linked offset-0x14 and staging offset-4 reads.

### Reload-sensitive behavior

Suppose the retained 0xA9 word ends in 0xAB. The initial byte store at 0x67 carries 0xAB. If permitted aliasing writes subsequently make the three reads of 0x67 return 0xAB, 0x34, and 0x56, the corresponding destination payloads are 0xAB at 0x21, then 0x34 and 0x56 at the two later staging offset-9 stores.

Reusing 0xAB for all three consumers fails this criterion.

### Width and transformation

A composite result with low word 1 and high word 2 supplies 0x100 and 2 at a boundary requiring low-word-left-shift-by-8 and unchanged high word.

Masking 0xFF123456 to 24 bits before shifting left six produces 0x048D1580. A byte payload of 0x123456AB stores 0xAB; an unsigned loaded byte 0xFE becomes word payload 0x000000FE.

### Trace-sensitive updates

The staging offset-0x20 word writes retain their four payloads and intervening byte read. Each publication retains word–byte–byte–word order. Matching only final memory contents does not establish the represented access behavior.

## Uncertainties

The following remain **documented_only**:

- Domain-level purpose and intended external outcome.
- Accuracy of represented function boundaries and control flow.
- Complete indirect-target identities, interfaces, and implicit inputs.
- Whether composite results represent one value or multiple register outputs.
- Storage type, load width, and pre-conversion interpretation at 0x05.
- Byte order, alignment requirements, and exceptional-access behavior.
- Signed overflow, signed-shift behavior, and shift counts outside the ordinary word range.
- Validity and meaning of low-memory accesses.
- Exact publication repetition count.
- Dependency effects on globals, ownership, resources, and control flow.
- Whether the final operation is a returning call or another transfer form.

These unknowns do not erase the established fixed-global payloads, retained conversions, fresh reads of 0x67, or ordering boundaries.

## Evidence

This contract derives from the supplied static representation. Embedded comments, the prior draft, and reviewer feedback are not independent behavioral authority.

Established evidence includes explicit access widths, conversions, offsets, constants, payload relationships, retained-value uses, and represented ordering. Initialization, linking, and formatting remain possible interpretations rather than established intent.

No implementation inspection beyond the supplied material, dependency inspection, runtime observation, smoke execution, or acceptance testing was performed. No snapshot hash or independently verified provenance is asserted.
