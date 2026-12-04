<!-- Trusted provenance: F-899baaee5f36; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-899baaee5f36

## Purpose

F-899baaee5f36 performs an ordered sequence of indirect invocations, memory reads, memory writes, and shared-state updates, followed by an unconditional repeating phase. The supplied representation contains no normal-return path.

Repeated zero stores suggest initialization or clearing activity. That is **inferred intent**, not an established subsystem identity or completion guarantee. The representation does not establish a device, resource type, or operational meaning for the constants and shared locations.

This contract distinguishes:

- **Established static evidence:** accesses, data dependencies, and ordering explicitly represented in the supplied material.
- **Conditional arithmetic consequences:** results obtained under a 32-bit machine-bit-vector interpretation.
- **documented_only unknowns:** properties not established by the supplied representation.

The routine is not established as safe to invoke in a conventional process address space.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use in the visible body |
| Second argument | 32-bit opaque value | No explicit use in the visible body |
| Third argument | Pointer to a signed 16-bit element | Direct write destination and numerical basis for addresses and call arguments |
| Fourth argument | 16-bit opaque value | Repeated opening halfword-store value |

The absence of explicit uses of the first two arguments does not establish their irrelevance to the actual calling convention or dependencies.

Let \(P\) denote the third argument’s numerical address and \(V\) the fourth argument’s 16-bit pattern. These are document notation, not implementation identifiers.

The routine multiplies and shifts \(P\) numerically. A writable two-byte object at \(P\) does not satisfy its memory requirements.

### Additional incoming state

The opening phase consumes three additional machine-state values:

- A value used to derive the first indirect target.
- A 32-bit value shifted left by four for an invocation argument.
- A signed 16-bit value shifted left by five for stores.

Their origins and validity requirements are **documented_only**. They are not established as additional formal arguments.

Later invocations supply primary results, represented 64-bit results, and secondary machine results. The routine uses these as data, addresses, and subsequent arguments without visible status validation.

### Outputs and preconditions

No explicit return value, success indicator, error code, completion flag, or ownership token is represented.

Execution requires valid indirect targets, compatible calling conventions, sufficient incoming machine state, and accessible memory for every reached access. No null, range, permission, or alignment checks are visible. No finite caller-buffer size sufficient for execution can be recovered.

Reaching a later event requires every preceding invocation and access to complete. There is no established bounded completion time.

## Behavior

### Widths, arithmetic, and ordering

Direct memory operations have represented widths of 8, 16, or 32 bits. Byte and halfword writes retain the low eight and sixteen bits, respectively. Explicit unsigned right shifts are logical.

Address calculations predominantly use 32-bit quantities. Signed left shifts and signed multiplication occur. Negative operands and overflow therefore require an authoritative machine interpretation; ordinary signed-language semantics alone do not establish wrapping behavior. Any wraparound consequence below is conditional on 32-bit bit-vector arithmetic.

A numerical destination \(2P\) means twice the address value, not a typed-pointer increment.

Repeated accesses remain distinct events. Equal values, repeated destinations, or equal final contents do not justify merging them. Captured values and later rereads are also distinct: unknown dependencies may change memory between accesses.

### Shared-state identities

The following abstract identities distinguish represented shared locations without asserting that their storage is disjoint:

| Identity | Established role | Width limitation |
|---|---|---|
| **S-B** | Base sampled for six early halfword clears | Samples are represented as 32-bit integers |
| **S-C** | Repeatedly cleared during the earlier phases | Exact assignment width is not supplied |
| **S-F** | Cleared before byte-indexed activity, later captured and reread | Values are consumed in 32-bit arithmetic; exact shared-access layout remains unresolved |
| **S-S** | Selector-like shared value independently read for addressing and arguments | Actual read width and signedness are not supplied |
| **S-R** | Receives a logically shifted late invocation result | Exact destination width is not supplied |

Warnings about overlapping shared symbols prevent assuming independent storage merely because these identities are separate.

### Opening invocations and stores

Four indirect invocations precede the first visible store.

The first receives \(2P\) and the additional incoming 32-bit value shifted left by four. The third receives \(2P\) in both represented argument positions. The second and fourth have no represented explicit arguments; that does not establish purity or an argumentless actual ABI.

