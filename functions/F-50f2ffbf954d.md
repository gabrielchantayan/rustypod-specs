<!-- Trusted provenance: F-50f2ffbf954d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-50f2ffbf954d

## Purpose

F-50f2ffbf954d performs an extended, ordered sequence of indirect calls and direct memory accesses, then enters an unconditional repeating call-and-byte-write cycle. The supplied representation contains no reachable normal return.

The established behavior is the sequence of calls, reads, writes, and width-dependent transformations. Initialization or device-control activity is **inferred intent**, not an interface guarantee. No device, protocol, successful completion condition, or error-reporting convention is established.

This contract distinguishes:

- **Established static evidence:** explicitly represented operations and their data dependencies.
- **Inferred intent:** possible domain interpretations, excluded from acceptance requirements.
- **documented_only:** unresolved behavior requiring dependency implementations, platform information, or execution evidence.

Every later operation is conditional on preceding accesses completing and preceding indirect calls returning normally.

## Interface

### Positional inputs

| Input | Represented width | Established use |
|---|---|---|
| First | 32 bits | No explicit use in the represented body |
| Second | 32 bits | No explicit use in the represented body |
| Third | Pointer to a signed 16-bit quantity; repeatedly converted to a 32-bit integer | Direct halfword-write address and numeric basis for scaled addresses and call arguments |
| Fourth | 16 bits | Payload for five early halfword writes |

The third input does not establish an array or allocation layout. Multiplying its numeric address produces other numeric addresses, not demonstrated element offsets. No initial read through that pointer is shown.

The first two inputs are unused in the represented body; their relevance to an underlying calling convention remains **documented_only**.

### Additional entry state

The body also consumes:

- A register-carried 32-bit value shifted left by four for the first call.
- A register-carried signed 16-bit value shifted left by five for early stores.
- An entry control-state value used to derive the first indirect-call destination.

The four positional inputs therefore do not establish a complete standalone invocation interface.

### Output and preconditions

No return value or normal completion is represented. Observable outputs consist of direct memory modifications and dependency interactions.

Execution requires accessible destinations at each represented width, executable indirect-call targets, compatible calling conventions, and usable dependency results. Platform alignment requirements must also be satisfied. No explicit validation, null rejection, result-based error branch, or recovery path enforces these conditions.

For clarity, this contract uses descriptive labels for global storage:

- **Address-seed global:** read before an early six-store group.
- **Repeated-clear global:** receives five explicit zero assignments.
- **Twice-cleared global:** receives two explicit zero assignments and has three later read boundaries.
- **Direct-selector global:** its value directly selects byte-write destinations.
- **Shift-result global:** receives a dependency result shifted right by 18.

These labels identify observed roles, not independent allocations, ownership, or nonoverlapping storage. Global widths are 32 bits where explicitly established by the representation; the declaration and access width of the direct-selector global are **documented_only**.

## Behavior

### Widths, arithmetic, and ordering

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Halfword stores retain the low 16 payload bits; byte stores retain the low eight. Unsigned right shifts introduce zeros.

Some dependency results are represented as 64-bit quantities and split into low and high 32-bit words. This establishes extraction of result bits, not memory endianness or an ownership relationship.

Address calculations use represented 32-bit quantities. Under a 32-bit machine-word interpretation, multiplication and left shifts retain the low 32 bits. Exact original signed-overflow semantics remain **documented_only**.

Consequences under that interpretation include:

- A word shifted left by 16 has a zero low halfword.
- Further left shifts cannot make that low halfword nonzero.
- Shifting an unsigned word right by 18 yields at most `0x3FFF`; shifting that result right by 19 yields zero.
- Masking a word to 30 bits, shifting right by 20, then left by 15 and narrowing to 16 bits retains only one extracted bit, in halfword bit 15.

Repeated accesses remain separate operations even when addresses or payloads coincide. Calls between accesses may change globals or addressed memory. A captured value remains a data-flow input to its later represented use; that does not establish that its source memory remains unchanged.

### Entry calls and input-derived writes

Four indirect calls precede the first direct write. Their represented arguments include twice the third input’s numeric address and the additional entry word shifted left by four. The third call receives the doubled input address in both explicit argument positions. The second and fourth calls have no explicit arguments shown.

