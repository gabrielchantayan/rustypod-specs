<!-- Trusted provenance: F-271a97cdcca6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-271a97cdcca6

## Purpose

F-271a97cdcca6 performs an unconditional sequence of unresolved dependency invocations, uses retained dependency results to address and modify memory, and ends with an unresolved indirect transfer.

No application-level purpose is established. Address chaining, self-references, and character-valued constants do not establish a collection-management or text-construction operation.

The observable contract includes invocation order, retained values, access widths where explicitly represented, repeated accesses, and load-before-overwrite relationships. Matching final memory contents alone is insufficient.

## Interface

### Inputs and execution context

The represented interface accepts two explicit 32-bit values. Their signedness and semantic types are unspecified. Their bit patterns are forwarded unchanged as the first two represented arguments to F-U001.

Execution also depends on:

- An incoming 32-bit register value.
- Incoming control-flow context used to select F-U001.
- Primary, aggregate, and secondary-register dependency outputs.
- Dynamically addressed storage and named fixed-location globals.
- An unresolved terminal transfer target.

These requirements exceed the two explicit parameters; a complete portable calling convention is not established.

### Outputs and completion

No explicit result value or status code is represented. Outputs consist of dependency effects, direct memory mutations, and the terminal transfer to F-U003.

An ordinary return is represented after that transfer. Whether F-U003 returns, and whether the original caller subsequently resumes, remain **documented_only**.

### Preconditions and failure

Every reached dependency target and memory access must be executable or accessible as appropriate. Explicitly sized accesses require storage valid for the represented width and the target’s alignment rules. Requirements for named globals additionally depend on their missing declarations.

No null, bounds, accessibility, or dependency-success checks are visible. There is no established error code, rollback, cleanup, or recovery protocol. Faults and non-returning dependencies may leave partial effects.

## Behavior

### Widths and arithmetic

Explicit byte, halfword, word, and aggregate quantities have widths of 8, 16, 32, and 64 bits respectively. Explicit byte loads used numerically are unsigned and therefore produce values in 0–255. Explicit byte and halfword destinations retain the corresponding low-order bits.

For address calculations and numerical examples, this contract uses a **conditional 32-bit bit-vector model**: arithmetic retains the low 32 bits. This model does not resolve signed-overflow rules, signed shifts, address conversion, or excessive shift counts on the actual target.

Aggregate low and high words are distinct 32-bit components. Unsigned shifts of a complete aggregate by 36 or 44 extract 28-bit or 20-bit fields; they are not shifts of its low word.

**Named-global storage widths are unknown.** A conversion applied to a global’s value establishes the converted value’s width, not the underlying access width.

### Dependency processing

F-U001 receives four represented arguments: the two explicit inputs, followed by two copies of the incoming register value shifted left by 22.

All subsequent dependency processing precedes the direct-memory phase. F-U002 denotes the unresolved dependency family, not necessarily one implementation. Invocations with no represented arguments are interspersed with invocations carrying up to four represented arguments. “No represented arguments” does not mean no implicit register inputs or effects.

The dependency processing has several distinct dataflow characteristics:

- **Initial propagation.** Primary results are repeatedly shifted before forwarding. Aggregate results supply both word components and extracted upper fields. The incoming shifted register value continues to influence later arguments after intervening invocations.
- **Field redistribution.** Retained values undergo masks and successive shifts, including restrictions to low 24-bit, 20-bit, 19-bit, and smaller fields. Intermediate 32-bit truncation matters: a left shift followed by a right shift does not generally recover the original field.
- **Cross-call retention.** Some aggregate fields and primary results remain consumers’ inputs despite intervening calls producing newer results. The most recent aggregate or primary result is therefore not a universal replacement for retained earlier output.
- **Secondary-register consumption.** Additional 32-bit values are forwarded independently of represented primary results. Their defining assignments and exact producer attribution are absent. A secondary value consumed later must not be replaced with a newer secondary value merely because that newer value was consumed first.
- **Zero-valued arguments.** Explicit zeros and values that become zero after truncation remain represented arguments to required invocations. They do not authorize eliminating calls.
- **Final preparation.** Late results establish a packed address, a scaled address precursor, a small selector, a shifted word, and a final aggregate used by the memory phase.

The final aggregate follows two further argumentless invocations after the last argument-bearing invocation; it comes from the second of those calls. No represented branch, loop, or success test conditionally selects the dependency sequence.

### Memory-phase quantities

The following names describe value roles, not allocated objects or valid record types:

| Quantity | Relationship |
|---|---|
| **Packed address** | Low word of a retained late aggregate shifted left by 25 |
| **Scaled precursor** | Retained late primary result |
| **Scaled base** | Scaled precursor multiplied by \(2^{25}\) |
| **Index** | A different late primary result shifted left by eight, masked with 0x7FFF, then logically shifted right by six |
| **Small base** | Twice Index |
| **Shifted word** | An earlier retained late primary result shifted left by eight |
| **Final aggregate** | Last retained 64-bit dependency result |

Under the conditional model, Index is a multiple of four between 0 and 508; Small base is a multiple of eight between 0 and 1016. Packed address is a multiple of \(2^{25}\).

Offsets below are byte offsets. Describing a value as a “base” establishes only its subsequent use in address calculations.

### Opening writes and link capture

The opening writes connect the final aggregate to Packed address and Scaled base. The aggregate’s high word selects a word destination at offset 0x14 receiving Packed address. Next, Packed address plus nine receives the high word’s low byte. A word destination selected by 256 times the aggregate’s low word, at offset 0x54, receives Scaled base; Packed address plus nine is then overwritten with Packed address’s low byte.

Scaled base’s word at 0x14 is cleared before an explicit byte read at offset five. Small base’s word at 0x14 is then cleared, and the byte just read is zero-extended into a word at Scaled base plus 0x34. A word read at Scaled base plus 0x14 is retained as **Read-back word**. Small base’s word at 0x14 is cleared again, followed by two separate byte stores of Read-back word at Small base plus 0x15.

The global associated with fixed 0x05 is next read and converted to an unsigned 32-bit value, called **Global-derived base**. Neither a byte-sized source read nor byte-to-word zero extension is established. Fixed 0x01 is assigned Small base converted to an 8-bit quantity, with destination storage width unresolved. An explicit byte destination at Global-derived base plus 0x15 receives Index’s low byte.

Shifted word is then written as a byte at Scaled base plus 0x11 and as a word at Read-back word plus 0x54, before the former byte destination is cleared.

A word at Global-derived base plus 0x54 is captured as **Link word** before that same location receives Read-back word. Small base plus 0x34 receives Index as a word.

### Link-derived updates

A word read at Scaled base plus 0x74 supplies **Forward base**. Its word at 0x54 receives Scaled precursor shifted left by 26—not twice the unscaled precursor.

Two separate word reads at Small base plus 0x74 support another word store: one selects the destination base at offset 0x54, and the other supplies the value. Their relative evaluation order is unspecified; they are not one cached read.

Link word’s word at 0x24 receives Link word itself, and Forward base’s byte at nine receives Link word’s low byte. Forward base’s word at 0x54 then receives Shifted word. The self-reference and byte store are repeated.

Small base’s word at 0x14 next receives Scaled precursor shifted left by 26. The global at fixed 0x54 is assigned twice Link word; its storage width is unknown. Two consecutive word stores then place Link word at Small base plus 0x14.

Define **Quad link** as four times Link word and **Octal link** as eight times Link word. Two byte stores place Quad link’s low byte at Small base plus 0x15. Fixed 0x15 is assigned an 8-bit conversion of Small base, without establishing its storage width. Quad link’s word at 0x54 receives Shifted word, and Small base’s word at 0x34 receives Quad link.

A fresh word read at Small base plus 0x74, doubled, supplies **Pair base**. Quad link’s word at 0x54 then receives Quad link. Its byte at 0x15 receives Octal link’s low byte, before Link word’s word at 0x44 receives Pair base.

### Selection and re-selection

An explicit byte read at Quad link plus five selects a zero-extended base whose word at 0x74 becomes **First selection**. First selection’s word at 0x44 receives Pair base.

Quad link subsequently receives its own low byte at 0x15, First selection’s low byte at 0x0D, and its own full word at both 0x14 and 0x54. Its word at 0x64 supplies another base; that base receives First selection’s low byte at 0x0D and its own word at 0x14.

Quad link’s word at four supplies **Carrier base**. Pair base receives First selection’s low byte at nine and Octal link as a word at 0x44.

An explicit byte read at Carrier base plus five is retained across a byte store of Pair base at Quad link plus nine. The retained byte is then zero-extended into First selection’s word at 0x44. Quad link’s word at 0x14 receives Octal link; Pair base’s byte at 0x15 receives Carrier base’s low byte, and its word at 0x44 receives Quad link.

A fresh byte read at Carrier base plus five follows those mutations. Quad link’s byte at 0x15 then receives Octal link’s low byte, before the newly read byte selects a word at offset 0x74. Call that word **Selected word**. The two Carrier-base reads need not agree.