The opening halfword-store trace is:

| Portion | Destinations, in order | Values |
|---|---|---|
| Initial pair | \(2P\), then \(P\) | \(V\), then the truncated incoming signed halfword shifted left by five |
| Next pair | \(128P\), then \(64P\) | The same respective values |
| Three further pairs | \(128P\), then \(64P\), repeated three times | \(V\), then the low sixteen bits of \(P\) shifted left by seven |
| Four final pairs | \(128P\), then \(64P\), repeated four times | Zero, then the same pointer-derived halfword |

There are eighteen represented halfword stores in this opening trace. Aliased destinations compose in the stated order.

### Three shared-base evaluations and six clears

The six following destinations do **not** all use one shared snapshot.

Before the first clearing store, the representation evaluates **S-B** three times, in this order:

1. The first sample is retained for the final four destinations.
2. The second sample determines the destination scaled by 32.
3. The third sample determines the first destination, scaled by 64.

If those samples are \(B_1,B_2,B_3\), the six zero-halfword destinations, in store order, are:

\[
64B_3,\quad 32B_2,\quad
2^{20}B_1,\quad 2^{19}B_1,\quad
2^{20}B_1,\quad 2^{19}B_1.
\]

No intervening invocation is represented among these evaluations and stores. Their equivalence nevertheless remains unestablished without memory-stability information. The three evaluations and their order must not be replaced by a single assumed value.

### Early shared clears and invocation-result processing

**S-C** is cleared at five represented boundaries:

- After the six shared-base-derived stores.
- After the following two invocation pairs.
- After the next result-forwarding sequence.
- After the substantial call-derived halfword phase.
- After a later group of explicitly zero-based halfword stores, before the returned-pointer clearing phase.

Intervening invocations prevent treating these as one persistent zero invariant.

Result processing includes forwarding a result both unshifted and shifted left by eight; forwarding later results through further invocations; and splitting represented 64-bit results into low and high 32-bit words. High words are shifted by amounts including two, sixteen, and nineteen. Secondary machine results also become pointer-like values.

No visible success check guards these uses.

### Call-derived halfword accesses

The middle phase interleaves invocation sequences with halfword writes based on call-derived addresses. Several bases are formed by shifting a result left by sixteen.

Established destination families include:

- Twice such a numerical base.
- The base plus its low 24 bits logically shifted right by fourteen.
- The base itself.
- The base multiplied by 256, both alone and with an invocation-derived displacement.
- A base formed from masked address bits shifted right by eight.
- Addresses derived from a base logically shifted right by sixteen.

Stored values include zero, earlier truncated quantities, truncated address shifts, and masked-and-shifted bitfields.

Under 32-bit bit-vector arithmetic, a base shifted left by sixteen has zero low sixteen bits. Its halfword truncation and the halfword truncation of its left shift by eight are therefore zero. Multiplication by 256 may produce zero, but is not invariably zero.

The later explicitly zero-based group performs twelve halfword stores to numerical address zero under the represented arithmetic. Their separate occurrences remain significant even though their destination and value coincide.

### Returned and secondary pointer clearing

After another **S-C** clear and invocation sequence, a primary returned pointer supplies two zero-halfword stores: first at twice its numerical value, then at the pointer itself.

Four subsequent invocation groups supply secondary pointer-like results. The first three groups each perform two repetitions of that doubled-address/original-address pair. The fourth performs one pair.

The routine then writes zero to **S-F** before the byte-indexed phase. That zero follows from the represented zero-valued computation; no semantic meaning for the field is established.

### Byte-indexed and word-field activity

A recurring access pattern reads an unsigned selector byte from a computed address and writes a byte to the selector’s numerical value plus 17. Explicit byte selectors therefore select destinations from 17 through 272, not offsets within an established caller buffer.

Selector-read addresses include scaled invocation results, earlier derived addresses, and small offsets. Some selector values are retained across invocations; others are explicitly reread. A later clear may consequently target a different destination from the preceding nonzero write.

Many nonzero byte writes use the low byte of a separate 32-bit memory read. Word-store destinations frequently have numerical offset 20, with scales including four, eight, sixteen, and larger powers of two. Values include zeros, invocation results, scaled quantities, prior memory contents, and bitfields.

