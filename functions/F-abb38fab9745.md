<!-- Trusted provenance: F-abb38fab9745; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-abb38fab9745

## Purpose

F-abb38fab9745 performs an ordered sequence of indirect invocations, derives values from incoming machine state and dependency results, and then mutates memory through computed addresses and low-address globals. Its final represented action is an unresolved indirect invocation supplied with four arguments.

No application-level purpose is established. Address-like values, self-valued stores, and constants resembling character codes do not establish object initialization, text generation, collection management, or a protocol.

This contract separates:

- **Established static evidence:** represented invocations, value transformations, explicit access widths, and ordering.
- **Inferred intent:** possible interpretations that impose no acceptance requirements.
- **documented_only:** unresolved behavior for which the supplied representation does not justify a concrete requirement.

No runtime tests have been performed.

## Interface

### Inputs

The represented interface declares no explicit parameters, but the body consumes machine state that it does not initialize. Implicit inputs include:

- Incoming return-link state used to derive the first invocation target.
- An incoming unsigned 32-bit value forwarded after a logical right shift by six.
- Another incoming register value used in repeated left shifts by 22.
- Secondary result-register values associated with selected invocations.
- Memory contents obtained through globals, a fixed cell, and computed addresses.

The complete calling convention, additional register inputs, and entry-state obligations are **documented_only**. A parameterless declaration does not establish absence of caller-supplied state.

### Outputs

No scalar return value is established. Observable outputs comprise dependency invocations, supplied arguments, memory accesses, and mutations.

A return is represented after the final invocation. Whether that target returns, and therefore whether F-abb38fab9745 returns normally, is **documented_only**.

### Widths and access interpretation

| Represented operation | Established width or value property |
|---|---|
| Explicit byte access | 8 bits |
| Explicit halfword store | 16 bits |
| Explicit word access | 32 bits |
| Paired result | 64 bits, with low and high 32-bit components |
| Conversion of the global at address five | Unsigned 32-bit result |
| Capture from the global at address 169 | 32-bit captured value |
| Assignment to the global at address 84 | Supplies a doubled, signed-shift-derived value |
| Assignment to the global at address 96 | Supplies numeric value 32 |

Explicit unsigned byte loads produce values from 0 through 255. Explicit byte and halfword stores retain the low eight and low 16 bits, respectively. Character-valued intermediate conversions require separate consideration of character signedness.

**A capture width or assignment expression does not establish the physical access width of an undeclared global.** In particular:

- The address-five conversion does not prove a byte read.
- The address-169 capture does not prove a physical 32-bit read.
- The assignments at addresses 84 and 96 do not prove physical word stores.
- The assignment at address 58 does not prove a final byte conversion.
- The fixed-cell capture supplies a signed 32-bit working value, without independently proving the cell’s physical read width.

Paired-result extraction describes logical components, not an in-memory byte order. Offsets do not establish object boundaries or field meanings.

### Preconditions

Reaching the final invocation requires every preceding dependency to return, each indirect target to be executable, and every reached memory access to succeed. This includes unusually low absolute addresses and any applicable alignment or device-memory restrictions.

No local validation, allocation, null checking, retry, or recovery is represented.

## Behavior

### Invocation phase

The visible body contains a long straight-line sequence of indirect invocations. No explicit loop or branch selects alternative local paths.

The first target is derived by adding 4094 to incoming return-link state. Subsequent targets generally use the same displacement from embedded continuation-like anchors. This does not establish a function-pointer table or identify the target implementations.

The first invocation has no explicitly supplied arguments and produces a signed 32-bit working result. The following invocation receives that result shifted left by eight and the incoming unsigned value shifted logically right by six.

Later invocations consume:

- Low and high components of paired results.
- Shifted or masked single-word results.
- Captured values retained across intervening invocations.
- Explicit zeros.
- Secondary result-register contents.
- Repeated arguments carrying the same captured value.

Some paired results are shifted by more than 32 bits before conversion to a 32-bit value. Some results are unused; some invocations have no explicitly displayed arguments. Those invocations remain part of the dependency trace. Neither unused results nor apparent zero inputs establish absence of side effects.

Captured working values remain distinct from later memory reads. Their retention does not imply preservation of global memory by dependencies.

### Arithmetic boundaries

Unsigned 32-bit operations use their represented width. Left shifts discard bits beyond that width; subsequent right shifts cannot restore them. For an unsigned 32-bit operand, shifting left by eight and then logically right by eight retains only the original low 24 bits.

