<!-- Trusted provenance: F-f955a7efc6b6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f955a7efc6b6

## Purpose

F-f955a7efc6b6 is an incompletely recovered, state-mutating operation. The supplied static representation shows arithmetic on 32-bit values, indirect dependency calls, byte-directed memory writes, wider memory transfers, a software interrupt, and an explicit write to shared global storage.

No application-level purpose is established. In particular, the evidence does not justify classifying this operation as initialization, serialization, allocation, device control, or cleanup. Repeated offset-based accesses suggest structured state manipulation, but that is inferred intent, not a known data model.

This contract describes the visible effects in their recovered order. It does not certify that the entire displayed sequence is executable: recovery warnings identify invalid instruction data, and the displayed endpoint is not a normal return.

## Interface

### Explicit inputs and result

The recovered interface has three 32-bit input slots:

| Input | Established use |
|---|---|
| First input | No direct use appears in the recovered body. |
| Second input | No direct use appears in the recovered body. |
| Third input | Treated as unsigned; its lower 30 bits are shifted right by seven to produce the first stored value. |

The absence of direct uses of the first two inputs does not prove that they are irrelevant to machine-level execution. The first indirect call has an incompletely established calling context.

No result value or normal completion status is established. The recovered interface declares no return value, and the visible sequence ends at invalid instruction data.

### Implicit inputs

Execution also depends on:

- An incoming machine-state word used both as an address and as an unsigned value shifted right by nine.
- An incoming control-context value used to form the first indirect call target.
- Primary and secondary results from indirect calls.
- Memory reached through computed addresses, byte selectors, and loaded 32-bit words.
- Shared storage whose full layout and overlap with other symbols are unknown.

These are material preconditions, not optional implementation details. The three explicit arguments alone do not determine the operation’s effects.

### Widths and memory interpretation

Visible accesses have widths of 8, 16, and 32 bits. Some dependency results are represented as 64-bit quantities, subsequently separated into low and high 32-bit halves.

Byte stores retain the low eight bits of their source. The single halfword store retains the low 16 bits. A 32-bit load followed by a byte store therefore transfers the numerical low byte, not necessarily the first byte in memory; byte order is not established.

The notation below uses descriptive mathematical labels, not source identifiers. “Scaled-word destination for value \(x\)” means address \(4x+20\). “Byte-directed destination for base \(b\)” means: read an unsigned byte at address \(b+1\), then write one byte at that byte’s value plus 17.

Address arithmetic appears to use a 32-bit machine model. Conclusions requiring wraparound are explicitly conditional on that model. Signed-looking multiplications and left shifts in the supplied representation do not independently establish portable signed-arithmetic semantics.

## Behavior

### Entry and initial propagation

Let the initial derived value be the third input masked to 30 bits and logically shifted right by seven. It lies between zero and 8,388,607 inclusive.

The first visible effect is a 32-bit write of that value to its own scaled-word destination. No validation or dependency call precedes this write.

An indirect call then receives the derived value in its first, second, and fourth displayed argument positions, with the original third input in the third position. Following another call, a further call receives three copies of the incoming machine-state word shifted right by nine.

A later dependency result selects another scaled-word destination, where the initial derived value is stored. Subsequent calls receive scaled forms of returned values. Another returned index produces a 32-bit write at sixteen times the index plus 20, storing four times that index.

After further calls, a returned word selects a scaled-word destination receiving bits extracted from the preceding four-times-index value: mask to 30 bits, then shift right by 20.

No visible check constrains these returned indices before address formation.

### Initial byte-directed updates

The operation next reads a byte at the incoming machine-state address plus one. At the corresponding byte-directed destination it writes the low byte of twice the most recent returned word after masking that word to 30 bits.

Dependencies run between this write and the next selector read. The selector is read again, and the next write contains the low byte of the masked returned word shifted right by 21. The newly read selector is also retained for a later argument shifted right by one.

The returned word is separately masked to 30 bits and shifted right by eight to form a new base. After more calls, the operation performs two zero-valued byte-directed writes through that base, with dependency calls between them. Each occurrence reads its selector anew.

These are ordered accesses, not a single final assignment. A dependency may change the selector, the destination memory, or other shared state between occurrences.

### Wider result propagation and repeated word writes

A subsequently captured dependency result is shifted right by nine to form a base used later. Other dependencies provide two-word results. One such result is forwarded as:

- Its low word shifted left by two.
- Its high word unchanged.
- Its low word shifted left by 29.

Another two-word result is passed onward with an address of local stack storage and a repeated copy of its low word. The extent and lifetime requirements of that stack argument are unknown.

The captured low word is then written to a scaled-word destination selected through a secondary call result. It is later written to another scaled-word destination selected through a primary result.

At the base formed by shifting the earlier captured result right by nine, offset 52 receives two consecutive 32-bit writes: first four times a returned index, then eight times that index. There is no displayed call between these stores.

At eight times that index plus 52, another dependency-derived value shifted left by two is written twice consecutively. The duplicate writes are part of the visible trace.

