<!-- Trusted provenance: F-73bb7fdbe3cd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-73bb7fdbe3cd

## Purpose

F-73bb7fdbe3cd accepts one opaque 32-bit argument, forwards it unchanged to an indirect dependency, performs a long dependency-driven sequence, mutates memory through absolute and computed addresses, and finishes with a four-argument indirect invocation.

No domain-level purpose is established. Constants resembling characters, repeated offsets, and scaled addresses do not establish formatting, object construction, traversal, or a device protocol.

This contract separates:

- **Established static evidence:** interactions, widths, ordering, and value provenance represented in the supplied material.
- **[INFERENCE]:** consequences requiring an explicit arithmetic or memory-model assumption.
- **documented_only:** behavior not resolved or fully enumerated here.

No runtime tests have been performed. Access order and retained snapshots are part of the behavior; final memory contents alone are insufficient.

## Interface

### Argument, result, and completion

| Item | Contract |
|---|---|
| Explicit input | One 32-bit quantity. Signedness, pointer interpretation, and valid-value restrictions are not established. |
| First interaction | An indirect invocation receives the input’s unchanged 32-bit pattern. |
| Direct input access | The visible body does not directly dereference the explicit argument. |
| Result | No explicit return value is represented. |
| Completion | A normal return follows the final invocation if that invocation returns normally and preceding execution completes. |
| Error interface | No explicit error status, validation failure, exception object, or alternate error return is represented. |

The absence of direct dereferencing does not establish argument safety. The first dependency may interpret the argument as an address or otherwise impose undocumented requirements.

### Implicit inputs

Execution also depends on target-selection context, indirect dependency results, secondary result channels, existing memory, and these separately captured inputs:

| Contract label | Location and width | Capture and use |
|---|---|---|
| **Low-address input** | Absolute 0x05; native access width unresolved | Converted to an unsigned 32-bit value after the first pair of byte stores at Small base plus 0x15. Read before the absolute byte write at 0x01. |
| **Repetition input** | Absolute 0x087fbbbc; represented as 32 bits | Captured after the constant-write region and before the word write at absolute 0x60. Retained as Repetition base. |
| **Late global word** | Four-byte read at absolute 0xa9 | Captured after the repeated mutations; reused later without an implicit reread. |
| **Reloaded global byte** | Byte at absolute 0x67 | Written from the Late global word, then read at three separate later points. |

These labels do not establish independent objects or nonaliasing storage. Conversely, numerical address overlap must respect the arithmetic relationships described below.

### Preconditions

No visible validation establishes safety. Successful execution requires compatible executable targets, supported calling conventions, and valid permissions and alignment for every executed access.

Computed addresses include scaled dependency results, loaded words, and zero-extended bytes. Low absolute addresses must also support their represented accesses. A non-null explicit argument does not satisfy these requirements.

## Behavior

### Dependency-driven phase

Before the first explicit data-memory store, the representation contains an extensive straight-line sequence of indirect invocations. Each invocation has between zero and four explicitly represented arguments. Results may be discarded, retained across intervening calls, split into halves, masked, shifted, or reused.

The sequence includes:

- Represented 64-bit results split into low and high 32-bit portions.
- Primary and secondary result channels.
- Low-bit masks and both left and logical right shifts.
- Arguments explicitly equal to zero, including transformed values previously initialized to zero.
- Reuse of earlier results after additional invocations.

No visible conditional branch checks dependency results for failure. No visible loop controls this invocation sequence.

Invocation order remains significant even when results are discarded. Dependencies are not assumed to preserve globals, memory, ownership, or other execution state. Empty explicit argument lists do not establish an absence of implicit inputs.

The complete intermediate invocation and argument ledger is **documented_only**; this contract does not substitute an invented algorithm for that sequence.

### Widths and arithmetic model

Byte, halfword, word, and represented wide values have widths of 8, 16, 32, and 64 bits respectively. Byte stores retain the low eight source bits. Halfword and word stores occupy two and four bytes. Explicit unsigned byte loads widened to words are zero-extended.

High-half extraction from a represented 64-bit result selects bits 32–63. Logical right shifts introduce zeros. Mask placement matters: masking before a shift is not generally equivalent to masking afterward.

**[INFERENCE]** Under 32-bit bit-vector arithmetic, additions, subtractions, multiplications, and left shifts retain their low 32 bits. Under that model:

- Left eight followed by logical right eight discards the original upper byte.
- Two successive left shifts by 28 yield zero.
- Left 30 followed by left seven yields zero.
- A represented 64-bit result shifted right by 34, 36, or 44 and retained in 32 bits equals its high half shifted logically right by 2, 4, or 12.
- Explicitly initialized zeros remain zero through shifts until reassigned.

These consequences do not independently establish original signed-overflow rules, address wrapping, or instruction-level semantics.

A late byte store uses a signed right-shift expression with a count taken from Constant base’s low byte. Negative-operand treatment and counts of 32 or greater remain **documented_only**. No modulo-count interpretation is imposed.

### Bases and opening memory effects

The last invocation before explicit data-memory stores supplies a represented 64-bit result. Its halves are **Final low** and **Final high**.

Earlier results provide:

| Label | Arithmetic provenance |
|---|---|
| **High-scale base** | An earlier result multiplied by \(2^{25}\) |
| **Shifted base** | A separate result shifted left by 25 |
| **Small base** | Twice a selector formed by shifting another result left eight, retaining its low 15 bits, then shifting logically right six |

**[INFERENCE]** Under the bit-vector model, High-scale base and Shifted base are multiples of \(2^{25}\). The selector ranges from 0 to 508 in multiples of four; Small base ranges from 0 to 1016 in multiples of eight.

The opening memory effects preserve these ordering relationships:

- A word store at Final high plus 0x14 precedes a byte store at Shifted base plus 9.
- A word store at 256 times Final low plus 0x54 precedes a second byte store at Shifted base plus 9.
- Those byte stores respectively use Final high’s low byte and Shifted base’s low byte.
- High-scale base plus 0x14 is cleared before a byte is read at High-scale base plus 5.
- Small base plus 0x14 is cleared before that byte is written, zero-extended, as a word at High-scale base plus 0x34.
- A subsequent word read at High-scale base plus 0x14 follows those stores.
- Another clear at Small base plus 0x14 precedes two byte stores at Small base plus 0x15, both using the low byte of that saved word.

Under the bit-vector model, the second store at Shifted base plus 9 writes zero. It does not erase the first store as an observable event.

The Low-address input is then captured. Only afterward is Small base’s low byte written to absolute 0x01. The captured input selects later accesses at offsets 0x15 and 0x54.

The word at that input-derived offset-0x54 location is read before being overwritten. Its saved value is **Seed**. Subsequent Seed-derived calculations use the retained word, not a reread of the overwritten location.

### Computed memory relationships

The intermediate memory region follows loaded words into further addresses. Some word reads at offset 0x74 use a zero-extended byte as their address base. Repeated byte reads remain distinct events.

Represented relative offsets include:

| Access width | Offsets |
|---|---|
| Byte | 0x01, 0x05, 0x08, 0x09, 0x0d, 0x10, 0x11, 0x15, 0x19 |
| Word | 0x04, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74 |
| Halfword | Selected scaled destinations without an established object layout |

These are address relationships, not validated structure fields. No bounds or object-lifetime checks are represented. Some loaded values are stored through addresses derived from themselves.

A later region stores 0x3a as a byte at four times a saved word, as a halfword at eight times that word, and as a word at four times that word plus 0x20.

For the remaining behavior:

- **Adjusted scale** is four times Seed minus 0x96.
- **Constant base** is four times Adjusted scale.
- **Payload base** is four times the saved word obtained through the later byte-derived offset-0x74 chain.
- **Working base** is twice that same saved word.

At Constant base plus 0x20, successive word stores contain 0x20, 0x2f, a zero-extended byte read at Constant base plus 4, and 0x20 again. The intervening byte read must not be eliminated merely because a later store replaces its result.

### Repeated mutation region

Repetition base is captured from the Repetition input before absolute 0x60 receives word 0x20.

The region repeatedly performs an ordered group of mutations:

- Store Payload base as a word at a scaled destination plus 0x54.
- Store Constant base’s low byte at Repetition base plus 0x19.
- Store Repetition base’s low byte at Constant base plus 0x11.
- Store the scaled value as a word at Repetition base plus 0x34.

The initial group uses eight times Seed for the scaled value and destination base. Subsequent groups use eight times Adjusted scale. Their destinations do not visibly advance.

This is repeated fixed-destination mutation, not established traversal. Repetition base remains the captured value even if subsequent stores alter its original storage. Exact multiplicity is not enumerated here and remains **documented_only**.

### Late captures and preparation

After the repeated region, capture order is significant:

1. The Late global word is read at absolute 0xa9.
2. A word at Payload base plus 0x74 is retained as **Payload snapshot**.
3. A byte is written at absolute 0x3a.
4. A word at Working base plus 0x14 is retained as **Third-argument snapshot**.
5. A word at Constant base plus 4 is retained as **Offset-four snapshot**.

Under the bit-vector model, the byte written at 0x3a is the low byte of eight times Adjusted scale plus 0x30. Moving this store after the following reads is not justified: a computed read location may overlap it.

Preparation then includes byte stores at Working base plus 0x0d and Constant base plus 8, 0x0d, and 9. Constant base plus 8 receives 0x6c. Working base is stored as a word at Working base plus 0x54. Absolute 0x67 then receives the Late global word’s low byte.

### Reload-sensitive late mutation

A word at Working base plus 0x44 is read before the first subsequent byte read at absolute 0x67. That byte is written to absolute 0x21.

Following mutations include a byte store at Constant base plus 0x10 and two word stores at Repetition base plus 0x54. Between those word stores, a signed-shift-derived byte is stored at Working base plus 1. The second word store contains Constant base.

A word read at Constant base plus 0x40 precedes stores of:

- Offset-four snapshot at Repetition base plus 0x74.
- The newly read word at Constant base plus 0x10.
- Working base at Repetition base plus 0x44.

Only then is absolute 0x67 read a second time, supplying a byte store at Constant base plus 9.

A byte store of Constant base’s low byte at Working base plus 9 follows. The saved Late global word is then stored at Constant base plus 0x44. A word at Constant base plus 0x54 is retained as **Late destination base**. Absolute 0x67 is read a third time, supplying another byte store at Constant base plus 9.

#### Arithmetic constraints on aliasing

**[INFERENCE]** Under 32-bit bit-vector arithmetic,

\[
\text{Constant base}=16\times\text{Seed}-0x258,
\]

so Constant base is congruent to 0x08 modulo 16. The word store at Constant base plus 0x44 therefore begins at residue 0x0c and occupies residues 0x0c–0x0f. Absolute 0x67 has residue 0x07. That word store cannot overlap 0x67 in a flat byte-addressed memory model, including modular 32-bit address arithmetic.

There is an arithmetically consistent intervening store: Working base plus 9 equals 0x67 when Working base is 0x5e. Working base is twice a saved word, so this value is possible under the stated arithmetic model. That byte store can change what the third read observes after the second read.

With ordinary flat memory, no external mutation or read side effects, and Working base unequal to 0x5e, the represented stores between the second and third reads do not change 0x67. The reads nevertheless remain distinct represented accesses.

Non-flat physical aliasing could invalidate numerical nonoverlap conclusions only under an additional address-mapping assumption. Its applicability is **documented_only**, not established here.

### Final snapshots and invocation

After the third global-byte read, Payload snapshot’s low byte is stored at Late destination base plus 0x0d. Third-argument snapshot is restored as a word at Working base plus 0x54.

A word at Constant base plus 0x14 is retained as **Late field snapshot**. Additional stores include Payload snapshot’s low byte at Working base plus 0x11 and Late destination base at Constant base plus 9 and plus 0x44, using byte and word widths respectively.

The final invocation receives four represented 32-bit arguments:

| Position | Value |
|---|---|
| First | 0x72 |
| Second | **Second-argument snapshot** |
| Third | Third-argument snapshot |
| Fourth | **Fourth-argument snapshot** |

The second and fourth arguments come from offsets 0x64 and 0x74 of **Final source base**, itself a word read at Working base plus 4.

A halfword store of 0x65 at twice Final source base precedes the second-argument read. Between the second- and fourth-argument reads, the function stores Late field snapshot’s low byte at Late destination base plus 0x11, then word 100 at Late destination base plus 0x54. Those destinations use Late destination base, not the saved second argument.

After the fourth-argument read, a word at Working base plus 0x64 is retained as **Final destination base**. Remaining stores place:

- Final source base’s low byte at Working base plus 9.
- Second-argument snapshot at Final destination base plus 0x54.
- Final destination base as a word at twice Second-argument snapshot.

Only then does the final invocation occur. Its arguments are retained snapshots, not transfer-time rereads.

## Side effects

Direct effects include byte, halfword, and word reads and writes, overlapping accesses, address chains, and repeated fixed-destination stores.

