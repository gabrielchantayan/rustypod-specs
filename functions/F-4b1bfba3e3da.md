<!-- Trusted provenance: F-4b1bfba3e3da; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4b1bfba3e3da

## Purpose

F-4b1bfba3e3da performs an ordered sequence of indirect dependency invocations, computed-address memory accesses, and shared-state updates, followed by an unconditional repeating phase.

**Established static evidence:** direct accesses include 8-bit, 16-bit, and 32-bit quantities. Addresses depend on explicit inputs, additional incoming machine state, dependency results, and separately captured shared-storage values. The final repeating phase has no visible normal exit.

**Inferred intent:** the sequence resembles initialization followed by persistent control activity. No particular device, protocol, application, or meaning for shared storage is established.

This contract describes the supplied static representation. It does not establish that the represented interface, calling convention, or memory model completely describes an executable implementation.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use is visible. |
| Second argument | 32 bits | No explicit use is visible. |
| Third argument | Address used through 32-bit numerical expressions | Supplies direct and scaled halfword-write destinations and address-derived values. |
| Fourth argument | 16 bits | Supplies the initial halfword payload. |

Let \(A\) denote the numerical address represented by the third argument, and \(V\) the fourth argument.

The third argument is not established to identify an array, allocation, or record. Multiplying \(A\) changes the numerical address; it is not ordinary indexing relative to \(A\). No initial read of the halfword at \(A\) is visible.

### Additional incoming state

The explicit arguments do not supply all entry dependencies. The representation also consumes:

- An incoming call-target base.
- An incoming 32-bit quantity shifted left by four for the first invocation.
- An incoming signed 16-bit quantity, designated \(H\), shifted left by five for initial stores.

Later calls expose results as 32-bit quantities, low and high halves of represented 64-bit quantities, and additional machine-result components. The actual calling convention is **documented_only**.

### Outputs, ownership, and preconditions

No conventional return value is established. Observable outputs are dependency invocations, memory accesses, shared-state changes, and continued loop execution.

For uninterrupted execution, every reached target must be executable, every reached memory access must be valid at its represented width, and platform alignment requirements must be satisfied. This includes the explicitly zero-derived halfword destinations. No visible validation enforces these conditions.

No allocation boundary or ownership transfer is established. Passing an address does not establish that a dependency owns, preserves, retains, or releases the referenced storage.

If execution reaches the final loop and every operation continues to complete, execution does not return normally. Earlier faults, dependency nontermination, and nonlocal transfers remain possible.

## Behavior

### Widths and address arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and selected 64-bit results split into two 32-bit components.

Narrow stores retain the destination-width bit pattern. A halfword store of \(128A\), for example, retains only its low 16 bits. A byte store of a word retains its low eight bits.

Address expressions use 32-bit quantities. Mathematical products must not silently retain upper bits unavailable at that width. Exact machine behavior for signed overflow, signed left shifts, and overflowing address expressions remains **documented_only**; the representation alone does not settle those semantics.

Explicit unsigned right shifts are logical. Masking a word with \(0x3fffffff\) and shifting right by 20 produces a value from 0 through 1023. Shifting an unsigned word right by 18 produces a value from 0 through 16383.

Repeated reads and writes are separate represented events. Equal expressions do not establish equal observations at different times.

### Entry invocations and initial halfword writes

Four indirect invocations precede the first direct store:

1. A two-argument invocation receiving \(2A\) and the incoming word shifted left by four.
2. An invocation with no explicitly represented arguments.
3. A two-argument invocation receiving \(2A\) in both positions.
4. Another invocation with no explicitly represented arguments.

The first target depends on incoming machine state. Later targets use embedded address arithmetic.

If those invocations complete, the following halfword writes occur in order:

| Portion | Destinations, in order | Stored values |
|---|---|---|
| Opening writes | \(2A\), then \(A\) | \(V\), then low 16 bits of \(32H\) |
| First pair | \(128A\), then \(64A\) | \(V\), then low 16 bits of \(32H\) |
| Next three pairs | \(128A\), then \(64A\), per pair | \(V\), then low 16 bits of \(128A\) |
| Final four pairs | \(128A\), then \(64A\), per pair | Zero, then low 16 bits of \(128A\) |

There are eighteen represented stores in this portion. Repeated stores must not be collapsed solely because the resulting memory contents would be unchanged.

### Three shared-base reads before clearing

