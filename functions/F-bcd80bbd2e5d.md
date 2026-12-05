<!-- Trusted provenance: F-bcd80bbd2e5d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bcd80bbd2e5d

## Purpose

F-bcd80bbd2e5d is a state-mutating routine that invokes unresolved dependencies, reads and writes computed memory locations, executes a condition-controlled repetition region, and then enters an unconditional repetition region.

No application-level purpose is established. Repeated field offsets, scaling, and selector-based writes do not establish a collection, allocator, device protocol, serialization format, or ownership model.

**Normal completion is not represented.** Once the final loop is reached, execution continues indefinitely if its calls and memory accesses continue normally. A dependency may fail, transfer control elsewhere, or never return; the supplied static representation does not resolve those possibilities.

This contract distinguishes explicit operations from inferred intent. It does not assume that unresolved dependencies preserve globals, preserve memory, or acquire or release storage.

## Interface

### Explicit arguments

| Argument | Width | Established direct use |
|---|---:|---|
| First | 32 bits | No explicit use in the represented body |
| Second | 32 bits | No explicit use in the represented body |
| Third | 32 bits, represented as signed | Shifted left by two for calls; stored unchanged in a word field |
| Fourth | 32 bits, represented as signed | Doubled; shifted left by 25; stored unchanged in a word field |

The first two arguments’ absence from explicit expressions does not establish their irrelevance to the actual calling convention.

### Additional entry state

The represented execution also consumes:

- An incoming return-context value used to derive the first indirect target.
- An incoming register-held base used for an early word store.
- Secondary result-register values from unresolved calls.
- An overflow indicator controlling the first loop.
- A global 32-bit word sampled after that loop.

The four explicit arguments therefore do not constitute a complete reproducible invocation interface.

### Outputs and preconditions

There is no represented return value or normal return path. Observable outputs are dependency interactions, memory reads, and memory writes.

Progress requires executable call targets, a compatible calling convention, accessible computed addresses, suitable alignment, and dependencies that return where subsequent execution is expected. No explicit null checks, bounds checks, arithmetic checks, or access-failure recovery are represented.

Address validity, arithmetic semantics, and dependency contracts are environmental preconditions, not validations performed by this routine.

## Behavior

### Widths, arithmetic, and addressing

Explicit byte accesses are eight bits. Byte reads used as selectors are zero-extended; byte stores retain only the low eight payload bits. Explicit word accesses are 32 bits. Some dependency results are represented as 64-bit pairs whose low and high 32-bit components are consumed separately. This does not establish a corresponding memory layout or byte order.

A selector-based write has two distinct accesses:

1. Read a byte from a computed source address.
2. Write a byte at the numerical address equal to that selector plus `0x11`.

The destination is not relative to the selector’s source. With ordinary addition, destinations range from `0x11` through `0x110`.

Recurring word offsets include `0x14`, `0x24`, and `0x74`. Computed bases involve scaling by powers of two, including shifts up to 31 bits. These patterns do not establish object boundaries or pointer validity.

Unsigned extraction has established bit meanings:

| Operation | Bits selected before byte truncation |
|---|---|
| Mask to 30 bits, then shift right by 20 | Original bits 20–29 |
| Mask to 22 bits, then shift right by 12 | Original bits 12–21 |
| Unsigned shift right by 22 | Original bits 22–31 |

A byte store discards the top two bits of each ten-bit selection.

Signed-looking shifts and multiplication do not establish a language-level overflow guarantee. **All concrete wrapped calculations below are conditional on 32-bit machine arithmetic that retains the low 32 result bits.** Alignment, address wrapping, and fault behavior remain unresolved.

### Entry and initial word propagation

The fourth argument is doubled before the first call. Five dependency invocations follow; the first receives the third argument shifted left by two. Only afterward is the saved doubled fourth argument stored at the incoming register-held base plus `0x14`.

Further dependency sequences establish these ordered effects:

- A returned word supplies both a four-times value and a sixteen-times destination base. The four-times value is stored at the sixteen-times base plus `0x14`.
- After intervening calls, that saved four-times value is stored at its own numerical address plus `0x14`.
- A secondary result multiplied by 2,048 supplies a base. The third argument is stored at its `0x24` field, followed by a word read at its `0x74` field.
- Calls intervene before the fourth argument is stored at `0x24` relative to the captured word. A subsequent read at that captured base plus `0x74` supplies another call argument.

