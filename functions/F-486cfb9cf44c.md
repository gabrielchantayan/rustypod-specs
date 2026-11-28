<!-- Trusted provenance: F-486cfb9cf44c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-486cfb9cf44c

## Purpose

F-486cfb9cf44c performs a stateful, table-driven transformation involving byte substitutions, four-lane word merges, record-indexed reads, and output-byte writes. After output, it either returns or prepares another processing state and repeats.

The visible behavior does not establish a conventional cipher, mode, fixed block count, or self-contained four-argument API. Execution also depends on incoming working state, selectors, tables, control words, and externally stored arithmetic parameters.

This contract distinguishes **established static evidence**, **inferred intent**, and unresolved behavior marked **documented_only**. Capture lifetimes and explicit rereads are established even where parameter values and resulting addresses are unknown.

## Interface

### Explicit inputs and return

The displayed interface contains four 32-bit inputs:

| Input | Established role |
|---|---|
| First address-valued input | Base for indexed 32-bit table reads; internally replaced on renewed word preparation. |
| Second address-valued input | Another indexed 32-bit table-read base; also internally replaced. |
| First unsigned scalar | Contributes to the initial arithmetic seed. |
| Second unsigned scalar | Contributes to the seed, table addressing, operand adjustments, and signed-shift-dependent arithmetic. |

Address representations are 32 bits. They are not unrestricted host-width pointers.

The only explicit normal return is the 32-bit value **0**. No byte count or differentiated success/error status is established.

### Effective incoming state

Additional inputs include:

- Two incoming words contributing to the seed.
- Initialized current-state and word-work storage.
- Record-container and table bases.
- Initial substitution-destination and substitution-source addresses.
- Input, output, staging, and position state.
- Four writable word-destination pointers.
- Byte-offset, word-index, record-field, and bank selectors.
- Pointer-addressed control words.
- Externally stored arithmetic parameters.
- Address-valued and opaque arguments for F-d2332752ccd0.

The initial substitution destination is independently supplied. It is **not established to equal** the external address later used as both the first and third arguments of the optional pre-output dependency call.

### Storage and layouts

| Logical region | Visible accesses |
|---|---|
| Word work | 32-bit reads and writes at four times a word index. |
| Current state | Byte reads and continuation-time 32-bit replacement stores. |
| Input staging | Prepared bytes, then sequential word merges. |
| Auxiliary staging | Byte-table preparation or dependency output, then word reads. |
| Saved-state staging | Four adjusted word stores; possible later mixing operand. |
| Word-table scratch | Indexed 32-bit preparation and in-place merges. |
| Substitution destination | Sixteen ordered byte stores per substitution pass; later output-loop byte reads. |
| Final output | Position-dependent byte stores. |

Several staging bases are 16 bytes apart. This establishes neither allocation extents nor non-overlap.

The record container has a 32-bit control field at byte offset **0xF4**. Record addressing uses a **16-byte stride**, plus a field selector. Treating the control field as a record count is inferred intent.

### Preconditions and ownership

Every reached address must permit the required byte or 32-bit access. Alignment requirements and byte order are target-dependent and **documented_only**. Data read before visible initialization must already be valid.

No null, bounds, capacity, overlap, alignment, or control-value validation is visible. Invalid storage or unsuitable control state has no established graceful outcome.

F-486cfb9cf44c visibly performs no allocation, release, or ownership transfer. Dependency ownership effects are unknown.

## Behavior

### Arithmetic and selectors

Unsigned byte reads are normalized as:

\[
(b+218)\bmod256.
\]

Word values and address representations are 32 bits. Arithmetic results are described by their fixed-width bit patterns; this does not establish that analogous signed expressions in another language are overflow-safe. Signed predicates and signed right shifts must remain distinct from unsigned operations.

One variable word-shift count is reduced to eight bits. Target behavior when that reduced count is at least 32 remains **documented_only**.

Word merges combine adjusted operands using addition, multiplication by −2, bitwise OR, and further adjustments. Stage-specific parameters differ. Replacing these operations with XOR, ordinary addition, or a named primitive is not established.

Sixteen incoming selectors are named **A–P** for this contract. These are descriptive labels, not an assertion that selectors are consecutive, distinct, or bounded.

| Lane | Word-work index | Record-field and packed-state byte offset |
|---:|---|---|
| 1 | A | A |
| 2 | E | B |
| 3 | M | C |
| 4 | K | D |

