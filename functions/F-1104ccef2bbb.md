<!-- Trusted provenance: F-1104ccef2bbb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1104ccef2bbb

## Purpose

F-1104ccef2bbb performs an ordered sequence of indirect calls, global assignments, and memory accesses, then enters an unconditional repeating call-and-write sequence. No normal return or returned result is represented.

The established behavior is state mutation. Addresses and payloads depend on explicit arguments, incoming machine state, dependency results, separately observed globals, and ordinary memory contents. Intermediate accesses and dependency boundaries matter; matching final memory contents alone is insufficient.

Initialization, device control, and dispatch are possible interpretations, not established purposes. Storage labels do not establish hardware semantics.

This contract describes static evidence from the supplied representation. Complete calling conventions, target arithmetic semantics, dependency behavior, and omitted regions remain unresolved.

## Interface

### Explicit inputs

| Position | Represented width or form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use |
| Second | Opaque 32-bit value | No explicit use |
| Third | Pointer to a signed 16-bit object | Store destination, numeric address seed, dependency argument |
| Fourth | Opaque 16-bit value | Opening halfword-store payload |

The third input does not establish an array, allocation, or complete record. Its numeric address is repeatedly scaled; this must not be interpreted as ordinary indexing within its pointee.

The first two inputs’ lack of explicit use does not establish that their incoming machine representation is invisible to indirectly called code.

### Ambient inputs and storage roles

Additional effective inputs include:

- An incoming control-related value used to derive the first indirect target.
- An incoming 32-bit value shifted left by four for an opening call.
- An incoming signed 16-bit value shifted left by five for opening stores.
- Separately observed global values.
- Memory used for selectors, payloads, and address seeds.
- Dependency results, including represented 64-bit containers and additional register outputs.

Four descriptive global roles are used below:

- **Opening address global:** supplies three opening address observations.
- **Phase-clear global:** receives five explicit zero assignments.
- **Payload/address global:** is cleared before the long word-and-selector phase, subsequently observed for a shifted word payload, cleared again much later, and observed twice more.
- **Pointer-like global:** supplies an earlier captured address seed and two separate late address observations.

These labels identify uses, not authoritative types, ownership, hardware meaning, or disjoint storage. A further global receives a bounded unsigned value late in execution.

### Completion, ownership, and preconditions

No return value, normal exit, input rejection, defined error result, allocation, release, rollback, or ownership transfer is visible.

Progress requires every executed indirect target to be callable and every executed memory access to be supported at its required width. A valid third-input pointee alone is insufficient: scaled, dependency-derived, and low numeric addresses must also be accessible.

If execution reaches the terminal loop, accesses succeed, and dependencies continue returning, execution continues indefinitely.

Passing an address to a dependency does not establish whether that dependency retains, mutates, releases, or otherwise manages the referenced storage.

## Behavior

### Widths and arithmetic model

The representation distinguishes unsigned 8-bit selector reads, 8-bit stores, 16-bit stores, and 32-bit word accesses. Most numeric address calculations use represented 32-bit values. Some dependency results occupy 64-bit containers whose low and high 32-bit portions are consumed separately.

Narrow stores retain the low eight or sixteen bits. Signed presentation does not introduce range checking.

Numerical deductions below are conditional on a **32-bit machine interpretation**: multiplication and left shifts retain the low 32 bits; explicitly unsigned right shifts introduce zeros. This does not establish portable semantics for signed overflow, negative signed shifts, or pointer conversions.

All address scaling is numeric, not typed-pointer element scaling. Alignment, endianness, access atomicity, and mapped-memory behavior remain unresolved.

### Opening calls and argument-derived halfword stores

Four indirect calls precede the first explicit store:

1. A call receives twice the third input’s numeric address and the ambient 32-bit input shifted left by four.
2. A call has no explicit arguments.
3. A call receives the doubled third-input address in both explicit positions.
4. A call has no explicit arguments.

Let \(P\) denote the third input’s numeric address, \(V\) the fourth input, and \(H\) the ambient signed 16-bit input.

The opening halfword trace consists of:

- A store of \(V\) at \(2P\).
- A store of the low sixteen bits of \(H\) shifted left by five at \(P\).
- Eight ordered pairs of stores, each targeting \(128P\) before \(64P\).

At \(128P\), the first four pair payloads are \(V\), and the last four are zero. At \(64P\), the first pair payload is the truncated shifted ambient value; the remaining seven are the low sixteen bits of \(P\) shifted left by seven.

Aliasing does not eliminate any represented access or change its order.

### Three opening global observations

The opening address global is observed three times before the first global-derived halfword store:

| Observation | Captured role |
|---|---|
| First | Seed for four large-scale destinations |
| Second | Seed for the scale-32 destination |
| Third | Seed for the scale-64 destination |

Six zero-valued halfword stores follow, in this destination order:

1. Third observation multiplied by 64.
2. Second observation multiplied by 32.
3. First observation multiplied by 1,048,576.
4. First observation multiplied by 524,288.
5. First observation multiplied by 1,048,576.
6. First observation multiplied by 524,288.

No dependency call separates the three observations, but equal observed values are not guaranteed. Concurrent mutation or access-sensitive storage may distinguish them.

### Five phase-clear assignments and their boundaries

Exactly five explicit zero assignments to the phase-clear global are visible. Their statement-level placement is established independently of uncertainty about storage layout or dependency interfaces.

| Assignment | Established placement |
|---|---|
| First | Immediately after the six opening global-derived halfword stores, before the following call sequence |
| Second | After the next two call pairs: a four-zero-argument call followed by a no-explicit-argument call, then a two-zero-argument call followed by a no-explicit-argument call |
| Third | After the subsequent result-transforming call chain, before the chain that introduces separately consumed multiword results and derived halfword destinations |
| Fourth | After the later derived halfword groups, including their concluding repeated stores, and before the zero-valued-argument call phase leading to twelve zero-address halfword stores |
| Fifth | Immediately after those twelve stores, before another dependency chain and further halfword groups |

Between the second and third assignments, the transforming chain passes zero-valued arguments, a captured result shifted left by eight, the unshifted result, and later captured results in distinct argument positions.

Each assignment establishes zero at that assignment boundary only. Subsequent dependencies may change the global or overlapping storage. Neither the ordering above nor the five-assignment count depends on resolving the complete global layout; the externally atomic width of these assignments remains unknown.

### Dependency transformations and derived halfword phases

The intervening chains use calls with zero through four explicit arguments. Some results are ordinary represented words; others expose separately consumed low and high 32-bit portions. Additional register outputs later supply destinations or arguments without an established ordinary return-value interface.

Several groups form a numeric base by shifting a dependency-produced word left by sixteen. Halfword destinations include:

- Twice that base.
- The base itself.
- The base plus its low-24-bit field shifted unsigned right by fourteen.
- The base multiplied by 256.
- That scaled base plus a further dependency result.

Calls sometimes intervene between address preparation and the associated stores. Prepared scalar values remain captured in the represented data flow; memory and globals are not thereby preserved.

Under the conditional arithmetic model, these bases have sixteen low zero bits. Their low halfwords, including after further left shifts by two, eight, or ten, are zero. The masked displacement is a multiple of four between 0 and 1020. Scaling by 256 may wrap.

Not all payloads in these groups are consequently zero: some depend on other captured results or masked fields. Repeated zero stores remain observable accesses.

### Twelve explicit zero-address stores and following groups

After the fourth phase-clear assignment, a call phase uses explicitly zero-valued arguments. Some calls have arguments even though all those arguments evaluate to zero.

The subsequent twelve halfword stores have represented effective address zero and payload zero. No null check, skip, or alternate destination is visible. Numeric address zero is an actual access destination.

The fifth phase-clear assignment follows these twelve stores. Further dependencies then produce halfword destinations through ordinary results and additional register outputs. These groups include repeated stores at twice a captured numeric address and then at that address itself.

Only after these following halfword groups does the payload/address global receive its earlier explicit zero assignment, described next.

### Earlier payload/address-global lifecycle

Before the long word-and-selector phase begins, the payload/address global is explicitly assigned zero. The expression producing that assignment is zero from the represented local data flow.

Dependencies then execute, an initial dependency-derived word destination receives zero, and the long selector and word phase proceeds. The earlier assignment is not a preservation guarantee across this interval.

Much later, but still before the second clear of this global:

- A dependency result supplies a high 32-bit portion used to address a word store at four times that portion, plus 20.
- That store receives a masked-and-shifted payload derived from an earlier captured dependency result.
- **After that store and before the next dependency chain**, the payload/address global is read into a captured 32-bit value.
- Following the intervening calls, a word destination at four times a later dependency result, plus 20, receives that captured global observation shifted left by five.

This observation is distinct from both observations following the later clear. Its value is not established as zero: dependencies separate it from the earlier zero assignment. Calls after the observation do not turn the later shifted payload into a fresh global read.

### Selector-driven byte updates and the earlier pointer-like observation

Many byte updates read an unsigned selector byte from a calculated address. The selector’s numeric value plus 17 is then the destination of a byte store. Such destinations range from 17 through 272 inclusive.

