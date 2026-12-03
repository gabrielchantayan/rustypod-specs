<!-- Trusted provenance: F-2b3aa2fb65e3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2b3aa2fb65e3

## Purpose

F-2b3aa2fb65e3 performs an ordered sequence of indirect dependency interactions and computed-address memory accesses. Its behavior depends on implicit entry values, dependency results, retained secondary state, and accessible memory. The represented endpoint invokes a facility marked as non-returning.

No application-level purpose is established. Initialization, reset, decoding, traversal, and cleanup are not contractual interpretations.

This specification distinguishes:

- **Established static evidence:** access widths, value origins, retention relationships, argument order, and ordering supported by the supplied representation.
- **Inferred intent:** possible explanations that impose no acceptance requirement.
- **documented_only:** unresolved behavior for which no numerical result or operational guarantee is supplied.

Every effect is conditional on execution reaching it. The evidence does not establish a fully reachable, well-defined invocation through the complete sequence. No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface declares no parameters but consumes implicit inputs.

| Input | Behavioral role |
|---|---|
| Incoming control-link state | Selects the first indirect target through an address displacement. |
| Incoming eight-bit value | Supplies the first five explicit byte-write payloads. |
| Incoming signed 32-bit integer | Supplies an entry-derived destination, duplicated arguments, and a retained multiplication result. |
| Primary dependency results | Supply computed destinations, forwarded arguments, retained payload material, and a late stored word. |
| Secondary post-call state | Supplies a retained pointer, a separately saved signed operand, and independently forwarded words. |
| Memory and global state | Supply two direct 16-bit reads and receive direct writes and an assignment. |

Observable outputs are dependency interactions, memory effects, dependency effects, and terminal control behavior. No returned value, status code, completion flag, or rollback result is established.

An interaction with no explicit arguments in the representation is not necessarily free of implicit inputs. The actual calling convention and the mechanism producing secondary state are **documented_only**.

### Widths and retained values

The following are descriptive contract terms, not implementation identifiers:

- **Entry byte:** the incoming eight-bit payload.
- **Entry integer:** the incoming signed 32-bit integer.
- **Producer word:** a retained unsigned 32-bit primary dependency result.
- **Recurring byte:** the low eight bits of eight times the producer word.
- **Entry product:** the represented signed 32-bit result of multiplying the entry integer by 32,768.
- **Three-bit payload:** bits 29–31 of the entry product’s 32-bit representation, interpreted as zero through seven.
- **Shared secondary pointer:** one retained secondary pointer value used in three separated access events.
- **Saved secondary operand:** a distinct signed 32-bit secondary value retained for a destination calculation and four later argument pairs.
- **Saved word value:** four times a late signed 32-bit primary result, retained for a 32-bit write and later arguments.

Ordinary scalar operands are represented as 32 bits. One dependency result is represented as 64 bits and subsequently divided into two 32-bit argument words.

Unsigned 32-bit shifts retain the low 32 bits. Signed multiplication and signed left shifts do not acquire unconditional wraparound semantics here. Scaling relationships apply only when the represented operation has a defined interpretation. Negative signed shifts, overflow, and pointer conversions require additional semantic evidence.

An eight-bit payload specifies a bit pattern. Signed-character conversion details remain unresolved where relevant. Computations using signed 32-bit pointer conversions do not establish the platform’s general pointer width or justify truncating arbitrary pointers.

### Preconditions and errors

For each reached event, indirect targets must be executable under the actual calling convention, and memory must permit the specified access width. Required alignment, arithmetic, conversion, and lifetime conditions must hold.

No explicit null check, bounds check, alignment check, arithmetic-error check, or target validation is established. Zero-valued operands receive no visible special treatment.

Dependency failures and invalid accesses have no established error-mapping or recovery contract. Earlier effects are not required to be restored if execution stops.

## Behavior

### Overall order

The represented sequence has no explicit loop or conditional success/failure branch. Repeated interactions are separate events, not an iteration interface.

The direct byte writes occur in this order:

1. Five writes of the entry byte.
2. One address-derived byte write.
3. Thirteen writes of the recurring byte.
4. One independent extraction from the producer word.
5. Twenty-one writes of the three-bit payload.

This gives **41 explicit eight-bit writes**, excluding the distinguished global assignment.

The first byte write follows four indirect interactions. For dependency-derived destinations, the dependency production of the address material precedes its use. This is not a universal dependency-result address rule:

- The incoming-integer write derives its destination from implicit entry state.
- The entry-product write derives its destination from the retained multiplication result.
- Other exceptional destinations use retained secondary state rather than a fresh primary result.

Calls occurring before these entry-derived writes do not become their address producers merely because they precede them.

