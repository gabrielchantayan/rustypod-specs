<!-- Trusted provenance: F-bddc4bbfb1d6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bddc4bbfb1d6

## Purpose

F-bddc4bbfb1d6 describes an ordered sequence of indirect dependency calls, calculated-address memory accesses, named-location assignments, and software interrupt `0xA8`.

The explicit input is forwarded to the first dependency. Subsequent effects depend on incoming execution state, dependency results, retained values, and memory contents. No application-level purpose, success condition, or normal return is established.

This is a static behavioral contract conditional on execution reaching each operation. The supplied representation reports invalid instruction data and overlapping named locations. Those reports limit interpretation; they do not establish validation, recovery, or rollback.

## Interface

### Inputs and outputs

The sole displayed parameter is an uninterpreted 32-bit value passed unchanged to F-dep-001.

Implicit inputs include the context determining the first indirect target, an incoming byte, an incoming selector-read base, an incoming unsigned 32-bit word, dependency results, addressable memory, and interrupt behavior. These do not establish a public calling convention.

Results used by the sequence include primary 32-bit results, secondary 32-bit results, and paired 64-bit results. A pair has low and high 32-bit halves. Dependencies without displayed arguments may still consume implicit inputs.

No normal return, returned value, status, or success indication is shown.

### Arithmetic and access conventions

The following descriptive terms apply throughout:

- A **selector operation at a base** reads an unsigned byte at base plus `0x01`, then writes one byte at the zero-extended selector plus `0x11`. Each operation reads afresh unless a captured selector is explicitly reused.
- A word’s **slot** is a 32-bit destination at four times that word plus `0x14`.
- Its **sixteen-scaled destination** is a 32-bit destination at sixteen times that word plus `0x14`.
- A **four-call interval** comprises four successive dependencies with no displayed arguments. Its stated primary result belongs to the fourth call.
- A **forwarded result** is a returned word passed to the next dependency.

Selector destinations range from `0x11` through `0x110`, independently of the selector-read base. Byte and halfword stores retain the low 8 and 16 bits. Other described word reads and stores are 32-bit.

Established unsigned 32-bit arithmetic retains the low 32 bits; unsigned right shifts are logical. Signed arithmetic and signed left shifts are not universally established as wrapping. This uncertainty applies to addresses as well as argument values. An assignment to an unsigned destination does not establish unsigned evaluation of a preceding signed expression.

Named-location declarations, endianness, alignment requirements, permissions, and object boundaries are unavailable. A byte-converted assigned value does not independently establish the named destination’s width.

### Preconditions

Continuation requires preceding calls to return and accesses to complete. Post-interrupt operations additionally require resumption. No explicit guards enforce these conditions.

Unknown dependency behavior does not establish preservation of memory, globals, or execution state. Conversely, it does not authorize replacing an explicitly retained symbolic value with an invented fresh result.

## Behavior

### Entry and early propagation

F-dep-001 receives the explicit input. After a four-call interval, a selector operation at the incoming selector-read base writes the incoming byte. The final primary result shifted left by two is passed onward.

Another four-call interval produces a pair. The next dependency receives its low half shifted left by two, its high half, and its low half shifted left by 29.

One call produces another pair. Its low half becomes the **payload**. A dependency receives the payload, the high half, an address within the active stack frame, and the payload again. One call follows; its secondary result selects a slot receiving the payload. That secondary result shifted left by four is passed onward.

A returned word is forwarded with the incoming word logically shifted right by 24. A four-call interval produces the **early index**. Its slot receives the payload, and four times the early index is passed onward.

After another four-call interval, consecutive word stores at the incoming word logically shifted right by nine, plus `0x34`, write four times and then eight times the early index. A dependency receives the incoming word logically shifted right by 19, the interval’s secondary result, and the early index shifted left by five.

A four-call interval produces a primary result whose four-times value is stored twice consecutively at eight times the early index plus `0x34`.

Five calls follow. A selector operation based at eight times the early index writes the low byte of the early index masked to 29 bits and shifted right by 19. The associated secondary result is passed onward. Another call produces a pair; a dependency receives its low half, high half, and the masked early index shifted right by 12.

