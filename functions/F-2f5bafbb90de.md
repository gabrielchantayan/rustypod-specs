<!-- Trusted provenance: F-2f5bafbb90de; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2f5bafbb90de

## Purpose

F-2f5bafbb90de performs a stateful, table-driven transformation involving byte substitutions, 32-bit word combinations, schedule-like records, output mapping, and conditional preparation of subsequent input.

Established behavior includes ordered memory updates and reads of constant-bearing global inputs before and after dependency calls. Those global inputs are not established as immutable. In particular, an output-loop initializer is read before an optional call and explicitly reloaded if that call returns normally.

The representation does not establish a named cryptographic algorithm, transformation direction, or independently usable four-argument interface. Block-oriented and schedule-oriented terminology describes layout and dataflow, not an algorithm identification.

The only visible normal return is the 32-bit value zero, after output processing and a termination decision. Zero is not established as a validated-success status.

## Interface

### Explicit arguments and result

| Argument | Width and interpretation | Established use |
|---|---|---|
| First | 32-bit address-valued quantity | Base for indexed word-table reads; later replaced internally by a derived bank address. |
| Second | 32-bit address-valued quantity | Another word-table base; also replaced during continued processing. |
| Third | Signed 32-bit displacement | Selects the first visible byte from an incoming byte-source base. |
| Fourth | Unsigned 32-bit adjustment | Participates in initial address and word arithmetic; later replaced internally by a freshly read global value. |

The result is 32 bits. No explicit error-return alternative is visible.

### Required additional entry state

The explicit arguments are insufficient to invoke the visible behavior independently. Additional incoming state supplies:

- A byte-source base and previously prepared intermediate values.
- A context containing schedule-like records and a 32-bit field at byte offset 244.
- Four writable word destinations.
- Working-byte and accumulator storage.
- Substitution, word-table, and position-dependent byte-table bases.
- Input, output, external scratch, saved-state, and auxiliary-buffer addresses.
- Progress, limit-like, and configuration-like values.
- Arguments and storage used by F-d2332752ccd0.

Initialization, allocation extents, and ownership of these resources are not fully established.

### Position vocabulary and layouts

This contract uses selectors **A through P** as independent position names. They are not known numeric indices. Distinctness, ordering, and confinement to 0–15 are not established.

A, B, C, and D recur as schedule-word byte offsets. A, E, F, and G recur as accumulator indices multiplied by four. Byte offsets and word indices must not be interchanged.

Established access widths and strides:

| Resource or operation | Width or stride |
|---|---:|
| Source, substitution, and mapped-output accesses | 8 bits |
| Schedule, accumulator, context-field, and word-destination accesses | 32 bits |
| Schedule records | 16 bytes |
| Position-dependent byte-table rows | 256 bytes |
| Recomputed word-table banks | 1,024 bytes |
| Additional preprocessing-table dimensions | 2,048 and 1,024 bytes |

Strides do not establish valid ranges or allocation sizes. Byte order, alignment requirements, and target address-wrap behavior remain unresolved.

### Named global inputs

The following independent names distinguish relevant constant-bearing global inputs. Their values and mutability are unknown; their visible reads are part of the contract.

| Name | Role |
|---|---|
| **Shared adjustment** | Used in round arithmetic, read as the output-loop initializer before the optional in-place call, explicitly reloaded after that call, and read again during progress calculation. |
| **Working adjustment** | Used in entry calculations, subsequent-input preparation, mixing, and working-state initialization. |
| **Position displacement** | Used in schedule addressing, output positions, progress calculation, and subsequent-input addressing. |
| **Round-bound displacement** | Used in round and output-loop predicates. |
| **Predicate anchor** | Used in round and output-loop predicates. |
| **Output-bound displacement** | Additional output-loop predicate input. |
| **Output predicate mask** | Used in the output-loop predicate’s bitwise construction. |
| **Output predicate correction** | Another output-loop predicate input. |
| **Mapping bias** | Used in table addressing and output-loop progression. |
| **Substitution-address bias** | Read during substitution addressing and the optional-call predicate. |
| **Word-combination bias** | Used in working-state combinations, including after auxiliary dependency calls. |
| **Preparation-index bias** | Used in preprocessing indices and shifts. A signed-shift-derived value is also saved before input preparation. |

