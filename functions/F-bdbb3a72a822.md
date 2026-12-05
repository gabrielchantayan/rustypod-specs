<!-- Trusted provenance: F-bdbb3a72a822; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bdbb3a72a822

## Purpose

F-bdbb3a72a822 performs an ordered sequence of indirect calls, shared-storage reads, and computed-address writes, then enters an unconditional repeating call-and-write cycle. No normal return from that cycle is represented.

The established behavior is environment-dependent state mutation, not an operation on a bounded buffer. Numeric address representations are multiplied, shifted, masked, and combined with call results. Some byte values read from memory become numeric write destinations.

Initialization or configuration followed by persistent processing is a plausible interpretation, but is not established. This contract assigns no device, protocol, allocation, or application-level meaning to the accesses.

All later behavior is conditional on earlier calls returning and earlier memory operations succeeding. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four argument positions:

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | No explicit use in the supplied body. |
| Third | 32-bit address representation, presented as a pointer to 16-bit storage | Direct halfword destination and numeric source for scaled addresses and payloads. |
| Fourth | 16 bits | Payload for initial halfword writes. |

Absence of explicit use does not establish that the first two argument locations are irrelevant to the actual entry convention or indirect callees.

Let \(P\) denote the third argument’s numeric address representation. An address such as \(64P\) is a scaled numeric address, not an offset of 64 elements from \(P\).

### Additional consumed state

The body also consumes:

- A 32-bit entry value shifted left by four for the first call.
- A 16-bit entry value shifted left by five for initial halfword payloads.
- An entry control-flow value used to calculate the first indirect target.
- Shared storage sampled at distinct points.
- Additional result-channel values associated with preceding calls.

The ABI, origins of hidden entry state, and meanings of additional result channels are **documented_only** unknowns.

For this contract, shared locations have descriptive labels:

- **Address-seed location:** sampled three times during initial clearing.
- **Control location:** explicitly assigned zero at several phase boundaries.
- **Sampled state location:** assigned zero and read at three later, distinct sampling points.
- **Shared selector location:** read on three occasions to supply address components.
- **Shifted-result location:** receives a call result logically shifted right by 18.

These labels do not assert separate backing storage. The representation warns that shared symbols can overlap. In particular, the sampled state location’s storage width is unknown; conversion into a 32-bit working value does not establish a 32-bit underlying object.

### Outputs, completion, and errors

There is no explicit return value or represented successful completion. Observable outputs are indirect call events and memory writes, including 8-bit, 16-bit, and 32-bit accesses.

No argument validation, error status, rollback, or recoverable failure path is shown. Execution requires executable call targets, compatible calling conventions, accessible addresses, and supported alignment. A fault or nonreturning callee can stop progress after partial mutation.

## Behavior

### Widths and arithmetic

Computed addresses and ordinary working integers are represented in a 32-bit domain. Certain call results are represented as 64 bits; their low and high 32-bit portions are consumed separately.

The following width distinctions apply:

- Halfword writes retain the low 16 payload bits.
- Byte writes retain the low eight payload bits.
- Explicit unsigned-byte reads produce values from 0 through 255.
- Unsigned right shifts are logical.
- High-half extraction selects bits 32–63 of a represented 64-bit result.
- Multiplication and left shifting occur before any subsequent payload narrowing.

Some left shifts and multiplications involve signed representations. Negative operands and overflow prevent assigning unrestricted portable-language semantics. Exact machine overflow, address wrapping, and signed conversion behavior remain **documented_only**. Arithmetic conclusions below are conditional on the represented 32-bit bit-vector interpretation where necessary.

Endianness is not established. A halfword write is one represented 16-bit access, not an asserted sequence of two byte writes.

### Entry calls and initial halfword writes

Four indirect calls precede direct stores:

1. A call receiving \(2P\) and the additional 32-bit entry value shifted left by four.
2. A call with no explicit arguments.
3. A call receiving \(2P\) twice.
4. A call with no explicit arguments.

No explicit read through the third argument precedes the initial writes.

