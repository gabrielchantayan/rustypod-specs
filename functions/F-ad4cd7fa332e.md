<!-- Trusted provenance: F-ad4cd7fa332e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ad4cd7fa332e

## Purpose

F-ad4cd7fa332e performs a long sequence of dependency calls and direct memory mutations, then enters an unconditional repeating tail. The supplied static representation contains no normal return.

A domain-level purpose is not established. Repeated address scaling, field extraction, and replacement stores suggest structured state manipulation, but do not establish initialization, decoding, resource management, or device control.

This contract describes established static behavior, conditional on execution reaching each operation and on the supplied representation accurately describing executable behavior. Warnings about invalid instruction data, removed unreachable regions, and overlapping global symbols limit stronger claims.

## Interface

### Explicit input and output

- One explicit input, exactly 32 bits wide.
- The first represented call receives this input unchanged.
- No later direct use of that input is visible.
- No explicit return value is declared.
- No normal completion path is represented.

The input is not established as a pointer, size, handle, enumeration, or ownership-bearing reference.

### Additional effective inputs

The opening memory operation also consumes:

- An incoming address-bearing machine value.
- An incoming 8-bit machine value.
- An incoming control-flow value from which the first call target is derived.

Later behavior consumes secondary machine-result values beyond ordinary single-word returns. Two incoming stack words are read without preceding visible initialization. A separate 32-bit stack slot is assigned within the routine and later exposed by address to dependencies.

The complete calling convention, initialization requirements, and provenance of these values are **documented_only**. Supplying the explicit argument alone is insufficient to establish safe execution.

### Widths and arithmetic

A byte is 8 bits; a word is 32 bits. A paired result is a represented 64-bit value whose low and high 32-bit halves are consumed separately.

Unsigned masks and logical right shifts on **word-valued operands** operate on 32-bit values. The representation also contains wider operations:

- The conditional applies the mask `0x3FFFFFFF` to an **unsigned 64-bit result** and compares the resulting 64-bit value with zero.
- High-half extraction logically shifts an **unsigned 64-bit value right by 32**, then narrows the result to 32 bits.

These wider operations must not be replaced by 32-bit shifts. In particular, shifting a 32-bit operand by 32 is not the represented high-half extraction.

Byte stores retain the low eight bits of their supplied values. Signed character interpretation does not change those stored bits.

Unsigned word scaling has 32-bit arithmetic width. Other expressions involve signed multiplication or signed left shifts; their overflow behavior and executable interpretation are **documented_only**. A universal wrapping-arithmetic guarantee is not established.

Effective addresses are numeric address expressions, not evidence of valid allocated objects. Most direct accesses have explicit byte or word width. The underlying read width of the global-like location at absolute address `0x3C` is unresolved, although its value is converted to a 32-bit word before use.

## Behavior

### Opening access and initial word stores

Before any represented call, the routine reads one unsigned byte from the incoming address-bearing value plus 1. It adds `0x11` to that byte and stores the incoming 8-bit value at the resulting absolute address.

The destination therefore ranges from `0x11` through `0x110`. It is not relative to the original incoming address.

The first dependency call follows this write and receives the explicit 32-bit argument unchanged. Several further calls have no explicit arguments in the representation.

An ensuing returned word selects a word destination using multiplication by 16 and displacement `0x14`; zero is written there. A following call receives zero and two equal arguments, each obtained by multiplying that returned word by four.

Additional calls propagate returned words, secondary machine results, zeros, and scaled values. There is no visible validation before address formation or argument use.

Further early stores include:

- Zero at four times a returned value plus `0x14`.
- Four times another returned value at sixteen times that same value plus `0x14`.
- Zero at four times an unsigned returned word plus `0x14`.

The fourfold and sixteenfold address calculations are distinct. They do not establish an interchangeable record layout.

### Byte links and scale-specific replacement stores

A later returned word selects a byte destination at four times that word plus `0x11`. The stored byte is the low byte of eight times an earlier unsigned result. A second byte store follows at eight times that earlier result plus `0x0D`, using a previously derived byte.

