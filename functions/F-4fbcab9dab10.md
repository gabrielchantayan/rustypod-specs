<!-- Trusted provenance: F-4fbcab9dab10; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4fbcab9dab10

## Purpose

F-4fbcab9dab10 performs an extensive sequence of indirect invocations, transforms returned and ambient machine values, mutates memory through computed and absolute addresses, and invokes a final unresolved target.

No application-level purpose is established. Numeric constants resembling characters do not establish parsing, formatting, string construction, or output. Repeated offsets do not establish a structure or container layout.

This contract distinguishes:

- **Established static evidence:** represented calls, value dependencies, access widths where explicit, and ordering.
- **[INFERENCE]:** conclusions requiring an identified machine or memory model.
- **documented_only:** unresolved behavior or portions not specified completely enough for an executable replacement.

The memory contract concerns access events, not only final contents. Repeated stores, mixed-width overlap, and reads following potentially aliasing stores remain significant.

## Interface

### Explicit inputs and result

The represented interface accepts three 32-bit inputs. Their semantic types and signedness are unknown. No explicit return value is represented.

The first invocation receives these inputs unchanged, in order, followed by an ambient register value shifted left by five bits. Later operations do not directly reference the explicit inputs, but their effects may continue through dependency state or memory.

### Ambient inputs

Execution also depends on:

- An incoming return-link value used to select the first target.
- The ambient word supplying the fourth initial argument.
- Primary and secondary result-register values from dependencies.
- Absolute-global and indirect memory contents.
- A final indirect target whose initialization is not established.

The three explicit inputs therefore do not constitute a complete invocation state.

### Widths, layout, and preconditions

Explicit inputs and ordinary retained words are 32 bits. Some dependency results are represented as 64-bit pairs, separated into low and high 32-bit portions. Explicit indirect memory accesses distinguish unsigned byte reads, byte stores, 16-bit stores, and 32-bit reads and stores.

Byte-valued conversions retain the low eight bits; halfword stores retain the low sixteen bits. Unsigned byte reads yield values from 0 through 255.

**Absolute globals require additional care:** their declarations are absent. A conversion to a 32-bit word or an eight-bit value establishes the value consumed or supplied, but does not independently establish the physical access width of an undeclared global. In particular, the read at 0x05 must not be classified as a byte read merely from its address or name. Physical widths of undeclared-global accesses remain **documented_only** where no explicit access type establishes them.

There is no visible argument validation, null rejection, bounds check, or alignment check. Normal progression requires executable indirect targets and successful access to every reached address. Very low absolute addresses are accessed; ordinary application-memory validity cannot be assumed.

Offsets such as 4, 5, 9, 0x14, 0x15, 0x34, 0x44, 0x54, 0x64, and 0x74 describe access relationships, not object fields with established extents. Endianness, alignment rules, address mapping, and alias restrictions are unknown.

## Behavior

### Indirect invocations and arithmetic

The opening phase contains a long, ordered sequence of indirect invocations with zero through four represented arguments. No conditional branch controls that sequence in the supplied representation. Each continuation nevertheless depends on the preceding target returning.

Most targets are selected from represented code-position state plus 0xffe; the first instead uses incoming return-link state plus that displacement. Repeated argument shapes do not establish repeated target identity.

Results are split, masked, shifted, retained across intervening calls, and forwarded. Secondary result-register values are consumed even where no primary result is represented. Calls with unused results or no arguments remain observable dependencies.

The complete invocation-by-invocation dependency trace is **documented_only** here. It cannot safely be replaced with a presumed initialization operation.

**[INFERENCE — low-32-bit arithmetic]:** shifts and multiplication retain only the low 32 bits. This interpretation makes several composed shifts zero, including left shifts by 28 followed by 28, by 30 followed by seven, and by 31 followed by 30. A 19-bit masked quantity shifted left by two occupies at most 21 bits; a subsequent logical right shift by 23 or 24 yields zero.

These conclusions constrain values, not dependency effects. They do not authorize deleting calls.

