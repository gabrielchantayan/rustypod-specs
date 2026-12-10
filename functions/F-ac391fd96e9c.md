<!-- Trusted provenance: F-ac391fd96e9c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ac391fd96e9c

## Purpose

F-ac391fd96e9c accepts three 32-bit arguments, performs an extensive sequence of indirect dependency invocations, mutates computed and fixed-address storage using mixed widths, and reaches an unresolved terminal invocation.

**Established static evidence:** the supplied representation describes argument transformations, indirect calls, retained dependency results, ordered memory accesses, overlapping storage, repeated writes, and four terminal argument words. It does not establish an application-level operation or a success condition.

**Inferred intent:** some writes resemble relationships between address-bearing records. This resemblance does not establish a list, tree, allocator, serialization format, or ownership model.

This is a static, partial behavioral contract. Unknown dependency semantics and target-specific execution rules remain `documented_only`. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First argument | 32 bits | Shifted left by eight positions for the initial invocation. Some expressions interpret it as signed. |
| Second argument | 32 bits | Passed unchanged as the initial invocation’s second represented argument. |
| Third argument | 32 bits | Passed unchanged as the initial invocation’s third represented argument. |

No supplied evidence identifies these arguments as pointers, lengths, handles, or enumerations.

### Implicit inputs

Execution additionally depends on:

- Incoming return-link state, used to form the first indirect target.
- An incoming register value used in shifted argument expressions.
- Additional register outputs from dependencies, beyond their represented ordinary results.
- Embedded target locations combined with displacement 0xFFE.
- Memory contents at computed addresses and fixed storage.
- An unresolved terminal target.

Unavailable implicit state cannot safely be replaced with zero. Dependencies are not assumed to preserve globals, memory, ownership, or otherwise unspecified register state.

### Outputs and preconditions

No explicit return value or status protocol is established. Observable outputs are dependency invocations and memory effects.

Normal completion requires every reached control target and memory access to be valid under the actual execution model. The body visibly supplies no general validation, bounds enforcement, null handling, alignment repair, rollback, or fault recovery.

A represented return follows the terminal invocation. Whether that target returns, and whether the represented invocation accurately describes the underlying terminal transfer, remain `documented_only`.

## Behavior

### Execution and observation model

The represented body has three broad regions: indirect invocations, direct memory mutations, and a terminal invocation. No explicit conditional branch or loop appears. Repetition is expressed as repeated operations, not as a visible data-dependent loop.

Ordering below describes the supplied static representation. It does not establish atomicity, synchronization, volatile semantics, or hardware memory ordering. Where accesses are observable, equivalence requires preserving their meaningful order and read dependencies, not merely their final stored values.

Computed destinations may alias each other or fixed storage. A read uses storage as it exists when that read is reached. Fixed addresses are not independent abstract globals, and their values cannot generally be captured at entry.

### Indirect invocation region

The initial dependency receives four represented words:

1. The first explicit argument shifted left by eight positions.
2. The second explicit argument unchanged.
3. The third explicit argument unchanged.
4. The incoming implicit register value shifted left by nine positions.

Its target depends on incoming return-link state plus 0xFFE.

Interior invocations use targets derived from embedded locations plus the same displacement. Calls with no represented explicit arguments occur extensively between calls with transformed arguments. Such calls may still have implicit inputs and arbitrary effects.

Represented results include individual 32-bit words, 64-bit quantities, and additional register outputs with unresolved signatures. Common argument forms include a low result word shifted left by eight, an unchanged high word, masked fields shifted into different positions, duplicated argument values, and explicit zero arguments. Some invocations instead shift the high word or use results retained across intervening calls.

Visible masks select fields including 24, 22, 21, 20, 19, 18, 17, 16, 14, 13, 12, 11, and one bit. These transformations are not interchangeable with lossless pointer conversion or full-width forwarding.

A dependency with an unused ordinary result is not necessarily effect-free. Repeated calls, duplicated arguments, and zero-valued arguments do not permit removing invocations. The complete call-by-call trace and resolved callee contracts are not enumerated here; whole-region replacement equivalence remains `documented_only`.

### Widths and arithmetic

The representation uses 8-, 16-, 32-, and 64-bit quantities. Computed address expressions use represented 32-bit values; no wider address arithmetic is established.

