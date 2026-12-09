<!-- Trusted provenance: F-8acba9bc250c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8acba9bc250c

## Purpose

F-8acba9bc250c performs a long, ordered sequence of unresolved indirect invocations, followed by mixed-width memory updates and a terminal unresolved transfer with four arguments.

**Established static evidence:** the supplied representation exposes invocation order, argument transformations, retained results, arithmetic-derived addresses, fixed-address accesses, repeated writes, and the terminal argument relationships.

**[INFERENCE]** The cross-address updates resemble manipulation of interconnected state. No business purpose, protocol, record type, device interface, or lifecycle operation is established.

This contract describes observable relationships rather than an executable replacement. Unresolved behavior is marked **documented_only**. No runtime tests have been performed.

## Interface

### Effective inputs and outputs

The represented interface has no explicit parameters and no declared result. Its effective inputs nevertheless include:

- Incoming control-link state used to derive the first indirect destination.
- An incoming register-carried word used in shifted arguments.
- Primary results and represented secondary register results from unresolved dependencies.
- Fixed-address bytes and words.
- Memory reached through returned words, loaded words, and scaled addresses.
- The unresolved terminal destination.

Some dependency results are represented as 64-bit quantities whose lower and upper 32-bit halves are consumed separately. Others are represented as individual 32-bit words. The actual ABI and attribution of secondary results are **documented_only**.

Observable outputs are dependency invocations, argument bit patterns, memory accesses and writes, and the terminal transfer. No ordinary return value, status code, or caller-provided output buffer is established.

### Widths and arithmetic

| Quantity | Width | Relevant behavior |
|---|---:|---|
| Byte | 8 bits | Byte stores retain the low eight bits |
| Halfword | 16 bits | Used for stores of 0x003A and 0x0065 |
| Word | 32 bits | Used for fields, arithmetic, and address-like values |
| Paired result | 64 bits | Lower and upper words remain distinct |

Unsigned byte loads used as word values are zero-extended.

A **32-bit interpretation** below means that arithmetic-derived word values retain their low 32 bits. This interpretation supports conditional bit-pattern and address examples; it does not establish defined behavior for every represented signed expression. Signed overflow, address conversion, alignment, byte order, and machine shift rules remain **documented_only**.

Offsets do not establish a uniform structure layout. Byte accesses at offsets such as 0x09, 0x0D, 0x10, 0x11, and 0x15 may overlap wider fields. Fixed storage is not generally separate from derived storage.

### Preconditions and completion

Each event requires all preceding invocations and accesses to complete. The visible body provides no validation of executable destinations, mappings, alignment, bounds, initialization, nullness, or address separation.

No dependency is assumed to preserve shared storage or reachable memory. The terminal destination is not assumed to return. Although an ordinary return is represented after that transfer, actual terminal return behavior is **documented_only**.

## Behavior

### Invocation-dependent preparation

The first indirect destination is derived from incoming control-link state plus 0xFFE. If F-D001 supplies lower word \(L\) and upper word \(U\), the next invocation receives these arguments in order:

- \(L\) shifted left by 8.
- \(U\), unchanged.
- \(L\) shifted left by 14.

Many further indirect invocations follow. Their destinations generally derive from embedded location-like values plus 0xFFE. The visible sequence is straight-line: no input-controlled loop or conditional branch is represented. Dependencies may independently branch, fault, modify storage, or fail to return.

Argument relationships include transformed current results, retained earlier results, secondary register results, explicit zeros, and repeated arguments. A displayed invocation with no arguments does not prove absence of effective machine inputs.

Masks select fields of widths including 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits. Selection, truncation, and shift order are significant:

- An unsigned 64-bit right shift by 34 selects the upper word shifted right by 2.
- Corresponding shifts by 36 and 44 select the upper word shifted right by 4 and 12.
- Selecting the lower 24 bits before a left shift by 6 differs from shifting the entire lower word.
- A later right shift cannot recover bits discarded by an earlier 32-bit left shift.

Some retained quantities are explicitly zero and remain zero through subsequent shifts. Other nested shifts eliminate all original bits under the 32-bit interpretation. These properties do not make surrounding invocations removable or interchangeable.

A complete per-invocation argument catalogue is **documented_only** in this contract.

### Direct-memory relationships

The following descriptive terms identify retained values without assigning semantic field meanings:

| Term | Relationship |
|---|---|
| Shifted address | An earlier returned lower word shifted left by 25 |
| Retained word | A different returned word shifted left by 8 |
| Heavy base | Another returned word multiplied by \(2^{25}\) |
| Index | A returned word shifted left by 8, masked to 15 bits, then logically shifted right by 6 |
| Index base | Twice the index |
| Read-back word | The word subsequently read at heavy base + 0x14 |

The index ranges from 0 through 508 in multiples of 4. The index base ranges from 0 through 1016 in multiples of 8.

The final paired dependency result begins direct mutation. Its upper word supplies the base for a word store at offset 0x14 containing the shifted address. The byte at shifted address + 0x09 then receives the upper word’s low byte. A word at 256 times the final lower word + 0x54 receives the heavy base. The byte at shifted address + 0x09 is subsequently overwritten with the shifted address’s low byte.

### Clearing, widening, and read-back

The word at heavy base + 0x14 is cleared. The function then reads the byte at heavy base + 0x05, clears the word at index base + 0x14, and stores the zero-extended byte as a word at heavy base + 0x34. Only then does it obtain the read-back word from heavy base + 0x14.

**Under stable ordinary byte-addressed memory and defined arithmetic, the read-back word is zero.**

The relevant four-byte ranges are:

- Cleared and read-back range: heavy base + 0x14 through + 0x17.
- Widening-store range: heavy base + 0x34 through + 0x37.

Those ranges are disjoint under the 32-bit address interpretation. The widening store cannot change the read-back range. The intervening clear at index base + 0x14 can overlap that range, but writes only zeros. No dependency invocation intervenes between the heavy-base clear and the read-back.

Device-memory behavior or external modification can invalidate ordinary-memory read-back reasoning; those possibilities are separate **documented_only** uncertainties, not evidence of overlap between the two heavy-base fields.

After the read-back, the word at index base + 0x14 is cleared again. Two consecutive byte stores at index base + 0x15 receive the read-back word’s low byte. Under the ordinary-memory conditions above, both therefore store zero.

### Early fixed storage and cross-address updates

The next observations are a byte read at fixed address **0x05**, retained as a zero-extended base, followed by a byte write at fixed address **0x01** containing the index base’s low byte. The derived address formed from the byte read at 0x05 plus 0x15 then receives the index’s low byte.

The retained word is stored as a byte at heavy base + 0x11 and as a word at read-back word + 0x54. The heavy-base byte is then cleared.

Consequently, under the stable ordinary-memory conditions establishing a zero read-back, the retained-word store targets **fixed address 0x54**. This is distinct from the later explicit fixed-address write described below.

A word read from the byte-derived base + 0x54 supplies the **loaded link**, before that field is replaced with the read-back word. The loaded link remains retained even if later stores change its source. If this load aliases the preceding retained-word store, it observes the consequences of that store under ordinary-memory conditions.

Further updates include:

- A word store of the index at index base + 0x34.
- Word loads at offset 0x74 through the heavy base and index base.
- Updates at offsets 0x09 and 0x54 through those loaded values.
- Repeated self-valued word stores at loaded link + 0x24.
- Repeated byte stores containing the loaded link’s low byte through another loaded base.

The later explicit fixed-address update has this ordering: index base + 0x14 receives the heavy-base source shifted left by 26; **fixed word address 0x54 receives twice the loaded link**; index base + 0x14 receives the loaded link twice; two bytes at index base + 0x15 receive the low byte of four times the loaded link; fixed byte address **0x15** receives the index base’s low byte.

The following cluster uses four and eight times the loaded link, twice a word loaded from index base + 0x74, and additional loads at offsets 0x04, 0x64, and 0x74. Its effects include self-valued fields, word replacement, low-byte fragments, and repeated byte observations. In particular, repeated reads from a byte source are separate observations; intervening derived stores may change what a later read observes.

### Constants and publication

A word loaded at offset 0x74 through a byte-derived base determines three constant destinations. Call it the **constant-source word**. The ordered constant writes are:

| Destination | Width | Value |
|---|---:|---:|
| Four times the constant-source word | Byte | 0x3A |
| Eight times the constant-source word | Halfword | 0x003A |
| Four times the constant-source word + 0x20 | Word | 0x0000003A |

