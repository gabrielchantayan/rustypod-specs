<!-- Trusted provenance: F-0a746aff6b5d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0a746aff6b5d

## Purpose

F-0a746aff6b5d accepts four 32-bit words, performs an ordered sequence of unresolved indirect invocations and numeric transformations, then reads and mutates memory using byte-, halfword-, and word-width accesses. It ends with an unresolved indirect transfer carrying four explicit arguments.

No application-level purpose is established. Repeated offsets and character-like constants do not establish formatting, allocation, object initialization, or protocol encoding.

This contract distinguishes:

- **Established static evidence:** accesses, transformations, and ordering explicitly represented in the supplied material.
- **[INFERENCE]:** interpretations that are not acceptance requirements.
- **documented_only:** behavior whose semantics or completeness remain unresolved.

All later behavior is conditional on execution reaching it. An unknown dependency may change memory, invalidate storage, fail, or not return.

## Interface

### Explicit inputs

| Position | Width | Established treatment |
|---|---:|---|
| First | 32 bits | Passed unchanged to F-U001. No pointer, scalar, or ownership interpretation is established. |
| Second | Unsigned 32 bits | Passed unchanged to F-U001. A separate logical right shift by two supplies later transformations. |
| Third | 32 bits | Passed unchanged to F-U001. Its meaning is unresolved. |
| Fourth | Unsigned 32 bits | Logically shifted right by two before being passed to F-U001. |

The explicit arguments are not the complete execution context. Selection of the first indirect target also depends on incoming machine control state. Subsequent operations depend on primary and secondary dependency results, global storage, and memory reached through calculated addresses.

### Outputs and completion

No explicit return value is represented.

The final unresolved transfer, F-U003, receives four words in this order:

1. `0x72`;
2. a late memory-derived word;
3. a saved word previously read from a late doubled base at offset `0x14`;
4. a late word read through another memory-derived base at offset `0x74`.

A return follows the represented transfer, but ordinary completion is not established independently of that transfer’s actual control-flow semantics.

There is no represented success flag, error code, output length, or exception interface.

### Preconditions and ownership

Progress through the represented path requires executable indirect targets and valid memory accesses at every reached address and width. The environment must supply applicable address-space, alignment, byte-order, and calling-convention rules.

These are execution preconditions, not checks performed by the routine. Calculated addresses may be zero or close to zero.

No resolved dependency contract establishes allocation, retention, release, ownership transfer, or lifetime extension. Inputs and calculated addresses must not be assigned borrowing or consuming semantics without further evidence. Unknown callees must not be assumed to preserve globals or keep referenced memory alive.

## Behavior

### Numeric model

The representation uses 8-, 16-, 32-, and 64-bit quantities. A byte is eight bits, a halfword is 16 bits, and a word is 32 bits.

Explicit unsigned right shifts are logical. Explicit byte reads used as unsigned quantities are zero-extended. Narrow writes retain only the low eight or 16 bits of their supplied values.

For describing apparent word arithmetic, this contract uses a **conditional 32-bit machine-word model**: left shifts, additions, and multiplication retain the low 32 bits. The representation also contains signed arithmetic and signed shifts. Their exact executable semantics, including overflow and exceptional shift counts, remain **documented_only** where the machine behavior is not independently established.

Consequences under that model include:

- Left shifting a word by eight discards its original upper eight bits.
- Left shifting and subsequently right shifting need not recover the original value.
- Multiplication by \(2^{25}\) retains only the original low seven bits.
- A byte write of an address-like word writes its low byte, not a complete pointer.
- Extracting low and high words from a represented 64-bit result is a numeric operation; it does not establish memory byte order or a public 64-bit return type.

### Entry and indirect invocations

F-U001 receives the first three inputs unchanged and the fourth input logically shifted right by two. Independently, the second input logically shifted right by two is retained for later processing.

An extensive fixed-order family of indirect invocations, classified here as F-U002, follows. Some sites have no explicit arguments in the representation; others receive one to four words. Missing explicit arguments do not establish that a target is argument-free at the machine level.

The represented transformations include:

