<!-- Trusted provenance: F-c449cdeb1c58; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c449cdeb1c58

## Purpose

F-c449cdeb1c58 performs an ordered sequence of indirect calls, byte-selected memory writes, word-sized field updates, and address-like value publication. It accepts one explicit 32-bit input and also depends on incoming machine state and unresolved dependency results.

The supplied static representation does not establish an application-level purpose. Calling this an allocator, destructor, serializer, initializer, or collection operation would exceed the evidence. Repeated offsets and scaling factors suggest structured or encoded state manipulation; that is inferred intent, not an established interface.

No normal return is visible. Progress can stop at a breakpoint, an unsuccessful memory access, or a dependency that does not return. Even if the breakpoint resumes, all accesses succeed, and all dependencies return, an intermediate overflow-controlled loop may continue indefinitely. Reaching the final unconditional repeating region additionally requires that intermediate loop to terminate. Its termination is not established.

The contract distinguishes established operations from inferred intent and **documented_only** unknowns. All acceptance examples are conditional consequences of static evidence; no runtime tests have been performed.

## Interface

### Explicit input and result

The explicit input is an unsigned 32-bit **input word**. The represented interface has no return value, and the visible control flow contains no normal return.

The input contributes to address calculations and byte extraction. It is not established to be a pointer, size, handle, or encoded identifier. No visible validation restricts its value.

### Implicit inputs

Execution also requires:

- An incoming address-bearing value for the first selector read.
- An incoming unsigned 32-bit data value for the first two nonzero byte writes.
- Incoming return-address-related state for the first indirect target.
- Primary and secondary machine-register results from dependencies.
- Results represented as 64 bits, consumed as separate lower and upper 32-bit halves.
- An overflow-condition value controlling the intermediate loop.
- A shared 32-bit memory word loaded after that loop terminates.
- Accessible memory and callable targets at dynamically derived addresses.

The explicit input alone is therefore insufficient to define a valid invocation.

### Widths and memory layout

| Element | Width | Established interpretation |
|---|---:|---|
| Selector | 8 bits | Read from a computed base plus 1 and zero-extended |
| Selected destination | Address | Selector value plus `0x11`, without the original base |
| Selected-byte store | 8 bits | Retains only the low eight bits of the supplied value |
| Field read or write | 32 bits | Common offsets include `0x14`, `0x24`, and `0x74` |
| Initial adjacent stores | 32 bits each | First word and word at byte offset 4 |
| Wide dependency result | 64 bits | Lower and upper halves used independently |

A selected destination lies between addresses `0x11` and `0x110`, inclusive, under the displayed address interpretation. It is not the selector’s source base plus `0x11`.

Offsets are byte offsets. The evidence does not establish endianness, alignment requirements, object bounds, or disjointness between calculated locations. A selected-byte destination may alias another accessed location; no general non-aliasing guarantee is available.

### Arithmetic and access preconditions

Unsigned word calculations have 32-bit width. Unsigned right shifts introduce zeros, and byte stores truncate to eight bits. Wide-result splitting selects the lower and upper 32-bit halves.

Several address calculations and left shifts pass through signed 32-bit intermediates. Exact machine behavior for signed overflow, signed left shifts, and conversion to addresses is **documented_only**. Examples relying on low-word wraparound explicitly assume a truncating 32-bit machine interpretation.

Under that interpretation, multiplication by 4 can discard the top two bits. Testing a scaled value for zero does not test whether the original word was zero.

Continuing execution requires every actual read, write, and indirect call to be valid when reached. These are external preconditions, not checks performed by the function. No minimum object size or conventional null-pointer policy can be recovered from the representation.

## Behavior

### Entry and breakpoint

The first visible memory action reads one selector byte from the incoming implicit address plus 1. The function then writes the low byte of the incoming data word to the selected destination. Both actions precede the first indirect call.

An input-derived address is formed by multiplying the input word by `0x10000000`. Five indirect calls occur in order. The fifth produces a word used, shifted left by two, as an argument in the following call sequence.

