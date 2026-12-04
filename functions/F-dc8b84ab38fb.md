<!-- Trusted provenance: F-dc8b84ab38fb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dc8b84ab38fb

## Purpose

F-dc8b84ab38fb performs a long ordered sequence of indirect dependency calls, memory reads, narrow and word-sized writes, and global-state mutations. Its visible control flow eventually enters an unconditional repeating call-and-write cycle. No normal return or explicit success/failure result is represented.

Initialization or device configuration is **inferred intent**, suggested by repeated clearing and field-like accesses. Neither an application-level operation nor a device identity is established. This interpretation must not replace the explicit low-address accesses, repeated stores, or nonterminating cycle.

This contract describes **established static evidence** in the supplied representation. Execution-environment behavior and unresolved dependency contracts remain **documented_only**.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | 32-bit unclassified value | No explicit body use. |
| Second | 32-bit unclassified value | No explicit body use. |
| Third | Pointer to 16-bit storage | Used as a write address and as a numerical operand for scaling and shifting. |
| Fourth | 16-bit unclassified value | Repeatedly stored at addresses derived from the third argument. |

The third argument is not established to identify a bounded buffer. Its numerical transformations are not ordinary offsets within a known object. No length, capacity, ownership flag, or error-output parameter is represented.

Additional inputs include incoming return-link state, an incoming byte, another incoming machine word, global storage, memory contents, and dependency results through primary and secondary channels. Consequently, the four explicit arguments do not fully determine an invocation.

“No explicit body use” does not establish that the first two arguments are irrelevant to actual machine-level calls.

### Outputs, preconditions, and errors

There is no declared return value. If every reached dependency returns and every reached access succeeds, execution continues indefinitely in the terminal cycle.

Each execution prefix requires executable indirect targets and accessible memory supporting the represented access widths. Alignment requirements and address-space mapping are unknown.

No explicit validation, handled error branch, rollback, or invalid-argument result is visible. Null input, overflow, inaccessible memory, or a nonreturning dependency may prevent further progress; no recovery contract is established.

### Global storage labels

The following stable document-local labels identify distinct **represented roles**, not proven disjoint storage:

| Label | Role and visible operations |
|---|---|
| **G-01 — scaling source** | Read to obtain numerical bases for an early halfword-clearing phase. |
| **G-02 — repeated clear slot** | Assigned zero at multiple boundaries around dependency groups and halfword-write phases. |
| **G-03 — retained-value source** | Initially assigned a calculated zero; later read for a shifted word value; assigned zero again; subsequently read both as a retained snapshot and, separately, as a fresh address source. |
| **G-04 — destination selector** | Read to calculate byte-store destinations. One earlier read and two separate late reads are visible. |
| **G-05 — shifted-result slot** | Assigned an unsigned dependency result logically shifted right by 18. |

Exact widths of symbolically represented globals, their identities, and their possible overlap remain **documented_only**. A write through a calculated address may alias any of these roles. Dependencies may also modify them.

## Behavior

### Widths and arithmetic

Explicit memory accesses use 8, 16, or 32 bits. Addresses and most numerical operands are represented as 32-bit quantities. Some dependencies supply represented 64-bit results whose low and high 32-bit halves are used separately.

Byte stores retain the low 8 bits; halfword stores retain the low 16 bits. Explicit unsigned right shifts are logical. The masks `0x00FFFFFF` and `0x3FFFFFFF` retain 24 and 30 low bits respectively.

Conditional numerical examples use a 32-bit machine-word address interpretation, retaining low 32 bits after scaling. Signed overflow and signed left-shift behavior remain **documented_only** where signed intermediates appear. Unlimited-precision arithmetic is not a substitute.

Endianness is unknown. Repeated writes are distinct events even when their widths, destinations, and values match.

### Preliminary dependency activity

The entry call target depends on incoming return-link state. Many subsequent targets derive from embedded code references and offsets. Repeated call groups obtain a word, shift it left by two, and pass the result onward.

Three preliminary byte stores use the incoming byte whose initialization is not shown:

- The first destination is a call-produced word shifted left by 23.
- The next two destinations are call-produced words shifted left by three.

A call following the first store explicitly receives two zeros. Calls following the latter stores receive two equal operands formed by shifting the associated word left by 14.

These calls are observable dependency boundaries. They are not established arithmetic helpers or no-ops.

### Argument-associated halfword writes

Calls preceding this phase receive twice the third argument’s numerical address and other incoming state. The visible data flow then retains the third argument’s address.

Let **A** denote that address and **V** the fourth argument. The ordered halfword-write behavior is:

- V at twice A, followed by the low 16 bits of A shifted left by 15 at A.
- V at 128 times A, followed by that shifted-by-15 value at 64 times A.
- Three more alternating pairs at those scaled addresses, storing V first and the low 16 bits of A shifted left by seven second.
- Four final alternating pairs, storing zero at 128 times A and the shifted-by-seven value at 64 times A.

Thus the 128-times destination receives four separate V writes followed by four separate zero writes. Collapsing them into a final value would lose observable accesses.

### Early global-derived clearing

G-01 is read separately for three uses before the first clearing store: a retained snapshot for later large-scale destinations, a value establishing the 32-times destination, and a value establishing the 64-times destination.

The halfword stores then clear the 64-times destination followed by the already-established 32-times destination. Two alternating pairs clear destinations at `0x100000` and `0x80000` times the **retained first snapshot**.

These reads must not be replaced by one abstract global value. There are no intervening displayed calls or stores among those three reads, but concurrency and read-sensitive storage behavior are unresolved.

G-02 is then assigned zero. Further dependency groups are separated by additional zero assignments to G-02. Neither these assignments nor any other clearing operation establishes that later global reads return zero.

### Dependency-derived halfword phases

Successive phases consume primary results, high halves of 64-bit results, and secondary result channels. Visible destinations include:

- A derived address and twice that address.
- A derived address plus an offset obtained by masking its low 24 bits and logically shifting right by 14.
- A derived address multiplied by 256, with or without a call-produced displacement.
- Repeated alternating writes to related scaled destinations.

Several bases originate by shifting a word left by 16. Under the conditional 32-bit interpretation, their low 16 bits are clear. Halfword values formed solely by shifting such a base left by eight or ten therefore truncate to zero. The associated **scaled address** need not be zero.

Some calls receive low and high halves of the same 64-bit result as separate operands. Other calls occur between result capture and the stores using retained values. No preservation of memory or globals is assumed.

### Explicit zero-address phase

A later phase initializes working quantities to zero, passes zero-derived operands through several calls, and performs **twelve distinct 16-bit zero stores at calculated address zero**.

The responsible quantities receive no replacement values in the visible data flow. These addresses therefore follow from explicit arithmetic, not an assumption that dependencies return null.

Subsequent clearing phases instead use primary or secondary dependency results as addresses. Their destinations are unresolved, not statically zero.

After these result-derived halfword stores, G-03 receives a calculated zero. An associated retained numerical quantity is also zero and later causes selector-byte reads from absolute address 1.

### Byte-directed writes and word fields

A recurring addressing operation reads one unsigned byte, adds `0x11` to its numerical value, and uses the sum as a byte-store address. These destinations range from `0x11` through `0x110`. This is not a pointer-sized memory read.

Selector-byte addresses include calculated scaled bases plus one, and transformations of previously retained selector values. Calls separate many reads, including reads from the same calculated location. Each displayed read is fresh.

Stored bytes include zero and truncated values from shifted dependency results or retained 32-bit memory reads. Some retained words supply a low-byte write first and a logically-right-shifted-by-22 byte write later, across dependency activity.

Other stores directly target offsets `+1`, `+0x11`, or `+0x1C`. Word accesses frequently use `+0x14` from scaled bases. Some memory groups use 32-bit fields at offsets zero and four, with an address at offset twelve passed onward. These observations do not establish a shared structure type, allocation extent, or ownership model.

### Global reads and retained lifetimes

