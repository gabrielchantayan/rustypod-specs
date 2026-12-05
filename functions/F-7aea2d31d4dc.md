<!-- Trusted provenance: F-7aea2d31d4dc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7aea2d31d4dc

## Purpose

F-7aea2d31d4dc performs an ordered sequence of indirect calls, 32-bit memory transfers, selector-byte reads, and byte writes. Its visible control flow ends in unconditional repetition rather than a normal return.

The supplied static representation does not establish an application-level purpose. Linked-state updates and publication of computed values describe observable operations, not proven object initialization, serialization, resource management, or protocol behavior.

Execution depends on four explicit inputs and additional machine state, including an auxiliary register word, return-address-related state, secondary dependency results, an overflow condition, and a captured global word. Indirect dependencies have unresolved contracts.

“Direct publication” below means a visible memory write performed by this function. Supplying a value to a dependency is a separate observable action and does not establish that the dependency publishes it.

## Interface

### Explicit inputs

| Position | Width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | Dependency argument, directly stored value, and operand in scaled address calculations. |
| Third | 32 bits | No explicit use in the supplied body. |
| Fourth | 32 bits | Directly stored value and operand in doubling, left shifts, and multiplication by \(2^{25}\). |

The second and fourth inputs are represented as signed integers, but their bit patterns also participate in address formation and shifted data. No valid signed-input interval is established.

The absence of explicit uses of the first and third inputs does not establish machine-level independence: dependency calling conventions and hidden inputs remain unresolved.

### Additional inputs

The body consumes:

- An incoming auxiliary 32-bit register word.
- Incoming return-address-related state that determines the first indirect destination.
- Secondary result-register contents from dependencies.
- Results represented as either one 32-bit word or a 64-bit quantity separated into low and high 32-bit components.
- An overflow condition controlling an intermediate post-tested loop.
- One global 32-bit word captured before the final loop.
- Dynamically addressed words and unsigned selector bytes.

A two-word result has no established application-level interpretation. It must not be presumed to represent a pointer pair, ownership token, or conventional 64-bit numerical result.

### Outputs and completion

No explicit return value, status, output length, success indicator, or ownership token is established.

Observable behavior comprises direct memory accesses, indirect calls and their displayed arguments, dependency effects, and possible nontermination or abnormal termination.

If execution reaches the final loop and all reached calls and accesses continue completing, the function repeats indefinitely. A dependency may fail, terminate execution, or never return; those behaviors are unresolved.

### Preconditions

Progress along a particular path requires accessible reached memory locations, executable reached destinations, compatible address and alignment semantics, and dependencies that return when subsequent operations are expected.

No visible validation establishes these conditions. In particular, zero inputs do not make execution safe: multiple address calculations produce small absolute addresses.

## Behavior

### Widths, arithmetic, and access layouts

Visible memory accesses transfer either one byte or four bytes. Selector reads are unsigned, yielding values from 0 through 255.

Conditional numerical examples use 32-bit bit-pattern arithmetic: multiplication and left shifts retain the low 32 bits. This is an explicit model for those examples, not a claim that overflowing signed expressions have portable source-language semantics.

Unsigned right shifts insert zeros. Byte writes retain only the low eight bits of their supplied values.

Recurring layouts include:

| Access | Established layout |
|---|---|
| Scaled word transfer | Four bytes at 20 beyond a computed or scaled component. |
| State publication | Four bytes at displacement 36 from a computed base. |
| Linked lookup | Four bytes at displacement 116 from a computed base. |
| Selector read | One byte at displacement 1 from a computed base. |
| Selector-mediated publication | One byte at absolute address 17 plus an unsigned selector. |
| Direct byte publication | One byte at displacement 17 or 1 from a computed base, without selector indirection. |

Visible scaling factors include 4, 16, 64, 256, 2,048, 4,096, and 16,384. Larger shifts and multipliers also contribute to addresses and data.

These layouts do not establish record types or an additional table base. A selector-mediated destination is literally within addresses 17 through 272.

### Initial effects and early word transfers

The first visible effect is a four-byte write of the incoming auxiliary register word at address 20 plus four times the second input. No call or validation precedes this write.

The first indirect call receives the second input. Its destination depends on incoming return-address-related state. Further calls occur before the function directly stores twice the fourth input at address 20 plus 256 times the second input.

