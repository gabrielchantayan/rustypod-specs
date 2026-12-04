<!-- Trusted provenance: F-31f87afbc1d1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-31f87afbc1d1

## Purpose

F-31f87afbc1d1 performs an ordered sequence of unresolved indirect calls, shared-state reads, and direct memory writes, then enters an unconditional repeating call-and-write cycle. The supplied body has no normal return path.

Established operations include 8-bit, 16-bit, and 32-bit accesses; numerically scaled addresses; narrowing and extraction of dependency results; repeated shared-state clearing; and byte-selected destinations.

**Inferred intent:** parts of the routine resemble initialization or reset activity followed by persistent processing. No device, protocol, or application-level purpose is established. Descriptive storage labels below identify access histories, not recovered object types.

This contract distinguishes direct accesses performed by F-31f87afbc1d1 from addresses merely passed to dependencies. Passing an address does not establish that the dependency reads it, writes it, or assumes ownership.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the supplied body. |
| Second | Opaque 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to 16-bit storage | Retained, used in numeric address and argument calculations, and directly written through. |
| Fourth | Opaque 16-bit value | Supplies early halfword stores. |

The absence of explicit uses for the first two inputs does not establish their irrelevance to the actual calling convention. Indirect calls may consume implicit machine state.

The third input is not established as an array base. Multiplying its numeric address forms absolute destinations, not ordinary array offsets.

### Implicit inputs

Execution also depends on:

- Incoming control-flow state selecting the first indirect target.
- An incoming byte-valued machine-state quantity used in early stores.
- Shared storage and externally mutable memory.
- Dependency results represented as 32-bit or 64-bit quantities.
- Additional post-call machine outputs used as destinations or arguments.

Many address calculations use represented 32-bit integers. This does not establish the complete ABI, pointer width, or portable pointer-conversion semantics.

### Output and preconditions

No explicit result value is provided. If execution reaches the final cycle and all operations continue, it does not complete normally.

Every reached indirect target must support the actual calling convention. Every direct memory access must support its width, permissions, and platform alignment requirements. The environment must support the represented address calculations and implicit output conventions.

No finite size requirement for the third input alone can validate the routine: destinations also depend on shared reads, dependency results, scaled addresses, and low numeric addresses.

## Behavior

### Ordering, widths, and storage labels

The order of represented calls and accesses is significant. Repeated writes must not be collapsed into final-memory effects, and reads separated by calls must not be replaced with cached values. Dependencies may modify shared state. Storage may also be externally mutable or access-sensitive.

The following labels do not assert disjoint objects:

| Label | Established access history |
|---|---|
| **Early shared word** | One 32-bit read before an early byte store and conditional. |
| **Scale-source word** | Three separate 32-bit evaluations before six halfword-zero stores. |
| **Clear target** | Five distinct zero assignments; complete declared width unresolved. |
| **Retained-state location** | Initial zero assignment, a retained read, a later clear, and two further reads separated by calls; complete declared width unresolved. |
| **Reset selector** | Three separate reads used to select byte-write destinations; storage width and signedness unresolved. |
| **Fixed low-address word** | Three separate 32-bit reads at numeric address 68. |
| **Late result location** | Assigned an unsigned dependency result shifted right by 18; complete declared width unresolved. |

Computed accesses may alias these locations or one another.

Byte stores retain only the low eight bits of their supplied value. Halfword stores retain only the low 16 bits. Explicit unsigned right shifts support the extractions described below. Signed shifts, overflow, and pointer conversions are not automatically portable modulo-\(2^{32}\) arithmetic.

### Early indirect dispatch

The opening region contains a long ordered sequence of indirect calls. Recurring argument relationships include:

- A preceding 32-bit result shifted left by two.
- A result shifted left by 14 in two argument positions.
- An unshifted result accompanied by its two-bit-left-shifted form.

Early byte stores use the incoming implicit byte, which is not established as zero. Destinations derive from dependency results shifted left by three, or, once, by 23.

At the early conditional boundary, the established order is:

1. Obtain an unsigned 32-bit dependency result.
2. Read and retain the early shared word.
3. Store the implicit byte at the result-derived address scaled by eight.
4. Test whether the result’s lower 30 bits are zero.

