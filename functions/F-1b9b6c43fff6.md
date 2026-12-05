<!-- Trusted provenance: F-1b9b6c43fff6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1b9b6c43fff6

## Purpose

The established behavior is an ordered sequence of indirect dependency calls, 32-bit word accesses, byte accesses, and computations that select further addresses. The function records its fourth argument through its first argument, performs several word- and byte-update phases, and, if execution reaches its final region, repeats indefinitely.

No application-level purpose is established. The offsets and shifts suggest manipulation of structured or packed state, but object construction, device configuration, serialization, and resource management remain inferred intent rather than contractual semantics.

This specification distinguishes:

- **Established static evidence:** operations, widths, data dependencies, and ordering represented in the supplied material.
- **Inferred intent:** possible explanations that do not replace those operations.
- **documented_only:** behavior not resolved by the supplied material.

No runtime tests have been performed.

## Interface

### Explicit inputs

The interface exposes four argument positions.

| Position | Width | Established use |
|---|---:|---|
| First | 32 bits | Address-like base for a word store at offset `0x24` and a subsequent word read at offset `0x74`. |
| Second | 32 bits | No explicit use appears in the represented body. |
| Third | 32 bits | Shifted left by two for the first indirect call. |
| Fourth | 32 bits | Shifted left by 25 for the first call; stored unchanged through the first argument; used in later address and value calculations. |

The unused second position is not evidence that indirect dependencies cannot observe its incoming machine-register contents.

### Implicit inputs

Execution also depends on an incoming return-link value, an incoming overflow condition, indirect-call results, additional result-register contents, an external global word, and memory at computed addresses.

The four explicit arguments therefore do not independently determine the observable behavior.

### Outputs and termination

No explicit return value or normal return is represented. Outputs consist of memory writes and dependency interactions.

The final loop has no exit condition. Earlier memory faults, nonreturning dependencies, or continued execution of the overflow-controlled loop can prevent entry into it.

### Memory layout and preconditions

The established access widths are:

| Access form | Width |
|---|---:|
| Base plus `0x24` | 32-bit store |
| Base plus `0x74` | 32-bit read |
| Computed base plus `0x14` | 32-bit read or store |
| Computed base plus `1` | Byte read; also direct byte stores late in the final loop |
| Computed base plus `0x11` | Byte store |

These offsets do not establish complete object layouts.

Byte selectors are zero-extended. A selector-directed store targets the selector’s numerical value plus `0x11`, giving addresses from `0x11` through `0x110`. These are literal addresses, not implicitly offsets within an argument-associated buffer.

Successful execution requires usable call targets and accessible memory for every reached access. No explicit null, bounds, alignment, or mapping checks appear. Endianness, alignment restrictions, address-space mappings, and fault behavior are **documented_only**.

## Behavior

### Width and arithmetic rules

The represented word computations use 32-bit quantities. This contract describes shifts, scaling, and address additions by their retained low 32 bits, rather than treating the representation as portable signed-language arithmetic. Left shifts and multiplication may discard high bits.

Right shifts of the explicitly unsigned packed values are logical. A byte store retains only the low eight bits of its payload.

Some dependencies expose a 64-bit result whose low and high 32-bit halves are consumed separately. This establishes two-word data consumption, not necessarily a semantic 64-bit integer return.

### Entry and argument-associated accesses

The first action is an indirect call whose target depends on the incoming return-link value. Its explicit operands are the fourth argument shifted left by 25 and the third argument shifted left by two.

Four additional indirect calls occur before the first argument-associated write. The function then:

- Stores the unchanged fourth argument as a word at the first argument plus `0x24`.
- Reads a word at the first argument plus `0x74`.
- Passes the read word to the next dependency.

The store precedes the read. Any earlier dependency mutation of the read location affects the operand passed onward.

### Early word-update phases

After four more calls, a two-word dependency result supplies a low word and a high word. The function stores the high word shifted left by 11 at an address formed from 16 times the low word plus `0x14`. Four times the low word is then passed onward.

