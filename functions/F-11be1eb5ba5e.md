<!-- Trusted provenance: F-11be1eb5ba5e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-11be1eb5ba5e

## Purpose

F-11be1eb5ba5e performs an ordered finite prefix of indirect calls, memory reads, and memory writes, followed by an unconditional repeating region. The supplied representation contains no normal return path.

The established effects are calls to unresolved dependencies and mutation of memory, including shared locations. Repeated clearing and patterned writes suggest initialization or control activity, but this is **inferred intent**, not an established functional role. No allocator, serializer, device interface, or reset protocol is identified.

This contract distinguishes:

- **Established static evidence:** behavior explicitly represented in the supplied body.
- **Inferred intent:** interpretations that do not define acceptance.
- **documented_only:** unresolved properties that cannot support an executable requirement.

Every operation described as reached is conditional on preceding calls returning and preceding accesses completing. The contract describes the displayed body, not an independently validated instruction-level implementation.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit consumption in the displayed body. |
| Second argument | 32-bit opaque value | No explicit consumption in the displayed body. |
| Third argument | Address represented as a pointer to a signed 16-bit element | Used as a numeric address quantity in scaling, shifts, stores, and call arguments. |
| Fourth argument | 16-bit opaque value | Supplies repeated halfword stores in the initial write sequence. |

The third argument does not establish a conventional array interface. Multiplying its numeric address is not equivalent to advancing through successive halfwords. No buffer length, bounds check, null check, or alignment check is displayed.

### Implicit inputs

Execution also depends on:

- An incoming 32-bit execution-state value, shifted left by four for the first call.
- An incoming signed 16-bit execution-state value, shifted left by five for early stores.
- Incoming execution state used to construct the first indirect target.
- A shared 32-bit quantity read three times before the early global-derived clearing stores.
- Other shared-state loads, memory contents, ordinary call results, and additional result-channel values.

The four explicit arguments therefore do not determine the complete trace.

### Outputs and completion

No return value is exposed by the represented interface. The final region has no displayed exit condition, so normal completion is not supported by the supplied evidence.

Observable outputs include 8-bit, 16-bit, and 32-bit stores, shared-state assignments, and dependency calls. There is no established error result, cancellation mechanism, completion flag, or ownership-transfer result.

### Widths and arithmetic

Address construction is represented through 32-bit quantities. Halfword stores retain the low 16 bits; byte stores retain the low eight bits. Some call results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately.

Explicit unsigned right shifts are logical. Unsigned 32-bit arithmetic has the represented 32-bit width. For calculations involving signed left shifts, signed overflow, or conversion between integers and addresses, authoritative machine semantics remain **documented_only**. Where useful below, conclusions are expressly conditional on a 32-bit bit-vector interpretation.

Successful progress requires executable reached targets and valid reached memory accesses. These are environmental preconditions, not locally checked conditions. Byte order, alignment requirements, atomicity, and memory mapping are unresolved.

## Behavior

### Entry calls and initial halfword writes

Four indirect calls precede every direct store displayed in the body:

1. F-U01 receives twice the third argument’s numeric address and the incoming 32-bit execution-state value shifted left by four.
2. F-U02 has no displayed arguments.
3. F-U03 receives twice the third argument’s numeric address in both displayed argument positions.
4. F-U04 has no displayed arguments.

These IDs label call occurrences, not resolved target identities. The calls may have their own memory effects.

For the initial writes, let:

- \(P\) be the numeric third-argument address.
- \(V\) be the fourth argument’s 16-bit pattern.
- \(H\) be the halfword obtained from the incoming signed 16-bit execution-state value shifted left by five.
- \(Q\) be the low 16 bits of \(P\) shifted left by seven, subject to the arithmetic qualification above.

The direct halfword-write trace begins with \(V\) at \(2P\), followed by \(H\) at \(P\).

Eight further pairs follow. Every pair writes first at \(128P\), then at \(64P\):

| Pair | Value at \(128P\) | Value at \(64P\) |
|---|---|---|
| First | \(V\) | \(H\) |
| Second through fourth | \(V\) | \(Q\) |
| Fifth through eighth | Zero | \(Q\) |

