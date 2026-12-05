<!-- Trusted provenance: F-2bb6b2a5d2b0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2bb6b2a5d2b0

## Purpose

F-2bb6b2a5d2b0 performs an ordered sequence of indirect calls and mixed-width memory updates, followed by unconditional repetition. The supplied representation contains no normal return path.

Its observable behavior is a trace of reads, writes, and calls—not a transformation between bounded input and output buffers. Addresses depend on explicit arguments, incoming machine state, globals, memory contents, and dependency results.

**Inferred intent:** repeated clearing and scaled-address updates suggest initialization or state programming. Neither hardware semantics nor an application-level purpose is established.

This contract distinguishes:

- **Established static evidence:** operations and ordering visible in the supplied implementation representation.
- **Conditional deductions:** arithmetic consequences under explicitly stated width assumptions.
- **documented_only:** unresolved ABI, dependency, memory-map, and execution properties.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented width or shape | Visible use |
|---|---|---|
| First | 32-bit opaque value | No direct use in the represented body. |
| Second | 32-bit opaque value | No direct use in the represented body. |
| Third | Pointer to 16-bit storage | Used as a destination and as a numerical address seed. |
| Fourth | 16-bit opaque value | Supplies several initial halfword writes. |

The third argument supplies neither a length nor a demonstrated allocation boundary. Multiplying its numerical value produces absolute destinations; these are not established offsets within one object.

Absence of direct references to the first two arguments does not establish that unresolved dependencies ignore their incoming machine-state representation.

### Ambient inputs

Execution additionally consumes:

- Incoming control state used to construct the first call target.
- An incoming word shifted left by four for the first call.
- An incoming signed halfword shifted left by five for initial stores.
- Global values, including an address seed and separately referenced address-bearing storage.
- Primary and secondary machine results of indirect calls.
- Byte and word contents at calculated and low absolute addresses.

The explicit argument list is therefore insufficient to define a standalone invocation environment.

### Outputs, ownership, and preconditions

No explicit result is returned. If all reached accesses succeed and all dependencies return, execution reaches an infinite loop.

No allocation, release, or explicit ownership transfer is directly identified. This does not constrain unresolved dependencies: they may retain addresses, alter ownership, allocate, or release memory.

Continued execution requires valid call targets, a compatible calling convention, meaningful ambient state, and support for every reached access. Valid storage at the third argument alone is insufficient.

No null, bounds, alignment, permission, or target-validity checks are visible. No recoverable error result is represented.

## Behavior

### Widths and address interpretation

Visible accesses include byte reads and writes, halfword writes, and 32-bit reads and writes. Narrow stores retain only the corresponding low-order bits; they do not initialize adjacent storage.

Address arithmetic is represented using 32-bit words and pointer conversions. Signed shifts and multiplications make the representation unsuitable as a portable overflow specification. Numerical examples below assume **32-bit machine-word arithmetic**, retaining the low 32 bits of address calculations.

Byte order, alignment requirements, and actual instruction behavior remain documented_only. Offsets such as +1, +4, +0x11, and +0x14 describe observed access locations, not an established structure layout.

For clarity, this contract assigns descriptive labels to global storage:

- **Seed global:** supplies the early scaled clearing addresses.
- **Clear global:** repeatedly receives zero during the halfword-oriented prefix.
- **Propagation global:** cleared before the byte-oriented phase and later captured, cleared, and reloaded.
- **Address global:** separately read to obtain numerical destinations or address seeds.
- **Shift-result global:** receives a dependency result logically shifted right by eighteen.

These labels do not establish semantic roles, disjoint storage, or original symbol widths.

### Entry and initial halfword writes

Four indirect calls precede the first store:

1. A call with twice the numerical third argument and the ambient word shifted left by four.
2. A call with no explicit operands shown.
3. A call with twice the numerical third argument in both shown operand positions.
4. Another call with no explicit operands shown.

“No explicit operands shown” does not establish an absence of machine inputs.

