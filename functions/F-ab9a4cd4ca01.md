<!-- Trusted provenance: F-ab9a4cd4ca01; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ab9a4cd4ca01

## Purpose

F-ab9a4cd4ca01 performs a stateful, table-driven transformation comprising byte-index preparation, 32-bit table lookups, schedule-dependent word combinations, ordered byte substitution, conditional auxiliary processing, and output encoding. It can prepare further input material and repeat through either of two continuation routes.

**Established static evidence:** access widths, relative phase ordering, explicit read/write interleaving, selected caching boundaries, two conditional dependency-call sites, and a sole visible normal return value of zero.

**Inferred intent:** a nominal 16-byte, four-word transformation with schedule-driven rounds. No particular cryptographic algorithm, mode, padding rule, direction, or security property is established.

**documented_only:** numerical behavior requiring missing table contents, global values, hidden entry-state definitions, dependency semantics, or target execution rules.

This is a static behavioral contract. No runtime tests have been performed.

## Interface

### Declared inputs and result

| Input or result | Representation | Established role |
|---|---|---|
| First table address | 32-bit address-bearing value | Base for indexed 32-bit reads; replaced during outer continuation. |
| Second table address | 32-bit address-bearing value | Base for another indexed 32-bit lookup family; also replaced during outer continuation. |
| Initial byte index | 32-bit integer | Displacement selecting the first source byte, not an established length. |
| Initial byte source | Byte-addressable pointer | Supplies the first lookup-driving byte. Outer continuation replaces it with the internal state region. |
| Return value | 32-bit value | Zero on the sole visible normal return path. |

The declared inputs do not independently initialize the operation. Additional live entry state supplies the schedule/context address, lookup bases, selectors, destination pointers, working regions, counters, branch controls, extent-related values, and partially accumulated data.

The complete calling convention for this additional state is **documented_only**. Missing definitions must not be interpreted as initialization to zero or permission to supply uninitialized storage.

### Regions and position roles

P0 through P15 identify sixteen logical byte-position roles. They do not assert numerical offsets, distinctness, consecutiveness, or bounds.

The four principal word-lane byte displacements are P0, P4, P8, and P12. Corresponding accumulator slots use selectors P0, P13, P10, and P7 as **word indices**. Multiplication by four applies to those accumulator indices, not automatically to byte-position roles elsewhere.

Logical regions include state bytes, accumulators, a prepared block, an auxiliary block, a saved word snapshot, expanded lookup intermediates, a substitution destination, and final output. Physical separation is not established.

The schedule/context includes a 32-bit control field at byte displacement 244. Schedule records have a 16-byte stride. Position-specific byte-table banks have a 256-byte stride; word-table banks have a 1,024-byte stride. Expanded preparation additionally uses 1,024-byte and 2,048-byte lookup subregion strides.

### Preconditions and ownership

Every reached byte access requires one accessible byte; every reached word access requires four accessible bytes. Required total capacities depend on hidden selectors, constants, branch outcomes, and iteration counts.

No visible null, capacity, alignment, or overlap validation exists. Target-specific alignment and fault behavior are **documented_only**.

No allocation, release, or ownership transfer is explicitly performed by this function. Dependency arguments do not establish whether the dependency retains, modifies, owns, or releases referenced memory.

## Behavior

### Representation and arithmetic

Source bytes used to drive lookups are interpreted as unsigned eight-bit values. Their preliminary adjustment is:

\[
(b+218)\bmod256.
\]

Thus bytes 0, 37, 38, and 255 produce preliminary values 218, 255, 0, and 217 respectively. Further address arithmetic follows; these values are not necessarily final table indices.

Word computations involve 32-bit addition, subtraction, multiplication, complement, inclusive OR, exclusive OR, and shifts. Many branch decisions interpret a resulting 32-bit pattern as signed and test its sign.

Modular identities in this document use reduction modulo \(2^{32}\). This does not establish portable overflowing signed-language semantics. Signed right shifts, pointer arithmetic, and oversized shifts remain subject to the target execution contract.

The recurring word-combination expressions must not be replaced with XOR or another familiar primitive without proving the required constant relationships and arithmetic semantics.

### Entry and initial accumulator completion

There is no visible preliminary extent check.

The first source byte is read from the declared initial source at the declared index. Its lookup result contributes to an already partially formed accumulator. Later entry-phase lookup bytes come from internal state.

