<!-- Trusted provenance: F-1d19bcd01bb6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1d19bcd01bb6

## Purpose

F-1d19bcd01bb6 performs a stateful, table-driven transformation. Its observable operations include final-destination byte transfers, progress advances of 16, four-lane 32-bit workspace transformations, sixteen ordered intermediate-output byte stores, and two conditional dependency calls.

**Established static evidence:** Execution begins with a byte transfer, before any visible completion check. Intermediate-output generation mixes retained global values with subsequent global reads. The sole explicit return produces the 32-bit value zero.

**Inferred intent:** The processing cadence, context records, lookup banks, and feedback-like state updates suggest a block-oriented transformation. They do not establish an algorithm identity, cryptographic property, encoding, or operating mode.

**Contract boundary:** The four explicit arguments are insufficient to initialize execution. Addresses, selectors, counters, workspace contents, and arithmetic values are consumed without visible initialization. This contract therefore describes behavior conditional on valid inherited execution state, not a complete independently callable API.

## Interface

### Explicit arguments and result

| Item | Width and interpretation | Visible role |
|---|---|---|
| First argument | Signed 32-bit representation | Controls byte-emission progression; incremented during emission and reset after a processing iteration. |
| Second argument | Unsigned 32-bit value | Used directly in the initial lookup; subsequently replaced by a normalized byte-derived value. |
| Third argument | Opaque 32-bit value | No direct use is visible. |
| Fourth argument | Unsigned 32-bit value | Contributes to the initial source and destination addresses; subsequently replaced by an externally stored value. |
| Result | 32-bit value | Zero on the only explicit returning path. |

The initial second argument is not restricted to eight bits before use. Equivalence between an initial value and its low byte is not established.

Zero is not established as a success indication, error indication, processed-byte count, or completion flag.

### Required inherited state

Execution requires:

- Final-destination, intermediate-output, and current byte-source addresses.
- Primary and secondary input-region addresses.
- A progress word, destination displacement, and limit-like value.
- Selector containers accessed through 32-bit reads.
- A context with 16-byte-stride records and a 32-bit selector field at byte offset 244.
- Position-dependent byte tables with 256-byte strides.
- Word-lookup storage with 1,024-byte bank strides.
- Additional lookup storage with 2,048-byte group strides.
- A substitution-like byte-table address.
- Input, saved-input, transformed, accumulator, secondary, and prior-state workspaces.
- Byte-position and word-position selectors.
- Opaque dependency arguments.
- Externally stored arithmetic words and inherited intermediate values.

Their initialization protocol and concrete calling convention are **documented_only**.

For clarity, this contract calls one repeatedly accessed external word the **shared arithmetic global**. This is a descriptive role, not an assertion that the value is constant or privately owned. Its sampling schedule is specified under Behavior.

### Memory and arithmetic preconditions

Byte accesses transfer eight bits. Word accesses transfer 32 bits. A valid execution must provide accessible storage for every computed address and defined target behavior for the operations reached.

The visible strides do not establish allocation extents or index bounds. In particular:

- A 256-byte stride does not prove that a computed lookup stays within a 256-byte table.
- A 1,024-byte stride does not prove that its word index lies between 0 and 255.
- A 16-byte record stride does not establish the number of context records.
- Repeated use of four word selectors does not establish offsets of 0, 4, 8, and 12.

Byte order and alignment requirements are unresolved. They affect later byte selections from word-addressed workspaces.

Arithmetic must retain its 32-bit width and signed or unsigned interpretation. Eight-bit normalization retains the low eight bits. The target’s signed-overflow, address-overflow, and oversized-shift behavior is **documented_only**; unbounded arithmetic is not an established replacement.

## Behavior

### Entry transfer and emission progression

The first visible operation reads one byte through a computed table address and writes it through a computed final-destination address. No visible bounds check, completion check, or dependency call precedes it.

The destination address combines a destination base, an inherited displacement, and the fourth argument. The table address combines a table base, a position selector scaled by 256, the second and fourth arguments, and an inherited arithmetic value.

The table byte is read before its destination store completes. A complete evaluation order among the address-expression operands is not established.