The initial halfword sequence is:

- Write the fourth argument at \(2P\).
- Write the low 16 bits of the additional 16-bit entry value shifted left by five at \(P\).
- Perform eight alternating pairs of writes at \(128P\), then \(64P\).

Within those eight pairs:

- The first four writes at \(128P\) carry the fourth argument.
- The last four writes at \(128P\) carry zero.
- The first write at \(64P\) carries the shifted entry payload.
- The remaining seven writes at \(64P\) carry the low 16 bits of \(128P\).

These are separate access events, including when destinations alias.

### Three initial address-seed samples

Initial shared clearing uses **three separate reads**, not one captured seed:

| Read order | Use of sampled value |
|---|---|
| First | Retained for the later 1,048,576-fold and 524,288-fold destinations. |
| Second | Determines the 32-fold destination. |
| Third | Determines the 64-fold destination. |

The three reads precede the stores. The halfword zero stores then occur in this order:

1. At 64 times the third sample.
2. At 32 times the second sample.
3. At 1,048,576 times the first sample.
4. At 524,288 times the first sample.
5. Again at 1,048,576 times the first sample.
6. Again at 524,288 times the first sample.

The first sample remains captured throughout the four larger-destination stores. Neither identical source location nor absence of an intervening call establishes that the three samples are equal. Read-sensitive storage or external mutation can distinguish them.

### Control clearing and call-driven setup

The control location is assigned zero. Calls follow with explicit zero arguments, earlier return values, shifted return values, and duplicated values. The control location is cleared again during this setup and before the next major phase.

Relevant call dependencies include a returned value passed alongside its eight-bit-left-shifted form, and returned values forwarded with explicit zeroes. Calls without explicit arguments remain observable events and may have hidden inputs or side effects.

A clear does not establish that the shared location stays zero across intervening calls or aliasing writes.

### Call-derived halfword destinations

The next phase derives address seeds from high 32-bit portions of represented 64-bit call results. Several are shifted left by 16 before use.

For a derived address \(A\), destination families include:

- \(2A\).
- \(A\).
- \(A + ((A \mathbin{\&} 0xFFFFFF) \mathbin{\mathrm{logical\ shift\ right}} 14)\).
- \(256A\).
- \(256A\) plus a value returned by intervening calls.

An early group writes zero at \(2A\), zero at the masked-correction destination, a narrowed fourfold address value at \(2A\), and a narrowed 256-fold value at \(A\), in that order.

Subsequent groups use new call-derived addresses and carried halfword payloads. Later groups write at the doubled and corrected addresses, execute intervening calls, then write at the returned-offset destination before writing at the 256-fold base destination.

One offset payload is obtained from a masked bit field shifted left by 15 and narrowed to 16 bits. Other payloads are zero or narrowed shifted addresses. Under a 32-bit bit-vector interpretation, addresses formed by shifting left by 16 have zero low 16 bits; many subsequent narrowed payloads are consequently zero. Their destinations and repeated access events remain significant.

Further writes use a masked-and-shifted address, retained call-result payloads, and alternating large scaled destinations. No bounded object or record layout is established.

### Zero-address writes and additional result channels

After another control clear, calls consume quantities explicitly reduced to zero. The following block contains **twelve halfword zero stores to numeric address zero**:

- Four stores as two doubled-address/base-address pairs.
- Two stores at zero-valued 256-fold and 128-fold destinations.
- Two stores at zero-valued larger scaled destinations.
- Four further stores as two alternating pairs.

No null rejection branch guards these accesses.

After another control clear, a returned address receives halfword zero first at twice its numeric value and then at the address itself.

Four subsequent call groups obtain addresses through additional result channels. The first three groups each perform two repeated doubled-address/base-address zero-writing pairs; the fourth performs one pair. These addresses are not established allocations.

### Byte selection and word-field updates

The sampled state location is assigned a value statically reduced to zero. Its underlying storage width is not supplied.

