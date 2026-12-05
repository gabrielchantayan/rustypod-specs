<!-- Trusted provenance: F-d6a624ca37cd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d6a624ca37cd

## Purpose

F-d6a624ca37cd performs an ordered sequence of indirect calls and address-derived memory accesses, then enters an unconditional repeating call-and-write cycle. The supplied static representation contains no normal return.

**Established static evidence:** explicit memory accesses include byte reads and writes, halfword stores, and 32-bit word reads and writes. The function repeatedly clears shared storage, samples globals at distinct points, assigns a shifted call result to another global, and uses ordinary and secondary call-result channels in address calculations.

**Inferred intent:** the long pre-loop sequence may represent initialization or preparation for persistent processing. No subsystem, device-register meaning, resource lifecycle, or successful-initialization guarantee is established.

This is a contract for the supplied representation, not a claim that it is executable or accurately recovered. Apparent accesses to numeric address zero, additional incoming machine state, unresolved calls, and overlapping shared-storage views limit stronger conclusions.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use is visible. |
| Second | 32-bit opaque value | No explicit use is visible. |
| Third | 32-bit pointer representation, nominally addressing signed 16-bit storage | Used numerically to derive multiple store addresses, including its own address. |
| Fourth | 16-bit opaque value | Supplies early halfword stores. |

The third input is not explicitly loaded as a halfword. Its nominal type establishes neither an array layout nor a required allocation extent. Multiplication of its numeric address is not ordinary indexing relative to an object base.

### Additional incoming state

The representation also consumes:

- An incoming 32-bit machine value, shifted left by four for the first call.
- An incoming signed 16-bit machine value, shifted left by five for early stores.
- An incoming continuation-related value used to derive the first indirect target.

These are effective inputs absent from the declared four-argument interface. Their initialization and calling convention are **documented_only**.

### Output, completion, and preconditions

The declared result is void. There is no explicit success value, error code, or output record.

If all reached dependencies return and all reached accesses complete, execution enters the terminal loop and continues without normal return. A dependency may instead fail to return; a memory access may prevent continuation. Neither outcome is explicitly handled.

Progress requires valid indirect targets, the necessary incoming machine state, and accessible memory for every reached access. Alignment requirements and whether very low numeric addresses are usable are environmental prerequisites, not checks performed here.

### Widths and arithmetic

Explicit byte, halfword, and word accesses have widths of 8, 16, and 32 bits respectively. Integer and pointer calculations are represented principally at 32 bits. Some results occupy 64-bit containers whose lower and upper 32-bit portions are consumed separately; this does not establish a single numerical 64-bit return convention.

Byte and halfword stores retain the low 8 or 16 bits. They do not saturate. Unsigned right shifts are logical.

Where stated below, a **32-bit bit-vector interpretation** means left shifts and arithmetic retain the low 32 bits. Exact signed-overflow, address-wrap, and pointer-conversion semantics remain **documented_only**. Arithmetic simplifications depending on that interpretation are conditional, not unconditional portability claims.

## Behavior

### Entry and input-derived stores

Four indirect calls precede the first explicit store. The first receives twice the third input’s numeric address and sixteen times the additional incoming 32-bit value. The third receives twice the third input’s address and the retained doubled address from entry. The second and fourth have no explicit arguments.

For this section, \(P\) denotes the third input’s numeric address, \(V\) the fourth input, and \(S\) the incoming signed 16-bit value. These are specification notation.

The halfword-store trace is:

1. Store \(V\) at \(2P\).
2. Store the low 16 bits of \(32S\) at \(P\).
3. Store \(V\) at \(128P\), then the low 16 bits of \(32S\) at \(64P\).
4. Perform three further pairs: \(V\) at \(128P\), then the low 16 bits of \(128P\) at \(64P\).
5. Perform four pairs: zero at \(128P\), then the low 16 bits of \(128P\) at \(64P\).

Repeated stores are separate events. A final-memory-image description is insufficient where aliasing, device mappings, or external observation makes repetition significant.

### Three early shared-seed observations

The next clearing group performs **three distinct reads of the same represented shared seed**, in this order:

| Observation | Retained use |
|---|---|
| First | Destinations scaled by \(2^{20}\) and \(2^{19}\), each cleared twice. |
| Second | Destination scaled by 32. |
| Third | Destination scaled by 64. |

All three observations precede the first clearing store. Store order differs from read order:

- Clear the third observation multiplied by 64.
- Clear the second observation multiplied by 32.
- Clear the first observation multiplied by \(2^{20}\).
- Clear the first observation multiplied by \(2^{19}\).
- Repeat the last two clears in the same order.

Each clear is a halfword store of zero. No equality among the three observations is established. Even without intervening explicit calls, treating them as one retained read would discard represented observations.

### Call-mediated halfword groups

The following region interleaves calls with halfword stores. Calls receive zeros, retained results, shifted results, and separately extracted lower and upper result portions. Some high portions are shifted left by 19, 16, or two before use.

Several address seeds are formed by shifting a 32-bit result portion left by 16. Their store destinations include:

- Twice the seed.
- The seed itself.
- The seed plus its low 24 bits shifted logically right by 14.
- 256 times the seed.
- A call-supplied offset plus 256 times the seed.

One early group clears twice the seed, clears the masked-offset destination, rewrites twice the seed with a shifted value, and then writes at the seed. Later groups carry a retained halfword value into the next group’s masked-offset store; these groups are not independent clear operations.

Under the 32-bit bit-vector interpretation, a seed formed by a left shift of 16 has its low 16 bits clear. Halfword stores sourced from that seed shifted left by eight or ten therefore contain zero. This says nothing about destination safety.

The region also contains stores through a masked-and-shifted address derived from a seed, repeated stores at twice a seed and at the seed, and repeated clears at destinations scaled from the seed’s upper portion. Calls between groups remain observable and may affect shared memory.

### Zero propagation and secondary-result addresses

A later group retains explicit zeros while passing shifted and extracted versions through dependencies. Under ordinary 32-bit bit-vector arithmetic, it performs twelve separate halfword stores of zero to numeric address zero.

These are not represented null checks or harmless placeholders. Continuation requires those accesses to complete, or independent evidence that the representation is inaccurate.

After further calls, a returned address supplies two halfword clears: twice that address, then the address itself.

Four additional groups use secondary result channels as destination addresses. The first three each perform two repetitions of clearing twice the supplied address and then the supplied address. The fourth performs one such pair. No validation or ownership classification of these destinations is visible.

### Distinguishable shared-state chronology

The following labels distinguish access roles without asserting that the underlying storage is disjoint:

- **Clear-state global:** the global explicitly cleared five times.
- **Sampled-state global:** the global explicitly cleared twice and sampled later.
- **Address-view global:** the separately named global view used as an address component.
- **Shifted-result global:** the destination of the late result-derived assignment.
- **Seed global:** the source of the three early observations described above.

Their actual widths and alias relationships are **documented_only** where not established by an explicit access.

The five clear-state assignments occur in this order:

1. Immediately after the early seed-derived clearing stores.
2. After the first zero-valued call group and before another four-zero-argument call.
3. After the next result-forwarding call groups and before the groups consuming split results.
4. After the long derived-halfword region, before the zero-propagation call groups.
5. Immediately after the twelve address-zero halfword stores.

Each explicitly assigns zero. No direct read of this particular named view is visible, but dependencies or overlapping views may observe or modify its storage.

The sampled-state chronology is separate:

1. After the secondary-result halfword groups, the function assigns it an expression that evaluates to zero from a retained zero.
2. Much later, it samples this global **before** a call chain. After that chain, a word store at a call-derived destination plus 20 receives the retained snapshot shifted left by five. The snapshot is not refreshed at that store.
3. After further word-linked and byte-directed processing, the function explicitly clears this global a second time.
4. Calls follow that clear. A call-derived word destination is cleared, and only then is the global sampled again. This second snapshot supplies byte-store values and arguments shifted left by two or right by six. A later byte store uses the same snapshot shifted right by 22.
5. After additional calls and a word access based on the address-view global, the sampled-state global is read again. This third snapshot is multiplied by \(2^{25}\) to derive a destination. A subsequent call chain intervenes before a word is stored at that retained destination plus 20.

The second and third snapshots are not necessarily zero. Neither can be substituted for the other, nor for the first snapshot.

