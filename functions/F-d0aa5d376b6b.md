<!-- Trusted provenance: F-d0aa5d376b6b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d0aa5d376b6b

## Purpose

F-d0aa5d376b6b performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, followed by an unconditional repeating interaction cycle. The supplied representation contains no normal return path.

An application-level purpose is not established. Repeated clearing and staged updates suggest initialization or control-state sequencing, but that is **inferred intent**, not a guarantee. No peripheral, object model, reset protocol, or successful initialization condition is established.

This contract distinguishes behavior visible in the supplied static representation from executable-level uncertainties. Unresolved behavior is **documented_only**; it is not replaced with assumptions about dependencies or the execution environment.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | No explicit use in the supplied body. |
| Third | Pointer subjected to 32-bit integer arithmetic | Supplies an initial writable address and numerical material for derived addresses and call arguments. |
| Fourth | 16 bits | Supplies five early halfword-store payloads. |

The third argument is not merely the base of a conventional array. Its numerical address is multiplied and shifted to form other addresses. Permission to write one halfword at the original pointer is insufficient for the complete operation.

No initial pointee read through that argument is represented. Its address, rather than its initial contents, drives the early calculations.

### Additional entry state and preconditions

The first call target depends on incoming control/address state outside the four explicit inputs. Its arguments also consume an additional incoming 32-bit value. Early stores consume an incoming signed 16-bit value outside the explicit interface.

Execution therefore requires more than four argument values:

- The implicit entry values and unresolved calling convention must be supplied.
- Every reached indirect target must be executable with the relevant call interface.
- Every reached memory access must have an appropriate mapping and access permission.
- Shared state and dependency-visible environmental state must be valid.

Displayed calls without arguments do not establish zero-argument interfaces. Secondary call-result state is consumed later without an ordinary explicit return-value description.

### Outputs, widths, and notation

There is no explicit result value. Observable outputs are memory effects, shared-state changes, and dependency interactions.

Conditional on reaching the final loop, successful memory accesses, and dependencies continuing to return, execution never returns to the caller. Faulting or non-returning dependencies can prevent later events.

This document uses:

- \(P\): the third input’s numerical address.
- \(V\): the fourth input’s 16-bit payload.
- \(S\): the implicit incoming 16-bit payload.
- \(H(x)\): the low 16 bits of \(x\).
- \(B(x)\): the low eight bits of \(x\).

Address calculations and width-sensitive deductions use a **conditional 32-bit machine-word interpretation**: products, additions, and left shifts retain their low 32 bits; narrow stores retain the corresponding low bits. This does not establish portable semantics for represented signed shifts or overflowing signed arithmetic.

Offsets are bytes. Byte, halfword, and word accesses have widths of 8, 16, and 32 bits respectively. Some call results are represented as 64-bit composites, split into low and high 32-bit portions. Byte order, alignment requirements, and fault handling are unresolved.

For shared-state descriptions, **multiplier global**, **scratch global**, **reset-state global**, **reset-selector global**, and **shift-result global** are descriptive roles, not semantic types or claims that the storage is disjoint.

## Behavior

### Ordering and failure boundaries

The represented flow is predominantly straight-line before its terminal loop. No explicit validation, bounds checking, error-status branch, rollback, or recovery path appears.

Repeated stores are distinct events even when destination and payload match. Neither repeated zero stores nor stores later overwritten may be discarded from the behavioral trace. Dependencies can observe or modify memory, and destinations may have write-sensitive behavior.

Retained snapshots and fresh reads are different dependencies. An unknown call may change a global without changing a value already retained by the represented routine. Aliasing may also cause an explicit computed store to modify shared storage.

### Initial calls and input-derived stores

Four indirect calls precede the first explicit store. The first receives \(2P\) and the implicit incoming 32-bit value shifted left by four. The third receives \(2P\) in both represented argument positions. The second and fourth have no displayed arguments.

After these calls return, 18 halfword stores occur in this order:

| Group | Ordered stores |
|---|---|
| Initial pair | \(V\) at \(2P\), then \(H(S \times 32)\) at \(P\). |
| First scaled pair | \(V\) at \(128P\), then \(H(S \times 32)\) at \(64P\). |
| Next three pairs | Each writes \(V\) at \(128P\), then \(H(128P)\) at \(64P\). |
| Final four pairs | Each writes zero at \(128P\), then \(H(128P)\) at \(64P\). |