An earlier G-04 read supplies a numerical selector directly: zero is stored at that value plus `0x11`. The value is retained across calls, passed in arguments, and later used to locate a fresh byte read at twice the retained selector plus one. That byte determines another destination. This later byte read is not a reread of G-04.

An earlier read of G-03 is retained across dependency calls and later supplies a word-store value shifted left by five. Its prior zero assignment cannot replace that read.

The late zeroing phase has the following significant read ordering:

1. G-03 is assigned zero. Dependency activity follows, then a 32-bit zero store to a call-derived address.
2. G-03 is read into a **retained unsigned snapshot**. More calls follow.
3. A **first late G-04 read** determines a direct byte-store destination at the read value plus `0x11`. The stored value is the snapshot’s low byte.
4. Calls consume values derived from the snapshot, including a left shift by two and a logical right shift by six.
5. A **second late G-04 read**, after those calls, determines another destination at its value plus `0x11`. This store receives the low byte of the original snapshot logically shifted right by 22.
6. Further calls occur. The **retained second selector**, not a new G-04 read, locates a 32-bit read at 64 times that selector. The resulting word is stored at four times its own numerical value plus `0x14`.
7. Only after that word store, G-03 is **freshly read again**. This fresh value establishes an address at `0x2000000` times the value plus `0x14`. The address is retained across subsequent calls; the previously read word is later stored there.

The two late G-04 reads may differ. The late G-03 snapshot and subsequent fresh G-03 read may also differ. The snapshot supplies byte values and call arguments; the fresh read supplies a word-store destination. Neither may be replaced by G-03’s preceding zero assignment.

### Absolute address `0x44`: separate accesses

Four distinct word-read events require separate treatment:

| Event | Ordering and use |
|---|---|
| **A-01** | After a direct byte store of 8 at a retained base plus `0x11`, a 32-bit read from absolute address `0x44` supplies an argument to a dependency call. |
| **A-02** | After intervening dependency activity and a direct byte store of 5 to that same retained field, another 32-bit read from absolute address `0x44` supplies an argument to a different call site. |
| **A-03** | Much later, after the late global-snapshot phase, a third 32-bit read from absolute address `0x44` supplies the value of a word store at eight times a newly obtained unsigned result plus `0x14`. |
| **A-04** | After A-03’s store and intervening calls, a 32-bit read from a **calculated address plus `0x44`** supplies another word store at four times a later call result plus `0x14`. |

A-04’s displacement is the same unsigned result used for A-03’s destination, masked by `0x3FFFFFFF` and logically shifted right by 20. Its range is zero through `0x3FF`; the read address therefore ranges from `0x44` through `0x443`.

A-01, A-02, and A-03 are independent fresh reads. A-04 is also fresh even when its calculated address equals `0x44`. No contents are assumed stable across calls or writes. The 8-to-5 field transition is likewise observable, not just a final assignment of 5.

### Final state changes and terminal cycle

G-05 receives an unsigned dependency result logically shifted right by 18, producing a value from zero through `0x3FFF`. Later dependencies may change that storage.

Before the terminal cycle, two separate byte reads from address 1 determine zero-store destinations, with calls between them. The second selector is retained across additional calls and later written as a 32-bit value to a secondary-result-derived field. It is not replaced by another read of address 1.

Other word stores propagate retained scaled results. A later pre-cycle byte read from address 1 determines a destination receiving the low byte of a call-produced word shifted left by two.

The unconditional terminal cycle:

- Passes the current shifted result and a retained selector-derived operand to dependencies.
- Freshly reads a byte from address 1 and stores at that byte plus `0x11`.
- In the first iteration, stores the low byte of the initial shifted result logically shifted right by 22.
- Performs further calls and refreshes the shifted result used in later call arguments.
- Resets the retained value supplying the right-shifted byte store to zero.

From the second iteration onward, that particular byte store supplies zero. Its destination still depends on a fresh read each iteration. No break condition is represented.

## Side effects

Observable effects comprise ordered indirect calls; byte, halfword, and word reads and writes; symbolic global accesses; absolute-address accesses; and indefinitely repeated activity if the cycle continues.

