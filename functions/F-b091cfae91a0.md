<!-- Trusted provenance: F-b091cfae91a0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b091cfae91a0

## Purpose

F-b091cfae91a0 performs a long, state-dependent sequence of indirect calls and mixed-width memory accesses, followed by an unconditional repeating call-and-write sequence. The supplied static representation contains no normal return.

Its established behavior is an ordered access trace, not a transformation of a bounded input buffer. Destinations depend on an explicit pointer’s numeric address, ambient register state, globals, memory contents, and dependency results. Repeated accesses, fresh reads, and retained snapshots are behaviorally significant.

Initialization or device configuration is **inferred intent**, not an established purpose. No identified memory map or dependency contract supports assigning hardware semantics.

This specification distinguishes established static observations from consequences of a conditional 32-bit arithmetic model. Unresolved properties remain **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use in the represented body. |
| Second | 32-bit uninterpreted value | No explicit use in the represented body. |
| Third | Pointer to a signed 16-bit element, converted numerically to 32-bit quantities | Direct 16-bit destination and numeric address seed. |
| Fourth | 16-bit uninterpreted value | Payload for early 16-bit stores. |

The third input’s initial contents are not read. There is no accompanying length, allocation description, or supported address range. Scaling its numeric address is not ordinary element indexing.

### Ambient inputs and storage labels

Execution additionally depends on incoming control state, an ambient 32-bit register value, an ambient signed 16-bit register value, globals, and secondary dependency results.

The following descriptive labels distinguish storage roles without asserting identity, ownership, or nonaliasing:

- **Address seed:** global value used for early scaled zero stores.
- **Global A:** repeatedly cleared storage.
- **Global B:** storage initially cleared, later snapshotted, cleared again, and independently reread.
- **Global C:** storage assigned a dependency result shifted right by 18.
- **Global D:** additional global address value read at three distinct points in the byte-routing region.

Explicit conversions establish 32-bit numeric uses of these values. Exact global declarations, access widths where declarations are absent, and overlap relationships remain documented_only.

### Outputs, arithmetic, and execution conditions

There is no explicit result value. Outputs are calls, writes, and subsequent execution state.

Address formulas below use byte addresses. Conditional arithmetic examples use 32-bit bit patterns: additions, products, and left shifts discard bits above bit 31; stores retain the low 8, 16, or 32 bits. Right shifts described as unsigned insert zeros. This is not a claim of portable semantics for overflowing signed expressions or integer-to-pointer conversions.

All reached accesses must be supported at their computed widths and alignments. A usable third-input pointer alone is insufficient. Indirect targets and dependency-derived destinations must also be usable.

If execution reaches the final loop and dependencies continue returning, it does not return to its caller. Faults, external interruption, or nonreturning dependencies can prevent later events. No explicit error result or recovery protocol is represented.

## Behavior

### Entry and early 16-bit writes

Four indirect calls occur before the first explicit store. The first receives twice the third input’s numeric address and the ambient 32-bit register value shifted left by four. The third receives the doubled input address in both represented argument positions. The second and fourth show no explicit arguments.

After those calls:

1. The fourth input is written as 16 bits to twice the third input’s numeric address.
2. The ambient signed 16-bit value shifted left by five is truncated to 16 bits and written directly through the third input.
3. Eight ordered pairs of 16-bit stores target 128 times and then 64 times the third input’s numeric address.

At the first destination, the first four pairs write the fourth input and the last four write zero. At the second destination, the first pair writes the shifted ambient value; the remaining seven write the low 16 bits of the input address shifted left by seven.

The early address-seed region then writes six 16-bit zeros, at scale factors 64, 32, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. The representation separately evaluates the global for an initial retained snapshot, the scale-32 destination, and the scale-64 destination; the final four stores use the initial retained snapshot. There are no intervening dependency calls in this group. These evaluations are not evidence of an atomic snapshot of the global.

### Dependency-driven 16-bit region

