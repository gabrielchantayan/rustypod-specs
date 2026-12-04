<!-- Trusted provenance: F-dec83ea376f2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dec83ea376f2

## Purpose

F-dec83ea376f2 performs an ordered, state-dependent sequence of indirect calls and memory accesses, then enters an unconditional repeating phase. The supplied representation contains no normal return path.

**Established static evidence:** accesses include 8-bit stores, 16-bit stores, and 32-bit reads and writes. Destinations depend on explicit arguments, unresolved entry state, shared-state observations, memory contents, and dependency results. Repeated stores and fresh reads occur throughout.

**Inferred intent:** portions resemble initialization, command submission, or continuous servicing. No particular device, protocol, object model, or application operation is established.

This contract describes the supported observable behavior without recasting uncertain numeric addresses as conventional buffers or assigning semantics to unresolved dependencies.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque quantity | No explicit use in the supplied body. |
| Second | 32-bit opaque quantity | No explicit use in the supplied body. |
| Third | Address represented as a pointer to a signed 16-bit quantity | Direct halfword destination and numeric operand for address calculations. |
| Fourth | 16-bit opaque quantity | Value for several opening halfword stores. |

The absence of explicit uses of the first two arguments does not resolve their significance to the underlying calling convention.

The third argument is not established to designate an array. Permission to access two bytes at that address is insufficient: additional destinations include its numeric address multiplied by 2, 64, and 128.

### Additional entry state

The representation consumes three quantities not defined by the explicit interface:

- A value contributing to the first indirect-call target.
- A 32-bit quantity shifted left by four for the first call.
- A signed 16-bit quantity shifted left by five for opening stores.

Their origins and calling-convention roles are **documented_only**. They cannot be replaced with zero or identified with explicit arguments.

### Outputs, errors, and preconditions

There is no explicit result, error code, output length, or ownership-transfer result. No ordinary completion is visible.

Reaching any later operation requires all preceding calls to return and all preceding accesses to succeed. Computed call targets and destinations must be executable or accessible as appropriate. The body supplies no visible null check, bounds check, alignment check, recovery handler, or rollback.

A null third argument is not an optional-input convention. A dependency may fail to return, and an access may fault; neither event is visibly converted into an error return.

## Behavior

### Widths and descriptive notation

**P** denotes the numeric representation of the third argument. Address formulas below describe byte addresses, not element offsets.

Most arithmetic and represented addresses use 32-bit quantities. Halfword stores retain 16 bits; byte stores retain 8 bits. Some dependency results are represented as 64-bit aggregates whose low and high 32-bit portions are consumed separately. That representation does not establish the actual dependency signatures.

Explicit unsigned right shifts are logical. A byte read used as a selector is unsigned, ranging from 0 through 255.

Portable overflow behavior is not established for every signed multiplication or left shift. Consequently, address formulas involving overflow are conditional on target arithmetic semantics; this contract does not impose universal modulo-32-bit wrapping.

The following descriptive shared-state labels identify access roles, not source identifiers or guarantees of disjoint storage:

| Label | Role and width evidence |
|---|---|
| Shared address quantity | Read as a 32-bit integer during early clearing. |
| Repeated-clear location | Repeatedly assigned zero; underlying width and overlap unresolved. |
| Shared working location | Initially and later cleared; subsequently consumed as 32-bit quantities. Underlying declaration and overlap unresolved. |
| Shared direct-address source | Read separately for three direct byte-store destinations. Its declared width is not supplied; some observations are explicitly converted to unsigned 32 bits. |
| Fixed shared word | Three distinct 32-bit read observations. |
| Shifted-result location | Receives an unsigned dependency result shifted right by 18; underlying storage declaration unresolved. |

### Opening calls and halfword stores

Four indirect calls precede the first explicit store:

1. A call with twice P and the additional 32-bit entry quantity shifted left by four.
2. A call with no explicit arguments.
3. A call with twice P in both represented argument positions.
4. Another call with no explicit arguments.

The opening halfword stores then occur in this order:

| Order | Destination | Value |
|---|---|---|
| 1 | 2 × P | Fourth argument |
| 2 | P | Low 16 bits of the signed entry quantity shifted left by five |
| 3 | 128 × P | Fourth argument |
| 4 | 64 × P | Same shifted entry quantity as store 2 |

Seven further pairs follow. Each pair writes first at 128 × P, then at 64 × P. The first destination receives the fourth argument in the first three pairs and zero in the last four. Every second destination receives the low 16 bits of P shifted left by seven.

These are eighteen ordered halfword stores. Aliasing or device-sensitive memory can make individual writes significant even when final contents agree.

### First shared-state clearing phase

Three separate observations of the shared address quantity precede the six clearing stores:

- The first observation is captured for the final four stores.
- The second observation determines a destination scaled by 32.
- The third observation determines a destination scaled by 64.

The six halfword zero stores occur at:

1. 64 times the third observation.
2. 32 times the second observation.
3. 1,048,576 times the first observation.
4. 524,288 times the first observation.
5. 1,048,576 times the first observation again.
6. 524,288 times the first observation again.

Thus, the first two stores do not explicitly share the snapshot used by the last four. Consolidating all three reads would require an additional stable, ordinary, nonvolatile-memory assumption.

The repeated-clear location is then assigned zero. Subsequent call groups interleave further clears with zero arguments, shifted dependency results, and duplicated arguments. A clear establishes an assignment event, not preservation of zero across later dependencies.

### Dependency-derived halfword accesses

The middle prefix repeatedly forms 32-bit address quantities from high 32-bit result portions shifted left by 16. Calls consume result portions and shifted forms before halfword stores use the derived addresses.

Recurring destinations include:

- Twice a derived address.
- The derived address itself.
- The address plus its low 24 bits logically shifted right by 14.
- 256 times the address.
- A dependency-produced offset plus 256 times the address.

Values include zero, narrowed shifted addresses, previously captured halfwords, and a narrowed bit-field expression. Ordering includes twice-base stores separated by another store, offset stores before scaled-base stores, and repeated base clears.

Under a valid 32-bit interpretation, an address formed by a left shift of 16 has zero low 16 bits. Narrowing that address, or its further left shifts by eight or ten, therefore produces zero. This constrains stored values, not destination addresses. The separate bit-field-derived halfword is not generally proven zero.

The last derived-address group also writes through an address obtained from a masked right shift, repeats stores at twice the derived address and its base, and performs four scaled zero stores before another clear of the repeated-clear location.

### Literal-zero and returned-address clearing

A later phase establishes zero-valued local arithmetic state and passes zero-derived arguments through several calls. Under the represented local-state model, twelve following halfword stores all write zero to numeric address zero. No explicit local reassignment supplies a nonzero destination.

Execution therefore cannot reach later phases on an environment where the first such access necessarily faults, unless behavior outside the supplied representation changes execution. No visible handler converts that fault into normal completion.

After another clear of the repeated-clear location, dependency results supply further destinations:

- One result supplies two zero halfword stores: twice the returned address, then the address itself.
- Three subsequent output-state groups each supply four zero halfword stores, alternating twice-address and address.
- A fourth output-state group supplies two such stores.

The additional output-state addresses are not established to be ordinary primary return values.

The shared working location is then assigned zero through a zero-derived expression.

### Byte-selected stores and computed word accesses

A long phase mixes calls with unsigned byte-selector reads. A selector’s numeric value, plus 17, becomes a byte-store destination. This family therefore targets numeric addresses 17 through 272 inclusive, rather than offsets within a separately supplied buffer.

Selector-read addresses use several scales and offsets, including scaled quantities plus one. Stored bytes include zero, narrowed shifted dependency results, low bytes of 32-bit memory reads, and narrowed unsigned quantities shifted right by 22.

Fresh selector reads after calls remain distinct observations. Both the selected destination and data read from other memory may change.

Computed 32-bit accesses frequently use a scaled base plus 20. Scales include 4 and 16, with other shifts and multipliers also present. These establish four-byte accesses, not a structure definition, field meaning, capacity, or valid index range.

