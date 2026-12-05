<!-- Trusted provenance: F-0c1fc7a3ffcc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0c1fc7a3ffcc

## Purpose

F-0c1fc7a3ffcc performs an ordered finite prefix of indirect calls and memory updates, followed by an unconditional repeating sequence. The supplied representation contains no normal return.

Its established behavior is call dispatch and state mutation. Explicit accesses include bytes, 16-bit halfwords, and 32-bit words. Destinations depend on the address argument, incoming execution state, global reads, memory contents, and dependency results.

**Inferred intent:** repeated clearing and structured address transformations suggest initialization or control-state programming. No device identity, object model, successful initialization condition, or intended memory map is established.

This contract describes static evidence from the supplied representation. It does not elevate annotations, names, or apparent calling conventions into verified executable facts.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the body. |
| Second argument | 32 bits | No explicit use in the body. |
| Address argument | 32-bit numeric address model | Halfword destination, arithmetic input, and call argument. |
| Payload argument | 16 bits | Repeated opening halfword stores. |

Let **A** denote the address argument and **P** the payload. Address multiplication means multiplication of the numeric byte address, not indexing within an established allocation.

### Additional inputs

Visible behavior also depends on:

- Incoming control-link state determining the first indirect call target.
- An incoming 32-bit execution value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for opening halfword stores.
- Secondary dependency-result state used independently of ordinary return values.
- Global storage and memory read during execution.

An interface exposing only the four explicit arguments would omit visible dependencies.

For clarity, this contract assigns descriptive labels to global storage:

| Label | Established role |
|---|---|
| Opening-basis global | Three opening reads, each consumed as a 32-bit value. |
| Clearing global | Repeated zero assignments. |
| State global | Initially cleared, subsequently captured and reread for values and destinations. |
| Selector global | One direct middle-phase read and two separate late-phase reads. |
| Final-result global | Receives a logically right-shifted dependency result. |

These labels do not establish distinct physical allocations, non-overlap, storage widths absent declarations, or ownership.

### Outputs, completion, and preconditions

No returned result, status code, error object, cancellation mechanism, or normal cleanup path is established.

If execution reaches the terminal loop and all reached calls and accesses continue completing, execution remains in that loop indefinitely. Earlier faults or nonreturning dependencies can prevent arrival.

Fault-free execution requires valid reached call targets and supported memory accesses of the represented widths and alignment. The body performs no explicit null, bounds, alignment, or call-target validation. These are conditional execution requirements, not checked input restrictions.

## Behavior

### Width and address rules

Explicit stores retain eight, sixteen, or thirty-two bits according to access width. Represented 64-bit results are sometimes consumed as separate lower and upper 32-bit words.

Address formulas below use numeric byte addresses. No byte order, access atomicity, or packed layout is established. Repeated offsets do not prove a common structure type.

Several signed shifts and multiplications can exceed signed 32-bit range. Their executable overflow semantics remain **documented_only**. Low-bit simplifications below assume truncating 32-bit machine arithmetic; they are not claims of portable signed-arithmetic semantics.

### Opening calls and eighteen halfword writes

Four indirect calls precede the first explicit store:

1. A call receiving twice A and the incoming 32-bit execution value shifted left by four.
2. A call with no explicit arguments shown.
3. A call receiving twice A in both shown positions.
4. Another call with no explicit arguments shown.

No preservation or memory-effect contract is available for these dependencies.

Let **S** be the low sixteen bits of the incoming signed halfword shifted left by five. The uninterrupted opening write sequence is:

| Write positions | Halfword destinations, in order | Values |
|---|---|---|
| 1–2 | 2A, A | P, S |
| 3–4 | 128A, 64A | P, S |
| 5–10 | Three repetitions of 128A, 64A | P, low sixteen bits of 128A |
| 11–18 | Four repetitions of 128A, 64A | Zero, low sixteen bits of 128A |

All eighteen writes are separate represented operations. Aliasing or identical values does not remove earlier accesses.

### Three opening global reads and six clearing stores

Immediately afterward, the opening-basis global is evaluated **three times before the first clearing store**, in this order:

1. A first read captures the value used for the final four clearing destinations.
2. A second read determines and captures the destination scaled by 32.
3. A third read determines the first clearing destination, scaled by 64.

Let **G₁**, **G₂**, and **G₃** denote those successive observations. Six halfword stores of zero then occur at:

| Store order | Destination |
|---:|---|
| 1 | 64G₃ |
| 2 | 32G₂ |
| 3 | 1,048,576G₁ |
| 4 | 524,288G₁ |
| 5 | 1,048,576G₁ |
| 6 | 524,288G₁ |

There is no intervening dependency call in this group. Nevertheless, the representation contains separate reads. Equality of all three observations requires a stability assumption covering those reads; it is not a consequence of their shared storage location.

The clearing global is then assigned zero. Its physical storage width is not established by the supplied declaration information.

### Call-dependent halfword phase

Further clearing-global assignments alternate with indirect calls receiving zeros, previous results, shifted results, and separated words of represented 64-bit results.

