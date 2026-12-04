<!-- Trusted provenance: F-4d6dce17a2b3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4d6dce17a2b3

## Purpose

F-4d6dce17a2b3 performs an ordered sequence of indirect calls, numerical address calculations, memory accesses, and global-state changes, followed by unconditional repetition. The supplied representation contains no normal return path.

The established contract concerns observable execution effects, not a conventional input-to-output transformation. Repeated accesses, independently observed global values, and values captured across calls are significant. Matching final memory contents alone is insufficient.

Initialization, device control, and state-machine execution are possible interpretations, but none is established.

This document distinguishes **established static evidence**, arithmetic deductions conditional on represented widths, **inferred intent**, and **documented_only unknowns**. No runtime tests have been performed.

## Interface

### Explicit and implicit inputs

| Position | Represented type or width | Visible role |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the visible body. |
| Second | Opaque 32-bit value | No explicit use in the visible body. |
| Third | Address associated with 16-bit accesses | Numerical seed for call arguments and store destinations. |
| Fourth | Opaque 16-bit value | Payload for opening halfword stores. |

Let **A** denote the numerical third-input address and **V** the fourth input. These are specification notation, not additional inputs.

The third input supplies neither a length nor an allocation boundary. A store at twice A means twice the numerical address, not the next 16-bit element.

Implicit inputs include incoming machine state, globals, memory contents, indirect-call results, and secondary machine outputs. One incoming value determines the initial call target; another supplies an argument shifted left by four. Explicit arguments alone therefore do not determine execution.

### Outputs, preconditions, and failures

No return value or normal completion is visible. There is no explicit validation, status code, rollback, cancellation check, or error translation.

Progress through any prefix requires its indirect targets to be callable, its accesses to be permitted by the environment, and its dependencies to return. Address zero and other low numerical addresses are explicitly accessed. Ordinary application-memory assumptions are not established preconditions.

Invalid accesses or targets may prevent progress; fault delivery and recovery are **documented_only**.

### Width and layout conventions

Explicit accesses are 8, 16, or 32 bits. Address calculations are predominantly represented with 32-bit operands. Represented 64-bit results are sometimes consumed as separate low and high 32-bit portions.

Arithmetic deductions below use 32-bit bit-pattern arithmetic: products, sums, and left shifts retain their low 32 bits; narrowing retains the destination’s low bits. Logical right shifts apply where the represented operand is unsigned. Whether all signed-looking expressions faithfully describe wrapping machine operations remains **documented_only**.

For global observations, this contract uses descriptive labels:

- **Seed global:** the opening address source, represented as 32 bits.
- **Clear global:** repeatedly assigned zero.
- **State global:** assigned zero twice and independently read at several later stages.
- **Selector global:** independently observed to select destinations and a later word-read address.
- **Range global:** assigned a dependency result logically shifted right by 18.

These labels do not assert disjoint storage. Exact symbolic-global widths, overlaps, and conversion details are not independently established. Endianness, alignment requirements, and complete object layouts are also unknown.

## Behavior

### Opening calls and halfword stores

Four indirect calls precede the first explicit store:

- The first receives twice A and the implicit incoming value shifted left by four.
- The second has no displayed explicit arguments.
- The third receives twice A in both displayed argument positions.
- The fourth has no displayed explicit arguments.

The first target depends on incoming machine state. Subsequent opening targets derive from embedded numerical anchors.

The following eighteen 16-bit stores have no intervening explicit calls:

- V at twice A.
- The low 16 bits of A shifted left by 15, at A.
- Four alternating pairs at 128A and 64A. The 128A payload is V throughout. The first 64A payload is the low 16 bits of A shifted left by 15; the other three use A shifted left by seven.
- Four more alternating pairs at 128A and 64A. The 128A payload is zero; the 64A payload remains the low 16 bits of A shifted left by seven.

The shift-by-15 halfword is 0x8000 for odd A and zero for even A. The shift-by-seven halfword depends only on A’s low nine bits.

