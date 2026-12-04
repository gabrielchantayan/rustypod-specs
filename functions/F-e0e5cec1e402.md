<!-- Trusted provenance: F-e0e5cec1e402; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e0e5cec1e402

## Purpose

F-e0e5cec1e402 performs a long, ordered progression of indirect calls, memory observations, and stores. Its final region repeats calls and byte stores unconditionally. No normal return is represented.

An application-level purpose is not established. Initialization or low-level control is **inferred intent**, not a requirement. Storage-role names below do not establish hardware, exception, or reset semantics.

This contract distinguishes:

- **Established static evidence:** explicit computed-access types, local operand widths, observation boundaries, retained-value relationships, and represented ordering.
- **Inferred intent:** interpretations without contractual force.
- **documented_only:** unresolved types, execution semantics, dependency effects, and environmental requirements.

All later behavior is conditional on preceding accesses completing and dependencies returning to their represented continuations.

## Interface

### Explicit inputs and additional entry state

| Input | Represented interface | Use |
|---|---|---|
| First | Signed 32-bit integer | Shifted left by 21 bits to form the initial byte-store destination. |
| Second | Opaque 32-bit value | No explicit consumption is represented. |
| Third | Pointer to 16-bit storage, subsequently treated as a numerical 32-bit address | Supplies call operands, scaled destinations, and narrowed halfword values. |
| Fourth | Opaque 16-bit value | Supplies repeated early halfword stores. |

The third input is not established as a buffer or array. Numerical multiplication of its address does not imply element indexing.

Additional entry state supplies an 8-bit value used by early byte stores, a represented machine integer shifted left by four bits for a call, and control-link state used to determine the first indirect-call target. Later accesses also depend on secondary call-result state whose complete interface is unavailable.

### Outputs and preconditions

There is no represented return value, status, or explicit error result. Outputs consist of calls, memory effects, shared-storage assignments, and terminal repetition.

Each reached access requires a supporting memory environment. No null, bounds, alignment, destination, or arithmetic validation is represented. Fault handling and nonlocal transfers are **documented_only**.

### Shared-storage roles

The supplied representation lacks declarations for the following named global views. Their use in 32-bit expressions does **not** establish 32-bit storage accesses.

| Role label | Established use | Unresolved property |
|---|---|---|
| **Scale-source global** | Observed separately three times; first observation retained in a signed 32-bit local operand. | Underlying type, signedness, and read width. |
| **Reset global** | Assigned zero at five distinct points. | Underlying type and write width. |
| **Selector global** | Observed three times; first and third observations explicitly converted to unsigned 32-bit operands. | Underlying type, signedness, read width, and arithmetic type of its direct addition. |
| **Working global** | Assigned zero twice; sampled into signed and unsigned 32-bit local operands; freshly used in a later multiplication. | Underlying type and read/write widths. |
| **Shifted-result global** | Assigned a value derived from an unsigned 32-bit result shifted right by 18. | Assignment conversion and write width. |
| **Fixed-68 global view** | Three separate named-global observations feed two calls and a later explicitly 32-bit store. | Underlying type and read width; equivalence to an explicitly typed address-68 load. |

Labels identify access roles, not disjoint objects. Overlap among these views, computed destinations, and other storage is unresolved.

## Behavior

### Widths, arithmetic, and observation rules

Explicitly typed computed accesses establish 8-bit byte, 16-bit halfword, and 32-bit word operations where identified below. These widths must not be transferred to undeclared globals.

Unsigned local operands used for masks and logical shifts are 32 bits. Some call results are represented as 64-bit quantities and consumed as separate low and high 32-bit portions. Narrow stores retain the corresponding low bits under the represented bit-vector interpretation; signed conversion details remain environment-dependent.

Signed left shifts, signed multiplication, pointer/integer conversion, and address arithmetic do not establish portable wrapping behavior. Deductions requiring wrapping are conditional on a **32-bit bit-vector interpretation**. Expressions directly involving undeclared globals may require additional type information even before address conversion.

A captured operand is retained across intervening calls. A fresh observation is not interchangeable with an earlier capture or assignment. Dependencies, aliasing stores, asynchronous activity, and read-sensitive memory may change subsequent observations.

The ordering below describes distinct represented operations. Evaluation order within a single expression, and the underlying machine transactions implementing an undeclared-global access, are **documented_only**.

### Entry and early calls

The first explicit effect is an 8-bit store of the entry-state byte at the first input shifted left by 21 bits. It precedes the initial indirect call, which exposes two zero arguments.

