<!-- Trusted provenance: F-11a989bb7ebf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-11a989bb7ebf

## Purpose

F-11a989bb7ebf performs ordered indirect invocations, 32-bit memory accesses, byte-selected writes, and repeated bit-field transformations. Its represented control flow ends in an unconditional loop, not a normal return.

Application purpose is **documented_only**. The evidence does not establish object initialization, queue processing, resource management, or a protocol. Address scaling and recurring offsets do not establish a structure layout.

This contract distinguishes direct static observations from consequences conditional on a 32-bit arithmetic model. It does not certify that the supplied representation faithfully reconstructs executable behavior.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| Argument 1 | 32 bits | No explicit use. |
| Argument 2 | 32 bits | Passed to the first indirect invocation and later stored as a complete word. |
| Argument 3 | 32 bits | No explicit use. |
| Argument 4 | Signed 32 bits | Multiplied by \(2^{25}\) for an early selector-source address; separately shifted left by 25 for a word store. |

Unused explicit arguments are not proven unobservable: dependency calling conventions and implicit register inputs are unresolved.

### Implicit inputs

Execution also depends on incoming return-link state, secondary result-register contents, a represented overflow condition, an unnamed global word, and memory at calculated addresses.

Some invocation results are represented as 64-bit quantities whose low and high 32-bit halves are consumed separately. Whether these are genuine 64-bit returns or independently meaningful register results is **documented_only**.

### Outputs, preconditions, and errors

There is no explicit return value or represented normal return. If execution reaches the final loop and every subsequent operation completes, repetition continues indefinitely.

Progress requires executable invocation targets, accessible memory, acceptable alignment, and returning dependencies wherever continuation is expected. No validation establishes these conditions. Zero-derived addresses are accessed rather than rejected.

No explicit error status, diagnostic, recovery, or rollback appears. Faults and nonlocal transfers are unresolved; earlier writes are not shown to be undone.

## Behavior

### Widths and address interpretation

Direct accesses comprise unsigned 8-bit selector reads, 8-bit writes, and 32-bit word reads and writes. Byte stores retain only the low eight bits.

For arithmetic consequences and acceptance examples, this contract uses **32-bit modular arithmetic**: addition, multiplication, and left shifts retain the low 32 bits. This is an explicit model, not proof of executable semantics for every represented signed expression. Right shifts of unsigned words are logical. Endianness is not established.

Recurring access forms are:

- A word at a scaled value plus `0x14`, with scales including 4, 16, 64, 4096, and 16384.
- A selector byte at a calculated base plus 1, followed by a byte write at the selector value plus `0x11`.
- A word read whose address is derived from a shifted or masked word, then increased by `0x14`.

A selector is an unsigned byte, not a full-width pointer. Its selected destination is therefore between `0x11` and `0x110`. Saved selectors and later fresh selector reads are distinct observations.

No disjointness is established. Calculated word accesses, selector sources, selected destinations, and the global may alias.

### Entry and initial word transformations

The first indirect invocation uses incoming return-link state to determine its target and receives argument 2. Four further invocations precede the first word store. The last supplies a result whose four-scaled value, plus `0x14`, is the destination for all 32 bits of argument 2. The following invocation receives that scaled value without the offset.

A later secondary register result determines a word destination scaled by 16384 and a stored value scaled by 4096. After that store, a word is read at the 4096-scaled address plus `0x14`; its left-shift-by-one value is retained.

Following more invocations, argument 4 shifted left by 25 is stored at another secondary-result-derived, 16384-scaled address plus `0x14`. The two secondary results need not be equal.

### Repeated word-store phases

Several phases initially store a result multiplied by 4 at that result’s 16-scaled address plus `0x14`, invoke dependencies, then overwrite the earlier destination after intervening invocations.

Their distinct argument transformations include:

| Phase | Observable transformed arguments | Later replacement at the retained destination |
|---|---|---|
| First | Result shifted left by 29; earlier retained word shifted left by 2; fresh word read shifted left once | Earlier retained word shifted left by 2 |
| Second | Result shifted left by 4 and by 29; fresh word read shifted left once | Result shifted left by 4 |
| Third | Low result half shifted left by 7 in two positions; that half shifted left by 29; high half shifted left by 12 | Low half shifted left by 7 |
| Fourth | Result shifted left by 6 in two positions; fresh word read shifted left once | Result shifted left by 6 |

