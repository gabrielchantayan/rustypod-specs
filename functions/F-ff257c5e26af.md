<!-- Trusted provenance: F-ff257c5e26af; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ff257c5e26af

## Purpose

F-ff257c5e26af performs a dependency-driven sequence of computed-address memory accesses, global-state updates, and indirect invocations, ending in an unconditional loop.

**Established static evidence:** Direct effects include 8-bit, 16-bit, and 32-bit writes. Addresses and stored values depend on explicit arguments, implicit incoming machine state, global reads, memory reads, and unresolved dependency outputs. The supplied representation contains no normal return path. Once the terminal loop is reached, execution continues indefinitely if its accesses succeed and its dependencies return.

**Inferred intent:** Repeated clearing and recurring access offsets suggest low-level state manipulation. They do not establish a device, object model, initialization protocol, or success criterion.

This is a static behavioral contract, not a verified portable replacement. Unresolved behavior is identified as **documented_only**.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | 32-bit integer | Determines the initial byte-store destination and arguments to the first indirect invocation. |
| Second | 32-bit uninterpreted value | No explicit use in the visible body. |
| Third | Address of 16-bit storage, used numerically in 32-bit calculations | Copied, scaled, shifted, passed to dependencies, and used to derive store destinations. |
| Fourth | 16-bit uninterpreted value | Supplies early 16-bit stores. |

The third argument is not established as a bounded buffer. Several destinations multiply its numeric address rather than add offsets within an allocation. No length or capacity is supplied.

The second argument’s lack of explicit use does not establish that unresolved machine interfaces ignore the state carrying it.

### Implicit inputs and outputs

Execution also depends on an incoming byte-valued machine-state component, incoming control state determining the first call target, global contents, computed-address memory contents, and primary or secondary outputs of unresolved invocations.

There is no explicit result value, success indication, failure indication, or completion notification. Observable outputs are accesses, dependency interactions, global changes, and continued execution.

### Preconditions and failure boundary

Reaching any stage requires all earlier accesses to be permitted, indirect targets to be executable under the actual calling convention, and earlier dependencies to return. No visible null, bounds, alignment, overflow, or target validation enforces these requirements.

An inaccessible address or invalid indirect transfer can prevent subsequent effects after earlier writes have occurred. No rollback or recovery result is visible.

## Behavior

### Widths, arithmetic, and descriptive labels

Byte, halfword, and word accesses mean 8, 16, and 32 bits respectively. Some dependency results are represented as 64-bit aggregates; their lower and upper portions are bits 0–31 and 32–63. Whether these are genuine aggregate values or separately meaningful register outputs is **documented_only**.

Arithmetic consequences below use a **conditional 32-bit machine interpretation**: scaling and left shifts retain the low 32 bits, and stores retain the low bits matching their width. This does not establish portable signed-overflow or signed-shift semantics. Explicit unsigned right shifts use zero extension.

The following labels distinguish observations without asserting physical separation:

- **Reset-write storage:** global storage repeatedly assigned zero.
- **Reset-derived address global:** a separately represented global read to obtain numeric address values.
- **Scratch global:** storage cleared and independently sampled at several stages.
- **Result global:** storage receiving an unsigned result shifted right by 18.

These roles must not be merged merely because their descriptions suggest related purposes. Their physical alias relationships remain unknown.

### Entry and indirect-call prefix

The first visible effect is a byte store at twice the first argument’s numeric value, using the implicit incoming byte.

The first indirect invocation follows that store. It receives two explicitly represented equal arguments, each the first argument shifted left by 12. Its target depends on incoming control state.

A long ordered prefix of unresolved invocations follows. Repeated patterns include consuming a returned word shifted left by two, sometimes alongside its unshifted value; storing the incoming byte at a returned word shifted left by three; and invoking a dependency with two equal arguments formed by shifting that returned word left by 14. Another byte destination uses a returned word shifted left by 23.

These transformations describe numeric addresses and arguments, not established array indices or peripheral registers. Invocations with no displayed arguments do not establish argument-free machine interfaces.

