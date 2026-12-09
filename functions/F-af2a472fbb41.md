<!-- Trusted provenance: F-af2a472fbb41; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-af2a472fbb41

## Purpose

F-af2a472fbb41 performs an ordered sequence of indirect invocations, modifies computed-address storage and fixed-location globals, and finally invokes an unresolved control target.

No application-level purpose is established. Character-sized constants do not establish text processing; recurring offsets do not establish objects, records, or collections.

This contract distinguishes:

- **Established static evidence:** represented invocation relationships, explicit access widths, saved-value origins, and access ordering.
- **[INFERENCE]:** deductions conditional on a stated arithmetic or memory model.
- **documented_only:** behavior that the supplied evidence does not resolve.

Observable outputs are dependency effects and memory effects. No explicit result value is returned.

## Interface

### Explicit and ambient inputs

| Input | Represented width | Use |
|---|---:|---|
| First explicit input | Signed 32 bits | Initial invocation arguments after left shifts of 8 and 14 |
| Second explicit input | 32 bits; interpretation unspecified | Initial invocation’s unchanged second argument |
| First ambient word | Signed 32 bits | Initial fourth argument after a left shift of 8 |
| Second ambient word | Signed 32 bits | Third invocation’s fourth argument after a left shift of 10 |
| Entry control state | Address-like | Determines the initial indirect target |

Neither explicit input is directly dereferenced. There is no explicit bounds, capacity, ownership, or validated-destination input.

Further inputs arise from dependency results, secondary result words, existing memory, globals, and unresolved control state. Explicit inputs alone do not determine execution.

### Widths and layouts

Computed accesses explicitly identify unsigned eight-bit reads, 32-bit word reads, and 8-, 16-, and 32-bit writes. Represented 64-bit result containers supply low and high 32-bit portions; this representation does not establish an external return convention.

All offsets below are byte offsets. “Byte” denotes an explicit eight-bit computed access; “word” denotes an explicit 32-bit computed access. Byte writes retain the low eight bits, and unsigned-byte reads widen without sign extension.

Fixed-global declarations are unavailable. A 32-bit receiving value does not establish a 32-bit global read, and an eight-bit-narrowed assignment value does not establish an eight-bit global write.

| Fixed location, decimal | Handling |
|---|---|
| 5 | Observed and converted to unsigned 32 bits |
| 1 and 21 | Assigned explicitly eight-bit-narrowed values |
| 84 | Assigned the anchor shifted left one |
| 96 | Assigned numeric 32 |
| 169 | Observed into a saved 32-bit value |
| 58 | Assigned character-conversion arithmetic |
| 103 | Assigned an eight-bit-narrowed value, then separately observed three times |
| 33 | Assigned the first later observation of location 103 |
| Base-supplying global | Observed once into a signed 32-bit value |

Their access widths and destination conversions remain **documented_only**.

### Preconditions and errors

Every reached target must be invocable, and every reached memory access must have suitable address validity, permissions, alignment, and lifetime. Reached arithmetic must have supported execution semantics. None of these conditions is checked locally.

There is no explicit validation result, recovery path, rollback, or cleanup. A fault or nonreturning dependency can prevent later effects without undoing earlier ones. Normal completion requires all reached dependencies, including the final invocation, to return.

## Behavior

### Arithmetic and trace requirements

The represented body has no explicit local branch or loop. Repetition described below is a finite sequence of distinct accesses.

Unsigned 32-bit calculations have their represented bit-vector interpretation. Signed overflow, signed left shifts, negative signed right shifts, address overflow, and oversized variable shift counts require semantics not independently established here.

**[INFERENCE]** Under wrapping 32-bit semantics, truncation occurs at each 32-bit operation. Successive left shifts totaling at least 32 discard all bits; a subsequent right shift cannot recover them.

The saved **shift base** specifically originates from a low 32-bit result word shifted left by 25. Under either defined signed shifting for that expression or conditional wrapping 32-bit semantics, its low 25 bits are zero. It is not an unrestricted 32-bit internal input. In particular, 256 is not a compatible shift-base value under either model. A low result word of 1 yields 33,554,432.

