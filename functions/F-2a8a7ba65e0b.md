<!-- Trusted provenance: F-2a8a7ba65e0b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2a8a7ba65e0b

## Purpose

F-2a8a7ba65e0b performs an ordered sequence of indirect calls, computed-address memory accesses, and global-state mutations, followed by an unconditional repeating sequence. The supplied representation contains no normal return path.

Application-level purpose is unknown. Repeated clearing and fixed-offset updates suggest initialization or state programming, but this is **inferred intent**, not an interface guarantee. The evidence does not establish a graphics operation, device reset, allocator, serializer, or conventional buffer-processing API.

This contract describes static behavior without correcting suspicious address calculations or assigning semantics to unresolved dependencies. Completion of any described phase is conditional on all preceding calls returning and all preceding accesses succeeding.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit value | No explicit consumption in the represented body. |
| Second | 32-bit value | No explicit consumption in the represented body. |
| Third | Pointer to 16-bit storage | Its numeric address supplies shifted call arguments, store destinations, and truncated store values. |
| Fourth | 16-bit value | Supplies repeated halfword stores in the initial programming phase. |

The first two inputs are not proven semantically irrelevant: incomplete calling-convention information and unresolved dependencies prevent that guarantee.

The third input is not established as an array base. Multiplying its numeric address by 64 is not equivalent to accessing an element at a fixed displacement within its object. A valid pointer to one writable halfword does not establish safety for the represented accesses.

### Implicit inputs and global storage

Execution additionally depends on incoming machine context: a return-address-related value, a byte-sized value used in two early stores, and another value shifted left by four bits for a call argument. Dependencies also supply ordinary results and additional machine outputs used as pointers or integers.

This contract uses these descriptive storage labels:

- **Address-seed global:** read three times before six clearing stores.
- **Reset-write global:** repeatedly assigned zero.
- **Direct-base global:** read directly to form byte destinations; one retained reading also selects a word source.
- **Scratch global:** cleared and sampled at distinct points.
- **Auxiliary-data global:** independently read for two call arguments and a later word-store value.
- **Supervisor global:** assigned a right-shifted dependency result.

These labels distinguish access roles, not proven disjoint objects. Global overlap is explicitly reported in the supplied evidence. In particular, neither the direct-base global’s access width nor its relationship to reset-write storage is resolved.

### Outputs, ownership, and preconditions

There is no represented explicit result or normal return. If execution reaches the terminal phase and every operation continues to complete, it repeats indefinitely.

No direct allocation, release, ownership transfer, or lifetime extension is established. Dependencies have unknown ownership effects; passing an address does not establish either borrowing or transfer.

There is no visible validation. Execution requires executable indirect targets and support for every reached memory access, including low addresses and destinations unrelated to the third input’s ordinary allocation. Alignment requirements, permissions, address-map validity, and null handling remain **documented_only**.

## Behavior

### Widths, arithmetic, and ordering

Direct accesses distinguish bytes, halfwords, and words: 8, 16, and 32 bits respectively. Stores retain only the destination width. A word-to-byte transfer still performs a word source read before retaining its low eight bits for the destination.

Some dependency results are represented as 64-bit quantities whose lower and upper 32-bit portions are consumed separately. Whether these are actual scalar returns or recovered multiple-register outputs is unresolved.

Address arithmetic is predominantly represented with 32-bit quantities. Arithmetic examples below that involve wrapping are conditional on 32-bit bit-vector behavior. The representation does not establish portable semantics for signed overflow, signed left shifts, or pointer-to-integer conversions.

Observable distinctions include:

- Separate global evaluations, even without an intervening call.
- Fresh reads after calls versus values already retained before those calls.
- Repeated writes, even when their destinations and values coincide.
- Source access widths, not merely final stored values.
- Calls between reads and writes, regardless of whether an explicit result is consumed.

Dependency mutations can affect future reads. They must not be treated as retroactively changing a retained snapshot.

### Opening calls and initial halfword programming

The first indirect target depends on incoming return-address-related context. Subsequent targets are derived from represented code-location values. Many call groups obtain a result and pass its fourfold shifted value to a later call.

