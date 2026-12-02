<!-- Trusted provenance: F-b1ef83dfd4b8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b1ef83dfd4b8

## Purpose

F-b1ef83dfd4b8 specifies an interaction sequence whose externally visible effects include byte delivery to calculated addresses, two 16-bit memory observations, an assignment to fixed global storage, a direct 32-bit pointer write, and a terminal control transfer.

No application-level purpose is established. In particular, the available evidence does not justify describing the function as a reset routine, initializer, serializer, or hardware protocol. Storage labels and repeated patterns do not establish those meanings.

This contract describes relationships and ordering established by the supplied static representation. It does not guarantee that every represented operation is executable. Arithmetic validity, dependency behavior, address conversion, and storage accessibility can prevent later effects.

## Interface

### Entry inputs

There are no declared parameters. Observable behavior nevertheless depends on implicit entry state and dependency outputs:

- A control-link value used to select the initial indirect interaction.
- A signed 32-bit incoming scalar used in calculated destinations and later payload extraction.
- An incoming eight-bit payload.
- Primary dependency results, including signed 32-bit values, an unsigned 32-bit seed, uninterpreted 32-bit values, and one 64-bit value.
- Additional-register dependency outputs, including a pointer-like value, a signed 32-bit retained scalar, and other 32-bit values forwarded to consumers.
- Memory contents at the two observation addresses when those reads occur.

How entry state is supplied, and which combinations are valid, are **documented_only**. The absence of declared parameters does not make the function independent of caller state.

### Outputs and completion

No ordinary return value, success indicator, or recoverable error result is established. The observable outputs are completed memory accesses and dependency interactions.

The represented endpoint supplies zero and an execution-site value to F-unresolved-03, then uses its represented result as the target of F-unresolved-04. No ordinary return or restoration path is shown. Whether the endpoint terminates execution, faults, transfers control exceptionally, or behaves otherwise is **documented_only**.

### Widths, layout, and preconditions

The calculated payload stores are eight bits wide. The observations are each 16 bits wide. The direct pointer write is 32 bits wide. The fixed-global assignment receives an eight-bit value, but its destination declaration is absent; its storage-access width is therefore unresolved.

Calculated scales are not evidence of arrays or record boundaries. Only the observation offsets—56 bytes and 32 bytes—are established. No object sizes, field names, allocation extents, or address-distinctness requirements are supplied.

For any reached access to complete, its destination must admit the represented width, alignment, permissions, and address conversion. Those environmental requirements are not checked by the visible body.

Unsigned seed scaling remains 32-bit arithmetic: bits above bit 31 are discarded. Other calculations predominantly use signed 32-bit operands. Their scale factors describe numerical relationships only where the original operations are defined. Signed multiplication and left shifts must not be silently replaced with unbounded arithmetic or assumed modular arithmetic.

One calculation attempts a right shift by 32 on a 32-bit signed operand. This contract assigns it no numerical result.

Byte order, effective address width, pointer-to-integer conversion, argument extension, and signed interpretation of narrowed bit patterns are **documented_only**.

## Behavior

### Observable ordering

The visible body has one ordered path, without a visible loop, retry, validation branch, or recovery branch. Dependencies may still interrupt that path or fail to return.

The principal memory milestones occur in this order:

1. Five stores of the incoming byte, followed by one destination-derived byte.
2. Delivery of a retained seed-derived byte, including the first observation and fixed-global assignment.
3. One delivery of a separately extracted seed byte.
4. Delivery of an incoming-derived three-bit payload, including an unresolved arithmetic operation, retained-state destinations, the second observation, and the direct word write.
5. Four further byte stores, followed by remaining interactions and the terminal path.

These milestones do not imply adjacent calls. Numerous dependency interactions occur before and between them. Interactions without displayed arguments, and interactions whose results are not subsequently used, remain observable; they cannot be treated as inert.

### Payload identities

The represented delivery events divide into five families:

| Payload family | Delivery events | Required value relationship |
|---|---:|---|
| Incoming byte | 5 | The implicit entry byte |
| Destination-derived byte | 1 | The destination scalar’s low eight bits |
| Retained seed byte | 14 | The low eight bits of the unsigned seed scaled eightfold |
| Separately extracted seed byte | 1 | Seed bits 19–26 |
| Incoming-derived three-bit payload | 21 | Bits 29–31 of an incoming-derived 32-bit intermediate, where its bit pattern is established |