Logical shifts of a 64-bit paired result by 34, 36, and 44 leave at most 30, 28, and 20 meaningful bits, respectively.

Signed 32-bit shifts, multiplication, addition, and subtraction also occur. Negative operands and signed overflow prevent unconditional replacement with unbounded arithmetic or assumed modular arithmetic. Their relationship to executable machine behavior remains **documented_only** where consequential.

A late signed right shift takes its count from the low eight bits of a computed base. No reduction of that count to five bits is established. Counts outside 0–31, and right shifts of negative signed values, remain unresolved.

### Opening memory region

The following descriptive labels identify captured quantities, not source identifiers or object types:

- **Shifted base:** a paired-result component shifted left by 25.
- **Scaled base:** a separate signed dependency result multiplied by 33,554,432.
- **Small index:** a dependency result shifted left by eight, masked to 15 bits, then logically shifted right by six.
- **Doubled index:** twice the small index.
- **Final pair:** the last paired result preceding the explicit mutation region.

Conditional on defined interpretation of the preceding signed shift, the small index is a multiple of four from 0 through 508. The doubled index is consequently a multiple of eight from 0 through 1016.

The opening region first publishes the shifted base as a word at offset 20 from the final pair’s high component. A byte at shifted-base offset nine receives the low byte of that high component. A word at offset 84 from the final pair’s low component multiplied by 256 receives the scaled base. The earlier offset-nine byte is then overwritten with the shifted base’s low byte.

Next, scaled-base offset 20 is cleared as a word before an unsigned byte is loaded at scaled-base offset five. Doubled-index offset 20 is cleared before that captured byte is stored, zero-extended, as a word at scaled-base offset 52.

The subsequent word read at scaled-base offset 20 occurs after those accesses. Doubled-index offset 20 is cleared again, followed by two consecutive byte stores at doubled-index offset 21 using the captured word’s low byte.

These are ordering requirements, not merely final-state requirements. An intervening computed store can overlap a cleared word, so the later read cannot generally be replaced with zero.

### Global-derived and address-linked region

The next global-derived base is the unsigned 32-bit conversion of the named global associated with absolute address five. Its underlying storage width and signedness are absent. The base is not established to lie in 0–255.

That conversion precedes both a global assignment at absolute address one, whose supplied operand is explicitly narrowed to eight bits, and a byte store at global-derived-base offset 21.

A byte at scaled-base offset 17 receives a captured shifted result and is subsequently cleared. Between those writes, the captured result is stored as a word through another computed offset-84 address.

The word at global-derived-base offset 84 is captured before being replaced. Call the captured signed 32-bit value the **root value**. Its later uses depend on that capture, not on a reload of the replaced location.

The ensuing address-linked accesses include:

- Word loads at offset 116, including separate references whose equality must not be assumed if memory can change.
- Repeated self-valued word stores at root-value offset 36.
- Repeated byte stores at computed offset-nine destinations.
- Computed word stores at offsets 20, 52, 68, and 84.
- Byte stores at offsets 13, 17, and 21.
- Scaling of captured values by two, four, and eight.
- Unsigned byte loads at computed offset-five locations.
- A word load at offset 100 whose result becomes another destination base.

**Offset 100 is a load offset in this region, not an established store offset.** Writes through the value obtained from that load occur at other offsets, including 13 and 20.

The named global at absolute address 84 is assigned a value obtained by shifting the root value left by one. The assignment establishes that supplied expression, subject to signed-shift constraints; it does not establish a physical 32-bit store or the destination’s conversion rules.

A separate assignment at absolute address 21 supplies an explicitly eight-bit-narrowed value. Its destination declaration is likewise absent.

No ownership meaning follows from storing a value that also serves as an address.

### Constant stores and repeated publication

A later word obtained through an unsigned-byte-derived address chain supplies another scaling seed. Call this the **constant seed**. Twice this seed is the **linked base**, and four times this seed supplies the destinations for several constant stores.

Numeric value 58 is written by an explicit byte store at four times the constant seed, an explicit halfword store at eight times that seed, and an explicit word store at offset 32 from four times that seed.

Separately, subtracting 150 from four times the root value produces the **adjusted seed**. Four times the adjusted seed is the **publication base**. These calculations retain their represented signed-arithmetic constraints.

At publication-base offset 32, the ordered word values are:

1. Numeric value 32.
2. Numeric value 47.
3. A zero-extended byte freshly loaded from publication-base offset four.
4. Numeric value 32 again.

**After these accesses, the fixed cell is read and its value captured before the assignment of 32 to the named global at absolute address 96.** The captured value is the **fixed-cell base**. The address-96 assignment supplies numeric value 32; neither its physical write width nor its destination conversion is established.

The expanded publication region then uses ordered groups of four explicit writes:

- A word publishes four times the constant seed at a scaled destination’s offset 84.
- A byte at fixed-cell-base offset 25 receives the publication base’s low byte.
- A byte at publication-base offset 17 receives the fixed-cell base’s low byte.
- A word at fixed-cell-base offset 52 receives the corresponding eightfold-scaled value.

The initial group uses eight times the root value for its first destination base and last supplied value. Subsequent groups use eight times the adjusted seed instead.

These groups are explicitly expanded repetitions, not an established runtime loop. Repeated writes cannot be collapsed merely because captured operands recur. Their numerical enumeration is **documented_only** in this contract.

### Late global capture and address-58 arithmetic

After the expanded region, the named global at absolute address 169 supplies a captured 32-bit value. This establishes the working value’s width, not the global’s physical read width.

A separate explicit word load at offset 116 from four times the constant seed follows. Before capturing linked-base offset 20 and publication-base offset four, the function assigns a computed expression to the named global at absolute address 58.

The address-58 expression:

- Narrows the adjusted seed to an eight-bit character-valued operand.
- Uses the promoted character value in multiplication by eight.
- Adds numeric value 48.

There is **no represented final byte narrowing of the complete expression**. Character signedness affects interpretation of the narrowed operand, while the missing destination declaration leaves the final assignment conversion and physical write width unresolved.

Consequently, this assignment must not be described as unconditionally storing the low byte of the final arithmetic result.

### Fresh reads of the address-103 global

Before the address-103 assignment, computed byte stores include numeric value 108 at publication-base offset eight. Other byte stores use captured low-byte values, and a self-valued word store targets linked-base offset 84.

The assignment to the named global at absolute address 103 supplies the low eight bits of the captured address-169 value. Destination conversion and physical write width remain unresolved.

There are then **three distinct represented reads** of the address-103 global:

| Consumer | Required placement of the fresh read |
|---|---|
| Assignment at absolute address 33 | After a word load at linked-base offset 68, with no intervening direct write after the address-103 assignment |
| First later byte store at publication-base offset nine | After intervening computed writes and a word load at publication-base offset 64 |
| Second later byte store at publication-base offset nine | After a byte store at linked-base offset nine, a word store at publication-base offset 68, and a word load at publication-base offset 84 |

The writes before the second read include a byte at publication-base offset 16, two word writes at fixed-cell-base offset 84, a byte at linked-base offset one, and word writes at fixed-cell-base offsets 116 and 68 and publication-base offset 16.

Thus publication-base offset 16 receives a byte and later a word. The computed writes may also overlap absolute address 103. The second and third reads may therefore differ from the originally assigned value and from each other.

These references establish fresh represented reads, not physical read widths for the undeclared global. The two offset-nine byte destinations explicitly retain only the consumed values’ low eight bits.

### Remaining mutations and final invocation

After the second later offset-nine publication, the newly loaded publication-base offset-84 word becomes another base. Its offset 13 receives a captured byte. The earlier captured linked-base offset-20 word is restored to linked-base offset 84.

A fresh word load at publication-base offset 20 supplies a later byte store through the newly loaded base. It is not the final invocation’s third argument.

Further accesses include:

- Byte writes at linked-base offsets nine and 17 and publication-base offset nine.
- A word store at publication-base offset 68.
- A word load at linked-base offset four, producing the **late base**.
- An explicit halfword store of 101 at twice the late base.
- Word loads at late-base offsets 100 and 116.
- An explicit word store of 100 through the previously loaded base at offset 84.
- A word load at linked-base offset 100.
- A word store at offset 84 through that last loaded value.
- A final word store at twice the captured late-base offset-100 value.

The final indirect invocation receives:

| Position | Supplied value |
|---|---|
| First | Numeric value 114 |
| Second | Captured word from late-base offset 100 |
| Third | Earlier captured word from linked-base offset 20 |
| Fourth | Captured word from late-base offset 116 |

No result from that invocation is explicitly consumed.

## Side effects

