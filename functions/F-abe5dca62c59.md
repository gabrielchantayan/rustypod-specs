<!-- Trusted provenance: F-abe5dca62c59; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-abe5dca62c59

## Purpose

F-abe5dca62c59 performs an ordered sequence of indirect invocations, computed-address memory accesses, and shared-state assignments, followed by an unconditional loop containing further calls and byte writes.

No application-level purpose is established. Initialization, configuration, and state-machine execution are possible interpretations, not contractual guarantees. Labels associated with shared locations do not establish reset, interrupt, or supervisor semantics.

This contract distinguishes:

- **Established static evidence:** effects and value dependencies explicitly represented in the supplied material.
- **Inferred interpretation:** conclusions conditional on a 32-bit machine-arithmetic model.
- **documented_only:** unresolved behavior for which no replacement guarantee is justified.

There is no represented successful return. If every reached operation completes and every dependency returns, execution enters the terminal loop.

## Interface

### Explicit inputs

| Position | Represented width | Established role |
|---|---:|---|
| First | 32 bits | Not explicitly referenced in the visible body. |
| Second | 32 bits | Not explicitly referenced in the visible body. |
| Third | Apparently 32-bit address; represented pointee width 16 bits | Supplies address-valued call arguments, computed destinations, and address-derived stored patterns. |
| Fourth | 16 bits | Supplies repeated halfword-write values. |

The first two inputs are not proven behaviorally irrelevant: incomplete invocation signatures and unresolved calling conventions prevent that stronger conclusion.

For this contract, **P** denotes the numerical third-input address and **V** the fourth-input bit pattern. These are specification notation, not implementation identifiers.

P is not established to identify an array, buffer, or structure. Multiplication applies to its numerical address, not to an element index. No length or bounds validation is represented. V is an uninterpreted 16-bit pattern.

### Implicit inputs and output

Additional inputs include incoming control state determining the first call target, an incoming 8-bit value used for an early store, another incoming register-carried value used in shifted call arguments, dependency results, secondary register outputs, and shared memory.

No explicit return value is represented. There is no defined status result, error translation, rollback, or final cleanup.

Uninterrupted progress requires every reached target to be callable and every reached memory access to be supported at its represented width. These are environmental prerequisites, not checks performed by this routine. A non-null P is insufficient because scaled addresses and numerical addresses zero, one, and 68 are also reached.

## Behavior

### Arithmetic, widths, and observation boundaries

Direct memory operations have widths of 8, 16, or 32 bits. Some dependency results are represented as 64 bits with separately consumed low and high 32-bit halves.

Conditional arithmetic examples use a **32-bit bit-vector interpretation**: address arithmetic retains the low 32 bits, unsigned right shifts introduce zeros, and byte or halfword stores retain the low eight or sixteen bits. This is not an assertion that every signed shift or overflowing expression has established instruction-level semantics.

A destination of twice P means twice its numerical address, not the next halfword. Repeated writes are distinct effects even when their addresses and values coincide.

A captured value and a later observation of the same shared location are different dependencies. Unknown calls, direct-write aliasing, and possible external modification prohibit merging them. Conversely, later changes to a shared location do not replace an already captured scalar in the represented value flow.

Byte order, alignment requirements, access atomicity, and physical-load realization remain documented_only. Where one represented expression requires multiple reads, their relative physical evaluation order is not established unless a separate sequencing boundary supports it.

### 1. Indirect-call prefix and input-derived writes

The first indirect target depends on incoming control state. Its primary result, shifted left by two, becomes an argument to the next invocation.

Further call groups follow. One result supplies a byte-store destination through a left shift of three; the incoming 8-bit value is written there. That result shifted left by fourteen is subsequently supplied twice to another invocation. Later groups repeatedly produce a result and pass its left-shift-by-two form onward.

Dependencies may themselves have observable effects, so this byte store is not established to be the first external effect.

Two later call pairs receive shifted forms of P and the additional incoming register value. The following 18 halfword writes then occur without an intervening represented call:

| Ordered group | Halfword effects |
|---|---|
| Initial pair | V at twice P; low 16 bits of P shifted left fifteen at P. |
| Next pair | V at 128 times P; the same left-shift-by-fifteen pattern at 64 times P. |
| Three pairs | Each writes V at 128 times P, then low 16 bits of P shifted left seven at 64 times P. |
| Four pairs | Each writes zero at 128 times P, then that left-shift-by-seven pattern at 64 times P. |

The contents originally stored at P do not generate these patterns.

### 2. Initial shared observations and the first three G-01 clears

**G-05** names the initial shared 32-bit quantity used for scaled halfword destinations. The representation evaluates it separately, in this order:

1. An observation captures the value for the later large-scale destinations.
2. Another evaluation forms the destination at 32 times its observed value.
3. Another evaluation forms the first destination at 64 times its observed value.

The halfword writes then occur in this order: zero at the 64-times destination, zero at the previously formed 32-times destination, and four zeros at destinations derived from the first captured value—1,048,576 times, 524,288 times, then those two destinations again.

These are not established to use one snapshot. Whether the three represented evaluations correspond to three physical loads is documented_only.

**G-01** receives five direct zero assignments over the complete path. The first three have distinct call boundaries:

- **Clear 1:** after the G-05-derived halfword writes. A four-zero-argument invocation and further calls follow, including an invocation with two explicit zero arguments.
- **Clear 2:** after that call group. Subsequent invocations receive four zeros, then result-derived combinations including a result shifted left eight, unshifted results, zeros, and duplicated results.
- **Clear 3:** after those result-processing groups, immediately before another four-zero-argument invocation and the following split-result region.

These assignments cannot be merged. No dependency contract establishes that G-01 remains zero between them.

### 3. Split-result halfword effects and G-01 clear 4

A substantial region consumes both halves of represented 64-bit dependency results. High-half values repeatedly supply bases shifted left sixteen.

The associated halfword effects include:

- Writes at twice a base.
- Writes at the base plus a displacement formed by masking that base to 24 bits and shifting right fourteen.
- Writes at the base itself.
- Later writes at 256 times a base plus a fresh dependency result, followed by writes at 256 times that base.

Calls separate these groups and consume combinations of captured results, shifted bases, and zeros. The relationships do not establish fields of one object or disjoint allocations.

Some patterns reduce to zero under the bit-vector interpretation because a base shifted left sixteen has a zero low halfword. Other stored patterns depend on higher bits or fresh results. Zero-valued stores remain mandatory effects.

Near the end, another destination is formed by masking a base to 24 bits and shifting right eight. Halfword writes through that destination are followed by repeated writes at twice the original base and at the base. Four further halfword clears use alternating scale factors of 8,388,608 and 4,194,304 applied to a captured unsigned right-shifted value.

**G-01 clear 4** follows these effects, before the next zero-argument call groups.

### 4. Zero-derived effects, G-01 clear 5, and first G-02 clear

The next region explicitly introduces zero-valued quantities and passes their shifted forms through several invocation groups. Its represented local value flow produces **twelve separate halfword stores of zero at numerical address zero**.

This is not an input-validation or null-rejection branch. Mapping and fault behavior at zero remain documented_only.

**G-01 clear 5** occurs after those twelve stores and before the next result-producing invocation sequence. It is separate from clear 4 because calls and halfword writes intervene.

Subsequent dependency results provide further halfword destinations:

- A primary result receives zero stores at twice its numerical address and at that address.
- Three successive secondary-result destinations each receive two repetitions of that pair.
- A fourth secondary-result destination receives one pair.

Secondary outputs are dependency results, not established ordinary return values.

The routine then performs the **first G-02 clear**, assigning zero through an expression whose represented operands are zero. Later observations of G-02 are not consequently guaranteed to return zero.

### 5. Selector-driven accesses and the first G-03 observation

A long region interleaves indirect calls with selector-byte reads, byte writes, word reads, and word stores.

A recurring relationship reads an unsigned selector byte and writes a byte at its value plus seventeen. Such destinations range from numerical address seventeen through 272. This bound does not constrain the selector’s original read address.

Values written include zero, truncated shifted dependency results, low bytes of 32-bit reads, and shifted fragments of captured words. Selector-read addresses use several distinct calculations, including scaled result values and previously captured selectors. Repeated read expressions separated by calls remain fresh observations.