If the condition holds, an additional call sequence begins with a zero argument. A later call on that path receives the retained shared word shifted left by two. It does not reread that shared word after the intervening calls.

The result’s upper two bits do not affect the condition. Both paths continue through additional calls and byte writes. No validation failure or error-return branch is visible.

### Input-derived halfword updates

Let **P** denote the third input’s numeric address and **V** the fourth input’s 16-bit value. These are document notation.

The ordered halfword effects are:

- Store V at twice P.
- Store the low 16 bits of P shifted left by 15 at P.
- Perform four write pairs at 128P and 64P. Each pair first stores V at 128P. The first pair then stores the preceding shifted-by-15 halfword at 64P; the other three store the low 16 bits of P shifted left by seven.
- Perform four additional pairs, each storing zero at 128P before storing the low 16 bits of P shifted left by seven at 64P.

These are numeric address scales. Aliasing does not eliminate repeated accesses.

The scale-source word is evaluated three times before six halfword-zero stores:

| Evaluation | Retained use |
|---|---|
| First | Supplies the last four destinations: value × 1,048,576; value × 524,288; value × 1,048,576; value × 524,288. |
| Second | Supplies the second destination: value × 32. |
| Third | Supplies the first destination: value × 64. |

All three evaluations precede the stores. Their values need not agree, even without an intervening dependency call.

The first clear-target assignment follows these six stores.

### Clear boundaries and call-driven halfword updates

The five clear-target zero assignments occur at distinct boundaries:

| Assignment | Boundary |
|---|---|
| First | After the six scale-source-derived stores. |
| Second | After the next four calls, including a four-zero-argument call and a later two-zero-argument call. |
| Third | After the following eight calls, which use shifted and repeated results. |
| Fourth | After the extensive call-driven halfword region and its concluding four alternating scaled zero stores. |
| Fifth | After the subsequent twelve halfword-zero stores through explicitly zero-derived addresses. |

Calls separate these assignments. None establishes that the location remains zero afterward.

After the third clear, results represented as 64 bits are repeatedly divided into lower and upper 32-bit halves for onward calls. Upper halves also contribute to addresses. Whether these are scalar returns or paired machine outputs remains unresolved.

Halfword groups include writes at twice a computed address, at that address plus an unsigned masked-and-shifted contribution, and at a base or further scaled address. Some groups make additional calls before storing at a destination that adds a dependency result to a scaled address.

Several address-like quantities originate from 32-bit values shifted left by 16. Subsequent halfword narrowing can discard their retained upper bits completely; those stores must not be described as preserving the original result.

After the fourth clear, explicitly zero-valued unsigned intermediates produce twelve halfword-zero stores at numeric address zero under the literal represented arithmetic. They are memory accesses, not no-ops. The fifth clear follows them.

### Secondary outputs and retained-state initialization

After the fifth clear, calls produce a pointer-like result. Halfword zero is stored first at twice its numeric address, then at its base address.

Four subsequent call groups supply additional post-call destinations. The first three each perform two repeated pairs of halfword-zero stores; the fourth performs one pair. Every pair writes the doubled address before the base address.

The ABI by which these additional destinations become available is **documented_only**.

The retained-state location is then assigned zero derived from an explicitly zero unsigned quantity. This establishes the assigned value, not the values of later reads.

### Byte-selected writes and computed layouts

A long region alternates calls and byte-selected writes. A recurring operation reads an unsigned byte, adds 17 without narrowing the sum back to eight bits, and writes one byte at that numeric address. Such selectors yield destinations from 17 through 272 inclusive.

Stored values include zero, low bytes of 32-bit quantities, and extracted upper-byte portions. Calls frequently separate a value write from a clearing write. Fresh selector reads may select different destinations.

Visible access and argument patterns include:

- Direct 32-bit accesses at computed bases plus 20.
- Direct 32-bit loads at computed bases and at those bases plus four bytes.
- Formation of computed-base-plus-12-byte addresses passed to unresolved calls.
- Direct byte accesses at computed bases plus one, plus 17, and once plus 28.
- Bases formed using scales including four, 16, 128, 1,024, and larger factors.

