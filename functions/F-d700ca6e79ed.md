<!-- Trusted provenance: F-d700ca6e79ed; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d700ca6e79ed

## Purpose

F-d700ca6e79ed specifies an ordered interaction with external dependencies and memory. Established effects include calculated-address byte writes, two 16-bit reads, a 32-bit write through a retained pointer, an assignment to separately designated storage, and a final indirect invocation.

No application-level purpose is established. Repetition and descriptive storage names do not justify characterizing the operation as initialization, reset, decoding, hardware configuration, or successful completion.

This contract rests on static evidence in the supplied representation. Every described effect is conditional on execution reaching it. Complete reachability, valid execution of every arithmetic operation, and normal return are not established.

## Interface

### Incoming state

The represented interface declares no explicit parameters and no return value. Its behavior nevertheless depends on implicit inputs:

| Input | Represented width | Behavioral use |
|---|---:|---|
| Control-link value | Signed 32 bits | Selects the initial invocation target after addition of 4094 |
| Incoming payload | 8 bits | Supplies the first five byte writes |
| Incoming integer | Signed 32 bits | Supplies address calculations, dependency inputs, and retained arithmetic |
| Memory and external state | Unspecified | Supply explicit reads and dependency-observable state |

These are data dependencies, not a complete machine calling convention. Their incoming locations and preservation rules are **documented_only**. A call displaying no arguments does not establish that its actual machine interface consumes no inputs.

### Dependency outputs and retained values

The contract distinguishes:

- Fresh primary outputs, usually represented as signed 32-bit integers.
- One originating unsigned 32-bit output, retained for two different payload derivations.
- A retained pointer to 32-bit storage, also converted to a numerical value for separate address calculations.
- A distinct retained signed 32-bit scalar.
- Seven independent secondary 32-bit outputs forwarded at separate points.
- One 64-bit composite output, forwarded as two ordered 32-bit portions.

“Fresh” means obtained from a distinct interaction, not necessarily numerically different. Primary and secondary describe represented output relationships; they do not establish a register convention. The seven independent secondary outputs do not replace the retained pointer or scalar.

### Outputs and preconditions

There is no established success result, status code, or error object. Observable outputs comprise dependency interactions, memory accesses, the designated-storage assignment, and the terminal interaction.

Continuation requires executable targets, valid arithmetic interpretations, and permitted accesses in the actual environment. No visible checks establish bounds, nullness, alignment, permissions, object lifetime, or pointer validity. Address zero is not explicitly rejected; accessibility remains environmental.

## Behavior

### Ordering and arithmetic interpretation

The representation presents a linear sequence without a visible input-dependent branch, loop, retry, or recovery path. This establishes presented ordering, not unconditional executability.

Dependency invocations remain part of the interaction even when their results are unused. They cannot be omitted, combined, or treated as harmless merely because no result is consumed. An invocation can observe preceding writes, affect later reads, or prevent continuation.

All address scales below refer to byte addresses. They do not establish array element sizes or object layouts.

Arithmetic qualifications apply throughout:

- Unsigned 32-bit shifts discard bits beyond the 32-bit result.
- Explicit narrowing to an unsigned or uninterpreted byte retains eight bits.
- Signed shifts, signed multiplication, and signed addition are not universally wrapping arithmetic.
- Negative signed operands, overflow, and numerical pointer conversions require target-specific interpretation.
- Character-valued conversion outside the destination character type’s range does not universally establish the low eight bits.
- A right shift by 32 positions of a represented 32-bit operand has no portable resolved result.

Consequently, numerical scales describe data relationships subject to those qualifications; they are not authorization to replace all arithmetic with unbounded multiplication or modulo arithmetic.

### Payload definitions

| Payload family | Established derivation |
|---|---|
| Incoming | The implicit incoming 8-bit payload |
| Destination-derived | Character-valued conversion of the sixth early write’s calculated destination |
| Derived | Low eight bits of the originating unsigned output shifted left three positions |
| Extracted | Character-valued conversion of originating-output bits 19–28 after bits 29–31 are excluded |
| Upper-bit | Upper three bits of a captured high byte of the retained incoming-integer calculation |

The derived payload uses unsigned 32-bit arithmetic and always has its lowest three bits clear.

The extracted intermediate is between 0 and 1023. Under a **low-eight-bit-preserving character conversion**, the stored byte selects originating bits 19–26; originating bits 27–28 are discarded. Without that explicit conversion interpretation, out-of-range character conversion remains unresolved.

