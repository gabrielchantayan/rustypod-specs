<!-- Trusted provenance: F-cc65d95ec4fc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cc65d95ec4fc

## Purpose

F-cc65d95ec4fc performs an ordered sequence of indirect calls and computed memory accesses, then enters an unconditional call-and-write loop.

**Established static evidence:** the supplied representation has no normal return, explicit result, handled error, or exit from its final loop. Observable effects include repeated halfword stores, word stores, byte reads that select later write destinations, independent global reads, and values captured across call boundaries.

**Inferred intent:** the clearing sequences suggest initialization followed by persistent processing. No particular device, object model, or application purpose is established.

This contract describes static evidence only. Unknown dependency behavior, incomplete incoming machine state, uncertain arithmetic semantics, and possible storage overlaps remain explicit limitations.

## Interface

### Explicit inputs

| Input | Displayed representation | Established use |
|---|---|---|
| First argument | 32-bit opaque quantity | No visible use. |
| Second argument | 32-bit opaque quantity | No visible use. |
| Third argument | Pointer to a signed 16-bit quantity; numerically treated as a 32-bit address | Supplies store destinations and numeric address components. |
| Fourth argument | 16-bit opaque quantity | Supplies repeated opening-store values. |

Let **P** denote the third argument’s numeric address. This is specification notation. Multiplying P by 64 means scaling the numeric address, not advancing by 64 elements.

### Additional incoming state

Execution also consumes:

- Incoming control state used to construct the first indirect target.
- An incoming 32-bit quantity shifted left by four for the first call.
- An incoming signed 16-bit quantity shifted left by five for early stores.

Later accesses consume secondary machine-result state from calls, including values used as halfword pointers and address components.

The complete calling convention and the initialization and preservation rules for this state are **documented_only**. A displayed argumentless call does not establish that its actual target consumes no incoming machine state.

### Outputs and progression requirements

There is no explicit return value. Outputs are memory changes and dependency interactions.

Progress requires executable call targets, readable and writable computed destinations, acceptable alignment, meaningful implicit state, and dependencies that return when subsequent behavior is required. There are no visible null, bounds, or address-validity checks.

If the final loop is reached and its calls and accesses continue completing, execution continues indefinitely. Faults and nonreturning dependencies are not handled by a visible recovery path.

## Behavior

### Widths, arithmetic, and layout

Direct accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Some call results are represented as paired low and high 32-bit components within a 64-bit quantity.

Narrow stores retain the low 8 or 16 bits. Byte selectors are read unsigned before address formation. Word offsets described below are byte offsets: a word at offset 20 occupies four bytes beginning there.

Many address calculations involve 32-bit products and left shifts. Unsigned logical right shifts are identifiable where stated. Exact semantics for signed overflow, negative left operands, and overflowing signed shifts are **documented_only**. Numerical examples involving wraparound are conditional on 32-bit bit-vector arithmetic; they do not prescribe portable signed-language behavior.

Offsets 1, 4, 17, 20, 28, and 68 occur in computed accesses. They do not establish one coherent structure, allocation size, or array stride.

### Opening calls and halfword stores

Four indirect calls precede the first direct store:

1. A call receiving twice P and the incoming 32-bit quantity shifted left by four.
2. A call with no displayed arguments.
3. A call receiving twice P in both displayed argument positions.
4. A call with no displayed arguments.

The first target depends on incoming control state. Subsequent targets are formed from fixed numeric locations and displacements whose identities are unresolved.

After all four calls complete, 18 halfword stores occur without an intervening displayed call:

| Portion | Ordered destinations | Values |
|---|---|---|
| First pair | Twice P, then P | Fourth argument; incoming signed halfword shifted left by five |
| Second pair | 128 times P, then 64 times P | Same two values |
| Next three pairs | 128 times P, then 64 times P | Fourth argument; low 16 bits of P shifted left by seven |
| Last four pairs | 128 times P, then 64 times P | Zero; low 16 bits of P shifted left by seven |

Repeated stores remain separate events. If destinations alias, later stores act on storage already affected by earlier stores.

### Global-derived six-store clearing

