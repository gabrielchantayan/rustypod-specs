<!-- Trusted provenance: F-dba061dcf6a8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dba061dcf6a8

## Purpose

F-dba061dcf6a8 performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-storage updates, followed by unconditional repetition. The supplied static representation exposes no normal return.

**Established static evidence:** direct memory accesses include 8-bit, 16-bit, and 32-bit operations. Addresses and payloads depend on explicit arguments, incoming machine state, dependency results, auxiliary call-associated outputs, and existing memory. Repeated accesses and captures separated by calls are significant.

**Inferred intent:** portions resemble initialization or state programming. No device, protocol, register map, or successful initialization condition is established.

This contract specifies the relationships below without claiming a complete event trace for every long preliminary or intermediate region. Explicitly identified coverage gaps are **documented_only**; they do not make omitted operations optional.

Every later behavior is conditional on reaching it, earlier dependencies returning, and the execution environment supporting the required accesses.

## Interface

### Explicit arguments

| Position | Represented width or form | Established use |
|---|---|---|
| First | 32 bits | No explicit consumption in the body. |
| Second | 32 bits | No explicit consumption in the body. |
| Third | Pointer to 16-bit storage; converted into 32-bit numeric arithmetic | Supplies call arguments, computed addresses, and narrowed payloads. |
| Fourth | 16 bits | Supplies an early repeated-store payload. |

For this contract, **P** denotes the third argument’s numeric address and **V** the fourth argument’s 16-bit value. These are specification notation, not implementation identifiers.

The third argument is not established to identify an array. No capacity, length, traversal bound, or ownership transfer accompanies it. Two writable bytes at P are insufficient to satisfy the access requirements: numeric addresses such as 2P, 64P, and 128P are also used.

Unused explicit arguments do not establish that entry machinery or unresolved callees cannot observe their incoming machine state.

### Implicit inputs and shared storage

Implicit inputs include an incoming control-flow value, an incoming byte-sized machine-state value, dependency results, auxiliary outputs, and memory contents.

Neutral storage labels distinguish represented accesses:

- **Branch storage:** a 32-bit value captured before the low-thirty-bit branch.
- **Clearing storage:** the quantity read three times for an early 16-bit clearing group.
- **Reset storage:** a shared location explicitly assigned zero five times.
- **State storage:** initially assigned zero, later captured for a shifted word payload, then cleared and reread.
- **Selector storage:** a separately represented shared quantity read at three later selection points.
- **Word storage:** a 32-bit quantity read twice for dependency arguments and later for a store payload.
- **Report storage:** receives an unsigned dependency result shifted right by eighteen.

These labels do not establish disjoint locations. A Reset-storage assignment does not establish the value of Selector, State, or Word storage. Widths not exposed by the represented access, and all overlap relationships, remain unresolved.

### Outputs, preconditions, and ownership

No returned value, error result, or normal completion is specified.

Required environmental conditions include callable indirect destinations and accessible computed locations of the appropriate widths. No null check, bounds check, alignment check, allocation, release, rollback, or ownership transfer is established.

Dependencies may modify shared storage or change memory lifetime. Their preservation of globals, ownership behavior, and termination must not be assumed.

## Behavior

### Widths, arithmetic, and selection

Most integer and address calculations are represented with 32-bit operands. Some dependencies produce represented 64-bit results; their low and high 32-bit halves are consumed separately. This does not establish a memory-resident return record.

Byte stores retain the low eight payload bits; 16-bit stores retain the low sixteen. Byte selectors are interpreted unsigned. A selected destination equal to a byte selector plus 0x11 therefore lies between numeric addresses 0x11 and 0x110 inclusive.

Explicit unsigned right shifts are zero-filling. Signed overflow, signed left shifts, pointer conversion, address wrapping, alignment, and endianness require an execution model not supplied here. Simplifications involving overflowing scaling are conditional on 32-bit bit-vector arithmetic. No saturation or overflow-reporting path is visible.

Computed addresses are numeric addresses, not established object-relative offsets.

### Preliminary calls and conditional capture

A long indirect-call region precedes the input-derived 16-bit stores. Many calls have no explicit arguments; others receive four times preceding results. Several results determine byte destinations through a left shift of three. Those destinations receive the incoming machine-state byte. Some following calls receive two copies of the corresponding result shifted left by fourteen.

The conditional stage establishes this order:

1. A dependency produces an unsigned 32-bit result.
2. Branch storage is read and retained unconditionally.
3. The incoming byte is stored at the result shifted left by three.
4. The result’s low thirty bits are tested.

Additional processing occurs exactly when those thirty bits are all zero. It includes a call receiving zero and, after intervening calls, a call receiving the previously captured Branch-storage value shifted left by two.

An aliasing byte store cannot change that retained argument retrospectively. The capture is not conditional and does not occur after the byte store.

