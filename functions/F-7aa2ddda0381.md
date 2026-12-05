<!-- Trusted provenance: F-7aa2ddda0381; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7aa2ddda0381

## Purpose

The established behavior is an ordered trace of indirect invocations, computed-address 32-bit writes, dependent word reads, and byte-selected writes. A conditional publication region and an overflow-conditioned loop precede an unconditional final loop. No normal return is represented.

Application-level purpose is unknown. Address scaling and repeated offsets do not establish allocation, initialization, serialization, rendering, or cleanup.

This contract describes static evidence, conditional on execution reaching each operation. Unknown dependencies may modify memory, fail, divert control, or never return.

## Interface

### Inputs

The represented interface has four 32-bit arguments:

| Position | Explicit use |
|---|---|
| First | None in the represented body. |
| Second | First invocation input; scaled by 256 for the first word-write address. |
| Third | Stored directly; also supplied four-scaled to dependencies. |
| Fourth | Stored directly, doubled, and shifted left by 25 bits. |

Implicit inputs include an entry dispatch value, secondary result-register contents, split dependency results, an overflow-condition input, existing memory, and one sampled 32-bit global.

Absence of explicit use does not establish absence of implicit access under an unknown calling convention.

### Outputs and arithmetic

There is no represented return value or normal completion. Outputs are the reached invocation and memory-access trace.

Unless stated otherwise:

- Arithmetic and address formation retain the low 32 bits.
- Left shifts discard bits above bit 31.
- Unsigned right shifts introduce zeros.
- Word reads and writes transfer 32 bits.
- Byte reads are unsigned; byte writes retain only the low eight payload bits.
- Split results have represented low and high 32-bit halves.

These are machine-width interpretations of the supplied representation, not claims about portable signed-language arithmetic.

Every reached invocation target and memory address must be usable for execution to continue. No represented validation establishes this. Alignment, byte order, calling conventions, and fault handling remain documented_only.

## Behavior

### Trace conventions

A **publication** writes a word at a computed address. Offsets `0x14`, `0x24`, and `0x74` are byte offsets, not established object fields.

A **byte selection at a base** reads the byte at that base plus one, then writes at the byte’s numeric value plus `0x11`. Its destination is therefore between `0x11` and `0x110`, inclusive, not relative to the source base. Fresh selections are separate reads, including when an earlier selection used the same base.

A **common group** means five ordered F-000000000002 invocations. Only the first has the explicitly stated arguments; the following four have no displayed arguments, and the fifth supplies the described result. This convention does not imply absence of implicit inputs. The entry invocation instead uses F-000000000001.

Copies of publications below use retained payloads; they do not imply additional memory reads. All explicitly described readbacks are separate accesses.

### Initial publications

The initial transactions occur in this order:

| Transaction | First explicit invocation inputs | Following access |
|---|---|---|
| 1 | Second argument | Publish twice the fourth argument at 256 times the second argument plus `0x14`. |
| 2 | Four times result 1 | Publish four times result 2 at sixteen times result 2 plus `0x14`. |
| 3 | Four times the third argument | Overwrite the retained transaction-2 destination with twice the fourth argument. |
| 4 | Four times result 3 | Publish four times result 4 at sixteen times result 4 plus `0x14`. |
| 5 | Four times result 4 | Publish four times result 4 at four times result 4 plus `0x14`. |
| 6 | Four times result 5 | Publish the third argument at 2048 times a secondary-register result plus `0x24`; then read that base plus `0x74`. |

Each transaction contains five invocations.

A further common group receives the fourth argument shifted left by 25 and the third argument shifted left by two. Afterward, using the loaded word as a base, publish the fourth argument at `0x24`, then freshly read `0x74`.

A group receives that read. Its split result supplies a publication at sixteen times its low half plus `0x14`, carrying its high half shifted left by eleven.

Next:

- Pass four times that low half to a group; publish the retained four-scaled low half at four times the new result plus `0x14`.
- Pass four times the new result to another group. A secondary-register result supplies both a destination scaled by 16384 and a payload scaled by 4096.
- Read the word at the 4096-scaled address plus `0x14`; retain twice that read.
- Run a group receiving the 4096-scaled value, then overwrite the retained 16384-scaled destination with the fourth argument shifted left by 25.

### Retained-slot transformations

Four publication pairs follow. Each initially publishes four times a selector at sixteen times that selector plus `0x14`. A subsequent group runs before the same retained destination is overwritten.

| Pair | Subsequent group inputs | Replacement |
|---|---|---|
| First | Selector shifted left by 29; four times the retained doubled readback; twice a fresh word read at four times the selector plus `0x14` | Four times the retained doubled readback |
| Second | Sixteen times selector; selector shifted left by 29; twice a fresh read at four times selector plus `0x14` | Sixteen times selector |
| Third | Selector scaled by 128, twice; selector shifted left by 29; its split-result high half shifted left by twelve | Selector scaled by 128 |
| Fourth | Selector scaled by 64, twice; twice a fresh read at four times selector plus `0x14` | Selector scaled by 64 |

