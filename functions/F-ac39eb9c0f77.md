<!-- Trusted provenance: F-ac39eb9c0f77; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ac39eb9c0f77

## Purpose

F-ac39eb9c0f77 transforms byte-oriented data through word-table mixing, context-record contributions, byte substitution, and position-dependent output tables. It retains working state and can prepare additional input before repeating processing.

**Established static evidence:** the supplied representation contains 32-bit word accesses, byte accesses, four-lane updates, sixteen ordered byte stores, conditional calls to F-d2332752ccd0, output processing, and continuation paths. Its sole explicit normal return is the 32-bit value zero.

**Inferred intent:** the repeated sixteen-byte spacing and four-word structure suggest block-oriented processing. No named algorithm, encryption direction, chaining mode, padding rule, or cryptographic property is established.

This is a partial behavioral contract. Missing entry-state definitions, global contents, and dependency semantics remain **documented_only**. They do not justify substituting familiar algorithm behavior.

## Interface

### Explicit arguments and result

The visible interface has four 32-bit arguments:

| Argument | Established use |
|---|---|
| First | Initially a word-table base; subsequently replaced with a derived table-bank address. |
| Second | Initially another word-table base; subsequently replaced with another derived bank address. |
| Third | Initially an unsigned bit pattern used in address arithmetic; subsequently derived from a state byte. |
| Fourth | Initially a signed multiplier in address arithmetic; subsequently replaced with −218. |

The first, second, and fourth arguments have signed representations. This does not establish portable signed-overflow semantics or a complete public calling convention.

Normal termination returns **0**. No nonzero status, error object, or dependency-result propagation is visible.

### Required ambient inputs

The four arguments alone do not define a valid invocation. Execution immediately consumes previously prepared register-associated and stack-associated state, including:

- A context base and sixteen position selectors.
- Current-state, accumulator, prepared-input, auxiliary-input, saved-word, and workspace regions.
- Four independently supplied word destinations.
- Byte-working, byte-lookup, input, and final-output bases.
- Additional byte-table and word-table bases.
- Progress, a stored progress-related value, a limit, and control-word addresses.
- External combination data and opaque dependency arguments.
- Previously calculated word contributions and address intermediates.
- Readable global arithmetic controls.

The visible body does not show how these inputs are initialized.

### Positions, widths, and layout

**A through P** are abstract selector roles, not prescribed integers. Their range, distinctness, and ordering are unknown.

The four word lanes associate accumulator indexes **A, E, N, K** with context and state byte offsets **A, B, C, D**, respectively. Accumulator indexes are scaled by four; record and state offsets are added directly as byte offsets.

The context contains a four-byte control/count field at byte offset **244**. Context-record addressing uses a **16-byte stride**. Several working bases are separated by sixteen bytes, but valid region sizes cannot be inferred from spacing alone.

Byte accesses are eight bits; word accesses are 32 bits. Table layouts visibly use 256-byte, 1024-byte, and 2048-byte strides. These are address factors, not established allocation sizes.

### Preconditions

Every executed computed address must designate initialized readable storage or an appropriately writable destination. Word alignment must satisfy the actual target. Selectors, table extents, arithmetic controls, and loop state must support valid accesses and eventual termination.

No visible validation enforces these requirements. No alias exclusions are established; therefore ordered accesses and retained values are part of the contract.

## Behavior

### Arithmetic and observation rules

State-byte normalization adds **218** and retains eight bits. Values 0, 37, 38, and 255 consequently normalize to 218, 255, 0, and 217.

Subsequent address expressions widen the normalized byte. OR with 255 forces the low eight bits to one; it does not discard upper bits.

Word mixing repeatedly combines biased operands through addition, multiplication by −2, bitwise OR, and control-dependent corrections. The recurring shape is

\[
x+y+\bigl((-2x-c)\mathbin{\mathrm{OR}}(-2y-c)\bigr)+c,
\]

but sites differ in operand biases and final corrections. This is not a universal replacement rule and does not establish ordinary XOR semantics.

Fixed-width interpretations require 32-bit bit patterns rather than unbounded integer arithmetic. Signed predicates inspect computed 32-bit signs. Signed and unsigned right shifts remain distinct. Some variable shift counts are masked to eight bits, not explicitly to five bits; target behavior for excessive counts is **documented_only**.