Let the third input’s numeric address be the **input address** and the fourth input the **input halfword**. The initial stores occur in this order:

1. Input halfword at twice the input address.
2. Low halfword of the additional signed entry quantity shifted left by five, at the input address.
3. Eight alternating pairs at 128 times and 64 times the input address.

In the alternating pairs, the scale-128 destination receives the input halfword four times, then zero four times. The scale-64 destination receives the shifted entry quantity once, then the low halfword of the input address shifted left by seven seven times.

These are 18 separate halfword writes. Aliasing does not remove their ordering.

### Three address-seed reads and six zero stores

The next group contains **three separate reads** of the address-seed global before its first store:

- The first read is saved for four later destinations.
- The second read forms the scale-32 destination.
- The third read forms the scale-64 destination.

The six halfword-zero destinations, in order, are:

| Store | Destination |
|---|---|
| 1 | 64 times the third read |
| 2 | 32 times the second read |
| 3 | 1,048,576 times the first read |
| 4 | 524,288 times the first read |
| 5 | 1,048,576 times the first read |
| 6 | 524,288 times the first read |

No intervening indirect call is represented among these reads and stores. Nevertheless, the evidence establishes three read operations, not one shared snapshot or an atomic observation of the global.

### Call chains and halfword regions

The repeated-clear global receives five explicit zero assignments across the pre-cycle path. Dependencies occur between those assignments; none establishes that the global remains zero.

Call chains consume zero arguments, ordinary result words, paired results, shifted words, and additional returned register state. No visible branch checks a result for success before its subsequent use.

A substantial middle region derives address bases from high result words shifted left by 16. Recurring halfword destinations include:

- Twice a base.
- The base plus its low 24 bits shifted unsigned right by 14.
- The base itself.
- 256 times the base.
- A dependency-produced offset plus 256 times the base.

These expressions are numeric address transformations, not demonstrated structure fields.

Early groups write repeatedly at twice a base, at the adjusted base, and at the base. Later groups write at twice and adjusted bases, invoke dependencies, then write at offset-plus-scaled and scaled destinations. Payloads include explicit zeros, narrowed shifted bases, and the single-bit halfword extraction described above. Several apparently substantial shifts therefore produce zero halfwords.

A later uninterrupted group performs **12 halfword-zero stores at numeric address zero** because its represented address-producing quantities have been explicitly reduced to zero. No dependency call intervenes within that group. Whether these accesses complete, fault, or reflect an incomplete execution representation is **documented_only**.

A subsequent clearing region uses one ordinary returned address and four additional returned register-carried addresses. The ordinary address receives zero stores at twice the address and at the address. Each of the first three additional addresses receives that ordered pair twice; the fourth receives it once. No address validation is shown.

### Byte selection and word propagation

The long byte-update region interleaves dependency calls with:

- Unsigned byte reads used to select byte destinations.
- Byte writes at a selected value plus `0x11`.
- Direct byte writes using full-width computed bases.
- Word reads and writes, frequently at computed bases plus `0x14`.

An explicitly byte-read selector ranges from zero through 255, so its destination plus `0x11` ranges from `0x11` through `0x110`. That bound does **not** apply to full-width computed bases or automatically to the direct-selector global.

Many updates write a payload, invoke dependencies, then write zero or another extraction. Some later writes reread the selector source. They need not target the earlier destination.

Word stores include zero, captured selectors, scaled results, earlier captured words, and freshly read memory. Different scales accompany the recurring `0x14` offset; no common record type is established.

Two later groups access a word at a computed base and another at base plus four. Their data supplies selector calculations and byte payloads, while base plus 12 is passed to dependencies. These accesses establish only that partial layout.

### Two direct paired-byte groups

After earlier selector-based updates and word propagation, two groups each perform two direct byte writes without an intervening dependency call within the pair:

| Group | Base and captured payload | Ordered destinations |
|---|---|---|
| First | Base is a separately read word; payload is the captured low byte of an earlier word-derived quantity multiplied by 1,024 | Base plus `0x11`, then base plus one |
| Second | Base is 128 times a captured dependency result; payload is the captured low byte of an earlier dependency result shifted left by three | Base plus `0x11`, then base plus one |

