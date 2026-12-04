<!-- Trusted provenance: F-c29271bedd7a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c29271bedd7a

## Purpose

F-c29271bedd7a performs an ordered sequence of memory mutations and indirect dependency calls, followed by an unconditional repeating phase. No normal completion or return value is represented.

Established behavior includes numeric address scaling, halfword payload and clear sequences, shared-state assignments, dependency-result forwarding, selector-directed byte writes, and calculated word-field updates.

A preparation or hardware-control purpose is **inferred**, not established. The supplied evidence does not identify a device, protocol, resource lifecycle, or successful initialization condition.

This contract describes static evidence in the supplied representation. It does not establish executable fidelity of the represented function boundary, incoming machine context, arithmetic, or control flow.

## Interface

### Explicit inputs

| Position | Represented width or form | Established role |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the represented body. |
| Second | Opaque 32-bit value | No explicit use in the represented body. |
| Third | Address represented as a pointer to a signed 16-bit object | Supplies a numeric address used directly and after scaling. |
| Fourth | Opaque 16-bit value | Supplies the opening halfword payload. |

The third input is not established as a buffer, array, structure, or allocation handle. Its numeric address is multiplied to obtain **separately calculated destinations that may coincide**, including through conditional 32-bit wraparound. These calculations are not ordinary element offsets within an established object.

For example, under 32-bit bit-vector arithmetic, a third-input address of 0x04000000 produces address zero when multiplied by either 64 or 128. Nonzero input therefore does not establish nonzero scaled destinations, and different scale factors do not establish distinct destinations.

The first two inputs have no explicit data-flow contribution. That does not prove their incoming machine state is irrelevant to unresolved dependency interfaces.

### Additional invocation context

The represented operation also consumes:

- Incoming control-flow context used to calculate the first indirect-call target.
- An incoming register-sized quantity scaled by sixteen for the first call.
- An incoming signed 16-bit quantity used in early halfword payloads.
- Shared memory containing address operands and later data.
- Primary dependency results, captured 64-bit results, and secondary register outputs.

The four explicit inputs are therefore insufficient to describe a self-contained invocation.

### Outputs and completion

No return value is represented. After a finite prefix, execution enters an unconditional loop.

If execution reaches that loop and all subsequent calls and memory accesses complete, the operation does not return normally. A fault, non-returning dependency, or external control transfer may prevent further progression; no corresponding outcome contract is supplied.

### Widths, layouts, and preconditions

Direct memory accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are captured as 64-bit quantities and separated into low and high 32-bit components. These capture widths do not establish the dependencies’ actual interfaces.

Address conversions and most arithmetic are represented at 32 bits. Wider host-address semantics are not established.

Progression requires every encountered indirect target to be callable and every encountered memory source and destination to support the represented access. This includes original, scaled, low numeric, dependency-produced, and potentially overlapping addresses. Accessibility of the original third-input address alone is insufficient.

No bounded object layout is established. Repeated word displacements of 0x14 and byte displacements such as 0x11 describe access calculations, not proof of one common structure type.

Signed overflow, signed shifts, pointer conversion, alignment, and address-wrap semantics remain `documented_only`. Arithmetic deductions and examples that require wrapping explicitly assume 32-bit bit-vector behavior.

## Behavior

### Ordering and observation

The operation has a finite preparation prefix and a repeating terminal phase. No explicit validation, dependency-status check, or recovery branch appears in the prefix.

Separate represented stores remain separate events even when their destinations or payloads coincide. Acceptance cannot be reduced to final memory contents: repeated or overlapping writes may be independently observable.

Calculated destinations may coincide with one another, selector sources, or shared state. Different multipliers do not imply disjoint addresses. If destinations alias, the represented write order determines the sequence of mutations at the common location.

Reads after dependency calls are fresh observations. An earlier shared-state clear, loaded selector, or memory value must not replace a later read merely because the source address is unchanged. Dependencies have no established preservation contract.

Within an expression requiring independent memory operands, their relative read order is not resolved by the supplied evidence. The operands must be obtained before the resulting store.

### Opening halfword sequence

Four indirect calls occur before the first direct store. The first and third calls receive twice the numeric third-input address. The first additionally receives the incoming register-sized quantity scaled by sixteen. The third also receives the previously calculated doubled address. The second and fourth calls display no explicit arguments; that does not establish absence of machine-level inputs.

