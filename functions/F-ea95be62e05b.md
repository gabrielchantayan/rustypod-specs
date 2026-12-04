<!-- Trusted provenance: F-ea95be62e05b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ea95be62e05b

## Purpose

F-ea95be62e05b performs a long sequence of indirect calls, global-storage accesses, and writes through numerically calculated addresses. It then enters an unconditional repeating call-and-write sequence. The supplied static representation shows no normal return path.

Application-level purpose is **documented_only**. The repeated clearing and recurring offsets could indicate initialization or state programming, but no device, object model, allocation scheme, or reset protocol is established.

This contract distinguishes:

- **Established static evidence:** operations and dependencies explicitly present in the supplied representation, conditional on execution reaching them.
- **Inferred intent:** possible interpretations, not behavioral requirements.
- **documented_only:** unresolved behavior, including dependency semantics and the accuracy of the represented interface.

All described sequences require preceding calls to return and preceding accesses to complete. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four inputs and no declared return value.

| Input | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use |
| Second | Opaque 32-bit value | No explicit body use |
| Third | Pointer to a signed 16-bit element, repeatedly converted to a 32-bit numeric address | Direct and scaled write destinations; call arguments |
| Fourth | Opaque 16-bit value | Repeated initial 16-bit stores |

The third input is not established to identify an array. Multiplying its numeric address produces absolute destinations, not offsets within a retained allocation. No size or capacity is supplied.

The body does not explicitly read the initially designated 16-bit element before overwriting it. Earlier indirect calls might nevertheless access that memory.

### Additional entry-state inputs

The represented computation also depends on:

- An incoming 32-bit value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for early stores.
- An incoming control-link value used to determine the first call destination.
- Additional result-register values supplied by later calls.

Their initialization and calling convention are **documented_only**. The four explicit inputs alone do not define a reproducible invocation.

### Global-storage labels

The following are contract labels, not claims about application meaning or non-overlap:

| Label | Distinguishing role |
|---|---|
| **Scaling storage** | Read early as a 32-bit value to construct six clearing destinations |
| **Clear storage** | Explicitly assigned zero at several call-sequence boundaries |
| **State storage** | Initially assigned zero, later captured for a left-by-five payload, subsequently cleared and read separately again |
| **Reset-address storage** | Supplies numeric byte-write bases; a late captured value also addresses a 32-bit read |
| **Reduced-result storage** | Receives an unsigned call result shifted right by eighteen |

These are distinct symbolic dependencies in the representation. Their physical separation, declared storage widths where not explicit, and overlap with other symbols are **documented_only**.

### Outputs, preconditions, and errors

There is no explicit status, returned object, or successful-return value. Observable outputs are direct memory effects, global updates, and dependency effects.

Progress through any prefix requires executable call destinations and accessible computed memory locations of the required widths. Alignment and memory-region requirements are unknown. Null input rejection is not shown; non-null input does not establish safety.

No validation, rollback, graceful fault response, or recovery path is represented. An inaccessible destination may prevent further progress; the contract does not specify the resulting platform exception. Normal return is not an acceptance requirement.

## Behavior

### Widths, arithmetic, and layout

The representation uses 8-bit, 16-bit, and 32-bit accesses, plus composite 64-bit call results whose two 32-bit halves are consumed separately.

Narrow stores retain the destination-width portion of their source. Unsigned byte reads produce values from 0 through 255. A selector used as a numeric destination base plus 17 therefore selects absolute addresses 17 through 272.

Address calculations repeatedly scale 32-bit numeric values. Signed shifts, signed overflow, and out-of-range pointer conversions do not establish portable arithmetic semantics. The formulas below preserve represented dependencies without asserting universal modulo-\(2^{32}\) behavior. Unsigned right shifts and explicit masks retain their represented bit-selection meaning.

Repeated offsets do not establish a structure layout. In particular, offsets 1, 17, 20, 28, and 68 occur, but there is no established allocation size or common object type. Byte order is unknown; a 16-bit access must not be reinterpreted as two ordered byte accesses.

### Entry calls and initial narrow writes

Four indirect calls precede the first direct store:

- The first receives twice the third-input numeric address and the additional incoming 32-bit value shifted left by four.
- The second has no explicit arguments shown.
- The third receives twice the third-input numeric address in both argument positions.
- The fourth has no explicit arguments shown.

No memory-preservation guarantee applies across them.

For the following initial sequence, define:

- **P:** the third-input numeric address.
- **V:** the fourth input’s 16-bit value.
- **H:** the narrowed 16-bit result of shifting the additional signed 16-bit input left by five.
- **Q:** the low 16 bits of P shifted left by seven.

All stores in this table are 16-bit accesses, in the stated order.

| Portion | Ordered accesses |
|---|---|
| Opening | V at 2P, then H at P |
| First scaled pair | V at 128P, then H at 64P |
| Value repetition | Three pairs: V at 128P, then Q at 64P |
| Clearing repetition | Four pairs: zero at 128P, then Q at 64P |

Repeated writes are observable operations, not merely final-state requirements. Aliasing and access-sensitive memory can expose their intermediate effects.

### Early scaling-storage reads

The six following 16-bit zero stores do not all depend on a single global snapshot.

The representation first captures scaling storage for later use, then reads it to form a 32-fold destination, then reads it again to form a 64-fold destination. All three reads precede the first of these stores.

The stores occur in this order:

1. Zero at the 64-fold destination from the third read.
2. Zero at the 32-fold destination from the second read.
3. Zero at 1,048,576 times the first captured value.
4. Zero at 524,288 times that captured value.
5. Repeat the preceding two destinations in the same order.

The representation does not justify merging the three reads into one externally invariant value.

### Call-mediated propagation and clearing

Clear storage is repeatedly assigned zero between call sequences. Some calls receive explicit zero arguments; others receive earlier results, shifted results, or separately extracted halves of composite results.

The subsequent 16-bit write families include destinations formed from:

- Twice a result-derived address.
- The result-derived address itself.
- That address plus its low 24 bits shifted right by fourteen.
- A 256-fold scaled address.
- A call-produced displacement added to a 256-fold scaled address.

Payloads include zero, narrowed shifted addresses, earlier retained 16-bit values, and masked bitfields. These are not full-width pointer stores.

Captures remain distinct from fresh reads. An earlier captured payload continues to supply its later store even if calls modify its originating memory. Conversely, a later explicit global read is not replaced by an earlier capture or zero assignment.

One portion establishes zero-valued address sources, makes further calls, and performs twelve consecutive 16-bit zero stores at calculated address zero. No intervening direct operation in that store sequence supplies a nonzero destination. These accesses must not be replaced with null checks, skipped writes, or successful no-ops.

A later call chain yields a primary address result and writes 16-bit zero at twice that address, then at the address. Four further call groups supply additional-register address results: the first three each perform two such zero-store pairs, and the fourth performs one pair. The primary return value alone is therefore insufficient to describe those call interfaces.

### Selector-directed byte updates

A long unrolled portion alternates selector reads, byte writes, word reads, and indirect calls.

Typical selector locations are a scaled numeric value plus one. Other selectors depend on result halves, earlier selectors, or retained derived addresses. Payloads include:

- Low bytes of shifted results.
- Low bytes of 32-bit memory reads.
- Zero.
- Low bytes remaining after an unsigned right shift by twenty-two.

Selectors are frequently reread after calls. Such rereads can select different destinations even when their address expression is unchanged. Other values are deliberately retained across calls. Neither universal caching nor universal rereading preserves the represented behavior.

The sequence is not established to be an array traversal or a regular loop. Similar access shapes do not make their changing dependencies interchangeable.

### Wider updates and retained byte payloads

Later portions write 32-bit values at offset 20 from destinations scaled by factors including four, eight, sixteen, and larger powers of two. Some writes forward an earlier captured value to a newly returned destination.

Other established transitions include:

- A retained byte written first at a base plus 17 and then at that base plus 1.
- Another pair of writes with the same offset ordering at a different derived base.
- A byte value of 8 written at a retained base plus 17, followed by 5 there after calls.
- Separate 32-bit reads from absolute address 68.
- Further 32-bit reads at derived addresses plus 68.
- A byte write at a fourfold-scaled result plus 28.

Separate reads from absolute address 68 are not one retained snapshot. Calls and aliased writes may change their results.

