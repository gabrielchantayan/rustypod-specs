<!-- Trusted provenance: F-cfaf29ffaeea; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cfaf29ffaeea

## Purpose

F-cfaf29ffaeea performs an extended, ordered protocol of indirect calls, computed-address memory accesses, and shared-global updates, followed by an unconditional repeating phase. No normal return is represented.

Its established behavior is a memory-and-call protocol, not a conventional operation on a buffer. Addresses depend on incoming execution context, numeric scaling of an argument address, dependency results, secondary register outputs, and freshly read shared storage.

**Inferred intent:** some portions resemble initialization followed by persistent servicing. No particular device, reset mechanism, scheduler, allocator, or application-level operation is established.

All requirements below are conditional on execution reaching the relevant operations, dependencies returning, and memory accesses completing. Representation warnings concerning omitted regions and overlapping global storage limit conclusions about the original executable.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque quantity | No explicit use shown. |
| Second argument | 32-bit opaque quantity | No explicit use shown. |
| Third argument | Address represented as a pointer to a signed 16-bit quantity | Numeric address seed and direct halfword destination. |
| Fourth argument | 16-bit opaque quantity | Repeated halfword-store payload during the initial burst. |

The third argument does not establish a contiguous buffer. Two accessible bytes at that address are insufficient: other destinations include its numeric address multiplied by 2, 64, and 128. The fourth argument is used as a complete 16-bit pattern; no signed interpretation is required.

### Implicit inputs

Additional inputs include:

- Incoming context used to construct the first indirect-call target.
- An incoming quantity shifted left by four for that call.
- An incoming signed 16-bit quantity shifted left by five for early stores.
- A 32-bit global address seed.
- Other shared globals whose declarations are not supplied.
- Primary, paired, and secondary-register dependency outputs.

For this contract, shared locations have descriptive labels:

| Label | Role |
|---|---|
| **Address seed** | Explicitly read three times before the initial six seed-based stores. |
| **Clear state** | Explicitly assigned zero five times. |
| **Propagation state** | Assigned zero twice and read independently three times. |
| **Destination seed** | Read independently three times; declaration and load width unresolved. |
| **Extracted-result state** | Receives an unsigned dependency result shifted right by 18. |

These labels do not establish that the underlying storage is disjoint.

### Outputs, preconditions, and errors

There is no explicit return value or normal-return path. Observable outputs comprise calls, reads, writes, global updates, and continued loop execution.

Every reached indirect target must be executable under the actual calling convention. Every reached address must support its access width, permissions, and platform alignment requirements. Required implicit inputs and secondary outputs must exist.

These are preconditions, not implemented validation. No explicit null, bounds, alignment, permission, allocation-failure, or dependency-status check is shown. No recovery, rollback, cancellation, or error-return protocol is established. A fault or nonreturning dependency may stop progress, but is not a represented successful termination.

## Behavior

### Widths, arithmetic, and ordering

Direct dereferences explicitly identify byte, halfword, and word accesses: 8, 16, and 32 bits. Paired results are consumed as separate low and high 32-bit portions.

“Low byte” and “low halfword” mean truncation to 8 and 16 bits. Explicit byte loads are zero-extended when converted to unsigned 32-bit quantities. An unsigned right shift inserts zeros. Numeric address scaling is byte-address arithmetic, not an inferred array-element stride.

Exact target treatment of signed overflow, signed left shifts, and integer-to-address conversion is **documented_only**. Examples using 32-bit modular arithmetic state that assumption. Endianness is unresolved; stored bit patterns and access widths do not establish byte serialization.

Distinct displayed reads remain distinct observations. Repeated stores remain distinct effects. This matters even without intervening calls when memory is externally changing, aliased, or device-backed. Where multiple reads occur within one compound expression, their exact relative evaluation order is not independently established.

### Initial calls and halfword burst

Four indirect calls precede the first displayed store. The first receives the third argument’s numeric address doubled and an incoming context quantity shifted left by four. The third receives the doubled argument address in both displayed positions. The second and fourth display no arguments.

Let **P** denote the third argument’s numeric address. The following 18 halfword stores occur in order:

| Position | Destination | Payload |
|---|---|---|
| 1 | 2 × P | Fourth argument |
| 2 | P | Low halfword of the incoming signed 16-bit quantity shifted left by five |
| 3 | 128 × P | Fourth argument |
| 4 | 64 × P | Same shifted incoming quantity |
| 5–10 | Three alternating pairs: 128 × P, then 64 × P | Fourth argument, then low halfword of P shifted left by seven |
| 11–18 | Four alternating pairs at the same destinations | Zero, then low halfword of P shifted left by seven |