Other observed access shapes include:

- Direct byte stores at base-plus-17 and base-plus-one.
- A byte store at a computed base plus 28.
- Paired 32-bit reads at offsets zero and four, with the address at offset 12 passed to dependencies.

The paired reads are descriptor-like only in shape. No ownership or object layout beyond those accesses is established.

### Shared working location: separate snapshots

The shared working location has three meaningful later observations; they are not one preserved zero or a reusable snapshot.

**First observation.** After intervening calls and computed writes, the location is captured before another call sequence. That captured value eventually supplies a computed 32-bit store after a left shift by five. A dependency changing the shared location after capture does not, under the represented dataflow, replace that captured store value.

**Second observation.** Much later, the location is explicitly cleared again. Calls then occur, followed by a computed 32-bit zero store. Only after that store is the location read into a new unsigned 32-bit snapshot.

Further calls precede use of this second snapshot. It supplies:

- A byte store containing its low eight bits.
- A later byte store containing bits 22 through 29.
- Call arguments derived by left shifting it by two and logically right shifting it by six.

Neither snapshot is guaranteed to contain zero: calls and possibly aliasing writes intervene between clears and reads.

**Third observation.** After additional calls, direct-address-source use, a computed 32-bit read, and a computed word store, the shared working location is read afresh. This observation determines a destination scaled by 33,554,432, with 20 added. Subsequent calls precede the 32-bit store to that retained destination.

The third observation is independent of the second snapshot used for byte data.

### Shared direct-address source: three distinct reads

Three byte stores use the shared direct-address source itself, not an unsigned-byte selector:

1. An earlier observation, converted to unsigned 32 bits, supplies a destination at that observed value plus 17 for a zero byte store.
2. After the second shared-working-location snapshot and further calls, a fresh observation supplies a destination at that value plus 17 for the low byte of the captured working quantity.
3. After another call sequence, a further fresh observation, converted to unsigned 32 bits, supplies a destination at that value plus 17 for the captured working quantity logically shifted right by 22 and narrowed to a byte.

The supplied declarations do not establish the direct-address source’s underlying width. These destinations must not inherit the selector family’s 17–272 range.

The third observed address-source value is retained across subsequent calls. A 32-bit read then occurs at 64 times that retained value. Its result supplies a computed word store and later dataflow. This is neither a fresh address-source read nor a byte-selector read.

### Fixed shared word: three observation points

The fixed shared word is read separately on three occasions:

1. After a computed word read and a direct byte assignment of 8 at a retained base plus 17, the first word observation supplies an argument to a dependency.
2. Following intervening calls and a byte assignment of 5 at that same base-plus-17 destination, a fresh word observation supplies an argument to a different call.
3. Much later, after further calls and memory accesses, a third observation supplies the value for a computed 32-bit store at eight times a dependency-derived quantity plus 20.

The first two observations are call inputs; the third is store data. Reusing an earlier observation is not supported.

A subsequent 32-bit read occurs at a computed address plus 68, after another dependency sequence. Its value supplies another computed word store. That computed read is distinct from all three fixed-word observations, even if a particular execution makes their addresses or values coincide.

### Late state and terminal repetition

The shifted-result location receives an unsigned 32-bit dependency result logically shifted right by 18. At that assignment the value lies between 0 and 16,383. Later dependencies prevent treating this as a lasting shared-state invariant.

Further computed word writes and selector-based stores lead to the terminal loop. Immediately before entry, a dependency-derived quantity shifted left by two is narrowed to a byte and stored at a byte-selected destination.

Each iteration contains ten ordered indirect calls:

- After the first five calls, the selector byte is read again and a byte is written to its numeric value plus 17.
- The remaining five calls produce the shifted quantity used by the next iteration’s call arguments.
- The separate captured quantity supplying the loop’s byte-store data is set to zero at every iteration’s end.

The first loop byte store therefore contains bits 22 through 29 of the initially captured unsigned quantity. Later iterations store zero under the represented local-state model. Selector reads still occur on every iteration.

