<!-- Trusted provenance: F-4d48e3af46ae; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4d48e3af46ae

## Purpose

F-4d48e3af46ae invokes a long sequence of unresolved indirect dependencies, transforms dependency-produced bit patterns, performs ordered memory updates, and reaches a terminal indirect invocation with four displayed arguments.

**Established static evidence:** the supplied representation has two explicit 32-bit inputs and no explicit result. It describes byte, 16-bit, and 32-bit memory accesses; reads and writes at fixed low addresses; accesses through dependency-produced and memory-loaded address bases; and extensive repeated writes.

**Inferred intent:** recurring offsets and interlinked updates suggest structured-state manipulation. They do not establish a domain purpose, a conventional object layout, text generation, or safe heap-backed storage.

This contract specifies supported access relationships and ordering constraints without assigning unexplained fields application-level meanings. Unresolved dependency contracts and execution semantics remain **documented_only**.

## Interface

### Explicit inputs and output

| Component | Width | Behavioral contract |
|---|---:|---|
| First input | 32 bits | Passed unchanged to the entry dependency. No pointer or ownership interpretation is established. |
| Second input | 32 bits | Passed unchanged to the entry dependency and also supplied shifted left by six positions. |
| Explicit result | None | No result value or status is specified. Return to the original caller is not guaranteed by the available evidence. |

The entry invocation therefore has three displayed arguments: the first input, the second input, and the shifted second input.

### Implicit inputs

Behavior also depends on:

- Incoming return-link state, which participates in selection of the entry target.
- Embedded execution-location values used to form later indirect targets.
- Dependency results, including values represented as two 32-bit halves of a 64-bit result.
- Secondary result-channel contents whose ABI meaning is unavailable.
- Memory contents at each reached read, including a global value at fixed address 0x05, a separately stored global base, and a 32-bit value beginning at fixed address 0xA9.
- Target address width, alignment rules, byte order, shift semantics, and fault behavior.

No explicit length, output capacity, address validation, or input rejection is visible.

### Preconditions and ownership

Completion of the displayed path requires every reached indirect target to be executable and every reached memory access to be supported by the environment. These requirements are not visibly checked.

No allocation, release, ownership transfer, or lifetime guarantee is established. Dependency invocations may have effects not represented by their displayed arguments. This contract does not assume that they preserve globals, preserve referenced memory, or return normally.

## Behavior

### Interpretation of widths and arithmetic

The representation uses 32-bit quantities for scalar calculations and pointer-like address bases. Some dependency results are consumed as 64-bit patterns split into lower and upper 32-bit halves.

Where a consequence is stated under a **32-bit bit-pattern interpretation**, left shifts, additions, and products retain the low 32 bits. Byte stores retain the low eight bits; 16-bit stores retain the low sixteen bits. Byte reads explicitly used as unsigned values are zero-extended.

This interpretation is conditional, not a claim of portable semantics for every displayed signed expression. Signed overflow, signed left shifts, and right shifts of negative signed values require target-specific clarification.

Consequences under that interpretation include:

- Two successive left shifts by 28 produce zero.
- A left shift by 30 followed by seven produces zero.
- Restricting a value to 19 bits and shifting it left by two produces at most 21 significant bits; a subsequent logical right shift by 23 or 24 produces zero.
- A left shift followed by a right shift does not generally recover the original value.

Address calculations must not silently be widened into unbounded arithmetic.

### Dependency-driven preparation

The initial region is a sequential chain of indirect invocations. The entry target is formed from incoming return-link state with displacement 0xFFE. Later targets are largely formed from embedded execution-location values with the same displacement.

Displayed argument transformations include:

- Left shifts of 32-bit patterns by counts up to 31.
- Logical right shifts of explicitly unsigned values.
- Low-field masks, including 24-, 22-, 21-, 20-, 19-, 18-, 17-, 16-, 14-, 13-, 12-, and 11-bit fields, plus single-bit selection.
- Extraction of the upper half of a 64-bit result.
- Extraction above bit positions 34, 36, and 44.
- Reuse of captured results after intervening invocations.
- Explicit zero arguments and expressions that become zero under the stated width interpretation.