Dependency interactions also occur between the described access events, including calls whose results are discarded. Those interactions remain observable; no purity, harmlessness, or removability is established.

The ordering below is execution order, not a guarantee of atomicity, inter-thread visibility, or memory barriers.

### Opening writes

Each of the five entry-byte events uses a fresh signed 32-bit primary result:

- Destination: eight times that result.
- Payload: the unchanged entry byte.
- Following interaction: two equal arguments, each 16,384 times that result.

Fresh producing interactions do not imply different values or destinations. Coincident destinations do not collapse the five writes into one.

The sixth byte write also uses eight times a fresh signed primary result as its destination. Its payload is the low byte of that scaled destination operand, not the entry byte.

Its following interaction receives three arguments in order: two copies of 16,384 times the primary result, followed by the scale-eight destination operand.

### Recurring-byte phase

All thirteen writes use the recurring byte retained from the producer word. New dependency results determine some destinations but do not replace this payload source.

The rows below give their order within the phase. Repeated rows represent distinct events with fresh primary results.

| Recurring-byte event | Destination | Following interaction |
|---|---|---|
| 1 | Producer word scaled by 16 | Two copies of producer word scaled by 32,768 |
| 2 | Entry integer scaled by 65,536 | Two copies of entry integer scaled by 134,217,728 |
| 3–5 | Fresh signed primary result scaled by 8,192 | Two copies of that result scaled by 16,777,216 |
| 6 | Retained entry product scaled by 4,096 | Two copies of entry product scaled by 8,388,608 |
| 7 | Fresh signed primary result scaled by 8,192 | Earlier-read consumer described below |
| 8–12 | Fresh signed primary result scaled by eight | Two copies of that result scaled by 16,384 |
| 13 | Fresh signed primary result scaled by eight | Two copies of that result scaled by four |

Event 1 uses unsigned 32-bit scaling. The other rows retain the signed-arithmetic qualifications under Interface.

The entry product is computed before event 2 and retained for event 6. Event 6 does not use the primary result of a nearby call. Its high byte is extracted after the associated consumer interaction; that retained material later supplies the three-bit payload.

#### Earlier read and global assignment

At recurring-byte event 7, the byte write precedes a **16-bit read**. The read address is 4,096 times the same primary result, plus 56 bytes. The consumer receives the scale-4,096 base first and the read quantity second.

The byte destination, scaled by 8,192, is not the read base.

After this read and intervening dependency interactions, the recurring byte is assigned to a distinguished global destination. The immediately following interaction receives two zero-valued arguments. Recurring-byte events 8–13 occur later.

The assignment establishes a byte-valued source, not the global destination’s storage width or conversion rules. Its name supplies no reset semantics. The following dependency may alter the global immediately.

### Independent producer-word extraction

After the recurring-byte phase, one write carries original bits 19–26 of the producer word. Bits above that range do not survive final eight-bit narrowing.

Its destination is eight times a fresh signed primary result. Its following interaction receives two copies of four times that fresh result.

Payload and destination therefore have separate producer origins. The retained producer word must not be replaced by the newer address-producing result.

### Three-bit phase

All twenty-one writes carry the same three-bit payload. The initial extraction selects the upper three bits of the entry product’s high byte. Later retention of the extracted value does not repeatedly shift an already extracted payload.

An **ordinary event** in this phase has a destination eight times a fresh signed primary result and a following interaction receiving two copies of that result scaled by 16,384.

The phase’s access-event order is:

| Event | Access contract |
|---|---|
| 1 | Ordinary |
| 2 | Unresolved full-width-shift destination |
| 3 | Ordinary |
| 4 | Shared-secondary-pointer scaled destination |
| 5–8 | Ordinary |
| 9 | Scale-eight primary-result destination; following interaction has no explicit arguments |
| 10 | Ordinary |
| 11 | Saved-secondary-operand destination |
| 12–14 | Ordinary |
| 15 | Scale-eight primary-result destination, followed by the later 16-bit read |
| 16 | Scale-eight primary-result destination; following interaction has no explicit arguments |
| 17 | Scale-eight primary-result destination, followed by the 32-bit word write |
| 18–19 | Ordinary |
| 20 | Scale-eight primary-result destination; following interaction has no explicit arguments |
| 21 | Ordinary |

There are thirteen ordinary events and eight exceptional events. A scale-eight destination alone does not imply a duplicated two-argument consumer.

#### Shared secondary pointer: three retained uses

One retained secondary pointer value supplies all of the following, in order:

1. **Event 4:** its represented signed 32-bit conversion supplies the destination scaled by 256. The following interaction receives two copies of that converted operand scaled by 524,288.
2. **Event 15:** that same retained pointer’s signed 32-bit conversion supplies a read address scaled by 128, then increased by 32 bytes.
3. **Event 17:** the original retained pointer itself is the destination of the 32-bit word write.

