<!-- Trusted provenance: F-c63cbe7d9cd5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c63cbe7d9cd5

## Purpose

F-c63cbe7d9cd5 performs an ordered prefix of indirect calls, transforms call results and additional call-associated state, and then performs mixed-width memory mutations. Its last represented action before return is an unresolved indirect transfer with four arguments.

The supplied static evidence does not establish an application-level purpose. Initialization, formatting, allocation, collection maintenance, and device control are not established interpretations. Repeated offsets and character-like constants do not identify object types or text operations.

This contract separates:

- **Established static evidence:** represented calls, value relationships, access widths, and ordering.
- **[INFERENCE]:** interpretations beyond those operations; these are not acceptance requirements.
- **documented_only:** unresolved behavior for which this contract supplies no guessed implementation semantics.

No runtime tests have been performed.

## Interface

### Inputs and completion

The represented interface has no explicit parameters and no explicit return value. Effective inputs nevertheless include:

- Incoming control-flow state used to form the first indirect destination.
- Ordinary and combined results of indirect calls.
- Additional call-associated state whose production is incompletely specified.
- Memory contents at fixed low addresses and derived addresses.
- A global word captured late in execution and used as an address base.
- The target and actual calling convention of the final indirect transfer.

A return is represented after the final transfer. Normal completion therefore depends on that transfer returning; no result value is specified.

### Widths and arithmetic

| Element | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword access | 16 bits |
| Word access | 32 bits |
| Selected combined call results | 64 bits |
| Address-bearing integer calculations | 32 bits |

Combined results are consumed as low and high 32-bit words. This logical decomposition does not establish an external result-return ABI or memory byte order.

Byte stores retain the low eight bits. Unsigned byte loads promoted to word values are zero-extended. Halfword constants occupy a 16-bit access, even when their numerical value fits in one byte.

Address calculations involve shifts, additions, subtraction, and multiplication at represented 32-bit widths. Where this contract uses a **32-bit bit-vector interpretation**, results are reduced to their low 32 bits before later use. Wider intermediate arithmetic is not automatically equivalent.

The evidence does not independently settle machine behavior for overflowing signed calculations, negative signed right shifts, or excessive shift counts. Those aspects remain **documented_only**, rather than being silently assigned host-language semantics.

### Preconditions and errors

Each reached indirect destination must be executable under its actual calling convention. Each memory access must be permitted at its actual address, width, and time.

There are no represented checks for null addresses, mappings, alignment, bounds, arithmetic overflow, or dependency success. Low-address accesses are part of the represented behavior, not rejected inputs.

No explicit error result, recovery branch, retry, or cleanup is shown. A fault or non-returning dependency can prevent later effects without undoing earlier ones. Entry-time memory validity is insufficient if dependencies or external actors can change the environment before an access.

## Behavior

### Ordered indirect-call prefix

The first call destination is formed from incoming control-flow state plus 0xFFE. Later destinations are formed from successive embedded control-location values with the same offset.

The prefix is represented as a straight-line sequence, without an explicit loop or conditional branch. Callees may still branch, mutate memory, fail, or never return.

Observable call order must be retained. A call cannot be discarded merely because its explicit result is unused. Calls displayed without arguments establish only that no arguments are explicit in the supplied representation, not a verified zero-argument ABI.

Represented argument relationships include:

- A returned word shifted left eight bits.
- A combined result’s shifted low word together with its unchanged high word.
- Further arguments derived from the high word.
- Repeated argument positions carrying the same transformed value.
- Explicit zero arguments.
- Reuse of captured results across intervening calls.
- Arguments derived from additional call-associated state rather than an ordinary explicit return.

No assumption is made that dependencies preserve global memory.

### Field transformations

Masks select fields before subsequent shifts. Relevant masks include low-24-bit and low-22-bit masks, together with narrower fields of several widths. A mask applied after a shift does not necessarily select the same original bits as a mask applied before it.

Logical right shifts are established where the represented operand is unsigned. Shifts of combined 64-bit results by 34, 36, and 44 bits extract portions of their high words; they are not shifts of a 32-bit operand by those counts.