Thus \(V\) supplies five stores: one at \(2P\), four at \(128P\). Address truncation can make these destinations alias; the event order still applies.

### Multiplier sampling, clearing, and composite results

The next clearing group uses the multiplier global in three represented sampling expressions before the first store:

- An initial sample is retained for four later scaled stores.
- A separate sample supplies the address scaled by 32.
- Another sample supplies the address scaled by 64.

The six halfword stores are ordered: zero at the last sample scaled by 64, zero at the separate sample scaled by 32, then two repetitions of zero at the initially retained sample scaled by 1,048,576 and by 524,288. No dependency call separates these sampling expressions; their equality is not guaranteed under asynchronous modification.

The reset-state global is then repeatedly assigned zero around staged indirect calls. The displayed arguments include all-zero groups, prior results, and results shifted left by eight. Its label does not establish reset semantics.

Later call chains consume 64-bit composite results. Both 32-bit portions are forwarded to subsequent calls. High portions also supply shifted address material. Reducing these results to a single 32-bit result would omit observable argument and address dependencies.

### Derived-address halfword updates

The middle region obtains address material through dependencies and performs repeated halfword updates. Recurring relationships include:

- A destination at twice a retained derived basis.
- A destination at that basis plus its low 24 bits logically shifted right by 14.
- A destination at the basis itself or at 256 times the basis.
- A destination displaced from the 256-scaled basis by another dependency result.

Payloads include zero, retained halfwords, truncated shifted addresses, and a masked-and-shifted field. Some groups revisit the same destination within the group.

Several bases are formed by shifting a 32-bit result left by 16. Under the stated interpretation, their low halfwords are zero. Narrowing these bases or further left-shifted versions to halfwords therefore yields zero, without making the associated stores dispensable.

One field-derived halfword retains a masked value’s bit 20 as payload bit 15; higher shifted bits are discarded by narrowing. This is not a full-width field copy.

A later basis is formed from the low 24 bits of a preceding address, shifted right by eight. Halfwords are written at this smaller basis and twice it. Additional writes revisit a larger basis and its doubled address, followed by repeated scaled clears. These accesses do not establish a contiguous buffer, record layout, or ownership boundary.

### Twelve literal-zero-derived stores

A subsequent region retains a zero-valued integer and constructs a zero-valued pointer. Intervening dependencies occur before the stores, but the represented destination calculations use retained local zeros rather than fresh global reads.

There are **twelve separate 16-bit zero stores**, all at address zero under the conditional word interpretation:

| Subgroup | Ordered destination calculations | Count |
|---|---|---:|
| Zero-pointer subgroup | Twice the zero pointer, the zero pointer, twice the zero pointer, the zero pointer | 4 |
| Zero-integer subgroup | Zero integer scaled successively by 256; 128; 134,217,728; 67,108,864; 256; 128; 256; 128 | 8 |

All twelve events remain part of the trace. They are not null checks, skipped operations, or one combined clearing action.

Whether execution can perform them depends on the address-space mapping. No graceful error result is represented if address zero is inaccessible.

### Secondary results and byte-directed accesses

Subsequent dependencies provide addresses through both displayed results and secondary result state. Returned address pairs receive repeated halfword clears.

A long later region alternates indirect calls with byte-directed operations and computed word stores. A recurring byte-directed operation reads an unsigned selector byte and writes at the selector’s numerical value plus 17. For this family only, destinations lie between addresses 17 and 272 inclusive.

Selectors may be read from scaled dependency results, retained values, or nested selector-derived addresses. A selector reloaded after calls can differ from an earlier selector. An apparent clearing write is therefore not guaranteed to undo an earlier write.

Data-directed byte payloads include the low byte of a word read and bits 22 through 29 of a retained word. Other stores use a computed full-width basis directly, including offsets one, 17, and 28; the 17–272 destination bound does not apply to those.

Word stores frequently use offset 20, but their bases have different scales, including four, eight, 16, and larger factors. The repeated offset does not establish one common structure.

Later groups also read words at offsets zero and four from a computed basis and pass the address at offset 12 to dependencies. Retaining the first word does not imply that the second word or a later selector is sampled at the same time.

