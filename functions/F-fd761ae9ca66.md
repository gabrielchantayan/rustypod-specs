<!-- Trusted provenance: F-fd761ae9ca66; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fd761ae9ca66

## Purpose

The established behavior is an ordered operation over implicit machine state, memory, indirect dependencies, and an interrupt service. It propagates words, extracts packed fields, performs byte-selected updates, modifies link-like storage, and eventually reaches an invalid-instruction termination marker.

An application-level purpose is not established. Record-like offsets and packed-field masks suggest structured storage, but that interpretation is **inferred intent**, not a verified data model.

This contract describes the represented observable events, conditional on execution reaching them. It does not establish that the entire represented path is executable, that dependencies return, or that normal completion exists.

## Interface

### Inputs and outputs

No explicit parameters or normal return value are established.

Implicit inputs comprise:

- An incoming control-flow word used to derive the first indirect target by adding `0xFFE`.
- An incoming memory base, another incoming word, and a 32-bit payload.
- Memory contents, including selector bytes and words subsequently interpreted as addresses.
- Dependency results, apparent paired results, and auxiliary register outputs.
- Environmental rules for memory access, interrupts, and invalid instructions.

Observable outputs are dependency invocations, explicitly typed memory transfers, assignments to undeclared global storage, and software interrupt `0xA8`.

There is no established success result, error code, or normal-return postcondition.

### Widths and address conventions

A **word** is 32 bits; a **halfword** is 16 bits; a **byte** is 8 bits. An apparent **pair** is separated into low and high 32-bit halves.

A **selected write using base B** means:

1. Read an unsigned byte at B plus `1`.
2. Use that byte’s numeric value plus `0x11` as the destination address.
3. Perform the specified byte store there.

The selected destination is between `0x11` and `0x110`. It is not relative to B. Each selected write requires a fresh selector read unless retention is explicitly specified.

Explicitly typed byte and halfword stores retain only their respective low-width bit patterns. Unsigned 32-bit arithmetic has 32-bit results; logical right shifts insert zeros. Signed-looking multiplication, left shifts, conversions, and address formation do not establish a complete overflow or wrapping model. Their relationships below remain conditional on the applicable machine interpretation.

**Global assignments are distinct from explicitly typed pointer stores.** The global storage identified at absolute `0x11` and `0x0D`, and the overlapping global reset later described, have no supplied declarations establishing destination types or transfer widths. A character conversion on an assignment’s right-hand side constrains that expression, not the destination width. Destination conversion, extension, and alias extent remain unresolved.

Endianness, alignment requirements, address mapping, and fault behavior are unknown.

### Invocation notation

**F-Dnn-ss** identifies invocation slot `ss` in behavior stage `nn`. Slots occur in ascending order, interleaved with accesses as described.

“Empty calls 1–4” means four separate invocations with no explicit arguments represented. It does not mean they have no implicit inputs or effects. A stated result belongs to the specified invocation; other results are not retained unless noted.

These are opaque invocation-site identifiers, not established distinct function identities.

### Preconditions and ownership

Every event requires earlier accesses to succeed and earlier dependencies to return sufficiently for execution to continue. No visible validation establishes these conditions.

No allocation, release, borrowing, or ownership-transfer policy is established. One dependency receives an address within the current stack frame; accessible extent, retention permission, and lifetime obligations remain unknown.

## Behavior

### 1. Entry payload and initial propagation

Empty calls 1–4 precede formation of the **initial base**, four times call 4’s result. A word store places the incoming payload at initial base plus `0x14`. A subsequent word read at incoming memory base plus `0x14` supplies the **entry word**.

Call 5 receives the initial base. Empty calls 6–9 follow; call 9 supplies the **first pair**. The entry word’s low byte is then stored at initial base plus `0x11`, followed by initial base plus `1`.

### 2. Shifted entry and first lookup origin

Call 1 receives the second incoming word shifted left one, the first pair’s high half twice, and its low half shifted left two. Empty call 2 supplies a forwarding value; the entry word is logically shifted right 22 before call 3 receives that value.

