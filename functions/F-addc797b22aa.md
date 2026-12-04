<!-- Trusted provenance: F-addc797b22aa; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-addc797b22aa

## Purpose

F-addc797b22aa performs an ordered sequence of indirect calls, memory reads, and memory writes, then enters an unconditional repeating call-and-write cycle. The supplied representation contains no normal return path.

No application-level purpose is established. Initialization, reset, and device-state manipulation are possible interpretations, but they are **inferred intent**, not acceptance criteria. In particular, the evidence does not establish a conventional buffer API or a hardware-register layout.

This contract distinguishes:

- **Established static evidence:** represented access widths, data dependencies, captured observations, and local ordering.
- **Inferred intent:** possible explanations that impose no behavioral obligations.
- **documented_only:** unresolved machine semantics, dependency contracts, storage declarations, and representation fidelity.

All described behavior is conditional on reaching the relevant operation, preceding dependencies returning, and memory accesses succeeding.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption is visible. |
| Second | Opaque 32-bit value | No explicit consumption is visible. |
| Third | Pointer to 16-bit storage | Its numeric address supplies call arguments, write destinations, and truncated values. |
| Fourth | Opaque 16-bit value | Written during the initial halfword-store phase. |

The third input is not established as an array base. Multiplication of its numeric address is visible; ordinary element-offset interpretation would change the represented destinations.

There is no explicit length, capacity, error receiver, or cancellation input.

### Implicit inputs and shared storage

Execution also depends on incoming control-link state, an incoming byte, another incoming machine value, indirect-call results, secondary machine results, and accessible executable memory.

The following neutral storage labels distinguish observations without asserting independent allocation or non-overlap:

| Label | Established role |
|---|---|
| Shared source W | Read as a represented 32-bit word to derive six halfword-store destinations. |
| State region A | Repeatedly assigned zero. |
| State region B | Assigned zero twice; subsequently observed at three distinct capture points. |
| State region C | Receives an unsigned 32-bit dependency result logically shifted right by eighteen. |
| Shared address component D | Read three times and used directly in address calculations, rather than necessarily as a byte selector. |
| Shared location E | Associated with numeric address 68; supplies separate call arguments and a later word-store value. |

The declared width of shared address component D is unavailable. Its overlap with other storage is unresolved. Labels A–E and W do not imply disjoint storage.

### Outputs, preconditions, and errors

No explicit return value or successful completion is represented. If all reached calls return and accesses succeed, execution continues indefinitely in the terminal loop.

Each reached call target must support its invocation. Each reached read or write must be valid for its width, including accesses at numeric addresses zero, one, and other low addresses. No local validation establishes these conditions.

There is no visible error-reporting protocol, recovery path, rollback, or cancellation branch. Faults, dependency non-return, and nonlocal transfers are not specified as successful returns.

## Behavior

### 1. Ordering and arithmetic conventions

Repeated reads and writes are separate events. Equal addresses or equal values do not justify collapsing them. A captured value remains the operand of its later represented use; a fresh read is not replaceable by an earlier observation, especially across unknown calls.

Direct accesses have represented widths of 8, 16, or 32 bits. Values written through narrower accesses are truncated to that width. Logical right shifts of explicitly unsigned 32-bit values support the bounds stated below.

Many address expressions instead involve represented signed 32-bit values. Their shifts, overflow, and conversion to pointers do not establish a portable arithmetic model. Address formulas below describe the represented numeric dependency; wrapping and validity remain conditional.

### 2. Entry calls and input-derived halfword stores

The initial indirect-call target depends on incoming control-link state. Subsequent targets derive from embedded executable references and fixed displacements.

A lengthy ordered call chain repeatedly forwards a result shifted left by two. Two early byte stores interrupt this pattern: a call result shifted left by three supplies the destination, and the incoming implicit byte supplies the value. After each such store, a call receives two equal arguments formed by shifting that result left by fourteen.

Calls whose results are unused remain observable dependencies; no purity is established.

Before the input-derived writes, further calls receive arguments derived from the third input’s address and the other incoming machine value. The represented local captures of the third input remain the operands of the following contiguous phase.

