<!-- Trusted provenance: F-b10e43af5fce; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b10e43af5fce

## Purpose

F-b10e43af5fce performs an extended sequence of indirect calls and memory updates, then enters an unconditional repeating call-and-write phase. The supplied representation contains no normal return from that final phase.

Its externally observable behavior is dominated by:

- Calls whose targets depend on entry execution state or embedded target calculations.
- Two-byte writes to addresses calculated from the third explicit argument.
- Further two-byte, one-byte, and four-byte accesses driven by shared state and call-produced values.
- Repeated writes to the same locations, including locations whose calculated address is zero.
- An indefinitely repeated tail that continues invoking dependencies and writing one-byte values.

A reset, initialization, or device-programming purpose is **inferred intent**, not an established contract. Neither the names attached to shared storage nor the patterns of address arithmetic establish a hardware interface, an object model, or a successful initialization outcome.

This specification distinguishes behavior directly visible in the supplied static representation from behavior requiring missing execution-environment and dependency contracts. It does not certify that the representation faithfully reconstructs the original executable.

## Interface

### Explicit inputs

| Input | Represented width and form | Established use |
|---|---|---|
| First argument | 32-bit value | No explicit use is visible. |
| Second argument | 32-bit value | No explicit use is visible. |
| Third argument | Pointer-shaped value in an apparently 32-bit address model, associated with signed 16-bit storage | Used both as a write address and as an integer from which other addresses and stored values are calculated. |
| Fourth argument | 16-bit value | Written repeatedly during the initial memory-update phase. No signed interpretation is required for those writes. |

The third argument is not established to be an ordinary array pointer. Address multiplication is applied to its numeric value; this is different from advancing through adjacent elements.

The absence of explicit uses of the first two arguments does not establish that their incoming register contents are unobservable to unresolved indirect calls.

### Implicit inputs

The represented behavior also depends on:

- An entry link-like execution value used to calculate the first call target.
- An additional entry 32-bit execution value used in the first call’s arguments.
- An additional entry 16-bit execution value used in early stores.
- Shared storage read during the execution.
- Primary, paired, and secondary-register results of indirect calls.
- The memory mapping, access permissions, alignment rules, and side effects of every calculated address.

These are not optional implementation details. The four explicit arguments alone do not determine the execution trace.

### Output and termination

No explicit return value is represented.

If execution reaches the final repeating phase and every subsequent call and memory access completes, the function does not return. It continues making calls and performing writes indefinitely.

A dependency that does not return, or an access that faults, can prevent later behavior. The supplied representation contains no local recovery or error-reporting mechanism for either case.

### Preconditions

For any particular trace prefix to complete:

- Every invoked indirect target must be executable and compatible with the actual calling convention.
- Every read and write reached in that prefix must be permitted by the execution environment.
- Required alignment must be satisfied wherever the platform enforces it.
- Call-produced values used as addresses must identify accessible locations.
- If the apparent arithmetic wraps at the machine width, the resulting addresses—not the unbounded mathematical products—must be accessible.

A nonzero, writable third argument is insufficient to guarantee successful execution. Other calculated locations, including address zero, are subsequently used.

## Behavior

### Numeric and memory interpretation

The representation distinguishes 8-bit, 16-bit, 32-bit, and apparent 64-bit values. Memory effects must retain those widths:

- A one-byte write changes eight bits.
- A two-byte write retains the low 16 bits of its value.
- A four-byte write retains a 32-bit value.
- Some call results are represented as a pair of 32-bit halves. Both halves influence later calls or address calculations.

Byte order is not established. A two-byte store must not be expanded into a particular sequence of byte writes without an additional platform contract.

Many expressions shift or multiply signed-looking 32-bit values. The representation alone does not establish portable language semantics for negative left shifts or signed overflow. Where examples below require wrapping arithmetic, that requirement is stated explicitly. The safe contract is to preserve the target’s actual 32-bit address and arithmetic behavior rather than substitute arbitrary-precision arithmetic or impose new overflow rejection.

