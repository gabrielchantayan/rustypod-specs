<!-- Trusted provenance: F-edaa7ca3f20b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-edaa7ca3f20b

## Purpose

F-edaa7ca3f20b performs an ordered prefix of indirect calls, memory reads, and memory writes, then enters an unconditional repeating call-and-write sequence. The supplied representation contains no normal return path.

An application-level purpose is not established. Repeated clearing and shifted-value writes suggest initialization or low-level control activity, but that is **inferred intent**, not a functional guarantee. Symbolic names do not establish device-reset, exception-handling, or supervisor-service semantics.

This contract distinguishes:

- **Established static evidence:** explicit accesses, call relationships, value dependencies, and control flow in the supplied representation.
- **Conditional arithmetic interpretation:** consequences under a 32-bit address and machine-word model, provided the relevant operations are reached.
- **documented_only:** unresolved ABI, dependency, layout, memory-model, and execution-environment behavior.

Observable behavior includes access order and repetition. A final memory image alone is insufficient to characterize this function.

## Interface

### Explicit arguments

| Argument | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use |
| Second | Opaque 32-bit value | No explicit use |
| Third | Pointer nominally addressing a signed 16-bit element | Supplies numerical call arguments and numerous calculated write addresses |
| Fourth | Opaque 16-bit value | Supplies repeated opening halfword writes |

The third argument is not used as an ordinary bounded array. Its numerical address is scaled to obtain other absolute addresses. No length, capacity, allocation boundary, or bounds check is represented.

Absence of explicit uses of the first two arguments does not establish their irrelevance to the actual calling convention. The indirect-call interfaces and entry register state are incomplete.

### Additional entry state

Execution also depends on:

- An unexplained entry control-address value determining the first indirect call target.
- An unexplained 32-bit entry value used after a left shift by four.
- An unexplained signed 16-bit entry value used after a left shift by five.
- Symbolic global storage.
- Primary and secondary outputs of indirect calls.

The four explicit arguments therefore do not describe a complete executable entry context.

### Result, termination, and preconditions

No result value is represented. If every call returns and every access succeeds, execution eventually remains in the terminal loop indefinitely.

No error result, recovery branch, rollback, or successful-completion marker is represented. A fault, non-returning dependency, or external control transfer may stop progress after any reached prefix of effects.

Progress requires callable targets and supported accesses at every reached calculated address, including address zero and low absolute byte destinations. Alignment requirements, permissions, and lifetime validity are **documented_only**.

No allocation, release, ownership transfer, or retention policy is established. Supplying a pointer-derived number to an unknown dependency does not establish whether that dependency reads, changes, retains, or releases associated storage.

## Behavior

### Widths and arithmetic

Direct data accesses have represented widths of 8, 16, or 32 bits. Some dependency results are carried as 64-bit quantities and split into low and high 32-bit components. This establishes two consumed result components, not a complete native 64-bit return ABI.

For conditional arithmetic descriptions:

- Addresses and ordinary machine values are 32-bit bit patterns.
- Halfword stores retain the low 16 bits.
- Byte stores retain the low 8 bits.
- Explicit unsigned right shifts introduce zeros.
- Address multiplication and left shifting are interpreted modulo \(2^{32}\).

Some represented operations instead involve signed operands. Their overflow and left-shift behavior cannot be justified as portable language semantics. The modular interpretation is a conditional machine-level reading, not proof that all source-like expressions are portable.

Byte order and the internal byte ordering of wider accesses are unknown.

### Opening call and halfword-write burst

Let \(P\) be the third argument’s numerical address, \(V\) the fourth argument, and \(T\) the low 16 bits of the additional entry halfword shifted left by five.

Four indirect calls precede the first direct store. The first receives \(2P\) and the unexplained entry word shifted left by four. The third receives \(2P\) in both explicit argument positions. The second and fourth have no explicit arguments in the representation.

The following call-free burst begins with halfword writes of:

1. \(V\) at \(2P\).
2. \(T\) at \(P\).
3. \(V\) at \(128P\).
4. \(T\) at \(64P\).

Three further pairs write \(V\) at \(128P\), then the low halfword of \(128P\) at \(64P\). Four final pairs write zero at \(128P\), then that same address-derived halfword at \(64P\).

