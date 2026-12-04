<!-- Trusted provenance: F-c7fa1bcda36c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c7fa1bcda36c

## Purpose

F-c7fa1bcda36c exposes an ordered sequence of indirect calls, memory reads, and stores, followed by an unconditional repeating call-and-store phase. The supplied representation contains no normal return.

An application-level purpose is not established. Repeated clearing and scaled addressing could suggest initialization or device-control activity, but that is **inferred intent**, not a behavioral requirement. The routine is not established as an allocator, buffer initializer, reset handler, or hardware driver.

This contract distinguishes:

- **Established static evidence:** operations, widths, value dependencies, and ordering represented in the supplied material.
- **Inferred intent:** possible explanations that do not impose acceptance requirements.
- **documented_only unknowns:** details requiring unavailable dependency implementations, declarations, calling-convention information, memory maps, or instruction-level evidence.

Reaching any described event is conditional on preceding calls returning and preceding accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use |
| Second | Opaque 32-bit value | No explicit body use |
| Third | Pointer to 16-bit storage, also converted to a represented 32-bit numeric address | Supplies call arguments, scaled destinations, and truncated stored values |
| Fourth | Opaque 16-bit value | Supplies repeated early halfword stores |

Let **P** denote the numeric third-input address and **V** the fourth-input value. These are contract labels, not implementation identifiers.

The first two inputs are not explicitly referenced, but independence from them is not established: the first indirect call and unresolved calling convention leave implicit argument consumption unknown.

The third input is not demonstrated to identify an array. A single writable halfword at P is insufficient for execution because destinations include multiples of P and independently derived addresses.

### Implicit inputs

The represented routine also consumes:

- Incoming execution context contributing to its first indirect-call target.
- An incoming byte used in two early stores.
- An incoming represented 32-bit value shifted for an early call argument.
- Scalar and paired call results.
- Post-call auxiliary register values not explained by explicit return expressions.
- Named globals, low-address memory words, byte selectors, and record-like memory.

These are interface dependencies, not established caller-controlled parameters.

### Named global labels

The following neutral labels distinguish observable roles without asserting independent storage:

| Label | Role |
|---|---|
| **G-base** | Represented 32-bit base evaluated three times during early clearing |
| **G-clear** | Repeatedly assigned zero; no explicit read in the supplied body |
| **G-reload** | Separately cleared, captured for a later shifted word store, cleared again, and reloaded |
| **G-byte-base** | Global value used numerically as a byte-store address base; read once in middle processing and twice late |
| **G-status** | Receives a call result logically shifted right by eighteen |

G-reload is consumed through represented 32-bit integer expressions. G-byte-base is converted or used in represented 32-bit address calculations, but its declared storage width is not supplied. The declarations needed to establish every global assignment’s physical access width are absent. These labels do not guarantee non-overlap.

### Outputs, errors, and preconditions

There is no represented return value, success status, or explicit error result.

Execution requires valid call targets and support for every reached access, including numeric address zero and other low addresses. No visible null, bounds, alignment, or returned-status checks protect those operations.

A dependency may trap, fail, transfer control, or never return. The routine supplies no visible recovery or rollback path.

## Behavior

### Arithmetic and memory layout

Explicit indirect memory accesses include 8-bit, 16-bit, and 32-bit operations. Byte and halfword stores retain only the low eight or sixteen numeric bits of their source values.

Address calculations use represented 32-bit quantities, fixed byte offsets, multiplication, masking, and shifts. Unsigned right shifts are logical. Unsigned calculations must not be replaced by unbounded arithmetic.

Several left shifts and multiplications involve represented signed integers. Their overflow, negative-input, and pointer-conversion behavior is **documented_only**. Conclusions based on wrapping 32-bit bit patterns are conditional, not portable arithmetic guarantees.

Endianness is unknown. Truncating a 32-bit read to a byte selects its low numeric eight bits; this is not necessarily a read of the lowest-addressed byte.

Observed layouts include:

- Word slots at computed bases plus `0x14`.
- Byte fields at bases plus `1`, `0x11`, and `0x1c`.
- Record-like word reads at offsets zero and four, with an address twelve bytes beyond the record base passed onward.
- Halfword destinations formed by numeric scaling rather than established array indexing.