Thus this initial region contains eighteen direct halfword stores. Repeated stores are events, not merely final-value requirements. Aliasing, overlapping accesses, or externally observable memory can make every store significant.

### Three shared reads and six clearing stores

The next clearing region reads one shared 32-bit location three distinct times. Denote the observed values, in read order, by \(L_1\), \(L_2\), and \(L_3\):

- The first read captures \(L_1\) for the four stores at the largest scale factors.
- The second read captures \(L_2\) for the destination scaled by 32.
- The third read supplies \(L_3\) for the destination scaled by 64.

All three reads precede the first of these six direct stores. Their values must not be assumed equal. The halfword zero stores then occur in this order:

| Store order | Numeric destination |
|---|---|
| 1 | \(64L_3\) |
| 2 | \(32L_2\) |
| 3 | \(1{,}048{,}576L_1\) |
| 4 | \(524{,}288L_1\) |
| 5 | \(1{,}048{,}576L_1\) |
| 6 | \(524{,}288L_1\) |

The first captured value is retained for the last four stores; the displayed body does not refresh it between them. Conversely, combining the three initial reads into one read would discard represented behavior.

### Shared clearing and early call chains

A shared location designated **G-A** has exactly **five explicit zero assignments** in the finite prefix. They occur:

1. After the six global-derived halfword clearing stores.
2. After the first following four-call chain.
3. After the next result-propagating call sequence, before the substantial result-derived halfword region.
4. After that halfword region and its trailing scaled clearing stores.
5. After the later twelve zero-address halfword stores.

G-A’s declaration width is not established by the supplied material. Its symbolic role does not establish reset semantics. Dependencies or aliased stores might also modify it, but they do not establish a sixth explicit clear.

The intervening call chains pass groups of zeros and propagate prior results into later argument positions. Some results are split into low and high 32-bit portions. Additional results appear through a channel whose calling convention is unresolved.

No displayed success or failure check guards subsequent result use.

### Result-derived halfword region

A substantial middle region constructs address quantities from upper 32-bit result portions shifted left by 16. These quantities feed stores and further calls.

For such an address quantity \(A\), recurring destinations include:

- \(2A\).
- \(A + ((A \mathbin{\&} \text{0x00ffffff}) \gg 14)\).
- \(A\).
- \(256A\).
- A later call result plus \(256A\).

The masked expression supplies an address-dependent displacement, not an established object-field offset.

The region preserves several distinct write patterns:

- A halfword store at \(2A\), followed by one at the masked-displacement destination, then another at \(2A\).
- A store at \(A\) carrying the low halfword of \(A\) shifted left by eight.
- A pair in which the result-plus-\(256A\) destination is written before \(256A\).
- Transfers of halfword values retained from preceding groups.
- One value derived from selected bits of an earlier shifted quantity, followed in later groups by explicitly zero-valued counterparts.

Under a 32-bit bit-vector interpretation, forming \(A\) by shifting left by 16 leaves sixteen low zero bits. Its low halfword, and the low halfwords after further left shifts by eight or ten, are therefore zero. This value simplification does not establish destination validity or permit omission of the accesses.

The region ends with additional paired stores, repeated scaled clearing stores, the fourth G-A clear, and a sequence of calls with zero-valued arguments.

### Zero-address stores and additional result channels

Later address-building quantities are explicitly set to zero. The resulting segment contains twelve direct 16-bit zero stores to numeric address zero.

Different scale expressions and repeated pairs still describe twelve separate stores. No null check or local recovery path is displayed. These accesses must not be reinterpreted as operations on an allocated buffer.

After the fifth G-A clear, calls provide a destination for a halfword zero pair: first at twice that destination quantity, then at the quantity itself.

Four later call groups provide destinations through an additional result channel. The first three groups each perform two repeated zero pairs; the fourth performs one zero pair. Each pair retains the order “doubled destination, then unscaled destination.” Validity and meaning of the additional result channel are **documented_only**.

### Byte-selected addresses and word accesses

The next major region interleaves calls with byte reads, byte stores, and 32-bit accesses.