- Capturing single-word results and low/high parts of paired results.
- Shifting captured words left by eight and by other fixed amounts.
- Extracting upper portions of represented 64-bit results using logical shifts by 36 or 44.
- Applying masks including `0xffffff`, `0x1fffff`, `0xfffff`, `0x7ffff`, `0x3ffff`, `0x1ffff`, `0x1fff`, and `0x7ff`.
- Passing explicit zero words at selected sites.
- Reusing saved values across intervening invocations.
- Using secondary machine-result words whose complete production contracts are unavailable.

An early transformation shifts the reduced second input left by 20. Under the word model, only the reduced input’s low 12 bits survive. Another argument masks those same 12 bits and shifts them left by 16. These arguments therefore depend on original second-input bits 2 through 13.

This does not establish whole-routine independence from the other second-input bits: F-U001 receives the full original word.

No conditional branch or loop is represented in this phase. Its straight-line appearance does not guarantee completion or make invocation sites interchangeable. The dependencies’ semantic effects remain **documented_only**.

### Values governing the direct-access phase

The following descriptive names identify numeric values, not source identifiers or object types:

| Descriptive value | Established derivation |
|---|---|
| **Earlier paired-result high-bit base** | Low word of an earlier paired result, shifted left by 25. |
| **Later single-result high-bit base** | A later, independently obtained single-word result multiplied by \(2^{25}\). |
| **Small index** | Another single-word result shifted left by eight, masked with `0x7fff`, then logically shifted right by six. |
| **Doubled-index base** | Twice the small index. |
| **Saved single-result shifted word** | A separately captured single-word result shifted left by eight before the final paired result. |
| **Final paired-result shifted base** | Low word of the last paired result before direct accesses, multiplied by 256. |
| **Final paired-result high word** | High word of that last paired result. |

The two high-bit bases are independent. The earlier paired-result high-bit base must not be substituted for the later single-result high-bit base, or conversely. Unknown dependency results provide no equality guarantee.

Under the conditional word model, each high-bit base is a multiple of \(2^{25}\), including zero. The small index equals four times the low seven bits of its producing word: it is a multiple of four from 0 through 508. The doubled-index base is a multiple of eight from 0 through 1016.

### Initial direct mutations

The initial word write targets the final paired-result high word plus `0x14` and stores the earlier paired-result high-bit base.

The first byte write at offset nine uses the **earlier paired-result high-bit base** as its address base and stores the low byte of the final paired-result high word. A word write then places the **later single-result high-bit base** at the final paired-result shifted base plus `0x54`. The earlier base’s offset-nine byte is subsequently overwritten with the low byte of the earlier base itself.

Under the conditional word model, that second offset-nine byte value is zero because the earlier base is divisible by \(2^{25}\). This does not make the preceding byte write removable.

The next group uses the **later single-result high-bit base**, not the earlier base:

- Its word at offset `0x14` is cleared.
- Its byte at offset five is read.
- After a word clear at the doubled-index base plus `0x14`, the captured byte is written as a zero-extended word to the later high-bit base plus `0x34`.
- Its word at offset `0x14` is then read again.

The later read is not unconditionally specified as zero. Intervening accesses can alias the cleared location.

Another clear at the doubled-index base plus `0x14` precedes two byte writes at that base plus `0x15`, each using the low byte of the captured word. The byte field overlaps the cleared word. Byte order and aliasing affect the combined memory representation.

### Global, linked, and scaled accesses

The routine next reads a low-address global datum and uses its represented converted value as a base. It writes low-address global byte storage and performs additional byte writes at offsets `0x11` and `0x15`, together with word writes at offsets `0x24`, `0x34`, and `0x54`.

A word at the global-derived base plus `0x54` is captured before that location is overwritten. The captured value subsequently supplies addresses and values scaled by two, four, and eight.

Reads at offset `0x74` feed later writes through linked addresses. Repeated reads of a location must not be treated as a single cached observation without an independent stability guarantee. Where separate reads contribute to a store’s address and value, a relative order between those reads is not established merely by their participation in the same represented operation.

Several writes place a base value into its own offset-`0x24` field. This establishes neither a self-linked list nor any other typed structure.

