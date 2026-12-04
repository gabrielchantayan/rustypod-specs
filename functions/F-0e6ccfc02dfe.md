<!-- Trusted provenance: F-0e6ccfc02dfe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0e6ccfc02dfe

## Purpose

F-0e6ccfc02dfe performs an ordered sequence of indirect calls and memory updates, followed by an unconditional call-and-write cycle.

Its established effect is mutation of externally supplied or computed storage. Direct accesses include 8-bit, 16-bit, and 32-bit writes; reads of shared address-producing values; byte-selected destinations; and dependency results used as addresses. No normal return is displayed.

**Inferred intent:** the straight-line portion may prepare state for persistent servicing. The supplied representation does not establish an application domain, device protocol, or initialization guarantee.

This is a static behavioral contract. It does not assume that unknown dependencies preserve memory, return normally, or obey an ownership convention. Arithmetic and documentation limits are identified explicitly.

## Interface

### Explicit inputs

| Input | Displayed form | Established use |
|---|---|---|
| First argument | 32-bit quantity | No direct use displayed. |
| Second argument | 32-bit quantity | No direct use displayed. |
| Third argument | Address represented as a pointer to signed 16-bit storage | Direct halfword destination and numerical operand for transformed addresses. |
| Fourth argument | 16-bit quantity | Payload for opening halfword writes. |

The third argument does not establish an array interface. Multiplying its numerical address is not ordinary element indexing.

For this contract, **P** denotes the numerical third argument and **V** its 16-bit payload argument. These are specification labels.

### Additional incoming state

The displayed behavior also consumes:

- An incoming word-sized value, shifted left four bits for the first call.
- An incoming signed 16-bit value, denoted **H**, shifted left five bits for opening writes.
- Incoming control-address state used to form the first indirect target.

Their origins, calling-convention roles, and valid ranges are **documented_only**. The absence of direct uses of the first two explicit arguments does not establish their irrelevance to the actual machine interface.

### Results and preconditions

No explicit return value or error status is produced. If all reached operations complete normally, execution eventually remains in the terminal cycle indefinitely.

Normal execution of any prefix requires:

- Executable indirect targets with compatible machine-level interfaces.
- Readable and writable destinations for every reached access.
- Acceptable alignment for each access width.
- Valid incoming state and meaningful interpretations of address transformations.

No displayed check rejects null addresses, overflow, misalignment, insufficient storage, or dependency failure.

## Behavior

### Arithmetic and access conventions

Byte, halfword, and word accesses have widths of 8, 16, and 32 bits respectively. A narrower store retains the corresponding low bits. Paired results are represented as a combined 64-bit quantity split into low and high 32-bit components.

Explicitly unsigned right shifts are logical. Endianness is not established.

Numerous address calculations pass through signed 32-bit arithmetic. Overflowing signed multiplication and left shifts of negative or unrepresentable signed values lack a portable interpretation. Address formulas below describe the displayed transformations, not an unconditional promise of mathematical or wrapping arithmetic. Examples requiring such calculations assume an execution model in which they are defined.

Repeated accesses are separate events. Aliasing does not permit their collapse into one final-state requirement.

### Opening calls and argument-derived writes

Four indirect calls precede every direct store:

1. F-U001 receives twice P and the additional incoming word shifted left four bits.
2. F-U002 has no displayed operands.
3. F-U003 receives twice P in both displayed operand positions.
4. F-U004 has no displayed operands.

The opening halfword-write trace then consists of these ordered groups:

| Group | Ordered halfword writes |
|---|---|
| First | V at 2P; low sixteen bits of H shifted left five at P. |
| Second | V at 128P; low sixteen bits of H shifted left five at 64P. |
| Next three pairs | V at 128P; low sixteen bits of P shifted left seven at 64P. |
| Final four pairs | Zero at 128P; the same truncated address-derived payload at 64P. |

Thus 128P receives four V writes and then four zero writes. The intervening writes at 64P remain observable even when their payloads repeat.

### Individually distinguished shared storage

The following neutral labels distinguish shared locations whose semantic names and complete declarations are not established:

| Label | Visible role |
|---|---|
| G-A | Shared value used to construct the early clearing destinations. |
| G-B | Shared location assigned zero at five setup boundaries. |
| G-C | Shared location cleared, later read, cleared again, and read again. |
| G-D | Shared address-producing value used for later byte destinations and subsequent address arithmetic. |
| G-E | Shared location assigned a dependency result logically shifted right eighteen. |
| W-68 | Fixed numerical address 68, read as a 32-bit word on three separate occasions. |

These labels do not assert disjoint storage. Missing declarations and possible overlap prevent that guarantee.

