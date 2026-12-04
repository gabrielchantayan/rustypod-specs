<!-- Trusted provenance: F-b63d1e8bbe5c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b63d1e8bbe5c

## Purpose

F-b63d1e8bbe5c performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repetition with no visible normal return.

The established behavior is an **environment-dependent memory transformation**, not an identified initialization, reset, rendering, or allocation service. The operation writes halfwords, bytes, and words to numerically derived addresses, including absolute low addresses. Repeated accesses and reads separated by calls are significant independently of final memory contents.

**Inferred intent:** Repeated clearing and address scaling suggest low-level state manipulation. No particular subsystem or service is established.

This contract describes the supplied static representation. Its applicability to an executable entry point depends on unresolved calling-convention, instruction-semantics, and reachability questions.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit body use. |
| Second argument | 32 bits | No explicit body use. |
| Third argument | Pointer represented through 32-bit arithmetic | Initial destination, numerically scaled destinations, and call arguments. |
| Fourth argument | 16 bits | Initial halfword values. |

Let \(P\) denote the numeric address supplied by the third argument and \(V\) the fourth argument. These are contract notation, not implementation identifiers.

Although the third argument is presented as addressing 16-bit storage, multiplying \(P\) denotes absolute address arithmetic, not ordinary array indexing. For example, \(2P\) is not the next halfword after \(P\).

The first two arguments’ lack of explicit use does not establish that their incoming register contents are irrelevant to indirect calls.

### Ambient inputs and outputs

Additional inputs include incoming machine state, global storage, memory at computed addresses, indirect-call results, and apparent secondary-register outputs.

The represented interface has no return value. No normal return is visible. If execution reaches the terminal repetition and all subsequent calls and accesses complete normally, execution continues indefinitely.

There is no established error-result convention. Invalid accesses, invalid call targets, traps, nonreturning dependencies, and nonlocal exits may interrupt the trace.

### Memory and ownership preconditions

Uninterrupted execution requires every reached destination and source to support the specified access width, permissions, and platform alignment requirements. Every reached indirect target must be executable under the actual calling convention. These conditions include low-address accesses unrelated to \(P\).

No ownership transfer, allocation, or release operation is identifiable. The function does not establish exclusive ownership of supplied or derived storage. Unknown dependencies may retain addresses, change memory, allocate, release, or fail to return.

## Behavior

### Arithmetic and notation

Direct accesses have represented widths of 8, 16, or 32 bits. Narrowing retains the low bits. Unsigned right shifts are logical. Apparent wide call results are divided into low and high 32-bit portions; whether these represent genuine 64-bit returns or multiple result registers is unresolved.

Address expressions use 32-bit integer and pointer conversions. Signed left shifts, signed multiplication overflow, and integer-to-pointer conversion semantics remain **documented_only** without instruction-level confirmation. Algebraic simplifications involving overflow are conditional on a 32-bit bit-vector interpretation.

Byte order is not established.

The following labels identify global roles solely for this contract:

- **G:** early address-generating global, read as a 32-bit integer.
- **R:** reset-labelled global receiving five direct zero assignments.
- **A:** accumulator-like global, assigned and consumed through represented 32-bit expressions.
- **D:** reset-related global whose value supplies byte destinations and a later word-source address.
- **S:** global receiving a right-shifted unsigned call result.

These labels do not imply disjoint storage. Exact symbol widths are not established where the representation lacks an explicit access type, particularly for R and D.

### Entry and initial halfword writes

Twelve indirect calls precede the first explicit store. Their visible data flow includes a result shifted left by two, doubled pointer-address arguments, and another incoming machine value shifted left by four.

If these calls return normally, the first stores are:

| Order | Absolute destination | Width | Supplied value |
|---:|---|---:|---|
| 1 | \(2P\) | 16 bits | \(V\) |
| 2 | \(P\) | 16 bits | Low 16 bits of \(P \times 2^{15}\) |
| 3 | \(128P\) | 16 bits | \(V\) |
| 4 | \(64P\) | 16 bits | Low 16 bits of \(P \times 2^{15}\) |

