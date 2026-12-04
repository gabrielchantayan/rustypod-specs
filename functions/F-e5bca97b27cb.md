<!-- Trusted provenance: F-e5bca97b27cb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e5bca97b27cb

## Purpose

F-e5bca97b27cb performs an ordered sequence of indirect calls, shared-state observations, and mixed-width memory writes, then enters an unconditional repeating call-and-write cycle. The supplied static representation contains no normal return from that cycle.

Its established output is an execution trace of calls and memory accesses, not a returned result. Initialization, device programming, and processing an encoded operation stream are possible interpretations, but none is established as the function’s intended service.

This contract distinguishes:

- **Established static evidence:** visible operations, widths, ordering, and data dependencies.
- **Inferred intent:** possible explanations, not acceptance requirements.
- **documented_only:** behavior unresolved by the supplied material.

All described continuation is conditional on reached dependencies returning and reached memory accesses succeeding.

## Interface

### Explicit inputs

| Position | Visible representation | Established use |
|---|---|---|
| First | 32-bit quantity | No explicit consumption is visible. |
| Second | 32-bit quantity | No explicit consumption is visible. |
| Third | Address represented as a pointer to 16-bit storage | Used numerically in shifts, address multiplication, call arguments, and halfword stores. |
| Fourth | 16-bit quantity | Supplies several initial halfword-store values. |

The apparent nonuse of the first two inputs does not establish a complete executable-level interface. The third input is not established as an ordinary array pointer: addresses are obtained by multiplying its numeric representation, not merely by indexing adjacent elements. No size or capacity accompanies it.

Execution additionally depends on incoming control-address state, another incoming register value, shared storage, ordinary and secondary call results, and contents at computed memory addresses. Their entry requirements are **documented_only**.

### Outputs, ownership, and completion

There is no declared return value, visible successful-return path, or status-reporting protocol.

Observable outputs include indirect-call argument patterns, memory writes, shared-state transitions, and dependency effects. No identifiable allocation, release, or ownership-transfer operation is established locally. This does not imply that dependencies preserve memory or perform no lifetime management.

The caller must provide an execution environment supporting every reached indirect transfer and memory access, including low numeric addresses if execution reaches them. The visible function does not check these prerequisites.

### Widths and descriptive notation

Bytes, halfwords, working words, and addresses are respectively 8, 16, 32, and 32 bits in the representation. Some call results are 64 bits, with independently consumed lower and upper 32-bit halves. This split does not establish memory endianness.

A narrow store retains only its destination-width low bits. Unsigned 32-bit arithmetic is modulo \(2^{32}\). Expressions recovered with signed 32-bit intermediates have unresolved overflow and signed-left-shift semantics; their machine-level interpretation is **documented_only**.

The following are descriptive labels, not dependency identities or original storage names:

- **P:** numeric representation of the third input.
- **V:** fourth input.
- **Scale word:** shared storage observed as a 32-bit value immediately after the initial halfword cluster.
- **Clear word:** shared storage repeatedly assigned zero during the earlier phases.
- **Auxiliary word:** shared storage explicitly zeroed and separately sampled later.
- **Shared base:** another shared location whose observed contents are converted to a 32-bit address-like value. Its underlying storage width is not independently established.
- **Reduced-result location:** shared storage receiving a logically shifted call result.

These labels do not imply disjoint storage. Reported overlapping global storage and computed-address aliasing prevent that assumption.

All address formulas below are numeric byte addresses. Multiplication by 64 means scaling the address bit pattern, not advancing 64 halfword elements.

## Behavior

### Ordering and observation model

The visible path is predominantly linear until its final unconditional loop. No input-validation branch or local early-return path is shown.

Reads and writes are separate events, even when their addresses coincide. A final memory image is insufficient to describe behavior: intervening calls, aliasing accesses, or externally changing storage may distinguish repeated observations and writes.

Every call is a possible state-changing boundary. A captured value remains the value already observed; a later read is not replaceable with that capture without an additional stability guarantee. The supplied material provides no such guarantee.

The displayed sequencing establishes ordering between separate operations. It does not fully resolve evaluation order among independent reads within one expression.

### Entry calls and initial halfword writes

Eleven indirect calls occur first. The first result, shifted left by two, supplies the displayed argument of the second call. After three more calls, the sixth result similarly supplies the seventh call’s argument. Four further calls complete this sequence.

