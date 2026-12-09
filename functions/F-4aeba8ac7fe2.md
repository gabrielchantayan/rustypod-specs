<!-- Trusted provenance: F-4aeba8ac7fe2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4aeba8ac7fe2

## Purpose

F-4aeba8ac7fe2 performs an ordered sequence of unresolved indirect invocations, transforms their results, and then performs mixed-width memory mutations through computed addresses and fixed low addresses. It finishes with an unresolved indirect transfer represented as an invocation.

No application-level purpose is established. Character-like constants do not establish formatting, serialization, or text output. Address stores do not establish allocation, object initialization, or ownership transfer.

This contract distinguishes:

- **Established static evidence:** explicitly represented operations, widths, dependencies, and access order.
- **Inferred intent:** possible interpretations that do not impose acceptance requirements.
- **`documented_only`:** unresolved behavior or details not fully specified here.

All acceptance examples are conditional static obligations. No runtime tests have been performed.

## Interface

### Explicit inputs and output

The represented interface accepts three opaque 32-bit values. Their semantic types, signedness, permitted ranges, and possible pointer interpretations are unknown.

The first indirect invocation receives these three values unchanged and in their original order. No explicit validation or direct input dereference precedes it.

The represented function returns no value. No success indicator, error status, or returned object is established.

### Implicit inputs and execution requirements

The visible arguments are insufficient to establish a callable API:

- The initial target is an incoming execution-context value plus `0xFFE`.
- Its fourth argument is another incoming 32-bit context value shifted left by five.
- Later invocations consume secondary result-channel values without established conventional signatures.
- The terminal target is unresolved.

Safe execution therefore requires additional calling-convention and execution-context information. Every reached target must support the represented transfer and result channels. Every reached memory access must be supported by the execution environment, including accesses near address zero.

These requirements are not enforced by represented checks.

### Width and arithmetic conventions

Direct data accesses use 8-, 16-, and 32-bit widths. Some invocation results are represented as 64-bit quantities with distinct low and high 32-bit halves. Computed addresses are represented through 32-bit values.

Byte and halfword stores retain the low eight and sixteen bits respectively. Byte loads used numerically are zero-extended. Explicit unsigned right shifts insert zeros.

Where this contract gives modular arithmetic examples, a 32-bit result retains its low thirty-two bits. This is a conditional machine-bit-pattern interpretation, not a resolution of all represented signed arithmetic. Signed overflow, negative left shifts, unusual signed right-shift counts, byte order, and alignment remain `documented_only`.

## Behavior

### Indirect-invocation phase

Before the first explicit data-memory store, the function performs a long straight-line sequence of indirect invocations. After the initial context-derived target, targets are predominantly derived from represented continuation locations plus `0xFFE`.

Calls with no explicit arguments are interleaved with calls having one through four represented arguments. No represented conditional branch selects or skips them.

Observable argument relationships include:

- Forwarding 32-bit results unchanged or shifted left, commonly by eight.
- Forwarding the high half of a 64-bit result unchanged or transformed separately from its low half.
- Selecting low 24-bit or low 22-bit fields before shifting.
- Extracting upper-result fields by logical shifts of full 64-bit results by 34, 36, or 44.
- Duplicating a transformed value in multiple argument positions.
- Retaining results across intervening invocations.
- Passing explicit zeros and transformations of values explicitly set to zero.

A full-result logical shift by 36, for example, yields the high half logically shifted right by four; it does not extract from the low half.

This phase is not established as side-effect-free. Unresolved dependencies may modify memory or globals, perform I/O, affect ownership, or fail to return. No preservation guarantee is inferred from the absence of direct memory operations in the caller.

### Address labels for the mutation phase

The following labels identify captured values, not validated objects:

| Label | Meaning |
|---|---|
| **Primary base** | A result-derived 32-bit value multiplied by `0x02000000`. |
| **Secondary base** | A retained low-result value shifted left by 25. |
| **Small index** | A separate result shifted left by eight, masked with `0x7FFF`, then logically shifted right by six. |
| **Small base** | Twice the small index. |
| **Final result pair** | Low and high halves of the last represented 64-bit result before direct mutation. |
| **Retained shifted value** | An earlier result shifted left by eight. |
| **Loaded base** | A later 32-bit load through a zero-extended byte-derived address. |
| **Adjusted scaled value** | Four times the loaded base, less `0x96`. |
| **Work base** | Four times the adjusted scaled value. |
| **Chain base** | A later 32-bit load through a byte-selected offset-`0x74` field. |
| **Pair base** | Twice the chain base. |
| **Publication target** | Four times the chain base. |
| **Captured global base** | A 32-bit global load taken immediately before the fixed-address `0x60` store. |