A four-call interval precedes a fresh zero selector operation at the same base. Its last primary result shifted left by two is passed onward. Another four-call interval produces a result passed twice, each copy shifted left by two, to a dependency.

### Halfword and scaled propagation

The next returned word is stored as a halfword at four times the incoming word’s logical-right-shift-by-nine value, plus `0x14`. Its full word is passed onward. The next returned index selects a slot receiving that full word.

That index shifted left by four is passed onward. A four-call interval produces an index whose slot receives the preceding index shifted left by four. Four times the new index is passed onward.

A four-call interval produces a result whose sixteen-scaled destination receives its four-times value. A dependency receives that four-times value and zero. Another four-call interval produces an index whose slot receives the retained four-times value; four times the index is passed onward.

Another four-call interval produces a result with the same sixteen-scaled-store relationship. Its four-times value is passed three times to a dependency. A returned word is forwarded. A four-call interval produces an index whose slot receives this retained four-times value, after which four times the index is passed onward.

A four-call interval produces a byte-producing result. The unscaled result underlying the preceding sixteen-scaled store, multiplied by `0x80000`, becomes the **large selector base**. A selector operation there writes the byte-producing result shifted left by two and truncated. The shifted result is passed onward.

A returned word is forwarded. After a four-call interval, a fresh selector at the large selector base is captured and its selected destination receives zero. The final primary result shifted left by two is passed onward; another four-call interval follows.

The captured selector is stored as a word at selector plus `0x68`, then in its own slot. A dependency receives selector, selector, zero, and selector.

### Selector replacement and fields

A four-call interval produces an index whose slot receives the captured selector. Four times that index is passed onward.

Another four-call interval produces a result whose sixteen-scaled destination receives its four-times value. A dependency receives that value twice, then the unscaled result shifted left by five. A returned word is forwarded. A four-call interval produces a slot receiving the retained four-times value before four times its index is passed onward.

A four-call interval produces an unsigned **replacement result**. A fresh selector at the large selector base directs a byte store of that result shifted left by two. A dependency receives the newly captured selector shifted left by two, the shifted replacement result, and the replacement result shifted left by 20.

Two successive returned words are each forwarded. A four-call interval precedes another fresh selector capture at the large selector base. Its destination receives the replacement result masked to 30 bits, shifted right by 20, and truncated.

The last primary result shifted left by two is passed onward; a four-call interval follows. The retained selector is stored at selector plus `0x68`, and the shifted replacement result is stored in its slot. A dependency receives four copies of the selector. After a four-call interval, that same slot receives the retained selector logically shifted right by two.

The last primary result shifted left by two is passed onward. A four-call interval produces a result whose four-times value becomes a base. Word stores write that base at offset `0x24`, then the retained selector shifted left by three at offset `0x14`. A dependency receives the selector logically shifted right by two and the base.

Another four-call interval produces a result. Bits 20–29 of the preceding unscaled result form a separate address base. Word stores there write the extracted value at offset `0x24`, then four times the new result at offset `0x14`. The latter value is passed onward.

### Retained secondary word

After a four-call interval, an unsigned secondary word selects a slot receiving that same word shifted left by 18. This is the **retained secondary word**.

A dependency receives the preceding retained four-times primary value minus the retained selector. Another call returns the **retained transfer word**. A dependency receives that word and the retained secondary word logically shifted right by two.

After a four-call interval, a word store at the retained secondary word plus `0x14` writes the retained transfer word. This uses the same symbolic secondary value as the earlier four-scaled slot address; no displayed reassignment establishes a fresh value.

The last primary result shifted left by two is passed onward. After another four-call interval, a word store at `0x100000` times the retained secondary word plus `0x14` writes `0x40000` times that word.

That scaled value is passed onward. Another call returns a pair; a dependency receives its low half, high half, and the retained secondary word logically shifted right by two. A four-call interval produces a slot receiving the scaled value. Four times its index is passed onward.

