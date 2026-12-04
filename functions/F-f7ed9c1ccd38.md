<!-- Trusted provenance: F-f7ed9c1ccd38; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f7ed9c1ccd38

## Purpose

F-f7ed9c1ccd38 performs an extended sequence of unresolved dependency calls, calculated memory accesses, and shared-state updates, followed by an unconditional repeating tail.

The supplied static evidence does not establish an application-level purpose. Names suggesting initialization, reset handling, or privileged execution do not establish those semantics.

**No normal completion is represented.** If execution reaches the tail, every reached dependency returns normally, and every memory access completes, execution continues indefinitely.

This contract distinguishes:

- **Established static evidence:** represented access widths, arithmetic relationships, ordering, and control flow.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior that cannot be made executable from the supplied evidence.

All behavior below is conditional on execution following the supplied representation. It is not a claim that the representation completely recovers the underlying implementation.

## Interface

### Declared inputs

| Input | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use. |
| Second | Opaque 32-bit value | No explicit body use. |
| Third | Pointer to 16-bit storage | Its numeric address is retained, scaled, supplied to dependencies, and used to calculate write destinations. |
| Fourth | Opaque 16-bit value | Payload for five early halfword stores. |

The absence of explicit uses of the first two inputs does not prove their irrelevance to unresolved calls or an incompletely recovered calling convention.

The third input is not established as an array. There is no represented length, capacity, terminator, or bounds check. Multiplying its numeric address is not ordinary indexing through 16-bit elements. A writable allocation at the original address alone is insufficient to establish access safety.

### Additional inputs

Execution also depends on:

- Incoming control-link state selecting the first indirect target.
- An incoming 8-bit machine-state value used by seven early stores.
- Dependency-produced values represented as 32-bit or 64-bit results.
- Secondary machine-state outputs whose production and preservation rules are unresolved.
- Shared-storage values read at specific execution points.
- Contents of calculated memory locations.

Consequently, the four declared inputs do not determine the observable trace.

### Outputs, ownership, and preconditions

No return value, normal-return path, success indication, output-buffer format, or completion notification is established.

Observable outputs are dependency activity and memory mutations. No ownership transfer, retention rule, allocation guarantee, or release guarantee is established for the third input or any derived region.

Every reached call target must be executable, and every reached access must be permitted. No validation establishes accessibility, alignment, non-overlap, address-range safety, or the continued lifetime of dependency-visible storage.

## Behavior

### Widths and arithmetic

Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some call results are represented as 64-bit quantities and separated into low and high 32-bit portions. Whether those represent scalar returns or multiple machine-register outputs is documented_only.

For address relationships below, arithmetic is interpreted conditionally as 32-bit bit-vector arithmetic: scaling and left shifts retain the low 32 bits. This avoids treating signed-looking expressions as portable language arithmetic guarantees.

- Byte payloads retain their low 8 bits.
- Halfword payloads retain their low 16 bits.
- Unsigned right shifts are logical.
- Offsets are byte offsets.
- Endianness, alignment enforcement, and bus-level transaction behavior remain documented_only.

Repeated writes are observable events, not merely a final-state description. Equal payloads or aliased destinations do not authorize removing writes.

### Opening calls, stores, and masked branch

The opening phase contains a long ordered chain of unresolved calls. Many have no explicit arguments; others receive prior results multiplied by four. A lack of explicit arguments does not establish a lack of machine-state inputs.

Seven early byte stores use the same represented incoming byte:

- Six destinations are dependency-produced 32-bit values shifted left by three.
- One destination uses a dependency-produced value shifted left by 23.

Several stores are followed by calls with two equal arguments formed by shifting the corresponding result left by 14.

One of the six shift-by-three stores belongs to a conditional sequence. Its ordering is significant:

1. A dependency produces the branch-controlling 32-bit value.
2. A shared value, called the **branch snapshot source** here, is read and captured as a represented 32-bit value.
3. The incoming byte is stored at the branch-controlling value shifted left by three.
4. The low 30 bits of the branch-controlling value are tested for zero.

Thus, the shared read and byte store occur even when the extra branch sequence is skipped.

