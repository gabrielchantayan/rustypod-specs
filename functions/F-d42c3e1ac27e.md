<!-- Trusted provenance: F-d42c3e1ac27e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d42c3e1ac27e

## Purpose

F-d42c3e1ac27e invokes an ordered chain of indirect dependencies, transforms their result words, updates externally addressed storage, and finishes with an indirect dispatch.

The supplied static representation establishes these operations, but not an application-level purpose. Repeated field offsets do not establish ordinary object layouts. Numeric constants resembling characters do not establish text formatting.

This contract distinguishes:

- **Established static evidence:** behavior explicitly represented in the supplied material.
- **[INFERENCE]:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved semantics or explicitly identified limits of this contract.

All execution requirements are conditional on the representation accurately describing the executable and on preceding operations completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First input | Signed 32-bit word | Forwarded unchanged to the first invocation; also shifted left by 6 bits. |
| Second input | Signed 32-bit word | Shifted left by 9 bits for the first invocation. |
| Third input | Opaque 32-bit word | Forwarded unchanged to the first invocation. |

The first invocation receives four represented argument words, ordered as follows: first input, second input shifted left by 9, third input, first input shifted left by 6.

The visible body does not directly dereference an explicit input. Whether dependencies interpret these words as addresses, handles, or other values is documented_only.

### Implicit inputs

Execution additionally depends on entry control state, control-location-derived indirect targets, dependency result words, secondary result state, global storage, and values read through derived addresses.

Consequently, the function is not a pure transformation of its explicit inputs. Globals must not be assumed to retain their entry values across unresolved dependencies.

### Output and completion

No supported return value is established. Observable outputs consist of dependency invocations, memory accesses, global modifications, and the terminal dispatch.

An ordinary return follows the terminal invocation in the representation. Whether that invocation returns, or execution reaches the ordinary return, is documented_only.

### Preconditions

Uninterrupted execution requires valid indirect targets, compatible calling conventions, valid storage for every reached access, and compliance with platform alignment and address rules.

No visible validation enforces these conditions. Zero inputs are not explicitly rejected, but are not established as safe. No supported input range guarantees completion independently of implicit state.

## Behavior

### Ordering and arithmetic

The visible body contains an indirect-dependency phase, a direct-memory phase without intervening dependency calls, and a terminal dispatch. It shows no conditional alternative path, explicit retry, or recovery branch. Dependencies may themselves branch, fail, or not return.

Access widths are 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented as combined 64-bit quantities.

For a combined result, the low word comprises bits 0–31 and the high word bits 32–63. A combined right shift by 34, 36, or 44 therefore extracts the high word shifted right by 2, 4, or 12, respectively. These are not shifts of a 32-bit operand by an oversized count.

Unsigned right shifts introduce zeros. Byte loads used as word values are zero-extended. Byte and halfword stores retain the low 8 and 16 bits, respectively.

Address scaling, subtraction, multiplication, and left shifts have represented word-width operands or results; they must not be silently replaced by unlimited-precision arithmetic. Exact executable behavior for signed overflow, signed left shifts, pointer wrapping, and out-of-range variable shift counts remains documented_only.

### Indirect-dependency phase

The initial invocation is selected using entry control state and a represented displacement of 0xFFE. Later invocations use control-location-derived targets with the same displacement. No displayed arguments does not establish that an invocation has no effective inputs.

The chain is order-sensitive. Established transformations include:

- Shifting low result words left by 8 and forwarding high words separately.
- Reusing a transformed value in multiple argument positions.
- Passing retained results after intervening invocations.
- Masking low-bit fields before shifting or extracting them.
- Passing literal zeros alongside unresolved secondary result words.
- Extracting fields from combined 64-bit results before narrowing.

Masks and shifts are not interchangeable. A masked value must not acquire bits discarded by the represented mask. Secondary result state must not be replaced with zero merely because its dependency signature is unresolved.

