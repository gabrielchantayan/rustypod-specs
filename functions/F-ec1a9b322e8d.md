<!-- Trusted provenance: F-ec1a9b322e8d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ec1a9b322e8d

## Purpose

F-ec1a9b322e8d performs an ordered prefix of indirect invocations and memory updates, followed by an unconditional repeating tail. No normal return or explicit result is represented.

Its established behavior is the sequence of calls, reads, and writes. A higher-level purpose—such as initialization, reset handling, or device control—is not established. Address scaling and repeated clearing suggest low-level state manipulation, but that is **inferred intent**, not a behavioral requirement.

This contract describes the supplied static representation. It does not establish that the addresses are accessible, that indirect targets are valid, or that execution can reach the repeating tail.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---|---|
| First | 32 bits | No explicit operand use. |
| Second | 32 bits | No explicit operand use. |
| Third | Address represented as a pointer to a 16-bit quantity | Supplies write destinations, numerically scaled addresses, and call arguments. |
| Fourth | 16 bits | Supplies repeated opening halfword-store values. |

The third input is not established as an array base, allocated object, or owned buffer. Scaling its numeric address is not ordinary indexing relative to that address.

No length, capacity, validation option, error-output parameter, or explicit dependency table is represented.

### Additional entry dependencies

Execution also depends on:

- An entry register-derived 32-bit quantity, shifted left by four for the first call.
- An entry register-derived 16-bit quantity, shifted left by five for opening stores.
- An entry link-register-derived value selecting the first indirect target.
- Global storage and calculated memory locations.
- Ordinary call results and additional register-result channels.

The provenance and calling convention of these implicit inputs are **documented_only**. The first two explicit inputs being unused in represented expressions does not establish independence from their physical entry registers.

### Widths, addresses, and layouts

The representation distinguishes byte, halfword, word, and paired-word quantities: 8, 16, 32, and 64 bits respectively. Wide results are sometimes separated into low and high 32-bit components.

Arithmetic conclusions below use an apparent 32-bit machine-word model: address scaling and left shifts retain the low 32 bits; narrowing retains the low 8 or 16 bits; explicitly unsigned right shifts are logical. This is not a claim about language-level signed overflow.

Explicit byte and word access widths are established where shown. Declarations and storage extents of several globals are absent. In particular, a directly read selector global must not be assigned an 8-bit declaration merely because other selectors are bytes.

Offsets such as 1, 4, 8, 12, 17, 20, 28, and 68 identify individual accesses, not a complete object layout. Byte order, alignment requirements, and memory mapping remain unknown.

### Completion and preconditions

There is no represented return value, success status, or recoverable error result. If every preceding operation completes, the function reaches an unconditional infinite loop.

Continued execution requires usable memory destinations, readable source locations, callable indirect targets, and dependencies that return control. These are environmental requirements, not checks performed by the function. No represented handling covers faults, exceptions, invalid destinations, or nonreturning dependencies.

## Behavior

### Ordering rules

Calls and memory events are ordered, not transactional:

- Equal-address stores remain distinct events.
- Intervening dependencies may modify globals or other memory.
- A captured read value remains the operand of its later represented uses; it must not be replaced with a fresh global read.
- Conversely, a later explicit read is a new observation and must not be replaced with an earlier capture.
- Aliasing between calculated addresses, globals, and dependency-accessible memory is not excluded.

The sections below identify meaningful phases and capture lifetimes without assigning semantics to unresolved dependencies.

### Opening calls and halfword stores

Four indirect invocations precede the first explicit store. The first receives twice the third input’s numeric address and the entry 32-bit quantity shifted left by four. A no-explicit-argument invocation follows. The third receives twice the third input’s address in both represented positions, followed by another no-explicit-argument invocation.

Let **P** be the third input’s numeric address, **V** the fourth input, and **S** the low 16 bits of the entry halfword quantity shifted left by five.

The uninterrupted opening store trace contains eighteen halfword writes:

| Ordered group | Writes |
|---|---|
| Initial pair | V at 2P, then S at P. |
| First scaled pair | V at 128P, then S at 64P. |
| Next three pairs | Each writes V at 128P, then the low 16 bits of P shifted left by seven at 64P. |
| Final four pairs | Each writes zero at 128P, then that same narrowed shifted-P value at 64P. |

