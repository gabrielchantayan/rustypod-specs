<!-- Trusted provenance: F-bdfb8e3154ef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bdfb8e3154ef

## Purpose

F-bdfb8e3154ef accepts one signed 32-bit integer, makes an ordered sequence of unresolved indirect invocations, updates memory through call-derived and memory-derived addresses, and makes a final indirect invocation with four visible arguments.

**Established static evidence:** behavior depends on implicit execution state, represented call results, secondary result channels, and mutable storage. The function separates portions of 64-bit results, performs overlapping accesses, retains selected observations across later writes, and publishes address-like values.

**[INFERENCE] Intent:** the memory effects resemble packed-state manipulation and address publication. No application-level purpose, object model, or data-structure invariant is established.

This is a **documented_only**, static behavioral contract. It does not establish runtime reachability, memory safety, or successful completion. No runtime tests have been performed.

## Interface

### Inputs and completion

| Item | Contract |
|---|---|
| Explicit input | One signed 32-bit integer. |
| Direct input use | Two early four-argument invocations receive the input shifted left by 26 positions. |
| Explicit output | No return value is declared. |
| Validation | No explicit input validation or rejection result is represented. |
| Normal completion | A return follows the final indirect invocation if it returns normally. |

There is no explicit buffer, length, allocation interface, output pointer, or ownership token.

Implicit inputs include incoming continuation-related state, unresolved secondary result channels, call results, and storage contents. A later observation associated with fixed storage at **0x087FBBBC** is received as a signed 32-bit value and retained as an address base. This receiving width does **not** establish the storage observation’s original width.

The explicit integer alone does not determine the execution trace.

### Widths, conversions, and layout

For explicitly width-qualified computed accesses:

- A **byte** means 8 bits.
- A **halfword** means 16 bits.
- A **word** means 32 bits.
- Explicit byte destinations retain the low eight bits of supplied values.
- Explicit unsigned byte observations widened to words produce values from 0 through 255.

Offsets are byte offsets. A computed byte destination at offset 0x15 overlaps a computed word beginning at offset 0x14 when they share a base. No record size or allocation boundary follows from recurring offsets.

**Symbolic fixed-storage accesses require different treatment.** Their declarations are absent. A narrowed right-hand side, literal, symbol spelling, or 32-bit receiving value does not certify the original storage access width.

| Fixed-storage location | Established value relationship; original access width unknown |
|---|---|
| 0x05 | Observed value is explicitly converted to unsigned 32 bits and retained as an address base. |
| 0x01 | Assigned an explicitly one-byte-narrowed computed address value. |
| 0x15 | Assigned an explicitly one-byte-narrowed computed base. |
| 0x54 | Assigned a 32-bit expression formed by shifting a retained root left once. |
| 0x60 | Assigned constant 0x20 after global sampling. |
| 0x3A | Assigned an expression formed from a one-byte conversion of the adjusted root, multiplication by eight, and addition of 0x30. |
| 0xA9 | Observed value is received and retained in a 32-bit container. |
| 0x087FBBBC | Observed value is received and retained as signed 32 bits. |
| 0x67 | Assigned the explicitly narrowed low byte of the retained 0xA9-derived value; subsequently evaluated separately at three source occurrences. |
| 0x21 | Assigned from a separate evaluation of the symbol associated with 0x67. Neither access width is established. |

For these symbolic operations, original widths, signedness, extension behavior, and destination assignment conversions remain **documented_only unknowns**. In particular, the assignment at 0x3A is not certified as a byte store, and the transfer from 0x67 to 0x21 is not certified as a byte read or byte write.

Endianness, alignment requirements, atomicity, and device-memory semantics are unknown. Computed accesses may overlap fixed storage.

### Preconditions

Normal completion requires every reached indirect target to be callable and to return where later execution needs its return. Every reached memory access must support its actual width and permissions, including the unresolved widths of symbolic storage.

These are environmental prerequisites, not validations performed by the function. They include low addresses, potentially unaligned computed words, byte-selected bases, and scaled call-derived addresses.

## Behavior

### Invocation phase and arithmetic

Execution begins with a long straight-line sequence of indirect invocations. No local conditional branch, loop, or early return is represented.

The first target depends on incoming continuation-related state. Later target constructions generally use continuation-related addresses displaced by 0xFFE. Target identities and complete signatures are unresolved. Visible argument counts range from zero through four; absence of visible arguments does not imply absence of ambient inputs.

