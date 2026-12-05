<!-- Trusted provenance: F-5fee6d991ce6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5fee6d991ce6

## Purpose

**Established static evidence:** F-5fee6d991ce6 performs an ordered sequence of indirect calls and calculated memory accesses, followed by an unconditional loop. Directly represented accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Address calculations frequently multiply entire address-like values; they are not established buffer indexes.

**Inferred intent:** Repeated clearing and paired writes suggest initialization or execution-state programming. Neither that interpretation nor a device-specific purpose is established.

This contract describes the supplied static representation. It does not establish that the represented function boundary, interface, or indirect-call signatures exactly match executable behavior.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | 32-bit opaque value | No explicit use. |
| Second | 32-bit opaque value | No explicit use. |
| Third | Address of a signed 16-bit quantity | Direct halfword destination; numeric operand in address calculations and call arguments. |
| Fourth | 16-bit opaque value | Repeated opening halfword writes. |

Below, **input address** denotes the third input’s numeric representation, and **supplied halfword** denotes the fourth input.

The first two inputs have no established semantic roles, validation rules, or ownership obligations. Their absence from visible expressions does not prove that unresolved calling conventions cannot expose incoming machine state to dependencies.

### Additional entry state

Behavior also depends on:

- An incoming control-address value used to form the first indirect-call target.
- An incoming 32-bit machine-state value shifted left by four for that call.
- An incoming signed halfword shifted left by five for early writes.
- Shared storage observed during execution.
- Scalar results, paired results, and secondary machine-state outputs from indirect calls.

These are environmental dependencies, not established additional public parameters.

### Output, preconditions, and ownership

There is no represented return value. Once the terminal loop is reached, normal completion of every subsequent call and access results in indefinite execution, not a return.

Normal progress requires every reached call target to be executable and every reached memory access to be supported, including its width, permissions, and alignment. A valid pointer to one halfword is insufficient: scaled addresses and dependency-produced addresses are also accessed.

There is no visible validation, local error recovery, allocation, explicit release, or ownership-transfer operation. A dependency receiving an address may mutate, retain, or release associated storage; its behavior is unresolved. Invalid accesses, traps, nonreturning dependencies, or other control transfers may prevent continuation.

## Behavior

### Widths, arithmetic, and observation model

Address-like calculations generally use represented 32-bit quantities. Halfword and byte stores retain the low sixteen and eight bits respectively. Some results occupy 64-bit containers whose low and high 32-bit portions are used independently.

Unsigned right shifts insert zeros. Signed left shifts, signed overflow, pointer conversions, and address truncation are **documented_only** where the representation does not settle machine behavior. Numerical examples involving overflow explicitly assume 32-bit wrapping bit-pattern arithmetic.

Repeated shared expressions below are separate **source-level observations**. This does not assert separate physical bus reads or volatile semantics. Conversely, a behavioral account must not replace those observations with one snapshot without supporting evidence.

For clarity, three shared locations receive descriptive labels:

- **Initial address word:** the shared value used immediately after the opening halfword writes.
- **Cleared-state location:** the shared location cleared near the start of the byte/word region and again near its end.
- **Shared direct-address location:** the shared address-like value used directly for destinations displaced by seventeen.

These labels imply neither disjoint storage nor semantic object types. Shared declarations and overlap details are incomplete.

### Opening calls and writes

Four indirect calls precede the first explicit write. The first receives twice the input address and the incoming 32-bit state shifted left by four. A no-explicit-argument call follows. The third receives twice the input address in both represented argument positions; the fourth has no explicit arguments.

The opening halfword trace consists of:

- The supplied halfword at twice the input address.
- The incoming signed halfword shifted left by five, narrowed to sixteen bits, at the input address.
- Eight pairs, each writing first at 128 times the input address and then at 64 times that address.

For the 128-times destination, the first four pairs write the supplied halfword and the last four write zero. For the 64-times destination, the first pair writes the shifted incoming halfword; the remaining seven write the low sixteen bits of the input address shifted left by seven.

