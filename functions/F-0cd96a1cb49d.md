<!-- Trusted provenance: F-0cd96a1cb49d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0cd96a1cb49d

## Purpose

F-0cd96a1cb49d performs an ordered sequence of indirect calls and memory accesses, followed by an unconditional repeating call-and-write cycle. The supplied representation contains no normal return path.

Its established output is externally observable activity: indirect invocations, global updates, and writes through calculated addresses. It does not produce a declared return value. Most early writes are 16-bit; later phases also access 8-bit and 32-bit storage.

[INFERENCE] Repeated clearing and state publication suggest a low-level initialization or control operation. No particular device, protocol, subsystem, or successful initialization outcome is established.

This contract describes static evidence in the supplied representation. It does not certify instruction boundaries, calling conventions, or the completeness of represented control flow.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit consumption is visible. |
| Second argument | 32 bits | No explicit consumption is visible. |
| Third argument | 32-bit address, presented as a pointer to signed 16-bit storage | Used numerically in address scaling and early call arguments; also used directly as a write destination. |
| Fourth argument | 16 bits | Supplies the bit pattern for several early halfword writes. |

For discussion, **P** denotes the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern. These are contract notation, not additional inputs.

Expressions such as 2P, 64P, and 128P scale the absolute numeric address. They are not offsets relative to an array beginning at P. They are separate address expressions, but their results need not be distinct: they coincide when P is zero and can coincide under target-width wraparound.

### Implicit inputs

Execution also consumes:

- An entry return-link value that contributes to the first indirect-call target.
- An otherwise unspecified entry-register value, initially shifted left by four.
- An otherwise unspecified signed 16-bit entry value, initially shifted left by five.
- Three separate evaluations of an early global value.
- Other global and fixed-location contents.
- Ordinary indirect-call results, represented 64-bit results, and auxiliary register outputs.
- Contents of every reached memory-read destination.

The explicit arguments do not determine a complete trace.

### Outputs, completion, and preconditions

There is no declared result, explicit error code, or visible completion notification. If the terminal cycle is reached and all accesses and dependencies continue normally, execution does not terminate.

Successful continuation requires each reached call target to be executable under the applicable calling convention and each reached memory address to support the specified width, alignment, and permissions. Low numeric addresses, including zero and one, are used explicitly.

No validation of these requirements is visible. A non-null P does not make the remaining accesses valid. Unknown dependencies may fail or not return; their failure mechanisms are not specified.

## Behavior

### Arithmetic and access conventions

The representation distinguishes 32-bit integer/address quantities, 16-bit halfwords, 8-bit bytes, and 64-bit result containers.

A halfword write retains the low 16 bits of its producing expression. A byte write retains the low eight bits. Unsigned right shifts introduce zeros. A represented 64-bit result can supply independent low and high 32-bit halves; this is not evidence of memory endianness.

[INFERENCE] Address arithmetic is intended to follow a 32-bit target model. Exact behavior of overflowing signed multiplication and signed left shifts remains **documented_only**. Conclusions requiring wraparound below are conditional on 32-bit bit-vector arithmetic; other arithmetic examples use small values that avoid overflow.

All access ordering describes explicit events in the representation, not processor barriers, atomicity, or ordering inside dependencies.

### Entry calls and argument-derived writes

Four indirect invocations precede the first explicit memory write.

The first receives twice P and the unspecified entry-register value shifted left by four. The second has no represented explicit arguments. The third receives twice P in both represented argument positions. The fourth has no represented explicit arguments. The first target depends on the entry return-link value; subsequent targets are formed from represented constants and offsets.

After those invocations, the early halfword-write sequence is:

| Order | Destination | Stored pattern |
|---:|---|---|
| 1 | 2P | V |
| 2 | P | Low 16 bits of the signed entry halfword shifted left by five |
| 3 | 128P | V |
| 4 | 64P | The same shifted entry-halfword pattern |