### Opening invocation relationships

Event numbers identify invocation positions, not distinct dependency identities. “No displayed arguments” describes the supplied representation, not a proven zero-argument external interface.

| Event | Arguments or saved outcome |
|---:|---|
| 1 | First input shifted 8; unchanged second input; first input shifted 14; first ambient word shifted 8 |
| 2 | No displayed arguments; produces low/high result words |
| 3 | Event-2 low shifted 8; event-2 high; repeated shifted low; second ambient word shifted 10. Saves the **early result** |
| 4 | No displayed arguments; produces low/high words |
| 5 | Event-4 low shifted 8; high; low shifted 14 |
| 6 | No displayed arguments; produces low/high words |
| 7 | Event-6 low shifted 8; high; repeated shifted low; early result shifted 18 |
| 8–9 | Separate no-displayed-argument invocations; event 9 produces low/high words |
| 10 | Event-9 low shifted 8; high; low shifted 14 |
| 11–12 | Separate no-displayed-argument invocations |
| 13 | Early result shifted 29 |
| 14–15 | Separate no-displayed-argument invocations; event 15 produces a scalar |
| 16 | Event-15 scalar shifted 8; early result shifted 29; scalar shifted 14 |
| 17–18 | Separate no-displayed-argument invocations; event 18 produces low/high words |
| 19 | Event-18 low shifted 8; high; early result shifted 29; early result shifted 26 |
| 20–21 | Separate no-displayed-argument invocations; event 21 produces a scalar |
| 22 | Event-21 scalar shifted 8 |
| 23–24 | Separate no-displayed-argument invocations; event 24 produces low/high words |
| 25 | Event-24 low shifted 8; high; low shifted 14 |

The early result is reused from event 3, not reloaded or replaced by event 4.

The continuing invocation phase includes these established relationships:

- A high word shifted 28 is saved and later shifted another 28.
- A scalar-consuming invocation receives shifts of 8 and 17 and returns a scalar later supplied shifted 10.
- A saved low word shifted 14 later supplies a further shift of 28.
- Saved high words shifted 6 later supply further shifts of 9 or 14.
- Secondary result words independently supply shifts of 9, 11, 12, 16, 18, 22, and 25, and unsigned masked extractions.
- Low fields of widths 11–14, 16–22, and 24 participate in arguments. Masking or right shifting after an earlier truncating shift is not equivalent to extracting from the original result.
- Right shifts of 34, 36, and 44 apply to represented 64-bit results, not 32-bit operands.
- Explicit zeros, repeated arguments, no-displayed-argument invocations, and invocations whose results are discarded remain separate events.

No invocation is assumed pure or globally preserving.

### Results feeding direct memory activity

Near the end of that phase, a scalar supplies an invocation with zero and the scalar shifted 25. A later paired result supplies its low word shifted 8, its high word, its low word shifted 25, and the repeated shifted-by-8 low word. That shifted-by-25 value becomes the shift base.

After two no-displayed-argument invocations, the shift base unsigned-right-shifted by 2 supplies another invocation. Later scalar results supply a shifted-by-8 argument alongside zero and then another shifted-by-8 argument retained as the **opening word**.

A subsequent scalar is retained as the **scale result**. Another invocation receives the shift base unsigned-right-shifted by 2. A later scalar supplies both an argument shifted 8 and a **small quantity**: the low 15 bits of that shifted value, unsigned-right-shifted by 6. Following another no-displayed-argument invocation, a paired result supplies the **last low word** and **last high word**.

Define the **scaled base** as the scale result multiplied by 33,554,432 and the **small base** as twice the small quantity.

### Opening memory effects

The first four computed writes, in order, are:

| Destination | Width | Value |
|---|---:|---|
| Last-high-word offset 20 | 32 bits | Shift base |
| Shift-base offset 9 | 8 bits | Last high word’s low byte |
| 256 times last low word, plus 84 | 32 bits | Scaled base |
| Shift-base offset 9 | 8 bits | Shift base’s low byte |