Two pairs of calls follow. The first pair begins with arguments derived from twice P and sixteen times an implicit incoming register value. The second pair begins with two displayed arguments both derived from twice P. Calls without displayed arguments are not established to receive zero-valued machine argument registers.

The first direct-store cluster contains:

1. A 16-bit store of V at twice P.
2. A 16-bit store at P of the truncated value P shifted left by 15.
3. Eight alternating pairs of halfword stores at 128 times P and 64 times P.

The pair values are:

| Pair | At 128 times P | At 64 times P |
|---|---|---|
| First | V | Low 16 bits of P shifted left by 15 |
| Second through fourth | V | Low 16 bits of P shifted left by 7 |
| Fifth through eighth | Zero | Low 16 bits of P shifted left by 7 |

After narrowing, the shift by 15 produces either zero or 0x8000, depending only on P’s lowest bit.

### Three scale-word observations

After that cluster, the scale word is read **three separate times before the first clearing store**:

1. The first observation is captured for the final four destinations.
2. The second observation supplies a destination scaled by 32.
3. The third observation supplies the first destination, scaled by 64.

The resulting six zero-valued halfword stores occur in this order:

| Store | Destination |
|---|---|
| First | Third observation times 64 |
| Second | Second observation times 32 |
| Third | First observation times 1,048,576 |
| Fourth | First observation times 524,288 |
| Fifth | First observation times 1,048,576 |
| Sixth | First observation times 524,288 |

There is no intervening call within these observations and stores, but that alone does not establish stable read values. The contract preserves all three read events. One common value for all destinations requires an additional stability premise.

The clear word is then assigned zero.

### Intermediate call and halfword-programming phases

Several call groups follow, with further explicit clears of the clear word. Displayed argument relationships include four zeros, two zeros, a result shifted left by eight alongside its original value, and a result repeated in two argument positions.

Later groups split 64-bit results. Upper halves feed shifts by 2, 16, and 19; lower halves are forwarded separately. Other groups use shifts by 18, 21, 25, and 28. These establish data flow, not the dependencies’ arithmetic purpose.

Interspersed halfword writes use destinations including:

- Twice a derived address and the derived address itself.
- A derived address plus its low 24 bits logically shifted right by 14.
- A derived address multiplied by 256.
- That scaled address plus a returned offset.

Several bases are formed by shifting 32-bit quantities left by 16. Under a 32-bit bit-pattern interpretation, their low 16 bits are zero. Further shifts followed by halfword narrowing can therefore produce zero; the write events remain required.

One stored value is formed by retaining 30 bits, logically shifting right by 20, then shifting left by 15 and narrowing to 16 bits. Only one bit of the extracted field survives.

Additional halfword groups use masked or right-shifted bases and large power-of-two scaling. Some repeat the same destination pair twice.

### Literal low-address clearing

A subsequent phase initializes working quantities to zero and makes multiple calls with zero-valued displayed arguments. Twelve following zero-valued halfword stores consequently target numeric address zero.

This is a literal consequence of the displayed values, conditional on the recovered arithmetic. It does not establish that address zero is writable. No local recovery is visible if an access faults.

Later calls supply ordinary or secondary-result address values for:

- One zero-valued halfword pair at twice an obtained address and at that address.
- Four further groups, with two pairs in each of the first three groups and one pair in the fourth.

No address validation is shown. The auxiliary word is then explicitly assigned zero. Its later reads are nevertheless independent observations.

### Byte-directed updates and word fields

A large subsequent region alternates call groups with byte and word accesses.

A recurring byte-directed operation reads an unsigned byte from a computed address and uses that byte’s numeric value as the destination base for a byte store at offset 17. Such destinations range from numeric address 17 through 272 inclusive. The selection read is not a full-width pointer load.

Written values include zero, low bytes of shifted results, low bytes of loaded words, and extracted high-bit fields. Other byte stores use full-width bases directly and are not subject to this small-address range.

Word accesses frequently occur at scaled bases plus 20, including four times a result plus 20 and sixteen times a result plus 20. Values include zero, captured results, scaled addresses, and independently loaded words. These accesses do not establish one ordinary object layout.

Some regions are read as successive 32-bit words: one supplies an address-like value and the next supplies data. An address twelve bytes beyond the region start is passed to dependencies. No complete region size, terminator, or ownership rule is established.

