<!-- Trusted provenance: F-19edc1c52edb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-19edc1c52edb

## Purpose

F-19edc1c52edb executes an ordered sequence of indirect calls, derives values from their results, mutates memory through fixed and computed addresses, and finishes with an unresolved indirect control transfer.

The supplied representation does not establish an application-level purpose. In particular, repeated offsets do not establish an object layout, and character-like constants do not establish text output.

This contract distinguishes:

- **Established static evidence:** represented operations, access widths, ordering, and data dependencies.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** unresolved execution semantics or behavior not specified precisely here.

All behavioral requirements are conditional on execution reaching the relevant operations. No runtime tests have been performed; successful completion in an ordinary process address space is not established.

## Interface

### Explicit and implicit inputs

The represented interface has no explicit parameters and no defined return value. It exposes no status result, output buffer, capacity, or error object.

Its implicit inputs include:

- Incoming link/return context, used to derive the first indirect target with displacement 0xFFE.
- Primary results and secondary register values from indirect dependencies.
- Byte and word contents at computed addresses.
- Fixed-address storage near zero.
- A separately stored 32-bit address base sampled shortly before the repeated-store region.
- An unresolved final transfer target.

Some dependency results are represented as 64-bit quantities whose lower and upper 32-bit portions are consumed separately. This establishes two-word dataflow, not a confirmed public return convention.

### Widths and layouts

| Access or quantity | Represented width | Required interpretation |
|---|---:|---|
| Byte access | 8 bits | Byte stores retain the low eight bits |
| Halfword store | 16 bits | Writes a 16-bit quantity |
| Word access | 32 bits | May carry data or an address-bearing value |
| Combined dependency result | 64 bits | Lower and upper words have distinct uses |
| Integer address calculation | Predominantly 32 bits | Not an arbitrary-precision calculation |

Byte order, alignment requirements, actual pointer width, and address mappings remain **documented_only**.

Offsets denote access locations, not verified fields of disjoint objects. Computed accesses can overlap one another and fixed storage. A word sampled before an overlapping write remains a retained value; a later memory read must observe the state applicable at that later sampling point.

### Preconditions and outputs

Completion requires every reached indirect target and memory access to be valid in the execution environment. No visible validation establishes that prerequisite.

The observable outputs are dependency invocations, memory accesses and mutations, and the final indirect transfer. There is no established graceful error result.

## Behavior

### Ordered dependency phase

The opening phase is a long straight-line sequence of indirect calls without a visible conditional shortcut. Targets are derived from incoming control context or continuation-associated locations using displacement 0xFFE. Similar target construction does not establish identical callees.

The opening sequence contains two calls with no displayed arguments, then a call yielding a combined result. The following invocation receives four displayed arguments: the lower word shifted left by eight, the upper word, the same shifted lower word again, and the lower word shifted left by 21.

Subsequent calls consume shifted, masked, duplicated, or retained results. Some positions are explicitly zero; others use secondary register values whose interfaces are unresolved. Calls without displayed arguments still participate in ordering and may consume implicit machine state.

No displayed result is checked for nullness, success, range, or failure before continuation. Ignored results do not make calls removable. No indirect dependency may be assumed to preserve globals, shared memory, ownership, or machine state.

### Integer semantics

The representation repeatedly narrows calculations to 32-bit quantities. Under a machine-bit interpretation, left shifts discard bits beyond that width, and arithmetic address calculations wrap at that width. Signed-looking overflow in the representation does not independently establish portable signed-arithmetic semantics.

Important distinctions include:

- Masking to 24 bits before another transformation is not interchangeable with retaining all 32 bits.
- Unsigned right shifts do not propagate the sign bit.
- A 64-bit result shifted right by 36 yields its upper word shifted right by four.
- Extraction at bit 44 yields the upper word shifted right by 12.
- A 32-bit intermediate shifted left by 28, then left by another 28, is zero under machine-bit semantics. A widened temporary would change the behavior.
- Values explicitly established as zero remain zero through their represented shifts.

