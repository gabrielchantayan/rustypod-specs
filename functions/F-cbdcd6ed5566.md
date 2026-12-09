<!-- Trusted provenance: F-cbdcd6ed5566; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cbdcd6ed5566

## Purpose

F-cbdcd6ed5566 performs an ordered sequence of unresolved indirect invocations, then mixed-width memory updates, and finally another unresolved indirect invocation.

The supplied static body does not establish a domain-level purpose. Initialization, allocation, formatting, device configuration, and structured-object manipulation are not established contracts.

This specification distinguishes:

- **Established static evidence:** explicit value conversions, dependency-result flow, accesses, and ordering represented in the supplied body.
- **Inferred intent:** possible explanations that impose no behavioral requirements.
- **documented_only:** details that remain unresolved, including access widths for globals whose declarations are absent.

The contract concerns intermediate observations as well as final state. Execution claims are conditional on the supplied representation accurately describing executable behavior. No runtime tests have been performed.

## Interface

### Explicit inputs and output

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit value use in the represented body. |
| Second argument | 32 bits | No explicit value use in the represented body. |
| Third argument | Signed 32 bits | Shifted left by nine positions for the second displayed argument of an early invocation. |

The first two arguments are not established as irrelevant to the actual calling convention: unresolved dependencies may consume implicit register state. No explicit argument is identified as a buffer, length, validated address, or ownership token.

The represented interface has no explicit return value. Observable outputs consist of dependency invocations and state changes. There is no visible success indicator, error code, output length, or completion flag.

A return follows the final invocation. Whether that invocation returns is **documented_only**.

### Implicit inputs and preconditions

Execution depends on entry control state, computed invocation targets, primary and secondary dependency results, existing memory, undeclared globals, and the final unresolved target.

No visible validation establishes target executability or destination accessibility. Successful traversal requires every reached invocation and access to be supported, including low fixed addresses and potentially unaligned derived accesses.

Derived regions need not be disjoint. Aliasing with other derived regions or fixed-address globals remains possible. Address validity, alignment requirements, arithmetic overflow behavior, and fault handling are not supplied.

## Behavior

### Access-width and arithmetic rules

An explicitly typed byte, halfword, or word access establishes an access width of 8, 16, or 32 bits, respectively. Explicit unsigned-byte reads used as word values are zero-extended. Explicit byte destinations receive the low eight bits of their supplied values.

**Assignments to undeclared globals do not establish destination access width.** An eight-bit-converted right-hand value does not prove an eight-bit store. A 32-bit expression does not prove a 32-bit store. Likewise, capturing a global value in a 32-bit container does not establish a 32-bit source read.

This distinction applies to every undeclared global in the supplied body, including fixed addresses 1, 5, 21, 33, 58, 84, 96, 103, and 169, and the separately stored global base. Their source-access widths, destination-access widths, storage extents, and destination conversion rules remain **documented_only** unless otherwise established by an explicitly typed access.

Most address material is represented at 32 bits; some dependency results occupy 64-bit containers. Under unsigned 32-bit bit-vector semantics, arithmetic discards bits beyond 32 bits and right shifts are logical. A left shift followed by a right shift need not recover discarded bits.

Signed left shifts, overflowing signed multiplication or subtraction, and the late signed right shift require execution semantics not supplied here. Conditional bit-vector descriptions below do not resolve those semantics. No shift-count masking rule is assumed. Byte order is also unresolved.

### Ordered dependency processing

A long, finite, straight-line sequence of indirect invocations precedes the first explicit data-memory store. Dependencies may themselves access memory or change global state during this sequence.

The first target depends on entry control state plus 4094. Subsequent targets use represented control-location values with the same displacement. Callable identities remain unresolved.

Displayed argument counts range from zero to four and do not establish complete signatures. Calls without displayed arguments may consume implicit state. The represented argument transformations include:

- Left shifts, unsigned right shifts, and masks.
- Low and high 32-bit portions of 64-bit results.
- Earlier captured results reused across intervening calls.
- Repeated argument values and literal zeros.
- Secondary result channels with unresolved contracts.

Calls remain observable even if their displayed results are unused or later arithmetic yields zero. Neither unused results nor repeated argument patterns establish permission to omit invocations.

### Address roles

The following names describe dataflow, not recovered fields or ownership classes:

| Role | Formation |
|---|---|
| **Shifted base** | A dependency-derived 32-bit value shifted left by 25. |
| **Scaling result** | A different dependency result, retained for later scaling. |
| **Scaled base** | Scaling result multiplied by 33,554,432. |
| **Selector** | Another result shifted left by eight, masked to 15 bits, then logically shifted right by six. |
| **Doubled selector** | Twice the selector. |
| **Payload** | Another dependency result shifted left by eight. |
| **Final result halves** | Low and high 32-bit portions of the last represented 64-bit result before explicit mutation. |

Under 32-bit bit-vector semantics, the selector is a multiple of four from 0 through 508, and the doubled selector is a multiple of eight from 0 through 1016. These ranges do not establish accessible memory.

### Initial mutations and first global capture

The initial mutations store the shifted base as a word at high-result-half offset 20, then its high half’s low byte at shifted-base offset 9. A word store of the scaled base at offset 84 from the low result half multiplied by 256 precedes a second byte store at shifted-base offset 9.

The second byte store supplies the shifted base’s low byte, which is zero under bit-vector semantics. Both offset-9 stores remain part of the trace.

The following clearing and forwarding region has these ordering requirements:

- A word clear at scaled-base offset 20 precedes an unsigned-byte read at scaled-base offset 5.
- A word clear at doubled-selector offset 20 precedes storing that zero-extended byte as a word at scaled-base offset 52.
- A word read at scaled-base offset 20 precedes another word clear at doubled-selector offset 20.
- Two identical byte stores at doubled-selector offset 21 use the low byte of that captured word.

The offset-21 byte stores overlap the word beginning at doubled-selector offset 20. The clears are not at offset zero.

The global at fixed address 5 is then read and converted to a 32-bit base. This read precedes assigning the eight-bit-converted doubled selector to the global at address 1. Neither global access has an established memory width.

Using the captured address-5-derived base, an explicit byte store at offset 21 supplies the selector’s low byte. The operation also stores the payload’s low byte at scaled-base offset 17, stores the payload as a word at offset 84 through the earlier scaled-base-offset-20 capture, and subsequently clears the byte at scaled-base offset 17.

A word read at offset 84 from the address-5-derived base captures the **root word**. That location is then overwritten with the earlier scaled-base-offset-20 value. Later root-derived calculations use the captured root word, not a reread of its overwritten source.

### Root-derived updates and fixed-global assignments

Root-derived calculations supply fourfold and eightfold address material. Further bases come from word reads at offsets including 4, 100, and 116, and unsigned-byte reads at offset 5.

This region contains explicitly typed word writes at offsets 20, 36, 52, 68, and 84, and byte writes at offsets 9, 13, 17, and 21. Repeated offsets do not establish object boundaries or a structure definition.

An offset-116 forwarding expression reads doubled-selector offset 116 twice: once to obtain destination material and once to supply the stored word. Neither read may be replaced by an earlier capture. Their relative evaluation order is not independently resolved by the supplied expression.

Among doubled-selector updates, the following ordering is established:

- A word store at doubled-selector offset 20 supplies the scaling result shifted left by 26.
- The global at fixed address 84 is assigned the root word shifted left by one.
- Further word stores at doubled-selector offset 20 supply the root word.

The address-84 assignment uses a represented 32-bit expression; its global destination access width remains **documented_only**.

Two byte stores at doubled-selector offset 21 later supply the low byte of four times the root word. They precede assigning the eight-bit-converted doubled selector to the global at fixed address 21. That global assignment is not established as a byte store.

Additional root-derived accesses eventually obtain a word through an unsigned-byte-indexed offset-116 read. This is the **branch word**; twice that word is the **branch base**.

### Literal stores and repeated updates

The literal 58 is written through three explicitly typed destinations:

- A byte at four times the branch word.
- A halfword at eight times the branch word.
- A word at offset 32 from four times the branch word.

These widths are established independently of any fixed-address global declarations.

An **adjusted root** is formed by subtracting 150 from four times the root word. Four times the adjusted root is the **repeat base**.

At repeat-base offset 32, four ordered word stores supply 32, then 47, then a zero-extended byte read from repeat-base offset 4, then 32 again. The byte read belongs to the third update, not to an entry snapshot.

