<!-- Trusted provenance: F-7c3fab195bb3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7c3fab195bb3

## Purpose

F-7c3fab195bb3 performs an ordered sequence of indirect invocations and narrow memory updates, then enters an unconditional, nonterminating call-and-write cycle.

**Established static evidence:** the supplied representation has no normal return, explicit error result, or exit from the terminal cycle. Direct accesses use addresses derived from the third explicit argument, implicit entry state, global values, dependency results, and existing memory contents.

**Inferred intent:** repeated clearing and recurring field offsets suggest initialization or control-state programming. No particular device, protocol, object model, or application purpose is established.

This contract preserves observable evaluations, snapshots, and repeated transactions. Numerically equal addresses do not justify merging accesses. Continued execution is conditional on dependencies returning and each access being supported by the execution environment.

## Interface

### Explicit inputs

| Input | Represented width | Visible role |
|---|---:|---|
| First argument | 32 bits | No direct use in the supplied body. |
| Second argument | 32 bits | No direct use in the supplied body. |
| Address argument | 32-bit address representation | Supplies direct halfword destinations and numeric operands for other addresses and payloads. |
| Payload argument | 16 bits | Supplies repeated early halfword writes. |

Let **A** denote the numeric address argument and **P** the payload. These are documentation labels, not implementation identifiers.

A is not established as a conventional buffer base. Addresses such as 64 × A are numeric scalings, not ordinary element offsets. No length, capacity, ownership flag, cancellation input, or execution limit is supplied.

### Implicit inputs and state

Execution also depends on:

- Entry state used to form the first indirect target.
- An implicit 32-bit value shifted left by four for the first invocation.
- An implicit signed 16-bit value, denoted **S**, shifted left by five for early stores.
- A 32-bit multiplier global.
- Reset storage, a reset-related selector global, scratch storage, and another result-receiving global.
- Primary and secondary dependency-result channels.
- Existing memory at computed and fixed addresses.

The explicit arguments alone cannot determine a complete trace.

### Outputs and arithmetic

There is no represented return value. If execution reaches the final cycle and its operations continue successfully, the function does not return.

Access widths are 8, 16, and 32 bits. Some dependency results are represented as 64 bits and separated into low and high 32-bit components. Narrow stores retain the numerical low 8 or 16 bits; a low-byte transfer from a 32-bit read does not establish the byte at the lowest source address.

Unsigned right shifts are logical. Address calculations must respect the represented widths rather than use unbounded arithmetic.

**documented_only:** exact signed-overflow, signed-left-shift, address-wrap, and pointer-conversion semantics are unresolved. Examples explicitly using machine-bit-pattern arithmetic assume 32-bit calculations with discarded high bits.

## Behavior

### Entry and input-derived halfword writes

Four indirect invocations precede the first direct store:

- The first receives doubled A and the implicit 32-bit entry value shifted left by four.
- A further invocation follows.
- The third receives doubled A in both visible argument positions.
- A fourth invocation follows.

The first target depends on implicit entry state. Dependencies can affect memory and globals before direct programming begins.

The initial halfword transactions then occur in this order:

| Destination sequence | Payload sequence |
|---|---|
| 2 × A, then A | P, then the low 16 bits of S shifted left by five |
| 128 × A, then 64 × A | P, then the same narrowed S-derived value |
| Three more pairs at 128 × A and 64 × A | P, then the low 16 bits of A shifted left by seven |
| Four final pairs at 128 × A and 64 × A | Zero, then that same narrowed A-derived value |

All 18 writes remain distinct. No preceding direct halfword read at A is visible. Derived addresses may alias, including when A is zero.

### Three multiplier observations before clearing

The multiplier global is evaluated **three times before the first clearing store**. Denote these observations, in read order, **M₁**, **M₂**, and **M₃**:

- M₁ is retained for four later large-scale destinations.
- M₂ supplies the destination scaled by 32.
- M₃ supplies the first clearing destination, scaled by 64.

Six zero-valued halfword writes follow:

| Write order | Destination |
|---:|---|
| 1 | 64 × M₃ |
| 2 | 32 × M₂ |
| 3 | 1,048,576 × M₁ |
| 4 | 524,288 × M₁ |
| 5 | 1,048,576 × M₁ |
| 6 | 524,288 × M₁ |

There is no intervening dependency invocation between these three evaluations. Nevertheless, their equivalence requires a stability assumption that is not supplied. Read-sensitive storage or external modification could distinguish them.

Reset storage is then assigned zero. Additional dependency sequences pass zero arguments and preceding results, with further reset clears at visible boundaries. A clear establishes an assignment at that point, not preservation across later calls.

### Dependency-derived halfword programming

The next substantial section forwards dependency results and uses them to form destinations. Represented 64-bit results contribute both halves to later invocations; upper halves also independently supply shifted address material.

Visible halfword-access forms include:

- Twice a result-derived base.
- The base itself.
- The base plus its low 24 bits shifted logically right by 14.
- 256 times the base.
- A dependency-returned offset added to 256 times the base.

Several bases are formed by a 32-bit value shifted left by 16. Programming groups carry narrowed values forward from earlier groups and include zero, shifted-base values, and a masked-and-shifted bitfield value.

For a base formed solely by a 16-bit left shift, its low 16 bits are zero. Further left shifts and scaling by 256 may discard address information under 32-bit arithmetic. These properties do not eliminate transactions or establish distinct destinations.

Calls separate programming groups and sometimes separate address preparation from stores. Retained values remain snapshots; accessed memory and globals must not be presumed unchanged across those calls.

### Explicit zero-derived accesses and returned-address clearing

A later group establishes zero address-forming values and performs twelve zero-valued halfword writes whose destinations evaluate to address zero in the supplied representation. No null check guards them.

Execution beyond this group requires an environment that permits the accesses, or additional machine information explaining them. Treating them as harmless ordinary null-pointer operations is unsupported.

A subsequent dependency sequence yields an address cleared first at twice that address and then at the address itself.

Four further groups use secondary result-channel addresses. Each clears twice the supplied address, then the address itself. The first three repeat that pair; the fourth performs it once. Scratch storage is then assigned a locally derived value that evaluates to zero.

### Byte-selected updates and wider fields

A long section alternates dependency chains with byte updates. A recurring destination is formed by reading an unsigned byte from a computed address, zero-extending it, and adding 17. These particular destinations range from 17 through 272.

Selector reads occur at distinct observation points. Even when a selector-read address is retained, its contents may be reread after calls. A later clear can therefore reach a different destination from an earlier payload write.

Payloads include:

- Low bytes of 32-bit memory reads.
- Low bytes of scaled dependency results.
- Values extracted by logical right shifts.
- Zero.

Other operations write 32-bit fields at scaled addresses plus 20. Their values include captured selectors, scaled results, zero, and bitfield-derived quantities.

The recurring offsets do not prove an object layout. In particular, an unsigned byte selector is not a full-width pointer. The range bound above does not automatically apply to the separately represented reset-related selector global, whose original width is unresolved.

### Retained scratch snapshot before later programming

After paired byte writes and another dependency-result-based 32-bit field update, scratch storage is read as a 32-bit value. Denote this observation **T₁**.

T₁ is captured **before** the next dependency sequence. After that sequence yields a destination index, a 32-bit store at four times that index plus 20 receives T₁ shifted left by five.

This payload uses the retained observation. It is not a fresh scratch read at store time. Dependency modifications of scratch storage during the intervening calls do not replace T₁.

Further programming writes scaled results into offset-20 fields and performs selector-directed byte updates. Additional paired byte stores use offsets 17 and one of computed regions, in that order.

### Separate fixed-address reads

One computed region receives byte value eight at offset 17. A following invocation consumes a fresh **32-bit read at fixed address 68**. After intervening invocations, the same region receives byte value five at offset 17. The next invocation consumes a **second 32-bit read at address 68**.

These two observations are separate. Neither is established as reusable for the other invocation.

Much later, another dependency result supplies an index for a 32-bit destination at eight times that result plus 20. That store obtains its payload from a **third, fresh 32-bit read at address 68**.