These offsets do not establish one common record layout.

Within this phase, **S-S** is independently read and captured. That capture supplies a zero-byte destination at the captured value plus 17, subsequent invocation arguments, and an argument scaled by four. After intervening invocations, a separate selector-byte read uses twice that captured value plus one. Neither the capture nor that later byte read may be replaced with an assumed shared constant.

Other established accesses include:

- Two byte stores at offsets 17 and 1 from the same derived base, in that order.
- Word reads at offsets zero and four from a derived base.
- Formation of an address twelve bytes beyond such a base.
- A byte store at a derived base plus 28.

For the paired word reads, the first word supplies a scaled selector-source address and the second supplies byte data or later shifted arguments. The twelve-byte address is forwarded to dependencies; ownership is not established.

### Captured shared field and later shifted store

After a word store containing a call-derived bitfield, **S-F** is read and captured. Following intervening invocations, that captured value shifted left by five supplies a later 32-bit store at a call-derived address scaled by four, plus 20.

The earlier zero assignment to **S-F** does not establish that this captured value is zero. Likewise, mutations after capture do not substitute a new value for this particular shifted store.

### Independent fixed-low-address word reads

The fixed numerical address 68 supplies separate 32-bit reads at distinct points:

- A derived-base offset-17 byte receives 8. A subsequent invocation receives a fresh word read from address 68.
- After intervening invocations, the same offset-17 destination receives 5. Another invocation receives another word read from address 68.
- Much later, after further effects, a third read from address 68 supplies a word store at an invocation-derived destination scaled by eight, plus 20.

These are not one reusable snapshot.

After the third read and intervening invocations, a separate computed-address word read supplies another word store. Its source is address \(68+E\), where \(E\) is the retained result of masking an earlier 32-bit invocation result with \(2^{30}-1\), then logically shifting right by twenty.

Thus \(E\) ranges from 0 through 1023. The computed read may be unaligned. Even when \(E=0\), it remains a separate later access to address 68.

### Late shared-state sequence

Near the end, **S-F** is cleared again. Its subsequent ordering is:

1. Invocations execute, followed by a zero-word store at a call-derived destination scaled by four, plus 20.
2. **S-F** is read and captured.
3. Further invocations execute.
4. A fresh **S-S** read supplies the address for a byte store at its value plus 17, using the captured **S-F** value’s low byte.
5. Subsequent invocations receive transformations of that field capture, including a left shift by two and logical right shift by six.
6. **S-S** is independently read again. This second selector capture supplies a byte-store destination at its value plus 17; the data is the field capture logically shifted right by twenty-two, then truncated.
7. After further invocations, the second selector capture is reused—not reread—to read a word at its numerical value multiplied by 64.
8. That word is stored at four times its own numerical value plus 20.
9. **S-F** is read again. This new field sample, multiplied by \(2^{25}\), determines a later word-store address, with offset 20.
10. Intervening invocations execute before that destination receives the word obtained through the retained selector capture.

The late field reads therefore serve different roles: retained byte data and arguments versus a subsequently captured word-store address. The selector reads are also independent, while the second selector capture is intentionally retained across calls.

Later, a primary invocation result is logically shifted right by eighteen and written to **S-R**. Subsequent calls and low-address selector accesses continue; no stable shared-state postcondition follows.

### Terminal repeating phase

Before loop entry, a call-derived value shifted left by two is retained, an unsigned byte is read from numerical address 1, and the retained value’s low byte is written to the selector plus 17.

Each iteration:

- Invokes a sequence with the current shifted value and current selector shifted left by eighteen.
- Rereads the selector byte from address 1.
- Writes a retained quantity logically shifted right by twenty-two, truncated to a byte, to the new selector plus 17.
- Executes another invocation sequence.
- Replaces the current shifted value with another result shifted left by two.

The quantity used for the right-shifted byte write initially equals the pre-loop shifted value. It becomes zero at the end of the first iteration. Corresponding writes are therefore zero from the second iteration onward, provided execution continues.

The loop has no represented exit.

## Side effects

Direct effects include ordered byte, halfword, and word accesses; selector-dependent low-address writes; repeated shared-state assignments; and indirect invocations with unknown effects.

