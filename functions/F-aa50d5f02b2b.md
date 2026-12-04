<!-- Trusted provenance: F-aa50d5f02b2b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-aa50d5f02b2b

## Purpose

F-aa50d5f02b2b performs an ordered sequence of indirect calls, address-derived memory updates, and shared-state observations, followed by an unconditional repeating tail.

Its application-level purpose is not established. Repeated clearing operations could suggest initialization or configuration, but that is **inferred intent**, not a behavioral guarantee. Symbolic names in the supplied material do not establish reset, supervisor-service, or memory-management semantics.

The established contract is execution-oriented:

- Explicit arguments and additional incoming machine state affect execution.
- Four indirect calls precede the first direct memory write.
- Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words.
- Addresses come from argument arithmetic, shared-state reads, memory contents, and dependency outputs.
- Separate reads and repeated writes remain separate observable events.
- If execution reaches the final loop and every subsequent operation completes normally, the function continues indefinitely rather than returning.

This describes the supplied static representation. Reachability and validity on the original platform remain unresolved.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption is visible. |
| Second | Opaque 32-bit value | No explicit consumption is visible. |
| Third | Pointer to nominally signed 16-bit storage, used through 32-bit numeric address arithmetic | Supplies a direct store address and operands for constructing other addresses and values. |
| Fourth | Opaque 16-bit value | Supplies repeated opening halfword writes. |

There is no visible length, capacity, validation flag, or error-output argument.

Multiplying the third argument’s numeric address by 2, 64, or 128 constructs an **absolute address**. These operations are not ordinary indexing relative to the original pointer.

### Additional incoming state

Execution also consumes:

- An incoming control-related value used to form the first indirect-call target.
- An incoming 32-bit value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for early stores.

Their machine-level calling convention and initialization requirements are unknown. The signed halfword is not visibly loaded through the third argument.

### Outputs and completion

No explicit return value or normal return operation is represented. Outputs consist of memory effects, shared-state changes, dependency invocations, and continued execution.

An indirect dependency may fail, not return, or transfer control elsewhere. The function provides no visible recovery contract for those cases.

### Execution requirements

Uninterrupted execution requires valid executable call targets, suitable calling conventions, and accessible addresses for every reached access width. Alignment, permissions, object lifetime, and any device-access restrictions must be satisfied externally.

No explicit null, bounds, alignment, permission, or executable-target validation is visible.

## Behavior

### Widths, arithmetic, and observation rules

Address-bearing calculations are represented at 32 bits. Stores narrow values to 8, 16, or 32 bits as indicated. Some dependency results are represented as 64 bits and split into low and high 32-bit components.

“Low byte” and “low halfword” mean the least significant 8 and 16 bits. Unsigned right shifts are logical. Byte order is not established.

Several address calculations involve signed conversions, multiplication, or left shifts. Their portable overflow semantics are unknown. Conclusions involving overflow or discarded high bits are conditional on a **32-bit wrapping machine interpretation**.

The following neutral labels identify shared observations without assigning application meaning:

- **Address-source state:** the shared integer read three times during the opening clearing phase.
- **Clear-state storage:** the shared storage explicitly cleared at several earlier boundaries.
- **Scratch state:** the shared storage initially assigned zero, read later, cleared again, and subsequently reread.
- **Destination state:** the shared symbol independently read three times to select destinations.
- **Reduced-result state:** shared storage assigned a dependency result shifted right by 18.

These labels do not establish distinct, nonoverlapping objects. Shared-symbol widths and overlap remain uncertain.

### Opening calls and writes

Four indirect calls occur before the first direct store. The first receives twice the third argument’s numeric address and the additional incoming 32-bit value shifted left by four. The third again receives the doubled address, together with the previously computed doubled value. The second and fourth show no explicit operands; that does not prove absence of machine-level inputs.

After those calls return:

1. The fourth argument is stored as a halfword at twice the third argument’s address.
2. The incoming signed halfword shifted left by five is stored through the third argument.
3. Eight alternating pairs of halfword stores target 128 and 64 times the third argument’s address.

At the 128-times destination, the first four writes contain the fourth argument and the next four contain zero. At the 64-times destination, the first write contains the shifted incoming halfword; the remaining seven contain the low halfword of the third argument’s address shifted left by seven.

