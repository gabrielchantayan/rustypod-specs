<!-- Trusted provenance: F-5a4ab3c953bb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5a4ab3c953bb

## Purpose

F-5a4ab3c953bb performs an ordered sequence of indirect dependency calls, transformed-address memory accesses, global-state updates, and byte transfers. Its visible terminal phase repeats unconditionally; no normal return is represented.

**Established static evidence:** observable effects include 8-, 16-, and 32-bit accesses, repeated stores to the same numeric address, accesses to address zero, and independently refreshed global reads whose values are consumed at different later points.

**Inferred intent:** some sequences resemble initialization or control-register programming. No particular device, protocol, object model, or application-level success condition is established.

This contract describes the supplied static representation. It does not establish that the recovered interface and control flow completely describe the executable.

## Interface

### Explicit inputs

| Position | Represented interface | Behavior established here |
|---|---|---|
| First | 32-bit value | No explicit use is visible. |
| Second | 32-bit value | No explicit use is visible. |
| Third | Pointer to a signed 16-bit quantity, with a 32-bit numeric address | Supplies direct and transformed write destinations and address-derived values. |
| Fourth | 16-bit value | Supplies repeated initial halfword stores. |

For the descriptions below, \(P\) denotes the third argument’s numeric address and \(V\) the fourth argument’s value. These are specification labels, not additional inputs.

The third argument is not established as an array or allocation base. An access at \(2P\) means twice its numeric address, not the next 16-bit element.

The first two arguments’ lack of explicit use does not establish that their entry-register contents are irrelevant to the actual calling convention.

### Additional entry state

The representation also consumes:

- Entry control-flow state that determines the first indirect call target.
- An additional 32-bit register value, shifted left by four for an early call.
- An additional signed 16-bit entry value, denoted \(S\), shifted left by five for initial stores.
- Globals, memory contents, dependency results, and additional dependency output registers.

Initialization and validity of implicit entry state are **documented_only**.

### Outputs, completion, and preconditions

No return value or normal completion is represented. Outputs are memory effects, global updates, and dependency interactions.

Successful progress requires accessible destinations and sources, usable indirect call targets, and platform support for the represented access widths and alignment. Address zero and other low addresses must have usable meanings whenever execution reaches those accesses. The function performs no visible validation establishing these conditions.

A non-null third argument is insufficient: its transformed addresses and later dependency-derived addresses must also be usable.

If every access succeeds and every dependency returns normally, execution remains in the terminal loop. No clean error return, rollback, or cleanup path is visible.

## Behavior

### Widths, arithmetic, and memory layout

Addresses and most arithmetic intermediates are represented in a 32-bit domain. Explicit memory operations include byte, 16-bit halfword, and 32-bit word accesses. Some dependency results are represented as 64-bit quantities whose low and high 32-bit portions have separate consumers.

Narrow stores retain the low 8 or 16 bits. Explicit unsigned byte reads produce values from 0 through 255. Right shifts of unsigned 32-bit values are logical.

Arithmetic simplifications below use 32-bit bit-vector interpretation where stated. Exact executable behavior for overflowing signed multiplication or signed left shifts remains **documented_only**; the representation does not establish portable-language overflow semantics.

Displacements are byte displacements. Recurring offsets include 1, 4, 8, 12, 17, 20, and 28. These do not establish a common structure layout, object extent, or allocation identity. Endianness and atomicity are not established.

For global descriptions, this contract uses functional labels:

- **Multiplier global:** supplies early clearing addresses.
- **Control-reset global:** receives repeated explicit zero assignments.
- **Twice-cleared global:** receives one early zero assignment and one late zero assignment, with three meaningful later reads.
- **Destination global:** directly supplies some byte destinations and, through a retained snapshot, a later word-read address.
- **Result global:** receives a shifted dependency result.

These labels do not imply disjoint storage. Global declarations are absent, and overlapping global symbols are reported. A 32-bit consumer does not by itself establish the physical width of its originating global read.

