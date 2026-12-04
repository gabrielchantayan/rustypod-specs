<!-- Trusted provenance: F-aa8dd58eddb1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-aa8dd58eddb1

## Purpose

F-aa8dd58eddb1 performs an ordered sequence of indirect calls and memory accesses. Its visible effects include byte, 16-bit, and 32-bit writes; shared-state reads and clears; and dependency-result-driven addressing.

The supplied representation has no normal return path. If all preceding accesses and calls complete, execution enters an unconditional repeating call-and-write sequence.

**Established static evidence:** the access widths, data dependencies, conditional segment, and terminal repetition described below.

**Inferred intent:** some writes resemble initialization or control-state manipulation. No application-level interpretation is established, and none is required by this contract.

**Unknown — documented_only:** whether the represented boundary and control transfers accurately describe an executable function, what application operation it implements, and whether actual execution reaches the terminal repetition.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First input | Signed 32-bit integer | Determines the initial byte destination and two identical arguments to the first call. |
| Second input | Opaque 32-bit value | No explicit use appears in the supplied body. |
| Third input | Pointer to 16-bit storage, used numerically through 32-bit conversions | Supplies shifted call arguments and multiplied destinations for 16-bit writes. |
| Fourth input | Opaque 16-bit value | Supplies repeated payloads in the first 16-bit write sequence. |

The third input is not established as an array base. Multiplying its numerical address is distinct from advancing through elements. There is no supplied length, capacity, allocation descriptor, or ownership indicator.

The unused second input cannot be declared irrelevant to actual execution: unresolved calling conventions may expose implicit machine-state inputs.

### Implicit inputs and shared storage

The operation additionally consumes an incoming byte and an incoming control-state value, neither initialized within the supplied body. Calls provide ordinary results, some represented as 64-bit values, and additional machine-state outputs whose signatures are unresolved.

This contract assigns neutral labels to shared locations:

- **Branch scalar:** captured immediately before the branch-associated byte write.
- **Address seed:** read three times before an ordered clearing sequence.
- **Clear location:** explicitly assigned zero at separated points.
- **Working scalar:** initially cleared, later captured and reread for several distinct purposes.
- **Direct-address scalar:** separately read to supply direct byte destinations and a later 32-bit read address.
- **Argument scalar:** independently read for two calls and a later 32-bit store.
- **Late scalar:** receives a logically shifted dependency result.

These labels identify access roles, not proven disjoint objects. Storage overlap remains possible.

### Outputs, preconditions, and errors

There is no explicit return value or normal completion. Outputs are memory effects and dependency interactions.

No local validation checks addresses, alignment, input ranges, call targets, or storage availability. Continuing execution requires every reached access and call to be supported by the environment, including accesses at numerical address zero and other low addresses.

No local error result, rollback, recovery, or cleanup path is shown. A fault or nonreturning dependency may interrupt execution after earlier effects have occurred.

## Behavior

### Widths, arithmetic, and access ordering

Byte and 16-bit stores retain the low 8 and low 16 bits respectively. Represented scalar and address arithmetic is predominantly 32-bit. Represented 64-bit call results sometimes supply their low and upper 32-bit halves separately.

Unsigned right shifts are logical. Signed left shifts, signed multiplication, pointer conversion, and overflow do not have a fully established executable interpretation. Algebraic conclusions below that require wrapping arithmetic are explicitly conditional on a 32-bit bit-vector interpretation.

Repeated accesses remain distinct even when their destinations or payloads coincide. Calls cannot be discarded because their displayed results are unused. Nor may reads be merged across calls or moved past potentially aliasing writes.

### Entry and branch-associated activity

The first visible effect is a byte write at twice the first input’s numerical value. Its payload is the incoming byte, not the fourth input. The first indirect call follows, with two identical displayed arguments equal to the first input shifted left by 12 bits. Its target depends on incoming control state.

Extensive ordered indirect-call activity follows. Common argument relationships include a previous result shifted left by 2, paired unshifted and shifted results, and two identical results shifted left by 14. Several byte writes use dependency-derived destinations shifted left by 3. A later write uses a destination shifted left by 23. Their payload is the same incoming byte.

For the low-30-bit conditional segment, the established order is:

1. An unsigned 32-bit dependency result becomes available.
2. The branch scalar is unconditionally read and captured.
3. The incoming byte is stored at the result shifted left by 3.
4. The result’s low 30 bits are tested.

