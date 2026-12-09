<!-- Trusted provenance: F-6b5b2e10a9bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6b5b2e10a9bf

## Purpose

F-6b5b2e10a9bf invokes a long, ordered sequence of unresolved indirect dependencies, transforms their results into further arguments and addresses, performs width-specific memory mutations, and ends with an unresolved indirect transfer carrying four represented arguments.

The supplied representation does not establish a domain-level purpose. Character-like constants and relationship-like stores do not establish text output, serialization, object construction, or maintenance of a particular data structure.

This contract distinguishes:

- **Established static evidence:** operations, widths, data dependencies, and ordering explicitly represented in the supplied material.
- **Inferred intent:** possible interpretations that are not behavioral requirements.
- **documented_only:** behavior that remains unresolved.

All acceptance examples are conditional static criteria. No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented entry has no explicit parameters and no scalar return result. This does not establish the actual calling convention or exclude implicit inputs.

Execution depends on:

- Incoming execution state used to derive the first indirect target.
- Ordinary dependency results represented as 32-bit words or 64-bit containers.
- Secondary result-register values without available producing contracts.
- Existing memory reached through computed addresses.
- Fixed-address bytes and words.
- A fixed-storage word later captured as an update base.
- An unresolved terminal transfer target.

Observable outputs are dependency invocations, their represented argument bit patterns, memory reads and writes, and the final transfer. No success flag, error code, or returned object is established. A represented return following the terminal transfer does not prove that the transfer returns.

### Widths and memory interpretation

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Paired result container | 64 bits |
| Address-producing word arithmetic | 32 bits |

Byte stores retain the low eight bits. A byte read subsequently widened to a word has a value between 0 and 255; it is not sign-extended.

The representation repeatedly accesses offsets including 0x01, 0x04, 0x05, 0x08, 0x09, 0x0D, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These are access offsets, not a recovered record layout. Different bases need not identify distinct objects or share a type, size, or alignment.

Byte order, alignment requirements, memory attributes, and address-space validity are **documented_only**. Overlapping accesses must not be treated as independent fields.

### Preconditions and ownership

An execution reaching the final transfer without a fault requires executable indirect targets and readable or writable storage of the required widths at every reached address. The function visibly performs no validation of these requirements.

No allocation, release, ownership transfer, reference counting, or lifetime guarantee is established. A result later used as an address is not thereby an owned pointer. Dependency ownership and memory-management behavior remain **documented_only**.

## Behavior

### Dependency invocation phase

The initial phase is a long finite sequence of indirect invocations. No explicit conditional branch or loop is represented in that sequence.

The first target is derived from incoming execution state using displacement 0xFFE. Later targets are derived from embedded execution-location values or embedded code references with the same displacement. Similar target expressions do not prove that the invocations reach the same dependency.

Argument construction includes:

- Low result words shifted left by eight bits.
- High result words passed unchanged or shifted independently.
- A transformed word repeated in multiple argument positions.
- Explicit zeros.
- Saved results reused across intervening calls.
- Masked fields shifted into other positions.
- Secondary result-register values passed directly or after shifts.

Some calls have no represented arguments; others have up to four. Calls whose ordinary result is unused remain observable dependency events. They cannot be removed or combined on that basis.

A 64-bit result is frequently separated into low and high 32-bit words. Whole-container right shifts by 34, 36, or 44 bits also occur. These operations are not interchangeable with shifting a previously narrowed low word.

Field selection includes masks of several widths, from a single bit through 24 bits. Masking before shifting matters. Saved values explicitly initialized to zero remain zero through subsequent represented shifts of those saved values; this does not imply preservation of global state across calls.

### Arithmetic boundaries

The representation mixes signed-looking word operations with unsigned masks and shifts. It does not independently establish portable overflow semantics.

Where needed below, a **conditional 32-bit bit-vector interpretation** means retaining the low 32 bits after word arithmetic and using logical right shifts for unsigned quantities. Under this interpretation:

- A word shifted left by eight loses its original upper eight bits.
- Masking to 24 bits before shifting by six constrains a different value than shifting an unrestricted word.
- Multiplication by 0x02000000 retains only the contributing low bits of its operand.
- Intermediate word narrowing remains significant across consecutive shifts.

