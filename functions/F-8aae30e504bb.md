<!-- Trusted provenance: F-8aae30e504bb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8aae30e504bb

## Purpose

F-8aae30e504bb accepts two 32-bit words, performs a long sequence of indirect invocations and integer transformations, updates computed and fixed-address storage, and ends with an indirect transfer carrying four arguments.

The supplied representation establishes access patterns and value dependencies, not an application-level purpose. It does not establish initialization, formatting, collection management, or a particular protocol. Character-like constants do not establish textual output.

This contract distinguishes:

- **Established static evidence:** behavior directly represented by operations, widths, ordering, and value flow.
- **Inferred intent:** interpretations that impose no acceptance requirement.
- **documented_only:** unresolved behavior requiring declarations, dependency contracts, or execution-environment information.

All described effects are conditional on execution reaching them. Successful completion, termination, and memory safety are not established.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First entry argument | 32 bits | No explicit consumption appears in the represented body. |
| Second entry argument | 32 bits | Forwarded unchanged as the second argument of the initial indirect invocation. |

The initial invocation receives three represented arguments: zero, the second entry argument, and zero.

The first argument’s absence from visible expressions does not prove that changing it is globally unobservable. Recovered dependency arguments and incoming machine-state requirements are incomplete.

Neither input is established as a pointer, size, handle, or owned resource. No local validation is visible.

### Implicit inputs

Behavior also depends on incoming control-flow context, indirect-call results, additional consumed result-register values, computed-address memory, and fixed-address storage. The function is therefore not specified as a pure mapping from its two explicit words.

### Outputs and completion

The represented interface has no explicit return value or output-buffer parameter. Observable outputs include indirect invocations, memory accesses, storage updates, and the terminal transfer.

The terminal transfer receives:

1. The 32-bit constant 0x72.
2. A 32-bit value loaded from offset 0x64 of a late-selected base.
3. A 32-bit value captured earlier from offset 0x14 of a retained doubled base.
4. A 32-bit value captured from offset 0x74 of the late-selected base.

The fourth argument is **not** loaded immediately before the transfer. Its capture precedes another offset-0x64 load and three writes. It retains the captured value across those operations, even if a write changes its former memory location.

A return is represented after the transfer. Whether the destination returns, and whether ordinary call semantics accurately describe the operation, remain **documented_only**.

### Preconditions

No checked preconditions are visible. Reaching completion requires executable indirect destinations, a compatible calling convention, available implicit machine-state results, and permitted access to every reached memory location.

Small numerical addresses are used directly. Their validity, alignment requirements, fault behavior, and address-space interpretation remain **documented_only**.

## Behavior

### Execution and arithmetic

The represented body proceeds through an indirect-invocation phase, a direct-memory phase, and the terminal transfer. No local conditional checks, retries, error branches, or early returns are visible. Dependencies may themselves branch, fail, or not return.

The initial invocation is followed by five invocations with no explicit arguments shown. The fifth result feeds an invocation receiving zero, that result shifted left eight bits, the unshifted result, and zero. An empty represented argument list does not establish a dependency’s true arity.

Later invocations consume transformed 32-bit words, upper and lower words of paired 64-bit results, retained earlier results, and additional result-register values. Invocations with unused primary results remain potentially observable and must not be treated as no-ops.

Transformations include left shifts, unsigned right shifts, masking, upper-word extraction, explicit zero arguments, and repetition of values in multiple argument positions. Visible retained-field widths include 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits. These widths do not establish buffer sizes.

Under a 32-bit bit-vector interpretation:

- Left shifts and multiplication retain only the low 32 bits.
- Unsigned right shifts insert zeros.
- Byte and halfword stores retain eight and sixteen bits respectively.
- Intermediate truncation remains significant.
- Address arithmetic is not automatically widened.

For example, a 32-bit left shift by 31 followed by a left shift by 30 produces zero, not a retained 61-bit result. Some expressions have signed representations; overflow, signed shifts, and exact target arithmetic semantics remain **documented_only**.

