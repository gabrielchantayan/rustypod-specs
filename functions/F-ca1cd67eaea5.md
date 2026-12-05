<!-- Trusted provenance: F-ca1cd67eaea5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ca1cd67eaea5

## Purpose

F-ca1cd67eaea5 performs an ordered sequence of indirect calls, calculated memory accesses, byte emissions, word updates, and two looping regions. No normal return is visible.

The established behavior is low-level mutation and control transfer. The supplied evidence does not establish a higher-level service such as object construction, queue processing, protocol handling, or resource release.

Returning dependencies do **not** guarantee arrival at the final unconditional loop. An earlier overflow-conditioned loop may continue indefinitely. The final loop is reached only if that earlier loop exits and all intervening execution completes. Neither looping path exposes a normal-return result.

This contract distinguishes:

- **Established static evidence:** accesses, widths, calculations, call relationships, branches, and ordering visible in the supplied representation.
- **Conditional arithmetic consequences:** results assuming 32-bit wrapping arithmetic and valid reached accesses.
- **documented_only:** unresolved ABI, dependency behavior, memory validity, and condition-state semantics.

No runtime tests have been performed.

## Interface

### Explicit input and output

The nominal interface accepts one 32-bit integer and declares no return value.

Near entry, the explicit input is shifted left by four bits. Two early word stores use that intermediate value shifted left by another two bits. Under 32-bit wrapping arithmetic, both receive the original input multiplied by 64, reduced modulo $2^{32}$.

There is no established success value, failure value, output-buffer parameter, or normal-return postcondition.

### Implicit inputs

The nominal argument does not fully determine execution. Additional consumed state includes:

- An incoming 32-bit value used as both an address and a source of emitted bits.
- A separate incoming address used for the first byte-selector read.
- An incoming return-link-like value involved in the first indirect target calculation.
- An overflow-related condition tested by the first loop.
- Secondary call outputs outside an ordinary single-word return.
- One global word read between the two loops.

The initialization, availability, and calling convention of this state are **documented_only**. The nominal signature alone is not sufficient evidence that the function is safely callable.

### Widths and layouts

| Element | Established interpretation |
|---|---|
| Selector read | Unsigned 8-bit value |
| Byte store | Low eight bits of the supplied value |
| Ordinary word read or write | 32 bits |
| Ordinary arithmetic and calculated address | Nominally 32 bits |
| Compound call result | 64 bits, divided into low and high 32-bit words |
| Loop condition | Tested as zero versus nonzero; provenance unresolved |

Recurring offsets are 1 and 17 for byte operations, and 20, 36, and 116 for word operations. These offsets do not establish a structure definition, allocation size, or field ownership.

A recurring selected-byte operation reads a byte at a calculated base plus 1, then writes to the **numeric address** equal to that unsigned byte plus 17. Its destination is therefore between 17 and 272 inclusive, not an offset into an established table.

Word accesses are not universally aligned. For example, a saved byte selector becomes the next iteration’s destination base in the final loop.

### Preconditions and failures

Each reached indirect target must be executable, and each reached access must be valid for its width under the execution environment. The function does not visibly validate those conditions.

Alignment requirements, byte order, fault behavior, device-memory semantics, and concurrency rules are **documented_only**. There is no visible error-reporting or recovery protocol.

## Behavior

### Arithmetic and observation model

All numerical address relationships below are conditional on 32-bit wrapping arithmetic unless a narrower width is specified. Scaling and addition retain their low 32 bits; byte stores additionally retain only the low eight bits.

Unsigned right shifts extract fields without sign extension. The supplied signed arithmetic does not independently establish portable signed-overflow behavior. Wrapping calculations are therefore a conditional machine-width interpretation, not a language-level guarantee.

The ordering described is the visible ordering of operations. Calls can separate an initial store from an overwrite or one selector read from another. Unknown dependencies must not be assumed to preserve memory, globals, machine conditions, or ownership.

### Entry and initial word state

The first direct effects are a selector read from the separate incoming address plus 1 and a selected-byte write containing the low byte of the incoming source value.

Five indirect calls follow. The fifth supplies a word later passed to another dependency multiplied by four. Before that argument-bearing call, another selected-byte operation uses the incoming source value as its selector base and emits that value unsigned-shifted right by 22 bits.

