<!-- Trusted provenance: F-0cbc6b4d097a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0cbc6b4d097a

## Purpose

F-0cbc6b4d097a accepts four 32-bit arguments, performs an ordered sequence of unresolved indirect calls and bit-field transformations, then makes mixed-width memory updates before a final unresolved indirect transfer.

The supplied static representation does not establish an application-level purpose. Repeated offsets do not prove an object model, and character-like constants do not prove formatting or textual output.

This contract distinguishes:

- **Established static evidence:** represented arguments, widths, data dependencies, and ordering.
- **Inferred intent:** possible interpretations that impose no acceptance requirements.
- **documented_only:** unresolved execution semantics or environmental requirements.

All behavioral requirements are conditional on execution reaching the relevant operation. Successful completion, valid addressing, and return to the caller are not guaranteed.

## Interface

### Explicit inputs

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits | Passed unchanged as the first explicit argument of F-U001. |
| Second | 32 bits | No explicit use is represented. |
| Third | Unsigned 32 bits | Logically shifted right by four for opening dependency arguments. |
| Fourth | Unsigned 32 bits | Logically shifted right by two for an opening dependency argument. |

The first two arguments have no established semantic type beyond their widths. Neither is established to identify memory, an owned resource, or a length.

The reduced third argument ranges from zero through 0x0FFFFFFF; the reduced fourth argument ranges from zero through 0x3FFFFFFF. Discarding their low bits is not represented as alignment validation or a rejection condition.

The absence of an explicit use of the second argument does not establish its irrelevance to the actual calling convention or implicit machine state.

### Implicit inputs and outputs

Execution additionally depends on entry linkage state, unresolved call targets, single-word and paired-word dependency results, additional result-register contents, fixed-location storage, and derived memory.

No explicit return value, success indicator, error code, or output length is represented. Observable outputs include dependency effects, direct memory writes, and arguments to F-U003. A return is represented after F-U003; whether that transfer returns in the actual environment is **documented_only**.

### Preconditions and ownership

No explicit validation is represented. Every reached target and memory access must be valid under the execution environment for execution to continue.

The evidence establishes no buffer extent, object size, alignment guarantee, allocation provenance, nullability policy, or lifetime rule. In particular, small numerical addresses are not treated as invalid by a represented guard.

No explicit allocation, release, or ownership transfer is established. Unknown dependencies may allocate, release, retain, or invalidate memory and may alter global state. They must not be assumed to preserve previously observed storage or address validity.

## Behavior

### Ordered indirect-call phase

F-U001’s target depends on entry linkage state with a represented displacement of 0xFFE. It receives the first argument unchanged. Subsequent indirect targets are formed from continuation-related values; they are grouped documentarily under F-U002 without asserting common target identity.

The opening calls establish these argument relationships:

- The low 32 bits of an early paired result, shifted left by 19, are passed alongside the third argument shifted right by four.
- A later single-word result, shifted left by 19, is passed between two copies of that reduced third argument.
- Another paired result supplies its low word shifted left by eight, its high word unchanged, and its low word shifted left by 19, alongside the fourth argument shifted right by two.

The remaining phase repeatedly passes transformed dependency results, additional register results, copied values, and explicit zeros. Numerous calls have no represented explicit arguments. That does not establish an absence of implicit inputs or side effects.

Call ordering remains observable. A call cannot be removed or reordered because its explicit values are zero, its result appears unused, or a later result replaces an earlier one. No explicit retry loop, conditional error check, or rollback branch is represented.

### Width and arithmetic requirements

The dominant scalar width is 32 bits. Paired results are represented as 64 bits, with their low and high 32-bit portions consumed separately. Right shifts of paired results by 36 and 44 select different fields and must not be conflated.

Masks select fields including 24, 21, 20, 19, 18, 17, 16, 15, 13, and 11 bits, as well as individual bits. A mask’s width does not specify a memory-access width. Explicit byte narrowing retains only eight low-order bits; byte reads widened to words are zero-extended where represented as unsigned bytes.

Some explicit-zero values undergo only shifts before being passed onward and therefore remain zero. Their receiving calls still have unknown effects.