Both branches continue through further indirect processing. Rejoining control flow does not establish identical subsequent indirect destinations.

Later in the preliminary region, one byte destination uses a result shifted left by twenty-three; a following call receives two explicit zeros. Additional shift-by-three byte stores also occur before input programming.

**Documented_only coverage gap:** the complete preliminary call multiplicity, target sequence, and argument trace are not enumerated. Those calls and their ordering remain part of the represented behavior.

### Input-derived 16-bit stores

Calls receive transformations including 2P and P shifted left by six. A subsequent uninterrupted group contains eighteen 16-bit stores:

- V at 2P.
- The low sixteen bits of P shifted left by fifteen at P.
- Eight alternating pairs, each targeting 128P and then 64P.

| Pair | Payload at 128P | Payload at 64P |
|---|---|---|
| 1 | V | Low sixteen bits of P shifted left by fifteen |
| 2–4 | V | Low sixteen bits of P shifted left by seven |
| 5–8 | Zero | Low sixteen bits of P shifted left by seven |

No calls intervene within this group. Coincident destinations do not reduce the store count.

Under bit-vector arithmetic, the shift-by-fifteen narrowed payload is zero for even P and 0x8000 for odd P. The representation supplies no alignment guard.

### Clearing and intermediate 16-bit programming

Clearing storage is read three separately represented times before the first clearing store. The first value is retained for four later stores; the second supplies a base multiplied by 32; the third supplies a base multiplied by 64.

Six 16-bit zero stores follow, ordered as:

- Third read multiplied by 64.
- Second read multiplied by 32.
- First read multiplied successively by 1,048,576; 524,288; 1,048,576; and 524,288.

No dependency call intervenes. The representation does not require the three reads to produce equal values.

Reset storage is assigned zero after this group. Two further zero assignments occur during ensuing indirect processing, separated by calls. A fourth follows later high-result-derived programming; a fifth follows the explicit-zero group below.

Intermediate 16-bit programming consumes high halves of represented 64-bit results, often shifted left by sixteen. Address forms include twice a retained base, the base itself, the base plus its low twenty-four bits shifted right by fourteen, and 256 times a base plus a dependency-produced offset. Payloads include zero, retained 16-bit quantities, and narrowed shifted values.

A later uninterrupted explicit-zero group contains twelve 16-bit zero stores. Its computed destinations all simplify to numeric address zero. There is no guard; this does not establish whether address zero faults.

Subsequent zero programming includes:

- One pair at twice a dependency-produced base, then that base.
- Three successive auxiliary-output stages, each receiving two such pairs.
- A fourth auxiliary-output stage receiving one pair.

After the final pair, State storage is assigned an expression derived from an explicitly zero unsigned retained value; that assignment is zero.

**Documented_only coverage gap:** the complete intermediate high-result-derived store trace and call arguments are not enumerated. Auxiliary-output conventions and protocol meaning remain unknown.

### Long selected-byte region

A following dependency chain produces a result whose value multiplied by four, plus 0x14, receives a 32-bit zero.

The ensuing finite region repeatedly obtains byte selectors and writes to selector plus 0x11. Payloads include scaled dependency results, low bytes of 32-bit reads, and zero.

Many payload reads use a retained base plus four. Related selector addresses use an advanced base multiplied by 1,024, plus one. A subsequent clear may reread the selector after calls or obtain a selector from another computed address. It is not necessarily a clear of the earlier destination.

The **first Selector-storage read** occurs in this region. Its value plus 0x11 receives byte zero. That captured value also feeds later call arguments and address generation. It must not be replaced with an assumed Reset-storage value.

**Documented_only coverage gap:** the full finite selection chain between the first selected-byte write following initial State assignment and the last selector clear before the next word-programming region is not enumerated. Changing bases, read multiplicities, and call arguments within that interval remain documentary limits.

### Retained word payloads and later programming

A retained selector value is stored as a 32-bit word at four times itself, plus 0x14. After calls, the same retained value is stored at four times a fresh result, plus 0x14.

Another result supplies a payload equal to four times itself. That payload is stored at sixteen times the result, plus 0x14. Before the next call, a word is read at payload plus 0x14 and shifted for a call argument. After calls, the retained payload is propagated to four times a fresh result, plus 0x14.

A further word read uses the earlier result’s low thirty bits shifted right by twenty, plus 0x14. The captured word supplies two selected byte payloads: its low byte, then its unsigned shift by twenty-two narrowed to a byte. Calls and a fresh selector read separate them. Their selector address is sixteen times the earlier result, plus one.

A retained pointer is subsequently dereferenced as a 32-bit word. The read value multiplied by 1,024 becomes a stored payload and a further word-read base. After calls, that payload is propagated to four times a fresh result, plus 0x14. A retained word shifted unsigned-right by twenty-two determines another word-read address plus 0x14.

