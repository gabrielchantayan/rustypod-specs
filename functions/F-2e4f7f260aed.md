<!-- Trusted provenance: F-2e4f7f260aed; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2e4f7f260aed

## Purpose

F-2e4f7f260aed performs an ordered sequence of indirect invocations, transforms values obtained from result and implicit register channels, propagates those values through mixed-width memory accesses, and reaches an unresolved terminal indirect transfer.

No application-level purpose is established. Pointer-like arithmetic and character-like constants do not establish parsing, rendering, initialization, allocation, or collection semantics.

This contract distinguishes:

- **Established static evidence:** represented accesses, value dependencies, conversions, and ordering supported by the supplied source representation.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior requiring declarations, dependency contracts, machine semantics, or environmental information not supplied here.

Every described event is conditional on execution reaching it. Earlier dependencies, unsupported accesses, or arithmetic conditions may prevent subsequent effects. No runtime tests have been performed.

## Interface

### Entry and completion

The represented interface has no explicit parameters and no explicit return value or status. It nevertheless consumes implicit state:

- An incoming return-link value used to derive the first indirect target.
- An incoming 32-bit register value used in shifted arguments.
- Secondary register-channel values associated with preceding invocations.
- Existing global storage and dynamically addressed memory.
- Environmental calling-convention and execution semantics.

Observable outputs include dependency invocations, direct memory accesses, global assignments, and four arguments supplied to the terminal target.

A return is represented after that terminal invocation. Whether the transfer is an ordinary call, whether its target returns, and whether control reaches that return remain documented_only.

### Widths and layouts

Explicit dynamic accesses establish the following represented widths:

| Kind | Width | Established value behavior |
|---|---:|---|
| Byte | 8 bits | Stores retain the low eight bits; explicit unsigned loads yield 0–255. |
| Halfword | 16 bits | Two-byte access, not interchangeable with a byte store. |
| Word | 32 bits | Used for data, retained values, and address-like quantities. |
| Combined result | 64 bits | Low and high words and selected upper fields are consumed separately. |

Named-global declarations are absent. A conversion to eight or 32 bits establishes the converted value, not the global’s storage access width. Global labels and narrow supplied values do not establish storage size, signedness, or disjointness.

Offsets through 0x74 occur in dynamic accesses. These offsets do not establish a single structure, allocation extent, alignment guarantee, or ownership boundary.

Most address calculations use represented 32-bit quantities. Wrapping results below are conditional on truncating 32-bit bit-vector semantics. They do not assert that represented signed overflow or invalid signed shifts have defined language-level behavior.

### Preconditions and errors

Non-faulting execution requires each reached indirect target, access, and arithmetic operation to be supported. Implicit register channels must have meaningful values under the actual calling convention.

The function does not establish target validation, null checks, bounds checks, dependency-success checks, retries, rollback, or an error-status return. Completed effects may remain after interruption. No success result is available to distinguish normal completion from partial execution.

## Behavior

### Indirect invocation phase

The opening phase is a long, fixed-order sequence of indirect invocations. Targets derive from the incoming return link or embedded address-like values, commonly with an added displacement of 0xffe.

Represented argument counts vary. Some invocations supply no explicit arguments; others consume transformed results, retained values, explicit zeros, or secondary register-channel values. Some results are consumed as 32-bit values, others as 64-bit containers.

An invocation with no explicit arguments may still consume implicit state. An invocation whose result is unused remains potentially observable: its memory, global, device, register, ownership, and control-flow effects are unknown.

No visible result-dependent branch, retry, or recovery path selects among these invocations.

Established transformations include:

- Left shifts of low words, commonly by eight bits.
- Separate forwarding of a combined result’s high word.
- Masking low fields before subsequent shifts.
- Retention across intervening invocations.
- Unsigned extraction from a complete 64-bit container by shifts of 34, 36, or 44 bits.

A 44-bit extraction selects the container’s upper 20 bits, not a low-word field. Under truncating 32-bit semantics, an eight-bit left shift discards the original upper eight bits and introduces eight low zeros. Successive left shifts whose cumulative displacement reaches 32 discard all original bits under that model; represented signed expressions retain the arithmetic qualifications above.

Retention of specific values does not establish preservation of arbitrary globals, registers, or memory by dependencies.

### Values used by direct mutations

The following descriptive roles identify dependencies without assigning object types:

| Role | Origin |
|---|---|
| **Shifted base** | An earlier low-word result shifted left by 25 bits. |
| **Scaled base** | A separate result multiplied by 0x02000000. |
| **Scaled companion** | That same separate result shifted left by 26 bits. |
| **Compact base** | Twice the unsigned value obtained by shifting another result left eight bits, masking to 15 bits, then shifting right six bits. |
| **Forwarded value** | A separately retained result shifted left eight bits. |
| **Final pair** | Low and high words of the last combined result before direct mutation. |

Under truncating 32-bit semantics, the scaled companion equals twice the scaled base, and the compact base ranges from zero through 1016 in increments of eight. Neither relationship establishes memory accessibility.

### Initial mutations and reload

A word at final-pair-high offset 0x14 receives the shifted base. A byte at shifted-base offset 0x09 receives the final high word’s low byte. A word addressed by 256 times the final low word plus 0x54 receives the scaled base. The shifted-base offset-0x09 byte is then overwritten with the shifted base’s low byte.

Scaled-base offset 0x14 is cleared as a word before an unsigned byte load at scaled-base offset 0x05. A compact-base offset-0x14 word clear precedes storing that zero-extended byte as a word at scaled-base offset 0x34.

Only afterward is scaled-base offset 0x14 reloaded as a word. This reload cannot be replaced with a presumed zero: intervening destinations are not proven disjoint. Another compact-base offset-0x14 clear follows, then two separate byte stores at compact-base offset 0x15, each carrying the reload’s low byte.

### Global-derived addressing and propagation

The global associated with address 0x05 is read and converted to unsigned 32 bits. Its converted value becomes the **global-derived base**. This is not established as an unsigned byte load; the source object’s width and signedness are unknown.

The global associated with address 0x01 next receives the compact base converted to eight bits. Its destination width remains unknown.

Subsequent effects include a byte store of half the compact base at global-derived-base offset 0x15, a forwarded-value byte store at scaled-base offset 0x11, and a forwarded-value word store at offset 0x54 through the earlier reload. A clearing byte store at scaled-base offset 0x11 follows that word store.

The word at global-derived-base offset 0x54 is read before replacement by the earlier scaled-base reload. Its original value is the **anchor word**.

Half the compact base is stored as a word at compact-base offset 0x34. A word loaded at scaled-base offset 0x74 supplies another base. Effects through that base include an offset-0x54 scaled-companion store, later replacement there by the forwarded value, and two intervened byte stores of the anchor’s low byte at offset 0x09.

Separate reads at compact-base offset 0x74 supply an offset-0x54 destination and its stored word. Their within-expression evaluation order is not independently established. Two anchor-valued word stores at anchor offset 0x24 are separated by other memory effects.

**The global-0x54 interleaving is specifically established:** compact-base offset 0x14 first receives the scaled companion as a word; the global associated with address 0x54 then receives the represented expression twice the anchor; only afterward do two separate anchor-valued word stores occur at compact-base offset 0x14.

Thus, the global assignment lies after the scaled-companion store and before **both** anchor stores. It must not be grouped after them. Its unknown storage width and possible overlap make that position potentially observable.

Two later byte stores at compact-base offset 0x15 carry the low byte of four times the anchor. The global associated with address 0x15 then receives the compact base converted to eight bits.

### Scaled propagation and literals

Further propagation uses four and eight times the anchor, loads from compact-base offset 0x74, explicit unsigned byte loads at offset 0x05, and word loads at offsets 0x04, 0x64, and 0x74. Values loaded through those paths supply further destinations and stored values.

Repeated reads remain distinct. Writes between two reads may affect the later read through overlap or environmental effects. Identical offsets do not justify substituting retained contents.

One later unsigned byte load supplies the base for an offset-0x74 word load. That loaded word is the **chain word**. Twice and four times the chain word remain relevant independently.

Three literal stores have explicitly different widths:

| Destination | Value | Width |
|---|---:|---:|
| Four times the chain word | 0x3a | 8 bits |
| Eight times the chain word | 0x3a | 16 bits |
| Four times the chain word, offset 0x20 | 0x3a | 32 bits |

The **adjusted anchor** is four times the anchor minus 0x96. The **derived base** is four times that adjusted anchor. Arithmetic remains subject to the stated width and signedness qualifications.

Derived-base offset 0x20 receives four ordered word stores: 0x20, 0x2f, a zero-extended byte loaded from derived-base offset 0x04, and 0x20 again. The byte load occurs after the 0x2f store and before the final store.

A fixed global is then read into a retained 32-bit base, called the **retained global base**. This read precedes assigning 0x20 to the global associated with address 0x60. The source and destination storage widths are not established.

Later repetition uses the earlier retained base, not a reload following the 0x60 assignment.

### Repeated writes

A finite, explicitly repeated phase performs groups with four ordered memory effects:

1. A word store at a scaled-anchor destination’s offset 0x54, carrying four times the chain word.
2. A byte store at retained-global-base offset 0x19, carrying the derived base’s low byte.
3. A byte store at derived-base offset 0x11, carrying the retained global base’s low byte.
4. A word store at retained-global-base offset 0x34, carrying the scaled anchor.

The first group uses eight times the original anchor for its first destination base and final word value. Subsequent groups use eight times the adjusted anchor.

The exact group count is documented_only in this contract. The representation establishes explicit finite repetition, not a runtime counter, termination predicate, convergence rule, or “until stable” behavior.

Repeated identical stores remain separate represented events. A final-memory-only account is insufficient when intermediate writes are observable.

### Final interleaving and retained arguments

The final phase begins in this order:

- Read the global associated with address 0xa9 into a retained 32-bit value.
- Load a word at offset 0x74 from four times the chain word.
- Assign a character-derived arithmetic expression to the global associated with address 0x3a.
- Load a word at offset 0x14 from twice the chain word.
- Load a word at derived-base offset 0x04.

The 0x3a expression converts the adjusted anchor to character width, multiplies by eight, and adds 0x30. Character signedness, integer promotions, and destination conversion remain relevant. Its low-eight-bit result under ordinary integer conversions is the low eight bits of eight times the adjusted anchor plus 0x30. This does not establish a byte-wide global write.

Both following dynamic loads occur after that assignment and must respect applicable overlap. The doubled-chain offset-0x14 word is saved for later restoration and for the third terminal argument.

Subsequent byte stores propagate the derived base’s low byte to doubled-chain offset 0x0d, place 0x6c at derived-base offset 0x08, and place the retained global base’s low byte at derived-base offsets 0x0d and 0x09. A word store places the doubled chain value at its own offset 0x54.

The global associated with address 0x67 receives the saved 0xa9-derived value converted to eight bits. Three later reads of 0x67 are distinct:

- The first follows a doubled-chain offset-0x44 word load and supplies the assignment to global 0x21.
- The second follows additional writes, a derived-base offset-0x40 word load, and propagation, supplying a byte store at derived-base offset 0x09.
- The third follows a doubled-chain offset-0x09 byte store, a derived-base offset-0x44 word store, and a derived-base offset-0x54 word load, supplying another byte store at derived-base offset 0x09.

The first consumer is a global assignment of unknown width. The other two consumers explicitly narrow their respective read values to eight bits.

Additional final effects include:

- A byte store at derived-base offset 0x10 followed later by a word store there.
- A byte store at doubled-chain offset 0x01 derived from a signed right shift of its loaded offset-0x44 word.
- Two word stores at retained-global-base offset 0x54: first that loaded word, then the derived base.
- Propagation of the saved derived-base offset-0x04 word to retained-global-base offset 0x74.
- Restoration of the saved doubled-chain offset-0x14 word to doubled-chain offset 0x54.
- Further byte propagation through offsets 0x09 and 0x11.
- A 16-bit store of 0x65 at twice a newly loaded word.
- A 32-bit store of decimal 100 at a dynamically addressed offset 0x54.
- Final word propagation using offset-0x64 loads and a doubled destination.

The variable right-shift count is the derived base’s low eight bits. No range check is represented. Counts outside the 32-bit operand range remain documented_only rather than being silently reduced modulo 32.

The terminal invocation receives retained values:

| Position | Value |
|---|---|
| First | 0x72 |
| Second | A word loaded through offset 0x64 near the end |
| Third | The saved doubled-chain offset-0x14 word |
| Fourth | A word loaded through offset 0x74 near the end |

Intervening writes do not imply reloading these arguments.

## Side effects

Dynamic byte, halfword, and word accesses have the explicit widths described above. Named-global effects have narrower evidentiary guarantees:

| Global association | Established value-level effect | Storage limitation |
|---|---|---|
| 0x05 | Read followed by unsigned 32-bit conversion | Source width and signedness unknown |
| 0x01, 0x15 | Assignment supplied with an eight-bit-converted compact base | Destination widths unknown |
| 0x54 | Assignment supplied with twice the anchor, between the scaled-companion store and both anchor stores at compact-base offset 0x14 | Destination width unknown |
| Retained-base global | Read consumed as a retained 32-bit base | Source width and conversion details unknown |
| 0x60 | Assignment of 0x20 after the retained-base read | Destination width unknown |
| 0xa9 | Read consumed as a retained 32-bit value | Source width and signedness unknown |
| 0x3a | Assignment supplied with character-derived arithmetic | Destination width and conversion unknown |
| 0x67 | Assignment supplied with an eight-bit value, followed by three distinct reads | Read/write widths unknown |
| 0x21 | Assignment from the first later 0x67 read | Destination width and conversion unknown |

