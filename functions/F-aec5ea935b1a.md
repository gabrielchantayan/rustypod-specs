<!-- Trusted provenance: F-aec5ea935b1a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-aec5ea935b1a

## Purpose

F-aec5ea935b1a performs a stateful, table-driven transformation using byte substitution, four-word arithmetic mixing, schedule-like records, and position-dependent output encoding.

The supplied static representation establishes access widths, several layout strides, ordered stores, conditional dependency calls, and control-flow relationships. It does not establish a standalone public calling convention: execution consumes substantial pre-existing state beyond four explicit arguments.

**Inferred intent:** the four-word operations, sixteen substitution stores, and 16-byte schedule stride suggest block-oriented processing. They do not identify a particular cipher, mode, standard, or security property.

This contract separates established static behavior from inferred intent and unresolved behavior. Unresolved matters are **documented_only**; unavailable values are not replaced with conventional cryptographic constants.

## Interface

### Explicit arguments and result

Four explicit arguments carry 32-bit quantities:

| Argument | Established use |
|---|---|
| First | Initially a base for indexed 32-bit table reads; later replaced internally by a selected word-table bank base. |
| Second | Initially another base for indexed 32-bit table reads; later replaced internally by another selected bank base. |
| Third | Initially contributes to completing a pending working-word calculation; later receives an adjusted table-derived word. |
| Fourth | An unsigned arithmetic adjustment used in addressing and mixing; later replaced internally by a referenced global value. |

These uses do not establish that four ordinary arguments are sufficient for invocation.

The sole visible normal return is the 32-bit value **zero**. No alternate status result or validation-error return is shown. Zero does not certify valid input, successful validation, or absence of side effects.

### Required ambient state

Execution additionally requires initialized state providing:

- A context or schedule base with a readable 32-bit field at byte offset **244**.
- Four lane offsets and sixteen byte-selector roles.
- Working-word, byte-state, prepared-input, auxiliary, and temporary-word storage.
- Four intermediate-result destination pointers.
- A substitution destination base and a substitution lookup base.
- Additional byte-table and word-table bases.
- Input and output buffer bases.
- Current and saved positions, termination controls, and mode-selection data.
- Two argument groups for F-d2332752ccd0.
- Referenced global quantities used in arithmetic, addressing, and branching.

Their complete ABI placement, initialization procedure, object extents, and lifetimes are **documented_only**.

### Widths and layouts

Established accesses and address scales include:

| Object or operation | Established width or spacing |
|---|---|
| Selected state and input values | Unsigned 8-bit reads |
| Substitution and encoded-output destinations | 8-bit stores |
| Working values, schedule entries, packed combinations | 32-bit accesses |
| Schedule records | 16-byte stride |
| Position-banked byte tables | 256-byte stride |
| Selected word-table banks | 1,024-byte stride |
| Individual word-table entries | Four-byte spacing |
| Additional word-table dimension | 2,048-byte spacing |

A bank stride does not establish a complete table extent or prove that every computed index lies within one bank.

The context field at offset 244 affects schedule addressing and control predicates. Its semantic meaning and valid range are unknown. It is not established as a validated round count.

Target byte order and alignment requirements are unresolved. A 32-bit read from byte-addressed storage must preserve the target’s actual packed-word interpretation; no portable byte order is implied.

### Preconditions and errors

Defined completion requires initialized live-in state and accessible storage for every reached read and write. No visible checks establish null-pointer rejection, bounds validation, alignment validation, non-overlap, or valid selector ranges.

An invalid address is not specified to produce a clean error result. There is no visible recovery or rollback path. Termination is also not guaranteed without the unavailable control values and dependency behavior.

## Behavior

### Arithmetic and addressing

The representation uses 32-bit quantities for word mixing and address-producing arithmetic. A behavioral reconstruction must preserve the width of additions, negations, products, complements, and bitwise operations rather than substitute unbounded arithmetic or saturation.

The apparent machine-width interpretation is modulo \(2^{32}\) for wrapping bit-pattern arithmetic. This is not a claim about portable language-level signed-overflow rules. Signed interpretations remain significant at sign predicates and explicitly signed right shifts.

A recurring mixing family has the form