Other global inputs control continuation predicates, preprocessing loops, table-address construction, and substitution-repeat decisions. These are separate inputs, not aliases of the named values merely because their expressions look related.

Global operands participate in 32-bit calculations. Their backing-storage widths and declaration properties are not completely established.

## Behavior

### Arithmetic and entry

A recurring byte normalization is

\[
n=(b+218)\bmod 256,
\]

with \(b\) obtained as an unsigned byte.

Normalization does not restrict the eventual effective table index to 0–255: subsequent arithmetic includes complements, multiplication, masks, OR, and XOR.

Word combinations use adjusted operands, multiplication by negative two, OR, and further additions. They must not be replaced by XOR or another familiar operation without proving the required identities for the actual global values.

The visible calculations use 32-bit quantities, including signed interpretations for comparisons and selected right shifts. Full overflow and address semantics remain unresolved. One extraction shift masks its count to eight bits, not visibly to 0–31.

The first visible operation reads a byte using the incoming source base and third argument. No null check, range check, or zero-length guard precedes it.

Initial table reads and word combinations update accumulator F and then G. Other state is used without visible initialization, making prepared entry state a precondition.

### Round processing

A global-derived initial round value is established before the round predicate. The predicate reads the context field at offset 244 and additional global inputs. Neither a concrete round count nor an ordinary increment-by-one interpretation is established.

Each accepted round derives a schedule-record address with a 16-byte stride and performs four destination writes:

| Order | Accumulator index | Schedule byte offset |
|---:|---|---|
| 1 | A | A |
| 2 | E | B |
| 3 | F | C |
| 4 | G | D |

Each destination update completes before the next. Later reads can therefore observe earlier writes if storage overlaps.

Four accumulator calculations then use these working-byte source groups:

| Accumulator written | Source positions |
|---|---|
| A | A, H, I, J |
| E | B, K, L, G |
| F | C, M, F, N |
| G | D, E, O, P |

Stores occur in that order. Pointer formation is not necessarily adjacent to dereferencing: in one group, a pointer is formed, another table is read, and the saved pointer is then dereferenced. Uniform four-table read ordering is not established.

The round-update expression includes additional global-dependent arithmetic. Its literal addition of one does not establish a net step of one.

After round exit, four more destination updates occur in A/E/F/G order. Their schedule address uses the context field decreased by one. The field is read again for successive updates rather than captured once for all four. A zero field therefore does not establish an empty operation or prevent addressing before the nominal record base.

### Substitution and permutation

A reached substitution phase performs sixteen interleaved source reads, substitution-table reads, and byte stores.

For a selected table byte \(t\), the stored byte is

\[
(122-127t)\bmod 256.
\]

| Write | Destination | Working-byte source |
|---:|---|---|
| 1 | A | A |
| 2 | E | H |
| 3 | F | I |
| 4 | G | J |
| 5 | B | B |
| 6 | H | K |
| 7 | O | L |
| 8 | N | G |
| 9 | C | C |
| 10 | K | M |
| 11 | I | F |
| 12 | P | N |
| 13 | D | D |
| 14 | M | E |
| 15 | L | O |
| 16 | J | P |

The substitution-address bias is not visibly captured once for the whole phase. Derived values are retained across early writes; further reads occur while preparing the seventh and thirteenth writes, and address expressions also contain direct global references. A phase-wide immutable snapshot is unsupported.

Address expressions differ between positions. Their equivalence is not established.

No input snapshot is made. If a destination overlaps later working-byte sources, substitution-table bytes, or global storage, earlier stores can affect later reads.

### Saved state and the first dependency boundary

After substitution, four schedule-derived combinations update accumulators. These calculations retain some earlier derived adjustment values and obtain further adjustment material from another constant-bearing input.

Four adjusted accumulator words are then stored to saved-state storage at byte offsets A, B, C, and D, in that order.

The following sequence is established:

1. All four saved-state stores complete.
2. A selected word is read from a configuration-like array, and a gate intermediate is calculated.
3. The **shared adjustment** is read and saved as the prospective output-loop initializer.
4. The optional-call predicate is evaluated using the gate intermediate and reads of the **substitution-address bias**.
5. If selected, F-d2332752ccd0 is called with the same external address as its first and third arguments.
6. After normal return from that call, the **shared adjustment is explicitly read again**, replacing the previously saved initializer.
7. Output-loop predicate evaluation follows.

On the no-call path, the saved pre-call-site initializer is retained. There is no corresponding unconditional reload before the first output predicate.

The call’s return value is not visibly tested. The saved-state stores are not deferred until after the call, and the earlier initializer is not authoritative when the call executes.

### Output mapping and later global reads

The output-loop predicate freshly references the round-bound displacement, predicate anchor, output-bound displacement, output predicate mask, and output predicate correction. These references occur after the optional call on the call path; they are not values snapshotted before it.

For each accepted output iteration:

- A scratch byte is read at an address involving the current iterator and a current reference to the position displacement.
- That byte is normalized modulo 256.
- The mapping bias is read to derive a complemented value and a signed-shift-derived adjustment.
- A byte is read from a position-dependent table with a 256-byte row stride.
- The mapped byte is stored to external output.
- The iterator is updated using the iteration’s retained complemented value and shift-derived adjustment.

The mapping expression also directly references the mapping bias, and address expressions reference the position displacement. These direct references must not be replaced by a universal pre-call snapshot. Conversely, the iterator update uses the derived values retained within that iteration; it is not specified as recomputing them after the output store.

After output-loop exit, progress is replaced by an expression using an earlier progress-related value, a fresh reference to the position displacement, and a fresh reference to the shared adjustment. The shared adjustment used here is not necessarily the output-loop initializer.

Continuation-predicate global inputs are then read. A terminating decision returns zero only after the preceding output phase. The phase may itself execute no iterations; its concrete bounds remain unresolved.

### Subsequent-input preparation

If processing continues, the function reads a configuration-like word and the working adjustment. It also derives and saves a signed-shift value from the preparation-index bias.

A configuration-dependent branch selects:

- Position-dependent byte-table preparation of a local input buffer; or
- Word-table expansion into larger scratch storage, word combinations, and byte extraction into that buffer.

The expanded path uses 2,048-byte and 1,024-byte table dimensions. Its extraction shift counts are not proven to remain below 32.

Preprocessing expressions contain additional global references after the first dependency boundary and after output stores. No entry-time snapshot of these inputs is visible. Explicitly saved intermediates remain saved values until overwritten; direct global references are fresh references.

### Mixing and the second dependency boundary

Another predicate chooses either saved state or a local auxiliary buffer as mixing input.

The auxiliary buffer is prepared through position-dependent byte tables or through F-d2332752ccd0, with an external source as the first argument and local auxiliary storage as the third.

On the dependency path, no call return value is tested. After normal return, the function reads prepared-input and auxiliary words and directly references the **working adjustment** and **word-combination bias** in the mixing calculations. It does not establish that those globals retain their pre-call values.

Four prepared-input word updates occur at A, B, C, and D. The first three are performed within the selected branch; the fourth follows using the selected mixing-source pointer. Each store precedes the next update.

Four schedule combinations then initialize working-state words at A, B, C, and D, with destination pointers redirected to those locations. A progress-related saved value is assigned current progress plus 16 between the first and second working-state stores. Scratch selection is subsequently redirected to external storage.

A further global-dependent predicate either repeats substitution directly or selects additional table preparation. Additional preparation derives 1,024-byte word-table banks, computes accumulator state, and returns to outer processing. A fixed number of rounds or exactly one substitution phase per block is not established.

## Side effects

Visible writes include destination words, accumulators, working state, saved state, preprocessing scratch, auxiliary storage, and external output bytes. Internal pointer selections, table bases, and progress values also change.

Global reads are ordered relative to preceding stores and dependency calls as described above. The contract does not permit treating all constant-bearing data as one immutable configuration snapshot.