A long call progression follows. Recurring groups obtain a result and pass that result shifted left by two bits to another call. Intervening sites expose no explicit arguments, but this does not establish complete zero-argument machine interfaces.

At two later points, a returned integer supplies both:

- A byte-store destination through a left shift of three bits.
- Two equal arguments to the following call through a left shift of 14 bits.

Both stores use the entry-state byte. No represented input-dependent branch bypasses this progression.

### Third-input halfword stores

Calls consume doubled numerical forms of the third input and the additional entry-state integer shifted left by four bits. Retained pointer copies continue to denote the third input.

The following 16-bit stores occur in order:

1. Store the fourth input at twice the numerical third-input address.
2. Store the narrowed third-input address shifted left by 15 bits at the original address.
3. At scales 128 and 64, store the fourth input and that shift-by-15 halfword, respectively.
4. Perform three further scale-128/scale-64 pairs, storing the fourth input followed by the narrowed third-input address shifted left by seven bits.
5. Perform four final pairs, storing zero at scale 128 and that shift-by-seven halfword at scale 64.

The scale-128 destination therefore receives four fourth-input stores and four zero stores, interleaved with scale-64 stores. Repetition remains part of the trace even when final contents coincide.

No halfword read through the third input is represented here.

### Three Scale-source observations

Immediately afterward, three separate observations of the Scale-source global occur:

- The first is captured for later large-scale destinations.
- The second determines a retained scale-32 destination.
- The third determines the scale-64 destination.

The routine first stores a zero halfword at the third observation’s scale-64 destination, then at the retained scale-32 destination. It next uses the **first capture** for two pairs of zero halfword stores, each pair targeting scales \(2^{20}\) and \(2^{19}\), in that order.

These are explicitly 16-bit destination accesses. The source-global read widths are unknown. Neither a single common observation nor equality of the three values is established.

### Five Reset assignments

Five distinct assignments of zero to the Reset global occur:

| Assignment | Position |
|---|---|
| First | After Scale-source-derived clearing, before a call exposing four zero arguments. |
| Second | After intervening calls including two explicit zero arguments, before another four-zero-argument call and result-forwarding chain. |
| Third | After that chain, before 64-bit-result calls and result-derived halfword regions. |
| Fourth | After extended result-derived clearing, before a call sequence driven by retained zero operands. |
| Fifth | After that sequence and twelve halfword stores at numerical address zero. |

These are five assignment events of **unknown storage width**, not five established word stores. They do not guarantee that storage remains zero.

The twelve address-zero accesses are explicitly 16-bit zero stores. Their destinations and values follow from retained zero operands, not assumed dependency results.

### Result-derived halfword regions

Middle regions derive a numerical base from a returned 32-bit operand shifted left by 16 bits. Explicit halfword destinations include:

- Twice the base.
- The base plus its low 24 bits logically shifted right by 14.
- The base itself.
- 256 times the base.
- A later returned offset plus 256 times the base.

The masked displacement is value-dependent, not an established structure-field offset. Calls forward shifted operands, retained results, and separately extracted halves of 64-bit results.

Stores include zeroes, retained halfwords, narrowed shifted addresses, and selected bit fields. Under a 32-bit bit-vector interpretation, a base formed by shifting left 16 has a zero low halfword. Further left shifts by eight or ten also narrow to zero halfwords. The accesses still occur.

One calculation retains 30 bits, shifts right by 20, then left by 15 before halfword narrowing. Only the bit reaching position 15 survives, producing zero or 32768 under that interpretation.

Later groups use primary and secondary dependency results as numerical pointer values. They repeatedly store zero halfwords at a pointer and twice that pointer. No allocation, ownership, or lifetime relationship is established.

### Byte-indirected and word-field regions

A substantial later region interleaves explicitly unsigned 8-bit reads, byte stores, explicit 32-bit field accesses, and calls.

Where an address is selected by an **explicitly unsigned byte read**, adding 17 gives a numerical destination between 17 and 272. This bound does not apply to direct observations of the Selector global.

Addressing bytes are obtained from scaled and result-derived locations, using factors including two, four, 64, 128, 1024, 2048, and larger factors. Repeated groups narrow a word or shifted result into a byte store through such a sample, call dependencies, and then reread an addressing location before another store. Repeated reads need not choose the same destination.

Explicit word accesses include computed bases plus 20 bytes. Some source values are captured across calls; others are freshly loaded. Recurring eight-byte advances do not establish a common array or enclosing object.

Other represented layouts include:

- Paired byte writes at offsets 17 and 1, in that order.
- A byte store at a scaled base plus 28.
- Word reads at a computed base and four bytes beyond it.
- A call operand pointing 12 bytes beyond a retained word base.

No allocation extent is established.

### Working-global assignments and captures

The Working global is first assigned zero after the secondary-result halfword groups. The producing expression operates on an explicitly retained unsigned zero. The assignment’s storage width is unknown.

Much later, after a result-derived word-field store, the Working global is sampled into a signed 32-bit capture. Several calls intervene before an explicit 32-bit store consumes that capture shifted left by five bits. Changes to the global during those calls do not replace the captured operand.

The Working global is then assigned zero a second time. Calls intervene, followed by an explicit zero word-field store. Only afterward is the global sampled into a new unsigned 32-bit capture.

That capture supplies:

- A narrowed byte value written using the second Selector observation.
- Call operands shifted left by two or logically right by six.
- A later byte value obtained by logical right shift by 22 and narrowing, written using the third Selector observation.

After further calls, an explicit 32-bit read at 64 times the retained third Selector operand supplies a word-field store. The Working global is then freshly observed in a multiplication by \(2^{25}\). The resulting destination base is retained across calls; a subsequent explicit 32-bit store writes the previously read word at that base plus 20.

The first capture, post-zero capture, and final address-forming observation remain distinct. Their 32-bit consumers do not establish the global’s access width. The final multiplication’s promotions and overflow behavior depend partly on the absent global declaration.

### Three Selector observations

The Selector global has three distinct observation boundaries:

1. **First:** explicitly converted to unsigned 32 bits. A zero byte is written at that converted operand plus 17. The retained operand also feeds calls and a later explicitly unsigned byte read at twice the operand plus one.
2. **Second:** used directly in a plus-17 destination expression. The byte written is the low byte of the retained post-zero Working capture.
3. **Third:** explicitly converted to unsigned 32 bits. A byte derived from that same Working capture shifted logically right by 22 is written at the converted operand plus 17. The converted Selector operand is retained for the later word read at 64 times its value.

The underlying Selector type may be signed or unsigned and is not established as eight bits. Conversion to unsigned 32 bits does not prove an unsigned-byte source.

The second destination’s addition is governed by the undeclared source type and its promotions. It must not automatically be treated as the same unsigned arithmetic used after the explicit conversions.

Neither the destinations nor the sampled values are necessarily equal. Reset assignments do not establish any Selector observation as zero, even if the views overlap.

### Fixed-68 observations and displaced explicit read

Three separate observations of the Fixed-68 global view occur:

- After an explicit pointed-to word read is shifted left by ten and a byte at that retained pointer plus 17 is set to **8**, the first observation becomes the second explicit argument of a call.
- Calls intervene. The same pointer’s offset-17 byte is set to **5**. A following call consumes a fresh global observation as its second explicit argument, alongside a newly returned result shifted left by two.
- Much later, a third global observation supplies the value of an explicitly 32-bit store at eight times a newly returned word plus 20.

The three named-global read widths are unknown. In particular, the third destination’s 32-bit width does not prove a 32-bit source access.

The newly returned unsigned word is independently masked to 30 bits and logically shifted right by 20. This retains a displacement from zero through 1023 across intervening calls.

A subsequent **explicit 32-bit read** at numerical address 68 plus that displacement supplies another explicit 32-bit store, at four times another returned result plus 20. This source access has established width, unlike the named-global observations.

A zero displacement establishes an explicit word read at address 68, not reuse of any earlier sample or proof of identical access semantics. Nonzero displacement may produce an unaligned address.

### Shifted state and terminal repetition

An unsigned 32-bit call result is logically shifted right by 18. The retained local value lies between zero and 16383 and is assigned to the Shifted-result global. The assignment’s width and conversion are unknown; the global’s subsequently stored representation is not independently established to retain that entire range.

Calls consume retained local forms. That local value shifted logically right by 19 is zero.

Later explicitly retained zero bases cause separate unsigned-byte reads at numerical address 1. Before the terminal cycle, a result shifted left by two supplies a byte value, and a fresh address-1 byte selects its destination at that byte plus 17.

Each unconditional iteration:

- Calls dependencies using the retained shifted result and retained addressing byte shifted left by 18.
- After further calls, freshly reads the unsigned byte at address 1.
- Writes a byte at that sample plus 17.
- Executes another call chain producing the shifted result for the next iteration.