Each pair uses the same captured payload for both writes. Calls separate the two groups.

Under 32-bit machine-word arithmetic, the first pair’s payload is zero because multiplication by 1,024 clears the low eight bits. The second pair’s payload is not generally zero. Neither pair uses a byte read to select its destination.

### Three snapshots of the twice-cleared global

The twice-cleared global’s assignments and reads have distinct timing:

1. **First assignment:** an explicit zero occurs before the long byte-update region.
2. **First snapshot:** much later, after the paired-byte groups and a computed word store, the global is read. Dependencies then run. A subsequent word store at four times a dependency-produced address plus `0x14` receives this snapshot shifted left by five.
3. **Second assignment:** after further calls, writes, and the two partial-layout groups, the global is explicitly zeroed again.
4. **Second snapshot:** five dependency calls and a computed word-zero store follow that assignment. The global is then read again, before another call chain. This captured word later supplies a low-byte payload and a right-shift-derived byte payload.
5. **Third snapshot:** after additional calls, selector-directed writes, a scale-64 word read, and a word store, the global is read again and multiplied by `0x2000000`. After further calls, that captured scaled destination plus `0x14` receives an earlier captured word.

Neither later snapshot can be replaced with zero or with an earlier snapshot. Dependencies and potentially overlapping storage prevent such substitution.

### Three reads of the direct-selector global

This global is read at three distinct points:

1. In the long byte-update region, its first captured value selects a zero-byte write at value plus `0x11`. That capture also supplies later call arguments and a doubled-address byte-selector calculation.
2. After the twice-cleared global’s second snapshot and intervening calls, a fresh direct-selector read selects a byte write containing the low eight bits of that second snapshot.
3. After further calls, another fresh read selects a byte write containing the low eight bits of the same captured word shifted unsigned right by 22.

The third selector capture is also retained across five further dependency calls. A word is then read at **64 times that captured selector**, without rereading the direct-selector global. The resulting word is stored at four times its own value plus `0x14` and propagated into later operations.

Thus, the three global reads are separate observations, while the final capture has two distinct uses: a byte destination and a later scale-64 word-read address.

### Numeric address `0x44` and later direct byte write

The word at numeric address `0x44` is read separately on three occasions:

- After a direct byte store of eight, it supplies an argument to a dependency.
- After intervening calls and a direct byte store of five to the same byte location, it is read again for another dependency argument.
- Much later, following additional calls and memory updates, it is read again for a word store at eight times a dependency result plus `0x14`.

These are not one captured value. A subsequent word read at an extracted quantity plus `0x44` is another access; its address equals `0x44` only when that extracted quantity is zero.

Between the two partial-layout groups, another dependency result is multiplied by four. Its low byte is written directly at that multiplied result plus `0x1C`. **This write precedes** a selector-based zero-byte write whose selector is read at 8,388,608 times the original result plus one. No dependency call intervenes between those two writes. After calls, the selector source is read again for another zero-byte write.

### Shift-result global and final cycle

The shift-result global receives an unsigned dependency result shifted right by 18, hence a value from zero through `0x3FFF`. Later dependencies may modify the global; the range describes the explicit assignment, not all later observations.

Near the end, byte selectors are read repeatedly from numeric address one. Zero writes selected by these reads remain distinct even when an earlier selector has the same value.

Immediately before the final cycle, a fresh byte read at address one selects a write at selector plus `0x11`. Its payload is the low byte of a dependency result shifted left by two.

The final cycle contains:

- Five indirect calls.
- A fresh selector-byte read at address one.
- A byte write at selector plus `0x11`, using a captured word shifted unsigned right by 22.
- Five more indirect calls.
- Capture of a new shifted result for the next cycle’s call argument.

The first cycle’s byte payload uses the pre-cycle shifted word. Its payload source is then explicitly set to zero, so every subsequent cycle writes a zero byte. Destinations still depend on fresh selector reads. Each cycle’s first call also consumes the most recently captured selector shifted left by 18.

There is no represented exit condition.

## Side effects

Direct side effects include byte, halfword, and word writes; selector and word reads; global assignments; and indirect calls with unresolved additional effects.

The direct paired-byte writes and the write at a multiplied result plus `0x1C` are explicit memory effects, not behavior delegated to unknown dependencies.

