<!-- Trusted provenance: F-f6a9a207bfa6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f6a9a207bfa6

## Purpose

F-f6a9a207bfa6 performs a long, ordered sequence of indirect dependency interactions, transforms returned words and bit fields, mutates computed and absolute memory locations, and finishes with an unresolved indirect transfer.

No application-level purpose is established. The numeric constants and repeated offsets do not justify classifying the function as a formatter, initializer, serializer, parser, or constructor.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, argument relationships, and ordering.
- **Inferred intent:** interpretations not strong enough to impose acceptance requirements.
- **documented_only:** behavior requiring unavailable dependency implementations, declarations, execution-environment information, or runtime evidence.

All behavioral requirements are conditional on the supplied representation faithfully describing execution and on the relevant operations completing.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | Passed unchanged to the first indirect dependency. |
| Second argument | 32 bits | No explicit subsequent use. |
| Third argument | 32 bits | No explicit subsequent use. |
| Fourth argument | Signed 32 bits | Shifted left by 15; the retained intermediate is later shifted left by 9 and passed to a dependency. |

The absence of explicit uses of the second and third arguments does not prove machine-level independence: several dependency register interfaces are incompletely represented.

### Implicit inputs

Execution additionally depends on entry control state, constructed call destinations, primary and secondary dependency results, existing memory contents, absolute-global storage, and the unresolved final destination.

The four explicit arguments therefore do not constitute a complete independently executable interface.

### Outputs and completion

There is no represented explicit return value. Outputs comprise dependency interactions and memory effects.

A return follows the final indirect interaction in the representation. Return to the original caller remains **documented_only**, because the final destination and all preceding dependencies must return normally.

No success flag, error code, length, validation result, or exception translation is established.

### Preconditions

Every reached dependency destination must be executable under the actual calling convention. Every reached memory access must have sufficient readable or writable storage, with permitted alignment and address-space properties. Dependency results used as addresses must be usable.

Arithmetic and shifts must have suitable execution-environment semantics. These conditions are not visibly checked.

## Behavior

### Overall ordering

The enclosing body contains an indirect-call region, a direct-memory region, and a final unresolved transfer. No explicit input-dependent branch, enclosing loop, or early error return is represented.

Separate represented statements establish ordering. Within a single assignment, the relative evaluation order of independent destination and value expressions is not necessarily established. This distinction matters for the offset-116 accesses described below.

Dependency interactions with no explicit arguments remain interactions. Their apparent lack of a consumed primary result does not establish purity or dispensability.

### Dependency arguments and result widths

The first interaction receives the first argument unchanged. Several further interactions precede consumption of the transformed fourth argument.

Under a 32-bit bit-vector interpretation, the fourth argument’s successive left shifts retain its original low eight bits in positions 24–31. This is conditional, not an unconditional signed-arithmetic guarantee.

Subsequent interactions use combinations of:

- A primary result shifted left by 8.
- Separate lower and upper 32-bit words of a represented 64-bit result.
- Unmodified upper words and shifted lower words.
- Masked fields shifted into higher positions.
- Explicit zero argument positions.
- Identical retained values in multiple positions.
- Secondary result words not recoverable from the represented primary return.

Some transformations consume results retained across multiple intervening calls. A later call does not implicitly refresh those retained values.

A 64-bit carrier may describe a register pair rather than a language-level return type. Extraction by 32, 34, 36, or 44 bits must preserve the represented numerical bit selection; host memory byte order is not a substitute.

The represented masks select fields ranging from individual bits through 24-bit fields. Mask placement is significant: masking before shifting cannot generally be exchanged with masking afterward.

### Arithmetic and memory widths

The direct-memory region distinguishes 8-bit, 16-bit, and 32-bit accesses. Unsigned byte loads widened to words produce values from 0 through 255. Narrow stores retain the low eight or sixteen bits, as applicable.

Address calculations include factors of 2, 4, 8, 256, and 33,554,432, and subtraction by 150. They are not established array indexing operations.