Unsigned 32-bit left shifts retain the low 32 result bits. Unsigned right shifts are logical. A 64-bit result’s high word consists of bits 32–63. Logical shifts of the full result by 34, 36, or 44 yield that high word shifted right by two, four, or twelve, respectively. They do not operate on the low word.

Explicit byte stores retain the low eight bits; explicit halfword stores retain the low sixteen. Explicit byte reads converted to unsigned 32-bit values produce 0–255. This does not establish the declared width of an otherwise undeclared fixed-storage symbol.

Signed left shifts, multiplication, subtraction, and address addition require target-specific interpretation when operands are negative or results overflow. A 32-bit wrapping interpretation is conditional, not a portable guarantee for every bit pattern.

One late signed right shift uses the low byte of a derived address as its count. That count may exceed 31. Count normalization and negative-operand behavior remain `documented_only`.

### Access footprints

The following are access footprints, not a declared record layout:

| Relative offset | Represented access widths |
|---|---|
| 0x01, 0x05, 0x08, 0x09, 0x0D, 0x11, 0x15, 0x19 | 8 bits |
| 0x04, 0x10 | 8 or 32 bits |
| 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74 | 32 bits |

Additional byte, halfword, and word stores use scaled values directly as addresses.

Word accesses at 0x14 overlap byte accesses at 0x15 when their bases coincide. Likewise, a word at 0x10 overlaps a byte at 0x11. Different symbolic address expressions may also designate identical storage. Byte order and alignment requirements are not supplied.

### Early mutations and fixed-storage ordering

The direct-memory region starts with a word store at offset 0x14 from the high word of the final represented 64-bit dependency result. The stored value is retained from an earlier transformation.

A byte at offset 0x09 of another derived base receives the low byte of that high word, then receives a retained transformed value’s low byte. Between those byte stores, a word at a result-derived address scaled by 256 plus 0x54 receives another retained scaled value.

Subsequent operations clear a word at offset 0x14, read a byte at offset 0x05 of that same base, clear a second base’s word at 0x14, and store the zero-extended byte at the first base’s offset 0x34. A word is then read at the first base’s 0x14 before the second clear is repeated. Aliasing prevents treating the read as necessarily zero.

The second base is derived by shifting a represented word left eight, masking with 0x7FFF, logically shifting right six, and doubling. Under the represented 32-bit interpretation it is a multiple of eight between 0 and 1016. Other bases use shifts by 25 or multiplication by 0x02000000; under wrapping arithmetic these retain only limited source information.

The meaningful early fixed-storage interactions occur within these mutations:

- After repeated byte stores at the small base’s offset 0x15, storage at **0x05 is read** and converted to an unsigned 32-bit value. Its declared access width is unavailable.
- Only afterward, **a byte is written at 0x01**, carrying the small base’s low byte.
- The value read from 0x05 becomes an address component. A byte is written at its offset 0x15; later a word is read at its offset 0x54 and then replaced there.
- After further computed relationship writes, **a word is written at 0x54**, carrying twice the word previously read from that computed offset 0x54.
- Computed word and repeated byte writes follow before **a byte is written at 0x15**, carrying the small base’s low byte.

Thus the fixed-storage subsequence is a read at 0x05, byte write at 0x01, word write at 0x54, and byte write at 0x15, with consequential computed accesses between them. These operations cannot be grouped into an entry-time snapshot and final global update.

### Relationship and constant-writing region

The middle region reads words at offsets including 0x04, 0x44, 0x64, and 0x74, and uses loaded values as further bases. It writes self-references, doubled and scaled values, low-byte address portions, and replacements for previously written fields. Some identical stores are repeated.

A byte read at offset 0x05 is used as an unsigned address component for a later word read at offset 0x74. Another byte at that same symbolic offset is read again after intervening writes; these reads need not agree.

Later stores place 0x3A using three widths: a byte at four times a loaded value, a halfword at eight times that value, and a word at the four-times address plus 0x20.

A different base, derived after subtracting decimal 150 and scaling by four, receives four ordered word stores at offset 0x20:

**0x20 → 0x2F → an intervening zero-extended byte read from that base’s offset 0x04 → 0x20.**

The byte is read after the 0x2F store, not captured beforehand.