Empty calls 4–7 supply an index at call 7. At four times that index, byte stores place the shifted entry word at `+0x11`, then `+1`. Call 8 receives that base.

Empty calls 9–12 supply another index. A word store places the first pair’s high half at sixteen times that index plus `0x14`. A word read at shifted entry word plus `0x14` supplies the **loaded word**. Four times it becomes the **first lookup base**. Call 13 receives four times the latest index.

### 3. High-half extraction and selected field

Empty calls 1–4 supply an index. The first pair’s high half shifted right nine is stored at four times that index plus `0x14`; call 5 receives the destination base.

Empty calls 6–9 supply the **first field producer**. A selected write using the first lookup base stores its left-by-two low byte. Its left-by-five value is retained.

### 4. Distinct single-field and triple-field calls

Call 1 receives the first field producer shifted left two; call 2 is empty. Call 3 receives the loaded word masked with `0x3FFFFFFF`, then shifted right seven.

Empty calls 4–7 supply an index. A selected write using the first lookup base stores the first field producer masked with `0x3FFFFFFF`, shifted right 20, and byte-truncated. Call 8 receives four times the index; calls 9–12 are empty.

The retained left-by-five value, masked with `0x3FFFFFFF` and shifted right seven, becomes the **derived field**. It is stored at four times itself plus `0x14`.

Call 13 receives the derived field; call 14 is empty. Call 15 receives three equal arguments, each the loaded word masked with `0x3FFFFFFF` and shifted right seven. This is separate from call 3.

### 5. Derived-field and scaled-word propagation

Empty calls 1–4 supply an index. The derived field is stored at four times that index plus `0x14`; call 5 receives that base.

Empty calls 6–9 supply a **scaled-store producer**. Four times it is stored at sixteen times it plus `0x14`. Call 10 receives its left-by-six value and two copies of its four-scaled value.

Empty calls 11–14 supply a **second field producer**. At four times that producer plus `0x14`, a word store places the prior four-scaled value masked with `0x3FFFFFFF` and shifted right 20. Call 15 receives this destination base; calls 16–19 are empty.

### 6. Selector retention and lookup replacement

A selected write using the first lookup base stores the second field producer masked with `0x3FFFFFFF`, shifted left one, and byte-truncated.

Call 1 receives that producer’s masked right-by-21 value, masked left-by-one value, and unmasked left-by-four value. Empty calls 2–5 supply an index.

A fresh selector from first lookup base plus `1` is retained. A byte store at selector plus `0x11` places the masked right-by-21 value. Call 6 receives four times the index; empty calls 7–10 supply another index.

The second field producer masked with `0x3FFFFFFF` and shifted right eight becomes the **second lookup base**. Call 11 receives four times the latest index and the retained selector shifted right one.

Empty call 12 supplies the **retained producer word**; call 13 receives it. Empty call 14 exposes an auxiliary output. A selected zero write uses the second lookup base; call 15 receives the auxiliary output.

Empty call 16 supplies a value forwarded to call 17. Empty calls 18–21 supply an index. Another selected zero write uses the second lookup base; call 22 receives four times the index.

### 7. Paired results and stack exposure

Empty calls 1–4 supply a pair. Call 5 receives its low half shifted left two, high half, and low half shifted left 29.

Empty call 6 supplies the **stack-forwarded pair**. Call 7 receives its low half, high half, a current-stack-frame address, and low half again.

Empty call 8 exposes an auxiliary address-bearing output. The stack-forwarded low half is stored at four times that output plus `0x14`. Call 9 receives the auxiliary output shifted left four.

Empty call 10 supplies a value; call 11 receives it and the retained producer word shifted right 24.

### 8. Repeated link writes

Empty calls 1–4 supply the **link producer**. The stack-forwarded low half is stored at four times that producer plus `0x14`; call 5 receives this base.

Empty calls 6–9 expose an auxiliary output. The retained producer word shifted right nine becomes the **link base**. Two consecutive word stores at link base plus `0x34` place four times the link producer, then eight times it.

Call 10 receives the retained producer word shifted right 19, the auxiliary output, and the link producer shifted left five.

