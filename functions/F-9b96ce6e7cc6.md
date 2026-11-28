<!-- Trusted provenance: F-9b96ce6e7cc6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9b96ce6e7cc6

## Purpose

F-9b96ce6e7cc6 performs a stateful, table-driven transformation with byte substitution, four-word combinations, context-record accesses, conditional dependency calls, and position-dependent output generation.

The supplied static representation consumes execution state that it does not initialize before use. The behavior therefore cannot be specified as a transformation of four ordinary arguments alone. Its contract includes hidden entry state and the contents of every storage region accessed on the selected path.

A block-oriented interpretation is **inferred intent**: several regions have sixteen-byte organization, and processing-position state advances by sixteen on a continuation path. No particular algorithm, cipher, mode, padding scheme, or security property is established.

The only explicit normal return is the 32-bit value zero. This identifies the visible termination branch, not successful validation of an external protocol.

## Interface

### Explicit arguments and result

| Argument | Established role |
|---|---|
| First table address | Base for indexed 32-bit table reads; replaced by a bank-derived address on a later continuation path. |
| Second table address | Base supplying the first visible **table** read; likewise replaced on a later continuation path. |
| Initial word index | Index for that first table read, scaled by four bytes; later replaced by a computed index. |
| Initial arithmetic adjustment | Unsigned 32-bit value used in arithmetic and lookup-address construction; replaced by an external-word observation before another outer iteration. |

The result is four bytes wide. Every explicit return yields zero. No distinct error result is shown.

The second table does **not** supply the first visible read overall: an external arithmetic word is accessed in the preceding assignment.

### Hidden entry requirements

Execution also requires:

- Pre-existing arithmetic operands, including operands consumed immediately on entry.
- A context address, a 32-bit context count at byte offset 244, and context records addressed with a sixteen-byte stride.
- Four writable word-destination addresses.
- Word-state storage and byte-oriented working, saved, secondary, and scratch regions.
- A current byte destination and a byte lookup region.
- Sixteen position selectors.
- Additional word-table and byte-table bases.
- Input and output addresses, control arrays, position state, bounds, and externally stored arithmetic words.

The complete ABI, storage extents, alignment requirements, and initialization mechanism are **documented_only**. The four explicit arguments are not a sufficient safe invocation interface.

### Widths and selector notation

Byte accesses are 8 bits; word accesses are 32 bits. Address expressions use the represented 32-bit integer model.

This contract names the sixteen supplied selectors **A through P**, according to the order of substitution destination stores. These are descriptive names, not assertions that the selectors equal zero through fifteen, are distinct, or lie within a sixteen-byte extent.

Word-state slots use A, B, C, and D as indices scaled by four. Packed-word regions and context records use A, E, I, and M as unscaled byte offsets. Confusing these addressing conventions changes effective addresses.

Safe execution requires initialized values, readable and writable storage for all effective accesses, compatible alignment, and suitable target arithmetic semantics. No visible validation establishes those conditions.

## Behavior

### Arithmetic and observation model

The representation contains addition, subtraction, multiplication, complements, masks, bitwise operations, and signed comparisons. No saturation or overflow error handling is visible.

Word arithmetic is described as 32-bit bit-pattern computation, with low-word truncation where required by the represented machine operations. Signed predicates interpret a word as signed 32-bit. This does not establish portable behavior for overflowing signed expressions in an arbitrary implementation language.

Recurring byte normalization is:

\[
n=(b+218)\bmod256.
\]

The normalized value is subsequently combined with external words and other arithmetic. Its eight-bit width does not constrain the final effective table index to 0–255.

A recurring word-combination shape is:

\[
C_K(x,y)=x+y+K+
\bigl((-2x-K)\mathbin{\mathrm{OR}}(-2y-K)\bigr)
\pmod {2^{32}}.
\]

Sites differ in operand adjustments, correction terms, and which external words they access. When the effective \(K\) equals one, this expression reduces to exclusive OR; that conditional identity does not establish a general XOR-based algorithm.