There is no visible exit condition, cancellation check, bound, or return.

## Side effects

Memory effects extend beyond the third argument’s address and include numeric address zero and low-address selector destinations. No disjointness among destinations or shared storage is established.

The contract preserves individual access widths, repeated writes, separate shared-state observations, capture timing, and dependency boundaries. It does not guarantee ordinary RAM semantics, atomicity, synchronization, or exclusive access.

No explicit allocation or release is identified. Dependencies may allocate, release, retain, or mutate memory. Passing an address is not evidence of ownership transfer; continued use does not prove that a dependency preserved validity. No global-preservation guarantee is supplied.

Partial effects remain observable if a later call does not return or an access fails. No rollback is visible.

## Dependencies

Only F-dec83ea376f2 has a resolved opaque function ID in the supplied mapping.

**F-opaque-001** is a documentation-only label for the unresolved indirect-dependency set. It does not assert that the call sites reach one function.

Members of this set visibly receive zero, shifted, duplicated, address-like, and memory-derived arguments. Results are consumed as 32-bit quantities, paired 32-bit portions, or additional output state.

Identities, complete signatures, side effects, termination, ownership, and preservation rules remain **documented_only**. Calls with no explicit arguments are not presumed pure or independent of machine state.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Opening order and width.** Given returning calls and writable destinations, a fourth argument of hexadecimal BEEF is stored as a 16-bit quantity first at 2 × P. The store at P follows. Byte order remains unspecified.

2. **Independent early observations.** If the shared address quantity is observed as 1, then 2, then 3, the six clearing destinations are 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288, assuming the stated arithmetic is supported.

3. **Selector versus direct source.** A selector byte of hexadecimal FF selects address 272. A shared direct-address-source observation of 4,096 instead selects address 4,113; it is not truncated to a selector byte.

4. **Capture across calls.** If the first shared-working-location snapshot is 3 and a later dependency changes the location to 7, its delayed left-shift-by-five word store contains 96, subject to the represented local-state model.

5. **Fresh late working observation.** If the second working snapshot is 5 but the third observation is 1, the retained byte data derives from 5 while the later scaled word destination is 33,554,452.

6. **Retained direct-address observation.** If the three direct-address observations are 100, 200, and 300, their stores target 117, 217, and 317. The later retained-source word read targets 19,200, even if a dependency subsequently changes that shared source.

7. **Fixed-word rereads.** If the fixed word is observed as 11, 22, and 33, the two calls receive 11 and 22 respectively, and the later computed store receives 33. The subsequent computed read at plus 68 supplies its own independently observed value.

8. **Literal-zero phase.** If execution reaches this phase with the represented local state, twelve halfword zero stores target address zero. A fault is not visibly handled as an error return.

9. **Loop transition.** If the initial captured loop quantity has bit 22 set and bits 23–29 clear, the first loop byte store contains 1. Later loop stores contain zero; their selector reads remain fresh.

10. **No normal completion.** If every access succeeds and every dependency returns, execution continues in terminal repetition rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and completeness of the apparent interface.
- Origins of entry state and additional dependency output state.
- Exact overflow, alignment, byte-order, and fault semantics.
- Underlying width of the shared direct-address source and incompletely declared shared storage.
- Shared-storage overlap and destination aliasing.
- Ordinary-memory, device-memory, or representation-artifact status of computed addresses.
- Dependency identities, signatures, global preservation, ownership, and memory-validity guarantees.
- Completeness of the supplied control-flow representation.

The unconditional loop is established statically. Reachability, continued successful execution, and resistance to external interruption are not established.

## Evidence

This contract derives from static inspection of the supplied function representation, not from the prior draft or feedback as independent authority.

Evidence includes explicit access widths, ordered reads and writes, separate shared-state observations, retained snapshots, result-part extraction, narrowing, and unconditional terminal repetition.

Annotations concerning removed unreachable regions and overlapping shared symbols limit interpretation; they do not establish intended behavior.

No dependency bodies, implementation access, or runtime observations were available. No runtime tests have been performed.