Under bit-vector arithmetic, left shifts discard high bits. A later right shift does not recover them. Several captured quantities are explicitly zeroed and subsequently only shifted or masked; those particular derived arguments remain zero. This is not evidence that memory remains unchanged across calls.

### Values entering the direct-memory phase

The following descriptive roles identify arithmetic values, not object types:

| Role | Derivation |
|---|---|
| **Wide-stride base** | A returned word multiplied by 2²⁵ |
| **Narrow-stride base** | Twice a returned word after left shift by eight, masking with 0x7FFF, and logical right shift by six |
| **Shifted payload** | A captured low result word shifted left 25 bits |
| **Byte-aligned payload** | A captured returned word shifted left eight bits |
| **Final paired result** | Low and high words of the final combined result before direct accesses |

Under the 32-bit bit-vector interpretation, both payloads have zero low bytes. The narrow-stride base is a multiple of eight in the inclusive range 0 through 0x3F8. Thus some low-address accesses follow from the arithmetic itself.

### Initial writes and clear-and-reload sequence

The first mutation group establishes this order:

1. A word at the final high word plus 0x14 receives the shifted payload.
2. A byte at shifted payload plus 9 receives the final high word’s low byte.
3. A word at 256 times the final low word plus 0x54 receives the wide-stride base.
4. The byte at shifted payload plus 9 receives the shifted payload’s low byte, which is zero under bit-vector arithmetic.

Both byte writes are represented effects, even if the second overwrites the first.

The next group clears the word at wide-stride base plus 0x14, reads the byte at wide-stride base plus 5, clears the word at narrow-stride base plus 0x14, and writes the zero-extended captured byte as a word at wide-stride base plus 0x34. It then separately reloads the word at wide-stride base plus 0x14.

That reload is a required represented read, but ordinary aliasing does **not** establish a changed value:

- The only intervening store that can overlap the reloaded word is the narrow-stride-base-plus-0x14 clear.
- That store also writes zero.
- The word store at wide-stride base plus 0x34 cannot overlap the word at the same base plus 0x14 under 32-bit addressing.

Consequently, in stable ordinary RAM with conventional successful stores, the reload yields zero, including when the two cleared regions overlap. A different result would require additional conditions, such as external mutation or memory-mapped access behavior. Neither condition is established.

After the reload, the narrow-stride word is cleared again. Two separate byte stores at narrow-stride base plus 0x15 receive the reloaded word’s low byte.

### Low-address and linked mutations

A byte is read from absolute address 0x05 and zero-extended into an address-bearing value. A byte at absolute address 0x01 then receives the narrow-stride base’s low byte.

Subsequent operations mix captured values with newly loaded address bases. They include:

- A byte store at the absolute-0x05-derived base plus 0x15.
- A byte store at wide-stride base plus 0x11 using the byte-aligned payload, followed later by a separate zero store there.
- A word store of that payload at the reloaded word plus 0x54.
- A read of the word at the absolute-0x05-derived base plus 0x54 before replacing that word with the earlier reload.
- A word store at narrow-stride base plus 0x34.
- Further address-bearing reads at offset 0x74 and stores through the loaded words.

A captured word from this region is repeatedly doubled, quadrupled, and multiplied by eight. Its quadrupled value becomes an important later base. An absolute word at 0x54 receives its doubled value. An absolute byte at 0x15 receives the narrow-stride base’s low byte.

Repeated self-valued word stores and duplicate byte stores remain separate effects. A compound store contains two reads of the same offset-0x74 word: one supplies the destination base and one supplies the stored value. Their relative evaluation order is not established, and they are not a verified single snapshot.

Later address chains include a byte at a quadrupled base plus 5, followed by a word at that byte value plus 0x74. Word fields at offsets 4, 0x14, 0x24, 0x44, 0x54, 0x64, and 0x74 supply or receive address-bearing values. Offset 0x64 is decimal 100. None of these patterns establishes object boundaries or validated pointer types.

### Constant stores and publication

A later loaded word supplies addresses for three stores of 0x3A:

- One byte at four times that word.
- One halfword at eight times that word.
- One word at four times that word plus 0x20.

For the remaining description, **adjusted value** means the earlier quadrupled captured word minus 0x96; **adjusted base** means four times that adjusted value.

At adjusted base plus 0x20, successive word writes carry 0x20, then 0x2F, then a zero-extended byte read from adjusted base plus 4, and finally 0x20 again.

**The publication-base global word is then read, before the absolute word store of 0x20 at address 0x60.** Publication uses that captured global value. The read must not be moved after the absolute store: non-aliasing and unobservable access behavior are not established.

Publication groups then perform four ordered writes:

- A word at a scaled base plus 0x54 receives the fourfold value used for the earlier 0x3A stores.
- A byte at publication base plus 0x19 receives the adjusted base’s low byte.
- A byte at adjusted base plus 0x11 receives the publication base’s low byte.
- A word at publication base plus 0x34 receives the scaled base.

The first group uses eight times the earlier captured word. Subsequent groups use eight times the adjusted value. The repetitions are explicit in the static representation, not evidence of a runtime loop.

Their multiplicity must not be collapsed into a final-state-only operation. The exact count remains **documented_only** here; this contract provides no independently validated event enumeration.

### Final mutation group

For this group, **linked base** means the doubled address-bearing word retained from the final offset-0x74 lookup before the constant stores.

The function captures:

- A word from absolute address 0xA9.
- A word at the fourfold constant-store base plus 0x74.
- A word at linked base plus 0x14.
- A word at adjusted base plus 4.

The absolute-0xA9 read precedes the offset-0x74 read. A byte write to absolute address 0x3A follows those two reads and precedes the other two captures. Its value is the low byte of eight times the adjusted value plus 0x30.

Before assigning absolute byte 0x67, the function writes bytes at linked base plus 0x0D and adjusted base plus 8, 0x0D, and 9, and writes the linked base to its own offset-0x54 word. The byte at adjusted base plus 8 receives 0x6C.

Absolute byte 0x67 then receives the low byte of the previously captured absolute-0xA9 word. **Three subsequent reads of address 0x67 are distinct represented events:**

1. After reading the word at linked base plus 0x44, the first byte read supplies the assignment to absolute address 0x21.
2. After intervening derived mutations, a second byte read supplies a store at adjusted base plus 9.
3. After more mutations and a word read at adjusted base plus 0x54, a third byte read supplies another store at adjusted base plus 9.

The intervening effects are material. Between the first and second reads, they include writes at adjusted base plus 0x10; publication base plus 0x54, 0x74, and 0x44; and linked base plus 1. They also include a word read at adjusted base plus 0x40, whose value is written at adjusted base plus 0x10. Between the second and third reads are a byte write at linked base plus 9 and a word write at adjusted base plus 0x44 using the captured absolute-0xA9 word.

These derived stores may alias address 0x67. Neither later read may be replaced unconditionally by the byte originally assigned there.

The linked-base-plus-1 byte receives a right-shifted value whose count is the adjusted base’s low eight bits. Exact behavior for negative signed operands or counts of at least 32 remains **documented_only**.

The remaining effects restore the captured linked-base-plus-0x14 word to linked base plus 0x54, perform further byte and word stores, and load a new base from linked base plus 4. A halfword at twice that new base receives 0x65. Words at the new base plus 0x64 and 0x74 are captured. Another derived word at offset 0x54 receives decimal 100.

Near the end, the word at linked base plus 0x64 supplies another destination base. Its offset-0x54 word receives the captured new-base-plus-0x64 word, and a word at twice that captured value receives the newly loaded destination base.

The final indirect transfer receives, in order:

1. 0x72.
2. The captured word from the new base plus 0x64.
3. The earlier captured word from linked base plus 0x14.
4. The captured word from the new base plus 0x74.

A return follows only if control comes back.

## Side effects

Writes are incremental. No transaction boundary, rollback, or compensating cleanup is represented.