**Sequencing is part of the contract.** Completed stores precede reads in later statements or phases as described below. Earlier stores can affect later reads when regions overlap, including reads of externally stored arithmetic words. There is no general input snapshot.

Conversely, the supplied representation does not establish an evaluation order among ordinary operands within one expression. This contract does not impose one. A value already saved in execution state is distinct from a subsequent external-memory observation; changing external storage does not retroactively change the saved value.

### Entry preparation

The first assignment combines a product of pre-existing operands with a read of an external arithmetic word and saves the result. Only afterward does the routine read the second explicit table at the initial word index and add the explicit adjustment.

Those results contribute to a store into word-state slot C. Thus the preceding external-word read is already complete before the first explicit table-read statement.

A further four-table chain uses working-byte selectors M, B, G, and L. Its table bases are the two hidden word-table bases followed by the two explicit table bases in combination order. The resulting arithmetic combination replaces word-state slot D.

This phase neither initializes all state slots nor establishes independent snapshots of the working regions.

### Context-controlled intermediate rounds

A loop follows whose initial control value, predicate, record displacement, and increment depend on external words. The context count at offset 244 participates in each continuation decision. A negative initial predicate skips the intermediate body.

Each executed body first computes a context-record address. That computed address is then used for four successive destination-lane operations:

| Lane | Context byte offset | Word-state index |
|---|---|---|
| First | A | A |
| Second | E | B |
| Third | I | C |
| Fourth | M | D |

**Each lane completes its reads, arithmetic, and destination store before the next lane begins its reads.** There is no initial four-lane snapshot. State words and external arithmetic words appearing in later lane expressions are accessed after earlier destination stores. A first-lane store can therefore affect a later context read, state read, or external-word load if addresses overlap.

Within a lane, the representation can reference a state word or external word more than once. Such references must not be collapsed into a single phase-wide observation. No operand evaluation order within an individual expression is specified.

After the fourth destination store, table-derived state replacement proceeds lane by lane:

| State slot replaced | Working-byte selectors in combination order |
|---|---|
| A | A, F, K, P |
| B | E, J, O, D |
| C | I, N, C, H |
| D | M, B, G, L |

**The replacement of A completes before the reads for B begin; B completes before C’s reads; C completes before D’s reads.** There is no complete table-read snapshot before the four state stores.

The listed selector order describes operand association in the four-table combination, not a universal chronological order of table dereferences. Address preparation, byte reads, and word reads are interspersed within each update. For example, in the C update, a word from the second hidden table is read before the dereference of the already prepared first-hidden-table address.

Earlier state stores can change subsequent working-byte reads, table contents, or external-word observations through aliasing. A correction derived during the A update is also saved and reused in later updates; that saved result must be distinguished from external words accessed afresh.

Only after the D replacement does the routine advance its loop-control value and return to the continuation decision.

### Final destination writes

After the intermediate loop, the four designated destinations are written again in lane order.

For each lane, the context record is selected using the context count minus one, scaled by sixteen, plus the corresponding byte offset A, E, I, or M. The count is accessed again for successive lane calculations. Each lane’s store completes before the next lane’s context and state reads.

Consequently, these stores need not all use the same observed count. No visible check requires a positive count. An unsuitable count can produce an invalid address rather than a structured error.

### Ordered byte substitution

The next phase issues sixteen byte stores:

| Destination | Working-byte source |
|---|---|
| A | A |
| B | F |
| C | K |
| D | P |
| E | E |
| F | J |
| G | O |
| H | D |
| I | I |
| J | N |
| K | C |
| L | H |
| M | M |
| N | B |
| O | G |
| P | L |

Each operation reads its working byte, constructs a byte-table address, reads a lookup byte, and stores the transformed low byte. For lookup-byte bit pattern \(t\), the result is:

\[
(122-127t)\bmod256.
\]

This stored result is unchanged by initially interpreting the lookup byte as signed rather than unsigned.

The stores occur in table order. Source, lookup, and destination regions are not snapshotted. An earlier destination store can alter a later source or lookup read, including address-construction data if aliased.

