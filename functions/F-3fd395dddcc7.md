<!-- Trusted provenance: F-3fd395dddcc7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3fd395dddcc7

## Purpose

F-3fd395dddcc7 specifies a routine whose established behavior is an ordered sequence of indirect calls, constructed-address memory accesses, and shared-state updates, ending in an unconditional repeating call-and-write cycle.

No application-level purpose is established. Initialization, configuration, and command processing are possible interpretations, not contractual semantics. Labels attached to shared storage do not establish hardware reset, exception handling, or service invocation.

The observable contract includes separate reads of the same location, retained read results, repeated writes, and calls between accesses. Final memory contents alone do not describe this behavior.

## Interface

### Declared inputs

| Input | Represented form | Explicit use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit reference in the body. |
| Second argument | 32-bit opaque value | No explicit reference in the body. |
| Third argument | Pointer to 16-bit storage, converted to a 32-bit address carrier | Supplies numerical addresses, scaled destinations, shifted values, and call arguments. |
| Fourth argument | 16-bit opaque value | Supplies an early sequence of halfword writes. |

The third argument is not established as a conventional buffer. Scaling its numerical address is distinct from indexing consecutive halfwords. No length, bounds check, or null check is represented.

The first two arguments have no explicit body use, but unresolved dependencies may observe incoming machine state. Their semantic irrelevance is therefore not established.

Additional inputs include incoming continuation state, an incoming byte-sized value, another incoming machine value, indirect-call results, secondary result channels, shared storage, and memory at constructed addresses.

### Outputs and completion

The declared result is void. No normal return is represented.

If the terminal cycle is reached and all subsequent calls and accesses complete, execution continues indefinitely. Faults, nonreturning dependencies, or external intervention can interrupt progress; none constitutes a represented successful return.

### Preconditions

Uninterrupted execution requires callable indirect targets, defined incoming machine state, and permitted memory accesses of the represented widths. Address mappings, alignment rules, calling convention, and instruction-level arithmetic must be supplied by the execution environment.

These requirements are not validated by the routine.

## Behavior

### Widths and address interpretation

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words and integer carriers, and some 64-bit dependency results. A byte store retains eight low bits; a halfword store retains sixteen low bits. Signed annotations do not change the stored bit pattern.

Some 64-bit results are consumed as separate low and high 32-bit portions. This establishes result-channel use, not necessarily a conventional scalar return under the actual ABI.

Unsigned 32-bit arithmetic retains only its represented width. Arithmetic shown through signed integers or pointer conversions does not establish portable overflow behavior. Its instruction-level interpretation remains **documented_only**. Numerical address scaling must not be replaced with unbounded arithmetic or object-relative indexing.

For clarity, shared storage is described below by its access role: the early clearing input, the recurring phase marker, the shared payload, the shared destination base, and the final shared output. These are descriptive roles, not semantic names or guarantees of disjoint storage.

### Opening calls and byte stores

The opening region is a long straight-line sequence of indirect calls. The first target depends on incoming continuation state plus a numerical displacement. Subsequent targets derive from code-associated carriers and displacements. Many calls have no represented argument list; that does not establish absence of implicit inputs or side effects.

Several captured results, shifted left two bits, become arguments to later calls.

Three byte stores interrupt this region:

- The first destination derives from a call result shifted left 23 bits.
- The second and third destinations derive from separate call results shifted left three bits.
- All three stores use the incoming byte-sized machine value.

Immediately after the first store, a call receives two explicit zeros. Immediately after each later store, a call receives the corresponding result shifted left fourteen bits in two argument positions.

No validation branch surrounds these accesses.

### Third-argument halfword sequence

Two call groups receive shifted forms of the third argument and another incoming machine value. Two retained address copies both originate from the third argument; no represented reassignment changes them before the following stores.

The ordered halfword sequence is:

1. Write the fourth argument at twice the third argument’s numerical address.
2. At the original address, write the low sixteen bits of that address shifted left fifteen.
3. At 128 times the original address, write the fourth argument; at 64 times the address, write the fifteen-bit-shift-derived halfword.
4. Perform three more pairs: fourth argument at the 128-times destination, then the low sixteen bits of the original address shifted left seven at the 64-times destination.
5. Perform four final pairs: zero at the 128-times destination, then the same seven-bit-shift-derived halfword at the 64-times destination.