Direct effects include computed and low-address memory accesses, repeated stores, and potentially overlapping byte, halfword, word, and undeclared-global accesses.

Indirect effects are whatever the unresolved targets perform. No dependency is established to preserve globals, avoid allocation, or refrain from releasing memory.

No local allocation, release, locking, transaction, rollback, or error-reporting mechanism is visible. These absences do not constrain dependencies.

The function is not established to be pure, idempotent, reentrant, atomic, or thread-safe. Address publication does not prove ownership transfer, retention, or lifetime extension.

If an access faults or an invocation does not return, preceding effects have no represented local rollback. External fault handling is **documented_only**.

## Dependencies

F-abb38fab9745 is the only supplied opaque function identity. No separate opaque IDs are available for the indirect targets, so none are invented.

The dependency surface comprises the entry-state-derived initial target, subsequent anchor-derived targets, secondary result-register channels, and the final unresolved target.

For each target, complete arguments, calling convention, result semantics, memory effects, ownership obligations, errors, and return guarantees are **documented_only**. Displayed argument lists do not prove that other machine-state inputs are irrelevant.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

### Global conversion versus physical access width

If the address-five global supplies signed value −1, conversion to unsigned 32 bits produces 0xFFFFFFFF. If it instead supplies unsigned byte value 255, conversion produces 255.

Unconditionally limiting the derived base to 0–255 is unsupported. Likewise, a 32-bit capture from address 169 does not justify specifying a four-byte physical read.

### Address-58 expression is not finally narrowed

If the adjusted seed narrows to character value 40, promotion, multiplication by eight, and addition of 48 produce numeric expression value 368.

A destination capable of representing 368 without conversion loss could receive 368. A byte destination could convert it differently. The missing declaration prevents selecting either destination behavior.

A contract requiring an unconditional final low-byte result is rejected.

### Fixed-cell read precedes address-96 assignment

If the fixed cell overlaps storage affected by the address-96 assignment, the publication region uses the value captured **before** that assignment.

Reading the cell afterward can change the captured base and violates the represented order. Describing the address-96 assignment as necessarily clearing or replacing four bytes is also unsupported.

### Offset-100 load feeds later stores

If a reached offset-100 load in the address-linked region yields a particular base, subsequent offset-13 and offset-20 stores use that captured base. No write to offset 100 itself follows merely from those operations.

### Fresh address-103 values

Assume the address-103 global is an unsigned byte, its initial assignment receives 0xA7, and no external mutation occurs. The first reload supplies 0xA7 to the address-33 assignment.

If an intervening overlapping computed write changes that byte to 0x52 before the second read, the first later offset-nine byte store receives 0x52. If another intervening write changes it to 0x31 before the third read, the next receives 0x31. Reusing 0xA7 for every consumer is incorrect under these conditions.

### Arithmetic, access trace, and interruption

For defined represented arithmetic, a small-index result of 509 is impossible: the range ends at 508 and includes only multiples of four.

An observer distinguishing stores sees 32, then 47, then the freshly byte-derived word, then 32 at publication-base offset 32.

If execution reaches the final invocation, its first argument is 114 and its third is the retained linked-base offset-20 capture. If an earlier dependency does not return, later operations are not guaranteed; no retry is established.

## Uncertainties

The following remain **documented_only**:

- Full calling convention and entry-state requirements.
- Application purpose and object-layout meaning.
- Target identities and dependency contracts.
- Undeclared-global storage widths, signedness, destination conversions, and physical access widths.
- Character signedness in the address-58 expression.
- Endianness, alignment, volatility, concurrency, and device-memory behavior.
- Signed overflow and exceptional shift-count behavior.
- Validity of computed and low absolute addresses.
- Numerical enumeration of expanded publication groups.
- Ownership and lifetime obligations.
- Fidelity of unusual represented calculations to executable machine behavior.
- Final-target return behavior and external fault handling.

No inferred application intent is an acceptance requirement.

## Evidence

This contract uses static inspection of the supplied function representation: explicit access types, conversion positions, capture widths, invocation order, repeated writes, arithmetic expressions, and fresh global references separated by computed mutations.

The evidence distinguishes explicit pointer-based accesses from undeclared-global expressions. It establishes an offset-100 load in the address-linked region, the fixed-cell capture before the address-96 assignment, and operand narrowing before—not after—the address-58 multiplication and addition.

Comments, prior prose, and reviewer assertions are not independent proof. No dependency body or external implementation was accessed. No runtime tests were performed.
