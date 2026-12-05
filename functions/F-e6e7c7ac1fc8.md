<!-- Trusted provenance: F-e6e7c7ac1fc8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e6e7c7ac1fc8

## Purpose

F-e6e7c7ac1fc8 performs an ordered sequence of indirect calls and memory updates, followed by unconditional repetition. Its observable behavior depends on explicit arguments, implicit entry state, shared storage, dependency results, and memory read after intervening calls.

Initialization or control-state programming is **inferred intent**, suggested by repeated clears and temporary byte updates. No particular device, protocol, reset operation, or application-level success condition is established.

The contract is therefore a conditional access-and-interaction contract: reached calls and accesses occur in the represented order if earlier operations complete. Reaching the terminal loop does not produce a normal return.

## Interface

### Explicit inputs

| Argument | Displayed width or layout | Established use |
|---|---|---|
| First | 32-bit opaque value | No direct use appears. |
| Second | 32-bit opaque value | No direct use appears. |
| Third | Pointer displayed as addressing signed 16-bit storage | Write destination and numeric seed for address scaling. |
| Fourth | 16-bit opaque value | Repeated opening halfword payload. |

The apparent non-use of the first two arguments does not establish their irrelevance to the actual calling convention.

### Implicit inputs

Additional entry state supplies:

- The context value used to construct the first indirect-call target.
- A 32-bit value shifted left four places for the first call.
- A signed 16-bit value shifted left five places for opening stores.
- Shared address-producing state.

Later execution also consumes ordinary dependency results, low and high 32-bit result portions, and secondary result channels whose production is not represented as conventional return assignments.

### Outputs and preconditions

No explicit return value is represented. Outputs consist of dependency interactions and memory changes.

Following the represented path requires executable call targets, compatible calling conventions, valid implicit state, and support for every reached access at its specified width. A writable two-byte allocation at the third argument is insufficient: numerically scaled addresses are also accessed.

No null, capacity, alignment, range, or status validation is visible. Dependency failure to return or an unsupported access can interrupt execution after earlier effects.

### Documentary shared-state labels

The following labels identify distinct shared accesses without assigning hardware meaning:

| Label | Identifying role |
|---|---|
| **Address-seed shared word** | Evaluated three times immediately after the opening argument-derived stores. |
| **Reset-like shared state** | Receives five explicit zero assignments. |
| **Second shared word** | Receives two explicit zero assignments and has three later reads. |
| **Selector-like shared symbol** | Read three times to supply byte-update bases or further address seeds. |
| **Publication shared state** | Receives a dependency result logically shifted right 18 places. |

These labels do not establish distinct physical allocations. The supplied representation warns that shared symbols overlap. Access widths not independently fixed by the representation remain **documented_only**.

## Behavior

### Widths, layouts, and arithmetic

Direct accesses use 8-, 16-, and 32-bit widths. Some results occupy a displayed 64-bit container and are consumed as separate low and high 32-bit portions. This establishes two-part dataflow, not a confirmed application-level return type.

Narrow stores retain the low 8 or 16 payload bits. Unsigned right shifts are logical. Signed left shifts, overflowing signed multiplication, and integer-to-address conversion require target semantics; examples using word wraparound are conditional on 32-bit machine arithmetic.

Recurring layouts include:

- Halfword stores at a numeric seed and twice that seed, not necessarily adjacent elements.
- Word accesses at a calculated base plus 20 bytes.
- Byte accesses at a base plus one or 17 bytes.
- Record-like word reads at offsets zero and four, with an address at offset 12 passed onward.
- Fixed-address word reads at numeric address 68, separately from a later computed-address read.

Alignment behavior, endianness, atomicity, and device-register status are unknown.

### Opening calls and argument-derived stores

Four indirect calls precede the first direct store. The first receives twice the numeric third argument and the implicit 32-bit input shifted left four places. The second has no displayed arguments. The third receives the doubled third argument twice; the fourth has no displayed arguments.

The following halfword stores occur in order:

| Order | Numeric destination | Payload |
|---:|---|---|
| 1 | Third argument × 2 | Fourth argument |
| 2 | Third argument | Implicit signed 16-bit input shifted left five, narrowed |
| 3 | Third argument × 128 | Fourth argument |
| 4 | Third argument × 64 | Shifted implicit input, narrowed |
| 5 | Third argument × 128 | Fourth argument |
| 6 | Third argument × 64 | Third argument shifted left seven, narrowed |
| 7–10 | Alternating ×128 and ×64, twice | Fourth argument, then the address-derived narrowed payload |
| 11–18 | Alternating ×128 and ×64, four times | Zero, then the address-derived narrowed payload |

Repeated writes remain separate events even when they leave identical final contents.

### Opening shared-address evaluations

The address-seed shared word is evaluated separately in this order:

1. Its value is captured for later use.
2. A fresh evaluation determines the destination scaled by 32; that destination is retained.
3. Another fresh evaluation determines the destination scaled by 64, where the first zero halfword is stored.

The next zero halfword uses the previously calculated ×32 destination. Four further zero halfwords use the captured first value, scaled by 1,048,576, 524,288, 1,048,576, and 524,288, respectively.

Thus, six stores follow three distinct represented shared-value evaluations. The first store uses the third evaluation, the second uses the second, and the remaining four use the first. Equality of those evaluations is not established. Whether they correspond to three physical loads depends on access semantics not supplied here.

### Five reset-like clears

Five explicit zero assignments to reset-like shared state appear at these ordered milestones:

| Clear | Position |
|---:|---|
| 1 | Immediately after the six shared-address-derived halfword stores. |
| 2 | After the next four calls, which include four displayed zero arguments and later two displayed zero arguments. |
| 3 | After a further call chain that consumes returned words and shifted forms, before the extended halfword-programming region. |
| 4 | After that region’s final paired writes and four zero stores using large scaled destinations. |
| 5 | After a subsequent zero-derived halfword sequence, before dependency-returned-address zeroing groups. |

The fourth and fifth clears are separated by calls and twelve halfword zero-store events whose represented address-producing values are explicitly zero. Those twelve stores therefore target numeric address zero in the represented dataflow.

Each clear establishes zero at that assignment only. Unknown calls, overlapping writes, or external activity may alter the location afterward.

### Dependency-mediated halfword programming

Between the third and fourth clears, call chains propagate result words, shifted results, and separate low/high result portions. No visible result is checked as a success status.

Six principal groups derive address seeds by shifting result words left 16 places. Their destinations include:

- Twice the seed.
- The seed plus its low 24 bits shifted right 14 places.
- The seed itself.
- The seed multiplied by 256.
- That multiplied seed plus an offset returned after intervening calls.

The first two groups contain four halfword writes each. The later four groups contain two initial writes, calls producing an offset, an offset-addressed write, and a base-addressed write. Payloads include zero, narrowed shifted seeds, a halfword retained from a preceding group, and a masked extraction.

Under 32-bit word semantics:

- These seeds have zero low 16 bits.
- Narrowing the seed, or the seed shifted left two, eight, or ten places, to 16 bits produces zero.
- Doubling the seed or multiplying it by 256 need not produce a zero address.
- Extracting bits 20–29 and shifting left 15, then narrowing to 16 bits, retains only original bit 20 as output bit 15.

After the sixth group, further writes use an extracted address seed, the original seed, and large multiples of its unsigned upper half. Repeated pairs remain ordered events.

After the fifth reset-like clear, an ordinary returned address receives a zero halfword at twice that address, then at the address itself. Four subsequent groups use secondary result addresses in the same doubled-address-then-address order. The first three secondary-result groups repeat their pair; the fourth issues one pair.

### Byte selection and word publication

A long later region alternates call chains with byte and word accesses.

A recurring selector operation reads an unsigned byte from a calculated address and writes at that byte’s zero-extended value plus 17. Such selected destinations range from numeric address 17 through 272. This is not a full-width pointer load.

Other writes use full-width calculated bases directly, so that range does not apply to all byte writes. Direct paired byte writes at offsets 17 and one occur in that order.

