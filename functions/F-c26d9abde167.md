<!-- Trusted provenance: F-c26d9abde167; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c26d9abde167

## Purpose

F-c26d9abde167 performs an extended sequence of dependency calls, value extractions, memory observations, and memory publications, followed by a repeating call-and-write region with no represented normal exit.

The established behavior is publication and propagation of state. Published values include explicit input bits, dependency results, retained observations, selected bit fields, scaled quantities, and zero. Destinations include low absolute addresses, byte-selected addresses, and addresses calculated from dependency-produced values.

No application-level purpose is established. Offsets and scaling factors do not establish an object model, protocol, allocator, device interface, or ownership scheme.

This contract distinguishes:

- **Established static evidence:** behavior supported by the supplied representation, conditional on reaching the operation.
- **Inferred intent:** interpretation that is not an acceptance requirement.
- **documented_only:** unresolved behavior or environmental requirements.

All described sequencing assumes preceding calls return normally and preceding accesses complete. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---|---|
| First input | 32 bits; signedness unspecified | Forwarded to the initial dependency and subsequently stored unchanged through an explicitly 32-bit destination. |
| Second input | 32 bits; signedness unspecified | Forwarded to the initial dependency; no later direct use is represented. |
| Third input | Unsigned 32 bits | Forwarded unchanged and logically shifted right by four; also participates in the earliest selector-location calculation. |

The first input is not established to be an address, handle, scalar, or owned resource. Publishing its bits does not establish copying any designated storage.

### Ambient inputs

The routine also consumes:

- An incoming execution-context value that determines the initial call target.
- Dependency return values, including values represented as 64-bit result pairs.
- Additional result-channel values not explained by the explicit interfaces.
- Incoming stack-resident data beyond the three explicit inputs.
- Existing memory at absolute and calculated locations.
- Memory changes made by intervening dependencies.

The complete calling convention is **documented_only**. The three explicit inputs are not a complete description of effective input state.

### Completion and output

No explicit return value or normal return is represented. If execution reaches the terminal repeating region and its calls and accesses continue completing normally, execution remains in that region indefinitely.

There is no represented success code, failure code, returned object, or completion notification. Dependency-driven termination, faults, and exceptional transfers remain **documented_only**.

### Width and arithmetic rules

Explicitly typed indirect accesses establish byte or 32-bit operations where specified below. This does not establish the widths of accesses through undeclared overlapping global symbols.

In particular:

| Absolute location | Established operation | Unresolved property |
|---|---|---|
| `0x2A` | Assignment of zero to the represented symbol | Store width and affected byte extent |
| `0x74` | Evaluation of the represented symbol, followed by conversion to an unsigned byte | Memory-read width and original value width |
| `0x3C` | Evaluation of the represented symbol, followed by conversion to unsigned 32 bits | Memory-read width and original value width |

Conversion width is not evidence of memory-access width.

Unsigned 32-bit calculations wrap modulo \(2^{32}\); unsigned right shifts insert zeros. Byte publications retain the numeric low eight bits of their converted source. A represented 64-bit result can supply distinct lower and upper 32-bit portions.

Some scaling and left shifts instead use signed 32-bit intermediates. Overflow, negative signed left shifts, and out-of-range unsigned-to-signed conversions are **documented_only** where their executable meaning is not established. This contract does not replace them with guaranteed wrapping arithmetic.

Byte order, alignment requirements, and physical access decomposition are unresolved.

## Behavior

### Ordering, retention, and interference

Calls are observable boundaries. Their unknown implementations may change memory subsequently observed or overwritten by this routine. No preservation of globals, referenced storage, or ownership is assumed.

A fresh read after calls must use the newly observed value. A retained value or address remains the routine’s selected value unless the represented body replaces it. Retaining an address does not retain the contents subsequently read through that address.

Address families are not guaranteed disjoint. Calculated fields, low absolute addresses, stack-exposed storage, and selector-selected destinations may overlap. Such overlap can affect later observations.

Repeated writes remain distinct required operations even when they nominally publish identical values to identical destinations: dependencies between them may observe or alter that state.

### Initial input and scaled-field publications

The initial dependency receives four explicit arguments in order: first input, second input, third input, and third input logically shifted right by four.

After further calls, a dependency-produced signed quantity selects an explicitly 32-bit destination by four-times scaling and displacement `0x14`. That destination receives the first input.

The following initial publications alternate between two address families:

- A dependency-produced quantity scaled by sixteen, then displaced by `0x14`, receives four times that same quantity.
- A separately dependency-selected quantity scaled by four, then displaced by `0x14`, receives the previously retained scaled value.

Calls separate these publications. One intervening call receives three identical retained scaled arguments and, in its fourth explicit position, the third input shifted right by four.

