<!-- Trusted provenance: F-ffe7167be71e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ffe7167be71e

## Purpose

F-ffe7167be71e performs an ordered sequence of indirect calls, computed-address memory accesses, and global-storage updates, then enters an unconditional repeating call-and-write cycle.

The supplied static representation establishes those operations and their data dependencies. It does not establish an application-level purpose such as initialization, reset processing, rendering, or allocation. Storage names and repeated zero writes are insufficient evidence for those interpretations.

No normal return is represented. Reaching the terminal cycle is conditional on every preceding call returning and every preceding memory access completing.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, ordering, and value dependencies.
- **Inferred intent:** possible application interpretations, none adopted as requirements.
- **documented_only:** unresolved ABI, dependency, layout, and execution-environment behavior.

## Interface

### Explicit inputs and effective entry state

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit body use. |
| Second argument | 32 bits | No explicit body use. |
| Address input | 32-bit address representation | Numeric address calculations, indirect-call arguments, and a direct 16-bit destination. |
| Payload input | 16 bits | Repeated 16-bit stores in the initial write phase. |

The address input is not established as an ordinary array or buffer pointer. Scaling its numeric representation produces absolute destinations, not necessarily locations within one object.

Additional effective inputs include an entry-state-derived call-target component, a 32-bit entry value used after a four-bit left shift, a signed 16-bit entry value used after a five-bit left shift, global storage, dependency results, and secondary register outputs.

The apparent non-use of the first two arguments does not prove their irrelevance to the actual ABI.

### Outputs and ownership

No explicit result value is represented. Observable outputs are calls, memory writes, global updates, and continued execution of the terminal cycle.

No ownership transfer, allocation, release, borrowing interval, or retention guarantee is established. Writing through an address does not establish ownership. Passing an address or value to a dependency does not establish whether that dependency preserves, retains, or releases anything.

### Arithmetic and access conventions

Address formulas below use 32-bit numeric address representations. Low-bit arithmetic means reduction modulo \(2^{32}\), **conditional on that matching the execution environment**. Portable behavior for signed overflowing multiplication or signed left shifts is not established.

A 16-bit destination receives the low 16 bits; an 8-bit destination receives the low eight bits. Explicit unsigned right shifts introduce zeros. Represented 64-bit results are consumed as separate low and high 32-bit portions; this does not resolve the actual return convention.

Byte order, alignment enforcement, permissions, and device-memory semantics are **documented_only**.

### Preconditions

Execution reaching any event requires all earlier calls to return and all earlier accesses to complete. Callable targets, valid addresses, initialized entry state, and ABI compatibility are unchecked prerequisites. No null rejection, bounds validation, or recovery mechanism is represented.

## Behavior

### Ordering and storage notation

The straight-line phases below precede the terminal cycle. Calls are observable boundaries: dependencies may modify globals or reachable memory. Separate reads must not be collapsed into one snapshot across those boundaries.

The following specification-local storage labels distinguish direct references without claiming disjoint allocations or known alias relationships:

| Label | Role in this contract |
|---|---|
| G-A | Initial numeric source for six halfword-clearing destinations. |
| G-B | Storage explicitly cleared five times before the byte-oriented region. |
| G-C | Storage cleared in two separate regions and read at three later checkpoints. |
| G-D | Storage read three times to supply destination components and, finally, a retained address component. |
| G-E | Fixed storage directly read three times: twice for call arguments and once for a 32-bit store. |
| G-F | Late destination of an unsigned dependency result shifted right by 18. |

G-A is represented through 32-bit reads. Other labels do not imply a known backing width merely because a consumed value has a particular width.

### Entry calls and initial halfword writes

Four indirect calls precede the first explicit store. The first receives twice the address input and the additional 32-bit entry value shifted left by four. The third receives twice the address input in both represented argument positions. The second and fourth have no explicit arguments shown; they are not thereby established as parameterless.

Let \(P\) be the address input, \(V\) the payload, and \(S\) the low 16 bits of the signed entry value shifted left by five.

The initial phase contains eighteen ordered 16-bit writes:

- First, \(V\) at \(2P\), then \(S\) at \(P\).
- Next, four pairs at \(128P\) and \(64P\), always writing the former destination first. The first pair contains \(V,S\); the next three contain \(V,\operatorname{low16}(P\ll7)\).
- Finally, four more pairs at those destinations, each containing zero followed by \(\operatorname{low16}(P\ll7)\).

No indirect calls intervene within these eighteen writes. Aliasing preserves the event order rather than merging writes. In particular, \(P=0\) selects address zero; it does not select a no-op path.

### Initial global-derived clearing

Three explicit evaluations of G-A occur before the next six stores. The earliest snapshot supplies the four large-scale destinations; the next supplies the destination scaled by 32; the last supplies the destination scaled by 64.

The six 16-bit zero writes occur in this order:

1. The last snapshot multiplied by 64.
2. The second snapshot multiplied by 32.
3. The earliest snapshot multiplied by \(2^{20}\).
4. The earliest snapshot multiplied by \(2^{19}\).
5. The same \(2^{20}\)-scaled destination again.
6. The same \(2^{19}\)-scaled destination again.

No dependency call separates these evaluations and stores, but the representation still contains separate reads.

### G-B clearing timeline and dependency chains

G-B has five explicit zero assignments:

| Clear | Position |
|---|---|
| First | Immediately after the six G-A-derived halfword writes. |
| Second | After the following four-call chain. |
| Third | After the next eight-call chain. |
| Fourth | After the extensive result-derived halfword-store region. |
| Fifth | Immediately after the consecutive twelve-write zero-address sequence described below. |

The backing width and overlapping layout of G-B are unresolved. Calls between its clears may change it or other state.

The early call chains pass explicit zeros, earlier results, shifted results, and separately consumed halves of represented 64-bit results. A zero argument does not establish a side-effect-free operation, nor does an earlier G-B clear establish its value after a call.

### Result-derived halfword stores

The middle region repeatedly constructs 32-bit bases by shifting dependency-derived values left by 16. Associated 16-bit destinations include:

- Twice a base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- The base multiplied by 256.
- That 256-scaled address plus a later dependency-produced offset.

These formulas do not establish one enclosing structure or allocation.

Early groups overwrite twice-base destinations within the same group. One group writes zero there, clears the masked-offset destination, writes a narrowed shifted-base value at twice the base, and then writes another narrowed value at the base. A following group similarly preserves four distinct stores, including the masked-offset write.

Later groups perform two halfword stores, call dependencies to obtain an offset, then write at the offset destination before writing at the unoffset 256-scaled destination. The call boundary and the offset-before-unoffset order are observable.

Under 32-bit low-bit arithmetic, shifting a value left by 16 clears its low 16 bits. Consequently, many shifted-base values narrow to zero. One masked-and-shifted halfword expression can instead narrow to either zero or 32,768. These facts do not authorize omitting stores.

The final group also uses low bits of an offset-producing result in additional halfword writes, clears retained-base locations, and performs four alternating clears at destinations derived from the unsigned high 16 bits of a base, scaled by \(2^{23}\) and \(2^{22}\). The fourth G-B clear follows.

### Consecutive literal-zero sequence

After another indirect-call chain returns, twelve consecutive 16-bit stores write zero to address zero.

**There are no indirect calls between these twelve stores.** Their addresses and values reduce to zero from explicitly zeroed operands. The fifth G-B clear follows the entire sequence, before the next call chain.

A subsequent dependency-produced base receives two zero halfword writes: first at twice the base, then at the base. Four later call-delimited groups use secondary register outputs as bases. The first three groups each contain four alternating doubled-base/base zero writes; the fourth contains one pair.

The identities, validity, and ABI meaning of these secondary-output addresses remain **documented_only**.

### Byte-selected accesses and computed word state

The byte-oriented region commonly reads an unsigned byte from a computed address, then writes one byte at the selected value plus 17. For this specific pattern, the destination lies from decimal address 17 through 272 inclusive.

This bound does not apply to direct global-derived bases such as G-D, whose source width is unresolved.

Byte-store values include zero, low bytes of shifted dependency results, low bytes of 32-bit memory reads, and narrowed unsigned right-shift results. Selection bytes are often reread after dependencies; destinations may therefore change even when the selection-read address is retained.

