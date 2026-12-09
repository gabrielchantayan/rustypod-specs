<!-- Trusted provenance: F-6ae90362efdd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6ae90362efdd

## Purpose

F-6ae90362efdd accepts one opaque 32-bit value, makes an ordered sequence of indirect dependency invocations, modifies fixed and computed memory locations, and reaches a final indirect invocation with four arguments.

No application-level purpose is established. Character-like constants do not establish text processing, formatting, serialization, or any encoding.

This contract distinguishes:

- **Established static evidence:** operations, access widths, ordering, and captured-value dependencies visible in the supplied representation.
- **[INFERENCE]:** interpretations not required by those operations.
- **documented_only:** behavior that the supplied material does not resolve.

Every effect is conditional on execution reaching it. The representation does not establish accessible addresses, returning dependencies, or successful completion.

## Interface

### Explicit input

The sole explicit input contains 32 bits. Its signedness, meaning, encoding, and valid domain are unspecified. The first dependency invocation receives those same bits without represented validation.

The input is not established to designate memory. No input-buffer layout, size, nullability rule, or ownership transfer can therefore be specified.

### Implicit inputs

Behavior also depends on incoming control state, indirect targets, dependency results, secondary register-derived values, fixed storage, and computed memory contents.

Some dependency results are represented as 32-bit values; others provide a 64-bit value with lower and upper 32-bit components. The convention producing secondary values is unresolved.

The explicit input alone does not determine the access trace or terminal arguments.

### Output and completion

No explicit return value, status flag, output object, or output length is represented.

The final invocation has four represented arguments. A return follows it in the representation, but the target’s return behavior remains **documented_only**.

Execution requires executable targets and permitted memory accesses at every reached address and width. Alignment, address arithmetic, and relevant integer operations must have defined environmental behavior. These are execution preconditions, not checks performed by the function.

No checked failure path, rollback, or recovery is established. Earlier effects may remain observable when a later access faults or a dependency does not return.

## Behavior

### Dependency invocation phase

The opening phase is a long, straight-line sequence of indirect invocations. No explicit conditional branch, bounded traversal, input-size validation, or early error return is represented.

The first invocation receives the input. The next has no represented explicit arguments. A subsequent invocation supplies a paired result whose consumer receives the lower component shifted left by eight and the upper component shifted left by nine.

Later consumers receive combinations of result components, retained earlier values, masks, shifts, explicit zeros, and secondary register-derived values. Some argument positions receive identical transformed values. Other consumers depend on results retained across intervening invocations.

An invocation with no represented arguments may consume implicit state. An apparently unused result does not make its producing invocation dispensable: memory effects, global effects, ownership behavior, and control effects remain unresolved.

### Widths, conversions, and arithmetic

A byte, halfword, and word mean 8, 16, and 32 bits respectively. Paired results contain 64 represented bits.

Whole-result logical right shifts by 34, 36, and 44 operate on the 64-bit value. They must not be interpreted as shifts of its lower word. Other transformations include left shifts reaching 31 bits, field masks, and address scaling by two, four, eight, 256, and 33,554,432.

Where this contract gives numerical address or scaling examples, it assumes **32-bit bit-vector arithmetic**: low 32 bits are retained after addition, subtraction, multiplication, and left shift. Signed-looking operations do not independently establish portable signed-overflow semantics.

Conversion order matters:

- A 32-bit left shift by eight followed by a logical right shift by eight retains only the original low 24 bits.
- Explicit byte and halfword stores retain eight and 16 bits.
- Unsigned byte reads used as words are zero-extended.
- The assignment to fixed storage at **0x3A** converts the adjusted anchor to **plain char before** multiplication and addition. The converted value undergoes integer promotion; multiplication by eight and addition of 0x30 occur afterward. No explicit conversion of the completed expression to eight bits is represented.

Plain-char signedness, conversion of values outside its representable range, and conversion to the undeclared 0x3A destination remain **documented_only**. An eight-bit destination can make the stored result the low eight bits under ordinary narrowing semantics; that is conditional, not an established destination width.

A late right shift uses a signed-looking word and a count obtained from an address value’s low byte. Counts can exceed 31. Signed fill and excessive-count behavior are unresolved; modulo-32 count reduction must not be assumed.

### Captured bases

The following labels describe captured values, not declared objects or private identifiers:

| Label | Definition |
|---|---|
| High base | Upper component of the last paired result before direct memory accesses |
| Low base | Lower component of that result multiplied by 256 |
| Shifted base | An earlier retained result shifted left by 25 |
| Scaled base | Another retained result multiplied by 33,554,432 |
| Small index | A retained result shifted left by eight, masked to 15 bits, then logically shifted right by six |
| Small base | Twice the small index |
| Retained word | A separate retained result shifted left by eight |

