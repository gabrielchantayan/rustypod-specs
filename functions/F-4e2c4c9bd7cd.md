<!-- Trusted provenance: F-4e2c4c9bd7cd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4e2c4c9bd7cd

## Purpose

F-4e2c4c9bd7cd performs an ordered sequence of indirect calls and memory accesses, followed by an unconditional repeating phase. Its represented outputs are its call trace, writes, and changes to shared storage; no normal return is represented.

**Established static evidence:** the body accesses byte, halfword, and word storage at argument-derived, dependency-derived, shared-state-derived, and low numeric addresses. Repeated reads and writes are significant individual events.

**Inferred intent:** some sequences resemble initialization or low-level state programming. No particular device, protocol, architectural exception mechanism, or application purpose is established.

**Unknown:** successful execution, dependency behavior, and the complete machine-state interface. These remain **documented_only**, not assumptions used to simplify the contract.

## Interface

### Explicit inputs

| Input | Represented width | Use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the represented body. |
| Second argument | 32 bits | No explicit use in the represented body. |
| Address argument | 32-bit address representation, presented as a pointer to signed 16-bit storage | Supplies numeric address calculations and a direct halfword destination. |
| Payload | 16 bits | Supplies repeated initial halfword writes. |

The address argument is not established to reference an ordinary array. Multiplication of its numeric value constructs destinations; it is not evidence of element indexing within an allocation.

Additional entry state supplies an incoming control address, a 32-bit value shifted left by four, and a signed 16-bit value shifted left by five. Secondary outputs of dependencies also affect execution. The four explicit arguments therefore do not describe a complete callable interface.

### Output, widths, and preconditions

No explicit result or reachable normal return is represented. Arrival at the final loop is conditional on preceding calls returning and accesses completing.

Access widths are 8 bits for bytes, 16 bits for halfwords, and 32 bits for words. Some call results are represented as 64-bit quantities consumed as low and high 32-bit portions. Narrow stores retain the destination-width bits, without saturation.

Calculations below use semantic names, not additional interface fields. Numerical reductions are conditional on 32-bit bit-vector arithmetic: address arithmetic wraps modulo \(2^{32}\), and narrowing retains low bits. The supplied signed arithmetic does not independently establish portable overflow or negative-shift semantics.

Successful execution requires every reached read, write, and indirect control transfer to be valid under the target model. Alignment, byte order, permissions, and pointer-conversion rules are **documented_only**.

## Behavior

### Ordering and shared-storage notation

The contract preserves distinct accesses even where their expressions or destinations coincide. Calls may change shared memory; computed stores may alias it. Neither an earlier clear nor a previously captured value replaces a later explicit read.

For clarity, the shared locations are called:

- **Seed storage:** supplies three initial address-seed observations.
- **Clear-target storage:** receives five explicit zero assignments.
- **State storage:** receives two zero assignments and supplies three later observations.
- **Selector storage:** supplies three explicitly represented observations.
- **Reduced-result storage:** receives one late shifted result.

These names assert no architectural meaning, independent allocation, or disjointness. Missing declarations leave some shared-access widths unresolved.

Displayed operation order is not a guarantee of hardware barriers or bus ordering. Where a single expression requires both a source-word read and a selector-byte read, both precede the store; their mutual evaluation order is not independently established.

### Initial calls and halfword writes

Four indirect calls precede the first explicit store. The first receives twice the address argument and the incoming 32-bit value shifted left by four. A call with no explicit arguments follows. The third receives twice the address argument in both represented positions; another argument-free call follows.

Let \(P\) be the numeric address argument, \(D\) the payload, \(H\) the narrowed incoming halfword shifted left by five, and \(K\) the low 16 bits of \(P\) shifted left by seven.

| Ordered group | Halfword writes |
|---|---|
| Direct pair | \(D\) at \(2P\), then \(H\) at \(P\). |
| First scaled pair | \(D\) at \(128P\), then \(H\) at \(64P\). |
| Three further scaled pairs | Each writes \(D\) at \(128P\), then \(K\) at \(64P\). |
| Four clearing pairs | Each writes zero at \(128P\), then \(K\) at \(64P\). |

