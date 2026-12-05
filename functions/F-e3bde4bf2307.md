<!-- Trusted provenance: F-e3bde4bf2307; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e3bde4bf2307

## Purpose

F-e3bde4bf2307 is a four-argument operation that performs ordered indirect calls, computed 32-bit memory accesses, byte-selector-driven writes, conditional state changes, and loops.

The established contract is its memory and dependency interaction behavior. No application-level purpose—such as allocation, serialization, device configuration, construction, or release—is established.

There is no represented normal return. Execution that reaches the unconditional outer loop continues indefinitely if all subsequent calls return and memory accesses complete normally. Earlier execution can remain in a preliminary loop whose continuation depends on unresolved overflow-condition state.

This is a static behavioral specification. No runtime behavior has been verified.

## Interface

### Explicit inputs

The interface supplies four 32-bit words and no explicit result.

| Input | Established use |
|---|---|
| First | Address-like quantity; receives a 32-bit store at byte offset `0x14`. |
| Second | Opaque payload passed to the first dependency and later stored through the first input. |
| Third | Stored through a dependency-derived address and passed onward shifted left by two bits. |
| Fourth | Stored through another address; also supplies values shifted left by 25 bits and multiplied by `0x2000000`. |

The first, third, and fourth inputs are represented as signed 32-bit quantities. This does not establish valid application-level ranges or portable semantics for overflowing arithmetic. The second input has no established pointer, integer, handle, or ownership interpretation.

### Implicit inputs

Execution also depends on:

- An incoming link-related value used to select the first indirect target.
- Ordinary dependency results and implicit register outputs.
- Both 32-bit halves of represented 64-bit results.
- An incoming overflow-condition value.
- A global 32-bit word read after the preliminary loop.
- Mutable memory at computed addresses.
- The availability and behavior of indirect targets.

The explicit inputs alone do not determine execution.

### Preconditions and completion

Every reached target must be callable under the actual execution convention. Every reached address must support the specified access width and applicable alignment. These are environmental preconditions, not validations performed by this operation.

The represented interface defines neither a success result nor an error result. Faults, traps, nonreturning dependencies, and invalid accesses have no established recovery protocol.

## Behavior

### Widths, addressing, and ordering

Direct accesses use 8-bit bytes and 32-bit words. Represented 64-bit dependency results are split into low and high 32-bit halves. Byte writes retain only the low eight bits of their payloads.

Offsets are byte offsets. A word at offset `0x74` is sometimes read and retained as an address-like value; this does not establish a structure type or ownership relationship.

A **selected-byte write** means:

1. Read an unsigned 8-bit selector at the specified selector address.
2. Write one byte at the selector value plus `0x11`.

The destination therefore ranges from `0x11` through `0x110`. No table base or pointer-sized selector is established. Repeated selector expressions require fresh reads at their represented positions.

Unsigned right shifts are logical. Signed multiplication and left shifts are retained as represented arithmetic relationships; they do not independently establish portable overflow behavior. Numerical deductions labeled **32-bit wraparound** assume low-32-bit arithmetic and corresponding address formation.

Calls separate observable memory states. Neither repeated stores nor repeated reads may be collapsed merely because their expressions match. Dependencies may modify memory, globals, selectors, or condition state; addresses may alias.

### Initial argument publication

Five indirect calls precede the first direct store. The first receives the second input; the fifth produces an ordinary result. Only afterward is the second input stored at the first input plus `0x14`.

The next five-call group begins with that ordinary result shifted left by two bits. An implicit output determines a scaled base: the third input is stored at that output multiplied by `0x800`, plus `0x24`, and a word is then read from the same scaled base plus `0x74`.

That loaded word is retained across another five-call group. The group begins with two arguments: the fourth input shifted left by 25 bits and the third input shifted left by two bits. Afterward, the fourth input is stored at the retained address plus `0x24`. A fresh word read from that address plus `0x74` supplies the following call.

The retained address and its later-read field are distinct state: retaining the address does not preserve the field’s contents across dependencies.

### Word-oriented updates

A represented 64-bit result supplies an initial word update: its low half multiplied by `0x10`, plus `0x14`, is the destination; its high half shifted left by 11 bits is the payload. The low half multiplied by four is passed onward and, after another call group, stored through a different dependency-derived, four-scaled address.

