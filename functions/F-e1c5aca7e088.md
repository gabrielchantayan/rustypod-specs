<!-- Trusted provenance: F-e1c5aca7e088; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e1c5aca7e088

## Purpose

F-e1c5aca7e088 performs a state-dependent sequence of dependency invocations, byte accesses, and 32-bit publications, followed by a repeating call-and-write region without a visible exit.

No application-level purpose is established. Scaling, field extraction, and selector-mediated updates suggest manipulation of encoded state or metadata, but that is **inferred intent**, not an established abstraction. The evidence does not identify an allocator, parser, serializer, or initializer.

This contract describes the supplied static representation, conditional on its accuracy. Reported instruction-recovery problems and removed regions limit conclusions about executable control flow. No runtime tests have been performed.

## Interface

### Explicit inputs

| Argument position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | Passed to the first entry-state-derived indirect target. |
| Second | 32 bits | No explicit use displayed. |
| Third | 32 bits | No explicit use displayed. |
| Fourth | Unsigned 32 bits | Logically shifted right by four for a call argument and a word publication; multiplied by 2²⁰ to derive an early byte-access base. |

The absence of displayed uses for the second and third arguments does not resolve their significance under the actual calling convention.

No range validation is visible. Representable arguments are not necessarily safe arguments.

### Implicit inputs

Behavior also depends on:

- An incoming return-location-related value used to derive the first indirect target.
- An incoming register word published near the beginning.
- Two stack-sourced 32-bit values used for distinct byte publications.
- An auxiliary register output used in later address calculations.
- Existing memory at computed and absolute addresses.
- A global value associated with absolute address 60 whose declaration is not supplied.
- Dependency results, including represented 64-bit results consumed as separate 32-bit halves.

The four explicit arguments do not independently determine the access or call sequence.

### Outputs and execution requirements

No explicit return value is shown. If execution reaches the final loop, all subsequent dependencies return, and all accesses complete, the displayed behavior repeats indefinitely without normal return.

This does not establish that every invocation runs forever. A dependency may fail to return or transfer control elsewhere; an access may fail; the recovered control flow may be incomplete.

Execution requires valid reached call targets, appropriate implicit entry state, accessible memory, and any platform-required alignment. No buffer lengths, validated object boundaries, null conventions, or recoverable invalid-input path are established.

## Behavior

### Widths, arithmetic, and interpretation

Explicitly typed memory operations include byte reads and writes and 32-bit reads and writes. The global-value evaluation associated with address 60 is different: its result is explicitly converted to unsigned 32 bits, but the underlying memory-access width is not established.

Byte stores retain the low eight bits of their supplied values. Unsigned right shifts insert zeros. A 30-bit mask retains bits 0–29 before any subsequent shift.

Address arithmetic includes multiplication and left shifts of represented 32-bit quantities. Where arithmetic wraps at 32 bits, bits above bit 31 are discarded. Some operations involve signed-looking intermediate types; their overflow and shift behavior is not independently established. Neither unbounded arithmetic nor checked arithmetic may be substituted without an additional machine contract.

Represented wide results supply separate low and high 32-bit portions. Whether these are genuine 64-bit returns or another calling-convention artifact remains unresolved.

Offsets below are byte offsets. Multi-byte byte order is unspecified. Scales and offsets do not establish record boundaries or distinct objects.

### Entry calls and early word publications

The first call targets an address derived from incoming entry state and receives the first explicit argument. Several further invocations occur before the first displayed memory write.

An early returned word selects a destination at four times that result plus 20. The incoming implicit register word is stored there. The fourfold-scaled result is then passed onward.

Another returned value supplies:

- A saved word equal to four times that result.
- A destination at sixteen times that result plus 20.

The saved word is published to that destination. A subsequent invocation receives the fourth explicit argument logically shifted right by four.

After further calls, another result selects a destination at four times that result plus 20. That destination receives the same shifted fourth argument. These stores are separated by calls and are not an atomic publication.

### Ordered byte links

Call the result selecting the shifted-argument destination the **link seed**. A later returned value is the **destination seed**.

The next two byte stores occur in this order:

1. At four times the destination seed plus 17, store the low byte of eight times the link seed.
2. At eight times the link seed plus 13, store the saved low byte of the earlier fourfold word.

After intervening calls, another pair occurs:

1. Mask the destination seed to 30 bits, logically shift it right by 20, add 17, and store the low byte of eight times the link seed there.
2. At eight times the link seed plus 13, store the low byte of the fourfold link seed after retaining its low 31 bits and logically shifting right by three.

The second pair’s order is observable. Its destinations can coincide, in which case the extracted-byte store occurs later.

### Scaled word publications and replacements

The routine next uses sixteenfold, thirty-twofold, sixty-fourfold, and one-hundred-twenty-eightfold versions of the link seed.

At each scale:

- A byte publication precedes a 32-bit publication at the scaled address plus 52.
- The initial word comes from a returned result shifted left by two.
- Calls intervene before a replacement word containing a represented wide result’s high 32 bits.
- That wide result’s low 32 bits, shifted left by two, are passed onward.

Most accompanying byte stores target the fourth argument multiplied by 2²⁰, plus one. The final replacement at the one-hundred-twenty-eightfold scale instead writes its byte to absolute address 1. This absolute destination must not be replaced with the earlier argument-derived destination.

The scale-specific calls are not uniformly interchangeable. In particular, one invocation in the thirty-twofold stage receives bits 26–27 of the link seed, producing an argument between zero and three.

After these stages, a result-selected word destination receives the earlier destination seed’s fourfold word. Following calls, the same destination receives zero.

### Self-publications and conditional argument selection

A subsequent result supplies another saved fourfold word. The routine publishes:

- The fourfold word at its own numeric address plus 36.
- An earlier returned result shifted left by five at that address plus 20.

A separately extracted value, obtained by retaining 30 bits and logically shifting right by 20, later supplies another publication base. Its offset-36 destination receives that extracted value; its offset-20 destination receives the earlier result shifted left by five. Calls separate these pairs.

A following represented wide result controls a conditional selection:

- If its low 30 bits are nonzero, the saved fourfold argument becomes zero.
- Otherwise, the saved fourfold argument remains unchanged.

Bits 30–31 of the low half and all bits of the high half do not participate. This conditional changes a saved argument value; it does not directly clear memory.

A selector-mediated byte publication follows. A dependency then receives the wide result’s high 32 bits. Another invocation returns a word, and a later invocation receives that word followed by the selected saved argument logically shifted right by five.

Thus the conditional affects the second argument of that later invocation. The high half is delivered earlier to a separate call.

### Selector-mediated byte accesses

Many operations first read an unsigned byte at a computed base plus one, then store a byte at the selector’s numeric value plus 17.

The second-stage destination is therefore between absolute addresses 17 and 272 inclusive. The selector is a numeric byte, not an established full-width pointer.

Unless a value is explicitly saved, each such publication performs its own selector read. Intervening dependencies may mutate the selector storage, so repeated-looking expressions need not select the same destination.

Published bytes include zero, low bytes of fourfold-scaled results, and truncated upper-field extractions. Zero stores remain observable stores. A field extraction may retain more than eight bits before the byte store truncates it.

### Table reads and exposed stack storage

An earlier extracted word is masked to eleven bits and shifted left by sixteen to form a table base. The base is a multiple of 65,536 between zero and 0x07ff0000.

Three 32-bit table reads occur in this order:

1. Base plus eight.
2. Base plus sixteen.
3. Base itself.

The first value supplies byte publications, including its low byte and the low byte after a logical right shift by 22. The second is logically shifted right by five and contributes to later scaled bases and arguments. The third, multiplied by 1,024, supplies another selector-access base.

An earlier extracted word is also assigned to a represented 32-bit stack slot. Much later, dependencies receive that slot’s address:

- First after two zero-valued arguments.
- Later after two equal fourfold-scaled arguments.

This establishes exposure of the storage, not how the dependencies use it. They may read, modify, or retain the address; none of those behaviors is resolved. The earlier assignment does not guarantee the slot’s later contents.

### Two reads of absolute address 1

After further calls and selector clears, the routine reads the unsigned byte at absolute address 1 and saves it as the **first selector**.

That selector determines where to publish the upper five bits of an earlier captured stack-sourced word. The destination is the first selector plus 17; the published value is the captured word logically shifted right by 27, between zero and 31.

After intervening calls, absolute address 1 is read again. This **fresh selector** determines where to publish the low eight bits of the other stack-sourced word.

The fresh selector does not replace the first selector for its remaining consumers. A later invocation receives, in order:

- The first selector.
- Twice the first selector.
- The first selector again.
- Four times the first selector.