Word-work indices are multiplied by four; packed-state offsets are not.

### Entry and word-processing loop

Entry completes word-work lanes M and K rather than initializing all four lanes.

The M update combines an incoming arithmetic seed with a lookup through the second explicit table base. The K update combines four table reads selected through current-state offsets D, E, O, and P.

A predicate-controlled word loop follows. Each admitted iteration derives a record base using the 16-byte stride. Four destination updates occur in lane order:

1. Lane 1 reads its record word and working operands, computes its merge, and writes destination 1.
2. Lane 2 then performs its reads, computation, and destination write.
3. Lanes 3 and 4 follow in the same interleaved order.

These are not four preloaded record words followed by four writes. An earlier destination write can affect a later lane’s record word or working operands through aliasing.

The derived record base is retained for all four lane updates in that iteration. A destination write changing the record control field does not recompute that base between lanes.

After the four destination writes, table lookups replace word-work lanes in order **A, E, M, K**, using these current-state selector groups:

| Replaced lane | Source selectors |
|---|---|
| A | A, F, G, H |
| E | B, I, J, K |
| M | C, L, M, N |
| K | D, E, O, P |

Each replacement precedes preparation of the next lane. A computed increment advances loop state. Exact iteration ranges and guaranteed progress remain **documented_only**.

### Four post-loop destination updates

Four further destination updates occur even if the word loop admits no iteration.

Each lane freshly reads the record control field, selects a record using **control minus one**, reads its operands, and writes its destination before the next lane begins its reads.

Thus an earlier destination write can change a later lane’s:

- Record selection through the control field.
- Record word or working operand.
- Externally stored arithmetic values read by its computation.

No positivity check precedes control-minus-one addressing. These updates cannot use one shared control snapshot.

### Ordered substitution

Substitution follows at least once after the post-loop updates. Its sixteen byte transfers have this order:

| Transfer | Destination selector | Current-state source selector |
|---:|---|---|
| 1 | A | A |
| 2 | E | F |
| 3 | M | G |
| 4 | K | H |
| 5 | B | B |
| 6 | F | I |
| 7 | O | J |
| 8 | N | K |
| 9 | C | C |
| 10 | I | L |
| 11 | G | M |
| 12 | P | N |
| 13 | D | D |
| 14 | L | E |
| 15 | J | O |
| 16 | H | P |

Each transfer reads and normalizes its current-state byte, computes a substitution-source address, fetches a byte, and stores:

\[
(122-127s)\bmod256,
\]

where \(s\) is the fetched byte pattern. Interpreting that pattern as signed before multiplication does not change the stored low eight bits.

Transfers are sequential, not a simultaneous permutation. Repeated selectors cause repeated writes. Overlap with current state, substitution-source storage, or arithmetic backing storage can affect subsequent reads.

### Substitution-parameter capture boundaries

One externally stored 32-bit parameter governs substitution addressing.

**Before transfer 1:** the first current-state byte is read and normalized. The parameter is then read to capture its complement. A second captured value is derived by XOR with **0xFFFFFFFE**. Transfer 1’s lookup expression also directly reads the parameter’s backing storage.

Transfers 2–6 reuse those captures, with stage-specific adjustments including subtracting one or masking the derived value with **0xFFFFFFE4**.

**After transfer 6:** a fresh raw parameter value is captured. The next current-state byte is read, followed by separate parameter reads capturing its complement and its value plus one. Transfer 7’s lookup expression additionally reads backing storage directly. Transfers 8–12 reuse this group’s captures.

**After transfer 12:** the same raw-value, source-byte, complement, and incremented-value capture sequence occurs again. Transfer 13 includes another direct backing-storage read. Transfers 14–16 reuse the final group’s captures.

These are separate reads, not an atomic snapshot. Earlier substitution writes can affect later capture groups, but cannot retroactively change existing captures.

### Word-work replacement and saved state

After substitution, record-word merges replace word-work lanes A, E, M, and K sequentially. Each lane’s operand reads precede its store, and the next lane’s reads follow that store.

The first three record-index adjustments use the final substitution group’s captured complement and captured incremented value. If those separate reads observed the same parameter value, their sum is zero modulo \(2^{32}\). Equality of the reads is not guaranteed.

The fourth lane uses a different, shift-derived adjustment. It cannot generally be assigned the same record index as the first three.

Four adjusted word-work values are then stored into saved-state staging at byte offsets A, B, C, and D, in lane order. These are sequential 32-bit stores, not an atomic snapshot.