The entry phase completes accumulator stores for P10 and P7. It does not first initialize every accumulator or state byte.

### Schedule-loop read/write interleaving

A constant-dependent signed predicate decides whether each inner iteration is accepted. Accepted iterations use a selected schedule record and process principal lanes in order P0, P4, P8, P12.

Processing is **lane-interleaved**, not a four-word read followed by a four-word write:

- The first schedule word is read, its lane combination is formed, and the first destination is written before the second schedule word is read.
- The second lane is read, combined, and written before the third schedule-word read.
- The third lane is completed before the fourth schedule-word read.
- The fourth destination is written before the subsequent accumulator-rebuild phase.

Accumulator reads can occur more than once while forming one destination value. The visible accesses must not be collapsed into an unconditional single accumulator snapshot.

The selected record base is calculated before the first lane and reused across that iteration’s four schedule-word accesses. Earlier destination writes can nevertheless affect later schedule words, accumulator words, or globals if addresses overlap.

After all four destinations are written, state-byte-driven word lookups rebuild accumulator slots in order P0, P13, P10, P7. The iteration value then advances through constant-dependent arithmetic.

The initial iteration value, accepted record sequence, increment, and termination threshold are **documented_only**.

### Post-loop destination writes

Loop exit is followed by four more principal-lane destination writes, including when no inner iteration was accepted.

These writes are also lane-interleaved: read the selected schedule word, combine with the corresponding accumulator, write that destination, then proceed to the next lane.

Each lane separately reloads the context control field and addresses a record indexed by that observed value minus one. There is no established single control-field snapshot covering all four lanes. An earlier destination write can therefore affect a later control-field or schedule-word read through aliasing.

### Ordered byte substitution

The substitution phase performs sixteen one-byte stores. Each operation reads its source state byte, prepares its lookup index, reads one table byte, transforms that byte, and writes its destination.

For table-byte pattern \(t\), the stored result is:

\[
(122-127t)\bmod256.
\]

The order and role mapping are:

| Store | Source | Destination |
|---:|---|---|
| 1 | P0 | P0 |
| 2 | P1 | P13 |
| 3 | P2 | P10 |
| 4 | P3 | P7 |
| 5 | P4 | P4 |
| 6 | P5 | P1 |
| 7 | P6 | P14 |
| 8 | P7 | P11 |
| 9 | P8 | P8 |
| 10 | P9 | P5 |
| 11 | P10 | P2 |
| 12 | P11 | P15 |
| 13 | P12 | P12 |
| 14 | P13 | P9 |
| 15 | P14 | P6 |
| 16 | P15 | P3 |

This is a permutation of roles, not proof of sixteen distinct physical destinations. There is no complete source snapshot: an earlier store can affect a later state-byte or table read.

### Substitution global-load and reuse boundaries

For this subsection, **G** denotes the single global reference supplying several substitution-address terms. This is an explanatory label, not an additional input or a claim that G is immutable.

The sixteen stores have three caching groups: **six, six, and four**. These are not interchangeable with independently reloading G for every store.

**Stores 1–6:**

- The P0 source byte is read before the cached complement of G is formed.
- A second cached term is derived from that complement by exclusive OR with the 32-bit pattern `0xFFFFFFFE`.
- Store 1 also contains a separate direct observation of G in its address expression.
- Stores 2–6 reuse the cached terms. Store 2 uses a decremented derived term; stores 3–6 use a masked derived term.

Consequently, the separate direct observation in store 1 need not equal the observation used to form the cached complement.

**Stores 7–12:**

- A raw observation of G is retained before the P6 source-byte read.
- After that source read, the complement of G and an incremented value of G are formed from separate observations.
- Store 7 additionally contains a direct G reference.
- Stores 8–12 reuse the retained raw value, complement, and incremented value without independently refreshing them for each store.

**Stores 13–16:**

- A new raw observation is retained before the P12 source-byte read.
- The complement and incremented value are again derived from separate observations after that source read.
- Store 13 contains another direct G reference.
- Stores 14–16 reuse this group’s cached values.

A substitution destination overlapping G can change later explicit observations while leaving previously cached values unchanged. Neither one phase-wide G snapshot nor one fresh snapshot per store preserves this structure in general.