### Initial halfword programming

Four indirect calls precede the first explicit memory store. Visible arguments include \(2P\) and the additional entry value shifted left by four. The first target depends on entry control-flow state.

The initial stores are ordered as follows:

1. A 16-bit store of \(V\) at \(2P\).
2. A 16-bit store of the low 16 bits of \(S \times 32\) at \(P\).
3. Eight pairs of halfword stores, each accessing \(128P\) before \(64P\).

Within those eight pairs:

- The first four stores at \(128P\) carry \(V\); the final four carry zero.
- The first store at \(64P\) carries the narrowed \(S \times 32\).
- The remaining seven stores at \(64P\) carry the low 16 bits of \(P \times 128\).

No prior halfword at \(P\) is read to obtain these stored values. Aliasing can affect resulting contents but does not remove or combine the accesses.

### Three multiplier reads and six clearing stores

The multiplier global is read **three separate times before the first clearing store**:

| Read order | Snapshot consumer |
|---|---|
| First | Four later destinations, scaled by \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\). |
| Second | The destination scaled by 32. |
| Third | The destination scaled by 64. |

The six halfword zero stores then occur in this order:

1. At 64 times the third snapshot.
2. At 32 times the second snapshot.
3. At \(2^{20}\) times the first snapshot.
4. At \(2^{19}\) times the first snapshot.
5. At \(2^{20}\) times the first snapshot again.
6. At \(2^{19}\) times the first snapshot again.

There are no dependency calls between these three reads, but equality is not established merely by their proximity. Treating all six destinations as products of one value requires an additional environmental assumption that the three reads return equal values.

The first snapshot is retained for all four large-scale destinations; it is not refreshed between those stores.

### Control calls and result-derived halfword accesses

The control-reset global is assigned zero after the six clearing stores. Additional zero assignments occur between later dependency groups: five explicit assignments are visible overall. These establish zero at the assignment points, not preservation across subsequent calls.

Dependency groups consume zeros, shifted addresses, low and high portions of represented paired results, and additional output registers. No visible branch classifies a result as success or failure.

A substantial middle phase performs halfword stores at:

- A result-derived base and twice that base.
- A base plus its low 24 bits shifted right by 14.
- A base scaled by 256.
- A dependency-produced displacement plus a base scaled by 256.
- Further masked, shifted, and scaled result-derived addresses.

Many bases originate from a dependency output shifted left by 16. Under 32-bit bit-vector interpretation, their low 16 bits are zero; further left shifts narrowed to 16 bits also produce zero. Not all derived values are zero: a masked field shifted into bit 15 can survive narrowing. Such simplifications affect stored values, not the existence or ordering of accesses.

Repeated writes remain separate effects. Later halfword operations also use additional dependency output registers as destinations, without visible null, range, or alignment checks.

One phase performs twelve consecutive halfword zero stores to address zero before another control-reset assignment and dependency group. These accesses cannot be omitted on the assumption that a null destination must be accidental.

### Byte-selected writes and word updates

A recurring access reads an unsigned byte from a computed address and writes a byte at the absolute address equal to that byte plus 17. Such destinations range from 17 through 272 inclusive.

This is not a store at offset 17 from the selector-read address.

Selector addresses include transformed dependency results, retained intermediate values, and address 1. Stored bytes include zero, low bytes of shifted results, low bytes of memory words, and bytes extracted through logical shifts.

Many data-bearing stores are followed by zero stores after dependency calls. Selector memory is frequently read again. Even when the selector-read address is unchanged, its later value—and therefore the write destination—need not match.

Word operations interleaved with these transfers commonly use a transformed address plus 20. Stored words include zero, scaled addresses, extracted fields, and independently read memory values. Some word-derived values remain captured across calls while selector bytes are refreshed.

### Twice-cleared global: three distinct read boundaries

The twice-cleared global is first assigned zero after a group of dependency-derived halfword clears. Much later, three reads have distinct consumers and lifetimes:

1. **First retained snapshot.** After byte and word updates, the global is read before intervening dependency groups. A later word store at a dependency-derived address plus 20 receives this snapshot shifted left by five. Changes to the global during those calls do not replace the captured value.

2. **Second retained snapshot.** Later, the global is explicitly assigned zero a second time. Dependency calls execute, a result-derived word location is cleared, and only then is the global captured again. This snapshot supplies:
   - Its low byte for a byte store selected directly by a fresh destination-global read.
   - Its value shifted left by two as a dependency argument.
   - Its value logically shifted right by six as a later argument.
   - The low byte of its logical right shift by 22 for a later byte store.

   These consumers retain the same second snapshot despite intervening calls.

3. **Fresh destination snapshot.** After those byte operations and further calls, a third read supplies a destination scaled by \(2^{25}\), with a 20-byte displacement. That destination is captured before another dependency group and later receives a retained memory-derived word.

Neither zero assignment justifies substituting zero for these reads. The first, second, and third snapshots are independently obtained and have different consumers.

### Destination global: direct selection and retained addressing

The destination global is not always accessed through the unsigned-byte selector mechanism. Its represented numeric value directly supplies an absolute byte destination after adding 17. Its declaration is unavailable; the 17–272 bound established for explicit byte selectors is not established for these global-derived destinations.

Three global reads are visible:

- **Earlier snapshot:** supplies a direct zero-byte destination at snapshot plus 17. It is retained across calls, used in dependency arguments including a left shift by two, and later supplies the selector-read address \(2 \times \text{snapshot} + 1\). That later byte read does not refresh the global itself.
- **Later direct read:** after the second twice-cleared-global snapshot has been captured and dependencies have executed, a new destination-global read selects the store of that snapshot’s low byte.
- **Later retained snapshot:** after more calls, the global is read again. This value selects the byte store carrying the second snapshot shifted right by 22. It is then retained across another dependency group and supplies a **word-read address scaled by 64**.

The word obtained from that scaled address is itself retained. It is written first at four times its value plus 20, then, after more calls, at the destination derived from the third twice-cleared-global snapshot. It also supplies later selector-read addresses using its value plus 1.

Thus refreshing the destination global must not retroactively change the captured address used for the scaled word read.

### Independent fixed low-address word reads

The word at absolute address `0x44` is independently read on three occasions:

1. After a result-derived byte location receives 8, the word is read for a dependency argument.
2. After intervening calls and a byte store of 5 to that same retained location, the word is read again for another dependency argument.
3. Much later, after additional calls and global-dependent operations, the word is read again as the value for a word store at eight times a dependency result plus 20.

These are not consumers of one shared snapshot.

A subsequent word store reads from address `0x44` plus an extracted field from a retained result. This is another memory read; its address is not necessarily `0x44`.

### Late result state and terminal repetition

A 32-bit unsigned dependency result is shifted right by 18 and assigned to the result global. Its numeric value is therefore between 0 and 16,383 inclusive. Further calls, selector reads at address 1, and result-derived word stores occur before terminal repetition.

Immediately before the loop, a dependency result shifted left by two supplies a byte store selected through a fresh byte read at address 1. The **full 32-bit shifted value**, not merely its stored low byte, is retained for the first loop write.

Each loop iteration executes indirect call groups, refreshes the selector byte at address 1, performs a selected byte store, and obtains results for the next iteration’s arguments.

The first loop store carries the low byte of the retained 32-bit value logically shifted right by 22. The retained value used for this particular store is then explicitly replaced with zero. Subsequent loop iterations therefore store zero at their newly selected destinations. Dependency calls and result-dependent arguments continue; there is no visible exit condition.

## Side effects

Direct effects include writes to the third argument’s destination, transformed addresses, globals, dependency-derived locations, address zero, and byte-selected low addresses.

The represented ordering is observable. No rollback is visible. A fault or non-returning dependency can interrupt execution after earlier effects have occurred.

