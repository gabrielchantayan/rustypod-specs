<!-- Trusted provenance: F-a75c7cdf44a0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a75c7cdf44a0

## Purpose

F-a75c7cdf44a0 performs an ordered sequence of indirect dependency interactions and computed-address memory accesses, assigns a distinguished global, and reaches a terminal control-transfer mechanism. No ordinary return is represented.

An application-level purpose is not established. The supplied material does not justify calling this initialization, reset, decoding, device control, or array processing. Names attached to storage and comments about omitted material do not establish behavior.

This contract distinguishes three evidence levels:

- **Established static evidence:** explicit value relationships, access widths, argument positions, and ordering in the supplied representation.
- **Inferred intent:** descriptive groupings used here to explain those relationships, without attributing an application algorithm.
- **documented_only:** unresolved execution semantics or external contracts.

Every later effect is conditional on execution reaching it. In particular, the representation does not prove that all dependencies return, all computed addresses are usable, or execution can continue through the unresolved arithmetic boundary.

## Interface

### Explicit inputs

The represented interface has four 32-bit argument positions.

| Position | Established role |
|---|---|
| First | Signed integer used for the initial byte destination and the opening dependency’s arguments. |
| Second | No explicit use shown. |
| Third | No explicit use shown. |
| Fourth | Signed integer used for later addresses, arguments, and a retained value from which late byte payloads are selected. |

The second and third positions have no established direct effect. This does not prove that they are irrelevant to an underlying calling convention or implicit dependency interface.

Two additional entry values are required by the representation: an eight-bit payload and a control-transfer value. Their provision is **documented_only**.

### Dependency-provided values

The represented path uses ordinary 32-bit dependency results, one explicitly unsigned 32-bit result, and one 64-bit result. Additional outputs supply:

- A pointer-like value used for three distinct address relationships.
- A separate 32-bit word retained for addressing and later argument pairs.
- Seven other 32-bit values forwarded individually.

These origins are distinct. No equality, shared ownership, or interchangeability is established.

### Outputs and completion

There is no ordinary returned value, status code, success flag, or local error-reporting interface.

The terminal interaction is represented through F-D002, followed by invocation of the destination it supplies through F-D003. The terminal sequence is marked non-returning; its external outcome is **documented_only**. Termination, exception dispatch, and ordinary application dispatch are not interchangeable interpretations.

### Storage preconditions

Each reached access requires live, mapped storage with the relevant permissions and whatever alignment the execution environment requires. The represented function does not check these conditions.

Accesses use byte-address relationships, not a demonstrated object layout. No buffer length, array extent, structure definition, allocation size, or ownership transfer is established.

## Behavior

### Arithmetic boundaries

Most scalar arithmetic is represented at 32-bit width. Access width remains independent of arithmetic width: a byte write stores eight bits even when its address comes from a 32-bit calculation.

For the explicitly unsigned result, scaling discards bits above bit 31. Byte selection then retains the specified eight-bit pattern.

Other calculations use signed multiplication or signed left shifts. Scale factors in this contract express the represented mathematical relationship; they do not establish universal wraparound semantics. Negative shift operands, signed overflow, integer-to-address conversion, and overflowing address additions require execution semantics not supplied here.

One calculation is especially unresolved: a signed 32-bit result is scaled by four and then right-shifted by 32 positions. No concrete result is established. A zero result, sign propagation, a masked shift count, and a widened calculation must not be treated as equivalent.

The represented path contains no local validation branch, loop, retry, recovery, or rollback protocol.

### Payload selection and retention

Five byte-payload classes explain the direct writes without assuming that their destinations belong to one object.

| Payload class | Established selection |
|---|---|
| Entry payload | The implicit eight-bit entry value. |
| Address-derived payload | The low eight bits of that occurrence’s computed byte destination. |
| Retained payload | The low eight bits of eight times the unsigned dependency result. |
| Field payload | Original bits 19–26 of the unsigned dependency result. |
| Reduced payload | Original bits 29–31 of a fourth-argument-derived 32-bit word, subject to its arithmetic qualifications. |

The retained payload is a multiple of eight between 0 and 248. Only the unsigned result’s lowest five bits affect it.

