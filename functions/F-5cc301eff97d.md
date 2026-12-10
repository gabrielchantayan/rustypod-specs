<!-- Trusted provenance: F-5cc301eff97d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5cc301eff97d

## Purpose

F-5cc301eff97d performs an ordered sequence of unresolved indirect calls, modifies shared and computed-address storage, and ends with an unresolved four-argument transfer.

An application-level purpose is not established. Repeated offsets, scaled addresses, self-referential stores, and character-valued constants do not establish a parser, formatter, allocator, or particular collection operation.

This contract distinguishes:

- **Established static evidence:** represented calls, explicit access widths, value relationships, and evaluation order.
- **[INFERENCE]:** possible intent, not an acceptance requirement.
- **documented_only:** behavior or representation details that remain unresolved.

All requirements are conditional on the supplied representation accurately describing execution. No runtime tests have been performed.

## Interface

### Invocation and outcome

The represented interface has no explicit arguments and no explicit return value. It exposes no success indicator, error code, or returned ownership handle.

Effective inputs include entry control state, indirect-call results, incompletely specified call-associated register values, existing memory contents, fixed-address globals, and a separately stored publication base.

The final transfer receives four arguments. Its target, calling convention, side effects, and return behavior are **documented_only**. A return is represented afterward; this does not establish that the transfer returns.

### Widths and conversions

| Operation or value | Established interpretation |
|---|---|
| Explicit byte-pointer access | 8-bit access |
| Explicit halfword-pointer store | 16-bit store |
| Explicit word-pointer access | 32-bit access |
| Selected indirect-call results | 64-bit represented values |
| Address-bearing calculations | Represented using 32-bit quantities |
| Explicit unsigned-byte load promoted to an unsigned word | Zero-extension from 8 to 32 bits |
| Fixed-address-5 global converted to an unsigned word | Retained 32-bit unsigned conversion; original type and access width **documented_only** |
| Fixed-address-0xA9 global assigned to four-byte storage | Retained four-byte value; underlying global access width and conversion **documented_only** |
| Access through the fixed-address-0x67 global | Original type and read/write widths **documented_only** |

An explicitly typed pointer access supplies width evidence. An undeclared global symbol does not. A four-byte receiving value does not prove a four-byte global read; a narrowing conversion on an assignment’s right-hand side does not prove a one-byte global write.

This distinction also applies to the other undeclared fixed-address globals and to the stored publication-base source.

Arithmetic consequences below assume a 32-bit bitvector model: additions, multiplication, and left shifts retain the low 32 bits, including address calculations modulo \(2^{32}\). This is a conditional model, not proof of signed-overflow semantics.

Full-width shifts of 64-bit results remain distinct from shifts of their low words. Right shifts by 34, 36, and 44 use information outside the low word.

Byte order, alignment requirements, signed right-shift interpretation, out-of-range signed conversions, and oversized variable-shift behavior are **documented_only**.

### Preconditions

Reaching all represented effects requires executable indirect targets, returning dependencies, meaningful entry and call-associated state, and valid storage for every access at its applicable width.

Loaded address-bearing values must identify accessible storage when dereferenced. Low-address accesses are represented; ordinary hosted-process memory mappings cannot be assumed.

No explicit bounds checks, null checks, validation, or precondition-enforcement mechanism is visible.

## Behavior

### Indirect preparation

Preparation is a long, straight-line sequence of indirect calls. No explicit loop or conditional branch is represented.

The first three calls have no explicit arguments. The third produces a word whose low 24 bits contribute to retained derived values. The next call receives that original word shifted left by eight and an explicitly zero second argument.

Later arguments combine masked fields, low-word shifts, upper-word extractions from 64-bit results, retained earlier results, explicit zeros, and call-associated register values. Field boundaries include 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits, together with a single-bit selection. Masking and shifting order matters.

Some quantities initialized to zero remain zero through subsequent unsigned shifts. Zero arguments and discarded primary results do not establish effect-free calls.

Unknown callees may change globals, external state, register-associated outputs, and resource lifetime. Retaining a represented value across a call is not equivalent to reloading its original storage.

The complete preparation-call enumeration and register-level contracts are **documented_only** here.

### Values entering the direct-mutation phase

The following names describe value relationships, not object types:

| Name | Relationship |
|---|---|
| Cleared base | A returned word multiplied by \(2^{25}\) |
| Scaled byte base | A separately retained returned low word shifted left by 25 |
| Small component | A returned word shifted left by eight, masked to 15 bits, then shifted right by six |
| Small doubled base | Twice the small component |
| Retained shifted word | An earlier returned word shifted left by eight |

