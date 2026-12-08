<!-- Trusted provenance: F-5ebfb4fcb37b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5ebfb4fcb37b

## Purpose

F-5ebfb4fcb37b represents a state-mutating execution sequence consisting of dependency calls interleaved with byte accesses, computed-address word accesses, and retained-value transformations. Its visible terminal control flow is an unconditional loop; no normal return is represented.

A domain-level purpose is not established. Scaling, masking, and cross-referenced stores could indicate manipulation of encoded references or shared state. That is **inferred intent**, not a requirement that these operations implement an allocator, collection, serializer, or initialization protocol.

This contract distinguishes:

- **Established static evidence:** operations, widths, transformations, and ordering explicitly supported by the supplied representation.
- **Inferred intent:** possible interpretations without established domain semantics.
- **documented_only:** unresolved behavior that must not be supplied by assumptions.

The supplied material reports invalid instruction data, omitted unreachable regions, and overlapping global symbols. The behavior below therefore describes the represented path conditionally. It does not establish that the recovered interface or control flow is complete or executable.

## Interface

### Explicit inputs

The represented interface has four ordered 32-bit inputs and no explicit return value.

| Input | Established interpretation and use |
|---|---|
| First | Opaque 32-bit value; supplied as both the first and third arguments of the initial dependency call. |
| Second | Opaque 32-bit value; no explicit use appears in the represented body. |
| Third | Opaque 32-bit value; no explicit use appears in the represented body. |
| Fourth | Unsigned 32-bit value; logically shifted right by four to form the initial call’s second argument. |

The apparent nonuse of the second and third inputs does not establish that all corresponding incoming machine state is irrelevant. The actual calling convention is **documented_only**.

### Additional execution inputs

The represented execution also depends on:

- An incoming return-link value used to derive the first call target.
- Two incoming register-held address bases.
- Additional result-register values associated with dependency calls.
- Two incoming stack-held values used later as 32-bit data.
- Shared memory, including an explicitly byte-sized global at absolute address 0x00000001.
- A global associated with absolute address 0x0000003C whose declaration is absent.

The global associated with 0x0000003C contributes a value explicitly converted to unsigned 32 bits. This establishes the width of the captured converted value, **not the width of the underlying memory access**. Its original type, signedness, extent, and load width remain **documented_only**, particularly because global symbols are reported to overlap.

Another stack location is assigned a retained unsigned value and subsequently exposed by address. Its incoming contents are not an established input to the later uses described here.

### Outputs and completion

There is no represented success code, error code, output count, or completion notification. Observable effects include dependency invocations, direct memory writes, ordered memory reads, and exposure of a local storage address.

If execution reaches the terminal loop, dependencies return, and memory accesses succeed, the represented path continues indefinitely. Dependency nonreturn, traps, exceptions, or nonlocal control transfer remain unresolved.

### Widths and arithmetic

Explicit byte accesses are 8 bits. Explicitly typed word accesses are 32 bits. Some dependency results are represented as 64-bit quantities, with their low and high 32-bit halves consumed separately.

These width statements do not classify the undeclared global access associated with 0x0000003C. Only its conversion result and its two subsequent stores are established as 32-bit.

Unsigned right shifts are logical. Byte writes retain the low eight bits of their represented values. Arithmetic established as unsigned 32-bit arithmetic wraps modulo 2³².

Several other address calculations and left shifts involve represented signed integers. Overflow, negative operands, and instruction-level shift semantics at those sites are **documented_only**. Any bit-vector interpretation of those expressions is conditional, not a claim about portable signed arithmetic.

Endianness, alignment requirements, address-space mappings, and access permissions are not supplied.

## Behavior

### Entry and early selector clears

The first observable operation is a dependency invocation. Its arguments, in order, are the first explicit input, the fourth input logically shifted right by four, and the first input again. The call target depends on incoming return-link state.

Several additional calls occur before the first direct store. That store reads an explicitly represented 32-bit word at offset 0x74 from one incoming base and writes its low byte at offset 0x01 of that same base.

The read occurs after the preceding calls. Its result must not be substituted with the value present at entry: those dependencies have no established preservation contract.