Thus, the 128-times destination receives four writes of the fourth argument followed by four zero writes. Each write remains a separate event.

The fifteen-bit-shift-derived halfword is zero for an even numerical address and 0x8000 for an odd one. That arithmetic does not establish whether an odd halfword destination is accessible.

### Three-read shared clearing sequence

The early shared clearing input is explicitly read three times as a 32-bit value before any of the six following halfword stores. The captures have different uses:

- The **first read** supplies all four destinations in the final two repeated pairs.
- The **second read** supplies the destination scaled by 32.
- The **third read** supplies the first store’s destination, scaled by 64.

The six zero stores occur in this order:

1. At 64 times the third read’s value.
2. At 32 times the second read’s value.
3. At 1,048,576 times the first read’s value.
4. At 524,288 times the first read’s value.
5. Again at 1,048,576 times the first read’s value.
6. Again at 524,288 times the first read’s value.

There is no intervening dependency call between these three reads, but shared-state stability is not established. The accesses must not be collapsed into one read.

A separate shared phase marker is then assigned zero. Further zero assignments to this marker occur between later call and clearing regions. Its storage width and application meaning are not established by the supplied declaration context.

### Call-derived halfword configuration

The next region alternates dependency calls with halfword stores. High 32-bit result portions, shifted left sixteen bits, repeatedly supply address carriers. Low portions and shifted retained values supply later call arguments.

Visible destinations include:

- Twice a carrier.
- The carrier itself.
- The carrier plus its low 24 bits shifted right fourteen.
- 256 times a carrier.
- A dependency-provided displacement added to that 256-times destination.

The displacement-dependent store precedes the direct store at the 256-times destination. Calls occur between some other stores; this is not an atomic transaction.

A 32-bit carrier formed by shifting left sixteen has sixteen zero low bits. Consequently, truncating that carrier, or that carrier shifted left eight or ten more bits, to a halfword gives zero under the represented bit widths.

Not every derived halfword is thereby zero. One value is formed by masking a retained carrier to thirty low bits, shifting right twenty, then left fifteen before halfword truncation. Its retained value can be zero or 0x8000. Its destination also includes a dependency-provided displacement.

Later stores use a carrier’s low 24 bits shifted right eight, and repeated pairs use high-bit-derived destinations. Some values come from truncated dependency results rather than literal zeros.

### Zero-address and result-channel clearing

A later region explicitly sets its numerical address carriers to zero. It then performs twelve consecutive halfword zero stores to numerical address zero, with no dependency calls between those stores.

These are actual represented accesses, not null checks. If the first faults, later operations are not guaranteed.

Subsequent call groups obtain destinations through primary and secondary result channels. They perform further zero halfword writes at a supplied numerical address and twice that address, including repeated pairs. The meaning and validity of secondary channels remain unresolved.

### Byte routing and word-field accesses

Before the large byte-routing region, the shared payload is assigned zero through a 32-bit carrier expression. Calls intervene before its later reads.

Much of this region reads an unsigned byte from a computed location and then writes at that byte’s numerical value plus seventeen. Such destinations range from 17 through 272 inclusive. They are byte-derived addresses, not full-width pointers loaded from the original location.

Source locations include scaled retained carriers plus one. Several routes read from a base plus four and transfer that word’s low byte to a byte-derived destination. Other routes use byte values from earlier accesses to select subsequent source locations. Each explicit reread remains distinct across intervening calls.

Word stores frequently use scaled numerical carriers plus twenty bytes. Values include zero, retained carriers, shifted results, and memory-derived values. Some groups read words at offsets zero and four, route a byte using the first word, and pass an address twelve bytes beyond the same base to a dependency.

Additional direct byte writes target full-width bases plus seventeen and plus one. They are not restricted to the byte-derived destination range. One later direct byte write uses a scaled carrier plus twenty-eight.

