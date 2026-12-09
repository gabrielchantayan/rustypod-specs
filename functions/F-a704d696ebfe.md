<!-- Trusted provenance: F-a704d696ebfe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a704d696ebfe

## Purpose

F-a704d696ebfe performs an ordered sequence of indirect invocations, transforms values obtained from those invocations, and uses retained results to read and modify computed and fixed memory locations. Execution ends with an unresolved indirect transfer displayed as a four-argument invocation.

No domain-level purpose is established. Recurring offsets, character-like literals, and address-like values do not establish parsing, rendering, initialization, or object management.

This contract distinguishes:

- **Established static evidence:** access widths, value dependencies, and ordering displayed in the supplied representation.
- **Inferred intent:** interpretations such as “linking” or “publication,” used descriptively rather than as domain guarantees.
- **documented_only:** unresolved semantics or explicitly incomplete coverage.

Requirements apply only if execution reaches the corresponding operation. This document is not a complete invocation-by-invocation or computed-access trace; its coverage limits are identified below. No runtime tests have been performed.

## Interface

### Inputs and completion

The represented interface has no explicit parameters and no declared result. Effective inputs nevertheless include:

- Incoming continuation state used to construct the first indirect target.
- Values returned by indirect invocations.
- Secondary execution-state outputs whose production is not fully specified.
- Mutable memory at computed addresses.
- Fixed storage, including low-address locations and an address-bearing word at 0x087FBBBC.

The actual calling convention, incoming-state requirements, preserved registers, and stack requirements are **documented_only**.

There is no displayed success indicator, error code, output buffer contract, or ownership token. Observable outputs are dependency interactions, memory-access events, memory changes, and the terminal transfer. A return is displayed after that transfer; whether the target actually returns is unresolved.

### Widths and layout

| Quantity | Represented width or treatment |
|---|---|
| Byte access | 8 bits |
| Halfword access | 16 bits |
| Word access | 32 bits |
| Combined invocation result | 64 bits |
| Address-bearing arithmetic | Predominantly 32-bit operands |

A combined result is consumed as numerical lower and upper 32-bit components. This does not establish memory endianness.

Narrow stores retain the low eight or sixteen bits. Explicit unsigned-byte reads widened to words produce values from 0 through 255.

Recurring offsets include byte accesses at 0x01, 0x05, 0x08, 0x09, 0x0D, 0x11, 0x15, and 0x19, and word accesses at 0x04, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. These do not establish a structure layout. Different computed bases can overlap, and byte values sometimes determine later word-read addresses.

### Preconditions and errors

Progress requires callable indirect targets and accessible memory at every reached address, with suitable permissions and access-width support. No displayed validation establishes those conditions.

No defined rejection path exists for null, small, unmapped, misaligned, or overlapping addresses. Fault behavior belongs to the execution environment and dependencies. Earlier effects are not represented as rolled back if a later access faults or a dependency fails to return.

## Behavior

### Invocation phase and arithmetic

A long straight-line sequence of indirect invocations precedes the explicit memory-update phase. No explicit loop or conditional branch is displayed. The first target depends on incoming continuation state; subsequent targets generally use fixed control-associated bases displaced by 4094 bytes.

F-opaque-001 denotes these unresolved dependencies collectively. Similar target constructions do not prove identical dependency identities.

Displayed invocations range from no explicit arguments to four explicit values. Some results are discarded; others survive intervening invocations. Discarded results do not make calls removable, because dependency effects are unknown. No-argument displays do not establish the true machine-level argument count.

Argument formation includes:

- Lower-component left shifts, commonly by eight bits, and shifts reaching bit 31.
- Upper-component preservation or left shifts, including by 6 and 10–16 bits.
- Masks retaining selected low-bit regions before further shifts.
- Unsigned right shifts of retained intermediates.
- Extraction from 64-bit results above bit 31, including shifts by 34, 36, and 44 bits.
- Repetition of a transformed value in multiple argument positions.
- Explicit zero arguments derived from locally zeroed values.

Masking before shifting is significant. A masked low-24-bit value excludes the original upper eight bits; an unmasked shift need not.

