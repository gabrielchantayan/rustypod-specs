<!-- Trusted provenance: F-7be4cb0cb471; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7be4cb0cb471

## Purpose

F-7be4cb0cb471 performs an ordered sequence of unresolved indirect invocations, then mixed-width memory mutations, then a final four-argument indirect invocation.

The supplied representation establishes access widths, value dependencies, and ordering constraints. It does not establish an application-level operation, text output, object initialization, collection traversal, or protocol. Character-like constants are stored numeric values, not evidence of formatting.

This contract distinguishes:

- **Established static evidence:** operations and dependencies visible in the supplied representation, conditional on its accuracy.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior or detail not fully enumerated here.

All behavior is conditional on execution reaching the relevant operation. No runtime tests have been performed.

## Interface

### Inputs and outputs

No explicit parameters or meaningful return value are declared.

Implicit inputs include incoming link state, an incoming general-purpose machine value, dependency results, initial memory contents, and the unresolved final invocation target. The first indirect target is derived from incoming link state plus 0xFFE. The incoming general-purpose value contributes to an early argument after a five-bit left shift.

Some dependency results are represented as 64-bit quantities with separately consumed lower and upper 32-bit portions. Other secondary machine results have no established language-level return convention.

Observable outputs comprise dependency invocations, direct memory accesses, and dependency effects. The final invocation receives 0x72 and three retained 32-bit words identified under “Completion.”

A return follows that invocation in the representation. Normal completion requires every reached dependency and memory access to complete, and the final dependency to return. No explicit status result, error reporting, recovery, or cleanup path is established.

### Widths, addressing, and preconditions

| Width | Established uses |
|---|---|
| 8 bits | Byte loads and stores; truncation of scalar and address-like values |
| 16 bits | Stores of 0x003A and 0x0065 |
| 32 bits | Word loads and stores, scalars, address-like values, global updates |
| 64 bits | Combined dependency results used for extraction |

Offsets are byte displacements. A “base” is a retained value used to form addresses, not a validated pointer or an established object. Recurring offsets do not prove a structure layout.

Successful execution requires valid indirect targets and accessible memory of each represented width and direction. No explicit checks enforce these requirements. Bases may alias one another, absolute locations, or global storage. Narrow stores may overlap later word loads.

Byte order, alignment requirements, address mapping, and fault handling remain **documented_only**.

## Behavior

### Dependency-driven phase

The opening phase is a straight-line sequence of indirect invocations through incoming or embedded address-like anchors plus 0xFFE. The individual callees are unresolved.

Arguments include shifted lower results, upper result portions, masked fields, unsigned right shifts, retained earlier values, secondary machine results, repeated arguments, and explicit zeroes. Combined-result extractions include logical shifts by 32, 34, 36, and 44 bits. Some invocations have no represented explicit arguments.

Extraction from a 64-bit result is distinct from shifting a previously truncated 32-bit value. A left shift followed by a right shift need not recover the original value.

No retry loop, conditional error branch, or early error return is represented. Calls with discarded results remain observable. Calls without explicit arguments may consume implicit machine state. No dependency is assumed pure, returning, globally preserving, memory-preserving, or ownership-neutral.

The complete invocation trace and full signatures are **documented_only** in this contract. This phase cannot be replaced by a no-op or generic initialization step.

### Arithmetic and descriptive values

Unsigned 32-bit operations retain their width. Byte stores retain the low eight bits; halfword stores retain sixteen bits. Unsigned byte loads promote to values from 0 through 255.

Several shifts, multiplications, subtractions, and address expressions use signed-represented 32-bit quantities. Portable signed-overflow semantics are not established. Equivalences between shifted and multiplied values are conditional on the applicable arithmetic model; this contract does not silently impose wraparound.

The following descriptive names identify origins, not implementation identifiers:

| Name | Origin |
|---|---|
| Multiplication base | A retained dependency result multiplied by 0x02000000 |
| Shifted base | A separate retained lower dependency result shifted left by 25 bits |
| Extraction value | An eight-bit-left-shifted result, masked with 0x7FFF, then logically shifted right by six |
| Doubled extraction base | Twice the extraction value |
| Retained shifted scalar | Another earlier result shifted left by eight bits |
| Initial readback | The word sampled at multiplication base plus 0x14 after the first clear interval |
| Old linkage word | The pre-overwrite word at offset 0x54 through a zero-extended byte loaded from absolute address 0x05 |
| Fourfold old value | Four times the old linkage word |
| Eightfold old value | The old linkage word shifted left by three bits |
| Adjusted scalar | Fourfold old value minus 0x96 |
| Adjusted base | Four times the adjusted scalar |
| Byte-indexed word | A later word loaded through a zero-extended byte-derived base at offset 0x74 |
| Doubled byte-indexed base | Twice the byte-indexed word |
| Retained global base | A separately loaded global word retained through the repeated and final regions |

None implies address validity or disjoint storage.

### Entry into direct mutation

The last combined dependency result provides lower and upper 32-bit portions. The first direct word store places the shifted base at upper portion plus 0x14. A byte store then places the upper portion’s low byte at shifted base plus 0x09.

A word store places the multiplication base at lower portion multiplied by 256 plus 0x54. Only afterward is shifted base plus 0x09 overwritten with the shifted base’s own low byte.

The next interval preserves these access relationships:

- Multiplication base plus 0x14 is cleared as a word before the byte at multiplication base plus 0x05 is sampled.
- Doubled extraction base plus 0x14 is cleared after that sample, before the sampled byte is promoted into a word store at multiplication base plus 0x34.
- Multiplication base plus 0x14 is then read as a word, producing the initial readback.
- A second word clear at doubled extraction base plus 0x14 follows that read.
- Two consecutive byte stores place the initial readback’s low byte at doubled extraction base plus 0x15.

The initial readback is an actual load, not substitution of an earlier zero constant.

### Low-address and initial linkage mutations

The byte at absolute address 0x05 is sampled and zero-extended into a base. Absolute address 0x01 receives the doubled extraction base’s low byte. The byte-derived base’s offset 0x15 receives the extraction value’s low byte.

Multiplication base plus 0x11 receives the retained shifted scalar’s low byte and is subsequently cleared. Between those stores, the full retained shifted scalar is stored at initial readback plus 0x54.

The word at byte-derived base plus 0x54 is read before being overwritten with the initial readback. Its retained original value is the old linkage word.

Doubled extraction base plus 0x34 receives the extraction value. A word load at multiplication base plus 0x74 supplies a separate retained destination base. That destination’s offset 0x54 receives a retained multiplication-origin result shifted left by 26 bits, and later the retained shifted scalar. Its offset 0x09 receives the old linkage word’s low byte twice.

An expression contains two word loads at doubled extraction base plus 0x74: one supplies a destination base for an offset-0x54 store, and the other supplies the payload. Their multiplicity is established; their relative evaluation order is not uniquely established here.

Old linkage word plus 0x24 receives the old linkage word twice, interleaved with the preceding derived writes. Doubled extraction base plus 0x14 receives the multiplication-origin shifted value, then the old linkage word twice. Absolute address 0x54 receives the old linkage word shifted left by one.

Two byte stores at doubled extraction base plus 0x15 then receive the fourfold old value’s low byte. Absolute address 0x15 receives the doubled extraction base’s low byte.

### Distinct destinations in the fourfold-old interval

The fourfold old value is both an address-forming value and a payload. These roles must not be conflated.

Fourfold old value plus 0x54 first receives the retained shifted scalar. A subsequent word store targets **doubled extraction base plus 0x34** and stores the old linkage word shifted left by two. Under corresponding 32-bit bit-vector arithmetic, that payload equals the fourfold old value. It is not the destination base of this offset-0x34 store.