A lengthy phase then interleaves indirect calls with byte and word operations. A recurring pattern reads an unsigned byte from a computed address and writes at numeric address equal to that byte plus 17. Such destinations lie between 17 and 272 inclusive.

That bound applies only to explicit unsigned-byte selectors. It does not establish the range or storage width of values read directly from the shared selector location.

Byte payloads include low bytes of word reads, shifted call results, extracted fields, and zero. Repeated selectors are fresh reads even when the selector address is unchanged.

Word operations commonly use computed bases plus 20. Bases include fourfold, sixteenfold, and much larger scalings of call-derived values. Payloads include selected bytes widened to 32 bits, scaled results, prior word reads, masked fields, and zero. Similar offsets do not establish one common structure.

Other established details include:

- Paired byte writes at offsets 17 and 1 from a common base, in that order.
- A byte at offset 17 from a retained base written with 8 and later 5, separated by calls.
- Word reads at offsets 0 and 4 from certain bases, followed by calls receiving an address 12 bytes beyond the base.
- Repeated 32-bit reads from numeric address 68, and another from a computed base plus 68.
- A direct byte write at a computed fourfold base plus 28.

### Distinct shared-selector and sampled-state timeline

The following sampling points must remain distinct. Calls and computed writes between them may mutate or alias shared storage.

**First shared-selector sample.** During the long byte-update phase, the shared selector location is read and converted into a 32-bit unsigned working value. A zero byte is written at that sampled value plus 17. Later calls and byte-selector accesses consume derived forms of that captured value. This sample is not a substitute for either later shared-selector read.

**First sampled-state read.** Later, immediately after a computed 32-bit store of a masked-field-derived payload, the sampled state location is read into a 32-bit signed working value. Seven indirect calls intervene before a 32-bit store at a newly returned fourfold address plus 20 receives the captured value shifted left by five. Changes to shared state during those calls do not replace the captured payload.

**Explicit state clearing and second state read.** Much later, after further byte updates and call groups, the sampled state location is explicitly assigned zero. Five indirect calls follow. A returned value determines a fourfold address plus 20, where a 32-bit zero is stored. Only after that computed store is the sampled state location read again, this time into an unsigned 32-bit working value. Neither its earlier clear nor the computed zero store proves that this sample is zero.

**Second shared-selector sample.** Five more indirect calls follow the second state sample. The shared selector location is then read afresh. A byte write at this newly sampled value plus 17 receives the low byte of the captured second state sample.

**Third shared-selector sample.** Nine indirect calls intervene before another fresh read of the shared selector location. A byte at this third sampled value plus 17 receives the low byte of the captured second state sample logically shifted right by 22.

The third selector sample is also retained as a base for a later word read. Five further indirect calls occur before a 32-bit word is read at **64 times that retained sample**. The shared selector location is not freshly sampled for this word access. Calls can change the shared location without changing the already captured base, although they can change memory at the eventual word-read address.

The word just read becomes both the payload and address seed for a 32-bit store at four times that word’s value plus 20.

**Third sampled-state read.** After that computed word store, the sampled state location is read again to form a destination base scaled by **33,554,432**. This is not reuse of either previous state sample. Five indirect calls intervene before a 32-bit store at that captured scaled base plus 20 receives the previously read word.

This timeline establishes sampling and dependency order, not preservation of any shared value by callees.

### Final setup and terminal cycle

Further operations include word copies, byte-selector writes, and assignments of shifted call results. The shifted-result location receives an unsigned 32-bit call result logically shifted right by 18. The resulting working value has at most 14 significant bits; shifting it right by another 19 yields zero.

Near the end, a byte selector is repeatedly read from numeric address 1, with calls between accesses. Additional word stores use computed fourfold or sixteenfold destinations plus 20.

Immediately before the terminal cycle, a fresh byte read from address 1 selects a destination by adding 17. That destination receives the low byte of a call result shifted left by two.

Each terminal iteration then contains:

- Five ordered indirect calls.
- A fresh unsigned-byte selector read at address 1.
- A byte write at selector plus 17, carrying the low byte of an unsigned carried value logically shifted right by 22.
- Five more ordered indirect calls.
- Derivation of the next left-shifted call argument.
- Clearing of the carried payload value to zero.

