<!-- Trusted provenance: F-93f0c6dcab23; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-93f0c6dcab23

## Purpose

F-93f0c6dcab23 performs an ordered finite prefix of indirect calls and memory updates, then enters an unconditional repeating sequence. No higher-level application purpose is established.

Its observable contract is **state mutation followed by indefinite processing**, conditional on successful memory accesses and returning dependencies. Initialization or control activity is plausible inferred intent, not an acceptance requirement.

The four declared arguments do not fully determine behavior. Incoming machine state, independently evaluated global storage, primary call results, and secondary result channels also affect execution.

This specification describes static evidence in the supplied representation. It does not establish that every represented operation accurately reflects the underlying executable.

## Interface

### Explicit inputs

| Argument | Represented width | Visible role |
|---|---:|---|
| First | 32 bits | No direct use shown. |
| Second | 32 bits | No direct use shown. |
| Third | 32-bit address | Writable halfword address; also treated numerically to derive other addresses and stored values. |
| Fourth | 16 bits | Halfword pattern written to several third-argument-derived destinations. |

The third argument is represented as addressing signed 16-bit storage. Its original contents are not visibly read before the initial writes. Address multiplication operates on its numeric byte address, not on an element index.

No buffer size, capacity, memory-range description, or explicit context accompanies these inputs.

### Additional incoming dependencies

Execution also consumes:

- An incoming control-flow-related address used to construct the first indirect target.
- An incoming 32-bit quantity shifted left by four for the first call.
- An incoming signed 16-bit quantity shifted left by five for early halfword stores.
- Global values and opaque call outputs, including secondary machine-state outputs.

These are dependencies of the displayed behavior, not established additions to a public calling convention.

### Output, termination, and errors

No explicit return value or normal return path is shown. If the finite prefix completes and all subsequent operations succeed, execution remains in the terminal loop.

No local validation, diagnostic, error status, rollback, or exception recovery is visible. A faulting access, invalid indirect target, or nonreturning dependency can prevent further progress after earlier side effects have occurred.

### Preconditions and ownership

Every reached call target must be executable. Every reached read or write must be valid for its represented width. Validity of the original third-argument address alone is insufficient.

The prefix includes unconditional halfword writes to numeric address zero. Environments that reject those writes cannot complete the visible prefix normally.

Alignment, mapping, permissions, and low-address semantics are unspecified. No allocation, release, ownership transfer, or lifetime extension is established. Passing a computed address to an opaque dependency does not establish whether that dependency borrows, retains, consumes, or releases anything.

## Behavior

### Widths and interpretation

The representation distinguishes 8-bit byte, 16-bit halfword, and 32-bit word accesses. Some call results are represented as 64 bits, with lower and upper 32-bit portions consumed separately.

Address formulas below describe numeric byte addresses. Store narrowing retains the low 8 or 16 bits. Selection bytes are unsigned and widened without sign extension.

Unsigned 32-bit operations support the stated masks, logical right shifts, and bounded extractions. Signed left shifts and signed multiplication do not independently establish portable overflow semantics. Exact behavior where these operations overflow, or shift negative signed values, is **documented_only**; unconditional modular arithmetic is not assumed.

Reads, writes, and intervening calls remain distinct events. Equal address formulas do not justify combining accesses, and a previous global clear does not establish the value of a later read.

### Entry calls and explicit-input writes

Four indirect calls precede the first visible store:

- The first receives twice the third argument’s numeric address and the additional incoming 32-bit quantity shifted left by four.
- The second has no explicit arguments.
- The third receives twice the third-argument address in both argument positions.
- The fourth has no explicit arguments.

After these calls return, the initial halfword writes occur in this order:

1. The fourth argument at twice the third-argument address.
2. The incoming signed quantity shifted left by five, narrowed to 16 bits, at the original third-argument address.
3. Eight alternating pairs of writes at 128 times and 64 times the third-argument address.

For the 128-scaled destination, the first four pairs write the fourth argument; the last four write zero.

For the 64-scaled destination, the first pair writes the incoming signed quantity shifted left by five. The other seven pairs write the low 16 bits of the third-argument address shifted left by seven.

