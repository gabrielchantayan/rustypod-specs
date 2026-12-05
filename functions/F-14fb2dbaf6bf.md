<!-- Trusted provenance: F-14fb2dbaf6bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-14fb2dbaf6bf

## Purpose

F-14fb2dbaf6bf performs a finite sequence of indirect calls, global accesses, and externally addressed memory updates, then enters an unconditional repeating sequence. The supplied body contains no normal return path.

The established behavior is an ordered memory-and-call trace. It includes repeated 16-bit stores, unsigned-byte selector reads, byte writes, and 32-bit reads and writes. Destinations depend on numeric pointer values, separately sampled globals, indirect-call results, and additional incoming machine state.

**Inferred intent:** the clearing and subsequent repeated updates suggest initialization followed by persistent servicing. No subsystem, hardware role, reset operation, exception behavior, or operating-system service is established.

This contract describes static evidence and its limits. It does not turn unresolved calling conventions, address validity, or arithmetic semantics into assumed behavior.

## Interface

### Explicit inputs

| Input | Displayed representation | Established use |
|---|---|---|
| First argument | 32 opaque bits | No visible use. |
| Second argument | 32 opaque bits | No visible use. |
| Third argument | Pointer to a signed 16-bit quantity | Its numeric address supplies call arguments, store destinations, and truncated store values. |
| Fourth argument | 16 opaque bits | Supplies repeated opening halfword stores. |

The third argument does not establish an array or bounded writable object. Its numeric address is multiplied to obtain other addresses; these are not ordinary element offsets from the supplied pointer. No read of its pointed-to halfword precedes the opening overwrite.

### Additional execution-context inputs

The opening sequence also requires:

- Incoming control-address state used to form the first indirect-call target.
- An incoming 32-bit machine value used after a left shift by four.
- An incoming signed 16-bit machine value used after a left shift by five.

Later calls expose additional machine outputs treated as addresses or integer arguments. Their production and calling convention are unresolved. An interface containing only the four displayed arguments is therefore insufficient to reproduce the visible behavior without an execution-context specification.

### Output and completion

There is no displayed return value, status object, success flag, or error callback. If dependencies return and accesses succeed, execution eventually remains in the terminal loop indefinitely.

Faults, nonreturning dependencies, external interruption, and redirected control may prevent that progression. No local recovery or normal error return is shown.

### Widths and layout

Visible data accesses are:

- 8-bit unsigned selector reads and 8-bit writes.
- 16-bit writes.
- 32-bit reads and writes.

Some call results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately. This does not establish a conventional 64-bit return ABI.

Displacements, including 1, 4, 12, 17, 20, 28, and 68, are byte displacements. No complete record layout, object extent, byte order, or alignment policy is established.

The following descriptive global roles are used throughout this contract. They are not recovered semantic names:

| Role | Established accesses |
|---|---|
| **Address seed** | Three separate opening reads, each consumed as a 32-bit address-forming value. |
| **Clear-only global** | Explicit zero assignments at several finite-prefix boundaries; no explicit read in this body. |
| **Sampled-state global** | An initial zero assignment, a later retained sample, another zero assignment, and two further separate samples. |
| **Byte-base global** | Three separate reads used as full-width address bases; the final sample is also retained for a word read. |
| **Shift-result global** | Assigned an unsigned call result shifted right by 18. |

The access representation does not reliably establish every global’s physical storage width or whether these roles overlap in storage.

## Behavior

### Arithmetic constraints

Most address and integer expressions operate on displayed 32-bit quantities. Narrow stores retain the low 16 or low eight bits as appropriate. Unsigned right shifts are logical shifts.

Relevant reductions include masking to the low 24 bits before shifting right by 14 or eight, and masking to the low 30 bits before shifting right by 20. These are not interchangeable with shifting an unrestricted value.

**documented_only:** exact execution semantics for signed left shifts, signed overflow, integer-to-pointer conversion, and invalid accesses remain unresolved. Modular 32-bit examples below are explicitly conditional; unbounded mathematical arithmetic is not an acceptable silent substitute.

### Opening calls and stores

Let \(P\) be the numeric third-argument address, \(V\) the fourth argument’s 16-bit pattern, \(H\) the low 16 bits of the incoming signed-halfword value shifted left by five, and \(T\) the low 16 bits of \(P\) shifted left by seven.

Four indirect calls precede the first explicit memory write:

- The first receives \(2P\) and the incoming 32-bit machine value shifted left by four.
- The second has no displayed explicit arguments.
- The third receives \(2P\) in both displayed argument positions.
- The fourth has no displayed explicit arguments.

