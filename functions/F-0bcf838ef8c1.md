<!-- Trusted provenance: F-0bcf838ef8c1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0bcf838ef8c1

## Purpose

F-0bcf838ef8c1 performs an ordered sequence of indirect calls, byte accesses, 32-bit accesses, a software breakpoint, conditional effects, and looping state transitions. No application-level purpose is established.

Repeated offsets and scaled addresses suggest structured state manipulation. That is **inferred intent**, not evidence of allocation, serialization, initialization, traversal of a particular container, or cleanup.

There is no visible normal-return path. If execution passes the earlier accesses, calls, breakpoint, and condition-controlled loop, it enters an unconditional outer loop. Faults, dependency behavior, or breakpoint handling may prevent reaching that loop.

This contract describes established static behavior conditional on the supplied representation accurately reflecting execution. It does not supply missing dependency semantics.

## Interface

### Explicit input

One unsigned 32-bit word is visible.

The word contributes to:

- An address formed by multiplication by \(2^{28}\).
- An address and a dependency argument formed by multiplication by \(2^{10}\).
- A byte payload extracted from bits 12–19.

No range validation is visible. The input is not established as a pointer, size, handle, or identifier.

### Implicit inputs

Behavior also depends on:

- An entry word supplying the first byte payload and, later, bits 22–29.
- An entry address supplying the first selector byte.
- Incoming linkage state used to form the first indirect target.
- An incoming overflow condition used by the intermediate loop.
- Existing memory at all accessed addresses.
- A global 32-bit word read before the outer loop.
- Ordinary, paired, and additional register-width results exposed by unresolved calls.

The supplied representation does not establish a conventional calling interface for all this state. The explicit word alone is not a complete invocation contract.

### Outputs and completion

There is no explicit returned value or visible successful completion.

Observable outputs are memory accesses, indirect control transfers and their arguments, breakpoint execution, and control-flow behavior. No status code, output extent, rollback guarantee, or terminal memory state is established.

### Widths and arithmetic

| Quantity | Established representation |
|---|---|
| Selector loads | Unsigned 8-bit |
| Byte stores | Low eight bits of the payload |
| Explicit input, ordinary words, address calculations | 32-bit |
| Selected call results | 64-bit representation consumed as low and high 32-bit halves |

Address and bit-pattern arithmetic is interpreted modulo \(2^{32}\): multiplication, addition, and left shift retain their low 32 bits. This is the machine-width interpretation, not a claim that every signed expression in a reconstructed language has defined language-level semantics.

Unsigned right shifts are logical. Byte loads are zero-extended before subsequent arithmetic.

Endianness, alignment requirements, address-space accessibility, and the authoritative calling convention remain **documented_only**.

## Behavior

### Selector access and ordering rules

A selector-based write consists of an unsigned byte read at a specified base plus 1, followed by a byte store at the zero-extended selector plus 17.

The destination lies between addresses 17 and 272 inclusive. It is not the selector base plus 17. A selector of 255 produces address 272; the addition is not reduced to eight bits.

Each displayed selector access is fresh unless a loaded selector is explicitly retained. Calls, earlier writes, and aliasing may change the selector between accesses. A clear following a nonzero write need not use the same destination.

The function also performs direct byte clears at a computed base plus 17 and plus 1. These do not load selectors.

Word offsets described below are byte offsets. A store at a base plus 20 writes one 32-bit word, without establishing an object boundary or alignment guarantee.

### Entry, input-dependent writes, and breakpoint

The first visible memory effect reads the selector at the implicit entry address plus 1 and writes the low byte of the implicit entry word to selector plus 17. This precedes the first dependency call.

The function forms the explicit input multiplied by \(2^{28}\), then performs five indirect calls. The first target is linkage-derived; the following targets use fixed anchors. It next reads the selector at that input-derived base plus 1 and writes bits 22–29 of the implicit entry word.

Another five-call sequence follows. Its first call receives four times the preceding ordinary result. The function then executes a software breakpoint with immediate value 8.

All subsequent behavior requires execution to resume. On resumption, a fresh selector read at the same input-derived base supplies a zero-byte store. The pre-breakpoint selector cannot replace this read.

The next call receives, in order:

1. The explicit input multiplied by \(2^{10}\).
2. Four times the last ordinary result obtained before the breakpoint.
3. Sixty-four times that result.
4. Four times that result again.