If the low 30 bits are zero, the extra sequence begins with a call receiving zero. After four further calls without explicit arguments, a dependency receives the previously captured shared value shifted left by two. **This is snapshot use, not a fresh shared read.** Changes to the shared location during those calls do not replace the captured argument.

The condition accepts values having only either or both of the top two bits set. Both routes continue into later operations.

### Third-input-derived halfword writes

Let \(P\) denote the retained numeric third-input address and \(H\) the fourth input. Immediately before this write group, dependencies receive scaled forms of the retained address, including twice and 64 times that address.

The group contains nine ordered pairs of halfword writes:

| Pair group | First write | Second write |
|---|---|---|
| First pair | \(H\) at \(2P\) | Low 16 bits of \(P \times 2^{15}\) at \(P\) |
| Second pair | \(H\) at \(128P\) | Low 16 bits of \(P \times 2^{15}\) at \(64P\) |
| Next three pairs | \(H\) at \(128P\) | Low 16 bits of \(128P\) at \(64P\) |
| Final four pairs | Zero at \(128P\) | Low 16 bits of \(128P\) at \(64P\) |

Within each pair, the first write precedes the second. No direct read or dependency call separates these writes.

The fourth input is therefore written once at \(2P\) and four times at \(128P\). Only the latter address expression subsequently receives four explicit zero writes in this group. Particular inputs can make destinations alias, but equality is not generally established.

### Shared-storage chronology

The following independent descriptive names identify storage by its represented role, not by inferred application semantics:

| Name | Role |
|---|---|
| Branch snapshot source | Captured before the masked branch’s byte store. |
| Scale source | Supplies addresses for the first shared-derived halfword clears. |
| Clear latch | Receives five explicit zero assignments. |
| Snapshot state | Initially assigned zero, later captured, cleared again, and reread. |
| Direct destination source | Supplies numeric address components without an intervening selector-byte load. |
| Argument word | Read separately for dependency arguments and a later word-store payload. |
| Published quotient | Receives a dependency result logically shifted right by 18. |

These names do not promise separate physical storage. Overlapping-storage annotations prevent assuming independence.

**Initial shared-derived clearing.** After the input-derived halfword group, the scale source is read three times in represented order. The first value is retained. The second independently forms an address multiplied by 32. The third independently forms an address multiplied by 64. Halfword zero stores then occur at:

- 64 times the third read;
- 32 times the second read;
- \(2^{20}\) times the first read;
- \(2^{19}\) times the first read;
- the preceding two first-read-derived destinations again, in the same alternating order.

These are three represented reads, not one reusable snapshot.

**Clear-latch updates.** Five explicit zero assignments occur, separated as follows:

- After the six shared-derived halfword clears.
- After an initial dependency-call group.
- After another call group propagating dependency results.
- After the extended middle halfword-write phase.
- After the later consecutive group of twelve zero halfword stores at numeric address zero.

No assignment establishes that the latch stays zero across subsequent calls.

**Initial snapshot-state assignment and first capture.** After further halfword clearing through primary and secondary dependency outputs, snapshot state is assigned zero. Much later, following byte-directed writes and a calculated word store, snapshot state is read into a retained 32-bit value. Calls intervene before that captured value, shifted left by five, is written as a 32-bit payload at a dependency-derived address scaled by four plus 20.

The payload uses this later capture—not the initial assignment and not a fresh read at the store.

**Direct-destination reads.** During the extended byte-directed phase, an earlier read of the direct destination source supplies a numeric value whose value plus 17 receives a zero byte. Subsequent calculations reuse that captured value across calls, including a selector-byte read at twice the captured value plus one. This path must not be confused with an initial unsigned-byte selector load.

After the two later calculated-region groups described below, snapshot state is explicitly assigned zero again. Several calls occur; a zero word is stored at a dependency-derived scaled address plus 20; **then snapshot state is read again**. That new capture remains the payload source across further calls.

Next, the direct destination source is read afresh to select a byte-store destination at its numeric value plus 17. The payload is the low byte of the newly captured snapshot-state value. Calls consume forms of that snapshot, including a left shift by two and a logical right shift by six.

After more calls, the direct destination source is read yet again and captured separately. Its numeric value plus 17 receives the low byte of the snapshot-state value shifted right by 22.

