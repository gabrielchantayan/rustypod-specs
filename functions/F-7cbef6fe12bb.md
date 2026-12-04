<!-- Trusted provenance: F-7cbef6fe12bb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7cbef6fe12bb

## Purpose

F-7cbef6fe12bb executes a finite, ordered sequence of indirect calls and memory updates, followed by unconditional repetition with no visible normal return.

The established behavior concerns numeric address formation, shared-state reads, result-dependent writes, and call ordering. An application-level purpose is not established. Initialization, device control, and command submission are possible interpretations, not contractual meanings.

This specification distinguishes:

- **Established static evidence:** operations and dependencies explicitly represented in the supplied material.
- **Inferred intent:** interpretations that do not impose requirements.
- **documented_only:** unresolved properties that must not be supplied by guesswork.

Every described operation is conditional on execution reaching it, preceding calls returning, and preceding accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four positional inputs and no declared result.

| Position | Represented form | Established use |
|---|---|---|
| First | Signed 32-bit integer | Determines the initial byte-store address and two equal arguments to the first indirect call. |
| Second | Opaque 32-bit value | No explicit use is displayed. |
| Third | Pointer to 16-bit storage, with a represented 32-bit address | Retained for shifted call arguments and scaled-address halfword writes. |
| Fourth | Opaque 16-bit value | Supplies repeated halfword payloads in the first substantial halfword-write region. |

No length, capacity, bounds, or ordinary array layout is established for the third input. Its numeric address is repeatedly multiplied or shifted; the accesses are not merely indexed accesses within its original object.

The unused second input is not proven irrelevant to dependencies: the complete machine-level calling convention is unknown.

### Implicit inputs and shared storage

Other inputs include an unspecified incoming byte, incoming control-link state, dependency results, secondary machine-result state, and dynamically addressed memory.

The following documentary labels distinguish shared-storage roles without asserting independent physical objects:

| Label | Established interaction |
|---|---|
| **Branch snapshot storage** | A represented 32-bit read before the masked conditional segment. |
| **Halfword-base storage** | Three separate represented 32-bit reads before six zero-valued halfword stores. |
| **Reset storage** | Five explicit zero assignments, separated by other operations and calls. |
| **Scratch storage** | Two zero-valued assignments, a captured read used in a word payload, a later captured read used in byte payloads and call arguments, and a subsequent fresh read used in address formation. |
| **Destination-selector storage** | Three separate reads selecting byte-store addresses; the third value also drives a later word-load address. |
| **Fixed word storage** | A 32-bit location at numeric address 68, read separately for two call arguments and later for a word-store payload. |
| **Shifted-result storage** | Assigned an unsigned result shifted right by 18 bits. |

Physical widths of symbolic shared assignments, overlap between labels, and access properties such as volatility are **documented_only** unless a width is explicitly established by the represented access. A 32-bit retained value does not by itself establish the physical width of the shared location from which it was obtained.

### Outputs, preconditions, and completion

There is no explicit returned status, object, or length. The visible control flow does not return normally.

The environment must permit every reached memory access and indirect invocation. The routine does not check those conditions. Address zero receives halfword writes, and address one is read as a byte, so a conventional inaccessible low-address region cannot be assumed compatible.

Alignment, byte order, executable mappings, fault handling, and the complete callable ABI remain **documented_only**. There is no visible validation, error translation, rollback, or recovery interface.

## Behavior

### Arithmetic and ordering

Direct accesses use 8-, 16-, and 32-bit widths. Byte and halfword payloads retain their low 8 and 16 bits respectively. Several dependency results are represented as 64-bit quantities, with their low and high 32-bit portions consumed separately.

Explicit unsigned masks and right shifts have bit-vector meanings. Signed multiplication, signed left shifts, pointer-to-integer conversions, and address overflow do not establish portable overflow semantics. Numerical examples involving such operations are conditional on the arithmetic being defined or on a stated machine-width interpretation.

Repeated writes, captured reads, fresh reads, and calls between accesses are observable parts of the behavior. Matching final memory contents is insufficient. Shared reads must not be consolidated merely because no direct assignment to that shared label appears between them.

### Entry and call prefix

The first visible memory effect is a byte write at twice the first input’s numeric value. Its payload is the unspecified incoming byte.

The first indirect target is derived from incoming control-link state by adding 4,094. Both displayed arguments are the first input shifted left by 12 bits.

