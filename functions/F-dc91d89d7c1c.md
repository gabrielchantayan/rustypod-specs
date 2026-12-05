<!-- Trusted provenance: F-dc91d89d7c1c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dc91d89d7c1c

## Purpose

F-dc91d89d7c1c performs an ordered sequence of indirect calls, global-storage evaluations, and memory accesses, followed by unconditional repetition with no visible normal exit.

The established behavior is an observable trace, not a returned result or a proven initialization protocol. Repeated writes remain separate events even when their destinations and values coincide. Global values captured before calls remain distinct from later evaluations of the same storage.

This contract distinguishes:

- **Established static evidence:** operations and data dependencies visible in the supplied representation.
- **[INFERENCE]:** conclusions requiring stated additional assumptions.
- **documented_only:** behavior not established by the supplied material.

No runtime tests have been performed. Successful execution through the entire sequence is not established.

## Interface

### Explicit inputs

| Position | Represented width or form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use |
| Second | Opaque 32-bit value | No explicit body use |
| Third | Pointer to a signed 16-bit quantity | Halfword-store destination and numeric address operand |
| Fourth | Opaque 16-bit value | Opening halfword-store source |

In this contract, **P** denotes the third input’s numeric address and **V** the fourth input’s 16-bit bit pattern. Numeric multiples of P are not established to remain within any allocation.

The absence of explicit uses of the first two inputs does not establish their irrelevance under an unknown calling convention.

### Additional effective inputs

The opening calls and stores consume incoming machine state not expressed by the four ordinary inputs:

- A control-address value selecting the first indirect destination.
- A 32-bit value passed after a left shift by four.
- A signed 16-bit value used in stores after a left shift by five.

Later calls expose auxiliary integer and pointer-like outputs beyond ordinary displayed return values. Their provenance and ABI rules are **documented_only**.

### Storage terminology

The following names describe roles, not application semantics or proven separate objects:

| Name | Role |
|---|---|
| Scaling global | Scalar evaluated three times before six halfword clears |
| Repeated-clear global | Storage explicitly assigned zero at five boundaries |
| Retained-state global | Storage initialized from zero, captured later, explicitly cleared, then evaluated twice |
| Pointer-like global | Storage evaluated once before the pre-clear state capture and twice after the later state clear |
| Shift-result global | Storage assigned an unsigned result shifted right by eighteen |
| Fixed word | 32-bit storage at numeric address 68 |

The representation reports overlapping global symbols. These names therefore do not establish disjoint storage. Scalar uses involve represented 32-bit values; exact declared widths of incompletely typed global objects remain **documented_only**.

### Outputs, validity, and errors

No explicit return value, status result, or error indicator is established.

Every reached indirect destination must support the actual calling convention. Every reached address must permit the indicated 8-, 16-, or 32-bit access and satisfy target-specific alignment requirements. No visible validation enforces those conditions. A valid halfword object at P alone is insufficient.

If terminal repetition is reached and operations continue completing, normal return does not occur. Faults, exceptional transfers, and nonreturning dependencies are unspecified. No recovery or rollback protocol is visible.

## Behavior

### Arithmetic and observation model

Address and integer expressions are represented principally at 32 bits. Some call results are represented at 64 bits and consumed as separate low and high 32-bit halves.

Byte and halfword stores retain the low eight and sixteen bits. Explicit unsigned-byte reads yield values from 0 through 255. Explicit unsigned right shifts insert zeros.

Signed left shifts, multiplication that may overflow, and integer-to-address conversions occur. Exact target arithmetic and the reliability of signed annotations are **documented_only**. Where this contract makes a conclusion under **32-bit bit-vector arithmetic**, each operation retains its low 32 bits. That is a conditional interpretation, not a portable-language guarantee.

Ordering below describes the represented operation sequence. Byte order, atomicity, barriers, physical transaction splitting, and hardware interpretation are not established.

### Opening calls and stores

Four indirect calls precede the first explicit store:

1. A call selected using incoming control state receives twice P and the incoming 32-bit value shifted left by four.
2. A call has no displayed explicit arguments.
3. A call receives twice P in both displayed argument positions.
4. Another call has no displayed explicit arguments.

The later destinations use embedded address constructions. An empty displayed argument list does not establish absence of ABI-level inputs.

Let **S** be the low sixteen bits of the incoming signed halfword shifted left by five. Let **T** be the low sixteen bits of P shifted left by seven.

| Store order | Numeric destination | Halfword value |
|---|---|---|
| 1 | 2P | V |
| 2 | P | S |
| 3 | 128P | V |
| 4 | 64P | S |
| 5–10 | 128P, then 64P, repeated three times | V, then T |
| 11–18 | 128P, then 64P, repeated four times | Zero, then T |

