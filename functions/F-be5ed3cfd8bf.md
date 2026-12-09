<!-- Trusted provenance: F-be5ed3cfd8bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-be5ed3cfd8bf

## Purpose

F-be5ed3cfd8bf performs an ordered sequence of indirect dependency invocations, width-sensitive arithmetic, and mixed-width memory accesses. The supplied static representation does not establish an application-level purpose such as parsing, allocation, formatting, or device initialization.

This is an **effect-order contract**. It distinguishes retained values from fresh memory reads and preserves separate writes even when their addresses and payloads coincide. Computed addresses may overlap fixed locations or other computed destinations; a final-memory snapshot alone therefore does not capture the represented behavior.

**Established static evidence:** a long indirect-call prefix precedes a direct-memory region, which ends with another unresolved indirect invocation.

**[INFERENCE]** Repeated stores may represent publication of related state. No object model, synchronization protocol, or application-level success condition is established.

**documented_only:** actual dependency identities, executable control-flow validity, platform memory semantics, and intended consumers remain unresolved. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First input | Signed 32-bit quantity | Passed unchanged to the initial invocation and also passed after a left shift of six positions. |
| Second input | 32 opaque bits | Passed unchanged to the initial invocation; no later direct use is established. |

Neither explicit input is directly dereferenced. Neither is established to designate a pointer, length, handle, or owned resource.

F-000000000001 receives three represented arguments: the first input, the second input, and the shifted first input. No visible validation precedes this invocation.

### Implicit inputs and memory layout

Execution additionally depends on incoming control-flow state, dependency results, secondary output words, fixed-location state, and memory reached through computed addresses.

The directly typed computed accesses distinguish:

- **Byte:** 8 bits.
- **Halfword:** 16 bits.
- **Word:** 32 bits.
- **Paired dependency result:** 64 bits, with separately consumed low and high 32-bit portions.

Offsets are byte offsets. Accesses include offsets 0x01, 0x04, 0x05, 0x08, 0x09, 0x0D, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These offsets do not establish structures, object extents, or disjoint fields.

Declarations for fixed-location state are not supplied. Conversion of such state into a 32-bit retained quantity does not independently establish its declaration width or physical read width. Byte-valued assignments likewise do not certify the complete layout of an overlapping fixed-location symbol.

### Outputs and completion

The represented interface has no explicit return value, error code, or returned ownership.

The final invocation, F-000000000004, receives:

1. The 32-bit constant 0x72.
2. A retained 32-bit word loaded late from offset 0x64 of a traversed base.
3. A saved 32-bit word loaded earlier from offset 0x14 of the doubled traversal base.
4. A later saved 32-bit word loaded from offset 0x74 of the traversed base.

Normal return requires reaching that invocation and the invocation returning.

### Preconditions

Completion requires valid indirect destinations, compatible calling conventions, returning dependencies wherever later execution requires return, and valid reached memory accesses with appropriate permissions and alignment.

Low-address accesses must be meaningful in the execution environment. Reached arithmetic and shifts must have an applicable platform interpretation. These are execution prerequisites, not checks performed by the function.

## Behavior

### Invocation prefix and arithmetic interpretation

The function starts with F-000000000001. Its destination depends on incoming control-flow state. An extended ordered family of interior invocations is designated F-000000000002. F-000000000003 is the last invocation before the direct-memory region.

The prefix carries ordinary 32-bit results, 64-bit paired results, secondary 32-bit output words, and values retained across intervening invocations. A call with no represented explicit arguments may still consume implicit state and produce side effects. An unused ordinary result does not make an invocation removable.

Visible transformations include left shifts through 31 positions, unsigned right shifts, power-of-two scaling, and masks retaining low fields. Some 64-bit values are shifted right by 32, 34, 36, or 44 positions before narrowing. Other arguments are explicitly zero or derive from retained zero values.

Widths and transformation order matter. Masking to 24 bits before shifting left by six differs from an unmasked shift. A 32-bit left shift followed by a right shift need not recover bits discarded by the first shift.

Unsigned operations have their represented unsigned interpretation. Signed overflow, signed shifts, address formation, and excessive shift counts require platform interpretation. Any modular arithmetic conclusions below are conditional on a 32-bit bit-vector model, not unconditional claims about signed arithmetic.

### Retained values at the direct-memory boundary

The following descriptive terms identify values, not object types:

| Term | Meaning |
|---|---|
| Shifted base | An earlier dependency result shifted left by 25 positions. |
| Scaled base | Another dependency result multiplied by 2²⁵. |
| Small base | Twice the unsigned quantity obtained by shifting a result left by eight, masking to fifteen low bits, then shifting right by six. |
| Retained shifted word | A separate dependency result shifted left by eight and retained across later invocations. |
| Terminal pair | Low and high 32-bit portions supplied by F-000000000003. |

Under 32-bit bit-vector semantics, the small base is eight times the originating result’s low seven bits: a multiple of eight from 0 through 1016. This range does not establish address validity.

The initial effects include a word store of the shifted base at terminal-high plus 0x14, followed by a byte store of terminal-high’s low byte at shifted-base plus 9. A word store of the scaled base at 256 times terminal-low plus 0x54 precedes another byte store at shifted-base plus 9, this time narrowing the retained shifted-base value.

The scaled-base word at offset 0x14 is cleared before an unsigned byte is read at scaled-base plus 5. The small-base word at offset 0x14 is then cleared, and the saved byte is zero-extended into a word store at scaled-base plus 0x34. The word at scaled-base plus 0x14 is subsequently sampled and retained. Another small-base clear follows, then two distinct byte stores place the sample’s low byte at small-base plus 0x15.

These are separate accesses, including both repeated byte stores.

### Early fixed-location capture and the two offset-0x11 stores

Fixed-location state at **0x05 is read and converted into a retained 32-bit base before the byte-valued assignment at 0x01**. The latter assignment narrows the small base. The source declaration and extension behavior of the state at 0x05 remain documented_only.

A byte store at the retained fixed-state base plus 0x15 narrows half the small base. The subsequent offset-0x11 behavior has three ordered effects:

- A byte store at **scaled-base plus 0x11** narrows the **retained shifted word**.
- An intervening word store at **the earlier scaled-base offset-0x14 sample plus 0x54** writes the **full retained shifted word**.
- A second byte store at **scaled-base plus 0x11** writes an **explicit zero**.

The first byte is **not established to be nonzero**. Under the conditional 32-bit bit-vector model, shifting a word left by eight leaves eight zero low bits, so narrowing the retained shifted word to a byte produces zero. The intervening word store can nevertheless carry a nonzero 32-bit value.

Both byte stores and the intervening word store remain distinct. Equal byte payloads do not authorize merging, reordering, or omitting accesses. The word destination may overlap the byte destination, and device-memory semantics may make each write independently observable.

After the explicit zero store, a word is read at the retained fixed-state base plus 0x54 and saved before that location is overwritten with the earlier sample. Call this saved word the **original loaded value**.

### Traversal and intermediate mutations

The original loaded value remains retained despite subsequent mutations of its source location.

The traversal region includes:

- A small-base offset-0x34 word store carrying half the small base.
- A word read at scaled-base plus 0x74, followed by stores through the resulting value.
- A self-valued word store through a value read from small-base plus 0x74; the representation contains repeated reads of that location rather than an established single cached read.
- Repeated self-valued word stores at original-loaded-value plus 0x24, interleaved with byte stores through another traversed base at offset 9.
- A fixed-location word-valued assignment at 0x54 carrying twice the original loaded value.
- Repeated small-base offset-0x14 word stores and offset-0x15 byte stores.
- A byte-valued assignment at fixed location 0x15 carrying the small base’s low byte.

Four times the original loaded value becomes an important computed base. Mutations through it include word stores at offsets 0x14 and 0x54, byte stores at offsets 9, 0x0D, and 0x15, and traversal reads at offsets 4 and 0x64.

A value obtained from small-base plus 0x74 is doubled; call the result the **first doubled traversal value**. It participates in word and byte stores, including stores at offsets 9, 0x15, and 0x44.

Some traversals read an unsigned byte at offset 5 and use that byte as the base for a word read at offset 0x74. Later offset-5 reads are fresh reads separated by writes. They must not automatically reuse an earlier byte.

A later such traversal supplies the **later traversal word**. Twice this word is the **doubled traversal base** used in the final region. This is distinct from the first doubled traversal value.

Byte stores publish only eight payload bits. They do not publish complete 32-bit addresses. At a shared base, a byte at offset 0x15 overlaps a word beginning at offset 0x14.

### Constants and repeated store groups

