<!-- Trusted provenance: F-554cbf37bbb8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-554cbf37bbb8

## Purpose

F-554cbf37bbb8 specifies an ordered, effectful execution sequence containing indirect dependency calls, direct memory accesses, repeated global updates, and an unconditional repeating tail.

No higher-level service—initialization, resource management, reset processing, or record traversal—is established. Repeated clearing and record-like accesses suggest possible intent, but do not establish it.

Conditional on every preceding access succeeding and every dependency returning, execution reaches a tail with no normal exit. The observable contract therefore concerns **execution history**, not a return value or final memory image. Intermediate values, separate reads, repeated writes, and calls between accesses are material.

This document describes the supplied static representation. It does not establish that its recovered entry boundary or calling convention faithfully describes executable behavior.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First | Signed 32-bit integer | Supplies the first byte-write address and the equal arguments of the first indirect call. |
| Second | Opaque 32-bit value | No explicit use appears in the body. |
| Third | Pointer-shaped value associated with 16-bit storage; numerically manipulated through 32-bit quantities | Supplies multiplied addresses, shifted arguments, and narrowed stored values. |
| Fourth | Opaque 16-bit value | Supplies repeated early 16-bit writes. |

There is no length, capacity, bounds description, or allocation descriptor. The third input is not established to designate a conventional buffer. Multiplying its numeric address is not equivalent to advancing through consecutive 16-bit elements.

The absence of an explicit use of the second input does not prove that unresolved dependencies cannot observe its incoming machine state.

### Implicit entry state

The representation additionally consumes:

- An incoming 8-bit value, used in two byte stores.
- An incoming signed 32-bit value, shifted left by four for an early call argument.
- A control-flow-related incoming value used to derive the first indirect target.
- Secondary outputs from dependencies, later interpreted as addresses or arithmetic inputs.

Initialization and delivery of these values are **documented_only**. The four explicit inputs alone do not establish a complete invocation interface.

### Outputs and preconditions

No return value or normal return edge is established. Direct writes and dependency effects are the outputs.

Reaching any operation requires all earlier accesses and calls to complete. Relevant addresses must support the specified access widths, and indirect targets must be executable under the actual environment. The body provides no visible validation of these conditions.

### Width and layout rules

Direct memory reads are explicitly 8-bit or 32-bit. Direct stores are 8-bit, 16-bit, or 32-bit, alongside assignments to global locations whose declaration widths are not all recoverable.

**No explicit 16-bit memory read appears.** Pointer types and 16-bit stores do not establish such reads.

Some dependency results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately. This does not independently establish their calling convention.

Narrow stores retain the destination-width portion. Address arithmetic uses 32-bit quantities, with both signed and unsigned expressions. Signed-overflow and signed-left-shift behavior remain unresolved; universal modular arithmetic is not assumed. Bit-vector deductions below apply where the actual execution model supports the represented 32-bit operations.

Endianness, alignment, atomicity, and memory-map permissions are **documented_only**.

## Behavior

### Ordering and read identity

The sequence has no visible input-validation branch, successful early exit, or local error-return path. Calls and direct accesses retain their represented order.

Separate reads must remain separate observations. Unknown dependencies may modify global or addressed memory. Overlapping global symbols and aliasing can also affect later reads. A captured value remains the value previously obtained; a fresh read is not interchangeable with that capture without an additional stability assumption.

Repeated stores are not reducible to their final value. Their multiplicity can matter for mapped devices or external observers.

### Entry and early dependency activity

The first visible effect is an 8-bit write of the incoming byte to twice the first input’s numeric value.

The first indirect call follows that write. It receives two equal arguments, each formed by shifting the first input left by 12 bits. Its target depends on the unexplained incoming control-flow-related value.

A long ordered series of calls follows. Recurring groups obtain a result and pass its left shift by two into a subsequent invocation. Similar group structure does not establish identical targets or equivalent dependency behavior.

