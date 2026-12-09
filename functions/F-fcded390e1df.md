<!-- Trusted provenance: F-fcded390e1df; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fcded390e1df

## Purpose

F-fcded390e1df performs an ordered chain of indirect calls, followed by mixed-width memory updates and a terminal indirect transfer represented as a call.

**Established static evidence:** the supplied representation exposes no explicit parameters or returned value. Behavior depends on incoming machine state, dependency results, fixed storage, and memory reached through arithmetic-derived addresses. There is no visible conditional branch, validation path, error result, or local recovery mechanism.

**[INFERENCE]** Repeated publications, masks, shifts, and small literal values suggest manipulation of encoded state. No application-level purpose is established. The evidence does not identify a formatter, allocator, initializer, serializer, or collection operation.

This contract describes visible interactions without assigning object types or trusting apparent symbol meanings.

## Interface

### Inputs and outputs

The displayed interface has no explicit arguments and no explicit result. Its implicit inputs include:

- An incoming return-link value used to form the first indirect target.
- Register values consumed after calls, including secondary results with unresolved calling conventions.
- Dependency results represented as either 32-bit values or 64-bit pairs.
- Mutable fixed-address and computed-address memory.

The first indirect target uses the incoming return-link value plus 0xFFE. Subsequent targets use embedded continuation-like or address material with the same displacement. Their identities and relationship to one another remain **documented_only**.

The terminal operation receives four displayed arguments. If it returns normally, the displayed function returns without an explicit result.

### Widths and arithmetic

| Operation or quantity | Visible width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access and most arithmetic | 32 bits |
| Paired result | 64 bits |

Byte stores retain the low eight bits of wider values. Unsigned byte reads used as words are zero-extended. A paired result’s low word comprises bits 0–31; its high word comprises bits 32–63. This describes bit positions, not memory byte order.

The indirect-call phase includes unsigned 64-bit shifts by 34, 36, and 44. These must not be interpreted as shifts of a 32-bit operand.

Many other expressions are represented with signed 32-bit operands. Overflow, signed left shifts, address conversion, and multiplication semantics are not established sufficiently for a portable executable interpretation. Numerical simplifications in this contract are conditional on 32-bit machine-bitvector arithmetic.

The final variable-count signed right shift uses the low byte of a computed base as its count. That count is not visibly constrained to 0–31. No count-masking rule is established.

### Preconditions and failure

Completion requires every reached indirect target to be executable, every required dependency return to occur, and every reached memory access to be valid for its address and width. The environment must support the encountered low-address and potentially unaligned accesses.

No local checks enforce these conditions. A fault or nonreturning dependency can leave earlier effects committed. There is no established rollback, cleanup-on-failure, or error-reporting contract.

## Behavior

### Indirect-call phase

Before the explicit memory-update region, the function executes a long straight-line sequence of indirect calls with zero through four displayed arguments.

Argument construction includes:

- Shifting low result words left by eight or fourteen positions.
- Passing high words unchanged or separately transformed.
- Passing one transformed value in multiple argument positions.
- Passing literal zeroes.
- Masking to selected low-bit widths, including 24, 22, 20, 19, 17, 14, 13, 12, and 11 bits.
- Logically shifting explicitly unsigned values.
- Reusing captured results across intervening calls.
- Consuming secondary register results whose full production rules are unresolved.

Some primary results are ignored. This does not make those calls effect-free. Under a 32-bit bitvector interpretation, some constructed arguments are necessarily zero because their inputs were zeroed or successive shifts discard every original bit. The receiving calls nevertheless remain part of the interaction sequence.

Calls cannot be omitted, reordered, or merged merely because their argument shapes repeat. No dependency is known to preserve globals, avoid I/O, or leave memory unchanged.

### Entry into explicit memory updates

The last paired result supplies:

- A high word used as a word-store base at offset 0x14.
- A low word multiplied by 256, used as a word-store base at offset 0x54.
- The low byte of the high word, used in an intervening byte store.

Other live inputs include a prior low result shifted left by 25, another result multiplied by 0x02000000, a value shifted left by eight, and a compact index.