At two separate points, a dependency result supplies an eightfold-scaled byte destination. The incoming byte-sized machine value is stored there. A subsequent call receives two equal arguments formed by shifting that result left by fourteen bits. The separate results need not select the same destination.

Before the initial halfword sequence, calls receive doubled numeric forms of the third input and an argument derived from the implicit input shifted left by four bits.

The initial direct stores comprise:

- The fourth input at twice a retained pointer’s numeric address.
- A halfword at that retained pointer, containing the low sixteen bits of the third input’s address shifted left by fifteen.
- Eight alternating pairs of stores to destinations formed by multiplying another retained address by 128 and 64.

For those eight pairs, the 128-fold destination receives the fourth input four times, then zero four times. Each store is followed by its corresponding 64-fold store. The first accompanying value is the fifteen-bit-derived halfword; the remaining seven contain the low sixteen bits of the retained address shifted left by seven.

Under bit-vector arithmetic, the fifteen-bit-derived halfword is zero for an even input address and 0x8000 for an odd address. This does not establish that an odd pointer is valid.

### Three address-seed reads and six clearing stores

The representation evaluates the address-seed global **three times before the six stores**:

| Read order | Retained role |
|---|---|
| First | Supplies the seed for the final four stores. |
| Second | Supplies the destination scaled by 32. |
| Third | Supplies the destination scaled by 64, which is written first. |

The six zero-valued halfword stores occur in this order:

1. At 64 times the third reading.
2. At 32 times the second reading.
3. At 1,048,576 times the first reading.
4. At 524,288 times the first reading.
5. Again at 1,048,576 times the first reading.
6. Again at 524,288 times the first reading.

There is no intervening dependency call among these three reads. Nevertheless, replacing them with one read requires an additional stability and access-equivalence assumption. That assumption is not established for overlapping, externally modified, or access-sensitive storage.

### Reset writes and call-mediated halfword transformations

The reset-write global is repeatedly assigned zero, with substantial indirect-call activity between assignments. These stores do not establish a reset operation or guarantee that later overlapping reads return zero.

Subsequent calls exchange zero values, shifted results, and portions of represented 64-bit results. Upper 32-bit portions repeatedly supply values shifted left by sixteen bits.

Halfword destinations include:

- Twice a computed address.
- The computed address itself.
- That address plus its low 24 bits shifted right by fourteen.
- A 256-fold-scaled address, sometimes with a dependency-result displacement.

Values include zero, truncated shifted addresses, and retained values from earlier operations. Some writes repeat at the same destination. Under bit-vector arithmetic, a value formed by shifting left sixteen bits has a zero low halfword; shifting it left another eight bits also leaves a zero low halfword. This arithmetic observation does not remove the associated accesses.

A later clearing region explicitly zeros address-forming quantities before calls and then performs twelve represented zero-valued halfword stores whose destinations all reduce to address zero under the literal arithmetic. No null check or skipped-write behavior is shown.

Afterward, further halfword destinations come from dependency results and additional machine outputs. These are distinct from the explicit zero-derived destinations and must not automatically be treated as null.

### Byte selectors and word-access shapes

A long region alternates calls with byte and word operations. A recurring pattern reads an explicitly unsigned byte, zero-extends it, and writes a byte at that value plus 0x11. For this pattern, destinations lie from 0x11 through 0x110 inclusive.

That bound applies only where the source is established as an unsigned byte. It does not apply automatically to the direct-base global.

Selector source addresses vary: they include scaled retained values plus one and addresses derived from words or dependency outputs. Calls frequently separate an apparent setting write from a later clearing write. The later access often rereads the selector, so the two writes need not target the same byte.

Word destinations commonly have a computed scale followed by offset 0x14. Scales include 4, 8, 16, 512, and larger powers of two. Values include zero, retained scaled values, dependency results, global data, and words read elsewhere.

These are access shapes, not a complete record layout. No allocation extent, array length, record count, or universal object type is established. Some represented word reads can be unaligned; support for those accesses is unknown.

Later sequences write matching bytes first at offset 0x11 and then at offset one of a computed base. Another sequence writes byte 8 at offset 0x11 of a retained base, performs calls, then writes byte 5 at that same offset. Both writes and the intervening activity are observable.

### Direct-base global reads