The address-producing global used immediately afterward is read **three separate times**, in this order:

- The first read captures the value used for all four large-scaled destinations.
- The second read determines a destination at 32 times that independently observed value.
- The third read determines a destination at 64 times that independently observed value.

The six halfword-zero stores then occur in this order:

| Store | Destination |
|---|---|
| 1 | 64 times the third observed value |
| 2 | 32 times the second observed value |
| 3 | 1,048,576 times the first captured value |
| 4 | 524,288 times that first captured value |
| 5 | Same destination as store 3 |
| 6 | Same destination as store 4 |

There is no displayed call between these reads or stores. Nevertheless, the representation does not replace the three reads with one snapshot. In particular, the first two store destinations do not derive from the captured value used by the final four stores.

### Ordered reset-state clears and halfword processing

The displayed global `_Reset` has five explicit zero assignments, ordered as follows:

1. Immediately after the six-store clearing.
2. After the following four-call chain, before another chain beginning with four zero arguments.
3. After that next eight-call chain.
4. After the extensive call-derived halfword-processing region.
5. After the later literal-zero-address halfword burst.

No explicit read of `_Reset` appears. Its name does not establish reset semantics, and its physical storage width is not independently supplied.

Between the third and fourth clears, indirect chains consume low and high result components, shifted results, zero arguments, and earlier captured values. Interleaved halfword stores use doubled addresses, scaled addresses, and an adjusted destination equal to an address plus its low 24 bits shifted right by 14.

Several address components are formed by shifting a 32-bit result left by 16. Under bit-vector arithmetic their low 16 bits are zero. Some subsequent halfword stores therefore write zero despite being expressed through further shifts. Other stores depend on truncated call results or extracted bits and cannot all be classified as unconditional zero stores.

After the fourth `_Reset` clear, call chains use quantities explicitly initialized to zero. The ensuing burst contains **12 halfword-zero stores**, all with destinations collapsing to numeric address zero in the displayed behavior. The fifth `_Reset` clear follows this burst.

Later halfword clearing uses an explicit call-derived address, then several secondary result addresses. Some doubled-address/base-address pairs are repeated. None of these addresses is established as allocated storage.

### Byte-selected processing

The next broad region changes to word and byte operations. An early word-zero store targets four times a call result plus 20. A later unsigned-byte read from address 1 selects a byte destination at the selector’s numeric value plus 17.

Subsequent sequences alternate payload-byte assignments, call chains, new selector reads, and clearing writes. Payloads include truncated call results and low bytes of loaded words. Selector sources include scaled call results, retained intermediate addresses, high components of paired results, earlier selector values, and globals.

When an unsigned byte alone selects the destination, that destination lies numerically between 17 and 272 inclusive. This range does not apply to destinations derived directly from globals or full-width word values.

An expression repeated after calls denotes a new read where the representation shows one. It is not automatically a cached selector. Calls and aliased writes may alter either the selector source or its contents.

Later word processing writes at scaled destinations plus 20, loads words for subsequent address formation, and writes bytes at offsets 1 and 17. A byte assignment at a scaled call-derived address plus 28 also occurs. Access widths and arithmetic relationships are established; object boundaries are not.

### Ordered accesses to `_NotUsed` and `Reset_1`

These globals require snapshot-versus-reread distinctions. Their names do not establish meaning or independence from other storage.

**First explicit `_NotUsed` clear.** After the final secondary-result halfword-clearing group, `_NotUsed` receives zero. The assigned expression is derived from a quantity already set to zero. This is the first of two explicit clears.

**First `Reset_1` read.** During the long byte-processing region, a separate read of `Reset_1`, converted to a 32-bit unsigned address component, determines a byte-zero destination at that value plus 17. The captured value is subsequently passed to calls, including in shifted form. After intervening calls, an unsigned byte is read at twice that captured value plus 1; that byte selects another zero-store destination at selector plus 17. This latter read is not a reread of `Reset_1`.

**First `_NotUsed` read.** Later, after a call-derived word store, `_NotUsed` is independently read and captured. Seven indirect calls follow before a word store writes that captured value shifted left by five at four times a newly obtained call result plus 20. No `_NotUsed` reread supplies that stored value.

