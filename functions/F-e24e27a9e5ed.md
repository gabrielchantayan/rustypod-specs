<!-- Trusted provenance: F-e24e27a9e5ed; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e24e27a9e5ed

## Purpose

F-e24e27a9e5ed performs an ordered sequence of indirect calls, computed-address memory accesses, and global-state updates, followed by unconditional repetition. No normal return path is represented.

Application-level purpose is not established. Initialization or control-state programming is plausible **inferred intent**, not a contractual requirement. The evidence does not establish a reset service, safe memory clear, device protocol, or successful startup operation.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, ordering, and data dependencies.
- **Inferred intent:** interpretations that do not constrain acceptance.
- **documented_only:** unresolved behavior that must not be replaced with invented semantics.

All progression is conditional on earlier accesses completing and indirect callees returning. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four arguments and no declared result.

| Position | Width and kind | Established use |
|---|---|---|
| First | Signed 32-bit integer | Shifted left by 12 to supply two equal arguments to the first indirect call. |
| Second | Signed 32-bit integer | Multiplied by two to determine the initial byte-write destination. |
| Third | Pointer to 16-bit storage, converted through 32-bit integers | Supplies an address, scaled absolute destinations, and truncated payloads. |
| Fourth | 16-bit value | Supplies repeated early halfword-write payloads. |

The third argument is not established as an array base. Multiplying its integer representation by 2, 64, or 128 forms absolute addresses; these are not demonstrated offsets within one allocation. No length, capacity, allocation boundary, or ownership annotation accompanies it.

### Implicit inputs

Execution additionally depends on:

- An incoming register-derived byte used by the initial store.
- An incoming register-derived integer shifted left by four for an early call.
- Incoming link-register state selecting the first indirect-call target.
- Indirect-call results, including paired 64-bit results.
- Additional register-derived outputs not captured by the represented return signatures.
- Global storage and memory at computed or fixed addresses.

The four explicit arguments therefore do not define a reproducible standalone execution.

### Outputs, preconditions, and errors

Observable outputs are memory accesses, global updates, and calls. There is no represented scalar result, error return, validation branch, rollback, or cleanup path.

For uninterrupted execution, every reached source and destination must support its access width, and every indirect target must be executable under the actual calling convention. Target-specific arithmetic, alignment, pointer conversion, and low-address access semantics must support the represented operations.

A non-null third argument is neither an established requirement nor sufficient for safety. Faults, non-returning dependencies, or external termination may interrupt execution after earlier effects have occurred.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and paired 64-bit results. Narrow stores retain the low 8 or 16 bits of their payload. Word reads supplying byte payloads remain 32-bit reads followed by narrowing.

Paired results are separated into low and high 32-bit words. This establishes two-word dataflow, not an application-level 64-bit numeric interpretation.

Unsigned right shifts are logical. Several left shifts and multiplications instead involve signed 32-bit operands. Their overflow and negative-input behavior must not silently be replaced with unrestricted modular arithmetic.

Bit-pattern deductions below are conditional on the target realizing the relevant expressions as 32-bit operations. Byte order, alignment requirements, and access atomicity remain **documented_only**.

### Entry and opening calls

The first represented observable effect is a byte write at twice the second argument’s integer value. Its payload comes from implicit incoming state.

This write precedes every indirect call and any represented global read. No bounds or null check precedes it.

The first indirect call receives two equal arguments obtained from the first argument shifted left by 12. Its target depends on incoming link-register state. An extended indirect-call sequence follows, repeatedly forwarding 32-bit results shifted left by two. Calls lacking explicit represented arguments must not be interpreted as having no meaningful machine-level inputs.

Two later call groups receive scaled forms of the third argument and the implicit incoming integer. Their completion precedes the early halfword stores.

### Early halfword writes

The following direct-write order is established:

1. The fourth argument is written as a halfword at twice the third argument’s address representation.
2. The low halfword of that representation shifted left by 15 is written at the third argument itself.
3. Eight alternating pairs of writes follow, first to 128 times that address and then to 64 times that address.

