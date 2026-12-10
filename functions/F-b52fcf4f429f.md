<!-- Trusted provenance: F-b52fcf4f429f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b52fcf4f429f

## Purpose

F-b52fcf4f429f invokes an ordered sequence of indirect dependencies, derives numerical addresses from their results, performs mixed-width memory updates, and finishes with an unresolved indirect transfer.

**Established static evidence:** the interface represents three 32-bit inputs. Dependency results include 32-bit values and 64-bit values used in separate portions. Explicit indirect accesses establish 8-, 16-, and 32-bit memory operations. Assignments involving undeclared globals establish value relationships and ordering, but do not independently establish those globals’ storage widths.

**Inferred intent:** repeated offsets and cross-linked address publications suggest manipulation of structured state. No application-level purpose, valid object model, encoding, or success criterion is established.

This contract describes the supplied static representation. It does not establish that the numerical addresses are valid in any particular execution environment.

## Interface

### Explicit inputs and outputs

| Input | Represented width | Established use |
|---|---:|---|
| First input | 32 bits | No explicit use in the represented body |
| Second input | 32 bits | No explicit use in the represented body |
| Third input | Unsigned 32 bits | Logically shifted right three before use in dependency arguments |

Let **Q** denote the third input divided by eight, discarding the remainder. Its range is 0 through 0x1FFFFFFF.

The first two inputs have no explicit dataflow in the body. Dependencies might nevertheless observe incoming machine state; their interfaces are not sufficiently established to exclude that possibility.

No scalar result is established. Observable outputs consist of dependency interactions, memory reads and writes, global assignments, and the closing transfer. Normal return from the closing target remains **documented_only**.

### Implicit inputs and execution requirements

Implicit inputs include incoming return-link state, indirect targets, dependency results, secondary machine-result words, existing memory, undeclared globals, and the state selecting the final target.

Progress requires every preceding dependency to return and every preceding memory access to complete. No visible validation establishes address mapping, alignment, callability, storage extent, lifetime, or access permissions. Zero dependency results are not checked for failure or null-pointer meaning.

No ownership token, allocation size, release obligation, error-result convention, or recoverable-failure protocol is established.

### Width and arithmetic conventions

A **byte**, **halfword**, and **word** mean 8, 16, and 32 bits respectively for explicit indirect accesses. Explicit narrow stores retain the corresponding low bits. Explicit unsigned-byte reads produce values from 0 through 255.

A represented 64-bit result has low and high 32-bit portions. Logical shifts of the full result by 32, 34, 36, and 44 correspond to its high word shifted right by 0, 2, 4, and 12 respectively.

Arithmetic relationships below use a **conditional 32-bit bit-vector interpretation**: intermediate word values and numerical addresses retain their low 32 bits at each represented operation. This preserves intermediate truncation. It does not resolve signed overflow, signed address conversion, or implementation-dependent signed shifts.

For undeclared globals, conversion to a word does not establish a word-width source read. Likewise, a byte-valued assignment does not establish a byte-width destination write. Their original widths, signedness, extension, assignment conversion, and access footprints remain **documented_only**.

Endianness, alignment rules, and cross-boundary access behavior are unknown.

## Behavior

### Dependency interactions

The entry invocation, **F-U001**, targets incoming return-link state plus 0xFFE. Two more invocations occur before the first argument list involving Q. The third invocation produces a represented 64-bit value; the next receives its low word shifted left eight, its high word, and Q.

The intermediate invocation sequence, designated **F-U003**, subsequently consumes transformed dependency results, Q masked to 22 bits and shifted left eight, Q shifted right two or three, repeated arguments, explicit zeros, portions of 64-bit results, and secondary machine-result words.

Invocation order is observable. An invocation with no displayed arguments is not established to have no inputs or effects. An unused result does not make an invocation removable. Different sites need not identify different functions.

The complete individual intermediate interaction contract, concrete targets, ABI, and secondary-result conventions remain **documented_only**. Dependencies are not assumed to preserve globals, maintain storage validity, or refrain from allocating or releasing memory.

### Initial address relationships

The following labels describe captured values, not established objects:

| Label | Relationship |
|---|---|
| **M** | Retained dependency-produced word |
| **A** | M multiplied by 0x02000000 |
| **N** | Another result shifted left eight, masked with 0x7FFF, then logically shifted right six |
| **B** | Twice N |
| **C** | An earlier result’s low word shifted left twenty-five |
| **D** | Another retained result shifted left eight |
| **L**, **H** | Low and high words of the final 64-bit result before explicit memory accesses |

Under the conditional arithmetic interpretation, A and C are multiples of 0x02000000. N is a multiple of four from 0 through 508; B is a multiple of eight from 0 through 1016.