A late signed-word right shift takes its count from the low byte of a computed address. That expression does not establish a count below 32. Oversized counts and right shifts of negative values require target semantics.

### Address formation and initial updates

Late invocation results supply a left-shift-by-25 base, a multiplication-by-2²⁵ base, paired result words, and a compact value. The compact value is formed by an eight-bit left shift, retention of the low fifteen bits, and an unsigned six-bit right shift.

With 32-bit bit-vector arithmetic, the compact value is a multiple of four no greater than 508. Its double is a multiple of eight no greater than 1016. These bounds permit accesses to small addresses; they do not establish a heap object.

Initial direct accesses preserve the following relationships:

- A word store through an upper returned word at offset 0x14 precedes a byte store at offset 9 of the shift-derived base.
- A word store through a lower-returned-word base scaled by 256, at offset 0x54, intervenes before that byte is overwritten.
- Clearing offset 0x14 of the multiplication-derived base precedes reading its byte at offset 5.
- Clearing offset 0x14 of the doubled compact base precedes storing the zero-extended byte at offset 0x34 of the multiplication-derived base.
- A subsequent read of the previously cleared multiplication-base word remains a real read.

Intervening writes may alias a cleared location. Device-backed memory may also behave differently from ordinary storage. The later read must not be replaced by an assumed zero.

### Early fixed-storage interactions

Fixed addresses below are absolute storage locations, not offsets in an assumed common object.

After a second clear of the doubled compact base’s offset-0x14 word and two identical byte stores at its offset 0x15, execution reads fixed storage at **0x5**. Its value is converted to an unsigned 32-bit value and retained as another base. The fixed storage’s declaration is absent, so the original read width and any declaration-driven extension are **documented_only**.

The following fixed interactions occur in order, with computed-memory operations between them:

| Fixed location | Represented value and ordering |
|---|---|
| 0x1 | Assigned the low eight bits of the doubled compact base, after the read at 0x5. |
| 0x54 | Assigned a retained 32-bit memory value shifted left once. This follows a computed word store at doubled-compact-base offset 0x14 and precedes two stores of the retained unshifted value there. |
| 0x15 | Assigned the low eight bits of the doubled compact base, after two more identical byte stores at that base’s offset 0x15. |

Between the 0x1 and 0x54 assignments, the base captured from 0x5 participates in a byte store at offset 0x15 and a word read followed by an overwrite at offset 0x54. The old word from that offset-0x54 read supplies the shifted value assigned to fixed storage at 0x54 and several later scaled addresses.

The 0x1 and 0x15 assignments explicitly use eight-bit values; the 0x54 assignment uses a 32-bit expression. Their destination declarations are unavailable, so exact fixed-storage access widths beyond these represented value widths remain **documented_only**. These are visible local effects, not hypothetical dependency effects.

### Computed layouts and repeated stores

Observed computed accesses include:

| Width | Byte offsets from various bases |
|---|---|
| 8 bits | 1, 4, 5, 8, 9, 0x0d, 0x10, 0x11, 0x15, 0x19 |
| 16 bits | Zero offset from selected scaled addresses |
| 32 bits | 4, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74 |

These accesses do not establish a single structure layout. Offset-0x74 reads sometimes supply further address bases. Byte reads at offset 5 also contribute to later word-read addresses.

The function performs repeated identical stores, overlapping byte and word stores, self-valued word stores, and overwrites with distinct intermediate values. The observable access sequence cannot generally be reduced to its final memory image.

One region writes 0x3a using byte, halfword, and word accesses at different computed locations. Another word location receives 0x20, then 0x2f, then a zero-extended byte read from offset 4 of its base, then 0x20 again. The byte read occurs after the first two stores.

After this region, execution captures a 32-bit address base from fixed storage at **0x087fbbbc**. This load occurs **before** the assignment of the 32-bit value 0x20 to fixed storage at **0x60**. The captured base is used for later updates; it is not established as a reloadable immutable global.