Bit zero is the least significant bit. The fourteen retained-seed events include the fixed-global assignment. The remaining forty-one deliveries are explicit one-byte stores.

Payload reuse is based on retained values, not re-reading prior destinations. A dependency that changes an earlier destination does not thereby change the payload used by a later delivery.

### Initial delivery requirements

Each of the first five byte destinations is eightfold a separately produced signed 32-bit result. After each store, its associated consumer receives two equal values, each 16,384-fold that same result.

The sixth destination has the same eightfold relationship, but its payload is derived from that destination rather than from the incoming byte. Its associated consumer receives the equal 16,384-fold pair followed by the full destination scalar. Narrowing the stored byte does not narrow this third argument.

Other interactions in this early region pass producer results scaled fourfold to consumers, and one forwards an uninterpreted primary result unchanged. These interactions do not establish additional explicit memory accesses by F-b1ef83dfd4b8.

### Retained seed delivery

The retained seed byte remains the same throughout its fourteen delivery events. Its destinations, in delivery order, have the following relationships:

- The unsigned seed scaled sixteenfold.
- The incoming signed scalar scaled 65,536-fold.
- Three separately produced signed results, each scaled 8,192-fold.
- An incoming-derived intermediate scaled 4,096-fold.
- A producer result scaled 8,192-fold at the first observation milestone.
- Fixed global storage.
- Six further producer results, each scaled eightfold.

The incoming-derived intermediate originates from signed multiplication of the incoming scalar by 32,768. Its retention does not establish that this multiplication is valid for every entry value.

The associated consumers preserve several distinct relationships. The seed-based destination is followed by two equal seed values scaled 32,768-fold. The incoming-scalar destination is followed by two equal values scaled 134,217,728-fold. Each of the first three 8,192-fold producer destinations is followed by two equal producer values scaled 16,777,216-fold. The intermediate-derived destination is followed by two equal intermediate values scaled 8,388,608-fold.

The observation consumer has a different interface, described below. The fixed-global assignment precedes a consumer receiving two displayed zeros. For the six subsequent eightfold destinations, the first five associated consumers receive equal 16,384-fold producer values; the sixth receives equal fourfold producer values.

These are conditional arithmetic relationships, not permission to collapse different signed operations into one mathematical multiplication.

### Memory observations

The first observation shares its producer with the immediately preceding 8,192-fold byte destination. Its 16-bit read starts 56 bytes beyond a base obtained by multiplying that same producer result by 4,096. The consumer receives the base first and the observed field value second.

The byte store precedes this read, and the read precedes consumer invocation. Using a fresh, independently produced base would violate the shared-origin requirement. An overlapping read must reflect the completed store under the environment’s memory semantics.

The second observation occurs later in three-bit propagation, after an ordinary eightfold byte store. Its address is 32 bytes beyond the retained pointer’s integer representation multiplied by 128. Its consumer receives only the observed 16-bit value as a displayed argument.

The second observation is therefore not a read directly through the retained pointer. Neither observation establishes a containing record or a storage boundary. Both observe memory at the time of the access, including any applicable effects of prior stores and intervening dependencies.

### Separate seed extraction

After the six post-global retained-seed stores, one eightfold producer-derived destination receives seed bits 19–26. Its associated consumer receives two equal fourfold producer values.

This payload is eight bits wide and ranges from zero through 255. The earlier restriction to the seed’s low 29 bits leaves ten bits after the extraction offset; the final byte delivery retains the low eight of those ten. It is not a three-bit payload.

An intervening consumer in this region receives a producer result scaled twofold rather than the more common fourfold relationship. The common scaling pattern does not override that exception.

### Three-bit propagation and retained state

The later payload has a different origin: the unsigned high byte of the incoming-derived intermediate, with that byte’s lowest five bits discarded. Where the intermediate has an established 32-bit pattern, this selects bits 29–31 and produces a value from zero through seven.

Later retention of this payload does not reduce it again. In particular, the final stores carry the same three-bit value, not a further-shifted value.

