<!-- Trusted provenance: F-efe9ce0c535a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-efe9ce0c535a

## Purpose

F-efe9ce0c535a performs an ordered, state-changing sequence of indirect calls and mixed-width memory accesses, followed by an unconditional repeating call-and-write sequence. The supplied body has no normal return path.

Its observable behavior is not a transformation of a conventional input buffer into an output buffer. Numerical addresses are scaled, masked, shifted, and combined with call results. Repeated writes, fresh shared-memory reads, and calls between accesses are significant.

**Inferred intent:** the clearing phases and terminal repetition are consistent with initialization followed by continuing service. No device, protocol, or application purpose is established.

This contract describes static evidence. It does not assume that inaccessible-looking addresses are mistakes, that unknown calls preserve state, or that repeated stores can be removed.

## Interface

### Presented arguments

| Argument | Presented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the supplied body. |
| Second | Opaque 32-bit value | No explicit use in the supplied body. |
| Third | Address of signed 16-bit storage | Direct halfword destination and numerical source for address calculations and call arguments. |
| Fourth | Opaque 16-bit value | Source of repeated initial halfword stores. |

The third argument is not established to identify an array, structure, allocation, or contiguous writable region. Multiplying its numerical address derives another numerical address; it does not establish an element access.

The absence of explicit uses of the first two arguments does not resolve the actual calling convention or their possible significance to indirectly invoked execution.

### Additional entry state

Execution also depends on:

- An inherited continuation-related value used to derive the first call target.
- An inherited machine-word value shifted left by four for an early call.
- An inherited signed 16-bit value shifted left by five for initial stores.
- Shared seed, reset, scratch, control, and supervisor-result locations.
- Low-address memory and memory selected by call results.
- Apparent 64-bit results and secondary result channels.

These descriptive shared-location labels do not imply semantic roles, ownership, distinct storage, or non-overlap.

### Completion and preconditions

No returned scalar, status, output length, or error indication is established. If execution reaches the terminal loop and its calls continue returning, execution repeats indefinitely.

Traversing any prefix requires executable indirect targets, valid accesses of the displayed widths, suitable alignment, and meaningful inherited state. Returned values used as addresses must identify accessible destinations. No visible validation enforces these requirements; a non-null third argument is insufficient.

## Behavior

### Widths, arithmetic, and observations

Byte, halfword, word, and two-word quantities have presented widths of 8, 16, 32, and 64 bits. Byte and halfword stores retain only their source’s low 8 or 16 bits.

Unsigned right shifts are logical. Apparent two-word results are separated into low and high 32-bit components, both of which may affect later operations.

Address calculations are predominantly presented at 32-bit width. Exact signed-overflow, signed-left-shift, and address-wrap semantics remain **documented_only**. Conclusions involving modular arithmetic below are conditional on a 32-bit modular target interpretation.

Byte order, atomicity, and memory-ordering guarantees are not established. The specified order is the displayed order of accesses and calls, not a guarantee about externally observed bus transactions.

A captured value remains the source for its later displayed uses unless explicitly replaced. A later read of the same location is a new observation. Neither an earlier clear nor an earlier read establishes the contents after intervening calls.

### Initial calls and halfword writes

Four indirect calls precede the first displayed store. The first receives twice the third argument’s numerical value and the inherited word shifted left by four. Another receives the doubled third-argument value in both displayed argument positions.

The initial halfword writes then occur in this order:

1. The fourth argument is written at twice the third argument’s numerical address.
2. The inherited signed halfword, shifted left by five and narrowed, is written directly through the third argument.
3. Four pairs follow: the fourth argument is written at 128 times the third argument’s address, followed by a write at 64 times that address. The first pair’s second value is the shifted inherited halfword; the next three use the low 16 bits of the third argument’s numerical value shifted left by seven.
4. Four further pairs write zero at the 128-times destination and that same address-derived halfword at the 64-times destination.

