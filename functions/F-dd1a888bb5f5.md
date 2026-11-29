<!-- Trusted provenance: F-dd1a888bb5f5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dd1a888bb5f5

## Purpose

F-dd1a888bb5f5 dispatches on address alignment, a 32-bit discriminator, and an 8-bit selector. Represented operations include masked-value preparation, header processing, record updates, marker handling, slot initialization, coordinate aggregation, diagnostics, and name lookup.

These are established local behaviors, not an established unified application purpose. Transfers between incompatible apparent state models, unresolved indirect control flow, and invalid-instruction terminations prevent a complete executable interpretation. Whole-function coherence remains **documented_only**.

This contract describes static evidence. No runtime tests have been performed.

## Interface

### Explicit argument and descriptor

The explicit argument is a 32-bit descriptor address.

| Byte offset | Width | Represented use |
|---|---:|---|
| `+0x04` | 32 bits | Value for masking and byte reversal |
| `+0x08` | 8 bits | Zero-extended selector |
| `+0x0c` | 32 bits | Subtraction operand |
| `+0x14` | 32 bits | Subtraction operand |
| `+0x20` | 32 bits | Address and alignment operand |
| `+0x24` | 32 bits | Address and arithmetic operand |
| `+0x28` | 32 bits | Discriminator |
| `+0x34` | 32 bits | Mask or path-specific state |
| `+0x38` | 32 bits | Mask or path-specific state |

The difference between fields `+0x14` and `+0x0c` is used directly as 32-bit state. No division by an element size is represented.

There is no established descriptor-size, version, null, or general bounds check. Invocation requires the storage actually accessed by the selected path to be valid.

### Additional inputs and result

Effective inputs include incoming register and stack state, output addresses, fixed-address storage, table-base globals, and dependency secondary results. Their complete calling conventions remain **documented_only**; the descriptor alone does not define a valid invocation.

The represented result is 64 bits. “High half” and “low half” denote numeric 32-bit halves, not memory byte order. Their meanings vary by path.

Addresses and ordinary values are 32 bits; byte accesses are 8 bits. Coordinate counts and contour boundaries include signed 16-bit values. Explicit byte reversal reverses four bytes; complements cover 32 bits. Width-limited unsigned arithmetic must not be replaced by unbounded arithmetic. Signed-overflow fidelity and arithmetic outside valid objects remain unresolved.

### Table-global inputs

Two additional 32-bit global locations contain table bases:

- `0x080db5b0`: coordinate category-string table base.
- `0x080d4360`: name-lookup table base.

Their contents, pointed-to storage, and mutability are effective inputs. Neither table is established as immutable. The exact capture and reuse points are specified below.

## Behavior

### Initial reads and aligned dispatch

Initial descriptor reads occur in this order: `+0x20`, `+0x24`, the difference involving `+0x14` and `+0x0c`, `+0x04`, `+0x28`, `+0x38`, then `+0x34`. The subtraction operands have no established relative read order.

Aligned processing requires both addresses’ low two bits to be clear. With a nonzero discriminator, four times that discriminator is subtracted from the second address, followed by another alignment check. Subtraction of a multiple of four preserves these low bits under 32-bit modular arithmetic, but the second check is represented explicitly.

#### Zero discriminator

The function intersects the two masks, masks field `+0x04` with that intersection, and complements the intersection.

A selector outside `0`–`7` returns the byte-reversed complemented mask in the high half. The low half comes from a second selector-byte read. Dispatch and returned selectors can therefore differ if descriptor storage changes.

Every selector within `0`–`7` forms a source address from the byte-reversed masked value with its least-significant byte cleared. Accesses are ordered:

1. Read its first byte and write it to `0xff00`.
2. Read its second byte and write it to `0xff01`.
3. Read `0xff01` again.

That final read is zero-extended and retained as pointer-valued state; it is not replaceable by the preceding source value without a stability assumption.