Empty calls 11–14 supply a value. Its left-by-two value is stored twice consecutively at eight times the link producer plus `0x34`.

### 9. Link-selected fields and halfword transfer

Empty calls 1–5 expose an auxiliary output. A selected write using eight times the link producer stores its value masked with `0x1FFFFFFF` and shifted right 19. Call 6 receives the auxiliary output.

Empty call 7 supplies a pair; call 8 receives its low half, high half, and the link producer masked with `0x1FFFFFFF` and shifted right 12.

Empty calls 9–12 supply an index. A selected zero write uses eight times the link producer; call 13 receives four times the index.

Empty calls 14–17 supply another index. Call 18 receives two copies of its left-by-two value.

Empty call 19 supplies the **halfword-source word**. Its low 16 bits are stored at four times the link base plus `0x14`. Call 20 receives the full word.

### 10. Full-width propagation

Empty call 1 supplies an index. The full halfword-source word is stored at four times that index plus `0x14`; call 2 receives the index shifted left four.

Empty calls 3–6 supply another index. The earlier index shifted left four is stored at four times the new index plus `0x14`; call 7 receives that destination base.

Empty calls 8–11 supply a producer. Four times it is stored at sixteen times it plus `0x14`. Call 12 receives the four-scaled value and zero.

Empty calls 13–16 supply a destination index. The same four-scaled value is stored at four times that index plus `0x14`; call 17 receives the destination base.

### 11. Large lookup base

Empty calls 1–4 supply the **large-base producer**. Four times it is stored at sixteen times it plus `0x14`. Call 5 receives three copies of the four-scaled value.

Empty call 6 supplies a value forwarded to call 7. Empty calls 8–11 supply a destination index. The four-scaled producer is stored at four times that index plus `0x14`; call 12 receives the destination base.

Empty calls 13–16 supply a byte producer. The large-base producer multiplied by `0x80000` becomes the **large lookup base**. A selected write using it stores the byte producer shifted left two.

### 12. First large selector

Call 1 receives the byte producer shifted left two. Empty call 2 supplies a value forwarded to call 3. Empty calls 4–7 supply an index.

A fresh selector from large lookup base plus `1` becomes the **first large selector**. A byte zero is stored at selector plus `0x11`. Call 8 receives four times the index; calls 9–12 are empty.

Word stores place the selector at its own `+0x68`, then at four times itself plus `0x14`. Call 13 receives the selector twice, zero, and the selector again.

Empty calls 14–17 supply an index. The selector is stored at four times that index plus `0x14`; call 18 receives the destination base.

### 13. Further producer chain

Empty calls 1–4 supply a producer. Four times it is stored at sixteen times it plus `0x14`. Call 5 receives its four-scaled value twice and left-by-five value.

Empty call 6 supplies a value forwarded to call 7. Empty calls 8–11 supply an index. The four-scaled producer is stored at four times that index plus `0x14`; call 12 receives the destination base.

Empty calls 13–16 supply the **large-field producer**. A fresh selector from large lookup base plus `1` is retained temporarily. Its selected byte destination receives the large-field producer shifted left two.

### 14. Second large selector and overwrite

Call 1 receives the temporary selector shifted left two, the large-field producer shifted left two, and that producer shifted left 20.

Empty calls 2 and 4 each supply a value forwarded respectively to calls 3 and 5. Empty calls 6–9 supply an index.

A fresh selector from large lookup base plus `1` becomes the **second large selector**. Its selected byte destination receives the large-field producer masked with `0x3FFFFFFF` and shifted right 20.

Call 10 receives four times the index; calls 11–14 are empty. Word stores place the second selector at its own `+0x68`, then the producer’s left-by-two value at four times the selector plus `0x14`.

Call 15 receives four copies of the selector. Empty calls 16–19 supply an index. The word at four times the selector plus `0x14` is replaced with the retained selector shifted right two. Call 20 receives four times the latest index.

### 15. Self-relative storage and scale word

Empty calls 1–4 supply a **self-store producer**. Four times it becomes the **self base**. Word stores place the self base at its own `+0x24`, then eight times the second large selector at self base plus `0x14`.

