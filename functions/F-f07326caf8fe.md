<!-- Trusted provenance: F-f07326caf8fe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f07326caf8fe

## Purpose

F-f07326caf8fe is an implicit-state routine whose supplied static representation describes a long sequence of indirect calls, arithmetic transformations, memory accesses, one software interrupt, and an eventual bad-instruction termination marker.

No application-level purpose is established. In particular, the evidence does not identify this routine as an allocator, serializer, device initializer, interpreter, or cleanup operation. Its repeated offsets and scaled values suggest structured state manipulation, but they do not establish a valid object model.

This contract distinguishes three levels of confidence:

- **Established static evidence:** operations and ordering explicitly represented in the supplied material.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** facts that cannot be resolved from the supplied material, including executable validity and indirect dependency behavior.

The supplied representation carries warnings about invalid instruction data and overlapping global symbols. Consequently, the contract describes its visible operation sequence conditionally; it does not assert that a real execution reaches every operation or that the entire representation is executable.

## Interface

### Explicit and implicit inputs

The represented interface has no explicit parameters and no declared return value. That does not make the routine independent of caller state.

Its initial behavior depends on:

- An incoming execution-context value used to construct the first indirect call target.
- An incoming byte value used in the first direct byte store.
- An incoming address-like value used to read a byte at displacement `+1`.
- An incoming unsigned 32-bit value used in address calculations and logical right shifts by 9, 19, and 24 bits.
- Ambient machine state, memory, and dependency results.
- Additional register-result values associated with intervening indirect calls, although their precise producer and calling convention are not established.

These are implicit inputs, not a recovered public calling convention.

### Outputs

There is no established ordinary result value or successful return path. Observable outputs comprise:

- Direct memory writes of 8, 16, and 32 bits.
- Indirect dependency invocations and their effects.
- A software interrupt with immediate value `0xA8`.
- A terminal invalid-instruction marker in the supplied representation.

No status code, exception type, success flag, or recovery protocol is established.

### Width and arithmetic model

The representation distinguishes:

| Quantity | Represented width |
|---|---:|
| Byte reads and byte stores | 8 bits |
| Single short store | 16 bits |
| Ordinary words, most results, and address-like calculations | 32 bits |
| Selected paired dependency results | 64 bits, subsequently divided into low and high 32-bit words |

Byte and short stores retain only the low 8 or 16 bits of their source value. Byte reads used in address formation are zero-extended.

Unsigned right shifts are logical. A mask followed by a shift must retain that order: masking to 30 bits and then shifting right by 20 is not equivalent to shifting the original word right by 20.

Unsigned 32-bit calculations discard overflow beyond 32 bits. Several calculations are represented using signed intermediates, including left shifts and multiplications. Their precise overflow behavior is **documented_only**; a portable signed-arithmetic interpretation is not established. Numerical acceptance examples below avoid that ambiguity unless explicitly conditional on machine-width truncation.

### Memory access forms

The following notation describes access forms, not recovered structures:

- **Selected-byte destination:** read an unsigned byte at an address-like base plus `1`; use that byte’s numerical value plus `0x11` as the destination of an 8-bit store.
- **Indexed-word destination:** store 32 bits at four times an index plus `0x14`.
- **Expanded-index destination:** store 32 bits at sixteen times an index plus `0x14`.
- **Word-to-byte restoration:** read 32 bits at a base plus `0x74`, then store the low byte at that base plus `1`.

The selected-byte destination is not a pointer-sized indirection. Its destination lies between numerical addresses `0x11` and `0x110`, inclusive. No hidden table base is established.

Offsets `+4`, `+7`, `+0x0D`, `+0x0F`, `+0x14`, `+0x24`, `+0x34`, `+0x68`, and `+0x74` occur elsewhere. These do not establish object sizes, field types beyond individual accesses, or non-aliasing.

## Behavior

All sequencing requirements below are conditional on execution reaching the relevant operation and on earlier dependencies returning control. Calls between direct accesses remain observable boundaries; they cannot be treated as inert separators.

### Initial state propagation

