<!-- Trusted provenance: F-9a79ec6bb47c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9a79ec6bb47c

## Purpose

F-9a79ec6bb47c performs an ordered sequence of indirect dependency invocations, address-derived memory accesses, and shared-state assignments, followed by unconditional repetition. No normal return is represented.

The established contract concerns the sequence of accesses and the values captured for later use. Final memory contents alone do not characterize it: repeated writes, fresh reads after calls, and intermediate byte values are significant.

Initialization, reset processing, device control, and protocol handling are possible interpretations, not established purposes.

Every continuation requirement is conditional on execution reaching it. A dependency may not return, and an invocation or memory access may fail. Behavior outside the visible body, including fault handling, is unspecified.

## Interface

### Explicit and implicit inputs

| Input | Represented width or form | Visible use |
|---|---|---|
| First argument | 32-bit uninterpreted value | No explicit use. |
| Second argument | 32-bit uninterpreted value | No explicit use. |
| Third argument | Pointer to a signed 16-bit quantity | Direct destination and numeric basis for other addresses and values. |
| Fourth argument | 16-bit pattern | Repeated initial stores. |

Let **A** denote the numeric address of the third argument and **V** the fourth argument’s bit pattern. Products of A designate absolute numeric addresses, not element offsets from A.

Additional entry-state inputs include:

- A value selecting the first indirect invocation target.
- A 32-bit operand shifted left by four for the first invocation.
- A signed 16-bit operand, **S**, shifted left by five for initial stores.
- Secondary dependency-result channels used later as addresses or operands.

There is no explicit length, capacity, ownership flag, iteration limit, or error-output argument. The four explicit arguments do not fully determine execution.

### Shared-state vocabulary

The following labels identify behavioral roles without attributing meaning to source names:

| Label | Role |
|---|---|
| **Multiplier state** | Supplies observations used for an early halfword-clearing phase. |
| **Clear state** | Receives five separately ordered zero assignments. |
| **Address state** | Supplies address-like observations during and after byte transfers. |
| **Auxiliary state** | Is cleared, freshly observed for retained computations, and cleared again. |
| **Extracted state** | Receives an unsigned dependency result shifted right by eighteen. |
| **Fixed-word state** | The 32-bit storage at numeric address 68. |

These labels do not establish disjoint storage. Shared declarations and overlap details are unavailable.

### Outputs, access requirements, and ownership

No scalar result or successful completion indication is established. Observable outputs consist of dependency interactions, direct memory accesses, and shared-state changes.

Continuation requires usable invocation targets, returning dependencies where needed, accessible memory, and suitable implicit entry state. The body represents no validation of these conditions.

No explicit allocation, release, or ownership transfer appears. Ownership, lifetime, and permissions of dependency-produced addresses remain **documented_only**. Passing an address to a dependency does not establish whether that dependency retains, modifies, owns, or releases it.

## Behavior

### Arithmetic and access model

Address and word calculations are represented at 32 bits. Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented at 64 bits, with both low and high 32-bit halves consumed.

Narrowing retains the low eight or sixteen bits. Unsigned right shifts introduce zeros. A full word read followed by byte narrowing remains a 32-bit read; replacing it with a byte read changes the contract.

Some address expressions use signed multiplication or signed left shifts. Their instruction-level behavior for negative operands or overflow is not established. Conclusions relying on modulo-\(2^{32}\) arithmetic are conditional target-machine interpretations, not verified instruction semantics.

Access order below is the order represented by the supplied body. Atomicity, hardware visibility, byte order, alignment requirements, and memory permissions remain unresolved.

### Entry interactions and eighteen initial halfword stores

Four indirect invocations precede the first direct store:

1. An invocation receiving twice A and the additional incoming word shifted left by four.
2. An invocation with no explicit operands shown.
3. An invocation receiving twice A in both explicit operand positions.
4. Another invocation with no explicit operands shown.

The following eighteen 16-bit stores occur in order:

| Positions | Destinations and stored patterns |
|---|---|
| 1 | V at twice A. |
| 2 | Narrowed S shifted left by five, at A. |
| 3–4 | V at 128 times A; narrowed shifted S at 64 times A. |
| 5–10 | Three pairs: V at 128 times A; narrowed A shifted left by seven at 64 times A. |
| 11–18 | Four pairs: zero at 128 times A; the same narrowed shifted-A pattern at 64 times A. |

Aliasing does not remove any represented store. Later writes may overlap earlier destinations, but equivalence cannot be judged solely from the resulting contents.

### Multiplier observations and early clears

Three ordered observations of Multiplier state have distinct uses:

- **Multiplier-read-1** is retained for the large-multiplier destinations.
- **Multiplier-read-2** determines a destination at 32 times its value.
- **Multiplier-read-3** determines a destination at 64 times its value.

Six 16-bit zero stores follow: first at 64 times Multiplier-read-3, then at 32 times Multiplier-read-2, then alternately at 1,048,576 and 524,288 times Multiplier-read-1, twice.

No dependency invocation intervenes in this phase. Nevertheless, storage overlap and asynchronous modification are not excluded, so the three observations must not automatically be merged.

The first three Clear-state assignments are separated by dependency activity:

| Assignment | Ordering |
|---|---|
| **Clear-1** | Immediately after the six multiplier-derived stores. |
| **Clear-2** | After two subsequent dependency-call pairs. |
| **Clear-3** | After four further dependency-call pairs. |

Each pair contains an operand-bearing invocation followed by one with no explicit operands shown. The two pairs preceding Clear-2 use zero explicit operands. The four preceding Clear-3 also propagate returned values, including a value shifted left by eight.

Dependencies are not assumed to preserve Clear state. Consequently, these zero assignments are not interchangeable or redundant. Their storage access widths remain **documented_only**.

### Derived-address halfword phases

The next substantial region consumes 64-bit results, forwards their low and high words, and derives several address bases from high words shifted left by sixteen.

For each principal base, the extracted offset is its low twenty-four bits shifted unsigned-right by fourteen. This is a byte-address increment.

There are six principal groups:

- The first two each perform four halfword stores: at twice the base, at the base plus its extracted offset, again at twice the base, and directly at the base.
- The next four each perform two halfword stores, at twice the base and at the base plus its extracted offset; invoke a dependency pair; then perform two more halfword stores, at the returned result plus 256 times the base and at 256 times the base.

Stored patterns include zero, retained earlier halfwords, and narrowed shifted-base values. In the first of the four returned-offset groups, the value for the returned-offset destination is derived by retaining thirty low bits of a captured word, shifting unsigned-right by twenty, shifting left by fifteen, and narrowing to sixteen bits. This pattern can be either zero or 32,768. The corresponding returned-offset stores in the next three groups explicitly supply zero.

Under 32-bit bit-vector arithmetic, a base formed by shifting left by sixteen has a zero low halfword. Many subsequently narrowed shifts therefore produce zero, without making their full-width destination addresses irrelevant.

After the sixth group, additional stores use a smaller base obtained by retaining the previous base’s low twenty-four bits and shifting right by eight. These include:

- A dependency result narrowed to sixteen bits, stored at twice the smaller base.
- A retained halfword stored directly at the smaller base.
- Two pairs consisting of the narrowed dependency result at twice the previous base and zero directly at that previous base.
- Four zero stores alternating between destinations formed by multiplying the previous base’s unsigned high half by 8,388,608 and 4,194,304.

**Clear-4** follows this region.

### Twelve consecutive zero-address stores and subsequent clearing

After Clear-4, a dependency sequence uses locally established zero operands. The representation retains these local values across the calls rather than rereading shared storage.

They determine twelve consecutive 16-bit zero stores at numeric address zero:

| Positions | Grouping |
|---|---|
| 1–4 | Two pairs through a zero-valued pointer: doubled destination, then direct destination. |
| 5–8 | Four further zero-derived destinations. |
| 9–12 | Two final pairs of zero-derived destinations. |

No dependency calls intervene among these twelve stores. **Clear-5** follows immediately.

Numeric address zero is an actual represented destination, not a sentinel suppressing access. Whether it is accessible, hardware-backed, or an artifact of incomplete recovery is unresolved.

A later dependency-produced address receives zero first at twice its value and then directly at its value. Four subsequent groups use secondary-result addresses: the first three repeat that pair twice, and the fourth performs it once.

Auxiliary state then receives a zero-valued expression.

### Byte transfers and word-state operations

The long byte region interleaves dependency invocations, selector reads, byte stores, and word accesses.

A common operation reads an unsigned selector byte and writes one byte at the selector’s numeric value plus seventeen. Such destinations range from 17 through 272 inclusive. Selector sources often use calculated addresses plus one.

Other byte stores use full-width address bases. The selector-derived destination range does not apply to them.

Transferred bytes commonly come from full 32-bit reads or shifted captured words narrowed to eight bits. Fresh selector reads after calls remain separate observations: dependencies may modify selectors, source words, or shared storage.

Word-state operations frequently use calculated addresses plus twenty. Bases may be scaled by four, sixteen, or larger factors. These offsets do not establish a common record layout.

Some calculations advance a basis by eight, but later bases can instead come from returned words, high result halves, extracted values, or selectors. A uniform array traversal is not established.

