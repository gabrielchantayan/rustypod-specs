<!-- Trusted provenance: F-88ca0bde9a03; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-88ca0bde9a03

## Purpose

F-88ca0bde9a03 performs a finite, ordered sequence of indirect calls, calculated memory accesses, and global assignments, then enters unconditional repetition involving further calls and byte writes.

The established behavior is low-level state manipulation. Initialization or control activity is **inferred intent**, not an established application-level purpose. Storage labels do not establish device, exception, reset, or memory-management semantics.

Progress through every phase is conditional on preceding calls returning and preceding accesses completing. The supplied representation does not establish executable reachability, valid address mappings, or a complete calling convention.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit body use. |
| Second argument | 32 bits | No explicit body use. |
| Third argument | 32-bit address representation | Halfword destination and numeric operand for scaled addresses. |
| Fourth argument | 16 bits | Value for repeated initial halfword stores. |

In this contract, **P** denotes the numeric third-argument address and **V** the fourth argument.

Addresses such as 2P, 64P, and 128P are numeric address calculations, not element offsets within an established array. No allocation extent, enclosing object, or accessible length is supplied. The initial contents at P are not explicitly read before the first overwrite.

### Additional entry state

The representation also consumes:

- An incoming control-address value used to derive the first indirect-call target.
- An incoming 32-bit value shifted left by four for that call.
- An incoming signed 16-bit value shifted left by five for early halfword stores.

Their relationship to the explicit arguments is **documented_only**. Later operations also consume secondary call-result channels whose ABI interpretation is unresolved.

### Global-storage roles

These descriptive labels identify represented access roles, not implementation identifiers:

| Label | Explicit accesses |
|---|---|
| **Scaling global** | Three early reads supplying six halfword-clear destinations. |
| **Reset-associated global** | Five zero assignments. |
| **Auxiliary global** | Two zero assignments and three reads. |
| **Selector global** | Three reads used in address calculations. |
| **Word-68 global** | Three word reads from numeric address 68. |
| **Status global** | One assignment of a logically right-shifted call result. |

The roles do not establish disjoint physical storage. The representation includes a warning about overlapping global symbols. Missing global declarations and widths not otherwise established remain **documented_only**.

### Output and environmental requirements

No ordinary result or normal return is represented. If execution reaches the repeating phase and all calls and accesses continue completing, execution does not terminate normally.

Progress requires callable indirect targets and readable or writable calculated locations of the applicable widths. Alignment, address conversion, and access validity depend on the execution environment.

There are no explicit null, bounds, alignment, or address-validity checks. Non-null P alone is insufficient for safety.

## Behavior

### Widths and arithmetic

The represented model uses 8-bit bytes, 16-bit halfwords, 32-bit integers and addresses, and some 64-bit call results.

Stores retain the low 8, 16, or 32 bits for byte, halfword, or word destinations respectively. Splitting a 64-bit result produces low and high 32-bit components; this does not establish memory endianness.

Unsigned right shifts are logical. Fixed-width deductions below assume the represented 32-bit bit-operation model. Signed left-shift overflow, signed multiplication overflow, and integer-to-address conversion remain **documented_only**. Calculations must not silently be interpreted as arbitrary-precision arithmetic.

Repeated stores remain distinct represented operations, including when destinations alias or values agree.

### Initial calls and halfword stores

Four indirect calls precede the first explicit store:

1. A call receiving 2P and the additional incoming 32-bit value shifted left by four.
2. A companion call with no visible arguments.
3. A call receiving 2P in both visible argument positions.
4. Another companion call with no visible arguments.

Let **E** be the incoming signed halfword shifted left by five and narrowed to 16 bits. Let **T** be P shifted left by seven and narrowed to 16 bits.

The subsequent halfword stores have this order:

| Order | Numeric destination | Value |
|---:|---|---|
| 1 | 2P | V |
| 2 | P | E |
| 3 | 128P | V |
| 4 | 64P | E |
| 5–10 | Three alternating pairs at 128P, then 64P | V, then T |
| 11–18 | Four alternating pairs at 128P, then 64P | Zero, then T |

Aliasing does not remove any operation from this sequence.

### Scaling-global snapshots and clearing

Three separate scaling-global evaluations occur before the first of the next six stores:

- **A** is captured first and retained for the final four destinations.
- **B** is read next to prepare the second destination.
- **C** is read last to determine the first destination.

The six halfword stores all supply zero, at destinations:

| Order | Numeric destination |
|---:|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

A, B, and C need not agree. No dependency call intervenes, but external activity or concurrent changes are not excluded.

### Reset-associated assignment boundaries

The five zero assignments to the reset-associated global occur:

1. After the six scaling-global clears, before a four-zero-argument call and its companion.
2. After four further calls: that pair, followed by a pair whose leading call receives two captured zero values.
3. After eight more calls. Their leading calls consume, successively, four zeros, a shifted result, a previous result with zeros, and a repeated previous result. This assignment precedes the long call-result-derived halfword phase.
4. After that halfword phase, including its trailing scaled clears, before calls using explicitly zero-initialized numeric state.
5. After twelve zero-derived halfword stores, before calls obtaining further clearing addresses.

These assignments establish write boundaries, not continuous zero invariants. Dependencies, overlapping writes, or external activity can change the storage afterward.

### Call-result-derived halfword phase

Call groups obtain 64-bit results, forward their halves, and derive bases from high halves shifted left by sixteen.

Interleaved halfword stores include destinations at:

- Twice a derived base and the base itself.
- A base plus its masked low 24 bits logically shifted right by fourteen.
- 256 times a base.
- That scaled address plus a call-derived displacement.

Values include explicit zero, narrowed address transformations, and halfwords retained from earlier groups.

A base obtained by a 32-bit left shift of sixteen has zero low sixteen bits. Narrowing that base, or a further left shift of it, to a halfword therefore produces zero under the represented model. This does not make every value expression zero: one displacement-associated store uses masked upper address bits shifted into halfword bit fifteen and can supply 0x8000.

The trailing updates include a base masked to 24 bits and shifted right by eight, twice that reduced address, the preceding base and twice it, and scaled destinations derived from its upper half. Some stores receive a narrowed call result. Four final scaled zero stores precede the fourth reset-associated assignment.

### Zero-derived and secondary-result clears

The next calls consume numeric state explicitly initialized to zero. Its shown shifts and masks remain zero under the represented model.

Twelve subsequent halfword stores therefore each write zero at numeric address zero. They remain twelve separate operations. The fifth reset-associated assignment follows.

Further calls obtain an ordinary-result address and four addresses through secondary result channels:

- The ordinary-result group clears twice its address, then the address itself.
- Each of the first three secondary-result groups performs that destination pair twice.
- The fourth secondary-result group performs the pair once.

Neither zero-address validity nor secondary-result-address validity is established.

### Byte selection and partial layouts

A recurring operation reads an unsigned byte from a calculated source, zero-extends it, adds seventeen, and writes a byte at the resulting numeric destination. These byte-selected destinations range from 17 through 272 inclusive. They are not fields seventeen bytes after the selector’s source object.

Written values include zero, low bytes of shifted results, low bytes of word reads, and low bytes of retained words logically shifted right by twenty-two. Selector sources include scaled results, doubled or quadrupled previously captured bytes, and calculated addresses with an offset of one.

Other established accesses include:

| Relative location | Access role |
|---|---|
| Offset 0 | Word input in partial-record processing. |
| Offset 4 | Following-word input. |
| Offset 12 | Address passed to dependencies. |
| Offset 17, then offset 1 | Ordered pairs of direct byte stores. |
| Offset 17 | Direct stores of eight and later five, separated by calls. |
| Offset 20 | Numerous calculated word destinations and some word inputs. |
| Offset 28 | Direct byte destination. |

These observations establish partial layouts only, not a shared record type or complete object extent. Passing the location at offset twelve does not establish a payload format or ownership transfer.

Where a selected-byte assignment also reads a word for its value, both inputs precede the store. Their relative evaluation order is not separately established unless the representation sequences them.

### Global chronology within the later phases

The following chronology distinguishes assignments, fresh reads, and uses of captured values.

**1. First auxiliary assignment.** Immediately after the last secondary-result halfword-clear group, the auxiliary global receives a zero-derived value. Extensive calls, byte selections, and word updates follow. Its first explicit read has not yet occurred.