Under 32-bit bit-pattern arithmetic, the small index ranges from zero through 508 in multiples of four. The small base ranges from zero through 1016 in multiples of eight. These are low addresses, not evidence of ordinary heap objects.

### Initial stores and captured zero

The first direct effects, in order, are:

- A 32-bit secondary-base store at final-high-half offset `0x14`.
- A byte store of the final high half at secondary-base offset `9`.
- A 32-bit primary-base store at the final low half multiplied by 256, plus `0x54`.
- A second byte store at secondary-base offset `9`, now using the secondary base’s low byte.

The primary-base field at `0x14` is then cleared. A byte is captured from primary-base offset `5`; zero is stored at small-base offset `0x14`; and the captured byte is stored, zero-extended to 32 bits, at primary-base offset `0x34`.

A subsequent 32-bit load from primary-base offset `0x14` captures zero under ordinary non-concurrent memory semantics. The intervening potentially overlapping small-base store writes only zero bytes, and the primary-base `0x34` field does not overlap its `0x14` field under ordinary 32-bit address arithmetic.

The captured zero is a retained value. Later changes to the originating field do not change it. Its subsequent use as an address base makes an offset-`0x54` store target absolute address `0x54`.

The function separately repeats the zero store at small-base offset `0x14` and performs two byte stores at small-base offset `0x15`. These are distinct represented accesses.

### Low-address state and linked updates

A byte from absolute address `0x05` is captured and zero-extended as an address base. Absolute address `0x01` then receives the small base’s low byte.

The byte-derived base receives a byte store at offset `0x15`. Primary-base offset `0x11` receives the retained shifted value’s low byte. The captured-zero base receives the retained shifted value as a 32-bit offset-`0x54` store, after which primary-base offset `0x11` is cleared.

A 32-bit load from byte-derived-base offset `0x54` captures the loaded base before that field is overwritten with captured zero. Small-base offset `0x34` receives the small index.

Subsequent linked updates use primary-base and small-base offset-`0x74` fields. They include scaled stores, a self-value store through a small-base-linked address, and repeated loaded-base self-value stores at offset `0x24`.

The function then interleaves:

- Byte updates at offset `9` of a linked base.
- Multiple 32-bit writes to small-base offset `0x14`.
- A 32-bit store of twice the loaded base at absolute address `0x54`.
- Repeated small-base offset-`0x15` byte writes.
- A byte store at absolute address `0x15`.

Further accesses use two, four, and eight times the loaded base, with fields at `4`, `5`, `9`, `0x0D`, `0x14`, `0x15`, `0x34`, `0x44`, `0x54`, `0x64`, and `0x74`. Byte loads select further offset-`0x74` fields; 32-bit field loads supply further bases.

These operations are alias-sensitive. In particular, repeated byte loads from an offset-`5` field need not return the same value after intervening computed writes. The chain base is obtained from the later byte-selected offset-`0x74` load. The pair base is twice that captured chain base.

### Mixed-width layout obligations

No declared structure or object boundary is established. Offsets below identify observed access widths across different bases, not one common object layout.

| Offset | Observed widths and relevant direction |
|---|---|
| `1`, `8`, `9`, `0x0D`, `0x11`, `0x15`, `0x19` | 8-bit accesses |
| `5` | 8-bit reads |
| `4` | Both 8-bit and 32-bit reads |
| `0x10` | Both 8-bit and 32-bit stores |
| `0x14`, `0x20`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, `0x74` | 32-bit accesses |
| Separately scaled destinations | 8-, 16-, or 32-bit stores, as specified below |

The offset-`4` byte read and offset-`4` 32-bit reads must not be conflated. Likewise, the final phase’s offset-`0x10` byte store and later 32-bit store are distinct accesses.

Byte fields may overlap wider fields. A 32-bit offset-`0x10` store covers the byte previously written at `0x10` and the byte at `0x11`. A 32-bit offset-`0x14` store covers offset `0x15`. The resulting bytes depend on byte order and actual aliasing.

### Constants and repeated publication

The chain-derived destinations receive `0x3A` using three different widths, in this order:

- An 8-bit store at four times the chain base.
- A 16-bit store at eight times the chain base.
- A 32-bit store at publication-target offset `0x20`.