Lookup-address formulas differ across the sequence. Some arithmetic values are saved and reused across several stores; the external source supplying those values is explicitly accessed again at later boundaries, including before the G and M destination operations. A saved complement or increment remains the earlier value even if subsequent stores change its external source.

Equal source bytes alone do not establish equal lookup addresses at different positions.

### Feedback and saved-word construction

After substitution, four context-derived combinations replace state slots A, B, C, and D, sequentially. Each replacement completes before the next lane’s reads.

For the first three lanes, the record-index correction uses a saved complement and saved increment derived from an external arithmetic word. If both were derived from the same observed word value \(w\), their sum is:

\[
\mathop{\sim}w+(w+1)=0\pmod {2^{32}}.
\]

That conditional cancellation is not a guarantee that separate external observations were equal. The context count is also accessed separately for the lane calculations.

The fourth lane instead uses a correction derived from a shifted external word and a mask-based expression. It must not be assumed to select the same record as the first three.

Four adjusted state words are then stored into the saved-word region at byte offsets A, E, I, and M, in that order. These are ordered reads and stores, not an atomic four-word copy.

### First dependency site and output mapping

A control-array word selected with A contributes to a conditional dependency predicate.

Before the conditional call, the routine **loads and saves the output-loop initializer from an external arithmetic word**. If the predicate selects F-d2332752ccd0, the call receives a supplied address, a supplied four-byte value, and that same address again.

If the call returns, the initializer is **explicitly reloaded from the same external source**. Therefore:

- On the no-call branch, the output loop starts with the saved pre-call observation.
- On the returning-call branch, it starts with the post-call observation, which replaces the saved value.
- There is no output-loop execution if the selected dependency does not return.

The output loop then performs position-dependent byte mapping. Each executed iteration reads a byte from the active byte destination, reads a mapped byte from a table with a 256-byte position stride, and stores it into the output region at a computed displacement.

The initializer is saved loop state; predicate, addressing, and increment expressions also access external words during loop execution. They are not frozen by loading the initializer. Exact iteration count and output extent remain unresolved.

After the loop, output-position state is replaced using saved position state and external arithmetic words. A signed predicate then selects either the explicit zero return or continuation.

Termination is tested only after substitution, feedback, the first optional dependency call, and output mapping. No zero-length, no-access fast path is established.

### Continuation preparation

If execution continues, a control predicate chooses one of two constructions for a primary byte-oriented working region:

- **Direct byte-table construction:** reads input bytes and maps them through position tables with a 256-byte stride.
- **Word-table construction:** gathers words from a banked region with 2048-byte and 1024-byte layout contributions, combines scratch words in nested loops, and extracts bytes with computed right shifts.

The extraction shift count is masked to eight bits. This does not prove it is below 32; behavior for larger counts requires target semantics not established here.

A further predicate selects feedback from either the saved-word region or a secondary working region. The secondary region is populated by byte-table construction or by the second call pattern of F-d2332752ccd0.

After that second dependency call returns, the following word-combination expressions **access external arithmetic words anew**. Those accesses occur after the call; they are not uses of a complete pre-call arithmetic snapshot. No preservation of those external words by the dependency is assumed.

Four successive word combinations update the primary region at byte offsets A, E, I, and M. Four context-derived word stores then populate the working-byte region at those offsets. Earlier stores can affect later reads through overlap.

The designated destinations are rebound to the working-region addresses. Saved position state becomes the current processing position plus sixteen, and the active byte destination is replaced by a supplied address.

A context-derived predicate either repeats substitution/output processing or selects further word-table preparation. The latter derives four table bases with 1024-byte selector strides, performs additional lane-wise state preparation, replaces the explicit index and adjustment values, and resumes the outer phase.

Later byte observations of word stores depend on the target’s word-to-byte layout.

## Side effects

Directly established effects include:

- Ordered writes to designated word destinations, state slots, working regions, saved words, and scratch words.
- Sixteen ordered substitution byte stores per executed substitution phase.
- Position-dependent output byte stores.
- Changes to processing-position state and active destination addresses.
- Conditional calls to F-d2332752ccd0.

No direct allocation, deallocation, logging, file access, or structured error reporting is visible. This does not constrain dependency effects.

No ownership transfer, retention rule, or release obligation is established. Repeated dependency arguments do not prove copying, in-place safety, or any particular overlap contract.

There is no visible rollback. Completed writes remain observable if a later access fails or a dependency fails to return normally. Synchronization, reentrancy, and thread safety are **documented_only**.

## Dependencies

### F-d2332752ccd0

Two call patterns are established:

1. A conditional call whose first and third arguments are the same supplied address, with a supplied four-byte second argument.
2. An alternative to secondary byte-table construction, receiving a supplied source address, a supplied four-byte value, and the secondary working-region address.

No return value is consumed.

Argument meanings, access lengths, ownership, overlap requirements, retained references, global effects, and failure behavior are **documented_only**.

The first site has an established pre-call initializer load and post-return reload. The second site is followed by fresh external-word accesses in subsequent arithmetic. Neither pattern permits assuming that the dependency preserves global storage.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry-read boundary.** When entry accesses are valid, the external arithmetic-word access in the first assignment precedes the first explicit table-read statement, which uses the second table.

2. **Intermediate destination interleaving.** If the first destination aliases storage read by the second lane, the second lane reads after the first store. A four-lane snapshot is not equivalent.

3. **Intermediate state interleaving.** If replacing state A changes a byte or external word used in the B update, B’s subsequent read observes storage after the A replacement.

4. **Normalization boundary.** Source bytes 38 and 37 normalize to zero and 255 respectively. These values alone do not determine final lookup addresses.

5. **Substitution result.** Executed lookups returning bytes zero, one, and 255 produce stored bytes 122, 251, and 249 respectively.

6. **Duplicate selectors.** If A and B identify the same destination byte and accesses remain valid, the B store occurs later and replaces the A result. Intervening reads can themselves depend on the A store.

7. **Rejected intermediate loop.** A negative initial continuation predicate skips intermediate iterations but does not skip the final destination writes.

8. **First-call initializer refresh.** If the dependency returns after changing the initializer’s external source from \(p\) to \(q\), the output loop initializes from the post-return observation \(q\), not saved \(p\).

9. **No-call initializer.** If the first call is skipped, the already saved initializer supplies the starting loop state. This does not freeze other external words read by the loop.

10. **Second-call arithmetic.** If the secondary-construction dependency changes an external arithmetic word and returns, subsequent combination expressions access that word after the call rather than substituting a pre-call snapshot.

11. **Late termination.** Selecting the zero-return branch does not undo earlier stores or dependency effects.

12. **Conditional combination identity.** At a site with effective \(K=1\), \(C_K(3,5)=6\). Surrounding adjustments remain applicable.

## Uncertainties

The following remain **documented_only**:

- Complete callable ABI and hidden-state provenance.
- Concrete external-word values and permitted mutation.
- Exact predicates, iteration counts, processing bounds, and termination conditions for ordinary argument tuples.
- Valid selector ranges, storage extents, alignment, and legal overlap.
- Endianness and out-of-range shift behavior.
- Dependency semantics, ownership, access lengths, and failure effects.
- Target consequences of invalid memory accesses or arithmetic outside portable signed-language semantics.
- Algorithm identity and cryptographic guarantees.

These unknowns do not erase established sequencing. In particular, aliasing and dependency mutation cannot be resolved by assuming immutable external words or phase-wide snapshots.

## Evidence

This contract uses only the supplied static representation and opaque dependency mapping.

Established evidence includes access widths, address scales, context offset 244, selector relationships, lane-wise read/write interleaving, explicit external-load boundaries around dependency calls, and the explicit zero return.

Block-oriented and round-like descriptions express inferred structure, not an identified algorithm.

No runtime tests, target execution, dependency inspection, or independent implementation verification have been performed.
