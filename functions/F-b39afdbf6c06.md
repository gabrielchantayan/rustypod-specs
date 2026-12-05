<!-- Trusted provenance: F-b39afdbf6c06; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b39afdbf6c06

## Purpose

F-b39afdbf6c06 performs an extended sequence of indirect calls, calculated-address memory accesses, and global updates, followed by an unconditional repeating call-and-write cycle.

The established behavior is an ordered trace, not an application-level operation with a demonstrated success condition. Initialization, device programming, and dispatch are possible interpretations, but remain inferred intent.

No normal return appears. If execution reaches the terminal cycle and its operations continue completing, execution continues indefinitely.

## Interface

### Explicit inputs

| Argument position | Represented width or interpretation | Visible use |
|---|---|---|
| First | 32-bit opaque value | No explicit reference in the supplied body. |
| Second | 32-bit opaque value | No explicit reference in the supplied body. |
| Third | Apparent 32-bit address, displayed as pointing to a signed 16-bit quantity | Used numerically in address calculations and directly as a halfword-store destination. |
| Fourth | 16-bit opaque value | Repeated opening halfword stores. |

The third argument does not establish an array, element count, contiguous record, or owned allocation. Its numerical address is multiplied and shifted. A valid two-byte object at the original address is insufficient for safe execution.

The first two arguments are explicitly unused in the displayed body. Whether they influence dependencies through an incompletely represented calling convention remains **documented_only**.

### Additional entry-state inputs

The opening operations also consume:

- An incoming machine word, shifted left by four for the first call.
- An incoming signed 16-bit quantity, shifted left by five and narrowed for stores.
- Incoming control state from which the first indirect target is calculated.

Their origins, validity requirements, and calling-convention roles are unknown.

### Outputs, errors, and ownership

There is no explicit return value, status result, cancellation parameter, or output-length interface. Observable outputs comprise indirect calls, byte/halfword/word stores, global updates, and continued execution.

Every reached memory access and indirect target must be valid in the execution environment. This includes numerical addresses zero, one, and 68, as well as potentially wrapped calculated addresses.

No allocation, release, ownership transfer, or lifetime extension is established. Dependency-produced addresses must not be treated as owned allocations. Dependencies may alter globals or memory subsequently accessed here; their preservation and ownership contracts are unavailable.

No explicit validation, dependency-result failure test, rollback, or recovery path appears. A fault or nonreturning dependency can leave any already completed prefix of effects observable.

## Behavior

### Widths, arithmetic, and storage vocabulary

The representation exposes 8-bit byte, 16-bit halfword, and 32-bit word accesses. Apparent addresses and most arithmetic operands are 32-bit. Some dependency results are represented as 64-bit quantities whose lower and upper 32-bit portions are consumed separately.

Byte and halfword stores retain the low eight and sixteen bits respectively. Unsigned right shifts insert zeros. Masks preceding shifts restrict the contributing bits and must not be omitted.

Address multiplication is numerical, not element indexing. Twice an address means twice its numerical value, not an advance by two bytes.

Exact semantics of signed overflow and signed left shifts remain **documented_only**. Arithmetic examples requiring wraparound explicitly assume 32-bit truncation. Byte order, alignment requirements, memory-map behavior, and hardware atomicity are unknown.

The following descriptive storage names identify roles, not original symbols or established data structures:

| Storage role | Established use |
|---|---|
| Opening address global | Three opening reads, consumed as 32-bit address-generating values. |
| Repeated-clear global | Assigned zero between several call/store phases. |
| Payload global | Initially assigned zero; later captured, cleared again, and freshly read twice more. |
| Address-supplying global | Three distinct later reads supplying numerical bases. |
| Shifted-result global | Receives an unsigned dependency result shifted right by 18. |
| Word at address 68 | Independently loaded for two call arguments and a later word store. |

These roles do not prove that storage regions are disjoint. Global declarations and overlap relationships are not independently established.

### Opening calls and halfword stores

Four indirect invocations precede the first explicit store:

- F-unknown-0001 receives the third argument’s doubled numerical address and the additional incoming word shifted left by four.
- F-unknown-0002 has no displayed arguments.
- F-unknown-0003 receives the doubled address in both displayed argument positions.
- F-unknown-0004 has no displayed arguments.