The initial explicit access sequence is:

| Order | Observable access |
|---:|---|
| 1 | Store word C at H + 0x14 |
| 2 | Store H’s low byte at C + 9 |
| 3 | Store word A at 256 × L + 0x54 |
| 4 | Store C’s low byte at C + 9 |
| 5 | Store zero word at A + 0x14 |
| 6 | Capture an unsigned byte from A + 5 |
| 7 | Store zero word at B + 0x14 |
| 8 | Store the captured byte, zero-extended to a word, at A + 0x34 |
| 9 | Capture word **Z** from A + 0x14 |
| 10 | Store zero word again at B + 0x14 |
| 11 | Perform two distinct byte stores of Z’s low byte at B + 0x15 |

Both C + 9 writes remain separate events. The second writes zero under the conditional arithmetic interpretation.

With stable ordinary memory, Z is zero. The intervening zero store cannot introduce nonzero bytes, even through numerical overlap, and A + 0x34 does not numerically overlap A + 0x14. No dependency invocation intervenes. Nonzero Z requires an additional condition such as external mutation, access side effects, or different numerical addresses sharing backing storage.

### Converted global and cross-linked publications

The global associated with address 0x05 is evaluated and converted to an unsigned word, **P**. P is not established to be a byte sample or restricted to 0–255. After capturing P, the global at 0x01 is assigned B’s low eight-bit representation; its destination footprint is unknown.

Explicit byte stores publish N’s low byte at P + 0x15 and D’s low byte at A + 0x11. Word D is then stored at Z + 0x54, followed by clearing the byte at A + 0x11. With stable ordinary memory, that word-D store targets 0x54.

Word **T** is captured from P + 0x54 before that location receives Z. Later T-derived behavior uses this capture, not a reload.

B + 0x34 receives word N. A word captured from A + 0x74 supplies base **AB**. AB + 0x54 receives M shifted left twenty-six. Two separate word reads from B + 0x74 supply a destination base and the value stored at that base + 0x54; their relative evaluation order is unresolved.

The subsequent publications preserve this order: word T at T + 0x24; T’s low byte at AB + 9; word D at AB + 0x54; word T again at T + 0x24; and T’s low byte again at AB + 9.

B + 0x14 receives M shifted left twenty-six. The global at 0x54 is assigned the represented word result of doubling T. Two word-T stores at B + 0x14 follow. The global assignment is not independently established as a four-byte store.

Let **X = 4 × T** and **Y = 8 × T**. Two byte stores publish X’s low byte at B + 0x15. The global at 0x15 is then assigned B’s low eight-bit representation.

X + 0x54 receives word D; B + 0x34 receives word X. A fresh word from B + 0x74, doubled, becomes **E**. X + 0x54 then receives word X.

X + 0x15 receives Y’s low byte, and T + 0x44 receives E. An unsigned-byte read from X + 5 selects a word at the sampled byte value + 0x74; that word becomes **J**. J + 0x44 receives E, followed by X’s low byte at X + 0x15.

The next ordering is significant:

| Order | Observable access |
|---:|---|
| 1 | Store J’s low byte at X + 0x0D |
| 2 | Store word X at X + 0x14 |
| 3 | Store word X at X + 0x54 |
| 4 | Capture a word from X + 0x64 as base **XB** |
| 5 | Store J’s low byte at XB + 0x0D |
| 6 | Store word XB at XB + 0x14 |

The word-X store at X + 0x54 in this sequence is distinct from both the earlier and later stores to that address. Intervening derived-address writes can alias its storage. It must not be omitted as redundant or moved past the X + 0x64 capture.

### Separate byte samples and constant writes

Word **F** is captured from X + 4. E + 9 receives J’s low byte, and E + 0x44 receives word Y.

The first unsigned-byte sample from F + 5 is then captured. Before the second sample:

- X + 9 receives E’s low byte.
- J + 0x44 receives the first sample, zero-extended to a word.
- X + 0x14 receives word Y.
- E + 0x15 receives F’s low byte.
- E + 0x44 receives word X.

The second sample is a fresh read and cannot be replaced with the first. Its immediate ordering is:

| Order | Observable access |
|---:|---|
| 1 | Capture the second unsigned-byte sample from F + 5 |
| 2 | Store Y’s low byte at X + 0x15 |
| 3 | Read word **S** from the captured sample value + 0x74 |
| 4 | Store F’s low byte at X + 0x15 |

The sampled address selector is captured before the Y-byte store, but S is read afterward. That store may overlap the word supplying S; moving the word read earlier can change all subsequent S-derived behavior.

