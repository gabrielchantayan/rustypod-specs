<!-- Trusted provenance: F-abd9c19a866f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-abd9c19a866f

## Purpose

F-abd9c19a866f performs a long, ordered sequence of indirect dependency invocations, followed by mixed-width memory updates and a final unresolved indirect invocation.

No application-level purpose is established. Character-valued constants, scaled addresses, and reference-like writes do not establish formatting, collection maintenance, allocation, or device programming.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, transformations, and ordering.
- **Inferred intent:** possible interpretations that impose no acceptance requirements.
- **documented_only:** unresolved semantics or explicitly identified coverage limits.

Requirements are conditional on the supplied static representation accurately describing executable behavior. No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no declared return value. It accepts no explicit buffer, length, status destination, or ownership token.

Implicit inputs include incoming machine context, a context-selected initial invocation target, an incoming word used in shifted arguments, dependency results and secondary outputs, computed-address memory, absolute-address storage, and an unidentified global word.

The representation ends with a return after the final invocation. Whether that invocation returns, and the complete machine-level calling convention, remain unknown.

### Widths and storage

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword access | 16 bits |
| Word access | 32 bits |
| Composite dependency result | 64 bits |
| Address-bearing arithmetic | Predominantly 32 bits |

Byte reads are unsigned, producing 0–255. Byte and halfword stores retain the low eight and sixteen bits respectively. Composite results provide low and high 32-bit words. Logical composite shifts by 34, 36, and 44 bits correspond to the high word shifted right by 2, 4, and 12 bits.

Offsets identify addressed storage, not proven structure fields. Byte offset `0x15` overlaps a word starting at `0x14`; byte offset `0x11` overlaps a word starting at `0x10`. Numerical effects of overlap depend on endianness.

For numerical examples, **32-bit bit-vector arithmetic** means retaining the low 32 bits after addition, subtraction, multiplication, or left shift. This convention does not establish defined behavior for every represented signed expression.

Endianness, alignment requirements, address mappings, signed overflow, signed-right-shift behavior, and excessive shift counts remain **documented_only**.

### Preconditions and failures

Completion requires every reached target and memory access to be supported by the environment. No explicit target, pointer, bounds, alignment, or arithmetic validation is represented.

Low addresses and byte-derived addresses are used directly, without null-sentinel handling or validated indexing.

There is no explicit error result, rollback, recovery path, or cleanup guarantee. A fault or nonreturning dependency can prevent later effects while leaving earlier effects intact. Dependencies are not assumed to preserve globals, memory, permissions, ownership, or lifetimes.

## Behavior

### Execution and retained roles

The represented body has a straight-line dependency region, a direct-update region, and a final indirect invocation. No explicit conditional branch, retry, or data-dependent loop is visible. Dependencies may behave differently internally.

The following are independent documentation roles, not asserted object types:

| Role | Meaning |
|---|---|
| Selected base | A retained dependency word shifted left by 25 |
| Scaled producer | A separate dependency word |
| Scaled base | Scaled producer multiplied by `2^25` |
| Retained payload | Another dependency word shifted left by eight |
| Small index | Low fifteen bits of a dependency word shifted left by eight, then logically shifted right by six |
| Small base | Twice the small index |
| Final pair | Low and high words of the last composite result before direct writes |
| Readback | Fresh word read from scaled base plus `0x14` |
| Saved word | Word read through the absolute-byte-derived base at offset `0x54` |
| Quadrupled base | Four times the saved word |
| Eightfold value | Eight times the saved word |
| Doubled link | Twice a later word read from small base plus `0x74` |
| First route | Word read at offset `0x74` through a byte from quadrupled base plus `0x05` |
| Observed base | Word read from quadrupled base plus `0x04` |
| Late route | Word read at offset `0x74` through the second byte observation at observed base plus `0x05` |
| Doubled route / quadrupled route | Twice / four times the late route |
| Adjusted quantity | Quadrupled base minus `0x96` |
| Repeated base | Four times the adjusted quantity |
| Global base | Retained word sampled from the unidentified global |

Under bit-vector arithmetic, the small index is a multiple of four from 0 through 508; the small base is a multiple of eight from 0 through 1016. These ranges establish no valid-memory guarantee.

