<!-- Trusted provenance: F-b02e3eaec940; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b02e3eaec940

## Purpose

F-b02e3eaec940 performs an ordered sequence of indirect calls, calculated memory accesses, and global-state assignments, then enters an unconditional loop with no represented normal exit.

Its established behavior is state mutation, not production of a returned result. Individual reads, repeated stores, and intervening calls matter independently of the final contents of memory. A replacement that merely reproduces eventual stored values would not necessarily preserve this behavior.

An initialization or control-sequencing role is **inferred intent only**. The representation does not establish a device, protocol, application subsystem, or semantic interpretation of the stored values.

This contract distinguishes **established static evidence**, **inferred intent**, and unresolved behavior marked **documented_only**. Every described operation is conditional on control reaching it and all preceding calls and accesses completing.

## Interface

### Explicit inputs

The represented interface has four explicit inputs and no declared result.

| Input | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the visible body |
| Second | 32 bits | No explicit use in the visible body |
| Third | 32-bit address, represented as addressing a signed 16-bit quantity | Direct halfword destination and numerical operand for other destinations |
| Fourth | 16 bits | Repeated opening halfword-store value |

Let **P** denote the third input’s numerical address and **V** the fourth input’s 16-bit pattern.

The third input is not treated exclusively as an ordinary buffer pointer. Addresses including 2P, 64P, and 128P are formed by numerical multiplication. They are not byte offsets added to P.

### Implicit inputs

Behavior also depends on:

- Incoming control-link state used to form the first indirect target.
- An incoming register quantity shifted left by four for the first call.
- An incoming signed 16-bit register quantity shifted left by five for early stores.
- Primary and secondary outputs of indirect calls.
- Global values sampled at specific points.

The four explicit inputs therefore do not determine the complete operation. The exact entry convention and validity of the represented function boundary are **documented_only**.

### Completion, errors, and ownership

There is no explicit returned value, normal return path, status result, or handled-error branch.

If execution reaches the terminal loop and its operations continue completing, execution continues indefinitely. A nonreturning dependency, invalid target, invalid memory access, or external interruption may prevent progress; recovery behavior is not established.

Uninterrupted execution requires every reached target to be executable and every reached memory access to be valid for its width and access mode. Validity of P alone is insufficient: calculated destinations include low addresses and explicitly zero-derived addresses.

The visible body neither allocates nor releases memory. No ownership transfer, pointer-retention restriction, lifetime guarantee, or dependency memory-management behavior is established.

## Behavior

### Widths, arithmetic, and ordering

Direct accesses include 8-bit, 16-bit, and 32-bit quantities. Some dependency results are represented as 64-bit quantities whose lower and upper 32-bit words are consumed separately. This establishes two-word use, not an application-level numeric format.

Narrow stores retain the low destination-width bit pattern. They do not saturate or produce a represented range error. Unsigned byte reads produce values from 0 through 255; explicitly unsigned right shifts are logical.

Address multiplication is numerical address arithmetic. Masks and shifts select fields without establishing a shared record layout.

Several left shifts and multiplications involve signed representations with unknown ranges. Exact overflow and signed-shift semantics are **documented_only**. Statements relying on wraparound are conditional on a 32-bit modular machine interpretation, not assertions of portable arithmetic behavior.

Direct accesses follow the represented control flow. Calls can change memory and globals between those accesses. Retained samples remain distinct from later fresh reads. Where one compound store requires both a selector read and a word-data read without separately sequencing them, both precede the store, but their relative read order is not established here.

### Descriptive global labels

The following labels describe uses, not original symbol names or proven-disjoint storage:

| Label | Role |
|---|---|
| **Address seed** | Three early samples determine six clearing destinations |
| **Repeated-clear state** | Explicitly assigned zero at several phase boundaries |
| **Direct-base state** | Three samples serve directly as byte-destination bases |
| **Propagation state** | Initially assigned zero, sampled later, cleared again, and sampled twice afterward |
| **Fixed word source** | A 32-bit source at numerical address 68 |
| **Shifted-result state** | Receives an unsigned dependency result shifted right by 18 |

