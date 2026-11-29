<!-- Trusted provenance: F-fc2a3dd9f0c0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fc2a3dd9f0c0

## Purpose

F-fc2a3dd9f0c0 allocates a variable-sized result, analyzes a source list, and emits operations into a program associated with a mutable context. Its visible work includes candidate evaluation, source opening, scan setup, predicate scheduling, and optional diagnostic descriptions.

**Established static evidence:** the function rejects an initial source count above 64, performs the accesses and dependency calls described below, and returns an allocated address or null.

**Inferred intent:** the result represents a multi-source query plan supporting ordinary, indexed, descriptor-driven, and outer-join-like processing. Numeric operation values do not independently establish their execution semantics.

**Important limitation:** visible comparison calls do not control candidate installation. The installation guard remains false under the represented assignments. This contract preserves that behavior rather than reconstructing an intended optimizer.

## Interface

### Inputs and result

| Input | Required interpretation |
|---|---|
| Context address | Mutable storage containing allocator/error-state information, a program address, counters, and mode fields. |
| Source-list address | Mutable structure containing a 16-bit count and fixed-stride entries. |
| Expression/reference | 32-bit value passed to expression-related dependencies. Zero bypasses an early conditional-emission path. |
| Optional caller-slot address | Null or valid storage for a 32-bit value. The function captures its initial contents, separately rereads it on candidate paths, and conditionally clears it. |
| Options | 32-bit word; bits `0x1` and `0x4` affect distinct paths. |

Normal completion returns the allocated result address. Initial count rejection and either checked allocator-error path return null. There is no independent allocation-null check.

### Widths and validity requirements

Addresses, ordinary words, operation operands, counters, and term counts are represented as 32-bit quantities. Source counts and certain expression flags are 16-bit. Status and mode accesses include single bytes. Masks and candidate costs occupy two 32-bit words.

The entry limit uses an **unsigned 16-bit** count. Allocation and source-loop bounds use later reads converted to **signed 16-bit**. Passing the entry check therefore does not guarantee later sizes or iteration counts.

All accessed storage must remain valid and sufficiently large. The representation supplies no recovery for invalid mandatory pointers, malformed descriptors, out-of-range indices, arithmetic overflow, or invalid pointer arithmetic. Dependency preservation, concurrent mutation, and aliasing safety are not established.

### Source-list layout

The count occupies offset `0`. Entry `j` begins at byte offset `8 + 48j`.

| Entry-relative offset | Observed use |
|---|---|
| `+4`, `+8` | Name-like diagnostic input; alias-like value tested for nonzero |
| `+12` | Metadata address |
| `+21` | Boundary/join byte, tested with `0x0a` and `0x08` |
| `+24` | Source identifier |
| `+40`, `+44` | Low and high column-mask halves |

### Result layout

The allocation operand is `108 + 76 × signed_count`, using a count read after preprocessing. A stable count from 0 through 64 produces 108 through 4,972 bytes. Later negative counts or overflowing arithmetic do not have an established allocator interpretation.

| Header offset | Observed use |
|---|---|
| `0` | Context address |
| `4` | Special-mode byte, conditionally written |
| `8` | Source-list address |
| `12` | Program position after opening |
| `16` | Final continuation label |
| `20` | Initial label |
| `24` | Signed conversion of another source-count read |

Record `k` begins at `32 + 76k`.

| Record offset | Observed use |
|---|---|
| `+0`, `+4` | Selected source index; access flags |
| `+8`, `+12` | Bound identifier; join-state identifier |
| `+16`, `+20`, `+24` | Index address; source identifier; index cursor |
| `+28`, `+32`, `+36` | Labels |
| `+40` | Join-related saved position |
| `+44`, `+48`, `+52` | Continuation operation, operand, saved position |
| `+56` | Equality-prefix information |
| `+60`, `+64` | Explicitly zeroed during population |
| `+68` | Operational descriptor |
| `+72` | Candidate-dependency output |

The last two fields are distinct. Candidate evaluation passes `+72` in the record indexed by the **candidate source index**. The unreachable installation block would write `+68` in the **current output record**. Initial contents of unwritten fields are unknown.

