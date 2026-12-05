<!-- Trusted provenance: F-cdbaf9e9ea25; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cdbaf9e9ea25

## Purpose

The established behavior is an ordered sequence of indirect calls, computed-address reads and writes, and global-state updates, followed by an unconditional infinite loop. The supplied static representation does not establish an application-level service or hardware protocol.

Initialization or control-state programming is **inferred intent**, suggested by repeated clearing and paired writes. It is not a guarantee that the function resets hardware or initializes a particular subsystem.

This contract distinguishes:

- **Established static evidence:** explicit operations, widths, ordering, and retained values in the supplied representation.
- **Inferred intent:** possible explanations, not substitutes for those operations.
- **documented_only:** matters unresolved without dependency contracts, calling-convention information, a memory map, or instruction-level validation.

There is no established normal-return state. If dependencies return and accesses complete, execution remains in the terminal loop.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body use. |
| Second | 32-bit opaque value | No explicit body use. |
| Third | Pointer in a represented 32-bit address domain, with signed 16-bit pointed-to type | Numeric seed for calls and halfword destinations; its initial pointed-to contents are not explicitly read. |
| Fourth | 16-bit opaque value | Repeated initial halfword-store data. |

The third input is not established to designate an array or structure. Multiplying its numerical address produces destinations, not ordinary adjacent elements.

The lack of explicit uses of the first two inputs does not establish that their incoming machine-register contents are irrelevant to unknown dependencies.

### Implicit inputs and completion

Additional inputs include an incoming control-address value for the first indirect target, an incoming 32-bit value shifted left by four for its arguments, and an incoming signed 16-bit value used in initial stores. Globals, computed-address memory contents, dependency results, and auxiliary register outputs also influence execution.

No explicit return value is represented. Observable outputs are calls, memory effects, global updates, and continued execution.

### Widths and layouts

The represented access widths are 8, 16, and 32 bits. Byte and halfword stores retain the low eight and low 16 bits respectively. Some represented 64-bit call results supply separately used low and high 32-bit portions. Explicitly unsigned right shifts are logical.

Address calculations operate in a represented 32-bit domain. Exact signed-overflow, signed-left-shift, and integer-to-pointer semantics are **documented_only**. Conditional examples below identify when they assume modulo-\(2^{32}\) bit-vector arithmetic.

Offsets 1, 17, 20, 28, and 68 are byte-address offsets, not evidence of a shared record type. Computed blocks sometimes expose words at offsets zero and four and an address at offset 12. Allocation size, byte order, alignment, and access atomicity are not established.

## Behavior

### Ordering and observation model

The outer path is linear until its terminal loop. There is no represented argument validation, bounds check, status-dependent recovery, or early successful return.

Calls are observation boundaries: unknown dependencies may change globals and memory. A saved snapshot remains the saved value; a later explicit read observes the location again. Repeated stores and reads must not be merged merely because their addresses appear equal.

Computed destinations may alias one another or global storage. Statement sequencing is visible; evaluation order between multiple reads within one expression is not generally established.

### Initial argument-derived writes

Let \(P\) be the third input’s numerical address, \(V\) the fourth input, and \(S\) the implicit signed 16-bit input.

Four indirect calls precede the first explicit store. The first receives \(2P\) and the implicit 32-bit input shifted left by four. The third again receives \(2P\), together with the initially computed doubled address.

The subsequent halfword trace comprises:

- \(V\) at \(2P\), then the low halfword of \(S\) shifted left by five at \(P\).
- \(V\) at \(128P\), then that shifted-\(S\) halfword at \(64P\).
- Three further pairs of \(V\) at \(128P\), followed by the low halfword of \(128P\) at \(64P\).
- Four pairs of zero at \(128P\), followed by that same address-derived halfword at \(64P\).

Thus \(128P\) receives four writes of \(V\), followed by four zero writes. Their multiplicity remains material even when destinations alias.

### Three clearing-seed observations

The clearing-seed global is explicitly read **three times before the first clearing store**:

| Observation order | Retained use |
|---|---|
| First | Seed for all four later large-scale destinations. |
| Second | Seed for the factor-32 destination. |
| Third | Seed for the first, factor-64 destination. |

The six halfword-zero stores occur in this order:

1. Factor 64 of the third observation.
2. Factor 32 of the second observation.
3. Factor \(2^{20}\) of the first observation.
4. Factor \(2^{19}\) of the first observation.
5. Factor \(2^{20}\) of the first observation again.
6. Factor \(2^{19}\) of the first observation again.

There is no intervening call between these three reads, but equality still requires a stability assumption. External mutation or read-sensitive storage could distinguish them.

A separate control global is then assigned zero. Subsequent call groups pass zero tuples, forward results, and pass a result shifted left by eight. The control global is cleared again at distinct points. No result is tested as a success or failure status.

### Dependency-derived halfword programming

The middle section obtains address seeds from high 32-bit portions of represented 64-bit results, often shifted left by 16. Calls between these derivations remain observable dependencies.

Halfword destinations include twice a seed, the seed itself, and the seed plus its low 24 bits logically shifted right by 14. Later groups also use 256 times a seed, with and without a dependency-provided displacement.

