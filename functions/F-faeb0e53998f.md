<!-- Trusted provenance: F-faeb0e53998f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-faeb0e53998f

## Purpose

F-faeb0e53998f performs an ordered indirect-call phase, derives address values from dependency results, modifies memory through mixed-width computed accesses and unresolved-width global accesses, and invokes a final unresolved target.

No domain-level purpose is established. Initialization, formatting, and relationship maintenance are possible interpretations only; they impose no acceptance requirements.

This contract distinguishes:

- **Established static evidence:** explicit operations, expression conversions, access types, and ordering visible in the supplied representation.
- **Inferred intent:** possible interpretations without contractual force.
- **documented_only:** behavior not resolved by the available evidence.

All continuation requirements are conditional on earlier calls returning and earlier accesses completing. No runtime tests have been performed.

## Interface

### Positional inputs and output

The represented interface has four positional inputs and no explicit return value.

| Input | Represented width | Established use |
|---|---:|---|
| First | 32 bits | Passed unchanged and shifted left by six to F-dep-001 |
| Second | 32 bits | Passed unchanged to F-dep-001 |
| Third | 32 bits | No explicit use |
| Fourth | 32 bits | Shifted left by eight for an early indirect call |

The first and fourth inputs have signed-looking representations. The function supplies no range validation or portable signed-overflow rule.

There is no explicit success indicator, error result, output-buffer parameter, or returned ownership-bearing handle. The third input’s lack of explicit use does not establish that unresolved dependencies ignore associated ambient machine state.

### Ambient inputs and preconditions

Execution depends on incoming control-link state, an additional incoming register value, dependency results, secondary register results, global storage, and computed-address memory.

Continuation requires executable indirect targets and accessible storage for each reached access. Alignment, address validity, calling-convention requirements, and dependency-specific preconditions are **documented_only**. No visible validation enforces them.

### Widths and global-storage qualification

Explicitly typed computed byte, halfword, and word accesses establish represented widths of 8, 16, and 32 bits respectively. Offsets are byte offsets. Some dependency results are represented as 64 bits and split into low and high 32-bit words.

**Global access widths are not established by this excerpt.** No supplied declaration establishes the storage types of the globals associated with addresses 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, or 0xA9, or of the global supplying the saved publication base.

The following are separate facts:

- Converting a global’s value to unsigned 32 bits establishes the converted value’s width, not the global read’s width.
- Saving a global’s value in a 32-bit quantity establishes the saved representation, not a 32-bit storage read.
- Explicitly narrowing an assignment’s source to eight bits does not establish an eight-bit global write.
- Assigning an integer constant to a global does not establish the destination’s width.
- A global-to-global assignment does not establish either access width.

Every such global access width is **documented_only**. Any further destination conversion is also unresolved where its declaration is absent.

A value used as an address does not establish an object type, allocation boundary, or ownership relationship. Endianness, atomicity, unaligned-access behavior, and the execution model for overlapping accesses remain unresolved.

## Behavior

### Indirect calls

F-dep-001 is reached through a target calculated from incoming control-link state plus 0xFFE. Its represented arguments are, in order:

1. The first input.
2. The second input.
3. The first input shifted left by six.

Two indirect calls follow; the latter supplies a represented 64-bit result. The next call receives its low word shifted left by eight, its high word unchanged, the fourth input shifted left by eight, and the additional incoming register value shifted left by five.

A long ordered indirect-call phase follows. Established argument relationships include shifted low words, transformed high words, explicit zeros, repeated arguments, secondary-result propagation, and saved-result reuse across intervening calls.

Calls with no represented explicit arguments are not established as having no effective inputs. They may consume ambient registers, memory, or globals. Calls must not be merged, cached, or reordered merely because their represented arguments repeat.

Complete effective signatures and secondary-result conventions remain **documented_only**.

### Arithmetic and address relationships

Explicit unsigned right shifts zero-fill. Masks, truncation points, and operand identity matter: transforming one argument does not make that transformed value the input to another independently derived argument.

Established arithmetic relationships include:

- A 24-bit mask followed by a left shift of six produces at most 30 significant bits.
- A 22-bit mask followed by a left shift of eight produces at most 30 significant bits.
- A 19-bit mask followed by a left shift of two produces at most 21 significant bits.
- Unsigned extraction from a 64-bit result at bit 36 equals its high word shifted right by four.
- Extraction at bit 44 equals its high word shifted right by twelve.

The descriptive quantities below identify value relationships, not object layouts:

| Quantity | Relationship |
|---|---|
| Scaled base | A dependency result multiplied by 2²⁵ |
| Shifted base | A different dependency-derived value shifted left by 25 |
| Small index | A dependency result shifted left by eight, masked to 15 bits, then unsigned-shifted right by six |
| Doubled-index base | Twice the small index |
| Global-derived base | The value read from the 0x05 global, converted to unsigned 32 bits |
| Saved loaded quantity | A word read at global-derived-base offset 0x54 before that location is overwritten |
| Fourfold quantity | Four times the saved loaded quantity |
| Adjusted quantity | The fourfold quantity minus decimal 150 |
| Adjusted fourfold base | Four times the adjusted quantity |
| Adjusted eightfold quantity | Eight times the adjusted quantity |
| Publication source | A later word obtained through an explicitly unsigned-byte-derived base at offset 0x74 |
| Publication value | Four times the publication source |
| Doubled publication base | Twice the publication source |
| Saved global base | A global value saved in a represented 32-bit address quantity immediately before the assignment at 0x60 |

Under 32-bit bitvector arithmetic, the small index is a multiple of four from zero through 508; the doubled-index base is a multiple of eight from zero through 1016. Neither range establishes accessible storage.

No byte-sized range follows for the global-derived base. Its unsigned 32-bit conversion is not an explicit byte dereference.

Conditional arithmetic examples use 32-bit bitvectors, discarding bits above bit 31. This convention does not resolve signed overflow in an executable interpretation.

### Initial mutations

The first explicit computed mutation is a word store at the final call result’s high word plus 0x14, containing the saved shifted-base-derived value.

Two byte stores at shifted-base offset 0x09 surround a word store at the final result’s low word multiplied by 256 plus 0x54. The first byte comes from the high result word; the second comes from the saved shifted-base-derived value.

Scaled-base offset 0x14 is cleared by a word store before an explicit unsigned byte read at scaled-base offset 0x05. The byte is widened for a word store at scaled-base offset 0x34.

Doubled-index offset 0x14 is cleared before that widened store and again after a word read-back from scaled-base offset 0x14. The read-back word’s low byte is then stored twice consecutively at doubled-index offset 0x15. The read-back is not unconditionally zero: intervening computed accesses may overlap the cleared word.

Next, the 0x05 global is read and converted to unsigned 32 bits. This precedes assignment to the 0x01 global, whose source is explicitly narrowed to the doubled-index base’s low eight bits. **Neither global access width is established.**

A computed byte store at global-derived-base offset 0x15 receives the small index’s low byte. Additional computed stores include a byte at scaled-base offset 0x11, a word through the read-back quantity plus 0x54, and clearing the byte at scaled-base offset 0x11.

The word at global-derived-base offset 0x54 is saved before that location is overwritten. The saved value remains available independently of later changes to its source.

### Intervening computed updates

The intervening region uses word loads at offsets including 0x04, 0x54, 0x64, and 0x74, indirect word stores, self-valued word stores at offset 0x24, scaled values, and byte stores at offsets including 0x09, 0x0D, 0x11, and 0x15.

Two separate reads of doubled-index offset 0x74 contribute to one indirect word store: one supplies the destination base, the other the stored value. Their mutual evaluation order is not independently established; replacing them with one cached read is not justified.

Significant ordering around global assignments is:

- Doubled-index offset 0x14 receives a dependency-derived value shifted left by 26.
- The 0x54 global receives an expression containing the saved loaded quantity shifted left by one.
- Doubled-index offset 0x14 subsequently receives the saved loaded quantity twice.
- Two byte stores at doubled-index offset 0x15 receive the fourfold quantity’s low byte.
- The 0x15 global then receives the doubled-index base explicitly narrowed to eight bits.

The global writes’ widths remain **documented_only**, including the write at 0x54 whose source has a represented 32-bit arithmetic form. Their placement among computed accesses remains established.

An explicit unsigned byte read at fourfold-quantity offset 0x05 supplies the base for a word read at offset 0x74. Later byte reads through a separately loaded base repeat this indirection pattern. These computed reads have established byte widths, unlike the global read at 0x05.

“Relationship maintenance” is inferred intent only. No list, tree, allocation, or ownership invariant is established.

### Constants and publication

Decimal 58, or 0x3A, is written through three explicitly typed computed accesses:

- A byte at four times the publication source.
- A halfword at eight times the publication source.
- A word at four times the publication source plus 0x20.

At adjusted-fourfold-base offset 0x20, four ordered word stores contain 0x20, 0x2F, a zero-extended byte read from offset 0x04 of that base, and 0x20. The byte read occurs after the 0x2F store and before the widened store.

The saved global base is obtained next. Its global read width is unresolved. Assignment of 0x20 to the 0x60 global follows, before publication begins; the assignment does not establish a word-sized global write.

