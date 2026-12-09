<!-- Trusted provenance: F-3e3f4d7dd8a8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3e3f4d7dd8a8

## Purpose

F-3e3f4d7dd8a8 accepts one integer input, performs an extensive ordered sequence of indirect dependency invocations, mutates memory through fixed and computed addresses, and ends with an unresolved indirect transfer carrying four argument words.

No application-level purpose is established. In particular, character-like constants do not establish text output, and recurring offsets do not establish an object initializer or collection operation.

This contract distinguishes:

- **Established static evidence:** behavior explicitly represented in the supplied source, without claiming that the representation accurately models every machine-level operation.
- **[INFERENCE]:** consequences requiring an additional execution-model assumption.
- **documented_only:** unresolved matters that cannot support an unconditional executable requirement.

Invocation order, access widths, retained values, and read/write ordering matter independently of final memory contents.

## Interface

### Explicit input and result

The represented interface accepts one signed 32-bit integer and has no explicit return value.

The first indirect invocation receives three represented argument words:

| Position | Value |
|---|---|
| First | Original input |
| Second | Input shifted left by 8 bits |
| Third | Input shifted left by 14 bits |

No input validation, range check, or early return precedes that invocation. Zero input does not bypass it.

There is no established output buffer, length parameter, status result, or ownership-bearing return value. Observable outputs consist of dependency interactions, memory accesses, state mutations, and transfer of control.

### Implicit inputs

Behavior also depends on:

- Incoming control context used to derive the initial target.
- Subsequent indirectly invoked targets.
- Dependency results represented as 32-bit words or 64-bit word pairs.
- Additional machine-result channels with unresolved producers and lifetimes.
- Existing fixed and computed memory contents.
- The final unresolved transfer target.

Splitting a represented 64-bit result into lower and upper 32-bit words establishes a data dependency, not a validated public calling convention.

### Preconditions and layouts

No complete safe-input domain is established. Conditional completion requires every reached target to be callable and every reached memory access to support its represented width and address.

Accesses include absolute low addresses, unvalidated addresses loaded from memory, and addresses formed by scaling dependency results. A nonzero input or valid heap allocation alone does not establish safety.

“Byte,” “halfword,” and “word” mean 8, 16, and 32 bits respectively. Offsets are byte offsets. Recurring offsets include 0x04, 0x05, 0x09, 0x0D, 0x11, 0x14, 0x15, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. These are access locations, not established structure fields.

Object sizes, alignment, endianness, and independence of overlapping locations remain unresolved.

## Behavior

### 1. Ordered indirect interactions

An extensive straight-line sequence of indirect invocations precedes the direct-memory phase. No explicit branch or loop is represented within this sequence.

The initial target is derived from incoming control context plus 0xFFE. Later targets generally use embedded control-related values plus 0xFFE. Their identities are unresolved.

Invocations have zero through four explicitly represented arguments. No shown arguments does not mean no implicit inputs. An unused explicit result does not make an invocation dispensable: its memory effects, machine-result-channel effects, faults, and termination behavior are unknown.

Argument construction includes:

- Original input and newly returned words.
- Lower and upper halves of represented word pairs.
- Retained results reused after intervening invocations.
- Explicit zero words.
- Repeated argument values.
- Masked fields and left or logical right shifts.
- Additional unresolved result-channel values.

Masks select fields of several widths, including 24, 22, 21, 20, 19, 18, 17, 16, 14, 13, 12, and 11 bits. These transformations do not establish a serialization format or common numeric interpretation.

The represented invocation order must not be replaced by a reordered or shortened interaction sequence merely because selected results appear equivalent.

### 2. Width-sensitive arithmetic

Most arithmetic and computed addresses are represented with 32-bit quantities. Operations include scaling by 2, 4, 8, 256, and 2²⁵, fixed-offset addition, and subtraction of decimal 150.

**[INFERENCE]** Under a 32-bit machine-bitvector interpretation:

- Left shifts discard bits beyond bit 31.
- Addition and multiplication retain their low 32 bits.
- Byte and halfword stores retain the low 8 and 16 bits.
- An 8-bit left shift retains only the original low 24 bits.
- Successive left shifts by 28 and 28 produce zero.
- Successive left shifts by 31 and 30 produce zero.
- A word shifted left by 16 has a zero low halfword.

These are conditional arithmetic consequences, not claims about portable signed-language semantics.

Explicitly unsigned right shifts are logical. A late signed-looking right shift uses a count derived from a low byte. Behavior for counts outside 0–31, and the treatment of negative shifted values, are not established.

### 3. Entry into direct mutation

The following descriptive quantities identify data relationships without asserting object types:

| Quantity | Meaning |
|---|---|
| High-shift base | A retained dependency-result word shifted left by 25 |
| Wide base | A different retained result multiplied by 2²⁵ |
| Narrow index | A returned word shifted left by 8, masked to its low 15 bits, then logically shifted right by 6 |
| Index base | Twice the narrow index |
| Retained shifted word | Another earlier result shifted left by 8 |
| Final pair | Lower and upper words from the last invocation before direct mutation |

Under 32-bit bitvector semantics, the narrow index is a multiple of four from 0 through 508; the index base is a multiple of eight from 0 through 1016. This does not validate accesses based on either value.

The opening memory effects preserve this order:

- Store the high-shift base as a word at the final pair’s upper word plus 0x14.
- Store the low byte of that upper word at the high-shift base plus 0x09.
- Store the wide base as a word at 256 times the final pair’s lower word plus 0x54.
- Overwrite the byte at the high-shift base plus 0x09 with the high-shift base’s low byte.

Next, the function clears a word at the wide base plus 0x14, reads a byte at the wide base plus 0x05, clears a word at the index base plus 0x14, and stores the zero-extended byte at the wide base plus 0x34. Only then does it reload the word at the wide base plus 0x14.

Further clears and repeated byte stores follow. Aliasing can make the reloaded word differ from the earlier stored zero; it must not be replaced unconditionally with zero.

An unsigned byte read from absolute address 0x05 subsequently serves as an address base. A byte is also written to absolute address 0x01. These are represented absolute accesses, not established object-relative operations.

### 4. Loaded-address mutations

Words loaded at offsets 0x54, 0x64, and 0x74 become further address bases. The region contains self-address stores, byte truncations of addresses, scaled address calculations, repeated stores, and writes through loaded addresses.

Important ordering and retention properties include:

- A word at the byte-derived base plus 0x54 is read before that same displayed location is overwritten.
- A word read at the wide base plus 0x74 supplies a later write address.
- A word at the index base plus 0x74 appears in two separate reads within one represented operation, supplying destination and value calculations. Their relative evaluation order is unresolved.
- The index base plus 0x14 receives an intermediate shifted value and then a previously captured word, including a repeated write of that captured word.
- Absolute word address 0x54 receives twice a previously loaded value.
- Absolute byte address 0x15 is written.
- A byte-derived address is used for a word read at offset 0x74.
- Separate byte reads from the same displayed offset 0x05 occur across intervening mutations.

The region also affects offsets 0x09, 0x0D, 0x14, 0x15, 0x34, 0x44, and 0x54. It does not establish a linked-list, tree, ownership, or allocation invariant.

Repeated reads must remain distinct where the source represents separate reads. Previously captured values must remain distinct from later reloads.

### 5. Constants and repeated address-based writes

For this region, use these descriptive relationships:

- **Linked word:** the earlier word captured from the byte-derived base plus 0x54.
- **Adjusted value:** four times the linked word, minus decimal 150.
- **Computed base:** four times the adjusted value.
- **Scale word:** the later word obtained through a byte-derived base at offset 0x74.
- **Loaded base:** the word read from a fixed source location immediately before the absolute 0x60 write.

The function writes 0x3A as a byte at four times the scale word, as a halfword at eight times that word, and as a word at four times that word plus 0x20.

At the computed base plus 0x20, the represented word-write sequence is:

**0x20 → 0x2F → zero-extended byte read from computed base plus 0x04 → 0x20.**

