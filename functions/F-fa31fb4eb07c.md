<!-- Trusted provenance: F-fa31fb4eb07c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fa31fb4eb07c

## Purpose

F-fa31fb4eb07c performs a stateful sequence of indirect calls and byte, halfword, and word memory operations, followed by an unconditional repetition with further calls and byte stores.

No application-level purpose is established. Initialization, device control, reset, and dispatch are interpretations, not contractual semantics. Storage annotations do not establish hardware roles, status meanings, or ownership rules.

**Coverage limitation:** This document specifies the interface, major execution phases, selected exact access sequences, and conditional arithmetic consequences. It is **not a complete ordered execution-trace specification**: the extensive preliminary calls, intermediate result-derived operations, and long byte/word sequence are summarized rather than exhaustively enumerated. Those omitted details are recoverable static operations, not unknown dependency behavior. Conformance to this document alone therefore does not establish complete trace equivalence.

Within an explicitly ordered sequence below, repeated reads, writes, and dependency boundaries remain distinct observable events.

## Interface

### Explicit arguments

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the represented body. |
| Second | 32-bit opaque value | No explicit use in the represented body. |
| Third | Pointer to 16-bit storage | Its numerical address is shifted and multiplied, supplied to calls, and used to construct write addresses and values. |
| Fourth | 16-bit opaque value | Stored at several addresses derived from the third argument. |

Let **A** mean the numerical address supplied by the third argument, and **D** the fourth argument.

The interface supplies no length, capacity, terminator, or allocation extent. The third argument is not established to identify an array. Multiplying its address does not describe ordinary element traversal.

The first two arguments have no explicit body dataflow. Their entry-register contents cannot be declared irrelevant to dependencies with incompletely represented interfaces.

### Additional inputs

Execution also depends on:

- Incoming return-link state, which selects the initial indirect call target through an additive adjustment of 4,094.
- An incoming 8-bit register value used by early byte stores.
- Another incoming register value used in a shifted call argument.
- Primary call results, paired results, and secondary-register outputs.
- Global storage, fixed-address inputs, and memory reached through calculated addresses.

A four-argument replacement would need an account of this additional state before equivalence could be claimed.

### Outputs, completion, and prerequisites

No return value or normal return path is represented. If calls return and accesses complete, execution eventually remains in the terminal repetition.

No argument or address validation is visible. Continued execution requires supported call targets, calling conventions, address mappings, access widths, and alignment behavior. Writable storage at A alone is insufficient.

Faults, dependency non-return, exceptions, or nonlocal transfers may prevent later operations. No handling contract for them is established.

## Behavior

### Widths and arithmetic

Explicit memory operations distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented as 64-bit quantities whose low and high 32-bit halves are used separately; this does not establish that they are application-level 64-bit numbers.

Unless qualified otherwise, numerical consequences below use a **conditional 32-bit bit-vector model**:

- Address calculations retain their low 32 bits.
- Byte and halfword writes retain their low 8 and 16 bits.
- Unsigned right shifts insert zeros.
- Left shifts discard bits beyond bit 31.

This is not a claim about portable signed arithmetic or pointer conversion. Executable overflow, signed-shift, alignment, and address-conversion behavior remains unresolved. Byte order is also unresolved.

### Entry and preliminary calls

The first indirect call uses incoming return-link state. Its result, shifted left by 23, supplies a byte-store address. The stored value is the incoming auxiliary byte.

A long call sequence follows. Recurring groups obtain a result and pass that result shifted left by two to a later dependency. Calls with no displayed arguments are still observable boundaries, not established pure operations.

At two later points, a returned value shifted left by three supplies another store address for the same auxiliary byte. Each such store precedes a call receiving two equal arguments, both formed by shifting that returned value left by 14.

Before the argument-derived stores, calls receive doubled forms of A and a shifted incoming auxiliary register value. This account does not enumerate all preliminary calls or establish their complete count.

### Argument-derived halfword stores

The following uninterrupted region contains **18 halfword stores**, with no intervening calls:

1. D is written at 2A.
2. The low 16 bits of A shifted left by 15 are written at A.
3. Eight ordered pairs of writes follow. Each pair first writes at 128A, then at 64A:
   - The first four writes at 128A contain D.
   - The last four writes at 128A contain zero.
   - The first write at 64A contains the low 16 bits of A shifted left by 15.
   - The remaining seven writes at 64A contain the low 16 bits of A shifted left by seven.

Under the conditional arithmetic model, the 15-bit-shift value is zero for even A and 0x8000 for odd A. The seven-bit-shift value depends on A’s lowest nine bits.

No pointed-to contents are explicitly read in this region. Repeated writes cannot be collapsed to final values, especially where addresses alias or writes have externally observable effects.

### Initial address-seeding global and clearing state

For this document, **seed global** identifies the represented 32-bit address-seeding storage. **Clear global** identifies a separate repeatedly cleared location. These are descriptive roles, not source identifiers or established domain meanings.

There are **three distinct reads** of the seed global before the following stores:

| Read order | Use |
|---|---|
| First | Cached for the later large-scale destinations. |
| Second | Supplies the destination scaled by 32. |
| Third | Supplies the destination scaled by 64. |

The resulting halfword stores occur in this order:

1. Zero at 64 times the third observation.
2. Zero at 32 times the second observation.
3. Zero at 1,048,576 times the first observation.
4. Zero at 524,288 times the first observation.
5. A second zero write at the destination from step 3.
6. A second zero write at the destination from step 4.

No dependency call separates these three reads, but the representation still contains separate observations. Equality is not a contractual assumption.

The clear global then receives zero. Across the represented body, it receives **five explicit zero assignments**:

- After this seed-derived clearing sequence.
- After a four-call interval.
- After a further eight-call interval.
- After the substantial result-derived halfword region.
- After the twelve zero-address halfword writes described below.

Its declared storage width is not supplied. Dependencies separate the assignments; persistent zero between them is not established.

### Result-derived halfword operations

The intervening result-derived region forwards paired-result halves to later dependencies and uses high halves shifted left by 16 to form addresses. It interleaves calls with halfword stores involving:

- Twice a constructed address.
- That address plus its low 24 bits shifted right by 14.
- That address multiplied by 256.
- A returned displacement added to the multiplied address.
- Further masked or shifted addresses and retained values.

This is phase-level coverage, not a complete ordering or argument/result ledger for that region.

For an address formed by a 32-bit value shifted left by 16, its low 16 bits are zero. Consequently, retaining 16 bits after shifting it left by eight or ten also yields zero. Its low-24-bit extraction shifted right by 14 lies from zero through 1,020 in multiples of four. These properties do not validate any resulting access.

### Explicit zero-address stores

A later region explicitly makes its address-forming quantities zero and attempts **twelve halfword stores at numerical address zero**, all containing zero. No calls separate these twelve stores.

They are not null checks. If the first access faults, subsequent progress is not established. If all complete, the clear global is assigned zero again and execution proceeds through dependencies to additional halfword clearing.

That subsequent clearing uses one primary-result address and four secondary-register-result addresses. Repeated stores at an address and twice that address remain distinct. No null-result check is represented.

### Byte-selected stores and word accesses

A long subsequent region combines word accesses, computed byte reads, byte stores, and dependency calls.

At many sites, an unsigned byte read selects a destination by adding 17 to the byte value. These destinations range from numerical address 17 through 272 inclusive. Stored bytes include zero, truncated shifted call results, low bytes of word reads, and retained words shifted right by 22.

A later store often follows dependencies and a fresh selector read. Neither equal destinations nor unchanged selector contents may be assumed.

Word destinations frequently include offset 20 and scales such as four or sixteen. Those formulas do not establish one shared object layout. Other accesses expose only partial relationships: a derived base is read as a word, another word is read four bytes later, and a pointer twelve bytes beyond that base is passed to a dependency. Allocation extent and field meanings are unknown.

