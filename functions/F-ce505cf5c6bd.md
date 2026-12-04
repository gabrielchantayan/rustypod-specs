<!-- Trusted provenance: F-ce505cf5c6bd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce505cf5c6bd

## Purpose

F-ce505cf5c6bd performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, then enters an unconditional repeating phase. No normal return path is visible.

Its established behavior is an interaction trace, not merely a final memory state. Repeated stores, separate reads of the same shared location, retained values, and calls between accesses are significant.

**Inferred intent:** the clearing operations and transient byte updates could participate in initialization or control activity. No particular device, protocol, or object model is established. Shared-state names do not establish their meanings.

This contract describes static evidence. It does not assume that unresolved dependencies preserve shared storage, retain or release memory, or return successfully.

## Interface

### Explicit inputs

| Position | Represented width | Established role |
|---|---:|---|
| First | 32 bits | No explicit use is visible. |
| Second | 32 bits | No explicit use is visible. |
| Third | 32-bit address, represented as pointing to 16-bit storage | Initial destination, numeric source for scaled absolute addresses, and call argument. |
| Fourth | 16 bits | Value repeatedly stored during the initial phase. |

The third input is not merely an array base. Multiplying its numeric address produces absolute destinations; these are not ordinary element offsets within an established allocation.

No length, capacity, ownership flag, or error-output argument is present.

### Implicit inputs

Execution additionally depends on:

- Incoming execution context used to calculate the first call target.
- An incoming 32-bit context value used in an initial shifted argument.
- An incoming signed 16-bit context value used in early stores.
- Shared storage, including a clearing-source word and the named locations described below.
- Dependency results represented as words or paired 32-bit halves.
- Secondary register outputs not explained by the displayed call signatures.
- Bytes and words read from computed addresses, including low addresses.

The four explicit inputs therefore do not establish a complete calling interface.

### Output and preconditions

No explicit return value is defined. Continued execution eventually repeats indefinitely, assuming calls and accesses continue to complete.

Reaching an event requires all preceding events to complete. Computed targets must be callable under the actual convention, and each memory access must be permitted at its represented width. This includes scaled destinations, unaligned destinations where applicable, address zero, and address one.

No visible bounds, alignment, null-address, permission, or call-target validation enforces these prerequisites.

## Behavior

### Widths and notation

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Paired results expose low and high 32-bit components; they do not establish a 64-bit memory object.

For this contract:

- **P** is the numeric third input.
- **H** is the fourth input.
- **S** is the incoming signed 16-bit context value.
- “Low byte” and “low halfword” mean truncation to 8 and 16 bits.
- Address displacements are measured in bytes.

Address calculations are represented through 32-bit quantities. Where arithmetic consequences depend on wrapping, they are conditional on a 32-bit bit-vector interpretation. Exact machine overflow, signed left-shift behavior, and address conversion remain **documented_only**. Unsigned right shifts are logical.

Separate reads are not interchangeable with retained values. Calls, overlapping storage, or external activity can make later reads differ.

### Initial calls and halfword stores

Four indirect calls precede the first direct store:

1. A call receiving twice P and the incoming 32-bit context value shifted left four bits.
2. A call with no explicit arguments.
3. A call receiving twice P in both explicit positions.
4. A call with no explicit arguments.

The first target depends on incoming execution context; later targets are constructed from fixed represented values. Their complete interfaces are unresolved.

If these calls return, the following ordered pairs of halfword stores occur without intervening visible calls:

| Pair category | First store | Second store | Count |
|---|---|---|---:|
| Initial | H at twice P | Low halfword of S shifted left five at P | 1 |
| First scaled | H at 128P | Low halfword of S shifted left five at 64P | 1 |
| Further input-valued | H at 128P | Low halfword of P shifted left seven at 64P | 3 |
| Clearing | Zero at 128P | Low halfword of P shifted left seven at 64P | 4 |

Each repetition is a distinct pair of writes, even if addresses alias or values agree.

### Three-read shared clearing phase

The clearing-source location is read as a 32-bit value **three separate times before the first clearing store**:

1. The first read is retained for the final four stores.
2. The second read determines the destination scaled by 32.
3. The third read determines the first store’s destination, scaled by 64.

Let these successive observations be A, B, and C. Six halfword zero stores then target, in order:

| Store | Destination |
|---:|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

There is no visible intervening call within these reads and stores. That does not establish that the three observations are equal. In particular, the final four stores use A retained before either of the later reads.

### Reset assignments and dependency-driven halfword phases

`_Reset` receives five explicit zero assignments along the represented path:

1. After the six shared-source clearing stores.
2. After the following four-call group.
3. After the next eight-call group.
4. After the later derived-address halfword clearing sequence.
5. After the twelve zero-address halfword stores described below.

The groups between the first three assignments pass zeros and dependency results, including shifted results. No visible branch checks a result for success before subsequent use. `_Reset` is not guaranteed to remain zero across calls or overlapping accesses.

The middle body derives six successive address bases from high result halves shifted left 16 bits. For a base D, the secondary destination is D plus its low 24 bits logically shifted right 14.

The following table captures the ordered direct halfword effects within these phases. Calls separate phases and, where specified, separate stores within a phase.

| Phase | Ordered halfword effects |
|---|---|
| First base | Zero at twice the base; zero at its secondary destination; low halfword of four times the base at twice the base; low halfword of 256 times the base at the base itself. |
| Second base | Zero at twice the base; the first phase’s retained final halfword at the secondary destination; zero again at twice the base; low halfword of 256 times the base at the base itself. |
| Third base | Low halfword of the base at twice the base; the second phase’s retained final halfword at the secondary destination. After calls, a selected bit pattern at 256 times the base plus a returned word, followed by low halfword of 256 times the base at the unoffset destination. |
| Fourth base | Zero at twice the base; the third phase’s retained final halfword at the secondary destination. After calls, zero at the returned-offset destination, followed by low halfword of 1,024 times the base at 256 times the base. |
| Fifth and sixth bases, separately | Zero at twice the base; the preceding phase’s retained final halfword at the secondary destination. After calls, zero at the returned-offset destination, followed by low halfword of 256 times the base at the unoffset destination. |

The third phase’s selected pattern is formed by masking the base to 30 bits, logically shifting right 20, shifting left 15, and truncating to a halfword.

Under 32-bit bit-vector arithmetic, each base has a zero low halfword. Several stored values therefore truncate to zero, but the destinations and dependency events must not be discarded.

After the sixth phase, a smaller base is obtained from the final base’s low 24 bits shifted right eight. Stores use that smaller base, the final base, and a retained returned halfword. Two repeated pairs write the retained halfword at twice the final base and zero at the final base itself. Four further zero stores alternate between 8,388,608 and 4,194,304 times the final base logically shifted right 16.

### Explicit zero-address and returned-address clearing

After the fourth `_Reset` assignment, a call sequence uses retained values explicitly set to zero. It is followed by **twelve distinct halfword zero stores**, all with destination calculations resolving to address zero.

The fifth `_Reset` assignment follows. Further calls produce a pointer; zero halfwords are written first at twice its numeric address, then at its own address.

Four subsequent call groups supply addresses through secondary register outputs. Each clearing pair writes zero at twice the supplied address, then at the address itself. The first three groups perform two pairs each; the fourth performs one.

These accesses establish requirements on the execution environment, not conventional permission to dereference null pointers.

### Byte-selected accesses and word updates

Much of the later body uses a byte read as an **absolute destination base**. If the read yields b, the selected store targets b + 17, not the selector’s source address plus b + 17. Such destinations range from decimal 17 through 272.

Selector sources include scaled retained addresses, addresses derived from returned words or high result halves, and expressions using earlier selectors. Reloading a selector after calls is a new read.

Interleaved operations include:

- Selected byte writes of shifted result fragments and low bytes of word reads.
- Selected zero writes after calls.
- Word stores at scaled destinations displaced by 20 bytes.
- Word reads subsequently used for addresses, arguments, or truncated byte values.
- Paired byte stores at offsets 17 and 1 from a retained base.
- Repeated record-like accesses without an established object type.