**The base-plus-12 addresses are call arguments, not established direct 32-bit loads.** A dependency might access memory through them, but its access direction, width, timing, and even whether it dereferences them are unknown. These patterns do not establish a complete structure layout.

The first reset-selector read occurs in this region. Its value is converted to an unsigned 32-bit quantity and used for a byte-zero destination at that value plus 17. Its unresolved storage type does not justify the 17–272 bound applicable to explicit byte loads.

Later, after a computed word store and before further calls, the retained-state location is read. The retained value survives those calls and supplies a word store after being shifted left by five. The destination is a call-derived address scaled by four plus 20. Replacing this read with the earlier assigned zero would change the data flow.

### Fixed-address reads and address-bearing call arguments

A retained computed base receives byte eight at offset 17. The first 32-bit read at numeric address 68 supplies a call argument. After intervening calls, byte five is written at that same retained base plus 17, and the second read at address 68 supplies another call argument. Both writes and both reads remain distinct.

Later, two record-like groups explicitly distinguish loads from address formation:

| Group | Directly established memory behavior | Address passed onward |
|---|---|---|
| First | Load a 32-bit value at a computed base. Load another 32-bit value at base plus four; its low byte supplies a selector-directed store. | Base plus 12 is supplied in three argument positions of one unresolved call, alongside literal 100,663,296. |
| Second | Load a 32-bit value at a newly computed base, then load a 32-bit value at base plus four. The first determines a selector-read address; the second supplies a low-byte store and, later, an extracted-byte store. | Base plus 12 is supplied in one argument position, alongside zero arguments and the second loaded value shifted left by two. |

Neither group establishes a direct load at base plus 12. The address is displaced by 12 bytes; it is not the base multiplied by 12. No meaning for the literal constant is established.

In the second group, calls intervene between the low-byte and extracted-byte writes. The selector is reread for the later write, so the destinations need not coincide.

### Later shared-state transitions

The retained-state location is explicitly cleared. The subsequent sequence includes:

1. Calls followed by a computed 32-bit zero store.
2. A fresh retained-state read, retained across further calls.
3. The second reset-selector read, selecting a byte store containing that retained value’s low eight bits.
4. More calls using the retained value.
5. The third reset-selector read, selecting a byte store containing that value’s bits 22–29.
6. Further calls.
7. A 32-bit load at 64 times the retained third selector value, followed by a store of the loaded value at four times that value plus 20.
8. Another retained-state read, multiplied by 33,554,432 to form the base of a later word-store destination at offset 20, across another call group.

The two post-clear retained-state reads are independent. The three reset-selector reads are also independent.

Subsequently, the third fixed-address-68 read supplies a value stored at eight times a dependency result plus 20.

A later operation instead reads 32 bits at a computed address plus 68. The computed contribution is the dependency result’s lower 30 bits shifted right by 20: zero through 1,023 under unsigned 32-bit interpretation. This is a separate read, even when its contribution is zero.

### Late updates and unconditional cycle

An unsigned 32-bit dependency result shifted right by 18 is assigned to the late result location and passed onward. Its range is zero through 16,383. Additional byte-selected zero stores and computed word stores follow, including destinations using extra post-call outputs.

Immediately before the final cycle, the routine obtains a 32-bit dependency result, retains its two-bit-left-shifted value, reads an unsigned byte at numeric address one, and stores the retained value’s low byte at the selector plus 17.

Each cycle iteration contains:

- Five indirect calls.
- A fresh unsigned-byte read at address one.
- One byte store at that newly read selector plus 17.
- Five further indirect calls.

A newly shifted dependency result supplies the next iteration’s first call argument. The most recently read selector supplies another argument shifted left by 18.

The first loop-body store contains bits 22–29 of the retained pre-loop value. At each iteration’s end, the retained store-source state is explicitly set to zero. Every subsequent loop-body store therefore writes zero, independently of fresh dependency results.

The pre-loop low-byte store is separate from the first extracted-byte loop store. There is no termination predicate or normal exit.

## Side effects

Direct effects include byte, halfword, and word writes; repeated shared clears; fresh shared reads; low-address accesses; and an unbounded final call/write sequence if execution continues.

