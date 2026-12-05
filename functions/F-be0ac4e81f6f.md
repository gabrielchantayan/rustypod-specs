<!-- Trusted provenance: F-be0ac4e81f6f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-be0ac4e81f6f

## Purpose

F-be0ac4e81f6f performs an extended sequence of indirect dependency calls and direct memory accesses, followed by an unconditional repeating call-and-write phase. The supplied static representation shows no normal return.

The established behavior is low-level state manipulation: numerically transformed addresses, repeated 16-bit stores, byte-selected destinations, 32-bit reads and stores, and shared-state assignments. No application-level purpose is established.

**Inferred intent:** Repeated clearing and paired writes could represent initialization or device control. Neither interpretation is a behavioral guarantee.

This contract describes effects conditional on execution reaching them. It does not assume that dependencies return, preserve shared storage, preserve ownership, or leave earlier writes intact.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---|---|
| First | 32 bits | No explicit use in the supplied body |
| Second | 32 bits | No explicit use in the supplied body |
| Third | Pointer to a 16-bit quantity; also treated as a 32-bit numeric address | Supplies initial and scaled write destinations |
| Fourth | 16 bits | Supplies repeated opening-store payloads |

The absence of explicit uses for the first two arguments does not establish their irrelevance to unresolved dependencies or the actual calling convention.

### Additional entry state

The behavior also depends on:

- An additional machine word shifted left by four for the first dependency call.
- An additional 16-bit value shifted left by five for opening stores.
- Entry control-flow state used to form the first indirect target.
- Shared-memory contents.
- Primary and secondary result-channel values from dependencies.

The exposed arguments therefore do not define a self-contained portable interface.

### Outputs and completion

There is no explicit return value and no displayed normal completion path. Observable outputs consist of dependency invocations, direct memory reads and writes, and shared-state changes.

An invalid access, nonreturning dependency, or external interruption can prevent later effects. No explicit error-reporting channel is shown.

### Widths and arithmetic

Addresses and most intermediate values are represented as 32-bit words. Direct accesses have widths of 8, 16, or 32 bits. Narrow stores retain the low bits matching the store width. Explicit unsigned right shifts are logical.

For formulas in this contract, address multiplication, addition, and left shifts use a **32-bit machine-width interpretation**, retaining the low 32 bits. This interpretation permits arithmetic reasoning about the displayed operations; exact instruction-level overflow and pointer semantics remain **documented_only**.

Some results are represented as a 64-bit carrier containing two 32-bit components. Their extraction is established in the representation; the actual external return convention is not verified.

Byte order, access alignment requirements, memory permissions, and the memory map are unknown. Valid execution requires every reached instruction target and memory access to be supported by the environment. No checks enforce those preconditions.

## Behavior

### Opening calls and halfword stores

Four indirect calls precede the first direct store:

1. The entry-state-derived dependency receives twice the third argument’s numeric address and the additional entry word shifted left by four.
2. A subsequent dependency has no displayed explicit arguments.
3. Another receives twice the third argument’s address in both displayed argument positions.
4. Another has no displayed explicit arguments.

A call with no displayed arguments does not establish a verified zero-argument interface.

Let \(P\) be the third argument’s numeric address, \(V\) the fourth argument, and \(E\) the low 16 bits of the additional 16-bit entry value shifted left by five. The opening halfword-store trace is:

| Order | Destination | Payload |
|---|---|---|
| First | \(2P\) | \(V\) |
| Second | \(P\) | \(E\) |
| Third | \(128P\) | \(V\) |
| Fourth | \(64P\) | \(E\) |
| Next three pairs | \(128P\), then \(64P\) | \(V\), then low 16 bits of \(128P\) |
| Final four pairs | \(128P\), then \(64P\) | Zero, then low 16 bits of \(128P\) |

No dependency call intervenes within this store sequence. These destinations are numeric transformations, not established array offsets. Repeated or aliased stores remain distinct events.

### Three shared-base reads and six clearing stores