Work-base offset `0x20` then receives four distinct 32-bit stores: `0x20`, `0x2F`, a zero-extended byte loaded from work-base offset `4`, and `0x20` again. That byte load occurs after the `0x2F` store and therefore observes memory at that point, not entry-state memory.

**The global 32-bit base is loaded next, before the 32-bit store of `0x20` at absolute address `0x60`.** Subsequent publication uses that captured global base. If the `0x60` store overlaps the global’s storage, it may change the stored global without changing the captured base.

Each publication group performs four ordered stores:

1. The publication target is stored as 32 bits at a scaled destination plus `0x54`.
2. The work base’s low byte is stored at captured-global-base offset `0x19`.
3. The captured global base’s low byte is stored at work-base offset `0x11`.
4. The group’s scaled destination base is stored as 32 bits at captured-global-base offset `0x34`.

The initial group uses eight times the loaded base. Later groups use eight times the adjusted scaled value.

These are explicitly repeated groups, not an established loop. Exact multiplicity is `documented_only` in this contract. Neither repeated stores nor the initial group’s different destination may be collapsed when access count or intermediate state is observable.

### Final-phase captures and fixed-address mutation

Immediately after publication, the following relative order is established:

- A **32-bit read at absolute address `0xA9`** captures a fixed-address value.
- A 32-bit read at **publication-target offset `0x74`** captures another field.
- A **byte store at absolute address `0x3A`** follows.
- A 32-bit read at **pair-base offset `0x14`** captures a field for later restoration and terminal forwarding.
- A 32-bit read at **work-base offset `4`** captures another field.

The `0x3A` byte is the low eight bits of **eight times the adjusted scaled value plus `0x30`**. It is not necessarily the constant `0x3A`, and it is not a copy of the value read at `0xA9`.

The fixed-address write precedes both later field captures. If it overlaps either field, those reads consume the modified bytes. Conversely, it does not retroactively change either of the two values captured before it.

### Final-phase mutations and fresh `0x67` reads

The next mutations write the work base’s low byte at pair-base offset `0x0D`, `0x6C` at work-base offset `8`, and the captured global base’s low byte at work-base offsets `0x0D` and `9`. Pair-base offset `0x54` receives the pair base itself.

Absolute address `0x67` then receives the low byte of the captured `0xA9` value. A 32-bit load from pair-base offset `0x44` occurs before the byte read from `0x67` used for the store to absolute address `0x21`.

The captured offset-`0x44` value supplies an offset-`0x10` byte store at the work base and an offset-`0x54` 32-bit store at the captured global base. Its signed right-shift result is stored as one byte at pair-base offset `1`; the shift count is the work base’s low eight bits. Counts outside the ordinary 32-bit range remain unresolved.

Captured-global-base offset `0x54` is subsequently overwritten with the work base. A work-base offset-`0x40` load supplies the later 32-bit store at work-base offset `0x10`. Between that load and store, the captured work-base offset-`4` field is written at captured-global-base offset `0x74`.

After a further captured-global-base offset-`0x44` store, **absolute address `0x67` is read again** for a byte store at work-base offset `9`. This is a fresh read, not reuse of the byte previously copied to `0x21`.

Pair-base offset `9` and work-base offset `0x44` are then written, and work-base offset `0x54` is read to capture another base. **Absolute address `0x67` is read a third time** for another work-base offset-`9` byte store.

Intervening computed writes may overlap `0x67`. Consequently, neither later read is established to return the original stored byte or the byte copied to `0x21`.

### Restoration and terminal transfer

The previously captured publication-target offset-`0x74` value supplies byte updates at the newly loaded base’s offset `0x0D` and pair-base offset `0x11`. Pair-base offset `0x54` is restored from the earlier captured offset-`0x14` value.

A fresh 32-bit work-base offset-`0x14` load supplies a later byte store. Work-base offsets `9` and `0x44` receive the newly loaded base.

A 32-bit pair-base offset-`4` read supplies a further base. The function stores 16-bit `0x65` at twice that base, then loads its offset-`0x64` field. It writes a byte at the preceding loaded base’s offset `0x11` and stores 32-bit `100` at that base’s offset `0x54`.

A further offset-`0x74` field is captured, followed by a pair-base offset-`0x64` load. After a pair-base offset-`9` byte update, the latter loaded base receives the earlier offset-`0x64` value at offset `0x54`. The final direct store writes the latter base as 32 bits at twice the earlier offset-`0x64` value.