## Behavior

### Entry, analysis, and allocation

The program address is captured from context `+12` before dependency calls.

An initial count above 64 invokes F-2022b0f73f3b with the maximum-source diagnostic and limit 64, then returns null without analysis setup or result allocation.

For an accepted count, the function:

1. Captures the caller-slot value, or zero if its address is null.
2. Calls an unmapped dependency with temporary-region storage and length 260.
3. Invokes F-6b850a1fa55e for analysis initialization.
4. Reads an external operand for F-f59a6024d361, also supplying the expression/reference and context.
5. Invokes F-1ab2c04e200e with classification value `0x3d`.
6. Captures context `+0` as the allocator/error-state address.
7. Rereads and sign-converts the count, calculates the allocation operand, and calls F-f053f140662a.
8. Tests the byte at cached allocator-state `+30`.

The unmapped call resembles temporary clearing, but clearing and an initially zero mapping count are not established.

If the error byte is clear, result writes proceed without checking the returned address separately. The header count comes from another count read. Context and source-list addresses are stored, and F-bb6565faa675 supplies the initial label.

For a nonzero expression/reference, F-458b2df3f5a7 receives the initial label when a fresh unsigned count is zero, or otherwise when F-5736675b9034 returns nonzero.

Source identifiers are appended to the temporary mapping using its current count. The loop rereads the signed source count at each condition. Mapping initialization, capacity, and bounds are not independently checked. F-ef01475697c1 follows, then the cached allocator-state error byte is tested again.

Either checked error invokes F-510f6a9797d0 and then F-94aa0f9f3dc4 with the allocation result before returning null.

### Candidate evaluation and population

Availability-mask halves and aggregate access flags start at all ones. Each output iteration rereads the signed source count and initializes selection to source index zero, flags zero, null index address, and prefix zero. An external two-word best cost is captured anew.

Candidates are scanned from a maintained starting position. F-1b7c3eab96db supplies each candidate’s mask. No overlap with availability skips that candidate; skipping the starting candidate advances the start. Entry bits `0x0a` impose scan boundaries.

Metadata byte `+57` selects evaluation:

- Zero invokes F-6824980c644b. A fresh caller-slot value is supplied only for output record zero and a nonnull slot address.
- Nonzero invokes F-4b0df1412a85 with a fresh caller-slot value when available, a first-record indicator, and candidate-indexed record `+72`.

After the latter call, that output word is reread. It and descriptor word `+32` distinguish temporary flags `0x800000` and `0x900000`. This path reads an external two-word comparison operand and calls F-11ed8242c40c. Both evaluator paths then call that comparison dependency against the captured best cost.

The visible condition-control value remains true; its negation guards installation. Thus no candidate is visibly installed. Comparison results do not justify changing the selected values or initializing operational descriptor `+68`.

Population directly:

- Clears the caller slot if selected flags include `0x100000`, without a null-slot check on that branch.
- Intersects aggregate flags with selected flags.
- Stores flags, index address, prefix, and zeros at `+60` and `+64`.
- Stores an index cursor from context `+68` and increments that counter for a nonnull selected index address; otherwise stores `-1`.
- Calls F-1b7c3eab96db for the selected source and removes its mask from availability.
- Stores the selected source index.

Aggregate bit `0x400000` clears a nonnull caller slot. If option `0x4` is also set, the special-mode byte becomes 1 and the first record’s flag `0x80000` is cleared.

With no population iterations, aggregate flags remain all ones. These actions can therefore modify the nominal first-record flag word despite there being no logical record.

### Opening and diagnostics

F-f9f8cdbaee8c first receives the context and `0xffffffff`.

Each opening iteration captures record `+24`, the index cursor, before diagnostic or metadata calls. Context byte `+348` equal to 2 enables descriptions through F-1983453691c7 and emission of operation `0x6e` through F-0b0cd8d831b7. Description selection inspects source, alias, index address, access flags, and descriptor `+68`.