The region also contains explicit 32-bit reads and writes, commonly at scaled destinations plus 20. Other accesses use offsets 1, 4, 12, 17, and 28. These are access locations and widths, not a recovered structure schema. Some byte pairs write at offsets 17 and 1 from the same retained base, in that order.

### G-C: two clears and three independent snapshots

G-C has the following distinct timeline.

**First clear.** After the fourth secondary-output halfword group, an explicitly zero-derived expression clears G-C. A long sequence of calls, byte accesses, and word accesses follows.

**First read.** Later, after a computed 32-bit store, G-C is read and retained before another call chain. When that chain returns, a 32-bit store at a newly computed destination scaled by four plus 20 receives the retained snapshot shifted left by five. This is a pre-call snapshot, not a reread at the destination store.

**Second clear.** Much later, after another byte-oriented region and its calls, G-C is explicitly cleared again.

**Second read.** Five subsequent calls produce a destination; a 32-bit zero is stored at four times that result plus 20. Only then is G-C read again. This second snapshot survives further calls and supplies:

- A low-byte store through the second G-D read.
- Shifted call arguments.
- A later byte value obtained by unsigned right shift by 22, written through the third G-D read.

The computed zero store preceding this snapshot is a real memory effect and may alias other storage; no disjointness is established.

**Third read.** After the third G-D snapshot has supplied a subsequent 32-bit memory read and a computed 32-bit store, G-C is read again. This third value is multiplied by \(2^{25}\) to form a retained destination component. After five intervening calls, a 32-bit store at that component plus 20 receives the earlier memory-read value.

Neither clear proves any later snapshot is zero. The three reads have different consumers and intervening effects.

### G-D: three call-delimited reads

G-D is read three separate times:

1. **Early read:** following an extended byte-copy and clearing region, its converted value supplies a byte-store destination at that value plus 17; the stored byte is zero. Later calls receive that retained value and shifted forms. Subsequent byte-selection accesses do not constitute rereads of G-D.
2. **Middle read:** after the second G-C clear, the computed word-zero store, the second G-C snapshot, and five further calls, G-D is read for a byte-store destination plus 17. The byte written is the low byte of the second G-C snapshot.
3. **Final read:** after additional dependencies, G-D is read again and retained. Its value supplies the destination plus 17 for the narrowed second G-C snapshot shifted right by 22. After five more calls, the same retained G-D value supplies the address for a **32-bit read at that value multiplied by 64**.

The word obtained by that last read is stored at four times itself plus 20, and later at the destination derived from the third G-C snapshot. Calls between G-D reads prevent treating them as one snapshot. The final memory-read address uses the retained third value, not a fourth global read.

### G-E: direct reads and a distinct computed access

A retained base first supplies a 32-bit memory read whose value is shifted left by ten. The function then writes byte value 8 at the retained base plus 17.

The **first direct G-E read** supplies an argument to the following call chain. After five calls, byte value 5 is written at the same retained base plus 17. The **second direct G-E read** supplies an argument to the next call chain. These reads are independent; the first value cannot be reused without a preservation contract.

Much later, after the G-C/G-D timeline above, the **third direct G-E read** supplies the value for an explicit 32-bit store at eight times a fresh dependency result plus 20.

A later, separate operation reads 32 bits at a computed address:

\[
68 + ((R \mathbin{\&} \text{0x3FFFFFFF}) \gg 20),
\]

where \(R\) is the retained result associated with that later region. The value is stored at four times another dependency result plus 20.

The computed read is not established as another direct G-E read. Its address ranges from 68 through 1,091; equality with any fixed-storage address is conditional, not assumed. G-E’s backing width and alias relationships remain unresolved.

### Late updates and terminal cycle

A late unsigned 32-bit dependency result is shifted right by 18 and assigned to G-F. Its numeric range is 0 through 16,383. G-F’s backing width is unresolved. A separate later result undergoes the same shift but is not explicitly assigned to G-F.

Further operations include repeated unsigned byte reads from address 1, selected byte writes, dependency-derived 32-bit stores, and a computed 32-bit zero store. There is no success check.

Immediately before the loop, an unsigned byte is read from address 1. At that byte value plus 17, the function writes the low byte of a dependency result shifted left by two.

