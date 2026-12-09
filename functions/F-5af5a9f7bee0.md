<!-- Trusted provenance: F-5af5a9f7bee0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5af5a9f7bee0

## Purpose

F-5af5a9f7bee0 performs an ordered sequence of indirect dependency invocations, then mixed-width memory mutations, and finally an indirect invocation with four visible arguments.

**Established static evidence:** the supplied representation has one integer argument, no explicit return value, no visible validation branch, extensive scalar transformations, computed memory accesses, and accesses to absolute low addresses. Repeated writes and reloads are part of the represented behavior, not merely descriptions of final memory contents.

**[INFERENCE] Inferred intent:** some accesses resemble updates to interconnected records. Neither a record-management purpose nor a text-output purpose is established. Constants resembling character codes do not establish a string, encoding, or formatting operation.

This contract describes the supplied static evidence. It does not assume that unresolved dependencies are pure, that address-like values identify valid objects, or that suspicious operations should be replaced with a more conventional algorithm.

## Interface

### Inputs and outputs

| Item | Contract |
|---|---|
| Explicit input | One value represented as a signed 32-bit integer. |
| Explicit return | None represented. No status, count, or returned pointer is established. |
| Explicit buffer | None identified. The argument participates in arithmetic rather than direct dereferencing. |
| Implicit inputs | Incoming control-register state, dependency results, additional register-carried values, globals, and computed memory contents. |
| Observable outputs | Dependency invocations, memory accesses and mutations, and the final four-argument indirect invocation. |

The explicit input is shifted left by six bits. An early invocation receives that intermediate value shifted left by another nine bits as its second visible argument. Under a truncating 32-bit interpretation, the combined contribution is the original input shifted left by fifteen bits.

That arithmetic interpretation is conditional. Signed left shifts and signed multiplication in the supplied representation do not establish portable overflow behavior.

### Widths and layouts

The representation distinguishes 8-bit accesses, 16-bit stores, 32-bit scalar accesses, and 64-bit dependency results. A byte store retains the low eight bits. An unsigned byte read contributes a value from 0 through 255 when widened.

A represented 64-bit result has separate low and high 32-bit portions. Logical shifts of the full result by 34, 36, or 44 bits operate on the full width, not on its low word.

All offsets below are byte offsets. Observed fields include +1, +4, +5, +8, +9, +0x0d, +0x10, +0x11, +0x14, +0x15, +0x19, +0x20, +0x24, +0x34, +0x40, +0x44, +0x54, +0x64, and +0x74. These accesses do not establish a single structure, allocation size, or ownership relationship.

Byte order and alignment rules are **documented_only**. Overlapping byte, halfword, and word accesses must not be treated as independent fields.

### Preconditions

Completion requires executable indirect targets, compatible calling conventions, defined implicit register inputs, and valid memory mappings for every reached access. This includes low absolute addresses and potentially unaligned computed addresses.

No visible check enforces these requirements. No explicit argument range alone establishes safe execution.

## Behavior

### Dependency-driven prefix

The prefix is a straight-line represented stream of indirect invocations. Calls have zero through four visible arguments. Their results may be ignored, used as scalar values, divided into words, or retained across later calls.

The first target depends on incoming control-register state. Subsequent targets generally derive from fixed locations plus a displacement of 0x0ffe. Distinct opaque dependency IDs are unavailable; target identity and equivalence remain unresolved.

Visible transformations include:

- Shifting scalar results, frequently by eight bits.
- Forwarding high words unchanged or alongside shifted and masked variants.
- Restricting values to various low-bit fields before scaling.
- Logical right shifts of unsigned values.
- Repeating a derived value in multiple argument positions.
- Passing explicit zeros and additional register-carried values.

Values explicitly initialized to zero remain zero through the represented shifts and masks applied to them. This does not make their surrounding invocations optional.

Invocation order is observable. An ignored result does not establish purity, and a call with no visible arguments may still consume implicit state. Any dependency may mutate globals or memory before later accesses.

No conditional branch or loop is visible in this prefix. That does not guarantee completion: an unresolved dependency may block, fault, fail to return, or transfer control elsewhere.

### Direct-access terminology

The following descriptive names identify dataflow, not recovered object types:

| Name | Meaning |
|---|---|
| Final low/high words | The halves of the last 64-bit result before direct accesses begin. |
| Packed base | An earlier result shifted left by 25 bits. |
| Scaled base | Another earlier scalar multiplied by 0x02000000. |
| Scaling source | The unscaled scalar used to form Scaled base. |
| Saved scalar | A separate earlier scalar shifted left by eight bits. |
| Small index | The low 15 bits of another result after its eight-bit left shift, then logically shifted right by six. |
| Doubled index | Twice Small index. |

Under truncating 32-bit arithmetic, Packed base and Scaled base have their low 25 bits clear. Small index is a multiple of four from 0 through 508; Doubled index is a multiple of eight from 0 through 1016.

These bounds do not establish valid addresses.

### Initial direct accesses and low-global dataflow

The initial access order is significant:

| Relative position | Observable access |
|---|---|
| First | Store Packed base as a word at Final high word +0x14. |
| Next | Store the low byte of Final high word at Packed base +9. |
| Next | Store Scaled base as a word at Final low word scaled by 256, plus 0x54. |
| Next | Store the low byte of Packed base at Packed base +9. |
| Next | Store a zero word at Scaled base +0x14, then read the unsigned byte at Scaled base +5. |
| Next | Store a zero word at Doubled index +0x14. |
| Next | Store the widened byte just read at Scaled base +0x34. |
| Next | Read the word at Scaled base +0x14, then again store zero at Doubled index +0x14. |

The two writes to Packed base +9 are separate events. Under the conditional truncating interpretation, the second stores zero.

**Zero-read constraint:** with ordinary byte-addressed memory, truncating 32-bit address arithmetic, and no external mutation, the read at Scaled base +0x14 yields zero. The only intervening store that can overlap that word is the zero-word store at Doubled index +0x14. Both bases satisfy alignment constraints that prevent a partial overlap between those two word locations. Scaled base +0x34 is disjoint from Scaled base +0x14.

A nonzero observation therefore requires an additional unresolved condition, such as device behavior, concurrent mutation, or unusual address mapping. Aliasing among these represented intervening stores does not itself supply a nonzero value.

The captured word is next written, as a byte, twice to Doubled index +0x15. Only afterward is the unsigned byte at absolute 0x05 read. Its widened value becomes a computed base, called **Byte-derived base** below. This read precedes the byte write of the low Doubled index to absolute 0x01.

Subsequent ordered effects are:

- Byte-derived base +0x15 receives the low byte of Small index.
- Scaled base +0x11 receives the low byte of Saved scalar.
- A word at the captured zero-read value +0x54 receives Saved scalar.
- Scaled base +0x11 receives zero.
- The word at Byte-derived base +0x54 is captured as **Loaded value**, then that location receives the earlier captured zero-read value.
- Doubled index +0x34 receives Small index.

The absolute 0x05 read cannot be moved ahead of the preceding computed mutations. Those mutations may affect its value through aliasing.

### Interconnected updates and absolute 0x54 and 0x15

The next region reads words at Scaled base +0x74 and Doubled index +0x74 and uses them as further bases. It includes self-referential word stores, repeated stores of Loaded value at Loaded value +0x24, and repeated byte stores at a dynamically obtained base +9.

The absolute word at 0x54 receives **Loaded value shifted left once**. Its position is after a word store of Scaling source shifted left by 26 at Doubled index +0x14, and before that computed field receives Loaded value twice.

After those two Loaded value stores, Doubled index +0x15 receives the low byte of four times Loaded value twice. Absolute 0x15 then receives the low byte of **Doubled index**, not the low byte of Loaded value or four times Loaded value.

Further accesses use four times Loaded value as a base and eight times Loaded value as a stored value. They include:

- Word writes at +0x14, +0x34, +0x44, and +0x54.
- Byte writes at +9, +0x0d, and +0x15.
- A word read at Doubled index +0x74 whose doubled value becomes another base.
- Byte reads at +5 that select bases for word reads at +0x74.
- Word reads at +4 and +0x64 that supply later bases.

These loads must occur at their represented positions. In particular, successive +5 byte reads are not interchangeable snapshots: intervening mutations may affect them.

For the remaining description:

- **Reference** is the later word obtained by reading +0x74 from a base supplied by a fresh +5 byte read.
- **Double reference** is twice Reference.
- **Quad reference** is four times Reference.
- **Adjusted value** is four times Loaded value minus 0x96.
- **Adjusted base** is four times Adjusted value.