The ordering below concerns sequencing explicitly present in the supplied representation. It does not invent an evaluation order between independent operands within one expression. In particular:

- An explicitly captured value survives later stores until reassigned.
- A later explicit global read is not replaced by that captured value.
- Separate captures of the same global need not observe the same value.
- Explicitly repeated memory operands must not automatically become one cached read.

### Opening accumulator completion

Execution starts partway through a prepared transformation.

An initial lookup through the first argument combines the third and fourth arguments with ambient intermediates. Its result joins a previously prepared contribution. A second-table contribution selected by state byte L completes accumulator lane N.

Contributions selected by state bytes D and E are then combined, followed by contributions selected by O and P through the first and second argument tables. Accumulator lane K is written.

The address expressions include −217 and ±218 multipliers, complements, XOR, OR, and global controls. Direct indexing by the original state byte is not established.

An address may be prepared before another state byte is read and before the addressed word is fetched. Address capture does not capture the table contents: an intervening overlapping write can still affect the eventual fetch.

### Repeated context mixing

A loop starts from a global-derived value. Each loop test reads the context field at offset 244 and arithmetic controls. Its update is global-dependent; neither unit increments nor a conventional round count is established.

Each entered iteration captures a record base using the context base, a biased loop value, and stride sixteen. Four destination updates follow:

| Order | Record byte offset | Accumulator index |
|---:|---|---|
| 1 | A | A |
| 2 | B | E |
| 3 | C | N |
| 4 | D | K |

Each update reads its record contribution, combines it with its accumulator lane, and writes the associated supplied destination. Later updates can observe effects of earlier stores where storage overlaps.

Accumulator lanes are then recomputed in order A, E, N, K, using these state-selector groups:

| Lane | Contribution selectors |
|---|---|
| A | A, F, G, H |
| E | B, I, J, K |
| N | C, M, N, L |
| K | D, E, O, P |

Contribution positions use different banks and adjustments. A captured half of a word-mixing control is reused in several later corrections within the iteration; it is not independently re-read for every correction. Other explicitly referenced globals remain later reads.

After loop exit, another four-destination phase uses record selection based on the context count minus one. The count is loaded separately for each lane. A store affecting the count field can therefore change a later lane’s record selection.

### Sixteen-byte transformation and capture boundaries

The next phase executes these byte transformations in order:

| Store | State selector | Destination selector |
|---:|---|---|
| 1 | A | A |
| 2 | F | E |
| 3 | G | N |
| 4 | H | K |
| 5 | B | B |
| 6 | I | F |
| 7 | J | O |
| 8 | K | L |
| 9 | C | C |
| 10 | M | I |
| 11 | N | G |
| 12 | L | P |
| 13 | D | D |
| 14 | E | M |
| 15 | O | J |
| 16 | P | H |

Each transformation normalizes its selected state byte, fetches a byte at an arithmetic-derived lookup address, and stores the low eight bits of **122 − 127 times the fetched byte**.

Whether the fetched byte is signed does not affect the stored low byte. Address selection, however, depends on captured controls as well as later global reads.

For clarity, **S** denotes the global byte-address control. This is a specification label.

**Stores 1–6:**

- State byte A is read and normalized before capturing the complement of S.
- A correction is derived from that retained complement by XOR with the 32-bit pattern `0xFFFFFFFE`.
- The first address also directly references S; this is separate from the complement capture.
- Stores 2–6 reuse the captured complement and correction. Store 2 uses correction minus one; stores 3–6 use correction AND `0xFFFFFFE4`.

Thus stores 1–6 do not independently refresh their complement/correction pair after each destination write.

**Stores 7–12:**

- After store 6, a raw S value is captured.
- State byte J is read and normalized.
- The complement of S is captured again, followed by a separate capture of S plus one.
- Store 7 additionally references S directly in its address expression.
- Stores 8–12 reuse the captured raw value, complement, and plus-one correction.

These separate reads are not an atomic snapshot of S.

**Stores 13–16:**