The address-view global has three separate visible observations:

1. During the long byte-directed region, its converted value supplies a direct destination at that value plus 17 for a zero byte store. The retained value also feeds subsequent calls and a later byte lookup at twice that value plus one.
2. After the sampled-state global’s second clear and subsequent sampling, the address-view global is read again to select a direct destination plus 17 for the low byte of the retained sampled-state snapshot.
3. After further calls, it is read again. This observation selects a direct destination plus 17 for the snapshot shifted right by 22. After another call chain, the retained address-view observation multiplied by 64 supplies a word-load address. That loaded word is stored at four times itself plus 20 and later at the destination derived from the sampled-state global’s third snapshot.

These address-view observations are not byte lookups from a calculated memory address. Their source width and relationships to other shared views remain unresolved.

Finally, shortly before terminal preparation, a dependency result represented as unsigned 32 bits is logically shifted right by 18 and **assigned to the shifted-result global before further calls**. This is an explicit non-clear assignment dependent on the result. The shifted value also supplies subsequent arguments. It ranges from 0 through 16383, so its later logical right shift by 19 is zero. No later preservation of the assigned global is guaranteed.

### Byte-directed and word-linked operations

A recurring access pattern reads an unsigned byte from a calculated address and uses that byte’s value as a numeric destination component. The associated byte store targets the selected value plus 17.

Thus a lookup value from 0 through 255 selects numeric addresses 17 through 272 inclusive. It does not select an element relative to an established object base.

Store values include zero, low bytes of loaded words or shifted results, and bytes obtained after logical right shifts by 22. Later explicit lookups must be performed separately: intervening calls can change lookup memory.

Other accesses are distinct:

- Direct byte stores at derived bases plus 17 and plus one.
- A direct byte store at a derived base plus 28.
- Word stores at scaled call-derived values plus 20.
- Word loads from calculated locations plus 20.
- Record-like word loads at offsets zero and four, followed by calls receiving an address twelve bytes into the region.

These offsets describe access locations, not a complete object layout, allocation size, or ownership model.

### Separate observations of numeric address 68

The representation contains three distinct word reads from numeric address 68 and a later read from a derived address plus 68.

Their chronology is:

1. A retained region’s first word is read and shifted left by ten. A byte at that region plus 17 is set to 8. A fresh word read from numeric address 68 then supplies an argument to a call chain.
2. After that chain returns, the byte at the retained region plus 17 is set to 5. A second fresh word read from numeric address 68 supplies an argument to a different call chain.
3. Much later, after the sampled-state processing and further byte-directed operations, a third word read from numeric address 68 supplies a word store at eight times a call result plus 20.
4. After another call chain, a word is read from a derived address plus 68 and stored at four times a newer call result plus 20. The derived component is obtained by masking the earlier result to 30 bits and shifting logically right by 20.

The first two observations are separated by calls and an explicit byte write. The third is substantially later. None is a cached substitute for another. Aliasing or dependency effects may change address 68 between observations. The derived-address read is a separate access, even if arithmetic happens to make its destination coincide with 68.

### Terminal preparation and repeating behavior

Following the shifted-result global assignment, further calls and stores prepare the loop. Two separate byte lookups from numeric address one select destinations for zero byte stores, with calls between the lookups. More word stores follow, including a store using a secondary result address and repeated stores at scaled call-derived destinations plus 20.

Immediately before the loop, a shifted call result becomes a retained 32-bit value. A fresh byte read from numeric address one selects the destination for a byte store containing its low byte.

Each terminal cycle then has:

- A five-call chain whose first call receives the retained 32-bit value and the current byte selection shifted left by 18.
- A fresh byte read from numeric address one.
- A byte store at the newly selected value plus 17.
- A second five-call chain whose first call receives the first chain’s final result shifted left by two.
- Retention of the second chain’s final result shifted left by two for the next cycle.

The cycle’s byte store contains the low byte of the initial retained value shifted right by 22 on the first iteration. Its source is explicitly set to zero at the end of that iteration and remains zero for subsequent iterations.

No counter limit, cancellation check, conditional exit, or normal return is visible.

## Side effects