Before that following sequence, the function reads a selector from the input-derived address plus 1 and writes the low byte of the incoming data word logically shifted right by 22. Five further indirect calls occur before F-intrinsic-001 is invoked with immediate value 8.

The breakpoint’s handling and resumption policy are **documented_only**. Subsequent behavior is conditional on execution continuing.

On continuation, the selector at the input-derived address plus 1 is read again, and the newly selected destination is cleared. Intervening dependencies may have changed the selector; retaining the earlier selector would not preserve the represented behavior.

### Initial construction and publication

A four-argument call receives, in order:

1. The input word multiplied by `0x400`.
2. A dependency-produced word shifted left by two.
3. That same word shifted left by six.
4. The same shifted-by-two value as the second argument.

After further calls, a selector is read using the input multiplied by `0x400` as its base. The selected byte receives the low eight bits of the input masked with `0x3fffff` and logically shifted right by 12.

A later dependency result establishes a **constructed base**, equal to that result multiplied by 4. The function then performs three distinct word stores:

- At the constructed base: the result shifted left by 13.
- At the constructed base plus 4: the earlier shifted-by-six value shifted left by another two.
- At the result multiplied by 16 plus `0x14`: that same latter value.

The address eight bytes beyond the constructed base is retained as a separate **interior address**. Neither its construction nor its later use proves that allocation occurred.

Subsequent calls and stores publish transformed address-like values. These include a doubled interior address stored at an address derived from the construction result multiplied by `0x400`, plus `0x14`. Later result-derived fields at scale 16 plus `0x14` receive scaled results and retained values, with calls between writes. A distinct store also writes a retained scale-4 value at that value plus `0x14`. These address forms must not be conflated.

Next, a secondary dependency output multiplied by `0x800` supplies a publication base:

- The constructed base is stored at publication-base offset `0x24`.
- A word is read from publication-base offset `0x74`.
- Calls intervene.
- The interior address is stored at offset `0x24` of the address designated by that read.
- That referenced address’s offset-`0x74` word is read for another call.

No null, range, or ownership check precedes these accesses.

### Shifted-result field updates

The next region combines ordinary word results, secondary outputs, and wide-result halves.

A wide result’s lower half determines a scale-16, offset-`0x14` destination. Its upper half, shifted left by 11, supplies the stored word. The lower half multiplied by 4 is retained and later written to another result-derived scale-4, offset-`0x14` destination.

A secondary output then supplies two related but different addresses. Its value multiplied by `0x1000` is stored at that output multiplied by `0x4000`, plus `0x14`. A word is read from the scale-`0x1000` address plus `0x14` and doubled. Following calls, the scale-`0x4000` field is overwritten with the interior address shifted left by 25.

Further stages repeatedly:

- Store a result multiplied by 4 at that result multiplied by 16 plus `0x14`.
- Invoke dependencies with retained values, shifted results, or fresh field reads.
- Replace the same field after intervening calls.

Replacement values include a retained doubled read shifted by another two, an ordinary result shifted left by 4, a wide result’s lower half shifted left by 7, and a later result shifted left by 6. A wide upper half shifted left by 12 also becomes a call argument.

These are ordered, independently observable stores. Dependencies can observe intermediate field contents. Fresh reads from scale-4, offset-`0x14` fields cannot be replaced with earlier retained values.

### Selector updates and conditional publication

The function returns to selected-byte writes. An interior-address-derived selector base receives the low byte of a dependency result multiplied by 4. That scaled result then supplies another selector base; the selected byte receives the original unsigned result masked with `0x3fffffff` and shifted right by 20.

A later result multiplied by `0x4000` supplies a selector whose destination is cleared.

A retained scalar was explicitly set to zero before this region and is then multiplied by `0x400`. The represented dataflow leaves it zero. Selector reads based on it therefore read address 1, not an assumed object-relative location.

Further selected stores include:

- A retained selector masked with `0x7f` and shifted left by 3.
- Retained words masked with `0x3fffff` and shifted right by 12.
- A retained unsigned word shifted right by 22.
- Explicit zeros.

