<!-- Trusted provenance: F-ed7c3ce3faf6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ed7c3ce3faf6

## Purpose

F-ed7c3ce3faf6 performs a sequence of unresolved indirect invocations, followed by ordered mixed-width memory accesses and a final four-argument indirect invocation.

Its application-level purpose is **documented_only**. Numeric constants and recurring offsets do not establish a formatting operation, object model, protocol, or device interface.

This contract distinguishes:

- **Established static evidence:** represented access widths, arithmetic relationships, retained values, and ordering.
- **Conditional consequences:** behavior derived under explicitly stated arithmetic and ordinary-memory assumptions.
- **[INFERENCE] Inferred intent:** interpretations not required for acceptance.
- **documented_only:** behavior that remains unresolved.

Every later effect requires preceding invocations and accesses to complete. The supplied representation does not establish that this path can execute successfully in an ordinary process address space.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no declared return value. Implicit inputs include incoming machine and control state, indirect-invocation results, secondary result state, fixed storage, and dynamically addressed memory.

Observable outputs include the invocation trace, argument values, explicit memory accesses, and dependency effects. No scalar success result, returned object, or error code is established.

The final invocation receives four arguments, beginning with 0x72. A return follows it in the representation; normal completion therefore requires that invocation to return.

The complete calling convention and required incoming state are **documented_only**.

### Widths, layouts, and arithmetic

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access and address-bearing integer | 32 bits |
| Paired invocation result | 64 bits |

Byte stores retain the low eight bits. Explicit unsigned byte-to-word conversions zero-extend. Captured words retain all 32 bits, even when later stores use only their low bytes.

A paired result has low and high 32-bit portions. Unsigned shifts of the entire pair by 34, 36, and 44 bits correspond to the high portion shifted right by 2, 4, and 12 bits. They are not oversized 32-bit shifts.

Where stated, arithmetic uses the **low-32-bit model**: multiplication, addition, subtraction, and left shifts retain their low 32 bits. This model supports conditional address and overlap analysis; it does not establish portable semantics for represented signed expressions. Signed overflow, exceptional shifts, and target address semantics remain **documented_only**.

Offsets are in bytes. No object extent, field layout, alignment guarantee, or general nonaliasing relationship is established. Numerical effects of partial-word overlap depend on endianness.

### Preconditions and ownership

There are no represented bounds checks, alignment checks, validation branches, or explicit error exits. Completion requires callable targets and accessible storage for every reached access, including low fixed addresses and addresses derived from bytes or scaled words.

No explicit allocation, release, reference-count change, or ownership transfer is identifiable. Unknown dependencies may acquire, release, invalidate, or modify storage. Their preservation of globals, memory, or implicit machine state is not assumed.

## Behavior

### Invocation phase

A long ordered sequence of indirect invocations precedes the explicit memory-mutation region. The first target depends on incoming control state. Most subsequent targets are constructed from embedded control locations with displacement 0xFFE.

Invocations expose zero to four arguments. Zero visible arguments do not imply zero implicit inputs. No represented result check, retry branch, or conditional error exit separates these invocations.

Argument relationships include:

- Incoming values shifted left by 10 bits or right by 26 and 2 bits.
- Prior word results shifted left by 8 bits and other fixed counts.
- Transformed low portions of paired results alongside their high portions.
- Duplicate derived values in separate argument positions.
- Literal zeros, masked bit ranges, and secondary result state.

These relationships do not identify application commands. Similar target construction does not establish identical dependencies. Unknown dependency effects prevent assuming that globals or implicit state remain unchanged across calls.

The complete invocation-by-invocation catalogue is **documented_only** in this contract.

### Retained values

The following names identify arithmetic relationships, not verified objects:

| Name | Meaning |
|---|---|
| Scaling seed | A retained invocation result |
| Scaled base | Scaling seed multiplied by 0x02000000 |
| Shifted base | Another retained result shifted left by 25 bits |
| Retained shifted word | A further result shifted left by 8 bits |
| Compact index | A result shifted left by 8, masked to 15 bits, then shifted right by 6 |
| Index base | Twice the compact index |
| Byte-derived base | Zero-extended byte captured at fixed address 0x05 |
| Anchor | Word subsequently captured at byte-derived base plus 0x54 |
| Anchor base | Four times the anchor |
| Source word | Later word captured through a byte-derived offset-0x74 relationship |
| Linked base | Twice the source word |
| Adjusted value | Anchor base minus 0x96 |
| Working base | Four times the adjusted value |
| Fixed-storage base | Word captured from fixed storage before the repetitive region |

Under the low-32-bit model, the compact index is a multiple of four from 0 through 508. The index base is a multiple of eight from 0 through 1016. The scaled base is a multiple of 0x02000000 determined solely by the scaling seed’s low seven bits. None of these constraints establishes a valid pointer.

