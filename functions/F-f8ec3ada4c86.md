<!-- Trusted provenance: F-f8ec3ada4c86; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f8ec3ada4c86

## Purpose

F-f8ec3ada4c86 performs an ordered sequence of indirect invocations, retains and transforms dependency results, mutates computed-address memory and fixed globals, and finishes with an unresolved indirect dispatch.

No application-level purpose is established. Numeric constants corresponding to characters do not establish text output. Repeated field offsets do not establish a particular object type.

This contract distinguishes:

- **Established static evidence:** represented value widths, explicitly sized memory accesses, data dependencies, and ordering.
- **Inferred intent:** descriptive region names used to explain relationships, without recovered type or ownership claims.
- **documented_only:** behavior requiring unavailable declarations or dependency contracts, together with explicitly identified trace details not enumerated here.

A fixed global’s address does not establish its storage width. Likewise, assigning an eight-bit source or retaining a read in a thirty-two-bit value does not establish that global’s physical access width.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | Forwarded unchanged to the initial invocation. |
| Second argument | 32 bits | Forwarded unchanged to the initial invocation. |
| Third argument | Signed 32 bits | Forwarded unchanged initially; later shifted left by 14 for another invocation. |

The visible body does not directly dereference these arguments. Dependencies may interpret them as addresses, handles, or ordinary values; their interpretations remain unknown.

### Implicit inputs

Execution also depends on:

- An incoming control-address value.
- An incoming signed thirty-two-bit register value.
- Primary, wide, and secondary-register dependency results.
- Contents of computed-address memory and fixed globals.
- An unresolved terminal destination.

The fixed global at address 5 supplies a value converted to an unsigned thirty-two-bit address base. Its range is not established as 0–255. Its declaration, physical read width, signedness, and extension behavior are **documented_only**.

The fixed global at 0x087fbbbc supplies a retained signed thirty-two-bit addressing value. The global at 0xa9 supplies a retained thirty-two-bit value. Later references to the global at 0x67 are separate reads, not unconditional reuse of an earlier assignment source.

### Output and preconditions

No return value, status code, output length, or error object is declared. The terminal dispatch receives four arguments. If that destination returns normally, the represented body returns without a declared result; whether it returns is **documented_only**.

Normal completion requires executable indirect destinations and valid reached memory accesses, including their actual widths, alignment requirements, and access permissions. Fixed-global validity requirements cannot be fully specified without their declarations.

No visible validation, rollback, or recovery enforces these preconditions.

## Behavior

### Invocation phase

The represented body contains a straight-line invocation sequence without conditional selection or an explicit retry loop.

The initial destination is the incoming control-address value plus 0xffe. It receives the three explicit inputs unchanged, followed by the incoming implicit register value shifted left by nine.

Subsequent destinations generally use retained control-address constants or represented code-label addresses plus 0xffe. These address producers are distinct from ordinary dependency results. The sequence does not establish either a shared destination or uniform advancement from the preceding destination.

Established early argument relationships include:

- A thirty-two-bit result shifted left by eight.
- A sixty-four-bit result supplying its low word shifted left by eight, its high word unchanged, and its high word shifted left by six.
- Another wide result supplying the same shifted low word in the first and third positions, its high word in the second, and the third explicit input shifted left by fourteen in the fourth.

Later invocations use masks, shifts, extracted words, zeros, repeated arguments, secondary-register results, and values retained across intervening calls.

An invocation with no explicitly represented arguments does not establish a nullary interface or cleared argument registers. A discarded primary result does not establish purity or make the invocation removable.

The exhaustive destination and argument-producer trace is not enumerated here and is **documented_only for exact trace comparison**. This omission is separate from the genuinely unresolved identities and signatures of the destinations.

### Widths, arithmetic, and conversions

Explicit computed-memory operations establish eight-, sixteen-, and thirty-two-bit access widths. Some dependency results are represented as sixty-four-bit quantities.

Unsigned thirty-two-bit arithmetic and shifts retain the resulting thirty-two-bit word. Bits discarded by a left shift are not recovered by a later right shift. Masking before shifting can alter the result.

A wide result’s low word comprises bits 0–31; its high word comprises bits 32–63. Logical full-width shifts by 34, 36, and 44 therefore correspond to logical high-word shifts by two, four, and twelve.

Address expressions include scaling by two, four, eight, 256, and \(2^{25}\), together with subtraction of 0x96. Several expressions use signed thirty-two-bit representations. Overflowing signed arithmetic, negative signed left shifts, signed right shifts, and invalid shift counts require target semantics not established here.