There is no visible allocation, release, rollback, exception construction, or explicit error-reporting operation in F-2f5bafbb90de itself. This does not constrain dependency behavior.

Valid backing storage is required for every actual effective address. No general validation protects accesses. Writes before a fault, nontermination, or dependency failure are not visibly rolled back.

Aliasing is neither generally prohibited nor safely abstracted away. Disjoint storage can be a sufficient usage restriction, but is not an established source requirement. Ownership transfer, pointer retention, and release rights are unknown.

## Dependencies

### F-d2332752ccd0

This is the only visible direct call dependency.

| Call form | Established argument relationship |
|---|---|
| Optional call after saved-state production | First and third arguments are the same external address. |
| Auxiliary-buffer preparation | First argument is an external source; third argument addresses local auxiliary storage. |

The middle argument is unresolved in both forms. Its interpretation as length, count, mode, or another quantity is unknown.

No returned value is visibly used as a status discriminator.

The dependency must not be assumed to preserve globals, leave unrelated memory unchanged, initialize every subsequently read byte, retain no pointers, or acquire or release ownership.

Caller behavior distinguishes the boundaries: the first call has an explicit shared-adjustment reload; the second is followed by fresh working-adjustment and word-combination-bias references without an equivalent dedicated reload assignment.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Byte arithmetic

A source byte of 38 normalizes to zero; 255 normalizes to 217.

If the selected substitution byte is 0, 1, or 255, the stored byte is respectively 122, 251, or 249. These values do not determine the lookup address.

### Permutation and overlap

With distinct selectors and disjoint regions, the second substitution write targets E using source H.

If all four round destinations alias one word without overlapping inputs, four sequential stores still occur; the fourth determines the final value. Snapshotting or coalescing the writes is not generally equivalent.

### Optional call changes the initializer

Suppose saved-state production completes, the pre-call shared-adjustment read yields \(x\), the call is selected, and the global contains \(y\) when the explicit reload executes. The first output predicate receives \(y\), not the saved \(x\).

This does not guarantee any output iteration: predicate globals and \(y\) still determine that decision.

### No call retains the saved initializer

If the optional call is skipped, the initializer remains the value already read before evaluating its predicate. Replacing that saved value with an added later read is not established behavior.

### Later global reads are independent

If the dependency changes an output-predicate input or mapping bias and returns normally, subsequent direct references use the values available at those read sites, not a mandated pre-call configuration.

Likewise, the shared adjustment used for progress calculation is read after output emission; it is not required to equal the initializer.

### Auxiliary call changes mixing inputs

If the auxiliary dependency returns and the working adjustment or word-combination bias has changed, the subsequent direct references must not be replaced by saved pre-call values. Required buffer validity and callee initialization remain separate preconditions.

### Output and termination

If output iterations execute and the subsequent termination predicate selects return, their stores precede the zero return. A zero context field alone does not justify early return before schedule addressing.

## Uncertainties

The following remain **documented_only**:

- Complete entry state and initialization.
- Global values, backing-storage widths, mutability, and concurrent-access rules.
- Concrete selectors, loop counts, progress increments, and valid schedule-field ranges.
- Effective table indices, allocation extents, byte order, alignment, and complete shift semantics.
- Supported overlapping-storage configurations.
- Dependency memory, ownership, failure, and global-modification contracts.
- Fault behavior, guaranteed termination, and valid zero-length invocation behavior.
- Exact ordering among multiple operand reads within one expression where the representation does not establish it.

These unknowns do not erase established sequencing across separate stores, saved assignments, calls, and explicit reloads.

## Evidence

Established static evidence includes byte and word access widths, normalization and affine byte arithmetic, table strides, ordered stores, conditional dependency calls, pointer redirection, output-before-return ordering, and the sole visible normal return value.

The global-read contract follows visible saved assignments, direct references, the pre-call shared-adjustment read, its explicit post-call reload, and later references during output, progress calculation, preprocessing, and mixing.

Algorithm identity is inferred intent only. No runtime execution, tests, dependency inspection, or output-vector validation has been performed.
