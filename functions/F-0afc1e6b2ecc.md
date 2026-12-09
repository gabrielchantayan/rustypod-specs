<!-- Trusted provenance: F-0afc1e6b2ecc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0afc1e6b2ecc

## Purpose

F-0afc1e6b2ecc executes an ordered stream of indirect calls, transforms returned and additional post-call values, performs mixed-width memory accesses, and invokes an unresolved continuation with four represented arguments.

No application-level purpose is established. The evidence does not justify describing the function as a parser, formatter, allocator, initializer, or container operation. Repeated offsets and constants resembling character codes do not establish an object model or text-processing contract.

This document distinguishes:

- **Established static evidence:** operations, widths, and ordering explicitly present in the supplied representation.
- **[INFERENCE]:** conclusions conditional on a machine model or calling convention.
- **documented_only:** unresolved behavior retained without inventing an implementation contract.

“Publication” below names a repeated memory-access region. It does not imply synchronization, ownership transfer, or a recognized publication protocol.

No runtime tests have been performed.

## Interface

### Explicit and effective inputs

The represented interface has no explicit parameters and no explicit return value. Its effective inputs nevertheless include:

- Incoming continuation state used to form the initial indirect target.
- Results from indirect calls, including represented 32-bit and 64-bit results.
- Additional post-call register contents not fully described by ordinary return values.
- Existing memory at computed addresses and fixed low addresses.
- A global word captured as a destination base during the direct-memory phase.
- The execution environment’s address mapping, access semantics, and calling convention.

There is no established output buffer, capacity parameter, status code, or success indication.

The final continuation is represented as an invocation followed by a return. Whether the underlying transfer is an ordinary call, a tail transfer, or another convention is **documented_only**. No continuation result is explicitly returned by the represented interface.

### Widths and arithmetic

| Quantity | Represented width | Behavioral significance |
|---|---:|---|
| Byte | 8 bits | Stores retain the low eight bits; unsigned reads produce 0–255. |
| Halfword | 16 bits | Used for constant stores, including 58 and 101. |
| Word | 32 bits | Used for most arithmetic, addresses, field contents, and arguments. |
| Paired result | 64 bits | Frequently divided into low and high 32-bit portions. |

Numeric extraction of a paired result’s high and low words does not determine memory byte order.

**[INFERENCE]** A 32-bit machine-word interpretation is consistent with the representation. Conditional examples below use truncation to 32 bits after each word operation. Signed overflow notation in the supplied material does not establish a portable high-level overflow rule.

Offsets are byte offsets. Multiplication of an address-like value by two, four, eight, or 256 is a numeric address calculation, not evidence of indexing within an allocated object.

### Preconditions for reaching the ending

Every encountered indirect target must be executable under the actual calling convention. Calls must return for subsequent operations to occur. Every encountered data address must support the specified access width, including any required alignment or environment-supported unaligned behavior.

Additional register values consumed after calls require an ABI or execution model that defines them.

No visible checks enforce these conditions. Null, small, overlapping, misaligned, and wrapped addresses are not explicitly rejected.

## Behavior

### Indirect-call phase

The initial indirect target depends on incoming continuation state plus 4094 bytes. Subsequent targets are predominantly derived from represented code locations using the same displacement.

The calls form an ordered stream. Calls with no displayed arguments remain observable dependencies; their notation does not establish the absence of hidden register or ambient inputs. Distinct targets must not be treated as equivalent, and calls whose results are unused must not be assumed pure.

The call stream includes:

- Forwarding a returned word after a left shift.
- Splitting a 64-bit result into low and high words.
- Passing the high word unchanged while shifting the low word.
- Explicit zeros in selected argument positions.
- Duplicate transformed operands within one invocation.
- Saved results reused across intervening calls.
- Additional post-call register contents consumed as arguments.

A recurring three-argument arrangement forwards a low word shifted left by eight, an unchanged high word, and a low word shifted left by fourteen. Other arrangements use different shifts, masks, argument counts, saved values, and literal zeros. This recurring arrangement is not a substitute for the distinct surrounding calls.

Masks select different portions of values at individual sites. They do not establish globally narrowed return types. In particular, the evidence contains low-24-bit masking as well as narrower selections used before further shifts.