A late signed-looking right shift uses a count derived from the low eight bits of a computed word. Its treatment of negative operands and counts of at least 32 remains **documented_only**; no architectural count-masking rule is established.

### Entry into direct mutation

After the last result-producing call in the prefix, the represented execution performs direct memory operations without further ordinary dependency calls before the terminal transfer.

The opening mutation order is:

- A word at offset 0x14 from the final result’s high-word base receives an earlier saved word.
- A byte at offset 0x09 from an earlier shifted-result base receives the low byte of that high word.
- A word at offset 0x54 from 256 times the final low word receives an earlier result multiplied by 0x02000000.
- The same offset-0x09 byte receives the low byte of the saved word.
- The earlier multiplication-derived base has its offset-0x14 word cleared, followed by a byte read at its offset 0x05.
- A separate small derived base has its offset-0x14 word cleared before the captured byte is widened and stored at offset 0x34 of the multiplication-derived base.

The offset-0x14 word of the multiplication-derived base is then read. Another clear of the small base’s offset-0x14 word follows, then two byte writes to the small base’s offset 0x15 using the captured word.

Under the bit-vector interpretation, the small base is twice the value obtained by masking an eight-bit-left-shifted result with 0x7FFF and shifting right by six. Its possible values are multiples of eight from 0 through **1016**, inclusive. The tighter upper bound follows because the shifted input has its low eight bits clear. This base must not be replaced with an assumed allocated object.

### Alias-sensitive propagation

The middle mutation phase combines captured values, fresh memory reads, clears, scaling, and address following.

A byte read from fixed address 0x05 is widened and used directly as a base. Fixed address 0x01 then receives the low byte of the small derived base. Subsequent stores include byte updates at offsets 0x15 and 0x11 and a word store through an earlier captured word at offset 0x54.

A word read from offset 0x54 of the fixed-byte-derived base is retained before that location is overwritten. This retained word supplies many later destinations through multiplication by two, four, or eight. The original location is not assumed to retain its value.

Further operations:

- Follow words at offset 0x74 to reach offset-0x54 destinations.
- Store a base value into storage reached from that base.
- Write the retained word to its own offset 0x24, with repeated intervening byte and word updates.
- Store twice the retained word at fixed word address 0x54.
- Repeatedly overwrite the small base’s offset-0x14 word and offset-0x15 byte.
- Write the low byte of the small base to fixed address 0x15.

An expression involving offset 0x74 represents two reads of the same word-valued location, one supplying a destination base and one supplying the stored value. No write is explicitly interposed, but a single captured read is not established. The internal evaluation order of these two operand reads is **documented_only**.

Later address chains include words at offsets 0x04 and 0x64, and a byte at offset 0x05 used directly as the base for a word read at offset 0x74. That byte read is not an inferred table index.

No disjointness is established among these destinations, fixed addresses, or subsequently read storage. Clears, duplicate writes, and fresh reads must retain their represented order.

### Constants and repeated relationship updates

A later byte-chain-derived word supplies destinations for three stores of 0x3A: a byte store at four times that word, a halfword store at eight times it, and a word store at offset 0x20 from four times it.

A separate destination is derived by subtracting 0x96 from four times the retained middle-phase word, then multiplying that adjusted value by four. At offset 0x20 from this destination, the ordered word values are:

1. 0x20.
2. 0x2F.
3. A zero-extended byte freshly read at offset 0x04 of the same base.
4. 0x20.

The third value is read after the first two stores. Aliasing can therefore affect it.

**The separate fixed-storage word used as the repeated-update base is loaded next, before the word store of 0x20 to fixed address 0x60.** The captured update base is not obtained by rereading that storage after the 0x60 store. If the storage overlaps that store or changes subsequently, later updates still use the captured base.

The finite repeated-update region writes a relationship-like pattern:

- A word at offset 0x54 from a scaled base receives four times the later byte-chain-derived word.
- A byte at offset 0x19 from the captured fixed-storage base receives the low byte of the separate fourfold adjusted base.
- A byte at offset 0x11 from that adjusted base receives the low byte of the captured fixed-storage base.
- A word at offset 0x34 from the captured fixed-storage base receives the relevant scaled base.

