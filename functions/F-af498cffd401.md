<!-- Trusted provenance: F-af498cffd401; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-af498cffd401

## Purpose

F-af498cffd401 performs an ordered sequence of indirect calls, address-derived memory accesses, and global updates, followed by an unconditional repeating tail. The supplied static representation establishes no normal return from that tail.

A domain-level purpose is not established. Repeated clearing and similarly shaped address transformations suggest initialization or control-state preparation, but that is **inferred intent**, not an acceptance requirement. The function is not established as a conventional buffer initializer, reset interface, allocator, or service dispatcher.

This contract distinguishes:

- **Established static evidence:** operations, widths, ordering, and data relationships visible in the supplied representation.
- **Inferred intent:** possible interpretations that must not replace those operations.
- **documented_only:** unresolved behavior requiring additional interface, target, or dependency evidence.

Every later phase is conditional on earlier calls returning and earlier accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four argument positions:

| Position | Represented type or width | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Pointer to a signed 16-bit storage unit | Used as a direct write address and as a numeric seed for address arithmetic. Pointer-to-integer operations appear 32-bit. |
| Fourth | 16-bit opaque value | Repeatedly stored during the opening phase. |

“No explicit use” does not prove that the first two positions are irrelevant to the machine interface. Indirect dependencies may consume incoming state not expressed by their displayed argument lists.

The following mathematical terms are specification notation, not source identifiers:

- \(P\): the numeric address supplied in the third position.
- \(V\): the fourth argument’s 16-bit bit pattern.
- \(\operatorname{low16}(x)\) and \(\operatorname{low8}(x)\): retention of the lowest 16 or 8 bits.

The contents initially stored at \(P\) are not explicitly read before the opening overwrite.

### Additional incoming state

The represented body also depends on:

- A link-related incoming value used to construct the first indirect target.
- An incoming register value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for opening stores.
- Global and absolute-address storage.
- Primary and secondary call-result values, including values subsequently used as addresses.

Initialization and calling-convention requirements for this state are **documented_only**. The four explicit arguments do not define a complete invocation.

### Outputs, ownership, and completion

The represented interface declares no return value. No status code, error object, output length, or completion flag is established.

The function writes through the third argument and to many numerically derived destinations. These destinations are not established as parts of one allocation. There is no visible allocation or release operation, and no explicit ownership-transfer contract. Dependency retention or release of pointers is **documented_only**.

If execution reaches the repeating tail and all subsequent calls and accesses complete, execution continues indefinitely.

### Preconditions and errors

Progress requires every reached indirect target to be executable under the actual calling convention and every reached address to support its represented access width. This includes scaled addresses outside the object at \(P\), absolute low addresses, and address zero.

No visible checks enforce pointer validity, bounds, alignment, dependency success, or address accessibility. No recoverable error path or rollback is established. Faults, traps, exceptions, and dependency non-return are **documented_only**; successful execution in an ordinary hosted memory model is not established.

## Behavior

### Widths and address model

The representation uses 8-bit, 16-bit, 32-bit, and combined 64-bit quantities. Combined results are split into low and high 32-bit portions, sometimes both passed onward.

Numeric address scaling is not element indexing. A store at \(2P\) targets twice the numeric address, not the next 16-bit element. Larger multipliers have the same interpretation.

Address arithmetic appears to use a 32-bit target model. Exact semantics for signed overflow, signed left shifts, integer-to-pointer conversion, and alignment remain **documented_only**. Bit-vector deductions below are explicitly conditional on interpreting the operations as 32-bit bit-pattern transformations.

Narrow stores retain low-order bits. Byte order is not established. Repeated stores remain separate operations even when their values and destinations coincide.

### Opening calls and input-derived stores

Four indirect calls precede the first explicit body store. The first receives \(2P\) and the additional incoming register value shifted left by four. The third receives \(2P\) in both displayed argument positions. The second and fourth display no explicit arguments; that does not establish argument-free machine interfaces.

