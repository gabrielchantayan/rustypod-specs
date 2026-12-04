<!-- Trusted provenance: F-f2ef8d1de5c1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f2ef8d1de5c1

## Purpose

F-f2ef8d1de5c1 performs a long, ordered sequence of indirect calls and width-specific memory accesses, then enters an unconditional repeating sequence. No domain-level purpose is established.

Initialization or configuration is plausible, but is **inferred intent**, not an acceptance requirement. Labels associated with global storage do not establish reset, interrupt, device, or operating-system semantics.

This contract preserves unusual numeric-address calculations, repeated writes, and dependency-sensitive reads. It does not replace them with conventional buffer accesses or assume that explicitly cleared storage remains zero.

## Interface

### Explicit inputs

| Input | Represented type or width | Established use |
|---|---|---|
| First argument | Signed 32-bit integer | Determines the first byte-store address and both arguments to the first indirect call. |
| Second argument | Uninterpreted 32-bit value | No explicit use is shown. |
| Third argument | Pointer to 16-bit storage, manipulated through 32-bit address calculations | Its numeric address supplies call arguments and scaled halfword-store addresses. |
| Fourth argument | Uninterpreted 16-bit value | Supplies repeated halfword stores. |

Additional inputs include an incoming byte-sized machine-state value, incoming return-link state, global memory, arbitrary computed memory, dependency results, and apparent secondary result channels.

The represented declaration does not establish the complete calling convention. Calls displaying no arguments must not be interpreted as having no machine-level inputs.

### Outputs and completion

No explicit return value is declared. The visible terminal control flow has no exit.

If execution reaches the final loop and all its operations continue to complete, the function does not return normally. Invalid accesses, invalid call targets, nonreturning dependencies, or external control transfers may prevent that behavior; their handling is **documented_only**.

### Preconditions

No null, range, alignment, or executable-target checks are visible. Progress requires each computed access and call target to be usable when reached.

A writable object at the third argument is insufficient: multiplying its numeric address can access unrelated storage. Some later operations address numeric zero or one. No ordinary process-memory safety guarantee is established.

## Behavior

### Widths, notation, and ordering

The represented accesses distinguish bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented as 64 bits, with separately consumed low and high 32-bit portions.

In the descriptions below:

- “Low byte” and “low halfword” mean narrowing to 8 and 16 bits.
- Unsigned right shifts are logical.
- Numeric address formulas describe addresses, not array indices.
- A retained value is the captured value, not a fresh read of its origin.
- Calls between two accesses are observable boundaries. They may modify memory or globals.

For arithmetic consequences explicitly identified as **32-bit bit-vector interpretation**, left shifts and products retain their low 32 bits. The supplied representation does not independently establish portable signed-overflow or signed-left-shift semantics. Endianness and alignment rules remain **documented_only**.

The ordering below applies to separately represented operations. It does not resolve evaluation order between multiple memory operands within one expression.

### Entry, early calls, and conditional processing

The first direct effect is a byte store at twice the first argument’s numeric value. Its value is the incoming machine-state byte. This precedes the first indirect call.

The first call target depends on incoming return-link state. Both displayed arguments equal the first argument shifted left by twelve.

The early call sequence repeatedly obtains a result and supplies that result shifted left by two to a later call. Several boundaries additionally store the incoming byte at eight times a dependency result, then call with two equal arguments formed by shifting that result left by fourteen. A separate boundary stores the incoming byte at a result shifted left by twenty-three, followed by a call displaying two zero arguments. Another displayed call receives a result unchanged alongside that result shifted left by two.

An early unsigned decision result has a distinct global-read boundary:

- A global word, called the **branch input** here, is captured.
- The incoming byte is stored at eight times the decision result.
- The additional call sequence is selected precisely when the decision result’s low thirty bits are zero.

The accepted decision patterns are 0x00000000, 0x40000000, 0x80000000, and 0xC0000000. The selected sequence starts with a zero argument and later supplies the captured branch input shifted left by two. Intervening calls do not turn this use into another global read. Both branch outcomes rejoin the subsequent sequence.

### Argument-derived halfword writes

Let \(P\) be the third argument’s numeric address and \(V\) the fourth argument. Preparatory calls display arguments including \(2P\) and \(64P\). The subsequent eighteen halfword writes form an uninterrupted group:

| Ordered portion | Destination and value |
|---|---|
| First two writes | \(2P\) receives \(V\); \(P\) receives the low halfword of \(P\) shifted left by fifteen. |
| Next pair | \(128P\) receives \(V\); \(64P\) receives that same narrowed shifted value. |
| Next three pairs | \(128P\) receives \(V\); \(64P\) receives the low halfword of \(P\) shifted left by seven. |
| Final four pairs | \(128P\) receives zero; \(64P\) receives the same low halfword of \(P\) shifted left by seven. |

