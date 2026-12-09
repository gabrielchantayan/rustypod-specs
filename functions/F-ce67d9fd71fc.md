<!-- Trusted provenance: F-ce67d9fd71fc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce67d9fd71fc

## Purpose

F-ce67d9fd71fc performs an ordered sequence of indirect invocations, followed by mixed-width memory mutations and a final indirect invocation carrying four explicit values.

The supplied representation establishes arithmetic relationships, memory-access widths, overwrites, and ordering. It does not establish an application-level purpose. Numeric constants that also denote characters do not justify interpreting this function as text generation, serialization, or initialization of a particular object type.

This contract distinguishes:

- **Established static evidence:** operations, widths, dependencies, and relative order visible in the supplied representation.
- **[INFERENCE]:** consequences requiring the stated arithmetic or storage assumptions.
- **documented_only:** behavior unresolved by the available evidence.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit body-level use. |
| Second | 32 bits | No explicit body-level use. |
| Third | Signed-represented 32 bits | Shifted left by 18, then used with an additional left shift by 8 in early dependency arguments. |

Lack of explicit use does not establish that an indirect dependency cannot observe incoming register or stack state. Calling conventions are unresolved.

### Implicit inputs

Execution also depends on incoming control state, computed invocation targets, scalar and paired dependency results, additional call-associated register values, fixed-address storage, and memory reached through calculated addresses.

Paired results are represented as 64-bit quantities. Their lower and upper 32-bit portions are extracted separately. This logical division does not establish memory endianness.

A global 32-bit word supplies a base captured before a later fixed-address store. Its storage location need not remain unchanged afterward.

### Outputs and completion

No explicit return value is represented. Observable outputs comprise memory mutations, dependency effects, and the final four-argument invocation.

The representation ends with a return after that invocation. Whether the final target returns, and whether the represented boundary corresponds to a normally returning callable function in the actual environment, remain **documented_only**.

### Preconditions and failures

There is no visible validation of arguments, targets, bounds, alignment, null addresses, or allocation extents. Successful progression requires each reached target to be callable and each reached memory access to be supported at its represented width.

Low addresses, including zero-adjacent addresses, participate directly. No ordinary object layout or permissible aliasing rule is established.

No explicit error result, recovery path, rollback, retry, timeout, or exception translation appears. A fault or nonreturning dependency may prevent later operations while leaving earlier effects intact.

## Behavior

### Arithmetic and access widths

Byte, halfword, and word accesses have represented widths of 8, 16, and 32 bits. Unsigned byte reads are zero-extended when used as integers or address bases. Narrow stores retain the corresponding low-order bits.

**[INFERENCE]** Under a 32-bit truncating execution model, address arithmetic, multiplication, and left shifts retain their low 32 bits. This is not an unconditional portable interpretation of signed arithmetic.

Under that model:

- The third input’s successive shifts by 18 and 8 retain only its original low six bits, positioned at bits 26–31.
- Successive left shifts by 28 and 28 produce zero.
- Successive left shifts by 31 and 30 produce zero.
- A left shift by 16 followed by retention of only the low 16 bits produces zero.

The dependency phase also includes logical right shifts, masks, and unsigned 64-bit right shifts by 34, 36, and 44 before narrowing. Mask placement and the age of the source snapshot are significant; a later result does not replace an earlier retained result implicitly.

A late signed-represented right shift uses an eight-bit-derived count that may exceed 31. Its exact machine behavior is **documented_only**.

### Indirect invocation phase

The first invocation target depends on incoming control state. Subsequent targets derive from represented control-location values. Their external identities are unavailable.

The opening sequence contains two invocations without explicit arguments, the second producing a paired result. A following invocation receives that result’s lower portion shifted left by 8, its unchanged upper portion, and its lower portion shifted left by 14. Its scalar result is retained for a later four-value invocation.

The remaining phase combines invocations with zero through four explicit arguments, scalar and paired results, retained earlier values, literal zeros, masks, and shifts. Common argument relationships include a lower portion shifted by 8 alongside an unchanged upper portion and a lower portion shifted by 14. Other sites transform upper portions, repeat the same transformed value in multiple argument positions, or use incompletely represented call-associated register values.

No visible conditional branch selects a shorter path. Later operations require preceding dependencies to return normally. Invocations whose results are unused remain part of the represented behavior; there is no evidence that they are removable or pure.

The exact full argument trace is not reproduced as an executable dependency protocol. Target identity, calling conventions, and incompletely represented register inputs remain **documented_only**.