These are eighteen ordered halfword writes. Scaled destinations may alias; repeated writes remain part of the represented behavior.

### Initial shared-value clearing

The initial address word is observed three times before the first clearing write:

1. The first observation is retained for the later large-scale destinations.
2. A second observation determines a destination scaled by 32.
3. A third observation determines a destination scaled by 64.

The first zero halfword write targets the third observation’s 64-times destination. The second targets the already calculated 32-times destination from the second observation.

Four further zero halfword writes use the retained **first** observation, with scales 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

Thus, one captured value does not establish every destination. If the three observations differ, the first two destinations follow the later observations while the four large-scale destinations follow the first.

A separate shared location is then cleared. Indirect-call groups follow, including all-zero arguments and forwarding of earlier results. Further clears of that location occur between groups. Calls may change shared state; none of these clears establishes a lasting invariant.

### Result-derived halfword accesses

The middle halfword region repeatedly derives addresses from call results, especially a paired result’s high 32-bit portion shifted left by sixteen. Low and high portions remain distinct inputs to later operations.

Represented destinations include:

- Twice a derived address.
- The derived address itself.
- That address plus an offset extracted from its low 24 bits by shifting right fourteen.
- 256 times the address.
- That scaled address plus a subsequent dependency result.

Some stores carry a halfword retained from an earlier group rather than a value newly derived from the current destination. Calls separate several writes and can observe or alter intervening state.

Under 32-bit bit-pattern shifts, an address formed by shifting left sixteen has a zero low halfword. Further left shifts by eight or ten also produce zero when narrowed to sixteen bits. These arithmetic consequences do not make the accesses safe or removable.

Later operations derive a smaller address from the low 24 bits of another address, write at that address and twice it, repeat pairs at the original address and twice it, and perform repeated clears at scales 8,388,608 and 4,194,304 of an extracted upper portion.

A subsequent region explicitly establishes zero working values, invokes dependencies with zero-derived arguments, and performs twelve halfword writes whose destinations all reduce to numeric zero. All twelve values also reduce to zero. Address zero is not established to be invalid, harmless, or an initialized buffer.

After another shared clear and call chain, a dependency-produced address receives zero at twice the address and then at the address itself. Four subsequent groups use secondary machine-state outputs as addresses: the first three each perform two repeated zero-write pairs, and the fourth performs one pair. Secondary outputs are not interchangeable with primary return values.

### Byte selectors and word fields

The byte/word region starts by writing zero to the cleared-state location through an expression derived from an explicitly zero unsigned value. Its declaration and exact physical storage width are not supplied; subsequent uses participate in 32-bit arithmetic.

A long sequence of calls and accesses follows. A recurring operation reads an unsigned byte from a calculated location and uses its value as a numeric selector for a byte destination at selector plus seventeen. Such destinations range from 17 through 272.

Other operations load a word, narrow it to a byte, and write it to a selector-derived destination. A later zero write frequently reloads the selector after calls. It need not clear the location written earlier.

Word stores commonly use a scaled value plus twenty. Scales include four, eight, sixteen, 512, and larger factors. These accesses do not establish one structure layout.

Other local relationships include word loads at offsets zero and four, addresses twelve bytes beyond calculated bases passed to dependencies, paired byte writes at offsets seventeen and one, and a byte write at displacement 28. No complete allocation size or record type follows.

### Cleared-state location: complete explicit observation sequence

The meaningful explicit sequence for the cleared-state location is:

**First clear.** Its initial zero write precedes the long byte-selector and word-access sequence.

**First later read.** Much later, after a result-derived word store, the location is freshly read. This captured value survives intervening indirect calls and supplies a subsequent word-store value shifted left by five. The destination is four times a later call result plus twenty. The earlier zero write does not establish that this captured value is zero.

**Second clear.** After further calls, loads, and byte writes, the location is explicitly written with zero again.

**Second later read.** Five indirect calls follow that clear. A zero word is stored at four times their final result plus twenty. Only then is the cleared-state location freshly read again.

