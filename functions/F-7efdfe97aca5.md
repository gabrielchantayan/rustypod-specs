<!-- Trusted provenance: F-7efdfe97aca5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7efdfe97aca5

## Purpose

F-7efdfe97aca5 invokes an ordered sequence of indirect dependencies, transforms captured results, performs mixed-width memory accesses through computed and fixed addresses, and reaches an unresolved terminal indirect transfer.

No application-level purpose is established. Literal values resembling characters, recurring offsets, and repeated stores do not establish formatting, object management, initialization, or protocol handling.

This contract distinguishes:

- **Established static evidence:** visible interfaces, widths, transformations, access relationships, and value provenance.
- **Inferred intent:** interpretations suggested by those operations but not required by them.
- **documented_only:** behavior that the supplied material does not resolve.

Every later event is conditional on execution reaching it. No runtime tests have been performed.

## Interface

### Explicit inputs and output

The displayed interface accepts two opaque 32-bit inputs and has no explicit scalar return value.

| Item | Established behavior |
|---|---|
| First input | No explicit use appears in the supplied body. |
| Second input | Passed unchanged as the second displayed argument to F-unknown-entry. |
| Observable output | Dependency interactions, memory mutations, and a terminal indirect interaction. |

Neither input has an established pointer, length, flag, handle, or ownership meaning. Lack of an explicit use of the first input does not establish irrelevance of all associated incoming machine state.

### Additional execution state

The two explicit inputs are insufficient to determine execution. Additional dependencies include:

- An incoming 32-bit machine value used to form the first invocation’s shifted arguments.
- Incoming return-link state used to select that invocation’s target.
- Secondary machine-result state consumed after dependency invocations.
- A captured 32-bit global value used as a memory base.
- A terminal target without visible initialization.

The complete machine-level calling convention is **documented_only**.

### Widths and representation

Most values and computed addresses are represented at 32 bits. Selected dependency results are represented at 64 bits. Direct memory operations include unsigned 8-bit reads, 8-bit writes, 16-bit writes, and 32-bit reads and writes.

Unsigned byte reads widen without sign extension. Byte stores retain the low eight bits. Extracting an upper portion from a represented 64-bit result is distinct from shifting its already narrowed lower word.

Byte order, required alignment, memory permissions, and address-space interpretation are **documented_only**. A 16-bit or 32-bit store is not specified as an ordered sequence of separate byte stores.

### Preconditions

Continuation requires executable indirect targets, compatible dependency interfaces, returning dependencies where subsequent execution is needed, and accessible memory for every reached load and store.

The body does not validate these conditions. It establishes no object bounds, buffer capacity, lifetime, ownership, or non-aliasing guarantees.

## Behavior

### Execution ordering

The visible body contains three broad regions:

1. Indirect invocations and transformations of their results.
2. Direct memory manipulation, including a long repetitive update region.
3. Late mixed-width accesses and the terminal indirect boundary.

No explicit conditional branch, bounded loop, validation path, or early return appears in the supplied representation. This does not guarantee completion: an unresolved dependency or invalid access may prevent continuation.

Repeated invocations and accesses remain distinct events. Equal destinations or equal supplied values do not justify eliminating an event.

### Dependency transformations

F-unknown-entry receives three displayed arguments:

1. The additional incoming value shifted left by 9.
2. The unchanged second explicit input.
3. The additional incoming value shifted left by 15.

Later invocation targets are constructed from code-location-related values and a recurring displacement. Similar target construction does not establish identical dependency identities.

F-unknown-chain includes invocations with no displayed arguments, ignored results, 32-bit results, represented 64-bit results, and secondary machine-result values. Neither omitted displayed arguments nor ignored results establishes absence of effects.

The transformations include left shifts, unsigned right shifts, masks, literal zero arguments, and reuse of retained operands after intervening invocations. Visible masks include one-bit selections as well as wider low-bit selections, including 11-bit and 24-bit masks. There is no 11-bit lower bound on mask width.

#### Repeated one-bit argument selection

A dependency result is first restricted to its low 24 bits and shifted unsigned-right by 19. The retained quantity therefore contains original result bits 19–23 and lies between 0 and 31.

At two later invocation boundaries, that same retained quantity is restricted to its least significant bit and shifted left by 16. Consequently:

- The selected argument is exactly 0x00000000 or 0x00010000.
- Only original result bit 19 determines that argument.
- Retained bits 1–4 do not contribute.
- The operation is not a full shift of the retained five-bit quantity.
- Intervening invocations do not introduce a new explicit capture for either selection.