Let **input address** denote the numeric third-input address, and **input halfword** the fourth input. The eighteen 16-bit writes occur in this order:

| Portion | Destinations, in order | Values, in order |
|---|---|---|
| Initial pair | Twice the input address; input address | Input halfword; low 16 bits of the input address shifted left by fifteen |
| Next pair | Input address multiplied by 128; multiplied by 64 | Input halfword; the same fifteen-bit-shift-derived halfword |
| Next three pairs | Multiplied by 128; multiplied by 64 | Input halfword; low 16 bits of the input address shifted left by seven |
| Final four pairs | Multiplied by 128; multiplied by 64 | Zero; the seven-bit-shift-derived halfword |

No indirect call intervenes within these eighteen writes. Destination multiplication is numeric-address multiplication, not a count of 16-bit elements.

### 3. Shared-source reads and six clearing writes

Shared source W is observed **three times**, before the first of the six clearing writes. The represented observation order is:

1. A first 32-bit read is retained for the final four destinations.
2. A second 32-bit read determines the destination scaled by 32.
3. A third 32-bit read determines the first write’s destination, scaled by 64.

The subsequent 16-bit zero writes have this order:

| Write | Destination source |
|---|---|
| First | Third observation multiplied by 64 |
| Second | Second observation multiplied by 32 |
| Third | First observation multiplied by 1,048,576 |
| Fourth | First observation multiplied by 524,288 |
| Fifth | Repeat of the third destination |
| Sixth | Repeat of the fourth destination |

There is no represented indirect call among these three reads and six writes. Nevertheless, the representation contains three observations, not a single captured read. Their equality is not guaranteed by this contract.

State region A is then assigned zero. Later phases interleave further zero assignments to A with indirect calls. Explicit zero call arguments constrain only those argument positions; they do not establish dependency effects or continued zero contents in shared storage.

### 4. Call-derived halfword accesses

The middle phases obtain address components from dependency results. Some results are represented as 64-bit quantities whose lower and upper 32-bit halves are consumed separately. Other operands appear as secondary machine results without a complete return convention.

Recurring 16-bit access relationships include:

- Twice a computed address.
- The computed address itself.
- The computed address plus its low 24 bits logically shifted right by fourteen.
- The computed address multiplied by 256.
- That multiplied address plus a later dependency result.

The masked offset is between zero and 1023 inclusive. It is not established as an element index or alignment adjustment.

Written values include zero, truncated shifted addresses, retained halfwords, and low halfwords of later results. Some phases write the same destination repeatedly, with different values or intervening calls.

Several addresses derive from a 32-bit result shifted left by sixteen. Under a 32-bit bit-vector interpretation, their low sixteen bits are zero, so some further shifted halfword values truncate to zero. This does not remove the corresponding memory events.

A later contiguous block uses explicitly zero-valued intermediates and represents twelve 16-bit zero writes at numeric address zero. There is no local null rejection. Subsequent phases also write zero halfwords through primary or secondary dependency-provided address values, including repeated accesses at an address and twice that address.

### 5. Byte-directed and word-field behavior

A large later region interleaves indirect calls with byte and word accesses. Its recurring byte-selection mechanism reads an unsigned byte from a computed location, then writes at the byte’s numeric value plus 17. Those particular destinations range from 17 through 272 inclusive.

This bound applies only to byte-selected writes. It does not apply to direct uses of shared address component D or to arbitrary computed bases.

Byte values include zero, low bytes of shifted dependency results, low bytes of 32-bit memory reads, and extracted higher portions of retained unsigned words. Revisiting a selector location after calls entails a fresh observation, not reuse of its former contents.

Represented layout relationships include:

- 32-bit reads at a computed base and four bytes beyond it.
- A pointer twelve bytes beyond a computed base supplied to dependencies.
- 32-bit writes at scaled address components plus 20, with scales varying by site.
- Byte writes at offsets 1 and 17 from computed bases.
- A byte write at a computed base plus 28.

