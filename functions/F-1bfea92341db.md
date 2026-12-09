<!-- Trusted provenance: F-1bfea92341db; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1bfea92341db

## Purpose

F-1bfea92341db accepts two explicit 32-bit words, performs an ordered sequence of indirect operations and bit-field transformations, then mutates memory through fixed and computed addresses before an unresolved final transfer.

**Established static evidence:** the supplied representation shows indirect calls, secondary register results, byte/halfword/word accesses, fixed-global accesses, overlapping stores, and a finite unrolled repeated-store region. No explicit validation branch, recoverable-error result, or rollback path is shown.

**Inferred intent:** some accesses resemble linked-record updates; some constants resemble character encodings. Neither observation establishes a record API, text operation, or device protocol.

This is a static behavioral contract. It preserves displayed effects without treating unresolved calling conventions, global declarations, or arithmetic semantics as established executable behavior.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits, signed representation | Forwarded unchanged to the first indirect operation; also supplies that operation’s third displayed argument after a six-bit left shift. |
| Second argument | 32 opaque bits | Forwarded unchanged as the second displayed argument of the first operation. |

Neither input is established as a pointer, length, handle, or ownership-bearing value. No preceding range check is displayed.

### Implicit inputs

Execution also depends on:

- Incoming execution state used to calculate the first indirect destination.
- An incoming register value contributing an eighteen-bit left-shifted argument.
- Primary and secondary results of numerous indirect operations.
- Fixed-global contents and memory reached through computed addresses.
- An unresolved final destination.

The complete calling convention and implicit entry requirements are **documented_only**.

### Outputs and preconditions

The represented interface has no explicit return value. Effects are exposed through dependency interactions and memory mutations. A return is displayed after the final transfer, but normal return from that destination is not established.

For execution to reach completion, every reached target and memory access must be valid under the actual architecture, memory map, alignment requirements, calling convention, and object lifetimes. No visible checks enforce these conditions.

“Byte,” “halfword,” and “word” below mean 8, 16, and 32 bits respectively. Explicitly typed computed-address accesses establish these widths. Fixed globals require additional qualification because their declarations are absent.

## Behavior

### Ordering and arithmetic

The representation shows a long call-dependent prefix followed by direct memory processing. No explicit conditional branch or loop is displayed. This establishes represented order, not guaranteed completion: a dependency can fault, mutate state, or fail to return.

The prefix includes:

- Word and paired-word results, with extraction of low and high 32-bit portions.
- Left shifts from six through thirty-one bits, especially eight and fourteen.
- Logical right shifts and masks retaining low fields of 11, 12, 13, 14, 17, 18, 19, 20, 21, 22, and 24 bits.
- Reuse of earlier results across intervening calls.
- Explicit zeros and zero-derived arguments.
- Secondary register results without complete producing contracts.

A paired-word result is not necessarily a numerical 64-bit return value. Empty displayed argument lists do not establish complete zero-argument interfaces. Calls whose results are unused remain observable.

Under a **conditional wrapping 32-bit interpretation**, address arithmetic and word shifts discard bits above bit 31. Thus:

- Left eight followed by unsigned right eight retains the original low 24 bits.
- Two successive word left shifts by twenty-eight yield zero.
- Left thirty-one retains only the original least-significant bit.
- Unsigned shifting a 64-bit result right thirty-six extracts its high word shifted right four.
- Scaling followed by right shifting does not generally recover discarded bits.

Several operands are represented as signed. Wrapping rules are therefore conditional, not asserted language semantics. A late signed right shift uses a count taken from a computed address’s low byte; counts may exceed thirty-one. Count handling and sign propagation remain **documented_only**.

### Computed-memory layout

Recurring offsets describe accesses, not a proven structure:

| Offset | Established computed-access width and use |
|---|---|
| +1 | Byte destination for a shifted result |
| +4 | Word source for saved state or further address derivation |
| +5 | Unsigned byte source, sometimes widened or used as an address base |
| +8, +9, +0x0D, +0x11, +0x15, +0x19 | Byte destinations |
| +0x10 | Both byte and word destinations |
| +0x14 | Word clearing, loading, self-valued storage, and replacement |
| +0x20 | Word constant and widened-byte stores |
| +0x24, +0x34, +0x44, +0x54 | Word mutations |
| +0x40, +0x64, +0x74 | Word sources; +0x74 is also written |

No allocation size, non-aliasing guarantee, or byte order follows from this layout.

### Early direct mutations and fixed globals

The suffix starts by writing an earlier transformed word at +0x14 from the high word of the last paired result. A byte at another base’s +9 receives the high word’s low byte, a computed +0x54 word receives an earlier scaled result, and the +9 byte is overwritten with a different earlier result.

A scaled record’s +0x14 word is cleared before its +5 unsigned byte is read. Another computed +0x14 word is cleared; the byte is widened into the record’s +0x34 word; the record’s +0x14 word is loaded. The other clear is repeated, followed by two identical byte stores at its base’s +0x15. Aliasing or an observing memory surface can make these repetitions significant.

The fixed-global interactions then occur in this order, with computed accesses interspersed:

1. **Read at 0x05.** Its value is converted to an unsigned word and used as an address base. The source global’s access width and extension behavior are not established by a supplied declaration.
2. **Byte-valued write at 0x01.** The assigned value is the low byte of the doubled small-field-derived base.
3. A byte at +0x15 from the base obtained at 0x05 receives the small-field-derived value’s low byte. Further byte and word stores occur through other bases.
4. A word is read at +0x54 from the base obtained at 0x05, before that field is replaced with the previously loaded cleared-field value.
5. Further accesses through +0x74-derived bases include repeated self-valued +0x24 word stores and repeated +9 byte stores.
6. **Word-valued write at 0x54.** Its value is twice the word saved from the +0x54 read in step 4. This follows a computed +0x14 word store and precedes two further stores of the saved word to that computed field.
7. Two byte stores at the doubled small-field base’s +0x15 receive the low byte of four times the saved word.
8. **Byte-valued write at 0x15.** It receives the doubled small-field base’s low byte.

For these fixed writes, the displayed value widths are byte, word, and byte as identified above; absent global declarations prevent independent confirmation of the actual global-object access widths.

Subsequent computed accesses include doubling a +0x74-loaded word, loading a word through an unsigned byte used as a base, copying a base into its own +0x14 field, forwarding low bytes between records, and repeatedly replacing +0x44 and +0x54 words. A displayed assignment contains two reads of the same +0x74 field; their internal evaluation order is not established.

### Constants and repeated-store boundaries

The following descriptive quantities identify relationships, not source variables:

- **Anchor:** the word saved from the early +0x54 read described above.
- **Adjusted anchor:** four times the anchor, less 0x96.
- **Working base:** four times the adjusted anchor.
- **Link:** the word loaded through +0x74 from a base supplied by a previously read unsigned byte.
- **Doubled link:** twice the link.
- **Payload:** four times the link.
- **Global base:** the value read at fixed address 0x087FBBBC.

All scaling and subtraction retain the arithmetic qualifications above.

Before the repeated region, 0x3A is stored as a byte at four times the link, as a halfword at eight times the link, and as a word at four times the link plus 0x20.

At the working base’s +0x20 word destination, the sequence is:

- Store 0x20.
- Store 0x2F.
- Read an unsigned byte at working base +4 and store its zero-extended value.
- Store 0x20.

Next, the **global-base read at 0x087FBBBC precedes the word-valued write of 0x20 at fixed address 0x60**. The global-base value is consumed as a signed 32-bit word, but its underlying access width is not independently declared.

The repeated region has distinct opening, interior, and trailing boundaries:

**Opening.** Before the first byte/byte/word updates, a word at **eight times the original anchor plus 0x54** receives the payload. Then:

- Global base +0x19 receives the working base’s low byte.
- Working base +0x11 receives the global base’s low byte.
- Global base +0x34 receives eight times the **original anchor**.

**Interior.** Later +0x54 word stores use **eight times the adjusted anchor plus 0x54**, not the opening destination. Each such store receives the payload. The interleaved byte updates use the same two destinations and byte values as the opening updates; subsequent global-base +0x34 stores receive eight times the **adjusted anchor**.

**Trailing updates.** The sequence ends with the two byte updates and the adjusted-anchor +0x34 word update. The next displayed memory operation is the final-region read at 0xA9. There is **no additional +0x54 store after that final +0x34 update**.

This is a finite unrolled sequence. Exact independently verified repetition count remains **documented_only**. Identical writes must not be collapsed, and the opening +0x54 destination must not be replaced by the interior destination.

### Final-region globals and saved values

The final region begins with these ordered observations:

| Position | Access and dataflow |
|---|---|
| First | Read at fixed 0xA9 into a saved 32-bit opaque value. |
| Next | Read the word at payload +0x74 into another saved value. |
| Next | Byte-valued write at fixed 0x3A, with low-byte value eight times the adjusted anchor plus 0x30. |
| Next | Save the word at doubled link +0x14, then the word at working base +4. |
| Later | After several computed byte stores and a self-valued word store at doubled link +0x54, byte-valued write at fixed 0x67 of the saved 0xA9 value’s low byte. |
| Next | Read the word at doubled link +0x44. |
| Next | Read fixed 0x67 and assign that read to fixed 0x21. |

The 0xA9 read is represented through a 32-bit saved result; its global declaration is absent. The writes at 0x3A and 0x67 explicitly supply byte-valued expressions. Neither the standalone read width at 0x67 nor the destination width at 0x21 is established by a supplied declaration. They must not silently be upgraded into proven word or byte accesses.

After the 0x21 assignment, computed operations occur before **two further reads of fixed 0x67**:

- A byte at working base +0x10 receives the loaded +0x44 word’s low byte.
- Global base +0x54 receives that word.
- Doubled link +1 receives the low byte of its signed right-shifted value, using the working base’s low byte as count.
- Global base +0x54 is replaced with the working base.
- A word is read at working base +0x40.
- Global base +0x74 receives the earlier saved working-base +4 word.
- Working base +0x10 receives the +0x40 word, overlapping the earlier byte destination.
- Global base +0x44 receives the doubled link.
- **Fixed 0x67 is read again**, supplying a byte store at working base +9.
- Doubled link +9 receives the working base’s low byte.
- Working base +0x44 receives the full saved 0xA9 word.
- A word is loaded at working base +0x54.
- **Fixed 0x67 is read again**, supplying another byte store at working base +9.