Aliasing does not merge these events.

### Scaling reads and the five repeated-clear assignments

The scaling global is evaluated three times before any of the next six stores. Call the observed values **A**, **B**, and **C**, in evaluation order. A is retained for the final four destinations; B selects the second destination; C selects the first.

The ordered 16-bit zero-store destinations are:

| Order | Destination |
|---|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

No displayed call separates these reads and stores. Equality of A, B, and C nevertheless requires storage stability. The final four stores use captured A even if an earlier store aliases its original storage.

The repeated-clear global has **five explicit zero assignments**, at these distinct boundaries:

| Assignment | Required placement |
|---|---|
| First | After all six scaling-derived halfword clears, before the following four-call chain |
| Second | After that four-call chain, before the next eight-call chain |
| Third | After that eight-call chain, before the long derived-address halfword region |
| Fourth | After the long derived-address halfword region, including its final four scaled clears, and before the zero-derived call phase |
| Fifth | Immediately after the twelve consecutive zero-address halfword stores, before the subsequent call-produced-pointer phase |

The first four-call chain displays four zero arguments on its opening call and two captured zero arguments on its third call. The following eight-call chain includes a result shifted left by eight alongside its unshifted value, and later repeated uses of another captured result.

These assignments are mutation boundaries, not a guarantee that the global stays zero between them. Dependencies may mutate it; other stores may overlap it. Moving an assignment across a call or combining assignments would change the established trace.

### Derived-address halfword region

After the third repeated-clear assignment, calls produce 64-bit results whose halves feed later calls and address constructions. Several halfword destinations derive from high result halves shifted left by sixteen.

For the first such captured address, the next four halfword writes are:

- Zero at twice the address.
- Zero at the address plus its low 24 bits logically shifted right by fourteen.
- The low halfword of four times the address at twice the address.
- The low halfword of the address shifted left by eight at the address itself.

Subsequent groups retain earlier halfword values across calls and write them at companion destinations associated with newer addresses. New destination derivation does not imply a newly computed source.

Further writes include destinations at 256 times a captured address and at that location plus a call-produced displacement. Sources include zero, truncated shifted addresses, and a truncated expression obtained by masking an earlier quantity to thirty bits, shifting right by twenty, then left by fifteen.

The region ends with additional paired writes at a reduced address and at the final captured address, followed by four halfword zero stores. Those final four destinations alternate between 8,388,608 and 4,194,304 times the final captured address’s unsigned upper sixteen bits. The fourth repeated-clear assignment follows them.

**[INFERENCE]** Under 32-bit bit-vector arithmetic, shifting a value left by sixteen clears its low halfword. Several later truncated sources consequently equal zero. Their write events still remain distinct.

### Zero-derived and call-produced-pointer phases

After the fourth repeated-clear assignment, captured zero operands supply a series of calls. Their arithmetic remains zero in the displayed dataflow.

The subsequent explicit store block contains **twelve consecutive 16-bit zero stores to numeric address zero**, without an intervening displayed call or global assignment. The fifth repeated-clear assignment immediately follows.

No null-address rejection is visible. Address-zero mapping and fault behavior are **documented_only**.

Subsequent calls produce one ordinary pointer-like result and four auxiliary pointer-like outputs:

- The ordinary result selects zero halfword stores at twice its numeric value and at the value itself.
- Each of the first three auxiliary outputs selects that same ordered pair twice, without an intervening displayed call between the repeated pairs.
- The fourth auxiliary output selects one pair.

The retained-state global then receives a zero-derived value.

### Byte-directed region and the earlier pointer-like-global capture

A recurring byte-directed operation reads an unsigned selector byte and stores one byte at **selector + 17**. There is no additional destination base; the resulting addresses range from 17 through 272.

Sources include zero, shifted call results, low bytes of word reads, and low bytes of unsigned words shifted right by twenty-two. Calls frequently separate an initial write and a later replacement or clear. Selector rereads can therefore select different destinations. Other selectors come from newly constructed locations rather than rereading the original location.

Within this region, **before the retained-state global’s pre-clear capture**, the pointer-like global is evaluated and its numeric value captured. Call this earlier capture **Q**. Its lifetime and uses are distinct from both post-clear evaluations described later:

1. A zero byte is stored directly at **Q + 17**. This destination is not obtained from an unsigned-byte selector.
2. Five indirect calls follow. An intervening word-to-byte operation then reads a word at a constructed location and writes its low byte through a separately read selector.
3. A later call receives Q in its first, second, and fourth displayed positions. Its third argument is a separately constructed address-like value.
4. After another call, the next call receives **Q shifted left by two**. Four further calls follow.
5. An unsigned byte is then read at **2Q + 1**. Its value selects a zero-byte store at that value plus seventeen.