These relationships do not establish one uniform record type.

### 6. Shared address component D and state region B

The direct uses of D and the captures of B have distinct lifetimes.

**First observation of D.** During the byte-directed region, D is freshly read and converted to a represented unsigned 32-bit value. Zero is written as a byte at that value plus 17. The captured value also participates in subsequent calculations and call arguments. This destination is not selected by loading a byte from D’s value.

**First zero assignment and first later observation of B.** B’s earlier explicit assignment evaluates to zero. Much later, after intervening calls and other writes, B is read into a represented 32-bit capture. Further calls occur before that capture, shifted left by five, supplies a 32-bit store at a dependency-result-derived destination scaled by four plus 20. The value is retained across those calls; it is not reread at the store.

**Second zero assignment and second later observation of B.** Still later, B is explicitly assigned zero again. Calls occur, followed by a 32-bit zero store at a dependency-derived destination scaled by four plus 20. Only then is B freshly captured as an unsigned 32-bit value. This observation need not equal zero.

After further calls, the **second observation of D** supplies the direct address component for a byte store at offset 17. The stored byte is the low byte of the second B capture. The same retained B capture supplies subsequent shifted call arguments.

Following additional calls, a **third observation of D**, converted to unsigned 32 bits, supplies the destination for the low byte of that retained B capture logically shifted right by twenty-two. This third D observation is retained across another call sequence.

A 32-bit word is then read at **64 times the retained third D observation**. That word supplies a 32-bit store at four times its own represented numeric value plus 20.

After that store, B is freshly observed a **third** time. Its value multiplied by 33,554,432 is retained as an address component. Calls intervene before the previously captured word is stored at that retained component plus 20.

Consequently:

- The three D observations cannot be merged.
- The third D capture, rather than a fourth read, determines the scaled word-read address.
- The three later B observations cannot be replaced by either zero assignment.
- The final B-derived destination is captured before intervening calls; the later store does not recompute it from current B.

D’s unavailable declared width and possible storage overlap remain unresolved.

### 7. Shared location E and state region C

A retained computed base has its byte at offset 17 assigned 8 and, after calls, assigned 5.

Following the write of 8, shared location E is read for a call argument. Following the intervening calls and the write of 5, E is read again for another call argument. These are separate observations; the second is not a retained copy of the first.

Much later, E is freshly read a third time. Its value supplies a 32-bit store at eight times a dependency-derived unsigned result plus 20.

That result is separately reduced by masking to its low 30 bits and logically shifting right by twenty. The resulting offset ranges from zero through 1023. After intervening calls, a new 32-bit read occurs at numeric address **68 plus that retained offset**; its value supplies a different word store. This computed-offset read is not reuse of the third E observation, even if the offset happens to be zero.

Later, an unsigned 32-bit dependency result logically shifted right by eighteen is assigned to state region C. The resulting value is between zero and 16,383 inclusive and is supplied in three equal positions to the next call.

A further logical right shift of that retained value by nineteen yields zero. Subsequent similarly bounded extractions from another result are separate captures, not rereads of C.

### 8. Terminal repeating behavior

Before the loop, an unsigned byte is read from numeric address 1. A retained dependency result shifted left by two supplies the byte written at the selector plus 17.

The unconditional loop preserves these observable relationships:

- Its opening ordered call sequence consumes a retained 32-bit value and the previously retained selector shifted left by eighteen.
- After those calls, a fresh unsigned byte is read from numeric address 1.
- The low byte of a retained unsigned value logically shifted right by twenty-two is written at the fresh selector plus 17.
- A subsequent ordered call sequence produces the result shifted left by two for the next iteration.
- The retained value used for the twenty-two-bit extraction is set to zero.

The first loop write can therefore depend on pre-loop state. From the second iteration onward, that particular write has value zero. Its destination may still change every iteration.

There is no represented sleep, termination test, finite bound, or normal exit.

## Side effects

Direct effects are ordered byte, halfword, and word writes, together with shared-storage assignments. Reads include selector bytes, computed word fields, shared globals, and low-address memory.