The captured base is retained across those calls; it is not obtained by rereading the first `0x74` field.

A paired dependency result later supplies separate low and high words. Sixteen times the low word determines a destination at offset `0x14`; the high word shifted left by eleven supplies the stored value.

Another secondary result establishes a sixteen-thousand-three-hundred-eighty-four-times destination and a 4,096-times read base. The destination first receives the 4,096-times value. A word read through the latter base at `0x14` is doubled and retained. After calls, the earlier destination is overwritten with the fourth argument shifted left by 25.

### Intermediate field publication

Several subsequent regions publish an initial value, invoke dependencies, and replace that value. Their retained replacements include four-times, sixteen-times, 128-times, and 64-times values.

Some calls also receive:

- A word shifted left by 29.
- A doubled word read through a four-times-scaled base.
- The high half of a paired result shifted left by twelve.

Intermediate stores are observable. Calls separate initial and replacement writes, and may observe or change the intervening memory state. A read through a four-times-scaled base is distinct from a store through a sixteen-times-scaled base, even when both use offset `0x14`.

### Initial byte processing and fixed seeds

The first selector source is one byte beyond the fourth argument scaled by \(2^{25}\). Its selected destination receives the low byte of a dependency result multiplied by four.

After calls, a selector is read one byte beyond that saved four-times value. Its selected destination receives bits 20–29 of the original dependency result, truncated to a byte.

A later dependency result supplies:

- A four-times value retained for subsequent payload extraction and calls.
- A selector source at sixteen-thousand-three-hundred-eighty-four times that result, plus one.

The captured selector’s destination is cleared. A separately retained zero quantity is multiplied by 1,024 and passed to a dependency. It remains zero in the represented assignments. Subsequent selector reads through that quantity therefore access numerical address `1`.

The first such selector controls a payload write derived from the earlier captured selector: mask to seven bits, shift left by three, then truncate to eight bits. After more calls, address `1` is read again and its selected destination is cleared. This newly captured selector, scaled by \(2^{25}\), becomes a later selector-source base.

Two **explicit numerical seeds** are then assigned:

| Seed | Value | Established downstream influence |
|---|---:|---|
| First fixed seed | `0x0882c658` | A 1,024-times value supplies a call argument and selector-source base; bits 12–21 supply a payload |
| Second fixed seed | `0x441632c0` | Shifted forms supply retained state, conditional payloads, a later selector-source base, and word-field processing |

These values are assignments, not inputs or dependency results. Their influence is not dependent on identifying a callee.

The selected destination based on the address-`1` selector scaled by \(2^{25}\) first receives an extracted payload from the retained dependency-derived value and, after calls and a fresh selector read, receives zero.

The first fixed seed then governs another selector read and extracted payload. Under the conditional wrapping interpretation:

- Its 1,024-times value is `0x0b196000`.
- The corresponding selector source is `0x0b196001`.
- Its masked bits 12–21 produce `0x2c`, which is stored as a byte.

A later fresh selector read through the same computed source selects a zero write. The earlier selector value is not reused for this clear.

### Conditional state and later word fields

The first explicit zero test applies to a dependency result multiplied by four.

Before this test, the second fixed seed has supplied a left-by-twelve retained value and a left-by-sixteen state value. If the tested scaled result is nonzero, it replaces the retained left-by-twelve value, and a separate conditional payload state receives that original seed-derived value shifted left by ten. If the scaled result is zero, the retained value remains seed-derived and the conditional payload state remains zero.

Under wrapping 32-bit arithmetic:

- The seed shifted left by twelve is `0x632c0000`.
- The seed shifted left by sixteen is `0x32c00000`.
- The nonzero-path conditional payload state is `0xb0000000`.
- Shifting that state right by 22 and storing a byte produces `0xc0`; the zero path produces `0x00`.
- Sixteen times the left-by-sixteen state is `0x2c000000`, making its selector source `0x2c000001`.

Calls occur before that conditional payload is written.

