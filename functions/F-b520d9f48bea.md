<!-- Trusted provenance: F-b520d9f48bea; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b520d9f48bea

## Purpose

F-b520d9f48bea coordinates an ordered sequence of indirect dependency invocations, transforms incoming and returned machine values, reads and modifies shared storage through derived addresses, and performs a final indirect transfer.

No domain-level purpose is established. The numeric constants do not independently establish text formatting, an encoding, an object format, or an external protocol.

This contract distinguishes:

- **Established static evidence:** represented transformations, explicitly typed access widths, retained values, and ordering between separate effects.
- **[INFERENCE]:** interpretations requiring assumptions beyond the supplied representation.
- **documented_only:** unresolved behavior, including dependency semantics and undeclared global types.

Descriptions of executable behavior are conditional on the supplied static representation accurately describing the executable. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface accepts four 32-bit words.

| Input | Interpretation established locally | Argument to F-unknown-001 |
|---|---|---|
| First | Opaque 32-bit value | Unchanged |
| Second | Opaque 32-bit value | Unchanged |
| Third | Opaque 32-bit value | Unchanged |
| Fourth | Unsigned 32-bit integer | Logical right shift by two |

The transformed fourth argument ranges from zero through 0x3fffffff. The two lowest input bits are discarded. No validation, rounding upward, or rejection of nonmultiples of four is represented.

None of the four inputs is established as a pointer, size, handle, enumeration, or ownership token.

### Implicit inputs

Execution also depends on incoming target-selection state, an incoming signed register-carried value used in early shifts, dependency results, fixed-address globals, and memory reachable through calculated addresses.

Some dependency results are represented as 64-bit paired values; others are primary or secondary 32-bit machine results. An invocation displaying no arguments does not establish an argument-free calling convention.

### Outputs and completion

No explicit return value is represented. Observable outputs include dependency invocations, memory accesses, global assignments, and final dispatch.

F-unknown-003 receives four represented arguments:

1. Constant 0x72.
2. A signed 32-bit sample from late-derived-base offset 0x64.
3. A retained 32-bit sample from doubled-base offset 0x14.
4. A later 32-bit sample from late-derived-base offset 0x74.

Intervening mutations separate acquisition of the second and fourth arguments. They are not a simultaneous snapshot. The third argument remains the retained sample despite subsequent writes.

A local return follows the represented final invocation. Actual transfer mechanics, additional implicit state, and whether that transfer returns normally remain **documented_only**.

### Preconditions and ownership

Every reached dependency target must be executable. Every reached memory access must be valid for its actual width and address semantics. No local bounds, alignment, mapping, or target-validity checks are represented.

No allocation, release, retain operation, ownership transfer, or lifetime extension is established locally. Unknown dependencies must not be assumed to preserve globals or reachable memory, or to acquire or release resources.

## Behavior

### Arithmetic and access model

Explicit pointer accesses establish 8-, 16-, or 32-bit operations where their types specify those widths. A word in the descriptions below means 32 bits; a halfword means 16 bits.

Unsigned 32-bit left shifts discard outgoing high bits. Unsigned right shifts insert zeros. Unsigned 64-bit right shifts by 36 and 44 extract the paired high word shifted logically by four and twelve, respectively.

Signed left shifts, signed overflow, right shifts of negative signed values, out-of-range signed conversions, and excessive shift counts lack independently established executable semantics. Assignment into unsigned storage does not retroactively make an earlier signed expression unsigned.

The **conditional machine interpretation** used below assumes 32-bit bit-pattern arithmetic with truncation for otherwise unresolved signed scaling and shifts. It is not an unconditional guarantee.

No explicit conditional branch, data-dependent loop, status check, rollback, or recovery path is represented locally. Dependencies or invalid accesses can nevertheless prevent later effects.

### Undeclared globals

The fixed-address globals have no supplied declarations. Their names, expression widths, and receiving local widths do not establish physical memory-access widths.

| Global location | Established value relationship | Unresolved properties |
|---|---|---|
| 0x05 | Supplies a value converted to unsigned 32 bits for address derivation | Load width, signedness, conversion |
| 0x01 | Receives the small-region base explicitly narrowed to eight bits | Destination width and assignment conversion |
| 0x15 | Receives an explicitly eight-bit-narrowed small-region base | Destination width and assignment conversion |
| 0x54 | Receives twice the retained scaling word through a signed shift | Destination width |
| 0x60 | Receives numeric 0x20 | Destination width |
| 0xa9 | Supplies a value retained in 32-bit storage | Load width and conversion |
| 0x3a | Receives arithmetic involving a character-width conversion | Character signedness, destination width, final conversion |
| 0x67 | Receives an eight-bit-narrowed retained value and is subsequently read | Store/load widths and conversions |
| 0x21 | Receives the subsequently read value from 0x67 | Destination width and conversion |