Before the next clearing store, the representation reads the same shared 32-bit base storage **three separate times**, in order. Call their captured values \(B_1\), \(B_2\), and \(B_3\).

All three reads precede the first clearing store. Their uses differ:

| Store order | Halfword destination | Payload |
|---|---|---|
| 1 | \(64B_3\) | Zero |
| 2 | \(32B_2\) | Zero |
| 3 | \(1{,}048{,}576B_1\) | Zero |
| 4 | \(524{,}288B_1\) | Zero |
| 5 | \(1{,}048{,}576B_1\) | Zero |
| 6 | \(524{,}288B_1\) | Zero |

No dependency call is displayed between these reads and stores. Nevertheless, the representation establishes three reads, not one read reused six times. Read-sensitive storage or external mutation can make their distinction observable.

### Early shared clearing and result preparation

A shared reset-like location is assigned zero after those six stores. Further explicit assignments of zero to that location occur between later call groups.

The early groups pass combinations of zero, earlier results, and shifted results. One result is shifted left by eight and passed alongside its unshifted value. Other results are forwarded into later argument positions. Paired-result calls contribute both 32-bit components to later invocations.

No displayed status check conditions continuation. A shared clearing assignment establishes a write at that point, not a promise that subsequent dependencies leave the location zero.

### Result-derived halfword phase

Six successive address groups derive an address \(A\) from a dependency-result component shifted left by 16. Define the recurring masked destination as

\[
M(A)=A+((A\mathbin{\&}\mathtt{0x00ffffff})\gg14).
\]

Each group uses its own captured address; later dependency results must not replace earlier captures.

The first group writes, in order:

- Zero at \(2A\).
- Zero at \(M(A)\).
- The low 16 bits of \(4A\) at \(2A\).
- The low 16 bits of \(256A\) at \(A\).

The second group writes zero at \(2A\), the preceding retained halfword at its new \(M(A)\), zero again at \(2A\), and the low 16 bits of its own \(256A\) at \(A\).

Each of the remaining four groups first writes at \(2A\), then at \(M(A)\). Additional dependency calls produce a displacement \(D\), after which the group writes at \(256A+D\), then at \(256A\).

The first displaced payload is the low 16 bits of

\[
((A\mathbin{\&}\mathtt{0x3fffffff})\gg20)\ll15.
\]

The subsequent three displaced payloads are explicitly zero. Retained halfwords are carried between groups where represented.

**Arithmetic consequence under the stated width model:** Because each \(A\) has its low 16 bits clear, the halfword payloads derived from \(A\), \(4A\), \(256A\), or \(1024A\) are zero. The extracted-bit payload above can instead be \(\mathtt{0x8000}\); it depends on bit 20 of \(A\). These facts do not eliminate any store.

After the sixth group, a derivative address \((A\mathbin{\&}\mathtt{0x00ffffff})\gg8\) receives a pair of halfword stores: twice the derivative address receives the low halfword of the latest displacement, then the derivative itself receives the retained halfword. Two further pairs write that displacement halfword at \(2A\), then zero at \(A\). Finally, four zero halfword stores alternate between \(8{,}388{,}608(A\gg16)\) and \(4{,}194{,}304(A\gg16)\).

### Zero-address and secondary-result stores

A later section explicitly sets working values to zero and invokes dependencies without replacing those represented values. Its subsequent address expressions therefore produce **twelve halfword stores of zero at numeric address zero**.

These accesses are not specified as no-ops. Whether address zero is writable, faulting, or device-backed is environmental.

Another group obtains an address from a primary dependency result and writes zero at twice that address, then at the address itself.

Four further groups use secondary result-channel addresses. The first three each perform two pairs of zero halfword stores, doubled address first and original address second. The fourth performs one pair. The validity of the secondary-channel interpretation remains **documented_only**.

### Byte-selected access and word-storage patterns

The middle portion interleaves dependency groups with byte reads, byte stores, word reads, and word stores.

