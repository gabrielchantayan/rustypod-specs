<!-- Trusted provenance: F-21166dfd1ecb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-21166dfd1ecb

## Purpose

F-21166dfd1ecb performs an extended sequence of dependency calls, calculated-address memory accesses, byte-selected writes, and 32-bit field transformations. The represented path ends in unconditional repetition rather than an ordinary return.

No application-level purpose, successful completion condition, or error-reporting protocol is established. Encoded-reference or packed-state manipulation is plausible **inferred intent**, not an established data model. Calculated values must not automatically be interpreted as valid pointers, array indices, owned objects, or allocation handles.

This contract describes **established static evidence** from the supplied representation. Its completeness is limited by notices concerning invalid instruction data, excluded control-flow regions, and overlapping global storage. All acceptance examples are conditional; no runtime tests have been performed.

## Interface

### Explicit inputs and output

| Input | Represented width | Established use |
|---|---:|---|
| First input | 32 bits; interpretation unspecified | Supplied to the first unresolved indirect dependency. |
| Second input | 32 bits; interpretation unspecified | No explicit consumption is represented in the body. |
| Third input | Unsigned 32 bits | Used in scaled-address calculations, masked region selection, and initialization of an addressable four-byte temporary. |

The represented interface produces no return value. There is no visible ordinary return, including after the terminal loop. Dependencies, faults, or omitted control flow may terminate or redirect execution; their behavior is unknown.

### Additional entry requirements

The explicit inputs do not determine the function’s behavior. The representation also consumes:

- An incoming control-flow value used to calculate the first call target.
- An incoming 32-bit scale word.
- An incoming unsigned 32-bit word used in logical right shifts.
- An incoming base address for early byte stores.
- An additional unconstrained 32-bit word used in an initial word store.
- Two stack-associated words whose initialization is not established.
- A secondary dependency-produced value whose production is not fully described by the represented interface.
- Existing memory at calculated addresses, including low absolute addresses.

The meanings and calling-convention requirements of these additional values are **documented_only**.

A necessary execution precondition is that every reached call target and memory access is valid in the actual environment. The evidence does not establish a sufficient predicate over the three explicit inputs that guarantees this.

### Widths and memory layout

“Word” means 32 bits; offsets are byte offsets. Direct stores are either eight or 32 bits. Some dependency results are represented as 64 bits and consumed as separate low and high 32-bit halves.

Unsigned 32-bit arithmetic discards bits above bit 31. Logical right shifts insert zero bits. Byte stores retain only the low eight bits.

Some address calculations and left shifts use represented signed 32-bit intermediates. Their expressions are visible, but overflow and negative-operand shift behavior are not independently established. Simplifications involving those operations are conditional on ordinary 32-bit machine bit-pattern interpretation.

No byte order, required alignment, access atomicity, volatility, or memory-protection policy is established. Repeated offsets do not establish a conventional structure layout: many bases are themselves scaled or extracted bit fields.

## Behavior

### Dependency calls and ordering

The first observable operation is an unresolved indirect call receiving the first input. Further calls precede the first visible store.

Throughout the represented path, calls separate reads and writes. A dependency result being unused does not make its call removable. Calls displayed without explicit arguments are not established to have no implicit inputs.

Unknown dependencies may alter globals, selector bytes, reachable memory, and addressable temporary storage. No preservation, ownership, or termination guarantee may be inferred from their displayed interfaces.

The body has no general validation phase before calls and memory accesses.

### Early scaled-address updates

An early 64-bit dependency result is followed by:

- A byte store of the incoming scale word at the incoming base plus `0x01`.
- A word store of the result’s high half at the scale word plus `0x34`.
- A dependency invocation receiving the low half shifted left by two.

Later groups use twice, four times, and eight times the incoming scale word. Their byte stores retain the low byte of the applicable scaled value. Their word stores at the scaled value plus `0x34` alternate between a dependency-derived word shifted left by two and the high half of a 64-bit result.

Most early selector-byte updates use the incoming base plus one. One later update instead writes the low byte of the eightfold scale value to absolute address `0x00000001`. These destinations are not interchangeable.