The byte read occurs after the 0x2F write and before the byte-derived word write. Aliasing may affect its value.

**The fixed-source word supplying the loaded base is read next, before the word write of 0x20 to absolute address 0x60.** Repeated-write destinations use that captured word, not an assumed reload after the 0x60 write. Neither aliasing nor memory-mapped behavior is excluded.

The following repeated region uses an ordered four-write pattern:

| Pattern position | Effect |
|---|---|
| First | Store four times the scale word at a scaled destination plus 0x54 |
| Second | Store the computed base’s low byte at loaded base plus 0x19 |
| Third | Store the loaded base’s low byte at computed base plus 0x11 |
| Fourth | Store a scaled value at loaded base plus 0x34 |

The first occurrence uses eight times the linked word for both its scaled destination base and its fourth stored value. Later occurrences use eight times the adjusted value instead. Thus, the first occurrence differs in both address and final word value, even if particular inputs make them coincide.

The loaded base and byte values remain captured across this region. Writes that overlap the fixed source do not imply a reload.

The representation contains repeated occurrences, not an explicit runtime loop. **documented_only:** a complete independently validated event count and machine-execution trace are unavailable. This limitation does not justify collapsing repeated stores into final-state assignments.

### 6. Tail reads, mutations, and final transfer

The tail opens with the following access chronology:

| Order | Access |
|---|---|
| First | Read a word at absolute address 0xA9 |
| Second | Read a word at four times the scale word plus 0x74 |
| Third | Write a byte at absolute address 0x3A |
| Fourth | Read a word at twice the scale word plus 0x14 |
| Fifth | Read a word at the computed base plus 0x04 |

The absolute 0x3A write therefore lies **between** the offset-0x74 read and the offset-0x14 and offset-0x04 reads. Its value is a byte-sized expression corresponding, under bitvector truncation, to eight times the adjusted value plus 0x30.

The later reads must observe their locations after this write. The earlier offset-0x74 value remains captured. Moving all these reads before the 0x3A write changes the represented behavior when locations alias or accesses have device effects.

Subsequent mutations include:

- Writing 0x6C as a byte at computed base plus 0x08.
- Writing retained low bytes at computed and loaded-address offsets.
- Writing the low byte of the captured absolute-0xA9 word to absolute address 0x67.
- Reading a computed word at offset 0x44 before assigning absolute byte address 0x21 from absolute byte address 0x67.
- Writing a byte obtained by a signed-looking variable-count right shift.
- Writing different word values successively at loaded base plus 0x54.
- Reading a word at computed base plus 0x40 and later storing that captured word at computed base plus 0x10.
- Reusing the earlier computed-base-plus-0x04 capture in a word store at loaded base plus 0x74.
- Reloading absolute byte address 0x67 for later byte stores rather than assuming it remains equal to its earlier assigned value.

The final portion reads a word at twice the scale word plus 0x04 and uses it as another base. It performs a halfword store of 0x65 at twice that loaded value, reads a word at its offset 0x64, performs further byte and word writes including decimal 100, and reads a word at its offset 0x74. A later word read through twice the scale word supplies another address and the final stored word value.

The unresolved final transfer receives:

| Position | Represented value |
|---|---|
| First | 0x72 |
| Second | Word captured from the final loaded base plus 0x64 |
| Third | Earlier tail word captured at twice the scale word plus 0x14, after the absolute 0x3A write |
| Fourth | Later word captured from the final loaded base plus 0x74 |

A return follows in the representation. Normal return from the transfer is not established.

## Side effects

Direct effects include byte, halfword, and word reads and writes at fixed and computed addresses. Their ordering can affect both future values and future addresses.

Mixed-width accesses may overlap. No disjointness guarantee is established. Consequently:

- A byte write may affect a later overlapping word read.
- A captured word does not change merely because its source location is later overwritten.
- A later reload may differ from an earlier capture.
- Final memory contents do not describe the complete interaction trace.

Endianness-dependent byte effects of halfword and word stores remain conditional on the target memory model.

