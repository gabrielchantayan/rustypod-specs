<!-- Trusted provenance: F-cd37d86ba3dd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cd37d86ba3dd

## Purpose

F-cd37d86ba3dd performs a stateful, table-driven transformation involving byte substitution, four-word mixing, schedule-record reads, conditional auxiliary processing, and external output writes.

The established behavior depends on substantially more than its four explicit arguments. Inherited execution state supplies addresses, selectors, working values, and control information. Externally stored arithmetic words influence lookup addresses, mixing, iteration, and termination.

Block-oriented cryptographic processing is **inferred intent**, not an established algorithm identification. No cipher, mode, key size, padding convention, security property, or transformation direction is established.

The sole visible normal return is the 32-bit value zero. Memory writes precede that return. Zero is not independently established as a success status.

## Interface

### Explicit arguments and result

| Argument | Width and interpretation | Established role |
|---|---|---|
| First table address | 32-bit, represented as signed | Base for indexed 32-bit table reads; replaced internally on outer continuation. |
| Second table address | 32-bit, represented as signed | Another word-table base; likewise replaced internally. |
| Initial index contribution | Signed 32-bit | Contributes to the first composite word-table index. |
| Initial arithmetic contribution | Unsigned 32-bit | Adjusts initial word values; replaced before outer repetition. |
| Return | 32-bit | Zero on the sole visible normal-return path. |

The address arguments are not demonstrated bounded arrays. None of the arguments is established as a length, flag, or complete context object.

### Inherited prerequisites

Execution additionally requires initialized inherited values supplying:

- A schedule/context base, including a readable 32-bit field at displacement 0xF4.
- Sixteen byte-position selectors.
- Four recurrent word destinations.
- Separate word-working, byte-state, prepared-input, saved-word, auxiliary-scratch, and intermediate-storage regions.
- An initial substitution destination and substitution-table base.
- Source, external-output, auxiliary-source, control-word, and additional table addresses.
- Current and saved positions, continuation controls, and arithmetic contributions.

The initial substitution destination is **not established to equal** the inherited buffer address used twice in the pre-output dependency call.

All reached accesses require valid storage. No concrete minimum buffer lengths can be derived without the unresolved selectors, external values, and loop bounds. The complete entry ABI and independent callability remain **documented_only**.

### Layout and notation

Access widths are 8 bits for bytes and 32 bits for words. Schedule records have a 0x10-byte stride. Word-table banks use 0x400-byte spacing; byte-table rows use 0x100-byte spacing. An intermediate lookup layout also uses 0x800-byte contributions.

A through P below are contract labels for selectors, assigned by substitution-store order. They do not imply consecutive, nonnegative, or distinct displacements.

The four recurrent working-word slots are A, B, C, and D, addressed with **four times** their selectors. Schedule words, prepared-input words, saved words, and next-unit byte-state words instead use A, E, I, and M as **byte displacements**. These addressing conventions are not interchangeable.

Endianness, alignment requirements, and unaligned-access behavior are unresolved.

## Behavior

### Arithmetic and observation rules

Byte normalization adds 0xDA to an unsigned byte and retains the low eight bits. The normalized value is between zero and 255. Subsequent address arithmetic includes full-width operations and is not thereby restricted to that range.

Word calculations use 32-bit quantities, including multiplication, addition, complement, inclusive OR, and exclusive OR. Mixing repeatedly combines adjusted operands through sums and ORs of transformed operands. Differing external corrections prevent a justified blanket replacement with a named operation such as exclusive OR.

Unsigned operations retain 32-bit modular results. Signed overflow and target-dependent shift behavior are not sufficiently resolved for an independently portable implementation. Signed and unsigned right shifts both appear; signed-negative branch tests must not be replaced with unsigned comparisons.

Separate statements establish capture, read, and write boundaries. Operand-evaluation order within an individual expression is not established. Unless a capture is identified below, repeated external references must not be treated as one invocation-wide snapshot.

### Entry and schedule mixing

Entry performs reads immediately, without visible pointer, length, or context validation.