Explicit unsigned-byte loads widen without sign extension. Explicit byte stores retain eight bits. Explicit sixteen-bit stores affect two bytes even when their value fits in one byte. Endianness and alignment behavior remain unresolved.

**Plain-character conversion and subsequent arithmetic are distinct operations.** For the assignment to fixed global 0x3a, the adjusted value is first converted to plain char. That character value is then promoted to signed thirty-two-bit int. Multiplication by eight and addition of 0x30 operate on that promoted int; the character constants also have int type. The expression produces an int-valued result, not a character-valued result. There is no intermediate or final eight-bit truncation inherent in this arithmetic.

Plain-char signedness and conversion of an out-of-range adjusted value remain unresolved. Conversion of the resulting int for assignment to the destination global, and that global’s physical write width, are separately unresolved.

### Descriptive regions and retained values

These names describe dataflow, not recovered types:

| Name | Definition |
|---|---|
| Scaled root | A retained dependency result multiplied by \(2^{25}\). |
| Shifted root | A retained dependency-derived word shifted left by 25. |
| Compact field | A dependency result shifted left by eight, masked with 0x7fff, then logically shifted right by six. |
| Compact root | Twice the compact field. |
| Captured link | The word read at offset 0x54 from the converted address-5 global value. |
| Fourfold region | Four times the captured link. |
| Adjusted value | The fourfold-region address minus 0x96. |
| Repeated-write region | Four times the adjusted value. |
| Anchor | The retained signed thirty-two-bit value read from fixed global 0x087fbbbc. |
| Final working region | Twice a later linked word obtained through unsigned-byte-derived addressing. |

Regions may overlap one another and fixed globals. These names establish no allocation boundaries, ownership, or non-aliasing guarantees.

### Initial mutations

The final wide dependency result supplies two addressing components. Its high word supplies the base for a word store at offset 0x14 containing the shifted root. Shifted-root offset 9 then receives the high word’s low eight bits.

A word store at offset 0x54 from the wide result’s low word scaled by 256 receives the scaled-root address. Shifted-root offset 9 is subsequently overwritten with the shifted root’s low eight bits.

Scaled-root offset 0x14 is cleared before an unsigned-byte read at scaled-root offset 5. Compact-root offset 0x14 is then cleared, and the loaded byte is widened into a word store at scaled-root offset 0x34. Only afterward is scaled-root offset 0x14 read and retained.

That retained word is not unconditionally zero: intervening accesses may overlap the clear.

Compact-root offset 0x14 is cleared again. Two successive byte stores at compact-root offset 0x15 use the retained word’s low eight bits.

### Fixed-global input and linked mutations

The address-5 global is read and converted to unsigned thirty-two bits before the assignment to fixed global 1. The latter assignment supplies an explicitly eight-bit value derived from the compact root; the global’s physical store width remains unknown.

The captured address-5 conversion supplies the base for a byte store at offset 0x15 containing the compact field’s low eight bits and a later word read at offset 0x54.

Between these accesses, the body writes scaled-root offset 0x11, stores a retained shifted dependency result through the earlier retained word at offset 0x54, and clears scaled-root offset 0x11. The subsequent offset-0x54 read captures the link; its source word is then overwritten with the earlier retained word.

Further linked effects include:

- Following word fields at offsets 0x74, 0x64, and 4.
- Self-address stores, including repeated stores at captured-link offset 0x24.
- Replacements of offset-0x54 fields.
- Repeated byte writes using unchanged retained sources.
- Unsigned-byte loads at offset 5 whose widened values become bases for later word reads at offset 0x74.

Fixed global 0x54 is assigned twice the captured link. Fixed global 0x15 receives an explicitly eight-bit source derived from the compact root. Neither source expression establishes its destination global’s write width.

These accesses remain ordered effects even where repeated writes supply identical values. The exhaustive intermediate linked-access trace is not enumerated and is **documented_only for exact trace comparison**.

### Constants, repeated updates, and anchor capture

A later linked value determines three stores of 0x3a: a byte store at four times that value, a sixteen-bit store at eight times it, and a word store at offset 0x20 from four times it.

Repeated-write-region offset 0x20 receives four word stores in order: 0x20, 0x2f, a widened unsigned byte read from that region’s offset 4, and 0x20 again. The byte read follows the first two stores.

The anchor global is read and retained before fixed global 0x60 is assigned 0x20. Their physical access widths remain unresolved.

Each following repeated group has this ordered effect pattern:

| Order | Explicit computed-memory effect |
|---:|---|
| 1 | Word store at scaled-base offset 0x54. |
| 2 | Byte store at anchor offset 0x19 containing the repeated-write region’s low eight bits. |
| 3 | Byte store at repeated-write-region offset 0x11 containing the anchor’s low eight bits. |
| 4 | Word store at anchor offset 0x34 containing the scaled base. |