The early sequence then performs four selector-based byte clears before the first computed word-store group. Each clear:

- Obtains a fresh byte from offset 0x01 of the other incoming base.
- Treats that byte as a zero-extended numeric address contribution.
- Writes zero to the absolute address equal to that contribution plus 0x11.

Each such destination is between 0x11 and 0x110 inclusive. This is not evidence of a pointer-table lookup or a write relative to the original incoming base.

Dependency calls separate these clears. They must remain distinct observable operations, with independently acquired selectors.

### Computed-address state construction

The next stages use dependency-produced values to form addresses and stored values. Important represented access families are:

| Address relationship | Represented access |
|---|---|
| Sixteen times a dependency result, plus 0x14 | 32-bit zero or scaled-value stores |
| Four times a dependency result, plus 0x14 | 32-bit stores and reads |
| Four times a dependency result, plus 0x24 | 32-bit store of that four-times-scaled contribution |
| Eight times a retained value, plus 0x0D | Byte stores |
| Four times another result, plus 0x11 | Byte store |
| Retained value scaled by 16, 32, 64, or 128, plus 0x34 | Repeated 32-bit stores |

These are address relationships, not a validated object layout or bounded array interface. Aliasing between them is not excluded.

An early sixteen-times-derived word is cleared. A later four-times-derived word is also cleared. Subsequent construction writes four-times-scaled results into sixteen-times-derived slots.

A pair of byte writes first stores the low byte of an eight-times-scaled retained value at a four-times-derived address plus 0x11. It then stores a previously retained low byte at the eight-times-derived address plus 0x0D.

After intervening calls, another byte write uses a masked-and-shifted address contribution, and the byte at the retained eight-times-derived address plus 0x0D is overwritten with a masked-and-shifted derivative. The later write does not eliminate the earlier write from the observable sequence.

A retained unsigned value is explicitly zero before multiplication by 2²⁰. The corresponding byte destinations at that computed base plus one are therefore absolute address 0x00000001 in the represented arithmetic. No missing object base is established.

### Four repeated scaling stages

The stages using factors 16, 32, 64, and 128 each perform two 32-bit stores at offset 0x34 of their respective scaled addresses:

1. A dependency-produced value scaled by four is stored.
2. After more calls, the high 32 bits of a represented 64-bit result replace that word.

Associated byte writes occur before the word writes. In this part of the path, those byte writes target absolute address 0x00000001, including one access expressed directly as a byte global.

The dependency calls between stores may inspect or modify the intermediate state. Neither the initial word stores nor the repeated byte stores may be collapsed into only their final values.

Later operations store a retained scaled contribution into a sixteen-times-derived slot, then clear that same slot after intervening calls.

### Conditional selection

There is one explicit conditional before the terminal loop. It tests only the lowest 30 bits of a represented 64-bit dependency result.

- If at least one of those bits is set, a retained unsigned working value is replaced with zero.
- If all 30 bits are clear, the preceding working value is retained.

The zero replacement is supported by a value explicitly set to zero earlier in the visible path. It is not inferred from a dependency’s return value.

Bits 30 and 31 of the low word, and the entire high word, do not affect this condition. Separately, the high 32 bits are supplied to another dependency. A subsequent call receives the selected working value logically shifted right by five.

Before those calls, a selector-derived byte destination receives the low byte of another retained derivative.

### Derived block and subsequent selector writes

An unsigned derivative is saved in a local 32-bit storage location. A separate address is formed by retaining that derivative’s low 11 bits and shifting them left by 16.

The represented path later reads three explicit 32-bit words from that derived address, in this order:

- Offset 0x08.
- Offset 0x10.
- Offset 0x00.

No dependency call intervenes between these reads. They establish three word accesses, not a complete structure definition. Progress through this section requires those locations to be readable under the actual memory model.

The word captured from offset 0x08 supplies a low-byte selector write and, after more calls, a byte derived by logical right shift by 22. The word from offset 0x10 supplies right-shifted and scaled arguments. The word from offset 0x00 contributes a selector-address base after multiplication by 1024.

Another dependency contributes a byte-sized result that is shifted left by two and truncated into a byte destination. Signed promotion and shift behavior for that expression remain subject to the arithmetic uncertainty already stated.

