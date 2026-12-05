<!-- Trusted provenance: F-6e04adee93d5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6e04adee93d5

## Purpose

F-6e04adee93d5 performs an ordered sequence of indirect calls and memory accesses, then enters an unconditional loop. The supplied static representation establishes no higher-level application purpose.

The function is not adequately characterized as a memory clear. Its writes include input bits, address fragments, dependency results, and memory-derived values as well as zero. Repeated accesses and intervening calls remain significant even when successive stores have identical values.

**Established static evidence:** there is no visible normal return. If all preceding calls return and all memory accesses complete, execution reaches a loop without a visible exit.

**Inferred intent:** low-level initialization or state programming is plausible, but unproven. Small absolute addresses, implicit entry state, and unresolved indirect-call signatures limit application-level interpretation.

This contract describes the visible execution trace. It does not replace suspicious address expressions with conventional array operations or infer missing dependency guarantees.

## Interface

### Explicit inputs

| Input | Displayed representation | Visible use |
|---|---|---|
| First argument | 32-bit opaque quantity | No explicit use |
| Second argument | 32-bit opaque quantity | No explicit use |
| Third argument | Pointer to a signed 16-bit quantity | Used as a numeric address, as the basis of scaled addresses, and as a direct halfword destination |
| Fourth argument | 16-bit opaque quantity | Repeatedly stored during the initial write phase |

The first two arguments’ absence from explicit expressions does not establish their irrelevance under the actual calling convention.

The following are independent specification labels:

- **P:** numeric address of the third argument.
- **V:** fourth argument’s 16-bit pattern.
- **H:** implicit entry-state quantity displayed as signed 16-bit.
- **W:** implicit entry-state quantity displayed as a 32-bit integer.
- **L:** implicit entry control state used to derive the first call target.
- **S1–S5:** symbolic global storage roles described below. These labels do not establish physically disjoint storage.

### Outputs and completion

No explicit result value or successful completion event is visible.

Observable output consists of calls, memory reads, memory writes, and continued execution. There is no promised final memory image: dependencies can change memory, and the terminal loop continues accessing it.

A dependency that does not return prevents later operations from being reached. An invalid access has no specified recovery outcome.

### Widths and arithmetic

Visible memory accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are displayed as 64-bit quantities whose low and high 32-bit portions are consumed separately.

All address offsets in this contract are measured in bytes. Scaling P by two means scaling its numeric address, not advancing by two elements.

Halfword stores retain the low 16 bits of the assigned quantity; byte stores retain the low eight bits. Neither signed display types nor narrowing assignments establish saturation or range validation.

Address calculations appear to use a 32-bit target model. Arithmetic consequences stated below use that bit-vector interpretation. Exact signed-overflow, signed-left-shift, pointer-conversion, and address-wrap behavior remains **documented_only**. A replacement must not silently substitute unbounded mathematical addresses for the displayed machine-width calculations.

### Preconditions and ownership

Progress requires executable indirect-call targets, suitable implicit entry state, and readable or writable locations for each executed access at its displayed width. Alignment requirements depend on the unknown execution environment.

There are no visible bounds, null, alignment, or executable-target checks.

No ownership transfer, allocation extent, lifetime guarantee, or release obligation is established for an argument, derived address, or dependency result. Passing an address to a dependency does not itself establish whether that dependency reads, writes, retains, or releases it.

## Behavior

### Entry calls

Four indirect calls precede the initial direct stores.

The first receives twice P and W shifted left by four bits. A call without displayed explicit arguments follows. The third receives twice P in both displayed argument positions, followed by another call without displayed explicit arguments.

The first target depends on L. Later targets are calculated from constants and relative offsets. Target proximity does not establish shared identity or behavior.

No initial direct store is reached unless all four calls return.

### Initial halfword writes

Define **A** as the low 16 bits of H shifted left by five, and **B** as the low 16 bits of P shifted left by seven.

The initial phase contains 18 distinct halfword-write events:

| Event | Byte address | Stored 16-bit pattern |
|---:|---|---|
| 1 | 2P | V |
| 2 | P | A |
| 3 | 128P | V |
| 4 | 64P | A |
| 5–10 | Three pairs, each at 128P and then 64P | V and then B |
| 11–18 | Four pairs, each at 128P and then 64P | Zero and then B |

Repeated destinations do not permit collapsing this trace into its last values. Aliasing, shared memory, or device mappings can make every write observable.

No bounded-array interpretation or sufficient allocation size is established for these scaled addresses.

### Three global-read expressions and six zero stores

The next phase contains **three separate read expressions of S1**, not one established snapshot.

Their visible evaluation order and retained uses are:

1. The first read captures a value, **G1**, retained for the final four stores.
2. The second read obtains **G2**, used to form and retain the address 32G2.
3. The third read obtains **G3**, used to form the address of the first zero store, 64G3.

The six halfword zero stores then occur in this order:

| Event | Byte address |
|---:|---|
| 1 | 64G3 |
| 2 | 32G2 |
| 3 | 1,048,576G1 |
| 4 | 524,288G1 |
| 5 | 1,048,576G1 |
| 6 | 524,288G1 |

Thus, the earliest captured value controls the final four writes, while the latest read expression controls the first write. The second store uses the previously formed address; it does not perform another displayed read of S1.

There is no intervening dependency call among these three read expressions. Nevertheless, equivalence to one shared value requires an established storage-stability assumption. The representation alone establishes neither physical load coalescing nor volatile-load semantics.

After the six stores, S2 is assigned zero.

### Call-driven setup

Several indirect-call chains follow, with further zero assignments to S2 at phase boundaries.

Arguments include zero-filled groups, prior dependency results, and shifted forms of those results. Some calls have no displayed explicit arguments but yield later-used results. Others consume the low and high halves of displayed 64-bit results separately.

These calls cannot be treated as pure calculations. Their effects on memory, globals, address validity, ownership, and progress are unknown. A value retained before a call must remain distinguishable from a fresh memory read after it.

### Dependency-derived halfword programming

A substantial middle phase constructs addresses from dependency results, repeatedly using a high 32-bit result portion shifted left by 16 bits.

Visible destination families include:

- twice a derived address;
- the derived address itself;
- that address plus its masked low 24 bits logically shifted right by 14;
- 256 times a derived address;
- a dependency-produced offset added to that 256-times address.

These are numeric address expressions, not established structure fields.

Writes include zero, narrowed shifted-address fragments, and quantities retained from preceding groups. Calls separate groups and can affect the memory subsequently accessed.

Under the apparent 32-bit interpretation, shifting a quantity left by 16 clears its low 16 bits. Further left shifts preserve that low-halfword zero. Consequently, halfword stores of those particular fragments contain zero. This arithmetic fact does not make the corresponding addresses zero and does not remove intervening calls or repeated writes.

A masked fragment is also shifted into a halfword value, so the middle phase must not be described as uniformly storing zero. Near its end, a narrowed dependency result is written through further derived addresses, followed by repeated paired writes and scaled-address zero stores. S2 is then assigned zero again.

### Explicit-zero and secondary-result writes

A later setup phase explicitly establishes zero-valued quantities and passes their shifted forms to dependencies.

Under the displayed local-state arithmetic, the resulting block performs 12 halfword zero writes whose addresses all reduce to zero. No null check or benign-null behavior is visible.

After additional calls, an ordinary displayed address-like return supplies a pair of halfword zero writes: first at twice the returned address, then at the address itself.

Four subsequent groups use address-like quantities obtained through secondary call-result state:

- The first three groups each perform two successive pairs of halfword zero writes.
- The fourth performs one pair.
- Each pair writes first at twice the produced address, then at that address.

The secondary results’ production and validity depend on an unresolved calling convention. They are not explicit additional arguments or ordinary displayed returns.

### Byte selectors and word-state changes

The next large phase interleaves dependency chains with byte and word accesses.

A recurring pattern reads an unsigned byte, widens it, and uses its numeric value as a selector for a byte write at **selector + 17**. This destination family spans byte addresses 17 through 272 inclusive. The addition is not eight-bit wrapping arithmetic, and the selector is not an established pointer.