Aliasing does not eliminate any store.

### Three address-seed reads and six stores

After the burst, the address seed has three explicit reads, all before the first seed-based store:

1. The first observation is retained for the final four stores.
2. The second observation supplies a retained destination equal to that value multiplied by 32.
3. The third observation supplies the first destination, scaled by 64.

The six halfword-zero stores then target, in order:

| Store | Destination source |
|---|---|
| 1 | Third observation × 64 |
| 2 | Second observation × 32 |
| 3 | First observation × 1,048,576 |
| 4 | First observation × 524,288 |
| 5 | First observation × 1,048,576 |
| 6 | First observation × 524,288 |

A single-snapshot interpretation requires an additional stability assumption. It is not established by the absence of calls between these reads.

### Clear-state chronology and dependency setup

Clear state has exactly five explicit zero assignments:

| Assignment | Position in the represented flow |
|---|---|
| 1 | Immediately after the six address-seed-based halfword stores. |
| 2 | After a four-zero-argument call group and a subsequent group receiving two retained zero values. |
| 3 | After setup groups forwarding returned quantities, including one both unchanged and shifted left by eight. |
| 4 | After the dependency-driven halfword phase, including its final repeated large-scale stores. |
| 5 | After the later zero-derived halfword burst, before primary-result and secondary-register address stores. |

No explicit read of clear state is shown. These assignments do not establish its value across intervening dependencies or potentially aliasing writes.

The setup groups consume zero-valued companions, 32-bit results, and paired results. High portions of paired results supply shifted arguments and address seeds. No success check precedes reuse. A zero result is not rejected before participating in address formation.

### Dependency-driven halfword phase

Six successive groups construct address seeds by shifting dependency-produced quantities left by 16. Call groups separate their memory effects.

For a seed **B**, recurring destinations are:

- Twice B.
- B.
- B plus the masked displacement obtained from its low 24 bits shifted right by 14.
- 256 times B.
- A returned displacement plus 256 times B.

The masked displacement is a byte displacement, not a halfword index.

The groups preserve these distinctions:

| Group | Halfword effects |
|---|---|
| First | Zero at twice the seed; zero at the masked-offset destination; another store at twice the seed using its shifted low halfword; a shifted low halfword at the seed. |
| Second | Zero at twice the seed; the preceding group’s retained halfword at the masked-offset destination; another zero at twice the seed; a newly derived halfword at the seed. |
| Third | Low halfword of the seed at twice the seed; the retained preceding halfword at the masked-offset destination; after calls, an extracted-bit-derived halfword at returned-displacement-plus-scaled-seed, then a shifted halfword at the scaled seed. |
| Fourth | Zero at twice the seed; the retained halfword at the masked-offset destination; after calls, zero at the displacement destination, then a halfword derived using a left shift of ten at the scaled seed. |
| Fifth and sixth | Corresponding ordered stores, but the final retained halfword uses a left shift of eight. |

Under 32-bit modular arithmetic, a seed formed by shifting left by 16 has a zero low halfword. Several stored shifted halfwords consequently evaluate to zero. This does not validate their addresses or permit omission of the writes.

After the sixth group, another address comes from the seed’s low 24 bits shifted right by eight. Stores occur at twice this extracted address and at the extracted address, followed by two repeated pairs through twice the preceding seed and that seed. Four further zero stores alternate between addresses derived from the seed’s upper portion using factors 8,388,608 and 4,194,304. Clear-state assignment 4 follows.

### Zero-derived and secondary-output accesses

Subsequent calls receive explicitly zero-initialized values and shifted versions of those values. Twelve halfword-zero stores then use zero-derived destinations. In the represented arithmetic, all twelve target numeric address zero. Clear-state assignment 5 follows.

A later call sequence supplies a primary returned address. Zero halfwords are written first at its doubled numeric address, then at the address itself.

Four additional call groups supply secondary-register addresses. Each is used in the same doubled-address/base-address order. The first three pairs are each repeated; the fourth pair occurs once.

Secondary outputs are not interchangeable with primary results. Their calling-convention meaning remains **documented_only**.

### Byte and word propagation

The middle phase interleaves call groups with:

- Word stores at scaled addresses plus byte offset 20.
- Explicit byte lookups at scaled addresses plus byte offset 1.
- Byte stores at the zero-extended lookup value plus byte offset 17.
- Word reads whose low bytes become published payloads.