A recurring byte-selected operation reads an unsigned 8-bit selector from a calculated address and stores one byte at the selector’s numeric value plus 17. Such destinations range from 17 through 272 inclusive.

Payloads include zero, low bytes of shifted dependency results, low bytes of word reads, and low bytes obtained after logical right shifts by 22. Selector sources include scaled addresses plus one, values derived from previous selectors, dependency results, and shared selector-like storage.

Required selector reads remain separate across dependency calls. A repeated selector-source address does not imply a stable selector value.

Other established access patterns include:

- Word stores and reads at scaled addresses plus 20.
- Word reads at a calculated address plus four, with the low byte used later.
- Direct byte stores at a calculated base plus 17 and then plus one.
- A byte store at a calculated base plus 28.
- Numerous word-store payloads derived from captured results, scaled addresses, or later memory reads.

A particular pointer-based pattern reads a word at offset zero and a word at offset four. It also forms the address at offset twelve and passes that address to a dependency. **No accessed word field at offset eight is established.** Forming and passing the offset-twelve address does not itself establish a direct read or write there.

These observations do not establish a complete record layout or bounds.

### Fixed-address reads at 0x44

Three distinct 32-bit reads from numeric address \(\mathtt{0x44}\) are established at separate stages:

1. After a calculated byte field at offset 17 is set to 8, the first read supplies an argument to a call group. That call also receives a previously captured word, shifted left by ten, in two displayed positions.
2. After intervening dependencies, the same byte field is set to 5. A **fresh** read from \(\mathtt{0x44}\) supplies an argument to a different call group, alongside a dependency result shifted left by two.
3. Much later, another **fresh** read from \(\mathtt{0x44}\) supplies the payload of a 32-bit store at \(8R+20\), where \(R\) is a captured dependency result.

The second and third reads cannot be replaced with the first captured value. Intervening dependencies may change that storage.

Following the third fixed-address read and further calls, the function performs a **different word read**, at

\[
\mathtt{0x44}+((R\mathbin{\&}\mathtt{0x3fffffff})\gg20).
\]

Its value supplies a word store at four times a later dependency result plus 20. The displacement ranges from zero through 1023, so this calculated read can coincide with \(\mathtt{0x44}\), but need not. It remains a separate read even when the addresses coincide.

### Late shared-state activity

A shared scratch-like location is assigned zero early in the byte-oriented portion and again later. Subsequent reads capture its contents after intervening dependency calls. Those reads are not interchangeable with the earlier assignments.

A shared selector-like quantity is read multiple times to determine byte-write destinations. Its exact storage width and overlap relationships are unresolved.

A 32-bit dependency result logically shifted right by 18 is assigned to another shared location. The assigned value is between zero and 16,383. A later right shift by 19 of the **captured value** therefore yields zero; this does not depend on the shared location remaining unchanged.

Additional word stores and selector-based byte stores precede terminal repetition.

### Unconditional repeating phase

Before the loop, the function reads an unsigned byte at numeric address one. At that selector plus 17, it stores the low byte of a dependency-derived word shifted left by two.

Every loop iteration then performs:

- Five dependency calls. The first receives the current shifted result and the previously captured selector shifted left by 18.
- A fresh unsigned byte read at numeric address one.
- A byte store at the new selector plus 17.
- Five further dependency calls, beginning with a newly obtained result shifted left by two.
- Capture of the final result shifted left by two for the next iteration.

The first internal loop-store payload is the low byte of the initial shifted word logically shifted right by 22. The full shifted-right quantity can reach 1023; the byte store retains only its low eight bits.

At the end of the first iteration, the separate payload-source word is explicitly set to zero. Every later internal loop-store payload is therefore zero. The selector is still reread every iteration.

The initial low-byte store occurs once before entry, not at every iteration boundary. No exit test or normal return is displayed.

## Side effects

The function directly performs 8-bit, 16-bit, and 32-bit writes; 8-bit and 32-bit reads; shared-state assignments; and accesses through numeric scaling. Reached accesses include numeric addresses zero, one, and \(\mathtt{0x44}\).