Left shift by eight followed by logical right shift by eight discards the original high byte. A 30-bit left shift followed by a seven-bit left shift yields zero under this interpretation. A 19-bit selection shifted left by two is at most `0x1FFFFC`, so subsequent logical right shifts by 23 or 24 yield zero. Selecting the low sixteen bits after a sixteen-bit left shift also yields zero. These are argument transformations, not evidence of an external record format.

### Initial stores and readback

The first direct word store places the selected base at final-pair high word plus `0x14`. The high word’s low byte then goes to selected base plus `0x09`. A word store places the scaled base at 256 times the final-pair low word plus `0x54`, after which selected base plus `0x09` receives the selected base’s low byte.

Scaled base plus `0x14` is cleared before a byte is read at scaled base plus `0x05`. Small base plus `0x14` is then cleared, and the observed byte is zero-extended into a word at scaled base plus `0x34`. Only afterward is the readback obtained.

The readback is not unconditionally zero: intervening writes can alias the cleared word, and memory may have external access semantics.

Small base plus `0x14` is cleared again. Two consecutive byte stores put the readback’s low byte at small base plus `0x15`. Both stores are represented effects.

### Absolute-byte input and early updates

The byte at absolute `0x05` is read and retained as a zero-extended address base. This precedes the byte store of the small base at absolute `0x01`.

The absolute-byte-derived base plus `0x15` receives the small index’s low byte. Scaled base plus `0x11` receives the payload’s low byte; the full payload goes to readback plus `0x54`; scaled base plus `0x11` is then zeroed.

The saved word is read from the absolute-byte-derived base plus `0x54` before that location receives the readback. Small base plus `0x34` receives the small index.

A word read from scaled base plus `0x74` supplies a base whose `0x54` location receives the scaled producer shifted left by 26. Before that location later receives the payload, a separate compound store performs **two represented word reads from small base plus `0x74`**:

- One observation supplies the destination base, with destination offset `0x54`.
- The other supplies the stored word.

Their relative operand-evaluation order is not established. Equality of the observations is not required. Describing this effect as an unconditional self-store would be incorrect under changing-memory or external-access semantics.

Next, saved word plus `0x24` receives the saved word, and the scaled-base-derived object’s `0x09` byte receives its low byte. After the payload replacement at that object’s `0x54`, those last two stores repeat.

Small base plus `0x14` receives the scaled producer shifted left by 26. Absolute `0x54` then receives the saved word shifted left by one as a word store. Small base plus `0x14` subsequently receives the saved word twice.

Two byte stores put the quadrupled base’s low byte at small base plus `0x15`. Absolute `0x15` then receives the small base’s low byte, before the quadrupled-base payload store and small-base `0x34` replacement.

### Intermediate routing and mixed-width effects

Quadrupled base plus `0x54` receives the payload, and small base plus `0x34` receives the saved word shifted left by two. A fresh word read from small base plus `0x74`, doubled, establishes the doubled link. This observation is separate from both earlier reads of that location.

Quadrupled base plus `0x54` is replaced with the quadrupled base. Its `0x15` byte then receives the eightfold value’s low byte. **Saved word plus `0x44` receives the doubled link before the byte read at quadrupled base plus `0x05`.**

That byte supplies the address base for the first-route word read at offset `0x74`. First route plus `0x44` receives the doubled link. Quadrupled base plus `0x15` then receives the quadrupled base’s low byte, its `0x0D` byte receives the first route’s low byte, and its `0x14` word receives the quadrupled base. Its `0x54` word is replaced with the saved word shifted left by two.

A word read from quadrupled base plus `0x64` supplies another base. That base receives the first route’s low byte at `0x0D` and its own retained address value at `0x14`.

The word read at quadrupled base plus `0x04` now establishes the observed base. The two byte observations at observed base plus `0x05` have the following intervening effects:

- **Before the first observation**, doubled link plus `0x09` receives the first route’s low byte, and doubled link plus `0x44` receives the eightfold value.
- **After the first observation**, quadrupled base plus `0x09` receives the doubled link’s low byte. First route plus `0x44` receives the **zero-extended first observed byte as a word**. Quadrupled base plus `0x14` receives the eightfold value; doubled link plus `0x15` receives the observed base’s low byte; doubled link plus `0x44` receives the quadrupled base.
- **Only after these effects** does the second byte observation occur.

Thus doubled link plus `0x44` has two distinct word stores, with the first observation and the first-route replacement between them. None may be omitted merely because another store later overwrites the same location.