A later call supplies an **initial seed**. For describing the subsequent relationships, the **initial word address** is four times this seed, and the **retained address** is eight bytes beyond the initial word address. These are descriptive roles, not inferred object types.

The initial direct word writes occur in this order:

| Destination | Stored word |
|---|---|
| Initial word address | Initial seed shifted left by 13 bits |
| Initial word address plus 4 | Explicit input shifted left by six bits |
| Sixteen times the initial seed plus 20 | Same input-derived word |

The retained address is calculated rather than obtained from a visible allocator.

Following call groups interleave these additional effects:

- A store at 1,024 times the initial seed plus 20 receives twice the retained address.
- A later result selects a destination at sixteen times that result plus 20. It first receives four times the result and, after calls, receives twice the retained address.
- Another result produces a store at sixteen times the result plus 20 containing four times the result. After calls, a separate store at four times that result plus 20 receives the same scaled value.

Preliminary stores remain observable even when overwritten later.

### Linked-address operations and secondary outputs

A secondary call output, multiplied by 2,048, selects a base. The initial word address is stored at that base plus 36, followed by a word read at that base plus 116.

After intervening calls, the read word is used as another address. The retained address is stored there plus 36, and a fresh word read there plus 116 becomes a dependency argument.

A subsequent compound result supplies:

- A low word selecting a destination at sixteen times that word plus 20.
- A high word shifted left by 11 bits, supplying the stored value.

After further calls, four times a new result plus 20 receives four times the compound result’s low word.

A later secondary output supplies a distinct scaling relationship:

| Role | Relationship |
|---|---|
| Scaled secondary value | Secondary output multiplied by 4,096 |
| Store destination | **Four times the scaled secondary value plus 20**, equivalently secondary output multiplied by 16,384 plus 20 |
| Initial stored word | Scaled secondary value |
| Separate read address | Scaled secondary value plus 20 |
| Retained read-derived value | Word from that separate read, doubled |

After another call group, the **same store destination**—four times the scaled secondary value plus 20—is overwritten with the retained address shifted left by 25 bits.

The destination is not sixteen times the scaled secondary value. The store address and the separate read address must not be conflated. All these relationships remain subject to 32-bit reduction and possible aliasing.

No allocation, ownership transfer, linkage discipline, or reference-counting contract follows from these writes.

### Scaled-word transformations

Several subsequent phases establish a word at sixteen times a result plus 20, make calls, then overwrite that destination:

| Phase | Initial stored word | Later stored word | Notable represented call arguments |
|---|---|---|---|
| Read-derived transformation | Four times the result | Four times the retained doubled read | Result shifted left by 29; retained doubled read multiplied by four; fresh word at four times the result plus 20, doubled |
| Four-bit transformation | Four times the result | Result shifted left by four | Result shifted left by four and by 29; a fresh doubled word read |
| Compound-result transformation | Four times the low result word | Low result word shifted left by seven | That seven-bit-shifted value twice; low word shifted left by 29; high word shifted left by 12 |
| Six-bit transformation | Four times the result | Result shifted left by six | That six-bit-shifted value twice; a fresh doubled word read |

Calls separate each preliminary store from its overwrite. The phases differ in their source values, reads, argument positions, and shifts; they are not interchangeable.

### Byte emissions, clearing, and first scaled-zero decision

A following sequence repeatedly reads selectors and writes selected bytes. Emitted values include:

- Four times a call result.
- A word masked to 30 bits and shifted right by 20.
- Zero.
- A saved selector masked to seven bits and shifted left by three.
- A scaled word masked to 22 bits and shifted right by 12.
- A retained transformed value shifted right by 22.

One selector base is explicitly reduced from zero and remains zero through scaling. Reached selected-byte operations using it read numeric address 1 without a null check.

Several clearing operations reread a selector after dependencies execute. They need not clear the destination used by an earlier emission.

Constant-derived values also supply selector bases, call arguments, and retained transformed words. These are numeric calculations, not established allocated addresses.

The first scaled-zero decision tests a call result **after multiplication by four**. A zero scaled result retains an earlier word and selects zero for a later emission source. A nonzero scaled result replaces the retained word and selects a shifted constant-derived source. This is not a test of the unscaled result.

### Conditional word-update section

