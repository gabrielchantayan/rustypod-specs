<!-- Trusted provenance: F-0c25daba259d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0c25daba259d

## Purpose

F-0c25daba259d supplies an opaque input to an ordered sequence of indirect invocations, transforms dependency outputs, performs mixed-width memory mutations, and ends with an unresolved four-argument indirect transfer.

No application-level purpose is established. Address relationships, character-like constants, and repeated publications do not establish formatting, serialization, allocation, or linked-structure maintenance.

This contract distinguishes:

- **Established static evidence:** represented invocations, conversions, captures, accesses, and ordering.
- **[INFERENCE]:** consequences requiring explicitly stated arithmetic or storage assumptions.
- **documented_only:** behavior the supplied representation does not resolve.

No runtime tests have been performed.

## Interface

### Explicit and implicit inputs

The explicit input is one opaque **32-bit word**. The initial dependency, F-00000001, receives it unchanged. No subsequent direct consumption of that original input is represented. Dependencies may retain it or propagate its effects.

Implicit inputs include incoming link-related execution state, embedded execution anchors, dependency results, secondary execution outputs, existing memory, global values, and the terminal target. The explicit input alone therefore does not determine the observable behavior.

### Output and completion

No result value, success indicator, error code, or ownership-bearing return object is declared.

A return follows the terminal indirect transfer in the representation. Whether that transfer actually returns, or represents another form of control transfer, remains **documented_only**.

### Widths and storage

| Quantity | Established width or interpretation |
|---|---|
| Explicit input | 32 bits |
| Ordinary arithmetic captures | 32 bits; signed or unsigned interpretation depends on the expression |
| Paired dependency output | 64 bits, consumed through low and high 32-bit portions |
| Explicit byte access | 8 bits |
| Explicit halfword access | 16 bits |
| Explicit word access | 32 bits |
| Converted fixed-base value | Unsigned 32-bit conversion |
| Retained 0xA9-associated value | 32-bit capture |
| Retained shared-base value | Represented 32-bit signed arithmetic state |

Character-sized accesses are distinguished from explicitly unsigned byte conversions. Character signedness and promotion behavior are unresolved.

Declarations are absent for globals associated with **0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, 0xA9**, and **0x087FBBBC**. A capture width does not establish an originating global’s memory-access width. Likewise, an explicitly narrowed assigned value does not establish the destination declaration or its storage width.

Offsets below identify access locations, not verified fields. Object boundaries, allocation extents, disjointness, and ownership layouts are unknown. Computed storage may overlap fixed-associated globals or other computed storage.

### Preconditions

Every reached indirect target must be callable, and every reached memory access must be valid in the actual environment. No explicit null, range, bounds, or alignment checks are represented.

Arithmetic must have an applicable execution interpretation. The representation does not settle signed overflow, excessive shift counts, address wraparound, alignment, endianness, or address mapping.

No allocation, release, or ownership transfer is directly established. Unknown dependencies must not be assumed to preserve globals, memory, or resource lifetimes.

## Behavior

### Ordered dependency interactions

F-00000001 is invoked through a target derived from incoming link-related state plus **0xFFE**. Subsequent indirect targets derive from represented execution anchors using the same displacement.

The represented execution is straight-line: no controlling loop or conditional branch selects among the invocations. Reaching a later operation nevertheless requires earlier invocations to return and earlier accesses to complete.

The invocation sequence includes argumentless interactions, single-word and paired outputs, secondary execution outputs, and explicit zero arguments. Later arguments include:

- Low output words shifted left eight bits.
- Unchanged or shifted high output words.
- Unsigned right-shifted values and masked fragments.
- Previously captured outputs retained across intervening invocations.
- The same transformed capture supplied in several argument positions.

These interactions must retain their represented order. Apparent independence of explicit arguments does not establish independence of dependency side effects.

**[INFERENCE, immediate 32-bit truncation]:** intermediate shifts discard bits outside their width. A subsequent right shift cannot recover discarded bits. Successive left shifts may eliminate all bits even when each individual shift count is below 32.

### Values governing direct mutation

The following descriptive labels identify retained values, not object types:

| Label | Meaning |
|---|---|
| **Shifted base** | A late paired output’s low word shifted left 25 bits |
| **Earlier shifted word** | A later single-word output shifted left eight bits |
| **Scaling source** | A subsequent single-word output |
| **Wide-scaled base** | Scaling source multiplied by 2²⁵ |
| **Small component** | Another output shifted left eight bits, masked to 15 bits, then unsigned-shifted right six |
| **Small base** | Twice the small component |
| **Converted fixed base** | Unsigned 32-bit conversion of the 0x05-associated global |
| **Early relationship** | Word captured at wide-scaled base + 0x14 during initial mutation |
| **Replaced relationship** | Old word captured at converted fixed base + 0x54 |

