<!-- Trusted provenance: F-41dfff74be5f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-41dfff74be5f

## Purpose

F-41dfff74be5f describes a state-mutating operation combining unresolved indirect calls, integer transformations, memory accesses, a software interrupt, and a global assignment. The supplied static representation establishes neither an application-level purpose nor a successful completion condition.

This is a **conditional static behavioral contract**. Each effect requires execution to reach it, preceding dependencies to continue, and the relevant arithmetic and accesses to be meaningful in the execution environment.

The representation warns of invalid instruction data and ends at an invalid-data termination marker rather than a normal return. Actual executability, reachability, and function boundaries remain uncertain.

**Inferred intent:** repeated scaling, masks, and offsets resemble manipulation of encoded records or links. No schema, object model, or ownership relationship is established. Small numeric addresses are not presumed to denote conventional objects.

## Interface

### Inputs and outputs

There are no explicit parameters or declared return value. Implicit inputs include incoming machine values used to determine:

- The first indirect-call target.
- An early source-word address.
- An operand later doubled for a call argument.
- A 32-bit payload stored before the early source-word read.

Dependencies supply ordinary results, paired results, and secondary register outputs. These observations do not establish a public calling convention.

No normal return, success indicator, or explicit error result is represented. Terminal behavior remains **documented_only**.

### Widths and arithmetic

| Category | Width | Relevant behavior |
|---|---:|---|
| Byte | 8 bits | Selector reads are unsigned; stores retain the low eight bits. |
| Halfword | 16 bits | One store retains the low 16 bits of a captured result. |
| Word | 32 bits | Memory payloads, indices, address components, and ordinary results. |
| Paired result | 64 bits | Consumed as low and high 32-bit halves. |

Unsigned right shifts are logical. Masks apply before the shifts described after them. Splitting a paired result establishes no memory byte order.

Unsigned 32-bit arithmetic wraps modulo 2³². Signed multiplication, signed left shifts, and signed/unsigned conversions do not establish a universal wrapping rule for every address expression. Behavior outside unambiguous signed ranges remains unresolved.

A narrow store does not truncate a separately retained value used by a later wider store. Endianness, alignment requirements, address mappings, and access-fault handling are unknown.

### Addressing and prerequisites

Offsets describe access locations, not established structure members.

A **selector-directed store** reads an unsigned byte from a specified selector location, then writes a byte at the numeric selector value plus 0x11. Its destination is therefore between absolute addresses 0x11 and 0x110 inclusive. This is not a pointer-width load.

Progress requires valid call targets and permitted accesses at the represented widths. No visible bounds, null, selector, or alignment checks protect these operations. Zero values are not visibly rejected.

## Behavior

### Ordering and captured state

The visible representation is a forward sequence without explicit branches or loops. Dependencies can introduce unknown control flow.

All described ordering concerns direct represented effects. Intervening calls remain observable dependency invocations, including calls with no displayed arguments. They must not be treated as inert separators or presumed to preserve memory, globals, or secondary outputs.

A captured value and a later fresh read are distinct inputs. Calls and aliasing may change later reads. Conversely, later mutations do not retroactively change a captured value.

### Initial payload and source propagation

The incoming-state-derived invocation occurs first. A subsequent dependency supplies an index. Four times that index becomes the initial base, whose offset-0x14 word receives the incoming payload.

Only afterward is the source word read at the incoming source address plus 0x14. If these locations alias, the read follows the payload store.

A dependency receives the initial base. Four further calls follow, the last supplying a paired result. Its high half is retained. The captured source word’s low byte is stored at the initial base plus 0x11, then at that base plus one.

The next argument-bearing invocation receives the doubled incoming operand, the retained high half twice, and the paired low half shifted left by two. Another result is forwarded through a dependency.

The captured source word is logically shifted right by 22. After further calls, a returned index is scaled by four; the shifted source value’s low byte is written at that base plus 0x11 and then plus one. A dependency then receives that scaled base.

### Capture before a scaled-index invocation

A later returned index determines a word store of the retained high half at sixteen times the index plus 0x14.

After that store, a word is captured at the shifted source value plus 0x14. Four times this captured word becomes a selector anchor. Both capture and anchor calculation precede the invocation receiving four times the returned index.

These address forms are distinct: the high-half store uses sixteen times the index; the call receives four times it.

After further calls, a new result-selected word at four times its index plus 0x14 receives the retained high half shifted right by nine. The corresponding scaled index is passed onward.