The continuing source address is the transformed address plus two, and the destination is `0xff02`. Remaining-length state is the masked value’s bits `16`–`23`, moved into bits `8`–`15`, minus two. Processing then enters the shared threshold/completion transition.

#### Nonzero discriminator

The function prepares byte-reversed fields and reads the selector once. An out-of-range selector returns discriminator-high and selector-low.

- **Selectors `0/4`:** Enter immediate completion. Subtracting seven from either zero-extended selector is negative without signed overflow, so neither completion-byte nor marker storage is read first.
- **Selectors `1/5`:** Enter the copy-like region using retained length state, without initial marker inspection.
- **Selectors `2/6`:** Call an unresolved indirect dependency with visible argument zero and return its 64-bit result.
- **Selectors `3/7`:** Enter header processing. Selector `7` initially enables iteration; selector `3` initially bypasses it.

Each entered header iteration calls F-53f562e7a509 twice with separate stack outputs, then F-b8423e1f4b9c with a stack buffer and visible size `0x14`.

Comparisons occur against `HeaderKey`, `HeaderSeed`, `EncryptedBlocks`, and `CPUType`, in that order, stopping at the first zero result. Any zero selects a two-argument F-b8423e1f4b9c call. Skipped comparisons must remain skipped because their effects are unknown.

If all comparisons are nonzero, an unsigned total-versus-limit test can end iteration. Otherwise F-674655f0e759 and F-c019388e82bf are called. Continuing paths increment progress, test a signed bound, and may call F-4dae6fdf8946 before deciding whether to repeat.

The result combines retained low-half state with high-half state originating from the discriminator or dependency secondary results. The different visible argument shapes for F-b8423e1f4b9c do not establish one universal signature.

### Fallback processing

Fallback rereads descriptor fields in this order: `+0x28`, `+0x20`, `+0x24`, `+0x38`, `+0x34`, selector `+0x08`, then the difference involving `+0x14` and `+0x0c`. Relative ordering of the two subtraction operands remains unspecified.

Earlier reads cannot replace these accesses. No coherent descriptor snapshot is established.

#### Zero discriminator

Field `+0x04` is reread and masked. An out-of-range selector returns the **unreversed** complemented mask in the high half and the cached fallback selector in the low half.

Selectors `0/4`, `1/5`, and `2/6` enter interconnected record-update regions:

- Separate F-c223c8c1cf8e results contribute byte components to assembled words.
- Separate F-c19b4c0cb7f7 results contribute halfword components.
- F-38272e1956e5 receives an updated, byte-reversed 32-bit value.
- F-192d46d1d024 receives an updated, byte-swapped halfword for record offset `0x0e`.
- Checks involve `0xff00`, available-size state reduced by `0x14`, and count state.
- Some failures select signed status `-50`.

Repeated calls remain distinct observable operations. Their results need not agree. Record-base initialization, traversal bounds, and initial status remain **documented_only**.

Selectors `3/7` enter diagnostics and indexed-object traversal. Selector `7` initially chooses one diagnostic form; selector `3` chooses another. F-10b760faca36 supplies a signed termination comparison, and its full result is returned on termination. F-6bbddce1b930 retrieves indexed objects; F-2eb743f270d1 classifies their first word. Classification `0xa4` emits an intermediate diagnostic and continues scanning; `0xa5` selects one diagnostic form for the next outer iteration.

Collection stability, object ownership, and index validity are not established.

#### Nonzero discriminator

The function forms an address from field `+0x24` minus four times the reread discriminator.

The selector is zero-extended from a byte, so subtracting seven cannot overflow signed 32-bit arithmetic. Consequently:

- **Selectors `0/4`:** Reach invalid-instruction termination without executing the software interrupt.
- **Selectors `2/6`:** Store zero through incoming byte-address state, then reach invalid-instruction termination. The coprocessor operation is not executed.

These are not ordinary error returns. A failed preceding store can prevent arrival at the termination.

An out-of-range selector returns discriminator-high and selector-low. Selectors `3/7` enter name processing.

