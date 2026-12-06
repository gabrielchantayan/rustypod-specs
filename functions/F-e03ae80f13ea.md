<!-- Trusted provenance: F-e03ae80f13ea; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e03ae80f13ea

## Purpose

F-e03ae80f13ea forwards an opaque input, invokes unresolved dependencies, derives addresses and values from their results and inherited state, performs memory accesses, and issues software interrupt `0xA8`.

No application-level purpose is established. Field-like offsets and scaled addresses suggest structured storage, but do not establish allocation, initialization, serialization, or device-control semantics.

The supplied static representation warns of invalid instruction data and overlapping global symbols. Its endpoint is an invalid-instruction termination marker, not an ordinary return. This contract distinguishes represented behavior from executable validity and inferred intent.

All effects are conditional on execution reaching them. A call, memory access, interrupt, or invalid instruction may prevent subsequent effects.

## Interface

### Inputs

The explicit input is one opaque **32-bit word**, forwarded unchanged as the first represented argument to F-opaque-01. Its meaning and signedness are unknown.

Additional inputs include:

- An inherited unsigned 32-bit word, logically shifted right by one for F-opaque-01’s second argument.
- Another inherited unsigned 32-bit word, logically shifted right by nine to obtain the opening selector-source base.
- Inherited control-flow state determining the opening call target.
- Ordinary and secondary dependency-result channels.
- Memory contents at calculated addresses.
- The environment handling interrupt `0xA8`.

These inherited quantities are not established public parameters. The explicit input alone does not determine the operation.

### Outputs and widths

No explicit return value, success indicator, error code, or normal-return guarantee is established. Observable outputs comprise calls, memory accesses, a separately named global’s zero assignment, and the interrupt.

| Quantity or access | Width |
|---|---:|
| Explicit input, ordinary results, retained words | 32 bits |
| Selector reads and byte stores | 8 bits |
| One narrow result store | 16 bits |
| Memory-word reads and writes | 32 bits |
| Split dependency results | 64 bits |
| Separately named global assignment | Unresolved |

Selectors are unsigned bytes, zero-extended for address arithmetic. Byte and narrow stores retain the low eight and sixteen bits.

Arithmetic below uses a **conditional 32-bit modular interpretation**: additions, subtractions, multiplications, and left shifts retain their low 32 bits; logical right shifts insert zeros. This describes represented bit patterns without validating instructions or establishing portable signed-overflow semantics. A 64-bit result’s low and high halves are treated as separate 32-bit quantities.

Endianness, alignment requirements, mappings, permissions, and memory-access side effects are unresolved.

## Behavior

### Selection and ordering rules

The represented flow has no explicit loop or conditional branch. Dependencies may introduce control flow or fail to return.

A recurring selected-byte operation:

- Reads an unsigned byte at a specified source base plus `1`.
- Writes a byte at the selector value plus `0x11`.

The destination is therefore an absolute address from `0x11` through `0x110`, not necessarily storage associated with the source base.

A fresh selector read is distinct from reuse of a retained selector. Calls may alter memory between reads. Stores and memory-access side effects can also affect subsequent reads without an intervening call. Consecutive stores, including identical stores, remain distinct observable accesses.

### Opening calls and retained results

F-opaque-01 receives the explicit input and the inherited word logically shifted right by one. F-opaque-02 supplies an early retained word, which F-opaque-03 receives. Later calculations use that word’s logical right shifts by nine, nineteen, and twenty-four, and four times its shift-by-nine value.

After another call, execution selects from the inherited shift-by-nine source base and clears the selected destination. Following intervening calls, it freshly reads the same selector source and performs another selected clear.

A 64-bit result subsequently supplies a call with its low half shifted left by two, its high half, and its low half shifted left by twenty-nine. Another split result supplies F-opaque-04 with its low half, high half, a stack-relative pointer associated with offset `0x1E0`, and the low half again.

The pointer’s extent, initialization, lifetime, and retention permissions are unknown. Its presentation does not establish allocation in the current frame.

The retained low half is stored as a word at four times a secondary-channel index plus `0x14`. After further calls, it is stored at four times an ordinary result index plus `0x14`.