An explicit byte-derived destination lies between numeric addresses 17 and 272 inclusive. It is not a full pointer loaded from memory.

A recurring relationship publishes the low byte of a word at a retained base plus 4 through a lookup associated with that base advanced by 8 and scaled by 1,024. Other lookups use factors 2, 4, 2,048, or larger powers of two. These relationships establish offsets, not a public record type.

Many publication sequences later clear a destination after calls, using a fresh lookup. Some later publications instead use upper extracted bits. Neither the lookup result nor the destination may be assumed unchanged across calls.

Further word effects propagate retained or scaled values through locations at offset 20, including scaling factors 4, 8, 16, 512, and larger powers of two. Some sequences read a word to construct another address. Two sequences write matching bytes at offsets 17 and 1 of a computed base, in that order.

### Propagation-state and destination-seed chronology

Propagation state has the following complete explicit access sequence:

1. **First zero assignment:** after the last secondary-output halfword pair. Its assigned expression is zero because its retained input is explicitly zero.
2. **First read:** much later, after matching-byte publications and a computed word store based on a paired result’s high portion. The captured value is retained across calls, shifted left by five, and written to a computed word destination at offset 20.
3. **Second zero assignment:** after later record-based low-byte and upper-bit publications and their intervening calls.
4. **Second read:** after another call group and a computed word-zero store at a returned address scaled by four plus 20. This retained observation supplies a low-byte publication, shifted call arguments, and a later upper-bit publication.
5. **Third read:** after further calls and a computed word store that publishes a word through a destination derived from that same word. This fresh observation, multiplied by 33,554,432, determines a later word destination at offset 20.

The second and third reads are independent. Neither is necessarily zero, and neither can be replaced with the second zero assignment.

Destination seed has three separate reads, interleaved with that chronology:

| Read | Timing and use |
|---|---|
| First | During the earlier byte-propagation phase, before propagation state’s first read. Converted to an unsigned 32-bit quantity and used directly, plus 17, as a byte-zero destination. The retained quantity subsequently participates in calls and an explicit byte lookup. |
| Second | After propagation state’s second read and further calls. Used directly, plus 17, to publish the low byte of the retained propagation-state observation. |
| Third | After additional calls. Reloaded, converted to an unsigned 32-bit quantity, and used plus 17 to publish the low byte of that retained observation shifted right by 22. After further calls, this same third observation, multiplied by 64, supplies a word-read address. |

Destination seed’s declaration and access width are not supplied. Conversion to an unsigned 32-bit quantity does not prove an eight-bit load. The 17–272 destination bound applicable to explicit byte lookups does not apply to these direct global-derived destinations.

Dependencies can change either global between observations. Computed accesses may also alias shared storage.

### Fixed-address and extracted-address word observations

A retained base receives byte value 8 at offset 17. A word at numeric address **0x44** is then loaded for a dependency call.

After intervening calls, byte value 5 is written at the same retained base plus 17. The word at **0x44** is independently loaded for another dependency call. The second call need not receive the first observed value.

Much later, after further calls and propagation effects, **0x44** is loaded a third time. This observation is stored as a word at a newly returned quantity multiplied by eight plus 20. It is not reuse of either earlier call argument.

A subsequent, distinct word read uses an extracted-bit-derived address: a retained unsigned result is masked to 30 bits and shifted right by 20, and **68 bytes** are added. After intervening calls, the word observed there is copied into a destination based on a newer return value multiplied by four plus 20.

The latter address may numerically coincide with 0x44 when the extracted displacement is zero. Its derivation and observation time nevertheless remain distinct.

### Records and final repeating phase

Later record accesses read adjacent 32-bit words and pass an address 12 bytes beyond the record to a dependency. Record-based byte publications are followed by fresh lookups after calls. Another operation stores the low byte of a scaled result at byte offset 28 of its computed base.

Near the end, extracted-result state receives an unsigned 32-bit dependency result shifted right by 18. The assigned value is between 0 and 16,383. Later calls and byte/word effects precede the final loop.

Immediately before that loop, a retained selector is zero. An explicit byte lookup at selector × 32 + 1 therefore reads numeric address 1. A dependency result shifted left by two supplies an initial low-byte publication at the lookup value plus 17.

Each loop iteration:

- Makes five indirect calls, beginning with a retained 32-bit value and the previously retained lookup byte shifted left by 18.
- Reloads the byte at address 1.
- Publishes the low byte of a retained unsigned word shifted right by 22 at the fresh lookup value plus 17.
- Makes five further calls; the last result, shifted left by two, supplies the next iteration’s retained call value.

For the first loop publication, the retained unsigned word is the initial shifted dependency result. Its right-shifted value can be as large as 1,023 before truncation to a byte. After the first iteration, that publication source is explicitly zero; subsequent publications on this path therefore store byte zero.

No exit condition is represented.

## Side effects

The direct side effects are ordered computed-address reads and writes, explicit global accesses, and indirect calls. Repeated writes, access widths, truncation, fresh observations after calls, and possible aliasing are contractually significant.

No explicit allocation or release operation is identifiable. This does not establish that dependencies allocate nothing, release nothing, retain no references, or transfer no ownership.

Ownership, lifetimes, exclusivity, reentrancy, thread safety, synchronization, and atomicity are **documented_only**. No rollback of earlier effects is shown.

## Dependencies

The supplied map identifies only F-cfaf29ffaeea. No opaque IDs are supplied for its indirect callees; their identities remain **documented_only**, rather than being invented or inferred from recurring target offsets.

Displayed dependency interfaces include zero through four arguments, single 32-bit results, paired 64-bit results consumed as halves, and secondary-register outputs.

No dependency is assumed to preserve globals or addressed memory, return normally, validate inputs, or own or release memory. Calls without displayed arguments or consumed primary results remain potentially observable.

## Acceptance examples

These are conditional static criteria, not executed tests. Numeric arithmetic examples assume 32-bit modular address arithmetic and accessible destinations.

1. **Initial halfword pattern.** With P = 0x123, the retained low halfword of P shifted left by seven is 0x9180. The three payload/seed pairs and four zero/seed pairs remain individually observable.

2. **Distinct seed observations.** If the three address-seed reads return 1, 2, and 3, the six destinations are 192, 64, 0x100000, 0x80000, 0x100000, and 0x80000. Using one observation for every destination is incompatible.

3. **Zero aliasing.** With P = 0, all initial-burst destinations alias. Acceptance requires all 18 stores, not merely their final value.

4. **Clear-state count.** Reaching the byte/word phase requires preserving all five explicit clear-state zero assignments, including both assignments after the dependency-driven halfword phase.

5. **Independent propagation reads.** If propagation state’s second read yields 0x004000AB, its retained publications use low byte 0xAB and later upper-bit byte 1. If its third read yields 3, the later destination based on that fresh read is 0x06000014.

6. **Unbounded global destination seed.** If destination seed’s second read yields 0x300 and its third yields 0x400, their direct byte destinations are 0x311 and 0x411. The retained third observation subsequently supplies word-read address 0x10000. Truncating either global observation to eight bits is unsupported.

7. **Independent fixed-address loads.** If the three observations at 0x44 differ, the two dependency calls and later computed word store consume their respective observations. A subsequent extracted displacement of 5 selects address 0x49, not 0x44.

8. **Explicit byte destination.** An explicit lookup byte of 0xFE selects destination 0x10F when 17 is added.

9. **Unsigned extraction and loop transition.** A dependency result of 0xFFFFFFFF produces 0x3FFF when shifted right by 18. A first-loop publication source of 0xFFC00000 produces byte 0xFF after right shift and truncation; later publications on that loop path are zero.

10. **Inaccessible destination.** No explicit recovery or error return is specified. Earlier completed effects need not be undone.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, implicit inputs, and secondary-output semantics.
- All indirect callee identities and behavior.
- Missing global declarations, access widths, and overlap relationships.
- Signed-shift, overflow, address-conversion, alignment, and endianness semantics.
- Memory-map validity and device-register behavior.
- Ownership and lifetime of computed or dependency-derived addresses.
- Effects of omitted regions and fidelity of the represented executable flow.

Offsets alone establish no public structure, resource policy, or error taxonomy.

## Evidence

This contract is based solely on static inspection of the supplied restricted representation. No runtime tests, implementation execution, external dependency inspection, or independent instruction-level verification have been performed.

Established static evidence includes the explicit access widths, three initial address-seed reads, five clear-state assignments, separate propagation-state and destination-seed observations, three fixed-address word loads, later extracted-address load, dependency-result dataflow, and unconditional final loop.

Initialization and persistent servicing are inferred intent only. Missing platform, dependency, and ownership behavior remains explicitly unresolved.
