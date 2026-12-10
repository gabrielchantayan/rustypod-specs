<!-- Trusted provenance: F-95f6af7bae80; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-95f6af7bae80

## Purpose

F-95f6af7bae80 performs an ordered series of indirect dependency interactions, followed by mixed-width memory reads and writes and a final indirect control transfer.

The supplied static representation does not establish a higher-level purpose. Character-like constants do not establish text output, and recurring offsets do not establish an object model, serialization format, or device interface.

This contract distinguishes:

- **Established static evidence:** represented operations, widths, data relationships, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which the supplied material does not support a stronger requirement.

Observable behavior includes intermediate accesses, not merely final memory contents. Computed addresses may overlap one another or absolute-address storage. Consequently, retained values and fresh reads are distinct parts of the contract.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit reference in the represented body. |
| Second argument | 32 bits | No explicit reference in the represented body. |
| Third argument | Unsigned 32 bits | Supplies projections to early indirect interactions. |

The actual calling convention is **documented_only**. Lack of explicit references to the first two arguments does not establish that their incoming register contents are invisible to dependencies.

The third argument supplies these distinct unsigned projections:

- Its low 22 bits shifted left by eight bits.
- Its value logically shifted right by three bits.
- The low 22 bits of that shifted value, shifted left by eight bits.
- That shifted value logically shifted right by two and three additional bits.

These transformations do not validate an address, length, or count.

### Implicit inputs and preconditions

Execution also depends on incoming control context, dependency results, secondary result-register contents, absolute-address storage, existing computed-address memory, and an unresolved terminal target.

Any execution claimed to complete requires all executed indirect targets and memory accesses to be supported by the target environment. No represented preliminary check establishes target validity, mapping, alignment, permissions, or bounds.

No allocation, ownership transfer, release convention, or lifetime guarantee is established. In particular, dependencies must not be assumed to preserve globals or to retain, own, or release address-bearing values.

### Outputs and completion

There is no explicit return value. Outputs are the dependency interactions, direct memory effects, and terminal transfer.

A return follows the represented terminal interaction. Whether that target returns, faults, terminates execution, or transfers control elsewhere is **documented_only**.

## Behavior

### Dependency interactions

The first phase is a long, ordered sequence of indirect calls interleaved with fixed-width transformations. No explicit conditional branch, retry loop, or early error return appears in this phase.

The first target depends on incoming control context. Its primary result contributes a value shifted left by 15 bits to a subsequent interaction. That subsequent interaction also receives the third argument’s original low-22-bit projection shifted left by eight bits.

Later interactions receive the third argument shifted right by three bits and the additional projections described under Interface. The remaining call sequence operates on dependency results, secondary register values, retained intermediate values, explicit zeros, masks, and shifts.

Results represented as 64-bit quantities are frequently separated into low and high 32-bit words. The low word is often shifted left by eight bits before forwarding. Other interactions use whole-result logical right shifts by 34, 36, or 44 bits. These extractions select information above the low word and must not be replaced with low-word shifts.

The represented argument lists vary. An interaction shown without explicit arguments is not established to be independent of machine-register state. Discarding a primary result does not establish absence of side effects or secondary outputs. Calls supplying zeros remain observable interactions.

### Widths and arithmetic

Direct byte, halfword, and word accesses occupy 8, 16, and 32 bits respectively. Represented paired dependency results occupy 64 bits.

Unsigned 32-bit transformations retain only 32 bits. A left shift can discard high bits permanently; a subsequent right shift does not restore them. Byte stores retain only the low eight bits. Explicit conversions of loaded bytes to unsigned words zero-extend them.

Several address expressions use signed-looking 32-bit quantities, left shifts, and multiplication by powers of two. **documented_only:** the representation does not settle target overflow, signed-shift, or pointer-arithmetic semantics for all such expressions. Widening these calculations is not automatically equivalent.

The terminal region includes a right shift of a signed-looking word by a count obtained from another value’s low byte. Behavior for a negative operand or a count outside the operand width is **documented_only**. Count reduction modulo 32 must not be assumed.