The destination \(128P\) receives four payload writes followed by four zero writes. Aliasing does not remove or reorder any write.

### Three seed observations and six clears

After those halfword writes, seed storage is read **three separate times**, before the first seed-derived store:

| Observation order | Captured use |
|---|---|
| First | Retained for all four later large-scale clears. |
| Second | Constructs the destination for the \(32\)-times-seed clear. |
| Third | Constructs the destination for the first, \(64\)-times-seed clear. |

There are no intervening dependency calls in this sequence.

If these observations are \(A\), \(B\), and \(C\), respectively, the six ordered halfword stores write zero at:

\[
64C,\quad 32B,\quad 1{,}048{,}576A,\quad 524{,}288A,\quad
1{,}048{,}576A,\quad 524{,}288A.
\]

The large-scale destinations use the first captured observation, not a fresh read after the earlier clears. Conversely, the first two destinations do not necessarily use that captured observation. The absent storage declarations do not justify coalescing the three reads.

### Five explicit clears of clear-target storage

The five zero assignments occupy distinct positions:

| Clear | Position and subsequent boundary |
|---|---|
| First | Immediately after the six seed-derived clears. Four indirect calls follow before the second clear. |
| Second | Before an eight-call sequence that includes zero arguments, a result shifted left by eight, and duplicated results. |
| Third | Immediately after that eight-call sequence, before the substantial dependency-derived halfword phase. |
| Fourth | After the derived-base programming and its trailing scaled halfword clears; before fourteen calls whose explicit numerical arguments reduce to zero. |
| Fifth | After those fourteen calls and twelve represented zero halfword writes at numeric address zero; before four calls that propagate a paired result and obtain a halfword destination. |

The twelve address-zero writes before the fifth clear remain twelve writes, not one. Their reduction to zero follows the represented zero-valued calculations, subject to the calling-convention qualification below.

After the fifth clear, the returned destination receives halfword zero at twice its numeric value and then at the destination itself. Four further two-call groups obtain secondary outputs used for clearing pairs: the first three groups each perform two pairs, and the fourth performs one pair.

There are no explicit reads of clear-target storage in this body. Dependencies and aliases may nevertheless observe or modify it between its five assignments. Its access width and architectural role are not established by its label.

### Dependency-derived halfword phase

Between the third and fourth clears, paired dependency results are forwarded to further calls. Selected high 32-bit portions, shifted left by sixteen, form address bases.

The ordered programming patterns include halfword writes:

- At twice a base.
- At the base plus its masked low-24-bit portion shifted right by fourteen.
- Directly at the base.
- At \(256\) times a base plus a dependency-produced offset, followed by a write at \(256\) times the base.

The extracted offset ranges from zero through 1,023 generally. For a 32-bit base formed by shifting left sixteen, it is a multiple of four. Such a base shifted left eight or ten has a zero low halfword; narrowing those values writes zero.

A payload formed by masking a value to 30 bits, shifting right twenty, then left fifteen can narrow only to zero or 32,768. Other bits do not survive the halfword store.

The trailing sequences also use a base’s extracted low bits, its upper halfword, and an ordinary dependency result to form further destinations and halfword payloads. None is visibly validated.

### State storage: two clears and three captured reads

The following is the explicit state-storage trace, in execution order.

**Initial clear.** After the fourth secondary-output clearing group following the fifth clear-target assignment, state storage is assigned an expression that is zero in the represented dataflow. Five indirect calls follow, then a word zero is stored at four times their final result plus twenty. Many call-separated selector and word-transfer operations follow before the first state-storage read.

**First, delayed read.** Later, immediately after a word store carrying a masked-and-shifted dependency-derived value, state storage is read and captured. Seven indirect calls intervene before the captured value, shifted left five, is written as a word at four times the latest result plus twenty. The destination comes from those calls; the payload comes from the earlier shared read.

**Second clear.** Much later, after a byte transfer from a captured word shifted right twenty-two and a subsequent five-call group, state storage is explicitly assigned zero again. Five calls follow, then a word zero is stored at four times the final result plus twenty.

