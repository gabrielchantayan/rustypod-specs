<!-- Trusted provenance: F-8fad09cdff31; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8fad09cdff31

## Purpose

F-8fad09cdff31 performs an ordered sequence of indirect dependency calls and mixed-width memory accesses, followed by an unconditional loop containing further calls, selector reads, and byte writes.

No application-level purpose is established. Initialization, device control, and state-machine execution are possible interpretations, not contractual requirements. Apparent names attached to storage do not establish reset, interrupt, or operating-system semantics.

The represented normal path does not return. Reaching the terminal loop requires all preceding accesses and dependencies to permit continued execution.

This contract distinguishes **established static evidence**, **inferred intent**, and **documented_only** unknowns. It describes the supplied representation; it does not certify an executable machine interpretation.

## Interface

### Explicit inputs

| Input | Represented width | Use |
|---|---|---|
| First argument | 32-bit integer | Shifted left by 12; the resulting value occupies both explicit argument positions of the first indirect call. |
| Second argument | 32-bit integer | Doubled numerically to determine the first byte-write address. |
| Third argument | Pointer in a represented 32-bit address domain, nominally addressing 16-bit storage | Retained through early calls, then used numerically for call arguments and scaled store addresses. |
| Fourth argument | 16-bit value | Supplies repeated 16-bit stores in the argument-derived write group. |

The third argument does not establish an ordinary array interface. Addresses include multiples of its numerical value, not merely offsets within an allocation. No length, allocation extent, or sufficient single-buffer size is established.

### Implicit inputs

Behavior also depends on:

- An incoming byte-valued machine state used by early stores.
- Incoming control-flow state used to derive the first call target.
- Global storage sampled at distinct stages.
- Bytes and 32-bit quantities read through computed addresses.
- Represented 32-bit and 64-bit dependency results.
- Additional post-call machine-result channels lacking an established conventional return interface.

The incoming byte is not initialized by the visible body. Implicit inputs must not be replaced with zero.

### Outputs, completion, and preconditions

There is no represented return value or successful return. Outputs are memory effects and dependency interactions.

Progress requires valid memory mappings for every reached access, appropriate alignment where the machine requires it, executable indirect targets, and dependencies that return when subsequent behavior is expected. No validation, error code, rollback, timeout, or recovery path is represented.

Faults, exceptions, dependency non-return, and invalid-target behavior are **documented_only**, not alternative successful completions.

## Behavior

### Widths and arithmetic

Access widths are 8, 16, and 32 bits. Some dependency results are represented as 64 bits and split into low and high 32-bit portions.

Narrow stores retain the low destination-width bits. Unsigned right shifts are logical. Byte selectors are unsigned values from 0 through 255.

Multiplications and left shifts used for addresses must not be interpreted as unbounded arithmetic. Where the representation uses signed quantities, overflow and signed-left-shift edge cases remain **documented_only** without instruction-level semantics. Examples requiring wrapping explicitly assume a 32-bit bit-vector address model.

Multibyte endianness, access atomicity, and hardware ordering are not established. Numerical offsets describe individual accesses, not a proven object layout.

### Entry and early calls

The first represented observable operation stores the incoming byte at twice the numerical second argument. It precedes every dependency call.

The first call receives the first argument shifted left by 12 in both explicit argument positions. Its target depends on incoming control-flow state.

An extensive ordered sequence of indirect calls follows. Many have no explicitly represented arguments; that does not establish an argument-free machine interface. Other calls consume preceding results shifted left by two, sometimes alongside the unshifted result.

Several early byte stores address a dependency result shifted left by three. Associated calls receive that result shifted left by 14 in both explicit argument positions. Calls cannot be treated as pure arithmetic helpers or omitted because their explicit results appear unused.

### Low-30-bit decision and preceding sample

At the mask-controlled decision, the represented ordering is:

1. Obtain an unsigned 32-bit dependency result.
2. Read a 32-bit global value, called the **branch sample** here.
3. Store the incoming byte at the result shifted left by three.
4. Test whether the result’s low 30 bits are zero.

