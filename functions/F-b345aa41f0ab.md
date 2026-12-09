<!-- Trusted provenance: F-b345aa41f0ab; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b345aa41f0ab

## Purpose

F-b345aa41f0ab accepts two explicit 32-bit inputs, invokes a sequence of unresolved indirect dependencies, transforms their results, performs ordered memory updates and traversals, and finishes with an unresolved indirect transfer.

No application-level purpose is established. Recurring offsets do not establish an object layout, and character-like constants do not establish text output. Formatting, serialization, initialization, and resource management are not requirements of this contract.

Evidence is classified as follows:

- **Established static evidence:** represented input and captured-value widths, explicitly typed memory accesses, arithmetic relationships, separate evaluations, and ordering between successive operations.
- **Inferred intent:** possible interpretations that impose no acceptance requirement.
- **documented_only:** behavior that the supplied material does not resolve.

This is a contract for the supplied static representation, not a claim of independently verified machine behavior.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | Signed 32-bit integer | Passed unchanged to the initial dependency and also supplied after a left shift of six bits. |
| Second argument | 32 opaque bits | Passed unchanged to the initial dependency. |

No length, buffer definition, ownership flag, or error-output argument is established. The visible body does not directly dereference either explicit argument, but dependencies may interpret their values as addresses.

### Implicit inputs

Execution also depends on:

- Entry control-link state selecting the initial indirect target.
- Two unexplained entry register values used in shifted operands.
- Secondary register outputs from dependencies.
- Word-sized and 64-bit-represented dependency results.
- Named globals and memory reached through computed or loaded addresses.

Equal explicit inputs therefore do not guarantee equal effects.

### Outputs and termination

No explicit return value is represented. Outputs consist of dependency effects, direct memory mutations, named-global assignments, and the final indirect transfer.

The final transfer receives four represented operands, in this order:

1. `0x72`.
2. A 32-bit word captured late through offset `0x64` of a traversed base.
3. A 32-bit word captured earlier through offset `0x14` of another traversed base.
4. A later 32-bit word captured through offset `0x74` of the base used for the second operand.

These operands are captured values, not requests to reload their original storage at transfer time. Target identity, ABI, effects, and return behavior are **documented_only**. The represented return following the transfer does not establish that normal execution reaches it.

### Preconditions

No explicit validation is visible. Reaching the final transfer requires valid targets and supported accesses at every reached address.

Computed addresses include small numerical values, scaled results, and words loaded from memory. Neither ordinary heap allocation nor a single contiguous output region can be assumed.

Address mapping, alignment, endianness, access permissions, and fault handling are **documented_only**.

## Behavior

### Width and arithmetic rules

Explicitly typed direct accesses establish widths of 8, 16, or 32 bits. A named-global reference without its declaration does **not** establish a memory-access width.

The following distinctions apply throughout:

- A 32-bit capture establishes the width of the captured value, not necessarily the width of the originating global read.
- An explicitly 8-bit-narrowed assignment operand does not establish the destination global’s storage width.
- A constant or 32-bit arithmetic result does not establish a word-sized global store.
- Separate references to a named global establish separate evaluations, not necessarily byte-sized loads.

For explicitly unsigned arithmetic, right shifts are logical and 32-bit left shifts discard bits beyond the word width. Explicit unsigned-byte loads produce values from zero through 255 and zero-extend when converted to words.

The wide right shifts operate on represented unsigned 64-bit values. Shifting such a value right by 34, 36, or 44 bits and retaining 32 bits selects its high word shifted logically right by two, four, or twelve bits. These are not oversized 32-bit shifts.

Signed left shifts, signed multiplication overflow, signed address arithmetic, and conversions outside a signed type’s range do not establish portable wrapping behavior. Signed-right-shift semantics and oversized variable-shift behavior are **documented_only**. Unlimited-precision arithmetic is not an equivalent substitute.

Successive operations have the represented order. Where one compound expression contains multiple reads, the material does not establish a machine-level evaluation order between those reads merely from their textual placement.

### Dependency phase

The initial dependency receives the two explicit inputs, the first input shifted left by six, and an implicit signed entry value shifted left by nine.

A long straight-line sequence of indirect invocations follows. Dependencies consume:

- Low and high portions of represented 64-bit results.
- Low words frequently shifted left by eight.
- High words passed unchanged, shifted left, or shifted logically right.
- Masked fields repositioned by further shifts.
- Secondary register outputs.
- Captured values reused across intervening invocations.
- Repeated operands and explicit zeros, including shifts of values previously set to zero.

The visible masks include fields of 1, 11–22, and 24 bits. A selected field’s width does not determine how many bits survive its subsequent shifts.