Payloads include zero, truncated dependency results, the low byte of a word read, and shifted portions of captured words. Other byte stores directly target a full-width base plus one, plus 17, or another displacement; those destinations do not have the selector-range restriction.

Calls commonly separate a potentially nonzero update from a later selector read. The later observation may select a different destination. These operations do not establish a uniform array traversal.

One earlier observation of the pointer-like global has a specific captured lifetime:

- The observed full-width numeric value immediately supplies a direct byte destination at that value plus 17, receiving zero.
- Its captured value survives intervening dependency calls and an intervening selector-driven byte update.
- A later unsigned selector byte is read at twice that **captured value**, plus one.
- The selected numeric destination, selector plus 17, receives zero.

The later selector is a fresh byte observation, not another pointer-like-global observation. A dependency changing the global does not change this captured selector-read seed. This earlier global read is also distinct from the two late observations below.

### Word state, partial records, and direct byte transitions

Word stores repeatedly target calculated bases plus 20. Bases include dependency results scaled by four or sixteen, more heavily scaled captured values, and masked or shifted fields.

Payloads include zero, captured selectors, dependency-derived values, memory-read values, and the earlier captured payload/address-global observation shifted left by five. Some word reads instead supply later address calculations.

Record-like accesses establish word fields at offsets zero and four, and addresses at offset twelve passed to dependencies. They do not establish a complete record layout, collection size, allocation boundary, or ownership model.

At one captured full-width base plus 17, the function stores byte value 8, executes dependency calls, then stores byte value 5 at the same captured destination. Dependencies may modify the byte between or after these stores. Other direct byte updates include paired destinations at base plus 17 and base plus one.

### Independent observations at numeric address 0x44

Three direct word reads of numeric address 0x44 have separate roles:

1. After the direct byte store of 8, a word read supplies a dependency argument.
2. After intervening calls and the direct byte store of 5, a fresh word read supplies another dependency argument.
3. Much later, after further calls and memory effects, another fresh word read supplies a word-store payload at eight times a dependency-derived value, plus 20.

These are not one captured observation.

A subsequent word read instead uses a calculated base plus offset 0x44. The base is a captured dependency result masked to its low thirty bits and shifted unsigned right by twenty. It ranges from 0 through 1023 under the conditional model.

That calculated access coincides with numeric address 0x44 only when the base is zero. Its contents supply a separate later word-store payload. Operand evaluation order within the compound store is unresolved, but the payload read precedes completion of that store.

### Later payload/address and pointer-like observations

The payload/address global is explicitly cleared again. Dependencies execute, and a dependency-derived word destination receives zero. **After that store**, the global is read into a new captured 32-bit payload.

Further calls precede a fresh pointer-like-global observation. Its numeric value plus 17 receives the captured payload’s low byte.

After additional calls, the pointer-like global is read again. This second late captured observation supplies:

- A direct byte destination at its value plus 17, receiving the low byte of the captured payload shifted unsigned right by twenty-two.
- After another dependency chain, the seed of a word read at its captured value multiplied by 64.

The scale-64 word supplies further calculations and is first stored at four times its own numeric value, plus 20.

**After that read and store**, the payload/address global is observed again. This new observation, multiplied by 33,554,432, becomes a captured address base. Following another call chain, that base plus 20 receives the previously captured scale-64 word.

Consequently:

- The earlier shifted-by-five observation, the later byte-payload observation, and the final address-forming observation are three distinct reads.
- Neither clear establishes a later observation as zero.
- The scale-33,554,432 address does not derive from either earlier captured payload.
- The second late pointer-like observation remains the scale-64 seed despite subsequent changes to that global.

### Bounded assignment and terminal repetition

A dependency-produced unsigned word shifted right by eighteen is assigned to another global. The assigned value is between 0 and 16,383. This bound applies at assignment, not necessarily after later calls.

Two late call arguments shift values unsigned right by nineteen after those values were already shifted right by eighteen. Both arguments are zero under the conditional 32-bit model.

Before the terminal loop, a dependency result shifted left by two is captured. An unsigned selector is read at numeric address one, and selector plus 17 receives the captured value’s low byte.

Each loop iteration executes dependency chains, rereads the selector at address one, and writes at the newly selected destination plus 17.

The first loop-body payload is the low byte of the initial captured value shifted unsigned right by twenty-two. The payload-bearing value is then explicitly set to zero, making subsequent loop-body payloads zero.

A separate call-argument value is refreshed from dependency results shifted left by two. Calls can therefore receive changing values after the byte payload becomes zero. Each captured selector also supplies a later argument shifted left by eighteen.

No termination condition is represented.

## Side effects