The shared read therefore precedes both the store and the decision. The store destination is not established as disjoint from the branch scalar.

When the tested bits are all zero, an additional call sequence executes. Its first displayed argument is zero. A later call consumes the captured branch scalar shifted left by 2, despite intervening calls and the preceding byte store. Other calls consume shifted dependency results. Otherwise, that sequence is skipped.

This is not a whole-value zero test: any combination of the highest two bits alone satisfies it. The paths subsequently continue through further dependency activity.

### First 16-bit write sequence

Let **P** denote the third input’s numerical address and **H** the fourth input. The represented aliases retain P across the intervening calls; displayed call results do not replace it.

The sequence contains 18 ordered 16-bit stores:

| Position | Numerical destination | Payload |
|---|---|---|
| 1 | 2 × P | H |
| 2 | P | Low 16 bits of P shifted left by 15 |
| 3 | 128 × P | H |
| 4 | 64 × P | Same payload as position 2 |
| 5–10 | Three alternating pairs: 128 × P, then 64 × P | H, then low 16 bits of P shifted left by 7 |
| 11–18 | Four alternating pairs: 128 × P, then 64 × P | Zero, then low 16 bits of P shifted left by 7 |

These are multiplied numerical addresses, not offsets from P.

Under the bit-vector interpretation, the 15-bit-shifted payload is zero for even P and `0x8000` for odd P. The 7-bit-shifted payload depends only on P’s low 9 bits.

### Three address-seed reads and subsequent clearing

After that sequence, the address seed is read three separate times before any of the following clearing stores. Call the observed values the **first**, **second**, and **third seed observations**. Their equality is not established.

All six following stores are zero-valued and 16-bit:

| Store order | Numerical destination |
|---|---|
| 1 | 64 × third seed observation |
| 2 | 32 × second seed observation |
| 3 | 1,048,576 × first seed observation |
| 4 | 524,288 × first seed observation |
| 5 | 1,048,576 × first seed observation |
| 6 | 524,288 × first seed observation |

No dependency call is displayed between these three reads and six stores. This is nevertheless a three-read contract, not one captured seed reused everywhere.

The clear location is then assigned zero, and is cleared again at separated points among subsequent dependency sequences. Each clear establishes only that individual write. Intervening dependencies may modify the location.

### Derived-address 16-bit activity

Further phases use call results, including separated halves of 64-bit results, to construct bases, payloads, and call arguments.

Recurring 16-bit destination forms include:

- Twice a retained base.
- The base itself.
- The base plus its low 24 bits logically shifted right by 14.
- A base multiplied by 256, optionally plus a dependency-produced displacement.

The masked displacement is derived from the address bits; it is not an independently supplied record offset.

Several bases are formed by shifting a 32-bit value left by 16. Under 32-bit bit-vector arithmetic, their low 16 bits are zero, so certain derived narrow payloads are necessarily zero. The stores remain observable operations.

Later accesses use a masked-and-shifted portion of a retained base, followed by repeated writes at larger numerical multiples. Another region explicitly derives zero-valued bases and indices and performs repeated zero-valued 16-bit writes at address zero. These accesses must not be replaced by an assumed nonzero device base.

Subsequent call groups supply one ordinary result and four additional machine-state address outputs. The body writes zero-valued 16-bit payloads at those addresses and twice those addresses, with repetition at several sites. Their validity, ownership, and relationship to prior bases are unresolved.

### Working-scalar lifecycle

The working scalar has several distinct observations, not a permanent zero invariant:

- **Initial clear:** a zero-valued expression is written after an additional-output-driven 16-bit write group and before the later record region.
- **First capture:** much later, after a 32-bit record write, the working scalar is read. Its captured value survives intervening calls and supplies a later 32-bit record payload equal to that value shifted left by 5. The record destination depends on a later call result.
- **Second clear:** after further record and selector activity, the working scalar is explicitly written with zero again.
- **Second capture:** calls follow that clear, then a dependency-selected record receives a 32-bit zero. Only afterward is the working scalar read again. This captured unsigned value supplies byte payloads and call arguments across further calls.
- **Independent destination capture:** still later, after a direct-address-derived 32-bit read and record write, the working scalar is reread. This new observation is multiplied by 33,554,432 to form a destination base retained across calls for another 32-bit store at displacement 20.