Further phases use ordinary and additional result-register values to form word addresses by scaling with four, 16, `0x1000`, or `0x4000`. Their contents include retained shifted arguments and shifted dependency results.

One additional result-register value produces both:

- A word store of that value multiplied by `0x1000`, at that value multiplied by `0x4000` plus `0x14`.
- A following word read at the `0x1000`-scaled address plus `0x14`, whose value is shifted and retained.

Later, the fourth argument shifted left by 25 is stored through another additional-register-derived address. The two additional-register observations must not be assumed equal.

Several subsequent phases perform an initial store of four times a dependency result at 16 times that result plus `0x14`. After intervening calls, they overwrite the same address with a different retained value. These later values include shifts by four, six, and seven, and a value retained from the earlier word read.

Some calls receive word values read at four times a dependency result plus `0x14`, then shifted left by one. Those reads occur after the preceding stores, not against an entry-time memory snapshot. Intermediate stores, repeated writes, and calls remain observable even when a later write replaces their contents.

### Selector-directed byte updates

The first selector read uses the fourth argument multiplied by `0x02000000`, plus one. The selected destination receives the low byte of four times a dependency result.

Subsequent phases select destinations through other computed byte addresses and store payloads derived from:

- A retained result masked with `0x3fffffff`, then shifted right by 20.
- Zero.
- A captured selector masked with `0x7f`, shifted left by three, and narrowed to a byte.
- A retained result masked with `0x003fffff`, then shifted right by 12.

One selector base is explicitly zero. This establishes a byte read at address `1`; it must not be reinterpreted as argument-relative.

Selector reads separated by calls remain separate observations. A later read may select a different destination even when its address expression is unchanged.

### Fixed arithmetic and conditional state

The fixed computations produce these low-32-bit values:

| Role | Value |
|---|---:|
| Fixed selector base | `0x0b196000` |
| Initial alternate state word | `0x632c0000` |
| Fixed packed word | `0x32c00000` |
| Later record-like base | `0x2c000000` |

A byte selected through the fixed selector base receives `0x2c`. Later calls and selector rereads precede a selected zero store.

A dependency result shifted left by two controls the first selection:

- Zero retains state `0x632c0000` and an auxiliary word of zero.
- Nonzero replaces the state with that shifted result and sets the auxiliary word to `0xb0000000`.

The auxiliary word later supplies a selected byte by shifting right by 22 and narrowing. The resulting byte is respectively `0x00` or `0xc0`.

A second dependency result, also multiplied by four, controls an additional block. On its nonzero path, the function replaces the selected state, performs two dependency-addressed word stores with intervening calls, and obtains a two-word result. On its zero path, those stores and calls are skipped and the two-word value remains zero.

The following call consumes both words. Its target also depends on which path executed; the paths are not interchangeable merely because their eventual data might coincide.

### Later record-like accesses

At base `0x2c000000`, a word zero is stored at offset `0x24`, followed by a word read at offset `0x74`. The zero results from the fixed arithmetic, not a general initialization rule.

The read word is retained across seven calls and then used as another base. The selected state is stored at that base plus `0x24`; a word is read at that base plus `0x74` and passed onward.

The shared offsets suggest a record relationship, but neither a common type nor ownership transfer is established.

Further word phases include repeated stores to the same address with calls between them, stores at 64-times-result-derived addresses, and stores that propagate four-times-result values through other dependency-derived locations.

### Two-stage word read before the overflow-controlled loop

This phase has a specific intervening sequence:

1. A dependency result determines a four-times-result base. The function stores that scaled value at 16 times the result plus `0x14`, then captures a word from the four-times-result base plus `0x14`.
2. **Five indirect calls execute after that first word is captured.**
3. The last call’s result determines a destination at four times that result plus `0x14`. A word store writes the earlier four-times-result value there.
4. Only then does the function read the second word, at the captured first word logically shifted right by 22, plus `0x14`.

