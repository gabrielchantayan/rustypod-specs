<!-- Trusted provenance: F-eb90d21c8acd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eb90d21c8acd

## Purpose

F-eb90d21c8acd performs a stateful, table-driven byte transformation. Its visible behavior includes byte-at-a-time output, conditional preparation of working data, context-dependent word combinations, optional repeated table transformations, sixteen ordered staging-byte stores, feedback processing, and conditional dependency calls.

The exposed four-operand interface is not sufficient to initialize the computation. Execution begins with additional inherited pointers, indices, scalar values, and workspace contents already in use.

A block transformation with feedback is **inferred intent**. The evidence does not establish a named algorithm, encryption or decryption semantics, padding rules, or security properties.

This contract distinguishes:

- **Established static evidence:** visible access widths, operations, sequencing, branch structure, and dependency arguments.
- **Inferred intent:** descriptive roles such as preparation, transformation rounds, and feedback.
- **documented_only:** unresolved behavior dependent on missing values, entry state, target semantics, or dependency implementations.

No runtime tests have been performed.

## Interface

### Explicit operands and return value

| Operand | Represented width | Established role |
|---|---:|---|
| Position accumulator | Signed 32-bit representation | Adjusted before output; participates in byte progression and signed control predicates. |
| Byte/index operand | Unsigned 32-bit representation | Immediately participates in output lookup addressing; subsequently receives an adjusted source-byte value. |
| Complement/index operand | Unsigned 32-bit representation | Immediately participates in lookup addressing; subsequently derives from the byte/index operand. |
| Adjustment operand | Unsigned 32-bit representation | Subtracted from the position accumulator and included in initial output and lookup addresses; subsequently replaced by an external word. |

The sole visible normal return is the 32-bit value **zero**. No separate error result, byte count, or progress result is established.

Additional inherited state includes a progress value, source and destination pointers, table bases, workspace addresses, byte offsets, word-slot indices, configuration indices, and opaque dependency arguments. Their initialization is outside the supplied evidence.

### Memory roles and layouts

The function accesses:

- An input buffer used during preparation.
- An output buffer receiving one-byte writes.
- A staging buffer receiving sixteen ordered byte stores and optionally passed to a dependency.
- Prepared, saved, intermediate, auxiliary, retained, and word-intermediate workspaces.
- Four output-word slots.
- A context containing 32-bit words in records with a **16-byte stride**, and a 32-bit selector at byte offset **244**.
- Configuration arrays containing 32-bit branch-control entries.
- Byte-table families with position-dependent **256-byte strides**.
- Word-table families with **1024-byte strides**, and an auxiliary path also using **2048-byte strides**.
- An external auxiliary byte buffer.
- External 32-bit words governing arithmetic, addressing, and control flow.

These roles are not established to occupy disjoint storage.

Let **p0 through p15** identify the sixteen inherited byte positions used in the intermediate state and staging rearrangement. These are specification labels, not asserted numeric offsets. Word transfers use positions p0, p4, p8, and p12. Four separate inherited indices select the output-word slots.

The evidence does not establish that the byte positions are distinct, cover exactly offsets 0–15, or place word accesses at offsets 0, 4, 8, and 12. Word alignment, output-slot consecutiveness, and target byte order remain unresolved.

### Preconditions and ownership

Every reached byte or 32-bit access requires accessible storage of the necessary extent and any target-required alignment. Tables must cover the actual computed addresses, not merely a presumed 256-entry range: reduction of a source value to eight bits does not by itself bound the complete address expression.

Inherited values and workspace contents must be initialized wherever read. No visible validation enforces these conditions.

No direct allocation or release is visible. Dependency ownership effects, pointer retention, and lifetime requirements beyond the reached accesses are documented_only. Neither dependency may be assumed to preserve unrelated storage or globals.

## Behavior

### Entry output and progression

The function first subtracts the adjustment operand from the position accumulator. It then reads one byte from a computed table address and writes that byte to the output buffer. The destination incorporates an inherited destination displacement and the adjustment operand.

This write occurs **before** the visible progress-based termination check. It is not established to represent the first byte of a newly prepared block.

After an output write, a signed, external-word-dependent predicate selects between byte progression and block advancement.

On byte progression, the function:

- Computes the next source position.
- Reads a byte through the current source pointer.
- Adds 254 and retains the low eight bits.
- Derives subsequent lookup operands and position state.
- Returns to the output-byte lookup and write.

The adjusted byte therefore equals the source byte minus two modulo 256. The full table displacement still depends on additional arithmetic and external values.

On block advancement, progress increases by **16**, followed by another signed predicate. If that predicate selects termination, the function returns zero without preparing the next working state.

The increment does not establish an exact output length or a conventional block boundary. Those interpretations depend on unresolved predicates, inherited positions, and external words.

### Preparation and initial saved transfers

If processing continues, a 32-bit configuration entry selects preparation behavior.

On the direct-table path, a loop reads input bytes, applies the eight-bit adjustment, performs position-dependent byte-table lookups, and writes prepared bytes. Its exact bounds are unresolved.

On the dependency path, F-026d9bfbb983 receives, in order:

1. The input-buffer base.
2. Current progress plus an external word.
3. An inherited opaque argument.
4. The prepared-workspace address.

Its result is not inspected. Subsequent prepared-workspace reads require suitable data to be present, but the dependency’s output extent and success conditions are unknown.

Immediately after the selected preparation path, the function captures a particular external 32-bit word for later staging-address calculations. Call the external storage **lookup-control word A**, and this captured value **snapshot A0**.

This capture precedes four ordered prepared-to-saved word transfers and the optional repeated transformation phase. The transfers use p0, p4, p8, and p12 in that order. Each source word is read for its corresponding write; they are not established as an atomic four-word snapshot. Overlap can make an earlier saved-workspace write affect a later prepared-workspace read.

### Context combination and optional transformation

Prepared words are subsequently read again and combined with context words. Saving them earlier does not freeze these later reads.

The initial context-record addresses use the 32-bit selector at context offset 244, a 16-byte record stride, and inherited word offsets. The selector is read separately for the individual accesses. A single immutable selector snapshot is not established.

The word combinations contain additions, doubled and negated operands, complements, bitwise OR, shifts, and external words. They must not be replaced with exclusive OR without proving the required identities and arithmetic assumptions.

A signed predicate selects an optional additional transformation phase. When reached, this phase:

- Uses intermediate-state bytes to address 32-bit lookup tables.
- Combines groups of table results into four output-word slots.
- Initializes descending record control from the context selector.
- Repeats context combinations and table transformations while another signed predicate permits.
- Performs a final four-word context combination after that loop.

The loop control decreases by one per repeated iteration. Its exact iteration count is unresolved.

A value used in repeated-phase lookup addressing has no visible initialization before its first use. Its provenance is documented_only. This prevents an unconditional deterministic standalone specification of that path.

Snapshot A0 is retained across the visible optional transformation phase. Other arithmetic in that phase directly reads external words; it does not thereby refresh A0.

### Ordered staging substitution

The function next performs sixteen staging-byte stores. For each store, it reads the corresponding intermediate-state byte, computes an adjusted byte, performs a byte-table lookup, and writes the low eight bits of:

**111 × selected table byte + 95**

The constants are numeric byte arithmetic. They do not establish text output, and no terminator store is visible.

| Store | Intermediate source | Staging destination | Lookup-control treatment |
|---:|---|---|---|
| 1 | p0 | p0 | Direct external-word reads |
| 2 | p1 | p5 | Snapshot A0 |
| 3 | p2 | p10 | Snapshot A0 |
| 4 | p3 | p15 | Snapshot A0 |
| 5 | p4 | p4 | Snapshot A0 |
| 6 | p5 | p9 | Snapshot A0 |
| 7 | p6 | p14 | Direct external-word reads |
| 8 | p7 | p3 | Snapshot A1 |
| 9 | p8 | p8 | Snapshot A1 |
| 10 | p9 | p13 | Snapshot A1 |
| 11 | p10 | p2 | Snapshot A1 |
| 12 | p11 | p7 | Snapshot A1 |
| 13 | p12 | p12 | Direct external-word reads |
| 14 | p13 | p1 | Snapshot A2 |
| 15 | p14 | p6 | Snapshot A2 |
| 16 | p15 | p11 | Snapshot A2 |

The snapshots and direct reads are materially different:

- **A0** was captured before the saved transfers and optional transformation. Stores 2–6 use that captured value, including an address component derived from one minus A0.
- **A1** is captured by re-reading lookup-control word A **after store 6 and before the source-byte read for store 7**. Stores 8–12 use A1 and a component derived from its signed right shift by 30.
- **A2** is captured by another read of A **after store 12 and before the source-byte read for store 13**. Stores 14–16 use A2 and its signed-right-shift-derived component.
- Stores **1, 7, and 13** directly read lookup-control word A within their lookup expressions. They also directly read a separate external lookup-adjustment word, called **word B** here. They do not simply use the cached operands of the following stores.

For stores 7 and 13, the preceding snapshot capture and the direct reads in the store’s lookup calculation are distinct accesses. Multiple direct appearances of A must not be silently replaced by one stage-wide capture. The evidence does not establish a finer ordering among reads within a single address expression.

These distinctions remain observable without dependency calls. A saved-workspace, intermediate-state, or staging write can overlap external storage and change a later external-word read. Likewise, an earlier staging store can affect a later state-byte or table-byte read. The sixteen lookup results are not precomputed as one immutable block.

During this sequence, an inherited output displacement is also assigned from progress plus **A1**. A2 does not retroactively replace that earlier value.

### Output-word combinations and feedback

After the staging stores, the function combines the then-current four output words with context words from another record. The staging bytes are not explicitly loaded as the source of these four combinations.

The latest cached lookup-control value remains relevant:

- The first three output-word combinations use **A2** and its derived complement mask.
- The first two use a signed-shift contribution from A2; the third instead uses a signed-shift contribution from the derived mask.
- Before the fourth combination, the function derives another 32-bit value by complementing a one-bit rotation of that mask. Under the represented unsigned 32-bit shifts, this is A2 with its most significant bit cleared.
- The fourth combination uses that derived value and a separate direct external-word contribution.

Thus these combinations must not be modeled as re-reading lookup-control word A after staging. Writes during stores 13–16 can change external storage without changing the already captured A2.

A signed predicate then selects the feedback operand.

**External-derived feedback:** A configuration entry selects either position-dependent byte lookups from an external auxiliary buffer or a multistage word-table computation. The latter includes 1024-byte and 2048-byte table strides, intermediate word combinations, and shift-based byte extraction into an auxiliary workspace.

**Retained feedback:** The function reads words from the retained workspace. Its arithmetic uses the derived cached value described above rather than an automatic fresh read of A.

On either path, the first three output slots are updated before the fourth slot’s final write. Repeated reads within word-combination expressions are not guaranteed to observe immutable operands if earlier writes overlap them.

The external-derived path directly reads other external words for its arithmetic. Its loop bounds and extraction shift counts remain unresolved. Masking a shift count to eight bits does not prove a value below 32.

### Optional dependency and retained transition

A further 32-bit configuration read controls F-d2332752ccd0. Its arguments are:

1. The staging-buffer address.
2. An inherited opaque argument.
3. The same staging-buffer address.

The result is ignored.

After this optional call returns—or immediately if it is skipped—the function performs four ordered transfers:

| Transfer | Source | Destination |
|---:|---|---|
| 1 | Then-current saved word at p0 | Retained word at p0 |
| 2 | Then-current saved word at p4 | Retained word at p4 |
| 3 | Then-current saved word at p8 | Retained word at p8 |
| 4 | Then-current saved word at p12 | Retained word at p12 |

Each read feeds its corresponding write before the next transfer. These are **not guaranteed to reproduce the values originally saved after preparation**. Intervening writes, the dependency, or aliasing may have changed saved storage. A retained write may also alter a saved location read by a later transfer.

Finally, the position accumulator is reset using an external word, and staging becomes the source for subsequent byte-at-a-time output. The staging contents at that time may reflect dependency effects.

## Side effects

Established direct effects include output-byte writes, staging-byte writes, working-state updates, output-word updates, retained-word transfers, and reads of configuration, context, tables, external words, and buffers.

No direct allocation, release, file operation, explicit error reporting, or rollback is visible.

Dependency effects are not bounded by their visible argument roles. Intentional aliasing of two staging arguments does not prove that only staging is modified.