The fresh word reads in the applicable phases use the result’s four-scaled address plus `0x14`.

Intervening invocations are observable boundaries. Apparent overwrites are not established as redundant, and destinations are not verified object fields.

### Selector writes and fixed-value preparation

A later result multiplied by 4 supplies the byte written through a selector read at the argument-4-derived base plus 1. After intervening invocations, a fresh selector at the scaled-result base plus 1 receives the low byte of the original result masked to 30 bits and shifted right by 20.

Another result supplies both a retained four-scaled value and a selector-source address scaled by 16384. That selector is saved and its selected destination cleared.

At this stage a separately retained working base is statically zero. Consequently, later selector reads through that base occur at address `0x1`. One selected write receives the saved selector masked to seven bits and shifted left by 3. After further invocations, address `0x1` is read again and the newly selected destination is cleared.

The latter selector, shifted left by 25, becomes another selector-source base. A masked-and-shifted portion of the retained four-scaled value is written through it, followed later by a fresh selector read and clear.

The fixed preparation has concrete consequences under the stated arithmetic model:

| Prepared quantity | Established value or consequence |
|---|---|
| Initial candidate for a later word store | `0x632C0000` |
| Another fixed selector-source base | `0x0B196000` |
| Byte written through that base’s selector | `0x2C` |
| Base subsequently used at offsets `0x24` and `0x74` | `0x2C000000` |
| Prepared word for that base’s offset-`0x24` store | Zero |
| First-condition-enabled value before right shift by 22 | `0xB0000000` |
| Low byte after that right shift | `0xC0` |

These are arithmetic facts within the model, not interpretations of application intent. The derivation of the fixed store base is the low-32-bit result of `0x441632C0` shifted left by 16 and then multiplied by 16. The preparation for its stored word undergoes further left shifts that reduce it to zero.

### First zero comparison

The first comparison tests a result **after** shifting it left by 2.

- If nonzero, the transformed result replaces the initial candidate, and a later selected byte write is enabled with value `0xC0`.
- If zero, the candidate remains `0x632C0000`, and that later selected byte write receives zero.

The selected byte write reads its selector at `0x2C000001`. It occurs before the second comparison. Its value is not affected by that later decision.

A dependency receives the transformed result regardless of whether it is zero. Other invocations and a fresh selected clear intervene before the selected zero-or-`0xC0` write.

### Second zero comparison and branch-dependent invocation

The second comparison tests another result multiplied by 4.

On the nonzero path, the routine:

- Stores the transformed result at the original result’s 16-scaled address plus `0x14`.
- Replaces the retained candidate with this transformed result.
- Executes an additional dependency sequence, including an invocation receiving the statically prepared argument `0x5800`.
- Stores the transformed result at a subsequently returned four-scaled address plus `0x14`.
- Obtains a paired result.

On the zero path, that sequence is skipped and the pair supplied onward is zero. The candidate remains as selected by the first comparison.

The subsequent pair-forwarding invocation has a **branch-dependent target**. The nonzero path changes the continuation-derived target; the zero path uses a different represented target and forwards two zero arguments. This distinction is observable even if a nonzero-path dependency happens to return a zero pair. Target identities and signatures remain unresolved.

After further invocations, a new result shifted left by 29 is retained. The routine then stores zero at `0x2C000024` and reads a word at `0x2C000074`, in that order. The read supplies a second base.

After intervening invocations, the final candidate is written at the second base plus `0x24`, then a word at that base plus `0x74` is read for a dependency argument. Candidate precedence is:

1. The second comparison’s transformed result, if nonzero.
2. Otherwise, the first comparison’s transformed result, if nonzero.
3. Otherwise, `0x632C0000`.

No linked-object interpretation or ownership relationship is established.

### Word propagation and first repeated region

Subsequent phases include two writes of the retained left-shift-by-29 value to the same 16-scaled destination, separated by invocations; stores using four-, sixteen-, and sixty-four-scaled destinations; and propagation of scaled values between separately calculated destinations.

