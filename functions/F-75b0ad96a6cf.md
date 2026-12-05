<!-- Trusted provenance: F-75b0ad96a6cf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-75b0ad96a6cf

## Purpose

F-75b0ad96a6cf performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repeating sequence. The supplied static representation contains no normal return.

The established effects are state mutations rather than production of a caller-visible result. Direct accesses include 8-bit, 16-bit, and 32-bit operations. Many destinations are formed by multiplying numeric address values, not by selecting fields within an established object. Repeated writes and separate global reads are significant parts of the represented behavior.

**Inferred intent:** repeated clearing and fixed-offset accesses are compatible with low-level initialization or device control. They do not establish a particular device, protocol, reset operation, or application purpose.

This contract distinguishes established behavior in the supplied representation, inferred intent, and **documented_only** unknowns. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented width and role | Visible use |
|---|---|---|
| First | 32-bit opaque value | No direct use in the visible body. |
| Second | 32-bit opaque value | No direct use in the visible body. |
| Third | Address in a 32-bit integer domain, also interpreted as a pointer to a 16-bit quantity | Initial call arguments and multiple write destinations. |
| Fourth | 16-bit opaque pattern | Initial halfword writes. |

The absence of direct uses for the first two inputs does not establish their irrelevance to the machine calling convention or unknown dependencies.

The third input is not established as an array, count, buffer descriptor, or bounded object. Its numeric address is scaled by factors including 64 and 128. Accessibility of the original pointed-to location does not establish accessibility of these derived destinations.

### Additional entry state

The body consumes three values outside the explicit input list:

- A represented 32-bit word shifted left by four for an opening call.
- A represented 16-bit value shifted left by five for initial stores.
- A link/control value contributing to the first indirect call target.

Their acquisition, validity, and calling-convention requirements are **documented_only**.

### Outputs, completion, and errors

There is no explicit result value. Although the represented interface has no return value, successful progress through the finite prefix leads to an infinite cycle, not a return.

Every later operation is conditional on earlier calls returning and earlier accesses completing. A nonreturning dependency or fault can prevent all subsequent effects. No status reporting, validation failure result, exception translation, timeout, cancellation, rollback, or recovery path is visible.

Execution requires valid reached call targets, accessible reached addresses, and support for the represented widths and alignment. These requirements include potentially low addresses and address zero. No general null, bounds, or alignment checks are visible.

## Behavior

### Widths and notation

All offsets are byte offsets. **P** denotes the third input’s numeric address; **V** denotes the fourth input’s 16-bit pattern. **S** denotes the low 16 bits of the additional entry halfword shifted left by five.

A halfword store retains the low 16 bits; a byte store retains the low eight bits. An unsigned byte read produces a value between 0 and 255. Represented unsigned word arithmetic operates in a 32-bit domain.

Some address calculations use signed shifts or products. Their exact overflow behavior is **documented_only**; this contract does not impose high-level signed-overflow rules or universally assume machine wraparound. Width consequences stated below apply to the represented fixed-width bit patterns where the calculation produces such a pattern.

The following contract-only names distinguish global locations without assigning semantic meaning:

| Name | Observable role |
|---|---|
| G-seed | Supplies three early reads used for scaled halfword destinations. |
| G-clear | Repeatedly assigned zero. |
| G-work | Assigned zero-derived values and read at three later points. |
| G-address | Read at three points for address calculations. |
| G-fixed | Read twice for call arguments and later for a word store. |
| G-derived | Assigned a shifted unsigned call result. |

These names do not establish distinct, nonoverlapping storage. Global storage widths and overlap relationships remain unresolved.

### Opening calls and 18 halfword writes

Four indirect calls precede the first direct write:

- The first receives twice P and the additional entry word shifted left by four.
- The second has no explicit arguments.
- The third receives twice P in both explicit argument positions.
- The fourth has no explicit arguments.

If these calls return, the following 16-bit stores occur without an intervening visible call:

| Store order | Destination | Stored pattern |
|---|---|---|
| 1 | Twice P | V |
| 2 | P | S |
| 3 | 128 times P | V |
| 4 | 64 times P | S |
| 5–10 | Three pairs: 128 times P, then 64 times P | V, then the low 16 bits of P shifted left by seven |
| 11–18 | Four pairs: 128 times P, then 64 times P | Zero, then the same shifted-P halfword pattern |