The opening group uses eight times the retained middle-phase word for its first destination base and final stored word. Following groups use eight times the adjusted value instead. These are separate represented stores, not an unbounded loop or permission to deduplicate writes. Exact multiplicity is **documented_only** in this contract.

### Final phase: captures and fixed-address interleaving

For clarity, the following descriptions distinguish:

- The **late scaled base**: four times the adjusted value described above.
- The **doubled chain base**: twice the later byte-chain-derived word.
- The **captured update base**: the fixed-storage word loaded before the 0x60 store.

These descriptions introduce no object types or disjointness assumptions.

The opening order of the final phase is explicitly:

1. Read the word at fixed address 0xA9.
2. Read the word at offset 0x74 from four times the later byte-chain-derived word.
3. Write a byte at fixed address 0x3A, carrying the low eight bits of eight times the adjusted value plus 0x30.
4. Read the word at offset 0x14 from the doubled chain base.
5. Read the word at offset 0x04 from the late scaled base.

The 0x3A write precedes the last two reads. Moving those reads ahead of it is not equivalent when their storage overlaps that byte.

The subsequent writes place captured low bytes at offset 0x0D of the doubled chain base and offsets 0x0D and 0x09 of the late scaled base. Between these, offset 0x08 of the late scaled base receives byte 0x6C. The doubled chain base then receives its own value as a word at offset 0x54.

Fixed address 0x67 receives the low byte of the captured 0xA9 word. **A derived word is then read at offset 0x44 from the doubled chain base, before fixed address 0x67 is read for the byte store to fixed address 0x21.** Thus, the 0x21 store consumes a fresh read of 0x67, not necessarily the originally captured low byte.

The offset-0x44 word supplies several following writes: its low byte goes to offset 0x10 of the late scaled base, and its full word goes to offset 0x54 of the captured update base. A shifted low byte is written at offset 0x01 of the doubled chain base. The captured update base’s offset-0x54 word is then overwritten with the late scaled base.

A fresh word read at offset 0x40 of the late scaled base is subsequently copied to its offset 0x10, replacing the earlier byte-level update there. Between that read and copy, the previously captured offset-0x04 word is written to offset 0x74 of the captured update base. A word store at offset 0x44 of the captured update base follows the copy.

### Final phase: repeated reads of 0x67 and termination

Fixed address 0x67 is read separately for **two later byte stores to offset 0x09 of the late scaled base**.

The first of these reads occurs after the preceding derived writes. After its byte store:

- Offset 0x09 of the doubled chain base receives an earlier captured low byte.
- Offset 0x44 of the late scaled base receives the full captured 0xA9 word.
- Offset 0x54 of the late scaled base is read as a new destination base.

Only then is fixed address 0x67 read again for the second offset-0x09 byte store. These two reads cannot be replaced by one captured byte: the intervening derived writes may overlap 0x67.

The newly loaded destination base receives a byte at offset 0x0D from the captured offset-0x74 word. The earlier captured offset-0x14 word is written to offset 0x54 of the doubled chain base. After another word read at offset 0x14 of the late scaled base, further byte and word stores overwrite its offset 0x09 and offset 0x44.

The closing chain reads a word at offset 0x04 of the doubled chain base, stores halfword 0x65 at twice that newly loaded base, and reads its offset-0x64 word. The previously loaded destination receives a byte at offset 0x11 and word value 100 at offset 0x54. A fresh offset-0x74 word is read from the closing chain base, followed by a word read at offset 0x64 of the doubled chain base.

The final direct stores include a byte at offset 0x09 of the doubled chain base, a word at offset 0x54 of the last loaded base, and a word at twice the closing chain’s offset-0x64 value.

The terminal transfer receives:

| Position | Represented value |
|---|---|
| 1 | 0x72 |
| 2 | The closing chain’s offset-0x64 word |
| 3 | The earlier captured offset-0x14 word from the doubled chain base |
| 4 | The closing chain’s freshly read offset-0x74 word |