One prefix result is interpreted as an unsigned word. A conditional-segment global is read and retained before a byte store at that result shifted left by three. The branch then tests whether the result’s low 30 bits are zero.

When the condition holds, an additional invocation segment executes. It includes an explicit zero argument and later consumes the saved global value shifted left by two, despite intervening calls. It must not substitute a fresh global read. Both branch outcomes continue; the branch also affects the retained target used by the first continuation invocation. Neither outcome is a visible error or completion path.

### Initial halfword writes

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit value. Visible copies retain P across the preceding invocations; no displayed assignment replaces these copies with a dependency result before this block.

The eighteen halfword stores occur in this order:

| Order | Destination | Data |
|---|---|---|
| 1 | 2 × P | V |
| 2 | P | Low 16 bits of P shifted left by 15 |
| 3 | 128 × P | V |
| 4 | 64 × P | Same data as store 2 |
| 5 | 128 × P | V |
| 6 | 64 × P | Low 16 bits of P shifted left by 7 |
| 7–10 | Two alternating pairs at 128 × P and 64 × P | V, then the data from store 6 |
| 11–18 | Four alternating pairs at 128 × P and 64 × P | Zero, then the data from store 6 |

Each repeated store is a separate access.

An address-seed global is then observed separately for a retained seed, a destination scaled by 32, and a destination scaled by 64. The first halfword zero store uses the scale-64 observation; the second uses the scale-32 observation. Four further zero stores use the retained first observation, alternating scales 1,048,576 and 524,288 twice. The representation does not justify treating these three global observations as one read.

### Clearing and transformed-address stages

Subsequent stages interleave reset-write-storage clearing, unresolved invocations, and halfword writes. Some invocations explicitly receive multiple zero arguments. Others consume returned words or the two portions of aggregate results.

Several address seeds are formed from an upper result portion shifted left by 16. A recurring secondary destination is the seed plus its low 24 bits shifted unsigned right by 14. Other destinations double the seed or combine a dependency result with the seed scaled by 256.

Stored data includes explicit zero, retained halfwords, narrowed shifted addresses, and masked result-derived bits. Under the conditional arithmetic model, a seed formed by shifting left by 16 has a zero low halfword. Shifting it further left by 8 or 10 therefore also has a zero low-halfword projection. This explains particular zero-valued data; it does not make the destination safe.

A later block establishes zero-valued retained quantities and performs twelve halfword zero stores whose destinations all reduce to address zero. No guard intervenes.

Further blocks clear halfwords through dependency-returned addresses, including secondary machine outputs. Repeated stores at an address and twice that address remain distinct.

### Selector and word-field processing

The later sequence repeatedly reads an unsigned byte selector, writes a byte at the selector’s numeric value plus 17, invokes unresolved dependencies, and reads a selector again. For actual byte selectors, the destination range is decimal 17–272.

Selector-read locations include scaled dependency results, scaled evolving bases plus one, and addresses derived from earlier selectors. Many accompanying word reads occur at a base plus four; their narrowed values supply byte data. Some stages advance a retained base by eight before deriving the next selector-read location.

Other effects include word stores at computed bases plus 20, paired byte stores at offsets 17 and 1, and a byte store at offset 28. These offsets establish accesses, not a shared record layout.

The reset-derived address global is not interchangeable with this byte-selector mechanism: its value is used directly as an address seed, and its represented storage width is not established as one byte.

### Distinct scratch-global observations

The scratch global has several independent observations separated by calls and clearing sequences:

| Observation | Read boundary | Retained use |
|---|---|---|
| Initial clear | After a dependency-output halfword-clearing stage | An explicitly zero-derived quantity is assigned to the scratch global. Later calls can change it. |
| First scratch snapshot | Much later, immediately after a word store at an aggregate-output-derived base plus 20 | Saved across unresolved calls, then shifted left by five and stored as a word at another returned base scaled by four plus 20. |
| Later explicit clear | After additional selector and word processing | Scratch storage is assigned zero again. |
| Second scratch snapshot | After calls following that clear and a word zero store at a returned base scaled by four plus 20 | Retained across further calls; supplies byte data and outgoing arguments described below. |
| Third scratch snapshot | After the reset-derived word read and its first dependent word store | Multiplied by 2²⁵ to retain a destination base for a later word store. |