These are uses of the same pointer value, not three event-specific secondary pointer results. Later secondary outputs must not replace it.

Retention of pointer identity does not establish retention of storage contents or validity. Intervening dependencies may mutate, release, remap, or otherwise invalidate pointed-to storage. Each access still requires validity when reached.

The event-15 read is **16 bits wide**. Its preceding three-bit byte write uses a destination independently derived from a fresh primary result. The consuming interaction receives the read quantity as its single explicit argument.

The read is not simply 32 bytes beyond the unscaled pointer. Neither transformed address is established to lie within the same object as the original pointer.

#### Saved secondary operand

A separate signed 32-bit secondary operand is captured after the shared-pointer scaled event and before its later consumers.

At event 11 it supplies:

- Destination: saved operand scaled by 2,048.
- Following interaction: two copies of saved operand scaled by 4,194,304.

Four later interactions receive a fresh primary result scaled by four as their first argument and this unchanged saved operand as their second.

The saved operand must not be refreshed from newer secondary state or conflated with the shared secondary pointer.

#### Unresolved shift destination

Event 2 depends on a represented signed 32-bit left shift by two followed by a right shift by 32. A shift count equal to the represented width has no established numerical interpretation.

The unresolved intermediate supplies a destination scaled by two and duplicated consumer arguments scaled by 4,096. Their numerical values are **documented_only**.

The payload and producer-before-write-before-consumer order remain established. Even zero input does not justify choosing a numerical result. Zero filling, sign filling, unchanged bits, and architecture-specific count masking are not acceptance requirements.

### Other dependency value relationships

Interactions outside the access tables distinguish:

- Four times a primary result.
- Twice a primary result.
- An unchanged primary result.
- A result returned by an intermediate dependency that already consumed a scaled primary result.
- Independently produced secondary words forwarded unchanged.

These relationships are not interchangeable. Forwarding an original primary result instead of the intermediate dependency’s result changes the observable argument.

The represented 64-bit result is forwarded as two 32-bit words, **low word first, high word second**. This is argument order, not memory byte order. Signed interpretation and conversion of words with their top bit set remain dependent on the unresolved interface semantics.

### Late word write and endpoint

At three-bit event 17, a fresh signed primary result supplies both the scale-eight byte destination and the saved word value, equal to four times that result.

The direct-access order is:

- Write the three-bit byte.
- Write the saved word value as a **32-bit quantity through the shared secondary pointer**.
- Invoke the following interaction with three copies of the saved word value.

No dependency interaction separates these two direct writes. Their destinations may overlap.

A subsequent interaction receives two unchanged copies of another primary result. Later, a paired interaction receives a fresh primary result scaled by four first and the saved word value second. This second argument is not the earlier saved secondary operand.

If the endpoint is reached, F-opaque-02 is invoked with a zero selector and embedded context value 0x08809214. It is represented as non-returning. An additional indirect invocation through a target attributed to that facility is also represented, but its separate reachability is unresolved.

Normal return, a particular trap, signal, exception, or operating-system response is not established.

## Side effects

| Direct effect | Inventory |
|---|---|
| Byte writes | 41 accesses of eight bits |
| Reads | Two accesses of 16 bits |
| Pointer-based word write | One access of 32 bits |
| Distinguished global assignment | One assignment with byte-valued source; destination width unresolved |

Dependency effects are additional and unspecified.

Both read quantities have unresolved signed interpretation and extension into the dependency interface. No full record layout, array extent, minimum allocation size, or disjointness guarantee follows from their offsets.

Destinations may overlap other writes, reads, the global, or dependency-accessed memory. Such overlap does not remove earlier events. For overlapping event-17 destinations, the byte write precedes the word write; the resulting memory pattern depends on overlap, byte order, alignment, and access semantics.

No explicit allocation, release, ownership transfer, reference-count change, lifetime extension, synchronization, transaction, or rollback is established. Dependencies are not assumed to preserve globals or storage lifetimes.

The shared pointer’s retained identity is an established value relationship, not an ownership or lifetime guarantee.

## Dependencies

| Opaque function ID | Established role | Unresolved contract |
|---|---|---|
| F-opaque-01 | Document-local family of indirect interactions | Individual targets, signatures, effects, ownership, preservation, errors, and termination |
| F-opaque-02 | Endpoint facility represented as non-returning | Actual signature, platform action, and reachability of the attributed subsequent invocation |

F-opaque-01 does not denote one common callee. Separate interactions may select different targets.

