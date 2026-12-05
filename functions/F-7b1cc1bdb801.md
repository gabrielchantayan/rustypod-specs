<!-- Trusted provenance: F-7b1cc1bdb801; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7b1cc1bdb801

## Purpose

F-7b1cc1bdb801 performs an ordered sequence of indirect calls, 32-bit memory accesses, byte accesses, and data-dependent address calculations. The visible control flow contains a final unconditional repeating region with no normal return if reached. Reachability is not established: earlier dependencies may not return, memory accesses may fail, and an earlier overflow-conditioned loop may never exit.

The supplied static representation does not establish an application-level purpose. Recurring offsets and scaled addresses do not establish initialization, allocation, encoding, rendering, or destruction.

This contract distinguishes:

- **Established static evidence:** represented accesses, call arguments, saved-value relationships, branches, and control-flow structure.
- **Inferred machine interpretation:** numeric consequences of treating word arithmetic and addresses as 32-bit bit patterns.
- **documented_only:** behavior not resolved by the supplied material, including dependency semantics, hidden entry state, and memory validity.

Observable behavior is the ordered execution prefix actually reached, not a returned success result.

## Interface

### Explicit inputs

The represented interface has four argument positions:

| Position | Width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit use in the visible body. |
| Second | 32 bits | Supplied to the first indirect call; multiplied by 256 for an early write address. |
| Third | 32 bits | Used in call arguments, including fourfold scaling; stored unchanged at a derived base plus 0x24. |
| Fourth | 32 bits | Doubled and scaled by 2²⁵; also stored unchanged at a loaded base plus 0x24. |

The first argument’s apparent non-use does not prove that its incoming machine representation is unobservable to dependencies.

### Hidden entry state

Execution additionally requires state not initialized by the four explicit arguments:

- An incoming base and incoming word payload for the first store.
- An incoming link-related value used to derive the first call target.
- Secondary machine-result state consumed after call sequences.
- An overflow-condition value controlling a later loop.
- A global word read only after that loop exits.

Their calling convention, provenance, and validity are **documented_only**.

### Results and execution preconditions

The represented interface returns no value, and no normal return is visible. There is no established status code, completion flag, or error object.

For execution to advance through a particular prefix, every reached call must permit continuation, its target must be executable, and each reached memory access must be supported by the environment. These are conditional execution requirements, not checks performed by this function.

No ownership transfer, allocation, retention, release, or borrowing rule is established.

### Widths and layout conventions

A **word** is 32 bits. Byte accesses are eight bits. Some call results are represented as a 64-bit quantity whose lower and upper 32-bit components are consumed separately.

Recurring layouts are:

- Word accesses at a computed base plus 0x14.
- Word stores at a computed base plus 0x24.
- Word reads at the same saved base plus 0x74.
- Byte-selector reads at a computed base plus one.
- Byte stores at the zero-extended selector plus 0x11.

These patterns do not establish object types or valid object boundaries.

Numeric examples below use a conditional 32-bit machine interpretation: multiplication, left shifts, and address additions retain the low 32 bits. The representation includes signed operations for which portable source-language rules do not independently guarantee this behavior. Unsigned right shifts discard low bits without sign extension. Byte stores retain only the low eight bits.

Endianness, alignment requirements, address-space mapping, and access-fault behavior remain **documented_only**.

## Behavior

### Entry and initial word updates

The first observable memory operation stores the incoming word payload at the incoming base plus 0x14, before any represented call.

The first indirect call receives the second explicit argument. Its target is derived from incoming link-related state. Four further indirect calls follow before the early argument-derived store. Later targets are generally formed from embedded anchors and fixed displacements; they must not be treated as one common dependency.

The initial word-update progression is:

1. Store twice the fourth argument at 256 times the second argument plus 0x14.
2. After another call sequence, use its result as a selector; store four times that selector at 16 times the selector plus 0x14.
3. Following a call sequence initiated with four times the third argument, overwrite that same selected destination with twice the fourth argument.
4. After further calls, obtain another selector and store its fourfold value at its 16-fold address plus 0x14.
5. Save that fourfold value. Following intervening calls, store it at its own numeric value plus 0x14.

