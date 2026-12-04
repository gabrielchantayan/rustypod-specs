<!-- Trusted provenance: F-f2fbefa5ccb8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f2fbefa5ccb8

## Purpose

The established behavior is an ordered sequence of indirect invocations and memory accesses, followed by an unconditional repeating call-and-write cycle. The represented interface has no return value, and the supplied body contains no reachable normal return.

Initialization or state programming is **inferred intent**, suggested by repeated clears and byte-valued updates. A device-specific purpose, successful initialization outcome, or exception-management role is not established.

This contract distinguishes:

- **Established static evidence:** accesses, computations, and control flow explicitly represented in the supplied material.
- **Inferred intent:** interpretations that do not add behavioral requirements.
- **documented_only:** unresolved properties requiring unavailable declarations, dependency contracts, calling-convention information, or a memory map.

Every later effect is conditional on earlier accesses completing and earlier invocations returning. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit integer | Shifted left by 12 and supplied twice to the first invocation. |
| Second argument | 32-bit integer | Doubled numerically to select the first byte-store destination. |
| Third argument | Pointer to a 16-bit quantity, converted through 32-bit integer arithmetic | Used in call arguments and numerically scaled store destinations. |
| Fourth argument | 16-bit quantity | Repeatedly stored at destinations derived from the third argument. |

The third argument is not established as a conventional array base. No length, capacity, error-output parameter, or execution limit is represented.

### Additional entry state

The visible four-argument declaration does not account for all consumed state. Execution also depends on:

- An incoming byte used by the first store and two later byte stores.
- An incoming register-sized value shifted left by four for an early invocation.
- An incoming control-flow value determining the first indirect target.
- Global memory and dependency-selected memory.
- Secondary result-register contents consumed after calls.

The initialization and calling-convention requirements for these inputs are **documented_only**. A contract describing this as an ordinary four-argument operation would be incomplete.

### Outputs, validity, and completion

No scalar result or structured error result is established. Outputs consist of direct memory effects, invocations, and effects performed by dependencies.

For execution to continue, each reached target must be executable and each reached address must permit the represented access width. Non-null explicit pointers are insufficient: some destinations reduce to address zero independently of the arguments.

No visible validation establishes alignment, capacity, arithmetic range, pointer validity, or target validity. Alignment rules, byte order, and special-memory behavior remain **documented_only**.

If execution reaches the terminal cycle and subsequent calls return, it continues indefinitely. Faults, nonreturning dependencies, and external control transfers can interrupt progress, but are not represented as successful completion.

## Behavior

### Widths and arithmetic

Direct accesses include 8-bit stores and reads, 16-bit stores, and 32-bit reads and stores. Address-like computations are represented at 32 bits. Some call results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately.

A byte store retains the low eight bits; a halfword store retains the low 16 bits. Unsigned right shifts are logical. Consequently:

- A 32-bit value shifted right by 18 fits in 14 bits.
- Shifting that reduced value right by another 19 yields zero.
- Masking with `0x3fffffff` and shifting right by 20 selects bits 20 through 29.
- Narrowing a numeric address shifted left by 15 to 16 bits yields either zero or `0x8000`, according to its low bit.

Signed-looking left shifts, multiplication overflow, and integer-to-pointer conversions do not establish portable arithmetic semantics. Examples involving those operations are conditional on ordinary 32-bit machine-bit interpretation; unrestricted mathematical arithmetic and universally defined wrapping are not assumed.

Offsets below are byte offsets. Forming an address is distinguished from reading its contents. Where multiple reads occur within one expression without an independently established evaluation order, this contract does not impose an extra order.

### Entry and early invocations

The first direct effect is a byte store of the incoming byte at twice the numeric second argument. The first indirect invocation occurs afterward and receives two copies of the first argument shifted left by 12. Its target depends on incoming control-flow state.

A long ordered sequence of indirect invocations follows. Many have no explicit arguments in the representation; others consume a preceding scalar result shifted left by two. Missing explicit arguments do not prove absence of register or global inputs.

At two distinct points, a returned scalar selects a byte-store destination after a left shift by three. Each store writes the incoming byte and precedes an invocation receiving two copies of that same scalar shifted left by 14.