### Selector payloads and masked propagation

A fresh result supplies two selector-directed payloads through the earlier selector anchor plus one:

- Its left-shift-by-two low byte.
- Later, its low 30 bits shifted right by 20, truncated to a byte.

Calls intervene, and the selector is freshly read for each store.

The result shifted left by five is also retained. Its low 30 bits shifted right by seven form a derived value. That value is stored at four times itself plus 0x14, passed to a dependency, and later written into another dependency-selected word field.

Separately, the earlier captured word’s low 30 bits shifted right by seven are passed in all three displayed positions of one invocation.

Another returned value supplies a four-times value stored at sixteen times the original value plus 0x14. A dependency receives the original shifted left by six and the four-times value twice. A subsequent indexed word receives the four-times value’s low 30 bits shifted right by 20.

Another retained result supplies selector-directed bytes from its low 30 bits shifted left by one and, later, shifted right by 21. The second selector is captured; a later invocation receives that selector shifted right by one.

The retained result’s low 30 bits shifted right by eight become a new selector anchor. Two later selector-directed clears use fresh reads at that anchor plus one, separated by calls.

### Paired results, stack exposure, and offset-0x34 fields

A captured result shifted right by nine becomes an address base. Paired results are forwarded through combinations of their halves and shifted low halves.

One invocation receives a paired low half, its high half, a stack-derived address, and the low half again. The exposed address’s accessible size, initialization, permitted retention, and lifetime are not established.

That captured low half is subsequently written to a word selected by a secondary output and then to a word selected by an ordinary result.

At the right-shift-by-nine base plus 0x34, consecutive word stores write four times a retained result and then eight times it, without an intervening call. Later, at the eight-times-result base plus 0x34, two consecutive identical word stores write a separate result shifted left by two. Both accesses are represented.

This phase also includes:

- A selector-directed byte from a low-29-bit extraction shifted right by 19.
- Paired-result forwarding accompanied by a low-29-bit extraction shifted right by 12.
- A later selector-directed clear.
- A halfword store at four times the right-shift-by-nine base plus 0x14.

The halfword payload is subsequently forwarded and stored as a full word in another indexed field.

### Captured selectors and link-like fields

Further indexed stores propagate four-times and sixteen-times-scaled results. One retained index multiplied by 0x80000 becomes a selector anchor.

After an earlier selector-directed payload store, a fresh selector byte is captured from that anchor plus one. Its numeric value becomes a small address base, whose offset-0x11 byte is cleared.

After calls, the captured selector is written as a word at its own base plus 0x68 and at four times its value plus 0x14. An invocation receives the selector, the selector again, zero, and the selector. Another indexed word later receives it.

A subsequent result supplies left-shift-by-two and masked-right-shift-by-20 selector-directed payloads. These use distinct selector reads; the second selector is retained.

For that retained selector:

- Its offset-0x68 word receives the selector itself.
- The word at four times the selector plus 0x14 first receives the result shifted left by two.
- After calls, that same calculated field receives the selector shifted right by two.

Another result scaled by four becomes a base whose offset-0x24 word receives itself and whose offset-0x14 word receives the retained selector shifted left by three.

A separate base, derived from that result’s low 30 bits shifted right by 20, receives itself at offset 0x24 and a dependency-derived scaled value at offset 0x14.

“Link-like” describes inferred intent only; these effects establish no allocation or ownership transfer.

### Secondary outputs, interrupt, and global assignment

A secondary output selects a word destination at four times itself plus 0x14, receiving that output shifted left by 18. Its value is captured for later transformations.

A dependency receives a scaled result minus an earlier captured selector. Later, a word store uses the represented secondary-output value directly plus 0x14. This is not the earlier four-times address.

Separately, the captured output multiplied by 0x100000 supplies a destination plus 0x14; its payload is the captured output multiplied by 0x40000.

Further paired-result forwarding and indexed stores occur. Selector-directed stores write a shifted-result byte, a masked high-bit byte, and zeros, with calls and fresh selector reads between them.

A software interrupt with immediate 0xA8 follows. Its service, ABI, effects, and continuation behavior are unknown. All subsequent effects require continuation.

Afterward, further clears and calls occur. A global location is assigned zero before another selector-directed clear. Its width and overlap with other symbols are unresolved.

### Offset-0x74 reads and independent address and payload values

Several later bases receive a byte at offset one copied from the low byte of a word read at offset 0x74.