Explicit effects include input-derived stores, shared-state assignments, indirect-call effects, low-address accesses, and persistent loop writes.

Explicit loads are byte and 32-bit word loads. **No explicit halfword load is visible.** Halfword operations described here are stores; unknown dependency behavior does not establish additional loads by this function.

Ordering is the order exposed by the representation. Repeated stores and separate shared observations must remain distinguishable. Expressions containing multiple reads do not independently establish their physical evaluation order. No memory barriers, atomicity, volatile guarantees, bus transaction widths, or cross-thread visibility rules are established.

No explicit allocation or release operation is identifiable. Dependencies may nevertheless allocate, release, retain, or mutate memory. There is no established ownership transfer for the third input or call-provided addresses.

There are no visible bounds checks, null checks, explicit error branches, rollback, or restoration. Interrupted execution may leave all earlier writes in effect.

## Dependencies

Only F-d6a624ca37cd has a resolved opaque identity.

**F-unresolved-01** collectively denotes the unresolved indirect dependencies. It is a documentation reference, not a claim that different sites call the same function.

Visible call forms include no explicit arguments and one through four explicit arguments. Results are consumed as ordinary 32-bit values, split 32-bit portions of wider containers, and secondary machine-result channels.

Target identity, calling convention, memory effects, global preservation, ownership, failure behavior, and termination are **documented_only**. An unused ordinary result does not make a call removable.

## Acceptance examples

These are conditional static criteria, not execution results.

### Distinct early seed observations

Suppose the three seed reads yield 1, 2, and 3 respectively, arithmetic is exact for these values, and all destinations are accessible.

The halfword-clear destinations must be, in order: 192, 64, 1048576, 524288, 1048576, 524288. Substituting one seed snapshot for all three reads does not satisfy this trace.

### Truncation and repeated stores

If the incoming signed 16-bit value is 2048, its product with 32 is 65536. Associated halfword stores contain zero, not a saturated value.

The four later zero stores at \(128P\) remain four separate events interleaved with stores at \(64P\), even when their final memory image is identical.

### Sampled-state mutation

Suppose the first sampled-state snapshot is 7. The later word store sourced from that snapshot receives 224, even if a dependency changes the global before the store.

After the second clear, suppose intervening calls change the global to 9 before its next sample. The subsequent snapshot-dependent operations use 9, not the earlier clear value.

If the third snapshot is 2, its retained scaled destination is 67108864 before adding the store offset of 20. This observation must not reuse the snapshot 9.

### Independent address-68 reads

If numeric address 68 contains 11 for the first argument-producing read and a dependency changes it to 22 before the second, the two call chains receive 11 and 22 respectively. A later store-producing read uses the value observed then, not either cached argument value.

### Result-derived global assignment

If the relevant unsigned call result is 786432, the shifted-result global is assigned 3 before the following calls. An implementation that merely clears that global would not satisfy this case.

### Byte selection and continuation

A byte lookup yielding 255 selects destination 272. A later lookup yielding 3 selects destination 20.

If address zero cannot accept the represented halfword stores, reaching the terminal loop is not guaranteed and no defined error return follows. If all operations complete, the loop repeats indefinitely, using its initial shifted byte source once and zero thereafter.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered boundary, interface, and unconditional loop.
- Calling convention for additional incoming state and secondary results.
- Dependency identities and contracts.
- Signed-overflow, pointer-conversion, and address-wrap semantics.
- Endianness, alignment rules, and physical transaction widths.
- Widths and aliasing of shared-storage views.
- Meaning and accessibility of very low numeric addresses.
- Subsystem purpose and numeric state meanings.
- Concurrency, interrupts, reentrancy, ownership, and lifetime requirements.

No memory-safety, idempotence, global-preservation, successful-initialization, or eventual-completion guarantee is established.

## Evidence

This contract rests solely on the supplied static representation: explicit access widths, distinct read sites, assignment and call ordering, arithmetic dataflow, split result consumption, and the terminal unconditional cycle.

Diagnostic comments concerning omitted unreachable regions and overlapping globals are unverified data. They do not establish executable behavior or reliable symbol boundaries.

No instruction listing, dependency implementations, memory map, executable observation, or runtime validation was available. No runtime tests have been performed.