Seven additional pairs follow. Each pair writes to 128P before 64P. The first three pairs store V at 128P; the remaining four store zero there. Every one of these seven writes to 64P stores the low 16 bits of P shifted left by seven.

Thus this phase contains eighteen explicit halfword writes. Equal addresses or equal stored values do not collapse events. If destinations alias, the interleaved order determines their successive contents.

No explicit read of the original halfword at P precedes its overwrite within this sequence. This does not constrain what the preceding dependencies may have read.

### Three-read global-derived clearing

The early clearing phase evaluates the same represented global location three times before its first clearing write.

Define **A**, **B**, and **C** as the values obtained by the first, second, and third evaluations, respectively. Their roles differ:

| Evaluation order | Captured value | Use |
|---:|---|---|
| First | A | Supplies the final four clearing destinations |
| Second | B | Supplies the destination scaled by 32 |
| Third | C | Supplies the first clearing destination, scaled by 64 |

After these three evaluations, six 16-bit zero writes occur in this order:

| Write order | Destination |
|---:|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

There is no represented dependency call between these three global evaluations. That absence does not establish that all three yield the same value. A common snapshot requires an additional stability assumption about the location and execution environment.

The final four destinations do share the first captured value. The second destination uses the separately captured second value, and the first destination uses the third evaluation. Clearing writes do not trigger additional evaluations of this global.

A separate global location is then assigned zero. Subsequent call preparation forwards zeros, shifted call results, and result halves. That separate location is explicitly cleared again at later boundaries. Its value between those assignments is not guaranteed: dependencies and aliased writes may modify it.

### Call-derived halfword activity

The next extended region alternates indirect invocations with halfword writes. Some results are represented as 64-bit containers whose low and high halves are forwarded separately. High result halves shifted left by 16 form several address bases.

Established destination forms include:

- Twice a result-derived base.
- The base itself.
- The base plus its masked low 24 bits shifted right by 14.
- The base multiplied by 256.
- A returned displacement added to that multiplied address.
- The masked low 24 bits of a base shifted right by eight.
- An unsigned high half scaled by large powers of two.

These are numeric address calculations, not evidence of bounded arrays or device-register layouts.

Under 32-bit bit-vector arithmetic, a base formed by shifting a 32-bit value left by 16 has zero low 16 bits. Halfword stores of that base, or of that base shifted further left by eight or ten, therefore contain zero. This does not imply that every computed halfword in the region is zero: one masked-and-shifted expression can retain a selected bit as the halfword’s top bit.

Calls remain observable even when their explicit arguments simplify to zero. Writes likewise remain ordered events when their values simplify to zero. Captured result-derived values and retained halfword patterns must not be replaced with assumptions about later call outputs.

The representation supports these address and data-flow properties, but a complete reproducible trace through this long call-dependent region remains **documented_only**.

### Explicit zero-address writes

A later phase sets working quantities to zero before deriving a group of halfword destinations. It performs twelve explicit 16-bit zero writes, all at numeric address zero:

- Two repetitions of a doubled-base/base pair: four writes.
- A pair using scale factors 256 and 128.
- A pair using scale factors 134,217,728 and 67,108,864.
- Two more pairs using scale factors 256 and 128: four writes.

These are twelve accesses, not one final clearing operation. All their destination expressions reduce to zero in the represented state.

A global zero assignment and further indirect invocations follow. If the environment rejects a reached zero-address access, ordinary continuation to those later operations is not established.

### Pointer-like and auxiliary-output clearing

A dependency sequence supplies a pointer-like ordinary result. The function writes a 16-bit zero at twice its numeric address, then at the address itself.

Four subsequent call groups supply auxiliary register outputs used as halfword-address bases. For each of the first three groups, two doubled-address/base-address pairs are written. The fourth group receives one such pair. Every write in these groups supplies zero.

No validity test precedes these accesses. Auxiliary outputs are not established as allocated objects, owned pointers, or stable addresses beyond their represented uses.

Another global location is then assigned a zero-valued expression. Later operations read and write this location after intervening calls; its earlier zero assignment is not a persistent-value guarantee.

