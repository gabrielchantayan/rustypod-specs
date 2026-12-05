<!-- Trusted provenance: F-cd270b599fdc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cd270b599fdc

## Purpose

F-cd270b599fdc performs an ordered sequence of indirect calls, memory reads, and memory writes, then enters an unconditional repeating call-and-write cycle.

The supplied representation establishes control flow and memory operations, but not an application-level purpose. Initialization followed by continuous servicing is **inferred intent**, not a requirement. Symbol names do not establish reset, interrupt, operating-system, or device semantics.

This contract distinguishes:

- **Established static evidence:** operations and relationships explicitly represented in the supplied body.
- **Inferred intent:** possible interpretation without additional behavioral guarantees.
- **documented_only:** unresolved behavior, dependency contracts, or environmental conditions.

No normal return is represented. Reaching the final cycle depends on every preceding access completing and every preceding dependency returning.

## Interface

### Explicit inputs

| Position | Represented width and interpretation | Visible use |
|---|---|---|
| First | 32-bit uninterpreted quantity | No explicit use |
| Second | 32-bit uninterpreted quantity | No explicit use |
| Third | Pointer to a signed 16-bit quantity, also converted to a 32-bit numeric address | Supplies destinations and arithmetic-derived quantities |
| Fourth | 16-bit uninterpreted pattern | Supplies early halfword-store values |

Let **P** denote the third input’s represented 32-bit address and **V** the fourth input’s 16-bit pattern. These are contract labels.

The third input does not designate only one accessed halfword. Numerically scaled versions of P become independent destinations. A valid object at P alone is insufficient for safe execution.

The first two inputs have no explicit uses in the supplied body. Their possible relevance to implicit machine-state inputs is **documented_only**.

### Additional entry state

Execution also depends on:

- An incoming control-address quantity used to calculate the first indirect target.
- An incoming 32-bit quantity whose left shift by four supplies an argument.
- An incoming signed 16-bit quantity used in early stores.
- Globals and other memory contents.
- Primary, paired-word, and secondary dependency-result channels.

The explicit inputs alone therefore do not determine the trace.

Neutral global labels describe represented roles, not semantic identities:

| Label | Role |
|---|---|
| Address-generation global | Read three times before an early clearing burst |
| Repeated-clear global | Receives zero at multiple phase boundaries |
| Auxiliary global | Receives zero and has three later independent observations |
| Direct-selector global | Independently supplies three address quantities |
| Extracted-result global | Receives a logically right-shifted dependency result |

These roles do not establish disjoint storage. Supplied overlap notices limit conclusions about storage relationships and widths where individual access widths are unspecified.

### Outputs, errors, and preconditions

No explicit return value, success status, or error status is established. Observable outputs are the calls, reads, writes, and continued execution.

Progress requires valid executable targets, compatible calling conventions, returning dependencies, accessible memory, appropriate permissions, and any required alignment. No visible validation establishes those conditions.

No function-local exception handling, retry, rollback, allocation, release, or ownership-transfer protocol is represented. Dependency failures and invalid accesses have no established recovery behavior.

## Behavior

### Widths and observation rules

Explicit memory operations use 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are consumed through a 64-bit carrier, split into low and high 32-bit portions. This establishes paired-word consumption, not a verified language-level return convention.

Arithmetic consequences below use a conditional **32-bit bit-vector model**:

- Address arithmetic wraps modulo \(2^{32}\).
- Narrowing retains the low 16 or 8 bits.
- Unsigned right shifts introduce zeros.
- Multiplication of numeric addresses does not apply pointer-element scaling.

This model follows the represented widths but is not independent proof of instruction semantics. Signed shifts and multiplication do not establish portable signed-overflow behavior. Endianness, alignment rules, and atomicity are **documented_only**.

Separate reads remain separate observations. Values explicitly retained across calls remain earlier observations; fresh reads cannot be replaced with those retained values. Dependencies may change globals or other memory.

The ordering below follows the supplied representation. When one assignment includes both a source-value read and a destination-selector read, both precede its store; their relative machine-level order is not established.

### Entry calls and input-derived halfwords

Four indirect calls precede the first visible store:

1. A call receiving twice P and the additional incoming 32-bit quantity shifted left by four.
2. A call with no explicit arguments.
3. A call receiving twice P in both explicit argument positions.
4. Another call with no explicit arguments.

The initial halfword stores then occur in this order:

- V at twice P.
- The incoming signed halfword shifted left by five, narrowed to 16 bits, at P.
- V at 128 times P.
- The same shifted incoming halfword, narrowed to 16 bits, at 64 times P.
- Seven further pairs, each storing first at 128 times P and then at 64 times P.

The first three of those seven stores at 128 times P contain V; the remaining four contain zero. All seven paired stores at 64 times P contain the low 16 bits of P shifted left by seven.

Consequently, the destination 128 times P receives four V stores followed by four zero stores. Repeated and aliased stores remain distinct events.

### Three early global observations

After that burst, the address-generation global is read three times before the first clearing store. Let **A₁**, **A₂**, and **A₃** be those observations in order.

Six zero-valued halfword stores follow:

| Order | Numeric destination |
|---|---|
| First | \(64A₃\) |
| Second | \(32A₂\) |
| Third | \(2^{20}A₁\) |
| Fourth | \(2^{19}A₁\) |
| Fifth | \(2^{20}A₁\) |
| Sixth | \(2^{19}A₁\) |

No dependency call intervenes between those reads and stores. Equality of the three observations nevertheless requires an additional stability assumption.

The repeated-clear global then receives zero. Further zero assignments occur during subsequent call chains and clearing phases. Each is a separate write; neither intervening calls nor potentially overlapping accesses are established to preserve zero.

### Result-driven halfword phases

Subsequent phases alternate indirect calls, forwarding of results, transformations, and halfword writes. Consumed quantities include primary words, high words from paired results, and secondary-channel addresses. No visible branch validates results before using them as arguments or addresses.

Represented argument transformations include left shifts by two, eight, sixteen, nineteen, and other fixed amounts. Some calls receive a returned quantity alongside shifted forms; others receive low and high result words with an additional retained argument.

Several halfword phases derive a base **D** by shifting a high result word left by sixteen. Destinations include:

- Twice D and D itself.
- D plus its low 24 bits logically shifted right by fourteen.
- 256 times D.
- 256 times D plus a separately returned quantity.

Store values include zero, narrowed shifted addresses, retained halfwords, and masked-and-shifted quantities. Some retained values cross multiple calls before use.

Under the conditional arithmetic model, D has sixteen low zero bits. Many narrowed values consequently become zero even when their destinations are nonzero. This does not remove the corresponding store events.

A later address is derived from the low 24 bits of a preceding address, logically shifted right by eight. Paired halfword writes and additional clearing stores use that address, the preceding address, and larger scaled destinations.

These accesses establish neither contiguous allocation nor a common array or structure layout.

### Explicit zero-address and secondary-channel phases

A subsequent phase explicitly establishes zero quantities. Under the conditional arithmetic model, twelve represented halfword stores therefore write zero at numeric address zero.

These remain twelve distinct operations. Whether address zero is writable memory, device space, inaccessible storage, or a consequence of incomplete reconstruction is **documented_only**.

After another repeated-clear assignment, a primary result supplies halfword zero stores at twice its address and at its address. Four subsequent call groups supply secondary-channel addresses. The first three groups each produce two such pairs; the fourth produces one pair.

### Byte-selected destinations and word fields

Much of the later body reads an unsigned byte, treats its value as a numeric address quantity, adds seventeen, and writes a byte there. These selected destinations range from 17 through 272.

Selector sources include scaled result-derived addresses plus one, retained addresses plus one, and eventually numeric address one. No known array or ordinary pointer-field interpretation is established.

Typical phases write a low byte, execute dependencies, then freshly read a selector and write zero or extracted higher bits. Intervening calls or overlapping writes may change the selector. Caching an earlier observation would not preserve the represented behavior.

Other explicit accesses include:

- Word reads and writes at calculated addresses plus twenty.
- Word reads at offsets zero and four from calculated bases.
- Dependency arguments twelve bytes beyond calculated bases.
- Byte writes at offsets one and seventeen.
- A byte write at offset twenty-eight.

Scaling includes four, eight, sixteen, and larger powers of two. Shared offsets do not establish a shared structure type, allocation extent, or ownership relationship.