Thus twelve displayed calls lie between Q’s capture and the unsigned-byte read at 2Q + 1. The later address uses captured Q, not a fresh evaluation of the pointer-like global. A dependency changing that global does not, by itself, change this address.

### Word operations and pre-clear retained-state capture

The byte-directed region also contains 32-bit stores at scaled captured values plus twenty, including scales of four, eight, sixteen, and larger powers of two. Reads include offsets four and twenty, and word pairs at offsets zero and four. An address twelve bytes beyond a word-oriented base is passed to a dependency. These fragments do not establish a complete object layout.

Direct byte writes also include offset seventeen followed by offset one of captured bases, and a low byte at a constructed address plus twenty-eight.

After a word store whose destination derives from a high result half, the retained-state global is read into a captured 32-bit value. This occurs before its later explicit clearing.

That captured state survives subsequent calls in the represented dataflow. A later 32-bit store writes the capture shifted left by five at **four times a newly obtained call result plus twenty**. The store does not reread the global. Additional operations occur before the explicit clear.

### Byte values eight and five, and two fixed-word reads

A captured word-oriented base survives numerous calls. In the relevant phase:

- A word at that base is read and its value shifted left by ten is retained.
- Byte value **8** is stored at the captured base plus seventeen.
- The fixed word at numeric address **68** is freshly read. The next call receives the retained shifted word in its first and third positions and this fixed-word value in its second.
- After that call and four further calls, byte value **5** is stored at the same captured base plus seventeen.
- Address 68 is freshly read again for the second argument of the next call. Its first argument derives from the latest result shifted left by two.

The two fixed-word observations are not constants or a shared capture. Intervening calls, aliasing writes, or external mutation may change their values.

### Later clear, post-clear state capture, and fresh destination state

The retained-state global is explicitly assigned zero later. Five indirect calls and a 32-bit zero store at four times a call result plus twenty occur **before** the next state read.

Call this post-clear capture **D**. It is not assumed zero:

- After another call chain, D’s low byte is stored at the pointer-like global’s then-current value plus seventeen.
- D shifted left by two supplies a call argument.
- D logically shifted right by six supplies another call argument.
- After further calls, the pointer-like global is freshly evaluated again. The low byte of D logically shifted right by twenty-two is stored at this newly captured pointer value plus seventeen.

These are the pointer-like global’s second and third represented evaluation boundaries, following the earlier Q capture. Both byte sources and both state-derived arguments use D, not fresh state reads.

After further calls, a word is read at **64 times the third pointer-like-global capture**. Call it **W**. W is stored at **4W + 20**.

The retained-state global is then evaluated freshly. This later state value determines a captured destination scaled by **33,554,432**. Five calls follow before W is stored at that destination plus twenty. D, this fresh destination-producing state, and the earlier zero assignment are separate observations.

### Third fixed-word read and computed offset-68 read

A later unsigned 32-bit dependency result **R** selects a destination at **8R + 20**. A third fresh word read at numeric address **68** supplies the stored value.

R’s low thirty bits, logically shifted right by twenty, produce a quantity from zero through 1,023. After an intervening call chain, a word is read at **that quantity plus 68** and stored at four times a newer call result plus twenty.

The computed read is separate from the fixed-word read. Even when its offset is zero, it is a later observation without guaranteed value equality. Nonzero offsets may produce unaligned word addresses.

### Final updates and terminal repetition

The shift-result global receives an unsigned 32-bit result logically shifted right by eighteen, giving a value from zero through 16,383 at assignment. Later calls need not preserve it.

Further byte clears and word writes occur. These include storing a captured selector as a word at four times an auxiliary output plus twenty, storing a captured zero at a call-derived word destination, and repeated call-separated transfers of scaled results to word destinations.

Immediately before terminal repetition, a result shifted left by two is captured. An unsigned selector byte is read at numeric address one, and the shifted result’s low byte is stored at selector plus seventeen. A copy of that shifted result is retained for the first iteration.

Each iteration has two groups of five indirect calls, separated by a fresh selector-byte read at address one and a byte store at the new selector plus seventeen. The first call receives the current shifted result and the previous selector shifted left by eighteen. The second call group begins with the first group’s latest result shifted left by two.

The first iteration’s byte source is the low byte of the retained pre-loop value logically shifted right by twenty-two. At each iteration’s end, the current shifted result is replaced from the latest result, while the retained byte source becomes zero. Subsequent iterations therefore write zero, assuming continued execution.