Under 32-bit bitvector arithmetic, the compact index equals four times the original result’s low seven bits. Its doubled form is therefore between 0 and 1016 inclusive, in multiples of eight.

The first memory group stores the 25-bit-shifted value through the final high-word-derived address, stores the high word’s low byte at offset 9 of the 25-bit-shifted base, and stores the large multiplied base through the final low-word-derived address. It then overwrites that same offset-9 byte with the low byte of the 25-bit-shifted value.

These are arithmetic-derived addresses, not established references to allocated objects.

### Early clears, sampling, and publications

The large multiplied base’s offset-0x14 word is cleared before its offset-5 byte is read. The doubled compact-index base’s offset-0x14 word is then cleared, and the sampled byte is published as a zero-extended word at offset 0x34 of the large multiplied base.

A subsequent word reload from the large multiplied base’s offset 0x14 occurs before another clear at the doubled compact-index base. Two byte stores then publish the reload’s low byte at that doubled base’s offset 0x15.

The reload is an actual memory read. It cannot unconditionally be replaced by zero: intervening writes can alias its location, and memory behavior is unresolved.

The fixed byte at 0x05 is next sampled as an unsigned small base. A byte publication at fixed address 0x01 follows. The small base receives a byte at offset 0x15.

The large multiplied base receives the low byte of the earlier eight-bit-shifted value at offset 0x11. A word publication through the reloaded value’s offset 0x54 occurs before offset 0x11 is explicitly cleared. The small base’s offset-0x54 word is then captured before being overwritten.

### Linked and scaled updates

The next region follows loaded words and uses doubled, quadrupled, and octupled values as destinations and contents. Observed access offsets include 0x04, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74.

Material behaviors include:

- Repeatedly publishing a captured word through its own offset 0x24.
- Interleaving these publications with byte stores through another loaded base.
- Reading the doubled compact-index base’s offset-0x74 word twice within one nested read-and-store expression.
- Publishing twice a captured word at fixed address 0x54.
- Publishing a byte at fixed address 0x15.
- Repeated word stores to the same offset-0x14 destination.
- Byte publications at offsets 9, 0x0D, and 0x15.
- Following an unsigned offset-5 byte as the base for an offset-0x74 word read.

The two offset-0x74 reads are distinct accesses; a single cached sample is not established. The representation does not establish their internal evaluation order.

For describing the later region, the following terms identify captured values, not object types:

- **Origin word:** the small-base offset-0x54 word captured before its overwrite.
- **Displaced quantity:** four times the origin word, minus 0x96.
- **Computed base:** four times the displaced quantity.
- **Late link:** a later offset-0x74 word reached through an unsigned byte-derived base.
- **Doubled link:** twice the late link.
- **Quadrupled link:** four times the late link.
- **Captured fixed-storage base:** the word sampled from fixed storage at 0x087FBBBC.

Arithmetic relationships remain subject to the width and overflow qualifications above.

### Literal publications and fixed-storage capture

Before the repeated-publication region, the numerical value 0x3A is written as a byte at four times the late link, as a halfword at eight times the late link, and as a word at offset 0x20 of the quadrupled link, in that order.

The computed base’s offset-0x20 word then receives four publications in order: 0x20, 0x2F, a zero-extended byte sampled from the computed base’s offset 4, and 0x20 again. The byte read lies between the second and third publications.

**Only after the final computed-destination store of 0x20 does the function read the fixed word at 0x087FBBBC. Only after capturing that word does it store the word 0x20 at fixed address 0x60.**

The captured fixed-storage base is subsequently reused. There is no visible reread of 0x087FBBBC during the repeated publications or the following final region. Writes that alias that storage can change memory without changing this already captured base.

### Repeated-publication region

An initial group publishes:

- The quadrupled link at offset 0x54 of eight times the origin word.
- The computed base’s low byte at offset 0x19 of the captured fixed-storage base.
- The captured fixed-storage base’s low byte at offset 0x11 of the computed base.
- Eight times the origin word at offset 0x34 of the captured fixed-storage base.

Subsequent groups preserve that four-publication order, but use eight times the displaced quantity for both the first destination base and the fourth publication’s contents.

