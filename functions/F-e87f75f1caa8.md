<!-- Trusted provenance: F-e87f75f1caa8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e87f75f1caa8

## Purpose

F-e87f75f1caa8 performs an ordered sequence of indirect calls and memory accesses, followed by an unconditional loop containing further calls and byte writes. Its direct effects include 8-bit, 16-bit, and 32-bit stores; repeated clearing of shared storage; and address calculations using explicit inputs, incoming machine state, dependency results, and freshly read memory.

No higher-level purpose is established. Initialization, reset handling, and device programming are possible interpretations, not contractual outcomes. Labels associated with storage do not establish hardware semantics.

This contract distinguishes:

- **Established static evidence:** operations, widths, ordering, and data relationships visible in the supplied representation.
- **Inferred intent:** possible explanations without sufficient evidence to require them.
- **documented_only:** behavior unresolved by the supplied material.

Every described effect is conditional on execution reaching it, previous accesses completing, and intervening dependencies returning. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | Determines the first byte-store address and both arguments to the first indirect call. |
| Second | 32 bits | No explicit use appears in the represented body. |
| Third | 32-bit address associated with 16-bit storage | Used numerically in calls, scaled destinations, and truncated store values. |
| Fourth | 16 bits | Supplies the initial group of argument-derived halfword writes. |

For explanation, **A** denotes the numeric first input, **P** the numeric third input, and **H** the fourth input. These are contract notation, not implementation identifiers.

The third input is not established as an ordinary array pointer. Validity of one halfword at P does not establish validity of destinations such as 2P, 64P, or 128P.

The second input has no established direct effect. Its absence from displayed expressions does not settle the complete machine-state interface seen by dependencies.

### Additional inputs and state

Execution also depends on:

- An incoming byte used by the first store.
- An incoming 32-bit quantity shifted left by four for an early call.
- An incoming return-link value used to derive the first call target.
- Primary and additional result-register state from dependencies.
- Shared storage and memory at calculated addresses.

The four explicit inputs therefore do not fully determine execution.

### Output and preconditions

No explicit return value or normal return is represented. Completion of the finite prefix leads to an unconditional terminal loop.

Uninterrupted execution requires the environment to support every actual read, write, and indirect-call target, including low addresses and address zero. No bounds, null, alignment, permission, or dependency-result checks are represented.

Dependencies may fault, fail to return, or transfer control elsewhere. The body supplies no recovery contract for those outcomes.

## Behavior

### Widths, arithmetic, and layout

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Byte and halfword stores retain only the low eight or sixteen bits of their supplied values. Apparent paired dependency results expose low and high 32-bit portions; whether these constitute an actual 64-bit return convention is documented_only.

Unsigned right shifts introduce zeros. Address masks select numeric bit fields, not validated indices. Several calculations shift a value left by sixteen before further shifting and halfword narrowing; under 32-bit bit-vector interpretation, many resulting halfword values are zero.

Overflowing signed shifts, signed multiplication, and numeric pointer conversions are not established as portable arithmetic. Examples using wrapped addresses are conditional on 32-bit machine arithmetic.

Visible offsets include byte fields at +1, +17, and +28, word fields at +4 and +20, and word-oriented groups exposing offsets 0, +4, and a forwarded address at +12. These observations do not establish complete object types or allocation sizes.

### Entry and opening calls

The first represented memory effect writes the incoming byte at address 2A. It precedes every displayed dependency call.

The first indirect target is derived from the incoming return-link value plus 0xFFE. Both displayed arguments contain A shifted left by twelve.

The opening sequence then contains many distinct indirect calls. Repeated groups obtain a 32-bit result and forward that result shifted left by two. Other calls display no arguments. These are ordered call occurrences, not established delays or interchangeable operations.

Before the first halfword group, two calls receive doubled forms of P. The first also receives the additional incoming quantity shifted left by four. Intervening calls occur before the stores.

### Argument-derived halfword writes

The initial halfword writes occur in this order:

- H at 2P.
- The low sixteen bits of P shifted left by fifteen at P.

