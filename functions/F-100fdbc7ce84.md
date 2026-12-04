<!-- Trusted provenance: F-100fdbc7ce84; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-100fdbc7ce84

## Purpose

F-100fdbc7ce84 performs an extensive ordered sequence of indirect calls, global accesses, and writes to computed numeric addresses. Its final control flow is an unconditional repeating call-and-byte-write cycle. No normal return is represented.

The application-level purpose is unknown. Address scaling and repeated clearing might indicate state or device manipulation, but that is **inferred intent**, not an established identification of the resources involved.

This contract distinguishes:

- **Established static evidence:** access widths, value relationships, and sequencing visible in the supplied representation.
- **Inferred intent:** interpretations that do not add behavioral guarantees.
- **documented_only:** unresolved executable semantics, dependency behavior, storage properties, and representation limitations.

All behavior is conditional on the representation accurately describing execution and on preceding accesses and dependencies completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | Signed 32-bit integer | Doubled to obtain the entry byte-write address; shifted left 12 bits to supply two equal arguments to the first call. |
| Second argument | Opaque 32-bit value | No explicit consumption is shown. Implicit consumption through the underlying calling convention remains unresolved. |
| Third argument | Pointer in a represented 32-bit address space, nominally addressing 16-bit storage | Its numeric address supplies scaled addresses, shifted values, and call arguments. No bounded array traversal is established. |
| Fourth argument | Opaque 16-bit value | Supplies early halfword writes. |

No length, capacity, status destination, or termination request is supplied.

### Implicit inputs

Execution also depends on an incoming byte-valued register state, an incoming control-transfer register, global storage, numeric-address memory reads, ordinary dependency results, and additional register outputs from dependencies.

The explicit arguments alone do not determine the behavior.

### Outputs, preconditions, and ownership

There is no represented return value or normal completion path. Outputs are the ordered memory accesses and calls, including effects introduced by dependencies.

Uninterrupted execution requires every address to support its requested width and every indirect target to support the actual calling convention. These requirements are not validated by the routine.

No allocation, release, ownership transfer, storage lifetime, alignment, or object-capacity guarantee is established. Unknown dependencies must not be assumed to preserve globals or pointed-to memory, or to acquire or release ownership.

## Behavior

### Widths and descriptive labels

Direct memory operations have widths of 8, 16, or 32 bits. Some dependency results are represented as 64-bit quantities whose low and high 32-bit halves are consumed separately.

Address calculations below use 32-bit bit-vector arithmetic where supported by the representation. Overflowing products and left shifts can discard high bits. Byte and halfword writes retain the low 8 and 16 bits respectively. Portable semantics for signed overflow and signed left shifts remain **documented_only**.

Unsigned right shifts are logical. Endianness is not established; values are specified at access width rather than as byte sequences. Scaling a numeric pointer is not ordinary bounded element advancement.

The following labels identify storage roles without assigning application meaning:

| Label | Role |
|---|---|
| **Branch global** | Captured before the mask-controlled optional call sequence. |
| **Scale global** | Read three times to obtain the initial global-derived clear addresses. |
| **Clear global** | Receives five explicit zero assignments. |
| **Destination-base global** | Read three distinct times and used directly as a byte-write base. |
| **State global** | Initially assigned zero, captured for a later shifted word write, cleared late, then read twice more. |
| **Shift-result global** | Receives an unsigned dependency result shifted right 18 bits. |

These labels do not establish that the underlying storage regions are disjoint. Access widths for symbol-only globals whose declarations are absent remain unresolved; captures and calculations use the represented 32-bit values.

### Entry, call prefix, and conditional sequence

The first visible effect is a byte write to twice the first argument. Its value is the implicit incoming byte, not an explicit argument.

The first indirect call follows that write. Its target is formed from the incoming control-transfer register plus 4,094. Both explicit call arguments equal the first argument shifted left 12 bits.

The subsequent prefix contains many calls, including result-producing calls followed by calls receiving the result shifted left two bits. These are observable dependency invocations, not established pure calculations.

Across this prefix, six byte writes use result-derived addresses shifted left three bits and the represented incoming byte as their value. The third of these six writes participates in the optional sequence described below. Between the fourth and fifth, another byte write instead uses an address shifted left 23 bits; the following call receives two zero arguments. Several shift-by-three writes are followed by calls receiving two equal arguments shifted left 14 bits.