The producer masked with `0x3FFFFFFF` and shifted right 20 becomes the **small extracted base**. Call 5 receives the second large selector shifted right two and the self base.

Empty calls 6–9 supply an index. Word stores place the small extracted base at its own `+0x24`, then four times the index at its `+0x14`. Call 10 receives four times the index.

Empty calls 11–14 expose an auxiliary word. Its left-by-18 value is stored at four times it plus `0x14`. The auxiliary word is retained as the **scale word**. Call 15 receives four times the latest index minus the second large selector.

### 16. Auxiliary destination and scaling

Empty call 1 supplies a forwarding word. Call 2 receives it and the scale word shifted right two.

Empty calls 3–6 supply an index. The forwarding word is stored at the represented auxiliary output plus `0x14`; this address channel is not independently established to remain unchanged across intervening calls.

Call 7 receives four times the index; calls 8–11 are empty. The scale word multiplied by `0x40000` is stored at scale word multiplied by `0x100000`, plus `0x14`, and retained.

Call 12 receives that retained value. Empty call 13 supplies a pair; call 14 receives its low half, high half, and the scale word shifted right two.

### 17. Scaled and paired propagation

Empty calls 1–4 supply an index. The retained `0x40000`-scaled value is stored at four times that index plus `0x14`; call 5 receives the destination base.

Empty calls 6–9 supply a producer. Four times it is stored at sixteen times it plus `0x14`. Call 10 receives the retained scaled value.

Empty call 11 supplies a pair. Call 12 receives its low half, high half, low half again, and low half shifted right two.

Empty calls 13–16 supply an index. Four times the stage’s producer is stored at four times that index plus `0x14`; call 17 receives the destination base. Empty calls 18–21 supply the **post-scale field producer**.

### 18. Large-base selected updates

All four selected writes here use the large lookup base, not the scale word.

The first stores the post-scale field producer shifted left two. Call 1 receives that shifted value. Empty call 2 supplies a value forwarded to call 3; empty calls 4–7 supply an index.

The second selected write stores the producer masked with `0x3FFFFFFF` and shifted right 20. Call 8 receives four times the index; calls 9–12 are empty.

The third selected write stores zero. Call 13 receives zero. Empty call 14 supplies a value forwarded to call 15; empty calls 16–19 supply an index.

The fourth selected write stores zero. Call 20 receives four times the index.

### 19. Interrupt boundary

Empty calls 1–4 supply a producer whose left-by-two value becomes the **interrupt word**. Software interrupt `0xA8` occurs next. Subsequent behavior requires continuation from that interrupt.

A selected zero write uses the large lookup base. Call 5 receives three copies of the interrupt word and zero.

Empty call 6 supplies a forwarding value. The interrupt word shifted right two becomes the **interrupt lookup base**; call 7 receives the forwarding value.

Empty calls 8–11 supply an index. A selected zero write uses the interrupt lookup base; call 12 receives four times the index.

Empty calls 13–16 supply another index. Another selected zero write uses that lookup base; call 17 receives two copies of the index shifted left two.

### 20. Global reset and explicit reread

Calls 1–4 are empty. The interrupt word shifted left 19 becomes the **interrupt-derived value**.

An overlapping global is assigned zero, with destination width unresolved. A selected zero write then uses the interrupt lookup base. Call 5 receives the interrupt-derived value, zero, and two further copies of that value.

Empty calls 6–9 supply an index. Another selected zero write uses the same lookup base; call 10 receives four times the index.

Empty calls 11–14 supply an index whose four-scaled value becomes the **first field base**. Interrupt-derived value plus `0x0C` is retained.

A word read at first field base plus `0x74` supplies a byte store at first field base plus `1`. Call 15 receives a **second word read** from `+0x74`, the retained plus-`0x0C` value twice, and the first field base. The reread follows the byte store.

### 21. Retained field and zero propagation

Empty call 1 supplies a value forwarded to call 2. Empty calls 3–6 supply an index. A word at four times that index plus `0x74` is retained as the **first retained field word**; its low byte is stored at that base plus `1`.

Call 7 receives the base. Empty calls 8–11 expose an auxiliary output. The retained word is stored at four times that output plus `0x14`.

