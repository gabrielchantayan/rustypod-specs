<!-- Trusted provenance: F-8c8f3fb0bba3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8c8f3fb0bba3

## Purpose

F-8c8f3fb0bba3 performs a finite, ordered prefix of indirect calls, shared-state observations, and memory writes, then enters a loop with no represented exit. Its observable result is an execution trace rather than a returned value.

No application-level purpose is established. Initialization, configuration, and repeated servicing are possible interpretations, not acceptance requirements.

This contract distinguishes:

- **Established static evidence:** represented control flow, access widths, ordering, and value dependencies.
- **Inferred intent:** possible explanations without contractual force.
- **documented_only:** behavior unresolved by the supplied representation.

Progress through any phase requires preceding calls to return normally and required accesses and control transfers to succeed. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width or form | Established use |
|---|---|---|
| First argument | 32-bit integer | Supplies the initial byte-write address and two identical shifted arguments to the first call. |
| Second argument | Opaque 32-bit value | No explicit use is shown. Unknown machine-level call interfaces prevent a broader irrelevance guarantee. |
| Third argument | Pointer to 16-bit storage, with represented 32-bit address conversions | Its numeric address supplies scaled call arguments, write destinations, and stored values. |
| Fourth argument | Opaque 16-bit value | Supplies repeated halfword writes in an early uninterrupted burst. |

The third argument is not established as a conventional output buffer. Multiples of its numeric address become destinations; no bounded base-plus-index allocation is demonstrated.

### Hidden inputs and shared storage

Execution also depends on an incoming byte not defined by the explicit arguments, incoming execution state determining the first call target, shared storage, and dependency results. Some results are represented as 64-bit quantities; others include unresolved secondary outputs.

Neutral documentation labels identify shared locations:

| Label | Established interaction |
|---|---|
| **H** | Three consecutive 32-bit observations immediately before six calculated halfword clears. |
| **Z** | Five explicit assignments of zero at distinct points between the H-derived clears and the later result-derived clear phases. |
| **S** | Two explicit clears followed by three separately timed observations consumed as 32-bit values. |
| **A** | Separately observed address-valued storage supplying direct byte destinations at offset 17 and subsequent addressing. |
| **Q** | Receives an unsigned dependency result logically shifted right by 18 near the prefix’s end. |

These labels identify represented accesses, not proven-disjoint allocations. They do not exclude overlap with each other or with calculated destinations.

The declaration and access width of Z are not supplied. Its five zero assignments are nevertheless established direct state changes. A undergoes represented 32-bit address conversions; its underlying declaration width is unresolved. Q’s declaration width is likewise not supplied.

Valid call targets, readable sources, writable destinations, suitable alignment, and applicable pointer conversions are preconditions. No represented validation establishes these properties for arbitrary inputs.

### Outputs, ownership, and termination

No normal return or return value is represented. If the final loop is reached and its operations continue normally, execution remains there indefinitely.

No status result, timeout, cancellation interface, error recovery, or failure cleanup is shown. Dependencies may block, fault, terminate execution, or transfer control elsewhere.

No direct allocation or release is identifiable. Ownership transfer, dependency retention of addresses, and post-call memory validity are not established.

## Behavior

### Ordering and arithmetic model

Distinct reads and repeated writes remain distinct events, including writes of identical bits to the same destination. A final-memory snapshot is insufficient to characterize behavior.

Calls are observable boundaries. No unknown dependency is assumed to preserve shared storage, selectors, memory contents, validity, or ownership. A captured value remains the earlier observation; later reads are independent.

Byte, halfword, and word accesses have represented widths of 8, 16, and 32 bits. Narrowing retains the corresponding low bits. Unsigned masks and logical right shifts support bit-level conclusions. Signed-looking multiplication and left shifts do not establish portable overflow behavior. Address examples are conditional on the applicable arithmetic and address-conversion model.

Ordering here follows the supplied static representation. Machine-level access decomposition, atomicity, and cross-context visibility remain **documented_only**.

### Entry and indirect-call prelude

The first direct effect writes the hidden incoming byte at the numeric address equal to twice the first argument. This precedes the first dependency call.

F-unresolved-01 receives two identical shown arguments, each formed by shifting the first argument left by 12 bits. Its target depends on incoming execution state.

An extensive ordered sequence of calls collectively labeled F-unresolved-02 follows. Established relationships include:

- Passing a result unchanged together with that result shifted left by two.
- Passing selected results shifted left by two.
- Writing the hidden byte at result-derived addresses shifted left by three.
- Following several such byte writes with calls receiving two identical arguments formed from the same result shifted left by 14.
- A later hidden-byte write using a result shifted left by 23, followed by a call with two shown zero arguments.

Calls with no shown arguments are not established zero-input functions.

### Mask-controlled extension