All scaling and subtraction retain the earlier arithmetic qualifications.

### Literal stores and repeated cross-updates

Three stores of 0x3a use different widths and destinations: a byte at Quad reference, a halfword at eight times Reference, and a word at Quad reference +0x20.

Adjusted base +0x20 then receives four ordered word stores: 0x20, 0x2f, the widened byte freshly read at Adjusted base +4, and 0x20. The byte read occurs between the second and third stores.

Only after this sequence is the fixed global word supplying **Repeated-region base** read. That capture precedes the word store of 0x20 at absolute 0x60. Consequently, a computed write that aliases the fixed global can influence the captured base, but a later mutation does not retroactively change the captured value.

The repeated region performs four-access groups:

| Within each group | Effect |
|---|---|
| First | A computed +0x54 word field receives Quad reference. |
| Second | Repeated-region base +0x19 receives the low byte of Adjusted base. |
| Third | Adjusted base +0x11 receives the low byte of Repeated-region base. |
| Fourth | Repeated-region base +0x34 receives the group’s computed base. |

The first group’s computed base is eight times Loaded value. Subsequent groups use eight times Adjusted value. The latter groups repeat the same destinations and captured scalar values; no advancing array position is represented.

The exact repetition count is **documented_only** in this contract. The repetitions must not be interpreted as a retry policy, buffer fill, or convergence operation.

### Final captures, low-global writes, and reloads

After the repeated region, the following capture order is established:

1. Capture the word at absolute 0xa9 as **Captured global word**.
2. Capture the word at Quad reference +0x74 as **Reference field**.
3. Write absolute byte 0x3a with the low byte of eight times Adjusted value plus 0x30.
4. Capture the word at Double reference +0x14 as **Saved reference word**.
5. Capture the word at Adjusted base +4 as **Saved adjusted word**.

The 0x3a write occurs before both saved computed-word reads. If it overlaps either word, those captures must reflect that write according to the applicable byte order.

Next, Double reference +0x0d receives the low byte of Adjusted base. Adjusted base +8 receives 0x6c; its +0x0d and +9 bytes receive the low byte of Repeated-region base. Double reference +0x54 receives Double reference as a word.

Absolute 0x67 then receives the low byte of Captured global word. **After that write**, the word at Double reference +0x44 is read as **Mutation value**. Absolute 0x21 subsequently receives a **fresh read of absolute 0x67**.

Mutation value supplies a byte store at Adjusted base +0x10, a word store at Repeated-region base +0x54, and a signed-right-shift-derived byte at Double reference +1. The shift count is the low eight bits of Adjusted base. Signed-right-shift behavior and counts outside the 32-bit width are unresolved. Repeated-region base +0x54 then receives Adjusted base as a word.

A word read at Adjusted base +0x40 supplies the later word store at Adjusted base +0x10. Before that store, Repeated-region base +0x74 receives Saved adjusted word. Repeated-region base +0x44 then receives Double reference.

The subsequent reload dependencies are distinct:

- Adjusted base +9 receives a fresh byte read from absolute 0x67.
- Double reference +9 receives the low byte of Adjusted base.
- Adjusted base +0x44 receives Captured global word.
- Adjusted base +0x54 is read as **Selected base**.
- Adjusted base +9 again receives a fresh byte read from absolute 0x67.

Neither of these reads of 0x67 may be replaced with the byte originally written there. Intervening computed stores may alias 0x67, even under ordinary-memory assumptions.

### Final restoration and handoff

Selected base +0x0d receives the low byte of Reference field. Double reference +0x54 is restored from Saved reference word. The word at Adjusted base +0x14 is then captured for a later byte store.

Double reference +0x11 receives the low byte of Reference field. Adjusted base +9 and +0x44 receive, respectively, the low byte and full word of Selected base.

A word read at Double reference +4 supplies **Terminal base**. A halfword store of 0x65 targets twice Terminal base. The word at Terminal base +0x64 is then captured as **Terminal second argument**.

Selected base +0x11 receives the low byte captured from Adjusted base +0x14, and Selected base +0x54 receives the word constant 100. Next, Terminal base +0x74 supplies **Terminal fourth argument**, followed by a word read at Double reference +0x64 supplying **Final destination**.

The final mutations write the low byte of Terminal base at Double reference +9, Terminal second argument at Final destination +0x54, and Final destination as a word at twice Terminal second argument.

