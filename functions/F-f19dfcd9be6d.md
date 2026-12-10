<!-- Trusted provenance: F-f19dfcd9be6d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f19dfcd9be6d

## Purpose

F-f19dfcd9be6d performs an ordered sequence of indirect calls, transforms selected result fields, mutates memory through absolute and derived addresses, and ends with an unresolved indirect transfer.

An application-level purpose is not established. Small character-like constants do not establish text output, formatting, or serialization. Address-bearing stores do not establish a list, allocator, object model, or ownership protocol.

This contract distinguishes:

- **Established static evidence:** explicitly represented calls, value dependencies, access widths, and operation ordering.
- **Inferred intent:** possible interpretations, not behavioral requirements.
- **documented_only:** unresolved semantics or explicitly unenumerated detail.

All described behavior is conditional on execution reaching the relevant operation. The contract does not promise that dependencies return, memory accesses succeed, or the terminal transfer completes normally.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no explicit return value. No status code, output buffer, or returned object is established.

Implicit inputs include:

- Incoming return-link state used to derive the first indirect target.
- Other execution state potentially consumed by dependencies.
- Primary, paired, and secondary result channels from indirect calls.
- Memory contents at absolute, statically located, and derived addresses.
- The unresolved terminal target.

Absence of explicit parameters does not imply independence from caller state.

### Widths and arithmetic

| Representation | Width | Behavioral significance |
|---|---:|---|
| Byte | 8 bits | Stores retain the low eight bits. Unsigned reads yield 0–255. |
| Halfword | 16 bits | Constant stores affect two bytes. |
| Word | 32 bits | Used for addresses, fields, most results, and arithmetic. |
| Paired result | 64 bits | Numerically partitioned into low and high 32-bit words. |

Numerical low/high partitioning does not establish memory endianness.

Unsigned word shifts and masks establish bounded bit-field transformations. Where a 32-bit bit-pattern interpretation applies, left shifts discard bits beyond bit 31. Arithmetic involving represented signed values does not independently establish portable overflow semantics. Address multiplication, signed left shifts, and some signed right shifts therefore retain **documented_only** machine-level qualifications.

Byte-store examples below specify low-byte results conditional on the preceding arithmetic producing the stated word bit pattern.

### Preconditions and ownership

Successful traversal requires executable indirect targets and readable or writable memory for every reached access, including low absolute addresses. Alignment and calling-convention requirements must also be satisfied. No visible validation enforces these conditions.

No boundary-level allocation, release, retention, or ownership transfer is established. Dependencies may affect memory or ownership, but their contracts are unknown. Returned addresses must not be classified as owned, borrowed, consumed, or released solely from these call sites.

## Behavior

### 1. Indirect-call phase

The first target is derived from incoming return-link state plus 0xFFE. Subsequent targets are predominantly represented by code-location-derived values plus the same offset.

The visible control flow is a long, fixed sequence without a represented validation branch, retry loop, or error return. Dependencies may independently branch, fault, fail to return, or change global state.

Calls include operations with no explicit arguments, operations producing consumed results, and operations consuming transformed results or secondary result-channel state. A call without represented arguments is not established as pure; a call with an ignored result is not dispensable.

The first consumed paired result contributes:

- Its low word shifted left by eight bits.
- Its high word.
- Its high word shifted right by three bits using an unsigned interpretation.

Later calls consume retained high-word fields masked to 22 bits and shifted left by three or seven bits. Other represented transformations include low-24-bit selection, paired-result shifts by 34, 36, or 44 bits, and masks selecting fields of 11 through 22 bits at different sites.

Some transformed values occupy multiple argument positions. Explicit zero values remain zero through subsequent shifts. Secondary result channels are consumed even where no ordinary return signature explains them.

Locally retained results can survive intervening calls in the representation. This does not imply preservation of globals, pointed-to memory, or other execution state.

### 2. Entry into direct memory mutation

The following descriptive terms identify value provenance, not source identifiers or verified object types:

| Term | Meaning |
|---|---|
| Shifted base | A retained low result word shifted left by 25 bits. |
| Scaled base | A later primary result multiplied by 2²⁵. |
| Compact index | A primary result shifted left by eight bits, masked with 0x7FFF, then unsigned-shifted right by six bits. |
| Compact base | Twice the compact index. |
| Retained shifted word | Another primary result shifted left by eight bits and retained into the mutation phase. |
| Final pair | The last paired result before direct memory mutation. |

