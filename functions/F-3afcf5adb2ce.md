<!-- Trusted provenance: F-3afcf5adb2ce; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3afcf5adb2ce

## Purpose

F-3afcf5adb2ce performs an ordered sequence of indirect calls and mixed-width memory accesses, then enters an unconditional dispatch-and-write cycle with no visible exit.

Its established behavior is an execution trace that changes memory and invokes unresolved dependencies, rather than a conventional argument-to-result transformation. Observable operations include 8-bit, 16-bit, and 32-bit accesses; repeated observations of shared storage; and calls whose results determine later values and addresses.

**Inferred intent:** The finite prefix may represent initialization before persistent processing. No particular device, scheduler, graphics, reset, or exception-handling role is established.

This contract describes static evidence in the supplied representation. It does not establish that every operation is executable on a particular platform.

## Interface

### Explicit arguments

| Position | Represented width and interpretation | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Pointer represented through 32-bit address arithmetic, nominally addressing a signed 16-bit element | Used numerically to generate addresses and values; also receives a direct 16-bit write. |
| Fourth | 16-bit opaque value | Supplies repeated opening halfword stores. |

The third argument is not established to designate an array, buffer, or allocated object. Multiplying its numerical address by 64 or 128 is not equivalent to accessing nearby elements.

The lack of explicit uses of the first two arguments does not establish whether their incoming register contents matter under the unresolved calling convention.

### Additional inputs

Execution also depends on state outside those four arguments:

- An incoming control-address value selecting the first indirect call target.
- An incoming 32-bit register value used after a left shift by four.
- An incoming signed 16-bit register value used in early halfword stores.
- Shared storage, including three successive observations of one 32-bit location immediately after the opening halfword updates.
- Ordinary call results and additional register outputs.
- Memory read through calculated addresses.

The four arguments therefore do not independently determine execution.

### Outputs and completion

There is no explicit returned value and no visible normal return path. If the finite prefix completes, all terminal-cycle accesses succeed, and every terminal-cycle dependency returns, execution continues cycling indefinitely.

A fault, nonreturning dependency, or external interruption may prevent that continuation. None constitutes a represented application-level return or structured error result.

### Preconditions

No argument validation is visible. Progress requires each reached call target to be executable and every reached memory access to be permitted at its calculated address and width.

Alignment, address mapping, and calling-convention requirements are platform-dependent. Some destinations are explicitly zero; a conventional non-null pointer precondition would neither describe nor validate the complete trace.

Ownership, object extent, and resource lifetime are not established by pointer-shaped inputs or results.

## Behavior

### Widths, arithmetic, and access ordering

For the relationships below:

- \(P\) denotes the third argument’s numerical address.
- \(V\) denotes the fourth argument’s 16-bit bit pattern.
- \(S\) denotes the additional incoming signed 16-bit value.
- “Low byte” and “low halfword” mean the least-significant 8 and 16 bits, respectively.
- A represented 64-bit result has separately consumed lower and upper 32-bit words.

Addresses and integer intermediates are represented at 32 bits. Explicit unsigned arithmetic discards high bits modulo \(2^{32}\); unsigned right shifts are logical. Narrow stores discard bits above their access width.

Some address calculations instead use represented signed multiplication or signed left shifts. Their exact behavior on overflow or invalid signed shifts is **documented_only**. Modular interpretations of those calculations are conditional, not an assertion that all represented signed expressions have validated machine semantics.

Multi-byte accesses have established widths and numerical values, but byte order is unknown.

Ordering stated between separate accesses and calls is significant. Repeated reads and repeated writes must not be collapsed merely because they name the same storage. Evaluation order among multiple reads within a single expression is not independently established unless the representation separates them.

### Opening call sequence

Four indirect calls precede the first direct write:

1. The first receives \(P\) shifted left by one and the additional incoming 32-bit value shifted left by four. Its target depends on incoming control-address state.
2. The second has no represented explicit arguments.
3. The third receives two copies of \(P\) shifted left by one.
4. The fourth has no represented explicit arguments.