A long call prefix follows. Common interactions pass a prior result shifted left by two bits, sometimes alongside its unshifted value. Calls displaying no arguments remain invocations; their hidden inputs and effects are unknown.

Several milestones write the incoming byte at an address formed by shifting a result left by three bits. Associated subsequent calls receive two equal arguments formed by shifting that result left by 14 bits. These calculations establish full numeric addresses and arguments, not record sizes or field positions.

### Masked conditional segment

An unsigned 32-bit result controls an additional call segment. Before the decision, the routine captures branch snapshot storage and then writes the incoming byte at the result shifted left by three bits.

The extra segment is selected exactly when the result’s low 30 bits are zero. Its top two bits do not affect that decision.

The segment begins with a call having a displayed zero argument. After intervening calls, another call receives the captured branch snapshot shifted left by two bits. That argument uses the earlier capture, not a fresh read after those calls.

Following convergence, result-dependent calls and byte writes continue. One byte destination uses a left shift by 23 bits; the following call has two displayed zero arguments. Further calls eventually consume shifted forms of the third input.

### First halfword-write region

Let **P** mean the numeric address retained from the third input. This is a documentary address relationship, not an asserted object layout.

The initial halfword writes are:

- The fourth input at twice P, followed by the low 16 bits of P shifted left by 15 at P.
- The fourth input at 128 times P, followed by that same narrowed 15-bit-shift payload at 64 times P.
- Three additional alternating pairs: fourth input at 128 times P, then the low 16 bits of P shifted left by seven at 64 times P.
- Four additional alternating pairs: zero at 128 times P, then that seven-bit-shift-derived payload at 64 times P.

The destination at 128 times P therefore receives the fourth input four times and then zero four times. Its writes alternate with writes at 64 times P.

The following shared-base sequence involves **three separate reads**, not one snapshot:

| Relative order | Established effect |
|---|---|
| First | Read halfword-base storage and retain the value for four later destinations. |
| Second | Read it again and retain an address equal to that second value multiplied by 32. |
| Third | Read it again to form the first zero-valued halfword destination, scaled by 64, and perform that write. |
| Fourth | Write a zero halfword through the address retained from the second read. |
| Remaining four writes | Using only the first captured value, write zero halfwords at factors 1,048,576 and 524,288, alternating those factors twice. |

The order of the first two destinations is thus the third read scaled by 64, then the second read scaled by 32. Equivalence to a single shared snapshot is unresolved. Aliasing, externally changing storage, or access-specific effects must not be ruled out.

### Reset assignments and later halfword writes

Reset storage receives five explicit zero assignments across the finite halfword-related portion. Call groups and other memory operations separate these assignments. The label does not establish a hardware reset operation.

Later dependencies supply address-driving results, including high halves of wide results. The halfword accesses include:

- Destinations at an address and twice that address.
- A destination formed by adding to an address its low 24 bits shifted unsigned right by 14.
- Destinations at 256 times an address and at a dependency-derived displacement added to that scaled address.
- Payloads narrowed from left shifts by eight or ten bits, retained halfword payloads, and explicit zeros.

Several address-driving values are represented as 32-bit values shifted left by 16. Under a 32-bit bit-vector interpretation, their low 16 bits are zero; narrowing those values or further left shifts to a halfword consequently yields zero. Other masked-and-shifted payload expressions are not thereby all proven zero.

Some later halfword destinations come from secondary machine-result state rather than an ordinary primary result. Substitution of a primary result is unsupported.

A finite region derives address-driving state from explicit zero values and performs twelve zero-valued halfword writes at address zero. These are distinct accesses, not one consolidated write.

### Byte-directed and word-directed region

Before the byte-directed updates, scratch storage receives its first assignment. The assigned expression is derived from retained unsigned zero and therefore has value zero. A separately derived initial byte-selector base is also zero.

After calls, the region begins with a zero word write at a dependency result multiplied by four plus 20. A subsequent byte read at address one selects a destination equal to the loaded byte plus 17; the payload is a narrowed shifted result.

The larger region repeatedly interleaves calls with:

- Byte-selector reads at computed addresses, often with offset one.
- Byte writes at the zero-extended selector byte plus 17.
- Word loads whose low byte becomes a byte payload.
- Zero byte writes through freshly selected destinations.
- Word writes at scaled addresses plus 20.
- Calls consuming retained values, shifted results, secondary results, and split wide results.

A loaded unsigned byte plus 17 selects numeric addresses 17 through 272 inclusive. No separately supplied object base is implied.