### Byte-selected destinations and word state

The next large region combines indirect calls, word accesses, and byte writes.

A recurring pattern reads an unsigned byte from a calculated lookup address and uses that byte’s numeric value plus 17 as the destination of a byte write. It does not load a full-width pointer from the lookup location.

Consequently, the destination selected by this particular pattern lies between numeric addresses 17 and 272 inclusive. This bound does not apply to direct base-plus-17 writes or global-derived destinations whose bases are not byte loads.

Observed placements include:

| Placement | Access width or use |
|---|---|
| Calculated lookup base + 1 | Unsigned 8-bit read |
| Selected byte value + 17 | 8-bit write |
| Direct base + 17, then base + 1 | Ordered 8-bit writes |
| Scaled value + 20 | 32-bit reads or writes |
| Derived block + 0 and +4 | Two 32-bit reads |
| Derived block + 12 | Address forwarded to a dependency |
| Scaled value + 28 | 8-bit write |

These placements do not establish one shared structure definition.

Repeated byte-publication sequences store a truncated word-derived or call-derived value, invoke dependencies, and then perform another lookup before storing zero or a shifted fragment. A later lookup remains a new read: the intervening calls or memory writes may have changed the lookup byte.

Some expressions combine a word load for the stored value with a byte load for destination selection. Their internal relative read order is not established here. Both contribute to the associated store; no intervening dependency invocation is represented within that expression.

Word-state operations include zero stores, stores of previously captured values, and stores of scaled results at result-derived destinations. Later loads contribute to call arguments and further address calculations. There is no visible general bounds checking.

### Late state publication

Several later transitions are separately observable:

- A direct base-plus-17 byte is written with 8 and later with 5, with dependencies between the writes.
- Paired direct-byte updates write base-plus-17 before base-plus-1.
- A fixed-location word at numeric address 68 is evaluated more than once, with calls between relevant uses.
- A previously zeroed global is re-read after calls.
- One unsigned 32-bit result is shifted right by 18 and published to another global.
- A separate result is independently shifted right by 18 and forwarded into subsequent calls.
- Further word stores publish byte-derived values, zero-derived values, and scaled result-derived addresses.

An unsigned 32-bit result shifted right by 18 is at most 16,383. Shifting that reduced value right by another 19 yields zero. This bound concerns the captured reduced value, not any subsequent global read or unrestricted call result.

The global re-reads cannot be replaced by remembered zeros without additional assumptions about intervening dependencies and aliasing.

### Terminal repeating region

Immediately before the terminal cycle, the function reads an unsigned byte from numeric address 1. It writes the low byte of a call-derived result shifted left by two to that selected byte value plus 17.

The cycle then repeats without a visible exit:

1. Five indirect invocations occur. The first receives the current shifted result and the retained selected byte shifted left by 18.
2. Address 1 is read again as an unsigned byte.
3. A byte is written at the newly selected value plus 17.
4. Five further indirect invocations occur. The first receives the preceding call result shifted left by two.
5. The last call result, shifted left by two, supplies the next cycle’s current shifted result.

The first cycle’s stored byte is the low eight bits of the initially retained 32-bit quantity shifted right by 22. At the end of that cycle, the retained quantity supplying this fragment is explicitly set to zero. Every later cycle therefore explicitly writes zero.

Address 1 is nevertheless re-read on every cycle. A changing lookup byte changes the destination even after the stored value becomes permanently zero. The first invocation of each cycle uses the selected byte retained from the preceding lookup, before that cycle’s new lookup occurs.

## Side effects

The function mutates storage through argument-derived, global-derived, result-derived, auxiliary-output-derived, fixed, and low numeric addresses.

Aliasing is unrestricted by the supplied evidence:

- P, 2P, 64P, and 128P may coincide.
- Clearing destinations may overlap each other or globals.
- A byte store may alter a subsequent lookup.
- Dependencies may change globals, lookup contents, or other reached memory.
- Accesses of different widths may overlap.