### Opening accesses and zero preservation

The last paired invocation supplies a high-word address-bearing value and a low-word value scaled by 0x100.

The high-word value plus 0x14 receives the shifted base as a word. Shifted base plus 9 receives the high word’s low byte. The scaled low-word value plus 0x54 then receives the scaled base as a word, after which shifted base plus 9 receives the shifted base’s own low byte.

Next, scaled base plus 0x14 is cleared as a word. A byte is read at scaled base plus 5. Index base plus 0x14 is cleared as a word, and the captured byte is zero-extended into a word store at scaled base plus 0x34.

A distinct word read at scaled base plus 0x14 follows those accesses. Its retained result is the **opening captured word**.

**Conditional ordinary-memory consequence:** under low-32-bit arithmetic, with ordinary byte-addressed storage, successful stores, no external mutation, and no special access side effects, the opening captured word is zero.

The intervening explicit stores cannot make it nonzero:

- Scaled base plus 0x14 begins at a multiple of 0x02000000 plus 0x14.
- Index base plus 0x14 begins at a multiple of eight plus 0x14, within 0x14 through 0x40C.
- Their four-byte regions overlap only when both bases are zero. That is an identical-address overwrite with another zero word, not a partial nonzero overwrite.
- The word at scaled base plus 0x34 is disjoint from the word at scaled base plus 0x14.

The intervening byte read does not mutate ordinary memory. No invocation occurs inside this interval.

The read nevertheless remains a separate ordered access. External mutation, address mappings with unusual aliasing, or special memory-read behavior are **documented_only**; this contract does not assert an unconditional zero result in those environments.

After the capture, index base plus 0x14 is cleared again. Index base plus 0x15 receives the opening captured word’s low byte twice. Under the ordinary-memory conditions above, both payloads are zero.

### Fixed-address boundary and anchor capture

The byte at 0x05 is captured before the byte write at fixed address 0x01. The latter receives the index base’s low byte.

Before the anchor capture:

- Byte-derived base plus 0x15 receives the compact index’s low byte.
- Scaled base plus 0x11 receives the retained shifted word’s low byte.
- Opening captured word plus 0x54 receives the entire retained shifted word.
- Scaled base plus 0x11 is overwritten with zero.

Only then is the anchor read at byte-derived base plus 0x54. Neither the byte-derived base nor the anchor is an entry-time snapshot.

Under the ordinary-memory zero-preservation conditions, the store through opening captured word plus 0x54 is specifically a word store at **fixed address 0x54**. Without those conditions, its destination remains dependent on the actual captured word.

After the anchor is captured, its original location receives the opening captured word. Index base plus 0x34 receives the compact index as a word. Thus the ordinary-memory case writes zero to the anchor’s original location, without changing the already retained anchor.

### Anchor and early-link effects

A word captured at scaled base plus 0x74 establishes an **early link**. Early link plus 0x54 receives the scaling seed shifted left by 26 bits.

A separate self-referential word store reads index base plus 0x74 twice: once to obtain a destination base and once for the payload. Both reads are represented; their relative evaluation order within that expression is **documented_only**.

Anchor plus 0x24 receives the anchor. Early link plus 9 receives the anchor’s low byte. Early link plus 0x54 is overwritten with the retained shifted word, followed by repetition of the anchor self-store and early-link byte store.

The subsequent overwrite boundary is:

1. Index base plus 0x14 receives the scaling seed shifted left by 26 bits.
2. Fixed address 0x54 receives twice the captured anchor as a word.
3. Index base plus 0x14 receives the anchor twice.
4. Index base plus 0x15 receives the anchor base’s low byte twice.
5. Fixed address 0x15 receives the index base’s low byte.

The fixed word store is between dynamic offset-0x14 writes. The fixed byte store follows both dynamic offset-0x15 byte writes.

### Linked relationships

Anchor base plus 0x54 first receives the retained shifted word. Index base plus 0x34 receives the anchor shifted left by two bits. A word read at index base plus 0x74, doubled, establishes an **auxiliary base**. Anchor base plus 0x54 is then overwritten with anchor base.

The ensuing relationships preserve several distinct captures:

- A byte at anchor base plus 5 supplies the address base for a word read at offset 0x74. Call that word the **first byte-linked word**.
- A word at anchor base plus 0x64 establishes another destination.
- A word at anchor base plus 4 establishes a **nested base**.
- Two separate bytes are read at nested base plus 5, with mutations between them.
- The first byte is zero-extended into a word store at first byte-linked word plus 0x44.
- The second byte supplies a further offset-0x74 word read, establishing the source word.

Before the first byte-linked capture, anchor base plus 0x15 receives the low byte of eight times the anchor, and anchor plus 0x44 receives the auxiliary base. First byte-linked word plus 0x44 then receives the auxiliary base.