Only afterward is the separately stored global base captured as a 32-bit value. Its source-access width remains **documented_only**. This capture precedes assigning literal 32 to the global at fixed address 96, whose destination-access width is also **documented_only**.

A finite repeated region uses the captured global base. Its recurring four-access pattern consists of:

- A word store at offset 84 from eight times the adjusted root, supplying four times the branch word.
- A byte store at global-base offset 25, supplying the repeat base’s low byte.
- A byte store at repeat-base offset 17, supplying the captured global base’s low byte.
- A word store at global-base offset 52, supplying eight times the adjusted root.

The first similar group differs: its first destination and final word value use eight times the unadjusted root. It must not be merged with the following identical groups.

Repeated accesses must not collapse into a single final assignment. The supplied representation is finite and straight-line; it does not establish an unbounded loop. Exact repeated-group multiplicity is **documented_only** in this contract.

### Interleaved late captures

The late capture region is not an uninterrupted snapshot. Its established order is:

1. Capture the value of the global at fixed address 169 into a 32-bit container.
2. Read a word at offset 116 from four times the branch word.
3. Assign a computed expression to the global at fixed address 58.
4. Read a word at branch-base offset 20.
5. Read a word at repeat-base offset 4.

The address-169 capture does not establish its source-access width.

The address-58 expression multiplies an eight-bit character conversion of the adjusted root by eight and adds 48. Its low eight bits equal the low eight bits of eight times the adjusted root plus 48. This arithmetic property does not establish the assignment’s storage width, affected byte span, or final global value after destination conversion.

If the address-58 assignment affects either subsequent capture’s memory span, those captures reflect that preceding effect. They must not be moved into a pre-assignment snapshot.

Subsequent explicit byte updates target branch-base offset 13 and repeat-base offsets 8, 13, and 9. The offset-8 byte receives 108. A word store at branch-base offset 84 supplies the branch base itself.

### Address-103 rereads and mixed-width updates

The global at fixed address 103 is assigned the eight-bit-converted address-169 capture. Its destination-access width remains unknown.

Three later source references to this global are separate reads:

- After a word read at branch-base offset 68, its current value is assigned to the global at address 33.
- After intervening updates, its current value supplies an explicit byte store at repeat-base offset 9.
- After further memory operations, another current value supplies another explicit byte store at repeat-base offset 9.

Neither the address-103 source-read widths nor the address-33 destination-access width are established. Only the two derived offset-9 destinations establish byte stores and therefore low-eight-bit truncation.

Intervening stores may affect the address-103 global’s storage. The three source references cannot be replaced by reuse of the initial eight-bit-converted assignment value.

Between these references, repeat-base offset 16 receives a byte store and later a word store. The captured repeat-base-offset-4 word is stored at global-base offset 116. The captured address-169 value is stored through an explicit word destination at repeat-base offset 68.

A byte store at branch-base offset 1 uses the signed word captured from branch-base offset 68, right-shifted by a count equal to the repeat base’s low eight bits. Signed right-shift behavior and counts outside the ordinary 32-bit range remain **documented_only**.

Further updates include a word read at repeat-base offset 84 used as a destination base, byte stores using the captured branch-related offset-116 value, and a word store restoring the earlier branch-base-offset-20 capture to branch-base offset 84.

### Final forwarding

A word read at branch-base offset 4 yields another base. A halfword store of 101 at twice that value precedes a word read at offset 100 from that base.

A different late-loaded base receives word value 100 at offset 84. These halfword and word widths are explicit requirements.

The final region also captures a word at offset 116 from the base obtained through branch-base offset 4, reads a word at branch-base offset 100, writes a byte at branch-base offset 9, copies a word to an offset-84 destination, and stores a word at twice the earlier offset-100 value.

The final unresolved invocation receives four displayed arguments:

1. Literal 114.
2. The word read at offset 100 from the base obtained through branch-base offset 4.
3. The earlier captured word from branch-base offset 20.
4. The late word captured at offset 116 from the base obtained through branch-base offset 4.

These are not forwards of the three explicit entry arguments.

## Side effects

The operation is not established as pure, idempotent, atomic, transactional, or thread-safe.

