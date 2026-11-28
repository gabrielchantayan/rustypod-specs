<!-- Trusted provenance: F-fdcd1d8cdc97; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fdcd1d8cdc97

## Purpose

F-fdcd1d8cdc97 transforms byte-addressed working state through word-table lookups, combinations with round records, ordered byte substitutions, and position-dependent output lookups. It retains intermediate state across processing passes and conditionally invokes F-d2332752ccd0.

**Established static evidence:** one explicit returning path produces the 32-bit value zero. Other paths prepare further input and repeat either substitution/output processing or the larger word-table transformation.

**Inferred intent:** four-word state, sixteen substitution operations, and 16-byte record spacing suggest block-oriented processing. These features do not establish an algorithm identity, processing mode, public interface, or fixed output count.

The apparent four-input boundary is not sufficient for standalone invocation. Substantial additional incoming execution state is consumed without visible initialization.

## Interface

### Explicit inputs and result

| Input role | Width | Visible use |
|---|---:|---|
| First table address | 32-bit address-valued input | Base for word-table accesses; replaced before subsequent outer iterations. |
| Second table address | 32-bit address-valued input | Another word-table base; also replaced internally. |
| Initial word | 32 bits | Stored before the first working-byte lookup; replaced with a computed word on continuation. |
| Arithmetic parameter | Unsigned 32 bits | Used in initial address formation and word combinations; replaced from shared storage before an outer repetition. |

The sole explicit return value is 32-bit zero. Whether zero denotes success, status, or another result is **documented_only**.

### Additional incoming state

Required state includes:

- Working bytes, temporary words, prepared-input bytes, auxiliary bytes, saved words, substitution destinations, and output storage.
- Four writable word destinations and a separate incoming destination base.
- A round-record base, including a 32-bit metadata access at byte displacement 244.
- Auxiliary word tables, a substitution table, and position-dependent tables.
- Selectors, displacements, an extent, control storage, and incoming scratch values.
- Shared arithmetic quantities sampled at multiple stages.

The incoming destination base is used before any visible assignment to it. Its initialization and the complete entry convention are **documented_only**.

### Widths and layouts

Visible memory operations access individual bytes or 32-bit words. Working bytes are sampled unsigned.

Relevant layout units are:

- Four bytes per word-table entry.
- Sixteen bytes per round record.
- 256 bytes per position-dependent byte-table slice.
- 1,024-byte table slices.
- 2,048-byte subdivisions in the expansion path.

Selectors are not established as consecutive, distinct, or bounded. Byte displacements and word indices are different roles, even where they use the same selector value.

Arithmetic must preserve the visible 32-bit intermediates and stored bit patterns. Reduction to a byte retains the low eight bits. Signed comparisons use the signed interpretation of their operands.

Some right shifts explicitly apply to signed 32-bit operands. Other shifts apply directly to shared symbols whose declarations are absent. Their signedness must not be inferred from a later assignment into a 32-bit destination.

In particular, the right shift by one immediately before the fourth post-substitution temporary-word update has **unresolved signedness**. Its operand has neither an explicit signed cast at that operation nor a supplied declaration establishing its type. This uncertainty affects the specification of the retained arithmetic operands used in that update and the following saved-word stores.

Target byte order, alignment requirements, signed-shift details, and exceptional arithmetic behavior are **documented_only**. A portable implementation must not introduce unrelated host-language overflow or shift assumptions.

### Preconditions and errors

Every reached address must permit the corresponding access width and operation. This includes addresses produced by encoded arithmetic, not merely nominal buffer bases.

No explicit null, capacity, alignment, selector-range, or round-count validation is visible. Zero round metadata participates in arithmetic and address formation; it does not trigger a visible validation response.

No explicit failure result or rollback exists. Fault behavior, dependency failures, and termination guarantees are **documented_only**.

## Behavior

### Selector vocabulary

This contract uses the following role labels, independent of source identifiers:

| Labels | Roles |
|---|---|
| A–D | First four substitution destinations; also four temporary-word indices |
| E–H | Next four substitution destinations |
| I–L | Next four substitution destinations |
| M–P | Last four substitution destinations |

For example, selector C used as a temporary-word index entails four-byte scaling. Selector C used as a byte displacement does not.

### Entry and initial construction