Payloads include zero, narrowed calculated words, low bytes of word reads, and narrowed unsigned words shifted right 22 places. Calls separate many payload writes from subsequent zero or alternate-payload writes. Later selector reads are fresh; they cannot be replaced with previously captured bytes.

Word stores frequently publish zero, captured values, shifted results, or memory-derived words at calculated addresses plus 20. Some source words are captured before calls and consumed afterward; others are loaded after calls. Those timing distinctions are observable.

### Second shared word: two clears and three reads

The first explicit zero assignment to the second shared word follows the final secondary-result halfword pair and precedes the long byte/word region.

Its three later reads occur as follows:

| Read | Position and use |
|---:|---|
| 1 | After direct paired byte writes and a word publication derived from a masked dependency result. The value is captured before further calls, then shifted left five places for a later word store. |
| 2 | After the second explicit clear, an intervening call chain, and a zero word store at a dependency-derived destination plus 20. The captured value supplies byte payloads and call arguments across subsequent calls. |
| 3 | Later, after the third selector-like shared-symbol read, further calls, a word load based on that captured selector value, and a word store. This fresh value is multiplied by 33,554,432 to form a retained destination base used after more calls. |

The second clear occurs after later record-derived byte updates and their intervening calls, not immediately before the second read.

None of these reads is required to yield zero. In particular, the second read follows calls and a potentially overlapping word write after the clear. The third read is independent of the value retained from the second.

### Selector-like shared symbol: three reads

Three represented reads of the selector-like shared symbol have distinct lifetimes:

1. **First capture:** during the long byte-update region, the value is captured and a zero byte is written at that value plus 17. Calls later receive the captured value and shifted forms. A subsequent ordinary byte read at twice that captured value plus one supplies another selector; it is not a new read of the shared symbol.
2. **Second read:** after the second read of the second shared word and further calls, a fresh shared-symbol value supplies the destination base plus 17 for the captured word’s low-byte payload.
3. **Third capture:** after additional calls, another fresh value is captured. A byte derived from the captured word shifted right 22 is written at that value plus 17. Following more calls, the captured selector value—not a fourth shared-symbol read—selects a word load at its numeric value multiplied by 64.

The word loaded through that final captured base is stored at four times its own value plus 20. The third read of the second shared word follows this store.

The displayed shared-symbol values are widened for address arithmetic, but the supplied declaration does not independently establish their stored width or whether every widening is zero-extension.

### Fixed-address word reads and later computed read

Numeric address 68 supplies three separate 32-bit reads:

- First, after a byte value eight is stored directly at a retained base plus 17; the word is an argument to the next dependency invocation.
- Second, after intervening calls and a byte value five stored at the same direct destination; the freshly read word is an argument to another invocation.
- Third, much later, after additional shared-state and byte-update activity; the word becomes the payload of a store at eight times a dependency result plus 20.

The representation does not capture one word for reuse at all three points.

After the third fixed-address read and further calls, another word is loaded from **68 plus a calculated offset**. The offset extracts bits 20–29 of the dependency result associated with the preceding ×8 destination. It ranges from zero through 1,023. That later load supplies a word store at four times another returned result plus 20.

The computed source may equal address 68 when the offset is zero, but remains a later, independent read.

### Record-like accesses and publication state

Later record-like regions read words at offsets zero and four from calculated bases. A value from offset zero determines a selector-byte source; offset four supplies a payload. Calls receive the address 12 bytes beyond the record base. Captured payload words survive intervening calls, while selector bytes are read again for later writes.

These offsets establish access layout, not a record type, allocation size, or ownership model.

Near the end, an unsigned dependency result is shifted right 18 places and assigned to publication shared state. The published value ranges from zero through 16,383. Subsequent calls receive that value and shifted forms. A separate later result undergoes the same extraction without another explicit assignment to this shared state.

### Terminal repetition

Before the loop, a selector byte is read from numeric address one. The low byte of a dependency result multiplied by four is stored at the selected value plus 17.

Each iteration then:

- Runs a call chain consuming the current scaled result and the current selector shifted left 18 places.
- Reads the selector byte freshly from address one.
- Writes the low byte of a carried unsigned word shifted right 22 at the newly selected value plus 17.
- Runs another call chain.
- Replaces the scaled result and clears the carried word for the next iteration.