The last address is based on the saved fourfold value, not on the earlier 16-fold destination. Intermediate writes remain observable because calls and possible aliasing intervene.

A secondary result then supplies a base multiplied by 2048. The function stores the third argument at that base plus 0x24 and subsequently reads a word at that base plus 0x74.

After calls initiated with the fourth argument scaled by 2²⁵ and the third argument scaled by four, it stores the fourth argument at the previously loaded word plus 0x24. It then reads a word at that saved address plus 0x74 and passes the read value into another call sequence.

The saved address is reused across calls without an intervening reload from the original field.

### Paired results and distinct scaled addresses

A paired call result supplies a lower-word selector and an upper-word payload. The function stores the upper word scaled by 2048 at 16 times the lower word plus 0x14. Four times the lower word is saved and, after further calls, stored at four times another call result plus 0x14.

Another secondary result determines two distinct address families:

- A destination at 16,384 times the secondary result plus 0x14.
- A source at 4096 times that result plus 0x14.

The function first stores the 4096-scaled value at the destination, then reads the source and doubles the loaded word. Following intervening calls, the destination is overwritten with the fourth argument scaled by 2²⁵.

The following word-update region repeatedly:

- Stores fourfold selectors at their 16-fold addresses plus 0x14.
- Reads words from fourfold addresses plus 0x14 and doubles them for call arguments.
- Overwrites previously selected 16-fold destinations after call sequences.
- Supplies shifted selectors, saved values, and paired-result components to dependencies.

Visible shifts include factors of 16, 64, 128, 4096, and 2²⁹. Some calls receive the same value in multiple argument positions. Argument multiplicity and order are observable; repeated arguments must not be deduplicated.

A store through a 16-fold address does not replace a read through a fourfold address. Their possible equality or overlap depends on actual values and address arithmetic.

### Byte-selector region

The middle region introduces indirect byte destinations. Each such operation first reads a byte from a derived address plus one, zero-extends it, adds 0x11, and stores one byte at the resulting numeric address.

These destinations range from 0x11 through 0x110 inclusive. They are not established as fields relative to the selector-source base.

In order, the region includes byte payloads derived from:

- A fourfold call result.
- A word masked with 0x3fffffff and shifted right by 20.
- Zero.
- A saved byte selector masked with 0x7f and shifted left by three.
- Zero again, through a fresh selector read.
- A word masked with 0x3fffff and shifted right by 12.
- Further zero and masked-value stores around intervening calls.

Only eight payload bits are written. Either mask-and-right-shift expression can produce ten significant bits before byte truncation.

Selector reads are repeated, including when their source address is unchanged. Calls and preceding writes can affect later selectors; no stability is established.

Under the conditional 32-bit interpretation, constant-derived calculations in this region establish:

- A selector-source address of numeric one.
- A saved word of 0x32c00000.
- A later 16-fold base of 0x2c000000.
- Zero after the relevant subsequent 4096-fold scalings.

These are arithmetic consequences, not evidence that the addresses are mapped or safe.

### Two scaled-zero decisions

The first explicit decision tests a call result after fourfold scaling. If the scaled word is nonzero, it replaces a saved word and enables another shifted value. If zero, the saved word is retained and the other value remains zero.

This is not necessarily a test of whether the original call result was zero. Under 32-bit arithmetic, every original result with its low 30 bits clear scales to zero.

A later decision tests another fourfold call result. When nonzero, it:

- Stores the scaled result at the original selector’s 16-fold address plus 0x14.
- Replaces the saved word with that scaled result.
- Performs additional calls.
- Stores the scaled result at a separate call-derived fourfold address plus 0x14.
- Obtains a paired result.

When zero, that entire conditional region is skipped and the pair remains zero. Both paths then call a dependency with the pair’s lower and upper words. The target of that call differs with branch history; it is not one invariant call target.

