<!-- Trusted provenance: F-bcc0a6759e3b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bcc0a6759e3b

## Purpose

F-bcc0a6759e3b performs an ordered sequence of indirect calls and memory accesses, then enters an unconditional repeating call-and-write sequence.

**Established static behavior:** if all preceding calls return and all accesses complete, execution reaches a loop with no visible normal exit. Earlier writes are not rolled back if execution stops before that point.

No application-level purpose is established. Initialization or device programming is an **inferred intent**, not an acceptance requirement. Suspicious low-address accesses and repeated identical writes remain part of the represented behavior.

This contract describes the supplied static body. Unresolved behavior is marked **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use |
| Second | Opaque 32-bit value | No explicit use |
| Third | Pointer in a represented 32-bit address domain, pointing to a signed 16-bit quantity | Numeric address calculations and a direct 16-bit write |
| Fourth | Opaque 16-bit value | Early halfword stores |

The third input is not established as an array or owned buffer. Its numerical address is multiplied by two, 64, and 128 to form destinations; these are address scalings, not offsets from the original pointer. Its initial pointed-to contents are not explicitly read.

The first two inputs’ absence from visible expressions does not prove their irrelevance to an unresolved machine-level calling convention.

### Implicit inputs and results

The body also uses:

- An incoming 32-bit execution-state value, shifted left by four for the first call.
- An incoming signed 16-bit execution-state value, shifted left by five for early stores.
- Incoming control-flow-related state used to calculate the first call target.
- Primary, paired, and secondary register outputs from dependencies.

Consequently, the four positional inputs do not define a standalone callable API. The actual ABI and required incoming register state are **documented_only**.

There is no explicit result value. Normal return is absent from the visible terminal path. A dependency may instead trap, fail to return, or transfer control elsewhere; its behavior is unresolved.

### Global storage

The following supplied global labels identify distinct explicit access sequences. Their names do not establish hardware roles:

| Label | Explicit accesses in this body |
|---|---|
| `iRam0881b084` | Three early evaluations, consumed as 32-bit numeric address values |
| `_Reset` | Five zero assignments |
| `_NotUsed` | Two zero-valued assignments and three reads |
| `Reset_1` | Three reads |
| `_DAT_00000044` | Three reads, separate from a later calculated-address word read involving offset 68 |
| `_SupervisorCall` | One assignment from an unsigned result shifted right by 18 |

Global declarations are not supplied. Expression widths and consuming operations are known where explicit; storage widths and overlap relationships are not thereby fully established.

### Preconditions

Execution through any selected point requires executable indirect targets, readable and writable destinations of the represented widths, suitable implicit register state, and platform-defined access and address-arithmetic behavior.

There is no visible validation of null addresses, alignment, overflow, object bounds, dependency results, or address permissions.

## Behavior

### Widths and arithmetic

Direct accesses include unsigned byte reads, byte writes, 16-bit writes, and 32-bit reads and writes. Narrow writes retain the low eight or 16 bits of their value.

Some call results are represented as 64-bit quantities split into low and high 32-bit portions. This establishes separate uses of those portions, not necessarily a language-level 64-bit return convention.

Unsigned masks and logical right shifts establish bit selection. Signed left shifts, signed overflow, and pointer conversions do not establish portable wraparound semantics. Exact results outside defined arithmetic domains are **documented_only**. Bit-vector simplifications below are conditional on the stated 32-bit interpretation.

Endianness, unaligned-access support, device-memory semantics, and cross-processor ordering are unresolved.

### Entry calls and input-derived halfwords

Four indirect calls occur before the first direct write. The first receives twice the third input’s numerical address and the implicit 32-bit value shifted left by four. The third receives two arguments derived from twice that address. The second and fourth have no explicitly represented arguments.

Let the **entry address** denote the third input’s numerical address, the **entry halfword** the fourth input, and the **entry short** the implicit signed 16-bit value.

The subsequent uninterrupted halfword-write group has this order:

1. Entry halfword at twice the entry address.
2. Entry short shifted left by five, truncated to 16 bits, at the entry address.
3. Entry halfword at 128 times the entry address.
4. The same short-derived halfword at 64 times the entry address.
5. Three pairs, each writing the entry halfword at scale 128, then the low halfword of the entry address shifted left by seven at scale 64.
6. Four pairs, each writing zero at scale 128, then that address-derived halfword at scale 64.

Thus the scale-128 location receives four entry-halfword writes followed by four zero writes. Repetitions are distinct accesses, not merely a final-state requirement.

### Three-read global-derived halfword group

The next group explicitly evaluates `iRam0881b084` three times before its first store:

- The first value is saved for all four large-scale destinations.
- The second value supplies a saved destination at scale 32.
- The third value supplies the first destination, at scale 64.

Six zero-halfword stores follow, in order:

| Store | Destination source |
|---|---|
| First | Third evaluation, multiplied by 64 |
| Second | Second evaluation, multiplied by 32 |
| Third | First evaluation, multiplied by 1,048,576 |
| Fourth | First evaluation, multiplied by 524,288 |
| Fifth | First evaluation, multiplied by 1,048,576 |
| Sixth | First evaluation, multiplied by 524,288 |

No indirect calls intervene in this group. Nevertheless, replacing the three evaluations with one read is not justified without an equivalence guarantee. Read-sensitive storage, asynchronous changes, or alias effects may make separate evaluations observable.

### Five clear boundaries and halfword processing

The five explicit `_Reset` clears occur at distinct boundaries:

| Clear | Position and following behavior |
|---|---|
| First | Immediately after the six global-derived zero-halfword stores. Four calls follow: a four-zero-argument call, a call without explicit arguments, a two-zero-argument call, and another call without explicit arguments. |
| Second | After those four calls. Eight calls propagate results, including a result shifted left by eight, through later argument positions. |
| Third | After those eight calls, before the long paired-result-driven halfword phase. |
| Fourth | After that phase and its trailing halfword groups. Fourteen calls with zero-derived explicit arguments precede twelve zero-halfword stores at numerically zero destinations. |
| Fifth | Immediately after those twelve stores. Four calls then obtain an address for zero-halfword writes at twice that address and at the address itself. |

These are five separate zero assignments, not one persistent-zero invariant. Dependencies or overlapping accesses may modify the storage between assignments.

The long phase after the third clear derives addresses mainly from high 32-bit result portions shifted left by 16. Calls and halfword stores are interleaved. Recurring destinations include twice a derived address, the address itself, 256 times it, and the address plus its bits 14 through 23 interpreted as an unsigned displacement. Some stores add a dependency-derived displacement to the scale-256 destination.

Values include zero, truncated shifted addresses, and halfwords saved across calls. Under a 32-bit bit-vector interpretation, many address values shifted left by 16 have zero low halves; this does not remove their associated writes.

The trailing groups include a destination derived by masking an address to 24 bits and shifting right by eight, repeated doubled-address/address stores, and two repetitions of a zero pair at scales 8,388,608 and 4,194,304 of an address-derived value.

After the fifth clear’s initial returned-address pair, four further call sequences supply secondary-output addresses. The first three each produce two doubled-address/address zero pairs. The fourth produces one pair before the first `_NotUsed` assignment.

### Byte selection and scaled word updates

The later body repeatedly interleaves calls with byte-selected writes. A common destination is formed by reading one unsigned byte and adding 17 to that byte’s numerical value. Such destinations range from address 17 through 272 inclusive.

This is not a full-width pointer load. Selector-source addresses vary: they include calculated bases plus one, saved values multiplied by two or four plus one, and larger scaled expressions. Calls often separate a selector read from a later reread of the same source.

Some selected writes transfer the low byte of a word read elsewhere; others write zero or selected higher bits of a saved word. Many copy groups read a word at a calculated base plus four and a selector near a scaled subsequent base. Where a word read and selector read occur within one expression, their mutual evaluation order is not independently established.

Word writes commonly target a scaled numeric value plus 20, with scales including four, eight, 16, 512, and 4,096. Word reads include calculated addresses plus four or 20. These recurring offsets do not establish complete structures, arrays, or valid object boundaries.

Other explicit byte effects include paired writes at offsets 17 and one, a write of eight followed later by five at one saved base plus 17, and a low address-derived byte at a calculated address plus 28.