The **final low word** and **final high word** refer to the last paired output before direct mutation.

**[INFERENCE, immediate 32-bit truncation]:** the small component is a multiple of four from **0 through 508**; the small base is a multiple of eight from **0 through 1016**. The shifted base has its low 25 bits clear. None of these properties establishes address validity.

### Initial accesses and the zero-valued early capture

The first direct mutations publish the shifted base as a word at final high word + **0x14**, followed by a character-sized conversion of the final high word at shifted base + **9**. A word containing the wide-scaled base is then written at 256 times final low word + **0x54**, followed by another character-sized store at shifted base + **9**, this time supplied by the shifted base.

**[INFERENCE, truncating 32-bit arithmetic and an eight-bit character model]:** that last character-sized store writes zero. The earlier overwritten store remains part of the access history.

The next access interval is significant:

1. The word at wide-scaled base + **0x14** is cleared.
2. A byte is read at wide-scaled base + **5**.
3. The word at small base + **0x14** is cleared.
4. The zero-extended byte is written as a word at wide-scaled base + **0x34**.
5. The word at wide-scaled base + **0x14** is captured as the early relationship.

**[INFERENCE, ordinary byte-addressed storage, defined address arithmetic, and no external interference or read side effects]: the early relationship is zero.** The intervening small-base clear cannot introduce nonzero bits even if it partially or completely overlaps the cleared word. The four-byte publication at offset 0x34 does not overlap the four-byte word at offset 0x14: their starts are 32 bytes apart.

The represented intervening stores therefore do **not** explain a nonzero early relationship. An unconditional claim across all environments remains unresolved only because address mapping, read-triggered effects, and concurrent or external interference are unknown.

After this capture, the small-base word at **0x14** is cleared again, and two consecutive character-sized stores publish the early relationship at small base + **0x15**. Under the ordinary-storage assumptions above, both publish zero. These later accesses cannot retroactively change the retained capture.

### Fixed-base evaluation and early relationship replacement

Only after those computed accesses does the function evaluate the 0x05-associated global and convert it to the converted fixed base. Neither an eight-bit source read nor an eight-bit address range is established.

The 0x01-associated global then receives an explicitly eight-bit conversion of the small base. Subsequent fixed-base addressing uses the already captured value, not a reload.

A character-sized conversion of the small component is written at converted fixed base + **0x15**. The earlier shifted word supplies a character-sized store at wide-scaled base + **0x11** and a word store at early relationship + **0x54**; the former location is subsequently cleared by an explicit byte store.

**[INFERENCE, ordinary-storage zero capture]:** the word store through the early relationship targets address **0x54** and contains the earlier shifted word. Zero is not treated as an absent relationship or checked before use. Validity of this low address is an execution prerequisite, not a guarantee.

The replaced relationship is captured from converted fixed base + **0x54**, and that word is replaced with the retained early relationship. Under the same assumptions, the replacement value is zero. Other intervening writes may affect the old word being captured; no stronger value is established for the replaced relationship.

Further early mutations publish the small component at small base + **0x34**, load a relationship from wide-scaled base + **0x74**, and write through that relationship.

One assignment evaluates the word at small base + **0x74** twice: once for the destination base and once for the stored value. Ordering between those operand evaluations is not established.

Both explicit offset-**0x24** stores occur here. Each writes the replaced relationship as a word at replaced relationship + **0x24**. The first follows the double-evaluation assignment. A character-sized store at the loaded relationship + **9** and a word store at its **0x54** intervene before the second. Another character-sized store at its **9** follows.

Both offset-0x24 stores precede:

- Publication of the scaling source shifted left 26 bits at small base + **0x14**.
- Assignment of the replaced relationship shifted left one bit to the **0x54-associated global**.
- Two word publications of the replaced relationship at small base + **0x14**.
- Two character-sized publications of four times that relationship at small base + **0x15**.
- Assignment of an explicitly eight-bit conversion of the small base to the **0x15-associated global**.

### Later relationship mutations

The following region uses word accesses at offsets **4, 0x14, 0x34, 0x44, 0x54, 0x64, and 0x74**, and narrower accesses including **5, 9, 0x0D, and 0x15**. The two offset-0x24 stores do not belong to this later region.

Values scaled by two, four, and eight are published through computed bases. Old relationships remain retained while words are replaced. Byte values read at offset **5** are also used as bases for word reads at offset **0x74**.

Two reads of the same byte location occur with intervening mutations. They are separate observations; aliasing may make their results differ.

This region includes repeated word replacements at scaled bases + **0x14** and **0x54**, writes through loaded relationships at **0x44**, and character-sized publications at **9, 0x0D, and 0x15**. No linked-structure invariant follows from these accesses.

For the remaining behavior:

- **Adjusted value** is four times the replaced relationship minus **150**.
- **Adjusted base** is four times the adjusted value.
- **Loaded relationship** is the later word obtained through a byte-derived base + **0x74** immediately governing the constant publications.
- **Publication value** is four times the loaded relationship.
- **Doubled relationship** is twice the loaded relationship.

These arithmetic descriptions do not override unresolved signed-overflow or address rules.

### Constants and repeated publication

The constant **0x3A** is written as an explicit eight-bit value at four times the loaded relationship, as a 16-bit value at eight times that relationship, and as a 32-bit value at publication value + **0x20**, in that order. The adjusted-value arithmetic occurs between the first and second stores.

At adjusted base + **0x20**, successive word stores publish **0x20**, **0x2F**, a zero-extended byte read from adjusted base + **4**, and **0x20** again. The byte observation occurs after the 0x2F publication.

The shared-base global associated with **0x087FBBBC** is captured before assignment of **0x20** to the **0x60-associated global**. Repeated publication groups follow. Each preserves this access order:

1. A word containing the publication value at scaled destination + **0x54**.
2. An explicitly eight-bit conversion of the adjusted base at shared base + **0x19**.
3. An explicitly eight-bit conversion of the shared base at adjusted base + **0x11**.
4. A word containing the scaled destination at shared base + **0x34**.

The first scaled destination is eight times the replaced relationship. Subsequent groups use eight times the adjusted value.

All groups retain the same shared-base capture. Writes overlapping its originating storage do not imply a reload. Repeated groups specify access history, not merely final bytes; collapsing them may remove observable intermediate accesses or faults. Their application or device meaning is unknown.

### Final global evaluations and retained words

After repeated publication, the 0xA9-associated global is evaluated into a retained **32-bit capture**. This does not establish a four-byte originating read.

A word is next captured at publication value + **0x74**. The **0x3A-associated global** then receives an expression that first converts the adjusted value to a character-sized value, promotes that converted value, multiplies it by eight, and adds **0x30**.

The destination declaration is unavailable. An additional eight-bit destination conversion is not established, and the expression is not equivalent to scaling the original, unconverted adjusted value.

Words are captured at doubled relationship + **0x14** and adjusted base + **4**. Before the next global assignment, computed stores publish narrowed values at doubled relationship + **0x0D**, adjusted base + **0x0D**, and adjusted base + **9**; byte **0x6C** at adjusted base + **8**; and the doubled relationship as a word at doubled relationship + **0x54**.

The **0x67-associated global** receives an explicitly eight-bit conversion of the retained 0xA9 capture. A word read at doubled relationship + **0x44** follows. A fresh evaluation of the 0x67-associated global then supplies the **0x21-associated global** assignment.

Subsequent mutations include:

- A character-sized publication at adjusted base + **0x10**.
- Two replacements of shared base + **0x54**, separated by a character-sized shifted-value store at doubled relationship + **1**.
- A word capture at adjusted base + **0x40**, followed by word stores at shared base + **0x74**, adjusted base + **0x10**, and shared base + **0x44**.
- A byte publication at adjusted base + **9** from a fresh 0x67-associated evaluation.
- Publications at doubled relationship + **9** and adjusted base + **0x44**.
- A word capture at adjusted base + **0x54**, followed by another byte publication at adjusted base + **9** from another fresh 0x67-associated evaluation.

Thus there are **three separate post-assignment evaluations** of the 0x67-associated global: one for the 0x21 assignment and two for explicit byte stores. Their source-access widths remain unresolved. Intervening computed writes may overlap that source.

The shifted store at doubled relationship + **1** uses the signed-represented word captured at doubled relationship + **0x44**, right-shifted by the adjusted base’s low eight bits. Counts above 31 are possible. Signed-right-shift and excessive-count behavior remain **documented_only**.

### Final relationships and transfer

The word at doubled relationship + **0x54** is restored from the earlier capture at doubled relationship + **0x14**.

Further captures and narrowed publications use adjusted base + **0x14** and the relationship retained from adjusted base + **0x54**. The latter relationship also replaces adjusted base + **0x44**.

A word loaded at doubled relationship + **4** becomes the **final loaded base**. A halfword **0x65** is written at twice that value. Its word at **0x64** is captured before a character-sized publication and a word store of **100** through the retained adjusted-base offset-0x54 relationship. Its word at **0x74** is captured afterward.

A separate word read at doubled relationship + **0x64** supplies another relationship. Subsequent stores publish the retained final-loaded-base offset-0x64 capture through that relationship at **0x54**, and store that relationship at twice the retained capture.

F-00000003 receives, in order:

1. **0x72**.
2. The retained word from final loaded base + **0x64**.
3. The earlier retained word from doubled relationship + **0x14**.
4. The retained word from final loaded base + **0x74**.