Unsigned right shifts are logical. Several other operations use signed-looking 32-bit values in left shifts, multiplication, address formation, or a late right shift. Their exact execution semantics are **documented_only** where they depend on signed overflow, invalid shifts, or machine-specific interpretation. Numerical address examples requiring wraparound are conditional on a 32-bit bit-vector execution model.

### Opening direct-memory updates

The last dependency results supply addresses and stored values without represented validity checks.

The opening mutation sequence includes, in order:

- A word store at offset 0x14 from a dependency-derived high word.
- A byte store at offset 0x09 from another derived base.
- A word store at offset 0x54 from a base formed by scaling a low word by 256.
- A second byte store at the earlier offset 0x09, now using another derived value.

A shifted-result base then receives a zero word at offset 0x14 before a byte is read from its offset 0x05. A separately derived small base receives a zero word at offset 0x14. The captured byte is widened to a word and stored at offset 0x34 of the shifted-result base, after which that base’s offset 0x14 is reread.

The small-base derivation retains the low 15 bits of a word shifted left by eight, shifts that unsigned field right by six, and doubles the result. Under the represented unsigned bit arithmetic, the intermediate result is a multiple of four from zero through 508; the doubled base ranges from zero through 1016 in steps of eight.

Another zero-word store and two identical byte stores at offset 0x15 of this small base remain distinct represented events. Offset 0x15 overlaps a word beginning at offset 0x14. Consequently, neither the repeated zero stores nor the later reread can be replaced by an unconditional assertion that the word remains zero.

### Early fixed-location access order

The byte at fixed location 0x05 is read and widened **after** those initial small-base byte stores and **before** the byte write at fixed location 0x01. The value written at 0x01 is the low byte of the doubled small base.

The captured byte from 0x05 subsequently serves as an address base. The following relationships retain their order:

- A byte is written at offset 0x15 from that captured small numerical base.
- Derived byte and word writes occur through other bases.
- A word is read from offset 0x54 of the captured base before a replacement word is written there.
- The word obtained by that read supplies later address formation and stored values.

The read at 0x05 is therefore not interchangeable with a read after the write at 0x01 or after the intervening derived writes. Those derived addresses may alias fixed-location storage.

Further updates include a word write at fixed location 0x54, using an earlier loaded word shifted left by one. That fixed-location write occurs between a derived word write at the doubled small base’s offset 0x14 and subsequent repeated writes to that same offset.

Later, two byte writes at offset 0x15 of the doubled small base precede the byte write at fixed location 0x15. The latter stores the low byte of the doubled base itself. Fixed and derived accesses must not be presumed disjoint.

### Derived-memory relationships and constants

The mutation region uses loaded words as address bases and uses widened bytes as small numerical address bases. In particular, a byte read at offset 0x05 can select a subsequent word read at offset 0x74. That relationship must not be replaced with a full-width pointer load.

The represented accesses include:

| Width | Representative offsets |
|---|---|
| Byte | 0x01, 0x04, 0x05, 0x08, 0x09, 0x0D, 0x10, 0x11, 0x15, 0x19 |
| Halfword | Addresses formed by scaling loaded words |
| Word | 0x04, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74 |

This is an access inventory, not a structure declaration. Self-referential stores, scaling, repeated writes, and loaded-address dereferences do not establish list, tree, ownership, or reference-count invariants.

A later constant region stores 0x3A through three different access relationships: a byte at four times a loaded word, a halfword at eight times that word, and a word at offset 0x20 from the first scaled address.

A separate adjusted base receives four successive word writes at offset 0x20: 0x20, 0x2F, a zero-extended byte read from that base’s offset 0x04, and 0x20 again. The byte read occurs after the 0x2F write and before its resulting word store. These are memory effects, not established character-output events.

### Association region and its fixed-location input

For the remaining description:

- **Adjusted base** means the base used for the four successive offset-0x20 stores.
- **Association base** means a word captured from a later fixed-location word.
- **Late linked base** means the doubled loaded value retained for subsequent accesses at offsets including 0x14, 0x44, and 0x54.

These are documentary roles, not assertions of distinct objects.

The fixed-location word supplying the association base is loaded **after** the adjusted base’s final 0x20 store and **before** the word write of 0x20 at fixed location 0x60. The captured association base is then reused; it is not reloaded for every association. If the write at 0x60 aliases its original storage, that does not retroactively change the captured base.