Absolute stores include bytes at 0x01, 0x15, 0x21, 0x3a, and 0x67, and words at 0x54 and 0x60. The input at 0x05 has unresolved native width; the later conversion does not establish its load width.

Offset 0x15 lies within the word span beginning at offset 0x14. Endianness and feasible aliasing therefore matter to numeric interpretations of overlapping effects. However, unconstrained aliasing must not be asserted where base congruences exclude it.

No explicit allocation, release, reference-count operation, or ownership transfer is established. Address-like results do not establish ownership. Unknown dependencies may have lifetime effects, but none are assumed.

No rollback is represented. Faults or nonreturning dependencies may leave preceding effects in place. Atomicity, synchronization, idempotence, retry safety, and thread safety are not established.

## Dependencies

The supplied identity map provides only F-73bb7fdbe3cd. No opaque IDs for its indirect dependencies are available; identities are not invented.

| Interaction | Established contract | Unresolved |
|---|---|---|
| Entry invocation | Receives the explicit input unchanged | Target identity, signature, effects, ownership |
| Intermediate invocations | Consume transformed values and provide primary, secondary, or represented wide results | Complete signatures, identities, preservation guarantees |
| Final invocation | Receives the four retained arguments described above | Identity, effects, return or termination behavior |

Distinct invocation sites need not identify distinct functions. Similar target expressions do not prove identical targets.

## Acceptance examples

These examples are conditional specifications, not executed tests.

### Entry forwarding

For input 0x89abcdef, require the initial invocation to receive exactly that 32-bit pattern. No direct validation or dereference is required beforehand.

### Narrow selector

Under 32-bit bit-vector arithmetic, selector-source value 0x7f produces selector 508 and Small base 1016. A zero source produces Small base zero, not an established error return.

### Capture before mutation

Require the Low-address input read before the absolute store at 0x01. Require Repetition base to remain the captured value if a later feasible computed store changes its original storage.

### Excluded overlap

Under flat 32-bit bit-vector addressing, reject an explanation that attributes a change at 0x67 to the word store at Constant base plus 0x44. Its occupied residues exclude 0x67.

### Feasible global-byte change

Assume the bit-vector model, supported unaligned accesses, and no external mutation. Seed 0x26 gives Adjusted scale 2 and Constant base 8. A saved chain word of 0x2f gives Working base 0x5e.

If the second read at 0x67 observes 0xa5, the intervening byte store at Working base plus 9 writes 0x08 to 0x67. The third read therefore observes 0x08. Constant base’s low-byte shift count is eight in this example; no oversized-shift rule is needed.

### Retained third argument

If Working base plus 0x14 contains 0x11223344 at its capture point, require that third argument even if subsequent stores change the source memory.

### Fourth-argument timing

If a feasible intervening store through Late destination base overlaps Final source base plus 0x74, the fourth argument reflects memory after that store. Stores after its capture do not alter the retained argument.

### Faults and completion

An inaccessible destination does not require a clean error status or rollback. If all preceding operations complete and the final dependency returns normally, normal completion has no explicit result value.

## Uncertainties

| Topic | Status |
|---|---|
| Domain-level intent and executable fidelity | documented_only |
| Indirect dependency identities and complete signatures | documented_only |
| Secondary result-channel provenance and complete invocation ledger | documented_only |
| Native access width at absolute 0x05 | documented_only |
| Original signed arithmetic, address wrapping, and variable-shift rules | documented_only |
| Endianness, alignment, permissions, and device-memory semantics | documented_only |
| Object identities, bounds, and feasible runtime aliases | documented_only |
| Non-flat physical address aliases | documented_only; additional mapping assumptions required |
| Repetition multiplicity not enumerated here | documented_only |
| Ownership, concurrency, fault handling, and termination | documented_only |

Unknown runtime alias relationships do not negate arithmetic nonoverlap established under an explicitly chosen flat-memory model.

## Evidence

The supplied static representation establishes the explicit input forwarding, ordered indirect invocations, represented wide-result splitting, width-specific memory accesses, global capture points, retained snapshots, three distinct reads at 0x67, and the final four-argument invocation.

The aliasing analysis follows Constant base’s derivation from Seed and the widths of the relevant stores. The feasible second-to-third reload change follows the intervening byte store at Working base plus 9, not the nonoverlapping word store at Constant base plus 0x44.

No dependency bodies, independent implementation access, instruction traces, or runtime observations were available. Arithmetic deductions and acceptance examples are conditional static reasoning, not executed verification.