Under the bitvector model, the small component ranges from 0 through 508 in multiples of four. Its doubled base ranges from 0 through 1016 in multiples of eight.

The cleared base and scaled byte base each have their low 25 bits clear. They need not be equal. Their low bytes are zero.

### Initial mutations and retained zero

After preparation, no further ordinary dependency call appears before the final transfer.

The last 64-bit result’s upper word selects a destination at offset 0x14 for a 32-bit store of the scaled byte base. An explicit byte store at scaled-byte-base offset 9 then writes the upper word’s low byte.

A separate destination, formed from the last result’s low word multiplied by 256 plus 0x54, receives the cleared base through a 32-bit store. The earlier offset-9 byte destination is then written again with the scaled byte base’s low byte, which is zero under the stated model.

The cleared-base offset-0x14 word is cleared. An explicit byte load captures cleared-base offset 5. The small-doubled-base offset-0x14 word is cleared, and the captured byte is zero-extended into a 32-bit store at cleared-base offset 0x34. The cleared-base offset-0x14 word is then read.

Under ordinary memory semantics without external mutation, this read returns zero even when the computed regions alias. The intervening potentially overlapping small-base store writes only zeros. Cleared-base offsets 0x34–0x37 cannot overlap its offsets 0x14–0x17, including under modular addressing.

This zero is retained. Another small-doubled-base offset-0x14 clear follows, then two separate byte stores of the retained zero at small-doubled-base offset 0x15.

### Fixed-address-5 capture and early linked updates

The routine next evaluates the global associated with fixed address 5 and retains its conversion to a 32-bit unsigned value. Call this the **fixed-5 capture**.

Its original type and underlying access width are **documented_only**. The conversion does not establish an 8-bit read, zero-extension from a byte, or a range of 0–255.

The established order is:

1. Retain the unsigned conversion of the fixed-address-5 global.
2. Assign the small doubled base narrowed to eight bits to the global associated with fixed address 1.
3. Perform an explicit byte store at fixed-5-capture offset 0x15, using the small component’s low byte.

The address-1 global’s write width is unknown without its declaration. Neither that assignment nor subsequent writes refresh the fixed-5 capture.

Cleared-base offset 0x11 next receives the retained shifted word’s low byte. The retained zero selects an explicit 32-bit store at fixed address 0x54, writing the retained shifted word. Cleared-base offset 0x11 is then cleared through a byte store.

Only afterward does an explicit 32-bit read occur at fixed-5-capture offset 0x54. That slot is then replaced with the retained zero. Call the loaded word the **captured link**.

This read observes preceding overlapping writes. If the fixed-5 capture equals zero, its slot is fixed address 0x54. A capture outside 0–255 remains possible and is not implicitly reduced to a byte.

The next phase publishes the small component at small-doubled-base offset 0x34, captures a linked base from cleared-base offset 0x74, and performs linked offset-0x54 updates. These include a self-referential update selected through small-doubled-base offset 0x74.

Captured-link offset 0x24 receives the captured link itself twice. Byte copies to the other linked base’s offset 9 are also repeated.

Later, a distinct assignment to the undeclared fixed-address-0x54 global supplies twice the captured link. Its write width is **documented_only**. This assignment follows a 32-bit store of twice the cleared base at small-doubled-base offset 0x14 and precedes two replacements of that word with the captured link.

Two byte writes at small-doubled-base offset 0x15 use the low byte of four times the captured link. An assignment to the fixed-address-0x15 global follows, supplying the small doubled base narrowed to eight bits; the global’s write width is unknown.

### Further computed relationships

Four times the captured link becomes a recurring region; eight times the captured link supplies additional stored values.

The represented phase includes:

- Explicit 32-bit reads at offsets 4, 0x64, and 0x74.
- Explicit byte reads at offset 5.
- Self-referential 32-bit stores at offsets 0x14, 0x24, and 0x54.
- Offset-0x44 word replacements using doubled loaded words and later zero-extended bytes.
- Repeated byte stores at offsets 9, 0x0D, and 0x15.
- Repeated replacements of offset-0x14 and offset-0x54 words.

Here, unlike the fixed-address-5 global evaluation, explicitly typed byte loads do establish values from 0 through 255. Such a value selects a base for an offset-0x74 word read.

A loaded base’s offset-5 byte is read twice with intervening computed writes. The later read is not reuse of the earlier capture. Its subsequent offset-0x74 word read supplies the **later link**. Twice that link is the **terminal linked base**; four times it is retained separately.

All computed regions may overlap. Offsets do not establish complete layouts or disjoint objects. Linked-state maintenance is **[INFERENCE]**, not an established list, tree, membership, or ownership invariant.

### Constants and repeated publication