A signed, constant-dependent predicate then chooses between continued byte emission and the larger processing path. It is not established as an ordinary comparison against 16.

For continued emission:

- The destination displacement is recomputed from progress, the first argument, and an external arithmetic word.
- An arithmetic factor used by the next lookup becomes −254.
- The first argument advances by one.
- A byte is read from the current byte-source region at a derived position.
- Adding 254 and retaining eight bits produces the next second argument.
- The fourth argument is replaced by an external arithmetic word.
- The next outer iteration performs another final-destination transfer.

The initial transfer is exceptional: it uses inherited values rather than values prepared by this sequence.

### Progress and termination

Entering the larger processing path increases progress by 16 before evaluating termination.

If the signed termination predicate passes, the function immediately returns zero. That branch performs no new input preparation, no sixteen-store intermediate-output sequence, and neither dependency call. The entry transfer has already occurred.

The termination expression depends on updated progress, a limit-like inherited value, external words, and signed interpretations of computed values. “Progress reached the input length” is not an established equivalent. Progress overflow and externally described empty input do not have separately defined handling.

### Input preparation and preservation

A predicate involving a selected 32-bit value chooses one of two preparation routes.

The local route repeatedly reads a primary-input byte at a progress-dependent address, adds 254 modulo 256, and uses the result in a position-dependent byte-table lookup. The selected table byte is written into the input workspace. Its loop extent depends on unavailable external values; complete initialization of a conventional 16-byte block is not established.

The other route calls **F-026d9bfbb983** with the primary-input base, a progress-derived 32-bit value, an opaque argument, and the input-workspace address. Its result is not visibly checked.

After either route returns or finishes, the function captures the shared arithmetic global as a retained 32-bit value. **This capture occurs before the saved-input copies and before the state transformation.**

Four selected words are then copied from input workspace to saved-input workspace, in the displayed lane order. These are sequential copies, not an established atomic snapshot. Overlapping storage may let an earlier copy affect a later read.

### Context-dependent transformation

Four selected input words are combined with words from a context record. The record address uses the context’s 32-bit field at byte offset 244, scaled by 16.

That field is read separately for successive lanes. One selector read for the entire operation is not equivalent without a stability precondition.

The combinations use 32-bit arithmetic and bitwise operations parameterized by external words. They cannot unconditionally be described as exclusive-or, addition, or subtraction.

A further context-dependent predicate controls an extended lookup stage. When selected, it:

- Reads selected transformed-workspace bytes and normalizes them by adding 254 modulo 256.
- Uses computed indices to read 32-bit entries from four lookup banks.
- Combines groups of lookup results into accumulator words.
- May repeat context-record combinations and lookup transformations in a descending, constant-dependent loop.
- Performs a final context-record combination into transformed workspace.

The bank spacing is 1,024 bytes. Concrete byte positions, legal indices, and round count remain unresolved.

The retained shared-global value captured before the saved-input copies survives this transformation and supplies intermediate-output stores 2–6. It is not replaced by the transformation’s separate references to the same global.

If the extended stage is skipped, intermediate-output generation uses the earlier transformed workspace. Later processing still reads accumulator storage; initialization of every such word on this path is not established.

### Sixteen ordered intermediate-output stores

There are sixteen explicitly ordered byte stores. Their ordinal numbers below mean execution order, not increasing destination offsets.

Each store reads a selected transformed-workspace byte, adds 254 modulo 256, computes a substitution-table address, reads its selected byte, and writes:

**stored byte = (111 × selected table byte + 95) modulo 256.**

Signed versus unsigned interpretation of that table byte does not change the final eight-bit result.

The source and destination selectors differ. Their concrete values are unavailable, so neither consecutive destination addresses nor a standard permutation is established.

#### Shared-global sampling schedule

The lookup addresses do **not** use uniformly fresh or uniformly stable arithmetic words:

| Store ordinals | Shared arithmetic global used by the lookup |
|---|---|
| 1 | Direct references in this store’s lookup expression. |
| 2–6 | The retained value captured after input preparation, before saved-input copying and transformation. |
| 7 | Direct references in this store’s lookup expression. A second retained value has already been captured immediately before preparing this store. |
| 8–12 | That second retained value. |
| 13 | Direct references in this store’s lookup expression. A third retained value has already been captured immediately before preparing this store. |
| 14–16 | That third retained value. |

More precisely, the second capture occurs after store 6 and before the selected source-byte read for store 7. The third capture occurs after store 12 and before the selected source-byte read for store 13.

Stores 1, 7, and 13 also directly reference a separate external arithmetic word in their lookup expressions. They must not be treated as using only the corresponding retained shared-global value.

The retained-value forms differ between groups. Stores 2–6 use an arithmetic adjustment based on one minus the first retained value. Stores 8–12 and 14–16 use an adjustment involving the signed right shift by 30 of their respective retained value. These forms are not established as interchangeable.

The second retained value also contributes to a progress-derived displacement computed before store 9 and used by subsequent control logic. The third remains available after store 16 for further accumulator processing.

#### Mutation and ordering consequences

Each listed store completes before the next store’s selected source-byte read. A preceding write can therefore affect a later workspace or table read when storage overlaps.

A write can also change a global’s backing storage. Such a change affects subsequent direct reads and later captures, but does not retroactively change an already retained value.

Consequently:

- Saved-input copies or transformation writes may change the shared global while stores 2–6 still use its earlier capture.
- Stores 1–6 may change the value obtained by the second capture.
- Store 7 may change the global without changing the already captured value used by stores 8–12.
- Stores 7–12 may change the value obtained by the third capture.
- Store 13 may change the global without changing the retained value used by stores 14–16.

Buffering all sixteen results, rereading the global for every store, or capturing it only once for all stores requires an equivalence proof or additional non-aliasing and stability preconditions.

The relative ordering of separate global references within one lookup expression is not fully established. This contract does not define concurrent-mutation or atomicity guarantees.

### Feedback-like processing

After all sixteen stores, accumulator words are combined with a further context record. This processing initially uses the third retained shared-global value, followed by a derived arithmetic value; it is not uniformly based on a fresh global read.

A progress-related predicate selects either newly prepared secondary workspace or existing prior-state workspace as an additional state source.

Secondary preparation has two routes:

- Position-dependent byte lookups over a secondary input region.
- Word-table lookups followed by nested, constant-dependent in-place combinations and byte extraction.

The latter visibly uses 2,048-byte group strides, 1,024-byte bank strides, four-byte entry scaling, and workspace positions spaced by eight bytes. Extracted bytes come from unsigned word shifts whose computed counts are masked to eight bits, not visibly to five bits. Portable behavior for counts of 32 or greater is unresolved.

The selected source is combined into four accumulator lanes. These updates follow the sixteen output stores; those earlier stores do not directly consume the newly updated accumulator values.

### Optional dependency and state handoff

A sign-sensitive predicate involving a selected 32-bit value controls **F-d2332752ccd0**. If selected, it receives the intermediate-output base as both its first and third arguments, with an opaque 32-bit second argument. Its result is not visibly checked.

After the conditional call:

1. Four saved-input words are copied sequentially into prior-state workspace.
2. The first argument is reset using an external arithmetic word.
3. The current byte-source base becomes the intermediate-output base.
4. Control returns to the emission decision.

On normal dependency return, later emission reads storage after the dependency had an opportunity to modify it. The saved-input copies read their sources after that call; dependency preservation of saved-input storage is not assumed.

## Side effects

Visible writes affect final-destination bytes, intermediate-output bytes, workspaces, progress, and emission-control state. Calls may produce additional effects not established here.

No allocation, deallocation, ownership transfer, rollback, explicit release, or validation-error mechanism is visible. This does not establish that dependencies avoid those operations.

All accessed storage must remain valid for its use. No general non-aliasing guarantee is provided. Ordered reads, captures, writes, and calls are therefore part of the conditional contract.

Mutation risks are not limited to dependency calls. Any overlapping byte or word write may change tables, context fields, selector containers, external arithmetic words, or workspace later reread. Already retained values remain distinct from changed backing storage.