### Truncation and selector calculation

Under the conditional 32-bit interpretation:

- Left shift by eight discards the original top eight bits.
- Left shift by twenty-five retains only the original low seven bits.
- Left shift by thirty-one retains only the original low bit.
- Logical right shifts introduce zeros.
- Sequential shifts operate on the already-truncated intermediate word.

Thus, shifting a word left by twenty-eight and then left by twenty-eight produces zero. Combining those operations into a widened calculation would not preserve the same intermediate information loss.

Unsigned 64-bit right shifts by 34, 36, and 44 yield, respectively, the high word logically shifted right by two, four, and twelve.

Some saved values are explicitly set to zero and subsequently shifted without represented reassignment. They remain zero under that dataflow. This does not make calls receiving those values removable.

Near the end of the call phase, a selector is obtained by shifting a result left by eight, retaining the low fifteen bits, and shifting logically right by six. Under 32-bit semantics, it equals four times the original result’s low seven bits. Its range is 0–508 in steps of four. Twice that selector is used directly as a small address base, ranging from 0–1016 in steps of eight.

### Initial direct-memory updates

The following descriptive names identify retained values, not recovered interface fields:

- **Final low word / final high word:** halves of the final paired result before direct updates.
- **Shifted base:** an earlier low result word shifted left by twenty-five.
- **Scaled base:** another earlier result multiplied by \(2^{25}\).
- **Small base:** twice the selector.
- **Saved shifted word:** a retained result shifted left by eight.

The first word store places the shifted base at final-high-word address plus 20. A byte store then places the final high word’s low byte at shifted-base plus 9. Before that byte location is overwritten, a word store places the scaled base at final-low-word times 256 plus 84. The overwrite at shifted-base plus 9 uses the shifted base’s own low byte.

Under 32-bit semantics, that second byte value is zero. Both byte writes remain part of the represented sequence.

The scaled-base word at offset 20 is cleared before an unsigned byte is sampled at offset 5. The small-base word at offset 20 is then cleared, and the sampled byte is zero-extended into a word store at scaled-base plus 52.

A subsequent word read samples scaled-base plus 20. Another clear at small-base plus 20 precedes two successive byte writes of that sampled word’s low byte at small-base plus 21.

The sampled word must not universally be replaced by zero. Intervening writes, overlapping addresses, and memory behavior are not constrained sufficiently to justify that substitution.

### Linked and scaled updates

An unsigned byte read at fixed address 5 supplies another numeric address base. A byte write at fixed address 1 uses the small base’s low byte.

The byte-derived base receives accesses at offsets 21 and 84. Its existing word at offset 84 is read before being overwritten. That saved word becomes an important linked value used in later scaling, self-reference stores, and address formation.

Further words at offsets 4, 68, 100, and 116 supply additional address-like values. Some are doubled or quadrupled. Some accesses follow a word through a base obtained from an unsigned byte.

The represented effects include:

- Word self-references at offset 36.
- Repeated byte writes at offsets 9 and 21.
- Byte writes at offsets 13 and 17.
- Word writes at offsets 20, 52, 68, and 84.
- A word write at fixed address 84.
- A byte write at fixed address 21.

Several destinations receive different values in succession. Some reads occur between those writes. Matching only final ordinary-memory contents is therefore insufficient wherever intermediate transactions or aliasing are observable.

These offsets do not establish structures, pointer fields, allocation sizes, or ownership. A loaded word may be data, an address, or an environment-defined register value.

### Constant stores and publication boundary

A later linked word supplies destinations scaled by four and eight. The numeric constant 58 is written as:

- A byte at the four-times-scaled address.
- A halfword at the eight-times-scaled address.
- A word at the four-times-scaled address plus 32.

A separate destination is formed from four times an adjusted value. The adjustment subtracts 150 from an earlier four-times-scaled linked value. Call this destination the **publication base**.

At publication-base plus 32, four word writes occur in order: 32, 47, a zero-extended byte sampled from publication-base plus 4, and 32 again. The byte sample follows the write of 47 and precedes the final write of 32.

The transition into the repeated publication region has this established order:

| Boundary event | Required ordering and meaning |
|---|---|
| Final calculated constant write | The last word write of 32 at publication-base plus 32 occurs first. |
| Global-base capture | The global word supplying the publication destination base is read next. Its sampled value is retained. |
| Fixed-address write | A word value of 32 is written at fixed address 96 after the global read. |
| Initial scaled-destination write | A word is written at eight times the earlier saved linked value plus 84. Its value is the four-times-scaled later linked word. |
| Publication accesses begin | The first byte/byte/word accesses use the already captured global-derived base. |

The global read is therefore **before**, not after, the word store at address 96. No non-aliasing or memory-behavior guarantee permits moving it across that write.

The captured global-derived base is a sampled value, not a request to reread the global for each later store. Subsequent writes may affect the global’s storage without changing the retained destination base.

### Repeated publication accesses

The region repeatedly writes:

- The publication base’s low byte at captured-global-base plus 25.
- The captured global base’s low byte at publication-base plus 17.
- A scaled word at captured-global-base plus 52.
- The four-times-scaled linked word at another scaled destination plus 84 between publication groups.

The first word written at captured-global-base plus 52 is eight times the earlier saved linked value. Later such writes use eight times the adjusted value described above. Those two numeric expressions must not be conflated.

The intervening scaled-destination writes use eight times that adjusted value plus 84. The region reuses retained values; it does not visibly advance a cursor or traverse a collection. The ending publication accesses are byte, byte, and word, followed by the final update region.

Repeated transactions must not be deduplicated merely because their address and value recur. This contract does not certify a numerical repetition count; that trace detail remains **documented_only**.

### Final updates and handoff

After the publication region, a word is sampled at fixed address 169. Another word is sampled at offset 116 of a scaled linked base. A calculated byte, numerically based on eight times the adjusted value plus 48, is written at fixed address 58.

A word read from offset 20 of a doubled linked base is saved for the final continuation. A separate word read at publication-base plus 4 is also retained before later writes.

The region writes byte constant 108 at publication-base plus 8 and performs further byte writes at offsets 1, 9, 13, 16, and 17. Word accesses include offsets 4, 16, 20, 64, 68, 84, 100, and 116.

The low byte of the sampled word from address 169 is written at fixed address 103. After an intervening calculated word read, the byte at address 103 is read for a store at fixed address 33. Later stores also reference that fixed byte. These reads must not automatically be replaced by the original sampled byte.

One byte store uses a signed right shift of a loaded word. The count is the publication base’s low byte and may exceed 31. Actual instruction behavior for sign extension and oversized counts is **documented_only**.

Near the ending, a word loaded at offset 4 of the doubled linked base supplies a **tail-link base**. A halfword value of 101 is stored at twice that tail-link base. A word from tail-link-base plus 100 is saved as the **tail payload**. Subsequent operations include a byte store, a word store of 100 at another base plus 84, and a word read from tail-link-base plus 116.

A later word read from the doubled linked base plus 100 supplies a different destination base. That destination’s offset 84 receives the saved tail payload. A final word store at twice the tail payload writes the later destination base.

The continuation receives four represented 32-bit arguments:

1. 114.
2. The saved tail payload.
3. The earlier saved word from offset 20 of the doubled linked base.
4. The saved word from tail-link-base plus 116.

The second argument is not replaced by the later offset-100 read used to obtain the destination base.

## Side effects

### Memory, aliasing, and ordering

Direct accesses include fixed byte locations 1, 5, 21, 33, 58, and 103, and fixed word locations 84, 96, and 169. Computed addresses may overlap these locations, one another, or the global word sampled for publication.

Access width and represented order are part of the static contract. A byte write may alter part of a later word read. Identical repeated writes may have distinct effects in externally observable storage.

In particular, the publication-base capture precedes the address-96 write and the initial scaled-destination write. The later publication stores use that captured value even if subsequent transactions change the global storage.

No atomicity, synchronization, reentrancy, thread-safety, interrupt-safety, or memory-ordering guarantee is established.

### Ownership and lifetime

No explicit allocation, release, reference-count operation, or ownership transfer is identifiable.

Unknown dependencies may allocate, release memory, modify globals, or invalidate previously returned address-like values. Their preservation and lifetime behavior must not be assumed.