Unsigned 32-bit transformations have finite-width results. Signed left shifts, overflowing signed multiplication, and address wraparound cannot be assigned portable semantics from this representation alone. Arithmetic consequences stated under a 32-bit bit-vector interpretation are conditional, not a resolution of those unknowns.

The complete invocation trace, argument mapping, and secondary-output provenance remain **documented_only coverage**.

### Address values entering the memory phase

The following descriptive names identify retained values, not typed objects:

| Name | Derivation |
|---|---|
| Primary base | An invocation result multiplied by \(2^{25}\) |
| Shifted base | An earlier lower result component shifted left by 25 |
| Compact index | A later result shifted left by eight, masked with 0x7FFF, then unsigned-right-shifted by six |
| Compact base | Twice the compact index |
| Retained shifted word | A separate earlier invocation result shifted left by eight |
| Final pair | Lower and upper components of the last combined result before explicit stores |

Under 32-bit bit-vector arithmetic, the compact index is a multiple of four from 0 through 508; the compact base is a multiple of eight from 0 through 1016. These ranges do not establish valid low-address mappings.

The initial stores associate the shifted base with the final pair’s upper component at offset 0x14, publish that upper component’s low byte at shifted-base offset 9, and store the primary base at the final pair’s lower component scaled by 256 plus 0x54. The shifted-base byte at offset 9 is then overwritten with the shifted base’s own low byte.

The primary-base word at 0x14 is cleared before the byte at primary-base offset 5 is read. A compact-base word clear at 0x14 intervenes before that byte is stored, zero-extended, as a word at primary-base offset 0x34. Only afterward is the primary-base word at 0x14 read and retained.

That retained word is not necessarily zero: intervening accesses may alias it. The compact-base word is cleared again, followed by two byte stores of the retained word’s low byte at compact-base offset 0x15.

### Early fixed storage and computed linking

The fixed-storage accesses are part of the memory trace, not independent configuration operations.

Immediately after those duplicate compact-base byte stores, the value at fixed location 0x05 is read and widened to an unsigned 32-bit value. **This read precedes the byte store at fixed location 0x01**, which receives the compact base’s low byte. Later uses of the widened value retain this earlier read; they do not reload location 0x05.

Using the widened value as an address base, a byte at offset 0x15 receives the compact index’s low byte. Computed writes then publish and clear a byte at primary-base offset 0x11, with a word store through the previously retained primary-base field between those byte writes.

An old word is read from the widened fixed value plus 0x54 before that location is replaced. Call this retained old word the **link word**. The link word drives later self-stores, scaling, and address calculations even if its original storage changes.

Further computed accesses include:

- Publishing the compact index at compact-base offset 0x34.
- Reading primary-base offset 0x74 for another address base.
- Using compact-base offset 0x74 to obtain a destination and a stored word.
- Duplicate self-stores at link-word offset 0x24, interspersed with byte stores through another loaded base.
- Replacing the compact-base word at 0x14 more than once.

The fixed word at 0x54 is then assigned the link word shifted left by one. This follows a compact-base offset-0x14 store derived from the result used to form the primary base, and precedes subsequent compact-base offset-0x14 stores of the unscaled link word.

After those stores, two byte writes at compact-base offset 0x15 publish the low byte of four times the link word. **Only afterward does fixed byte location 0x15 receive the compact base’s low byte.** If the compact base is zero, these computed and fixed byte destinations coincide.

### Remaining linking and literal writes

The middle phase uses the link word scaled by four and eight, pointer-like word loads, byte-derived address bases, and repeated field replacement. It includes self-referential stores, word reads at offsets 0x04 and 0x64, and reads through an unsigned byte plus 0x74.

These operations cannot be reduced to an alias-independent final memory image. In particular, the same byte field is read again after intervening writes; an earlier value is not automatically reusable.

For the later phases, define:

- **Fourfold link:** four times the retained link word.
- **Reduced link:** fourfold link minus decimal 150.
- **Calculated base:** four times the reduced link.
- **Late link:** the word obtained from the later byte-derived address plus 0x74.
- **Doubled late link:** twice the late link.
- **Publication address:** the retained word loaded from fixed location 0x087FBBBC.