Let the numerical third argument be the **input address** and the fourth argument the **input halfword**. Eighteen 16-bit stores follow:

| Store positions | Destinations, in order | Values, in order |
|---|---|---|
| 1–2 | Twice the input address; input address | Input halfword; ambient signed halfword shifted left by five |
| 3–4 | 128 times; 64 times the input address | Input halfword; ambient signed halfword shifted left by five |
| 5–10 | Three pairs at 128 times, then 64 times the input address | Input halfword; low halfword of the input address shifted left by seven |
| 11–18 | Four pairs at those same destinations | Zero; low halfword of the input address shifted left by seven |

Repeated writes remain separate trace events. Aliasing can make later stores overwrite earlier ones; no disjointness check is visible.

### Seed-global read and clearing chronology

The seed global is read **three times before the first clearing store**:

1. The first read is captured and retained.
2. The second read determines the destination at 32 times that read’s value.
3. The third read determines the destination at 64 times that read’s value.

The six subsequent halfword zero writes occur in this order:

| Order | Destination source |
|---|---|
| 1 | 64 times the third seed read |
| 2 | 32 times the second seed read |
| 3 | 1,048,576 times the retained first seed read |
| 4 | 524,288 times the retained first seed read |
| 5 | 1,048,576 times the retained first seed read |
| 6 | 524,288 times the retained first seed read |

No intervening call appears among these three reads, but their equality is not established. Volatile storage, external changes, or access-specific effects cannot be excluded. Conversely, after capture, the final four destinations use the retained first value rather than reloading the global.

The clear global then receives zero.

### Call-driven halfword updates

Further indirect-call groups alternate with additional zero writes to the clear global. Shown operands include zeros, shifted prior results, and low and high 32-bit portions of results represented in 64-bit containers.

Those paired portions are established data-flow distinctions, not an established public two-result return convention.

Several stages derive a numerical base by shifting a high result word left by sixteen. Their halfword destinations include:

- Twice the base.
- The base itself.
- The base plus its low 24 bits logically shifted right by fourteen.
- 256 times the base.
- A dependency-produced offset plus 256 times the base.

Stores at these locations are separated by calls. Some use a halfword retained from the preceding stage; others use zero or newly narrowed shifted values. A stage cannot generally be described as independently clearing all its destinations.

Under 32-bit machine-word arithmetic, a base constructed by a sixteen-bit left shift has sixteen low zero bits. Its low halfword and the low halfwords of further left shifts by two, eight, or ten are therefore zero. This arithmetic does not remove the accesses or validate their destinations.

After the final such stage, the routine also writes through a reduced base formed from the low 24 bits shifted right by eight. A narrowed dependency result supplies stores at doubled destinations; zero is written at the corresponding unscaled destinations. Four additional zero stores use the final base’s upper portion scaled by 8,388,608 and 4,194,304, alternating between those destinations.

The clear global is cleared again. A following call phase retains explicitly zero numerical operands and leads to **twelve halfword zero writes at represented address zero**. These writes are unguarded. The clear global is then cleared once more.

### Returned-address clearing and byte-phase entry

A later call result supplies a destination for two halfword zero writes: first at twice its numerical value, then at the value itself.

Four further call groups expose secondary machine results as destinations. The first three each perform two doubled/unscaled zero-write pairs; the fourth performs one pair.

The propagation global then receives zero, before the byte-oriented work begins. This is a distinct global update from the preceding clear-global writes.

### Byte-oriented propagation and word updates

The long finite byte-oriented phase repeatedly combines:

- Unsigned selector-byte reads, commonly at a calculated base plus one.
- Byte writes at the selector’s numerical value plus 0x11.
- Intervening indirect-call groups.
- Fresh selector reads after those calls.
- Word reads and writes at separately calculated addresses.

A destination formed solely from an unsigned byte plus 0x11 lies between 0x11 and 0x110 inclusive. This range is not evidence that those addresses are accessible.

