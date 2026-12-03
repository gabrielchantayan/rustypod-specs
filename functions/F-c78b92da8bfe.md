<!-- Trusted provenance: F-c78b92da8bfe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c78b92da8bfe

## Purpose

F-c78b92da8bfe distributes byte-sized information to dependency-derived destinations, forwards two 16-bit memory observations, assigns a retained payload to a global object, and updates 32-bit storage through a dependency-supplied pointer.

Its observable behavior includes the intervening dependency interactions, not merely the resulting memory contents. The available evidence does not establish a contiguous output record, an application protocol, a reset operation, or transactional completion.

This contract distinguishes:

- **Established static evidence:** access widths, information provenance, and ordering represented in the supplied body, conditional on execution reaching each event.
- **Conditional deductions:** numerical consequences requiring the arithmetic and storage assumptions stated below.
- **[INFERENCE] Inferred intent:** possible application meaning, not an acceptance requirement.
- **documented_only:** behavior not resolved by the available evidence.

No runtime tests have been performed.

## Interface

### Entry information

The represented interface has no formal parameters and no value-bearing return. It nevertheless consumes incoming execution state:

| Information | Represented width | Use |
|---|---:|---|
| Control information | Signed 32 bits | Resolves the first indirect dependency target |
| Data information | Signed 32 bits | Determines selected addresses, dependency arguments, and the final payload |
| Initial payload | Eight bits | Supplies the first five byte writes |

The absence of formal parameters does not make arbitrary entry state valid. Entry-state preparation and the actual calling convention are **documented_only**.

Dependency results include signed 32-bit quantities, an unsigned 32-bit word, opaque 32-bit information, a 64-bit result, and a pointer to signed 32-bit storage. Some information is supplied through secondary result channels rather than principal returns. Their delivery conventions are **documented_only**.

There is no established returned status, error object, completed-access count, allocation, or successful-completion indication.

### Storage and ownership requirements

Every reached memory access requires suitable permissions, lifetime, mapping, and alignment for its width. Every indirect invocation requires a valid executable target and compatible calling convention. No explicit validation is represented.

The dependency-supplied pointer has two distinct roles:

- Its original pointer value identifies the destination of the 32-bit update.
- Its conversion to a signed 32-bit numerical value contributes to one byte destination and the second observation address.

The wider-write destination must not be reconstructed from the numerical conversion. That equivalence requires an additional pointer-conversion guarantee.

No direct allocation or release is represented. Neither ownership acquisition nor ownership transfer is established. Dependencies must not be assumed to preserve globals, memory contents, mappings, pointer validity, or ownership.

## Behavior

### Observable footprint and organization

The represented direct footprint comprises:

| Distribution group | Eight-bit write sites | Payload origin |
|---|---:|---|
| Initial | 5 | Incoming byte |
| Address-derived | 1 | Numerical destination of that write |
| Shared | 13 | Retained selection from an unsigned dependency word |
| Independent | 1 | A separate selection from the same word |
| Final | 21 | Three-bit quantity derived from incoming data |

The groups occur in that order. Their numbered positions below identify observable write occurrences, not buffer offsets or fields.

There are 41 byte-write sites, two 16-bit read sites, one global assignment of unavailable width, and one pointer-directed 32-bit write. These counts do not guarantee that all accesses complete or that destinations are distinct.

No common allocation, adjacency, capacity, terminator, or record layout is established. Destinations may coincide, overlap wider accesses, or alias through mappings. Dependency interactions occur before the first write, between writes, and after the last write.

### Arithmetic boundaries

Address and argument calculations involve signed 32-bit arithmetic, unsigned 32-bit arithmetic, and one 64-bit result. The numerical scales in this contract describe information relationships; they do not establish unrestricted mathematical multiplication as an interchangeable implementation.

Many scales arise from signed left shifts. Other calculations use signed multiplication. Negative operands, unrepresentable shift results, signed overflow, and out-of-range conversions require execution rules not supplied here.

The **low-bit model**, used only for conditional deductions and examples, assumes that:

- Ordinary 32-bit calculations retain their lowest 32 bits.
- Eight-bit narrowing retains the lowest eight bits.
- Relevant conversions preserve those bit patterns.
- Numerical addresses identify byte locations.

