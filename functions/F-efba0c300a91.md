<!-- Trusted provenance: F-efba0c300a91; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-efba0c300a91

## Purpose

F-efba0c300a91 performs an extended, ordered sequence of indirect dependency calls and memory mutations, followed by an unconditional repeating interaction.

An application-level purpose is not established. Initialization followed by continuing activity is **inferred intent**, suggested by repeated clearing and subsequent repetition. The contract does not assign hardware, operating-system, or application meanings to storage based on its supplied names.

The established behavior is an interaction contract: access widths, distinct reads, repeated writes, captured values, dependency boundaries, and terminal repetition matter. A replacement that produces similar final memory contents but omits these interactions is not established as equivalent.

All descriptions are conditional on execution reaching the relevant operation, preceding dependencies returning, and the supplied static representation accurately describing executable behavior.

## Interface

### Explicit inputs

| Position | Represented form | Established consumption |
|---|---|---|
| First | 32-bit integer | Determines the initial byte-store address and two equal arguments to the first dependency. |
| Second | Opaque 32-bit value | No explicit use appears in the represented body. |
| Third | Address represented as a pointer to 16-bit storage | Its numeric address supplies shifted arguments, multiplied destinations, and narrowed store values. |
| Fourth | Opaque 16-bit value | Supplies early 16-bit writes. |

The third input has no associated length. Its address is manipulated numerically rather than traversed as a bounded array. Doubling its numeric address does not mean advancing by one 16-bit element.

The second input remains part of the represented interface. Its lack of explicit consumption does not establish that dependency conventions or surrounding machine state make it unobservable.

### Environmental inputs

Execution additionally consumes:

- An incoming 8-bit register-derived value.
- An incoming 32-bit register-derived value.
- Incoming control-flow-related state determining the first indirect target.
- Dependency results represented as 32-bit and 64-bit quantities.
- Additional register outputs without complete signatures.
- Shared storage and computed-address memory.

These inputs have no established validation or admissible-value contract.

### Outputs, completion, and errors

No explicit return value or status channel is represented.

The terminal loop has no visible exit. If reached, and if its dependencies continue returning, execution does not return normally. Earlier faults, nonreturning dependencies, and other transfers of control remain possible.

No explicit error reporting, recovery, rollback, or success indication is shown.

### Operational preconditions

A reached access requires its destination or source to support the represented width, alignment, and privileges. A reached dependency target must be executable under the actual calling convention. Results subsequently interpreted as addresses must support their ensuing uses.

The function does not visibly check nullness, bounds, alignment, target validity, or object lifetime. These requirements are not enforced preconditions.

## Behavior

### Widths, arithmetic, and ordering

Memory accesses explicitly include 8-bit, 16-bit, and 32-bit operations. Represented 64-bit dependency results are separated into low and high 32-bit portions; those portions independently affect arguments and addresses. A native 64-bit return convention is not thereby established.

Narrow writes retain the low bits of their source value. Unsigned right shifts are logical. Byte order is unresolved: a multi-byte operation is specified by width and value, not by an invented sequence of byte accesses.

Address expressions repeatedly use 32-bit integers, shifts, multiplication, masking, and addition. Signed overflow and pointer-conversion semantics are **documented_only**. Examples requiring wraparound explicitly assume 32-bit bit-vector arithmetic.

Ordering below describes represented access and dependency checkpoints. Where a single expression contains multiple operand reads without an established evaluation order, no additional ordering between those operand reads is asserted.

Shared-state roles used below are document-local descriptions, not claims of independent fields or reliable nonaliasing:

- **Shared base:** the 32-bit value read three times before an early clearing group.
- **Repeated-clear location:** shared storage explicitly assigned zero at five boundaries.
- **Shared working location:** storage written early, subsequently read, cleared, and read again.
- **Shared selector:** storage read at three later checkpoints.
- **Shift-result location:** storage receiving a late logically shifted result.

Physical widths and overlap relationships of named shared assignments are not fully established merely by their labels.

### Entry and call-mediated preparation

The first visible memory effect writes the incoming byte to twice the first input’s numeric value. The first indirect dependency follows that store. Its two explicit arguments are equal, each formed by shifting the first input left by 12 bits.

A long preparation region contains ordered indirect calls. A recurring interaction obtains a result and passes that result shifted left by two bits to a subsequent dependency; intervening calls often have no explicitly represented arguments.