The invocation trace distinguishes:

- Low and high 32-bit portions of represented 64-bit results.
- Older results retained across intervening invocations.
- Repeated values occupying separate argument positions.
- Literal zeros and arithmetically derived zeros.
- Secondary result channels whose values and preservation rules are unknown.

Invocations with unused results remain invocation events. Input influence can continue through callee results or shared state after its two direct argument uses.

Arithmetic includes masks, scaling, shifts, addition, subtraction, and narrowing. Most address-like values are represented in 32 bits. Some extractions shift a 64-bit container before narrowing; those are not oversized shifts of a 32-bit operand.

Under a **conditional 32-bit bit-vector interpretation**:

- Input shifted left by 26 depends only on its low six bits.
- Left shift by eight followed by unsigned right shift by eight retains the original low 24 bits.
- Successive left shifts can discard every original bit.
- Scaling and offset arithmetic retain the low 32 result bits.

These deductions do not establish validity of negative signed left shifts, signed overflow, or overflowing signed multiplication. Masks cannot generally be moved across shifts without changing behavior.

A tail byte publication uses a signed right shift of a loaded word. Its count is the low eight bits of the publication base, with no explicit restriction to 0–31. Larger-count behavior remains **documented_only**; processor-specific masking is not assumed.

### Initial memory publication and readback

The last represented 64-bit call result before direct updates contributes both halves independently. Its high portion selects a word destination at offset 0x14 and supplies the value narrowed into a computed byte destination at offset 0x09. A word publication through the low portion scaled by 256 occurs between two writes to that byte destination.

A separate scaled region receives an offset-0x14 word clear. An explicit unsigned byte observation at its offset 0x05 is retained. Another computed word is cleared before that byte is published, zero-extended, at the scaled region’s offset 0x34.

The first cleared word is then observed. Its value must not be replaced with zero solely because of the clear: intervening accesses can alias it. Another clear precedes two consecutive writes of the retained readback’s low byte to one computed offset-0x15 destination.

Next, symbolic storage at **0x05** is observed and explicitly converted to unsigned 32 bits. This is not the preceding explicit byte observation. Its converted value is not certified to be at most 255.

Afterward, symbolic storage at **0x01** is assigned a one-byte-narrowed computed value. That narrowing does not establish the assignment’s storage width.

The converted 0x05-derived base selects subsequent computed offset-0x15 and offset-0x54 accesses. A word at its offset 0x54 is captured before replacement; this old word becomes the **retained root**.

### Traversal and overlapping updates

Subsequent destinations depend on computed word observations at offsets including 0x54, 0x74, 0x64, and 0x04. Effects include:

- Self-address word stores and repeated offset-0x24 self-publication.
- Word replacements at offset 0x54.
- Byte publications at offsets 0x09, 0x0D, 0x11, and 0x15.
- Scaled word publications at offsets 0x14, 0x34, and 0x44.
- A symbolic assignment at **0x54** of twice the retained root.
- A symbolic assignment at **0x15** of a one-byte-narrowed computed base.

The last two are not certified word and byte stores, respectively.

One self-publication expression contains two represented offset-0x74 word observations. Their equality and intra-expression evaluation order are not independently established.

Other traversals explicitly observe unsigned bytes at computed offset 0x05, then use those zero-extended values as bases for offset-0x74 word observations. Two such byte observations have intervening mutations and need not agree.

No linked-list, ownership, reference-counting, or object-validity invariant is established.

### Retained address relationships and constants

The following descriptive roles identify values, not object types:

| Role | Relationship |
|---|---|
| Retained root | Old computed offset-0x54 word captured before replacement. |
| Adjusted root | Four times the retained root, minus 0x96. |
| Publication base | Four times the adjusted root. |
| Selected word | Later offset-0x74 word selected through an explicitly observed unsigned byte. |
| Traversal base | Twice the selected word. |
| Transfer base | Four times the selected word. |
| Global-selected base | Signed 32-bit value received from the later symbolic observation at 0x087FBBBC. |

All scaling retains the arithmetic qualifications above.

Before global sampling, constant **0x3A** is published through three explicitly qualified computed destinations: a byte at four times the selected word, a halfword at eight times that word, and a word at transfer-base offset 0x20. These accesses are distinct from the later symbolic assignment at fixed storage 0x3A.

Publication-base offset **0x20** receives four word writes, in order: 0x20, 0x2F, a zero-extended byte observed at publication-base offset 0x04 after those first two writes, and 0x20 again.

