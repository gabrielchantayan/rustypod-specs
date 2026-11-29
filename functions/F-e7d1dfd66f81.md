<!-- Trusted provenance: F-e7d1dfd66f81; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e7d1dfd66f81

## Purpose

F-e7d1dfd66f81 performs a stateful byte transformation involving table lookups, four-word intermediate state, context-record mixing, conditional auxiliary-data incorporation, retained scratch, and bytewise output.

**Established static evidence:** execution starts with an output-byte store. It can emit further bytes before advancing a block-progression value. When progression does not select termination, it acquires input, processes scratch state, prepares staging bytes, updates retained storage, and explicitly selects staging as the subsequent emission source.

**Inferred intent:** the 16-byte progression, four-word state, substitution tables, and repeated context mixing suggest block-oriented cryptographic processing. No algorithm identity, mode, direction, padding rule, security property, or conventional key layout is established.

This is a partial contract. The displayed arguments do not supply all required entry state, and global values and dependency bodies are unavailable. Unresolved behavior is identified as **documented_only**, not replaced with conventional API assumptions.

## Interface

### Arguments and return value

The displayed interface has four 32-bit arguments:

| Argument | Established role |
|---|---|
| First | Signed-presented arithmetic state used in subtraction, negation, emission-position preparation, and control decisions. |
| Second | Unsigned operand in the initial output lookup. Later emission preparation replaces it with a byte-derived quantity. |
| Third | Unsigned operand in the initial output lookup. Later emission preparation derives it from the second operand. |
| Fourth | Unsigned subtraction and output-address operand. Later emission preparation replaces it with a sampled global word. |

The only explicit normal return is the 32-bit value zero, reached from the block-progression termination branch. Zero is not established as application-level success, a length, or an output-validity guarantee.

### Additional entry state

Safe invocation requires incoming state beyond these arguments:

- Output, current emission-source, input, auxiliary-source, staging, table, context, and control-object addresses.
- Progression state and termination operands.
- Word-lane and byte-position selectors.
- Scratch contents, including retained data and possibly accumulator contents.
- Additional arguments for dependency calls.
- Operands consumed by the first output lookup before their later-iteration equivalents are prepared.

The **current emission-source pointer is incoming state**. It is not visibly assigned the staging address before the first completed block-processing phase. Several emission iterations may read through that incoming pointer.

One repeated word-table address expression also consumes an arithmetic operand without a visible preceding assignment. Its origin and valid value are **documented_only**.

### Widths and layouts

Established widths and strides:

| Item | Width or stride |
|---|---|
| Source, substitution, staging, and output byte accesses | 8 bits |
| Scratch words, context words, control fields, word-table entries | 32 bits |
| Progression increment | 16 bytes |
| Context-record spacing | 16 bytes |
| Position-strided byte-table spacing | 256 bytes |
| Word-table bank spacing | 1,024 bytes |
| Word-table entry spacing | 4 bytes |
| Auxiliary table group spacing | 2,048 bytes |
| Auxiliary intermediate layout | Eight-byte record spacing with four-byte lane offsets |

A 32-bit context field at byte offset 244 participates in context-record selection and repeated-transform control. Separate reads of that field are visible; a single immutable context snapshot is not established.

These strides do not establish allocation sizes, selector ranges, distinct lanes, contiguous sixteen-byte buffers, alignment, or endianness.

### Preconditions

For nonfaulting execution, every reached address must support its actual access width. Scratch read before visible initialization must already contain valid data. Selectors, arithmetic operands, globals, and dependency arguments must be consistent with the actual execution environment.

No visible checks establish null safety, capacities, alignment, selector validity, overlap rejection, or context validity. No ownership transfer or lifetime extension is established.

## Behavior

### Entry, emission, and progression

The routine first subtracts the fourth argument from the first and performs one calculated table-byte read followed by one calculated output-byte store. That initial lookup uses incoming arithmetic operands; no current-source-byte read precedes this first store in the supplied representation.

After an output store, a predicate selects either further emission preparation or block progression. Its global-dependent arithmetic does not establish a fixed byte count.