The first in-loop payload may depend on the pre-loop scaled result. Every later in-loop payload is zero in the represented local dataflow. Destinations remain freshly selector-dependent.

No termination condition, delay, recovery branch, or synchronization primitive is visible.

## Side effects

Memory updates target caller-derived, shared-derived, dependency-derived, and literal numeric addresses. Aliasing can cause later writes to supersede earlier contents, but does not erase earlier access events where observable.

No allocation, release, ownership transfer, rollback, or lifetime completion is identifiable. Dependencies are not assumed to preserve shared state, retain memory, or release memory.

There is no visible error result or handler. An invalid access or non-returning dependency may stop progression after partial effects. Numeric address zero is not treated as an invented validation branch.

No concurrency, reentrancy, atomicity, or locking guarantee is established.

## Dependencies

| Opaque ID | Established interaction | Unresolved properties |
|---|---|---|
| **F-unresolved-001** | Initial context-derived indirect invocation with two displayed word expressions. | Identity, prototype, memory effects, completion. |
| **F-unresolved-002** | Documentary label for the remaining unresolved invocation population; results feed arguments, addresses, and payloads. | Individual identities, target equivalence, complete prototypes, secondary result semantics, ownership, preservation, completion. |

F-unresolved-002 does not denote a proven single function. Similar target construction does not establish identical targets or behavior.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening scaling:** With numeric third argument 0x1000 and 32-bit word arithmetic, ×64 and ×128 destinations are 0x40000 and 0x80000. The address-derived halfword payload is zero.

2. **Independent shared evaluations:** If the three opening address-seed evaluations yield 0x1000, 0x2000, and 0x3000, the first two zero stores target 0xC0000 and 0x40000. The remaining four use the captured 0x1000 value.

3. **Repeated writes:** Observable destinations must receive all four final opening zero/value pairs, not merely their final contents.

4. **Narrow selector:** An unsigned selector byte 0xFE selects destination 0x10F.

5. **Fresh selection:** If a selector changes from three to nine across calls, a later represented reread selects address 26 rather than 20.

6. **Shared-word timing:** If intervening activity changes the second shared word after its later clear, its second read consumes that changed value. Its third read may differ again.

7. **Captured versus fresh shared base:** Changes to the selector-like shared symbol can affect its second and third reads. Changes after the third capture do not replace the captured value used for the later ×64 word load.

8. **Independent address-68 reads:** If the first two fixed-address reads yield different words, their respective dependency invocations receive those different words. The much later store uses the third read’s value.

9. **Computed source:** An extracted offset seven makes the subsequent computed word source numeric address 75, not 68.

10. **Terminal behavior:** If all loop calls and accesses continue completing, no normal return occurs. After the first iteration, recurring payloads are zero while destinations may change.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and completeness of the displayed interface.
- Initialization and meaning of implicit entry state.
- Indirect target identities and complete result conventions.
- Physical load behavior of repeated shared-value evaluations.
- Shared-symbol widths, signedness, overlap, and hardware meaning where not explicit.
- Target arithmetic, address conversion, alignment, endianness, and memory-map semantics.
- Fidelity of recovered control flow and omitted unreachable regions.
- Dependency memory effects, ownership behavior, and return guarantees.
- Concurrency behavior and application-level success.

These unknowns do not erase established ordering, separate reads, captured-value lifetimes, or explicit store counts.

## Evidence

**Established static evidence:** displayed access widths; ordered calls and stores; three opening address-seed evaluations; five reset-like clears; two clears and three reads of the second shared word; three selector-like shared-symbol reads; three fixed-address word reads at 68; a later computed-address word read; and terminal unconditional repetition.

**Inferred intent:** initialization or control-state programming. This inference does not define acceptance.

**Evidence boundary:** only the supplied static implementation representation was reviewed. No additional implementation access or runtime execution occurred. No runtime tests were performed. The representation includes warnings about removed unreachable regions and overlapping shared symbols; target-level interpretation remains qualified accordingly.