After intervening calls, another pair of byte stores occurs:

- The first destination is the later returned word masked to 30 bits, logically shifted right by 20, then increased by `0x11`.
- The second destination remains eight times the earlier unsigned result plus `0x0D`.
- The first stored byte again comes from the eightfold scaled value.
- The second stored byte comes from a masked and shifted form of the earlier fourfold scaled value.

The first destination in this pair ranges from `0x11` through `0x410`.

The earlier unsigned result then supplies four successive scaled bases: 16, 32, 64, and 128 times that result. At each scale:

- A byte store publishes the low byte of the scaled base.
- A word store at the scaled base plus `0x34` publishes a returned word shifted left by two.
- Intervening dependency calls occur.
- Another byte store precedes replacement of that same word location with a later paired result’s high 32-bit half.
- The paired result’s low 32-bit half, separately shifted left by two, becomes a call argument.

For the replacement stores, high-half extraction is an unsigned **64-bit** right shift by 32 followed by narrowing. Low-half use instead narrows the paired result to 32 bits before the subsequent signed shift expression.

The byte-store destination in this scale-specific region resolves to absolute address `0x01` under the visible local-value flow. Its captured base was zero. This does not establish that address `0x01` is private, harmless, or unchanged by calls. Each represented store remains distinct.

### Word linking and the 64-bit conditional

Subsequent stores alternate between sixteen-scaled and four-scaled addresses at displacement `0x14`. One sixteen-scaled location receives a previously derived address-like word and is explicitly cleared after intervening calls.

Another unsigned returned word produces a fourfold scaled address. The routine writes:

- That scaled address at the address plus `0x24`.
- An earlier derived word shifted left by five at the address plus `0x14`.

After more calls, analogous stores use a smaller base extracted from bits 20 through 29 of the unsigned returned word. This smaller base ranges from zero through 1023.

A later unsigned 64-bit result controls one visible conditional selection. The routine masks the **64-bit result** with `0x3FFFFFFF` and tests whether the masked result is nonzero.

- If nonzero, the selected 32-bit value becomes zero through the visible local-value flow.
- If zero, the selected value remains the earlier fourfold scaled address.

Thus only bits 0 through 29 affect the decision. Bits 30 and 31 of the low word and all bits of the high word are irrelevant to this condition.

Before the subsequent calls, the routine reads a selector byte at a computed base plus 1 and writes the low byte of the smaller extracted base at selector plus `0x11`.

The high half of the 64-bit result is passed separately to a call. Its extraction uses an unsigned 64-bit right shift by 32 before narrowing. A following call returns a new word, and another call receives that word together with the selected 32-bit value logically shifted right by five.

### Repeated selector accesses and stack-visible storage

Many later operations read an unsigned byte at a computed base plus 1 and then write one byte at the selected byte plus `0x11`.

Stored values include zero, low bytes of words, shifted fragments, scaled returned bytes, and incoming stack-derived fragments. Every occurrence is a fresh read followed by its corresponding write. Intervening calls prevent treating equal-looking selector expressions as cached observations.

One derived 32-bit value is saved in a stack slot. The address of that slot is later passed to two dependency calls. The slot is mutable callee-visible storage, not an immutable saved constant. No callee preservation rule is supplied.

A computed base formed by retaining eleven low bits of a word and shifting them left by 16 supplies three word reads. Their represented order is:

1. Offset 8.
2. Offset 16.
3. Offset 0.

The offset-8 word supplies byte fragments. The offset-16 word supplies shifted arguments and later addresses. The offset-0 word is multiplied by `0x400` and contributes to a selector-byte read address. No object size, bounds, or allocation is established.

Another byte store uses an address formed from a small shifted fragment plus 3. Its stored value is a returned byte shifted left by two and then reduced to eight stored bits.

Absolute byte address `0x01` is read on separate occasions. The earlier read is retained for later arguments. A later read independently selects a byte destination. Dependencies between them may change the observed value.