### Retained values and address relationships

The following labels describe snapshots and arithmetic relationships, not typed objects:

| Label | Meaning |
|---|---|
| Shifted base | A late paired result’s lower 32-bit portion shifted left by 25. |
| Scaled base | A later scalar result multiplied by \(2^{25}\). |
| Small index | Another scalar result shifted left by 8, masked to 15 bits, then logically shifted right by 6. |
| Doubled index | Twice the small index. |
| Saved shifted value | An earlier scalar result shifted left by 8 and retained into the direct-access region. |
| Final pair | The last paired result before direct memory accesses. |
| Saved word | A word read at offset 0x54 from a base obtained from fixed address 0x05. |
| Fourfold base | Four times the saved word. |
| Eightfold value | Eight times the saved word. |
| Adjusted factor | Fourfold base minus 0x96. |
| Adjusted base | Four times the adjusted factor. |
| Captured global base | The global word loaded before the fixed word store at 0x60. |

All arithmetic retains the qualifications above. Loaded values used as addresses are not established to be pointers to valid objects.

### Initial calculated accesses

The first direct word store places the shifted base at the final pair’s upper portion plus 0x14. A byte store then places the low byte of that upper portion at shifted base plus 9.

A word store places the scaled base at 256 times the final pair’s lower portion plus 0x54. Only afterward does a second byte store at shifted base plus 9 place the shifted base’s own low byte there.

The scaled-base word at offset 0x14 is cleared. An unsigned byte is then read at scaled base plus 5; doubled index plus 0x14 receives a zero word; and the saved byte is widened into a word at scaled base plus 0x34. The word at scaled base plus 0x14 is read after these operations.

**[INFERENCE]** With ordinary stable storage and 32-bit truncating arithmetic, this read yields zero. The intervening doubled-index store also writes zero, and the byte-derived word store is at the distinct offset 0x34. These represented writes do not establish a route to a nonzero value at offset 0x14.

Doubled index plus 0x14 is cleared again. Two separate byte stores at doubled index plus 0x15 follow, both using the low byte of the just-read word. The read and duplicate stores remain represented accesses even when their values are conditionally predictable.

### Fixed storage and early propagation

An unsigned byte read at fixed address 0x05 supplies a zero-extended address base. Fixed address 0x01 then receives the low byte of the doubled index, before updates through that newly obtained base.

Subsequent updates include:

- A byte at the zero-extended base plus 0x15 receiving the small index’s low byte.
- A byte at scaled base plus 0x11 receiving the saved shifted value’s low byte, followed later by a zero byte.
- A word containing the saved shifted value written through the earlier offset-0x14 word-read result plus 0x54.
- The saved word being read from the zero-extended base plus 0x54 before that location is replaced.
- Doubled index plus 0x34 receiving the small index.
- Words loaded through offset 0x74 becoming bases for additional writes.

The saved word is written to saved word plus 0x24 twice, interleaved with updates through another loaded base. Two appearances of a word read at doubled index plus 0x74 occur within one represented store expression. Their exact evaluation order is not independently established; they must not be assumed to share a snapshot under mutable or special storage semantics.

A transformed scalar word is written at doubled index plus 0x14 before fixed address 0x54 receives twice the saved word. Two word stores of the saved word then target doubled index plus 0x14.

Two byte stores at doubled index plus 0x15 contain the fourfold base’s low byte. Only after both does fixed address 0x15 receive the doubled index’s low byte.

Fixed locations and calculated destinations using numerically similar offsets are distinct address expressions. Possible aliases do not justify erasing their ordering.

### Later calculated propagation

The fourfold base and eightfold value participate as both data and address components. Words loaded through offsets 4, 0x64, and 0x74 supply further bases. Low bytes propagate through offsets 9, 0x0D, and 0x15.

One chain reads an unsigned byte at fourfold base plus 5, then reads a word at that byte plus 0x74. That word becomes a destination base and byte source.

Another word read at fourfold base plus 4 supplies a base for two separate unsigned byte reads at offset 5. Calculated writes intervene. The later byte read supplies another offset-0x74 word lookup; it is not interchangeable with the earlier byte snapshot.

Call this later lookup result the **late address value**. Twice it is the **related base**; four times it is the **publication value**. These names retain the particular loaded value even if its backing storage subsequently changes.

### Constant stores and repeated region

The late address value determines stores of numeric 0x3A, ordered as:

- A byte at four times the late address value.
- A halfword at eight times that value.
- A word at the publication value plus 0x20.

At adjusted base plus 0x20, successive word stores contain 0x20 and 0x2F. An unsigned byte read at adjusted base plus 4 then supplies a word store to the same destination, followed by a final word store of 0x20.

The global-base word is loaded next, **before** fixed address 0x60 receives the 32-bit value 0x20. Later writes use the captured base without an implicit reload. Moving this load across the fixed store requires assumptions not established here.

The repeated region consists of a finite, explicitly repeated four-store pattern:

| Order within each group | Destination and width | Stored value |
|---|---|---|
| First | Calculated word destination ending at offset 0x54 | Publication value |
| Second | Byte at captured global base plus 0x19 | Adjusted base’s low byte |
| Third | Byte at adjusted base plus 0x11 | Captured global base’s low byte |
| Fourth | Word at captured global base plus 0x34 | Group-specific eightfold value |

The first group’s calculated destination is eightfold value plus 0x54, and its fourth store contains the eightfold value. Subsequent groups use eight times the adjusted factor plus 0x54 and store eight times that factor in the fourth position.

The bases and byte values are retained snapshots, not fresh loads per group. No input-selected iteration count, synchronization primitive, or publication protocol is established. Repeated stores are not collapsed into a single final-state update.

### Final fixed accesses and distinct stored values

After the repeated region, a 32-bit read at fixed address 0xA9 supplies the **fixed snapshot**. A word read at publication value plus 0x74 supplies the **publication-field snapshot**.

Fixed address 0x3A then receives the low byte of eight times the adjusted factor plus 0x30. Separate word reads at related base plus 0x14 and adjusted base plus 4 supply the **saved related field** and **adjusted-offset-4 snapshot**, respectively.

Calculated writes then update related base plus 0x0D, adjusted-base offsets 8, 0x0D, and 9, and related base plus 0x54. Adjusted base plus 8 receives byte value 0x6C; related base plus 0x54 receives the related base itself.

Fixed address 0x67 receives the fixed snapshot’s low byte. A word read at related base plus 0x44 intervenes before a fresh byte read at 0x67 supplies a byte store at fixed address 0x21.

The related-offset-0x44 word supplies a byte store at adjusted base plus 0x10, a word store at captured global base plus 0x54, and the signed-represented shift result stored as a byte at related base plus 1. Captured global base plus 0x54 is then overwritten with the adjusted base.

The following dependency and order are distinct:

| Relative order | Access | Value relationship |
|---|---|---|
| First | Word read at adjusted base plus 0x40 | Captures the **adjusted-offset-0x40 snapshot**. |
| Second | Word store at captured global base plus 0x74 | Receives the earlier **adjusted-offset-4 snapshot**. |
| Third | Word store at adjusted base plus 0x10 | Receives the **adjusted-offset-0x40 snapshot**. |
| Fourth | Word store at captured global base plus 0x44 | Receives the **related base itself**. |

The offset-0x40 read supplies only the middle store among these three stores. Neither a fresh read of adjusted base plus 4 nor a word read through the related base replaces the other two retained values.

After these writes, a fresh byte read at 0x67 supplies a byte store at adjusted base plus 9. A byte update at related base plus 9 and a word store of the fixed snapshot at adjusted base plus 0x44 follow.

A word read at adjusted base plus 0x54 supplies a **destination snapshot**. Another fresh byte read at 0x67 then supplies another byte store at adjusted base plus 9.

The three reads of 0x67 are separate represented accesses. Intervening calculated writes may alias that storage; special storage or external mutation may also distinguish their results.

### Restoration and final invocation

The destination snapshot becomes a base for byte and word writes. The publication-field snapshot’s low byte is written through that base at offset 0x0D and through the related base at offset 0x11. Between these updates, the saved related field is restored to related base plus 0x54, and a fresh word is read at adjusted base plus 0x14.

Adjusted base plus 9 receives the destination snapshot’s low byte, while adjusted base plus 0x44 receives the full destination snapshot.

A word read at related base plus 4 supplies the **new address value**. A halfword 0x65 is written at twice that value before a word read at new address value plus 0x64 supplies the **new-offset-0x64 snapshot**.

The fresh adjusted-offset-0x14 word supplies a byte at destination snapshot plus 0x11. Destination snapshot plus 0x54 then receives the numeric word value 100.