There are no visible intervening calls within this initial store sequence. Repetition and ordering remain significant even where final ordinary-memory contents would be identical.

### Three early global reads and six halfword clears

An early 32-bit global address source is evaluated **three separate times**, before the first of the next six halfword writes:

- The first read is retained for four later destinations.
- The second read determines the destination for the second write.
- The third read determines the destination for the first write.

The six zero halfword writes then target, in order:

| Write | Address source |
|---|---|
| First | Third read multiplied by 64 |
| Second | Second read multiplied by 32 |
| Third | First read multiplied by 1,048,576 |
| Fourth | First read multiplied by 524,288 |
| Fifth | First read multiplied by 1,048,576 |
| Sixth | First read multiplied by 524,288 |

No opaque call separates the three reads, but that alone does not prove equal values. Treating them as one snapshot requires an ordinary, stable-storage assumption that is not supplied.

A separate control-storage location is then explicitly cleared.

### Call-driven halfword construction

The following region interleaves indirect-call chains with further clears of the control storage. Early calls receive zero arguments; later calls consume previous results, including a result shifted left by eight and results repeated across argument positions.

Subsequent chains obtain two-part results, pass their lower and upper 32-bit portions onward, and derive addresses from shifted portions. Visible shifts include 2, 8, 16, 18, 19, 21, 25, and 28 positions. These transformations do not establish a conventional pointer or object layout.

Several groups use an address derived by shifting an upper result portion left by 16. Halfword destinations include:

- Twice that derived address.
- The derived address plus its low 24 bits shifted right by 14.
- The derived address itself.
- The derived address multiplied by 256.
- That 256-scaled address plus another call result.

Values include zero, narrowed shifted addresses, and a halfword retained from an earlier group. In the first such group, the twice-address destination is written with zero and then with the narrowed address shifted left by two. Later groups retain distinct zero and carried-halfword writes rather than one uniform update.

Some writes occur before a call and others after it. Address and value snapshots retained across those calls remain distinct from subsequent memory reads.

A later group additionally extracts an address by masking an earlier address to 24 bits and shifting right by eight. It writes through twice this extracted address and through the extracted address itself, then resumes writes through the earlier address. Additional paired clears use the earlier address’s unsigned upper 16 bits scaled by 8,388,608 and 4,194,304.

### Zero-address writes and secondary result channels

A subsequent region initializes its relevant working quantities to zero, passes zero-derived arguments through calls, and performs twelve consecutive halfword zero stores whose displayed destinations all reduce to numeric address zero. No null guard or conditional bypass is shown.

After another control-storage clear, a call chain provides an address used for a zero halfword write at twice that address, followed by one at the address itself.

Four following groups use addresses supplied through secondary result channels:

- The first three groups each write two pairs of zero halfwords.
- The fourth writes one pair.
- Each pair writes at twice the supplied address before writing at the supplied address.

The secondary output is not interchangeable with the primary return value. Its public interface is unresolved.

A different state-storage location is then explicitly set to zero immediately before the long byte/word-update region.

### Byte selection and word layouts

A recurring byte update reads an unsigned byte from a computed address and uses that byte’s numeric value as the base for a write at offset 17.

For this specific shape, the write destination is between numeric addresses 17 and 272 inclusive. The selection byte is not a full-width pointer, and no additional pointer base is shown.

Updates write the low byte of a loaded word, a shifted result, or zero. Many write/clear pairs have opaque calls between them. A later selection-byte read can therefore choose a different destination; the later clear need not clear the earlier write.

The finite prefix repeatedly combines these updates with word accesses and calls. Word accesses commonly use offset 20 from bases scaled by 4, 8, 16, 512, or 4,096. Values include zero, widened selection bytes, scaled call results, retained global values, and independently loaded words.

Other established access shapes are:

| Offset or shape | Visible use |
|---|---|
| Base plus 1 | Unsigned selection-byte reads; also direct byte writes in some groups |
| Base plus 17 | Byte writes, including direct writes not mediated by selection bytes |
| Base plus 20 | Numerous 32-bit reads and writes |
| Base plus 28 | Byte write of a narrowed address-derived value |
| Record base and base plus 4 | Two word reads from a computed record |
| Record base plus 12 | Interior address supplied to opaque calls |