Each outer iteration first stores the initial word through the incoming destination base at word index C. This store precedes the first working-byte lookup.

Temporary word D is then constructed from working bytes at M, B, G, and L. Their respective logical table contributions are:

1. First auxiliary word table.
2. Second auxiliary word table.
3. First explicit table.
4. Second explicit table.

The recurring lookup mechanism increases a sampled working byte by 218 and reduces the result to eight bits. This adjusted byte is not, by itself, an established final table index: address formation also uses shared or retained arithmetic quantities and site-specific adjustments. Word-table indices are scaled by four.

Logical contribution order does not imply immediate dereferencing. In this initial construction, the byte at M is sampled and its first auxiliary address is formed. The byte at B is sampled before that first auxiliary entry is loaded. The first auxiliary load then precedes the second auxiliary load.

The contributions undergo site-specific adjustment and combination before the temporary-word store. Similar-looking expressions do not establish a uniform combination operator or conventional XOR semantics.

### Repeated round processing

An inner loop uses round metadata and shared arithmetic values to decide whether another record is processed. Its starting record, effective increment, and stopping threshold are **documented_only** without the missing values.

Each taken iteration forms a record address using a 16-byte stride. Record words at byte selectors A, E, I, and M are combined with temporary words at word indices A, B, C, and D. The four destination stores occur in that order.

Four replacement temporary words are then constructed:

| Temporary word | Working-byte selectors | Logical table contributions |
|---|---|---|
| A | A, F, K, P | First auxiliary, second auxiliary, first explicit, second explicit |
| B | E, J, O, D | First auxiliary, second auxiliary, first explicit, second explicit |
| C | I, N, C, H | First auxiliary, second auxiliary, first explicit, second explicit |
| D | M, B, G, L | First auxiliary, second auxiliary, first explicit, second explicit |

For A, B, and D, the first auxiliary address is formed before the second source byte is sampled; the first auxiliary entry is loaded after that sampling and before the second auxiliary entry.

For C, the byte at I is sampled and its first auxiliary address is formed. After sampling N, the **second auxiliary entry is loaded before the first auxiliary entry**. Address formation is not a table read.

Replacement stores occur in A, B, C, D order. Neither destination updates nor temporary-word construction use an established atomic snapshot. Earlier writes can affect later reads when storage overlaps.

After loop exit, four further destination updates occur in the same order. Each separately reads the metadata at displacement 244 and addresses the record indexed one less than that read value. There is no single visibly retained metadata sample for all four updates.

### Ordered substitution

Each substitution pass performs these sixteen operations in order:

| Order | Destination | Working-byte source |
|---:|---|---|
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

Each operation samples its source byte, uses encoded arithmetic to address the substitution table, and stores a transformed table byte. The transformation multiplies the reached byte by −127, adds 122, and retains the low eight bits. Interpreting the reached byte as signed rather than unsigned does not change that final byte result.

Each destination store precedes the next operation. Preloading all sixteen source bytes is not equivalent under arbitrary overlap.

#### Shared-value sampling

Substitution-address operands are retained across three groups, rather than sampled independently for every store or frozen once for the entire pass.

- **Stores 1–6:** after sampling the first source byte, a shared quantity is read to establish a retained complement and a derived adjustment. These serve all six stores. Store 1 also directly reads the shared quantity. Later stores use site-specific derivatives of the retained adjustment.
- **Stores 7–12:** after store 6, a direct operand is sampled. The source for store 7 is then sampled, followed by separate shared reads establishing a retained complement and successor. Store 7 additionally contains a direct shared read. Stores 8–12 reuse the retained group operands.
- **Stores 13–16:** the same boundary pattern occurs after store 12: direct-operand sampling, the source sample for store 13, and separate reads establishing the retained complement and successor. Store 13 additionally directly reads the shared quantity. Stores 14–16 reuse the resulting operands.

Separate reads are not guaranteed to agree. A later change to shared storage does not retroactively change an already-retained operand.

### Post-substitution state and saved words

Temporary words A, B, C, and D are next updated using additional round-record reads.

For A, B, and C, record addressing and operand adjustment reuse the complement and successor retained from the last substitution group. Each calculation separately reads round metadata. The retained successor remains available through formation of the third record address; its storage role is then replaced by the third loaded-and-adjusted record value.