A further load at doubled extraction base plus 0x74, multiplied by two, supplies a **doubled-following base**. Fourfold old value plus 0x54 receives a self-valued word. Its offset 0x15 then receives the eightfold old value’s low byte.

Offset-0x44 destinations are separate:

| Destination | Payload and timing |
|---|---|
| Old linkage word plus 0x44 | Doubled-following base |
| First byte-indexed destination plus 0x44 | Initially doubled-following base; later a promoted byte sample |
| Doubled-following base plus 0x44 | Initially eightfold old value; later fourfold old value |

The **first byte-indexed destination** is obtained by sampling the byte at fourfold old value plus 0x05, zero-extending it, then loading a word at that byte-derived address plus 0x74.

No offset-0x44 store in this interval is established as using the fourfold old value as its destination base. Possible aliasing does not establish such equality.

Subsequent writes through the fourfold old value include offsets 0x09, 0x0D, 0x14, 0x15, and 0x54. Payloads include truncated derived bases, self-valued words, and shifted old-linkage values.

The word at fourfold old value plus 0x64 is **read**, not directly overwritten. Its loaded value becomes a separate destination base whose offset 0x0D receives the first byte-indexed destination’s low byte and whose offset 0x14 receives a self-valued word.

A word load at fourfold old value plus 0x04 supplies another sample base. Two byte loads at sample base plus 0x05 occur with intervening writes:

- The first sample is promoted into the later word store at first byte-indexed destination plus 0x44.
- The second sample supplies the zero-extended base for the offset-0x74 word load producing the byte-indexed word.

Between these samples, writes include fourfold old value plus 0x09, fourfold old value plus 0x14, doubled-following base plus 0x15, and doubled-following base plus 0x44. The samples may therefore differ under aliasing.

Before the constant-store region, additional writes through the fourfold old value place truncated eightfold-old and sample-base values at offset 0x15, the shifted old-linkage value at offset 0x54, the doubled byte-indexed base’s low byte at offset 0x09, and the eightfold old value at offset 0x14.

### Constants, global snapshot, and repetition

The byte-indexed word determines these constant-store destinations, in order:

1. Byte 0x3A at four times the byte-indexed word.
2. Halfword 0x003A at eight times that word.
3. Word 0x0000003A at four times that word plus 0x20.

At adjusted base plus 0x20, word stores place 0x20, then 0x2F, then a zero-extended byte sampled from adjusted base plus 0x04, then 0x20 again. The byte sample follows the 0x2F store.

A separate global word is then loaded once. This load **precedes** the word store of 0x20 at absolute address 0x60. Its value remains the retained global base; later writes do not retroactively change that snapshot.

A fixed, explicitly repeated region combines four effects:

- An eight-times-derived base’s offset 0x54 receives four times the byte-indexed word.
- Retained global base plus 0x19 receives the adjusted base’s low byte.
- Adjusted base plus 0x11 receives the retained global base’s low byte.
- Retained global base plus 0x34 receives the eight-times-derived value.

The first eight-times-derived value is eight times the old linkage word. Subsequent groups use eight times the adjusted scalar. Within each group, the offset-0x54 word store precedes the two byte stores and global-base offset-0x34 word store.

The last byte/byte/global-word group is followed by the opening final reads, not another leading offset-0x54 store. Exact multiplicity is **documented_only** here. Repetition is not evidence of collection traversal, and recurring writes are not automatically unobservable.

### Final snapshots and three independent byte samples

The final region reads the word at absolute address 0xA9, then the word at four times the byte-indexed word plus 0x74.

Absolute address 0x3A next receives the low byte corresponding to eight times the adjusted scalar plus 0x30. Only afterward are words sampled at doubled byte-indexed base plus 0x14 and adjusted base plus 0x04.

Byte stores then place:

- Adjusted base’s low byte at doubled byte-indexed base plus 0x0D.
- 0x6C at adjusted base plus 0x08.
- Retained global base’s low byte at adjusted base plus 0x0D, then plus 0x09.

Doubled byte-indexed base plus 0x54 receives a self-valued word. Absolute address 0x67 receives the retained absolute-0xA9 word’s low byte.

Three subsequent byte samples of absolute address 0x67 are distinct:

1. **First sample:** follows a word load at doubled byte-indexed base plus 0x44 and supplies the byte stored at absolute address 0x21.
2. **Second sample:** follows the intermediate writes and reads below and supplies a byte store at adjusted base plus 0x09.
3. **Third sample:** follows a word load at adjusted base plus 0x54 and supplies another byte store at adjusted base plus 0x09.

Between the first and second samples, the retained offset-0x44 word supplies a byte at adjusted base plus 0x10, a word at retained global base plus 0x54, and a right-shifted byte at doubled byte-indexed base plus 0x01. The shift count is the adjusted base’s low eight bits. Retained global base plus 0x54 is then overwritten with the adjusted base.

A word is sampled at adjusted base plus 0x40. The earlier adjusted-base-plus-0x04 snapshot is stored at retained global base plus 0x74; the offset-0x40 snapshot is stored at adjusted base plus 0x10; doubled byte-indexed base is stored at retained global base plus 0x44.

Before the third sample, doubled byte-indexed base plus 0x09 receives adjusted base’s low byte, and adjusted base plus 0x44 receives the retained absolute-0xA9 word. The word then loaded at adjusted base plus 0x54 becomes the **new linkage base**.

The word store at adjusted base plus 0x10 overlaps the earlier byte store there. Derived writes may also alias absolute address 0x67, so the three samples cannot be collapsed.

The variable right shift uses a signed-represented word. Negative-value behavior and counts outside 0–31 remain **documented_only**.

### Completion

After the third sample:

- The earlier four-times-byte-indexed-plus-0x74 snapshot supplies a byte stored at **new linkage base plus 0x0D**.
- The retained doubled-byte-indexed-plus-0x14 snapshot is stored as a word at **doubled byte-indexed base plus 0x54**.

These destinations use different bases; no equality or restoration of new linkage base plus 0x54 is established.

Adjusted base plus 0x14 is then sampled. Later stores place the earlier offset-0x74 snapshot’s low byte at doubled byte-indexed base plus 0x11, and the new linkage base at adjusted base plus 0x09 as a byte and plus 0x44 as a word.

A word load at doubled byte-indexed base plus 0x04 supplies the **terminal base**. Halfword 0x0065 is stored at twice that base, followed by a word load at terminal base plus 0x64.

The adjusted-base-plus-0x14 snapshot’s low byte is stored at new linkage base plus 0x11. Word 100 is stored at new linkage base plus 0x54.

The function next samples terminal base plus 0x74, then doubled byte-indexed base plus 0x64. The latter word becomes the **latest linkage base**.

Final stores place terminal base’s low byte at doubled byte-indexed base plus 0x09, the terminal-base-plus-0x64 snapshot at latest linkage base plus 0x54, and latest linkage base at twice the terminal-base-plus-0x64 snapshot.

Both offset-0x64 accesses are word loads. Their derived stores do not establish offset-0x64 writes.

The final dependency receives, in order:

1. 0x72.
2. The retained terminal-base-plus-0x64 word.
3. The earlier doubled-byte-indexed-base-plus-0x14 snapshot.
4. The later terminal-base-plus-0x74 snapshot.

## Side effects

Direct effects include byte, halfword, and word writes to absolute low addresses and derived storage. Whether these locations are ordinary memory, device registers, or invalid addresses is unresolved.

No direct allocation, release, ownership acquisition, or ownership transfer is established. Dependencies may independently perform such operations. Linkage-like writes do not establish lifetime rules.

