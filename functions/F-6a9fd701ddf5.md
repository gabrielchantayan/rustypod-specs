<!-- Trusted provenance: F-6a9fd701ddf5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6a9fd701ddf5

## Purpose

F-6a9fd701ddf5 specifies an operation that interleaves indirect calls, width-specific memory accesses, retained-value transformations, and software interrupt `0xa8`.

No domain purpose is established. The supplied representation does not justify identifying the operation as initialization, serialization, allocation, device control, or cleanup.

This contract distinguishes:

- **Established static evidence:** represented access widths, argument dataflow, retained values, and ordering.
- **Inferred intent:** possible interpretations that are not requirements.
- **documented_only:** behavior unresolved by the available evidence.

All downstream behavior is conditional on execution reaching it. A dependency, invalid access, interrupt, or arithmetic operation with unresolved semantics may prevent further progress.

## Interface

### Inputs and completion

The represented interface has no explicit parameters and no declared result. Implicit inputs include:

- Incoming control-link state used to construct the first call destination.
- An incoming address-like value used for a word read at displacement `0x14`.
- An incoming unsigned 32-bit payload.
- Memory at calculated addresses.
- Primary, paired, and secondary dependency-result channels.

The calling convention, valid entry state, required frame, and preserved machine state are **documented_only**.

No normal return is represented. The visible path ends at an unsupported-instruction boundary. No return value, successful completion status, restoration guarantee, or rollback is established.

### Widths and arithmetic

| Item | Established treatment |
|---|---|
| Selector | Unsigned 8-bit read, widened before address arithmetic |
| Byte store | Low 8 bits of the supplied value |
| Halfword store | Low 16 bits |
| Word read or store | 32 bits |
| Paired result | 64-bit representation divided into low and high 32-bit components |
| Unsigned 32-bit arithmetic | Low 32 bits retained; right shifts are logical |

Signed multiplication and signed left shifts require separate qualification. Assignment into unsigned storage does not make an earlier signed operation unsigned. Conversely, an unsigned calculation assigned to signed storage may require an out-of-range conversion before later signed arithmetic.

Signed overflow, invalid signed shifts, and out-of-range unsigned-to-signed conversions are **documented_only**. This contract does not impose universal wrapping semantics on signed address calculations.

Byte order, alignment, atomicity, address mappings, and the memory-observation model are unresolved.

### Memory and layout requirements

For uninterrupted execution, every reached access must be valid for its width and direction, and every reached call destination must support execution. No represented validation establishes these conditions.

A recurring selector update reads a byte at a source base plus `1`, then writes a byte at the selector’s numeric value plus `0x11`. These destinations range from `0x11` through `0x110`, inclusive. The selector is not a full-width pointer.

Displacements describe accesses, not validated fields of an established object:

| Displacement | Uses |
|---|---|
| `1` | Selector reads and byte writes |
| `4` | Word reads feeding later addresses |
| `7`, `0x0d`, `0x0f`, `0x11` | Byte writes |
| `0x14` | Word accesses and one halfword store |
| `0x24`, `0x34`, `0x68` | Word stores |
| `0x74` | Word reads feeding byte stores, calls, and later addresses |

Literal low addresses remain literal addresses, not offsets into an unstated allocation.

## Behavior

### Ordering and retention

The supplied representation shows one long path without explicit loops or conditional branches. This does not establish complete control flow or restrict dependency internals.

Repeated reads and consecutive stores remain distinct observations. Calls are ordering boundaries across which memory, globals, executable contents, and secondary channels are not assumed preserved. A value explicitly captured before calls remains distinct from a channel observed afterward.

### Initial capture and early propagation

Three indirect calls precede the first direct store. The third supplies a signed 32-bit result. The incoming payload is stored as a word at sixteen times that result plus `0x14`.

Only afterward is the word at the incoming address-like value plus `0x14` read and retained as the **initial word**. The preceding store can affect this read through overlap; the preceding calls can also affect the input memory.

Four times the initial word supplies the **early selector base**, with conversion into signed storage requiring qualification. A later signed dependency result selects a word destination at four times that result plus `0x14`; it receives the incoming payload logically shifted right by nine.

An **early unsigned result** supplies two selector-based byte updates from the early selector base:

- Its unsigned left shift by two supplies the first byte.
- Its value masked with `0x3fffffff`, then logically shifted right by twenty, supplies the later byte.

Calls separate the updates, and each requires its own selector read.

The early unsigned result is also shifted left by five at unsigned width, masked with `0x3fffffff`, and logically shifted right by seven. This **early reduced value** is stored at four times itself plus `0x14`, then copied after calls to another dependency-selected word destination.

The initial word masked with `0x3fffffff` and shifted right by seven supplies three equal explicit arguments to an intervening call.

A later signed result supplies a fourfold value, stored at sixteen times the unscaled result plus `0x14`. A following call receives the result shifted left by six and two copies of the fourfold value.

Another unsigned result selects a word destination receiving that earlier fourfold value masked with `0x3fffffff` and shifted right by twenty. It also supplies selector-based bytes from its doubled masked value and, later, its masked logical right shift by twenty-one. The latter selector is retained for a later call argument shifted right by one.

### Zero updates, captured destination base, and paired results

A signed result shifted left by two and the retained selector shifted right by one are passed together to a dependency. The next no-explicit-argument call returns an unsigned result retained as the **destination seed**.

The destination seed has two later address roles:

- Its logical right shift by nine, plus `0x34`, selects the first consecutive-write destination.
- Four times that right-shifted value, plus `0x14`, selects the later halfword destination.

Neither address is derived from the initial word. Because the destination seed is unsigned, its right shift by nine is at most `0x007fffff`; multiplying that reduced value by four remains within the positive signed 32-bit range.

After the destination seed is captured and forwarded through a call, another no-explicit-argument call precedes a selector-based zero store. Its selector source is an earlier unsigned result masked with `0x3fffffff` and shifted right by eight, plus `1`. After further calls, a fresh selector read from the same source supplies a second zero store.

The no-explicit-argument call immediately before the first zero store resolves numerically to `0x0882e8d5`. A later call receiving a secondary signed channel shifted left by four resolves to the same destination. This establishes destination sharing, not compatible signatures or stable behavior.

Paired results are separated into low and high 32-bit components and forwarded. Some low components undergo signed shifts. One call receives a low component, its associated high component, a local-frame address, and another copy of the low component.

After calls, that low component is stored through a secondary-channel-selected word destination, then through another dependency-selected word destination. The local storage’s extent, initialization, access permissions, and retention lifetime are **documented_only**.

### Consecutive stores, halfword narrowing, and sixteenfold propagation

A later unsigned result supplies fourfold and eightfold values. At the first consecutive-write destination—destination seed logically shifted right by nine, plus `0x34`—the operation stores the fourfold value, then the eightfold value. These unsigned calculations are assigned to signed storage before use; out-of-range conversion remains qualified.

After calls, the eightfold value supplies another base. At that base plus `0x34`, a new signed result shifted left by two is stored twice consecutively. No call intervenes within either consecutive-write pair.

Further calls and selector updates use the later unsigned result masked with `0x1fffffff`, followed by a zero update.

A dependency then supplies a retained 32-bit word. Its low 16 bits are stored at four times the destination seed’s logical right shift by nine, plus `0x14`. The retained word is passed to a dependency; the following signed result selects a full-word copy destination at four times that result plus `0x14`.

That destination-selecting signed result is also retained as the **halfword-copy selector**. After the full-word copy:

- A call receives the halfword-copy selector shifted left by four.
- Four further calls occur; the last supplies another signed result.
- A word at four times this new signed result plus `0x14` receives the retained halfword-copy selector shifted left by four.

This payload is sixteenfold, not the fourfold payload used in neighboring blocks. Its signed shift, the destination’s signed multiplication by four, and the signed displacement addition require their respective representability conditions.

### Repeated fourfold stores and selector-associated fields

Several later blocks store a signed result’s fourfold value at sixteen times its unscaled result plus `0x14`, then copy the retained fourfold value elsewhere after calls.

A retained signed result multiplied by `0x80000` supplies a selector-source base. This is not established as unsigned wrapping multiplication.

Retained selectors also supply word addresses and values:

- Selector plus `0x68` receives the widened selector.
- Four times the selector plus `0x14` receives the selector or another retained value.
- After calls, one such destination receives the retained selector logically shifted right by two.

Other blocks store a calculated base at its own displacement `0x24`, and a selector shifted left by three at displacement `0x14`. A reduced unsigned result later receives itself at displacement `0x24` and another retained value at displacement `0x14`.

### Secondary-channel stores and retained scaled value

A secondary unsigned channel supplies a word store of itself shifted left by eighteen at four times its value plus `0x14`. Its value is separately captured as the **retained secondary value**.

A call follows, then another call returns a retained word result. That word and the retained secondary value logically shifted right by two are passed to a dependency. Four further calls occur, the last supplying a signed result.

The retained word result is then stored at the secondary unsigned channel’s **currently represented unscaled value plus `0x14`**. This is a distinct direct effect:

- It does not use four times the channel.
- It is not one of the later scaled stores.
- Its payload is the retained word result, not the eighteen-bit-shifted value.
- Its address uses the channel present at this store, not necessarily the retained secondary value.

A call receiving the last signed result shifted left by two follows this store. Four further calls precede the next scaled store.

The retained secondary value, not a fresh channel observation, is then multiplied by `0x40000`. The unsigned product is assigned to signed storage. It is stored as a word at the retained secondary value multiplied by `0x100000`, plus `0x14`; that destination calculation is unsigned. After additional calls, the retained product is copied to another dependency-selected word destination.

### Interrupt and word-to-byte captures

A signed dependency result shifted left by two is assigned to unsigned storage immediately before software interrupt `0xa8`. The interrupt’s service, effects, and resumption behavior are **documented_only**.

If execution resumes, selector-based zero updates and calls continue. An unresolved global storage location is assigned zero; its width and overlapping-storage relationships are unknown.

Two subsequent word-to-byte patterns differ:

- One reads a word at a fourfold dependency-derived base plus `0x74`, writes its low byte at base plus `1`, then reads the word again for a call.
- Another reads a word once at a different fourfold base plus `0x74`, retains it, writes its low byte at base plus `1`, and later copies the retained full word through a secondary-channel-selected destination.

The first requires a second read. The second propagates a captured value.

### Ordered store/read and nineteen-bit-derived sources

A later signed result supplies a fourfold base. The operation stores that fourfold value at sixteen times the unscaled result plus `0x14`, then immediately reads an unsigned word at the fourfold base plus `0x14`, without an intervening call.

The read word’s logical right shift by twenty-four supplies the **top-byte source base**. Store and read remain separate observations, including when they overlap. With an unscaled result of zero, both addresses equal `0x14`.

After calls, the fourfold value is copied elsewhere. A new unsigned result supplies two byte updates through separately read selectors at top-byte source base plus `1`: its fourfold low byte, then its masked right shift by twenty.

An earlier retained signed result shifted left by nineteen supplies the **nineteen-bit value**, assigned to unsigned storage. Nonnegative inputs through `4095` have representable signed results; behavior outside established signed-shift conditions remains **documented_only**.

A later unsigned result supplies a byte stored first at nineteen-bit value plus `0x0f`, then through a selector read at nineteen-bit value multiplied by `0x400`, plus `1`. After calls, that selector source is reread for another transformed-byte update.

Masking the nineteen-bit value with `0x003fffff` and shifting left by eight yields the **reduced source value**. Where the initial signed shift is established, only bits 27–29 can remain set. Its unsigned products with `0x80000` and `0x100000` are therefore zero, making associated selector-source addresses numeric address `1`.

This reduction does not establish that address `1` is readable or eliminate repeated reads. Further calls separate zero updates and word-to-byte copies.

### Displacement-4 read chains

A retained signed dependency result supplies a word read at displacement `4`. The captured unsigned **link word** supplies a selector read at link word plus `1`, followed by a zero byte store.

After calls, the retained link word—not a reread—is shifted right by two. A selector read at that reduced value plus `1` is retained and supplies another zero update.

Separately, a signed result shifted left by two supplies the **shifted read base**. After calls, these accesses occur in order without an intervening call:

1. A word read at shifted read base plus `4`.
2. A word read at retained selector plus `0x74`.
3. A byte store of the second word’s low byte at selector plus `1`.

