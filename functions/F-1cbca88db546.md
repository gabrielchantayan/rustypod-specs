<!-- Trusted provenance: F-1cbca88db546; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1cbca88db546

## Purpose

F-1cbca88db546 performs an ordered finite prefix of indirect calls and mixed-width memory updates, then enters an unconditional repeating phase. No normal return is visible.

**Established static behavior:** call boundaries, address calculations, access widths, retained values, shared-state evaluations, and an infinite terminal loop.

**Inferred intent:** some regions resemble initialization followed by repeated state processing. Neither that interpretation nor a reset, allocation, hardware-control, or interpreter role is established.

This contract describes conditional execution traces: later effects require every preceding call to return and every preceding access to complete. Unresolved platform and dependency behavior remains **documented_only**.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use. |
| Second | Opaque 32-bit value | No explicit use. |
| Third | Pointer participating in 32-bit address arithmetic; nominal signed 16-bit referent | Supplies numeric addresses, call arguments, and write destinations. |
| Fourth | Opaque 16-bit value | Supplies early halfword stores. |

Let **P** mean the third input’s numeric address and **V** the fourth input’s 16-bit value. Multiplying P scales the address itself, not an index into a demonstrated buffer. A writable two-byte object at P is insufficient to satisfy the function’s access requirements.

### Implicit inputs and results

The representation additionally requires:

- An entry control quantity for the first call target.
- An implicit 32-bit entry quantity used after a left shift by four.
- An implicit signed 16-bit entry quantity used after a left shift by five.
- An address-generation global and other shared storage.
- Contents of dynamically selected memory, including low numeric addresses.
- Primary, secondary, and paired results of indirect calls.

Results represented as 64 bits are separated into low and high 32-bit portions. Secondary results used as addresses are not thereby established as pointers returned under a conventional interface.

### Outputs, preconditions, and failure

No explicit return value, status object, completion flag, or diagnostic channel is visible. With returning dependencies and completing accesses, execution repeats indefinitely.

All reached targets must be callable, and all reached memory accesses must be permitted at their represented widths. Required addresses cannot be determined solely from explicit inputs.

No visible bounds, null, alignment, or target validation protects these operations. Faults, exceptions, nonreturning dependencies, and nonlocal transfers have no visible recovery path. Earlier effects are not visibly rolled back.

## Behavior

### Arithmetic and access model

Address and ordinary scalar calculations are predominantly 32-bit. Direct memory operations include 8-bit, 16-bit, and 32-bit accesses.

Narrowing retains the low eight or sixteen bits under a bit-vector interpretation. Unsigned right shifts are logical. A 32-bit unsigned quantity shifted right by 18 is at most 16,383; shifting that result right by 19 gives zero. Masking with 0x3FFFFFFF and shifting right by 20 gives at most 1,023.

Signed left shifts, signed multiplication overflow, and pointer conversions lack an independently established execution model. Address formulas and overflow-sensitive examples are conditional on 32-bit bit-vector arithmetic, not portable-language guarantees. Endianness and unaligned-access behavior remain unresolved.

### Entry calls and initial halfword stores

Four indirect calls precede the first direct store:

1. The entry-control-derived target receives twice P and the implicit 32-bit entry quantity shifted left by four.
2. A constant-derived target has no represented explicit arguments.
3. Another constant-derived target receives twice P in both represented argument positions.
4. Another constant-derived target has no represented explicit arguments.

A no-argument representation does not establish absence of implicit inputs or side effects.

Let **E** be the narrowed 16-bit result of shifting the implicit signed entry quantity left by five. Let **S** be the low 16 bits of P shifted left by seven.

The following eighteen halfword stores occur without an intervening call:

| Ordered portion | Destinations, in order | Values, in order |
|---|---|---|
| Opening two stores | 2P, P | V, E |
| First pair | 128P, 64P | V, E |
| Next three pairs | 128P, 64P, repeated three times | V, S in each pair |
| Final four pairs | 128P, 64P, repeated four times | Zero, S in each pair |