For the mask-controlled case, an unsigned 32-bit result supplies both the shift-by-three byte-write address and a test of its low 30 bits. The Branch global is captured before this byte write. If the low 30 bits are zero, an additional call sequence executes. It begins with a call receiving zero and later passes the captured Branch-global value shifted left two bits.

The test is not full-width equality to zero. Either or both top bits may be set without preventing the optional sequence. Both outcomes continue into the common region; neither reports an error or returns.

### Initial 18-event halfword burst

Let \(P\) be the third argument’s numeric address and \(H\) the fourth argument.

After the preceding calls, 18 halfword writes occur without intervening visible calls:

| Portion | Ordered addresses | Values |
|---|---|---|
| First two writes | \(2P\), then \(P\) | \(H\), then the low 16 bits of \(P\) shifted left 15 |
| First alternating pair | \(128P\), then \(64P\) | \(H\), then the same shift-by-15 halfword |
| Next three pairs | \(128P\), then \(64P\), per pair | \(H\), then the low 16 bits of \(P\) shifted left seven |
| Final four pairs | \(128P\), then \(64P\), per pair | Zero, then the shift-by-seven halfword |

Repeated or aliased destinations do not collapse these into fewer access events.

### Scale-global reads and clears

The next burst makes **three separate reads** of the Scale global, in this order:

1. A read retained as a saved value.
2. A fresh read used to calculate the address scaled by 32.
3. Another fresh read used to calculate the address scaled by 64.

The first halfword clear targets the scale-64 address from the third read. The next targets the scale-32 address from the second read.

Four more halfword clears then use the saved first value, in this order: scale 1,048,576; scale 524,288; scale 1,048,576; scale 524,288.

No visible call separates these accesses. Nevertheless, substituting one global observation for all three would assert memory semantics not established by the supplied material.

### All five Clear-global assignments

The five explicit zero assignments to the Clear global occur in the following order. The intervening regions are part of the ordering contract.

| Clear | Position and intervening behavior |
|---|---|
| **1** | Immediately after the Scale-global clear burst. Four indirect calls follow: a four-zero-argument call, a call with no explicit arguments, a two-zero-argument call, and another call with no explicit arguments. |
| **2** | After those four calls. Eight indirect calls follow, alternating argument-bearing calls with calls having no explicit arguments. Dependency results feed subsequent arguments, including a shift left eight and combinations containing zero and repeated results. |
| **3** | After those eight calls. The long represented-64-bit-result and halfword-address-generation region follows, including scaled clears, masked-offset writes, displaced writes, and a concluding repeated halfword burst. |
| **4** | After that halfword region and its concluding burst. Call groups follow whose explicitly represented arithmetic operands remain zero, leading to the 12 zero-address halfword writes below. |
| **5** | Immediately after those 12 writes. Further calls obtain a result-derived pointer and additional register-derived pointers for the subsequent halfword-clearing groups. |

These are five assignment events, not one persistent invariant that the global remains zero. Dependencies or overlapping storage may change the observed contents between them. The exact width of these symbol-only assignments is **documented_only**.

### Dependency-derived halfword regions

After clear 3, call groups obtain represented 64-bit results, forward their halves, and repeatedly form numeric addresses by shifting high halves left 16 bits.

The visible write relationships include:

- Clearing a doubled address.
- Writing at an address plus an offset obtained by masking its low 24 bits and logically shifting right 14.
- Rewriting a doubled address with a truncated shifted value.
- Writing at the derived address itself.
- Writing at 256 times that address, sometimes with an added dependency-produced displacement.

For a base formed strictly by a 32-bit shift left 16, several shifted halfword values reduce to zero under wrapping arithmetic. This does not eliminate their writes.

The concluding halfword region also uses a masked-and-shifted address, writes at a base and its double, and alternates clears at factors 8,388,608 and 4,194,304 of a logically shifted value. Clear 4 follows.

After clear 4, the represented operands used for the next store burst are explicitly zero and have no visible assignments making them nonzero. The resulting burst is **12 halfword writes of zero to numeric address zero**, without intervening visible calls.

These are not null checks. If address zero is inaccessible, the first such write may prevent all later behavior.

After clear 5, a dependency-derived pointer receives zero halfword writes first at its doubled numeric address and then at itself. Four further call groups obtain additional register outputs. The first three outputs each receive four clears alternating between the doubled address and the address itself; the last receives two clears in that order.