The first snapshot’s shifted word store must use the saved pre-call value. It is not a read of the scratch global at the eventual store.

The second snapshot is likewise not guaranteed zero merely because an explicit clear precedes it. Calls intervene before its acquisition. After acquisition, it supplies:

- Its low byte to a store addressed by a fresh reset-derived global read.
- Its value shifted left by two as an outgoing argument.
- Its unsigned value shifted right by six as another outgoing argument.
- The low byte of its unsigned value shifted right by 22 to a later byte store.

The third snapshot is a new read, not reuse of either earlier snapshot. Its scaled destination base is retained across subsequent unresolved calls.

### Distinct reset-derived address observations

Three reset-derived global reads are independently significant:

1. **First reset-derived snapshot:** During the selector-processing region, the global is read and zero is stored as a byte at that value plus 17. The snapshot also supplies subsequent outgoing arguments and, after calls, determines a byte-selector read at twice the snapshot plus one.

2. **Second reset-derived snapshot:** After the later scratch clear, acquisition of the second scratch snapshot, and further calls, the global is read again to address a byte store at its value plus 17. The data is the second scratch snapshot’s low byte.

3. **Third reset-derived snapshot:** After more unresolved calls, the global is reread. A byte is stored at this new value plus 17, using the second scratch snapshot shifted unsigned right by 22. Following another call sequence, a word is read at **64 times this third reset-derived snapshot**.

The final word-read address uses the retained third snapshot, not another global read after those calls. If that word read produces **T**, the function stores T as a word at 4 × T + 20.

It then acquires the third scratch snapshot and retains its scale-2²⁵ destination base. After more unresolved calls, T is stored as a word at that retained base plus 20. Both the reset-derived address snapshot and the word T survive these intervening calls in the displayed dataflow.

None of these three reset-derived reads is established as reading the reset-write storage. Earlier assignments of zero to reset-write storage do not establish the reset-derived values.

### Separate observations at decimal address 68

The fixed-address word observations are also distinct:

- **First fixed-address observation:** After reading a word through a retained computed address, shifting that word left by 10, and writing byte value 8 at the retained address plus 17, the function reads a word at decimal address 68 for an outgoing dependency argument.
- **Second fixed-address observation:** After unresolved calls and a byte write of 5 at that same retained address plus 17, it reads the word at address 68 again for another outgoing argument.
- **Third fixed-address observation:** Much later, after the scratch/reset-derived processing and further calls, a fresh word read at address 68 supplies a word store at eight times a newly returned unsigned word plus 20.

The three observations need not agree. The second cannot reuse the first, and the third cannot reuse either earlier read.

For the third observation’s stage, a retained quantity is derived from the same unsigned result by masking to 30 bits and shifting unsigned right by 20. After another call sequence, a word is freshly read at **68 plus that retained quantity** and stored at a returned base scaled by four plus 20. The added quantity lies between 0 and 1,023. It may be zero, but this later access is still a separate read even when its address is also 68.

### Final processing and terminal loop

Late processing stores an unsigned dependency result shifted right by 18 into the result global. The retained shifted value is at most 16,383, so shifting that retained value unsigned right by another 19 yields zero. This is not a guarantee about the global after calls.

Further selector stores and word stores follow, including stores through secondary outputs. A zero-valued retained address factor causes selector reads from decimal address 1.

Immediately before the terminal loop, a selector is freshly read from address 1. A byte derived from a dependency result shifted left by two is written at that selector plus 17.

Each loop iteration has two ordered call groups separated by a fresh selector read from address 1 and a byte store at the new selector plus 17. The first group consumes the current shifted result and the previously retained selector shifted left by 18. The second group produces the shifted result used by the next iteration.

The first iteration’s intervening byte data is the low byte of the initially retained unsigned shifted word, shifted right by 22. At the end of that iteration, its retained data source is set to zero. Every later iteration’s corresponding byte store therefore writes zero. The changing dependency result used by the call groups is separate from that zeroed data source.