Global declarations are unavailable. Where a global is consumed as a 32-bit quantity, its complete underlying storage width is not necessarily established. These labels do not rule out overlap with one another or with calculated accesses.

### Opening calls and halfword stores

Four indirect calls precede the first direct store:

- A call receives 2P and the incoming register quantity shifted left by four.
- A call has no explicit arguments.
- A call receives 2P in both visible argument positions.
- Another call has no explicit arguments.

The first direct store writes V at 2P. The next writes the low 16 bits of the incoming signed 16-bit context quantity shifted left by five at P.

Eight halfword-store pairs then follow without intervening calls. Each pair writes first at 128P, then at 64P:

| Pairs | Value at 128P | Value at 64P |
|---|---|---|
| First | V | Low 16 bits of the context quantity shifted left by five |
| Second through fourth | V | Low 16 bits of P shifted left by seven |
| Fifth through eighth | Zero | Low 16 bits of P shifted left by seven |

Aliasing does not eliminate any represented store.

### Address-seed reads and clearing

The address seed is read **three times before the first clearing store**, in this order:

1. The first sample is retained for the four large-multiplier destinations.
2. The second sample determines the destination multiplied by 32.
3. The third sample determines the destination multiplied by 64.

The subsequent 16-bit zero stores occur in this order:

| Store | Destination |
|---:|---|
| 1 | Third sample × 64 |
| 2 | Second sample × 32 |
| 3 | First sample × 1,048,576 |
| 4 | First sample × 524,288 |
| 5 | First sample × 1,048,576 |
| 6 | First sample × 524,288 |

There is no intervening dependency call in this read-and-store group. Nevertheless, the evidence establishes three reads, not one shared snapshot. Their equality requires an additional stability assumption.

The repeated-clear state is then assigned zero. Further zero assignments occur at later boundaries, including before the explicit zero-derived halfword group and before the subsequent dependency-derived clearing sequences. Each assignment establishes only that write; it does not guarantee the value survives intervening calls or overlapping stores.

### Dependency-derived halfword updates

The middle portion contains indirect-call chains with zero arguments, transformed results, split result words, and retained values. Several halfword destinations derive from an upper result word shifted left by 16.

Observable store forms include:

- A halfword at twice a derived address.
- A halfword at that address plus its low 24 bits shifted right by 14.
- A halfword at the derived address itself.
- A halfword at a dependency result plus 256 times a derived address.
- A subsequent halfword at 256 times that derived address.

Values include explicit zero, retained halfwords, and truncated shifted quantities. Calls between store groups prevent those groups from being treated as one uninterrupted clearing operation. Some shift chains collapse destinations or values to zero under a 32-bit modular interpretation; disjoint buffers cannot be presumed.

Later updates use a destination extracted from the low 24 address bits shifted right by eight, followed by repeated writes at a larger retained destination and its double. Four further zero stores alternate between quantities scaled by 8,388,608 and 4,194,304.

A subsequent phase explicitly initializes its local numerical operands to zero. After calls using transformations of those operands, it performs **twelve separate 16-bit zero stores at numerical address zero** under the literal represented data flow. The intervening calls do not establish replacement of these explicit local zeros by dependency outputs.

Another call sequence supplies an address for zero stores first at its double and then at the address itself. Four later sequences expose secondary output addresses. The first three each receive four alternating zero stores at the doubled address and the address itself; the fourth receives one pair.

### Selector-driven byte accesses and calculated word accesses

A recurring pattern reads one unsigned byte from a calculated selector location, then uses the byte numerically as a destination base. A byte store at that base plus 17 therefore targets numerical addresses 17 through 272 inclusive.

Selector locations can depend on scaled addresses, dependency outputs, retained selectors, or word-derived fields. The selector is not a full-width pointer read.

Stored bytes include zero, truncated shifted results, low bytes of 32-bit reads, and higher-order fields of retained words. Later clearing writes often reread the selector after calls; they need not target the earlier destination.

Word operations frequently use calculated bases plus 20. Direct word reads also occur at bases, at offset 4, and at offset 68. These patterns do not establish one common structure.

