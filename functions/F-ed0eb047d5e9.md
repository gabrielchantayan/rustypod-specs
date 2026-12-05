<!-- Trusted provenance: F-ed0eb047d5e9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ed0eb047d5e9

## Purpose

F-ed0eb047d5e9 performs a finite sequence of indirect calls, global accesses, and width-specific memory writes, then enters an unconditional loop of indirect calls and byte writes.

**Established static evidence:** the represented body has no normal return path. Its behavior depends on explicit arguments, additional incoming machine state, primary and secondary dependency results, globals, and addressed memory.

**Inferred intent:** repeated clearing and paired writes may indicate initialization followed by continuous servicing. No device, protocol, application operation, or successful initialization condition is established.

This contract describes the supplied static representation. It does not establish that the representation is executable under an ordinary standalone calling convention.

## Interface

### Explicit inputs

| Input | Represented form | Visible use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use. |
| Second argument | 32-bit opaque value | No explicit use. |
| Third argument | Address represented as a pointer to a signed 16-bit element | Used numerically in scaled address calculations and directly as a 16-bit store destination. |
| Fourth argument | 16-bit opaque value | Repeatedly stored during the initial write sequence. |

The first two arguments cannot be declared irrelevant to the actual execution interface: incomplete indirect-call signatures may omit machine-state dependencies.

Additional incoming state includes an address-related word used to form the first call target, a word shifted left by four for that call, and a 16-bit value used in early stores. Consequently, the four explicit arguments do not completely specify entry requirements.

### Output and termination

No explicit result value is specified.

If every reached dependency returns and every access succeeds, execution reaches a loop with no visible exit condition. There is no represented success return, timeout, cancellation interface, or rollback.

Faults and dependency non-return can prevent further progress. Their handling is **documented_only**.

### Widths and address interpretation

The body distinguishes 8-bit, 16-bit, and 32-bit accesses. Some dependency results occupy a represented 64-bit container whose low and high 32-bit halves are consumed separately.

Numerical address calculations repeatedly operate at 32-bit width. In this document:

- Address scaling and addition use the low 32 bits of the mathematical result.
- Left shifts discard bits beyond bit 31.
- Narrowing retains the low destination-width bits.
- Explicit unsigned right shifts insert zeros.

This bitvector interpretation describes the visible width transformations; it does not establish portable signed-overflow or signed-shift behavior.

Endianness, alignment requirements, accessible address ranges, and atomicity are unknown. Scaling an address does not establish array indexing, object bounds, or allocation validity.

### Global storage labels

The following descriptive labels identify distinct represented access sites without asserting independent storage:

| Label | Role |
|---|---|
| Clearing global | Read three times before the first global-derived clearing store. |
| Reset storage | Repeatedly assigned zero during the finite prefix. |
| Destination global | Separately sampled for later byte destinations and a cached word-address calculation. |
| State global | Assigned zero, later sampled and cached, assigned zero again, and sampled again. |
| Summary global | Receives an unsigned dependency result shifted right by 18. |

The representation reports overlapping global symbols. These labels therefore do not imply non-aliasing. In particular, zeroing reset storage does not justify replacing a later destination-global sample with zero. The destination global’s underlying storage width is not established by the supplied declarations; its sampled value is used in 32-bit address arithmetic.

## Behavior

### Initial calls and argument-derived writes

Four indirect calls precede the first explicit store:

- The first receives twice the third argument’s numerical address and the additional incoming word shifted left by four.
- The second has no explicit arguments.
- The third receives two copies of the doubled address.
- The fourth has no explicit arguments.

The first target depends on incoming machine state. Subsequent targets in this region are constant-derived. Their internal effects are unknown.

For the initial stores, let **P** denote the third argument’s numerical address, **V** the fourth argument, **R** the low 16 bits of the additional incoming 16-bit value shifted left by five, and **T** the low 16 bits of P shifted left by seven.

The store order is:

1. Write V as 16 bits at 2P.
2. Write R as 16 bits at P.
3. Perform eight ordered pairs of 16-bit stores, each first targeting 128P and then 64P.