Under the stated bit-vector interpretation, the small index is a multiple of four from 0 through 508. The small base is a multiple of eight from 0 through 1016. These bounds establish no memory accessibility.

### Opening memory effects and zero capture

The opening accesses preserve the following order:

1. A word containing the shifted base is stored at high-base offset 0x14.
2. The high base’s low byte is stored at shifted-base offset 0x09.
3. A word containing the scaled base is stored at low-base offset 0x54.
4. Shifted-base offset 0x09 is overwritten with the shifted base’s low byte.
5. A word zero is stored at scaled-base offset 0x14.
6. A byte is captured from scaled-base offset 0x05.
7. A word zero is stored at small-base offset 0x14.
8. The captured byte, zero-extended, is stored as a word at scaled-base offset 0x34.
9. The word at scaled-base offset 0x14 is captured as the **opening captured word**.

Under ordinary byte-addressed storage, 32-bit bit-vector addresses, and no external modification, **the opening captured word is zero**. The intervening small-base store writes only zero, including if it overlaps the capture location. The other intervening word store is separated from that location by 0x20 and cannot overlap it, including across modular address wrapping.

Special device semantics, external modification, or distinct numerical addresses aliasing backing storage could invalidate this conclusion. Ordinary overlap among the represented writes does not.

Another word-zero store at small-base offset 0x14 follows the capture. Two byte stores at small-base offset 0x15 then receive the opening captured word’s low byte. Both receive zero under the same conditions.

### Early fixed storage and anchor capture

Fixed storage at **0x05** is next captured into a 32-bit unsigned base. Only afterward does fixed storage at **0x01** receive the small base explicitly reduced to eight bits.

The captured 0x05-derived base supplies a byte destination at offset 0x15, receiving the small index’s low byte. It later supplies a word-read destination at offset 0x54; the base is not reloaded between these uses.

Before that word read, scaled-base offset 0x11 receives the retained word’s low byte, a word containing the retained word is stored through the opening captured word at offset 0x54, and scaled-base offset 0x11 receives zero.

Under the ordinary-storage zero conclusion, the middle event is a **32-bit store at address 0x54**, carrying the retained word. Its value need not be zero. Later modification of the opening capture’s former storage does not change the retained capture.

The word read through the captured 0x05-derived base at offset 0x54 becomes the **anchor**. That location is then overwritten with the opening captured word.

Subsequent effects include linked word accesses, repeated stores of the anchor, and partial-byte overwrites. A computed word store at small-base offset 0x14 precedes the fixed-storage assignment at **0x54** of twice the anchor. Two more word stores of the anchor at small-base offset 0x14 follow that assignment. Two byte stores at small-base offset 0x15 then carry the low byte of four times the anchor. Fixed storage at **0x15** receives the small base reduced to eight bits only afterward.

The earlier explicit word store at address 0x54 and the later assignment to undeclared fixed storage at 0x54 are distinct events. The latter access width is unresolved.

### Linked memory and derived values

The middle region uses word reads at offsets including 0x04, 0x44, 0x54, 0x64, and 0x74 to obtain further bases. Unsigned byte reads at offset 0x05 also select bases for offset-0x74 word reads. Separate reads remain separate events even when numerical addresses coincide.

This region writes anchor-derived values through several bases, including:

- The anchor at its own offset 0x24, twice.
- Four times the anchor through small-base offset 0x34 and other computed destinations.
- Eight times the anchor through linked destinations.
- Captured low bytes at offsets 0x09, 0x0D, and 0x15.

Some word reads serve both destination selection and stored-value selection. No disjointness or snapshot assumption permits replacing all reads from a numerical location with one cached value.

For the remaining behavior:

| Label | Definition |
|---|---|
| Linked value | Word from the later byte-selected offset-0x74 read |
| Doubled linked base | Twice the linked value |
| Adjusted anchor | Four times the anchor minus 0x96 |
| Derived base | Four times the adjusted anchor |
| Captured global base | Value captured from fixed storage at 0x087FBBBC |

Before the global-base capture, the function stores 0x3A as a byte at four times the linked value, as a halfword at eight times that value, and as a word at four-times-linked-value offset 0x20.

Derived-base offset 0x20 receives successive words: 0x20, 0x2F, a zero-extended byte captured from derived-base offset 0x04, and 0x20. The byte capture occurs after the 0x2F store and before its replacement.

The global base is captured before fixed storage at **0x60** receives 0x20. Later uses retain that captured base.

