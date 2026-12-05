<!-- Trusted provenance: F-7ca14002fecf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7ca14002fecf

## Purpose

F-7ca14002fecf performs an ordered sequence of indirect calls, address-derived memory accesses, global assignments, and repeated narrow writes. Its visible control flow ends in an unconditional loop, not a normal return.

**Established static evidence:** explicit effects include 8-bit, 16-bit, and 32-bit memory accesses; consumption of primary, secondary, and paired-word call results; repeated global reads; and an indefinitely repeated call-and-byte-write cycle.

**Inferred intent:** the clearing and publication patterns could belong to an initialization or control operation. No particular device, protocol, object type, or application purpose is established.

This contract describes the supplied static representation. It does not establish that the represented function boundary, calling convention, or arithmetic faithfully describes the underlying executable. Unresolved behavior remains **documented_only**.

## Interface

### Explicit inputs

| Position | Represented type or width | Visible use |
|---|---|---|
| First | Opaque 32-bit quantity | No explicit use |
| Second | Opaque 32-bit quantity | No explicit use |
| Third | Pointer to a signed 16-bit quantity | Numeric address arithmetic and a direct 16-bit store |
| Fourth | Opaque 16-bit quantity | Early halfword-store value |

Let the numeric third-input address be \(P\), and the fourth input be \(V\). Destinations derived from \(P\) include \(P\), \(2P\), \(64P\), and \(128P\). These are numeric address relationships, not established offsets within one allocation.

The apparent non-use of the first two inputs does not prove their incoming machine-register contents irrelevant to unresolved calls.

### Implicit inputs

Execution additionally depends on:

- An incoming control-address quantity that determines the first indirect-call target.
- An incoming 32-bit register quantity used after a four-bit left shift.
- An incoming signed 16-bit register quantity used after a five-bit left shift.
- Global storage and directly addressed memory.
- Dependency results represented as words, paired words, or secondary-register outputs.

The four explicit arguments therefore do not define a complete standalone interface.

### Outputs, completion, and preconditions

No explicit return value or normal return path is established. If calls return and accesses succeed, execution reaches the terminal loop and continues indefinitely.

Progress through any operation requires executable call targets, a compatible calling convention, and accessible memory supporting the represented width. Alignment, protection, and low-address mapping are environmental prerequisites. No visible validation enforces them.

A non-null third input is insufficient for safety: later accesses include literal addresses zero, one, and 0x44.

### Ownership

No allocation, release, ownership transfer, or lifetime guarantee is established. An address returned by a dependency is an arithmetic or access operand, not evidence of an owned object. Dependencies are not assumed to preserve globals, retain or release memory, or return normally.

## Behavior

### Widths and ordering

Byte, halfword, and word accesses have widths of 8, 16, and 32 bits respectively. Paired results are represented as 64 bits with separately consumed low and high 32-bit portions.

Narrow stores retain the low 8 or 16 bits. Explicit byte selectors are unsigned and widened before address arithmetic. A selector-based destination \(s+17\) consequently lies between numeric addresses 17 and 272.

The address formulas below express relationships. Overflowing products, signed-looking left shifts, and pointer/integer conversions do not establish portable arithmetic semantics. Reductions relying on 32-bit bit-vector arithmetic are qualified accordingly.

Explicit access and call events retain their represented sequence. Independent operand reads within one compound expression have no established relative order; each precedes its consuming store or call. Repeated accesses cannot be collapsed merely because their addresses or values appear equal.

### Entry calls and input-derived halfword writes

Four indirect calls precede the first direct store. The first and third have explicit arguments; each is followed by a call with no explicit arguments. Their visible argument pairs are:

- \(2P\) and the implicit 32-bit input shifted left four.
- \(2P\) and \(2P\).

Let \(S\) be the implicit signed 16-bit input. The following ordered halfword transactions then occur:

| Group | Ordered destinations and values |
|---|---|
| Initial pair | \(2P\) receives \(V\); \(P\) receives the low halfword of \(S\) shifted left five |
| Next pair | \(128P\) receives \(V\); \(64P\) receives the same shifted-input halfword |
| Three further pairs | \(128P\) receives \(V\); \(64P\) receives the low halfword of \(128P\) |
| Four final pairs | \(128P\) receives zero; \(64P\) receives the low halfword of \(128P\) |

