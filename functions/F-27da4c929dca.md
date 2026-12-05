<!-- Trusted provenance: F-27da4c929dca; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-27da4c929dca

## Purpose

F-27da4c929dca performs an ordered sequence of indirect dependency interactions and mixed-width memory accesses, followed by unconditional repetition. The supplied representation does not establish a higher-level service, a successful completion condition, or a normal return.

**Established static evidence:** the body contains 8-bit, 16-bit, and 32-bit accesses; numerically scaled addresses; dependency-produced address components; repeated global clears; distinct global samples with different subsequent uses; and a terminal region without an exit condition.

**Inferred intent:** some repeated clearing and scaled-address writes resemble initialization or state programming. Neither hardware-register meanings nor object-lifecycle semantics follow from that resemblance.

This contract describes the supplied static representation. Accuracy of the recovered interface, executable arithmetic, and call boundaries remains unresolved.

## Interface

### Explicit inputs

| Position | Represented width and interpretation | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the body. |
| Second | Opaque 32-bit value | No explicit use in the body. |
| Third | Pointer to signed 16-bit storage, also treated as a 32-bit numerical address | Direct halfword destination and operand for numerical address transformations. |
| Fourth | Opaque 16-bit bit pattern | Repeated opening halfword-store value. |

The third input’s pointed-to contents are not explicitly read before the opening overwrite. Its validity as an ordinary pointer does not establish validity of its scaled numerical addresses.

Unused explicit inputs are not proof that dependencies cannot observe incoming machine state.

### Environmental inputs and shared storage

Additional incoming machine state supplies:

- A link-related value used to construct the first indirect target.
- A word-sized value shifted left by four for an opening argument.
- A signed 16-bit value shifted left by five for opening halfword stores.

The following descriptive labels distinguish shared storage without assigning semantic meanings:

| Label | Role established by the representation |
|---|---|
| **Address-seed global** | Read three times in the opening address-seed phase. |
| **Clear global** | Repeatedly assigned zero in earlier phases. |
| **Sampled global** | Initially cleared, later sampled for data, cleared again, then sampled separately for data and addressing. |
| **Pointer-like global** | Sampled at multiple later points and used numerically. |
| **Extraction global** | Assigned an unsigned dependency result shifted right by eighteen. |

These labels do not establish disjoint storage. The supplied annotations warn about overlapping global symbols. Exact global access widths and overlap relationships are **documented_only** where not independently established.

### Outputs, completion, and preconditions

There is no represented return value or normal return path. Outputs are memory effects and dependency interactions.

Every reached indirect target must be callable under the actual calling convention. Every reached access must be permitted at its effective address and width. There is no visible null, bounds, alignment, or address-range validation.

A dependency may fault or fail to return, preventing subsequent effects. No explicit error result, recovery, or rollback is represented.

## Behavior

### Widths and numerical interpretation

In this contract, **P** denotes the third input’s numerical address, **D** the fourth input’s 16-bit pattern, and **H** the signed 16-bit environmental input.

A byte store publishes the lowest eight bits; a halfword store publishes the lowest sixteen bits. Word calculations and address operands are represented at 32 bits. Some dependency results are represented as 64-bit containers whose lower and upper 32-bit halves are consumed separately; this does not establish a true 64-bit return convention.

Address scaling means numerical multiplication, not an array offset. Twice P is not P plus two.

Unsigned right shifts have the indicated bit-extraction meaning. Signed overflow, signed left shifts, and address overflow remain **documented_only** as executable semantics. Examples that use 32-bit modular arithmetic explicitly assume it; they do not make all represented signed expressions portable or defined.

The ordering below concerns represented effects. It does not establish hardware barriers, atomicity, or ordering guarantees for concurrent observers.

### Opening calls and halfword writes

Four indirect calls precede the first explicit write. Opening arguments include twice P and the environmental word shifted left by four. Calls with no explicit argument expressions are not specified as receiving zero-filled arguments.

If these calls return, the opening halfword writes occur in these ordered groups:

| Group | Ordered halfword publications |
|---|---|
| Initial pair | D at twice P; then the low sixteen bits of H shifted left by five at P. |
| First scaled pair | D at 128 times P; then the same H-derived halfword at 64 times P. |
| Three further pairs | D at 128 times P; then the low sixteen bits of P shifted left by seven at 64 times P. |
| Four clearing pairs | Zero at 128 times P; then that same P-derived halfword at 64 times P. |

