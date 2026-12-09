<!-- Trusted provenance: F-2f80ad1c2fd9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2f80ad1c2fd9

## Purpose

F-2f80ad1c2fd9 invokes a long ordered chain of unresolved dependencies, transforms incoming and returned bit patterns, performs shared and indirectly addressed memory updates, and finishes with an unresolved four-operand invocation.

**Established static evidence:** the supplied representation contains unconditional dependency invocations, accesses of several widths, repeated stores, fixed-address effects, and a terminal indirect invocation. It does not establish an application-level operation such as parsing, formatting, allocation, or collection management.

**Inferred intent:** recurring offsets and reciprocal-looking updates may concern related records. Character-like constants may concern output construction. Neither interpretation establishes record types, strings, or a textual protocol.

This contract describes represented behavior, not a verified executable replacement. Unresolved matters are marked **documented_only**. Calls and memory events must not be discarded merely because their purpose is unknown or their addresses appear unusual.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits, represented as signed | Shifted left by eight positions for the first dependency invocation. |
| Second argument | 32 bits, interpretation unspecified | No explicit use in the represented body. |
| Third argument | 32 bits, interpretation unspecified | Passed unchanged as the third explicit operand of the first invocation. |

No pointer, length, encoding, ownership, or nullability contract is established for these arguments. The absence of an explicit use of the second argument does not establish its irrelevance to unresolved machine-level calling state.

### Implicit inputs

Execution also depends on:

- An incoming 32-bit machine-state word.
- An incoming control-link value used to derive the first indirect target.
- Additional call-associated machine-state outputs not captured by reliable ordinary return signatures.
- Shared state, including a shared anchor read late in execution.
- Memory reached through returned words, scaled values, byte-derived addresses, and loaded pointers.

The explicit arguments alone do not determine execution.

### Outputs and completion

The represented interface has no explicit return value or status result.

Reaching the terminal invocation requires every preceding dependency to return and every preceding access to complete. The representation returns after the terminal invocation if that invocation returns. Whether the underlying transfer actually follows an ordinary call-and-return convention remains **documented_only**.

There is no visible validation branch, recovery result, rollback, or cleanup path.

### Execution preconditions

Successful traversal requires executable indirect targets and valid memory accesses at their represented widths. This includes low fixed addresses and arithmetic-derived addresses.

Alignment, byte order, address arithmetic, signed arithmetic, and variable-shift behavior require an execution-environment specification. These are prerequisites, not checks performed by this function. Invalid addresses and unsuccessful dependencies are not visibly converted into a defined error result.

## Behavior

### Numeric conventions and access layout

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. A double-word result’s lower word is bits 0–31; its upper word is bits 32–63. This numeric division does not establish memory byte order.

Unsigned right shifts introduce zero bits. Byte stores retain the low eight bits; halfword stores retain the low sixteen bits. Unsigned byte reads widened to words produce values from 0 through 255.

Where this contract derives arithmetic bounds or examples, it explicitly assumes **32-bit bit-vector arithmetic**: word results retain their low 32 bits, including address calculations. This is not proof that every represented signed operation has those semantics on the actual target.

Observed field offsets include:

| Access width | Offsets used from computed or loaded bases |
|---|---|
| 8 bits | 1, 5, 8, 9, 13, 16, 17, 21, 25 |
| 16 bits | Scaled addresses without an additional field offset |
| 32 bits | 4, 16, 20, 32, 36, 52, 64, 68, 84, 100, 116 |

These locations do not establish complete structure layouts. Accesses of different widths can overlap. Bases must not generally be assumed disjoint, although arithmetic constraints exclude particular overlaps.

### Dependency phase

For discussion, F-000000000001 denotes the unresolved pre-memory invocation family. It does not assert a single shared target.

The first invocation receives, in order:

1. The first argument shifted left by eight.
2. The incoming machine-state word shifted left by nine.
3. The third argument unchanged.
4. The incoming word’s low 23 bits shifted left by five.

The first target is derived from the incoming control-link value by adding 4094. Later targets use other represented control-location-derived expressions with the same displacement. Their identities and calling conventions are unresolved.