Direct byte stores also occur at offsets 1, 17, and 28 from selected bases.

### Ordered shared-base and auxiliary-word observations

The shared base is first sampled in the earlier byte-update region. That captured observation supplies a destination base for a zero byte store at offset 17 and arguments to subsequent calls, including a left shift by two. After further calls, an unsigned byte is read at twice that captured base plus one; that byte selects another offset-17 zero store. This selection read is not another shared-base read.

Later, after a computed word-field store, the auxiliary word is sampled before another call sequence. Its captured value is retained across that sequence and shifted left by five for a subsequent 32-bit store at four times a later call result plus 20. That store does not obtain its value by rereading the auxiliary word.

Much later, the auxiliary word is explicitly cleared again. The following ordering is material:

1. Several indirect calls occur.
2. A zero word is stored at four times a call result plus 20.
3. The auxiliary word is sampled afresh.
4. Another call group occurs.
5. The shared base is read afresh to select the destination of a byte store at offset 17.

That byte store contains the low byte of the captured auxiliary-word observation. The capture also supplies later call arguments shifted left by two and logically right by six. Neither the earlier clear nor this capture establishes the auxiliary word’s current contents after those calls.

After further calls, the shared base is sampled again. This latest captured base selects a byte store at offset 17 containing the low byte of the captured auxiliary value logically shifted right by 22.

The latest base capture has an additional use after another call group: a 32-bit word is read at **64 times that captured base**. Denote the loaded word by W. The function then:

- Stores W at four times W plus 20.
- Samples the auxiliary word yet again and captures that observation multiplied by 33,554,432 as a destination base.
- Executes another call group.
- Stores W at that captured destination base plus 20.

The last auxiliary-word observation is neither the earlier capture nor an assumed zero. The later store retains the captured scaled destination even if calls subsequently modify shared storage.

### Fixed-address word observations

At a selected full-width base, the function reads a word and derives a shifted argument, then writes byte value 8 at base offset 17. **After that byte write**, a 32-bit word is read at numeric address 68 and supplied as a call argument.

Following intervening calls, byte value 5 is written at the same base offset 17. A **second, separate** word read at address 68 supplies another call argument. The two reads may differ because calls and potentially aliasing writes intervene.

Later, after the shared-state sequence above and additional byte updates, a call supplies a 32-bit quantity T:

- A third word observation at numeric address 68 supplies the value stored at eight times T plus 20.
- A field E is extracted from T by retaining its low 30 bits and logically shifting right by 20. E ranges from 0 through 1,023.
- After another call group, a word is read at numeric address E plus 68 and stored at four times a later result plus 20.

The computed source therefore ranges from 68 through 1,091 and need not be word-aligned. It is a distinct read even when E is zero and its address equals 68.

No constant value is established for address 68. None of these reads may be merged across intervening calls or potentially aliasing stores without additional guarantees.

### Reduced results and final word updates

A later 32-bit call result is logically shifted right by 18 and assigned to the reduced-result location. The captured reduced value lies between zero and 16,383 and is forwarded to calls. Its subsequent logical right shift by 19 is necessarily zero.

Another result undergoes the same reduction later. These are separate result captures.

Further word-field writes store captured byte values, explicit zero, and scaled call results before the terminal phase. No normal completion follows them.

### Terminal repeating phase

Immediately before the loop, a call result is shifted left by two to form a 32-bit quantity. An unsigned byte is read at numeric address 1, and the low byte of the derived quantity is written at that byte’s value plus 17. The derived quantity is also captured for the first loop iteration.

Each iteration contains two call groups, each comprising five displayed indirect calls, separated by a byte-directed write:

- The first group begins with the current derived quantity and the previously captured selection byte shifted left by 18.
- Address 1 is then read again.
- The newly observed byte selects an offset-17 destination.
- The stored byte is the low eight bits of the retained quantity logically shifted right by 22.
- The second group begins with an intermediate result shifted left by two and ultimately supplies the next derived quantity, also shifted left by two.
- The retained quantity is replaced with zero.

Consequently, the first loop-body store can be nonzero; subsequent stores through this path contain zero. The initial pre-loop store has a different value construction.

The selection byte supplied to the first call group can differ from the byte subsequently selecting the write destination. Calls and other effects may change address 1. The loop repeats unconditionally if execution continues.

## Side effects