There is no visible exit condition, delay, iteration limit, or normal return.

## Side effects

Direct memory accesses and unresolved invocations must retain their established ordering. Repeated stores, fresh selectors, and separate global or fixed-address observations must not be collapsed into cached values. Retained snapshots must not be replaced by later rereads.

Destinations can alias one another, global storage, dependency-accessible memory, or inaccessible locations. Where one expression requires independent reads for destination and data, their finer relative evaluation order is **documented_only** unless separately established.

Byte order, alignment requirements, physical global widths, and overlapping-global relationships are unresolved. Width-specific accesses do not authorize wider replacement accesses.

No allocation, release, ownership transfer, lifetime extension, or retention policy is established. Dependencies must not be assumed to preserve globals, retain addresses, or release memory.

No atomicity, transaction, synchronization, reentrancy, or concurrency guarantee is visible.

## Dependencies

**F-unresolved-01** is a document-local opaque reference to the unresolved invocation set, not a claim that every call reaches the same function.

It includes incoming-control-state-derived targets, numerically derived targets, invocations with word or aggregate results, and invocations exposing consumed secondary machine outputs.

No semantic identity, calling convention, preservation rule, ownership policy, error model, or termination guarantee is established for this set. The supplied mapping identifies F-ff257c5e26af itself but does not establish recursion.

## Acceptance examples

These are conditional static expectations, not executed tests. They assume required accesses succeed and preceding dependencies return.

1. **Entry:** With first argument 3, the initial byte store targets address 6 before the first call. That call receives two explicit arguments of 12,288.

2. **Masked branch:** A tested result of 0x80000000 takes the additional segment; 0x80000001 skips it. The pre-branch byte store occurs in either case.

3. **Halfword block:** With P = 2 and V = 0x1234, the first stores write 0x1234 at address 4 and zero at address 2. Recurring destinations are 256 and 128; the later repeated data at address 128 is 0x0100. All eighteen accesses remain distinct.

4. **Saved scratch value:** If the first scratch snapshot is 3 and calls subsequently change scratch storage to 7, its dependent shifted word store contains 96, not 224.

5. **Independent later scratch reads:** If the second scratch snapshot is 0x004000AB, its first associated byte data is 0xAB and its later shifted byte data is 1. If the third scratch snapshot is independently 2, its retained destination base is 0x04000000.

6. **Reset-derived snapshots:** If the three reset-derived observations yield 7, 9, and 11, their direct byte destinations are 24, 26, and 28. The later retained-snapshot word read targets address 704, even if a dependency changes the global again.

7. **Fresh fixed-address reads:** If the three observations at address 68 yield 10, 20, and 30, the two call sites consume 10 and 20 respectively, while the later fixed-address-sourced word store contains 30. A subsequent read at 68 plus zero may independently yield another value.

8. **Selector mutation and continuation:** A selector changing from 7 to 9 across calls changes its byte destination from 24 to 26. In the terminal loop, selectors remain freshly read even after byte data becomes permanently zero.

## Uncertainties

The following remain **documented_only**:

- Completeness of the recovered boundary, control flow, and omitted regions.
- Actual machine calling convention and implicit-state requirements.
- Dependency identities, effects, failures, and termination.
- Aggregate-return and secondary-output interpretation.
- Exact overflow, signed shifts, pointer formation, endianness, and faults.
- Physical widths and alias relationships of represented globals.
- Dependency-mediated memory footprints and asynchronous mutation.
- Meaning and accessibility of low numeric addresses.
- Domain purpose, success criteria, and external termination mechanisms.

## Evidence

This contract uses only the supplied static representation. Established evidence includes explicit access widths, the masked branch, eighteen-store halfword block, clearing stages, separate scratch and reset-derived observations, retained values across calls, three distinct fixed-address word observations, and the unconditional terminal loop.

Suggested low-level manipulation intent is inference only. No runtime tests, executable inspection, dependency inspection, or independent implementation verification have been performed.