No explicit handling is shown for null addresses, inaccessible memory, insufficient extents, invalid selectors, unsupported alignment, or arithmetic-derived invalid addresses. No rollback after partial writes is established.

## Dependencies

### F-026d9bfbb983

**Established:** Called on one primary-input preparation route before the shared-global capture and saved-input copying. Receives an input base, progress-derived word, opaque argument, and input-workspace address.

**Unknown:** Access extents, output initialization, return meaning, failure behavior, ownership effects, and mutations of globals or reachable storage. Complete block initialization is not guaranteed by this fragment.

### F-d2332752ccd0

**Established:** Conditionally called after sixteen intermediate-output stores and feedback-like updates, before saved-input-to-prior-state copying. Its first and third address arguments are equal.

**Unknown:** Whether equal arguments are supported, whether it transforms in place, memory extents, return meaning, failures, ownership effects, and mutations of later-read globals or workspace.

No direct recursion is visible.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Termination after a visible write.** Given valid entry addresses and predicates selecting the larger path and immediate termination, one final-destination transfer occurs, progress advances by 16, and zero is returned. Neither dependency runs on that path.

2. **Byte normalization.** Later source bytes 0, 1, 2, and 255 normalize respectively to 254, 255, 0, and 253. This alone does not determine lookup addresses.

3. **Output conversion.** Selected substitution-table byte values 0, 1, and 255 produce stored bytes 95, 206, and 240 respectively.

4. **Mutation before output generation.** Suppose the first shared-global capture completes and a saved-input copy changes the global’s backing storage. Stores 2–6 retain the captured value. Store 1’s direct references access the subsequently stored global value, provided no further intervening mutation occurs.

5. **Store 7 does not refresh stores 8–12.** Suppose store 7 overlaps the shared global. The second capture already occurred, so stores 8–12 continue using that captured value. A later direct read or third capture may observe the changed backing storage.

6. **Capture boundary after store 12.** Suppose store 12 changes the shared global and no intervening operation changes it again. The third capture observes the post-store-12 word. If store 13 then changes that global, stores 14–16 still use the third capture.

7. **Dependency-based preparation.** When F-026d9bfbb983 is selected, it receives the input-workspace address before the shared-global capture and four saved-input copies. Subsequent values depend on what it actually writes and preserves.

8. **Postprocessing order.** If F-d2332752ccd0 runs and returns normally, its call follows all sixteen stores. Prior-state copies follow the call and read saved-input storage as it then exists.

9. **Aliasing-sensitive workspace reads.** If an earlier output store changes a transformed byte selected by a later store, the later store reads the changed byte. Precomputing all output bytes is not automatically equivalent.

10. **No empty-input no-op guarantee.** An externally described zero-length input does not eliminate the unconditional entry transfer or determine the hidden-state-dependent predicates.

## Uncertainties

The following remain **documented_only**:

- Complete callable ABI and initialization of inherited state.
- Concrete external values, selectors, table extents, and lookup-index ranges.
- Exact loop bounds, completion condition, and valid progress range.
- Independently usable concrete lookup-address mappings.
- Concrete byte permutation and destination offsets.
- Context-record count and selector-field meaning.
- Accumulator and prior-state initialization on every reachable path.
- An arithmetic value consumed without visible prior initialization.
- Alignment, byte order, supported overlap, and target overflow semantics.
- Oversized-shift behavior.
- Dependency preservation, ownership, failure, and return contracts.
- Whether the representation begins at a complete function entry.

The three capture boundaries and their store groups are established, not unresolved. Ordering among references inside individual expressions and behavior under concurrent mutation remain unresolved.

## Evidence

This contract is based on static inspection of the supplied representation: access widths, address strides, explicit captures, assignment order, branch structure, dependency arguments, and the sole visible return.

The output sampling distinction follows explicit captures before saved-input copying, before store 7, and before store 13, contrasted with direct global references in stores 1, 7, and 13.

Descriptions such as block, round, substitution, and feedback indicate inferred roles only. No runtime tests, execution traces, dependency inspection, or independent implementation access have been performed.
