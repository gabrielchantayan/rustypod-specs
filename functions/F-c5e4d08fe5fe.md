<!-- Trusted provenance: F-c5e4d08fe5fe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c5e4d08fe5fe

## Purpose

F-c5e4d08fe5fe performs a stateful, table-driven transformation involving ordered byte substitutions, context-dependent word combinations, feedback generation, conditional calls to F-d2332752ccd0, and external-destination writes.

Termination is decided **after an emission attempt**, not before processing begins. The sole explicit normal return is the 32-bit value **0**. That value is not established as a byte count, output length, or independently meaningful success status.

**Inferred intent:** four-word processing and 16-byte record spacing suggest block-oriented transformation. They do not establish an algorithm, transformation direction, padding convention, or security property.

The four explicit arguments do not describe the complete invocation state. Missing controls, table contents, and incoming machine state prevent a fully numerical standalone contract. Those limitations remain **documented_only**.

## Interface

### Explicit arguments

| Argument | Width and interpretation | Established use |
|---|---|---|
| First | 32-bit, represented as signed | Initial word-table base; internally replaced with a derived bank address for later outer iterations. |
| Second | 32-bit, represented as signed | Another initial word-table base; likewise replaced internally. |
| Third | Unsigned 32-bit | Direct input to the opening table-address calculation; later replaced with a normalized state byte. |
| Fourth | Unsigned 32-bit | Initial indexing and word adjustment; later replaced with a shared-storage value. |

The third argument is **not truncated to a byte before its first use**. Its later byte-range assignment does not constrain its entry-time range. Address use does not establish that arbitrary argument values are valid pointers.

### Additional invocation state

Required incoming state includes:

- Context address, context controls, state bytes, and word accumulators.
- Four independently supplied word-output addresses.
- Intermediate-output, prepared-input, generated-feedback, alternate-feedback, and expanded-word scratch.
- Source and external-destination addresses.
- Byte-table, word-table, and expanded-table bases.
- Position selectors and indexed control-word storage.
- Destination displacement and a separate progress value.
- Dependency arguments and additional opening-address inputs.

Their complete calling-convention representation is unknown. Scratch read before replacement is an input; zero initialization is not established.

This contract uses three descriptive names for distinct shared 32-bit storage locations:

- **Rebuilding control:** supplies word-combination adjustments during context-loop accumulator rebuilding.
- **Substitution control:** supplies retained and fresh substitution-address adjustments.
- **Continuation control:** supplies a signed shifted capture before input preparation and also has separately referenced, unshifted uses.

These are behavioral labels, not source identifiers. Their values and permitted aliases are unknown.

### Access widths and layout

Direct accesses include 8-bit state, source, intermediate, and table reads; 8-bit scratch and destination writes; and 32-bit context, accumulator, table, scratch, feedback, and output accesses.

Established address relationships include:

| Relationship | Byte displacement or stride |
|---|---:|
| Context control word | 244 |
| Context record spacing | 16 |
| Position-banked byte tables | 256 |
| Position-banked word tables | 1024 |
| Additional expanded-table selection stride | 2048 |

These relationships do not establish allocation sizes.

Selectors **1–16** below label incoming position selectors. They are identifiers, not numerical offsets, and need not identify distinct addresses.

Selectors 1–4 supply the four context-record byte offsets. Their corresponding accumulator indices are selectors 1, 5, 6, and 7. Accumulator indices are scaled for 32-bit array access; record-relative byte offsets are not.

### Preconditions and ownership

Every reached address must support the required access width. Applicable alignment, initialized scratch, sufficient table storage, and valid context-derived addresses are execution preconditions.

No explicit bounds check, null check, allocation, release, or ownership transfer appears in this body. Permitted overlap and buffer lifetimes are unknown. Dependency ownership effects must not be inferred from the absence of local allocation or release.

## Behavior

### Numerical interpretation

Source and state bytes used for selection are normalized by adding **218** and retaining the low eight bits.

Each of the sixteen intermediate substitutions converts its fetched table byte to the low eight bits of **122 minus 127 times that byte**. Emission does not apply this conversion again.

Word combinations involve 32-bit additions, subtractions, multiplication, complements, and bitwise operations. Their shared adjustments are occurrence-specific. Replacing them with conventional XOR is not established.

Arithmetic relationships described as wrapping are conditional on a 32-bit wrapping interpretation. They do not establish portable signed-overflow semantics. Several branch decisions interpret computed 32-bit results as signed.

The continuation capture explicitly interprets its input as signed before right-shifting by 28. Expanded-word extraction shifts an unsigned 32-bit word, but its count is masked only to eight bits; behavior for counts exceeding 31 remains **documented_only**. Signedness of other shifts is unresolved where the supplied representation does not establish it.

