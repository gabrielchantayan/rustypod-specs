<!-- Trusted provenance: F-7a450eb6e0fc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7a450eb6e0fc

## Purpose

F-7a450eb6e0fc accepts an opaque 32-bit value, passes it into an ordered sequence of indirect dependencies, and subsequently mutates memory through values obtained from dependency results and memory reads. Execution ends with another unresolved indirect transfer.

No application-level purpose is established. In particular, the evidence does not establish formatting, parsing, object construction, allocation, or container maintenance. Numeric constants that resemble characters do not establish text output.

This contract describes observable requirements rather than an implementation recipe. Its claims have three levels:

- **Established static evidence:** behavior explicitly represented in the supplied material, conditional on that representation being accurate.
- **Inferred intent:** a possible interpretation, not an acceptance requirement.
- **documented_only:** behavior that remains unresolved or insufficiently specified for executable acceptance.

The supplied material is evidence, not an authoritative ABI or dependency contract. No runtime tests have been performed.

## Interface

### Explicit input and result

The represented interface has one explicit input occupying **32 bits**. All bit patterns are admitted by the visible interface; no validation, normalization, or rejection rule is shown.

The first indirect dependency receives this input unchanged as its first represented argument. No direct memory access through the explicit input is shown. Whether it represents an integer, address, handle, or encoding is **documented_only**.

No explicit return value is represented. This does not imply that the function has no result: observable results include dependency effects, direct memory mutations, and arguments supplied to the final transfer. No return-register preservation guarantee is established.

### Implicit inputs

The explicit input alone does not determine behavior. Additional inputs include:

- Incoming control state that determines the first indirect target.
- Two incoming 32-bit register values used before any represented assignment to them.
- Primary, paired, and incompletely specified secondary results of indirect calls.
- Memory contents at fixed locations and derived addresses.
- The unresolved final transfer target.

Two invocations with equal explicit inputs therefore need not have equal call arguments, memory accesses, effects, or completion behavior.

### Widths and representations

| Item | Represented width or treatment |
|---|---|
| Explicit input and ordinary scalar values | 32 bits |
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Paired dependency result | 64 bits, consumed as low and high 32-bit portions |
| Byte narrowed from a wider value | Low eight bits |
| Explicit unsigned-byte read widened to a word | Zero extension |

The paired-result notation establishes numeric extraction, not an in-memory layout or a genuine language-level 64-bit return convention. Byte order is not established.

Where this contract gives a **32-bit bit-vector result**, each intermediate 32-bit operation retains its low 32 bits, and unsigned right shifts insert zeros. This interpretation is conditional. It does not resolve overflowing signed multiplication, signed left shifts, signed right shifts, or conversion between integers and addresses.

### Execution preconditions

Reaching the final transfer requires all preceding dependencies to return normally and all intervening accesses to succeed.

Every reached target must be callable under the actual execution convention. Every reached memory access must be supported at its represented address and width. These conditions include fixed low addresses, potentially unaligned accesses, scaled addresses, and addresses obtained from memory.

No visible check establishes nullness, bounds, alignment, object identity, ownership, or lifetime. Preconditions apply throughout execution: earlier calls and writes can change memory used by later accesses.

## Behavior

### Dependency ordering and argument relationships

The dependency-driven phase is a straight-line sequence in the supplied representation. No conditional branch, retry policy, or explicit early return is shown before the direct memory phase.

The first dependency receives three represented arguments:

- The explicit input unchanged.
- One incoming register value multiplied by \(2^7\) through a left shift.
- The same incoming value multiplied by \(2^{13}\) through a left shift.

A second incoming register value later contributes left-shifted arguments independently of the explicit input.

Subsequent dependency arguments are related to earlier results by width-sensitive bit selection and scaling. Observable relationships include duplicated arguments, explicit zeros, low-result portions shifted left by eight, unchanged high-result portions, and arguments retained across intervening calls. Not every first argument follows the same transformation: some are unshifted, masked, right-shifted, or shifted by other amounts.

Numeric extraction from a 64-bit result can discard 34, 36, or 44 low bits before narrowing. These are not 32-bit shifts by out-of-range counts.

