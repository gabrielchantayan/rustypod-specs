<!-- Trusted provenance: F-0fbe3be2669b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0fbe3be2669b

## Purpose

F-0fbe3be2669b performs an ordered sequence of indirect calls, byte updates, and 32-bit transfers, then enters a loop with no visible exit. Its application-level purpose is not established. The available evidence does not identify an allocator, serializer, container operation, or device initializer.

The central observable behaviors are:

- Calls through targets derived from incoming execution state or internally constructed executable references.
- Address and payload calculations involving incoming values and call results.
- Byte writes to absolute addresses and to destinations selected by unsigned-byte reads.
- Word transfers at offsets including 0x14, 0x24, 0x34, and 0x74.
- One visible call to F-de87e5a99b91.
- Continued calls and byte clearing in an unconditional terminal loop.

This is a conditional static contract. The supplied representation reports invalid instruction data, omitted unreachable regions, and overlapping global symbols. Those limitations prevent treating its displayed interface and control flow as a verified executable specification.

## Interface

### Explicit arguments

The displayed interface contains three arguments and no returned value.

| Argument | Displayed width | Established visible use |
|---|---:|---|
| First | 32 bits; interpretation unspecified | No explicit use in the displayed body |
| Second | 32 bits; interpretation unspecified | No explicit use in the displayed body |
| Third | Unsigned 32 bits | Two address-region calculations and a copy into stack-associated storage |

The absence of explicit references to the first two arguments does not prove their irrelevance to the actual calling convention or unresolved dependencies.

The third argument selects two bases:

- Its product with 0x200000, retained as a 32-bit bit pattern.
- Its low 11 bits shifted left by 16.

Both calculations depend only on the argument’s low 11 bits. The multiplied base ranges from 0 through 0xFFE00000 in steps of 0x200000. The second base ranges from 0 through 0x07FF0000 in steps of 0x10000.

Arguments differing by a multiple of 0x800 therefore select identical bases under 32-bit arithmetic. They are not necessarily behaviorally interchangeable: the full third argument is also copied into storage whose address is later passed to dependencies.

### Additional incoming state

The body visibly consumes information outside the displayed argument list:

- An executable reference used to form the first call target.
- An unsigned 32-bit quantity used in right shifts.
- An incoming base, an incoming byte-address base, and an incoming word payload.
- Two stack-associated 32-bit values without visible initialization in this function.
- A secondary result register produced by a later indirect call.

These are unresolved interface requirements, not established public parameters. Supplying only the three displayed arguments is not shown to be sufficient.

### Completion, errors, and preconditions

There is no visible normal return. If all dependencies return and all accesses complete, execution reaches the terminal loop and remains there.

No validation, error result, recovery sequence, or rollback is visible. Execution requires usable call targets and accessible memory at every dynamically selected address. The representation does not establish alignment rules, address-space mappings, or a practical set of inputs satisfying those requirements.

A dependency may fail, trap, transfer control elsewhere, or never return. Those possibilities remain unresolved rather than being excluded by the displayed interface.

### Widths and interpretation

Explicit byte accesses transfer eight bits. Byte-store payloads are truncated to their low eight bits; unsigned-byte selectors range from 0 through 255. Explicit word accesses transfer 32 bits. Several displayed call results provide separately consumed low and high 32-bit halves.

Unsigned 32-bit arithmetic retains the low 32 bits. Signed-looking multiplication and left shifts are described here by their apparent fixed-width bit effects, not by portable signed-language overflow rules. Pointer arithmetic and executable-reference formation remain subject to the unresolved machine model.

The global associated with absolute address 0x3C is converted to an unsigned 32-bit value. Its declaration is absent, so that conversion does **not** establish the global’s storage width or underlying access width.

## Behavior

### Ordering and observation boundaries

The phases below follow the displayed execution order. Every later phase is conditional on earlier calls and accesses completing.

An intervening dependency is an observable boundary with unknown effects. A later read of an address remains a new read, even if the same address was read earlier. Conversely, a value explicitly captured and reused is not replaced by a fresh memory read.

No non-aliasing rule is established. A byte update, word transfer, or dependency may affect a location subsequently used for a different apparent purpose.

### Initial indirect calls and offset-0x34 stores