**Second read.** Immediately after that word-zero store, state storage is read again. Five calls follow. The second selector-storage observation then supplies a destination for a byte store of this captured state value’s low byte. This state capture also supplies shifted arguments to intervening calls and, after nine further calls, the byte payload formed by shifting it logically right twenty-two.

**Third read.** After that latter byte store, five calls intervene before a word is read at sixty-four times the third captured selector value. The word is stored at four times itself plus twenty. State storage is then read a third time; its value multiplied by \(33{,}554{,}432\) captures a later destination base. Five calls follow before the previously read word is stored at that base plus twenty.

Neither later read is required to return zero. Calls and potentially aliasing writes intervene. State-storage loads feed 32-bit arithmetic or captures; exact shared-object declaration and alias boundaries remain **documented_only**.

### Three selector-storage observations

These observations are distinct from the many explicit byte loads used elsewhere as selectors:

| Observation | Immediate effect and retained uses |
|---|---|
| First | Supplies a numeric base for a byte-zero store at base plus seventeen. Five calls and a word-to-selected-byte transfer follow. The captured base is then passed repeatedly to calls, including shifted left two. After seven calls from that transfer, a byte is read at twice the captured base plus one and selects another byte-zero destination. |
| Second | Occurs after the second state-storage read and its following five calls. Supplies the destination base for the low-byte state payload. It is a fresh shared read, not reuse of the first selector observation. |
| Third | Occurs after nine calls following the second observation’s store. Supplies the destination base for the state payload shifted right twenty-two. After five further calls, this captured selector supplies the address of the word read at sixty-four times its value. |

The shared selector’s declaration is absent. Unlike an explicit unsigned-byte selector load, these accesses are not proven to constrain its value to 0–255. Their represented conversions or uses do not establish the underlying storage width.

### Byte selection, word transfers, and address 68

For an **explicit unsigned-byte selector read**, the byte is zero-extended and a byte is written at its numeric value plus seventeen. Thus that particular selection mechanism targets addresses 17–272 inclusive.

Selector addresses include scaled captured values plus one. Payloads include zero, narrowed shifted call results, low bytes of words, words shifted right twenty-two, and masked words shifted right twenty. Calls between repeated selector loads can change their results.

Word accesses repeatedly use displacement twenty, with different scales. This does not establish one common record layout. Later access footprints include words at offsets zero and four, an address at offset twelve passed to dependencies, byte stores at offsets one and seventeen, and another byte store at offset twenty-eight.

There are **three separate fixed-location word reads at numeric address 68**, followed later by a distinct computed-location read:

1. After a word-derived value is captured and a byte at a dependency-derived base plus seventeen is written with eight, address 68 is read as the second argument of the next indirect call. Four more calls follow.
2. That byte location is then written with five. Address 68 is read again as the second argument of the next call. It is not reused from the first read.
3. Much later, following the third state-storage read and subsequent call/byte-transfer sequences, address 68 is read as a word payload. That payload is stored at eight times a newly obtained dependency result plus twenty.

After the third fixed read and its store, five calls intervene. A fourth word read then occurs at **68 plus an extracted offset**. The offset is the low-30-bit portion of that same earlier dependency result shifted right twenty, giving a range of 0–1,023. Its word is stored at four times the latest call result plus twenty.

Even when the offset is zero, this remains a later read event, not reuse of the third fixed-location read. No invariant value at address 68 is established.

### Reduced result and unconditional suffix

Near the prefix’s end, an unsigned 32-bit dependency result is shifted right eighteen and assigned to reduced-result storage. The value lies in 0–16,383. Later explicit arguments derived by shifting that captured reduced value right nineteen are therefore zero.

Subsequent operations include selector reads at numeric address one, byte-zero writes through those selectors, a word store carrying a captured selector to a secondary-output-derived destination, and further call-separated word writes.

Immediately before the final loop, address one is read again as an unsigned byte. A byte at the selected destination plus seventeen receives the low byte of a dependency result shifted left two.

Each iteration then has:

- Five ordered indirect calls, the first receiving the current shifted result and the previously captured selector shifted left eighteen.
- A fresh unsigned-byte read at address one and a selected byte store.
- Five further indirect calls; the first receives the preceding group’s result shifted left two. The final result shifted left two supplies the next iteration.