Immediately afterward, a shared 32-bit base location is read **three times before the first clearing store**. Designate the observations \(B_1\), \(B_2\), and \(B_3\), in read order.

Their uses are distinct:

| Read | Captured use |
|---|---|
| First: \(B_1\) | Supplies the four later clearing destinations scaled by \(2^{20}\) and \(2^{19}\). |
| Second: \(B_2\) | Supplies the clearing destination scaled by 32. |
| Third: \(B_3\) | Supplies the first clearing destination, scaled by 64. |

The six halfword zero stores occur at:

\(64B_3,\ 32B_2,\ 2^{20}B_1,\ 2^{19}B_1,\ 2^{20}B_1,\ 2^{19}B_1\).

No intervening dependency call is represented between these three reads. Nevertheless, their equality is not established: storage volatility, external mutation, and the execution memory model are unresolved. Describing this portion as one captured base would discard the represented read chronology.

### Early shared-state assignments and result propagation

For documentation, **S0**, **S1**, **S2**, and **S3** designate shared locations, not application-level roles. Their symbolic separation does not prove nonaliasing.

S0 is assigned zero after the shared-base clearing and repeatedly between later groups. Calls intervene between assignments; S0 is not established to remain zero.

Early dependency chains receive explicit zeros, then propagate results through later arguments. Established forms include:

- A word and that word shifted left by eight.
- One result repeated in several argument positions.
- Low and high 32-bit halves of a represented 64-bit result.
- High result halves shifted left by 2, 16, or 19.

These relationships describe argument construction, not dependency semantics.

### Result-derived halfword accesses

A substantial middle portion derives numerical addresses from result components shifted left by 16. Calls are interleaved with halfword stores using destinations such as:

- Twice a derived address.
- The derived address itself.
- The address plus its masked low 24 bits shifted right by 14.
- The address multiplied by 256.
- A dependency-produced displacement plus that 256-scaled address.

These are byte-address expressions; no common record or allocation layout is established.

Within the represented 32-bit bit-pattern interpretation, a quantity shifted left by 16 has zero low 16 bits. Further left shifts by eight or ten also leave zero low halfwords. Halfword stores of those values therefore store zero; this does not make their destinations or occurrence irrelevant.

One halfword payload comes from masking a word with \(0x3fffffff\), shifting right by 20, then left by 15. After halfword truncation, only bit 15 can survive. Its possible stored patterns are zero and \(0x8000\), not the complete extracted field.

Later accesses use a masked-and-shifted address fragment, a derived address shifted right by 16, and dependency results as halfword destinations or payloads. Their object identities and accessible extents remain unresolved.

### Explicit zero-derived stores

A later portion sets working quantities to zero and derives destinations solely from them. Intervening calls do not have represented assignments replacing those captured quantities.

That portion contains **twelve separate halfword zero stores to numerical address zero**. There is no visible guard skipping them.

A subsequent primary dependency result supplies two zero-store destinations: twice its numerical value, then its value itself. Four later groups use additional machine-result components similarly. Those groups contain four, four, four, and two halfword zero stores, respectively, alternating doubled and undoubled destinations.

The additional result components’ availability and meaning depend on the unresolved calling convention. Address-zero mapping and writability are also **documented_only**.

### Byte-directed operations and recurring offsets

The next extensive portion interleaves dependency chains with selector reads, byte writes, and word-state accesses.

A recurring operation reads an unsigned byte from a computed address and writes a byte at numerical address \(17+\text{selector}\). For this operation, the destination is between 17 and 272 inclusive. The selector is not a full-width pointer.

Payloads include zero, truncated shifted results, low bytes of word reads, word values shifted right by 22, and masked extractions shifted right by 20. Selector reads recur after calls and writes; later observations must not be replaced by earlier ones.

Other accesses use offsets 1 and 17 for bytes, offset 20 for words, and offset 28 for a byte. Bases undergo various numerical scalings. These offsets do not establish a single structure layout.

Some regions supply consecutive word reads at offsets zero and four, with an address twelve bytes beyond the region base passed to a dependency. No minimum allocation extent, lifetime, or ownership follows from that use.

There are also direct byte writes to captured bases plus 17 and plus 1, in that order, with the same truncated payload. Unlike byte-selector-directed destinations, these bases are not generally bounded to one byte.

### S1 and S3 observation chronology