No allocation, release, reference-count, or ownership-transfer operation is explicitly identified. This does not constrain dependencies from retaining pointers, allocating, releasing memory, or changing ownership.

There is no represented restoration of earlier state. Partial execution may leave all completed writes observable.

Atomicity, concurrency, reentrancy, interrupts, and volatile or device-memory semantics remain **documented_only**. The ordering above is representation-level ordering, not a verified hardware memory-order guarantee.

## Dependencies

**F-00000001** is a document-local opaque identifier for the unresolved indirect-dependency set. It does not assert that different call sites share a target.

Visible call forms display zero through four operands; an empty displayed list does not prove absence of machine-level inputs. Results are represented as 32-bit quantities, split 64-bit quantities, or secondary output channels.

Individual identities, exact signatures, failure conventions, nonreturn behavior, register preservation, global preservation, memory effects, pointer retention, and ownership behavior remain **documented_only**.

Every intervening call is a possible mutation boundary. Retained values stay distinct from subsequent fresh reads; memory stability is not inferred from a retained address.

## Acceptance examples

These are conditional static deductions, not executed tests. They assume the described prefix is reached and the relevant calls and accesses complete.

1. **Argument scaling.** With third-argument address `0x1000` and fourth argument `0x1234`, the first two argument-associated stores write `0x1234` at `0x2000` and zero at `0x1000`. Both shifted halfword values used later are zero.

2. **Halfword truncation.** Address `0x1002` produces shifted-by-seven halfword value `0x0100`; its shifted-by-15 halfword value is zero.

3. **Access multiplicity.** A trace recording only the final zero at the 128-times destination omits its four preceding fourth-argument writes and repeated clearing events.

4. **Byte selector.** A selector-byte value `0xFE` produces destination `0x10F`, not a pointer reconstructed from adjacent bytes.

5. **Independent global selectors.** If the two late G-04 reads yield `0x20` and `0x30`, their direct byte destinations are `0x31` and `0x41`. The later word read uses `0xC00`, derived from the retained second selector.

6. **Snapshot versus fresh global.** If the late G-03 snapshot is `0x00C00005`, its two byte values are 5 and 3. If intervening effects make the subsequent fresh G-03 read equal 3, the saved word-store destination is `0x06000014`, not a destination calculated from the snapshot or the earlier assigned zero.

7. **Independent absolute reads.** If A-01, A-02, and A-03 read values 7, 9, and 11, the two calls receive 7 and 9 respectively, while the later word store receives 11. Reusing 7 for all three contradicts the visible reads.

8. **Calculated read may coincide.** If A-04’s displacement is zero, it freshly reads `0x44`; it does not reuse A-03’s value.

9. **Terminal transition.** Initial retained shifted value `0x00C00000` supplies 3 in the first cycle’s right-shifted byte store and zero thereafter. Changing address-1 contents may change each destination.

10. **No normal return.** Given returning dependencies and successful accesses, an ordinary return after finitely many terminal iterations contradicts the represented control flow.

## Uncertainties

The following remain **documented_only**:

- High-level purpose and completeness of the entry interface.
- Incoming machine-state initialization and secondary-result interpretation.
- Dependency identities, signatures, side effects, and ownership.
- Global widths, identity, overlap, and external mutation.
- Signed overflow, signed shifts, endianness, alignment, and address mapping.
- Whether low addresses denote mapped storage, devices, faults, or representation artifacts.
- Concurrency guarantees and omitted execution paths.

Unresolved storage identity does not erase visible read events or retained-value lifetimes.

## Evidence

The supplied static representation is the sole evidence. No implementation access, external inspection, or runtime tests have been performed.

Established evidence includes the represented argument widths; indirect call boundaries; explicit access widths; split 64-bit result uses; repeated stores; twelve statically zero-address halfword stores; distinct global reads and snapshots; three explicit reads from absolute `0x44`; the additional calculated-plus-`0x44` read; and the unconditional terminal cycle.

Supplied annotations report omitted unreachable regions and overlapping global symbols. These limit completeness and storage-identity conclusions; they do not independently establish runtime behavior.