Two invocations with no explicit operands follow the first. The latter supplies a represented 64-bit result. The next invocation consumes its lower word shifted left by eight, its upper word unchanged, and the first invocation’s fourth operand shifted logically right by two.

The remaining chain preserves these constraints:

- Calls with no explicit operands are dependency events, not established no-ops.
- Calls may consume transformed recent results, retained older results, explicit zeros, and incompletely characterized machine-state outputs.
- An absent explicit operand does not establish an absent hidden input.
- Return values are not visibly checked for failure before later use.
- No dependency is assumed to preserve shared memory, globals, or undocumented calling state.

Transformations include lower-word left shifts, low-24-bit extraction, upper-word shifts, and extraction from 64-bit results shifted logically right by 34, 36, or 44 positions. Some operands are repeated within one invocation.

Incoming-state transformations include left shifts by 22 and 31. Under the bit-vector interpretation, the shift by 31 retains only the incoming least significant bit. Subsequent right shifts move that retained bit; discarded bits do not reappear.

The complete call-event inventory and concrete target signatures are **documented_only** here. The phase description does not authorize reordering, merging, or omitting invocations.

### Initial direct-memory effects

The following semantic labels describe retained values, not validated object types:

- **Payload base:** a returned lower word shifted left by 25.
- **Scaled base:** another returned word multiplied by 33,554,432.
- **Compact half-base:** a returned word shifted left by eight, masked with 0x7fff, then shifted logically right by six.
- **Compact base:** twice the compact half-base.
- **Shifted value:** a retained returned word shifted left by eight.
- **Final pair:** the lower and upper words of the last represented 64-bit result before direct-memory effects.

Under bit-vector arithmetic, the compact base is a multiple of eight from 0 through 1016. The scaled base is a multiple of 33,554,432.

The initial effects have the following order:

- A word containing the payload base is stored at the final upper word plus 20.
- The final upper word’s low byte is stored at payload-base offset 9.
- The scaled base is stored as a word at the final lower word, scaled by 256, plus 84.
- Payload-base offset 9 is overwritten with the payload base’s low byte.
- Scaled-base offset 20 receives a zero word.
- Scaled-base offset 5 is read as an unsigned byte.
- Compact-base offset 20 receives a zero word.
- Scaled-base offset 52 receives the widened byte.
- Scaled-base offset 20 is read as a word.
- Compact-base offset 20 receives another zero word.
- Compact-base offset 21 receives the low byte of the retained word read, twice.

These are distinct represented events. In particular, the scaled-base offset-5 byte read precedes both compact-base zero stores.

A compact-base offset-20 word store touches four bytes within addresses 20 through 1039. A scaled-base offset-5 byte read addresses either 5 or an address at least 33,554,437. Those particular accesses cannot overlap under the stated arithmetic interpretation. This exclusion does not establish general non-aliasing: compact-base offset 20 can, for example, coincide with scaled-base offset 52.

The scaled-base offset-20 word read must retain its position in the trace. Replacing it with a constant requires additional assumptions about aliasing, memory behavior, and external mutation.

### Shared-state and indirect updates

A datum at fixed address 5 is read and converted to a word. Its original access width is not established. The converted value becomes an address base.

Subsequent effects include a byte store at fixed address 1 and a byte store at offset 21 from that shared-derived base. Scaled-base offset 17 first receives the shifted value’s low byte and is later cleared; an indirect word store separates those byte writes.

A word at shared-derived offset 84 is read before that location is overwritten. Call the retained read value the **root value**. Later expressions scale this retained value by two, four, and eight. These results are used both as stored values and as addresses.

Further effects include:

- Loads through offset 116 from scaled and compact bases.
- Repeated self-valued word stores at offset 36 from a loaded base.
- Repeated byte stores at offset 9 from another loaded base.
- Successive word stores at compact-base offset 20, including a shifted value and the root value.
- A word store at fixed address 84 containing twice the root value.
- A byte store at fixed address 21 containing the compact base’s low byte.
- Updates at offsets 13, 20, 52, 68, 84, and 100 through loaded or scaled bases.

Some pointer chains begin with an unsigned byte read and continue with a word load at that byte value plus 116. The byte’s small range does not establish a valid bounded table or make the resulting word a valid pointer.