Repeated stores remain distinct effects, including when they publish equal values. Aliasing or externally observable storage can make their order significant.

### Three opening address-seed observations

The address-seed global is not sampled just once. Before the six following halfword stores, the representation makes three separate observations, in this order:

1. An initial sample is retained for all four later large-scale destinations.
2. A second sample determines a retained destination scaled by 32.
3. A third sample determines the destination of the first store, scaled by 64.

The resulting zero-halfword publications are ordered as follows:

| Publication | Destination derived from |
|---|---|
| First | Third sample multiplied by 64. |
| Second | Second sample multiplied by 32. |
| Third | Initial sample multiplied by 1,048,576. |
| Fourth | Initial sample multiplied by 524,288. |
| Fifth | Initial sample multiplied by 1,048,576. |
| Sixth | Initial sample multiplied by 524,288. |

No dependency call or explicit memory write separates these three reads. Nevertheless, they are distinct represented observations. Treating them as equal requires an additional stability assumption about the storage and its environment.

The latter four destinations use the retained initial sample, not a fresh read after either earlier store. The clear global is subsequently assigned zero.

### Dependency-driven halfword phases

Further dependency chains receive combinations of zeros, previous return words, and shifted return words. The clear global is cleared again at several boundaries. Results are used without an explicit success or error check.

Several stages derive an address seed from a dependency result’s upper 32-bit word shifted left by sixteen. Their visible halfword effects include:

- A zero or retained halfword at twice the seed.
- A zero or earlier retained halfword at the seed plus its low 24 bits shifted right by fourteen.
- Additional writes at twice the seed and at the seed itself.
- Writes at 256 times the seed, sometimes preceded by a write at that scaled address plus a dependency-produced displacement.

These stages differ in value provenance and ordering. An early stage writes the low halfword of the seed shifted left by two at twice the seed, then the low halfword of the seed shifted left by eight at the seed. Later stages carry a halfword from an earlier stage into the offset destination. One displacement-based publication uses an extraction of bits 20 through 29 shifted left by fifteen before halfword truncation; later displacement-based publications use zero. A subsequent stage derives a retained halfword using a left shift by ten rather than eight.

Under a 32-bit modular interpretation, a seed formed by shifting left by sixteen has zero low sixteen bits. Several resulting halfword values therefore truncate to zero. Their stores still remain observable events.

The phase ends with accesses derived from a seed’s low 24 bits shifted right by eight, repeated writes at twice the seed and at the seed, and four alternating zero halfwords at destinations formed from its high sixteen bits scaled by 8,388,608 and 4,194,304. Another clear follows.

### Zero-derived setup and additional register outputs

A subsequent call sequence uses explicitly zeroed working values. Its represented shifts and unsigned extractions remain zero. The following twelve halfword stores consequently have numerical address zero and value zero under that interpretation. No special handling for address zero is shown.

After another clear, a dependency sequence provides a pointer-like result. Zero halfwords are written first at twice its numerical value, then at the value itself.

Four later call groups expose additional register outputs used as halfword addresses. For each of the first three groups, two consecutive pairs publish zero at twice that address and then at the address. The fourth group publishes one such pair.

The sampled global is then explicitly assigned zero. This assignment does not guarantee that later samples are zero.

### Selector-based byte publications and word slots

A long middle phase alternates dependency chains with byte and word accesses.

A recurring operation reads an unsigned selector byte and writes one byte at the selector’s numerical value plus 17. For that operation, destinations range from numerical address 17 through 272 inclusive. The selector read is eight bits, not a pointer-sized read.

Published byte values include:

- Zero.
- A dependency-derived shifted word’s low byte.
- A 32-bit memory read’s low byte.
- The low byte remaining after an unsigned right shift by 22.
- The low byte of an extraction of bits 20 through 29.

A full word read followed by a byte publication still consumes 32 bits at the source. It is not equivalent to a byte read under all memory-system behaviors.

Many publications have a write–calls–rewrite shape. The later selector is freshly read, even where its source address expression matches an earlier one. Calls, aliasing writes, or external storage behavior can change the selected destination.

Recurring word destinations use a scaled numerical operand plus 20. Scaling factors include 4, 8, 16, 512, 4,096, and larger powers of two at different sites. These expressions do not establish one common object layout.