Word stores recur at four times a dependency-derived quantity plus twenty; other stores use larger scale factors. Neither this displacement nor the repeated accesses establish a structure type.

**G-03 observation 1** occurs within this long selector region. Its observed value directly supplies a byte-clear destination at that value plus seventeen. It also feeds subsequent call arguments and a later selector-read address formed from twice the captured value plus one. It is not interchangeable with later G-03 observations.

Later byte effects include two ordered writes of the same truncated value at offsets seventeen and one from a computed base.

### 6. First G-02 observation and the first two reads at 68

After additional word and byte effects, the routine performs **G-02 observation 1**. This occurs after a word store derived from the high half of a dependency result, and before the next invocation.

That observation is captured across intervening calls. A later primary result determines a word-store destination at four times that result plus twenty; the stored 32-bit pattern is the first G-02 capture shifted left five. It is not a reload at the store, nor is it necessarily zero.

Further calls and stores lead to a computed base whose byte at offset seventeen is assigned eight. Only after that byte assignment, the word at **numerical address 68 is read for a call argument**.

After intervening calls, the byte at the same represented offset-seventeen destination is assigned five. The word at **numerical address 68 is read again for a later call argument**.

These two reads are separate observations. Their values may differ. Neither may be replaced with the other, and the eight-to-five transition remains observable.

### 7. Descriptor-shaped reads and late shared observations

Later accesses read words at offsets zero and four from computed bases, use selector-based byte destinations, and pass an address at offset twelve to a dependency. This establishes those access relationships only; it does not establish descriptor ownership or a complete object layout.

The following shared-state sequence is distinct:

1. **Second G-02 clear.** Further calls follow, then a result-derived word destination receives zero.
2. **G-02 observation 2.** A fresh value is captured before another sequence of calls.
3. **G-03 observation 2.** After those calls, a fresh G-03 observation supplies the destination for a byte write at its value plus seventeen. The byte value is the low eight bits of G-02 capture 2.
4. Further calls consume, among other arguments, G-02 capture 2 shifted left two and later shifted right six.
5. **G-03 observation 3.** After further calls, another fresh G-03 observation supplies a byte destination at its value plus seventeen. The stored byte comes from G-02 capture 2 shifted right twenty-two.
6. The third G-03 observation is captured across another call group. A word is then read at **64 times that captured value**. The word read supplies both the destination multiplier and value for a store at four times that word plus twenty.
7. **G-02 observation 3.** A separate fresh observation supplies a destination calculation scaled by **33,554,432**. That scaled destination is captured before further calls. Subsequently, the preceding word value is stored at that captured destination plus twenty.

Thus G-02 has three direct observations: the first feeds a later left-shift-by-five word value; the second feeds byte values and call arguments; the third feeds a large-scale destination. G-03 likewise has three observations, with only the third supplying the captured basis for the later 64-times word read.

No clear, dependency behavior, or possible alias permits treating these as one observation.

### 8. Third fixed-address read, computed-address read, and late state

After more selector-driven effects, the word at **numerical address 68 is read a third time**. This observation supplies a word store at eight times a fresh unsigned dependency result plus twenty.

A separate later word read uses **68 plus a displacement**, where the displacement is that dependency result masked to 30 bits and shifted right twenty. Under the bit-vector interpretation, the displacement ranges from zero through 1,023. The resulting word is stored at another result-derived destination.

The computed-address read remains separate from all three fixed-address reads, including when its displacement happens to be zero.

Near the end, an unsigned dependency result shifted right eighteen is assigned to **G-04**. Its assignment-time value therefore ranges from zero through 16,383 under the 32-bit interpretation. Calls follow; continued preservation is not established.

A later result receives the same right shift and is passed onward, without a represented second assignment to G-04. Further word stores use secondary outputs, selectors, explicit zero, and scaled dependency results.

### 9. Terminal loop

Before the loop, a fresh selector byte is read at numerical address one. Its value plus seventeen determines a byte destination, which receives the low byte of a dependency result shifted left two.

