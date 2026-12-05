<!-- Trusted provenance: F-95bcd45c88ca; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-95bcd45c88ca

## Purpose

F-95bcd45c88ca executes an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, followed by an unconditional repeating call-and-write sequence. The supplied representation contains no normal return path.

Its established output is an execution trace of calls and mutations, not a returned result. Preserving only the eventual contents of ordinary memory would omit repeated stores, intermediate values, and reads separated by calls.

**Inferred intent:** the repeated clearing and call-separated updates suggest initialization or control sequencing. No application, device, protocol, or subsystem purpose is established.

This contract describes static evidence in the supplied representation. It does not establish that the recovered interface, memory model, or control-flow boundary matches an independently verified implementation.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit quantity | No explicit consumption in the displayed body. |
| Second | Opaque 32-bit quantity | No explicit consumption in the displayed body. |
| Third | Pointer-shaped quantity in a 32-bit address model, with a signed 16-bit pointee | Direct halfword destination and numeric source for scaled addresses and call arguments. |
| Fourth | Opaque 16-bit quantity | Initial halfword stores. |

The third input is not adequately described as a conventional buffer pointer. Its numeric address is multiplied by powers of two to produce other destinations. A writable two-byte object at the original address alone does not satisfy the visible access requirements.

No direct read of that original halfword precedes its overwrite.

The apparent non-use of the first two inputs does not prove irrelevance under the unresolved machine-level calling convention.

### Additional incoming state

The initial behavior also consumes:

- An incoming control-address quantity selecting the first indirect target.
- An additional 32-bit quantity, shifted left by four for that call.
- An additional signed 16-bit quantity used in early halfword stores.

The four explicit inputs therefore do not completely determine execution.

### Outputs, preconditions, and completion

There is no explicit return value, success indication, or local error result. If all preceding calls return and accesses complete, execution reaches the terminal loop and continues indefinitely.

Successful traversal requires valid indirect targets and accessible storage at every computed address used along the traversed path. These include low numeric addresses, including zero and one. No checks establish these conditions locally.

### Width and layout rules

The representation distinguishes:

- Unsigned byte reads and byte stores.
- Halfword stores.
- 32-bit word reads and stores.
- Results represented as 64 bits, sometimes separated into low and high 32-bit portions.

Byte and halfword stores retain the low 8 and 16 bits, respectively. Explicit unsigned right shifts insert zeros. Numeric scale factors and displacements describe byte addresses unless otherwise specified.

No enclosing record layout is established by recurring offsets. Byte order, alignment restrictions, signed-overflow rules, and address-wrap behavior remain **documented_only**. Arithmetic consequences requiring 32-bit wrapping are conditional on that interpretation.

## Behavior

### Entry and argument-derived stores

Four indirect calls precede the first direct memory writes. The first receives twice the third input’s numeric address and the additional incoming 32-bit quantity shifted left by four. The third receives the doubled address in both displayed argument positions. The second and fourth have no displayed explicit arguments.

After those calls:

- A halfword containing the fourth input is written at twice the third input’s numeric address.
- A halfword containing the additional signed 16-bit input shifted left by five is written at the original address.
- Eight ordered store pairs follow, each writing first at 128 times the original numeric address and then at 64 times that address.

The first member of the first four pairs contains the fourth input; the first member of the last four contains zero. The second member of the first pair contains the signed-input-derived halfword. In the remaining seven pairs, it contains the low 16 bits of the original numeric address shifted left by seven.

These are separate access events, even when addresses coincide or values repeat.

### Three reads supplying shared-state-derived clearing

A shared source represented as 32 bits is read **three times before the six resulting halfword stores**:

| Read order | Captured use |
|---|---|
| First | Supplies all four later large-scale destinations. |
| Second | Supplies the destination scaled by 32. |
| Third | Supplies the first destination written, scaled by 64. |

The halfword zero-store order is:

1. Third captured value scaled by 64.
2. Second captured value scaled by 32.
3. First captured value scaled by 1,048,576.
4. First captured value scaled by 524,288.
5. First captured value scaled by 1,048,576 again.
6. First captured value scaled by 524,288 again.

