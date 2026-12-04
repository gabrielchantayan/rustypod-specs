<!-- Trusted provenance: F-8f58be42fdbf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8f58be42fdbf

## Purpose

F-8f58be42fdbf performs an ordered sequence of indirect calls, computed-address memory accesses, and global-state updates, followed by an unconditional repeating call-and-write sequence. No normal completion result is visible.

**Established static evidence:** access widths, explicit data dependencies, ordering between separate represented operations, repeated global observations, and terminal repetition.

**Inferred intent:** the repeated writes could serve an initialization or control function. No device, protocol, application operation, or conventional object model is established.

**documented_only:** unresolved calling conventions, dependency behavior, target arithmetic semantics, and effects of omitted regions. These limitations prevent this document from claiming a complete executable replacement contract.

## Interface

### Explicit and implicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit consumption in the visible body. |
| Second argument | 32 bits | No explicit consumption in the visible body. |
| Third argument | Pointer converted through 32-bit integers | Writable halfword address and source of calculated addresses and values. |
| Fourth argument | 16 bits | Value for initial halfword writes. |
| Incoming link state | Address-bearing register value | Determines the first indirect-call destination through addition of 4,056. |
| Additional incoming register state | Represented as 32 bits | Shifted left four for the first call. |
| Additional incoming signed value | 16 bits | Shifted left five and narrowed for initial halfword writes. |

The absence of explicit uses of the first two arguments does not prove that unresolved dependencies cannot observe their entry-register contents.

Let \(P\) denote the third argument’s integer representation, \(H\) the fourth argument’s 16-bit pattern, and \(R\) the additional signed 16-bit input. Multiples of \(P\) denote byte addresses, not element offsets within an allocation.

Existing globals, selector bytes, computed-address words, and dependency results are additional effective inputs.

### Global roles

The following descriptive labels distinguish observations without assigning semantic meaning or asserting nonaliasing:

| Label | Established role |
|---|---|
| Address-source global | Explicitly read as a 32-bit value three times before six early halfword writes. |
| Repeatedly zeroed global | Assigned zero at five visible points. |
| Destination global | Observed three distinct times for byte destinations; its third observation also supplies a downstream word address. |
| Shared-value global | Assigned zero twice and separately observed for retained values and a scaled destination. |
| Argument/value global | Observed twice for call arguments and later for a word-write value. |
| Publication global | Receives a dependency result shifted unsigned right by 18. |

Some declarations are incomplete, and the supplied representation reports overlapping globals. A 32-bit conversion or consuming operation does not, by itself, establish the physical access width of every global symbol.

### Outputs, preconditions, and errors

No explicit return value or ordinary return is visible. If execution reaches the terminal repetition and all subsequent calls and accesses complete, execution continues indefinitely.

Each reached access requires a suitable mapping, permission, and alignment for its width. Each reached call requires an executable destination and compatible machine calling convention. Valid storage at \(P\) alone is insufficient: scaled, low-address, global-derived, and dependency-derived destinations must also be usable.

No null, range, alignment, or dependency-success checks are visible. Faults, exceptions, or nonreturning dependencies have no visible conversion into a status result. Earlier effects have no visible rollback.

## Behavior

### Widths and arithmetic

Direct memory operations include unsigned 8-bit selector loads, byte stores, 16-bit halfword stores, and 32-bit word loads and stores. Some calls have represented 64-bit results whose low and high 32-bit halves are consumed separately. Other addresses depend on secondary register outputs.

Narrow stores retain only the low destination-width bits. An unsigned selector byte has value 0–255; adding 17 selects an address from 17 through 272. The addition is not narrowed back to eight bits before address formation.

Many expressions involve signed 32-bit shifts or multiplication. Their portable language-level meaning is not established for negative operands or overflow. Numerical consequences requiring fixed-width truncation below are conditional on a 32-bit truncated arithmetic model.

Separate represented accesses remain separate contractual observations. They cannot be collapsed merely because their addresses or values may coincide. Conversely, the representation does not establish an order between two operand loads within a single expression where no sequencing is shown.

### Entry and initial argument-derived writes

Four indirect calls precede the first direct memory write. The first receives doubled \(P\) and the additional incoming register shifted left four. Another entry call also receives doubled \(P\).

