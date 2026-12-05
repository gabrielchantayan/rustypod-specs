<!-- Trusted provenance: F-cd19faf6e32b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cd19faf6e32b

## Purpose

F-cd19faf6e32b performs an ordered sequence of indirect calls, selector-mediated byte writes, direct 32-bit memory accesses, conditional constructions, a condition-controlled repetition phase, and an unconditional final loop.

No application-level purpose is established. Repeated offsets suggest structured storage, but allocation, linking, device control, and teardown are possible interpretations, not established operations.

This contract describes supplied static evidence. It does not establish that the represented operations can execute successfully on a particular machine.

## Interface

### Incoming state and completion

The represented function declares no explicit parameters or return value. It nevertheless consumes incoming machine state:

| Contract label | Width and role |
|---|---|
| A | 32-bit address-like value; initial byte payload and selector base |
| B | 32-bit unsigned value; initial selector base and packed-byte source |
| C | 32-bit unsigned working value; scaled arguments and byte extractions |
| Incoming control address | Determines the first indirect-call target |
| Incoming overflow condition | Controls continuation of the first repetition phase |

These are contract labels, not ABI parameter names or source identifiers.

No normal return is visible. Reaching the final loop requires successful memory accesses, returning dependencies, continuation after breakpoint 8, and termination of the first repetition phase.

### Widths, arithmetic, and access notation

Byte accesses are 8 bits. Direct word accesses and address-like operands are 32 bits. Some dependency outputs are represented as paired low and high 32-bit halves. Other sites consume an additional 32-bit output distinct from the primary result.

All offsets are byte offsets. Adjacent indexed words are four bytes apart.

The following notation describes accesses without asserting object types:

- **Selector write through X:** freshly read the unsigned byte at X + 1, then store one byte at the address equal to that selector + 0x11. The destination ranges from 0x11 through 0x110; it is not generally X + 0x11.
- **Field:** a direct 32-bit access at the stated base plus offset.
- **Extraction-12:** mask a 32-bit value with 0x003FFFFF, logically shift right by 12, then truncate to eight bits.
- **Extraction-20:** mask with 0x3FFFFFFF, logically shift right by 20, then truncate to eight bits.
- **Five-call group:** five successive indirect calls. Listed arguments belong to the first call unless stated otherwise.

A call with no displayed arguments is not established to consume no machine state.

Arithmetic examples use 32-bit wrapping multiplication, left shifts, and address addition. Byte writes retain only the low eight bits. Unsigned right shifts are logical. Some represented expressions use signed operands; executable signed-overflow and signed-shift semantics remain unresolved.

Different address expressions can alias. Required fresh reads cannot be replaced with previously retained values merely because an earlier write appears related.

### Preconditions and errors

Progress requires readable and writable addresses, executable indirect targets, compatible calling conventions, and appropriate handling of breakpoint 8. No visible validation establishes alignment, address validity, memory lifetime, or target safety.

There is no explicit error result, rollback, or recovery path. An access fault, trap, nonreturning dependency, or external intervention may prevent every later effect.

## Behavior

### Entry and initial conditional

The first selector write, through B, stores A’s low byte. Five calls follow; the first uses the incoming-control-derived target.

A selector write through A then stores the low byte of `(B masked with 0x1F) × 32`. After truncation, only B’s lowest three bits contribute.

A second five-call group begins with four times the preceding result. Let its final result be T and let U be four times T.

- When U is nonzero, retain A as selector base, U as working result, and zero as the pending byte.
- When U is zero, first write zero through A. Replace the selector base with T shifted left by 30 and retain extraction-12 of C as the pending byte. Execute four calls beginning with C shifted left by 10, assign zero to working C, then execute the fifth call and retain its result.

The pending extraction and branch argument use C before its zero assignment.

Write the pending byte through the selected base. Five calls begin with four times the working result. Breakpoint dependency F-000000000004 follows with immediate 8.

Under wrapping arithmetic, T equal to 0, 0x40000000, 0x80000000, or 0xC0000000 selects the zero branch. Its replacement selector base is zero in each case.

### Initial word constructions