There is no displayed initial read through the third argument. Aliasing can make later stores replace earlier contents, but does not remove any access.

### Three seed observations and the five reset assignments

The seed location is read **three separate times**, all before the first seed-derived clearing store:

| Observation order | Use |
|---|---|
| First seed read | Captured for the later 1,048,576-times and 524,288-times destinations. |
| Second seed read | Determines the 32-times destination. |
| Third seed read | Determines the first clearing destination, scaled by 64. |

The halfword clearing order is: 64 times the third observation; 32 times the second observation; then 1,048,576 times and 524,288 times the first observation, with that final pair repeated once.

No equality between the three observations is established. There are no displayed calls between them, but concurrent changes, special read semantics, or another execution mechanism are not excluded.

The reset location receives exactly five explicit zero assignments in the displayed prefix:

| Assignment | Phase boundary |
|---|---|
| First | Immediately after the six seed-derived halfword clears. |
| Second | After the following four indirect calls, before another zero-argument call sequence. |
| Third | After the next eight indirect calls, before the long result-dependent halfword phase. |
| Fourth | After that phase’s final alternating clears at destinations scaled by 8,388,608 and 4,194,304. |
| Fifth | After the subsequent zero-derived phase’s twelve halfword stores, before result-channel destination clearing. |

These assignments do not save or restore prior state. Calls between assignments may modify the reset location.

### Result-dependent halfword programming

The long phase between the third and fourth reset assignments uses call results to form addresses and stored values. Several destination bases are high 32-bit result components shifted left by 16.

The first such base receives, in order: zero at twice the base; zero at the base plus its low-24-bit value logically shifted right by 14; a narrowed base shifted left by two at twice the base; and a narrowed base shifted left by eight at the base.

The next base receives: zero at twice the base; the previously captured halfword at its masked-offset destination; another zero at twice the base; and a newly captured shifted halfword at the base.

Four later base groups each begin with a store at twice the new base and a store at its masked-offset destination using a previously captured halfword. Each then includes an offset-producing call pair and ordered stores at:

- 256 times the base plus the returned offset.
- 256 times the base.

The first of these four groups derives its offset-destination halfword from selected bits of the captured address. The remaining three use zero there. Their base-scaled stores use narrowed shifted address values; one group uses a left shift of ten rather than eight.

The final group additionally writes through a compact address obtained by masking the base to 24 bits and shifting right by eight. It propagates the low halfword of an offset result, clears the original base twice with intervening doubled-base writes, and finishes with four alternating clears at the 8,388,608-times and 4,194,304-times destinations derived from the base’s upper half.

Under 32-bit modular arithmetic, bases shifted left by 16 have zero low halfwords, making several narrowed values zero. This does not eliminate their stores, offset calls, or destination calculations.

### Zero-derived and result-channel clearing

After the fourth reset assignment, fourteen displayed indirect calls precede twelve halfword stores whose displayed arithmetic produces address zero and value zero. These are twelve accesses, not one final-state requirement.

After the fifth reset assignment:

- Four calls produce an apparent primary address; zero is written at twice that address and then at the address.
- Four subsequent call pairs produce secondary-channel destinations. The first three receive two repetitions of doubled-address clear followed by direct-address clear. The fourth receives one such pair.
- The scratch location is then explicitly assigned zero for the first time.

Secondary-channel destinations are not established as ordinary language-level return values.

### Byte selection and recurring word layouts

A long byte-directed phase follows. A common relationship is an unsigned byte read, frequently at a derived base plus one, followed by a byte write at the byte’s numerical value plus 17. Such a destination ranges from 17 through 272 inclusive.

This is not a full-width pointer load. Other accesses use full word-derived addresses directly, so the 17–272 bound does not apply to every byte store.

Recurring footprints include word slots at scaled bases plus 20, word sources at bases plus four, and direct byte fields at offsets one, 17, and 28. These relationships do not establish a common structure or allocation layout.

