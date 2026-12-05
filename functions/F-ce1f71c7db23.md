<!-- Trusted provenance: F-ce1f71c7db23; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce1f71c7db23

## Purpose

F-ce1f71c7db23 performs an ordered sequence of external calls, memory reads, and byte-, halfword-, and word-sized writes, followed by an unconditional repeating phase. The supplied static representation contains no normal return from that phase.

The application-level purpose is not established. Initialization followed by ongoing control activity is **inferred intent**, not a guaranteed subsystem contract. The behavior cannot safely be reduced to buffer clearing: destinations depend on numeric address transformations, hidden entry state, call results, independently observed global values, and indirect memory reads.

This contract distinguishes established static relationships from **documented_only** unknowns. Its acceptance examples are conditional consequences of those relationships. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | No explicit use in the supplied body. |
| Third | 32-bit address representation | Supplies a writable halfword address and numeric operands for scaled addresses. |
| Fourth | 16 bits | Supplies repeated initial halfword payloads. |

Let \(P\) denote the third input’s numeric address bits and \(V\) the fourth input’s value. Destinations include \(P\), \(2P\), \(64P\), and \(128P\); this is not an established ordinary-array interface.

There is no displayed length, capacity, ownership flag, or error-output parameter.

### Additional entry state

The representation also consumes:

- A hidden 32-bit quantity shifted left by four for the first call.
- A hidden 16-bit quantity, denoted \(H\), shifted left by five for early stores.
- An entry control value used to derive the first call target.

The four displayed inputs therefore do not establish a complete standalone calling convention.

### Outputs and execution model

There is no displayed return value. Observable outputs comprise direct memory writes, shared-global assignments, external calls, and whatever additional effects those dependencies produce.

Access widths are 8, 16, and 32 bits. Some call results are represented as 64 bits and separated into low and high 32-bit portions. Narrow stores retain the low 8 or 16 bits.

Address formulas below describe the apparent 32-bit bit-pattern arithmetic. They do not establish portable signed-overflow or pointer-conversion semantics. Byte order, alignment rules, and address-space mapping remain **documented_only**.

For discussion, shared locations receive independent descriptive labels:

- **Seed global:** read to derive the first global-based clearing addresses.
- **Clear global:** repeatedly assigned zero.
- **Selector global:** read three times to supply byte-write address components.
- **Shared-state global:** assigned zero twice and subsequently sampled for payloads and addresses.
- **Supervisor global:** assigned a shifted unsigned call result.

These labels neither establish disjoint storage nor imply semantic roles. Exact declared widths and overlap are not fully established.

## Behavior

### Preconditions, errors, and ordering

Progress requires executable dependency targets, compatible calling conventions, returning dependencies where execution continues, and valid addresses for every represented access width.

No represented check rejects null inputs, insufficient storage, invalid call results, misalignment, or inaccessible destinations. No success test precedes consumption of call results. Faults, dependency failures, non-returning calls, and externally induced termination have no established recovery contract.

Reads and writes retain their represented occurrence and dependency relationships. Separate reads must not be merged merely because they name the same storage. Conversely, a saved snapshot remains the operand of its later use despite intervening calls; a fresh read must not replace it.

### Entry calls and initial halfword stores

Four external calls precede the first direct store:

- The first receives \(2P\) and the hidden 32-bit quantity shifted left by four.
- The second has no displayed arguments.
- The third receives \(2P\) twice.
- The fourth has no displayed arguments.

No displayed arguments does not prove absence of implicit machine-state inputs.

The following eighteen halfword stores have no intervening represented calls:

| Ordered portion | Destinations | Payloads |
|---|---|---|
| Opening pair | \(2P\), then \(P\) | \(V\), then low 16 bits of \(H \ll 5\) |
| First scaled pair | \(128P\), then \(64P\) | \(V\), then low 16 bits of \(H \ll 5\) |
| Next three scaled pairs | \(128P\), then \(64P\) | \(V\), then low 16 bits of \(P \ll 7\) |
| Final four scaled pairs | \(128P\), then \(64P\) | Zero, then low 16 bits of \(P \ll 7\) |

