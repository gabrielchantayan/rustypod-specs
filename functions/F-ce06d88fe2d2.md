<!-- Trusted provenance: F-ce06d88fe2d2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce06d88fe2d2

## Purpose

F-ce06d88fe2d2 performs an ordered sequence of indirect calls, transforms machine-result values, updates scattered memory, and finally transfers control to an unresolved indirect target.

**Established static evidence:** the supplied representation shows no explicit parameters or returned value. Execution depends on incoming machine state, primary and secondary call results, fixed-address state, and values read through computed addresses. The direct-memory phase includes repeated writes, overlapping-width accesses, address-valued fields, and low absolute addresses.

**[INFERENCE] Intent:** some updates resemble linking interconnected records. No application purpose, record type, allocation model, or container invariant is established. Numeric constants resembling characters do not establish text output.

This contract specifies supported behavioral constraints without treating the supplied representation as independently validated executable behavior.

## Interface

### Inputs and outputs

There are no displayed explicit arguments. Implicit inputs include:

- Two incoming 32-bit machine-state values used in shifts.
- Incoming control state determining the first indirect target.
- Primary and secondary machine results from preceding calls.
- Fixed-address storage and memory reached through computed addresses.
- A late-read fixed stored address.
- An unresolved terminal control target.

There is no displayed status result or error object. The terminal target receives four arguments. If it returns normally, the function reaches its displayed return; its result is not visibly consumed.

Secondary results remain unconstrained where the actual calling convention is unavailable. A call with no displayed arguments does not establish that it preserves registers, globals, memory, or ownership.

### Widths and arithmetic

Explicitly typed memory operations distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Explicit unsigned-byte reads promote to unsigned 32-bit values without sign extension. Byte stores retain the low eight bits.

Some calls have results represented as 64-bit pairs. Their lower and upper 32-bit portions are consumed separately; extractions above bit positions 34, 36, and 44 refer to the pair, not merely its lower word.

Address calculations are represented using 32-bit quantities. Unless stated otherwise, numerical address formulas below use the **conditional low-32-bit interpretation**: arithmetic retains the low 32 bits. This does not establish that signed overflow or signed left shifts are defined in a corresponding source-language implementation.

Logical right shifts are distinguished from the late signed right shift. Byte order, alignment tolerance, and address-space mapping are not established.

**Fixed address 5 is a specific width exception.** Its named state is converted to an unsigned 32-bit value, but its declaration is absent. Neither an 8-bit memory read nor a range of 0–255 follows from that conversion. Its access width, original signedness, and resulting address-base range remain **documented_only**.

### Preconditions and ownership

Normal completion requires every reached target to be executable and calling-convention compatible, and every reached address to support its access width and direction. No visible checks enforce these requirements. Zero, small values, and arithmetic results can become addresses without validation.

Allocation, ownership transfer, release, lifetime, synchronization, and dependency preservation rules remain **documented_only**.

## Behavior

### Indirect-call phase

The first indirect call has no displayed arguments and uses incoming control state plus a displacement of 4,094 bytes. Subsequent intermediate targets are derived from embedded control-location values with the same displacement.

Calls occur in the displayed order. Many have no displayed arguments; others receive up to four. Recurrent argument transformations include:

- Logical right shifts by three and seven bits of incoming state.
- Left shifts by eight bits of primary results.
- Separate forwarding of upper result words.
- Masks selecting fields of several widths, followed by shifts.
- Explicit zero arguments and transformations of retained zero values.

A retained value explicitly initialized to zero remains zero through the displayed shifts. That dataflow fact does not establish preservation of unrelated machine state by dependencies.

No caller-side success test, retry, rollback, or alternate error branch is shown. Even calls whose displayed results are unused remain observable dependency invocations. Reaching the direct-memory phase requires every preceding call to return normally.

The precise per-site argument schedule is not exhaustively specified here; it remains **documented_only** for a complete call-trace oracle. No intermediate sites are assumed to share a callee or to be interchangeable.

### Direct-memory terminology

The following are contract labels, not source identifiers. Each denotes a retained value rather than an automatically refreshed memory reference.