Signed overflow, negative signed left shifts, signed right shifts, and data-dependent shift counts require machine semantics not supplied here. Address arithmetic must not silently be widened.

### Opening direct-access region

The direct phase begins after a paired dependency result returns. Its opening obligations are:

- A word store at the latest high result portion plus 0x14 receives an earlier retained result-derived word.
- A byte store at another retained base plus 9 receives the low byte of that high portion.
- A word store at the latest low result portion multiplied by 256, plus 0x54, receives an earlier scaled result.
- The offset-9 byte is overwritten with the low byte of its retained base.
- A word zero is stored at the earlier scaled result plus 0x14, followed by an unsigned byte read at that base plus 5.

These are distinct, ordered accesses.

A nearby masked field is obtained by shifting a word left by eight, retaining mask 0x7fff, and shifting right by six. Under the 32-bit interpretation, it ranges from 0 through 508 in multiples of four. Its doubled base ranges from 0 through 1016 in multiples of eight.

The opening region also writes zero at the doubled masked base plus 0x14, publishes the loaded byte as a word at the earlier scaled base plus 0x34, reads the word at that earlier base plus 0x14, repeats the doubled-base zero store, and performs duplicate byte stores at the doubled base plus 0x15 using the low byte of the reread word.

**[INFERENCE — ordinary memory without interference]:** that reread word is zero. Its later use as an address base can consequently reach absolute 0x54 without a null check.

### Early absolute-global dependencies

Immediately after those duplicate byte stores, the global at **0x05 is read and converted to a 32-bit value**. Its physical read width and any extension implicit in its undeclared type are **documented_only**.

The next absolute assignment, at **0x01**, supplies the low byte of the doubled masked base. Only afterward is the captured 0x05 value used as a base: a byte store at that value plus 0x15 receives the low byte of the masked field. The store does not obtain its base by rereading 0x05 after the assignment to 0x01.

The intervening mutation region includes byte writes at the earlier scaled base plus 0x11 and a word write through the previously reread word plus 0x54. It then reads a word at the captured-global base plus 0x54 before replacing that location.

For subsequent descriptions, the value returned by this last word read is the **captured link word**. This is a retained value, not a promise that the location remains unchanged.

After additional indirect reads, stores, and repeated publications of the captured link word to its own offset 0x24, the function:

- Writes a shifted earlier value at the doubled masked base plus 0x14.
- Assigns the captured link word shifted left by one to absolute **0x54**.
- Rewrites the doubled masked base plus 0x14 twice with the captured link word.
- Performs duplicate byte stores at that base plus 0x15 using the low byte of four times the captured link word.
- Assigns the low byte of the doubled masked base to absolute **0x15**.

The absolute 0x54 assignment therefore depends on the previously loaded word, not on the original global value or a fresh read. The later absolute 0x15 assignment depends on the derived address. Physical widths of these undeclared-global assignments are not established solely by their supplied values.

### Indirect mutation and literal stores

The middle region uses words read at offsets 0x74, 0x64, and 4 as later bases. Unsigned bytes read at offset 5 also select word addresses by adding 0x74 to the byte value. Such addresses are constrained by the byte range; they are not unrestricted pointers.

Repeated reads and mixed-width writes remain ordered. Byte writes at offset 0x15 may overlap preceding word writes at offset 0x14. Stores through different derived bases may overlap each other or absolute globals.

A later byte-selected word supplies a value used at scales of two, four, and eight. The function stores 0x3a as a byte at four times that value, as a halfword at eight times it, and as a word at four times it plus 0x20.

For the remaining regions:

- The **adjusted base** is four times the captured link word, minus 0x96.
- The **publication base** is four times the adjusted base.
- The **doubled link** is twice the later byte-selected word.
- The **publication payload** is four times that same selected word.

At the publication base plus 0x20, four word stores occur: 0x20, 0x2f, a zero-extended byte read from the publication base plus 4, and 0x20 again. The byte read occurs after the 0x2f store and before its value is stored.