These statements establish ordering across separate operations. They do not impose an otherwise unavailable total evaluation order on all operands within one compound expression.

### Post-substitution accumulator updates and snapshot

Four accumulator updates follow substitution, again in corresponding lane order. Each schedule read and accumulator write precedes the next lane’s schedule read.

For the first three lanes, the record adjustment uses the final substitution group’s cached complement and cached incremented value. Those values came from **separate reads of G**.

If those reads both observed the same 32-bit value \(g\), then:

\[
\mathord{\sim}g+(g+1)\equiv0\pmod{2^{32}}.
\]

Only under that equal-read-value assumption does each of these record indices reduce to the context control value observed for that lane. Without it, the retained adjustment is **documented_only**, and its separate-read origin must be preserved.

The fourth lane instead derives a shifted value from another global reference and combines it with an exclusive-OR-derived value. Its record adjustment is not established as equal to the first three lanes’ adjustment.

All four accumulator updates precede four saved-snapshot word stores. Snapshot stores occur in principal-lane order and include retained adjustments derived for the fourth lane. Their later byte interpretation depends on target byte order.

### Conditional call and output encoding

A control predicate can invoke F-d2332752ccd0 with equal first and third address arguments and an opaque second argument.

The return value is not inspected. A global-derived output-loop starting value is loaded before the branch and explicitly loaded again after the call when the call occurs. The post-call load is a new observation, not permission to reuse the pre-call value.

The output loop reads a substitution-destination byte, prepares an index, reads a position-specific byte-table entry, and writes that entry directly to final output. Table-bank spacing is 256 bytes.

Within an accepted output iteration, a complement-derived global value and its signed-right-shift-derived term are cached and reused for the destination address, lookup address, and counter advancement. These retained values must not be replaced by unrelated fresh reads at each use.

Exact output-loop bounds, placement adjustments, and increments are **documented_only**. Sixteen substitution stores do not establish sixteen output stores.

### Position advancement and termination

After output encoding, the current position is replaced by an expression involving a saved position and globals. A signed predicate involving that new position and extent-related state then decides whether to return zero.

Termination therefore occurs after the current substitution, accumulator updates, snapshot writes, selected dependency call, and output encoding. An apparently empty extent does not establish a no-access return.

If termination is not selected, continuation preparation begins.

### Continuation preparation and auxiliary selection

One branch prepares input through position-specific byte tables. Another uses expanded word lookups, intermediate-word combinations, and byte extraction.

The expanded path includes variable shifts whose count expressions retain eight low bits. Such masking does not prove that every count is below 32. Validity and oversized-shift behavior are **documented_only**.

Before input preparation, a signed-right-shift-derived value is computed from a global reference. It is reused in preparation arithmetic rather than automatically refreshed at every use.

Another branch selects either the saved snapshot or an auxiliary block. The auxiliary block is populated through byte-table processing or by F-d2332752ccd0 with an auxiliary source, an opaque second argument, and the auxiliary-block destination.

The auxiliary call does not implicitly refresh previously computed values. Conversely, explicit global references in the word combinations following that call are post-call observations; their values must not be assumed equal to pre-call observations.

The supplied representation retains the earlier signed-shift-derived preparation value through the auxiliary-call path, but does **not** show a subsequent read of that particular value before it is replaced by a schedule-word value. A claim that it influences arithmetic after this call is therefore not established by the supplied evidence.

### Continuation word writes and routing

The prepared block is combined with the selected snapshot or auxiliary block in principal-lane order. Each lane’s reads and combination are followed by that lane’s prepared-block write before the next lane is processed. The fourth lane uses the selected source after the first three writes.

Four schedule combinations then populate internal state:

- The schedule record base is calculated before the first lane and retained.
- Each lane’s schedule word is read and combined with prepared-block data.
- That state word is written before the next lane’s schedule-word read.

Thus continuation-state writes are not a batch operation over four previously captured schedule words.

During setup, the four destination pointers are redirected to the corresponding internal-state locations. The saved position is assigned current position plus 16 between the second lane’s schedule read and its state write. The substitution-destination base is reassigned before the continuation route is taken.

A context-dependent predicate selects direct re-entry into substitution or an outer accumulator-rebuild route. The outer route selects 1,024-byte word-table banks, replaces the first and second effective table bases, rebuilds accumulators, and replaces the declared initial source and index with internal state and an internal selector.