One incoming stack word supplies a fragment obtained by logically shifting its 32-bit interpretation right by 27. Another incoming stack word supplies its low byte to a later store.

### Later propagation and clears

A byte obtained from a selector read is retained as a word and propagated into several word locations, including a destination combining a four-scaled returned value with a computed base. A related store uses four times the retained byte plus `0x14`.

Further operations establish address-derived links at four-scaled and sixteen-scaled destinations with displacement `0x14`. Word values read from these locations are retained across calls and later contribute shifted fragments.

Two notable clear-and-read sequences occur:

- A word at a computed base plus `0x24` is cleared before the word at that base plus `0x74` is read and passed onward.
- Through the resulting address, another word at displacement `0x24` is cleared before the displacement-`0x74` word is read for a call.

Calls remain observable between these sequences.

A paired result later supplies a high half used in a four-scaled word-store address. Its extraction again uses unsigned 64-bit shifting before 32-bit narrowing. The low half is passed separately to a dependency.

### Known dependency and paired-result publication

F-de87e5a99b91 is invoked once in the visible straight-line body. It receives three identical 32-bit arguments.

The argument originates in a field restricted to zero through fifteen, then undergoes a 32-bit left shift by ten and logical right shift by seven. The argument is consequently a multiple of eight from zero through 120. This bounded calculation does not overflow a 32-bit unsigned word.

No return value from F-de87e5a99b91 is directly consumed at that call site. Its effects on memory, globals, ownership, and execution are unknown.

After further calls, a paired result provides:

- A low 32-bit word stored at a computed destination plus `0x74`.
- A high 32-bit word, extracted by unsigned 64-bit right shift by 32 and narrowing, then shifted left by three and passed twice to a subsequent call.

That subsequent call also receives the low word twice. The saved low word is later written to another four-scaled destination plus `0x74`.

### Global-derived processing and final propagation

The routine reads the global-like location at absolute address `0x3C`, converts its represented value to 32 bits, and writes the converted word to a computed destination plus `0x14`.

After dependency calls, the saved converted word is written to the same destination again. The second store does not visibly reload the global-like location. A dependency’s change to that location therefore does not, by itself, change the second stored value.

Later regions repeatedly:

- Publish fourfold scaled values at sixteen-scaled destinations plus `0x14`.
- Read words from four-scaled destinations plus `0x14`.
- Retain those words across calls.
- Pass logical right-shifted fragments, including shifts by 8 and 16.
- Store shifted words and address-derived values.
- Form another address by shifting a saved unsigned word right by eight and multiplying by eight.

A secondary machine result also supplies values scaled by `0x1000000` and `0x4000000` for a word value and its destination respectively. Its calling-convention provenance remains unresolved.

Near the tail, a byte derived from a returned word shifted left by two is written at a saved shifted-state address plus `0x1C`. Further selector-based zero stores follow.

These operations establish bit and address propagation, not a serialization format, endianness, or domain-specific field meaning.

### Unconditional repeating tail

Immediately before the tail, an unsigned returned word is masked to 30 bits and logically shifted right by 25. This produces a value from zero through 31. A dependency receives twice that value. Another call supplies a result for the first iteration.

Each represented iteration:

- Begins with a call receiving the current word and the current unsigned state logically shifted right by eight.
- Makes additional calls.
- Reads a fresh selector byte from a fixed computed base plus 1 and writes zero at selector plus `0x11`.
- Passes a returned word shifted left by two to a call.
- Makes further calls.
- Derives the next iteration’s word and unsigned state from the final returned word.

The first iteration’s right-shifted state argument is zero because the initial state is at most 31. Later states derive from a returned signed word shifted left by 26; the initial bound does not apply to them, and signed-shift interpretation remains **documented_only**.

There is no visible break or return. Every next operation remains conditional on prior calls returning and memory accesses succeeding.

## Side effects