The literal-write group stores 0x3A as a byte at four times the late link, as a halfword at eight times the late link, and as a word at four times the late link plus 0x20.

At calculated-base offset 0x20, successive word values are 0x20, 0x2F, the zero-extended byte read from calculated-base offset 4, and 0x20 again. The byte read follows the first two writes and precedes its consuming store.

### Retained address and repeated publication

**The publication address is loaded from fixed location 0x087FBBBC before the fixed word at 0x60 is assigned 0x20.** The repeated stores use that already-retained address. Moving the read after the 0x60 write is not justified without establishing equivalent observations.

The first publication group has four ordered effects:

- A word at eight times the link word plus 0x54 receives four times the late link.
- A byte at publication-address offset 0x19 receives the calculated base’s low byte.
- A byte at calculated-base offset 0x11 receives the publication address’s low byte.
- A word at publication-address offset 0x34 receives eight times the link word.

Later groups retain the two byte destinations and values, but use eight times the reduced link for the scaled word destination and the offset-0x34 value. The stored link value remains four times the late link.

These are repeated accesses to retained calculated locations, not established traversal of an array. Exact repetition cardinality is **documented_only coverage**. Equal displayed operands do not justify coalescing events.

### Final fixed-storage observations and interleaved updates

The final phase retains several word observations while continuing to overwrite memory. Its fixed-storage ordering is as follows.

**Initial observations.** The word at fixed location 0xA9 is read first. A word at four times the late link plus 0x74 is then retained. Fixed byte location 0x3A receives the low byte of eight times the reduced link plus 0x30. This assignment occurs before the word reads at doubled-late-link offset 0x14 and calculated-base offset 4.

**Before copying the fixed byte.** Computed byte stores follow at doubled-late-link offset 0x0D and calculated-base offsets 8, 0x0D, and 9; the offset-8 value is 0x6C. A word at doubled-late-link offset 0x54 receives the doubled late link. Fixed byte location 0x67 is then assigned the low byte of the earlier fixed 0xA9 word observation.

A word is read from doubled-late-link offset 0x44 **between that assignment and the copy from fixed byte 0x67 to fixed byte 0x21**. Thus the fixed-byte copy follows that computed read.

**First later reread of 0x67.** Further computed writes publish the newly loaded word’s low byte, write that word at publication-address offset 0x54, and store a byte derived from its signed right shift at doubled-late-link offset 1. The shift count is the calculated base’s low eight bits. Publication-address offset 0x54 is then overwritten with the calculated base.

A word from calculated-base offset 0x40 is read; retained words are stored at publication-address offset 0x74 and calculated-base offset 0x10; and publication-address offset 0x44 receives the doubled late link. **Only after these accesses is fixed byte 0x67 reread for the byte store at calculated-base offset 9.**

**Second later reread of 0x67.** A byte is next written at doubled-late-link offset 9. Calculated-base offset 0x44 receives the earlier fixed 0xA9 word, and calculated-base offset 0x54 is read for a new address-bearing word. **Fixed byte 0x67 is then reread again for another byte store at calculated-base offset 9.**

Neither later reread may be replaced by the byte initially assigned to 0x67 without proving that intervening computed stores cannot alter it. The same aliasing caution applies to fixed location 0x21.

### Completion and terminal transfer

The remaining updates use retained and newly loaded words to overwrite byte and word fields, including doubled-late-link offsets 0x11 and 0x54 and calculated-base offsets 9 and 0x44.

A word read from doubled-late-link offset 4 determines a halfword destination at twice that word; the halfword value is 0x65. A subsequent word read at that loaded base plus 0x64 supplies another address-bearing value. An indirectly obtained base receives decimal 100 at offset 0x54.

Later reads at offsets 0x74 and 0x64 supply the terminal argument and final linking values. Before the terminal transfer, a word is written at twice the retained offset-0x64 value.

F-opaque-002 then receives four displayed values:

1. 0x72.
2. The address-bearing word obtained through the later offset-0x64 read.
3. The retained word from doubled-late-link offset 0x14.
4. The retained word from the later offset-0x74 read.

These are not established as characters, lengths, handles, strings, or owned pointers.

## Side effects