Fixed-global effects include reads at addresses 5 and 169; assignments at addresses 1, 21, 58, 84, 96, and 103; and separate address-103 reads used for the address-33 assignment and two explicitly byte-sized derived stores. All these fixed-global access widths remain **documented_only**. Their ordering, represented value conversions, and downstream explicitly typed access widths remain established.

Derived accesses can alias fixed globals or one another. Unknown global storage extents prevent exact overlap conclusions based solely on a global’s address or assigned value. Byte order, mapped-device behavior, and concurrent observation remain unresolved.

No explicit allocation, release, reference-count protocol, or ownership transfer is established. Dependency-derived addresses are not necessarily newly allocated or caller-owned. Unknown dependencies may change memory, globals, and resources; no preservation or release guarantees are assumed.

There is no visible validation, rollback, or error result. Failure may interrupt execution after earlier effects have completed. The fault, exception, signal, or termination mechanism is **documented_only**.

## Dependencies

F-cbdcd6ed5566 is the only established opaque function ID in the supplied dependency mapping. No additional dependency ID is available.

Other invocations remain unresolved indirect dependencies. Their displayed argument flow establishes neither complete signatures nor global preservation, memory preservation, ownership, error conventions, or return guarantees.

The final unresolved invocation has the four displayed arguments specified above. Additional implicit inputs, resulting effects, and return behavior remain **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

### Arithmetic and truncation

If the third argument is 3 and its signed shift has the ordinary 32-bit result, the early second displayed argument is 1536.

Under unsigned 32-bit semantics, shifting 0xFF000001 left by eight yields 0x00000100. Retaining the discarded high bits changes the represented transformation.

### Overlapping explicit accesses

If the doubled-selector clear completes, its word span begins at offset 20. The following offset-21 byte stores overlap that span. Clearing offset zero instead fails this layout requirement.

A halfword store of literal 58 requires a 16-bit access even though the value fits in eight bits.

### Fixed-global width boundary

The address-1 assignment must use the eight-bit-converted doubled selector and occur after the address-5 read. This does not require an eight-bit memory store at address 1.

Likewise, the address-84 assignment must use the root word shifted left by one. Requiring a 32-bit destination access solely because that expression is represented at 32 bits is unsupported.

The address-169 capture produces a 32-bit retained value. Requiring a 32-bit source read is unsupported.

### Global-base capture ordering

If the four repeat-base-offset-32 stores complete, the separately stored global base is captured afterward and before the address-96 assignment of 32. Neither global access acquires a width requirement from this ordering.

### Address-58 overlap

If the environment establishes that the address-58 assignment affects branch-base offset 20, the later word capture must reflect that effect. Its exact affected span cannot be inferred by treating the assignment as a byte store.

### Address-103 rereads

If an intervening derived store changes the address-103 global’s subsequently read value, a later repeat-base-offset-9 byte store must use that reread value’s low eight bits. Reusing the initially assigned eight-bit-converted value is not equivalent.

The forwarding assignment to address 33 preserves its position after the first address-103 reread; it does not establish byte-sized source or destination access.

### Partial completion

If a later access faults, earlier completed effects have no visible rollback. Acceptance must not require atomic completion.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, intended valid inputs, and complete calling conventions.
- Concrete dependency identities, implicit inputs, and secondary result contracts.
- All undeclared global access widths, storage extents, and destination conversions.
- Byte order, alignment, mapped-memory behavior, and concurrency.
- Signed overflow, signed shifts, and large variable shift counts.
- Address validity, object boundaries, ownership, and failure mechanisms.
- Exhaustive invocation-by-invocation argument enumeration and repeated-group multiplicity.
- Final invocation effects and return behavior.

**Inferred intent:** repeated offsets and pointer-like values may indicate structured state. Literal values may admit textual interpretations. Neither inference establishes a structure definition, text format, or domain-level output.

## Evidence

The supplied static operations establish represented input widths, indirect invocation ordering, result splitting, arithmetic conversions, explicitly typed mixed-width accesses, global assignment dataflow, interleaved captures, separate address-103 source references, and final displayed arguments.

The global declarations needed to establish fixed-global access widths are absent. Expression widths, eight-bit conversions, and downstream byte destinations are not substitutes for those declarations.

Comments, prior prose, and reviewer assertions are not independent behavioral authority. No implementation access, dependency resolution, runtime execution, or runtime verification has been performed. No snapshot hash or independently verified provenance is asserted.