Across those eight pairs:

- The 128-times destination receives the fourth argument four times, then zero four times.
- The first 64-times write receives the shift-by-15 payload.
- The remaining seven 64-times writes receive the low halfword of the address shifted left by seven.

Each write is independently observable. Replacing the sequence with final-state assignments would lose intermediate effects. Scaled destinations may alias.

### Distinct global locations

The following descriptive labels identify represented global locations, not application meanings or guarantees of disjoint storage:

| Location | Direct access pattern |
|---|---|
| **Scale-source global** | Three early reads supply clearing destinations. |
| **Repeated-clear global** | Five separated zero assignments; no explicit reads of this location. |
| **Sampled global** | Two zero assignments and three later reads with distinct uses. |
| **Selector global** | Three separate reads used in destination selection and subsequent calculations. |
| **Bounded-result global** | One late assignment from a logical right shift. |

Exact unresolved storage widths and overlap remain **documented_only**. Calls or aliased accesses may affect any of these locations.

#### Scale-source reads and clearing

After the early argument-derived writes, the scale-source global is read three times in this order:

- The first read supplies a retained value for four later halfword destinations.
- The second read supplies a destination scaled by 32.
- The third read supplies a destination scaled by 64.

The halfword write at the third sample times 64 occurs first, followed by the write at the second sample times 32. The retained first sample then supplies zero writes at scale factors 1,048,576 and 524,288, with that pair repeated.

There is no intervening explicit call between these reads, but the represented reads remain distinct. They must not be merged solely because they name the same storage.

#### Five assignments to the repeated-clear global

Zero is assigned to this location at five distinct milestones:

1. After the scale-source-derived clearing.
2. After the following initial call group.
3. After the next result-forwarding call group, before the paired-result computation region.
4. After the long computed-halfword region and its final scaled clearing.
5. After the literal-zero-address halfword sequence.

Calls and other accesses separate these assignments. Each establishes only the value written at that moment, not a persistent zero invariant.

#### Sampled-global and selector-global ordering

The sampled global first receives zero after clearing through returned and extra register-derived addresses, before the long byte/word mutation region.

Its first later read is retained across calls and eventually supplies a word-store payload equal to that sample shifted left by five. The earlier zero assignment does not justify replacing this sample with zero.

The selector global’s first read occurs within the intervening mutation region. Its value supplies a byte-write destination equal to the sampled selector plus 17. Later calculations use that retained selector, including a byte read at twice its value plus one; this is not another selector-global read.

Much later, the sampled global receives its second zero assignment. Calls follow, then a zero word store through a returned-address calculation, and only then the sampled global is read again. This second read is retained across further calls.

That retained sample supplies:

- A low-byte payload written at the selector global’s **second**, freshly read value plus 17.
- Shifted call arguments.
- A later byte payload obtained by logically shifting the same sample right by 22 and narrowing.

The latter write uses the selector global’s **third**, separately read value plus 17. Calls intervene between the second and third selector reads; equal selectors are not guaranteed.

The third selector value is retained to form a word-read address scaled by 64. The word read there supplies a word-store payload and a destination calculation. After that word store, a **third fresh read of the sampled global** supplies another destination base scaled by 33,554,432. That base is retained across calls before the corresponding word write at base plus 20.

Neither the retained payload sample nor an earlier selector sample substitutes for these fresh reads.

### Computed halfword and literal-zero regions

The middle region repeatedly derives address-like values from high result words shifted left by 16. Direct halfword destinations include:

- Twice a derived value.
- The derived value plus its masked low 24 bits logically shifted right by 14.
- The derived value multiplied by 256.
- That multiplied value plus a later call result.

Payloads include zero, narrowed shifts, and values retained from earlier phases. Calls interleave the write groups, so later accesses cannot move across calls on an assumption of dependency purity.

Under a 32-bit bit-pattern interpretation, a value shifted left by 16 has a zero low halfword. Further left shifts also have zero low halfwords. This explains several zero payloads without establishing their intended purpose.

