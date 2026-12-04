<!-- Trusted provenance: F-fd3a78b10bac; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fd3a78b10bac

## Purpose

F-fd3a78b10bac executes a finite prefix of indirect calls and computed-address memory accesses, then enters an unconditional loop. Its represented observable behavior is the sequence of calls, reads, and writes, rather than a returned result.

**Established static evidence:** accesses include 8-bit, 16-bit, and 32-bit operations, repeated shared-state assignments, separately sampled shared values, dependency-derived addresses, and a terminal loop without an exit condition.

**Inferred intent:** some stages resemble clearing or control-state publication. No device protocol, object model, initialization guarantee, or reset semantics is established.

This contract describes the supplied static representation. It does not establish that the represented function boundary, interface, or calling conventions match an executable. Unresolved matters are **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | Opaque 32-bit value | No explicit use in the body. |
| Second argument | Opaque 32-bit value | No explicit use in the body. |
| Third argument | Pointer to a signed 16-bit element | Used as a destination and as a numeric address seed. |
| Fourth argument | Opaque 16-bit value | Supplies early halfword payloads. |

Absence of explicit uses does not prove the first two arguments irrelevant to an unresolved calling convention.

The third argument is not established as a conventional buffer. Destinations include multiples of its numeric address, not merely offsets within an object. There is no supplied length, capacity, or non-aliasing guarantee.

### Implicit inputs and shared storage

Execution also depends on an entry-state call-target seed, an implicit 32-bit value, an implicit signed 16-bit value, shared storage, indirect-call results, and additional post-call values whose provenance is unresolved.

The following are documentary labels, not source identifiers:

- **Gₛ:** shared numeric seed used by the initial clearing stage.
- **G₁:** shared location receiving five explicit zero assignments.
- **G₂:** shared location receiving two explicit zero assignments and three explicit reads.
- **G₃:** shared location receiving a late right-shifted dependency result.
- **Gq:** shared selector sampled three times.

These labels distinguish represented access roles; they do not establish disjoint storage. Shared-symbol declarations and physical overlap relationships are unavailable.

### Widths, arithmetic, and completion

Byte, halfword, and word operations retain 8, 16, and 32 bits respectively. Explicit byte reads are unsigned and zero-extended when used numerically. Unsigned right shifts are logical.

Arithmetic is represented predominantly through 32-bit intermediates. Claims involving discarded upper bits or overflowing address arithmetic are conditional on a 32-bit bit-vector interpretation. Signed left shifts do not independently establish portable overflow semantics. Endianness and alignment behavior are unknown.

Represented 64-bit results are sometimes consumed as separate low and high 32-bit portions. A single semantic 64-bit return value is not established.

No normal return or explicit return value appears. Progress requires each reached call and access to complete. Failure, interruption, or a nonreturning dependency can stop progress without any represented structured error result.

## Behavior

### Entry and argument-derived halfword writes

Let **P** be the numeric third-argument address, **V** the fourth argument, and **S** the implicit signed 16-bit entry value.

Four indirect calls precede the first explicit memory write. Their visible arguments involve twice P, the implicit 32-bit value shifted left four, and a repeated doubled address. Two calls have no explicit arguments shown.

The subsequent halfword-write order is:

| Phase | Ordered writes |
|---|---|
| Initial pair | V at 2P; low 16 bits of S shifted left five at P |
| Next pair | V at 128P; the shifted-S payload at 64P |
| Three repeated pairs | V at 128P; low 16 bits of P shifted left seven at 64P |
| Four repeated pairs | Zero at 128P; the same shifted-P payload at 64P |

Repeated stores remain distinct events. These destinations may alias each other or other storage; they are not consecutive buffer elements.

### Three seed samples and initial clearing

Before the first seed-derived clearing store, Gₛ is explicitly read three times, in this order:

1. **Seed sample A** is captured for the later large-scale destinations.
2. **Seed sample B** determines the destination scaled by 32.
3. **Seed sample C** determines the destination scaled by 64.

The six zero-valued halfword stores then target, in order:

- 64 times sample C.
- 32 times sample B.
- 1,048,576 times sample A.
- 524,288 times sample A.
- 1,048,576 times sample A again.
- 524,288 times sample A again.