The paired byte stores occur in offset-17-then-offset-1 order. A later retained base receives byte value 8 at offset 17, then, after calls, byte value 5 at that same offset.

### Named shared-state accesses

The following accesses are distinct events in the later body.

**`_NotUsed`: first zero assignment and later retained read**

After the secondary-output halfword clearing groups, `_NotUsed` is assigned a zero-valued expression. Calls and extensive byte and word processing intervene before its first later explicit read.

That read follows a word store based on a high result half. Its observed value is retained across further calls, then shifted left five to supply a 32-bit store at a dependency-derived destination scaled by four and displaced by 20.

The retained observation is not established to be zero.

**`Reset_1`: first destination-base read**

During the long byte-processing body, a separate read of `Reset_1` supplies the base for a zero byte store at offset 17. That retained observation also supplies subsequent call arguments and participates in a later selector-source calculation at twice the retained value plus one.

Its represented storage width is not established here; this named-state access must not automatically be treated as an 8-bit selector read.

**`_DAT_00000044`: two argument reads**

After a retained word is read and shifted left ten, byte 8 is written at a retained base plus 17. A fresh `_DAT_00000044` read supplies an argument to the following call.

After that call group, byte 5 replaces byte 8. A second, separate `_DAT_00000044` read supplies an argument to the next call. Equality of those observations is not established.

**`_NotUsed`: second zero assignment and post-call read**

Following later record processing and calls, `_NotUsed` is assigned zero again. Five calls follow. A zero word is then stored at a returned destination scaled by four plus 20, and only afterward is `_NotUsed` read again.

This second retained observation survives another five-call group. It supplies the low byte for a store whose base is obtained by a **second explicit read of `Reset_1`**. It also supplies shifted call arguments.

Further calls precede a **third explicit read of `Reset_1`**. That observation supplies the destination base for a byte write containing the retained `_NotUsed` value logically shifted right 22 and truncated.

**Additional `_NotUsed` read for a word destination**

After more calls, a word is read at 64 times the third retained `Reset_1` observation. The word is stored at four times its own value plus 20.

A new `_NotUsed` read is then scaled by 33,554,432 to prepare another destination. Calls intervene before the previously read word is stored at that retained destination plus 20. This destination calculation does not reuse either earlier `_NotUsed` observation.

**`_DAT_00000044`: later word-store value**

Later still, a third explicit read supplies the 32-bit value stored at eight times a returned value plus 20.

A subsequent word read uses an address formed from 68 plus a masked and shifted retained result. This is a separate computed-address read, not proof of another access to the same named location.

**`_SupervisorCall`: result-derived assignment**

Near the terminal phase, an unsigned 32-bit dependency result is logically shifted right 18 and assigned to `_SupervisorCall`. The assigned value ranges from 0 through 16,383.

The retained shifted result then supplies three equal call arguments. Subsequent arguments include that retained value shifted left three and logically shifted right 19; the latter is zero. Later calls obtain another independently shifted result. They do not establish another `_SupervisorCall` assignment.

### Later record processing and direct byte store

Later processing reads words at offsets 0 and 4 of computed record bases and passes addresses displaced by 12. Those accesses establish layout relationships only, not allocation ownership.

A distinct direct byte store follows a dependency result T:

- Four times T supplies both the destination base and the value to truncate.
- The destination is displaced by **28 bytes**.
- The stored value is the low byte of four times T.

This is neither a selector-based store nor a word store displaced by 20.

It occurs **before** reading the selector at 8,388,608T + 1 and clearing the selected byte at selector + 17. The following call group receives four times T and T shifted left 25. After that group, the selector source is read again and another selected zero store occurs.

### Unconditional repeating phase

Before the final loop, address one is read as a byte. Its zero-extended value selects a destination at selector + 17, which receives the low byte of a dependency result shifted left two.

Each loop iteration then:

- Performs calls using the retained shifted result and the prior selector shifted left 18.
- Obtains another result.
- Reloads the byte at address one.
- Writes a retained fragment at the newly selected destination.
- Performs further calls using a result shifted left two.
- Obtains the next iteration’s shifted argument value.