Following the second observation, quadrupled base plus `0x15` receives the eightfold value’s low byte. The second byte supplies the address base for the late-route word read at offset `0x74`. Quadrupled base plus `0x15` next receives the observed base’s low byte, its `0x54` receives the saved word shifted left by two, its `0x09` receives the doubled route’s low byte, and its `0x14` receives the eightfold value.

These accesses are ordered mixed-width effects, not a proven abstract linking operation. Aliasing can affect either byte observation and either routed word read.

### Constants, global sampling, and repeated writes

The late route supplies addresses for three constant stores: byte `0x3A` at four times the late route, halfword `0x003A` at eight times the late route, and word `0x0000003A` at quadrupled route plus `0x20`.

Repeated base plus `0x20` receives, in order:

1. Word `0x20`.
2. Word `0x2F`.
3. A zero-extended byte freshly read at repeated base plus `0x04`.
4. Word `0x20`.

The global base is sampled after the fourth store and **before** word `0x20` is stored at absolute `0x60`. That retained sample supplies subsequent global-base addresses; no reread is represented.

An initial four-store group places the quadrupled route at eightfold value plus `0x54`, the repeated base’s low byte at global base plus `0x19`, the global base’s low byte at repeated base plus `0x11`, and the eightfold value at global base plus `0x34`.

Subsequent repeated groups retain that order and those two byte values, but use eight times the **adjusted quantity** both as the first store’s base and as the last store’s value. Their first store still contains the quadrupled route.

Repetition is finite and explicitly represented, not caller-controlled. Exact multiplicity is **documented_only in this contract**, a coverage limit rather than evidence of variable execution. Repeated stores must not be collapsed into a final-state assignment.

### Final observations and transfer

A word is saved from absolute `0xA9`, followed by a word from quadrupled route plus `0x74`. Absolute `0x3A` then receives the low byte of eight times the adjusted quantity plus `0x30`. Only afterward are words saved from doubled route plus `0x14` and repeated base plus `0x04`.

Doubled route plus `0x0D` receives the repeated base’s low byte. Repeated base receives byte `0x6C` at `0x08` and the global base’s low byte at `0x0D` and `0x09`. Doubled route plus `0x54` receives the doubled route.

Absolute `0x67` receives the saved absolute-`0xA9` word’s low byte. A word is then read from doubled route plus `0x44`; **after that read**, a fresh byte read from absolute `0x67` supplies the byte copied to absolute `0x21`.

The loaded `0x44` word supplies a byte at repeated base plus `0x10` and a word at global base plus `0x54`. Its signed right shift, with count equal to the repeated base’s low eight bits, supplies the byte at doubled route plus `0x01`. Global base plus `0x54` then receives the repeated base.

A fresh word is read from repeated base plus `0x40`. Global base plus `0x74` receives the previously saved repeated-base `0x04` word, and the fresh `0x40` word replaces repeated base plus `0x10`. Global base plus `0x44` receives the doubled route.

A second fresh absolute-`0x67` byte supplies repeated base plus `0x09`. Doubled route plus `0x09` receives the repeated base’s low byte; repeated base plus `0x44` receives the full saved absolute-`0xA9` word. A word read from repeated base plus `0x54` establishes a new destination base. A third fresh absolute-`0x67` byte again supplies repeated base plus `0x09`.

The saved quadrupled-route `0x74` word supplies a byte at the new destination base plus `0x0D`. Doubled route plus `0x54` receives the saved doubled-route `0x14` word. A fresh word is read from repeated base plus `0x14`; doubled route plus `0x11` receives the saved quadrupled-route word’s low byte. Repeated base plus `0x09` and `0x44` receive the new destination base as byte and word respectively.

A word read from doubled route plus `0x04` establishes the final object. Halfword `0x0065` is stored at twice its value. Its `0x64` word is read before the new destination base receives the fresh repeated-base `0x14` word’s low byte at `0x11` and word 100 at `0x54`. The final object’s `0x74` word is then read.

A word read from doubled route plus `0x64` supplies another destination. Doubled route plus `0x09` receives the final object’s low byte. The new destination’s `0x54` receives the final object’s loaded `0x64` word, and the new destination itself is stored as a word at twice that loaded value.

The final invocation receives four represented arguments: `0x72`, the final object’s loaded `0x64` word, the saved doubled-route `0x14` word, and the final object’s loaded `0x74` word. No explicit restoration or cleanup follows.

## Side effects

