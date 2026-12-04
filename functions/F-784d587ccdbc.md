<!-- Trusted provenance: F-784d587ccdbc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-784d587ccdbc

## Purpose

F-784d587ccdbc performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repeating call-and-write sequence. No normal return is visible.

Its established behavior includes input-derived 16-bit writes, five explicit assignments of zero to one global location, further writes through call-derived addresses, byte-selected low-address writes, and 32-bit state updates.

**Inferred intent:** the early sequence resembles initialization and the terminal loop resembles persistent servicing. Neither interpretation establishes a device, protocol, subsystem, or application-level success condition.

This contract describes the supplied static representation. It does not establish that every represented operation accurately reflects executable behavior.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use is visible. |
| Second argument | 32 bits | No explicit use is visible. |
| Third argument | 32-bit address represented as a pointer to signed 16-bit storage | Used numerically in address arithmetic and indirect-call arguments. |
| Fourth argument | 16 bits | Supplies repeated initial 16-bit writes. |

The third argument is not used as an ordinary array base. Scaling its numeric address creates absolute destinations; it does not describe successive elements of an identified allocation. Its initial pointed-to value is not explicitly read.

### Additional entry state

The representation also consumes:

- A hidden 32-bit value shifted left by 4 for the first call.
- A hidden signed 16-bit value shifted left by 5 and narrowed for initial writes.
- Hidden control-address state used to form the first indirect-call target.

Their initialization and calling convention are **documented_only**. They cannot be reconstructed from the four explicit arguments.

### Results and completion

No explicit return value, status code, success flag, output length, or cancellation mechanism is visible. If execution reaches the terminal loop and dependencies keep returning while accesses remain valid, execution continues indefinitely.

### Notation and widths

The following are specification labels, not implementation identifiers:

- \(p\): numeric third-argument address.
- \(d\): fourth argument’s 16-bit bit pattern.
- \(h\): low 16 bits of the hidden signed input shifted left by 5.
- \(t\): low 16 bits of \(128p\).
- G-A: global receiving five explicit zero assignments.
- G-B: global receiving two explicit zero assignments and three represented reads.
- G-C: global with three represented reads used in address generation.
- G-D: global assigned an unsigned shifted dependency result.

Byte selectors are unsigned 8-bit reads, zero-extended before address formation. Narrow writes retain only the destination width. Combined 64-bit dependency results are sometimes separated into low and high 32-bit portions.

Signed overflow, signed left-shift semantics, address wrapping, alignment, and byte order are **documented_only**. Conditional consequences of wrapping 32-bit arithmetic are identified separately.

The supplied fragment does not provide complete declarations for the globals. Their use as 32-bit values does not, by itself, establish every underlying storage width or prove that the named locations are disjoint.

### Execution preconditions

For any particular trace to continue:

- Every reached indirect-call target must be executable under the actual calling convention.
- Every computed read and write address must support its represented access width.
- Primary and secondary dependency results must be usable in subsequent address calculations.
- The memory environment must permit the explicitly represented low-address accesses, including writes at zero.

No checks enforce these conditions. A non-null third argument is insufficient.

## Behavior

### 1. Initial calls and input-derived writes

Four indirect calls precede the first explicit write:

1. A call receiving \(2p\) and the hidden 32-bit input shifted left by 4.
2. A call without explicit arguments shown.
3. A call receiving \(2p\) twice.
4. A call without explicit arguments shown.

The first target depends on hidden control state. Later targets are formed from embedded control-address values. Complete argument lists and register effects remain unresolved.

The function then writes \(d\) at address \(2p\), followed by \(h\) at address \(p\), both as 16-bit accesses.

Eight ordered pairs follow, without intervening explicit calls:

| Pair | 16-bit write at \(128p\) | Following 16-bit write at \(64p\) |
|---:|---:|---:|
| 1 | \(d\) | \(h\) |
| 2 | \(d\) | \(t\) |
| 3 | \(d\) | \(t\) |
| 4 | \(d\) | \(t\) |
| 5 | Zero | \(t\) |
| 6 | Zero | \(t\) |
| 7 | Zero | \(t\) |
| 8 | Zero | \(t\) |

Destinations may alias. Acceptance therefore depends on chronological writes, not independent final values for each symbolic address.

### 2. Three seed observations and six clearing writes