**2. First selector-global read and captured-value uses.** During that intervening activity, the selector global is read for the first time. Its captured numeric value selects a zero-byte destination at that value plus seventeen and supplies subsequent call arguments.

After intervening calls and another selected-byte update, a byte is read at twice this captured selector value plus one. That access is calculated memory input, not a second read of the selector global.

The global-based destination is not established to lie between 17 and 272: the missing declaration does not establish that the global itself is byte-width. Additional calls and calculated accesses follow these captured-value uses before the first auxiliary read.

**3. First auxiliary-global read.** After the first selector-global read and its described captured-value uses, a word store derived from a split call result occurs. The auxiliary global is then explicitly read for the first time.

This snapshot survives further calls and later supplies a word store at a call-derived destination with offset twenty, with the snapshot shifted left by five. The earlier zero assignment does not establish that the read returns zero.

**4. First two Word-68 reads.** Later, a calculated word is read and shifted left by ten. A direct byte store of eight at a retained base plus seventeen precedes the first explicit Word-68 read. That read supplies the second visible argument of a three-argument call.

After that call and four following calls, a direct byte store of five occurs at the same retained base plus seventeen. The second explicit Word-68 read supplies the second visible argument of the next call. The two reads are independent snapshots.

**5. Second auxiliary assignment and second read.** Subsequent calls and accesses include partial-record processing and a selected-byte write using a retained word shifted right by twenty-two. Another call group completes, and the auxiliary global is assigned zero again.

Five calls follow. A zero word is then stored at a call-derived destination with offset twenty, immediately before the second explicit auxiliary read. That snapshot must not be replaced with the preceding assigned zero.

**6. Second selector-global read.** Five more calls precede the second selector-global read. Its numeric value plus seventeen selects the destination for the low byte of the second auxiliary snapshot. Subsequent calls consume that snapshot shifted left by two and logically right by six.

**7. Third selector-global read and retained reuse.** After those call groups, a fresh third selector-global read selects the destination for a byte from the second auxiliary snapshot shifted right by twenty-two.

The third selector snapshot is retained across five more calls. A word is then read at 64 times that captured value. This is not a fourth selector-global read. The word obtained supplies both the value and the address component of a word store at four times that word plus twenty.

**8. Third auxiliary-global read.** Immediately after that word store, the auxiliary global is read afresh a third time. Multiplication of this snapshot by 33,554,432 prepares a destination component.

Five calls intervene before the previously obtained word is stored at that component plus twenty. The destination uses the captured third auxiliary snapshot, not a later reread.

**9. Third Word-68 read and distinct calculated input.** Further calls and selected-byte writes follow. A new call result determines a word destination at eight times the result plus twenty. The third explicit Word-68 read supplies the word stored there.

The same call result is separately masked to thirty bits and logically shifted right by twenty, yielding a displacement from 0 through 1,023. After five calls, a word is read at that displacement plus 68 and copied to a call-derived destination with offset twenty.

The calculated source ranges from numeric address 68 through 1,091 before platform interpretation. It is not necessarily another read of Word-68: equality requires zero displacement or an external aliasing relationship. Alignment is not guaranteed.

### Status assignment and unconditional repetition

Near the end of the finite prefix, an unsigned 32-bit call result is logically shifted right by eighteen and assigned to the status global. The assigned value lies between 0 and 16,383. Shifting the retained reduced value right by nineteen produces zero; this does not constrain subsequent dependency results or later global contents.

More calls, byte selections, and word updates follow.

Immediately before repetition, an explicitly zero address component makes the selector source numeric address one. A byte read there selects the destination at its value plus seventeen. The stored byte comes from a call result shifted left by two. That shifted result also initializes a carried 32-bit value.

Each cycle performs five indirect calls before freshly reading the selector byte at address one. It writes the low byte of the carried value logically shifted right by twenty-two at the selected destination. Five further calls produce the next shifted call argument, and the carried value becomes zero.

The first cycle’s corresponding store may be nonzero. Later corresponding stores supply zero, although fresh selectors and new call results can continue changing destinations and arguments. No termination condition or stable final-memory state is established.

## Side effects

Calls, reads, and writes are interleaved. The function is not an atomic update. Repeated accesses and explicit global-read boundaries remain significant even when final memory contents coincide.