| Pair | Value at 128P | Value at 64P |
|---|---:|---:|
| First | V | R |
| Second through fourth | V | T |
| Fifth through eighth | Zero | T |

Repeated writes are separate effects, even where their values and destinations coincide. No read of the original 16-bit object at P precedes its overwrite.

### Three-sample global clearing

The clearing global is read **three separate times before any of the following six clearing stores**.

The first sample is retained for the last four destinations. The second sample determines the second destination. The third sample determines the first destination.

| Store order | Destination | Width and value |
|---|---|---|
| First | Third sample × 64 | 16-bit zero |
| Second | Second sample × 32 | 16-bit zero |
| Third | First sample × 1,048,576 | 16-bit zero |
| Fourth | First sample × 524,288 | 16-bit zero |
| Fifth | First sample × 1,048,576 | 16-bit zero |
| Sixth | First sample × 524,288 | 16-bit zero |

There is no intervening represented dependency call between these reads, but stability is not established. External changes or special storage semantics may distinguish the samples. Even if a clearing store aliases the global, the last four addresses remain based on the already-retained first sample.

### Reset writes and initial result forwarding

Reset storage is assigned zero before successive call groups.

The groups forward explicit zeros, unshifted dependency results, results shifted left by eight, and repeated copies of retained words. Later groups split represented 64-bit results into two 32-bit halves, forward both halves, and derive additional arguments from high halves shifted by 2, 16, or 19 bits.

There is no visible status check before these results become arguments or addresses.

A zero assignment establishes storage contents at that event only. It does not constrain what an unknown dependency may subsequently write or what a later explicit global read returns.

### Result-derived halfword stores

A substantial middle region forms several bases by shifting high result halves left by 16. Calls separate the groups.

The 16-bit destination forms include:

- Twice a derived base.
- The base itself.
- The base plus its masked displacement.
- The base multiplied by 256.
- That multiplied address plus a dependency-returned offset.

The masked displacement retains the base’s low 24 bits and shifts them right by 14. Because these bases have zero low 16 bits, the displacement is between 0 and 1020 inclusive, in multiples of four.

Direct narrowing of such a base to 16 bits gives zero. Narrowing after shifting that base left by 2, 8, or 10 also gives zero. These facts constrain several repeated stores but do not make every store in this region zero.

One offset-addressed store uses a halfword assembled from a masked extraction shifted left by 15. Its low 16 bits can be zero or hexadecimal 8000. Later stores also use the low 16 bits of a dependency-returned offset.

Near this region’s end, additional pairs target a reduced address derived from masked base bits, the original derived base, and addresses obtained by shifting its upper portion. Their repeated stores remain distinct.

No address validity, object layout, or ownership follows from these calculations.

### Literal-zero clearing

A later call sequence uses operands that remain explicitly zero in the represented local data flow. It is followed by twelve consecutive 16-bit stores of zero to numerical address zero.

There are no intervening represented calls within those twelve stores.

The address must not be replaced with an inferred buffer or hardware base. Whether low-address access is executable or reflects limitations of the supplied representation remains unknown.

### Dependency-derived pointers

A dependency result is used for two 16-bit zero stores: first at twice its numerical address, then at the address itself.

Four further groups obtain addresses through secondary result channels:

- Each of the first three groups repeats the doubled-address/direct-address zero pair twice.
- The fourth performs one pair.

The primary result alone does not determine these addresses. Their origin, lifetime, bounds, and ownership are unknown.

The state global is then assigned a locally established zero value. Later reads are not interchangeable with this assignment.

### Byte selection and word-state accesses

The following long region alternates indirect-call chains with explicit byte and word effects.

A recurring mechanism reads an unsigned byte at a computed source address, widens it, adds 17, and writes one byte at that numerical destination. For this mechanism alone, destinations range from decimal 17 through 272 inclusive. The selector is not a full-width pointer read.

Values written through this mechanism include:

- Zero.
- Low bytes of shifted dependency results.
- Low bytes of 32-bit memory reads.
- A retained unsigned word shifted right by 22.
- A masked extraction shifted right by 20.