That second captured value is retained across calls. It supplies:

- A byte value narrowed from the captured value.
- A call argument shifted left by two.
- A later call argument shifted right by six.
- Another byte value obtained by shifting right twenty-two and narrowing.

The right-shift uses here are unsigned because this capture is represented as an unsigned 32-bit value.

**Independent destination read.** Subsequently, a word is loaded using a retained observation of the shared direct-address location, as described next. After a word store using that loaded value, the cleared-state location is independently read again. This newest observation supplies an address scaled by 33,554,432. Calls intervene before a word store at that retained scaled address plus twenty; the stored value is the previously loaded word.

The second capture is not the source of this final scaled destination. Neither clear establishes the values of any later read.

### Shared direct-address location: distinct observations

This mechanism differs from unsigned-byte selector reads.

An earlier fresh observation of the shared direct-address location supplies a byte-clear destination at the observed value plus seventeen. The same captured value subsequently supplies repeated call arguments and an argument shifted left by two. A later unsigned-byte read at twice that captured value plus one produces a new selector; it is a separate access, not another observation of the shared location.

After the cleared-state location’s second clear and second later read:

- A fresh observation of the shared direct-address location supplies the destination for the byte narrowed from the captured cleared-state value.
- Calls occur.
- Another fresh observation supplies the destination for the byte derived by shifting that same cleared-state capture right twenty-two.
- This last direct-address observation is retained across further calls.

The retained last observation then supplies a word-load address scaled by 64. The loaded word is stored at four times its own value plus twenty and later at the destination derived from the independent cleared-state read.

The three direct-address observations are not one selector snapshot. They are not established to fit in eight bits. Their physical shared-storage width remains **documented_only**; the later explicit capture is converted to an unsigned 32-bit value.

### Fixed shared word at numeric address 68

Three reads of the fixed shared word associated with numeric address 68 occur separately:

1. After loading a word through a retained base and shifting it left ten, the function writes byte eight at that base plus seventeen. A fresh fixed-word observation supplies an argument to the following indirect call.
2. After intervening calls, byte five is written at the same retained base plus seventeen. Another fresh fixed-word observation supplies an argument to the next call.
3. Much later, after the second cleared-state sequence and further byte accesses, the fixed word is freshly read for a word store at eight times a current dependency result plus twenty.

Those observations need not agree.

A different load follows the third fixed read and another call group. Its address is **68 plus a result-derived quantity**, formed by retaining the low thirty bits of the preceding result and shifting right twenty. This produces a displacement from zero through 1,023. The loaded word is stored at four times a later result plus twenty.

This result-dependent load is not a fourth fixed-address read by definition. If its displacement happens to be zero, the numeric addresses coincide, but its calculation and observation remain separate.

### Final shared update and terminal loop

A later unsigned dependency result is shifted right eighteen and stored to another shared location. Its stored value is between zero and 16,383. A separate result later undergoes the same shift; equality with the earlier value is not established.

Further word writes use dependency results, captured byte selectors, and explicit zeros.

Immediately before the loop, a dependency result shifted left two supplies a 32-bit seed. An unsigned byte is read at numeric address one, and the seed’s low byte is written at selector plus seventeen.

Each iteration contains two ordered groups of five indirect calls, separated by a selector reload and byte write. The first call receives the current shifted result and the current selector shifted left eighteen. After the first group, address one is read again, and the function writes the low byte of a retained value shifted right twenty-two at the new selector plus seventeen.

The second group starts with an argument derived from its preceding result shifted left two. Its final result, shifted left two, supplies the next iteration’s current value. The retained byte-source value is then set to zero.

Consequently, the first iteration writes seed bits 22 through 29. Later iterations write zero while call arguments continue evolving. There is no visible exit condition.

## Side effects

Observable effects include ordered dependency invocations, shared-state observations, selector reloads, repeated memory writes, shared clears and updates, and indefinite loop execution.

There is no transaction boundary or rollback. Earlier writes are not visibly undone if a later access or dependency fails.