No explicit body memory read or write appears between these opening calls. Their internal effects are unknown.

After they return, the opening stores occur in this order:

| Destination sequence | Width | Stored values |
|---|---:|---|
| \(2P\), then \(P\) | 16 bits each | \(V\), then the low 16 bits of the incoming signed 16-bit value shifted left by five |
| \(128P\), then \(64P\) | 16 bits each | \(V\), then that same narrowed incoming value |
| \(128P\), then \(64P\), repeated three times | 16 bits each | \(V\), then \(\operatorname{low16}(128P)\) |
| \(128P\), then \(64P\), repeated four times | 16 bits each | Zero, then \(\operatorname{low16}(128P)\) |

Thus the scales 128 and 64 participate in eight alternating pairs. Aliasing does not authorize reordering or reducing these to final-state assignments.

### Three global-seed evaluations and six zero stores

The next group evaluates the same global seed expression **three separate times**. Their roles differ from the subsequent store order.

Let \(S_1\), \(S_2\), and \(S_3\) denote the values obtained by the first, second, and third evaluations, respectively:

1. The first evaluation supplies the seed retained for the four large-scale stores.
2. The second evaluation supplies the destination at scale 32.
3. The third evaluation supplies the destination at scale 64.

All three evaluations precede the first of these six stores. There is no intervening indirect call in this group.

The six stores are 16-bit zero stores in this order:

| Store order | Destination |
|---:|---|
| 1 | \(64S_3\) |
| 2 | \(32S_2\) |
| 3 | \(1{,}048{,}576S_1\) |
| 4 | \(524{,}288S_1\) |
| 5 | \(1{,}048{,}576S_1\) |
| 6 | \(524{,}288S_1\) |

The retained first evaluation, not a later evaluation, supplies all four large-scale destinations. The scale-32 address is already derived before the scale-64 store.

The evidence does not establish storage, concurrency, or target-access semantics that make the three evaluations interchangeable. They must not be described as one captured seed for all six destinations. Whether they necessarily produce equal values in an actual execution is **documented_only**.

A separate global is then assigned zero.

### Interleaved calls and halfword updates

The following phases interleave indirect calls, global clearing, extraction of results, and 16-bit writes. Displayed dependency inputs include zero groups, earlier scalar results, shifted values, and both halves of combined results. No visible status test validates a result before it contributes to an address.

Several address seeds are formed by shifting a result’s high 32-bit portion left by 16. Subsequent destinations include:

- Twice the derived address.
- The derived address itself.
- The derived address plus its low 24 bits shifted right by 14.
- The derived address multiplied by 256.
- A call-produced displacement added to that multiplied address.

Stored values include zero, narrowed address transformations, earlier retained halfwords, and a masked-and-shifted contribution from a retained 32-bit quantity.

Under a 32-bit bit-vector interpretation, shifting left by 16 clears the low 16 bits. Narrowing that result, or further left-shifted versions, to 16 bits therefore yields zero. This does not eliminate the corresponding writes or justify treating every related stored value as zero.

Calls occur between some derivations and writes. Results retained across those calls remain distinct from later results and later global evaluations.

The previously cleared global receives additional zero assignments at separated points. An intervening dependency or aliased write may alter it, so those assignments do not establish a persistent zero invariant.

### Explicit address-zero phase

A later phase explicitly sets the relevant address seeds to zero. Its displayed arithmetic consequently produces address zero.

This phase contains twelve consecutive 16-bit zero stores to address zero, with no indirect call between them and no null check.

If the environment rejects the first store, progression beyond it is not established. The contract does not repair these accesses into writes to a presumed buffer.

### Clearing result-derived destinations

Subsequent dependency sequences produce a primary address result and several secondary-register address results. The function clears 16-bit storage at each address and at twice its numeric value.

Some doubled-address/direct-address pairs occur twice. These repetitions are explicit operations. The evidence does not identify the addresses as allocations or caller-owned output buffers.