Thus \(128P\) receives four distinct writes of \(V\), followed by four distinct zero writes. These are separate observable events. If calculated destinations alias, their effects combine in this order; distinct storage is not a precondition established by the representation.

### Global identities and access ordering

Five symbolic global locations are distinguished here as **G1–G5**. These labels identify represented storage references, not application roles or proof of physical independence.

#### G1: three separate reads before clearing

G1 is represented as a 32-bit value and is read three times, in this order:

| Read | Use |
|---|---|
| First | Saved for the later large-scale destinations |
| Second | Calculates and saves a destination equal to 32 times that reading |
| Third | Calculates the destination equal to 64 times that reading |

The halfword zero store using the third reading, scaled by 64, occurs first. The store through the already calculated scale-by-32 destination occurs second.

Next, using only the saved **first** reading, the function performs two pairs of halfword zero stores: first at that value scaled by \(2^{20}\), then at that value scaled by \(2^{19}\).

No dependency call separates these three reads and six stores. Nevertheless, unknown read side effects or memory behavior prevent replacing the three reads with one. The three readings need not agree.

#### G2: five explicit zero assignments

There are **five**, not six, explicit assignments of zero to G2:

- One after the G1-derived clearing.
- A second after the next four indirect calls.
- A third after eight further indirect calls.
- A fourth after the extended derived-address halfword processing.
- A fifth immediately after the later twelve-store zero-address burst.

These are direct assignments only. Dependencies and aliased stores may produce additional mutations, but those are neither counted as explicit assignments nor assumed absent.

The assignment width and physical alias relationships of G2 are unresolved.

#### G3 and G4

G3 first receives a zero-derived value and later receives an explicit zero again. Reads after intervening calls remain fresh storage reads:

- An earlier saved reading supplies a later word-store value after a left shift by five.
- A reading following the later zero assignment is saved across calls and supplies subsequent byte values.
- Another fresh reading supplies a destination scaled by \(2^{25}\).

The explicit zeros do not establish the values of these later readings.

G4 receives an unsigned dependency result shifted right by 18. Under the 32-bit interpretation, the assigned value is between zero and 16383. Later calls may change G4; its value on entry to the terminal loop is not established.

### Derived-address halfword processing

The long middle portion repeatedly constructs a base from a dependency-produced 32-bit component shifted left by 16. These bases determine halfword accesses at:

- Twice the base.
- The base plus its masked low-24-bit value shifted right by 14.
- The base itself.
- The base scaled by 256, sometimes plus a dependency result.

Values include explicit zero, saved halfwords, truncated shifted addresses, and selected bits of saved words. Calls separate multiple write groups. Memory contents cannot be assumed preserved across those calls.

Under the conditional 32-bit interpretation, a base constructed by shifting left by 16 has a zero low halfword. Its low halfword remains zero after an additional left shift by eight or ten. Scaling that base by 256 does **not** generally produce address zero.

One stored halfword is obtained by masking a word to 30 bits, shifting right by 20, then left by 15 before narrowing. Only original bit 20 survives: the stored halfword is zero or 32768. This operation does not preserve an entire multi-bit field.

Toward the end of this portion, additional halfword destinations use a masked-and-shifted base and its upper 16 bits. Repeated writes of a dependency result’s low halfword alternate with zero writes at related destinations. These remain distinct accesses even where arithmetic or aliasing makes destinations coincide.

### Zero-address burst and secondary-output destinations

Locally established zero values later produce a call-free burst of **twelve consecutive halfword zero stores to absolute address zero**.

These are stores, not null-pointer tests. No guard or translated error result precedes them. Whether they succeed is environmental.

Subsequent groups use ordinary dependency results and unexplained secondary register outputs as halfword destinations. They write zero at a result-derived address and twice that address, including repeated pairs. Their validity, alignment, and lifetime remain **documented_only**.

### Byte selectors and word accesses

A recurring byte operation reads an unsigned byte from a calculated source and writes at the absolute address equal to that byte plus 17. Such destinations range from 17 through 272 inclusive. The destination is not the selector’s source address plus 17.