When a byte selector supplies the destination base, it is zero-extended before adding `0x11`. The resulting address ranges from `0x11` through `0x110`. This range does not apply to stores based directly on G-byte-base or other full-width values.

### Opening calls and two byte stores

Indirect calls precede the first visible data store. Most targets are derived from represented code-location values plus fixed displacements; the first additionally depends on incoming execution context.

The opening region repeatedly passes a scalar result shifted left by two to the **next indirect call**. Other calls occur between these producer-consumer pairs, not between production and consumption within a pair.

At two distinct points:

- A scalar result determines an 8-bit destination by a left shift of three.
- The implicit incoming byte is stored there.
- The next indirect call receives two copies of that same result shifted left by fourteen.

There is no intervening call between either result-producing call and its byte store, or between that store and the following argument-consuming call. The two occurrences remain separate events; their destinations need not coincide.

### Explicit-input halfword phase

A call receives twice P and the implicit incoming 32-bit value shifted left by four. After another call, a later call receives twice P in both represented argument positions. A further call precedes the stores.

The halfword trace then contains:

- A store of V at twice P.
- A store at P of the low sixteen bits of P shifted left by fifteen.
- Eight alternating pairs of stores, first to 128 times P and then to 64 times P.

At 128 times P, the first four stores write V and the last four write zero. At 64 times P, the first store uses the earlier fifteen-bit-shifted halfword; the remaining seven use the low sixteen bits of P shifted left by seven.

All repeated stores remain distinct. No bulk initialization or deduplication is established.

### Three-sample global-derived clearing

The next clearing phase contains **three separate evaluations of G-base**, in this order:

1. A first sample is captured for the later large-scale destinations.
2. A second sample determines the destination at scale 32.
3. A third sample determines the destination at scale 64.

The six halfword zero stores occur in this order:

| Store | Destination |
|---|---|
| First | 64 times the third sample |
| Second | 32 times the second sample |
| Third | `0x100000` times the first sample |
| Fourth | `0x80000` times the first sample |
| Fifth | `0x100000` times the first sample |
| Sixth | `0x80000` times the first sample |

No indirect call intervenes in this group. Nevertheless, the representation does not establish a single shared sample. Equating the three evaluations requires an additional stability assumption about the global and its environment.

G-clear is assigned zero after these stores.

### Repeated clearing and result-derived halfwords

G-clear is assigned zero five times across the finite prefix:

- After the G-base-derived stores.
- After an initial zero-argument call group.
- After further scalar-result call processing, before extensive paired-result processing.
- After the long result-derived halfword region.
- After the later explicitly zero-derived halfword region.

There are calls between these assignments. The body does not explicitly read G-clear, but dependencies may do so or modify it.

Paired results are represented as 64-bit quantities split into low and high 32-bit components. Subsequent calls receive these components and shifted derivatives. This establishes component flow, not the underlying return convention.

Several halfword phases derive a base by shifting a result component left by sixteen. Destinations include twice that base, the base itself, the base plus its masked low-24-bit portion logically shifted right by fourteen, and 256 times the base. Some stores add a newly returned scalar offset to the scale-256 destination.

Values include zero, truncated shifted bases, carried halfwords from preceding phases, and a halfword derived by masking and shifting another retained quantity. Stores to the offset-plus-scale-256 destination precede the corresponding stores to the scale-256 destination.

Under a wrapping 32-bit interpretation, a base produced by a sixteen-bit left shift has zero low sixteen bits. Truncating that base, or further left shifts by eight or ten, to a halfword yields zero. This does not eliminate the accesses or make their destinations safe.

Near the end of this region, a separate base comes from the low 24 bits of an earlier address logically shifted right by eight. Stores through this base are followed by repeated stores through the earlier address and four alternating large-scale zero stores.

### Explicit zero addresses and auxiliary results

A later phase explicitly sets quantities to zero before deriving halfword destinations. It contains twelve halfword zero stores whose represented destinations reduce to numeric address zero. This is not a checked null-input case or an optional no-op.

After another G-clear assignment and calls, a returned address receives two zero halfword stores: first at twice the address, then at the address itself.