The first call target depends on incoming executable state. Its displayed argument is the incoming unsigned quantity shifted logically right by four. Further indirect calls precede the first direct stores.

A displayed two-word result is followed by these effects, in order:

1. The low byte of the incoming base is written at the incoming byte-address base plus one.
2. The high result half is written as a word at the incoming base plus 0x34.
3. The low result half shifted left by two is passed to a subsequent dependency.

Later call groups produce related updates at twice and four times the incoming base. At the doubled base, a result shifted left by two is stored at offset 0x34; a later two-word result supplies a replacement high-half payload there. Corresponding updates occur at the quadrupled base. The associated byte writes carry the low byte of the scaled base.

The last of these byte updates targets absolute address 0x01, not the incoming byte-address base plus one. These locations must not be equated without an additional aliasing condition.

A later call result selects a word address equal to sixteen times that result plus 0x14. The incoming word payload is written there. After intervening dependencies, zero is written to the same retained address. The first store remains part of the contract despite the later clear.

### Self-valued stores and conditional selection

Another unsigned call result selects a base equal to four times that result. The function writes:

- The base itself at base plus 0x24.
- An earlier retained result shifted left by five at base plus 0x14.

A second base is obtained by retaining the result’s low 30 bits and shifting right by 20. It lies between zero and 1023. After intervening calls, the same two-store pattern occurs at this second base: its own value at offset 0x24, then the earlier shifted payload at offset 0x14.

A subsequent displayed 64-bit result controls a selection. Only its low 30 bits are tested:

- If they are zero, the previously calculated four-times-result value remains selected.
- Otherwise, selection changes to the incoming unsigned quantity shifted right by 26 and then left by ten.

The selected value shifted right by five becomes a later call argument. The result’s high half is separately passed to a dependency; it does not affect the branch test.

### Selector-mediated byte updates

A recurring operation reads an unsigned byte at a base plus one, adds 0x11 to the selector’s numeric value, and writes one byte at that destination. The destination is therefore between 0x11 and 0x110 inclusive.

The selector base itself is not restricted to that range. Each occurrence performs its own selector read. Dependencies between occurrences may change the selected destination.

The first extended sequence uses the third argument’s multiplied base. It writes the low byte of the previously calculated small base, then performs three selector-mediated zero writes separated by call groups.

During this phase, the full third argument is copied into stack-associated 32-bit storage. That storage’s address is later supplied to dependencies. Neither immutability nor non-retention of the address is established.

### Argument-selected word region

The function reads three words from the region selected by the third argument’s low 11 bits. The visible order is:

1. Offset 0x08.
2. Offset 0x10.
3. Offset 0x00.

These accesses establish individual fields, not a complete structure layout.

The offset-zero word multiplied by 0x400 supplies another selector base. Selector-mediated writes through that base carry, in order and with intervening calls:

- The low byte of the captured offset-0x08 word.
- The low byte of that word shifted right by 22.
- A five-bit quantity derived from an earlier call result.

The offset-0x10 word is shifted logically right by five before participating in further left-shifted address and argument calculations.

The five-bit quantity comes from an earlier call result shifted left by four, then left by 21 with 32-bit retention, then logically right by 27. It ranges from zero through 31. Before its selector-mediated write, a direct byte store targets that quantity plus three and carries a call result shifted left by two. This direct destination ranges from 0x03 through 0x22; it is not selected by a memory byte.

Further call groups and selector-mediated clears follow, including clears through a base equal to twice the five-bit quantity.

### Absolute-byte selection and word linkage

One stack-associated word is captured before intervening calls. Later, the function reads the unsigned byte at absolute address 0x01 and saves it. At that saved selector plus 0x11, it writes the captured word’s upper five bits.

After another call group, absolute address 0x01 is read again. The newly selected destination receives the low byte of the other incoming stack-associated word. The two reads may yield different selectors.

The earlier saved selector remains available for subsequent calculations and call arguments. It is not replaced by the second read.

The following phase interleaves selector clears with word linkage effects:

- A selector byte is captured and cleared at its selected destination.
- The captured byte is stored as a 32-bit payload at a result-scaled address plus a retained derived base.
- That derived base is stored at four times the captured byte plus 0x14.
- The captured byte is copied into a later result-derived offset-0x14 word.
- Several results receive four times their own value at sixteen times their value plus 0x14.
- Some of those four-times-result values are copied to later four-times-result addresses plus 0x14.
- An explicit word read at four times a result plus 0x14 supplies a later payload formed by shifting right by 22 and left by two.