Assuming completion of those calls, the halfword-store sequence is:

| Destination | Stored value |
|---|---|
| Twice the third argument’s numerical address | Fourth argument |
| Original address | Incoming signed quantity shifted left by five, narrowed to 16 bits |
| Original address multiplied by 128 | Fourth argument |
| Original address multiplied by 64 | Same narrowed entry-state value |
| Destinations multiplied by 128, then 64 | Three successive pairs: fourth argument, then the original address shifted left by seven and narrowed to 16 bits |
| Destinations multiplied by 128, then 64 | Four successive pairs: zero, then that same address-derived halfword |

All repetitions are observable store events, including stores that repeat an existing value.

The opening address global is then read **three separate times before any of the next six stores**:

1. The first read is captured for the final four stores.
2. The second read determines the destination multiplied by 32.
3. The third read determines the destination multiplied by 64.

The six halfword zero stores occur in this order:

| Store position | Numerical destination |
|---|---|
| First | Third read multiplied by 64 |
| Second | Second read multiplied by 32 |
| Third | First read multiplied by 1,048,576 |
| Fourth | First read multiplied by 524,288 |
| Fifth | First read multiplied by 1,048,576 |
| Sixth | First read multiplied by 524,288 |

There are no displayed calls between these three reads. Nevertheless, the represented reads are distinct; replacing them with one snapshot changes the access trace and can change destinations if the environment supplies different values.

### Repeated clearing and dependency-result processing

The repeated-clear global is assigned zero after the opening global-derived stores. Further zero assignments separate later groups.

The intervening indirect calls have materially different displayed interfaces. Some receive multiple zeros; others receive earlier results and shifted versions of those results. Some consume both halves of represented 64-bit results. Additional result-state values are also used despite lacking complete formal signatures.

There is no explicit success/failure branch on these results. Results instead become arguments, addresses, displacements, and stored values.

### Derived-address halfword phase

A long middle phase writes halfwords through dependency-derived numerical addresses. Recurring destination relationships include:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- The base multiplied by 256.
- That multiplied base plus a dependency-produced displacement.

These relationships do not establish a contiguous record.

One early group writes zero at twice a derived base, then zero at its masked-offset destination, then overwrites the doubled destination with the low halfword of the base shifted left by two, then writes the low halfword of the base shifted left by eight at the base itself.

Later groups carry captured halfwords across calls and write them at masked-offset destinations. Other groups write at displacement-adjusted destinations before writing at the corresponding multiplied base. Several destinations receive repeated writes.

Many bases originate by shifting a 32-bit quantity left by sixteen. Under 32-bit truncation, their low sixteen bits are zero; subsequent left shifts followed by halfword narrowing can therefore produce zero. This does not permit omission of the stores.

The phase also includes stores through bases derived from masked or upper address portions, followed by repeated paired zero stores.

### Explicit zero-address stores and returned-address stores

A later group calculates destinations from quantities explicitly assigned zero. The displayed dataflow yields twelve successive halfword zero stores at numerical address zero before the next global clear and call group.

These are writes, not null checks. They may be accepted, affect special storage, or fault. No recovery is shown.

Subsequent dependencies supply apparent addresses, including additional result-state addresses outside complete formal interfaces. Halfword zero stores target those addresses and their doubled numerical values, with several pairs repeated. Ownership and lifetime remain unknown.

### Byte-selected writes and word-state processing

The next phase repeatedly combines dependency chains with byte and word accesses.

A common byte relationship reads an unsigned selector byte from a calculated address, then writes a byte at the selector’s numerical value plus 17. Such destinations range from 17 through 272 inclusive. This is not evidence of an object-table lookup.

Other byte stores use full numerical bases plus 17 directly. They are not restricted to that range.

Payloads include zero, low bytes of shifted dependency results, low bytes of loaded words, and bytes extracted by masked or unsigned right shifts. Selector addresses can be reread after intervening calls; an earlier selector is not an indefinitely reusable destination.

Word stores frequently use calculated bases plus 20. Their bases include dependency results scaled by four, sixteen, and other factors. Stored values include zero, scaled results, captured values, and freshly loaded words.

Visible record-like accesses include word loads at offsets zero and four, with the address at offset twelve passed later to dependencies. These establish access offsets, not field meanings, aggregate size, or ownership.