Later, a dependency result determines another byte-write destination by a left shift of three. That destination receives the incoming byte. The next call receives two equal arguments formed by shifting the same result left by 14. Further call groups precede use of the third and fourth explicit inputs.

### Early 16-bit write group

Two call pairs precede the direct stores. The first pair includes a call receiving twice the third-input address and the incoming 32-bit value shifted left by four. The second includes a call receiving two doubled forms of the third-input address.

The subsequent stores have this order:

- Twice the third-input address receives the fourth input as a 16-bit value.
- The third-input address itself receives the low 16 bits of that address shifted left by 15.
- The address multiplied by 128 receives four separate fourth-input writes, followed by four separate zero writes.
- Each of those eight writes is immediately followed by a 16-bit write at the address multiplied by 64.

The first interleaved write uses the earlier left-shift-by-15 value. The remaining seven use the low 16 bits of the third-input address shifted left by seven.

These are numeric address multiplications, not established field offsets. Aliasing is not excluded.

### Three-read global-derived clearing group

A 32-bit global, called the **clearing-source word** here, is read **three times before the first clearing store**:

1. The first read is captured for four later large-multiplier destinations.
2. The second read determines the destination multiplied by 32.
3. The third read determines the first clearing destination, multiplied by 64.

The six following stores each write a 16-bit zero:

| Store order | Destination |
|---|---|
| First | Third read multiplied by 64 |
| Second | Second read multiplied by 32 |
| Third | First captured read multiplied by 1,048,576 |
| Fourth | First captured read multiplied by 524,288 |
| Fifth | First captured read multiplied by 1,048,576 |
| Sixth | First captured read multiplied by 524,288 |

There are no intervening dependency calls in this group. Nevertheless, the three reads are distinct observations. Describing all destinations using one captured value requires a separate stability assumption.

A separate **repeated-clear global** is then assigned zero. It receives further zero assignments after intervening call groups and later clearing phases. Its name does not establish a hardware operation; its exact width and overlap remain unresolved.

### Dependency-derived 16-bit stores and established zero-address stores

Subsequent phases interleave calls with 16-bit stores through dependency-derived addresses. Address forms include doubling, multiplication by 256, addition of a quantity extracted from the low 24 bits, and addition of a dependency result to a multiplied address.

Several address quantities are formed by shifting a 32-bit result left by 16. Under 32-bit bit-vector behavior, their low 16 bits are zero. Narrowing such a quantity, including after further left shifts, yields a zero stored value. This does not make its destination zero. Conversely, a separate extracted-bit calculation can produce a nonzero 16-bit value; it must not be folded into the simple narrowing rule.

A later clearing block is stronger than a possible-zero calculation: its address-forming retained quantities are explicitly zero. Conditional on reaching it, the block performs **twelve consecutive 16-bit zero stores at address zero**, without intervening calls:

- Four stores arise from alternating doubled and direct zero-address forms.
- Four arise from four different multiplier expressions applied to zero.
- Four more arise from repeated multiplier expressions applied to zero.

These are established attempted accesses to address zero, not optional operations or skipped clears. Whether they succeed is environmental. The repeated-clear global is assigned zero afterward.

### Secondary-output groups and the state word

Another call sequence yields a pointer-shaped primary result, followed by zero stores at its doubled address and its direct address.

Four later groups each include a call with three explicit zero arguments and a following call whose secondary output is used as an address. The first three groups each perform four 16-bit zero stores: doubled address, direct address, doubled address, direct address. The fourth performs one doubled/direct pair.

Immediately after the fourth group, a separate 32-bit global, called the **state word**, is assigned zero. Its later accesses have distinct roles:

1. After substantial calls and record-like activity, the state word is read and captured immediately after a 32-bit store.
2. Calls intervene before that capture, shifted left by five, is stored at a dependency-derived destination with a 20-byte displacement. This uses the capture, not a fresh global read.
3. Much later, the state word is explicitly cleared again.
4. Calls follow; a dependency-derived 32-bit destination is cleared; the state word is then read again and captured.
5. That later capture supplies byte values and shifted call arguments.
6. After further activity, a fresh state-word read is multiplied by 33,554,432. The resulting address base is retained across calls and later receives a 32-bit store at displacement 20.