Two direct-store pairs each write one captured byte first at a retained base plus seventeen and then at that base plus one. Both accesses remain required even if destinations overlap other storage.

Later retained regions supply 32-bit reads at offsets zero and four. Their address plus twelve is passed to dependencies. Those observations establish offsets, not an allocation size or ownership boundary.

The region also includes a direct byte store at a returned word scaled by four plus twenty-eight. It must not be mistaken for a selector-directed store.

### Shared observations: refresh versus retention

Address-state and Auxiliary-state observations have distinct ordering and uses:

| Event | Required behavior |
|---|---|
| **Address-read-1** | During the byte region, supplies a direct zero-byte destination at its value plus seventeen and operands for later invocations. It is not a selector-byte read. |
| **Auxiliary-read-1** | Follows a word-state store and precedes seven dependency invocations. Its captured value shifted left by five supplies a later word store at a dependency-derived address plus twenty. |
| **Auxiliary-clear-2** | Much later, after retained-region transfers and calls, assigns zero to Auxiliary state. |
| **Auxiliary-read-2** | Follows that clear, five calls, and a returned-address word-zero store. It precedes the next five-call sequence. |
| **Address-read-2** | Follows that five-call sequence. Supplies a direct byte destination at its value plus seventeen; the byte is narrowed from Auxiliary-read-2. |
| **Address-read-3** | Follows nine more calls. Supplies another direct byte destination at its value plus seventeen; the byte is narrowed from Auxiliary-read-2 shifted unsigned-right by twenty-two. |
| **Auxiliary-read-3** | Occurs after five further calls and the retained-address word operations below. Supplies a separately captured later destination basis. |

Address-read-3 remains captured across the five calls following its byte store. A 32-bit word is then read at 64 times that captured address value. Let **W** denote this word. W is stored as a word at four times W plus twenty.

Auxiliary-read-3 occurs after this store and before another five-call sequence. Its value multiplied by 33,554,432 supplies the basis for a later word store of W at that basis plus twenty.

The address observations cannot be substituted for one another. Neither Auxiliary-read-2 nor Auxiliary-read-3 can be replaced with an earlier clear or earlier observation. Conversely, a retained observation must not silently become a fresh shared read.

These observations are consumed as 32-bit values. Original shared-storage access widths remain **documented_only** where declarations are absent.

### Fixed-word freshness and intermediate byte values

At a retained base, a word is read and shifted left by ten. A byte store then writes **8** at the base plus seventeen.

Only afterward does **Fixed-read-1** read 32 bits from numeric address 68. That observation and the captured shifted word become dependency operands.

Following intervening calls, another byte store writes **5** at the same base plus seventeen. **Fixed-read-2** then freshly reads 32 bits from address 68 for another invocation. Fixed-read-1 is not reused.

Much later, **Fixed-read-3** freshly reads 32 bits from address 68. Given the then-captured dependency word **T**, the observed word is stored at eight times T plus twenty.

Separately, **E** is derived from T by retaining thirty low bits and shifting unsigned-right by twenty. E therefore ranges from zero through 1,023. After further calls, a fresh 32-bit read at E plus 68 supplies another word store.

That extracted-address read remains distinct from Fixed-read-3 even when E is zero. Nonzero E can produce an unaligned source address; no alignment check is represented.

### Final state changes and repetition

Extracted state receives an unsigned dependency-produced word shifted right by eighteen. The captured assigned value ranges from zero through 16,383. Shifting that captured value right by nineteen yields zero, regardless of subsequent changes to the shared location.

Further word stores use returned or secondary-result-derived destinations. A locally established zero basis remains zero through the represented calculations; this does not imply that dependencies preserve shared state.

Before repetition, a dependency result shifted left by two supplies an initial word. An unsigned selector is read from numeric address one, and the word’s low byte is stored at selector plus seventeen.

Each repetition contains:

1. Five dependency invocations, beginning with operands comprising the current shifted word and the captured selector shifted left by eighteen.
2. A fresh selector-byte read at address one.
3. A byte store at the fresh selector plus seventeen, using a retained word shifted unsigned-right by twenty-two and narrowed.
4. Five further dependency invocations supplying the next shifted word.

The first recurring byte write uses the initially retained shifted word. At the end of that repetition, the retained word used specifically for recurring byte values is set to zero. Subsequent recurring writes therefore supply zero while still refreshing their destinations. The separately updated shifted operand continues to feed dependencies.

No exit condition or normal return is represented.

## Side effects

Direct effects include ordered byte, halfword, and word accesses; repeated writes to identical destinations; shared observations and assignments; zero-address stores; and indefinite dependency and memory activity if repetition continues.