The repeated write uses a retained unsigned word shifted logically right by 22 and narrowed. During the first iteration that word is the pre-cycle shifted result. At the iteration’s end it is explicitly replaced with zero, so subsequent iterations write zero while continuing to sample destinations freshly.

No exit condition or normal return is represented.

## Side effects

The write footprint is not bounded by the explicit inputs. Destinations include input-scaled addresses, dependency-derived addresses, undeclared shared views, byte-selected low addresses, and numerical address zero.

No operation is identifiable as allocation, release, ownership transfer, or cleanup. Dependencies may perform such operations; their ownership effects must not be assumed neutral.

No transaction, rollback, atomicity, locking, or interrupt exclusion is established. Separate represented accesses remain distinct events, without asserting a particular bus transaction count.

There is no explicit error-reporting path. Faults, exceptions, dependency failures, and nonlocal transfers are **documented_only**.

## Dependencies

F-e0e5cec1e402 is the only supplied resolved opaque function ID. No opaque identities are supplied for its indirect dependencies; none are invented here.

Established call-site properties include explicit zero arguments, shifted inputs, forwarded results, retained captures, 64-bit result decomposition, and secondary result state used as addresses or values.

Complete argument counts, calling conventions, target equivalence, termination, shared-state preservation, and memory ownership are **documented_only**. Similar call patterns do not establish identical targets or effects.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Entry ordering:** If the first access completes, its byte store precedes the initial indirect call.

2. **Input scaling:** For a third-input numerical address of 512, early halfword destinations include 1024, 32768, and 65536. Both shifted-address halfword values narrow to zero.

3. **Separate Scale-source samples:** If the three observations produce operands 2, 3, and 4 with supported arithmetic, the first two clearing destinations are 256 and 96. Later large-scale pairs use the first capture, 2. This does not specify global read widths.

4. **Reset events:** Reaching all five assignment points produces five zero assignments. Treating them as one event, or requiring five 32-bit writes, is unsupported.

5. **Working capture:** If the first signed 32-bit capture is 3 and a dependency later changes the global to 7, its later shift-by-five store uses 96, not 224.

6. **Post-zero mutation:** If dependencies change the Working global after its second zero assignment, the later capture consumes the newly observed value.

7. **Selector width:** If the first explicitly converted Selector operand is 300, its zero-byte destination is 317. The representation does not justify rejecting that operand solely because it exceeds 255.

8. **Direct Selector arithmetic:** If the second direct Selector observation denotes 40 and its type supports the addition and address conversion, its destination is 57. If the third converted operand is 60, the later byte destination is 77. Neither example establishes an eight-bit Selector type.

9. **Fixed observations:** Distinct first, second, and third global observations supply their respective consumers. The offset-17 stores of 8 and 5 remain distinct; the observation widths remain unresolved.

10. **Displaced source:** A retained displacement of 3 selects an explicit 32-bit source read beginning at address 71, subject to mapping and alignment support.

11. **Shifted assignment:** A retained local shifted result of 16383 is possible. Without the global declaration, acceptance cannot require its assignment to be a 32-bit write preserving all 14 significant bits.

12. **Terminal persistence:** If accesses remain valid and dependencies return, repetition continues. From the second iteration onward, the cycle’s right-shift-derived byte value is zero, but its destination still follows a fresh address-1 observation.

## Uncertainties

The following remain **documented_only**:

- Application purpose and accuracy of the represented boundary and entry interface.
- Types, signedness, and access widths of undeclared global views.
- Promotions and conversions in direct global expressions, especially Selector addition and Working-global multiplication.
- Signed overflow, address wrapping, alignment, byte order, and fault behavior.
- Storage overlap, device-memory semantics, and asynchronous mutation.
- Dependency interfaces, shared-state effects, ownership, and termination.
- Runtime reachability of the terminal cycle and behavior outside the supplied representation.

These unknowns do not justify merging observations, deleting repeated stores, assuming dependencies preserve globals, or converting an assignment into an asserted word-sized access.

## Evidence

This contract derives from the supplied static representation of F-e0e5cec1e402. Prior prose, reviewer feedback, comments, and diagnostic annotations are not independent behavioral evidence.

Explicit computed-access types support the stated byte, halfword, and word widths. Local types support the identified 32-bit operands and 64-bit result decomposition. Separate expressions support observation boundaries, capture relationships, assignment counts, and unconditional repetition.

Absent global declarations do not support global access-width or Selector signedness claims. Bit-vector-dependent deductions are conditional as stated.

No runtime tests, dependency inspection, memory-map verification, or implementation inspection beyond the supplied material have been performed.