After those calls, the direct halfword-write order is:

- \(H\) at \(2P\).
- The low 16 bits of \(32R\) at \(P\).
- Eight pairs, each writing \(128P\) before \(64P\).

| Pair | Value at \(128P\) | Value at \(64P\) |
|---:|---|---|
| 1 | \(H\) | Low 16 bits of \(32R\) |
| 2–4 | \(H\) | Low 16 bits of \(128P\) |
| 5–8 | Zero | Low 16 bits of \(128P\) |

There are eighteen stores in this portion. Their final memory contents do not replace their ordering or multiplicity.

### Three global observations before six halfword writes

The address-source global is read **three times, in order, before the first of these six stores**:

1. The first observation is retained for the final four destinations.
2. The second observation determines the second destination.
3. The third observation determines the first destination.

Calling the observed values \(A_1,A_2,A_3\), the six zero-valued halfword stores have destinations:

| Store order | Address |
|---:|---|
| 1 | \(64A_3\) |
| 2 | \(32A_2\) |
| 3 | \(1{,}048{,}576A_1\) |
| 4 | \(524{,}288A_1\) |
| 5 | \(1{,}048{,}576A_1\) |
| 6 | \(524{,}288A_1\) |

No call intervenes between these three reads, but that does not establish stability against external changes or access-sensitive memory behavior. Describing all six destinations using one sampled value is equivalent only under an explicit stability assumption.

All three observations precede all six writes, including when a destination aliases the global’s storage.

### Global zeroing and halfword setup

The repeatedly zeroed global receives five explicit zero assignments across the initialization and halfword-processing portions. Calls and other effects separate these assignments. Neither the label nor the value establishes a processor or subsystem reset.

Intervening calls consume zeros, prior results, separated halves of 64-bit results, and shifted versions of those values. No visible success test precedes their use.

The middle halfword region derives bases from dependency results, frequently by shifting a 32-bit value left 16. Its access relationships include:

- Twice a derived base.
- The base plus the value of bits 14–23 of its low 24 bits.
- The base itself.
- A base scaled by 256, sometimes with an additional dependency result added.
- Destinations formed from extracted upper bits and larger scale factors.

Within the initial groups, a doubled-base store precedes an indexed store, followed in some groups by another doubled-base store and a base store. Later groups obtain an additional result before storing at a result-offset destination and then at the scaled base.

Under 32-bit truncation, a base formed by shifting left 16 has its low 16 bits clear. Several halfword values formed by further shifting that base therefore become zero. This does not eliminate the stores. One result-offset halfword value is formed by extracting bits and shifting left 15; its narrowed value can be either zero or 32,768. This region is not uniformly a zeroing operation.

A later group contains twelve consecutive zero-valued halfword stores at address zero: the represented arithmetic inputs for all twelve destinations have explicitly been set to zero. Subsequent stores use ordinary dependency results and secondary-register-derived addresses, with repeated doubled-address/base-address pairs.

The shared-value global receives its first zero-valued assignment after this later halfword setup and before the long byte-and-word region. Later observations must not be replaced by that assigned zero.

### Byte selection and computed word fields

The large byte-and-word region repeatedly loads an unsigned selector byte and writes to the address equal to that byte plus 17. Selector locations are calculated using several scales, including 2, 4, 16, 64, 128, 1,024, and larger factors.

Stored bytes include zero, narrowed shifted dependency results, low bytes of loaded words, and bytes extracted by shifting or masking retained words.

Many write pairs have calls between their selector reads. Even when both reads use the same selector address, the resulting store destinations may differ. Other pairs deliberately use different selector calculations.

Word-access relationships include fields at offsets 4 and 20, following positions separated by 8, and word groups accessed at offsets 0 and 4 with a call argument referring to offset 12. These relationships do not establish one record format, collection length, or allocation extent. A write using one scale does not establish the contents of a later read using another scale.

Direct byte stores also occur at computed offsets 1, 17, and 28; they are not all selector-mediated accesses.

### Distinct destination-global observations

The destination global supplies three separate observations, not one cached address.

**First observation:** during the long byte-processing region, its converted value determines a zero-byte destination at that value plus 17. The retained value also supplies subsequent call arguments and a later selector-address calculation. A five-call group precedes the next word-derived selected-byte store; further calls precede the selector read calculated from twice the retained value plus 1.