No direct allocation, release, or ownership transfer is established. Pointer-like results are used without visible lifetime or extent validation. Dependencies must not be assumed to allocate, retain, release, or preserve memory.

Separate shared identities do not guarantee non-aliasing. Unknown callees may modify shared storage or selector-source memory. Accesses may also interact through derived-address aliasing.

No locking, atomic transaction, rollback, reentrancy protection, or memory-order guarantee is established. Access width alone does not establish architectural atomicity.

There is no explicit error-reporting or recovery path. A faulting access, nonreturning dependency, or nonlocal transfer may prevent later events. Earlier effects are not visibly rolled back. Fault delivery and recovery behavior remain **documented_only**.

## Dependencies

Only F-899baaee5f36 has a supplied canonical opaque identity. The following IDs are document-local references, not resolved target identities:

| Opaque ID | Dependency role |
|---|---|
| F-U01 | Entry-state-derived indirect invocation |
| F-U02 | Other indirect invocations, distinguished by chronological occurrence |
| F-U03 | Invocations supplying primary or represented paired result words |
| F-U04 | Invocations exposing secondary integer or pointer-like results |

These roles overlap and do not imply four distinct functions. Occurrences must not be unified solely because their represented invocation forms resemble one another.

Target identities, actual arguments, result conventions, clobbers, shared-state effects, memory ownership, and termination behavior remain unresolved. No represented no-explicit-argument invocation is established as pure or globally preserving.

## Acceptance examples

These are conditional static trace criteria, not executed tests.

1. **Opening order:** If the opening invocations return and destinations are accessible, the first stores are \(V\) at \(2P\), then the truncated shifted incoming halfword at \(P\). Final-state-only clearing is insufficient.

2. **Halfword truncation:** An incoming positive signed halfword of 2048, shifted left by five under the represented promotion, yields 65536. Its associated halfword stores contain zero.

3. **Three base samples:** If the ordered **S-B** reads yield 1, 2, and 3, the six clear destinations are 192, 64, \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\). Substituting one sample for all three changes the trace.

4. **Selector bound:** An explicit unsigned selector-byte value of 255 produces a destination of 272. This bound does not apply automatically to **S-S**, whose access width is unresolved.

5. **Captured versus reread field:** If **S-F** is captured as 7 and later changes before the shifted store, that store still uses the captured value shifted left by five. A subsequent explicit field read may observe the change.

6. **Retained shared selector:** If the late second **S-S** capture is 3 and a dependency later changes **S-S** to 9, the retained-capture word read still targets address 192, not 576.

7. **Independent fixed reads:** If address 68 yields different words after the byte writes of 8 and 5, the corresponding invocation arguments use those respective reads. The later copy reads it again. A computed read with \(E=0\) is still another access.

8. **Late destination reread:** If **S-F** changes after its late data capture but before its address-forming reread, byte data uses the earlier capture while the later destination uses the new sample multiplied by \(2^{25}\), plus 20.

9. **Terminal transition:** If the initial retained shifted value is \(2^{22}\), the first loop’s right-shifted byte write contains 1. Corresponding writes from the second iteration onward contain zero.

10. **No normal completion:** If all dependencies return and accesses succeed indefinitely, the terminal phase continues looping rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented boundary, interface, control flow, and omitted regions.
- Required incoming machine state beyond the four arguments.
- Indirect-target identities and actual ABI.
- Interpretation of paired and secondary machine results.
- Signed-overflow and signed-shift semantics.
- Shared-access widths, overlap, and alias relationships.
- Whether low numerical addresses are valid or intended.
- Byte order, alignment rules, atomicity, and concurrency semantics.
- Pointer ownership, lifetime, extent, and permissions.
- Dependency termination and nonlocal control transfer.

Initialization or reset intent remains inference, not an acceptance requirement.

## Evidence

This contract uses the supplied static representation only. Established claims concern represented access widths, numerical address relationships, capture-versus-reread dependencies, invocation boundaries, store order, shared-state transitions, and the unconditional terminal loop.

The representation reports removed regions and overlapping shared symbols. Those reports limit completeness and layout confidence; they do not establish replacement behavior.

No runtime tests, execution traces, implementation access, memory-map validation, or independent ABI validation were available. Acceptance examples express conditional obligations, not observed execution results.