### Optional pre-output dependency

A control-word predicate determines whether F-d2332752ccd0 is called with equal first and third arguments.

The output-loop initializer is read **before** this optional call:

- If the call is skipped, the captured initializer supplies the starting value.
- If the call executes and returns, initializer storage is read again; that reload replaces the earlier capture.

A dependency-induced change to initializer storage can therefore affect output-loop execution. Global preservation must not be assumed.

### Output-loop captures and writes

Each admitted output iteration first reads a byte from the **currently selected substitution destination** and normalizes it.

It then reads another external arithmetic parameter, captures its 32-bit complement, and derives an arithmetic right shift of that captured complement by **27 bits**. Both values remain captured for the iteration.

Address calculations reuse those captures. The table-lookup expression also directly reads the arithmetic parameter’s backing storage; that read is distinct from the earlier capture.

The iteration fetches one byte through a position-dependent table and stores it to final output. The visible table-row stride is **256 bytes**. Output addressing includes the processing position, loop position, external bias, and an adjustment formed from the captured complement and signed-shift value.

After the output store, the loop increment still uses the captures. Specifically, its increment is one plus the captured complement plus the bitwise XOR of that complement and its captured signed-shift value, modulo \(2^{32}\).

An output store aliasing the arithmetic parameter cannot change this current iteration’s captured increment. It may affect later backing-storage reads, including predicates and the next iteration’s capture.

Exact starting positions, lookup addresses, loop bounds, and progress remain **documented_only**.

### Completion decision

After output, a new processing position is calculated from saved position state and external adjustments. A signed predicate either returns **0** or continues.

Termination occurs before next-input preparation. It does not roll back prior writes or dependency effects.

### Continuation-time signed-shift capture

On continuation, before selecting an input-preparation path, the function reads an external arithmetic parameter and captures its signed arithmetic right shift by **28 bits**.

That captured value survives input preparation. Its established uses include:

- Increments in the word-table preparation’s nested scratch-merging loops.
- Byte-extraction arithmetic and associated loop increments.
- The subsequent position/state predicate selecting the mixing operand.

Preparation writes must not cause those uses to reload the shift parameter. Other expressions still directly read that parameter’s backing storage; those reads are not substituted with the earlier captured value.

The capture therefore fixes the signed-shift contribution, not every arithmetic contribution or loop bound.

### Input preparation and mixing

Continuation selects between:

- **Byte-table preparation:** position-dependent input bytes are normalized and used in byte lookups with a 256-byte row stride; fetched bytes enter input staging.
- **Word-table preparation:** input bytes select 32-bit scratch entries using visible strides of **0x800**, **0x400**, and four bytes. Nested loops merge scratch words in place. Later word shifts and byte extraction populate input staging.

Neither path has an established fixed extent.

The subsequent position/state predicate uses the continuation-time signed-shift capture described above. It chooses auxiliary staging or saved-state staging as the mixing operand.

Auxiliary staging is prepared either through byte-table lookups or by F-d2332752ccd0. Input staging is merged with the selected operand through sequential 32-bit updates at offsets A, B, C, and D.

Record-word merges then replace current-state words lane by lane, using a retained record base derived from selector A. The four destination pointers are individually redirected to the corresponding current-state locations.

Saved position state receives the current processing position plus **16** during this preparation, before the second current-state lane store. This addition alone does not establish a conventional 16-byte processing interval.

### Substitution-destination reassignment and repetition

After current-state preparation, and before evaluating the repetition predicate, the substitution destination is reassigned to the external address used as **both the first and third arguments** of the optional pre-output dependency call.

This transition applies regardless of the repetition decision:

- Immediate repetition writes the next substitution pass to that reassigned destination and reads output-loop source bytes there.
- Renewed word preparation retains the reassigned destination for the later substitution/output pass.

The initial incoming substitution destination need not equal this address. The reassignment is not conditional on the optional dependency call executing.

If renewed word preparation is selected, table bases are derived with **0x400-byte bank strides**. Two word-work lanes are rebuilt there; outer-entry processing completes the remaining pair before further word-loop processing.

No fixed round count or termination bound is established.

## Side effects

Visible writes affect destination words, word work, scratch, staging regions, substitution bytes, final output, current state, and saved position state. Continuation also changes internal destination-pointer selections and the active substitution destination.