The second address uses the captured first word, not a reread of its original location. Its contents are nevertheless observed after all five calls and the intervening store. Those operations can change the second read’s contents, including when the store aliases its address.

Five further calls precede a selector-directed byte store of the second word’s low byte. Additional calls then lead into the overflow-controlled loop, using the second word shifted right by 22 as its initial byte payload.

### Overflow-controlled loop

The body executes at least once. Each iteration performs calls, reads a selector byte, and retains that selector while writing the current byte payload at its value plus `0x11`.

More calls precede two further selector rereads and selected zero stores. A final group of calls obtains a new word result, which is shifted left by two. The payload for any following iteration is set to zero.

The represented continuation condition tests the incoming overflow condition. No explicit update to it appears:

- Clear: the loop exits after its first iteration.
- Set and unchanged: the loop repeats indefinitely.

Whether executable condition-state behavior differs from this representation is **documented_only**.

On exit, the latest shifted result is stored at the retained selector multiplied by `0x1000`, plus `0x14`. This uses the selector captured earlier in the last iteration, not necessarily either later reread.

### External-global snapshot and final-loop entry

After that store, the function reads the external global word **once** and retains its value as the final loop’s initial packed accumulator.

Seven indirect calls occur between this global read and final-loop entry. These calls may change the global’s memory, but no further read of that global is represented. The first iteration uses the captured value.

The last of these calls supplies a result shifted left by two. That shifted result is the final loop’s initial destination base and initial explicit operand for its opening dependency call.

The initial opening-store payload is the shifted result retained from the overflow-controlled loop.

### Final loop: opening accesses and carried state

Every iteration begins with two consecutive memory operations, with no represented call between them:

- A word store writes the carried payload at the carried destination base plus `0x14`.
- A word read replaces the accumulator, using its previous value logically shifted right by 22, plus `0x14`, as the address.

The first iteration uses the captured global value for this read’s address. **Every iteration ends by assigning zero to the accumulator. Consequently, every iteration after the first performs its opening word read at address `0x14`.** Replacements of the accumulator later within an iteration do not alter this next-iteration invariant.

The destination base has a separate transition:

- First iteration: a dependency result shifted left by two.
- Subsequent iterations: a zero-extended selector byte captured near the preceding iteration’s end.

Thus, on subsequent iterations, the opening store targets an address from `0x14` through `0x113` and precedes the read at `0x14`.

If the retained selector is zero, the opening store and read address the same word. Absent external modification or unusual memory semantics, the store directly supplies the word read. Nonzero selectors can also create partial overlap; its byte-level effect depends on endianness and access semantics.

The carried payload is separately replaced at iteration end by a retained dependency result shifted left by two. The following opening call’s operand is another retained four-times-result value; it must not be conflated with the byte-derived destination.

### Final loop: remaining effects

After its opening accesses, each iteration:

- Obtains dependency results and writes a selected byte from the opening read’s upper ten bits.
- Rereads selector memory for a zero store.
- Propagates shifted results through multiple word stores at scaled addresses plus `0x14`.
- Performs further selected byte stores from masked packed fields, with calls and selector rereads between them.
- Produces additional shifted word values and propagates them through dependency-addressed stores.
- Clears two direct byte locations, first at a computed base plus `0x11`, then at that base plus one.
- Repeats that ordered pair after intervening calls.
- Performs a word store followed by another indirect word read, whose address uses a masked dependency result shifted right by 20, plus `0x14`.
- Performs a later zero word store and further selector-directed byte writes.

The direct-clear base is a dependency result multiplied by `0x40000000`; its possible retained values are `0`, `0x40000000`, `0x80000000`, and `0xc0000000`.

Near iteration end, the function rereads a selector at that base plus one, retains its zero-extended value for the next opening destination, and performs a selected byte store. Five calls follow that capture before the accumulator is set to zero and the next iteration begins. Dependency mutations during those calls do not replace the already captured selector.