The complete long sequence is not enumerated here. The global and fixed-address observations below are additional concrete dependencies, not subsumed by this generic byte-selector description.

### State global: assignment, caching, clearing, and rereads

**State global** identifies another storage location used through represented 32-bit reads and writes.

Its relevant lifecycle is:

1. Following secondary-result-derived halfword clearing, it is assigned an expression derived from an explicitly zero quantity. That expression evaluates to zero under the conditional arithmetic model.
2. Much later, during the byte/word region, it is explicitly read and cached.
3. Seven dependency calls occur before that cached observation, shifted left by five, is written as a word at a destination formed from a returned value scaled by four, plus 20.
4. After further byte/word operations and calls, the state global is explicitly cleared again.
5. Five calls follow that clearing. A result-derived word destination is then written with zero, and the state global is read into a new retained value.
6. That retained value supplies the later low-byte and right-shifted-byte stores described below.
7. After those stores and intervening calls, the state global is read **again** to construct a destination scaled by 33,554,432, plus 20.

For the last destination, a word is first read from an address obtained by multiplying the retained selector-global observation by 64. That word is written at its own value scaled by four, plus 20. The new state-global observation then forms the large-scale destination. Five calls intervene before the previously read word is written there.

Neither state-global read after the late clearing may be replaced by zero or by the earlier cached observation.

### Separate destination-selector global

**Selector global** is separate from the state global and is used directly to select byte-store destinations. It is not merely an address from which a selecting byte is read.

Three explicit observations matter:

- During the long byte-store sequence, it is read, converted to a 32-bit quantity, and used for a zero byte store at that observation plus 17.
- Following the late state-global clearing and reread, it is read again for a store of the retained state value’s low byte, at the new selector observation plus 17.
- After intervening dependencies, it is reread for a store of the low byte of that retained state value shifted right by 22, at this newest selector observation plus 17.

The last selector observation is retained for the word read at 64 times its value described above.

The supplied declarations do not establish this global’s storage width. The 17–272 bound for explicit unsigned-byte selectors must not automatically be applied to these direct global-selected destinations. Equality of the three observations is not established.

### Fixed-address word inputs at numerical address 68

There are three explicit constant-address word reads at numerical address **68**:

1. A retained base is read as a word and shifted left by ten. Byte value 8 is written at base plus 17. A dependency then receives the shifted value, a fresh word read from address 68, and the shifted value again.
2. Four no-displayed-argument calls follow. Byte value 5 is written at the same base plus 17. The next dependency receives a shifted call result and a **new** word read from address 68.
3. Much later, after substantial additional calls and memory operations, another fresh word from address 68 is stored at a returned unsigned value scaled by eight, plus 20.

These observations are not one cached input.

After the third read and further dependencies, another word read occurs at 68 plus a derived offset. Under the conditional model, that offset is the low 30 bits of the earlier returned value shifted right by 20, hence lies from zero through 1,023. This access may coincide with address 68, but is not an unconditional constant-address read.

### Late shifted-result global

A returned unsigned 32-bit value is shifted right by 18 and assigned to a separate global. The assigned value lies from zero through 16,383.

A later returned value is independently shifted right by 18. Both reduced values subsequently contribute arguments shifted right by 19, which evaluate to zero under the represented unsigned widths. The associated calls remain observable; zero arguments do not eliminate them.

No processor-control or operating-system meaning is established for this global.

### Terminal repetition

The terminal selector-read address is **numerical address 1**. Its address-forming retained quantity has explicitly been set to zero. This applies to the initial selector read and every selector reread in the repetition.

Before entry, a call result shifted left by two becomes the current call input and retained first-iteration value. An unsigned byte is read from address 1; the low byte of the shifted result is stored at that byte plus 17.

Each iteration then has this structure:

- A call receives the current shifted result and the retained selector byte shifted left by 18.
- Four no-displayed-argument calls follow; the last supplies a result.
- Address 1 is reread. The low byte of the retained first-iteration value shifted right by 22 is stored at this newly selected byte plus 17.
- A call receives the latest result shifted left by two.
- Four more no-displayed-argument calls follow. The last result, shifted left by two, becomes the next iteration’s current input.
- The retained value supplying the right-shifted-byte store is set to zero.