No call intervenes within these eighteen writes.

### Three observations of the address-scaling global

The opening clearing stage reads an address-scaling global **three separate times** before its first halfword clearing store:

1. The first observation is captured for all four later large-factor destinations.
2. The second observation supplies the factor-32 destination.
3. The third observation supplies the factor-64 destination.

The six halfword zero stores then occur in this order:

| Store order | Destination |
|---|---|
| 1 | 64 times the third observation |
| 2 | 32 times the second observation |
| 3 | 1,048,576 times the first observation |
| 4 | 524,288 times the first observation |
| 5 | 1,048,576 times the first observation |
| 6 | 524,288 times the first observation |

Thus, read order and destination-use order differ. No stability guarantee permits replacing the three observations with one captured value, even though no indirect call intervenes.

### Clearing assignments and result-dependent calls

A reset-associated global receives five explicit zero assignments at separated points:

1. After the six opening global-derived clears.
2. After the next initial call groups.
3. After further word-result forwarding.
4. After the long return-derived halfword-update region.
5. After the twelve consecutive address-zero halfword stores described below.

Its declaration and overlap with other storage are unresolved; these assignments do not establish an isolated object reset.

The intervening indirect chains forward explicit zero groups, returned words, shifted results, and low/high halves of wide results. An early returned word is shifted left by eight for a later call. Other chains combine high halves shifted by 2, 16, or 19 bits with earlier captured results.

These invocations are not established as pure helpers. Their results determine later destinations, and their memory effects remain unknown.

### Return-derived halfword updates

A substantial region derives addresses from high halves of wide results, commonly shifting such a component left by sixteen.

The represented update patterns include:

- A halfword store at twice a derived address.
- A store at the derived address plus its masked low-24-bit portion shifted right by fourteen.
- A later store at the derived address itself.
- Stores at 256 times a derived address, including destinations augmented by a returned offset.
- Destinations formed from the low 24 bits shifted right by eight.
- Repeated clears derived from an address’s upper sixteen bits.

Calls separate several groups and sometimes separate address construction from use. Captured addresses and offsets must retain their represented lifetimes across those calls.

One early group writes zero at twice a derived address and later writes a narrowed shifted value there. Even when arithmetic makes both stored values zero, both write events remain part of the trace.

A halfword extraction masks a word to thirty bits, shifts right by twenty, shifts left by fifteen, and narrows. Under the stated width model, only original bit 20 survives, becoming stored bit 15. The result is therefore either zero or 32,768; its semantic meaning is unknown.

Many narrowed values obtained after shifts of sixteen or more have zero low sixteen bits. This does not eliminate the associated stores.

Later, explicitly zero-valued operands produce twelve consecutive halfword zero stores at numeric address zero. No guard is represented.

### Call-supplied halfword destinations

After another clearing stage, an ordinary returned destination receives a halfword zero store at twice its numeric address, followed by one at the address itself.

Four subsequent call groups supply destinations through an unresolved register-result channel:

- Each of the first three groups performs the doubled-address/original-address zero-store pair twice.
- The fourth performs that pair once.

No null, range, alignment, or ownership check is represented.

### Byte-selected writes and word updates

The next major region interleaves indirect invocations, byte accesses, and 32-bit accesses.

For a selector explicitly loaded through an unsigned-byte access, a selected write targets numeric address **selector + 17**. Those destinations are bounded to 17 through 272 inclusive.

That bound does **not** apply to every selected write. Some destinations use a directly read selector global whose declaration is absent. Two such reads are explicitly converted to 32-bit unsigned values; another is used directly in destination arithmetic. None establishes an unsigned-byte source or the same destination bound.

Explicit byte-selector sources include locations one byte beyond values scaled by factors such as 2, 4, 16, 32, 64, 128, 1,024, 2,048, and larger powers of two. Stored bytes include zero, narrowed shifted returns, low bytes of word reads, and narrowed upper-bit extractions.