Two direct byte stores target a resulting base plus 0x11 and then plus one. Another pair, separated from the first by calls, uses 128 times a dependency result and the same offset order. Payloads are retained narrowed values, not fresh reads of the earlier words.

A later word store targets four times a represented 64-bit result’s high half, plus 0x14. Its payload is a retained result’s low thirty bits shifted right by twenty and then left by five.

Immediately afterward, State storage is captured. Following calls, that captured value shifted left by five is stored at four times a fresh result, plus 0x14. Dependency changes to State storage do not alter the captured payload.

**Documented_only coverage gap:** the subsequent region, beginning with a word store at a retained result multiplied by 512, plus 0x14, and ending before auxiliary-output-selected clearing, is not completely enumerated. Established events within it include:

- Further word stores using multipliers four, sixteen, and 4,096, plus 0x14.
- Selected byte writes and fresh selector reads across calls.
- A word read at a retained base, followed by byte value 8 at base plus 0x11.
- A first Word-storage read used as a dependency argument.
- After calls, byte value 5 at the same base plus 0x11.
- A second, fresh Word-storage read used as another dependency argument.

The two Word-storage reads need not agree.

### Computed records and the offset-0x1C store

After auxiliary-output-derived selected clearing and further calls, a computed record address supplies a 32-bit base. A word at offset four supplies a byte payload. A selector at 1,024 times the captured base, plus one, selects the destination for that payload’s low byte.

The record address plus twelve is passed to a dependency. After calls, the selector is reread and its newly selected destination receives zero. The offsets establish individual accesses, not a complete record type or ownership contract.

A later result supplies a scaled value equal to four times itself. Its low byte is written directly at that scaled value plus **0x1C**. Without an intervening call, a selector is read at the original result multiplied by 0x800000, plus one, and selects a zero-byte destination. After calls, that selector address is read again for another selected zero store.

Further calls precede another record access. Words at offsets zero and four supply a retained base and retained payload. A selector at 1,024 times that base, plus one, selects a write of the payload’s low byte.

Calls consume the record address plus twelve and shifted information. Afterward, the selector is reread for a write of the retained payload unsigned-shifted right by twenty-two and narrowed to a byte. The payload word is not reread for that write.

### State clearing and final word propagation

State storage is assigned zero again. Calls intervene before a fresh-result-derived 32-bit zero store at four times that result, plus 0x14. **State storage is reread only after that store.** Calls or an aliasing computed store may have changed it.

After further calls, the **second Selector-storage read** selects a destination plus 0x11 for the captured State value’s low byte. Dependencies receive transformations including that retained value shifted left by two and unsigned-right by six.

After calls, the **third Selector-storage read** is separately captured. Its value plus 0x11 receives the low byte of the retained State value shifted right by twenty-two.

Following more calls, 64 times the third captured selector supplies a 32-bit read address. The read word is stored at four times its own value, plus 0x14.

State storage is then freshly read for address generation. That new value multiplied by 0x2000000 determines a destination retained across calls. The previously captured word is subsequently stored there plus 0x14.

A later result supplies two selected byte payloads using fresh selectors from the retained word’s numeric value plus one: first the result shifted left by two, then, after calls, its low thirty bits shifted right by twenty.

The next propagation group performs these ordered effects:

- A **third Word-storage read** supplies a store at eight times a result, plus 0x14.
- That result’s low thirty bits shifted right by twenty form a retained index.
- After calls, a separate word read at index plus 0x44 supplies a store at four times a fresh result, plus 0x14.
- After calls, a selector at four times the earlier result, plus one, selects a byte write of the index.
- After further calls, that selector is reread for a selected zero write.

The index-plus-0x44 read is not interchangeable with the third Word-storage read.

### Reporting and terminal preparation

An unsigned dependency result shifted right by eighteen is assigned to Report storage and retained. Its value is at most 0x3FFF; a subsequent unsigned shift right by nineteen therefore yields zero.

Two byte-zero stores independently obtain selectors from numeric address one, with calls between them. The second selector is retained for a later 32-bit store at four times an auxiliary output, plus 0x14.

Another unsigned result is shifted right by eighteen and passed onward. Shifting that retained value unsigned-right by nineteen likewise yields zero.

A subsequent 32-bit store writes zero at four times a fresh result, plus 0x14. **Exactly two result-derived word-store/propagation groups follow:**

| Group | Initial 32-bit store | Propagation after intervening calls |
|---|---|---|
| First | Four times its result, at sixteen times that result plus 0x14 | Same retained payload, at four times a fresh result plus 0x14 |
| Second | Four times its own result, at sixteen times that result plus 0x14 | Same retained payload, at four times another fresh result plus 0x14 |

Thus, this interval contains five direct 32-bit stores: the zero-payload store and four stores belonging to the two groups.