\[
M_c(x,y)=x+y+c+
\bigl((-2x-c)\mathbin{\lor}(-2y-c)\bigr)
\pmod {2^{32}}.
\]

This is descriptive notation, not a dependency. Actual operands include adjustments, and some combinations include additional correction terms. The family must not be universally replaced by XOR.

Many table-address calculations begin by converting a selected byte \(b\) to

\[
t=(b+218)\bmod 256.
\]

The mask establishes only the width of \(t\). Further arithmetic includes referenced quantities, so the final table index is not proven to be in the range 0–255.

Logical and arithmetic right shifts must remain distinct. In the word-table input path, one extraction shift count is reduced to eight bits. That does not prove a valid 0–31 shift count for a 32-bit operand. Behavior outside that range remains **documented_only**.

### Position vocabulary

Label the sixteen source-selector roles **A through P**, in their order of use during substitution.

These labels denote runtime selector values, not fixed offsets. They need not be distinct, consecutive, or within 0–15.

The principal schedule lanes use offsets **A, E, I, M**. The corresponding working-word slots use indices **A, N, K, H**.

Units differ by access: a selector can be a byte offset in one region and a word index multiplied by four in another. Those address calculations are not interchangeable.

### Control-flow relationships

An outer repetition contains, in sequence:

- Completion of pending working state.
- A pre-tested schedule-mixing repetition.
- Four post-loop schedule combinations.
- A post-tested substitution/output-processing repetition.
- If that processing repetition exits without returning, table preparation for the next outer pass.

The schedule-mixing repetition and the substitution/output-processing repetition are **siblings within the outer repetition**. The schedule loop does not contain the substitution/output loop.

Within the substitution/output-processing repetition are a pre-tested output-encoding repetition and conditional input-preparation repetitions. The word-table input path contains further nested loops for expansion, combination, and extraction. These relationships do not support a fixed total of three nesting levels.

### Completing pending working state

The first visible operations complete calculations already in progress. They update working-word slot **K**, then slot **H**, using live-in arithmetic state, the explicit arguments, selected state bytes, and word-table reads.

A selected table address can be computed before its eventual dereference. Address formation must not be conflated with the later memory read when intervening operations can affect relevant storage.

There is no visible entry-time initialization of all working words or state bytes. Supplying only the four explicit arguments is therefore not established as a valid standalone invocation.

### Schedule mixing

The schedule repetition starts from a referenced control value. Its predicate is evaluated before each body and uses the current control, the context field at offset 244, and referenced quantities.

Each permitted body:

- Forms a schedule-record address with 16-byte spacing.
- Combines four schedule-derived words with working-word slots A, N, K, H.
- Stores four 32-bit results through the destination pointers in lane order A, E, I, M.
- Performs state-byte-selected table reads and mixing.
- Replaces working-word slots in order A, N, K, H.
- Advances the loop control using referenced adjustments.

The four destination stores precede the subsequent state-byte table transformations. If those destinations overlap later-read state, that ordering affects results.

The first predicate may reject the body. The exact iteration count and progression are **documented_only**; a unit increment and conventional round count cannot be assumed.

After the schedule repetition, four additional combinations are stored through the same destinations in lane order A, E, I, M. Their record addressing uses the context field minus one and a 16-byte stride.

The context field is read separately for successive lane calculations. Replacing those reads with one snapshot would add an unsupported stability assumption.

### Sixteen substitution stores

Each entered substitution/output-processing pass begins with sixteen ordered byte stores:

| Order | Source selector | Destination selector |
|---:|:---:|:---:|
| 1 | A | A |
| 2 | B | N |
| 3 | C | K |
| 4 | D | H |
| 5 | E | E |
| 6 | F | B |
| 7 | G | O |
| 8 | H | L |
| 9 | I | I |
| 10 | J | F |
| 11 | K | C |
| 12 | L | P |
| 13 | M | M |
| 14 | N | J |
| 15 | O | G |
| 16 | P | D |

Each store depends on a selected state-byte read, a derived substitution-table address, and a byte read at that address.

For a reached table-byte bit pattern \(v\), the stored bit pattern is

\[
(122-127v)\bmod 256.
\]

Whether that table byte is treated as signed or unsigned does not change the final low eight bits of this conversion.