The second captured value supplies its low byte and, later, the low byte after a logical right shift by 22. Displayed call arguments also consume that captured value shifted left by 2 and logically right by 6.

Neither clear establishes any later read’s value. Calls and potentially aliasing writes intervene.

### Record and selector activity

The record region includes 32-bit accesses at computed displacements of 20 bytes, byte accesses at displacement 1, and byte stores at displacements 17 and 28. Some grouped accesses read 32-bit values at offsets 0 and 4 and pass an address 12 bytes beyond the group base onward.

These layouts do not establish complete record types, sizes, or allocation boundaries.

A recurring selector operation reads an unsigned byte, zero-extends it, adds 17, and uses that sum as a numerical byte-store destination. Its destination range is 17 through 272 inclusive. It is not a pointer-width load or an implicit object-relative address.

Payloads include low bytes of 32-bit memory reads, shifted dependency results, and zero. Calls intervene between many updates and later clears. Fresh selector reads can select different destinations, even when their read addresses are unchanged.

The source representation establishes the read-before-store relationships needed to obtain these values, but does not establish the relative evaluation order of every pair of memory reads used in a single expression.

### Direct, non-selector byte updates

Two retained-base update pairs must be distinguished from selector-based writes:

- A captured 32-bit memory value supplies a direct base. The body writes the same captured byte first at base plus 17, then at base plus 1, without a call between those stores. The payload is the low byte of a previously captured value scaled by 1,024; it is zero under the bit-vector interpretation.
- After dependency activity, another retained base, derived from an unsigned result multiplied by 128, receives two direct writes: first at displacement 17, then at displacement 1. Their common payload is the low byte of an earlier dependency result shifted left by 3.

Later, a separately retained record base receives literal byte **8** at displacement 17. A fresh argument-scalar read supplies an ensuing call. Several calls follow before the body writes literal byte **5** at displacement 17 from that same retained base. A second fresh argument-scalar read supplies the next call.

These are ordered writes to retained numerical destinations. They do not imply uninterrupted memory transitions of 8 directly to 5: intervening dependencies may overwrite either location or its surrounding storage.

A separate direct store at a computed base plus 28 writes the low byte of that base.

### Direct-address and argument-scalar observations

The direct-address scalar is observed separately at three sites:

| Observation | Established use and ordering |
|---|---|
| First | Captured after dependency activity, then used directly as a base for a zero byte store at displacement 17. Calls consume this capture. After more calls, a separate byte read at twice the captured value plus 1 selects another zero store. |
| Second | Read after the working scalar’s second capture and further calls. Supplies the direct destination at displacement 17 for the captured working value’s low byte. |
| Third | Freshly captured after further calls. Supplies a direct byte destination at displacement 17 for the captured working value logically shifted right by 22. After additional calls, this same address capture multiplied by 64 supplies a 32-bit read address. |

The resulting 32-bit value supplies a record write and remains the payload for the later working-scalar-derived destination write. A fresh direct-address-scalar read is not substituted for the retained third observation.

The argument scalar has three independent 32-bit observations: the two call arguments surrounding the literal 8 and 5 writes, and a later observation used as the payload of a 32-bit store at eight times a dependency result plus 20.

After that third observation and intervening calls, a separate 32-bit read occurs at displacement 68 from a reduced dependency result. The reduction retains the low 30 bits and shifts them right by 20. Its numerical base is therefore between 0 and 1,023. This computed-address read is not established as the argument-scalar location, even if particular values could make them coincide.

### Late scalar and terminal repetition

An unsigned 32-bit dependency result is logically shifted right by 18 and stored into the late scalar. The stored value lies between 0 and 16,383 and is also passed to calls. A subsequent, independently shifted dependency result is used later; it must not be conflated with the stored observation.

After additional record writes, a retained zero index selects a byte read at numerical address 1. Before entering the loop, the body writes the low byte of a dependency result shifted left by 2 to the selected byte value plus 17.

Each terminal iteration contains ten displayed indirect calls: five before a fresh address-1 selector read and byte write, and five afterward. The first call consumes the current loop argument and the previously captured selector shifted left by 18.

The first iteration’s byte payload is the low byte of the initially retained shifted value logically shifted right by 22. At iteration end, that retained payload source becomes zero. Later iterations therefore write zero at this site.