The full per-invocation argument ledger is not reproduced here; that is a **documented_only coverage limit**, not evidence that the visible order is unknowable. Dependency identity and signature uncertainty does not authorize removing, merging, or reordering invocations.

### Initial direct-memory effects

The final dependency result supplies low and high words. Earlier results supply a shifted base, a saved shifted value, and a bounded index.

The initial access order establishes:

- A word store at the final high word plus 0x14, followed by a byte store of that high word at an earlier base plus 9.
- A word store at the final low word scaled by 256 plus 0x54, followed by another byte store to the same offset-9 destination using a saved value.
- A zero word store at the shifted base plus 0x14, then a byte read at that base plus 5.
- A zero word store at twice the bounded index plus 0x14, followed by a word store of the captured, zero-extended byte at the shifted base plus 0x34.
- A word read at the shifted base plus 0x14, another clear at twice the bounded index plus 0x14, and two byte writes of the captured word’s low byte at the index-derived base plus 0x15.

The bounded index is formed by shifting a word left by 8, retaining the low 15 bits, and shifting right by 6. Only bit positions 2–8 can be set. Twice this index is therefore a constrained numerical base, not an unconstrained pointer.

These events are not independent initialization. Derived destinations may overlap; intervening stores can affect the word read following the initial clear.

### Early globals and captured links

After the two offset-0x15 byte writes, the function reads the byte at absolute address 0x05 and zero-extends it as a base. It then writes the low byte of twice the bounded index to absolute address 0x01.

Subsequent derived stores precede a word read at the byte-derived base plus 0x54. That word is retained as the **captured link**, and its original location is overwritten. Later references to the captured link use the retained word, not a reload of that location.

The function uses offset-0x74 words as destination bases, performs self-address word stores at the captured link plus 0x24, and intersperses byte writes with word updates.

One later global sequence is specifically ordered:

- A word at the index-derived base plus 0x14 receives an earlier result shifted left by 26.
- Absolute address 0x54 receives a **32-bit word containing the captured link shifted left by one**.
- The index-derived offset-0x14 word receives the captured link twice.
- Two byte writes at the index-derived base plus 0x15 receive the low byte of four times the captured link.
- Absolute address 0x15 receives the low byte of the index-derived base.

The absolute word store at 0x54 therefore precedes the absolute byte store at 0x15, with derived writes between them. Either absolute access can overlap derived storage.

### Derived regions and literal writes

Later accesses use word offsets 0x04, 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74, and several byte offsets. These are access locations, not a validated structure schema.

Fourfold and eightfold forms of the captured link participate in addresses and payloads. A byte read at offset 5 is zero-extended and used as a base for an offset-0x74 word read. Such reads occur at their represented positions; an earlier read from the same apparent address does not substitute for a later read.

For the remaining description:

- The **selected link** is the later word obtained through that byte-indexed offset-0x74 lookup.
- The **paired base** is twice the selected link.
- The **published base** is four times the selected link.
- The **adjusted base** is four times the captured link minus 0x96.
- The **scaled region** is four times the adjusted base.
- The **captured global base** is a subsequently loaded global word.

These labels identify retained numerical values, not ownership or object types.

The literal segment writes 0x3A as a byte at the published base, as a halfword at eight times the selected link, and as a word at the published base plus 0x20, in that order.

The scaled region plus 0x20 then receives successive word writes containing 0x20, 0x2F, a zero-extended byte read from the scaled region plus 4, and 0x20 again. The byte read follows the first two writes.

**The global word supplying the captured global base is read next, before the word write of 0x20 to absolute address 0x60.** The repeated block uses the captured base; it does not reload the provider after the 0x60 write. If that write overlaps the provider, the captured value remains the earlier one.

### Repeated store block

The block retains the captured global base and two byte payloads: the low byte of the scaled region and the low byte of the captured global base.

Each represented group orders four stores: a word at a scaled destination plus 0x54, a byte at the captured global base plus 0x19, a byte at the scaled region plus 0x11, and a word at the captured global base plus 0x34.