Let **K = 2 × S**. After the four-access sequence, X + 0x54 receives word X, X + 9 receives K’s low byte, and X + 0x14 receives word Y.

The following explicit constant writes then occur in order:

| Destination | Width | Value |
|---|---:|---:|
| 4 × S | 8 bits | 0x3A |
| 8 × S | 16 bits | 0x003A |
| 4 × S + 0x20 | 32 bits | 0x0000003A |

Let **R = X − 0x96** and **U = 4 × R**. U + 0x20 successively receives word 0x20, word 0x2F, an unsigned-byte sample from U + 4 zero-extended to a word, and word 0x20 again.

### Repeated publication

A separately stored global is evaluated into represented signed word **G**. Only afterward is the global at 0x60 assigned 0x20. Neither global’s original access width is supplied. G remains captured.

Initial publication has this word-byte-byte-word order:

1. Word 4 × S at Y + 0x54.
2. U’s low byte at G + 0x19.
3. G’s low byte at U + 0x11.
4. Word Y at G + 0x34.

Subsequent represented repetitions preserve that order, substituting 8 × R for Y in the first destination base and final stored word. G is not visibly reloaded.

These are repeated accesses to arithmetic destinations, not established traversal of distinct elements. Exact repetition multiplicity remains **documented_only** in this contract. Repeated accesses cannot be collapsed into a final-state description.

### Closing captures and global evaluations

After publication, the global at 0xA9 is evaluated into word **W**. Word **V** is captured from 4 × S + 0x74. The global at 0x3A is then assigned a character-arithmetic expression: R is converted to a character value, multiplied by eight, and increased by 0x30.

Character signedness, promotion, and destination conversion remain unresolved. Under the conditional arithmetic interpretation, the expression’s low eight bits match 8 × R + 0x30; neither an eight-bit destination nor that full unsigned result is established.

Word **QK** is saved from K + 0x14, followed by word **QU** from U + 4. Explicit stores then publish U’s low byte at K + 0x0D, byte 0x6C at U + 8, G’s low byte at U + 0x0D and U + 9, and word K at K + 0x54.

The global at 0x67 is assigned W’s low eight-bit representation. Its actual storage width remains unknown.

Word **QC** is captured from K + 0x44. The first subsequent evaluation of global 0x67 supplies an assignment to global 0x21, without an established byte narrowing or destination width.

QC’s low byte is stored at U + 0x10, and word QC at G + 0x54. A signed-right-shift expression based on QC supplies a byte at K + 1; the shift count is U’s low eight bits. Negative operands and counts of 32 or greater have unresolved semantics. G + 0x54 subsequently receives word U.

Closing publication preserves this order:

1. Capture the word at U + 0x40.
2. Store saved QU at G + 0x74.
3. Store the captured U + 0x40 word at U + 0x10.
4. Store word K at G + 0x44.
5. Evaluate global 0x67 a second time and store its converted low byte at U + 9.

The word destinations in steps 2 and 3 are not established as disjoint.

K + 9 next receives U’s low byte; U + 0x44 receives W; and word **HC** is captured from U + 0x54. Only then is global 0x67 evaluated a third time for another explicit byte store at U + 9.

The three global evaluations need not agree. Derived stores may affect the global’s storage without external mutation. Unknown global footprints prevent unconditional byte-level alias analysis.

### Remaining updates and final transfer

HC + 0x0D receives V’s low byte. K + 0x54 receives saved QK. Word **QT** is captured from U + 0x14, then K + 0x11 receives V’s low byte.

U + 9 receives HC’s low byte, and U + 0x44 receives word HC. Neither earlier 0x67-derived byte is guaranteed to remain at U + 9.

Word **LB** is captured from K + 4. Twice LB receives halfword 0x0065. Word **TB** is captured from LB + 0x64. HC + 0x11 receives QT’s low byte, followed by word decimal 100 at HC + 0x54.

The final explicit accesses preserve this order:

1. Capture the word at LB + 0x74.
2. Capture destination base **DB** from K + 0x64.
3. Store LB’s low byte at K + 9.
4. Store word TB at DB + 0x54.
5. Store word DB at twice TB.

DB remains captured even if the byte store changes the storage from which it was obtained.

The closing dependency, **F-U002**, receives four represented words: 0x72, TB, saved QK, and the captured LB + 0x74 word. No success result or normal-return guarantee is established.

## Side effects

The operation is neither visibly pure nor transactional. No rollback, retry, diagnostic, restoration, or failure cleanup is represented.

Fixed-address globals participate at 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, and 0xA9. Their undeclared footprints may overlap derived-address accesses.

Repeated offsets establish no object boundaries or ownership. No allocation or release is confidently identifiable. Unknown dependencies may change globals, allocate, release, or invalidate storage.