Record-like accesses later read 32-bit quantities at offsets zero and four and pass an address at offset 12 to a dependency. No complete record size or ownership follows.

### Global-access chronology during the later phase

The following sequence distinguishes fresh global reads from values retained across calls.

**First `_NotUsed` assignment and first `Reset_1` read.** After the fourth secondary-output halfword sequence, `_NotUsed` receives a value calculated from an explicitly zero calculation value; the assigned value is zero. The long byte-copy sequence follows. Within it, the first `Reset_1` read supplies a numeric base for a zero-byte write at offset 17. That value is also passed through subsequent call arguments before later byte-selection operations replace it. It is not established as an eight-bit selector.

**First `_NotUsed` read.** Later, after paired offset-17/offset-one byte writes and a result-derived word update, `_NotUsed` is read and saved. Calls then execute before a word store at a dependency-derived scale-four destination plus 20. That store uses the saved global value shifted left by five. It does not reread `_NotUsed` at the store.

**First two `_DAT_00000044` reads.** After further scaled word updates and selector operations, a word is read through a retained address and shifted left by ten. The retained base plus 17 receives byte value eight. The first `_DAT_00000044` read supplies an argument to the following call. Four further calls occur before byte value five is written at that same retained base plus 17. The next call obtains a fresh second `_DAT_00000044` value as an argument, followed by another four-call chain. The two reads must not be merged.

Further calls, word updates, byte writes, and record-like accesses intervene before the second `_NotUsed` assignment.

**Second `_NotUsed` assignment and second read.** `_NotUsed` is explicitly cleared again. Five calls follow, then a zero-word store at a returned value multiplied by four plus 20. Only afterward is `_NotUsed` read again and saved.

Five more calls intervene before the second `Reset_1` read. That fresh `Reset_1` value supplies the base for a byte store at offset 17 containing the low byte of the saved second `_NotUsed` value.

Further calls consume transformations of that saved `_NotUsed` value, including left shift by two and unsigned right shift by six.

**Third `Reset_1` read.** After those calls, `Reset_1` is read a third time and saved separately. Its base plus 17 receives the low byte of the saved second `_NotUsed` value shifted logically right by 22.

Five further calls precede a 32-bit read at 64 times the saved third `Reset_1` value. That word is then written at four times its own numeric value plus 20. The address calculation uses the retained third read, not a new `Reset_1` evaluation and not the earlier second read.

**Third `_NotUsed` read.** After that word update, a separate fresh `_NotUsed` read supplies a destination scaled by 33,554,432. Calls intervene before the previously obtained word is written at that saved destination plus 20. This third read does not reuse the second read that supplied the preceding byte operations.

**Third `_DAT_00000044` read.** Later selector writes and calls obtain another result. A 32-bit store at eight times that result plus 20 receives a fresh third `_DAT_00000044` value.

The result is also masked to its low 30 bits and shifted logically right by 20. Following another five calls, a separate 32-bit read occurs at that reduced value plus 68; its value is stored at a new dependency-derived scale-four destination plus 20. This calculated-address read is distinct from the three explicit `_DAT_00000044` reads, even if addresses happen to coincide.

**Final global assignment.** Later, an unsigned 32-bit dependency result shifted right by 18 is assigned to `_SupervisorCall`, before a call receiving that reduced value three times. The assigned numeric value ranges from zero through 16,383. A later independent result is reduced the same way. Shifting either reduced unsigned value right by 19 yields zero.

### Terminal repetition

Before the loop, further calls and word updates execute. A returned result shifted left by two is retained. The unsigned byte at numeric address one is read, and the low byte of the shifted result is written to the selected value plus 17.

Each loop iteration contains two five-call groups separated by a fresh selector read and byte store:

- The first group begins with arguments consisting of the current shifted result and the previously selected byte shifted left by 18.
- Address one is reread. The newly selected destination plus 17 receives the low byte of a retained unsigned value shifted right by 22.
- The second group begins with a result shifted left by two. Its final result supplies the next iteration’s shifted value.
- The retained value controlling the right-shifted byte store becomes zero.