The second explicit zero test also applies to a four-times-scaled dependency result. Its nonzero path performs additional word stores and dependency calls and captures a paired result. Its zero path leaves the selected pair equal to zero. A subsequent call receives both selected components.

The second nonzero path also replaces the retained value later written to a word field. Thus that later value can come from the second scaled result, the first scaled result, or the original seed-derived value, according to the two branch outcomes.

A word at offset `0x24` of the seed-derived sixteen-times base is written before the word at offset `0x74` is read. The stored value comes from further left shifts of the seed-derived state. Under wrapping arithmetic it is zero, and these addresses are respectively `0x2c000024` and `0x2c000074`.

Calls intervene before the captured `0x74` word is used as a base for another `0x24` store. That store receives the branch-selected retained value. No ownership transfer or validated link is established.

### Two-stage word capture before the first loop

After further word publication and calls, a dependency result supplies a four-times value and a sixteen-times destination. The sixteen-times destination plus `0x14` receives the four-times value.

The following read sequence is material:

1. A first unsigned word is captured at the four-times value plus `0x14`.
2. Five dependency calls occur. The first receives three copies of the four-times value and the original result shifted left by 30.
3. A new dependency-derived four-times destination plus `0x14` receives the earlier four-times value.
4. A second unsigned word is read at the numerical address given by the **first captured word shifted right by 22, plus `0x14`**.
5. Further calls occur before a selector-based write stores the second captured word’s low byte.
6. Subsequent calls consume transformed values, including the second word shifted left by one. Its unsigned value shifted right by 22 becomes the first-loop payload state.

The second read is not based on a fresh read of the first location. Conversely, it occurs after intervening calls and another word store, any of which may affect its own source memory.

Its index is ten bits wide. With ordinary addition, its address lies between `0x14` and `0x413`; alignment is not guaranteed.

### First repetition region

This loop tests continuation after the body, so it executes at least one pass if reached.

Each pass performs dependency calls, captures a fresh selector, and writes the current payload byte. Further calls separate this from a newly selected zero write. Additional calls precede another independently selected zero write and preparation of a four-times-scaled result.

The first pass uses the second captured word shifted right by 22, truncated to eight bits. At the end of every pass, the payload state is explicitly reset to zero. Later passes therefore use zero through the represented local assignments.

Continuation depends on the represented overflow indicator. Its producer and evolution are unresolved; no length, counter, or payload-based termination rule is established.

On exit, the last scaled result is stored at the last captured selector multiplied by 4,096, plus `0x14`. The global word is then read. Additional calls precede entry into the final loop.

### Final unconditional repetition region

Each pass begins with a word store, immediately followed by an indexed word read. On the first pass, the read index comes from the global word sampled after the first loop, shifted right by 22.

**Every pass ends by explicitly resetting this unsigned indexing state to zero.** Consequently, every subsequent pass performs its first indexed word read at numerical address `0x14`, after its opening store. This remains true even if dependencies have changed memory: the address state itself has been reset.

The opening store may alias `0x14`. Subsequent passes derive its base from the selector captured near the previous pass’s end; a zero selector makes the opening store target `0x14`. The following read must observe memory after that store.

Within each pass, ordered effects include:

- Dependency processing of the opening read, followed by a selector-based write of its upper-ten-bit extraction, truncated to a byte.
- Fresh selector-based clears separated by calls.
- Word propagation through scaled destinations, including stores using 4,096-times bases.
- Payload-byte writes extracting bits 20–29 of retained dependency-derived words.
- Additional selected clears and further word publication.
- Two direct zero-byte writes at a computed base plus `0x11` and then plus `1`; after intervening calls, both writes repeat in the same order.
- A word store followed by another indexed word read, this time using a dependency result masked to 30 bits and shifted right by 20.
- An explicit zero-word store at a dependency-derived four-times address plus `0x14`.
- A selector-based low-byte write from a result shifted left by two.
- A fresh selector capture and a payload write extracting bits 20–29 of that retained result.
- Calls, the indexing-state reset to zero, and preparation of the next opening-store payload.

Selector-source bases change within the loop. Neither one fixed selector location nor unchanged selector contents can be assumed.

There is no represented break, return, completion count, or success condition.

## Side effects