Each loop iteration contains ten indirect calls in two groups of five:

- The first group’s initial call receives the current shifted result and the previously retained selection byte shifted left by 18.
- After the first five calls, address 1 is read again.
- One byte is written at the newly selected value plus 17.
- The second five-call group produces the next shifted result.

For the first iteration, the byte written is the low byte of the initial shifted result after unsigned right shift by 22. For every later iteration, the byte written is explicitly zero. New dependency results still affect call arguments; they do not replace that explicit zero.

No exit condition is represented.

## Side effects

Direct effects include 8-, 16-, and 32-bit writes, repeated global assignments, reads from low absolute addresses, indirect calls, and an indefinitely repeating cycle.

No explicit synchronization, rollback, logging, error reporting, allocation, or release is established. Dependencies may perform any of these; their contracts are unknown.

There is no established reentrancy or thread-safety guarantee. If a call does not return or an access faults, earlier effects may already have occurred. No recovery path is represented.

## Dependencies

Only F-ffe7167be71e has a resolved function ID. For reference, unresolved dependencies use specification-local opaque IDs:

| Opaque ID | Surface |
|---|---|
| F-unresolved-01 | Entry-state-derived first indirect target. |
| F-unresolved-02 | Computed indirect targets in the straight-line region. |
| F-unresolved-03 | Computed indirect targets in the terminal cycle. |

These are documentation groupings, not resolved identities. Each may cover multiple functions.

Unknowns include argument counts, return conventions, secondary outputs, register preservation, global preservation, memory effects, ownership effects, failures, and termination. No preservation or release behavior is assumed.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial order:** if entry calls return and stores complete, the payload write at \(2P\) precedes the entry-derived write at \(P\); all eight scaled-address pairs retain their order.
2. **Aliasing:** if destinations coincide, every represented write remains an event. Comparing final memory alone is insufficient.
3. **Literal-zero block:** after its preceding call chain returns, twelve consecutive halfword zero writes occur at address zero, without interleaved calls, followed by the fifth G-B clear.
4. **G-C pre-call snapshot:** if its first read yields 3 and a following dependency changes it to 9, the associated shifted-value store receives 96, assuming supported low-bit arithmetic—not 288.
5. **G-C later snapshots:** a second-clear value cannot replace either the post-zero-store snapshot or the later destination-forming snapshot. If the third read yields 1, its retained scaled component is \(2^{25}\).
6. **G-D retention:** if the final G-D read yields 2, its byte destination is 19 and the later 32-bit read address is 128. A dependency mutation of G-D does not itself replace the retained value.
7. **G-E independence:** different first and second direct-read values must reach their respective call arguments around the writes of 8 and 5. The later computed-offset read remains a separate access.
8. **Byte selection:** a genuine unsigned-byte selection of 255 produces destination 272.
9. **Terminal values:** an initial shifted loop value of `0xFFC00000` produces first-iteration byte `0xFF`; subsequent iteration writes are zero.
10. **Interrupted progress:** a nonreturning dependency prevents requirements for later direct events from arising. Reaching the loop is not guaranteed.

## Uncertainties

The following remain **documented_only**:

- Application purpose, actual ABI, and function-boundary accuracy.
- Machine semantics for signed shifts, overflow, and address conversion.
- Unresolved global backing widths, overlaps, aliases, and meanings.
- Alignment, byte order, access permissions, and low-address validity.
- Dependency identities, side effects, preservation, ownership, and termination.
- Whether represented multiword results correspond to one ABI result or multiple live outputs.
- A complete externally meaningful layout for computed accesses.
- Effects of asynchronous mutation or dependencies on later reads.

Initialization or reset intent is only an inference. It is not part of the established contract.

## Evidence

This contract is based solely on the supplied static representation, independently distinguishing explicit operations from prior narrative claims.

Evidence includes access widths, arithmetic dependencies, consecutive store sequences, call-delimited snapshots, the separate G-C/G-D/G-E timelines, and the unconditional terminal cycle. Supplied annotations report removed regions and overlapping symbols; those reports limit confidence in completeness and layout but do not independently establish execution behavior.

No implementation access, dependency inspection, runtime execution, or tests have been performed. Acceptance examples are conditional review criteria only.