Eighteen of its twenty-one destinations are eightfold ordinary producer results. Three destinations instead depend on:

- The unresolved full-width shift.
- The retained pointer’s integer representation scaled 256-fold.
- Retained additional-register scalar state scaled 2,048-fold.

The exceptional destinations have observable placement within propagation. One ordinary store precedes the unresolved destination; another ordinary store precedes the pointer-derived destination. Six ordinary stores separate the pointer-derived destination from the retained-scalar destination. Three ordinary stores then precede the ordinary store paired with the second observation. One ordinary store follows that observation before the byte-and-word milestone. Four ordinary stores follow the word write.

Ordinary stores generally precede consumers receiving two equal producer values scaled 16,384-fold. That pair is not displayed after three particular ordinary stores: the fifth after the pointer-derived destination, the store following the second observation, and the third of the four post-word stores. Each instead has an immediately following interaction with no displayed arguments. The observation and word milestones also use their distinct interfaces.

The pointer-derived store precedes a consumer receiving two equal pointer-integer values scaled 524,288-fold. The retained-scalar store precedes a consumer receiving two equal retained scalar values scaled 4,194,304-fold.

The pointer-like value is an additional-register output, not an ordinary primary result. The retained scalar is captured from additional-register state during interactions after the pointer-derived store. That scalar later appears unchanged as the second argument of four separated interactions, each paired with a fresh producer result scaled fourfold.

Seven other interactions forward additional-register outputs as single displayed arguments. Other interactions forward primary results unchanged, including three such forwarding relationships before the arithmetic barrier. These output channels must not be conflated.

### Arithmetic barrier and wide result

Early in three-bit propagation, a signed 32-bit producer result is shifted left by two bits and then right by 32 bits. The latter count equals the operand width and has no established ordinary width-limited result.

Continuation past this point requires semantics not supplied by the evidence. If the environment supplies a result and permits continuation, the corresponding byte destination is twice that result, and the associated consumer receives two equal values scaled 4,096-fold from it. Zero, sign-filled results, and masked-count behavior are not interchangeable assumptions.

A later dependency produces a 64-bit scalar. Its consumer receives the low 32-bit portion first and the high 32-bit portion second. This is scalar partitioning, not evidence of two memory reads. The partitioned bit patterns are established; their signed argument interpretation remains dependent on the calling convention.

### Direct word update and endpoint

At the word milestone, one producer determines both an eightfold byte destination and a fourfold 32-bit word payload. The byte destination receives the retained three-bit payload first. The retained pointer itself then receives the word payload. No dependency interaction intervenes between these two explicit writes.

The following consumer receives three copies of the word payload. If the byte and word destinations overlap, the later word write can overwrite the earlier byte.

A subsequent primary result is forwarded unchanged in two equal argument positions. Separately, the retained word payload later appears as a consumer’s second argument, paired with a fresh fourfold producer result.

Four further byte stores follow the word write. Further dependency interactions precede F-unresolved-03 and the represented invocation of F-unresolved-04. No rollback, restoration, or ordinary return is established.

## Side effects

The explicit access inventory is:

- Forty-one calculated one-byte stores.
- One fixed-global assignment supplied with an eight-bit retained value.
- Two 16-bit reads.
- One 32-bit write directly through retained pointer-like state.

These counts describe represented events, not distinct addresses, guaranteed successful accesses, or memory activity inside dependencies.

Destinations may alias. Equal producer values or address conversion may select the same storage repeatedly. Earlier completed effects have no visible undo requirement if a later call or access cannot complete.

The global assignment establishes the supplied value at that event only. The consumer receiving two zeros, or any later dependency, may change the global.

No allocation, release, borrowing, ownership transfer, or lifetime-extension contract is established. Retaining a pointer does not prove that its target remains valid across dependencies. Unknown callees are not assumed to preserve globals, preserve storage, or refrain from releasing memory.

No visible bounds checks, null checks, synchronization, or transactional protection are supplied. Atomicity, concurrency safety, reentrancy, and device-memory semantics are **documented_only**.

## Dependencies

Only the subject function has a supplied resolved function ID. The following are document-local opaque references:

| Function ID | Established role |
|---|---|
| F-unresolved-01 | Initial indirect interaction, selected from incoming control-link state |
| F-unresolved-02 | Subsequent unresolved indirect interaction occurrences |
| F-unresolved-03 | Terminal operation receiving zero and an execution-site value |
| F-unresolved-04 | Final indirect invocation selected by the represented terminal-operation result |

The initial target uses a displacement of 4,094 from incoming control-link state. Subsequent indirect targets use embedded anchors with that displacement. These relationships do not resolve dependency identities.

F-unresolved-02 denotes a collection of occurrences, not one proven shared callee. Displayed interfaces range from no explicit arguments to three arguments, with primary, additional-register, and wide-result outputs.

Complete signatures, implicit inputs, preservation rules, memory effects, ownership behavior, and actual return behavior are **documented_only**.

## Acceptance examples

These are conditional static deductions, not executed tests. Each concerns a reached milestone with permitted arithmetic, address conversion, and access. They do not establish successful execution of the entire function.

1. **Incoming delivery:** A producer result of 3 selects destination 24. The incoming byte is stored before the associated consumer receives 49,152 in both displayed positions.

2. **Byte versus argument width:** A destination-derived producer result of 33 selects destination 264 and stores byte pattern 8. The consumer’s third displayed argument remains 264.

3. **Unsigned truncation:** Seed 0x10000021 selects first retained-seed destination 528 after 32-bit truncation and supplies retained byte 8. Retaining the high-order address bits would violate the established unsigned width.

4. **Shared observation origin:** Producer result 1 at the first observation milestone selects byte destination 8,192, observation base 4,096, and read address 4,152. The consumer receives the base before the observed 16-bit value.

5. **Extraction boundary:** Seed 0x07F80000 supplies separately extracted byte pattern 255. Restricting this delivery to zero through seven would be incorrect.

6. **Three-bit identity:** If the incoming-derived intermediate has established pattern 0xA0000000, the propagation payload is 5 and remains 5 in later stores. This does not establish reachability of that pattern under conventional defined signed arithmetic.

7. **Observation freshness:** If a read overlaps an earlier completed store, acceptance depends on the updated bytes and applicable byte order, not an entry-time snapshot. Intervening dependencies may also modify the storage.

8. **Global mutation:** A dependency may change the fixed global after its assignment. Requiring the assigned value to survive until the endpoint would add an unsupported preservation condition.

9. **Wide-result order:** Wide result pattern 0x1122334455667788 supplies 0x55667788 first and 0x11223344 second.

10. **Distinct pointer uses:** The pointer-derived byte address, the second observation address, and the direct word destination are different calculations. Substituting direct pointer dereference for either scaled-address access is not equivalent.

11. **Byte before word:** Producer result 7 at the word milestone selects byte destination 56 and word payload 28. The direct pointer write follows the byte store; the consumer receives 28 three times.

12. **Unresolved continuation:** Reaching the full-width shift does not establish destination zero or guarantee later effects. Reaching the terminal operation does not establish a particular fault or an ordinary return.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and global-storage meaning.
- The fixed global’s declared type and access width.
- Valid implicit entry states and the complete calling convention.
- Resolved dependency identities and complete signatures.
- Signed-overflow, negative-operand shift, and full-width-shift semantics.
- Pointer representation, integer conversion, address width, and alignment.
- Byte order and argument-extension rules.
- Storage validity and global preservation across dependencies.
- Ownership, allocation, and release behavior.
- Exception handling and actual terminal behavior.
- Behavior of material absent from the supplied representation.

**Inferred intent:** repeated retained-value delivery is consistent with propagation of state through multiple interactions. This interpretation establishes no protocol, object model, or success condition.

## Evidence

**Established static evidence:** the supplied body supports the access counts, represented widths, payload origins, shared-producer relationships, destination scales, observation offsets, retained-state reuse, argument order, write-before-read ordering, byte-before-word ordering, and terminal control-transfer representation described above.

The global assignment supplies an eight-bit value without a destination declaration; its access width cannot be established from that assignment alone.

Comments, labels, prior prose, and reviewer feedback are not independent evidence of runtime behavior. An annotation concerning omitted material does not establish that material’s effects.

No tools, external implementation inspection, dependency inspection, or runtime tests have been performed. Acceptance examples are static deductions only.