Eight alternating pairs follow. Each pair writes at 128P first and 64P second:

| Pair positions | Value at 128P | Value at 64P |
|---|---|---|
| First | H | Low sixteen bits of P shifted left by fifteen |
| Second through fourth | H | Low sixteen bits of P shifted left by seven |
| Fifth through eighth | Zero | Low sixteen bits of P shifted left by seven |

Repeated writes remain distinct effects. If destinations alias, their displayed order governs the writes; no non-aliasing condition is established.

### Six-store shared-state clearing

A shared 32-bit location supplies **three separately represented reads**, in the following order:

1. A read captures the base retained for the last four stores.
2. Another read calculates the destination at thirty-two times its observed value.
3. Another read calculates the destination at sixty-four times its observed value.

The six zero-valued halfword writes then occur in this order:

| Store | Destination |
|---|---|
| First | Sixty-four times the third read |
| Second | Thirty-two times the second read |
| Third | 1,048,576 times the first, captured read |
| Fourth | 524,288 times that captured read |
| Fifth | 1,048,576 times that captured read |
| Sixth | 524,288 times that captured read |

No dependency call is displayed between these three reads. Nevertheless, the representation contains three reads, not one common snapshot. Equality of their observed values requires an environmental assumption about the storage.

A separate shared reset-clearing location is assigned zero afterward and repeatedly elsewhere. Its exact declared access width and relationship to other overlapping shared symbols are documented_only.

### Dependency-driven halfword regions

Subsequent regions interleave calls with halfword writes. Some dependencies produce apparent paired results whose halves are forwarded separately. High halves also feed shifted address bases.

Recurring destinations include twice a derived base, the base itself, and the base plus its low twenty-four bits shifted right by fourteen. That displacement ranges from zero through 1,023.

Other groups write at 256 times a base and at a dependency-provided displacement added to that scaled base. Values include zero, narrowed shifted bases, and retained halfword values. Calls between groups may affect any memory they access; no preservation guarantee is supplied.

One later group explicitly establishes zero-valued retained address inputs. After intervening calls, the represented dataflow produces twelve consecutive zero-valued halfword stores at address zero. This is a memory-access requirement, not a represented validation failure or request to return.

Further halfword writes use both primary and additional dependency-result state as addresses. No bounds or validity checks accompany them.

### Shared-word lifecycle and distinct reads

For clarity, **the working shared word** denotes the shared storage assigned a zero-derived value after the additional-result halfword groups. This designation carries no application meaning.

Its lifecycle contains distinct events:

- **Initial assignment:** the body stores an expression derived from an explicitly zero retained quantity. Under the represented dataflow, the assigned word is zero.
- **First later capture:** after substantial intervening call and memory activity, the working shared word is read and retained. Further calls occur before that captured value, shifted left by five, is written to a dependency-derived word destination at +20. The initial zero assignment does not determine this captured value.
- **Later explicit clearing:** much later, the working shared word is assigned zero again.
- **Capture after clearing:** a call group follows, then a zero word store to a dependency-derived destination, then a read capturing the working shared word. Intervening calls may have changed it.
- **Still-later fresh read:** after additional calls, byte writes, and a word read described below, the working shared word is read again. This fresh value multiplied by 33,554,432 supplies a retained destination base. A subsequent call group precedes a word write at that retained base plus twenty.

The final destination calculation does not use the earlier capture. Conversely, byte values and call arguments explicitly derived from the capture continue to use that captured value, not an automatic refresh of shared storage.

### Reset-associated shared-value reads

A reset-associated shared value supplies three distinct reads in the later byte/word region. Its exact underlying declaration width and overlap with reset-clearing storage are documented_only; its displayed numeric uses are 32-bit.

Their order and uses are:

1. **Earlier byte destination:** a read supplies a numeric destination base, and zero is written at that base plus seventeen. The captured value also feeds subsequent calls and an address calculation for a later selector-byte read.
2. **Byte destination after the working-word recapture:** following the later clearing and recapture described above, a fresh reset-associated read supplies the destination for a byte write at +17. The byte is the low eight bits of the captured working shared word.
3. **Later retained address base:** after further calls, another fresh reset-associated read supplies a retained base. A byte containing the low eight bits of the captured working word shifted right by twenty-two is written at this base plus seventeen. After another call group, a 32-bit word is read at sixty-four times this retained base.