The terminal transfer receives four represented arguments: `0x72`, that earlier offset-`0x64` value, the captured pair-base offset-`0x14` field, and the later captured offset-`0x74` field.

If the transfer returns normally, the represented function returns without a value.

## Side effects

Established direct effects are ordered 8-, 16-, and 32-bit memory accesses, including fixed low addresses, scaled addresses, overlapping fields, repeated publication, and restoration from captured values.

No direct allocation, release, reference-count operation, lock, bounds check, null check, rollback, or error conversion is established. Unknown dependencies may have such effects, but their contracts are unavailable.

Storing an address does not establish ownership acquisition, transfer, or release. Neither lifetime extension nor memory preservation is guaranteed.

Atomicity, reentrancy, and thread safety are not established. Inaccessible memory or an invalid target may prevent completion after earlier effects. Repeated accesses may matter for memory-mapped I/O, but platform-level ordering guarantees are unresolved.

## Dependencies

Only F-4aeba8ac7fe2 has a supplied opaque function identity. No dependency IDs are provided for the indirect targets; none are invented here.

Dependency identity and contracts remain `documented_only`, including:

- Calling conventions and implicit context.
- Argument and secondary result channels.
- Global and memory modification.
- Ownership and lifetime effects.
- Exceptional or non-returning behavior.
- Whether the terminal transfer is an ordinary returning invocation.

Similar argument transformations do not establish identical targets or APIs.

## Acceptance examples

These examples assume execution reaches the stated phase and all required accesses succeed.

### Input forwarding and truncation

Inputs `0xFFFFFFFF`, zero, and `0x12345678` reach the first invocation unchanged and in that order. No established validation rejects the first pattern.

Under 32-bit arithmetic, shifting `0x12345678` left by eight yields `0x34567800`, not a wider untruncated result.

### Upper-result extraction and bounded base

A full 64-bit logical shift by 36 with high half `0xF0000000` yields `0x0F000000`, independently of the low half.

An all-ones result in the small-index calculation produces index 508 and base 1016.

### Captured global survives storage mutation

If the `0x60` store overlaps the global’s storage, publication still uses the global base captured before that store. Reloading the changed global instead would alter the represented behavior.

### Ordered fixed-address effects

If the adjusted scaled value is `0x25`, the final-phase `0x3A` byte is `0x58`, from truncating eight times `0x25` plus `0x30`.

The `0xA9` read and publication-target offset-`0x74` read precede this store. Pair-base offset-`0x14` and work-base offset-`4` reads follow it and must reflect any actual overlap.

### Fresh reads, not retained copies

Suppose the byte copied from `0x67` to `0x21` is `0x12`, but an intervening computed write changes `0x67` to `0xAB`. The next work-base offset-`9` store sourced from `0x67` must use the fresh `0xAB` read, not retained `0x12`. The third read is independently subject to subsequent changes.

### Mixed-width overwrite

Without other aliasing, the work-base offset-`0x10` byte store changes one byte. The later 32-bit store changes four bytes, including that byte and offset `0x11`. A final-value-only observation cannot prove both accesses occurred.

### Partial failure

An inaccessible destination does not require graceful failure, rollback, or a returned error. Earlier invocations and stores may already have taken effect.

## Uncertainties

The following remain `documented_only`:

- Application purpose and semantic input types.
- Complete calling convention and implicit state.
- Indirect dependency identities and effects.
- Exact repeated-publication multiplicity in this contract.
- Byte order, alignment, address accessibility, and object boundaries.
- Signed overflow and unusual signed-shift behavior.
- Concurrency and memory-mapped-I/O semantics.
- Ownership and lifetimes.
- Terminal transfer mechanics and return behavior.

The significance of the unusual low-address accesses is unresolved. Character-like constants suggest possible text-related intent, but no text-output contract follows.

## Evidence

This contract derives from the embedded static representation, not from the prior draft or reviewer assertions as authorities.

The represented access sequence establishes the global load before the `0x60` store; the final `0xA9` read, computed `0x74` read, `0x3A` byte store, and subsequent field captures; three separate final-phase reads of `0x67`; and mixed-width accesses at offsets `4` and `0x10`.

Widths, constants, masks, captured-value relationships, and represented order provide static evidence. They do not resolve dependency semantics or platform execution rules.

No external implementation inspection, dependency resolution, runtime execution, or testing has been performed. No provenance hash is asserted.