After their return, the first halfword writes are \(V\) at \(2P\), then \(H\) at \(P\). Eight pairs follow, each writing first at \(128P\), then at \(64P\):

| Pair | Value at \(128P\) | Value at \(64P\) |
|---|---:|---:|
| First | \(V\) | \(H\) |
| Second through fourth | \(V\) | \(T\) |
| Fifth through eighth | Zero | \(T\) |

Every repeated write remains a separate event, including when values or destinations coincide.

### Three address-seed observations

After the opening stores, the address-seed global is read **three times**, before the six following halfword stores.

Call the values observed by those reads \(A\), \(B\), and \(C\), in read order. The first observation is retained for the final four destinations; the second supplies the second destination; the third supplies the first destination.

The six 16-bit zero writes occur in this order:

| Store position | Destination |
|---|---:|
| First | \(64C\) |
| Second | \(32B\) |
| Third | \(2^{20}A\) |
| Fourth | \(2^{19}A\) |
| Fifth | \(2^{20}A\) |
| Sixth | \(2^{19}A\) |

There is no intervening explicit dependency call among these three reads and six stores. Nevertheless, treating all three observations as equal requires a stability assumption about the memory location and execution environment. A single shared sample does not preserve the displayed access trace.

### Clear-only global and initial call chains

The clear-only global is assigned zero immediately after these six stores.

It is cleared again between subsequent call groups, including:

- After the first groups using explicit zero arguments.
- Before the chains that begin propagating split call results.
- After the derived-halfword region.
- After the later zero-derived halfword stores.

These are separate global writes. The body does not explicitly sample this global, and its descriptive role does not imply reset semantics.

The intervening dependency chains propagate zeros, prior results, and shifted results. One group supplies a result shifted left by eight alongside its unshifted form. Later groups independently propagate low and high 32-bit portions of displayed 64-bit results. No validation precedes their use as addresses or arguments.

### Derived-halfword region

A substantial region constructs address-like quantities by shifting a call-result portion left by 16. Calls are interleaved with halfword writes at destinations including:

- Twice such a quantity.
- The quantity itself.
- The quantity plus its low 24 bits shifted right by 14.
- The quantity multiplied by 256.
- That product plus another call result.

Values include zero, truncated shifted quantities, and retained earlier halfwords. Some destinations receive consecutive overwrites; others are revisited after dependency execution.

Under modular 32-bit arithmetic, a quantity formed by a left shift of 16 has zero low 16 bits. Its direct halfword truncation, and truncations after additional left shifts by eight or ten, are therefore zero. An additional left shift by 18 also yields zero in 32 bits. These arithmetic consequences do not remove the corresponding calls or stores.

The region also derives a destination from the low 24 bits of an address shifted right by eight, writes a truncated call result at twice that destination, and clears associated halfword locations. Further repeated clears use an unsigned address quantity shifted right by 16 and then multiplied by \(2^{23}\) or \(2^{22}\).

### Zero-derived and secondary-result clears

A subsequent region initializes working quantities to zero and passes zero-derived arguments through dependency calls. On the literal displayed dataflow, twelve successive halfword writes in this region target numeric address zero and store zero. No null check or alternative destination surrounds them.

This establishes low-address access requirements, not safe null-pointer behavior. Address zero may be meaningful, may fault, or may expose limitations in the recovered representation.

After another clear-only-global assignment, one primary call result supplies a pair of halfword clears at twice its numeric value and at the value itself.

Four secondary-result groups follow. Each obtains address state through calls and clears the doubled address followed by the address itself:

- The first three groups each perform two such pairs.
- The fourth performs one pair.

Immediately after that fourth group, the sampled-state global is assigned zero. This global is distinct as an access role from the earlier clear-only global; actual storage independence remains unresolved.

### Middle byte and word updates

The following long region alternates dependency chains with byte-selected writes and word-field updates.

A recurring byte operation reads an unsigned selector byte and writes at the selector’s numeric value plus 17. Its destination is therefore in the inclusive range 17–272. The selector is not a recovered pointer-width value.

Other byte operations use a full-width computed base plus 17 and are not confined to that range.

Many byte values come from the low byte of a 32-bit read at a related base plus four. Some related bases advance by eight; others change to call results, secondary outputs, or selector-derived quantities. A uniform array traversal is not established.

The first byte-base-global read occurs within this middle sequence. Its observed value supplies a byte-clear destination at that value plus 17. That value is subsequently retained for call arguments and for a selector read at twice the value plus one. It is not continuously refreshed from the global.