Call 12 receives the auxiliary output twice, the retained interrupt-derived-plus-`0x0C` value shifted left 19, and zero.

Empty call 13 supplies the **late scale producer**; call 14 receives it. Empty calls 15–18 supply an index. A word zero is stored at four times that index plus `0x14`; call 19 receives the destination base.

### 22. Top-byte lookup origin

Empty calls 1–4 supply an index. Four times it becomes the **top-byte source base**. The late scale producer shifted left 19 becomes the **late scaled base**.

A word store places the four-scaled index at sixteen times the index plus `0x14`. A subsequent word read at top-byte source base plus `0x14`, shifted right 24, supplies the **top-byte lookup base**.

Call 5 receives the four-scaled index twice and the index shifted left five. Empty calls 6–9 supply an index. The earlier four-scaled value is stored at four times this index plus `0x14`; call 10 receives the destination base.

Empty calls 11–14 supply the **late byte producer**. A selected write using the top-byte lookup base stores its left-by-two value.

### 23. Direct byte and scaled lookup

Call 1 receives the late byte producer shifted left two twice, then the top-byte lookup base shifted left two.

Empty calls 2–5 supply an index. A selected write using the top-byte lookup base stores the late byte producer masked with `0x3FFFFFFF` and shifted right 20. Call 6 receives four times the index.

Empty calls 7–10 supply the **direct-byte producer**. Its left-by-two low byte is stored directly at late scaled base plus `0x0F`, then through a selected write using late scaled base multiplied by `0x400`.

Late scaled base masked with `0x3FFFFF` and shifted left eight becomes the **late masked base**.

Empty calls 11–13 supply an index. A fresh selected write using late scaled base multiplied by `0x400` stores the direct-byte producer masked with `0x3FFFFFFF` and shifted right 20. Call 14 receives four times the index.

### 24. Late selector and field transfer

Calls 1–4 are empty. A selected zero write uses late masked base multiplied by `0x80000`.

Call 5 receives late masked base shifted left three twice, late masked base, and zero. Empty calls 6–9 supply an index.

A fresh selector from the same scaled lookup origin is retained as the **late selector**; zero is stored at selector plus `0x11`. Call 10 receives four times the index; calls 11–14 are empty.

Late masked base multiplied by `0x100000` becomes the **million-scaled base**. A word at late selector plus `0x74` supplies its low byte to late selector plus `1`.

Call 15 receives the million-scaled base, late masked base, late masked base masked with `0x1FFF` and shifted left 17, and late selector.

Empty call 16 supplies a pair. Call 17 receives its low half, high half, low half again, and late masked base masked with `0xFFF` and shifted left 18.

### 25. Record origins

Empty calls 1–4 supply an index. At four times it, a word read from `+0x74` supplies a low-byte store at `+1`. Call 5 receives that base.

Empty calls 6–9 expose an auxiliary output. A selected zero write uses the million-scaled base; call 10 receives the auxiliary output.

Empty call 11 supplies the **record-origin word**; call 12 receives it. Empty calls 13–16 supply an index. A selected write using the million-scaled base stores that base’s unsigned top byte. Call 17 receives four times the index.

Empty calls 18–21 supply a producer whose left-by-two value becomes the **second record base**. A word read at record-origin word plus `4` supplies the **record link**. A selected zero write uses that link.

### 26. Distinct ordered record reads

Call 1 receives three copies of the second record base. Empty calls 2–5 supply an index.

A selector read at record link shifted right two, plus `1`, supplies the retained **record selector**. Zero is stored at record selector plus `0x11`. Call 6 receives four times the index.

Empty calls 7–10 supply another index. The accesses then occur in this order:

- Read the **second record word** at second record base plus `4`.
- Read the **record field word** at record selector plus `0x74`.
- Store that field word’s low byte at record selector plus `1`.

Call 11 receives the record field word, second record base shifted left 19 twice, and four times the latest index.

Empty call 12 supplies a forwarding value. The second record word is shifted right 22 before call 13 receives the forwarding value and record field word shifted right two.

### 27. Retained field and packed scale