**Second explicit `_NotUsed` clear.** Considerably later, following another byte-processing sequence, `_NotUsed` is explicitly assigned zero again. Five calls then occur, followed by a word-zero store at four times a call result plus 20.

**Second `_NotUsed` read.** Only after those calls and that store is `_NotUsed` read again. Its captured value is retained for later byte payloads and call arguments. It is not guaranteed to be zero.

**Second `Reset_1` read.** After a further five-call chain, `Reset_1` is independently read to choose a direct byte destination at its numeric value plus 17. That destination receives the low byte of the second captured `_NotUsed` value.

**Third `Reset_1` read.** Nine further calls precede another independent `Reset_1` read. This new captured address component supplies a byte destination at captured value plus 17, receiving the low byte of the second `_NotUsed` snapshot shifted right logically by 22.

After five more calls, a word is loaded at **64 times this third captured `Reset_1` value**. The address calculation does not reread `Reset_1`. The loaded word is then stored at four times its own numeric value plus 20.

**Third `_NotUsed` read.** After that word store, `_NotUsed` is independently read again. Its value multiplied by 33,554,432 supplies a retained destination base. Five calls intervene before the previously loaded word is stored at that retained base plus 20.

Thus the displayed accesses comprise two explicit `_NotUsed` clears, three independent `_NotUsed` reads, and three independent `Reset_1` reads. Dependency effects and possible overlaps prevent equating their observed values.

### Fixed address 68 and the assignments of 8 and 5

A retained full-width address supplies a direct byte destination at offset 17. This is not an unsigned-byte-selected destination.

Before the first assignment there is a word load through that retained address; its value shifted left by ten supplies a call argument. The ordered interactions then include:

1. Assign byte value 8 at retained address plus 17.
2. Independently read the 32-bit quantity at fixed numeric address 68 for the following call’s argument.
3. Execute that call and four further calls.
4. Assign byte value 5 at the same retained address plus 17.
5. Independently reread the quantity at fixed address 68 for the next call’s argument.
6. Execute that call and the subsequent chain.

The two fixed-address reads cannot be merged across the intervening calls.

Much later, a **third independent read at fixed address 68** supplies the value of a word store at eight times a then-current call result plus 20.

Five calls follow. A subsequent word store receives a word loaded from a **computed address plus 68**, not necessarily fixed address 68. Its computed component is obtained from the earlier call result by retaining the low 30 bits and shifting right logically by 20. Under 32-bit arithmetic that component ranges from 0 to 1,023. It is retained across those calls.

Even when the component is zero, the later load remains a separate access after the calls.

### Final state and persistent cycle

Near the end, an unsigned call result shifted right logically by 18 is stored in `_SupervisorCall`. Its numeric value is therefore between 0 and 16,383. Calls afterward may modify that global.

Further byte clearing includes independent selector reads at address 1. A retained selector later supplies a word-store value through a secondary-result-derived destination. Additional word stores propagate zero and scaled call results.

Immediately before the final loop:

- A call-derived 32-bit quantity shifted left by two supplies the initial payload.
- An unsigned byte is read at address 1.
- The low payload byte is stored at selector plus 17.

Each loop cycle then performs:

- Five indirect calls, the first receiving the current payload and the retained selector shifted left by 18.
- A fresh unsigned-byte read at address 1.
- A byte store at that new selector plus 17.
- Five more indirect calls, the first receiving the first group’s final result shifted left by two.
- Replacement of the next cycle’s payload by the second group’s final result shifted left by two.

The first in-loop byte payload is the initial payload shifted right logically by 22, truncated to eight bits. Every later in-loop byte payload is zero. Both five-call groups nevertheless continue: their results affect later call arguments.

The selector retained into the next cycle is the one read between the two groups. There is no additional selector read immediately before the next cycle’s first call. No loop-exit condition appears.

## Side effects

Direct effects include byte, halfword, and word writes; repeated writes; global assignments; and reads whose results determine later destinations or payloads.

