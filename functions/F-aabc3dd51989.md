<!-- Trusted provenance: F-aabc3dd51989; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-aabc3dd51989

## Purpose

F-aabc3dd51989 accepts one represented 32-bit integer, executes a long ordered sequence of indirect calls, performs mixed-width memory updates, and ends with an unresolved indirect transfer.

No application-level purpose is established. Numeric constants, repeated offsets, and address-like values do not establish parsing, formatting, initialization, allocation, or a particular data structure.

This contract distinguishes:

- **Established static evidence:** operations and ordering explicit in the supplied representation.
- **[INFERENCE]:** consequences conditional on a stated interpretation, particularly fixed-width machine arithmetic.
- **documented_only:** behavior not reliably resolved by the available material.

No runtime tests have been performed.

## Interface

### Explicit input

The sole explicit input is represented as a signed 32-bit integer. Its direct use is to supply the first indirect call with that value shifted left eight positions.

**[INFERENCE]** With 32-bit bit-vector shifts, this argument equals multiplication by 256 modulo \(2^{32}\); only the input’s low 24 bits survive. This does not establish defined signed-left-shift behavior for all inputs.

The input is not directly dereferenced. It is not established as an address, size, enumeration, or ownership-bearing handle.

### Implicit inputs

Execution also depends on:

- Entry control-link state, which contributes to the first indirect target.
- Targets derived from embedded locations.
- Ordinary, paired, and secondary-register call results.
- Global memory and memory reached through calculated addresses.
- Address mapping, byte order, alignment support, arithmetic rules, and dependency behavior.

The explicit input alone does not determine an execution.

### Outputs and completion

No explicit return value is represented. Observable outputs include call arguments, dependency effects, direct memory writes, fixed-address operations, and the final indirect transfer.

There is no established success flag, error code, exception interface, or output buffer. Completion requires every reached transfer and access to complete, together with whatever return behavior the final target supports.

### Preconditions

For execution to reach the end of the represented path:

- Indirect targets must be executable under the actual calling convention.
- Every executed memory access must be valid at its calculated address and width.
- Call results subsequently used as addresses must support those accesses.
- Required implicit register results must exist.
- The final target must accept the represented argument arrangement.

No visible validation enforces these requirements. Null, alignment, capacity, and range checks are not established.

## Behavior

### Calls and arithmetic

The opening phase is a long straight-line sequence of indirect calls, without an explicitly represented loop or conditional branch. Calls remain observable even when their ordinary results are unused.

The first call receives the shifted explicit input. Two calls with no explicit arguments follow; the latter supplies a 32-bit result. The next call receives that result shifted left by 8, 16, and 22 positions, in that argument order.

An early paired result supplies another call with its low component shifted left eight positions, its unshifted high component, and its low component shifted left sixteen positions, in that order.

Later calls combine new results, retained earlier results, explicit zeros, masked fields, shifted values, and unresolved secondary-register results. A call lacking explicit arguments does not establish a verified zero-argument prototype. A paired result does not establish a language-level 64-bit return convention.

For represented 64-bit pairs, the low component contains bits 0–31 and the high component bits 32–63. Unsigned whole-pair right shifts by 34, 36, and 44 produce the high component shifted right by 2, 4, and 12, respectively. These relationships do not specify memory byte order.

Masks include low-bit fields of 24, 22, 21, 20, 19, 18, 17, 15, 14, 13, 12, and 11 bits. Explicit unsigned right shifts introduce zero bits.

**[INFERENCE]** Under 32-bit machine arithmetic, each left shift truncates independently. Thus sequential left shifts by 28 and 28 leave zero, but this does not permit removing intervening calls. Signed overflow, signed shifts, and address wrapping remain unresolved.

The complete per-call argument schedule is **documented_only** here; the aggregate description is not evidence that the calls are interchangeable or pure.

### Memory widths and descriptive values

Direct accesses use 8-, 16-, and 32-bit widths. Byte reads used numerically are zero-extended; byte stores retain only the low eight bits. Wider stores cannot be replaced by byte stores without additional environmental evidence.

Observed byte offsets include 1, 4, 5, 8, 9, 13, 16, 17, 21, and 25. Observed 32-bit offsets include 4, 16, 20, 32, 36, 52, 64, 68, 84, 100, and 116. Sixteen-bit stores also occur at scaled addresses.

These offsets do not define a structure. Bases can differ, overlap, come from a byte, or result from multiplication.