Under the 32-bit bit-pattern interpretation, the compact index is a multiple of four between 0 and 508, inclusive. The compact base is a multiple of eight between 0 and 1016. Ordinary heap-object assumptions are therefore unsafe.

The initial direct effects occur in this order:

1. A word store of the shifted base at final-pair high-word offset 0x14.
2. A byte store of that high word’s low byte at shifted-base offset 9.
3. A word store of the scaled base at final-pair low word multiplied by 256, plus 0x54.
4. A second byte store at shifted-base offset 9, now using the shifted base’s low byte.

The two byte writes are distinct effects separated by a word write.

Next, scaled-base offset 0x14 is cleared, an unsigned byte is read at scaled-base offset 5, compact-base offset 0x14 is cleared, and the byte is stored as a zero-extended word at scaled-base offset 0x34. A subsequent read of scaled-base offset 0x14 remains a read, not an assumed constant zero. An intervening derived write may overlap that location.

Compact-base offset 0x14 is cleared again. Two consecutive byte writes at compact-base offset 0x15 use the low byte of the word just read from scaled-base offset 0x14.

### 3. Early absolute effects and derived-address propagation

An unsigned byte is read from absolute address 0x05 and retained as an address base. After that read, absolute address 0x01 receives the compact base’s low byte. The byte-derived base’s offset 0x15 then receives the compact index’s low byte.

The scaled base receives a byte at offset 0x11 from the retained shifted word. A word store through the previously read offset-0x14 value intervenes before scaled-base offset 0x11 is written again with zero.

A word is then read at offset 0x54 from the byte-derived base. Call this the **loaded root word**. The same destination is subsequently overwritten with the earlier offset-0x14 read value. Later address derivations depend on the retained loaded root word, not on rereading that overwritten destination.

The following dependencies are particularly significant:

- Absolute address 0x54 receives a **word containing twice the loaded root word**, expressed as a one-bit left shift.
- That absolute store occurs between a compact-base offset-0x14 word write derived from the scaled-base-producing result and subsequent offset-0x14 writes of the loaded root word.
- After two byte writes at compact-base offset 0x15 using the low byte of four times the loaded root word, absolute address 0x15 receives the **compact base’s low byte**.
- These absolute writes do not copy the byte previously read at 0x05 and do not necessarily preserve earlier contents of overlapping regions.

The mutation phase repeatedly propagates loaded words into address-derived destinations. Important derived quantities include four and eight times the loaded root word, and twice words freshly loaded through offset 0x74.

Visible locations include byte offsets 1, 5, 9, 0x0D, 0x11, and 0x15, and word offsets 4, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. These establish access locations, not a common structure layout.

Repeated self-derived stores and consecutive identical stores remain separate represented operations. One compound store uses a word at compact-base offset 0x74 both as its value and as the basis of its destination address. Its physical read count and internal evaluation order are not independently established.

### 4. Constant stores and static-base acquisition

For the later phases, define:

- **Root-scaled base:** four times the loaded root word.
- **Biased base:** the root-scaled base minus 0x96.
- **Publication base:** four times the biased base.
- **Late link word:** the later word loaded at offset 0x74 from a base obtained by an unsigned byte read.
- **Doubled link base:** twice the late link word.
- **Quadrupled link base:** four times the late link word.

The unsigned-byte base used for the late link read comes from offset 5 of a word-loaded base. It is not interchangeable with an earlier byte read at the same nominal offset.

Constant 0x3A is stored as a byte at four times the late link word, as a halfword at eight times that word, and as a word at quadrupled-link-base offset 0x20.

Publication-base offset 0x20 then receives word writes in this order:

- 0x20.
- 0x2F.
- A zero-extended byte freshly read at publication-base offset 4.
- 0x20 again.

Only after this sequence is a separate statically located word read to obtain the **static base**. The absolute word write of 0x20 to address 0x60 follows that read. The static base must therefore reflect memory at its actual read point; it is not an entry-time constant or a value acquired after the 0x60 write.

### 5. Expanded repeated-store region

The initial group writes, in order:

- The quadrupled link base as a word at eight-times-loaded-root-word offset 0x54.
- The publication base’s low byte at static-base offset 0x19.
- The static base’s low byte at publication-base offset 0x11.
- Eight times the loaded root word as a word at static-base offset 0x34.