Many intermediates are represented as signed 32-bit values. Overflow, signed left shifts, address wrapping, and conversions between integers and addresses are **documented_only**. A replacement must not silently substitute widened or checked arithmetic.

A late signed right shift uses a count selected from the low byte of a retained address-like word. Counts of 32 or greater and negative operands require environment-specific interpretation; the enclosing body does not validate the count.

### Access layout

These offsets describe accesses, not a validated object layout:

| Offset | Represented accesses |
|---:|---|
| 1 | Byte stores |
| 4 | Word loads; elsewhere, an unsigned byte load |
| 5 | Unsigned byte loads |
| 8, 9, 13 | Byte stores |
| 16 | Byte and word stores |
| 17, 21, 25 | Byte stores |
| 20 | Word loads and stores |
| 32, 36, 52 | Word stores |
| 64 | Word load |
| 68, 84 | Word loads and stores |
| 100 | Word loads |
| 116 | Word loads and stores |

Different base expressions may designate the same storage. No object bounds, ownership, field types, or non-aliasing guarantees follow from this table.

### Initial dependent-memory updates

For this region, the **shifted base** is the retained dependency result multiplied by 33,554,432. The **index base** is twice a retained extracted field. These names describe value roles, not object identities.

The final paired dependency result supplies both address and data components. Initial updates include:

- A word store at offset 20 from its upper word.
- Two byte stores at offset 9 from another derived base, separated by a word store through a lower-word-derived address.
- A clear at shifted-base offset 20.
- An unsigned byte read at shifted-base offset 5, subsequently widened into offset 52.
- Repeated clears at index-base offset 20.
- A read of shifted-base offset 20 after preceding mutations, with the result retained and subsequently used as an address.

Under 32-bit bit-vector semantics, the second offset-9 byte store writes zero because its source was formed by a 25-bit left shift. The first store remains a separate represented effect.

The offset-20 read must not be assumed to return zero solely because of the earlier clear: intervening accesses may alias it.

### Absolute address 5 and the first low-address publication

The function reads the global at absolute address **5**, converts its represented value to an unsigned 32-bit word, and retains that result as a base. The supplied material does not independently declare this global’s storage width; the conversion does not establish a 32-bit memory read.

This read occurs **before** the byte write at absolute address **1**, which publishes the low byte of the index base.

The retained address-5 result then participates in computed accesses: a byte store at offset 21, followed later by a word read at offset 84 and a word overwrite at that same offset. The word read supplies the **retained root** used throughout subsequent updates. It precedes the overwrite.

Changes to absolute address 5 after its read do not change the retained base value. Aliasing writes before the offset-84 read can, however, affect the retained root.

### Offset-116 accesses: separate bases and evaluation boundaries

The relevant accesses are not a same-field read/store/read sequence.

First, a word is loaded from **shifted-base offset 116**. Through that loaded value, the function writes a shifted word at offset 84.

A subsequent assignment contains **two word reads from index-base offset 116**. One supplies the destination base for an offset-84 store; the other supplies the stored word. Both belong to the evaluation of that assignment and precede its resulting store. Their relative evaluation order is not established by the supplied expression.

Thus:

- The earlier shifted-base read and its dependent store belong to a different statement.
- The later two reads use the index-base expression.
- The later assignment’s store is not positioned between its two reads.
- Distinct base expressions do not prove distinct physical storage. The earlier store may affect the later field if addresses overlap.

Further offset-116 reads occur later after intervening updates and must be evaluated against the memory state then reached.

### Absolute writes during dependent updates

After repeated self-referential stores involving the retained root and the first offset-116-derived base, the function writes a shifted dependency-derived word at index-base offset 20.

It then writes **twice the retained root as a 32-bit value at absolute address 84**. Afterward, it overwrites index-base offset 20 with the retained root twice. If the computed field overlaps address 84, those later writes can replace the absolute write.

Next, two byte stores at index-base offset 21 publish the low byte of four times the retained root. These precede a byte write at absolute address **21** publishing the low byte of the index base. The absolute write may overlap the preceding computed stores; it is not interchangeable with them.