### Repeated stores, narrowing, and middle-section relationships

At the early retained word shifted right by nine, plus `0x34`, execution writes four times a later result and then eight times that same result. These are consecutive word writes.

At the eight-times-result base plus `0x34`, a subsequent result shifted left by two is stored twice consecutively.

A later result undergoes a 16-bit store at four times the early shift-by-nine base plus `0x14`. Its full 32-bit value is then forwarded and later stored as a word; the narrow store does not narrow the retained value.

Other established relationships include:

- Indexed `+0x14` word stores carrying retained words, scaled results, zeros, and masked results.
- Stores of four times an index at sixteen times that index plus `0x14`.
- Selected-byte stores carrying zero or truncated scaled and extracted results.
- A 29-bit mask followed by a logical right shift of nineteen for a selected-byte value.
- A 29-bit mask followed by a logical right shift of twelve for a dependency argument.
- A 30-bit mask followed by a logical right shift of twenty for selected-byte values. This extraction can contain ten significant bits before byte truncation.

Some selectors remain retained across calls. One sequence writes the selector as a word at its own value plus `0x68`, then at four times its value plus `0x14`.

Another writes a retained selector at its value plus `0x68`, then writes a separately retained fourfold result at four times the selector plus `0x14`. After five calls, that indexed word is replaced by the retained selector logically shifted right by two.

A subsequent fourfold-result base receives itself at `+0x24` and the retained selector shifted left by three at `+0x14`. The corresponding unscaled result, masked to 30 bits and shifted right by twenty, becomes another base. After calls, this bounded base receives itself at `+0x24` and a later fourfold result at `+0x14`.

### Secondary-result sequence

The following relationships are distinct; the secondary result is not merely an unspecified index.

After the bounded-base stores, five calls occur, the first receiving the preceding fourfold result. The represented secondary-channel word then supplies:

- A word destination at four times that word plus `0x14`.
- Contents equal to that word shifted left by eighteen.
- A separately retained copy used after subsequent calls.

Immediately afterward, F-opaque-08 receives the preceding fourfold result **minus a previously retained selector**, using 32-bit modular subtraction. F-opaque-09 then supplies a retained word.

The next call receives that retained word and the saved secondary word logically shifted right by two. Four calls without represented arguments follow. Execution then stores the retained word at the **unscaled secondary-word value plus `0x14`**, not at its fourfold-indexed destination.

Five more calls follow, the first receiving the latest ordinary result shifted left by two. The saved secondary word then supplies both:

- Destination: that saved word multiplied by `0x100000`, plus `0x14`.
- Contents: that saved word multiplied by `0x40000`.

The contents are retained across further calls. A call receives those contents; a split-result supplier follows; another call receives its low half, high half, and the saved secondary word shifted right by two. After four further calls, the retained contents are written at four times a new ordinary index plus `0x14`.

These are represented data dependencies, not a general preservation guarantee for secondary channels or dependencies.

### Pre-interrupt and global effects

Further indexed stores and selected-byte operations use scaled results, masked extractions, and zeros, separated by calls. One later result shifted left by two becomes a retained pre-interrupt word.

Execution issues interrupt `0xA8`. If it returns to the represented continuation, the first visible memory operation is a fresh selector read from the preceding source base plus `1`, followed by a selected zero store.

Continuation calls follow. The retained pre-interrupt word logically shifted right by two becomes a new selector-source base. Two selected clears from this source occur across intervening calls before the separately named global is cleared.

The global assignment’s immediate ordering is:

1. A fresh selector read supplies the second of those selected clears.
2. Five calls occur: the first receives two copies of a scaled result; the other four have no represented arguments.
3. The retained pre-interrupt word shifted left by nineteen is formed.
4. The separately named global is assigned zero.
5. A fresh selector read from the new base plus `1` supplies another selected clear.
6. A call receives the shifted word, zero, and two further copies of the shifted word.

No represented call separates the global assignment from the following read/store pair. The global’s width, address, and overlap remain unresolved.

### Word-to-byte copies and the retained high-byte input

Several later sequences read a word at a calculated base plus `0x74` and write its low byte at that base plus `1`.