Word writes frequently use a computed destination plus 20, with scales including four, eight, 16, 512, and larger factors. Values include zero, scaled results, retained earlier quantities, and separately read words.

Calls separate many updates from subsequent clears or changed values. An intermediate byte or word can therefore be observed by a dependency. A later overwrite does not make the earlier event dispensable.

### First retained sampled-state observation

Much later than its initial zero assignment, the sampled-state global is read after a word store derived from a reduced call result.

This observation occurs **before seven indirect calls**. Its retained value, rather than a fresh read or the earlier assigned zero, supplies a subsequent 32-bit word store after a left shift by five. The destination is four times a later call result plus 20.

Thus the required relationship is between that particular global observation and the later stored value. Dependencies may change the global during the intervening calls without changing the retained sample.

### Record-like accesses and fixed-address observations

Later regions include pairs of 32-bit reads at a computed base and at base plus four. An address 12 bytes beyond such a base is passed to a dependency. Byte updates also occur at base plus 17 and base plus one, in that order, using retained byte values.

A retained address later receives byte value eight at displacement 17. The following call receives, among its arguments, a **fresh 32-bit read from numeric address 68**. Four further calls follow before byte value five is written at the same retained base plus 17.

The next call receives another **fresh 32-bit read from address 68**, alongside a shifted result argument. Further calls then continue into word updates.

These two fixed-address observations are separated by dependency execution and the byte-five store. They cannot be merged into one observation without an explicit stability assumption.

Other late updates include a direct byte write at four times a call result plus 28 and repeated selector-based clears separated by calls.

### Second sampled-state clearing and byte-base retention

After further record-like byte updates, the sampled-state global is explicitly assigned zero again.

Five indirect calls follow, then a 32-bit zero store at four times the final call result plus 20. **Only after that intervening word store** is the sampled-state global read again. Call its retained unsigned 32-bit sample \(S\).

Five more calls intervene before the second byte-base-global read. That newly observed base supplies a byte write at base plus 17 with the low eight bits of \(S\).

Further dependency chains use retained \(S\), including shifted forms. After those calls, the byte-base global is read a **third** time. This new base supplies a byte write at base plus 17 with the low eight bits of \(S\) shifted right by 22.

The third base is then retained across five more calls and multiplied by 64 for a 32-bit read. It is not replaced by the second base, nor refreshed immediately before this word read.

Let the word read at that retained base times 64 be \(W\). The next word write stores \(W\) at \(4W+20\).

The sampled-state global is then read separately again. This new observation, multiplied by \(2^{25}\), supplies the base of another destination. After five intervening calls, \(W\) is stored at that retained destination plus 20.

There are therefore two different retention rules:

- \(S\) survives calls and supplies both late global-based byte values.
- A later, independent sampled-state observation supplies the scaled word-write destination.

Neither observation is determined by the preceding zero assignment.

### Third fixed-address read and computed-plus-68 read

Still later, a new unsigned call result \(Q\) determines another word destination. A **third separate 32-bit read from numeric address 68** supplies the value stored at \(8Q+20\).

This observation is much later than the two fixed-address reads used as call arguments. Reusing either earlier value would omit a required memory observation.

A reduced value \(R\) is also retained from \(Q\): its low 30 bits shifted right by 20. After five calls, a separate 32-bit read at **\(R+68\)** supplies a word store at four times a new call result plus 20.

This computed-plus-68 access is distinct from the three fixed-address observations. Even if \(R\) happens to be zero, it remains a later read at its own position in the trace.

### Final finite updates and terminal repetition

An unsigned call result shifted right by 18 is stored in the shift-result global and supplied to further calls. Under the displayed unsigned width, this shifted value is at most 16,383.

Additional selector-based clears and scaled word stores follow. These include a word store of a retained selector at a destination formed from a secondary machine output.

Before terminal-loop entry, a selector byte is read at numeric address one. A call-derived 32-bit quantity shifted left by two is retained as \(L\), and its low byte is written at the selector plus 17.

Each terminal iteration has two call chains, each containing five calls:

- The first starts with the current quantity and the preceding selector shifted left by 18.
- After that chain, address one is reread and a byte is written at the new selector plus 17.
- The second starts with a result from the first chain shifted left by two and produces the next iteration’s quantity.

The first post-call loop byte is the low eight bits of \(L\) shifted right by 22. The retained value controlling those post-call bytes is then set to zero, so all later such bytes are zero.

Selector reads, dependency calls, and writes continue indefinitely. Stable destinations or already-zero memory do not terminate the loop.

## Side effects

The displayed order of distinct calls and accesses is observable behavior. In particular, repeated writes and fresh global or fixed-address reads must not be replaced merely by equivalent final memory contents.

