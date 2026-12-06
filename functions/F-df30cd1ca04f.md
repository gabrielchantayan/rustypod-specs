<!-- Trusted provenance: F-df30cd1ca04f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-df30cd1ca04f

## Purpose

**Established static evidence:** F-df30cd1ca04f performs an ordered sequence of indirect calls, four-byte memory accesses, byte accesses, and arithmetic that determines addresses and payloads. A substantial initialization sequence precedes an overflow-controlled loop. If that loop exits, an intervening sequence reads a global word and leads into an unconditional repeating loop.

The loops are sequential, not nested. Returning dependencies and successful memory accesses do not, by themselves, establish that the first loop exits.

No domain-level purpose is established. Allocation, serialization, device initialization, collection traversal, and cleanup are not supported interpretations without additional evidence.

**Inferred intent:** Call-separated writes may participate in a state-publication protocol. This does not establish object types, ownership, synchronization, or preservation of published contents.

## Interface

### Explicit inputs

| Argument | Displayed width | Established use |
|---|---:|---|
| First | 32 bits | Payload of the initial four-byte store. |
| Second | 32 bits | Determines the initial store address and is passed to the first dependency. |
| Third | 32 bits | No explicit use is displayed. |
| Fourth | 32 bits | Shifted left by 25 for the later store to the initial destination. |

The unused third argument does not establish that the actual calling convention disregards it.

### Additional execution inputs

Behavior also depends on:

- An incoming base for a word read at offset 0x14.
- Another incoming base for a byte read at offset 1.
- Incoming continuation state used to calculate the first indirect-call target.
- Incoming overflow state used by the first loop’s continuation condition.
- A global 32-bit word read between the loops.
- An auxiliary result register forwarded within the unconditional loop.
- Dependency results, including displayed 64-bit results.
- Memory contents at every reached read address.

These inputs are not fully described by the four explicit arguments.

### Outputs and termination

No return value or normal return is displayed.

If initialization completes, the overflow-controlled loop executes at least once. It may repeat indefinitely. If it exits and the transition completes, execution enters the unconditional loop, whose completed iterations always lead to another iteration.

A dependency may not return. An unsupported access may prevent progress. No success result or completion notification is established.

### Preconditions and errors

Each reached memory access and indirect-call target must be supported by the execution environment. Applicable alignment and calling-convention requirements must hold.

No explicit argument validation, null check, address-range check, arithmetic-error report, exception handler, or recovery path is displayed. Platform fault behavior and dependency error behavior are **documented_only**.

## Behavior

### Widths, arithmetic, and addressing

Byte reads produce unsigned values from 0 through 255. Byte writes retain the low eight bits. Word reads and writes transfer four bytes. Displayed 64-bit results are separated into low and high 32-bit halves.

Numerical simplifications below assume a **32-bit bit-vector interpretation**: additions, multiplications, and left shifts retain their low 32 bits. This interpretation is conditional; the supplied representation does not independently establish complete machine arithmetic semantics, particularly for expressions displayed with signed types. Right shifts applied to unsigned words are logical.

Recurring address constructions are:

| Description | Address |
|---|---|
| Ordinary word slot | 0x14 plus four times a supplied value |
| Expanded word slot | 0x14 plus sixteen times a supplied value |
| Selector source | A supplied base plus 1 |
| Byte-selected destination | 0x11 plus an unsigned selector byte |
| Linked-field accesses | A supplied base plus 0x24 or 0x74 |

These names describe calculations, not validated arrays or object layouts. A byte-selected destination lies between 0x11 and 0x110 inclusive; no separate buffer base is added. Some word addresses instead use multipliers of 64 or 4,096. Selector-source bases may involve multipliers of 1,024 or 16,384.

Address wraparound, overlapping accesses, and aliasing are relevant. Endianness, alignment requirements, and special address-space effects remain unresolved.

### Initial publication and replacement

The first visible memory operation writes the first argument to the ordinary word slot selected by the second argument.

Next, the function reads a word from the first hidden base at offset 0x14 and retains that word shifted left by one. This read precedes the first indirect call.

Five indirect calls follow. The first receives the second argument; the remaining four display no explicit arguments. The fifth call supplies a result subsequently shifted left by two.

Before passing that shifted result onward, the function writes the fourth argument shifted left by 25 to the initial destination. Under 32-bit arithmetic, only the fourth argument’s low seven bits affect this replacement payload.