At the first occurrence, a second, separate word read at offset 0x74 supplies a following call argument. At another, one captured word supplies both the byte copy and a later secondary-output-selected word store.

A subsequent index causes a sixteen-times-index word store, followed by a word read at four times the index plus 0x14. That read’s top byte becomes a selector anchor. A separate result supplies the usual shifted-low-byte and masked-high-byte selector payloads.

The following operations use two independent dependency results:

- An **address-seed result**, shifted left by 19, supplies an **address base**.
- A later **payload result** supplies the low byte after shifting left by two and, subsequently, the low byte after masking to 30 bits and shifting right by 20.

The shifted-low-byte payload is first written directly at the address base plus 0x0F. It is then written through a selector read at the address base multiplied by 0x400, plus one.

After calls, a fresh read at that same selector location directs the masked-high-byte payload. Neither payload is derived from the address-seed result.

The address base—not the payload result—is masked to 22 low bits and shifted left by eight. This derived address value feeds later scaled selector locations, clears, and call arguments.

Further offset-0x74 reads copy low bytes to offset one. One such copy uses the small base obtained from a captured selector. Its captured word is later used again during the final byte-field propagation.

This region also reads words at offset 0x04. One captured word supplies a selector location at itself plus one; a later selector read uses that word shifted right by two, plus one. These are different locations.

Another selector-based offset-0x74 word is captured, copied to offset one, and forwarded directly and shifted right by two. A separate offset-0x74 capture is later written through a secondary-output-selected field.

An offset-0x04 word shifted right by 22 supplies later masked arguments and an indexed word payload shifted left by 23.

### Final byte fields and overwrite order

A later result supplies a four-times payload stored at sixteen times that result plus 0x14. Its low 30 bits are retained and propagated to another indexed word. The index selecting that latter word is retained.

Eight times this retained index becomes an **eight-times base**. A separate new dependency result supplies a **field payload**. Direct accesses then occur in this order:

1. The eight-times base’s low byte is written at the earlier selector-based offset-0x74 captured word’s numeric address plus one.
2. The field payload shifted left by two is written as a word at the eight-times base plus 0x34.
3. After intervening calls, the eight-times base’s low byte is written at the field payload masked to 30 bits, plus one.
4. The high half of a newly obtained paired result replaces the word at the eight-times base plus 0x34.

The two byte destinations have independent origins. The second word store is an overwrite of the first calculated word location, not a new field or a repetition of its payload.

After more calls, sixteen times the retained index becomes a **sixteen-times base**. Its low byte is written directly at the field payload’s low 30 bits shifted right by 20, plus 0x11. This access does not read a selector byte.

The sixteen-times base receives a byte at offset 0x0D; that store recurs after calls. Absolute address 0x11 also receives the sixteen-times base’s low byte.

The masked field-payload base later receives the earlier four-times payload at offset 0x14 and its own doubled low byte at offset 0x0D.

Another result multiplied by 32 supplies a base receiving a word at offset 0x14 and a byte at offset 0x0D. That result’s low 27 bits shifted right by 17 supply a separate offset-0x07 byte destination.

A selector-directed write through the 32-times base precedes a later fresh selector capture and clear. Twice the captured selector becomes the **doubled-selector base**.

A retained result shifted right by three supplies a byte written at the 32-times base plus 0x0D. Absolute address 0x0D receives the captured selector before an invocation receiving the doubled-selector base, 0x98, and 0x260.

After further calls, the retained byte is written at the doubled-selector base plus 0x0D. Absolute address 0x0D then receives 0xC0.

### Final dependent read and remaining propagation

A new result shifted left by two is stored at the doubled-selector base plus 0x24. Only afterward is the word at that base plus 0x74 captured.

A dependency receives that captured word, its doubled value, the new result shifted left by five, and the captured word’s low 31 bits shifted right by two.

Following further calls, the captured word itself becomes a destination base: its offset-0x24 word receives the retained new result shifted left by five.

**Only after that store**, a fresh word is read at the captured-word base plus 0x74 and passed to a dependency. This is an additional memory input, not reuse of the earlier doubled-selector-base read.

Further paired results drive indexed stores and argument forwarding. The final selector-directed payload pair uses fresh reads at the earlier captured-word base plus one, writing a shifted-result byte and a masked-high-bit byte.

Two subsequent clears use fresh selector reads at a further scaled anchor plus one, separated by calls. Additional indirect invocations precede the invalid-data termination marker.

## Side effects