Coincident numerical destinations do not change the access order or remove intermediate stores.

### Three seed-global observations and clearing

Before the first seed-derived clearing store, the representation references the seed global three separate times:

| Observation order | Captured use |
|---|---|
| First | Supplies all four later large-scaled destinations. |
| Second | Supplies the destination multiplied by 32. |
| Third | Supplies the initial destination multiplied by 64. |

The six zero halfword stores occur in this order:

1. Third observation multiplied by 64.
2. Second observation multiplied by 32.
3. First observation multiplied by 1,048,576.
4. First observation multiplied by 524,288.
5. First observation multiplied by 1,048,576 again.
6. First observation multiplied by 524,288 again.

No explicit call intervenes among these three observations. Their equality nevertheless requires stable, nonvolatile observations without intervening external change. The static representation does not justify replacing them with one observation unconditionally.

The clear global is then assigned zero. Further call groups alternate with additional zero assignments to it. Arguments include explicit zeros, captured results, and shifted results. Some returns are discarded, but their producing calls remain observable events with unknown effects.

### Dependency-derived halfword accesses

The next phase contains six main write batches using seeds formed from a dependency-result portion shifted left by 16. Calls separate batches and, in some batches, separate stores.

The first two batches each write at twice the seed, at the seed plus a masked offset, again at twice the seed, and directly at the seed. The masked offset is the seed’s low 24 bits logically shifted right by 14.

The remaining four batches each write at:

- Twice the seed.
- The seed plus the same masked-offset formula.
- A dependency-produced displacement plus 256 times the seed.
- 256 times the seed.

These formulas describe numerical destinations, not array indexing or a verified record layout.

Under the 32-bit interpretation, each seed has sixteen zero low bits. Halfword payloads obtained by narrowing that seed, or its left-shift-by-two, eight, or ten forms, are zero.

One displacement-based store instead uses a field formed by masking a captured value to 30 bits, shifting right by 20, shifting left by 15, and narrowing to 16 bits. Only the captured value’s bit 20 contributes; the halfword is zero or 0x8000.

Following the sixth batch, ten further halfword stores occur before another clear-global assignment:

- A pair through a reduced address derived from the seed’s low 24 bits shifted right by eight. The doubled destination receives the low halfword of a returned displacement; the direct destination receives zero.
- Two pairs at twice the original seed and at the original seed. Each doubled destination receives that captured displacement’s low halfword; each direct destination receives zero.
- Four zero stores alternating between 8,388,608 and 4,194,304 times the seed logically shifted right by 16.

Captures remain distinct from later memory observations. Unknown calls are not assumed to preserve referenced memory or globals.

### Literal-zero destinations and secondary outputs

A subsequent call sequence uses captured values explicitly assigned zero. Their represented shifts and products remain zero across the calls.

Twelve distinct zero halfword stores then target numerical address zero. They are not one coalescible store.

After another clear-global assignment and further calls, a returned address receives zero halfword stores first at twice its numerical value and then directly at that value.

Four subsequent groups consume addresses obtained through secondary machine outputs. The first three groups each perform four zero halfword stores, alternating between doubled and direct addresses. The fourth performs one such pair.

The state global is then assigned zero. Later observations of it are not constants merely because of this assignment.

### Byte selection and word-state propagation

A long phase interleaves calls with byte-selected stores and 32-bit accesses.

For byte-based selection, an unsigned byte is read from a computed address, 17 is added, and one byte is written at that numerical destination. Such destinations range from 0x11 through 0x110. This bound applies to byte-derived selectors, not automatically to observations of the selector global, whose exact width is unresolved.

Selector-source formulas include scaled numerical values plus one. Scales include two, four, 16, 64, 128, 1,024, and larger powers of two. Some selector addresses derive from earlier selectors rather than fresh dependency results.

Payloads include zero, low bytes of shifted results, low bytes of word reads, and narrowed upper fields. Several nonzero writes are followed by calls, a fresh selector observation, and another store. The later destination need not match the earlier one.