Before updating D, a different shared arithmetic quantity is **right-shifted by one**. The supplied representation does not establish whether that shift is signed or unsigned. This differs from other operations that explicitly select a signed operand before shifting.

The shifted result is retained in a 32-bit unsigned intermediate. Another retained operand is formed by XOR with the 32-bit mask whose bits are all one except the least significant bit. These operands replace the earlier substitution-derived operands for:

- Fourth-update record selection.
- Fourth-update operand adjustment.
- Additive adjustment in four subsequent saved-word stores.

The saved words are written at byte selectors A, E, I, and M, in that order, using the corresponding updated temporary words.

**Conditional arithmetic contract:** exact evaluation of this stage requires the missing type information and applicable shift semantics. Assignment of the result to an unsigned intermediate does not establish that the preceding shift was logical. Nor does the presence of explicitly signed shifts elsewhere establish that this shift was arithmetic.

Different possible shifted intermediates do not, by themselves, prove different final addresses or saved words: later arithmetic can cancel differences. No unconditional divergence or equivalence is asserted.

### Optional call and counter initialization

A control word is read after the saved-word stores. The output-loop counter is initialized from a shared counter seed **before** deciding whether to call F-d2332752ccd0.

When the call is taken:

- The first and third arguments are the same incoming buffer address.
- The second argument is opaque.
- The return value is ignored.
- The counter seed is read again after return, replacing the earlier counter sample.

When the call is not taken, there is no corresponding reload. Dependency effects on shared storage are unknown.

### Output and termination

The output loop uses an encoded signed continuation predicate. Its actual trip count is **documented_only**.

Each taken iteration:

- Samples a substituted byte using the current counter and shared position adjustment.
- Samples a shared output-address quantity and retains its complement, an explicitly signed-shift-derived value, and their further adjustment.
- Performs a position-dependent byte-table lookup with a 256-byte position stride.
- Stores the reached byte to the computed output location.
- Updates the counter after the store, using retained iteration-local operands.

The lookup expression also directly reads the underlying output-address quantity. That read is distinct from the earlier sample. Occurrences of the shared position adjustment are likewise not established as one cached value.

The source sample and retained-operand preparation precede the output assignment. The representation does not fully establish the evaluation order between the destination-address expression and the lookup expression within that assignment.

After loop exit, the current displacement is replaced using the saved displacement and later reads of the position-adjustment and counter-seed quantities. These are not reuse of the counter initialization or iteration-local samples.

A signed termination predicate then either returns 32-bit zero or continues. The returning path performs no subsequent input preparation.

### Continuation

Continuation selects between:

- Position-dependent byte-table conversion into prepared-input storage.
- Word-table expansion into a larger temporary area, repeated word combinations, and extraction into prepared-input bytes.

Expansion uses 2,048-byte and 1,024-byte subdivisions. Extraction includes a computed shift count reduced to eight bits. That reduction does not establish a count between zero and 31.

Another predicate selects either saved words from the preceding pass or auxiliary state prepared through byte-table lookups or F-d2332752ccd0.

The selected state is combined into prepared-input words at byte selectors A, E, I, and M. The first three combinations occur before the fourth, whose source area is selected by the branch.

Four prepared-input words are then combined with a selected round record and stored into working state in A, E, I, M order. Destination pointers are rebound to those working-state locations. Saved displacement is assigned current displacement plus 16 between preparation of the first and second working-state stores. The substitution destination is also replaced.

A round-count-dependent predicate chooses direct repetition of substitution/output processing or outer repetition.

Before an outer repetition, four table slices are selected with 1,024-byte strides. Three temporary words and the next initial word are constructed. The next iteration begins with the initial-word store. Access order in this separate preparation stage must not be inferred from the repeated-round table.

## Side effects

Direct writes affect incoming or rebound destination words, temporary words and bytes, substitution destinations, saved words, output bytes, and continuation working state.

No explicit allocation, release, file operation, or synchronization appears in the supplied body. This does not constrain dependency behavior.

No direct ownership transfer is established. The calling environment must provide valid storage for the required access periods. Dependency ownership and lifetime effects remain **documented_only**.

Processing is not transactional. Writes can precede a fault, non-returning dependency, or nonterminating loop. No rollback or partial-progress report is visible.

