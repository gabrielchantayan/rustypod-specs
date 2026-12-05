<!-- Trusted provenance: F-7cfc3ac4b2c5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7cfc3ac4b2c5

## Purpose

F-7cfc3ac4b2c5 is an effectful routine with four explicit 32-bit inputs. It performs indirect calls, publishes words into memory, follows loaded address-like values, writes bytes through byte-selected destinations, and eventually enters an unconditional outer loop if execution reaches that point.

Its application-level purpose is unknown. The supplied representation does not establish allocation, initialization, serialization, device control, or a conventional container operation.

The observable contract concerns ordered calls, memory accesses, and retained state—not a returned result. Intermediate writes, repeated reads, and changes in address provenance are consequential even when a later operation overwrites the same location.

This document separates:

- **Established static evidence:** displayed operations, widths, branches, and ordering.
- **Arithmetic interpretation:** low-32-bit machine-word calculations used below.
- **documented_only unknowns and coverage limitations:** unresolved execution semantics and explicitly unenumerated portions of the static trace.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established uses |
|---|---:|---|
| A | 32 bits | Base for an early four-byte store at offset `0x14`. |
| B | 32 bits | Argument to the first indirect call; later stored at A plus `0x14`. |
| C | 32 bits | Stored at a computed base plus `0x24`; passed onward after a two-bit left shift. |
| D | 32 bits | Stored through a retained base plus `0x24`; participates in 25-bit shifts and selector-address calculations. |

These names identify contract inputs, not application-level types. B is not established as a pointer, handle, size, or owned resource. The integer-like representation of A, C, and D does not establish signed application meanings or exclude negative bit patterns.

### Implicit inputs

Execution also depends on:

- Incoming control state used to calculate the first call target.
- Ordinary word results and paired-word results from indirect calls.
- Additional register-derived words with incompletely established producers.
- An overflow-status condition tested by the first loop.
- A global 32-bit word.
- Dynamically addressed byte and word contents.

The four explicit inputs therefore do not determine the complete trace.

### Output and completion

No return value or normal return path is represented.

Reaching the unconditional outer loop requires all preceding calls and memory accesses to permit progress **and the preceding overflow-controlled do-while loop to terminate**. That loop may execute indefinitely even when every dependency returns and every memory access succeeds.

Once reached, the outer loop has no represented exit. Blocking, faults, exceptions, termination, and nonlocal control transfer inside dependencies remain unresolved.

### Preconditions

No explicit argument validation is visible. Normal progress requires reached call targets to be executable, reached reads to be readable, reached writes to be writable, and the actual calling convention and implicit machine state to support the represented operations.

No bounds checks, null checks, alignment checks, rollback, or failure recovery are established. These are environmental prerequisites, not checks supplied by this routine.

## Behavior

### Widths, addresses, and layouts

Unless otherwise qualified, arithmetic below retains the low 32 bits. This is an interpretation of the represented machine-word operations, not a claim that overflowing signed arithmetic is portable.

Consequences include:

- Multiplication by four and a two-bit left shift discard the upper two input bits.
- Left shifts by 25, 29, 30, and 31 retain only the low seven, three, two, and one input bits, respectively.
- Byte stores retain only the low eight payload bits.
- Byte selectors are zero-extended before address formation.
- Right shifts of explicitly unsigned words are logical.
- A scaled result can be zero even when its unscaled input is nonzero.

Paired results have a lower 32-bit component and an upper 32-bit component. The representation does not establish whether the actual ABI exposes a single 64-bit result or two register results.

Recurring memory forms are:

| Form | Width |
|---|---:|
| Base plus `0x14`, `0x24`, or `0x74` | Four bytes |
| Computed base plus `1` | One-byte selector read |
| Zero-extended selector plus `0x11` | One-byte write |
| Shift-derived or scaled address plus `0x14` | Four bytes |

A selector-directed destination lies between `0x11` and `0x110`, inclusive. No omitted table base is established.

Offsets do not prove object layouts, allocation sizes, or accessibility of intervening bytes. Endianness and alignment behavior remain unresolved.

### Entry publication and retained links

The entry call order begins with F-7cfc3ac4b2c5-D01 receiving B, followed by F-7cfc3ac4b2c5-D02, -D03, -D04, and -D05, each displayed without explicit arguments. The last supplies a word result.

Only after those five calls does the routine store B at A plus `0x14`. It then calls F-7cfc3ac4b2c5-D06 with the last result shifted left by two, followed by four displayed no-explicit-argument calls.

Next:

- C is stored at a register-derived word multiplied by `0x800`, plus `0x24`.
- A word is read from that same scaled base plus `0x74` and retained.
- F-7cfc3ac4b2c5-D07 receives D shifted left by 25 and C shifted left by two.
- Four further displayed no-explicit-argument calls intervene.
- D is stored at the retained link plus `0x24`.
- The word at that retained link plus `0x74` is read and passed to F-7cfc3ac4b2c5-D08.
- Four further calls follow; the last, F-7cfc3ac4b2c5-D09, supplies a paired result.

The original retained link is not refreshed after intervening calls. However, the later read through it observes memory at that later read time.

### Scaled word construction

The paired result from F-7cfc3ac4b2c5-D09 supplies a lower word used at scale `0x10` and an upper word shifted left by 11. The upper-derived value is stored at the lower word times `0x10`, plus `0x14`; the lower word times four becomes a subsequent call argument.

Further construction uses scales including four, `0x10`, `0x40`, `0x1000`, and `0x4000`. Consequential patterns include:

- A scaled result stored through another call-result-derived address.
- A register-derived word times `0x1000` provisionally stored at that word times `0x4000`, plus `0x14`.
- A read through the `0x1000`-scaled base before the provisional location is later replaced with D shifted left by 25.
- Locations initially receiving a result times four and later receiving that result shifted by four, six, or seven, or a previously retained shifted word.
- Calls receiving multiple explicit shifted values and, at some sites, a freshly loaded word shifted left by one.
- A paired upper component shifted left by 12 and passed as a fourth explicit argument.

Calls intervene between provisional and replacement writes. Neither final-memory equivalence nor assumed dependency memory preservation justifies removing those intermediate events.

The complete call-by-call enumeration of this construction region is a documented_only coverage limitation, not an assertion that its arguments or targets are intrinsically unknowable.

### Selector prefix and fixed arithmetic

The first selector operation reads at D times `0x02000000`, plus `1`. It writes the low byte of a call result times four to the selected byte address plus `0x11`.

Subsequent operations use separately computed selector-read bases. They include masked-and-shifted payloads, zero writes, and rereads after intervening calls.

A retained scalar is explicitly zero before multiplication by `0x400`; it remains zero. Consequently, two later selector reads through this scalar occur at address `1`, separated by calls. One writes a payload formed from an earlier selector masked to seven bits and shifted left by three. The later read selects a destination to clear. The selectors need not be equal.

The fixed setup arithmetic is statically determined under the stated word model:

| Quantity | Value |
|---|---:|
| Fixed seed | `0x441632c0` |
| Fallback retained word: fixed seed shifted left by 12 | `0x632c0000` |
| Fixed seed shifted left by 16 | `0x32c00000` |
| Fixed selector scale: `0x0882c658` times `0x400` | `0x0b196000` |
| Later base: `0x32c00000` times `0x10` | `0x2c000000` |
| Conditionally produced word: fallback shifted left by 10 | `0xb0000000` |

The fixed selector scale is passed to a call, followed by four displayed no-explicit-argument calls. The routine then reads a selector at `0x0b196001` and writes payload `0x2c` to its selected destination. After another five-call sequence, it rereads `0x0b196001` and clears the newly selected destination.

The selector is not retained across these two reads. Dependencies can change the selector or either destination.

### First conditional setup

A call result shifted left by two is tested for zero.

- **Nonzero:** the shifted result replaces the fallback retained word; a separate retained word becomes `0xb0000000`.
- **Zero:** the retained word remains `0x632c0000`; the separate word remains zero.

After the selector clear described above, the following call order is established:

1. F-7cfc3ac4b2c5-D20 receives the tested shifted result.
2. F-7cfc3ac4b2c5-D21 is displayed without explicit arguments and supplies a word.
3. F-7cfc3ac4b2c5-D22 receives that word.
4. F-7cfc3ac4b2c5-D23 is displayed without explicit arguments.
5. F-7cfc3ac4b2c5-D24 receives zero, followed by four displayed no-explicit-argument calls.

-D20 and -D22 use represented target-displacement forms different from the predominant form.

The routine next reads a selector at `0x2c000001`. Its selected destination receives byte `0xc0` on the nonzero branch, or zero on the zero branch. These bytes result from logically shifting the separate retained word right by 22 and truncating to eight bits.

### Second conditional setup and continuation target

Another five-call sequence starts with F-7cfc3ac4b2c5-D25 receiving a preceding result shifted left by two. Its final result, multiplied by four, controls the second branch.

On the **zero branch**:

- No branch-local word stores occur.
- The onward paired argument is explicitly zero in both components.
- The previously selected retained word remains unchanged.
- The continuation uses F-7cfc3ac4b2c5-D28Z.

On the **nonzero branch**:

- The scaled result is stored at the unscaled result times `0x10`, plus `0x14`.
- It becomes the retained word, superseding either outcome of the first conditional selection.
- F-7cfc3ac4b2c5-D26 receives the fixed argument `0x5800`.
- Four displayed no-explicit-argument calls follow.
- The scaled branch result is stored at the last result times four, plus `0x14`.
- F-7cfc3ac4b2c5-D27 receives that last result times four and supplies the onward pair.
- The continuation uses F-7cfc3ac4b2c5-D28N.

Both continuation sites receive the lower component first and upper component second. **The branch changes the represented continuation target expression as well as the arguments.** A single common target with different arguments does not preserve the supplied representation.

### Fixed-base publication and following construction

After the continuation, three displayed no-explicit-argument calls occur. The last result shifted left by 29 is retained.

The fixed value `0x32c00000` has meanwhile been shifted left by 12 twice; the resulting word is zero. The routine therefore:

1. Stores a four-byte zero at `0x2c000024`.
2. Reads a four-byte link at `0x2c000074`.
3. Calls F-7cfc3ac4b2c5-D29 with that loaded link and the retained 29-bit-shifted result.

The store precedes the link read, and the link read precedes the call. These are fixed addresses, not dependency-semantic unknowns.

A call supplies a word that is forwarded to another call; four further displayed no-explicit-argument calls follow. The routine then stores the retained conditional word at the previously loaded link plus `0x24`, reads that link plus `0x74`, and passes the newly read word onward. Intervening calls do not cause the original link to be reloaded.

Further scaled word construction follows. It includes a repeated store of the same retained payload to the same retained address across calls, additional scaled stores, two-stage unsigned lookups, and selector writes. Its exact interior call trace is not exhaustively enumerated here.

### Overflow-controlled loop and outer-loop entry

The first loop is do-while: its body executes at least once.

Its body calls dependencies, reads a selector from a retained base plus `1`, writes a retained shifted payload through that selector, performs further calls and selector-directed clears, and obtains a new result shifted left by two. Two retained scalars are reset to zero before testing overflow status.

If the loop repeats, its payload scalar is zero on the next iteration. The repeated-entry call target also follows the updated retained control state; it must not be assumed identical to the first-entry target.

The producer and preservation of the tested overflow condition are unresolved. No count or input-based termination condition is established.

After loop exit, the routine stores the last shifted result at the last retained selector times `0x1000`, plus `0x14`, then reads the global word. Seven calls follow before the outer loop; the first receives the selector shifted left by 14, the third receives the retained payload shifted left by 28, and the last result shifted left by two initializes both the opening store base and a separate carried call argument.

### Outer-loop state transitions

The loop carries distinct roles: an opening store base, opening payload, lookup seed, carried call argument, and selector-read base. They must not be collapsed into one stable address or scalar.

**Opening events.** Each iteration first writes the opening payload at the opening base plus `0x14`, then reads a word at the lookup seed logically shifted right by 22, plus `0x14`.

- First iteration: the opening base is the scaled pre-loop call result.
- Later iterations: the opening base is the zero-extended byte selector retained near the preceding iteration’s end.
- The carried call argument is independently updated from a call result; it is not replaced by that selector.
- After a completed iteration, the lookup seed is zero. The next opening lookup therefore reads at `0x14`, after the opening store.

**Early selector phase.** A paired result supplies a lower component scaled by four. The loop writes a fragment of the opening lookup result through the entry selector-read base, then later rereads that base to select a zero-write destination. The first iteration’s selector-read base comes from pre-loop scaled construction; later iterations inherit the preceding iteration’s late direct-clear base.

**Mid-iteration selector changes.** The subsequent selector accesses use these distinct bases, in order:

| Selector-read base | Consequential use |
|---|---|
| Early paired lower component, scaled by four, then by `0x4000` | Fragment of a newly constructed word |
| A later paired lower component, scaled by four, then by `0x10000000` | Zero write |
| That later scaled lower component times four | Repeated clears, a shifted payload write, then another clear |

Calls and word stores separate these phases. The later base is not a reread or continuation of the entry selector address.

**Word-state phases.** The loop constructs words through `0x1000`-scaled addresses and call-result-times-four addresses, including a payload formed by shifting an unscaled result left by 14. That payload shifted left by 28 is necessarily zero under the word model, although another argument at that call remains register-derived. Later phases store a new four-times result, construct additional scaled words, and derive a late direct-clear base from a result shifted left by 30.

**Late clears and lookups.** At the late direct-clear base, the routine clears the byte at offset `0x11` before clearing offset `1`. Calls intervene, then the same ordered pair of clears occurs again. Later it stores through another result-scaled word address and performs a lookup using a retained word masked by `0x3fffffff`, shifted right by 20, plus `0x14`.

