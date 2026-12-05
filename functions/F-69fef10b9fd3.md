<!-- Trusted provenance: F-69fef10b9fd3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-69fef10b9fd3

## Purpose

F-69fef10b9fd3 produces an ordered sequence of indirect calls and direct memory accesses, then enters an unconditional repeating phase. The supplied static representation contains no normal return path.

Its established behavior is an access-and-call trace, not an identified application operation. It includes repeated 16-bit stores, byte-selected byte writes, 32-bit publications, and shared-memory reads and assignments.

**Inferred intent:** some regions resemble initialization followed by continuous servicing. No particular device, protocol, reset operation, or scheduling service is established.

Every later operation is conditional on preceding calls returning and preceding accesses completing. Descriptions of eventual behavior do not guarantee progress through an unknown dependency.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit expression-level use |
| Second | 32 bits | No explicit expression-level use |
| Third | 32-bit address of a signed 16-bit element | Direct halfword destination and numeric operand for scaled addresses |
| Fourth | 16 bits | Repeated opening halfword-store value |

Let **A** denote the third input’s numeric address and **V** the fourth input’s 16-bit pattern. These are contract notation, not implementation identifiers.

The third input does not establish an array or allocation. Addresses such as 2A and 128A are numeric address transformations, not validated element indexing.

The first two inputs’ lack of explicit use does not establish their irrelevance to the actual calling convention or to indirectly invoked code.

### Additional entry state

Execution also depends on:

- An incoming control address determining the first indirect target.
- An additional 32-bit entry value used after a left shift of four bits.
- An additional signed 16-bit entry value, denoted **H**, used after a left shift of five bits.
- Shared storage and ordinary memory.
- Secondary register results associated with certain calls.

The four explicit inputs therefore do not determine execution by themselves.

### Results, ownership, and preconditions

No explicit return value or successful completion is represented. Outputs consist of direct accesses, indirect calls, and dependency effects.

For uninterrupted execution, all executed targets must be callable, and all accessed addresses must support the represented widths, permissions, and alignment. This includes low numeric addresses and address zero. No checks establish these conditions.

No allocation, release, or ownership transfer is identified. Passing an address does not establish borrowing duration, retention rights, or responsibility for releasing memory.

## Behavior

### Width and storage model

The representation distinguishes 8-bit, 16-bit, and 32-bit accesses, plus paired results presented as 64-bit quantities. Paired results are consumed as separate low and high 32-bit portions.

Stores narrow to their destination width. Ordinary byte-selector loads are unsigned and yield 0–255. A byte selected this way and increased by 17 therefore addresses numeric locations 17–272.

Address relationships below use the represented 32-bit arithmetic. Modular arithmetic is a conditional machine-level interpretation, not an unconditional portable guarantee: signed shifts and signed multiplication occur, and their behavior for all possible operands is not established. Endianness is unknown.

The following neutral labels distinguish shared access roles:

| Label | Established role |
|---|---|
| **Seed** | Shared 32-bit source for early scaled halfword destinations |
| **Control** | Shared location repeatedly assigned zero |
| **Scratch** | Shared 32-bit storage explicitly cleared and subsequently reread |
| **Selector** | Shared scalar used numerically as a byte-write base |
| **Published** | Shared location assigned an unsigned reduced result |

These labels do not establish disjoint storage. Reported symbol overlap prevents assuming that accesses through different labels are independent. In particular, Selector’s underlying access width and signedness are not supplied; it must not automatically inherit the 0–255 bound of explicit byte loads.

### Opening calls and halfword trace

Four indirect calls precede the first direct store. The first receives 2A and the additional 32-bit entry value shifted left four bits. The third receives 2A in both visible argument positions. The other two show no explicit arguments.

The opening halfword trace contains:

- V at 2A, followed by the narrowed value H shifted left five bits at A.
- V at 128A, followed by that same H-derived halfword at 64A.
- Three further pairs consisting of V at 128A and the low sixteen bits of A shifted left seven bits at 64A.
- Four further pairs consisting of zero at 128A and that same address-derived halfword at 64A.

Each pair preserves the stated order. Repeated accesses remain observable even if addresses coincide or values are later overwritten. No read of the halfword at A supplies these values.