After further calls, a selector based on the input multiplied by \(2^{10}\) receives the low byte of:

\[
(\text{input}\mathbin{\&}\texttt{0x003fffff})\gg12.
\]

The stored byte therefore contains input bits 12–19.

### Initial word state and call-separated updates

A subsequent ordinary result establishes an initial base equal to four times that result. The function writes, in order:

- The result shifted left by 13 at the initial base.
- A retained earlier scaled result at the initial base plus 4.
- The same retained value at sixteen times the result plus 20.

The initial base plus 8 is retained separately. Neither address is proven to identify allocated storage.

Further calls separate repeated word stores. Visible destination families include four, sixteen, sixty-four, \(2^{10}\), \(2^{12}\), and \(2^{14}\) times result-derived words, followed by offset 20. Payloads include:

- Twice the retained initial-base-plus-eight address.
- Four times ordinary results.
- Previously retained scaled results.
- A paired result’s high half shifted left by 11.
- An additional register-width result multiplied by \(2^{12}\).
- The initial-base-plus-eight address shifted left by 25.
- A previously loaded word shifted left and subsequently multiplied by four.
- Ordinary results multiplied by 16, 64, or 128.
- Results shifted left by 30.

Some destinations are written repeatedly with calls between writes. These are separate effects, not interchangeable with a single final store. Some word reads occur between a store and the next call and contribute shifted dependency arguments.

Two linking-shaped sequences occur:

- Store the initial base at offset 36 of a base formed from an additional result multiplied by \(2^{11}\), then read that base’s offset-116 word.
- After calls, store the initial-base-plus-eight address at offset 36 of the loaded word treated as a base, then read its offset-116 word for a dependency argument.

The offsets and payloads are established; a list, tree, ownership relation, or valid object layout is not.

### Byte phase and scaled-result decisions

The next phase interleaves calls with selector-based writes. Payloads include the low byte of four times a result, masked words shifted right by 20 or 12, zero, and a retained selector masked with `0x7f` and shifted left by three.

Selector bases include scaled results, scaled retained selectors, and fixed-anchor-derived values. One base is explicitly formed from a retained zero multiplied by \(2^{10}\); its selector read therefore accesses address 1. No null-address guard is visible.

The first decision tests whether four times an ordinary result is nonzero after 32-bit truncation:

- On zero, retain the earlier computed value and select a zero byte-source word.
- On nonzero, replace the retained value with the scaled result and select an alternate computed byte-source word.

Calls and another selector-based clear follow. The selected byte-source word later supplies bits 22–29 for a byte write.

The second decision likewise tests a result multiplied by four, not the unscaled result:

| Effect | Scaled result is zero | Scaled result is nonzero |
|---|---|---|
| Conditional offset-20 stores and calls | Skipped | Performed |
| Retained value | Preserved | Replaced with this scaled result |
| Selected paired result | Both halves zero | Obtained from a conditional call |
| Target of the following halves-consuming call | F-U002 | F-U003 |

The nonzero path stores the scaled result at sixteen times the unscaled result plus 20, performs calls, then stores that scaled result at four times a later result plus 20. A further call receives four times that later result and produces the selected paired result.

The following call receives the selected low half first and high half second. Its target is also branch-dependent: the zero path retains one fixed target anchor, while the nonzero path leaves a different fixed target anchor. F-U002 and F-U003 denote these distinct target selections; equivalent behavior is not assumed.

Further calls precede an offset-36 store and offset-116 read. After another call sequence, the selected retained value is stored at offset 36 of the loaded base, whose offset-116 word is then supplied to another call.

### Dependent reads and intermediate loop

Later, the function loads a word at four times a result plus 20. Calls intervene before a subsequent store and the second dependent read. That second read uses the first loaded unsigned word shifted right by 22, plus 20.

After more calls, the low byte of the second loaded word is written through a selector. The word is also used in shifted dependency arguments and is shifted right by 22 to establish the intermediate loop’s initial byte-source word.

If reached, the intermediate loop executes its body at least once. Each iteration includes, in order:

- Calls producing an ordinary result.
- A fresh selector read and byte write using the current byte-source word; this selector is retained.
- Calls and a fresh selector-based zero write.
- A call receiving the retained selector.
- Further calls and another fresh selector-based zero write.
- Calls producing a result that is multiplied by four.
- An explicit reset of the byte-source word to zero.