The global read occurs on both paths, including when the optional sequence is skipped. It occurs before the result-derived byte store. Unresolved aliasing therefore forbids moving that read after the store.

When the low 30 bits are zero, an additional call sequence executes. Its first call receives one explicit zero argument. After four further calls with no explicit arguments, another call consumes the saved branch sample shifted left by two. This is the earlier sample, not a fresh global read, even if intervening calls or the preceding byte store changed its source storage.

When any low-30-bit bit is set, the additional sequence is skipped. Neither outcome reports an error.

Both paths continue with further calls. Target formation retains path-dependent control-location state; a common continuation does not prove identical indirect targets on the two paths.

### Distinct shift-by-23 byte store

After post-decision dependency activity, including another result-derived shift-by-three store and its associated calls, a later dependency result determines a byte-write address by a left shift of **23**, not three.

The incoming byte is written there before the next call, whose two explicit arguments are both zero. Further calls and shift-by-three stores follow before the argument-derived 16-bit group.

The shift-by-23 store is a separate observable event. It is neither part of the optional branch nor interchangeable with another early store.

### Argument-derived 16-bit stores

Let the numerical third argument be the address quantity discussed in this subsection. Visible local pointer copies retain that quantity through this group.

The initial stores are:

- The fourth argument at twice that quantity.
- The low 16 bits of that quantity shifted left by 15 at the nominal pointer address.

Eight alternating pairs then address 128 times and 64 times the quantity:

- The scale-128 destination receives the fourth argument in the first four pairs, then zero in the last four.
- The scale-64 destination receives the low 16 bits of the quantity shifted left by 15 in the first pair.
- Its remaining seven writes receive the low 16 bits of the quantity shifted left by seven.

These are repeated scaled-address accesses, not sequential array elements. Aliasing may cause destinations to overlap, but does not remove their represented order.

A separate 32-bit global sample subsequently supplies addresses for six zero-valued 16-bit stores. Their multipliers, in order, are 64, 32, \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\). This sample remains the address source throughout those stores.

### Dependency-derived halfword activity

A repeatedly cleared global location is written with zero between several call groups. Call activity follows those clears; continued zero contents are not established.

Later groups use high 32-bit portions of 64-bit results to construct bases shifted left by 16. Observable 16-bit destinations include:

- Twice such a base.
- The base plus its low 24 bits logically shifted right by 14.
- The base itself.
- 256 times the base.
- 256 times the base plus a fresh dependency result.

Some stored expressions truncate to zero because their low 16 bits are already zero. This does not justify removing accesses, merging repeated stores, or changing address evaluation.

Other groups derive additional scaled addresses and pass low and high result portions separately to dependencies. Additional machine-result channels supply some later pointer values; their meaning is unresolved.

A distinct group explicitly establishes zero-valued local quantities and performs twelve 16-bit zero stores whose numerical addresses reduce to zero. Address zero is not an omitted operation or an implicit null check.

### Byte selectors and word-sized updates

The later body repeatedly combines dependency calls, 32-bit reads, byte-selector reads, selected byte writes, and subsequent clearing writes.

A selector-derived destination is the unsigned selector plus 17, hence lies from numerical address 17 through 272. It is not a full-width pointer dereference. Selector source addresses themselves may be large or derived from earlier samples and dependency results.

Repeated patterns include reading a 32-bit value, selecting a destination through a byte read, writing the word’s low byte, performing calls, then reading a selector again before another write. The second selector read is fresh and may choose a different destination.

Saved word samples sometimes survive several calls. Their low byte and their logically shifted portions are consumed later without rereading the original word. Conversely, repeated selectors at the same computed address remain separate reads.

Word-sized destinations frequently include offset 20 from scaled numerical bases. They receive zero, scaled values, dependency results, or separately read words. Other explicit relationships include offsets 1, 4, 12, 17, 28, and 68.

Two byte writes at offsets 17 and 1 from a common computed base receive the same byte, in that order. A later byte field at offset 17 receives 8, dependency activity intervenes, and that field then receives 5. Both intermediate writes are part of the trace.

### Global reads and snapshot lifetimes