These are eighteen write events, not merely a final memory image. Aliasing preserves their order; it does not justify eliminating repeated writes.

Next, a separate global word, the **clearing-address input**, is captured. Its retained value determines six zero-halfword stores: scales 64 and 32, followed by scales 1,048,576 and 524,288 in alternating order twice.

A distinct **repeatedly cleared global region** is then cleared. Additional clears of that region occur between later call sequences. Its extent and overlap with smaller symbols are unresolved; it is not modeled as an independent, safely isolated field.

### Dependency-derived halfword processing

Later calls consume both halves of apparent 64-bit results. High halves repeatedly produce bases by shifting left by sixteen. Low halves and retained high halves also become later call arguments.

For six successive dependency-derived bases, the recoverable halfword effects include the following ordered groups. Each base is distinct unless runtime values happen to coincide.

| Group | Established memory transitions |
|---|---|
| First base | Zero at twice the base; zero at the base plus its low-24-bit portion shifted right by fourteen; replacement at twice the base with the low halfword of four times the base; then the low halfword of the base shifted left by eight at the base itself. |
| Second base | Zero at twice the base; the preceding retained halfword at the low-24-bit-derived offset; another zero at twice the base; then the low halfword of the new base shifted left by eight at the base. |
| Third base | The low halfword of the base at twice the base, then the preceding retained halfword at the derived offset. After calls, a computed halfword is stored at a dependency-produced offset plus 256 times the base, followed by the low halfword of the base shifted left by eight at 256 times the base. |
| Fourth base | Zero at twice the base and the preceding retained halfword at the derived offset. After calls, zero at a dependency-produced offset plus 256 times the base, then the low halfword of the base shifted left by ten at 256 times the base. |
| Fifth and sixth bases | Each receives zero at twice the base and the preceding retained halfword at the derived offset. After calls, zero is written at a dependency-produced offset plus 256 times that base, followed by the low halfword of the base shifted left by eight at 256 times the base. |

The third group’s offset-store value is the low halfword of the base’s low thirty bits shifted right by twenty, then left by fifteen. Under 32-bit bit-vector interpretation it can be zero or 0x8000. It is not interchangeable with the other groups’ explicit zeros.

Bases formed by a sixteen-bit left shift have zero low sixteen bits under that interpretation. Several listed narrowed values therefore become zero, but their writes remain observable.

After the sixth group, a reduced address is formed from that base’s low twenty-four bits shifted right by eight. The low halfword of the latest offset-producing dependency result is written at twice that reduced address, followed by the retained halfword at the reduced address. Twice the unreduced base then receives the narrowed dependency result and the base receives zero, twice in succession. Four further zero-halfword stores alternate between scales 8,388,608 and 4,194,304 of the base shifted unsigned right by sixteen.

A later explicitly zero-derived group performs twelve halfword writes. Under the represented arithmetic, all twelve target numeric zero and store zero. No guard makes these accesses safe.

Subsequent groups clear halfwords through a returned address and through four apparent secondary-result addresses. Repeated pairs target twice an address and the address itself. These secondary channels are inputs to the observable writes even though their calling convention is unresolved.

### Byte-selected destinations and word-state transitions

A recurring byte-selected store reads an unsigned byte at a computed selector address and writes at that byte’s numeric value plus seventeen. For this pattern, destinations range from 17 through 272. It is not a full-width pointer load.

The long finite sequence repeatedly:

- Writes a narrowed dependency result or a word’s low byte through such a destination.
- Calls dependencies.
- Reads a selector again and clears or replaces the selected destination.
- Advances or rescales retained numeric addresses.

Recoverable selector-address formulas include a retained base plus one, twice or four times a retained value plus one, and 1,024 times a derived address plus one. Some later formulas use scales 2,048 or 8,388,608. Word-to-byte transfers repeatedly read at a retained address plus four and select the destination using the following address, eight bytes beyond the retained address, scaled by 1,024 and offset by one.

These are ordered access formulas, not proof of a common record type. Selector rereads after calls may select different destinations. Retained word values may remain unchanged while their destination selectors change.

The subsequent word-processing section establishes more specific dependencies:

- A retained byte selector is stored as a word at four times itself plus twenty, then at four times a dependency result plus twenty after calls.
- For a later unsigned result \(R\), four times \(R\) is stored at sixteen times \(R\) plus twenty. A following call also consumes a word read at four times \(R\) plus twenty, shifted left by two, alongside other scaled forms of \(R\).
- After calls, four times \(R\) is stored at four times another result plus twenty. A separate word is captured at twenty plus the low thirty bits of \(R\) shifted right by twenty.
- That captured word supplies a byte-selected low-byte write and, after calls and a fresh selector read, a replacement byte derived by unsigned right shift by twenty-two.