Some selector sources are scaled result-derived addresses plus one; others are derived from previously read bytes. Calls separate many repeated selector reads, so the destination may change even where the selector source address is unchanged.

Word accesses include destinations at four or sixteen times a result plus 20, other scaled bases plus 20, and reads four bytes beyond a working base. Some working addresses advance by eight; others are replaced by doubled bytes, shifted result halves, or heavily scaled addresses.

These distinctions prohibit treating the whole region as a uniform record traversal. Where two memory reads contribute to one store expression, the representation does not independently establish their machine-level mutual ordering; both supply the corresponding store.

### Ordered destination-global samples

The destination global has three meaningful, separate samples:

1. **Earlier zero-byte destination.** A fresh sample supplies a byte destination at sample + 17, where zero is written. The sample is retained through subsequent calls, forwarded as arguments, and later used to locate a selector byte at twice the retained sample plus one.
2. **Later retained-value destination.** Much later, after the state global’s second zero assignment and subsequent calls, a fresh destination-global sample supplies another destination at sample + 17. This store uses the low byte of a cached state-global value.
3. **Subsequent shifted-value destination.** After further calls, another fresh destination-global sample supplies a destination at sample + 17. The stored byte is the cached state value shifted right by 22 and narrowed.

The third sample is then retained across another call chain. A 32-bit word is read at **64 times that retained sample**. The loaded word is stored at four times its own numerical value plus 20.

That word-address calculation does not reread the destination global. Conversely, neither later byte destination may reuse the earlier sample.

### Ordered state-global samples

The state global has a separate sampling history:

- After its first zero assignment and many intervening calls, a fresh sample is cached before another call chain. A later 32-bit store writes that cached sample shifted left by five to a result-derived destination.
- Much later, the state global is assigned zero again. Calls follow, then a result-derived 32-bit destination receives zero. Only after that store is the state global freshly sampled.
- This second cached sample survives further calls. Its low byte supplies the second destination-global byte store above; its right-shifted value supplies the third. It is also transformed into dependency arguments.
- After the word read using the cached third destination-global sample and the resulting self-derived word store, the state global is read again. This fresh sample is multiplied by 33,554,432 to form a retained destination base.
- Calls then intervene before a 32-bit store at that retained base plus 20. The stored value is the word previously loaded through the cached destination-global sample.

The heavily scaled destination therefore uses the newest state-global sample, not the earlier cached value or either explicit zero assignment. Its address is fixed before the intervening calls.

### Other later accesses

Additional visible effects include:

- Paired byte stores at offsets 17 and 1 from the same computed base.
- A byte store of 8 at offset 17, followed after calls by a byte store of 5 there.
- Separate 32-bit reads from numerical address hexadecimal 44 used in the calls surrounding those stores.
- Later copying from hexadecimal 44 and from an extraction-derived address plus hexadecimal 44 into result-derived word destinations.
- Reads of words at offsets zero and four from computed bases, with addresses twelve bytes beyond those bases passed to dependencies.
- A byte store at a result-derived base plus 28.
- Repeated byte-selector reads from address 1.

These accesses establish individual widths and offsets, not a complete structure definition. Fixed-location reads separated by calls remain separate observations.

Near the finite prefix’s end, an unsigned 32-bit dependency result is shifted right by 18 and stored in the summary global. The retained value lies between 0 and 16,383. Shifting that retained value right by 19 gives zero. Another later result undergoes the same right-shift transformation without a visible assignment to that global.

Further word stores use fresh primary or secondary results as destinations, retained selector values as data, explicit zero, and scaled dependency results.

### Terminal loop

Before the loop, a dependency result shifted left by two becomes a retained 32-bit value. The body reads an unsigned byte from address 1 and writes the low byte of the retained value at selector + 17.

Each loop iteration performs:

- An ordered call chain whose first call receives the current shifted result and the previously retained selector shifted left by 18.
- A fresh unsigned-byte read from address 1.
- A byte store at that fresh selector + 17.
- Another call chain that produces the next result shifted left by two.

The first iteration’s byte-store value is the low byte of the original retained value shifted right by 22. Every subsequent iteration writes zero, because the separate retained source for that value is explicitly set to zero after the first iteration.