Many targets are constructed with a common displacement of 4094 from represented control-location values. That shared construction does not establish a shared dependency identity or interchangeable behavior.

A call with no displayed arguments has no established zero-input ABI. Hidden register inputs, stack inputs, and global state remain possible. Likewise, consuming a secondary register result does not establish its complete producer contract.

Calls remain observable even when their primary result is ignored. They cannot be omitted, merged, or reordered merely because their argument patterns resemble one another. The complete call-by-call ABI and exhaustive argument schedule are **documented_only**; the relationships above do not authorize substitution of an arbitrary call sequence.

### Arithmetic boundaries

Masks select source bits before later arithmetic. They do not establish that all subsequent operations are non-overflowing.

Under the conditional 32-bit bit-vector interpretation:

- A 24-bit unsigned value shifted left by six fits within 30 bits.
- A 22-bit unsigned value shifted left by eight also fits within 30 bits.
- Left-shifting by eight and then logically right-shifting by eight discards the original high byte.
- Two successive left shifts by 28 yield zero.
- Explicitly retained zero values remain zero under the represented shifts until reassigned.

The last property concerns represented values, not preservation of arbitrary physical registers across unknown dependencies.

A late index calculation retains seven bits from a scalar result and places them in bit positions two through eight. Its possible values are **0 through 508 in steps of four**. Doubling it produces **0 through 1016 in steps of eight**. This is not evidence of a dense array index, an allocation, or a valid address range.

### Memory model and layout constraints

The direct-access phase uses byte, halfword, and word accesses to overlapping address regions. Offsets are access displacements, not established structure fields.

Several addresses originate from large left shifts or multiplication by powers of two. Others originate from words read at offsets such as 4, 64, 68, 84, 100, and 116. A value read from fixed location 5 also becomes an address base.

No complete object layout, object size, allocation boundary, or disjointness relationship is established. In particular:

- The byte at offset 21 overlaps the word beginning at offset 20.
- A byte at offset 17 can overlap a word beginning at offset 16.
- Fixed locations may alias locations reached through derived bases.
- A write can change a later address-producing read.
- Repeated reads of the same location are distinct observations.

Observable equivalence consequently requires more than equal final memory. Access width, ordering, retained values, rereads, and repeated writes can matter, especially with aliasing or mapped resources.

### Initial publication and overlapping updates

The beginning of direct mutation establishes several ordering requirements.

A shifted base retained from an earlier paired result is first published as a **word at offset 20 of the final paired result’s high portion**. A byte derived from that high portion is then written at offset 9 of the retained shifted base. Before that byte destination is overwritten with the low byte of the retained shifted base itself, a separate offset-84 word receives a high-scaled dependency result.

Thus the two writes to the offset-9 byte have different provenance. The first offset-20 word receives the shifted base, not the independently retained scalar result shifted by eight.

A subsequent high-scaled base has its offset-20 word cleared before its offset-5 byte is read. That byte is zero-extended into an offset-52 word. The offset-20 word is then read as a new observation, rather than replaced contractually with the constant zero.

The doubled sparse-index base receives repeated word clears at offset 20, followed by two byte writes at offset 21 using the low byte of the captured word. Aliasing and the memory environment determine whether the intervening observations match ordinary isolated RAM behavior.

The early direct phase also includes writes to fixed locations 1, 21, and 84, linked offset-84 replacement, and repeated self-referential stores. None is protected by a represented recoverable-error path.

### Linked updates and scaling

Later accesses use a captured offset-84 word as a new source of address calculations. Its multiples by two, four, and eight are used independently. A fourfold-derived value is reduced by 150 before further scaling; no lower-bound guard is shown.

Linked reads include following an offset-116 word to another destination and using an unsigned byte as the base of a further offset-116 word read. A destination’s offset-36 word is also written with that destination’s own base value.

Repeated linked reads must not be assumed equal. For example, an offset-5 byte is sampled more than once around intervening stores. An implementation that replaces these samples with one retained byte would need additional evidence about nonaliasing and memory behavior.