Two later preparation checkpoints each write the incoming byte to eight times a dependency result. Each such store precedes a dependency receiving two equal arguments formed by shifting that result left by 14 bits.

Calls with no explicit arguments are not established as observing no register inputs, shared storage, or other state. Calls cannot be discarded because a primary result appears unused.

### Third-input-derived 16-bit writes

Before the concentrated write group, dependencies receive doubled forms of the third input’s numeric address. One argument also uses the separate incoming 32-bit environmental value shifted left by four bits.

The write group begins with:

- A 16-bit write of the fourth input at twice the third input’s address.
- A 16-bit write at the third input’s address containing the low 16 bits of that address shifted left by 15.

Eight ordered pairs follow. Each pair first writes at 128 times the third input’s address, then at 64 times that address.

At the first destination, the first four writes contain the fourth input and the final four contain zero. At the second destination, the first write contains the previously narrowed left-by-15 value; the remaining seven contain the low 16 bits of the address shifted left by seven.

There are no represented dependency calls between these paired writes. These are repeated accesses to computed destinations, not successive array elements.

### Three shared-base reads and six zero stores

The shared base is read **three separate times before this group’s first store**:

| Read order | Captured use |
|---|---|
| First | Supplies all four later large-multiplier destinations. |
| Second | Supplies the destination multiplied by 32. |
| Third | Supplies the first store destination, multiplied by 64. |

The six 16-bit zero stores then occur in this order:

| Store order | Destination |
|---|---|
| First | Third captured value multiplied by 64 |
| Second | Second captured value multiplied by 32 |
| Third | First captured value multiplied by 1,048,576 |
| Fourth | First captured value multiplied by 524,288 |
| Fifth | First captured value multiplied by 1,048,576 |
| Sixth | First captured value multiplied by 524,288 |

No intervening dependency is represented within these reads and stores. Nevertheless, equality of the three reads is not established in an environment where shared storage can change. Earlier stores may also alias storage relevant to subsequent effects. Only the first captured value is reused for the four large-multiplier destinations.

### Five repeated-clear checkpoints

The repeated-clear location is explicitly assigned zero at five distinct boundaries:

| Boundary | Placement |
|---|---|
| First | Immediately after the six shared-base-derived zero stores, before a dependency receiving four zero arguments. |
| Second | After the ensuing dependency sequence, including a two-argument interaction supplied with retained zeros; before another four-zero-argument interaction. |
| Third | After further result-driven dependency interactions, before the wide-result transformation region. |
| Fourth | After the extended derived-address 16-bit write region, including repeated writes to two large scaled destinations. |
| Fifth | After a later zero-derived write group containing twelve explicit 16-bit zero stores at numeric address zero. |

Dependency groups separate these boundaries. The five assignments are not one initialization event and must not be collapsed. No assignment establishes that this storage remains zero through later dependencies or aliasing accesses.

### Derived-address writes and auxiliary results

The wide-result region repeatedly separates dependency results into 32-bit halves. Shifts of high halves help form later arguments and 16-bit destinations.

Observable destination forms include twice a retained address, the address itself, and the address plus a fragment obtained by masking to 24 bits and logically shifting right by 14. Other groups write at 256 times a retained address and at a dependency-returned offset added to that scaled address.

Stores within these groups include zeros, narrowed shifts, and values retained from earlier groups. Repeated writes to the same computed destination remain separate events. Dependencies intervene between groups and may alter memory later read.

A later region explicitly establishes zero-valued working quantities before using them in address calculations. Its twelve 16-bit stores at numeric address zero are represented effects, not optional operations.

After the fifth repeated-clear checkpoint, dependencies yield further addresses. One returned address receives zero at twice its value and at the address itself. Subsequent additional-register-output groups perform, respectively, four, four, four, and two 16-bit zero writes, alternating doubled and unscaled destinations where represented. Their address validity and result conventions remain unresolved.

### Shared working-location lifecycle

The shared working location has the following distinct checkpoints:

1. **Early write:** after the final auxiliary-result 16-bit write group, it receives numeric zero from an explicitly zero-valued computation.
2. **First later read:** much later, after extensive dependency and byte/word interactions, its value is captured. Intervening dependencies follow; that captured value shifted left by five supplies a subsequent 32-bit store at a dependency-derived scaled destination.
3. **Later clear:** after further dependency groups and computed-memory interactions, the shared working location is explicitly assigned zero.
4. **Reread after dependencies:** following a dependency group and a separate 32-bit zero store, it is read again. This new capture supplies a later low-byte write and subsequent shifted arguments and byte values.
5. **Scaled-destination read:** after another dependency group, a value is loaded through 64 times a retained shared-selector capture and stored at a destination derived from that loaded value. The shared working location is then read again. This newest value, multiplied by 33,554,432 and increased by 20, determines a later 32-bit store destination after further dependencies.