A word read at new address value plus 0x74 supplies the **new-offset-0x74 snapshot**. A later word read at related base plus 0x64 supplies the **last destination**. After a byte update at related base plus 9, the final word stores place the new-offset-0x64 snapshot at last destination plus 0x54, then place the last destination at twice the new-offset-0x64 snapshot.

The final unresolved invocation receives, in order:

1. 0x72.
2. The new-offset-0x64 snapshot.
3. The saved related field.
4. The new-offset-0x74 snapshot.

## Side effects

The function performs low-address accesses, calculated-address accesses, mixed-width writes, repeated overwrites, and writes through loaded values. Dependencies may introduce additional effects.

No allocation or release is explicitly identifiable. This does not imply that dependencies preserve resources, memory ownership, or globals. Borrowing, transfer, lifetime changes, and release obligations remain **documented_only**.

Atomicity, purity, idempotence, reentrancy, and thread safety are not established. Represented operation order does not guarantee observation of every intermediate value by an ordinary-memory observer.

The word read at 0xA9 is unaligned relative to a four-byte boundary. Environmental support is a precondition for successful progression, not a demonstrated guarantee.

## Dependencies

F-ce67d9fd71fc is the only supplied opaque function ID. No opaque IDs are available for its indirect targets; none are invented.

Entry-target identity, subsequent target identities, scalar and paired-result producers, and the final target remain **documented_only**. Independently for each invocation, the evidence does not establish:

- Calling convention or complete implicit inputs.
- Register or global preservation.
- Memory ownership effects.
- Exceptional behavior or termination.
- Whether repeated invocations reach equivalent targets.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Input and index boundaries

Under 32-bit truncating shifts, third input 1 produces 0x04000000 at early sites using both shifts; input 64 produces zero. This does not establish equivalent whole executions for inputs differing by 64.

A small-index source result of 127 produces small index 508 and doubled index 1016. A result of 128 produces zero. The boundary wraps rather than saturates.

### Width and overwrite preservation

At a common paired-result argument site, lower portion 0x00123456 produces 0x12345600 after the eight-bit left shift, while upper portion 0xABCDEF01 remains unchanged.

If intervening destinations do not overlap shifted base plus 9, its two initial byte stores remain ordered. With stable ordinary storage, the second leaves the shifted base’s low byte there; intermediate observability is not guaranteed.

### Three distinct late-store values

Suppose the adjusted-offset-4 snapshot is 0x11223344, the later adjusted-offset-0x40 read yields 0x55667788, and the related base is 0x00002000. If execution reaches these accesses, the represented order requires:

- The offset-0x40 word read first.
- A word store of 0x11223344 at captured global base plus 0x74.
- A word store of 0x55667788 at adjusted base plus 0x10.
- A word store of 0x00002000 at captured global base plus 0x44.

These are stored operands, not unconditional final contents: aliases or later mutations can change destinations. Supplying the offset-0x40 snapshot to all three stores does not satisfy the contract.

### Snapshot retention and fresh reads

Changing backing storage after the global-base capture does not cause an implicit base reload in the repeated region.

If an intervening calculated write changes storage visible at 0x67, later reads may differ. The byte written to 0x21 and the later bytes written to adjusted base plus 9 need not match.

### Partial execution

If an early dependency does not return, later direct accesses and the final invocation are not reached. No represented mechanism undoes earlier dependency effects.

## Uncertainties

The following remain **documented_only**:

- Application purpose and object semantics.
- Indirect-target identities and complete invocation protocols.
- Function-boundary accuracy and normal-return behavior.
- Endianness, alignment support, mappings, and aliases.
- Device-memory, concurrency, and external-observer semantics.
- Signed overflow and oversized variable-shift behavior.
- Resource ownership and dependency preservation guarantees.
- Runtime traces and externally observed repetition counts.

These uncertainties prevent an unconditional portable implementation contract. They do not make the established late-store value dependencies interchangeable.

## Evidence

This contract uses the supplied static representation of F-ce67d9fd71fc. Comments, apparent signatures, prior prose, and reviewer feedback are not independent behavioral authority.

The corrected late-store relationship follows the represented data flow: the offset-4 read is retained for the global-base offset-0x74 store; the offset-0x40 read supplies the adjusted-base offset-0x10 store; and the related base supplies the global-base offset-0x44 store. Their represented read/store order is preserved above.

No tools, runtime tests, memory traces, or dependency implementations were used. No snapshot hash or independently verified provenance is asserted.