The terminal indirect invocation receives:

| Position | Value |
|---|---|
| First | 0x72 |
| Second | Terminal second argument |
| Third | Saved reference word |
| Fourth | Terminal fourth argument |

A return is represented afterward. Normal return and the actual transfer convention are not established.

## Side effects

The routine mutates computed memory and absolute low-address storage. These effects are neither atomic nor transactional.

Global access order is part of the contract, including the 0x05 capture, 0x01 write, shifted Loaded value at 0x54, Doubled index byte at 0x15, fixed-global capture before 0x60, and the final 0xa9, 0x3a, 0x67, and 0x21 dataflow.

Computed accesses may alias globals or one another. Overlapping global representations must not be modeled as independent storage merely because their represented names differ. A final-memory summary cannot replace repeated stores or fresh reloads.

No allocation, release, retention, or ownership transfer is established. Unknown dependencies may retain references, mutate shared storage, or release memory. Address-like results are not proven fresh or live.

No rollback, error return, exception translation, or failure callback is visible. A fault or nonreturning dependency may leave all preceding effects in place. Synchronization, reentrancy, and thread safety are **documented_only**.

## Dependencies

F-5af5a9f7bee0 is the only supplied resolved opaque function ID. No distinct dependency IDs are available for the indirect targets.

The unresolved dependency surface includes the incoming-control-state-derived target, fixed-location-derived targets, and terminal target. Their identities, implicit inputs, conventions, ownership effects, global preservation, and failure behavior are **documented_only**.

A represented 64-bit result establishes dataflow width, not whether the callee semantically returns one wide value, two words, or register state interpreted as such.

## Acceptance examples

These are conditional static criteria. No runtime tests have been performed.

- **Input scaling:** under truncating 32-bit shifts, input 1 contributes 0x00008000 to the early invocation’s second visible argument. Input 0 contributes zero, without implying identical overall behavior.
- **Wide extraction:** if a wide result’s high word is 0x12345678, a logical full-width right shift by 36 yields 0x01234567.
- **Zero-read boundary:** with ordinary memory and no external mutation, Scaled base +0x14 reads as zero even if the intervening zero store aliases it. A nonzero result requires an additional unresolved condition, not merely that alias.
- **Early global capture:** if absolute 0x05 contains 0x80 when read, Byte-derived base is 0x80. The later absolute 0x01 write cannot alter the already captured base.
- **Absolute stores:** if Loaded value is 3 and Small index is 4, the respective absolute stores at 0x54 and 0x15 write word 6 and byte 8, subject to successful preceding execution.
- **Capture before overwrite:** if the fixed global aliases absolute 0x60, Repeated-region base reflects its word before the represented 0x20 overwrite there.
- **Adjusted byte:** if Adjusted value is 2, absolute 0x3a receives 0x40. The later saved-word captures observe this write if they overlap it.
- **Fresh 0x67 reads:** if an intervening computed mutation changes absolute 0x67 from 0xab to 0xcd, a subsequent represented reload consumes 0xcd, not the original snapshot.
- **Ordered overwrites:** the four Adjusted base +0x20 word stores and intervening byte read remain distinguishable in an access trace.
- **Handoff:** completed preceding execution produces the four visible terminal arguments specified above, without establishing success or textual output.

## Uncertainties

The following remain **documented_only**:

- Architecture, byte order, alignment, address mapping, and low-address validity.
- Volatility, device semantics, concurrency, and external mutation.
- Dependency identities, calling conventions, and register-carried provenance.
- Signed overflow, signed-left-shift behavior, and problematic right shifts.
- Object boundaries, valid lifetimes, ownership, and alias restrictions.
- Exact repeated-group count and a complete dependency invocation inventory.
- Normal terminal return, domain purpose, and any output format.

These limits do not authorize removing represented accesses or assuming unresolved callees preserve state.

## Evidence

This contract uses static inspection of the supplied representation only. No tools, external implementation access, runtime execution, or runtime tests were used.

Established observations include access widths, scalar dataflow, indirect invocations, ordered global captures and mutations, repeated computed stores, fresh 0x67 reloads, and the terminal argument sources. Arithmetic simplifications are conditional where machine-width or signed-operation semantics are unresolved.

The zero-read conclusion additionally assumes ordinary memory and absence of external mutation. Domain interpretations and runtime validity are not established by the static representation.