These are distinct writes, including when addresses alias or repeated values leave final contents unchanged.

### Three opening shared reads and their consumers

Before the first shared-address clearing store, address-source state is evaluated **three separate times**, in this order:

1. The first observation is retained for the later large-scale destinations.
2. The second supplies a destination scaled by 32.
3. The third supplies the destination scaled by 64.

The clearing stores then occur in this order:

- Zero halfword at 64 times the **third** observation.
- Zero halfword at 32 times the **second** observation.
- Zero halfwords at 1,048,576 and 524,288 times the **first** observation.
- The same two first-observation destinations cleared again, in that order.

A single snapshot is not an equivalent description. The representation does not, however, establish volatile-access semantics or the mechanism by which these observations might differ.

### Early call chains and halfword transformations

Clear-state storage is cleared before a sequence of zero-operand and result-propagating calls, cleared again after the first four calls, and cleared again before the first substantial split-result chain. One intervening result is forwarded both directly and shifted left by eight.

The middle phase repeatedly derives address-bearing values from high 32-bit components of split results, commonly by shifting them left by 16. Halfword destinations include twice such an address, the address itself, and the address plus an offset obtained by retaining its low 24 bits and shifting right by 14.

Later groups add destinations at 256 times a derived address and at that scaled address plus a separate call result. Values include zero, narrowed shifted addresses, and a narrowed field assembled by masking to 30 bits, shifting right by 20, then left by 15.

Under 32-bit wrapping semantics, an address formed by shifting left by 16 has a zero low halfword. Further left shifts by eight or ten therefore also narrow to zero. This simplifies some **stored values**, not the addresses or the number of writes.

After additional derived-address stores, clear-state storage is cleared again. A subsequent phase establishes local zeros and performs twelve halfword stores whose destinations all reduce to address zero. Clear-state storage is then cleared once more.

Further dependencies supply ordinary results and additional machine-state outputs used as halfword destinations. The represented clearing groups contain two stores through the first such destination, three subsequent groups of four stores, and a final group of two stores.

The complete intermediate call-operand trace is **documented_only** in this contract: these paragraphs describe its established access patterns and boundaries, not an exhaustive replacement oracle for every middle-phase invocation.

### Selector-based byte transitions

The first assignment to scratch state occurs after the final clearing group. Its assigned expression evaluates to zero.

The function then enters a long series of word updates and selector-mediated byte writes. A selector is an unsigned byte read from a computed address; its numeric value selects an absolute byte destination 17 bytes beyond it. Such destinations range from 17 through 272 inclusive.

An opening call-result-derived word destination, four times a result plus 20, is cleared. Later calls produce a value shifted left by two; its low byte is written using a selector read from address 1. After intervening calls, address 1 is read again and the newly selected destination is cleared.

The following sequence repeatedly:

- Reads a word at a computed base plus four.
- Writes its low byte through a separately computed selector.
- Invokes dependencies.
- Obtains a fresh selector and clears its selected destination.

Selector addresses are not uniform. They include bases scaled by 1,024 plus one, doubled or quadrupled prior values plus one, and addresses derived from high result components. Some word-source bases advance by eight; others are replaced by call results or selector-derived values.

Accordingly, this is not one fixed array traversal or guaranteed write-and-restore operation. Exact enumeration of this extended selector sequence remains **documented_only**; it must not be replaced by a claim that every clear targets the preceding write.

### First destination-state observation and ensuing word updates

During the selector sequence, **destination-state observation 1** independently reads the shared destination symbol. Its value selects a zero-byte destination at that value plus 17.

That saved observation also supplies subsequent call operands, including a left shift by two. After further calls, a byte is read at twice the saved observation plus one; that new selector chooses another zero-byte destination.

The sequence later transitions to word writes. A recently observed selector is stored at four times itself plus 20. After calls, it is stored again at four times a new call result plus 20. Another result supplies both a value scaled by four and a destination scaled by sixteen plus 20.

Subsequent word reads include masked, shifted address calculations. Their results drive selector writes and later word updates. Direct paired byte writes also occur at computed bases plus 17 and plus one.

### First scratch-state reread

After a word write based on a high result component, **scratch-state observation 1** reads the shared scratch storage. This is separated from its initial zero assignment by many calls and memory effects.