Another four-call interval produces a result whose sixteen-scaled destination receives its own four-times value. The next dependency receives the earlier `0x40000`-scaled value, not the newer four-times value.

A returned pair is passed onward as low half, high half, low half again, and low half logically shifted right by two. A four-call interval produces a slot receiving the newer four-times value. Four times its index is passed onward.

### Interrupt boundary

A four-call interval produces an unsigned result. Four fresh selector operations at the large selector base write its shifted-left-by-two low byte, its masked bits 20–29 truncated to a byte, zero, and zero again, in that order.

Between the first two stores, the shifted result is passed onward, a returned word is forwarded, and a four-call interval occurs. Between the second and third, the last primary result shifted left by two is passed onward, followed by a four-call interval. Between the third and fourth, zero is passed onward, a returned word is forwarded, and a four-call interval occurs.

The last primary result shifted left by two is passed onward. A four-call interval produces a result whose shifted-left-by-two value becomes the unsigned **interrupt value**. The underlying signed shift remains subject to the arithmetic uncertainty.

Software interrupt `0xA8` occurs. If execution resumes, a fresh selector operation at the previous base writes zero. A dependency receives three copies of the interrupt value followed by zero.

### Post-interrupt transfers

The interrupt value logically shifted right by two becomes a new selector base. A returned word is forwarded; a four-call interval precedes a zero selector operation there.

The last primary result shifted left by two is passed onward. A four-call interval precedes a second zero operation. A dependency receives two copies of the last primary result shifted left by two. A four-call interval follows. A named location is assigned zero before a third zero selector operation.

A dependency receives the interrupt value shifted left by 19, zero, and two further copies of that shifted value. A four-call interval precedes a fourth zero selector operation. The last primary result shifted left by two is passed onward; a four-call interval produces a four-times-result base.

At this base, a word read at offset `0x74` supplies a byte store at offset `0x01`. A **fresh word read at the same offset `0x74`, after the byte store**, supplies the first argument of a dependency. Its remaining arguments are an **offset-adjusted value** twice, then the base. The offset-adjusted value is the earlier interrupt-value-left-shift-by-19 quantity plus `0x0C`. Neither reading absolute address `0x74` nor reusing the first read satisfies this ordering.

A returned word is forwarded. A four-call interval produces another four-times-result base. Its `0x74` word is captured and its low byte written at offset `0x01`. The base is passed onward. After a four-call interval, the captured full word is stored in a secondary-selected slot.

A dependency receives that secondary result twice, the retained offset-adjusted value shifted left by 19, and zero. The next returned **shift-origin word** is forwarded. A four-call interval produces a slot receiving zero; four times its index is passed onward.

### Captured top byte and transformed bases

A four-call interval produces an index whose sixteen-scaled destination receives its four-times value. A distinct unsigned word read at four times that index plus `0x14`, logically shifted right by 24, supplies the **captured top byte**. The preceding sixteen-scaled store cannot substitute for this read.

A dependency receives the four-times value twice and the index shifted left by five. A four-call interval propagates the retained four-times value into another slot. Four times its index is passed onward.

A four-call interval produces an unsigned result. A selector operation based at the captured top byte writes the result’s shifted-left-by-two low byte. A dependency receives the shifted result twice and the captured top byte shifted left by two. A four-call interval precedes another selector operation writing that retained result’s masked bits 20–29.

The last primary result shifted left by two is passed onward. A four-call interval produces another unsigned result. Its shifted low byte is written directly at **shifted base** plus `0x0F`, then through a selector based at `0x400` times that base. The shifted base derives from the shift-origin word shifted left by 19, subject to signed-shift uncertainty.

Three calls precede a fresh selector operation at that scaled base, writing the retained unsigned result’s masked bits 20–29. The last primary result shifted left by two is passed onward; a four-call interval follows.

The shifted base masked to 22 bits and shifted left by eight becomes the **transformed base**. A selector operation at `0x80000` times this value writes zero. A dependency receives the transformed base shifted left by three twice, the transformed base, and zero.