An unsigned 32-bit dependency result controls an optional extension. Before the condition is evaluated, a shared 32-bit value is captured and the hidden byte is written at the controlling result shifted left by three.

The extension executes exactly when the controlling result’s low 30 bits are zero. Its high two bits do not affect the condition.

The extension begins with a call having one shown zero argument. After intervening calls, another call receives the previously captured shared observation shifted left by two, not a fresh observation.

Both paths continue into later call groups. The continuation’s target can depend on the path’s preceding target state; a common dependency identity is not established.

### Third-argument halfword burst

Two address-fed calls use doubled numeric addresses derived from the third argument and an address shifted left by six. Additional calls precede an uninterrupted burst of eighteen halfword writes.

Using the third argument’s numeric address as the basis, the burst first writes:

1. The fourth argument at twice the basis.
2. The low 16 bits of the basis shifted left by 15 at the unscaled basis.

The remaining sixteen writes alternate between destinations equal to 128 times and 64 times the basis:

- The 128-scaled destination receives the fourth argument four times, then zero four times.
- Each of those eight writes is followed by a write at the 64-scaled destination.
- The first paired value is the low 16 bits of the basis shifted left by 15.
- The remaining seven paired values are the low 16 bits of the basis shifted left by seven.

No dependency call intervenes within the burst. Coincident destinations do not eliminate events or change their order.

### Three H observations and six clears

Immediately afterward, H is read three times before the first of six zero-valued halfword writes.

| H observation | Consumers |
|---|---|
| First | Final four destinations, scaled by 2²⁰, 2¹⁹, 2²⁰, and 2¹⁹. |
| Second | Second destination, scaled by 32. |
| Third | First destination, scaled by 64. |

The write order is therefore: third observation times 64; second observation times 32; first observation times 2²⁰; first observation times 2¹⁹; then those last two destinations again.

No call or write separates the H reads. This does not establish equal observations for externally mutable or access-sensitive storage. Even an explicit stability assumption does not alone justify removing read events from an access-trace contract.

### Five explicit Z clears and their phase boundaries

Z receives five explicit assignments of zero. These are direct effects of F-8c8f3fb0bba3, not effects delegated to unknown dependencies. Each occurs whenever execution reaches its position.

| Assignment | Required position in the represented trace |
|---|---|
| **Z clear 1** | Immediately after the sixth H-derived halfword clear, before the following initial call groups. |
| **Z clear 2** | After those initial call groups, before the next result-processing call phase. |
| **Z clear 3** | After that result-processing phase, before the first extended sequence consuming represented 64-bit dependency results. |
| **Z clear 4** | After the extended result-derived halfword phases and their trailing calculated clears, before the zero-valued-local call phase. |
| **Z clear 5** | Immediately after the twelfth zero-address halfword write, before the next call phase. |

The first interval is identifiable by four calls: one with four shown zeros; one with no shown arguments; one with two shown zero-valued retained arguments; and one with no shown arguments. Z clear 2 follows the fourth call.

Between Z clears 2 and 3, the next call phase begins with four shown zeros. Subsequent calls consume results in combinations including a result shifted left by eight, unshifted results, and zeros. Z clear 3 follows the final call in that phase and precedes the call introducing the extended 64-bit-result sequence.

Z clear 4 occurs only after the extended sequence’s result-derived halfword writes, including its trailing repeated clears at scaled destinations. It precedes the calls whose shown arithmetic operands are established as zero-valued locals.

Z clear 5 directly follows the twelve halfword writes at address zero. No call or other represented memory write separates that burst’s last write from this Z assignment. The next phase begins with four shown zero arguments and then consumes a represented 64-bit result.

The five assignments cannot be collapsed into one initial clear or one final clear. Intervening calls may modify Z; calculated writes may alias it; access-sensitive storage may distinguish repeated writes. No claim that Z stays zero between assignments, or afterward, follows. The unknown assignment width does not make the assignments themselves unresolved.

### Result-derived halfword phases

After Z clear 3, multiple call sequences consume represented 64-bit results. Logical right shift by 32 extracts an upper component; upper and lower components have different consumers.

Several address bases derive from result components shifted left by 16. A recurring related destination adds an offset obtained by masking the basis to 24 bits and logically shifting the masked quantity right by 14. This is neither doubling nor a fixed next-halfword offset.

Other writes use doubled bases, result-derived additions, narrowed shifted values, and retained earlier values. Calls between bursts do not refresh retained observations.

Following the trailing calculated clears, Z clear 4 marks entry into the zero-valued-local call phase. Its local arithmetic establishes zero addresses and zero halfword values. After intervening calls, twelve separate halfword writes of zero occur at numeric address zero. They are not abstract no-ops.