Exact target semantics for signed-looking overflow and problematic shift counts remain **documented_only**. Numerical examples below explicitly assume 32-bit machine-bit behavior.

### Entry into direct memory mutation

The transition retains several distinct roles: a result shifted left by 25, another result multiplied by 2²⁵, a result shifted left by eight, a selector, and both words of a final combined result. None is validated as a pointer.

The selector is formed by shifting a result left by eight, retaining bits selected by 0x7FFF, then shifting right by six. Under 32-bit machine-bit semantics, its possible values are multiples of four from zero through 508. Its doubled value ranges from zero through 1016 in multiples of eight.

The first mutation group has these ordering requirements:

- The shifted-by-25 value is stored as a word through the final result’s upper word at offset 0x14.
- That upper word’s low byte is written at offset 0x09 from the shifted-by-25 base.
- The multiplied-by-2²⁵ value is stored through the final result’s lower word, scaled by 256, at offset 0x54.
- The earlier offset-0x09 byte location is overwritten with the shifted-by-25 value’s low byte.

The next group clears offset 0x14 from the multiplied base, samples its offset-0x05 byte, clears offset 0x14 from the doubled selector, and stores the sampled byte zero-extended at offset 0x34 from the multiplied base. A word is then sampled from the multiplied base’s offset 0x14. Another clear through the doubled selector follows, then two identical byte stores at its offset 0x15 using the sampled word’s low byte.

The intervening accesses matter even when ordinary, non-aliasing memory would make a later value predictable.

### Linked mutation and early fixed storage

A byte read at fixed address 0x05 is zero-extended and retained as an address base. A byte store at fixed address 0x01 then receives the doubled selector’s low byte. The sampled address base is not refreshed merely because later writes might alter address 0x05.

After several computed writes, a word is sampled at offset 0x54 from that byte-derived base, before the location is replaced. This sampled word is the **retained word** used throughout the following scaling and mutation region.

Pointer-like reads through offset 0x74 supply further write bases. Self-derived writes include stores through offset 0x24 from the retained word, and stores through offset 0x54 from loaded words. Repeated byte stores at offsets 0x09 and 0x15 remain distinct effects.

Two fixed stores have specific data dependencies and positions:

- A 32-bit store at fixed address 0x54 receives the retained word doubled. It occurs after a computed offset-0x14 store of an earlier doubled value and before subsequent computed offset-0x14 stores of the retained word.
- Later, an 8-bit store at fixed address 0x15 receives the doubled selector’s low byte. It follows two computed byte stores at the doubled selector’s offset 0x15 using the fourfold retained word’s low byte.

These fixed stores are not unrelated initializations. Their ordering can affect later computed reads whenever addresses overlap.

The region derives twofold, fourfold, and eightfold values from the retained word. These serve as both data and address bases. No allocation size, array index, or capacity interpretation is established.

Further reads through offsets 0x04, 0x64, and 0x74 feed linked writes through offsets 0x0D, 0x14, 0x44, and 0x54. Byte reads through offset 0x05 occur more than once, with intervening mutations. They must not be globally replaced by one cached sample.

A later linked word supplies three stores of 0x3A: a byte at its fourfold address, a halfword at its eightfold address, and a word at offset 0x20 from its fourfold address.

### Adjusted base and separately stored address base

The **adjusted scalar** is the fourfold retained word minus 0x96. The **adjusted base** is that scalar multiplied by four.

At offset 0x20 from the adjusted base, four word stores occur in order: 0x20, 0x2F, a zero-extended byte sampled from offset 0x04 of the adjusted base, and 0x20 again. The byte sample occurs after the second store and before the third.

Only after this group is a separately stored 32-bit address base sampled from fixed storage at 0x087FBBBC. The fixed word store of 0x20 at address 0x60 occurs **after that sample** and before the repeated-store region.