Each publication group contains these ordered, explicitly typed computed stores:

| Access | Initial group | Subsequent groups |
|---|---|---|
| Word | Publication value at eight times the saved loaded quantity plus 0x54 | Publication value at adjusted-eightfold quantity plus 0x54 |
| Byte | Adjusted fourfold base’s low byte at saved-global-base offset 0x19 | Same |
| Byte | Saved global base’s low byte at adjusted-fourfold-base offset 0x11 | Same |
| Word | Eight times the saved loaded quantity at saved-global-base offset 0x34 | Adjusted eightfold quantity at that destination |

The first word destination and offset-0x11 byte destination use different bases. The saved global base is reused without a visible reload for each group.

Repeated stores remain distinct represented events. This contract does not supply a counted publication trace; exact multiplicity is **documented_only** here.

### Post-publication global accesses

After publication:

1. The 0xA9 global is read and its value saved in a represented 32-bit quantity.
2. A word is read at publication-value offset 0x74.
3. An expression is assigned to the 0x3A global.
4. Words are saved from doubled-publication-base offset 0x14 and adjusted-fourfold-base offset 0x04.

The 0xA9 read’s storage width is **documented_only**, despite its 32-bit saved representation.

The expression assigned at 0x3A first converts the **adjusted quantity to a plain character value**, then multiplies that converted value by eight and adds decimal 48. It does **not** explicitly narrow the final arithmetic result to eight bits. Plain-character width, signedness, out-of-range conversion behavior, and destination conversion are unresolved. Consequently, neither the full stored value nor the write width is established.

Computed stores then include 0x6C as a byte at adjusted-fourfold-base offset 0x08 and the doubled publication base itself as a word at its offset 0x54.

The 0x67 global receives the saved 0xA9-derived quantity explicitly narrowed to eight bits. This establishes source narrowing, not global write width.

A word read at doubled-publication-base offset 0x44 intervenes before a fresh read of the 0x67 global supplies assignment to the 0x21 global. Neither access in that global-to-global assignment has an established width.

Two later, separate reads of the 0x67 global each supply an explicitly typed byte store at adjusted-fourfold-base offset 0x09. These destinations narrow the received values to eight bits; they do not establish byte-sized global reads.

Between those last two reloads, execution writes a byte at doubled-publication-base offset 0x09, stores the saved 0xA9-derived 32-bit quantity at adjusted-fourfold-base offset 0x44, and reads a word at adjusted-fourfold-base offset 0x54. Aliasing may change the values observed by later reloads. All three reads of the 0x67 global remain separate.

### Final mutations and transfer

The word read at doubled-publication-base offset 0x44 supplies a byte store at adjusted-fourfold-base offset 0x10. It also supplies a right-shifted value for a byte store at doubled-publication-base offset 0x01. The shift count is the adjusted fourfold base’s low eight bits.

The shifted operand has a signed-looking representation. Negative-operand behavior and counts of 32 or greater remain unresolved; no modulo-32 count rule is established.

A later word read at adjusted-fourfold-base offset 0x40 supplies a word store at offset 0x10, overlapping the earlier byte destination. Other updates store the saved adjusted-fourfold-base offset-0x04 word at saved-global-base offset 0x74 and restore the saved doubled-publication-base offset-0x14 word at doubled-publication-base offset 0x54.

Further live loads determine a halfword store of 0x65 through twice a loaded word, a word store of decimal 100 at a loaded base plus 0x54, and a final word store through twice another loaded word.

F-dep-final receives four represented 32-bit arguments:

1. Decimal 114.
2. The word loaded at offset 0x64 through the base previously obtained from doubled-publication-base offset 0x04.
3. The saved doubled-publication-base offset-0x14 word.
4. The later word loaded at offset 0x74 through that same previously obtained base.

A return is represented afterward. Normal return from F-dep-final is not guaranteed.

## Side effects

Established effects include ordered computed accesses of 8, 16, and 32 bits, plus global accesses whose storage widths are **documented_only**.

| Global address | Established value relationship; not an access-width claim |
|---|---|
| 0x01 | Assignment source explicitly narrowed to eight bits |
| 0x05 | Read value converted to unsigned 32 bits |
| 0x15 | Assignment source explicitly narrowed to eight bits |
| 0x21 | Receives a fresh value read from the 0x67 global |
| 0x3A | Receives arithmetic performed after plain-character conversion of the adjusted quantity |
| 0x54 | Receives the saved loaded quantity shifted left by one |
| 0x60 | Receives constant 0x20 |
| 0x67 | Receives an explicitly eight-bit-narrowed source; subsequently read three separately represented times |
| 0xA9 | Read value saved in a represented 32-bit quantity |

