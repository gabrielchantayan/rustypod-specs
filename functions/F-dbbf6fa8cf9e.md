<!-- Trusted provenance: F-dbbf6fa8cf9e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dbbf6fa8cf9e

## Purpose

F-dbbf6fa8cf9e performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, then enters an unconditional repeating phase. Its visible output is interaction and mutation, not a returned result.

**Established static evidence:** the supplied representation exposes 8-bit, 16-bit, and 32-bit memory accesses; dependency-result forwarding; distinct reads of shared locations; repeated stores, including stores to address zero; and a terminal loop without a visible exit.

**Inferred intent:** some patterns resemble initialization or low-level state programming. No device model, register layout, reset protocol, or application purpose is established.

This contract describes the supplied representation, conditional on execution reaching each operation. It does not establish that the represented function boundary, calling convention, or signed arithmetic accurately models executable behavior.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use. |
| Second | Opaque 32-bit value | No explicit body use. |
| Third | Address represented in a 32-bit model, nominally pointing to 16-bit storage | Numeric operand for calls and computed write destinations. |
| Fourth | Opaque 16-bit pattern | Repeatedly stored during the early argument-derived write cluster. |

The third argument is not established as a conventional output buffer. Its numeric address is multiplied by factors including 2, 64, and 128. There is no associated length, bounds check, or demonstrated allocation encompassing those destinations.

The absence of explicit uses of the first two arguments does not establish their irrelevance to the actual calling convention.

### Implicit inputs

Execution also depends on:

- Incoming control state selecting the opening indirect-call target.
- An incoming byte supplying the first stored value.
- An incoming word used in an early dependency argument.
- Dependency results, including secondary outputs without established signatures.
- Shared-memory values read at specific, distinct points.

These are unresolved machine-interface requirements, not additional well-defined application parameters.

### Outputs, errors, and preconditions

There is no specified return value. The displayed normal path reaches an unconditional loop rather than returning.

No error code, validation failure, rollback, or exception translation is visible. Calls may fail, terminate, trap, or never return; memory accesses may fault according to the environment.

Executing a described prefix requires valid executable call targets and permitted memory accesses. The function does not visibly validate address ranges, alignment, arithmetic overflow, object bounds, low-address mappings, or dependency outputs.

## Behavior

### Widths, arithmetic, and observation

Access order means order exposed by the static representation. It does not establish hardware transaction order, atomicity, synchronization, or cross-thread visibility.

Byte, halfword, and word stores retain 8, 16, and 32 bits respectively. Narrowing specifies stored bit patterns, not validated signed quantities. Represented 64-bit dependency results are sometimes separated into low and high 32-bit halves.

Addresses are represented in a 32-bit domain. Numerous calculations use signed multiplication or signed left shifts. Their overflow and invalid-shift semantics remain **documented_only**. Arithmetic examples below are conditional on the stated interpretation, not unbounded-integer calculations.

For unsigned operands:

- Masking to 24 bits and shifting right by 14 yields 0–1023.
- Masking to 30 bits and shifting right by 20 yields 0–1023.
- Logical right shift by 18 yields 0–16383.
- Right shift by 22 followed by byte narrowing retains bits 22–29.

None of these ranges establishes pointer validity.

### Opening calls and argument-derived writes

The opening indirect call depends on incoming control state. Its represented word result, shifted left by three, selects the destination of a byte store supplied by an unspecified incoming byte.

A long call sequence follows. The opening result shifted left by 14 is forwarded in two argument positions. Later groups repeatedly forward a result shifted left by two, with intervening calls having no explicit arguments. Absence of explicit arguments does not establish a zero-argument machine interface or absence of effects.

Before the early writes, calls receive doubled forms of the third argument and a shifted incoming word.

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern. The uninterrupted halfword-write cluster has this order:

1. V is written at 2P, then the low 16 bits of P shifted left by 15 are written at P.
2. V is written at 128P, followed by that same shift-by-15 halfword at 64P.
3. Three further pairs write V at 128P and the low 16 bits of P shifted left by seven at 64P.
4. Four final pairs write zero at 128P and that shift-by-seven halfword at 64P.