The first group uses eight times the captured link for the scaled destination and final word payload. Subsequent groups use eight times the adjusted base. The offset-0x54 payload is the published base.

No calls or provider reloads intervene. Exact repetition multiplicity is not enumerated in this contract, a **documented_only coverage limit**. Every represented repetition remains a separate access; a final-state-only replacement is not justified.

### Final snapshots and global-byte publication

After the repeated block, the following ordering is established:

1. Read the 32-bit global word at absolute address 0xA9.
2. Read the word at the published base plus 0x74.
3. Write a byte at absolute address 0x3A, containing the low 8 bits of eight times the adjusted base plus 0x30.
4. Read the word at the paired base plus 0x14.
5. Read the word at the scaled region plus 4.

Thus, the offset-0x14 and offset-4 snapshots are **not** captured before all further writes. Either read can overlap address 0x3A and observe the intervening byte store. The earlier global and offset-0x74 snapshots remain retained values.

Derived byte stores then update the paired base plus 0x0D and the scaled region plus 8, 0x0D, and 9. The offset-8 payload is 0x6C; the others use retained byte payloads. A self-address word store follows at the paired base plus 0x54.

Only then does absolute address 0x67 receive the low byte of the captured 0xA9 word. The function reads a word at the paired base plus 0x44, then reads the byte at 0x67 and writes it to absolute address 0x21.

The captured low byte of the 0xA9 word and later reads of 0x67 have distinct roles. The former supplies the initial publication to 0x67. Subsequent consumers read storage at 0x67 at their own positions.

### Remaining updates and terminal dispatch

The captured offset-0x44 word supplies a byte write at the scaled region plus 0x10, a word write at the captured global base plus 0x54, and a variable-count right-shift result narrowed into a byte at the paired base plus 1. The shift count is the low byte of the scaled-region address. Signed-shift and oversized-count semantics remain documented_only.

The captured global base plus 0x54 is then overwritten with the scaled-region address. A word read from the scaled region plus 0x40 precedes publication of the earlier offset-4 snapshot at the captured global base plus 0x74 and replacement of the scaled region’s offset-0x10 word by that newly read value. The captured global base plus 0x44 receives the paired base.

There are then **two distinct later reads of the byte at absolute address 0x67**, each supplying a byte store at the scaled region plus 9:

- The first occurs after the preceding derived stores.
- Before the second, the paired base plus 9 receives a retained byte, the scaled region plus 0x44 receives the captured 0xA9 word, and a word is read from the scaled region plus 0x54.

Those intervening stores may alias 0x67. Neither later read is unconditionally equal to the initial publication or to the other read.

The word captured from the scaled region plus 0x54 becomes another destination base. Its offset 0x0D receives the low byte of the earlier published-base offset-0x74 snapshot. The paired base plus 0x54 is restored from the retained offset-0x14 snapshot.

Further updates include a read at the scaled region plus 0x14; byte writes at the paired base plus 0x11 and scaled region plus 9; and a word write at the scaled region plus 0x44.

The closing accesses read a word at the paired base plus 4, store halfword 0x65 at twice that loaded value, and read its offset-0x64 word. The destination base captured from the scaled region receives a byte at offset 0x11 and word value decimal 100 at offset 0x54.

A subsequent offset-0x74 read from the loaded base and an offset-0x64 read from the paired base precede the last byte write at the paired base plus 9 and two final word stores. Those stores publish the earlier offset-0x64 word at the newly read destination plus 0x54, then publish that destination at twice the earlier offset-0x64 word.

The terminal invocation receives, in order:

- 0x72.
- The earlier offset-0x64 word.
- The retained paired-base offset-0x14 snapshot.
- The closing offset-0x74 word.

The third argument is a snapshot, not necessarily the current contents of its original location.

## Side effects

The function directly reads and writes storage outside its explicit argument list, including absolute low addresses. Byte order, alignment behavior, storage validity, and whether locations represent RAM, device registers, or encoded addresses are unresolved.