No call intervenes between these three represented reads. Nevertheless, treating them as equal requires a stability assumption about the storage and execution environment. The large-scale stores use captured sample A even if Gₛ changes subsequently.

### Five G₁ zero-write boundaries

There are five explicit zero assignments to G₁ along the represented finite prefix:

| Event | Relative placement |
|---|---|
| First | Immediately after the six seed-derived halfword clears |
| Second | After the initial all-zero four-argument call, a no-explicit-argument call, a two-zero-argument call, and another no-explicit-argument call |
| Third | After the next zero-argument/result-propagation stages: a result is passed both unchanged and shifted left eight, another result is passed with zeros, and a later result is repeated in a four-argument group |
| Fourth | After the dependency-derived halfword stages and their final masked-address and upper-half clearing sequence |
| Fifth | After the twelve literal-zero-address halfword stores, before the next dependency-derived destination-clearing group |

Each assignment establishes zero only at that write event. Unknown calls and computed-address accesses between these boundaries are not established to preserve G₁.

### Dependency-derived halfword stages

The middle prefix repeatedly derives an address **A** by shifting a dependency-derived 32-bit quantity left sixteen. Define the masked destination **M(A)** as A plus the logical right shift by fourteen of A masked to its low 24 bits.

Six successive address stages have these halfword effects:

| Stage | Ordered memory effects |
|---|---|
| First | Zero at 2A; zero at M(A); low half of A shifted left two at 2A; low half of A shifted left eight at A |
| Second | Zero at 2A; the preceding stage’s carried halfword at M(A); zero again at 2A; low half of A shifted left eight at A |
| Third | Low half of A at 2A; carried halfword at M(A); after intervening calls, a field-derived payload at a returned displacement plus 256A; low half of A shifted left eight at 256A |
| Fourth | Zero at 2A; carried halfword at M(A); after intervening calls, zero at a returned displacement plus 256A; low half of A shifted left ten at 256A |
| Fifth and sixth, separately | Zero at 2A; carried halfword at M(A); after intervening calls, zero at a returned displacement plus 256A; low half of A shifted left eight at 256A |

Each row uses its own newly derived A. Carried payloads come from preceding stages; they are not fresh shared-memory reads.

The third stage’s field-derived payload masks a 32-bit quantity to 30 bits, shifts right twenty, shifts left fifteen, and narrows to 16 bits. Only the lowest bit of the exposed ten-bit field survives that narrowing.

Under 32-bit bit-vector semantics, each A has zero low 16 bits. Consequently, the indicated low-half left-shift payloads are zero. This consequence does not eliminate their stores or establish that addresses are valid.

After the sixth stage, further writes use:

- Twice a destination obtained by masking the final A to 24 bits and shifting right eight, followed by that destination itself.
- Twice the final A and the final A, as two repeated pairs.
- The final A’s unsigned upper 16 bits multiplied alternately by 8,388,608 and 4,194,304, with two zeroing pairs.

The doubled-address payloads in the first two groups include the low half of the final returned displacement. The fourth G₁ zero assignment follows this sequence.

### Literal-zero and post-call destination clearing

The next call stages use explicitly zeroed quantities. Twelve subsequent halfword stores consequently have numeric address zero and zero payload under the literal represented data flow.

These are real represented accesses, not no-ops. The fifth G₁ zero assignment follows them.

Further calls then supply:

- One ordinary result-derived destination receiving zero at twice the destination and at the destination.
- Four additional post-call destinations. The first three receive two such zeroing pairs each; the fourth receives one pair.

The additional outputs are not established as ordinary return values, allocated objects, or valid pointers.

### Byte-selected and word-derived accesses

An extensive subsequent region interleaves calls with byte and word accesses.

For the explicit-byte selection shape, an unsigned byte is read, then a byte is written at the numeric address equal to that value plus seventeen. Destinations therefore range from 17 through 272 inclusive. There is no established implicit base pointer.

Selectors are read from addresses involving doubled or quadrupled state, scaling by 1,024 or 2,048, other powers of two, and offsets of one. Payloads include low bytes of word reads, shifted values, and zero. Several stages advance an address-shaped value by eight before forming the next selector address.

Clearing writes often obtain a fresh selector after unknown calls. They need not target the earlier payload destination.