Direct effects include byte, halfword, and word stores; fixed-storage replacement; repeated writes; and reads affected by prior overlapping stores.

The operation is not established as pure, idempotent, transactional, reentrant, or thread-safe. Access order matters independently of final contents, particularly for overlapping or access-observable storage.

Unknown dependencies may modify globals, mappings, resources, or external state. Their effects are not limited to displayed results.

No established allocation or release dependency is identified. This does not prove that indirect dependencies never allocate or release resources. No address-bearing value has established ownership, exclusivity, lifetime, or retention rules.

## Dependencies

| Opaque ID | Interaction | Unresolved properties |
|---|---|---|
| F-opaque-001 | Ordered pre-update indirect invocations, including word and combined-result producers | Individual identities, signatures, secondary outputs, global effects, resource effects, failure behavior |
| F-opaque-002 | Terminal transfer with four displayed values | Target identity, calling convention, dispatch semantics, return behavior, resource effects |

These are contract-local labels for unresolved dependencies, not claims of two unique external functions. Neither is assumed to preserve globals or to own, retain, or release memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Component transformation

For a reached consumer using the lower-shift/upper/upper-shift-by-six pattern, lower component 0x00012345 and upper component 2 produce displayed arguments 0x01234500, 2, and 128. This does not describe every combined-result consumer.

### Unsigned byte extension

If primary-base offset 5 contains 0xFE when read, its consuming word store receives 254, not −2. Intervening destination aliases still participate in the memory trace.

### Early fixed read

If fixed location 0x05 supplies 0x80, the later address calculations based on that read use 128 even if the subsequent fixed-0x01 store or another computed store changes location 0x05 through an alias.

### Read before fixed-word replacement

If fixed location 0x087FBBBC yields address A, publication uses A after the fixed-0x60 write. If that write changes the address slot through an alias, substituting a reread address B is not equivalent.

### Fixed-byte rereads

Suppose fixed byte 0x67 initially receives 0xAB, but an intervening calculated-base offset-0x10 word store changes it to 0xCD through overlap. The later computed byte store sourced from 0x67 must use its observation at that later read, not automatically 0xAB.

If another intervening store changes 0x67 again before the second reread, the second consuming store can receive a different byte.

### Duplicate and overlapping accesses

Two displayed identical byte stores remain two events for access-observable memory. Likewise, a word read after an overlapping byte write reflects that write according to the target’s byte order; an earlier clear cannot replace the read.

### Failure and terminal behavior

An unmapped computed destination has no established error return or cleanup guarantee. If F-opaque-002 is reached, its first displayed value is 0x72; normal return from that dependency remains unresolved.

## Uncertainties

The following remain **documented_only**:

- Domain intent and expected caller workflow.
- Actual indirect targets, complete invocation trace, and secondary-output provenance.
- Exact publication repetition count in this document.
- Complete event-by-event coverage of the middle computed-memory phase and remaining terminal updates. Those portions are summarized, not an exhaustive access-order specification.
- True signatures behind no-argument displays and combined-result forms.
- Signed overflow, signed left shifts, address conversion, and wraparound.
- Signed right-shift behavior, especially for negative operands or counts of 32 or greater.
- Endianness, alignment, permissions, device-memory semantics, and address-space aliases.
- Independent declarations of named fixed storage, particularly the byte-like value at 0x05.
- Object boundaries, ownership, lifetimes, concurrency, and interruption behavior.
- Whether the terminal transfer returns.

The fixed-storage sequences described above have explicit ordering coverage; that coverage must not be mistaken for a complete machine-level trace.

## Evidence

This contract derives from static inspection of the supplied representation, not from the prior draft’s authority or its embedded provenance.

Established observations include displayed widths, masks, shifts, literal values, retained-result dependencies, computed stores, and the fixed-storage ordering described here. In particular, the supplied order establishes the publication-address read before the 0x60 write, the fixed-0x05 read before the fixed-0x01 write, the later fixed-0x54 and fixed-0x15 assignments, and the separated final reads of fixed byte 0x67.

“Linking” and “publication” are descriptive interpretations only. Dependency semantics and machine-level uncertainties remain unresolved. No implementation execution, dependency validation, or runtime tests have been performed.