The scaled-access region includes word reads at offsets `0x04`, `0x64`, and `0x74`. One address chain starts with an unsigned byte read at offset five; the resulting value is used directly as a base for a word read at offset `0x74`. It is not expanded into an assumed pointer field.

Repeated offset-five byte reads remain distinct observations because intervening mutations may alias their storage.

### Constant writes and repeated mutations

The value `0x3a` is written at three separately calculated destinations using byte, halfword, and word widths. The word-width destination includes an offset of `0x20`; these stores do not establish a character stream.

A subsequent scaled base is derived after subtracting decimal 150 from an earlier scaled value. Its word at offset `0x20` receives, in order:

1. `0x20`;
2. `0x2f`;
3. a zero-extended byte read from that base plus four;
4. `0x20` again.

The byte read precedes the third write. The four writes cannot be replaced in this contract by their final value. A separate low-address global word also receives `0x20`.

A long straight-line region then repeats a four-access mutation pattern:

- A word write at a scaled base plus `0x54`.
- A byte write at a global-derived base plus `0x19`.
- A byte write at another scaled base plus `0x11`.
- A word write at the global-derived base plus `0x34`.

The initial related group uses an unadjusted scaled base and corresponding stored value. Subsequent groups use values derived from the adjusted quantity. That initial group must not be conflated with the following repetitions.

The repeated accesses retain their observable order even when their values recur. Aliasing or access-sensitive memory can distinguish them. This document does not enumerate a complete counted trace; acceptance of exact trace equivalence remains **documented_only**.

### Late captures, saved-word write, and terminal transfer

After the repeated region, the routine captures words from global and calculated storage. A **late doubled base**, derived earlier by doubling a linked memory-derived word, is important to this phase.

A word is saved from the late doubled base plus `0x14`. Later, after intervening writes to the destination, that saved word is written to the late doubled base plus `0x54`.

This is a **saved-word write between different offsets**. It does not establish restoration of the destination’s previous contents. Equality between the source field’s captured value and the destination’s earlier contents is unresolved.

Other late mutations include:

- A byte write of `0x6c` at a scaled base plus eight.
- Low-byte writes at offsets nine, `0x0d`, `0x10`, and `0x11`.
- Word writes at offsets `0x10`, `0x44`, `0x54`, and `0x74`.
- Reads and writes involving low-address global byte storage.
- A halfword write of `0x65` at twice a memory-derived word.
- A word write of decimal 100 at another memory-derived base plus `0x54`.

The byte write at the late doubled base plus one uses a signed right shift of a captured word. Its shift count is the low byte of a scaled address-like value. Negative operands and counts of 32 or more have **documented_only** results; no shift-count masking rule is assumed.

Repeated late uses of global byte storage must not automatically be replaced with the originally captured byte. Intervening writes may alias that storage.

The final portion reads a word through the late doubled base at offset four, uses it for subsequent halfword and linked-word accesses, and captures another word at offset `0x74`. A word from offset `0x64` supplies the second explicit argument of F-U003.

Immediately before F-U003, another linked word is stored at twice that second-argument value. F-U003 then receives `0x72`, the second-argument value, the saved word from the late doubled base plus `0x14`, and the late offset-`0x74` capture. No rollback is represented.

## Side effects

The routine has a broad, nontransactional mutation surface.

Established access widths are one, two, and four bytes. Represented field offsets include `0x01`, `0x04`, `0x05`, `0x08`, `0x09`, `0x0d`, `0x10`, `0x11`, `0x14`, `0x15`, `0x19`, `0x20`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, and `0x74`.

These offsets do not define one structure layout. Bases change, some derive from narrow values, and fields may overlap. Global storage also has represented overlapping views; distinct symbolic uses must not be assumed disjoint.

Ordering matters because later addresses can depend on already modified storage, narrow writes can overlap word fields, and repeated accesses can be observable independently of final contents.

No bounds checks, null checks, alignment checks, retries, or compensating action are represented. A failing access or nonreturning dependency may leave partial mutations. The actual fault mechanism is **documented_only**.

## Dependencies

Only F-0a746aff6b5d has a supplied resolved function identity. The following opaque IDs classify unresolved invocation roles, not proven distinct target identities.