No explicit allocation, release, reference-count operation, or ownership transfer is established. Passing an address does not establish borrowing, retention, mutation rights, or release responsibility. Dependencies are not assumed to preserve globals, selector sources, or pointed-to memory.

No rollback is represented. A fault or nonreturning dependency can leave an arbitrary completed prefix of the direct effects.

Atomicity, synchronization, barriers, interrupt behavior, and thread safety are **documented_only**. Repeated writes cannot be merged into final-state assignments without losing represented behavior.

## Dependencies

F-50f2ffbf954d is the only supplied opaque function identity. No opaque identities or implementations are supplied for the indirect targets; their identities remain **documented_only** rather than receiving invented function IDs.

Established dependency interactions include explicit-argument and no-explicit-argument calls; ordinary and paired results; additional returned register state; and consumption of results as addresses, payloads, offsets, and later arguments.

No dependency is classified as allocation, arithmetic, I/O, synchronization, or cleanup solely from these uses. No preservation, ownership, failure, or termination guarantee is established.

## Acceptance examples

These are conditional static examples, not executed tests. They assume applicable 32-bit arithmetic, permitted accesses, and returning dependencies.

1. **Initial writes.** With input address `0x1000`, input halfword `0xABCD`, and additional signed entry quantity three, the first stores are halfword `0xABCD` at `0x2000`, then `0x0060` at `0x1000`. Alternating destinations are `0x80000` and `0x40000`.

2. **Distinct address-seed observations.** If the first, second, and third seed reads yield one, two, and three, the six halfword-zero destinations are `0xC0`, `0x40`, `0x100000`, `0x80000`, `0x100000`, and `0x80000`. Substituting one snapshot fails this condition.

3. **Fresh global selectors, retained last capture.** If the three direct-selector reads yield seven, nine, and eleven, the corresponding destinations are `0x18`, `0x1A`, and `0x1C`. The later scale-64 word read uses `0x2C0`, even if dependencies subsequently change the selector global.

4. **Twice-cleared global is not a constant.** If dependencies make its second snapshot `0x004000AB`, the later low-byte payload is `0xAB` and the right-shift-by-22 payload is one. Its preceding zero assignment does not justify zero payloads.

5. **Paired direct writes.** If the second pair’s base is `0x1000` and its captured payload is `0x38`, it writes `0x38` at `0x1011`, then `0x1001`, without an intervening call.

6. **Multiplied-result write.** If the relevant dependency result is `0x123`, multiplication by four gives `0x48C`. The direct byte write stores `0x8C` at `0x4A8` before the following selector-based zero write.

7. **Independent `0x44` reads.** If its three reads yield `0x11111111`, `0x22222222`, and `0x33333333`, the two calls receive the first two respective observations, and the later word store receives the third.

8. **Final-cycle transition.** A pre-cycle shifted word of `0x01C00000` produces first-cycle payload seven. Subsequent cycle payloads are zero, with freshly selected destinations.

9. **Incomplete execution.** A faulting access or nonreturning dependency prevents any promise about later effects. No recovery or successful return is established.

## Uncertainties

The following remain **documented_only**:

- Completeness of the represented function boundary and calling convention.
- Authenticity and ordinary callability of indirect targets.
- Unspecified global widths, storage overlap, and aliases.
- Target endianness, alignment, and exact signed-overflow behavior.
- Accessibility and meaning of zero and low numeric addresses.
- Dependency side effects, nonlocal control transfer, and ownership behavior.
- Whether memory accesses affect ordinary storage or externally observable hardware.
- Effects of unavailable or removed regions on reconstruction of the original execution.

Initialization and device-control interpretations remain inferred intent. Literal byte values eight and five have no established domain meaning.

## Evidence

This contract is based only on the supplied static representation. No tools, implementation inspection, runtime execution, or tests have been performed.

Established evidence includes explicit access widths, separate global-read expressions, captured-value uses across calls, ordered direct stores, result-word extraction, and the unconditional final cycle.

The supplied warnings report removed unreachable regions, overlapping global storage, and a restarted analysis pass. They constrain interpretation but do not establish missing behavior.

The contract therefore preserves represented access boundaries and call ordering while retaining unresolved platform and dependency behavior as **documented_only**.