## Side effects

Writes may reach argument-associated memory, dependency-derived addresses, fixed addresses, and low numerical addresses. Aliasing can connect otherwise distinct phases.

No allocation, release, reference counting, locking, transaction, rollback, or error-reporting operation is explicitly identifiable in the visible body. Dependencies may perform such operations; their contracts are unknown.

No ownership transfer, release obligation, global preservation, atomicity, or concurrency guarantee is established. A fault or nonreturning call can leave preceding writes visible. No recovery path is represented.

## Dependencies

**F-000000000001** labels the unresolved indirect-dependency family. It is an opaque discussion identity, not evidence that all call sites reach one function.

The family includes incoming-link-derived targets and targets computed from retained execution-position values with several displacements. Calls expose zero through four explicit operands. Results are consumed as words, two-word values, or additional result-register contents.

Actual identities, complete interfaces, calling convention details, memory ownership, global mutation, termination, and error behavior are **documented_only**. An unused explicit result does not make a call removable.

## Acceptance examples

These are conditional static cases, not executed tests.

### Argument-width distinction

With fourth argument `0x00000080`, the initial left-shift-by-25 operand retains zero. The later word store through the first argument still writes `0x00000080`.

### Byte selection and narrowing

A selector of `0xff` directs a byte store to `0x110`. A payload of `0x1234` writes only `0x34`.

If a dependency changes a selector from `0x02` to `0x03` between reads, the corresponding destinations change from `0x13` to `0x14`.

### Conditional selection boundary

An unshifted dependency result of `0x40000000` becomes zero after a 32-bit left shift by two and follows the zero branch. For the first selection, the auxiliary-derived byte is `0x00`, not `0xc0`.

### Intervening store in the two-stage read

Suppose the captured first word is `0x01000000`. The second read’s address is `0x18`.

If the fifth intervening call returns `1`, the following word store also targets `0x18`. That store supplies the second read’s word, absent external modification or unusual memory semantics. Reading before the calls or before the store would violate the established ordering.

### Global snapshot and accumulator reset

Suppose the captured external-global word is `0x01000000`. The first iteration’s opening word read targets `0x18`, even if an intervening dependency changes the global.

If execution reaches another iteration, its opening word read targets `0x14`, regardless of the global’s current value or accumulator replacements within the previous iteration.

### Loop-carried destination alias

Suppose an iteration retains selector zero near its end and carries payload `0x12345678` into the next iteration. The next opening store writes that word at `0x14`; the immediately following opening read reads it there under ordinary stable-memory semantics.

With retained selector `0x04`, the opening store instead targets `0x18`, while the opening read remains at `0x14`.

### Termination

If the overflow-controlled loop exits and subsequent dependencies return, execution enters the unconditional final loop. A normal return after any finite number of final-loop iterations is not represented.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and complete data structures.
- Actual dependency identities and full interfaces.
- Whether represented register and control-flow relationships match executable behavior.
- Whether the incoming overflow condition remains invariant in execution.
- Endianness, alignment, mappings, and fault semantics.
- External-global storage interpretation, including overlapping representations.
- Dependency ownership, synchronization, global effects, and failure behavior.

These unknowns do not erase the established snapshot timing, intervening calls and stores, repeated selector reads, accumulator reset, or loop-carried destination transition.

## Evidence

This contract is based solely on static inspection of the supplied restricted representation. Prior prose and reviewer feedback are not independent behavioral evidence.

The representation directly establishes the access widths, entry ordering, conditional blocks, two-stage read with five intervening calls and a store, single external-global read before seven calls, final-loop opening store/read order, byte-derived destination carry, and end-of-iteration accumulator reset.

Arithmetic constants and examples are derived under the stated low-32-bit interpretation. Warnings concerning omitted unreachable material and overlapping global representations limit conclusions about executable completeness and storage identity.

No dependency bodies, memory map, execution trace, or runtime test results were available. No provenance hash is asserted here.