The later link supplies three explicitly typed stores of 0x3A: an 8-bit store at four times the link, a 16-bit store at eight times the link, and a 32-bit store at offset 0x20 from four times the link.

The **subtraction-derived value** is four times the captured link minus decimal 150. The **working base** is four times that value.

Working-base offset 0x20 receives four ordered 32-bit writes: 0x20, 0x2F, a freshly loaded working-base offset-4 byte promoted to a word, and 0x20 again. The byte load occurs after the 0x2F write.

The routine captures a separately stored value into its represented 32-bit **publication base**, then assigns 0x20 to the fixed-address-0x60 global. Neither global’s underlying access width is established by a supplied declaration.

Each publication group has four ordered, explicitly typed stores:

1. A computed offset-0x54 word receives four times the later link.
2. Publication-base offset 0x19 receives the working base’s low byte.
3. Working-base offset 0x11 receives the publication base’s low byte.
4. Publication-base offset 0x34 receives the group’s scaled source as a word.

The first group uses eight times the captured link for its destination base and final stored source. Subsequent groups use eight times the subtraction-derived value.

The publication base and byte sources are retained, not reloaded between groups. Aliasing does not refresh them.

The groups are explicitly repeated, not represented as a data-dependent loop. Their exact multiplicity is **documented_only** in this contract. A single final-state publication cannot replace their ordered write trace.

### Interleaved final captures

After publication:

1. The fixed-address-0xA9 global is evaluated into a retained four-byte value.
2. An explicit 32-bit load captures offset 0x74 of four times the later link.
3. The fixed-address-0x3A global receives a character-derived expression based on eight times the subtraction-derived value plus 0x30.
4. An explicit 32-bit load captures terminal-linked-base offset 0x14.
5. An explicit 32-bit load captures working-base offset 4.

The 0xA9 global’s original type and access width remain unknown. The retained value’s four-byte width does not prove a word read.

Likewise, the 0x3A assignment’s actual write width is unknown. Under the low-bit arithmetic model, the supplied expression’s low eight bits correspond to eight times the subtraction-derived value plus 0x30; its complete assignment conversion requires the missing type information.

The 0x3A assignment precedes both latter explicit word captures. If its actual write footprint overlaps either word, that capture observes the resulting contents under ordinary memory semantics. The earlier captures are not refreshed.

The terminal-linked-base offset-0x14 capture becomes the final transfer’s third argument.

Following these captures, explicit byte stores update terminal-linked-base offset 0x0D and working-base offsets 8, 0x0D, and 9. Offset 8 receives 0x6C. Terminal-linked-base offset 0x54 then receives its own base through a word store.

### Global reloads and terminal transfer

The fixed-address-0x67 global receives the retained 0xA9-derived value narrowed to eight bits. This establishes the supplied assignment value, not the global’s write width or resulting full stored value.

Three subsequent evaluations of the 0x67 global occur:

- After a word read at terminal-linked-base offset 0x44, one supplies an assignment to the fixed-address-0x21 global.
- After intervening computed updates, another supplies an explicitly typed byte store at working-base offset 9.
- Further stores and a working-base offset-0x54 word read precede the third, which supplies another byte store at working-base offset 9.

The 0x67 evaluations’ widths and original value ranges are **documented_only**. The two explicit destination stores retain eight bits after conversion. The 0x21 global’s assignment conversion and write width are also unknown.

Each evaluation uses the then-current global value, not a cached earlier evaluation.

Other established ordering includes:

- Working-base offset 0x10 receives a byte before receiving a word loaded from offset 0x40.
- Publication-base offset 0x54 receives a loaded word before receiving the working base.
- Publication-base offset 0x74 receives the retained working-base offset-4 capture.
- Terminal-linked-base offset 0x54 receives the retained offset-0x14 capture after its self-referential store.
- Working-base offset 9 is later overwritten with the loaded offset-0x54 link’s low byte.

Terminal-linked-base offset 1 receives a byte derived from a signed-looking word shifted right by the working base’s low eight bits. Counts may exceed 31. Shift direction semantics and oversized-count rules remain **documented_only**; count masking is not assumed.

Terminal operations include a 16-bit store of 0x65 through twice a loaded address, an offset-0x11 byte store, a linked offset-0x54 word store of decimal 100, a late offset-0x74 word capture, another linked update, and a final word store through twice another loaded value.

The final transfer receives:

1. Decimal 114.
2. A retained word loaded through an offset-0x64 relationship.
3. The earlier terminal-linked-base offset-0x14 capture.
4. The late offset-0x74 capture.

These are retained arguments, not implied reloads after intervening writes.

## Side effects

