<!-- Trusted provenance: F-fc61c75a8ef8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fc61c75a8ef8

## Purpose

F-fc61c75a8ef8 performs an ordered finite prefix of indirect calls, memory reads, and memory writes, then enters an unconditional repeating phase.

**Established static evidence:** Direct accesses include byte, 16-bit, and 32-bit operations. Addresses depend on explicit arguments, incoming machine state, shared storage, and dependency results. Repeated reads and writes remain distinct observable operations. No normal return or explicit error result is displayed.

**Inferred intent:** Clearing sequences and small field updates suggest initialization followed by persistent servicing. No device, protocol, application, or subsystem identity is established.

This contract retains unusual numeric address calculations and low-address accesses. It does not reinterpret them as conventional buffer operations or silently replace them with safe alternatives.

## Interface

### Explicit inputs

| Position | Displayed form | Established use |
|---|---|---|
| First | 32-bit value | No explicit use in the displayed body. |
| Second | 32-bit value | No explicit use in the displayed body. |
| Third | Pointer to 16-bit storage | Its numeric address supplies call arguments, destinations, and narrowed payloads. |
| Fourth | 16-bit value | Supplies repeated early 16-bit writes. |

The first two arguments are not proven irrelevant to unresolved calling conventions. The third argument is not established as an ordinary array: destinations include multiples of its numeric address, rather than a bounded sequence of adjacent elements. No length, capacity, or terminator is supplied.

### Additional execution context

Execution also depends on:

- Incoming control-flow state used to form the first indirect target.
- An unexplained incoming byte and a wider incoming arithmetic value.
- Shared address-generation storage.
- Shared state sampled at multiple points.
- Primary and apparent secondary dependency results.
- Readable storage at numeric address 0x44 and byte storage at numeric address 1.

For clarity, this document distinguishes five shared-storage roles:

| Role label | Established role |
|---|---|
| Address-generation location | Read three times before an early six-store clearing sequence. |
| Clear-only location | Repeatedly assigned zero; no direct read is displayed. |
| Sampled-state location | Assigned zero, sampled separately at several later points, and assigned zero again. |
| Destination-bearing location | Loaded during later byte updates; its sampled value determines destinations or further address calculations. |
| Final-result location | Receives an unsigned dependency result shifted right by 18. |

These labels do not establish application meanings, distinct physical storage, or absence of aliasing. The address-generation and sampled-state operations use 32-bit values. The underlying declared widths of the clear-only and destination-bearing locations are not established by the supplied material.

### Outputs, ownership, and preconditions

The displayed interface has no return value. If calls and accesses continue completing, execution eventually remains in the terminal loop.

Execution requires valid indirect targets and permissible access to every reached address. There is no local bounds check, null check, or validation establishing those conditions.

No allocation, release, reference-count change, ownership transfer, or pointer-lifetime guarantee is established. Passing an address to a dependency does not establish whether that dependency borrows, retains, modifies, owns, or releases the referenced storage.

## Behavior

### Numeric and ordering rules

The representation predominantly uses 32-bit values and address calculations. Some dependency results appear as 64-bit quantities whose lower and upper 32-bit portions are consumed separately.

The following distinctions are established:

- Byte writes retain the low 8 bits; 16-bit writes retain the low 16 bits.
- Byte selectors are unsigned values from 0 through 255.
- Explicit unsigned right shifts introduce zeros.
- Mask 0x00FFFFFF retains 24 bits; mask 0x3FFFFFFF retains 30 bits.
- Taking the upper 32 bits of a 64-bit result is not equivalent to shifting a 32-bit result.

Exact signed-overflow, pointer-conversion, and address-wrap behavior is **documented_only**. Arithmetic descriptions are conditional on the actual execution model supporting the displayed operations. Endianness and alignment requirements are not established.

Displayed sequential accesses must not be merged merely because they use the same location. A retained sample remains the operand of its later uses; a subsequent shared read obtains a new sample. Dependencies and aliasing may change storage between accesses.