This model does not establish valid signed execution. It does not resolve the width-equal shift described below. Pointer conversion, byte order, character conversion, and storage behavior require separate compatible assumptions.

### Initial and address-derived payloads

Each initial write uses a separately supplied signed 32-bit result. Its numerical destination is eight times that result. The following associated consumer receives two equal arguments, each numerically scaled by 16,384 from the same result.

All five writes carry the incoming byte. A later occurrence need not have a different supplier value, destination, or dependency implementation.

The address-derived write also uses a fresh signed result and destination scale eight. Its payload instead comes from character-sized conversion of its own numerical destination.

Its associated consumer receives three arguments: two equal values at scale 16,384 from the supplier result, followed by the full numerical destination. The third argument is neither the stored byte nor a reread of storage.

### Shared payload and destinations

A dependency supplies an unsigned 32-bit word. Unsigned eightfold scaling followed by eight-bit conversion produces a retained shared payload. That retained information supplies all 13 shared writes and the later global assignment; previous destinations are not reread to recover it.

Under low-eight-bit narrowing, only the word’s lowest five bits affect this payload. Its possible patterns are the multiples of eight from zero through 248.

The destination relationships and associated consumer arguments are:

| Shared positions | Destination relationship | Associated consumer |
|---|---|---|
| 1 | Unsigned word scaled by 16 | Two copies of the word scaled by 32,768 |
| 2 | Incoming data scaled by 65,536 | Two copies of incoming data scaled by 134,217,728 |
| 3–5 | Separately supplied signed results scaled by 8,192 | Two copies of the corresponding result scaled by 16,777,216 |
| 6 | Retained signed product scaled by 4,096 | Two copies of that product scaled by 8,388,608 |
| 7 | Fresh signed result scaled by 8,192 | First-observation consumer, described below |
| 8–12 | Separately supplied signed results scaled by eight | Two copies of the corresponding result scaled by 16,384 |
| 13 | Fresh signed result scaled by eight | Two copies of that result multiplied by four |

The retained product is a signed 32-bit multiplication of incoming data by 32,768. It is formed before shared position 2 and retained through position 6.

Under the low-bit model, position 6’s destination has the pattern of incoming data scaled by 134,217,728. Both associated argument patterns are zero because their combined scale is a multiple of the 32-bit modulus. This is not evidence that the represented signed calculations are defined.

After position 6’s consumer, the upper byte of the product’s unsigned 32-bit interpretation is retained for the final payload.

### First observation and global state

Shared position 7’s byte write precedes a 16-bit read without an intervening dependency invocation.

The observation begins 56 bytes beyond a numerical base obtained by multiplying that position’s supplier result by 4,096. Its consumer receives the undisplaced base first and the observed 16-bit information second. Substituting the displaced read address for the first argument changes the contract.

Under the low-bit address model, the preceding byte destination cannot numerically equal either observed byte location: the write destination is divisible by 4,096, whereas the observed locations have residues 56 and 57. Mapping aliases remain possible.

After the observation consumer and further dependency interactions, the retained shared payload is assigned to a global object. The assignment occurs before shared position 8 and immediately before a consumer receiving two explicit zeros.

Those zero arguments do not establish a zero global value, clearing operation, or reset service. The global object’s declaration is unavailable, so the assignment width, conversion, footprint, and application meaning are **documented_only**. Later dependencies may change it.

### Independent payload selection

After shared position 13, a separate byte write uses a fresh signed result at destination scale eight.

Its payload comes from bits 19 through 28 of the retained unsigned word, with the least significant bit numbered zero, followed by character-sized conversion. Under low-eight-bit narrowing, the stored pattern depends only on bits 19 through 26; bits 27 and 28 are discarded.

This selection is independent of the lowest-five-bit selection used for the shared payload. Its associated consumer receives the destination supplier result multiplied by four in two equal argument positions.

### Final payload and destination exceptions

All 21 final writes carry the upper three bits of the retained product byte. Once that byte is available, this quantity is between zero and seven.

Under the low-bit model, incoming-data bits 14 through 16 determine the final payload. Neither selection from the unsigned dependency word determines it.

The ordinary final destination uses a fresh signed result scaled by eight, with a following consumer receiving that result scaled by 16,384 twice. The exceptions are:

| Final position | Distinction |
|---|---|
| 2 | Destination depends on an unresolved width-equal shift |
| 4 | Pointer-derived numerical value supplies destination scale 256 and repeated argument scale 524,288 |
| 9, 16, 20 | Immediately following invocation has no explicit arguments |
| 11 | Retained auxiliary signed information supplies destination scale 2,048 and repeated argument scale 4,194,304 |
| 15 | Byte write is followed by the second observation |
| 17 | Byte write is followed by the pointer-directed 32-bit update |

At position 2, the represented destination calculation includes a signed left shift by two followed by a right shift of 32 positions on a 32-bit quantity. The latter has no portable result, including when the operand is zero.

If authoritative execution rules establish an intermediate result and continuation, the byte destination is twice that result and the two consumer arguments are that result scaled by 4,096. Otherwise, this destination and subsequent execution remain **documented_only**. Count masking, operand widening, or a forced zero result must not be assumed.

### Second observation

Final position 15’s byte write precedes a 16-bit read without an intervening dependency invocation. The read begins 32 bytes beyond the supplied pointer’s signed numerical conversion multiplied by 128. Its consumer receives only the observed information.

The byte destination uses separately supplied information. Under the low-bit address model, it may equal the observation start but cannot equal the second observed byte location: both starting addresses are divisible by eight, while the second observed location is not.

If the starting addresses coincide and storage is ordinary and stable, the written byte contributes to the observation. Its numerical contribution depends on byte order. This is not an unconditional read-back guarantee for concurrent or specially mapped storage.

The final payload is not reduced again here. Positions 16–21 retain the same quantity between zero and seven.

For both observations, the 16-bit access width and forwarding of the observed information are established. Signed interpretation, argument extension, atomicity, and synchronization are **documented_only**.

### Pointer-directed update

Final position 17’s supplier result also determines a signed 32-bit quantity by multiplication by four.

The byte write precedes a 32-bit write through the original supplied pointer, with no dependency invocation between them. The following consumer receives the wider quantity in three equal argument positions.

If the accesses overlap, the wider write occurs later. Neither access may be discarded merely because the wider write can overwrite the byte. Resulting byte patterns depend on byte order and storage behavior.

Between positions 18 and 19, another consumer receives fresh signed information scaled by four first and the retained wider quantity second. That second argument is not a reread of pointer-addressed storage.

## Side effects

Dependency-internal effects are additional to the direct footprint and remain unknown. Retaining payload information does not guarantee preservation of previously written storage across dependency calls.

No validation, locking, rollback, compensation, durability mechanism, or checked-error recovery is represented. Invalid targets, unsuitable storage, unresolved arithmetic, failed accesses, or nonreturning dependencies can prevent later events. Earlier effects have no established rollback guarantee. Partial effects of a failing access are **documented_only**.

Interactions continue after the last byte write. The represented endpoint supplies zero and embedded control-location information to F-d03, then invokes the target it supplies as F-d04 without explicit arguments. Exceptional-instruction handling, endpoint reachability, and normal completion are **documented_only**.

## Dependencies

The following opaque IDs identify interaction roles, not verified implementation identities:

| ID | Role |
|---|---|
| F-d01 | First indirect invocation; target derives from incoming control information plus 4,094; no explicit arguments |
| F-d02 | Remaining control-location-derived indirect sites, using embedded control-location information plus 4,094 |
| F-d03 | Exceptional-instruction-associated endpoint operation supplying target information |
| F-d04 | Invocation through the target information supplied by F-d03 |

F-d02 denotes a family of sites, not one proven callee or signature. Matching arguments do not establish interchangeable effects. Calls with unused principal results remain observable. Calls without explicit arguments may consume implicit state.

The represented dependency dataflow includes these ordering obligations:

- Three opaque principal 32-bit results reach single-argument consumers unchanged: between initial positions 1–2, shared positions 10–11, and final positions 8–9.
- Between final positions 1–2, three ordered producer–consumer pairs forward each producer’s output to its paired consumer. Each producer receives signed information scaled by four; its consumer receives the output, not that input.
- Between final positions 2–3, a 64-bit result supplies two signed 32-bit argument positions, low portion first and high portion second. High-portion selection uses an unsigned 64-bit interpretation. Out-of-range signed conversion remains unresolved.
- Seven separate secondary 32-bit results reach single-argument consumers between final positions 4–5, 5–6, 6–7, 7–8, 10–11, 18–19, and 19–20.
- After the pointer-update consumer, another opaque principal 32-bit result supplies both arguments of a consumer.
- Between shared position 13 and the independent write, a consumer receives fresh signed information scaled by two.