The retained incoming-integer calculation is the incoming signed 32-bit integer multiplied by 32768. Its high byte is captured through an unsigned interpretation after the consumer associated with the retained-arithmetic write. The upper-bit payload selects bits 29–31 of that resolved 32-bit pattern and lies between 0 and 7. It is neither the whole high byte nor Boolean normalization.

Retention establishes later use of the represented value. It does not guarantee preservation of globals, pointed-to memory, ownership, or resource validity across dependencies.

### Early incoming and destination-derived writes

The first five writes each store one incoming-payload byte at eight times a fresh primary output. Following each write, the associated F-U002 consumer receives two equal inputs: that same output shifted left fourteen positions.

Before the first write, two distinct primary outputs supply four-times-scaled inputs to separate consumers. Between the first and second writes, another primary output is forwarded unchanged. Additional invocations and four-times-scaled forwarding interactions separate the remaining writes.

The sixth early write also uses eight times a fresh primary output as its destination, but its payload is character-valued conversion of that destination. Its consumer receives, in order:

1. The primary output shifted left fourteen positions.
2. The same shifted value again.
3. The calculated byte destination.

Substituting the incoming payload for this sixth write changes behavior. Its stored byte is not universally determined by low-eight-bit truncation when the calculated destination exceeds the character type’s range.

### Derived-payload writes

The following landmarks occur in order. Every listed write stores one derived-payload byte.

| Landmark | Destination | Associated consumer inputs |
|---|---|---|
| Initial derived write | Originating unsigned output scaled by 16 | Two copies of that unsigned output shifted left fifteen positions |
| Incoming-integer write | Incoming integer scaled by 65536 | Two copies of the incoming integer shifted left twenty-seven positions |
| Three independent writes | Each fresh primary output scaled by 8192 | Two copies of the corresponding output shifted left twenty-four positions |
| Retained-arithmetic write | Retained incoming-integer calculation scaled by 4096 | Two copies of that retained calculation shifted left twenty-three positions |
| First read-associated write | Fresh primary output scaled by 8192 | A separately calculated base, then the 16-bit read contents |

The multiplication by 32768 is retained before the incoming-integer write. Capture of its high byte occurs after the retained-arithmetic write’s consumer returns, before later interactions.

At the first read-associated landmark:

- The byte write occurs first.
- A 16-bit read then starts at 4096 times the same fresh primary output, plus byte offset 56.
- No external invocation intervenes between that write and read.
- The consumer receives the 4096-scaled base first and the read contents second.

The byte destination is therefore not the read base. The read contents are represented as a 16-bit quantity; their complete machine-level argument extension convention is not established.

After further interactions, the derived payload is assigned to separately designated storage. The next consumer receives two displayed zeros. Neither those arguments nor a descriptive storage name establishes reset or clearing semantics. The storage declaration is absent, so the assignment’s physical width is **documented_only**.

Six more derived-payload byte writes follow, each at eight times a fresh primary output. The first five use the recurring pair of fourteen-position-shifted consumer inputs. The sixth instead supplies four times its primary output twice.

In the subsequent forwarding interval, one consumer receives twice a fresh primary output, rather than the recurring four-times-scaled input.

### Extracted payload and unresolved shift landmark

The extracted payload is written at eight times a new primary output. Its consumer receives four times that new output twice. The payload depends on the originating unsigned output; the address depends on the new output.

The upper-bit family begins with a byte write at eight times another fresh primary output, followed by the recurring fourteen-position-shifted consumer pair.

Before the next distinguished write, three separate primary results from consumers of four-times-scaled inputs are forwarded unchanged to subsequent dependencies. These are not the later independent secondary-output forwardings.

The distinguished destination is unresolved. Its calculation right-shifts a represented signed 32-bit intermediate by 32 positions after first shifting it left two positions. Twice the resulting intermediate supplies the byte destination. That intermediate shifted left twelve positions supplies two equal consumer inputs.

No portable value follows from the full-width right shift. Zero, sign extension, and masked shift-count behavior must not be selected without additional target evidence. Both the destination and unconditional continuation through this landmark remain **documented_only**.

Afterward, F-U003 produces a 64-bit composite result. F-U004 receives its low 32-bit portion first and high 32-bit portion second. This specifies argument ordering, not memory endianness. Signed interpretation of portions with their highest bit set remains conversion-dependent.

### Retained pointer and scalar landmarks