A later implicit output produces an important two-store sequence:

- Store that output multiplied by `0x1000` at that same output multiplied by `0x4000`, plus `0x14`.
- Read a word at the `0x1000`-scaled address plus `0x14`; retain its doubled value.
- Execute five calls, the first receiving the `0x1000`-scaled value.
- Overwrite the original `0x4000`-scaled destination with the **fourth input shifted left by 25 bits**.

The final overwrite is argument-derived, not merely another dependency-derived scaled store. Its destination is the original calculated destination, not the result of the intervening fifth call. Intervening calls can observe or alter the earlier stored state.

Further groups establish these distinct update patterns:

- At a result multiplied by `0x10`, plus `0x14`, first store that result multiplied by four; after five calls, overwrite it with four times the earlier doubled word.
- For another result, initialize the same sixteen-scaled layout with four times the result, then overwrite it after calls with the result shifted left by four bits.
- For a split 64-bit result, initialize from four times its low half, then overwrite with that low half shifted left by seven bits. The intervening group receives that seven-bit-shifted value twice, the low half shifted left by 29 bits, and the high half shifted left by 12 bits.
- For another result, initialize with four times the result, then overwrite after calls with the result shifted left by six bits.

Some intervening calls receive freshly read words from four-scaled addresses plus `0x14`, doubled before use. Those reads are dereferences, not inferred field values.

### Byte-oriented updates and fixed seeds

The first selected-byte write reads its selector at the fourth input multiplied by `0x2000000`, plus one. Its payload is a dependency result multiplied by four.

After calls, a selector read at that four-scaled result plus one selects a payload formed from the original unsigned result masked with `0x3fffffff`, then shifted right by 20 bits.

Another dependency result supplies a selector address scaled by `0x4000`, plus one. That selected destination is cleared. The captured selector also supplies a later payload: mask it with `0x7f`, shift left by three bits, and truncate to a byte.

The selector for that later payload is read at address `1`, because its working base has explicitly been set to zero. After further calls, address `1` is read again and the newly selected destination is cleared. This second selector is captured and multiplied by `0x2000000` to form another selector-read base.

Two fixed seeds then participate in established dataflow:

| Seed | Value | Established uses |
|---|---|---|
| Seed A | `0x0882c658` | Product with `0x400` supplies a dependency argument and selector-read base; its masked fragment supplies a byte payload. |
| Seed B | `0x441632c0` | Left shifts by 12 and 16 bits establish retained state used in branch selection, dependency arguments, selector addresses, and later word writes. |

Before the seed-derived selector updates, calls receive an earlier four-scaled dependency result shifted left by ten bits. A selected-byte write through the captured-selector-derived base stores that earlier result masked with `0x3fffff` and shifted right by 12 bits. After calls, a fresh selector read through the same base selects a clear.

Seed A multiplied by `0x400` is subsequently passed to a dependency. A selector read at that product plus one selects a payload equal to Seed A masked with `0x3fffff`, then shifted right by 12 bits. A later fresh read at the same selector address selects a clear.

Seed B shifted left by 12 bits establishes a retained address-like word. Seed B shifted left by 16 bits establishes an unsigned seed-derived word. Their later uses are specified below; they are not interchangeable with arbitrary dependency results.

### Conditional selection and seed-derived word state

The first condition tests a dependency result **after a two-bit left shift**.

- If the shifted result is zero, the retained address-like word remains Seed B shifted left by 12 bits, and a separate unsigned payload word is zero.
- Otherwise, the payload word receives the previous retained word shifted left by ten bits, and the retained word is replaced by the shifted dependency result.

The seed-derived unsigned word—Seed B shifted left by 16 bits—continues independently. Multiplying it by `0x10` establishes another retained base. After intervening calls, including calls with zero and with a forwarded ordinary result, a selector at this base plus one selects a payload equal to the unsigned payload word logically shifted right by 22 bits.

The second condition tests another dependency result multiplied by four. A represented 64-bit value starts at zero.

If the scaled result is nonzero:

- Store it at the unscaled result multiplied by `0x10`, plus `0x14`.
- Replace the retained address-like word with that scaled result.
- Pass the seed-derived unsigned word masked with `0x0fffffff` and shifted right by 11 bits to a dependency.
- After further calls, store the scaled result at another result multiplied by four, plus `0x14`.
- Obtain a represented 64-bit result from a dependency receiving that latter four-scaled address component.