The first group uses eight times the captured link as its scaled base. Later groups use eight times the adjusted value. The offset-0x54 payload is four times the later linked value.

The anchor is retained, not reread for each group. This is a finite explicitly repeated sequence, not an established runtime loop. Its exact multiplicity is not enumerated here and is **documented_only for trace comparison**; repeated stores are not thereby authorized to collapse.

### Final captures and the 0x3a assignment

After the groups, fixed global 0xa9 is read into a retained thirty-two-bit value. This precedes both the word read at offset 0x74 from the repeated offset-0x54 payload region and the assignment to fixed global 0x3a.

The 0x3a assignment supplies the int-valued expression described above: eight times the promoted plain-char conversion of the adjusted value, plus 0x30. It is not generally eight times the original adjusted value plus 0x30. It is also not inherently reduced modulo 256.

Words are then retained from final-working-region offset 0x14 and repeated-write-region offset 4. Subsequent mutations place:

- The repeated-write region’s low eight bits at final-working-region offset 0x0d.
- Byte value 0x6c at repeated-write-region offset 8.
- The anchor’s low eight bits at repeated-write-region offsets 0x0d and 9.
- The final working region’s own address in its word field at offset 0x54.

Fixed global 0x67 is next assigned an explicitly eight-bit value extracted from the retained 0xa9-derived word. Its full stored representation remains unresolved.

### Three separate reads of fixed global 0x67

The first read follows a word capture from final-working-region offset 0x44. Its value is assigned to fixed global 0x21. Both globals’ access widths and assignment conversions remain unresolved.

Before the second read, computed-memory effects include:

- A byte store of the captured offset-0x44 word at repeated-write-region offset 0x10.
- Two successive word updates to anchor offset 0x54, first with that captured word and later with the repeated-write-region address.
- A byte store at final-working-region offset 1 using a signed right shift with a count from the repeated-write address’s low eight bits.
- A word read at repeated-write-region offset 0x40.
- A word store of the previously retained offset-4 value at anchor offset 0x74.
- A word copy of the offset-0x40 value to repeated-write-region offset 0x10.
- A word store of the final-working-region address at anchor offset 0x44.

The second 0x67 read supplies a byte store at repeated-write-region offset 9.

The body then writes the repeated-write region’s low eight bits to final-working-region offset 9, stores the retained thirty-two-bit 0xa9-derived value at repeated-write-region offset 0x44, and captures a word from repeated-write-region offset 0x54.

The third 0x67 read supplies another byte store at repeated-write-region offset 9.

Intervening stores may overlap the global’s storage. The three read values need not agree. None refreshes the retained 0xa9-derived word.

### Terminal mutations and dispatch

The captured repeated-write-region offset-0x54 word becomes a linked base. Its offset 0x0d receives the low eight bits of the earlier captured offset-0x74 word.

Final-working-region offset 0x54 is replaced with the word retained from its offset 0x14. This does not establish restoration of its previous offset-0x54 contents.

The body captures repeated-write-region offset 0x14, updates bytes, and replaces repeated-write-region offset 0x44 with the linked base.

A word read at final-working-region offset 4 supplies another base. An explicit sixteen-bit store of 0x65 occurs at twice that base. Its offset-0x64 word is then captured. Intervening linked stores include the retained repeated-write-region offset-0x14 value’s low byte at linked-base offset 0x11 and word value 100 at linked-base offset 0x54.

The same base’s offset-0x74 word is captured next. A word read from final-working-region offset 0x64 supplies an address used in the final mutations: the captured offset-0x64 argument is stored at that address’s offset 0x54, and that address is stored at twice the captured argument.

The unresolved terminal dispatch receives:

| Position | Value |
|---|---|
| First | 0x72 |
| Second | Captured offset-0x64 word from the base obtained through final-working-region offset 4. |
| Third | Earlier retained word from final-working-region offset 0x14. |
| Fourth | Captured offset-0x74 word from the same base as the second argument. |

Later aliasing writes do not imply reloading these retained arguments.

## Side effects

Computed-memory accesses explicitly distinguish byte, sixteen-bit, and thirty-two-bit operations. Overlapping accesses are possible; recurring offsets do not establish a common structure.