The behavior is not transactional. A later fault or non-returning call does not undo preceding writes.

No local allocation or release operation is identifiable. This does not establish that dependencies neither allocate nor release storage. Ownership transfer, pointer retention, borrowing duration, and post-call lifetime are **documented_only**.

No synchronization, barriers, interrupt exclusion, or reentrancy protection is established. Access ordering here describes the supplied representation, not an independently established hardware memory-order guarantee.

## Dependencies

Only F-addc797b22aa has a supplied canonical function identity. The following opaque documentation IDs identify unresolved dependency roles, not verified distinct functions:

| Opaque ID | Role |
|---|---|
| F-unresolved-01 | Entry call target derived from incoming control-link state |
| F-unresolved-02 | Targets derived from embedded executable references and displacements |
| F-unresolved-03 | Calls whose results are consumed as 32-bit values or split 64-bit quantities |
| F-unresolved-04 | Calls associated with secondary machine results used as addresses or values |

These roles may overlap. No listed dependency is established as pure, infallible, globally preserving, or ownership-neutral. An invocation with no displayed explicit arguments may still consume implicit machine state.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Input truncation.** Under a 32-bit bit-vector address model, input address 0x1001 produces halfword values 0x8000 and 0x0080 for the fifteen-bit and seven-bit shifts. The first write still uses the fourth input, not either address-derived halfword.

2. **Three shared-source observations.** If W’s successive reads produce 1, 2, and 3, the six zero-write destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using 1 for all six calculations violates the represented dependencies.

3. **Byte selection versus D.** A selector byte of 0x7F directs its write to 0x90. A D observation of 0x1000 instead directs its associated byte write to 0x1011, conditional on valid arithmetic and storage.

4. **Retained third D observation.** If the third D observation is 4 and a subsequent dependency changes D to 9, the later scaled word read uses address 256, not 576.

5. **B capture across calls.** If the first later B observation is 3, its associated shifted word-store value is 96 under the stated width model, even if a call changes B before that store.

6. **Second B capture.** If the second later B observation is 0x004000AB, its low-byte write is 0xAB and its twenty-two-bit-extraction byte is 1. The two destinations depend on separate D observations.

7. **Third B capture.** If the third B observation is 2, the retained destination is 67,108,884, including the offset of 20. Later changes to B do not redirect that store.

8. **Independent E observations.** If E supplies 7 and 9 at its two call-argument reads, the calls receive their respective values. A later E value of 11 supplies the later word store; none is required to match.

9. **C and loop bounds.** An unsigned result of 0xFFFFFFFF yields 0x3FFF for C. Separately, a nonzero first loop extraction does not permit nonzero extraction writes in later iterations after the retained value is reset.

10. **Aliasing and completion.** Aliased destinations retain their represented event order. If every call returns and every access succeeds, execution nevertheless does not return normally.

## Uncertainties

- **documented_only — representation fidelity:** Supplied annotations report removed regions, overlapping storage, and analysis limitations. They are not independent proof of executable control flow.
- **documented_only — arithmetic:** Signed shifts, overflow, numeric-address multiplication, and pointer conversion lack a complete machine contract.
- **documented_only — layout:** Byte order, alignment requirements, accessible ranges, and memory-mapped behavior are unspecified.
- **documented_only — shared declarations:** Exact declared widths and overlaps are not fully available, especially for D. Represented 32-bit consumption does not prove a 32-bit storage declaration.
- **documented_only — dependencies:** Global mutation, allocation, release, pointer retention, exceptional control flow, and complete return conventions are unknown.
- **Inferred intent only:** Initialization, reset, dispatch, and device configuration remain interpretations rather than guarantees.

## Evidence

This contract derives exclusively from the supplied static representation. The prior draft and feedback are not independent behavioral authority.

The strongest evidence consists of explicit access widths, separate shared-storage observations, capture-versus-reread dependencies, local read/write ordering, unsigned masks and shifts, and the unconditional terminal loop.

No dependency implementations, executable inspection, external interface documentation, or runtime observations were available. No runtime tests have been performed.