Scaled-base offset 20 is then cleared. An unsigned byte from scaled-base offset 5 is observed before small-base offset 20 is cleared and that widened byte is written at scaled-base offset 52.

A fresh word read at scaled-base offset 20 supplies the **opening loaded word**. Another small-base offset-20 clear precedes two distinct byte writes at small-base offset 21, both containing the opening loaded word’s low byte.

Offset 21 overlaps the offset-20 word. Byte order and aliasing matter; the earlier clear does not justify replacing the fresh read with a constant.

### Captured address and traversal

Location 5 is observed into an unsigned 32-bit **captured address**. Location 1 is then assigned the small base narrowed to eight bits.

Captured-address offset 21 receives the small quantity’s low byte. Scaled-base offset 17 receives the opening word’s low byte; opening-loaded-word offset 84 receives the opening word as a word; scaled-base offset 17 then receives zero.

A word read at captured-address offset 84 saves the **anchor** before that destination is replaced with the opening loaded word. Small-base offset 52 receives the small quantity.

A word at scaled-base offset 116 supplies the **first link**. First-link offset 84 receives the scale result shifted 26. Another offset-84 word assignment reads small-base offset 116 twice, once for the destination base and once for the stored value. Their relative evaluation order is unresolved.

Anchor offset 36 receives the anchor; first-link offset 9 receives its low byte; first-link offset 84 receives the opening word. The anchor self-store and first-link byte store then repeat as distinct events.

Small-base offset 20 receives the scale result shifted 26. Location 84 receives the anchor shifted one. Small-base offset 20 receives the anchor twice.

Define the **fourfold anchor** as four times the anchor and the **eightfold anchor** as the anchor shifted three.

Two byte writes at small-base offset 21 contain the fourfold anchor’s low byte, followed by location 21’s assignment of the narrowed small base. Fourfold-anchor offset 84 receives the opening word; small-base offset 52 receives the anchor shifted two.

A fresh small-base offset-116 word, doubled, supplies the **doubled link**. Fourfold-anchor offset 84 receives the fourfold anchor, its offset 21 receives the eightfold anchor’s low byte, and anchor offset 68 receives the doubled link.

An unsigned byte at fourfold-anchor offset 5 supplies the base for an offset-116 word read, producing the **byte-linked value**. Its offset 68 receives the doubled link. Fourfold-anchor offsets 21, 13, 20, and 84 then receive, respectively, its own low byte, the byte-linked value’s low byte, itself as a word, and the anchor shifted two.

A word from fourfold-anchor offset 100 supplies another base, whose offsets 13 and 20 receive the byte-linked value’s low byte and that base itself. A subsequent word at fourfold-anchor offset 4 supplies the **intermediate base**.

Doubled-link offsets 9 and 68 receive the byte-linked value’s low byte and the eightfold anchor. An unsigned byte is read at intermediate-base offset 5. Fourfold-anchor offset 9 receives the doubled link’s low byte before byte-linked-value offset 68 receives the widened byte.

Fourfold-anchor offset 20 receives the eightfold anchor. Doubled-link offsets 21 and 68 receive the intermediate base’s low byte and the fourfold anchor.

Intermediate-base offset 5 is freshly observed again. Fourfold-anchor offset 21 receives the eightfold anchor’s low byte before an offset-116 word read through the newly observed byte supplies the **linked root**.

Define:

| Role | Relationship |
|---|---|
| Paired base | Twice the linked root |
| Payload base | Four times the linked root |
| Adjusted base | Fourfold anchor minus 150 |
| Working base | Four times the adjusted base |

Fourfold-anchor offsets 21, 84, 9, and 20 next receive the intermediate base’s low byte, the anchor shifted two, the paired base’s low byte, and the eightfold anchor.

### Constants and repeated region

Numeric 58 is written as a byte at payload-base offset 0, as a 16-bit value through eight times the linked root, and as a word at payload-base offset 32.

Working-base offset 32 receives four word replacements: 32, 47, a freshly read unsigned byte from working-base offset 4 widened to a word, and 32. The byte observation follows the replacement with 47.