A recurring operation loads an unsigned byte, zero-extends it, adds 17, and uses the result as the numeric destination of a byte store. If the loaded byte is \(B\), that destination is \(B+17\), ranging from 17 through 272.

This does not load a full-width pointer. A pointer-table interpretation is unsupported.

Stored bytes include:

- Zero.
- Low bytes of shifted call results.
- Low bytes of 32-bit memory reads.
- Bytes obtained after logical right shifts.
- Explicit constants in later direct stores.

Lookup addresses include scaled result-derived quantities, previously captured byte values scaled by two or four, and address one. Some lookup locations are read again after dependency calls. Those reads remain distinct even when their address expressions match: dependencies may change the underlying memory.

The region also performs 32-bit stores at computed destinations displaced by 20 bytes. Bases use several scales, including four, eight, sixteen, and larger powers of two. Common displacement does not establish a common object type.

Several later memory-source groups read a word at a computed base, read another word four bytes later, and pass the address twelve bytes after the base to a dependency. These accesses establish neither a validated record nor a length or ownership contract.

One group writes a byte 28 bytes after a scaled result-derived base. Other groups perform paired byte stores first at a retained base plus 17, then at that base plus one. In a separate sequence, byte value eight is stored at a retained base plus 17; after intervening calls, five is stored at the same direct destination. Both stores remain part of the trace.

### Shared-state reloads and late prefix

A second shared location, **G-B**, is explicitly assigned zero twice. Later explicit reads occur after dependency calls. These reads are not guaranteed to observe zero: no preservation contract is available, and aliases may also matter.

A third shared quantity, **G-C**, is read at separate points and used in byte-store destinations and scaled word-read addresses. Each load consumes the value observed at that point, not a value presumed stable across the prefix.

The body also reads a shared 32-bit quantity at numeric address 68, using it in call arguments and word stores. Other reads use a computed displacement added to 68. Neither the address nor the access pattern establishes a hardware-register or vector-table role.

Near the end of the prefix, an unsigned 32-bit call result is logically shifted right by 18 and assigned to **G-D**. Before any narrowing imposed by G-D’s unresolved declaration, the result lies between zero and 16,383. A subsequent logical right shift of that captured quantity by 19 is necessarily zero.

Further computed word stores include:

- A captured byte-derived value written through an additional result-channel destination with scaling and a 20-byte displacement.
- Zero written to a result-derived word destination.
- Scaled result quantities written at destinations using scales of four and sixteen.

Calls and fresh reads separate these stores. Their destinations must not be assumed to designate disjoint or persistent storage.

### Unconditional repeating region

Before entering the loop, the routine forms a 32-bit quantity from a call result shifted left by two, reads an unsigned byte from numeric address one, and writes the low byte of the shifted quantity at the loaded byte plus 17. It also retains the shifted quantity for the first iteration’s intermediate byte extraction.

Each iteration has two groups of five indirect calls:

- The first group begins with the current shifted result and the previously captured byte shifted left by 18 as its two displayed arguments.
- After the first group, address one is read again. A byte is written at the newly loaded byte plus 17.
- That intermediate stored value is the low byte of the retained quantity logically shifted right by 22.
- The second group begins with a result from the first group shifted left by two.
- The final result of the second group, shifted left by two, supplies the next iteration’s current shifted input.

At the iteration boundary, the retained quantity used for the intermediate extraction becomes zero. Consequently, the first iteration’s intermediate byte can depend on pre-loop state, while every later iteration’s intermediate byte is zero.

The byte captured by the intermediate read is carried into the next iteration’s first call group. The destination is freshly selected at each intermediate read; the second call group does not freeze the backing memory. No displayed branch exits the loop.

## Side effects

Direct side effects comprise the ordered writes and shared assignments described above. Dependency effects are additional and unresolved.

The routine is not transactional. A failed access, trap, nonreturning call, or external interruption can prevent later local operations from being reached. No local rollback is displayed.

Persistence of earlier stored values is **not guaranteed**. A dependency may overwrite earlier destinations before returning, failing, or never returning. Later direct accesses and aliases may also change them.

No operation has an established allocation or release identity. This does not imply that dependencies allocate nothing, release nothing, or preserve referenced storage. Input ownership transfer, lifetime extension, and continued validity after calls are **documented_only**.