None of these reads is guaranteed to return zero or the same value as another read.

### Byte selectors, record-like accesses, and the destination-base global

A large middle and late region combines:

- 32-bit accesses at computed addresses with displacement 20.
- 32-bit reads at record-like offsets 0 and 4.
- Addresses at offset 12 passed to dependencies.
- Byte reads at computed addresses with displacement 1.
- Byte stores at a fetched unsigned byte plus 17.

The last destination has no additional object base: it lies between addresses 17 and 272 inclusive. It is not established to address the object that supplied the selector.

Selector expressions vary. They include multiplied dependency results, scaled record-derived values, and previously fetched bytes multiplied by two or four. Later selector reads may produce different values after calls. A later zero store therefore need not target an earlier nonzero store.

The record-like accesses establish locations and widths, not a complete schema, ownership model, count, or traversal algorithm. Some word values are captured across calls; others are read again.

A separate global, called the **byte-destination-base global**, participates in three distinct direct reads:

- An earlier read supplies a base for a zero byte store at base plus 17. That captured value also participates in subsequent arguments and selector calculations.
- Much later, after the state word’s second clear and subsequent capture, this global is read again. Base plus 17 receives the low byte of that captured state-word value.
- After more calls, the base global is read again. The new base plus 17 receives the low byte of the captured state word logically shifted right by 22.

The latest captured base is subsequently multiplied by 64 for a 32-bit memory read. That fetched word supplies later stores. The third base read need not match either earlier read.

### Fixed-location word and intermediate byte values

A **fixed-location word at address 68** is directly read three times, each as 32 bits:

1. After a byte store of 8 at offset 17 from a retained computed address, its first read supplies a call argument.
2. After intervening calls and a byte store of 5 at that same offset, its second read supplies another call argument.
3. Much later, its third read supplies a 32-bit value stored at a dependency-derived destination with displacement 20.

The intermediate byte value 8 is observable before replacement by 5. The fixed-location reads are not one shared snapshot.

A subsequent 32-bit read uses an extracted dependency-derived quantity plus 68. This is a separately computed access, not necessarily another read of address 68.

### Late state changes and unconditional tail

A separate **shift-result global** receives an unsigned dependency result logically shifted right by 18. Its assigned value is therefore between 0 and 16,383. Later dependency activity does not establish preservation of that global.

Late pre-tail operations also establish zero-valued retained quantities, repeated selector reads from address 1, and additional 32-bit stores through dependency-derived addresses.

Immediately before the repeating tail, a dependency result shifted left by two supplies a retained unsigned 32-bit value. A selector byte is fetched from **address 1**, and the retained value’s low byte is written at selector plus 17.

The tail has no exit condition. Each iteration contains:

- Five ordered indirect invocations, the first using the current shifted value and the most recently fetched selector shifted left by 18.
- A fresh byte read from **address 1**.
- A byte write at the newly fetched selector plus 17, using the low byte of the retained unsigned value logically shifted right by 22.
- Five further ordered invocations, including one using a result shifted left by two.
- An update of the shifted argument value from the final result, followed by replacement of the retained right-shift source with zero.

The selector-read address remains **1**: its address-forming retained quantity is zero and is not updated in the loop. Dependencies may change the byte stored there, so the selected write destination may change.

The first right-shifted tail write can be nonzero. All later instances store zero under the represented retained-state assignments. Calls and selector reads continue indefinitely if all operations continue normally.

## Side effects

Direct effects comprise byte and 32-bit reads, byte/16-bit/32-bit stores, repeated global assignments, and indirect calls. There is no explicit direct 16-bit read.

Addresses may derive from inputs, globals, dependency results, record contents, small unsigned selectors, or established zero-valued operands. No allocation bounds follow from those expressions.