After a four-call interval, a fresh selector is captured at the same scaled base and its destination receives zero. The last primary result shifted left by two is passed onward; a four-call interval follows. A word read at captured selector plus `0x74` supplies a low-byte store at selector plus `0x01`.

### Pointer-derived traversal

A dependency receives the transformed base multiplied by `0x100000`, the transformed base, its low 13 bits shifted left by 17, and the captured selector. Another call returns a pair; a dependency receives its low half, high half, low half again, and the transformed base’s low 12 bits shifted left by 18.

A four-call interval produces a four-times-result base whose `0x74` word supplies its `0x01` byte. The base is passed onward. A four-call interval precedes a zero selector operation at the `0x100000`-scaled transformed base. The associated secondary output is passed onward. Another call returns an **address-like word**, which is forwarded.

A four-call interval precedes a fresh selector operation at the scaled base writing that scaled base’s unsigned top byte. The last primary result shifted left by two is passed onward.

The following four-call interval supplies a final primary result. **That result shifted left by two is the retained shifted result.** The shift is represented on a signed 32-bit value; its validity and overflow behavior remain documented_only. The unshifted call result is not interchangeable with this retained value.

A word read at the retained address-like word plus `0x04` supplies a selector base for a zero operation. A dependency receives three copies of the retained shifted result. A four-call interval precedes a second zero operation, using a fresh selector read at the captured word logically shifted right by two, plus `0x01`.

The last primary result shifted left by two is passed onward; a four-call interval follows. A word is read at **retained shifted result plus `0x04`**. Separately, a word at the most recently captured selector plus `0x74` is captured, and its low byte is written at selector plus `0x01`.

A dependency receives this latter word, two copies of the **retained shifted result shifted left by 19**, and the latest primary result shifted left by two. These two arguments therefore derive from the already shifted retained value, not directly from its originating call result. Their additional signed shifts remain documented_only where validity is unresolved.

A returned word is passed onward with the captured `0x74` word logically shifted right by two. A four-call interval produces another four-times-result base with a captured-word-to-byte transfer from offset `0x74` to `0x01`. The base is passed onward. After a four-call interval, the captured full word is propagated into a secondary-selected slot. That secondary result is passed onward.

The earlier word read at retained shifted result plus `0x04`, logically shifted right by 22, becomes the **extracted value**. A returned word is passed onward with two copies of this value’s low nine bits shifted left by 21. A four-call interval produces a slot receiving the extracted value shifted left by 23. Four times its index is passed onward.

### Late fields and named assignments

A four-call interval produces a **root result**. Its sixteen-scaled destination receives its four-times value. Its low 30 bits are passed onward and, after a four-call interval, stored into another slot. Those masked bits logically shifted right by two form the **root derivative**.

Four times the slot index is passed onward. A four-call interval produces a **field result**. Eight times the retained slot index becomes the **update base**. Its low byte is written at the previously captured `0x74` word’s value plus `0x01`; the field result shifted left by two is written at update base plus `0x34`.

The shifted field result is passed onward. A returned word is forwarded; a four-call interval produces a pair. A byte store at the field result masked to 30 bits plus `0x01` writes the update base’s low byte. The pair’s high half replaces the word at update base plus `0x34`. Its low half shifted left by two is passed onward.

A four-call interval precedes two byte stores: sixteen times the retained slot index at the field result’s extracted bits 20–29 plus `0x11`, then the retained four-times root value at sixteen times that index plus `0x0D`.

A dependency receives two copies of the latest primary result shifted left by two. Another call returns an unsigned word; a dependency receives it and its logical-right-shift-by-three value. A four-call interval precedes assignment of the byte-converted sixteen-times index to the named location associated with `0x11`, followed by repetition of the offset-`0x0D` byte store.

The last primary result shifted left by two is passed onward. A four-call interval produces a new unsigned result. The masked field base receives the four-times root value at offset `0x14`, then the low byte of twice that base at offset `0x0D`.

Thirty-two times the new unsigned result becomes the **late base**. Bits 17–26 of the unscaled result form the **late extracted field**. Three calls precede stores at late base: the unscaled result shifted left by seven at offset `0x14`, then the latest primary result shifted left by two, truncated, at offset `0x0D`.