Selector reads use multiple computed sources, including scaled bases plus offset 1. Dependencies can intervene before a later read of the same expression. Earlier selector values therefore do not establish later destinations.

Values written through selector-derived destinations include:

- zero;
- low bytes of shifted dependency results;
- low bytes of explicit 32-bit memory reads;
- selected upper-bit fragments of retained unsigned quantities.

Recurring word destinations use scaled bases plus byte offset 20. Visible scales include four and sixteen, with other scales elsewhere. Stored words include selectors, shifted results, memory-derived values, and zero.

These expressions establish access widths and address calculations, not a unified object layout. Other direct byte destinations include offsets 1, 17, and 28 relative to particular bases.

Some groups explicitly write offset 17 and then offset 1 of the same derived base. Another group writes 8 at offset 17, executes dependency calls, and subsequently writes 5 at that same offset. Both writes remain observable events.

Where a single expression includes both a selector read and a word read supplying the stored byte, their individual occurrences are visible, but an exact physical ordering between those operand reads is not established here.

### Direct word reads versus passed pointers

Later groups explicitly read 32-bit words at offsets 0 and 4 from particular derived bases. The offset-0 value contributes to selector-source addressing; the offset-4 value supplies byte contents or dependency arguments.

Those groups also form pointers **12 bytes beyond the corresponding bases** and pass them to dependencies. One call receives that formed pointer in three displayed argument positions; another receives such a pointer alongside zero and a shifted word value.

The body does **not** explicitly dereference those offset-12 pointers. Pointer formation and argument passing are established; a word read at offset 12 is not. Whether a dependency accesses those addresses, and with what width, remains **documented_only**.

### Global reloads and late state

S3 is first assigned a zero-derived value and later explicitly assigned zero again. Explicit reads of S3 occur after dependency calls. Those reads cannot be replaced by the earlier zero assignments without a preservation contract.

S4 is also read at separated points and used in address calculations and byte destinations. Its symbolic presentation does not establish a pointer, selector, or control-field interpretation.

A 32-bit location at absolute byte address 68 is read during late operations. Reads supply dependency arguments and a word-store value. Another word read uses a computed fragment plus byte offset 68; that is not necessarily a read of absolute address 68.

S5 receives an unsigned dependency result logically shifted right by 18. Under a 32-bit interpretation, the assigned value lies between 0 and 16,383 inclusive. This bound describes the assignment, not indefinite preservation of S5.

### Terminal loop

Immediately before the loop, the function obtains a dependency result shifted left by two, reads an unsigned selector byte from address 1, and writes the shifted quantity’s low byte at selector + 17.

Each loop iteration then:

- Executes a five-call indirect chain whose first displayed arguments include the current shifted result and the retained selector shifted left by 18.
- Rereads the selector byte from address 1.
- Writes a byte at the newly selected address plus 17.
- Executes another five-call chain.
- Uses that chain’s final result, shifted left by two, as the next iteration’s current shifted result.

The first iteration’s byte write uses the low eight bits of the initial shifted quantity logically shifted right by 22.

The separately retained quantity supplying that fragment is then set to zero. Every later iteration’s corresponding byte write is therefore zero under the displayed local-state reconstruction. The quantity passed to the next iteration’s first call remains dependency-derived; it is not thereby forced to zero.

Address 1 is reread every iteration. There is no visible break, return, iteration bound, or completion condition.

## Side effects

Direct writes affect byte-, halfword-, and word-sized locations: globals, input-derived addresses, dependency-derived addresses, selector-derived low addresses, and literal address zero.

Direct reads include globals, selector bytes, word-state locations, and absolute address 68. Passing a computed pointer to a dependency is a separate event from directly reading the pointed-to memory.

There is no visible rollback, finalization, synchronization, or reentrancy guarantee. Access atomicity and device significance are unknown.

No direct allocation or release operation is identifiable. Dependencies may allocate, release, retain, invalidate, or modify referenced storage; none of those effects may be assumed absent.

There is no explicit status report, error return, validation failure, or recovery branch. If progress stops, no restoration of earlier writes is promised.