Subsequent expanded groups instead use eight times the biased base for the first destination’s base and for the final stored word. Their middle byte destinations and value sources remain as above.

Thus, the initial group differs in both its first destination provenance and its final word value provenance. It must not be merged into the later groups merely because particular inputs might make addresses coincide.

No runtime repetition condition is represented. This is a fixed expanded sequence, not an established data-dependent loop. Its exact multiplicity is **documented_only** in this contract; the description does not authorize reducing it to one write per destination.

### 6. Terminal reads, absolute-global dependencies, and transfer

Immediately after the expanded region, the represented order is:

1. Read a word at absolute address 0xA9 and retain it locally.
2. Read a word at quadrupled-link-base offset 0x74.
3. Write a byte at absolute address 0x3A.
4. Read a word at doubled-link-base offset 0x14.
5. Read a word at publication-base offset 4.

The absolute 0x3A write therefore intervenes between the offset-0x74 read and the later offset-0x14 and offset-4 reads. It cannot be moved past those reads without resolving aliasing.

The byte written at 0x3A is the low byte of **eight times the biased base plus 0x30**. The represented byte-sized intermediate does not change that low-byte dependency. This is not a constant 0x3A write: 0x3A is the destination address.

Subsequent mutations write the publication base’s low byte at doubled-link-base offset 0x0D, 0x6C at publication-base offset 8, and the static base’s low byte at publication-base offsets 0x0D and 9. A self-derived word store at doubled-link-base offset 0x54 follows.

The retained word from absolute 0xA9 now supplies its low byte to absolute address 0x67. The next represented operation reads a word at doubled-link-base offset 0x44. **Only after that word read is the byte at 0x67 read and written to absolute address 0x21.** The 0x21 value is therefore sourced from a fresh global byte read, not directly from the retained 0xA9 word.

The offset-0x44 word supplies a byte at publication-base offset 0x10 and a word at static-base offset 0x54. A variable right shift of that word supplies a byte at doubled-link-base offset 1. Its count is the publication base’s low eight bits. Signed right-shift semantics and counts outside 0–31 remain **documented_only**.

Static-base offset 0x54 is then overwritten with the publication base. A word read from publication-base offset 0x40 supplies a later word write at publication-base offset 0x10, replacing the earlier byte there if the accesses complete normally. Between that read and write, the retained publication-base offset-4 word is written at static-base offset 0x74.

After a word store of the doubled link base at static-base offset 0x44, the terminal phase contains two further, separately represented reads of absolute byte 0x67:

- The first supplies a byte write at publication-base offset 9. It is followed by a byte write at doubled-link-base offset 9 and a word write of the retained 0xA9 word at publication-base offset 0x44.
- A word read at publication-base offset 0x54 then occurs. The second fresh 0x67 read supplies another byte write at publication-base offset 9.

Neither read may be replaced with the retained low byte originally written to 0x67. Intervening derived stores can overlap 0x67; no disjointness or immutable-global guarantee is established. The two reads may consequently produce different values.

The retained quadrupled-link-base offset-0x74 word supplies low-byte writes at offsets 0x0D and 0x11 of later derived bases. The retained doubled-link-base offset-0x14 word is restored through a word store at doubled-link-base offset 0x54 and is also retained for the final transfer.

Later writes at publication-base offset 9 and offset 0x44 use the word freshly read from publication-base offset 0x54, rather than either global-byte value.

Finally, a word read at doubled-link-base offset 4 supplies the base for:

- A halfword store of 0x65 at twice that loaded word.
- Word reads at offsets 0x64 and 0x74.

A later derived offset-0x54 destination receives decimal 100 as a word. Another word read at doubled-link-base offset 0x64 supplies a subsequent destination base. The value read at the preceding base’s offset 0x64 is stored at that destination’s offset 0x54; the destination base is then stored as a word at twice that retained offset-0x64 value.

The terminal indirect transfer receives four represented arguments, in order:

1. 0x72.
2. The retained word read at offset 0x64 from the base loaded through doubled-link-base offset 4.
3. The earlier retained doubled-link-base offset-0x14 word.
4. The last word read at offset 0x74 from that same offset-4-loaded base.

A return is represented after the transfer. The actual target, dispatch convention, and normal-return behavior remain unresolved.

## Side effects

Established effects comprise ordered indirect calls and direct byte, halfword, and word memory accesses.