### Three Seed reads and six clears

The Seed-based clearing region performs **three distinct reads before its six stores**:

1. The first read captures the value used for the four large-scale destinations.
2. The second read captures the value used to establish the scale-32 destination.
3. The third read supplies the first, scale-64 destination.

If the three observations are **S₁**, **S₂**, and **S₃**, the ordered halfword-zero destinations are:

| Store order | Numeric destination |
|---:|---|
| 1 | 64S₃ |
| 2 | 32S₂ |
| 3 | \(2^{20}S₁\) |
| 4 | \(2^{19}S₁\) |
| 5 | \(2^{20}S₁\) |
| 6 | \(2^{19}S₁\) |

There is no intervening call in this region, but that does not prove the reads equal: device behavior or asynchronous modification remains possible. Using one value for all six stores requires an additional stability assumption.

Control is then assigned zero. Further setup interleaves calls with additional Control clears. Arguments include zero tuples, a returned word and its left-shifted-by-eight form, and returned values repeated in multiple positions. No return-code comparison or recovery branch is visible.

### Result-driven halfword programming

A subsequent region repeatedly consumes paired results, forwards their portions to dependencies, and forms address bases from high portions shifted left sixteen bits.

For such a base **B**, recurring halfword destinations include:

- 2B.
- \(B + ((B \mathbin{\&} 0x00FFFFFF) \gg 14)\), with an unsigned right shift.
- B.
- 256B.
- 256B plus an offset returned by a dependency.

These are separate accesses, not fields of an established object.

The first group writes zero at 2B and the offset-adjusted destination, then writes a narrowed address-derived value at 2B and another at B. The next group preserves a halfword captured from the preceding group for its offset-adjusted store, with repeated zero stores at 2B.

Later groups retain that cross-group value dependency and add offset-producing calls before stores at the returned offset plus 256B. One group writes the narrowed field expression obtained by masking B to thirty bits, shifting right twenty, then left fifteen; subsequent offset stores write zero. Stores at 256B follow their associated offset stores.

Under a 32-bit bit-vector interpretation, B’s low sixteen bits are zero, as are the narrowed results of further left shifts by eight or ten. This does not eliminate the accesses.

The region finishes with additional halfword stores through transformed portions of a captured base, repeated stores at twice that base and at the base itself, and four large-scale zero stores derived from its unsigned upper sixteen bits. Control is cleared again.

### Zero-derived and secondary-result stores

Several subsequent calls receive expressions derived from captured scalar zeros. These captured values remain zero in the supplied representation despite the calls.

The resulting twelve halfword stores all write zero at numeric address zero. Their original destination relationships comprise two repeated pairs at twice a zero address and at the address itself, followed by pairs scaled by 256/128, \(2^{27}/2^{26}\), and two further 256/128 pairs. There is no null check.

After another Control clear, a returned address receives halfword zeros at twice the address and then at the address.

Four additional call-associated groups use secondary register results as addresses. Each of the first three groups performs two repeated zero-store pairs at twice its captured address and at that address. The fourth performs one pair.

Scratch is then explicitly assigned zero through an expression based on a captured zero.

### Long byte-write region and first Selector read

The long middle region alternates call chains with memory publications.

For ordinary byte-selected writes, a fresh unsigned byte load supplies a numeric destination base, and the store occurs at that value plus 17. Values written include zero, narrowed shifted results, low bytes of word reads, and narrowed unsigned right-shifted words.

Many derived writes are followed by calls and a fresh selector load before a zero write. Equal selector-load addresses do not establish equal loaded values. A captured selector used in later arguments remains distinct from a subsequent memory observation.

Word accesses frequently use offset 20, with different scales including four and sixteen. These do not establish one uniform record layout.

During this region, **Selector is read directly from shared storage**, and zero is written at the captured value plus 17. That capture is subsequently forwarded in call arguments, including a shifted form. After intervening calls, an ordinary byte is loaded from twice the captured value plus 1; that new byte selects another offset-17 zero destination. The latter access is not a reread of Selector.

### First Scratch read and fixed-address argument reads

Later, after a word publication derived from a paired result, Scratch is read and captured. Calls intervene before that captured value, shifted left five bits, is published as a 32-bit word at four times a later dependency result plus 20. The publication uses the capture, not a later Scratch read.