### Fixed-base capture and repeated updates

Following the four-store sequence, a represented 32-bit base is loaded from fixed storage at **0x087FBBBC**. The represented word assignment of **0x20 to fixed storage at 0x60 follows that load**, before the repeated computed updates begin. The fixed-storage declarations themselves are not supplied; the represented value widths do not establish every underlying access detail.

The retained base from 0x087FBBBC is used throughout the repeated region. It is not visibly reloaded for each repetition. A later write that aliases 0x087FBBBC can change storage without changing this already captured base.

For the final-region descriptions, the following contract terms identify retained values, not objects or ownership:

- **Fixed-derived base:** the captured value from 0x087FBBBC.
- **Adjusted base:** the subtract-150 quantity scaled by four.
- **Paired base:** twice the loaded value used for the 0x3A stores.
- **Quadrupled base:** four times that same loaded value.

The repeated region orders four writes per group: a computed word at offset 0x54, a byte at the fixed-derived base’s 0x19, a byte at the adjusted base’s 0x11, and a word at the fixed-derived base’s 0x34.

The byte values are retained low bytes of the adjusted and fixed-derived bases. The initial group uses an earlier scaled quantity for its first destination and last value; subsequent groups use the subtract-150-derived quantity scaled by eight. The repeated groups remain distinct accesses. Their complete multiplicity is not enumerated in this partial contract; reducing them to final assignments is not supported.

### Final captures and fixed-storage reloads

After the repeated updates, a represented **word read from fixed storage at 0xA9** supplies a retained 32-bit value. A **word read at the quadrupled base’s offset 0x74** follows. Both precede the **byte write at fixed address 0x3A**, whose value is the low byte of eight times the subtract-150 quantity plus 0x30.

Only after that fixed byte write are words captured from the paired base’s offset 0x14 and the adjusted base’s offset 0x04. Consequently, either capture can reflect the 0x3A write if its footprint aliases that address. Neither capture may be moved ahead of it.

Computed byte writes then affect the paired base’s 0x0D and the adjusted base’s 0x08, 0x0D, and 0x09. The 0x08 byte is 0x6C; other values come from retained low-byte quantities. A word at the paired base’s 0x54 receives that base itself.

The next fixed-storage and computed-read boundary is significant:

- **A byte at 0x67 receives the low byte of the retained value from 0xA9.**
- **A word is then read from the paired base’s offset 0x44.**
- **Storage at 0x67 is read for a byte write at 0x21.**

The read supplying 0x21 is a reached storage read, not an unconditional reuse of the retained 0xA9 value. The declared width of the 0x67 source symbol is unavailable; the destination is byte-wide.

The computed word from offset 0x44 then supplies byte and word writes, including the value subjected to the variable-count signed right shift. A destination at the fixed-derived base’s 0x54 is overwritten first with that loaded word and subsequently with the adjusted base.

Further captures and mutations include reading the adjusted base’s 0x40, restoring the earlier capture from its 0x04 into the fixed-derived base’s 0x74, writing the 0x40 capture to the adjusted base’s 0x10, and writing the paired base to the fixed-derived base’s 0x44.

**Storage at 0x67 is read again** for a byte write to the adjusted base’s 0x09. After another computed byte write and a word write of the retained 0xA9 value to the adjusted base’s 0x44, a word is read from its 0x54. **A further read of 0x67** then supplies another byte write to the adjusted base’s 0x09.

These are separate read dependencies. Intervening computed mutations may alias 0x67 or its source footprint. Equality between the reloads, or with the original low byte from 0xA9, is not guaranteed.

### Final writes and terminal arguments

The retained value from the quadrupled base’s 0x74 supplies low-byte writes. The earlier paired-base 0x14 capture is stored into the paired base’s 0x54 without being recaptured.

Late reads include the adjusted base’s 0x14 and the paired base’s 0x04. The latter supplies a base for a halfword store of 0x65 at twice that base, followed by word reads at offsets 0x64 and 0x74.

Additional effects include a word store of decimal 100 at offset 0x54, another read from the paired base’s 0x64, a byte store at its 0x09, and a word store through twice the value loaded from the late base’s 0x64.

The terminal dependency receives:

1. Constant 0x72.
2. The late word loaded at offset 0x64 from the base obtained through the paired base’s 0x04.
3. The earlier capture from the paired base’s 0x14.
4. The late word loaded at that same late base’s 0x74.

These are captured argument values, not guaranteed terminal-time memory contents. No result check follows.

## Side effects

Computed and fixed-address accesses share one potentially overlapping memory state. The supplied overlap annotation is consistent with the mixed-width accesses; it does not establish independent global objects.

No explicit allocation, release, retain, or ownership transfer is identifiable. This provides no guarantee about dependency-owned resources or dependency effects.

There is no visible rollback or cleanup path. A fault or non-returning dependency may leave earlier effects intact. Fault delivery, thread safety, reentrancy, and concurrent access behavior remain target-dependent or unresolved.

## Dependencies

Only the subject has a supplied resolved opaque ID. The following are contract-local opaque placeholders:

| Opaque ID | Boundary | Established facts |
|---|---|---|
| F-unknown-001 | Initial indirect target | Return-link-derived target; four entry-derived argument words. |
| F-unknown-002 | Interior indirect-target family | Multiple unresolved targets; transformed words, 64-bit results, and additional register outputs. |
| F-unknown-003 | Terminal target | Four represented arguments beginning with 0x72. |

F-unknown-002 does not denote one proven shared callee. No placeholder implies preservation, purity, allocation behavior, ownership, or normal return.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Entry transformation:** with first input 0x1234 and implicit register input 3, the initial first and fourth arguments are 0x00123400 and 0x00000600, provided the shifts have their represented meaning. The other explicit inputs pass unchanged.

2. **Full-width extraction:** a 64-bit result with high word 0x12345678 yields 0x01234567 after a logical right shift by 36. Shifting its low word instead is unacceptable.

3. **Small-base boundary:** source words 0 and 0x7F produce small bases 0 and 1016 under the represented arithmetic. No visible bounds check rejects either automatically.

4. **Fixed-storage timing:** if a preceding computed write changes storage at 0x05, its later fixed read must use the changed storage. An entry snapshot is insufficient. The byte write at 0x01 follows that read.

5. **Fixed-base capture:** if the write at 0x60 aliases the storage read at 0x087FBBBC under an unusual mapping, the repeated region still uses the value captured before that write, assuming the represented accesses complete.

6. **Post-0x3A capture:** if the paired base’s 0x14 word overlaps address 0x3A, its capture reflects the intervening byte write according to target byte order. Capturing before the write is unacceptable.

7. **0x67 reloads:** if a computed write between two reads of 0x67 changes the relevant source storage, the corresponding byte destinations may receive different values. Reusing the first read or the original 0xA9 capture is insufficient.

8. **Ordered overwrites:** an observable trace at the adjusted base’s 0x20 preserves 0x20, 0x2F, the reached byte-read result, and 0x20, rather than only the final value.

9. **Terminal capture:** reaching the terminal boundary supplies 0x72 first and the earlier paired-base 0x14 capture third, even if that source field has subsequently changed. This does not prove successful return.

## Uncertainties

The following remain `documented_only`:

- Application purpose, valid input domain, and runtime reachability.
- Actual calling convention and complete implicit register contract.
- Resolved dependency identities, signatures, effects, and terminal-transfer semantics.
- Whole-phase trace equivalence beyond the observations specified here.
- Complete repeated-region multiplicity, not enumerated here.
- Fixed-symbol declarations, including the width of the 0x05 read and 0x67 reloads; actual access details where only a represented receiving value is typed.
- Byte order, alignment, accessible memory, address mapping, and pointer provenance.
- Signed overflow and variable-count shift behavior.
- Ownership, lifetime, concurrency, fault delivery, and normal completion.

These limitations do not erase the established ordering of fixed and computed accesses.

## Evidence

The contract is based solely on the supplied static representation. Prior prose, reviewer statements, and source comments are not independent proof.

The represented accesses establish the early fixed-storage sequence, the base capture before the 0x60 assignment, the final reads before the 0x3A byte write, subsequent field captures, and distinct reloads of 0x67 after intervening operations.

No implementation inspection beyond the supplied material, dependency execution, runtime tests, or fault experiments has been performed. Acceptance examples describe conditional obligations only.