Two later groups directly read a 32-bit word at a calculated base and another at base plus 4. An address **base plus 12**, three 32-bit elements beyond the base, is passed to dependencies. Forming and passing that address is not a direct read at offset 12. Whether dependencies dereference it is **documented_only**.

Other established byte effects include:

- Paired writes at retained-base offsets 17 and 1.
- A byte write at a calculated base plus 28.
- Value 8 written at one retained base plus 17, followed after calls by value 5 at that same address.

These stores do not establish rollback, cleanup, or restoration.

### Direct-base and propagation-state snapshots

The following reads are distinct observable boundaries.

**First direct-base sample.** During the long selector-update phase, the direct-base state is sampled and used directly for a zero byte store at sample plus 17. Unlike the recurring selector pattern, this destination is not obtained by reading a selector byte. The retained sample also supplies dependency arguments. After intervening calls, a byte is read at twice that retained sample plus 1 and selects another clearing destination.

**Intermediate propagation sample.** Later, after a field-derived word store, propagation state is sampled. Calls intervene before its retained value, shifted left by five, is stored as a 32-bit quantity at a dependency-derived destination plus 20. This is a read of the earlier state, not the later post-clear sample.

**Second propagation clear and post-clear sample.** Still later, propagation state is explicitly assigned zero. A call chain follows, then a 32-bit zero store at four times a dependency result plus 20. Propagation state is sampled after that store. Calls and the intervening word store prevent treating this sample as unconditionally zero.

**Second direct-base sample.** Following further calls, direct-base state is read again. Its value supplies the destination base for a byte store of the low byte of the post-clear propagation sample. The propagation sample is also used, shifted left by two and logically right by six, in subsequent call arguments.

**Third direct-base sample.** After another call chain, direct-base state is freshly read a third time. A byte selected from the retained propagation sample shifted right by 22 is written at this new base plus 17. This third direct-base sample is retained across further calls.

A 32-bit word is subsequently read at **64 times the retained third direct-base sample**. That word is written to four times its own numerical value plus 20 and supplied to dependencies.

**Fresh propagation sample for a destination.** After that word read and immediate word store, propagation state is read again. This new sample—not the retained post-clear sample—is multiplied by 33,554,432 to form a destination base. The calculated base is retained across calls; afterward, the previously read word is stored at that base plus 20.

Thus the three direct-base reads and the propagation-state reads must not be merged, moved across calls, or replaced by earlier zero assignments.

### Fixed word-source reads

The 32-bit source at numerical address 68 is read three separate times:

| Read | Position and use |
|---:|---|
| First | After byte value 8 is stored at a retained base plus 17; supplied as an argument alongside a retained word-derived quantity |
| Second | After intervening calls and the byte store of value 5 at that same destination; supplied as an argument alongside a dependency result shifted left by two |
| Third | Much later; stored as a 32-bit value at eight times a dependency result plus 20 |

These are fresh reads. Equality between their values is not established.

After the third fixed-source read, a separate operation reads a 32-bit quantity at **a calculated field value plus 68** and stores it at another dependency-derived destination plus 20. That calculated read is not necessarily at numerical address 68 and is not a fourth unconditional read of the fixed source.

### Final state propagation and terminal loop

Near the end, an unsigned 32-bit dependency result is shifted right by 18 and assigned to shifted-result state. At that assignment the value lies from 0 through 16,383. The assignment does not guarantee persistence after later calls.

Further selector clears and word stores follow. Some word-store destinations depend on secondary outputs. Explicit local zeros supply later call arguments and a zero word-store value.

Immediately before the terminal loop, a dependency result is shifted left by two into a retained 32-bit quantity. An unsigned selector byte is read at numerical address 1, and the retained quantity’s low byte is stored at selector plus 17.

Each loop iteration:

- Passes the current retained argument quantity and the previously sampled selector shifted left by 18 to a dependency.
- Performs further calls.
- Rereads the selector byte at numerical address 1.
- Writes a byte at the newly sampled selector plus 17.
- Performs another call chain and obtains a result shifted left by two for the next iteration’s argument.
- Sets the separate retained value used for the right-shifted byte write to zero.

The first iteration’s byte is the low byte of the pre-loop retained quantity logically shifted right by 22. Later iterations write zero at their newly selected destinations under the represented local data flow.