### Scratch-global sampling and use

The scratch global has several distinct observable sampling and mutation points.

**Earlier clearing and shifted word payload.** Before the long byte-directed region, the routine assigns this global an expression that reduces to zero. Much later, after a computed word store carrying a masked-and-shifted payload, it freshly reads the scratch global and retains that sample. Following intervening calls, a word store at a dependency-derived four-scaled basis plus 20 receives the retained sample shifted left by five. This payload is not necessarily zero: dependencies separate the earlier clearing from the read.

**Later clearing and retained byte payload.** After further byte operations, the routine explicitly assigns zero to the scratch global again. Calls follow. A dependency-derived word destination at a four-scaled basis plus 20 is explicitly cleared, and **only then** is the scratch global freshly read and retained.

Further calls precede use of this retained sample. Its low byte is written at a freshly sampled reset-selector value plus 17. Calls receive transformations of the retained scratch sample, including a left shift by two and a logical right shift by six. Later, its bits 22 through 29 supply another byte payload.

**Independent address-producing read.** After that later byte update, more calls occur, followed by a word read at 64 times the retained reset-selector sample. The loaded word is stored at four times its own value plus 20. The routine then independently rereads the scratch global and retains its value scaled by **33,554,432**.

Following another call group, a word store at that retained scaled address plus 20 receives the previously loaded word. This address-producing scratch sample is neither the earlier shifted-payload sample nor the retained byte-payload sample.

### Reset-selector sampling and retained addressing

Three later reset-selector sampling points have distinct roles:

| Sampling point | Immediate and retained uses |
|---|---|
| During the long byte-directed region | A fresh sample selects a zero-byte destination at sample plus 17. The retained value subsequently contributes to call arguments and to a selector-byte read at twice the sample plus one. |
| After the later scratch clearing and reread | A fresh sample selects the destination for the low byte of the retained scratch snapshot. It is not specified to equal the earlier selector sample. |
| After further calls | Another fresh sample selects the destination for bits 22–29 of that same retained scratch snapshot. This selector is then retained across more calls and supplies the address scaled by 64 for the subsequent word read. |

The final word-read address uses the **retained third selector sample**, not an additional reset-selector read at that word access.

The reset-selector storage width and conversion details are not fully established. Unlike an explicitly unsigned-byte selector load, a direct read of this global must not automatically be constrained to 0–255.

### Fixed-address word sampling

The represented 32-bit quantity at address **0x44** is sampled separately on multiple occasions:

- A computed-basis byte at offset 17 is written with 8. The following dependency call receives a fresh word read from 0x44 as an argument.
- Calls intervene; the same computed-basis byte is written with 5. Another dependency call receives another fresh word read from 0x44.
- Much later, after the scratch-derived address use and additional byte interactions, another fresh word read from 0x44 supplies a word-store payload at eight times a dependency result plus 20.

These are separate sampling points, not reuse of one retained fixed-address value.

After the third sampling point, a retained field is formed from bits 20–29 of that dependency result, giving a value from zero through 1,023. Following calls, a word is freshly read at this field plus 0x44 and stored at another dependency-derived four-scaled basis plus 20. That computed read equals a read at 0x44 only when the retained field is zero; even then, it is a later read.

### Late state and terminal cycle

A dependency result is logically shifted right by 18 and assigned to the shift-result global. The retained value is therefore between zero and 16,383. Shifting that retained value right by 19 yields zero; this says nothing about a future fresh global read.

The final setup retains a zero basis, obtains a dependency result shifted left by two, reads an unsigned selector byte at address one, and writes the shifted result’s low byte at selector plus 17.

The unconditional loop contains two ordered groups of five represented indirect calls, with one selector-directed byte write between them. The first group receives the current shifted result and a retained selector shifted left by 18, among its represented arguments. After this group, address one is freshly read for the next selector.

On the first loop-body write, the payload is bits 22–29 of the shifted result retained before loop entry. At the end of that iteration, a separate retained payload value becomes zero. Later corresponding loop-body writes therefore carry zero, while each destination still uses a fresh selector read.

The second call group supplies the next shifted result. No exit condition, completion indication, or final cleanup appears.

## Side effects