Word accesses frequently use a scaled numeric value plus twenty. Scales include four, eight, sixteen, and larger powers of two. Payloads include captured selectors, shifted dependency results, derived addresses, and zero. These access shapes do not establish a uniform record layout.

Other direct byte effects include paired writes at offsets seventeen and one from derived bases, and a low-byte write at a derived base plus twenty-eight.

### Complete G₂ access sequence

The explicit G₂ events occur in this order:

1. **Earlier zero assignment.** After the post-call halfword destination clears and before the extensive byte/word region, G₂ receives an expression whose represented value is zero.

2. **First read.** During the later word-derived portion, after a computed-address word store carrying a masked-field payload shifted left five, G₂ is read and captured. Calls intervene before this captured value, shifted left five, becomes a word-store payload at a dependency-derived destination scaled by four plus twenty.

3. **Later zero assignment.** After further byte/word stages, including a low-byte publication and a later shifted-byte publication through separately sampled byte selectors, G₂ is explicitly assigned zero again.

4. **Second read.** Several calls follow that assignment. A dependency-derived destination scaled by four plus twenty receives a zero word store. Only then is G₂ read again. This captured value supplies the next shared-selector byte payload, subsequent shifted call arguments, and a later byte payload obtained by logical right shift twenty-two.

5. **Third read.** After the third Gq sample described below has supplied a word-read address scaled by 64, the loaded word is stored at four times itself plus twenty. G₂ is then read afresh and multiplied by 33,554,432. That captured destination component survives intervening calls and is used, plus twenty, for a word store carrying the loaded word.

Neither zero assignment replaces a later read. The three reads are distinct samples, not one shared snapshot.

### Three shared-selector samples

Gq is explicitly read three times:

- **First sample:** during the extensive byte/word region, its converted value is captured and selects a byte clear at value plus seventeen. It also supplies subsequent repeated call arguments, an argument shifted left two, and the address of a later explicit byte read at twice the captured value plus one. That later byte read produces a new selector; it is not another Gq sample.

- **Second sample:** after the second G₂ read and additional calls, Gq is freshly read to select a byte-write destination at value plus seventeen. The payload is the low byte of the captured second G₂ value.

- **Third sample:** following more calls, Gq is read again and captured. It selects another byte-write destination, whose payload is the low byte of the captured G₂ value logically shifted right twenty-two. After additional calls, this same captured selector determines a word-read address scaled by 64.

The source declaration establishing Gq’s exact width and signedness is absent. The 17–272 destination bound is established for explicit unsigned-byte selectors; applying it to Gq requires additional type evidence.

### Distinct reads at numeric address 68

Four related word-read events must remain distinguishable:

1. A word sampled from numeric address 68 supplies an argument to the call following a direct byte write of eight at a derived base plus seventeen.
2. After intervening calls, a fresh word sample from address 68 supplies an argument to the call following a byte write of five at that same offset.
3. Much later, after the G₂/Gq sequences and additional accesses, another word sample from address 68 supplies a word-store payload at eight times a dependency result plus twenty.
4. After further calls, a word is read from a derived displacement plus 68 and stored at four times a dependency result plus twenty.

The fourth displacement comes from masking the preceding dependency result to 30 bits and shifting right twenty. It can be zero, but that does not merge the fourth read with any earlier read. Unknown intervening calls may change the sampled storage.

### Late publication and terminal loop

A dependency-derived unsigned 32-bit value is logically shifted right eighteen and stored in G₃. Its captured shifted value lies between zero and 16,383; shifting that same captured value right nineteen therefore yields zero. Later calls need not preserve G₃.

A subsequent independent result undergoes another right-by-eighteen transformation. Further word stores publish a captured byte selector, zero, and dependency-derived values.

Immediately before the loop, an unsigned byte is read from numeric address one. The low byte of a dependency-derived value shifted left two is written at selector plus seventeen.

Each loop iteration contains:

- A five-call group beginning with the current 32-bit value and the previous selector shifted left eighteen.
- A fresh unsigned-byte read from address one and a byte write at the newly sampled selector plus seventeen.
- Another five-call group, beginning with a result shifted left two and ending with a result used to derive the next current value by shifting left two.