Propagated bytes frequently come from the low eight bits of a 32-bit read at a retained base plus four. Other byte values come from shifted dependency results, retained shifted words, or zero. Base calculations include scaling by 1,024 or 2,048, doubling, quadrupling, adding eight, and extracting selected upper bits.

The routine does not establish one uniform traversal rule. In particular, some selectors are reloaded from the same address after calls, while others are read from addresses derived from a previously retained selector or dependency result.

Word stores commonly target a calculated address plus 0x14. Values include zero, retained selectors, scaled numerical addresses, and shifted retained global values. Some later byte pairs target a retained base plus 0x11 and then that base plus one, in that order.

A later word-oriented portion reads a first word and a following word, and forms an address twelve bytes beyond the word base. Such accesses do not establish allocation ownership or a named record type.

### Global and absolute-read chronology

The following distinctions are explicit and must not be replaced by assumptions that globals remain zero or stable.

#### Propagation global

1. **Initial clearing:** zero is stored before the byte-oriented phase.
2. **First retained capture:** much later, after a word store derived from a secondary result, the propagation global is read into a retained word. Calls intervene before that retained word, shifted left by five, is stored at a dependency-derived destination plus 0x14. That store does not reload the global.
3. **Subsequent clearing:** after further byte and word processing, the propagation global is explicitly cleared again.
4. **Post-call reload:** five indirect calls follow that clearing. A zero word is then stored at a returned numerical address scaled by four, plus 0x14. Only then is the propagation global read again. This read is retained across further calls.
5. **Two uses of that capture:** its low byte is written through a fresh address-global value plus 0x11. After more calls, its logically right-shifted-by-twenty-two byte is written through another fresh address-global value plus 0x11. Both values come from the same retained propagation-global capture.
6. **Still-later reload:** following further calls and a word read derived from the retained address-global value, the propagation global is read again. That fresh read, multiplied by 33,554,432, determines a destination retained across calls. A previously read word is later stored there plus 0x14.

The initial capture, post-clearing capture, and destination-forming reload are distinct reads.

#### Address global

Three visible reads have different lifetimes:

- An earlier read supplies a retained numerical value used for a zero byte write at +0x11, subsequent call operands, and a later selector read at twice that retained value plus one.
- After the propagation global’s second clearing and reload, a **fresh** address-global read supplies the destination for the retained propagation value’s low byte.
- After additional calls, another **fresh** address-global read supplies the destination for the retained propagation value shifted right by twenty-two. This address-global value is then retained across calls and used to read a word at 64 times its numerical value.

None of these reads is established to equal another. Their source storage width is not independently established merely by their conversion to numerical word values.

#### Absolute address 0x44

Three distinct 32-bit reads at absolute address 0x44 are visible:

1. After a word-derived operand is captured and byte value 8 is written at a retained base plus 0x11, the first read supplies an indirect-call operand.
2. After intervening calls, byte value 5 is written at that same retained base plus 0x11. A second read at 0x44 supplies another call operand.
3. Much later, a third read supplies a word store at eight times a dependency result plus 0x14.

A subsequent read is **not necessarily at absolute 0x44**. Its address is 0x44 plus the dependency result’s low 30 bits shifted right by twenty. That offset ranges from zero through 1,023. The read occurs after intervening calls and supplies another word store.

These reads cannot be replaced by one retained value.

### Final setup and terminal repetition

A dependency result logically shifted right by eighteen is stored in the shift-result global. Its unsigned value is at most 16,383; a further logical right shift by nineteen is zero. Nearby calls and memory accesses remain observable.

Further setup includes fresh selector reads at absolute address one, zero byte writes selected by those reads, and word stores of retained selectors, zeros, and scaled dependency results.

Immediately before the terminal loop:

- A retained selector-base value is zero.
- A dependency result shifted left by two becomes the current call operand.
- An unsigned selector is read at absolute address one.
- The low byte of that shifted operand is written at the selector plus 0x11.
- The shifted operand is also retained as the first iteration’s byte-value source.