The repeated associations combine:

- A scaled-base word store at offset 0x54.
- A byte store at association-base offset 0x19, using the adjusted base’s low byte.
- A byte store at adjusted-base offset 0x11, using the association base’s low byte.
- A word store at association-base offset 0x34.

The first association uses one scaled value; subsequent associations repeatedly use another adjusted scaled value. Their represented ordering and repeated occurrences must not be collapsed merely because values repeat. No traversal over distinct elements is established. Fidelity of this long represented repetition to actual executable access multiplicity remains **documented_only**.

### Post-association captures and fixed-location ordering

Immediately after the repeated region, a word is captured from fixed location 0xA9. The subsequent meaningful order is:

1. A word read at offset 0x74 from a retained scaled base.
2. A byte write at fixed location 0x3A.
3. A retained word read at late-linked-base offset 0x14.
4. A retained word read at adjusted-base offset 0x04.

The byte written at 0x3A is the low eight bits of eight times the adjusted scalar underlying the adjusted base, plus 0x30. It is not another copy of the earlier constant 0x3A.

These captures are separated by a fixed-location write. Aliasing can therefore affect the later offset-0x14 and offset-0x04 reads. Conversely, those later effects do not change values already captured from 0xA9 or the preceding offset-0x74 read.

The late-linked-base offset-0x14 capture is eventually both restored to offset 0x54 of that base and passed to F-U003. The adjusted-base offset-0x04 capture is later stored at association-base offset 0x74.

### Late global-byte flow and rereads

After those captures, derived byte writes include the adjusted-base offsets 0x08, 0x0D, and 0x09; offset 0x08 receives 0x6C. A derived word store at late-linked-base offset 0x54 precedes the fixed-location byte write at 0x67.

The value written at 0x67 is the **low byte of the previously captured word from 0xA9**. It is not obtained by rereading 0xA9.

A derived word read at late-linked-base offset 0x44 follows that write. A subsequent byte read from 0x67 supplies the byte write at fixed location 0x21. The read must remain explicit: the intervening derived read may itself have observable access behavior, and no general storage stability is established.

Further derived writes then occur, including:

- A byte at adjusted-base offset 0x10.
- Successive word updates at association-base offset 0x54.
- A byte produced by a signed-looking right shift at late-linked-base offset 0x01.
- A word read at adjusted-base offset 0x40 and later word stores at association-base offset 0x74, adjusted-base offset 0x10, and association-base offset 0x44.

Only after those intervening operations is 0x67 read again to supply a byte store at adjusted-base offset 0x09.

Next, a byte is written at late-linked-base offset 0x09, the captured full word from 0xA9 is written at adjusted-base offset 0x44, and a word is read from adjusted-base offset 0x54. A **third** read of 0x67 then supplies another byte store at adjusted-base offset 0x09.

The three reads of 0x67 are separate observations. Neither later read is guaranteed to equal the initially stored byte or the other reads: intervening derived stores may alias 0x67. The same aliasing concern applies to fixed location 0x21.

The signed-looking right shift uses the adjusted base’s low eight bits as its count. Counts can exceed 31. Masking the count to five bits or prescribing oversized-shift behavior is unsupported.

### Final mutations and transfer

Following the last 0x67-derived store, the function performs additional byte and word updates through the adjusted, linked, and loaded bases. The previously retained offset-0x74 value supplies low-byte stores, and the retained late-linked-base offset-0x14 word supplies a later offset-0x54 word store.

A word loaded from late-linked-base offset 0x04 supplies a new base. A halfword value 0x65 is written at twice that loaded value **before** a word is read at offset 0x64 from the new base. Subsequent effects include a byte store at a previously loaded base’s offset 0x11 and a word store of 100 at its offset 0x54.

A word read at the new base’s offset 0x74 precedes another word read at late-linked-base offset 0x64. Final effects include a byte update at late-linked-base offset 0x09, a word store through the latter loaded base at offset 0x54, and a word store at twice the value read from the new base’s offset 0x64.

F-U003 then receives four explicit words:

| Position | Value relationship |
|---|---|
| First | 0x72 |
| Second | The retained word read from offset 0x64 of the new base |
| Third | The earlier retained word read from late-linked-base offset 0x14 |
| Fourth | The later word read from offset 0x74 of the new base |