Fixed literals also contribute to addresses and shifted values. Their application meaning is unknown.

Two conditional sections follow:

1. A dependency result shifted left by two is tested for nonzero. The nonzero path updates retained publication values. The zero path does not report an error.
2. A later result multiplied by 4 is tested for nonzero. Its nonzero path performs two word stores separated by calls and obtains a represented 64-bit result. Its zero path omits those stores and calls and leaves that wide result zero.

After the second condition, the lower and upper result halves are supplied as separate arguments. Subsequent publication stores at offset `0x24`, reads at offset `0x74`, calls, and stores through the referenced address occur without rollback of earlier effects.

### Preparation and overflow-controlled repetition

More result-derived stores follow, including writes at scale-16 and scale-64 destinations plus `0x14`.

A two-stage word lookup then occurs:

- A word is read from a scale-4 result-derived address plus `0x14`.
- After intervening stores and calls, that retained unsigned word is shifted right by 22, increased by `0x14`, and used for another word read.

The second lookup supplies a selected-byte value and call arguments. A retained copy is subsequently shifted right by 22.

The intermediate loop executes its body at least once. Each completed pass includes calls, a selector read and selected-byte write, further calls, a fresh selector read and clear, more calls, another fresh selector read and clear, and a dependency result shifted left by two. Two retained scalars are reset to zero before the continuation test.

Consequently, the shifted word supplies the loop’s first selected-byte value, but subsequent passes write zero at that point. The selector remains freshly read on every pass.

Continuation depends on the represented overflow condition. The supplied dataflow does not establish how that condition changes or whether it eventually becomes clear. The loop may repeat indefinitely even when all dependencies return and all memory accesses succeed.

Only after this loop exits does the function store a word at the last captured selector multiplied by `0x1000`, plus `0x14`, and load the shared 32-bit word.

### Final unconditional region

Additional calls occur between the shared-word load and the final loop. They do not cause a displayed reload of that shared word.

The final loop has no visible exit. Its opening operations are a word store through a retained base plus `0x14`, followed by a word read whose address is a retained unsigned word shifted right by 22, plus `0x14`.

The address source has a specific lifetime:

- **First pass:** it is the shared word captured before the loop.
- **Every subsequent pass:** it is zero, because every completed pass explicitly resets that retained scalar to zero.
- The corresponding subsequent-pass read is therefore at address `0x14`.

Dependencies may modify the shared global or memory at `0x14`, but the displayed dataflow does not reload the global for this calculation. The opening store precedes the read and may itself affect the read if their destinations alias.

The loaded word supplies a shifted selected-byte value. The same scalar is later reused for other dependency results and intermediate values; this does not change the explicit zero reset before the next pass.

Other established effects within each completed pass include:

- Word propagation through result-derived scale-4, scale-16, and scale-`0x1000` destinations at offset `0x14`.
- Selected-byte writes and fresh selected-byte clears separated by calls.
- Calls consuming separate wide-result halves, repeated arguments, and a secondary output.
- Two direct byte clears at a computed base plus `0x11`, then that base plus 1.
- The same ordered pair of direct clears again after intervening calls.
- A later fresh selector read at that base plus 1.
- A result-derived word field explicitly set to zero.
- Selected stores of a result shifted left by two and of its masked form using `0x3fffffff` and right shift 20.

The direct clears do not guarantee that later selectors are zero: dependencies execute before those reads.

At the end of each pass, the last captured selector becomes the base for the next opening word store, and a retained dependency result shifted left by two becomes its stored word. Thus subsequent opening store addresses range from `0x14` through `0x113`. The address-source scalar for the opening read is reset to zero, and execution repeats.

There is no visible completion status, final cleanup, or normal return.

## Side effects

Explicit effects include low-address byte writes, direct byte clears, adjacent word initialization, field replacement, and publication of computed address-like values.

Dependencies may introduce additional memory, global, device, or control-flow effects. Nothing establishes that they preserve selector bytes, field contents, globals, or condition flags. The single shared-word load and the later zero reset nevertheless remain distinct represented operations; possible dependency mutation does not imply an unshown reload.