### State-storage capture, clear, and fresh reads

State storage has three materially different late read boundaries.

**Capture for the left-by-five payload.** After a preceding computed 32-bit store, state storage is read and retained. Calls then produce another destination. A 32-bit store at four times that returned destination plus 20 receives the retained state value shifted left by five. This payload is not fetched again at the store.

**Read after the later clear.** Much later, state storage is explicitly cleared. Five calls follow; the last supplies a destination for a computed 32-bit zero store at four times its result plus 20. Only after that store is state storage read afresh. Thus this read follows both calls and a potentially aliased write; it is not established to return zero.

This newly captured unsigned 32-bit value supplies a subsequent low-byte payload and, after further calls, a payload obtained by shifting right by twenty-two. Those two payloads retain this capture rather than rereading state storage.

**Read for the 33,554,432-fold destination.** Later still, after a 32-bit read addressed through retained reset-address storage and a computed 32-bit store, state storage is read again. Its newly read value is multiplied by 33,554,432 to form a destination base. That calculated base is retained across calls. A subsequent 32-bit store at the retained base plus 20 receives the earlier fetched word.

The last read is neither the left-by-five capture nor the post-clear payload capture. The immediately preceding computed store can itself affect state storage through unresolved aliasing.

### Reset-address storage: late fresh reads and retained address

The reset-address dependency is distinct from clear storage.

Earlier in the byte-update sequence, reset-address storage is captured as a numeric base for a zero byte store at base plus 17. Later calls and a selector read at twice that captured base plus one do not establish another read of reset-address storage.

Near the terminal portion, the relevant sequence is:

1. After calls, reset-address storage is read for a byte-write destination at its value plus 17. The payload is the low byte of the post-clear state-storage capture.
2. More calls execute, using dependencies that include that retained state value.
3. Reset-address storage is read afresh and retained. A byte store at this second value plus 17 receives the low byte of the retained state value shifted right by twenty-two.
4. Further calls execute.
5. A 32-bit word is read at 64 times the **second retained reset-address value**.

The final word-read address does not use the first reset-address read and does not reread reset-address storage after those further calls.

The fetched word then supplies a 32-bit store at four times itself plus 20. Following that store, the separate state-storage read described above determines the 33,554,432-fold destination. The fetched word is retained across intervening calls for the later store there.

### Reduced results and terminal preparation

A late unsigned 32-bit primary result is shifted right by eighteen and assigned to reduced-result storage. The reduced value is between 0 and 16,383. Calls consume that retained reduced value; its subsequent unsigned right shift by nineteen is zero.

A different later primary result is independently reduced by the same right shift. Its right-by-nineteen argument is likewise zero. This does not imply a second assignment to reduced-result storage.

The preparation also performs selector reads at address 1, selected byte clears, and computed 32-bit writes, including a write using an additional-register destination.

### Terminal repeating sequence

The terminal selector-address base is represented as zero and remains zero. Its scale by 32 plus one therefore addresses byte location 1.

Before the loop, a primary result is shifted left by two into a current 32-bit value. The routine reads an unsigned selector from address 1, writes the current value’s low byte at selector plus 17, and separately retains the full current value as the initial payload source.

Each iteration has two ordered groups of five indirect calls:

| Boundary | Established dependency |
|---|---|
| First group, first call | Receives the current fourfold-scaled result and the previously read unsigned selector shifted left by eighteen |
| First group, remaining four calls | No explicit arguments shown; the final call supplies a fresh primary result |
| Between groups | Rereads the selector at address 1, then writes the low byte of the retained payload source shifted right by twenty-two at the new selector plus 17 |
| Second group, first call | Receives the first group’s fresh primary result shifted left by two |
| Second group, remaining four calls | No explicit arguments shown; the final call supplies another primary result |
| Iteration boundary | That final result shifted left by two becomes the next current value; the retained payload source becomes zero |

The refreshed selector is retained for the next iteration’s first call. It is not reread immediately before that call.

Consequently, the first loop-body payload comes from the initial full captured value; every later loop-body payload is zero. Current call arguments continue to change independently. Calls can modify selector memory or written destinations between accesses. No exit condition is shown.

## Side effects