Repeated reads and stores remain separate events. In particular, two reads using the same address expression need not produce equal results when intervening writes, mapped-device behavior, or external mutation are possible. Where one represented expression requires multiple memory reads, their internal evaluation order is not independently established.

### Constant-bearing stores and shared-anchor ordering

A later loaded value determines three constant-bearing destinations:

- Its quadrupled address receives the byte 0x3a.
- Its eightfold address receives the halfword 0x003a.
- Its quadrupled address plus 32 receives the word 0x0000003a.

A separate computed destination is formed from four times an **adjusted root**, where the adjusted root is four times the root value minus 150. At offset 32 from this destination, successive word stores contain:

1. 0x20.
2. 0x2f.
3. A widened unsigned byte read from offset 4 of that destination base.
4. 0x20 again.

**The shared-anchor word is read after the final computed-base-plus-32 store of 0x20 and before the fixed-address-96 word store of 0x20.** Publication stores follow the fixed-address store.

This order is normative at the representation level. The anchor read cannot be moved past the fixed-address-96 store or described as occurring after all constant-bearing stores. Publication uses the retained anchor value; there is no represented anchor reload at that boundary.

The constants do not establish character output or string construction.

### Repeated publication

The publication region contains an initial four-store group followed by a long sequence of repeated four-store groups. Each group comprises, in order:

- A word store at a scaled destination plus 84.
- A byte store at retained-anchor offset 25.
- A byte store at computed-destination offset 17.
- A word store at retained-anchor offset 52.

The first group uses eight times the root value for its scaled destination and for the word stored at anchor offset 52. Subsequent groups use eight times the adjusted root instead. Thus both the first destination expression and the first anchor-offset-52 value differ from those of the repeated groups.

The word published at destination offset 84 comes from a retained loaded value scaled by four. The two byte publications retain the low bytes of the computed destination and anchor respectively.

Later groups visibly repeat the same expressions without a fresh anchor read. They must not be collapsed solely because ordinary final memory contents could match. The exact repetition inventory is **documented_only** in this contract; no verified count is asserted.

### Final updates and terminal invocation

After publication, further reads and updates occur, including:

- A word read at fixed address 169.
- A word read through offset 116 from the retained published value.
- A byte store at fixed address 58 containing a truncated scaled adjusted-root value plus 0x30.
- Retention of a word read at offset 20 from a previously derived doubled base.
- Retention of a word read at computed-destination offset 4.
- Stores of 0x6c at computed-destination offset 8 and retained anchor-related bytes at offsets 9 and 13.
- A byte store at fixed address 103 containing the fixed-address-169 word’s low byte, followed later by copying the then-read byte at address 103 to fixed address 33.
- A signed right shift whose count is the computed destination’s low eight bits, followed by byte truncation.
- Word updates at offsets 16, 68, 84, and 116, interleaved with additional loads and byte writes.

A late loaded base determines a halfword store of 0x0065 at twice that base. A word read at that base plus 100 is retained for terminal dispatch. A word from the same base plus 116 supplies another terminal operand. A separate, later offset-100 read supplies a different retained value used in the final indirect stores; it must not be confused with the terminal second operand.

F-000000000002 receives, in order:

1. 0x72.
2. The retained offset-100 word from the base whose doubled address received 0x0065.
3. The word retained from the earlier offset-20 read in this final phase.
4. The late offset-116 word from the same base used for the second operand.

Before that invocation, additional stores include the word 100 at offset 84 from another loaded base and a word store at twice the terminal second operand. The represented function returns if F-000000000002 returns.

## Side effects

The established effect surface includes dependency invocations, shared-state reads and writes, indirect accesses, fixed-address accesses, overlapping-width updates, and repeated stores.

There is no established transaction boundary, synchronization mechanism, rollback, or failure cleanup. If execution stops, earlier effects are not visibly undone.

Ownership is **documented_only**:

- No identified primitive establishes allocation or release.
- Returned words are not proven owned, borrowed, live, aligned, or writable.
- Storing an address-like value does not establish retention, reference counting, or ownership transfer.
- Dependencies may have unknown memory and resource effects.

Repeated events may matter to mapped devices or observers. The representation does not establish volatility, atomicity, interthread ordering, or safe concurrent use.