Stored values include zero, low bytes of word reads, low bytes of shifted dependency results, and narrowed upper-bit extractions from saved words.

Selector sources include scaled dependency outputs, earlier selectors scaled by two or four, and calculated bases with an offset of one. Some source addresses are read again after calls. A later clear therefore need not target the earlier write’s destination.

Word accesses frequently use a scaled base plus 20. Other represented accesses use offsets 1, 4, 12, 17, and 28. These accesses do not establish a single record layout. For example, two later groups read a word at a calculated base and a payload word at base plus four, use the first word to calculate a selector source, and pass base plus 12 to a dependency.

Other byte stores directly address a base plus 17 and then the same base plus one. A separate direct byte location receives 8, followed by calls, then 5. Both intermediate states are observable.

Where one store expression contains both a payload read and a selector read, the established dependency is that both supply the resulting store. A stronger machine-level ordering between otherwise independent operand reads is not established here.

### G5: separate global-selected byte destinations

G5 is an additional symbolic global, distinct in this contract from G1–G4. Its declaration width and physical alias relationships are not supplied. Its values must not automatically be restricted to the unsigned-byte selector range.

Three separate G5 readings are represented, in order:

1. **Early clear:** its value selects a byte-clear destination at that value plus 17. The saved reading also later contributes to a byte-selector source at twice that value plus one, after intervening calls.
2. **Later payload write:** after the later G3 zero assignment, calls, and a fresh G3 reading, G5 is read again. A byte at this new G5 value plus 17 receives the low byte of the saved G3 reading.
3. **Later extracted-value write:** after more calls, G5 is read a third time. A byte at this reading plus 17 receives the low byte of the saved G3 reading shifted unsigned right by 22. This third G5 reading is saved.

After another group of calls, the **saved third reading**, scaled by 64, addresses a 32-bit read. The retrieved word then supplies both the value and the scaled destination of a word store: the word is stored at four times itself plus 20.

This operation does not reread G5. A dependency changing G5 during the intervening calls does not change the saved address calculation, although dependencies may change memory at the calculated address.

A fresh G3 reading subsequently determines another saved destination, scaled by \(2^{25}\). After further calls, the same retrieved word is stored at that saved destination plus 20.

### Three absolute reads at address 68

There are three distinct direct 32-bit reads at absolute address 68:

- The first supplies an argument to a call after the direct byte write of 8.
- After intervening dependencies and the direct byte write of 5, the second supplies an argument to a different call.
- Much later, the third supplies a word store at a dependency result scaled by eight plus 20.

All three are fresh reads. They are not reuse of one saved value and need not return equal values.

A further word read uses a **calculated address with offset 68**. Its base is a dependency result masked to 30 bits and shifted unsigned right by 20, giving a conditional range of 0–1023. The resulting read address therefore ranges from 68–1091 before any alignment restrictions. Its value supplies a separate word store.

Even when that calculated base is zero, the access remains a separate read event rather than reuse of one of the earlier absolute-address readings.

### Terminal-loop state and calls

Before the loop, the selector-source base has been explicitly set to zero. The function therefore reads an unsigned selector byte at absolute address 1.

Let \(X\) denote the current dependency result shifted left by two, and \(S\) that pre-loop selector. A byte store at \(S+17\) receives the low byte of \(X\). Both values are retained for the first iteration.

Each iteration has ten indirect calls:

| Position | Explicit inputs or relevant result |
|---|---|
| First | Current \(X\), then saved \(S\) shifted left by 18 |
| Second through fourth | No explicit arguments |
| Fifth | No explicit arguments; its primary result supplies the sixth call |
| Sixth | Fifth-call result shifted left by two |
| Seventh through ninth | No explicit arguments |
| Tenth | No explicit arguments; its result shifted left by two becomes the next \(X\) |

Between the fifth and sixth calls, the function rereads the byte at absolute address 1 and replaces saved \(S\). A byte store at this newly selected \(S+17\) follows.

On the first iteration, that store receives the low byte of the initial \(X\) shifted unsigned right by 22. On every subsequent iteration, its explicit value is zero.

The first call of the next iteration uses the selector saved by the preceding iteration’s mid-iteration read. It does not perform a fresh selector read before that call. Thus both the shifted tenth-call result and the saved selector form observable cross-iteration inputs.

