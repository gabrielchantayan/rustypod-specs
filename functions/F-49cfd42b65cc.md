<!-- Trusted provenance: F-49cfd42b65cc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-49cfd42b65cc

## Purpose

F-49cfd42b65cc is represented as a state-mutating routine that interleaves numerous external calls with byte and 32-bit memory accesses. Its visible behavior includes extracting bit fields, converting call results into addresses, repeatedly updating selected bytes, and writing related values into fields at offsets 0x14, 0x24, and 0x74.

No application-level purpose is established. In particular, the evidence does not justify describing this routine as an allocator, serializer, device initializer, or container operation. Those interpretations would require information about its execution environment and dependencies.

The supplied representation ends in an unconditional repeating call-and-write sequence. It exposes no normal return path.

This is a **conditional, source-facing contract**, not a verified executable specification. The supplied material reports invalid instruction data and omitted unreachable regions. Consequently, the operations below are established as features of the supplied static representation; their faithful correspondence to an executable remains uncertain.

## Interface

### Explicit inputs

The represented interface has four arguments:

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits, interpretation unspecified | Passed to the first external call. |
| Second | 32 bits, interpretation unspecified | No explicit use is visible. |
| Third | Unsigned 32 bits | Used in address calculations, masked to select a memory region, and copied into a stack-resident word whose address is later passed to dependencies. |
| Fourth | Signed 32 bits | Conditionally shifted left by 10; its resulting bit pattern contributes to a later call argument. |

The absence of an explicit use of the second argument does not establish its irrelevance to an actual calling convention. Unknown calls and incomplete register recovery prevent that stronger conclusion.

### Additional execution context

The four explicit arguments do not suffice to determine behavior. The representation also depends on:

- An incoming register-held base used for an early 32-bit write.
- An incoming unsigned register-held value shifted right by five.
- An incoming return-context value used to compute the first call target.
- Two additional stack-held 32-bit values, read later without a visible initialization in this routine.
- A secondary call-result register used late in the sequence.
- Memory contents, including a byte at absolute address 1 and a global value associated with absolute address 0x3C.

These are **documented_only** interface dependencies. Their provenance, validity, and relationship to the explicit arguments are unknown.

### Outputs and completion

There is no represented return value and no visible normal completion.

Observable outputs consist of memory writes and external calls. If execution reaches the terminal loop and every operation continues successfully, the routine continues indefinitely. A dependency that does not return, an invalid memory access, or an instruction-level failure can prevent further progress; no recovery behavior is visible.

### Width and layout conventions

The representation distinguishes:

- 8-bit memory reads and writes.
- 32-bit memory reads and writes.
- Selected 64-bit call results, subsequently split into low and high 32-bit halves.
- 32-bit address arithmetic.

For conditional acceptance, unsigned arithmetic and unsigned left shifts are interpreted as retaining the low 32 bits. Unsigned right shifts discard low bits and introduce zeros.

Several represented signed values are also multiplied or shifted to form addresses. The intended machine behavior may be 32-bit bit-vector arithmetic, but signed overflow and signed left-shift semantics are not established merely by the supplied notation. Examples relying on those operations are conditional on that machine-width interpretation.

Byte order is not established. Offsets identify access locations, not a validated structure definition.

## Behavior

### Execution model and ordering

The visible execution consists primarily of a long straight-line prefix followed by an unconditional loop. One explicit conditional assignment appears in the prefix.

External calls are interposed between many memory operations. Their ordering is part of the observable trace. Calls shown without explicit arguments must not be assumed to have no implicit inputs, no side effects, or no influence on later memory contents.

Repeated memory operations must remain distinct. A later store of the same value is not redundant when an intervening dependency can observe or change memory.

### Initial state publication

After an initial series of calls, the routine writes a 32-bit value at offset 0x14 from the incoming register-held base. The stored value is the incoming unsigned register-held value shifted right by five.

A later 32-bit call result is multiplied by four to form another base. The routine then:

1. Writes that scaled base at offset 0x24 from itself.
2. Writes twice the incoming register-held base at offset 0x14.
3. Extracts a separate value by masking the call result with 0x3FFFFFFF and shifting right by 20.
4. Makes further calls.
5. Writes the extracted value at offset 0x24 from that extracted value.
6. Writes twice the incoming register-held base at offset 0x14 from the extracted value.

The extracted value is at most 1023. Thus the representation includes accesses at small absolute addresses. It provides no basis for silently interpreting those accesses as ordinary heap-object fields.

The offsets do not prove a common object type: bases are derived in different ways, and the same numerical offset is used for unrelated values.

### Conditional value selection and early byte updates

A dependency supplies a represented 64-bit result. The routine tests whether its low 30 bits are nonzero.

- If nonzero, a working 32-bit value is replaced by the fourth argument shifted left by 10.
- If zero, that working value retains the earlier four-times-call-result value.