Each repeated store is a separate operation. Even if destinations alias, the sequence is not equivalent to one final-value update.

### Three G-seed reads and six clearing stores

After the initial 18 stores, G-seed is read **three separate times**, in this order:

1. A first value is captured for later reuse.
2. A second value forms a destination scaled by 32; that destination is retained.
3. A third value forms the destination of the first clearing store, scaled by 64.

The six 16-bit zero stores then occur in this order:

| Order | Destination source |
|---|---|
| 1 | 64 times the third G-seed read |
| 2 | The retained destination: 32 times the second G-seed read |
| 3 | 1,048,576 times the first, captured G-seed value |
| 4 | 524,288 times that captured value |
| 5 | 1,048,576 times that captured value again |
| 6 | 524,288 times that captured value again |

No visible call separates these reads. That does not establish stable memory or permit merging the reads. A common seed describes all six destinations only under an explicit assumption that all three reads return the same value.

G-clear is assigned zero after these stores. Subsequent call chains interleave additional zero assignments to G-clear with calls accepting zero argument groups, returned words, shifted returned words, and returned words reused in multiple argument positions. A call may alter G-clear or overlapping storage; each explicit zero assignment is a new effect, not an invariant across calls.

### Return-derived halfword transactions

A substantial phase derives addresses from dependency results. Some results are represented as two 32-bit words. An upper result word shifted left by 16 supplies a recurring address **A**.

A secondary destination is A plus the unsigned right shift by 14 of A’s low 24 bits. Distinct transaction forms include:

- Clearing twice A, clearing the secondary destination, writing the low halfword of A shifted left by two at twice A, and writing the low halfword of A shifted left by eight at A.
- Clearing twice A, writing a carried halfword at the secondary destination, clearing twice A again, and then writing at A.
- Writing at twice A and the secondary destination, invoking another call chain, writing at a returned displacement plus 256 times A, and then writing at 256 times A.

The first displaced-store pattern is the low halfword of a masked, right-shifted field shifted left by 15. Later displaced-store patterns are explicitly zero. The paired base-store patterns include A shifted left by eight or ten before halfword truncation.

When A is a represented 32-bit word shifted left by 16, its low halfword is zero. Consequently, the halfword patterns obtained by shifting A left by eight or ten are zero. These facts do not establish valid destinations.

Near this phase’s end, the low 24 bits of another derived address, shifted right by eight, supply further halfword destinations. Additional writes reuse the original address and its upper 16 bits. Four zero stores alternate destinations scaled from those upper bits by 8,388,608 and 4,194,304. G-clear is then assigned zero again.

### Explicit zero destinations and auxiliary addresses

A subsequent phase explicitly zeros working quantities and passes zero-valued arguments through call chains. Twelve following halfword stores have both destination and stored pattern equal to zero in the supplied representation. Repeated pairs remain separate stores, without a visible guard.

Whether address zero is mapped, device-backed, privileged, or an artifact of incomplete recovery is **documented_only**. Null avoidance is not an established property.

Further calls supply another address that receives a zero halfword at twice the address and then at the address itself. Four auxiliary result addresses follow:

- The first three each receive four zero halfword stores, alternating twice the address and the address.
- The fourth receives one such pair.

G-work is then assigned an explicitly zero-derived value.

### Byte-selected accesses and word state

Many later stores select their destination through an unsigned byte read. The read byte’s numeric value plus 17 is the byte-store address, giving an inclusive destination range of 17 through 272. This is not a full-width pointer load.

Associated word reads occur at offsets including +4 and +20. Word-store destinations include four or sixteen times a returned value plus 20, with other scaled forms appearing later. These formulas do not establish a conventional object layout.

Selector sources vary: some use scaled bases plus one; others depend on earlier selector values, doubled or quadrupled results, paired-result upper words, or bases advanced by eight. No single uniform traversal is established.

Calls separate many selector accesses. An unchanged selector-source expression does not justify reuse of its earlier byte value. The later read is fresh, and dependencies or earlier writes may have changed memory.