No visible success, nullness, or status check separates the invocations. Calls displaying no operands do not establish an argument-free machine interface. Similar call shapes do not establish identical targets.

No dependency is assumed to preserve globals, memory, registers, address validity, or ownership.

### Initial memory relationships

The following descriptive labels denote captured relationships, not source identifiers or object types:

| Label | Relationship |
|---|---|
| **Shift-derived base** | Low word of one dependency result shifted left by 25 bits, then retained as an unsigned 32-bit value. |
| **Multiplication-derived base** | A different signed dependency result multiplied by `0x02000000`. |
| **Shifted payload** | Another signed dependency result shifted left by eight. |
| **Compact index** | A later result shifted left by eight, masked with `0x7FFF`, then shifted logically right by six. |
| **Compact base** | Twice the compact index. |
| **Terminal result** | Last represented 64-bit dependency result before the direct-access region. |

The shift-derived and multiplication-derived bases have different origins. Their common scale establishes neither equality nor disjointness.

Subject to the arithmetic limitations above, the compact index’s bit-field relationship permits zero through 508 in multiples of four. The compact base permits zero through 1016 in multiples of eight. These bounds do not establish valid pointers.

The initial access ordering is:

| Order | Explicitly typed access |
|---:|---|
| 1 | Store the shift-derived base as a word at terminal high-word base plus `0x14`. |
| 2 | Store an 8-bit conversion of the terminal high word at shift-derived base plus `0x09`. |
| 3 | Store the multiplication-derived base as a word at terminal low word multiplied by 256, plus `0x54`. |
| 4 | Store an 8-bit conversion of the shift-derived base at shift-derived base plus `0x09`. |
| 5 | Clear a word at multiplication-derived base plus `0x14`. |
| 6 | Read an unsigned byte at multiplication-derived base plus `0x05`. |
| 7 | Clear a word at compact base plus `0x14`. |
| 8 | Store the zero-extended byte from order 6 as a word at multiplication-derived base plus `0x34`. |
| 9 | Reload a word at multiplication-derived base plus `0x14`. |
| 10 | Clear a word again at compact base plus `0x14`. |
| 11 | Perform two successive byte stores derived from the captured reload at compact base plus `0x15`. |

The reload is a distinct access. It must not be replaced unconditionally with the earlier zero: intervening accesses, aliasing, and external modification are not excluded. The second compact-base clear occurs after the reload and cannot retroactively change its captured value.

### Named globals: values versus storage widths

None of the following named-global declarations is supplied. Numerical associations identify references in the representation; they do not establish access widths.

| Global association | Established evaluation or assigned operand | Unresolved |
|---|---|---|
| `0x05` | Evaluated after the initial duplicate byte stores and converted to unsigned 32 bits for use as a base | Storage type, load width, and conversion details |
| `0x01` | Assigned an explicitly 8-bit conversion of the compact base | Destination width and assignment conversion |
| `0x54` | Assigned the signed 32-bit traversal value shifted left by one | Destination width and assignment conversion |
| `0x15` | Assigned an explicitly 8-bit conversion of the compact base | Destination width and assignment conversion |
| Pointer-like global | Evaluated into a signed 32-bit capture before the assignment associated with `0x60` | Storage width and source-to-capture conversion |
| `0x60` | Assigned `0x20` | Destination width and assignment conversion |
| `0xA9` | Evaluated into a 32-bit opaque capture near the end | Load width, storage type, and conversion |
| `0x3A` | Assigned an expression formed by converting an adjusted value to a character-sized value, multiplying by eight, and adding `0x30` | Character signedness, promoted expression details, destination width, and final conversion |
| `0x67` | First assigned an explicitly 8-bit conversion of the captured `0xA9` value; evaluated separately three times afterward | Store/load widths and implicit conversions |
| `0x21` | Assigned the result of the first fresh evaluation of the global associated with `0x67` | Both globals’ types and assignment conversion |

In particular, the expression assigned at `0x3A` is not established to be an 8-bit result merely because one operand was narrowed before multiplication and addition.

### Early capture and traversal

Immediately after the initial duplicate byte stores, the global associated with `0x05` is evaluated and converted to an unsigned 32-bit base. The assignment associated with `0x01` follows that capture, before an explicit byte store at captured base plus `0x15`.

The traversal then combines captured values with fresh reads:

- The shifted payload is written as a byte at multiplication-derived base plus `0x11`, and later overwritten there with zero.
- The payload is also stored as a word through the captured initial reload plus `0x54`.
- A word at captured-global base plus `0x54` is read before that location is replaced with the earlier reload.
- The compact index is stored as a word at compact base plus `0x34`.
- Words reached through offsets `0x74`, `0x24`, `0x44`, `0x64`, and `0x04` drive further addresses and updates.