Aliasing must be considered at byte granularity. Derived bases may coincide, byte stores may overlap word fields, and fixed addresses may overlap derived accesses. This does not mean every alias changes a later value: the initial zero-clear sequence is a specific counterexample.

Access traces and final memory state are distinct. Duplicate stores, overwritten stores, and repeated reads remain represented events. The evidence does not establish volatile semantics, atomicity, barriers, concurrency guarantees, or physical bus transactions.

Ownership is unresolved. No operation is established as allocation, release, retention, or destruction. Returned address-bearing values do not imply valid objects or ownership transfer.

## Dependencies

F-c63cbe7d9cd5 is the only supplied opaque function ID. No identities are assigned to its unresolved callees; this contract does not invent dependency IDs.

| Dependency surface | Established interaction | Unresolved contract |
|---|---|---|
| Entry-derived destination | First indirect call | Identity, ABI, effects, termination |
| Successive derived destinations | Ordered calls with represented argument relationships | Target equivalence, hidden inputs, global mutations |
| Combined-result producers | Results consumed as two 32-bit words | Result ABI, validity, ownership |
| Additional result-state producers | State feeds later transformations and calls | Production and preservation rules |
| Final indirect destination | Four ordered arguments | Target set, argument meanings, return behavior |

No dependency is assumed to preserve globals, leave memory unchanged, or own or release memory.

## Acceptance examples

These are conditional static-review scenarios, not executed tests.

### Narrow-stride boundaries

Under bit-vector arithmetic, relevant returned words of 0 and 0x7F produce narrow-stride bases of 0 and 0x3F8. Their offset-0x14 word-clear addresses are 0x14 and 0x40C.

### Overwritten byte remains an event

If the final high word ends in 0xAB and the accesses complete, shifted payload plus 9 receives 0xAB before receiving zero. Retaining only the final zero loses a represented write.

### Zero extension

A captured byte of 0xFE from wide-stride base plus 5 produces a word value of 0x000000FE at that base plus 0x34, not 0xFFFFFFFE.

### Reload preservation without an alias-induced change

In stable ordinary RAM, the initial clear-and-reload sequence yields zero even if the narrow clear overlaps the wide clear. Both write zero; the offset-0x34 word store is disjoint.

The separate reload must still be represented. An environment in which reads have side effects, or an external actor changes memory, may distinguish it from constant substitution. Such conditions are additional assumptions, not consequences of aliasing alone.

### Publication-base capture

If the publication-base read observes an address before the absolute-0x60 store, publication uses that captured address. A replacement that performs the read afterward does not preserve the established access order.

### Independent reads of 0x67

If the first read observes 0x41 and an intervening derived store changes address 0x67 to 0x42, the later read must observe the then-current byte under ordinary RAM semantics. The absolute-0x21 assignment and later adjusted-base-plus-9 stores need not receive identical values.

### Width and partial completion

A halfword store of 0x003A is not interchangeable with a byte store of 0x3A. If a later access faults, preceding successful writes have no represented rollback.

## Uncertainties

The following remain **documented_only**:

- Application-level intent and reliability of the represented interface boundaries.
- Indirect target identities, ABIs, and additional result-state production.
- Signed-overflow, signed-shift, and oversized-shift semantics.
- Endianness, alignment, mappings, and object boundaries.
- Ownership and dependency memory-management behavior.
- Exact publication repetition count.
- Concrete alias relationships beyond established arithmetic constraints.
- MMIO, external mutation, interrupts, concurrency, and atomicity.
- Final destination set and termination.

[INFERENCE] Repeated field offsets could indicate structured state, and constants could suggest text-related activity. Neither interpretation is an acceptance requirement.

## Evidence

The supplied static representation establishes the indirect-call prefix, field transformations, mixed-width accesses, fixed-address operations, explicit publication repetitions, and final four-argument transfer.

In particular, it establishes the publication-base read before the absolute-0x60 store, three separate post-assignment reads of absolute byte 0x67, and an initial reload whose intervening potentially overlapping store also writes zero.

No dependency implementations, ABI documentation, validated object layouts, memory map, or runtime traces were supplied. No runtime tests have been performed.