Word data include zeros, selector values, shifted values, scaled addresses, and memory-read values. Some following reads use related addresses; aliasing can make earlier writes affect them.

### Meaningful sampling of the sampled global

Three later observations of the sampled global have distinct timing and uses.

**First later observation: retained word-store data.** A preceding word publication uses a masked extraction from another value shifted left by five. The sampled global is then read and its value retained **before** the following dependency chains. After those calls produce a destination operand, a 32-bit store at four times that operand plus 20 publishes the retained sample shifted left by five.

The value comes from the pre-call observation. Changes to the global during those calls do not replace the retained data.

**Observation after the later clear: retained byte-publication data.** Much later, the sampled global is explicitly cleared again. Several dependency calls follow. A zero word is then stored at a dependency-derived destination scaled by four plus 20. Only **after that store** is the sampled global read.

This observation must not be replaced by the earlier clear. Both the intervening calls and the zero word store can matter; the store may alias the global.

The captured unsigned word subsequently supplies:

- Its low byte to a destination derived from a then-current pointer-like-global observation plus 17.
- Its unsigned right-shift-by-22 result, truncated to a byte, to a destination formed from a later pointer-like-global observation plus 17.
- Shifted or extracted arguments to intervening dependencies.

These publications share the captured sampled-global value, but not necessarily the pointer-like-global value.

**Further fresh observation: retained address.** After additional calls, a 32-bit value is read at 64 times the retained later pointer-like-global sample. That word is then stored at four times its own numerical value plus 20. Only after this read and write is the sampled global read again.

This fresh observation is scaled by 33,554,432 to form a retained address component. Following more dependency calls, a word store at that retained component plus 20 publishes the previously read word.

Thus, the fresh address sample is neither the earlier cleared zero nor the earlier byte-data sample. The preceding computed word store may alias the sampled global. Later calls occur after address capture and do not cause the destination to be recomputed from a new sample.

### Other later accesses and extractions

Later record-like accesses read a word at a computed base and another at base plus four, while dependencies receive base plus twelve. These offsets do not establish an allocation size or structure type. Where both reads occur within one represented expression, their relative evaluation order is not independently established.

Other visible effects include:

- Paired byte writes at base plus 17 and base plus one.
- A byte publication of 8 and later 5 at base plus 17, separated by calls.
- Separate word observations at numerical address 68, with calls between them.
- A word read at address 68 plus a masked extraction.
- A byte publication at a computed base plus 28.
- Repeated selector observations derived from additional register outputs.

Near the end, an unsigned dependency word shifted right by eighteen is assigned to the extraction global and used in calls. A later dependency word undergoes the same extraction without an equivalent explicit assignment to that global.

Each extracted value is at most 16,383. Its subsequent unsigned right shift by nineteen is necessarily zero. This arithmetic bound does not establish preservation of the extraction global across calls.

### Terminal repetition

Immediately before repetition, the body reads an unsigned selector byte at numerical address one and publishes the low byte of a dependency result shifted left by two at selector plus 17.

The repeating region contains a first dependency chain, a fresh selector read at address one, a byte publication at the freshly selected destination plus 17, and a second dependency chain.

On the first pass, publication data are the earlier captured shifted word logically shifted right by 22, truncated to a byte. At the end of that pass, the retained publication source becomes zero. Subsequent passes therefore publish zero through freshly read selectors.

A separate dependency-derived shifted word is refreshed each pass and contributes to the next pass’s call arguments. It must not be conflated with the publication source that becomes zero.

There is no exit condition, iteration bound, cancellation check, or normal return. Continued execution is conditional on dependencies returning and accesses succeeding.

## Side effects

Direct effects include repeated halfword publications, dependency-derived byte and word accesses, global assignments and observations, possible accesses at numerical address zero, and continuing terminal calls and byte writes.

Distinct global samples cannot generally be merged. In particular:

- The three opening address-seed reads have different destination roles.
- The first later sampled-global observation is retained across calls for word-store data.
- The post-clear observation follows both calls and a zero word store.
- The final address-forming observation follows a computed word read and word write.

No atomicity, exclusion, rollback, or transaction is established. Overlapping storage and aliasing remain relevant across widths.