### Entry into direct memory mutation

The following descriptive roles identify retained values without asserting structure types:

- **Shift-derived base:** a dependency result multiplied by \(2^{25}\).
- **Small base:** twice a value obtained by shifting a result left by eight bits, masking with 0x7FFF, and shifting right by six bits.
- **Offset-bearing value:** another result shifted left by 25 bits.
- **Retained shifted value:** another result shifted left by eight bits.
- **Final pair:** the last represented 64-bit dependency result.

The opening memory group stores the offset-bearing value as a word at offset 0x14 from the final pair’s high word. It then stores the high word’s low byte at offset 9 from the offset-bearing value, stores the shift-derived base at offset 0x54 from the final pair’s low word multiplied by 256, and overwrites the offset-9 byte with the offset-bearing value’s low byte.

The subsequent clear-and-read ordering matters:

- The shift-derived base’s offset-0x14 word is cleared before its offset-5 byte is read.
- The small base’s offset-0x14 word is cleared before that saved byte is stored, zero-extended, at offset 0x34 from the shift-derived base.
- The shift-derived base’s offset-0x14 word is then read afresh.
- The small-base word is cleared again, followed by two byte stores of the newly read word’s low byte at small-base offset 0x15.

The fresh word read cannot be replaced with a presumed zero. Intervening accesses may overlap it. A byte at offset 0x15 also overlaps the word beginning at offset 0x14 of the same base.

### Early absolute storage and linked updates

The global at absolute address **0x05 is read before the byte store at absolute address 0x01**. Its value is converted to an unsigned 32-bit address-bearing value. The byte written at 0x01 is the small base’s low byte.

The declaration of the address-0x05 symbol is absent. The conversion establishes the resulting value’s width, not independently the original storage access width; that width remains **documented_only**.

Using the retained address-0x05 value, this region updates offset 0x15, reads the word at offset 0x54, and replaces that word. The word read before replacement is retained as a **saved link**. Subsequent behavior is not specified as reloading address 0x05 or recovering the saved link from its overwritten location.

The linked-update region combines:

- Byte stores at offsets 9, 0x0D, 0x11, and 0x15.
- Word accesses at offsets 4, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74.
- Loaded words reused as bases.
- A zero-extended loaded byte used as the base for an offset-0x74 word read.

Two further absolute stores have distinct positions:

| Absolute event | Ordering and value |
|---|---|
| Word store at **0x54** | Occurs after a small-base offset-0x14 store of the earlier dependency result shifted left by 26 bits. Stores the saved link shifted left by one bit. Further small-base offset-0x14 stores follow. |
| Byte store at **0x15** | Occurs after two small-base offset-0x15 byte stores derived from four times the saved link. Stores the small base’s low byte, before the following scaled-base linked updates. |

These events must not be absorbed into generic publication effects. A computed access can overlap any of these absolute locations.

Repeated self-referential stores and repeated writes of apparently identical values remain ordered events. Some expressions contain multiple memory reads without a separately established evaluation order between those reads; no additional ordering is imposed here.

### Constant stores and publication-base capture

Later linked reads establish a **selected link**, whose doubled and quadrupled forms are used as bases. Let the **adjusted value** mean four times the saved link minus 150, and the **publication address** mean four times that adjusted value. These descriptions retain the represented arithmetic-width uncertainties.

The numeric constant 0x3A is stored through three widths:

- One byte at four times the selected link.
- Two bytes at eight times the selected link.
- One word at offset 0x20 from four times the selected link.

At publication-address offset 0x20, four word writes occur in order: 0x20, 0x2F, a zero-extended byte read from publication-address offset 4, and 0x20 again. The byte read occurs after the first two writes and before the third. It is not a read of an assumed original memory state.

**After this four-write group, the word at absolute address 0x087FBBBC is read and retained as the publication base. Only then is the word 0x20 stored at absolute address 0x60.**