These shapes do not prove a common structure, allocation, ownership model, or record boundary.

Later record-based groups read a word used to select a byte through a 1,024-scaled address, and another word supplying the byte value. Calls intervene before the selection is read again for a clear or a shifted-value write. Retained record contents and refreshed selection bytes must not be conflated.

### Later state-storage dependencies

The state storage cleared immediately before the byte/word region has the following distinct later uses:

1. A read is retained across calls and shifted left by five for a later word store.
2. Much later, the storage is explicitly cleared again.
3. After another call chain and a zero word write, a fresh read is retained. This retained value supplies subsequent byte writes and call arguments, including shifts left by two, right by six, and right by 22.
4. After further calls and memory operations, the storage is independently read again to construct an address multiplied by 33,554,432. A subsequent word write uses offset 20 from that computed address.

The last address calculation uses the final independent read, **not** the retained value from the third event. Neither read is established as zero: opaque calls intervene after the clear, and additional operations separate the two reads.

In the final portion of this sequence, a word is loaded through an address formed from a separately retained address-source value multiplied by 64. That loaded word is written at its own four-scaled address plus 20. Only then is the independent state-storage read used for the 33,554,432-scaled destination construction.

### Separately evaluated address-source storage

Another global supplies address-like values. Its declaration and storage width are absent. It must not be characterized as byte-sized or otherwise narrow.

Three separate evaluations are visible:

- An earlier read is converted to a 32-bit unsigned quantity and used for a zero byte write at offset 17. Its retained value also affects calls and later selection-address calculations.
- Much later, a direct read supplies the base of an offset-17 write containing the low byte of the retained state-storage snapshot.
- After intervening calls, another read is captured as an unsigned 32-bit quantity. It supplies an offset-17 write containing the retained state snapshot shifted right by 22, then later address calculations, including the 64-scaled word-read address described above.

These evaluations are not established as equal. Unlike byte-selected destinations, their offset-17 destinations are not proven restricted to addresses 17 through 272.

Whether this storage overlaps any explicitly cleared location is unresolved.

### Fixed address 68 and the later computed read

There are **three independent 32-bit reads at numeric address 68**:

1. After a retained base receives byte value 8 at offset 17, the first read supplies an argument to a call that also receives a shifted word loaded through that retained base.
2. After intervening calls, the same retained base receives byte value 5 at offset 17. The second read supplies a separate call.
3. Much later, the third read supplies a word store at eight times a fresh call result plus 20.

These are not one captured value reused throughout. Opaque calls and writes separate them.

After the third fixed-address read, an extracted value is formed from the associated unsigned 32-bit call result: retain its low 30 bits, then shift right by 20. A later word read occurs at numeric address **68 plus that extracted value**, and its result supplies another word store.

The extraction is between 0 and 1,023, so this computed read starts between addresses 68 and 1,091. It is still a separate read even when the extraction is zero. Alignment and validity are not guaranteed.

### Shifted-result storage and terminal repetition

A separate global destination receives an unsigned call result shifted right by 18. Under the displayed 32-bit interpretation, the stored value ranges from 0 through 16,383.

The final region initializes an index-like quantity to zero and never visibly advances it. Consequently, its selection-byte reads address numeric location 1.

Before the loop, a call result shifted left by two supplies a retained 32-bit value. The function reads the selection byte at address 1 and writes the low byte of that retained value at the selected numeric base plus 17.

Each iteration contains two chains of five indirect calls:

- The first chain begins with the retained shifted value and the retained selection byte shifted left by 18.
- After that chain, address 1 is read again. At the newly selected base plus 17, a byte is written from a separate retained unsigned value shifted right by 22.
- The second chain begins with the first chain’s result shifted left by two.
- The second chain’s final result, shifted left by two, becomes the next iteration’s retained shifted value.
- The separate value supplying the right-shifted byte write is assigned zero before repetition.