The first iteration’s payload depends on the value captured before loop entry. Every later represented iteration writes zero for this payload. Selector reads remain fresh, so destinations may change.

There is no represented exit, cancellation check, iteration limit, or return.

## Side effects

Writes are immediate observable events without a transaction boundary. Repeated writes and intermediate payloads cannot be replaced by final memory contents.

Calls may observe or modify shared locations and computed destinations. Distinct address expressions may alias, including numeric address zero. Shared-symbol overlap may affect later samples.

No allocation, release, ownership transfer, or lifetime guarantee is independently established. The third argument and returned or additional-result addresses must not be assumed owned, retained, or released by this function or its callees.

No synchronization, atomicity, memory-barrier, or reentrancy guarantee is established.

## Dependencies

The supplied opaque mapping identifies only F-bdbb3a72a822. External indirect targets have no supplied opaque function IDs; their identities and semantics remain **documented_only**. No dependency IDs are invented here.

Established dependency requirements are executable indirect targets, varying explicit argument counts, and results consumed as 32-bit values, represented 64-bit values, addresses, or additional result-channel contents.

Similar target calculations do not prove identical callees. No callee is assumed to preserve globals, preserve pointed-to memory, return normally, or manage ownership in any particular way.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial intermediate writes.** With fourth argument 0x1234, the eight writes at \(128P\) carry 0x1234 four times, then zero four times. Final zero alone is insufficient.

2. **Initial narrowing.** With \(P=0x100\), the last seven initial writes at \(64P\) carry 0x8000. The first depends on hidden entry state.

3. **Independent seed reads.** If the three initial seed samples are 1, 2, and 3, halfword zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

4. **Retained state payload.** If the first state sample is 3 and subsequent callees change shared state to 7, the later shifted-payload store still receives 96, assuming supported arithmetic.

5. **Post-clear mutation.** If a callee changes the sampled state location after its explicit clear, the second state sample may consume that change. The intervening computed zero store must still occur before sampling.

6. **Independent selector samples.** If the second and third shared-selector samples are 2 and 9, their byte destinations are 19 and 26. Their payloads derive from the same captured second state sample, but use different bit portions.

7. **Retained word-read base.** If the third selector sample is 9, the later word read targets address 576 even if an intervening callee changes the shared selector location.

8. **Fresh final state sample.** If the third state sample is 1, the captured destination for the later word store is 33,554,452. Earlier state samples do not determine that destination.

9. **Byte-selector bound.** An explicit unsigned-byte selector of 255 selects address 272. This bound cannot automatically be applied to the shared selector location.

10. **Nontermination.** If accesses succeed and calls return, terminal processing continues indefinitely. After the first iteration, its repeated byte payload is zero, while destinations may vary.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, function-boundary completeness, and hidden-state origins.
- Signed-overflow, address-wrap, conversion, and alignment behavior.
- Endianness and memory-map semantics.
- Underlying widths of shared locations without declarations, including the sampled state and shared selector locations.
- Callee identities, side effects, preservation, ownership, and termination.
- Additional result-channel validity and lifetime.
- Effects of overlapping shared storage and computed-address aliases.
- Whether zero-address accesses are supported or faulting.
- Intended high-level purpose and unrepresented external interruption behavior.

Notices about removed unreachable material and overlapping symbols limit completeness and layout recovery; they do not establish additional executable behavior.

## Evidence

**Established static evidence:** explicit argument widths; ordered indirect calls; scaled numeric addresses; byte, halfword, and word accesses; three initial seed reads; three shared-selector reads; three later sampled-state reads; retained values across calls; and an unconditional terminal cycle.

**Inferred intent:** staged setup followed by persistent processing is plausible. No acceptance condition relies on that interpretation.

**Evidence limits:** the contract uses only the supplied static representation. No implementation access, dependency inspection, runtime execution, or tests were available. No snapshot hash or independently verified provenance is asserted.