The global supplying the initial clearing addresses is read **three times before the clearing writes**. Denote those observations, in read order, by \(s_1,s_2,s_3\).

Their uses differ:

- The first observation, \(s_1\), is saved for the final four destinations.
- The second observation, \(s_2\), supplies a cached destination equal to \(32s_2\).
- The third observation, \(s_3\), supplies the first destination, \(64s_3\).

The six ordered 16-bit zero writes are:

| Write | Destination |
|---:|---|
| 1 | \(64s_3\) |
| 2 | \(32s_2\) |
| 3 | \(2^{20}s_1\) |
| 4 | \(2^{19}s_1\) |
| 5 | \(2^{20}s_1\), again |
| 6 | \(2^{19}s_1\), again |

No explicit calls intervene in this group. Nevertheless, the representation contains three observations, not one snapshot. Equality requires additional memory-semantics assumptions that are not supplied. All three observations occur before any of these six writes, including when destinations overlap the seed storage.

### 3. Five G-A zero assignments and their boundaries

The five explicit assignments to G-A occur at the following boundaries:

| Assignment | Position |
|---:|---|
| 1 | Immediately after the six global-derived clearing writes. |
| 2 | After a four-zero-argument call and its following argumentless call, then a two-zero-argument call and its following argumentless call. |
| 3 | After the next result-propagating call sequence, described below. |
| 4 | After the long call-result-derived 16-bit update sequence. |
| 5 | After the twelve zero-address writes, before returned-address clearing. |

Between assignments 2 and 3, a four-zero-argument call is followed by a call producing a 32-bit result. Subsequent calls receive that result shifted left by 8, the unshifted result, and zero arguments in the represented positions. Later results are passed onward, including one result duplicated across argument positions. The final argumentless call precedes assignment 3.

Each zero assignment establishes G-A’s value at that write event only. Dependencies, overlapping writes, or external activity may change it afterward. There is no established continuous “reset state” spanning these boundaries.

### 4. Call-result-derived 16-bit updates

After G-A assignment 3, a long sequence consumes dependency results, including both halves of combined 64-bit results. High 32-bit portions repeatedly supply address seeds shifted left by 16.

The visible destinations include:

- Twice a derived address.
- The derived address itself.
- That address plus its low 24 bits shifted right by 14.
- That address multiplied by 256.
- A dependency-produced offset added to that scaled address.

The low-24-bit field shifted right by 14 ranges from 0 through 1023. It is a byte-address contribution, not an established 16-bit element index.

The sequence writes zero, narrowed shifted addresses, saved 16-bit values from earlier phases, and low 16 bits of dependency results. One value is formed by masking a 32-bit quantity to 30 bits, shifting right by 20, shifting left by 15, and narrowing to 16 bits. Only one bit of the extracted field can survive that final narrowing.

Some destinations receive repeated writes, including an intervening write elsewhere. Those remain separate observable events. Saved values and derived addresses continue to be used after intervening calls; they are not fresh reads merely because a dependency has executed.

Near the end, further 16-bit writes use an address derived from a saved address’s low 24 bits shifted right by 8. Additional pairs use the original derived address, followed by four zero writes at destinations scaled from its unsigned upper 16 bits. G-A assignment 4 follows.

**Conditional arithmetic consequence:** under wrapping 32-bit arithmetic, an address already shifted left by 16 has low 16 bits zero. Further shifts and multiplications may produce zero-valued narrow writes or zero addresses. These are conditional consequences, not proof of intended null-address operations.

### 5. Explicit zero-address writes

The next call sequence operates on explicitly zero-valued seeds. Although dependencies execute between their establishment and use, the represented saved seeds remain zero.

Twelve consecutive 16-bit writes follow. Every represented destination evaluates to address zero, and every written value is zero. Different scale factors do not create different destinations.

G-A assignment 5 occurs immediately afterward. There is no invalid-address check or graceful error result before returned-address clearing begins.

### 6. Returned-address clearing and first G-B assignment

A subsequent call sequence produces an address used for two 16-bit zero writes: first at twice that address, then at the address itself.

Four further call groups expose secondary address outputs. Their clearing groups contain, respectively, four, four, four, and two 16-bit zero writes. Each group alternates between twice its secondary address and that address itself.

The secondary outputs are not validated, and their relationship to primary results is unknown.