Each iteration executes two groups of five indirect calls. The first group begins with the current operand and the retained selector shifted left by eighteen. Between the groups, address one is reread and a byte is written at the newly read selector plus 0x11.

For the first iteration, that byte is the low eight bits of the initial retained source logically shifted right by twenty-two. For every subsequent iteration, it is zero: the retained byte-value source is explicitly set to zero at each iteration’s end.

The second group includes an operand formed from an intermediate result shifted left by two. Its final result, also shifted left by two, becomes the next iteration’s current operand. The freshly read selector is retained for the next iteration’s first call.

There is no visible break, return, timeout, cancellation check, or recoverable error exit.

## Side effects

Observable effects include writes through the third argument, scaled absolute-address writes, global mutation, low-address accesses, dependency-result-directed accesses, and indefinite indirect calls.

Repeated accesses and their ordering are part of the contract even when final stored values coincide. Calls may change globals, selectors, destination contents, or ownership. Aliased stores may also affect later reads.

Atomicity, barriers, volatile semantics, concurrency visibility, reentrancy, and thread safety are documented_only. No rollback is visible. A fault or nonreturning dependency may prevent progress after an already-observed prefix of effects.

## Dependencies

The supplied opaque map establishes only F-2bb6b2a5d2b0 itself. It supplies no established opaque IDs for the indirect targets; assigning additional identities would be speculative.

For every unresolved target, the following remain documented_only:

- Identity, entry mode, and calling convention.
- Complete machine inputs and result convention.
- Memory and global effects.
- Ownership effects.
- Error and termination behavior.

Similar target-construction patterns do not prove identical dependencies. No dependency is assumed to preserve globals or release—or retain—memory.

## Acceptance examples

These are conditional static examples, not executed tests.

### Distinct seed reads

If the three seed reads yield 1, 2, and 3, the six halfword zero destinations are, in order: 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. This requires an environment permitting those reads and writes.

### Initial narrowing and repetition

With input address 0x00001234, shifting left by seven and narrowing to sixteen bits yields 0x1A00. Seven initial stores use that value.

With input halfword 0xBEEF, five initial stores write 0xBEEF. Later zero stores do not erase those earlier trace events.

### Aliasing

If the input address is zero and accesses are permitted, all eighteen initial destinations alias zero. Acceptance preserves their order, not eighteen independent objects.

### Captured versus reloaded global

If the propagation global’s post-clearing reload yields 0x004000AB, its two later byte values are 0xAB and 1, despite intervening changes to the global. Its later destination-forming reload must instead use the value available at that later read.

### Fresh address and absolute reads

If the two later address-global reads yield different destinations, the two propagation writes use those different destinations. Likewise, distinct values observed by the three absolute 0x44 reads must be forwarded or stored independently.

### Terminal values and noncompletion

If the retained initial shifted operand is 0x00800000, the first loop byte is 2; subsequent loop bytes are zero. Selector reads of 3 and 9 select destinations 0x14 and 0x1A.

Even with returning dependencies and valid accesses, successful normal return is not supported by the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, instruction semantics, incoming machine state, overflow, and address truncation.
- Reliability of recovered signedness and pointer types.
- Global widths, overlap, external mutation, and memory-map semantics.
- Endianness, permissions, alignment, and access-triggered effects.
- Dependency identities, ownership, and global preservation.
- Application intent and valid callers.
- Executable reachability and behavior of omitted material.

Supplied annotations mention omitted unreachable regions and overlapping global symbols. They are representation metadata, not independent verification.

## Evidence

A supplied recovered implementation representation was available and is the basis for the static ordering, widths, data dependencies, and control-flow claims above. Original executable inspection, dependency implementations, authoritative ABI and memory-map contracts, and runtime execution were not available.

Arithmetic examples are deductions under the stated width assumptions. Initialization or device-programming purpose remains inference.

The supplied provenance envelope is separate from author-generated behavioral evidence. Its snapshot identifier is not independently verified or reproduced here; trusted publication provenance is supplied by the publishing system.