A call without represented arguments does not imply zero-valued argument registers. These calls have unresolved effects and are not assumed to preserve shared storage or pointed-to objects.

### Opening halfword writes

After those calls, 18 ordered 16-bit writes occur without intervening visible calls:

| Group | Ordered destinations | Values |
|---|---|---|
| Initial pair | \(2P\), then \(P\) | \(V\), then low halfword of \(S\) shifted left by five |
| Next pair | \(128P\), then \(64P\) | \(V\), then low halfword of \(S\) shifted left by five |
| Three further pairs | \(128P\), then \(64P\), each time | \(V\), then low halfword of \(P\) shifted left by seven |
| Four final pairs | \(128P\), then \(64P\), each time | Zero, then low halfword of \(P\) shifted left by seven |

These are numerical address relationships, not element offsets. If destinations coincide, their access order remains part of the trace. In particular, \(P=0\) makes all these destinations zero under the represented address model; it does not remove any access or establish its validity.

### Three shared-state observations followed by six stores

Immediately after the 18 opening writes, the same shared 32-bit location is read **three times**, in order, before any of the following six stores:

- The **first observation** supplies a retained value for the final four stores.
- The **second observation** supplies the address-generating value scaled by 32.
- The **third observation** supplies the address-generating value scaled by 64.

All six stores are 16-bit zero writes, ordered as follows:

| Store | Destination |
|---|---|
| 1 | Third observation multiplied by \(64\) |
| 2 | Second observation multiplied by \(32\) |
| 3 | First observation multiplied by \(2^{20}\) |
| 4 | First observation multiplied by \(2^{19}\) |
| 5 | First observation multiplied by \(2^{20}\) |
| 6 | First observation multiplied by \(2^{19}\) |

There are no visible intervening calls in this read-and-store group. Nevertheless, the representation establishes three observations, not one captured read reused throughout. Equality of the observed values requires assumptions about the storage and its read semantics that are not supplied.

The first observation is retained for stores 3–6. A change to the shared location after that observation does not itself replace the retained value. Conversely, the second and third observations must not be substituted with the first merely because the location is the same.

### Shared clearing and call-result propagation

The next stages repeatedly clear another shared location, with indirect calls between clears.

The first call sequence after an explicit clear contains a four-zero-argument call, a call without represented arguments, a two-zero-argument call, and another call without represented arguments.

Later sequences propagate 32-bit results, shifted results, and both words of represented 64-bit results into subsequent calls. Some calls receive explicit zeroes alongside propagated values.

The upper word of a represented 64-bit result is significant. It supplies subsequent arguments and address-generating values, including values shifted left by 16. It is not merely unused extension data.

Each shared clear is a write at its own position in the trace. A later read after calls is not guaranteed to return zero.

### Calculated halfword-update phase

A substantial middle phase alternates indirect calls with halfword writes. Several calculated bases derive from an upper result word shifted left by 16.

Recurring accesses include:

- A halfword store at twice a calculated base.
- A halfword store at that base plus its low 24 bits logically shifted right by 14.
- Another store at twice the base.
- A store at the base itself.

Values include explicit zeroes and narrowed shifted quantities. In some groups, a dependency is called before a store at a returned offset plus 256 times a retained base; a store at the scaled base follows. Calls separate these groups and remain observable boundaries.

One stored value is formed by masking a 32-bit value to its low 30 bits, logically shifting right by 20, shifting left by 15, and narrowing to 16 bits. The halfword result cannot retain the full pre-narrowing expression.

Under a 32-bit modular interpretation, a base formed by shifting left by 16 has zero low 16 bits. Further left shifts by eight or ten still have zero low 16 bits. Multiplication by 256 can wrap, and distinct address expressions can alias. These arithmetic consequences do not establish that any destination is mapped or writable.

Later, a smaller address is derived by masking a prior base to 24 bits and shifting right by eight. Further halfword writes use that address and the earlier base. Four ordered zero stores then use an upper portion of the earlier base scaled alternately by \(2^{23}\) and \(2^{22}\).

