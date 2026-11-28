<!-- Trusted provenance: F-0ea7c3c52aa8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0ea7c3c52aa8

## Purpose

F-0ea7c3c52aa8 performs a stateful, table-driven transformation involving byte state, 32-bit accumulators, context records, staging storage, temporary storage, and output storage. Observable behavior includes ordered word publications, sixteen ordered substitution/permutation stores per inner iteration, conditional calls to F-d2332752ccd0, and table-mediated output publication.

**Established static evidence:** the only visible normal return supplies the 32-bit value zero. It follows output publication and a continuation decision. Execution can instead repeat the inner phase or prepare another outer pass.

**Inferred intent:** the sixteen-position state and four-word organization suggest block-oriented processing. They do not establish a named algorithm, encryption direction, or compatibility with a standard cipher.

**Contract boundary:** the four explicit arguments do not supply all execution prerequisites. Inherited state supplies pointers, selectors, arithmetic operands, and control material. Missing initialization and memory contents prevent a complete numerical input/output oracle.

This contract distinguishes cached arithmetic operands from subsequent memory reads. Permitted overlap can change a later read without changing an operand already captured.

## Interface

### Explicit arguments and result

| Argument | Width and use |
|---|---|
| First table input | 32-bit address-like value used as a word-table base; replaced during outer-pass preparation |
| Second table input | 32-bit address-like value used as another word-table base; likewise replaced internally |
| Seed | Unsigned 32-bit value masked to eight bits at each outer-pass entry |
| Adjustment | Unsigned 32-bit operand used in encoded addresses and word adjustments; replaced before outer repetition |
| Result | 32-bit zero on the sole visible normal-return path |

Zero is not established as validation, authentication, or transactional success.

### Inherited execution requirements

Required state includes:

- Working-state bytes and accumulator words.
- Temporary-input, secondary-input, saved-state, and word-expansion storage.
- An initial staging base and a separate auxiliary-buffer address.
- Four current word-destination pointers.
- A context object containing a 32-bit field at byte offset `0xF4`.
- Word-table banks, a substitution-byte table, position-dependent byte tables, and an expanded-word table source.
- Source/output addresses, selectors, cursors, branch-control material, and memory-resident arithmetic words.
- An initial seed-address multiplier.
- Additional argument values for F-d2332752ccd0.

These are effective dependencies, not established additional public parameters.

### Positions and layouts

P0 through P15 name inherited selectors, not literal integers zero through fifteen.

| Storage category | Selector use |
|---|---|
| Working-state byte | Byte displacement |
| Accumulator word | Index scaled by four bytes |
| Context, temporary, saved-state, or working-state word | Byte displacement |
| Word-table bank | Bank selector scaled by `0x400` bytes |

The four principal word lanes use context displacements P0, P4, P8, P12 and accumulator indices P0, P13, P10, P7, respectively.

Selector distinctness, range, and alignment are unknown. Sixteen byte stores need not reach sixteen distinct addresses.

### Preconditions and ownership

Fault-free execution requires initialized, accessible memory for every reached read and writable memory for every reached store. Word accesses require target-supported alignment.

The initial staging base need not equal the auxiliary-buffer address. Once staging is rebound, the auxiliary region must support subsequent staging stores and publication reads even if the auxiliary dependency call was skipped.

No allocation, release, ownership transfer, or general non-aliasing guarantee is established. Overlap among state, tables, context, arithmetic words, temporaries, and destinations can affect later observations. Dependency memory effects are unknown.

## Behavior

### Widths and arithmetic

Bytes are eight bits; words and represented address-like values are 32 bits. Byte normalization is:

\[
N(x)=(x+218)\bmod256.
\]

The outer-entry seed is masked directly to eight bits. A seed prepared for a later pass already includes addition of `0xDA`.

Arithmetic uses fixed-width addition, subtraction, multiplication, complement, bitwise operations, and shifts. Signed predicates and signed right shifts must retain their site-specific interpretation. Unbounded arithmetic is not an adequate substitute.

Repeated word combinations use adjusted operands and an OR of separately scaled and negated forms. Ordinary XOR equivalence is not established. Likewise, an eight-bit normalized byte does not establish that an encoded table index falls within 256 entries.

For discussion of reload lifetimes, **substitution control** denotes the memory-resident word repeatedly consulted during substitution. **Mixing control** denotes a different memory-resident word used in word combinations and in deriving the fourth post-substitution context selection. These labels identify roles, not numerical constants or immutable values.