A subsequently computed base also uses the first selector: retain its low 22 bits and multiply by 32. Since the saved selector is an unsigned byte, this base is simply 32 times that selector, between zero and 8,160.

A separate nearby base calculation uses an earlier scaled table-derived value. It must not be conflated with the first-selector-derived base.

### Subsequent linking, clearing, and saved-value reuse

Later operations save another unsigned byte selector and publish it into result-indexed 32-bit storage. A computed base is also stored at four times that selector plus 20.

Further calls and publications propagate saved selectors, scaled results, and extracted fields. The displayed sequence includes:

- Fourfold result values stored at sixteenfold result addresses plus 20.
- Word reads at fourfold result addresses plus 20.
- Upper-field extractions of saved words.
- A zero-word publication at a computed base plus 36, followed by a word read at that base plus 116.
- Analogous offset-36 clearing and offset-116 reading using another saved base.

One represented wide result supplies a high-half-derived destination, but the stored value is a separately saved shifted word. After calls, a second destination receives that same saved word. The wide result’s low half is passed onward rather than serving as either stored value.

A later wide result supplies a low-half word that is published twice: first at a computed base plus 116, and later at four times another returned result plus 116. Its high half shifted left by three supplies separate call arguments.

The routine then evaluates a global value associated with absolute address 60 and explicitly converts that value to unsigned 32 bits. The converted value is saved and published through two explicitly 32-bit stores to the same computed destination, with calls between them. It is also passed to a dependency.

The second publication reuses the saved converted value; it does not repeat the displayed global-value evaluation. The conversion establishes the retained value’s width, **not** the underlying read width. Without the global declaration, the underlying access width, signedness before conversion, and overlapping-symbol interpretation remain unresolved.

The remaining straight-line region contains further repeated word publications, saved-field arguments, and selector-mediated byte updates. Some scaled destinations depend on an auxiliary register output whose producing contract is unknown.

### Mapped dependency and final repetition

F-de87e5a99b91 is invoked once on the displayed path with three equal arguments. Their common value comes from bits 26–29 of an earlier 30-bit-masked word, multiplied by 1,024 and then logically shifted right by seven. It is a multiple of eight between zero and 120 inclusive. No direct consumption of its return value is shown.

Before the final loop, another returned word is masked to 30 bits and logically shifted right by 25, yielding zero through 31. Twice that value is passed to a dependency. A subsequent result supplies the initial carried argument.

Each loop iteration contains, in order:

1. A call receiving the carried argument and the current state logically shifted right by eight.
2. Four calls with no explicit arguments displayed, the last supplying a result.
3. A fresh selector read followed by a zero-byte publication.
4. A call receiving the preceding result shifted left by two.
5. Four further calls with no explicit arguments displayed, the last supplying the transition result.

The transition result shifted left by two becomes the next carried argument. That result shifted left by 26 becomes the next state.

The initial shifted-state argument is zero because the initial state is at most 31. Under wrapping 32-bit arithmetic, subsequent shifted-state arguments contain the preceding transition result’s low six bits positioned at bits 18–23; they are not necessarily zero.

The loop retains its precomputed selector-access base but reads the selector afresh for each publication. No exit condition is displayed.

## Side effects

### Memory and ordering

Effects include byte and word accesses, low absolute-address accesses, the global-value evaluation followed by unsigned 32-bit conversion, exposure of stack storage, and all dependency effects.

Preserve the displayed order of calls and memory operations, including:

- The masked-destination byte store before the eightfold-address rewrite.
- Separate selector reads for separate publications.
- Distinct consumers of the two address-1 reads.
- Both publications of the saved converted global value.
- Repeated stores separated by dependency calls.

The two global-derived publications are explicitly 32-bit stores. This does not determine the width of the earlier global read.

No atomicity, synchronization, memory barriers, interrupt exclusion, or reentrancy guarantee is established. Addresses may alias through equality, truncation, or overlapping storage descriptions.

### Ownership and failure

No allocation, release, reference counting, or ownership transfer is established. A dependency result used as an address is not thereby owned storage. Passing a stack address does not establish a non-retention guarantee.

No explicit error return, diagnostic, rollback, handler, or cleanup path is visible. If a later call or access fails, earlier effects have already occurred in the represented order. Transactional behavior is not established.

## Dependencies