No explicit allocation, release, reference-count protocol, lock protocol, or ownership transfer is established. Unknown dependencies may mutate globals, allocate or release resources, or invalidate addresses; none is assumed to preserve state or memory lifetime.

No local error result, recovery handler, or rollback path is represented. Invalid addresses, invalid targets, unsupported alignment, arithmetic anomalies, or nonreturning dependencies may prevent completion. No restoration of preceding writes is represented.

Thread safety, reentrancy, atomicity, and inter-thread visibility are **documented_only**.

## Dependencies

Only F-3e3f4d7dd8a8 has a supplied resolved opaque identity. The following are document-local opaque dependency IDs:

| ID | Role |
|---|---|
| F-U001 | Initial indirect target derived from incoming control context |
| F-U002[n] | Subsequent indirect invocation sites in encounter order |
| F-U003 | Final unresolved indirect-transfer target |

Indexed sites need not denote different targets, and different sites need not share behavior.

Complete signatures, clobbered state, implicit arguments, result conventions, memory effects, ownership effects, errors, and termination guarantees are unknown. Observed argument construction and result consumption do not establish complete dependency contracts.

## Acceptance examples

These examples are conditional static requirements, not executed tests.

### Entry and truncation

With zero input and a callable F-U001, the first invocation receives three zero words. Returning solely because the input is zero contradicts the represented entry behavior.

With input 0x01000001 and 32-bit bitvector shifts, the first three words are 0x01000001, 0x00000100, and 0x00004000. Widening the shifts to retain discarded bits is not equivalent.

### Unsigned byte-derived address

If the byte read at absolute address 0x05 is 0xFE, its address-base use is 254, not −2.

### Intermediate writes

An observer of high-shift base plus 0x09 must encounter the upper-result byte before its replacement byte, assuming both stores complete. Observing only the final value is insufficient.

Likewise, the constant-write destination preserves the ordered values 0x20, 0x2F, the intervening byte-derived value, and 0x20.

### Fixed-source capture before 0x60

Suppose the fixed-source read returns address word P, and the subsequent absolute-0x60 write changes that source through an environment-specific alias.

Repeated writes still use captured P. Reloading the source after writing 0x60 and using the replacement value is not equivalent. This example is conditional; the alias is not asserted to exist.

### Tail write between reads

Suppose the absolute-0x3A byte write overlaps a later offset-0x14 or offset-0x04 word-read location. Those reads occur after the byte write and obtain values according to the memory model then in effect.

The preceding offset-0x74 read remains a pre-write capture. Hoisting all three computed reads ahead of the byte write fails this ordering requirement.

### Final transfer

If all preceding operations complete, F-U003 receives 0x72 followed by the three specified captured words in order. No success code, returned object, or normal-return guarantee follows.

## Uncertainties

The following remain **documented_only**:

- Application purpose and meaningful input domain.
- Accuracy of the represented function boundary and control flow.
- Dependency identities, calling conventions, and complete effects.
- Producers and lifetimes of additional result channels.
- Target address semantics, alignment, endianness, and low-address accessibility.
- Signed overflow, negative right shifts, and out-of-range shift counts.
- Alias relationships, device-memory effects, and external mutation.
- Complete independently validated invocation and repeated-write traces.
- Object layouts, ownership, resource lifetime, and concurrency guarantees.
- Whether the final transfer returns.

These unknowns do not erase the established fixed-source-read-before-0x60-write order or the tail’s read/read/write/read/read chronology.

## Evidence

This contract is based solely on static examination of the supplied source and dependency map. The prior draft, reviewer feedback, and source comments are not independent proof of behavior.

The supplied source places the fixed-source capture before the absolute-0x60 word write. It also places the absolute-0x3A byte write after the absolute-0xA9 and computed offset-0x74 reads, but before the computed offset-0x14 and offset-0x04 reads. Those placements establish the ordering requirements above.

Arithmetic consequences requiring a machine-bitvector model are explicitly conditional. No implementation access, tool inspection, runtime execution, or runtime tests have been performed.