**End-of-iteration publication.** Calls produce a payload word. A selector read at the late direct-clear base plus `1` chooses where its four-times low byte is written. Following more calls, that selector location is read again. The second selector chooses where a masked-and-shifted fragment of the same payload word is written.

That **second selector** becomes the next opening store base. Subsequent calls occur before the back edge. The routine then resets the lookup seed to zero and sets the next opening payload to four times a separately retained earlier call result. The next carried call argument and selector-read base also remain independently retained.

Dependencies may alter memory between the two late selector reads or before the next iteration. The retained second selector is not implicitly refreshed.

## Side effects

All explicit memory operations are byte or four-byte accesses. No explicit allocation, release, reference counting, atomic operation, or synchronization primitive is established.

Address calculations may alias after truncation. Byte writes may overlap word fields, and an opening write may affect the immediately following lookup. No disjointness guarantee is established.

Dependency calls may modify memory, globals, registers, status, or ownership state according to contracts not supplied here. Neither passing a value nor receiving a link establishes ownership transfer, retention, release, or preservation.

No error result, diagnostic, handler, cleanup, or rollback is visible. Invalid addresses or targets may interrupt execution after earlier effects have occurred; platform-specific fault behavior is unresolved.

## Dependencies

All dependency identities below are opaque call-site labels. Different labels do not prove different runtime functions.

| IDs | Covered role |
|---|---|
| F-7cfc3ac4b2c5-D01 through -D09 | Entry publication and initial linked-state sequence |
| F-7cfc3ac4b2c5-D20 through -D25 | Ordered first-conditional continuation and second-conditional preparation |
| F-7cfc3ac4b2c5-D26, -D27 | Nonzero-only construction and paired result |
| F-7cfc3ac4b2c5-D28Z, -D28N | Branch-dependent two-argument continuation targets |
| F-7cfc3ac4b2c5-D29 | Fixed-link continuation receiving a loaded link and shifted word |

Displayed absence of explicit arguments does not prove absence of meaningful register inputs.

The labels and ordered descriptions preserve selected call-site facts, not the complete call trace. Unenumerated calls remain observable and must not be removed, merged, reordered, or assigned preservation guarantees.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Publication order:** if entry calls return, B is stored at A plus `0x14` after the first five calls, even if those calls previously changed that location.

2. **Scaled-zero branch:** a result of `0x40000000` becomes zero after a two-bit left shift and takes the corresponding zero branch.

3. **Fixed conditional payload:** the first conditional’s nonzero path produces retained word `0xb0000000` and later byte `0xc0`; its zero path produces byte zero.

4. **Second-branch distinction:** a zero scaled result continues through -D28Z with two zero components. A nonzero result performs the extra stores and calls, then continues through -D28N with the obtained pair.

5. **Fixed memory effects:** if reached, the zero store at `0x2c000024` precedes the read at `0x2c000074`, which supplies the first argument to -D29.

6. **Selector reread:** if late selectors are `0x20` and `0x30`, the corresponding destinations are `0x31` and `0x41`; the next opening word store uses `0x44`, from the retained second selector plus `0x14`.

7. **Later opening lookup:** after an iteration resets the seed, the next lookup reads at `0x14`, after that iteration’s opening write.

8. **Completion qualification:** normal dependency returns and valid memory do not guarantee outer-loop entry. The overflow-controlled loop must also exit.

## Uncertainties

The following are **documented_only semantic unknowns**: application purpose, valid input domain, exact ABI, ambiguous recovered signed arithmetic, register-derived producers, overflow-status provenance, dependency contracts, global-word semantics, alignment, endianness, low-address mapping, and external termination behavior.

The following are **documented_only coverage limitations**, not unknown dependency semantics:

- Complete target and argument enumeration for the interior scaled-construction regions.
- Every individual no-explicit-argument call identity.
- The complete outer-loop call trace and all auxiliary argument calculations.

This document therefore does not independently support a full replacement implementation solely from its enumerated trace. These omissions do not authorize changing statically visible behavior.

## Evidence

The supplied static representation establishes the four inputs, displayed access widths, fixed arithmetic, publication ordering, conditional target distinction, selector-base transitions, status-controlled loop, and unconditional back edge.

Accompanying warnings report removed unreachable material and overlapping global symbols. They limit confidence in recovered structure and global interpretation; they do not establish additional runtime effects.

No dependency resolution, instruction-level validation, or runtime testing has been performed. All examples are conditional consequences of the static representation and stated arithmetic interpretation.
