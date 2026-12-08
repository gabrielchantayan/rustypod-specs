<!-- Trusted provenance: F-ce1cbfa3018f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce1cbfa3018f

## Purpose

F-ce1cbfa3018f performs an ordered sequence of external calls, byte and 32-bit memory accesses, and arithmetic transformations, followed by an unconditional repeating call-and-write cycle.

The static evidence does not establish a business-level purpose. Scaling, masking, and repeated field displacements suggest encoded values or address construction; this is **inferred intent**, not evidence of allocation, initialization, serialization, dispatch, or cleanup.

There is no represented normal return. If execution reaches the terminal cycle and its calls and memory accesses continue to complete normally, execution repeats indefinitely. Faults, nonreturning dependencies, or nonlocal control transfers can prevent that trace.

The supplied representation reports instruction-decoding problems, removed control-flow regions, and overlapping global symbols. This contract describes the represented behavior; its completeness as an executable description remains **documented_only**.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | Passed to the initial unresolved call. |
| Second argument | 32 bits | No explicit body-level use is represented. |
| Third argument | 8 bits | Written to an early computed byte destination. |

The semantic types of these inputs are unknown. Neither 32-bit input is established to be a pointer, count, handle, or signed quantity. Absence of an explicit use of the second argument does not establish ABI-wide independence from it.

### Other required entry state

The visible behavior also depends on:

- An incoming control-link value that determines the first call target.
- An incoming address-base value used for early byte stores.
- An incoming 32-bit payload written by the first represented memory store.
- Two stack-associated 32-bit values used later as byte-store payloads.
- A secondary machine-result component used in late scaled-address calculations.
- Memory at literal and computed addresses.

These are dependencies, not locally initialized defaults. The origin and ABI interpretation of the secondary component remain **documented_only**.

A separate 32-bit stack slot is assigned a derived value before its address is exposed to dependencies.

### Outputs, completion, and preconditions

There is no explicit return value, status result, or error result. Observable outputs are the calls, memory accesses, and exposed stack address. No finite final memory image is guaranteed.

A trace proceeds normally only while reached targets are executable, reads and writes are valid at their represented widths, and the environment supports the low-address accesses. No explicit validation enforces these conditions. Alignment, fault handling, and address-space interpretation are not established.

## Behavior

### Widths, arithmetic, and aliasing

The representation predominantly uses 32-bit quantities, byte accesses, and results represented as 64 bits.

Unsigned 32-bit multiplication and left shifts retain the low 32 bits. Unsigned right shifts are logical. Byte stores retain the low eight bits; unsigned byte loads produce values from 0 through 255. A selector byte plus 0x11 therefore denotes an address from 0x11 through 0x110, not an implicitly allocated object-relative offset.

Some address and payload expressions use signed 32-bit intermediates. Portable overflow and signed-left-shift semantics are not established for those expressions. Their exact executable outcomes outside the defined signed range remain **documented_only**.

Low and high 32-bit portions of represented 64-bit results are consumed separately. Whether these correspond to one ABI-level 64-bit result or multiple machine results is unknown.

Independently computed bases and destinations are **not necessarily different addresses**. Zero results, arithmetic truncation, or other equalities can make them coincide. Accesses can also overlap at different widths. No phase below grants disjointness between fields, selector locations, table reads, globals, or exposed stack storage.

### Call boundaries and ordering

Calls are externally observable boundaries throughout the routine. An unresolved dependency is not assumed to preserve globals, avoid other memory effects, return normally, or refrain from retaining a supplied address.

Consequently:

- Repeated writes remain separate effects even when their destinations and payloads match.
- Selector reads separated by calls must remain fresh reads.
- A captured word remains a snapshot; later memory contents cannot replace it.
- Equal call arguments do not imply equal effects.
- A call without recovered explicit arguments is not established to be argument-free under the actual ABI.

The following phases preserve important memory ordering and call-separated transitions. Grouped calls remain unresolved ordered external interactions, not permission to omit or reorder them.

### Initial forwarding and byte overwrites

The initial call receives the first explicit argument and has a target derived from incoming control-link state. Further calls produce an unsigned 32-bit result.

Four times that result supplies a base. A 32-bit store writes the incoming machine-state payload at base plus 0x14, before a call receives the scaled base.