### Initial calls

Four indirect calls precede the first visible direct memory write.

The first receives:

- Twice the numeric third argument.
- The additional entry 32-bit execution value shifted left by four bit positions.

An argumentless call follows.

The next call receives twice the numeric third argument in both visible argument positions. Another argumentless call follows.

The first target depends on entry execution state. Later targets are calculated from embedded values. Successful completion of these calls is required before the initial stores occur.

### Initial argument-derived writes

Let **P** denote the numeric third argument, **V** the fourth argument, and **S** the additional entry 16-bit execution value. These are explanatory labels, not recovered object fields.

After the four initial calls, the visible two-byte writes occur in this order:

| Phase | Ordered writes |
|---|---|
| First pair | V to address 2P; low 16 bits of S shifted left by five to address P |
| Second pair | V to address 128P; low 16 bits of S shifted left by five to address 64P |
| Repeated value pairs | Three repetitions of V to address 128P, followed by low 16 bits of P shifted left by seven to address 64P |
| Repeated clearing pairs | Four repetitions of zero to address 128P, followed by low 16 bits of P shifted left by seven to address 64P |

This phase contains 18 represented two-byte writes. Repeated writes are part of the observable sequence; they are not merely a description of final memory contents.

No validation, null check, range check, or intervening direct read from P is visible in this store phase.

### Shared-value clearing and call-mediated preparation

The function next reads a shared 32-bit value and uses that read to derive several write addresses. The subsequent two-byte writes are ordered as follows:

1. Zero at 64 times the captured value.
2. Zero at 32 times the captured value.
3. Two successive pairs of zero writes, first at 1,048,576 times the captured value and then at 524,288 times that value.

A shared location is then explicitly cleared.

Several groups of indirect calls follow, with two further explicit clears of that same shared location between groups. The visible call arguments include zero-filled argument lists, a call result shifted left by eight, repeated use of an earlier result, and paired-result forwarding.

The clear is an observable event, not a guarantee that the shared location remains zero after intervening calls. Dependency effects are unknown.

### Call-derived two-byte access groups

A substantial middle phase derives address values from high 32-bit halves of apparent paired results, often by shifting those halves left by 16.

For a derived address **A**, recurring access forms include:

- A two-byte write at 2A.
- A two-byte write at A plus a displacement obtained by masking A to its low 24 bits and shifting right by 14.
- A two-byte write at A.
- A two-byte write at 256A.
- A two-byte write at 256A plus a call-produced offset.

These forms describe the represented layout relationships, not a contiguous buffer.

The early groups write zero, a value narrowed from a left shift, and values carried from preceding groups. One group writes low 16 bits of four times its derived address to twice that address before writing a value narrowed from a left shift by eight to the address itself.

Later groups introduce offset-producing calls before writes relative to 256A. One stored value is formed by retaining the low 30 bits of a 32-bit quantity, shifting right by 20, shifting left by 15, and narrowing to 16 bits. That narrowing retains only one contributing bit: the result is either zero or 0x8000. It must not be treated as an unrestricted multi-bit field.

Under wrapping 32-bit arithmetic, an address formed by shifting a 32-bit result left by 16 has zero low 16 bits. Consequently, values narrowed to 16 bits after further left shifts by eight or ten are zero, and multiplication of such an address by 256 may wrap. These consequences require the machine arithmetic interpretation; the representation’s signed-looking operations do not independently prove that interpretation.

After further derived writes, additional two-byte clears occur at addresses calculated from an upper-half extraction and large power-of-two multipliers. The shared location cleared earlier is cleared again.

### Explicit zero-address writes

A later preparation phase initializes several represented working quantities to zero. Indirect calls occur between those assignments and the following writes, but the visible expressions still resolve to zero.

The next uninterrupted direct-store block contains 12 two-byte writes of zero to numeric address zero.