**Second observation:** much later, after the shared-value global’s second zero assignment, intervening calls, and a fresh shared-value sample, another five-call group completes before the destination global is read again. This observation supplies the destination plus 17 for a store of the retained shared-value sample’s low byte.

**Third observation:** nine intervening indirect calls separate that low-byte store from a new destination-global observation. The new value supplies:

- The destination plus 17 for a store of the low byte of the retained shared-value sample shifted unsigned right by 22.
- A retained address source for a later word load at 64 times this same observation.

Five calls intervene between the shifted-byte store and that word load. There is no fresh destination-global read for the word address. If the loaded word is \(W\), the next direct word store writes \(W\) at \(4W+20\).

These global-derived byte destinations are not demonstrated to be restricted to 17–272. That bound applies to unsigned byte selectors, not to an incompletely typed global converted to 32 bits.

### Distinct shared-value-global observations

The shared-value global’s meaningful reads occur at three separate points.

**Earlier retained sample:** after a computed word store, the global is sampled before seven indirect calls. The sample, not a fresh global read, is then shifted left five and written as a word at a dependency-derived address of the form four times a result plus 20.

**Sample after the later zero assignment:** the global is explicitly assigned zero again. Five calls follow; a zero word is then stored at a dependency-derived address. Only after that store is the shared-value global sampled again.

That second sample remains the data source across subsequent calls for both destination-global byte stores described above: first its low byte, then its low byte after an unsigned right shift by 22. Its shifted forms also supply intervening call arguments.

**Separately scaled destination sample:** after the word load based on the third destination-global observation and the immediate store of \(W\), the shared-value global is read again. This new observation is multiplied by 33,554,432 and retained. Five calls intervene before \(W\) is written at that retained scaled address plus 20.

The third sample determines a destination, whereas the second sample supplies retained byte data. They are neither interchangeable nor guaranteed zero. No intervening dependency is assumed to preserve this global.

### Three argument/value-global reads and a separate computed word read

At a retained computed base, a word is read and shifted left ten before a direct byte store of 8 at base plus 17.

After that byte store, the argument/value global is observed for an indirect-call argument. Five calls, including that argument-consuming call, complete before a direct byte store of 5 to the same base-plus-17 location.

After the store of 5, the argument/value global is observed again for another indirect-call argument. Calls intervene between the two observations; neither value may be substituted for the other.

Much later, a third observation of this global supplies the value of a direct 32-bit store at an address of the form \(8Q+20\), where \(Q\) is a dependency-derived unsigned 32-bit result.

A separate word read follows another five-call group. Its address is \(T+68\), where:

\[
T=(Q\mathbin{\&}0x3FFFFFFF)\mathbin{\text{unsigned right shift}}20.
\]

Thus \(T\) lies from 0 through 1,023. The computed word is written to another dependency-derived destination of the form four times a result plus 20.

This computed-address word load is not another name for the preceding fixed-global observation. Their addresses may coincide in a particular environment, but they remain separate reads with intervening calls.

### Publication and terminal repetition

A dependency-derived unsigned 32-bit result is shifted right by 18 and assigned to the publication global. The assigned value lies from 0 through 16,383. Later calls may change the global; this is an assignment-time bound, not a permanent invariant.

Further calls, selector accesses, and word stores precede terminal repetition.

Immediately before repetition, a dependency result is shifted left two, an unsigned selector is read from address 1, and the shifted value’s low byte is written at selector plus 17. The shifted value is retained both as an initial carried call value and as separate first-iteration byte data.

Every iteration contains two groups of five calls:

- The first group begins with the carried shifted value and the last sampled selector shifted left 18.
- After that group, address 1 is read again. A byte is written at this newly sampled selector plus 17.
- The byte is the low eight bits of the separately retained first-iteration data shifted unsigned right by 22.
- The second group begins with the first group’s final result shifted left two.
- Its final result, shifted left two, becomes the next iteration’s carried value. The separate byte-data value becomes zero.

Consequently, the first iteration’s mid-iteration byte can differ from zero; all later corresponding bytes are zero. Updating the carried call value does not replenish the separate byte-data value.