### Captured-global publication region

After all four offset-0x20 word stores, the function reads the address-bearing global at **0x087fbbbc**, capturing a 32-bit value used as the **publication-global base**.

That capture occurs **before** the absolute assignment of 0x20 to **0x60**. Subsequent publication groups reuse the captured base; they do not reload the global. A store that aliases its storage therefore does not redirect later groups.

Each group has this ordered access pattern:

1. A word store at a scaled base plus 0x54 receives the publication payload.
2. A byte store at the captured publication-global base plus 0x19 receives the low byte of the publication base.
3. A byte store at the publication base plus 0x11 receives the low byte of the captured publication-global base.
4. A word store at the captured publication-global base plus 0x34 receives the scaled base.

The first group uses eight times the captured link word. Subsequent groups use eight times the adjusted base. The representation explicitly repeats these accesses; no iteration over distinct elements is established.

Exact repetition multiplicity is **documented_only** in this contract. This is a trace-coverage limitation, not permission to deduplicate stores.

### Final absolute-global capture and rereads

After the repeated region, the function captures a **32-bit value from 0xa9**, then reads a word at the publication payload plus 0x74. Only afterward does it assign a byte-valued expression to absolute **0x3a**.

The supplied byte value is the adjusted base multiplied by eight, plus 0x30, truncated to eight bits. It is not a literal 0x30 and is not based on a fresh global read.

Next, words are saved from the doubled link plus 0x14 and the publication base plus 4. The saved offset-0x14 word is retained through the final invocation.

Before updating 0x67, the function writes the low publication-base byte at the doubled link plus 0x0d, writes 0x6c at the publication base plus 8, writes the captured publication-global-base byte at offsets 0x0d and 9 from the publication base, and stores the doubled link at its own offset 0x54.

It then assigns the low byte of the captured 0xa9 value to absolute **0x67**. Three later reads of 0x67 are distinct:

| Read | Position and consumer |
|---|---|
| First | After a word read at the doubled link plus 0x44; supplies the assignment to absolute 0x21. |
| Second | After the intervening shift, word-transfer, and publication-global-base writes described below; supplies a byte store at the publication base plus 9. |
| Third | After a byte store at the doubled link plus 9, a word store of the captured 0xa9 value at the publication base plus 0x44, and a word read at the publication base plus 0x54; supplies another byte store at the publication base plus 9. |

Between the first and second reads, the loaded offset-0x44 word supplies a byte store at the publication base plus 0x10, a word store at the captured publication-global base plus 0x54, and a shifted byte store at the doubled link plus 1. The shift count is the low eight bits of the publication base; signed-right-shift and large-count semantics remain unresolved.

The captured publication-global base plus 0x54 is then overwritten with the publication base. A word read at the publication base plus 0x40 supplies a word store at its offset 0x10. The previously saved offset-4 word is stored at the captured publication-global base plus 0x74, and the doubled link is stored at that base plus 0x44.

Computed stores in these intervals may alias **0x67**. Consequently, neither later read may be replaced with the captured 0xa9 byte or with an earlier read of 0x67. The assignment to 0x21 likewise consumes a read of 0x67, not a direct forwarding of the saved byte.

### Final mutations and transfer

The word read at the publication base plus 0x54 becomes a later destination base. After the third 0x67 read, the low byte of the saved publication-payload offset-0x74 word is stored at that destination plus 0x0d and later at the doubled link plus 0x11.

The saved doubled-link offset-0x14 word is restored at the doubled link plus 0x54. A word read at the publication base plus 0x14 supplies a later byte store at the destination plus 0x11. The publication base plus 9 and plus 0x44 are also overwritten using the destination base.

A word read at the doubled link plus 4 supplies another base. The function stores halfword 0x65 at twice this base, reads its word at offset 0x64, stores word 100 at the destination plus 0x54, and reads its word at offset 0x74. A later word read at the doubled link plus 0x64 supplies the final publication destination.