The established ordering is therefore:

- Initial store.
- Hidden-base word read.
- Five intervening indirect calls.
- Replacement store.
- A later call receiving the shifted fifth result.

The function performs no intervening explicit store to the initial destination. **The dependencies may nevertheless overwrite, invalidate, release, or otherwise affect that destination.** The initial value is not guaranteed to remain there until the replacement.

There is no explicit rollback of the initial store in the displayed function. This does not constrain dependency behavior or guarantee persistence of the stored contents.

### Four call-separated word-update groups

Four subsequent groups write an initial payload to an expanded word slot and later write a replacement to the same calculated address:

| Group | Destination selector | Initial payload | Replacement payload |
|---|---|---|---|
| First | A dependency result | Four times that result | Eight times the original hidden-base word |
| Second | A later result | Four times that result | That result shifted left by four |
| Third | Low half of a 64-bit result | Four times that low half | That low half shifted left by seven |
| Fourth | A later result | Four times that result | That result shifted left by six |

Each group includes five calls between its two writes. The calls may observe or change memory; the table specifies explicit stores, not continuous occupancy of the destination.

Some calls receive a freshly read ordinary-slot word shifted left by one. In the third group, one call receives four arguments: the low half shifted left by seven twice, the low half shifted left by 29, and the high half shifted left by twelve.

A repeated address or coincident payload does not eliminate either explicit write.

### Early byte-selected updates

The next region interleaves calls, selector reads, and byte writes.

The first selector is read at offset 1 from the second hidden base. Its selected destination receives the low byte of four times a dependency result.

After five further calls, another selector is read at offset 1 from that scaled result. Its destination receives the low byte of the original result masked to 30 bits and shifted right by 20. Only original bits 20 through 27 reach the byte destination.

Subsequent operations include:

- Reading a selector at 1 plus 16,384 times a dependency result, retaining the selector, and clearing its selected destination.
- After calls, reading another selector and writing the low byte of the retained selector shifted left by three.
- After more calls, reading a selector afresh and clearing its selected destination.
- Using this newly retained selector shifted left by 25 as a later selector-source base.
- Publishing extracted fragments and zeros through subsequent fresh selector reads.

One selector base is explicitly zero and is then multiplied by 1,024 without an intervening displayed reassignment. Under the conditional arithmetic interpretation, reads using that base access address 1.

Later bases and fragment payloads also derive from fixed literals. They are not necessarily dependency-returned addresses. Their domain meaning is unknown.

A repeated selector-source address still requires a new read where displayed. Calls can change its contents between reads.

### First scaled-zero decision

A dependency result is shifted left by two, and the shifted result is tested for zero.

- **Zero:** The carried word remains unchanged, and a separate fragment state remains zero.
- **Nonzero:** The shifted result replaces the carried word, and the fragment state is derived from a fixed literal.

Under 32-bit arithmetic, the carried word before this decision is 0x632C0000. A later byte publication derived from the fragment state has payload zero on the zero path and 0xC0 on the nonzero path.

The test is on the scaled result. A nonzero original result may become zero after scaling and therefore select the zero path.

### Second scaled-zero decision and dependency selection

After additional calls and a byte publication, another result is multiplied by four and tested for zero. This decision changes explicit writes, carried data, the argument pair for a later call, and that call’s target.

| Distinction | Scaled result zero | Scaled result nonzero |
|---|---|---|
| Branch-specific word stores | None | Scaled result written first to its expanded slot, then to an ordinary slot selected by a newer result |
| Carried word | Retained | Replaced by the scaled result |
| Pair supplied to the common-path call | Two zero halves | Low and high halves of a branch-specific 64-bit result |
| Retained target anchor | Pre-branch anchor | Different anchor installed in the branch |
| Selected dependency | F-000000000002 | F-000000000003 |

The nonzero branch includes calls between its publications. Its final branch-specific call receives four times the newer result and supplies the 64-bit pair.

Both common-path targets are formed by adding 0xFFE to their respective retained anchors. The nonzero-path target is 0x90 higher than the zero-path target.

These are distinct calculated entry addresses even if the supplied pairs happen to match. Different addresses do not establish different underlying implementations.

### Linked-field accesses and preparation for the first loop

Following the selected common-path call and further calls, another result is shifted left by 29.

The function then:

- Writes a calculated word at offset 0x24 from a fixed-derived base.
- Reads a word at offset 0x74 from that base.
- Passes the read word and the shifted result to a dependency.
- After further calls, writes the carried word at offset 0x24 from the previously read word.
- Reads offset 0x74 from that same word and passes the new read onward.

Under 32-bit arithmetic, the first offset-0x24 payload is zero because of cumulative left shifts. The write is still an explicit event. The first offset-0x74 result subsequently serves as an address base; no ownership model follows from that use.

Further preparation includes:

- Two call-separated stores of the same shifted result to one expanded slot.
- Additional expanded-slot and ordinary-slot publications.
- A store at 0x14 plus 64 times an earlier result, with that result shifted left by 30 as payload.
- A word read from an ordinary-slot-derived address.
- After intervening operations, a second word read at 0x14 plus the first read word shifted right by 22.

The second lookup does **not** multiply its shifted value by four. Its low byte is published through a selector. The second word shifted right by 22 becomes the initial payload state for the overflow-controlled loop.

### Overflow-controlled loop

This loop executes at least once.

Each iteration performs calls interleaved with three byte-selected writes:

1. A fresh selector is read and retained. Its destination receives the current payload’s low byte.
2. After calls, another freshly read selector chooses a destination to clear.
3. After further calls, another freshly read selector chooses a destination to clear.

The first retained selector is also supplied to a dependency. The two later selector reads do not replace that retained value.

Near the iteration’s end, a returned value shifted left by two is retained for later use. The payload and another carried scalar are explicitly cleared.

Continuation depends on the displayed incoming overflow condition. No reliable update to that condition is established by the representation. Its evolution and the practical iteration count remain **documented_only**; no counter, returned-zero condition, or data boundary may replace this condition.

If another iteration occurs, its payload write is zero because the previous iteration cleared the payload state. All selector reads still occur afresh. The retained anchor used for the iteration’s first call differs between initial entry and subsequent iterations.

### Transition between loops

Only after the overflow-controlled loop exits does the function:

- Write the latest shifted result at 0x14 plus 4,096 times the first retained selector from the last completed iteration.
- Read the global 32-bit word.
- Execute additional calls.
- Obtain the initial destination state for the unconditional loop.

The global read occurs once in this transition. If the first loop never exits, neither that read nor the unconditional loop is reached.

### Unconditional repeating loop

Each iteration begins by writing a word at the current destination state plus 0x14. It then reads a word at 0x14 plus the carried lookup state shifted right by 22.

The remaining observable phases, with intervening indirect calls, are:

- Obtain a 64-bit result, scale its low half by four, and publish the low byte of the opening lookup word shifted right by 22 through a selector.
- Pass the high half onward, then clear a freshly selected destination.
- Publish a newly scaled result at a 4,096-scaled address and, later, at an ordinary slot selected by a newer result.
- Obtain further split results and publish an extracted fragment through a selector whose source uses a 16,384-scaled base.
- Perform further selected clears, including fresh reads from unchanged selector-source addresses.
- Publish a result-derived value shifted left by fourteen at another 4,096-scaled address and later at an ordinary slot.
- Publish another fragment, perform further selected clears, and perform another 4,096-scaled publication followed by an ordinary-slot publication.
- Perform two sequences that write four times a result to its expanded slot and later write the same payload to an ordinary slot selected by a newer result.
- Clear two direct byte locations, first a retained base plus 0x11 and then that base plus 1. After intervening calls, repeat that ordered pair.
- Publish another word to an expanded slot and perform a masked-and-shifted word lookup.
- After further calls, clear an ordinary word slot selected by a newer result.
- Publish the low byte of a result shifted left by two through a selector. After calls, read the selector source afresh and publish a fragment of the unscaled result.

The direct-clear base is a result shifted left by 30. Under 32-bit arithmetic it has four possible values. These direct clears do not read selectors.

The later lookup address is 0x14 plus a dependency result masked to 30 bits and shifted right by 20; there is no additional word scaling.

At the back edge:

- The carried lookup state is explicitly reset to zero.
- The final retained selector becomes the next opening destination state.
- A retained dependency result shifted left by two becomes the next opening payload.
- Other retained state determines the next opening call argument and selector-source addressing.

Consequently, the second and subsequent iterations perform their opening lookup at address 0x14. They do not reread the global word. There is no exit test.

## Side effects

Direct effects are ordered memory reads, word writes, byte writes, and indirect calls. Calculated addresses may alias one another, the global word, dependency-visible memory, or other address-space contents.