Repeated stores do not establish idempotence. Concurrency, synchronization, memory barriers, reentrancy, and visibility to other observers remain unresolved.

## Dependencies

Only F-11be1eb5ba5e has a resolved opaque identity in the supplied mapping.

The dependency labels used here are:

| ID | Scope |
|---|---|
| F-U01 through F-U04 | The four entry call occurrences, individually ordered. |
| F-U05 | Unresolved call occurrences in the remaining finite prefix. |
| F-U06 | The ten unresolved call occurrences in each final-loop iteration. |

F-U05 and F-U06 are occurrence-group labels, not claims that their calls share a target. Similar target-construction offsets do not establish identical targets.

The following dependency properties are **documented_only**:

- Identity, calling convention, argument meaning, and result meaning.
- Validity of additional result channels.
- Shared-state and memory preservation.
- Allocation, release, ownership, and lifetime effects.
- Failure signaling, termination, and exceptional control transfer.

Ignoring a result does not establish purity. The absence of displayed arguments does not establish the absence of implicit inputs.

## Acceptance examples

These are conditional static review cases, not executed tests.

1. **Initial ordering.** If the entry calls return and the destinations are writable, the first direct halfword stores are \(V\) at \(2P\), then \(H\) at \(P\). Replacing the sequence with final-value stores does not preserve the specified trace.

2. **Distinct shared reads.** Suppose the three early reads observe 1, 2, and 3 respectively, and all resulting accesses complete. The six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Substituting one captured value for all three observations is unacceptable.

3. **Explicit shared clears.** On an uninterrupted traversal of the finite prefix, five explicit G-A zero assignments are represented at the stated phase boundaries. Possible dependency or alias writes cannot justify counting a sixth explicit assignment.

4. **Aliased initial destinations.** If scaled destinations coincide, the stores retain their order and multiplicity. With \(P=0\), the initial destinations coincide numerically at zero; no null-input error return is displayed.

5. **Mutation across a call.** If a dependency changes G-B after a clear and before an explicit reload, that reload consumes the newly observed value. Constant-zero substitution is not justified.

6. **Byte-address boundary.** If a reached lookup returns 255, its associated byte store targets numeric address 272. The lookup does not provide a full-width pointer.

7. **Unsigned shift boundary.** A late unsigned result of all one bits yields 16,383 after shifting right by 18. Shifting that captured value right by 19 yields zero.

8. **Loop transition.** If loop calls return and accesses complete, every iteration performs a fresh address-one read before its intermediate store. Only the first iteration’s intermediate byte may depend on the pre-loop retained quantity; later values are zero.

9. **Nonreturning dependency.** If a dependency does not return, subsequent local operations are not reached and no local rollback is displayed. Earlier stored values need not persist: that dependency may overwrite them before or while failing to return.

## Uncertainties

The following remain **documented_only**:

- Authoritative entry signature and implicit-state calling convention.
- Exact signed-shift, overflow, and address-conversion semantics.
- Byte order, alignment, atomicity, and mapped address ranges.
- Widths and overlap relationships of incompletely declared shared locations.
- Dependency identities and contracts.
- Whether indirect targets represent ordinary calls or another executable interface.
- Completeness of the displayed control flow, including omitted regions noted by annotations.
- Runtime validity of zero and other low-address accesses.
- Functional meaning of the accessed structures and shared quantities.

Initialization or control-register activity remains inferred intent only. These interpretations do not resolve access validity, ownership, or dependency behavior.

## Evidence

This contract is derived from the supplied static body. Embedded names, comments, warning annotations, prior prose, and reviewer assertions are not treated as independent authority for intent.

The displayed operations establish three distinct early shared reads, six ordered clearing stores using their separately captured values, five explicit G-A clears, mixed-width accesses, result splitting, fresh shared-state loads, and an unconditional final loop. The absence of local rollback does not establish preservation against unresolved dependency effects.

No implementation access, dependency inspection, instruction-level validation, or runtime tests have been performed. Acceptance examples are conditional consequences of the static representation, not observed execution results.
