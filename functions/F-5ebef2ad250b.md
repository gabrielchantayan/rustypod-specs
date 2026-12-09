<!-- Trusted provenance: F-5ebef2ad250b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5ebef2ad250b

## Purpose

F-5ebef2ad250b accepts four entry words, performs an ordered sequence of indirect dependency interactions and fixed-width transformations, mutates memory through computed addresses and global storage, and finishes with an unresolved four-argument indirect invocation.

The established behavior is an opaque state transformation. The supplied material does not establish a text-processing operation, collection operation, object initializer, or protocol. Repeated offsets and character-like constants do not establish those meanings.

This contract distinguishes:

- **Established static evidence:** represented inputs, transformations, accesses, and ordering.
- **Inferred intent:** plausible interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which no executable guarantee is assigned.

Requirements are conditional on the supplied representation accurately describing execution and on execution reaching the relevant operation. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established treatment |
|---|---:|---|
| First entry word | 32 bits | Forwarded unchanged to the first dependency interaction. |
| Second entry word | 32 bits | Forwarded unchanged to the first dependency interaction. |
| Third entry word | 32 bits | Forwarded unchanged to the first dependency interaction. |
| Fourth entry word | 32 bits, signed | Shifted left by nine positions to form the fourth argument of that interaction. |

No explicit input is directly dereferenced in the entry sequence. Whether these words denote addresses, handles, flags, or numeric quantities is documented_only. Their indirect effects through dependencies remain unknown.

### Environmental inputs

Execution also consumes:

- Incoming link context used to derive the first invocation target.
- Embedded location values used to derive later targets.
- Dependency results represented as individual words, paired words, and secondary result words.
- Memory contents at computed addresses.
- Low-address global storage.
- A separate global word used as an address base.
- An unresolved final invocation target.

The four explicit arguments alone do not define a sufficient execution environment.

### Outputs and completion

No explicit result value is established. Observable outputs comprise dependency interactions, direct memory accesses, global-state changes, and the final invocation.

The final invocation receives, in order:

1. Word value 0x72.
2. A previously loaded word also used in the final address calculations.
3. An earlier captured memory word.
4. A later captured memory word.

The function returns without a specified result if this invocation returns normally. Its return, termination, and error behavior are not established.

### Preconditions

Normal completion requires valid executable targets, a compatible calling convention, usable result channels, and valid memory accesses of the represented widths. Computed low addresses must be accessible if the address arithmetic is literal.

The target must also provide compatible alignment, address arithmetic, and shift behavior. No validation of these conditions is represented.

## Behavior

### Ordered dependency interactions

The first invocation target is derived by adding 0xFFE to incoming link context. Later targets generally use the same displacement from embedded location values.

The visible body presents a long straight-line sequence without an explicit conditional branch or loop. This establishes the represented order, not the behavior or termination of dependencies.

Calls with no displayed arguments remain interactions. Discarded results do not make their producing calls removable. Zero-valued arguments do not establish no-ops. Equal displayed argument tuples do not establish equal targets or interchangeable sites.

Results are sometimes retained across many subsequent calls. Later arguments can therefore depend on an earlier captured result rather than the latest result. Secondary result words also participate in argument formation; a single-primary-result model would omit represented dependencies.

The complete site-by-site callable signatures and semantic APIs are documented_only. Nothing establishes that a dependency preserves globals, retains memory validity, or avoids allocation or release.

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and 64-bit paired results.

For a 64-bit result, the low word comprises bits 0–31 and the high word bits 32–63. This numerical decomposition does not establish memory byte order.

Argument preparation includes:

- Left-shifting low result words, commonly by eight positions.
- Forwarding or shifting high result words.
- Masking to selected widths before further shifts.
- Logical right shifts of explicitly unsigned quantities.
- Extracting portions of whole 64-bit results above bit positions 33, 35, or 43.
- Duplicating captured words and supplying explicit zeros.