The function does not explicitly write context records or lookup tables through their named roles. Nevertheless, overlapping storage and dependency effects prevent a general preservation guarantee.

Earlier writes are not visibly undone if later execution returns, faults, fails to terminate, or encounters dependency-specific behavior.

## Dependencies

### F-026d9bfbb983

Conditionally participates in preparation. The caller supplies input-related arguments and the prepared-workspace address, ignores the result, and subsequently reads prepared storage.

Output size, argument interpretation beyond visible representations, ownership, global effects, error behavior, and normal return are documented_only.

### F-d2332752ccd0

Conditionally receives staging as both first and third arguments. This establishes argument aliasing, not a complete in-place transformation or preservation contract.

The caller does not inspect its result. Subsequent saved-workspace reads observe whatever storage then contains; preservation of earlier saved values is not established.

### External data

External words are behavioral inputs, not numerically known constants. Snapshot A0, A1, and A2 have the distinct lifetimes described above. Direct reads of A, B, configuration, and other words remain separate observations.

Neither dependency may be assumed to preserve those values. Nor may potentially overlapping direct writes be assumed incapable of changing them.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Termination after entry output.** If execution selects block advancement after the initial output and the following termination predicate selects return, the function has already written an output byte and increased progress by 16 before returning zero.

2. **Eight-bit adjustment.** At a reached adjustment, source bytes 0, 1, 2, and 255 produce adjusted values 254, 255, 0, and 253. This alone does not determine the lookup address.

3. **Staging conversion.** Selected table-byte patterns 0, 1, and 255 produce staging-byte patterns 95, 206, and 240 after low-eight-bit reduction.

4. **Rearrangement.** With distinct valid positions and no relevant overlap, store 2 reads state p1 and writes staging p5; store 15 reads p14 and writes p6. An identity rearrangement would not satisfy the contract.

5. **Snapshot versus fresh read.** If a write after capture of A0 changes external word A, stores 2–6 still use A0. Store 1’s direct reads and the later A1 capture are not required to observe A0.

6. **Refresh boundary.** If store 6 changes A through overlap, A1 is captured afterward. Store 7 nevertheless uses its own direct external reads rather than merely substituting A1 into the lookup form used by store 8. The same distinction applies after store 12.

7. **Cached value after staging.** If store 13 changes A, stores 14–16 and the later cached-value output combinations still use the previously captured A2 or values derived from it. Re-reading A instead would alter the established access behavior.

8. **Preparation dependency.** If F-026d9bfbb983 is selected and returns, execution proceeds to prepared-workspace reads without checking a success result.

9. **Retained transition after dependency.** If F-d2332752ccd0 changes saved storage and returns, the retained transfers read that changed storage. If the first retained write overlaps a later saved source, the later transfer reads the resulting then-current contents, not necessarily either the original prepared value or the immediate post-call value.

10. **Invalid access or nontermination.** Invalid reached addresses or indefinitely continuing predicates have no established clean-error result. Truncation, repair, rollback, or guaranteed zero return would be unsupported additions.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and inherited entry state.
- External-word values and table contents.
- Initial retained, intermediate, and output-word contents.
- Provenance of the repeated-phase value used before visible initialization.
- Exact preparation bounds, round count, output length, and termination thresholds.
- Numeric positions, overlap relationships, alignment, and byte order.
- Target handling of signed overflow, address overflow, and oversized shifts.
- Dependency output extents, ownership, preservation, errors, and nonreturning behavior.
- Any named algorithm or security interpretation.

The representation distinguishes eight-bit memory accesses and 32-bit word operations, with signed interpretations at control predicates and selected shifts. A faithful model must preserve those widths and comparison points. Neither mathematically unbounded signed arithmetic nor universal portable signed wraparound is established.

## Evidence

The evidence consists solely of the supplied static function representation and opaque dependency mapping.

It establishes the pre-check output write, 16-unit progress advancement, sole zero-valued normal return, access widths, context layout facts, table strides, conditional dependency arguments, staging-store order, snapshot capture boundaries, direct external-word reads, and ordered saved-to-retained transfers.

It does not include dependency bodies, external-data contents, a complete entry-state definition, caller behavior, or runtime observations. The contract therefore preserves unresolved behavior rather than replacing it with presumed algorithmic intent or an executable-verification claim.