No explicit allocation or release is identifiable. Dependencies may allocate, retain, release, modify, or invalidate storage. Neither ownership transfer nor preservation of caller memory is established.

No checked rejection, error return, recovery, rollback, cleanup path, synchronization, or reentrancy guarantee is represented. Platform responses to invalid calls, inaccessible addresses, misalignment, or unsupported arithmetic remain **documented_only**.

## Dependencies

F-88ca0bde9a03 is the only established opaque function ID supplied. No opaque IDs identify its indirect targets; they remain **unresolved indirect dependencies**. The dependency map does not establish recursion.

Visible interactions include zero argument groups, shifted entry state, calculated addresses, forwarded ordinary results, split 64-bit results, and secondary result channels.

Calls with no visible arguments do not establish argument-free ABIs. Unconsumed ordinary results do not establish side-effect freedom. Global preservation, ownership, blocking, failure behavior, and lifetime effects remain **documented_only**.

## Acceptance examples

These are conditional acceptance criteria, not executed tests.

1. **Initial store order.** With returning dependencies and writable destinations, the halfword write at 2P precedes the write at P, followed by the remaining sixteen stores in the specified order.

2. **Distinct scaling snapshots.** If A, B, and C are 1, 2, and 3, and calculations and accesses are valid, the six halfword clears target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

3. **Aliasing.** If calculated destinations alias, every represented write still occurs. Final contents alone are insufficient to establish acceptance.

4. **Byte-selected destination.** A selector byte of 200 selects numeric address 217, not the selector-source address plus seventeen.

5. **First-read chronology.** A completed trace reaching the first Word-68 read contains, in order: the first auxiliary assignment; the first selector-global read and its described captured-value uses; the first auxiliary-global read; then the first Word-68 read. The second Word-68 read occurs afterward. Calls and calculated accesses remain interleaved.

6. **Independent Word-68 snapshots.** If the three explicit reads return different words, the first two relevant call arguments and the later word store use their respective snapshots, not a reused first value.

7. **Calculated offset 68.** A reduced displacement of one selects numeric address 69 for the later word read. This is not necessarily Word-68. Access validity and alignment remain environmental requirements.

8. **Auxiliary mutation.** If dependencies change auxiliary storage after a zero assignment, the next explicit read consumes its then-current value. Later dependency changes do not replace the captured third snapshot used for the prepared scaled destination.

9. **Selector mutation.** Different second and third selector-global snapshots select their respective byte destinations. The later word read at 64 times the third snapshot still uses that captured value.

10. **Repetition and failure.** With continuing successful calls and accesses, no normal completion occurs; corresponding cycle stores after the first supply zero. An inaccessible reached destination has no specified checked-error or rollback outcome.

## Uncertainties

The following remain **documented_only**:

- Application purpose, executable fidelity, function boundary, and interface accuracy.
- ABI origins of additional entry state and secondary results.
- Indirect-target identities and dependency effects.
- Signed-overflow, alignment, address-conversion, and endianness rules.
- Validity of low and zero addresses.
- Missing global declarations, physical overlap, and concurrent-access semantics.
- Complete object layouts, extents, ownership, and lifetimes.
- Runtime reachability of later phases and repetition.

Unknown dependency effects do not erase established access boundaries. In particular, neither auxiliary zero assignment justifies substituting zero for a subsequent explicit read.

## Evidence

**Established static evidence:** represented widths; ordered initial stores; three scaling-global evaluations; five reset-associated assignments; two auxiliary assignments and three reads; three selector-global reads; captured-value reuse across calls; three explicit Word-68 reads; a distinct calculated offset-68 read; result splitting and narrowing; and unconditional repetition.

The first auxiliary assignment precedes the first selector-global read. The selector’s captured-value uses precede the first auxiliary-global read. Both of the first two Word-68 reads occur afterward. These are separate chronological events, not one auxiliary assignment-and-read operation.

**Inferred intent:** initialization or low-level control suggested by repeated clearing and calculated state updates. No domain-specific guarantee follows.

**Unknown:** behavior beyond the supplied representation, dependency implementations, platform validity, and actual reachability. Annotations concerning removed unreachable material and overlapping symbols are representation limitations, not runtime observations.

Evidence is static only. No implementation access, dependency inspection, runtime observation, or runtime tests have been performed.