Only after all four writes is symbolic storage at **0x087FBBBC** sampled. Its value is received as signed 32 bits and retained. Only after this observation is symbolic storage at **0x60** assigned 0x20.

Neither symbolic operation has a certified access width. Their ordering and retained-value relationship are established. Earlier computed writes can alias global storage, so the retained base is not an entry-time snapshot.

### Repeated publication region

Each represented group contains four explicitly qualified computed writes, ordered as follows:

1. A word publication of the transfer base through a scaled root-relative destination at offset 0x54.
2. The publication base’s low byte at global-selected-base offset 0x19.
3. The global-selected base’s low byte at publication-base offset 0x11.
4. A scaled root-derived word at global-selected-base offset 0x34.

The first group uses **eight times the retained root** for both the first destination’s base and the final word value. Later groups instead use **eight times the adjusted root** for both relationships.

The global-selected base remains the retained 32-bit value even if later writes overwrite its original storage. Later groups show no address advancement. Repeated writes are distinct represented events, not merely a description of final contents.

Exact repetition cardinality remains **documented_only** in this contract.

### Tail sampling and symbolic transfers

After the repeated region, symbolic storage at **0xA9** is observed into a retained 32-bit value. A computed word observation at transfer-base offset 0x74 follows, supplying a retained continuation-related value.

Only afterward does the symbolic assignment at **0x3A** occur. Its expression uses a one-byte conversion of the adjusted root, multiplied by eight, plus 0x30. Original storage width and final assignment conversion are unknown; the expression’s low eight bits are those of eight times the adjusted root plus 0x30.

Words from traversal-base offset 0x14 and publication-base offset 0x04 are retained. Computed byte publications then place the publication base’s low byte at traversal-base offset 0x0D, 0x6C at publication-base offset 0x08, and the global-selected base’s low byte at publication-base offsets 0x0D and 0x09. Traversal-base offset 0x54 receives the traversal base as a word.

Symbolic storage at **0x67** is assigned the explicitly narrowed low byte of the retained 0xA9-derived value. A computed word observation at traversal-base offset **0x44** follows. Only after that observation is a separate evaluation of symbolic storage at 0x67 assigned to symbolic storage at **0x21**.

The 0x67 assignment width, subsequent source observation width, and 0x21 assignment width are all unknown. The transfer cannot be specified as an eight-bit copy or substituted with the retained 0xA9-derived value.

The computed offset-0x44 word supplies a byte at publication-base offset 0x10, a word at global-selected-base offset 0x54, and the signed variable-count shift published as a byte at traversal-base offset 0x01. Global-selected-base offset 0x54 is then replaced by the publication base.

A word observed at publication-base offset 0x40 subsequently replaces the word at publication-base offset 0x10. Before replacement, global-selected-base offset 0x74 receives the retained publication-base offset-0x04 word. Global-selected-base offset 0x44 then receives the traversal base.

Two further, separately evaluated occurrences of symbolic storage at **0x67** each supply an **explicit byte destination** at publication-base offset 0x09. Only destination narrowing is certified; neither source occurrence is certified as a byte observation.

Between these two publications, traversal-base offset 0x09 receives the publication base’s low byte, publication-base offset 0x44 receives the retained 32-bit 0xA9-derived value, and publication-base offset 0x54 is observed as a word. The second symbolic evaluation supplies its own publication after that word observation.

### Final state consumption and dispatch

The publication-base offset-0x54 word selects a further region. Its offset 0x0D receives the retained continuation-related value’s low byte. Traversal-base offset 0x54 is restored from the tail’s retained offset-0x14 word.

A separate publication-base offset-0x14 word is retained. The continuation-related low byte is published at traversal-base offset 0x11. The further region’s address supplies a byte replacement at publication-base offset 0x09 and a word replacement at offset 0x44.

A word at traversal-base offset 0x04 selects the final traversal region. Constant **0x65** is stored as an explicitly qualified halfword at twice that loaded value. The final region’s offset-0x64 word is retained.

The earlier publication-base offset-0x14 observation supplies a byte at the further region’s offset 0x11. That region’s offset-0x54 word receives decimal **100**.

The final region’s offset-0x74 word is observed before a separate traversal-base offset-0x64 word. Subsequent publications place:

- The final region’s low byte at traversal-base offset 0x09.
- Its retained offset-0x64 word at offset 0x54 through the separately loaded destination.
- That destination as a word at twice the retained offset-0x64 value.