The first loop-body byte value is the pre-loop retained shifted result logically shifted right 22, truncated to a byte. At the end of the first iteration, its retained source is explicitly set to zero. Consequently, loop-body byte writes from the second iteration onward store zero.

Selectors continue to be reloaded; destinations can change. There is no visible exit condition.

## Side effects

Observable effects include indirect calls, direct reads, direct writes, and their ordering. Final-state equivalence alone is insufficient.

No explicit allocation, release, ownership transfer, or cleanup guarantee is established. Returned addresses are not established as newly allocated or caller-owned. Dependencies may affect shared storage or passed memory; their preservation and lifetime rules are unknown.

No structured error return, rollback, recovery branch, or exception handler is visible. If a call or access stops execution, earlier effects may remain. Nontermination, traps, and external interruption are not represented as successful completion modes.

Volatility, atomicity, barriers, synchronization, thread safety, reentrancy, and cancellation safety remain **documented_only**.

## Dependencies

The supplied identity map establishes only F-ce505cf5c6bd. No opaque function IDs are supplied for the computed dependency targets; their identities remain **documented_only**, rather than receiving invented IDs.

The evidence establishes explicit argument patterns, calls without explicit arguments, word and paired-word results, secondary register outputs, and call placement relative to accesses.

It does not establish complete signatures, preservation rules, error conventions, memory ownership, or whether similar target-construction patterns identify the same dependency. A call without explicit arguments is not proof that no implicit arguments exist.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial ordering and truncation.**  
   With P = hexadecimal 1000, H = ABCD, and S = 1, the initial pair writes ABCD at hexadecimal 2000, then 0020 at hexadecimal 1000. Scaled destinations are hexadecimal 80000 and 40000. P shifted left seven truncates to a zero halfword.

2. **Three different clearing-source observations.**  
   If the successive reads yield 1, 2, and 3, the six zero-store destinations are hexadecimal C0, 40, 100000, 80000, 100000, and 80000. All three reads precede the first store.

3. **Absolute selection.**  
   A selector byte FE selects hexadecimal 10F. It is not added back to the selector’s source address.

4. **Shared mutation and retention.**  
   If `_NotUsed` changes after either zero assignment but before its later explicit read, that read consumes the changed value. If it changes again after a read, the already retained observation still supplies the specified later store.

5. **Separate destination-base observations.**  
   Different values returned by the second and third `Reset_1` reads select different base-plus-17 destinations. Reusing the second observation for the third access is not equivalent.

6. **Direct byte store.**  
   For T = hexadecimal 43, four times T is hexadecimal 10C. The direct store writes byte 0C at hexadecimal 128 before the following selector read, selected zero store, and calls.

7. **Loop transition.**  
   If the pre-loop shifted result is hexadecimal 00400000, the first loop-body byte write is 01. Subsequent loop-body writes are zero, assuming execution continues.

8. **Partial execution.**  
   If a computed destination faults, later phases are not required to occur. No recoverable error or reversal of preceding effects is promised.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and implicit inputs.
- Exact overflow, signed-shift, and address-conversion semantics.
- Endianness, alignment requirements, and low-address mapping.
- Unstated widths and aliasing of named shared storage.
- Dependency identities, behavior, and secondary-output origins.
- Ownership, memory retention, and release behavior.
- External mutation, interrupts, and synchronization.
- Effects of regions omitted from the supplied representation.

These uncertainties do not justify collapsing separate reads, assuming shared values remain zero, or replacing computed-address operations with conventional object initialization.

## Evidence

The sole evidence is the supplied static representation for F-ce505cf5c6bd. No implementation inspection beyond that material, independent instruction validation, or runtime tests have been performed.

Direct evidence supports the three ordered clearing-source reads, named shared-state access sequence, direct base-plus-28 byte store, width-specific accesses, indirect calls, and unconditional terminal loop.

Warnings identify omitted unreachable regions and overlapping symbolic storage. They limit completeness and aliasing conclusions; they do not establish additional behavior. No snapshot hash or independently verified provenance is asserted here.