The following descriptive quantities identify retained values, not source variables or established objects:

| Quantity | Meaning |
|---|---|
| Shifted retained value | A late paired result’s low component shifted left 25 positions |
| Multiplied base | A later scalar result multiplied by \(2^{25}\) |
| Small base | A scalar result shifted left eight positions, masked to 15 bits, then unsigned-right-shifted six positions |
| Doubled small base | Twice the small base |
| Retained relation value | The 32-bit value read at offset 84 from a base obtained by zero-extending the byte at fixed address 5 |
| Adjusted retained value | Four times the retained relation value, minus 150 |
| Adjusted base | Four times the adjusted retained value |
| Nested value | A later offset-116 read reached through a freshly read, zero-extended offset-5 byte |
| Doubled nested base | Twice the nested value |
| Quadrupled nested base | Four times the nested value |
| Saved global base | A separate global 32-bit read taken before the repeated-store region |

Products and shifts in these descriptions retain their represented widths. Their validity as signed arithmetic or addresses is not promised.

### Initial writes and earlier fixed-address effects

The final paired call result begins the direct-memory phase. Its high component supplies the destination for a 32-bit offset-20 store of the shifted retained value. That high component’s low byte is then written at offset 9 from the shifted retained value.

Next, the multiplied base is stored at offset 84 from 256 times the final pair’s low component. The preceding offset-9 byte destination is written again, this time with the low byte of the shifted retained value.

A 32-bit zero store at offset 20 of the multiplied base precedes an offset-5 byte read there. A zero store at offset 20 of the doubled small base then precedes publication of the zero-extended byte at offset 52 of the multiplied base. The multiplied base’s offset-20 field is subsequently reloaded. Aliasing prevents assuming that this reload still yields zero.

After another zero store through the doubled small base, its offset-21 byte receives the low byte of that reloaded value twice. The fixed-address byte read at address 5 then supplies a separate, zero-extended base.

Three earlier fixed-address writes have explicit data dependencies:

- **Address 1, 8 bits:** receives the low byte of the doubled small base, after the address-5 read and before the ensuing derived offset-21 store.
- **Address 84, 32 bits:** later receives the retained relation value shifted left once. It occurs between an offset-20 store of a different shifted value through the doubled small base and an offset-20 store of the retained relation value through that base.
- **Address 21, 8 bits:** later receives the low byte of the doubled small base, after two offset-21 byte stores carrying the low byte of four times the retained relation value.

The address-84 value is not a constant and is not the doubled small base. The address-1 and address-21 writes are not unspecified metadata. Their arithmetic and address semantics remain subject to the unresolved signed-shift and mapping rules.

### Relational and scaled updates

The intervening memory region repeatedly reads and updates offsets 20, 36, 52, 68, 84, 100, and 116. The retained relation value is captured before its originating offset-84 field is overwritten.

A value reached through the multiplied base’s offset-116 field first receives a shifted retained result at offset 84 and later a different retained result at the same offset. Repeated self-valued offset-36 stores and repeated byte writes occur between those writes. They remain separate observable operations.

Further accesses derive bases from four and eight times the retained relation value, from fields reached through offset 116, and from zero-extended offset-5 bytes. An offset-5 byte is read again later rather than treated as permanently stable. Its resulting offset-116 read supplies the nested value used below.

These patterns establish neither linkage invariants nor ownership. Loaded addresses cannot be assumed distinct from fixed-address storage or other derived destinations.

### Constants and repeated stores

Three distinct writes carry `0x3a`:

- An 8-bit store at four times the nested value.
- A 16-bit store at eight times the nested value.
- A 32-bit store at offset 32 from four times the nested value.

At offset 32 of the adjusted base, four 32-bit stores then occur in order: `0x20`, `0x2f`, a zero-extended byte freshly read at offset 4 of that base, and `0x20`. The intervening read remains observable despite the subsequent overwrite.

The saved global base is read next. A 32-bit `0x20` is written at fixed address 96 before the repeated-store region.

Each group in that region has four writes, ordered as follows: a 32-bit offset-84 store of the quadrupled nested base; an 8-bit offset-25 store through the saved global base carrying the adjusted base’s low byte; an 8-bit offset-17 store through the adjusted base carrying the saved global base’s low byte; and a 32-bit offset-52 store through the saved global base.