Initially, that separate value equals the pre-loop shifted value. Thus, the first loop write depends on the pre-loop result; later loop writes explicitly store zero.

The selection retained after one iteration’s read supplies the next iteration’s first call. There is no additional selection read at the loop head. No exit or normal completion is visible.

## Side effects

Direct effects include ordered halfword writes, byte-selection reads, low-address byte writes, computed word accesses, global clears and reads, and storage of a shifted result.

Distinct formulas can alias. Earlier stores may therefore affect later reads, including global reads if storage overlaps. Opaque dependencies may change accessible memory between visible operations.

Repeated accesses are not contractually collapsible into final-memory effects. This matters for changing storage, aliasing, and write-sensitive mappings.

No synchronization, transaction boundary, rollback, or cleanup guarantee is established. Failure can leave every already-completed effect in place.

## Dependencies

The only supplied opaque function identity is F-93f0c6dcab23. No opaque IDs are supplied for its indirect callees, so their identities remain unresolved rather than receiving invented names.

Visible dependency roles include accepting explicit arguments, producing primary results, producing two-part 64-bit-represented results, and exposing secondary machine-state results.

No dependency is assumed pure, returning, infallible, globally preserving, or memory-owning. Repeated target-construction patterns do not establish identical targets or interfaces. No direct recursive call to F-93f0c6dcab23 is established.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Initial propagation.** With fourth argument 0xABCD, returning entry calls, and valid destinations, the first store writes halfword pattern 0xABCD at twice the third-argument address.

2. **Narrowing.** A third-argument address of 0x00000200 shifted left by seven produces 0x00010000; the corresponding halfword store writes 0x0000.

3. **Independent early reads.** If the early global’s three reads yield 1, 2, and 3, the six clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one snapshot would be incorrect.

4. **Unsigned selection.** A selection byte of 0xFE causes its offset-17 write at address 271, not at a negative-base address.

5. **Changed selection.** Selection values 3 and 9 across an intervening call produce destinations 20 and 26. A later clear at 26 does not establish clearing at 20.

6. **Independent late state reads.** If the retained state read yields 3 and the later independent read yields 1, the retained byte/call uses remain derived from 3, while the later word destination is 33,554,452, assuming valid arithmetic and accesses.

7. **Unrestricted global-derived bases.** If the two late address-source evaluations yield 0x1000 and 0x2000, their direct byte destinations are 0x1011 and 0x2011. Subsequent retained-base calculations use 0x2000.

8. **Separate address-68 observations.** If the three fixed reads yield different word patterns, the two calls receive their respective first and second patterns; the later word store receives the third. A subsequent computed read obtains its own value, even if its address also equals 68.

9. **Zero-address failure.** If the first reached zero-address store faults, the later byte/word region is not reached through normal visible flow. No recovery is established.

10. **Loop transition.** If the pre-loop shifted value is 0x00400000, the first loop byte write stores 1. Later iterations store zero at their newly selected destinations, provided execution continues successfully.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose, intended environment, and accuracy of the represented entry interface.
- Exact machine behavior for signed overflow and signed shifts.
- Endianness, alignment, mapping, and low-address access behavior.
- Whether storage is ordinary memory, device-visible memory, or mixed.
- Global declaration widths where absent, overlap, and external mutation rules.
- Indirect dependency identities, interfaces, memory effects, and ownership behavior.
- Meaning and validity of secondary result channels.
- Object boundaries, lifetimes, and interpretation of record-like offsets.
- Whether repetition and nontermination are intended behavior or representation artifacts.

Stable-storage equivalence is an additional assumption, not established evidence. Unknown callee effects must not be replaced with global-preservation or memory-management assumptions.

## Evidence

Established claims derive from the supplied static representation’s access widths, separate evaluations, address expressions, call ordering, retained-result dependencies, explicit assignments, and unconditional terminal repetition.

Notices about omitted unreachable regions and overlapping global symbols limit completeness and layout confidence. They do not establish behavior for omitted regions or resolve aliases.

No implementation access, dependency inspection, machine-instruction review, or runtime tests have been performed. Acceptance examples describe conditional consequences of static evidence, not observed executions.