A subsequent dependency result determines a word location at sixteen times that result plus `0x14`. The function writes the additional incoming word there, makes intervening dependency calls, and then writes zero to the same calculated location.

The additional incoming word is unconstrained and may already be zero. The established requirement is the ordered sequence of **initial word store, intervening calls, subsequent zero store**. Neither equality of the two stored values nor assumptions about dependency effects justify collapsing that sequence.

### Self-valued fields and conditional value selection

For a later unsigned dependency result, the function calculates its fourfold value and writes:

- That fourfold value at its own address plus `0x24`.
- An earlier dependency-derived value shifted left by five at the fourfold value plus `0x14`.

It also clears the unsigned result’s top two bits and shifts right by 20, producing a base between zero and 1023. After further calls, it writes that smaller base at its own address plus `0x24`, followed by the earlier shifted value at the smaller base plus `0x14`.

The small base range does not establish that the accesses are valid.

A later 64-bit result controls a conditional replacement. If its low 30 bits are nonzero, the retained fourfold working value is replaced by the incoming unsigned entry word shifted right by 26 and then left by ten. If those 30 bits are zero, the fourfold working value remains selected.

The high half of the 64-bit result is supplied to another dependency. A later invocation receives a dependency-produced word together with the selected working value logically shifted right by five. The condition is not an error, validity, or completion test.

### Byte-selected writes and third-input regions

A recurring operation reads a byte at a calculated source base plus `0x01`, zero-extends that byte, adds `0x11`, and writes one byte at the resulting destination.

Every such selected destination is between `0x11` and `0x110`, inclusive. The selector byte is an address component, not a pointer-sized memory reference.

Each represented selector access is a fresh read. Repeated source expressions do not authorize reusing a previous selector across intervening calls.

The third input is multiplied by `0x200000` using unsigned 32-bit arithmetic. Through a selector at this wrapped base plus one, the function first writes a byte derived from the smaller base described above, then performs three zero writes separated by dependency calls.

During this region, the full third input is copied into a four-byte temporary. Its address is passed to dependencies later in the represented path.

A separate region base is the low 11 bits of the third input multiplied by `0x10000`. After intervening calls, the function reads words from this region in the following order:

1. Offset `0x08`.
2. Offset `0x10`.
3. Offset `0x00`.

The offset-zero word is multiplied by `0x400` to form another selector source base. Selected byte stores using that source include the low byte of the sampled offset-eight word and, after calls, the low byte of that sampled word logically shifted right by 22.

The offset-sixteen word is logically shifted right by five and subsequently left-shifted in several stages. Width truncation applies at each represented stage, rather than only after an unlimited-precision calculation.

### Narrow fields and absolute selectors

An earlier dependency-derived word undergoes successive left shifts by four and 21, followed by a logical right shift by 27. Under 32-bit machine bit-pattern interpretation, the result is between zero and 31.

That five-bit quantity determines several later effects:

- A dependency-produced byte shifted left by two is stored at the quantity plus three, retaining only eight bits.
- The quantity itself is written through the region-derived byte selector.
- Twice the quantity becomes another selector source base for subsequent zero writes.

The function samples one stack-associated word before another series of calls. Later, it reads the byte at absolute address one and writes the sampled word’s upper five bits at the selected destination. After further calls, it reads the absolute selector again and writes the low byte of the other stack-associated word.

The two absolute selector reads need not agree. The first stack-associated value remains a sampled value across intervening calls; the second is consumed at its later represented position.

Another derived unsigned word has its low 22 bits clear because it results from successive left shifts by 12 and ten. Masking it to 22 bits and multiplying by 32 therefore produces zero under the stated width interpretation. Selector reads using that derived base consequently read absolute address one.

### Word-link and clearing sequences

The middle region includes several ordered word-update patterns:

- A sampled selector byte is stored as a word at four times a dependency result plus a calculated base.
- That calculated base is stored at four times the sampled selector plus `0x14`.
- The sampled selector is later stored at four times another dependency result plus `0x14`.
- Four times a dependency result is written at sixteen times that result plus `0x14`.
- A word is then sampled at four times that result plus `0x14`; a shifted portion of the sample is used after intervening calls.