Continuation depends on the represented incoming overflow condition. No explicit update to that condition is visible. A false continuation condition permits exit after one body execution; a persistently true condition can prevent exit indefinitely.

On exit, the final scaled result is stored at the last retained selector multiplied by \(2^{12}\), plus 20. The global word is read next, before the remaining pre-outer-loop calls. Its value at this read—not its entry value—seeds the outer loop.

### Outer-loop initialization

The first outer iteration begins with:

- An opening-store base equal to four times the final ordinary result from the pre-loop call sequence.
- An opening-store payload equal to the final scaled result from the intermediate loop.
- A shifted-address seed equal to the global word just read.
- An opening dependency argument equal to the opening-store base.
- The selector base retained from the preceding phase.

The opening-store base and opening dependency argument initially match, but their later recurrence differs.

### Outer-loop effects and recurrence

Each iteration begins by storing the opening payload at the opening-store base plus 20. It then reads a word at:

\[
(\text{shifted-address seed}\gg22)+20.
\]

The first dependency call in the iteration receives the retained opening dependency argument. Calls then produce a paired result. Four times its low half is retained, and a selector-based byte write stores the low byte of the newly loaded word shifted right by 22. The paired result’s high half is separately passed to a dependency.

The remaining body preserves these ordered effect groups:

1. Calls followed by a fresh selector-based zero write.
2. More calls and scaled offset-20 stores, including a store using the retained paired-low-derived word multiplied by \(2^{12}\).
3. A word store at four times a result plus 20.
4. A selector write using a masked word shifted right by 20.
5. Calls consuming high result halves and paired halves, followed by fresh selector-based clears.
6. Further \(2^{12}\)-scaled and four-times-result offset-20 stores, interleaved with calls, masked byte writes, and selector-based clears.
7. Additional result-derived word stores, including repeated stores of retained scaled results.
8. Two direct byte clears: computed base plus 17 first, computed base plus 1 second.
9. Calls, then repetition of those same two direct clears in the same order.
10. Calls producing a late result; four times this result becomes the next opening dependency argument. A word store at sixteen times that result plus 20 receives an earlier result shifted left by 31.
11. A word read at a masked, right-shift-derived address plus 20, followed by calls. An ordinary result from this call sequence is retained for the next opening-store payload.
12. Further calls and a 32-bit zero store at four times a result plus 20.
13. Calls producing a word whose four-times value supplies a selector-based byte write.
14. More calls, then a fresh selector read and a byte write containing the low byte of that word masked with `0x3fffffff` and shifted right by 20.
15. Final calls, an explicit reset of the shifted-address seed to zero, and formation of the next opening-store payload.

The direct-clear base is a result multiplied by \(2^{30}\). Under 32-bit arithmetic, it is one of `0x00000000`, `0x40000000`, `0x80000000`, or `0xc0000000`. It also becomes the selector base used by the late byte writes and retained into the next iteration.

Every completed iteration establishes these transitions:

| Carried state | Value for the next iteration |
|---|---|
| Shifted-address seed | Zero |
| Opening-store base | Zero-extended selector byte loaded for the iteration’s final byte write |
| Opening-store payload | Four times the ordinary result retained in group 11 |
| Opening dependency argument | Four times the late result identified in group 10 |
| Selector base | The iteration’s direct-clear base |

Consequently, the global word seeds only the first iteration’s opening shifted-address read. Every subsequent iteration performs that read at address 20. There is no loop-body reload of the global word.

Likewise, after the first completed iteration, the opening store targets the final retained selector plus 20, between addresses 20 and 275 inclusive. It does not continue using the initially established scaled base. The retained selector is the byte snapshot already loaded before the final calls; those calls do not cause an implicit reread.

The outer loop has no visible exit, cancellation check, traversal bound, or normal return.

## Side effects

Direct effects comprise byte reads and writes, 32-bit reads and writes, and the pre-loop global read. Indirect dependencies may add effects.

Access ordering matters. Calls may observe preceding stores or alter memory used by later reads. Repeated clears and fresh selector reads cannot be collapsed merely because an assumed final memory image would match.

No alias restrictions, atomicity guarantees, synchronization, or device-memory interpretation are established.