Calls separate many reads and writes. Some subsequent destinations use freshly read selector bytes; others use captured selectors or addresses. These cases are not interchangeable.

### Ordered shared and low-address observations

The following chronology distinguishes the meaningful shared observations from the recurring patterns above.

**First control observation.** During the long byte-directed phase, the control location is read and its value, converted to the displayed unsigned word form, selects a zero-byte destination at that value plus 17. After calls and an intervening word-to-byte update, a byte is read at twice this captured control value plus one; that byte selects another zero-byte destination. This latter access is not another control-location read.

**First scratch observation.** Later, after word propagation and paired direct byte-field updates, a word is written to a call-derived slot at four times a result component plus 20. The scratch location is then read and captured. Following seven indirect calls, the captured scratch value shifted left by five is written as a word at four times a newly returned value plus 20. This uses the captured observation, not a fresh scratch read.

**The byte assignments of 8 and 5.** Still later, a word at a retained base is read and shifted left by ten. The byte at that base plus 17 is assigned 8. A fresh 32-bit read at numerical address 68 supplies an argument to the next indirect call. After that five-call chain, the same retained byte destination is assigned 5. Address 68 is then read again for an argument to the next call. The two word observations are distinct and occur after their respective byte assignments.

**Second scratch clear and second scratch observation.** After further call-separated propagation, the scratch location is assigned zero again. Five calls follow, then a zero word is stored at four times the resulting value plus 20. Only then is the scratch location read for the second time. Its captured unsigned word supplies two later byte updates and call arguments. Its value is not established as zero.

**Second and third control observations.** After five more calls, the control location is read afresh. The low byte of the second scratch observation is written at this control value plus 17. Nine calls separate this update from another fresh control read. The low byte of the captured scratch value logically shifted right by 22 is written at the new control value plus 17. These destinations need not agree.

**Third scratch observation.** After another five-call chain, a word is read at 64 times the third control observation. That word is written at four times its own numerical value plus 20. The scratch location is then read a third time, after that store, and multiplied by 33,554,432 to capture a later destination base. Following five calls, the previously read word is written at this base plus 20. This destination uses the third scratch observation, not either earlier one.

**Later address-68 observations.** Subsequent call chains perform two byte-selected updates using a fresh selector read for each update. A later call result then determines a word destination at eight times that result plus 20; a fresh 32-bit read at numerical address 68 supplies the stored word. After five more calls, another word is read at a derived address plus 68 and copied to four times a newly returned value plus 20. The derived address is the earlier unsigned result masked to 30 bits and logically shifted right by 20, hence lies between zero and 1023. Even if it is zero, this remains a later, separate read of address 68.

Thus the displayed prefix contains three explicit scratch reads, three explicit control reads, three direct word reads at numerical address 68, and a subsequent word read at a derived address plus 68. Intervening calls may change every shared or referenced location.

### Final propagation and terminal loop

The remaining prefix includes further byte-selector reads, word stores, and calls. One unsigned call result is logically shifted right by 18 and assigned to the supervisor-result location. The assigned numerical value is at most 16,383; later calls need not preserve it.

Before the terminal loop, the function reads the selector byte at numerical address one and writes the low byte of a call-derived word, scaled by four, to selector plus 17. It retains that word as both the initial current value and the initial high-bit source.

Each iteration contains two ordered chains of five indirect calls:

- The first chain receives the current value and the previously captured selector shifted left by 18.
- Address one is read again after that chain.
- A byte is written to the newly read selector plus 17, using the low byte of the retained high-bit source logically shifted right by 22.
- The second chain starts with the first chain’s final result scaled by four.
- Its final result, scaled by four, becomes the next current value.
- The retained high-bit source is set to zero.

Consequently, the first loop-body byte may be nonzero; every subsequent loop-body byte is zero if execution continues. The selector is nevertheless freshly observed each iteration. There is no displayed exit condition.