The later traversal word supplies destinations for three mixed-width stores of 0x3A:

- An 8-bit store through four times that word.
- A 16-bit store through eight times that word.
- A 32-bit store at four times that word plus 0x20.

Define the **adjusted value** as four times the original loaded value minus 0x96. Define the **publication base** as four times the adjusted value. These expressions retain the arithmetic qualifications above.

At publication-base plus 0x20, distinct word stores carry, in order, 0x20, 0x2F, a zero-extended unsigned byte freshly read at publication-base plus 4, and 0x20 again. The byte read follows the first two stores.

A separately located state value is then captured into a retained signed 32-bit **state base**. **This capture precedes the fixed-location word-valued store of 0x20 at 0x60.** Later overlap cannot change the already retained base.

A repeated four-store group follows:

| Ordered effect | First group | Subsequent groups |
|---|---|---|
| First word-store destination | Eight times original loaded value, plus 0x54 | Eight times adjusted value, plus 0x54 |
| First word-store payload | Four times later traversal word | Same retained payload |
| Byte at state-base plus 0x19 | Low byte of publication base | Same retained byte |
| Byte at publication-base plus 0x11 | Low byte of state base | Same retained byte |
| Word at state-base plus 0x34 | Eight times original loaded value | Eight times adjusted value |

The first group therefore differs in both its first-store destination and its last-store payload. These are independent differences.

The groups are separately represented effects, not an established data-dependent loop. This contract does not enumerate their exact repetition count; that detail remains documented_only. Repeated values and destinations do not justify collapsing the represented groups.

### Late captures and fresh fixed-location reads

After the repeated groups, represented word-level state at **0xA9 is captured before the following computed reads**. A word is then read at offset 0x74 through four times the later traversal word.

A byte-valued assignment at fixed location 0x3A carries the low eight bits of eight times the adjusted value plus 0x30. After that assignment, the function saves the words at doubled-traversal-base plus 0x14 and publication-base plus 4.

The saved offset-0x14 word becomes the final invocation’s third argument. It is not reread at transfer time.

The following mutations include a byte store at doubled-traversal-base plus 0x0D, publication-base byte stores at offsets 8, 0x0D, and 9, and a self-valued word store at doubled-traversal-base plus 0x54. The offset-8 payload is 0x6C.

The low byte of the saved 0xA9 value is assigned to fixed location **0x67**. A computed word read at doubled-traversal-base plus 0x44 then precedes a **fresh read of 0x67** for the byte-valued assignment at **0x21**.

Two subsequent byte stores at publication-base plus 9 also use **fresh reads of 0x67**, not the originally assigned byte. Intervening computed writes can overlap 0x67, including a preceding publication-base plus 9 store itself.

Conversely, the saved word from 0xA9 remains retained. Its later word store at publication-base plus 0x44 does not reread 0xA9.

### Final mutation and transfer

Other late effects include:

- A byte store derived from a signed word shifted right by a count equal to the publication base’s low byte.
- A word read at publication-base plus 0x40, later copied to offset 0x10.
- A word store of the saved publication-base offset-4 value at state-base plus 0x74.
- A word store of the doubled traversal base at state-base plus 0x44.
- A fresh word read at publication-base plus 0x54, whose value becomes another mutation base.
- Restoration of the saved doubled-traversal-base offset-0x14 word into offset 0x54.

Final traversal reads a word at doubled-traversal-base plus 4. Through twice that traversed value, a halfword constant 0x65 is stored. Words are subsequently saved from offsets 0x64 and 0x74 of that traversed base.

Intervening effects include a byte store through the other late mutation base, a word constant 100 at its offset 0x54, and a fresh word read at doubled-traversal-base plus 0x64. That fresh value receives the saved traversal offset-0x64 word at its offset 0x54 and is itself stored through twice the saved word.

F-000000000004 then receives the four arguments specified under Interface. No visible rollback, cleanup, or result validation follows the last direct store.

## Side effects

Observable effects include indirect invocations, fixed-location accesses, computed-address reads and writes, and writes through values previously loaded from memory.

No disjointness is established among fixed locations, computed bases, dependency-managed memory, or differently sized accesses. Reads depend on their position in the access sequence, subject to platform memory behavior.

The two early scaled-base plus 0x11 byte stores remain separately significant even when both payloads are zero. Their intervening full-word store must also remain observable.