Explicit effects include halfword clears and updates, byte-selector reads, byte stores, computed word reads and writes, shared-global assignments, and indefinitely repeated dependency interactions.

Earlier effects need not be undone when a later access faults or a dependency fails to return. No transactional or atomic guarantee is established.

No explicit allocation or release operation is identified. Dependencies may nevertheless allocate, retain, transfer, or release resources. Neither ownership of addressed storage nor permission for dependencies to retain addresses is established.

Thread safety, reentrancy, interrupt safety, idempotence, and isolation from asynchronous modification are **documented_only**. Possible overlap among global symbols and computed destinations prevents assuming independent state fields.

## Dependencies

The supplied identity mapping establishes only F-d0aa5d376b6b. It supplies no opaque function IDs for the indirect callees; their identities are **documented_only**. No private dependency names or invented identities are used.

The unresolved dependencies provide control transfers, ordinary and composite results, and secondary result state consumed as address material or integers. Their argument sets include zeros, retained snapshots, shifted values, masked fields, and memory-read results.

No dependency is assumed to preserve globals, preserve addressed memory, validate addresses, own or release resources, or return normally. Displayed interfaces do not establish complete executable calling conventions.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Early payload ordering.** With writable distinct destinations and \(V=\text{0xBEEF}\), the initial trace includes five halfword stores of that payload, followed by four zero stores at \(128P\). Checking only final memory would miss required events.

2. **Halfword narrowing.** For implicit payload \(S=\text{0x0801}\), the low 16 bits of \(S \times 32\) are 0x0020. The two corresponding early stores carry 0x0020.

3. **Zero-address multiplicity.** If execution reaches the literal-zero group and address zero is writable, twelve halfword-zero events occur: four pointer-derived and eight integer-scaled. A single equivalent final value is insufficient.

4. **Scratch snapshots remain distinct.** Suppose the earlier shifted-payload scratch sample is 3, the post-clearing byte-payload sample is 0x02C000AB, and the later address-producing sample is 2. The respective effects include word payload 96, byte payloads 0xAB and 0x0B, and a retained address basis of 67,108,864. No equality among these samples is required.

5. **Fresh versus retained reset selector.** Suppose the two later reset-selector reads yield 7 and 9. The scratch-derived byte destinations are 24 and 26. If the global subsequently changes to 11 during calls, the later word-read address remains \(9 \times 64=576\), because it uses the retained second sample in this example.

6. **Independent fixed-address reads.** If the separate reads at 0x44 yield 10, 20, and 30, the two call arguments receive 10 and 20; the later fixed-address word-store payload is 30. A subsequent computed read at field plus 0x44 supplies its own freshly read value.

7. **Selector reload.** If one selector read yields 3 and a later reload yields 9, their byte destinations are 20 and 26. Clearing destination 20 without the required reload would change behavior.

8. **Terminal interaction.** If execution reaches the loop and all accesses and calls continue successfully, execution does not return. The first loop-body payload is retained-data-derived; later corresponding payloads are zero. Destinations remain freshly selector-dependent.

## Uncertainties

The following remain **documented_only**:

- Complete entry state, calling convention, indirect-target identities, and signature accuracy.
- Executable-level fidelity of the represented control flow and arithmetic.
- Exact global widths, conversion rules, and storage overlap.
- Address mappings, alignment, byte order, and access-fault behavior.
- Ordinary-memory versus write-sensitive-storage interpretation.
- Dependency effects, ownership transfers, and non-returning behavior.
- Concurrency, asynchronous modification, application purpose, and success criteria.

Reports of omitted unreachable regions do not establish their runtime behavior or justify reconstructing missing operations.

## Evidence

**Established static evidence:** explicit input widths and uses; implicit entry dependencies; ordered early stores; twelve literal-zero-derived halfword stores; composite and secondary results; separate scratch, reset-selector, and fixed-address sampling points; retained-snapshot uses; computed access widths and offsets; global assignments; and an unconditional terminal loop.

**Inferred intent:** initialization-like clearing and staged control-state sequencing. These interpretations impose no additional requirements.

**Unknown:** dependency semantics, resource ownership, memory permissions, executable-level fidelity, and system-level meaning.

No runtime tests have been performed. Acceptance examples describe conditional consequences of the supplied representation, not observed execution.