| Opaque ID | Established role | Unresolved contract |
|---|---|---|
| F-de87e5a99b91 | One invocation with three equal derived arguments between zero and 120. | Purpose, ABI, results, memory effects, ownership, failure, termination. |
| F-unknown-001 | First entry-state-derived indirect target; receives the first explicit argument. | Identity, target validity, complete ABI, effects. |
| F-unknown-002 | Collective label for all other unmapped invocations, including a separately represented fixed-target call. | Individual identities, repeated-target relationships, arguments beyond those displayed, results, effects, control transfer. |

F-unknown-002 does not assert that its sites invoke one function. Displayed arguments include computed words, wide-result halves, zero values, and a stack address. The separately represented fixed-target invocation receives two zeros followed by a shifted result.

No dependency is assumed to preserve globals or pointed-to storage, or to own or release memory.

## Acceptance examples

These are conditional static acceptance observations, not executed tests.

1. **Unsigned extraction.** Fourth argument 0x12345678 yields 0x01234567 for the right-shift-derived argument and word publication.

2. **Wrapping address arithmetic.** Under wrapping 32-bit arithmetic, fourth arguments zero and 0x1000 both yield zero when multiplied by 2²⁰. Their associated byte destination is address 1, but their shifted-word publications differ.

3. **Aliased ordered stores.** With link seed 1 and destination seed 0x00400000, both stores in the later byte pair target address 21. The first writes 8; the second writes 0. With ordinary memory and completing stores, the latter determines the resulting byte.

4. **Conditional retention.** For a saved fourfold word of 0x100, a wide result whose low half is zero or 0x40000000 retains the later shifted argument as 8. A low half of 1 selects zero instead. The high half separately reaches the earlier call.

5. **Distinct address-1 lifetimes.** If the first selector is 7, the upper-five-bit publication targets address 24. If a dependency changes address 1 to 9 before the second read, the other stack-derived byte targets address 26. The later four arguments remain 7, 14, 7, and 28; the first-selector-derived base remains 224.

6. **Fresh ordinary selectors.** Successive selector reads of 7 and 9 select addresses 24 and 26. Reusing the first selector for the second publication would change the displayed behavior.

7. **Saved converted global value.** If evaluation of the global associated with address 60 produces an unsigned 32-bit converted value of 0x11223344, both associated word publications use 0x11223344, even if a dependency changes the global between them. This example imposes no underlying global-read width or overlapping-symbol interpretation.

8. **Mapped dependency.** A relevant four-bit extraction of 15 produces three arguments of 120 to F-de87e5a99b91.

9. **Loop transition.** The initial shifted-state argument is zero. Under wrapping arithmetic, transition result 3 yields next carried argument 12 and next shifted-state argument 0x000c0000.

10. **No normal completion.** Reaching the final loop with completing accesses and always-returning dependencies does not produce a normal return.

## Uncertainties

The following remain **documented_only**:

- Accuracy of instruction recovery, removed regions, and apparent infinite control flow.
- Actual ABI and meanings of implicit entry state.
- Interpretation of represented wide results and auxiliary register outputs.
- Overflow and signed-shift semantics not independently specified.
- Byte order, alignment, object boundaries, and validity of low addresses.
- Whether storage is ordinary memory, mapped hardware, or another domain.
- The declaration and underlying access width of the global associated with address 60.
- That global’s pre-conversion signedness and interpretation relative to overlapping symbols.
- Individual dependency effects, storage mutation, pointer retention, allocation, release, and termination.

The saved global-derived value’s unsigned 32-bit width and its two explicitly 32-bit publications are established. The missing declaration must not be replaced by an assumed 32-bit load.

## Evidence

**Established static evidence:** four explicit argument positions; implicit entry-state dependencies; extensive delegated calling; explicit byte and 32-bit accesses; separately consumed wide-result halves; the low-30-bit conditional; ordered potentially aliasing stores; two address-1 reads with distinct consumers; ordered table reads; stack-address exposure; global-value evaluation followed by unsigned 32-bit conversion and saved-value reuse; one mapped F-de87e5a99b91 invocation; and a final loop without a visible exit.

**Inferred intent:** scaling, field extraction, and selector-mediated publication may manipulate encoded state or metadata. No application-level abstraction follows from those patterns alone.

**Evidence limits:** the supplied representation reports instruction-recovery problems, removed regions, and overlapping global symbols. The relevant global declaration, dependency bodies, independent ABI description, and execution traces are absent. No runtime tests have been performed. Actual memory-access width for the address-60 global, safety, portability, and executable termination behavior are not established.