| Label | Meaning |
|---|---|
| Shifted base | A retained primary result shifted left by 25 bits |
| Scaled base | Another retained primary result multiplied by \(2^{25}\) |
| Selector | A result shifted left by eight, masked to 15 bits, then logically shifted right by six |
| Small base | Twice the selector |
| Aligned value | A retained primary result shifted left by eight |
| Final pair | The last paired result before explicit direct writes |
| Fixed-derived base | The unsigned 32-bit conversion of the named state at address 5 |
| Retained link | The old word read at fixed-derived-base offset 84 |

Under low-32-bit arithmetic, the shifted and scaled bases are multiples of \(2^{25}\). The selector is a multiple of four from 0 through 508; the small base is a multiple of eight from 0 through 1,016. No corresponding small-range bound is established for the fixed-derived base.

### Initial writes, clearing, and sampling

The initial writes place the shifted base at offset 20 from the final pair’s upper word, then place that upper word’s low byte at shifted-base offset 9. A word destination formed by multiplying the final pair’s lower word by 256 and adding 84 receives the scaled base.

The byte at shifted-base offset 9 is then overwritten with the shifted base’s low byte. Under the conditional arithmetic interpretation, this second value is zero. Both writes remain distinct accesses.

The next ordered effects are:

- Clear the word at scaled-base offset 20.
- Sample an unsigned byte at scaled-base offset 5.
- Clear the word at small-base offset 20.
- Store the sampled byte, zero-extended, at scaled-base offset 52.
- Sample the word at scaled-base offset 20.
- Clear small-base offset 20 again.
- Write the sampled word’s low byte twice at small-base offset 21.

The word sample must not be replaced unconditionally with zero: intervening writes can alias it, and memory may have access-sensitive behavior.

The state at absolute address 5 is then read and converted to form the fixed-derived base. After that read, absolute address 1 receives the small base’s low byte. Fixed-derived-base offset 21 receives the selector’s low byte.

Scaled-base offset 17 receives the aligned value’s low byte; the previously sampled word’s offset-84 destination receives the aligned value; scaled-base offset 17 is then cleared. Only afterward is the retained link sampled from fixed-derived-base offset 84, before that field is overwritten with the earlier sampled word.

### Linking and fixed-address transitions before constants

The next region combines fields at offsets 9, 13, 20, 21, 36, 52, 68, 84, 100, and 116. Some field contents become address bases.

A scaled-base offset-116 sample supplies a destination whose offset 84 first receives twice the scaled base and later the aligned value. Small-base offset 116 is read twice within another linking update: one read supplies a stored value, and another supplies the destination base. Their relative evaluation order within that combined update is not independently established; they must not be collapsed into one sample.

The retained link is written twice to its own offset-36 field. Its low byte is also written twice at offset 9 from the scaled-base offset-116 sample, with other linking writes between the pairs.

Two fixed-address transitions occur before the constant-writing region:

1. After small-base offset 20 receives twice the scaled base, **absolute address 84 receives the 32-bit value twice the retained link**. Small-base offset 20 then receives the retained link twice.
2. Small-base offset 21 receives the low byte of four times the retained link twice. **Absolute address 21 then receives the low byte of the small base**.

Thus the address-84 update precedes the address-21 update. Neither is merely an unspecified write to a listed global.

Subsequent linking uses four and eight times the retained link as addresses or stored values. A doubled sample of small-base offset 116 feeds offset-68 fields. Explicit unsigned-byte samples at computed offset 5 are used as small address bases for offset-116 word reads. Self-valued offset-20 fields and repeated offset-84 updates are also shown.

For the later phases, define these additional retained quantities:

- **Branch word:** the offset-116 word reached using the second unsigned-byte sample at offset 5 from a base obtained through four-times-retained-link offset 4.
- **Doubled branch:** twice the branch word.
- **Quadrupled branch:** four times the branch word.
- **Adjusted base:** four times the retained link minus 150.
- **Working base:** four times the adjusted base.
- **Stored base:** the address value read from fixed storage after the constant sequence.

These labels describe address dependencies, not validated objects.

### Constants and repeated stores

The branch word determines three constant destinations. In order, the function writes:

- Byte value 58 at four times the branch word.
- Halfword value 58 at eight times the branch word.
- Word value 58 at quadrupled-branch offset 32.

At working-base offset 32, four word writes occur in order: 32, 47, a zero-extended byte sampled from working-base offset 4, and 32. The byte sample occurs after the first two writes.

The stored base is then read from fixed storage. Absolute address 96 receives word value 32 before the repeated-store region begins.