A represented return follows; actual returning behavior is unresolved.

## Side effects

The observable surface comprises ordered dependency interactions, mixed-width accesses, global evaluations and assignments, repeated stores, overwritten intermediate values, retained captures, and the terminal transfer.

Retained captures and fresh evaluations are not interchangeable. Later aliasing may change a reread without changing a capture.

No rollback, explicit error result, or recovery path is represented. Invalid targets or accesses, dependency failures, arithmetic exceptions, and non-returning invocations are not translated into declared errors.

Atomicity, thread safety, reentrancy, volatile semantics, synchronization, and external visibility remain **documented_only**.

## Dependencies

| Opaque ID | Role |
|---|---|
| F-00000001 | Initial indirect invocation receiving the unchanged input |
| F-00000002 | Subsequent ordered indirect-invocation family |
| F-00000003 | Terminal four-argument indirect transfer |

These IDs identify unresolved positions or families, not verified callable identities. F-00000002 does not imply that every invocation reaches one target.

No dependency contract establishes purity, global preservation, ownership, allocation, release, or failure conventions.

## Acceptance examples

These are conditional criteria, not executed tests.

### Input and narrowing

Given valid execution prerequisites and input **0x89ABCDEF**, F-00000001 receives that entire word unchanged.

Under immediate 32-bit truncation, shifting **0x12345678** left eight bits produces **0x34567800**. Discarded high bits must not reappear in later right shifts.

### Early zero capture, including overlap

Assume ordinary byte-addressed memory, defined address arithmetic, valid accesses, and no read side effects or external interference.

After the wide-scaled-base offset-0x14 clear, the early relationship must be **zero**, even if the small-base clear partially or completely overlaps it. A nonzero byte published at wide-scaled base + **0x34** does not change that result.

The two following character-sized publications of the early relationship consequently publish zero. The retained zero also supplies the replacement at converted fixed base + **0x54**, while the earlier shifted word is written at address **0x54**.

Later writes to the original capture location do not change that retained zero.

### Full-width fixed-base capture

If the 0x05-associated evaluation converts to **0x00001234**, fixed-base offset-0x54 addressing uses **0x1288**, not an address derived only from byte 0x34. A later overlapping write does not alter the retained base.

### Early-store chronology

If execution reaches the relevant region, both word stores of the replaced relationship at its own **0x24** offset precede both the 0x54-associated global assignment and the later 0x15-associated global assignment.

Moving either store into the later relationship region violates the access chronology even when final ordinary-memory contents coincide.

### Character conversion before scaling

Conditionally take the replaced relationship as zero and the adjusted value as **−150**, with valid reachable arithmetic and accesses.

Under an eight-bit character interpretation producing **106**, promotion, multiplication by eight, and addition of 0x30 yield **0x380**. A destination that additionally narrows to eight bits would retain **0x80**; a destination accepting 0x380 would not. The absent declaration does not choose between them.

### Captures versus fresh evaluations

If the retained 0xA9 capture has low byte **0x7D**, the explicit narrowing supplied to the 0x67 assignment is **0x7D**.

If an intervening computed write makes a later 0x67 evaluation produce **0x42**, its consumer receives that fresh value rather than the retained 0xA9-derived value.

## Uncertainties

The following remain **documented_only**:

- Application purpose, object layouts, boundaries, and alias relationships.
- Dependency identities, bodies, and secondary-output conventions.
- Undeclared globals’ widths, signedness, and declaration-dependent conversions.
- Character signedness and promotion rules.
- Address mapping, alignment, endianness, and low-address validity.
- Signed overflow, signed right shifts, and excessive shift counts.
- Read-triggered effects and concurrent or external memory interference.
- Terminal-transfer semantics and executable-boundary fidelity.
- Ownership, lifetimes, resource effects, exceptions, and non-return behavior.

Ordinary computed-store overlap is **not** an unresolved explanation for a nonzero early relationship. That possibility requires additional environmental behavior, such as nonordinary mapping, read side effects, or interference.

## Evidence

The supplied static representation establishes the explicit input width, ordered indirect interactions, width-sensitive transformations, mixed-width accesses, retained captures, separate global evaluations, and final transfer arguments.

For the early relationship, the relevant interval contains a zero-word clear, a byte read, another zero-word clear, and a word publication 32 bytes beyond the cleared word’s start. Under ordinary storage semantics and defined address arithmetic, those intervening stores preserve the captured zero.

The representation also places both offset-0x24 stores before the 0x54-associated global assignment, captures the shared base before the 0x60 assignment, narrows the adjusted value before the 0x3A expression’s scaling, and separately evaluates the 0x67-associated global three times after assigning it.

No dependency bodies or runtime observations establish stronger guarantees. No runtime tests have been performed.