Atomicity, synchronization, reentrancy, thread safety, device-memory behavior, and handling of invalid accesses remain **documented_only**.

## Dependencies

The following opaque IDs are contract-local references, not verified target identities.

| ID | Established interaction | Unresolved properties |
|---|---|---|
| **F-U001** | Entry invocation through return-link state plus 0xFFE | ABI, hidden inputs, effects, termination |
| **F-U003** | Ordered intermediate invocation set | Individual targets, complete argument/result contract, secondary results, memory effects |
| **F-U002** | Closing transfer with four specified words | Target, purpose, effects, return convention |

F-U003 denotes multiple interactions, not one established function. No dependency is assumed to preserve globals or to own or release memory.

## Acceptance examples

These are conditional static examples, not executed tests. Arithmetic examples assume the conditional 32-bit interpretation and completion of relevant accesses.

1. **Input reduction.** Third inputs 0–7 yield Q = 0; input 8 yields Q = 1. Input 0xFFFFFFFF yields Q = 0x1FFFFFFF and masked-and-shifted argument 0x3FFFFF00. Equal Q values do not establish whole-operation equivalence.

2. **Global conversion is not necessarily byte sampling.** An independently established unsigned 16-bit global at 0x05 containing 0x1234 yields P = 0x1234. A signed eight-bit value of −1 instead converts to P = 0xFFFFFFFF. The supplied representation establishes neither declaration.

3. **Ordinary zero capture.** With stable ordinary memory, Z is zero even if B + 0x14 overlaps A + 0x14. The subsequent word-D store therefore targets 0x54.

4. **Required intervening word-X publication.** If X = 0x80 and J = 0x90, J + 0x44 and X + 0x54 both equal 0xD4. A preceding word-E write there does not eliminate the later word-X publication. Before capturing X + 0x64, the required sequence writes X at X + 0x14 and then X at 0xD4.

5. **Second-sample ordering changes S.** Suppose X = 0x80, the second F + 5 sample is 0x21, and ordinary little-endian memory at 0x95 initially holds word 0x11223344 immediately before the Y-byte store. Then Y = 0x100, and X + 0x15 equals 0x21 + 0x74, both 0x95. The byte store changes the word before S is read, yielding S = 0x11223300. Reading S first would incorrectly capture 0x11223344.

6. **Publication snapshot.** If G’s source storage overlaps the global assignment at 0x60, G is nevertheless captured first. Reloading afterward can change behavior.

7. **Aliased closing publication.** If U = 0x108 and G = 0xA4, G + 0x74 and U + 0x10 both equal 0x118. Saved QU is written before the captured U + 0x40 word.

8. **Distinct global evaluations.** With independently established unsigned-byte storage at 0x67, little-endian ordinary memory, G = 0x23, K = 0x5E, and U = 8, the word-K store at G + 0x44 can make the second sample 0x5E. The subsequent byte store at K + 9 can make the third sample 8, conditional on no other intervening modification.

9. **Final widths and overlap.** The 0x0065 store affects two bytes; the decimal-100 store affects four. If K + 9 equals DB + 0x54, the final LB-byte publication occurs before the word-TB publication. F-U002 receives saved captures, not later reloads.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid inputs, and success criteria.
- Completeness and accuracy of represented control flow.
- Concrete dependency identities, ABIs, hidden inputs, and secondary results.
- Undeclared globals’ widths, signedness, conversions, and footprints.
- Signed overflow, character arithmetic, signed address conversion, and variable shifts.
- Endianness, alignment, mapping, backing-storage aliasing, and access effects.
- Storage boundaries, ownership, and lifetime.
- Exact repeated-publication multiplicity.
- Final-target return behavior.

These unknowns do not permit collapsing distinct evaluations, omitting intervening publications, reordering potentially overlapping accesses, or inventing safe object boundaries.

## Evidence

The supplied static representation is the evidence for this contract. Prior prose, comments, and reviewer feedback are not independent evidence.

Explicit access types establish indirect-access widths. Conversion destinations establish captured-value widths, not undeclared global storage widths.

The represented ordering establishes the word-X publication at X + 0x54 immediately after X + 0x14 and before the X + 0x64 capture. It separately establishes the second F + 5 sample, the Y-byte publication, the word-S read, and the F-byte publication in that order.

The representation also supports separate global evaluations, captured-value reuse, QU publication before the U + 0x10 overwrite, and the final K + 9 byte store before the DB + 0x54 word store.

Structured-state intent is **[INFERENCE]**. Global declarations, dependency bodies, architecture specifications, and runtime traces were not supplied. No runtime tests have been performed.