That shifted primary result is passed onward; a four-call interval follows. A byte at late extracted field plus `0x07` receives twice the root derivative, truncated. A fresh selector operation at late base writes the late extracted field’s low byte. A dependency receives three copies of the preceding byte-producing primary result shifted left by 21.

### Final propagation and terminal boundary

A call returns the **final retained unsigned word**, which is forwarded. A four-call interval precedes a fresh selector capture and zero store at late base. The latest primary result shifted left by two is passed onward; a four-call interval follows.

The final retained word logically shifted right by three supplies the byte written at late base plus `0x0D`. The named location associated with `0x0D` is assigned the captured selector.

A dependency receives twice that selector, `0x98`, and `0x260`. One call follows. Its secondary output logically shifted right by three is passed onward. A four-call interval produces a primary result passed, shifted left by two, to a dependency returning a new result.

Only after that return is the retained byte written at twice the selector plus `0x0D`, followed by assignment of `0xC0` to the named `0x0D` location. The newly returned result shifted left by two is passed onward; a four-call interval follows.

A word store at twice the selector plus `0x24` writes the latest result shifted left by two. A word read at twice the selector plus `0x74` supplies the **traversal base**. A dependency receives that base, twice it, the latest result shifted left by five, and the base masked to 31 bits then shifted right by two.

After a four-call interval, the retained left-shift-by-five value is stored at traversal base plus `0x24`. A fresh word read at traversal base plus `0x74` is passed onward. A four-call interval produces a first pair.

The first pair’s high half selects a slot receiving the final retained unsigned word logically shifted right by three. Its low half shifted left by two is retained. A dependency receives three copies of that shifted low half and the first high half logically shifted right by three.

Another call returns a second pair. A dependency receives its low half, high half, low half again, and high half logically shifted right by three. A four-call interval produces a slot receiving the shifted low half retained from the first pair. Four times its index is passed onward.

A four-call interval produces a new unsigned result. Fresh selector operations at traversal base write its shifted low byte and then its masked bits 20–29, with three calls between them.

The last primary result shifted left by two is passed onward; a four-call interval follows. A fresh selector operation based at `0x400` times the retained shifted unsigned result writes zero. A dependency receives that shifted result shifted left by three twice, the shifted result itself, and the latest primary result shifted left by two.

A four-call interval precedes another fresh zero selector operation at the same scaled base. The latest primary result shifted left by two is passed onward. Four additional calls precede the invalid-instruction boundary. No normal completion or cleanup is shown.

## Side effects

Observable effects are the ordered calls, memory accesses, named assignments, and interrupt. Repeated identical stores remain separate events. Fresh reads cannot be replaced by previously captured values.

Aliasing, dependency effects, concurrent activity, or memory-mapped behavior may make these distinctions observable. No atomicity, synchronization, transaction, or rollback is established.

No allocation, release, or ownership transfer is established. Passing a stack-frame address establishes neither permission to retain it nor an obligation to release it. A fault, non-returning dependency, or non-resuming interrupt may leave earlier effects intact. No explicit error translation or recovery path is displayed.

## Dependencies

**F-dep-001** denotes the first indirect dependency. Its target depends on incoming execution context; its displayed argument is the explicit 32-bit input.

**F-dep-002** collectively denotes the remaining unresolved dependency occurrences. This grouping does not assert a common target, implementation, or preservation convention. Argument order, call counts, and result uses are specified in Behavior.

Dependency identities, implicit inputs, result conventions, error conventions, side effects, ownership, preservation, and return guarantees remain documented_only. Interrupt handling and the terminal invalid-instruction boundary are environment-dependent events rather than ordinary dependency calls.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume execution reaches the relevant operations, accesses are permitted, and any signed arithmetic used is valid.

1. **Selector addressing.** Selector `0xFE` directs a byte store to `0x10F`, regardless of the selector-read base.

2. **Early arguments.** Incoming word `0x12345678`, early index 3, and relevant secondary result `0x55` yield arguments `0x246`, `0x55`, and `0x60` after the consecutive early stores.