Some byte payloads use an unsigned right shift by 22 followed by narrowing to eight bits. This selects bits 22 through 29 of the retained 32-bit value, not its conventional high byte.

Other paired writes assign the same byte to a retained base plus 17 and then that base plus one. Their order matters.

### Scratch-storage lifecycle

The complete displayed direct lifecycle of scratch storage is:

1. **Initial assignment:** Before the byte-directed region, assign the zero-valued expression described above. Calls intervene before later scratch reads.
2. **First captured read:** Later, after a word write derived from masked result bits, capture scratch storage into represented 32-bit retained state. Dependencies then execute, including wide-result interactions. A subsequent word destination is a new dependency result multiplied by four plus 20; its payload is the earlier scratch capture shifted left by five. Changes to scratch storage during those calls do not replace this capture.
3. **Second assignment:** After later descriptor-like operations and their calls, explicitly assign scratch storage zero again.
4. **Second captured read:** Execute a call group, write a zero word at a result multiplied by four plus 20, and then read scratch storage into unsigned 32-bit retained state. This read is after the calls, not an assumption that the zero assignment survived them.
5. **Uses of the second capture:** After further calls, write its low byte through the second destination-selector-storage read plus 17. Dependencies also receive this capture shifted left by two and, later, unsigned right by six. After additional calls, write the low byte of the capture shifted unsigned right by 22 through the third destination-selector-storage read plus 17.
6. **Fresh address-driving read:** After another call group, load a word using the retained third destination selector multiplied by 64. Write that loaded word at its own value multiplied by four plus 20. Only then freshly read scratch storage and scale that new value by 33,554,432. Following intervening calls, write the previously loaded word at this retained scaled address plus 20.

The first capture, second capture, and final fresh read need not agree. The last address calculation does not reuse either earlier snapshot.

### Destination-selector and fixed-word reads

Destination-selector storage is read at three separate stages:

| Read | Use |
|---|---|
| First | Zero-byte destination at the read value plus 17; the value is also retained for subsequent calculations and calls. |
| Second | Destination at the newly read value plus 17, receiving the low byte of the second scratch capture. |
| Third | Destination at the newly read value plus 17, receiving the narrowed unsigned-right-by-22 scratch payload. This selector is then retained for the later word load at 64 times its value. |

Unresolved calls separate these reads. Neither equality nor preservation across them is established. Unlike a destination selected by an explicitly loaded byte, these addresses must not automatically be restricted to 17 through 272: the selector storage’s original width is unresolved.

At another stage, a retained base plus 17 receives byte value 8. Fixed word storage at address 68 is then read for a call argument. After intervening calls, the same retained byte destination receives 5, and fixed word storage is read again for another call argument.

Much later, a third read of fixed word storage supplies a word payload at a dependency result multiplied by eight plus 20.

A subsequent word load is different: its address is a dynamically derived unsigned quantity plus 68. That quantity is obtained by retaining the low 30 bits of a result and shifting right by 20, giving a range of zero through 1,023. The resulting word-start address is therefore 68 through 1,091. This load is not necessarily a fourth read of fixed word storage; it coincides with address 68 only when the derived quantity is zero.

### Descriptor-like reads and terminal repetition

Later regions read consecutive 32-bit words at offsets zero and four from computed bases. A first word drives further addressing; a second supplies a narrowed byte payload. Dependencies receive addresses 12 bytes beyond those bases. One displayed call also receives 100,663,296.

These accesses do not establish a descriptor size, ownership transfer, or transfer length.

Near the end, shifted-result storage receives an unsigned 32-bit result shifted right by 18, yielding zero through 16,383. Other direct word writes and call groups follow.

The terminal selector is explicitly zero. Before repetition, a byte read at selector times 32 plus one—address one—selects a destination at the loaded byte plus 17. That destination receives the low byte of a retained result shifted left by two.

Each repetition then performs a call group, freshly reads the selector byte at address one, writes at the newly selected byte plus 17, and performs further calls producing the next shifted call argument.

The first repetition’s payload is the retained initial shifted value unsigned-right-shifted by 22 and narrowed to a byte. At the end of that repetition, the retained payload-driving value is set to zero. Later repetitions therefore write zero at this payload point, while destination selection remains a fresh byte read.

There is no visible exit condition, iteration bound, delay, or normal return.

## Side effects