### Outer entry and round processing

Each outer pass masks the seed and constructs an encoded word-table address using that seed, the adjustment argument, inherited arithmetic material, and the current seed-address multiplier.

The multiplier is inherited on initial entry. Every outer backedge explicitly replaces it with `0xDA`.

The entry transformation normalizes the working-state byte at P13, reads and adjusts the seed-selected table word, then reads and adjusts the P13-selected table word. Further contributions use normalized P14 and P15 bytes with the explicit table inputs. The completed result replaces accumulator P7 before the first round predicate.

The context field at `0xF4` participates in an encoded signed round predicate. A conventional round-count comparison is not established.

Each entered round first publishes four context/accumulator combinations:

| Publication order | Context displacement | Accumulator index |
|---:|---|---|
| 1 | P0 | P0 |
| 2 | P4 | P13 |
| 3 | P8 | P10 |
| 4 | P12 | P7 |

Context-record selection includes a `0x10`-byte stride. A packed four-word record remains inferred because selector values are unavailable.

Four lookup groups then replace accumulators in this order:

| Replacement | Working-state inputs |
|---|---|
| P0 | P0–P3 |
| P13 | P4–P7 |
| P10 | P8–P11 |
| P7 | P12–P15 |

Each group uses four word-table sources with site-dependent adjustments. In the third group, the second table contribution is read before the first; prior address construction is not a table-word read.

The round-control value is advanced using memory-resident arithmetic values, then the predicate is reevaluated.

### Terminal publication

After round exit, four more context/accumulator combinations are stored in the same lane order.

Each lane independently rereads the context field at `0xF4`, subtracts one, and applies the `0x10`-byte record stride. An earlier destination store can therefore affect a later lane’s selection if it aliases that field.

No visible positivity check protects this selection. A zero field does not request a safe empty operation.

### Substitution and permutation

Each inner iteration performs sixteen ordered byte stores through the current staging base. Each step reads a selected working-state byte, normalizes it, calculates an encoded substitution address, reads one table byte, and stores a transformed byte.

| Store | Source | Staging displacement |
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

For substitution byte \(b\), the stored bit pattern is:

\[
(122-127b)\bmod256.
\]

Signed and unsigned interpretations of the same table-byte pattern yield the same stored low byte.

Working-state bytes are not snapshotted collectively. Earlier stores can change later source or table reads through overlap.

### Substitution-control snapshots and reloads

The control operands have three distinct lifetimes.

**Stores 1–6:** after reading and normalizing source P0, the routine captures the complement of substitution control and derives a second cached operand by XOR with `0xFFFFFFFE`. Both remain cached across these six stores. Store 1 also reads substitution control directly within its address expression. Store 2 uses a subtraction from the cached derived operand; stores 3–6 use its mask with `0xFFFFFFE4`.

Consequently, a staging store that modifies substitution control does not retroactively change these cached operands. Stores 2–6 do not refresh them merely because the underlying word changed.

**Around store 7:** after store 6, the routine captures a fresh raw substitution-control value, then reads and normalizes source P6. It separately refreshes the complemented operand and captures a control-plus-one operand. Store 7 additionally reads substitution control directly in its address expression. Stores 8–12 reuse the captured raw, complemented, and incremented operands without refreshing that control word.

**Around store 13:** after store 12, the routine repeats this reload pattern: raw control capture, source P12 read and normalization, complemented-control capture, and control-plus-one capture. Store 13 also contains a separate direct control read. Stores 14–16 reuse this final group’s cached operands.

These separately expressed control reads must not be collapsed into a promised single snapshot. Their numerical equality is conditional on the word remaining unchanged between reads. Nor may the final group’s cached operands be replaced with reads performed after stores 13–16.

### Post-substitution accumulator updates and saving

Four context/accumulator updates follow store 16, in principal lane order.

The first three reuse the complemented and control-plus-one operands captured around store 13. Their context-record selections combine a fresh read of the field at `0xF4` with those cached operands. They also use the cached complement as a word adjustment.

Thus, even if stores 13–16 modify substitution control, these three updates retain their earlier operands. They do not freeze the context field or other directly referenced arithmetic words. The third update consumes the cached incremented operand in its selection before replacing that temporary value with its context contribution.