3. **Truncation.** Unsigned `0x12345678` shifted left by two supplies byte `0xE0`. A halfword store of `0x89ABCDEF` writes `0xCDEF`.

4. **Retained secondary provenance.** Retained secondary word 8 initially selects slot address `0x34`, receiving `0x00200000`. Its later unscaled destination is `0x1C`. The large-scale store targets `0x00800014` and writes `0x00200000`.

5. **Distinct scaling.** Index 2 gives sixteen-scaled destination `0x34` but four-scaled read address `0x1C`. If that read returns `0xAB123456`, the captured top byte is `0xAB`, and the subsequent selector read is at `0xAC`.

6. **Post-interrupt reread.** Base `0x1000` requires a word read at `0x1074`, byte store at `0x1001`, then another word read at `0x1074`. If the reads supply `0x11223344` and `0x55667788`, respectively, the byte store writes `0x44` and the dependency receives `0x55667788` as its first argument.

7. **Retained shifted result.** If the final primary result of the specified pointer-traversal four-call interval is 3, the retained shifted result is 12. The three repeated dependency arguments are 12; the later word read is at `0x10`; and the two additional left-shift-by-19 arguments are `0x00600000`. Using 3, address `0x07`, or `0x00180000` for those respective uses fails this criterion.

8. **Offset-adjusted argument.** Offset-adjusted value `0x0C` and secondary index 7 yield arguments 7, 7, `0x00600000`, and zero after captured-word slot propagation.

9. **Late secondary output.** Secondary output `0x98` from the call following the dependency receiving twice-selector, `0x98`, and `0x260` supplies argument `0x13` independently of the primary output.

10. **Distinct final pairs.** Final retained word `0x98` and first-pair halves 3 and 5 cause the immediate slot store to write `0x13` at `0x28`. A later slot index 7 receives 12 at `0x30`, independently of the second pair’s low half.

11. **Conditional continuation.** A non-resuming interrupt establishes no post-interrupt effects. If execution resumes, each fresh selector read observes memory at that operation under the environment’s memory semantics.

## Uncertainties

The following remain documented_only:

- Accuracy of the supplied instruction representation and behavior beyond its terminal boundary.
- Public calling convention and initialization of implicit inputs.
- Dependency identities, implicit inputs, preservation, effects, result conventions, and return guarantees.
- Physical execution-state provenance across unresolved calls. Retained symbolic relationships do not prove register preservation.
- Signed overflow, signed shifts, and address interpretation where unsigned semantics are not established. In particular, the retained shifted result explicitly derives from a signed primary result shifted left by two; its later left shifts by 19 are additional operations with their own validity constraints.
- Endianness, alignment, permissions, aliasing, object boundaries, concurrency, and hardware effects.
- Named-location widths and overlap.
- Initialization, permitted use, retention, and lifetime of the passed stack-frame address.
- Fault handling, interrupt resumption, cleanup, and any return outside the supplied sequence.

Initialization, packed-field processing, and device interaction are possible inferred purposes only. None imposes additional requirements.

## Evidence

Established static evidence comprises displayed access widths, masks, shifts, address relationships, dependency argument positions, call counts, retained-value relationships, ordering, interrupt `0xA8`, and the terminal invalid-instruction boundary.

The pointer-derived traversal explicitly transforms the fourth primary result of the relevant four-call interval by shifting it left by two before retaining it. That transformed value supplies three dependency arguments, the later word-read base at offset `0x04`, and two further arguments shifted left by 19. The transformation is established; unrestricted signed wrapping behavior is not.

The post-interrupt transfer contains two distinct word reads from the same base-relative `0x74` address, separated by a byte store. The retained secondary word supplies both an earlier four-scaled slot address and a later unscaled destination without a displayed reassignment. The late extracted field derives from bits 17–26 of its unscaled unsigned result.

Only the supplied static material was examined. No implementation access, runtime execution, or runtime tests were performed. Acceptance examples describe conditional arithmetic and ordering consequences, not measured behavior.