Further selector-based clears are separated by calls. Later, one incoming stack-held value is interpreted as unsigned 32-bit data and shifted right by 27 for a byte write. A different incoming stack-held value supplies its low byte to another write.

The byte at absolute address 0x00000001 is acquired separately for these operations. An earlier captured selector and a later fresh selector are not interchangeable; dependencies between them may change the global byte.

### Cross-referenced stores and field updates

The middle portion performs paired stores resembling cross-references: a selector value is written into an indexed word slot, and a scaled address contribution is written into a slot derived from that selector.

This establishes neither ownership nor referential integrity. It does not prove list membership, object identity, or a consistency invariant across dependency calls.

A later stage clears a 32-bit word at offset 0x24 of a heavily scaled selector-derived address, then reads its word at offset 0x74. The captured word becomes another address base.

After intervening calls, offset 0x24 of that captured base is cleared. Its word at offset 0x74 is then read for a dependency argument. The second clear precedes the second read.

The saved local 32-bit storage location is subsequently passed by address on two occasions. Both exposures refer to that location. Its contents, retention by dependencies, and lifetime effects cannot be assumed benign or unchanged.

Later, the low 32 bits of a represented 64-bit result are stored at offset 0x74 of one derived base and, after more calls, at offset 0x74 of another dependency-derived address. Both stores use the retained low word. The high word is independently scaled for call arguments.

### Captured global conversion and late transformations

The global associated with absolute address 0x0000003C is evaluated and explicitly converted to an unsigned 32-bit value. The absent declaration prevents determination of the underlying access width or the conversion’s relationship to the original global’s full value.

The established sequence is:

- Capture the unsigned 32-bit conversion result.
- Store it as a 32-bit word at a retained destination derived from an earlier value.
- Invoke intervening dependencies, including a call receiving the captured value.
- Store the same captured 32-bit value again at the same destination.

The destination is formed from an earlier retained unsigned value logically shifted right by seven, scaled by four, and increased by 0x14.

The second store does not reevaluate the global. A dependency may change the source global or the destination between the two stores without changing the retained value used for the second store. Aliasing is not excluded.

Further explicit word reads from four-times-derived addresses supply values used through right shifts by eight or sixteen and additional scaling. Some retained values are written repeatedly after intervening calls. No byte-stream traversal, bounds-checked decoding, or conventional record format is established.

### Terminal execution

Before entering the terminal loop, a dependency result is masked to its low 30 bits and logically shifted right by 25. The resulting value is between zero and 31. A selector-derived byte is cleared, and a dependency receives twice that extracted value.

The terminal loop has no represented exit. Each iteration includes:

- A call using the carried result and the current carried unsigned value logically shifted right by eight.
- Additional dependency calls.
- A fresh selector-byte read and a zero byte store through the resulting low-address destination.
- Further calls producing the next carried result.

On the first iteration, the carried unsigned value is between zero and 31, so its right shift by eight supplies zero.

At the end of each iteration, one result supplies a four-times-scaled carried value and another carried value formed by a 26-bit left shift. Under a 32-bit bit-vector interpretation, the latter depends only on the result’s lowest six bits. The represented signed-shift semantics remain unresolved.

No counter increment, termination comparison, or ordinary return is shown.

## Side effects

The routine directly writes bytes and 32-bit words and invokes dependencies throughout the sequence. It provides no established transaction, isolation, rollback, synchronization, or atomicity boundary.

Repeated stores remain observable because dependencies intervene. Computed addresses may alias each other, selectors, global storage, or other accessible memory. No disjointness guarantee is established.

The explicitly typed byte and word operations have known represented widths. The underlying access to the undeclared global associated with 0x0000003C is an exception: only its unsigned 32-bit converted value and later 32-bit stores are established.

No direct allocation or release operation is identifiable. Dependencies may nevertheless allocate, release, retain pointers, or change ownership. Those behaviors are **documented_only**.

The visible body provides no input validation, null handling, address-range checks, or explicit recovery path. Invalid call targets or inaccessible memory can prevent progress; the resulting machine-level failure behavior is unresolved.

