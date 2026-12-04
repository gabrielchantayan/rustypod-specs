<!-- Trusted provenance: F-8aaea561ad70; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8aaea561ad70

## Purpose

F-8aaea561ad70 performs an ordered, side-effect-driven sequence of indirect calls, computed-address memory accesses, repeated narrow stores, and shared-state updates. Its displayed control flow ends in an unconditional loop, not a normal return.

**Established static evidence:** if execution reaches that loop and subsequent calls and accesses keep completing, execution continues indefinitely. No success report, error return, or completion notification is represented.

**Inferred intent:** repeated clears, paired halfword writes, and byte changes around calls resemble initialization or device programming. This resemblance does not establish a device, protocol, reset operation, or successful initialization.

This contract describes the supplied static representation. Unresolved dependencies, incomplete machine-interface information, and questionable address expressions prevent treating it as a conventional buffer-processing API.

## Interface

### Explicit inputs

| Position | Represented width or shape | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body use is displayed. |
| Second | 32-bit opaque value | No explicit body use is displayed. |
| Third | Address of 16-bit units, numerically manipulated through 32-bit expressions | Supplies early call arguments, computed halfword destinations, and narrowed stored values. |
| Fourth | 16-bit opaque value | Supplies repeated early halfword stores. |

No length, capacity, ownership flag, error-output argument, or completion callback is shown. Lack of explicit uses for the first two inputs does not establish their irrelevance under the actual calling convention.

### Implicit inputs and shared storage

Execution additionally consumes incoming return-link state, an incoming byte-sized value, an incoming machine-word value, additional result channels after calls, and memory reached through computed addresses.

This document distinguishes four shared locations by behavioral role:

- **Early address word:** a 32-bit word sampled three times immediately before six halfword clears.
- **Repeatedly cleared state:** storage assigned zero at several phase boundaries; assignment width is unresolved.
- **Shared selector:** shared storage whose numeric value supplies several late byte-store destinations and, through a retained sample, a scaled word-read address. Its storage width is unresolved; it must not automatically be treated as a byte.
- **Shared working word:** word-sized storage assigned zero-derived values, sampled at distinct later sites, explicitly cleared again, and subsequently resampled.

A further shared location receives a logically right-shifted unsigned result near the end.

These descriptions distinguish observations, not guaranteed disjoint objects. Reported overlapping symbols leave aliasing unresolved.

### Outputs, ownership, and preconditions

There is no represented return value or normal completion path. Outputs are calls, memory observations, stores, shared-state changes, and continued execution.

No ownership transfer, allocation, or release is established. Addresses passed to dependencies do not imply borrowed or owned lifetimes. Conversely, unresolved dependencies cannot be assumed to preserve memory or refrain from releasing it.

For an execution prefix to complete, reached call targets must be executable, accesses must support their widths and alignment, implicit machine inputs must be usable, and dependencies must return where continuation is required. A valid third argument alone is insufficient because most destinations are not ordinary offsets within its object.

No input validation is visible.

## Behavior

### Ordering and arithmetic

Before the terminal loop, the displayed control flow is an ordered sequence without explicit argument-dependent branches, bounds checks, or error-recovery branches.

Calls are observable boundaries even when their results are unused. They may alter shared storage or memory used later. Potentially aliasing stores may do the same. A previously assigned zero therefore cannot replace a later displayed read without an additional preservation guarantee.

Repeated stores remain separate operations. Where a single store requires independent memory reads for its value and destination, both precede the store, but their relative evaluation order is not always established.

The representation distinguishes:

- 8-bit stores, retaining the low eight bits.
- 16-bit stores, retaining the low sixteen bits.
- 32-bit word reads and stores.
- Apparent 64-bit dependency results, sometimes consumed as separate low and high 32-bit portions.

Explicit unsigned right shifts are logical. Multiplications and left shifts have no visible overflow checks. References below to a **32-bit interpretation** mean retaining the low 32 bits of arithmetic results; this is a conditional interpretation, not independent instruction-level confirmation of signed overflow or pointer-conversion semantics.

Numeric address scaling is not ordinary element indexing. Twice an address is not that address plus two bytes.

### Initial calls and argument-dependent stores