Whole-result shifts by 34, 36, and 44 positions correspond respectively to logical shifts of the high word by two, four, and twelve positions. They are not shifts of the low word.

Under a 32-bit bit-vector interpretation, left shifts and multiplication retain only the low 32 bits. A later right shift does not recover previously discarded bits. This interpretation must not be silently replaced with unbounded arithmetic.

Some operands and intermediate address calculations are represented as signed. Signed overflow, signed left shifts, conversions to signed values, and address wrapping are documented_only where the target semantics are not supplied. Conditional examples using bit-vector arithmetic do not resolve these questions.

Byte stores retain eight bits; halfword stores retain sixteen. Explicit unsigned byte-to-word conversions produce values from 0 through 255.

### Entry into direct mutation

Several dependency-derived values become address bases: a result multiplied by 2²⁵, another result shifted left by 25 positions, a separately retained result shifted left by eight positions, and a compact selector.

The selector is formed by shifting a producer word left by eight, retaining the low fifteen bits, and logically shifting right by six. Under 32-bit bit-vector semantics, it is four times the producer’s low seven bits: a multiple of four from 0 through 508. Its doubled value ranges from 0 through 1016 in multiples of eight. These numerical bounds do not establish pointer validity.

The direct-mutation phase begins with four ordered writes:

- A word at offset 0x14 from the final paired result’s high word.
- A byte at offset 9 from the retained 25-position-shifted base.
- A word at offset 0x54 from the final paired result’s low word multiplied by 256.
- Another byte at the same offset-9 location.

The two byte writes are separate events, even if their final ordinary-memory effect could be described by the second write alone. The intervening word write may overlap either location.

### Accessed layout and state changes

The following are access patterns, not an established structure definition.

| Displacements or address forms | Represented accesses |
|---|---|
| 1, 5, 8, 9, 0x0D, 0x10, 0x11, 0x15, 0x19 | Byte reads or writes. |
| 4 | Word reads used in later addressing or stores. |
| 0x14, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74 | Word reads or writes. |
| Scaled addresses without a displacement | Byte, halfword, or word stores. |

Offset 0x10 also receives a later word write. Decimal displacement 100 is the same displacement as 0x64.

The mutation phase clears fields, reloads fields after writes, widens bytes into words, follows loaded values as addresses, stores address-derived values into fields, and repeatedly replaces earlier stores. Some stores retain only the low byte of an address-like value.

Aliasing is unrestricted by the evidence. Every reached read uses memory at that point in the sequence, subject to the target memory model. Distinct symbolic locations, bases, and offsets do not prove disjoint storage. Replacing later reads with an entry-state snapshot is not supported.

A linked-record interpretation is **inferred intent** only. Self-valued fields and repeated displacements do not establish allocation, initialization, insertion, or ownership transfer.

### Constants and repeated mutations

One region stores 0x3A as:

- A byte at a loaded word multiplied by four.
- A halfword at that word multiplied by eight.
- A word at the fourfold address plus 0x20.

The accesses differ in address and width.

A later word location receives 0x20, then 0x2F, then an explicitly zero-extended byte read from relative offset 4, then 0x20 again. The byte read occurs after the first two stores. If the read overlaps those stores, its value is affected accordingly.

Another region repeatedly writes two byte locations and a word field while storing a retained scaled value through another address. Its initial group uses an unadjusted scaled value; subsequent groups use a value derived after subtraction of 0x96. These are represented repetitions, not an established loop over different records.

This contract does not establish an exact repetition count. It does require preserving their ordering and possible overlapping effects rather than treating the region as one final assignment.

### Late preparation and final invocation

After the repeated region, the function captures several words and continues mixed-width mutation. The low-address global interactions within this phase are detailed under **Side effects**.

One late byte store uses a signed right shift whose count is the low eight bits of an address-derived word. This count can exceed 31. Neither automatic count masking nor a portable result for all counts is established.

The trailing phase includes a halfword store of 0x65 through a doubled loaded address, a word store of decimal 100 at offset 0x54 of another loaded base, further field loads and writes, and a word store through twice a loaded word.