Explicit effects include indirect calls, halfword stores, selector-byte reads, direct and selector-derived byte stores, word reads and stores, global observations, five phase-clear assignments, two payload/address-global clears, and a later bounded global assignment.

No transaction, rollback, synchronization, atomicity, idempotence, reentrancy, or thread-safety guarantee is established.

A faulting access or nonreturning dependency can prevent later effects after earlier effects have occurred. Repeated accesses and intermediate states may be distinguishable through mapped storage, aliases, or concurrent observation.

## Dependencies

F-1104ccef2bbb is the supplied opaque identity of the subject. No distinct authoritative opaque IDs are supplied for the indirect targets; they remain **unresolved indirect dependencies**. They must not be identified as recursive calls to F-1104ccef2bbb merely because it is the only mapped identity.

Established interface forms include zero through four explicit arguments, represented 32-bit results, 64-bit result containers consumed by halves, and additional register outputs.

Target identities, complete calling conventions, preservation rules, memory effects, ownership actions, failure behavior, and return behavior are documented_only. A call with no explicit arguments is still observable and may change globals or memory.

## Acceptance examples

These are conditional static consequences, not executed tests. Unless stated otherwise, dependencies return and required accesses succeed.

1. **Opening ordering.** The first stores target \(2P\), \(P\), then eight ordered \(128P\)/\(64P\) pairs. A replacement preserving only final contents is insufficient.

2. **Separate opening reads.** Opening-global observations of 1, 2, and 3 produce zero halfword destinations 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

3. **Phase-clear boundaries.** A trace placing the second clear before completion of the initial two call pairs, or the fifth clear before the twelve zero-address stores, does not match the represented order. A dependency changing the global immediately after a clear is not excluded.

4. **Zero address is not rejection.** If \(P=0\), opening stores target zero. The separate twelve-store phase also targets zero without a visible null check.

5. **Selector boundary.** Selector 255 selects numeric destination 272. A signed-byte interpretation is not equivalent.

6. **Earlier captured pointer seed.** If the earlier pointer-like observation yields 0x100, the direct zero-byte destination is 0x111. Even if calls change the global to 0x200, the later selector read uses 0x201. If that byte is 255, the subsequent zero store targets 272.

7. **Earlier global payload is not forced to zero.** If dependencies change the payload/address global after its initial clear and its earlier captured read yields 3, the later shifted word payload is 96. A subsequent global change does not replace that captured payload.

8. **Distinct late observations.** If the post-second-clear payload read yields 0x004000AB and the final address-forming read yields 3, the relevant byte payloads are 0xAB and 1. The later word destination is 0x06000014 under 32-bit arithmetic.

9. **Late captured pointer seed.** Late pointer-like reads of 0x10 and 0x20 produce byte destinations 0x21 and 0x31. The scale-64 word read uses 0x800 despite subsequent global mutation.

10. **Independent 0x44 reads.** Different values returned by the three direct reads feed their respective calls or word store. The calculated-base-plus-0x44 read uses its own address and contents.

11. **Persistent terminal behavior.** The first loop-body payload may be nonzero; subsequent payloads are zero. Selector reads and dependency calls continue. An environmental fault has no established error return or rollback.

## Uncertainties

- **documented_only — interface recovery:** Explicit arguments do not account for all incoming machine-state dependencies.
- **documented_only — arithmetic fidelity:** Exact signed arithmetic, pointer conversion, overflow, and target address semantics remain unresolved.
- **documented_only — memory environment:** Alignment, endianness, low-address accessibility, concurrency, and access-sensitive behavior are unknown.
- **documented_only — global layout:** Full storage widths and alias relationships are unavailable. This does not obscure the five established phase-clear assignment boundaries.
- **documented_only — dependencies and ownership:** Targets, complete interfaces, preservation, retention, release, and failure behavior are unknown.
- **documented_only — expression ordering:** Statement-level boundaries are visible; some within-expression operand ordering is not.
- **documented_only — completeness:** Grouped dependency descriptions do not provide an authoritative per-call target specification. Omitted regions cannot be reconstructed from the supplied representation.
- **Inferred intent only:** Initialization and device-control interpretations remain hypotheses.

## Evidence

The supplied static representation establishes the described access widths, opening trace, three opening global observations, five phase-clear assignments and their dependency boundaries, twelve zero-address stores, earlier and later payload/address-global lifecycles, three distinct pointer-like-global observations, independent 0x44 reads, direct 8-to-5 transition, and unconditional terminal repetition.

Annotations concerning omitted unreachable regions and overlapping global storage limit completeness and layout claims; they do not establish additional behavior.

No runtime tests, execution traces, memory observations, dependency inspections, or implementation verification have been performed. Numerical examples are conditional static deductions, not observed executions.