Aliasing is not excluded. Repeated stores remain separate accesses even when their addresses or payloads coincide.

### Three seed observations and global-derived clearing

After those stores, the seed global is read **three times before the first zero store**. Denote the observations, in read order, by \(S_1\), \(S_2\), and \(S_3\).

Their dependencies differ:

| Halfword zero-store order | Destination | Seed observation |
|---:|---|---|
| 1 | \(64S_3\) | Third read |
| 2 | \(32S_2\) | Second read |
| 3 | \(1{,}048{,}576S_1\) | First read |
| 4 | \(524{,}288S_1\) | First read |
| 5 | \(1{,}048{,}576S_1\) | First read |
| 6 | \(524{,}288S_1\) | First read |

There is no represented dependency call between these three reads or the six stores. Equality of the observations is nevertheless not established: concurrent mutation or read-sensitive storage is unresolved.

The clear global is then assigned zero. Further explicit clears occur at later call-chain boundaries. An intervening dependency may change that storage; a clear establishes an assignment, not a lasting invariant.

### Call-derived halfword state

The next region contains chains of zero-argument and result-dependent calls. Low and high portions of 64-bit results are passed onward separately. High portions also supply shifted addresses and arguments.

A recurring address basis is a high result word shifted left by sixteen. Direct halfword destinations include:

- Twice a basis and the basis itself.
- A basis plus its low 24 bits shifted right by fourteen.
- A basis multiplied by 256.
- A call-derived offset added to that 256-times address.

Payloads include zero, truncated shifts, retained halfwords, and truncated call results. There is no established contiguous record layout.

Under the apparent 32-bit model, a basis formed by a sixteen-bit left shift has a zero low halfword. Its further left shifts by eight or ten also have zero low halfwords. Those computed zero payloads do not make the corresponding stores optional.

Later in this region, a masked-and-shifted address receives a truncated external result at its doubled address and a retained halfword at its base. Related result-derived addresses receive repeated paired stores and additional clearing before another clear-global assignment and further calls.

### Zero-address and secondary-result clearing

A subsequent region explicitly establishes zero working quantities. Its arithmetic yields twelve halfword zero stores at address zero.

These are actual represented accesses, not validation failures or no-ops. If address zero faults, later phases are not reached. Whether it is writable or has special meaning is **documented_only**.

Further calls produce a primary pointer-like result, followed by zero halfword stores at twice its numeric value and at the value itself.

Four secondary result-channel values then supply additional destinations. The first three groups each contain four halfword zero stores alternating doubled address and base address. The fourth contains two stores, doubled address then base.

The secondary channels’ ABI meaning is unresolved. Their use as addresses is established, but their validity and ownership are not.

The shared-state global receives its **first explicit zero assignment** after these groups.

### Long selector-update and word-update region

Many later byte writes use an unsigned selector read from a computed address. Its numeric value, widened without sign extension, supplies a destination at selector plus 17. These particular destinations range from 17 through 272 inclusive.

Payloads include low bytes of words and shifted results; other writes clear the selected byte. Calls frequently intervene before a later selector read. When a selector is re-read, the new observation determines the new destination, even if the earlier observation selected somewhere else.

Computed selector-read addresses include scaled call results plus 1, scaled evolving address quantities plus 1, and addresses derived from earlier selectors. Some payload words come from a retained address plus 4 while the selector address depends on a related address advanced by 8 and scaled by 1,024.

Word writes commonly use scaled destinations plus 20. Payloads include zero, widened selectors, scaled call results, retained values, and masked or shifted fragments. The recurring offsets 1, 17, and 20 do not prove a universal structure layout.

During this long region, the selector global supplies the **first of three distinct global-based byte destinations**:

- Its current value is read and widened to a 32-bit quantity.
- Zero is written at that value plus 17.
- The saved observation also supplies later call arguments.
- After intervening calls and another payload update, it supplies the address of a byte read at twice the observation plus 1; that byte selects another clearing destination.

This global observation is not interchangeable with the ordinary computed-address byte selectors surrounding it.

