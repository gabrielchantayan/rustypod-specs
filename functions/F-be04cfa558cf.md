<!-- Trusted provenance: F-be04cfa558cf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-be04cfa558cf

## Purpose

F-be04cfa558cf performs an extended sequence of dependency calls, integer-derived memory accesses, byte updates, and 32-bit word updates. The supplied static representation ends in an unconditional repeating call-and-write cycle; it contains no reachable normal return.

A domain-level purpose is not established. In particular, the evidence does not justify describing this function as an allocator, serializer, device initializer, interpreter, or cleanup routine. Its observable contract is a stateful execution trace involving unresolved dependencies and memory whose addresses are derived from arguments, dependency results, and ambient machine state.

**Evidence qualification:** the supplied representation reports invalid instruction data and omitted unreachable regions. Consequently, the behavior below describes the represented execution, conditional on its control flow, operation widths, and call boundaries being accurate. It is not a verified machine-level specification.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits, otherwise uninterpreted | No explicit use appears in the represented body. |
| Second argument | 32 bits, otherwise uninterpreted | Passed to the first unresolved call. |
| Third argument | Unsigned 32 bits | Used in a logical right shift by four and in an early address calculation involving multiplication by 2²⁰. |

The apparent lack of use of the first argument does not establish that it is irrelevant at the actual calling-convention level. Unresolved calls and incomplete recovery of register arguments prevent that stronger conclusion.

### Ambient inputs

The represented execution also depends on:

- An incoming return-link value used to derive the first call target.
- An incoming register value stored by an early 32-bit write.
- Additional register-result components not fully represented as ordinary return values.
- Stack-associated 32-bit values beyond the three explicit arguments.
- Existing contents of low-address memory and dependency-derived memory.
- Results from numerous unresolved calls, including several represented as returning 64 bits.

These are effective inputs, not validated optional parameters. Their required initialization, provenance, and valid ranges are **documented_only**.

### Outputs and completion

No explicit return value is represented.

If every dependency returns and every represented memory access completes, execution eventually reaches a terminal loop that repeats indefinitely. There is no represented success status, error status, finite completion count, or ordinary completion event.

A dependency that does not return, a memory-access fault, or externally interrupted execution can prevent arrival at that loop. The evidence does not define those outcomes as handled errors.

### Preconditions

Execution requires all actually reached call targets to be executable under the applicable calling convention and all actually reached memory accesses to be valid for their represented widths.

This includes low-address accesses. A byte used as an address selector is zero-extended to a value between 0 and 255, then increased by 0x11. Such writes therefore target addresses from 0x11 through 0x110, not arbitrary full-width pointers.

There is no represented bounds checking, null checking, address validation, or dependency-result validation.

## Behavior

### Arithmetic and access model

The represented dataflow predominantly uses 32-bit integers and address calculations. Unsigned right shifts are logical. Byte stores retain only the low eight bits of the supplied value; word stores retain 32 bits.

For unsigned 32-bit arithmetic, multiplication and left shift discard bits above bit 31. Expressions represented using signed integers are less secure evidence: signed overflow and some signed shifts are not a sound portable arithmetic contract. Their apparent intended interpretation is fixed-width machine arithmetic, but the exact machine-level result is **documented_only** where signedness matters.

Several masks have materially different meanings and must not be treated as interchangeable:

- 0x3FFFFFFF retains the low 30 bits.
- 0x7FFFFFFF retains the low 31 bits.
- 0x003FFFFF retains the low 22 bits.
- 0x000007FF retains the low 11 bits.

Masking occurs before the subsequent shift where shown by the represented dataflow. An earlier left shift can already have discarded high bits.

Some calls supply 64-bit results. Later operations independently consume their low and high 32-bit halves. This does not establish a numerical interpretation, signedness, or two-field structure for the result.

### Execution ordering

The represented body is predominantly a long, ordered sequence. Repeated groups of unresolved calls separate many direct accesses.

The contract must preserve those call boundaries. They are potential externally observable operations and potential changes to memory or global state. Two direct writes with matching address expressions are not necessarily redundant if calls occur between them.

For a byte-selected write, the direct access order is:

1. Read the selector byte from the current selector address.
2. Zero-extend the selector.
3. Store one byte at selector plus 0x11.

Where this pattern appears again after calls, the selector is read again unless the representation explicitly retains an earlier selector value. A dependency may therefore redirect a later store by modifying the selector byte.

Likewise, a retained integer value is not the same as a retained memory value. Later writes can reuse an earlier snapshot even after dependencies have changed its original source.

### Opening effects

The first unresolved call receives the second explicit argument. Further unresolved calls precede the first direct store.

