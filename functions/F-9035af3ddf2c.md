<!-- Trusted provenance: F-9035af3ddf2c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9035af3ddf2c

## Purpose

F-9035af3ddf2c performs a stateful, table-driven byte transformation. Its visible behavior includes byte emission, advancement of a processing position by 16, input acquisition, four-word transformations, 16 ordered working-buffer writes, conditional auxiliary processing, an optional dependency call, and scratch-state updates.

**Established static evidence:** Byte and 32-bit word accesses, banked lookup tables, context rows with a 16-byte stride, conditional dependency calls, and one explicit normal return value of zero are visible.

**Inferred intent:** The structure resembles a block-oriented cryptographic operation with round material and chaining. This does not establish an algorithm, direction, mode, key size, padding rule, or external compatibility requirement.

The declared arguments do not constitute a complete interface. Substantial inherited register and stack-associated state affects execution. This contract records established behavior and identifies unresolved portions as **documented_only** rather than supplying conventional cryptographic semantics.

## Interface

### Declared arguments and result

The visible declaration supplies four 32-bit arguments:

| Argument | Interpretation and established use |
|---|---|
| First | Signed 32-bit quantity used in emission control, position calculations, and table-bank selection. Incremented during emission and reset after block processing. |
| Second | Unsigned 32-bit quantity used by the initial output lookup. Subsequently replaced by a normalized byte from the selected emission source. |
| Third | Unsigned 32-bit quantity used by the initial output lookup. Subsequently derived from the normalized byte. |
| Fourth | Unsigned 32-bit quantity contributing to both the initial lookup address and output destination. Subsequently reloaded from unresolved data. |

The only explicit normal return is a 32-bit zero. Its interpretation as success, failure, Boolean, or count is not established.

### Additional entry state

Execution also requires inherited state supplying:

- Input, output, emission-source, working-buffer, context, and table addresses.
- Processing position and bound-related values.
- Byte selectors, word selectors, table-bank selectors, and flag-bearing addresses.
- Auxiliary data and opaque dependency arguments.
- Initial operands used before any block is acquired.
- Scratch contents consumed on paths where complete initialization is not established.
- A value used in an extended-round expression without an established preceding assignment.

The complete calling convention and packaging of this state are **documented_only**. A replacement cannot treat the four declared arguments as sufficient or assume inherited values begin at zero.

### Widths, layouts, and preconditions

Visible memory operations are 8-bit byte transfers and 32-bit word transfers. Table addressing includes:

- 256-byte byte-table bank strides.
- 1024-byte word-table bank strides and four-byte entry scaling.
- An auxiliary table arrangement with a 2048-byte stride.
- Context rows separated by 16 bytes.
- A 32-bit context field at byte offset 244.

Distinct semantic scratch roles are acquisition storage, saved storage, transformed state, intermediate words, auxiliary bytes, auxiliary intermediate words, and prior-block storage. These names describe uses, not proven object boundaries. Selectors and inherited addresses do not establish nonoverlap, alignment, or distinct lanes.

Defined execution requires every selected address to support the access performed there, including accesses before termination checking. No visible validation establishes pointer validity, buffer capacities, table bounds, alignment, legal round counts, complete final blocks, or safe input/output overlap.

Arithmetic expressions have represented 32-bit operands; byte normalization and storage explicitly reduce to eight bits. Mathematical integers must not silently replace fixed-width bit patterns. Exact target treatment of signed overflow, address overflow, and oversized shifts remains **documented_only**.

## Behavior

### Entry emission and processing control

The first visible transfer reads one lookup byte and writes one byte to an output-derived address. No bounds or termination check precedes it.

The lookup depends on declared arguments, inherited operands, a table base, and an inherited bank selector. The destination depends on the output base, a position-related value, and the fourth argument. This first byte is not established as the result of a newly processed block.

After a transfer, a signed predicate selects either preparation of another emitted byte or block processing.

For another emitted byte, the function updates position-related state, increments the first argument, reads one byte from the current emission source, and normalizes it as:

\[
n=(b+254)\bmod256.
\]

Further lookup operands are derived from that normalized value, and the fourth argument is reloaded from unresolved data. The next output transfer then occurs.