### Outer processing and context loop

Each outer iteration begins by updating accumulator positions identified by selectors 6 and 7, each from four word-table contributions.

A context-processing loop follows. Its predicate is checked before each iteration, allowing zero iterations. Initialization, step, and effective bound depend on unresolved shared values.

Each entered iteration:

- Retains one context-record base.
- Combines four context words with accumulator positions and performs four word-output stores in lane order.
- Rebuilds four accumulator positions from state-selected word-table contributions.
- Advances its control before the next predicate check.

Retaining the record base does not snapshot its words. An earlier store can affect a later context-word read through aliasing.

#### Retained rebuilding adjustment

During each entered context-loop iteration, accumulator rebuilding captures the **rebuilding control shifted right by one**. This capture occurs after preparation of the first accumulator’s third table contribution, but **before the first rebuilt-accumulator store**.

The captured half-value is reused in these subtotal combinations:

| Rebuilt accumulator lane | Combination using the retained half-value |
|---|---|
| First | Combination incorporating the third contribution |
| Second | Combination of the first two contributions, and combination incorporating the third |
| Third | Combination of the first two contributions |
| Fourth | No use of this retained half-value is established |

At each listed use, the adjustment subtracts the **retained half-value from a separately referenced rebuilding-control value**. Other rebuilding-control occurrences in the word expressions remain separate reads; the capture is not a snapshot of all uses of that control.

Consequently, the first accumulator store can change shared storage that later combinations reread, while those combinations retain the earlier half-value. Neither a single phase-wide snapshot nor recomputing the half-value for each lane preserves this relationship. A new capture occurs when a subsequent context-loop iteration reaches this point.

The shift’s explicit signedness is not established. Its capture boundary and reuse do not depend on resolving that uncertainty.

### Four post-loop output stores

After the context loop, four word-output stores occur unconditionally if execution reaches them.

Each lane separately reads the context control at displacement 244 and selects a record using that value minus one. Each lane’s store precedes the next lane’s context-control read.

These stores therefore do not use an established common record-selection snapshot. A store aliasing the context control can change a later lane’s selection. Zero, negative, or excessive selections have no visible validation.

### Ordered intermediate substitutions

The substitution phase executes at least once whenever reached. Each pass contains exactly **sixteen ordered byte lookup-and-store operations**, whether or not the selectors identify distinct destinations.

| Operation group | Intermediate destination selectors | State source selectors |
|---|---|---|
| 1–4 | 1, 5, 6, 7 | 1, 8, 9, 10 |
| 5–8 | 2, 8, 15, 14 | 2, 11, 12, 7 |
| 9–12 | 3, 11, 9, 16 | 3, 13, 6, 14 |
| 13–16 | 4, 13, 12, 10 | 4, 5, 15, 16 |

Each selected state byte supplies a normalized lookup input. The fetched table byte supplies the transformed intermediate result. Address adjustments vary across the sequence; a single uniform lookup-index rule is not established.

This is not a simultaneous permutation. Intermediate storage may overlap state, tables, or controls, allowing earlier stores to affect later reads.

#### Substitution-control captures

Three capture boundaries are established:

| Boundary | Captured values and reuse |
|---|---|
| Before operation 1 | After its state-byte read, a substitution-control read supplies a retained complement. A second retained adjustment is that complement XORed with **0xfffffffe**. Operation 1’s lookup separately references the control again. Retained adjustments continue through operations 2–6. |
| Before operation 7, after operation 6 | An unmodified snapshot is retained before the state-byte read. Separate subsequent reads supply a complement and a value increased by one. The lookup references the control again. Operations 8–12 reuse the retained values. |
| Before operation 13, after operation 12 | The same capture structure recurs. Operations 14–16 reuse these captures. |

Operations 2–6 use differing forms of the early adjustment, including a decrement and masking by **0xffffffe4**. They do not uniformly reread the control.

The complement and incremented captures at the later boundaries need not originate from the same observed value. These separately sequenced captures are established even though complete operand-evaluation order within compound expressions is not.

### Accumulators and generated feedback

After operation 16, four context-dependent accumulator updates occur in lane order. Each separately rereads the context control at displacement 244.

The first three use the complement and incremented adjustments retained during operation-13 preparation. They are not refreshed between lanes. Their sum is zero under 32-bit wrapping only if both originated from the same control value.

The fourth lane captures a different shifted shared value and derives a second adjustment by XOR with **0xfffffffe**. This pair replaces the earlier pair for the fourth lane.

Each accumulator store precedes the next lane’s context-control read, permitting alias-driven changes to record selection.