For further emission, the routine:

- Prepares an output displacement from progression, emission-position state, and a global read.
- Reads one byte through the **current emission-source pointer** at the selected position.
- Adds 254 and retains eight bits, equivalent to subtracting two modulo 256.
- Derives lookup operands and updates emission-position state using additional global reads.
- Performs the next calculated lookup and output-byte store.

Until the explicit source assignment following block processing, those source reads use the incoming pointer. Staging must not be assumed to supply them.

When block progression is selected, progression increases by 16 **before** its termination predicate is evaluated. If termination is selected, the routine returns zero without acquiring another block. Any preceding output stores remain effective.

A termination decision at the next progression check does not imply that check immediately follows the initial store: intervening emission iterations are possible.

### Input acquisition and saved input

If progression continues, a 32-bit control-object read selects between:

- **Direct acquisition:** source bytes at progression- and position-dependent addresses undergo the modulo-256 reduction and calculated position-strided byte-table lookup; selected bytes are written to input scratch.
- **Dependency acquisition:** F-026d9bfbb983 receives the source address, progression plus a global-dependent adjustment, an opaque supplied value, and input-scratch address.

The dependency’s returned status is not visibly checked. Its second argument is not established as a conventional length or offset.

Immediately after acquisition completes, a particular 32-bit global is captured. This document calls its storage the **bias global** and this retained sample the **acquisition sample**. These are contract labels, not source identifiers.

The capture occurs **before** four saved-input word copies. Those copies read input scratch and write saved scratch in first-, second-, third-, then fourth-selected-word order. They are sequential copies, not a guaranteed simultaneous snapshot under overlap.

### Initial and repeated word processing

Four working words are formed from input-scratch words and context-record words. Record addressing uses the field at offset 244 and the 16-byte stride.

The arithmetic includes subtraction, multiplication by negative two, complement, OR, addition, and signed-presented shifts. Unknown global values prevent replacing these expressions with XOR identities.

Global sampling is mixed: individual operand expressions reread globals, while a mask and sign-derived value prepared before the first working-word store are retained for later lane calculations. Neither all operands nor all four words use one demonstrated global snapshot.

A context-derived predicate selects an additional word-transform section. When selected, the section:

- Extracts selected working bytes and reduces them modulo 256.
- Reads 32-bit entries from selector-dependent banks.
- Combines results into four accumulator words.
- Regenerates working words using context records.
- Repeats related transformations while a signed predicate permits.
- Decrements the context-record iteration state after each completed repeated iteration.
- Performs a final four-word context combination.

No fixed round count is established. Some table reads occur in an order different from conceptual lane grouping; left-to-right operand fetching is not guaranteed.

If this section is skipped, later processing still consumes accumulator storage. Its complete initialization on that path is **documented_only**.

### Ordered staging writes

The routine next performs sixteen ordered staging-byte stores. Each reads a selected working byte, reduces it by two modulo 256, performs a calculated substitution lookup, and stores:

\[
(111t+95)\bmod256,
\]

where \(t\) is the selected table byte. Signed versus unsigned interpretation of that byte does not change the final low eight bits.

Define contract labels P0 through P15 for the working-byte selector roles in their visible staging-read order. They do not assert numeric offsets, distinctness, or contiguous storage.

| Store | Working selector | Staging destination selector |
|---:|---|---|
| 1 | P0 | P0 |
| 2 | P1 | P5 |
| 3 | P2 | P10 |
| 4 | P3 | P15 |
| 5 | P4 | P4 |
| 6 | P5 | P9 |
| 7 | P6 | P14 |
| 8 | P7 | P3 |
| 9 | P8 | P8 |
| 10 | P9 | P13 |
| 11 | P10 | P2 |
| 12 | P11 | P7 |
| 13 | P12 | P12 |
| 14 | P13 | P1 |
| 15 | P14 | P6 |
| 16 | P15 | P11 |

Each later read follows the preceding store. If staging aliases working storage, tables, or globals, a store may affect later reads. The table therefore describes ordered accesses, not an unconditional permutation of an immutable sixteen-byte input.