The direct accesses have no visible lifetime or bounds validation.

### Errors and partial execution

No explicit error return, validation branch, retry, rollback, or cleanup path is represented.

A nonreturning call prevents subsequent operations. A faulting access has no visible function-level recovery. Earlier completed effects must not be assumed undone.

## Dependencies

F-0afc1e6b2ecc is the only supplied resolved opaque function identity. No opaque dependency identity is available for the indirect targets; none is invented or equated with this function.

Unresolved dependencies comprise the incoming-state-derived initial target, subsequent code-location-derived targets, and the final continuation.

Their argument meanings, hidden inputs, register preservation, global effects, ownership behavior, errors, termination, and return conventions are **documented_only**. An invocation without an explicit result is not evidence of purity or global preservation.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Word truncation

If a returned low word is 0x12345678 at a site forwarding its eight-bit left shift, the forwarded word is 0x34567800 under 32-bit semantics. Retaining the discarded top byte through widening does not satisfy this criterion.

### Selector upper boundary

If the selector-producing result’s low seven bits are 127, the selector is 508 and the small base is 1016. Its offset-20 word access targets address 1036; its offset-21 byte access targets address 1037. No separate allocation base is implied.

### Unsigned byte propagation

If the byte sampled at scaled-base plus 5 is 0xFE, the later word store at scaled-base plus 52 writes numeric value 254, not a sign-extended negative value.

### Observable overwrites

If transactions are externally observable, both writes to shifted-base plus 9 occur in order: the final high word’s low byte, then the shifted base’s low byte. Reproducing only the final zero byte is insufficient.

Likewise, publication-base plus 32 receives word values 32, 47, the sampled unsigned byte, and 32 in that order.

### Global capture before address 96

Suppose the global-base read returns address 0x2000, while the subsequent word write of 32 at address 96 causes that global storage to contain 0x3000 through environment-defined memory behavior.

The first publication byte store still targets 0x2019, and the corresponding publication word store targets 0x2034. Rereading the global after the address-96 write and using 0x3000 would violate the represented capture order.

The initial scaled-destination word store must also occur after the address-96 write and before those publication accesses.

### Saved final arguments

If the tail payload is sampled as one value and later overlapping stores alter its original storage, the continuation still receives the saved payload. Rereading that storage immediately before handoff is not necessarily equivalent.

### Early nontermination

If an early indirect dependency does not return, later direct writes and the final continuation are not required to occur. No rollback of completed dependency effects is established.

## Uncertainties

| Area | Status | Limitation |
|---|---|---|
| Application purpose | documented_only | No domain-level interpretation is established. |
| ABI and hidden state | documented_only | Additional register values and preservation rules are unresolved. |
| Address arithmetic | [INFERENCE] | Conditional 32-bit truncation is not runtime-verified. |
| Byte order and alignment | documented_only | Overlapping-access outcomes and valid alignment are unknown. |
| Dependency contracts | documented_only | Targets lack supplied opaque identities and resolved bodies. |
| Memory mapping and ownership | documented_only | Offsets do not establish objects, allocations, or accessible storage. |
| Repetition count | documented_only | Repetition and ordering are established; no numerical count is certified here. |
| Signed and oversized shifts | documented_only | Actual instruction semantics are unavailable. |
| Final transfer | documented_only | Target identity, termination, and return convention are unresolved. |
| Runtime validity | documented_only | No execution or memory-map verification has occurred. |

The publication capture order is not unresolved: the global word is read before the word write at fixed address 96.

## Evidence

The sole behavioral evidence is the supplied static representation for F-0afc1e6b2ecc. Prior prose and reviewer feedback are not independent proof of behavior.

The representation establishes mixed-width accesses, transformed call results, saved-value reuse, repeated stores, low-address operations, and an unresolved final continuation. At the publication boundary, it explicitly places the final calculated word write of 32 before the global read, followed by the address-96 word write, the initial scaled-destination word write, and the first byte/byte/word publication accesses.

Comments and warnings do not establish executable boundaries, device mappings, ownership, or intended semantics. No implementation access, external documentation, runtime observations, or tests were used.