The first indirect target uses incoming control-link state displaced by 4,094 bytes. Subsequent targets use embedded code-relative state with that displacement. This selection relationship neither validates the targets nor establishes a public calling interface.

No unknown dependency is assumed to preserve globals, allocation lifetimes, pointed-to contents, or unspecified secondary state. Conversely, unspecified dependency behavior does not authorize replacing explicitly retained values with newer outputs.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes the specified event is reached and the relevant arithmetic, conversions, and accesses are valid. They do not prove a well-defined complete invocation.

1. **Entry-byte preservation.** Entry byte 0xA5 and opening-event primary result 3 require a write of 0xA5 at address 24. The following consumer receives 49,152 twice.

2. **Address-derived payload.** Primary result 35 at the address-derived event requires byte pattern 0x18 at address 280. The consumer receives 573,440, 573,440, and 280, in that order.

3. **Unsigned retained payload.** Producer word 0x21 yields recurring byte 0x08. The first recurring-byte destination is 0x210; duplicated consumer arguments are 0x108000.

4. **Entry-derived destination.** Entry integer 1 requires the incoming-integer recurring-byte write at address 65,536 and duplicated arguments 134,217,728. A preceding dependency result of 7 does not change that destination. The separately retained entry product is 32,768; its later address use must not be replaced by a newer primary result.

5. **Independent extraction boundary.** Producer words 0x00080000 and 0x08080000 both yield extracted byte 1. Their differing bit 27 is discarded by narrowing. The destination still comes from a separate primary result.

6. **Earlier read ordering.** Earlier-read primary result 1 requires the recurring-byte write at 8,192 before the 16-bit read at 4,152. Its consumer receives base 4,096 first and the read quantity second; extension of that quantity remains unresolved.

7. **Stable three-bit payload.** At the reached extraction phase, entry-product pattern 0x60000000 yields payload 3. Subsequent three-bit writes continue to carry 3, not repeated reductions of 3 toward zero.

8. **Shared pointer retention.** If the shared pointer’s signed conversion yields 2, event 4 uses destination 512 and duplicated arguments 1,048,576. Event 15 reads 16 bits at address 288. Event 17 writes through that same retained pointer itself. New secondary pointer values from intervening calls do not replace it. Storage validity remains a separate precondition at each access.

9. **Saved operand distinction.** Saved secondary operand 2 requires event-11 destination 4,096 and duplicated arguments 8,388,608. A later paired consumer with primary result 5 receives 20 and 2, regardless of newer secondary outputs.

10. **Wide-result order.** Result pattern 0x1122334455667788 is forwarded as 0x55667788 followed by 0x11223344, without prescribing memory endianness.

11. **Late retained word.** Event-17 primary result 5 requires the byte write at address 40 before a 32-bit store of 20 through the shared pointer. The immediate consumer receives 20 three times; the later saved-word consumer receives 20 second.

12. **Unresolved behavior stays unresolved.** Acceptance does not demand a numerical full-width-shift destination, persistent global contents after a dependency call, normal return, or a particular platform failure report.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, legal entry states, and production mechanism for secondary state.
- Reliability of the represented function boundary and complete linear reachability.
- Individual dependency identities and contracts.
- Signed overflow, negative signed shifts, pointer conversions, and full-width shift behavior.
- Signed-character conversion where applicable.
- Signed interpretation and interface extension of the two 16-bit reads.
- Memory mappings, permissions, alignment, aliasing, byte order, and atomicity.
- Global destination width, conversion, meaning, and persistence.
- Dependency allocation, release, mutation, preservation, and non-return behavior.
- Exact endpoint mechanism and subsequent invocation reachability.

The shared secondary pointer’s identity across its three uses is established; its validity and contents across intervening dependencies are not.

A modular machine interpretation might explain some arithmetic, but that is **inferred intent**, not a universal acceptance rule. No business-level interpretation is required.

## Evidence

The supplied static representation supports the access inventory, payload origins, scaling relationships, argument ordering, and retained-value distinctions described here.

The repeated use of one secondary pointer value supports its shared identity across the scale-256 byte destination, the scale-128-plus-32 read, and the direct 32-bit store. Separate secondary outputs support distinct forwarding and saved-operand relationships.

The two entry-derived recurring-byte destinations depend on implicit entry state and its retained product, rather than dependency-produced address operands.

Unsigned bit selection supports the recurring byte, independent producer-word extraction, and three-bit payload relationships. Explicit access widths support the two 16-bit reads and the 32-bit pointer store. The global assignment alone does not establish destination width.

Dependency bodies, verified calling conventions, the global declaration, memory maps, and runtime observations are absent. Comments, prior prose, labels, and reviewer feedback are not independent behavioral authority. An annotation about omitted material does not establish runtime reachability.

No runtime tests have been performed.