Further sequences retain an earlier fourfold value and write it through newly calculated word destinations. These are observable memory operations, not established linked-list, reference-count, or ownership semantics.

One sequence clears a word at a sampled-byte-derived base plus `0x24`, then reads a word at that base plus `0x74`. After calls, it clears the word at the newly loaded base plus `0x24`, then reads that base’s word at `0x74` as a dependency argument.

Later stores use both high and low halves of dependency results. Calls and retained samples must not be replaced by assumptions that memory still contains earlier values.

### Later selector transformations and temporary exposure

Subsequent selector-write groups repeatedly encode portions of dependency-produced words as bytes. Represented values include a word shifted left by two, its masked portion shifted right by 20, and zero.

Selector source bases are also transformed. One is twice a nine-bit quantity obtained by masking a dependency result to 30 bits and shifting right by 21. Another is a four-bit quantity obtained by shifting the same masked value right by 26.

The addressable temporary initialized from the third input is passed in two dependency invocations. One invocation supplies two zero-valued explicit arguments before its address; another supplies the same retained fourfold value twice before its address.

The body shows no subsequent direct read of the temporary’s contents. This does not establish that dependency writes are irrelevant, that the temporary cannot alias other reachable storage, or that dependencies do not retain its address.

### Identified dependency and paired result stores

F-de87e5a99b91 is called once on the represented path, before the terminal loop.

Its three explicit arguments are equal. Their shared value originates from a dependency result masked to 30 bits and shifted right by 26. That four-bit quantity is shifted left by ten and then logically right by seven. The shared argument is therefore one of:

`0, 8, 16, …, 120`.

No direct result from this invocation is visibly consumed. Its side effects and termination remain unknown.

After further calls, another 64-bit dependency result supplies a low-half word that is stored first at the shared argument plus `0x74`, then, after intervening calls, at four times a dependency result plus `0x74`.

Other stores in this region extract 25-bit and 24-bit quantities from masked dependency results. Their repeated use does not establish object boundaries or allocation provenance.

### Global sampling and later word transformations

The function later samples the low 32 bits represented at absolute address `0x0000003c`. It stores that sampled word at four times an earlier retained word shifted right by seven, plus `0x14`. After intervening calls, it stores the same sample to the same calculated destination again, without another represented sample of the global.

Further groups combine:

- Self-valued word stores at offsets `0x14`.
- Word reads retained across calls.
- Logical shifts by eight and sixteen.
- Fourfold, eightfold, and sixteenfold address calculations.
- Repeated stores to previously calculated destinations.

One store uses a secondary dependency-produced value not fully described by the displayed call interface. Under the represented calculation, its address is that value multiplied by `0x4000000`, plus `0x14`; its stored word is the value multiplied by `0x1000000`. Signed arithmetic interpretation remains unresolved.

Near the end, a direct byte store targets a retained unsigned quantity shifted right by seven, plus `0x1c`. This is distinct from the recurring byte-selector mechanism. The stored value is the low byte of a dependency-produced word shifted left by two.

### Terminal repetition

Immediately before the terminal loop, a dependency result is masked to 30 bits and shifted right by 25, producing a value between zero and 31. The function clears a byte through a selector, makes additional calls, and enters unconditional repetition.

Each represented iteration:

- Invokes a dependency with a retained word and the current loop quantity logically shifted right by eight.
- Makes further calls, then freshly reads a selector and clears its selected byte.
- Passes a dependency result shifted left by two to another dependency.
- Obtains a later result whose shifted forms become arguments or state for the next iteration.

The selector source address is fixed by a retained pre-loop calculation, but the selector byte is read again each iteration.

The first iteration’s right-shifted loop quantity is zero because the initial quantity is at most 31. Later loop quantities arise from a dependency result shifted left by 26; their right-shifted arguments are not necessarily zero under machine bit-pattern interpretation.

There is no visible loop exit, cancellation check, timeout, error branch, or ordinary return.

## Side effects

Established direct effects are byte stores, word stores, memory reads that determine later values or addresses, and dependency invocations.

Stores are not transactional. There is no represented rollback or cleanup boundary. If a dependency or access stops execution, earlier effects may already have occurred.