The constant-bearing mutation region contains three distinct stores of **58**: one byte, one halfword, and one word. The halfword destination uses an eightfold scale, while the byte and word destinations use a fourfold scale, with the word displaced by 32.

A separate offset-32 word receives the ordered values **32, 47, a zero-extended byte, and 32**. The byte supplying the third value is read from offset 4 of that base after the first two word writes. Moving that read ahead of them is not justified.

A fixed-location word receives 32 at address 96. The representation supplies no string, delimiter, or encoding contract for these constants.

### Repeated cross-linked writes

A word loaded from a fixed location supplies another base for a long finite series of cross-linked stores. The repeated relationship involves:

- An offset-84 word at a scaled destination.
- An offset-25 byte of the loaded base.
- An offset-17 byte of the adjusted fourfold-derived base.
- An offset-52 word of the loaded base.

Within each represented group, the offset-84 word precedes the two byte writes, which precede the offset-52 word.

The first group uses the unadjusted eightfold-derived value for its destination and offset-52 publication. Later groups use the eightfold value derived after subtraction by 150. The byte operands remain retained values; the fixed-location base is not reloaded for each group.

This is a fixed repeated region, not evidence of data-dependent traversal, progress, or a retry loop. Exact cardinality is **documented_only** in this contract. Multiplicity remains observable and cannot be collapsed to one final-state update.

### Terminal mutations and transfer

After the repeated region, the function samples a word at fixed address 169 and several derived words. It also writes a byte at fixed address 58 using a scaled-and-offset arithmetic value. This fixed-address byte store is distinct from the earlier stores whose payload is 58.

Further terminal requirements include:

- A byte payload of **108** at offset 8 of the adjusted fourfold-derived base.
- Low-byte address publications at offsets 9 and 13.
- An offset-84 self-reference that is later replaced by a previously captured word.
- Publication of the low byte of the fixed-address-169 word to address 103, followed by a byte copy to address 33.
- A byte store at offset 16 that precedes a later word replacement at the same offset.
- A word sampled at offset 64 before its later publication at offset 16.
- Linked offset-84 and offset-116 mutations using previously captured values.

Uses of the byte at fixed address 103 include later reads, not merely uses of its original retained payload. Aliasing may change it between observations; its later value must not automatically be substituted with the low byte of the earlier fixed-address word.

One terminal byte is obtained from a signed word shifted right by a count selected from the low eight bits of an address-like value. The selected count can exceed 31. Neither oversized-count behavior nor negative signed-word right-shift behavior is resolved by this contract.

Near the end, an offset-4 word supplies a base whose doubled value receives the **16-bit payload 101**. Subsequent linked accesses publish the **32-bit payload 100** at offset 84 of another selected base. Final linked reads and stores precede the indirect transfer.

The final transfer receives four represented arguments:

1. **114**.
2. A word obtained from an offset-100 read through the late offset-4-derived base.
3. The earlier captured offset-20 word that is also used to restore an offset-84 location.
4. A word obtained from offset 116 of the late offset-4-derived base.

The target is unresolved. A return is represented afterward, conditional on that target returning normally; successful return is not otherwise established.

## Side effects

Memory mutation is incremental. There is no established transaction, commit boundary, rollback, or restoration guarantee following failure.

Direct effects include mixed-width writes, fixed low-address writes, overlapping writes, self-referential words, repeated stores, and stores through memory-derived addresses. Earlier values can be overwritten without ceasing to be observable intermediate effects.

Dependency calls may independently change memory, globals, devices, or control state. No dependency is assumed to preserve globals, allocate storage, retain an argument, transfer ownership, or release memory.

No allocation or deallocation operation is identified. Address-like arithmetic does not establish ownership or permission to access an object. Lifetime requirements remain external preconditions.

No explicit error result, diagnostic, exception translation, or recovery mechanism is shown. An invalid target or access has environment-dependent consequences. Later effects are not guaranteed after a failure, and earlier effects are not guaranteed to be undone.

