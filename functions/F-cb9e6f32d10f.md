<!-- Trusted provenance: F-cb9e6f32d10f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cb9e6f32d10f

## Purpose

F-cb9e6f32d10f performs an ordered sequence of indirect calls and memory updates, followed by unconditional repetition with no visible normal return.

**Established static evidence:** accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Destinations depend on numerical input addresses, global observations, call results, secondary machine results, and memory contents. Repeated writes and fresh reads remain distinct operations even when their addresses coincide.

**Inferred intent:** the sequence resembles initialization or state programming. No subsystem, register meaning, successful reset, or initialization outcome is established.

This contract describes the supplied static representation. Arithmetic deductions are conditional on the width model below; unresolved execution and dependency semantics remain **documented_only**.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the body. |
| Second | 32 bits | No explicit use in the body. |
| Third | Address used through 32-bit integer calculations | Supplies numerical addresses and argument bit patterns. |
| Fourth | 16 bits | Supplies several early halfword payloads. |

The third input is presented as addressing a signed halfword, but no array or allocation-relative interface is established. Multiplying its numerical address is not equivalent to accessing an element at a fixed offset.

The first two positions cannot be omitted merely because the visible body does not use them. The recovered executable interface remains uncertain.

### Implicit inputs

Execution also requires:

- An incoming continuation-related value determining the first indirect target.
- An incoming 32-bit machine value used in a left-shifted call argument.
- An incoming signed 16-bit machine value used in early stores.
- A global address seed.
- Global storage designated here as **A**, **B**, **C**, and **D**.
- Memory contents at calculated and low numerical addresses.
- Primary, paired, and secondary results of indirect calls.

These descriptive global labels imply neither independence nor subsystem meaning. D is the global whose three observations supply late byte destinations and a retained scaled word-read address. B has two explicit clears and three explicit reads.

### Output, errors, and preconditions

No explicit return value or success/failure result is represented. The final loop has no visible exit.

Every reached access must be valid for its width and platform alignment rules; every reached indirect target must support the actual calling convention. Some accesses require address zero or other low addresses to be accessible. Providing an ordinary writable object at the third input does not satisfy these requirements.

No null, bounds, alignment, or dependency-result checks are visible. There is no explicit rollback or fault recovery. A dependency may fault, redirect control, or not return; those possibilities are not handled error outcomes of this function.

## Behavior

### Widths, addresses, and observation rules

Address and ordinary integer calculations are represented at 32 bits. Selected results are represented at 64 bits and divided into low and high 32-bit portions. This division is not a memory-layout operation.

For address relationships below, **P** denotes the third input’s numerical address, **V** the fourth input’s halfword pattern, and **S** the incoming signed halfword machine value. These are contract notation, not recovered implementation identifiers.

Under the conditional machine-bit interpretation:

- Address calculations retain their low 32 bits.
- Halfword and byte stores retain the low 16 and eight bits respectively.
- Unsigned right shifts introduce zeros.
- Multiplication acts on numerical addresses, not allocation-aware pointers.

Exact executable semantics of overflowing signed arithmetic and signed left shifts remain documented_only. No byte order or coherent structure layout is established.

A **captured** value continues to mean the earlier observation across intervening calls. A **fresh read** observes storage again at its specified point. Neither calls nor overlapping explicit writes may be assumed to preserve global or selector contents.

### Entry calls and input-derived halfwords

Four indirect calls precede the first explicit write:

1. The first receives twice P and the incoming 32-bit machine value shifted left by four.
2. The second has no explicit arguments.
3. The third receives twice P twice.
4. The fourth has no explicit arguments.

The first target depends on incoming execution state; subsequent targets are calculated from represented constants. No callee identity is established.

The following 18 halfword writes occur in order:

| Order | Destination | Payload |
|---:|---|---|
| 1 | Twice P | V |
| 2 | P | Low 16 bits of S shifted left by five |
| 3 | 128 times P | V |
| 4 | 64 times P | Low 16 bits of S shifted left by five |
| 5–10 | Three pairs: 128 times P, then 64 times P | V, then low 16 bits of P shifted left by seven |
| 11–18 | Four pairs at those same destinations | Zero, then low 16 bits of P shifted left by seven |