The loop store uses the entry-to-loop shifted value logically shifted right twenty-two on the first iteration. Later iterations store zero through this path. The freshly captured selector supplies the next iteration’s first call; it need not match the next selector read.

The first call target also depends on control state left by the preceding sequence. The loop is not established to invoke ten invariant dependency identities. No exit, delay, iteration bound, or completion notification is represented.

## Side effects

Direct effects include byte, halfword, and word writes, repeated low-address accesses, five clear-target assignments, two state-storage clears, and the reduced-result assignment.

These effects are not transactional. No rollback or final shared-memory snapshot is promised. Aliasing may affect later observations, including shared reads and reads at address 68.

No explicit allocation or release is identifiable. Passing address-like values to dependencies establishes neither ownership transfer nor permission to retain, allocate, or release storage. Lifetime and dependency ownership effects are **documented_only**.

There is no explicit argument validation, error return, recovery branch, synchronization, or reentrancy protection. Fault behavior and concurrent modification semantics are not established.

## Dependencies

Only F-4e2c4c9bd7cd has a supplied opaque function identity. No resolved opaque IDs are supplied for the indirect dependencies; none are invented here.

Visible dependency interfaces include zero through four explicit arguments, ordinary 32-bit results, paired 32-bit result portions, secondary register outputs, and ignored results. Similar argument shapes do not prove identical callees.

The following remain **documented_only**:

- Dependency identity, actual calling convention, and parameter count.
- Register preservation and secondary-output semantics.
- Global-memory effects and preservation of accessible storage.
- Allocation, retention, ownership, and release behavior.
- Return, fault, nonreturning transfer, and error-reporting behavior.

Captured-value relationships describe the supplied representation. Their realization across calls requires the unresolved machine-state contract; dependencies are not presumed to preserve globals.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Separate seed reads.** If the three seed observations are 2, 3, and 5, the first clears target addresses 320 and 96. The remaining four target 2,097,152 and 1,048,576, twice in alternating order. Using one observation for all six fails this trace.

2. **Repeated clear events.** With returning calls and valid accesses, all five clear-target assignments occur at their stated boundaries. A final zero alone does not demonstrate this behavior.

3. **Delayed state capture.** If the first state read observes 7 and intervening calls change the storage to 9, its specified later word payload remains \(7 \times 32=224\). A subsequent explicit read may observe 9 or another value.

4. **Later state and selector observations.** If the second state read observes 4,194,369, its low-byte payload is 65 and its right-by-twenty-two payload is 1. If the second and third selector observations are 40 and 200, those byte stores target 57 and 217. The later word read uses address 12,800.

5. **Repeated fixed-location reads.** If successive reads at address 68 observe 11, 22, and 33, the first two supply their respective call arguments; the third supplies its word-store payload. No single cached value satisfies all three observations.

6. **Explicit byte selector.** An explicit unsigned-byte selector of 255 selects address 272. This bound does not automatically apply to selector storage with an absent declaration.

7. **Loop and failure boundaries.** If calls return and accesses remain valid, the loop continues with the described selector refreshes and zero-valued stores after its first iteration. If an earlier access faults, no recovery result or reversal of earlier effects is promised.

## Uncertainties

The following remain **documented_only**: complete entry state; signed-overflow and shift semantics; shared declarations and overlap boundaries; alignment and byte order; address validity; dependency effects; concurrency; omitted regions; and actual reachability of the final loop.

These uncertainties do not erase the explicit three seed reads, five clear-target assignments, two state clears and three reads, three selector-storage observations, or three fixed-location reads at address 68.

## Evidence

This contract uses static inspection of the supplied representation only. Direct evidence supports the stated access occurrences, ordering boundaries, captured-value dependencies, narrowing widths, indirect-call structure, and unconditional repeating suffix.

Arithmetic reductions are conditional on the stated 32-bit model. Initialization-like intent is inference, not established purpose. Reported omitted regions and overlapping shared storage limit whole-program conclusions.

No runtime tests have been performed.