The following descriptive labels identify storage roles, not application meanings or proven disjoint allocations.

**Repeated-clear storage.** This location receives several explicit zero writes during the halfword stages. No preservation across dependencies is established.

**Sampled state storage.** A different represented global receives an initial zero-valued write before the substantial selector-driven section. Its later sampling is distinct:

- An early later sample is taken after a dependency-result-derived word store. Across intervening calls, that saved sample supplies a subsequent 32-bit store value shifted left by five.
- Much later, this global is explicitly cleared again.
- After several calls and a zero word store, it is sampled anew. That saved unsigned sample supplies a low-byte write, call arguments shifted left by two and logically right by six, and a later byte write from its logical right shift by 22. These uses retain the same sample across calls.
- After those uses and further calls, a fresh read of the global determines an address component multiplied by \(2^{25}\). That address component is retained across another call group before a 32-bit store at its offset 20.

Neither the earlier clear nor the preceding saved sample determines the value of the fresh address-forming read.

**Pointer-valued global.** Its represented address value is sampled independently at several points:

- An earlier sample determines a zero-byte destination at the sampled address plus 17. That saved address value also supplies later calls and a later selector-source calculation at twice the saved value plus one.
- Following the late clear and resampling described above, a fresh pointer-global read selects the destination for the saved state sample’s low byte.
- After intervening calls, another fresh pointer-global read selects the destination for the saved state sample shifted right by 22.

The final pointer sample is retained across further calls and used to read a 32-bit quantity at 64 times its numerical value. The first late pointer read is not reused for that operation.

The pointer-global value is not narrowed to a byte before adding 17. Its destinations therefore do not inherit the 17-through-272 restriction of byte selectors.

**Storage at numerical address 68.** There are separate reads with distinct consumers:

- After the byte-field write of 8, a read supplies an argument to the following dependency call.
- Following calls and the byte-field write of 5, a fresh read supplies another dependency call.
- Much later, another fresh 32-bit read supplies a 32-bit store at eight times an unsigned dependency result plus 20.
- After further calls, a separate 32-bit read occurs at 68 plus a component formed from a dependency result’s low 30 bits shifted right by 20. Its value supplies another word store.

The component ranges from 0 through 1023; the final read can coincide numerically with address 68 when it is zero. That coincidence does not make the reads one snapshot.

**Shifted-result destination.** A later unsigned 32-bit result is logically shifted right by 18 and written to another global destination before further calls. Its numerical range is 0 through 16,383. Global overlap remains unresolved for all these roles.

### Terminal-loop state

Before the loop, a selector-index quantity is explicitly zero and remains zero in the visible loop. Selector reads therefore occur at numerical address one.

A dependency result shifted left by two initializes the **current call input**. A fresh byte read initializes the **retained selector**. The low byte of the current call input is written at that selector plus 17. A separate **write-data snapshot** initially equals the current call input.

Each iteration preserves these distinct lifetimes:

- The first dependency call consumes the current call input and the retained selector shifted left by 18.
- Four further calls occur; the last supplies a result used later in this iteration.
- The selector is freshly read from address one. At this new selector plus 17, the function writes the low byte of the write-data snapshot logically shifted right by 22.
- The new selector remains retained for the next iteration’s first call.
- A dependency call consumes the preceding call-group result shifted left by two. Four further calls follow.
- The last result, shifted left by two, becomes the next iteration’s current call input.
- Only the separate write-data snapshot is replaced with zero.

Thus the first loop write may be nonzero; corresponding later loop writes supply zero. Current call inputs continue changing with dependency results, and retained selectors continue changing with fresh reads. Neither is zeroed by the write-data transition.

The first iteration’s initial target formation uses pre-loop control-location state; subsequent iterations use loop-carried control-location state. Stable dependency identity is not established merely by the repeated structure.

There is no loop exit, return, timeout, or represented error branch.

## Side effects

Direct effects include byte, 16-bit, and 32-bit reads and writes; global sampling; repeated accesses to potentially overlapping addresses; and unbounded terminal dependency activity.

