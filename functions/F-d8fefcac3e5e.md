<!-- Trusted provenance: F-d8fefcac3e5e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d8fefcac3e5e

## Purpose

F-d8fefcac3e5e performs a long sequence of indirect dependency invocations, then mixed-width mutations of computed and absolute memory locations, and finally an unresolved indirect transfer.

The supplied static representation establishes access widths, argument transformations, saved-value dependencies, and important ordering constraints. It does not establish an application-level purpose. Formatting, initialization, serialization, and data-structure linkage are not acceptance requirements.

Evidence classifications used throughout:

- **Established static evidence:** explicitly represented operations and relationships.
- **[INFERENCE]:** an interpretation not required by the evidence.
- **documented_only:** unresolved behavior for which this contract supplies no guessed implementation.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First argument | 32 bits, signed-represented | First argument of the initial invocation; shifted left by six bits for its third argument. |
| Second argument | 32 opaque bits | Forwarded unchanged as the initial invocation’s second argument. |

Neither input has an established pointer, handle, count, or ownership interpretation. No input-validation branch or zero-input early return is represented.

### Implicit inputs

Execution also depends on:

- Incoming link state used to resolve the initial indirect target.
- An incoming register-derived word used in shifted form without a definition inside the represented body.
- Dependency results, including represented 64-bit result pairs and secondary register outputs.
- Memory at computed addresses and absolute addresses.
- A word read at absolute address 0x087FBBBC that supplies a later address base.
- The unresolved target of the final transfer.

The two explicit arguments therefore do not determine behavior independently of machine and memory state.

### Outputs and preconditions

No explicit return value is represented. Normal return requires all preceding accesses and invocations to complete and the final target to return.

Observable outputs include dependency invocations, direct memory accesses, and dependency effects. No success code, error code, output-buffer boundary, or returned ownership token is established.

Completion requires executable targets, a compatible calling convention, valid access permissions and lifetimes, and defined address-arithmetic and alignment behavior. These are environmental prerequisites, not validation implemented by this operation. Low addresses are accessed without represented rejection.

## Behavior

### Overall execution and dependency arguments

The body contains an ordered dependency-mediated stage, a direct-memory stage, and the final indirect transfer. No explicit loop or conditional branch is represented in the body. Dependencies may nevertheless branch, fail, mutate memory, or not return.

The initial invocation receives the original first argument, the unchanged second argument, and the first argument shifted left by six bits. Later invocations consume results and saved values through:

- Left shifts of 32-bit words.
- Separate low and high 32-bit portions of represented 64-bit results.
- Logical right shifts of explicitly unsigned values.
- Masks before further shifting.
- Repeated argument words, explicit zeros, and secondary register outputs.

A recurring argument relationship consists of the low result word shifted left by eight bits, the high result word, and another shifted form of the low word. Other preparations select fields with widths including 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, 11, and one bit.

These are argument-preparation relationships, not evidence of a record format. An invocation with no displayed arguments is not established to consume no machine state or produce no effects. Unknown dependencies must not be assumed to preserve globals.

### Widths and arithmetic

Scalar words and computed addresses are represented as 32 bits. Some dependency results are represented as 64 bits. Shifts of a 64-bit result by 34, 36, or 44 bits must not be substituted with shifts of its low word.

Byte stores retain eight bits; halfword stores retain sixteen bits; word accesses span 32 bits. Explicit unsigned-byte reads are zero-extended when subsequently stored as words or used as numeric bases.

Unsigned operations have the represented unsigned widths. Negative or overflowing signed-represented left shifts and multiplications remain **documented_only** without underlying instruction semantics. Address overflow must not silently become unbounded mathematical arithmetic.

Under an independently established 32-bit wrapping model, intermediate truncation matters. Two successive left shifts by 28 bits yield zero, rather than a preserved 56-bit mathematical result.

The final group contains a variable right shift of a signed-represented word. Its count is restricted to the low eight bits of a computed base. The sign treatment of that shift and behavior for counts of 32 or greater are **documented_only**; modulo-32 count reduction is not established.