Target selection and subsequent control flow remain unresolved.

## Side effects

The established effect surface includes unresolved dependency effects, computed-address mutations, fixed-address accesses, and the terminal transfer.

No explicit transaction, rollback, lock, cleanup path, or structured error accumulator is represented. This establishes **absence of a visible rollback mechanism**, not a guarantee that modified state survives a failure. Unknown dependencies, traps, handlers, or the execution environment may restore, overwrite, or otherwise change state.

A completed effect remains part of the historical execution trace even if later actions reverse its state consequence. State observable after failure is **documented_only**.

Repeated stores are distinct represented events. Whether every event is externally observable depends on memory attributes and execution semantics. Trace equivalence must not be reduced to equality of final ordinary-memory contents without additional evidence.

## Dependencies

No external dependency identity is resolved by the supplied map. The following document-local opaque IDs describe unresolved roles:

| ID | Role |
|---|---|
| F-D001 | Initial incoming-state-derived target |
| F-D002 | Embedded-location-derived target family |
| F-D003 | Terminal unresolved target |

F-D002 may encompass many different functions; it is not a shared recovered identity.

For every dependency, argument and result conventions beyond represented positions, global preservation, register preservation, ownership, release behavior, blocking, exceptions, reentrancy, and nonreturning behavior are **documented_only**. Unused ordinary results do not imply purity.

## Acceptance examples

These examples have not been executed.

### Byte widening

If a represented byte read returns 0xE7, its corresponding widened word store carries 0x000000E7, not 0xFFFFFFE7.

### Small derived address

Under the bit-vector interpretation, the small derived base is a multiple of eight no greater than 1016. If its input is zero, the offset-0x14 clear targets address 0x14, conditional on that access being valid.

### Capture before the 0x60 write

If the fixed-storage base load returns one value and the following 0x60 word store changes overlapping storage, repeated updates still use the value captured before that store.

### Interleaved 0x3A write

If either final-phase capture at derived offset 0x14 or 0x04 overlaps fixed address 0x3A, its read occurs after the 0x3A byte write. The earlier fixed 0xA9 and derived offset-0x74 reads occur before that write.

### Fresh reads of 0x67

If 0x67 initially receives 0x12 but an intervening derived write changes it to 0xA5 before a later read, the corresponding byte store consumes 0xA5. This applies independently to the 0x21 store and each of the two later offset-0x09 stores.

### Intermediate values

An observer capable of distinguishing the offset-0x20 word stores can distinguish 0x20, 0x2F, the widened byte, and 0x20. A final-value-only check is insufficient.

### Failure

If a later access faults after earlier stores complete, those stores have historically occurred. No structured error return, rollback, or persistence of their resulting state after failure is established.

### Terminal arguments

If F-D003 is reached, its first represented argument is 0x72. The remaining arguments follow the capture ordering and provenance specified above, without assigned domain meanings.

## Uncertainties

The following remain **documented_only**:

- Authenticity and completeness of the supplied representation.
- Actual architecture, calling convention, byte order, alignment, and overflow semantics.
- Dependency identities and secondary-result provenance.
- Exact repeated-group multiplicity.
- Full alias relationships and fixed-storage overlap.
- Valid memory regions, object boundaries, ownership, and lifetimes.
- Excessive dynamic-shift behavior.
- Failure handling and post-failure state.
- Concurrency, device-memory semantics, and external observability.
- Terminal target identity and whether execution returns.

Character-oriented output and relationship maintenance are inferred possibilities, not acceptance requirements.

## Evidence

This contract derives from the supplied textual representation, not from the prior draft or reviewer assertions. Static evidence includes width-specific accesses, explicit argument transformations, saved results, fresh reads, finite repeated writes, and the unresolved terminal transfer.

In particular, the represented ordering supports the fixed-storage capture before the 0x60 store, the 0x3A write between final-phase reads, and three separate reads of 0x67 after its explicit write. The representation contains no explicit rollback path but provides no failure-handling contract.

Comments and warnings are unverified annotations, not independent proof of a memory layout or control-flow interpretation. No dependency implementation, caller contract, executable trace, or runtime test result was available.