In one occurrence, the `+0x74` word is read, its low byte is stored at `+1`, and the `+0x74` word is freshly read for a call argument. No call intervenes; the second read must nevertheless remain distinct.

Other occurrences retain a word across calls and later store it at an indexed `+0x14` destination. Some word reads at calculated bases plus `4` supply shifts and later selector-source calculations.

Before the direct scaled-byte sequence, an ordinary result supplies an index. Execution:

- Stores four times that index as a word at sixteen times the index plus `0x14`.
- **Freshly reads a word at four times the index plus `0x14`.**
- Retains that read word logically shifted right by twenty-four.

The store and read use different scale factors. Their addresses must not be conflated; aliasing remains possible where the arithmetic permits it. The retained high-byte extraction ranges from zero through `0xFF`.

Five calls follow, the first receiving two copies of the fourfold index and the index shifted left by five. Their final result supplies another indexed destination, where the original fourfold index is stored. Five further calls produce a later result.

Execution then freshly reads a selector at the **retained high-byte extraction plus `1`**, and writes the later result’s fourfold low byte at the selected destination.

Five calls intervene, the first receiving two copies of that fourfold result and four times the retained high-byte extraction. Execution freshly reads the same selector-source address and writes the original later result’s 30-bit-masked, right-shift-by-twenty extraction, truncated to a byte.

Thus the two selector reads share a retained source base derived from memory, but need not return the same selector.

### Direct scaled-byte sequence and arithmetic collapse

After further calls, a new result supplies two ordered byte effects:

- Its fourfold low byte is stored at an earlier retained, left-shift-by-nineteen base plus `0x0F`.
- A selector is freshly read at `0x400` times that retained base plus `1`, and the same low byte is stored at the selected destination.

No call separates these effects. After three calls, the selector source is read again; the original result’s 30-bit-masked, right-shift-by-twenty extraction supplies the selected byte.

The retained shifted base is also masked to 22 bits and shifted left by eight. Under the stated modular interpretation, the derived word can have set bits only at positions 27 through 29. Multiplication by either `0x80000` or `0x100000` therefore yields zero.

Later selector reads using these products plus `1` consequently address `1`. The high byte of the second product is also zero. These deductions establish neither readability nor reachability.

### Late eight-times-index stores

An earlier memory word, obtained from a `+0x74` read and retained through calls, supplies the first byte destination below.

A late ordinary result supplies three separately retained forms: four times the original result, its low 30 bits, and those low 30 bits logically shifted right by two. A later index selects an indexed `+0x14` destination receiving the 30-bit-masked word.

After five calls, a further result is available. The retained index multiplied by eight becomes a shared base for two `+0x34` word stores.

The first ordered pair is:

1. Store the low byte of the eight-times-index base at the **earlier retained memory word plus `1`**.
2. Store four times the further result as a word at the **eight-times-index base plus `0x34`**.

There is no intervening call.

Calls then intervene: one receives that fourfold result, another supplies a word, a forwarding call receives that word, and four more calls culminate in a 64-bit result. Across this interval, the further result masked to 30 bits is retained as a different byte-destination base.

The second ordered pair is:

1. Store the same eight-times-index low byte at the **retained 30-bit-masked result plus `1`**.
2. Store the split result’s **high 32-bit half** at the same **eight-times-index base plus `0x34`**.

Again, no call separates the pair. Only afterward does another call receive the split result’s low half shifted left by two.

The two byte destinations have different retained sources. Neither byte store may be moved past its associated word store or omitted as redundant.

### Sixteen-times-index effects and absolute `0x11`

The retained index is next scaled by sixteen. Execution stores that base’s low byte at the further result’s 30-bit-masked, right-shift-by-twenty value plus `0x11`. This is a direct calculated destination, not a selector read.

Immediately afterward, the low byte of the separately retained **four-times-original-result** is stored at the sixteen-times-index base plus `0x0D`.

Calls intervene. A dependency receives a new result and that result shifted right by three; four more calls follow. Execution then:

1. Stores the retained sixteen-times-index base’s low byte at **absolute address `0x11`**.
2. Repeats the byte store at that scaled-index base plus `0x0D`, using the retained four-times-original-result.