The initial processing reads a word through a composite inherited-table index containing the third argument, reads through an inherited word pointer, and combines those values with the fourth argument and external arithmetic words. Further byte-selected table reads through the first and second arguments produce working-word C. Another lookup-and-mixing group produces working-word D.

These stores occur before any eventual post-output termination decision. A condition permitting no further processing units does not make invocation access-free.

The schedule-mixing loop initializes its progression from external storage. Each iteration is guarded by a signed predicate involving the context field at 0xF4 and external arithmetic words. An entered iteration derives a record address with a 0x10-byte stride and performs these destination stores:

| Order | Working-word source | Schedule byte displacement | Destination |
|---|---|---|---|
| 1 | A | A | First recurrent word destination |
| 2 | B | E | Second recurrent word destination |
| 3 | C | I | Third recurrent word destination |
| 4 | D | M | Fourth recurrent word destination |

Each result combines the indicated working word, schedule word, and external adjustments.

Four table-driven working-word updates then occur in order A, B, C, D. State bytes are read as processing reaches them. Neither the destination stores nor the working-word updates constitute simultaneous assignments.

The progression increment depends on external values; neither a unit step nor a fixed iteration count is established.

After loop exit, four more recurrent-destination stores occur in the same source pairing and order. Each independently reads the context field and forms a schedule address using that field minus one, multiplied by 0x10. Earlier stores can affect later schedule accesses if storage aliases. A single captured schedule count is not established.

### Ordered substitution and external-value captures

The substitution stage performs sixteen byte stores to the current substitution destination. Each operation normalizes a selected byte-state byte, reads a substitution-table byte through position-specific arithmetic, and stores:

**122 − 127 × table-byte value, modulo 256.**

Signed interpretation of the table byte does not alter this final low-byte result.

| Order | Destination selector | Byte-state source selector |
|---|---|---|
| 1 | A | A |
| 2 | B | F |
| 3 | C | K |
| 4 | D | P |
| 5 | E | E |
| 6 | F | J |
| 7 | G | O |
| 8 | H | D |
| 9 | I | I |
| 10 | J | N |
| 11 | K | C |
| 12 | L | H |
| 13 | M | M |
| 14 | N | B |
| 15 | O | G |
| 16 | P | L |

Source bytes and table bytes are not collectively snapshotted. Earlier writes can affect later reads through aliasing.

For capture boundaries, call the repeatedly referenced external substitution-arithmetic word **S**. This is a contract label for external storage, not a claim that its value remains constant.

**Stores 1–6:**

- The first source byte is read and normalized.
- S is read and complemented into a cached complement.
- A cached offset is derived from that complement by exclusive OR with 0xFFFFFFFE, without another external read.
- Store 1 uses both cached values and an additional direct reference to S in its lookup expression.
- Store 2 reuses the cached complement and offset; one address term uses the cached offset minus one.
- Stores 3–6 reuse those captures; one address term uses the cached offset masked with 0xFFFFFFE4.

Consequently, writes during these six operations do not refresh those cached values. The direct S reference for store 1 remains distinct from the earlier capture.

**Boundary before store 7:**

After store 6, a raw value of S is captured. The seventh source byte is then read and normalized. A separate read of S supplies a new cached complement, and another read supplies a cached incremented value, S plus one. Store 7 additionally refers directly to S within its lookup expression.

Stores 8–12 reuse the raw capture, complemented capture, and incremented capture from this boundary. They do not refresh S for those terms.

**Boundary before store 13:**

After store 12, the same capture pattern repeats: raw S capture, thirteenth source-byte read, separate complemented S capture, and separate incremented S capture. Store 13 also contains a direct S reference. Stores 14–16 reuse this boundary’s three captures.

These independently read values are not guaranteed mutually consistent if storage can change between reads. No additional operand order is asserted inside store 1, 7, or 13’s expression.

The final complemented and incremented captures also feed the first three schedule-record address calculations following substitution. Thus their lifetime extends beyond store 16.

### Post-substitution combination and saved words

Four schedule-derived combinations update working words A, B, C, and D sequentially.