The first group uses eight times the retained relation value as its scaled destination base and final stored value. Subsequent groups use eight times the adjusted retained value instead. The saved bases and byte values are retained values, not fresh global reads.

These are repeated writes, not established traversal. Exact repetition count is **documented_only** in this contract; collapsing repetitions is not justified where accesses themselves are observable.

### Tail fixed-address reads and saved fields

After the repeated stores, the tail has this established ordering:

1. A **32-bit read at fixed address 169** is retained.
2. A **32-bit offset-116 read through the quadrupled nested base** is retained.
3. An **8-bit write at fixed address 58** occurs.
4. A **32-bit offset-20 read through the doubled nested base** is saved.
5. A **32-bit offset-4 read through the adjusted base** is saved.

The address-58 byte is the low-eight-bit result of eight times the adjusted retained value plus 48. It is **not** another constant `0x3a` write.

**[INFERENCE]** Under truncating arithmetic, its value is
\[
(8 \times \text{adjusted retained value} + 48)\bmod 256.
\]
This characterizes the stored byte without resolving signed arithmetic in the representation.

The address-58 write precedes both saved field reads and may affect either through aliasing. The address-169 read and derived offset-116 read precede that write and must not be replaced by later reads.

### Address-103 and address-33 byte flow

Following those saved reads, the tail writes the adjusted base’s low byte at offset 13 of the doubled nested base. Through the adjusted base it writes `0x6c` at offset 8 and the saved global base’s low byte at offsets 13 and 9. It then stores the doubled nested base at its own offset 84.

Only then does **fixed address 103 receive the low byte of the saved address-169 value**.

A 32-bit offset-68 read through the doubled nested base intervenes before **address 103 is read as a byte to supply an 8-bit write at fixed address 33**. Thus the address-33 write uses the byte actually read at address 103, not necessarily the byte previously written there. The intervening read is ordered and can itself have environment-dependent effects.

The offset-68 value subsequently supplies:

- A byte at offset 16 of the adjusted base.
- A 32-bit offset-84 store through the saved global base.
- A byte at offset 1 of the doubled nested base, derived by right-shifting the loaded value by the adjusted base’s low eight bits.

The saved global base’s offset-84 field is then overwritten with the adjusted base.

Next, an offset-64 value is read through the adjusted base. The saved offset-4 value is stored at offset 116 through the saved global base; the newly read offset-64 value is stored at offset 16 through the adjusted base; and the doubled nested base is stored at offset 68 through the saved global base.

**Address 103 is then read again**, supplying an offset-9 byte store through the adjusted base. This read follows all those accesses.

Afterward, an offset-9 byte store through the doubled nested base carries the adjusted base’s low byte. A 32-bit offset-68 store through the adjusted base carries the saved address-169 value. A fresh 32-bit offset-84 read through the adjusted base supplies another derived base.

**Address 103 is read a third time**, supplying a second, separate offset-9 byte store through the adjusted base. The intervening stores can alias address 103. Neither offset-9 write is required to equal the other or the address-33 byte.

### Remaining tail and final transfer

The base obtained from the adjusted base’s offset-84 read receives, at offset 13, the low byte of the earlier saved offset-116 value. The doubled nested base’s offset-84 field is restored from the saved offset-20 value.

A fresh offset-20 read through the adjusted base precedes another byte store of the saved offset-116 value, this time at offset 17 through the doubled nested base. The adjusted base’s offset-9 byte is overwritten with the new derived base’s low byte, and its offset-68 field receives that derived base.

The remaining nested accesses preserve these relationships and order:

- An offset-4 read through the doubled nested base supplies a further base.
- A 16-bit `0x65` is stored at twice that further base.
- An offset-100 read through that further base is retained.
- The earlier derived base receives the adjusted base’s freshly read offset-20 value’s low byte at offset 17, followed by a 32-bit value of 100 at offset 84.
- An offset-116 read through the further base is retained.
- An offset-100 read through the doubled nested base supplies another destination.
- The doubled nested base’s offset-9 byte receives the further base’s low byte. The new destination’s offset-84 field receives the retained offset-100 value. A 32-bit store at twice that retained value carries the new destination.

The final indirect transfer receives four represented arguments, in order:

1. `0x72`.
2. The retained offset-100 value obtained through the further base.
3. The offset-20 value saved immediately after the address-58 write.
4. The later offset-116 value obtained through the further base.

Its target, calling convention, and return semantics remain unresolved.