These are separate writes, not a contiguous fill. Aliasing combines their effects in this order.

### Seed-derived clearing and global A

The seed region contains three explicit references reading the global seed before its first halfword store:

- The first captures a value for four later large-multiple destinations.
- The second supplies the destination at 32 times the observed seed.
- The third supplies the first destination, at 64 times the observed seed.

The ordered zero-halfword stores are at 64 times the third observation, 32 times the second observation, then 1,048,576 and 524,288 times the first observation, with that final pair repeated.

The supplied representation does not establish access attributes that would justify coalescing the seed observations.

Global A is then cleared. Across the whole visible body, A has **five explicit clears**. Its declaration does not establish its exact storage width. Calls between clears may change it.

The intervening call groups use zero arguments, earlier results, shifted results, and separated halves of represented 64-bit results. No result validation is visible.

### Call-derived halfword phase

A substantial phase obtains numerical bases from call results, often by shifting a 32-bit result portion left by 16. Halfword destinations include:

- Twice a captured base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- 256 times the base.
- 256 times the base plus another call result.

Calls and writes are interleaved. Earlier halfword payloads are retained into subsequent destination groups. Some destinations receive zero and then another calculated pattern; repeated writes are not eliminated.

Width is material: a 32-bit value formed by shifting left by 16 has zero low 16 bits. Shifting that value left by eight or ten and narrowing to a halfword produces zero under the stated bit interpretation. Other calculated payloads are not thereby all zero; masked-and-shifted expressions must be evaluated separately.

Later, another destination is formed from a captured base’s low 24 bits shifted right by eight. Writes through both the original and reduced bases precede repeated zero stores at large scaled destinations.

No buffer, device-register, or owned-object interpretation is established.

### Zero and secondary-result phase

The next phase establishes zero working values, makes further calls, and performs **12 halfword zero stores at numerical address zero** under the represented value flow. They are not guarded by a null test.

A later primary call result supplies a destination receiving zero at twice its numerical address and then at the address itself.

Four further groups obtain destinations through secondary machine results. The first three groups each perform two repetitions of the pair “zero halfword at twice the destination, then zero halfword at the destination.” The fourth performs one pair.

The ABI meaning, validity, and ownership of those secondary results remain documented_only.

Global B is then explicitly cleared. Calls follow before its first explicit read, so that read is not guaranteed to observe zero.

### Selected-byte and word operations

A large later phase alternates calls with byte and word accesses.

A recurring selected-byte operation reads an unsigned byte from a calculated address, then writes at numerical address **17 plus the observed byte**. Such destinations range from 17 through 272. No separate table base is established.

Other destinations use retained numerical bases directly. The 17–272 range must not be generalized to global-derived or word-derived bases whose widths are unresolved.

Word operations commonly use destinations at scaled values plus 20, including scales of four and sixteen. Observed relationships include:

- Clearing a word at four times a call result plus 20.
- Copying a word’s low byte to a selected destination.
- Re-reading selectors after calls before later clears.
- Storing scaled addresses or shifted values as words.
- Writing a retained byte first at offset 17 and then at offset 1.
- Reading paired words at a calculated base and base plus four, and passing base plus 12 to a dependency.
- Passing numerical value 100,663,296 as an explicit argument.
- A byte write at four times a call result plus 28.

Offsets 1, 17, and 20 do not establish fields of one shared structure. A selector read after a call may choose a different destination from an earlier read at the same selector address.

### Three explicit observations of global D

The three reads of D have different timing and retained uses.

**First observation:** after a call group in the long selected-byte sequence, D is captured as a numerical base. A zero byte is written at that base plus 17. Following another call group and a separate selected-byte copy, the captured D value supplies the first, second, and fourth arguments of a four-argument call. It later supplies an argument shifted left by two.

After further calls, a byte is freshly read from twice this captured D value plus one; that byte selects another zero-byte destination at the selected value plus 17. This selector access does not re-read D.