Subsequent dependent updates follow word and byte references through offsets 4, 5, 68, 84, 100, and 116. They include self-address word stores, repeated byte reads, and low-byte publication of loaded address-like values. A retained result is not implicitly reloaded after later mutations.

### Constants and stored-base capture

A byte-derived offset-116 reference eventually supplies another retained address-like word. Its scaled forms receive numeric **58** through an 8-bit store at four times that word, a 16-bit store at eight times that word, and a 32-bit store at offset 32 from its four-times-scaled value.

A separate computed offset-32 word destination receives, in order:

1. Numeric 32.
2. Numeric 47.
3. A zero-extended byte read from offset 4 of that computed base.
4. Numeric 32 again.

The intervening byte read observes the state after both earlier word stores, including any overlap.

The function next reads a **32-bit stored-base global**, retaining its value for the publication and final regions. This capture occurs **before the 32-bit write of numeric 32 at absolute address 96**.

If address 96 overlaps that global, the write does not retroactively alter the retained stored base. Later computed accesses through that base can nevertheless overlap either location.

### Repeated publication region

The **adjusted root** is four times the retained root minus 150. The **publication base** is four times the adjusted root.

An initial publication group stores a derived word at offset 84 from eight times the retained root, then publishes:

- The low byte of the publication base at stored-base offset 25.
- The low byte of the stored base at publication-base offset 17.
- Eight times the retained root at stored-base offset 52.

The following repeated groups use eight times the **adjusted root**, rather than eight times the original retained root, for their offset-84 destination and final offset-52 value. Within each complete repeated group, the word store precedes the two byte stores, which precede the final word store.

The repeated groups reuse retained values; they do not establish collection traversal. Their separate stores and cross-destination ordering must not be reduced to final contents without additional equivalence evidence.

### Final absolute-global reads and publications

After the repeated region, the function reads **32 bits at absolute address 169** and retains that word.

It then reads a word through an offset-116 reference derived from the earlier byte-based chain, before writing one byte at absolute address **58**. The byte value is the low eight bits of eight times the adjusted root plus 48.

Further retained inputs are captured from a derived base’s offset 20 and publication-base offset 4. Computed byte updates and a self-address word store follow.

The function then writes the **low byte of the retained address-169 word at absolute address 103**. A computed offset-68 word read occurs next. Only afterward does it read the byte at address 103 and write that byte at absolute address **33**.

This is a fresh address-103 read, not an unconditional reuse of the retained address-169 byte. The intervening offset-68 read is not a write, but the write to address 33 itself may overlap address 103 under unusual memory mappings.

Later, each of two byte stores at publication-base offset 9 obtains its value through a new read of absolute address **103**:

- The first occurs after computed byte and word stores involving offsets 1, 16, 68, 84, and 116.
- The second occurs after further computed stores and a publication-base offset-84 read.

Those intervening computed stores can alias address 103. Consequently, the three publications sourced from address 103 need not all carry the byte originally written there.

In contrast, the original **32-bit value read at address 169 remains retained** and is later stored as a word at publication-base offset 68. It is not reloaded from address 169 or reconstructed from address 103.

### Final mutations and transfer

The final region also includes a byte store of numeric 108 at publication-base offset 8; low-byte stores at offsets 9, 13, and 17; and a byte store followed later by a word store at publication-base offset 16.

The latter word store uses a word read from publication-base offset 64. A previously retained publication-base offset-4 word is written at stored-base offset 116.

Near completion:

- A word loaded through offset 4 supplies a doubled destination for a 16-bit store of numeric **101**.
- A subsequently reached offset-84 word destination receives numeric **100**.
- Offset-100 and offset-116 reads capture further address-like words.
- A dependent offset-84 word store precedes a final word store through twice another loaded address.

The unresolved final interaction receives four explicit 32-bit words: **114**, the recently captured address-like word used in the final doubled-address calculation, the earlier retained offset-20 word, and the final retained offset-116 word.

No application-level meaning or target identity is established.

## Side effects

All dependencies may read or modify memory, change globals, allocate or release resources, fail, or not return. None is known to preserve globals.