Aliasing may connect destinations described separately, including shared storage. Dependencies may modify any shared value between observations. External mutation may also matter, but synchronization and memory-order guarantees are **documented_only**.

The represented order does not prove physical byte order, bus transactions, atomicity, or volatile access semantics. It nevertheless does not justify reducing repeated accesses to final-state assignments.

## Dependencies

Only F-5fee6d991ce6 has a supplied opaque function ID. No dependency identity is supplied; unresolved dependency IDs are **documented_only**.

Dependencies are indirect targets derived from incoming control state or embedded address-like values and displacements. Represented calls have no explicit arguments or up to four explicit arguments. Results include scalars, paired low/high portions, and secondary machine-state outputs.

Similar displacements do not establish identical targets. No dependency is assumed to preserve globals, preserve referenced storage, return normally, or refrain from allocation, retention, or release.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening trace.** If the first four calls return and all destinations support the writes, the first two stores target twice the input address and the input address itself. Eight ordered scaled pairs follow.

2. **Initial shared observations differ.** If the first three observations of the initial address word yield one, two, and three, the first clearing destinations are 192 and 64. The four later destinations alternate between 1,048,576 and 524,288. Using the first observation for all six is incompatible with the representation.

3. **Captured cleared state survives calls.** If its first later read yields seven and subsequent calls change shared storage to nine, the retained value still supplies 224 for the left-five word store, assuming the stated arithmetic.

4. **Second clear is not a permanent zero.** If the second later read yields 4,194,305, the two subsequent byte values are one and one. If the independent destination read later yields two, its scaled base is 67,108,864, not a base derived from 4,194,305.

5. **Direct-address observations differ.** If the earlier clear observation yields 1,000 and the two later observations yield 2,000 and 3,000, their byte destinations are 1,017, 2,017, and 3,017. The retained final observation supplies word-load address 192,000, assuming supported arithmetic and accesses.

6. **Fixed and displaced word reads differ.** The first two fixed reads may supply eleven and twelve to their respective calls; the later fixed read may supply thirteen for its word store. If the result-derived displacement is five, the subsequent word load targets address 73, not 68.

7. **Selector reload changes destination.** Unsigned-byte selectors three and nine produce destinations twenty and twenty-six. A later clear therefore need not clear an earlier write.

8. **Aliasing preserves repetition.** With input address zero, supported opening destinations coincide. Acceptance requires the ordered writes, not fictitious independent objects or one final assignment.

9. **Unsigned extraction.** A result of 4,294,967,295 shifted right eighteen supplies 16,383 for the shared update.

10. **Loop transition.** Under 32-bit wrapping shifts, an entry seed of 4,294,967,292 produces first-iteration byte 255. Later iterations write zero. If every call and access completes normally, the function never returns.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the function boundary and public interface.
- Semantic roles of explicit inputs, incoming machine state, and shared locations.
- Dependency identities, signatures, calling conventions, and secondary-output rules.
- Signed-overflow, shift, pointer-conversion, and truncation semantics.
- Byte order, alignment requirements, address mappings, and permissions.
- Missing shared declarations, exact shared-storage widths, and overlap relationships.
- Physical-read multiplicity, volatile behavior, synchronization, and atomicity.
- Dependency ownership effects, exceptional behavior, and control transfers.
- Whether apparent device-like accesses or the terminal loop reflect intended behavior.
- Behavior omitted from the supplied representation.

These unknowns do not justify inventing validation, safe fallbacks, ownership guarantees, error returns, or termination.

## Evidence

Established evidence comes only from the supplied static representation: access widths, distinct shared expressions, captured values, arithmetic relationships, call ordering, result splitting, repeated writes, and the unconditional terminal loop.

Initialization and device-programming interpretations are inferred intent, not established purpose. Reports of omitted unreachable regions and overlapping shared symbols limit completeness and layout confidence without establishing additional behavior.

No runtime tests, executable inspection, dependency inspection, or dynamic memory traces have been performed. Acceptance examples are conditional consequences of static evidence, not observed results.