The first selector comes from a group receiving four times the preceding result. Between pairs, a group receives four times the intervening result and supplies the next selector. The third selector is a split result’s low half.

### Byte-selected and fixed-operand region

A group receiving four times the fourth pair’s intervening result produces an unsigned result. Select through the fourth argument shifted left by 25 and write four times that result. Run a group receiving that four-scaled value, then select through the retained four-scaled value and write the original result masked to 30 bits and shifted right by twenty.

Another group receives four times the latest result. Select at 16384 times its result and clear the selected destination; retain the selector byte and four times the result.

A group receives zero. Freshly read address one and write the earlier selector’s low seven bits shifted left by three through that fresh selection. A group receiving four times the latest result follows. Read address one again, clear its selected destination, and retain this newer byte.

Use the newer byte shifted left by 25 as a selection base. A group receives the retained four-scaled result shifted left by ten. Write that retained value masked to 22 bits and shifted right by twelve through the selection. A group receiving four times the latest result intervenes before a fresh selection at the same base is cleared.

The fixed operands and their 32-bit consequences are:

| Expression | Value |
|---|---:|
| First operand | `0x441632C0` |
| Second operand | `0x0882C658` |
| First shifted left by twelve | `0x632C0000` |
| First shifted left by sixteen | `0x32C00000` |
| Second scaled by 1024 | `0x0B196000` |
| `0x32C00000` scaled by sixteen | `0x2C000000` |
| `0x32C00000` shifted left by twelve | Zero |

A group receives `0x0B196000`. Selection through that base writes `0x2C`, the byte-truncated masked fragment of the second operand. A group receiving four times the latest result follows; a fresh selection through the same base is then cleared.

### Conditional publication region

The latest result is multiplied by four before the first zero test:

- Nonzero retains that four-scaled result and selects `0xB0000000` as a later byte-payload source.
- Zero retains `0x632C0000` and selects zero.

F-000000000003 receives the tested four-scaled result. A common invocation supplies an argument to another F-000000000003 invocation. A common invocation and a common group receiving zero follow. Selection through `0x2C000000` then writes the selected payload shifted right by 22: byte `0xC0` or zero.

A group receives four times the latest result. Its own four-scaled result is tested:

- Zero skips two publications and their intervening invocations; the split intermediate is zero.
- Nonzero publishes the four-scaled result at sixteen times its unscaled result plus `0x14`, replaces the retained selection value with that payload, runs a group receiving `0x5800`, and publishes the retained payload at four times the new result plus `0x14`. An invocation receiving that four-scaled destination base supplies the split intermediate.

Both paths invoke F-000000000002 with the intermediate’s low and high halves, then make three common invocations. The initial target depends on the branch: `0x0882D795` when skipped, `0x0882D825` when executed.

Retain the resulting word shifted left by 29. Publish zero at `0x2C000024`, then read `0x2C000074`. F-000000000005 receives that loaded base and the retained shifted word. A common result is forwarded through a group. Publish the retained selection value at the loaded base plus `0x24`, freshly read its `0x74` word, and pass the read to a group.

### Readback chain and overflow-conditioned loop

The next result selects a sixteen-scaled destination receiving the retained left-29-shifted word. A group receiving four times that result runs before the same destination receives the same payload again.

Subsequent groups and accesses establish this sequence:

- Publish four times a selector at sixteen times it plus `0x14`.
- After a group receiving four times that selector, publish the selector shifted left by 30 at **64 times that selector plus `0x14`**.
- Publish another result four-scaled at its sixteen-scaled destination; retain its sixteen-scaled value as a byte-selection base.
- Run a group receiving the earlier four-scaled selector shifted left by 28; publish the newer four-scaled value at itself plus `0x14`.
- Publish another result four-scaled at its sixteen-scaled destination, then read at its four-scaled value plus `0x14`.
- Run a group with three equal four-scaled arguments and the unscaled result shifted left by 30.
- Publish the retained four-scaled value at four times the new result plus `0x14`. Read another word at the first read’s unsigned upper ten bits plus `0x14`.
- Run a group receiving four times the latest result, then write the second read’s low byte through the retained selection base.
- F-000000000003 receives the retained sixteen-scaled-base selector shifted left by sixteen and the second read doubled. Results pass through common and F-000000000004 invocations.

The overflow-conditioned loop executes at least once. Its initial byte payload is the second read’s unsigned upper ten bits. Each iteration:

1. Makes three common invocations, reads and retains a selector byte, and writes the current payload through it.
2. Runs a group receiving four times the preceding result, then freshly selects and clears.
3. Calls F-000000000004 with the retained selector; forwards a common result through a group.
4. Freshly selects and clears again.
5. Runs a group receiving four times the preceding result, retains four times its result, and sets the next payload to zero.

The represented overflow input controls repetition; no explicit assignment to it appears. If invariant and nonzero, it prevents exit.

On exit, publish the last four-scaled result at 4096 times the retained selector plus `0x14`. Sample the global before subsequent calls. F-000000000003 receives the selector shifted left by fourteen; a later group receives the retained four-scaled result shifted left by 28. Four times its final result initializes the final loop.

### Final-loop carried state

The final loop is unconditional.

| State | First entry | Back-edge entry |
|---|---|---|
| Opening write address | Four-scaled pre-loop result plus `0x14` | Previous final selector byte plus `0x14` |
| Opening payload | Last four-scaled overflow-loop result | Four times the result immediately following the previous second F-000000000007 invocation |
| Dependent-read address | Sampled global shifted right by 22, plus `0x14` | `0x14` |
| Opening group argument | Four-scaled pre-loop result | Previous late publication selector multiplied by four |
| Value used in the later carried-value dispatch | Zero | Result immediately following the previous second F-000000000007 invocation |

The opening write precedes the dependent read, which precedes the opening group. The global is not resampled. The opening argument changes independently of the selector byte governing the next opening write.

### Final-loop phases

The following descriptive result names identify retained values, not recovered source identifiers.

1. **Opening split.** The opening group produces a split result. Retain four times its low half as the **opening scaled low half**. Select through the carried byte base and write the dependent read’s upper-ten-bit fragment.

2. **High-half dispatch.** F-000000000005 receives the opening high half. A common result is forwarded to a group together with the opening scaled low half shifted left by 28. Freshly select and clear the carried byte destination.

3. **First scaled publication.** A group receives four times the preceding result. Another group receives its four-scaled result twice. Publish four times this latter group’s result at 4096 times the opening scaled low half plus `0x14`. The intervening group before the copy explicitly receives the **opening scaled low half shifted left by fourteen**. Copy the retained payload to four times that group’s result plus `0x14`.

4. **Second split.** A group receives four times the copy’s destination selector and produces another split result. Through a selection base of 16384 times the opening scaled low half, write the preceding publication payload masked to 30 bits and shifted right by twenty.

5. **Second high-half dispatch.** F-000000000005 receives the second high half. A common result is forwarded; a subsequent common invocation supplies a split result to an invocation receiving both halves, followed by two common invocations. Clear through the second split’s low half shifted left by 30.

6. **Retained publication selector.** A group receives four times the preceding result. Retain its result as the **publication selector**, and retain four times that selector. Clear through sixteen times the second split’s low half. F-000000000004 receives that low half shifted left by twelve. Forward a common result to a group together with the carried value shifted left by 28, then freshly select and clear again.

7. **Shifted publication.** Run a group receiving four times the preceding result. Publish the publication selector shifted left by fourteen at 4096 times its four-scaled value plus `0x14`. F-000000000006 explicitly receives the **four-scaled publication selector shifted left by fourteen**, equivalent to the unscaled selector shifted left by sixteen—not the published payload. After a common invocation, a group receives the retained payload shifted left by 28, necessarily zero, and a secondary-register value. Copy the retained payload to four times the group’s result plus `0x14`.

8. **Fragment and forwarding.** A group receives four times that copy’s destination selector; retain its result as the **next selector** and its four-scaled value. Write the prior shifted payload’s masked high fragment through the retained byte base. F-000000000005 receives the publication selector shifted left by 26. Forward a common result together with the four-scaled next selector shifted left by 28, then forward a split low/high pair. Freshly select and clear.

9. **Four-input group.** A group receives four times the preceding result. Publish its four-scaled result at 4096 times the four-scaled next selector plus `0x14`. The next group receives the next selector shifted left by twelve twice, that selector shifted left by fourteen, and the newly published payload. Copy the retained payload to its result-selected four-scaled destination.

10. **Two publication pairs.** Each pair obtains a selector from a group receiving four times the preceding copy’s destination selector, publishes four times the new selector at sixteen times it plus `0x14`, runs a group with three equal four-scaled arguments, and copies the payload to a four-scaled result-selected destination. Retain the second pair’s copy destination selector for phase 12.

11. **Direct zero writes.** Use the second pair’s publication selector shifted left by 30 as the direct-byte base. A group receives four times the second copy’s destination selector and produces an unsigned result. Write zero directly at base plus `0x11`, then base plus one. The first F-000000000007 invocation explicitly receives **that unsigned result shifted left by two**. Forward a common result through a group; repeat the two direct zero writes in the same order.

12. **Late publication.** A group receives four times the preceding result and supplies the late selector. Publish the retained second-pair copy destination selector shifted left by 31 at sixteen times the late selector plus `0x14`. Retain four times the late selector as the next opening argument.