The concluding effects include a byte store at the doubled link plus 9, a word store of the saved offset-0x64 value at the final destination plus 0x54, and a word store of the final destination at twice that saved value.

The final unresolved invocation receives, in order:

- 0x72;
- the word loaded from the later base plus 0x64;
- the earlier saved doubled-link offset-0x14 word;
- the word loaded from the later base plus 0x74.

A return is represented after this invocation. It is reached only if the target returns.

## Side effects

Effects include dependency invocations, computed byte/halfword/word accesses, absolute-global reads and assignments, and potentially overlapping memory mutations.

No atomicity, reentrancy, thread safety, synchronization, or rollback is established. Reads need not reflect entry-state memory. A final-state match does not establish access-trace equivalence.

No visible operation establishes allocation, release, ownership transfer, reference counting, or lifetime extension. Unknown dependencies may affect memory or lifetime; no preservation or ownership responsibility is assigned to them.

There is no explicit error result or recovery path. A fault or nonreturning dependency may leave earlier effects intact. Fault delivery and termination behavior are **documented_only**.

## Dependencies

F-4fbcab9dab10 is the only supplied opaque function ID. No independent IDs are available for its indirect targets, and none are invented.

The opening targets and final target remain unresolved. No target is assumed pure, globally preserving, memory-owning, memory-releasing, recursive, or normally returning.

A standalone executable replacement additionally requires dependency resolution, ambient calling-state conventions, and a suitable memory model.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Initial forwarding and truncation

Given valid ambient state, the first target receives the three explicit inputs unchanged and the ambient fourth word shifted left by five. At an explicitly typed byte store, source value 0x12345678 supplies byte 0x78.

### Early-global ordering

Given a reached 0x05 read whose converted value is 0x200, the subsequent derived byte destination is 0x215. The assignment to 0x01 occurs between the capture and that store. This example does not specify the physical width of the 0x05 read.

### Absolute value dependencies

Given captured link word 0x12345678 and low-32-bit arithmetic, the absolute 0x54 assignment supplies 0x2468acf0. The later absolute 0x15 assignment instead supplies the low byte of the doubled masked base.

### Capture before publication

If the 0x60 assignment or a publication-group store aliases the global at 0x087fbbbc, later groups still use the value captured before the 0x60 assignment. Reloading that global changes the represented dependency.

### Computed absolute byte

Given adjusted base 0x23, the byte-valued assignment at 0x3a supplies 0x48: eight times 0x23 plus 0x30, truncated to eight bits.

### Reread visibility

Suppose the captured 0xa9 byte is 0xaa. If an intervening computed store changes 0x67 before the second read, the second publication-base-plus-9 store consumes the newly read value. If another intervening store changes it before the third read, the third store may consume a different value again.

### Intermediate effects and failure

The offset-0x20 word-store sequence must preserve the 0x2f write and intervening byte read, even though its final stored value is 0x20. If an earlier dependency never returns, later continuation effects are not reached and earlier effects are not guaranteed undone.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose, semantic input types, and complete calling convention.
- Indirect target identities, complete call trace, effects, and return behavior.
- Reliability of represented boundaries and control flow.
- Exact publication repetition multiplicity.
- Physical widths and implicit conversions of undeclared globals where not independently established.
- Endianness, alignment, memory mapping, device behavior, and alias restrictions.
- Signed arithmetic, overflow, address wrapping, and data-dependent shift semantics.
- Ownership, valid object extents, lifetimes, fault reporting, and final-target initialization.

These limitations prevent this document from being a complete standalone implementation specification. They do not justify replacing unusual accesses with presumed intent.

## Evidence

The sole behavioral evidence is the supplied static representation of F-4fbcab9dab10. Embedded comments, prior prose, and reviewer assertions are not independent proof.

Established observations include explicit input widths, represented dependency invocations, arithmetic dependencies, typed indirect accesses, absolute-global capture and assignment order, repeated publication, three distinct later reads of 0x67, and the final four-argument invocation.

Arithmetic and ordinary-memory conclusions are explicitly conditional. No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