## Side effects

Established side effects include ordered byte and word writes to the described regions, destination-pointer redirection, position updates, conditional dependency calls, and repeated context and global reads.

No direct global assignment is visible. That does not prevent indirect global modification through aliased destinations or dependency effects.

There is no visible rollback, recovery, or explicit error return. A fault or non-returning dependency can leave earlier writes observable. Zero signifies the visible normal return path, not validated input or transactional success.

In-place operation is neither generally prohibited nor proven safe. Correctness under overlap depends on the actual read/write and caching boundaries, including overlap with global storage.

## Dependencies

### F-d2332752ccd0

Two conditional call shapes are established:

1. Equal first and third address arguments, with an opaque second argument, before output encoding.
2. Auxiliary source and auxiliary-block destination addresses, with an opaque second argument, during continuation.

Neither call’s return value is visibly checked.

Argument meanings, byte extents, overlap support, retention, ownership, release, global modification, failure signaling, and non-returning behavior are **documented_only**.

Previously computed caller values and subsequently executed global reads are distinct evidence categories. A dependency’s unknown global effects do not justify recomputing cached values; neither do cached values justify suppressing explicit post-call reads.

No other dependency call is visible.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial source:** Given valid hidden state, the first lookup-driving byte comes from the declared source at the declared index, even though later outer iterations use internal state.

2. **Byte wraparound:** Source byte 38 produces preliminary adjusted value zero. This does not require final table entry zero.

3. **Stored width:** Reached substitution table bytes 0, 1, and 255 produce stored bytes 122, 251, and 249 respectively.

4. **Inner-loop aliasing:** If the first destination overlaps the second schedule word, the second lane reads after the first destination write. Preloading all four schedule words is not generally equivalent.

5. **Zero inner iterations:** Rejection of the initial inner predicate skips inner-body writes but still permits the four post-loop destination writes before substitution.

6. **Control-field aliasing:** If an early post-loop destination changes the context control field, the next lane uses its own subsequent control-field observation.

7. **Grouped substitution caching:** If an early substitution store changes G, later stores in that caching group retain their cached terms. Subsequent explicit G reads may observe the change.

8. **Conditional cancellation:** Equal G observations used for the final group’s complement and increment permit the first three post-substitution record adjustments to cancel. Unequal observations do not establish cancellation.

9. **Selected output-stage call:** Acceptance of its predicate requires the equal-address dependency call before output encoding and the explicit global reload afterward.

10. **Auxiliary-call boundary:** If the auxiliary-block call changes a global used by subsequent prepared-block combinations, those explicit post-call reads may observe the changed value. Earlier cached values are not thereby refreshed.

11. **Continuation aliasing:** If the first internal-state write overlaps the second continuation schedule word, the second lane observes memory after the first write.

12. **Termination:** Selection of the post-encoding return yields zero and skips continuation preparation without undoing earlier writes.

13. **Invalid storage:** Insufficient capacity or an invalid address does not imply a defined error result.

## Uncertainties

The following remain **documented_only**:

- Complete ABI and hidden-state initialization.
- Global values, table contents, mutability, and equality across separate reads.
- Physical position offsets, distinctness, region capacities, and output length.
- Exact loop bounds, branch thresholds, increments, and termination guarantees.
- Target byte order, alignment, signed arithmetic, and shift semantics.
- Effects and legality of arbitrary overlap or concurrent modification.
- Dependency behavior and ownership effects.
- Algorithm identity and security properties.

The requested assertion of downstream use of the earlier signed-shift-derived preparation value after the auxiliary-block call is not supported by a visible consumer in the supplied representation. Its lack of refresh is established; post-call influence is not.

## Evidence

This contract uses only the supplied static representation and opaque dependency mapping. Embedded prior prose and reviewer feedback are not independent behavioral evidence.

The representation supports the access widths, lane-interleaved schedule reads and destination writes, sixteen substitution mappings, six/six/four caching boundaries, separate global observations underlying conditional cancellation, repeated context reads, dependency-call shapes, continuation assignments, and sole visible normal return.

Unknown numerical values do not erase established load/reuse boundaries. Conversely, algebraic cancellation requires equality of the actual observations involved.

No implementation inspection beyond the supplied material, dependency inspection, runtime execution, or runtime verification was performed.