There are no intervening calls between these three displayed reads. Nevertheless, their equivalence requires stable storage and applicable read semantics; it is not established by the representation. The first two stores do not cause the four later addresses to be regenerated from shared storage.

### Five direct clears of the clear target

For this contract, **clear target** denotes the reset-like shared location assigned zero. The label does not establish reset semantics or its relationship to the reset-related input described later.

Exactly five direct zero assignments to this target appear, in this order:

| Clear | Position in the observable sequence |
|---|---|
| First | Immediately after the six shared-source-derived halfword stores. |
| Second | After four indirect calls following the first clear. Their displayed arguments include four zeros and a later pair of zeros. |
| Third | After eight further indirect calls. This segment forwards a result shifted left by eight and subsequent results in displayed argument positions. |
| Fourth | At the end of the extended call-result-derived halfword region, after two alternating pairs of large-scale halfword zero stores. |
| Fifth | After the following zero-derived call region and twelve displayed halfword zero stores at numeric address zero. |

The fifth clear precedes the call chain producing another pointer-shaped result and the later stores through secondary machine outputs.

These are five distinct writes, not one persistent assertion that the target remains zero. Dependencies and aliasing may change the storage between them. The target’s exact width and overlap with other represented views remain **documented_only**.

### Call-result-derived halfword region

Between the third and fourth clears, indirect-call results repeatedly supply address-generation inputs. Several results are represented as 64 bits; their halves are forwarded separately, and high 32-bit portions shifted left by 16 become numeric bases.

Visible destination forms include:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- The base scaled by 256.
- That scaled base plus a displacement returned by a later call.

Stored values include zero, low halfwords of shifted quantities, carried halfwords from earlier stages, and a masked-and-shifted bit contribution. Calls intervene between address generation and later accesses; returned displacements remain part of the dependency chain.

Under a 32-bit wrapping interpretation, shifting a 32-bit quantity left by 16 clears its low 16 bits. Subsequent left shifts therefore produce zero in several stored low-halfword positions. This does not remove the stores or establish address accessibility.

The region finishes with additional paired halfword writes and four alternating large-scale zero stores before the fourth clear.

### Zero-derived accesses and secondary outputs

After the fourth clear, working quantities explicitly set to zero supply arguments to a succession of calls and then twelve halfword zero stores. Their displayed numeric destinations are all zero. There is no conditional null handling.

After the fifth clear, a call chain supplies a pointer-shaped result. Two halfword zero stores target twice that numeric address and then the address itself.

Four subsequent call groups supply secondary machine outputs used as addresses. Each of the first three groups is followed by two pairs of halfword zero stores, with doubled address first and original address second. The fourth group is followed by one such pair.

The source does not establish an ordinary return-value interface for these secondary outputs, nor their validity or ownership.

### Byte-selected updates and word propagation

The later region repeatedly reads an unsigned byte and uses that byte’s numeric value, plus 17, as the complete destination address for a byte store. There is no additional dereference of the selected byte and no established table base.

Consequently, this particular addressing form selects numeric addresses 17 through 272. That bound does not apply to stores whose bases come directly from shared inputs or word values.

Many selector-source addresses combine a computed base with scales such as 2, 4, 64, 128, 1,024, or 2,048, followed by a displacement of one. Some stores use the low byte of a separately read word at displacement four; others use zero, shifted call results, or extracted bit fields.

Calls separate many apparent set-and-clear pairs. A repeated selector read may therefore select a different destination. Captured bases and freshly read selectors must not be conflated.

Word propagation uses destinations formed by scaling a computed quantity and adding 20 bytes. Scales include 4, 8, 16, 512, and 4,096. Later behavior also includes:

- Ordered byte stores at base plus 17 and then base plus one.
- Reading words at a computed base and base plus four, and passing base plus 12 to a call.
- Passing the literal numeric argument 100,663,296.
- A byte store at a computed base plus 28.
- Writing 8 at one base-plus-17 location and, after calls, writing 5 at that same captured base-plus-17 location.

These establish individual access widths and displacements, not a conventional aggregate layout.

### Remaining shared accesses in chronological order