A byte-directed write through the eight-times-index base then receives the low byte of the index masked to 29 bits and shifted right by 19. After additional dependency activity, another byte-directed write through that base stores zero.

A later dependency result is stored:

1. As a 16-bit value at four times the earlier shifted base plus 20.
2. As a full 32-bit value at a dependency-selected scaled-word destination.

Further calls propagate scaled indices through additional 32-bit stores. The visible patterns include storing four times an index at sixteen times that index plus 20, and copying that scaled value to another returned-index destination.

### Selector snapshots and self-referential stores

An index from this propagation is multiplied by 524,288 to form a retained base. Through this base, a byte-directed destination first receives the low byte of another dependency result shifted left by two.

After intervening calls, the selector is read again. Zero is written at the resulting byte-directed destination. This selector value is then retained across additional calls and used for two 32-bit stores:

- The selector itself at selector plus 104.
- The selector itself at four times selector plus 20.

A dependency receives the selector in three displayed positions, with zero in another. Later returned indices receive copies and scaled derivatives of this state.

The retained base is subsequently used for another pair of byte-directed updates. The first stores the low byte of a newly returned word shifted left by two. The second, after calls and a fresh selector read, stores the low byte of that word masked to 30 bits and shifted right by 20.

That second selector is retained. Its value is written at selector plus 104, while four times selector plus 20 receives the earlier returned word shifted left by two. Following more calls, the latter destination receives the retained selector shifted right by two. The earlier byte snapshot, rather than an additional selector read, supplies this value.

### Additional scaling, subtraction, and clearing

Later dependencies select destinations receiving:

- Four times a returned index at four times that index plus 36.
- Eight times a retained selector at four times an index plus 20.
- A reduced index at that reduced index plus 36.
- Four times another index at the reduced index plus 20.

One secondary result supplies an index whose scaled-word destination receives that index shifted left by 18. A dependency then receives a subtraction involving a scaled primary result and a retained selector. No range check or underflow check is visible.

Further stores use multiples of 262,144 and 1,048,576, and subsequent calls exchange both halves of two-word results.

The retained byte-directed base is then used for a sequence of writes separated by calls: a low-byte left-shifted result, a masked right-shifted portion of that result, and several zero writes.

The operation issues a software interrupt with immediate value 168. No interrupt result handling is established. The subsequent behavior is conditional on the interrupt returning control to the displayed continuation.

### Post-interrupt state changes

After the interrupt, additional byte-directed zero writes occur. A newly derived base comes from a returned index shifted left by two and then logically shifted right by two. Under 32-bit bit-vector semantics, this clears the index’s top two bits; it does not necessarily reproduce the original index.

The operation explicitly clears a named shared global storage location. Its width and full aliasing relationships are not established.

It then performs several transfers from offset 116 to offset one:

- Read a 32-bit word at a computed base plus 116.
- Write that word’s low byte at the same base plus one.
- In some occurrences, pass the loaded word to a dependency.
- In another occurrence, load the offset-116 word again before passing it onward.

The repeated load matters if the region is volatile or externally mutable. No snapshot guarantee is present.

A captured offset-116 word is also written to a scaled-word destination chosen through a secondary result. Another returned-index destination is explicitly set to zero.

### High-bit-derived addressing

Later processing extracts a high byte from a 32-bit word at a computed base plus 20. That byte becomes a base for further byte-directed writes: first a shifted result’s low byte, then a masked right-shifted portion of that result.

Another returned result supplies a byte written directly at a shifted base plus 15 and also through a selector read from a much more strongly scaled address. Later calls are followed by another masked right-shifted byte-directed write and repeated zero writes.

Some address expressions collapse under 32-bit wraparound. In this portion, a base first shifted left by 19 is masked to 22 bits and shifted left by eight. Multiplying the resulting value by either 524,288 or 1,048,576 produces zero modulo \(2^{32}\). Consequently, some displayed selector reads become reads from address one, and some subsequent writes use destinations derived from that low-address byte.

These consequences are conditional on the recovered arithmetic accurately describing execution. They must not be replaced with an assumed conventional object layout.

### Final propagation and termination boundary

The remaining visible sequence includes:

- More offset-116 word loads followed by low-byte writes at offset one.
- A 32-bit load at offset four whose value is shifted right by 22.
- A masked nine-bit portion shifted left by 21 and supplied to a dependency.
- Stores of larger shifted forms to returned-index destinations.
- Byte writes at offsets one, seven, 13, and 17.
- Word writes at offsets 20, 36, and 52.
- A direct byte write to absolute address 17.
- A direct byte write to absolute address 13, followed later by a write of 192 to that same address.

One late dependency receives a doubled byte selector and constants 152 and 608. These constants do not establish a memory extent, allocation size, or data-format length.

The final portion again propagates two-word dependency results, writes derived words through selected indices, performs byte-directed low-part and high-part updates, and clears byte-directed destinations through scaled bases.