Several result chains obtain an upper 32-bit result word and shift it left by sixteen to establish a destination basis **B**. Visible groups include halfword accesses at:

- 2B;
- B;
- B plus the low 24 bits of B logically shifted right by fourteen;
- A subsequent dependency result plus 256B;
- 256B.

The groups are not interchangeable. Calls separate them, and stored values include captured values from earlier groups as well as zeros and narrowed address expressions.

Under truncating arithmetic, B has sixteen zero low bits. Its low halfword, and the low halfwords of B shifted left by eight or ten, are therefore zero. Those simplifications concern stored values, not elimination of accesses.

Later halfword groups consume a narrowed dependency result, use a reduced portion of a basis as another address, and repeat writes at twice a basis followed by zero at the basis. Four further zero stores alternate between destinations scaled by 8,388,608 and 4,194,304 from a captured upper-halfword-derived value. Another clearing-global zero assignment follows.

### Zero-derived and secondary-result clearing

The next phase explicitly establishes zero-valued local state. The shown transformations remain zero despite intervening calls. Twelve halfword stores consequently target numeric address zero under the represented dataflow.

These accesses are unguarded. The address space might support them or fault; neither interpretation is established.

Subsequent calls supply one ordinary result-derived halfword destination and four secondary-result destinations. The ordinary-result group writes zero at twice the destination and then at the destination. The first three secondary-result groups each perform that pair twice; the fourth performs it once.

The state global is then assigned zero. This assignment does not justify treating later reads as zero across intervening dependencies or potentially aliasing writes.

### Byte-directed and word-oriented updates

The long middle phase interleaves call chains with byte and word accesses.

An explicit unsigned-byte selector read produces a numeric destination equal to the byte value plus 17. Such destinations range from 17 through 272 inclusive. Values written include zero, low bytes of word reads, and low bytes of transformed dependency results.

A selector read and its subsequent store form separate accesses. Repeated source expressions do not imply a reusable selector: intervening calls or writes can change the source.

Word stores frequently target scaled values plus 20. Scales include four, eight, sixteen, and larger transformations. Values include captured selectors, shifted results, scaled addresses, zeros, and fresh memory reads. Offset 20 does not establish one shared record layout.

The selector global is read directly once during this middle phase. Its captured value selects a zero-byte destination at that value plus 17 and is subsequently used in calls and arithmetic. This is distinct from reading an unsigned byte through a computed address. The supplied material does not establish that the selector global itself is eight-bit storage; the 17–272 range is therefore not asserted for its direct reads.

### State-global snapshots across calls

The meaningful state-global reads have visible snapshot boundaries:

- **First capture:** after a word store based on an upper dependency-result word, the state global is captured. Calls follow. A later word store at four times a new result plus 20 receives that captured state value shifted left by five. It does not reread the global at the store.
- **Second clearing and capture:** much later, the state global is assigned zero again. Five calls occur, followed by a zero word store at four times the final result plus 20. Only then is the state global captured again.
- **Use of the second capture:** further calls occur before a byte store writes its low byte at a destination selected by a fresh direct read of the selector global. Additional calls precede another byte store using the captured state value logically shifted right by twenty-two and narrowed to eight bits.
- **Further destination read:** after those operations and another call chain, a word is read at 64 times the captured second late selector-global value. That word is stored at four times itself plus 20. The state global is then read afresh and multiplied by 33,554,432 to capture another destination basis. Calls follow before a word store at that captured basis plus 20 receives the earlier word.

Thus the later zero assignment does not determine the second captured value, and neither capture substitutes for the final destination-forming read.

### Separate late selector-global reads

The two late direct selector-global reads are separated by calls:

1. The first supplies the destination for the low-byte store from the second state-global capture.
2. The second is captured later and supplies the destination for the shifted-state byte store.

The second captured selector also supplies the base for the later word read at 64 times its value, after another call chain.

The first destination selector and second captured selector need not agree. The word read uses the second snapshot, not an implicit third direct selector-global read.

### Direct address-68 reads and computed offset-68 read

Three distinct direct word reads use numeric address 68:

1. A computed base is read as a word and shifted left by ten. A byte at that base plus 17 is assigned 8. Address 68 is then read for an argument to the following call.
2. After intervening calls, the same base-plus-17 location is assigned 5. Address 68 is read again for another call argument.
3. Much later, address 68 is read again as the source of a word store at eight times a dependency result plus 20.

These are independent observations. No stability across the calls or intervening writes is established.

A later word store instead reads from a **computed address with offset 68**. Its address is 68 plus the result of masking a captured 32-bit dependency result to its low thirty bits and logically shifting right by twenty. The added quantity ranges from zero through 1,023 under bit-vector arithmetic. This read is not necessarily at numeric address 68 and must not reuse any preceding direct-address observation.

### Other late accesses and global update

Other visible operations include:

- Paired direct byte writes at base-plus-17 and base-plus-1.
- The successive values 8 and 5 at one captured base-plus-17 location, separated by calls.
- Word reads at offsets zero and four from computed bases.
- Passing an address twelve bytes beyond a computed base to dependencies.
- Supplying the constant 100,663,296 at one call site.
- A direct byte store at a scaled result plus 28.