Consecutive byte stores at offsets 17 and one sometimes use the same captured byte. Elsewhere, a byte at offset 17 is assigned eight and later five, with dependency calls between those states.

### Payload-global snapshots and fresh reads

The payload global is initially assigned zero after the returned-address halfword phase, before the extended byte/word-processing phase. That assignment does not establish the values of its later reads.

Its meaningful later read boundaries are:

1. **Early snapshot before a dependency sequence.** After a result-derived word store, the payload global is read and captured. Two indirect calls occur, followed by another five-call group. The captured value shifted left by five is then stored at a new dependency-derived base plus 20. The global is not reread for that payload. Changes made by intervening dependencies do not replace the captured value.

2. **Later clear, then fresh snapshot.** Much later, the payload global is assigned zero again. Five indirect calls follow; their final result determines a word-zero store at four times that result plus 20. Only after that word store is the payload global freshly read.

   This new snapshot survives further calls. After five more calls, its low byte is stored using a fresh read of the address-supplying global. It also supplies shifted arguments to later dependencies, including a left shift by two and an unsigned right shift by six. After another intervening dependency sequence, its unsigned right shift by 22 supplies another byte payload. These uses refer to the captured snapshot, not fresh payload-global reads.

3. **Fresh destination-generating read.** After that second payload-derived byte write and five further calls, a word is loaded from 64 times the captured address-supplying value. The loaded word is stored at four times its own value plus 20. The payload global is then read again. This fresh value, multiplied by 33,554,432, determines a later word-store base.

   Five calls intervene before the loaded word is stored at that captured base plus 20. The destination calculation must not be replaced by the earlier payload snapshot or by the prior zero assignment.

### Address-supplying-global read boundaries

Three distinct reads of the address-supplying global are visible:

- **Earlier zero-byte write:** a fresh read supplies a numerical base for a byte-zero store at base plus 17. That captured value is subsequently passed through calls and later used to locate a selector byte at twice its value plus one.
- **Later low-payload-byte write:** following the later payload-global snapshot and five calls, the address-supplying global is read again. Its value supplies the destination for the snapshot’s low byte at base plus 17. This is not reuse of the earlier address read.
- **Later shifted-payload-byte write and scaled load:** after intervening calls, the address-supplying global is freshly read a third time. The low byte of the captured payload shifted right by 22 is written at this new base plus 17. Five further calls occur before a word is loaded from 64 times this same captured base.

The third address read is reused for the scaled word load; the global itself is not reread for that load. Conversely, none of these three address reads may be merged across the intervening calls.

Its original storage width is **documented_only**. Values are used in 32-bit numerical calculations; no unsigned-byte destination bound follows.

### Independent reads at numerical address 68

The word at address 68 is not a demonstrated constant.

- After the direct byte assignment of eight, a fresh word read at address 68 supplies a call argument.
- Five calls later, after the direct byte assignment of five, another fresh read at address 68 supplies a subsequent call argument.
- Much later, after additional byte/word operations and dependency chains, a third independent read at address 68 supplies a word store at eight times a dependency result plus 20.

A subsequent access reads a word at address 68 plus a masked, shifted displacement derived from a dependency result. Calls separate this displaced read from the third direct read. It is a distinct access, even if its calculated displacement happens to be zero.

No direct read may be replaced by an earlier captured value merely because the numerical address matches.

### Final global update and terminal cycle

Near the end, an unsigned 32-bit dependency result shifted right by 18 is stored in the shifted-result global and forwarded to later calls. Its range is therefore zero through 16,383 under the represented width. A separate later result undergoes the same shift without another displayed assignment to that global.

Further selector-based byte stores and result-derived word stores precede the terminal cycle.

Immediately before that cycle:

- A scalar contributing to the selector address is zero, making the selector address numerically one.
- A dependency result shifted left by two becomes the working word.
- The byte at address one is read.
- The working word’s low byte is written at that selector value plus 17.
- A separate retained payload initially equals the working word.

Each cycle performs five indirect calls, whose first invocation receives the working word and the previous selector shifted left by 18. It then rereads the byte at address one and writes the low byte of the retained payload shifted right by 22 at the newly selected address plus 17.

Five further calls follow. Their first invocation receives the preceding result shifted left by two; their final result, shifted left by two, becomes the next working word. The retained payload is then set to zero.