If the condition is zero, those stores and calls are skipped and the 64-bit value remains zero. The following call receives both halves of the selected 64-bit value; its target depends on the preceding path.

Later, the base derived by multiplying the seed-derived unsigned word by `0x10` receives a word at offset `0x24`. Its payload is that unsigned word shifted left by 12 bits and then left by another 12 bits. A word read at offset `0x74` supplies a retained address. Following calls, that retained address receives the selected address-like word at offset `0x24`; a fresh read at its offset `0x74` supplies another dependency.

Under 32-bit wraparound, these seed relationships specialize to:

| Quantity | Value |
|---|---|
| Seed A multiplied by `0x400` | `0x0b196000` |
| Seed A’s masked, 12-bit-right-shifted fragment | `0x2c` |
| Seed B shifted left by 12 bits | `0x632c0000` |
| Seed B shifted left by 16 bits | `0x32c00000` |
| Nonzero-path unsigned payload word | `0xb0000000` |
| Its later byte payload after right shift by 22 bits | `0xc0` |
| Seed-derived sixteen-scaled base | `0x2c000000` |
| Seed-derived masked dependency argument | `0x5800` |
| Double-12-bit-shifted word stored at offset `0x24` | Zero |

These numerical specializations do not remove the signed-arithmetic uncertainty.

### Remaining straight-line updates and preliminary loop

Further word updates include two stores of the same retained value to the same sixteen-scaled destination, separated by five calls. Other stores initialize sixteen-scaled destinations with four-scaled results, write a 30-bit-left-shifted result through a sixty-four-scaled destination, and copy scaled values through four-scaled destinations.

An unsigned word is read from a four-scaled address plus `0x14`, then replaced by a word dereferenced at its logical right shift by 22 bits, plus `0x14`. Its low byte supplies a selected-byte write. After calls, this word is shifted right by 22 bits before entering the preliminary loop.

That loop executes at least once. Each iteration includes calls before its first selector read, a selected payload-byte write, intervening calls, a fresh selector read and clear, further calls, and another fresh selector read and clear. The selector-read base is retained through this loop.

Near each iteration’s end, a dependency result is shifted left by two bits and the unsigned payload word is explicitly reset to zero. Repeated iterations therefore supply zero for their payload write.

Continuation depends on incoming overflow-condition state whose assignment is not established. No iteration count or argument-derived termination rule is justified.

On exit, the final shifted dependency result is stored at the captured selector multiplied by `0x1000`, plus `0x14`. The global 32-bit word is then read, before the calls leading into the outer loop.

### Unconditional outer loop and carried state

The first iteration opens with a word store whose base is a pre-loop dependency result shifted left by two bits. Its payload is the final preliminary-loop dependency result shifted left by two bits.

Next, the unsigned working word is replaced by a word read at its logical right shift by 22 bits, plus `0x14`. On this first iteration, its incoming value is the previously read global word.

Each iteration then performs interleaved calls, selected-byte writes and clears, split-result handling, and word stores through four-, sixteen-, and `0x1000`-scaled addresses. These include:

- A selected payload formed by shifting the newly read unsigned word right by 22 bits.
- Masked, 20-bit-right-shifted byte fragments from later retained words.
- Stores that publish dependency-derived scaled values at multiple destinations.
- Two pairs of direct zero-byte stores, each writing offset `0x11` before offset `1`; calls separate the pairs.
- A word dereference at a retained unsigned value masked with `0x3fffffff`, shifted right by 20 bits, plus `0x14`.
- A computed word store whose payload is zero.

The iteration’s end establishes specific state for the next iteration:

1. A dependency result multiplied by four is retained as a future call argument.
2. A later ordinary dependency result is captured and retained across subsequent calls; its two-bit-left-shifted value becomes the **next opening store’s payload**.
3. A still later unsigned dependency result supplies two selected-byte payloads: its two-bit-left-shifted low byte, then its masked, 20-bit-right-shifted low byte. Calls separate these writes.
4. The selector for the latter write is captured. Its zero-extended byte value becomes the **next opening store’s base**, with `0x14` added for that word store. It is not multiplied by four or `0x1000` for this use.
5. After the final call group, the unsigned working word is explicitly reset to zero.