The first G-A sequence performs **three distinct evaluations before its first store**, in this order:

1. Capture G-A for the large-scale destinations.
2. Read G-A again to retain a destination scaled by 32.
3. Read G-A again to select the destination scaled by 64.

The resulting halfword writes are zero at the third evaluation scaled by 64, zero at the second evaluation scaled by 32, then zero at the captured first evaluation scaled successively by 1,048,576, 524,288, 1,048,576, and 524,288.

No intervening dependency call appears among these three evaluations, but their equality is not established for externally mutable or device-backed storage.

G-B is then cleared. Four calls follow, using explicit zero operands and an intervening retained zero payload; G-B is cleared a second time. Eight further calls forward zero or shifted primary results; G-B is cleared a third time. These writes do not imply that G-B remains zero across calls.

### Ordered dependency-derived halfword groups

The next region obtains six successive address bases from dependency-result components shifted left sixteen. Call the bases **A** through **F**, in execution order. Each base therefore has zero low sixteen bits under the corresponding defined 32-bit interpretation.

For a base X, its **offset destination** means X plus the unsigned quantity obtained by masking X to 24 bits and shifting right fourteen. This added offset ranges from 0 through 1,023. It is not an established field offset.

The direct halfword events are:

| Group | Ordered access requirements |
|---|---|
| A | Zero at 2A; zero at A’s offset destination; replacement at 2A with the low sixteen bits of A shifted left two; payload at A with the low sixteen bits of A shifted left eight. |
| B | Zero at 2B; A’s retained base payload at B’s offset destination; another zero at 2B; payload at B with the low sixteen bits of B shifted left eight. |
| C | Low sixteen bits of C at 2C; B’s retained base payload at C’s offset destination; after two calls, a halfword at a dependency result plus 256C; then a halfword at 256C containing the low sixteen bits of C shifted left eight. |
| D | Zero at 2D; C’s retained scaled-base payload at D’s offset destination; after two calls, zero at a new dependency result plus 256D; then the low sixteen bits of D shifted left ten at 256D. |
| E | Zero at 2E; D’s retained scaled-base payload at E’s offset destination; after two calls, zero at a new dependency result plus 256E; then the low sixteen bits of E shifted left eight at 256E. |
| F | Zero at 2F; E’s retained scaled-base payload at F’s offset destination; after two calls, zero at a new dependency result plus 256F; then the low sixteen bits of F shifted left eight at 256F. |

The nonzero-or-zero payload at the dependency-offset destination in group C is specifically the low sixteen bits of the following transformation: mask C to 30 bits, shift right twenty, then shift left fifteen. Under defined 32-bit bit arithmetic it can be 0 or 0x8000. It must not be substituted for the different replacement payloads in A or B.

The retained shifted-base payloads in this table truncate to zero when the stated base construction has its ordinary 32-bit interpretation. That observation does not eliminate their stores.

Between the listed groups, call sequences consume shifted bases and earlier results, split paired results, and obtain the next base. Their complete operand-by-operand trace is **documented_only** here; the table does not imply adjacency across those intervening calls.

Immediately after group F:

- An extracted destination is formed by masking F to 24 bits and shifting right eight.
- Its doubled address receives the low sixteen bits of group F’s most recent dependency result.
- The extracted destination receives F’s retained scaled-base payload.
- Twice F receives that dependency-derived halfword; F receives zero.
- The preceding pair at twice F and F is repeated.
- With F logically shifted right sixteen as the scale source, halfword zero writes occur at scales 8,388,608 and 4,194,304, then repeat in the same order.

G-B is cleared for the fourth time.

### Explicit-zero and secondary-result groups

Seven call pairs follow. The operands relevant to the subsequent local address construction remain explicitly zero; unknown calls are not assumed to preserve shared storage.

Twelve halfword zero stores then target numerical address zero under the literal address interpretation. They arise from repeated doubled/base and scaled-address pairs. No displayed validation suppresses them.

G-B is cleared for the fifth time.

A subsequent four-call sequence obtains a primary-result address and clears its doubled address, then its base address.

Four further call pairs supply distinct secondary-channel addresses. For each of the first three addresses, the halfword sequence is doubled address, base address, doubled address, base address, all with zero payloads. The fourth address receives one doubled/base zero pair.

These secondary results are not interchangeable with a conventional primary return value. Their acquisition mechanism and ABI guarantees remain **documented_only**.

G-C is then assigned zero.

### Later byte and word propagation

The straight-line byte/word region begins with five calls, a word zero write at four times a returned value plus 20, another five calls, and a byte-selected payload write. Its initial selector is read from numerical address 1 because the retained selector-source base is explicitly zero.