Z clear 5 immediately follows. Further calls then supply a primary address result and unresolved secondary address results for additional halfword clears. Several bursts repeatedly write zero at an address and its doubled form. The availability and validity of secondary results are unresolved calling-convention prerequisites.

### Selected-byte transfers and word-bearing layouts

Much of the later prefix combines word accesses at scaled bases plus byte offset 20 with unsigned byte-selector reads at calculated addresses plus one.

A selector is zero-extended and increased by 17 to obtain the byte-write destination. Selected destinations therefore range from numeric address 17 through 272 inclusive. The selector is not a pointer-sized field.

Transferred values include low bytes of loaded words, shifted dependency results, and logically right-shifted retained quantities. Calls frequently separate a potentially nonzero transfer from a later clear. A later selector observation may choose a different destination.

Selector sources include bases scaled by 2, 4, 64, 128, 1024, 2048, and larger shifts. These relationships do not establish a common record type.

Other fragments include word reads at offsets zero and four, passing an address at offset 12, direct paired byte writes at offsets 17 and one in that order, a byte write at offset 28, and word stores at offset 20 from differently scaled bases. No common allocation size, record count, or contiguous-buffer guarantee follows.

### Separate S observations

**First clear and subsequent observation.** After the secondary-result halfword-clear phases, S is explicitly assigned zero. Many calls and accesses intervene before its first subsequent read.

That read follows a result-derived word store. Further calls precede a word store at a dependency-derived destination scaled by four plus 20, receiving the captured S value shifted left by five. The value depends on S when read, not when cleared or eventually consumed.

**Second clear and subsequent observation.** Much later, S is cleared again. A call group beginning with four shown zeros follows. A dependency-derived destination scaled by four plus 20 receives a zero word; S is then read afresh.

The second captured observation supplies:

- A low byte for a direct write using a fresh A observation plus 17.
- A call argument shifted left by two.
- A later argument logically shifted right by six.
- A direct byte value logically shifted right by 22 and narrowed to eight bits.

These consumers retain the second observation across calls.

**Third observation.** After the second direct byte write and further calls, a word is loaded using the last captured A scaled by 64. That word is stored at four times its own value plus 20.

S is then read again. This third observation determines a destination equal to S scaled by 2²⁵ plus 20. Calls intervene before the previously loaded word is stored there. Earlier clears do not prove that destination is address 20.

### Separate A observations

An earlier A observation supplies a direct zero-byte destination at captured address plus 17. The retained value also supplies repeated unshifted call arguments, a shifted argument, and later selector addressing.

Following S’s second clear and subsequent observation:

1. A fresh A observation selects the destination for the low byte of captured S.
2. Dependencies execute.
3. Another fresh A observation selects the destination for the low byte of captured S logically shifted right by 22.
4. Further dependencies execute.
5. The last captured A supplies the word-read address through scaling by 64.

These A observations need not agree. The final word read uses a retained address but observes memory contents when the read occurs.

### Fixed address 68 and calculated address plus 68

The word at numeric address 68 is read separately at three points:

- After a direct byte destination receives 8, a fresh read supplies a call argument.
- After intervening calls, the retained direct destination receives 5; another read supplies a following call argument.
- Much later, another read supplies a word-store value at a dependency result scaled by eight plus 20.

A later, separate word read uses a calculated address plus 68. The calculated component is an unsigned result masked to 30 bits and logically shifted right by 20, ranging from zero through 1023.

Even when that component is zero, this remains a later observation, not a reuse of an earlier read at 68.

### Final nonterminating phase

Near the prefix’s end, Q receives an unsigned 32-bit dependency result logically shifted right by 18. Another result later undergoes the same shift and feeds calls without a represented Q assignment.

Each shifted value is at most 16,383; a further logical right shift by 19 yields zero.

Before the loop, a zero-valued selector-address basis causes a byte read at address one. The selected destination receives the low byte of a dependency result shifted left by two. That shifted quantity is separately retained as the initial carried value.

Each iteration contains two ordered call groups:

- The first begins with the current two-bit-shifted result and the retained selector shifted left by 18. After the group, address one is reread, and the newly selected destination receives the low byte of the carried value logically shifted right by 22.
- The second begins with the preceding group’s result shifted left by two. Its final result, shifted left by two, supplies the next iteration’s current value.

At the end of the first completed iteration, the separate carried value becomes zero and remains zero. The first corresponding loop write may be nonzero; subsequent corresponding writes are zero. Selector rereads continue, so destinations may change.

No exit predicate, bound, explicit delay, or normal return is represented.

## Side effects

Direct effects include 8-, 16-, and 32-bit accesses, repeated shared observations, calculated writes, low-address accesses, and potentially unbounded calls and selected-byte writes. Represented 64-bit results do not establish 64-bit memory accesses.

Z’s five direct zero assignments are additional established state changes at the specified phase boundaries. Their access width remains **documented_only**; their existence, value, count, and relative placement do not.

