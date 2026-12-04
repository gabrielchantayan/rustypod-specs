<!-- Trusted provenance: F-c9ceedde30fb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c9ceedde30fb

## Purpose

F-c9ceedde30fb performs an ordered sequence of indirect calls and mixed-width memory accesses, then enters an unconditional repeating call-and-byte-write sequence. The supplied static representation has no reachable normal return.

Its established behavior is state manipulation, not a resolved application-level service. Destinations include numerically scaled addresses, dependency-produced addresses, global-derived addresses, address zero, and low numeric addresses selected by unsigned byte reads. Repeated accesses and values retained across calls are part of the contract; final memory contents alone do not describe it.

Initialization, reset, or device-control intent is **inferred**, not established. Global names and annotations do not establish a hardware protocol or successful initialization.

All progress statements below are conditional on preceding calls returning and memory accesses completing. No runtime tests have been performed.

## Interface

### Arguments and auxiliary entry state

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the visible body. |
| Second argument | 32 bits | No explicit use in the visible body. |
| Third argument | Address of a signed 16-bit quantity | Direct halfword destination and numeric operand for scaled addresses and call arguments. |
| Fourth argument | 16 bits | Source of repeated opening halfword writes. |

The third argument is not established as a conventional buffer pointer. Multiplying its numeric address produces distinct addresses, not established element positions within an allocation. No length, capacity, nullability, or ownership contract is supplied.

Execution additionally depends on incoming control-flow state, an auxiliary 32-bit value, an auxiliary signed 16-bit value, globals, and secondary call-result channels. The four arguments do not determine the trace. The complete ABI is **documented_only**.

For descriptive notation, **P** denotes the third argument’s numeric address, **V** the fourth argument’s 16-bit pattern, and **H** the auxiliary signed 16-bit input. These are contract notation, not implementation identifiers.

### Outputs, errors, and requirements

No return value or normal completion is represented. There is no explicit validation, error-result branch, cancellation check, rollback, or cleanup path.

Progress requires executable indirect-call destinations, a compatible actual ABI, accessible memory for every represented width, and target-acceptable alignment. These requirements are not checked by this function. A fault or nonreturning dependency can prevent every later operation while leaving completed writes in place.

## Behavior

### Widths, arithmetic, and global roles

The representation distinguishes 8-bit byte, 16-bit halfword, and 32-bit word accesses. Some dependency results are 64 bits, with their lower and upper 32-bit portions consumed separately.

Byte and halfword stores retain the low eight and sixteen bits respectively. Explicit unsigned byte reads yield values from 0 through 255. Narrowing a word-read result for a byte store does not reduce the source access to a byte read.

Address calculations use represented 32-bit operands. Signed shifts, signed multiplication overflow, conversion between integers and addresses, and their executable interpretation remain **documented_only**. Numerical examples assume supported arithmetic and accessible destinations. Explicit unsigned right shifts are logical. Under a 32-bit bit-vector interpretation, shifting left by sixteen clears the low sixteen bits; later halfword narrowing can consequently produce zero. This conditional consequence does not resolve signed-expression semantics.

The following descriptive global roles distinguish accesses without asserting physical independence:

- **Address global:** the 32-bit storage evaluated three times after the opening stores.
- **Reset global:** storage receiving five explicit zero assignments.
- **Scratch global:** storage receiving two explicit zero assignments and three later reads.
- **Selector global:** storage evaluated three times in the later byte-writing region.
- **Status global:** storage assigned a dependency result shifted logically right by eighteen.

Exact widths of every global symbol, overlap between symbols, volatility, and external modification mechanisms are unresolved. In particular, a selector-global evaluation is not established as an unsigned byte read.

### Opening calls and eighteen halfword stores

Four calls precede the first explicit store:

1. A call receiving twice P and the auxiliary 32-bit input shifted left by four.
2. A call with no explicit arguments represented.
3. A call receiving twice P in both argument positions.
4. Another call with no explicit arguments represented.

The subsequent halfword stores are ordered as follows:

| Events | Numeric destinations, in order | Values |
|---|---|---|
| 1–2 | Twice P; P | V; H shifted left by five |
| 3–4 | 128 times P; 64 times P | V; H shifted left by five |
| 5–10 | Three repetitions of: 128 times P; 64 times P | V; P shifted left by seven |
| 11–18 | Four repetitions of: 128 times P; 64 times P | Zero; P shifted left by seven |

Every value is narrowed to sixteen bits. Aliasing does not remove events or change their order.