Atomicity, synchronization, reentrancy, thread safety, and inter-thread ordering are **documented_only**. Represented access order does not independently establish hardware barriers or atomic access guarantees.

## Dependencies

The supplied opaque identity map identifies only **F-7a450eb6e0fc**. It supplies no opaque IDs for the indirect dependencies. No additional identities are invented here.

| Unresolved dependency role | Established relationship | Unresolved contract |
|---|---|---|
| Initial indirect dependency | Target depends on incoming control state; receives the explicit input unchanged | Identity, ABI, effects, completion |
| Intermediate indirect dependencies | Ordered results and secondary register observations feed later arguments and addresses | Hidden inputs, result validity, preservation, ownership |
| Final indirect dependency | Receives the four terminal arguments specified above | Target selection, effects, return behavior |

Similar target calculations or argument shapes do not establish equivalent callees. The mapped identity of F-7a450eb6e0fc does not establish recursion through any unresolved target.

## Acceptance examples

These are conditional review scenarios, not executed tests.

1. **Input transparency.** With input 0x89ABCDEF and a reachable first dependency, its first represented argument is 0x89ABCDEF. Rejecting or normalizing that value is unsupported.

2. **Result-width separation.** For a paired result whose low portion is 0x12345678 and high portion is 0x9ABCDEF0, a low-portion left shift by eight yields 0x34567800 under 32-bit bit-vector interpretation. A separately forwarded unchanged high portion remains 0x9ABCDEF0.

3. **Sparse-index boundary.** An index-producing scalar of 0x7F produces 508, with doubled base 1016. A scalar of 0x80 produces zero. Treating the result as a dense 0–511 index is inconsistent with the represented bit selection.

4. **Initial-store provenance.** If the retained shifted base and retained scalar-shifted word differ, the first direct offset-20 word receives the shifted base. Substituting the scalar-shifted word fails this requirement.

5. **Overlapping byte publication.** If a captured word has low byte 0x7E, both represented byte writes at indexed offset 21 publish 0x7E after the indexed clear operations. Its significance within a later word depends on byte order and intervening effects.

6. **Intermediate values remain observable.** For an observable offset-32 destination, the required word sequence is 32, 47, the sampled unsigned byte, then 32. Final memory containing 32 is insufficient evidence of equivalence.

7. **Aliased fixed byte.** If an intervening derived store changes address 103, a later represented read of that byte observes the changed memory value. Reusing the original fixed-word low byte is not justified.

8. **Oversized shift count.** For a terminal shift count of 40, this evidence supplies no portable numeric result. Acceptance requires instruction semantics rather than an assumed count mask.

9. **Interrupted execution.** If an intermediate dependency never returns, subsequent direct stores need not occur. No cleanup or rollback obligation is represented.

## Uncertainties

The following remain **documented_only**:

- Actual function boundary, calling convention, hidden inputs, and secondary result conventions.
- Exhaustive dependency ABI, call schedule, and repeated-store cardinality.
- Signed arithmetic overflow, signed shifts, address wrapping, and integer-to-address interpretation.
- Byte order, alignment requirements, low-address mappings, and memory-resource type.
- Widths of fixed-location symbols not explicitly declared in the supplied material, including the value read at location 5.
- Aliasing among all derived and fixed addresses.
- Ownership, storage lifetime, concurrency, and atomicity.
- Application-level meaning of constants and offsets.
- Final target identity and normal completion.

Orchestration followed by cross-linked state mutation is a possible broad interpretation. It adds no allocation, publication-safety, object-layout, or transactional guarantees.

## Evidence

The supplied static representation establishes an indirect-call-dominated phase, width-sensitive result transformations, a later mixed-width memory phase, repeated cross-linked stores, and an unresolved terminal transfer.

This contract independently distinguishes retained values from later memory observations, byte payloads from fixed-address destinations, and numeric result extraction from memory layout. Comments, recovered labels, the prior draft, and reviewer feedback are not independent proof of behavior.

The principal limits are incomplete execution inputs, unavailable dependency contracts, uncertain instruction semantics, and unresolved final control flow. No independent implementation access, runtime tests, traces, or execution experiments were used.