Four subsequent call groups supply auxiliary post-call addresses. The first three groups each perform four zero halfword stores, alternating twice the address and the address itself. The fourth performs two stores in that order.

G-reload is then assigned zero.

### Middle selector and word processing

The middle region interleaves calls with selector reads, byte stores, word reads, and word stores. It begins with a zero word store to a result-derived scale-four destination plus `0x14`, followed by selector-driven processing.

Typical selector operations read a byte from a scaled address plus one, zero-extend it, and store a byte at selector plus `0x11`. Stored values include zero, truncated shifted results, and the low byte of a separately read word.

Some selectors are explicitly reread after intervening calls. A later reread is a new dependency on memory at that point, not permission to reuse the earlier selector. Address progressions include increments of eight and scaling by two, four, `0x400`, and `0x800`; they do not establish one uniform array traversal.

During this region, **G-byte-base is read once**. The captured value directly supplies the base for a zero byte store at that value plus `0x11`. It also feeds later arguments before a subsequent selector is read from twice the captured value plus one.

Word stores at computed destinations plus `0x14` contain captured selectors, scaled results, retained values, or words read elsewhere. Subsequent reads are not automatically reads of the values just written: destination equality and absence of dependency mutation are not generally established.

Two later pairs of byte stores each write a captured byte at offsets `0x11` and `1`, in that order. Another sequence writes `8` and later `5` at one retained base plus `0x11`, with calls between the stores.

### G-reload capture and late global ordering

G-reload’s meaningful reads and writes form the following distinct sequence:

1. Its initial zero assignment follows the auxiliary-address halfword groups.
2. Much later, after a result-derived word store, G-reload is read and captured.
3. A call sequence follows that read. A subsequent word store writes the captured value shifted left by five to a newly result-derived scale-four destination plus `0x14`.
4. After further calls, selector operations, and record-like processing, G-reload is assigned zero again.
5. Calls follow this second clearing, then a result-derived word slot is explicitly cleared. **Only after that word store** is G-reload read again.
6. This second captured read supplies late byte values and arguments.
7. Later still, after the two late G-byte-base reads described below and further calls, G-reload is read again to calculate a destination scaled by `0x2000000`.

The second clear does not establish that either subsequent read returns zero.

The **two late G-byte-base reads** are also distinct:

- The first occurs after the post-clear G-reload capture and subsequent calls. Its value supplies the destination base for a byte store containing the low byte of that captured G-reload value.
- Unknown calls separate it from the second late read. The second value supplies the destination base for a byte store containing the low byte of the same captured G-reload value logically shifted right by twenty-two.

The second G-byte-base value is retained. After more calls, it determines a word-read address at scale 64. That word is written to its own scale-four destination plus `0x14`. G-reload is then freshly read for the scale-`0x2000000` destination calculation; after another call group, the previously read word is stored at that calculated destination plus `0x14`.

Neither late G-byte-base read may be replaced by the middle-region sample, nor may the second late read be replaced by the first without an explicit preservation assumption.

### Other late reads and terminal state

The word at numeric address `0x44` is read separately for two calls separated by calls and stores, and later for a word store. Another word read uses a derived offset plus `0x44`; it is not necessarily the same address. These reads are not constants.

Near the end, an unsigned 32-bit call result is logically shifted right by eighteen and assigned to G-status. The assigned value lies between zero and `0x3fff`. This is an explicit write, not a guarantee of the global’s value after subsequent unknown calls.

Another result is later shifted right by eighteen for argument flow without the same global assignment. Further selector clearing and word-slot updates precede loop entry.

The finite prefix ends by reading a selector from numeric address `1` and writing the low byte of a retained left-by-two call result at selector plus `0x11`.

### Terminal repeating phase

Each complete loop iteration contains ten indirect calls and one byte store:

- The first five calls use retained values and a selector shifted left by eighteen; the fifth produces a scalar result.
- The selector is freshly read from numeric address `1`.
- A byte is stored at the new selector plus `0x11`.
- The sixth call consumes the fifth call’s result shifted left by two.
- Four further calls follow; the last produces the value shifted left by two for subsequent iteration arguments.

The first iteration’s byte is the low eight bits of the unsigned retained entry value logically shifted right by twenty-two. At iteration end, the value controlling this byte is explicitly replaced by zero. Every later iteration reaching the store therefore writes zero.