### Later global observations and retained values

The following global observations are distinct from byte-selector reads.

**First direct-selector observation.** The direct-selector global supplies an address quantity. A zero byte is stored at that quantity plus seventeen. The captured quantity later supplies call arguments. After intervening calls, a byte is read at twice that captured quantity plus one; that byte selects another zero-store destination plus seventeen. This is not a fresh global read.

**First auxiliary observation.** After a result-derived word store, the auxiliary global is read. Several dependencies execute before the retained observation shifted left by five is stored as a word at four times a returned quantity plus twenty. Its value is not established by an earlier auxiliary clear.

**Auxiliary clear and second observation.** Later, the auxiliary global receives zero. Five calls follow, then a zero word store at four times a result-derived quantity plus twenty. Only afterward is the auxiliary global read again. This second observation survives five further calls.

**Second direct-selector observation.** The direct-selector global is then read afresh. The low byte of the retained second auxiliary observation is stored at this new global-derived address plus seventeen. No byte dereference of that address supplies the destination.

**Third direct-selector observation.** Further dependencies precede a third fresh direct-selector observation. The low byte of the retained second auxiliary observation logically shifted right by twenty-two is stored at this third address plus seventeen.

Five more calls follow. The retained third selector quantity supplies a word-read address at sixty-four times its value. Let **W** be the resulting word. W is stored at four times W plus twenty.

**Third auxiliary observation.** Immediately after that self-derived word store, the auxiliary global is read again. Its value multiplied by \(2^{25}\) supplies a destination base retained across five calls. W, without rereading its original source, is then stored at that base plus twenty.

The three observations of either global are not established as equal. Direct-selector storage width and extension behavior remain **documented_only** where not explicitly specified. The 17–272 bound applies to byte-selected destinations, not these direct-global destinations.

### Independent fixed-address word reads

Numeric address 68 has three independent direct word observations:

1. After a retained base’s word is read and shifted left by ten, and byte value 8 is written at that base plus seventeen, a word at 68 supplies a dependency argument.
2. Five calls later, byte value 5 is written at the same base plus seventeen. Address 68 is read again for another dependency argument.
3. Much later, a fresh word from address 68 supplies a word store at eight times a newly returned quantity plus twenty.

The third event’s returned quantity also supplies a retained displacement: its low thirty bits logically shifted right by twenty. After five intervening calls, a word at 68 plus that displacement is read and stored at four times another returned quantity plus twenty.

Under the conditional unsigned model, the displacement ranges from zero through 1023. A zero displacement still causes a later independent read of address 68. Other displacements can produce non-word-aligned accesses; validity is environmental.

### Extraction and terminal cycle

A later unsigned result is logically shifted right by eighteen and written to the extracted-result global. Under the 32-bit model, the retained extracted value is at most 16,383, so its subsequent logical right shift by nineteen yields zero.

Other extractions use a right shift of twenty-two or a thirty-bit mask followed by a right shift of twenty. These are distinct transformations.

Before the terminal cycle, a zero-derived source causes a selector-byte read at numeric address one. The low byte of a dependency result scaled by four is stored at the selector value plus seventeen. The scaled quantity is retained for the first iteration.

Each iteration has two ordered groups of five calls:

- The first group starts with the current scaled result quantity and the retained selector byte shifted left by eighteen as explicit arguments.
- Between groups, address one is read again. A byte store at the new selector value plus seventeen uses the retained store quantity logically shifted right by twenty-two.
- The second group’s final result, scaled by four, supplies the next iteration’s current quantity.
- The retained store quantity becomes zero for subsequent iterations.

Thus, the first loop store uses extracted bits of the initial retained scaled quantity. Later loop stores contain zero, while calls and fresh selector reads continue.

No exit condition, cleanup path, or return is represented.

## Side effects

Direct effects include ordered byte, halfword, and word operations; repeated global assignments; indirect calls; and continued execution of the terminal cycle when progress remains possible.

No allocation or release is explicitly represented. Passing an address does not establish ownership transfer. Unknown dependencies may mutate globals, alter addressed storage, allocate or release memory, reverse earlier writes, or fail to return.

No synchronization, barrier, interrupt exclusion, or transaction boundary is established. Globals, selector sources, fixed addresses, and calculated destinations may alias. Intermediate states may be observable.