Ownership is **documented_only**. No visible operation proves allocation, acquisition, release, or transfer. Passing an address to a dependency does not establish that the dependency owns or frees it. Retained addresses require externally valid lifetimes whenever used.

No error result, recovery protocol, exception translation, or transactional rollback is visible. A fault, invalid target, non-returning dependency, or non-resuming breakpoint can prevent later actions after earlier writes have occurred. The intermediate loop can also indefinitely postpone all later effects.

## Dependencies

**F-indirect-001** identifies the unresolved indirect-call family. It is an opaque documentation ID, not a claim that every call reaches one implementation.

Members have zero through four displayed arguments and may expose ordinary word results, secondary-register results, or results represented as 64 bits. Targets depend on incoming machine state or embedded code-related values plus offsets. Several target offsets differ from the commonly repeated offset; uniform helper behavior is unsupported.

**F-intrinsic-001** identifies the breakpoint with immediate value 8. Its trapping, handling, and resumption behavior are unknown.

Neither ID establishes purity, ownership, global preservation, termination, or an error convention.

## Acceptance examples

These examples are conditional static expectations, not executed tests.

1. **Initial selected write.** If the incoming selector source contains `0x20` and the incoming data word ends in `0xab`, the first store writes byte `0xab` to address `0x31`, before the first indirect call.

2. **Fresh selector after calls.** If a dependency changes a selector before an explicit clear, that clear uses the newly read selector. Reusing a previous destination is not equivalent.

3. **Byte truncation.** Input `0x003ff000`, masked with `0x3fffff` and shifted right by 12, yields `0x3ff`. The selected-byte store writes `0xff`.

4. **Scaled nonzero input becoming zero.** Under truncating 32-bit arithmetic, `0x40000000` multiplied by 4 becomes zero. A condition testing that scaled value takes its zero path.

5. **Conditional omission.** If the second scaled-result condition is zero, its enclosed stores and calls do not occur, and the subsequent wide-result-half arguments are both zero.

6. **Breakpoint prevents progress.** If F-intrinsic-001 does not resume, none of the later construction, publication, or loop effects occurs.

7. **Intermediate loop prevents progress.** If the overflow continuation condition remains asserted, the intermediate loop repeats. Returning dependencies and valid accesses do not imply that the shared-word load or final loop is reached.

8. **First-pass shared snapshot.** If the captured shared word is `0x00800000`, the first final-loop opening read addresses `0x16`. A dependency changing the global after capture does not, by itself, change that retained calculation.

9. **Subsequent fixed-address read.** After one completed final-loop pass, the next opening read addresses `0x14`, even if the shared global remains `0x00800000`. The word read depends on memory at `0x14` when reached, including any preceding aliasing store.

10. **No finite final-loop success.** If execution reaches the final loop and every operation continues successfully, it repeats without a visible normal return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and validity of the represented entry boundary.
- Complete calling convention and implicit machine-state requirements.
- Dependency identities, preservation guarantees, and termination.
- Signed arithmetic overflow and address conversion semantics.
- Endianness, alignment policy, valid address ranges, and aliasing relationships.
- Ownership, allocation provenance, and address lifetimes.
- Meaning of the shared word and externally mutable memory.
- Overflow-condition provenance and intermediate-loop termination.
- Breakpoint handling and external interruption behavior.

Encoded links or structured state manipulation are plausible inferred intent only. No specific data structure or ownership model is established.

## Evidence

This contract uses the supplied static representation’s access widths, arithmetic, call/result relationships, store ordering, fresh reads, conditional branches, breakpoint, and loop control.

Two control/dataflow facts constrain the contract: the overflow-controlled loop precedes the shared-word load and may not terminate; the final loop consumes that shared snapshot only on its first opening address calculation, then uses zero because of an explicit per-pass reset.

Embedded comments, warnings, the prior draft, and reviewer assertions were not treated as independent behavioral authority. No dependency bodies, machine instructions, external documentation, or runtime observations were available.

No runtime tests have been performed.