These relationships do not establish pointers, object types, list nodes, or ownership.

### Offset-0x24 clears and offset-0x74 transfers

A saved byte selects a base by multiplication with 0x200000. The function writes a zero word at that base plus 0x24, then reads a word at base plus 0x74.

The loaded word is used as an address base after intervening calls. The function writes zero at loaded value plus 0x24 and reads another word at loaded value plus 0x74 for a dependency argument. No null, range, or ownership check is visible.

Later, a displayed two-word result supplies a high half used to select a four-times-result address plus 0x14. An earlier result shifted left by 23 is stored there, then propagated to another result-derived offset-0x14 word.

Selector-mediated writes through the loaded base carry a result shifted left by two and, later, its masked upper portion. Further selector clears and call groups follow.

Two later calls receive the address of the stack-associated storage containing the copied third argument. Additional result-derived word stores occur between and after those calls. Dependencies may modify that storage; the function’s visible copy does not establish a preservation contract.

### Identified dependency and captured global value

F-de87e5a99b91 is called once with three equal displayed 32-bit arguments. Their common value derives from a retained 30-bit-masked result: shift right by 26, left by ten, then right by seven. The value is a multiple of eight from zero through 120.

Its return value is not explicitly consumed. Its side effects remain unknown.

After further calls, a displayed two-word result supplies a low half stored at the common argument value plus 0x74. The high half shifted left by three supplies later call arguments. The saved low half is subsequently copied to four times another result plus 0x74.

Another result is masked to 30 bits. The masked value shifted right by five is stored at sixteen times the **unmasked** result plus 0x14, then copied to a later four-times-result location plus 0x14. The masked value shifted right by six supplies another selector base.

Later, the global associated with absolute address 0x3C is converted to unsigned 32 bits and captured. That converted value is written twice as a word to the same retained destination, with calls between the stores. The destination derives from the earlier saved low result half shifted right by seven, multiplied by four, then increased by 0x14.

The second store reuses the captured converted value. The representation does not show a second global access or establish the width of the original global access.

### Final word transformations and direct byte write

The remaining pre-loop phase includes word stores at result-scaled offset-0x14 locations, explicit word captures, and repeated writes separated by dependencies.

One captured word supplies shifts by eight and sixteen, scaled destinations, and later payloads. Its upper 16 bits are retained; shifting those right by eight yields the original word’s upper byte. A secondary result register from an indirect call also supplies a word address scaled by 0x4000000 and a payload scaled by 0x1000000. The secondary-result interface is unresolved.

Near the end of this phase, selector-mediated writes carry a result shifted left by two and then that result’s masked upper portion. A later call result then supplies a **direct** byte write:

- The payload is the low byte of that later result shifted left by two.
- The destination is 0x1C plus the retained upper byte of the earlier captured word shifted right by seven.

Because the retained value is an unsigned byte, this destination is exactly 0x1C or 0x1D. It requires no selector read.

Ordering is significant: this direct byte store occurs first, followed immediately by a selector read and selector-mediated zero-byte store. Only then do the following dependencies execute. Further calls and selector clears precede loop entry.

### Terminal loop

A final pre-loop result is masked to 30 bits and shifted right by 25, producing a value from zero through 31. Twice that value is passed to a dependency; another call supplies the first iteration’s companion argument.

Each iteration performs call groups, a selector-mediated zero-byte write, further calls, and updates derived from a final result.

The next iteration uses:

- That final result shifted left by two as one argument.
- That final result shifted left by 26, retained at 32 bits, as the quantity subsequently shifted right by eight.

The first iteration’s right-shift-by-eight argument is zero because its entering value is at most 31. Later iterations do not share that bound: their corresponding argument can range from zero through 0x00FC0000 in steps of 0x00040000.

The selector base used for loop clearing remains derived from the earlier retained pre-loop result shifted left by two and multiplied by 0x400. Each iteration rereads the selector. No visible condition exits the loop.

## Side effects