Call inputs may continue changing. Destination selection is refreshed each iteration. There is no visible loop exit.

## Side effects

Explicit effects include indirect calls, global reads and writes, byte and halfword stores, word reads and stores, and indefinitely repeated call/write activity.

Repeated stores cannot be collapsed to final contents. Fresh samples cannot be replaced with earlier assignments or cached samples. Conversely, a retained sample must not be silently refreshed after calls.

Scaled addresses may alias each other, selector storage, or globals. A store can therefore affect later reads. No non-aliasing or concurrency guarantee is established.

No explicit allocation, release, ownership transfer, or lifetime extension is identified. Unknown dependencies may allocate, retain, release, or invalidate storage; this contract assumes none of those behaviors away.

The visible body supplies no null, bounds, alignment, overflow, or dependency-result validation. There is no explicit error return, recovery, or rollback. An uninterrupted trace requires every reached call target and memory access to remain supported. Failure behavior is **documented_only**.

## Dependencies

**F-000000000001** is an opaque documentation ID for an unresolved indirect-call occurrence. It does not assert that different occurrences share a target or contract.

Occurrences have zero to four explicitly represented arguments and may supply:

- A primary 32-bit result.
- A represented 64-bit result split into two 32-bit halves.
- A secondary result used as an integer or address.

Unknown effects include global mutation, addressed-memory mutation, allocation, release, and non-return. Displayed argument counts do not independently establish complete calling signatures or register-preservation rules.

Concrete target identities and dependency implementations are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests. Address examples require supported accesses and returning dependencies.

### Distinct clearing samples

If the clearing global’s three successive reads return 1, 2, and 3, the six zero-halfword destinations are, in order:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Deriving all six from one sample would violate the represented sampling behavior.

### Initial narrowing

If P is 512, T is zero. Pairs two through eight therefore write zero at 64P. The first pair’s second value still comes from the additional incoming 16-bit state.

### Byte-selector boundary

A selector byte of 255 produces destination 272 for the offset-17 mechanism. It must not be interpreted as a 32-bit pointer loaded from the selector source.

### Fresh destinations, cached state

Suppose the state sample after its second zero assignment is hexadecimal 00C0007A. If the next two destination-global samples are 100 and 200, the corresponding stores write byte 122 at address 117 and byte 3 at address 217.

The later word read uses address 12,800, derived from the retained third destination-global sample of 200, even if calls subsequently change that global.

### Fresh heavily scaled destination

If the final state-global sample is 1, the later word destination is 33,554,452. Changing the global during intervening calls does not change this already-computed destination. Reusing the earlier cached state sample would be incorrect.

### Loop transition

For a pre-loop retained value of hexadecimal 00C00000, the first loop iteration writes 3; subsequent iterations write zero. Each iteration independently reloads its destination selector.

If all calls and accesses continue indefinitely, a normal return after finitely many iterations does not match the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and incoming-state requirements.
- Accuracy of represented boundaries, types, and secondary result channels.
- Dependency identities, signatures, preservation rules, and ownership effects.
- Global storage widths where declarations are absent, overlap, and access atomicity.
- Endianness, alignment, valid address ranges, and fault handling.
- Executability and meaning of zero and other low-address accesses.
- Whether storage is ordinary memory or externally observable hardware.
- Complete memory layouts and admissible inputs.
- Effects of regions reported as omitted or unreachable.

The initialization/service interpretation remains inferred intent only.

## Evidence

This contract is based on static inspection of the supplied representation. The prior draft and reviewer feedback are not independent proof of behavior.

The representation supports the described width transformations, three-sample clearing sequence, separate global sampling and caching events, secondary-result use, explicit memory effects, and unconditional terminal loop. Reports of omitted regions and overlapping globals limit conclusions about executable boundaries and object layouts.

The review context supplies a provenance envelope identified as host-generated from the pinned input manifest. That provenance identifies the reviewed input; it does not independently validate the represented behavior. No snapshot hash is reproduced here.

No runtime tests have been performed. No dependency implementation, executable trace, or independent machine-level validation is available in the supplied material.