These relationships establish access widths and displacements, not a named record layout, allocation boundary, or ownership model.

### Distinct shared payload and destination-base accesses

The shared destination base is first explicitly read during the routing region and used directly as a numerical base for a zero byte write at displacement seventeen. Its captured value also supplies subsequent arguments. After intervening calls, another byte source is read at twice that retained value plus one; the old shared-base capture is not implicitly refreshed.

Later, the shared payload is explicitly read after a call-derived word store. That read is retained across intervening calls and subsequently supplies a word-store value after a five-bit left shift. The destination comes from a later call result scaled by four, plus twenty.

This payload read is not interchangeable with its earlier zero assignment. Nor may it be moved to the later store: the represented store uses the retained earlier read, even if dependencies change shared storage meanwhile.

Farther on, the shared payload is assigned zero again. A sequence of five calls follows, then a zero word store at a call-derived destination. Only after that word store is the payload read again and retained.

After another call sequence, the shared destination base is read afresh. A byte containing the low eight bits of the retained payload read is written at that current base plus seventeen.

Further calls consume the retained payload, including shifted forms. The shared destination base is then read separately again and captured. At that captured base plus seventeen, a byte containing the retained payload shifted right twenty-two is written.

Following another call sequence, this latest destination-base capture—not a new shared-base read—supplies a word-read address scaled by 64. The resulting 32-bit word is retained and written at four times its numerical value plus twenty.

Next, the shared payload is read separately once more and scaled by 2²⁵ to capture a destination carrier. After intervening calls, the previously retained word is written at that captured destination plus twenty.

Accordingly, both shared roles have distinct access events. Earlier zero assignments do not determine later read values, and unknown dependency effects do not erase the explicitly represented ordering or captures.

### Fixed-address word input

Numerical address 0x44 supplies distinct 32-bit reads:

- A direct byte store of eight occurs at a retained full-width base plus seventeen. A subsequent call receives a fresh word read from 0x44.
- Calls intervene. A direct byte store of five occurs at the same retained base plus seventeen. The next relevant call receives another word read from 0x44.
- Much later, after additional routing and shared-state activity, 0x44 is read again to supply a word-store value. Its destination is eight times a newly captured unsigned dependency result, plus twenty.
- Following calls, a separate word is read at a computed displacement from 0x44 and stored at a later call-derived destination scaled by four, plus twenty.

The last displacement is the retained unsigned result masked to thirty low bits and shifted right twenty. It ranges from zero through 1023; the resulting numerical source address ranges from 0x44 through 0x443.

Even when that displacement is zero, this remains a later read, not reuse of an earlier 0x44 value. No alignment check is represented. Aliasing with preceding byte or word writes is not excluded.

### Final preparation and terminal cycle

Near the end, an unsigned 32-bit dependency result is shifted right eighteen. The result, bounded by 0x3FFF, is assigned to the final shared output and passed to dependencies. Its further right shift by nineteen is necessarily zero.

A later dependency result is separately shifted right eighteen. It supplies further arguments, including another necessarily zero nineteen-bit right shift. Additional word stores use retained byte-derived values, zeros, and scaled results.

For terminal preparation, a retained numerical carrier is explicitly zero. A dependency result shifted left two becomes the initial outgoing value. An unsigned byte is read from numerical address one, and the outgoing value’s low byte is written at that byte-derived base plus seventeen.

Each terminal cycle contains:

- Five indirect calls, beginning with the current outgoing value and the current byte-derived base shifted left eighteen.
- A fresh byte read from numerical address one.
- A byte write at the newly read value plus seventeen.
- Five more indirect calls, beginning with a captured result shifted left two.

The last captured result of the second group, shifted left two, becomes the next outgoing value.

The first in-cycle byte write stores the low eight bits of the initial outgoing value shifted right twenty-two. At the cycle boundary, the retained source for this byte value is set to zero. Every subsequent in-cycle byte write therefore stores zero, while outgoing call values continue to depend on new results.

The address-one byte is reread every cycle. The next cycle’s first call uses the most recently captured byte-derived base; it does not perform an additional read before that call.