Immediately afterward, the address global is evaluated three separate times, before any of the next six stores. The first evaluation is retained for the final four destinations; the second supplies the second destination; the third supplies the first destination.

| Halfword-store order | Destination | Value |
|---|---|---|
| 1 | 64 times the third evaluation | Zero |
| 2 | 32 times the second evaluation | Zero |
| 3–6 | Alternating 1,048,576 and 524,288 times the first evaluation, twice | Zero |

No call separates these evaluations and stores. That does not establish equal evaluation results or authorize replacing them with one snapshot.

### Five reset-global assignments and their intervening sequences

The five zero assignments are separate writes, not one persistent reset state.

| Assignment | Following sequence before the next assignment |
|---|---|
| First | Four calls: four zero arguments; no explicit arguments; two zero arguments; no explicit arguments. |
| Second | Eight calls. A four-zero call and a no-argument call produce a scalar. A call receives that scalar shifted left by eight, zero, the scalar, zero. Its following no-argument call produces another value. A call receives zero, zero, that value, zero. The next no-argument result is duplicated into the first and third positions of a four-argument call whose other positions are zero. One final no-argument call follows. |
| Third | The long split-result and derived-halfword region described below. It ends with four alternating high-selector-derived zero stores before the fourth assignment. |
| Fourth | Seven call pairs, each consisting of an argument-bearing call followed by a call with no explicit arguments. All explicit arguments resolve to zero through retained, explicitly zero operands. Argument counts are four, two, two, four, four, four, and two. Twelve consecutive zero halfword stores to address zero then precede the fifth assignment. |
| Fifth | Four calls produce an ordinary pointer: a four-zero call; a no-argument 64-bit result; a call receiving its lower portion, upper portion, and zero; a no-argument pointer result. Two halfword stores and four further call-pair/store groups follow, as detailed below. |

These assignments establish zero only at their respective write events. The intervening dependencies have no established global-preservation contract.

### Derived halfword accesses and later zero-store multiplicity

After the third reset-global assignment, calls forward lower and upper portions of 64-bit results, pass shifted retained values, and obtain address operands. Six successive derived bases are formed from upper 32-bit result portions shifted left by sixteen. Calls separate their short store groups.

Recurring destinations are twice a derived base, the base itself, the base plus its low twenty-four bits shifted right by fourteen, 256 times the base, and a call-produced displacement added to that last address.

The earliest groups distinguish freshly derived values from halfwords retained from earlier groups:

- The first group performs four halfword writes: zero at twice its base; zero at the low-bit-adjusted destination; a narrowed base-shifted value again at twice the base; and another narrowed base-shifted value at the base.
- The next group also performs four writes. Its adjusted destination receives a halfword retained from the preceding group; its two doubled-base writes are zero.
- Later groups begin with doubled-base and adjusted-destination writes. Calls then intervene before writes to a displaced 256-times-base destination and the undisplaced destination. One displaced write uses a masked-and-shifted retained quantity; subsequent displaced writes are explicitly zero. The undisplaced values retain their own shift and narrowing derivations.

The final derived base then supplies a low-twenty-four-bit-derived address shifted right by eight. That address receives a halfword first at twice its numeric value and then at its base. Two further doubled-base/base pairs target the earlier derived base. Finally, four zero halfword stores alternate destinations scaled by 8,388,608 and 4,194,304 from its unsigned high-half selector.

Following the fourth reset-global assignment and its seven call pairs, **twelve consecutive halfword stores write zero to numeric address zero**. There are no intervening calls between those twelve stores. Their explicit zero operands determine both destinations and values; this is not merely an unspecified null-address sequence.

After the fifth reset-global assignment:

| Pointer source | Ordered halfword destinations | Values |
|---|---|---|
| Ordinary pointer result | Twice its numeric address; its base | Zero, zero |
| First secondary-result pointer, after its call pair | Doubled; base; doubled; base | Four zeros |
| Second secondary-result pointer, after the next call pair | Doubled; base; doubled; base | Four zeros |
| Third secondary-result pointer, after the next call pair | Doubled; base; doubled; base | Four zeros |
| Fourth secondary-result pointer, after the final call pair | Doubled; base | Two zeros |

Each secondary-pointer call pair begins with three zero arguments and ends with a call having no explicit arguments represented. Pointer validity, aliasing, and secondary-result ABI are unresolved; none changes the established store multiplicity or order. No null check is represented.

### Byte-selected accesses and record-like word slots

The next large region interleaves calls, selector reads, byte stores, and word accesses.