For byte-selected writes, a byte read supplies a numerical base from 0 through 255, and the destination is that base plus 17: numerical addresses 17 through 272 inclusive. This is not established to be indexing a larger object.

A long sequence then alternates payload writes, indirect-call sequences, refreshed selector reads, and zero writes. Payloads include low bytes of shifted results and words read at offset 4. Address construction uses additions of 8, multiplication by 1,024, and selector sources scaled by 2, 4, or other powers of two.

**Documentation boundary — documented_only:** this contract does not enumerate every call occurrence, operand, selector-source address, or word/byte event in that long propagation sequence. Those omitted trace details are not claimed to be unknown in the supplied representation, interchangeable, or safely coalescible. In particular, no universal “payload write followed by clear at the same destination” rule is established.

The following meaningful later events and distinctions are retained:

- G-D is read during that propagation sequence, and its captured value directly selects a byte-zero destination at offset 17. Calls and additional propagation follow.
- Later word writes propagate retained values through destinations scaled by 4 or 16 plus 20. Reads at offset 20 supply later payloads or numerical byte-destination bases.
- Two byte writes to one computed base occur at offsets 17 and 1, in that order. A later group performs the same offset order at a different scaled base.
- G-C is read before another dependency sequence; the captured value shifted left five later supplies a word payload. Its earlier zero assignment does not establish this read’s value.
- A retained base supplies selector reads at offset 1 on separate occasions around calls. It also supplies a word read at its base.
- That base plus 17 receives byte value 8. W-68 is then read as a call operand. After intervening calls, the retained base plus 17 receives byte value 5, followed by a **second** W-68 read for a later call.
- Later record-oriented accesses read a word at a computed base and another at base plus 4; base plus 12 is passed onward. Selector reads and payload writes before and after calls remain distinct.
- A later dependency-derived base multiplied by four receives a byte write at offset 28, containing that computed base’s low byte. Separate selector-based clears surround intervening calls.
- Another record-oriented sequence captures the word at offset 4 for both its low-byte payload and, after calls and a refreshed selector read, a payload derived by logical right shift twenty-two.

### Later shared reads and fixed-location reads

After the last record-oriented sequence, G-C is assigned zero a second time. The subsequent order is:

1. Five calls, then a word-zero write at four times a returned value plus 20.
2. A fresh read of G-C, retained as a 32-bit quantity.
3. Five calls, followed by a fresh read of G-D for a byte destination at offset 17; the payload is the retained G-C value’s low byte.
4. Two call/result pairs, then a five-call sequence whose first call receives the preceding result and the retained G-C value logically shifted right six.
5. Another fresh read of G-D; its value selects a byte destination receiving the retained G-C value logically shifted right twenty-two, truncated to one byte.
6. Five calls, then a word read at 64 times that captured G-D value.
7. A word write using the newly read word as both payload and scaled address material.
8. A further fresh G-C read, multiplied by 33,554,432 to retain another word destination before the next calls.

Thus G-C is explicitly read both before and after its later zero assignment. G-D is neither a permanent selector nor a byte read: it is separately evaluated shared address material, whose declared width is unresolved.

After further call-separated writes and selector refreshes, W-68 is read a **third** time. This value is stored as a word at eight times a new dependency result plus 20.

A subsequent word read is different: its address is 68 plus a quantity formed by masking that dependency result to 30 bits and logically shifting right twenty. That offset ranges from 0 through 1,023. The word read therefore ranges over starting addresses 68 through 1,091, subject to accessibility and alignment. It is not another unconditional W-68 read.

Later, G-E receives an unsigned dependency result shifted right eighteen, yielding a value from 0 through 16,383. Calls follow; persistence of G-E is not established. Two separate selector reads from numerical address 1 produce separate zero-byte writes around intervening calls.

Additional word propagation includes a secondary-channel address scaled by four plus 20, a zero word payload, and repeated pairs of stores carrying four times a dependency result between destinations scaled by sixteen and four, each with offset 20.

### Terminal cycle

Before the cycle, the latest dependency result shifted left two forms the current 32-bit operand. A byte is read from numerical address 1 and retained as the selector. Its value plus 17 receives the current operand’s low byte. A separate retained payload source initially equals that operand.

Each iteration has this exact call/access order:

1. The opening dependency receives **two** displayed operands: the current shifted result and the retained selector shifted left eighteen.
2. Four calls with no displayed operands follow; the fourth supplies a result.
3. Numerical address 1 is reread. This newly retained selector plus 17 receives the low byte of the separate payload source logically shifted right twenty-two.
4. A call receives the result from step 2 shifted left two.
5. Four calls with no displayed operands follow; the fourth supplies the result shifted left two for the next iteration.
6. The separate payload source becomes zero.