Subsequent effects include anchor-base offset-0x0D and offset-0x14 stores using the first byte-linked word’s low byte and anchor base. The offset-0x64-derived destination receives that byte at offset 0x0D and itself at offset 0x14.

Around the nested-base byte reads, auxiliary-base offsets 9, 0x15, and 0x44 receive captured fragments, eight times the anchor, or anchor base. Anchor-base offsets 9, 0x14, 0x15, and 0x54 are also overwritten.

After source capture, anchor base plus 0x15 receives the nested base’s low byte; plus 0x54 receives the anchor shifted left by two bits; plus 9 receives the linked base’s low byte; and plus 0x14 receives eight times the anchor.

Repeated reads remain distinct. A stable linked structure or disjoint-object interpretation is not established.

### Constants and repetition

Three stores use numeric payload 0x3A at different widths:

- Byte at four times the source word.
- Halfword at eight times the source word.
- Word at four times the source word plus 0x20.

Working base plus 0x20 subsequently receives word payloads 0x20, 0x2F, a zero-extended byte read at working base plus 4, and 0x20, in that order. The byte read follows the 0x2F store.

The fixed-storage base is captured next, before fixed address 0x60 receives word 0x20.

A finite repetitive region follows. Each group preserves this order: a word store of four times the source word at a scaled destination plus 0x54; a byte store of working base’s low byte at fixed-storage base plus 0x19; a byte store of fixed-storage base’s low byte at working base plus 0x11; and a word store of the scaled destination at fixed-storage base plus 0x34.

The first scaled destination is eight times the anchor. Subsequent groups use eight times the adjusted value. Fixed storage is not reloaded between groups. This is explicit finite repetition, not an established retry or convergence mechanism. Exact multiplicity remains **documented_only** here.

### Final capture boundary

The final phase captures the word at 0xA9 and the word at four times the source word plus 0x74 **before** writing a byte at fixed address 0x3A.

That byte’s payload is the low eight bits of eight times the adjusted value plus 0x30; it need not equal 0x3A.

After this byte write, words are captured at linked base plus 0x14 and working base plus 4. The former is retained as the final invocation’s third argument. Overlapping later captures may observe the 0x3A write; earlier captures retain their previous values.

### Fixed-byte storage and dynamic overwrites

Linked base plus 0x0D receives working base’s low byte. Working base plus 8 receives byte 0x6C. Working-base offsets 0x0D and 9 receive fixed-storage base’s low byte. Linked base plus 0x54 receives linked base as a word.

Fixed address 0x67 receives the low byte of the captured 0xA9 word. A word is then read at linked base plus 0x44. A separate byte read at 0x67 supplies the store at fixed address 0x21.

The linked-base offset-0x44 capture supplies:

- Its low byte to working base plus 0x10.
- Its full word to fixed-storage base plus 0x54.
- A signed right-shift result’s low byte to linked base plus 1.

The shift count is working base’s low eight bits. Out-of-range counts are possible; their target behavior is **documented_only**.

Fixed-storage base plus 0x54 is overwritten with working base. A word captured at working base plus 0x40 is subsequently stored at working base plus 0x10. Between capture and store, fixed-storage base plus 0x74 receives the earlier working-base offset-4 capture. Fixed-storage base plus 0x44 then receives linked base.

Only afterward is 0x67 read again for a byte store at working base plus 9. Linked base plus 9 receives working base’s low byte, and working base plus 0x44 receives the complete captured 0xA9 word.

A word at working base plus 0x54 establishes the **destination base**. Another independent read at 0x67 supplies another byte store at working base plus 9. There are three represented reads at 0x67; intervening aliasing writes can change later results.

### Ordered completion

The earlier source-derived offset-0x74 capture supplies its low byte to destination base plus 0x0D. Linked base plus 0x54 receives the retained linked-base offset-0x14 capture.

A word at working base plus 0x14 is captured as the **late payload**. Linked base plus 0x11 receives the source-derived capture’s low byte. Working base plus 9 receives destination base’s low byte, and working base plus 0x44 receives destination base as a word.

A word at linked base plus 4 establishes the **final address-bearing value**. Completion then preserves these boundaries:

- Halfword 0x65 is stored at twice that value.
- A word is captured at that value plus 0x64.
- Destination base plus 0x11 receives late payload’s low byte.
- Destination base plus 0x54 receives word 100.
- A word is captured at final address-bearing value plus 0x74.
- A **further base** is captured at linked base plus 0x64.
- Linked base plus 9 receives final address-bearing value’s low byte.
- Further base plus 0x54 receives the final offset-0x64 capture.
- Twice that offset-0x64 capture receives further base as a word.

