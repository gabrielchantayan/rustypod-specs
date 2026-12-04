<!-- Trusted provenance: F-0aae4f6ff088; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0aae4f6ff088

## Purpose

F-0aae4f6ff088 performs an ordered, externally stateful sequence of indirect calls and computed-address memory accesses, ending in an unconditional infinite loop.

Its established behavior is not a conventional transformation of four arguments into a result. Execution depends on additional incoming state, global reads, memory contents, ordinary dependency results, and secondary dependency outputs. Writes include bytes, halfwords, words, repeated global clears, and accesses to numerically small addresses.

Initialization or control sequencing is **inferred intent only**. The supplied representation does not establish a device, protocol, allocator, object model, or application-level operation. Repeated zero writes are not necessarily ordinary buffer clearing: destinations may be mapped hardware, aliased storage, or inaccessible memory.

This contract separates visible static behavior from conditional arithmetic interpretations and **documented_only** unknowns. No runtime tests have been performed.

## Interface

### Declared inputs

| Input | Represented width and form | Visible use |
|---|---|---|
| First argument | 32-bit value | No explicit use appears. |
| Second argument | 32-bit value | No explicit use appears. |
| Third argument | Pointer in a represented 32-bit address model, nominally addressing 16-bit storage | Its numeric address forms arguments, destinations, and truncated values. |
| Fourth argument | 16-bit value | Supplies early halfword stores. |

The third argument has no accompanying length. Its nominal pointer type does not establish an array, bounds, allocation, or ownership contract. Multiplication of its numeric address must not be replaced with conventional adjacent-element indexing.

The first two arguments have no explicit visible use, but complete execution independence from them is not established: dependency interfaces and the physical calling convention are unresolved.

### Additional inputs and completion

Additional incoming state supplies:

- A control-related value contributing to the first indirect target.
- A byte used by three early stores.
- A 32-bit quantity used in a shifted call argument.

Later behavior also consumes secondary call-output state not fully represented by ordinary return values.

No ordinary result value is specified. If execution reaches the terminal loop and all subsequent operations complete, it does not return. A dependency may fail, trap, fail to return, or transfer control nonlocally; those behaviors are documented_only.

### Preconditions and ownership

Successful traversal requires every reached target to be callable and every reached access to be permitted at its computed address, with suitable width and alignment behavior. A valid non-null third argument is insufficient to guarantee this. No null-rejection check is visible.

No allocation, release, or ownership transfer is identifiable in the body. The third argument cannot be classified as borrowed, consumed, or freed from this evidence. Dependency ownership behavior remains unknown.

## Behavior

### Widths, arithmetic, and storage labels

Visible quantities have 8-, 16-, 32-, and 64-bit representations. Byte stores retain the low 8 bits; halfword stores retain the low 16 bits; word accesses transfer 32 bits. Some represented 64-bit results are consumed as separate low and high 32-bit halves, without establishing the physical return convention.

Where stated below, a **conditional 32-bit interpretation** means arithmetic retains the low 32 bits before address use. Recovered signed shifts, overflow, and pointer conversions do not independently establish that execution model.

For clarity, the following labels identify storage roles, not source names or proven disjoint objects:

- **Scale global:** the 32-bit global read before the first global-derived halfword stores.
- **Clear global:** storage repeatedly assigned zero.
- **Value global:** storage initially assigned a zero-derived value and later read for values and destinations.
- **Base global:** storage read as a numeric byte-store base.
- **Word-at-0x44:** the global word at numeric address `0x44`.
- **Shift-result global:** storage assigned a late logically shifted result.

Except for the explicitly represented word reads, exact global storage widths and aliasing remain documented_only. Labels do not authorize assuming that these locations are independent.

### Initial calls and byte stores

The first indirect target depends on incoming control state. Its returned 32-bit quantity is shifted left by two and passed onward.

A long finite call sequence follows. Many groups pass a result scaled by four to another dependency, separated by calls without explicit represented arguments. An empty explicit argument list does not establish absence of register, memory, or global inputs.

Three early stores write the incoming byte:

- The first destination is a returned quantity shifted left by 23.
- The next two destinations are returned quantities shifted left by three.

After the first store, a call receives two zeros. After each subsequent store, a call receives two copies of the associated result shifted left by 14. Calls and stores are separate observable events; they cannot be merged on an assumption of dependency purity.

### Third-argument halfword region

Let \(P\) be the numeric third-argument address and \(V\) the fourth argument. Calls first consume twice \(P\) and the additional incoming 32-bit quantity shifted left by four. Further calls precede the stores.

The initial halfword stores contain \(V\) at \(2P\), followed by the low 16 bits of \(P\ll15\) at \(P\).

Eight alternating pairs then target \(128P\) followed by \(64P\):

- The first four writes at \(128P\) contain \(V\); the last four contain zero.
- The first write at \(64P\) contains the low 16 bits of \(P\ll15\).
- The remaining seven contain the low 16 bits of \(P\ll7\).

Every repeated write is part of the behavior, including when destinations alias.

### Three distinct scale-global reads

The next region reads the scale global **three times before its first store**, in this order:

1. A value is captured for the later large-scale destinations.
2. A fresh value forms the destination scaled by 32.
3. Another fresh value forms the destination scaled by 64.

The zero halfword writes then occur at:

| Order | Destination |
|---|---|
| First | 64 times the third read |
| Second | 32 times the second read |
| Third and fifth | \(2^{20}\) times the first, captured read |
| Fourth and sixth | \(2^{19}\) times the first, captured read |

There are no intervening represented calls between these reads and stores, but equality of the three observations still requires a stability assumption. External updates or special read semantics are not excluded. The destination formed by the second read remains captured across the first store; the later large-scale destinations continue using the first read.

### Global clears and dependency-derived halfwords

The clear global is repeatedly assigned zero, with calls between assignments. Those calls consume combinations of zeros, shifted 32-bit results, and halves of represented 64-bit results. A clear does not guarantee that later reads of overlapping or related storage observe zero.

Several regions form a numeric base from a returned high 32-bit half shifted left by 16. Halfword destinations include:

- Twice the base.
- The base itself.
- The base plus its masked low 24 bits shifted right by 14.
- The base multiplied by 256.
- A dependency-supplied displacement plus that multiplied base.

Stored values include zero, truncated shifted addresses, carried values from earlier regions, and truncated dependency results. Values captured before calls remain distinct from subsequent fresh reads.

Under the conditional 32-bit interpretation, a base formed by a left shift of 16 has zero low 16 bits. Its further left shifts by eight or ten therefore also have zero low halfwords. This constrains store contents, not address validity.

A subsequent region explicitly sets working quantities to zero and performs repeated zero halfword stores through their derived addresses. Literal destinations include address zero, without a visible guard.

Later calls supply another halfword base through an ordinary result, followed by bases supplied through secondary output state. These receive zero writes at the base and twice the base, including repeated pairs. Their addresses cannot be predicted without dependency contracts.

The value global is then assigned a zero-derived value. A related zero-derived quantity contributes to an upcoming selector address. Subsequent calls prevent treating later value-global reads as necessarily zero.

### Selector-indirect accesses and word storage

A substantial region interleaves word reads, selector-byte reads, byte stores, word stores, and calls.

A recurring pattern reads an unsigned byte from computed storage and uses the byte’s numeric value as a destination base, adding 17. This is not a write relative to the selector’s source object. When the base comes exclusively from that unsigned byte, the destination lies between 17 and 272 inclusive.

Some writes use the low byte of a word or shifted result. Calls then intervene before another selector read and a zero or truncated-value write. Repeated selector expressions require repeated reads; a previously observed byte cannot be reused merely because its source address expression is unchanged.

Word stores commonly use offset 20 from scaled numeric bases. Scales include four, eight, 16, and larger powers of two. Contents include zero, captured values, scaled results, and fresh word reads. These facts do not establish a universal record layout.

Two later groups read words at a derived base and four bytes beyond it, then pass the location 12 bytes beyond that base to dependencies. One call also receives `0x06000000`; its meaning is unknown. A separate direct byte store uses offset 28 from a computed base.