The result also supplies an extraction consisting of its low 30 bits shifted logically right by 20. After further calls, a separate 32-bit read at that extraction plus 68 supplies another store. This computed-address read remains distinct even if its address happens to equal 68.

### Record-like memory accesses

Later operations form an address by scaling a value read from dependency-derived memory. Other computed regions expose 32-bit fields at byte offsets zero and four, and addresses at byte offset 12 are passed to dependencies.

One field-derived value supplies a selector-read address; another supplies a payload. Dependencies intervene before a later selector reread. The later write uses the retained payload or its extracted bits, but the newly observed selector.

A separate computed region receives a byte at offset 28. These accesses establish widths and offsets, not allocation sizes, record ownership, or complete structures.

### Later scratch clear, capture, and reset-selector rereads

The later global-dependent sequence has the following observation boundaries:

1. **Scratch clear.** Scratch storage is explicitly assigned zero.

2. **Calls before readback.** A dependency chain runs, followed by a zero-valued 32-bit store at a result-derived destination.

3. **Scratch readback.** Scratch storage is then read as a 32-bit unsigned value, denoted **T₂**. Calls have occurred since the clear, so T₂ is not established as zero.

4. **Calls after capture.** Another dependency sequence runs before the first reset-related selector-directed store.

5. **First reset-selector observation.** The reset-related selector global is read for a byte destination at its observed value plus 17. The payload is the low byte of retained T₂.

6. **Intervening dependencies.** Subsequent invocations use retained T₂, including shifted forms. They do not authorize replacing T₂ with current scratch contents.

7. **Second reset-selector observation.** The reset-related selector global is read again, denoted **Q₂**. A byte at Q₂ plus 17 receives the low byte of T₂ shifted logically right by 22. The destination may differ from the first store.

8. **Reuse of Q₂.** After further calls, a 32-bit read occurs at 64 × Q₂. This uses the second captured selector, not a third global read. Denote the resulting 32-bit datum **V**. A 32-bit store at 4 × V + 20 receives V.

9. **Independent scratch observation.** Scratch storage is read again. This new value, **T₃**, forms a destination component scaled by 33,554,432. After another dependency sequence, a 32-bit store at that captured scaled destination plus 20 receives retained V.

Thus T₁, T₂, and T₃ are separate observations. The two reset-selector observations are also separate, while Q₂ is intentionally reused across calls for address formation.

### Final global assignment and terminal cycle

A later unsigned 32-bit dependency result is shifted logically right by 18 and assigned to another global location. The directly assigned value is between zero and 16,383. Later dependencies may modify that storage.

Further calls and offset-20 stores precede the terminal cycle. Immediately before it, an unsigned selector byte is read from address one. The low byte of a dependency result shifted left by two is written at that selector plus 17.

Each cycle then contains:

- Five ordered indirect invocations.
- A fresh unsigned-byte selector read at address one.
- One byte write at the newly selected address plus 17.
- Five more ordered indirect invocations.

The first in-cycle payload is the low byte of the pre-cycle shifted result logically shifted right by 22. At the end of the first cycle, the carried payload source is explicitly set to zero. Every later in-cycle write therefore supplies zero.

Fresh dependency results still affect later invocation arguments. Fresh selectors still affect destinations. Zero payloads do not stop the cycle, and indirect targets are not established as one fixed service repeated indefinitely.

## Side effects

Direct effects include 8-, 16-, and 32-bit stores to input-derived, global-derived, result-derived, fixed-derived, and selector-derived addresses.

No disjointness is established. Reported overlapping global symbols further prevent assuming that differently described global locations are independent. A direct store could affect storage subsequently read through another access form.

The sequence is not atomic. Dependencies can observe intermediate state and may modify globals, addressed memory, or address validity. No locking, rollback, bounds checking, access validation, or interrupt exclusion is established.

No direct allocation or release is identifiable. This does not establish that dependencies neither allocate nor release memory. Ownership transfer, retention, and lifetime effects are unknown. Every direct access requires validity at its own point in execution, not merely at entry.