### First shared-state snapshot

Much later than its first zero assignment, the shared-state global is read. This observation is retained across several external calls.

A subsequent word store uses that retained value shifted left by five, at four times a later call result plus 20. It does **not** re-read the global for its payload, and the payload is not necessarily zero: dependencies have run since the earlier assignment.

Other nearby updates include paired byte writes at offsets 17 and 1, result-scaled word destinations, and additional selector re-reads.

### Ordered status bytes and three fixed-address reads

A retained base supplies two ordered status-byte writes: **8 at base plus 17**, then, after external calls, **5 at the same base plus 17**.

There are three independent 32-bit reads at fixed address 68:

| Occurrence | Relative position | Consumer |
|---|---|---|
| First | After the byte write of 8 | An argument to the following dependency call |
| Second | After intervening calls and the byte write of 5 | An argument to a different dependency call |
| Third | Much later, after further updates and call chains | Payload of a word store at eight times a later result plus 20 |

The first two reads are separated by call boundaries; the third is not a reuse of either earlier observation.

A separate later word read uses a **computed address plus 68**. Its base is a retained fragment formed by masking a result to 30 bits and shifting right by twenty. That read supplies a word-store payload at four times a later call result plus 20. It is distinct from the three fixed-address reads, even if a particular computed base is zero.

### Multiword reads and later byte updates

Later memory groups have established four-byte spacing:

- A word at a derived base supplies a scaled selector-read address.
- The following word, at base plus 4, supplies a byte payload and shifted call arguments.
- An address twelve bytes beyond the base is passed to a dependency.

The function also writes a byte at four times a result plus 28, with the low byte of that scaled result as payload. Selector-based clearing follows, including repeated selector reads separated by calls.

These relationships establish access widths and offsets, not allocation boundaries, ownership, or complete object layouts.

### Second shared-state assignment and separate later observations

After further multiword and selector operations, the shared-state global receives its **second explicit zero assignment**.

The subsequent sequence preserves several distinct observations:

1. **Post-assignment snapshot.** External calls run, then a word is explicitly cleared at four times a call result plus 20. Only after that store is the shared-state global read again. Denote this saved value by \(T\).

2. **Low-byte destination.** More calls run. The selector global is read a **second time**, and the low byte of \(T\) is written at that observation plus 17. The same saved \(T\) supplies call arguments through a left shift by two and, later, an unsigned right shift by six.

3. **Fragment destination.** After further calls, the selector global is read a **third time**. The low byte of \(T\) shifted unsigned right by twenty-two is written at this third observation plus 17.

4. **Retained address dependency.** The third selector-global observation is retained across another call chain. A word is then read at **64 times that retained observation**. Denote the resulting word by \(W\). A word store writes \(W\) at \(4W+20\).

5. **Independent destination snapshot.** After that store, the shared-state global is independently read again. Its current value supplies the destination \(33{,}554{,}432\) times that observation, plus 20. This destination is retained across intervening calls before receiving \(W\).

Thus \(T\) supplies saved payloads and arguments, while the final independent shared-state observation supplies a scaled destination. Neither is implied to equal zero or the other observation. The third selector-global observation likewise remains distinct from the second and from the later shared-state read.

### Supervisor update and final repeating phase

A later unsigned 32-bit call result is shifted right by eighteen and assigned to the supervisor global. Under that width model, the assigned value is at most 16,383.

Further calls, selector reads at address 1, and word stores precede the final loop. A retained index is explicitly zero and remains zero in the represented loop, so its selector-read address is 1.

Immediately before the loop, a call-derived word shifted left by two supplies a byte payload. A byte read at address 1 selects the destination at selector plus 17.

Each iteration contains a call chain, a fresh selector read at address 1, a byte write at the newly selected destination plus 17, and another call chain producing shifted arguments for the next iteration.

The first iteration writes the low byte of the retained pre-loop shifted word after an unsigned right shift by twenty-two. The retained payload is then explicitly zeroed. Every subsequent iteration writes zero, provided execution continues. Updated call-derived arguments do not restore the zeroed payload.