This is not represented as a conditional error path. An implementation must not silently replace these writes with null checks or assume they are harmless. Their actual outcome depends on whether address zero is mapped, writable, special-purpose, or invalid.

The previously cleared shared location is then cleared again.

### Call-produced addresses and byte-routed updates

The function obtains a pointer-shaped primary result and clears two-byte locations at twice that value and at the value itself.

Four later call groups use secondary-register results as addresses. The first three groups each perform two zero-writing pairs at twice the returned address and at the address itself. The fourth performs one such pair.

A different shared location is explicitly assigned zero. Execution then proceeds through a long series of interleaved calls, byte reads, byte writes, word reads, and word writes.

Important layout relationships in this phase are:

| Access form | Established interpretation |
|---|---|
| Four-byte access at 4 times an index plus 0x14 | Indexed word access; no object ownership is established |
| Four-byte access at 16 times an index plus 0x14 | A different scaled word-access family |
| Byte read at a calculated base plus 1 | Unsigned routing value, numerically 0–255 |
| Byte write at that routing value plus 0x11 | Write to an address in the range 0x11–0x110 |
| Word reads at a base and base plus 4 | Adjacent 32-bit quantities used for later routing and payload construction |
| Pointer-like value at base plus 12 | An address passed to dependencies; extent and retention rules are unknown |

The routing byte is zero-extended and used directly as part of a destination address. It is not established to index a separate table.

A common update pattern writes the low byte of a word or shifted result, invokes several dependencies, rereads routing storage, and writes zero or another extracted byte. The reread is significant: calls and aliasing may change the selected destination.

The phase also includes:

- Four-byte stores of zero, indexes, scaled indexes, and shifted shared values.
- Writes to direct byte offsets 1 and 0x11 of derived bases.
- A byte at offset 0x11 being set to 8 and later to 5, with calls between those events.
- A byte write at offset 0x1c from a calculated base.
- Four-byte reads from fixed low storage at address 0x44 and from calculated locations relative to 0x44.
- A further explicit clear of the second shared location, followed later by reads of it.

The shared read after a clear is not necessarily zero: intervening dependencies have no established preservation contract.

Near the end of preparation, an unsigned call-produced quantity is shifted right by 18 and stored into a third shared location. The resulting value is within 0–16,383. A later call-produced quantity undergoes the same right shift and is forwarded to dependencies without an equivalent visible assignment to that shared location.

### Unconditional repeating phase

Before the final repetition, the function:

- Sets a represented selector quantity to zero.
- Reads an unsigned byte from address 1.
- Uses that byte plus 0x11 as the destination of a one-byte write.
- Stores the low byte of a call-produced 32-bit value shifted left by two.
- Captures that shifted value for the first repeated high-part write.

The repeating phase has no visible exit condition.

Each iteration includes ten indirect calls arranged around a byte-routed write. It:

- Passes the current 32-bit payload and the current routing byte shifted left by 18 to the first call.
- Rereads the routing byte from address 1 after the first five calls.
- Writes a byte to the freshly selected address plus 0x11.
- Supplies a call-produced value shifted left by two to the next call group.
- Obtains the next iteration’s payload from another call-produced value shifted left by two.

The first iteration’s repeated byte write uses the low eight bits of the initially captured shifted value after an unsigned right shift by 22. Only original bit positions 22–29 contribute to that byte.

The captured value is then explicitly reset to zero. All later iterations therefore directly write zero at the selected byte destination, although dependencies remain able to modify that storage independently.

The routing byte is reread each iteration. Destination stability and convergence are not guaranteed.

## Side effects

The function directly mutates memory and shared storage before entering its nonterminating tail.

It provides no represented transactional boundary, rollback, locking, or preservation of prior contents. An observer may see intermediate writes, including repeated writes to the same address.

Aliasing is unrestricted by the available evidence. Calculated targets may overlap:

- Earlier write targets.
- Shared storage.
- Routing bytes.
- Later read locations.
- Storage used by dependencies.