No explicit error branch, failure code, recovery path, or cleanup path appears. Result-derived addresses are not visibly checked against failure sentinels. Faults, invalid targets, nonreturning dependencies, or external interruption are not represented as handled outcomes.

## Dependencies

**F-000000000001** is an opaque documentation ID for the unresolved indirect-invocation set. It does not identify a single resolved function or assert that different sites share an implementation.

Visible invocation forms include:

- Entry-state-derived and staged-control-derived targets.
- Zero through four visible argument positions.
- Ignored results, 32-bit results, represented 64-bit results, and secondary result-channel values.

Exact target identities, signatures, calling conventions, preservation rules, ownership effects, and failure meanings are **documented_only**. Similar target expressions do not establish equivalent services.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

1. **Entry ordering.** If the first four dependencies return and accesses are permitted, P is written at 2 × A only after those calls, followed by the narrowed S-derived value at A.

2. **Narrowing.** Under 32-bit bit-pattern arithmetic, A = 0x00001234 makes the low 16 bits of A shifted left by seven equal 0x1A00.

3. **Changing multiplier observations.** If the three multiplier reads yield one, two, and three, the first destinations are 192 and 64; the four large-scale destinations use one. Using three for all six destinations would not preserve the observations.

4. **Aliasing.** If A is zero and address-zero writes are supported, the initial 18 writes remain ordered transactions at the same address. Keeping only the last value is insufficient.

5. **Unsigned selector.** A byte selector of 255 selects address 272 for an offset-17 store. Signed extension would be inconsistent with this access form.

6. **Retained early scratch.** If T₁ is three and dependencies subsequently change scratch storage to seven, the later shifted payload remains 96 under the stated arithmetic model.

7. **Clear is not preservation.** If dependencies change scratch storage after its later clear, T₂ captures the changed value. Changes after T₂ is captured do not alter payloads derived from T₂.

8. **Reset-selector reuse.** If the first reset-selector observation is seven and Q₂ is nine, the two byte destinations are 24 and 26. After further calls, the associated 32-bit read uses address 576, even if the global has since changed again.

9. **Separate scratch destination.** If T₃ is one, the retained later destination is 33,554,452. A scratch change during the following calls does not recompute it.

10. **Fresh fixed datum.** If the three reads at address 68 observe 11, 22, and 33, the two call sites consume 11 and 22 respectively; the later fixed-datum store receives 33.

11. **Terminal behavior.** If dependencies keep returning, execution does not return. Only the first in-cycle write can have a nonzero payload; subsequent cycles still reread selectors and invoke dependencies.

12. **Invalid address.** An inaccessible dependency-derived destination has no established handled failure response. Platform fault behavior requires an external contract.

## Uncertainties

The following remain **documented_only**:

- Completeness and accuracy of the recovered control flow, including reported unreachable-block removal.
- Exact indirect targets, signatures, and ABI interpretation of implicit state and secondary results.
- Whether represented 64-bit results are scalar values or paired result channels.
- Signed arithmetic, address conversion, wrapping, alignment, and endianness.
- Whether accesses address ordinary memory, device interfaces, or inaccessible storage.
- Exact global widths where not exposed by a typed access, especially the reset-related selector and reset assignments.
- Detailed global aliasing and dependency effects on memory, lifetime, ownership, and global state.
- A complete per-invocation target and argument trace through the long middle section; the access families above do not resolve unknown dependency semantics.
- External fault handling or interruption of nontermination.

No complete valid-input range follows from A alone. Implicit state, dependency results, changing globals, and access permissions determine later behavior.

## Evidence

This contract uses only the supplied static representation. Prior prose and reviewer claims are not independent evidence.

The representation directly supports the three ordered multiplier evaluations, separate global snapshots and rereads, three distinct fixed-address-68 observations, explicit access widths, repeated writes, result-half extraction, unsigned-byte selectors, absence of visible validation, and unconditional terminal cycle.

Initialization-oriented purpose is inferred, not established application semantics. No runtime tests, target execution, instrumentation, or independent dependency inspection have been performed.