The first captured word is retained independently and later shifted right by twenty-two. The second supplies call arguments directly and shifted right by two.

Another word-to-byte capture is propagated through a secondary-channel-selected destination. The reduced first word supplies masked call arguments and a word payload shifted left by twenty-three.

### Terminal masks, retained payload, and scaling

A later unsigned result supplies a fourfold value stored at sixteen times the original result plus `0x14`. Retain this fourfold payload as the **terminal fourfold payload**. The original result masked with `0x3fffffff` is the **first terminal mask**; its logical right shift by two is the **quarter-mask**.

After calls, the first terminal mask is copied elsewhere. The signed result selecting that destination is retained and later multiplied by eight and sixteen. These signed calculations supply byte stores and displacement-`0x34` word destinations.

A different unsigned dependency result supplies a fourfold word store at the eightfold base plus `0x34`. This different result masked with `0x3fffffff` is the **second terminal mask**. A later paired result’s high component replaces the word at the eightfold base plus `0x34`.

Further byte stores use the second terminal mask’s right-shifted address and the sixteenfold base plus `0x0d`. Another block explicitly stores a byte at numeric address `0x11` and repeats the byte store at the sixteenfold base plus `0x0d`.

After more calls, an unsigned **terminal scaling result** is returned. Before transforming it, two direct stores occur without an intervening call:

- A word at second terminal mask plus `0x14` receives the earlier terminal fourfold payload.
- A byte at second terminal mask plus `0x0d` receives the low eight bits of the second terminal mask doubled at unsigned 32-bit width.

The second terminal mask is not the first terminal mask and does not originate from the terminal scaling result.

The terminal scaling result then supplies a thirty-twofold base, a word value shifted left by seven, and a **small terminal base** formed by masking with `0x07ffffff` and shifting right by seventeen. The first two unsigned expressions are assigned to signed storage.

After calls, the word value is stored at thirty-twofold base plus `0x14`, followed by a byte from a later signed result shifted left by two at base plus `0x0d`.

After another call sequence, small terminal base plus `7` receives the low byte of the unsigned doubled quarter-mask. This precedes a selector read at thirty-twofold base plus `1` and a byte update containing the small terminal base.

### Shared late payload and final updates

A later unsigned **late payload** is captured and forwarded. After calls, a selector at thirty-twofold base plus `1` is retained and used for a zero update.

Following further calls:

- The low byte of late payload shifted right by three is stored at thirty-twofold base plus `0x0d`.
- The retained selector is stored at numeric address `0x0d`.
- A call receives twice the selector, `0x98`, and `0x260`.

Additional calls include a secondary unsigned channel shifted right by three. A later byte store copies the same retained late-payload byte to twice the selector plus `0x0d`, followed by byte `0xc0` at numeric address `0x0d`.

After calls, a signed result shifted left by two is stored at twice the selector plus `0x24`. A word read at twice the selector plus `0x74` supplies the **late read base**. After more calls, the earlier signed result shifted left by five is stored at late read base plus `0x24`; a word at base plus `0x74` is then read for a call.

A paired result’s high component selects a destination receiving the full late payload shifted right by three. This word is not narrowed to the earlier propagated byte.

Further paired-result forwarding and word propagation precede an unsigned **final update result**. Its unsigned left shift by two is assigned to signed storage as the **final fourfold value**.

Separate selector reads at late read base plus `1`, with calls between them, supply the fourfold-byte update and the masked-right-shift update.

The final two zero updates each read a selector at final fourfold value multiplied by `0x400`, plus `1`. Calls separate these reads. This multiplication uses retained signed storage; unconditional unsigned wrapping or address collapse is not established.

Further indirect calls lead to the unsupported-instruction boundary.

## Side effects

Established direct effects include byte, halfword, and word stores; address-dependent reads; interrupt `0xa8`; and a zero assignment to unresolved global storage.

No allocation, release, ownership transfer, or borrowing contract is identified. Passing a local-frame address does not establish permission to retain it or responsibility for releasing memory.

Dependencies may alter reachable state. No preservation guarantee is inferred from missing explicit arguments or ignored results.