After breakpoint continuation, write zero through the current selector base.

Let V be the result immediately preceding the breakpoint. Five calls begin with four ordered arguments: 1024 × C, 4 × V, V shifted left by six, and 4 × V. Then write extraction-12 of C through 1024 × C.

Five further calls begin with four times the latest result and produce R. Define P = 4 × R and Q = P + 8. The following word writes occur in order:

| Destination | Payload |
|---|---|
| P | R shifted left by 13 |
| P + 4 | V shifted left by eight |
| 16 × R + 0x14 | The same retained payload as the preceding write |

After five calls beginning with P, store 2 × Q at 1024 × R + 0x14.

Two further constructions follow intervening result-producing groups:

1. Store a source’s fourfold value at its sixteenfold base + 0x14. Five calls begin with 4 × P; overwrite that original field with 2 × Q.
2. Store another source’s fourfold value at its sixteenfold base + 0x14. Five calls begin with that fourfold value; store the same payload at its fourfold base + 0x14.

### Linked accesses and additional outputs

A subsequent group exposes an additional output. At 2048 times that output + 0x24, store P; then read the word at the same scaled base + 0x74 as a linked base.

Five calls begin with Q shifted left by 25 and 4 × P. Store Q at the linked base + 0x24. Freshly read its +0x74 word as the next five-call group’s first input.

That group returns paired halves. Store the high half shifted left by 11 at sixteen times the low half + 0x14. Five calls begin with four times the low half; store that retained fourfold payload at four times the newer result + 0x14.

Another group exposes additional output E:

- Store 4096 × E at 16384 × E + 0x14.
- Read 4096 × E + 0x14 and retain twice that word as W.
- Execute five calls beginning with 4096 × E.
- Overwrite the original 16384-scaled field with Q shifted left by 25.

The read and overwritten field have different address expressions.

Four more source constructions initially store 4 × source at 16 × source + 0x14:

| Source | Fresh read before calls | First call’s ordered inputs | Original-field overwrite after five calls |
|---|---|---|---|
| X1 | 4 × X1 + 0x14 | X1 shifted left by 29; 4 × W; twice the read word | 4 × W |
| X2 | 4 × X2 + 0x14 | X2 shifted left by four; X2 shifted left by 29; twice the read word | X2 shifted left by four |
| X3, accompanied by a high half | None | X3 shifted left by seven, repeated twice; X3 shifted left by 29; high half shifted left by 12 | X3 shifted left by seven |
| X4 | 4 × X4 + 0x14 | X4 shifted left by six, repeated twice; twice the read word | X4 shifted left by six |

### Selector transitions and retained payload

A result supplies a fourfold byte payload written through Q shifted left by 25. After five calls beginning with that fourfold value, write extraction-20 of the original result through its fourfold base. The extraction does not use the newer group’s result.

A later group produces S. Retain F = 4 × S. Read the selector at 16384 × S + 1 and write zero to its selected destination.

Dependency-separated operations then:

- Write the retained selector, masked with 0x7F and shifted left by three, through base zero.
- Freshly read address 1, retain that selector, and write zero to its selected destination.
- Form a selector base from this latter selector shifted left by 25.
- Execute five calls beginning with F shifted left by 10.
- Write extraction-12 of F through the newly formed base.
- Execute another five calls, then write zero through that base.

F remains the represented retained operand across these calls; it is not replaced by their primary results.

Two literal arithmetic operands are K = 0x441632C0 and L = 0x0882C658. Five calls begin with 1024 × L, followed by a selector write through that base containing extraction-12 of L. These literals do not establish valid storage.

### Later conditionals and linked fields

Initially retain K shifted left by 12 and form unsigned M = K shifted left by 16.

A newer fourfold result controls the first conditional. If nonzero, replace the retained value with that result and set a separate unsigned value to the earlier K-derived retained value shifted left by 10. Otherwise preserve the K-derived value and leave the separate value zero.

Both paths write zero through 1024 × L. An alternative-target call receives the tested fourfold result. Further calls forward an opaque output, followed by five calls beginning with zero.