The three early global evaluations are separate read events. Their values may be treated as equal only under an explicit stability assumption. Conversely, the final four early clearing destinations use the already captured first value, not four fresh reads.

No allocation, release, or ownership transfer is established. Address-like dependency outputs are used immediately, but their lifetime and ownership remain unknown. Dependencies are not assumed to preserve globals or to retain, own, or release memory.

No rollback or visible error recovery exists. A fault or non-returning dependency can prevent subsequent phases while leaving earlier side effects intact. Reentrancy, thread safety, synchronization, atomicity, and hardware ordering are not established.

## Dependencies

Only F-0cd96a1cb49d has a resolved function identity.

For discussion, **F-U001**, **F-U002**, **F-U003**, and **F-U004** identify the first four unresolved invocation occurrences. They do not assert four distinct target functions. All later indirect dependencies remain unresolved; target resemblance does not establish shared behavior.

The represented invocation forms consume zero to four explicit arguments. Their outputs include ordinary 32-bit values, represented 64-bit values split into halves, and auxiliary register values used as addresses or integers.

Dependency identities, actual signatures, side effects, exceptional behavior, termination, memory ownership, and register-preservation rules remain **documented_only**. No semantic labels such as allocation, reset, or transmission are assigned to them.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial ordering.** If F-U001 through F-U004 return and all early accesses succeed, the first explicit write stores V as a halfword at 2P. The write at P follows it.

2. **Coincident argument-derived destinations.** If P is zero and zero-address halfword writes are supported, all eighteen initial writes target address zero. They remain eighteen ordered events; their distinct address expressions do not imply distinct storage.

3. **Changing early global.** Suppose its first, second, and third evaluations yield 1, 2, and 3. The six zero-write destinations are, in order, 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288. All three evaluations precede the first of these writes.

4. **Stable early global.** If the global is additionally guaranteed stable at 2 across its three evaluations, the destinations are 128; 64; 2,097,152; 1,048,576; 2,097,152; and 1,048,576. Equality of the read values does not erase their separate occurrences.

5. **Truncation.** If a reached halfword-producing expression has low 16 bits 0x8120, the store contains 0x8120. No saturation or rejection is represented.

6. **Byte selection.** If a byte-selected destination lookup reads 0xA0, the associated store targets numeric address 0xB1. Adjacent bytes do not supply additional pointer bits.

7. **Mutation across calls.** If a dependency modifies a cleared global before its next explicit read, that read uses its then-current contents. Reusing the earlier zero is not justified.

8. **Changing terminal destination.** If consecutive terminal-cycle lookups read 3 and 9, their stores target addresses 20 and 26. From the second cycle onward, the explicit stored value is zero.

9. **Continuation and failure.** Returning terminal dependencies and successful accesses imply continued repetition, not normal return. If an earlier access faults, no restoration or execution of later writes is required.

## Uncertainties

The following remain **documented_only**:

- Accuracy and completeness of represented control flow.
- Exact arithmetic for overflowing signed operations.
- Endianness, alignment requirements, address mapping, and atomicity.
- Declared widths and overlap relationships of incompletely described globals.
- Stability or special read semantics of the early global.
- Calling conventions and auxiliary-output interpretation.
- Every unresolved dependency’s identity and behavior.
- Validity and meaning of low-address accesses.
- A complete reproducible trace through the long call-dependent middle region.
- Relative evaluation order of multiple reads within compound store expressions where not otherwise established.

No persistent final global value, successful initialization state, hardware purpose, or memory-ownership policy is established.

## Evidence

Static evidence is limited to the supplied representation: its four-input interface, explicit access widths, three early global evaluations and their value uses, ordered writes, indirect-result forwarding, later global accesses, and unconditional terminal cycle.

Annotations report excluded unreachable regions and overlapping global symbols. They limit confidence in completeness; they do not establish additional behavior.

Purpose-level interpretation is marked as inference. No runtime tests, execution traces, dependency implementations, or observed memory behavior have been provided or exercised.