The observation is retained across further calls, shifted left by five, and stored as a word at four times a later call result plus 20. It is not safely replaceable with the initial zero.

More word and selector updates follow. A call-produced value establishes a computed base used for subsequent direct byte operations and word reads.

### Literal byte writes and separate address-68 observations

At that computed base, the representation establishes this ordered transition:

- A 32-bit word is read from the base and shifted left by ten.
- Byte **8** is written directly at the base plus 17.
- **Absolute-address-68 observation 1** reads a 32-bit value for the second explicit operand of F-unresolved-02. Its other two explicit operands are the shifted word.
- Four further indirect calls execute.
- Byte **5** is written directly at the **same retained base plus 17**.
- **Absolute-address-68 observation 2** independently reads a 32-bit value for the second explicit operand of F-unresolved-03. Its first operand is a newly obtained result shifted left by two.

The second fixed-address observation is not reuse of the first. The byte stores are direct writes at a retained base, not selector-mediated writes. Their literal values and order are established regardless of application purpose.

More word writes follow at call-derived bases scaled by sixteen or four, each with displacement 20. Subsequent selector writes include a result-derived byte followed, after calls and a fresh selector read, by zero.

### Later paired-word and selector operations

A later computed region is read at word offsets zero and four. The first word determines a selector address scaled by 1,024 plus one; the low byte of the second word is written to the selected destination. An address 12 bytes beyond that region is passed to dependencies.

After calls, the selector is reread and its selected destination cleared. Another result supplies a direct byte destination at four times that result plus 28, receiving the low byte of the scaled address. Separate selector-based clears occur before and after another call group.

A subsequent region is again read at offsets zero and four. Its first word drives a selector address; its second supplies both a low-byte write and, after calls and another selector observation, a write containing the low byte of that word logically shifted right by 22.

### Scratch clear and the two late destination-state observations

Scratch state is explicitly cleared. Five calls then execute, and a word at four times a result plus 20 is cleared.

**Scratch-state observation 2** occurs next. Its saved value survives another five calls.

**Destination-state observation 2** then selects a byte destination at its value plus 17. That destination receives the low byte of scratch-state observation 2. The saved scratch value also supplies later call operands, including left shift by two and logical right shift by six.

After intervening calls, **destination-state observation 3** independently selects another destination at its value plus 17. That byte receives the low byte of the saved scratch observation logically shifted right by 22. The two destination observations need not agree.

The third destination observation is retained and scaled by 64 to select a word read. The word obtained is written at four times itself plus 20.

Only then does **scratch-state observation 3** occur. Its value, multiplied by 33,554,432, selects a destination retained across five calls. The previously read word is stored at that destination plus 20. This third scratch observation is independent of both the earlier assignment and the second observation.

### Later fixed-address reads and reduced results

A subsequent result supplies a selector-based write of its low shifted byte, followed after calls and a selector reread by a masked-and-shifted byte.

**Absolute-address-68 observation 3** then supplies a 32-bit value stored at eight times a newly obtained call result plus 20. Calls separate this observation from the earlier two.

The result’s low 30 bits, shifted right by 20, subsequently select a **different word read at that reduced value plus 68**. Its contents are copied to four times another result plus 20. This is not necessarily an access to absolute address 68; it coincides only when the reduced value is zero.

Later, an unsigned call result shifted right by 18 is assigned to reduced-result state. At that assignment its range is 0 through 16,383. A further logical right shift by 19 necessarily produces zero. Another independently obtained result is also reduced by 18 bits later; it is not the same observation.

Additional selector clears, word writes, and call-result-derived updates precede the loop.

### Repeating-tail state and dependencies

Before the loop, a call result shifted left by two establishes the **original shifted value**. A selector byte is read from address 1, and its selected destination receives that value’s low byte.

The loop carries two distinct dependencies: a shifted call-derived value and the most recently observed selector.

On the first iteration, F-unresolved-04 receives:

- The original shifted value as its first explicit operand.
- The pre-loop selector shifted left by 18 as its second explicit operand.

Four further calls execute. The selector at address 1 is then **reread**, and its selected destination receives the low byte of the original shifted value logically shifted right by 22.

F-unresolved-06 next receives the latest call result shifted left by two. Four more calls execute; the final result shifted left by two becomes the first operand carried into the next iteration.