The publication base is the value captured before the 0x60 store. A later reload is not equivalent if the store changes overlapping storage.

### Repeated publication

The initial publication group writes:

- A word containing four times the selected link at offset 0x54 from eight times the saved link.
- The publication address’s low byte at publication-base offset 0x19.
- The publication base’s low byte at publication-address offset 0x11.
- Eight times the saved link as a word at publication-base offset 0x34.

The subsequent expanded groups preserve that four-access order but use eight times the adjusted value for the first access’s base and the final access’s word value. The other values remain retained, rather than reloaded from the publication-base global.

This is an explicitly expanded repeated region, not evidence of a data-dependent loop, retry, or convergence condition. Its exact repetition count is **documented_only** in this contract; no independently checked enumeration or runtime trace is supplied.

Collapsing the region to its final writes is not justified when accesses are individually observable or overlap.

### Terminal opening and absolute-byte observations

For this region:

- The **doubled-link base** is twice the selected link.
- The **quadrupled-link base** is four times the selected link.
- Publication address and publication base retain their earlier meanings.

The opening order is specifically:

| Position | Observable event |
|---|---|
| First | Read the word at absolute address **0xA9** and retain it. |
| Next | Read the word at quadrupled-link-base offset **0x74** and retain it. |
| Next | Store a byte at absolute address **0x3A**, containing the low eight bits of eight times the adjusted value plus 0x30. |
| Next | Read the word at doubled-link-base offset **0x14** and retain it. |
| Next | Read the word at publication-address offset **4** and retain it. |

The offset-0x14 and offset-4 reads therefore observe memory after the absolute 0x3A write, including any overlapping effect.

The following computed stores publish the publication address’s low byte at doubled-link-base offset 0x0D, numeric 0x6C at publication-address offset 8, and the publication base’s low byte at publication-address offsets 0x0D and 9. A self-referential word store at doubled-link-base offset 0x54 precedes publication of the saved 0xA9 word’s low byte at absolute address **0x67**.

That **0x67 store is followed by three separate reads**, not three uses of the stored byte:

1. A word read at doubled-link-base offset 0x44 intervenes before the first 0x67 read. The first read supplies the byte store at absolute address **0x21**.
2. Computed byte and word stores, a computed word read at publication-address offset 0x40, and further word stores intervene before the second 0x67 read. The second read supplies a byte store at publication-address offset 9.
3. A byte store at doubled-link-base offset 9, a word store at publication-address offset 0x44, and a word read at publication-address offset 0x54 intervene before the third 0x67 read. The third read supplies another byte store at publication-address offset 9.

Computed writes between these observations may alias 0x67. Each read must obtain the value applicable at its own position.

### Terminal retained values and transfer

The terminal updates also include:

- A byte store at publication-address offset 0x10, later followed by a word store at that same offset using the word read from offset 0x40.
- A byte at doubled-link-base offset 1 derived from the variable right shift described above.
- Publication-base offset-0x54 word stores first using a loaded word and then the publication address.
- A word store at publication-base offset 0x74 using the value captured from publication-address offset 4 during the opening.
- Restoration at doubled-link-base offset 0x54 of the word captured from its offset 0x14 during the opening.
- Computed byte stores using the low byte of the word captured from quadrupled-link-base offset 0x74.

A later publication-address offset-0x14 read supplies a byte written at offset 0x11 from another loaded base. That base also receives the 32-bit numeric constant 100 at offset 0x54.

A word loaded from doubled-link-base offset 4 becomes another base. Numeric 0x65 is stored through a 16-bit access at twice that value. Subsequent word reads use its offsets 0x64 and 0x74. A separate word read at doubled-link-base offset 0x64 supplies a base for an offset-0x54 store and the value for the final word store at twice the earlier offset-0x64 result.

The terminal indirect interaction has four represented arguments, in order:

1. Numeric 0x72.
2. The word read from offset 0x64 of the base obtained from doubled-link-base offset 4.
3. The word retained from doubled-link-base offset 0x14 during the terminal opening.
4. The word read from offset 0x74 of that same later base.