For selectors `1/5`, every initial pair-loop condition evaluation reads the 32-bit global at `0xff20`, then the 32-bit global at `0xff18`, including the final evaluation that rejects another iteration.

Each entered body passes two consecutive words to F-062e6c77d9d0. Nonzero immediately selects failure handling. Otherwise the pair address advances eight bytes and loop-control state changes.

Subsequent record processing uses the values captured by the final condition evaluation. Dependency calls do not implicitly refresh them. After each completed record, the captured address advances `0x10` and its remaining count decreases by one.

F-cc8b1f257eed examines up to three auxiliary operands, stopping at the first nonzero result. Depending on count and results, F-5e2345d8f7b1 may receive address `0xff18`. F-277c3b9f6f6a examines up to three operands, stopping at a nonzero low-half result.

Nonzero status calls F-4457a9a44a68, then stores the saved status at `0xff0004`; the diagnostic result is returned. Successful terminal paths preserve the selected dependency result’s high half and clear its low half.

### Shared completion and marker processing

After aligned-zero preparation or a copy-like call, the updated source-address difference is compared unsigned with a stack-provided threshold. If at least the threshold, byte `1` is written to `0xff0000`.

Only then is completion considered:

- Remaining length zero selects completion without reading `0xff0000`.
- Remaining length with bit `31` set also selects completion without that read.
- Remaining length `1` through `0x7fffffff` reads the completion byte. Nonzero completes; zero proceeds to marker inspection.

Thus a threshold-triggered write can precede a genuine read of the same location.

Completion stores a 32-bit source difference through the first output address, then a destination difference through the second. It rereads the first output, compares it unsigned with the threshold, and conditionally writes byte `1` to `0xff0000`. It returns threshold-high and zero-low. Output aliasing matters; the earlier threshold test does not replace this reread and comparison.

Marker inspection loads a 32-bit source word and tests its low byte for `0xff` through signed-byte conversion. Mismatch returns low half `1` with retained high-half state. A matching prefix leads to two separate reads of source byte `+1` before marker dispatch.

The default marker branch reads byte `+3` before byte `+2`. Requested length is the bitwise OR of the first byte plus two and the second byte shifted left eight—not generally a conventional assembled halfword plus two.

The copy-like region selects the unsigned lesser of requested and remaining lengths, calls an unidentified dependency with visible destination and source arguments, advances both addresses, decreases remaining length, and stores the uncopied requested remainder through an incoming address. Its complete length interface remains **documented_only**.

### Shared slots: claim, guarded initialization, and return

The search examines byte flags at offset `+0x0c` of apparent `0x18`-byte slots, with visible index limit `15`. A zero flag selects a slot and causes a byte-`1` flag write before entering initialization. Other transfers can enter initialization without performing that claim.

**Initialization is guarded by an explicit nonzero selected-address test.** Only a nonzero address receives these ordered effects:

1. Store the same 32-bit value at offsets `0`, `8`, and `4`, in that order.
2. Call F-a0f78003cb6f.
3. Store its low 32-bit result at `+0x10`.
4. Store a byte at `+0x14`.

For this nonzero path, the return contains the selected address in the low half and the dependency result’s high half.

A zero selected address skips the entire initialization block, including the dependency call. It returns zero-low with **retained high-half state**, not necessarily dependency-derived state.

The preceding flag write is outside this guard. If a selection computes address zero and that earlier write completes at address `0x0c`, the later nonzero guard still skips initialization. No caller requirement establishing a nonzero selection is supplied. Search exhaustion also does not establish a conventional null result; retained state supplies the address subsequently tested.

### Coordinates and category-table accesses

Coordinate processing uses two-word entries, signed 16-bit counts and contour boundaries, and category-dependent maximum or minimum selection of the second coordinate.

At each reached category iteration, the category advances and a signed upper-limit test against five occurs. If processing continues, the function reads the table base from `0x080db5b0`, then reads the indexed 32-bit category-string pointer from that table.