No direct allocation or release operation is identifiable. Dependency allocation, retention, mutation, and release behavior is **documented_only**. No ownership transfer for the third input or computed address arguments is established.

No explicit error status, rollback, recovery branch, synchronization, atomicity, or reentrancy guarantee is visible. Invalid targets or accesses are not converted into a documented return result.

## Dependencies

Only F-31f87afbc1d1 has a resolved identity in the supplied dependency map.

| Opaque reference | Established interaction | Unresolved contract |
|---|---|---|
| **F-U01** | First indirect invocation, selected using incoming control-flow state; its result feeds subsequent arithmetic. | Target, ABI, effects, failure, and result meaning. |
| **F-U02** | Document-local family of later unresolved call sites receiving zeros, shifted values, split results, retained state, and address-like arguments, including computed-base-plus-12 addresses. | Individual identities, signatures, implicit inputs, global mutation, memory accesses, ownership, errors, and termination. |

F-U02 does not imply a common callee. Calls with no apparent arguments may consume implicit state. Ignored explicit results do not make calls effect-free. Address arguments do not establish dependency dereferences.

## Acceptance examples

These are conditional static consequences, not executed tests. Each assumes the relevant prefix is reached and the represented arithmetic, calls, and accesses succeed.

1. **Masked branch:** Results zero, 1,073,741,824, 2,147,483,648, and 3,221,225,472 enter the optional region; result one does not. The shared-word read precedes the byte store and decision.

2. **Three scale-source evaluations:** Successive values one, two, and three produce halfword-zero destinations 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288, in that order.

3. **Input narrowing:** For numeric P equal to three, the shifted-by-15 halfword is 32,768 and the shifted-by-seven halfword is 384. These are stored values, not lengths.

4. **Repeated writes:** If V is 46,745, the paired input region writes it four times at 128P, then writes zero there four times. Final contents alone do not establish the required sequence.

5. **Independent shared reads:** If a dependency changes retained-state storage between post-clear reads, the earlier retained value governs the selected byte values, while the later read governs the destination scaled by 33,554,432.

6. **Fixed versus computed reads:** The three fixed address-68 reads may yield different values. The computed-offset read remains separate even when its offset contribution is zero.

7. **Byte selector:** An unsigned-byte selector of 255 selects address 272, not address 16. The destination sum is not narrowed to eight bits.

8. **Address argument, not load:** For a record-like computed base of 4,096, the visible base and adjacent-word loads address 4,096 and 4,100. The displaced address argument is 4,108. Passing 4,108 does not establish a direct load there or any dependency access through it.

9. **Loop transition:** If the retained pre-loop value is 4,194,304, the pre-loop store writes zero, the first loop-body store writes one, and subsequent loop-body stores write zero. Selector reads nine, ten, and eleven select addresses 26, 27, and 28 respectively.

## Uncertainties

The following remain **documented_only**:

- Indirect identities, complete ABI, and implicit post-call outputs.
- Incompletely typed shared widths, signedness, and overlap relationships.
- Dependency accesses through computed-base-plus-12 arguments: occurrence, width, direction, timing, and ownership effects.
- Memory mapping, endianness, alignment, and low-address validity.
- Machine semantics of signed overflow, signed left shifts, and pointer conversions.
- Whether represented 64-bit results are scalar returns or paired outputs.
- External mutation, access-sensitive memory behavior, and application intent.

Unsigned extractions and explicit narrowing support the stated bit ranges. Mathematical address examples remain conditional on valid represented arithmetic and platform access support.

## Evidence

The supplied static body supports the represented four-input interface, explicit access widths, masked condition, separate shared evaluations, five clear-target assignments, three reset-selector reads, three fixed address-68 reads, and unconditional final cycle.

For the record-like groups, the body separately establishes direct base and base-plus-four word loads and base-plus-12 address formation for unresolved call arguments. It does not establish direct word loads at those displaced addresses.

Supplied annotations report omitted unreachable regions and overlapping global symbols. Those annotations do not independently establish omitted behavior or disjoint shared objects.

No dependency bodies, authoritative ABI, memory map, or runtime observations were supplied. No runtime tests have been performed. All acceptance examples are conditional static consequences, not observed execution.