The first iteration therefore uses the pre-loop retained value. Every later iteration explicitly stores zero, while still selecting its destination from a fresh read at address one.

No loop condition, normal return, progress counter, or visible exit exists.

## Side effects

Observable effects include every represented global access, repeated halfword store, selector-byte read, byte write, word access, and indirect call in its stated sequence.

A global clear does not guarantee a later zero read. A saved global value, however, is not implicitly refreshed by intervening calls. Unknown aliasing may cause direct writes to overlap globally labeled storage; this does not erase the explicit read boundaries.

No allocation, release, ownership transfer, or reference-retention operation is identifiable directly. Dependencies may perform such operations. Neither the third input nor dependency-derived addresses are established as owned memory.

There is no transactional rollback or visible graceful-error protocol. Thread safety, reentrancy, interrupt safety, atomicity, and memory barriers are **documented_only**.

## Dependencies

**F-indirect-01** is a documentation-only opaque identifier for the unresolved indirect dependency set. It does not assert that all call sites share a target.

Observed interactions include:

- Targets derived from incoming control-flow-related state or represented constants and offsets.
- Zero through four explicitly represented argument expressions.
- Results consumed as 32-bit values, paired 32-bit portions, and secondary outputs.
- Calls between global clears, global reads, selector reads, and stores using retained values.

Target identities, actual signatures, register preservation, global mutation, aliasing, ownership, allocation, release, retention, error signaling, and return behavior are **documented_only**. No dependency-preservation guarantee may be assumed to merge reads or replace saved values.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Early repetition.** With valid addresses and returning initial calls, the scale-128 entry destination receives four entry-halfword writes followed by four zero writes. Preserving only the final zero is insufficient.

2. **Three distinct early reads.** If the successive `iRam0881b084` evaluations yield one, two, and three, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. All three evaluations precede the first store.

3. **Saved first `_NotUsed` value.** If its first read yields three and a subsequent dependency changes the global to nine, the later shifted word store uses 96, provided the destination and arithmetic are valid.

4. **Separate late global reads.** If the second `_NotUsed` read yields 64 and the third yields two, the saved 64 supplies the intervening byte operations, while two supplies the later scale-33,554,432 destination. They are not interchangeable.

5. **Distinct late address bases.** If the second and third `Reset_1` reads yield different values, their offset-17 writes use those respective bases. The later scale-64 word read uses the saved third value despite further calls.

6. **Fresh fixed-global values.** If the three `_DAT_00000044` reads yield distinct values, the first two feed their respective calls and the third feeds the scale-eight word store. The later calculated-address read remains separate.

7. **Narrow selector.** A selector byte of 255 chooses destination 272. It does not select a pointer loaded from four bytes.

8. **Ordered state bytes.** Eight is written before the first fixed-global read and associated calls; five is written before the second read and associated calls. Final value five alone does not preserve this behavior.

9. **Unsigned reduction.** An all-ones 32-bit result shifted right by 18 yields 16,383; shifting that reduced value right by 19 yields zero.

10. **Terminal behavior.** If all loop operations complete, iteration two onward writes zero to freshly selected destinations and never returns normally. Inaccessible addresses have no established graceful handling.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, implicit inputs, and accuracy of the represented function boundary.
- Dependency identities, behavior, register preservation, and memory ownership.
- Global storage widths where declarations are absent, and all overlap relationships.
- Platform overflow, signed-shift, pointer-conversion, alignment, and endianness rules.
- Physical meanings and accessibility of low numeric addresses.
- Ordering between independent reads within a single compound expression.
- Behavior of omitted regions and possible dependency-driven control transfers.

These limitations do not make the explicit global-access counts, saved-value dependencies, or represented access sequence unknown.

## Evidence

The supplied static body establishes the visible input forms, access widths, five clear boundaries, three early global evaluations, later global-access chronology, retained-value uses, and unconditional terminal loop.

Supplied notices identify omitted regions and overlapping global symbols. They limit completeness and alias interpretation; they do not establish runtime behavior.

This contract derives from independent analysis of the supplied body, not reliance on the earlier draft or reviewer claims. No dependency bodies, external implementation, ABI specification, memory map, or execution trace were available. No runtime tests have been performed.