13. **Second alternate dispatch.** Read at the phase-11 unsigned result masked to 30 bits, shifted right by twenty, plus `0x14`. F-000000000007 receives four times the late selector. Retain the following common invocation’s result for the next iteration. A group receives the loaded word’s upper ten bits shifted left by 28. Publish zero at four times its result plus `0x14`.

14. **Final selection.** A group receives four times that zero-publication selector and produces an unsigned result. Select through the direct-byte base and write four times the unsigned result. F-000000000008 receives the same four-scaled value. Forward a common result through a group together with the unsigned result shifted left by 30. Freshly read and retain the final selector byte; write the unsigned result’s masked high fragment through it.

15. **Back edge.** The final common group explicitly receives **the immediately preceding group’s result shifted left by two**. Reset the dependent-read index to zero and repeat with the carried state above. The direct-byte base becomes the carried byte base.

## Side effects

Every reached write is observable, including repeated clears, retained-slot overwrites, low-address writes, and writes separated by dependency calls. A later failure does not establish rollback.

No explicit allocation, release, resource acquisition, or ownership transfer is established. Passing a value establishes neither memory validity nor ownership. Dependencies are not assumed to preserve globals, memory, flags, or resources.

Atomicity, concurrency, reentrancy, barriers, and device-memory semantics remain documented_only.

## Dependencies

Opaque IDs distinguish invocation forms, not established callee identities. Targets use 32-bit base-plus-displacement arithmetic.

| ID | Target form |
|---|---|
| F-000000000001 | Entry dispatch value plus `0xFFE` |
| F-000000000002 | Retained dispatch base plus `0xFFE` |
| F-000000000003 | Base plus `0xFEC` |
| F-000000000004 | Base plus `0xFD8` |
| F-000000000005 | Base plus `0xFC4` |
| F-000000000006 | Base plus `0xF92` |
| F-000000000007 | Base plus `0xFF6` |
| F-000000000008 | Base plus `0xF88` |

The first final-loop opening target is `0x0882DCA5`; back-edge opening targets are `0x0882E41D`. Actual signatures, implicit arguments, secondary-result conventions, identities, and failure behavior are unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

- Second argument 3 and fourth argument 5 produce the first publication of 10 at `0x314`.
- Doubling `0x80000000` produces zero. Multiplying `0x40000000` by four produces zero and satisfies either relevant zero test.
- Selector byte 255 selects `0x110`. Fresh selectors 2 and 9 select `0x13` and `0x1A`.
- The fixed region publishes zero at `0x2C000024`; its conditional byte payload is `0xC0` or zero.
- A pre-overflow selector of 3 produces the sixty-four-scaled publication at `0xD4`, carrying `0xC0000000`.
- Sampled global `0x00800000` makes the first final-loop dependent read address `0x16`; later iterations read `0x14`, regardless of global changes.
- Opening scaled low half 12 makes phase 3’s intervening group argument `0x30000`.
- Publication selector 1 makes phase 7’s payload `0x4000` but F-000000000006’s argument `0x10000`.
- Phase-11 unsigned result `0x40000001` makes the first F-000000000007 argument 4 after truncation.
- A phase-14 forwarding-group result of 7 makes phase 15’s explicit argument 28.
- Final selector byte 9 makes the next opening write address `0x1D`; it does not determine the separate opening argument.
- The late left-31 publication carries zero for an even retained source and `0x80000000` for an odd source.
- No finite number of final-loop iterations permits a represented normal return.

## Uncertainties

The following remain documented_only:

- Application purpose, valid entry context, and completeness of recovered control flow.
- Dependency identities, signatures, implicit inputs, effects, and ownership behavior.
- Secondary-register provenance.
- Address validity, alignment, byte order, and fault handling.
- Relationship between the represented overflow input and processor flags.
- Global identity and semantics.
- Semantic provenance of fixed operands.

Structured offsets may suggest records or encoded references; that is inferred intent only. Explicit arithmetic, invocation arguments, retained-state updates, and access ordering remain established independently of these unknowns.

## Evidence

The evidence is the supplied implementation-derived representation: four represented arguments, explicit byte and word accesses, indirect target arithmetic, split results, two post-scaling zero tests, an overflow-conditioned loop, and an unconditional final loop.

The final-loop representation explicitly establishes all four dispatch inputs highlighted above: the opening scaled low half shifted by fourteen, the four-scaled publication selector shifted by fourteen, the phase-11 unsigned result shifted by two, and the immediately preceding result shifted by two at the back edge.

Warnings about omitted unreachable material and overlapping global symbols limit confidence in interface and control-flow recovery; they establish no additional behavior.

No implementation access beyond the supplied representation, dependency inspection, or runtime testing has been performed.