The first read cannot be replaced with the early zero. The reread cannot be replaced with the later explicit clear. The scaled-destination read cannot be replaced with either earlier capture. Dependencies and aliasing may change the shared storage between these checkpoints.

### Selector-mediated and direct byte writes

A recurring interaction reads an unsigned byte from a computed source, adds 17 to that byte’s numeric value, and writes one byte at the resulting address. This destination form ranges from 17 through 272 inclusive.

Written values include zero, narrowed shifted dependency results, low bytes of 32-bit loads, and fragments of retained values. The selector source is sometimes reread after dependencies even when its address is unchanged.

Direct writes also occur at a retained base plus 17, or successively at base plus 17 and base plus 1. These do not include the intermediate unsigned-byte selector read.

The shared selector has **three distinct later read checkpoints**:

- The first capture determines a zero-byte destination at captured value plus 17 and participates in subsequent computations.
- The second occurs after the shared working location’s later clear, reread, and additional dependency calls. Its value determines a direct byte-store destination at value plus 17; the stored byte comes from the newer working-location capture.
- The third occurs after another dependency group. It determines another direct destination at value plus 17, receiving the low byte of the working-location capture logically shifted right by 22. This selector capture is retained for the later 32-bit read through 64 times its value.

These shared-selector accesses are not interchangeable with one another or with ordinary unsigned-byte selector reads. The shared selector’s physical width is unresolved, so the 17–272 destination bound is not established for its direct uses.

### Word layouts and numeric address 68

Recurring 32-bit stores use scaled destinations plus 20. Their values include zero, selectors, scaled values, retained quantities, and fresh memory reads. No single complete object layout is established.

Some interactions read 32-bit words at offsets 0 and 4 from a computed base and pass base plus 12 to dependencies. This does not establish a read at offset 8.

A retained address receives byte value 8 at offset 17, then dependencies run, and the same retained address receives byte value 5 at offset 17. Neither is guaranteed to remain its final value.

The accesses associated with numeric address 68 are distinct:

| Checkpoint | Established interaction |
|---|---|
| First read | After the explicit byte write of 8, a fresh read at address 68 supplies an argument to a dependency. |
| Second read | After intervening dependencies and the explicit byte write of 5, another read at address 68 supplies a separate dependency call. |
| Later read | Much later, a fresh 32-bit value from address 68 is stored at eight times a newly returned 32-bit quantity plus 20. |
| Displaced read | After another dependency group, a 32-bit value is read at address 68 plus a retained computed displacement, then stored at four times another dependency result plus 20. |

The displacement comes from the same returned quantity used for the preceding eight-times-scaled destination: retain its low 30 bits, then logically shift right by 20. It ranges from 0 to 1,023. Thus the displaced read’s numeric start address ranges from 68 to 1,091, subject to the represented address model.

The displaced read accesses address 68 only when the displacement is zero. Even then, it remains a fresh read after dependencies, not reuse of the earlier loaded value. Nonzero displacements need not be aligned.

### Late shift and terminal repetition

A dependency’s 32-bit unsigned result is logically shifted right by 18 and written to the shift-result location before the next dependency. The retained shifted value ranges from 0 to 16,383. A further logical right shift by 19 is consequently zero. This does not establish persistence of the shared assignment across subsequent calls.

Before the terminal loop, a dependency result shifted left by two supplies a byte write selected by a fresh unsigned-byte read at numeric address 1. The shifted result is also retained for the loop’s first high-fragment write.

Each iteration contains five dependency calls before rereading the byte at address 1. It then writes the low byte of the retained value logically shifted right by 22 to the newly read selector plus 17.

Five more dependency calls follow. Results supply a shifted argument within that group and the left-by-two value used by the next iteration. The retained high-fragment source is set to zero.

Therefore the first loop high-fragment write may be nonzero; all later corresponding explicit writes contain zero. Selectors continue to be reread and dependencies continue to run. No termination condition is represented.

## Side effects

The mutation footprint is unbounded by an explicit buffer contract. It includes byte, 16-bit, and 32-bit stores at input-derived, dependency-derived, shared-state-derived, and low numeric addresses.