An initial store and a later zero store remain separate events even when the initial value is zero. Intervening dependencies may observe or modify the location; the later zero store is not established to be redundant.

No allocation, release, ownership transfer, or address-retention semantics can be established from the body. Unknown dependencies may perform any of these operations. Passing temporary storage does not establish whether retention is permitted or safe.

No explicit status code, diagnostic output, bounds check, null check, or exception construction is shown. Fault handling and dependency-specific failures are **documented_only**.

## Dependencies

| Dependency | Established interaction | Unresolved contract |
|---|---|---|
| F-de87e5a99b91 | Receives three equal 32-bit arguments, each eight times a four-bit quantity. | Meaning, memory effects, ownership, failures, preservation, and termination. |
| Unresolved call targets | Supply byte-sized, word-sized, split 64-bit, and incompletely described secondary results; consume transformed values and temporary addresses. | Identities, full signatures, implicit inputs, preservation, ownership, and termination. |

No opaque IDs were supplied for the remaining targets; none are invented here. Similar call expressions do not establish target identity or distinctness.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial word may be zero.** If the additional incoming word is zero, the function still performs the initial zero-valued word store, the intervening calls, and the later zero store. Replacing the sequence with one store does not preserve the represented behavior.

2. **Intervening mutation.** If a dependency changes that word location after the initial store and before the later clear, the subsequent store writes zero to the calculated location. The initial value need not have been nonzero.

3. **Third-input aliasing.** Third inputs differing by `0x800` have equal masked region bases and equal wrapped products by `0x200000`. Whole-function equivalence does not follow: the full input is copied into temporary storage.

4. **Selector boundary.** A selector byte of `0xff` selects destination `0x110`. A selector byte of zero selects `0x11`.

5. **Fresh selector reads.** If a dependency changes a selector from `0x20` to `0x30`, successive selected writes target `0x31` and `0x41`, respectively.

6. **Truncation.** A byte store of a derived value whose low 16 bits are `0x1234` writes `0x34`. A word store retains all 32 represented bits.

7. **Conditional boundary.** A relevant 64-bit result with low half `0xc0000000` does not trigger replacement of the working value. Low half `0x00000001` does.

8. **Equal dependency arguments.** If the four-bit quantity is 15, F-de87e5a99b91 receives 120 in all three explicit argument positions.

9. **Sample retention.** If the global word changes after its sample but before the repeated store, that repeated store still uses the earlier sample in the represented body.

10. **Terminal execution.** Assuming all calls return and all accesses complete, reaching the terminal loop does not lead to an ordinary return. Its first right-shifted loop-state argument is zero; later ones require the newly derived state.

## Uncertainties

The following remain **documented_only**:

- Application purpose and data-structure meanings.
- Completeness and accuracy of represented control flow.
- Full calling convention and additional entry-state requirements.
- Validity of calculated addresses and call targets.
- Signed overflow and negative-operand left-shift interpretation.
- Byte order, alignment, volatility, atomicity, and concurrency behavior.
- Initialization and lifetime of stack-associated storage.
- Dependency mutation, preservation, ownership, retention, failure, and nonreturn behavior.
- Alternate entries, exits, or error handling in excluded regions.

No final normalized memory state is established. Unknown calls intervene throughout, and the visible path continues into an unconditional loop.

## Evidence

**Established static evidence:** three explicit 32-bit inputs; additional consumed entry state; interleaved calls and memory operations; eight-bit and 32-bit stores; split 64-bit dependency results; width-sensitive masks and shifts; one identified dependency invocation; and unconditional terminal repetition.

The initial word-store sequence uses an unconstrained incoming word, followed by dependency calls and an explicit zero store to the same calculated location. No nonzero requirement or preceding nonzero test is represented.

**Evidence limitations:** supplied notices identify invalid instruction data, excluded control-flow regions, and overlapping global storage. These limit conclusions about interfaces, reachability, layouts, and completeness.

**Inferred intent:** packed-state or encoded-reference manipulation is plausible but supplies no additional acceptance requirements.

No runtime tests have been performed. No observed execution, successful completion, fault outcome, or dependency semantics are asserted.