The routine begins with five indirect calls. A 32-bit result from the fifth is subsequently scaled by four and passed onward.

Before that forwarding call, the routine reads the byte at the incoming address-like base plus `1`, then stores the incoming byte at the selected-byte destination.

Further calls obtain a paired result. Its low word is forwarded in two transformed forms—left-shifted by 2 and by 29—along with its high word. A subsequent paired result supplies another low/high pair. The low word is supplied twice in a four-argument invocation that also receives a stack-relative address.

After another call, that saved low word is stored at an indexed-word destination selected by an additional register-result value. The same index is then scaled by sixteen and forwarded.

The routine subsequently:

- Obtains a word and forwards it together with the top byte of the incoming unsigned word.
- Obtains a new unsigned index and stores the previously saved low word at its indexed-word destination.
- Forwards four times that index.
- Writes first four times the index, then eight times the index, to the same address: the incoming unsigned word shifted right by 9, plus `0x34`.

Those last two 32-bit stores are distinct ordered effects, with no represented call between them.

### Repeated word updates and byte selection

The routine forwards the incoming unsigned word shifted right by 19, an unresolved register-result value, and the current index shifted left by 5.

A later result, scaled by four, is written twice to the address eight times the earlier index plus `0x34`. Both stores are represented.

After more calls, a selected-byte write uses:

- Eight times the earlier index as its selector base.
- The low byte of the earlier index masked to 29 bits and shifted right by 19 as its stored value.

Another paired result is forwarded with the earlier index masked to 29 bits and shifted right by 12. Later, a new read of the selector byte precedes a zero store to the selected-byte destination. The earlier selector read is not reused across the intervening calls.

A subsequent call receives the same result scaled by four in two argument positions.

### Short store and indexed-link patterns

A later returned word supplies the only represented 16-bit store. Its destination is four times the previously captured “incoming word shifted right by 9,” plus `0x14`. Its low 16 bits are stored; the full word is also forwarded and later stored at an indexed-word destination.

The following region repeatedly constructs links using dependency-provided indices:

- A returned index scaled by sixteen becomes the value at another indexed-word destination.
- For a new index, four times the index is stored at its expanded-index destination.
- That scaled value is forwarded with a zero argument and later copied into another indexed-word destination.
- Another index produces the same expanded-index pattern, followed by a call receiving its fourfold value three times.

This establishes numerical relationships, not pointer validity or ownership.

A later selector base is formed by multiplying an earlier index by `0x80000`. A result scaled by four is truncated to a byte and written through that selector. After intervening calls, the selector is read again and its selected destination is cleared.

The resulting zero-extended selector byte is retained for two 32-bit stores:

1. Its own value at that value plus `0x68`.
2. Its own value at its indexed-word destination.

A four-argument call receives that byte value in three positions and zero in the remaining position.

### Further links and bit-field writes

Another indexed-word store copies the retained selector value. A fresh index then produces an expanded-index link containing four times itself, followed by a call receiving that fourfold value twice and the index shifted left by 5.

After propagation through another indexed-word destination, a returned word drives this sequence:

1. Read the current selector byte and store the low byte of the returned word shifted left by 2.
2. Invoke dependencies, including a call receiving the selector byte scaled by four, that shifted word, and the returned word shifted left by 20.
3. Read the selector byte again and store the low byte of the returned word masked to 30 bits and shifted right by 20.
4. After further calls, store the retained selector value at its own `+0x68` location and store the earlier fourfold word at its indexed-word destination.
5. Invoke a dependency with four copies of the selector value.
6. After more calls, replace that indexed-word value with the selector byte shifted right by 2.

A new returned index then causes a self-address-style word store at its fourfold value plus `0x24`, and a store of the selector value shifted left by 3 at its indexed-word destination.

The new index, masked to 30 bits and shifted right by 20, becomes a later unscaled base. At that base, the routine writes the base itself at `+0x24` and a different returned index scaled by four at `+0x14`.

Additional register-result values supply further addresses and values. The visible effects include:

- An indexed-word store of a value shifted left by 18.
- A dependency argument formed by subtracting a retained selector value from a scaled result.
- A later word store at an additional register-result address plus `0x14`.
- A word store at an index multiplied by `0x100000`, plus `0x14`, containing that index multiplied by `0x40000`.

Paired results and further indexed-link updates follow. No allocation or relocation semantics are established by these large scale factors.

### Clearing sequence and interrupt

The next region alternates selected-byte writes and indirect calls. Its visible values include a returned word shifted left by 2, that word masked to 30 bits and shifted right by 20, and repeated zeroes.

The routine then obtains another result and scales it by four before issuing software interrupt `0xA8`.

If execution resumes at the represented continuation:

- A selected-byte zero store occurs before a call receiving three copies of the scaled result and a zero.
- The scaled result shifted right by 2 supplies a new selector base.
- Several additional selected-byte zero writes occur, each at its represented point among dependency calls.
- An unidentified global storage location is assigned zero before one of those clears.

The width and identity of that global location are **documented_only**.

### Restoration, extraction, and direct low-address effects

Later phases combine word-to-byte restorations, indexed-word propagation, and selected-byte updates.

In the first restoration, the `+0x74` word is read to supply the byte store, then read again as an argument to the following call. These are two represented reads. In a later restoration, one captured word supplies both the byte store and a subsequent indexed-word store.

A later returned index produces an expanded-index link. A word at its fourfold address plus `0x14` is then read, and its top byte becomes a selector base. Subsequent selected-byte writes use a returned word’s low shifted byte and masked upper field.

Another returned word supplies the same low shifted byte to two destinations in order:

1. A transformed base plus `0x0F`.
2. A selected-byte destination using a further transformed base.

After intervening calls, a fresh selector read precedes the corresponding masked-upper-field write.

More clears and restorations follow, including:

- A retained selector-based restoration from `+0x74` into `+1`.
- A restoration at a newly returned index scaled by four.
- A zero selected-byte write followed later by a selected-byte write of a transformed base’s top byte.
- A 32-bit read at a dependency-produced base plus `4`, used to derive further selector addresses.
- A second word-at-`+4` read whose value is later logically shifted right by 22.

The latter shifted value contributes masked-and-shifted call arguments and an indexed-word value shifted left by 23.

### Final mutation region

The final region contains these ordered groups:

- An expanded-index link, then an indexed-word copy of an index masked to 30 bits.
- A byte store at a retained word-derived base plus `1`, followed by a 32-bit store at eight times an index plus `0x34`.
- Another byte store at a masked base plus `1`, followed by replacement of that `+0x34` word with the high word of a paired result.
- A byte store at an extracted upper-field value plus `0x11`, then a byte store at a sixteenfold index plus `0x0D`.
- After calls, a direct byte store at numerical address `0x11`, then another store at the same sixteenfold index plus `0x0D`.
- A word store at a retained masked base plus `0x14`, followed by a byte store at that base plus `0x0D`.
- A returned word scaled by 32 and by 128 supplies another `+0x14` word update; another result supplies its `+0x0D` byte.
- A byte write at an extracted field plus `7`, followed by a selected-byte write.

After further calls, a selector byte is captured and its selected destination is cleared. The routine stores the low byte of a retained result shifted right by 3 at a derived base plus `0x0D`, then stores the captured selector byte directly at numerical address `0x0D`.

A dependency is invoked with twice the selector byte, `0x98`, and `0x260`.

Later, a result-producing call receives a fourfold result. The retained shifted byte is stored at twice the selector byte plus `0x0D`, and numerical address `0x0D` is overwritten with `0xC0`.

Further operations update `+0x24` words, read words at `+0x74`, propagate paired results into indexed-word stores, and perform another low-shifted-byte/masked-upper-field selected-byte pair. Two final selected-byte clears are separated by dependency calls. More indirect calls precede the terminal bad-instruction marker.

## Side effects

Direct writes are incremental, not transactional. No rollback, validation, locking, atomicity, or memory-barrier protocol is represented.