- After store 12, a raw S value is captured again.
- State byte D is read and normalized.
- The complement of S and S plus one are captured separately again.
- Store 13 also directly references S.
- Stores 14–16 reuse this last group’s captured values.

A destination overlapping S can affect later explicit reads and later capture groups. It does not retroactively change a retained complement or correction.

All sixteen stores are sequential. Coincident selectors permit overwriting. Overlap with state or lookup storage can change subsequent state reads or fetched bytes.

### Post-substitution mixing and saved words

Four accumulator updates follow the byte stores.

The first three retain the complement and plus-one correction captured for stores 13–16. Each separately reloads the context count before selecting its record contribution. Those retained corrections are not replaced by fresh S reads.

Before the fourth lane, half of a word-combination control is captured. A new correction is derived from that half by XOR with `0xFFFFFFFE`. The fourth lane uses this new pair rather than the preceding byte-phase pair.

Saved words are then written at byte offsets A, B, C, D, in that order. Each reads its corresponding accumulator lane and applies the retained correction pair. The pair is not refreshed between saved-word stores.

### First optional call and final output

A control word selected with A and a four-byte scale is read and biased using a retained correction. An output-loop seed is captured from another global before the call predicate is evaluated. That predicate contains later direct reads of S.

If selected, F-d2332752ccd0 receives:

1. An ambient working-buffer address.
2. An opaque ambient argument.
3. The same address as argument 1.

Its result is ignored. After the call, the output-loop seed is reloaded from its global. Without the call, the earlier capture is retained.

The final-output loop reads a byte from the byte-working region, normalizes it, and selects a byte from a table with **256-byte position-bank spacing**.

Within an entered iteration, the source byte is read before a table-address control’s complement is captured. A signed shift of that captured complement supplies another retained correction. The lookup also contains a separate direct global reference. Destination addressing and the following loop increment reuse the captured values; they do not refresh them after the output store.

Loop tests use their own global references. The exact numerical iteration count remains unresolved.

After output processing, current progress is assigned from the stored progress-related value plus global corrections. A signed predicate then either returns zero or enters next-input preparation. No zero-length guard precedes the opening transformation work.

### Preparing subsequent input

A control-word predicate selects one of two preparation paths.

**Byte-table path:** source bytes are read using input base, current progress, and computed positions; position-dependent byte-table results are written to prepared-input storage.

**Word-table path:** position- and byte-selected words are written into a workspace, combined through nested loops, and converted into prepared-input bytes. The table layout includes 2048-byte and 1024-byte bank factors.

Before this choice, a signed right shift by 28 of a global control is captured. That value is retained across preparation and used in later increments and predicates. It is not refreshed merely because intervening global references or workspace stores occur. Within the word path, explicitly captured bank products and biases similarly persist for their enclosing iterations.

The predicates are global-dependent. Familiar fixed counts must not be substituted for them.

### Selecting and combining the second operand

A later predicate selects either saved words or an externally prepared auxiliary region.

The external branch fills the auxiliary region through position-dependent byte lookups or through F-d2332752ccd0. This call receives an external address, an opaque argument, and the auxiliary destination address. Its result is ignored.

In the auxiliary byte-lookup loop, a complement and signed-shift-derived correction are captured after the source-byte read and reused for that iteration’s address calculation and increment. Later direct global references remain distinct.

Prepared-input words at byte offsets A, B, C are combined with the selected operand in order. The branch then retains the chosen operand base, and the D-offset combination occurs after the branches rejoin.

For these word updates, the prepared-input contribution is captured before the store expression. Operand words and globals explicitly referenced again in that expression are not guaranteed to retain earlier values.

### Current-state initialization and progress interleaving

The four supplied destination roles are rebound to current-state addresses at offsets A, B, C, D. A record base is captured from the context base plus **sixteen times A**.

The significant order is:

1. Read the A-offset context contribution, combine it with prepared input, and write the first current-state word.
2. Read and bias the B-offset context contribution.
3. Assign the stored progress-related value to **current progress plus 16**.
4. Combine prepared input with the already captured B contribution and write the second current-state word.
5. Read the C contribution and write the third current-state word.
6. Read the D contribution and write the fourth current-state word.

The progress assignment is therefore between the second context-contribution read and the second state write—not after all four writes. The second contribution survives that assignment. Later prepared-input and context reads can observe overlapping writes.