Purity, idempotence, reentrancy, and thread safety are not established.

The visible body contains no explicit error-status handling, rollback path, locking, allocation, or release. Unknown dependencies may perform such actions, including overwriting or restoring earlier destinations. Preservation or restoration of earlier writes across dependency failure or faults remains unknown; fault-handling behavior is unspecified.

## Dependencies

Only F-9a79ec6bb47c has a resolved function ID in the supplied mapping. The following provisional opaque IDs identify interaction roles, not proven callee identities:

| ID | Interaction role |
|---|---|
| F-U01 | Entry-state-dependent initial invocations. |
| F-U02 | Invocations producing ignored, 32-bit, or 64-bit results. |
| F-U03 | Invocations consuming zeros, shifted operands, or split result words. |
| F-U04 | Invocations associated with returned or secondary-result addresses. |
| F-U05 | Invocations interleaved with byte transfers and word-state operations. |
| F-U06 | Invocations in unconditional repetition. |

Role membership establishes neither identity nor distinctness. Actual signatures, implicit inputs, secondary-result conventions, memory effects, shared-state preservation, ownership, failures, and termination remain **documented_only**.

“No explicit operands shown” does not establish an argument-free machine interface.

## Acceptance examples

These examples are conditional static obligations, not executed tests. Unless stated otherwise, dependencies return and all relevant accesses are permitted.

1. **Initial multiplicity.** Reaching the initial store region produces eighteen halfword stores in the specified order. Matching only final memory contents is insufficient.

2. **Narrowing.** With A = 514 and S = −1, the shifted-S halfword is 65,504 and the narrowed A-shift pattern is 256, conditional on target-machine bit-vector treatment of the signed shift.

3. **Separated clears.** Even if dependencies modify Clear state, the represented trace contains Clear-1, two call pairs, Clear-2, four call pairs, and Clear-3. A single earlier clear cannot replace them.

4. **Nonzero derived halfword.** If the captured word used for the first returned-offset store is 1,048,576, masking and shifting produce the halfword 32,768, not zero.

5. **Zero-address multiplicity.** If address zero permits halfword stores, reaching the zero-derived region produces twelve consecutive zero halfword writes there without intervening calls.

6. **Address refresh and capture.** If Address-read-2 yields 100 and Address-read-3 yields 200, their direct byte destinations are 117 and 217. The subsequent retained-address word read uses 12,800 even if a dependency later changes Address state.

7. **Auxiliary retention.** If Auxiliary-read-1 yields 3 and a subsequent dependency changes the shared location to 9, its retained shifted store supplies 96 rather than 288 under nonoverflowing arithmetic.

8. **Fixed-word freshness.** Distinct observations at the three fixed-word reads feed their respective consumers. If E = 4, the later extracted-address read uses address 72. If E = 0, it still requires a fresh read at 68.

9. **Intermediate byte state.** The byte assignment of 8 precedes calls and the later assignment of 5 at the retained base plus seventeen. Omitting the first assignment changes the represented access sequence.

10. **Repetition and failure boundary.** The first recurring byte write uses the initially captured shifted word; subsequent recurring writes supply zero. If a later dependency fails or an access faults, the visible body specifies no rollback path. Whether earlier destinations retain their contents, are overwritten, or are restored is not determined.

## Uncertainties

The following remain **documented_only**:

- Completeness of the interface and implicit entry state.
- Dependency identities, signatures, effects, and return conventions.
- Instruction-level signed arithmetic, overflow, and pointer conversion semantics.
- Shared declarations, some storage access widths, and overlaps.
- Byte order, alignment, permissions, atomicity, and hardware visibility.
- Accuracy and intended meaning of zero-address accesses.
- Ownership and lifetime of dependency-produced addresses.
- Failure propagation, fault handling, and preservation or restoration of earlier writes.
- Effects of omitted regions on recovered control flow.

No unknown dependency is assumed to preserve globals or to allocate, retain, own, or release memory.

## Evidence

Established static evidence includes explicit direct-access widths; eighteen initial halfword stores; five separately ordered Clear-state assignments; twelve uninterrupted zero-address halfword stores; split 64-bit results; distinct shared observations and retained values; three fixed-address word reads; a separate extracted-address word read; and unconditional final repetition.

The visible body establishes the absence of an explicit rollback path, not the absence of restoration by dependencies or external fault handling.

The supplied representation reports omitted regions and overlapping shared symbols. Those reports limit confidence but do not establish intended semantics.

No implementation access, instruction-level verification, dependency inspection, or runtime tests have been performed. Acceptance examples express conditional obligations derived from static evidence, not observed executions.