The repeated region uses the retained sample, not a promised unchanged global value. If the store at 0x60 or later computed writes affect the storage from which the address base was obtained, they do not retroactively change the retained sample.

### Repeated-store region

Each repeated group contains four stores in this order:

| Access | Stored value |
|---|---|
| Word at a scaled base plus 0x54 | A retained fourfold linked word |
| Byte at the separately sampled base plus 0x19 | Adjusted base’s low byte |
| Byte at adjusted base plus 0x11 | Separately sampled base’s low byte |
| Word at separately sampled base plus 0x34 | A retained eightfold value |

The first group uses the eightfold retained word for its scaled base and final stored value. Subsequent groups use the eightfold adjusted scalar instead.

Within the subsequent groups, the represented bases remain fixed; there is no established progression through array elements. Identical stores cannot be discarded merely because their final ordinary-memory values repeat. Exact multiplicity is **documented_only** in this contract.

### Post-repetition sampling and fixed-byte propagation

After the repeated region, three events have a fixed order:

1. A 32-bit value is read at fixed address 0xA9.
2. A computed word is read through offset 0x74 from the retained fourfold linked-word base.
3. Fixed byte address 0x3A is updated with the low byte of the eightfold adjusted scalar plus 0x30.

Address 0xA9 is an explicit **read**, not an explicit fixed-address word write. The access covers bytes 0xA9 through 0xAC. Computed stores might overlap those bytes, but possible aliasing does not establish a fixed write there.

Following the update at 0x3A, words are sampled through offset 0x14 from a doubled linked base and offset 0x04 from the adjusted base. Computed byte and word writes then precede the store of the 0xA9 sample’s low byte at fixed address 0x67.

A computed word read through offset 0x44 occurs between that store and the copy from fixed byte 0x67 to fixed byte 0x21. The copy is represented as a read of 0x67, not merely reuse of the original sampled word.

Later, two separate byte stores at adjusted base plus 0x09 each read fixed byte 0x67 again:

- The first follows intervening computed writes, including a word copy from adjusted base plus 0x40 to plus 0x10 and a write through the separately sampled base’s offset 0x44.
- The second follows further computed byte and word writes and a computed word read through adjusted base plus 0x54.

These sampling points are required. An intervening computed write may alias 0x67, so neither later byte value is unconditionally equal to the original 0xA9 sample’s low byte.

The complete retained 32-bit sample from 0xA9 is also stored at adjusted base plus 0x44. A later word store to that same offset uses a different computed value. Both stores remain part of the represented behavior.

### Final mutations and transfer

The remaining mutation region includes:

- Byte stores of 0x6C and retained low-byte fragments through computed addresses.
- The word copy from offset 0x40 to offset 0x10.
- Writes through offsets 0x44, 0x54, and 0x74.
- A byte derived from a signed-looking right shift, with count taken from the adjusted base’s low eight bits.
- A halfword store of 0x65 at twice a subsequently loaded word.
- A word store of decimal 100 through a loaded base at offset 0x54.
- Final linked word stores, including one at twice a loaded address-bearing word.

For the variable right shift, counts of 32 or greater and negative operands require target-specific interpretation. No portable result is promised.

The final unresolved transfer receives four displayed arguments:

| Position | Value |
|---|---|
| First | 0x72 |
| Second | A later word loaded through offset 0x64 |
| Third | The earlier retained word sampled through offset 0x14 after the repeated region |
| Fourth | A later word loaded through offset 0x74 |

The third argument is not replaced by the later offset-0x14 sample used for an intervening byte store. The representation shows a return after the transfer, but does not establish whether its target returns or whether this is an ordinary call.

## Side effects

Observable effects include unknown dependency effects, mixed-width computed accesses, fixed-storage mutations, repeated writes, and the final transfer.

Explicit fixed-storage accesses include:

| Location | Access and dependency |
|---|---|
| 0x05 | Byte read supplying an early address base |
| 0x01 | Byte write using the doubled selector |
| 0x54 | Word write of the doubled retained word |
| 0x15 | Byte write using the doubled selector |
| 0x087FBBBC | Word read retaining a separate address base |
| 0x60 | Word write of 0x20 after that address-base sample |
| 0xA9 | Word read supplying later byte and word stores elsewhere |
| 0x3A | Byte update after the 0xA9 and computed offset-0x74 reads |
| 0x67 | Byte write, then multiple distinct reads |
| 0x21 | Byte write copied from 0x67 |

Computed accesses may introduce additional overlaps with these locations. Alignment and memory-mapped behavior remain unresolved.

No explicit allocation or release operation is established. Dependencies may allocate, release, or transfer ownership; address-bearing stores alone establish no ownership policy.

No rollback, synchronization, or recovery path is visible. A fault or nonreturning dependency may leave earlier effects in place.

## Dependencies

The following opaque IDs identify unresolved roles, not verified distinct implementations:

| Opaque ID | Role |
|---|---|
| F-U001 | First target derived from incoming control context |
| F-U002 | Ordered continuation-associated indirect call sites |
| F-U003 | Final unresolved transfer receiving four displayed arguments |

F-U002 denotes a family of sites. It does not imply common implementation, purity, or shared calling conventions.

For every role, global preservation, memory effects, ownership, failure signaling, and return behavior remain unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Selector boundary

With selector-producing low seven bits equal to 127, machine-bit semantics produce selector 508 and doubled selector 1016. Results 511 and 1022 do not preserve the represented shift-and-mask order.

### Byte promotion and overwrite

A sampled byte of 0xFE becomes word 0x000000FE, not a sign-extended value.

At the shifted-by-25 base plus 0x09, both initial byte writes remain observable. Under machine-bit semantics, the second writes zero because that base’s low byte is zero.

### Separate address-base sampling

Suppose the fixed address-base sample yields a valid base. The subsequent fixed word store at 0x60 must occur after this sample. Later writes to the original storage do not justify reloading or replacing the retained base used by the repeated region.

### Fixed word source at 0xA9

Suppose the post-repetition read at 0xA9 returns 0x123456AB. Its low-byte propagation begins with 0xAB at 0x67, and its retained full-word store elsewhere uses 0x123456AB.

No explicit word write to 0xA9 is required. The sample precedes both the computed offset-0x74 read and the byte update at 0x3A.

### Refreshing fixed byte 0x67

Assume no interference before the copy to 0x21; it receives the byte stored at 0x67. If an intervening computed write later aliases 0x67 and changes it to 0xCD, a subsequent specified read of 0x67 supplies 0xCD. Reusing the original 0xA9 low byte would violate that dependency.

### Intermediate stores and faults

The adjusted base’s offset-0x20 store sequence must preserve all four stores and the intervening byte sample. Matching only the final value is insufficient.

If a derived address is invalid, no graceful error return is promised. Earlier calls and writes may already have occurred.

## Uncertainties

The following remain **documented_only**:

- Application purpose and meaningful input domain.
- Actual identities, conventions, and effects of indirect dependencies.
- Provenance of secondary register results.
- Pointer width, byte order, alignment, mappings, and fault behavior.
- Target interpretation of signed-looking overflow and large variable shifts.
- Exact repeated-store multiplicity specified here.
- Complete aliasing and external observability.
- Allocation, release, and ownership inside dependencies.
- Final transfer classification, return behavior, and termination.
- Concurrency, interruption, and reentrancy behavior.

Structured-state mutation and formatting are possible interpretations, not established requirements.

## Evidence

This contract is derived from the supplied static representation, not from the prior draft’s assertions or diagnostic comments.

The representation supports the access widths, arithmetic dependencies, ordered call structure, fixed-storage sampling points, and displayed final arguments described above. In particular, it supports a word **read** at 0xA9 and subsequent propagation elsewhere, rather than a fixed word write at that address.

No runtime execution, smoke test, or empirical validation has been performed. Acceptance examples are conditional deductions, not observed outcomes.