Similar target construction does not establish common target identity. These invocations cannot be collapsed into one service merely because their represented forms resemble one another.

### Argument-derived halfword stores

Two later call groups consume values derived from the third argument. One also receives the additional incoming register-sized value shifted left by four.

Let **P** denote the numeric third-argument address and **V** the fourth argument. A consecutive group of halfword stores then has this order:

1. Write V at twice P.
2. Write the low 16 bits of P shifted left by 15 at P.
3. Perform eight alternating pairs of writes, first at 128 times P and then at 64 times P.

Across those pairs:

- The first four writes at 128 times P contain V; the last four contain zero.
- The first write at 64 times P contains the low 16 bits of P shifted left by 15.
- The remaining seven writes there contain the low 16 bits of P shifted left by seven.

No dependency invocation intervenes. These are scaled numeric destinations, not array indices. Repeated stores remain distinct even if destinations alias or later stores overwrite earlier values.

### Three-read global-derived clearing group

The next clearing group samples one represented 32-bit global **three times before its first store**. Call this location the **clearing-selector global**.

The sampling order and uses are distinct:

| Sample | Order | Use |
|---|---|---|
| First | Earliest | Retained for all four later large-scale destinations. |
| Second | Next | Determines the destination scaled by 32. |
| Third | Last, immediately before the first store | Determines the destination scaled by 64. |

The six following halfword stores all contain zero, in this order:

1. At 64 times the third sample.
2. At 32 times the second sample.
3. At 1,048,576 times the first sample.
4. At 524,288 times the first sample.
5. Again at 1,048,576 times the first sample.
6. Again at 524,288 times the first sample.

No invocation intervenes within these reads and stores. Nevertheless, the independently evaluated reads are not one captured snapshot. The source does not establish that the location is stable against asynchronous or special-memory changes.

### Call-mediated halfword state

A separate clear-target global is explicitly set to zero repeatedly, with calls between clears. Its continued zero value across calls is not established.

The intervening sequences pass combinations of zeros, shifted scalar results, and low and high halves of represented 64-bit results. Several high halves become numeric bases after a left shift by 16.

Halfword destinations include:

- Twice such a base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- A returned scalar plus 256 times the base.
- 256 times the base.

Several stored values reduce to zero because the base already has 16 low zero bits before further shifts and halfword truncation. This arithmetic consequence does not eliminate the represented accesses.

A later consecutive group contains twelve zero-valued halfword stores whose destinations all reduce to address zero. No call separates them. They are twelve accesses, not one logical clear.

Following another global clear, ordinary and secondary call results supply further halfword destinations. An ordinary result supplies one zero-store pair, at twice its numeric value and then at the value itself. Three subsequent secondary-result groups each contain two such pairs; another contains one pair. None of these results is established as a validated pointer.

### Byte-directed writes and word fields

Much of the later body uses an unsigned byte as a numeric selector. A selector value plus 17 becomes a byte-store destination, placing those destinations between decimal addresses 17 and 272.

Selector sources include shifted or scaled results, retained computed bases, and low addresses. Calls frequently separate a temporary write from a subsequent reread and clear. The reread cannot be replaced by a cached selector: intervening calls may change the source memory.

Other visible patterns include:

- Publishing the low byte of a 32-bit word read at offset four from a computed base.
- Later publishing the low byte of that retained word logically shifted right by 22.
- Writing matching bytes first at offset 17 and then at offset one from a retained numeric base.
- Writing literal eight and later literal five at offset 17 from the same retained base, with calls between them.
- A separate byte store at offset 28 from a scaled result.

Numerous 32-bit stores use offset 20 from numerically scaled bases. Values include zero, retained results, scaled results, selected fields, and memory-read values. A common offset does not establish a shared object layout.

Some computed bases are directly read at offsets zero and four. At two later points, an address **12 bytes beyond a computed word-pointer base** is formed and passed to unresolved dependencies. Those operations do not establish a direct read at offset 12. Whether a dependency accesses that address, and at what width, remains **documented_only**.