A later result supplies another four-times base. The routine then writes:

- The low byte of eight times the earlier result at the newer base plus 0x11.
- The third explicit argument at eight times the earlier result plus 0x0d.

A retained extraction is formed by masking the earlier four-times value with 0x7fffffff and shifting right by three.

After intervening calls, the eight-times-derived byte is written at an address formed from the newer unscaled result: mask with 0x3fffffff, shift right by 20, then add 0x11. The low byte of the retained extraction is then written to the destination that received the third argument.

Thus the explicit byte argument is visibly written before its later overwrite. Intervening calls can observe or alter that location.

### Scaling stages

Successive stages use 16, 32, 64, and 128 times the earlier result.

Each stage first writes the scaled value’s low byte at the incoming byte-address base plus one, then writes a call result shifted left by two at the scaled base plus 0x34.

After further calls, each stage writes the byte again and replaces the displacement-0x34 word with the high 32-bit portion of a represented 64-bit result. That result’s low portion, shifted left by two, is passed onward.

The second byte write of the 128-times stage targets literal address 0x01 instead of the incoming base plus one. These addresses may themselves coincide.

The calls surrounding these writes are not wholly uniform. In particular, an intervening call in the 32-times stage receives the original result masked with 0x0fffffff and shifted right by 26, rather than the preceding shifted payload.

### Word setup and conditional selection

A later call result supplies a sixteen-times base. Its displacement-0x14 word receives the earlier newer four-times value and is subsequently cleared after intervening calls.

Another result then supplies:

- A four-times base whose displacement-0x24 word receives that base itself.
- A displacement-0x14 word at that base receiving the preceding setup result shifted left by five.
- An independently computed base formed by masking the result with 0x3fffffff and shifting right by 20.

After calls, the latter base receives corresponding self-base and shifted-payload writes at displacements 0x24 and 0x14. The two bases can coincide, including when the originating result is zero. Their setup operations remain separately ordered.

A represented 64-bit result then controls selection of a retained payload. If its low 30 bits are nonzero, the payload becomes zero; otherwise it retains the four-times value. Bits outside those low 30 do not affect this condition.

A selector byte is read from one plus a base formed by multiplying the early retained extraction by 0x200000. The routine writes the low byte of the masked-and-shifted setup base at selector plus 0x11. Later calls receive the high result portion and, subsequently, another call result together with the selected payload shifted right by five.

Further call-separated operations repeatedly reread that selector location and clear the selected byte destination.

### Stack exposure and table snapshots

The early retained extraction is assigned to a local 32-bit stack slot. Later calls receive its address.

A table-like base is formed by retaining the extraction’s low 11 bits and shifting left by 16. The explicit word reads occur in this order:

1. Base plus eight.
2. Base plus 16.
3. Base itself.

These are separate reads, not an atomic record fetch.

The base word is multiplied by 1024 to supply a selector-read base. Fresh selector reads from that base plus one direct successive byte stores containing:

- The low byte of the word read at displacement eight.
- That word shifted right by 22, truncated to a byte.
- Another retained extraction derived from an earlier shifted call result.

A byte-sized call result shifted left by two is also written at that latter extraction plus three. Other loaded words contribute right-shifted values, larger scales, and repeated equal call arguments.

Subsequent selector-based clears use further computed bases. Later, a fresh read of literal address 0x01 selects a byte write containing the first incoming stack-associated word shifted right by 27. After intervening calls, another fresh read of address 0x01 selects a byte write containing the second stack-associated word’s low byte. The two destinations need not match.

### Cross-links and displacement-0x74 state

A later selector is read from a computed base plus one. Its selected byte destination is cleared, and the selector is retained across calls.

That retained selector is subsequently written into a call-result-indexed word location. A word at four times the selector plus 0x14 receives a separately derived base. After more calls, another call-result-derived displacement-0x14 destination receives the selector.

Further setup operations write four-times values at sixteen-times-base displacement-0x14 locations. One setup is immediately followed by a word read from the corresponding four-times base plus 0x14. That captured word, shifted right by 22 and then left by two, supplies a later store. Calls and possible aliasing prevent treating the read as a reconstruction of the preceding setup write.