**Second observation:** much later, after B’s second explicit read and five subsequent calls, D is read again to supply the destination for a byte write at its current value plus 17. The payload is the low byte of B’s second captured observation.

This destination must not use D’s first observation. Intervening dependencies may modify D.

**Third observation:** after nine more calls, D is freshly captured again. Its value plus 17 receives the low byte of B’s second observation logically shifted right by 22.

After another five calls, the third D observation—not a new D read—supplies a word-read address at **64 times that captured value**. The resulting word is then stored at four times its own numerical value plus 20 and retained for subsequent use.

D’s declared width, conversion details, storage address, and possible overlap with low-address storage remain documented_only. In particular, the byte payloads do not establish that D itself is an 8-bit selector.

### Three explicit observations of global B

B’s three reads are independent observations, not consequences of its clears.

**First observation:** after an earlier word store based on a paired result, B is read and captured immediately before a seven-call group. After that group, a word destination at four times its final call result plus 20 receives the captured B value shifted left by five.

Calls between the read and store do not justify replacing the captured payload with a fresh B read. Conversely, the preceding clear does not justify substituting zero.

**Second observation:** later, B is explicitly cleared again. Five calls follow, then a zero word is stored at four times the last call result plus 20. Only after that store is B read again.

This second captured value supplies:

- The byte payload at the second D-derived destination.
- A call argument shifted left by two.
- A later argument logically shifted right by six.
- The byte payload at the third D-derived destination, logically shifted right by 22 and narrowed to eight bits.

These consumers use the same captured 32-bit working value despite intervening calls. They do not trigger fresh B reads.

**Third observation:** after the third D observation, its byte write, another call group, the word read at 64 times captured D, and the resulting word store, B is freshly read a third time.

That observation is multiplied by **33,554,432** to form a retained numerical destination base. Five calls intervene before a word is stored at that retained base plus 20. Its payload is the previously retained word obtained through the D-scaled read.

Under 32-bit bit arithmetic, this multiplication retains only the low seven bits of the B observation in the scaled base. The destination remains based on this third observation even if B changes during the intervening calls.

### Three direct word reads at numerical address 68

The three direct 32-bit reads at address 68 are separate from each other and from the later calculated-address read.

1. **First direct read:** a retained word-derived quantity is shifted left by ten, then byte value 8 is written at offset 17 of a retained base. The word at address 68 is then read as the second argument of a three-argument call. That call also receives the shifted quantity as its first and third arguments.

2. **Second direct read:** after that call and four further calls, byte value 5 is written at the same retained base plus 17. Address 68 is then read again as the second argument of the next call; its first argument is a newly obtained result shifted left by two. The first read cannot be cached for this use.

3. **Third direct read:** much later, after B’s third observation and subsequent selected-byte processing, a new unsigned call result supplies a destination at eight times that result plus 20. Address 68 is read again, and its word supplies this store’s payload.

From the result used for the third destination, the function also derives a retained quantity by masking to 30 bits and shifting right by 20. After five more calls, it reads a word at **that quantity plus 68** and stores it at four times a new result plus 20.

The calculated quantity ranges from zero through 1,023 under the stated width model. Its read may therefore coincide with address 68, but it remains a separate observation after intervening calls.

### Final global update and terminal repetition

Near the end, an unsigned 32-bit call result is logically shifted right by 18 and assigned to global C. The assigned numerical value is between zero and 16,383; C’s exact storage width is unresolved.

Further selected-byte clears, another independently obtained result shifted right by 18, and additional word stores follow. One word destination uses a secondary result scaled by four plus 20. Some retained arithmetic bases are explicitly zero.

Before the terminal loop, a selector is read from numerical address one. A byte at the selected value plus 17 receives the low byte of a call-derived value shifted left by two.

Each iteration contains ten indirect calls. After the fifth call, the selector at address one is read again and a byte is written at its value plus 17.

For the first iteration, that byte payload is the initially retained shifted value logically shifted right by 22, narrowed to eight bits. At iteration end, the retained payload is explicitly set to zero. Every later iteration therefore writes zero, independently of new call results.