After the fourth state store, the context count is read for continuation control. One path repeats the inner byte-processing cycle. The other reconstructs word-table bank bases, prepares accumulator contributions, and re-enters the outer transformation cycle.

On reconstruction, one captured complement is retained through several address calculations and biases, while other globals are referenced later. The first two accumulator lanes and a partial third-lane contribution are prepared before the opening phase resumes. The fourth explicit argument has then become −218.

## Side effects

Established effects include ordered writes to supplied destinations, byte-working output, final output, accumulators, saved words, prepared input, auxiliary input, current state, workspace, and the stored progress-related value.

There are also repeated reads of context fields, control words, tables, and globals, with the capture boundaries described above.

No explicit allocation, release, ownership transfer, validation, rollback, or synchronization appears in the visible body. This establishes only the body’s visible actions, not the dependency’s ownership behavior.

No atomicity is demonstrated. Invalid accesses, nontermination, or dependency failure can occur after earlier writes have become visible. Concurrent mutation semantics are **documented_only**; ordered aliasing effects do not establish a concurrency guarantee.

## Dependencies

### F-d2332752ccd0

Two conditional call forms are established:

| Form | First and third arguments |
|---|---|
| Working-buffer call | Equal addresses. |
| Auxiliary-preparation call | External source address and auxiliary destination address. |

The second argument is opaque in both forms. Copy length, overlap support, argument interpretation, failure behavior, and ownership effects are **documented_only**.

No result is checked. No preservation of globals, context, tables, or working memory may be assumed. The explicit post-call seed reload in the first form is required; it does not imply that other state is preserved.

No other callable dependency is visible.

## Acceptance examples

These are conditional static obligations, not runtime observations.

1. **Normalization boundary:** state byte 37 normalizes to 255; 38 normalizes to zero.

2. **Stored substitution byte:** fetched lookup values 0, 1, and 255 produce destination bytes 122, 251, and 249.

3. **First capture group:** if store 1 changes S through aliasing, stores 2–6 still use the previously captured complement and correction. The refresh preceding store 7 can observe the changed S.

4. **Later capture groups:** if store 7 changes S, stores 8–12 retain their group’s captured values. The refresh preceding store 13 can observe the change. Separate reads within either refresh need not agree.

5. **Coincident destinations:** if stores 1 and 2 target the same byte, store 2 overwrites store 1, subject to any changed intervening reads.

6. **Context-count alias:** if the first post-loop destination store changes the context count, the second count-minus-one record selection uses its later count read.

7. **Call-side mutation:** when the working-buffer call executes, a changed output-seed global is observed by the explicit reload after the call. Without the call, the pre-predicate seed capture remains in use.

8. **Progress interleaving:** an overlapping progress-slot write occurs after the second context contribution has been captured but before the second current-state store. That contribution remains retained; later reads are not protected from the overlap.

9. **Termination:** when the post-output predicate selects termination, the result is zero and next-input preparation does not occur.

10. **Zero nominal limit:** a zero limit does not establish a no-access invocation, because transformation work precedes the visible termination predicate.

## Uncertainties

The following remain **documented_only**:

- Complete entry convention and initialization.
- Global values, permitted mutation, and numerical predicate meanings.
- Selector ranges, distinctness, and valid memory extents.
- Concrete loop counts, total input consumption, and output length.
- Target overflow, endianness, alignment, and excessive-shift behavior.
- Evaluation ordering not fixed by the supplied representation.
- Permitted aliases and concurrency behavior.
- Dependency semantics, failures, memory lifetime, and preservation rules.
- Algorithm identity, padding, and cryptographic guarantees.

Unknown values do not erase established sequencing, repeated reads, retained captures, or the progress-write interleaving.

## Evidence

This contract is based solely on the supplied static representation, independently of the prior draft’s claims.

Established evidence includes access widths, address-layout factors, selector relationships, explicit captures and later reads, ordered stores, conditional call argument relationships, progress assignment placement, continuation structure, and the sole explicit return value.

Block-oriented intent is inference, not an acceptance requirement.

No runtime tests, executable traces, table inspection, dependency inspection, or independent target verification have been performed.