Global A is cleared before successive call groups. Arguments include zeros, duplicated dependency words, and shifted results. Some results are represented as 64-bit quantities whose lower and upper 32-bit halves are consumed separately. Others supply one word or a secondary result. These representations establish dataflow, not the underlying callees’ arithmetic purpose.

A recurring address construction shifts a dependency-result word left by 16. For such an address \(B\), 16-bit destinations include:

- \(2B\);
- \(B + ((B \mathbin{\&} \text{0x00ffffff}) \gg 14)\);
- \(B\);
- \(256B\);
- \(256B\) plus a dependency-supplied offset.

Payloads include zero, retained 16-bit quantities, truncated shifted addresses, and a masked field shifted into a 16-bit payload. Calls separate some accesses.

Under the conditional 32-bit model, \(B\) has 16 low zero bits. Several shifted-address payloads therefore truncate to zero. This does not remove their write events.

Later, an address is masked to 24 bits and shifted right by eight. A result-derived 16-bit payload is written to twice that smaller address, followed by a retained 16-bit payload at the smaller address. Further repeated pairs write to a larger result-derived address, and additional scaled destinations receive zero before global A is cleared again.

### Zero-address and paired clearing regions

A subsequent call sequence uses explicitly zeroed working quantities. The represented dataflow leaves the quantities supplying the next twelve stores zero. Consequently, twelve consecutive 16-bit zero writes compute address zero.

These are twelve accesses, not one final-value assignment. If address zero is unsupported, execution may stop at the first. Whether these apparent accesses accurately represent the executable remains documented_only.

After another clear of global A:

- A dependency-derived destination receives a 16-bit zero at its doubled address, then at its base address.
- Three further groups each perform two such doubled-address/base-address pairs.
- A fourth group performs one pair.

The latter four destinations come from secondary dependency results. No validity checks precede the stores.

Global B is then assigned zero through an expression whose supplying quantity is explicitly zero.

### Byte routing and 32-bit state propagation

The next region alternates call chains with byte and word accesses. A common routing operation reads an unsigned byte at a calculated address plus 1, interprets that byte numerically, and writes one byte at the byte value plus 17.

For this operation, the destination lies between 17 and 272 inclusive. It is not a full-width pointer loaded from the routing location. Direct byte destinations elsewhere do not share this bound.

Payloads include low bytes of shifted dependency results, low bytes of 32-bit loads, zero, bits extracted by unsigned right shift by 22, and masked upper fields. Repeated routing reads remain independent observations. Calls between them may change the routing source and redirect later writes.

Word-state operations read and write 32-bit values, frequently at a calculated base plus 20. Base scale factors include 4, 8, 16, 512, and 4096. Payloads include zero, scaled addresses, retained results, and loaded words.

Some byte stores directly update calculated bases at displacements 1, 17, or 28 without a routing-byte lookup. These operations must not be substituted for the routing pattern. The heterogeneous bases do not establish one coherent public structure layout.

### Global B: first retained snapshot

After byte-routing and word-state operations, a masked result-derived field shifted left by five is written to a calculated word destination. Global B is then read into a retained snapshot.

Several indirect calls follow. A later 32-bit store, at four times a dependency-derived destination value plus 20, receives that snapshot shifted left by five.

This payload is not a fresh read of global B at store time. A dependency changing global B between the snapshot and the store does not change the represented retained payload.

### Direct byte transitions and independent reads at 0x44

A retained address base receives a direct byte store of 8 at displacement 17. The next call uses a **fresh 32-bit read from absolute address 0x44** as an argument, together with a retained word-derived quantity.

After the intervening call chain, the same retained base receives a direct byte store of 5 at displacement 17. The next call uses **another fresh 32-bit read from absolute address 0x44** as an argument, alongside a shifted dependency result.

The second read is not reuse of the first. Dependencies between the observations may change the fixed location. Both byte transitions and both read points are established separately.