| Opaque ID | Role | Unresolved properties |
|---|---|---|
| F-U001 | Initial indirect invocation | Target selection, incoming control state, result convention, side effects, ownership, completion |
| F-U002 | Ordered intermediate invocation family | Distinct target count, signatures, primary and secondary results, global mutations, memory lifetime effects |
| F-U003 | Final unresolved transfer | Target identity, call-versus-jump semantics, side effects, completion |

Different F-U002 sites must not be equated without evidence. No dependency is assumed pure, globally preserving, memory-lifetime preserving, or normally returning.

## Acceptance examples

These are conditional static examples, not executed tests.

### Unsigned entry reduction

If the fourth input is 7 and F-U001 is reached, its fourth explicit argument is 1. For `0xffffffff`, that argument is `0x3fffffff`. Signed division or rounding upward would not conform.

### Retained second-input bits

For a second input of 4, the reduced value is 1. The early left-by-20 argument is `0x00100000`; the separately masked left-by-16 argument is `0x00010000`.

For a second input of `0x4000`, both arguments are zero under the word model. Whole-routine equivalence to a zero second input does not follow.

### Independent high-bit bases

Suppose the earlier paired result’s low word is 1 and the later single-word result is 2. Under the conditional word model:

- The earlier paired-result high-bit base is `0x02000000`.
- The later single-result high-bit base is `0x04000000`.

The initial offset-nine byte writes target `0x02000009`. The clear at offset `0x14`, byte read at offset five, and zero-extended word write at offset `0x34` use `0x04000014`, `0x04000005`, and `0x04000034`, respectively.

Using one base for both groups would violate their independent provenance.

### Small-index boundary

If the small-index producer has low seven bits all set, the index is 508 and its doubled base is 1016. Accessibility of resulting addresses is a separate precondition.

### Narrow values and sequential overwrites

A byte write supplied with `0x12345678` writes `0x78`, not the complete word.

For the offset-`0x20` overwrite group, conformity requires all four ordered writes and the intervening byte read. Final contents of `0x20` alone are insufficient.

### Saved value is not destination restoration

Suppose the late doubled base plus `0x14` yields `0x11223344`, while its offset-`0x54` field previously held `0xaabbccdd`. The late saved-word write supplies `0x11223344` to offset `0x54`, regardless of that different prior destination value.

Restoring `0xaabbccdd` instead would not conform. These conditions assume intervening accesses remain valid and do not prevent the write.

### Partial execution

If an intermediate dependency does not return, later direct accesses need not occur. If a later access fails, earlier mutations need not be undone. No recovery or success indication may be invented.

## Uncertainties

The following remain **documented_only**:

- Application purpose and semantic field types.
- Accuracy of represented boundaries and indirect signatures.
- Complete calling convention and incoming control-state requirements.
- Provenance and meaning of secondary machine results.
- Dependency effects on globals, ownership, and memory lifetimes.
- Byte order, alignment, address validity, and fault behavior.
- Exact signed-overflow and exceptional-shift semantics.
- Complete alias relationships and ordering within compound accesses.
- Complete counted invocation and memory-access trace.
- Operational semantics and reachability of ordinary completion after F-U003.

The two high-bit bases may happen to coincide, but equality is not established. Likewise, the saved offset-`0x14` word may happen to equal earlier offset-`0x54` contents, but that equivalence is not established.

[INFERENCE]: repeated offsets and character-like values may reflect higher-level data manipulation. This supplies no output format, object model, or ownership guarantee.

## Evidence

This contract uses the supplied static representation as evidence, independently of the prior draft and reviewer interpretations. No dependency bodies or runtime observations were available. **No runtime tests have been performed.**

The representation separately supports the two high-bit-base derivations and their different access destinations. It also supports capture from the late doubled base plus `0x14` followed by a write of that saved value to offset `0x54`, not a demonstrated restoration.

The established contract covers explicit input transformations, mixed-width accesses, selected ordering constraints, repeated mutations, and the terminal argument provenance. It remains a partial behavioral contract where dependency semantics, machine arithmetic, aliasing, or complete trace equivalence are unresolved.