Three further pairs write \(V\) at \(128P\), followed by the low 16 bits of \(128P\) at \(64P\). Four final pairs write zero at \(128P\), followed by that same truncated address value at \(64P\).

Thus, there are eight writes at each scaled destination, in addition to the first two stores. Coincident destinations do not remove accesses.

At the represented bit level, the first address-derived halfword is zero for even \(P\) and `0x8000` for odd \(P\). This does not establish that odd-address halfword accesses are supported.

### Three early reads of G

The early clearing block does **not** use one global read.

Before its first clearing store, the represented order is:

1. Read G and retain that value for the final four destinations.
2. Read G again and retain an address equal to this second value multiplied by 32.
3. Read G again to determine the first clearing destination, multiplying this third value by 64.

Writing the observed values as \(g_1\), \(g_2\), and \(g_3\), the six consecutive 16-bit zero stores target:

| Store | Destination |
|---:|---|
| 1 | \(64g_3\) |
| 2 | \(32g_2\) |
| 3 | \(2^{20}g_1\) |
| 4 | \(2^{19}g_1\) |
| 5 | \(2^{20}g_1\) |
| 6 | \(2^{19}g_1\) |

No indirect calls intervene among these reads and stores. Nevertheless, equal read values require a stability assumption about the environment. A single captured read is not an unconditional substitute. All three reads precede the first clearing store, including when a computed destination aliases G.

### Five direct clears of R

The representation contains five separate direct zero assignments to R:

| Clear | Position and surrounding behavior |
|---:|---|
| 1 | Immediately after the six G-derived halfword clears. Followed by four calls: a four-zero-argument call, a call without displayed arguments, a two-zero-argument call, and another call without displayed arguments. |
| 2 | After those four calls. Followed by eight calls that propagate results, including a result shifted left by eight and several explicit zero arguments. |
| 3 | After that eight-call sequence, before the substantial wide-result and halfword-update region. |
| 4 | After the tail of that halfword-update region, before seven successive two-call groups whose displayed arguments derive from explicit zero state. |
| 5 | After those fourteen calls and the twelve zero-address halfword stores described below. It precedes the call sequence producing the next clearing destination. |

These are distinct assignments, not one persistent reset condition. R may change between them through dependency effects, aliasing, or environmental activity. Its label does not establish reset semantics, and its physical store width remains unresolved.

### Result-derived halfword updates

The middle region obtains several bases from high 32-bit result portions shifted left by 16. Calls intervene between derivation and publication.

Established destination forms include:

- Twice a base.
- The base itself.
- The base plus its masked low 24 bits shifted right by 14.
- The base multiplied by 256.
- That multiplied base plus a separately obtained call result.

Values include explicit zero, truncated shifted addresses, retained halfwords, and a masked-and-shifted value derived from an earlier base. Retained values cross calls; they are not interchangeable with new global reads.

Under a 32-bit bit-vector interpretation, shifting a base left by 16 clears its low 16 bits. Several later narrow values therefore simplify to zero. Such simplification does not remove the stores or validate their addresses. The masked offset is a byte offset, not evidence of a conventional halfword array.

The region ends with additional result-derived pairs, including writes at a base and twice that base, followed by repeated clears at two larger scaled destinations. R’s fourth clear follows this tail.

The seven two-call groups after that clear are followed by **twelve consecutive 16-bit zero stores to represented address zero**. No null check guards them. If the first access faults, later operations are not reached normally. If address zero is mapped or hardware-backed, its access semantics apply.

After R’s fifth clear, calls produce another destination and then four apparent secondary-register destinations. The direct clearing groups contain respectively two, four, four, four, and two halfword stores, alternating between twice the applicable destination and the destination itself.

### Byte selectors and word slots

Many later operations read an unsigned byte selector \(s\), then write one byte to absolute address \(s+17\). These destinations range from 17 through 272 inclusive.

Selector-source addresses vary. They include a retained address plus one; doubled or quadrupled retained values plus one; and larger scaled expressions plus one. A later selector read after calls is a new access and may select a different destination.

Published bytes include zero, low bytes of shifted call results, low bytes of 32-bit memory reads, and bytes extracted by unsigned right shifts. A 32-bit source read remains a full-width read despite an 8-bit destination.