Further operations include:

- Related byte writes at offsets 17 and 1 of calculated bases.
- Word reads and publications through offset-20 destinations.
- Repeated byte-selector loads separated by calls.

A captured base subsequently receives literal byte 8 at offset 17. The next call chain receives a **fresh 32-bit read from numeric address 68** as an argument. After that chain returns, literal byte 5 is written at the same captured base plus 17. The following call chain receives **another 32-bit read from address 68**.

These are distinct observations separated by calls and a byte write. The first read cannot substitute for the second without a stability assumption.

### Word groups and the offset-28 byte write

A later region reads word groups at calculated bases, including words at offsets 0 and 4, and passes addresses twelve bytes beyond group bases to dependencies. One call includes the literal argument \(0x06000000\). Neither these relationships nor the constant establishes a descriptor type or application meaning.

Within this region, a returned 32-bit word **R** is scaled by four. The function directly writes the low byte of 4R at numeric address **4R + 28**.

This store is not byte-selected. Before the next call chain, the function separately loads an unsigned byte from \(2^{23}R + 1\) and writes zero at that byte’s numeric value plus 17. Thus the direct offset-28 store precedes both the selector read and its zero store.

After the next call chain, the selector-load address \(2^{23}R + 1\) is read again for another selected zero write. The captured R remains the address operand; the loaded selector is fresh.

Subsequent word-group processing writes a captured word’s low byte through one selector load, then, after calls, writes the low byte of that word shifted unsigned-right twenty-two through a fresh selector load.

### Second Scratch clear and later shared-read chronology

Scratch is explicitly cleared again after that word-group processing. The following boundaries are established:

1. A chain of five calls follows the clear.
2. Zero is published as a 32-bit word at four times the final result plus 20.
3. **Scratch is reread after that publication.** Its captured value is denoted **T**.
4. Another five-call chain executes.
5. **Selector is read again**, and the low byte of T is written at this newly observed value plus 17.
6. Further calls use T-derived arguments, including its left-shifted-by-two and unsigned-right-shifted-by-six forms.
7. **Selector is reread after those calls.** Denote this capture **Q**. The low byte of T shifted unsigned-right twenty-two is written at Q + 17.
8. Another five-call chain executes.
9. A **32-bit word is read at 64Q**. This uses captured Q, not another Selector read.
10. If that word is **W**, W is published at 4W + 20.
11. **Scratch is read yet again**, and its value establishes a destination base scaled by \(2^{25}\).
12. After another five-call chain, captured W is published at that scaled destination plus 20.

Neither T nor the later Scratch observation is required to remain zero merely because Scratch was cleared earlier. Calls, direct stores, and possible storage overlap prevent that substitution.

### Later fixed-address publication

After further calls and byte-selected writes, a returned unsigned word **U** determines a word destination at 8U + 20. The value stored there is a **new 32-bit read from numeric address 68**.

This is separate from both earlier address-68 argument reads.

The function then reduces captured U to \((U \mathbin{\&} 0x3FFFFFFF) \gg 20\), yielding 0–1023. After intervening calls, another word is read at that reduced value plus 68 and published at a result-derived offset-20 destination. This variable-address read is not interchangeable with the fixed-address read, even when its calculated address happens to equal 68.

### Final setup and perpetual phase

Late in execution, an unsigned dependency result shifted right eighteen bits is assigned to Published. The directly assigned value is at most 16,383. Dependencies may modify the location afterward.

Another result undergoes the same reduction. Its subsequent unsigned right shift by nineteen necessarily yields zero.

Further word publications include captured byte selectors, captured calculated values, and zeros. The terminal selector-load address is numeric address 1.

Immediately before the loop, a dependency result shifted left two bits produces a current 32-bit value. A byte read from address 1 selects an offset-17 destination receiving its low byte. That current value is also captured for the first loop-body write.

Each iteration contains two five-call chains, separated by a fresh byte read from address 1 and a selected byte store:

- The first chain receives the current value and the current captured selector shifted left eighteen bits.
- The intervening store uses the newly loaded selector plus 17 and the low byte of the captured value shifted unsigned-right twenty-two.
- The second chain begins with a preceding result shifted left two bits.
- Its final result supplies the next current value after another left shift of two bits.
- The value captured for subsequent loop-body stores becomes zero.