Two direct byte-write pairs use a common base within each pair and write at +17 before +1. One pair stores the low byte of a word multiplied by 1,024, which is zero as a truncated byte pattern. The other pair stores a separately derived low byte.

Later record-like accesses read a word at a base, another word at base +4, and pass base +12 to calls. They establish neither the field at +8 nor the record’s extent, lifetime, or ownership.

### Ordered G-work and G-address snapshots

The global reads below are distinct operations, not interchangeable references to current global state.

**First G-work snapshot.** After the initial zero-derived assignment and substantial intervening activity, a word store based on an upper call-result word is followed by a G-work read. Its value is captured before another call chain. A later 32-bit store at four times a returned value plus 20 uses **that captured value shifted left by five**. It does not reread G-work at the store.

**First G-address snapshot.** Earlier than the later G-work zero assignment, G-address is read and converted to a represented unsigned address value. A byte at that captured address plus 17 is cleared. The same captured value supplies later call arguments and, after intervening calls, the source address for a fresh selector read at twice the captured value plus one. That selector supplies a selected zero byte store. Mutation of G-address does not replace this already captured value.

**Later G-work zero assignment and second snapshot.** G-work is explicitly assigned zero again. A call chain follows, then a 32-bit zero store at four times a returned value plus 20. **Only after that store** is G-work read again and saved. This second snapshot need not be zero: calls and potentially aliasing stores precede the read.

**Second G-address read.** After further calls, G-address is freshly read to determine a direct byte destination at its value plus 17. The stored pattern is the low byte of the saved second G-work snapshot. This address is not required to equal the first G-address snapshot.

**Third G-address snapshot.** Another call sequence precedes a third G-address read. Its captured value supplies a byte destination at +17; the stored pattern is the low byte of the second G-work snapshot shifted right by 22. Following additional calls, a 32-bit read occurs at **64 times this third captured G-address value**. There is no fresh G-address read for that calculation.

Call results and the saved G-work value continue to supply arguments between these effects. No dependency is assumed to preserve either global.

**Third G-work read and retained destination.** Let Q denote the word read at 64 times the third G-address snapshot. Q is written as a 32-bit value at four times Q plus 20. G-work is then freshly read, and its value multiplied by 33,554,432 forms a retained destination base. After another call chain, Q is stored at that retained base plus 20. The later store neither rereads G-work nor substitutes the second G-work snapshot.

### Direct byte transition and three G-fixed reads

Within the later word-state phase, a word is read from a derived base and shifted left by ten. The byte at that base plus 17 is then set to **8**. G-fixed is read afterward and supplies an argument to the next call chain.

After that chain returns, the same direct byte location is set to **5**. G-fixed is freshly read again for an argument to a separate chain. These two reads need not agree.

Much later, following further word and selector activity, a **third G-fixed read** supplies the 32-bit value stored at eight times a call-derived word plus 20. This read is independent of the two earlier argument reads.

A subsequent call chain precedes a different 32-bit read: its address is a derived field plus **68**, and its result is stored at four times another returned value plus 20. The derived field is obtained by masking a call-derived unsigned word to its low 30 bits and shifting right by 20, yielding 0 through 1,023. Thus the read starts at an address from 68 through 1,091.

This derived-address read is not described as a fourth G-fixed read. Concrete aliasing remains possible if their addresses coincide, but no such equivalence is established.

### Bounded result and terminal cycle

G-derived receives an unsigned 32-bit call result shifted right by 18. The assigned pattern is between 0 and 16,383. A later unsigned shift of that retained bounded value right by 19 is necessarily zero. This is a consequence of the retained result, not a promise about a later global read.

Further calls and word stores precede the terminal cycle. A working index is explicitly zero. A selector byte is read from address 1, and its value plus 17 receives the low byte of a call-derived word shifted left by two.

Each terminal iteration contains two indirect-call groups and a fresh selector read from address 1. The selected destination receives the low byte of a retained unsigned word shifted right by 22.

In the first iteration, that retained word is the pre-cycle shifted call result. At the iteration’s end it is explicitly set to zero. Every subsequent completed iteration therefore writes zero at this particular selected store. The selector remains fresh each iteration, so its destination may change. Other retained arguments continue to be updated from call results. There is no visible exit condition.