Overlapping accesses must not be modeled as independent variables. An offset-0x15 byte can overlap an offset-0x14 word. Likewise, global writes and derived accesses can affect the same storage.

No atomicity, synchronization, transaction, rollback, thread-safety, or reentrancy guarantee is established. Access ordering describes the supplied representation; it does not establish additional hardware memory-order guarantees.

No direct allocation or release operation is identified. Dependencies may allocate, release, retain inputs, or mutate globals. Ownership transfer and lifetime guarantees are documented_only.

There is no represented error return, validation failure, exception translation, or recovery path. Failure or nonreturn can leave earlier side effects in place.

## Dependencies

Only F-d42c3e1ac27e has a resolved identity in the supplied mapping. The following opaque references are descriptive placeholders, not verified implementation identities.

| Opaque reference | Role | Unresolved properties |
|---|---|---|
| F-000000000001 | Entry-state-selected invocation | Target, effective signature, result convention, side effects. |
| F-000000000002 | Subsequent control-location-derived invocations | Individual identities, target equivalence, argument interpretation, secondary results. |
| F-000000000003 | Terminal indirect dispatch | Target selection, ownership effects, failure behavior, return behavior. |

Grouping subsequent invocations under one reference does not permit merging them. No dependency is assumed to preserve globals, referenced storage, or unspecified result state.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial arguments.** With first input 3 and second input 5, the first invocation receives 3, 2560, the unchanged third input, and 192.

2. **Wide extraction.** A combined result with high word 0x12345678 produces 0x01234567 after a combined right shift by 36 and narrowing. A 32-bit shift by 36 is not equivalent.

3. **Bounded base.** If the index-producing word has low seven bits equal to 1, the index is 4. Twice the index plus 0x14 is address 0x1C, conditional on the represented arithmetic.

4. **Global word width.** If the captured link is 0x1234, the absolute-address-0x54 word write contains 0x2468. It precedes the absolute-address-0x15 byte write; replacing it with a byte write is incorrect.

5. **Captured global base.** If the base-provider word contains a value before the 0x60 store, the repeated block retains that value even if the intervening store changes the provider’s storage.

6. **Intervening snapshot write.** If either later snapshot spans address 0x3A, it observes memory after the byte write there. A contract taking both snapshots before that write is incorrect.

7. **Distinct global-byte reads.** If an intervening derived store changes 0x67 after its initial publication, a later copy from 0x67 uses the changed byte. Reusing the captured low byte of the 0xA9 word is not generally equivalent.

8. **Widening and intermediate effects.** A byte read of 0xE1 becomes word 0x000000E1. The literal destination’s successive word writes remain ordered events, even when the last value is 0x20.

9. **Partial execution.** If a dependency never returns, subsequent direct accesses and terminal dispatch need not occur. No rollback or successful status follows.

## Uncertainties

The following remain **documented_only**:

- Executable fidelity of represented call boundaries, widths, and result conventions.
- Exact dependency identities, effective signatures, and secondary-result origins.
- Signed arithmetic, address wrapping, byte order, alignment, and variable-shift semantics.
- Validity and meaning of absolute and derived storage.
- Allocation, release, retention, ownership, concurrency, and completion behavior.
- Full invocation-ledger coverage and enumerated repeated-block multiplicity in this document.

These limits do not make the explicitly described global accesses or snapshot ordering optional.

**[INFERENCE]** Recurring fields and self-address stores may manipulate linked state. Character-like literals may contribute to output construction. Neither interpretation defines acceptance behavior.

## Evidence

This contract uses the supplied static representation as evidence of represented behavior, not as independently authenticated executable truth. Comments, the prior draft, and reviewer feedback do not independently establish behavior.

The representation supports the corrected orderings directly: the base-provider load precedes the absolute 0x60 store; the absolute 0x3A byte write separates the first two final captures from the later snapshots; the absolute 0x54 word write precedes the absolute 0x15 byte write; and the later 0x67 reads occur after intervening derived stores.

No tools, runtime tests, dependency inspection, memory observation, or executable validation have been performed.