Consequently, on every iteration after the first, the early right-shift-derived word dereference reads **address `0x14`**, if reached. The global word is not re-read.

The captured selector, retained opening payload, future call argument, and reset unsigned word are distinct carried values. Dependencies may alter selector memory after capture, but the next opening store uses the captured byte, not a fresh selector read. No break or return is represented.

## Side effects

Direct side effects are ordered byte and word writes, mutable-memory reads, and indirect calls.

No allocation, ownership transfer, release, lock, transaction boundary, or atomicity guarantee is established. No dependency may be assumed to preserve globals or to own or release referenced storage.

There is no rollback. An interruption may leave all earlier effects visible. Most computed addresses are used without validation; the two scaled-zero conditions do not provide general address safety.

## Dependencies

Only F-e3bde4bf2307 has an established opaque function ID. Called-target identities are **documented_only**; no additional IDs are invented.

Observed dependency interfaces include calls with zero through four explicit 32-bit arguments, ordinary 32-bit results, represented 64-bit results, and implicit register outputs. Targets are indirect, use differing adjustments, and sometimes depend on branch history.

Repeated call-group structure does not prove dependency identity. Ignored results do not imply absence of side effects. Actual signatures, preservation rules, ownership behavior, and calling conventions remain unresolved.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering.** If the first five calls complete, the initial argument store follows them. Publishing the payload before those calls is not equivalent.

2. **Argument-derived overwrite.** If the relevant implicit output and accesses are valid, its `0x4000`-scaled destination first receives its `0x1000`-scaled value. The intervening word read and five calls precede replacement with the fourth input shifted left by 25 bits. Under wraparound, a fourth input of one gives a replacement payload of `0x02000000`.

3. **Selector width.** A selector of `0x80` selects byte address `0x91`, not a signed-negative destination or a pointer loaded from surrounding bytes.

4. **Byte truncation.** Multiplying unsigned `0x12345678` by four and truncating to a byte produces `0xe0`.

5. **Seed payload.** Under wraparound, the first conditional nonzero path produces the later byte payload `0xc0`; its zero path produces zero. Both use a selector read at `0x2c000001`, if reached.

6. **Scaled-zero boundary.** Under wraparound, multiplying `0x40000000` by four gives zero. A condition on that scaled value takes the zero path despite the original result being nonzero.

7. **Fresh selectors.** If a dependency changes selector memory between a payload write and a clear, the clear uses the newly read byte.

8. **Cross-iteration opening store.** If the late captured selector is `0x80` and the separately retained payload-producing result is three, the next opening store writes `0x0000000c` at address `0x94`, assuming valid accesses.

9. **Reset-derived dereference.** After one completed outer iteration, the next early word read is at `0x14`, regardless of the original global word.

10. **Continuation and interruption.** Normal return is not acceptable after reaching the unconditional loop under normally completing operations. Conversely, an interruption does not require undoing earlier stores.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose, valid input domains, ownership, and lifetimes.
- Dependency identities, signatures, effects, and preservation rules.
- Whether implicit register outputs faithfully represent executable dataflow.
- Overflow-condition provenance and update behavior.
- Signed-overflow, left-shift, alignment, and address-wrap semantics.
- Validity of low-address accesses.
- Completeness of represented control flow and global storage interpretation.
- External error, completion, and concurrency protocols.

**Inferred intent:** recurring scaled destinations and selected-byte updates suggest structured state manipulation. They do not identify a subsystem or object model.

**Established static evidence:** the access widths, explicit transformations, fixed seeds, call-separated overwrite ordering, conditional paths, loop structures, and carried-state assignments described above.

## Evidence

This contract derives solely from the supplied restricted representation and dependency map, not from the prior draft’s authority.

The representation establishes the argument-derived overwrite after the intervening read and five calls; both fixed seed values and their downstream transformations; and the outer loop’s captured-selector base, retained shifted payload, and explicit unsigned-word reset.

Warnings identify omitted unreachable material and overlapping global storage. They limit completeness and symbol interpretation without establishing additional behavior.

No implementation inspection beyond the supplied representation, dependency inspection, runtime tests, memory traces, or platform validation has been performed. All numerical examples are conditional static deductions.