## Side effects

Established effects are ordered indirect calls, explicit memory reads, and byte, halfword, and word writes. No rollback, locking, transaction, retry, or error-reporting mechanism is represented.

Repeated reads and writes remain distinct events. Equal values or coincident destinations do not justify merging accesses.

Aliasing is not excluded between constructed destinations, shared storage, dependency-visible memory, and fixed numerical addresses. Endianness matters for overlapping mixed-width accesses but is unresolved.

No explicit allocation or release is identifiable. Dependencies may allocate, release, or mutate storage; no ownership transfer, lifetime extension, or preservation guarantee follows from the body.

Completed effects are not represented as undone after a later fault or nonreturning call.

## Dependencies

F-3fd395dddcc7 is the only supplied opaque function identity. No other dependency has a resolved opaque identity, and no indirect call is established as recursive.

Indirect dependencies are therefore **documented_only**, distinguished by call occurrence and execution order rather than invented identities. Their results supply later arguments, address carriers, displacement values, and primary or secondary result channels.

No unresolved dependency is assumed to preserve globals, pointed-to storage, machine registers beyond established captures, or memory ownership. Calls with no explicit argument list are not established as input-free.

## Acceptance examples

These are conditional static examples, not runtime tests.

1. **Early value and repetition.** With fourth argument 0xABCD and accessible noninterfering destinations, the 128-times destination receives four 0xABCD halfwords followed by four zeros. Reporting only the final zero omits required events.

2. **Three changing clearing reads.** If the first, second, and third clearing-input reads yield 1, 2, and 3, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, subject to valid address interpretation and access.

3. **Retained payload.** If the first later payload read yields 3, and a dependency then changes the shared payload to 9, the associated five-bit-shift word store uses 96, not 288.

4. **Separate base captures.** If the later destination-base reads yield 0x1000 and 0x2000, their byte destinations are respectively 0x1011 and 0x2011. The subsequent 64-times word-read address uses the second capture: 0x80000.

5. **Fresh scaled payload read.** If the separate payload read used for 2²⁵ scaling yields 1, its later word-store destination is 0x02000014, regardless of earlier payload captures.

6. **Changing fixed input.** If successive reads of 0x44 yield different words, the calls following byte values eight and five receive their respective fresh words. The later word store uses its own subsequent read.

7. **Computed fixed-input displacement.** If the retained unsigned result is 0x00300000, the masked-and-shifted displacement is three. The later word source is 0x47; execution requires that access to have a defined outcome.

8. **Zero-address clearing.** If numerical address zero permits halfword writes, all twelve stores remain required events. A fault on the first does not imply execution of the remainder.

9. **Terminal truncation and continuation.** An initial outgoing value of 0xC0000000 produces a first in-cycle shifted value of 0x300, whose stored byte is zero. Later in-cycle values are also zero. Completing a cycle leads to another cycle, not a return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and semantic interpretation of shared state.
- Actual callable boundary, ABI, hidden inputs, and secondary result conventions.
- Identity and behavior of indirect dependencies.
- Actual pointer width and instruction-level signed arithmetic behavior.
- Memory mapping, alignment, endianness, and fault handling.
- Undeclared widths and overlap relationships of symbolic shared locations, particularly the phase marker and destination-base input.
- Concurrency, interrupts, reentrancy, and external mutation.
- Ownership and lifetime of accessed storage.
- Behavior outside the represented reachable body.

Initialization-oriented intent is an inference only. No validated-buffer, cleanup, recovery, or successful-return guarantee follows from it.

## Evidence

Established evidence is limited to the supplied static representation: explicit access widths, three ordered clearing-input reads, retained shared-state captures, separate fixed-address word reads, indirect calls, repeated stores, and an unconditional terminal cycle.

Annotations report removed unreachable regions and overlapping symbolic storage. These constrain confidence in the reconstructed interface; they do not establish additional semantics.

No dependency bodies, memory map, ABI specification, caller contract, or runtime observations were supplied. No runtime tests have been performed. Arithmetic examples are conditional consequences of represented widths and ordering, not execution evidence.