A pointer obtained from the low portion of a 64-bit dependency result, shifted left by two, is retained across intervening calls. The word through that pointer is read only later. Its value is multiplied by 1,024; the product is stored at sixteen times a new dependency result plus twenty. A word is then read at the product plus twenty. After more calls, the product is stored at four times another result plus twenty.

That newly read word, shifted unsigned right by twenty-two and offset by twenty, supplies another word-read address. The resulting word is retained as a byte-store base. After calls, its offsets seventeen and one receive the low byte of the earlier 1,024-scaled product, in that order.

A subsequent pair similarly writes offsets seventeen and one of a dependency-derived base scaled by 128. Its byte value is a retained earlier dependency result shifted left by three and narrowed. These paired direct stores are distinct from the byte-selected pattern.

Further transitions include:

- A word store indexed by a 64-bit result’s high half, containing a masked portion of another retained result shifted left by five.
- Stores of a retained 128-scaled result at a 512-scaled address plus twenty and, after calls, at a dependency-selected four-scaled address plus twenty.
- A byte-selected write of a result shifted left by two, a later clearing write, and further word stores carrying retained shifts by twelve or seventeen.
- Direct byte transitions from 8 to 5 at offset seventeen of a retained pointer, with calls between them.

None of these updates is an atomic transaction.

### Distinct global-input timelines

The following descriptive roles identify storage uses, not original symbols or assertions of non-overlap.

**Working global word.** This word is explicitly cleared before the long byte/word-processing section. Much later, immediately after a dependency-derived word store, it is read and retained. Calls intervene before the retained value, shifted left by five, is stored at four times another dependency result plus twenty.

The same working word is explicitly cleared again near the later structured-memory processing. Calls occur; a dependency-addressed word is cleared; only then is the working word captured again. That capture supplies later byte values and call arguments.

Still later, after further calls, a separate fresh read of this working word supplies an address multiplied by 33,554,432. That address is retained across another call sequence and used, with offset twenty, for a word store. These three reads cannot be merged or inferred to return zero.

**Global address-like selector.** Its separated reads have different roles:

| Read boundary | Use |
|---|---|
| During the finite byte-processing sequence | Supplies the destination base for a zero-byte store at offset seventeen. Its captured value also participates in subsequent calls and selector-address calculations. |
| After the second working-word capture and intervening calls | Supplies the base for a byte store at offset seventeen containing the low byte of that retained working-word value. |
| After another intervening call sequence | Supplies a fresh base for a byte store containing the retained working word shifted unsigned right by twenty-two. This newly captured selector is retained. |
| After further calls | The retained selector, multiplied by 64, addresses a word read. This is not another selector-global read. |

The last word read produces a value stored at four times itself plus twenty. That same value is subsequently stored at the address derived from the separate working-word read scaled by 33,554,432, plus twenty.

The selector’s actual storage width and any overlap with other globals remain **documented_only**. The representation establishes its use as an address-like value, not a byte-selector range.

**Fixed-location word input.** A 32-bit word at numeric address 68 is read separately for two call arguments. The first read follows the direct byte store of 8; the second follows the later direct byte store of 5. Calls separate those reads.

A third fresh read at numeric address 68 later supplies a word store at eight times an unsigned dependency result plus twenty. That result’s masked upper portion then supplies another read address: its low thirty bits shifted right by twenty, plus 68. The word read there is stored at four times another dependency result plus twenty. This computed read is distinct from the three fixed-location reads.

### Later layout fragments and terminal setup

Later memory processing reads a word at offset zero and another at offset four from a computed base. The first word determines a selector-read address scaled by 1,024; the second supplies the stored byte. A pointer twelve bytes beyond the base is passed repeatedly to a dependency.

Other established effects include a byte store at offset twenty-eight of a four-scaled dependency result, repeated selector-based clears, and a later low-byte write replaced after calls by the retained word shifted unsigned right by twenty-two.

Near termination:

- An unsigned dependency result shifted right by eighteen is stored in a separate global word and supplied to calls. Its range is 0–16,383; subsequently shifting that retained value right by nineteen yields zero.
- Two separate reads at numeric address one select zero-byte stores.
- A captured selector is stored as a word through an apparent secondary-result-derived address.
- Zero and retained four-scaled dependency values are propagated through additional word stores at four-scaled or sixteen-scaled addresses plus twenty.