The initial group writes the quadrupled branch at offset 84 from eight times the retained link, the working base’s low byte at stored-base offset 25, the stored base’s low byte at working-base offset 17, and eight times the retained link at stored-base offset 52.

Subsequent displayed groups retain that four-access order, but their first destination uses eight times the adjusted base plus 84, and their final stored word is eight times the adjusted base. The two byte destinations and values remain as above.

These are distinct displayed accesses, not evidence of a runtime loop. Their exact multiplicity is **documented_only** in this contract; it is not replaced with one equivalent final-state update.

### Post-repetition samples and absolute address 58

Immediately after the repeated stores, the following order is established:

1. Sample the word at **absolute address 169**.
2. Sample the word at **quadrupled-branch offset 116**.
3. Assign the byte at **absolute address 58**.
4. Sample the word at **doubled-branch offset 20**.
5. Sample the word at **working-base offset 4**.

The address-58 byte is the low eight bits of eight times the adjusted base plus 48. It is not derived from the address-169 sample or the offset-116 sample.

Call the retained samples respectively the **fixed sample**, **branch-field sample**, **saved offset-20 word**, and **saved offset-4 word**. Later writes or rereads do not retroactively change them.

### Final updates and rereads of address 103

The first final-update group places the working base’s low byte at doubled-branch offset 13, byte value 108 at working-base offset 8, and the stored base’s low byte at working-base offsets 13 and 9. Doubled-branch offset 84 then receives the doubled branch itself.

**Absolute address 103 next receives the fixed sample’s low byte.** The word at doubled-branch offset 68 is sampled before **address 103 is read for the assignment to absolute address 33**. The address-33 assignment therefore uses current address-103 state, not an unconditional substitution of the retained fixed sample.

The offset-68 sample supplies a byte at working-base offset 16 and a word at stored-base offset 84. A byte at doubled-branch offset 1 is formed from a signed right shift of that sample; the count is the working base’s low eight bits. Behavior for all possible counts is unresolved.

Stored-base offset 84 is then overwritten with the working base. The word at working-base offset 64 is sampled; stored-base offset 116 receives the saved offset-4 word; working-base offset 16 receives the offset-64 sample; and stored-base offset 68 receives the doubled branch.

Only after those accesses is **address 103 read again**, for a byte store at working-base offset 9. Next, doubled-branch offset 9 receives the working base’s low byte, and working-base offset 68 receives the retained fixed sample.

The word at working-base offset 84 is then sampled as the **late destination**. **Address 103 is read once more** for another byte store at working-base offset 9. This reread follows the intervening computed writes and the offset-84 read.

Computed destinations may alias address 103. Consequently, either later reread may differ from the fixed sample’s low byte or from the preceding reread. This contract does not authorize caching address 103 across those accesses.

### Completion and terminal transfer

The late destination’s offset 13 receives the branch-field sample’s low byte. Doubled-branch offset 84 is restored from the saved offset-20 word. Working-base offset 20 is sampled before the next updates.

Doubled-branch offset 17 receives the branch-field sample’s low byte. Working-base offset 9 receives the late destination’s low byte, and working-base offset 68 receives the full late destination.

A word sampled at doubled-branch offset 4 becomes the **terminal base**. A halfword value 101 is stored at twice that base. The word at terminal-base offset 100 is then retained as the **terminal word**.

After that sample, late-destination offset 17 receives the low byte of the working-base offset-20 sample, and late-destination offset 84 receives word value 100. Terminal-base offset 116 is sampled later, as a separate retained value.

Finally, a word sampled at doubled-branch offset 100 supplies a final destination. Doubled-branch offset 9 receives the terminal base’s low byte; final-destination offset 84 receives the terminal word; and the address twice the terminal word receives the final destination as a word.

The terminal indirect target receives, in order:

1. The 32-bit value 114.
2. The terminal word sampled from terminal-base offset 100.
3. The saved offset-20 word sampled immediately after the address-58 update.
4. The later sample from terminal-base offset 116.

These arguments are retained samples, not unconditional rereads at transfer time.

## Side effects

The function updates scattered byte, halfword, and word state. Fixed-address effects include:

| Address | Established role |
|---|---|
| 1 | Receives the small base’s low byte after the address-5 read |
| 5 | Supplies the unsigned-converted fixed-derived base; read width unresolved |
| 21 | Receives the small base’s low byte before constants |
| 33 | Receives a current read of address 103 |
| 58 | Receives the computed byte after the two post-repetition word samples |
| 84 | Receives twice the retained link before constants |
| 96 | Receives word value 32 before repeated stores |
| 103 | Receives the fixed sample’s low byte and is subsequently reread |
| 169 | Supplies the retained fixed sample after repeated stores |

These addresses are not proven independent. Computed addresses and different access widths can overlap fixed-address state.

The operation is not transactional. Earlier writes are not visibly rolled back after a later fault or nonreturning call. Repeated writes remain separate; reads observe their position in the update sequence rather than an entry-time snapshot.

No explicit locks, barriers, atomic operations, allocation, or release are identifiable in the caller. Dependencies may nevertheless perform such operations.

No validation result or recovery protocol is established. Invalid control targets, inaccessible memory, alignment restrictions, unsupported arithmetic interpretations, or dependency failure may prevent completion. Their external failure mechanisms remain **documented_only**.

## Dependencies

Only the subject function has a resolved identity in the supplied map. The following dependency IDs are document-local opaque references:

| ID | Role | Supported contract |
|---|---|---|
| F-000000000001 | Initial indirect dependency | Invoked first without displayed arguments; target depends on incoming control state |
| F-000000000002 | Intermediate call-site family | Ordered unresolved calls; primary and secondary results feed later calls and memory updates |
| F-000000000003 | Terminal indirect dependency | Receives the four terminal arguments; normal return permits the subject’s return |

F-000000000002 denotes multiple unresolved sites, not one established shared function. Prototypes, preservation, memory effects, ownership, and failure behavior remain unknown.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Explicit byte promotion.** If the explicitly unsigned byte sampled at scaled-base offset 5 is 255, its subsequent word destination receives 255, not a sign-extended negative value.

2. **Address-5 width boundary.** A model must not reject a fixed-derived base above 255 solely because its source is named at address 5. The missing declaration prevents that range restriction.

3. **Selector boundary.** Under low-32-bit arithmetic, contributing low seven bits all set produce selector 508 and small base 1,016.

4. **Pre-constant fixed state.** Conditional on a retained link of 7 and small base of 24, the respective fixed assignments are word value 14 at address 84 and byte value 24 at address 21, in that order. Intervening accesses remain required.

5. **Post-repetition sampling.** A trace that reads address 169, samples quadrupled-branch offset 116, writes the computed address-58 byte, and only then samples doubled-branch offset 20 preserves the established order. Moving the offset-20 sample ahead of the address-58 write is not justified.

6. **Address-103 aliasing.** If an intervening computed destination changes address 103, a later working-base offset-9 assignment uses the subsequent address-103 read. Reusing the fixed sample’s low byte would violate the supported dependency.

7. **Retained terminal argument.** Later modification of doubled-branch offset 20 does not itself change the third terminal argument, which uses the saved offset-20 word.

8. **No implicit recovery.** If an intermediate dependency does not return, the displayed path does not reach later direct writes or the terminal transfer. No retry or substitute result is authorized.

## Uncertainties

The following remain **documented_only**:

- Application purpose, object meanings, and representation fidelity.
- Exact intermediate call-trace schedule and repeated-store multiplicity in a complete oracle.
- Actual dependency identities, prototypes, calling conventions, and secondary-result conventions.
- The declaration, read width, signedness, and range associated with address 5.
- Byte order, alignment, mapping, and physical access realization of named fixed storage.
- Evaluation order of the two reads within the combined nested linking update.
- Signed overflow, signed left-shift interpretation, and oversized signed right-shift behavior.
- Concurrency, external mutation, reentrancy, and device-memory semantics.
- Allocation, ownership, release, resource lifetimes, and terminal-target return behavior.

These gaps prevent a complete standalone executable specification. They do not justify replacing visible effects with a guessed higher-level operation.

## Evidence

This contract uses only the supplied static representation and opaque dependency map. The prior draft and feedback are not independent evidence.

Supported facts include displayed access widths, retained-value dependencies, ordered fixed-address transitions, distinct address-103 rereads, masks and shifts, numeric stores, and terminal arguments. Arithmetic range conclusions are conditional on the stated low-32-bit interpretation.

No tools, implementation inspection, runtime execution, smoke run, or runtime tests have been performed. No trusted provenance hash or execution result is asserted.