One captured traversal word supplies doubled, quadrupled, and eightfold-scaled addresses. Explicit unsigned-byte reads at offset `0x05` also select addresses for word reads at offset `0x74`.

An expression references the word at compact base plus `0x74` separately for a destination-base calculation and a stored value. These remain distinct evaluations; equal results cannot be assumed under external modification.

The assignments associated with `0x54` and `0x15` occur within this traversal. Their ordering and assigned values are established, but they are not established word and byte stores, respectively.

### Constants and repeated updates

A later traversal result drives three explicitly typed stores of `0x3A`:

- An 8-bit store at a fourfold-scaled address.
- A 16-bit store at an eightfold-scaled address.
- A 32-bit store at the fourfold-scaled address plus `0x20`.

A quadrupled traversal base is adjusted by subtracting decimal 150. Four times this adjusted value becomes a further computed base. At that base plus `0x20`, successive word stores contain `0x20`, `0x2F`, a zero-extended explicit byte read from offset `0x04`, and `0x20` again.

**After the last store**, the pointer-like global is evaluated into a signed 32-bit capture. **After that capture**, the global associated with `0x60` is assigned `0x20`. The latter assignment’s storage width is unresolved.

The repeated region uses the pointer-like global’s captured value, not repeated global evaluations. Each represented group orders:

1. A word store at an eightfold-scaled base plus `0x54`.
2. A byte store at captured-global base plus `0x19`.
3. A byte store at the further computed base plus `0x11`.
4. A word store at captured-global base plus `0x34`.

The first group uses eight times the original traversal value. Subsequent groups use eight times the adjusted quadrupled traversal value. Their common word payload is a captured fourfold-scaled result from another traversal. The two byte payloads are also captured and reused.

These are expanded repeated effects, not an input-controlled loop. Aliasing with original global storage does not cause a new global evaluation. Observable stores must not be collapsed merely because their apparent final values coincide.

### Closing captures and reloads

After the repeated region, the global associated with `0xA9` is evaluated into a **32-bit captured value**. This does not establish a 32-bit global load or capture of the global’s entire storage.

The function next captures an explicitly loaded word through offset `0x74`, performs the assignment associated with `0x3A`, and captures words through offsets `0x14` and `0x04` before additional field updates.

The later use of `0x67` preserves two separate data flows:

- The 32-bit capture originating at `0xA9` remains available independently.
- The global associated with `0x67` is assigned an 8-bit-narrowed operand from that capture and subsequently evaluated afresh.

The fresh evaluations occur at three distinct points:

1. After a word read through offset `0x44`, its value is assigned to the global associated with `0x21`.
2. After further computed writes and a word read through offset `0x40`, its value supplies an explicit byte store at computed base plus `0x09`.
3. After additional writes and a word read through offset `0x54`, it again supplies an explicit byte store at that same computed offset.

The latter two **destinations** are explicitly byte-sized. The originating global evaluations are not established byte loads. The first assignment does not establish either access width.

Intervening computed-address writes may affect the global associated with `0x67`. No preservation assumption permits reuse of its initially assigned operand or an earlier evaluation.

Separately, an explicit word store at computed base plus `0x44` uses the retained **32-bit capture originating at `0xA9`**. It does not reconstruct that value from `0x67`, and it is not established to store the originating global’s full storage contents. That destination is later overwritten.

Other closing effects include:

- A byte store at offset `0x01` derived from a signed word shifted right by the low eight bits of a computed value.
- A word replacement at offset `0x10`.
- Restoration of an earlier captured word at a traversed offset `0x54`.
- A halfword store of `0x65` at a doubled address.
- A word store of decimal 100 at offset `0x54`.
- Further word reads through offsets `0x64` and `0x74`.
- A final word store at another doubled address before the indirect transfer.

The variable shift count is not visibly constrained to zero through thirty-one.

## Side effects

The function mutates computed memory and assigns named globals. No single output buffer or independent-field layout is established.

Explicit byte stores at offset `0x15` can overlap explicit word stores at offset `0x14` of the same base. Explicit bytes at offset `0x11` or `0x10` can overlap a word beginning at offset `0x10`. Endianness determines their contribution to a later word value.

Overlap involving named globals remains conditional on missing declarations and actual storage extents. In particular, the assignment associated with `0x60` is not established to modify four consecutive bytes, and the assignment associated with `0x67` is not established to modify only one byte.

No atomicity, synchronization, transaction, rollback, or reentrancy guarantee is visible. A late fault may leave earlier effects intact.