The first three schedule addresses use the retained substitution-stage captures and separate reads of the context field. Before the fourth combination, another external arithmetic word is read and shifted; derived values from that capture supply the fourth address and adjustments. Equality of all four record indices is not established.

Four adjusted working words are then stored into the saved-word region at byte displacements A, E, I, and M, in that order. These stores precede the optional pre-output dependency call.

### Pre-output dependency and output mapping

A signed predicate based on an indexed control word can call F-d2332752ccd0 with:

1. An inherited buffer address.
2. An inherited 32-bit quantity.
3. The same buffer address as argument 1.

The return value is ignored. An external arithmetic word used to initialize subsequent output processing is read before the conditional call and explicitly reloaded after the call when it executes.

Output mapping reads bytes from the **current substitution destination**, performs row-selected byte lookups with a 0x100-byte row stride, and writes bytes to the external output destination. Each entered iteration includes a source-byte read, lookup-byte read, and destination-byte store.

Position initialization, bounds, increments, and output offsets depend on external values. Exactly sixteen output stores are not independently established. No preservation of globals, tables, or pointed-to memory across the dependency is assumed.

After mapping, the current position is recomputed from the saved position and external adjustments. A signed continuation predicate can return zero here. Previously completed writes remain; next-unit preparation does not execute on that path.

### Next-unit preparation

If processing continues, a control-word predicate selects:

- **Byte-table preparation:** source-byte reads followed by position-dependent row lookups into prepared-input storage.
- **Word-table preparation:** nested word lookups into intermediate storage, word combinations, and shifted/truncated extraction into prepared-input bytes.

The second path includes both word and byte writes. Its counts and extraction positions depend on unresolved values; it is not established equivalent to direct byte-table substitution.

Another predicate selects the word-combination source:

- Auxiliary scratch, populated either by byte-table processing or by F-d2332752ccd0.
- The saved-word region.

The auxiliary dependency call receives an inherited auxiliary-source address, an inherited 32-bit quantity, and the auxiliary-scratch destination. Its return value is ignored.

Prepared-input words at A, E, and I are combined with the selected source, in that order. The fourth combination at M is common to both branches.

### Incremental destination and position transitions

The transition into next-unit state is not an atomic four-word replacement.

After the first three prepared-input combinations, the fourth prepared-input word is read and adjusted. **Before its combination is stored**, the first recurrent destination pointer is redirected to byte-state storage at displacement A. The fourth prepared-input combination is then stored.

Schedule-combined state preparation proceeds with these established boundaries:

| State destination | Ordering constraints |
|---|---|
| Byte-state A | The first destination pointer is already redirected. The first schedule word is read, then the first state word is written. |
| Byte-state E | After the first state write, the second destination pointer is redirected. The second schedule word is read and adjusted. The saved position is then set to current position plus 0x10, **before** the second state write. |
| Byte-state I | After the second state write, the third destination pointer is redirected, followed by its schedule read and state write. |
| Byte-state M | After the third state write, the fourth destination pointer is redirected, followed by its schedule read and state write. |

These schedule words use a record base derived from the context base plus selector A multiplied by 0x10, with byte displacements A, E, I, and M.

The early first-pointer redirection and intervening position update must not be moved after all four stores. Their aliasing consequences cannot be resolved without concrete addresses and inherited-state layout.

After the fourth state write, the context field at 0xF4 is read and arithmetic for the inner repetition decision begins. **Before that decision is evaluated, the substitution-destination pointer is reassigned to the inherited buffer address used as both address arguments of the pre-output dependency call.**

This reassignment persists on either continuation route:

- Inner repetition immediately returns to substitution using the new destination.
- Outer continuation rebuilds table selections and later reaches substitution with that destination still selected.

The initial destination need not equal this address. The transition occurs whether or not the pre-output dependency previously ran.

Outer continuation rebuilds word-table banks using 0x400-byte selector spacing, computes working words A and B, and prepares lookup/index contributions for reentry into the initial mixing path. It also replaces the internal uses of the explicit table arguments and fourth arithmetic argument. Neither continuation route returns unconditionally.

## Side effects