After the second propagation and subsequent calls, the next result shifted left by two supplies the terminal sequence’s initial payload. It does **not** begin a third word-store group.

### Terminal repetition

A retained index is explicitly zero. The initial payload’s low byte is written to a destination selected by a byte read from numeric address one. The full initial payload is separately retained.

Each iteration contains ten indirect calls, with one selector-read/write event between the first five and last five:

- The first call receives the current payload and the preceding selector shifted left by eighteen.
- Four further calls precede a fresh selector read at address one.
- The selected write uses the separately retained byte-write source unsigned-shifted right by twenty-two, narrowed to a byte.
- Five further calls follow; the last result shifted left by two becomes the next current payload.
- The separately retained byte-write source becomes zero.

The first iteration therefore uses the initial payload for its shifted byte write. From iteration two onward, the selected byte payload is zero. Current payloads and dependency arguments may nevertheless continue changing.

There is no exit test, normal return, cancellation branch, or recovery path.

## Side effects

Direct effects comprise indirect calls, computed memory reads and writes, shared-storage assignments, and nontermination if terminal repetition is reached and continues progressing.

Repeated stores remain separate events even when destinations coincide. Captured values remain distinct from later rereads. Call boundaries prevent assuming stable globals or selectors.

Interruption or an unsupported access may leave earlier effects in place. No cleanup, transaction, rollback, or restoration obligation is visible. Thread safety, reentrancy, synchronization, and dependency-induced lifetime changes are **documented_only**.

## Dependencies

F-dba061dcf6a8 is the only supplied opaque function identity. No separate opaque IDs are supplied for the indirect callees; none are invented.

Dependency identities, machine interfaces, error conventions, global effects, ownership effects, and termination behavior remain **documented_only**. An absent explicit argument does not establish an absent machine-state input. Represented 64-bit results and auxiliary outputs do not establish public return layouts.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Branch capture survives aliasing.** If the preliminary byte store overlaps Branch storage, additional branch processing still uses the value captured before that store.

2. **Low-thirty-bit condition.** Results 0 and 0x80000000 select the additional processing; 0x80000001 does not. The Branch-storage capture and byte store precede the decision in every case.

3. **Input programming count.** For V = 0x1234, the eight stores at 128P carry four copies of 0x1234 followed by four zeros. Each has its specified following 64P store; the complete group contains eighteen stores.

4. **Retained State payload.** If State storage is 3 at the shifted-payload capture and later becomes 9 during calls, the relevant word store uses 3 shifted left by five.

5. **Post-clear capture.** If State storage changes after its later zero assignment but before its post-store reread, the captured payload uses the reread value, not an assumed zero.

6. **Independent selector captures.** Different second and third Selector-storage values select potentially different byte destinations. The later word-read address uses 64 times the third captured value despite intervening calls.

7. **Offset 0x1C.** A relevant result of 2 produces a byte store of 8 at address 0x24 before the immediately following selector read and selected zero store.

8. **Fresh Word-storage reads.** Three different Word-storage values are permitted at the three named reads. The later index-plus-0x44 read is independently observable.

9. **Two terminal-preparation groups.** Assuming nonoverflowing arithmetic, let the two group-producing results be 2 and 3, and their propagation results be 5 and 7. Their ordered word stores carry 8 at 0x34, 8 at 0x28, 12 at 0x44, and 12 at 0x30. If the next payload-producing result is 9, it supplies terminal payload 36, not a third word-store pair.

10. **Terminal payload transition.** With initial payload 0x00400000, the first loop-selected byte payload is 1. Subsequent loop-selected payloads are zero. Selectors may change between every read, including through aliasing writes.

## Uncertainties

The following remain **documented_only**:

- Dependency identities, calling conventions, auxiliary outputs, and failures.
- Signed-overflow, signed-shift, pointer-conversion, alignment, and address-wrap behavior.
- Shared-storage widths where unexposed, overlap, and aliasing.
- Memory mappings, especially numeric addresses zero and one.
- Device or protocol semantics.
- Ownership, allocation, release, concurrency, and synchronization.
- Reliability of the represented function boundary and terminal control flow.
- Complete event traces within the explicitly delimited coverage gaps.

Coverage gaps are documentation limits, not permission to remove or reorder represented operations.

## Evidence

This contract relies on the supplied static representation, not the authority of prior prose, comments, or reviewer feedback.

Established evidence consists of represented widths, explicit arithmetic, capture placement, direct-access order, call boundaries, and unconditional terminal repetition. In particular, the reporting tail contains one zero-payload word store, two word-store/propagation pairs, and then production of the initial terminal byte payload.

Initialization-like purpose is inferred, not established. Execution-model assumptions and unresolved dependency behavior are identified separately.

No runtime execution or tests have been performed. No dependency implementation or external implementation material has been inspected. No trusted provenance hash is asserted.