The two families must not be collapsed into one common field. Scaling, selectors, and retained values differ.

### Selector-selected byte writes

A recurring operation reads an unsigned selector byte and writes one byte at the absolute address equal to that selector plus `0x11`.

Therefore, the selected destination is always within `0x11` through `0x110`, inclusive:

- Selector zero chooses `0x11`.
- Selector `0xFF` chooses `0x110`.
- No null rejection or sign extension is represented.

The earliest selector location is one beyond the unsigned product of the third input and `0x100000`. Only the input’s low twelve bits survive this multiplication. The associated published byte comes from a dependency result shifted left by two.

Later selector-selected writes publish zeros, scaled low bits, extracted higher fields, or stack-derived values. Repeated use of the same selector location does not imply reuse of its previous byte: the body frequently rereads it after calls.

### Absolute state and narrowing publications

An early assignment sets the represented symbol at `0x2A` to zero. It precedes another selector-selected zero write. The assignment does **not** establish a 32-bit store or a four-byte cleared region; its access width is **documented_only**.

The represented byte at absolute address one is read and retained as an unsigned base. Initially, zero is written at that base plus `0x11`. Later, an explicit 32-bit read at that retained base plus `0x74` supplies the low byte written at the retained base plus one.

A separate dependency-derived, four-times-scaled base is retained across calls. Two publications each perform a fresh explicit 32-bit read at that base plus `0x74`, then publish its low byte at that base plus one. The base is reused; the read value is not.

Elsewhere, the symbol at absolute `0x74` is evaluated and converted to an unsigned byte, which replaces the represented byte at absolute address one. The source access width at `0x74` remains unresolved. This operation is distinct from the explicitly 32-bit indirect reads at calculated bases plus `0x74`.

Subsequent zero publications reread the absolute-address-one selector after intervening calls.

### Related scaled fields and replacement

A middle region retains an unsigned dependency-produced quantity and derives multiples of eight, sixteen, thirty-two, sixty-four, and one hundred twenty-eight.

Its ordered effects include:

- Publication of a scaled byte at a dependency-selected base plus `0x11`.
- Publication at the eight-times-scaled base plus `0x0D`.
- Later replacement of that `0x0D` byte with another extracted value.
- Repeated byte publications at absolute address one.
- Explicit 32-bit publications at displacement `0x34` from the sixteen-, thirty-two-, sixty-four-, and one-hundred-twenty-eight-times-scaled bases.

For each of the four `0x34` destinations, a dependency-derived scaled word is initially stored and later replaced with the upper 32 bits of another dependency result. Calls intervene. Each associated byte publication precedes its corresponding word publication.

The absolute-address-one destination follows from a retained quantity explicitly set to zero before multiplication by `0x100000`; it does not depend on dependencies preserving memory there.

A later sixteen-times-scaled `0x14` destination first receives an earlier retained scaled value and is subsequently cleared at the same retained destination.

Other paired word publications write a calculated base at displacement `0x24`, then a scaled retained value at displacement `0x14`. One such base retains thirty bits and shifts them right by twenty, yielding zero through 1023. These destinations are not necessarily aligned.

### Conditional selection

A represented condition tests only the low thirty bits of a 64-bit dependency result.

If any tested bit is nonzero, a retained unsigned working value becomes zero. This zero is derived from a previously explicit zero assignment. If all tested bits are clear, the previous working value remains selected.

The branch neither suppresses the following selector-selected byte publication nor exits the routine. The upper 32 bits of the same dependency result are subsequently passed to another dependency.

A nonzero upper half alone therefore does not select the zero replacement.

### Block observations and extracted fields

A later block base is calculated by retaining eleven bits of an unsigned quantity and shifting left by sixteen. Its possible values are multiples of `0x10000` from zero through `0x07FF0000`.

Three explicit 32-bit reads occur in this order, without an intervening dependency call:

1. Base plus eight.
2. Base plus sixteen.
3. Base plus zero.

The value from displacement eight supplies an initial low-byte publication and, after calls, another publication derived from logical right shift by twenty-two. These publications retain the original value rather than rereading the block field.

The displacement-zero value supplies a scaled selector-location base. The displacement-sixteen value is logically shifted right by five before subsequent scaling.

Another dependency-produced byte is shifted left by two and published at three beyond a retained five-bit field. That address lies from three through 34. The signedness of the byte and the meaning of a negative signed left shift remain unresolved where applicable. A following selector-selected publication writes the five-bit field itself.

These observations establish selected fields and access order, not a complete record layout.

### Stack-derived publication and linking effects

Two incoming stack-resident values contribute byte publications:

- One is interpreted as unsigned 32 bits and shifted right by twenty-seven, supplying its top five bits.
- Another supplies its low eight bits.