A later call result is again multiplied by four and tested.

On the nonzero path:

- A word at sixteen times the unscaled result plus 20 receives the scaled result.
- A dependency receives a retained unsigned value masked to 28 bits and shifted right by 11.
- Further calls supply a new result; four times that result plus 20 receives the earlier scaled result.
- A dependency invoked with four times the new result supplies a compound result.
- The retained address-like word is replaced with the earlier scaled result.

On the zero path, these operations are skipped and the selected compound result remains zero.

The next call receives the low and high words of that compound result. Its target calculation depends on the branch taken; a shared resolved callee is not established.

Subsequent behavior includes a base-plus-36 store followed by a base-plus-116 read. A dependency receives the read word and another result shifted left by 29. Later, the read word is used as an address for another plus-36 store and plus-116 read.

Further call groups produce preliminary and repeated word stores, including destinations scaled by sixteen and sixty-four. One sixty-four-scaled destination receives a result shifted left by 30. Repeated stores separated by calls remain distinct effects even when their values match.

### Nested read before the first loop

A later result supplies a four-times-result base. After a preliminary store at sixteen times that result plus 20, a word is read at the four-times-result base plus 20.

Following more calls and a word store, that saved word is unsigned-shifted right by 22 and used as a numeric address base for another word read at offset 20.

The second read word has three uses:

- Its low byte is emitted through a selected-byte write.
- Twice the word is passed to a dependency.
- Its unsigned upper field, obtained by shifting right by 22, becomes the first loop’s initial emission source.

### Overflow-conditioned loop

If reached, this loop executes at least once.

Each iteration performs calls, then reads a selector and emits the low byte of the current emission source. That selector is saved. More calls precede a fresh selector read and selected zero-byte write. A dependency receives the saved emission selector. Further calls precede another fresh selector read and selected zero-byte write.

The iteration’s final call group supplies a word that is multiplied by four. The emission source is reset to zero before the continuation condition is tested. Thus only the first iteration can emit the pre-loop upper-field value; later iterations emit zero at that point.

Continuation depends on the overflow-related condition. Whether this is preserved entry state or live machine state is **documented_only**. Dependency return alone does not establish loop termination.

If the loop exits, the saved **emission selector from its final iteration**, multiplied by 4,096 and offset by 20, selects a word destination receiving the final scaled call result. The later clearing reads do not replace that saved selector.

### Final unconditional loop

After the first loop exits, the function reads the global word once, performs calls, and obtains another scaled result. Only then can it enter the final unconditional loop.

Each iteration begins with a word store at the current destination base plus 20, followed by a word read at the traversal word unsigned-shifted right by 22, plus 20.

The remaining iteration contains these ordered groups:

- Calls producing compound results, selected-byte upper-field emissions, and fresh selected zero-byte writes.
- Word stores at 4,096-scaled and four-scaled destinations.
- Further compound-result calls, argument forwarding, scaled emissions, and clearing operations.
- Additional word propagation through calculated destinations, including preliminary sixteen-scaled stores.
- Two direct clearing pairs separated by calls. Each pair clears a calculated base plus 17 **before** clearing that base plus 1; these pairs do not read a selector.
- A word store containing a retained result shifted left by 31.
- A traversal read whose address is the retained word masked to 30 bits, shifted right by 20, then offset by 20.
- Calls using the traversal result, followed by an explicit zero-word store at four times another result plus 20.
- Two further selected-byte emissions separated by calls.

The selector base is reassigned within the iteration; it is not a stable object address.

At the iteration boundary:

- The traversal word is explicitly reset to zero. Consequently, after the first iteration, the opening traversal read addresses numeric location 20 under the conditional arithmetic model.
- The selector saved by the final emission becomes the next destination base. The next opening word store therefore addresses a location between 20 and 275 inclusive.
- The next opening stored word is four times a result retained from an earlier call in the iteration.
- Another retained scaled result supplies an argument in the next iteration.

The global seeds only the first opening traversal read. It is not visibly reread each iteration. No exit or normal return appears in this region.

## Side effects

Direct effects include arbitrary calculated byte and word writes, accesses to low numeric addresses, and indirect control transfers.

Required visible ordering includes:

- Selector read before its selected-byte write.
- Preliminary word store before intervening calls and overwrite.
- Base-plus-36 store before the corresponding plus-116 read.
- Direct clear at base plus 17 before direct clear at base plus 1.
- Final-loop opening word store before its traversal read.

Address calculations may alias after 32-bit reduction. In ordinary memory, earlier writes can therefore affect later reads. No non-aliasing guarantee is established.

There is no visible allocation, deallocation, locking, rollback, or explicit error reporting by F-ca1cd67eaea5. Dependencies may introduce additional effects. Stored addresses do not establish ownership transfer, and no dependency is assumed to preserve globals or release memory.

## Dependencies

**F-dep-01** denotes the unresolved indirect-dependency family. This opaque documentation ID does not assert that different call sites share a target.

Represented call shapes include:

- No explicit arguments, without proving absence of implicit register inputs.
- One through four word arguments.
- Unused results and single-word results.
- Compound 64-bit results.
- Secondary outputs outside the ordinary result.

Targets use incoming or internally formed address-like values with several displacement variants. One target calculation is branch-dependent.

Resolved identities, ABI details, state preservation, ownership effects, failure behavior, and return guarantees remain **documented_only**.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Input-derived stores.** With explicit input 3 and 32-bit wrapping arithmetic, both early input-derived word stores receive 192, provided execution reaches them.

2. **Selected-byte destination.** If the first selector is 5 and the incoming source word’s low byte is hexadecimal AB, the first write stores hexadecimal AB at numeric address 22.

3. **Correct secondary-output scale.** If the relevant secondary output is 1, its scaled value is 4,096. The initial store writes 4,096 at address **16,404**. The separate read is at address **4,116**. The later overwrite revisits 16,404 and stores the retained address shifted left by 25. Address 65,556 is not the established destination.

4. **Nonzero input to a zero branch.** Under wrapping arithmetic, hexadecimal 40000000 multiplied by four becomes zero. The conditional word-update section takes its zero path despite the unscaled result being nonzero.

5. **Selector mutation.** If a dependency changes a selector between an emission and a clearing read, clearing uses the new selector and need not clear the earlier destination.

6. **Narrowing after field extraction.** Masking hexadecimal FFFFFFFF to 30 bits and shifting right by 20 yields hexadecimal 3FF. A byte store writes hexadecimal FF.

7. **Returning dependencies do not establish progress.** If every dependency returns but the first loop’s continuation condition remains nonzero, that loop continues. The global read and final loop are not reached.

8. **Conditional final-loop reachability.** If the first loop exits and intervening execution completes, execution enters the final unconditional loop. Normal return is still not visible.

9. **Final-loop state transition.** If the final emission saves selector 7, the next iteration’s opening word store uses address 27. Its opening traversal read uses address 20 because the traversal word was reset to zero.

10. **Direct clearing order.** On reaching either direct clearing pair, base plus 17 is cleared before base plus 1, independently of any selector value.

## Uncertainties

The following remain **documented_only**:

- Intended high-level purpose and reliability of the nominal function boundary.
- Complete entry ABI and implicit-state initialization.
- Exact machine-condition semantics and first-loop termination.
- Dependency identities, contracts, and preservation guarantees.
- Memory validity, alignment, byte order, device behavior, and concurrency.
- Signed-overflow semantics beyond the conditional wrapping model.
- Ownership and lifetime of calculated addresses.
- Whether a dependency traps, fails, transfers control elsewhere, or never returns.

No safe-callability, successful-completion, or resource-release guarantee is established.

## Evidence

This contract uses only the supplied static representation and opaque identity mapping.

Static evidence establishes access widths, scaling relationships, store/read ordering, indirect calls, branch-dependent behavior, the overflow-conditioned loop, the intervening global read, and the final unconditional loop.

The secondary-output destination has an explicit scale of 16,384 before adding 20; its stored scaled value uses 4,096. Their ratio establishes the four-times-scaled destination, including its later overwrite.

The earlier loop has an unresolved continuation condition and no established termination argument. Consequently, the terminal unconditional loop is only conditionally reachable, even when dependencies return.

The warning about removed unreachable material does not establish additional reachable behavior. The warning about overlapping global symbols limits treating the global as isolated storage.

No dependency implementation, executable trace, memory image, independently verified ABI, or runtime test was provided. All acceptance examples are conditional static deductions.