The late global used to obtain the global base has the same limitation: retention in a signed 32-bit local does not establish the underlying global’s load width.

By contrast, explicit unsigned-byte-pointer reads establish eight-bit samples and zero extension when widened to unsigned words.

### Dependency phase

F-unknown-001 receives the initial argument tuple. Two further indirect invocation events precede the first represented use of a paired result.

The ordered intermediate invocations are collectively designated F-unknown-002. Their represented argument relationships include:

- Primary results or paired low words shifted left by eight.
- Unchanged or separately shifted paired high words.
- Paired-result extraction through unsigned shifts by 36 or 44.
- Explicit zeros and repeated arguments.
- Low-24-bit extraction and masks selecting 11, 13, 16, 17, 18, 19, 20, or 21 low bits.
- Chained shifts with width-sensitive intermediate truncation.
- Secondary machine results and values retained across intervening calls.

Each invocation remains a separate event, including those displaying no arguments. A newer result cannot replace an older retained result merely because their producing calls appear similar.

Complete intermediate signatures, implicit calling-convention state, dependency effects, and failures remain **documented_only**. No dependency is established to validate subsequent addresses.

### Address and layout roles

The following roles describe arithmetic relationships, not recovered objects or disjoint allocations.

| Role | Relationship |
|---|---|
| Aligned candidate | A paired low word interpreted as signed, shifted left by 25, and retained unsigned |
| Scaled candidate | A signed dependency result multiplied by 2²⁵ |
| Small-region field | A signed result shifted left by eight, masked with unsigned 0x7fff, then logically shifted right by six |
| Small-region base | Twice the small-region field |
| Global-derived base | Value from global 0x05 converted to unsigned 32 bits |
| Scaling word | Explicit signed word read at global-derived-base offset 0x54 |
| Fourfold base | Four times the scaling word |
| Adjusted source | Fourfold base minus decimal 150 |
| Computed base | Four times the adjusted source, retained unsigned |
| Width-source word | Signed word read at offset 0x74 from a later unsigned-byte-derived base |
| Doubled base | Twice the width-source word |
| Global base | Late global value retained as signed 32 bits |
| Late-derived base | Signed word read from doubled-base offset 4 near final dispatch |

Under the conditional machine interpretation, the aligned candidate has 25 low zero bits. The small-region field is a multiple of four from zero through 508; its doubled base is a multiple of eight from zero through 1016. These properties do not establish valid memory.

Representative **byte-destination offsets** are 1, 8, 9, 0x0d, 0x10, 0x11, 0x15, and 0x19. A separate byte constant store uses a scaled address without an added offset.

Offsets **4 and 5 are byte-source offsets** in the explicit unsigned byte reads, not byte-destination offsets. Offset 4 also participates in word reads; access width depends on the particular event.

Recurring word-access offsets include 4, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. Bases vary, and narrow accesses may overlap word accesses.

### Initial direct-memory effects

The final paired result of the dependency phase supplies a high-word address base for a word store at offset 0x14. The stored value is the retained aligned candidate.

That high word also supplies the low byte written to aligned-candidate offset 9. A word store through the paired low word scaled by 0x100, at offset 0x54, intervenes before a second byte write to the same offset-9 destination. The second write uses the aligned candidate’s low byte, conditionally zero under the machine interpretation.

Scaled-candidate offset 0x14 is zeroed before an unsigned byte read at its offset 5. Small-region offset 0x14 is then zeroed. The byte sample is stored zero-extended as a word at scaled-candidate offset 0x34.

A subsequent word read at scaled-candidate offset 0x14 is a fresh observation, not a contractual constant zero. Small-region offset 0x14 is zeroed again afterward. Two following byte writes to small-region offset 0x15 remain distinct effects.

### Global-derived feedback and mutations

The conversion of global 0x05 to unsigned 32 bits precedes the assignment to global 0x01. The latter receives the small-region base narrowed to eight bits.

This phase includes byte writes at global-derived-base offset 0x15 and scaled-candidate offset 0x11, together with pointer-derived word writes. The signed scaling-word read at global-derived-base offset 0x54 precedes replacement of that explicitly addressed word.

A pointer read from scaled-candidate offset 0x74 supplies further destinations. Another compound effect contains two represented word reads from small-region offset 0x74: one contributes the destination base, while the other supplies the stored value. Their relative evaluation order and replacement by one shared read are not established.

Subsequent mutations include:

- Repeated self-address word stores at scaling-word-derived offset 0x24.
- Repeated byte stores through the pointer sampled at scaled-candidate offset 0x74.
- Several replacements of small-region offset 0x14.
- Assignment of twice the scaling word to global 0x54.
- Distinct uses of twice, four times, and eight times retained values.
- Self-address stores at offsets 0x14 and pointer-derived writes at offsets 0x44 and 0x54.

The fixed-address assignment at global 0x54 is not independently established as a word store.

Two unsigned byte reads occur at offset 5 of a base previously obtained through a word read. Intervening stores may overlap the source. The later byte sample supplies the base for the word read at offset 0x74 yielding the width-source word. That byte-derived base is limited to 0–255; the global-derived base is not.

### Width-sensitive constants and repeated effects

The width-source word determines three distinct constant stores:

| Width | Destination |
|---:|---|
| 8 bits | Four times the width-source word |
| 16 bits | Eight times the width-source word |
| 32 bits | Four times the width-source word plus 0x20 |

Each stores numeric 0x3a at its represented width. Endianness is not supplied.

Computed-base offset 0x20 receives four ordered word values: 0x20, 0x2f, a zero-extended unsigned byte freshly read from computed-base offset 4, and 0x20 again. The byte read follows the first two stores. It does not write offset 4.

The global base is retained afterward. Global 0x60 then receives 0x20 before a repeated region of explicit stores.

Each group preserves four effects in this order:

1. A word store of four times the width-source word at a scaled destination plus 0x54.
2. A byte store of the computed base’s low eight bits at global-base offset 0x19.
3. A byte store of the global base’s low eight bits at computed-base offset 0x11.
4. A word store of the scaled address value at global-base offset 0x34.

The opening group scales the original scaling word by eight. Subsequent groups scale the adjusted source by eight. Repeated occurrences remain separate access events even when their addresses and values match. This contract leaves numerical multiplicity **documented_only**; no runtime iteration condition is established.

### Retained samples and global assignments

The value obtained from global 0xa9 is retained as 32 bits. A word is then sampled at offset 0x74 from four times the width-source word.

The assignment to global 0x3a follows that sample and precedes word samples from doubled-base offset 0x14 and computed-base offset 4. Its expression converts the adjusted source to a character-width value, multiplies the promoted result by eight, and adds 0x30. Character signedness and destination conversion remain material. Neither an eight-bit destination nor text formatting is established.

Later explicit mutations place:

- The computed base’s low eight bits at doubled-base offset 0x0d.
- Constant 0x6c at computed-base offset 8.
- The global base’s low eight bits at computed-base offsets 0x0d and 9.
- The doubled base as a word at its own offset 0x54.

Only afterward does global 0x67 receive the retained 0xa9-derived value narrowed to eight bits.

A word read at doubled-base offset 0x44 separates that assignment from the read of global 0x67 used for assignment to global 0x21. No intervening local store is represented. Equal stored values require compatible global declarations and stable ordinary storage; identical byte writes are not established unconditionally.

### Final rereads and dispatch

The doubled-base offset-0x44 sample supplies a byte store at computed-base offset 0x10, a word store at global-base offset 0x54, and a shifted byte store at doubled-base offset 1.

The shift count is the computed base masked to eight bits, not explicitly reduced modulo 32. Excessive counts and right shifts of negative signed values remain unresolved.

Global-base offset 0x54 is overwritten with the computed base. A word from computed-base offset 0x40 is retained. The earlier computed-base offset-4 word sample is stored to global-base offset 0x74 before that retained offset-0x40 word is stored to computed-base offset 0x10. Global-base offset 0x44 then receives the doubled base.

Two later byte writes at computed-base offset 9 each use a separate read of global 0x67. Between those reads are a byte write at doubled-base offset 9, a word write of the retained 0xa9-derived value at computed-base offset 0x44, and a word read at computed-base offset 0x54. Aliasing may affect the second global read.

The earlier fourfold-width-source offset-0x74 sample supplies low-eight-bit writes at a newly derived offset 0x0d and doubled-base offset 0x11. Doubled-base offset 0x54 is restored from its retained offset-0x14 sample.

A fresh word read at computed-base offset 0x14 supplies a later derived byte destination at offset 0x11. Further byte and word writes replace computed-base offsets 9 and 0x44.

A word read at doubled-base offset 4 supplies the late-derived base. A halfword store of 0x65 through twice that base precedes sampling the final second argument at late-derived-base offset 0x64. Derived stores, including word value decimal 100 at offset 0x54, intervene before sampling the fourth argument at late-derived-base offset 0x74.

Finally, a word read at doubled-base offset 0x64 supplies another destination base. After a byte mutation at doubled-base offset 9, that destination receives the second argument at offset 0x54 and is itself stored as a word through twice the second argument. Final dispatch follows.