Another global is assigned zero before the long sequence of byte and 32-bit updates.

### Byte-selected destinations

A recurring relationship uses an unsigned byte read from an arithmetic-derived address to select a byte destination. The selected destination is the byte’s numeric value plus 17.

For this relationship, destinations range from absolute address 17 through 272 inclusive. This is not an established offset into a caller-provided object.

Values written include:

- Zero.
- Low bytes of shifted call results.
- Low bytes of 32-bit memory values.
- Narrowed values extracted by unsigned right shifts.
- Retained values from earlier phases.

Many operations follow a write–calls–rewrite pattern. Selector bytes are explicitly read again after intervening calls. Those later reads must not be replaced by pre-call values: a dependency may change the selector, changing the destination of the later write.

Some selector-source addresses derive from earlier selector values multiplied by two or four and increased by one. Others derive from result values or record-like bases at larger scales. These relationships do not establish a single array or public record layout.

### Word fields and direct byte fields

The representation also contains 32-bit reads and writes at offset 20 from differently scaled bases. Some stores record a scaled call result; others use retained values or values loaded from another address. Calls may consume those stored or retained quantities afterward.

Additional access relationships include:

| Offset | Established relationship |
|---:|---|
| 0 | 32-bit read from a derived record-like base |
| 4 | 32-bit source read, sometimes narrowed for a byte store |
| 12 | Address passed to dependencies from a record-like base |
| 1 and 17 | Direct byte fields at a derived base |
| 28 | Byte field at a scaled result |

The bases differ in origin and scale; these offsets are not evidence of one coherent public structure.

For one direct byte field at offset 17, the function writes 8 and later 5, with intervening calls. Neither value is established as persistent final state.

### Late globals and absolute-address reads

A global cleared earlier is read after intervening calls. Its read value cannot be assumed to remain zero. Another address-like global is evaluated repeatedly, and those evaluations need not yield equal values.

There are multiple 32-bit reads at absolute address 68, separated by other operations. A later 32-bit read uses address 68 plus a derived offset. These accesses must not be collapsed into a single captured value.

Near the tail, an unsigned 32-bit result is shifted right by 18 and stored in a global. Its resulting range is 0 through 16,383. Subsequent arguments that shift this reduced quantity right by 19 are zero.

A later, separate unsigned result is also reduced by a right shift of 18. It is not established as equal to the earlier result. Neither reduction constrains dependency side effects.

### Unconditional repeating tail

Before loop entry, a retained zero-valued index makes the selector-source address equal to 1. The unsigned selector byte determines a destination at its value plus 17. An initial byte write uses the low byte of a call-produced value shifted left by two.

The loop maintains a current shifted result, a retained value for a later right-shifted byte store, and selector information. Each iteration has these observable relationships:

- An initial indirect-call sequence consumes the current shifted result and the previous selector shifted left by 18.
- The selector at address 1 is read again.
- A byte derived from the retained value shifted right by 22 is written at the newly selected destination.
- A further call sequence produces the next result, which is shifted left by two.
- The retained value for the right-shifted byte store becomes zero.

The first iteration’s right-shifted byte store may be nonzero. Every later such store is zero under the represented dataflow, although dependencies may change the selector and therefore the destination.

There is no visible exit condition or ordinary return. This tail is not established as a bounded retry or eventual-success mechanism.

## Side effects

Established explicit effects include:

- Ordered 16-bit stores at input-, global-, and result-derived addresses.
- Three separate opening global-seed evaluations with different destination roles.
- Repeated stores to identical or potentially aliased addresses.
- Twelve consecutive 16-bit stores at address zero.
- Unsigned byte reads selecting absolute low-address destinations.
- Direct byte-field writes and 32-bit field updates.
- Repeated global clearing and later global evaluations.
- Repeated absolute-address reads.
- Indirect calls throughout the sequence.
- Indefinite repetition if the tail remains executable.