No lock, transaction, rollback, or general restoration mechanism is represented. Partial execution may leave earlier effects in place. Atomicity, idempotence, reentrancy, and concurrency safety are not established.

Represented access order does not independently establish external visibility. Visibility of repeated or overwritten stores depends on the execution and memory model.

## Dependencies

| Opaque ID | Established interaction | Unresolved behavior |
|---|---|---|
| F-UNRESOLVED-01 | Ordered opening indirect-call family consuming transformed results, retained values, secondary machine results, and zeroes | Individual identities, complete signatures, ABI, preservation, effects, ownership, failure, and return behavior |
| F-UNRESOLVED-02 | Final four-argument indirect invocation beginning with 0x72 | Target, calling convention, effects, ownership, and completion |

F-UNRESOLVED-01 denotes a documentation family, not one established callee. Neither ID implies preservation of globals or continued validity of memory.

## Acceptance examples

These are conditional static-review examples, not executed tests.

1. **Width:** a byte store receiving 0x123456AB writes 0xAB. An unsigned byte sample of 0xFE promotes to 254.

2. **Clear ordering:** if doubled extraction base plus 0x14 overlaps multiplication base plus 0x05, the byte sample precedes the doubled-base clear. Moving that clear earlier is not equivalent.

3. **Payload versus destination:** with disjoint storage, the later offset-0x34 store updates doubled extraction base plus 0x34 with the old linkage word shifted left by two. It does not update fourfold old value plus 0x34.

4. **Separate offset-0x44 destinations:** with distinct valid bases, the old-linkage, first-byte-indexed, and doubled-following destinations receive their specified payloads. No update to fourfold old value plus 0x44 is required merely because fourfold old value is stored elsewhere.

5. **Global snapshot:** if global storage overlaps the absolute-0x60 word, the retained global base comes from the load before the 0x20 store.

6. **Post-write snapshots:** if absolute address 0x3A overlaps either following word load, that load occurs after the byte store.

7. **Independent samples:** intervening writes that change absolute address 0x67 may produce three different sampled values, each consumed at its corresponding stage.

8. **Distinct completion bases:** if new linkage base and doubled byte-indexed base are disjoint, the offset-0x0D byte store affects the former, while the following offset-0x54 word store affects the latter.

9. **Read direction:** with nonaliasing storage, loading terminal base plus 0x64 does not overwrite that location. Its snapshot later supplies both a payload and an address-scaling input.

10. **Nonreturn:** a nonreturning opening dependency prevents all subsequent operations from being reached. No rollback is established.

## Uncertainties

- **documented_only:** executable accuracy of the supplied static representation.
- **documented_only:** complete opening invocation trace, individual dependency identities, signatures, secondary-result conventions, and preservation rules.
- **documented_only:** signed overflow, signed right shifts, oversized shift counts, address conversion, and wraparound.
- **documented_only:** byte order, alignment, mapping, faults, concurrency, and external visibility.
- **documented_only:** exact repeated-region multiplicity in this contract.
- **Inferred intent:** recurring offsets suggest structured mutation, but no object, collection, or ownership model is established.
- **Not established:** text output, validation guarantees, allocation policy, cleanup, or meaningful error status.

## Evidence

Claims derive from static inspection of the supplied representation, not from prior prose, comments, or reviewer assertions as behavioral authority.

The relevant offset-0x34 store uses the doubled extraction base as destination and a shifted old-linkage value as payload. The nearby offset-0x44 stores instead use the old linkage word, a separately byte-indexed destination, and a separately loaded-and-doubled base. Aliasing does not establish a common destination base.

Static evidence also distinguishes offset-0x64 loads from their subsequent derived stores, preserves the clear/read interleaving, places the global load before the absolute-0x60 store, places the absolute-0x3A store before two retained word snapshots, and represents three separate samples of absolute address 0x67.

No tools, implementation access, runtime tests, or execution observations were used. No snapshot hash or independently verified provenance is asserted.