No explicit conditional branch or loop is visible in the recovered body. Calls and the software interrupt may nevertheless prevent later actions from occurring. The displayed endpoint identifies invalid instruction data; successful return, a deliberate application-level halt, and any continuation beyond that boundary remain unestablished.

## Side effects

All displayed direct writes are externally relevant unless the execution environment proves otherwise. In particular:

- Consecutive overwrites and identical duplicate stores are not removable from an observational contract.
- Byte selectors are zero-extended address components, not established pointers to ordinary objects.
- A selector-based destination lies between addresses 17 and 272 inclusive.
- Word and halfword accesses can overlap byte-directed storage.
- Distinct address formulas may alias.
- Calls may modify storage before the next direct read or write.

There is no visible transaction, rollback, bounds validation, null rejection, allocation failure handling, or error-status protocol.

No direct allocation or release operation is established. Ownership of reachable memory remains unknown. The stack address passed to a dependency does not establish whether that dependency retains it, and callers must not infer safe retention.

Faulting reads, writes, unresolved calls, or interrupt behavior may stop execution after earlier effects have occurred.

## Dependencies

Only F-f955a7efc6b6 has a supplied opaque function identity. The other call targets are unresolved; no dependency IDs can be assigned from the provided map without inventing provenance.

The static representation establishes these dependency interactions:

| Interaction | Established information | Unknown contract |
|---|---|---|
| Indirect calls | Repeated calls with displayed argument counts ranging from zero to four | Actual signatures, identities, side effects, and return behavior |
| Primary results | Used as words, indices, addresses, and scaled values | Valid ranges and ownership |
| Secondary results | Used for addresses, stores, and forwarded arguments | Calling-convention meaning and validity |
| Two-word results | Low and high 32-bit portions are separately consumed | Whether these represent integers, pairs, or machine registers |
| Stack-address argument | Local storage address is passed alongside result words | Accessible extent, initialization requirements, and retention |
| Software interrupt | Immediate value 168 is issued | Service meaning, register effects, memory effects, and resumption |

No dependency is assumed to preserve globals, selectors, memory, or ownership. Displayed calls with no arguments do not prove independence from implicit machine state.

## Acceptance examples

These are conditional static acceptance examples. They are not runtime test results.

1. **Initial masking.** For a third input of zero, the first visible write stores a 32-bit zero at address 20. With a third input of hexadecimal FFFFFFFF, the initial derived value is 8,388,607 and its destination is hexadecimal 02000010.

2. **Ignored input bits.** Third-input values differing only in their top two bits or low seven bits produce the same first store. Whole-operation equivalence is not implied: the original third input is passed to the first displayed dependency.

3. **Byte-directed addressing.** If a relevant selector read yields 200, the following byte-directed write targets address 217. It does not target the original base plus 17.

4. **Fresh selector reads.** If an intervening dependency changes a selector from 200 to 201, a later occurrence that rereads it targets address 218. An occurrence using a retained snapshot continues using 200.

5. **Ordered overwrites.** For the two consecutive writes at the shifted base plus 52, an observer sees the four-times-index value before the eight-times-index value. Checking only the final memory value is insufficient.

6. **Width truncation.** A 32-bit value of hexadecimal 12345678 transferred from offset 116 to offset one produces a byte value of hexadecimal 78. The halfword store of that value produces hexadecimal 5678.

7. **No ordinary null rejection.** A zero-derived address component may lead to low-address accesses. Acceptance must not introduce an early null-return policy absent from the visible sequence.

8. **Interrupt non-resumption.** If interrupt 168 does not resume the continuation, none of the later displayed writes is required to occur.

9. **Completion boundary.** Reaching the final invalid-instruction boundary is not evidence of a successful API return.

## Uncertainties

The following remain **documented_only**:

- Whether the recovered instruction stream accurately represents executable control flow.
- The application-level purpose and data model.
- Exact calling convention, implicit inputs, and secondary-result interpretation.
- Signed overflow and address-wrap semantics beyond the apparent 32-bit model.
- Byte order, alignment requirements, and memory accessibility.
- Whether low addresses denote mapped storage, device registers, or recovery artifacts.
- The width and overlap of the explicitly cleared global.
- Dependency effects, memory ownership, stack-pointer retention, and failure behavior.
- Interrupt semantics and any continuation beyond the recovered endpoint.

Repeated scaling and fixed offsets suggest a structured representation, but no field names, object ownership rules, or allocation semantics are established.

## Evidence

This contract uses only the supplied static representation for F-f955a7efc6b6. Established observations include access widths, explicit masks and shifts, displayed memory-access order, indirect-call argument relationships, the interrupt immediate, shared-storage writes, and the invalid-instruction termination boundary.

The supplied warnings materially limit confidence in the recovered control flow. Comments and inferred types are not treated as independent proof of runtime semantics.

No implementation access, dependency inspection, runtime execution, smoke run, or tests have been performed. Acceptance examples are conditional consequences of the static evidence, not observed execution results.