Invocation order is significant. Calls with no displayed arguments may still have externally visible effects. Equal displayed arguments do not establish equivalent or removable calls.

The complete interior invocation trace and the contracts of its targets are not enumerated here; they remain **documented_only**. The preparation region is not specified as a pure computation.

### Beginning of direct memory mutation

After the final paired dependency result, the direct-access region begins with these ordered effects:

1. A 32-bit dependency-derived pattern is written at offset 0x14 from the upper result half used as an address base.
2. The low byte of that upper half is written at offset 0x09 from another derived base.
3. A 32-bit value is written at offset 0x54 from the lower result half multiplied by 256.
4. The byte location from the second effect is overwritten with the low byte of the first stored pattern.

The overwritten byte remains an observable intermediate effect.

The following region clears a 32-bit field at offset 0x14, reads a byte at offset 0x05 from the same broad derived region, clears another 32-bit field, and writes the zero-extended byte to offset 0x34. A subsequent read of the first cleared field occurs after those intervening accesses. Aliasing prevents replacing that read with a constant zero without additional proof.

Another derived base is obtained by shifting a dependency value left by eight, masking with 0x7FFF, logically shifting right by six, and doubling. Under the 32-bit interpretation, this base ranges from zero through 1016 in steps of eight. The evidence therefore permits low-address accesses; it does not establish valid storage there.

### Early global capture and linked updates

An important fixed-address dependency occurs after two repeated byte writes at offset 0x15 from the small derived base:

- The global value at fixed address 0x05 is read and captured as a 32-bit effective base.
- Only afterward is a byte written to fixed address 0x01.
- Subsequent accesses use the captured base, not an assumed reload of the global.

The supplied material does not include a declaration establishing the storage width of the global at 0x05. Its conversion into a 32-bit value is visible; its underlying read width remains **documented_only**. This read is distinct from explicit byte reads at computed addresses ending in offset 0x05.

Using the captured base, the operation writes a byte at offset 0x15. Later, after intervening computed-address updates, it reads a 32-bit value at offset 0x54 and then writes another 32-bit value to that field. The read value is retained for subsequent calculations and linked writes.

For the remaining description, **link scalar** means that captured 32-bit value read at offset 0x54 from the early global-derived base. This label is descriptive, not a semantic type.

The linked-update region includes:

- Repeated full-width writes at offset 0x14.
- Repeated byte writes at offsets 0x09 and 0x15.
- Writes at offsets 0x0D and 0x11.
- Full-width writes at offsets 0x24, 0x34, 0x44, and 0x54.
- Reads at offsets 0x04, 0x64, and 0x74.
- Byte reads at offset 0x05 whose zero-extended results become bases for 32-bit reads at offset 0x74.
- Writes that store a base into a field reached through that base.
- Repeated reads of fields that must not be replaced with entry-time snapshots.

A 32-bit value is also written at fixed address 0x54, and byte storage at fixed address 0x15 is modified. These effects are not confined to a caller-supplied buffer.

Recurring offsets describe access locations only. They do not establish that all bases refer to one object type or disjoint allocations.

### Width-sensitive constants and repeated-write setup

A later 32-bit read through a zero-extended byte-derived base supplies a **selected scalar**. Twice this scalar becomes a **state base** used in the final region.

Three ordered stores write numeric value 0x3A:

| Order | Destination expression | Width |
|---:|---|---:|
| 1 | Four times the selected scalar | 8 bits |
| 2 | Eight times the selected scalar | 16 bits |
| 3 | Four times the selected scalar, plus 0x20 | 32 bits |

Different address expressions do not prove disjoint destinations. If the selected scalar is zero, the first two begin at the same address.

An **adjusted scalar** is formed from four times the link scalar minus 0x96. Four times the adjusted scalar is the **working base**.

The 32-bit destination at working base plus 0x20 receives, in order:

- 0x20.
- 0x2F.
- The zero-extended byte read from working base plus 0x04.
- 0x20 again.