Such overlap can change subsequent behavior. Final-state-only equivalence is insufficient where writes are externally observable.

No recognizable allocation or release operation is established. Passing derived addresses to dependencies does not establish ownership transfer, borrowing duration, retained references, allocation extent, or release responsibility.

Concurrency safety and reentrancy are **documented_only**.

## Dependencies

No separately identified dependency is available in the supplied opaque dependency map. All external call targets remain unresolved; assigning additional function IDs would invent provenance.

The dependency boundary nevertheless requires these distinctions:

- Entry-state-derived targets versus targets calculated from embedded values.
- Calls with no visible arguments versus calls with one to four visible argument positions.
- Primary 32-bit results, apparent paired 32-bit results, and secondary-register results.
- Ignored results versus results subsequently used as addresses, offsets, payloads, or shared-state values.

No dependency is established to preserve globals, preserve pointed-to memory, return normally, avoid exceptions, or refrain from retaining or releasing memory. Apparent paired returns may reflect register reconstruction rather than a genuine 64-bit interface.

## Acceptance examples

These are conditional contract examples, not executed tests.

1. **Initial value trace.** If the initial calls return, arithmetic and addresses are valid, and the fourth argument is 0xBEEF, the first write stores that 16-bit value at twice the third argument. The later address-128P sequence contains four writes of 0xBEEF followed by four writes of zero, interleaved with the address-64P writes.

2. **Narrowing.** If the additional entry 16-bit value is 0x0801 and the target realizes the represented shift, its shifted initial payload narrows to 0x0020. A wider stored value is not equivalent.

3. **Repeated writes.** An instrumented memory surface that records eight writes at address 128P must not be treated as equivalent to one final zero write.

4. **Zero-address access.** If address zero is writable and all prior operations complete, the explicit zero-address block produces 12 two-byte zero writes there. If the first such access faults, later calls and writes are not guaranteed.

5. **Routing.** If a routing-byte read yields 0xFE, the corresponding byte destination is numeric address 0x10F. No additional table-base lookup is established.

6. **First tail iteration.** If the initial captured shifted value is 0xFFC00000, the first repeated routed write carries byte 0xFF. Later iterations directly write zero because the captured value has been cleared.

7. **Changed routing.** If address 1 changes between iterations, later routed writes may select different destinations. Caching its first value would change behavior.

8. **Termination.** If every tail dependency returns and every tail access completes, a normal return is not accepted. Infinite execution is the represented outcome.

## Uncertainties

The following remain **documented_only**:

- Original calling convention and completeness of the explicit parameter list.
- Meaning of implicit entry state and secondary-register outputs.
- Exact dependency identities, signatures, and side effects.
- Arithmetic overflow and negative-shift behavior of the underlying executable.
- Byte order, alignment requirements, and memory-map permissions.
- Widths and alias relationships of shared symbols whose storage may overlap.
- Whether unusual address calculations are faithful executable behavior or reconstruction artifacts.
- Hardware or application meaning of offsets, routing bytes, and fixed low-memory accesses.
- Exact dependency-by-dependency trace through the long middle phase; this contract does not assert an exhaustive replacement for that unresolved trace.

No successful initialization, safe input range, memory ownership guarantee, or general fault-free execution claim can be derived from the supplied material.

## Evidence

**Established static evidence:** the supplied representation contains the stated argument widths, direct access widths, ordered initial stores, repeated clears, call-result-dependent addressing, byte routing, explicit zero-address block, and unconditional final repetition.

**Inferred intent:** repeated clearing and scaled access patterns suggest low-level state preparation or device interaction. That interpretation is not used to invent guarantees.

**Unknown:** dependency behavior and executable fidelity are not independently established. Warnings embedded in the supplied material indicate reconstruction limitations but do not establish which visible operations are correct or incorrect.

No runtime tests, executable inspection, external source verification, or memory observations have been performed.