The earliest represented word updates use dependency-produced integers to select destinations at offsets of 0x14. Their address families include:

- Four times a result, plus 0x14.
- Sixteen times a result, plus 0x14.

The first such store writes an ambient register value. Later stores write four-times-result values or previously retained scaled results. No evidence establishes that these destinations are fields in allocated objects.

The third argument participates in an early call as its logical right shift by four. It also selects a byte through an address derived from multiplication by 2²⁰, followed by addition of one. That selector controls a byte store at offset 0x11.

Subsequent early operations:

- Store the low byte of a dependency result shifted left by two.
- Perform further selector-based zero stores.
- Store zero at absolute address 0x2A.
- Read the selector at absolute address 1 and clear the byte at that selector plus 0x11.

The width of the store at 0x2A is not established by the supplied declaration. It must not be specified as a byte store merely because neighboring effects are byte-oriented.

### Byte snapshots and repeated clears

An early retained selector from absolute address 1 is used as a base for a 32-bit read at offset 0x74. The low byte of that read is written at offset one from the same retained base.

A similar read-word/write-byte pattern later uses a dependency-derived base scaled by four. It occurs twice, with unresolved calls between the occurrences. Each represented word read is distinct; no constant-memory assumption is justified.

Another operation reads a global value at absolute address 0x74 and stores its low byte at absolute address 1. The original width of that global read is not established.

The function then repeatedly clears bytes selected through absolute address 1 and performs zero-valued word stores at scaled destinations. These are individual observable writes, not a proven single initialization transaction.

### Scaled cross-location updates

A middle section uses retained dependency results at several scales. Its direct writes include:

- Byte writes at offsets 0x11 and 0x0D.
- Word writes at offsets 0x14 and 0x34.
- Byte writes at a separate selector location.

A retained unsigned result is successively associated with bases scaled by 16, 32, 64, and 128. At each of these bases, the represented sequence writes a shifted result to offset 0x34, executes unresolved calls, and later writes the high 32-bit half of a 64-bit result to that offset.

The intervening calls are part of the behavior. The later store cannot replace the earlier one in an observationally equivalent contract.

Other updates store a base-derived value at offset 0x24 and another retained scaled value at offset 0x14. One later base is obtained by masking a result to 30 bits and shifting it right by 20. This produces a base in the range 0 through 1023; it is not equivalent to using the earlier four-times-result address.

### Explicit conditional selection

A represented conditional examines the low 30 bits of a 64-bit dependency result.

- If any tested bit is set, a retained value used by a later call becomes zero.
- If all tested bits are clear, that retained value remains unchanged.

This follows because the value assigned on the nonzero branch is a left shift of a retained zero. The condition does not test whether the entire 64-bit result is zero: a nonzero high half alone does not select the nonzero branch.

The next selector-based byte store occurs regardless of which branch is taken. A subsequent call receives the high 32-bit half of the 64-bit result, and a later call receives the branch-dependent retained value shifted right by five.

### Indexed memory and stack-associated state

The function stores a retained value in a stack-associated 32-bit slot. Later calls receive the address of that slot.

The evidence establishes address exposure to dependencies, not ownership transfer, output-buffer size, retention permission, or lifetime beyond the call.

A separate memory base is formed by retaining 11 bits of an integer and shifting left by 16. This limits the represented base to multiples of 65,536, from zero through 0x07FF0000.

At this base, the represented direct reads occur in this order:

1. A 32-bit word at offset 8.
2. A 32-bit word at offset 16.
3. A 32-bit word at offset 0.

The offset-zero word is scaled by 1024 and used to select a byte at offset one. That byte redirects subsequent stores to selector plus 0x11.

Other stack-associated values later contribute the upper five bits of a 32-bit value and the low byte of another value to byte stores. Their status as caller arguments, prior frame contents, or recovered internal state is unknown.

### Later word propagation

Later operations propagate retained values through addresses using offsets 0x14, 0x24, and 0x74. They include:

- Zero stores at offset 0x24.
- Word reads at offset 0x74.
- Stores of retained values to multiple offset-0x14 destinations.
- Stores of a dependency-produced low result half to offset 0x74.
- Extraction of word portions using logical right shifts by 8 and 16.
- Repeated byte-selected stores and clears.

A value read from absolute address 0x3C is converted to an unsigned 32-bit quantity and written twice to the same retained destination, with unresolved calls between the writes. The width of the original global read is unknown.

No object identity, list topology, field meaning, or reference-count interpretation is established by these recurring offsets.

### Terminal repetition

Before the terminal loop, a dependency result is masked to 30 bits and shifted right by 25. The resulting value lies between 0 and 31. A pre-loop call receives twice that value.

The loop then repeatedly:

- Calls unresolved dependencies using the retained result and a logical right shift by eight of another retained value.
- Reads a selector byte from a retained derived address.
- Stores zero at selector plus 0x11.
- Makes further unresolved calls.
- Retains a final call result, its left shift by two, and its left shift by 26 for the next iteration.

On the first iteration, the right-shift-by-eight argument is necessarily zero because its source is at most 31.

For later iterations, under the represented 32-bit shift interpretation, shifting the retained left-shift-by-26 value right by eight extracts the prior result’s low six bits into bit positions 18 through 23. This argument is therefore not generally zero.

There is no represented loop exit or counter-based stopping condition.

## Side effects

Established direct side effects are byte and word memory writes, modification of low-address global storage, and exposure of a stack-associated address to dependencies.

The function is not established as pure, reentrant, thread-safe, atomic, or idempotent. Dependencies can observe intermediate stores. Overlapping addresses can make later reads depend on earlier writes.

No direct allocation, deallocation, file operation, network operation, or synchronization primitive is identified. This does not exclude such effects inside dependencies.

There is no established ownership transfer for any value that resembles an address. Unknown callees must not be assumed to preserve globals, retain no pointers, or allocate or release memory.

No rollback, exception translation, fault recovery, or resource cleanup is represented.

## Dependencies

### F-de87e5a99b91

One direct call to F-de87e5a99b91 is established.

All three represented arguments are equal. On the represented dataflow, the common value originates from a 30-bit-masked value shifted right by 26, then shifted left by 10 and right by seven. Its range is 0 through 120 in multiples of eight.

Its return value is not explicitly consumed at that call site. Its global, memory, register, ownership, and completion effects remain **documented_only**.

### Unresolved dependencies

Most calls lack mapped opaque function IDs. They remain unresolved dependencies rather than receiving invented identities.

Their represented interfaces vary: zero to four visible arguments, 32-bit results, 64-bit results, and incompletely modeled additional result components. Many targets are formed from retained control addresses and fixed displacements.

No equivalence between different call sites is established. Calls with no visible arguments may still depend on ambient machine state.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Byte truncation:** If a reached byte store receives 0x12345678, the stored byte is 0x78. A four-byte write would not match the represented width.

2. **Selector zero-extension:** If a selector read yields 0xFF, the following selector-based store targets 0x110. It does not use a sign-extended negative selector.

3. **Fresh selector reads:** If an intervening dependency changes a selector from 0x20 to 0x40, a later fresh selector-based clear targets 0x51, not 0x31.

4. **Masking before shifting:** If the third argument is 0xFFFFFFFF, its logical right shift by four is 0x0FFFFFFF. Under unsigned 32-bit arithmetic, its multiplication by 2²⁰ is 0xFFF00000.

5. **Indexed read order:** If the masked-and-shifted memory base is 0x00010000, the three relevant word reads occur at 0x00010008, 0x00010010, and 0x00010000, in that order.

6. **Conditional distinction:** If the tested 64-bit result has a zero low half and a nonzero high half, the low-30-bit condition is false. The retained branch-dependent value is not forced to zero by that condition.

7. **Repeated stores:** If calls between two matching stores observe memory, both stores remain part of the accepted trace. Final memory equality alone is insufficient.

8. **Terminal progression:** If dependencies keep returning and accesses succeed, reaching the terminal loop does not lead to normal completion. Its first right-shift-by-eight argument is zero; subsequent values depend on prior results.

9. **Fault exposure:** If a reached derived destination is unwritable, no represented validation or rollback precedes the store. A graceful error return is not an established requirement.

## Uncertainties

The following remain **documented_only**:

- Accuracy of recovered control flow and call boundaries.
- Actual calling convention, including hidden inputs and additional result registers.
- Widths of incompletely typed global accesses.
- Signed arithmetic behavior where overflow or signed shifts are involved.
- Endianness, alignment requirements, and memory-mapped I/O properties.
- Valid address ranges and semantic memory layouts.
- Dependency side effects, nonreturn behavior, and pointer retention.
- Domain purpose and any intended termination outside the represented body.

The unconditional terminal loop is established by the supplied representation, not by runtime observation.

## Evidence

The supplied static representation is the sole evidence.

It supports three explicit 32-bit inputs, extensive unresolved calls, byte and 32-bit memory operations, masked and shifted address derivation, one explicit conditional selection, one mapped call to F-de87e5a99b91, stack-address exposure, and an unconditional terminal loop.

It also contains warnings about invalid instruction data, omitted unreachable regions, and overlapping global symbols. Those limitations constrain confidence in the represented interface and execution.

No implementation inspection, dependency inspection, runtime tests, memory traces, or dynamic validation has been performed.