No disjointness guarantee separates globals and computed storage. Unresolved global widths also prevent determining their full overlap footprints. Intermediate writes and repeated reads may matter independently of final contents.

No allocation, release, ownership transfer, or retained-reference rule is established. Dependency ownership effects must not be assumed absent or present.

There is no visible validation branch, error return, rollback, or cleanup path. Earlier effects are not visibly reversed if a later call or access prevents continuation.

## Dependencies

| Opaque ID | Established role |
|---|---|
| F-dep-001 | Entry indirect call receiving the first input, second input, and shifted first input |
| F-dep-chain | Ordered family of unresolved calls producing primary and secondary results |
| F-dep-final | Final unresolved target receiving four words, beginning with 114 |

F-dep-chain denotes multiple unresolved dependencies, not one identified shared callee. No dependency is assumed pure, globally preserving, memory preserving, ownership neutral, allocation free, or guaranteed to return.

## Acceptance examples

These are conditional static deductions, not executed tests.

### Entry propagation and operand identity

For first input 1 and second input 0x12345678, F-dep-001 receives 1, 0x12345678, and 64.

Under 32-bit bitvector arithmetic, shifting 0xFF000001 left by eight gives 0x00000100. Masking that shifted value to 24 bits and shifting left by six gives 0x00004000. Masking the original value to 24 bits and shifting left by six instead gives 0x00000040. Independently transformed arguments must retain their original operand relationships.

### Computed byte widening versus global conversion

If the explicit byte read at scaled-base offset 0x05 yields 0xFE, the word store at scaled-base offset 0x34 receives 254.

If the 0x05 global’s value after unsigned 32-bit conversion is 0x000001FE, the global-derived base is 510. Truncating it to 254 is not justified. Neither example establishes the global’s storage width.

Likewise, assignment of an eight-bit-narrowed source to the 0x67 global does not justify requiring that only one storage byte change.

### Distinct publication bases

Assume the saved loaded quantity is decimal 100 and arithmetic is representable. The fourfold quantity is 400, adjusted quantity 250, adjusted fourfold base 1000, and adjusted eightfold quantity 2000.

The initial publication word destination is 884; subsequent destinations are 2084. The offset-0x11 byte destination is 1017 throughout. The initial group’s final word contains 800; subsequent groups’ final words contain 2000.

### Conditional 0x3A result

With adjusted quantity 250, additionally assume an eight-bit plain-character conversion retaining the low eight bits:

- An unsigned interpretation yields 250, then an arithmetic result of 2048.
- A two’s-complement signed interpretation yielding −6 produces an arithmetic result of zero.

**If the destination additionally retains only eight bits**, both arithmetic results produce zero. Without those assumptions, neither a zero stored value nor an eight-bit write is established.

The assignment remains ordered after the 0xA9-derived save and publication-value offset-0x74 word read, and before the next two saved-word reads.

### Live reloads and overwrites

If an overlapping access changes the 0x67 global’s subsequently read value, the next represented reload must use that live value under the applicable memory model. Reusing the originally narrowed source is not equivalent.

Retaining only the final 0x20 store at adjusted-fourfold-base offset 0x20 does not preserve the intervening overwrite-and-read sequence.

If F-dep-final is reached, its first represented argument is 114. No success result, ownership release, or normal return follows from that fact.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, intended callers, complete calling convention, and secondary-result validity.
- Dependency identities, effective signatures, side effects, and return behavior.
- Executable fidelity of the represented control flow.
- Every undeclared global’s storage width, signedness, and destination conversion.
- Plain-character semantics and the full value stored by the assignment at 0x3A.
- Address validity, alignment, endianness, overlapping-access semantics, concurrency, and atomicity.
- Signed overflow, negative right shifts, and excessive variable shift counts.
- Exact publication multiplicity, for which no counted trace is supplied here.
- Ownership effects and fault delivery.

These unknowns do not justify replacing global reads with byte reads, inferring word accesses from saved quantities, collapsing reloads, or moving global assignments across computed accesses.

## Evidence

Evidence consists solely of the supplied static representation. Embedded comments, prior prose, symbol spelling, and reviewer conclusions are not independent semantic authority.

Explicit computed dereference types support the stated mixed access widths. Undeclared global references support value-flow and ordering claims, but not storage-width claims. The 0x3A expression establishes plain-character conversion before multiplication and addition, with no explicit final eight-bit narrowing.

The representation also supports positional input use, independent arithmetic operand paths, saved-value relationships, distinct publication bases, separate live global reloads, and final argument dependencies.

No tools, independent implementation access, runtime tests, executable observations, or platform checks were used. Acceptance examples are conditional deductions, not observed outcomes.