A selector-derived base scaled by 0x200000 then receives zero at displacement 0x24. Its displacement-0x74 word is read and retained as another base. After calls, that second base receives zero at displacement 0x24, and its displacement-0x74 word is freshly read as a call argument.

Later split-result portions and ordinary call results supply further displacement-0x14 writes. Selector-directed byte writes include shifted payloads, masked extractions, and clears. A fixed-target unresolved call receives two zero arguments and a shifted result. Two later calls expose the local stack-slot address, once with two zero arguments and once with two equal scaled arguments.

Additional call-separated setup-and-copy stages continue through displacement-0x14 fields. The repeated displacement does not establish a common structure type or disjoint objects.

### Mapped dependency and later displacement-0x74 writes

F-de87e5a99b91 is explicitly called once with three equal arguments.

The shared argument comes from a previously masked 30-bit quantity shifted right by 26, then left by ten and right by seven. Its value is a multiple of eight from 0 through 120.

After further calls, a represented 64-bit result supplies a low 32-bit payload and a high portion shifted left by three. The low payload is first written at displacement 0x74 from the mapped dependency’s shared argument.

After intervening calls, that same retained payload is written at displacement 0x74 from a newly obtained four-times base. These are independently computed destinations, **not proven distinct**. They may coincide; both stores remain observable events.

Further masked extractions supply displacement-0x14 payloads and selector-read bases.

### Captured global value and two separate late snapshots

A global value associated with literal address 0x3c is consumed through its low 32 bits. The supplied declaration does not independently establish the full access width.

The captured 32-bit value is written at displacement 0x14 from a base formed by shifting a retained earlier payload right by seven and multiplying by four. After calls, the same captured value is written again to the same computed destination. There is no explicit global reread for the second store.

Two later word snapshots must remain separate:

**First late snapshot.** A subsequent call result determines both a four-times base and a sixteen-times base. The routine first writes the four-times base at the sixteen-times base plus 0x14. It then reads and captures the 32-bit word at the four-times base plus 0x14, before the next call.

Following intervening calls, the setup write at the retained sixteen-times base plus 0x14 is repeated. The first snapshot is not reread.

**Second late snapshot.** After another group of calls, a newly obtained result determines a new four-times base and sixteen-times base. The routine writes the new four-times base at the new sixteen-times base plus 0x14, then captures the word at the new four-times base plus 0x14.

After further calls, the second snapshot shifted right by eight is stored back to the retained second four-times base plus 0x14.

Neither snapshot is generally derivable from a preceding store. Within either setup, its write and read addresses can coincide, but need not. The two snapshots can also read the same address at different times. Intervening calls and writes can change what the second read observes.

The **first** snapshot supplies later right shifts by eight and 16. Its right-shift-by-16 value is passed to several calls. Eight times its right-shift-by-eight value supplies a later base: a displacement-0x14 word there first receives a new four-times result and, after additional setup and calls, receives that derived base itself.

Further transformations consume the first snapshot’s upper portions, including its value shifted right by 24. The **second** snapshot supplies the separate right-shift-by-eight store described above; substituting the first snapshot would change the represented dataflow.

Late operations also scale the secondary machine-result component by 0x1000000 for a payload and by 0x4000000 for a displacement-0x14 destination. Subsequent setup, copy, and selector-directed byte writes continue before the final cycle.

### Terminal cycle

Before the cycle, a result is masked with 0x3fffffff and shifted right by 25, producing a value from 0 through 31. A setup call receives twice that value, and another call supplies the cycle’s initial retained argument.

Each iteration calls an unresolved target with the retained argument and the current cycle value shifted right by eight. Calls then precede a fresh selector read and byte clear. Another call receives a result shifted left by two; further calls produce the next result.

That next result, shifted left by two, supplies the next retained argument. Shifted left by 26, it supplies the next cycle value. The selector-read address remains computed from a value retained before the cycle, while the byte at that address is reread each iteration.

The first iteration’s right-shifted cycle argument is zero. Later iterations have no corresponding 0-through-31 restriction. No exit condition or progress guarantee is represented.

## Side effects

Established effects include:

- Byte and 32-bit stores to computed addresses.
- A byte store to literal address 0x01 and later fresh reads of that location.
- Consumption of the global value at 0x3c.
- Table-like and displacement-0x14/0x74 reads.
- Writes using displacements including 0x0d, 0x11, 0x14, 0x1c, 0x24, 0x34, and 0x74.
- Exposure of local stack storage to unresolved dependencies.
- Potentially unbounded calls and byte clears.

No allocation, release, ownership transfer, rollback, synchronization, atomicity, thread-safety, or reentrancy guarantee is established. The exposed stack slot belongs to the invocation; callee mutation or retention is unknown. Its exposure does not establish extended lifetime.

No graceful error path is represented. Invalid addresses or dependency failures must not be reinterpreted as validated rejection or recoverable status results.

## Dependencies

### F-de87e5a99b91

One explicit invocation receives three equal arguments, each a multiple of eight from 0 through 120. No explicit return value is directly consumed.

Its memory effects, ownership behavior, failure behavior, termination, and machine-state preservation are **documented_only**.

### Unmapped dependencies

Other calls have no supplied opaque identities. This includes the fixed-target unresolved call; assigning invented identities would overstate the evidence.

Their results supply addresses, payloads, split result portions, and later arguments. No dependency is assumed to allocate, release, validate, preserve globals, preserve exposed storage, or return normally.

## Acceptance examples

These are conditional static implications, not executed tests.

1. **Explicit byte write remains observable.** Given valid early destinations and continuing execution, the third argument is written before its derived-byte overwrite. Keeping only the final write is not equivalent.

2. **Truncation and selector bounds.** A byte payload of 0x128 writes 0x28. A selector of 255 selects address 0x110 after addition of 0x11.

3. **Fresh selector.** If a call changes address 0x01 from 2 to 7, a subsequent selector-based store uses 0x18 rather than 0x13.

4. **Aliasing setup bases.** If the result used for the repeated displacement-0x24/0x14 setup is zero, both computed bases are zero. Both call-separated setup sequences still occur; distinct objects must not be assumed.

5. **Low-30-bit condition.** A represented result containing only bit 30 leaves the selected payload unchanged. Setting bit zero selects zero.

6. **Mapped dependency and aliasing.** An extracted value of 15 yields three arguments of 120. If the extracted value is zero and the later four-times-base result is also zero, both later displacement-0x74 stores target 0x74.

7. **Captured global.** A global change after capture does not supply a new value for the second explicit store of that capture.

8. **Independent late snapshots.** Suppose the first late result is 1: the setup writes 4 at 0x24, then reads the first snapshot at 0x18. Suppose the second result is 2: its setup writes 8 at 0x34, then reads the second snapshot at 0x1c. If those reads observe 0x11223344 and 0xaabbccdd respectively, later first-snapshot right-shift-by-16 uses 0x1122; the second-snapshot write uses 0x00aabbcc. Neither setup write alone determines these read values.

9. **Coincident snapshot addresses.** Equal four-times bases can make both snapshots read the same address. Intervening effects may still make their values differ.

10. **Terminal behavior and faults.** With returning calls and valid accesses, the terminal path keeps iterating. An inaccessible derived address has no established graceful error result.

## Uncertainties

The following remain **documented_only**:

- Executable completeness and accuracy of the static representation.
- ABI, entry-state requirements, and secondary-result conventions.
- Semantic types and higher-level purpose.
- Signed overflow, signed shifts, alignment, endianness, and fault behavior.
- Full width of the global access at 0x3c.
- Meaning of low addresses and all unresolved alias relationships.
- Dependency effects, retained pointers, nonlocal transfers, and termination.
- Concurrency, interruption, and device-memory behavior.

The terminal cycle is represented unconditionally; intentional nontermination is not independently established.

## Evidence

The evidence consists solely of the supplied static representation and opaque dependency mapping.

Established observations include represented input widths, byte and word accesses, masks and shifts, ordered stores and reads, two separate late displacement-0x14 snapshots, the mapped dependency invocation, and the terminal cycle.

Reported decoding, control-flow, and global-overlap limitations constrain executable confidence. They do not justify replacing unusual operations with a familiar algorithm.

No runtime execution, implementation inspection beyond the supplied representation, smoke run, or tests have been performed.