These are distinct destination calculations, not two names for one presumed field.

The following phases interleave calls, word reads, and direct word writes. Directly stored values include:

- Four times a dependency result.
- Twice the fourth input.
- The fourth input scaled by \(2^{25}\).
- A paired result’s high 32-bit component shifted left by 11.
- Dependency-derived values shifted left by 4, 6, or 7.
- A secondary result word scaled by 4,096.
- Values obtained from earlier word reads and subsequently shifted.

Some destinations receive multiple writes separated by calls. For example, a location addressed using sixteen times a result first receives four times that result and later receives an input-derived value or a differently shifted value. Both writes remain observable. An intervening dependency may inspect or modify the location.

The paired-result operations require a specific distinction:

- In one early operation, the function directly stores the high component shifted left by 11 at address 20 plus sixteen times the low component.
- In a separate later operation, the high component shifted left by 12 is the fourth displayed argument to an indirect call. The other displayed arguments are the low component shifted left by 7, that same shifted value again, and the low component shifted left by 29.
- That latter operation does **not** visibly store the high component shifted left by 12. Its subsequent visible word write instead stores the retained low component shifted left by 7.

Thus, the 11-bit shift belongs in the direct-publication inventory; the 12-bit shift belongs in the dependency-argument inventory. Any memory effect of the latter argument is unresolved.

### Linked-state updates

An early linked sequence forms a base by scaling a secondary result word by 2,048. The function writes the second input at displacement 36, then reads a word at displacement 116.

After intervening calls, the captured linked word supplies the base for a write of the fourth input at displacement 36. A subsequent read at displacement 116 from that base supplies an argument to another dependency.

The first linked word is captured before the intervening calls and is not visibly refreshed. The second linked read occurs after the associated state write.

A later sequence again uses displacements 36 and 116, with bases and published values derived from preceding computation and branch selection. These accesses establish linked memory operations, not ownership, lifetime, or a particular graph structure.

### Selector-mediated byte writes

Many byte publications consist of a selector read from a computed base plus one, followed by a byte write at address 17 plus that selector.

Published byte values include:

- The low byte of four times a dependency result.
- The low byte of a value masked to 30 bits and shifted right by 20.
- The low byte of a value masked to 22 bits and shifted right by 12.
- The low byte of a selector-derived value masked to seven bits and shifted left by three.
- Other unsigned-right-shift extractions.
- Zero.

The 30-bit-mask/right-shift-20 and 22-bit-mask/right-shift-12 expressions can each produce ten bits before byte truncation. Neither is intrinsically an eight-bit extraction.

Repeated selector reads are independent observations. A selector is reread even for many zero publications; a previously captured selector does not automatically govern a later write. Dependencies between reads may alter the selector or other memory.

### Conditional state selection

Two decisions test a dependency-derived result after scaling it by four.

The first begins with an auxiliary value of zero. On its nonzero path, it replaces a retained state word and computes a replacement auxiliary value. On its zero path, the prior retained state remains and the auxiliary value stays zero.

The second begins with a zero two-word forwarded result. Its nonzero path performs additional direct word stores and calls, updates retained state, and obtains a replacement two-word result. Its zero path skips those branch-specific operations and forwards the initialized zero pair.

The subsequent forwarding destination also depends on the selected path.

Both conditions concern the scaled result, not the original result. Under wrapping 32-bit arithmetic, a nonzero original result may scale to zero. Neither decision is established as error handling, allocation failure handling, or resource release.

### Word and lookup operations before the intermediate loop

Later preparation directly publishes retained shifted values, including values shifted by 29 or 30 bits, and performs further scaled word transfers.

One preparation sequence writes a scaled result, reads a word from a related four-scaled address, then performs a second lookup at address 20 plus that word shifted right by 22. Calls separate some of these operations.

The resulting word is first published through a selector using its low byte. After further calls, it is shifted right by 22 and retained for the intermediate loop’s opening byte publication.

Repeated writes to the same calculated destination remain separate operations when calls intervene, even when their supplied values match.

### Intermediate post-tested loop

The intermediate loop executes its body before checking continuation.

Each iteration includes calls, a selector read, publication of the retained word’s low byte through that captured selector, further selector reads directing zero writes, and additional calls. Two tracked values are cleared before the continuation check, including the retained publication word.