Every fresh selector-byte read matters. An intervening dependency may change the selector, globals, backing words, or destination memory. Neither preservation nor non-aliasing is established.

Likewise:

- Repeated same-address stores must not be collapsed solely because their values match.
- A final zero is not evidence that earlier writes were unobservable.
- A zero store is not evidence of deallocation or resource release.
- Passing an address does not establish ownership transfer.
- The stack-relative address passed early in the routine has no established retained lifetime.

The routine may partially modify memory before a fault, interrupt transfer, non-returning dependency, or invalid instruction. No cleanup guarantee is visible.

## Dependencies

The following opaque identifiers are local documentation labels, not recovered external identities:

| Opaque ID | Meaning | Established boundary |
|---|---|---|
| F-d001 | First context-derived indirect target | Invoked before direct memory writes |
| F-d002 | Remaining unresolved indirect-call occurrences | Receive represented values; some provide words, paired words, or additional register results |
| F-d003 | Software-interrupt boundary | Immediate `0xA8`; continuation behavior unknown |
| F-d004 | Terminal bad-instruction boundary | No ordinary return shown afterward |

F-d002 denotes a collection of unresolved call occurrences, not one shared implementation. Target expressions differ. No cross-occurrence identity, purity, register preservation, memory preservation, allocation, or release behavior is established.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Selector addressing.** If a reached selector read yields `0x20`, the following selected-byte store targets numerical address `0x31`. It does not target the selector base plus `0x11`.

2. **Fresh selector read.** If an intervening dependency changes a selector from `0x20` to `0x21`, a later represented reread selects `0x32`. Reusing the earlier destination would violate the visible sequence.

3. **Short-store truncation.** If the returned word for the 16-bit store is `0x12345678`, the stored 16-bit value is `0x5678`. Byte order in memory remains architecture-dependent.

4. **Two visible overwrites.** If the index used for the early consecutive `+0x34` stores is 3, the stores contain 12 and then 24. Observing only 24 afterward does not eliminate the first write.

5. **Masked field differs from top byte.** For unsigned word `0xC1200000`, masking to 30 bits and shifting right by 20 yields `0x12`. Shifting the original word right by 24 yields `0xC1`. The two operations are not interchangeable.

6. **Shifted-byte truncation.** For unsigned result `0x1234567F`, an 8-bit store of the result shifted left by 2 contains `0xFC`, not the full shifted word.

7. **Restoration source width.** If a reached `+0x74` word read yields `0xA1B2C3D4`, the corresponding `+1` byte store contains `0xD4`. Where a second word read is represented, it remains a separate read.

8. **Interrupt continuation.** If F-d003 does not return control, no post-interrupt direct write is required. If it resumes normally at the represented continuation, the following selected-byte clear precedes the next four-argument call.

9. **Low-address overwrite.** If execution reaches both final direct writes to address `0x0D`, the captured selector byte is written first and `0xC0` later. Intervening calls may observe or change that location.

## Uncertainties

The following remain **documented_only**:

- Actual instruction validity, function boundary, and reachability of the complete represented sequence.
- Exact calling convention, implicit-input origins, and producers of additional register-result values.
- Indirect dependency identities and contracts.
- Signed-overflow and signed-left-shift interpretation.
- Address-space validity, alignment requirements, endianness, and memory-mapped device behavior.
- Width and aliasing of the unidentified global zero store.
- Interrupt handler effects and resumption semantics.
- Ownership, allocation, release, and lifetime of referenced storage.
- Whether the final marker corresponds to a runtime trap or merely an incomplete static representation.

The repeated scales and offsets may indicate encoded references or structured state. That is inferred intent only; it supplies no missing invariants.

## Evidence

This document is based exclusively on the supplied static representation and its warnings. No implementation access, dependency resolution, runtime tests, interrupt execution, or memory observation was available.

The evidence supports the represented access widths, arithmetic expressions, direct access order, call boundaries, interrupt immediate, and absence of a shown normal return. It does not establish a valid executable trace, application purpose, successful completion, or dependency-side guarantees.