The last word read supplies both a value and further addressing: its value is stored at four times that value plus twenty. Only afterward is the fresh working-shared-word read used to calculate the 33,554,432-scaled destination described above.

These reset-associated reads are separated by unknown calls and explicit memory effects. Neither their values nor their relationship to earlier clearing stores may be collapsed into one snapshot.

### Byte selectors and retained fields

A recurring operation reads an unsigned byte from a calculated address, adds seventeen to that byte’s numeric value, and writes a byte at the resulting address. Such destinations range from 17 through 272 inclusive.

The stored byte may be zero, a narrowed shifted dependency result, the low byte of a word read elsewhere, or a narrowed upper-bit field of a retained word.

Selector addresses include scaled dependency results, additional result-register values, and addresses derived from earlier selector bytes. Some selector locations are read again after intervening calls. Each represented reread can observe a different byte; a previous selector must not substitute for it.

Word reads used for these byte writes remain 32-bit accesses even though only eight bits are subsequently stored.

Two regions each write a retained byte at +17 and then +1 of the same base. Another region writes the low byte of a scaled dependency result at base +28. These direct field accesses are distinct from selector-based destinations.

### Byte-field transition and reads at address 0x44

One retained base receives byte value eight at offset seventeen, followed later by five at that same offset. The intervening calls remain part of the observable sequence.

Three distinct 32-bit reads occur at fixed address 0x44:

| Read | Ordering and use |
|---|---|
| First | After the byte value eight is written; supplies an argument to the following dependency call, alongside a previously read and shifted word. |
| Second | After intervening calls and the byte value five write; supplies an argument to a separate dependency call. |
| Third | Much later; supplies the value written to a word destination at eight times a dependency result plus twenty. |

These reads are not one retained word. Neither the first nor second read establishes the value of the third.

After the third read, the associated dependency result is reduced by retaining its low thirty bits and shifting right by twenty. The extracted value ranges from zero through 1,023.

Following another call group, a **separate 32-bit read at the extracted value plus 0x44** supplies a word store at four times a later dependency result plus twenty. Its address ranges from 0x44 through 0x443; alignment is not validated.

Even when extraction yields zero, this later access is a new read at 0x44, not reuse of the third fixed-address read.

### Late extraction and terminal loop

A late unsigned dependency result is shifted right by eighteen and written to another shared word. The extracted value ranges from zero through 16,383 and is forwarded to calls. Its subsequent logical right shift by nineteen is necessarily zero.

A later dependency result undergoes the same extraction without a corresponding displayed store to that shared word. Retained selector values and retained scaled results continue to supply subsequent word writes across call groups.

Immediately before the terminal loop, a dependency result shifted left by two is retained. A fresh selector byte is read from address one, and the low byte of the shifted result is written at selector-plus-seventeen.

The terminal loop has no displayed exit. Each iteration:

- Performs ordered dependency calls using the current shifted result and the preceding selector.
- Reads the selector byte at address one again.
- Writes at the newly selected address plus seventeen.
- Performs further calls and refreshes the shifted dependency result for the next iteration.

The first loop write uses the low eight bits of the retained loop-entry value logically shifted right by twenty-two. That retained write-value source is then set to zero, so subsequent loop writes through this path contain zero. Their destinations can still vary because every iteration rereads the selector after calls.

## Side effects

Direct side effects include byte, halfword, and word writes; shared-storage assignments; selector and word reads; and calls whose own effects are unknown.

No atomic transaction, rollback, lock, or cleanup path is represented. A fault or non-returning dependency can leave an executed prefix of effects. Repeated equal writes cannot be discarded merely because they appear redundant for ordinary memory.

No direct allocation or deallocation operation is identified. No ownership transfer, release obligation, retention policy, or reference-count protocol is established. Dependencies receiving pointer-shaped values are not assumed to preserve, retain, or release them.