There is no exit condition. After the first completed iteration, all subsequent explicit loop-body byte stores write zero, while calls and fresh selector reads continue.

## Side effects

Direct effects include 8-bit, 16-bit, and 32-bit memory mutations, shared-storage assignments, and repeated reads. Addresses may alias ordinary memory, shared storage, or device-visible locations.

Observable behavior preserves:

- Repeated stores even when values match.
- Distinct Seed, Scratch, Selector, and address-68 observations.
- Captured values across intervening calls where explicitly retained.
- Calls between writes, including writes later overwritten.
- The offset-28 direct byte store independently of selected offset-17 writes.

There is no transaction boundary, rollback, validation result, or cleanup path. If an access faults or a dependency fails to return, earlier effects have already occurred.

Reentrancy, concurrency safety, interrupt safety, atomicity, and memory-ordering guarantees are not established.

## Dependencies

The supplied identity map establishes only F-69fef10b9fd3. It supplies no opaque function IDs for the indirect targets. Their identities remain **documented_only**; assigning invented dependency IDs would imply unsupported resolution.

Unresolved dependencies provide ordinary 32-bit results, paired results, secondary register values, and effects from calls whose results are discarded.

Repeated target-offset patterns do not prove identical targets or semantics. Calls without visible arguments do not establish a zero-argument ABI.

No dependency is assumed to preserve globals or pointed-to memory, return successfully, retain addresses, or own or release storage.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Opening propagation.** If the opening calls and stores complete, each specified V store writes the fourth input’s exact 16-bit pattern, even if a later zero overwrites it.

2. **Distinct Seed observations.** If S₁, S₂, and S₃ are respectively 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. One captured seed cannot reproduce this trace.

3. **Zero-address accesses.** Reaching the twelve-store zero-derived region requires twelve halfword-zero stores at address zero, conditional on those accesses completing. No visible check authorizes skipping them.

4. **Unsigned byte selection.** An ordinary selector-byte load yielding 255 selects address 272, not a negative or sign-extended address. This example does not establish Selector’s shared-storage width.

5. **Scratch capture versus reread.** If post-clear Scratch is observed as \(0x00C000A5\), the later low-byte publication writes \(0xA5\), and its shifted publication writes 3. A subsequent Scratch observation of 2 establishes the scale-\(2^{25}\) destination at \(0x04000014\), independently of the earlier capture.

6. **Selector capture.** If the later Selector reread yields 9, its byte write targets 26 and the subsequent word read targets 576. A later Selector change does not replace captured 9 for that word-read address.

7. **Offset-28 write.** If R is 65, the direct byte write targets 288 and writes 4. It precedes the separate selector load and selected zero store.

8. **Fresh fixed-address reads.** If address 68 yields 11 and then 22 for the two call arguments, those arguments differ. If the later publication read yields 33, that publication uses 33 rather than either earlier value.

9. **Terminal loop.** A first captured value of \(0x00C00000\) produces first loop-body byte value 3. Subsequent completed iterations write zero through freshly loaded selectors.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, entry-register requirements, and secondary-result conventions.
- Indirect dependency identities and effects.
- Memory map, alignment policy, endianness, and device semantics.
- Signed-overflow and signed-shift behavior outside explicitly conditional arithmetic examples.
- Selector’s storage width and signedness.
- Exact widths and overlap of shared symbols where access expressions do not resolve them.
- Ownership, asynchronous modification, exception handling, and concurrency guarantees.
- Fidelity of the represented function boundary and omitted unreachable regions.

Initialization or servicing intent remains inference, not an acceptance criterion.

## Evidence

Established evidence is limited to the supplied static representation: explicit and additional entry inputs, width-qualified accesses, ordered indirect calls, three separate Seed reads, distinct shared Selector and Scratch observations, separate address-68 reads, the direct offset-28 byte store, and an unconditional terminal loop.

Warnings report removed unreachable regions and overlapping global symbols. They limit completeness and storage interpretation; they do not establish additional behavior.

No implementation access or runtime tests have been performed. Acceptance examples express conditional requirements derived from static evidence, not observed outcomes.