The fourth update derives new operands from **mixing control**, not substitution control. It takes a right-shifted value and XORs that result with `0xFFFFFFFE`; these newly derived operands govern its record selection and adjustment. The shift’s target interpretation remains relevant.

Four adjusted accumulator words are then stored to saved-state storage at P0, P4, P8, P12. Their added adjustment reuses the pair derived for the fourth update, rather than refreshing substitution control.

Freshly referenced arithmetic words elsewhere in these expressions are not covered by the substitution snapshots.

### Auxiliary processing and output publication

An encoded condition involving an inherited word-vector element may call F-d2332752ccd0. Its first and third arguments both identify the auxiliary buffer; its second argument is an inherited 32-bit value.

The return value is not visibly consumed. The output-loop initialization word is read before this condition and reloaded after the call when the call occurs. Other subsequent memory reads cannot assume dependency preservation.

A loop reads current staging bytes, normalizes them, and publishes bytes selected from position-dependent tables. Table-position addressing includes `0x100`-byte strides.

The publication count is not established as sixteen: initialization, increments, bounds, and address corrections depend on unavailable arithmetic values.

After publication, the processing cursor is derived from the saved cursor and memory-resident adjustments. A signed encoded predicate either returns zero or enters next-state preparation. Return occurs before the bottom staging-base assignment. Prior effects are not rolled back.

### Next-state preparation

The nonreturning path prepares temporary input through one of two routes:

- **Byte-table route:** source bytes select position-dependent table bytes.
- **Expanded-word route:** source bytes select word-table entries using visible `0x800`- and `0x400`-byte strides; intermediate words are combined and reduced to temporary-input bytes.

Expanded-word extraction includes shift counts masked to eight bits. Counts beyond the ordinary 32-bit shift range remain target-dependent.

Another predicate selects secondary material: saved-state storage, or secondary temporary storage populated through byte tables or F-d2332752ccd0. The secondary call receives a secondary source, an inherited 32-bit value, and secondary temporary storage. Its processed extent and copy semantics are unknown.

Temporary combinations, destination-pointer updates, working-state stores, and cursor progression are interleaved:

1. The first three temporary-input words are combined with selected secondary words, in lane order.
2. The fourth temporary-input word is read and adjusted.
3. The first current destination pointer is rebound to working-state P0, **before** the fourth temporary-input combination is stored.
4. The fourth temporary-input combination is completed and stored. The first context contribution is then read, and the first working-state word is published through the rebound pointer.
5. The second destination pointer is rebound to working-state P4. Its context contribution is read and adjusted. The saved cursor is then assigned the processing cursor plus `0x10`, **before** the second working-state publication.
6. The third destination pointer is rebound to working-state P8 before its context contribution and publication.
7. The fourth destination pointer is rebound to working-state P12 before its context contribution and publication.

The context contributions use a record base selected with P0 and a `0x10`-byte stride, then lane-specific displacements.

This is not an atomic four-word replacement. Earlier temporary or working-state stores may affect later reads through overlap. The cursor update is neither before all context reads nor after all publications. Its `0x10` increment does not establish the output-loop length.

### Inner continuation and outer preparation

After next-state publication and preparation of the bottom control calculation, the staging base is assigned the auxiliary-buffer address **before** evaluation of the inner continuation predicate.

This assignment:

- Occurs whenever execution reaches that predicate.
- Does not depend on the auxiliary call.
- Copies no staging contents.
- Is distinct from working-state destination-pointer rebinding.

An inner repeat therefore substitutes into and publishes from the auxiliary buffer. An inner exit retains that staging base through outer preparation and the following outer pass. No visible assignment restores the initial base.

Outer preparation reconstructs four word-table bank bases with selector-scaled `0x400` displacements and recomputes accumulators P0, P13, P10 in that order.

Before the unconditional outer backedge, it sets the seed-address multiplier to `0xDA`, derives the next seed from working-state P12 plus `0xDA`, and replaces the adjustment argument with a memory-resident value. The next entry masks the seed and computes accumulator P7.

## Side effects

Established direct effects include:

- Ordered destination-word, accumulator, temporary, expansion, saved-state, and working-state stores.
- Sixteen ordered staging-byte stores per substitution phase.
- Table-mediated output-byte stores.
- Interleaved updates to destination pointers and the saved cursor.
- Persistent staging-base rebinding.
- Table-base, seed, multiplier, adjustment, and control-state changes.
- Conditional dependency calls.

No direct allocation, release, logging, file access, or network operation is visible. This does not constrain dependency effects.