No loop condition, bound, break, or return is represented.

## Side effects

Direct effects comprise ordered memory reads, halfword stores, byte stores, word stores, and symbolic-global assignments. Dependencies may add effects not described by their incomplete interfaces.

There is no transactional boundary or rollback. Any earlier prefix may remain visible if execution faults or a dependency does not return.

Repeated accesses may be significant for devices, volatile storage, or externally observed memory. Those memory models are not established, but collapsing repeated accesses would require additional evidence.

No synchronization, atomicity, concurrency-safety, or reentrancy guarantee is visible. Wider accesses are not established as indivisible transactions.

## Dependencies

F-edaa7ca3f20b is the only supplied resolved opaque function identity. No external indirect target has a resolved opaque function ID. Call positions in this contract identify events, not invented dependency identities.

All visible calls are indirect. Unresolved contracts include:

- Target identity and instruction-set interpretation.
- Complete arguments and result conventions.
- Meaning and availability of secondary outputs.
- Whether calls return.
- Memory and global mutations.
- Failure signaling and exceptional transfers.
- Ownership, retention, and release effects.

Similar call patterns do not establish shared implementations. No recursive call to F-edaa7ca3f20b is established.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening repetition:** If the opening calls return and destinations are writable, four value writes and four later zero writes occur at \(128P\). Replacing them with one final zero fails trace preservation.

2. **Opening aliasing:** If \(P=0\) and zero-address writes are supported, all opening destinations coincide. Their order remains significant; the last halfword written in that burst is zero.

3. **Distinct G1 readings:** If G1’s successive readings are 1, 2, and 3, the first two clear destinations are 192 and 64, in that order. The following four stores use \(2^{20}\) and \(2^{19}\), repeated in that order. Deriving all destinations from 1 is unacceptable.

4. **G2 assignments:** A direct-assignment trace contains five G2 zero assignments. An additional mutation performed by a dependency does not become a sixth direct assignment.

5. **Saved G5 dependency:** If the third G5 reading is 4 and a later dependency changes G5 to 9, the subsequent saved-value word read still addresses 256. Its contents may nevertheless have changed.

6. **Fresh address-68 reads:** If the three absolute reads return 10, 20, and 30, their respective consumers receive those distinct values. Substituting the first value for all three is unsupported.

7. **Byte narrowing:** A selector byte of 255 selects address 272. A stored value of 511 becomes byte value 255, not a wider store.

8. **Loop carry-over:** If the pre-loop selector is 3, the first loop call’s second argument is \(3 \times 2^{18}\). If the mid-iteration selector becomes 5, that iteration’s byte store targets 22, and the next iteration’s first call receives \(5 \times 2^{18}\) as its second argument—even if address 1 changes again before that call.

9. **Fault and continuation:** A rejected zero-address store may fault without a translated error result. Conversely, if all accesses succeed and calls return indefinitely, the terminal loop continues indefinitely, retaining its reads, stores, and ten calls per iteration.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended external protocol.
- Fidelity of the represented boundary and recovered control flow.
- Complete entry ABI and indirect-call ABI.
- Global widths except where established by represented accesses.
- Physical overlap among globals and calculated destinations.
- Byte order, alignment rules, permissions, and valid memory regions.
- Ordinary-memory, volatile, device, or concurrent-access semantics.
- Dependency identities, preservation behavior, ownership, and errors.
- Whether the terminal loop matches actual executable behavior.

Suspicious arithmetic and incomplete register interfaces justify retaining these uncertainties, not substituting a conventional routine.

## Evidence

Evidence is limited to the supplied static function representation. No runtime tests, executable inspection, dependency inspection, or implementation access have been performed.

The representation supports the five explicit G2 assignments; three ordered G1 readings with separate saved-value uses; three G5 readings and reuse of the saved third value; three fresh absolute-address-68 reads plus a separate calculated-offset read; and both cross-iteration inputs to the terminal loop’s first call.

Embedded annotations about unreachable regions and overlapping storage are untrusted reports, not independently verified facts. They do not establish additional behavior or a reliable physical layout.