The first selection supplies the second displayed argument of a two-argument invocation; its first argument is another captured result shifted left by 8.

The second selection supplies the third displayed argument of a four-argument invocation. Its other displayed arguments are zero, secondary machine-result state, and zero, respectively.

The retained-value relationship is visible. The identities, effects, and preservation rules of the intervening dependencies remain unresolved.

#### Wide-result extraction

Represented 64-bit extractions occur at bit positions 32, 34, 36, and 44. An extraction at position 36 consumes original bits 36–63, not the lower word shifted by 36. Some extracted values remain retained while newer dependency results are acquired; provenance must not be reassigned to the newest result merely because it is nearby.

### Arithmetic rules and limits

Explicit unsigned 32-bit left shifts retain only the resulting low 32 bits. Unsigned right shifts zero-fill. An intervening truncation is significant; a later right shift cannot restore discarded bits.

Signed-looking shifts, signed multiplication, and computed-address arithmetic do not establish portable modulo arithmetic or unbounded integer arithmetic. Their executable overflow rules remain **documented_only**.

One late byte write uses a signed-looking right shift with a count derived from the low byte of a computed base. The expression can supply counts above 31. The material does not establish count masking, saturation, or a particular oversized-shift result.

The one-bit selections described above use an unsigned retained operand and a shift count of 16. Their results require no oversized-shift assumption.

### Entry to direct memory manipulation

Retained operands entering this region include:

- A dependency-derived value positioned by a 25-bit left shift.
- A separate dependency result scaled by \(2^{25}\).
- An earlier result shifted left by 8.
- A small unsigned extraction.
- The lower and upper 32-bit portions of the final represented 64-bit result.

The small extraction is formed by shifting a result left by 8, retaining the low 15 bits, then shifting unsigned-right by 6. It is a multiple of four between 0 and 508. Twice that quantity is a multiple of eight between 0 and 1016.

The initial access relationships include:

- A 32-bit store at the final upper result portion plus 0x14 precedes two byte stores at the 25-bit-shifted base plus 9.
- A 32-bit store through an address derived from the final lower result portion occurs between those byte stores.
- The separately scaled base’s +0x14 field is cleared before its +5 byte is read.
- That unsigned byte is widened into the scaled base’s +0x34 field.
- The +0x14 field is reread after intervening stores.
- Duplicate clears and duplicate byte writes remain separate operations.

The +0x14 reread cannot generally be replaced with zero: intervening accesses may alias its storage.

The unsigned byte at fixed address 0x05 is then captured and used as a low-valued memory base. No pointer validation occurs.

A subsequent 32-bit read at this byte-derived base plus 0x54 produces the **loaded anchor**. The same location is then overwritten with the earlier +0x14 reread. Later calculations use the captured loaded anchor, not a refreshed load from its original location.

### Computed layouts and aliasing

Recurring offsets describe access positions, not a validated structure.

| Offset | Visible access widths or roles |
|---|---|
| +1 | Byte writes |
| +4 | Word reads; also a byte read through another computed base |
| +5 | Unsigned byte reads |
| +8, +9, +0x0d, +0x11, +0x15, +0x19 | Byte writes |
| +0x10 | Byte and word writes |
| +0x14 | Word reads and writes |
| +0x20 | Repeated word writes |
| +0x24, +0x34 | Word writes |
| +0x40 | Word reads |
| +0x44, +0x54, +0x74 | Word reads and writes |
| +0x64 | Word reads |

Bases originate from dependency results, byte reads, word reads, arithmetic, and global state. None is established as a safe pointer.

Stores may overlap earlier fields or subsequent read locations. A byte at +0x15 can overlap a word beginning at +0x14. Captured operands retain their captured values; later loads observe memory at their own events.

The intervening memory phase includes repeated anchor-related stores at +0x24, +0x14, and +0x54; byte writes at +9, +0x0d, and +0x15; and byte-indexed +0x74 reads. These operations do not establish a traversal or ownership relationship.

### Literal writes and global capture

A retained byte-indexed +0x74 read supplies a value used at doubled and fourfold scales. Calling it link-like would describe only its use, not an established semantic type.

Literal 0x3a is written:

- As an 8-bit value through a fourfold base.
- As a 16-bit value through an eightfold base.
- As a 32-bit value at the fourfold base plus 0x20.

An **adjusted anchor** is formed by subtracting 0x96 from four times the loaded anchor. Four times the adjusted anchor supplies the **repeated destination base**.

Its +0x20 location receives four distinct word stores, in this order:

1. Literal 0x20.
2. Literal 0x2f.
3. A widened unsigned byte read from the repeated destination base plus 4.
4. Literal 0x20 again.

After these stores, a distinct 32-bit read at global location 0x087fbbbc captures the **global-derived base**. This capture precedes the fixed-address word store of 0x20 to 0x60.

There is no later explicit refresh of the global-derived base. Subsequent changes to its original storage do not replace the captured operand.

### Repetitive update region

Each recurring group contains, in order:

1. A word store at a scaled base plus 0x54.
2. A byte store at the global-derived base plus 0x19.
3. A byte store at the repeated destination base plus 0x11.
4. A word store at the global-derived base plus 0x34.

The +0x19 byte receives the low byte of the repeated destination base. The +0x11 byte receives the low byte of the global-derived base.

The first group uses eight times the loaded anchor as the scaled base and as the +0x34 store value. Subsequent groups use eight times the adjusted anchor. The +0x54 store value is four times the retained byte-indexed +0x74 value.

These are repeated memory events, not a demonstrated loop, string copy, or deduplicated initialization. The global-derived base remains active afterward, including at +0x54, +0x74, and +0x44.

### Late captures and mixed-width accesses

The late region captures the full 32-bit word at fixed address 0xa9, then reads a computed +0x74 field before writing fixed byte address 0x3a.

The 0x3a value is formed by narrowing the adjusted anchor to a byte-sized character, multiplying that narrowed quantity by eight, adding 0x30, and retaining the final low byte. Narrowing precedes multiplication. Signed versus unsigned interpretation of that character does not change the final low eight bits of this multiply-and-add expression; earlier overflow while forming the anchor remains unresolved.

Other late captures include an earlier +0x14 word, a +4 word from the repeated destination base, and a later +0x40 word.

The region also performs:

- A byte store of literal 0x6c.
- A byte store and later word store at the repeated destination base plus 0x10.
- Successive word stores at the global-derived base plus 0x54.
- The count-sensitive shifted byte store described above.
- Word stores at the global-derived base plus 0x74 and +0x44.
- A computed +0x44 store of the complete captured 0xa9 word.

The fixed 0x67 state has separate write and read events:

- Its initial byte write receives the low byte of the captured 0xa9 word.
- After a computed +0x44 word read, a byte read from 0x67 supplies the fixed 0x21 write.
- A later 0x67 read supplies a byte store at the repeated destination base plus 9.
- Following intervening computed stores and a computed +0x54 read, another 0x67 read supplies another byte store at that same +9 destination.

These reads need not agree. Intervening stores can alias 0x67. The full-word 0xa9 capture is not reconstructed from those byte reads.

Remaining mutations include restoring a computed +0x54 field from an earlier +0x14 capture, a 16-bit literal 0x65 store through a doubled loaded value, a word store of decimal 100, and final cross-linked computed word stores.

### Terminal boundary

If reached, F-unknown-terminal receives four displayed arguments:

1. Literal 0x72.
2. A word captured from +0x64 of a base obtained through a late +4 word read.
3. The separately captured earlier +0x14 word.
4. A later +0x74 word from the same base used for the second argument.

Intervening accesses separate these captures from the transfer. Replacing their operands with convenient later rereads changes the visible dependencies.

A return is displayed afterward. Whether the executable target returns, dispatches elsewhere, or represents a different transfer mechanism is **documented_only**.

## Side effects

### Fixed-address accesses

| Address | Width and operation | Provenance |
|---|---|---|
| 0x05 | 8-bit read | Captured unsigned byte used as a base |
| 0x01 | 8-bit write | Low byte of twice the small extraction |
| 0x54 | 32-bit write | Loaded anchor shifted left by one |
| 0x15 | 8-bit write | Low byte of twice the small extraction |
| 0x087fbbbc | 32-bit read | Captured global-derived base |
| 0x60 | 32-bit write | Literal 0x20, after global capture |
| 0xa9 | 32-bit read | Captured word used later in full and narrowed form |
| 0x3a | 8-bit write | Narrowed adjusted-anchor arithmetic |
| 0x67 | 8-bit write | Low byte of captured 0xa9 word |
| 0x67 | Separate 8-bit reads | Supply 0x21 and two computed +9 writes |
| 0x21 | 8-bit write | Byte read from 0x67 at that event |

The fixed 0x15 write does not use the intervening fourfold-anchor byte values.

Fixed addresses are not established as ordinary application storage rather than mapped state or representation artifacts. The supplied overlapping-storage warning does not support assuming independent preservation of named global state.