The selected source index is reread after diagnostics. F-49f750c2c596 receives metadata `+76` and a **fresh context `+0` value**, unlike the cached error-state address.

Opening requires metadata byte `+53` and word `+24` both to be zero:

- Nonzero operational descriptor emits `0x1f`.
- Otherwise, clear access bit `0x80000` invokes F-d0e9fafa98a9 with mode 13, or mode 9 when the special-mode byte is nonzero.
- Set bit `0x80000` invokes F-a836e5479ebf instead.

After ordinary opening, the special-mode byte is reread. If zero and metadata word `+4` is unsigned-below 64, the source column mask is read and its bit length computed. F-a2b3e96577b2 receives that length and the current program position minus two.

Within this eligibility block, record `+20` receives the source identifier. A subsequently read nonnull index address triggers F-71980e76ca3a and operations `0x62` and `0x0d`. The latter uses the cursor captured before diagnostics. F-f9f8cdbaee8c then receives the derived metadata value.

Dependencies can therefore change later field reads without changing the already captured opening cursor.

### Scan initialization and join test

The current program position is stored in header `+12`. Remaining-source mask halves start at all ones.

Before label calls, each iteration captures the selected source index, its source identifier, index address, index cursor, covering bit `0x80000`, and direction bit `0x200000`.

Two calls to F-bb6565faa675 supply the label stored at both `+28` and `+32`, then the continuation label at `+36`.

The join test deliberately uses **different source-index observations**:

- Positivity is tested using a fresh record `+0` read after both label calls.
- Entry bit `0x08` is tested using the source index captured before those calls.

If both conditions hold, context counter `+72` is incremented, its new value is stored at record `+12`, and operation `0x2f` is emitted. The tests need not concern the same source when dependencies mutate record `+0`. Other paths do not directly initialize join state.

The operational descriptor is read after these actions. If absent, access flags determine branch selection. Precedence is descriptor, `0x100`, `0x200`, `0x3000`, then ordinary scan.

### Descriptor-driven scan

Descriptor word `0` drives count-like loops. Descriptor `+4` and `+16` reference arrays with strides 12 and 8. F-cb297b788d6f receives the count-like value plus two to obtain a temporary base.

Consecutive argument positions, starting at one, are searched in the argument-use array and evaluated through F-c2e9c7166e37. Processing stops when a position is missing or the captured count is exhausted.

Two `0x2f` operations precede operation 100. Descriptor `+20` and `+24` supply operands. Descriptor `+28` selects final operand `0xfffffffe` when zero, otherwise `0xfffffff5`.

The captured count-plus-two span is compared with context `+56`; a larger span updates `+56` and `+60`. Descriptor `+28` is directly cleared. Associated terms whose argument-use byte is nonzero are passed to F-b4957f9fffe6; this marking loop rereads descriptor word `0` in its condition.

Continuation operation becomes 1 with the captured source identifier. Count/base arithmetic is pointer-shaped in the representation; complete validity requirements remain unresolved.

### Flag-selected scans

**Flag `0x100`.** F-7c42676bf762 searches class 3. F-d0b25ba0c106 processes its result, operations `0x25` and `0x2d` are emitted, and continuation operation becomes `0x17`. This branch does not directly establish every continuation field.

**Flag `0x200`.** Bound searches use classes `0x24` and `0x18`; captured direction exchanges their roles.

An absent starting bound emits `0x74` or `0x33`. A present bound invokes F-79845591166a, emits `0x6c` and direction-dependent `0x75` or `0x5f`, then calls F-65af7db35d2d with the context and the auxiliary output supplied through F-79845591166a. The bound is passed to F-b4957f9fffe6.

A present ending bound increments context `+72`, stores the identifier at record `+8`, and invokes F-c2e9c7166e37. Expression classification and direction select `0x45`, `0x46`, `0x47`, or `0x48`. Additional checking uses operation `0x27`, F-d2aa1dc1574b, and a value returned by F-e4b8d56f2a5d; that value is subsequently passed to F-65af7db35d2d with the context.

Continuation is `0x67` or `0x30`, with the captured source identifier. These F-65af7db35d2d calls establish operands and ordering, not release behavior.