Direct effects include sequential writes to recurrent destinations, word-working storage, byte-state storage, substitution storage, saved words, prepared input, auxiliary scratch, intermediate storage, and external output.

Persistent execution-state changes include incremental redirection of all four recurrent destination pointers, the saved-position update, replacement of internal table/index contributions, and reassignment of the substitution destination.

There are two conditional dependency call sites, potentially encountered repeatedly. No direct allocation, release, file access, logging, explicit error report, rollback, synchronization, or atomic multiword update is visible.

No ownership transfer is established. The dependency’s retention, ownership, and release behavior remain unknown. Faults or nonreturning dependency execution may leave earlier writes observable.

No overlap policy is supplied. Aliasing must respect both sequential accesses and identified captures; neither unrestricted overlap safety nor wholesale input snapshots are established.

## Dependencies

### F-d2332752ccd0

The two established forms are:

- An in-place-address call before output mapping, with identical first and third address arguments.
- An auxiliary-preparation call whose third argument is auxiliary scratch.

Both supply three arguments, with a 32-bit middle quantity of unknown meaning. Neither return value is consumed.

Read/write extents, global effects, retained pointers, ownership effects, failure behavior, and return guarantees are **documented_only**. The dependency is not established to be a copy, allocator, releaser, or conversion operation.

External arithmetic storage is also behaviorally significant. Its individual reads, captures, and reloads govern lookup addresses, mixing, control predicates, and progression.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Normalization wraparound.** A selected byte of 0x26 normalizes to 0x00; 0xFF normalizes to 0xD9. Later arithmetic uses the wrapped byte value.

2. **Stored substitution values.** Lookup bytes 0x00, 0x01, and 0xFF produce stored bytes 0x7A, 0xFB, and 0xF9 respectively.

3. **Selector ordering.** Destination C uses source K; H uses D. Replacing the mapping with same-selector substitution does not satisfy the established behavior.

4. **Captured versus fresh external values.** If an early substitution write changes S through aliasing, stores 2–6 retain the first group’s cached arithmetic values. The captures before store 7 can observe the changed storage. Stores 8–12 retain those new captures until the next boundary.

5. **Distinct boundary reads.** If S changes between the raw, complemented, incremented, or direct reads around store 7 or 13, their values need not correspond to one snapshot. Equivalence is required only when the relevant read values actually agree.

6. **Destination transition.** Suppose the initial substitution destination differs from the inherited pre-output helper buffer, both are valid, and preparation reaches continuation. The next substitution stage writes to the helper buffer, on either continuation route, even if the helper call was skipped.

7. **Incremental state preparation.** The first recurrent pointer is redirected before the fourth prepared-input store. The saved position changes after the first state write and second schedule read but before the second state write.

8. **Skipped schedule loop.** If its initial predicate exits, the four post-loop destination stores still occur before substitution.

9. **Post-output termination.** A return selected after output mapping yields 32-bit zero without preparing another unit. Earlier output remains written.

10. **Invalid context count.** A zero context field is not visibly rejected before field-minus-one address formation. No clean error result is promised.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, inherited initialization, and independent callability.
- External arithmetic values, mutability, and concrete selector values.
- Endianness, alignment, signed-overflow behavior, and shift edge cases.
- Valid buffer sizes, schedule extents, and table bounds.
- Exact iteration counts, output extent, partial-unit handling, and termination guarantees.
- Concrete aliasing consequences of pointer redirection and position updates.
- Dependency semantics, ownership, memory retention, and global effects.
- Algorithm identity and intended security properties.

Known capture boundaries do not resolve unknown numeric values or establish operand order within individual expressions.

## Evidence

**Established static evidence:** the supplied function representation supports the access widths, addressing strides, ordered substitution mapping, arithmetic capture groups, schedule and state-store relationships, incremental pointer transitions, saved-position timing, substitution-destination reassignment, conditional dependency calls, and sole normal return of zero.

**Inferred intent:** fixed-block and cryptographic interpretations are plausible but unproven.

**Unavailable evidence:** caller initialization, external constant definitions, dependency implementation, target memory semantics, and runtime observations were not supplied. No runtime tests have been performed.