G-B is then explicitly assigned zero from a zero-valued seed. This is its **first** explicit zero assignment.

### 7. Byte-selected writes and 32-bit state operations

A substantial middle and late portion interleaves calls with byte-selected writes. Each such operation reads an unsigned selector byte from a computed address, then writes one byte at the selector’s numeric value plus 17.

For these selector-derived destinations, the address range is 17 through 272 inclusive. This bound does not automatically apply to destinations formed directly from G-C or wider dependency-produced values.

Written bytes include zero, low bytes of shifted results, low bytes of 32-bit reads, and low bytes of saved unsigned values shifted right by 22. A 32-bit source read remains a 32-bit access even when only its low byte is written.

Calls frequently separate selector reads. A selector reread may therefore select a different destination.

Interleaved 32-bit accesses use result-derived bases and recurring offset 20. The representation includes scales of 4, 8, 16, and larger powers of two. It also includes:

- Direct byte writes at offsets 1 and 17.
- A byte write at offset 28 from a scaled result.
- Groups reading 32-bit values at offsets 0 and 4 and passing an address at offset 12 to dependencies.
- Reads of 32-bit storage at absolute address 68 and related computed addresses.

These observations do not establish a shared structure, allocation extent, ownership, or bounds.

One directly computed byte location receives 8 and later 5, with calls between the writes. The intermediate value 8 is part of the observable sequence.

### 8. Exact G-B and G-C observation chronology

The relevant observations occur in this order: first G-C observation, first G-B observation, second G-B zero assignment, second G-B observation, second G-C observation, third G-C observation, third G-B observation. Numerous calls and other accesses separate them.

#### First G-C observation

The first G-C value is saved. The function writes zero at that saved value plus 17.

After intervening calls, the same saved value supplies repeated call arguments, including a value shifted left by 2. Following further calls, a selector byte is read at twice the saved value plus 1, and zero is written at that selector plus 17.

The selector read is a separate memory observation; it is not another G-C read.

#### First G-B observation: before its second zero assignment

Much later, after a 32-bit state write derived from a combined result, G-B is read and saved.

That saved observation survives an intervening result-producing call pair and a subsequent five-call group. The function then writes the saved G-B value shifted left by 5 as a 32-bit value at a dependency-result-derived destination of the form \(4r+20\).

Later changes to G-B do not replace this saved observation.

#### Second G-B zero assignment and second observation

After additional calls and byte operations, G-B is explicitly assigned zero a second time.

A five-call group follows. The function writes a 32-bit zero at an address of the form \(4r+20\), then reads G-B again. This second observation is not guaranteed to be zero: dependencies have executed since the assignment.

The saved second observation supplies:

- The low byte written using the second G-C observation.
- A call argument shifted left by 2.
- A later call argument shifted right unsigned by 6.
- A later byte value obtained by shifting right unsigned by 22.

#### Second G-C observation

Following another five-call group, G-C is read afresh to form a byte-write destination. The low byte of the saved second G-B observation is written at this fresh G-C value plus 17.

This destination does not reuse the first G-C snapshot.

#### Third G-C observation

After further result-propagating calls, G-C is read a third time and saved. A byte is written at this third observation plus 17, using the saved second G-B observation shifted right unsigned by 22 and narrowed.

A five-call group follows. The saved third G-C value then supplies a **32-bit read address equal to its value multiplied by 64**. It is not reread from G-C for this access.

The fetched 32-bit value is then written at four times its own value plus 20.

#### Third G-B observation

After that read and write, G-B is read a third time. Its value multiplied by \(2^{25}\) forms a destination base retained across a further five-call group.

The earlier 32-bit value fetched through the third G-C observation is then written at that retained base plus 20.

The three G-B observations and three G-C observations must remain distinct. Neither explicit zero assignments nor apparent similarity of uses proves equality across dependency boundaries.

### 9. G-D and final state updates

A dependency’s unsigned 32-bit result shifted right by 18 is assigned to G-D. The assigned value is between 0 and 16383 inclusive.

A saved copy of that reduced value supplies later arguments. Its unsigned right shift by 19 is necessarily zero. This does not establish G-D’s value after intervening dependencies, because those later uses do not constitute a fresh G-D read.

A later, independently obtained result is also shifted right unsigned by 18. Its further right shift by 19 likewise yields zero.