Neither decision establishes allocation success, pointer validity, or error handling.

### Later field updates and indirect traversal

After the conditional region, the function stores a previously shifted word at a saved base plus 0x24, reads a word at that base plus 0x74, and passes the loaded word alongside a call result scaled by 2²⁹.

Under the conditional 32-bit interpretation, this saved base is 0x2c000000 and the stored word is zero.

After intervening calls, the function stores the retained branch-dependent word at the loaded address plus 0x24, then reads the loaded address plus 0x74 for another call sequence.

Further operations include:

- Two stores of the same saved shifted payload at one selector-derived 16-fold destination, separated by calls.
- A store at 64 times a selector plus 0x14 containing that selector scaled by 2³⁰.
- Stores at other 16-fold and fourfold destinations.
- A word load through a saved fourfold address plus 0x14.
- A later word load at the previously loaded unsigned word shifted right by 22, plus 0x14.
- A byte-selector store containing the low byte of that second loaded word.

The right-shift-derived address is not additionally multiplied by four.

### Overflow-conditioned loop

The first visible loop is post-tested. Reaching its body establishes at least one body execution, not eventual exit.

Each body execution performs calls, reads a byte selector, stores a carried byte payload through it, performs further calls, and makes two zero-byte stores through fresh selector reads. A later call result is scaled by four and saved.

The payload is reset to zero before the continuation decision. Therefore, if another iteration occurs, its carried payload is zero rather than the initial shifted payload.

Continuation depends on the represented overflow condition. Its producer, lifetime, and interaction with calls are **documented_only**. The loop cannot safely be reduced to one iteration or declared infinite.

If it exits, the function stores the last fourfold result at 4096 times the selector saved during the final iteration plus 0x14. Only afterward does it read the global word that seeds subsequent traversal. Additional calls occur before the final unconditional loop is entered, so even exit from the first loop does not establish entry into the final one.

### Final unconditional repeating region

If reached, the final region repeats without a visible exit. Each iteration contains the following ordered phases, with indirect calls interleaved throughout:

1. Store a carried word at a carried address plus 0x14, then read a word at the carried unsigned traversal state shifted right by 22, plus 0x14.
2. Obtain a paired result, scale its lower word by four, and write a shifted byte from the loaded traversal word through a freshly read selector.
3. Perform further calls, write zero through a fresh selector, and call a dependency with two identical scaled arguments.
4. Store a new fourfold result at a 4096-scaled address plus 0x14, then store it through another call-derived fourfold address.
5. Obtain another pair and write a masked, shifted byte through a selector read from a 16,384-scaled address plus one.
6. Make further calls and selector-based zero stores. Later stores use another 4096-scaled destination and another call-derived fourfold destination.
7. Write another masked byte, clear through a fresh selector, and perform further 4096-scaled and fourfold word stores.
8. Perform additional 16-fold and fourfold word updates, including calls with three identical arguments.
9. Clear a byte at a computed base plus 0x11, then clear the byte at that base plus one. Repeat that ordered pair after intervening calls.
10. Store another word through a 16-fold address, perform a masked-state-derived word read, and later store zero through a call-derived fourfold address.
11. Perform final selector-based byte writes, save the last freshly read selector as the next iteration’s carried address, reset traversal state to zero, update the carried word, and continue.

The direct-clear base is a call result scaled by 2³⁰. Under 32-bit truncation, only that result’s lowest two bits determine the base. These direct clears do not themselves read a selector.

State changes across iterations. In particular:

- The first iteration’s traversal read uses the previously read global seed.
- Every later iteration begins with traversal state zero, so its initial traversal read targets 0x14.
- The next iteration’s opening store uses the saved eight-bit selector plus 0x14, not necessarily a fourfold call-derived address.
- Selector-source state also changes during execution; the loop is not a replay from its original inputs.

## Side effects

Established effects are ordered word and byte reads, word and byte writes, indirect calls, and potentially unbounded execution.