The selector remains freshly read each iteration, so destinations may change. There is no termination condition.

## Side effects

The observable product is a partial or indefinitely continuing call-and-memory trace, not a completed output object.

Repeated writes, global evaluations, selector rereads, and accesses separated by unknown calls must remain distinct unless additional environmental guarantees justify consolidation.

No atomicity, locking, barriers, interrupt exclusion, transaction boundary, rollback, or cleanup is established. Earlier effects can remain observable if a later event prevents progress.

No explicit allocation or release operation is identifiable. Dependencies may nevertheless allocate, release, retain, or invalidate memory. Address passing alone establishes neither borrowing nor ownership transfer. Ownership and lifetime obligations remain **documented_only**.

## Dependencies

F-c7fa1bcda36c is the only supplied opaque function ID. No separate opaque IDs identify the indirect dependencies; their identities remain unresolved rather than invented.

Represented dependency interfaces include zero through four explicit arguments, scalar results, paired 32-bit result components, and auxiliary post-call register values.

For every unresolved dependency, memory effects, global preservation, selector preservation, ownership behavior, errors, reentrancy, and termination are **documented_only unknowns**. Similar-looking calls are not established as one shared helper.

Results feed addresses, stored values, and arguments. No visible branch interprets a result as a success or failure status.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Input-value repetition.** If V is `0xabcd`, the eight stores at 128 times P contain four occurrences of `0xabcd`, then four zeros. Stores at 64 times P remain interleaved.

2. **Halfword truncation.** Under the expected machine-bit-pattern interpretation, odd P produces `0x8000` when its fifteen-bit left shift is truncated to sixteen bits; even P produces zero. Destination validity is separate.

3. **Independent G-base samples.** If its three evaluations yield `1`, `2`, and `3`, respectively, the first two zero-store addresses are `0xc0` and `0x40`. The remaining four use `0x100000`, `0x80000`, `0x100000`, and `0x80000`. A stable-global assumption would instead permit equal samples.

4. **Immediate opening consumption.** A left-by-two result consumer is the next indirect call. Inserting a dependency call between the producer and consumer changes the represented call trace even if the argument remains numerically equal.

5. **Selector mutation.** If a selector initially yields `0x20` and a dependency changes its later reread to `0x30`, the later store targets `0x41`, not `0x31`. A selector of `0xff` targets `0x110`.

6. **Captured G-reload value.** If its first meaningful read captures `2`, and a subsequent dependency changes the global to `7`, the later shifted word store still uses captured `2`, yielding `0x40` where the represented shift is defined.

7. **Late global reloads.** If the post-clear G-reload read yields `0x00400001`, its two late byte values are both `1`. If the late G-byte-base reads yield `0x20` and `0x30`, those stores target `0x31` and `0x41`. A subsequent G-reload value of `1` gives the scaled word-store destination `0x02000014`; the earlier captured value is not reused for that calculation.

8. **Loop transition.** A retained entry value of `0x00c00000` produces first-loop byte `3`. Later loop bytes are zero, with a newly read destination selector each time.

9. **Partial progress.** Failure after completed stores has no represented rollback. Successful execution of the finite prefix is not guaranteed.

## Uncertainties

The following remain **documented_only**:

- Actual instruction-level boundaries and reachability.
- Indirect-target validity, identities, and calling conventions.
- Auxiliary-register production and preservation.
- Signed arithmetic, pointer conversion, alignment, and fault behavior.
- Endianness, complete global declarations, and storage overlap.
- Whether low addresses designate RAM, devices, aliases, or invalid memory.
- Complete structures, extents, and ownership obligations.
- Dependency or asynchronous changes to globals and selectors.
- Application-level success, failure, or completion meaning.

## Evidence

The contract derives from the supplied static interface, expressions, access widths, result flow, global evaluations, and unconditional terminal loop.

The representation includes notices about removed unreachable regions and overlapping global symbols. These are interpretation limits, not independent proof of runtime reachability or storage independence.

No dependency implementations, execution traces, runtime tests, or external memory-map evidence were supplied. All acceptance examples are conditional; none reports observed execution.