Displayed sequencing across calls must be preserved. It does not establish volatile semantics, processor barriers, atomicity, or ordering against concurrent execution. Within a single expression containing independent reads, exact internal evaluation order is not supplied.

Global storage may overlap. A direct or indirect write may therefore affect storage later accessed under another global designation.

No direct allocation, release, reference-count operation, or explicit ownership transfer is established. Passing an address does not establish whether a dependency observes, mutates, retains, or releases storage. Call-derived addresses are not necessarily newly allocated or caller-owned.

There is no transaction, rollback, diagnostic result, or visible error branch. If progression stops, earlier completed effects are not undone by any displayed mechanism.

## Dependencies

The supplied map identifies only F-cc65d95ec4fc. It provides no opaque function IDs for the indirect targets; their identities remain **documented_only** rather than receiving invented IDs.

Observed dependency roles include consuming constants and shifted values, producing paired results, supplying address components, and exposing secondary machine-result state. Their actual signatures, termination, global effects, and ownership behavior are unknown.

No call is assumed to preserve memory or globals. Captured values remain distinct from subsequent reads of the storage from which they originated.

## Acceptance examples

These are conditional static expectations, not executed tests.

### Opening truncation and aliasing

If the incoming signed halfword is 2 and its shift is representable, the relevant early stores write halfword value 64.

If P is zero and zero-address stores are supported, all opening destinations coincide. All 18 writes still occur in order. Reproducing only the final halfword is insufficient where intermediate effects are observable.

### Three global-derived observations

If the three address-producing global reads yield 1, 2, and 3 respectively, and accesses succeed, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

Using one observation for all six destinations would violate the separate-read behavior.

### Captured state across calls

If the first `_NotUsed` read yields 3, its later shifted word payload is 96, assuming representable arithmetic. A dependency changing `_NotUsed` to 9 during the seven intervening calls does not change that captured payload.

If the third `Reset_1` read yields 4, the later word load uses address 256 even if intervening calls change `Reset_1` to 6.

### Fixed versus computed address reads

If the first two reads at address 68 yield 100 and 200, the respective calls following the assignments of 8 and 5 receive those independently observed values.

If the much later fixed read yields 300, that word-store payload is 300. If the retained component for the subsequent computed load is 2, that load uses address 70, not address 68.

### Clear followed by independent read

If calls after the second `_NotUsed` clear change its value to a nonzero quantity before the next displayed read, later operations use the captured nonzero value. Substituting zero merely because a clear occurred earlier is not acceptable.

### Final loop

If all loop calls return, address 1 remains readable, destinations remain writable, and arithmetic follows 32-bit bit-vector behavior, the initial byte assignment uses the low initial-payload byte. The first in-loop assignment uses its right-shifted value; later assignments write zero. Ten indirect calls continue per cycle. Normal return is not an accepted outcome under these assumptions.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and implicit input state.
- Reliability of recovered pointer and signedness interpretations.
- Signed-overflow and signed-shift semantics.
- Indirect dependency identities and executable-target rules.
- Physical widths of globals whose declarations are absent, despite their displayed 32-bit computational uses.
- Global overlap, byte order, alignment, atomicity, and memory-mapped effects.
- Validity of low numeric addresses, including zero and 68.
- Object boundaries and allocation lifetimes.
- Dependency mutation, allocation, retention, and release behavior.
- Completeness of the representation after reported removal of unreachable regions.
- Application-level intent.

These limitations do not justify adding checks, suppressing accesses, caching independent reads, assuming ownership, or introducing termination.

## Evidence

The supplied static representation and dependency map are the sole evidence. The prior draft and reviewer feedback are not independent behavioral authority.

Established observations include the opening call and store order, three separate global-derived address reads, five `_Reset` clears, two `_NotUsed` clears and three reads, three `Reset_1` reads, captured values retained across calls, three fixed-address reads at 68, a distinct computed-address-plus-68 load, and the unconditional final loop.

The accompanying warnings report overlapping global symbols and removed unreachable regions; they limit storage and completeness conclusions.

Initialization and persistent-processing purpose are inferences only. No runtime tests, execution traces, dependency verification, or implementation access beyond the embedded representation have been performed.