An extended indirect-call phase precedes the principal halfword stores. Its first target depends on incoming return-link state; later targets use code-relative calculations.

The phase includes repeated forwarding of results shifted left by two, one byte store at a result shifted left by 23, and two byte stores at results shifted left by three. All three stores use the incoming implicit byte. One call receives two zeros; two later calls each receive equal arguments formed by shifting a preceding result left by fourteen.

Further calls receive the third argument shifted left by one and the incoming machine-word input shifted left by four.

The subsequent uninterrupted halfword sequence uses the third argument’s numeric address:

| Ordered group | Observable halfword stores |
|---|---|
| Opening pair | Fourth argument at twice the address; then low sixteen bits of the address shifted left by fifteen at the original address. |
| First scaled pair | Fourth argument at 128 times the address; then the same fifteen-bit-shifted narrow value at 64 times the address. |
| Next three pairs | Fourth argument at 128 times the address; then low sixteen bits of the address shifted left by seven at 64 times the address. |
| Final four pairs | Zero at 128 times the address; then the seven-bit-shifted narrow value at 64 times the address. |

No calls intervene within this sequence. Coincident destinations do not remove the ordering requirement.

### Three early shared-word observations

The next six halfword clears do **not** share a single global sample.

Before the first clear, the early address word is read in this order:

1. A first sample is retained for the final four clears.
2. A second sample constructs a retained pointer at 32 times that sample.
3. A third sample constructs the first clear destination at 64 times that sample.

The clears then occur in this order:

| Clear | Destination |
|---|---|
| First | 64 times the third sample |
| Second | 32 times the second sample |
| Third | 1,048,576 times the retained first sample |
| Fourth | 524,288 times the retained first sample |
| Fifth | 1,048,576 times the retained first sample again |
| Sixth | 524,288 times the retained first sample again |

There are no intervening calls in this group. Nevertheless, replacing three displayed reads with one requires additional assumptions about storage stability and read behavior. The first clear may also alias the second destination; the latter address has already been retained.

### Result-driven halfword phases

The repeatedly cleared state receives zero at several boundaries between call groups. Its name does not establish reset semantics.

Later calls produce word-sized values, additional machine-result channels, and apparent double-width results. These feed further calls and halfword destinations, including:

- Twice a result-derived numeric address.
- The result-derived address itself.
- That address plus its low 24 bits shifted right by fourteen.
- 256 times an address.
- A dependency-provided displacement added to such a scaled address.

Several bases are constructed by shifting a 32-bit value left by sixteen. Under the 32-bit interpretation, their low sixteen bits are zero. Narrowing these bases, or further left shifts of them, often produces zero rather than a preserved address-like payload.

Ordered patterns include repeated stores at twice a base, companion stores at the base or adjusted base, and stores at displaced scaled destinations before stores at the undisplaced scaled destination.

A later zero-derived phase contains twelve explicit halfword stores whose destinations all reduce to address zero under the displayed values and 32-bit interpretation. No null-address check skips them. Whether these accesses are mapped operations, faults, or representation artifacts is unresolved.

Further groups clear destinations obtained from ordinary dependency results and additional result channels. No validity or lifetime guarantee accompanies those addresses.

### Byte selectors and word-oriented fields

A substantial phase reads unsigned byte selectors and writes to destinations obtained by adding seventeen to the selector’s numeric value. Such destinations range from 17 through 272 inclusive. These are not full-width pointers loaded from pointer tables.

Selector source addresses vary. They include scaled result-derived bases plus one, twice or four times retained selector-derived values plus one, and larger scaled forms. Later reads are fresh observations; caching an earlier byte across calls or stores is not justified.

Some byte writes take the low byte of a separately read 32-bit word. Others write zero or a byte extracted by shifting a retained word. Intervening dependencies consume results, retained selectors, and transformed address-like values.

Word fields at byte offset twenty are accessed through differently scaled bases, including factors of four, eight, and sixteen. Other visible scales are much larger. The common offset does not establish a universal record layout.

Additional local footprints include:

- Paired byte stores at offsets seventeen and one from the same retained base, in that order.
- A byte store at offset twenty-eight.
- Reads of a first word and a second word four bytes later, with an address twelve bytes beyond the base passed to a dependency.
- A byte value of eight written at offset seventeen, followed after calls by five at the same destination.