Absolute effects include byte writes at 0x01, 0x15, 0x21, 0x3A, and 0x67; a byte read at 0x05; repeated byte reads at 0x67; word writes at 0x54 and 0x60; and a word read at 0xA9. Their value dependencies and timing are specified above, not merely their addresses.

No independence is granted between absolute addresses, static storage, and derived destinations. Word accesses may overlap byte locations. Locally retained values remain distinct from later memory reads even when both originated at the same address.

No rollback, transaction, synchronization barrier, fault cleanup, or exception translation is represented. Earlier effects must not be assumed undone if execution stops.

Atomicity, physical bus transactions, volatile semantics, and concurrent visibility are not established. The function is not established as deterministic, idempotent, reentrant, or thread-safe.

## Dependencies

| Opaque dependency ID | Role | Established boundary behavior |
|---|---|---|
| F-u001 | Entry-state-derived target | First indirect invocation; target depends on incoming return-link state plus 0xFFE. |
| F-u002 | Subsequent indirect-target population | Fixed represented call order; selected sites consume zero to four explicit arguments and produce consumed result channels. |
| F-u003 | Terminal indirect target | Receives the four arguments specified in Behavior §6. |

These labels identify unresolved roles, not proven unique implementations. Sites grouped under F-u002 need not resolve to the same function.

No dependency is assumed to preserve globals, own or release memory, return normally, or provide a particular error protocol.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Unsigned extraction:** A paired-result high word of 0x80000008 contributes 0x10000001 when unsigned-shifted right by three. Sign extension would not match.

2. **Word-width truncation:** Shifting low word 0x12345678 left by eight yields 0x34567800 under the word interpretation, without carrying discarded bits into the high result word.

3. **Compact bounds:** When the compact-index-producing result’s low seven bits are all set, the compact index is 508 and the compact base is 1016. The direct absolute writes at 0x01 and later 0x15 each receive 0xF8 from that retained compact base.

4. **Absolute word dependency:** If the loaded root word is 0x1234, the represented one-bit shift supplies word value 0x2468 to absolute 0x54. It is not a byte store or a copy of the compact base.

5. **Scaled-and-biased byte:** If the loaded root word is 0x100 and the arithmetic is valid, the biased base is 0x36A. Eight times that base plus 0x30 is 0x1B80, so absolute 0x3A receives byte 0x80.

6. **Intervening mutation:** If absolute 0x3A overlaps bytes used by the subsequent derived offset-0x14 read, that read observes memory after the byte write. Acceptance must not require its pre-write value.

7. **Fresh global reads:** If the retained 0xA9 word ends in 0xAA, 0x67 initially receives 0xAA. If an intervening derived store later changes 0x67 to 0xBB, a subsequent offset-9 write sourced from 0x67 must use the fresh read value, not the retained 0xAA.

8. **Static-base timing:** If a publication-base offset-0x20 write overlaps the static base-address word, the subsequent static-base read consumes the resulting contents before the absolute 0x60 write.

9. **Overlapping widths:** The word copied from publication-base offset 0x40 to offset 0x10 may replace the preceding byte at offset 0x10. Both values need not remain independently present.

10. **Failure and transfer:** An inaccessible address has no represented error result or rollback requirement. If the terminal transfer is reached, its first argument is 0x72; that does not establish character output or successful completion.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose, units, and data model.
- Indirect target identities and complete calling conventions.
- Secondary result-channel interpretation.
- Dependency memory, ownership, error, and termination contracts.
- Signed overflow, signed shifts, and out-of-range variable-shift behavior.
- Endianness, alignment, memory mapping, and atomicity.
- Complete alias relationships and compound-expression physical access order.
- Exact multiplicity of the expanded store groups, not enumerated here.
- Terminal dispatch semantics and actual return behavior.
- Fault handling outside this function.

Link maintenance, field packing, and character emission are possible interpretations only.

## Evidence

This contract is based solely on the supplied static representation. No implementation access, dependency inspection, binary inspection, runtime execution, or tests have been performed.

Established evidence includes explicit access widths, constants, retained-value dependencies, successive memory operations, and terminal argument provenance. In particular, it distinguishes the intervening 0x3A write, the retained 0xA9 word, the three later 0x67 byte reads, and the timing of static-base acquisition.

The representation does not establish application intent or complete machine semantics. This is a behavioral contract with explicit limits, not a claim of verified executable equivalence.
