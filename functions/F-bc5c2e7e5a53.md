<!-- Trusted provenance: F-bc5c2e7e5a53; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bc5c2e7e5a53

## Purpose

F-bc5c2e7e5a53 performs an ordered sequence of unresolved indirect invocations, transforms dependency-produced values, and then reads and modifies fixed-address and computed-address memory. Its final visible transfer supplies four values to an unresolved destination.

No application-level purpose is established. The constants, repeated offsets, and repeated writes do not establish string construction, object initialization, collection management, or a particular protocol.

This contract separates:

- **Established static evidence:** displayed argument uses, transformations, accesses, and their represented order.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved execution details or incompletely enumerated behavior.

Requirements are conditional on execution reaching the relevant operation and on the supplied representation accurately describing it. No runtime tests have been performed.

## Interface

### Explicit inputs and output

| Input | Width | Established use |
|---|---:|---|
| First input | 32 bits | Passed unchanged to the first indirect invocation. |
| Second input | 32 bits | No displayed direct use. |
| Third input | Unsigned 32 bits | Logically shifted right by three and supplied to an early invocation. |

No explicit return value is displayed. The representation does not establish the complete ABI, preserved registers, or meaningful final register contents.

Changing only the second input introduces no displayed direct data dependency. It does not establish whole-execution equivalence: unresolved dependencies may observe ambient state outside the displayed argument list.

### Ambient inputs

Execution also depends on three incoming 32-bit register values, an incoming link-related value, secondary results from earlier invocations, dependency results represented as either 32-bit values or 64-bit pairs, and memory contents.

Important direct memory inputs include:

- A byte at fixed address 0x05.
- A 32-bit global at 0x087fbbbc.
- A 32-bit value at fixed address 0xa9.
- Separately sampled bytes at fixed address 0x67.
- Numerous computed-address bytes and words.

The global and fixed-address inputs are sampled during mutation, not collectively at entry.

### Widths, layout, and preconditions

Direct accesses include 8-bit reads and writes, 16-bit writes, and 32-bit reads and writes. Represented 64-bit dependency results are split into low and high 32-bit components.

Addresses are represented through 32-bit quantities. Offsets describe access locations, not verified structure fields. For example, a byte at offset 0x15 overlaps a word beginning at offset 0x14. No byte order, object extent, alignment guarantee, allocation size, or array bound is established.

Normal continuation requires executable indirect destinations, compatible calling conventions, and accessible memory at every reached address and access width. This includes low and potentially unaligned addresses. The displayed body does not validate these conditions or translate violations into explicit error results.

## Behavior

### Dependency-driven preparation

The first invocation receives the first explicit input and an incoming unsigned register value shifted right by two. Its destination is derived from the incoming link-related value.

Two invocations with no displayed arguments follow. The next invocation receives another incoming register value logically shifted right by 22 and then left by ten, a secondary result from an earlier invocation, and the third input logically shifted right by three. Later early invocations receive another incoming register value shifted right by two and an explicit zero.

A long ordered invocation chain follows. Displayed argument counts range from zero to four. Absence of displayed arguments does not establish absence of register, global, or memory inputs.

Arguments include transformed low words, separately supplied high words, repeated copies of the same transformed value, explicit zeros, masked low-24-bit values, and values extracted from unsigned 64-bit results by right shifts of 34, 36, or 44 bits. Other displayed transformations include left shifts by eight and larger counts, successive shifts, and scaling.

No displayed loop or conditional branch governs this chain. That does not establish that every dependency returns normally. Dependencies cannot be collapsed, reordered, or assigned conventional helper roles without their contracts.

### Arithmetic interpretation

For established unsigned 32-bit shifts:

- The third input shifted right by three ranges from zero through 0x1fffffff.
- A low-24-bit mask discards the original upper eight bits.
- A 32-bit left-by-eight bit-vector transformation retains only the original low 24 bits.

Unsigned 64-bit right shifts by 34, 36, and 44 leave at most 30, 28, and 20 significant bits, respectively.