Word accesses include destinations four or sixteen times a produced value plus 20, larger scaled destinations plus 20, and reads at derived offsets four or 20. Payloads propagate selectors, shifted results, captured words, globals, and zeros.

A captured word may later supply multiple byte payloads across calls without being reread. Conversely, a repeated selector-source expression represents a new observation where explicitly present. Neither capture nor reread may be substituted for the other.

### State-global captures and selector-global ordering

The following observation relationships are established beyond the general access families.

**Earlier state capture.** After an indexed word store whose payload is a masked dependency-derived field shifted left by five, the state global is read and captured. Intervening calls follow. A later indexed word store receives that captured value shifted left by five, retaining 32 bits. It does not use a fresh state-global observation at the later store.

**Earlier selector-global capture.** During the byte-propagation phase, the selector global is observed and captured. Zero is stored at that captured numerical value plus 17. Calls and another selected payload store follow. Further calls receive the captured selector shifted left by two. A later byte read uses twice that captured selector plus one, and its result selects another zero-byte destination. The selector global is not reread for these particular uses.

**Later state reset and capture.** Much later, the state global is assigned zero again. Five indirect calls occur before an indexed 32-bit zero store at four times a returned value plus 20. Only after that store is the state global read into a new capture. Both calls and the indexed zero store precede the observation; the store may alias global storage.

Five more calls precede a new selector-global observation. Its value plus 17 selects a byte store carrying the low byte of the new state capture.

**Selector reread between call groups.** Nine further calls intervene before another selector-global observation. This new selector is captured and selects a byte store carrying the state capture logically shifted right by 22, narrowed to eight bits. That payload still comes from the earlier state capture, not a new state-global read.

Five further calls occur before a 32-bit read at 64 times this captured selector. The selector global is not freshly observed to form that word-read address.

**State reread after an indexed store.** The resulting word is captured and stored at four times its own numerical value plus 20. After this indexed store, the state global is independently read again. The new observation, multiplied by 33,554,432, determines a later destination base. Five calls intervene before the captured word is stored at that base plus 20.

Thus, the state observations supply different effects: an earlier shifted word payload, later byte payloads, and a still later destination. Intervening explicit stores can affect observations through aliasing, independently of dependency effects.

### Late layouts and observations at 0x44

Late phases access word-oriented blocks at offsets zero and four and pass addresses at offset 12. These observations establish neither allocation size nor a complete record type.

Other effects include paired byte stores at offsets 17 and one from computed bases, and a byte store at a scaled address plus 28.

One captured base receives byte value 8 at offset 17. A 32-bit observation of absolute numerical address 0x44 then supplies a call argument. After five calls, the same captured base receives byte value 5 at offset 17. Absolute address 0x44 is observed again for a subsequent call argument.

These are separate observations, each after its corresponding byte assignment. The byte stores themselves may overlap relevant storage; the intervening calls may also change it.

Later, another independent 32-bit read of absolute address 0x44 supplies a word-store payload at eight times a dependency result plus 20. After further calls, a read at a derived value plus 0x44 supplies another indexed word-store payload. That derived read is not interchangeable with any absolute-address observation.

Subsequently, a 32-bit dependency result logically shifted right by 18 is assigned to the range global. Its assigned value is between zero and 16,383. A separate later result is similarly shifted; shifting that reduced result right by another 19 necessarily yields zero.

### Unconditional repetition

Before the terminal loop, a captured base is explicitly zero. Its selector-source formula, 32 times the base plus one, therefore addresses numerical byte location one.

A selector byte is read there, and the low byte of a dependency result shifted left by two is written at the selector plus 17. The shifted result is retained separately as both an initial evolving call argument and an initial payload capture.

Each repetition contains:

- Five indirect calls, the first receiving the evolving shifted result and the previous selector shifted left by 18.
- A fresh byte observation at address one.
- A selected byte store using the retained payload logically shifted right by 22.
- Five further indirect calls.