Empty calls 1–4 supply an index. A word at four times it plus `0x74` is retained as the **second retained field word**; its low byte is stored at that base plus `1`.

Call 5 receives the base. Empty calls 6–9 expose an auxiliary output. The retained word is stored at four times that output plus `0x14`; call 10 receives the auxiliary output.

Empty call 11 supplies a forwarding value. Call 12 receives it and two copies of the right-by-22 second record word masked with `0x1FF` and shifted left 21.

Empty calls 13–16 supply an index. The right-by-22 second record word shifted left 23 is stored at four times that index plus `0x14`; call 17 receives the destination base.

### 28. Masked link and replacement base

Empty calls 1–4 supply the **masked-link producer**. Four times it is stored at sixteen times it plus `0x14`.

Its value masked with `0x3FFFFFFF` becomes the **masked link value**; that value shifted right two is retained separately. Call 5 receives the masked link value.

Empty calls 6–9 supply the **link destination index**. The masked link value is stored at four times that index plus `0x14`; call 10 receives the destination base.

Empty calls 11–14 supply the **replacement-link producer**. Eight times the link destination index becomes the **replacement base**. Its low byte is stored at record field word plus `1`; the replacement-link producer shifted left two is stored at replacement base plus `0x34`.

Call 15 receives the replacement producer shifted left two. Empty call 16 supplies a forwarding value. The replacement producer masked with `0x3FFFFFFF` becomes the **replacement masked value**; call 17 receives the forwarding value.

### 29. Paired replacement and direct byte destinations

Empty calls 1–4 supply a pair. The replacement base’s low byte is stored at replacement masked value plus `1`. The pair’s high half replaces the word at replacement base plus `0x34`.

Call 5 receives the pair’s low half shifted left two. Empty calls 6–9 supply an index.

Sixteen times the link destination index becomes the **sixteen-scaled link base**. Its low byte is stored directly at replacement masked value shifted right 20, plus `0x11`; no selector read supplies this destination.

The low byte of four times the original masked-link producer is stored at sixteen-scaled link base plus `0x0D`.

Call 10 receives two copies of four times the latest index. Empty call 11 supplies a narrow producer; call 12 receives it and its unsigned right-by-three value.

### 30. Width-unresolved global assignment and narrow record

Empty calls 1–4 supply an index.

The global identified at absolute `0x11` is assigned the **character-converted sixteen-scaled link base**. This establishes the right-hand character conversion, not a byte-width destination transfer. Character signedness and subsequent destination conversion remain unresolved.

Next, the explicit byte store at sixteen-scaled link base plus `0x0D` repeats the retained low byte of four times the original masked-link producer.

Call 5 receives four times the index. Empty calls 6–9 supply the **narrow-record producer**.

A word store places four times the original masked-link producer at replacement masked value plus `0x14`. An explicit byte store places replacement masked value shifted left one at its `+0x0D`.

Thirty-two times the narrow-record producer becomes the **narrow record base**. Its left-by-seven value is retained. Its value masked with `0x7FFFFFF` and shifted right 17 becomes the **narrow extracted value**.

Empty calls 10–12 supply an index. The retained left-by-seven value is stored at narrow record base plus `0x14`; the index shifted left two supplies a byte store at narrow record base plus `0x0D`. Call 13 receives the left-by-two index.

### 31. Final selector and first `0x0D` global assignment

Calls 1–4 are empty. At narrow extracted value plus `7`, an explicit byte store places the separately retained masked link value shifted right two, then left one.

A selected write using the narrow record base stores the narrow extracted value. Call 5 receives three copies of stage 30’s call-12 index shifted left 21.

Empty call 6 supplies the **final retained producer**; call 7 receives it. Empty calls 8–11 supply an index.

A fresh selector from narrow record base plus `1` becomes the **final selector**. Zero is stored at selector plus `0x11`. Call 12 receives four times the index; calls 13–16 are empty.

Twice the final selector becomes the **doubled-selector base**. The final retained producer shifted right three is byte-truncated and retained. That byte is explicitly stored at narrow record base plus `0x0D`.

