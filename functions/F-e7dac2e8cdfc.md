<!-- Trusted provenance: F-e7dac2e8cdfc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e7dac2e8cdfc

## Purpose

F-e7dac2e8cdfc performs a finite sequence of indirect calls, shared-state observations, and memory writes, followed by an unconditional loop. Its observable results are those calls and accesses, together with effects of unresolved dependencies. No normal return is visible.

**Established static evidence:** The supplied representation includes explicit 8-bit, 16-bit, and 32-bit dereferences; symbolic shared-state accesses whose storage widths are not declared; numerically transformed addresses; and a terminal loop without a visible exit.

**Inferred intent:** Some access groups resemble initialization, clearing, or transient state updates. No application-level purpose, device model, or conventional object layout is established. “Reset-like” below describes repeated zero assignments, not proven reset functionality.

This contract describes represented behavior, not successful execution in an ordinary protected process. Reaching later phases requires all preceding accesses to succeed and all preceding calls to return.

## Interface

### Explicit inputs

| Input | Represented width | Visible role |
|---|---:|---|
| First argument | 32 bits | No explicit body use. |
| Second argument | 32 bits | No explicit body use. |
| Third argument | 32-bit address representation | Halfword destination, numeric address basis, and call-argument source. |
| Fourth argument | 16 bits | Initial halfword-store value. |

Let **P** denote the numeric third-argument address and **V** the fourth argument’s 16-bit pattern.

P is not established as an array or structure pointer. Twice P, 64 times P, and 128 times P are numeric address transformations, not offsets within a known allocation. No capacity, length, ownership flag, or callback descriptor is supplied.

### Additional entry state

Observable behavior also depends on:

- A hidden 32-bit entry value, shifted left by four for the first call.
- A hidden signed 16-bit entry value, shifted left by five for initial stores.
- Entry continuation state that contributes to the first indirect target.
- Shared-state values observed during execution.
- Call-produced register values, including values not represented as ordinary returns.

The four explicit arguments do not determine the complete trace.

### Outputs and preconditions

There is no represented return value. If every reached dependency returns and every access succeeds, execution continues indefinitely.

Progress requires valid indirect targets, compatible calling conventions, accessible destinations and sources of the required widths, and an environment supporting the represented address calculations. There are no visible null, alignment, range, or termination checks.

## Behavior

### Widths, arithmetic, and observation boundaries

Explicit byte, halfword, and word accesses transfer 8, 16, and 32 bits respectively. Narrow stores retain the low destination-width bits. Explicit selector-byte reads produce unsigned values from zero through `0xFF`.

**A 32-bit working value does not establish a 32-bit storage read.** This distinction applies to undeclared symbolic shared quantities, including the three clearing snapshots and the three symbolic observations associated with `0x44`.

Some call results are represented as 64-bit containers with independently consumed low and high 32-bit halves. This establishes data-flow uses, not a verified wide-return calling convention.

Unsigned right shifts are logical. The masks `0x00FFFFFF` and `0x3FFFFFFF` retain 24 and 30 bits.

**documented_only:** Signed overflow, signed left shifts, pointer-to-integer conversion, address wrapping, alignment, and byte order are unresolved. Conditional arithmetic deductions below assume 32-bit bit-vector operations that discard bits above bit 31.

The ordering below preserves represented access and call boundaries. It does not establish atomicity, barriers, or a complete machine-level order between independent operands of one expression.

### Initial calls and halfword propagation

Four calls precede the first explicit store:

1. A call receiving twice P and the hidden 32-bit entry value shifted left by four.
2. A call without represented explicit arguments.
3. A call receiving twice P in both represented argument positions.
4. Another call without represented explicit arguments.

The first target depends on entry continuation state; subsequent targets are derived from embedded values. Unused results do not make these calls dispensable.

Let **S** be the low 16 bits of the hidden signed entry value shifted left by five. The initial halfword writes are:

- V at twice P.
- S at P.
- Eight ordered pairs, each writing at 128 times P before writing at 64 times P.

| Pair | Value at 128 times P | Value at 64 times P |
|---:|---|---|
| 1 | V | S |
| 2–4 | V | Low 16 bits of P shifted left by seven |
| 5–8 | Zero | Low 16 bits of P shifted left by seven |