Three meaningful direct readings must remain separate from reset-write stores and unsigned-byte selector reads:

| Reading | Use and retention |
|---|---|
| Earlier reading | Converted to an unsigned 32-bit value and used as the base of a zero byte store at offset 0x11. The retained value also supplies later call arguments and, after calls, the address of a fresh selector-byte read through a twofold scale plus one. |
| Later reading | Read directly when forming a destination at offset 0x11. The byte stored there comes from a retained scratch snapshot. |
| Following reading | Freshly read after further calls, converted to unsigned 32 bits, and retained. It selects another byte destination at offset 0x11 and, after additional calls, a word-read address at 64 times that retained value. |

The last word read supplies a value subsequently written to a destination formed as four times that value plus 0x14. The retained direct-base value, not a fresh global reading, selects its source address.

The direct-base global’s source width and signedness are unresolved. Explicit conversion to 32 bits at some uses does not prove an eight-bit source, zero-extension everywhere, or the selector destination bound.

### Scratch snapshots and their lifetimes

The scratch global is initially assigned a zero-valued expression. Its later uses require three distinct snapshots:

**First snapshot — retained word-store data.** A scratch read occurs after a dependency-derived word store and before intervening call groups. A later word store, at a dependency-selected fourfold destination plus 0x14, receives this retained reading shifted left by five bits. Changes to the global during those calls do not replace the retained reading.

**Second snapshot — byte data and call arguments.** Much later, the scratch global is explicitly cleared again. Calls follow; a zero word is then stored at a dependency-selected fourfold destination plus 0x14. Only after that store is the scratch global freshly read.

This second snapshot survives further calls. Its low byte supplies a byte write at offset 0x11 from a fresh direct-base-global reading. Calls consume shifted forms, including a two-bit left shift and an unsigned six-bit right shift. After more calls, another fresh direct-base reading selects a byte store containing the low byte of the snapshot shifted right by twenty-two bits. These uses share the retained snapshot, not repeated scratch reads.

**Third snapshot — retained destination.** After further calls, the retained direct-base value selects the sixty-fourfold word source described above. The resulting word is stored at its own fourfold destination plus 0x14. Then a fresh scratch read supplies a destination scale of 33,554,432.

That scaled destination is retained across another call group. A later word store writes the retained word-source value at the scaled destination plus 0x14. Subsequent scratch mutations do not recompute that destination.

These snapshots are neither guaranteed equal nor guaranteed zero.

### Auxiliary-data global and offset-0x44 reads

Four source-read events are distinct:

1. After byte 8 is written at the retained base plus 0x11, the auxiliary-data global is read for a call argument.
2. After substantial call activity and the later byte-5 write, the same global is freshly read for another call argument.
3. Much later, a fresh global reading supplies a 32-bit store at eight times a dependency result plus 0x14.
4. After further calls, a separate 32-bit read from a computed address at offset 0x44 supplies another word store.

For the fourth event, the source displacement is formed by masking the earlier unsigned dependency result to its low thirty bits and shifting right by twenty. Thus, under the represented unsigned arithmetic, that displacement ranges from zero through 0x3FF.

The fourth source address is not necessarily the auxiliary-data global’s address. None of these read values is established equal to any other; calls and intervening writes prevent propagation of an earlier reading without additional evidence.

### Supervisor update and terminal repetition

The supervisor global receives an unsigned dependency result shifted right by eighteen bits, producing a value from zero through 0x3FFF. That retained value also supplies call arguments. Later calls may modify the global.

Before terminal repetition, an address-forming quantity is explicitly zeroed. Consequently, the terminal selector source reduces to numeric address one. The routine reads an unsigned byte there and performs an initial byte write at the selector plus 0x11, using the low byte of a retained fourfold dependency result.

Each terminal iteration contains five indirect calls before its selector reread and byte write, followed by five more indirect calls. The first call uses retained shifted-result data and the previously retained selector shifted left by eighteen bits.

The iteration rereads address one and writes at the newly read selector plus 0x11. The first iteration stores the low byte of the pre-loop retained value shifted right by twenty-two bits. At the iteration’s end, a new fourfold dependency result is retained for subsequent calls, while the source of that twenty-two-bit-shifted store is assigned zero. Later iterations therefore write zero at that point under the represented value flow.