### Repeated access region

The repeated region retains the global base, the derived base’s low byte, and the global base’s low byte.

Its opening group stores, in order:

- A word containing four times the linked value at eight-times-anchor offset 0x54.
- The derived base’s low byte at captured-global-base offset 0x19.
- The captured global base’s low byte at derived-base offset 0x11.
- A word containing eight times the anchor at captured-global-base offset 0x34.

Subsequent literal groups use eight times the **adjusted anchor** for the first destination base and final word value. Their captured byte values remain unchanged.

These are repeated represented accesses, not an established count-controlled traversal. Equal values or apparently redundant final contents do not authorize eliminating or reordering stores. Aliasing and special access semantics can make each event observable.

### Late fixed-storage assignment and captures

After the repeated region, fixed storage at **0xA9** is captured as a 32-bit value, the **late captured value**. A word at four-times-linked-value offset 0x74 is captured next.

Fixed storage at **0x3A** then receives the expression formed by:

- Converting the adjusted anchor to plain char.
- Promoting that converted value for arithmetic.
- Multiplying by eight and adding 0x30.
- Applying whatever destination conversion the undeclared fixed storage requires.

The assignment is therefore not unconditionally an eight-bit result. For anchor 0x2E, the adjusted anchor is 0x22 and the promoted expression is **0x140**. A destination retaining that value differs from an eight-bit destination storing 0x40.

This fixed-storage write precedes captures at doubled-linked-base offset 0x14 and derived-base offset 0x04. Its unresolved width can consequently matter to subsequent reads if their storage overlaps it.

Before fixed storage at 0x67 is updated, the function also writes captured bytes at doubled-linked-base offset 0x0D and derived-base offsets 0x0D and 0x09, writes byte 0x6C at derived-base offset 0x08, and stores the doubled linked base as a word at its offset 0x54.

### Fixed-storage reloads and final effects

Fixed storage at **0x67** receives the late captured value explicitly reduced to eight bits. Three later reads of that fixed storage are distinct:

| Position | Consumer |
|---|---|
| After the word capture at doubled-linked-base offset 0x44 | Assignment to fixed storage at 0x21 |
| After additional accesses, including a word store at captured-global-base offset 0x44 | Byte store at derived-base offset 0x09 |
| After a byte store at doubled-linked-base offset 0x09, a word store of the late captured value at derived-base offset 0x44, and a word read at derived-base offset 0x54 | Another byte store at derived-base offset 0x09 |

The 0x21 assignment uses a fresh read, not an unconditional copy of the original 0xA9 capture. Intervening writes may affect each reload independently.

The late path also:

- Stores the low byte of the doubled-linked-base offset-0x44 capture at derived-base offset 0x10.
- Stores that captured word, then the derived base, at captured-global-base offset 0x54.
- Writes a byte at doubled-linked-base offset 0x01 using the unresolved signed-looking shift.
- Captures a word at derived-base offset 0x40 and later stores it at offset 0x10.
- Stores the earlier derived-base offset-0x04 capture at captured-global-base offset 0x74.
- Stores the doubled linked base at captured-global-base offset 0x44.

After the last 0x67 reload, the earlier four-times-linked-value offset-0x74 capture supplies low-byte stores through later bases. The retained doubled-linked-base offset-0x14 capture is stored at doubled-linked-base offset 0x54.

A word is captured at derived-base offset 0x14. Derived-base offset 0x09 later receives the low byte of the base loaded from offset 0x54; offset 0x44 receives that loaded base as a word.

A word read at doubled-linked-base offset 0x04 selects the **terminal selected base**. A halfword 0x65 is stored at twice that base before its offset-0x64 word is captured. Later accesses include a byte store using the derived-base offset-0x14 capture, a word store of decimal 100, and a capture at terminal-selected-base offset 0x74.

A further word read occurs at doubled-linked-base offset 0x64. Final linked writes use this new capture and the earlier terminal-selected-base offset-0x64 capture, including a word store at twice the latter value.

The terminal invocation receives:

1. The 32-bit constant 0x72.
2. The retained word from terminal-selected-base offset 0x64.
3. The earlier retained word from doubled-linked-base offset 0x14.
4. The retained word from terminal-selected-base offset 0x74.

These arguments are captured values, not fresh terminal reads.

## Side effects

Observable effects include indirect invocations, fixed-storage accesses, computed reads and writes, partial overwrites, repeated stores, and the terminal invocation.

Explicit computed accesses include 8-bit, 16-bit, and 32-bit widths. Their address forms and offsets describe access locations, not validated object layouts, allocation sizes, or pointer ranges.