Write the separate unsigned value logically shifted right by 22 through 16 × M. Under wrapping arithmetic, the nonzero-path byte is 0xC0; the zero-path byte is zero.

A second conditional starts with a zero pair. If another fourfold result is nonzero:

- Store it at sixteen times its source + 0x14 and make it the retained branch-selected value.
- Execute five calls beginning with M masked with 0x0FFFFFFF and logically shifted right by 11.
- Store the retained payload at four times the newer result + 0x14.
- Call with that newer fourfold base and retain the paired output.

The zero path omits these effects. The following call receives the selected pair’s low and high halves, both zero on that path. Under wrapping arithmetic, M is 0x32C00000 and the conditional transformed argument is 0x5800.

Shift M left by 12 and that intermediate value left by 12 again. Store the resulting payload once at 16 × M + 0x24, then read 16 × M + 0x74. The payload is zero under wrapping arithmetic.

An alternative-target call receives the read base and a newer result shifted left by 29. After calls forwarding an opaque output, store the retained branch-selected value at the read base + 0x24. Freshly read its +0x74 word for five calls.

Their result’s sixteenfold field receives the retained shift-left-by-29 payload twice, with five calls between the writes.

Three more constructions follow:

1. Source N stores 4 × N at 16 × N + 0x14; after five calls, store N shifted left by 30 at 64 × N + 0x14.
2. Another source stores its fourfold payload at its sixteenfold field and, after five calls beginning with an earlier retained fourfold value shifted left by 28, at its own fourfold field.
3. A third source stores its fourfold payload at its sixteenfold field, then reads its fourfold field. Five calls begin with the payload repeated three times and the source shifted left by 30. Store the payload at a newer result’s fourfold field. Only then read a word at the earlier read word logically shifted right by 22, plus 0x14.

After five calls, write this second read’s low byte through the second construction’s sixteenfold base. Further calls receive that construction’s source shifted left by 16 and twice the second read, then forward opaque outputs. The second read logically shifted right by 22 becomes the first repetition phase’s initial unsigned payload.

### First repetition phase

The first loop executes at least once. Each iteration:

- Performs three leading calls.
- Retains a fresh selector through the established base and writes the unsigned payload’s low byte.
- Executes five calls, then writes zero through a fresh selector.
- Calls with the retained selector and forwards an opaque output through further calls.
- Writes zero through another fresh selector.
- Executes five calls producing a final fourfold result.

At iteration end, both the unsigned payload and a separate carried scalar H become zero. Only the first iteration can use a nonzero pre-loop payload.

The represented overflow condition is not explicitly reassigned. Zero permits exit; nonzero repeats. Its relationship to executable processor flags remains documented_only.

After exit, store the final fourfold result at 4096 times the iteration’s retained selector + 0x14, then read a 32-bit global word. An alternative-target call receives the selector shifted left by 14. After one intervening call, the next receives the final fourfold result shifted left by 28. Four further calls supply the initial fourfold-result base for the final loop.

### Final unconditional loop

The final loop carries independently retained values:

| State | First iteration | Subsequent iterations |
|---|---|---|
| Opening-store base | Initial fourfold-result base | Selector retained near the preceding iteration’s end |
| Opening-store payload | First loop’s final fourfold result | 4 × replacement H |
| Opening unsigned read state | Global word | Zero |
| Selector base | Established pre-loop base | Base derived within the preceding iteration |
| Opening call argument | Initial fourfold-result base | 4 × Z |
| H | Zero from the first loop | Replacement output described below |

H is not derived from the first opening-store payload.

Each iteration opens with a word write at opening-store base + 0x14, followed by a word read at opening unsigned read state logically shifted right by 22, plus 0x14.

Five calls begin with the independently carried opening argument and produce an **opening pair**. Let D be four times its low half. Write the opening read word logically shifted right by 22 through the carried selector base.

An alternative-target call consumes the opening pair’s high half. The next call supplies an opaque output; five calls then begin with that output and D shifted left by 28. Write zero through the carried selector base.