Different global associations do not establish disjoint storage. This contract does not specify the byte footprints of their assignments.

Represented ordering must be respected unless independent aliasing and memory-model evidence permits an equivalent transformation. This does not claim that every reordering is distinguishable for proven-disjoint, side-effect-free ordinary memory.

No ownership transfer, allocation, release, locking, or device protocol is established. Dependencies may perform such operations; their behavior is unknown. Atomicity, concurrency safety, reentrancy, idempotence, and rollback are not established.

## Dependencies

F-2e4f7f260aed is the only supplied opaque function identity. No distinct opaque IDs or contracts are supplied for the indirect targets. Those dependencies remain unidentified rather than receiving invented identities.

Their complete signatures, implicit inputs, result-channel conventions, global preservation, memory effects, ownership behavior, failure signaling, and return behavior are documented_only.

The supplied identity mapping does not establish recursion.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Global-0x54 ordering

If observation of the global-0x54 assignment can inspect compact-base offset 0x14, and no intervening overlap has changed that word, it observes the scaled companion—not an already stored anchor.

If that global assignment itself overlaps the compact-base word, its effect occurs before both subsequent anchor-valued word stores. Final anchor contents alone do not prove compliance; the intervening event order matters.

### Conversion does not establish storage width

If the 0x05 source is an unsigned eight-bit object containing 0xff, its converted base is 0x000000ff. If it is instead a signed narrow object whose read value is −1, unsigned 32-bit conversion produces 0xffffffff under ordinary unsigned-conversion semantics.

Neither declaration is established. Restricting that base unconditionally to 0–255 is unsupported.

If the compact base is 0x100, the eight-bit value supplied to global 0x01 is zero. That does not establish a one-byte write footprint.

### Arithmetic widths

Under truncating 32-bit semantics, shifting 0x12345678 left eight bits produces 0x34567800.

For a 64-bit combined result whose high word is 0xabcdef01, unsigned right shift of the complete container by 44 produces 0x000abcde, independently of its low word.

### Reloads and retained values

If supported overlap changes scaled-base offset 0x14 before its reload, that reload consumes the changed contents rather than presumed zero.

If the 0x60 assignment changes the retained-base global through supported overlap, repeated groups still use the value retained before that assignment.

### Final-phase ordering

If the global-0x3a assignment affects storage read at doubled-chain offset 0x14, the saved word reflects the later read. The same ordering requirement applies independently to the following derived-base offset-0x04 load.

### Independent global reads

If the three later 0x67 reads yield 0x111, 0x222, and 0x333, global 0x21 receives the first value subject to its unknown conversion. The later explicit byte stores carry 0x22 and 0x33.

Reusing the original assigned value or the first read for all consumers does not satisfy this scenario.

### Interruption and repetition

With device-backed destinations, repeated identical stores remain separate events.

If an early dependency does not return, later direct mutations need not occur. Unsupported reached accesses have no promised graceful status or rollback.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid entry conditions.
- Indirect dependency identities and complete calling conventions.
- Whether combined results represent true 64-bit returns or paired register outputs.
- Global declarations, storage widths, signedness, and assignment conversions.
- Overflow, signed-shift, character-conversion, and excessive-shift semantics.
- Endianness, alignment, allocation extents, and alias relationships.
- Ordinary-memory versus device-backed access behavior.
- Exact repeated-group count in this contract.
- Terminal transfer classification and return behavior.
- Fault, concurrency, and timing behavior.

**Inferred intent:** pointer-like propagation and character-like literals suggest possible interpretations, but establish neither ownership nor an application-level requirement.

## Evidence

The supplied static representation supports the invocation patterns, explicit dynamic widths, retained values, arithmetic dependencies, and inter-statement ordering described here.

In particular, it places the global-0x54 assignment after the scaled-companion word store at compact-base offset 0x14 and before both anchor-valued stores there. Unknown global storage width does not weaken that ordering evidence; it prevents assuming that the intervening assignment cannot overlap other accesses.

It also establishes the retained-global read before the 0x60 assignment, the 0x3a assignment between final-phase loads, and three distinct later 0x67 reads with different consumers and intervening effects.

Global-width limitations follow from absent declarations, not from an assumption that globals are byte-sized. Comments, prior prose, and reviewer feedback are not independent proof.

No runtime execution or tests were performed. All acceptance examples are conditional static expectations.