Lookup expressions differ between groups. A single normalized lookup function is not established.

### Retained global samples across staging

The bias-global sampling schedule is behaviorally significant:

| Sampling point | Retained uses |
|---|---|
| After acquisition, before saved-input copies | Acquisition sample supplies bias operands in staging stores 2–6. |
| After store 6, before the working-byte read for store 7 | Second sample supplies bias operands in stores 8–12. |
| After store 12, before the working-byte read for store 13 | Third sample supplies bias operands in stores 14–16 and subsequent context mixing. |

Stores **1, 7, and 13** instead contain independent direct reads of the bias global and a separate lookup-adjustment global. In particular, capturing a sample just before stores 7 or 13 does not make their direct global reads interchangeable with that sample.

Stores 2–6 use an adjustment based on one minus the acquisition sample. Stores 8–12 use an adjustment incorporating the second sample’s signed-presented right shift by 30 bits. Stores 14–16 similarly use a shift-derived adjustment from the third sample. The second sample also contributes to a progression-related displacement prepared before store 9.

The acquisition sample survives the intervening saved-input copies and word processing. Those writes may alter global storage through aliasing without refreshing the sample. Likewise, stores within a staging group do not refresh its retained sample.

Exact ordering among repeated global references **inside one compound expression** is not independently established by the supplied representation. Their placement in separate expressions and the explicit capture boundaries above must nevertheless be preserved; unknown intra-expression ordering does not justify one stable global snapshot.

### Post-staging context and auxiliary incorporation

After store 16, accumulator/context mixing uses the **third sample**, not a newly sampled bias global.

Writing \(c\) for that retained 32-bit sample, the first three lane combinations use it and a mask:

\[
m=\mathop{\mathrm{NOT}}(c\ll1).
\]

Before the fourth lane, the bias operand becomes:

\[
\mathop{\mathrm{NOT}}\bigl((m\gg1)\mathbin{\mathrm{OR}}(m\ll31)\bigr),
\]

with logical right shift for this unsigned mask. The fourth combination also directly reads another global term. Thus neither the fourth lane nor the following selection predicate may be described as simply using a fresh bias-global value.

A predicate then selects either newly prepared auxiliary scratch or previously retained scratch.

Auxiliary preparation itself selects between:

- Position-dependent byte-table substitution of auxiliary source bytes.
- Grouped word-table processing, intermediate word accumulation, shifts, and byte extraction.

The grouped path masks a shift count to eight bits. This does not guarantee a count below 32. Target behavior for larger counts is **documented_only**.

Auxiliary processing can also overwrite arithmetic scratch used in emission-address preparation; preserving one immutable displacement across every auxiliary path is not established.

The selected auxiliary or retained words are incorporated into accumulators in four-lane order. An additional control condition may then call F-d2332752ccd0 with staging as both its first and third addresses.

After that call returns, or immediately if omitted, four saved-input words are copied into retained storage in selected-word order. These are fresh reads of saved scratch at that point; dependency or aliasing effects must not be presumed absent.

Finally, emission-position state is reset and the current emission-source pointer is explicitly assigned the staging address. This is the first visible assignment guaranteeing staging as that source. Subsequent emission still depends on later predicates and freshly read globals.

## Side effects

Explicit effects include:

- Calculated output-byte stores, including before any termination check.
- Sixteen ordered staging-byte stores per completed staging phase.
- Byte and word writes throughout scratch storage.
- Progression, iteration, address-preparation, and emission-source state changes.
- Two conditional dependency calls.

Writable storage is not established as disjoint from tables, context, control objects, or global storage. Own writes can therefore affect later direct reads while leaving previously captured values unchanged.

No explicit allocation, release, ownership transfer, rollback, exception conversion, partial-output count, or failure-status reporting is visible. This absence does not constrain dependency behavior.

Invalid memory or unsupported arithmetic conditions can occur after earlier writes. Transactional output and overlap safety are not promised.

## Dependencies

### F-026d9bfbb983