The following ledger begins after the fifth clear and the secondary-output halfword stores. **Auxiliary shared storage**, **reset-related input**, and **supervisor-like output** are descriptive labels only. They do not imply disjoint storage, device roles, or privilege effects.

1. **Initial auxiliary assignment.** Auxiliary shared storage is assigned an expression whose value is zero. Calls and the extended byte/word region follow.

2. **First reset-related read.** The reset-related input is converted to a 32-bit numeric quantity. A zero byte is stored at that captured value plus 17. Calls subsequently consume the capture, and a later selector read uses twice that capture plus one as its source address. This is not a byte-selector read of the reset-related input itself.

3. **Earlier auxiliary capture.** Much later, after a word store based on a high result portion, auxiliary shared storage is read before another call group. After those calls, the captured value shifted left by five is written to a call-result-derived word destination. This use does not reload auxiliary storage.

4. **First fixed-address word read.** After further word and byte propagation, a word is read through a computed pointer and shifted left by ten. A byte at that pointer plus 17 is assigned 8. The shared word at numeric address 68 is then read for an indirect call.

5. **Second fixed-address word read.** After intervening calls, the same captured pointer-plus-17 location is assigned 5. Numeric address 68 is read again for a different indirect call. Equality with the first read is not guaranteed.

6. **Second auxiliary zero assignment.** Following additional call-separated propagation and selector writes, auxiliary shared storage is directly assigned zero again.

7. **Post-call auxiliary capture.** Five indirect calls follow that assignment. A zero word is then stored at a result-derived destination. Auxiliary shared storage is read afterward, before another group of calls. Its captured value need not be zero.

8. **Second reset-related read.** After those calls, the reset-related input is read again to select a destination at its numeric value plus 17. The stored byte is the low byte of the auxiliary capture from the preceding step. The auxiliary value is not reloaded for this store.

9. **Third reset-related read.** After further calls, the reset-related input is read a third time and captured. At that capture plus 17, the function stores the low byte of the same auxiliary capture shifted right by 22.

10. **Delayed use of the third reset-related capture.** More calls intervene. A word is then read at 64 times the third reset-related capture. There is **no fresh reset-related read at this word access**. The loaded word is written to an address formed by multiplying that word by four and adding 20.

11. **Fresh auxiliary read for scaling.** Auxiliary shared storage is read again, separately from its preceding capture. Its value scaled by 33,554,432 supplies a destination base. Following calls, the word loaded in the preceding step is stored at that base plus 20.

12. **Third fixed-address word read.** After further selector writes and calls, numeric address 68 is read a third time. That word is stored at eight times a newly returned quantity plus 20.

13. **Following computed-address read displaced by 68.** The returned quantity from the preceding step is masked to its low 30 bits and shifted right by 20, yielding a captured index. After calls, a word is read at that index plus 68 and copied to another result-derived word destination. This is a computed-address read, not necessarily another read of numeric address 68.

14. **Supervisor-like assignment.** Later, an unsigned 32-bit call result shifted right by 18 is assigned to the supervisor-like output. Calls consume the captured shifted value afterward. No processor privilege transition is established.

This ledger specifies direct accesses. Calls and computed-address accesses between its entries may themselves modify aliased shared storage.

### Terminal repeating behavior

Before the loop, a selector byte is read from numeric address one. A byte containing the low eight bits of a call result shifted left by two is stored at the selector plus 17.

Each loop iteration then has:

- A group of five indirect calls, beginning with the current shifted result and the preceding selector shifted left by 18.
- A fresh selector-byte read from numeric address one.
- A byte store at that selector plus 17.
- Another group of five indirect calls, whose final result shifted left by two supplies the next iteration’s carried call input.

The first loop-body store uses the low byte of the initial carried 32-bit quantity shifted right by 22. The quantity supplying this particular stored value is then set to zero. All later loop-body byte stores therefore contain zero, although each destination still comes from a fresh selector read.

No loop condition or normal exit is displayed.

## Side effects

Direct effects comprise the ordered byte, halfword, word, and shared-location writes described above. Indirect dependencies may add arbitrary effects not constrained by the available evidence.

No disjointness is established among argument-derived destinations, call-derived destinations, low numeric addresses, shared locations, and dependency-accessed storage. Overlapping shared-symbol warnings further prevent treating descriptive labels as independent objects.