## Dependencies

Only F-2f80ad1c2fd9 has an established identity in the supplied dependency map.

| Opaque reference | Established interaction | Unresolved contract |
|---|---|---|
| F-000000000001 | Document-local reference to the ordered pre-memory indirect-call family; zero to four explicit operands; selected word and double-word outputs consumed | Individual identities, signatures, hidden inputs, preservation, ownership, errors, resource effects |
| F-000000000002 | Document-local reference to the terminal four-operand invocation | Target resolution, transfer convention, return behavior, side effects |

These references do not establish that different call sites share an implementation.

## Acceptance examples

These are conditional static examples. **No runtime tests have been performed.**

### Initial operands

Assume 32-bit bit-vector shifts, first argument 0x12345678, incoming machine-state word 1, and third argument 0xaabbccdd.

The first invocation receives 0x34567800, 0x00000200, 0xaabbccdd, and 0x00000020, in that order.

Changing only the second explicit argument leaves those represented operand expressions unchanged. Whole-execution equivalence is not established.

### Incoming-bit truncation

An incoming word of 2 shifted left by 31 produces zero. An incoming word of 3 produces 0x80000000. Unbounded-integer arithmetic would not satisfy this conditional interpretation.

### Compact-base boundary

A compact-base source word of 0x7f produces compact base 1016. A source word of 0x80 produces zero. The mask follows the left shift; moving it changes the boundary behavior.

### Feasible alias with ordered overwrites

Assume ordinary writable memory, no external mutation, scaled base zero, compact-base source word 4, and byte value 0xab at address 5 when the initial byte read occurs. These arithmetic choices produce compact base 32.

Compact-base offset 20 and scaled-base offset 52 are therefore both address 52. The relevant word stores there contain, in order, zero, 0x000000ab, and zero. The intervening scaled-base offset-20 read addresses 20.

The byte read at address 5 occurs before the first of these compact-base zero stores. The example neither requires nor permits overlap between address 5 and those stores.

### Anchor-read boundary

An observer of the represented access trace must see the final computed-base-plus-32 word store of 0x20, then the shared-anchor read, then the fixed-address-96 word store of 0x20, before publication begins.

If the fixed-address-96 store fails after the anchor read completes, publication has not yet begun. A trace placing that read after the failed store is inconsistent with the representation.

### Truncation and repeated events

If the final upper word ends in 0xab, the early payload-offset-9 byte stores carry 0xab and then zero under bit-vector arithmetic: the payload base’s low byte is necessarily zero.

The byte, halfword, and word stores containing 0x3a affect different widths. Neither those accesses nor repeated publication groups may be replaced by an assumed character-output operation.

### Dependency interruption

If an early dependency does not return, later direct-memory effects and terminal dispatch are not reached. No represented recovery branch skips that dependency.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose.
- Concrete dependency targets, prototypes, hidden inputs, preservation, and resource effects.
- Accuracy of the function boundary and terminal transfer convention.
- Original width of the fixed-address-5 datum.
- Initial shared state and dependency-induced changes.
- Pointer validity, extents, alignment, ownership, and lifetime.
- Target byte order and mapped-device semantics.
- Signed overflow, signed left shifts, signed right shifts, and out-of-range variable shift counts.
- Internal ordering of multiple reads within individual compound expressions.
- Complete call and repeated-publication event inventories.
- Concurrency, atomicity, reentrancy, and interruption behavior.
- Textual meaning, if any, of character-like constants.

These limits do not authorize guessed validation, skipped accesses, collapsed dependency calls, or invented object semantics.

## Evidence

**Established static evidence:** direct inspection of the supplied representation supports the argument uses, widths, arithmetic expressions, phase ordering, explicit access ordering, fixed-address effects, and terminal operands described above. The anchor-read boundary and feasible alias example follow from that representation and the stated arithmetic assumptions.

**Inferred intent:** related-record publication and character-oriented construction are possible interpretations only; neither is normative.

**Unknown:** no independent instruction listing, dependency implementation, memory map, calling-convention specification, execution trace, or runtime observation was supplied. Embedded comments and warnings are not independent behavioral proof.

No tools, runtime tests, or implementation verification were performed. No snapshot identifier is asserted by this document.