Their semantic meanings are unknown.

## Side effects

Direct accesses modify both absolute storage and computed locations. Access widths are significant: a 16-bit store of 0x65 is not a byte store, and a 32-bit store of 100 is not interchangeable with either.

No byte order, alignment guarantee, atomicity, packing convention, synchronization, or memory-barrier behavior is established. Numeric multibyte stores therefore do not establish a byte sequence.

Absolute low addresses are not null checks or safe fallback storage. Their mapping and meaning are **documented_only**.

The function is not established to be pure, idempotent, reentrant, or thread-safe. There is no represented transaction boundary, rollback, explicit status result, error-code mapping, or exception handler. A failure after earlier effects does not imply restoration of prior state.

## Dependencies

The supplied identity map establishes only **F-95f6af7bae80**. No opaque identities are provided for the indirect dependencies or terminal target. Their identities remain **documented_only**; assigning additional function IDs would invent unsupported identity relationships.

Dependency interfaces are only partially represented. Primary and secondary outputs, global mutations, memory effects, failures, ownership behavior, and return behavior cannot be inferred beyond the explicit uses described here.

Recurring target-construction patterns do not establish a common callee. Dependencies must not be assumed to preserve global storage.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Input projections

For a third argument of 0xFFFFFFFF, the original low-22-bit projection shifted left by eight bits is 0x3FFFFF00. The initial logical right shift produces 0x1FFFFFFF. Its low-22-bit projection shifted left by eight bits is again 0x3FFFFF00; its further right shifts by two and three bits produce 0x07FFFFFF and 0x03FFFFFF.

For a zero third argument, these projections are zero. Dependency results and later addresses need not be zero.

### Paired-result extraction

For a represented 64-bit result of 0x123456789ABCDEF0, the high word is 0x12345678 and the low word is 0x9ABCDEF0. An unsigned 32-bit left shift of the low word by eight bits yields 0xBCDEF000. A whole-result right shift by 36 bits yields 0x01234567.

### Retained publication base

If the publication-base read captures one value and the subsequent absolute 0x60 store changes overlapping storage, publication still uses the captured value. Reloading after the store and using a different base would violate the represented dependency.

### Terminal opening alias

If the absolute 0x3A byte store overlaps either subsequent computed read, the offset-0x14 and offset-4 reads must account for that write. Moving both reads before it is not equivalent.

### Fresh absolute-byte reads

If the byte initially stored at 0x67 differs from the byte present at a later 0x67 read because an intervening computed write overlaps it, the later destination receives the freshly read byte. The 0x21 store and two publication-address offset-9 stores are not required to agree.

### Repetition and failure

When each write is observable, the four successive publication-address offset-0x20 writes remain distinct ordered events.

If a computed access faults after earlier writes, completion of remaining effects or the terminal transfer must not be claimed. No represented rollback is required.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose and externally meaningful success.
- Fidelity of the represented control flow and unusual address calculations.
- Dependency identities, calling convention, and secondary-result validity.
- Global preservation, ownership, and dependency failure behavior.
- Original storage width of the undeclared address-0x05 global.
- Byte order, signed overflow, signed shifts, and excessive shift counts.
- Mapping, bounds, alignment, permissions, atomicity, and synchronization.
- Ordering among reads within expressions lacking an explicit sequencing boundary.
- Exact expanded repetition count in this contract.
- Terminal target identity and whether execution returns normally.

**Inferred intent only:** character-like constants might relate to formatting, and recurring offsets might relate to structured state. Neither interpretation is an acceptance requirement.

## Evidence

This contract is based on static inspection of the supplied representation. No tools, implementation access, runtime execution, or tests were used.

The established evidence supports explicit widths, constants, retained-value relationships, and access ordering—particularly the publication-base capture before the 0x60 store, the terminal 0x3A write between reads, and three fresh observations of 0x67 after its initial store.

Acceptance examples express arithmetic consequences and conditional ordering requirements. They are not reports of observed execution.