That string pointer and its endpoint twelve bytes later are captured for the current category. The table global and pointer entry are not reread for each character. The string bytes are different: each eligible iteration reads the current byte, stopping at zero or after twelve positions. Each entered character iteration calls F-c841521529ba and, when its low result is nonzero, F-1422394ed772.

Later character checks occur after those calls. Mutations to future string bytes can therefore affect the same category scan. Replacing the table global or its pointer entry does not by itself redirect the already captured current string; a later category selection references the global again. Pointer validity and dependency preservation are not established.

When qualifying coordinate data exists, grouping tests unsigned 32-bit coordinate difference plus five against eleven. This must not be replaced unconditionally by an unbounded absolute-distance test. Two-bit endpoint flags partition observations into temporary collections. F-7a2e6d537fd4 processes both collections; sorting is inferred intent.

Middle-position entries contribute to apparent `0x1c`-byte aggregate records. The aggregate count increments before later record-field writes. Capacity and temporary-buffer sufficiency remain unknown.

### Names and name-table accesses

The initial hexadecimal path uses retained state, including an address formed by negating the discriminator. A conventional scan beginning at the descriptor source is not established.

An alternative enabled by retained state `0x75` starts one byte after the source. It accepts at most six hexadecimal digits: decimal digits and uppercase `A`–`F`, not lowercase. At least four accepted digits are required.

A qualifying sequence followed by zero returns the accumulated 32-bit value zero-extended. A following period places that byte in bits `32`–`39` above the value, then XORs the full result with `0x80000000`.

Otherwise, a period strictly after the first source byte selects F-b7dba3234669 with source and period addresses; its full result is XORed with `0x80000000`.

Without a qualifying period, table lookup is attempted only after the represented nonnull/nonempty condition. Earlier source dereferences mean this is not entry-level null safety.

Name-table reads are not one immutable snapshot:

- The function reads the base from `0x080d4360` and reads its byte at offset `1`. That count is captured as the initial binary-search upper bound.
- Each binary-search iteration references the global base to locate a two-byte offset entry at table offset `2` plus twice the midpoint.
- The entry encodes a high-byte-first 16-bit offset. Forming its target node address references the global base again.
- After selecting a node, traversal retains node and offset-list addresses. Each child candidate’s encoded offset is added to another reference to the global base.

These are explicit global references, not proof of distinct physical loads under every execution model. Within an expression, the relative order of offset-byte accesses and the base reference is not established. The representation nevertheless provides no basis for replacing all references with one captured base. The count is not automatically refreshed when the base changes.

Traversal compares seven-bit character values and uses high-bit control markers. A successful leaf puts two result bytes in the low half and repeats the first result byte in bits `32`–`39`. Failure returns scan-end-address-high and zero-low.

## Side effects

Observable effects include descriptor rereads, table-global and pointed-table accesses, fixed-address accesses, output writes, slot claims, guarded initialization, aggregate-count changes, diagnostics, and dependency calls.

No allocation, release, ownership transfer, pointer-retention rule, global-preservation guarantee, synchronization, or rollback guarantee is established. Unknown dependencies may modify globals or pointed storage. Earlier effects can remain after failure, nonreturning calls, or abnormal termination.

The slot-address guard protects only its initialization block; it neither reverses nor validates an earlier flag write.

## Dependencies

| Represented role | Opaque IDs |
|---|---|
| Word/halfword access-like operations | F-c223c8c1cf8e, F-c19b4c0cb7f7, F-38272e1956e5, F-192d46d1d024 |
| Header processing | F-53f562e7a509, F-b8423e1f4b9c, F-674655f0e759, F-c019388e82bf, F-4dae6fdf8946 |
| Slot initialization | F-a0f78003cb6f |
| Coordinate processing | F-c841521529ba, F-1422394ed772, F-7a2e6d537fd4 |
| Indexed-object traversal | F-10b760faca36, F-6bbddce1b930, F-2eb743f270d1 |
| Diagnostic/output-like operations | F-912957aafb79, F-0007b350d595, F-c41edb0b0b5e, F-c232173e7420, F-4457a9a44a68 |
| Pair/record processing | F-062e6c77d9d0, F-cc8b1f257eed, F-5e2345d8f7b1, F-277c3b9f6f6a |
| Dotted-name processing | F-b7dba3234669 |