## Dependencies

### F-de87e5a99b91

This identified dependency receives three equal 32-bit arguments in the later portion of execution.

The argument originates from a retained low-30-bit unsigned value shifted right by 26, producing an intermediate value between zero and 15. A later left shift by ten and right shift by seven produce eight times that intermediate value.

Consequently, each argument is an equal multiple of eight between zero and 120 inclusive. The represented call site does not directly consume a return value.

Its completion behavior, shared-memory effects, ownership effects, and register-preservation behavior are unknown.

### Unresolved dependencies

All other dependency identities are **documented_only**. No additional opaque IDs are supplied, so unresolved call sites are not assigned invented identities or presumed to invoke one common function.

Represented calls include no-argument calls, repeated equal arguments, masked and shifted values, local-storage addresses, and results used as address contributions. Some results are represented as 64 bits; additional register results are also consumed.

Actual signatures, result widths, register preservation, global preservation, pointer retention, and memory ownership remain unresolved.

## Acceptance examples

These are conditional static expectations, not runtime test results.

1. **Initial transformation.** If the fourth input is 0xFEDCBA98, the initial call’s second argument is 0x0FEDCBA9. Its first and third arguments equal the first input.

2. **Explicit word-to-byte copy.** If the initial explicit 32-bit read at base plus 0x74 yields 0x123456AB, the following byte store writes 0xAB at that base plus 0x01.

3. **Fresh selectors.** A selector byte of 0x20 targets absolute address 0x31. If an intervening dependency changes the selector to 0x40, the next such operation targets 0x51.

4. **Masked condition.** A low result word of 0x40000000 leaves the preceding working value selected. A low word of 0x00000001 selects zero. Neither outcome depends on the high result word.

5. **Separated result halves.** A represented 64-bit result of 0x1122334455667788 supplies 0x11223344 to a high-half replacement store.

6. **Captured global conversion.** If evaluating the global associated with 0x0000003C and converting it to unsigned 32 bits yields 0xA1B2C3D4, both associated 32-bit stores use 0xA1B2C3D4, even if an intervening dependency changes that global. This example specifies neither a 32-bit source load nor the global’s original value or extent.

7. **Identified dependency bounds.** If the intermediate extraction for F-de87e5a99b91 yields 15, all three arguments are 120. If it yields zero, all three arguments are zero.

8. **Terminal behavior.** If dependencies return normally and accesses succeed, reaching the terminal loop does not produce an ordinary return. A normal exit would contradict the represented loop or require an unresolved control-flow effect.

## Uncertainties

The following remain **documented_only**:

- Executable validity and completeness of the represented path.
- Actual ABI, incoming register state, and stack layout.
- Signed overflow and signed-shift instruction semantics.
- Endianness, alignment, mappings, and permissions.
- The declaration, original width, signedness, extent, and underlying access width of the global associated with 0x0000003C.
- The effect of overlapping global symbols on access interpretation.
- Whether low absolute addresses represent ordinary memory, device state, or recovery artifacts.
- Dependency identities other than F-de87e5a99b91 and all unresolved dependency contracts.
- Allocation, release, ownership transfer, pointer retention, and local-address lifetime effects.
- Reentrancy, concurrency, exceptions, traps, and nonlocal transfers.
- Domain meaning of offsets, scaling factors, and the unconditional loop.

Unknowns must not be resolved by assuming conventional objects, harmless callees, or preserved globals.

## Evidence

This contract uses only the supplied static representation and the supplied opaque dependency mapping. The prior draft and reviewer feedback are not independent evidence of behavior.

The representation supports explicit byte and word accesses, separate result-half consumption, selector reloads, retained-value reuse, call-interleaved stores, the masked conditional, and the unconditional terminal loop.

For the global associated with 0x0000003C, it supports an unsigned 32-bit conversion result retained across calls and reused by two explicit 32-bit stores. It does **not** establish the underlying source-access width: the declaration is absent, and overlapping global symbols are explicitly reported.

Invalid instruction data and removed unreachable regions limit confidence in recovered control flow and interface details. No implementation access, instruction-level validation, or runtime tests have been performed.