Data includes zero, truncated shifted addresses, previously retained halfwords, and a halfword formed by extracting a masked field and shifting it left by 15.

These groups are not interchangeable. One writes a doubled destination, an offset destination, and the doubled destination again before writing the seed itself. Other groups retain halfword data across calls for a later displaced store, followed by a store at the undisplaced scaled address.

Under 32-bit bit-vector arithmetic, a seed shifted left by 16 has a zero low halfword. Further left shifts by eight or ten also have zero low halfwords. This does not remove the corresponding writes.

Later stores use a low-24-bit masked seed shifted right by eight and a separate high-halfword extraction. The latter supplies four zero-store destinations with alternating factors \(2^{23}\) and \(2^{22}\).

Another sequence derives every destination from explicitly zero-valued state. Its twelve halfword stores therefore target numerical address zero under the literal dataflow. No null check or skipped-write behavior is represented.

Further groups clear halfwords through a returned address and through distinct auxiliary register outputs, including repeated writes at both an address and twice that address.

### Byte-selected destinations and word transfers

A recurring operation reads an unsigned byte from a computed location, treats that byte as a numerical address base, and writes at base plus 17. A selector of 255 therefore selects address 272, not a pointer-sized field.

The lengthy transfer phase alternates such byte stores with indirect-call chains. Data includes truncated scaled results, low bytes of word reads, zero, and unsigned values shifted right by 22. Selector sources include scaled dependency results, retained address calculations, and earlier selector values.

Word effects include:

- Zero and retained-value stores at four times a result plus 20.
- Stores at 16 times an index plus 20.
- Word reads at computed addresses plus 20.
- Transfers involving masked or shifted indices.
- Byte stores at a computed base plus 17 and then base plus one.
- A byte store at four times an index plus 28.

Some block-based transfers read the word at offset zero for an address calculation and the word at offset four for byte data or shifted arguments. Passing the address at offset 12 to dependencies establishes neither ownership transfer nor an allocation boundary.

### Three explicit word reads at numerical address 68

There are three distinct explicit 32-bit reads whose address is numerically 68. They are not a single retained value:

1. **First call argument:** after reading a computed block’s first word and shifting it left by ten, the function writes byte eight at that block base plus 17. It then reads address 68 for the second argument of a call. The first and third arguments use the retained shifted word.
2. **Second call argument:** after that call and four further calls, it writes byte five at the same saved block base plus 17. A fresh read at address 68 supplies the second argument of another call; its first argument is a dependency result shifted left by two.
3. **Later store data:** much later, after the late global-snapshot operations described below and additional calls, a fresh read at address 68 supplies a word store at eight times a dependency result plus 20.

After the third read, the dependency result also supplies an extracted index: its low 30 bits shifted logically right by 20. Following five calls, a separate word read at **that index plus 68** supplies a store at four times a newer result plus 20.

The extracted index is between zero and 1,023. If it is zero, the latter read also addresses 68, but remains an additional observation after intervening calls. Unknown dependencies may perform other accesses; the count above concerns explicit reads in this body.

### Auxiliary-global snapshots

The auxiliary global is explicitly assigned zero after the auxiliary-output halfword clearing. Its subsequent observations have distinct lifetimes:

- **Earlier saved snapshot:** later, immediately after a dependency-derived word store, the function reads and retains the auxiliary global. Calls intervene before a word store at four times a newer result plus 20 uses this saved snapshot shifted left by five. That store does not reread the global.
- **Post-clear snapshot:** much later, the global is assigned zero again. Five calls follow, then a zero word store at four times a result plus 20. Only then is the global read again and saved. After another five calls, this snapshot supplies the low-byte data for a global-derived destination. It also supplies subsequent call arguments shifted left by two and logically right by six, and later byte data shifted logically right by 22.
- **Fresh destination snapshot:** after those byte operations, further calls, a word read, and a word store, a fresh auxiliary-global read selects a destination base scaled by \(2^{25}\). That destination is retained across five calls. The later word store at that saved base plus 20 uses the previously read word as data.

Neither explicit zero assignment guarantees a later read returns zero. Conversely, changes after a snapshot do not change its saved downstream uses.

### Global-derived byte-base snapshots

A separate global supplies numerical byte-destination bases. An earlier observation selects a zero-byte store at base plus 17 and remains relevant to subsequent arguments and a selector read at twice that saved base plus one.

The late sequence, coupled to the post-clear auxiliary snapshot, requires two further observations:

- After five calls following the auxiliary snapshot, a **fresh byte-base-global read** selects the destination for its low-byte store at base plus 17.
- Intervening calls process arguments derived from that same saved auxiliary snapshot. A **second fresh byte-base-global read** then selects the destination for its shifted-byte store at base plus 17.

The second byte-base value is retained across another five calls. It then determines a 32-bit read at **64 times that saved value**. The returned word is stored at four times its own value plus 20. The fresh auxiliary-global destination read described above follows this store; after five calls, the same retained word is stored at the saved factor-\(2^{25}\) destination plus 20.

A subsequent reread of the byte-base global must not replace the saved base for the factor-64 read.