Where a single displayed expression contains both a selector read and a payload read, their mutual evaluation order is not independently established. Both precede the resulting store.

### Initial calls and argument-derived writes

A long indirect-call prefix includes calls without displayed arguments and calls consuming earlier results shifted left by two. Calls with unused displayed results remain execution boundaries with unknown effects.

Before the early 16-bit writes, an incoming unexplained byte is written at eight times a dependency result. A following call receives that result shifted left by 14 in two argument positions.

After further calls, the argument-derived write sequence is:

- A 16-bit write of the fourth argument at twice the third argument’s numeric address.
- A 16-bit write at the original address, carrying the low 16 bits of that address shifted left by 15.
- Eight ordered pairs of 16-bit writes, each targeting 128 times the address first and 64 times the address second.

For the first four pairs, the 128-times destination receives the fourth argument. For the last four, it receives zero. The first 64-times write uses the shift-by-15 payload. The remaining seven use the low 16 bits of the address shifted left by seven.

These are eighteen writes, not merely a final-memory condition. Aliasing does not authorize omitting repeated writes.

### Three-sample shared clearing

The address-generation location is read **three separate times**, all before the six 16-bit zero writes:

1. The first sample is retained for the final four destinations.
2. The second sample determines the 32-times destination.
3. The third sample determines the first, 64-times destination.

The write order is:

| Write | Numeric destination |
|---|---|
| First | 64 times the third sample |
| Second | 32 times the second sample |
| Third | 1,048,576 times the first sample |
| Fourth | 524,288 times the first sample |
| Fifth | 1,048,576 times the first sample |
| Sixth | 524,288 times the first sample |

No dependency call is displayed between these reads, but equality still requires a stability assumption about the storage. The six writes do not trigger new reads of that location.

The clear-only location is then assigned zero. Further zero assignments to it occur between later call and store groups.

### Dependency-derived 16-bit updates

The middle prefix repeatedly derives bases by shifting dependency-produced 32-bit components left by 16. Store groups use numeric destinations including:

- Twice a derived base.
- The base itself.
- The base plus its masked low 24 bits shifted right by 14.
- 256 times the base.
- A dependency-produced offset plus 256 times the base.

Some groups write twice to the same destination, sometimes with different payloads. Some retain a narrowed payload from a previous group. Other groups obtain an offset through intervening calls before writing the offset destination and then the 256-times destination.

Payloads include zero and narrowed shifted values. One 16-bit payload retains 30 bits, shifts right by 20, shifts left by 15, then narrows. Under unsigned arithmetic, only one bit can survive that final narrowing: the result is zero or 0x8000.

Additional pairs target a base and twice that base using primary or apparent secondary dependency results. These relationships do not establish a contiguous structure, allocation size, or ownership boundary.

### Explicit zero-address writes

A later segment sets its relevant address-generating operands to zero and performs twelve displayed 16-bit zero writes at numeric address zero. No intervening displayed assignment makes those operands nonzero.

These writes have no null-check branch. A non-null third argument therefore does not establish safe execution. An environment rejecting zero-address writes may interrupt execution here after earlier effects.

Whether these accesses are intentional, artifacts of an incomplete recovered execution model, or something else is **documented_only**.

### Selector-directed bytes and record-like fields

A substantial later phase alternates dependency calls, selector reads, byte writes, and record-like accesses.

A selector-directed write reads an unsigned byte and writes at the selector’s numeric value plus 0x11. Its destination is therefore between 0x11 and 0x110 inclusive—not the selector’s storage address plus 0x11.

Selector-read addresses vary. They include numeric address 1, scaled dependency results plus one, scaled retained selector values plus one, and scaled record-derived values plus one.

Payloads include zero, narrowed dependency results, low bytes of 32-bit loads, and shifted or masked retained values. Selectors are frequently reread after calls. Retaining an old selector instead of performing the later read changes the contract.

Observed record-like relationships include:

| Relationship | Access |
|---|---|
| Computed base plus 0x14 | 32-bit reads and writes |
| Computed base plus 0x11 | Byte writes |
| Computed base plus one | Byte reads or writes |
| Record-like base | 32-bit read |
| Record-like base plus four | 32-bit read |
| Record-like base plus twelve | Address passed to dependencies |
| Computed base plus 0x1C | Byte write |

Different scaling factors produce these bases. The offsets do not establish one common record layout.

Two groups write identical narrowed payloads at offsets 0x11 and one, with the offset-0x11 write first. Other groups load a record-derived destination source and payload, write the payload’s low byte through a selector, then reread the selector after calls and write a shifted portion of the **retained payload**. The payload is not necessarily reloaded with the selector.

### Shared-state sampling chronology

The sampled-state location is initially assigned zero after a dependency-derived 16-bit clearing group. Much later, it is sampled before a call sequence; that retained sample, shifted left by five, supplies a subsequent computed 32-bit write. Calls between the read and write do not turn that use into a fresh shared read.

During the extended zero-byte updates, the destination-bearing location is loaded. That sample selects a zero-byte destination at the sampled value plus 0x11. Subsequent calls also consume the retained sample. A following zero-byte update instead reads a selector at twice that retained value plus one; this is a byte-memory read, not another read of the destination-bearing location.

Later, after record-derived low-byte and shifted-byte updates:

1. The sampled-state location is assigned zero again.
2. Dependencies execute.
3. A computed 32-bit destination receives zero.
4. The sampled-state location is read, producing a new retained payload.
5. Further dependencies execute.
6. The destination-bearing location is read again, and its new value plus 0x11 receives the retained payload’s low byte.
7. Dependencies consume values derived from that retained payload, including its left shift by two and unsigned right shift by six.
8. After further calls, the destination-bearing location is reloaded. This new destination plus 0x11 receives the low byte of the same retained payload shifted right by 22.

The payload is not resampled between those last two byte writes. The destination-bearing location **is** resampled.

After another call sequence, a 32-bit value is loaded from 64 times the most recently retained destination-bearing sample. That loaded value supplies a write at four times itself plus 0x14.

The sampled-state location is then read yet again. This fresh sample, multiplied by 33,554,432, determines a destination base retained across subsequent calls; the previously loaded 32-bit value is written at that base plus 0x14.

Thus, neither the latest explicit clearing nor an earlier retained sample substitutes for these later shared reads.

### Independent 0x44 reads

Four relevant 32-bit read events must remain distinct:

- After reading a retained record-like base and computing a shift-by-ten argument, the function writes byte value 8 at that base plus 0x11. It then reads numeric address 0x44 for an indirect call’s argument.
- Intervening dependencies execute. The same byte field receives 5. Numeric address 0x44 is read again for a separate call, alongside a newly dependency-derived argument shifted left by two.
- Much later, a fresh 32-bit dependency result determines a destination at eight times that result plus 0x14. A new read of numeric address 0x44 supplies the 32-bit payload written there.
- The same dependency result is masked with 0x3FFFFFFF and shifted right by 20, producing an offset from 0 through 1023. After further calls, a separate 32-bit read at that offset plus 0x44 supplies a write at four times another dependency result plus 0x14.

The final read is not necessarily from fixed address 0x44. Even when its offset is zero, it remains a later independent read. None of these accesses promises a stable value across calls or writes.

### Final finite updates and terminal repetition

Near the end of the finite prefix, an unsigned 32-bit dependency result is shifted right by 18 and stored in the final-result location. Its range is 0 through 16,383. Calls subsequently consume that transformed result or derivatives.

Further selector updates and computed 32-bit stores precede the terminal loop.

Immediately before the loop, the function reads a byte at numeric address 1 and writes the low byte of a dependency result shifted left by two at the selected destination plus 0x11. The shifted result is also retained separately as the initial loop payload source.

Each iteration:

- Calls dependencies using the current shifted result and the previously sampled selector shifted left by 18.
- Rereads the byte at numeric address 1.
- Writes at the newly selected destination plus 0x11.
- Executes further dependencies and forms the next current result by shifting a returned value left by two.