The field payload ranges from 0 to 255. Original bits 27 and 28 do not survive into the stored byte, even though a wider intermediate selection includes them.

The fourth-derived word represents the fourth argument multiplied by 32768. It is retained across intervening dependency interactions and later used for addressing. After the consumer associated with that word’s byte-write boundary, the representation captures its most significant byte using an unsigned interpretation. The reduced payload is the upper three bits of that captured byte.

Consequently, the reduced payload is in the range 0–7 wherever that value relationship is meaningful. This does not establish that every value in the range is reachable under any particular signed-arithmetic model.

Later writes preserve this three-bit selection. At the second halfword boundary, the representation replaces the retained full byte with its reduced value. Subsequent writes use that already-reduced value; they do not apply another reduction that would force it to zero.

### Opening effects

The first observable direct access is an eight-bit write of the entry payload to the address representing twice the first argument. It precedes every dependency invocation.

The opening F-D001 interaction selects its destination using the implicit entry control-transfer value plus 4094. Its two displayed arguments are equal and each represents the first argument scaled by 4096.

Five subsequent byte-write occurrences use the entry payload at destinations representing eight times their respective ordinary dependency results. Each has a following consumer displaying that result scaled by 16384 in two equal positions.

After these five occurrences, a distinct byte write uses the same destination scale but stores the address-derived payload. Its consumer displays the result scaled by 16384 twice, followed by the byte destination as a third argument.

Intervening dependency-only interactions are part of the represented execution. The absence of a direct access between two boundaries does not permit those interactions to be removed or reordered.

### Retained-payload region

The unsigned dependency result establishes the retained payload and its first destination. The remaining writes in this region reuse that payload rather than deriving replacement data from each new address-producing result.

The following table gives the address relationships and associated displayed consumer values. “Fresh result” means a separate ordinary result for each occurrence.

| Destination origin | Destination relationship | Associated consumer |
|---|---:|---|
| Unsigned result | Scaled by 16 | Two equal values, each scaled by 32768 |
| Fourth argument | Scaled by 65536 | Two equal values, each scaled by 134217728 |
| Three fresh results | Each scaled by 8192 | Two equal values, each scaled by 16777216 |
| Fourth-derived word | Scaled by 4096 | Two equal values, each scaled by 8388608 |
| Fresh result at the first halfword boundary | Scaled by 8192 | Scaled base followed by the loaded halfword |
| Six fresh results after the global assignment | Each scaled by eight | First five: paired values scaled by 16384; sixth: paired values scaled by four |

These rows occur in the order shown. Only the unsigned-result row establishes unsigned 32-bit truncation for both destination and consumer scaling.

At the first halfword boundary, the read address represents the same fresh result scaled by 4096, plus 56 bytes. The retained-payload byte write precedes the sixteen-bit read, which precedes the consumer invocation. No dependency invocation intervenes between that write and read. The consumer’s first displayed argument is the scaled base, not the byte destination; its second is the loaded halfword.

After this boundary and before the six later retained-payload writes, the distinguished global is assigned the retained payload. The assignment precedes an F-D001 interaction displaying two zero arguments. The global’s width and meaning are not established.

After the six later retained-payload writes, a separate fresh-result destination scaled by eight receives the field payload. Its consumer displays two equal values representing four times that result.

### Reduced-payload region

Reduced-payload writes follow the field-payload region. Most destinations represent eight times a fresh ordinary result. Three use exceptional origins:

| Origin | Byte destination | Following displayed argument relationship |
|---|---|---|
| Unresolved shift-by-32 result | Twice that result | Two equal values, each scaled by 4096 |
| Pointer-like additional output | Its represented integer address scaled by 256 | Two equal values, each scaled by 524288 |
| Separately retained additional-output word | Scaled by 2048 | Two equal values, each scaled by 4194304 |

No concrete address or arguments are established for the shift-dependent occurrence.

The ordinary fresh-result writes have the following ordering around these exceptional boundaries:

- One precedes the unresolved arithmetic boundary.
- One follows the 64-bit-result interaction and precedes the pointer-derived write.
- Six lie between the pointer-derived write and the separately retained-word write.
- Four follow the retained-word write, with the fourth adjoining the second halfword read.
- One lies between that read boundary and the byte-and-word boundary.
- One belongs to the byte-and-word boundary.
- Four follow the word write before the terminal dependency-only suffix.

For the first two ordinary occurrences, the associated consumer displays paired values scaled by 16384. Among the six following the pointer-derived write, five have that paired relationship and one has no displayed arguments. Of the four following the retained-word write, the first three have the paired relationship; the fourth consumes the second halfword read.

The standalone write between the second read boundary and the byte-and-word boundary has no displayed arguments on its following invocation. Of the final four ordinary occurrences, the first, second, and fourth have the paired relationship; the third does not.

These are separate observable occurrences, not evidence of a loop, contiguous storage, or a common dependency identity.

### Reads and the word-write boundary

The pointer-like additional output has three address uses: the scaled byte destination described above, the second halfword-read address, and the eventual word destination.

At the second read boundary, a fresh-result byte destination scaled by eight receives the reduced payload. A sixteen-bit read then uses the pointer-like value’s represented integer address scaled by 128, plus 32 bytes. Its consumer has the loaded halfword as its sole displayed argument. No dependency invocation intervenes between the byte write and read.

Both halfword reads obtain the contents present at their respective occurrences. The representation does not promise entry-state contents or preservation across previous dependencies. Extension of either halfword into its displayed argument position is **documented_only**.

At the byte-and-word boundary, one fresh result supplies two relationships:

- A byte destination representing eight times the result.
- A 32-bit word payload representing four times the result.

The reduced-payload byte write precedes the thirty-two-bit write to the pointer-like destination. No dependency invocation intervenes. The following consumer displays the word payload in three equal positions.

The word payload is retained for a later mixed-argument interaction. It is distinct from the separately retained additional-output word.

### Dependency-visible relationships

F-D001 identifies a family of indirect interactions, not a proven single shared function.

Beyond the boundary consumers described above, the representation includes unchanged result forwarding, ordinary results scaled by four, one result scaled by two, immediate forwarding of one interaction’s result to another, and individual forwarding of seven additional outputs. Equal displayed arguments are established where shown; complete dependency interfaces are not.

Four distinct interactions after the separately retained-word byte destination and before the second halfword read display four times an ordinary result first and the retained additional-output word second. A later mixed interaction instead pairs four times a fresh result with the retained word-write payload.

After the unresolved arithmetic boundary, a dependency supplies a represented 64-bit result. Its consumer receives the low 32-bit word first and the high 32-bit word second. This specifies word positions, not memory byte order. After the word-write boundary, another ordinary result is forwarded unchanged into two equal argument positions.

An invocation with no displayed arguments is not proven to have a zero-argument interface. No dependency is assumed to preserve globals, accessible memory, hidden state, or allocation lifetimes.

## Side effects

If every represented access is reached, the direct access inventory comprises 42 eight-bit writes, two sixteen-bit reads, one thirty-two-bit write, and one distinguished global assignment of unresolved width.

Writes are ordered and nontransactional. A completed write establishes the value written at that occurrence, not a durable final value. Later dependencies may overwrite, unmap, or invalidate the destination.

Computed destinations may alias one another, the distinguished global, or storage used by dependencies. No separation guarantee is established. The byte-before-read and byte-before-word ordering remains relevant when addresses overlap.

No local null, bounds, permission, or alignment checks are represented. Zero-derived addresses receive no special treatment. Access widths establish neither atomicity nor synchronization.

If a dependency fails to return or a subsequent operation faults, no rollback of preceding writes is represented. Fault delivery and any continuation are **documented_only**.

No direct allocation or release is shown. Unknown dependencies remain free to allocate or release memory under contracts unavailable here. Retention of a pointer-like value establishes a data relationship, not continued referent validity.

Purity, idempotence, reentrancy, thread safety, and safe concurrent use are not established.

## Dependencies

All dependency IDs are opaque, document-local references.