The State global is then explicitly assigned zero.

### Byte-selected destinations and word propagation

A long later region interleaves calls with word reads, byte-selection reads, byte writes, and word writes.

A recurring relationship reads a word at a computed base plus four, then writes its low byte to an address selected by an unsigned byte read plus 17. Selection addresses include scaled computed values plus one and transformations of previously selected bytes.

Calls separate many nonzero writes from subsequent zero writes. Selection bytes are often re-read after those calls. A later zero write therefore need not target the earlier destination.

Other byte payloads include logical shifts right 22 and masked shifts right 20. Paired direct byte writes target a base plus 17 and then that base plus one, in that order.

Word writes commonly target a scaled numeric value plus 20. Their payloads include zero, scaled results, saved global observations, and freshly read words. These relationships do not establish a structure layout, validated pointer, or linked-object model.

Where a word-source read and byte-selection read occur within one expression without separate sequencing, their relative read order is **documented_only**. Both must precede the resulting write.

### Destination-base and State-global access timeline

The following global accesses remain distinct even when their values happen to match.

**Earlier Destination-base observation.** Within the long byte-transfer region, the Destination-base global is captured and zero is written at that captured base plus 17. Subsequent calls use the captured value. Later selection reads derived from it are memory-byte reads, not substitutes for additional reads of the global.

**Earlier State-global capture.** Farther into word propagation, the State global is captured before calls. A subsequent word write at a dependency-derived address scaled by four plus 20 receives that saved observation shifted left five. This does not re-read the global at the write.

**Late State-global clear and post-clear capture.** After additional call/write regions, the State global is explicitly cleared. Several calls follow, then a zero word write at a dependency-derived address scaled by four plus 20. Only after that word write is the State global read and saved again. Its value is not guaranteed to be zero.

**Second Destination-base observation.** More calls follow the post-clear State capture. A direct fresh read of the Destination-base global supplies the destination base for a byte write carrying the low byte of the saved post-clear State value.

**Third Destination-base observation.** Another call sequence follows. The Destination-base global is read again into a new snapshot. The routine writes the saved State value shifted right 22, truncated to a byte, at this new base plus 17.

After further calls, that third base snapshot also supplies a word-read address scaled by 64. The resulting word supplies both a word-write value and an address component: it is written at four times itself plus 20.

**Fresh State-global address observation.** After that write, the State global is read afresh and multiplied by 33,554,432. This computed address is saved across another call group. A subsequent word write at that address plus 20 carries the word obtained through the third Destination-base snapshot.

Thus the earlier State capture, the post-clear State capture, and the later address-generating State read are three separate observations. Likewise, none of the three Destination-base reads may be merged across unknown calls.

### Fixed numeric address 68

Three separate 32-bit reads target numeric address 68:

1. After a direct byte write of 8 at a computed base plus 17, the first read supplies an argument to the following call.
2. After intervening calls and a direct byte write of 5 at that same captured base plus 17, a fresh read supplies an argument to another call.
3. Much later, following further call/write regions, another fresh read supplies a word store at eight times a dependency result plus 20.

The byte values 8 and 5 are direct writes, not byte-selected destinations. Calls separate all three reads of address 68; their results need not agree.

Following the third read and more calls, a different word read occurs at **a computed value plus 68**. That computed value is a dependency result masked to its low 30 bits and shifted right 20, giving a range of 0 through 1,023. The resulting address ranges from 68 through 1,091. Its word supplies another word store. Even if the computed value is zero, this is a new read, not reuse of the earlier value.

### Late shifts and terminal cycle

An unsigned dependency result shifted right 18 is assigned to the Shift-result global. The stored value lies between 0 and 16,383. A subsequent shift right 19 of that captured value is necessarily zero. A later independent result undergoes the same two-stage reduction for subsequent call arguments.

Several late byte-selection reads access numeric address one because their represented base operands remain zero.

Immediately before the terminal cycle, a dependency result shifted left two supplies a captured 32-bit value. A byte is read from address one, and the captured value’s low byte is written at the selected byte plus 17.

Every cycle iteration invokes a call group using the current shifted result and the previously selected byte shifted left 18. It then re-reads address one and writes at the newly selected byte plus 17.