These are 18 individual stores. Aliasing may overwrite earlier contents without removing any access event.

### Early global reads and clearing

For description only, this contract distinguishes five global roles:

- **Address-source global:** supplies early clearing destinations.
- **Clear global:** repeatedly assigned zero.
- **Scalar global:** later assigned, captured, reread, and used in publications.
- **Byte-base global:** separately read to supply numeric byte-address bases.
- **Late-result global:** receives one late shifted call result.

These labels do not assert disjoint storage.

The address-source global is read **three times before the first clearing store**:

1. The first value is retained for the final four destinations.
2. The second determines the times-32 destination.
3. The third determines the times-64 destination.

Six halfword zero stores follow, in this order:

| Destination | Source read |
|---|---|
| Third value × 64 | Third |
| Second value × 32 | Second |
| First value × \(2^{20}\) | First |
| First value × \(2^{19}\) | First |
| First value × \(2^{20}\) | First |
| First value × \(2^{19}\) | First |

No equality between those three observations is required.

The clear global is then assigned zero. Calls consuming zero tuples follow, including an argument-bearing call and its following no-explicit-argument call, then another such pair. The clear global is assigned zero again.

A further chain consumes zeros, a returned word shifted left eight, and returned words in subsequent argument tuples. The clear global is assigned zero a third time before dependency-derived address generation begins.

### Dependency-derived halfword transactions

This phase consumes paired-word results and additional call results. Recurring bases are formed from a high result word shifted left 16. For a base \(B\), relevant destinations include:

- \(2B\) and \(B\).
- \(B+((B\mathbin{\&}\text{0x00FFFFFF})\text{ logically shifted right }14)\).
- \(256B\).
- A call-produced displacement plus \(256B\).

The first transaction writes zero at \(2B\), then zero at the masked-offset destination, then the low halfword of \(4B\) at \(2B\), and finally the low halfword of \(B\) shifted left eight at \(B\).

Subsequent transactions carry a previously formed halfword into the next masked-offset store. One writes zero at twice its base both before and after that carried-value store, then writes another transformed halfword at the base.

Later transactions add displacement-producing calls. Each displaced store precedes its corresponding undisplaced scaled store. One displaced value is obtained by masking a word to 30 bits, shifting right 20, shifting left 15, and narrowing to 16 bits; only the extracted quantity’s lowest bit can survive that narrowing. Other displaced stores explicitly contain zero.

Under 32-bit bit-vector arithmetic, a base formed by a 16-bit left shift has a zero low halfword. Further left shifts by eight or ten also produce a zero low halfword. This simplifies certain values, not their addresses or access events.

The ending is specifically **not an all-zero group**. Let \(B\) be the final preceding base, \(D\) the displacement call result, and \(M\) the address obtained by masking \(B\) to 24 bits and logically shifting right eight. Following the displaced and undisplaced stores, the ordered halfword effects are:

| Destination | Value |
|---|---|
| \(2M\) | Low 16 bits of \(D\) |
| \(M\) | Low 16 bits of \(B\) shifted left eight |
| \(2B\) | Low 16 bits of \(D\) |
| \(B\) | Zero |
| \(2B\) | Low 16 bits of \(D\), again |
| \(B\) | Zero, again |

Four further halfword zero stores alternate between the extracted high half of \(B\) multiplied by \(2^{23}\) and by \(2^{22}\). The clear global is then assigned zero again.

### Explicit zero-address and returned-address clearing

A following call sequence uses locally fixed zero quantities. In the represented dataflow, these remain zero across the calls.

Twelve individual halfword stores therefore write zero at numeric address zero. Their destination expressions include doubled addresses and scaling by 128, 256, \(2^{26}\), and \(2^{27}\), but every operand feeding those destinations is zero.

The clear global is assigned zero once more. A paired-result chain then supplies an address for two halfword zero stores, first at its numeric double and then at the address itself.

Four further call groups supply secondary-result addresses. The first three each produce two repeated pairs of zero stores at the doubled address and the address itself. The fourth produces one pair.

### Word publications and selector transactions

The scalar global is initially assigned zero from a locally zero-derived expression. Calls then lead to a word zero store at four times a returned address plus 20 bytes.

A long following region interleaves calls with byte-selected writes and word publications. Established relationships include:

| Relationship | Access |
|---|---|
| Four times an address plus 20 | Word publication |
| Sixteen times an address plus 20 | Word publication |
| Computed address plus one | Unsigned byte-selector read |
| Selector plus 17 | Byte publication or clearing |
| Direct base plus 17, then plus one | Two ordered byte stores |
| Region offsets zero and four | Separate word reads |
| Region plus 12 | Address supplied to dependencies |

Selectors and publication values are not interchangeable. A selector can become a later arithmetic operand or word-store value while another word supplies the published byte.

Numerous transactions publish a low byte, execute dependencies, then reread the selector source before publishing zero or a high-bit-derived byte. Other selector sources are derived from earlier selectors, scaled call results, or high halves of paired results. No uniform object layout or uniform selector recurrence is established.

Two later direct-address transactions each store one captured byte first at base plus 17 and then at base plus one. These do not perform selector indirection for their destinations.

### Scalar and byte-base global trace

The visible global operations include the following distinct captures and rereads:

1. **Earlier byte-base observation.** During the selector region, the byte-base global is read and widened to supply a numeric destination base. Zero is stored at that value plus 17. It also contributes to later dependency arguments and selector-address arithmetic.

2. **Scalar capture retained across calls.** After a paired-result-derived word publication, the scalar global is captured. Intervening calls consume transformed words and paired results. A later word store at four times a newly returned address plus 20 publishes the captured scalar shifted left five. This is not a fresh scalar read at publication time.

3. **Later scalar zero assignment and fresh capture.** After further record-like transactions, the scalar global is assigned zero. Five calls follow, then a word zero publication. Only afterward is the scalar global freshly captured. Calls between assignment and capture may have changed it.

4. **Two later byte-base reads.** After additional calls, a fresh byte-base-global read determines a destination receiving the low byte of that scalar capture. More calls intervene before another byte-base-global read. The latter captured base receives the low byte of the scalar capture logically shifted right 22.

5. **Separate scalar reread for a destination.** Following further calls, a word is read at 64 times the latter captured byte base. That word is published at four times itself plus 20. The scalar global is then separately reread and multiplied by \(2^{25}\). Calls intervene before the previously read word is stored at this captured scaled destination plus 20.

Thus the scalar’s initial zero, retained capture, later zero assignment, fresh capture, and subsequent address-forming reread are separate events. The byte-base observations are likewise not one persistent value.

### Fixed-address and extracted-address word reads

Three distinct word reads occur at numeric address **0x44**, followed later by a related computed-address read:

- A word from a previously established direct base is read and shifted left ten. After a byte store of 8 at that base plus 17, a call consumes the shifted word in its first and third visible argument positions and a fresh word read from 0x44 in its second position.
- Further calls intervene. The direct byte location then receives 5. The next call consumes a shifted recent result and a **second** word read from 0x44.
- Much later, a **third** word read from 0x44 supplies a word store at eight times a fresh unsigned call result plus 20.

For that third transaction, the unsigned result is also masked to 30 bits and logically shifted right 20, producing an extracted value from 0 through 1,023. After another five-call chain, a fresh word read at **extracted value plus 0x44** supplies a word publication at four times a newly returned address plus 20.

The three fixed-address reads need not return equal values. The extracted-address read is a separate access, potentially unaligned, and is not a reuse of any earlier captured word.

### Two independent late shifted results

Two different late unsigned 32-bit results are each logically shifted right 18:

- **First shifted result:** ranges from 0 through 16,383 and is assigned to the late-result global. It supplies a subsequent three-equal-argument call. After another call, a selector is read at numeric address one and its selected byte destination is cleared. A later call consumes the shifted result left-shifted three and right-shifted 19; the latter argument is zero.

- **Second shifted result:** comes from a later call chain, independently of the first. It is passed to a dependency but is not visibly assigned to the late-result global. After the following call, a word store at four times a secondary-result-derived address plus 20 publishes a previously captured unsigned byte selector. The selector was obtained by a separate address-one read before the intervening chains.

A subsequent call consumes two locally zero-derived arguments and the **second** shifted result logically shifted right 19, also zero. A later word publication explicitly stores zero. Further call chains interleave word publications through four-times-result-plus-20 and sixteen-times-result-plus-20 destinations before the terminal loop.

The two right-by-19 reductions are independently justified; they do not establish identity between the original results.

### Terminal loop

Immediately before looping, the function reads an unsigned selector from numeric address one and publishes the low byte of a call-derived word shifted left two at selector plus 17.