Direct effects include 8-, 16-, and 32-bit stores at computed addresses, repeated observations of shared storage, and explicit shared-state assignments.

No visible local mechanism provides bounds checks, null checks, rollback, synchronization, error translation, timeout, cancellation, or termination of the final loop.

Computed stores may overlap shared locations, fixed-address word sources, byte-selection sources, or one another. No preservation assumption follows from descriptive storage labels.

Fault handling, atomicity, interrupt interaction, hardware ordering, and memory-mapped-device semantics are **documented_only**. Source-level sequencing does not establish those platform properties. A dependency may also prevent further execution by faulting, not returning, or transferring control elsewhere.

## Dependencies

F-e5bca97b27cb is the only supplied opaque function identity. The indirect targets are not independently mapped to opaque IDs; attributing them to this function or inventing identities would be unsupported.

| Dependency category | Established interaction | Unresolved contract |
|---|---|---|
| Initial indirect target | Located using incoming control-address state | Identity, valid entry context, calling convention |
| Subsequent indirect targets | Called in an ordered sequence with displayed argument relationships | Meaning, side effects, termination |
| Result-producing targets | Supply 32-bit or split 64-bit results | Result validity and interpretation |
| Secondary-result state | Supplies additional address-like or argument values | Register conventions and preservation |
| Shared and fixed-address storage | Repeatedly read or written | Ownership, overlap, concurrency, accessibility |

No dependency is assumed to preserve globals, retain or release pointers, preserve pointed-to contents, or avoid allocation.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial propagation.** For P = 0x1000 and V = 0x1234, the first two direct writes are 0x1234 at 0x2000 and zero at 0x1000, if preceding calls permit continuation.

2. **Repeated writes.** Under those conditions, address 0x80000 receives four writes of 0x1234 followed by four zero writes, alternating with stores at 0x40000. Reporting only the final value is insufficient.

3. **Independent scale samples.** If the first, second, and third scale-word observations yield 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. This scenario requires storage capable of producing those observations; stable ordinary memory is not implied.

4. **Byte-selected destination.** A selection read yielding 0xA0 produces an offset-17 byte-store destination of 0xB1.

5. **Auxiliary capture versus later state.** If the auxiliary-word capture preceding the left-shift-by-five store is 7, that store contains 224 under the stated arithmetic interpretation, even if a dependency subsequently changes the auxiliary word.

6. **Fresh shared-base observations.** If the two late shared-base reads yield distinct bases A and B, the low captured auxiliary byte is written at A plus 17, its shifted high field is written at B plus 17, and the subsequent word source uses 64 times B—not 64 times A.

7. **Distinct fixed-address reads.** If the address-68 observations following byte values 8 and 5 yield different words, the respective calls receive those different words. A later address-68 store source remains another observation.

8. **Computed word source.** For T = 0x00300000, E is 3, so the later word source is numeric address 71, not 68. Successful continuation requires support for that access.

9. **Terminal transition.** An initially retained loop quantity of 0x00C00000 produces first loop-body byte value 3; later iterations produce zero through that path.

10. **Access failure.** If address zero rejects halfword writes, execution may fail during literal clearing. No local recovery or successful return is established.

## Uncertainties

The following remain **documented_only**:

- Completeness of the apparent function boundary, inputs, and implicit register requirements.
- Indirect-target identities, calling conventions, and secondary-result semantics.
- Signed overflow and signed-left-shift interpretation.
- Underlying widths of incompletely typed shared storage and its complete overlap map.
- Endianness, alignment requirements, low-memory accessibility, and fault handling.
- Evaluation order of independent reads within individual expressions.
- Whether computed addresses represent ordinary memory, device registers, or recovery artifacts.
- Dependency ownership, lifetime effects, global preservation, and termination.
- Correctness of the reported exclusion of unreachable regions.

Initialization and operation-stream interpretations remain inferred intent only.

## Evidence

The supplied static representation is the sole evidence. It establishes the mixed-width accesses, ordered indirect-call groups, three initial scale-word observations, distinct fixed-address word reads, separate shared-state captures, and unconditional terminal loop described above.

Warnings concerning omitted unreachable regions and overlapping global storage limit confidence in the recovered interface and storage model. They do not establish alternative behavior.

No runtime tests, executable inspection, smoke runs, or hardware observations have been performed. Acceptance examples are conditional arithmetic and ordering consequences, not execution evidence.