### Direct-memory entry and footprint

The direct-memory stage begins with the last dependency result pair and previously saved scaled values.

Its opening order includes a word store through the high result word at offset 0x14, a byte store at offset 9 of a saved shifted base, and a word store at offset 0x54 of the low result word multiplied by 256. Another byte store then targets the same offset-9 location with a different value.

A zero word store at offset 0x14 of another scaled base precedes its offset-5 byte read. A separate small scaled destination receives a zero word before the zero-extended byte is stored at offset 0x34 of the former base. Later reads and duplicate stores remain distinct accesses.

The recoverable relative footprint includes:

| Access | Offsets represented across different bases |
|---|---|
| Byte reads | 0x04, 0x05 |
| Byte writes | 0x01, 0x08, 0x09, 0x0D, 0x10, 0x11, 0x15, 0x19 |
| Word reads | 0x04, 0x14, 0x40, 0x44, 0x54, 0x64, 0x74 |
| Word writes | 0x10, 0x14, 0x20, 0x24, 0x34, 0x44, 0x54, 0x74 |

Additional byte, halfword, and word writes use scaled values directly as addresses. This footprint does not establish a common structure type, allocation extent, or disjointness between bases.

### Early absolute accesses and address dependencies

A byte read at absolute address 0x05 is zero-extended and saved as an address base. It occurs **before** the byte write at absolute address 0x01. The latter writes the low byte of a small doubled scale value.

The saved address base from 0x05 subsequently receives an offset-0x15 byte write. Its offset-0x54 word is read and saved before that location is overwritten. That saved word becomes a major base and scale input later in the operation; below it is called the **anchor word**. This descriptive label does not imply an object or valid pointer.

These accesses cannot be reordered merely because their absolute addresses differ. Computed accesses may alias 0x05, 0x01, or the memory selected by the saved byte. In particular, the offset-0x54 read uses the saved byte from 0x05, not a fresh absolute read after the write at 0x01.

Later, a word write at absolute address 0x54 stores twice the anchor word. It occurs before the byte write at absolute address 0x15, which stores the low byte of the small doubled scale value. Computed writes intervene, including repeated word writes at offset 0x14 and duplicate byte writes at offset 0x15.

The supplied representation places the word read at **0x087FBBBC before the word write of 0x20 at 0x60**. The read supplies the **global-derived base** used in the repeated region. Contrary ordering is not supported by this source. If 0x60 overlaps the storage read at 0x087FBBBC through environmental aliasing, the saved base is still the value obtained before that write.

### Middle mutations and retained reads

The mutation stage repeatedly reads words at offsets 0x14, 0x54, 0x64, and 0x74 and uses their values as subsequent address bases. A byte read at offset 5 also supplies a zero-extended base for a word read at offset 0x74.

Repeated writes include saved words, scaled values, and self-referential numeric values. Several writes at offsets 0x24 and 9 occur more than once. No ownership, initialization, or pointer-validity meaning follows from these numeric relationships.

One nested offset-0x74 read supplies a word whose doubled value is used extensively in the final group; this is the **tail base**. Four times the same nested-read value becomes the **repeated payload**. Both are saved numeric values, not fresh reads on each use.

The operation writes 0x3A as:

- A byte at four times that nested-read value.
- A halfword at eight times that value.
- A word at offset 0x20 of the four-times-scaled address.

A separate base is formed from four times the anchor word, reduced by 0x96; this is the **adjusted scale**. Four times the adjusted scale is the **computed base** used through the repeated and final regions.

At offset 0x20 of the computed base, the operation writes 0x20, then 0x2F, then a zero-extended byte read from offset 4 of that base, then 0x20 again. The byte read follows the first two writes. Final-value equality does not permit removing the intermediate stores or read.

### Repeated region: entry and ordered stores

The global-derived base is read once for this region, before the absolute word write at 0x60. Its saved value remains the address input even if subsequent writes alter the global’s storage.

The region has a distinct entry relationship:

- The first word destination is offset 0x54 of **eight times the anchor word**.
- That destination receives the repeated payload.
- Only afterward does the first byte pair occur: the low byte of the computed base goes to offset 0x19 of the global-derived base, followed by the low byte of the global-derived base going to offset 0x11 of the computed base.
- The following offset-0x34 word store through the global-derived base writes **eight times the anchor word**.

Subsequent repetitions preserve the same access order but use a different scale relationship. The leading word store targets offset 0x54 of **eight times the adjusted scale**, still carrying the repeated payload. The byte pair follows in the same order. The offset-0x34 word store then writes **eight times the adjusted scale**.

Thus the word store leads each group; it is not a trailing action after that group’s byte pair and offset-0x34 store. The initial group differs in both its leading word destination and its offset-0x34 value.

The byte values are saved low-byte values, not rereads from their numeric bases. Aliasing among destinations remains possible, so the order of the two byte stores and the word stores matters.

Exact repetition multiplicity is **documented_only** in this contract. The representation contains explicit successive stores, not an established counted-loop interface. Removing repetitions or choosing an arbitrary replacement count is not justified.

### Final group: absolute accesses, fresh reads, and saved values

After the repeated region, the operation reads a word at absolute address 0xA9 and a word at offset 0x74 of the repeated payload. Both reads precede the byte write at absolute address 0x3A.

The 0x3A byte is the truncated result of eight times the low-byte form of the adjusted scale plus 0x30. This does not establish decimal-digit formatting.

**After** the write at 0x3A, the operation reads and saves the word at offset 0x14 of the tail base and the word at offset 4 of the computed base. These reads must not be moved before the absolute write: either computed address could alias its storage.

Before the first write at absolute address 0x67, computed mutations include byte stores at offsets 0x0D, 8, and 9 and a word store at offset 0x54. The offset-8 byte receives 0x6C.

The absolute and computed propagation relationships are distinct:

- The first write at 0x67 stores the low byte of the previously saved word from 0xA9.
- A word read at offset 0x44 of the tail base follows.
- A subsequent **byte read from 0x67** supplies the byte written to absolute address 0x21.
- Two later offset-9 stores through the computed base each obtain their source byte from a **separate later read of 0x67**.

The later reads must not be replaced with an invariant cached byte from the initial 0x67 write. Intervening computed writes may alias 0x67 and change either later value.

The saved offset-0x44 word supplies a byte store, word stores, and the variable right shift. A later word read at offset 0x40 of the computed base is stored at offset 0x10, overwriting an earlier byte write at that offset. The saved offset-4 word is used after intervening writes rather than being reread.

Further transitions include:

- A word read at offset 0x54 of the computed base supplies another write base.
- The previously saved tail-base offset-0x14 word is restored at offset 0x54 of the tail base.
- A word read at offset 0x14 of the computed base supplies a later byte value.
- A word read at offset 4 of the tail base supplies the **final root**.
- A halfword 0x65 is written at twice the final root before its offset-0x64 word read.
- A word value 100 is stored at offset 0x54 of the base obtained from the computed-base offset-0x54 read.

Near completion, the final root’s offset-0x74 word is saved. A separate tail-base offset-0x64 read supplies another destination base. The final writes use these saved numeric values, including a word store at twice the final root’s offset-0x64 result.

The unresolved final invocation receives, in order:

1. 0x72.
2. The word read at offset 0x64 of the final root.
3. The tail-base offset-0x14 word saved after the 0x3A write.
4. The word saved from offset 0x74 of the final root.

No result interpretation or normal-return guarantee for that target is established.

## Side effects

The operation is not established as atomic, transactional, or idempotent. Earlier writes are not shown being rolled back on interruption.

Overwritten stores and repeated identical stores remain part of the represented access sequence. Ordinary-memory aliasing can affect later reads and address calculations. Externally observable memory could make individual accesses significant, but such a mapping is an environmental possibility, not an established property.

Mixed-width accesses may overlap. An offset-0x15 byte can modify storage belonging to an offset-0x14 word. An offset-0x10 word store can overwrite a prior byte at the same offset. Numeric word effects depend on byte order.