Define the **adjusted value** as four times the loaded link minus decimal 150, the **field base** as four times the adjusted value, and the **publication value** as four times the constant-source word.

At field base + 0x20, the ordered word values are 0x20, 0x2F, the zero-extended byte read from field base + 0x04, and 0x20 again. That byte is read after the first two writes, not necessarily from entry-state storage.

The function next reads the word at fixed address **0x087FBBBC**, retaining the **publication base**. A word write of 0x00000020 at fixed address **0x60** precedes all publication-group writes.

Each publication group has four ordered effects:

| Position | Destination | Value |
|---|---|---|
| First | Scaled address + 0x54 | Word: publication value |
| Second | Publication base + 0x19 | Byte: field base’s low byte |
| Third | Field base + 0x11 | Byte: publication base’s low byte |
| Fourth | Publication base + 0x34 | Word: scaled address |

The first scaled address is eight times the loaded link. Subsequent groups use eight times the adjusted value. The representation repeats these groups explicitly rather than showing input-controlled iteration. The exact repetition count is **documented_only** here; the repeated events must not be reduced to one final-state update.

### Final observations and updates

The **final base** is twice the constant-source word. Immediately after publication, the access order begins with:

- A word read at fixed address **0xA9**, retained as the **shared input word**.
- A word read at publication value + 0x74, retained as the **retained field word**.
- A byte write at fixed address **0x3A**.
- A word read at final base + 0x14, saved for restoration and the terminal transfer.
- A word read at field base + 0x04, saved for later publication.

The computed byte at fixed 0x3A contains the low eight bits of eight times the adjusted value plus 0x30. It is not a constant 0x3A store.

Derived byte updates then place the field base’s low byte at final base + 0x0D, 0x6C at field base + 0x08, and the publication base’s low byte at field base + 0x0D and + 0x09. A self-valued word store at final base + 0x54 precedes a byte write at fixed **0x67** containing the shared input word’s low byte.

A word read at final base + 0x44 supplies the **shift source**. After that read, a separate byte read at 0x67 supplies a copy to fixed **0x21**.

The shift source is stored as a byte at field base + 0x10 and as a word at publication base + 0x54. Final base + 0x01 receives the low byte of a signed right shift of the shift source, using the field base’s low byte as the shift count. Out-of-range count behavior is **documented_only**. Publication base + 0x54 is then replaced with the field base.

A word read at field base + 0x40 later replaces the byte at field base + 0x10 with a word. Between that read and replacement, publication base + 0x74 receives the saved word from field base + 0x04. Publication base + 0x44 then receives the final base.

Two additional, distinct reads of fixed byte **0x67** each supply a byte store at field base + 0x09:

- The first follows the publication-base + 0x44 store.
- The second follows a byte update at final base + 0x09, a shared-input-word store at field base + 0x44, and a word read at field base + 0x54.

None of these reads may automatically reuse an earlier observation of 0x67.

The field-base + 0x54 read supplies the **destination base**. Its offset 0x0D receives the retained field word’s low byte. The word saved from final base + 0x14 is restored at final base + 0x54.

A new word read at field base + 0x14 supplies a later byte at destination base + 0x11. Before that byte store, final base + 0x11 receives the retained field word’s low byte, while field base + 0x09 and + 0x44 receive the destination base’s low byte and full word respectively.

A word loaded at final base + 0x04 determines a halfword destination at twice that value, receiving 0x0065. A word read at that loaded value + 0x64 supplies the terminal second argument. Destination base + 0x11 receives the previously read field word’s low byte, and destination base + 0x54 receives word decimal 100.

A word read at the loaded value + 0x74 supplies the terminal fourth argument. A separate word read at final base + 0x64 supplies a final link. After a byte update at final base + 0x09, the second-argument value is written at final link + 0x54, and the final link is written at twice the second-argument value.

F-D003 then receives, in order:

1. 0x72.
2. The word read at the loaded value + 0x64.
3. The word saved from final base + 0x14.
4. The word read at the loaded value + 0x74.

## Side effects

The observable memory surface is an **ordered access trace**, not merely a final image. Separate reads, repeated writes, overlapping widths, and intermediate values remain significant.

Explicit fixed-address operations include byte accesses at 0x01, 0x05, 0x15, 0x21, 0x3A, and 0x67; word writes at 0x54 and 0x60; and word reads at 0xA9 and 0x087FBBBC. Derived accesses may additionally resolve to fixed addresses, including the conditional earlier retained-word write at 0x54.