Required ordering includes:

- The initial store before the hidden-base read and first call.
- Every selector read before its associated selected write.
- Explicitly repeated writes on both sides of intervening calls.
- Fresh post-call reads after those calls.
- Each direct offset-0x11 clear before its paired offset-1 clear.
- The global read after first-loop exit and before second-loop entry.

A completed write is an event in the execution prefix, not a guarantee about later memory contents. Dependencies may overwrite the same location, restore an earlier value, invalidate an address, or otherwise alter observable state. No explicit rollback protocol appears in this function.

No atomicity, barrier, transaction, synchronization, allocation, release, reference-count operation, or ownership transfer is established directly. Dependency ownership and lifetime effects remain unknown.

## Dependencies

Only F-df30cd1ca04f has an authoritative supplied function identity. The following opaque IDs are documentation-local:

| ID | Meaning |
|---|---|
| F-000000000001 | Unresolved indirect-call sites other than the distinguished pair; not a claim that all share one target |
| F-000000000002 | Common-path target selected by the second scaled-zero decision’s zero path |
| F-000000000003 | Common-path target selected by its nonzero path |

Targets are calculated from incoming continuation state or retained fixed anchors plus offsets. Calls display zero through four explicit arguments and may supply 32-bit or 64-bit results. One call forwards an auxiliary register whose producer is not fully established.

Actual signatures, implicit inputs, memory effects, global preservation, termination, and ownership behavior are **documented_only**.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Initial ordering:** A supported initial store occurs before the hidden-base word read and first dependency call.

2. **Dependency mutation:** If an intervening dependency changes the initial destination and returns, the initial value need not remain present. If execution reaches the later replacement store with a supported destination, that store writes the fourth argument shifted left by 25.

3. **Replacement width:** Under 32-bit arithmetic, fourth-argument values 1 and 128 produce replacement payloads 0x02000000 and zero.

4. **Byte selection:** Selector 0xA5 selects address 0xB6. Four times 0x12345678 has low byte 0xE0.

5. **Scaled-zero decision:** Under 32-bit arithmetic, result 0x40000000 shifted left by two becomes zero and selects the applicable zero path.

6. **Distinct targets:** At the second decision, a zero scaled result supplies two zero halves to F-000000000002. A nonzero scaled result executes the branch publications and supplies the branch-returned pair to F-000000000003, even if that pair is also zero.

7. **Fresh selection:** If a dependency changes a selector source, the following fresh read uses its changed byte rather than a previously retained selector.

8. **First-loop persistence:** If the overflow condition continues to request repetition, returning calls and supported accesses do not force exit. The global read remains unreached.

9. **Sequential transition:** If the first loop exits and transition operations complete, the global read precedes unconditional-loop entry and is not repeated by its back edge.

10. **Later iterations:** A second overflow-loop iteration writes zero as its payload. A second unconditional-loop iteration performs its opening lookup at 0x14.

11. **Interrupted progress:** If a dependency does not return after a publication, no subsequent explicit reversal is reached. The dependency’s own effects and the location’s later contents remain unconstrained by this function’s visible sequence.

## Uncertainties

The following remain **documented_only**:

- Complete machine arithmetic, endianness, alignment, and address-space semantics.
- Completeness of the displayed interface and implicit calling convention.
- Validity and purpose of low-address accesses.
- Dependency identities, effects, preservation guarantees, and termination.
- Overflow-state evolution and practical first-loop exit behavior.
- Meaning and mutability of the global word.
- Producer and meaning of the auxiliary forwarded register.
- Accuracy of represented function boundaries and overlapping storage descriptions.
- Ownership, lifetimes, concurrency, and hardware behavior.
- Domain-level purpose and external success criteria.

These unknowns do not erase established operation ordering or branch distinctions. They do prevent claims that call-separated memory contents remain unchanged.

## Evidence

This contract uses the supplied static representation’s access widths, address arithmetic, retained values, explicit writes, call arguments, target calculations, branches, and loop back edges.

The initial-publication conclusion rests on two explicit stores separated by a read and five indirect calls. No dependency bodies establish preservation of that destination or prohibit dependency-driven reversal.

Comments, prior documents, and reviewer feedback are not independent behavioral evidence. No dependency bodies or platform specification were supplied.

**No runtime tests have been performed.** Acceptance examples specify conditional static behavior, not observed execution.