### Distinct late global sampling points

The following labels identify global locations, not inferred subsystem roles:

- **Reset_1:** a global used directly as a numeric byte-store selector.
- **_NotUsed:** a global cleared and sampled at several points.
- **_DAT_00000044:** a named global sampled for call arguments and a later word store.

Their names do not establish meaning, independence, or ownership. Their full declarations are unavailable; numeric uses are represented at 32 bits, but an underlying access width must not be inferred solely from a cast or name.

#### Reset_1: three separate samples

Reset_1 is sampled at three distinct points separated by calls.

1. **First sample:** after an earlier byte-publication sequence, the sampled value plus 17 selects a byte store of zero. The retained sample also supplies later call arguments and participates in a subsequent byte-source address. It is not immediately resampled for those retained uses.
2. **Second sample:** much later, after _NotUsed has been cleared and sampled again, a fresh Reset_1 value plus 17 selects a byte store containing the low byte of that retained _NotUsed sample.
3. **Third sample:** after further calls, another fresh Reset_1 value plus 17 selects a byte store containing the low byte of the same retained _NotUsed sample shifted right by 22.

After additional calls, 64 times the retained **third** Reset_1 sample selects a direct 32-bit read. The loaded word is subsequently stored at four times its own numeric value plus 20.

The three samples cannot be treated as one snapshot. Nor is every Reset_1-derived destination proven to lie in the byte-selector range without the missing declaration.

#### _NotUsed: retained values versus fresh reads

_NotUsed is explicitly assigned zero before the long byte-directed portion. Calls occur before its meaningful later reads.

Its late sequence includes:

- A first read before a call-mediated sequence. That value is retained across the sequence and later supplies a word-store value after a left shift by five.
- A later explicit clear, followed by calls and a zero word store.
- A fresh read after those calls and that store. This retained sample supplies the two Reset_1-directed byte values described above and additional call arguments.
- A subsequent independent reread, after the direct word read selected by the third Reset_1 sample and the corresponding self-derived word store.

The last reread is multiplied by 33,554,432 to form a retained base. After intervening calls, the word obtained through the third Reset_1 sample is stored at that base plus 20.

Neither earlier clear licenses replacing a later read with zero. Conversely, an explicitly retained sample remains the input to its later calculations even if a dependency changes the global.

#### _DAT_00000044: three evaluations and a different computed read

The named global is evaluated independently at three points:

1. After the literal-eight byte store, it supplies an argument to an unresolved invocation.
2. After intervening calls and the literal-five byte store, it is evaluated again for another invocation argument.
3. Much later, after the late _NotUsed and Reset_1 sequences, it is read for a 32-bit store at eight times a returned scalar plus 20.

These are separate sampling points.

Following the third sampling point and additional calls, there is also a **different direct 32-bit read**: its address is 68 plus a retained value selecting bits 20 through 29 of the earlier returned scalar. That loaded word is stored at four times a later result plus 20.

The computed-address read at offset `0x44` is not automatically a read of the named global. Its selected displacement can range from zero through 1,023. Equality of addresses in a particular execution is possible, not guaranteed.

### Final state and terminal repetition

A later global receives a dependency result logically shifted right by 18, limiting the assigned value to 14 bits at that write. Calls afterward may change it.

Further byte clears reread address one. Secondary result state also supplies a word-store destination. Several subsequent word stores copy retained scaled values to result-derived destinations.

Immediately before the terminal cycle, a retained numeric selector base is zero. The function reads a byte at address one and writes the low byte of an initial carried 32-bit value at that byte plus 17.

Each terminal iteration has two ordered groups of five indirect invocations:

- The first group begins with explicit inputs including the carried value and the current byte selector shifted left by 18.
- After that group, address one is freshly read, and a byte is written at the new selector plus 17.
- The second group begins by consuming the first group’s final scalar result shifted left by two.
- The second group’s final scalar result, shifted left by two, becomes the next carried value.

The first in-cycle byte value is the low byte of the initial carried value shifted right by 22. Its value-producing state is reset to zero at the end of that iteration. Every later in-cycle byte store therefore contains zero, while its destination still follows a fresh address-one read.