Both explicit accesses and dependency effects may alias. No disjointness is established among argument-derived addresses, incoming-state-derived addresses, dependency-derived addresses, selector destinations, or global storage.

A byte write can change a later selector or part of a word. A word store can affect an immediately following indexed read. Calls can modify memory between accesses. Fresh reads, intermediate stores, and their ordering must therefore remain observable.

No explicit allocation, release, retain operation, ownership transfer, or lifetime boundary is established. Pointer-shaped words are not proven live references. Unknown dependencies may perform memory-management operations, but none may be presumed.

No error result, rollback, cleanup path, or transactional guarantee is represented. If execution fails after a store, the routine provides no represented mechanism to undo that store.

## Dependencies

Unresolved invocation sites are labeled **F-unknown-001** for documentation. This opaque family label does not assert that all sites invoke the same function.

Established interactions include:

- A first target derived from incoming return context.
- Later targets derived from represented continuation-like values and offsets.
- Calls with no explicit arguments shown.
- Calls receiving one through four represented word arguments.
- Word results, paired low/high results, and secondary result-register values.

“No explicit arguments shown” does not establish a zero-argument ABI. Target identity, register preservation, global preservation, memory effects, ownership behavior, termination, and nonlocal control transfer remain **documented_only**.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Entry ordering:** If the first five calls return, the early doubled-argument store follows all five; it does not precede them.

2. **Selector addressing:** A selector of `0xff` selects numerical destination `0x110`, independent of the selector-source address.

3. **Fresh selectors:** Reads returning 3 and 9 select `0x14` and `0x1a`. A later clear need not target the preceding payload destination.

4. **Scaled-zero branch:** Under wrapping arithmetic, `0x40000000` multiplied by four is zero and selects the zero branch despite the original result being nonzero.

5. **Fixed-seed influence:** Under that interpretation, the first fixed seed produces selector source `0x0b196001` and payload `0x2c`. The seed-derived conditional byte is `0xc0` on the first nonzero branch and zero otherwise.

6. **Two-stage capture:** If the first captured word is `0x00800000`, the second word is read at `0x16`. That read follows the intervening calls and word store. If it yields `0xabc0005a`, the pre-loop byte payload is `0x5a` and the first-loop byte payload is `0xaf`.

7. **First-loop minimum:** If its continuation indicator is false at the first check, one full body pass still occurs. Another pass, if selected, uses the reset zero payload.

8. **Final-loop boundary:** On every pass after the first, the first indexed read accesses `0x14`. If the opening store also targets `0x14`, the read follows that store rather than observing an earlier snapshot.

9. **Global sampling:** A dependency mutation before the explicit global read can affect the first final-loop index. The global is not sampled at entry or explicitly reread on every final-loop pass.

10. **Noncompletion and failure:** Completing a final-loop pass starts another pass. A fault after earlier writes has no represented rollback.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid invocation scenarios.
- Complete ABI, incoming-state requirements, and callee identities.
- Signed-overflow semantics and address wrapping.
- Endianness, alignment, mapped ranges, and low-address accessibility.
- Whether storage is ordinary memory or externally observable device state.
- Overflow-indicator origin and updates.
- Global identity, overlap, and lifetime.
- Dependency allocation, release, mutation, and nonreturning behavior.
- Effects of omitted material on representation completeness.

These gaps do not erase explicit seed assignments, captured-read ordering, or loop-carried resets. They do prevent a complete executable replacement contract.

## Evidence

**Established static evidence:** argument widths; additional incoming state; ordered calls; byte and word access widths; fixed seeds `0x0882c658` and `0x441632c0`; scaled-zero branches; the two-stage pre-loop word capture; a post-tested loop; a subsequent global read; and an unconditional final loop with an explicit indexing-state reset.

**Conditional arithmetic deductions:** numerical seed-derived addresses, payloads, and zero fields stated above require wrapping 32-bit arithmetic.

**Inferred intent:** intermediate publication and repeated field access may support a stateful protocol. No domain interpretation is adopted.

**Representation limitations:** supplied warnings identify omitted unreachable material and overlapping global symbols. They limit completeness and global-layout interpretation without supplying missing behavior.

No runtime tests, executions, traces, or memory observations have been performed.