Four generated-feedback words are then stored in lane order. Each reads the accumulator contents available at that point and adds **both fourth-lane adjustments**. These are neither established unadjusted copies nor a simultaneous snapshot.

### Conditional dependency and emission

An indexed control-word predicate can invoke F-d2332752ccd0 with identical supplied addresses as its first and third arguments. Its result is ignored.

A shared value used to initialize emission is read before this conditional call. If the call occurs and returns, the body explicitly reads that shared value again. The earlier value must not be retained in place of this post-call read.

Emission is predicate-controlled and may execute zero iterations. Each entered iteration normalizes an intermediate byte, selects a position-banked byte-table entry, and writes that entry directly to the external destination.

Destination addressing incorporates the destination base, current displacement, loop position, and shared-dependent adjustments. Numerical start, step, bound, and byte count remain unresolved. Sixteen substitutions do not prove sixteen destination writes.

### Post-emission termination

After emission, destination displacement is recomputed from the separate progress value and shared adjustments. A signed predicate then returns **0** or enters continuation processing.

This is not an entry-time empty-input check. A terminating invocation may already have performed output stores, substitutions, accumulator changes, feedback writes, dependency calls, and destination writes.

### Continuation capture and input preparation

On continuation, an indexed control word is read. The body then captures the **signed 32-bit continuation control right-shifted by 28**, before choosing either input-preparation branch.

Under signed arithmetic-right-shift interpretation, this retained value ranges from **−8 through 7**. It is not an unsigned top-nibble extraction.

The capture survives input preparation and is used in the subsequent feedback-selection calculation. Expanded-word preparation additionally reuses it for:

- Repeated-word-combination loop advances.
- Nested combination-loop advances.
- Byte-extraction adjustments and associated advances.
- The enclosing expanded-processing advance.

These uses retain the captured shifted value. They do not authorize fresh reads and shifts of continuation-control storage. Conversely, separately expressed unshifted continuation-control reads are not replaced by the captured value.

Thus, an earlier scratch store that changes continuation-control storage may affect later unshifted reads while leaving the retained signed shift unchanged. Algebraic cancellation between retained and fresh quantities is not generally valid.

No explicit dependency call occurs between this capture and the feedback-selection decision. The alternate-feedback dependency call, if selected, occurs afterward. Its effects cannot retroactively alter the value used for that decision.

Input preparation chooses between:

- **Byte-table preparation:** normalized source bytes are translated through position-banked byte tables into prepared-input scratch.
- **Expanded-word preparation:** source-selected expanded-table words are stored in scratch, repeatedly combined there, and converted to prepared-input bytes using unsigned word shifts and further byte adjustments.

Expanded preparation is not established as a plain byte extraction or copy. Loop counts, scratch extents, and oversized-shift behavior remain conditional or **documented_only**. Predicate-controlled loops can leave incoming scratch contents relevant.

### Feedback selection and next-state establishment

Feedback selection depends on displacement, working state, and the **retained signed continuation capture**, together with separately referenced control values. A stable independent mode flag is not established.

The selected feedback is either generated feedback or alternate feedback. Alternate feedback is produced through byte-table translation or F-d2332752ccd0.

Prepared input is combined with selected feedback through four sequential word updates. The first three occur inside the selected branch; the fourth occurs after convergence.

Four further context-word combinations write next-state storage. Their context-record base is retained across lanes, but their words are not snapshotted. Word-output addresses are rebound to state scratch, and intermediate-output storage is rebound to a supplied buffer.

During this phase, the separate progress value becomes current displacement plus **16**. That assignment does not establish the byte count of preceding loops.

A context-dependent predicate then either repeats substitution directly or exits the inner repetition. Exiting does not return: word-table banks are derived, the first two accumulator positions are prepared, the third and fourth working arguments are replaced, and another outer iteration begins.

## Side effects

Direct mutations include accumulators, state, intermediate bytes, prepared input, both feedback areas, expanded-word scratch, word-output destinations, and the external destination. Dependency calls may add unknown effects.

Required ordering includes:

- Context-loop rebuilding captures its half-value before the first accumulator store and retains it across specified later combinations.
- Post-loop output stores precede subsequent fresh context-control reads.
- Substitution captures persist across their specified operation ranges.
- Post-substitution accumulator stores precede subsequent context-control reads.
- Feedback production and feedback combination access current words sequentially.
- Continuation’s signed shifted capture precedes both preparation branches and persists through feedback selection.
- A returning equal-address dependency call precedes a fresh emission-initialization read.

No general nonoverlap guarantee, atomicity, transaction, or synchronization is established.