Other stores target word slots at a computed base plus 20. Bases have multiple scales, including four, eight, sixteen, and larger powers of two. Repeated offsets do not establish a common structure type.

Additional visible layouts include word reads at offsets zero and four, and dependency arguments addressing offset twelve. Direct byte writes also occur at retained addresses plus one, plus 17, and plus 28; not every byte destination uses a selector.

### A: initial assignment, retained reads, and later clearing

A has the following distinct direct access sequence:

1. **Initial derived assignment.** After the final secondary-register halfword-clearing group, A receives a value formed by shifting an explicitly zero retained unsigned quantity. The assigned value is zero.
2. **Earlier read.** Much later, after byte publications and word-slot updates, A is read into retained state. Intervening calls occur before that captured value, shifted left by five, is written to a call-derived word slot at offset 20. It is not reread for that store.
3. **Subsequent clear.** After further calls and publications from a two-word layout, A is explicitly assigned zero again.
4. **First post-clear read.** Five calls follow the clear, then a call-derived word slot is cleared. A is read after that slot store. This read supplies a retained unsigned value used for byte publications and call arguments across further calls.
5. **Separate later read.** After additional calls, D-derived accesses, and a word-slot publication, A is read again. This new value determines a retained destination component by multiplication by \(2^{25}\). Following another call chain, a previously captured word is stored at that retained component plus 20.

Neither post-clear read is guaranteed to observe zero. The intervening calls and direct stores may modify or alias A. The earlier retained read and both post-clear reads must remain distinguishable.

### D: three separate global reads

D is not an 8-bit selector read. Its value directly supplies an address component; its physical global-read width is unresolved.

Three direct reads are visible:

- **First read:** After a lengthy selector-publication sequence and intervening calls, D is read and retained. Zero is written as a byte at that value plus 17. The retained value also participates in call arguments and, after further calls, selects a new byte through a read at twice the retained value plus one.
- **Second read:** After A’s first post-clear read and another call sequence, D is read anew for a direct byte destination at D’s current value plus 17. The published byte is the low byte of the retained A value.
- **Third read:** After further calls, D is read again and retained. The low byte of the retained A value shifted right by 22 is written at this newly retained value plus 17. Following another call sequence, a 32-bit word is read at 64 times that retained D value. That word is published to a word slot and subsequently to the independently A-derived destination described above.

The third read’s retained value, not an additional D read, supplies the multiplication by 64. Stability across all three D reads is not established.

### Separate word reads associated with absolute address 0x44

Four distinct source accesses require separate treatment:

1. After reading and shifting a word from a retained pointer, the function writes byte value 8 at that pointer plus 17. A subsequent call argument reads a 32-bit value from absolute address `0x44`.
2. Five calls complete before byte value 5 is written at the same retained destination. The next call independently reads a 32-bit argument from `0x44`.
3. Much later, after A- and D-related operations and more calls, a fresh 32-bit read from `0x44` supplies a word store at eight times an unsigned call result plus 20.
4. After another five-call sequence, a separate 32-bit read occurs at `0x44` plus a computed offset. That offset is the earlier unsigned result masked to its low 30 bits, then shifted right by 20. The read value is written to another call-derived word slot.

The computed offset ranges from zero through 1023, giving source addresses `0x44` through `0x443`. Alignment is not guaranteed. Even when the offset is zero, the fourth access remains a later independent read, not reuse of the third value.

### Late updates and terminal repetition

An unsigned 32-bit call result shifted right by 18 is assigned to S and forwarded to a dependency. The assigned value lies between zero and 16383 inclusive. This bound describes that assignment, not S’s contents after calls or aliasing writes.

Further right shifts by 19 of already reduced values yield zero. Two late selector reads use address one because their retained address component is explicitly zero.

Before the final repetition, additional word-slot writes occur. Another retained address component is explicitly zeroed. A selector is read from address one, and its selected destination receives the low byte of a call result shifted left by two.

Each repetition then performs two ordered five-call chains separated by a fresh selector read from address one and a byte store at the selector plus 17. The first chain receives retained values; its final result contributes an argument to the second chain. The second chain supplies a newly shifted value for the next repetition.