There is no represented exit condition.

## Side effects

The function directly performs ordered 8-, 16-, and 32-bit writes, shared-global assignments, and reads that influence later addresses, payloads, and arguments.

Repeated accesses may be observable through aliasing, shared memory, special address mappings, or faults. No particular hardware interpretation is established.

There is no represented allocation, release, ownership transfer, locking protocol, rollback, or diagnostic emission by this function itself. Dependencies may perform any of those actions; their contracts are unknown.

The sequence is not atomic. If execution stops, earlier effects may already have occurred.

## Dependencies

**F-opaque-01** denotes the unresolved dependency-call family. It is a documentation label for a set of call sites, not proof that those sites share one callee.

Established interactions include:

- An entry-relative call target and later computed targets.
- Zero to four displayed argument positions.
- Consumption of 32-bit and split 64-bit results.
- Consumption of secondary result channels.
- Calls interleaved with direct memory accesses and saved-snapshot uses.

For every member, semantic purpose, actual signature, calling convention, global preservation, memory ownership, release behavior, failure behavior, and termination are **documented_only**. No dependency is assumed to preserve globals or leave previously read memory unchanged.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial repetition.** With valid distinct destinations and returning entry calls, \(128P\) receives four halfword writes of \(V\), followed by four zero writes. Interleaved writes to \(64P\) remain required.

2. **Truncation.** If \(H\) has only bit 11 set, the low 16 bits of \(H \ll 5\) are zero. The corresponding stores still occur.

3. **Independent seed reads.** If the three seed observations are 1, 2, and 3, the first two clearing destinations are 192 and 64. The remaining four alternate 1,048,576 and 524,288. Substituting one seed snapshot fails this dependency requirement.

4. **Null access.** If \(P=0\) and entry calls return, the initial halfword stores target address zero without a represented null-error branch.

5. **Unsigned selector.** A computed selector byte of 255 selects destination 272, not a negative-address interpretation.

6. **First shared-state snapshot.** If the first later shared-state read returns 3, and dependencies subsequently change the global to 9, its designated word-store payload remains 96 under the apparent 32-bit model.

7. **Second snapshot and selector separation.** If \(T=4{,}194{,}305\), the second selector-global observation is 10, and the third is 20, the snapshot writes carry byte value 1 to addresses 27 and 37. The subsequent retained-selector word read is at address 1,280.

8. **Independent scaled destination.** If the final shared-state observation is 2, its retained destination is 67,108,884. Later dependency mutation does not replace that saved destination.

9. **Fixed-address observations.** If the three fixed-address-68 reads observe 11, 22, and 33, the two designated call arguments use 11 and 22 respectively, while the later word-store payload uses 33.

10. **Loop transition.** If address 1 continually contains 7, loop byte writes target address 24. The first payload uses the retained shifted fragment; subsequent payloads are zero. Returning calls and valid accesses do not cause normal completion.

## Uncertainties

The following remain **documented_only**:

- Completeness and accuracy of the supplied interface and represented control flow.
- Hidden-input and secondary-result ABI interpretation.
- Exact overflow, conversion, alignment, and byte-order semantics.
- Shared-global widths, overlap, and asynchronous mutation rules.
- Dependency effects, ownership contracts, and termination.
- Validity or intended meaning of scaled and zero addresses.
- External fault recovery or termination mechanisms.
- Application-level meaning of the activity.

These unknowns do not erase established read occurrences, snapshot uses, widths, or call boundaries.

## Evidence

The contract rests solely on the supplied static representation: input and access widths, ordered direct accesses, three initial seed reads, three selector-global observations, separate shared-state snapshots, three fixed-address-68 reads, the distinct computed-offset-68 read, call-result splitting, and the unconditional final loop.

The accompanying material reports omitted unreachable regions and overlapping global symbols. Those reports limit whole-program interpretation and exact storage-boundary claims.

No implementation inspection beyond the supplied material, independent ABI recovery, runtime execution, or tests were performed. All acceptance examples remain conditional static consequences.