Consequently, the opening publication may use an extracted nonzero value in the first iteration, but uses zero on any later iteration unless execution is altered outside the visible state model.

Continuation is represented as depending on an incoming overflow condition. The supplied representation does not reliably associate that condition with a particular visible arithmetic operation. Neither a fixed iteration count nor eventual exit is established.

On exit, the function stores a dependency result scaled by four at address 20 plus 4,096 times the selector captured by the final iteration’s opening selector read.

It then captures the global word. Calls occur between that capture and final-loop entry; the global is not visibly reloaded.

### Final-loop state and opening order

The final loop carries several distinct state roles:

| Role | First iteration | After a completed iteration |
|---|---|---|
| Opening store destination component | A pre-loop dependency result scaled by four. | The unsigned selector captured near the preceding iteration’s end. |
| Opening store value | The scaled result retained from intermediate-loop exit. | A later dependency result from the preceding iteration, scaled by four. |
| Opening traversal word | The captured global word. | Zero. |
| First call argument after the opening lookup | The pre-loop scaled result. | A separately updated scaled result from the preceding iteration. |
| Opening selector base | A computed base retained from before the intermediate loop. | A later dependency-derived base scaled by \(2^{30}\). |

The destination component and first-call argument initially coincide, but they are not one persistent state. A late selector capture changes the former without changing the latter. Separately, an earlier late-loop assignment updates the first-call argument for the next iteration.

Every iteration begins with:

1. A four-byte store at address 20 plus the current destination component.
2. Immediately afterward, a four-byte read at address 20 plus the current traversal word shifted right by 22.

No dependency call intervenes between these two accesses.

The first lookup therefore uses the captured global seed. Following any completed iteration, the traversal word is zero and the next opening lookup addresses 20.

On later iterations, the opening store starts at an address from 20 through 275. If the destination component is zero, the store and lookup address the same four bytes. Components one through three permit partial overlap; byte order affects the resulting word.

### Remaining final-loop effects and transitions

After the opening lookup, calls produce single-word and paired results. The function publishes the looked-up word shifted right by 22 through a selector read from the current base. After intervening calls, a fresh selector read directs a zero write.

Subsequent operations include scaled word publications, paired-result forwarding, and further selector-mediated byte writes. Some high result components are passed onward independently of low components.

The selector base changes during an iteration. Each selector read uses the base current at that point, not an invariant entry base.

A later portion directly writes zero at a computed base plus 17 and then at that base plus one. This ordered pair occurs twice, with calls between the pairs. These writes do not read a selector.

Near the end, the function:

- Updates the scaled state used as the next iteration’s first-call argument.
- Directly stores another retained value shifted left by 31.
- Reads a word at address 20 plus a 30-bit-masked value shifted right by 20.
- Obtains a later dependency result that, after scaling by four, becomes the next opening store value.
- Directly stores a zero word at a dependency-derived four-scaled destination.
- Performs further selector-mediated publications, including a four-times-result byte and a masked extraction byte.
- Captures the last selector as the next opening store destination component.

After the final calls, the traversal word is explicitly cleared. Neither the latest lookup result nor a recent publication value becomes the next opening traversal seed. The loop has no visible exit condition.

## Side effects

Memory aliasing is unrestricted by the supplied evidence. A write may affect later selectors, linked lookups, global storage, or dependency-visible memory.

Dependency calls are observation and mutation boundaries. Capturing a word before a call preserves that captured value in the visible representation, but does not establish that memory reachable through it remains valid.

No direct allocation or release is identified. Passing values to dependencies establishes neither ownership transfer nor a release obligation. Dependencies may allocate, release, mutate globals, or modify other memory; their contracts do not resolve these possibilities.

No transaction, rollback, synchronization operation, memory barrier, or atomic-access guarantee is visible. Earlier writes can remain effective when a later call does not return or an access fails.

There is no visible error status, validation-failure branch, exception handler, or recovery path. Invalid accesses and call destinations may fail according to the execution environment; the mechanism is unresolved. Reaching the final loop is not a success return.

## Dependencies

The supplied identity map resolves only **F-7aea2d31d4dc**. No resolved opaque function IDs are available for its indirect dependencies. Their identities and contracts remain **documented_only**; no invented dependency identity is assigned.

Established call properties include:

- The first destination depends on incoming return-address-related state.
- Later destinations derive from fixed or code-related values and offsets.
- Displayed calls supply between zero and four word-sized arguments.
- Results are consumed as single words, paired words, or secondary result-register contents.
- Some destinations depend on branch selection.
- Shifted values may be supplied as arguments without a corresponding direct memory write.

An empty displayed argument list does not prove that a dependency consumes no incoming registers or memory. No global-preservation, memory-preservation, allocation, ownership, or release contract is established.

In particular, supplying a high result component shifted by 12 establishes argument delivery only. Whether the receiving dependency stores, transforms, ignores, or otherwise uses that value is **documented_only**.

## Acceptance examples

These are conditional static deductions, not executed tests. All reached calls and accesses must complete. Numerical scaling examples assume the 32-bit bit-pattern model stated above.

1. **First effect.** With second input 3, the incoming auxiliary word is stored as four bytes at address 32 before any dependency call.

2. **Distinct initial destination.** With second input 3 and fourth input 5, the later input-derived publication stores 10 at address 788, not address 32.

3. **Direct high-component publication.** At the operation that stores a paired result’s high component shifted by 11, a low component of 2 and high component of 3 produce a four-byte store of 6,144 at address 52.

4. **Argument delivery is not publication.** At the separate four-argument operation, a low component of 2 and high component of 3 supply arguments 256, 256, 1,073,741,824, and 12,288. The visible later overwrite stores 256 at address 52. No direct write of 12,288 is established by this argument delivery; a dependency could have additional unresolved effects.

5. **Scaled zero condition.** A result of 0x40000000 becomes zero when multiplied by four under wrapping arithmetic, so the corresponding decision takes its zero path.

6. **Extraction truncation.** Masking 0x3FF00000 to 30 bits and shifting right by 20 produces 0x3FF. Byte publication stores 0xFF.

7. **Selector reread.** If successive selector reads yield 2 and 7 after an intervening dependency mutation, their publications target addresses 19 and 24.

8. **Zero-pair forwarding.** If the second scaled condition is zero, its branch-specific stores and calls are skipped, and the initialized zero pair is forwarded through the zero path’s destination.

9. **Intermediate-loop clearing.** If the first iteration publishes a retained byte of 5 and continuation occurs, the corresponding retained-value publication in the next iteration uses zero.

10. **Global seed applies once.** A captured global word of 0x00800000 makes the first final-loop opening lookup address 22. Following a completed iteration, the next opening lookup addresses 20.

11. **Store-before-read aliasing.** If the last captured selector is zero, the next iteration first writes its opening word at address 20 and then reads those same four bytes, absent external interference.

12. **Independent carried states.** If the last selector is 7 and the separately updated first-call argument is 0x100, the next opening store addresses 27 while the first call after the lookup receives 0x100.

13. **Argument update across iterations.** If the late result supplying that argument is 9, the following iteration uses 36, even if the pre-loop argument differed.

14. **No normal completion.** If the intermediate loop exits and subsequent operations keep completing, execution remains in final repetition rather than returning a status.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose.
- Full calling convention and hidden machine inputs.
- Dependency identities, contracts, side effects, and termination.
- Interpretation of paired results.
- Actual instruction-level overflow and shift semantics.
- Provenance and evolution of the intermediate overflow condition.
- Valid input ranges, address mappings, alignment requirements, and byte order.
- Whether accessed regions are ordinary memory, mapped devices, or another kind of storage.
- Ownership, allocation, and lifetime constraints.
- Implications of overlapping global symbols.
- Behavior associated with the reported removed unreachable region.

Unknown dependency behavior cannot establish direct publication of an argument, preservation of globals, or ownership of passed values.

## Evidence

This contract is based on the supplied static representation. Prior prose and reviewer feedback are comparison material, not independent behavioral authority.

Established static evidence includes access widths and displacements, ordered direct stores and reads, displayed dependency arguments, scaled-result decisions, the post-tested intermediate loop, global capture, and unconditional final repetition.

The publication distinction follows the visible operations: one high result component shifted by 11 is directly stored; another high component shifted by 12 is supplied as a call argument. No visible write at that latter use establishes publication of the shifted high component.

The final-loop account distinguishes three separate transitions: traversal state is cleared, a captured selector replaces the opening destination component, and a separately updated scaled result supplies the next opening call argument.

No implementation access, independent instruction inspection, dependency resolution, or runtime tests have been performed.