The first in-repetition store supplies the low byte of the initially retained unsigned value shifted right by 22. At the end of the first repetition, the retained source for this extracted-byte store becomes zero. Every later corresponding store therefore supplies zero.

There is no visible exit condition, return, sleep, or recovery branch.

## Side effects

Direct effects include ordered byte, halfword, and word writes; byte and word reads; repeated global accesses; repeated writes to identical destinations; and low-address accesses.

Access count and order are significant where memory or dependencies expose them. Matching final contents alone is insufficient. Source accesses must not be narrowed merely because a later store retains fewer bits.

No rollback, validation, atomicity, synchronization, reentrancy, or thread-safety guarantee is established. A failure may leave all preceding writes observable.

Computed destinations may alias globals or subsequent sources. No disjointness or ordinary-RAM assumption is justified.

## Dependencies

The supplied identity map establishes only F-b63d1e8bbe5c. No opaque IDs are available for the indirect dependencies; their identities remain **documented_only** rather than being invented.

Their visible roles include producing address components, receiving zeros and shifted values, accepting apparent wide-result portions, receiving computed addresses, and exposing apparent secondary-register outputs.

A call without displayed arguments does not establish a zero-argument ABI. No dependency is assumed to preserve globals, selector memory, ownership, retained external storage, or normal control flow.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial destinations:** For \(P=\texttt{0x100}\), assuming preceding calls return and accesses succeed, the first stores target `0x200`, `0x100`, and `0x8000`. Their supplied values are \(V\), zero, and \(V\).

2. **Independent G reads:** If the three ordered reads observe 1, 2, and 3, the six clearing destinations are 192, 64, 1048576, 524288, 1048576, and 524288. This criterion assumes those varying observations are possible and the accesses succeed.

3. **Repeated writes:** Observable initial scaled destinations receive eight halfword writes each. An implementation producing only equivalent final contents does not satisfy that trace.

4. **Post-clear mutation:** If a dependency changes A after its later clear but before the first post-clear read, publications using that captured value reflect the new observation. The separate later A read may observe another value.

5. **Changing D:** If D’s second and third reads observe different address components, their direct byte destinations differ accordingly. The later word-source address uses the third captured component multiplied by 64.

6. **Independent fixed-address reads:** If a dependency changes the word at `0x44` between the byte-8 and byte-5 publications, the two call arguments may differ. Caching the first read is unsupported.

7. **Computed word source:** If the unsigned result governing the later offset is `0x00400000`, the fourth source access is a 32-bit read at `0x48`, not necessarily at `0x44`.

8. **Selector boundary:** A selector value of 255 directs its byte store to absolute address 272.

9. **Zero-address behavior:** Reaching the twelve-store block does not skip null destinations. An unsupported first access may terminate the normal trace there.

10. **Terminal transition:** The first in-repetition extracted-byte publication may be nonzero; later corresponding publications supply zero. Fresh address-one selector reads may still change their destinations. Successful continued execution does not return normally.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention, incoming machine state, and indirect dependency identities.
- Accuracy of apparent wide results and secondary-register outputs.
- Overflow, pointer conversion, alignment, byte order, and memory-map semantics.
- Exact widths and overlap of incompletely typed global symbols.
- Dependency effects, ownership behavior, failures, and nonlocal exits.
- Executable reachability of the complete represented path.
- Higher-level meanings of slot offsets, globals, and selector publications.
- Behavior removed from the supplied representation.

The global and `0x44` access sequences above distinguish their visible direct occurrences. The long result-derived and selector regions describe established layouts and transitions without claiming a complete call-by-call trace; exact correspondence of every intermediate call and computed access remains documented_only at that finer granularity.

## Evidence

Evidence is limited to the supplied static representation and its one-entry opaque identity map. The prior draft, comments, and reviewer feedback are not independent proof.

The representation supports the three ordered G reads, five R assignments, distinct A accesses, three D reads, three fixed `0x44` word reads, separate computed-offset word read, access widths, repeated stores, result propagation, and unconditional terminal repetition.

Reported removed regions and overlapping global symbols limit completeness and symbol interpretation. No runtime tests, execution traces, dependency implementations, external memory map, or instruction-level verification have been provided or performed.