The routine directly reads and writes absolute, scaled, and byte-selected addresses. Observed address components include `0x01`, `0x03`, `0x0D`, `0x11`, `0x14`, `0x1C`, `0x24`, `0x34`, and `0x74`. These do not establish structure definitions.

No alias-disjointness is proven. Byte and word accesses may overlap. Dependencies may modify memory or globals subsequently read; no preservation guarantee is assumed.

No explicit allocation, release, lock, error-code return, exception handler, or rollback is represented. Dependency behavior may add such effects. A fault after earlier writes has no represented recovery path.

Ownership transfer is unknown. Exposing the stack-slot address establishes callee access during those calls, not a safe lifetime for retention afterward. Atomicity, volatile semantics, concurrency safety, and reentrancy are **documented_only**.

## Dependencies

### F-de87e5a99b91

Established call-site contract:

- One visible straight-line invocation.
- Three equal 32-bit arguments.
- Each argument is a multiple of eight between zero and 120.
- No return value directly consumed.

Memory effects, global preservation, ownership behavior, and return behavior are **documented_only**.

### Unresolved dependencies

Most calls use computed targets. The first depends on incoming control-flow state. One additional fixed-target dependency has no supplied opaque identity; none is invented.

Visible calls receive zero through four explicit arguments and expose word results, paired results, or secondary machine results. Their complete signatures and preservation rules are **documented_only**.

The supplied identity mapping does not establish recursion into F-ad4cd7fa332e.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening order.** If the incoming base-plus-1 byte is `0xA5`, the first store writes the incoming byte at `0xB6`, before the first dependency call.

2. **Byte width.** If a byte-store value has low eight bits `0x34`, exactly that byte is stored. The operation is not a word store.

3. **High-half extraction.** If a scale-specific paired result is `0x1234567889ABCDEF`, its replacement word store receives `0x12345678`. This requires unsigned 64-bit right shift by 32 followed by narrowing, not a 32-bit shift.

4. **64-bit conditional mask.** A paired result of `0x1234567840000000` has zero bits under the 64-bit mask `0x3FFFFFFF`, so the earlier scaled address remains selected. A result of `0x1234567840000001` has a nonzero masked result and selects zero.

5. **Selector reload.** If a dependency changes a selector byte from `0x20` to `0x30`, the next corresponding selector-based store uses `0x41`, not the previously selected `0x31`.

6. **Known dependency range.** If the field feeding F-de87e5a99b91 is fifteen, all three arguments are 120.

7. **Saved global-derived value.** If the converted value read at `0x3C` is `0x11223344`, both represented stores publish that saved word even if an intervening dependency changes the global-like location, provided it does not otherwise invalidate execution.

8. **Tail entry.** If execution reaches the tail, all dependencies return, and accesses succeed, the first iteration occurs with a zero right-shifted state argument. No finite iteration count produces a represented normal return.

## Uncertainties

- **Established static evidence:** explicit access widths, represented ordering, masks, shifts, 64-bit conditional masking, 64-bit high-half extraction, argument propagation, and the unconditional tail.
- **Inferred intent:** repeated offsets and scale factors suggest structured or encoded state. No domain interpretation is accepted.
- **documented_only:** executable control-flow fidelity, complete calling convention, hidden input provenance, signed arithmetic semantics, address validity, alignment, endianness, dependency effects, ownership, and concurrency guarantees.
- The underlying read width and meaning of the global-like location at `0x3C` remain unresolved.
- Invalid-instruction and removed-region warnings limit completeness.
- No runtime tests have been performed.

## Evidence

The evidence is the supplied static representation and opaque dependency mapping. It contains byte and word accesses, unsigned 32-bit operations, unsigned 64-bit masking and shifting, numerous unresolved calls, one mapped invocation of F-de87e5a99b91, and an unconditional repeating tail.

The representation explicitly warns of invalid instruction data, removed unreachable regions, and overlapping global symbols. No independent implementation inspection, runtime trace, or executed test supports stronger claims.