No visible error-result protocol or transaction boundary exists. Earlier effects are not specified to be undone if execution later faults or fails to resume. Fault delivery and precise partial-effect guarantees are **documented_only**.

## Dependencies

F-6a9fd701ddf5 is the only established opaque function identity. Other indirect dependency identities and bodies are **documented_only**; no additional IDs are invented.

Represented interfaces include no-explicit-argument calls, ignored results, signed and unsigned word results, paired results, secondary channels, repeated arguments, constants, and a local-frame address.

Two call expressions resolve to numerical destination `0x0882e8d5`. Equal destinations do not establish unchanged executable contents, identical contracts, or recursion into F-6a9fd701ddf5.

## Acceptance examples

These are conditional static consequences, not executed tests. Each assumes execution reaches the relevant accesses and that the stated arithmetic and memory conditions hold.

1. **Early narrowing:** early unsigned result `0x12345678` and selector `0x20` produce byte `0xe0` at `0x31`. The later masked-right-shift update produces byte `0x23` if its fresh selector is also `0x20`.

2. **Selector range:** selector `0xff` selects byte destination `0x110`.

3. **Shared destination seed:** destination seed `0x1200` gives reduced base `9`. If the later unsigned value is `3`, successive words `12` and `24` are stored at `0x3d`. The later halfword destination is `0x38`.

4. **Sixteenfold propagation:** halfword-copy selector `3` and later signed destination result `5` produce word `48` at `0x28`, after the intervening calls. This is not payload `12`.

5. **Unscaled secondary destination:** if the retained secondary value is `2`, the eighteen-bit store writes `0x00080000` at `0x1c`. If the later secondary channel is `7`, the retained word result is instead copied to `0x1b`. No channel-preservation assumption equates these destinations.

6. **Ordered overlapping capture:** an unscaled signed result of zero causes a zero word store at `0x14`, then a word read there without an intervening call. Under ordinary coherent-memory assumptions, the top-byte source base is zero.

7. **Retained link word:** captured link word `0x100` gives selector-source addresses `0x101` and, after calls, `0x41`. The original word location is not reread.

8. **Conditional reduction:** signed input `1` shifted left by nineteen gives `0x00080000`; the reduced source value is `0x08000000`. Its specified unsigned products are zero. Input `4096` does not establish the same reasoning because the initial signed shift exceeds the positive signed range.

9. **Distinct terminal masks:** first terminal mask `0x24` gives quarter-mask `9`. Independently, second terminal mask `0x85` selects word destination `0x99` for the terminal fourfold payload and byte destination `0x92` for byte `0x0a`.

10. **Displacement-7 payload:** quarter-mask `9` and terminal scaling result `0x00060000` give small terminal base `3`; address `10` receives byte `18`.

11. **Shared late payload:** late payload `0x12345678` supplies word `0x02468acf`; earlier byte stores receive `0xcf`.

12. **Final source and interruption:** final update result `3` gives final selector-source address `0x3001`, with separate reads for both zero updates. If interrupt `0xa8` never resumes, none of these later accesses is required.

## Uncertainties

The following remain **documented_only**: domain purpose; complete control flow; calling convention; dependency identities, termination, and effects; secondary-channel production and persistence; problematic signed arithmetic and conversions; byte order, alignment, mappings, atomicity, and observation rules; global-store width; local-frame extent and retention permissions; interrupt semantics; and terminal-boundary interpretation.

Scaling and masking may suggest encoded metadata, but that is inferred intent only. These uncertainties do not erase established widths, retained-value distinctions, or represented access ordering.

## Evidence

This contract derives from the supplied static representation. Prior prose and reviewer assertions are not independent evidence.

The representation establishes the destination seed’s shared address roles; the halfword/full-word/sixteenfold propagation sequence; the distinct unscaled secondary-channel store between call sequences; and the two stores using the second terminal mask before transformation of the terminal scaling result.

It also establishes the ordered overlapping-store/read possibility, displacement-4 read chains, displacement-7 byte store, shared late-payload byte and word propagation, and final signed selector-source multiplication.

Warnings concerning problematic instruction data, overlapping global storage, and truncated terminal flow limit completeness. Underlying implementation bytes and dependency bodies have not been independently examined. No runtime tests have been performed.