These are separate reads. Computed stores may alias fixed 0x67 or overlap its actual access range. Reusing the value written there earlier is not justified without non-aliasing and memory-observation assumptions.

### Completion region

The word loaded from working base +0x54 becomes another destination base. Its +0x0D receives the saved payload +0x74 word’s low byte. Doubled link +0x54 receives the earlier saved doubled-link +0x14 word.

Further operations save working base +0x14, update bytes and words, and load a word at doubled link +4. Twice that loaded word is the destination of a halfword store of 0x65.

A word loaded through that word’s +0x64 field supplies later address material and the final second argument. The newly obtained destination base’s +0x54 receives the word value 100. Further reads occur through +0x74 and doubled link +0x64, followed by pointer-derived word stores.

The final unresolved transfer receives four displayed arguments, in order:

1. 0x72.
2. The late word loaded through +0x64 from the base obtained at doubled link +4.
3. The earlier saved word from doubled link +0x14.
4. The late word loaded through +0x74 from the same base used for argument 2.

No status-code, character, callback, or ownership interpretation is established.

## Side effects

Observable effects include indirect interactions, fixed-global accesses, computed memory reads and writes, repeated identical stores, and differently sized overlapping stores.

No atomicity, synchronization, rollback, or local error-reporting protocol is shown. Failure can leave all preceding effects visible. Null-like and low addresses are not visibly rejected.

No explicit allocation or release primitive is identified. Dependencies may nevertheless allocate, release, retain addresses, or change lifetimes. Access does not establish ownership, and no global-preservation guarantee is available.

Thread safety, reentrancy, interrupt safety, and memory-mapped-device behavior are **documented_only**.

## Dependencies

F-1bfea92341db is the only supplied opaque function identity. Other indirect destinations have no established opaque-ID mappings or contracts; none are invented here.

Distinct sites need not identify distinct functions. Similar argument patterns need not identify the same function. Secondary register results need not be declared returns.

Dependency effects, memory preservation, ownership behavior, exceptions, and return guarantees remain **documented_only**. The final destination is unresolved, including whether its actual transfer is an ordinary returning call.

## Acceptance examples

These are conditional obligations, not executed tests.

### Input forwarding

With first input 1, the first operation receives the original two inputs followed by 64. With first input 0x04000000, its third argument is zero **if wrapping 32-bit shift semantics apply**.

### Unsigned widening

If a reached +5 unsigned-byte read returns 0xFE, its corresponding widened word store contains 254, not −2.

### Fixed-global order

An access observer must place the read at 0x05 before the byte-valued write at 0x01. The later word-valued write at 0x54 precedes the byte-valued write at 0x15. The global-base read at 0x087FBBBC precedes the word-valued write at 0x60.

These observations do not establish undeclared global widths.

### Repeated-region boundaries

Assuming wrapping arithmetic, an anchor of 0x100 gives an opening +0x54 destination of 0x854. The adjusted anchor is 0x36A, giving an interior destination of 0x1BA4.

The initial global-base +0x34 value is 0x800; subsequent values are 0x1B50. The final +0x34 update is followed by the 0xA9 read, not another repeated +0x54 store.

### Fresh global reads

If an intervening computed store changes memory read at 0x67, a later 0x67 read must reflect the applicable memory semantics, not an assumed cached copy of the initial saved byte. The read feeding 0x21 and both reads feeding working base +9 are distinct observations.

### Partial execution

If a dependency does not return, later suffix effects are not required. If an intervening write aliases a cleared +0x14 field, its later load is not guaranteed to return zero.

### Final transfer

If reached, the transfer’s first argument is 0x72. Its third argument is the saved doubled-link +0x14 word, not necessarily that location’s current contents.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete implicit interface.
- Dependency identities, contracts, and return guarantees.
- Architecture-specific signed shifts, overflow, address arithmetic, and oversized shift counts.
- Missing fixed-global declarations, especially the 0x05 and 0x67 read widths and the 0x21 write width.
- Byte order, alignment, valid memory map, aliases, concurrency, and write-observation behavior.
- Ownership, retention, allocation, and lifetime changes.
- Exact independently verified repeated-store count.
- Correct function boundary, final transfer classification, and normal-completion conditions.

These gaps prohibit a claim of complete executable equivalence; they do not justify removing suspicious accesses or guessing a higher-level replacement.

## Evidence

The contract is based solely on the supplied static representation: explicit argument forwarding, represented value widths, masks and shifts, typed computed accesses, fixed-address dataflow, ordered stores, repeated-region boundaries, and the final argument tuple.

Embedded comments, the prior draft, and reviewer feedback are not independent behavioral authority. Arithmetic consequences are conditional where machine semantics are unresolved; undeclared global access widths remain explicitly qualified.

No runtime tests have been performed. No implementation execution, binary trace, external dependency specification, or independent memory-layout declaration was inspected.