No returned status, explicit error branch, exception handler, or recovery result appears. Behavior on unsupported memory accesses or invalid indirect targets is documented_only.

## Dependencies

The unresolved indirect-call surface is designated **F-000000000001** for this contract. This opaque identifier denotes a collection of unresolved call occurrences, not one proven common implementation.

Its established interface shapes include:

- A target derived from incoming return-link state.
- Targets formed from represented fixed values and displacements.
- Calls with zero through four displayed arguments.
- Apparent 32-bit and paired 32-bit results.
- Additional result-register state used after calls.

For F-000000000001, target identity, complete calling convention, memory effects, shared-state mutations, ownership effects, and termination behavior are documented_only.

Calls with no displayed arguments are not assumed pure. Repeated call shapes do not establish identical targets. No dependency is assumed to preserve globals or pointed-to memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering.** With A equal to 3 and incoming byte 0xAB, the first represented effect is a byte write of 0xAB at address 6. The first indirect call follows.

2. **Early truncation.** With P equal to 0x0100 and H equal to 0xBEEF, the first halfword writes contain 0xBEEF at 0x0200 and zero at 0x0100.

3. **Alternating writes.** For the same inputs, 0x8000 receives four halfword writes of 0xBEEF, then four of zero. The eight interleaved writes at 0x4000 contain **zero first, then 0x8000 seven times**.

4. **Three-read clearing order.** If the three shared reads return 1, 2, and 3 respectively, the six zero halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. The first captured read controls the last four destinations.

5. **Captured versus fresh working word.** If the post-clear capture returns 7 and the later fresh destination-base read returns 2, the capture-based byte contains 7, while the fresh-read-based word destination is 0x04000014 under 32-bit arithmetic.

6. **Independent reset-associated reads.** If the three reset-associated reads yield 0x100, 0x200, and 0x300, their byte destinations are respectively 0x111, 0x211, and 0x311. The retained third value subsequently selects a word read at 0xC000.

7. **Independent fixed and extracted reads.** If successive fixed-address 0x44 reads yield 0x11, 0x22, and 0x33, the first two separately feed calls, and the third feeds the later word store. If the associated extraction yields 4, the subsequent word value comes from a fresh read at 0x48, not any of those three values.

8. **Selector interpretation.** A selector byte of 0xF0 selects byte destination 0x101. It is not treated as a full pointer fetched from a pointer table.

9. **Terminal transition.** A retained loop-entry value of 0x00C00000 produces first loop byte value 3, then zero on subsequent iterations. Each iteration uses its own selector read.

10. **Fault and extraction boundaries.** Address-zero halfword stores may fault before the terminal loop, with no represented recovery. Separately, unsigned 0xFFFFFFFF shifted right by eighteen yields 0x3FFF; shifting that extracted value right by nineteen yields zero.

## Uncertainties

The following remain documented_only:

- Accuracy of the represented function boundary, signature, and omitted-region reachability.
- Complete incoming state, result-register conventions, and apparent paired-result interpretation.
- Identity and semantics of indirect targets.
- Memory map, endianness, alignment rules, permissions, and asynchronous mutation behavior.
- Exact widths and alias relationships of overlapping shared symbols where declarations are absent.
- Whether low-address accesses address ordinary storage, devices, vectors, or invalid memory.
- Target semantics for overflowing signed arithmetic and numeric pointer transformations.
- Ownership protocols or higher-level success conditions.

These uncertainties do not justify merging distinct reads, removing repeated writes, or replacing the represented behavior with conventional initialization logic.

## Evidence

The sole evidence is the supplied static representation of F-e87f75f1caa8. It supports the access widths, represented ordering, distinct shared reads, arithmetic dependencies, three fixed-address word reads, later extracted-address word read, and unconditional terminal loop described here.

Notices concerning overlapping symbols and omitted unreachable regions limit conclusions about layout and completeness. They do not establish behavior for omitted material.

No dependency implementations, caller contract, ABI documentation, memory map, executable trace, or runtime results were supplied. No runtime tests have been performed.