The global identified at absolute `0x0D` is then assigned the final selector’s unsigned byte value. The expression is between zero and 255; the global’s destination type, transfer width, and conversion remain unresolved.

Call 17 receives doubled-selector base, `0x98`, and `0x260`.

### 32. Second `0x0D` global assignment and final field origin

Empty call 1 exposes an auxiliary unsigned output; call 2 receives it shifted right three. Empty calls 3–6 supply an index. Call 7 receives four times the index and supplies a replacement result.

The retained byte from stage 31 is explicitly stored at doubled-selector base plus `0x0D`. **After that store**, the global at absolute `0x0D` is assigned `0xC0`. This is a second global assignment, not an established byte transfer. Its destination conversion and width remain unresolved.

Call 8 receives the replacement result shifted left two. Empty calls 9–12 supply an index.

Its left-by-two value is stored as a word at doubled-selector base plus `0x24`. A subsequent word read at doubled-selector base plus `0x74` supplies the **final field word**. The index shifted left five is retained.

Call 13 receives the final field word, that word shifted left one, the retained left-by-five index, and final field word masked with `0x7FFFFFFF` and shifted right two.

### 33. Final propagation and termination marker

Calls 1–4 are empty. The retained left-by-five index is stored at final field word plus `0x24`. Call 5 receives a word read at final field word plus `0x74`.

Empty calls 6–9 supply a pair. Its low half shifted left two becomes the **final propagated value**. A word store at four times its high half plus `0x14` places the final retained producer shifted right three—not merely the retained byte from stage 31.

Call 10 receives three copies of the final propagated value and the pair’s high half shifted right three.

Empty call 11 supplies another pair. Call 12 receives its low half, high half, low half again, and high half shifted right three.

Empty calls 13–16 supply an index. The final propagated value is stored at four times that index plus `0x14`; call 17 receives the destination base.

Empty calls 18–21 supply the **terminal field producer**. A selected write using the final field word stores its left-by-two value.

Empty calls 22–24 supply an index. A fresh selected write using the final field word stores the terminal producer masked with `0x3FFFFFFF` and shifted right 20. Call 25 receives four times the index.

Empty calls 26–29 supply another index. A selected zero write uses terminal producer shifted left two, then multiplied by `0x400`.

Call 30 receives terminal producer shifted left five twice, its left-by-two value, and four times the latest index.

Empty calls 31–34 supply an index. Another selected zero write uses the same scaled lookup origin. Call 35 receives four times the index. Calls 36–39 are empty.

The representation then reaches its invalid-instruction termination marker. No normal return is represented.

## Side effects

Every represented call, read, store, and global assignment is a separate ordered event. Consecutive replacements and identical repeated stores cannot be reduced to final-value-only behavior.

The undeclared globals at absolute `0x11` and `0x0D` must not be modeled as byte destinations merely because nearby explicit pointer stores are byte-sized. Their assignments remain distinct from those pointer stores even if particular address calculations coincide. Unknown widths also prevent establishing their affected byte ranges or overlap with other accesses.

Dependencies may change memory, globals, registers, resources, or control flow. No dependency is assumed pure, preserving, returning, or nonretaining. Consequently:

- Fresh selector reads cannot be replaced by cached selectors.
- Explicit word rereads cannot be replaced by earlier results.
- Retained values remain distinct from later memory contents.
- Auxiliary channels have no independently verified preservation guarantee.

No atomicity, rollback, reentrancy, thread-safety, or idempotence is established. A fault or nonreturning dependency can leave an observable prefix applied. No explicit bounds checking, target validation, overflow checking, error translation, or cleanup sequence is represented.

## Dependencies

| Opaque identity | Established role | Unresolved contract |
|---|---|---|
| F-Dnn-ss | Individually ordered invocation sites above | Target identity, ABI, implicit inputs, effects, ownership, preservation, failure, return behavior |
| F-I01 | Interrupt service invoked with immediate `0xA8` | Dispatch, state changes, continuation |
| F-I02 | Invalid-instruction termination handling | Trap, process termination, or other environmental response |