There is no visible validation, transactional boundary, rollback, or cleanup path. If execution stops at a fault or non-returning dependency, preceding writes need not be undone. Fault delivery and external interruption behavior are **documented_only**.

Aliasing is unrestricted by the evidence. Byte destinations may overlap word storage, selector sources, or dependency-visible state. Consequently:

- Repeated reads cannot be replaced with assumed cached values.
- Stores cannot be discarded merely because their payloads repeat.
- Saved addresses cannot be assumed valid after calls.
- Calls cannot be assumed to preserve memory, globals, or resource ownership.

The representation establishes neither synchronization nor an atomic snapshot of the accessed state.

## Dependencies

Only F-7b1cc1bdb801 has a supplied opaque function identity. No opaque identities or behavioral contracts are provided for its indirect callees. Their identities remain **documented_only**; no substitute dependency IDs or semantic roles are invented here.

The visible call interface includes:

- Zero through four explicit arguments.
- Word results and paired word results.
- Secondary result state used outside the nominal primary result.
- Scaled inputs, loaded words, zero, duplicated arguments, and paired-result components.
- Targets derived from incoming state or embedded anchors with multiple fixed displacements.
- At least one subsequent target determined by branch history.

A call with no explicit arguments is not established as independent of machine or global state. No dependency is established as pure, terminating, memory-preserving, allocating, releasing, or ownership-transferring.

## Acceptance examples

These are conditional static examples, not executed tests. Each assumes execution reaches the stated operation and that required accesses and dependency continuations are available.

1. **Entry ordering.** The incoming payload is written at the incoming base plus 0x14 before the first indirect call.

2. **Argument-derived store.** With second argument 3 and fourth argument 5, the early argument-derived store targets 0x314 and writes word value 10.

3. **Scaled-zero decision.** Under 32-bit arithmetic, a tested result of 0x40000000 becomes zero after fourfold scaling. The corresponding zero path is selected despite the original result being nonzero.

4. **Byte truncation.** Masking 0x3fffffff with 0x3fffffff and shifting right by 20 produces 0x3ff. Its byte store writes 0xff.

5. **Fresh selectors.** A selector of 2 chooses destination 0x13. If an intervening effect changes the source byte to 9, a later fresh read chooses 0x1a.

6. **Post-tested loop.** Reaching the overflow-conditioned loop executes its body once even when the first continuation decision exits. Further iterations, if any, use zero for the reset payload.

7. **Conditional reachability.** A non-returning earlier dependency or a perpetually continuing overflow-conditioned loop prevents the final unconditional region from being reached. Neither case contradicts the visible structure.

8. **Cross-iteration traversal.** If a complete final-loop iteration finishes, the next iteration’s opening traversal read targets 0x14 because the carried traversal state was reset to zero.

9. **No normal completion after final-loop entry.** If every subsequent dependency returns and all accesses permit continuation, the final unconditional loop continues rather than returning normally.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and argument meanings.
- Complete calling convention and hidden-state requirements.
- Dependency identities, signatures, effects, and termination.
- Memory validity, especially at low numeric addresses.
- Endianness, alignment, fault handling, concurrency, and device-memory behavior.
- Overflow-condition provenance and the first loop’s iteration count.
- Ownership and lifetime of addressed storage.
- Whether represented paired results are genuine two-word dependency interfaces.
- Whether the supplied static recovery preserves every actual operation and control-flow boundary.

Structural presence does not establish reachability. No evidence resolves whether any particular execution reaches either loop, exits the first loop, or enters the final region.

## Evidence

The supplied static representation establishes four explicit argument positions, hidden incoming state, byte and word accesses, repeated offsets 0x14, 0x24, and 0x74, power-of-two address scaling, indirect calls, two scaled-zero decisions, an overflow-conditioned post-tested loop, a later global-word read, and a final unconditional loop.

The numeric consequences stated here are conditional on the 32-bit machine interpretation. They do not establish valid addresses, portable signed-arithmetic semantics, dependency behavior, or application intent.

No runtime tests, execution traces, memory observations, or independent implementation inspection have been performed.