A later region explicitly reduces the address-forming operands to zero and performs twelve consecutive zero halfword writes at literal address zero, without intervening calls. The representation does not treat zero as a sentinel or substitute a safe buffer.

Subsequent groups clear halfwords at call-returned addresses and extra register-derived addresses, including repeated stores at an address and twice that address. No address validation is represented.

### Byte-selected destinations and word-field mutations

A recurring access pattern reads an unsigned byte and writes a byte at that byte’s numeric value plus 17. Such destinations range from 17 through 272 inclusive.

This is absolute low-address selection, not an established object-relative field. The range does not apply to destinations selected directly from the selector global, whose storage width is unresolved.

Payloads include zero, low bytes of shifted call results, low bytes of word reads, and narrowed logical right shifts. Selector bytes are often reread after calls. A repeated source address does not authorize reusing its earlier contents.

Word destinations commonly combine scaled values with 20. Other accesses use offsets of 1, 4, 12, 17, or 28. These offsets do not establish a structure type, allocation size, stride, or ownership boundary.

Some direct byte writes occur at a derived base plus 17 and then at that base plus one. Elsewhere, a derived base plus 17 receives 8 and later 5, with calls between the writes. These intermediate writes remain observable.

### Fixed-address word reads at address 68

Four dependencies must remain distinct:

1. After a word is read through a retained pointer and shifted left by ten, byte 8 is written at that pointer’s address plus 17. A **32-bit read at address 68** then supplies an argument to the following call.
2. After intervening calls, byte 5 is written at the same pointer-relative destination. A **second 32-bit read at address 68** supplies an argument to a different call.
3. Much later, a **third 32-bit read at address 68** supplies a word-store payload at eight times a returned value plus 20.
4. After further calls, another word-store payload is read from **68 plus a derived offset**, not necessarily from address 68.

For the fourth dependency, the offset is obtained by masking the returned 32-bit value used in the third destination calculation to its low 30 bits and logically shifting right by 20. Its range is 0 through 1,023; the resulting read address is 68 through 1,091. Only offset zero makes it address 68.

The first three reads need not agree. Intervening calls may change memory. The fourth read is also independent and may be unaligned depending on the offset and target requirements.

### Late bounded assignment

A late unsigned 32-bit call result is logically shifted right by 18 and written to the bounded-result global. The assigned value is therefore within 0 through 16,383.

Calls consume this bounded value afterward. No persistent-global-value guarantee follows, and no status, count, or service meaning is established.

### Terminal entry and repetition

Terminal entry contains an observable write **before the first loop call**.

A final returned 32-bit value is shifted left by two. The resulting bit pattern is both the current call argument and the captured payload source. The body then reads an unsigned selector byte at address one and writes the captured value’s low byte at that selector plus 17.

The first loop call consumes:

- The current shifted result.
- The previously read selector shifted left by 18.

There is no selector reread between the entry write and this call.

The loop’s first call group contains five calls. Only after that group does the body reread the selector byte at address one. It then writes the low byte of the captured payload source logically shifted right by 22 at the newly selected address plus 17.

Another five-call group follows. Its final result, shifted left by two, becomes the next iteration’s current call argument. The retained payload source is then assigned zero.

Consequently:

- The pre-loop write uses the captured value’s low byte.
- The first in-loop write uses its narrowed logical right shift by 22.
- Every subsequent in-loop write uses zero.
- Each loop-entry call consumes the selector retained from the preceding selector read, not a fresh read at loop entry.
- Each iteration rereads address one after its first call group.

There is no termination condition. Continued completion of calls and accesses produces indefinite repetition.

## Side effects

The direct side-effect surface includes byte, halfword, and word accesses; fixed-address word reads; distinct global samples; repeated global assignments; literal address-zero writes; and an unbounded stream of terminal calls and byte writes.

No transaction or rollback is represented. Aliasing can make intermediate writes affect later reads or global storage.