For the first publication, the absolute-address-one selector is read and retained. For the second, that selector is read again after calls and may choose a different destination. Subsequent dependency arguments still use the earlier retained selector and its scaled forms.

A later selector byte is retained and used for a zero publication. After calls, it is stored as an explicit 32-bit value through a dependency-indexed destination within a calculated base. A following explicit 32-bit store publishes that calculated base at displacement `0x14` from four times the retained selector. The indexed store occurs first.

Additional operations include:

- Publishing the upper ten bits of a retained 32-bit value after scaling by four.
- Clearing displacement `0x24` before reading displacement `0x74`.
- Propagating retained scaled values through further `0x14` destinations.
- Publishing scaled low bits and separately extracted higher fields through freshly read selectors.
- Repeating selector-selected zero writes across calls.

An internal stack slot is explicitly assigned before its address is passed to two dependencies. Their argument prefixes differ, but both receive that same slot address. They may modify or retain it; their contracts are unknown. No later direct reread establishes a returned output-buffer value.

### Bounded dependency call and retained-result propagation

F-de87e5a99b91 receives three equal explicit arguments. Each is an unsigned multiple of eight from zero through 120.

After additional calls, the lower 32 bits of a dependency result are retained and stored at the bounded argument plus `0x74`. Later, the same retained lower portion is stored at a separately dependency-selected, four-times-scaled destination plus `0x74`.

Subsequent regions publish extracted dependency fields through sixteen-times-scaled and four-times-scaled `0x14` destinations. Calls separate their construction and propagation.

The symbol at absolute `0x3C` is evaluated once and converted to unsigned 32 bits. That retained converted value is published twice through the same retained, explicitly 32-bit destination, with calls between publications. The second publication does not reread `0x3C`. Neither the conversion nor the destination widths establish the source access width.

### Later retained-field exchange

Two later explicit 32-bit reads require separate treatment.

An **earlier retained field** is read from a four-times-scaled base plus `0x14`, after a store to a sixteen-times-scaled destination. Calls then intervene before restoration of the previously published scaled value.

A **later retained field**, read through another four-times-scaled `0x14` destination, is subsequently shifted logically right by eight and directly stored back through its retained destination.

The earlier retained field has different uses:

- Its logical right-shift-by-sixteen value is forwarded to unknown dependencies.
- That extracted value remains involved in subsequent calculations.
- Its logical right-shift-by-eight value, multiplied by eight, supplies calculated addresses and dependency arguments.
- Its top byte is eventually published as a 32-bit value through a dependency-selected `0x14` destination.

No direct store of the earlier field’s shift-by-sixteen value is established. Any publication of that particular value by a dependency is **documented_only**.

Some calculated destinations receive their own calculated base. Others are written, exposed to intervening calls, and later restored using retained values.

Near the end, a byte is published at absolute `0x1C` or `0x1D`. The address depends on the original earlier retained field’s top bit after successive unsigned shifts. This write precedes a separate selector-selected zero write.

### Terminal repeating behavior

Before loop entry, a new unsigned dependency result is restricted to thirty bits and shifted right by twenty-five, producing zero through 31. A dependency receives twice that bounded value.

Each represented iteration contains:

- A leading call with a retained first argument and an unsigned second argument shifted right by eight.
- Further dependency calls.
- A fresh selector-byte read and selector-selected zero write.
- Further calls supplying state for the next iteration.

The first leading call’s second argument is zero because the initial quantity is at most 31.

Subsequent iteration state is assigned from a signed left shift by twenty-six. Its semantics outside the defined signed range are **documented_only**. Under a conditional 32-bit bit-pattern interpretation, only six source bits survive that shift, and the subsequent right shift by eight produces a value with eighteen low zero bits.

The selector location uses a retained pre-loop quantity, not each iteration’s newly produced state. Its address calculation includes signed scaling, so unrestricted wrapping is not established. The selector byte is nevertheless read anew on every iteration.

No break, timeout, normal return, or explicit error exit is represented.

## Side effects

Direct effects include byte and explicit 32-bit stores, plus an unresolved-width zero assignment at `0x2A`. Explicit 32-bit indirect reads coexist with unresolved-width symbol evaluations at `0x74` and `0x3C`.

Dependency side effects are additional and unconstrained by available contracts. Dependencies may alter later-read memory or previously written destinations.

There is no represented transaction, rollback, recovery, or restoration-on-failure policy. Earlier writes may remain observable if a later call fails to return or an access faults.

The represented order does not establish atomicity, synchronization, volatile semantics, or inter-thread memory ordering.