An extended region then repeats four-write groups:

- A word at offset 0x54 of a scaled base receives a retained scaled address.
- A byte at offset 0x19 of the fixed-storage-derived base receives the low byte of another computed base.
- A byte at offset 0x11 of that computed base receives the low byte of the fixed-storage-derived base.
- A word at offset 0x34 of the fixed-storage-derived base receives a scaled value.

The first group uses a different scaled base and final scaled value from subsequent groups. Repeated stores remain distinct events. The fixed-base load supplies a represented 32-bit value, and the 0x60 assignment supplies a 32-bit value; their missing fixed declarations leave exact access-width validation **documented_only**.

### Late fixed-storage capture and rereads

For this subsection, the **working base** is the adjusted, fourfold-scaled base used by the repeated groups. The **retained doubled base** is a separate address retained from an earlier doubling operation. These are descriptive roles, not asserted object types.

After the repeated groups, execution captures a **32-bit value from fixed storage at 0xa9**. This captured value has two distinct later uses: its low byte is assigned to fixed storage at 0x67, and its full captured word is stored at working-base offset 0x44.

Between the 0xa9 capture and the 0x67 assignment:

- A word is captured from offset 0x74 of another retained scaled base.
- Fixed storage at **0x3a** receives an expression formed from the adjusted base converted to a character-width value, multiplied by eight, and increased by 0x30.
- Words are captured from retained-doubled-base offset 0x14 and working-base offset 4.
- Several computed byte stores occur, including 0x6c at working-base offset 8.
- A word at retained-doubled-base offset 0x54 receives that base itself.

The character conversion in the 0x3a expression is represented at eight-bit width. Character signedness and the fixed destination declaration remain unresolved. If the destination is byte-wide, its low-byte result is the adjusted base multiplied by eight plus 0x30, reduced modulo 256.

After the low byte of the 0xa9 capture is assigned to **0x67**, a word is read from retained-doubled-base offset 0x44. Fixed storage at **0x21** is then assigned a **fresh read of 0x67**, not a direct reuse of the 0xa9 capture.

Two later byte stores to working-base offset 9 each obtain another fresh read of **0x67**:

- The first follows computed byte and word updates, a working-base offset-0x40 read, and further word stores.
- Before the second, execution writes a byte at retained-doubled-base offset 9, stores the full captured 0xa9 word at working-base offset 0x44, and reads a word at working-base offset 0x54.

Those intervening operations may alias 0x67. Thus the 0x21 assignment and the two computed byte stores need not receive equal values, even though all three read the same fixed storage.

The 0xa9 capture is represented as 32 bits. The 0x67 assignment explicitly takes eight bits, its two computed destinations are explicitly byte-wide, and the 0x21 assignment copies the fixed-storage value. Missing declarations leave the original fixed read/write widths and any conversion at 0x21 **documented_only**. No alias relationship between these fixed locations and computed addresses is established.

### Terminal argument capture

The third terminal argument is the earlier word captured from retained-doubled-base offset 0x14. Later writes do not replace that captured argument.

Near completion, a word read at offset 4 of the retained doubled base selects another base. A halfword store of 0x65 occurs at twice this selected base. A word loaded from selected-base offset 0x64 becomes the second terminal argument. Further writes include a byte update and a word store of decimal 100.

The fourth terminal argument is then captured from selected-base offset **0x74**. After that capture:

- A word from retained-doubled-base offset **0x64** supplies a destination base.
- A byte at retained-doubled-base offset 9 receives the low byte of the selected base.
- A word at destination-base offset 0x54 receives the second terminal argument.
- A word at twice the second terminal argument receives the destination base.

The intervening offset-0x64 load is not a replacement fourth argument. None of these three writes causes a represented reload of the fourth argument.

## Side effects

Direct side effects include computed byte, halfword, and word accesses; fixed-storage reads and assignments; repeated writes; and address-dependent reads that influence later destinations.