The footprint includes absolute low addresses, dependency-derived addresses, byte-derived addresses, and memory-followed addresses. It is not bounded to an explicit supplied object.

Overwritten stores and repeated reads remain observable effects. Final-memory equality alone does not establish equivalence where accesses can fault, be monitored, or affect external state.

Purity, idempotence, atomicity, transactional behavior, reentrancy, thread safety, and alias safety are not established.

No direct allocation, release, or ownership transfer is identified. Dependency ownership effects and accessed-memory lifetimes remain unknown.

## Dependencies

- **F-unknown-001:** initial context-selected invocation, producing the first composite result.
- **F-unknown-002:** intervening unresolved invocation population; this label does not imply a common target.
- **F-unknown-003:** final unresolved invocation.

These IDs do not assert distinct targets.

Immediately after F-unknown-001, the next invocation receives its high word shifted left by ten, its unchanged high word, and its low 24-bit selection shifted left by six.

The intervening population contains zero through four represented arguments, word and composite results, unresolved secondary outputs, repeated arguments, literal zeroes, masks, and shifts. Calls with unused primary results remain effects. Complete invocation inventory and exact identities are **documented_only** coverage limits; calling conventions, preservation, failures, and ownership effects are unresolved.

F-unknown-003 receives the four arguments specified above. Its result and state effects are unknown.

## Acceptance examples

These are conditional static cases, not executed tests.

### Initial arguments and width boundaries

If F-unknown-001 returns low word `0xAB123456` and high word `3`, the next arguments are `0x00000C00`, `3`, and `0x048D1580` under bit-vector arithmetic.

A small-index producer of `0x7F` yields index 508 and small base 1016. Absolute `0x01` and later absolute `0x15` receive byte `0xF8`. A producer of `0x80` yields zero for both roles, without establishing valid memory.

### Independent early link observations

If the destination-supplying read from small base plus `0x74` observes address A and the value-supplying read observes word B, the compound store writes B at A plus `0x54`. It need not write A. Either operand-evaluation order remains permitted.

### Intermediate ordering

If the saved word is `0x100`, the quadrupled base is `0x400` and the eightfold value is `0x800`. Saved word plus `0x44` receives the doubled link before the quadrupled-base `0x05` byte read.

Doubled link plus `0x44` subsequently receives `0x800` before the first observed-base byte observation and `0x400` before the second. If those observations produce `0x12` and `0x34`, first route plus `0x44` receives word `0x12` between them; the later routed word is read at absolute `0xA8`, from `0x34 + 0x74`. Differing observations require compatible aliasing or environmental behavior.

### Absolute effects and fresh observations

A saved word of `0x80000001` produces word `0x00000002` at absolute `0x54` under bit-vector arithmetic.

A saved word of `0x100` produces adjusted quantity `0x36A`; absolute `0x3A` therefore receives byte `0x80`. That store follows the quadrupled-route `0x74` read and precedes the doubled-route `0x14` read.

If the global sample is G, later groups retain G despite subsequent modification of its backing storage.

If the three absolute-`0x67` reads observe `0x11`, `0x22`, and `0x33`, their destination stores use those respective bytes, not unconditional reuse of the initially stored byte.

### Trace and failure boundaries

The constant-word sequence `0x20`, `0x2F`, observed byte, `0x20` cannot be replaced by one final store for access-trace equivalence. A fault at any required access can prevent completion; no rollback is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose, object model, and validity of the represented function boundary.
- Complete dependency inventory, target identities, secondary-output interfaces, and preservation behavior.
- Exact repeated-group multiplicity within this contract.
- Endianness, alignment, mappings, and external access semantics.
- Signed overflow, signed right shift, and shift counts outside 0–31.
- Operand-evaluation order for the two reads within the early compound store.
- Aliasing, concurrency, ownership, and memory lifetime.
- Fault handling and whether the final invocation returns.

Link maintenance, character output, and device programming are inferred possibilities only.

## Evidence

The supplied static representation supports the access widths, retained values, inter-statement ordering, independent early link observations, intermediate `0x44` replacements, fresh byte observations, global sampling, absolute effects, and final arguments described here.

The prior document and reviewer feedback are not independent behavioral evidence. Complete dependency enumeration and repeated-group counting are identified coverage limits, not inferred semantics.

No dependency inspection, implementation access beyond the supplied representation, runtime execution, or tests have been performed. Numerical examples use the explicitly stated arithmetic assumptions.