Many word stores target a scaled value plus 20. Word reads can supply subsequent arguments, destinations, or byte values. Dependencies between them must not be collapsed into a final-state description.

A captured quantity multiplied by 1,024 is later narrowed to a byte; its low byte is zero under the width model. Elsewhere, two direct byte stores to the same captured base plus 17 write 8 and later 5, with calls between them.

### Meaningful global-read schedule and capture lifetimes

For clarity, this section distinguishes the **secondary state global**, the **direct selector global**, and the **word at numeric address 68**. These are descriptive roles, not assertions of nonoverlapping storage.

The following observations occur in the stated relative order, with substantial intervening operations where indicated.

#### Initial secondary-state clear and first direct selector observation

The secondary state global is first assigned zero immediately before the long byte/word region.

During that region, the direct selector global is read for the first time and explicitly converted to a 32-bit unsigned value. The function writes zero at that captured selector plus 17. The capture also supplies subsequent call arguments, including a left shift by two. After intervening calls, a separate unsigned-byte read at twice that capture plus one supplies another selected destination.

The first direct selector observation is therefore neither an established byte nor a value to reread whenever reused.

#### First secondary-state observation

Later, after a return-dependent word store, the secondary state global is read and captured.

That capture survives intervening indirect calls and supplies a later word-store value: the captured word shifted left by five, stored at a newly returned value scaled by four plus 20.

The earlier explicit clear does not prove this read returns zero. Likewise, mutation of the global after this read does not change the captured operand of the later store.

#### Two independent reads at numeric address 68

After a word read through a captured base, the function writes byte value 8 at that base plus 17. It then reads the word at numeric address 68 for a call’s argument list.

After the intervening call group, it writes byte value 5 at the same captured base plus 17. It separately reads the word at numeric address 68 for a second call’s argument list.

These are two observations, not one shared capture. Dependency mutation between them can change the second argument value.

#### Later secondary-state clear and second observation

Following additional call and memory-update regions, the secondary state global is explicitly cleared again.

A five-invocation group follows, then a zero word store at a returned value scaled by four plus 20. Only then is the secondary state global read again.

This second observation is captured across subsequent calls. It supplies:

- The low byte for a later selected write.
- Call arguments derived by shifting left by two and right by six.
- A later byte value obtained by shifting the same capture right by twenty-two and narrowing.

It must not be inferred to be zero from the preceding clear.

#### Second and third direct selector observations

After the second secondary-state observation and intervening calls, the direct selector global is read a second time, directly for destination arithmetic. A byte containing the low byte of the captured secondary-state observation is written at that selector plus 17.

More calls follow. The direct selector global is then read a third time, explicitly converted to a 32-bit unsigned value. At that third captured selector plus 17, the function writes the narrowed secondary-state capture shifted right by twenty-two.

The third selector capture remains live across another five-invocation group. It then supplies the address of a word read at **64 times that capture**. This is not a fourth selector-global read.

#### Third secondary-state observation and delayed destination use

The word obtained from the factor-64 address is stored at four times its own value plus 20.

The secondary state global is then read afresh. This third observation is multiplied by 33,554,432 and captured as a destination base.

After another five-invocation group, the previously obtained factor-64 word value is stored at that captured base plus 20. Neither the earlier secondary-state capture nor the global’s value after those calls substitutes for this third observation.

#### Third read at numeric address 68 and calculated-offset read

Still later, the word at numeric address 68 is read a third time and stored at a return-derived destination scaled by eight plus 20.

After further calls, another word is read at an address formed by adding 68 to a masked-and-shifted return-derived offset. That word supplies a separate store at a newly returned value scaled by four plus 20.

The calculated-offset-plus-68 access remains distinct from the three direct observations at address 68, even when the offset happens to be zero.

### Late prefix and nonterminating tail

A late unsigned return is shifted right by eighteen and assigned to another global. Its captured value is between zero and 16,383. Shifting that capture right by nineteen therefore yields zero. A later, separate unsigned return undergoes the same extraction for subsequent calls; it is not established as another assignment to that global.

Additional word stores and calls precede loop entry.