No explicit null check, bounds check, error result, rollback, or cleanup path is established. Invalid accesses and nonterminating control arithmetic have no specified recovery behavior. Partial effects may precede failure.

## Dependencies

### F-d2332752ccd0

| Conditional site | Established argument relationship |
|---|---|
| Auxiliary processing | First and third arguments are the same auxiliary-buffer address |
| Secondary preparation | Third argument identifies secondary temporary storage |

Neither call’s return value is visibly used.

Argument meanings, processed extent, overlap support, ownership, failure signaling, global effects, and normal return are unknown. Identical arguments do not establish familiar in-place copy behavior.

### Memory and target

Results depend on table contents, context records, inherited selectors and addresses, arithmetic-word values, and their ordered observations.

Endianness, alignment rules, signed-overflow interpretation, address wraparound, and oversized-shift behavior are not fully established. No additional callable dependency is established by the supplied mapping.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Seed reduction:** otherwise identical seeds `0x0000007A` and `0x1234567A` contribute the same masked seed at outer entry.

2. **Byte boundaries:** working-state bytes `0x25` and `0x26` normalize to `0xFF` and `0x00`. Substitution bytes `0x00`, `0x01`, and `0xFF` produce staging bytes `0x7A`, `0xFB`, and `0xF9`.

3. **Ordered permutation:** with distinct valid selectors, the first four stores target P0, P13, P10, P7 from sources P0–P3.

4. **First cache lifetime:** if store 1 changes substitution control, stores 2–6 retain the operands captured before store 1. Changed source or table memory can still affect them independently.

5. **Seventh-store refresh:** if store 6 changes substitution control, the reloads around store 7 observe the changed memory. A later change by store 7 does not refresh the cached operands used by stores 8–12.

6. **Final cache lifetime:** a change by store 12 can affect the reloads around store 13. A change by store 16 does not replace those cached operands in the first three post-substitution context updates.

7. **Independent fourth update:** the fourth post-substitution update derives operands from mixing control. It is not required to share the first three lanes’ substitution-derived selection.

8. **Immediate round exit:** if the first round predicate exits, entry accumulator computation and terminal publication still occur.

9. **Context aliasing:** if a terminal destination store changes the context field, later terminal lanes use their subsequent field reads.

10. **Preparation interleaving:** when next-state preparation is reached, the first destination pointer is already rebound when the fourth temporary combination is stored. The saved cursor changes after the second context contribution is read but before the second working-state store.

11. **Return boundary:** a post-publication return supplies zero after prior effects, without reaching that iteration’s bottom staging-base assignment.

12. **Rebinding without a call:** if the auxiliary call is skipped but execution reaches the inner continuation predicate, staging nevertheless becomes the auxiliary buffer. Either continuation route retains that base without an implied copy.

13. **Multiplier lifecycle:** initial entry uses the inherited multiplier; every outer-backedge entry uses `0xDA`. A changed numerical lookup address is not guaranteed without the remaining operands.

14. **Zero context field:** zero does not imply empty processing; terminal record selection still subtracts one.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and intended public entry boundary.
- Initial inherited addresses, selectors, multiplier, cursors, and control values.
- Storage capacities, selector validity, and intended overlap restrictions.
- Numerical arithmetic-word values and relationships.
- Fully reduced encoded addresses, predicates, iteration counts, and termination guarantees.
- Table contents and algorithm identity.
- Target arithmetic, endianness, and alignment details.
- Dependency ownership, failure behavior, memory effects, and preservation guarantees.
- Initialization of inherited intermediate values.

These unknowns do not erase established lifetimes or ordering: substitution operands have three capture groups; the first three subsequent updates reuse the final group’s cached operands; the fourth derives different operands; next-state pointer and cursor updates are interleaved with reads and stores.

## Evidence

The supplied static representation and opaque dependency mapping support the widths, selector relationships, offsets, strides, publication order, substitution permutation, conditional calls, continuation structure, and sole visible normal-return value.

The representation also supports the separate substitution-control reads and cached lifetimes, the distinct fourth post-substitution derivation, the next-state interleaving, staging rebinding before the inner predicate, and multiplier replacement before outer repetition.

The prior draft and reviewer feedback are not independent authority. Missing initialization, memory contents, dependency implementation, and target confirmation prevent a complete numerical oracle.

No runtime tests, execution traces, or independent implementation validation have been performed.