The base-supplying global is captured as the **global base** before location 96 receives numeric 32. Subsequent accesses use the saved base even if that assignment aliases its source.

The repeated region contains **64 four-store groups**, totaling **256 computed writes**. One exceptional group precedes 63 ordinary groups.

| Order within group | Width | Effect |
|---:|---:|---|
| 1 | 32 bits | Derived-base offset 84 receives the payload base |
| 2 | 8 bits | Global-base offset 25 receives the working base’s low byte |
| 3 | 8 bits | Working-base offset 17 receives the global base’s low byte |
| 4 | 32 bits | Global-base offset 52 receives the derived base |

The exceptional derived base is eight times the anchor. The other groups use eight times the adjusted base. Bases and saved bytes are not reloaded between groups; each store remains distinct.

### Saved globals and later observations

After the groups, location 169 is captured into a 32-bit **captured global word**. Payload-base offset 116 supplies the **payload word** before location 58 is assigned.

Location 58’s right-hand arithmetic converts the adjusted base to a character-sized value, multiplies that converted value by 8, and adds 48. Character signedness, promotion, global width, and destination conversion remain unresolved.

Words at paired-base offset 20 and working-base offset 4 are retained as the **saved paired word** and **saved working word**.

Paired-base offset 13 receives the working base’s low byte. Working-base offsets 8, 13, and 9 receive byte 108 and two copies of the global base’s low byte. Paired-base offset 84 receives the paired base. Location 103 is assigned the captured global word narrowed to eight bits.

A signed word read at paired-base offset 68 supplies the **shifted-source word**. The first later observation of location 103 then supplies location 33’s assignment.

Before the second observation, these effects occur in order:

- Working-base offset 16 receives the shifted-source word’s low byte; global-base offset 84 receives the full word.
- Paired-base offset 1 receives the low byte of that signed word right-shifted by the working base’s low eight bits.
- Global-base offset 84 receives the working base.
- Working-base offset 64 is read as a word.
- Global-base offset 116 receives the saved working word.
- Working-base offset 16 receives the newly read offset-64 word.
- Global-base offset 68 receives the paired base.

No check restricts the variable shift count below 32.

The second location-103 observation supplies a byte write at working-base offset 9. Paired-base offset 9 receives the working base’s low byte, and working-base offset 68 receives the captured global word.

A fresh word at working-base offset 84 saves the **late destination base**. The third location-103 observation supplies another byte write at working-base offset 9. These three global observations have unresolved widths and need not agree.

### Restoration and final invocation

Late-destination-base offset 13 receives the payload word’s low byte. Paired-base offset 84 receives the saved paired word.

A fresh word at working-base offset 20 supplies the **fresh working word**. Paired-base offset 17 receives the payload word’s low byte. Working-base offsets 9 and 68 receive the late destination base’s low byte and full word.

Paired-base offset 4 supplies the **final argument base**. A 16-bit value of 101 is stored through twice that base.

Final-argument-base offset 100 is then saved as the **final second argument**. Late-destination-base offsets 17 and 84 receive the fresh working word’s low byte and word 100. Final-argument-base offset 116 supplies the **final fourth argument**.

A fresh paired-base offset-100 word becomes the **final stored word**. Paired-base offset 9 receives the final argument base’s low byte. Final-stored-word offset 84 receives the final second argument. The final direct write stores the final stored word through twice the final second argument.

The unresolved final invocation receives numeric 114, the final second argument, the saved paired word, and the final fourth argument, in that order.

## Side effects

Computed addresses can alias each other or fixed-global storage. Narrow writes can overlap word accesses. Captured values retain their earlier origins; fresh reads cannot be replaced by captures merely because ordinary-memory values might coincide.

The location-5 capture, global-base capture, location-169 capture, three later location-103 observations, and 64 repeated groups are distinct trace requirements. Equal final contents alone do not establish equivalent behavior.

No allocation or release is directly identified. Dependencies may allocate, release, retain references, or alter ownership. No ownership transfer, borrowing guarantee, lifetime guarantee, or release obligation is established.