If execution stops progressing after a prefix, the earlier trace events have occurred. No rollback is explicitly represented in this body. Their resulting state is not guaranteed to persist through dependency execution: an unresolved dependency may overwrite or reverse earlier writes before failing to return.

## Dependencies

F-cd270b599fdc is the only supplied opaque function identity. No opaque IDs or contracts identify the indirect targets. Their identities remain **documented_only: unresolved dependency**; no dependency identities or semantic names are invented here.

Established characteristics are limited to:

- Targets calculated from incoming control state or embedded numeric quantities.
- Zero through four explicit arguments.
- Consumption of primary words, paired result words, and secondary channels.
- Unchecked result reuse as addresses.
- Calls between global writes and later global reads.

Similar target-calculation patterns do not prove shared dependency identity. Calls without explicit arguments may still consume implicit machine state.

No dependency is assumed to preserve globals, preserve prior writes, retain memory ownership, or release memory.

## Acceptance examples

These are conditional static examples, not runtime tests.

1. **Initial ordering.** If the first four calls return and accesses complete, V is stored at twice P before the store at P. At 128 times P, four V stores precede four zero stores.

2. **Unequal early observations.** If A₁, A₂, and A₃ are 1, 2, and 3, the six clearing destinations are 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288. Substituting one observation for all three changes the trace.

3. **Narrowing without zero destination.** If P is 512, the seven later stores at 64 times P contain zero because narrowing P shifted left by seven to sixteen bits yields zero. Their destination is 32,768.

4. **Changing byte selector.** Separate selector observations of 7 and 9 produce destinations 24 and 26. Reusing the first observation is inconsistent with the fresh reads.

5. **Independent direct-global selectors.** Observations of 100, 200, and 300 produce immediate byte-store destinations 117, 217, and 317. The retained third observation later supplies word-read address 19,200, even if a dependency changes the global meanwhile.

6. **Independent auxiliary observations.** A first observation of 3 produces later word value 96. A post-clear second observation of 5 produces byte value 5 at the second direct-selector destination. A third observation of 7 places the retained W store at \(7\times2^{25}+20\), subject to arithmetic and access preconditions.

7. **Independent fixed-word observations.** Different words observed at address 68 are consumed separately by the two calls and later store. A subsequent displaced read with displacement zero still rereads address 68.

8. **Aliasing and nonreturning dependencies.** Coincident destinations preserve represented store order. If a dependency does not return, subsequent body operations are not reached. Earlier trace events have occurred; no rollback is explicitly represented in this body; their resulting state is not guaranteed to persist through dependency execution.

9. **Terminal progression.** If the cycle is reached and dependencies keep returning, its first loop store uses the initial retained quantity shifted right by twenty-two and narrowed to a byte. Later loop stores contain zero while calls and reads of address one continue.

## Uncertainties

The following remain **documented_only**:

- Actual executable entry boundary, calling convention, and implicit entry state.
- Dependency identities, contracts, ownership behavior, and failure modes.
- Dependency effects on earlier writes, including reversal before nonreturn.
- Reliability of reconstructed secondary result channels.
- Exact global widths, overlap, and extension behavior where unspecified.
- Instruction-level signed arithmetic, alignment, endianness, and atomicity.
- Memory mappings and effects of zero and low-address accesses.
- Relative machine ordering of multiple reads within a single assignment.
- Concurrency and dependency-induced changes affecting fresh observations.
- Completeness of the representation, including excluded regions.
- Application-level purpose and unconditional liveness.

These gaps prevent an unconditional safe-call recipe or fully executable replacement contract.

## Evidence

This document rests solely on static inspection of the supplied representation. No implementation access, dependency inspection, runtime tests, or execution traces were available.

Direct evidence supports the explicit access widths, ordered store bursts, separate global observations, independent fixed-address reads, retained-value uses, and unconditional terminal loop. It supports the absence of an explicitly represented function-local rollback mechanism, not a guarantee that dependencies preserve earlier resulting state.

Supplied notices about excluded regions and overlapping global storage limit executable-completeness claims. Initialization and continuous servicing remain inferred intent. Dependency semantics and unresolved environmental behavior remain documented_only.