After the composite interaction and intervening dependencies, an ordinary upper-bit-payload byte write occurs at eight times a fresh primary output, followed by the recurring consumer pair.

The retained pointer then supplies a distinguished byte destination through its numerical interpretation scaled by 256. Its consumer receives that numerical interpretation shifted left nineteen positions twice. This calculated address is distinct from dereferencing the unscaled pointer and need not lie within its object.

A separate secondary scalar is captured after further interactions. Before that scalar’s distinguished destination is used:

- Six ordinary upper-bit-payload writes occur at eight-times-scaled fresh primary outputs.
- The first four and sixth have the recurring consumer pair.
- The fifth has no displayed recurring pair.
- Four independent secondary outputs are forwarded unchanged in the intervals leading to the first four writes.
- A primary output is forwarded unchanged between the fourth and fifth writes.
- A fifth independent secondary output is forwarded after the sixth write.

The retained scalar then determines a byte destination scaled by 2048. Its consumer receives the retained scalar shifted left twenty-two positions twice. A newer primary result is not a substitute for this retained scalar.

Three more ordinary upper-bit-payload writes follow, each with the recurring consumer pair.

Across the four intervals from the retained-scalar write to the upcoming second-read-associated write, four consumers receive a fresh primary output scaled by four and the retained scalar as an additional input. Those four uses remain distinct from independent secondary-output forwarding.

### Second read and 32-bit write

The second read-associated landmark first writes the upper-bit payload at eight times a fresh primary output. It then reads 16 bits at the retained pointer’s numerical interpretation scaled by 128, plus byte offset 32, before the associated consumer begins. That consumer receives the read contents. No external invocation intervenes between this byte write and read.

Another ordinary upper-bit-payload write follows without the recurring displayed consumer pair.

At a later distinguished primary result, these writes occur in order without an intervening external invocation:

1. One upper-bit-payload byte at eight times the primary result.
2. A 32-bit value equal to four times that result through the **unscaled retained pointer**.

The following consumer receives the four-times-scaled value three times. That value is retained for one later additional-input use. After an intervening interaction, another primary output is supplied twice to a separate consumer.

Four further upper-bit-payload writes follow at eight-times-scaled fresh primary outputs. The first, second, and fourth have the recurring consumer pair; the third does not.

Between the first and second of these writes, a sixth independent secondary output is forwarded unchanged. In that interval, another consumer receives a fresh primary output scaled by four plus the retained value from the 32-bit-write calculation. Between the second and third writes, a seventh independent secondary output is forwarded unchanged.

### Terminal interaction

Dependency interactions continue after the final byte write.

At the visible endpoint, F-U005 receives zero and a fixed site token. Its resulting target is invoked through F-U006. The evidence establishes neither normal return nor a portable exception, trap classification, or successful completion state.

## Side effects

### Memory layout and visibility

Calculated-address writes affect one byte each. The explicit reads access 16 bits each. The write through the unscaled retained pointer affects 32 bits. The designated-storage assignment has a byte-valued source but an unresolved physical destination width.

No structure layout, object extent, byte order, atomicity, synchronization, persistence, or concurrency guarantee is established.

Aliasing is unrestricted by the supplied evidence. Byte destinations can overlap other byte destinations, either read range, designated storage, dependency-visible memory, or the 32-bit destination.

In particular:

- A byte write immediately preceding the 32-bit write can overlap it and be replaced by it.
- A preceding write can affect a later 16-bit read if their ranges overlap.
- A dependency can modify earlier-written memory before a later access.

Final memory alone is insufficient to characterize equivalence. Access order and dependency boundaries can be observable.

### Ownership and failure

No direct allocation, release, ownership transfer, or lifetime extension is established.

Dependencies must not be assumed to preserve globals, pointed-to memory, or the retained pointer’s validity. They also must not be assumed to retain arguments, acquire ownership, or release resources. Each such behavior remains unresolved unless separately specified.

No local rollback, compensation, or explicit error-reporting path is visible. If an access or invocation prevents continuation, later effects are not guaranteed. Earlier effects are not visibly undone.

## Dependencies

The following opaque IDs describe roles, not proven shared implementation identities.

| ID | Established role |
|---|---|
| F-U001 | Initial invocation selected using the incoming control-link value plus 4094 |
| F-U002 | Collection of unresolved producer and consumer invocation sites |
| F-U003 | Producer of the 64-bit composite output |
| F-U004 | Consumer of the composite output’s low and high 32-bit portions, in that order |
| F-U005 | Terminal mechanism receiving zero and a fixed site token |
| F-U006 | Invocation through the target obtained from F-U005 |