The routine is not established to be pure, transactional, or idempotent. Effects include dependency calls, direct accesses, repeated stores, global evaluations and assignments, and the final transfer.

| Fixed address | Established event; width qualification |
|---|---|
| 1 | Assignment after the fixed-5 capture; global write width unknown |
| 5 | Retained unsigned conversion of a global; original type and read width unknown |
| 0x15 | Later global assignment; write width unknown |
| 0x21 | Assignment supplied by a fresh 0x67 evaluation; global widths unknown |
| 0x3A | Assignment between final captures; write width unknown |
| 0x54 | Early explicit 32-bit store; later separate global assignment of unknown width |
| 0x60 | Global assignment before publication groups; write width unknown |
| 0x67 | Global assignment followed by three evaluations; access widths unknown |
| 0xA9 | Global evaluation retained in four-byte storage; read width unknown |

Computed accesses may coincide with these locations. The table does not establish separate objects.

Faults or non-returning dependencies may prevent subsequent effects. No rollback, recovery, cleanup path, or error result is shown.

Direct operations establish no allocation, release, reference counting, or ownership transfer. Unknown dependencies may affect ownership and lifetime. Global preservation and continued memory validity cannot be assumed.

## Dependencies

F-5cc301eff97d is the only supplied opaque function identity. No opaque identities are available for its unresolved indirect dependencies.

The first target depends on entry control state. Many later targets derive from represented code-location values using a fixed displacement. This does not identify a library API.

Target identities, calling conventions, register preservation, secondary outputs, global mutation, ownership effects, error signaling, and non-returning behavior remain **documented_only**.

## Acceptance examples

These are conditional static consequences, not executed tests.

### Retained unsigned global conversion

If the fixed-address-5 global converts to unsigned value \(A\), the identified offset-0x15 store and offset-0x54 read/replacement use \(A\), even if that global changes later.

No condition restricts \(A\) to 0–255. Its underlying read width is unresolved.

### Early zero-base alias

If the fixed-5 capture equals zero, successful ordinary-memory execution performs the explicit fixed-address-0x54 word store before reading that slot through the retained zero base.

The read observes preceding overlapping writes and is then replaced with zero. The later 0x54 global assignment is distinct and has an unresolved write width.

### Assignment affecting a final capture

If the resolved write footprint of the 0x3A global assignment overlaps terminal-linked-base offset 0x14, the subsequent word capture reflects that assignment according to the applicable layout and byte order.

The previously retained 0xA9-derived value and preceding offset-0x74 capture remain unchanged as retained values.

### Cleared-word invariant

With ordinary memory, successful accesses, and no external mutation, the initial cleared-base offset-0x14 read returns zero, including overlapping small-base zero stores.

### Range and narrowing

Under 32-bit bitvector arithmetic, the small component is a multiple of four from 0 through 508, and its doubled base is a multiple of eight from 0 through 1016. The second explicit scaled-byte-base offset-9 store writes zero.

These ranges do not constrain the undeclared fixed-address-5 global.

### Fresh global evaluations

If intervening writes change the 0x67 global’s value, a later evaluation uses the changed value. An explicit byte destination receives that evaluation converted to eight bits.

This does not establish that the global evaluation itself is a byte read or that the earlier global assignment wrote only one byte.

### Interrupted execution

If a dependency faults or does not return, subsequent represented effects need not occur. No rollback or cleanup guarantee follows.

## Uncertainties

The following remain **documented_only**:

- Application purpose, complete layouts, and executable fidelity.
- Undeclared globals’ types, access widths, signedness, and assignment conversions.
- Complete dependency and preparation-call contracts.
- Signed overflow, signed conversions, shifting, and oversized-count behavior.
- Byte order, alignment, memory mappings, and alias relationships.
- Exact publication multiplicity in this contract.
- Device-memory semantics, synchronization, concurrency, interrupts, and external mutation.
- Ownership, resource lifetime, and final-transfer return behavior.

These unknowns do not erase established evaluation order or authorize replacing retained captures with reloads.

## Evidence

The basis is the supplied static representation’s explicit pointer-access types, declared retained-value widths, masks, shifts, scaling, call order, repeated stores, global evaluations, and final argument construction.

Explicit byte-pointer loads support byte-range and zero-extension claims. The fixed-address-5 unsigned conversion does not independently support either claim. Four-byte retention of the 0xA9 global does not establish its read width. Narrowing an assignment source for the 0x67 global does not establish its write width, and later byte destinations do not establish that global’s read width.

Comments, prior prose, symbol naming, and diagnostic annotations do not independently establish executable behavior. No dependency bodies, global declarations, runtime traces, memory maps, or calling-convention documentation were supplied.

No runtime tests have been performed.