No ownership transfer or lifetime policy is visible:

- Scaled results are not proven allocations.
- Stored address-like values do not establish retention.
- Zero writes do not establish release.
- Dependencies are not known to preserve globals or retain, release, or invalidate memory.

Directly accessed storage must be accessible when accessed. No visible bounds checks, null checks, overflow reports, rollback, or recovery protect earlier effects. Invalid access, invalid control transfer, breakpoint handling, or dependency-specific behavior may interrupt execution.

## Dependencies

Only F-0bcf838ef8c1 has a resolved identity.

- **F-U001:** The otherwise unresolved indirect-call surface. This label does not assert one target or one signature.
- **F-U002:** The fixed target selected for the halves-consuming call after the second decision’s zero path.
- **F-U003:** The different fixed target selected for that call after the nonzero path.

F-U002 and F-U003 identify distinct selected target addresses, not known semantic functions.

Visible calls have zero to four explicit arguments, ordinary results, paired results, or additional consumed register-width outputs. Absence of explicit arguments does not establish a parameterless interface. Paired-result notation does not establish a public 64-bit return ABI.

Targets use incoming linkage or fixed anchors with multiple displacements. Target validity, dependency identities, global preservation, memory effects, ownership, and error conventions remain **documented_only**. The breakpoint is a separate execution event.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **First effect:** With entry selector 5 and an entry word ending in `0xAB`, the first store writes `0xAB` to address 22 before any dependency call.

2. **Selector width:** Selector 255 produces byte destination 272, not 16.

3. **Fresh read:** If a dependency changes a selector from 3 to 9, a later selector-based clear targets address 26, not the earlier destination 20.

4. **Input extraction:** Input `0x000AB000` produces the input-dependent byte payload `0xAB`, if preceding execution completes.

5. **Scaled decision:** Result `0x40000000` multiplied by four becomes zero. The corresponding nonzero branch is skipped.

6. **Zero-path target and arguments:** When the second scaled decision is zero, conditional stores and calls are skipped, and F-U002 receives two zero halves.

7. **Nonzero-path target and arguments:** When that decision is nonzero and its conditional paired result has low half 7 and high half 9, F-U003 receives 7 followed by 9. Substituting F-U002 is not equivalent.

8. **Breakpoint interruption:** Permanent suspension at breakpoint 8 requires no subsequent clear or store.

9. **Intermediate-loop exit:** A false continuation condition permits one completed body execution before exit, not zero executions.

10. **First versus later shifted reads:** If the captured global seed is `0x00400000`, the first outer opening read targets address 21. After a completed iteration, the next opening read targets address 20, regardless of later changes to the global.

11. **Opening-store recurrence:** If an iteration’s final selector is 255, the next opening word store targets address 275. This uses the retained selector even if a final dependency subsequently changes selector memory.

12. **Direct-clear ordering:** Each direct-clear group clears base plus 17 before base plus 1, without selector indirection.

13. **No zero termination:** Zero-valued carried state does not authorize returning from the unconditional outer loop.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid input domain, and complete entry-state requirements.
- Authoritative ABI and fidelity of reconstructed indirect calls and register outputs.
- Dependency behavior, including differences between F-U002 and F-U003 beyond their distinct target selections.
- Memory map, alignment, endianness, access faults, alias restrictions, and ownership.
- Breakpoint handling and resumability.
- Meaning and mutability of the intermediate overflow condition.
- Semantic roles of the global word and fixed anchors.
- Reachability of every represented region.

These unknowns do not obscure explicit state transitions. In particular, the outer seed reset, retained-selector opening base, and branch-dependent target selection are established assignments and selections, not presumed dependency behavior.

## Evidence

**Established static evidence:** The supplied representation shows the widths, arithmetic, selector indirection, ordered access groups, breakpoint immediate, scaled-result decisions, branch-dependent indirect targets, intermediate loop, global read, and explicit outer-loop recurrence described above.

**Inferred intent:** Repeated offset-based accesses may manipulate structured state. No particular data structure or ownership model is required by the evidence.

**Evidence limitations:** The representation includes warnings about removed unreachable material and overlapping global symbols. No dependency implementations, authoritative ABI, memory map, or runtime traces were supplied.

No runtime tests have been performed. Acceptance examples state conditional consequences of static evidence, not observed execution.