A separate loop argument is refreshed from a dependency result each iteration. The selector is also reread each iteration. Zero payloads do not imply a fixed destination, fixed call arguments, or inactivity. No exit condition is shown.

## Side effects

Memory effects have represented widths of 8, 16, and 32 bits. Dependency effects are unrestricted by the available material.

No allocation, release, reference-count change, ownership transfer, or lifetime extension is established. Neither explicit nor dependency-produced addresses may be assumed to identify owned memory.

There is no established synchronization, isolation, reentrancy, or atomicity contract. Endianness and device-memory semantics are unresolved. The stated widths do not establish indivisible hardware accesses.

Writes are not transactional. Earlier effects remain part of the observable prefix if a later operation faults or fails to return.

## Dependencies

Only F-aa8dd58eddb1 has an authoritative supplied function identity. The following opaque IDs designate unresolved call-site classes, not proven distinct callees:

| Opaque ID | Relationship |
|---|---|
| F-dep-01 | Entry call receiving two identical 12-bit-shifted arguments. |
| F-dep-02 | Intermediate calls supplying scalar results or consuming captured and scaled values. |
| F-dep-03 | Calls with represented 64-bit results whose halves are consumed separately. |
| F-dep-04 | Calls associated with additional machine-state outputs used as addresses or scalars. |
| F-dep-05 | Terminal-loop calls and loop-argument refresh activity. |

Classes may overlap. No class guarantees global preservation, selector stability, memory ownership, release behavior, normal return, or completeness of its displayed argument list.

## Acceptance examples

These are conditional static examples, not executed tests. All reached accesses and calls must be supported.

1. **Entry order.** With first input 16 and incoming byte `0xA5`, the first write targets address 32. The following call receives 65,536 twice.

2. **Branch read survives an aliasing store.** If the branch scalar initially contains 9 and the result-derived byte destination overlaps it, the scalar capture still occurs before that byte write. On the taken path, the relevant later argument derives from captured 9, not a replacement read.

3. **High bits alone satisfy the condition.** Controlling result `0x80000000` includes the extra sequence; `0x80000001` skips it. Both decisions follow the unconditional shared read and byte write.

4. **Three seed observations remain distinct.** If the first, second, and third observations are 1, 2, and 3, the six zero-store destinations are, in order: 192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

5. **Narrow payloads.** For P = 2, the 15-bit-shifted 16-bit payload is zero and the 7-bit-shifted payload is 256. Multiplied destinations still require valid storage.

6. **A clear does not fix a later capture.** If dependencies change the working scalar to 3 before its first capture, its later scaled record payload is 96. A change after capture does not replace that captured payload.

7. **Fresh direct-address observations.** If the second and third direct-address observations are 100 and 200, their byte destinations are 117 and 217. The later retained-address 32-bit read targets 12,800.

8. **Independent argument observations.** If the argument scalar supplies 11 for the call after literal 8 and 22 for the call after literal 5, those calls consume their respective observations. The later store performs another read.

9. **Selector movement.** Selector observations 3 and 7 produce destinations 20 and 24. Clearing address 24 does not establish that address 20 was cleared.

10. **Continued repetition.** After the first loop iteration, zero payloads still accompany calls, fresh selector reads, and writes. No successful completion follows merely from reaching zero.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented function boundary and removed control-flow regions.
- Complete calling conventions, implicit inputs, dependency identities, and additional outputs.
- Executable signed arithmetic, overflow, address conversion, and alignment rules.
- Native widths and overlap of incompletely typed shared locations.
- Valid memory ranges, low-address mappings, endianness, and hardware effects.
- Relative order of operand reads where the representation does not establish it.
- Ownership, aliasing restrictions, object lifetimes, and external fault handling.
- Actual reachability of later phases and terminal repetition.
- Application meaning of the records, scalars, and payloads.

## Evidence

This contract is derived from the supplied static representation, not from the prior draft’s assertions or application interpretations suggested by names.

The representation shows the explicit accesses, captured-value dependencies, three address-seed reads, conditional call segment, direct byte-update pairs, literal payload writes, independent shared observations, and unconditional terminal loop described above.

Incoming values without local definitions, unresolved indirect calls, additional machine-state outputs, overlapping-storage warnings, and removed-block notices limit executable conclusions.

No runtime tests have been performed. No dependency implementations, caller contract, or platform memory map were available for independent verification.