**Flags `0x3000`.** An unmapped dependency receives local operation-table storage, an external source operand, and length 32. Only afterward are three external table words individually read. Neither transfer semantics nor table contents are established.

The prefix and indexed-column value are captured before F-18a2cf27be6c obtains prefix storage. An ordering optimization requires option `0x1`, a post-call access-flags read containing `0x100000`, index `+4` strictly greater than the saved prefix under signed 32-bit comparison, and a matching indexed column.

That final comparison rereads the column and follows the initially captured caller value: pointer at `+12`, address through that pointer, then word at that address `+40`. The chain has no explicit null checks.

Flags `0x10000` and `0x20000` enable bound searches. Index-direction data and captured direction determine starting and ending roles.

For a present starting bound, context `+84` is saved. If an ending bound also exists, `+84` is set to 1 before starting-bound expression evaluation. The saved value is restored afterward, overwriting any intervening dependency change.

Expression/key operations use F-c2e9c7166e37, F-7c9ca7739807, and emission dependencies. An absent starting bound may emit `0x71` when the ordering condition holds. Further operations include table-selected starts/stops and, conditionally, `3`, `0x41`, `0x35`, and `0x75`. Captured covering and direction bits govern later choices.

A value obtained from F-e4b8d56f2a5d is passed to F-65af7db35d2d with the context. Bound references are passed to F-b4957f9fffe6. Continuation becomes `0x67` or `0x30` with the captured index cursor.

**Ordinary scan.** Continuation becomes `0x67` with the captured source identifier. Operation `0x74` is emitted; its returned position plus one is stored at `+52`.

### Predicates and completion

After scan setup, F-1b7c3eab96db supplies the captured source identifier’s mask, which is removed from remaining-source masks.

Terms have 40-byte stride, status byte `+12`, and dependency halves `+32` and `+36`. Eligibility requires clear status mask `0x06` and no dependency overlap with remaining sources.

The predicate walks have different snapshot contracts:

- **First walk:** captures the term-array base and signed 32-bit term count before iteration. Positive captured counts determine its fixed iteration bound; pointer progression remains in 40-byte steps from the captured base. Emission-time changes to the analysis base or count do not redirect or resize this walk. When the currently read record join state is nonzero, eligibility additionally requires expression 16-bit flag 1.
- **Second walk:** runs only after a subsequent nonzero join-state read. Before it, record `+40` receives the program position, operation `0x2f` is emitted with operand 1, and F-9d122d3a77c6 is called separately with freshly read record source and index cursors. The walk then captures the term-array base again, but rereads the analysis term count at every signed loop comparison. Count changes can shorten or extend this walk; base changes during it do not redirect its pointer progression. No expression-flag restriction applies.

Eligible terms are passed to F-458b2df3f5a7 with the continuation label and operand 8. After each call, the same term’s status byte is reread and ORed with `0x04`.

Completion writes the last continuation label, initially zero, to header `+16`, invokes F-510f6a9797d0, and returns the allocation address. No final allocator-error check occurs.

## Side effects

Direct writes affect result storage, caller slots, context counters, temporary-span fields, descriptor `+28`, and term status. Program emission and earlier writes are not rolled back by the visible checked-error paths.

Both allocator-error checks reuse the captured allocator-state address even if context `+0` changes. Other dependencies can receive fresh context fields.

Successful completion does not call F-94aa0f9f3dc4. Failure calls F-510f6a9797d0 first, then F-94aa0f9f3dc4. Actual freeing, ownership transfer, nested-allocation ownership, and eventual destruction requirements are unknown. The same limitation applies to F-65af7db35d2d; interpreting it as temporary release is **inferred intent**, not an established effect.

A direct write establishes contents at that point only. Later dependencies, including final analysis teardown, are not assumed to preserve them.

## Dependencies