Effects are neither atomic nor transactional. Aliasing can make earlier writes observable through later record, table, control-word, operand, or arithmetic-parameter reads.

Capture boundaries constrain those effects:

- Substitution captures persist within their transfer groups.
- Output-iteration captures persist through the post-store increment.
- The continuation-time signed-shift capture persists through input preparation and the subsequent mixing-choice predicate.
- Explicit later reads still observe backing storage.

No structured error report or recovery path is visible. Invalid addresses, unsuitable control values, unsupported shift behavior, dependency failure, and nontermination have no established graceful handling.

## Dependencies

### F-d2332752ccd0

| Call role | Established argument relationship |
|---|---|
| Optional pre-output call | First and third arguments are the same external address; second argument is opaque. |
| Auxiliary preparation | First argument is an external source; second is opaque; third addresses auxiliary staging. |

The return value is not visibly consumed.

Transformation, length, overlap handling, global effects, allocation, release, ownership, and failure behavior are **documented_only**. Neither call establishes copying semantics or preservation of arithmetic storage.

The shared first/third argument of the pre-output call also becomes the substitution destination during continuation, independently of whether that call executes.

Other dependencies are data and incoming machine state.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Normalization:** input bytes 38 and 255 normalize to 0 and 217.

2. **Substitution truncation:** fetched patterns 0, 1, and 255 produce stored bytes 122, 251, and 249. Lookup addresses remain independently determined.

3. **Ordered substitution aliasing:** if destination selectors A and E coincide, transfer 2 overwrites transfer 1. A later aliased source read occurs after those stores.

4. **First recapture boundary:** if transfer 3 changes substitution-parameter storage, transfers 4–6 retain their earlier captures. Captures after transfer 6 observe changed storage absent another intervening change.

5. **Second recapture boundary:** a change during transfer 10 does not replace captures used by transfers 11–12. The group beginning after transfer 12 captures again.

6. **Interleaved lanes:** if destination 1 aliases lane 2’s record word, lane 2 reads the post-store word. Preloading every lane’s record word fails this criterion.

7. **Post-loop control aliasing:** if the first post-loop store changes the record control field, lane 2 selects its record using a fresh control read.

8. **Initializer reload:** if the optional pre-output call changes initializer storage and returns, the output loop starts from the reload. Skipping the call retains the pre-call capture.

9. **Output-store arithmetic aliasing:** if an output store changes its arithmetic parameter, the current increment still uses the complement and signed shift captured before that store. Recomputing either from changed storage fails this criterion.

10. **Continuation capture lifetime:** if input preparation changes the shift parameter, later designated scratch-loop increments, byte extraction, and the mixing-choice predicate retain the earlier signed-shift capture. Separate direct reads may nevertheless change.

11. **Destination transition:** suppose the initial substitution destination and shared dependency address differ. After continuation prepares current state, either repetition route uses the shared dependency address for subsequent substitution writes and output-source reads, not the initial destination.

12. **Skipped loop and termination:** rejecting the first word-loop iteration does not suppress post-loop destination updates. Termination after output returns 0 without next-input preparation.

13. **Zero record control:** zero is not rejected before control-minus-one addressing. Defined execution requires valid resulting accesses or an enclosing precondition excluding that state.

## Uncertainties

The following remain **documented_only**:

- Complete entry convention and required initialized incoming state.
- Selector values, valid ranges, distinctness, and permitted aliasing.
- External arithmetic values and equality of separate reads.
- Table dimensions and computed-address validity.
- Exact loop extents, progress, and termination.
- Storage extents, alignment, and byte order.
- Target semantics for oversized variable shifts and signed-overflow expressions.
- Dependency effects, ownership, and failure behavior.
- Algorithm identity and application-level control meanings.

Unknown values do not erase established capture lifetimes, reassignment transitions, or cross-write sequencing. No finer ordering among independent operands within one expression, or concurrent-memory model, is asserted.

## Evidence

This contract derives from static inspection of the supplied function body and opaque dependency mapping.

Established evidence includes access widths; record, row, and bank strides; interleaved lane updates; ordered substitution transfers; substitution recaptures; pre-call initializer capture and post-call reload; per-output-iteration captures through increment; the continuation-time signed-shift lifetime; unconditional continuation-time substitution-destination reassignment; conditional dependency calls; and the explicit return value 0.

Stage names and block-oriented intent are descriptive inferences. Unresolved values and dependency semantics remain documented_only.

No runtime execution or runtime tests have been performed.