For accesses combined within a single displayed expression, the representation does not independently establish instruction-level ordering between otherwise independent input reads. Each required input observation must nevertheless precede its dependent write.

Aliasing may connect scaled destinations, globals, selector storage, and word fields. No disjointness, transaction, rollback, lock, barrier, or atomic multi-field update is established.

No explicit allocation, release, reference-count update, or ownership transfer is identifiable in this body. Indirect dependencies may perform such operations; their memory ownership behavior is unknown.

Execution requires every reached target and memory access to be supported by the environment. No validation or recovery is shown for invalid addresses, arithmetic failures, unusable call results, dependency failure, or partial updates. Effects preceding a fault or nonreturning call are not visibly restored.

## Dependencies

The supplied mapping identifies only F-14fb2dbaf6bf. No opaque IDs are available for the indirect callees; their identities remain **documented_only** rather than being invented.

Visible dependency interfaces include:

- A target derived from incoming control-address state.
- Targets formed from fixed numeric control bases and displacements.
- Zero through four displayed explicit arguments.
- Results consumed as 32-bit values, split 64-bit values, addresses, or secondary machine outputs.

Similar target-displacement patterns do not establish common function identity. No dependency is assumed to return normally, preserve globals, validate addresses, preserve pointed-to contents, or acquire or release memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening trace:** if the opening dependencies return and accesses succeed, the first writes are \(V\) at \(2P\), \(H\) at \(P\), then the eight specified pairs. Collapsing repeated stores is not equivalent.

2. **Independent address-seed reads:** if the three reads observe one, two, and three respectively, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one sample for all destinations violates the read-to-destination relationships.

3. **First retained state sample:** under modular 32-bit arithmetic, a sample of three supplies stored value 96 after the intervening seven calls. A dependency changing the global to nine does not change that retained value.

4. **Late state sample:** if the second clearing is followed by dependency changes producing sample hexadecimal FC0000AB, the two late global-based byte values are hexadecimal AB and F0. The preceding zero assignment does not force zero bytes.

5. **Separate byte bases:** if the second and third byte-base reads observe 4096 and 8192, their writes target 4113 and 8209. The later word read uses 524,288, derived from the retained third sample, even if calls subsequently change the global.

6. **Independent destination sample:** if the later sampled-state observation is two, the retained scaled destination is 67,108,864 plus 20. The stored value remains \(W\), not that state sample.

7. **Fresh address-68 observations:** if the three fixed-address reads observe 10, 20, and 30, the first two supply their respective call arguments and the third supplies the later word-store value. None may reuse an earlier observation.

8. **Computed-plus-68:** if \(R=2\), the subsequent word source is numeric address 70, not 68.

9. **Selector width:** a selector value of 255 produces destination 272. A full-width byte-base-global value is not subject to this restriction.

10. **Terminal transition:** if \(L\) is hexadecimal FC000000, the first post-call loop byte is F0 and later post-call loop bytes are zero. Selector changes from three to seven move the corresponding destinations from 20 to 24.

11. **Fault or continuation:** valid zero-address storage permits the literal zero-derived writes. A fault there has no established clean error return. If all accesses and calls continue successfully, no normal completion is supported.

## Uncertainties

The following remain **documented_only**:

- Complete entry state, calling convention, and secondary-result semantics.
- Reliability of the displayed function boundary and recovered control flow.
- Indirect dependency identities and effects.
- Hidden argument consumption by apparently argumentless calls.
- Ambiguous global widths, overlap, and alias relationships.
- Memory map, alignment, byte order, and low-address validity.
- Ordinary-memory versus externally observable register semantics.
- Exact signed arithmetic and conversion behavior.
- Concurrency, external interruption, and fault handling.
- High-level meanings of the initialization-like and servicing-like phases.

Global overlap could make an explicit store affect another named role. Unknown callees could modify any later-observed global or memory location. Neither possibility justifies eliminating the separate reads.

## Evidence

**Established static evidence:** the supplied body shows four explicit arguments, additional incoming machine-state dependencies, ordered byte/halfword/word operations, three address-seed reads, distinct global sampling and retention boundaries, three separate fixed-address word reads at 68, a computed-plus-68 read, indirect-call chains, and a terminal unconditional loop.

**Inferred intent:** initialization followed by persistent servicing is suggested, not established.

**Evidence limitations:** supplied notices report omitted unreachable regions and overlapping global symbols. They do not establish omitted behavior or resolve storage layout. No implementation access, independent instruction-level validation, or runtime tests have been performed.