Thus the first cycle can write a nonzero extracted payload byte. Every later completed cycle writes zero at its corresponding payload-write point. The selector remains freshly read on every cycle.

There is no visible exit condition.

## Side effects

Observable behavior includes access widths, repeated accesses, snapshot boundaries, and placement of calls between effects—not only final contents.

Aliasing can make earlier stores affect later reads. Dependencies can alter subsequently read storage. A captured value remains distinct from a fresh read, even when both originate from the same global.

No synchronization, transaction, rollback, interrupt exclusion, or atomic publication mechanism is established. Representation-level ordering does not establish hardware barriers or atomicity.

The relative order of independent operand loads within a single represented expression is not generally established. Explicitly separated reads, stores, and call boundaries described above remain distinct.

## Dependencies

F-unknown-0001 through F-unknown-0004 designate the opening invocation positions. F-unknown-0005 onward may designate subsequent unresolved invocation positions in execution order. These are opaque documentation IDs, not resolved implementation identities; different positions may reach the same implementation.

Only F-b39afdbf6c06 has a supplied resolved identity.

Dependency targets are computed indirectly. The first depends on incoming control state; later targets use calculated control addresses. Argument counts and result interpretations vary.

Dependency identities, true signatures, additional result-state conventions, global clobber sets, ownership effects, and return guarantees are **documented_only**. Apparent roles do not establish standard-library or device-service semantics.

## Acceptance examples

These are conditional static expectations, not executed tests.

### Opening address scaling

If the third argument’s numerical address is 512, the fourth argument is 0xABCD, and the incoming signed quantity is three, the first stores are:

- 0xABCD at address 1,024.
- 96 at address 512.
- 0xABCD at address 65,536.
- 96 at address 32,768.

The later address-derived halfword is zero because 512 shifted left by seven is 65,536, whose low sixteen bits are zero. Repeated pairs remain required.

### Three opening global reads

If the opening address global’s successive reads yield two, three, and five, the six halfword-zero destinations are:

320; 96; 2,097,152; 1,048,576; 2,097,152; 1,048,576.

Using the first read for all six destinations would be incorrect.

### Captured payload versus fresh payload

If the early payload snapshot is three and a dependency subsequently changes the global to seven, the later shifted-payload word store uses 96, not 224, assuming defined arithmetic.

After the later clear, if dependencies or the intervening word store make the fresh payload read yield nine, subsequent uses of that snapshot consume nine—not the earlier zero.

### Fresh address read, then retained address

If the third address-supplying read yields ten, its byte destination is 27. After five calls, the scaled word load uses address 640 even if a dependency has since changed the global. A replacement that rereads the global for that load changes behavior.

### Independent address-68 reads

If dependencies change the word at address 68 between its two call-argument uses, the second argument consumes the newly read word. The later store also consumes its own fresh read.

### Selector bounds and terminal transition

A selector byte of 255 selects address 272.

Under 32-bit truncation, an initial terminal payload of 0x12C00000 yields extracted byte 0x4B. If the first cycle rereads selector seven, it writes 0x4B at address 24. If the next cycle rereads selector nine, it writes zero at address 26.

### Invalid low-address storage

If address zero rejects halfword stores, execution need not reach the later byte-processing phase. No explicit recovery or rollback is shown.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete entry convention.
- Origins and validity of additional incoming state.
- Dependency semantics, signatures, preservation, and return behavior.
- Whether represented 64-bit results are true wide returns or paired result state.
- Signed-overflow and signed-shift semantics.
- Original global widths where not independently established.
- Global overlap, pointer validity, ownership, and lifetime.
- Alignment, byte order, memory mapping, and atomicity.
- Environmental changes between distinct reads.
- Reachability and any behavior absent from the supplied representation.

Low-address writes and repetition do not justify repairing the function into a conventional initializer.

## Evidence

Established static evidence comprises explicit argument uses, additional consumed entry state, calculated indirect calls, access widths, repeated stores, three opening global reads, later snapshot/reread boundaries, independent address-68 reads, and the unconditional terminal cycle.

Application-level intent is inference only. Embedded comments, prior prose, and reviewer feedback are not independent evidence of runtime behavior.

No runtime tests, traces, or implementation checks have been performed.