## Side effects

All indirect calls may affect shared state, memory, registers, devices, ownership, or control flow. No dependency is assumed to preserve globals.

Direct effects include dynamically addressed writes and fixed-address accesses at 1, 5, 21, 33, 58, 84, 96, 103, and 169. Widths differ; byte writes can partially overwrite wider fields. Reads may observe earlier stores through aliasing, including changes to address 103 between its separate reads.

No transaction, rollback, or cleanup guarantee is represented. A fault or nonreturning transfer can leave preceding effects intact.

No direct allocation or release operation is identified. This does not establish that dependencies allocate nothing, release nothing, retain nothing, or keep referenced storage alive. Ownership and storage liveness remain **documented_only**.

Atomicity, synchronization, thread safety, reentrancy, and device-memory semantics are unresolved.

## Dependencies

Only the subject function has a supplied resolved opaque identity. The following dependency references are provisional discussion labels:

| Opaque reference | Role |
|---|---|
| F-indirect-001 | Entry-link-derived target receiving the shifted explicit input |
| F-indirect-002 | Collective reference for the remaining opening-phase targets |
| F-indirect-003 | Final unresolved target receiving four represented arguments |

F-indirect-002 does not imply identical targets or interchangeable interfaces. Individual identities, prototypes, state effects, errors, and memory responsibilities are **documented_only**. No ownership or global-preservation guarantee is assigned to any dependency.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

### Initial truncation

Assuming 32-bit bit-vector shifts, inputs `0x00000001` and `0x01000001` both produce first-call argument `0x00000100`. This establishes equality of that argument only, not complete execution equivalence.

### Width-sensitive extraction

For a paired result with high component `0x12345678` and low component `0x9abcdef0`, an unsigned whole-result shift right by 36 produces `0x01234567`. The unshifted high component remains `0x12345678`.

An offset-5 byte of `0xff` used numerically yields `0x000000ff`, not sign extension.

### Earlier fixed-address writes

If the doubled small base is 40 and the retained relation value is 7, with valid arithmetic and accesses, address 1 receives byte `0x28`, address 84 receives 32-bit value 14, and address 21 later receives byte `0x28`. Their intervening effects remain ordered.

### Computed address-58 byte

If the adjusted retained value is 1, truncating arithmetic gives address-58 byte `0x38`, not `0x3a`. The address-169 and derived offset-116 reads precede this write; the saved offset-20 and offset-4 reads follow it.

### Independent address-103 reads

If the saved address-169 value is `0x123456ab`, address 103 initially receives `0xab`. If its three later byte reads observe `0xab`, `0x44`, and `0x55`, respectively, address 33 receives `0xab`, and the two later adjusted-base offset-9 stores receive `0x44` and `0x55`. Reusing one cached byte for all three is unacceptable under those conditions.

### Aliasing and failure

A saved field read must use memory as it exists at that read, including preceding overlapping writes. Conversely, the final transfer must use the retained argument values rather than fresh reads.

If a later access faults, no successful return or undo of preceding effects is promised.

## Uncertainties

The following remain **documented_only**:

- Application purpose, object layouts, boundaries, invariants, aliasing, ownership, and liveness.
- Accuracy of the represented function boundary and control flow.
- Complete per-call schedule and individual dependency contracts.
- Whether paired results are true 64-bit returns.
- Production and lifetime of secondary-register results.
- Signed overflow, signed left shifts, and signed right-shift interpretation.
- Variable-shift behavior: the count is reduced to eight bits, not visibly to five.
- Byte order, unaligned-access support, address wrapping, and low-address validity.
- Global object boundaries and overlapping storage.
- Exact repeated-store count.
- Final-target identity, return behavior, and errors.

**[INFERENCE]** Unusual targets, low-address accesses, and extensive repetition warrant caution about interpreting this as a conventional routine. They do not justify inventing corrected behavior or suppressing represented effects.

## Evidence

This contract uses only the supplied static representation. Prior prose, reviewer feedback, comments, and warning text are not independent behavioral authority.

Static evidence supports the represented input width, indirect calls, bit transformations, mixed-width accesses, fixed-address data dependencies, saved-value timing, separate address-103 reads, lack of visible validation, and final argument arrangement.

No independent implementation inspection, dependency contract, or runtime evidence is available. No runtime tests have been performed. Acceptance examples express conditional consequences, not demonstrated successful executions.