### Final loop and carried state

Immediately before the loop, a dependency result is shifted left by two. Call this retained 32-bit value the **current scaled result**. A byte is freshly read at numeric address one; call it the **carried selector**. The current scaled result’s low byte is stored at that selector plus seventeen. A separate retained **designated-store value** initially equals the current scaled result.

Each iteration has these observable phases:

1. The opening call receives the current scaled result and the previously carried selector shifted left by eighteen. Thus the first iteration uses the pre-loop selector, not a new read.
2. Four further calls occur; the last supplies a result used after the designated store.
3. Numeric address one is freshly read. This new byte becomes the carried selector for the next iteration. At its value plus seventeen, the function stores the low byte of the designated-store value shifted unsigned right by twenty-two.
4. A call receives the result from the opening sequence shifted left by two. Four further calls follow; the last supplies the next current scaled result after a two-bit left shift.
5. The designated-store value is explicitly set to zero.

There is no exit condition. From the second iteration onward, the designated store requests zero, but both its freshly selected destination and the opening call’s carried-selector argument remain dynamic.

## Side effects

Direct effects include byte, halfword, and word writes; computed memory reads; repeated global clears; distinct global captures; a shifted-result global write; and unbounded dependency invocation if execution continues.

There is no visible rollback, synchronization, timeout, recovery handler, or explicit error result. A failure may leave every preceding write effective.

No direct allocation, release, or ownership transfer is established. The third argument’s address is used numerically and passed to dependencies. Dependency retention, mutation, allocation, release, and global effects remain **documented_only**.

## Dependencies

The supplied identity map assigns only F-f2ef8d1de5c1. No opaque IDs are available for the indirect dependencies; their identities are **documented_only**, and no substitute IDs are invented.

Established dependency interactions include ordered calls, displayed arguments, apparent 32-bit and 64-bit results, and secondary result channels used for later addresses or arguments.

No dependency is assumed to preserve globals, preserve pointed-to memory, own or release storage, return normally, or behave identically on repeated arguments.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Masked branch:** 0x80000000 selects the additional early sequence; 0x80000001 does not. The branch input used within the selected sequence remains its pre-branch capture.

2. **Repeated halfwords:** Even when narrowing produces zero or destinations alias, the eighteen argument-derived writes retain their listed order.

3. **Selector reread:** If a call changes a selector byte from 3 to 255, a later byte-selected write targets address 272 rather than the earlier address 20.

4. **Working-word capture:** If the first later working-word capture yields 7 and a dependency subsequently changes the global to 9, the delayed left-five word store contains 224, not 288.

5. **Separate working-word reads:** If the second capture yields 1 and the later address-forming read yields 2, byte values and calls use the retained 1, while the delayed word-store destination is 67,108,884 under 32-bit bit-vector arithmetic.

6. **Fixed-location freshness:** If address 68 changes between its three reads, the two call arguments and later word store may all receive different values. One cached read is not equivalent.

7. **Delayed pointer read:** If dependencies alter the word through the retained pointer before its explicit read, the 1,024-scaled product uses the changed word. The subsequent read is at that product plus twenty.

8. **Paired byte stores:** Both offset-seventeen and offset-one stores occur, in that order, even if the narrowed value is zero.

9. **Loop carry:** If an iteration begins with carried selector 3 and later reads 7 at address one, its opening second argument is 786,432. Its designated store targets address 24. The next opening call uses 7 shifted left by eighteen.

10. **Loop values:** The first designated store uses the initial scaled result shifted right by twenty-two and narrowed. Later designated stores request zero without freezing the selector or current scaled result.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, complete calling convention, and true standalone function boundary.
- Indirect dependency identities and contracts.
- Exact signed-overflow and signed-shift semantics.
- Endianness, alignment, fault handling, and interruption behavior.
- Global-region extents, selector width, and storage overlaps.
- Whether computed addresses denote memory, device registers, aliases, or inaccessible storage.
- Dependency ownership and lifetime effects.
- Behavior excluded from the supplied representation.

These uncertainties do not erase explicit reads, capture boundaries, repeated writes, or visible loop-carried dependencies.

## Evidence

**Established static evidence:** the supplied representation shows width-specific accesses, the low-thirty-bit branch predicate, retained values across calls, distinct global-read timelines, delayed pointer dereferences, paired byte stores, and an unconditional loop with carried selector and result state.

**Inferred intent:** initialization or configuration is plausible but unproven.

**Evidence limits:** accompanying annotations report removed unreachable regions, overlapping global symbols, and altered elimination processing. They do not establish missing behavior.

No runtime tests, dependency executions, target-memory inspections, or fault observations have been performed.