The next call occurs only after both stores.

Later, the retained 30-bit-masked result receives the original fourfold result at its `+0x14` word destination and twice its own value’s low byte at `+0x0D`.

### Late `+7`, retained selector, and absolute `0x0D`

A subsequent result supplies a thirty-two-times-result base and a bounded base obtained by masking to 27 bits and shifting right by seventeen. The bounded base ranges from zero through `0x3FF`.

After calls, the thirty-two-times-result base receives the originating result shifted left by seven at `+0x14`, and a later result’s fourfold low byte at `+0x0D`.

Following further calls, execution writes twice the earlier retained 30-bit-masked, right-shift-by-two value’s low byte at the bounded base plus `7`. It then freshly reads a selector at the thirty-two-times-result base plus `1` and writes the bounded base’s low byte at the selected destination. No call separates these effects.

The next call receives three copies of a different retained result shifted left by twenty-one.

A later selector from that same source is retained across calls and doubled. Before F-opaque-05, execution writes a retained result shifted right by three, truncated to a byte, at the thirty-two-times-result base plus `0x0D`; then writes the retained selector at **absolute address `0x0D`**.

F-opaque-05 receives the doubled selector, `0x98`, and `0x260`.

After further calls, the retained truncated byte is written at the doubled-selector base plus `0x0D`, followed by an absolute-address `0x0D` assignment of `0xC0`.

### Final retained and fresh word inputs

Five calls follow; the first receives a preceding result shifted left by two, and the last supplies the next result.

Execution stores that result shifted left by two at the doubled-selector base plus `0x24`, then reads and retains a word at the same base plus `0x74`.

F-opaque-06 receives, in order:

- The retained memory word.
- That word shifted left by one.
- The dependency result shifted left by five.
- The memory word masked to 31 bits and logically shifted right by two.

After four calls without represented arguments, the retained shifted result is stored at the **retained memory word plus `0x24`**. Execution then freshly reads a word at the **retained memory word plus `0x74`**, passing it to F-opaque-07. No call separates this store and read.

The first memory word remains the second base; it is not reread from the doubled-selector base. The final word argument is a new read.

### Final split results and endpoint

A subsequent split result’s high half selects a destination at four times that half plus `0x14`. The stored word is the full retained earlier result logically shifted right by three, not merely its previously stored byte.

The split result’s low half shifted left by two is retained and passed three times to a call, together with the high half shifted right by three. Another split result supplies low-half, high-half, repeated-low-half, and shifted-high-half arguments. Later calls precede an indexed `+0x14` store of the retained shifted low half.

Further selected writes use the retained word-derived base plus `1`: first a later result’s fourfold low byte, then its masked right-shift-by-twenty extraction after three calls and a fresh selector read.

Subsequent selected clears freshly read at `0x400` times that fourfold-result base plus `1`, with calls between clears. Final calls precede the invalid-instruction termination marker. No successful return is established.

## Side effects

No explicit bounds, null, alignment, or permission checks are represented. Accesses may target low absolute addresses or dynamically calculated locations.

Aliasing is unrestricted unless arithmetic excludes it. Stores may affect subsequent sources or overlapping globals. Calls and interrupt handling may change memory.

No allocation, release, ownership transfer, or borrowing rule is established. Address-like arguments do not establish valid storage or permission to retain or release it.

Earlier effects may remain visible after a fault or non-returning operation. No rollback or recovery is represented. Atomicity, idempotence, reentrancy, and thread safety are unknown.

## Dependencies

Only F-e03ae80f13ea has an authoritative identity mapping. These are opaque local reference IDs, not established external identities:

| ID | Represented role |
|---|---|
| F-opaque-01 | Opening call using inherited control-flow state |
| F-opaque-02 | Supplies the early retained word |
| F-opaque-03 | Receives that word |
| F-opaque-04 | Receives split result, stack-relative pointer, repeated low half |
| F-opaque-05 | Receives doubled selector, `0x98`, `0x260` |
| F-opaque-06 | Receives final retained-word transformations |
| F-opaque-07 | Receives the fresh word-derived-base `+0x74` input |
| F-opaque-08 | Receives fourfold result minus retained selector |
| F-opaque-09 | Supplies the retained word later stored at unscaled secondary value plus `0x14` |