The pointer is supplied before final position 4. Auxiliary signed information is captured after that position’s consumer and two subsequent no-explicit-argument interactions. It supplies final destination 11 and the second argument of four consumers preceding final positions 12–15. Each of those consumers receives fresh signed information scaled by four first.

Additional no-explicit-argument interactions and consumers of fourfold-scaled signed information are interleaved throughout the body. Their existence and represented ordering are not permission to omit, merge, or move them. Their internal effects, ownership behavior, preservation guarantees, errors, and termination are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests. Numerical examples assume the low-bit model, compatible conversions and addressing, suitable storage, and returning dependencies. Examples beyond final position 2 additionally require authoritative semantics permitting continuation.

1. **Initial payload:** Incoming payload 182 and supplier value five require byte pattern 182 at numerical destination 40. Its consumer receives 81,920 twice.

2. **Address versus byte:** Address-derived supplier value 33 gives destination 264 and stored byte pattern eight. Its consumer receives 540,672 twice, then 264—not eight.

3. **Independent selections:** Unsigned word 19 gives shared payload 152, first shared destination 304, and repeated arguments 622,592. A word containing only bit 25 gives shared payload zero and independent byte 64. A word containing only bit 27 gives independent byte zero under low-eight-bit narrowing.

4. **Product width:** Incoming data one gives shared position 6 destination pattern 134,217,728 and zero patterns in both consumer arguments. This does not prove defined signed execution.

5. **Final boundaries:** Incoming data 16,383, 16,384, 32,768, and 131,072 gives final payloads zero, one, two, and zero respectively. The second observation does not reduce them again.

6. **Observation displacement:** Shared position 7 supplier value three gives byte destination 24,576 and read start 12,344. The consumer’s first argument is 12,288, not 12,344.

7. **Conditional read-back:** Pointer conversion two gives second-observation start 288. Final position 15 supplier value 36 places its byte there. With payload three and adjacent byte pattern 18, stable ordinary storage yields observed pattern 4,611 in little-endian order or 786 in big-endian order.

8. **Result provenance:** A producer receiving 12 and returning opaque pattern 23 requires its paired consumer to receive 23. A 64-bit result with low portion nine and high portion four supplies nine first, then four.

9. **Overlapping update:** Final position 17 supplier value sixteen and an original pointer identifying address 128 require the byte write there before the 32-bit write of 64. The following consumer receives 64 three times.

10. **Unresolved execution:** Zero input does not resolve the width-equal shift. A failed observation establishes no rollback requirement. A later dependency changing the global violates no established preservation guarantee.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the supplied representation to executable behavior.
- Entry-state preparation, implicit inputs, calling conventions, and secondary-result delivery.
- Signed overflow, invalid shifts, width-equal-shift execution, and target-resolution arithmetic.
- Character narrowing, signed conversion, pointer width and conversion, and integer-derived addressing.
- Dependency identities, internal effects, ownership, preservation, errors, and termination.
- Storage validity, lifetime, alignment, mappings, aliases, byte order, concurrency, and failed-access effects.
- Global assignment width, conversion, footprint, persistence, and application meaning.
- Endpoint reachability, exceptional-instruction handling, normal completion, and behavior outside the supplied body.

**[INFERENCE] Inferred intent:** repeated distribution of retained payloads may coordinate dependency-mediated operations. It does not establish a protocol, reset service, or transaction.

## Evidence

**Established static evidence:** the supplied body represents the access-site counts, access widths, distinct payload origins, destination and argument relationships, direct-access ordering, observation displacements, result-forwarding relationships, global-assignment placement, and original-pointer destination of the wider update.

**Conditional deductions:** selected input bits, payload ranges, discarded narrowing bits, zero argument patterns, numerical overlap restrictions, and example values depend on the stated arithmetic and storage assumptions.

Comments, descriptive names, prior documents, and reviewer feedback are not independent behavioral evidence. No dependency implementations, authoritative execution semantics, verified memory map, or execution trace are supplied.

**No runtime tests have been performed.**