The exact emission count, contiguous placement, and lookup mapping depend on unresolved values. This is not established as a direct copy or a conventional substitution operation.

On the block-processing path, the processing position increases by 16 before a signed termination predicate is evaluated. A negative result causes immediate return of zero, without acquisition or transformation for that processing step. All earlier output writes remain performed.

There is no established zero-length no-op behavior: even an entry state that later terminates has already attempted the initial transfer.

### Acquisition and ordered saving

A 32-bit flag-bearing read selects between:

- **Direct acquisition:** Input bytes are read using the processing position and a varying offset. Each is normalized modulo 256, used in a banked byte lookup, and the resulting byte is written to acquisition scratch.
- **Delegated acquisition:** F-026d9bfbb983 is called with the input base, a position-derived value, an opaque argument, and the acquisition-scratch address.

The direct loop’s extent and precise flag meaning remain unresolved. Direct acquisition is not a simple copy.

After acquisition, the function reads an unresolved 32-bit data word into a retained value described below as the **primary snapshot**. It then performs four ordered word transfers from acquisition scratch to saved scratch, using the four lane selectors.

Each transfer reads its selected source word and writes its selected destination before the next transfer. These are not an atomic four-word snapshot. If destinations overlap later sources, an earlier transfer can affect a later read.

Consequently, saved scratch contains acquired-input values only under suitable address and preservation assumptions. “Saved” does not imply protected or immutable storage.

### Initial context combinations

Four lane combinations write transformed-state scratch. Each combines a selected acquisition word with a context word through 32-bit arithmetic and bitwise operations.

The context field at offset 244 is read **separately for every lane**. Its value selects that lane’s context row with a 16-byte stride. The observable sequence is:

- First lane’s operand reads and transformed-state write.
- Second lane’s operand reads and transformed-state write.
- Third lane’s operand reads and transformed-state write.
- Fourth lane’s operand reads and transformed-state write.

Thus, a transformed-state write occurs between successive field reads. A write that aliases the context field or context contents may change a later lane’s selection or operand.

For the first three lanes, the acquisition operand is obtained before the context operand. For the fourth, the context operand is obtained before the acquisition operand. The representation does not establish a total machine-level ordering among multiple unresolved-data references inside one arithmetic expression.

A single shared context-row interpretation requires additional immutability or nonaliasing assumptions. It is not unconditional behavior.

The field at offset 244 is read again for the extended-stage predicate. Further reads occur on the extended path; earlier field values are not a universal snapshot.

### Extended word-table transformation

A context-dependent signed predicate controls an additional stage. When selected, the stage:

- Reads transformed-state bytes and normalizes them modulo 256.
- Obtains 32-bit words from banked tables.
- Combines those words into intermediate scratch.
- Repeatedly combines intermediate words with context-row words and performs further table processing.
- Decreases a row-control index by one per continued iteration.
- Performs a final context-row combination into transformed-state scratch.

A 1024-byte bank stride is consistent with 256 four-byte entries, but it does not prove valid index ranges.

Several word expressions may simplify to exclusive-or under particular unresolved-data assignments. Those assignments are unavailable; exclusive-or is not an established replacement rule.

If this stage is skipped, the final byte stage uses the initial transformed state. Other later operations still read intermediate scratch. Complete initialization of that scratch on every possible path is not established.

### Final byte lookups and ordered placement

The function performs 16 explicitly ordered working-buffer byte writes. Each operation reads a selected transformed-state byte, normalizes it modulo 256, reads one final-table byte, and stores:

\[
(111q+95)\bmod256,
\]

where \(q\) is the lookup byte.

Signed versus unsigned interpretation of that lookup byte does not change the stored low eight bits.

For placement, let B0 through B15 denote the selectors in source-consumption order. These are semantic labels, not established numeric offsets.

| Write | Source selector | Destination selector |
|---:|---|---|
| 1 | B0 | B0 |
| 2 | B1 | B5 |
| 3 | B2 | B10 |
| 4 | B3 | B15 |
| 5 | B4 | B4 |
| 6 | B5 | B9 |
| 7 | B6 | B14 |
| 8 | B7 | B3 |
| 9 | B8 | B8 |
| 10 | B9 | B13 |
| 11 | B10 | B2 |
| 12 | B11 | B7 |
| 13 | B12 | B12 |
| 14 | B13 | B1 |
| 15 | B14 | B6 |
| 16 | B15 | B11 |