Thus there are **ten represented calls per iteration**. The first iteration’s right-shifted-byte store can be nonzero; subsequent iterations write zero at their newly selected destinations. The selector read address stays 1, while its contents can change across dependencies. The newly read selector is carried into the next iteration’s first call.

No exit, timeout, cancellation check, or return is represented.

## Side effects

Observable effects include indirect calls; byte, halfword, and word stores; separate global reads and writes; accesses at zero, one, and 68; potentially aliased calculated addresses; and unbounded terminal activity.

No allocation, release, ownership transfer, or lifetime guarantee is identifiable. Dependencies may affect memory and resources; neither preservation nor release may be assumed.

No rollback, error result, validation branch, synchronization guarantee, atomicity guarantee, or recovery path is established.

## Dependencies

The supplied identity map assigns **F-fa31fb4eb07c** only to this function. It supplies no opaque function IDs for indirect dependencies.

**documented_only — dependency identity:** Callees cannot be identified without inventing mappings. No source-derived callee names or fabricated function IDs are used here.

Visible calls have zero through four displayed arguments, primary 32-bit results, paired results, or secondary-register outputs. Missing displayed arguments do not prove an empty machine-level interface.

No dependency is assumed to preserve globals, pointed-to memory, or auxiliary state; return normally; validate addresses; own or release memory; or use any particular error convention.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Argument-store history.** With D equal to 0xBEEF and supported destinations, 128A receives four 0xBEEF writes followed by four zero writes, interleaved with the specified 64A writes. A final-memory-only check is insufficient.

2. **Distinct seed observations.** If the three seed reads observe 1, 2, and 3, respectively, zero halfwords are written at 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

3. **Cached state survives global mutation as a value.** If the early state read observes 7 and dependencies later change the global, the specified shifted word store still contains 224. Later explicit global reads obtain their own observations.

4. **Changed direct selector.** If the late retained state value is 0x004000AB and the two corresponding selector-global reads observe 10 and 20, the stores write 0xAB at address 27 and 0x01 at address 37, provided the accesses complete.

5. **Independent fixed inputs.** If the three explicit address-68 reads observe different words, the two call arguments and later word store use their respective observations, not the first word throughout.

6. **Zero-address failure.** If the first zero-address halfword access faults, no status conversion or continuation is established. If all twelve complete, all twelve remain write events.

7. **Terminal selector mutation.** If the initial address-1 read observes 2 and the next observes 9, the initial store targets 19 and the first loop store targets 26. Both reads access address 1. Continued execution performs no normal return.

## Uncertainties

- **documented_only — executable fidelity:** Removed-block notices and unusual control flow limit confidence in function-boundary and execution fidelity.
- **documented_only — calling convention:** Hidden inputs, clobbers, secondary outputs, and paired-result meaning remain unresolved.
- **documented_only — arithmetic and memory:** Exact signed behavior, pointer conversion, endianness, alignment, and low-address mapping require executable evidence.
- **documented_only — global layout:** Some declaration widths and overlapping-storage relationships are unavailable.
- **documented_only — intent and ownership:** Domain meaning, resource lifecycle, and dependency ownership are not established.
- **documented_only — failures:** Fault handling and nonlocal dependency behavior are unavailable.

Incomplete trace enumeration is a stated coverage limit, not an uncertainty about whether omitted represented operations exist.

## Evidence

This contract is based solely on the supplied static representation and identity map. Comments, names, the prior draft, and reviewer feedback are not independent proof.

Established static evidence includes explicit access widths, separate global observations, local read/write ordering, fixed-address inputs, represented result relationships, and unconditional terminal repetition. Arithmetic simplifications are conditional on the stated 32-bit model. Application intent is not established.

No implementation access, executable inspection, runtime observation, or runtime tests have been performed.