Following additional calls, the **last captured direct-destination value** is multiplied by 64 to address a 32-bit read. There is no fresh direct-destination-source read at this calculated word access. The word obtained is then written at four times its own numeric value plus 20.

**Fresh snapshot-state address capture.** After that word store, snapshot state is read afresh and multiplied by \(2^{25}\). Calls intervene before the retained calculated address plus 20 receives the previously loaded word. This is a new shared read for address generation, distinct from both earlier snapshot-state captures.

**Argument-word reads.** Earlier, a calculated byte location is assigned 8, followed by a dependency call that reads the argument word as an argument. After intervening calls, the same byte location is assigned 5, and another dependency call independently reads the argument word. These are separate read points; the second value is not specified to equal the first.

Later, after the fresh snapshot-state address capture and further byte mutations, the argument word is read again as a 32-bit payload for a store at eight times a dependency-produced unsigned value plus 20.

That unsigned value is separately reduced to its masked low-30-bit value shifted right by 20. After intervening calls, a **new calculated 32-bit read** occurs at this reduced value plus 68, and its result is written at a dependency-derived scaled address plus 20. This calculated read is not reuse of the argument-word payload. It can coincide with other storage only if the actual address calculation aliases it.

**Published quotient.** Near the tail, a fresh unsigned dependency result is shifted right by 18 and assigned to the published quotient before a call receives three copies of that quotient. Its represented numeric range is 0 through 16,383. A later dependency result undergoes the same shift for subsequent calls but is not represented as another assignment to this shared location.

### Middle halfword and byte-directed mutations

Between shared-state milestones, dependencies produce values used for halfword addressing, often after a left shift by 16. Destinations include twice such a value, the value itself, the value plus an offset extracted from its low 24 bits, 256 times the value, and that scaled address plus a dependency-produced displacement.

Payloads include zero, truncated shifted values, and retained earlier payloads. Under the stated bit-vector interpretation, a value shifted left by 16 has zero low halfword; further left shifts do not recover those discarded bits. This establishes zero payloads for several stores without establishing zero destinations.

One consecutive group performs twelve halfword zero stores to numeric address zero. These are not specified as harmless no-ops.

The extended byte-directed phase repeatedly reads an unsigned selector byte and writes at that byte’s numeric value plus 17. Such destinations range from 17 through 272. Several sequences read a word at a calculated base plus four and use its low byte as the payload. Calls separate writes from later selector rereads.

The direct-destination-source accesses identified above are exceptions to the selector-byte pattern: their values are not established as eight-bit selectors.

### Word fields and calculated regions

Numerous word stores use calculated addresses plus 20, with differing scales. The offset does not establish one common object type, allocation extent, or field meaning.

Other sequences write equal byte payloads at a calculated base plus 17 and then at that base plus one. These are separate ordered writes, not an atomic update.

Two later groups access calculated regions through word reads at offsets zero and four and pass addresses 12 bytes beyond those regions to dependencies:

- In the first, the offset-zero word determines a selector-read address; the low byte of the offset-four word becomes a selector-directed payload.
- In the second, both region words are captured before subsequent calls. The offset-four capture supplies an initial low-byte payload and, after calls and a fresh selector read, another payload from its logical right shift by 22.

The evidence establishes these offsets and retained values, not a descriptor, node, command, or ownership model.

### Repeating tail

Before the loop, a retained index is set to zero. Consequently, the selector read uses numeric address one. A dependency-derived unsigned value, formed by shifting a result left by two, supplies the initial selector-directed byte payload.

Each iteration has two groups of five unresolved calls, separated by the selector read and write:

- The first group begins with arguments comprising the current retained argument value and the previous selector shifted left by 18.
- After this group, address one is read again as an unsigned byte.
- The newly selected address plus 17 receives the low byte of the retained payload source shifted right by 22.
- The second call group begins using a newly produced result shifted left by two.
- Its final result refreshes the argument value for the next iteration, while the retained payload source becomes zero.

The first iteration’s payload can depend on the pre-loop source. Every later iteration writes zero at its freshly selected destination.

The selector is reread every iteration; neither calls nor shared memory are assumed stable. The represented loop has no exit condition.

## Side effects