Repeated writes remain separate events. Destinations may alias or overlap.

### Three width-unresolved snapshots and six halfword clears

The next region makes three separate observations of the same symbolic shared quantity. Its declaration is absent, so **the underlying storage-read width is unresolved**. Conversion and subsequent address arithmetic use 32-bit working values.

All three observations precede the six clearing stores:

- The **earliest capture** supplies the four largest-scale destinations.
- The **middle observation** captures an address scaled by 32.
- The **latest observation** supplies the first destination, scaled by 64.

The ordered halfword zero stores target:

| Store | Numeric destination |
|---:|---|
| 1 | Latest observation × 64 |
| 2 | Middle observation × 32 |
| 3 | Earliest capture × 1,048,576 |
| 4 | Earliest capture × 524,288 |
| 5 | Earliest capture × 1,048,576 |
| 6 | Earliest capture × 524,288 |

No indirect call intervenes in this region. That does not establish identical observations: external mutation, access-sensitive memory, and representation fidelity remain unresolved.

The middle-derived address and earliest capture remain retained across the stores. They are not fresh reads at their later use sites.

### Five reset-like zero assignments

A reset-like symbolic shared location receives five explicit zero assignments. Its storage width and overlap relationships are unresolved.

| Assignment | Position |
|---:|---|
| 1 | Immediately after the six halfword clears. Four calls precede assignment 2. |
| 2 | Before a four-zero-argument call. Eight calls precede assignment 3; later arguments include a result shifted left by eight and reused results. |
| 3 | Before the extensive paired-result and derived-halfword region. |
| 4 | After that region’s final scaled halfword clears, before the zero-derived-address region. |
| 5 | After fourteen calls and twelve halfword zero stores following assignment 4. |

All twelve stores between assignments 4 and 5 calculate numeric address zero in the represented data flow. They are unguarded and remain twelve events, not one effective write.

After assignment 5:

- Four calls produce a halfword-address basis.
- Halfword zero stores target twice that basis, then the basis itself.
- Four further groups each contain two calls followed by stores through call-produced register values.
- The first three groups each perform four halfword zero stores, alternating doubled and undoubled destinations; the final group performs two.

The five symbolic assignments cannot be merged. Calls and potentially aliasing accesses separate them.

### Derived halfword and byte/word access forms

Between assignments 3 and 4, call-produced high 32-bit halves shifted left by 16 supply several halfword-address bases. Observable destination forms include:

- Twice a basis and the basis itself.
- A basis plus its low 24 bits shifted right by 14.
- A basis scaled by 256, with or without an added call result.
- A basis formed from masked and shifted portions of another basis.
- Repeated destinations scaled by `0x800000` and `0x400000`.

Stored halfwords include zero, narrowed shifted bases, narrowed call results, and values retained from preceding groups. Calls separate some address capture and later use. Neither a common allocation nor a common structure type is established.

The subsequent finite prefix includes a long sequence of byte-selected writes and word accesses:

- Explicit unsigned-byte reads select byte destinations by adding `0x11`.
- Some selector reads use a previous selector scaled by two or four, then offset by one.
- Other selector addresses use derived bases scaled by `0x400`, `0x800`, or larger factors, then offset by one.
- Explicit 32-bit values are narrowed into selected byte stores; later selected stores often write zero.
- Explicit word stores use scaled bases plus `0x14`, with different scales and value provenance.
- Some record-like accesses read words at a captured base and base plus four, then pass base plus twelve to a call.
- Some paired byte stores write at a basis plus `0x11`, then at that basis plus one.
- A later byte store targets a scaled basis plus `0x1C`.

These are access forms, not evidence of one object layout. An explicit selector byte plus `0x11` ranges from `0x11` through `0x110`; a width-unresolved symbolic selector has no established byte-sized bound.

### Two assignments and three observations of another shared location

A second symbolic shared location has two zero assignments and three later observations. Its storage access widths are unresolved; its captured uses are represented as 32-bit arithmetic.

**Early assignment:** After the halfword groups following reset-like assignment 5, a value derived from an explicitly zero quantity is assigned. The assigned value is zero. The long byte-write region follows.

**First observation:** After paired byte-field writes and a word store based on a call-produced high half, this location is captured into a 32-bit working value. Across intervening calls, that capture supplies a word store with value equal to the capture shifted left by five. The destination is four times a later call result plus `0x14`. There is no implicit reread at the store.

