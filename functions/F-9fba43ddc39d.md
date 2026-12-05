<!-- Trusted provenance: F-9fba43ddc39d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9fba43ddc39d

## Purpose

The established behavior is an ordered sequence of indirect calls, memory reads, and byte, halfword, and word writes, ending in an unconditional repeating call-and-write cycle. The supplied representation contains no normal return path.

Initialization, device control, reset, and encoded-operation processing are possible interpretations, but none is established. In particular, descriptive global roles in this contract do not assign hardware semantics to those locations.

All continuation requirements are conditional: execution must reach the operation, preceding calls must return, and the environment must support the addressed accesses. Invalid targets, faults, and non-returning dependencies are not converted into an application-level error interface.

## Interface

### Explicit and hidden inputs

The visible interface has four explicit argument positions:

| Position | Width and interpretation | Established use |
|---|---|---|
| First | 32-bit opaque quantity | No direct use in the supplied body |
| Second | 32-bit opaque quantity | No direct use in the supplied body |
| Third | Address represented as a pointer to a signed 16-bit quantity | Numeric address arithmetic and direct halfword writes |
| Fourth | 16-bit opaque quantity | Early halfword-write data |

The third argument does not establish an array, allocation extent, or record layout. Its numeric address is multiplied, not merely advanced by element offsets.

Additional incoming machine state supplies:

- A 32-bit quantity shifted left by four for the first call.
- A signed 16-bit quantity shifted left by five for early halfword writes.
- A control-flow-related quantity used to construct the first indirect target.

These are hidden interface requirements of the representation. Their availability and calling convention are unresolved.

### Result, termination, and preconditions

No explicit result value is established. Reaching the terminal cycle, with every dependency returning, implies indefinite repetition rather than successful completion.

Continuation requires readable or writable memory of the specified width, compatible alignment and address-space behavior, and executable indirect targets with compatible entry conditions. No bounds, null-address, alignment, or target-validity checks are visible. A nonzero third argument does not establish safety.

Some dependencies provide secondary machine-result quantities or represented 64-bit results. Those channels are required wherever subsequent behavior uses them; their complete interfaces are unavailable.

## Behavior

### Arithmetic, access widths, and captured observations

Let **A** denote the third argument’s numeric address. This mathematical label is descriptive, not an additional input.

Addresses and most arithmetic operands are represented as 32-bit quantities. Explicit data accesses are 8, 16, or 32 bits. Represented 64-bit call results are sometimes separated into low and high 32-bit portions.

Halfword writes retain the low 16 data bits; byte writes retain the low eight. Unsigned right shifts introduce zeros. Address multiplication describes numeric address generation, not access within a proven object.

Wrapping interpretations below are conditional on 32-bit machine arithmetic. The supplied representation does not independently establish portable semantics for signed overflow or signed left shifts.

A **captured observation** is the value obtained by a particular read and subsequently retained by the represented computation. It is not a promise that the underlying storage remains unchanged. Fresh reads remain distinct even when they address the same global. Calls, overlapping storage, direct writes, and environmental changes can make their observations differ.

### Entry calls and initial halfword publications

Four indirect calls precede the first explicit write. The first receives twice A and the hidden 32-bit input shifted left by four. The third receives twice A in both visible argument positions. The intervening and fourth calls have no explicit arguments in the representation.

After those calls return, the ordered halfword effects are:

- The fourth argument at twice A, followed by the shifted hidden halfword input at A.
- The fourth argument at 128 times A, followed by the shifted hidden halfword input at 64 times A.
- Three further pairs: the fourth argument at 128 times A, then the low 16 bits of A shifted left by seven at 64 times A.
- Four further pairs: zero at 128 times A, then that same truncated address-derived value at 64 times A.

Thus, 128 times A receives four writes of the fourth argument followed by four zero writes. The last seven writes at 64 times A use the address-derived halfword.

These are ordered effects, including repeated equal stores. Computed destinations may alias, including when A is zero.

### First global-derived clearing phase

An address-generating global is read **three times before the first clearing store**. The reads occur in this order:

| Observation | Subsequent use |
|---|---|
| First 32-bit observation | Retained for the final four clearing destinations |
| Second 32-bit observation | Generates the second clearing destination |
| Third 32-bit observation | Generates the first clearing destination |

Six halfword zero stores then occur in this order:

1. At 64 times the third observation.
2. At 32 times the second observation.
3. At 1,048,576 times the first observation.
4. At 524,288 times the first observation.
5. At 1,048,576 times the first observation again.
6. At 524,288 times the first observation again.

No single captured read governs all six destinations. Identical observations require an explicit stability assumption. Even without intervening calls, equality is not established for storage with externally changing or read-sensitive behavior.

A reset-designated global view is then assigned zero. Further zero assignments to that view are interspersed with indirect-call groups. Visible arguments include zeros, earlier results, and shifted results. No result-validation branch precedes continuation.

The global’s descriptive role does not prove that these assignments reset hardware. Its exact storage width and overlap with other views remain unresolved.

### Call-derived halfword activity

Subsequent calls provide address operands, including high 32-bit portions of represented 64-bit results. Several operands are formed by shifting a result left by 16.

The halfword activity includes stores at twice such an operand, directly at the operand, at 256 times the operand, and at scaled destinations augmented by further call results. Another destination adds an offset obtained by retaining the operand’s low 24 bits and shifting them right by 14.

That offset is generally between zero and 1,023. For an operand formed by a 16-bit left shift, 32-bit bit-vector arithmetic restricts it to multiples of four from zero through 1,020.

Data includes zero, retained earlier halfwords, truncated shifted addresses, and masked-and-shifted bit data. An operand already shifted left by 16 has zero low 16 bits; further left shifts do not make its truncated halfword nonzero.

Under wrapping arithmetic, multiplying that operand by 256 retains only eight contributing bits from the original unshifted result. Multiplication by two can discard its highest address bit. Independent buffers or non-overlap must not be inferred.

Near the phase’s end, another address is derived by retaining an operand’s low 24 bits and shifting right by eight. Ordered halfword writes use this address, the preceding operand, and large multiples of the operand’s upper portion. Further zero assignments to the reset-designated view follow.

### Zero-address and secondary-result clearing

A later call sequence uses quantities explicitly set to zero. The following **twelve halfword stores** consequently write zero at numeric address zero in the representation.

There is no rejection branch. Whether address zero is mapped storage, a special region, an invalid destination, or evidence of an imperfect representation is **documented_only**.

Subsequent calls provide a primary address result and several secondary-result addresses. Halfword clearing uses each relevant address and twice its numeric value, sometimes repeating the pair. These operations require the secondary channels without establishing their complete calling convention.

After the last such clearing, a separate scratch-global view receives an expression whose represented value is zero. Its later lifecycle is specified below.

### Byte-directed publication

The byte-directed phase repeatedly reads an unsigned selector byte from a computed address, zero-extends it, and writes a byte at the selector value plus 17. For this access shape, destination addresses range from 17 through 272.

This is numeric address selection, not an established field access in the selector’s containing object. Selector-source calculations include scaling retained operands, call results, or earlier selector values, then adding one.

Publication data often comes from the low byte of a 32-bit read at another computed address plus four. Other data comes from shifted results. Later stores often publish zero after a fresh selector read.

Fresh selector reads cannot be replaced by earlier captures. Intervening calls can alter selector storage or other addressed memory. A later zero write therefore need not clear the destination of an earlier publication.

Many call groups contain five consecutive indirect calls before the next explicit memory effect. Similar target construction does not establish identical dependencies or side-effect contracts.

### Reset-selector global observations

A reset-selector global view supplies **three distinct observations** during the publication activity. These are not interchangeable with the byte selectors above: the supplied material does not establish that this global has an eight-bit range.

| Observation | Immediate byte effect | Retained use |
|---|---|---|
| First | Zero is written at the observed value plus 17 | The observation feeds later calls and a selector-byte read at twice that value plus one |
| Second, later fresh read | The low byte of a retained scratch observation is written at the newly observed value plus 17 | No substitution of the first observation is permitted |
| Third, after further calls | The low byte of the retained scratch observation logically shifted right by 22 is written at this newly observed value plus 17 | This observation is retained across another five-call group and multiplied by 64 to generate a 32-bit read address |