The order governs aliasing. If the destinations do not alias, this group leaves zero at 128P and S at 64P. Repeated writes remain distinct events.

### Three evaluations of the address-generation global

The next group contains **three represented evaluations** of the same global, in this order:

1. A value is retained for four later large-scale destinations.
2. A separate value prepares the destination scaled by 32.
3. A further value forms the first store destination, scaled by 64.

Call these evaluated values **A**, **B**, and **C**, respectively. The six halfword zero stores then target:

| Store order | Destination |
|---|---:|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

There is no intervening represented call. The static representation nevertheless does not establish three observable machine loads, nor does it establish that A, B, and C necessarily coincide. The retained first evaluation, rather than either later evaluation, supplies all four large-scale destinations.

### Shared-zero assignments and derived-address preparation

A zero assignment to `_Reset` follows those six stores. Two further zero assignments occur at later boundaries in the ensuing call-mediated preparation. Calls between them receive zero groups, retained results, shifted results, and low/high portions of paired results.

The next regions interleave calls with halfword stores. Destination forms include twice a call-derived base, the base itself, the base plus its low 24 bits shifted right by 14, 256 times the base, and a call result added to that scaled base.

Values include zero, retained halfwords, narrowed shifted bases, and narrowed call results. Several bases are formed by shifting a 32-bit result left by 16. Under the bit-vector model, subsequently shifting such a base left by eight and narrowing to sixteen bits yields zero. This arithmetic fact does not establish an application-level clearing purpose.

Further paired stores and scaled clears precede another `_Reset` zero assignment.

A subsequent region derives destinations entirely from locally established zeros. It performs twelve consecutive halfword zero stores to numeric address zero, followed by another `_Reset` zero assignment. These are required store events if execution reaches them and the accesses complete; writability of address zero is not established.

### Returned-address clearing and byte-directed updates

Later calls select halfword destinations through primary or secondary results. Zero stores occur at twice a selected numeric address and at that address itself; several pairs repeat.

Byte-directed updates then become frequent. An unsigned byte loaded from a computed address is zero-extended and increased by 17 to obtain a byte-store destination. Such destinations range from 17 through 272. The selector is not a full-width pointer.

Many stored bytes are the low byte of a **32-bit** source read. That source access cannot be reduced to a byte read merely because only eight bits are retained. Independent reads inside one store expression have no established total order here; necessary reads precede their resulting store.

The repeated-looking update groups differ in retained values, address scaling, secondary results, and call arguments. They do not establish an interchangeable array-processing abstraction.

### `_NotUsed`: assignments, retained reads, and later reuse

The meaningful accesses to `_NotUsed` are ordered as follows:

1. **Initial zero assignment.** After the last returned-address halfword-clearing pair, a zero-derived expression assigns zero to `_NotUsed`. A five-call sequence follows, then a 32-bit zero store at four times a call result plus 20. Extensive byte and word processing follows.

2. **Saved read across calls.** Later, immediately after another 32-bit state store, `_NotUsed` is evaluated and retained as a 32-bit signed quantity. Seven calls intervene before a word store writes this saved quantity shifted left by five at four times a newly obtained call result plus 20. That store uses the saved evaluation, not a fresh read after those calls.

3. **Subsequent zero assignment.** Much later, after record-directed byte updates and their intervening calls, `_NotUsed` is assigned zero again.

4. **First read after that assignment.** Five calls follow, then a 32-bit zero store at four times a call result plus 20. `_NotUsed` is then read and retained as an unsigned 32-bit quantity. Five further calls precede a byte store of its low eight bits using a fresh `Reset_1` evaluation. This retained quantity also supplies shifted arguments and a later byte value shifted right by 22.

5. **Second read after that assignment.** After additional calls, the third `Reset_1` evaluation, another byte store, five calls, a word read, and a word store, `_NotUsed` is evaluated again. This new value is multiplied by 33,554,432 to prepare a destination. Five calls intervene before a word store at that prepared destination plus 20. Its value comes from the preceding word read, not from `_NotUsed`.