### Explicit zero-address writes and returned destinations

A subsequent section assigns zero to retained address-generating values and issues several calls with zero-valued visible arguments. The retained values remain zero in the supplied representation.

The following group contains twelve 16-bit zero writes whose destinations therefore evaluate to zero. These are actual memory writes, not merely null arguments passed to dependencies. No visible guard or recovery surrounds them.

Further calls produce a pointer-shaped result used for zero writes at twice its numerical address and at that address. Additional register outputs provide later destinations. Several destination pairs are written twice. Neither ordinary return values nor secondary outputs establish allocation, ownership, or object bounds.

### Byte-selected destinations and word fields

A long later phase repeatedly uses an unsigned byte as an address selector:

- A byte is read from a calculated source address.
- Its value is zero-extended.
- A byte is written at that value plus 17.

Every destination selected this way lies between numerical addresses 17 and 272 inclusive. The calculated source address may be much larger; it is not itself the selected destination.

Payloads include:

- Low bytes of calculated 32-bit values.
- Low bytes of 32-bit memory loads.
- Zero.
- Values obtained by logical right shift by 22 and subsequent byte narrowing.
- Narrowed masked fields.

The representation also writes bytes directly at offsets 1, 17, and 28 of calculated bases. Those accesses are distinct from selector-based writes.

Numerous 32-bit reads and writes use offset 20 from a calculated or returned base. Base scaling varies, including factors of four and 16. The common offset does not establish a shared record type, size, or semantic field.

Calls often intervene between a payload write and an apparent clear. A selector read after such calls is a new observation and may select a different destination. A later zero write is therefore not necessarily a clear of the byte written earlier.

### Later retained state and record accesses

Later stages continue combining word-field accesses, selector reads, and shared-state observations.

Established details include:

- Reads from a shared 32-bit location at numerical address 68, including reads used as call arguments and as a stored value.
- A byte write of eight at a retained base plus 17, followed by calls, then a byte write of five at the same retained base plus 17.
- Word reads at offsets zero and four of calculated word-based records.
- Formation of a record address at offset 12 for call arguments.
- A direct byte store at a calculated base plus 28.
- Reads of shared storage previously assigned zero, after intervening calls.

The record accesses establish neither a complete layout nor ownership.

A call-derived unsigned 32-bit value is logically shifted right by 18 and stored in another shared location. The retained shifted value is at most 16,383, so a later logical right shift of that retained value by 19 is zero. Unknown dependency effects on shared storage do not change that arithmetic consequence for the retained value.

### Final nonterminating cycle

Before the final cycle, an address-generating value is retained as zero. The function reads an unsigned selector byte from address one and writes the low byte of a call-derived value shifted left by two at the selector plus 17.

Every cycle iteration contains two ordered groups of five indirect calls.

The first group’s initial call receives the current shifted call result and the retained selector shifted left by 18. Between the groups, the function rereads the selector byte from address one and writes a byte at the newly selected address plus 17.

For the first iteration, that inter-group payload is the low byte of the initially retained shifted value logically shifted right by 22. At the end of the iteration, the retained extraction payload becomes zero. Every subsequent iteration therefore writes zero at this position.

The second call group supplies a result whose low 32-bit value, shifted left by two, becomes input to the next iteration. The selector obtained between groups is retained for the next iteration’s initial call.

The selector-read address remains one; the selected write address need not remain constant. There is no termination test or visible return.

## Side effects

Direct effects are ordered memory reads, memory writes, shared-state updates, and indirect calls.

In particular, the three reads following the opening halfword writes are separate observations. Their count and order remain relevant even if they happen to return equal values. Whether the storage has read side effects, asynchronous writers, or ordinary stable-memory behavior is **documented_only**.

No explicit allocation, release, ownership transfer, locking, rollback, or structured error reporting is visible. Dependencies may nevertheless perform such operations; their behavior is unknown.