| Fixed address | Represented effect; physical access width unresolved |
|---|---|
| 5 | Read, then conversion to unsigned thirty-two bits. |
| 1, 0x15 | Assignment from explicitly eight-bit sources. |
| 0x54 | Assignment of twice the captured link. |
| 0x087fbbbc | Read into a retained signed thirty-two-bit value. |
| 0x60 | Assignment of 0x20. |
| 0xa9 | Read into a retained thirty-two-bit value. |
| 0x3a | Assignment from a signed thirty-two-bit int expression: promoted plain-char conversion of the adjusted value, multiplied by eight, plus 0x30. Destination conversion and storage width remain unresolved. |
| 0x67 | Assignment from an eight-bit source, followed by three separate reads. |
| 0x21 | Assignment from the first later 0x67 read. |

No direct identifiable allocation or release establishes ownership. Dependencies may allocate, release, retain, or transfer memory. Global preservation, memory lifetime, exclusivity, and release responsibility are unknown.

No error-reporting or recovery path is visible. Failure may leave earlier effects intact. Atomicity, synchronization, reentrancy, and thread safety are **documented_only**.

## Dependencies

F-f8ec3ada4c86 is the only supplied opaque function identity. No separate identities are available for the indirect destinations; none are invented.

Destination identities, signatures, equivalence relationships, internal effects, ownership obligations, and global-preservation guarantees remain **documented_only**. Primary, wide, and secondary-register results can all affect later behavior.

## Acceptance examples

These are conditional static examples, not executed tests.

### Initial forwarding

For explicit inputs 0x11223344, 0x55667788, and 3, and implicit fourth-input source 1, the initial invocation receives those three words unchanged and fourth word 0x200.

### Unsigned transformations

At an unsigned thirty-two-bit site, shifting 0x12345678 left by eight yields 0x34567800. Masking that original value with 0xffffff and shifting left by six yields 0x0d159e00.

The wide value 0x123456789abcdef0 has high word 0x12345678. Its logical full-width right shift by 36 yields 0x01234567.

### Promoted arithmetic for fixed global 0x3a

If the adjusted value’s plain-char conversion produces 42, promotion preserves 42 and the assignment expression produces int value 384, or 0x180. Arithmetic does not itself truncate this to 0x80. Whether the destination assignment subsequently narrows the value requires its declaration.

If an eight-bit plain-char conversion produces −22, the expression produces int value −128. If the conversion instead produces 234, it produces int value 1920. These alternatives illustrate why plain-char semantics matter before assignment conversion; neither establishes the global’s stored representation.

### Fixed-global ordering and retained values

If the address-5 read converts to unsigned word 0x100, subsequent addressing uses retained base 0x100. The excerpt does not exclude that result or establish a byte read.

If the anchor read completes but the following 0x60 assignment fails, the read has already occurred.

If the retained 0xa9-derived word is 0x11223344, the assignment source for 0x67 is eight-bit 0x44. A later 0x67 read converting to byte 0xaa can supply a byte store of 0xaa while the later retained-word store still supplies 0x11223344.

### Explicit widths and partial effects

The computed sixteen-bit store of 0x3a affects two bytes; a byte-only replacement is not equivalent. Byte order remains target-dependent.

Failure at a later access does not establish rollback of preceding calls or mutations.

## Uncertainties

The following remain **documented_only**:

- Application purpose and recovered object meanings.
- Indirect destination identities, contracts, effects, and ownership.
- Exhaustive invocation and intermediate linked-access traces, and exact repeated-group multiplicity not enumerated here.
- Fixed-global declarations, physical widths, signedness, and assignment conversions.
- Architecture, memory map, endianness, alignment, and plain-char conversion rules.
- Signed overflow and shift semantics, including variable counts of 32 or greater.
- Aliasing, concurrency, memory lifetime, and address validity.
- Fidelity of the supplied representation to execution.
- Whether terminal dispatch returns.

The 0x3a expression’s int-valued arithmetic is established; uncertainty concerns the preceding plain-char conversion and subsequent destination assignment, not an assumed eight-bit arithmetic result.

## Evidence

This contract uses static relationships in the supplied representation. Prior prose, comments, warnings, and reviewer assertions are not independent behavioral evidence.

Explicitly sized computed accesses support their stated widths. Missing global declarations prevent equivalent physical-width claims for fixed globals.

The 0x3a expression establishes a plain-char conversion followed by integer promotion, multiplication, and addition using signed thirty-two-bit int operands. It contains no conversion reducing the complete arithmetic result to character width before assignment.

Established ordering includes the address-5 read before the address-1 assignment, anchor capture before the 0x60 assignment, the 0xa9 read before the following computed word read and 0x3a assignment, and three subsequent separate 0x67 reads.

No implementation access, dependency inspection, runtime execution, or tests have been performed. No snapshot hash or independently verified provenance is asserted.