The operation directly mutates byte, halfword, word, and shared storage. Calculated accesses can reach low numeric addresses, including zero and one.

Aliasing can change subsequent payloads, selectors, address components, or dependency-visible state. Captured values remain distinct from later shared reads in the represented dataflow; this does not imply that unknown dependencies preserve arbitrary globals or memory.

No identifiable direct allocation or release establishes a memory-management policy. Dependencies may allocate, retain, release, or invalidate storage; their behavior is documented_only.

There is no represented bounds-error result, rollback, recovery path, or error notification. A nonreturning call, prohibited access, trap, or nonlocal transfer can prevent later effects. Earlier writes are not shown being undone.

Atomicity, reentrancy, thread safety, and interrupt safety are not established.

## Dependencies

No dependency body or resolved dependency ID is supplied. For this contract, **F-unknown-01** denotes unresolved dependency activity only; it is an opaque reference category, not an assertion that different call sites invoke one function.

F-unknown-01 includes call sites with:

- No explicit arguments or one through four explicit arguments.
- Represented 32-bit and 64-bit results.
- Secondary machine-state outputs consumed later.
- Targets calculated from incoming control-link state or represented address markers.

Individual target identities and complete calling conventions remain documented_only. Similar target constructions do not establish identical callees. No purity, termination, global-preservation, ownership, retention, or failure guarantee is assumed.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

1. **Masked branch and ordering.** If the controlling result is `0x80000000`, its low 30 bits are zero. The branch snapshot source is read, and the byte store occurs, before the additional call sequence is selected.

2. **Captured branch argument.** If that shared read captures 3 and a dependency later changes the shared location to 9, the branch’s snapshot-consuming call receives 12, not 36.

3. **Distinct halfword destinations.** With fourth input `0xBEEF`, one pattern write targets \(2P\), and four target \(128P\). Four subsequent zero writes target \(128P\), interleaved with writes at \(64P\). The trace does not generally place all five pattern writes at one destination.

4. **Post-clear snapshot read.** If a dependency changes snapshot state to 7 after its later zero assignment but before its next read, the ensuing captured payload is 7, not the earlier zero.

5. **Fresh destination, retained payload.** If calls change the direct destination source between its two late reads, the byte stores use their respective freshly read destinations. Both payloads still derive from the separately captured snapshot-state value.

6. **Captured calculated-read base.** If the last direct-destination capture is 3 and its shared source later becomes 4, the subsequent calculated word read uses address 192, not 256.

7. **Separate argument reads.** If the argument word changes between its two call-argument read points, those calls receive their respective values. Neither call establishes the payload of the much later argument-word store.

8. **Calculated offset read.** If the masked-and-shifted address component is 2, the later word-copy source is address 70. It is not automatically the previously read argument word.

9. **Fresh tail selector.** A tail selector of 7 selects address 24; a later selector of 9 selects address 26. After the first completed iteration, both applicable later writes have zero payload.

10. **Continued execution.** If all reached calls return and accesses complete, normal return after finitely many tail iterations contradicts the represented control flow.

## Uncertainties

The following remain documented_only:

- Actual calling convention and completeness of the declared inputs.
- Individual dependency identities, effects, and machine-state preservation.
- Native widths of shared assignments or reads not explicitly typed by the representation.
- Physical aliasing among shared locations and calculated regions.
- Memory map, permissions, alignment, endianness, and access transaction behavior.
- Allocation, release, retention, and lifetime effects of dependencies.
- Object layouts beyond the explicit widths and byte offsets.
- Fidelity of low-address accesses and extensive indirect-call sequences.
- Behavior omitted from regions reported unreachable.
- External interruption, traps, nonlocal transfer, and application-level purpose.

Repeated clearing suggests state setup as possible intent, but does not establish initialization semantics or successful completion.

## Evidence

The supplied static representation is the sole evidence. The earlier draft and reviewer feedback are not independent evidence.

The representation supports the ordered branch snapshot read, masked test, distinct input-derived destinations, shared-state read and assignment chronology, calculated accesses, truncation relationships, and unconditional tail described above.

Overlapping-storage and omitted-region annotations limit confidence; they do not establish replacement behavior.

**No runtime tests have been performed.** No dependency bodies, executable traces, memory map, or runtime environment were available.