No explicit allocation or release is identified. Ownership, retention permission, lifetime, and release responsibility for all supplied and dependency-produced addresses are **documented_only**.

Dependencies are not assumed to preserve globals, preserve addressed memory, return normally, or refrain from retaining or releasing resources.

## Dependencies

Only F-27da4c929dca has a resolved identity in the supplied mapping.

**F-unknown-01** is an opaque bookkeeping reference for the unresolved indirect-call set. It does not assert that the sites share a target.

| Reference | Established interaction | Unresolved contract |
|---|---|---|
| F-unknown-01 | Zero to four explicit argument expressions; ordinary word results; paired-word results; additional register outputs used as data or addresses. | Target identities, signatures, calling convention, side effects, global preservation, ownership, failure behavior, and return guarantees. |

The opening target depends on incoming machine state. Other targets use embedded numerical expressions. Repeated offsets do not establish identical callees.

## Acceptance examples

These are conditional criteria, not executed tests. Arithmetic examples assume valid accesses, returning dependencies, and nonoverflowing arithmetic unless stated otherwise.

1. **Opening width and repetition.** With D = 0x1234 and H = 1, the first publications are halfwords 0x1234 at twice P and 0x0020 at P. At 128 times P, the subsequent trace contains D four times followed by zero four times; retaining only the final zero is insufficient.

2. **Three address-seed samples.** If the opening reads yield 1, 2, and 3 respectively, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. One cached sample cannot reproduce this trace.

3. **Numerical scaling.** With P = 0x1000, twice P is 0x2000, not 0x1002. Neither address is thereby guaranteed accessible.

4. **Selector width and freshness.** A selector of 0x20 selects numerical destination 0x31. If a later fresh read yields 0x21, it selects 0x32. A word-data source of 0xAABBCCDD contributes byte 0xDD.

5. **Pre-call sampled data.** If the first later sampled-global observation yields 3 and a subsequent dependency changes that global to 7, the delayed word publication still uses 96, the captured 3 shifted left by five.

6. **Post-clear timing.** If calls following the later clear set the sampled global to 7 and the intervening zero word store does not alias it, the following sample captures 7. If that store instead fully overlaps its word storage, ordinary coherent-memory semantics make the sample zero. Replacing the sample with the earlier clear is invalid in the first case.

7. **Fresh address observation.** Suppose the post-clear data sample was 7, but the later computed word write fully overlaps the sampled global and leaves 3. With no subsequent change before sampling, the retained address component is 100,663,296. The delayed word destination is 100,663,316, not a destination derived from 7.

8. **Unsigned extraction.** An unsigned dependency word of 0xFFFFFFFF shifted right by eighteen yields 0x3FFF. Shifting that result right by nineteen yields zero.

9. **Terminal publication transition.** If the initial retained shifted word is 0x00C00000, the first repeating publication is byte 3. Later repeating publications are zero, each using a freshly read selector. Execution does not normally return.

10. **Failure.** An inaccessible reached address has no prescribed explicit error result or rollback. Earlier completed effects are not undone by any visible mechanism.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the entry interface and hidden machine-state dependencies.
- Indirect identities, signatures, and executable call boundaries.
- Signed overflow, signed shifts, and address-overflow behavior.
- Byte order, alignment rules, faults, and memory-mapped behavior.
- Global widths, overlap, volatility, and external modification mechanisms.
- Relative evaluation order of independent reads within a single expression.
- Ownership and lifetime of every addressed region.
- Dependency mutations, resource management, and nonreturn behavior.
- Runtime reachability and accuracy of the displayed reconstruction.
- Higher-level purpose, protocol, and success conditions.

Annotations about removed unreachable regions and overlapping symbols limit confidence. They do not establish omitted behavior or justify discarding represented observations.

## Evidence

This contract rests solely on static inspection of the supplied representation.

The three opening address-seed reads and their destination roles are directly represented. So are the sampled-global read retained before calls for a left-shift-by-five word publication, the post-clear sample after calls and a zero word store, and the later fresh sample after a computed word read and write that supplies the 33,554,432-scaled address component.

Mixed-width accesses, repeated stores, unsigned extraction bounds, fresh selector observations, and unconditional terminal repetition are likewise statically supported. Initialization-like intent is inference; dependency semantics and executable environmental behavior remain unresolved.

No runtime tests, execution traces, or environmental verification have been performed.