Signed-looking large shifts and multiplications appear elsewhere. Their exact machine overflow and signed-shift behavior is **documented_only**; this contract does not impose source-language signed-overflow semantics. Numerical examples using truncating arithmetic are explicitly conditional on a 32-bit bit-vector interpretation.

A late dependency result is shifted left by eight, masked to 15 bits, and logically shifted right by six. Call the resulting arithmetic value the **small component**. Under the stated bit-vector interpretation, it is a multiple of four from zero through 508. The **doubled small base** is twice that value, a multiple of eight from zero through 1016. These bounds do not establish address accessibility.

### Initial direct mutations

For this section:

- The **shifted-result base** is a retained dependency low word shifted left by 25.
- The **large scaled base** is another retained 32-bit result multiplied by 0x02000000.
- The **saved shifted word** is a retained result shifted left by eight.
- The **final pair** is the last represented 64-bit dependency result before direct mutation.

The first direct word write stores the shifted-result base at the final pair’s high word plus 0x14. A byte write at the shifted-result base plus 0x09 then supplies the low byte of that high word. **Between this and the next byte write**, a 32-bit write stores the large scaled base at the final pair’s low word multiplied by 256, plus 0x54. The second byte write revisits the shifted-result base plus 0x09 and supplies the low byte of the shifted-result base.

The byte-write operands differ; their narrowed byte values need not differ. The intervening word write can overlap either byte destination.

Next, the large scaled base plus 0x14 receives a zero word. A byte is read at that base plus 0x05, followed by a zero word write at the doubled small base plus 0x14 and a word write of the zero-extended sampled byte at the large scaled base plus 0x34.

The word at the large scaled base plus 0x14 is then read. Another zero word write revisits the doubled small base plus 0x14, after which two byte writes at the doubled small base plus 0x15 supply the low byte of the word just read.

That word is zero only if intervening aliasing writes or external effects have not changed it. Its later use as an address base can conditionally produce a write at address 0x54, but that consequence must not replace the actual read.

### Linked updates and explicit low-address writes

The byte at fixed address 0x05 is sampled and zero-extended into an address base. A byte write at fixed address 0x01 supplies the narrowed doubled small base. The byte-derived base plus 0x15 receives the narrowed small component.

The large scaled base plus 0x11 receives the low byte of the saved shifted word. A word write through the previously reloaded word plus 0x54 supplies the saved shifted word, and the large scaled base plus 0x11 is then overwritten with zero.

The word at the byte-derived base plus 0x54 is read before that location is replaced. Call this saved word the **link value**. Later direct effects use it both as data and as an address component.

Further updates read links at offset 0x74, write through those links at offset 0x54, and repeat self-value word writes at the link value plus 0x24 and narrowed link-value writes at a loaded base plus 0x09. Repeated reads and writes are distinct events, not assumed redundant.

Two fixed-address writes occur amid these computed-address writes:

- After a computed word write at the doubled small base plus 0x14 containing a retained result shifted left by 26, **fixed address 0x54 receives a 32-bit word containing the link value shifted left by one**. Two subsequent word writes at the doubled small base plus 0x14 supply the link value.
- Two byte writes at the doubled small base plus 0x15 supply the narrowed four-times-link value. **Fixed address 0x15 then receives a byte containing the narrowed doubled small base.** The next computed word write, at four times the link value plus 0x54, supplies the saved shifted word.

These fixed-address writes are direct state changes, independent of unresolved dependency semantics.

The remaining linked updates scale loaded values by two, four, and eight; write self-values at offsets 0x14 and 0x24; and use reads at offsets 0x04, 0x05, 0x64, and 0x74 to select later destinations. Byte writes at offsets 0x09, 0x0d, and 0x15 interleave with word writes at offsets 0x14, 0x34, 0x44, and 0x54. Overlap can therefore affect subsequent data and address selection.

### Constant writes, global sampling, and repetition

A later loaded word determines three separate writes of numeric 0x3a: a byte at four times that word, a halfword at eight times it, and a word at four times it plus 0x20.

The following descriptive bases identify the subsequent region without implying object layouts:

- The **adjusted base** is four times the link value, minus 0x96.
- The **publication base** is four times the adjusted base.
- The **linked base** is twice the loaded word used for the three 0x3a writes.
- The **scaled link base** is four times that same loaded word.

At the publication base plus 0x20, four word writes occur in order: 0x20, 0x2f, a zero-extended byte read at the publication base plus 0x04, and 0x20 again. The byte is sampled after the second write and before the third.

**After all four writes, the 32-bit global at 0x087fbbbc is read.** Its sampled value becomes the **global-derived base** for the repeated region and later accesses. **After that read, fixed address 0x60 receives the word 0x20.** Neither hoisting the global read nor substituting an entry-time snapshot is established as equivalent.

The repeated region interleaves word writes at scaled destinations plus 0x54, byte writes at the global-derived base plus 0x19 and publication base plus 0x11, and word writes at the global-derived base plus 0x34.

The byte operands are the narrowed publication base and narrowed global-derived base. The first group uses eight times the link value for its scaled destination and offset-0x34 word. Subsequent groups use eight times the adjusted base. Their offset-0x54 word operand is the scaled link base.

The exact repetition count is not enumerated in this contract and remains **documented_only**. No single-group replacement or complete access-count oracle is established.

### Final fixed-address sampling and interleaved mutations

The final region starts with a **32-bit read at fixed address 0xa9**. Call its saved result the **fixed-word sample**. A word is then read at the scaled link base plus 0x74. Next, **fixed address 0x3a receives a computed byte: eight times the adjusted base plus 0x30, narrowed to eight bits**.

After the 0x3a write, the linked base plus 0x14 is read and saved for the terminal transfer. A word at the publication base plus 0x04 is also saved. The linked base plus 0x0d receives the narrowed publication base; the publication base receives byte writes of 0x6c at offset 0x08 and the narrowed global-derived base at offsets 0x0d and 0x09. A word write at the linked base plus 0x54 supplies the linked base itself.

**Fixed address 0x67 then receives the low byte of the fixed-word sample.** A word is read at the linked base plus 0x44. **Only after that computed read is the byte at 0x67 read and written to fixed address 0x21.** The 0x21 write is not specified as a direct copy of the earlier 0xa9 sample: aliasing or external effects may change the 0x67 read.

The newly loaded offset-0x44 word supplies a byte write at the publication base plus 0x10 and a word write at the global-derived base plus 0x54. A byte write at the linked base plus 0x01 uses that word right-shifted by the low byte of the publication base. Its signed and oversized-count semantics remain unresolved. The global-derived base plus 0x54 is then overwritten with the publication base.

A word is read at the publication base plus 0x40. The previously saved publication-offset-0x04 word is written at the global-derived base plus 0x74, followed by the newly read offset-0x40 word at the publication base plus 0x10. The global-derived base plus 0x44 receives the linked base.

**A fresh byte read at 0x67 supplies a write at the publication base plus 0x09.** The linked base plus 0x09 then receives the narrowed publication base, and the publication base plus 0x44 receives the full fixed-word sample.

A word is read at the publication base plus 0x54; call its result the **final selected base**. **Another fresh byte read at 0x67 supplies another write at the publication base plus 0x09.** These two 0x67 reads are separated by computed-address writes and a computed-address read. They are not interchangeable with each other or with the initial 0xa9 read.

The final selected base plus 0x0d receives the low byte of the earlier scaled-link-offset-0x74 sample. The linked base plus 0x54 receives its saved offset-0x14 word. A new word is read at the publication base plus 0x14. That read precedes a byte write at the linked base plus 0x11, another byte write at the publication base plus 0x09 containing the narrowed final selected base, and a word write at the publication base plus 0x44 containing that base.

A word read at the linked base plus 0x04 selects the remaining linked accesses. Twice this loaded value receives a 16-bit write of 0x65. A word is then read at its offset 0x64. The final selected base receives the narrowed publication-offset-0x14 sample at offset 0x11 and a word of decimal 100 at offset 0x54.

The selected value’s offset 0x74 is read, followed by a word read at the linked base plus 0x64. Final writes place the narrowed selected value at the linked base plus 0x09, the saved selected-offset-0x64 word at the newly loaded base plus 0x54, and that newly loaded base through twice the saved selected-offset-0x64 word.