No transaction, atomicity, synchronization, or concurrency discipline is established.

## Dependencies

F-af2a472fbb41 is the only supplied opaque function ID. No external dependency ID is established; none is invented.

Dependencies are the entry-control-derived target, subsequent fixed-control-derived indirect targets, and the final unresolved target. Invocation positions distinguish events, not necessarily distinct runtime callees.

Their interfaces, memory effects, global preservation, ownership effects, failures, and termination remain **documented_only**. An absent displayed result does not imply absent side effects.

## Acceptance examples

These are conditional static criteria, not executed tests. Each requires valid reached targets, supported arithmetic, and accessible reached storage.

### Initial arguments and saved propagation

With first explicit input 1 and first ambient word 1, the initial tuple contains 256, the unchanged second input, 16,384, and 256.

With second ambient word 3, event 3’s fourth argument is 3,072. If event 3 returns early result 1, later shifts of 18, 29, and 26 produce 262,144, 536,870,912, and 67,108,864.

### Reachable opening write values

If the low result word supplying the shift base is 1, the shift base is **33,554,432**, under defined signed shifting for this expression or wrapping 32-bit semantics.

If the last high word is 513:

- The first word write, at address 533, contains **33,554,432**.
- The following byte write at shift-base offset 9 contains 1.
- The later replacement byte at that same destination contains 0.
- The intervening word write through 256 times the last low word plus 84 contains the scaled base, not the shift base.

A shift base of 256 is excluded under these models because its low 25 bits are not zero. These conditions establish compatibility of the opening values, not successful execution of the entire function.

### Aliasing and capture

If opening-loaded-word offset 84 aliases captured-address offset 84, the anchor observation occurs after that write and after scaled-base offset 17 receives zero.

If location 96’s assignment changes the base-supplying global, the groups still use the previously captured global base.

### Repetition and global re-observation

An access-recording environment must observe 256 writes in the repeated region: one exceptional group and 63 ordinary groups.

If the three later location-103 observations yield 7, 265, and 258, the first supplies location 33 subject to its declaration; the second and third computed byte destinations receive 9 and 2. This requires a global declaration capable of those observations.

### Character arithmetic and final value

If character conversion and promotion produce numeric 1 from the adjusted base, location 58’s right-hand arithmetic produces 56 before destination conversion. This does not establish a byte-sized global store.

If the final second argument is 1,000 and the fresh paired-base offset-100 word is 7, the final direct write stores word 7 through address 2,000. The preceding offset-84 write through base 7 contains 1,000; the final invocation’s second argument remains 1,000.

## Uncertainties

The following remain **documented_only**:

- Application purpose, ambient-state validity, and dependency identities.
- External calling conventions, preservation guarantees, and termination.
- Global declarations, widths, and conversions.
- Address validity, alignment, byte order, aliasing, and special-memory behavior.
- Signed overflow and shifts, oversized shift counts, character signedness, and address arithmetic.
- Ownership, lifetimes, concurrency, and final-target return behavior.
- Relative evaluation order of the two small-base offset-116 reads within one assignment.

The shift base’s low-25-bit constraint is conditional on the stated arithmetic models, not a resolution of all signed-arithmetic uncertainties.

**[INFERENCE]** With ordinary eight-bit destination conversion, location 58 would retain the low byte of eight times the adjusted base plus 48. Its actual destination width is not established.

## Evidence

The supplied static body supports the represented invocation relationships, explicit computed-access widths, saved-value origins, traversal order, repeated stores, global-observation order, and final argument relationships.

The shift-base origin is a 32-bit low result shifted left by 25. That origin supports the conditional low-25-bit invariant and the compatible 33,554,432 opening example.

Prior prose, comments, and reviewer feedback are not independent proof. Symbol names, receiving widths, and narrowed assignment values do not establish global declarations.

No tools, implementation access beyond the supplied text, runtime tests, smoke runs, or observed executions were used. Acceptance examples are conditional deductions from static evidence.