Mixed-width accesses can overlap. The supplied declarations do not establish independent global objects or exclude aliasing with computed addresses. Endianness is unspecified, so numerical store values do not define their byte order.

No local allocation, release, retain operation, or ownership transfer is established. Dependencies may alter globals, allocate or release storage, or invalidate addresses. No preservation or lifetime guarantee is assumed.

No local error result, rollback, lock, synchronization operation, or transaction boundary is visible. Failure after partial progress has no represented rollback path. Fault types, exception handling, concurrency guarantees, and atomicity remain **documented_only**.

## Dependencies

The only supplied opaque function identity is **F-8aae30e504bb** itself. No opaque identities or contracts are supplied for its indirect callees.

Dependency identities therefore remain **documented_only** rather than receiving invented stable IDs. Their surface includes the context-derived initial destination, later indirectly constructed destinations, producers of word and paired results, producers of additional consumed register values, and the terminal destination.

No dependency is established as an allocator, formatter, validator, destructor, or state-preserving helper. An unused primary return value does not imply an effect-free invocation.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Entry forwarding and truncation

If the second entry argument is 0x89abcdef, the initial represented invocation receives zero, 0x89abcdef, and zero. Changing only the first explicit input does not change those three argument expressions.

At an eight-bit-left-shift forwarding site, a returned word of 0x12345678 produces 0x34567800 under 32-bit bit-vector semantics.

### Compact-address boundary

If the compact-value producer returns a word whose low seven bits are all set, the compact value is 508 and its double is 1016. Neither value reaches 511 or 1022: the represented formation forces low bits to zero.

### Fixed-base capture ordering

If execution reaches the fixed load at 0x087fbbbc and the following 0x60 assignment, the base capture precedes that assignment. If the assignment affects the fixed load’s backing storage, subsequent repeated groups still use the already captured base.

### Fixed-storage rereads

Suppose the captured 0xa9 word is 0x12345678 and the 0x67 destination is byte-wide. Its assignment receives 0x78.

If the intervening computed read or writes change 0x67 to 0x91 before its read for the 0x21 assignment, that assignment uses 0x91, subject to the missing destination declaration. Later computed byte stores use their own reads of 0x67, not an obligatory 0x78 or 0x91.

### Aliasing and observable writes

If a computed write overlaps a previously cleared word, a later read reflects storage at read time rather than an assumed zero. If memory records individual writes, consecutive identical stores remain separate observable events.

### Captured terminal argument

Suppose selected-base offset 0x74 yields 0x11223344. If one of the three following writes changes that location to 0xaabbccdd, the fourth terminal argument remains 0x11223344. The intervening offset-0x64 load supplies a destination base only.

### No textual-output requirement

Stores of 0x3a, 0x20, 0x2f, 0x6c, and 0x65 do not require construction of a string or human-readable record.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and fidelity of the unusually long straight-line representation.
- Dependency identities, calling conventions, true arities, and additional result-register contracts.
- Missing fixed-storage declarations and resulting exact access widths or conversions.
- Signed overflow, signed shifts, oversized shift counts, and target address arithmetic.
- Endianness, address mappings, alignment, device semantics, and object layouts.
- Aliasing between computed and fixed storage.
- Ownership, lifetime, dependency state changes, faults, and termination.
- Whether the terminal transfer returns normally.

**Inferred intent:** field-like offsets and repeated stores may suggest state construction. That interpretation does not justify object names, text semantics, or ownership requirements.

## Evidence

This contract derives from the supplied static operations for F-8aae30e504bb, independently of the prior draft’s conclusions and reviewer assertions.

Established evidence includes explicit value widths, indirect argument expressions, computed-memory access widths, fixed-storage value flow, read/write ordering, retained captures, and terminal arguments. Missing declarations and indirect dependency behavior are not filled in by naming conventions or comments.

**No runtime tests have been performed.** Acceptance examples describe conditional static obligations, not observed execution.