Established direct effects are byte, halfword, and word stores; indirect invocations; interrupt 0xA8; and a global assignment.

No allocation, release, ownership transfer, reference counting, synchronization, transaction, rollback, or error-code convention is established. Dependencies may retain addresses, alter mappings, mutate globals, release memory, or terminate execution; their implementations are unavailable.

Repeated stores are distinct represented accesses. Ordinary final-memory equivalence does not justify collapsing them, particularly with unknown mappings or device-memory behavior.

No final memory image can be specified independently of dependency effects, aliasing, and continuation.

## Dependencies

**F-opaque-entry** identifies the incoming-state-derived invocation for documentation.

**F-opaque-indirect** identifies the remaining unresolved invocation sites collectively. This designation does not assert that the sites share an implementation or have distinct implementations.

These dependencies provide ordinary 32-bit results, paired 64-bit results, and secondary outputs. No preservation, ownership, or secondary-output stability guarantee is established.

Interrupt 0xA8 is an unresolved environmental dependency, not an identified function implementation.

## Acceptance examples

These are conditional static obligations, not executed tests. Numeric examples assume meaningful arithmetic, accessible memory, continuation, and no interfering aliases unless stated.

1. **Initial aliasing.** If the payload destination equals the early source-word location, the store precedes the source read. An unconditional entry-time snapshot is unacceptable.

2. **Capture before mutation.** With the early propagation index equal to three, the high-half store targets 0x44. If the subsequent source-derived word read yields five, its selector anchor is 20. Only afterward does the dependency receive 12. A later mutation to nine does not change those captured values.

3. **Source extraction.** A captured source word of 0xABCDEF12 supplies initial bytes of 0x12 and later bytes of 0xAF after the logical right shift by 22.

4. **Selector width and freshness.** A selector of 0x7F directs a byte store to 0x90. If a dependency changes a selector from 0x20 to 0x30, separate reads direct stores to 0x31 and 0x41. A zero selector directs an unguarded access to 0x11.

5. **Independent address and payload.** An address-seed result of one produces address base 0x80000. A separate payload result of 0x12345679 supplies byte 0xE4 at 0x8000F and through the selector at 0x20000001. Its later masked payload byte is 0x23. The address-derived low-22-bit transformation yields 0x08000000; deriving it from the payload is unacceptable.

6. **Distinct final destinations and overwrite.** With retained index three, earlier captured word 0x200, and field payload 0x00123456, byte 0x18 is first stored at 0x201. Word 0x0048D158 is stored at 0x4C. After calls, byte 0x18 is stored at 0x00123457, and the paired high half replaces the word at 0x4C. The later sixteen-times-index byte is 0x30 at 0x12.

7. **Dependent final read.** Let the doubled-selector base be 0x40 and the new result be five. The store at 0x64 writes 20 before the read at 0xB4 captures 0x300. After calls, the store at 0x324 writes 160. A fresh read at 0x374 then supplies the dependency argument. Reusing 0x300 instead of performing that read is unacceptable.

8. **Access widths and repetitions.** A captured payload of 0x12345678 writes halfword 0x5678 but later word 0x12345678. Consecutive identical word stores still require two accesses.

9. **Interrupt noncontinuation.** If interrupt 0xA8 does not continue, no represented post-interrupt effect is required.

## Uncertainties

The following remain **documented_only**:

- Application purpose, record meanings, and successful outcome.
- Actual function boundaries, reachability, and control-flow accuracy.
- Calling convention, target identities, and secondary-output stability.
- Signed arithmetic and conversions outside established ranges.
- Endianness, alignment, mappings, faults, and memory-access atomicity.
- Global width and symbol overlap.
- Ownership, address retention, and exposed stack-region lifetime.
- Interrupt semantics and terminal behavior.

These unknowns do not authorize replacement addresses, invented validation, purity assumptions, merged reads, or reordered stores.

## Evidence

Established static evidence consists of represented access widths, arithmetic, masks, offsets, call arguments, paired-result consumption, secondary-output uses, interrupt, global assignment, and operation order.

The representation separately establishes the address-seed and payload results; the distinct final byte destinations and offset-0x34 overwrite; and the final dependent offset-0x74 read after the captured-base offset-0x24 store.

Warnings establish uncertainty concerning invalid instruction data and overlapping global symbols. They do not establish a particular runtime fault or intended repair.

Encoded-record manipulation is inferred intent only. No dependency implementation or verified execution trace was supplied. **No runtime tests have been performed.**