**Late assignment:** Much later, following another record-like and byte-write sequence, the location is explicitly assigned zero again.

**Second observation:** Five calls follow the late assignment. A word zero is stored at four times a call result plus `0x14`, then the shared location is freshly observed. Its unsigned 32-bit capture supplies later byte values and arguments, including left shift by two and right shifts by six and 22.

**Third observation:** After the later selector sequence and a derived word store described below, the location is observed again. Its fresh value, multiplied by `0x02000000`, captures a destination basis. Five calls later, a word is stored at that basis plus `0x14`.

The observations after the late zero assignment need not yield zero. Calls or aliased writes may change storage before either observation. Conversely, later use of a retained capture does not itself access the shared location again.

### Three observations of the reset-selector shared location

A third symbolic shared location supplies three selector observations. Its declaration is absent; neither storage width nor an unsigned-byte range is established.

1. **Earlier observation:** A captured value selects a byte zero store at capture plus `0x11`. Calls reuse the capture. A later explicit byte read at twice the capture plus one supplies a new selector; that byte read is not another symbolic shared observation.
2. **Later observation:** After the second observation of the preceding shared location and five intervening calls, a fresh symbolic selector supplies the destination plus `0x11`. The stored byte is the low byte of the preceding shared capture.
3. **Final observation:** Nine calls follow that selected store. A fresh selector capture supplies another destination plus `0x11`; the byte value is the low byte of the preceding shared capture shifted logically right by 22.

Five calls after the final selector observation, an explicit 32-bit word is read at 64 times that selector capture. The word supplies both the value and destination basis of a word store at four times itself plus `0x14`.

The third observation of the preceding shared location follows this store. Later calculations retain the final selector capture rather than rereading its symbolic source.

### Three width-unresolved `0x44` observations and one explicit word read

There are three separate observations of the symbolic location associated with numeric address `0x44`. **Its declaration is absent, so none is established as a 32-bit storage read.**

- **First observation:** Supplies the second argument of a call. Before this call, an explicit word has been read from a derived basis and shifted left by ten, and byte value 8 has been stored at that basis plus `0x11`.
- **Second observation:** Four further calls follow the first call. Byte value 5 is then stored at the same basis plus `0x11`, before this fresh symbolic observation supplies the next call’s second argument.
- **Third observation:** Much later, after the late shared-state sequence, a fresh symbolic observation supplies a value stored through an explicitly 32-bit destination at eight times a current unsigned call result plus `0x14`.

Argument passing does not establish the first two read widths. The explicit 32-bit destination of the third does not establish its source storage width or the source-to-destination extension semantics.

After the third observation and store, the current unsigned call result is masked to 30 bits and shifted right by 20. Five calls intervene before an **explicit 32-bit read** at this derived offset plus `0x44`. That word is copied to four times a later call result plus `0x14`.

The derived offset ranges from zero through `0x3FF`. Its address may therefore equal `0x44`, but this remains a separate, later access with an explicitly established 32-bit width. It must not be merged with any symbolic observation.

### Late shared assignment and terminal loop

A later unsigned call result shifted right by 18 is assigned to another symbolic shared destination. The working value ranges from zero through `0x3FFF`; destination storage width is unresolved.

This capture participates in subsequent calls. Shifting it right by another 19 yields zero under 32-bit unsigned semantics. A separate later result undergoes the same right shifts; it is not the same capture.

Further explicit word stores precede the loop. Immediately before loop entry:

- A call-derived 32-bit result is shifted left by two to form the initial current quantity.
- An unsigned byte is read from numeric address one.
- The current quantity’s low byte is stored at that selector plus `0x11`.
- The initial current quantity is also retained separately.

Every loop iteration contains, in order:

1. Five calls; the first receives the current quantity and the previously observed selector byte shifted left by 18.
2. A fresh unsigned-byte read from address one.
3. A byte store at the fresh selector plus `0x11`.
4. Five more calls.
5. Refresh of the current quantity from the final result shifted left by two.

The first iteration’s selected store receives the low byte of the separately retained initial quantity shifted logically right by 22. That retained quantity is then replaced with zero. Corresponding stores in every subsequent iteration write zero, while their selectors remain freshly read.