### Two pairs of direct byte stores

The later word-storage region also contains **two ordered pairs of direct stores**, distinct from selector indirection.

For the first pair, a computed base is obtained by a word read at a previously derived address. A captured byte is written first at base plus 17, then at base plus 1. The byte comes from the low eight bits of an earlier quantity formed by multiplying a word by 1024. Under the conditional 32-bit interpretation, that byte is zero.

Dependency calls separate this pair from the second. The second base is a captured dependency result multiplied by 128. Another captured byte, formed from an earlier result shifted left by three, is written first at this base plus 17, then at this base plus 1.

Neither destination base is obtained by reading a selector byte for these pairs. Within each pair, both stores use the same captured base and byte, and no call separates them. Both offsets and their order are observable.

### First later capture of the value global

After the direct-store pairs and a further word store, the routine reads the value global before another call sequence. This is a fresh observation, not reuse of its earlier zero-derived assignment.

The captured value survives intervening calls and is later shifted left by five for a 32-bit word store at a dependency-derived destination scaled by four, plus 20.

The capture must not be replaced with zero. Nor may the store use a fresh value-global read: dependencies can change the global after the capture without changing the represented saved quantity.

### Byte states 8 and 5; word-at-0x44 reads

A later region captures a word from a dependency-derived base and scales it by 1024. It then writes byte state 8 directly at offset 17 from another retained base.

After that store, a fresh read of word-at-0x44 supplies a call argument. Calls intervene before the same direct byte-state location is written with 5. After this second store, another fresh read of word-at-0x44 supplies a call argument.

These are two separate word reads surrounding the state transitions, not a shared snapshot. The first store, first read, intervening calls, second store, and second read retain their order.

A still later third read of word-at-0x44 supplies a word store at eight times a returned numeric value, plus 20. A subsequent computed word read uses an address equal to another derived quantity plus `0x44`; that access is not automatically the same fixed-address global read.

### Later value-global and base-global observations

An earlier fresh read of the base global supplies a numeric base for a zero byte store at offset 17. Later observations of this global are independent of that capture.

After additional memory activity, the value global is explicitly assigned zero again. Calls then intervene. The routine writes zero to a dependency-derived word destination and only afterward captures a fresh value-global read.

That captured 32-bit value supplies:

- A later byte store containing its low eight bits.
- Call arguments including its left shift by two and logical right shift by six.
- A subsequent byte store containing the low eight bits of its logical right shift by 22.

The two byte destinations come from **separate fresh reads of the base global**. The first read supplies the numeric base for the low-byte store at offset 17. Calls intervene before the next base-global read supplies the base for the right-shift-by-22 store at offset 17.

The last base is captured. After further calls, it determines a word-read address through multiplication by 64. The word obtained there is stored at four times its own numeric value, plus 20.

A still later fresh read of the value global determines another destination through multiplication by \(2^{25}\), plus 20. The destination is captured before intervening calls; the eventual word store uses the previously obtained word.

Thus neither global can be collapsed into one snapshot. In particular:

- Explicitly assigning zero to the value global does not establish the value read after calls.
- The two byte contents use one captured value-global observation, despite intervening calls.
- The final word-store destination uses a different, later value-global observation.
- The word-read address uses the last captured base-global value, not an additional read at that point.

### Late shifted result and terminal loop

A late unsigned 32-bit dependency result is logically shifted right by 18, assigned to the shift-result global, and passed onward. Its range is 0 through 16,383. A subsequent logical right shift by 19 is therefore zero; the global assignment itself need not be zero.

Further selector-based byte writes and word stores occur, including a word destination supplied through secondary call-output state.

Immediately before the terminal loop, an unsigned byte is read at numeric address 1. Its value plus 17 is the destination of a byte store containing the low byte of a result shifted left by two.

The loop contains calls before each fresh selector read at address 1. Each iteration writes a byte at the freshly read selector value plus 17, then makes further calls.

The first loop-body store contains the low byte of a saved 32-bit quantity logically shifted right by 22. That saved quantity was formed by shifting a dependency result left by two. At the end of the first iteration, the saved store-value quantity is explicitly zero. Every later loop-body store therefore contains zero.