The final invocation follows these accesses. Its third argument is an earlier captured word, not a fresh read of that original location. Its fourth argument is a later word loaded from offset 0x74 of a subsequently obtained base. Intervening writes may change the original storage without changing these already captured values.

No explicit success check, retry, error translation, or rollback operation is represented.

## Side effects

### Ordered global accesses

The meaningful global sequence is not an unordered list of addresses. Computed-address accesses occur between the events below and may overlap the same storage.

| Relative stage | Established global interaction and ordering |
|---|---|
| Early direct mutation | Read storage associated with 0x05 and convert its value to an unsigned 32-bit word; only afterward write the low byte of the doubled selector to storage at 0x01. |
| Subsequent field updates | Write a word at 0x54 containing a previously captured word shifted left by one; afterward, following intervening computed-address writes, write a byte at 0x15 containing the low byte of the doubled selector. |
| Before the repeated region | Load the separate address-base global; only afterward write word value 0x20 at 0x60. Subsequent operations use the captured address base. |
| After the repeated region | Read a word at 0xA9; then, after another word read, write a byte at 0x3A; later, after further captures and computed-address writes, write the low byte of the captured 0xA9 word at 0x67. |
| Trailing mutation | Read storage at 0x67 for the assignment to 0x21; read it again later for one computed-address byte store; read it a third time later for another computed-address byte store. |

**The underlying access width at 0x05 is unresolved.** Its value is converted to an unsigned word, but the supplied material does not include the global declaration or an explicit byte dereference establishing its storage width. The conversion does not prove a byte-sized read, a word-sized read, or a value limited to 255.

The separate address-base global is loaded after the four-store constant sequence described above. Its captured value supplies later addresses even if subsequent writes overlap that global’s storage.

The byte written at 0x3A is formed from the adjusted base multiplied by eight, plus 0x30, retaining the low eight bits under the conditional fixed-width interpretation. This store occurs after the word read at 0xA9 and before the byte write at 0x67. It does not establish text generation.

### Distinct uses of storage at 0x67

The write and subsequent reads of 0x67 are distinct events:

- The write takes its value from the low byte of the earlier captured 0xA9 word.
- The first subsequent read supplies the assignment to 0x21. A computed-address word read occurs between the 0x67 write and this use.
- The second read supplies a computed-address byte store at offset 9 from the retained adjusted fourfold base.
- The third read supplies another byte store to that same computed location.

Between the first and second reads are byte and word writes, a word read, and further field updates. Between the second and third reads are additional computed-address stores and a word load.

Those intervening accesses may overlap 0x67. In particular, the first computed-address byte store can itself affect the storage read by the later one. Consequently, neither later store is required to use the byte originally written at 0x67 or the byte previously assigned to 0x21.

Conversely, the captured 32-bit value from 0xA9 is retained for a later computed-address word store. That use is not a reload of 0xA9. The contract distinguishes explicit captures from represented global rereads.

### Ownership and lifetime

No direct allocation, release, reference-count operation, or ownership-transfer interface is established in this function.

Dependencies may perform such operations. Their ownership and lifetime effects are unknown. Capturing a word across calls does not prove that memory later addressed by it remains live. Validity of reached accesses is a precondition, not a preservation guarantee.

### Errors, partial progress, and observability

No explicit error result is established. Invalid targets, inaccessible memory, alignment failures, or unresolved arithmetic may prevent completion; the exact failure mechanism is documented_only.

**No explicit rollback is represented in this function.** Unknown dependencies may modify, compensate for, or undo earlier effects; their rollback behavior is not established. Partial effects may remain if execution does not complete.

The representation establishes access order for this contract, but does not establish volatility, memory-mapped I/O, concurrency semantics, atomicity, synchronization, reentrancy, or thread safety. Collapsing repeated writes requires additional evidence about the applicable memory model and observability.

## Dependencies

The following opaque IDs are contract-local interaction labels, not verified identities of distinct executable functions.