There is no represented transaction or rollback. Earlier effects may remain observable if a later operation fails. A failure before a Z assignment does not guarantee that assignment occurs.

Dependencies may allocate, release, retain, mutate, or invalidate storage. No ownership or preservation guarantee is inferred. Thread safety, interrupt safety, reentrancy, barriers, and cross-context ordering remain **documented_only**.

## Dependencies

Only F-8c8f3fb0bba3 has a supplied resolved opaque function ID.

| Opaque documentation ID | Established interaction | Unresolved contract |
|---|---|---|
| **F-unresolved-01** | Entry-context-derived call after the initial byte write, with two identical shifted arguments. | Identity, complete interface, results, effects, ownership, errors, and termination. |
| **F-unresolved-02** | Collective label for subsequent indirect calls; results feed arguments, addresses, and stored values. | Individual identities, hidden inputs, preservation, secondary outputs, ownership, errors, and termination. |

The collective label does not assert a shared target. In particular, calls between Z assignments may change Z; the explicit assignments remain this function’s own effects.

## Acceptance examples

These are conditional static expectations, not executed tests. They assume valid accesses and applicable arithmetic.

1. **Entry order.** First argument 16 and hidden byte 165 produce a byte write of 165 at address 32 before F-unresolved-01 receives two arguments of 65,536.

2. **Masked branch.** Controlling values zero, 0x40000000, 0x80000000, and 0xC0000000 take the extension. One skips it.

3. **Halfword repetition.** Fourth argument 0xBEEF supplies four separate writes at the 128-scaled destination before four zero writes there. A single final zero does not preserve the trace.

4. **Independent H observations.** Observations 2, 6, and 10 produce six zero-halfword destinations, in order: 640; 192; 2,097,152; 1,048,576; 2,097,152; 1,048,576. Z clear 1 follows the sixth write before the next dependency call.

5. **Five Z boundaries.** If execution completes the relevant phases, five explicit zero assignments to Z occur: after the H clears, after the initial four calls, before the first extended 64-bit-result sequence, before the zero-valued-local call phase, and immediately after the twelve zero-address writes. Retaining only the first or last assignment fails this trace requirement.

6. **Intervening Z mutation.** If a dependency between two Z assignments changes Z to a representable nonzero value, the next explicit assignment still writes zero at its prescribed boundary. No requirement says Z was zero throughout the interval.

7. **Selector and narrowing.** Selector 255 chooses address 272. Word 0x123456AB contributes byte 0xAB. A later selector value two chooses address 19.

8. **Independent S and A.** First subsequent S observation three supplies shifted word value 96. Second observation 0x00C000AB supplies direct bytes 0xAB and 0x03. Later A observations 8192 and 12288 select destinations 8209 and 12305; the last supplies word-read address 786432.

9. **Fixed-word rereads.** Three observations at 68 yielding 11, 22, and 33 supply the two call arguments and later store value respectively. The calculated-address-plus-68 read remains independent.

10. **Loop carry.** Under the represented 32-bit bit-operation interpretation, carried value 0x00ABCDEC yields byte 0x02 after logical right shift by 22. Subsequent corresponding loop writes are zero.

11. **Invalid address zero.** If the twelve zero-address halfword writes cannot complete, successful completion of that burst, Z clear 5, and eventual loop entry are not guaranteed. No represented recovery supplies them.

## Uncertainties

The following remain **documented_only**:

- Accuracy and completeness of represented control flow and function boundaries.
- Full indirect-call identities, interfaces, hidden inputs, and secondary-output provenance.
- Shared-location declarations, widths where unspecified, and aliasing.
- Endianness, alignment, pointer conversions, and overflow behavior.
- Whether storage is ordinary memory, access-sensitive storage, or invalid.
- External mutation, dependency termination, faults, and ownership.
- Conditions permitting transformations of repeated accesses.

Z’s purpose is unresolved. Its five explicit zero assignments are not. Neither an unknown declaration width nor possible dependency mutation permits omitting or relocating those established events.

No represented null, bounds, target, or error-result checks make arbitrary inputs safe.

## Evidence

This contract derives solely from static inspection of the supplied representation: access forms, ordering, masks, shifts, result-component extraction, retained values, direct shared assignments, and the unconditional final loop.

Five explicit zero assignments to the same additional shared location establish Z’s state changes. Their surrounding H-derived clears, initial call groups, extended 64-bit-result sequence, zero-valued-local calls, and twelve zero-address writes establish their separate positions.

The three H observations, three later S observations, separate A observations, and distinct reads at address 68 have separately represented consumers and timing. Equal values do not merge their events.

Application-level initialization or servicing remains inferred intent only. No implementation execution, runtime tests, or dependency inspection informed this document.