The second and third observations occur after the later scratch clearing and reread described below. The first occurs earlier in the long publication phase.

For the third observation, the later word read uses **64 times the captured third value**, not a fresh global read. Its returned word then supplies both address-generation data and word-store data.

Earlier zero assignments to an overlapping reset-designated view do not establish that any of these selector observations is zero. Unknown calls and overlapping storage also prevent treating the three observations as equal.

### Scratch-global lifecycle

The separate scratch view participates in several distinct stages:

| Stage | Established behavior |
|---|---|
| Early write | After secondary-result halfword clearing, it receives a represented zero expression, before the long publication phase |
| First later read | After many calls and memory effects, it is read and captured |
| Shifted word publication | The first captured observation survives further calls and supplies a 32-bit store of that observation shifted left by five, at four times a subsequent call result plus 20 |
| Later clearing | After additional publication activity, the scratch view is assigned zero again |
| Publication-data read | Five calls and a call-derived word-zero store intervene before a fresh scratch read; this new observation is retained across further calls |
| Byte publications | The new observation supplies the second reset-selector publication’s low byte and, later, the third publication’s byte derived by logical right shift by 22 |
| Address-generation read | A further fresh scratch read occurs after the word read generated from the third reset-selector capture and after a word store based on that returned word |

The final scratch observation is multiplied by 33,554,432 to form a retained address base. After another five-call group, a 32-bit store at that base plus 20 receives the word previously read through the captured reset-selector-derived address.

Neither clearing establishes the later observed value. The first and second scratch captures are retained across calls rather than refreshed at every use; the final address-generation read is genuinely new. Direct writes can also affect later observations if addresses overlap.

Under wrapping 32-bit arithmetic, the final multiplication retains only seven contributing low bits of the scratch observation. This is not a conventional object-offset calculation.

### Word stores and other late effects

The later body contains numerous 32-bit stores at computed addresses plus 20. Address forms include four, eight, sixteen, and larger multiples of retained operands. Data includes zero, widened selectors, four times a result, shifted retained values, and values from further memory reads.

These locations do not establish a complete record structure or allocation size.

Some updates write the same byte at offsets 17 and one from a retained computed base, in that order. Another retained base receives byte eight at offset 17, then byte five there after a five-call group. A separate byte write uses four times a call result plus 28 as its destination and the low byte of that scaled result as data.

Some word reads use a computed base and its following word, with a related address twelve bytes beyond the base passed to calls. This establishes those individual access relationships, not ownership or a complete object type.

A 32-bit location at numeric address 68 is read in call arguments and word-store data. Other reads occur at computed addresses plus 68; these are distinct accesses.

Another global view receives an unsigned call result logically shifted right by 18. The assigned value is therefore between zero and 16,383. Later calls can change the storage; the assignment is not a lasting invariant.

### Terminal repeating cycle

Before the final cycle, an iteration-base quantity is explicitly zero. Its multiplication by 32 followed by addition of one therefore selects numeric address one for the selector read.

A pre-cycle byte publication writes the low byte of four times a call result to the selector value plus 17.

Each unconditional iteration then contains:

- Five indirect calls.
- A fresh selector-byte read at numeric address one.
- A byte write at the newly observed selector plus 17.
- Five more indirect calls.
- Derivation of the next call operand from four times the last result.

The first iteration’s byte data comes from the retained pre-cycle scaled result logically shifted right by 22, truncated to eight bits. At that iteration’s end, the retained publication-data source becomes zero. Every later iteration’s direct byte publication consequently writes zero, while continuing to reread the selector.

There is no visible exit condition, bounded counter, error branch, or normal return.

## Side effects

Direct effects comprise ordered byte, halfword, and word writes, global assignments, and reads of selector bytes, words, and global views. Repeated equal stores remain part of the represented trace. Aliasing can connect apparently unrelated destinations, including globals.

Indirect calls have unspecified additional effects. They are not assumed to preserve globals, selector storage, addressable memory, or hidden machine state.