Near the end, a new result shifted left by two becomes the next repetition’s evolving argument. The payload capture is instead explicitly replaced with zero.

Consequently, only the first repetition’s middle store can carry a nonzero payload. Later middle stores carry zero, but their destinations can change with fresh selector observations. There is no visible exit condition.

## Side effects

Established effects are indirect calls, explicit memory reads and writes, and global assignments. The function is nontransactional: any completed prefix may remain visible if a dependency fails to return or an access prevents progress.

No identifiable allocation or release contract is supplied. Dependency-produced addresses are not established allocations. Passing an address does not establish ownership transfer, lifetime extension, release, or retention.

Repeated or overlapping accesses remain significant. Device behavior, volatile storage, external observers, and aliasing prevent assuming that redundant-looking effects are dispensable.

Thread safety, reentrancy, synchronization, hardware ordering, and atomicity are **documented_only**.

## Dependencies

F-4d6dce17a2b3 is the only supplied opaque function ID. No opaque IDs are supplied for its indirect dependencies; their identities remain **documented_only**. Inventing IDs or assigning semantic names would imply unavailable provenance.

The visible dependency interface consists only of displayed arguments, consumed return portions, secondary machine outputs, and positions relative to explicit effects. Similar target-offset patterns do not establish identical targets when their numerical anchors differ.

No dependency is assumed to preserve globals or memory, return normally, validate addresses, allocate or release storage, or report errors through a known convention.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening parity and repetition.** For odd A, the opening store directly at A carries 0x8000. Address 128A subsequently receives V four times and zero four times, interleaved with 64A stores.

2. **Independent seed reads.** If the three seed observations yield 1, 2, and 3 respectively, the first clearing destinations are 192 and 64. The remaining four destinations are 1,048,576, 524,288, 1,048,576, and 524,288.

3. **Captured state payload.** If the earlier state capture is 3 and later calls change the global to 9, the specified shifted word payload remains 96, not 288.

4. **Reset does not fix a later read.** If the indexed word-zero store following the later reset overlaps the state global, that store precedes the capture. A conforming observation must account for the actual overlap and byte order, both otherwise unresolved.

5. **Selector reread versus capture.** If successive late selector-global observations yield 2 and 7, the associated byte destinations are 19 and 24. The subsequent scaled word read uses the second capture, giving numerical address 448, despite later global changes.

6. **Destination-state observation.** If the state observation after the self-indexed word store yields 1, the later word destination is 0x02000014. An earlier captured state value cannot replace that observation.

7. **Separate absolute reads.** If address 0x44 yields different words after byte assignments 8 and 5, the respective calls receive those separate words. Reusing the first is not equivalent.

8. **Zero-address group.** Reaching the literal-zero group entails twelve distinct zero halfword stores at address zero, subject to environmental access behavior.

9. **Range and repetition.** A result of 0xFFFFFFFF produces range-global value 0x3FFF. If terminal calls return and accesses succeed indefinitely, repetition continues indefinitely; middle-store payloads are zero after the first repetition.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented function boundary, explicit interface, and calling convention.
- Dependency identities, complete argument contracts, secondary-output semantics, and effects.
- Global widths, volatility, signed conversions, and overlapping storage.
- Address validity, alignment, permissions, device mappings, and endianness.
- Executable-level treatment of signed-looking shifts and overflowing arithmetic.
- Faults, interrupts, concurrency, external termination, and omitted control-flow regions.

Possible initialization or state-record intent is inference, not an acceptance requirement.

## Evidence

This contract uses only the supplied static representation. Embedded comments, prior prose, and reviewer feedback are not independent authority.

Established evidence includes separate seed-global references and their distinct uses; captured and reread state values; selector-global observations across call groups; indexed stores before subsequent observations; separate reads at absolute address 0x44; narrow access widths; and unconditional terminal repetition.

Arithmetic conclusions are conditional on the stated width interpretation. They establish neither valid storage nor dependency semantics. No runtime execution, tests, implementation access, or independently verified dependency contracts were available.