No direct allocation or release operation is identified. Dependencies may allocate, release, retain, or transfer resources. Ownership of input-addressed memory is **documented_only**; no ownership transfer or prohibition on dependency retention is established.

No dependency may be assumed to preserve globals or selector storage. A saved sample remains distinct from its potentially changed source.

Thread safety, synchronization, atomicity, reentrancy, device semantics, and memory barriers are not established. Earlier effects are not visibly undone if execution stops.

## Dependencies

F-8fad09cdff31 is the only supplied opaque function identity. No dependency has an independently established opaque ID in the supplied map. Assigning invented IDs or treating similar target expressions as one function would assert unsupported identity.

All calls are unresolved indirect interactions. Their unavailable contracts include argument conventions, result channels, global effects, resource ownership, exceptions, and non-return behavior.

Explicit argument counts describe only the representation. They do not prove complete machine-level interfaces.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Entry ordering.** With incoming byte 0xA5 and a valid doubled second-argument address, the first effect stores 0xA5 there, before the first call.

2. **Branch sampling precedes an aliasing store.** If the branch-sample storage aliases the result-derived byte destination, its sample is taken before that byte write. On the optional path, the shifted call argument uses that saved sample despite the overwrite and intervening calls.

3. **Mask width.** Results 0x00000000, 0x40000000, 0x80000000, and 0xC0000000 select the optional sequence. Result 0x00000001 skips it. Both paths still perform the preceding global read.

4. **Shift-by-23 distinction.** For a dependency result of one, the distinct early byte store addresses 0x00800000. It precedes the call with two explicit zero arguments.

5. **Repeated halfword writes.** With fourth argument 0xBEEF, the scale-128 destination receives four 0xBEEF writes followed by four zero writes, interleaved with scale-64 writes. One final zero store is not an equivalent trace.

6. **Fresh reads versus saved state.** If late sampled-state storage contains different values at its saved-data read and fresh address-forming read, later byte data uses the former, while the \(2^{25}\)-scaled address uses the latter.

7. **Independent pointer destinations.** If the two late pointer-global reads yield different addresses, the low-byte and shifted-byte writes use their respective destinations. They must not share a cached pointer.

8. **Address-68 freshness.** If dependencies change storage at address 68 between its first two reads, the two calls receive the separately observed values.

9. **Selector range.** A byte selector of 0xFE selects numerical address 271. A full-width pointer-global sample has no corresponding byte-range restriction.

10. **Loop-carried selector.** If the retained selector is three, the first call’s second argument is 0x000C0000. If the fresh selector becomes seven, the byte destination is 24 and the next iteration’s selector-derived argument is 0x001C0000.

11. **Separate loop data.** With initial shifted call input 0x00400000, the pre-loop byte write supplies zero and the first loop write supplies one. Later loop writes supply zero, while new dependency results still determine call inputs.

12. **No successful return.** If all accesses complete and every dependency returns, the represented terminal loop continues indefinitely.

## Uncertainties

The following remain **documented_only**:

- Application purpose, recovered interface accuracy, and function-boundary accuracy.
- Exact signed-arithmetic edge semantics.
- Memory mappings, alignment requirements, endianness, and low-address validity.
- Dependency identities, complete calling conventions, and additional result channels.
- Independent widths and overlap of symbol-based global storage.
- Ownership, lifetimes, synchronization, and external mutation.
- Actual reachability of the terminal loop.
- Behavior of material omitted from the supplied representation.

Initialization-like intent is an inference only. It does not justify replacing this access-and-call behavior with a conventional initialization API.

## Evidence

Established evidence consists of the visible mixed-width accesses, explicit call arguments, sample-and-reuse relationships, low-30-bit condition, shift-by-23 store, distinct global reads, repeated address-68 reads, and terminal loop-carried state.

Supplied annotations describe omitted unreachable material and overlapping global symbols. These annotations limit completeness and layout confidence; they do not independently establish actual reachability or alias relationships.

No runtime tests, dependency execution, memory-map inspection, or implementation verification have been performed. Acceptance examples express conditional static requirements, not observed execution results.