Address correction terms differ among positions. The movement table does not establish one common ordinary substitution index for all sixteen stores.

No complete source snapshot precedes the stores. Earlier writes can affect later reads if substitution destinations overlap state, lookup storage, or other subsequently accessed objects.

### Post-substitution state and conditional call

After substitution, four working-word updates use additional schedule-derived words. The working slots are updated in order A, N, K, H.

Four adjusted 32-bit values are then stored in another temporary region at byte offsets A, E, I, M. A control word from another region is read and tested using a signed predicate.

If that predicate succeeds, F-d2332752ccd0 is called with three arguments whose first and third values are equal. The referenced adjustment used to initialize output encoding is read again after the call returns. If the predicate fails, this call site is skipped.

The call follows the substitution and temporary-word stores and precedes output encoding. Its return value is not visibly consumed.

### Output encoding and termination

The output-encoding repetition tests its predicate **before** executing each body. It may therefore execute zero times.

Each permitted body reads a staging byte, derives a position-dependent lookup address with 256-byte bank spacing, reads an encoded byte, and writes that byte to an address derived from the output base, active position, loop control, and referenced adjustments. The encoded byte is a direct table result; the substitution conversion above must not be imposed on this phase.

Unavailable controls prevent establishing the number of writes, exact position sequence, or complete output span.

After the encoding repetition finishes, the active position is recomputed from a saved position and referenced adjustments. A termination predicate is then evaluated.

If termination is selected, zero is returned without subsequent input preparation. This return occurs **after the encoding repetition**, preserving any output writes actually performed. It does not guarantee that the repetition performed an output write. Earlier substitution and temporary-state effects have nevertheless already occurred on a normally progressing path to this check.

### Preparing subsequent input

If termination is not selected, a mode predicate chooses one of two input-preparation paths.

**Byte-table path:** reached input bytes are read at addresses derived from the updated position and transformed through position-banked byte tables into prepared-input storage.

**Word-table path:** nested loops read input bytes, select banked 32-bit table entries, and store intermediate words. Later nested passes combine those words in place. Extraction loops then derive bytes for prepared-input storage using shifts and byte-width arithmetic.

The word-table path includes 2,048-byte and 1,024-byte table dimensions. Exact loop bounds, intermediate extents, extraction shifts, and resulting bytes remain conditional on unavailable referenced values.

A further predicate selects the companion material mixed with prepared input:

- One branch prepares auxiliary storage, either through banked byte lookups or through F-d2332752ccd0.
- The other branch uses the earlier four-word temporary region directly.

The auxiliary call uses an external first argument, an opaque second argument, and auxiliary temporary storage as the third argument.

Four packed 32-bit combinations update prepared-input storage in lane order A, E, I, M. The first three stores occur within the selected branch. The fourth occurs after branch convergence and uses the companion region selected by that branch.

### Re-entering processing or the outer repetition

The intermediate-result destinations are redirected to byte-state addresses at offsets A, E, I, M. Prepared-input words are combined with schedule-derived words and stored through these destinations in that lane order.

During this preparation, the saved next position is assigned the current position plus **16**, at the active 32-bit arithmetic width.

A context-dependent predicate then controls the post-tested substitution/output-processing repetition:

- A nonnegative predicate result repeats substitution/output processing directly.
- A negative result exits that repetition into word-table preparation.

On the latter path, table banks are selected using 1,024-byte spacing. Working-word slots A and N are replaced, and pending arithmetic values are established for completing slots K and H at the next outer pass. The first two explicit argument roles become selected table bases, the third receives a table-derived word, and the fourth receives a referenced adjustment.

## Side effects

Established direct effects include:

- Ordered 32-bit writes through initial or reconstructed result destinations.
- Sixteen ordered substitution byte writes per entered processing pass.
- Zero or more output-encoding byte writes per encoding repetition.
- Mutation of working words, prepared input, auxiliary storage, state, and intermediate words.
- Changes to internal pointers, table bases, positions, and controls.
- Conditional calls to F-d2332752ccd0.

No direct allocation, deallocation, ownership transfer, or handle operation is visible. This absence does not constrain dependency effects or establish ownership of any supplied object.