Fixed-storage declarations are absent. Neither capture into a 32-bit value nor explicit reduction of an assigned expression establishes a fixed destination’s physical access width. In particular, the 0x3A assignment has an early plain-char conversion but no explicit final eight-bit reduction.

No general disjointness guarantee exists. Reads observe storage at their own positions after preceding effects. Endianness affects partial overlaps; the ordinary-storage opening zero-capture conclusion does not depend on endianness.

No synchronization, atomicity, rollback, or thread-safety guarantee is established. No explicit allocation or release operation is identifiable. Dependency ownership effects remain unresolved.

## Dependencies

F-6ae90362efdd is the only supplied mapped opaque function ID. No opaque IDs are supplied for the other targets; their identities remain **documented_only**, rather than being invented.

Unresolved dependencies include the entry target, intermediate result producers and consumers, and the terminal target.

For each, calling convention, complete implicit inputs, result convention, global effects, allocation or release behavior, ownership transfer, error signaling, and return behavior remain **documented_only**.

No dependency is assumed pure, global-preserving, memory-preserving, or ownership-neutral.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Input and arithmetic

For input 0x89ABCDEF, the first reached invocation receives those same 32 bits.

For the early paired result with lower component 0x12345678 and upper component 3, bit-vector preparation produces 0x34567800 and 0x00000600.

Under 32-bit bit-vector arithmetic, shifting 0xAB123456 left by eight and then logically right by eight produces 0x00123456.

A small-index producer result of 0x7F produces small index 508 and small base 1016. Accessibility remains a separate precondition.

### Opening zero and retained bases

Under ordinary storage, defined bit-vector addresses, permitted accesses, and no external modification, the opening captured word is zero even if the small-base zero store overlaps it.

A byte capture of 0xA5 produces word 0x000000A5 at scaled-base offset 0x34, not a nonzero opening capture. The later retained-word store through the opening capture addresses 0x54.

If fixed storage at 0x05 supplies 0x2000, its later captured-base word read addresses 0x2054 even if intervening writes change fixed storage at 0x05.

### Plain-char conversion and destination width

For anchor 0x2E, adjusted anchor 0x22 is representable with either signed or unsigned eight-bit plain char. Promotion followed by multiplication and addition produces 0x140.

- If the 0x3A destination can retain 0x140 without narrowing, the assignment retains 0x140.
- If it is eight bits with ordinary low-bit narrowing, the stored value is 0x40.
- Without its declaration, neither physical store width nor final stored value is established.

For adjusted-anchor values outside signed plain-char range, plain-char conversion semantics must additionally be supplied. Final-expression masking is not an equivalent unconditional specification.

### Reloads and completion

If the 0xA9 capture is 0x123456AB, the initial 0x67 assignment receives byte-reduced value 0xAB. Later reloads may differ after overlapping writes; the retained 32-bit capture remains unchanged.

An inaccessible write may stop execution after earlier effects without rollback. Reaching the terminal invocation establishes first argument 0x72, not successful completion.

## Uncertainties

The following remain **documented_only**:

- Application semantics, valid input domain, and runtime reachability.
- Accuracy of represented invocation boundaries and dependency conventions.
- Dependency identities, effects, and ownership contracts.
- Fixed-storage declarations, access widths, and destination conversions.
- Plain-char signedness and out-of-range conversion behavior.
- Address validity, alignment, endianness, and backing-storage aliases.
- Signed overflow, signed right-shift fill, and excessive-count shifts.
- Device-memory behavior and external modification.
- Terminal target behavior and normal return.

Environmental uncertainty must not replace a represented cause. Ordinary overlapping zero writes do not explain a nonzero opening capture. Likewise, an early plain-char conversion does not establish an eight-bit completed expression.

[INFERENCE]: Unusual indirect targets, secondary values, low addresses, and extensive literal repetition may indicate limitations of the supplied representation. They do not establish an alternative higher-level algorithm.

## Evidence

The supplied static representation is the evidence for the explicit input width, computed-access widths, capture positions, access ordering, retained values, and terminal argument preparation. Prior prose, feedback, and embedded comments are not independent proof.

The opening zero-capture conclusion follows conditionally from a preceding word-zero store, an intervening zero-only overlapping candidate, and a disjoint intervening word destination.

The 0x3A expression places plain-char conversion before multiplication and addition. Its destination declaration is absent. This supports promoted arithmetic and a conditional destination conversion, not unconditional final eight-bit truncation.

No tools, independent implementation access, or runtime tests have been used. Acceptance examples describe conditional consequences of static evidence, not observed executions.