The final invocation receives, in order: 0x72; the final offset-0x64 capture; the retained linked-base offset-0x14 capture; and the final offset-0x74 capture. No result check follows.

## Side effects

Effects are nontransactional. No rollback, lock, atomic operation, barrier, or recovery handler is represented. A nonreturning invocation or failed access can prevent later effects without undoing earlier effects.

Explicit fixed accesses include byte writes at 0x01, 0x15, 0x21, 0x3A, and 0x67; a byte read at 0x05; three later byte reads at 0x67; word writes at 0x54 and 0x60; and a word read at 0xA9. The ordinary-memory opening-zero consequence additionally resolves an earlier dynamic word destination to 0x54.

Aliasing is generally unrestricted, but arithmetic constraints exclude particular overlaps, notably the nonzero-overwrite explanation for the opening capture. Partial stores may modify later word reads. Repeated accesses do not independently establish volatile or device-memory semantics.

## Dependencies

F-ed7c3ce3faf6 is the only supplied opaque function identity. No separate opaque IDs are available for its indirect dependencies; none are fabricated here.

Dependency roles include producing words or paired results, exposing secondary result state, consuming transformed arguments, and receiving the final four-argument invocation.

For each unresolved dependency, identity, complete interface, global effects, memory effects, ownership effects, error signaling, and return behavior are **documented_only**.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Opening zero with identical-address overlap

Assume low-32-bit arithmetic, ordinary memory, no external mutation, and successful accesses. If scaled base and index base are both zero, the first two clearing stores both target word address 0x14. The byte-derived word store targets 0x34. The distinct subsequent word read at 0x14 returns zero.

Both following byte stores at index base plus 0x15 consequently carry zero.

### Opening zero without overlap

Under the same assumptions, scaling seed 1 produces scaled base 0x02000000. Even the maximum index base, 1016, leaves its clearing store far below scaled base plus 0x14. The store at scaled base plus 0x34 is also disjoint. The opening captured word remains zero.

A seed of 0x80 instead produces scaled base zero. Nonzero seed does not guarantee nonzero base.

### Consequence for anchor establishment

Under the ordinary-memory opening-zero conditions, opening captured word plus 0x54 is fixed address 0x54 and receives the retained shifted word.

If the subsequently captured byte-derived base is zero, the anchor read is also at 0x54. The listed intervening stores do not overlap that word, so it captures the retained shifted word. The subsequent overwrite of its original location carries zero; the retained anchor is unchanged.

A nonzero opening read requires conditions outside this ordinary-memory argument, not merely the listed intervening stores.

### Fixed-byte overwrite order

If index base is zero, both anchor-fragment byte stores at index base plus 0x15 target fixed address 0x15. The later fixed-address store writes zero there. The two earlier payloads are not the final byte solely because they were repeated.

### Final capture and aliasing boundaries

With anchor 38 under low-32-bit arithmetic, adjusted value is 2 and the byte written at 0x3A is 0x40. An overlapping subsequent linked-base offset-0x14 capture can observe that byte; preceding captures cannot retroactively change.

If intervening writes change 0x67 between its three reads, each read supplies its then-current value. Reusing the first captured byte for all three stores violates the represented dependencies.

If destination base plus 0x11 overlaps the final offset-0x74 read region, its late-payload byte store precedes and can affect that capture. Later mutations of linked base plus 0x14 do not change the retained third invocation argument.

### Nonreturn

A nonreturning early dependency prevents reaching the direct-memory region. A zero-like dependency result alone selects no represented error exit.

## Uncertainties

The following remain **documented_only**:

- Application purpose and validity of the represented function boundary.
- Complete incoming-state and invocation interfaces.
- Dependency identities, effects, and preservation behavior.
- Full invocation catalogue and exact repetitive-region multiplicity here.
- Endianness, alignment, address mappings, and fault handling.
- Signed overflow, exceptional shifts, and target address arithmetic.
- Relative ordering of reads embedded within one expression.
- Object extents, ownership, and lifetime.
- External mutation or special read/write behavior.
- Whether low-address accesses are intentional and whether the final invocation returns.

The ordinary-memory opening-zero result is conditional, not evidence that external agents or special storage exist.

[INFERENCE] Formatting, linking, and device-control interpretations are possible but unestablished.

## Evidence

The supplied static representation supports the widths, arithmetic relationships, capture boundaries, ordered overwrites, and final argument relationships described here. Prior prose and reviewer feedback are not independent behavioral authority.

The opening-zero conclusion follows from the represented zero stores, the scaled-base granularity, the bounded eight-byte index-base spacing, and the disjoint offset-0x34 word store. It preserves the distinct read and its position while excluding unsupported nonzero aliasing explanations.

No implementation access, dependency inspection, runtime tests, or execution traces were available. Acceptance examples are conditional deductions from static evidence, not demonstrated executions.