No direct allocation, release, reference-count operation, or ownership transfer is identifiable. Callees may perform such operations; neither their absence nor their presence is established. Passing an address-like argument does not prove transfer, retention, or release rights.

No rollback is visible. If execution faults or a dependency does not return, preceding effects are not visibly undone. Atomicity, reentrancy, thread safety, and interrupt safety are **documented_only**.

## Dependencies

The only supplied mapped opaque function ID is **F-9fba43ddc39d**, identifying this function. No indirect dependency has a supplied opaque ID. Assigning dependency IDs or named implementations would fabricate identity.

Unresolved dependencies include the entry target derived from incoming control-flow state, subsequently constructed targets, calls supplying primary results, calls supplying secondary machine-result quantities, and calls represented as returning paired 32-bit portions.

For every unresolved dependency, calling convention, termination, error signaling, global preservation, memory effects, resource ownership, and result meaning are **documented_only**. Repeated target-construction offsets alone do not establish target equality.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume execution reaches the relevant operations and the environment supports the accesses.

1. **Initial publication and truncation.** The fourth argument is written once at twice A and four times at 128 times A; four zero stores follow at 128 times A. A hidden halfword input of 2,047 contributes halfword data 65,504 after the five-bit shift.

2. **Initial aliasing.** With A equal to zero and writable address zero, all initial destinations alias. The full ordered sequence still applies; treating the destinations as independent fields is incorrect.

3. **Three address-global observations.** If the first, second, and third observations are respectively one, two, and three, the six clearing addresses are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Substituting any single observation for all three changes the required trace.

4. **Stable address-global case.** If all three observations equal one under an explicit stability assumption, the destinations become 64, 32, 1,048,576, 524,288, 1,048,576, and 524,288. Equality does not eliminate reads or repeated stores.

5. **Fresh byte selectors.** Selector observations seven and nine select byte destinations 24 and 26. A later zero publication need not clear an earlier publication.

6. **Distinct reset-selector captures.** If its three observations are seven, nine, and eleven, their direct publication destinations are 24, 26, and 28. After the third publication and intervening calls, the word-read address remains 704, even if the global changes again.

7. **Retained first scratch observation.** If its first later read observes three, the shifted word-store data is 96 under the stated machine-arithmetic interpretation. An intervening change of the global does not replace that capture.

8. **Later scratch observations.** If the publication-data read observes 4,194,309, its two byte publications contribute five and one. If the subsequent address-generation read observes two, the later word-store destination is 67,108,884. These values need not equal either the earlier scratch capture or zero.

9. **Terminal behavior.** With returning dependencies, the final cycle never completes normally. Its second and later direct byte publications use zero data, but their destinations still depend on fresh reads at address one.

10. **Invalid destination.** An unsupported store address does not require a returned error code. No visible recovery path is established.

## Uncertainties

The following remain **documented_only**:

- Authenticity and completeness of the recovered boundary and omitted regions.
- Exact calling convention, hidden inputs, and secondary-result channels.
- Dependency identities, implementations, and error behavior.
- Whether represented 64-bit results are genuine wide returns or combined result channels.
- Global storage widths, overlapping views, and access volatility.
- Endianness, alignment tolerance, address mapping, and concurrency effects.
- Exact machine semantics corresponding to signed overflow and shifts.
- Whether zero and other low numeric addresses are valid.
- Hardware meaning of global assignments and repeated publications.
- Fault, exception, and non-returning-call behavior beyond the visible continuation.

Initialization and control-stream interpretations remain **inferred intent**, not acceptance requirements.

## Evidence

Established claims come from static inspection of the supplied representation: explicit access widths, read occurrences and capture relationships, ordered stores, arithmetic address generation, global assignments, primary and secondary call-result uses, and the unconditional terminal cycle.

In particular, the representation distinguishes three address-generating-global reads before clearing, three reset-selector observations with different subsequent uses, and multiple scratch observations separated by calls and writes. These distinctions are behavioral evidence, not interchangeable descriptions of one stable state.

Annotations report removed unreachable regions and overlapping global symbols. They limit confidence in completeness and layout; they do not establish behavior for omitted regions.

No runtime execution or runtime tests have been performed. Acceptance examples are conditional deductions, not observed outcomes.