One phase stores a four-scaled result at its 16-scaled destination, then reads a word at its four-scaled destination plus `0x14`. After intervening invocations and another store, that retained unsigned word is shifted right by 22 to form another word-read address plus `0x14`.

The low byte of the newly read word is written through a selector. Following dependencies, its logical-right-shift-by-22 value becomes the first repeated region’s initial byte source.

That region is post-tested and therefore executes at least once if reached. Each iteration contains:

- A selector read, with the selector saved, followed by a selected byte write.
- Invocations followed by a fresh selector read and selected zero write.
- Further invocations, including one receiving the saved selector.
- Another fresh selector read and selected zero write.
- More invocations producing a result shifted left by 2.
- Resets of two working values to zero before the continuation condition.

All three selector reads use the retained selector-source base plus 1. The first iteration can write a nonzero data byte; later iterations use the reset zero value.

Continuation depends on a represented overflow indicator without a reliable producer in the supplied evidence. Iteration count and termination are **documented_only**.

### Final-loop entry and cross-iteration state

After the first repeated region exits, its last saved selector determines a 4096-scaled word destination plus `0x14`. The last shifted result is stored there. The global word is then read, before additional invocations prepare the final loop.

The final loop has no represented exit. Its entry operations are ordered: a word store, a shift-selected word read, then an invocation receiving a separately retained scaled value.

| Entry state | First iteration | Every later iteration |
|---|---|---|
| Word-store base | Newly obtained result shifted left by 2 | Final saved selector from the preceding iteration, zero-extended |
| Word-store payload | Last shifted result from the first repeated region | A retained intermediate result from the preceding iteration shifted left by 2 |
| Shift-read seed | Previously read global word | Zero |
| Following invocation argument | Initial scaled result | A different tail result from the preceding iteration multiplied by 4 |

The entry store is at its base plus `0x14`. The next word-read address is the seed logically shifted right by 22, plus `0x14`.

Thus, from the second iteration onward, the read address is **`0x14`**, not a continued traversal derived from the global or previous read result.

The saved-selector store base and following invocation argument are distinct state. The former ranges from 0 through 255; the latter is separately retained 32-bit scaled data.

If the saved selector is zero, the entry store and immediately following read both address `0x14`. With ordinary stable memory and no external interference, the read obtains the just-stored word. Selectors 1 through 3 can create partial overlap if the platform permits those word accesses; resulting values depend on endianness and memory semantics.

### Remaining final-loop effects

Between entry operations and the trailing state update, each iteration performs interleaved invocations and these ordered groups:

- Selected writes of shifted word portions, followed later by fresh selected clears.
- Paired-result processing, including separate use of halves and forwarding of pairs.
- Stores of scaled results at 4096-scaled destinations, followed by propagation to separately returned four-scaled destinations.
- Clears through multiple selector-source bases, some recalculated during the iteration.
- Further shifted-word propagation and two groups that store four-scaled results at 16-scaled destinations, pass repeated scaled arguments, then propagate the stored values elsewhere.
- Two ordered direct-clear pairs, separated by invocations: first base plus `0x11`, then base plus 1. Their base is a result multiplied by \(2^{30}\), so under the model it is one of `0`, `0x40000000`, `0x80000000`, or `0xC0000000`.
- A word read at a source word masked to 30 bits, shifted right by 20, then increased by `0x14`.
- A later zero store to a returned four-scaled word destination.
- A selected write of a result shifted left by 2, followed after invocations by a fresh selector read and a selected write of that result masked to 30 bits and shifted right by 20.

That final selector is saved for the next iteration’s entry-store base. Dependencies between the direct clears and final selector read may modify the selector source; the saved selector is not established as zero.

The trailing reset sets the next iteration’s shift-read seed to zero. Other retained results supply its store payload and following invocation argument as distinguished above.

## Side effects

Direct effects are memory reads, memory writes, and indirect invocations. Dependencies may additionally modify registers, condition state, globals, and any accessible memory.

Ordering constraints include:

- Selector read before its associated write.
- Preservation of intervening invocations.
- Separate fresh reads where selectors are reread.
- Separate repeated stores, including zero stores.
- Direct clear at offset `0x11` before direct clear at offset 1.
- Global read only after the first repeated region exits.
- Final-loop entry store before shift-selected read, both before the following invocation.

No direct allocation or release is identified. Dependency allocation, release, retention, or ownership transfer is unresolved. No caller cleanup obligation can be inferred.

## Dependencies

The following are contract-local opaque labels. Only F-11a989bb7ebf has a supplied verified identity.

| Opaque ID | Role |
|---|---|
| F-U01 | Entry invocation derived from incoming return-link state; receives argument 2 |
| F-U02 | Family of other continuation-derived invocation sites |
| F-U03 | Invocation sites exposing paired results |
| F-U04 | Pair-forwarding invocation target on the second comparison’s zero path |
| F-U05 | Different pair-forwarding invocation target on its nonzero path |

Families may overlap and do not identify unique resolved functions. F-U04 and F-U05 distinguish represented targets, not recovered semantic identities.

Absent explicit arguments do not establish absence of implicit inputs. No dependency is assumed to preserve globals, selectors, flags, memory lifetime, or normal control flow.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Complete word preservation.** If the early destination-producing result is 3, argument 2 is stored at `0x20`, with all 32 bits preserved.

2. **Unsigned selector.** A selector of `0xFE` selects destination `0x10F`, not a sign-extended address.

3. **Byte truncation.** A saved selector of `0x7F`, masked to seven bits and shifted left by 3, produces stored byte `0xF8`.

4. **Fixed preparation.** Under modular arithmetic, the fixed-base store writes zero at `0x2C000024`, then the read occurs at `0x2C000074`.

5. **First comparison.** A result of 1 becomes 4: it replaces the initial candidate and selects byte `0xC0`. A result of `0x40000000` becomes zero and instead selects byte zero.

6. **Candidate precedence.** If both transformed comparison results are zero, the later second-base store receives `0x632C0000`. A nonzero second transformed result overrides either first-comparison outcome.

7. **Branch-dependent target.** A zero second transformed result forwards a zero pair through F-U04. A nonzero result obtains a pair and forwards it through F-U05, even if that pair is zero.

8. **Fresh selector observation.** If a dependency changes a selector from `0x20` to `0x30`, a later fresh read selects `0x41`, not `0x31`.

9. **Mask and truncation.** Masking `0xFFFFFFFF` to 30 bits and shifting right by 20 gives `0x3FF`; byte storage retains `0xFF`.

10. **Cross-iteration alias.** If the final saved selector is zero, the next entry store targets `0x14`; the following word read also targets `0x14`. Its following invocation still receives the separately retained scaled value.

11. **Cross-iteration nonalias.** A saved selector of `0x20` gives entry-store address `0x34`, while the next shift-selected read remains at `0x14`.

12. **Termination.** Reaching the final loop does not establish any normal return, provided subsequent operations continue completing.

## Uncertainties

The following remain **documented_only**:

- Application meaning and semantic memory layouts.
- Accuracy of reconstructed control flow and invocation conventions.
- Executable semantics corresponding to represented signed arithmetic.
- Pointer width, endianness, alignment behavior, memory mapping, and device-memory involvement.
- Dependency identities, implicit inputs, and secondary-result provenance.
- Whether paired results are genuine 64-bit returns.
- Overflow-condition production and lifetime.
- Concurrent or dependency-driven global and memory changes.
- Allocation, release, retention, ownership, faults, and nonlocal transfers.

The supplied material reports removed unreachable material and overlapping global symbols. These limit the evidence; they do not establish an isolated global layout or certify omitted behavior.

## Evidence

The sole evidence is the supplied static representation.

Direct observations establish access widths, represented argument uses, invocation placement, two transformed-result comparisons, a post-tested repeated region, a later global read, and an unconditional final loop.

The fixed addresses, fixed bytes, candidate precedence, and cross-iteration alias consequences follow by arithmetic and retained-state analysis under the explicitly stated 32-bit model.

Application intent is not established. No implementation access, execution, runtime tests, dependency inspection, or independent machine-level verification has been performed.