The subsequent eighteen halfword stores are ordered as follows:

- One write of the fourth input at twice the third-input address.
- One write at the original address, carrying the incoming signed halfword scaled by thirty-two and narrowed to sixteen bits.
- Eight alternating pairs targeting 128 times and 64 times the third-input address.

In those eight pairs, the 128-times destination receives the fourth input four times, then zero four times. The 64-times destination first receives the incoming-halfword-derived payload; its remaining seven writes carry the low sixteen bits of the third-input address scaled by 128.

These are numeric address calculations. No read through the third input precedes the opening stores. If scaling makes the two paired destinations coincide, each pair still contains two ordered stores to the common address.

### Shared clears and dependency setup

A shared 32-bit address operand supplies the next halfword-clear destinations. The first two use scale factors of 64 and 32. Two repetitions of a later pair use scale factors of 1,048,576 and 524,288.

The representation obtains separate shared reads for the initial calculations and retains one value for the later repeated pair. It does not establish one snapshot for all these accesses. Aliasing with the clear destinations may matter even before considering dependency effects.

A separate shared location is explicitly assigned zero five times across the prefix. Its assignment width and object layout are unresolved. Each assignment establishes a mutation at that point, not continued zero contents.

Intervening dependency activity includes:

- Calls with zero-valued argument groups.
- Reuse of earlier primary results in several argument positions.
- Capture and forwarding of both 32-bit components of 64-bit results.
- Reuse of results as integers and addresses without visible success checks.

### Result-driven halfword transactions

The middle prefix contains successive halfword transactions. Their principal addresses frequently originate from the high 32-bit component of a captured dependency result, shifted left by sixteen.

The transactions include writes:

- At the principal address and its double.
- At the principal address plus a displacement obtained by masking its low twenty-four bits and shifting right by fourteen.
- At 256 times the principal address.
- At that 256-times address plus a newly returned dependency displacement.
- Using halfword payloads retained from an earlier transaction across intervening calls.

Transaction boundaries matter. Some transactions write the doubled address twice. Some use a new dependency-produced displacement; others retain an earlier address-derived payload. Calls intervene between certain writes, so these operations are not interchangeable bulk clears.

Under conditional 32-bit bit-vector arithmetic, shifting a value left by sixteen clears its low halfword. Narrowing that result, or narrowing it after a further left shift by eight or ten, gives zero. This deduction determines certain payloads; it does not establish that their destinations are safe or their writes unobservable.

One masked payload differs. Masking the principal address to thirty bits, shifting right by twenty, then shifting left by fifteen and narrowing to sixteen bits retains one selected bit in the halfword’s top position. Its payload can be zero or 0x8000.

Later accesses in this phase include a destination obtained from the principal address’s low twenty-four bits shifted right by eight, repeated principal/doubled-address writes, and two repetitions of another scaled clear pair. Some payloads are narrowed dependency results rather than address-derived zero. A shared zero assignment follows.

### Explicit address-zero stores

A later phase establishes zero-valued working quantities and performs calls with zero-derived arguments. Twelve subsequent halfword stores have destinations and payloads that reduce to zero in the represented arithmetic.

No branch guards these accesses. They are not optional null handling or input rejection.

Whether numeric address zero is writable, hardware-mapped, protected, or incorrectly represented remains unresolved. Failure at any such access carries no established guarantee of reaching later phases.

### Dependency-supplied halfword destinations

The next halfword destination comes from a primary dependency result. It receives a zero write at its doubled numeric address, followed by a zero write at its original address.

Four later groups consume secondary outputs as destinations. The first three groups each perform two doubled/original clear pairs. The fourth performs one pair.

These secondary outputs are not established as ordinary pointer returns. Their validity, register convention, and lifetime require unavailable dependency contracts. No explicit check precedes dereference, and doubled/original destinations may coincide.

### Selector-directed byte routing

The later prefix contains a long sequence of byte routing interleaved with calls and other memory mutations.

For the recurring explicit-byte rule, an unsigned byte is loaded as a selector, and one byte is written at numeric address selector plus seventeen. This gives a destination range of 0x11 through 0x110 inclusive.

That selector is an absolute numeric address component, not an established index into a caller-owned buffer. Selector-source addresses may derive from:

- Primary dependency results or secondary outputs.
- Previously loaded selectors.
- Numerically scaled addresses.
- Memory-loaded words and calculations based on those words.

Payloads include low bytes of loaded 32-bit words, shifted dependency results, zero, and low bytes extracted after unsigned right shifts by twenty-two.

A later clear often reloads its selector after calls. It need not clear the destination of an earlier payload write, even when both selector reads use the same source address. Stores may also affect later selector observations through aliasing.

Some related stores use a shared selector-like value without an explicit unsigned-byte load. Its declaration and overlap with other shared symbols are unresolved. The 0x11–0x110 bound is not independently established for those stores.

### Calculated words and other byte mutations

Word updates repeatedly use displacement 0x14, with bases formed at different scales and from different sources. Stored words include zero, selectors, scaled dependency results, retained addresses, loaded words, and shared-state snapshots.

Required distinctions include:

- A result multiplied by four and the same result multiplied by sixteen identify separately calculated bases, not interchangeable fields.
- A shared value cleared earlier is later read after dependency calls and used in payload and destination calculations.
- Numeric address 0x44 is read separately on multiple occasions.
- Other word reads occur at a calculated displacement from 0x44 rather than at that fixed address.
- Adjacent 32-bit reads supply separate address and payload operands. A pointer twelve bytes beyond a calculated word address is also passed to dependencies.

Additional direct byte stores are not selector routing. They include paired writes at displacements 0x11 and one from a common base, a write at displacement 0x1c, and writes of eight and later five at a retained base plus 0x11.

Calls intervene between the eight and five stores. The evidence establishes those writes, not preservation of surrounding memory or an uninterrupted transition between those values.

### Late shared state and reductions

One unsigned 32-bit dependency result is shifted right by eighteen and assigned to a shared location. The assigned operand lies between zero and 16,383 inclusive. The destination’s exact storage width remains unresolved.

A later dependency result undergoes the same reduction but is not visibly assigned to that same shared location.

Each reduced value later supplies an argument shifted right by nineteen. Those arguments are zero under the represented unsigned widths. This arithmetic fact does not constrain dependency side effects or subsequent shared-memory contents.

Fresh selector-directed clears and further calculated word stores precede the terminal phase.

### Terminal phase

Immediately before the loop, an unsigned byte is read from numeric address one. A dependency-produced value shifted left by two supplies both the pre-loop routed byte and retained state for the first loop iteration.

Each iteration contains ten indirect calls, arranged as two groups of five with one selector-directed byte store between them.

The first group receives the current result-derived argument and the preceding selector shifted left by eighteen. After the group completes, the selector is freshly read from address one. The intervening store uses the retained unsigned payload state shifted right by twenty-two and narrowed to a byte.

After the second call group, a newly returned result shifted left by two becomes the next result-derived argument. The retained byte-payload state is set to zero.

Consequently:

- The pre-loop store uses the low byte of the initially shifted result.
- The first loop store uses a different extraction from that retained result.
- Subsequent loop stores carry zero.
- Each loop destination depends on a fresh selector read from address one.
- Calls and writes repeat indefinitely if they complete.

No termination condition, timeout, cancellation check, or normal return is represented.

## Side effects

Direct side effects comprise memory reads, byte/halfword/word stores, shared-state assignments, and indirect calls.

The write footprint is not bounded by any caller-supplied length. It depends on numeric address scaling, incoming machine context, shared memory, loaded selectors, dependency results, and secondary outputs. Separately calculated addresses may coincide through wraparound or other aliasing.

No allocation, release, ownership transfer, or retention policy is explicitly established. Passing an address to a dependency does not establish whether it borrows, retains, owns, or releases memory.

No synchronization, atomicity, rollback, interrupt exclusion, or reentrancy guarantee is visible. Unknown dependencies and possible memory-mapped accesses may produce additional effects.

There is no explicit error result. Invalid accesses or dependency failures are not visibly converted to status values. Execution may leave partial mutation before interruption, with no represented restoration path.

## Dependencies

F-c29271bedd7a is the only supplied mapped opaque function ID. No invoked target has a resolved dependency ID. Dependency identities and contracts remain `documented_only`; similar call shapes do not establish identical callees.

Established interactions include calculated indirect targets, zero through four displayed arguments, primary-result forwarding, 64-bit result splitting, and consumption of secondary outputs.

Unresolved dependency properties include:

- Actual argument and result conventions.
- Register preservation and secondary-output meaning.
- Arbitrary-memory and shared-state mutation.
- Address validity and object lifetimes.
- Allocation, release, ownership, and retention.
- Failure signaling and whether a call returns.

No dependency is assumed to preserve globals, selector contents, or previously written memory.

## Acceptance examples

These are conditional static examples, not executed tests. They assume progression to the relevant access and any stated arithmetic interpretation.

1. **Opening payload.** With fourth input 0xA55A, the first halfword store carries 0xA55A. The 128-times destination receives four payload stores followed by four zero stores. With third-input numeric address 0x00000102, the address-derived halfword used for seven writes at the 64-times destination is 0x8100.

2. **Scaled destinations coincide.** Under 32-bit bit-vector arithmetic, third-input address 0x04000000 multiplied by either 64 or 128 gives address zero. Each of the eight alternating pairs therefore writes twice to address zero. For each of the last four pairs, the zero write precedes the address-derived halfword write, which is also zero for this input. Acceptance requires retaining both events, not treating the two scale factors as disjoint destinations.

3. **Other aliasing.** If two calculated destinations coincide, acceptance follows their ordered writes to the common location rather than independent final object values. Equal payloads do not collapse separate represented stores.

4. **Nonzero masked halfword.** With applicable principal address 0x00100000, the exceptional masked construction yields 0x8000. Replacing every address-derived halfword in that phase with zero would change behavior.

5. **Byte-routing boundaries.** An explicit unsigned-byte selector of zero selects address 0x11; 0xFF selects 0x110. A routed word of 0x123456AB supplies byte 0xAB.

6. **Fresh selector after calls.** If a payload selector is 0x20 and the later clear’s fresh selector is 0x30, the writes target 0x31 and 0x41 respectively. Reusing 0x31 for the clear would discard the later observation.

7. **Shared state after mutation.** If a dependency changes a shared location after its explicit zero assignment, a later represented read obtains the then-current value. Substituting the earlier zero is unsupported.

8. **Zero-address failure.** If the platform rejects the first encountered address-zero halfword store, no graceful error result or guarantee of reaching subsequent phases is established. This applies whether zero arose explicitly or from address scaling.

9. **Terminal payload progression.** If the pre-loop shifted value is 0x00400004, the pre-loop payload is 0x04 and the first loop payload is 0x01. Later loop payloads are zero. Fresh selectors may choose different destinations.

10. **Late unsigned reduction.** An unsigned result of 0xFFFFFFFF shifted right by eighteen gives 16,383. Shifting that reduced quantity right by nineteen gives zero; this does not assert preservation of any shared destination receiving the earlier reduction.

## Uncertainties

The following remain `documented_only`:

- Executable fidelity of the function boundary, incoming context, and terminal control flow.
- Signed arithmetic, overflow, pointer conversion, and address-wrap semantics.
- Endianness, alignment requirements, and access-fault outcomes.
- Shared-symbol widths, aliases, and overlap.
- Accessibility and meaning of zero and other low numeric addresses.
- Ordinary-memory versus hardware-register semantics.
- Dependency identities, calling conventions, side effects, and ownership.
- Validity and lifetime of secondary register outputs.
- Effects of exceptions, interrupts, non-returning calls, and external control transfers.

The supplied representation reports omitted unreachable regions and overlapping shared symbols. These annotations mark evidentiary limits; they do not independently prove executable reachability or object layout.

## Evidence

**Established static evidence:** the supplied representation contains the ordered opening halfword stores, separately calculated scaled destinations, shared assignments, result-driven transactions, explicit zero-address accesses, secondary-output destinations, selector-directed byte writes, calculated word updates, late unsigned reductions, and unconditional terminal loop described here.

**Conditional arithmetic deduction:** with 32-bit bit-vector scaling, 0x04000000 multiplied by 64 or 128 reduces to zero. This demonstrates that distinct scale factors do not establish distinct destinations. It does not resolve executable overflow or pointer-conversion semantics.

**Inferred intent:** repeated clears and field writes resemble preparation or control-state programming. No stronger domain meaning is adopted.

**Unknown:** dependency contracts, executable-level fidelity, memory-map interpretation, and whether any complete execution reaches the terminal phase.

No runtime tests have been performed. No tools, external documents, or executable observations were used.