No explicit rollback follows a failed access or non-returning dependency. Earlier effects are not visibly undone.

Atomicity, thread safety, reentrancy, interrupt interaction, memory ordering, and the physical realization of each represented access are **documented_only**. These unknowns do not authorize merging distinct evaluations or repeated stores.

## Dependencies

The supplied dependency map provides the opaque ID F-af498cffd401 for this function only. It supplies no opaque IDs for the indirect targets.

Those targets are **unmapped indirect dependencies — documented_only**. No dependency names, identities, or equivalence classes are invented.

Their visible relationships include consumption of:

- Incoming machine state and input-derived address values.
- Explicit zero-valued groups.
- Earlier scalar results and secondary-register outputs.
- Low and high 32-bit portions of combined results.
- Shifted, masked, and scaled quantities.
- Addresses within record-like storage.

Some dependency outputs become addresses without validation. Similar call shapes do not prove identical targets. Calls displaying no arguments may still consume machine state.

No dependency is assumed to preserve globals, avoid pointer retention, leave memory unchanged, or release memory.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Opening order.** If the first four calls return and both destinations are writable, the first explicit body store writes \(V\) at \(2P\). The store at \(P\) follows.

2. **Opening repetitions.** If the scaled destinations are observable, the eight alternating scale-128/scale-64 pairs remain distinct. The scale-128 value is \(V\) for four pairs, then zero for four pairs.

3. **Distinct seed evaluations.** If the opening seed evaluations yield 1, 2, and 3 in that order, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. This example assumes those evaluations and addresses are supported by the target environment.

4. **Equal seed values do not erase evaluations.** If all three evaluations yield the same value, the destination formulas coincide with single-seed arithmetic. That numerical coincidence does not establish permission to replace three evaluations with one.

5. **Seed aliasing during stores.** If the scale-64 store aliases the seed global, the scale-32 address still comes from the already completed second evaluation, and the four large-scale addresses still use the retained first evaluation. No additional seed evaluation occurs between these six stores.

6. **Address-zero phase.** If reached and supported, twelve consecutive 16-bit zero stores occur at address zero. If the first faults, later progression is not required.

7. **Changed selector.** If a dependency changes a selector before its explicit re-read, the next selected write uses the newly read byte. A prior destination need not be cleared.

8. **Changed global.** If a dependency changes a cleared global before its later evaluation, subsequent behavior uses that evaluated value rather than an assumed zero.

9. **Unsigned reduction.** A 32-bit result with bit pattern 0xFFFFFFFF becomes 16,383 after an unsigned right shift by 18. Shifting that reduced value right by 19 yields zero.

10. **Tail persistence.** If all tail calls return and accesses succeed, another iteration follows. A normal return after one iteration contradicts the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and required incoming register state.
- Indirect dependency identities and effects.
- Whether combined results represent one 64-bit value or paired outputs.
- Signed overflow, shift, address-conversion, alignment, and byte-order rules.
- Widths and overlap of some global locations.
- Storage and concurrency semantics governing repeated global evaluations, including the three opening seed evaluations.
- Whether low addresses denote ordinary memory, device storage, aliases, or inaccessible locations.
- Real-execution reachability of every represented operation.
- Dependency ownership, retention, release, exception, trap, and non-return behavior.
- Domain meanings of globals and record-like fields.

The supplied representation reports omitted unreachable regions and overlapping global symbols. These limit confidence in a complete executable model; they do not justify inventing validation, repairing suspicious addresses, collapsing reads, or replacing the tail with finite completion.

## Evidence

Evidence is limited to the supplied static representation for F-af498cffd401.

It establishes the represented widths, opening store sequence, three ordered global-seed evaluations and their distinct destination roles, interleaved indirect calls, derived accesses, global updates, low-address operations, and unconditional repeating tail.

The initialization/control-state interpretation is inferred intent only. No runtime execution, memory trace, dependency implementation, target-level validation, or test result has been provided or performed.