Additional 32-bit state writes precede loop entry, including writes of zero and copies of scaled dependency results.

### 10. Terminal repeating behavior

Immediately before the loop, a dependency result is multiplied by 4. The function reads an unsigned selector byte at absolute address 1 and writes the low byte of the scaled result at selector plus 17. The scaled result is also retained separately for the first iteration’s shifted-byte write.

Every iteration contains two groups of five indirect calls:

- The first group begins with the current scaled result and the previously observed selector shifted left by 18.
- The byte at address 1 is then reread.
- One byte is written at the newly observed selector plus 17.
- The second group begins with the first group’s final result multiplied by 4.
- The second group’s final result multiplied by 4 becomes the next iteration’s current value.

The first iteration’s intervening byte write uses the retained pre-loop scaled result shifted right unsigned by 22 and narrowed to a byte. Every subsequent iteration writes zero at that point.

There is no visible exit test, limit, return, or cancellation check. A fault, external interruption, or non-returning dependency may stop progress, but no normal exit is established.

## Side effects

Direct effects are indirect control transfers, memory reads, memory writes, global updates, and continued execution.

No allocation, release, ownership transfer, locking, rollback, or disposal operation is explicitly identifiable. Dependencies may perform any of those actions; their absence cannot be assumed.

There is no established atomicity across phases. Earlier writes may remain effective when a later operation faults or fails to return. Repeated or intermediate writes cannot be replaced by a final-state-only description.

No synchronization or reentrancy protection is visible.

## Dependencies

F-784d587ccdbc is the only supplied opaque function identity. No opaque identities are supplied for its indirect callees. Their identities remain unresolved; similar target-construction patterns do not prove callee equivalence.

The following dependency properties are **documented_only**:

- Complete arguments and calling conventions.
- Primary, combined, and secondary output meanings.
- Global preservation and memory mutation.
- Allocation, retention, ownership, and release behavior.
- Blocking, exceptions, faults, and non-return behavior.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial propagation.** With valid destinations and returning initial dependencies, the first explicit 16-bit writes are \(d\) at \(2p\), then \(h\) at \(p\). The eight pairs follow in table order.

2. **Separate seed observations.** If the three initial seed reads yield 1, 2, and 3, the clearing destinations are 192, 64, \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\), in that order.

3. **G-A boundaries.** An observer must see five explicit zero assignments at the specified boundaries. A dependency changing G-A between them does not contradict this contract.

4. **G-B snapshots.** If the three G-B observations yield 3, 5, and 7, the first saved observation supplies a later 32-bit write of 96. The second supplies byte values 5 and 0 for its unshifted and right-by-22 uses. The third supplies a retained destination base of \(7\cdot2^{25}\), not a base derived from 3 or 5.

5. **G-C snapshots.** If G-C’s observations yield 4, 9, and 11, its direct byte destinations are respectively 21, 26, and 28. The subsequent 32-bit read uses address 704 from the saved third observation, even if dependencies later change G-C.

6. **Zero-address capability.** Reaching and completing the explicit zero-seed clearing phase requires twelve 16-bit zero writes at address zero. No graceful rejection is specified.

7. **Selector reread.** If a dependency changes the byte at address 1 from 3 to 9, the next loop write targets address 26, not 20.

8. **No terminal completion.** With returning dependencies and valid accesses, the terminal path repeats indefinitely rather than returning success.

## Uncertainties

- **documented_only — representation fidelity:** supplied warnings describe removed unreachable regions and overlapping global symbols.
- **documented_only — arithmetic and memory:** overflow, signed shifts, wrapping, alignment, byte order, volatility, and concurrent observation rules are unspecified.
- **documented_only — global layout:** labels do not prove disjoint storage, complete widths, or object sizes.
- **documented_only — dependencies:** no callee contracts or preservation guarantees are available.
- **documented_only — faults:** platform responses to invalid accesses or targets are unknown; no explicit recovery path is visible.
- **Inferred intent only:** initialization and persistent servicing remain plausible classifications, not established requirements.

## Evidence

Established claims derive solely from the supplied static representation: input widths, explicit access widths, separate global observations, saved-value uses across calls, ordered writes, five G-A assignments, and unconditional terminal repetition.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed. Acceptance examples express conditional consequences, not observed results.