There is no fresh selector read at the next iteration’s start. The mid-iteration sample supplies the next iteration’s initial call argument even if the second call group changes address 1. No exit condition or explicit delay is visible.

## Side effects

Direct effects include halfword writes, selector reads, selected and direct byte writes, computed word reads and writes, and global assignments. Calls can add unknown effects.

Repeated and aliased accesses remain observable. Retained values survive intervening calls as represented data dependencies; globals and memory are not assumed unchanged.

No identifiable allocation, release, ownership transfer, or resource-close operation is established. Dependencies must not be assumed to allocate, retain, release, or preserve memory.

No transactionality, synchronization, atomicity, reentrancy, or thread-safety guarantee is established.

## Dependencies

F-8f58be42fdbf is the only supplied opaque function identity. No resolved dependency identities or contracts are available; no additional identities are assigned.

Indirect-call dependencies include entry-state-derived and calculated destinations, 32-bit and represented 64-bit results, and secondary register outputs. Similar call shapes do not establish identical targets. Visible argument lists do not prove complete machine signatures.

**documented_only:** target resolution, complete dependency contracts, ownership behavior, register preservation, global mutation, failure modes, and nonlocal control transfers.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Initial ordering.** With usable destinations and returning entry calls, the first direct halfword stores are \(H\) at \(2P\), then the narrowed \(32R\) at \(P\), followed by the eight ordered pairs.

2. **Initial aliasing.** If \(P=0\) and address-zero halfword stores are supported, all eighteen initial stores target zero. The final value is zero, but one zero store is not equivalent to eighteen stores.

3. **Distinct early global reads.** If the address-source observations are 1, 2, and 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. A single-sample substitution is unacceptable without stability.

4. **Narrowing and selector bounds.** \(R=2048\) produces a zero halfword after multiplication by 32 and narrowing. A selector byte of 255 selects byte address 272, not 16.

5. **Retained shared data, changing destinations.** Suppose the second shared-value sample is 0x004000AB, the second destination observation is 100, and the third is 200. The relevant stores write 0xAB at 117 and 1 at 217. After five calls, the downstream word load uses address 12,800, regardless of later destination-global changes.

6. **Separately sampled scaled destination.** If the third shared-value observation is 3, the retained scaled destination plus 20 is 100,663,316 under 32-bit arithmetic. Changes during the following five calls do not select a new destination.

7. **Argument/value observations.** If the three global observations yield 11, 22, and 33, the two calls consume 11 and 22 respectively, and the later word store receives 33. A subsequent computed load at \(T+68\) still occurs and may yield a different value.

8. **Terminal distinction.** Under 32-bit truncation, a pre-loop result of 0x00100000 yields retained shifted data 0x00400000. The first mid-iteration byte is 1; later corresponding bytes are zero.

9. **Publication and interruption.** A result of 0xFFFFFFFF publishes 16,383. If any dependency does not return, subsequent direct effects are not required; earlier effects are not visibly undone.

## Uncertainties

The following remain **documented_only**:

- Complete entry calling convention and implicit register inputs.
- Physical widths and aliasing of incompletely declared globals.
- Intended subsystem, address-space layout, and valid mappings.
- Signed-overflow, shift, alignment, and byte-order semantics.
- Access-sensitive or externally changing memory behavior.
- Dependency identities, side effects, preservation, and ownership.
- Secondary-register output validity.
- Complete object layouts and collection extents.
- Reachability implications of omitted regions.
- Runtime fault, interrupt, exception, and nonlocal-exit handling.

These unknowns do not justify replacing distinct global observations with constants, refreshing retained samples, or collapsing repeated accesses.

## Evidence

This contract uses only the supplied static representation. Prior prose, source labels, comments, and reviewer feedback are not independent behavioral authority.

The representation directly supports the three ordered address-source reads, the distinct destination- and shared-value-global samples and their consumers, the three argument/value-global observations, and the separate computed word load involving offset 68.

Explicit widths, narrowing, unsigned selector loads, inter-call ordering, retained data dependencies, and unconditional repetition provide the strongest evidence. Incomplete declarations and notices concerning overlapping globals and omitted regions limit whole-function conclusions.

No dependency inspection, implementation access, runtime execution, or runtime tests have been performed. Acceptance examples are conditional consequences, not observed results.