An explicitly unsigned selector byte determines a byte-store destination at its numeric value plus seventeen: addresses 17 through 272 inclusive. Sources include scaled operands plus one, with scaling factors that differ between regions. A later selector read is fresh, even when its source address expression repeats.

Word destinations frequently have a scaled operand plus twenty bytes. Values include zero, retained selectors widened to words, scaled dependency results, retained earlier values, other word-read results, and global-read results. The repeated displacement does not establish a shared record type.

Some selector-selected byte stores consume the low byte of a separate word read. Where the selector and word are independent reads within one expression, their relative evaluation order is not established. A separately captured selector does establish a read-before-later-store boundary.

Other established accesses include:

- Word reads at a derived base and four bytes after it.
- Dependency arguments twelve bytes after a derived base.
- Two direct byte-store pairs in which displacement seventeen precedes displacement one.
- A byte write at displacement twenty-eight from a scaled result, followed by a selector-derived byte write.
- A retained base receiving byte value eight at displacement seventeen, then five at that same displacement after intervening calls.
- Repeated word reads at numeric address 68, at their respective positions rather than through an established cached value.

None establishes ownership or a complete structure layout.

### Three selector-global evaluations

The selector global is evaluated three distinct times, separated by substantial call and memory activity.

**First evaluation:** after a call sequence in the earlier byte-writing region, its value is captured and zero is written at that value plus seventeen. Five calls follow: a call receiving a scaled current result, then four calls with no explicit arguments. A derived-record word read and selector-byte read feed another byte write. The retained first global value is then used repeatedly as call arguments, including a left-shift-by-two argument in a later call. Only afterward is a new unsigned selector byte read at twice that retained value plus one, followed by another zero byte store. This byte read is not a fourth global evaluation.

**Second evaluation:** much later, after the second scratch-global read and five intervening calls, the selector global directly supplies a destination for the retained scratch value’s low-byte store. It is not substituted with the first capture.

**Third evaluation:** nine calls follow that low-byte store. The selector global is then freshly captured, and a byte derived from the retained scratch value shifted logically right by twenty-two is written at the fresh capture plus seventeen. Five more calls occur. The same third capture then determines a **word-read address at sixty-four times its value**.

Thus the third evaluation feeds both a byte-store destination and a later word-read address. It is not reevaluated for that word read.

### Two scratch-global assignments and three reads

The first scratch-global assignment follows the fourth secondary-result pointer’s two halfword stores. Its explicit source resolves to zero. Subsequent calls, word-slot updates, selector-driven byte writes, and direct displacement-seventeen/displacement-one byte pairs occur before its first read.

**First read:** a word store of a masked-and-shifted retained quantity completes immediately before the scratch global is read. Its captured value survives seven calls, including split-result forwarding and a four-call no-argument tail. It then supplies a word store as that captured value shifted left by five, at four times the final scalar result plus twenty. Neither the earlier zero assignment nor intervening calls establishes that this read returns zero.

Further calls, word updates, byte writes, the eight-then-five displacement-seventeen writes, record reads, and paired low-byte/shifted-byte operations precede the second scratch-global assignment.

**Second assignment and read:** the global is explicitly assigned zero. Five calls follow: a four-zero call and four calls with no explicit arguments. A zero word is then written at four times the final scalar result plus twenty. Only afterward is the scratch global read again.

That second captured value survives five further calls and supplies the low-byte store using the selector global’s second evaluation. It remains retained across the next nine calls and supplies the shifted-byte store using the selector global’s third evaluation. The byte values therefore derive from one scratch capture, but their destinations derive from two different global evaluations.

**Third read:** after five more calls, a word is read at sixty-four times the third selector-global capture. Let its value be **W**. W is written as a word at four times W plus twenty. The scratch global is then freshly read, and its value multiplied by 33,554,432 determines a retained destination base. Five calls intervene before W is written at that retained base plus twenty.

The third read is neither the earlier scratch capture nor an implied zero. Its destination derivation precedes those five calls.

### Status assignment and terminal loop

Later operations retain additional selectors across calls and word stores. The status global receives an unsigned 32-bit dependency result shifted logically right by eighteen. Its assigned value is therefore between zero and 16,383 at that event. Later calls need not preserve it.

Before the terminal loop, the selector-indexing operand is explicitly zero, making its selector source numeric address one. A call result is scaled by four, an unsigned byte is read from address one, and the scaled result’s low byte is written at selector plus seventeen. The scaled result is also retained as the initial seed.