The first iteration’s payload is the low byte of the initially captured value shifted right 22: bits 22 through 29. Subsequent iterations explicitly supply zero. Further calls produce the next shifted result used by the next iteration. The latest selection byte is retained for call arguments until the next selection read.

No loop-exit condition is represented.

## Side effects

Direct effects include byte, halfword, and word writes to computed absolute addresses; repeated low-address accesses; global reads and writes; and an unbounded call/write sequence if execution reaches and continues through the final cycle.

No validation, bounds enforcement, rollback, cleanup, error translation, synchronization, or atomicity guarantee is visible.

A fault or nonreturning dependency can leave any completed prefix of these effects. Earlier writes are not undone. Unknown dependencies can introduce additional effects, mutate globals, alter pointed-to memory, or prevent continuation.

## Dependencies

The supplied identity mapping establishes only F-100fdbc7ce84. It does not establish that any indirect call invokes that function recursively.

All other dependencies remain **documented_only unresolved dependencies**; no additional function identities are invented.

Visible interfaces include zero through four explicit arguments, duplicate shifted arguments, 32-bit results, represented 64-bit results split into halves, and additional register outputs used as addresses.

A call with no explicit arguments may still consume implicit machine state. A represented 64-bit result does not independently establish the executable return convention. No dependency preservation, ownership, or error behavior is supplied.

## Acceptance examples

These are conditional deductions, not executed tests. Arithmetic examples assume 32-bit wrapping where needed.

1. **Entry ordering.** With first argument 3 and incoming byte 90, the first visible effect writes byte 90 at address 6. The first call then receives two arguments equal to 12,288.

2. **Masked branch.** Results 0, 1,073,741,824, 2,147,483,648, and 3,221,225,472 select the optional sequence; result 1 does not. Each listed selecting value produces zero when shifted left three in 32 bits.

3. **Halfword burst.** With \(P=2\) and \(H=4,660\), the initial addresses are 4 and 2. Eight pairs then target 256 followed by 128. At 256 the first four payloads are 4,660 and the last four zero. At 128 the first payload is zero and the remaining seven are 256.

4. **Independent Scale observations.** If the three reads return 1, 2, and 3 respectively, the clear addresses are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

5. **Five explicit clears.** A trace reaching the late regions must retain all five Clear-global assignments and the intervening regions identified above. A single initial clear is insufficient.

6. **Mutable global observations.** If the earlier State capture is 3, its later shift-by-five word payload is 96. Independently, a post-clear capture of 4,194,304 gives byte payloads zero and one for the second and third Destination-base observations. A fresh State read of 2 gives the later word-write address 67,108,884.

7. **Distinct address-68 reads.** If the three fixed-address reads return 100, 200, and 300, the first two call arguments use 100 and 200 respectively, while the later word store uses 300. The subsequent computed-address read may supply a fourth, different value.

8. **Re-selection and faults.** Selection bytes 7 and 9 produce destinations 24 and 26. A later zero write need not clear 24. If a zero-address halfword write faults, neither rollback nor terminal-cycle entry is required.

9. **Terminal payloads.** With initial shifted value 4,194,304 and address one consistently containing 5, the pre-cycle byte write at address 22 carries zero, the first iteration carries one, and subsequent iterations carry zero.

## Uncertainties

The following remain **documented_only**:

- Application purpose and resource identities.
- Function-boundary and indirect-control-flow fidelity.
- Complete calling conventions, implicit inputs, and dependency effects.
- Symbol-only global widths and overlapping-storage relationships.
- Signed overflow and signed-shift semantics.
- Memory mappings, alignment requirements, endianness, and fault behavior.
- Ownership and lifetime of referenced storage.
- Read ordering within expressions lacking separate sequencing.
- External mutation and whether dependencies or external events interrupt execution.

Unusual addresses, repeated writes, and unconditional repetition must not be replaced with a conventional initialization API.

## Evidence

This contract uses only the supplied static representation: explicit access widths, arithmetic relationships, ordered global observations, call boundaries, the low-30-bit condition, five Clear-global assignments, and the final unconditional back edge.

Annotations report omitted unreachable regions and overlapping global symbols. They limit confidence in completeness; they do not establish behavior for omitted regions or resolve aliasing.

No implementation inspection beyond the embedded material, dependency inspection, runtime execution, trace capture, or tests has been performed. All acceptance examples are conditional static criteria, not observed results.