No direct allocation, release, ownership transfer, or cleanup operation is established. This does not imply that callees preserve ownership or leave memory allocated. Dependency-side effects may include mutation, I/O, allocation, release, faults, or non-return.

Thread safety, reentrancy, synchronization, interrupt interactions, and device-memory semantics are **documented_only**.

## Dependencies

The only supplied opaque function identity is **F-e24e27a9e5ed**. The numerous indirect targets have no supplied opaque dependency IDs. Their identities remain unresolved; this contract neither exposes source target names nor invents identities.

Established dependency interactions include shifted explicit arguments, prior results, independently extracted result words, retained global samples, fixed-address word-read values, and additional register-derived outputs.

Similar call shapes do not establish identical targets. Actual signatures, global-preservation rules, ownership effects, error conventions, and return behavior are **documented_only**. No dependency is assumed pure or memory-preserving.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes preceding operations complete and the target supports the stated arithmetic and accesses.

1. **Entry ordering.** With second argument 256 and incoming byte 90, the initial effect is a byte write of 90 at address 512, before any call. With first argument one, the first call receives 4,096 twice.

2. **Early truncation and repetition.** For an even third-argument address, its shift-by-15 low halfword is zero; for an odd address, it is 32,768. The 128-times destination still receives four fourth-argument writes followed by four zero writes.

3. **Aliasing is not repaired.** A zero third-argument address causes the early scaled destinations to coincide at zero. No rejection or substitute destination is represented.

4. **Byte selection.** A selector-byte value of 255 selects address 272. A word payload of 305,419,896 narrows to byte 120, but must originate from a word read.

5. **Post-zero sampling.** If calls after the sampled global’s second zero assignment change it to 4,194,308 before its second read, the retained sample supplies low byte 4 and later shifted byte 1. Further changes to that global do not alter those retained payloads.

6. **Independent selector reads.** If the second and third selector-global reads produce 7 and 9, the corresponding retained-sample writes target addresses 24 and 26. Reusing 7 for both is not equivalent.

7. **Fresh scaled destination.** If the sampled global’s third read yields one, its retained scaled base is 33,554,432 and the later word destination is 33,554,452.

8. **Fixed versus computed reads.** If the two early reads at address 68 yield 100 and 200, the respective calls consume different values. A later derived offset of three requires a word read at address 71, not address 68.

9. **Bounded assignment.** Unsigned result 4,294,967,295 produces 16,383 after logical right shift by 18.

10. **Terminal transition.** For captured shifted value 4,194,308 and entry selector 7, the pre-loop write stores byte 4 at address 24. The first loop call receives 4,194,308 and 1,835,008. If the subsequent selector read yields 9, the first in-loop write stores byte 1 at address 26. Later in-loop payloads are zero.

11. **No completion.** If terminal calls return and accesses complete indefinitely, the accepted outcome is continued repetition, not return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and whether terminal repetition is intentional.
- Completeness of the calling convention and required implicit register state.
- Target semantics for signed shifts, overflow, pointer conversion, and low-address accesses.
- Exact unresolved global widths, overlap, and externally visible memory behavior.
- Byte order, alignment, atomicity, and synchronization.
- Indirect dependency identities, signatures, preservation, ownership, and failures.
- Behavior of removed unreachable regions and the completeness of the representation.
- A complete executable dependency trace and portable allocation layout.

These gaps prevent claiming a safe standalone replacement or deterministic behavior from the four explicit inputs alone.

## Evidence

This contract rests on static inspection of the supplied representation, independently of the prior draft and reviewer assertions.

Established evidence includes explicit access widths, repeated stores, three scale-source reads, five repeated-clear assignments, two sampled-global zero assignments with three distinct later reads, three selector-global reads, separate fixed-address word reads, computed-offset word access, and the terminal entry/write/read ordering.

The supplied warnings report removed unreachable regions and overlapping global symbols. They constrain structural interpretation; they do not justify suppressing suspicious accesses or assuming disjoint storage.

No external dependency definitions, implementation access, or execution traces were available. No runtime tests have been performed.