Subsequent calls include five beginning with a result’s fourfold value repeated twice. Let A1 be the resulting fourfold payload. Store A1 at 4096 × D + 0x14. Five calls begin with D shifted left by 14, followed by a store of A1 at the newer result’s fourfold field.

The next five-call group produces a **bridge pair**. Define **J as four times this bridge pair’s low half**. Write extraction-20 of A1 through 16384 × D, then immediately call the alternative-target dependency with the bridge pair’s high half.

The bridge pair is distinct from the **forwarding pair** produced afterward. After the bridge-high-half call, an opaque output is produced and forwarded; a subsequent call produces the forwarding pair, whose low and high halves are passed together to the next call. Two further calls precede the next selector write. The forwarding pair does not supply J, and no equality between these pairs is established.

All following J-derived operations use the retained bridge-derived value:

- Write zero through J × 0x10000000.
- Calls produce source T1; retain B1 = 4 × T1.
- Write zero through 4 × J.
- An alternative-target call receives J shifted left by 10.
- After an opaque output is produced, five calls begin with that output and H shifted left by 28.
- Further calls precede another zero write through 4 × J.

The first iteration’s H-derived argument is zero.

Define P1 = T1 shifted left by 14. Store P1 at 4096 × B1 + 0x14. An alternative-target call receives B1 shifted left by 14. After one call, the next receives P1 shifted left by 28 and an additional 32-bit output word. Four further calls precede storing P1 at a newer result’s fourfold field. Under wrapping arithmetic, P1 shifted left by 28 is zero.

Further calls produce T2; retain B2 = 4 × T2. Write extraction-20 of P1 through 4 × J. An alternative-target call receives T1 shifted left by 26. After an opaque output is produced, a call receives that output and B2 shifted left by 28. Calls then forward paired halves. Write zero through 4 × J.

Calls produce fourfold payload A2. Store A2 at 4096 × B2 + 0x14. The matching newer-field construction begins with four ordered arguments: 1024 × B2, 1024 × B2 again, T2 shifted left by 14, and A2. Four further calls precede storing A2 at the newer result’s fourfold field.

Two more constructions each store a source’s fourfold payload at its sixteenfold field, execute five calls beginning with that payload repeated three times, and store it at a newer result’s fourfold field.

The second construction’s source multiplied by 0x40000000 becomes the new selector base. Retain its matching newer-field source as Y. Further calls produce unsigned output U.

Directly clear new base + 0x11, then new base + 1. These writes do not read selectors. Calls receive 4 × U and forward an opaque output before a second direct clear pair in the same order.

Five calls produce Z. Retain 4 × Z as the next opening argument. Store Y shifted left by 31 at 16 × Z + 0x14. Read a word at U masked with 0x3FFFFFFF, logically shifted right by 20, plus 0x14.

An alternative-target call receives 4 × Z. The following call supplies replacement H. Subsequent calls begin with the latest read word logically shifted right by 22 and then left by 28; their resulting fourfold field receives an explicit 32-bit zero.

Further calls produce T3. Write its fourfold value through the new selector base. An alternative-target call receives 4 × T3; after an opaque output is produced, a call receives that output and T3 shifted left by 30.

After more calls, freshly read the new base’s selector. Use it both to select the destination for extraction-20 of T3 and as the next opening-store base.

Five final calls precede resetting the opening unsigned read state to zero and setting the next opening-store payload to 4 × replacement H. H also supplies the next iteration’s H-shifted-left-by-28 argument. Subsequent opening reads therefore use address 0x14. No exit is visible.

## Side effects

Memory effects are ordered and nontransactional. Repeated writes remain distinct even when their destinations and payloads match.

Dependencies may observe earlier writes and affect subsequent reads, globals, condition state, or memory lifetimes. Directly clearing a selector location does not establish that a later selector read returns zero.

No allocation, release, ownership transfer, reference counting, synchronization, or lifetime extension is established. Address-like values and linked reads do not establish ownership.

## Dependencies

| Opaque ID | Static role |
|---|---|
| F-000000000001 | Initial indirect call derived from incoming control state |
| F-000000000002 | Indirect-call sites using the predominant target adjustment |
| F-000000000003 | Indirect-call sites using alternative target adjustments |
| F-000000000004 | Software breakpoint with immediate 8 |