| ID | Established role | Unresolved aspects |
|---|---|---|
| F-D001 | Ordered indirect interactions with varying arguments, results, and additional outputs | Individual identities, complete interfaces, side effects, ownership, preservation, failure behavior, and return guarantees |
| F-D002 | Terminal mechanism represented as supplying a transfer destination, with displayed operands including zero and a fixed site token | Actual instruction behavior, exception handling, destination selection, and external outcome |
| F-D003 | Invocation of the destination supplied by F-D002 | Identity, complete interface, effects, and continuation |

Except for the entry-derived selection, F-D001 destinations use fixed site-derived selections in the supplied representation. This does not establish application-level identities or make separate occurrences interchangeable.

## Acceptance examples

These examples are conditional static deductions, not executed tests. Each assumes that the relevant boundary is reached and its arithmetic, storage, and dependency destination are usable.

### Opening order

For first argument 9 and entry payload 165, the initial write places byte pattern 165 at address 18. The opening consumer receives 36864 in both displayed positions.

Calling that consumer before the write violates the established order.

### Address-derived data

For ordinary result 35 at the address-derived occurrence, the byte destination is 280 and the stored pattern is 24. The consumer receives 573440, 573440, and 280.

Substituting the entry payload changes the behavior unless its pattern happens to equal 24.

### Retention and unsigned truncation

Unsigned result 35 selects retained payload 24, first destination 560, and paired arguments 1146880. A later retained-payload occurrence with fresh result 2 and destination scale 8192 writes the same payload 24 at address 16384.

Unsigned result 4294967295 instead selects payload 248. Its first destination is 4294967280 and its paired arguments are 4294934528 under the established unsigned 32-bit scaling. Accessibility of those addresses is not implied.

### Field isolation

Unsigned result 524288 selects field payload 1. Adding original bit 27 leaves that stored byte unchanged. Clearing original bit 19 makes it zero when no other selected bits are set.

Including bit 27 in the stored byte violates the eight-bit field selection.

### Read boundaries

At the first halfword boundary, fresh result 1 requires the byte write at address 8192 before the halfword read at address 4152. The consumer receives base 4096 first and the read value second.

At the second boundary, pointer-like integer address 64 gives halfword-read address 8224. The preceding reduced-payload byte write must occur before that read, even if the addresses do not overlap.

Neither example guarantees contents unaffected by earlier dependencies.

### Reduced-payload persistence

A captured most significant byte of 224 selects reduced payload 7. Reached reduced-payload writes after the second halfword boundary still write 7, not zero.

This example does not resolve the signed calculations producing the captured byte.

### Wide results and aliasing

A 64-bit result with low word 5 and high word 9 is consumed as 5 followed by 9.

At the byte-and-word boundary, fresh result 2 gives byte destination 16 and word payload 8. If the pointer-like destination is also 16, the byte write occurs first and the word write second. Individual resulting bytes depend on target byte order. Stopping before the word write does not roll back the byte write.

No concrete shift-dependent destination is accepted without additional arithmetic evidence.

## Uncertainties

The following remain **documented_only**:

- Application purpose and the global’s meaning, width, and lifetime.
- Fidelity and completeness of the supplied representation.
- Calling convention, implicit entry requirements, and hidden arguments.
- Signed overflow, signed shifts, address conversion, and address overflow.
- The shift-by-32 result and executable continuation through that boundary.
- Dependency identities, side effects, ownership, failures, and preservation.
- Machine-level interpretation and preservation of additional outputs.
- Halfword extension, memory byte order, alignment, atomicity, and fault handling.
- Storage mappings and referent validity at every later access.
- Terminal handling and whole-path executability.

Static retention does not supply an unknown dependency’s preservation or lifetime guarantee.

## Evidence

Established claims derive from the supplied representation’s explicit access widths, arithmetic types, byte selections, argument positions, retained value origins, and relative ordering.

Payload classes and named boundaries are explanatory organization, not inferred application structures. Repeated interaction patterns do not establish an array, loop, shared object, or shared callee.

The prior draft, reviewer feedback, comments, and symbolic storage names are not independent behavioral evidence. An annotation about removed material establishes no contract for that material.

No runtime tests, executable inspection, smoke runs, or observed outputs have been performed. All acceptance examples are conditional calculations from static evidence.