Called on one acquisition branch with:

1. Source address.
2. Progression-derived 32-bit value.
3. Opaque supplied argument.
4. Input-scratch address.

The caller subsequently consumes input scratch without a visible returned-status check. Produced extent, other touched memory, global mutations, ownership effects, and failure behavior are **documented_only**.

The acquisition sample is taken after this call returns when this branch is selected.

### F-d2332752ccd0

Conditionally called after staging and auxiliary/retained incorporation with:

1. Staging address.
2. Opaque supplied argument.
3. The same staging address.

The identical addresses establish this call site’s aliasing, not general arbitrary-overlap support. No return-value inspection is visible.

Transformation, extent, ownership, global preservation, and errors are **documented_only**. Subsequent retained copies and emission reset must use their actual post-call reads; preservation of earlier memory contents or global values is not assumed.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Immediate progression and return.** Given valid entry state, a post-emission predicate selecting progression immediately after the initial store, and a progression predicate selecting termination, exactly that one output store precedes the increment by 16 and zero return. No acquisition occurs.

2. **Delayed progression and return.** If the post-emission predicate instead selects further emission, additional output stores can precede the next progression check. Termination at that check does not remove those writes.

3. **Incoming emission source.** Before any completed block-processing phase, select two successive emission-preparation paths. Their source-byte reads use the incoming current-source pointer, not an assumed staging pointer. After the explicit assignment following block processing, such reads use staging.

4. **Byte reduction boundaries.** An observed byte reduction maps 0, 1, 2, and 255 to 254, 255, 0, and 253 respectively.

5. **Staging arithmetic.** Selected table bytes 0, 1, 2, and 255 produce stored bytes 95, 206, 61, and 240. Lookup-address selection remains separately conditional.

6. **Capture versus aliasing.** Suppose an allowed alias causes a store after acquisition to change the bias global. Staging stores 2–6 still use the acquisition sample for their retained bias operands. Direct global-reading expressions observe storage according to their actual read timing.

7. **Group refresh boundaries.** Suppose store 6 changes the bias global through aliasing. The second sample is captured afterward. If store 7 subsequently changes that global again, stores 8–12 retain the second sample rather than refreshing it. The corresponding boundary after store 12 governs stores 14–16.

8. **Post-staging retained bias.** If a late staging store changes the bias global, the following context combination still uses the third sample and its derived mask/bias where specified, not an implicit refresh.

9. **Ordered overlapping destinations.** If staging selectors coincide, later stores can overwrite earlier ones. If staging aliases working bytes or lookup storage, later lookup inputs may also change; immutable-input permutation behavior is not required.

10. **Optional dependency ordering.** When F-d2332752ccd0 is selected, its first and third addresses are identical. Saved-to-retained word copies follow its return, and the staging-source assignment follows those copies.

11. **No empty-input shortcut.** An external description of input as empty does not authorize entry-time return: the visible entry path stores an output byte first.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and incoming machine-state requirements.
- Global values, writable mappings, and exact intra-expression load scheduling.
- Exact lookup normalization, predicate meanings, emission count, block count, and round count.
- Selector values, distinctness, extents, alignment, and endianness.
- Signed-presented overflow, address overflow, and oversized-shift behavior.
- Scratch initialization on paths without visible producers.
- The unresolved operand entering repeated table addressing.
- Dependency implementations, ownership, lifetime effects, preservation, and failures.
- Application meaning of zero and termination guarantees.
- Algorithm identity and cryptographic properties.

Unsigned 32-bit arithmetic has modulo-\(2^{32}\) interpretation. Signed-presented arithmetic and address calculations must not silently be treated as unbounded mathematics or portable language semantics.

## Evidence

The supplied static representation supports the access widths, literal strides, explicit store sequence, conditional dependency placement, low-byte arithmetic, emission-source assignment point, and retained-global sampling boundaries described above.

No executable, caller implementation, global contents, dependency bodies, or runtime observations were supplied. Prior prose and reviewer feedback are not independent evidence.

No runtime tests have been performed.