No identifiable direct allocation or release appears in the memory-update region. Dependencies may nevertheless allocate, release, retain, or invalidate resources. Ownership and lifetime of arguments, computed addresses, traversed storage, and final-transfer resources are **documented_only**.

No error return, bounds check, exception translation, cleanup path, or invalid-input rejection is established. Invalid accesses and targets are not specified as successful no-ops.

## Dependencies

F-b345aa41f0ab is the only supplied opaque function ID. No opaque IDs are available for its indirect dependencies; their identities remain **documented_only** rather than receiving invented identifiers.

| Relationship | Established interaction | Unresolved properties |
|---|---|---|
| Initial indirect dependency | Entry-control-selected target receives four represented operands | Identity, ABI, effects, errors |
| Intermediate indirect dependencies | Consume transformed and captured values in represented sequence | Identities, preservation, ownership |
| Result-producing dependencies | Supply word-sized or 64-bit-represented results and secondary register outputs | Actual return layout and interpretation |
| Final indirect dependency | Receives four operands after memory mutation | Target, lifetime rules, effects, return behavior |

A 64-bit result representation does not establish a genuine language-level wide return rather than paired register values.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial forwarding.** With first input 1, the initial dependency receives 1 unchanged and 64 in its shifted-input position. The second explicit input is unchanged.

2. **Wide extraction.** A represented unsigned 64-bit result with high word `0x80000000`, shifted right by 36 and narrowed to 32 bits, yields `0x08000000`, independently of its low word.

3. **Compact bounds.** Where the represented arithmetic is supported, the compact index cannot be 511: its maximum is 508, and its doubled base has maximum 1016.

4. **Distinct origins.** If the shift-derived and multiplication-derived bases differ, the initial offset-`0x09` byte stores still use the former. The initial clear, explicit byte read, offset-`0x34` word store, and offset-`0x14` reload use the latter.

5. **Ordered reload.** If aliasing or external modification changes the multiplication-derived word before its reload, the subsequent byte operands derive from the actual captured reload. A later clear cannot change that capture.

6. **Global widths remain unresolved.** The explicit byte read at multiplication-derived base plus `0x05` is byte-sized. The named-global evaluation associated with `0x05` is not required to be byte-sized. Likewise, an 8-bit-narrowed operand assigned at `0x01`, `0x15`, or `0x67` does not require a byte-sized destination.

7. **Captured base survives later mutation.** If the assignment associated with `0x60` changes the pointer-like global’s storage under its actual declaration and layout, repeated updates still use the pre-assignment 32-bit capture. This criterion does not prescribe the assignment’s width.

8. **Fresh global evaluations.** If an intervening computed write changes the value obtained from the global associated with `0x67`, a subsequent evaluation uses the then-current value and applicable conversions. Neither the assignment at `0x21` nor the later explicit byte stores may substitute an earlier capture.

9. **Independent 32-bit capture.** Changes to `0x67` do not alter the retained 32-bit value originating at `0xA9`. Its later explicit word store uses that retained value, without requiring a word-sized original global load.

10. **Repeated effects and failure.** Observable repeated stores remain separate events. A fault after earlier updates requires neither rollback nor normal return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete machine-level control flow.
- Dependency identities, ABIs, preservation rules, and ownership effects.
- Interpretation of wide results and secondary register outputs.
- Storage types, access widths, and implicit conversions for every undeclared named global.
- Character signedness and the final conversion of the expression assigned at `0x3A`.
- Signed overflow, signed shifts, and oversized shift counts.
- Address mapping, alignment, endianness, volatility, and external modification.
- Actual overlap involving undeclared global storage.
- Ownership and validity of computed or traversed addresses.
- Final-target effects, failures, and return behavior.

**Inferred intent:** recurring offsets could resemble record manipulation, and constants could resemble characters. Neither interpretation constrains acceptance.

## Evidence

Established claims derive from the supplied static representation’s explicit access types, captured-value types, masks, shifts, dependency-result origins, separate references, and operation ordering.

Missing global declarations limit every named-global access consistently. Assignment operands establish values and explicit narrowing; capture destinations establish retained-value widths. Neither establishes the underlying global’s storage width.

The pre-`0x60` evaluation establishes the repeated-region capture. The separate references associated with `0x67` establish fresh evaluations. The retained 32-bit value originating at `0xA9` establishes an independent data flow, not a full-storage-word read.

Prior prose, comments, and reviewer feedback are not independent behavioral evidence. No dependency bodies, complete global declarations, machine instruction stream, or runtime trace were supplied. No runtime tests have been performed.