No direct allocation or release is identified. This does not establish that dependencies neither allocate nor release storage. Ownership and lifetime consequences of stored values, address components, dependency results, and the exposed stack address are **documented_only**.

No direct validation establishes valid call targets, mapped memory, alignment, writable destinations, bounds, or null rejection. Fault-free execution requires the environment to support every reached operation, including low absolute addresses. Input restrictions alone cannot guarantee this because dependencies supply many address components.

No explicit error status or diagnostic policy is represented.

## Dependencies

### F-de87e5a99b91

One represented call supplies three equal 32-bit arguments, each an unsigned multiple of eight from zero through 120. No directly consumed return value is identified.

Purpose, hidden inputs, preservation guarantees, ownership effects, memory effects, and termination behavior are **documented_only**.

### Unresolved dependencies

No supplied opaque IDs identify the other dependencies. Most targets are calculated; another is fixed. Their identities must not be invented or inferred from similar call shapes.

These dependencies supply ordinary results, paired 32-bit portions of represented 64-bit results, and additional result-channel values. No global-preservation, memory-retention, ownership, or release guarantee is established.

Forwarding a value to one of these dependencies is not evidence that the dependency publishes it to memory.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Input forwarding.** Third input `0x12345678` supplies `0x12345678` and `0x01234567` in the initial call’s third and fourth explicit positions.

2. **Unsigned address reduction.** Third inputs zero and `0x00001000` choose the same earliest selector location. Their initially forwarded arguments still differ.

3. **Selector boundaries.** Selector zero chooses `0x11`; selector `0xFF` chooses `0x110`.

4. **Byte narrowing.** An initial unsigned dependency result of `0x41`, shifted left by two, supplies byte `0x04`.

5. **Unknown-width zero assignment.** On reaching the `0x2A` assignment, zero is assigned before the following selector-selected zero write. Acceptance must not require four bytes to be cleared.

6. **Unknown-width source conversion.** If evaluating the symbol at `0x74` produces numeric value `0x1234`, its unsigned-byte conversion supplies `0x34` to absolute address one. This does not establish a 32-bit source read.

7. **Conditional boundary.** Result `0x0000000100000000` leaves the conditional working value unchanged; result `0x0000000000000001` selects zero.

8. **Fresh selector after calls.** Successive selector reads of three and seven choose destinations `0x14` and `0x18`, even when both publications are zero.

9. **Retained converted observation.** If the single evaluation at `0x3C` converts to unsigned value `0xAABBCCDD`, both associated explicit 32-bit publications use that value despite intervening changes at `0x3C`. The source read width remains unresolved.

10. **Distinct shifted-field uses.** A later retained field of `0xAABBCCDD` supplies direct publication `0x00AABBCC` after right shift by eight. An earlier retained field of `0x11223344` supplies dependency argument `0x00001122` after right shift by sixteen; no matching direct publication of `0x00001122` is required.

11. **Bounded call.** A relevant four-bit field of fifteen causes F-de87e5a99b91 to receive 120 in all three explicit positions.

12. **Terminal entry.** Every permitted initial five-bit loop quantity produces zero as the first leading call’s second argument. Continued normal calls do not produce a represented normal return.

## Uncertainties

The following remain **documented_only**:

- Completeness and executable accuracy of represented control flow.
- Complete calling convention, ambient inputs, and additional result channels.
- Access widths and affected storage extents of the undeclared overlapping symbols at `0x2A`, `0x74`, and `0x3C`.
- Signed overflow, signed left shifts, and out-of-range signed conversions.
- Byte order, alignment, mapped ranges, and special-memory behavior.
- Unmapped dependency identities and contracts.
- Dependency-mediated publication of forwarded values, including the earlier retained field shifted right by sixteen.
- Ownership, release, retention, and lifetime effects across calls.
- Concurrency, reentrancy, synchronization, and atomicity.
- Application-level meaning and any actual exit absent from the representation.

Interpreting these operations as encoded links or structured state updates is **inferred intent**, not established behavior.

## Evidence

This contract uses the supplied static representation and opaque dependency mapping as evidence. The prior draft and feedback are not independent behavioral evidence.

Explicit indirect access types support the specified byte and 32-bit operations. Missing declarations for overlapping global symbols prevent deriving their memory-access widths from assignments or conversions alone.

The later exchange region distinguishes a direct store of one retained field shifted right by eight from dependency arguments derived from another field shifted right by sixteen. Subsequent calculations and top-byte publication do not establish direct publication of that shift-by-sixteen value.

The representation reports instruction-recovery problems, removal of unreachable regions, and overlapping global storage. These notices limit confidence in recovered reachability and layout; they do not justify invented control flow, access widths, or independent global objects.

No executable, dependency implementation, caller, or runtime trace was inspected. No runtime tests have been performed.