This destination is not proven separate from the preceding constant-store destinations or any other accessed storage. The byte read occurs after the first two stores and before the final store.

Next, the separately stored global base is read and captured. **That capture precedes the 32-bit store of 0x20 to fixed address 0x60.** The captured global base remains in use across subsequent stores. Reversing these operations or reloading the base afterward is not equivalent when storage aliases.

### Repeated writes

The repeated region uses the captured global base, the working base, and four times the selected scalar as a stored payload.

Its initial four-effect group comprises:

- A 32-bit payload store at offset 0x54 from eight times the link scalar.
- A byte store at captured global base plus 0x19, containing the low byte of the working base.
- A byte store at working base plus 0x11, containing the low byte of the captured global base.
- A 32-bit store at captured global base plus 0x34, containing eight times the link scalar.

The recurring later groups preserve the same access order and byte values. Their first destination instead uses eight times the adjusted scalar plus 0x54, and their final full-width value is eight times the adjusted scalar.

Thus the first group differs in both its scaled destination and its final full-width value. The global base is captured once for this region; no per-group reload is displayed.

The repetition is visibly unrolled. It does not establish traversal, retries, or a data-dependent loop. Exact group cardinality is not enumerated by this contract and remains **documented_only**. Final memory contents alone cannot establish that the required intermediate effects occurred.

### Transition into final updates

Immediately after the repeated region, the following ordering is established:

- A 32-bit value beginning at fixed address 0xA9 is captured.
- A 32-bit value at offset 0x74 from four times the selected scalar is captured.
- A byte is written to fixed address 0x3A.
- A 32-bit value at state base plus 0x14 is captured.
- A 32-bit value at working base plus 0x04 is captured.

The byte written to fixed address 0x3A is the low eight bits of **eight times the adjusted scalar plus 0x30**. Under the stated bit-pattern interpretation, truncating the adjusted scalar before this byte calculation gives the same final byte.

The fixed-address write occurs before the captures at offsets 0x14 and 0x04. If it overlaps either later read, that read observes memory at its actual position in the sequence, not memory from before the write.

### Final memory updates and terminal invocation

The final region includes a byte store of 0x6C at working base plus 0x08, byte updates at offsets 0x09 and 0x0D, and a self-valued 32-bit store at state base plus 0x54.

Fixed address 0x67 receives the low byte of the captured value from 0xA9. A later read of that byte supplies fixed address 0x21. Further reads of 0x67 supply computed byte fields; these are not guaranteed to equal the earlier captured byte if intervening writes alias 0x67.

A byte written at working base plus 0x10 precedes a 32-bit write at that same starting address. Another byte store uses a right-shifted 32-bit signed value, with the shift count selected from the low eight bits of the working base. Counts of 32 or greater, and sign propagation for negative operands, remain target-dependent.

Two preceding 32-bit stores at offset 0x54 use the **captured global base**. A later 32-bit read at offset 0x54 uses the **working base**. These bases are not established equal or disjoint. The later read must therefore be described independently, not as a guaranteed read-back of either preceding store. Its captured result becomes a base for later byte and full-width updates.

Near completion:

- A 32-bit read at state base plus 0x04 supplies another address-bearing value.
- Twice that value receives a 16-bit store of 0x65.
- Reads at offsets 0x64 and 0x74 from that value supply captured terminal arguments.
- A computed field at offset 0x54 receives decimal 100.
- Additional linked 32-bit stores occur before the terminal invocation.

The terminal invocation has four displayed arguments:

1. Numeric value 0x72.
2. The 32-bit value captured from offset 0x64 of the address-bearing value read at state base plus 0x04.
3. The earlier 32-bit capture from state base plus 0x14.
4. The later 32-bit capture from offset 0x74 of that same address-bearing value.

Its target and actual transfer semantics are unresolved. The displayed trailing return does not prove that the destination returns normally.

## Side effects

The function is neither pure nor confined to storage named by its explicit inputs.

Visible effects include indirect invocations, fixed-address accesses, computed-address accesses, overlapping-width updates, repeated stores, and a terminal indirect transfer.