No exit condition, timeout, cancellation check, or normal return is visible.

## Side effects

Established effects include ordered byte, halfword, and word writes; global assignments; address-selecting reads; and indirect calls with unknown additional effects.

Captured values may outlive changes to their original storage. Conversely, separate reads must not be replaced by one shared capture without an additional stability assumption.

No explicit allocation, release, ownership transfer, or exclusive-access protocol is identifiable. Dependencies may retain pointers, allocate, release, or mutate storage; none of those behaviors is established or excluded.

There is no established thread-safety, reentrancy, idempotence, transactional boundary, or rollback guarantee. A later failure does not visibly undo earlier effects.

## Dependencies

F-dc91d89d7c1c is the only resolved opaque function ID supplied. No resolved opaque IDs are available for its indirect dependencies; assigning identities or library semantics to them would be unsupported.

Displayed call interfaces range from zero through four explicit arguments. Results include 32-bit quantities, 64-bit quantities consumed as separate halves, and auxiliary machine outputs.

For every unresolved dependency, its ABI, memory effects, global preservation, ownership rules, errors, exceptional behavior, and possibility of not returning remain **documented_only**. Similar destination constructions do not establish identical targets.

## Acceptance examples

These are conditional trace obligations, not executed tests. Numeric examples assume 32-bit bit-vector arithmetic and successful reached accesses and calls.

1. **Opening aliasing.** If P is zero and address zero permits the accesses, all eighteen opening stores still occur. The final opening value is zero; final memory alone cannot prove the trace.

2. **Independent scaling observations.** If A, B, and C are 1, 2, and 3, the six halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. All three reads precede those stores.

3. **Repeated-clear boundaries.** If the first four-call chain changes the repeated-clear global to seven, the second explicit zero assignment occurs after that chain, not before its last call. The eight-call chain begins after this assignment. The fourth assignment precedes the zero-derived call phase; the fifth follows all twelve zero-address halfword stores.

4. **Earlier pointer capture lifetime.** If Q is 40, the direct clear targets address 57, Q-derived arguments include 40 and 160, and the later unsigned-byte read targets address 81. A dependency changing the global to 90 does not change that captured-address read to 181. If the byte at 81 is nine, the resulting selector-directed clear targets address 26.

5. **Pre-clear retained state.** If the pre-clear capture is three and a dependency changes the global to nine, the later shifted word store writes 96, not 288.

6. **Post-clear capture versus destination state.** If D is 0x00400003, its byte sources are three and one; its state-derived arguments include 0x0100000C and 0x00010000. If the later fresh state read is two, the W-store destination is 0x04000014, independently of D.

7. **Separate fixed-word reads.** If the first two reads at 68 yield eleven and twenty-two, those respective values reach the calls following byte writes eight and five. A later third value of thirty-three supplies the store at 8R + 20.

8. **Computed word address.** If R is 0x00100000, the computed word read targets address 69. Alignment acceptance is target-dependent. With a computed offset of zero, the read at 68 remains fresh.

9. **Selector and loop transition.** Selector 255 selects address 272. A retained pre-loop value of 0xFFC00000 produces first-iteration byte 0xFF, then zero in subsequent iterations, while selector reads continue.

10. **Partial completion.** A nonreturning dependency prevents subsequent operations from being established to occur. Preceding effects have no visible rollback.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented function boundary, signature, and control flow.
- Incoming machine-state provenance and auxiliary-output conventions.
- Concrete dependency identities and contracts.
- Target overflow, alignment, mapping, and fault behavior.
- Exact widths and overlap relationships of incompletely typed globals.
- Aliasing, concurrency, external mutation, and special read behavior.
- Physical transaction ordering beyond the represented sequence.
- Behavior of regions reported as omitted or unreachable.
- Whether real execution can reach terminal repetition.

Device reset, table initialization, and completion-wait interpretations are unsupported intent claims.

## Evidence

The contract rests on static inspection of the supplied textual representation, not execution or independently inspected implementation artifacts.

Relevant evidence includes explicit access widths; eighteen opening stores; three scaling-global evaluations; five repeated-clear assignments at distinct boundaries; twelve consecutive zero-address halfword stores; the earlier pointer-like-global capture and its later uses; retained-state captures across calls; three separate fixed-word reads; result-half splitting; and unconditional terminal repetition.

Reported omitted regions and overlapping global symbols limit executable interpretation. They do not justify merging reads, moving assignments across calls, reconstructing omitted behavior, or assuming dependencies preserve globals or memory ownership.

No tools or runtime tests were used.
