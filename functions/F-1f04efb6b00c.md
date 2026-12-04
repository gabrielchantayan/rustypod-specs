<!-- Trusted provenance: F-1f04efb6b00c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1f04efb6b00c

## Purpose

F-1f04efb6b00c performs an extended sequence of indirect calls, reads shared and computed storage, issues byte, halfword, and word writes, and eventually enters an unconditional repeating call-and-write region.

**Established static evidence:** Its behavior depends on the four represented arguments, additional incoming machine state, dependency results, shared storage, and memory at computed addresses. The final region has no represented normal exit.

**Inferred intent:** Some phases resemble initialization followed by persistent servicing. No particular device, protocol, or service is established. Labels attached to shared storage do not establish reset or processor-service semantics.

This is a static behavioral contract, conditional on the accuracy of the supplied representation. It does not promise safe invocation, successful initialization, termination, or recoverable errors.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit reference in the body. |
| Second | Opaque 32-bit value | No explicit reference in the body. |
| Third | Pointer to 16-bit storage, used through 32-bit address arithmetic | Its numeric address participates in calls and computed halfword destinations. |
| Fourth | Opaque 16-bit value | Supplies early halfword writes. |

The third argument is not established as an array or conventional output buffer. Its address is scaled into other addresses. Having valid storage only at the supplied pointer does not satisfy the function’s access requirements.

The first two arguments are explicitly unreferenced, not proven irrelevant: unresolved dependencies may observe incoming argument state.

### Additional inputs and outputs

Additional inputs include an incoming control-state value, an incoming byte, another incoming 32-bit value, indirect-call results, supplementary call-produced machine-state outputs, shared storage, and computed-address contents.

Some call results are represented as 64-bit values split into low and high 32-bit portions. Other calls supply pointer-like outputs through machine state outside the represented primary result.

No complete calling convention is established. The four explicit arguments are insufficient to define a standalone portable invocation.

There is no represented return value. If execution reaches the final loop and all subsequent calls and accesses complete, the function does not return.

### Preconditions and failure interface

Every reached indirect target and memory access must be valid in the actual environment. Requirements include low-address accesses, scaled addresses, and addresses obtained from dependency results.

No visible null, bounds, alignment, or error-result checks protect these operations. There is no represented recoverable error return or rollback.

## Behavior

### Widths, arithmetic, and notation

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Narrow writes retain the low eight or sixteen source bits. Unsigned right shifts extract bits logically.

Explicit unsigned 32-bit arithmetic discards excess high bits. Signed shifts and multiplications that exceed the represented signed range do not establish portable overflow behavior. Such cases, and conversion of resulting bit patterns into usable addresses, remain **documented_only**. Numeric examples below require representable arithmetic or an independently established machine interpretation.

For clarity, **P** means the third argument’s numeric address and **V** means the fourth argument’s 16-bit value. These are specification notation, not additional inputs.

Shared storage is described by its observed role:

- **Address seed:** supplies an early clearing phase.
- **First cleared location:** receives five explicit zero assignments.
- **Second cleared location:** receives two explicit zero assignments and has three subsequent reads.
- **Shared selector:** supplies three separated address selections.
- **Result location:** receives a later extracted call result.

These descriptions do not establish distinct, nonoverlapping storage. Widths of symbolic shared accesses are unresolved where their declarations are absent.

### Opening calls and incoming-byte writes

The first indirect target is formed from incoming control state plus 4094. A long fixed call sequence follows. Many results are shifted left by two before another call receives them.

Two byte writes interrupt this sequence. Each writes the same incoming byte to an address formed by shifting a preceding result left by three. After each write, a subsequent call receives two equal arguments formed by shifting that result left by fourteen.

These are issued memory writes, not established buffer initialization. Intervening calls may change memory or machine state; no dependency preservation contract is supplied.

### Argument-derived halfword phase

Two call preparations use twice P. One also uses another incoming value shifted left by four; the other supplies twice P in both represented argument positions.

The ensuing ordered halfword writes are:

- V at twice P, followed by the low sixteen bits of P shifted left by fifteen at P.
- Four alternating pairs at 128 times P and 64 times P. The first destination receives V. The second receives the preceding shifted value in the first pair, then the low sixteen bits of P shifted left by seven in the remaining three pairs.
- Four further alternating pairs at those destinations. The first receives zero; the second receives the low sixteen bits of P shifted left by seven.

There are eighteen writes in this phase. Repeated writes remain observable even when destinations or values coincide. For even P, the low sixteen bits of P shifted left by fifteen are zero; the represented pointer type alone does not establish alignment.

### Three seed reads and six clearing writes

The address seed is read **three separate times before the first clearing write**, in this order:

1. A value is retained for the last four clearing writes.
2. A new value forms a retained destination scaled by 32.
3. A new value forms the first destination, scaled by 64.

The six halfword zero writes then target:

- 64 times the third observed seed value.
- 32 times the second observed seed value.
- Alternately 1,048,576 times and 524,288 times the first observed seed value, twice.

No call is represented between these three reads, but equality is not guaranteed under external mutation. The first write may also overlap storage relevant to later operations; the second destination and the retained integer have already been acquired.

### Shared clears and call-derived halfword phases

The first cleared location receives five zero assignments over the subsequent prelude. Calls and substantial access phases separate them. A zero assignment does not establish that the location stays zero.

Call groups use zero arguments, retained results, shifted results, and low/high portions of paired results. No visible branch interprets a returned status as success or failure.

A substantial middle region forms bases from call-result portions shifted left by sixteen. Halfword destinations include twice a base, the base itself, the base plus an extraction from its low 24 bits, 256 times the base, and 256 times the base plus a later result.

Stored values include zero, truncated shifted bases, retained halfwords, and truncated call results. These address transformations do not establish a structure layout: twice a base is not a two-byte displacement.

Under a 32-bit bit-pattern interpretation, a base formed by shifting left by sixteen has sixteen low zero bits. Retaining sixteen bits after shifting that base left by eight or ten therefore yields zero. The writes remain required.

A later subsection derives a smaller address by extracting the base’s low 24 bits and shifting right by eight. It writes at that address and twice that address, repeats writes at the original base, and clears destinations scaled from the original base’s upper sixteen bits.

Another phase establishes zero address-forming quantities before intervening calls. It subsequently issues twelve halfword writes whose represented destinations and values are all zero. These are unguarded accesses at numeric address zero.

Further zero halfword writes use primary or supplementary call-produced pointers, including writes at each pointer’s numeric address and twice that address. Pointer validity is not established.

### Selector-mediated access region

The later region repeatedly reads unsigned selector bytes at computed addresses and writes at the selected numeric value plus 17. For these byte selectors, destinations range from 17 through 272 inclusive.

Selector source addresses include scaled retained quantities plus one, and transformations of earlier selectors. Calls separate many reads. A later read must not be replaced by an earlier captured selector.

Payloads include zero, low bytes of shifted results, low bytes of word reads, and extracted higher-order bits of retained values. A 32-bit read followed by an 8-bit write remains a word read, not a byte read.

Computed word stores often use a displacement of 20 bytes, with differing scale factors. Pointer-like subsequences also read words at displacements zero and four, pass an address twelve bytes after a base to dependencies, and access bytes at displacement 17. These forms do not establish a common object type, allocation size, or ownership model.

The representation establishes ordering across completed accesses and intervening calls. Where a single assignment contains both a source-word read and a destination-selector read, their relative evaluation order is not independently established.

### Direct byte-write transitions

Several writes are not selector-mediated and must remain distinct from the preceding pattern.

First, a retained byte is written at displacement 17 of a word-derived base, then at displacement 1 of that same base. Its source is the low byte of an earlier address quantity formed by scaling a word-derived integer by 1024. Under an established 32-bit interpretation, that byte is zero. The base itself comes from a word read at an address formed from an unsigned extraction plus 20.

After intervening calls, another retained byte is written at displacement 17, then displacement 1, of a different retained base. This base is 128 times a call result. The byte is the low eight bits of an earlier call result shifted left by three. No call occurs between either pair’s two writes.

Later, a retained base formed from another call result scaled by 128 receives:

- A direct byte write of literal 8 at displacement 17.
- A sequence of indirect calls.
- A direct byte write of literal 5 at the same displacement.

Before the write of 8, a word is read at that retained base and shifted left by ten for later call use.

A separate later operation writes the low byte of a call result scaled by four at displacement 28 from that scaled address. It precedes another selector-mediated clear.

### Shared-selector reads and second-location snapshots

The shared selector is read at three separated points:

1. During the earlier selector-clear region, its observed numeric value selects a byte-zero write at that value plus 17.
2. Much later, after the second cleared location’s second explicit clear and subsequent calls, the selector is read again. Its current value selects a write of the low byte of a retained snapshot from the second cleared location.
3. After more calls, the selector is freshly read again. That captured value selects a write containing the low byte of the same snapshot shifted right by twenty-two.

The third captured selector is then retained across further calls and determines a **word-read address equal to 64 times that captured value**. The word obtained there is written to a computed word field and retained for another later word store. No fourth shared-selector read replaces that captured address selection.

The second cleared location has three explicit reads after its first clear:

- **First snapshot:** captured before several calls and later used, shifted left by five, as a word-store value.
- **Second snapshot:** captured after the second clear, intervening calls, and a computed zero word store. This snapshot supplies the two selector-mediated byte payloads described above, as well as call arguments.
- **Third read:** performed after the word read selected by the captured shared selector and its immediate word store. This fresh shared value is multiplied by 33,554,432 to form a retained address component. After intervening calls, the retained word is stored at that component plus 20.

Thus the third read controls a later destination, not the earlier payload snapshot. Neither explicit clear licenses substituting zero for any subsequent read. Calls, overlapping writes, and external mutation may change the storage.

The shared selector’s declared storage width is not supplied. Unlike explicit unsigned-byte selector reads, these symbolic reads do not independently establish the 17-through-272 destination bound.

### Fixed-address word reads at numeric address 68

Four word-read occurrences must be distinguished:

| Occurrence | Ordering and use |
|---|---|
| First fixed read | After the direct write of 8, a word at address 68 supplies a call argument. |
| Second fixed read | After intervening calls and the direct write of 5, address 68 is read again for another call argument. |
| Third fixed read | Much later, after the shared snapshots and further calls, a fresh word at address 68 supplies a word-store value. For the associated retained call result R, the destination is eight times R plus 20. |
| Indexed read | Following additional calls, a word is read at address 68 plus an extracted index and stored at a newly computed word destination. |

The index is the low thirty bits of R shifted right by twenty, so it ranges from zero through 1023. It is a **byte-address displacement**, not a word index multiplied by four. The indexed starting address therefore ranges from 68 through 1091 and may be unaligned.

All four occurrences remain separate even when the index is zero. No call-preservation guarantee permits consolidating the fixed-address reads.

### Result assignment and final repeating behavior

A later unsigned call result is shifted right by eighteen and assigned to the result location. Its assigned value is at most 16,383. This is a shared-storage assignment, not evidence of a processor-service instruction.

Additional calls, selector reads at address one, and computed word writes precede the final loop.

Immediately before that loop, a zero address index selects the unsigned byte at address one. A call result shifted left by two supplies the low-byte payload written at the selected value plus 17.

Each iteration then has two five-call groups separated by a selector-mediated byte write:

- The first group receives the current shifted result and the most recently captured selector shifted left by eighteen.
- After that group, address one is freshly read. The resulting selector chooses the byte destination plus 17.
- On the first iteration, the payload is the low byte of the initial shifted result logically shifted right by twenty-two.
- The second group begins with the first group’s returned value shifted left by two. Its final result, shifted left by two, supplies the next iteration’s argument.
- The retained payload-control quantity becomes zero at the iteration’s end. Every subsequent loop-body byte write therefore stores zero.

The newly captured selector feeds the next iteration’s first call group. There is no represented exit condition, timeout, or loop bound.

## Side effects

Direct effects include computed 8-, 16-, and 32-bit memory writes and the shared assignments described above. Dependencies may add unspecified effects.

Required observational distinctions include:

- Repeated writes versus a single final memory value.
- Fresh reads versus retained snapshots.
- Three address-seed acquisitions versus one capture.
- Direct byte writes versus selector-mediated writes.
- Word reads versus narrowed byte payloads.
- Effects before a fault or non-returning call versus rollback.

No direct allocation, release, or ownership transfer is identifiable. Dependency arguments and results are not established as owned, borrowed, retained, or released.

Atomicity, synchronization, reentrancy, interrupt safety, and ordering imposed by the actual memory system remain unresolved.

## Dependencies

Only F-1f04efb6b00c has a verified opaque identity in the supplied dependency map.

The following opaque IDs describe unresolved dependency roles, not verified individual functions:

| ID | Observed role | Unresolved contract |
|---|---|---|
| F-dep-01 | Initial control-state-derived indirect call | Target, arguments, results, effects, termination. |
| F-dep-02 | Calls through embedded address-derived targets | Individual identities, calling conventions, memory effects. |
| F-dep-03 | Calls supplying paired results or supplementary machine-state outputs | Result layout, clobbers, pointer validity, ownership. |

These roles may overlap. No dependency is assumed to preserve globals, selectors, retained-address contents, or incoming argument state, or to allocate or release memory.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Argument propagation.** With P equal to 0x1000 and V equal to 0x1234, the argument-derived phase writes 0x1234 at 0x2000 and zero at 0x1000. At 0x80000 it issues four writes of 0x1234 followed by four zero writes, interleaved with zero writes at 0x40000.

2. **Independent seed observations.** If the three seed reads observe 1, 2, and 3 respectively, the first clearing destinations are 192 and 64. The remaining four alternate between 1,048,576 and 524,288. This requires valid destinations and representable arithmetic.

3. **Selector mutation.** If address one becomes 9 during a final-loop call group and remains 9 until the fresh read, that read directs the subsequent write to address 26. Mutation before the read may select another destination.

4. **Retained shared snapshot.** If the first snapshot of the second cleared location is 3, representable shifting yields a later word-store value of 96, regardless of subsequent changes to that shared location.

5. **Fresh shared observation.** A dependency’s write after an explicit clear affects a later read only if that value is still present when the read occurs. Other calls, overlapping writes, or external mutation may change it first.

6. **Fixed-address changes.** If the two call-argument reads at address 68 observe 7 and 11, their corresponding arguments use 7 and 11. They are not required to match. An indexed displacement of 3 later selects a word starting at address 71.

7. **Direct transition.** With a valid retained base, the literal-byte phase issues 8 at base plus 17, performs its intervening calls, then issues 5 there. A dependency may observe or alter the intermediate value; only a final value of 5 is not a sufficient trace description.

8. **Final-loop transition.** If the initial shifted result is 0x00C00000, the pre-loop write stores zero, the first loop-body write stores 3, and subsequent loop-body writes store zero.

9. **Aliasing and failure.** If P is zero and address zero is writable, all eighteen argument-derived writes still occur in order. If a reached destination instead faults, no recoverable result or rollback is established.

10. **Persistence.** If all final-loop calls return and accesses succeed, returning to the caller contradicts the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented boundary, call reconstruction, and reachability.
- Dependency identities, conventions, clobbers, lifetimes, and ownership.
- Signed-overflow behavior and address interpretation.
- Endianness, alignment requirements, and unaligned-access behavior.
- Shared-symbol declarations, widths where unspecified, and overlaps.
- Whether addresses denote ordinary storage, special registers, or inaccessible memory.
- Effects of concurrency, interrupts, exceptions, and external mutation.
- Evaluation order of multiple reads within an expression where not independently established.

These uncertainties do not justify removing visible accesses, equating independent reads, or inventing fallback behavior.

## Evidence

The evidence is the supplied static representation of F-1f04efb6b00c. Its explicit accesses and control flow support the widths, read multiplicities, retained snapshots, write transitions, and unconditional final loop documented here.

Supplied warnings about omitted unreachable regions and overlapping symbols limit interpretation; they are not independent behavioral guarantees. The prior draft and reviewer feedback are not independent evidence.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