Calls can change shared storage between these accesses. Neither post-zero read is statically established to obtain zero. Conversely, intervening changes do not replace a value already retained for a later store.

### Three distinct `Reset_1` evaluations

`Reset_1` is evaluated three times in the visible function:

- **First:** during the long byte-update region, after a five-call sequence, its value is converted to an unsigned 32-bit quantity. A zero byte is stored at that value plus 17. The retained value subsequently participates in call arguments and selector-address arithmetic.
- **Second:** after the later `_NotUsed` zero assignment, its first subsequent read, and five additional calls, `Reset_1` is evaluated directly to form the destination for the saved `_NotUsed` value’s low byte.
- **Third:** four preparation calls and a further five-call sequence follow that byte store. `Reset_1` is evaluated again and retained as an unsigned 32-bit quantity. At its value plus 17, the function stores the low byte of the saved `_NotUsed` quantity shifted right by 22.

After five more calls, the third retained `Reset_1` value, multiplied by 64, supplies a **32-bit read address**. The resulting word is stored at four times its own value plus 20.

These evaluations are distinct from the ordinary selector-byte reads. The supplied declaration does not independently establish the width of `Reset_1` storage, so its values must not automatically be constrained to 0–255.

### Word-state accesses and `_DAT_00000044`

Word updates frequently occur at a scaled base plus 20. Scale factors include four and sixteen; later expressions use additional factors. These establish accessed offsets, not complete structure layouts.

Some record-directed regions read a word at a base and another at base plus four, then pass base plus twelve to a dependency. Allocation extent, record length, ownership, and semantic field names are not established.

A byte at one computed record-relative address is written with 8, then with 5 after five calls. The intervening state is observable.

There are three separate named evaluations of `_DAT_00000044`:

1. After the byte write of 8, its value supplies the second argument of the next call.
2. After that five-call sequence and the byte write of 5, it is evaluated again for the second argument of the next call.
3. Much later, after additional call-mediated byte updates, a fresh evaluation supplies a 32-bit store at eight times a new call result plus 20.

The first two argument values need not match, and the later store must not reuse either earlier value. A subsequent 32-bit read from a reduced call-derived value plus 68 is a separate computed-address read; it is not automatically another evaluation of the named global.

### Final shared update and loop entry

Near the end of the finite prefix, an unsigned 32-bit call result shifted right by 18 is assigned to `_SupervisorCall`. The assigned quantity is at most 16,383; the shared object’s independent declared extent remains unresolved.

More calls and byte/word writes follow, including two word-state construction groups before loop entry.

Immediately before the loop, a zero-derived selector address produces a byte read from numeric address one. The selected destination, selector plus 17, receives the low byte of a call result shifted left by two.

That shifted 32-bit value is retained in two roles: the current quantity passed to the loop’s first call and the quantity supplying the first loop-body byte value.

### Terminal loop: ten ordered calls per repetition

Every completed repetition contains **five calls before** its selector reread/store and **five calls afterward**.

The first call receives the current call-derived quantity and the retained selector shifted left by 18. The selector is the one read before loop entry on the first repetition and the preceding repetition’s selector reread thereafter. Four further calls have no represented explicit arguments; the fifth call’s result is retained.

Next, the function rereads an unsigned byte from numeric address one and stores at that selector plus 17. The byte value is the retained loop-entry quantity logically shifted right by 22 and narrowed to eight bits.

The first call after this store receives the fifth pre-store call’s result shifted left by two. Four more calls follow without represented explicit arguments. The final call’s result, shifted left by two, becomes the next repetition’s current quantity.

The retained byte-value quantity is set to zero at the end of the repetition. Therefore that particular loop store writes zero from the second repetition onward. Its destination may still change because address one is reread every time and dependencies may affect memory.

There is no visible exit condition.

## Side effects

Direct effects include mixed-width writes, shared-state assignments, and memory reads that determine later destinations or values.

Required distinctions:

- Preserve store order where aliasing or externally observable memory matters.
- Do not collapse repeated stores solely because their values match.
- Do not replace word reads with byte reads.
- Distinguish retained evaluations from fresh shared-state evaluations.
- Do not assume calls preserve globals, selector bytes, or other reachable memory.

No direct allocation, release, ownership transfer, locking, or synchronization operation is identified. Such effects inside dependencies remain unknown. Input and dependency-derived addresses have no established owned, borrowed, or releasable classification.

## Dependencies

No dependency other than F-1cbca88db546 has a supplied opaque function ID. Dependencies therefore remain unidentified; call positions describe boundaries, not invented function identities.

**Target arithmetic is more constrained than dependency semantics.** Only the first visible target depends on implicit entry control: that quantity plus 0xFD8. Every subsequent represented target uses a locally assigned constant plus a literal offset, not a target selected from call results.

For example, the next three targets are constructed from 0x088194DB plus 0xFFE, 0x088194DD plus 0xFD8, and 0x0881958F plus 0xFFE.

The terminal loop also has established target arithmetic. Its first pre-store call targets numeric address 0x08826E89 on initial entry and 0x08826F21 on later repetitions. The remaining four pre-store targets are 0x08826F05, 0x08826F07, 0x08826F09, and 0x08826F0B. The five post-store targets are 0x08826F0D, 0x08826F19, 0x08826F1B, 0x08826F1D, and 0x08826F1F.

These arithmetic relationships do not identify executable functions, instruction-state conventions, actual calling conventions, or effects. No dependency guarantees return, success, global preservation, memory ownership, or release behavior.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial ordering:** if the first four calls return, the first two stores are V at 2P, then E at P. Reversing them violates the trace.

2. **Aliasing:** if P is zero and the accesses complete, all eighteen initial stores target zero. The last writes S, also zero. A single clear does not reproduce the events.

3. **Three global evaluations:** if the address-generation evaluations yield A, B, and C, the first two zero stores target 64C and 32B; all four large-scale stores use A. Reusing C throughout is unsupported.

4. **Saved shared value:** if the saved `_NotUsed` read obtains 3, the later word store writes 96 under the stated arithmetic model, even if one of the seven intervening calls changes that global.

5. **Fresh shared value:** if a call changes `_NotUsed` after its later zero assignment, subsequent explicit reads use the then-current contents. They are not forced to zero.

6. **Independent named evaluations:** if the three `Reset_1` evaluations differ, each destination and the later word-read address use the appropriate evaluation. The three `_DAT_00000044` evaluations are likewise not interchangeable.

7. **Width and selector:** a 32-bit source value of 0x123456AB supplies byte 0xAB. A selector byte of 0xFF directs the associated store to address 272.

8. **Loop transition:** every completed repetition has five calls, one selector reread/store, then five calls. The first post-store argument comes from the fifth pre-store result shifted left by two; the next current quantity comes from the final result shifted left by two. The second and later loop stores write zero.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid invocation context.
- Reliability of the represented function boundary and implicit entry state.
- Dependency identities, executable mapping, conventions, and effects.
- Exact shared-object widths, addresses, and overlaps where declarations are absent.
- Whether represented global evaluations correspond to separate machine loads.
- Signed-overflow, pointer-conversion, endianness, and alignment semantics.
- Meaning and accessibility of low addresses.
- Exception, concurrency, interrupt, and reentrancy behavior.

No success, normal-return, ownership, idempotence, or global-preservation guarantee is established.

## Evidence

The supplied static representation supports the ordered accesses, widths, arithmetic dependencies, separate named-global evaluations, constant-derived targets, retained values across calls, and unconditional loop described above.

Accompanying warnings report removed unreachable regions and overlapping global symbols. They limit confidence in recovered control flow and storage boundaries without establishing additional behavior.

Intent is distinguished from established behavior, and overflow-sensitive conclusions are conditional on the stated arithmetic model. No implementation access, runtime execution, smoke checks, or runtime tests have been performed.