Atomicity, reentrancy, and thread safety are not established. A fault or nonreturning dependency may leave a completed prefix of the trace. Repeated writes, including repeated zeroes and writes to aliased destinations, must not be discarded on an unsupported ordinary-memory assumption.

## Dependencies

The supplied mapping identifies F-3afcf5adb2ce but supplies no distinct opaque function IDs for its indirect targets. Their identities remain unresolved; they are not assigned invented IDs or interpreted as recursive calls.

Observed interfaces include:

- Calls with no represented explicit arguments.
- Calls with one through four visible arguments.
- 32-bit results.
- Represented 64-bit results with separately consumed words.
- Additional register outputs subsequently used as values or destinations.

Similar target calculations do not establish identical dependencies. Calling conventions, register persistence, secondary-output guarantees, global preservation, ownership, and resource effects are **documented_only**.

## Acceptance examples

These examples are conditional consequences of static evidence, not executed tests.

1. **Opening order.** If the opening calls return and accesses succeed, the first direct write stores \(V\) as 16 bits at \(2P\). The next stores the narrowed shifted incoming signed value at \(P\).

2. **Three differing observations.** If the shared location’s first, second, and third reads return 1, 2, and 3, the next six halfword-zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. These products do not require overflowing signed multiplication.

3. **Read order before writes.** In that same group, all three shared reads precede the first of the six stores. Interleaving a store after each read would change the established trace.

4. **Equal observations do not erase reads.** If all three reads return 1, the store destinations are 64, 32, 1,048,576, 524,288, 1,048,576, and 524,288. That equality alone does not justify performing only one read.

5. **Retained first observation.** If the first observation is 1 and later observations differ, stores 3–6 still use the retained first value. Replacing it with the last observation is not equivalent.

6. **Narrowing and aliasing.** A halfword store retains only the low 16 bits of its payload. Coincident destinations do not authorize wider stores, reordered accesses, or removal of repeated accesses.

7. **Unsigned selector.** A selector byte of 255 chooses destination 272. Signed-byte interpretation would violate the established selection rule.

8. **Mutation across calls.** If two selector reads separated by calls return seven and nine, their destinations are 24 and 26. The later zero write need not target the earlier payload.

9. **Shared-state mutation.** If a dependency changes previously cleared shared storage, a later read observes its then-current contents rather than a substituted zero.

10. **Terminal transition.** The first terminal inter-group byte write may be nonzero. Later writes at that position carry zero, although selector-dependent destinations may vary.

11. **Completion and failure.** Successful terminal operations imply continued cycling, not a fixed iteration count. An earlier fault does not require subsequent accesses or terminal-cycle entry.

## Uncertainties

The following remain **documented_only**:

- Actual executable function boundary, argument types, and complete calling convention.
- Exact machine behavior of represented signed overflowing arithmetic and signed shifts.
- Memory map, alignment rules, byte order, and validity of low or zero addresses.
- Width and overlap relationships of some symbolically represented shared locations.
- Storage semantics explaining whether successive reads can differ or have side effects.
- All unresolved dependency identities, effects, secondary outputs, and ownership behavior.
- Evaluation order of reads not separately sequenced by the representation.
- The significance of regions reported as omitted or unreachable.
- Whether real execution reaches the final cycle.

No application-level success condition, error code, subsystem meaning, or resource-lifetime policy is established.

## Evidence

**Established static evidence:** Four explicit arguments; additional entry-state dependencies; ordered mixed-width accesses; three reads of the same shared 32-bit location before six ordered halfword-zero stores; extensive indirect calls; consumption of both words of represented 64-bit results; shared-state updates; narrowing and bit extraction; explicit zero-address writes; and an unconditional terminal cycle.

**Inferred intent:** Initialization followed by persistent processing is plausible but is not required by this contract.

**Unknown:** Executability, complete dependency behavior, memory-map meaning, ownership, and runtime outcomes.

No runtime tests have been performed. Acceptance examples describe conditional static behavior, not observed execution.