No rollback, retry, exception conversion, or partial-result status is visible. An inaccessible address or failing dependency may leave preceding effects in place without a normal return.

Endianness matters when word-written storage is later read as bytes; its value is unresolved.

## Dependencies

### F-d2332752ccd0

| Conditional form | First argument | Second argument | Third argument |
|---|---|---|---|
| Equal-address | Supplied buffer | Supplied 32-bit value | Same buffer address |
| Alternate-feedback | Alternate source buffer | Another supplied 32-bit value | Alternate-feedback scratch |

Both return values are ignored.

Equal first and third addresses establish address equality, not ownership-safe in-place support.

Transformation semantics, second-argument meaning, access extents, overlap requirements, memory retention or release, shared-state mutations, and failure behavior are unknown. No preservation guarantee applies to context, controls, tables, or buffers.

No other explicit dependency call appears in the supplied body.

## Acceptance examples

These are **conditional static acceptance criteria**, not executed tests.

1. **Normalization:** source byte 38 gives lookup input 0; byte 255 gives 217. The initial third argument must not be byte-truncated merely because later assignments are byte-range.

2. **Intermediate versus emission:** substitution-table bytes 0, 1, and 255 produce intermediate bytes 122, 251, and 249. An emission-table result of 1 writes 1.

3. **Repeated destinations:** two selectors identifying the same intermediate address still cause both ordered stores; the later can overwrite the earlier.

4. **Retained rebuilding half:** if rebuilding control is 8 at capture, its retained half is 4. If the first accumulator store changes that storage to 12, a later specified subtraction uses 12 minus 4, not 12 minus a newly computed 6.

5. **Substitution boundary:** a store in operation 6 can affect operation-7 preparation. A subsequent operation-7 store does not refresh captures reused by operations 8–12.

6. **Distinct complement and increment:** operation-13 captures observing different control values must remain distinct; cancellation cannot be assumed.

7. **Context aliasing:** if the first post-loop output store changes context displacement 244, the second lane uses a fresh read. The same rule applies between post-substitution accumulator updates.

8. **Adjusted feedback:** accumulator value 10 with fourth-lane adjustments 1 and **0xffffffff** produces feedback 10 under wrapping arithmetic. Both adjustments must still participate.

9. **Signed continuation capture:** continuation control **0xf0000000** yields retained value −1 under arithmetic right shift by 28, not 15.

10. **Continuation retention:** if continuation control is 0 at capture and preparation later changes it to **0x10000000**, retained uses remain 0, not 1. Separate unshifted reads can observe the new value.

11. **Zero context iterations:** initial rejection of the context loop does not skip the following four output stores or sixteen substitutions.

12. **Dependency mutation:** a returning equal-address call that changes emission-initialization storage is followed by the explicit fresh read.

13. **Zero emission iterations:** no destination byte is stored, but displacement recomputation and the termination decision still occur.

14. **Post-emission return:** the terminating branch returns 0 and skips continuation; previous effects remain.

15. **Invalid record:** an inaccessible context-derived record has no established validation response or defined error return.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, hidden-state initialization, and numerical shared controls.
- Exact table addresses, allocation sizes, loop counts, and branch meanings.
- Selector equality, permitted overlap, alignment, buffer lifetimes, and endianness.
- Shift signedness where not explicitly established, including the rebuilding half-value capture.
- Oversized extraction-shift behavior.
- Operand-evaluation order within compound expressions beyond separately sequenced operations.
- Atomicity and concurrent-modification behavior.
- Dependency transformation, ownership, preservation, and failure semantics.
- Validity of apparent scratch accesses and termination for arbitrary state.
- Algorithm identity and cryptographic interpretation.

These unknowns do not erase the established rebuilding-capture boundary, continuation-capture boundary, or their retained uses. Established retention likewise does not make separately referenced shared values stable.

## Evidence

**Established static evidence:** argument widths; byte normalization and substitution conversion; sixteen ordered substitution stores; selector relationships; context displacement and table strides; retained rebuilding half-value and its specified reuse; substitution capture boundaries; fresh context-control reads between specified stores; adjusted feedback production; conditional dependency arguments; post-call emission reread; post-emission termination; signed continuation-control capture before both preparation branches; its expanded-processing and feedback-selection uses; progress assignment involving 16; and the sole explicit normal return of 0.

**Inferred intent:** repeated block-oriented, context-dependent transformation with selectable feedback.

**Evidence limitation:** this contract uses the supplied body only. Independent dependency implementations and complete entry-state information are unavailable. Unresolved numerical behavior is retained rather than replaced with conventional algorithm assumptions.

**Runtime status:** no runtime tests have been performed.