Other invocation sites remain unresolved; distinct sites need not identify distinct functions. No dependency is assumed to preserve globals, reachable memory, secondary channels, or execution state, or to own or release memory. Interrupt `0xA8` has unresolved service meaning and continuation behavior.

## Acceptance examples

These are conditional static criteria, not runtime tests. Calls must return and relevant accesses must be permitted.

1. **Selector and freshness:** Selector `0xFE` selects address `0x10F`. If a subsequent fresh read returns `7` instead of `3`, its destination is `0x18`, not `0x14`.

2. **Widths:** A 30-bit mask and right shift by twenty applied to `0xFFFFFFFF` yields `0x3FF`; a byte store writes `0xFF`. A narrow store of `0x12345678` writes `0x5678` without changing the retained full word.

3. **Repeated writes:** An early result of `5` produces distinct shared-destination word writes of `20`, then `40`.

4. **Secondary relationships:** For represented secondary word `3`, the first store writes `0x000C0000` at `0x20`. A retained word later targets unscaled address `0x17`. The saved secondary copy subsequently produces contents `0x000C0000` at `0x00300014`, across the specified intervening calls.

5. **Retained high-byte source:** For index `2`, execution writes `8` at `0x34`, then reads the word at `0x1C`. If that read returns `0x7F123456`, both subsequent selector sources are `0x80`. If the later result is `0x00100003`, the selected bytes are `0x0C` and, after calls and a fresh read, `0x01`.

6. **Eight-times-index pairs:** For index `3`, earlier retained memory word `0x200`, and later result `0x123`, the first pair writes byte `0x18` at `0x201`, then word `0x48C` at `0x4C`. After calls, a split high half of `0x89ABCDEF` produces byte `0x18` at `0x124`, then that full high-half word at `0x4C`.

7. **Absolute `0x11`:** For retained index `0x13` and retained fourfold-original value `0x94`, the late pair writes `0x30` at `0x11`, then `0x94` at `0x13D`, before the next call.

8. **Late `+7`:** Retained quarter-masked value `0xFF` and bounded base `0x123` produce byte `0xFE` at `0x12A`. A following selector of `0x20` produces a separate byte `0x23` at `0x31`.

9. **Final retained versus fresh:** With doubled-selector base `0x40`, final result `5`, and word at `0xB4` equal to `0x1000`, execution stores `0x14` at `0x64`. F-opaque-06 receives `0x1000`, `0x2000`, `0xA0`, and `0x400`. After four calls, execution stores `0xA0` at `0x1024`, then freshly reads `0x1074` for F-opaque-07.

10. **Continuation limits:** A non-returning interrupt prevents any requirement for later global or memory effects. The arithmetic-collapse reads target address `1` conditionally, without implying success. Reaching the final marker does not establish a return value or successful completion.

## Uncertainties

The following remain **documented_only**:

- Executable validity, instruction semantics, routine boundaries, and calling convention.
- Input meaning and valid inherited environmental state.
- Dependency identities, signatures, preservation rules, and ownership effects.
- Stack-relative storage extent, initialization, lifetime, and retention permissions.
- Separately named global width, location, and overlap.
- Endianness, alignment, memory mappings, access side effects, and fault handling.
- Interrupt service meaning and return behavior.
- Behavior beyond the represented endpoint.

These unknowns do not erase established access widths, represented data dependencies, or ordering.

## Evidence

Established static evidence consists of the supplied representation’s declared widths, ordered calls and memory accesses, result-half relationships, arithmetic, interrupt, global assignment, warnings, and endpoint. Prior prose and reviewer feedback are not independent evidence.

The high-byte memory input, secondary-result relationships, and ordered eight-times-index byte/word pairs are directly supported by those represented accesses and retained-value relationships.

Arithmetic deductions are conditional on the stated 32-bit interpretation. Structured-storage intent is inference only. No validated executable instructions, dependency bodies, memory map, or calling-convention documentation were supplied.

**No runtime tests have been performed.**