These establish access footprints, not allocation sizes or ownership.

### Distinct shared working-word samples

The shared working word is initially assigned an expression that evaluates to zero from a retained zero value.

Its first later sample occurs **after a computed word store** to a destination formed from the upper portion of a dependency result, scaled by four and offset by twenty. That sample is retained across intervening calls. A subsequent word store writes the retained sample shifted left by five to another dependency-derived destination. It is not a fresh shared-word read at that later store.

Much later, the shared working word is explicitly assigned zero again. Calls intervene, and a dependency-derived destination receives a zero word at its four-times-result base plus twenty. **Only after that computed store** is the shared working word sampled again.

This second retained sample supplies later byte values and call arguments, including its low byte, logical right shifts by six and twenty-two, and a left shift by two. Neither the earlier zero assignment nor the computed zero store proves that this sample is zero: calls and the store may affect shared storage.

A third sample occurs still later, after a word loaded through the retained shared-selector sample has been stored at four times its own numeric value plus twenty. This third shared-word sample is multiplied by 33,554,432 to construct a retained base. Calls intervene before a word store at that retained base plus twenty.

The second and third samples are not interchangeable. Their intervening word access, computed store, and calls remain relevant even if ordinary nonaliasing memory would happen to preserve the same value.

### Distinct shared-selector samples

Three direct observations of the shared selector have different consumers:

- **Earlier clear sample:** its numeric value selects a byte destination at that value plus seventeen, where zero is written. It is retained for subsequent calls and participates in forming a later byte-read address at twice that value plus one. That byte read is not another direct sample of the shared selector.
- **Later destination sample:** after the later explicit shared-working-word clear, computed zero-word store, and second shared-working-word sample, the shared selector is read again. Its value selects a destination at plus seventeen for the low byte of that retained working-word sample.
- **Later retained address sample:** after additional calls, the shared selector is sampled once more. Its value selects a plus-seventeen destination for the low byte of the retained working-word sample shifted right by twenty-two. After further calls, this **same retained selector sample**, multiplied by sixty-four, supplies a 32-bit word-read address.

The word loaded through the last sample is retained. It is first stored at four times its own numeric value plus twenty. After the third shared-working-word sample constructs the retained large-scale base described above, the loaded word is stored again at that base plus twenty.

No fresh selector read is displayed for the scaled word access. Conversely, the three direct selector samples cannot be collapsed across the intervening calls and stores.

### Fixed and computed low-address word reads

The fixed 32-bit location at numeric address 68 is read on three separate occasions:

1. After the byte store of eight at offset seventeen, its current word value is supplied to a call together with a shifted first-word value.
2. After intervening calls and the byte store of five at that offset, address 68 is read again for another call.
3. Much later, following additional calls and memory writes, address 68 is read as the value of a word store at eight times a newly returned unsigned value plus twenty.

These are separate inputs. No constancy across the reads is established.

The later store has a **different source**. From the unsigned result used for the third fixed-address read’s destination, an extracted numeric value is retained: its low thirty bits shifted right by twenty. This extraction ranges from zero through 1,023.

After intervening calls, another computed word-store destination receives a 32-bit word read from **68 plus that extracted value**. Its possible source addresses therefore range from 68 through 1,091, subject to the execution environment’s access rules. It accesses address 68 only when the extraction is zero. It is not necessarily aligned and is not necessarily the fixed word previously observed.

### Final state changes and terminal loop

A later unsigned 32-bit dependency result is shifted right by eighteen and assigned to shared storage. The assigned numeric value lies between zero and 16,383. Subsequent calls may modify that storage; this is not a final-state guarantee.

Additional selector reads, word stores, and calls follow. Several word stores propagate retained scaled values into offset-twenty destinations.

Immediately before the terminal loop, a zero-derived index makes the selector source address equal to one. The unsigned byte read there selects a destination at plus seventeen, which receives the low byte of a dependency result shifted left by two.

Each loop iteration contains five dependency calls before a fresh selector read and byte store, then five more calls before updating the shifted call-input value for the next iteration. The byte store uses the low byte of a retained unsigned word shifted right by twenty-two.