No allocation, deallocation, retain, release, or ownership transfer is established. Storing address-like words does not prove ownership or memory lifecycle behavior.

No visible error result, retry, rollback, bounds check, or cleanup path exists. A fault or nonreturning dependency can leave partial effects. Earlier writes are not visibly undone.

Atomicity, synchronization, device semantics, and concurrent-observer behavior are **documented_only**.

## Dependencies

These opaque IDs are document-local dependency references, not verified destination identities.

| ID | Dependency surface | Established interaction |
|---|---|---|
| F-D001 | Entry-state-derived indirect destination | Supplies the first paired result |
| F-D002 | Subsequent indirect destinations | Consume transformed, retained, zero, and secondary-result arguments |
| F-D003 | Terminal unresolved destination | Receives the four specified arguments |

F-D002 denotes a collection, not one established common callee. No dependency has established purity, global preservation, memory ownership, error handling, or termination guarantees.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Paired-result forwarding

If F-D001 supplies lower word 0x00000001 and upper word 0x12345678, the next invocation receives 0x00000100, 0x12345678, and 0x00004000 in that order.

### Truncation and widening

Under the 32-bit interpretation, shifting 0x01000000 left by 8 yields zero. Subsequent right shifts cannot recover the discarded bit.

If the heavy-base byte read returns 0xFE, the widening store at heavy base + 0x34 contains 0x000000FE.

### Ordinary-memory zero read-back

Assume stable ordinary byte-addressed memory, defined arithmetic, and successful accesses. Even if the word at heavy base + 0x14 was initially nonzero, its read-back is zero after the clear. The widening store at + 0x34 cannot alter it. Any overlapping index-base clear only writes zeros.

The two following read-back-derived byte stores therefore contain zero. The subsequent retained-word store through read-back word + 0x54 targets fixed 0x54. This does not eliminate the later explicit write of twice the loaded link at that address.

### Fixed-address ordering

If the index is 0x44, the index base is 0x88. After reading fixed byte 0x05, fixed byte 0x01 receives 0x88. The next derived byte store uses the retained byte as its base and stores 0x44 at offset 0x15.

If the loaded link is 0x12345678, the later explicit word write at fixed 0x54 contains 0x2468ACF0 under the 32-bit interpretation.

### Publication and computed byte

The shared-word read at 0x087FBBBC precedes the word write of 0x20 at fixed 0x60, which precedes the first publication-group write.

If the adjusted value’s low byte is 0x02, fixed byte 0x3A receives 0x40.

### Separate shared observations

If fixed 0x67 receives 0xAB and remains unchanged until its first read, fixed 0x21 receives 0xAB under ordinary-memory conditions.

If a later derived store changes 0x67 to 0xCD before a later read, that read observes 0xCD under the same conditions. The three reads need not agree.

### Terminal transfer

If all preceding events complete, F-D003 receives the specified four arguments. Successful return is not required.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, incoming register meanings, and secondary-result attribution.
- Dependency identities and complete invocation interfaces.
- Exact publication repetition count as catalogued here.
- Mapping, alignment, byte order, and memory-region semantics.
- Signed overflow and machine handling of variable shift counts.
- External modification, device-memory behavior, atomicity, and synchronization.
- Semantic layouts, field meanings, ownership, and business purpose.
- Fault delivery, recovery, and terminal return behavior.

These uncertainties do not negate the conditional ordinary-memory proof that the read-back is zero. Nor do they turn explicit fixed-address accesses into unspecified dependency effects.

## Evidence

This contract is based on static inspection of the supplied representation, not on embedded comments, apparent symbol meanings, or the authority of the prior draft.

The zero-read-back conclusion follows from the clear at heavy base + 0x14, the intervening zero-only index-base clear, and the disjoint widening store at heavy base + 0x34. Its conditions and downstream address consequences are stated explicitly.

Other established observations include paired-result extraction, transformed invocation arguments, mixed-width updates, fixed-address access order, repeated publication groups, separate reads of 0x67, and the terminal four-argument transfer.

Purpose interpretations are marked **[INFERENCE]**. Unestablished machine and dependency behavior remains **documented_only**. No implementation access, runtime execution, or runtime tests have been performed.