No further direct mutation is represented after that transfer.

## Side effects

Fixed-location effects include byte reads at 0x05 and three later reads at 0x67; a word read at 0xA9; another fixed-location word read supplying the association base; byte writes at 0x01, 0x15, 0x21, 0x3A, and 0x67; and word writes at 0x54 and 0x60.

Their ordering relative to derived accesses is part of the contract, not merely an inventory. Captured values remain distinct from subsequent rereads.

Fixed-location labels and derived bases are not established as disjoint storage. Byte writes at offsets 0x11 and 0x15 may overlap words beginning at offsets 0x10 and 0x14. Endianness affects later overlapping reads; no byte order is established.

There is no represented transaction boundary, lock, exception handler, or recovery protocol. A fault or nonreturning dependency can leave earlier effects in place. Fault propagation, external access behavior, concurrency, and recovery are **documented_only**.

## Dependencies

| Opaque ID | Role | Established boundary |
|---|---|---|
| F-U001 | Initial unresolved target | Entry-linkage-derived target; receives the first argument unchanged. |
| F-U002 | Subsequent unresolved call sites | Ordered population supplying word, paired-word, and additional register results. |
| F-U003 | Final unresolved transfer | Receives the four words specified above; return behavior is unknown. |

These IDs are specification-local opaque references, not recovered dependency identities. Grouping F-U002 does not permit merging its calls or assuming a shared signature.

No dependency has an established global-preservation, ownership, termination, or error-reporting contract.

## Acceptance examples

These are conditional static examples, not executed tests.

| Condition | Required observation or limitation |
|---|---|
| First argument is 0x12345678 and F-U001 is callable. | Its first explicit argument is unchanged. |
| Third argument is 0xFFFFFFFF; fourth is 7. | Their opening unsigned reductions are 0x0FFFFFFF and 1. |
| A byte read yields 0xFE and is widened for a word store. | The represented word value is 254, not −2. |
| The small-base derivation receives an all-ones word under 32-bit bit arithmetic. | Its intermediate result is 508; doubling gives 1016; offset 0x14 gives numerical address 1036. Validity is unknown. |
| A derived write aliases 0x05 after its early capture. | Later uses retain the captured byte; no later reread of 0x05 is represented. |
| The write at 0x60 aliases the fixed word supplying the association base. | Repeated associations still use the base captured before that write. |
| The write at 0x3A aliases a later retained-read address. | The later read observes memory after that byte write; the earlier 0xA9 capture remains retained. |
| The captured word at 0xA9 is 0x123456AB. | The initial byte write at 0x67 stores 0xAB, regardless of byte order. |
| An intervening derived store changes 0x67 before a later explicit read. | The later destination uses that read’s value, not an assumed copy of 0xAB. |
| Two later reads of 0x67 observe different bytes. | The separate adjusted-base offset-0x09 stores use their respective observations. |
| The final transfer is reached. | Its first word is 0x72; remaining words preserve the specified capture relationships. |
| A required address is invalid. | No particular error code, cleanup, or rollback is promised. |

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid invocation context, and implicit calling convention.
- Dependency identities, signatures, side effects, and failure behavior.
- Fidelity of represented indirect control flow and long repeated access sequences.
- Memory mapping, low-address validity, alignment, byte order, and volatility.
- Signed overflow, signed left shifts, and oversized right shifts.
- Allocation boundaries, alias relationships, ownership, and lifetimes.
- Whether paired results correspond to actual return conventions.
- Thread safety, reentrancy, termination, and normal return.

Repeated offsets suggest structured state; character-like constants suggest a possible textual relationship. Those are inferred interpretations, not acceptance requirements.

## Evidence

This contract uses only the supplied static representation and opaque identity mapping. Embedded comments, prior prose, and reviewer feedback are not independent behavioral authority.

Established evidence supports the four-word interface, unsigned input reductions, ordered indirect calls, mixed-width accesses, retained captures, fixed-location access ordering, three distinct late reads of 0x67, overlapping-storage risks, and final four-word transfer.

The evidence does not supply a complete executable contract for unresolved dependencies or establish a safe high-level replacement algorithm.

No runtime tests, dependency execution, memory inspection, or independent implementation validation have been performed.