That retained word initially equals the pre-loop shifted result. At the end of the first iteration it is explicitly set to zero and remains zero in subsequent displayed iterations. Thus the first loop store may carry a nonzero byte; later stores of this kind carry zero. Their destinations can change because the selector at address one is reread.

No exit condition, cleanup, cancellation check, or sleeping guarantee is shown.

## Side effects

Observable effects include indirect calls, 8-bit and 16-bit stores, 32-bit reads and stores, distinct shared-state samples, repeated shared-state assignments, low-address accesses, and indefinite execution.

The access footprint is not limited to memory reachable conventionally from the third argument. Numeric scaling, dependency results, shared values, and selector bytes can determine unrelated destinations.

There is no represented rollback. A fault or nonreturning dependency may leave completed effects observable. Thread safety, reentrancy, atomicity, interrupt safety, and memory-ordering guarantees are **documented_only**.

## Dependencies

The supplied dependency map establishes only **F-8aaea561ad70**. It supplies no opaque function IDs for the indirect callees; their identities remain **documented_only** rather than being fabricated.

Unresolved dependency contracts include target resolution, calling convention, argument and result widths, additional result channels, shared-memory effects, ownership, lifetime, failure, and nonreturn behavior.

An empty displayed argument list does not prove absence of machine-level inputs. An unused result does not prove absence of effects.

## Acceptance examples

These are conditional acceptance cases, not executed tests.

1. **Early three-read distinction.** If the early address word yields 1, 2, and 3 on its successive observations, the six clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288 under the 32-bit interpretation. Deriving all six from one sample is not accepted.

2. **Halfword narrowing.** For an even third-argument address, shifting left by fifteen gives a zero low halfword; for an odd address, that halfword is 32,768. Keeping a full shifted address as the stored value is not accepted.

3. **Repeated operations.** All four final zero stores at 128 times the third-argument address remain distinct, each followed by its companion store.

4. **Unsigned byte selector.** A byte selector of 255 selects destination 272 after adding seventeen, not destination sixteen. This rule does not establish the unresolved shared selector’s width.

5. **Retained selector relationship.** If the last direct shared-selector sample is three and the shared storage later changes to seven, the subsequent scaled word read still uses address 192, provided the retained machine value remains as represented. Resampling to obtain address 448 is not accepted.

6. **Working-word resampling.** If a call or computed store changes the shared working word after its explicit clear, its later displayed sample observes the changed storage. Substituting zero is not accepted.

7. **Independent fixed reads.** If address 68 yields different words at the two call sites and the later store-value site, each consumer receives its own observation.

8. **Computed source distinction.** If the retained extraction is five, the later computed word-store value comes from address 73, not necessarily address 68. An inaccessible or unsupported word read there has no promised graceful fallback.

9. **Terminal execution.** If all loop operations complete, normal return is not accepted. After the first iteration, retained-word-derived loop byte stores carry zero while selector-dependent destinations may vary.

## Uncertainties

The following remain **documented_only**:

- Complete machine interface and external calling convention.
- Reliability of recovered boundaries, indirect targets, and omitted unreachable regions.
- Exact widths and alias relationships of ambiguously represented shared storage.
- Endianness, alignment requirements, address mapping, and machine arithmetic semantics.
- Whether low-address accesses are intentional or representation artifacts.
- Dependency memory preservation, ownership, failure, and nonreturn behavior.
- Semantic meanings of selectors, offset-twenty fields, and repeated clears.
- Whether the terminal loop is intended operation or inaccurate recovery.

Read consolidation requires additional memory-model evidence. Neither absence of intervening calls nor equality in one hypothetical execution proves that separate displayed observations are interchangeable.

## Evidence

This contract derives solely from static inspection of the supplied representation of F-8aaea561ad70.

Established evidence includes explicit input widths, access widths, ordered stores, three early shared-word reads, distinct late shared-selector and working-word samples, retained-value relationships, separate fixed-address reads, the computed source at 68 plus an extraction, result splitting, and the unconditional terminal loop.

Initialization and device-programming interpretations are inferred intent only. Metadata concerning removed regions and overlapping storage limits confidence; it does not establish omitted behavior or shared-object identities.

No runtime tests, dependency execution, memory traces, implementation inspection beyond the supplied representation, or independent instruction-level validation have been performed.