On subsequent iterations, F-unresolved-05 receives that newly call-derived shifted value and the **preceding iteration’s selector reread shifted left by 18**. Each iteration rereads address 1 before its byte store, and that observation supplies the corresponding second operand in the following iteration.

Only the first iteration’s stored byte depends on the original shifted value. Later iterations store zero, while newly call-derived shifted values continue flowing into calls. The original value is not replaced by those new values for byte extraction.

The initial and recurring head targets are constructed differently; their identities are not assumed equal. No exit or completion return is represented.

## Side effects

Direct effects include ordered halfword, byte, and word writes; repeated shared-state clears; and assignment to reduced-result state. They are not atomic as a group.

No complete final-memory postcondition exists: calls may mutate memory, addresses may alias, and the represented path continues indefinitely.

No direct allocation or release is identifiable. Dependencies may nevertheless allocate, release, retain pointers, transfer ownership, or invalidate storage. No borrowed-buffer or lifetime guarantee is established.

There is no visible error result, rollback, or cleanup path. A fault may leave prior effects intact. Thread safety, reentrancy, interrupt safety, barriers, and device ordering remain unknown.

## Dependencies

Opaque dependency IDs denote unresolved call roles, not proven executable identities:

| ID | Role |
|---|---|
| F-unresolved-01 | First call, targeted using incoming control state. |
| F-unresolved-02 | Call consuming address-68 observation 1 after byte 8. |
| F-unresolved-03 | Call consuming address-68 observation 2 after byte 5. |
| F-unresolved-04 | Initial loop-head call. |
| F-unresolved-05 | Recurring loop-head call. |
| F-unresolved-06 | Loop call following each selector-mediated byte store. |

Other indirect calls remain **documented_only** without resolved identities. Similar target construction does not prove common identity or signature.

Calls expose zero to four explicit operands, ordinary results, split 64-bit results, and additional machine-state outputs. None is assumed to preserve shared storage, maintain pointer validity, release memory, or return normally.

## Acceptance examples

These are conditional static examples, not executed tests.

- **Opening writes:** With third-argument address 256, fourth argument 46,687, and incoming signed halfword 3, the opening writes include 46,687 at address 512 and 96 at address 256. The alternating destinations are 32,768 and 16,384, with the counts and values specified above.
- **Three shared observations:** If address-source observations are 1, 2, and 3 respectively, the first two shared clearing destinations are 192 and 64. The remaining four destinations alternate 1,048,576 and 524,288. One snapshot cannot produce this trace.
- **Literal transition:** If the retained direct-write base is 4,096, byte 8 and later byte 5 are written at 4,113. If the first two address-68 observations differ, their respective calls receive different second operands.
- **Late destination changes:** If destination-state observations 2 and 3 are 100 and 200, the corresponding byte writes target 117 and 217. Their values derive from one retained scratch observation, not a fresh scratch read.
- **Loop carry:** If the pre-loop selector is 7 and the first loop reread is 9, the first head call receives second operand 1,835,008; the next receives 2,359,296. A different reread changes both the current byte destination and the next iteration’s operand.
- **Invalid access:** If address zero rejects a reached halfword write, continuation is not guaranteed. No represented fallback or rollback repairs earlier effects.

## Uncertainties

The following remain **documented_only**: exact machine-level signature; hidden inputs and outputs; indirect dependency contracts; signed overflow and pointer-conversion rules; byte order; address mappings; alignment and fault behavior; shared-symbol widths and overlap; concurrency guarantees; ownership effects; omitted or inaccurately recovered control flow; and application purpose.

The extended middle call trace and selector sequence are explicitly incomplete here. Their summaries do not authorize arbitrary reordering, removal of repeated accesses, or invented dependency behavior.

## Evidence

The evidence is the supplied static representation, not the prior draft or reviewer assertions. It establishes the described widths, distinct shared observations and consumers, literal byte transition, fixed-address rereads, narrowing relationships, and cross-iteration dependencies.

Warnings about removed regions and overlapping symbolic storage limit confidence in recovered reachability and layout. They do not justify suppressing represented effects or inventing missing behavior.

No implementation inspection beyond the supplied material, runtime execution, or tests have been performed. Acceptance examples are conditional deductions, not observed outcomes.