Thus 128P receives four writes of V followed by four zero writes. Repeated accesses remain part of the contract even if their values agree or their destinations alias.

Under defined low-bit shift semantics, the shift-by-15 halfword is either zero or 32768 according to P’s least significant bit.

### Three shared-word reads before clearing

The next clearing cluster depends on **three separate reads** of one shared word. All three precede the first clearing store; no intervening dependency call is displayed.

| Read order | Captured use |
|---|---|
| First | Retained for the later alternating large-scale destinations. |
| Second | Determines the destination scaled by 32. |
| Third | Determines the initial destination scaled by 64. |

The zero-valued halfword stores occur at:

- 64 times the third observed value.
- 32 times the second observed value.
- 1,048,576 times the first observed value.
- 524,288 times the first observed value.
- The preceding two first-value-derived destinations again, in that order.

The three reads must not be merged into one observation. Their values are not guaranteed to agree, even though no call intervenes. After capture, the first value supplies all four large-scale destinations; those destinations do not require fresh shared-word reads.

### Five reset-associated zero writes

The reset-associated shared location receives **five explicit zero assignments**, distinguished below by occurrence rather than by inferred purpose.

| Occurrence | Position and intervening activity |
|---|---|
| First | Immediately after the six shared-word-derived clearing stores. |
| Second | After four calls: a four-zero-argument call, a call without explicit arguments, a two-zero-argument call, and another call without explicit arguments. |
| Third | After eight further calls, including forwarding a result shifted left by eight and forwarding later results alongside zero arguments. It precedes the long dependency-derived halfword-programming region. |
| Fourth | After that programming region and its trailing clearing stores, including two alternating pairs at destinations scaled by 8,388,608 and 4,194,304 from a captured operand. |
| Fifth | After fourteen calls following the fourth assignment and then twelve zero-valued halfword stores whose displayed destinations all reduce to address zero. |

These assignments are separate events. Calls between them may observe or modify shared storage. Computed writes may also alias it. No assignment guarantees that the location remains zero until the next explicit assignment.

### Dependency-derived halfword programming

The region between the third and fourth reset-associated assignments combines calls, result splitting, and computed halfword writes.

High 32-bit halves of represented 64-bit results frequently supply bases through left shifts by 16. Address families include:

- Twice a captured base.
- The base itself.
- The base plus its low-24-bit masked value shifted right by 14.
- The base multiplied by 256.
- A dependency-returned word added to that multiplied base.

These are arithmetic address families, not established fields within one object.

Several groups write twice the base, write the masked-offset destination, and write twice the base again. Other groups capture a narrowed value before calls, then store it afterward at a destination incorporating a newly returned word. Captured values must be distinguished from later memory observations.

Some stored values become zero under 32-bit bit-vector arithmetic because a base shifted left by 16 has zero low 16 bits. This does not eliminate the observable stores.

Following the fifth reset-associated zero assignment, calls produce another base and several secondary address outputs. The function performs additional zero halfword writes at those bases and their doubled numeric addresses. The secondary-output signatures and validity remain unresolved.

### Scratch-associated access sequence

The scratch-associated shared location has five distinct explicit accesses relevant to this contract:

1. **Initial zero-valued assignment.** After the secondary-output clearing groups, it receives an expression whose displayed operand is zero. This is an explicit zero assignment, not merely an inferred initial state.
2. **First later read.** After extensive intervening calls and memory accesses, it is read following a dependency-result-derived word store. The observed value is captured. Seven calls intervene before its shift-by-five form is written to another dependency-derived word destination.
3. **Second explicit clear.** Much later, after record-like accesses and selector-based byte writes, the location is assigned literal zero again.
4. **Read following that clear.** Five calls and a zero word store occur before a fresh scratch read. This value is captured for later byte writes and call arguments.
5. **Further reread.** Additional calls, two reset-associated selector/base reads, and intervening byte and word operations occur before another fresh scratch read. This new observation, multiplied by 33,554,432, determines a later word-store destination with an added offset of 20. Five calls intervene between capture of that destination operand and the store.