The comparison, copy-like, and unresolved indirect dependencies have no supplied opaque IDs. Their identities and complete contracts remain **documented_only**.

## Acceptance examples

These are conditional static cases, not executed tests.

1. **Aligned default:** Stable selector `8`, zero discriminator, aligned addresses, and masks `0x11223344` and `0xffffffff` produce `0xbbccddee00000008`. An unaligned first address instead selects fallback and produces `0xeeddccbb00000008`.

2. **Immediate completion:** Aligned nonzero selector `0`, threshold `20`, and valid nonaliasing outputs receiving `25` and `7` cause both stores before the first-output reread, then write completion byte `1`. Return: `0x0000001400000000`. No preceding completion or marker read occurs.

3. **Completion access gating:** Remaining length zero or `0x80000000` skips the completion-byte read. Remaining length one performs it after the preliminary threshold comparison and possible write.

4. **Determined abnormal exits:** Fallback nonzero selector `4` reaches invalid-instruction termination without a software interrupt. Selector `6` first performs its zero-byte store, if possible, and executes no coprocessor operation.

5. **Comparison short circuit:** Nonzero `HeaderKey` followed by zero `HeaderSeed` skips the remaining comparisons and selects the two-argument F-b8423e1f4b9c call.

6. **Nonnull partial initialization:** If a nonzero selected slot reaches F-a0f78003cb6f and that call does not return, stores at `0`, `8`, and `4` have occurred; stores at `+0x10` and `+0x14` have not.

7. **Null initialization:** A zero selected address causes no initialization stores and no F-a0f78003cb6f call. The low return half is zero; the high half retains its entering state. Any preceding slot-flag write remains a separate effect.

8. **Captured pair-loop globals:** Later dependency mutations of `0xff20` or `0xff18` do not themselves refresh record-processing state captured by the final pair-loop condition.

9. **Mutable category string:** If a coordinate dependency changes a not-yet-read byte in the captured string to zero, a subsequent character check can stop there. Changing only the table’s pointer entry does not redirect that current scan.

10. **Name-table base references:** A changed table-base global does not refresh the captured count. Later represented base references can nevertheless use the changed base for offset entries or node addresses; coherent-table behavior requires additional environmental guarantees.

11. **Hexadecimal results:** With the alternative gate satisfied, `0041` followed by zero returns `0x41`; followed by a period, it returns `0x0000002e80000041`. A dotted-name dependency result `0x1234567800000041` becomes `0x1234567880000041`.

## Uncertainties

The following remain **documented_only**:

- Whole-function executability and unresolved transfers.
- Incoming register, stack, output-address, and secondary-result conventions.
- Dependency signatures, preservation, ownership, and termination behavior.
- Fixed-memory mappings, table schemas beyond observed accesses, capacities, and concurrency.
- Whether repeated global references become separate physical reads.
- Effects of invalid-instruction termination in the execution environment.
- Signed-overflow and out-of-object arithmetic fidelity.
- Application meanings of selectors, statuses, categories, thresholds, and return halves.
- Memory byte order beyond explicit byte assembly.

Unknown table mutability does not justify immutability assumptions. Unknown caller requirements do not justify removing the selected-address guard.

## Evidence

The evidence is the supplied static representation and opaque dependency mapping, not prior prose or reviewer assertions.

Established claims concern represented widths, bounded selector arithmetic, explicit accesses, short-circuit conditions, calls, stores, guards, and result packing. In particular, the slot initialization block has an explicit nonzero-address condition; coordinate processing captures a category-string pointer across dependency calls; name processing captures its initial count while referencing the table-base global again during search and traversal.

Copying, sorting, diagnostics, and decoding are inferred intent labels. No implementation access, external documentation, runtime execution, or tests were used.