| Role | Opaque IDs |
|---|---|
| Analysis lifecycle | F-6b850a1fa55e, F-f59a6024d361, F-1ab2c04e200e, F-ef01475697c1, F-510f6a9797d0 |
| Allocation, cleanup, diagnostic | F-f053f140662a, F-94aa0f9f3dc4, F-2022b0f73f3b |
| Masks and candidates | F-1b7c3eab96db, F-6824980c644b, F-4b0df1412a85, F-11ed8242c40c |
| Labels and emission | F-bb6565faa675, F-887ba2404a49, F-2ea344827b50, F-0b0cd8d831b7, F-d2aa1dc1574b, F-a2b3e96577b2 |
| Metadata and opening | F-49f750c2c596, F-d0e9fafa98a9, F-a836e5479ebf, F-71980e76ca3a, F-f9f8cdbaee8c, F-1983453691c7 |
| Expressions and temporary-related calls | F-5736675b9034, F-458b2df3f5a7, F-c2e9c7166e37, F-79845591166a, F-e4b8d56f2a5d, F-cb297b788d6f, F-65af7db35d2d |
| Bounds, keys, terms, cursors | F-7c42676bf762, F-d0b25ba0c106, F-18a2cf27be6c, F-7c9ca7739807, F-b4957f9fffe6, F-9d122d3a77c6 |

Two dependencies lack supplied opaque IDs and contracts. Their length-260 and length-32 calls are established; clearing and copying are not.

## Acceptance examples

These are conditional static cases, not runtime observations. Referenced storage must remain valid.

1. **Initial count 65:** the limit-64 diagnostic precedes null return; analysis initialization and allocation are bypassed.

2. **Stable count 64:** allocation receives 4,972. Initial acceptance alone does not establish this operand if the count changes.

3. **Counts remain zero:** source-loop bodies do not execute. Aggregate flags remain all ones, so a nonnull caller slot is cleared. Option `0x4` causes the special-mode and nominal first-record flag writes. Final-label zero is written before teardown.

4. **Second checked error set:** F-510f6a9797d0 precedes F-94aa0f9f3dc4 and null return. No direct rollback is represented.

5. **Literal candidate behavior:** without other mutation, population selects source zero, stores zero flags, a null index address, and cursor `-1`. Candidate output at `+72` does not initialize descriptor `+68`.

6. **Mixed join indices:** suppose the pre-label index is zero, source zero has entry bit `0x08`, and a label dependency changes record `+0` to three. The join test can succeed: positivity concerns three, while the entry-byte test concerns zero. Conversely, changing a captured positive index to zero suppresses the branch.

7. **Predicate count changes:** if the first walk captures two terms, changing the analysis count to zero during its first emission does not remove its second iteration. If the second walk starts with two terms and its first emission changes the count to one, its next comparison ends the walk. Eligibility still depends on each term’s live field reads.

8. **Both indexed bounds present:** context `+84` is 1 immediately before starting-bound expression evaluation. The saved value replaces any dependency-written value afterward.

9. **Column-mask extremes:** on the applicable opening path, an all-zero mask yields bit length zero; only bit 63 set yields 64.

10. **Temporary-related call:** after the relevant F-79845591166a path, F-65af7db35d2d receives its auxiliary output. Acceptance requires that call and ordering, not evidence that memory was freed.

## Uncertainties

- **documented_only:** intended candidate selection; visible comparison results do not enable installation.
- **documented_only:** allocator zeroing, null/error conventions, and validity when the checked error byte is clear.
- **documented_only:** temporary mapping initialization and operation-table contents.
- **documented_only:** descriptor count/base interpretation and complete arithmetic-validity constraints.
- **documented_only:** external operand values and numeric operation semantics.
- **documented_only:** dependency preservation, ownership, release, and error contracts.
- **documented_only:** malformed-input behavior, overflow, reentrancy, and concurrency guarantees.

## Evidence

The supplied static representation establishes access widths, layout offsets, branch conditions, call operands, and ordering. In particular, it distinguishes the join test’s captured and reread indices, the predicate walks’ fixed versus live count bounds, and the operands passed to F-65af7db35d2d without establishing release semantics.

Dependency implementations and trusted clearing, copying, ownership, or operation definitions were not supplied. No runtime tests have been performed.