Other scaled dependency results continue to change and feed calls; constant zero store contents do not make the loop inactive. The destination can change on every iteration. No exit condition is visible.

## Side effects

Observable effects include indirect calls, byte and word reads, byte/halfword/word stores, repeated global assignments, and indefinite terminal-loop activity.

Captured values, fresh reads, repeated stores, and call boundaries are distinct parts of the contract. Aliasing or externally observable storage can make each significant.

No error result, validation-failure branch, rollback, cleanup exit, or recovery protocol is visible. Completed effects are not shown being reversed after a later failure.

Idempotence, reentrancy, thread safety, interrupt safety, and harmlessness of repeated writes are not established.

## Dependencies

F-0aae4f6ff088 is the only supplied mapped opaque function ID. External calls remain unresolved indirect dependencies; no additional dependency identity is assigned here.

Visible interfaces include zero through four explicit arguments, 32-bit results, represented 64-bit results split into halves, and secondary outputs used as addresses or arguments.

For every unresolved dependency, the following remain documented_only:

- Identity, calling convention, and complete inputs.
- Memory effects and global preservation.
- Allocation, release, and ownership behavior.
- Failure behavior and whether control returns normally.

Similar target calculations do not establish identical dependency identity.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Distinct scale-global observations.** If its three ordered reads yield `0x100`, `0x200`, and `0x300`, the first two zero halfword destinations are `0xC000` and `0x4000`. The remaining destinations alternate `0x10000000` and `0x08000000` twice. Using one value for all six destinations is incorrect.

2. **Repeated early stores.** If all eight alternating pairs complete, an observer sees four \(V\) stores followed by four zero stores at \(128P\), interleaved with the specified eight stores at \(64P\). Final contents alone are insufficient.

3. **Selector reread.** If successive selector reads around calls yield `0x20` and `0x40`, the corresponding offset-17 destinations are `0x31` and `0x51`.

4. **Captured value-global store.** If the first later capture is 3 and a dependency subsequently changes the global to 9, the captured-value word store contains 96 under the conditional 32-bit interpretation, not 288.

5. **Post-clear observations.** Suppose the post-clear capture is `0x00C000AA`, and the two base-global reads yield `0x100` and `0x200`. The byte stores contain `0xAA` at `0x111`, then `0x03` at `0x211`. The retained second base later determines a word read at `0x8000`.

6. **Fresh destination observation.** If the later value-global read is 2, its captured destination is `0x04000014` under the conditional 32-bit interpretation. A prior zero assignment does not justify destination `0x14`.

7. **Direct-store pair.** Given a captured base `0x1000` and captured byte `0x5A`, the pair writes `0x5A` first at `0x1011`, then at `0x1001`. Neither destination requires a selector-byte read.

8. **Independent fixed-address reads.** If the word-at-0x44 reads yield different values after state 8, after state 5, and before the later word store, each consumer receives its corresponding observation.

9. **Completion and faults.** If all loop operations complete, there is no normal return and loop-body stores are zero from the second iteration onward. If a reached address is inaccessible, required fault handling is documented_only; earlier effects are not specified to roll back.

## Uncertainties

Documented_only matters include recovered boundary and type fidelity; omitted regions; dependency interfaces; incoming and secondary execution state; global widths and overlap; overflow and address conversion; endianness; alignment; memory mapping; and which accesses or calls complete in a real execution.

No global-stability, memory-preservation, or ordinary-RAM assumption is implicit. Application meanings for constants, offsets, and byte states remain unknown.

## Evidence

This contract is derived from the supplied static representation. Prior wording and feedback are not independent evidence.

Established evidence includes explicit access widths, ordered repeated reads and writes, captured values carried across calls, masks and shifts, represented result halves, global assignments, and the unconditional terminal loop.

Accompanying warnings identify omitted unreachable regions and overlapping global symbols. They limit reconstruction confidence without establishing omitted behavior.

No runtime tests have been performed. Arithmetic examples are conditional obligations, not observed executions.