### Remaining global updates and terminal loop

Another global receives an unsigned 32-bit dependency result logically shifted right by 18. At assignment, the result is between zero and 16,383; later calls may modify the global.

Before the terminal loop, the function scales a dependency result by four, reads an unsigned selector byte at numerical address one, and stores the scaled result’s low byte at selector plus 17. The scaled value becomes both the initial loop input and initial extraction source.

Each iteration has two chains of five calls:

- The first chain receives the retained loop input and the preceding selector shifted left by 18.
- The selector at address one is reread after this chain. A byte store at the new selector plus 17 uses the extraction source logically shifted right by 22.
- The second chain starts with the first chain’s result shifted left by two.
- Its final result, scaled by four, supplies the next loop input. The extraction source becomes zero.

The first extraction store therefore uses the initially retained scaled value; all subsequent extraction stores write zero. The selector is reread every iteration.

There is no represented break, timeout, return, or condition-controlled exit.

## Side effects

Direct writes affect byte, halfword, and word locations derived from inputs, globals, dependencies, and memory contents. Effects are not bounded to an allocation associated with the third input.

No explicit allocation or release is established. Unknown callees may retain pointers, allocate or release memory, or modify shared state; no ownership or preservation guarantee follows from a call.

Progress requires executable indirect targets, meaningful implicit state and auxiliary outputs, returning dependencies, and supported accesses with the environment’s required alignment and permissions. There is no represented error result, exception handler, rollback, or cleanup path. Faults can leave partial effects.

Reentrancy, synchronization, concurrency safety, and interrupt safety are **documented_only**.

## Dependencies

The supplied map identifies only F-cdbaf9e9ea25. No opaque function IDs or contracts are available for its indirect callees; their identities are **documented_only** rather than invented here.

Established relationships include forwarding results, splitting represented 64-bit results, passing shifted or zero values, and using auxiliary register outputs as addresses. Similar target calculations do not establish equivalent dependency behavior.

Dependencies must not be assumed to preserve globals, return valid pointers, accept numerical zero addresses, or acquire or release ownership.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Clearing-read distinction.** If the three clearing-seed observations yield one, two, and three respectively, the six destinations are 192, 64, \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\). Deriving every destination from one observation does not conform.

2. **Initial multiplicity.** With distinct mapped destinations and returning calls, \(128P\) receives four writes of \(V\), then four zero writes. Matching only its final contents is insufficient.

3. **Signed-input truncation.** With bit-vector shift semantics and implicit signed input −1, its shifted halfword data is 65,504. The access remains 16-bit.

4. **Saved auxiliary data.** If the earlier auxiliary snapshot is three and a later call changes that global to nine, the snapshot-derived word-store data remains 96 under bit-vector arithmetic.

5. **Post-clear observation.** If a call changes the auxiliary global to hexadecimal 00800003 before its post-clear snapshot, that snapshot supplies low byte three and later shifted byte two. Neither store may substitute the earlier explicit zero.

6. **Distinct byte bases.** If the late byte-base reads yield 100 and 200, the corresponding stores target 117 and 217. The later word read targets 12,800 even if intervening calls change the global again.

7. **Address-68 observations.** If the first two reads at 68 return 11 and 22, the separate calls receive those respective values. If the third returns 33, its associated word store uses 33. An extracted-index-zero read after further calls must still reread address 68.

8. **Selector interpretation.** Selector byte 255 selects destination 272. Loading a pointer-sized destination instead does not conform.

9. **Terminal extraction.** Initial scaled value hexadecimal 00800000 produces first extraction byte two, then zero on later iterations. Selectors seven and nine select addresses 24 and 26.

10. **Failure and completion.** A fault after earlier stores establishes no rollback. If all calls return and accesses complete, returning after finitely many terminal iterations does not conform.

## Uncertainties

The following remain **documented_only**:

- Application purpose, hardware interpretation, and reliability of the recovered interface and function boundary.
- Dependency identities, signatures, memory ownership, global effects, and failures.
- Actual calling convention and meanings of implicit state and auxiliary outputs.
- Signed arithmetic, overflow, address conversions, and global widths where declarations are absent.
- Memory-map validity, aliasing, alignment, endianness, atomicity, and read-sensitive or volatile behavior.
- Whether faults or nonreturning dependencies prevent reaching the loop.

Reported removed regions and overlapping global symbols limit confidence in a conventional source-level interpretation. They do not establish behavior for omitted regions.

## Evidence

This contract is based only on the supplied static representation. Prior prose, reviewer claims, comments, and symbol spellings are not independent behavioral evidence.

The specific evidence for the revised observation requirements is the ordered presence of three clearing-seed reads; retained auxiliary-global values across calls; separate late byte-base reads with the second retained for a factor-64 word read; and three explicit address-68 word reads followed by a distinct extracted-index-plus-68 read.

Other evidence consists of access widths, masks, shifts, result splitting, repeated stores, call boundaries, and the unconditional terminal loop.

No dependency bodies, authoritative memory map, calling-convention specification, instruction-level validation, or runtime observations were supplied. No runtime tests have been performed.