The initial group is therefore not identical to the subsequent groups. Every repeated store remains part of the visible access sequence. Final-memory equality alone does not justify collapsing the repetitions.

The exact repeated-group count is **documented_only** in this contract; no independently checked enumeration is supplied.

### Final-region capture boundary

After the repeated publications, the access order is:

1. A word read at fixed address 0xA9.
2. A word read at offset 0x74 of the quadrupled link.
3. A byte store at fixed address 0x3A.
4. A word read at offset 0x14 of the doubled link.
5. A word read at offset 4 of the computed base.

Under bitvector arithmetic, the 0x3A byte receives the low eight bits of eight times the displaced quantity plus 0x30.

The offset-0x14 capture and computed-base offset-4 capture occur **after** this byte store. They are not snapshots of memory before the 0x3A update. This distinction matters when either word overlaps 0x3A or when memory reads have externally observable behavior.

### Fixed byte 0x67 and subsequent updates

The doubled link first receives the computed base’s low byte at offset 0x0D. The computed base then receives literal byte 0x6C at offset 8 and the captured fixed-storage base’s low byte at offsets 0x0D and 9, in that order. A word publication of the doubled link through its own offset 0x54 follows.

The function then writes the low byte of the earlier fixed-0xA9 word to fixed address 0x67. **Before reading 0x67 for publication at 0x21, it reads the word at offset 0x44 of the doubled link.** The subsequent 0x21 byte store uses the actual 0x67 sample, not an unconditional copy of the byte originally written there.

The captured offset-0x44 word supplies a byte publication at computed-base offset 0x10, followed by a word publication at captured-fixed-storage-base offset 0x54. Its signed right shift, counted by the computed base’s low byte, supplies the byte at doubled-link offset 1. The captured fixed-storage base’s offset-0x54 word is then overwritten with the computed base.

Next, the function captures the computed base’s offset-0x40 word. It publishes the previously captured offset-4 word at captured-fixed-storage-base offset 0x74, copies the offset-0x40 capture to computed-base offset 0x10 as a word, and publishes the doubled link at captured-fixed-storage-base offset 0x44.

**A second, separate read of fixed byte 0x67** supplies a byte store at computed-base offset 9. After that publication, the function writes the computed base’s low byte at doubled-link offset 9, publishes the captured fixed-0xA9 word at computed-base offset 0x44, and reads the computed base’s offset-0x54 word.

**A third, separate read of fixed byte 0x67** then supplies another byte store at computed-base offset 9.

Thus, after the explicit write to 0x67, there are three visible reads of that byte: one for 0x21 and one for each of two later offset-9 stores. Computed writes between these reads may alias 0x67. Neither the initially written value nor one cached sample can replace all three reads.

### Completion region and terminal transfer

The captured computed-base offset-0x54 word becomes another destination base. Its offset 0x0D receives the low byte of the earlier quadrupled-link offset-0x74 capture. The doubled link’s offset-0x54 word is restored from the captured offset-0x14 value.

The computed base’s offset-0x14 word is then captured. A byte publication at doubled-link offset 0x11 precedes another overwrite of computed-base offset 9; the computed-base offset-0x44 word is subsequently replaced with the captured destination base.

A word read at doubled-link offset 4 supplies a further base. The function stores halfword 0x65 at twice that base before reading its offset-0x64 word. It then publishes the low byte of the computed-base offset-0x14 capture at the destination base’s offset 0x11 and stores word decimal 100 at that destination’s offset 0x54.

The further base’s offset-0x74 word is captured before the doubled link’s offset-0x64 word is read. After a byte publication at doubled-link offset 9, the latter loaded word supplies a destination at offset 0x54 for the earlier offset-0x64 capture. A final word publication stores the latter loaded word at twice that earlier capture.

The terminal indirect operation receives:

1. Numerical value 0x72.
2. The captured offset-0x64 word from the base reached through doubled-link offset 4.
3. The earlier captured doubled-link offset-0x14 word.
4. The recently captured offset-0x74 word from that further base.

No local interpretation of a terminal result is visible.

## Side effects