| Opaque ID | Role |
|---|---|
| F-000000000001 | First invocation, with target derived from incoming link context. |
| F-000000000002 | Ordered family of later location-derived invocation sites; this label does not imply a shared target. |
| F-000000000003 | Unresolved final four-argument invocation. |

For all three, termination, global preservation, memory effects, ownership, rollback, and error behavior are documented_only.

Only displayed argument use and consumed result channels are established. An interaction with no displayed arguments is not evidence of a no-argument callable signature.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Entry forwarding.** If the fourth input is 1 and the first invocation is reached, its fourth displayed argument is 512. The other three inputs are forwarded unchanged.

2. **Word-width boundary.** Under 32-bit bit-vector semantics, fourth input 0x00800000 becomes zero after shifting left by nine. Passing 0x100000000 would incorrectly widen the result.

3. **Paired-result extraction.** If a paired result has high word 0x12345678, a whole-result logical shift by 36 yields 0x01234567. Changing only its low word does not change that extraction.

4. **Selector bound.** A producer with low seven bits all set yields selector 508 and doubled selector 1016 under bit-vector semantics. Accessibility of either address remains a separate precondition.

5. **Explicit byte widening.** An explicitly unsigned byte read of 0xFE produces word value 254 when widened. This example does not establish the width or range of the global read at 0x05.

6. **Global ordering.** Any trace modeling the represented accesses preserves the read associated with 0x05 before the write at 0x01, the word write at 0x54 before the byte write at 0x15, and the separate address-base load before the word write at 0x60.

7. **Late global ordering.** If the trailing region is reached, the word read at 0xA9 precedes the write at 0x3A, which precedes the write at 0x67. Computed-address aliasing does not permit substituting values captured at function entry.

8. **Changing 0x67 between uses.** Suppose an intervening computed-address store changes 0x67 before its second read. Under an ordinary coherent-memory interpretation, the following computed-address byte store uses that changed byte, not necessarily the byte written from 0xA9.

9. **Different later rereads.** Suppose the first computed-address byte store fed by 0x67 overlaps 0x67 and a subsequent overlapping store changes it again. The later read supplying the second such byte store must reflect the then-current storage, subject to the memory model.

10. **Ordered constant stores.** The word location receiving 0x20, 0x2F, a widened byte, and 0x20 retains that access order. Checking only its final value does not establish equivalent interaction behavior.

11. **Interrupted execution.** If a dependency does not return or an access faults, later operations need not occur. Partial effects may remain; no guarantee excludes dependency-provided compensation.

12. **Final transfer.** If all preceding operations complete, the final invocation receives first argument 0x72 and the specified captured words. No meaningful function result is required.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and data model.
- Actual dependency identities, signatures, and target validity.
- Reliability and completeness of the represented indirect control flow.
- Underlying access width and declared type of storage at 0x05.
- Validity and interpretation of low-address storage.
- Signed overflow, signed left shifts, address wrapping, and out-of-range shift counts.
- Byte order, alignment requirements, and concurrent or device-memory behavior.
- Exact multiplicity of the repeated-store region within this contract.
- Dependency effects on globals, ownership, lifetime, errors, and rollback.
- Whether the final invocation returns.
- Whether the representation describes a valid complete execution path.

These gaps prevent an unconditional executable-equivalence claim. They do not justify replacing the represented interactions with a guessed high-level operation.

## Evidence

The evidence is the supplied static representation of F-5ebef2ad250b. It supports the four-word interface, ordered indirect interactions, consumed result channels, numeric widths, mixed-width accesses, global-access ordering, distinct rereads of 0x67, and final four-argument invocation described here.

The unsigned conversion at 0x05 does not supply missing declaration information. The absence of an explicit rollback operation does not establish the behavior of unknown dependencies.

Embedded comments, warnings, the prior draft, and reviewer feedback are not independent proof of executable semantics. No dependency implementation, authoritative global declarations, runtime execution, memory traces, or tests were available.