This is an assignment choice, not a visible success or failure branch.

The third argument is multiplied by 0x200000 to form a byte-selection base. The routine reads one byte at offset 1 from that base, zero-extends it, adds 0x11, and writes a byte to the resulting absolute address.

This two-stage addressing pattern recurs throughout the routine. A selector byte is used as a small integer address component, not as a full pointer. Every destination produced by this pattern lies between 0x11 and 0x110 inclusive.

The first such write stores the low byte of the earlier extracted value. Following intervening calls, several further occurrences write zero. Each occurrence performs its own selector-byte read; a dependency may therefore redirect a later write by changing that selector.

The high 32 bits of the 64-bit result are passed to a dependency. A subsequent call receives the selected working value shifted right by five.

### Third-argument-selected memory region

The third argument is copied to a stack-resident 32-bit word. Its address is later exposed to dependencies.

A separate memory-region base is formed by masking the third argument to 11 bits and shifting left by 16. Consequently:

- The base depends only on the third argument’s low 11 bits.
- It is a multiple of 65536.
- It lies between zero and 0x07FF0000 inclusive.

At the point where this region is consumed, the represented read order is:

1. A 32-bit word at offset 0x08.
2. A 32-bit word at offset 0x10.
3. A 32-bit word at offset 0x00.

The word at offset 0x00 is multiplied by 1024 to construct another selector base. The word at offset 0x08 supplies byte payloads: first its low byte, and later the low byte of its unsigned right shift by 22. The word at offset 0x10 is shifted right by five and used in subsequent address and call calculations.

There is no visible validation of the selected region or its contents.

### Bit-field extraction and low-address writes

One call-derived value undergoes successive left shifts by four and 21, followed by an unsigned right shift by 27. Under 32-bit bit-vector semantics, the resulting value is the original value shifted right by two and masked to five bits.

That five-bit result participates in:

- A direct byte write at the result plus 3.
- A selector-mediated byte write.
- A later selector base equal to twice the result.

A separate byte-valued call result is shifted left by two and truncated when stored in the direct byte destination.

The prefix also reads the extra stack-held values. One supplies its top five bits to a byte write; another supplies its low byte. The byte at absolute address 1 is read at separate points around external calls. These reads must not be merged.

An important arithmetic consequence follows from the word read at offset 0x10 of the selected region. After its right shift by five, successive left shifts by 12 and 10 produce a value with its low 22 bits clear, under the 32-bit interpretation. Masking that value with 0x003FFFFF therefore yields zero. The associated later selector read is consequently a read at absolute address 1.

This does not authorize replacing every selector read with that fixed address: other selector bases have different origins.

### Related 32-bit field writes

The middle and later prefix repeatedly use call results to derive bases scaled by four or 16. Observable patterns include:

- Storing four times a result at offset 0x14 from 16 times that result.
- Copying a saved scaled value to offset 0x14 of a later call-derived base.
- Writing a selector-byte value into a scaled indexed destination, then writing a related base at offset 0x14 from four times that byte.
- Reading a 32-bit value at a four-times-result base plus 0x14 after an earlier write using a 16-times-result base.

The four-times and 16-times bases are not interchangeable. Neither address equality nor an absence of aliasing is guaranteed.

The routine also clears fields and follows values read at offset 0x74:

1. A zero word is written at offset 0x24 from a byte-derived base scaled by 0x200000.
2. A word is read at offset 0x74 from that base and used in later calls.
3. Zero is written at offset 0x24 from the newly obtained base.
4. Another word at offset 0x74 is read and passed onward.

No validation or ownership transition accompanies these reads and writes.

Later, a represented 64-bit call result supplies a low 32-bit value that is stored at offset 0x74 from two different derived bases, with calls between the stores. Its high half is shifted left by three and passed onward. Neither half is established as an address, length, handle, or status.

### Stack exposure and the named dependency

Two calls receive the address of the stack-resident word initially populated from the third argument. One receives two zero-valued leading arguments; another receives two equal derived values.

Those calls may read or modify the exposed word. The representation does not establish whether the pointer is retained, whether its contents are consumed synchronously, or whether surrounding stack memory is accessed.

F-de87e5a99b91 is called once in the visible prefix with three equal explicit arguments. Under the visible unsigned arithmetic, their shared value derives from a previously masked 30-bit result shifted right by 26, then left by 10 and right by seven. The shared argument is therefore a multiple of eight between 0 and 120 inclusive.

The argument is not established as a size or allocation request.

### Global-derived propagation and terminal loop

Late in the prefix, the routine reads the global value associated with address 0x3C and converts it to 32 bits. The original global storage width is not established.

The converted value is written twice to the same computed offset-0x14 destination, with calls between the writes. Subsequent operations propagate values extracted by right shifts of eight and 16, create further scaled bases, and perform additional offset-0x14 writes.