### Ownership and failure

No explicit allocation or release is identified in the direct-memory region. Dependencies may nevertheless allocate, release, retain operands, mutate globals, or invoke additional code.

No ownership transfer, lifetime extension, dependency purity, or preservation guarantee is established.

There is no visible error status, rollback, recovery path, synchronization, or atomic-completion guarantee. Non-return or an invalid access may leave partial mutations. Thread safety, reentrancy, and concurrent-access tolerance are **documented_only**.

## Dependencies

Only F-7efdfe97aca5 has a resolved supplied identity.

| Opaque ID | Boundary | Unresolved behavior |
|---|---|---|
| F-unknown-entry | First indirect invocation | Target, hidden inputs, results, effects, and return behavior |
| F-unknown-chain | Subsequent invocation sequence | Individual identities, argument meanings, secondary results, ownership, and memory effects |
| F-unknown-terminal | Final indirect interaction | Target selection, transfer mechanism, effects, and return behavior |

F-unknown-chain groups boundaries; it does not identify one common callee. No dependency is assumed to preserve globals or own, retain, or release memory.

## Acceptance examples

These are conditional consequences of static evidence, not executed tests.

1. **Input forwarding.** If the second explicit input is 0x89abcdef and F-unknown-entry is reached, its second displayed argument is 0x89abcdef.

2. **One-bit selection set.** If the relevant result’s low 24 bits are 0x080000, the retained five-bit quantity is 1. Both later one-bit-selected arguments are 0x00010000, if reached.

3. **Higher retained bit excluded.** If those low 24 bits are 0x100000, the retained quantity is 2. Both selected arguments are zero, not 0x00020000. A nonzero retained quantity does not by itself select 0x00010000.

4. **Repeated selection positions.** With retained quantity 31, the two-argument invocation receives 0x00010000 in position two; the later four-argument invocation receives it in position three. These remain separate invocation events.

5. **Small extraction maximum.** If the extraction-producing result has low seven bits 0x7f, the small extraction is 508 and its double is 1016. Reached fixed byte writes at 0x01 and 0x15 receive 0xf8.

6. **Wide extraction.** If a represented 64-bit result has upper word 0x12345678, extraction at bit 36 yields 0x01234567. Its lower word does not contribute.

7. **Captured anchor.** If the loaded anchor is 0x1234, the fixed word write at 0x54 receives 0x2468. Later mutation of the original read location does not change that captured operand.

8. **Global capture.** Repetitive accesses use the base captured at 0x087fbbbc, not a fresh global load for each group.

9. **Narrowed arithmetic.** If the adjusted anchor’s low byte is 0x21, the fixed 0x3a byte write receives 0x38. This establishes no text-output interpretation.

10. **Fresh byte observation.** If the 0xa9 capture ends in 0xab, the initial 0x67 write receives 0xab. If an intervening aliased store changes 0x67 to 0xcd before the read supplying 0x21, the 0x21 write receives 0xcd.

11. **Distinct later reads.** If the two later reads of 0x67 return 0x11 and 0x22, their corresponding computed +9 writes receive those respective bytes.

12. **Partial completion.** If an earlier dependency does not return, later mutations and the terminal interaction need not occur. No cleanup is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose and semantic input types.
- Complete calling convention and hidden-state requirements.
- Individual dependency identities and contracts.
- Whether represented paired results are genuine 64-bit returns.
- Executable signed-overflow, address-arithmetic, and oversized-shift rules.
- Byte order, alignment, permissions, memory map, and device behavior.
- Validity and semantic identity of computed layouts.
- Ownership, retention, allocation, release, and dependency preservation.
- Terminal transfer and return behavior.
- Fidelity of the displayed straight-line representation to executable control flow.

Machine-state sensitivity is supported as an inference. Text, object, and protocol interpretations are not established. The two one-bit-selected argument values are established transformations; their semantic meaning remains unresolved.

## Evidence

The supplied static body supports the displayed interface, indirect boundaries, mixed-width operations, retained-value dependencies, global capture, fixed-address accesses, repeated stores, and terminal argument provenance.

In particular, it shows a retained low-24-bit result extraction shifted right by 19, followed at two later boundaries by least-significant-bit selection and left positioning by 16. This establishes the zero-or-0x00010000 behavior and excludes an 11-bit minimum mask width.

The prior draft and feedback are not independent evidence. No dependency bodies, caller contracts, verified platform specification, memory map, or runtime observations were supplied. No runtime tests have been performed.