No identifiable direct allocation or release establishes ownership behavior. Unknown dependencies may allocate, release, retain, or transfer memory. Pointer-like numeric stores do not establish ownership acquisition, and saved addresses do not guarantee continued lifetime.

No explicit error-reporting, recovery, null rejection, or bounds checking is represented. Invalid memory, invalid targets, incompatible conventions, and nonreturning dependencies may prevent completion. The precise failure mechanism is **documented_only**.

## Dependencies

F-d8fefcac3e5e is the only supplied verified opaque function ID. No verified dependency IDs are available for the indirect targets; none are invented here.

Visible target-resolution categories are:

- An initial target derived from incoming link state.
- Numerous targets formed from embedded address-like bases plus displacement 0xFFE.
- A final target with unresolved provenance.

Target identities, equivalence across sites, signatures, global preservation, memory effects, and ownership rules are **documented_only**.

Represented 64-bit results do not independently prove declared 64-bit return types. They may describe multi-register results. Secondary register outputs likewise require an independently established calling convention.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Initial transformation and narrowing

For first argument 1, the initial invocation receives 1, the unchanged second argument, and 64. For first argument zero, the third argument is zero, but the invocation is still attempted.

A byte store supplied with 0x12345678 writes 0x78. An explicitly unsigned byte read of 0xE2 subsequently stored as a word writes 0x000000E2, not 0xFFFFFFE2.

### Early absolute-read dependency

If the byte read at 0x05 yields 0x20, subsequent uses of that saved address base use 0x20 even if the write at 0x01 changes an overlapping mapping. No replacement read at 0x05 is permitted at the later use.

Acceptance preserves the word write at 0x54 before the byte write at 0x15. It also preserves the source-established global-base read before the word write at 0x60.

### Repeated-region boundary

Conditional on defined arithmetic, anchor word 0x100 produces adjusted scale 0x36A and computed base 0xDA8. The initial leading word store targets 0x854 and the initial global-derived offset-0x34 value is 0x800.

Later leading word stores target 0x1BA4 and the corresponding offset-0x34 value is 0x1B50. In both cases, the leading word store precedes the byte pair and offset-0x34 store. Equal final memory does not excuse reversing that order.

### Final-group alias sensitivity

If the tail-base offset-0x14 word overlaps 0x3A, its saved value reflects the preceding byte write there. Reading it before that write is not equivalent.

If an intervening computed write changes 0x67 from 0x41 to 0x42, a later offset-9 store that reads 0x67 must use 0x42. The earlier write to 0x21 does not establish a cached value for subsequent stores.

### Completion and lifetime

If a dependency releases memory later accessed by this operation, this contract invents no retain or validation step. Safe completion requires an independent lifetime guarantee.

If the final target does not return, F-d8fefcac3e5e has no established normal return.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and valid input domains.
- Instruction-level semantics for problematic signed arithmetic and address overflow.
- Byte order, alignment requirements, and variable-shift edge behavior.
- Dependency identities, interfaces, preservation, and ownership effects.
- Actual object boundaries, permissions, lifetimes, and alias relationships.
- Meaning and validity of low-address accesses.
- Exact repeated-store multiplicity.
- Final-target provenance and behavior.
- Fidelity of the supplied static representation to executable control flow.

One supplied feedback claim conflicts with the representation: it requests placing the 0x60 word write before the separate global-base read. The represented order is the reverse. This contract preserves the source-established read-before-write relationship; contrary executable behavior has not been independently established.

## Evidence

This contract derives from independent examination of the supplied static representation, not from treating the prior draft, comments, or feedback as authoritative.

Evidence includes explicit widths, constants, offsets, data dependencies, saved-value uses, repeated-region boundaries, and textual access ordering. The strongest recoverable corrections concern absolute-access ordering, fresh reads from 0x67, and the distinct initial scale relationship in the repeated region.

No dependency inspection, executable access, runtime execution, or test results support additional claims. No snapshot hash or independently verified provenance is asserted.