## Dependencies

Only F-6e04adee93d5 has a resolved identity in the supplied map. The following opaque IDs designate unresolved dependency roles, not proven shared implementations:

| Opaque function ID | Observed role |
|---|---|
| F-unknown-01 | Entry-control-relative call consuming input-derived and implicit-state quantities |
| F-unknown-02 | Calls without displayed explicit arguments, including result-producing calls |
| F-unknown-03 | Calls yielding displayed 64-bit results consumed as two 32-bit portions |
| F-unknown-04 | Calls associated with secondary address-like result state |
| F-unknown-05 | Calls consuming selectors, scaled addresses, fragments, formed pointers, or zero-filled groups |
| F-unknown-06 | Indirect chains repeated in the terminal loop |

Role grouping does not establish callee equality. Equal argument lists do not establish interchangeable calls.

For every unresolved dependency, signature accuracy, memory effects, global preservation, ownership effects, error behavior, and termination remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial values and order.** If the entry calls return, the relevant accesses complete, V is 0x1234, and H is 3, the first two halfword writes contain 0x1234 at 2P and 0x0060 at P. The complete initial phase preserves all 18 write events.

2. **Aliased destinations.** If P is zero and address zero accepts halfword writes, all 18 initial destinations alias. Replacing them with one final write does not preserve the specified trace.

3. **Halfword truncation.** If H is 0x0800, its left-shift-by-five contribution stores zero in a halfword, not a widened 0x10000.

4. **Distinct S1 observations.** If the three ordered S1 expressions observe 1, 2, and 3, respectively, with valid accesses and no relevant arithmetic overflow, the six zero-store addresses are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Treating all three expressions as the first captured value changes the trace.

5. **Stable S1 qualification.** If an independently established storage contract makes S1 stable across all three expressions, their observed values may coincide. That conditional equality does not prove one physical load or volatile behavior.

6. **Selector widening.** A selector byte of 255 selects address 272, not address 16.

7. **Offset-12 pointer boundary.** If a relevant derived base is Q, the formed pointer passed to the dependency is Q + 12. Formation and passing alone do not require a direct word read there. Any dependency access needs its own contract.

8. **Reload after mutation.** If a dependency changes S3 before a later explicit read, substituting an earlier zero assignment is not justified.

9. **Dynamic loop selector.** If a dependency changes address 1 between selector reads, the next read supplies the destination selector. Caching the initial byte changes behavior.

10. **Loop persistence and interruption.** If calls and accesses continue completing, execution remains in the loop, including after its byte writes become zero. If a dependency does not return, subsequent events are not reached and no rollback is promised.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered boundary, explicit interface, and implicit entry-state requirements.
- Indirect-call identities, signatures, and secondary-result conventions.
- Exact signed arithmetic, pointer conversions, address wrapping, endianness, and alignment rules.
- Physical realization of repeated global-read expressions, including load coalescing and volatile behavior.
- Global widths and overlap relationships where symbolic views share storage.
- Access atomicity, memory mapping, concurrent mutation, and device semantics.
- Dependency reads or writes through formed offset-12 pointers.
- Dependency preservation of globals, retained addresses, ownership, and lifetimes.
- Whether low-address accesses reflect executable behavior or recovery artifacts.
- Behavior of omitted regions and application-level meaning of apparent layouts.

No normal return, benign-null handling, finite initialization, or dependency purity should be inferred.

## Evidence

This contract uses only the supplied static representation. No runtime tests have been performed.

Established evidence includes access widths, the 18-event initial store sequence, three ordered S1 read expressions with distinct retained uses, indirect-call interleaving, global assignments and reloads, selector widening, explicit word reads at offsets 0 and 4, formation and passing of offset-12 pointers without explicit dereference, split dependency results, and the unconditional terminal loop.

Warnings concerning omitted unreachable regions and overlapping symbols limit machine-level completeness. They do not establish behavior for omitted regions or resolve global layouts.

Arithmetic consequences are conditional on the apparent machine-width interpretation. Application intent and dependency behavior remain separate from established observations.