The first in-loop byte write uses bits 22 through 29 of the shifted result retained before the loop. The separate payload source is explicitly set to zero at the iteration’s end; later iterations therefore write zero for this particular operation.

The current dependency-derived call argument remains independently updated. The loop is not equivalent to calling dependencies repeatedly with zero. No bound, break, termination flag, or normal return is displayed.

## Side effects

Direct effects include writes to argument-derived, shared-derived, dependency-derived, selector-derived, and fixed low addresses. Intermediate writes count even when later overwritten.

Dependencies have unknown additional effects. No preservation guarantee applies to shared storage or memory reachable through passed addresses.

There is no established guarantee of atomicity, rollback, thread safety, reentrancy, idempotence, exclusive access, or confinement to a caller-owned buffer. An interrupted access or dependency can leave partially modified state. No explicit recovery path is displayed.

## Dependencies

**F-unknown-001** collectively denotes unresolved indirect-call boundaries. It is an opaque documentation placeholder, not evidence that the calls share a target.

Displayed calls have zero through four explicit arguments. Results are consumed as 32-bit values, apparent 64-bit values, addresses, or incomplete secondary machine-state outputs.

Targets depend on incoming control-flow state or internal control-position-derived values plus offsets. Complete dependency identities and calling conventions are unavailable.

F-unknown-001 is not assumed to preserve globals, retain or release memory, return normally, or leave selectors unchanged.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Three independent clearing samples

If the address-generation reads return 1, 2, and 3 in that order, the six zero-write destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

Using one sample for every destination is unacceptable unless stability is separately established.

### Repeated early writes

With fourth argument 0xA55A, the first four writes at the 128-times destination carry 0xA55A and the final four carry zero. Each is followed by its paired 64-times write. Matching final contents alone is insufficient.

### Retained payload, reloaded destination

Suppose the later sampled-state read returns 0x00C000AB. If the destination-bearing reads for its two byte writes return 0x20 and 0x30, the writes request 0xAB at 0x31 and 0x03 at 0x41.

Changing shared state during intervening calls does not change that retained payload. Changing the destination-bearing location can change the second destination.

### Fixed and computed 0x44 inputs

If the first two fixed-address reads return different words, their respective calls consume different words. The intervening byte writes remain 8 then 5.

If the later masked-and-shifted offset is 3, the final computed read is a 32-bit read at 0x47, subject to the environment permitting that alignment.

### Selector reread

A selector value 0xFE selects destination 0x10F. If a later reread returns 0x02, it selects 0x13. Reusing the earlier selector is not equivalent.

### Interrupted low-address access

If the first explicit zero-address 16-bit write is rejected, execution may stop after earlier effects. No rollback or error return is required by the visible contract.

### Loop payload transition

If the pre-loop shifted result is 0x00C00000, the first in-loop byte write requests 0x03. Later iterations request zero for that store, while dependency-derived call arguments may continue changing.

## Uncertainties

The following remain **documented_only**:

- Application purpose and shared-location meanings.
- Completeness of the displayed function boundary and public interface.
- Exact dependency identities, signatures, and secondary-result conventions.
- Signed-overflow, address-wrap, and pointer-conversion semantics.
- Endianness, alignment, and low-address access permissions.
- Physical aliasing, concurrent modification, and device-register behavior.
- Allocation ownership and lifetimes across calls.
- The complete per-boundary argument schedule of the extensive indirect-call prefix and every individual selector-address transition.
- Whether dependencies terminate or redirect execution before or during terminal repetition.

These limitations do not erase the explicitly documented read chronology, retained samples, access widths, or write order.

## Evidence

The supplied static representation is the sole evidence. Embedded comments, labels, prior prose, and reviewer feedback are not independent authority for behavior or intent.

Established observations include explicit access widths, three separate address-generation reads, repeated shared-state sampling, independent fixed and computed 0x44 reads, retained-payload flow, repeated writes, unsigned bit extraction, and unconditional terminal repetition.

No runtime tests, executable inspection, dependency inspection, or external validation have been performed. No successful execution, concrete device effect, or normal completion is claimed.