There is no loop-exit condition. Selector reads and dependency calls continue; the destination need not remain constant.

## Side effects

Directly represented effects include indirect calls, computed byte/halfword/word accesses, repeated global clears, retained global snapshots, a supervisor update, and potentially indefinite execution.

Calls may alter memory, globals, ownership, or control flow. Unused explicit results do not make calls dispensable.

No rollback, transaction, synchronization protocol, cleanup guarantee, or explicit error channel is visible. A fault or nonreturning dependency can leave all earlier mutations in place. Repeat invocation, idempotence, concurrency, and reentrancy remain **documented_only**.

## Dependencies

The supplied resolved function identity is F-2a8a7ba65e0b. Other targets lack resolved dependency contracts.

**F-opaque-001** designates the unresolved dependency population for this document only. It is not a claim that every indirect call reaches one function.

Visible interactions include varying argument counts, 32-bit results, represented 64-bit results, and additional machine outputs. Results supply addresses, data, and further call arguments.

Calling conventions, argument preservation, global preservation, memory ownership, release behavior, exceptions, and nonreturning behavior remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Independent address-seed readings

If the three seed reads yield 1, 2, and 3 respectively, the six halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing the first reading for every destination changes the established access trace.

### Repeated programming writes

If the initial programming region is reached, the 128-fold destination receives four fourth-input stores followed by four zero stores, interleaved with eight 64-fold stores. Emitting only the final zero is not equivalent.

### Fresh selector versus retained snapshot

If a selector changes from 7 to 9 across calls, fresh selector reads select destinations 0x18 and 0x1A. Conversely, if the first scratch snapshot is 3 and a dependency later changes the scratch global to 9, its retained five-bit-left-shifted word-store value remains 96.

### Direct-base values are not necessarily bytes

If a direct-base reading evaluates to 0x1000 in a supported environment, its offset-0x11 destination is 0x1011. The unsigned-byte-selector bound cannot reject that destination.

If the retained later direct-base reading is 3, its subsequent word source is address 192, even if calls change the global afterward.

### Distinct auxiliary-data values

If the auxiliary-data global yields different values at its two call-argument reads and its later word-store read, each use consumes its own reading. A computed offset-0x44 word read supplies its own value independently.

### Scratch destination retention

If the third scratch snapshot is 1, its scaled word destination is 0x02000014 under 32-bit arithmetic. Changing the global to 2 during intervening calls does not move that store to 0x04000014.

### Truncation, faults, and repetition

A word source value of 0x123456AB supplies byte 0xAB to a word-to-byte transfer; the source access remains 32 bits.

If address zero rejects halfword stores, execution may stop at the first reached explicit zero-address store without cleanup or terminal-loop entry.

If every operation succeeds and every dependency returns, execution does not normally return. Terminal selector rereads and calls continue indefinitely.

## Uncertainties

The following remain **documented_only**:

- Application purpose, supported callers, and accuracy of the recovered interface.
- Machine overflow semantics, byte order, alignment tolerance, and memory map.
- Actual dependency identities, conventions, preservation rules, and ownership effects.
- Direct-base-global access width, signedness, and overlap relationships.
- Global access sensitivity, external modification, and stability between distinct reads.
- Whether low addresses represent ordinary storage, special mappings, or representation artifacts.
- Whether 64-bit results represent scalars or multiple machine outputs.
- Actual fault, exception, and nonreturning behavior.
- Accuracy and intended role of the terminal loop.
- Synchronization, reentrancy, and repeated-invocation guarantees.

Notices about omitted unreachable regions and overlapping globals limit confidence. They do not establish hidden behavior or justify replacing the represented operations with a more plausible algorithm.

## Evidence

Established static evidence comprises the supplied interface, access widths, ordered calls and stores, three address-seed evaluations, distinct direct-base and auxiliary-data reads, three scratch snapshots with different lifetimes, computed-offset word sources, and unconditional terminal repetition.

Initialization or state-programming purpose is inferred. Memory safety, dependency semantics, global stability, and application-level correctness are not established.

No runtime tests have been performed. Acceptance examples state conditional consequences of the supplied static representation, not observed execution results.