S1 is used as a 32-bit quantity. S3’s storage width and any extension behavior are insufficiently established; its converted values are used as numerical bases and arguments.

The meaningful shared observations occur in this order:

1. **Early S1 zero assignment.** Following the halfword-result groups, S1 receives zero. Extensive calls and memory operations follow.

2. **First S3 observation.** During the byte-directed phase, S3 is captured. A zero byte is written at that captured value plus 17. The snapshot also supplies repeated call arguments and a left-shifted argument. After further calls, a byte read at twice this snapshot plus one selects another zero-byte destination.

3. **First S1 snapshot.** Later, S1 is captured after a result-derived word store. Multiple calls intervene before a word store writes this captured S1 value shifted left by five to a result-derived destination scaled by four, plus 20. This payload is not a fresh S1 read and is not established to be zero.

4. **Later S1 zero assignment.** After more calls and memory accesses, S1 is explicitly assigned zero again.

5. **Second S1 snapshot.** A five-invocation chain follows that assignment. A result-derived word destination receives zero, and then S1 is read. Calls may have changed S1 before this observation.

6. **Second S3 observation.** Another five-invocation chain follows. S3 is read for a byte write at its current value plus 17; the payload is the low byte of the second S1 snapshot. That S1 snapshot also supplies shifted dependency arguments.

7. **Third S3 snapshot.** Following another call sequence, S3 is captured again. A byte at this snapshot plus 17 receives the low byte of the second S1 snapshot shifted right by 22.

8. **Deferred word read through third S3 snapshot.** Five further invocations occur before a word is read at 64 times the third S3 snapshot. The resulting word supplies both a payload and the destination expression for a word store at four times that word, plus 20. The address uses the captured S3 observation, not a newly read S3 value.

9. **Third S1 snapshot.** After that word store, S1 is read again. This observation determines a separate destination base scaled by \(2^{25}\). A five-invocation chain intervenes before the previously read word is stored at that captured base plus 20.

The S1 snapshots are not interchangeable with each other or with its explicit zero assignments. Likewise, S3 may change between its distinct reads without changing already captured values.

### Separate word accesses involving numerical address 0x44

The word at numerical address \(0x44\) has separate direct observations:

1. A byte at a captured result-derived base plus 17 is written with **8**.
2. The word at \(0x44\) is read as a dependency’s second argument. Four further invocations follow that invocation.
3. The same base-plus-17 byte is written with **5**.
4. The word at \(0x44\) is read again as a second argument to another dependency. Four further invocations follow.

The two argument reads are separated by calls and the intervening write of 5. Their values need not match. The writes of 8 and 5 are independently observable.

Much later, following the S1/S3 chronology above and additional activity:

- A fresh **direct word read at \(0x44\)** supplies a word store at eight times a dependency result, plus 20.
- An extraction \(E\) is formed from that result by masking with \(0x3fffffff\) and logically shifting right by 20.
- After a five-invocation chain, a word is read at **\(0x44+E\)** and stored at four times a later result, plus 20.

The computed access is not another established read of the direct shared word. Its starting address ranges from \(0x44\) through \(0x443\); there is no multiplication of \(E\) by four. It coincides with \(0x44\) only when \(E=0\), subject to the address model. Alignment and overlap consequences remain platform-dependent.

### Late state changes and final repeating phase

S2 receives an unsigned dependency result shifted right by 18, giving an assigned value from 0 through 16383. Later calls are not established to preserve S2.

Before the final loop, a dependency result shifted left by two supplies both a current argument value and a separate saved value. A byte is read from numerical address 1, and the low byte of the shifted value is written at 17 plus that selector.

Each loop iteration has two ordered groups of five indirect invocations, separated by one byte read and one byte write:

- The first invocation receives the current shifted result and the previous selector shifted left by 18.
- After the first group, address 1 is read again.
- A byte is written at 17 plus the new selector. During the first iteration, its payload is the low byte of the saved pre-loop value shifted right by 22.
- The second group starts with the preceding group’s result shifted left by two. Its final result, shifted left by two, supplies the next iteration’s current value.
- The separate saved value becomes zero at the end of the iteration.

Thus every subsequent iteration’s intervening byte write stores zero. Destinations may still change with successive reads at address 1.

No loop counter, exit condition, completion indication, delay guarantee, or normal return is visible.

## Side effects

Direct effects include repeated halfword stores, byte-directed writes, computed word stores, shared-state assignments, and persistent indirect invocation activity.