The first loop-body byte payload is the low byte of the initial current value logically shifted right twenty-two. The separate payload source is then explicitly zeroed. All subsequent loop-body byte payloads are zero, while calls and selector reads continue.

There is no visible termination condition.

## Side effects

All described ordering is ordering in the supplied representation. Hardware transaction granularity, atomicity, compiler treatment, and synchronization are not established.

Completed effects are not rolled back. Computed destinations may alias shared storage, other destinations, selector locations, or executable memory. Calls may independently alter all such storage.

No explicit allocation, release, or ownership transfer is identifiable in the body. Dependencies are not thereby constrained to avoid allocation, release, retention, or mutation. Ownership and lifetime requirements remain **documented_only**.

Continued execution requires callable indirect targets and valid reached accesses under the actual memory, alignment, and execution-mode rules. No null, bounds, alignment, or dependency-status checks are visible. There is no established error encoding, recovery branch, reentrancy guarantee, or thread-safety guarantee.

## Dependencies

No individual dependency identity is supplied. **F-opaque-001** is a documentary reference to the unresolved indirect-dependency set, not an assertion that all calls reach one function.

| Established interaction with F-opaque-001 | Unresolved contract |
|---|---|
| Zero, scalar, shifted, and address-shaped argument groups | Individual identities, signatures, calling conventions |
| Scalar results and separately consumed 32-bit result portions | Semantic meaning and representation |
| Additional post-call values used as destinations | Provenance, validity, lifetime, ownership |
| Calls between reads and writes and within the loop | Memory effects, global preservation, failure and termination behavior |

Similar call shapes do not prove identical targets. No dependency is assumed to preserve globals or own or release memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Separate seed reads:** if Gₛ samples A, B, and C are respectively 2, 3, and 5, the first two clearing destinations are 320 and 96. The remaining four use sample A: 2,097,152 and 1,048,576, twice each.

2. **Five G₁ events:** if calls mutate G₁ between boundaries, each reached explicit zero assignment still occurs at its specified boundary. One initial clear cannot substitute for all five.

3. **Captured G₂ payload:** if the first G₂ read returns 3, its later shifted word payload is 96 under 32-bit arithmetic, even if G₂ changes before that store.

4. **Fresh G₂ destination:** if the third G₂ read returns 1, the captured destination component is 33,554,432; the corresponding word-store address is 33,554,452.

5. **Independent shared selectors:** if Gq’s three converted samples are 4, 9, and 12, their direct byte destinations are 21, 26, and 29. The third captured sample later selects word-read address 768.

6. **Independent address-68 samples:** if the three literal-address word reads return 11, 22, and 33, the two calls consume 11 and 22 respectively, while the later word store carries 33.

7. **Unsigned byte selection:** an explicit byte selector of 255 selects address 272, not a sign-extended negative address.

8. **Narrowed field:** an exposed field value of one produces halfword payload 32,768; two produces zero after narrowing.

9. **Zero-address access:** if numeric address zero rejects halfword writes, normal progress through the twelve-store stage is not required. No visible branch skips it.

10. **Loop transition:** if the initial current value is 4,194,304, the first loop-body byte payload is one. Subsequent loop-body payloads are zero; selector reads and calls continue.

## Uncertainties

The following remain **documented_only**:

- Executable accuracy of the represented boundary, interface, and control flow.
- Implicit entry-state values and additional post-call output conventions.
- Dependency identities, memory effects, and ownership contracts.
- Shared declarations, exact selector type, access overlap, and storage stability.
- Overflow semantics, endianness, permissions, alignment, and memory mapping.
- Whether computed destinations represent ordinary memory or control storage.
- Significance of regions reported as removed or unreachable.
- Reachability of the terminal loop in an actual invocation.
- Effects of faults, interrupts, concurrency, and nonreturning calls.

No allocator, buffer schema, hardware protocol, or normal completion behavior is inferred to fill these gaps.

## Evidence

Evidence consists solely of the supplied static representation: explicit argument uses, access widths, separately represented reads, ordered stores, call-result propagation, shared-state operations, and the unconditional loop.

Reported removed regions and overlapping symbols limit interpretation; they do not establish runtime behavior.

No implementation access, executable inspection, dependency analysis, memory-map validation, or runtime tests have been performed. Acceptance examples are conditional consequences of static evidence, not observed outcomes.