The explicit memory footprint includes fixed low addresses, fixed storage at 0x087FBBBC, result-derived addresses, scaled addresses, byte-derived bases, and addresses followed through loaded words.

Accesses can overlap across byte, halfword, and word widths. Offsets do not establish record layouts, allocation extents, ownership, or alignment guarantees.

Repeated stores, overwritten stores, and intervening reads are part of the described interaction sequence. Their significance is not limited to final memory contents.

No allocation, release, retain, or ownership transfer is explicitly identified. Unknown dependencies may perform any of these operations. The function establishes no guarantee of global preservation, atomicity, rollback, idempotence, reentrancy, thread safety, or isolation from device-visible memory.

## Dependencies

F-fcded390e1df is the only verified opaque function ID supplied. No dependency has another verified opaque ID; none is invented here.

| Unresolved dependency class | Visible interaction | Unresolved properties |
|---|---|---|
| Initial indirect target | Incoming return-link value plus 0xFFE | Identity, calling convention, results, side effects |
| Intermediate indirect targets | Ordered calls using embedded target material plus 0xFFE | Identity, preservation, ownership, memory effects |
| Terminal indirect target | Four arguments beginning with 0x72 | Destination, return behavior, side effects |

All unresolved dependency contracts are **documented_only**. Ignored results do not establish purity, and captured values do not establish dependency preservation of the corresponding storage.

## Acceptance examples

These are conditional criteria derived from static evidence. **No runtime tests have been performed.**

### Compact-index boundary

Under 32-bit bitvector arithmetic, original low-seven-bit values 0 and 127 produce compact indices 0 and 508. Their doubled bases are 0 and 1016. Higher original bits do not affect this index. These addresses are not thereby guaranteed valid.

### Truncation and extension

A 32-bit value shifted left by 25 has a zero low byte. Its later byte publication therefore writes zero under bitvector semantics, without eliminating the earlier store to that location.

An unsigned sampled byte of 0xE1 published as a word becomes 0x000000E1.

### Clear and reload

With ordinary memory, no intervening aliasing write, and no external mutation, a cleared word later reloads as zero. Without those conditions, the reload must remain capable of observing another value.

### Fixed-storage capture

Suppose the 0x087FBBBC read yields a base of 0x2000. If the later 0x60 store or a repeated publication changes that fixed storage through aliasing, subsequent captured-base publications still use 0x2000. Moving the read after the 0x60 store or refreshing it during repetition is not equivalent.

### Final-region alias boundary

If the computed-base offset-4 word overlaps 0x3A, its capture occurs after the fixed-0x3A byte store and can reflect that update. Reading both final-region captures before the byte store violates the established ordering.

### Three independent 0x67 samples

If memory behavior yields successive post-write samples of 0x12, 0x34, and 0x56 at 0x67, the publication at 0x21 receives 0x12, and the two later computed-base offset-9 stores receive 0x34 and 0x56. Later overwrites do not erase those events from the access trace.

### Terminal completion

If all earlier operations complete and the terminal target returns normally, the displayed function returns without an explicit success flag, error code, or additional cleanup.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and completeness of the apparent parameterless interface.
- Indirect-target identities and secondary-result production rules.
- Signed overflow, address arithmetic, and variable-count shift semantics.
- Memory byte order, alignment rules, low-address accessibility, and device behavior.
- Aliasing among fixed and computed accesses.
- Dependency ownership, lifetime, global-preservation, and I/O behavior.
- An independently checked enumeration of all indirect calls and repeated-publication groups.
- Whether the terminal transfer returns as an ordinary call.
- Any application-level meaning of the literal values.

These uncertainties prevent certification of a complete portable executable replacement. They do not make the explicitly described read/write ordering optional.

## Evidence

This contract is based solely on the supplied static representation. Comments, prior prose, and reviewer claims were not treated as independent behavioral authority.

Static evidence establishes the indirect-call phase, mixed-width accesses, captured fixed-storage base, repeated publications, final-region capture ordering, three post-write reads of 0x67, and terminal four-argument operation.

No dependency body was inspected. No implementation was executed, and no runtime outcome was observed. No snapshot hash or independently asserted provenance is included.