No exit condition, iteration bound, or reachable return follows.

## Side effects

Direct effects include byte, halfword, and word writes to argument-derived, global-derived, result-derived, and zero-derived numeric addresses.

Observable ordering includes repeated accesses, separate global evaluations, and calls between reads and later writes. Final memory contents alone are insufficient to characterize this behavior, particularly for aliases or special memory.

The function is not established as pure, atomic, idempotent, reentrant, or thread-safe. Dependencies may alter globals or memory used by later operations.

No explicit allocation or release operation is identified. This does not establish that dependencies avoid allocation or release. Ownership transfer, retained-pointer lifetimes, cleanup obligations, and release responsibility are **documented_only**.

No rollback or structured failure protocol is visible. Earlier writes and invocations may already have occurred when a later access or target fails.

## Dependencies

Only F-f2fbefa5ccb8 has a verified opaque function ID in the supplied map.

**F-unknown-01** denotes the unresolved indirect dependency set. It does not assert that different call sites share a target.

This set includes invocations consuming incoming control-flow state, invocations using represented control-flow-relative targets, and invocations producing scalar, 64-bit, or secondary-register results.

The following remain **documented_only**:

- Target identities and equivalence.
- Complete argument counts and register inputs.
- Whether 64-bit results represent one value or paired outputs.
- Global preservation or mutation.
- Memory access, allocation, release, and pointer retention.
- Error signaling and termination.

Passing a computed address to F-unknown-01 establishes argument passing, not a particular callee dereference.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry ordering:** With second argument 64 and incoming byte `0xA5`, the first direct effect writes that byte at address 128. If this access fails, the first invocation has not yet occurred.

2. **Initial arguments:** With first argument one, the first invocation receives two explicit values of `0x1000`, under ordinary 32-bit shift interpretation.

3. **Halfword truncation and repetition:** For even P, the narrowed P-shifted-by-15 value is zero. The eight writes at 128 times P still comprise four V writes followed by four zero writes; retaining only the final zero is insufficient.

4. **Independent clearing samples:** If the clearing-selector reads produce one, two, and three, respectively, the zero halfword stores target addresses 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

5. **Address formation is not reading:** Passing the address 12 bytes beyond a computed base must not be reported as a direct word read there. Any access by F-unknown-01 remains unresolved.

6. **Fresh late samples:** If Reset_1 changes between its second and third sampling points, the two publication destinations may differ. Both stored values still derive from the retained intervening _NotUsed sample.

7. **Clear does not fix later value:** If a dependency changes _NotUsed after its later clear, its next read may capture the changed value. A subsequent independent reread may capture yet another value for the scaled destination.

8. **Named versus computed read:** If the retained selected field is one, the computed word-read address is decimal 69. This is not interchangeable with the named-global sampling point.

9. **Low-address effects:** A byte selector of `0xFF` selects destination 272. An inaccessible address zero can fault during the twelve-store group; no clean null-rejection result is established.

10. **Terminal liveness:** If the terminal cycle is reached and calls return, the first in-cycle byte follows the initial carried-value extraction, subsequent values are zero, and calls and address-one rereads continue without normal completion.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered function boundary and calling convention.
- Incoming-register and secondary-result interpretation.
- Global declarations, access widths where unspecified, and alias relationships.
- Low-address validity, alignment, byte order, and special-memory semantics.
- Exact executable semantics of signed-looking arithmetic and pointer conversions.
- Dependency identities, memory behavior, ownership, and termination.
- Whether any concrete execution reaches the terminal cycle without earlier failure.

Initialization-like intent does not establish a successful initialization result or a domain-specific role.

## Evidence

This contract uses static evidence from the supplied representation only. No implementation access, dependency bodies, memory map, runtime observations, or runtime tests were available.

The representation supports the three ordered clearing-selector reads, separate late global sampling points, explicit access widths where typed, repeated store ordering, address formation without dereferencing, and unconditional terminal repetition.

Reports about omitted unreachable regions and overlapping symbols are untrusted analysis metadata. They identify limitations but do not establish additional executable behavior or a verified global layout.