Immediately before the loop, a call result shifted left by two is narrowed to a byte and written at an unsigned-byte-selected destination. Its selector source is numeric address one because the scaling operand has explicitly been set to zero.

Each loop iteration contains ten indirect invocations, in two groups of five. Between those groups, the function rereads the unsigned byte at address one and writes at that selector plus 17.

On the first iteration, the byte value is the initial shifted call-result capture shifted right by twenty-two and narrowed. At the end of that iteration, the relevant captured value is explicitly replaced with zero. Subsequent iterations therefore write zero at destinations still selected by fresh reads.

The final call result of each iteration, shifted left by two, supplies an argument for the next iteration. No exit condition, bound, or delay is represented.

## Side effects

Direct side effects include byte, halfword, and word stores; byte and word reads; global accesses; and indirect invocations.

Low numeric addresses are intentional parts of the represented trace: one region writes address zero, and the tail reads address one.

No direct allocation or release operation is established. Unknown dependencies may allocate, release, retain, invalidate, or modify memory. Neither passing an address nor receiving a numeric destination establishes ownership transfer.

No rollback, atomic transaction, synchronization, or fault recovery is represented. Partial mutations can remain if a later operation fails. Reentrancy, concurrency, and interrupt behavior are **documented_only**.

## Dependencies

The supplied identity map provides only F-ec1a9b322e8d. No opaque function IDs are supplied for its indirect targets.

Those targets therefore remain unresolved dependencies. This contract neither invents identities nor merges targets because their call patterns resemble one another.

Represented dependency roles include accepting argument words, returning words or paired words, supplying additional register-channel results, and returning control so later operations can occur.

Their preservation rules, memory effects, error conventions, and ownership behavior are unknown. An invocation with no represented arguments is not established as pure or genuinely argument-free.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Opening observations differ.** If the three address-scaling observations are 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. All three reads precede the first store.

2. **Aliased opening destinations.** If scaling makes opening destinations coincide, every represented store remains separate and ordered.

3. **Byte selector boundary.** An explicitly loaded unsigned-byte selector of 255 selects address 272. This does not establish a bound for the directly read selector global.

4. **Captured secondary state.** If its first observation is 3 and a dependency subsequently changes the global to 9, the delayed shifted word-store value remains 96.

5. **Fresh secondary-state destination.** If the later byte-producing capture is 7 but the subsequent fresh observation is 2, the delayed destination is 67,108,884 under the width model, not a destination derived from 7.

6. **Third selector capture persists.** If the third direct selector observation converts to 4, a subsequent dependency change to the global does not change the later factor-64 word-read address: it remains 256.

7. **Independent address-68 reads.** If dependencies change the word between its first and second argument uses, each call receives its own observation. The later direct store-source read is independent again.

8. **Narrow halfword extraction.** Original bit 20 clear produces zero; bit 20 set produces 32,768, regardless of other discarded bits.

9. **Invalid destination.** An inaccessible calculated address has no promised graceful failure result or recovery path.

10. **Terminal loop.** If the tail is reached and every dependency returns, there is no normal return. After the first iteration, selected-byte stores contain zero while their destinations continue to follow fresh address-one reads.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the represented interface, function boundary, and terminal loop.
- Exact ABI, register preservation, and additional result channels.
- Indirect-target identities and behavior.
- Global declarations, widths, overlap, and signedness where absent.
- Arithmetic conversion details of the unconverted direct selector-global access.
- Address validity, alignment, byte order, memory-mapped effects, and fault semantics.
- Ownership, lifetime, concurrency, and interrupt interactions.
- Whether apparent invocations represent ordinary subroutine calls.
- Higher-level purpose.

Supplied annotations report omitted unreachable regions and overlapping global storage. They do not establish alternate executable behavior or justify speculative repair.

## Evidence

Established evidence consists of the supplied static representation’s access widths, constants, explicit operand dependencies, distinct global-read occurrences, capture lifetimes, indirect invocations, and unconditional repeating tail.

Arithmetic conclusions are conditional on the stated 32-bit machine-word interpretation. Higher-level intent and dependency semantics remain unresolved.

No implementation access, dependency bodies, runtime traces, or runtime tests were available. No runtime tests have been performed.