Quad link next receives Carrier base’s low byte at 0x15, Quad link as a word at 0x54, twice Selected word’s low byte at nine, and Octal link as a word at 0x14.

For the remaining phases:

- **Terminal base** is twice Selected word.
- **Constant base** is four times Selected word.
- **Adjusted quantity** is Quad link minus 150.
- **Adjusted base** is four times Adjusted quantity.

### Constants and repeated publication

The value 0x3A is stored successively as a byte at Constant base, a halfword at twice Constant base, and a word at Constant base plus 0x20.

Adjusted base’s word at 0x20 receives 0x20, then 0x2F, then a zero-extended explicit byte read from Adjusted base plus four, and finally 0x20 again.

A named global associated with fixed 0x087FBBBC supplies a value retained as 32-bit **Stored base**. Its underlying read width is unknown. Fixed 0x60 is then assigned 0x20, also with unknown storage width.

The repeated region comprises 64 four-store groups: an initial group and 63 subsequent groups. Every group orders a word store, two byte stores, and a final word store.

In the initial group, Octal link plus 0x54 receives Constant base. Stored base plus 0x19 receives Adjusted base’s low byte; Adjusted base plus 0x11 receives Stored base’s low byte; Stored base plus 0x34 receives Octal link.

The subsequent groups retain the middle byte destinations and values. Their first word destination is eight times Adjusted quantity plus 0x54, receiving Constant base; their final word at Stored base plus 0x34 receives eight times Adjusted quantity.

These are 256 represented stores. Their multiplicity and ordering remain significant even when destinations alias or repeated values are equal. The next represented direct access after the final group is the global read associated with fixed 0xA9.

### Terminal state and transfer

The fixed-0xA9 global supplies a value retained as a 32-bit **Retained fixed value**; its read width is unknown. Constant base’s word at 0x74 then supplies **Selected payload**.

Fixed 0x3A is assigned an expression formed by converting Adjusted quantity to a character-sized quantity, multiplying by eight, and adding 0x30. Character signedness and the global’s destination type affect the assigned value. Its low eight bits, under ordinary truncating conversion, correspond to eight times Adjusted quantity plus 0x30.

Words at Terminal base plus 0x14 and Adjusted base plus four are saved as **Saved terminal word** and **Saved adjusted word** before subsequent mutations.

Terminal base receives Adjusted base’s low byte at 0x0D. Adjusted base receives byte 0x6C at eight, then Stored base’s low byte at 0x0D and nine. Terminal base’s word at 0x54 receives Terminal base. Fixed 0x67 is then assigned an 8-bit conversion of Retained fixed value; this does not establish a byte-sized global store.

Terminal base’s word at 0x44 supplies **Shift source**. A fresh read of fixed 0x67 supplies an assignment to fixed 0x21; neither global’s access width or destination conversion is established. Adjusted base’s byte at 0x10 and Stored base’s word at 0x54 receive Shift source.

Terminal base’s byte at one receives Shift source right-shifted by Adjusted base’s low eight bits. The source is signed-looking and the count may exceed 31; target behavior remains **documented_only**. Stored base’s word at 0x54 is then overwritten with Adjusted base.

A fresh word from Adjusted base plus 0x40 is retained before Stored base’s word at 0x74 receives Saved adjusted word. The fresh word is stored at Adjusted base plus 0x10, overlapping the earlier byte destination. Stored base’s word at 0x44 receives Terminal base.

A second live read of fixed 0x67 supplies an explicit byte store at Adjusted base plus nine. Terminal base’s byte at nine receives Adjusted base’s low byte, and Adjusted base’s word at 0x44 receives Retained fixed value. A word read at Adjusted base plus 0x54 supplies **Destination link**, followed by a third live fixed-0x67 read supplying another byte store at Adjusted base plus nine.

Selected payload’s low byte is written at Destination link plus 0x0D. Terminal base’s word at 0x54 is restored from Saved terminal word. A fresh word at Adjusted base plus 0x14 is retained, after which Terminal base’s byte at 0x11 receives Selected payload’s low byte. Adjusted base receives Destination link’s low byte at nine and full word at 0x44.

Terminal base’s word at four supplies **Final base**. A halfword at twice Final base receives 0x0065. Final base’s word at 0x64 supplies **Final link**. Destination link’s byte at 0x11 receives the low byte of the fresh Adjusted-base-plus-0x14 read, and its word at 0x54 receives 100.

Final base’s word at 0x74 supplies **Final payload**. Terminal base’s word at 0x64 supplies **Final destination**. Terminal base’s byte at nine then receives Final base’s low byte. Final destination’s word at 0x54 receives Final link, and a word at twice Final link receives Final destination.