A fresh result shifted left by two supplies the next iteration’s first call argument. It does not replace the retained zero payload. The selector observed during one iteration is also retained for an argument in the following iteration.

No visible exit, cancellation check, delay guarantee, or completion notification exists.

## Side effects

Explicit writes can affect input-derived, seed-derived, call-derived, secondary-result-derived, and low numerical addresses, plus globals A, B, and C.

D is explicitly read, not directly assigned in the visible body. This does not guarantee that it remains unchanged: dependencies or overlapping writes may affect it.

All repeated accesses remain distinct contract events. Apparent redundancy does not establish harmlessness for externally observable storage. A fault can leave a partially completed sequence.

No allocation, release, or ownership transfer is explicitly established. Passing an address does not establish borrowing, retention, release, or preservation. No synchronization or transactional guarantees are visible.

## Dependencies

**F-unknown-001** denotes the unresolved collection of indirect dependencies. It is an opaque documentation placeholder, not a claim that all sites call one function.

Call-site evidence establishes:

- Calls with zero through four explicit arguments.
- Consumption of 32-bit results and represented 64-bit result portions.
- Consumption of secondary machine results.
- Calls interleaved with memory accesses and repeated indefinitely in the terminal loop.

Individual identities, signatures, preservation rules, errors, ownership effects, global mutations, and termination remain **documented_only**. A call without explicit arguments is not evidence of a verified zero-argument, side-effect-free interface.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Initial sequence:** with returning dependencies and accessible destinations, the first stores place V at twice P and the narrowed shifted S pattern at P. At 128 times P, four V writes precede four zero writes, interleaved with writes at 64 times P.

2. **Aliasing:** if P is zero and the accesses are permitted, all initial destinations coincide. The writes still occur in order; no visible null rejection applies.

3. **Truncation:** a captured address pattern of 0x12340000, shifted left by eight and narrowed to a halfword, produces zero under the stated width interpretation.

4. **B first capture:** if B’s first observation is 3 and a following dependency changes B to 9, the later associated word payload is 96, not 288.

5. **B second capture:** if the second B observation is 0x00C000A5, its low-byte payload is 0xA5 and its later right-by-22 byte payload is 3, regardless of intervening B mutations.

6. **B third capture:** if the third observation is 3, its retained scaled base is 100,663,296. The later word destination is that base plus 20 even if a dependency changes B before the store.

7. **D freshness and retention:** if successive D observations are 40, 80, and 120, their immediate byte destinations are 57, 97, and 137. The later D-scaled word read uses address 7,680 from the third capture, not an earlier or newly read D value.

8. **Address 68 freshness:** if its first, second, and third direct observations are 11, 22, and 33, the two call arguments receive 11 and 22, and the later word-store payload is 33. The calculated-address read remains independent.

9. **Terminal repetition:** if dependencies return indefinitely and accesses remain valid, iteration continues without normal return. After the first iteration, byte payloads are zero while selector reads continue.

10. **Invalid access:** an inaccessible reached destination has no specified recovery result or rollback.

## Uncertainties

The following remain **documented_only**:

- Function-boundary and recovered-interface reliability.
- ABI interpretation of implicit inputs and secondary results.
- Executable semantics of signed shifts and overflow.
- Endianness, alignment, access attributes, and external mutation.
- Incompletely declared global widths and overlap relationships.
- Whether low addresses are mapped storage, aliases, devices, or invalid.
- Individual dependency contracts and ownership behavior.
- External interruption or redirection of terminal repetition.
- Intended subsystem meaning.

Reported omitted regions and overlapping symbols do not establish additional reachable behavior.

## Evidence

Established evidence consists of the supplied representation’s access widths, ordered calls and writes, distinct global and address-68 reads, retained-value consumers, explicit global assignments, and unconditional terminal repetition.

Arithmetic consequences are conditional on the stated 32-bit interpretation. Initialization-like intent is inference, not an established outcome. Unknown dependency behavior is not replaced by preservation or ownership assumptions.

No implementation access, runtime execution, smoke run, or tests have been performed.