No input ownership transfer, allocation, release, retention, or resource-lifetime guarantee is established. Unknown dependencies must not be assumed to preserve globals or referenced memory, or to acquire or release resources.

There is no explicit error result or recovery path. If a dependency does not return or an access fails, later effects are not guaranteed. Earlier effects are not visibly undone.

Atomicity, idempotence, reentrancy, thread safety, and synchronization are not established.

## Dependencies

Only the subject function has a supplied resolved opaque identity. These dependency IDs are documentation-local references to unresolved invocation boundaries:

| Opaque ID | Boundary |
|---|---|
| F-000000000001 | Initial invocation; destination depends on incoming control-flow state; receives both explicit inputs and the shifted first input. |
| F-000000000002 | Interior invocation family; destinations derive from fixed internal anchors; carries ordinary results, paired results, and secondary output words. |
| F-000000000003 | Last invocation before direct accesses; supplies the terminal pair. |
| F-000000000004 | Final unresolved invocation; receives 0x72 and three retained 32-bit values. |

Sites grouped under F-000000000002 are not established to share a destination, signature, or behavior. No dependency is established to recurse into F-be5ed3cfd8bf.

## Acceptance examples

These are conditional static consequences, not observed executions.

1. **Initial forwarding.** For first input 1 and second input 0x89ABCDEF, F-000000000001 receives represented arguments 1, 0x89ABCDEF, and 64.

2. **Masked arithmetic.** Masking 0xAB123456 to 24 bits and shifting left by six produces 0x048D1580. The original upper byte is discarded.

3. **Small-base boundary.** Under 32-bit bit-vector semantics, an originating result whose low seven bits are all set produces small base 1016. Address validity remains a separate prerequisite.

4. **Equal byte payloads, distinct effects.** If the retained shift originates from 0x00001234, its shifted word is 0x00123400. The first scaled-base plus 0x11 byte store writes zero; the intervening word store writes 0x00123400; the second byte store explicitly writes zero. A conforming access-order account preserves all three effects.

5. **Intervening overlap.** If that word destination overlaps scaled-base plus 0x11, the final explicit zero occurs after the overlapping word write. Equality of the two byte payloads does not permit moving the final zero before the word write.

6. **Early fixed capture.** The 0x05 read precedes the 0x01 assignment. Its declaration width cannot be inferred merely from its address label.

7. **Exceptional first group.** With original loaded value 100 and ordinary nonoverflowing arithmetic, adjusted value is 250. The first group’s first word destination is 884; subsequent groups use 2084. The last-store payload independently changes from 800 to 2000.

8. **Fresh 0x67 reads.** If an intervening valid store changes the byte at 0x67 from 0x12 to 0x34, a later payload read obtains 0x34 under ordinary byte-memory semantics.

9. **Mixed-width constant.** The halfword store of 0x3A affects two bytes, not one. Their ordering depends on endianness.

10. **Partial execution.** A nonreturning dependency or failing access does not require final transfer, normal return, or restoration of prior state.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and intended consumers.
- Actual dependency identities, calling conventions, and secondary-output semantics.
- Whether all represented control flow corresponds to executable behavior.
- Fixed-location declaration widths and complete overlapping storage layouts.
- Endianness, alignment, permissions, and device-memory behavior.
- Signed overflow, signed shifts, address arithmetic, and excessive shift-count semantics.
- Allocation provenance, bounds, pointer validity, and lifetime.
- Exact repeated-group count, not enumerated by this contract.
- Dependency effects on globals, memory, and ownership.
- Final invocation destination and return behavior.

The first early offset-0x11 byte store has no established nonzero property. Its zero payload follows under the stated bit-vector interpretation; behavior outside a valid interpretation of the originating signed shift is not guessed.

## Evidence

This contract derives from the supplied static representation and opaque identity mapping. Prior wording and reviewer feedback are not independent behavioral evidence.

Static support includes explicit input widths, indirect-call ordering, typed computed accesses, retained-value dependencies, fixed-location ordering, mixed-width constants, both first-group differences, and final invocation arguments.

For the corrected early stores, the representation establishes a retained result shifted left by eight, its narrowing into the first byte store, an intervening store of the full retained word, and a later explicit zero byte store to the same offset-0x11 destination.

No executable inspection, dependency implementation, platform memory map, or runtime trace was available. No runtime tests have been performed.