Direct effects include repeated 16-bit writes, selector byte reads, byte writes, 32-bit reads and writes, separate global reads and assignments, low-address accesses, and indefinite terminal repetition if execution continues.

No direct allocation, release, ownership transfer, synchronization, logging, or exception-handling operation is identified. Dependencies may perform any of those actions.

Address production does not establish ownership. Input-derived and call-produced addresses are not established to be allocated, borrowed, retained, or released under any memory-management contract.

No atomicity, thread safety, reentrancy, idempotence, or rollback guarantee is established. Partial effects may remain if execution stops.

## Dependencies

F-ea95be62e05b is the only supplied opaque function ID. No dependency IDs are supplied, so individual indirect callees cannot be identified without inventing identities.

Unresolved dependencies include the entry-link-relative destination and numerous calculated destinations. Calls have zero to four explicit arguments and produce primary 32-bit results, composite 64-bit results, or additional-register results.

Their semantics are **documented_only**. They are not assumed to preserve globals, avoid aliases, leave memory untouched, return normally, or manage ownership in any particular way. Similar destination-construction patterns do not establish identical callees.

Unknown callee semantics do not erase the explicit argument and result dependencies specified above.

## Acceptance examples

These examples are conditional static criteria, not executed tests.

1. **Initial widths and absolute addressing.** With P equal to 0x100, Q is 0x8000. The relevant scaled destinations are 0x8000 and 0x4000, not offsets added to P. With V equal to 0xABCD, each V-designated access is a 16-bit store.

2. **Incoming narrow payload.** For a positive additional signed 16-bit input of 0x1234, a valid promoted left shift by five followed by narrowing gives H equal to 0x4680.

3. **Repeated accesses.** An access observer must see the three repeated value pairs and four clearing pairs, not merely their final memory contents.

4. **State capture survives calls.** If the left-by-five state capture is 3, its later 32-bit payload is 96 even if an intervening call changes state storage to 9.

5. **Post-clear state is not fixed at zero.** If calls or the computed zero store change state storage before its post-clear read, subsequent payloads use the newly read value.

6. **Latest state controls the large destination.** If the separate destination-forming read yields 2, its retained base is 0x04000000 and the later destination is 0x04000014, conditional on valid address arithmetic. A subsequent call changing state storage does not recalculate that base.

7. **Reset reads versus retention.** If the first late reset-address read yields 0x100 and the second yields 0x200, the byte destinations are 0x111 and 0x211. The later word read uses 0x8000. A call changing reset-address storage to 0x300 after the second read does not change that word-read address.

8. **Terminal argument dependencies.** With current value 0x100 and retained selector 7, the first group receives 0x100 and 0x1C0000. If the fresh selector becomes 9, the intervening write targets address 26. A first-group final primary result of 0x20 supplies argument 0x80 to the second group. A second-group final result of 0x30 makes the next current value 0xC0; the next selector-derived argument uses retained selector 9.

9. **Terminal payload transition.** With initial captured payload 0xFFC00000, the first loop-body byte is 0xFF after shifting and narrowing. Later loop-body bytes are zero.

10. **No graceful-error promise.** Failure of a required access does not imply a returned error or reversal of earlier effects.

## Uncertainties

The following remain **documented_only**:

- Function-boundary and calling-convention accuracy.
- Meaning of the unused explicit inputs and additional entry state.
- Exact signed arithmetic and pointer-conversion semantics.
- Global storage widths not explicitly established, overlap, and alias relationships.
- Byte order, alignment, access volatility, and memory-region behavior.
- Dependency identities, semantics, ownership effects, and non-return behavior.
- Fault and interruption behavior.
- Behavior of regions absent from the supplied representation.

Warnings about omitted unreachable regions and overlapping global symbols limit confidence. They do not establish missing paths or justify substituting invented behavior.

## Evidence

This contract uses only the supplied static representation, not the prior draft or reviewer assertions as independent proof. **No runtime tests have been performed.**

Established claims are grounded in represented access widths, repeated accesses, explicit capture and reread boundaries, call arguments, result-half extraction, global dependencies, and the unconditional terminal loop.

The separate state-storage reads, the two late reset-address reads followed by a retained 64-fold word-read address, and both terminal call-group input dependencies are explicitly represented. Application intent and executable validity remain unresolved.