Aliasing can affect subsequent source, metadata, control, or table reads. Retained operands remain retained despite such changes; explicit later reads remain separate observations.

## Dependencies

### F-d2332752ccd0

Two conditional three-argument call sites are visible:

| Site | Argument relationships |
|---|---|
| After substitution and saved-state preparation | First and third arguments are the same incoming buffer address; second argument is opaque. |
| Auxiliary-state preparation | Incoming source address, opaque second argument, temporary destination area. |

Neither return value is visibly consumed.

Transformation semantics, supported overlap, shared-state mutation, allocation, release, errors, and termination behavior are **documented_only**. Equal argument addresses establish actual aliasing, not a guarantee of safe in-place transformation.

F-fdcd1d8cdc97 continues accessing buffers and shared storage after returning calls. No preservation, ownership, or lifetime guarantee may be attributed to the dependency.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry order.** With valid incoming storage, the initial word is stored at destination word index C before the first working-byte lookup.

2. **Byte adjustment.** Working bytes 37 and 38 produce adjusted byte values 255 and zero. The latter must not remain 256. Neither example establishes the complete table address.

3. **Substitution conversion.** Reached table bytes 0, 1, 2, and 255 produce stored bytes 122, 251, 124, and 249.

4. **Aliased substitution.** If an earlier destination overlaps a later source, the later source is sampled after that earlier store. A sixteen-byte entry snapshot is not equivalent.

5. **Temporary C ordering.** The first auxiliary address associated with I is formed before sampling N, but the second auxiliary entry is loaded before the first.

6. **Group retention.** A shared-storage change between substitution stores 2 and 3 does not replace their retained common operands. A change before the next group boundary can affect newly acquired operands.

7. **Unresolved fourth-update shift.** If the missing declaration establishes an unsigned 32-bit operand with bit pattern 0x80000000, shifting right by one yields 0x40000000. If it establishes signed 32-bit arithmetic-shift behavior for that pattern, the result is 0xC0000000. Neither interpretation is selected by the supplied declaration evidence. These intermediate examples do not establish different final saved words.

8. **Conditional counter reload.** If F-d2332752ccd0 changes the counter seed, the taken-call branch uses the post-call reload. The no-call branch retains its earlier sample.

9. **Iteration-local retention.** A shared output-address change after the retained sample does not replace cached derivatives used for counter advancement. The separate direct lookup read can observe a newer value.

10. **Metadata and return.** Stable positive metadata \(n\) selects record \(n-1\) for the four post-round-loop destination updates, subject to valid arithmetic and addresses. Changing metadata can select different records. Selecting the returning branch produces exactly 32-bit zero; continuation’s displacement increment does not prove sixteen output bytes were written.

## Uncertainties

The following remain **documented_only**:

- Complete entry convention and standalone callability.
- Concrete shared values, selectors, buffer capacities, alignment, and permitted overlap.
- Shared-symbol declarations, particularly the operand type of the right shift before temporary-word D’s post-substitution update.
- Exact fourth-update and saved-word arithmetic pending that type information and applicable shift semantics.
- Loop bounds, output counts, predicate meanings, and termination guarantees.
- Algorithm identity and conventional simplifications of encoded arithmetic.
- Byte order, exceptional arithmetic, and out-of-range shift behavior.
- Shared-storage concurrency and memory model.
- Dependency preservation, ownership, lifetime, errors, and transformation semantics.
- Reentrancy and the meaning of the zero result.

Missing type information does not erase established sampling or store order. Conversely, established ordering does not resolve the missing shift type.

No runtime tests have been performed.

## Evidence

Established claims derive from static inspection of the supplied representation: explicit access widths and strides; ordered stores; separation of address formation from dereferencing; reversed auxiliary-load order for temporary C; substitution sampling groups; reuse of retained operands after substitution; pre-call counter initialization and conditional reload; iteration-local output operands; continuation updates; two conditional dependency calls; and the sole explicit return of zero.

The fourth post-substitution update is preceded by a right shift without an explicit signed cast on its shared operand. No declaration for that operand is supplied. The following unsigned assignment establishes the retained destination width, not the shift’s signedness. Explicit signed casts at other shift sites provide evidence for those sites only.

Prior documents and reviewer feedback are not independent evidence. Algorithmic purpose remains inference; missing environmental, type, and dependency contracts remain explicit uncertainties.