Each iteration contains two five-call chains, separated by another address-one selector read and a byte store. The first chain begins with the current shifted word and the selector shifted left 18. The second begins with a recent result shifted left two and ultimately supplies the next current shifted word.

The first loop-body byte publication uses the pre-loop shifted word logically shifted right 22, narrowed to a byte. After that iteration, the separately carried publication value is set to zero. Every later loop-body byte store therefore writes zero, although its destination is selected afresh.

No counter, condition, normal exit, or return is visible.

## Side effects

Direct effects are ordered memory accesses, global assignments, and indirect calls. Execution is neither pure nor transactional.

No visible operation provides rollback, bounds checking, null validation, an error result, synchronization, atomicity, or explicit memory allocation/release.

A failed access or non-returning dependency may interrupt any prefix. Completed writes remain part of that history; no cleanup or final global value is guaranteed. Repeated stores and calls remain distinct observable events unless the environment independently establishes otherwise.

## Dependencies

No opaque function IDs or contracts are supplied for the indirect callees. F-7ca14002fecf is the only supplied function identity; inventing dependency identities would imply unsupported provenance.

The unresolved calls visibly consume zero tuples, transformed addresses, words, paired-word components, and record-region addresses. They produce primary words, paired low/high words, and secondary results later used as addresses.

Their preservation rules, memory mutations, ownership effects, failures, reentrancy, and return behavior are **documented_only**. Shared calling patterns do not establish shared identity or semantics.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Input scaling.** With \(P=\text{0x1000}\), returning dependencies, and writable destinations, the first halfword store targets 0x2000; the next targets 0x1000. Later pairs target 0x80000 and 0x40000.

2. **Narrowing.** For implicit input 0x1234, the early shifted-input halfword is 0x4680, conditional on the represented shift semantics. The access remains 16 bits.

3. **Three early observations.** If the address-source reads yield 1, 2, and 3, respectively, the first clearing destinations are 0xC0 and 0x40. The final four alternate between 0x100000 and 0x80000.

4. **Nonzero ending halfwords.** If the final displacement result is 0x12345678, its three specified narrowed publications contain 0x5678. The intervening base stores still contain zero.

5. **Retained scalar versus reread.** If the scalar capture yields 3 and a dependency subsequently changes global storage to 7, the retained-capture publication contains 96 under 32-bit arithmetic, not 224. Later explicit rereads may observe 7 or another value.

6. **Independent 0x44 reads.** If the first two word reads at 0x44 yield different values, the respective calls consume those different observations. Reusing the first value violates the access trace.

7. **Selector widening and publication.** A selector of 0xFE selects numeric address 0x10F. When that captured selector is later published by the secondary-address word transaction, the 32-bit stored value is 254, not a byte-width write.

8. **Independent late results.** If the first late unsigned result is 0xFFFFFFFF, the late-result global receives 0x3FFF. A different second result determines its own shifted value; neither the global assignment nor equality follows for that second value.

9. **Zero-address block and interruption.** If address zero accepts halfword writes, the explicit zero-derived block performs twelve stores there. If an access interrupts execution, later calls, stores, cleanup, and return are not required.

10. **Loop transition.** With returning dependencies and successful accesses, the first loop-body publication may be nonzero. Subsequent loop-body publications are zero, while selector reads and calls continue indefinitely.

## Uncertainties

The following remain **documented_only**:

- Actual function boundary, signature, and implicit-register provenance.
- Indirect dependency identities, signatures, and secondary-result conventions.
- Overflow, signed-shift, and pointer-conversion semantics.
- Endianness, alignment, address mapping, and access-failure behavior.
- Exact widths and overlap of incompletely typed global storage.
- Relative ordering of independent reads within compound expressions.
- Whether record-like accesses denote real structured objects.
- Application meaning and behavior outside the supplied representation.

Notices about excluded control-flow regions and overlapping symbols do not independently prove actual unreachability or distinct global storage.

## Evidence

Established claims derive solely from static inspection of the supplied representation: input widths, explicit access widths, ordered access groups, distinct global observations, fixed-address reads, dependency-result consumers, two independent late shifts, and the unconditional loop.

Initialization or control interpretations are inferred intent only. Unknown machine and dependency behavior has not been filled in by assumption.

No runtime execution, smoke run, or runtime tests have been performed.