## Side effects

Observable effects include ordered reads and writes at three widths, repeated writes, explicit global assignments, separately captured global values, fresh global rereads, and indirect calls with unknown effects.

An earlier stored zero does not constrain a later global read across calls or aliasing writes. Conversely, a captured value remains the operand for its specified later calculation; a fresh read cannot replace it merely because the source global has the same name.

No direct allocation or release operation is identifiable. This does not establish allocation-free dependencies. No ownership transfer, retention permission, borrowing lifetime, or release responsibility can be assigned to a passed address.

Atomicity, reentrancy, thread safety, and idempotence are not established. If execution stops partway through, earlier effects have occurred; no visible rollback reverses them.

## Dependencies

The supplied opaque mapping identifies only **F-75b0ad96a6cf** itself. No outgoing dependency identity is established, and no outgoing call is attributed to that ID without evidence.

All outgoing calls are **documented_only unresolved dependencies**. Their represented roles include consuming argument groups, supplying individual words or paired words, and exposing auxiliary results used as addresses or arguments.

Similar target construction does not establish equal dependency identity. No dependency is assumed to return, preserve globals or selector memory, preserve unspecified machine state, allocate nothing, or own or release passed memory.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Initial order and truncation.** With P = 256, V = 0x1234, and additional entry halfword 3, returning opening calls lead to initial halfword destinations 512, 256, 32,768, and 16,384, storing 0x1234, 0x0060, 0x1234, and 0x0060. The later shifted-P halfword pattern is 0x8000.

2. **Independent seed reads.** If the three G-seed reads return 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one common seed would be incorrect.

3. **Aliasing and repetition.** If P is zero and address-zero stores complete, all 18 initial destinations coincide. All 18 ordered stores still occur.

4. **Selector interpretation.** A selector value of 255 selects byte destination 272. It does not request a pointer load from address 255.

5. **Saved G-work value.** If the first G-work snapshot is 3 and a dependency subsequently changes the global to 7, its specified shifted word store uses 96, not 224.

6. **Later G-work read.** If G-work becomes 9 before its second snapshot, that snapshot supplies byte pattern 9 at the second G-address-derived +17 destination, despite the earlier zero assignment.

7. **Captured address reuse.** If the third G-address snapshot is 4, the later word read uses address 256 even if a dependency subsequently changes G-address to 5.

8. **Retained scaled destination.** If the third G-work read is 1, the later Q store targets 33,554,452. A subsequent global change does not recalculate that destination.

9. **Separate G-fixed values.** The argument reads after byte writes 8 and 5 may yield different values. The much later word store uses its third read. A derived field of 1 makes the subsequent derived-plus-68 read start at 69, independently of those snapshots.

10. **Terminal and interrupted progress.** If two terminal iterations complete, the second selected store writes zero. Changing address 1 between iterations may change the destination. A dependency that never returns removes any requirement to reach later operations.

## Uncertainties

The following remain **documented_only**:

- Complete machine calling convention and function-boundary accuracy.
- Dependency identities, result conventions, and side effects.
- Global storage widths, conversions, overlap, and access volatility.
- Endianness, alignment behavior, and signed-overflow realization.
- Memory mapping, privilege requirements, bounds, ownership, and lifetimes.
- Concurrent or device-driven changes between separate reads.
- Behavior omitted from the supplied representation.
- Domain meaning of offsets, clears, and scaled addresses.

These unknowns do not justify inventing stable globals, null avoidance, validation, recovery, or normal completion.

## Evidence

The supplied static representation supports the access widths, initial 18-store sequence, three ordered G-seed reads, six associated stores, return-derived transactions, selector addressing, three G-work reads, three G-address reads, three G-fixed reads, derived-plus-68 word read, and unconditional terminal cycle.

Accompanying annotations report omitted unreachable regions and overlapping global symbols. They identify interpretation risks, not verified behavior for omitted regions or a complete global layout.

The prior draft and reviewer feedback are not independent behavioral evidence. The distinctions above follow the supplied visible accesses and their data dependencies. No executable, dependency definitions, memory map, calling-convention specification, or runtime observations were supplied. No runtime tests have been performed.