The next iteration’s initial call uses the selector sampled during the previous iteration. There is no additional selector read immediately before that call.

No conditional exit, iteration bound, return, or handled-error path is represented.

## Side effects

Established effects include ordered indirect calls; repeated halfword stores; selector-byte reads; byte stores at low and calculated addresses; calculated 32-bit reads and writes; and explicit global assignments.

Reads are part of the contract, including repeated reads without intervening calls. Retained samples and fresh samples are not interchangeable.

No atomicity, memory barrier, thread-safety, reentrancy, or interrupt-exclusion guarantee is established. Endianness, access volatility, alignment requirements, physical transaction behavior, and memory-mapped effects are **documented_only**.

Potential storage overlap means an ordinary calculated store may affect a subsequently sampled global. Nothing here establishes separate address spaces for globals, selectors, word data, and halfword destinations.

## Dependencies

The supplied identity map establishes only **F-b02e3eaec940**. No opaque function IDs are available for its indirect targets; none are invented here.

Dependency identities and complete contracts remain **documented_only**. Visible interactions include zero-filled arguments, scaled addresses, addresses formed without dereference, retained values, split 64-bit results, and secondary outputs subsequently used as addresses.

No dependency is established as pure, globally preserving, allocating, releasing, copying, or reporting errors. Similar call shapes do not prove a common target or behavior. Passing an address does not prove that the dependency reads, writes, retains, or releases it.

## Acceptance examples

These are conditional static-review examples, not executed tests.

### Opening aliases

If P is zero and halfword writes at zero are supported, every opening destination coincides. All eighteen opening stores still occur in order. Keeping only the final value would discard represented effects.

### Independent address-seed samples

If the three address-seed reads yield 1, 2, and 3 respectively, the clearing destinations are, in order:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

This example assumes supported accesses. Deriving all six destinations from the first sample is incorrect.

### Selector bounds and rereads

A selector byte of zero selects destination 17; a selector byte of 255 selects destination 272. If an intervening call changes the selector location, a later fresh selector read determines the later destination.

### Address formation without a read

If a calculated word base is 4,096, the address three words beyond it is 4,108. Passing 4,108 to a dependency does not establish a direct read there. Dependency access behavior remains unknown.

### Global snapshot separation

If the third direct-base sample is 3, the later scaled word read uses address 192 even if a dependency subsequently changes direct-base state.

If the later fresh propagation sample is 2, the corresponding retained word-store destination is 67,108,884 under the stated arithmetic model. It is not calculated from the earlier post-clear propagation sample.

### Fixed-source changes

If the three fixed-source reads return different 32-bit values, the first two supply their respective call arguments and the third supplies its later word store. Reusing the first read for all three uses is incorrect.

### Terminal persistence

If all calls and accesses continue completing, the function does not return. The first loop byte write can reflect the retained pre-loop field; subsequent iterations write zero while continuing to reread their destinations.

## Uncertainties

The following remain **documented_only**:

- Exact entry convention and indirect-target identities.
- Reliability and conventions of primary, split, and secondary outputs.
- Global storage widths where declarations are absent, and all storage overlap.
- Signed-shift, overflow, and address-wrap behavior beyond the conditional machine model.
- Validity and significance of zero and low-address accesses.
- Dependency memory effects, ownership behavior, and termination.
- Alignment faults, concurrency effects, and external interruption policy.
- Completeness of the supplied representation.

Initialization, reset, transfer, and device-control interpretations remain inferred intent, not established requirements.

## Evidence

This contract uses static inspection of the supplied representation only.

The visible evidence establishes the ordered opening stores; three independent address-seed reads; repeated clearing; dependency-derived accesses; three direct-base samples; distinct propagation-state snapshots; three fixed-source reads; address formation at offset 12 without a direct dereference; and an unconditional terminal loop.

The supplied material reports removed unreachable regions and overlapping global symbols. Those reports limit completeness and storage-identity claims; they do not establish the behavior of omitted regions.

No runtime tests, execution traces, dependency implementations, or independent machine-level validation were available. All acceptance examples are conditional consequences of the represented behavior, not observed execution results.