The function is not established to be pure, transactional, reentrant, or thread-safe. There is no visible error-status output, validation branch, rollback, or cleanup path.

Aliasing may connect nominally separate locations. Earlier writes and dependency effects may influence later reads. Captured values retain their earlier observation, while fresh reads observe storage at their later execution point under the actual memory model.

No explicit allocation or release is identifiable from the supplied dependency information. Dependencies may nevertheless allocate, release, retain, transfer, or mutate memory. None of those behaviors is ruled out.

A failing access or dependency does not imply restoration of previously modified storage.

## Dependencies

**F-4b1bfba3e3da-D01** designates the unresolved indirect-invocation relation. It is an opaque documentary identifier, not a claim that all invocations reach one function.

Established properties:

- Targets are computed through address arithmetic.
- Represented argument counts differ.
- Results are consumed as words, split 64-bit components, addresses, and additional machine-result components.
- Invocations separate memory operations and shared observations whose chronology matters.

Actual identities, calling conventions, memory effects, global preservation, ownership behavior, failure behavior, and return guarantees are **documented_only**. Similar target arithmetic does not establish identical dependency behavior.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial payload and scaling.** With \(A=0x0200\), \(V=0x1234\), valid destinations, and completing entry calls, the first halfword store targets \(0x0400\). The first four stores at \(128A\) carry \(0x1234\); the next four carry zero. Halfword payloads derived from \(128A=0x10000\) truncate to zero.

2. **Distinct base observations.** If the three clearing-base reads yield 1, 2, and 3, the first destinations are 192 and 64. The remaining four use the first observation: \(2^{20},2^{19},2^{20},2^{19}\). Substituting one observation for all three changes behavior.

3. **Captured S1 payload.** If the first S1 snapshot is 3 and a later dependency changes S1 to 9, the deferred word-store payload remains 96, where the represented shift is defined.

4. **Fresh S1 destination.** If the third S1 snapshot is 2, its deferred destination is \(0x04000014\), where address arithmetic is defined. It is not derived from an earlier S1 snapshot.

5. **Captured S3 address.** If the third S3 snapshot is 4, the deferred word read starts at 256 even if an intervening dependency changes S3 to 7.

6. **Separate 0x44 observations.** If the two argument reads at \(0x44\) observe different words, each invocation receives its own observation. Neither can be replaced by the other.

7. **Computed word address.** If \(E=4\), the later computed read starts at \(0x48\), not \(0x44\) or \(0x54\). The direct word at \(0x44\) does not prescribe its result.

8. **Zero stores and selector bounds.** On supported memory, the explicit zero-derived portion performs twelve halfword stores at zero. A byte selector of \(0xff\) directs its byte write to \(0x110\).

9. **Loop transition.** If the saved pre-loop shifted value is \(0x00400000\), the first intervening loop byte write carries 1. Subsequent iterations carry zero, assuming all operations continue.

10. **Failure prefix.** If an access fails, no successful return or cleanup is prescribed. Earlier completed effects remain part of the execution prefix.

## Uncertainties

The following remain **documented_only**:

- Actual signature, hidden inputs, and machine-result conventions.
- Signed arithmetic, overflowing shifts, and address-wrap behavior.
- Endianness, alignment, memory ordering, and external mutation.
- S0/S3 storage widths and overlapping shared-symbol boundaries.
- Dependency identities, effects, ownership, failures, and termination.
- Whether unusual addresses denote writable memory, hardware, or invalid storage.
- Completeness of the representation after removal of unreachable regions.
- Application-level meaning of states, offsets, or invocation patterns.

Unresolved preservation does not erase established chronology: separate reads remain separate, and deferred uses retain their captured observations.

## Evidence

Established claims derive from the supplied static representation’s access widths, explicit input uses, address expressions, invocation ordering, result splitting, shared reads and assignments, and unconditional final loop.

The three clearing-base reads, deferred S1/S3 uses, separate direct reads at \(0x44\), and computed read at \(0x44+E\) are distinguished by their represented ordering and data dependencies.

Warnings about removed unreachable regions and overlapping shared symbols limit reconstruction confidence; they do not independently establish runtime effects.

No implementation inspection beyond the supplied representation, dependency inspection, machine-instruction verification, or runtime tests has been performed. Acceptance examples are conditional analytical consequences, not observed executions.