F-U003 receives four represented arguments, in order: **0x72, Final link, Saved terminal word, Final payload**.

## Side effects

Dynamic addresses may overlap each other and fixed-location globals. No object boundaries or disjointness guarantees are established. Explicit word stores can overlap earlier byte destinations; byte stores can modify previously cleared words.

All three later references to fixed 0x67 are live global reads. They cannot automatically reuse the originally assigned value. Their underlying access widths remain unknown; the second and third consumers are explicitly byte-sized destinations.

No allocation, release, ownership transfer, or resource-lifetime protocol is positively identified. Unknown dependencies must not be assumed to preserve globals, maintain memory validity, or own or release resources.

No endianness, atomicity, synchronization, or barrier guarantees are established.

## Dependencies

- **F-U001:** Initial unresolved invocation with four represented 32-bit arguments, selected using incoming control-flow context.
- **F-U002:** Documentary identifier for the subsequent unresolved dependency family. Represented calls expose primary results, 64-bit aggregates, and secondary-register values. Different calls may have different targets and implicit inputs.
- **F-U003:** Unresolved terminal transfer with four represented arguments.

Many intermediate targets are formed from retained code-location context plus 4094. This does not establish target identity, a dispatch-table architecture, execution mode, or a complete callee signature.

## Acceptance examples

These are conditional criteria, not executed tests.

1. **Input preservation.** An explicit input of 0xFFFFFFFF reaches its corresponding F-U001 argument unchanged.

2. **Initial scaling.** Under the conditional bit-vector model, incoming register value one produces trailing F-U001 arguments of 0x00400000; value 0x400 produces zeros. Zero-valued arguments do not remove the invocation.

3. **Aggregate fields.** Aggregate 0x123456789ABCDEF0 has low word 0x9ABCDEF0, high word 0x12345678, right-by-36 field 0x01234567, and right-by-44 field 0x00012345.

4. **Scaled versus unscaled arithmetic.** Scaled precursor three produces Scaled base 0x06000000 and left-by-26 store value 0x0C000000, not six.

5. **Established byte extension.** An explicit byte value 0xFE read at Scaled base plus five produces word 0x000000FE at Scaled base plus 0x34.

6. **Unknown global width.** The fixed-0x05 read does not justify requiring Global-derived base to lie in 0–255. If supporting declarations establish a signed source value of −1 and ordinary unsigned-32 conversion, the converted result is 0xFFFFFFFF.

7. **Retained link.** If Global-derived base plus 0x54 yields 0x11223344, Link word retains it after the same location receives Read-back word.

8. **Access multiplicity.** An access-recording environment observes all 64 four-store groups before the fixed-0xA9 global read, rather than only the final four stores.

9. **Live global consumption.** If a reached mutation changes fixed 0x67 before its second later read, that read supplies the explicit byte destination using the newly read value’s low eight bits. This criterion imposes no byte-sized global-read requirement.

10. **Saved argument.** Overwriting Saved terminal word’s original source location does not itself change F-U003’s third represented argument.

## Uncertainties

The following remain **documented_only**:

- Application meaning, semantic parameter types, complete ABI, and implicit inputs.
- Dependency identities, preservation rules, and secondary-output producer attribution.
- Global declarations and access widths at fixed 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, 0xA9, and 0x087FBBBC.
- Global signedness, promotions, destination conversions, and overlap extents.
- Ownership, allocation extents, valid layouts, address mappings, and alignment.
- Relative evaluation order of the two reads supporting the Small-base-plus-0x74 load-derived store.
- Signed arithmetic, character signedness, signed shifts, and excessive shift-count behavior.
- Fidelity of represented accesses and transfers to machine execution.
- F-U003’s identity, return behavior, and successful completion.

Address chaining suggests link-like manipulation, but that is inferred intent, not an established data-structure contract.

## Evidence

The supplied static representation establishes explicit parameter widths, unresolved invocation dependencies, aggregate extraction, retained cross-call dataflow, explicitly typed pointer-access widths, ordered mutations, repeated-store structure, and terminal argument provenance.

For named globals, it establishes references, assignments, value conversions, and ordering—not storage widths absent declarations. In particular, the fixed-0x05 conversion is not evidence of a byte load, and fixed-0x67 assignments and reloads are not evidence of byte-sized global accesses.

Prior prose, comments, and reviewer descriptions are not independent evidence of application semantics. No runtime tests, execution traces, dependency inspection, or implementation checks have been performed.