## Side effects

Direct effects include ordered 8-bit, 16-bit, and 32-bit stores; shared-state assignments; low-address reads; indirect-result propagation; and indefinite indirect calls and byte updates.

No identifiable allocation or release primitive establishes ownership transfer. The third argument and call-derived addresses are used without visible ownership or lifetime validation. Unknown callees may allocate, retain, release, invalidate, or modify memory.

No explicit error reporting, rollback, cleanup, lock, barrier, or atomic-access guarantee appears. A fault or nonreturning call may stop execution after earlier effects have occurred. Thread safety, interrupt safety, and reentrancy remain unestablished.

## Dependencies

The supplied identity mapping resolves only F-efe9ce0c535a. No external callee has a supplied opaque function ID; all indirect dependencies remain unidentified.

Visible roles include entry-derived dispatch, fixed-expression dispatch, apparent word and two-word result production, secondary result channels, and calls with discarded results.

Repeated target-expression patterns do not establish dependency identity. Discarded results do not make calls removable. Signatures, memory effects, global preservation, ownership behavior, and termination are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Distinct seed observations

If the three seed reads yield one, two, and three respectively, the seed-derived halfword clearing destinations, in order, are:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

This example requires valid destinations and the stated arithmetic interpretation. Using one seed value for all six stores fails the contract.

### Initial ordering and narrowing

With returning preliminary calls, valid destinations, and fourth argument 0x1234, the first halfword store writes 0x1234 at twice the third argument’s address. Four later stores write 0x1234 at the 128-times destination, followed by four zero stores there, interleaved with the specified 64-times writes.

If the inherited signed halfword is three, its shifted and narrowed value is 96. Both the direct third-argument store and the first 64-times store receive 96.

### Fresh shared reads

Suppose the second scratch observation is 0x004000AB. The two scratch-derived byte updates write 0xAB and one respectively. If the intervening control reads produce different values, those bytes go to different destinations.

If the third scratch observation is one, its later word destination is 33,554,452 under the stated arithmetic model. Substituting the second scratch observation changes the destination and is unacceptable.

### Separate address-68 observations

If address 68 yields different words at its three direct reads, the two calls associated with assignments 8 and 5 receive their respective observations, and the later word store receives the third. No requirement makes these values equal.

### Selector and loop boundaries

A selector byte of 255 selects numerical address 272, not a signed-negative address.

If the retained pre-loop current value is 0x00400000, the first loop-body high-bit byte is one; subsequent loop-body bytes are zero. Fresh selector observations may direct those writes to different addresses.

### Interrupted execution

If a later halfword store faults, earlier successful stores remain effects of the executed prefix. No rollback or error return is required by the displayed body.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and inherited-state initialization.
- Indirect dependency identities, signatures, effects, and nonlocal behavior.
- Interpretation of apparent two-word and secondary-channel results.
- Exact signed arithmetic, address wrapping, alignment, and byte order.
- Accessibility and meaning of numerical addresses, including zero.
- Declared widths and overlap relationships of named shared locations where not independently supplied.
- Whether accesses denote ordinary memory, mapped registers, or another mechanism.
- Synchronization, ownership, and lifetime guarantees.
- Completeness of the supplied representation relative to the original executable.

The terminal loop establishes no normal return in the displayed control flow; it does not rule out faults, nonreturning dependencies, or nonlocal transfers.

## Evidence

This contract is based solely on the supplied static representation.

Established evidence includes the three separately displayed seed reads; five reset zero assignments; two scratch clears and three scratch reads; three control reads; distinct address-68 observations; mixed-width ordered accesses; indirect-result-dependent addresses; and the unconditional terminal loop.

Initialization and service terminology expresses inferred intent only. No tools, implementation access, dependency resolution, executable inspection, or runtime tests have been used. The acceptance examples are conditional expectations, not observed executions.