Direct effects include overlapping mixed-width stores, absolute-global updates, dependent reads, and repeated publication. Ordering matters even where the final contents would be unchanged.

No allocation or release is directly identified. This does not establish ownership or lifetime properties for dependency results or referenced storage. Borrowing, transfer, retention, and invalidation remain **documented_only**.

No atomicity, transactionality, rollback, thread safety, or reentrancy is promised. If a dependency or memory access prevents completion, earlier effects may remain. No represented mechanism reports or translates such failures.

## Dependencies

These opaque documentary IDs identify interaction roles, not verified target identities:

| Opaque ID | Role |
|---|---|
| F-unresolved-entry | First indirect destination, derived from entry control state; receives the first argument. |
| F-unresolved-chain | Ordered family of subsequent indirect call sites with varying argument and result shapes. |
| F-unresolved-final | Final unresolved interaction with four explicit words. |

The chain designation does not mean its sites resolve to one function or interchangeable helpers. Embedded anchors and the recurring displacement establish represented destination construction, not verified function boundaries, signatures, purity, or ownership.

## Acceptance examples

These examples are conditional consequences, not executed tests.

### Argument fidelity and bit placement

If the first argument is 0x89ABCDEF, the first reached dependency receives that same 32-bit pattern.

Under 32-bit bit-vector shifts, fourth arguments 0x00000001 and 0x00000101 both contribute 0x01000000 at the identified later argument position. This does not establish whole-invocation equivalence.

### Paired words and byte widening

A paired result with lower word 0x12345678 and upper word 0x9ABCDEF0 supplies 0x34567800 and 0x9ABCDEF0 where the subsequent interaction requires the lower word shifted left by 8 and the unchanged upper word.

An unsigned offset-5 byte of 0xE2 widens to word value 226, not a sign-extended negative value.

### Offset-116 evaluation

If the first shifted-base offset-116 read yields address 0x2000, its dependent word store targets 0x2054.

The subsequent assignment’s two index-base offset-116 reads both precede that assignment’s store. Acceptance must not require a store between those two reads or impose their relative evaluation order. If both obtain 0x3000, that assignment stores word value 0x3000 at address 0x3054.

### Retained globals versus fresh reads

If the address-169 word is 0x11223344, the initial address-103 byte write publishes 0x44. If a later computed store changes address 103 to 0xA7 before a subsequent publication reads it, that publication uses 0xA7. The later word store using the retained address-169 value still uses 0x11223344.

Likewise, a stored-base global captured before the address-96 write remains the captured value even if that write overlaps its storage.

### Ordered overwrites and completion

An access-sensitive observer of the identified offset-32 destination must retain the sequence 32, 47, widened byte, 32. Matching only the final value is insufficient.

If all operations complete and F-unresolved-final returns normally, the represented enclosing function returns without an explicit result. A non-returning final destination does not imply enclosing completion.

## Uncertainties

The following remain **documented_only**:

- Application purpose.
- Dependency identities, calling conventions, secondary results, and effects.
- Implicit uses of otherwise unused arguments.
- Address-5 global storage width.
- Memory mapping, alignment, endianness, and aliasing relationships.
- Signed overflow, shifts, address conversion, and wrapping semantics.
- Architectural observability of repeated accesses.
- Ownership and resource lifetimes.
- Actual normal-return behavior and fidelity to an executable implementation.

Unknown mapping does **not** make represented absolute-global operations or their statement ordering unknown. Similarly, unspecified evaluation order within the two-read assignment does not erase the established ordering between surrounding statements.

Possible initialization or output-generation intent is inference only.

## Evidence

The evidence is the supplied static representation of F-f6a9a207bfa6. The prior draft, comments, and reviewer feedback are not independent proof.

The representation establishes the four-word entry shape, ordered indirect interactions, bit-field transformations, mixed-width accesses, the separate offset-116 statement boundaries, absolute-global operations, retained-versus-refreshed values, repeated publications, and final unresolved interaction.

Dependency implementations, complete global declarations, a verified memory map, and execution traces were not supplied.

No runtime tests have been performed.