Final dispatch receives, in order:

1. Constant **0x72**.
2. The retained final-region offset-0x64 word.
3. The tail’s retained traversal-base offset-0x14 word.
4. The retained final-region offset-0x74 word.

No status check or recovery branch follows.

## Side effects

Effects include indirect invocations, unknown callee effects, computed memory observations and publications, and symbolic storage observations and assignments.

Explicit computed access widths remain established independently of missing global declarations. Symbolic accesses at **0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, 0xA9, and 0x087FBBBC** have unresolved original widths.

No direct allocation or release is identifiable. Unknown callees may allocate, release, retain arguments, or mutate globals; none of those behaviors is assumed. No ownership transfer, borrowing discipline, or lifetime guarantee is established.

No locking, atomicity, reentrancy, or thread-safety guarantee is supported. No explicit error result, retry, rollback, or exception translation is represented. Failure may leave preceding effects intact.

## Dependencies

The only supplied opaque function identity is **F-bdfb8e3154ef**, identifying this function. No authoritative opaque IDs identify its indirect targets.

The invocation-phase targets and final target remain **documented_only unresolved dependencies**. Similar call shapes do not establish identical targets or recursion.

Unknown callees are not assumed to preserve globals, preserve secondary result channels, own memory, or release memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Input-derived arguments

Under 32-bit bit-vector shifts, inputs 1 and 65 both supply **0x04000000** at each explicit-input-derived argument position. This establishes argument equivalence, not whole-execution equivalence.

### Explicit byte versus symbolic observation

If an explicit computed unsigned-byte observation yields **0xFE**, its widened word publication is **254**, not −2.

If the symbolic 0x05 observation’s unsigned 32-bit conversion instead yields **0x1234**, later address-base use retains 0x1234. Whether that value is possible depends on the missing declaration and access semantics.

### Sampling order without width assumptions

All four publication-base offset-0x20 word writes precede the symbolic 0x087FBBBC observation. The symbolic 0x60 assignment follows it.

If the received global-selected value is G, later groups use G even if its original storage changes. Reobserving the symbol for every group is not equivalent under that condition.

### Separate 0x67 evaluations

If the two later symbolic evaluations yield values whose low bytes are 0x12 and 0x34, their explicit publication-base offset-0x09 byte destinations receive 0x12 and 0x34.

This criterion does not require byte-width source observations. Nor does it establish the width or stored result of the earlier symbolic transfer to 0x21.

### Narrowed value does not certify storage width

Assigning a one-byte-narrowed value to symbolic storage at 0x01, 0x15, or 0x67 does not justify accepting an implementation merely because it writes one byte. Original storage widths remain unresolved.

### Aliasing and interrupted execution

A computed byte publication overlapping a previously cleared word must affect a later word observation according to the target memory model. Substitution of the earlier clear value is unjustified.

If execution faults before final dispatch, rollback is not promised. If final dispatch does not return, normal return is not promised.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid input domain, and runtime reachability.
- Accuracy of represented control flow and call boundaries.
- Indirect-target identities, complete signatures, and secondary result conventions.
- Callee effects on memory, globals, ownership, and lifetimes.
- Original widths, signedness, extensions, and assignment conversions for every listed symbolic fixed-storage access.
- Whether separate symbolic evaluations correspond to distinct physical reads under the eventual execution model.
- Signed overflow, signed-shift behavior, and oversized shift counts.
- Endianness, alignment, atomicity, device semantics, and memory validity.
- Object boundaries and allocation, release, or retention rules.
- Exact repeated-publication cardinality certified by this contract.
- Intra-expression observation order where not independently established.
- Final-target behavior and unstated success or failure conventions.

Missing widths do not erase established expression conversions, sampling placement, separate source evaluations, or retained-value dependencies.

## Evidence

The supplied static representation supports the explicit interface, ordered invocation phase, explicitly qualified computed access widths, arithmetic relationships, retained observations, publication pattern, tail ordering, and final argument provenance.

For symbolic fixed storage, it supports the described observations, assignments, expression narrowings, and receiving conversions—not original storage widths. In particular, one-byte right-hand-side conversions do not prove byte stores; 32-bit receivers do not prove word reads; and the symbolic 0x67-to-0x21 transfer proves neither access width.

No implementation access beyond the supplied representation, runtime execution, smoke run, or tests was performed. Acceptance examples are deductions under their stated conditions. No independently verified provenance is asserted.