No explicit allocation, release, or ownership transfer is established. Dependencies are not assumed to preserve globals, retain storage, release storage, or maintain its lifetime.

No visible bounds check, null check, arithmetic check, synchronization, rollback, or local recovery path protects the direct accesses. Dependencies may implement additional behavior, but none is established here.

A fault or non-returning dependency can stop progression after earlier effects have occurred. No atomic-failure guarantee applies.

## Dependencies

F-554cbf37bbb8 is the only supplied opaque function ID. No opaque IDs or contracts are supplied for the indirect callees; their identities remain **documented_only**.

The dependency interface includes calls with zero through four explicit arguments, 32-bit results, apparent paired 32-bit results, and unresolved secondary outputs. Targets are computed from control-flow-related or embedded address values.

An empty explicit argument list does not prove independence from incoming machine state. Repeated call shapes do not prove shared identity, purity, ownership behavior, or global preservation. No dependency is established to be an allocator, deallocator, copier, or reset service.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Entry order.** If the first destination is writable and implicit entry state is defined, the incoming byte is stored before the first call. The call receives two equal left-shift-by-12 arguments.

2. **Separate clearing-source observations.** If the three ordered reads return 1, 2, and 3, and all arithmetic and destinations are valid, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Substitution of one snapshot fails this criterion.

3. **Early narrowing.** Under valid 32-bit bit-vector arithmetic, an even third-input address yields zero when its left shift by 15 is narrowed to 16 bits. An odd address yields 32,768. Alignment validity is a separate condition.

4. **Store multiplicity.** The early destination multiplied by 128 receives four fourth-input writes and four zero writes, interleaved with eight writes at the multiplied-by-64 destination. Final zeros alone are insufficient.

5. **Established address zero.** Reaching the explicit zero-derived clearing block attempts twelve 16-bit zero stores at address zero. An implementation that skips them as null operations is not equivalent.

6. **Captured versus fresh state.** If the state word changes during calls after its first capture, the later left-shift-by-five store still uses the capture. Its subsequent rereads use their newly observed values.

7. **Destination-base reread.** If the byte-destination-base global changes between its late reads, the low-byte and right-shifted-byte stores may use different destinations. Neither must reuse the earlier base.

8. **Fixed-location observations.** If the word at address 68 changes between its three reads, the two call arguments and later stored value reflect their respective observations.

9. **Tail selector location.** If address 1 contains 3 before one tail read and 9 before another, the corresponding writes target addresses 20 and 26. Both selector reads still occur at address 1.

10. **Tail progression.** If the initial retained shifted value is 4,194,304, its first right-shift-by-22 byte is 1; later such bytes are zero. If all calls and accesses continue normally, execution does not return.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered entry boundary and invocation interface.
- Initialization and delivery of implicit entry state and secondary outputs.
- Callee identities, complete calling conventions, and dependency effects.
- Signed-overflow, signed-shift, address-wrap, and fault semantics.
- Alignment, endianness, atomicity, permissions, and device behavior.
- Exact widths of some global locations and overlap among global roles.
- Complete record layouts, allocation bounds, ownership, and lifetimes.
- Environmental interruption or termination of the infinite tail.

Descriptive global roles distinguish access histories; they do not assert disjoint storage. Unknown dependencies and overlapping symbols preclude assuming persistent zero values or interchangeable reads.

## Evidence

**Established static evidence:** The supplied body supports four explicit inputs, unexplained entry state, ordered indirect calls, direct byte and 32-bit reads, multiple store widths, three clearing-source reads before clearing, distinct global access histories, twelve explicit zero-address stores in one block, three fixed-location word reads, and a non-exiting tail whose selector-read address is 1.

**Inferred intent:** Initialization, reset-like processing, and record manipulation are possible interpretations only.

**Evidence limits:** Notices concerning omitted unreachable regions and overlapping global symbols limit interpretation; they neither establish omitted behavior nor resolve storage layout.

No runtime execution, implementation inspection beyond the supplied representation, dependency inspection, or tests have been performed.