Repeated writes and fresh reads must remain distinguishable wherever accesses are externally observable. The representation does not establish memory semantics permitting coalescing, caching across checkpoints, or elimination.

Ownership is **documented_only**. No visible operation establishes allocation, retention, transfer, or release. Returned addresses are not established as newly allocated, caller-owned, or valid across later dependencies.

Effects are not transactional. A fault or nonreturning dependency can leave all preceding effects in place.

## Dependencies

Only F-efba0c300a91 has a resolved opaque function ID in the supplied map.

| Document-local opaque reference | Established role | Unknowns |
|---|---|---|
| F-opaque-001 | Entry-state-derived target, called after the initial byte store with two equal shifted arguments. | Identity, full inputs, outputs, preservation, errors, side effects, and return behavior. |
| F-opaque-002 | Population of subsequent indirect dependencies, consumed in represented order. | Individual identities, signatures, additional-register conventions, ownership, lifetime, preservation, and error behavior. |

F-opaque-002 does not mean all later targets are one function or share a contract. Neither reference implies preservation of globals, pointed-to memory, or register-derived state beyond what the represented dataflow explicitly retains.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry precedence.** With first input 3 and incoming byte 0xA7, valid arithmetic and access produce a byte write of 0xA7 at address 6 before F-opaque-001. Its explicit arguments are both 0x3000.

2. **Address multiplication.** With third-input address 0x1000 and fourth input 0x1234, valid computed destinations include initial 16-bit writes at 0x2000 and 0x1000, followed by paired destinations 0x80000 and 0x40000. Both narrowed shifted values are zero. The first paired destination receives four writes of 0x1234 and four of zero, interleaved with the eight writes to the second.

3. **Distinct shared-base samples.** If the three shared-base reads return 1, 2, and 3 in read order, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing one sample for every destination fails this criterion.

4. **Clear does not imply later read value.** If dependencies change the shared working location to 7 before its first later read, the subsequent captured-value store uses 224 under valid 32-bit arithmetic. Substituting the early explicit zero is incorrect.

5. **Shared-selector freshness.** If the three shared-selector checkpoints observe 2, 9, and 4, their immediate direct byte destinations are 19, 26, and 21. The later scaled read uses address 256 from the retained third capture, not address 128 from the first.

6. **Address-68 independence.** If the first two reads at address 68 return different values, their separate calls receive those respective values. If the later returned quantity is 0x00100000, the displacement is 1: the subsequent displaced 32-bit read starts at address 69, not 68.

7. **Narrowing and selector range.** An unsigned-byte selector of 255 gives destination 272. A reached byte store sourced from 32-bit value 0x123456AB writes 0xAB.

8. **Terminal distinction.** Assuming 32-bit wrapping arithmetic, a pre-loop result of 0x00400000 becomes 0x01000000. With selector 2, the pre-loop low-byte write at address 19 is zero; the first loop high-fragment write there is 4. Later corresponding writes are zero if that selector persists. Returning dependencies require continued repetition, not a successful return.

## Uncertainties

The following remain **documented_only**:

- Application purpose, invocation context, and executable-body reconstruction fidelity.
- Complete indirect dependency identities and calling conventions.
- Entry-register and additional-result conventions.
- Signed overflow, pointer widths and conversions, alignment rules, and byte order.
- Physical widths and alias relationships of overlapping named shared storage.
- Whether destinations are ordinary memory, device-like storage, or inaccessible addresses.
- External fault handling, concurrency, interrupts, and asynchronous mutation.
- Allocation, ownership, release, and lifetime behavior inside dependencies.

These unknowns do not erase explicit access checkpoints. They prevent assuming that distinct reads agree or that preceding writes determine values observed after dependencies.

## Evidence

**Established static evidence:** The supplied body represents four positional inputs, width-specific accesses, indirect calls, three shared-base reads, six associated zero stores, five repeated-clear boundaries, the shared working-location lifecycle, three shared-selector checkpoints, distinct address-68 interactions, split wide results, and an unconditional terminal loop.

**Evidence limitations:** Accompanying annotations report removed unreachable regions, overlapping storage symbols, and altered analysis processing. These are provenance limitations, not independent proof of intended runtime semantics.

**Inferred intent:** Initialization-like mutation followed by continuing activity is plausible but unnecessary to this contract.

**Runtime status:** No runtime tests have been performed. Acceptance examples express conditional obligations derived from static evidence, not observed execution.