Distinct selector values would produce a permutation-like placement. Distinctness is not established. Each source read and lookup precedes its corresponding store; earlier stores may affect later source or table reads through aliases.

#### Fresh data reads versus retained snapshots

Two unresolved 32-bit data words are relevant here: the **primary data word** and a **lookup-correction word**. These labels identify source roles without asserting immutability.

The primary snapshot is:

1. Captured after acquisition, before the four acquisition-to-saved transfers and initial context combinations.
2. Retained through final writes 1–6.
3. Refreshed immediately before acquiring the source byte for write 7.
4. Retained through writes 7–12.
5. Refreshed immediately before acquiring the source byte for write 13.
6. Retained through writes 13–16.

The final lookup expressions use those values as follows:

| Writes | Data used for lookup addressing |
|---|---|
| 1, 7, 13 | Fresh direct references to the primary data word and lookup-correction word. These expressions do not substitute the retained primary snapshot. |
| 2–6 | Retained first snapshot, including an addressing correction equal to one minus that snapshot. |
| 8–12 | Retained second snapshot, including its signed right-shift-by-30 correction minus the snapshot. |
| 14–16 | Retained third snapshot, with the corresponding signed right-shift correction. |

Each special expression for writes 1, 7, and 13 contains multiple primary-data references. A single shared value for those references is not established if memory can change between reads. Their exact intra-expression machine ordering remains **documented_only**.

This distinction matters without any intervening dependency call. Working-buffer and scratch writes can alias unresolved-data storage. A changed primary data word does not retroactively alter a retained snapshot, but it can affect later direct reads or refreshes.

Before write 9, position-related state is assigned using the processing position and the second retained snapshot. It is not based on an assumed immutable global value.

The full final-table address mappings cannot be concretized without unresolved data and target arithmetic semantics. The placement, byte conversion, and snapshot schedule above are established independently of those missing values.

### Auxiliary and prior-block combinations

After all 16 working-buffer writes, four intermediate words are updated using context-row operands and fixed-width arithmetic.

Another predicate selects an auxiliary-data branch or a prior-block branch.

The auxiliary branch constructs auxiliary scratch by either banked byte lookups or a multistage word-table process involving intermediate word accumulation and byte extraction. Four auxiliary words are then combined with intermediate scratch.

The alternative branch combines four prior-block words with intermediate scratch.

The auxiliary word-table path includes logical right shifts of 32-bit values with shift amounts masked to eight bits. That mask permits values above 31. Target behavior for such shifts is unresolved.

These stages do not explicitly store their combined result back to the working buffer. They nevertheless cannot be assumed to leave it unchanged: scratch, context, and working addresses are not proven disjoint.

### Optional dependency and later state transfer

A later flag word is compared with an unresolved-data-derived value. Under 32-bit bit-pattern arithmetic, the displayed signed-difference predicate selects equality.

On a match, F-d2332752ccd0 receives:

1. The working-buffer address.
2. An opaque argument.
3. The same working-buffer address.

After the dependency returns, or immediately when it is skipped, four ordered word transfers copy saved scratch to prior-block scratch.

These transfers read the **then-current saved-scratch words**. The source values may have changed since acquisition through intermediate writes, overlapping selectors, or dependency aliases. Earlier destination writes in this four-transfer sequence can also affect later source reads if regions overlap.

Acquired-input provenance therefore holds only if the relevant saved words retain those values until each later read. The function does not establish that preservation itself.

Finally, emission control is reset from unresolved data, and the working-buffer address becomes the emission source. Control continues through the emission/block-processing structure.

## Side effects

Established effects include output-byte writes, working-buffer-byte writes, scratch byte and word writes, processing-state changes, and conditional calls with scratch or working-buffer addresses.

Aliasing is behaviorally significant throughout:

- Acquisition-to-saved transfers may affect later acquisition reads.
- Each initial lane write may affect subsequent context-field reads.
- Final writes may affect later transformed-state, table, or unresolved-data reads.
- Snapshot refreshes observe memory at their respective refresh points.
- Auxiliary writes and dependencies may change saved scratch.
- Later prior-block transfers may affect subsequent saved-source reads.