A much later third absolute read of 0x44 supplies a word-store payload; its consumer is described below.

### Global D and global B: late observation ordering

Global D has three distinct established reads. The first occurs earlier in the byte-routing region than the second clear of global B:

1. **First global-D read:** the numeric global value supplies a direct destination at that value plus 17 for a zero-byte store. This does not first load a routing byte from that address. The retained value also supplies arguments to subsequent calls and later a routing-source address at twice that value plus 1.
2. Further routing operations and calls occur. Global B is explicitly cleared again.
3. A call chain runs, and a calculated 32-bit destination receives zero.
4. **Fresh global-B read:** global B is read after that calculated zero-word store. Calls since the clear may have changed it. This retained snapshot supplies later call arguments, a low-byte payload, and an unsigned-right-shift-by-22 byte payload.
5. After additional calls, **second global-D read:** a fresh address value supplies a direct destination at that value plus 17. The payload is the low byte of the retained global-B snapshot.
6. Further calls consume retained values, including the global-B snapshot shifted right by six.
7. **Third global-D read:** another fresh address value supplies a direct destination at that value plus 17. Its payload is the low byte of the retained global-B snapshot shifted right by 22.
8. After another call chain, a 32-bit load uses **64 times the retained third global-D value**. There is no new global-D read for this load.
9. The loaded word is written to four times its own numeric value plus 20.
10. **Another fresh global-B read** forms a destination base by multiplication by 0x02000000. This base is retained across the next call chain. A subsequent 32-bit store at that retained base plus 20 receives the word loaded in step 8.

Thus, the late global-B destination read is independent of the earlier payload snapshot. The scale-64 load retains global D’s third observed value even if calls subsequently change the global. Likewise, the scale-0x02000000 destination retains its observed global-B value across intervening calls.

### Third absolute read at 0x44 and calculated displacement-0x44 load

After further calls and routing writes, a dependency supplies a 32-bit value \(R\).

A **third independent 32-bit read from absolute address 0x44** supplies the payload for a 32-bit store at \(8R + 20\). Neither earlier call-argument read supplies this payload.

The function then retains the field

\[
H = (R \mathbin{\&} \text{0x3fffffff}) \gg 20.
\]

After another call chain, a 32-bit load at **calculated address \(H + \text{0x44}\)** supplies a different word-store payload. This load is not inherently an absolute-address-0x44 access. Under the conditional arithmetic model, \(H\) ranges from 0 to 1023, so its source address ranges from 0x44 through 0x443.

The retained \(R\) also supplies a routing-source address at \(4R + 1\). Subsequent byte writes through that routing source use the low byte of \(H\), then zero, with calls and a fresh routing read between them.

### Final state changes and repetition

Global C receives an unsigned dependency result shifted right by 18: a value from 0 through 16,383 under the conditional 32-bit model. Later calls need not preserve it.

Additional word stores propagate retained routing bytes, scaled addresses, and zero. Some destinations depend on secondary results.

Immediately before the final loop, an index is explicitly zero. A routing byte is read from address 1, and the low byte of a dependency-result word shifted left by two is written at the routing byte plus 17.

Each loop iteration then:

- Calls dependencies using a retained 32-bit argument and the previously observed routing byte shifted left by 18.
- Reads address 1 again.
- Writes a byte at that newly observed byte value plus 17.
- Runs another call chain, initially receiving a dependency result shifted left by two.
- Derives the next retained argument from the final result of that chain.

The first loop-body payload is bits 22 through 29 of the retained shifted word used before loop entry. The supplying payload quantity is then explicitly zeroed, so subsequent loop-body payloads are zero. The routing byte remains freshly read each iteration. No exit condition is represented.

## Side effects

Direct effects include 8-bit, 16-bit, and 32-bit writes, byte and word reads, global updates, and indirect calls.

No explicit allocation, release, ownership transfer, lock, or synchronization primitive is identified. This does not constrain opaque dependencies: they may modify globals or memory, acquire or release resources, or fail to return.