On the first iteration, the opening call uses the selector read before entry. On later iterations, it uses the selector captured during the preceding iteration—not a new selector read before that opening call.

The first iteration’s opening target and the later iterations’ opening target are distinct in the displayed address construction. Their opaque call-site labels are F-U101 and F-U102 respectively. The four calls before the selector refresh are F-U103 through F-U106; the five calls after the payload write are F-U107 through F-U111.

Only the first in-cycle payload may be nonzero. All subsequent in-cycle payloads are zero. The opening operand can nevertheless change on every iteration.

No exit, cancellation check, delay, or loop counter is displayed.

## Side effects

Direct writes can alias shared storage, later read locations, other computed destinations, or dependency-accessible storage. A prior clear does not justify substituting zero for a later read.

Cross-statement order is represented. Where a compound access contains independent reads, their internal evaluation order is not established; address-producing reads must still precede the stores that depend on them.

No allocation, release, reference counting, or ownership transfer is established. Passing address material does not establish borrowing, retention, ownership, or release rights.

There is no explicit rollback, cleanup, failure status, or recovery branch. Earlier writes are not visibly undone if a later access faults or a dependency fails to return.

## Dependencies

Only F-0e6ccfc02dfe has a resolved opaque identity in the supplied dependency mapping.

The F-U identifiers above are opaque labels for distinguishable unresolved call sites, not invented resolved callee identities. Distinct labels do not prove distinct executable callees.

Dependencies consume zero, shifted values, addresses, and split result components. They produce primary, paired, and secondary-channel results. No dependency is established to be pure, total, returning, memory-preserving, or ownership-neutral. No displayed operands does not mean no machine-level inputs.

Complete contracts and identities for these dependencies remain **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Opening payload:** with V equal to 0xBEEF and normal continuation, the first direct store writes that halfword at 2P before the store at P.

2. **Independent shared reads:** if G-A’s three evaluations yield 2, 3, and 4, the early zero-halfword destinations are 256, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576, in that order.

3. **Halfword replacement:** group A must retain both writes at 2A even when its shifted replacement truncates to zero. Group B must likewise retain its two separate zero writes at 2B.

4. **Truncation:** a captured word 0x123456AB supplies byte payload 0xAB when narrowed. This does not establish its storage byte order.

5. **Selector refresh:** selector values 3 and 7 produce destinations 20 and 24. An intervening call can therefore cause a later clear to leave the earlier destination unchanged.

6. **Shared-state mutation:** a dependency changing G-C after its second clear affects the subsequent explicit reads. Neither read is required to observe zero.

7. **Terminal selector handoff:** a pre-loop selector of 3 makes the first opening call’s second operand 786,432. If that iteration refreshes the selector to 7, its payload destination is 24 and the next opening call’s second operand is 1,835,008.

8. **Terminal payload:** an initial retained payload source of 0x00C00000 produces first in-cycle byte payload 3. Later iterations produce zero regardless of subsequent opening operands.

9. **Low-address access:** a reached zero destination is not rejected. Normal continuation requires the environment to permit that access.

10. **Noncompletion:** if every terminal operation completes normally, a normal return contradicts the displayed control flow.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and hidden incoming-state requirements.
- Dependency identities, result-channel conventions, and memory effects.
- Shared-symbol declaration widths, overlap, and access semantics.
- Memory mapping, alignment, endianness, and fault behavior.
- Signed overflow and signed-shift interpretation.
- Independent-read sequencing inside compound expressions.
- Concurrency, interrupts, reentrancy, and external observation.
- Completeness of the supplied function boundary and omitted regions.
- Application meaning and whether low numerical addresses are intentional.
- The expressly unenumerated middle call trace and long byte/word propagation trace.

The last item is a documentation limit, not evidence that the underlying displayed events are interchangeable or absent.

## Evidence

**Established static evidence:** the supplied representation supports the explicit interface, additional incoming state, separately evaluated shared reads, width-specific ordered accesses, dependency-result propagation, and unconditional terminal cycle described above.

**Inferred intent:** initialization followed by persistent servicing is plausible but unestablished.

**Provenance:** the supplied provenance envelope identifies the pinned input and static-analysis scope. That provenance is distinct from executable verification or validated dependency contracts.

Comments, warnings, and the prior draft are not independent proof of reachability, symbol semantics, or runtime behavior. No executable or dependency implementation was available for this contract.

No runtime tests have been performed.