Direct effects include byte and word writes to incoming-state-derived, argument-derived, result-derived, and absolute addresses. Accesses may alias, including direct low-address writes and selector destinations.

Repeated clears and repeated same-value stores are retained observable actions. Calls intervene, and the memory’s volatility, device semantics, atomicity, and synchronization properties are unknown.

No explicit allocation or release operation is identifiable. Passing numeric values or a stack-associated address does not establish ownership transfer, borrowing duration, pointer non-retention, or preservation of globals. Dependencies may have additional memory or resource effects.

Failure may occur after partial mutation. No transactional guarantee or restoration requirement is visible.

## Dependencies

- **F-de87e5a99b91:** One visible call with three equal 32-bit arguments, each a multiple of eight from zero through 120. No explicit use of its return value. Memory effects, ownership effects, failure behavior, and termination are unresolved.
- **Unresolved dependencies — documented_only:** Numerous indirect calls and one fixed-target call lack supplied opaque identities. Their stable identities, complete signatures, hidden inputs, result conventions, and preservation rules are unknown.

Executable-reference construction does not establish that similarly shaped call sites invoke identical functions. Displayed empty argument lists also do not prove an absence of machine-level inputs.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Equivalent argument-derived bases.** Third arguments 0x00000001 and 0x00000801 both produce multiplied base 0x00200000 and region base 0x00010000. The full values copied into stack-associated storage differ, so whole-function equivalence does not follow.

2. **Selector refresh.** A selector value of 0x20 directs a byte store to 0x31. If a dependency changes the selector to 0x40, a later occurrence writes at 0x51 rather than reusing 0x31.

3. **Branch boundary.** A two-word result with low half 0x40000000 takes the zero-low-30-bits case. Low half 0x40000001 takes the nonzero case, regardless of the high half.

4. **Direct-write boundary.** If the earlier captured word’s upper byte is 0x7F, the late direct byte destination is 0x1C. If it is 0x80, the destination is 0x1D. A later call result of 0x123456AB supplies byte payload 0xAC. The direct store precedes the adjacent selector-mediated clear and following calls.

5. **Captured global conversion.** If conversion of the global associated with 0x3C yields 0x89ABCDEF, both later word stores use 0x89ABCDEF even if a dependency changes the global between them. This example imposes no underlying global access width.

6. **Equal dependency arguments.** If the relevant masked value shifted right by 26 equals 15, F-de87e5a99b91 receives 120 in all three displayed positions.

7. **Loop transition.** The first iteration’s right-shift-by-eight argument is zero. If an iteration’s final result has low six bits equal to 0x3F, the next iteration’s corresponding argument is 0x00FC0000.

8. **Partial failure and completion.** A later fault does not require reversal of earlier stores. If all accesses succeed and all dependencies return, the visible body continues through the terminal loop rather than returning normally.

## Uncertainties

- **documented_only — executable fidelity:** Invalid-instruction and removed-region warnings limit confidence in recovered control flow.
- **documented_only — ABI:** Hidden incoming state, secondary-register results, and incomplete signatures prevent a complete callable-interface contract.
- **documented_only — memory model:** Byte order, alignment, permissions, aliasing layout, and address-space behavior are unresolved.
- **documented_only — global access:** The converted value associated with 0x3C is unsigned 32-bit; the global’s storage and access widths are unknown.
- **documented_only — dependencies:** Global preservation, ownership, pointer retention, resource release, failures, and nonlocal exits are unknown.
- **Inferred intent:** Repeated scaling and fixed offsets suggest structured state manipulation, but establish no particular subsystem or data structure.
- **Not established:** Safe ordinary-memory execution, zero-address handling, reentrancy, concurrency safety, or eventual completion.

## Evidence

The supplied static representation establishes the described explicit access widths, arithmetic dataflow, ordering, conditional selection, identified dependency call, and terminal loop, subject to representation fidelity.

The base-equivalence example follows from 32-bit multiplication retaining only the third argument’s low 11 bits. The late direct-write destination follows from the retained upper byte of an earlier captured word, not from a selector read. The global-related stores demonstrably reuse one captured unsigned-32-bit conversion; the missing declaration leaves its original access width unresolved.

Comments, apparent names, and the prior draft are not treated as authoritative explanations of purpose. No runtime tests have been performed.