There is no rollback boundary. Earlier accesses precede later failures. Exact fault delivery, memory-mapped access semantics, concurrency, reentrancy, and interrupt behavior remain documented_only.

Repeated stores cannot be collapsed merely because ordinary RAM would end with the same value. Fresh reads cannot be replaced with retained snapshots, nor retained snapshots with fresh reads.

## Dependencies

F-b091cfae91a0 is the only supplied opaque function ID. No separate dependency IDs are available; unresolved targets are not assigned invented identities.

Established dependency characteristics:

- The first target depends on incoming control state.
- Later indirect targets are calculated from represented control addresses.
- Calls show zero through four explicit arguments.
- Results supply words, paired 32-bit halves, addresses, and secondary result values.

Exact identities, signatures, effective ambient inputs, preservation rules, ownership effects, and termination behavior are documented_only. Similar target-construction patterns do not prove identical behavior.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Early store ordering

For third-input address 0x1000, fourth input 0xABCD, and ambient 16-bit value 3, successful execution writes:

- 0xABCD at 0x2000, then 0x0060 at 0x1000.
- First scaled pair: 0xABCD at 0x80000, then 0x0060 at 0x40000.
- Next three pairs: 0xABCD, then zero, at those respective destinations.
- Last four pairs: zero at both destinations.

### Distinct global-D observations

If global D yields 0x100, 0x200, and 0x300 at its three reads, the corresponding direct byte destinations are 0x111, 0x211, and 0x311.

The later word load uses 0xC000, derived from the retained third value. Changing global D after that third read does not redirect this load.

### Independent global-B consumers

If the first global-B snapshot is 3, its later shifted word payload is 0x60, even if a dependency changes global B meanwhile.

If the post-clear snapshot is 0x0040007F, the associated direct byte payloads are 0x7F and 0x01. If the still-later destination read yields 2, its word destination is 0x04000014. It does not use the earlier payload snapshot.

### Independent fixed-location reads

If the three absolute reads at 0x44 observe 0x11111111, 0x22222222, and 0x33333333, the first two values become their respective call arguments; the third becomes the later word-store payload.

If \(H=3\), the separate displacement-based load reads address 0x47, not 0x44.

### Repetition, mutation, and failure

Twelve reached explicit zero-address stores require twelve 16-bit write events. A routing byte of 0x20 targets 0x31; a later fresh observation of 0x40 targets 0x51.

If address 1 stays 0xFF, final-loop writes target 0x110. The first body payload may be nonzero; subsequent body payloads are zero.

Unsupported destinations have no established graceful rejection, error code, or rollback.

## Uncertainties

The following remain **documented_only**:

- Completeness and accuracy of the supplied static representation.
- Target ISA, endianness, alignment requirements, and memory map.
- Machine-level interpretation of signed overflow, shifts, and pointer conversions.
- Global declaration widths, overlap, and alias relationships.
- Dependency identities, ABI details, side effects, ownership, and result conventions.
- Valid input ranges and supported ambient entry state.
- Whether apparent zero-address accesses and the unconditional loop fully match executable behavior.
- Hardware meaning, access atomicity, and ordering beyond the represented trace.

No success condition, resource policy, hidden validation, or recovery behavior is inferred.

## Evidence

This contract uses only the supplied static representation of F-b091cfae91a0. The prior draft and feedback are not independent behavioral evidence.

Established observations include the input widths, ambient dependencies, ordered mixed-width accesses, repeated clearing, three distinct global-D reads, separate global-B snapshots and destination reads, three absolute word reads at 0x44, the separate calculated displacement-0x44 load, and the final unconditional loop.

Notices concerning omitted unreachable regions and overlapping globals limit completeness and layout confidence. They do not establish behavior for omitted regions.

Arithmetic examples are conditional on the stated 32-bit model. No runtime tests, executable inspection, dependency inspection, or memory-map verification have been performed.