## Side effects

Established local effects comprise indirect invocations, explicit mixed-width pointer reads and writes, and assignments involving undeclared globals.

Access events matter independently of final ordinary-memory values. Repeated stores, overwritten values, fresh reads, and separately sampled globals cannot be discarded solely because final states appear equivalent.

Fixed-address and derived storage are not established as disjoint. Width does not establish atomicity, volatility, synchronization, or a memory-ordering guarantee.

Earlier effects may remain if a dependency does not return or a later access fails. No local cleanup handler, rollback, explicit error result, or recovery policy is represented.

## Dependencies

| Opaque ID | Boundary | Established relationship |
|---|---|---|
| F-unknown-001 | Initial indirect invocation | Three unchanged words and the unsigned fourth word logically shifted right by two |
| F-unknown-002 | Ordered intermediate invocation set | Transformed primary, paired, secondary, zero, repeated, and retained values |
| F-unknown-003 | Final indirect invocation | Constant 0x72 and the three sampled or retained arguments specified above |

These IDs do not establish distinct implementations. F-unknown-002 denotes multiple ordered invocation events, not one interchangeable helper. Dependency ownership, global preservation, failures, additional arguments, and return behavior remain unresolved.

## Acceptance examples

These are conditional static examples, not executed tests.

### Initial unsigned transformation

Fourth inputs zero through three produce initial fourth argument zero. Inputs four through seven produce one. Input 0xffffffff produces 0x3fffffff. This establishes only the argument transformation.

### Paired extraction

A paired result whose high word is 0x12345678 yields 0x00012345 after unsigned 64-bit right shift by 44. Passing the unchanged high word would differ.

### Global-derived versus byte-derived bases

If global 0x05 supplies a value converting to unsigned 32-bit 0x180, the scaling-word read uses base 0x180, not 0x80. A compatible global declaration is required.

An explicit unsigned byte sample of 0xe1 instead widens to 0x000000e1. Its eight-bit range is established.

### Byte-source offsets

If the explicit unsigned byte read at computed-base offset 4 returns 0xe1, the corresponding word store at computed-base offset 0x20 receives 0x000000e1. That event reads offset 4; it does not perform a byte store there.

Likewise, the explicit offset-5 byte samples read their respective source locations. Their later use for address derivation does not turn those source offsets into byte destinations.

### Retained global value

If acquisition from global 0xa9 produces retained value 0x123456ab, the later expression assigned to global 0x67 supplies narrowed value 0xab even if global 0xa9 changes. The destination width remains unresolved.

With separately established ordinary unsigned eight-bit storage at globals 0x67 and 0x21, and no external mutation or side-effecting read, the subsequent copy to 0x21 yields 0xab.

### Character arithmetic

If the adjusted source converts to character value 1, the expression supplied to global 0x3a is 0x38. The destination declaration still determines assignment conversion and storage width.

### Fresh observations and interruption

If intervening aliasing changes the value read from global 0x67 for the second later byte destination to 0x5e, that destination receives 0x5e. Reusing the earlier sample would differ.

Previously zeroed storage need not read back as zero after overlapping writes. If a dependency does not return, subsequent effects are not required to occur.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and caller-level success criteria.
- Complete calling convention, intermediate signatures, and dependency semantics.
- Undeclared global types, access widths, signedness, and conversions.
- Signed arithmetic, character signedness, excessive shifts, and address-conversion semantics.
- Mapping, bounds, alignment, endianness, aliasing, and lifetime validity.
- Relative evaluation order of the identified compound reads.
- Numerical multiplicity of the repeated region.
- Dependency resource effects and global preservation.
- Final target mechanics, implicit state, return behavior, fault signaling, concurrency, and reentrancy.

Unknowns do not authorize invented validation, fallback values, ownership rules, cleanup, or cached-read substitutions.

## Evidence

The supplied static representation supports the four-word interface, initial unsigned shift, ordered indirect invocations, explicit mixed-width pointer accesses, retained samples, global value dependencies, and final dispatch.

Explicit unsigned byte reads establish offsets 4 and 5 as byte-source offsets in the identified events. The represented byte stores use other offsets or an unoffset scaled destination. Possible address aliasing does not change whether an individual represented event is a read or write.

The evidence distinguishes pointer-access widths from undeclared global assignments. Conversion of global 0x05 to unsigned 32 bits does not establish a byte load. Retention from global 0xa9 in 32-bit storage does not establish a word load. Eight-bit narrowing before assignment to global 0x67 does not establish its destination width.

Comments, naming cues, prior prose, and feedback are not independent evidence of missing declarations or intent. No dependency implementations, implementation access, runtime execution, or runtime tests were available.