Direct side effects include byte, halfword, and word writes, shared assignments, and numerous unresolved invocations. Direct reads include bytes, words, and shared values whose captures have different lifetimes.

No atomicity, isolation, locking, rollback, or durability guarantee is visible. Any completed prefix may remain observable if execution stops or faults.

Repeated equal writes cannot be discarded: memory mapping and access effects are unknown. Documentary shared labels may overlap, and dynamically computed accesses may alias shared storage.

No explicit allocation or release operation is identified. This does not establish that dependencies allocate nothing, release nothing, retain no addresses, or preserve ownership. No ownership-transfer contract is available.

## Dependencies

Only the identity of F-7cbef6fe12bb is supplied. The following opaque IDs are documentary groupings, not verified distinct callable identities.

| ID | Established interaction | Unresolved contract |
|---|---|---|
| **F-UNRESOLVED-01** | Initial indirect invocation derived from incoming control-link state; follows the entry byte write and receives two equal shifted arguments. | Target validity, ABI, results, memory effects, ownership, and return behavior. |
| **F-UNRESOLVED-02** | Remaining indirect-call population, throughout the prefix and repetition; displayed arguments range from none to four. Primary, secondary, and split-wide results are consumed. | Distinct target count, complete inputs, result meanings, shared-state changes, address retention, allocation/release, and termination. |

No dependency is assumed pure or globally preserving. A call displaying no arguments does not establish absence of implicit inputs.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

1. **Masked branch:** Results zero, 1,073,741,824, 2,147,483,648, and 3,221,225,472 select the additional segment. Results one and 1,073,741,825 bypass it. The preceding byte write occurs in either case.

2. **Halfword narrowing:** Where the shift interpretation is defined, an odd P produces 32,768 when P shifted left by 15 is narrowed to 16 bits; an even P produces zero. Destination validity is separate.

3. **Three shared-base reads:** If halfword-base storage yields 1, 2, and 3 on its three respective reads, the six zero halfwords target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

4. **Captured scratch payload:** If the first scratch capture is 3 and an intervening dependency changes scratch storage to 9, the later shift-by-five word payload is 96, not 288.

5. **Scratch re-read after zeroing:** If a dependency changes scratch storage to 64 after its second zero assignment but before its second capture, that capture supplies byte payload 64 and the unsigned-right-by-six call argument 1. A later fresh read may still differ.

6. **Fresh scaled scratch address:** If the final scratch read yields 2, the retained scaled destination is 67,108,864 plus 20. Earlier captured scratch values do not determine that destination.

7. **Independent selector reads:** If the three destination-selector reads yield 10, 20, and 30, their respective byte destinations are 27, 37, and 47. The third selector also supplies the later word-load address 1,920.

8. **Independent fixed-word reads:** If address 68 yields distinct values at the two call sites and later payload site, each site consumes its own read. A subsequent dynamic quantity of 1 selects a word load at address 69, not 68.

9. **Byte-selected destination:** An explicitly loaded selector byte of 255 selects numeric address 272.

10. **Terminal transition:** The first repeated payload may be nonzero; subsequent repeated payloads are zero. A changing byte at address one can still select a different destination on every repetition.

## Uncertainties

The following remain **documented_only**:

- Application purpose, complete ABI, and reliability of the represented boundary.
- Exact dependency identities, hidden inputs, result conventions, and effects.
- Signed-overflow, address-wrap, and pointer-conversion semantics.
- Shared-symbol physical widths, overlaps, volatility, and external mutation.
- Alignment, byte order, memory permissions, and device-access behavior.
- Relative evaluation order of independent reads embedded within a single expression where not separately established.
- Allocation, release, retention, and ownership behavior.
- Faulting, blocking, trapping, or non-returning calls.
- Effects of omitted regions identified as unreachable.
- Whether unconditional terminal repetition is intentional.

These unknowns do not permit invented bounds checks, error returns, shared-state preservation, or memory-management guarantees.

## Evidence

The evidence is the supplied static representation. It supports the displayed access widths, arithmetic relationships, sequential accesses, masked branch, captured-versus-fresh shared reads, split results, direct assignments, and terminal repetition.

The supplied warnings report omitted unreachable regions and overlapping shared symbols. They limit confidence in structural recovery and prevent assuming documentary labels denote independent storage.

The specification does not rely on the prior draft or feedback as behavioral authority. No dependency implementations, runtime traces, binary inspection, or executed tests were available. No runtime tests have been performed.