Each loop iteration contains calls, a fresh selector read at address one, a byte write at the newly observed selector plus seventeen, and further calls producing the next shifted result.

The first loop-body byte write uses the low eight bits of a captured pre-loop value shifted right twenty-two. After that iteration, this particular value source is explicitly zero and remains zero in the represented local flow. Every later iteration reaching the write therefore writes zero, but may target a different address because the selector is reread.

No loop exit or cleanup is represented.

## Side effects

Direct effects include 8-, 16-, and 32-bit memory writes, computed-address reads, shared observations, five G-01 clears, two G-02 clears, and one assignment to G-04.

The effect set is open: every indirect invocation may read or modify other state, affect shared locations, fail to return, or produce external effects.

No allocation, release, ownership transfer, retention guarantee, locking, interrupt exclusion, transaction, concurrency guarantee, or reentrancy guarantee is established. Address passing alone proves none of these properties.

Aliasing is not prohibited. Direct writes may affect later reads or shared locations. Represented scalar captures must nevertheless remain distinguished from subsequent shared observations.

Access failures may leave earlier effects visible. No recovery or rollback behavior is represented.

## Dependencies

**F-dep-001** denotes the unresolved family of indirect dependencies. This opaque documentation identifier does not assert that all invocations reach one function. The supplied identity map establishes no individual callee identities.

Represented invocation forms include zero through four explicit arguments, primary 32-bit results, split 64-bit results, and secondary register outputs.

Exact targets, complete argument lists, calling conventions, global preservation, memory ownership, and failure behavior are **documented_only**. Similar target calculations do not establish identical functions or interchangeable calls.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Input-derived ordering.** With supported destinations and returning dependencies, all 18 input-derived halfword writes occur in their specified order. Comparing final memory alone does not establish acceptance.

2. **Address-derived patterns.** For P equal to hexadecimal 1000 under the bit-vector interpretation, both input-derived shifted halfword patterns are zero regardless of the original contents at P.

3. **Separate initial evaluations.** If the three represented G-05 evaluations observe two, three, and four respectively, the first two clear destinations are 256 and 96. The large-scale destinations use two. This example does not assert three physical loads.

4. **G-02 capture versus reload.** If observation 1 returns three, its later word-store pattern is 96 even if calls subsequently change G-02. If observations 2 and 3 return different values, their byte/call sequence and large-scale destination use their respective captures.

5. **G-03 capture boundary.** If observation 3 returns two, the later word read uses address 128. A dependency changing G-03 before that read does not replace the captured two.

6. **Independent address-68 observations.** If the three fixed-address reads observe ten, twenty, and thirty, the two early calls receive ten and twenty respectively; the much later word store receives thirty.

7. **Five G-01 clears.** All five direct assignments remain required, including the clear after the twelve zero-address halfword stores. Intervening dependency writes do not authorize merging them.

8. **Loop transition and faults.** The first loop-body byte value uses the designated shifted pre-loop fragment; later values are zero. Unsupported earlier accesses may prevent reaching the loop, without requiring graceful rejection or rollback.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the supplied representation, omitted unreachable regions, and actual reachable executable boundaries.
- Complete ABI, implicit inputs, secondary outputs, and dependency identities.
- Signed-shift and overflow semantics beyond explicitly conditional bit-vector conclusions.
- Byte order, alignment, mapping, faults, atomicity, and physical-load realization.
- Widths and overlap of incompletely typed shared symbols, including G-03’s storage representation.
- Ownership, lifetime, concurrency, asynchronous modification, and external termination mechanisms.
- Application-level intent.

These unknowns do not justify suppressing repeated effects, merging shared observations, assuming dependency purity, or inventing a return path.

## Evidence

The supplied static representation supports the access widths, ordered effect groups, five G-01 zero assignments, three G-02 observations, three G-03 observations, three fixed-address word reads at 68, subsequent computed-address read, and unconditional terminal loop described above.

Arithmetic reductions are conditional where stated. Symbol labels and reviewer assertions are not treated as independent proof.

No runtime tests, implementation access, instruction-level inspection, or external dependency verification have been performed. No snapshot hash or independently verified provenance is asserted.