Another saved value is reduced to its top byte. A later direct byte destination is that byte shifted right by seven, plus 0x1C. Under the visible unsigned derivation, this destination is either 0x1C or 0x1D.

Immediately before the final loop, a masked 30-bit call result is shifted right by 25, producing a value from 0 through 31. A dependency receives twice that value.

The terminal loop executes at least once if reached. Each iteration includes:

- A call receiving the preceding call-derived value and the current unsigned state shifted right by eight.
- Further calls.
- A zero-byte write using a selector read from a previously derived base plus 1.
- A call receiving four times a recent result.
- Further calls that produce the next iteration’s values.
- Replacement of the unsigned state by a result shifted left by 26.

The first iteration’s right-shift-by-eight argument is necessarily zero because the initial state is at most 31. Later iterations do not have that bound.

There is no visible exit test, return, or cleanup path.

## Side effects

Established represented side effects include:

- Numerous dependency calls.
- Byte writes, including writes to small absolute addresses.
- 32-bit writes through arithmetic-derived addresses.
- Reads from argument-derived regions, fixed-address globals, and stack-held values.
- Exposure of a stack-resident word to dependencies.
- Potentially unbounded repetition of calls and byte writes.

No ownership policy is established. There is no justified guarantee of allocation, release, reference-count maintenance, preservation of globals, or preservation of memory across a call.

There is no visible bounds checking, null checking, error return, rollback, synchronization, or exception handling. Those absences do not establish that invalid accesses are safe. Valid execution conditionally requires every reached call target and memory access to be supported by the environment.

Concurrency, interrupt behavior, memory-mapped I/O semantics, and atomicity remain unknown.

## Dependencies

### F-de87e5a99b91

The supplied mapping establishes this dependency’s opaque identity.

Its visible use is a single call with three equal explicit arguments in the range described above. Its behavior, return convention, memory effects, ownership rules, and termination are **documented_only**.

### Unresolved dependencies

All other calls lack supplied opaque identities. Most targets are represented by arithmetic-derived control-flow destinations; one depends on incoming return context.

Some calls supply values used as 32-bit results or split 64-bit results. Many have no explicit arguments shown. No semantic equivalence between these calls is established.

They must remain unresolved dependencies rather than being assigned invented purposes or identifiers.

## Acceptance examples

These examples specify conditional static trace expectations, not executed tests. Each assumes successful prior execution, valid accesses, and returning dependencies.

1. **Early right-shift store.** If the incoming unsigned register-held value is 0xFFFFFFFF, the early offset-0x14 store contains 0x07FFFFFF.

2. **Region aliasing by argument mask.** Third-argument values differing only above bit 10 select the same 65536-aligned region. Their separately stored stack values may still differ.

3. **Selector interpretation.** If a selector read yields 0xFF, the associated byte destination is 0x110. It is not a pointer read from the selector location.

4. **Selector reread after a call.** If one selector read yields 2 and a dependency changes that selector to 5, the corresponding writes target 0x13 and 0x16. Reusing the first destination would violate the represented order.

5. **Conditional assignment.** If the tested 64-bit result has zero low 30 bits, its high half being nonzero does not trigger replacement by the shifted fourth argument.

6. **Five-bit extraction.** If the relevant call result is 0x7C, the successive-shift extraction yields 31, and its direct result-plus-3 byte destination is 34.

7. **Repeated store visibility.** A dependency between the two global-derived stores may observe or alter the destination. The second store must still occur if execution continues.

8. **Loop entry.** If the terminal loop is reached, its first right-shift-by-eight argument is zero. Successful repeated execution does not produce a normal return.

## Uncertainties

The following remain **documented_only**:

- Whether the supplied control flow faithfully represents executable instructions.
- The actual calling convention and complete input state.
- The purposes and contracts of unresolved dependencies.
- Signed arithmetic behavior where the representation uses signed multiplication or left shifts.
- Global storage widths before explicit conversion.
- Memory mapping, byte order, alignment requirements, and access-fault behavior.
- Object boundaries and aliasing relationships.
- Pointer retention and stack-lifetime requirements.
- Whether apparent small-address accesses are intentional platform operations or artifacts.
- Any normal completion behavior outside the supplied representation.

Inferred intent is limited to bit-field extraction and state propagation. Stronger domain interpretations are unsupported.

## Evidence

This contract uses only the supplied static representation and dependency mapping.

Established static evidence includes explicit access widths, arithmetic masks and shifts, relative read/write order, the low-30-bit conditional assignment, the identified call to F-de87e5a99b91, stack-address exposure, and the unconditional terminal loop.

The supplied warnings about invalid instruction data, removed regions, and overlapping global symbols reduce confidence in whole-routine reconstruction. They do not supply replacement behavior.

No implementation access, runtime execution, smoke run, or tests have been performed. No snapshot hash or independently verified provenance is asserted.