No bounds, null, alignment, or permission checks are shown. Aliasing can make earlier stores affect later reads. The supplied material reports overlapping shared storage, so descriptive shared-state roles must not be assumed disjoint.

No explicit allocation or release is established. No dependency ownership transfer, retention period, borrowing rule, or release obligation is known.

There is no visible rollback, recovery path, error conversion, or transactional guarantee. Earlier effects can remain visible when later execution faults or stops. No locking, atomicity, synchronization, reentrancy, or thread-safety guarantee is established.

## Dependencies

Only F-be0ac4e81f6f has a supplied verified opaque identity.

For documentary reference:

- **F-000000000001** denotes the unresolved entry-state-derived dependency.
- **F-000000000002** denotes the unresolved family of later indirect dependencies.

These are documentary labels, not verified target identities. The second label does not imply that all later calls reach one function.

Established dependency participation consists of invocation order, displayed arguments, and result components consumed by later operations. Calling conventions, side effects, global preservation, memory ownership, errors, and return guarantees are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Separate shared-base captures

If the three ordered shared-base reads yield 1, 2, and 3, the six zero halfword stores target, in order: 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing any one capture for every destination violates the represented dataflow.

### Opening trace and aliasing

If the opening dependencies return, the first halfword store writes \(V\) at \(2P\); the second writes \(E\) at \(P\). Reversing them does not preserve the trace, including when the destinations alias. Likewise, twelve observable zero-address stores cannot be collapsed into one.

### Independent fixed-address reads

If successive reads from \(\mathtt{0x44}\) yield \(\mathtt{0x11111111}\), \(\mathtt{0x22222222}\), and \(\mathtt{0x33333333}\), the two argument-consuming groups receive the first two values respectively, and the later word store receives the third.

If the calculated displacement is 3, the subsequent calculated word read targets \(\mathtt{0x47}\), not \(\mathtt{0x44}\).

### Demonstrated pointer accesses

For a captured pointer base \(Q\), the pointer-based pattern establishes word reads at \(Q\) and \(Q+4\), plus passage of \(Q+12\). It does not require a direct word access at \(Q+8\), nor guarantee that the dependency ignores that address.

### Selector and payload widths

A selector of 7 directs a byte store to address 24. A later selector of 9 directs its store to address 26. A low-byte payload of a word \(\mathtt{0x123456AB}\) writes \(\mathtt{0xAB}\), not four bytes.

### Shared mutation and terminal progression

If a dependency changes previously cleared scratch storage before a required read, the later computation uses the newly read value.

If all terminal dependencies return, every iteration rereads address one. Internal loop stores after the first iteration carry zero. Returning after a fixed iteration count violates the displayed control flow.

## Uncertainties

The following remain **documented_only**:

- Application purpose and completeness of the recovered function boundary.
- Actual entry convention and hidden-input requirements.
- Indirect target identities and secondary-result validity.
- Exact instruction-level overflow and pointer semantics.
- Endianness, alignment, permissions, and memory-map meaning.
- Shared-storage widths and overlap beyond explicit accesses.
- Dependency mutation, ownership, allocation, retention, release, and termination.
- Original executable behavior of regions reported removed as unreachable.

Successful arrival at terminal repetition is not guaranteed.

## Evidence

The supplied static representation is the sole behavioral evidence. Prior prose and reviewer feedback are not independent proof.

Established observations include three ordered shared-base reads before clearing stores; three separate fixed-address word reads at \(\mathtt{0x44}\); a later calculated read with offset \(\mathtt{0x44}\); pointer-based word reads at offsets zero and four; formation of an offset-twelve address; explicit access widths; and unconditional terminal repetition.

Arithmetic consequences are conditional on the stated 32-bit interpretation. Initialization-like intent remains inference.

No runtime tests, executable inspection, dependency inspection, memory-map validation, or fault-behavior experiments have been performed.