Apparent paired results do not establish a public 64-bit return ABI. Auxiliary outputs do not establish stable state across calls. Stack-address forwarding establishes neither ownership transfer nor permission to retain that address.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry truncation.** An entry word of `0x123456AB` supplies initial byte stores of `0xAB`. Its logical right-by-22 value is `0x48`, supplying the later shifted-entry byte stores.

2. **Numeric selector destination.** A selector of `0xE0` selects address `0xF1`, not lookup base plus `0xF1`.

3. **Fresh versus retained selectors.** If intervening effects change a selector from `0x20` to `0x30`, fresh selected writes target `0x31` and `0x41`. A retained selector still contributes its earlier value where explicitly specified.

4. **Separate calls.** With loaded word `0x180`, stage 4 call 3 receives `3`; call 15 later receives three arguments of `3`. The calls and intervening effects remain separate.

5. **Top-byte read ordering.** A stage 22 index of `3` produces a word store at `0x44`, then a word read at `0x20`. If that read yields `0xAB112233`, the lookup base is `0xAB`. Call 5 follows the read.

6. **Repeated stores.** A stage 8 link producer of `3` produces consecutive link-base `+0x34` stores of `12`, then `24`. The later identical pair of stores is also two events.

7. **Halfword versus word.** A halfword-source word of `0x89ABCDEF` supplies a 16-bit store of `0xCDEF`; subsequent full-width propagation retains `0x89ABCDEF`. This establishes no byte order.

8. **Explicit reread.** If stage 20’s two `+0x74` reads return different words, call 15 receives the second. Stage 21 instead propagates its retained first field word.

9. **Distinct record origins.** In stage 26, the second-record-base `+4` read precedes the record-selector `+0x74` read, which precedes the selector `+1` byte store. Their origins cannot be conflated.

10. **Character expression versus destination width.** If the sixteen-scaled link base is `0x180`, stage 30’s global assignment has character-converted right-hand bit pattern `0x80`. The static evidence does not determine the converted numeric sign, destination width, extension, or final global bit pattern. The following explicit `+0x0D` byte store remains independently required.

11. **Two ordered `0x0D` assignments.** If the final selector is `0x25`, stage 31 assigns unsigned byte-valued expression `0x25` to the global. Later, stage 32 explicitly stores the retained byte at doubled-selector base plus `0x0D`, then assigns `0xC0` to that global. Neither global assignment establishes an 8-bit transfer.

12. **Interrupt and fault prefixes.** If F-I01 does not continue, later global assignments and transfers need not occur. A successful earlier payload store is not rolled back by a subsequent fault. Small addresses cannot silently be relocated to avoid faults.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid environmental configuration.
- Executability of the complete represented path.
- Architecture, instruction mode, ABI, and actual dependency targets.
- Signed-looking overflow, character signedness, conversions, and address-wrap semantics.
- Endianness, alignment, mapping, and access-fault behavior.
- Dependency effects, ownership obligations, and auxiliary-channel preservation.
- Whether apparent pairs are genuine 64-bit returns.
- Stack-access extent, lifetime, and retention permissions.
- Destination types, transfer widths, conversions, and alias extents for the globals at absolute `0x11` and `0x0D`.
- Width and alias extent of the overlapping-global zero assignment.
- Whether unusual low addresses are deliberate mappings or representation artifacts.
- Interrupt continuation, invalid-instruction handling, and any successful completion condition.

These unknowns do not remove the established event order or the widths of explicitly typed accesses.

## Evidence

Established static evidence consists of the supplied representation’s explicit transfer types, arithmetic relationships, constants, retained-versus-reread distinctions, invocation order and arguments, global assignment expressions, software interrupt, and terminal invalid-instruction marker.

The global declarations needed to establish destination widths at absolute `0x11` and `0x0D` are absent. The right-hand character conversion, unsigned selector byte, and constant `0xC0` do not supply those declarations.

Warnings concerning invalid instruction data and overlapping globals limit executable-control-flow and storage-layout claims. Record-like organization and packed-field purpose remain inference only.

No implementation access, independent instruction inspection, dependency inspection, or runtime tests have been performed. The acceptance examples describe conditional implications of static evidence, not observed executions.