No explicit allocation, release, or ownership-transfer operation is identifiable. Dependency ownership and lifetime behavior remain **documented_only**: passing an address does not establish whether a callee retains it, releases storage, or preserves its contents.

There is no displayed validation, status-based recovery, rollback, or restoration. An inaccessible address, invalid target, nonreturning call, or external interruption can prevent downstream behavior. Earlier completed effects are not visibly undone.

Atomicity, synchronization, reentrancy, and cross-thread visibility guarantees are unknown. The contract describes represented order, not an independently established hardware memory-order model.

## Dependencies

The supplied identity map establishes only F-95bcd45c88ca. It provides no opaque function IDs for outgoing targets. All outgoing dependencies therefore remain **documented_only unresolved indirect dependencies**; no identities or equivalences between call sites are invented.

Displayed interactions include zero through four explicit argument positions, ignored results, 32-bit results, split 64-bit results, and secondary machine outputs.

Unknown contracts include actual argument counts, register preservation, shared-state preservation, address retention, ownership, blocking, exceptions, and normal return. Every downstream requirement is conditional on preceding dependencies returning and accesses completing.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial values and order.** With fourth input 0xBEEF and additional signed halfword input 3, the first two direct stores contain 0xBEEF at twice the third input’s numeric address, then 0x0060 at the original address. Four calls precede both stores.

2. **Distinct shared-source reads.** If the three shared-source reads produce 1, 2, and 3, the six zero-store destinations are, in order: 192; 64; 1,048,576; 524,288; 1,048,576; 524,288. A single captured value would not preserve this trace.

3. **Repeated writes.** The initial address scaled by 128 receives four fourth-input stores followed by four zero stores. One final zero store is not an equivalent access trace.

4. **Five clears.** Successful traversal includes all five direct clear-target assignments at their specified milestones. No criterion may assume the target remains zero between them.

5. **Reset-related captures.** If the second and third reset-related reads produce 100 and 200, their byte destinations are 117 and 217. The later scaled word read uses address 12,800, even if a dependency subsequently changes the reset-related input.

6. **Auxiliary value after calls.** If the post-second-clear auxiliary capture produces 0x004000AB, the associated byte stores contain 0xAB and 0x01. A later fresh auxiliary read may produce a different scaling input.

7. **Fixed versus displaced reads.** If the two earlier reads at numeric address 68 produce different words, the respective calls receive those different observations. If the later extracted index is 5, the subsequent computed-address word read is at 73, not 68.

8. **Byte selectors.** A selector byte of 7 selects address 24; 255 selects address 272. A later selector change can redirect a corresponding clear.

9. **Bounded shifts.** An unsigned 32-bit result shifted right by 18 is at most 16,383. Shifting that captured result right by another 19 yields zero.

10. **Nontermination and partial effects.** If calls and accesses continue successfully, execution never returns. If a later dependency stops returning, earlier completed effects remain part of the trace; no rollback is specified.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered function boundary and omitted unreachable regions.
- Full calling convention and secondary-output mechanism.
- Every indirect dependency’s identity and behavior.
- Signed shifts, overflow, and address conversion or wrapping.
- Widths and conversion signedness of incompletely typed shared views.
- Shared-storage alias relationships.
- Byte order, alignment, mapping, and access-fault behavior.
- Ordinary-memory versus externally observable access semantics.
- Concurrency, external interruption, and application-level valid inputs.

Neither low-address accesses nor nontermination is explained away as a representation error or presumed hardware convention.

## Evidence

**Established static evidence:** the supplied representation displays the explicit input widths, additional incoming state, ordered calls and stores, three separate shared-source reads, five direct clear-target assignments, distinct auxiliary and reset-related captures, three fixed-address word reads at numeric address 68, a subsequent computed-address read displaced by 68, and an unconditional terminal loop.

**Inferred intent:** initialization or control sequencing. This is not an acceptance requirement.

**Unavailable evidence:** authoritative dependency contracts, independently verified calling conventions and layouts, instruction-level confirmation, and execution traces.

No runtime tests have been performed. All acceptance examples are consequences of the supplied static representation under their stated conditions.