No explicit allocation, release, or ownership transfer is visible. Passing an address does not establish that a dependency borrows, retains, owns, or releases it.

There is no visible rollback, error recovery, locking, or synchronization. Faults or nonreturning dependencies may leave partial output and partial state changes. Zero is not established as a graceful invalid-input result.

## Dependencies

### F-026d9bfbb983

Receives the input base, a position-derived value, an opaque argument, and acquisition scratch on one acquisition branch.

Subsequent operations read acquisition scratch after normal return. The call result is not visibly consumed.

Its access extent, offset interpretation, transformation, permitted aliases, return convention, ownership behavior, failure behavior, and effects outside scratch are **documented_only**.

### F-d2332752ccd0

Called conditionally after the final byte stage and subsequent intermediate combinations, before saved-to-prior transfers.

The first and third arguments are identical working-buffer addresses. This establishes an in-place alias at the call boundary, not any particular transformation semantics. Its result is not visibly consumed.

Its memory effects, access extent, ownership behavior, and termination behavior are **documented_only**. In particular, it is not established to preserve saved scratch, context, tables, or unresolved-data storage.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Termination after entry transfer.** Given valid entry addresses and a path selecting termination after processing advancement, the initial output transfer occurs before the position increases by 16 and zero is returned. No acquisition occurs for that terminated step.

2. **Delegated acquisition.** If F-026d9bfbb983 is selected and returns normally, the subsequent transfers read post-call acquisition scratch, not a pre-call snapshot.

3. **Separate context-field reads.** If the first transformed-state write aliases and changes the context field at offset 244, the second lane uses its separately read field value. Reusing the first lane’s field value is not equivalent.

4. **Byte conversion boundaries.** Lookup bytes 0, 1, 2, and 255 produce stored bytes 95, 206, 61, and 240 respectively.

5. **Placement order.** The B1-to-B5 write precedes the B2-to-B10 write. Overlap does not authorize treating them as a simultaneous permutation.

6. **Snapshot preservation and refresh.** If write 2 changes primary-data storage through an alias, writes 3–6 still use the first retained snapshot. The refresh before write 7 observes the then-current primary word.

7. **Fresh special lookup reads.** If primary-data storage changes after the refresh before write 7 but before that write’s direct data references, those direct references are not required to equal the refreshed snapshot. Writes 8–12 still use the retained second snapshot.

8. **Conditional acquired-input provenance.** If the first transfers capture acquired words and those saved words remain unchanged until their later reads, the prior-block transfers reproduce them. If the optional dependency instead changes one saved source word through an alias, its changed value is transferred when that source is read.

9. **Dependency ordering.** When the optional-call predicate matches, identical first and third addresses are passed, and no later saved-to-prior transfer occurs until normal return.

## Uncertainties

The following remain **documented_only**:

- Complete ABI, inherited-state packaging, concrete selectors, alignment, and byte order.
- Unresolved-data values, memory permissions, and mutability.
- Exact branch thresholds, loop counts, table mappings, and valid address ranges.
- Full scratch initialization requirements and inherited intermediate values.
- Nonoverlap among scratch, buffers, context, tables, and unresolved data.
- Exact intra-expression ordering of repeated memory references.
- Target overflow and oversized-shift behavior.
- Dependency effects, ownership, failure modes, and preservation guarantees.
- Partial-block handling, overlap guarantees, and termination for arbitrary entry states.
- Any standardized cryptographic interpretation.

These unknowns limit a complete executable replacement contract. They do not erase the established cross-operation ordering, separate context-field reads, retained-snapshot lifetimes, or then-current-source semantics of the ordered transfers.

## Evidence

This document uses only static inspection of the supplied function representation and opaque dependency mapping. Dependency bodies, callers, data contents, and machine instructions were not independently inspected.

Established evidence includes access widths and strides, explicit control-flow order, four separate initial context-field reads, intervening lane writes, ordered scratch transfers, final placement and byte conversion, primary-snapshot capture and refresh points, call arguments, and the explicit zero return.

Cryptographic purpose and conventional block-mode interpretations remain inferences. No runtime tests have been performed.