F-U002 does not identify one proven common function. Repeated target-construction patterns and similar arguments do not establish identical callees or effects.

Complete argument lists, output conventions, global preservation, ownership, failures, and nonreturning behavior are **documented_only**.

## Acceptance examples

These are conditional static consequences, not executed tests. Each assumes its landmark is reached and the relevant arithmetic, addresses, and accesses permit the described interaction. Character-conversion assumptions are stated explicitly where needed.

1. **Incoming payload.** A first-family primary output of 5 gives byte destination 40. An incoming payload of 0xA6 is stored unchanged. The following consumer receives 81920 twice.

2. **Destination-derived payload.** A sixth-early-write primary output of 35 gives destination 280 and consumer inputs 573440, 573440, and 280. **Under a low-eight-bit-preserving character conversion**, the stored byte is 0x18. Without that explicit conversion interpretation, the stored byte remains unresolved: 280 exceeds the represented 8-bit character range. The incoming payload does not determine this write.

3. **Derived narrowing.** Originating unsigned output 0x21 produces derived byte 0x08 and initial derived destination 0x210. The wider payload intermediate, 0x108, is not stored in full.

4. **Extraction boundary.** Under a low-eight-bit-preserving character conversion, originating pattern 0x07F80000 produces extracted byte 0xFF, while a pattern containing only bit 27 produces zero. These results do not establish a universal rule for out-of-range signed-character conversion.

5. **Upper-bit selection.** If the retained calculation has resolved pattern 0xA0000000, the upper-bit payload is 5, not 0xA0 or 1. This example does not establish signed-overflow or negative-shift semantics.

6. **First read.** A first-read-associated primary output of 2 gives byte destination 16384 and 16-bit read address 8248. The consumer receives base 8192 first, then the contents read at 8248.

7. **Distinct retained values.** With numerical retained pointer 64 and retained scalar 3, their distinguished byte destinations are 16384 and 6144. The second read begins at 8224. The 32-bit write destination remains 64.

8. **Write order.** A distinguished late primary result of 9 requires the byte write at 72 before the 32-bit write of 36 through the retained pointer. The next consumer receives 36 three times. Potential overlap does not authorize reversing the writes.

9. **Composite order.** Composite pattern 0x1122334455667788 supplies 0x55667788 first and 0x11223344 second. No memory byte order follows.

10. **Unresolved boundaries.** No fixed destination is accepted for the full-width shift without target evidence. A one-byte physical width for designated storage is not established merely by its byte-valued source.

## Uncertainties

- **documented_only — Machine interface:** implicit input locations, complete argument lists, output channels, argument extension, and preservation rules.
- **documented_only — Arithmetic:** signed overflow, negative signed shifts, the full-width right shift, signed conversions, and numerical pointer interpretation.
- **documented_only — Character conversion:** destination-derived and extracted bytes when wider values exceed the character type’s range. Low-eight-bit preservation is an explicit conditional assumption, not an established universal behavior.
- **documented_only — Designated storage:** declaration, assignment width, extent, and persistence.
- **documented_only — Memory environment:** mappings, permissions, alignment, endianness, object boundaries, atomicity, and concurrency.
- **documented_only — Dependencies:** internal effects, ownership, retention, resource validity, failures, and continuation.
- **documented_only — Reachability and endpoint:** execution through every landmark and the runtime manifestation of the final interaction.

**Inferred intent:** repetition may reflect a structured interaction protocol. Its domain, purpose, and success criterion are unknown; this inference imposes no behavioral requirement.

## Evidence

Established static evidence consists of represented access widths, presented ordering, payload dependencies, address calculations, distinct retained outputs, consumer-input relationships, and the terminal indirect interaction.

The later sequence distinguishes six ordinary writes before the retained-scalar destination, three before the second-read-associated write, and four after the 32-bit-write interaction. Seven independent secondary-output forwardings are separate from the retained scalar’s four additional-input uses.

Comments, descriptive names, prior documents, and reviewer feedback are not independent behavioral evidence. A notice about omitted material establishes neither that material’s behavior nor complete reachability.

No tools, target-instruction inspection, dependency implementations, or runtime tests were used. Acceptance examples are arithmetic checks against the supplied representation, not observations of execution.