Ordering matters because:

- A write may overlap a subsequent read.
- Captured bases remain stable even if their original storage changes.
- Intermediate writes may be externally observable.
- A fault may expose only a prefix of the effect sequence.

No atomicity, volatility, synchronization, bounds enforcement, rollback, logging, exception object, or status protocol is established. If a dependency does not return or an access faults, no recovery path is visible. Earlier effects are not shown being undone.

## Dependencies

Only F-4d48e3af46ae has a resolved supplied function identity. The following opaque IDs designate unresolved sites or site collections, not verified distinct callees.

| Opaque ID | Role | Established boundary |
|---|---|---|
| F-U001 | Entry invocation | Target depends on incoming return-link state; receives three displayed arguments derived from the explicit inputs. |
| F-U002 | Interior invocation collection | Ordered indirect invocations consuming transformed arguments and producing single, paired, or secondary-channel values. |
| F-U003 | Terminal invocation | Receives four displayed arguments beginning with 0x72; destination and return behavior are unresolved. |

These labels establish no ownership, allocation, release, global-preservation, or error-signaling guarantees.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Entry truncation.** With second input 0x04000001 and 32-bit shift semantics, F-U001 receives that unchanged pattern and shifted companion 0x00000040.

2. **Early global capture.** If the write to fixed address 0x01 overlaps storage supplying the global at 0x05, later base-relative accesses still use the value captured before that write. Reloading the global afterward is not equivalent.

3. **Constant destinations may overlap.** If the selected scalar is zero and all accesses are supported, the 8-bit and 16-bit stores of 0x3A both begin at address zero, in that order. Disjoint destinations are not required.

4. **Repeated-region capture precedes fixed storage.** If the global-base storage overlaps the 32-bit destination beginning at 0x60, the repeated region uses the base captured before 0x20 is stored there.

5. **Fixed byte value and order.** If the adjusted scalar has pattern 0x00000001, the byte written to fixed address 0x3A is 0x38. It occurs after the reads at 0xA9 and the computed offset 0x74, but before the captures at state base plus 0x14 and working base plus 0x04.

6. **Independent offset-0x54 read.** If the captured global base and working base refer to nonoverlapping storage, stores at the former’s offset 0x54 do not determine the later read at the latter’s offset 0x54.

7. **Intermediate values matter.** The working-base destination at offset 0x20 receives 0x20, 0x2F, the zero-extended byte read, and 0x20. Its final value alone is insufficient evidence.

8. **Partial completion.** A fault after earlier stores does not require rollback or a status result. Neither is established.

9. **Terminal captures remain captures.** F-U003 receives the specified earlier and later captured values. Reloading all arguments from final memory is not equivalent when intervening writes changed that storage.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and semantic field names.
- Actual dependency identities, signatures, effects, and result-channel conventions.
- Complete interior invocation trace and repeated-group cardinality.
- Faithfulness of the represented indirect control flow to executable behavior.
- Storage width of the global read at fixed address 0x05.
- Target address arithmetic, signed overflow, signed shifts, and oversized shift counts.
- Byte order, alignment support, mapping of low addresses, and access atomicity.
- Object boundaries, aliasing relationships, lifetimes, and ownership.
- Fault delivery, exception propagation, and terminal return behavior.

Low-address accesses and extensive repetition do not independently establish corruption, deliberate obfuscation, or invalid execution.

## Evidence

**Established static evidence:** explicit input widths; indirect invocation structure; displayed arithmetic, masks, and result extraction; memory-access widths where specified; fixed-address effects; capture-before-write relationships; repeated-write patterns; and terminal argument provenance.

**Inferred intent:** structured-state manipulation is plausible from recurring offsets and linked writes. No stronger application-level interpretation is adopted.

**Unknowns:** absent dependency contracts, omitted global declarations, and unresolved target semantics prevent a complete executable specification. Those limits are retained rather than replaced with conventional assumptions.

No runtime tests, implementation execution, dependency inspection, or memory observations have been performed.