These are contract-local classifications, not proof that grouped sites resolve to one function. Actual targets and calling conventions remain unknown.

Displayed arguments and consumed outputs establish data dependencies, not semantic meanings. No dependency is assumed to preserve globals, preserve memory contents, own memory, or release memory. Distinct result-producing calls are not assumed to return equal values.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume the relevant accesses succeed and dependencies return.

1. **Selector addressing:** If B + 1 contains 0x7F and A’s low byte is 0xA6, the first write stores 0xA6 at 0x90.

2. **Initial boundary:** With T = 0x40000000 and C = 0x1234 under wrapping arithmetic, take the zero branch. Its pending byte is 1 and initial call argument is 0x0048D000. Four calls precede C becoming zero; the fifth follows.

3. **Distinct field addresses:** X2 = 1 requires a write of 4 at 0x24, then a read at 0x18. A read word of 7 contributes doubled argument 14. X3 has no corresponding read.

4. **Retained extraction:** If F is 0x1234, its later call group begins with 0x0048D000 and its subsequent selector write stores 1, independently of that group’s primary result.

5. **Conditional omission:** The second later conditional’s nonzero path passes 0x5800 under wrapping arithmetic. Its zero path omits the conditional writes and calls, then forwards two zero halves.

6. **Separate writes:** N = 1 requires writes of 4 at 0x24 and, after five calls, 0x40000000 at 0x54. The twice-shifted M construction instead performs one linked-field write.

7. **Independent pairs:** Suppose the bridge pair’s low half is 1 and the later forwarding pair’s low half is 2. J is 4, not 8. The J-derived selector bases are consequently 0x40000000 and 0x10, and the J-derived shifted call argument is 0x1000. The bridge pair’s high half is consumed immediately after the A1 extraction write; the forwarding pair’s two halves are subsequently passed together.

8. **Independent H:** A nonzero initial opening-store payload does not change the first H-derived argument: it is zero. If replacement H later becomes 3, the next opening payload is 12 and the next H-derived argument is 0x30000000.

9. **Independent carried addresses:** If Z = 3 and the final retained selector is 0x7F, the next opening call receives 12, the opening write uses address 0x93, and the opening read uses 0x14.

10. **Ordered inputs:** B2 = 4, T2 = 1, and A2 = 8 produce the four ordered arguments 4096, 4096, 0x4000, and 8.

11. **Masked read:** U = 0x3FF00000 selects the later masked word-read address 0x413.

12. **Liveness:** Failure to resume after breakpoint 8 prevents subsequent effects. Entry into the final loop does not establish eventual return.

## Uncertainties

The following remain documented_only:

- Actual ABI, processor mode, endianness, alignment requirements, and address-space interpretation.
- Executable signed-overflow and signed-shift semantics.
- Relationship of the represented overflow condition to actual flags or dependency effects.
- Whether paired outputs represent genuine 64-bit returns, register pairs, or another convention.
- Production and ABI status of additional output words.
- Dependency identities, side effects, failure behavior, nonreturn behavior, and ownership rules.
- Meaning and external mutation of the global word.
- Validity of literal-derived addresses and low-address accesses.
- Breakpoint continuation, concurrency, reentrancy, and synchronization.

Structured-storage intent is inferred, not an established layout or ownership guarantee. Equality between the bridge and forwarding pairs is unknown and is not required by this contract.

## Evidence

Established static evidence consists of the supplied representation’s explicit access widths, operands, address expressions, branch predicates, retained-state assignments, call ordering, breakpoint, global read, and final unconditional loop.

For J specifically, the representation retains four times the bridge pair’s low half before consuming that pair’s high half. A later call produces a separate pair for joint forwarding. The J-derived selector bases and shifted argument continue to use the earlier retained value.

The representation also establishes F’s retained extraction, H’s zero initialization and later replacement, and the four ordered arguments of the A2 newer-field construction.

Comments, prior prose, and reviewer feedback are not independent behavioral authority. No dependency inspection, implementation execution, or runtime tests have been performed.