No ownership, capacity, device-address, or record-format meaning is established for these relationships.

A dependency result is logically shifted right by eighteen and assigned to the final-result global before further calls. Its represented value has at most fourteen significant bits; physical destination width remains unresolved.

### Terminal loop

Before the loop, zero-valued local state makes the selector source numeric address 1. An unsigned byte is read there, and the low byte of a captured result shifted left by two is written at selector-plus-17.

Each iteration contains:

- Five ordered calls before a fresh unsigned-byte read at address 1.
- A byte store at that selector plus 17.
- Five further ordered calls producing the shifted result used by the next iteration.

The first iteration stores the low eight bits of the previously captured unsigned 32-bit value logically shifted right by twenty-two. That source state is explicitly set to zero at the iteration’s end. All subsequent loop byte stores therefore write zero under the shown dataflow.

The first call of each iteration also receives the current shifted result and the previously captured selector shifted left by eighteen. The fresh selector read later in the iteration need not match that earlier selector.

There is no loop exit or normal return.

## Side effects

Explicit writes affect halfword, byte, word, and globally labelled storage. Destinations may alias each other, globals, dependency-accessible memory, or special-purpose memory.

Captured values survive as represented local data across calls; global and memory contents do not thereby become stable. Fresh reads must remain distinct from captured snapshots.

No rollback, transactional boundary, restoration, or checked error path appears. A fault or nonreturning call can leave any completed prefix of effects visible.

No explicit allocation, release, ownership transfer, locking, or resource-acquisition operation is established. This does not imply that dependencies lack such effects. Passing an address establishes neither borrowing nor transfer of ownership.

## Dependencies

F-0c1fc7a3ffcc is the only supplied opaque function ID. All other calls are unresolved indirect dependencies; no additional function identity is available.

Visible dependency interfaces include no shown arguments, one through four shown arguments, 32-bit results, represented 64-bit results, and secondary result state.

Repeated target-calculation patterns or interface shapes do not establish identical dependencies.

Target resolution, hidden arguments, calling convention, preservation rules, ownership, synchronization, failure behavior, and whether each dependency returns remain **documented_only**. No dependency is assumed to preserve globals or memory.

## Acceptance examples

These are conditional static examples, not executed tests.

### Distinct opening global observations

If the three opening-basis reads observe 1, 2, and 3 respectively, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Replacing them with destinations derived from one observation is unacceptable.

If the global remains stable throughout all three reads, a single common numeric value describes the destinations, but the three represented reads remain separate.

### Opening width and aliasing

With an incoming signed halfword of −1 and truncating shift behavior, the store at A receives 65,504 as a halfword.

If A is zero and address zero supports halfword writes, all eighteen opening destinations coincide, but every write still occurs. An inaccessible address does not produce an established clean rejection.

### Captured state versus later mutation

If the first state-global capture observes 3 and a dependency later changes the global to 9 before the associated word store, that store receives 96 under truncating arithmetic, not 288.

If a dependency changes the state global after its later zero assignment but before the second capture, the capture observes the changed value.

### Different late selectors

If the second state capture is 0x00C000AB, the first late selector-global read is 4, and the second is 9, the corresponding stores write 171 at address 21 and 3 at address 26. The subsequent scaled word read uses address 576 from the second selector snapshot.

These conditions do not require either selector-global observation to remain stable afterward.

### Independent address-68 observations

If the three direct word reads at address 68 observe 11, 22, and 33, the two relevant call arguments receive 11 and 22, while the later word store receives 33.

If the subsequent offset calculation contributes 5, its source read is at address 73, independently of all three direct reads.

### Byte selectors and repetition

An explicit unsigned-byte selector of 255 selects address 272; a later value of zero selects address 17. Intervening dependencies may redirect subsequent stores.

If the terminal loop is reached and dependencies keep returning, execution never returns normally. Its first recurring store uses the captured shifted value; later recurring stores write zero while rereading address 1.

## Uncertainties

The following remain **documented_only**:

- Whether the represented entry boundary and four-argument interface match executable reality.
- Overflowing signed-arithmetic semantics.
- Endianness, alignment requirements, and access atomicity.
- Undeclared global storage widths and overlap relationships.
- Validity and purpose of low-address accesses.
- Dependency identities, contracts, and secondary-result interpretation.
- Concurrent, interrupt-driven, or reentrant behavior.
- Whether accesses target ordinary memory or externally observable control storage.

These uncertainties do not erase explicit read order, snapshot boundaries, access widths, or visible write relationships. No successful initialization state or allocation lifetime is inferred.

## Evidence

**Established static evidence:** the supplied representation shows the opening write sequence, three ordered opening-basis reads, separate state-global snapshots, three direct selector-global reads, three direct address-68 word reads, a distinct computed offset-68 read, repeated calls and writes, and an unconditional terminal loop.

**Inferred intent:** initialization or control-state programming is plausible but is not an acceptance requirement.

**Evidence limits:** source annotations and naming are untrusted contextual data. No independent dependency definitions, executable inspection, or runtime observations were available. No runtime tests have been performed.