The first captured scratch value is not refreshed by subsequent calls. Likewise, the value captured after the second clear remains the operand for its later uses; the further scratch read is a separate observation used for a different destination.

Neither clear guarantees a subsequent zero observation. Dependencies, aliasing writes, or external interference may change the location.

### Byte-selected writes and three reset-associated base reads

Many later operations read an unsigned byte from a computed address, add 17 to its value, and write one byte at the resulting address. These destinations range from 17 through 272 inclusive.

Selector-read addresses vary, including scales of 2, 4, 16, 64, 128, 1024, and larger factors. The source does not establish one uniform record layout. Calls separate many selector reads, so a later read at the same address need not reproduce an earlier selector.

A separately named reset-associated selector/base location is read **three times**. It must not be conflated with the five zero assignments described above; their possible storage overlap is unresolved.

1. **First read, during the long selector-processing region.** Its value is captured as an unsigned word and used for a zero byte store at captured value plus 17. Subsequent calls and selector operations use that captured operand, including a selector read at twice it plus one. Those uses are not additional reads of the named shared location.
2. **Second read, after the second scratch clear and its following scratch read.** Five calls after the scratch capture, this fresh reset-associated value selects a byte-store destination by direct addition of 17. The stored byte is the low eight bits of the captured scratch value.
3. **Third read.** Nine calls after the second read, the location is read again and captured. At this new value plus 17, the function stores the byte obtained by logically shifting the same captured scratch word right by 22. After five more calls, the third reset-associated observation, multiplied by 64, supplies a word-read address.

That loaded word is written at four times its own value plus 20. The further scratch reread described above then captures a separate destination operand.

These three named-location reads are not all unsigned-byte selector reads. Their original storage width is not independently established, and the 17–272 destination bound must not be applied to their direct base-plus-17 stores.

### Word updates and limited layouts

The later regions contain 32-bit stores at computed addresses with an added offset of 20. Scales include 4, 8, 16, 512, and larger factors. Written values include zero, captured words, scaled results, and independently loaded words.

Limited record-like evidence includes:

- A 32-bit read at a computed base.
- Another 32-bit read at base plus four.
- Passing base plus twelve to dependencies.

This establishes those accesses, not a complete structure, allocation size, or ownership model.

Other explicit byte writes include offsets 17 and one from computed bases, and a byte write at a computed address plus 28. One location at a captured base plus 17 receives 8 and later 5, with calls intervening. Those are separate writes, not one final-state assignment.

### Fixed address 68 and an independent transformed-address read

There are **three separate 32-bit reads at fixed address 68**:

1. After a computed word read and the byte write of 8, the first fixed-address observation is supplied to a call alongside a captured scaled word.
2. Four further calls occur; after the byte write of 5, a second fresh observation at address 68 supplies an argument to the next call.
3. Much later, after extensive additional calls and memory operations, a third observation at address 68 supplies a word store at eight times a newly returned word plus 20.

After the third read, the newly returned word is independently masked to 30 bits and shifted right by 20. Five calls intervene before a word is read at **that transformed dependency result plus 68** and forwarded into another word store.

This latter address ranges from 68 through 1091 under the displayed unsigned arithmetic. It is not established as derived from the contents previously read at fixed address 68. It may happen to equal 68, but that does not merge the read events or create the unsupported dependency.

### Supervisor-associated update and terminal repetition

A dependency-produced unsigned word shifted right by 18 is assigned to a supervisor-associated shared location. The assigned represented value is 0–16383. Calls immediately follow; its lasting value is not guaranteed.

Before the terminal loop, a dependency result shifted left by two is captured. The function reads a selector at address one and stores the captured word’s low byte at selector plus 17.

Each loop iteration then:

- Performs five calls before freshly reading the selector at address one.
- Writes the low byte of a carried unsigned word shifted right by 22 at the newly selected address plus 17.
- Performs five further calls, refreshes the word supplied to the next iteration’s leading call, and sets the carried store operand to zero.

The first loop-body byte write can therefore reflect the initial shifted result; the corresponding writes in later iterations are zero on the displayed local dataflow. The selector is reread, so destinations may change.

There is no visible exit. Continued iteration requires calls to return and accesses to succeed.

## Side effects

Supported effects are ordered indirect-call interactions, computed-address reads, byte/halfword/word writes, named shared-state accesses, and potentially unbounded execution.

There is no established transaction, rollback, synchronization, idempotence, or concurrency-safety guarantee. Repeated stores and fresh shared reads must not be reduced to final memory contents.

No explicit allocation or release operation is identifiable. This does not constrain dependencies: they may allocate, release, retain passed addresses, or modify shared state. No ownership transfer, preservation, or lifetime guarantee follows from passing the third argument or computed addresses.

## Dependencies

No dependency has a supplied opaque function ID. This contract therefore assigns no invented function identities and exposes no private dependency names.

All indirect dependency contracts are **documented_only**:

- The opening target depends on incoming control state.
- Later targets are computed.
- Results are represented as 32-bit words, 64-bit values, or secondary outputs.
- Some results become arithmetic operands or addresses.
- Calling conventions, memory effects, global effects, ownership, errors, and termination remain unknown.

Repeated argument patterns do not prove repeated callee identity. No dependency is assumed to preserve globals or manage memory on this function’s behalf.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Distinct clearing observations.** If the three initial shared-word reads yield 1, 2, and 3, with valid arithmetic and writable destinations, the six zero halfword stores target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288 in that order.

2. **Early truncation.** With P equal to 2, defined shift arithmetic gives zero for the shift-by-15 halfword and 256 for the shift-by-seven halfword. V is not transformed.

3. **Repeated accesses.** With distinct valid early destinations, 128P receives four V writes followed by four zero writes. Reporting only final zero does not satisfy the access-order contract.

4. **Scratch interference.** If a dependency changes scratch storage after its second clear but before the following read, that read may capture the changed value. Later byte writes use the captured value even if scratch subsequently changes again.

5. **Fresh reset-associated base.** If the second and third selector/base reads yield 100 and 200, their direct byte destinations are 117 and 217. The later scale-by-64 word-read address uses 200, giving 12800 under valid arithmetic.

6. **Independent fixed-address observations.** If address 68 changes between its first and second reads, the two calls may receive different words. A transformed dependency result of 3 makes the later independent word-read address 71, regardless of the contents observed at address 68.

7. **Unsigned selector.** A byte selector of 255 selects destination 272, not address 16.

8. **Zero-address failure.** If address zero is unwritable, reaching the literal-zero clearing cluster may fault. No documented error return replaces the access.

9. **Loop transition.** If two iterations complete, the first loop-body write may be nonzero; the corresponding second-iteration write is zero. Both require fresh selector reads.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented function boundary, signature, and implicit inputs.
- Dependency identities and contracts.
- Signed-overflow, signed-shift, and pointer-arithmetic semantics.
- Endianness, alignment, fault behavior, and low-address mappings.
- Exact widths and overlap of named shared locations.
- Allocation validity, address retention, and ownership.
- Reentrancy, external interference, and ultimate shared-state values.
- Behavior of omitted material reported as unreachable.

These unknowns do not erase established distinctions between separate reads, captured operands, intervening calls, and repeated writes.

## Evidence

This contract is based solely on the supplied static representation, not on the prior draft or feedback as behavioral authority.

Evidence includes explicit argument and access widths, three shared-word reads before clearing, five reset-associated zero assignments, the scratch access sequence, three separate reset-associated selector/base reads, three fixed-address word reads at 68, the independent transformed-result-plus-68 read, and the terminal unconditional loop.

Application intent remains inferred. No runtime execution, smoke run, or runtime tests have been performed.