No explicit allocation or release operation is identified in the body. This does not establish that dependencies allocate nothing, release nothing, or preserve ownership. Ownership transfers, object lifetimes, and buffer extents are **documented_only**.

No synchronization, reentrancy protection, or thread-safety guarantee is established. Dependencies may mutate globals, selector memory, and prior destinations. Captured values remain captured where explicitly retained, but later memory reads consume the values present at those later points.

## Dependencies

The supplied mapping identifies only F-5a4ab3c953bb. Opaque IDs for its indirect callees are unavailable; no additional dependency identity is asserted.

The visible interactions establish ordered indirect calls receiving zeros, transformed addresses, shifted values, memory-derived words, and split result portions. Results are consumed as values, addresses, or additional register outputs.

Dependency calling conventions, return conventions, preservation guarantees, ownership behavior, and failure behavior are **documented_only**. No callee is assumed to preserve globals or memory. The visible body contains no result-based error handling or cleanup protocol.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes usable accesses and returning dependencies through the described observation point.

### Initial stores

With \(V = \texttt{0xABCD}\) and \(S = 1\), the first direct stores carry `0xABCD` at \(2P\), then `0x0020` at \(P\), both 16-bit. The eight paired stores retain their specified ordering.

For \(P = \texttt{0x1000}\), the low 16 bits of \(128P\) are zero, so the seven corresponding address-derived values stored at \(64P\) are zero.

### Unequal multiplier snapshots

If the three multiplier reads return 1, 2, and 3 respectively, the six halfword clearing destinations are:

192, 64, `0x100000`, `0x80000`, `0x100000`, `0x80000`.

Using 1 for all six destinations would not preserve the observed read boundaries.

### Retained and refreshed globals

If the first twice-cleared-global snapshot is 3, its later shifted word store carries 96 even if a dependency changes the global to 7 before that store.

If the second snapshot is `0x00C00005`, its low-byte transfer carries 5 and its later right-shift-by-22 transfer carries 3. A third snapshot of 9 independently selects destination `0x12000014`.

If the destination-global snapshot associated with the latter byte transfer is 10, its byte destination is 27. Its later word-read address is 640, even if a dependency changes the global to 11 before that read.

### Independent low-address reads

If the three fixed reads at `0x44` return three different words, the two dependency arguments and the later word store consume their respective words. Caching the first word for all three uses is incompatible.

### Selector refresh and terminal behavior

A selector byte of 255 selects address 272; a later selector byte of 3 selects address 20.

If the pre-loop dependency result is `0x00400000`, shifting left by two produces `0x01000000`. The pre-loop byte store carries zero, but the first loop store carries 4. Subsequent loop stores carry zero. Calls and selector refreshes continue without normal return.

### Invalid access

An inaccessible executed destination has no specified clean error result. Earlier effects may already have occurred; skipping the access is not equivalent behavior.

## Uncertainties

The following remain **documented_only**:

- Completeness and fidelity of the recovered interface and control flow.
- Actual calling convention and implicit register requirements.
- Indirect dependency identities and contracts.
- Physical widths and aliasing of globals lacking declarations.
- Intentionality and platform meaning of low-address accesses.
- Exact executable arithmetic for overflowing signed expressions.
- Endianness, alignment requirements, atomicity, and ordering barriers.
- Ownership, allocation identity, lifetime, and concurrency guarantees.
- Fault, trap, interruption, and dependency non-return behavior.
- Behavior absent from removed regions.

Initialization-like purpose remains an inference, not an acceptance condition.

## Evidence

Evidence consists solely of the supplied static representation of F-5a4ab3c953bb.

It establishes the separate multiplier reads, retained and refreshed global snapshots, independent fixed-address word reads, represented access widths and ordering, repeated zero-address stores, unresolved indirect interactions, and unconditional terminal loop.

Notices about removed unreachable regions and overlapping globals limit completeness and layout interpretation; they establish no additional behavior.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