Writes are incremental. No rollback, transaction boundary, or output-preservation-on-error guarantee is established.

Aliasing remains significant. Ordered accesses, repeated reads, and post-call reads must not be replaced by bulk snapshots under an assumed non-overlap or stability guarantee.

## Dependencies

### F-d2332752ccd0

Two call forms are established:

1. A conditional pre-encoding call whose first and third arguments are equal.
2. An auxiliary-preparation call whose third argument addresses temporary auxiliary storage.

The call sites supply three 32-bit argument quantities. Their semantic types, length interpretation, transfer direction, overlap behavior, error reporting, ownership effects, and return behavior are **documented_only**.

Neither call may be classified as a memory copy solely from its argument arrangement. The caller does not visibly inspect a returned result.

Continuation assumes normal return. No guarantee establishes preservation of globals, input objects, tables, temporary storage, or ownership. In particular, the explicit post-call reload at the pre-encoding call site must be retained.

### Referenced data

Referenced quantities influence addresses, adjustments, signed predicates, mode selection, and loop progression. Their numerical contents are unavailable.

They must not be assumed to be immutable constants, mutually equal encodings, safe table indices, or conventional algorithm parameters.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Substitution conversion:** A reached lookup byte of 0 produces destination byte 122. Lookup byte 1 produces 251; lookup byte 255 produces 249.

2. **Movement:** With distinct selectors and non-overlapping relevant regions, B supplies the second substitution store to N; N supplies the fourteenth store to J.

3. **Aliased substitution destinations:** If destination selectors A and N resolve to the same address and both stores complete, the second store overwrites the first. Its value still depends on the reads reached after the first store.

4. **Zero-iteration encoding followed by termination:** If the initial encoding predicate rejects the body and the subsequent termination predicate selects return, the function returns zero without an encoding-body output write or subsequent input preparation. Earlier substitution and temporary-state writes remain.

5. **Nonempty encoding followed by termination:** If encoding performs several bodies before termination is selected, those writes remain; return does not roll them back.

6. **Skipped schedule body:** If the first schedule predicate exits, no schedule-loop body executes. The four post-loop schedule combinations still occur before substitution processing.

7. **Conditional dependency:** A failed pre-encoding control predicate skips that call site. A successful predicate calls F-d2332752ccd0 before encoding with equal first and third arguments.

8. **Sibling-loop re-entry:** If input preparation reaches the processing-loop predicate and it selects repetition, substitution processing begins again without first executing the sibling schedule loop.

9. **Byte reduction:** A selected state byte of 38 yields zero after adding 218 and reducing modulo 256. This does not establish final table index zero.

10. **Invalid destination:** An unwritable reached 32-bit destination has no established clean error result. A validation return before the established access would introduce behavior not shown.

## Uncertainties

The following remain **documented_only**:

- Complete callable ABI and origin of live-in state.
- Values and stability of referenced quantities.
- Exact predicates, iteration counts, progression, and termination guarantees.
- Selector values, uniqueness, bounds, and intended coordinates.
- Buffer extents, permitted aliasing, alignment, and target byte order.
- Out-of-range shift behavior.
- Table contents and complete lookup-address mappings.
- Meaning and valid range of the context field at offset 244.
- Dependency semantics, errors, ownership effects, and global effects.
- Algorithm identity and intended security properties.

These unknowns prevent promising exact outputs for arbitrary standalone inputs. They do not erase established store order, widths, strides, call placement, or loop relationships.

## Evidence

**Established static evidence:** the supplied representation shows four explicit 32-bit arguments, ambient-state reads, byte and word accesses, schedule and table strides, sixteen ordered substitution stores, two dependency call sites, sibling schedule and processing loops inside an outer repetition, deeper conditional input-preparation loops, and a sole visible normal return of zero.

The output-encoding predicate precedes its body. The termination check follows that repetition, so reaching return does not establish that encoding wrote any output byte.

**Inferred intent:** block-oriented transformation using schedule-like word mixing, substitution, and position-dependent encoding.

**Not established:** a complete public API, standard algorithm identity, validated input domain, exact output span, fixed nesting-depth total, or dependency guarantees.

No runtime tests have been performed. Acceptance examples describe static consequences under their stated conditions, not observed execution results.