Each loop iteration contains:

- A call receiving the current scaled value and the retained selector shifted left by eighteen, followed by four calls with no explicit arguments.
- A fresh unsigned byte read from address one, followed by a store of the seed shifted logically right by twenty-two and narrowed to a byte at the new selector plus seventeen.
- A call receiving the newly obtained scalar result shifted left by two, followed by four calls with no explicit arguments.
- A new scaled result for the next iteration; the seed is set to zero.

The first recurring store may depend on the pre-loop seed. Every subsequent recurring store is zero under the represented local-value flow. The pre-loop low-byte store is not repeated each iteration. The selector supplied to the first call is retained from the preceding read; the later destination uses a fresh read.

## Side effects

Direct effects include ordered halfword, byte, and word accesses; five reset-global zero assignments; two scratch-global zero assignments and three later reads; three later selector-global evaluations; and the shifted status-global assignment.

Repeated stores remain distinct even when their addresses and values coincide. Calls can change globals or pointed-to storage before later explicit reads. No preservation, atomicity, synchronization, reentrancy, or thread-safety guarantee is established.

No reliable allocation, release, reference-count, or ownership-transfer behavior is identifiable. Passing an address does not establish borrowing, retention, consumption, or release.

## Dependencies

Only F-c9ceedde30fb has a supplied opaque function identity. No dependency has a resolved opaque ID; indirect dependencies therefore remain unidentified rather than receiving invented service names or identities.

Observed interfaces include no explicit arguments, one through four scalar arguments, address-valued arguments, scalar results, split 64-bit results, and secondary result-channel values. Their calling conventions, side effects, ownership, and return behavior are **documented_only**. Repeated control-address displacement patterns do not establish identical callees.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Opening global captures.** If the three address-global evaluations yield 1, 2, and 3, the six zero-halfword destinations are 192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

2. **Read-before-store boundary.** If the third opening evaluation cannot complete, none of those six stores has occurred. All three evaluations precede a fault at the first store.

3. **Aliasing preserves events.** With P equal to zero and supported zero-address accesses, all eighteen opening halfword-store events remain. The later explicit-zero region independently contains twelve consecutive stores.

4. **Secondary pointers.** If all five later pointer values numerically equal 64, their groups still contain two, four, four, four, and two writes respectively, alternating address 128 before address 64. They do not collapse into two final assignments.

5. **Scratch mutation.** If the first scratch read returns 3 despite the earlier zero assignment, its later shifted word-store value is 96, assuming supported arithmetic.

6. **Independent later captures.** If the second scratch read returns 4,194,308, the second and third selector-global evaluations return 2 and 9, and intervening calls return, the two scratch-derived byte stores write 4 at address 19 and 1 at address 26. The later selector-derived word read uses address 576.

7. **Fresh destination derivation.** If the third scratch read returns 2, its later retained destination is 67,108,884 after adding twenty. Changing the global during intervening calls does not replace that already captured derivation.

8. **Unsigned boundary.** An explicitly unsigned selector byte of 255 selects address 272.

9. **Intermediate state.** The direct byte write of eight precedes the write of five at the same displacement-seventeen destination, with calls between them.

10. **Continuation.** Returning dependencies and accessible memory do not produce completion after one loop iteration. Subsequent recurring seed-derived byte stores are zero, with a fresh selector read each iteration.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, auxiliary entry requirements, and validity of the represented boundary.
- Dependency identities, memory effects, result channels, ownership, and return behavior.
- Signed arithmetic, address conversion, alignment, endianness, and memory accessibility.
- Global widths, overlap, stability, volatility, and physical-read observability.
- Relative ordering of independent reads within expressions.
- Address lifetimes and whether low addresses denote ordinary memory or mapped devices.
- Behavior outside the supplied visible control flow.

Reset or device-control intent remains inference. No successful initialization outcome is established.

## Evidence

This contract is based solely on the supplied static representation, independently of prior prose and feedback.

Established evidence includes the opening ordered stores and three global evaluations; five reset-global assignments; twelve consecutive zero-address halfword stores; the two/four/four/four/two pointer-store groups; two scratch-global assignments and three reads; three later selector-global evaluations with distinct downstream uses; mixed-width memory accesses; and the unconditional terminal loop.

Annotations about omitted unreachable regions and overlapping symbols limit completeness and layout confidence; they do not establish additional behavior.

No dependency resolution, runtime execution, or runtime tests were performed. Acceptance examples express conditional static consequences only.