### Terminal transfer

The terminal unresolved transfer supplies, in order:

1. 0x72.
2. The saved selected-offset-0x64 word.
3. The earlier saved word from the linked base plus 0x14.
4. The later selected-offset-0x74 word.

A return is displayed afterward. Normal return from the unresolved destination is not established.

## Side effects

Mutation is nontransactional. Faults or nonreturning dependencies can expose a completed prefix of writes. No rollback, synchronization, explicit error result, or failure cleanup is displayed.

Reads must observe memory at their actual sampling points. Computed addresses may alias fixed addresses, other computed destinations, or overlapping narrow and wide accesses. Repeated writes cannot be discarded merely because their operands match.

Dependency side effects and state preservation are unknown. No explicit allocation or release is identified, but either may occur inside dependencies. Numeric values passed or stored as addresses do not establish ownership transfer, lifetime guarantees, or release responsibility.

## Dependencies

| Opaque ID | Established interface evidence | Unresolved contract |
|---|---|---|
| F-opaque-001 | Preparation invocation surface; zero to four displayed arguments; some results consumed as 32-bit words or 64-bit pairs. | Target identities, complete ABI, additional inputs, preservation, memory effects, ownership, errors, and termination. |
| F-opaque-002 | Terminal unresolved transfer with four displayed values, first 0x72. | Destination selection, additional inputs, return behavior, ownership, and side effects. |

These are documentation handles. F-opaque-001 does not assert a shared target for all preparation calls; F-opaque-002 does not assert a distinct target.

## Acceptance examples

These are conditional static consequences, not executed tests.

- **Third-input boundary:** Inputs 7, 8, and 0xffffffff supply early shifted arguments 0, 1, and 0x1fffffff.
- **Truncation:** Under 32-bit bit-vector semantics, shifting 0xab123456 left by eight produces 0x12345600. Its low-24-bit masked form is 0x00123456.
- **Small component:** A contributing result whose low seven bits are all set produces small component 508 and doubled small base 1016. The explicit fixed-address 0x15 byte write consequently supplies 0xf8, if reached.
- **Equal byte outcomes:** If the final pair’s high word and shifted-result base have identical low bytes, the initial two offset-0x09 byte writes supply equal bytes. The intervening word write remains part of the access order.
- **Explicit 0x54 write:** If the saved link value is 3, the identified fixed-address word write at 0x54 supplies 6. It occurs between the shifted-result computed word write and the subsequent link-value word writes.
- **Global sampling:** If the final publication-offset-0x20 write changes an alias of 0x087fbbbc, the following global read observes that updated memory under ordinary stable-memory assumptions.
- **Separate fixed-address reads:** If the publication base plus 0x44 aliases 0x67, its intervening word write can alter the later 0x67 byte sample. Reusing the earlier sample is not generally equivalent.
- **Interrupted execution:** A fault requires neither an error status nor restoration of earlier writes.
- **Terminal transfer:** Reaching F-opaque-002 requires first displayed supplied value 0x72, but does not guarantee normal return.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid caller scenarios, complete ABI, and function-boundary completeness.
- Dependency identities, contracts, global preservation, and ownership effects.
- Signed-looking overflow, signed right shifts, and oversized shift counts.
- Byte order, alignment, memory mapping, access observability, and concurrency.
- Complete alias relationships, allocation boundaries, lifetimes, and ownership.
- Exact repeated-region access count.
- Normal termination and fault delivery.

**Inferred intent:** repeated stores may publish linkage or construct output. Neither interpretation is established or normative.

## Evidence

This contract is based on the supplied static function representation, not comments, prior-document assertions, dependency implementations, or runtime observations.

The fixed-address effects at 0x54, 0x15, 0x087fbbbc, 0xa9, 0x3a, 0x67, and 0x21 are represented direct accesses. Their widths and sampling positions are not unresolved dependency behavior.

No runtime tests, smoke runs, ABI checks, dependency-resolution checks, or memory-map checks have been performed.