No break, normal return, or iteration bound is visible.

## Side effects

Explicit side effects include byte, halfword, and word writes; width-unresolved symbolic accesses; repeated writes; and access to low numeric addresses.

Address-zero stores and address-one reads can prevent progression where those addresses are invalid. There is no visible validation, rollback, recovery branch, or error return. Fault behavior belongs to the execution environment.

Calls separate many observations and writes. No atomicity, synchronization, reentrancy, or shared-state preservation guarantee is established.

No allocation, release, ownership transfer, or restoration obligation is established for explicit arguments or derived addresses. Unknown callees may retain, mutate, invalidate, allocate, or release memory; none of those possibilities may be assumed absent.

## Dependencies

F-e7dac2e8cdfc is the only supplied opaque function identity. No opaque identities are available for its indirect dependencies.

**documented_only:** Dependency identities, complete signatures, calling conventions, ownership contracts, shared-state effects, and termination properties remain unresolved. This contract does not invent identities or equate calls merely because target calculations use matching displacements.

Calls without represented explicit arguments are not proven to have argument-free machine interfaces. Unknown dependencies must not be assumed to preserve globals, pointed-to memory, or unspecified register state.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Initial propagation:** If calls return and stores succeed, V = `0xBEEF` is written at twice P and at 128 times P in pairs 1–4. Pairs 5–8 write zero at that latter destination.

2. **Halfword narrowing:** Under 32-bit shifts, P = `0x200` shifted left by seven produces `0x10000`; the corresponding halfword-store value is zero.

3. **Distinct clearing observations:** If the three width-unresolved observations convert to working values 1, 2, and 3 in temporal order, the six halfword destinations are `0xC0`, `0x40`, `0x100000`, `0x80000`, `0x100000`, and `0x80000`. This example does not require or establish 32-bit source reads.

4. **Mutation after zero assignment:** If a dependency changes the second shared location before its second observation, that capture reflects the changed value. A further change before its third observation can independently change the destination basis.

5. **Fresh symbolic selector:** Later and final selector captures of `0x20` and `0x30` select byte destinations `0x31` and `0x41`. The subsequent explicit word read uses 64 times `0x30`.

6. **Independent `0x44` observations:** If the three symbolic observations yield different values, each consumer uses its corresponding observation with the applicable unresolved conversion semantics. Their storage widths remain unknown. The later derived-offset access is separately 32-bit, even when its offset is zero.

7. **Byte selection boundary:** An explicit selector byte of `0xFF` selects `0x110`, not a destination derived from a word-sized pointer read.

8. **Loop transition:** A retained initial quantity of `0xFFC00000` yields first-iteration byte `0xFF`. Subsequent corresponding stores write zero, using fresh address-one selectors.

9. **Completion boundary:** If all calls return and accesses succeed, normal return is not accepted. A fault at an earlier address-zero store can prevent loop entry.

## Uncertainties

The following remain **documented_only**:

- Fidelity and completeness of the supplied representation and function boundary.
- Hidden entry state and complete calling conventions.
- Signed arithmetic, overflow, address conversion, alignment, wrapping, and byte order.
- Storage widths, signedness, conversion details, and overlap of undeclared symbolic shared locations.
- In particular, the widths of all three clearing-snapshot reads and all three symbolic `0x44` observations.
- Indirect dependency identities, effects, ownership behavior, and termination.
- Whether paired call results denote one wide return or multiple result registers.
- Whether unusual addresses designate ordinary memory, mapped facilities, or invalid storage.
- Fault handling, interrupts, concurrency, and external termination.
- Application-level meaning of the observed transitions.

Logical labels distinguish access sites and retained values; they do not establish physically disjoint shared storage.

## Evidence

This contract is based exclusively on static inspection of the supplied representation. Explicit dereference types support the stated byte, halfword, and word widths. Visible occurrences and data flow support observation multiplicity, captured-value lifetimes, five reset-like assignments, separate symbolic `0x44` observations, and terminal-loop ordering.

Undeclared symbolic accesses do not acquire a storage width from their destination working values, call arguments, or later explicit stores. The derived-offset read near `0x44` is classified separately because its dereference explicitly establishes 32 bits.

Comments, symbolic names, prior prose, and feedback do not independently establish behavior. No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
