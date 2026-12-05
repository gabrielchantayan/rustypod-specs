<!-- Trusted provenance: F-3ed88ab274dd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3ed88ab274dd

## Purpose

F-3ed88ab274dd performs an ordered sequence of indirect calls, address-derived memory accesses, and shared-state updates, then enters an unconditional repeating call-and-byte-write sequence. The supplied representation contains no normal return.

The contract concerns the observable access history, not only final memory contents. Repeated stores, fresh observations of previously read locations, and values captured across calls remain distinct.

**Inferred intent:** the access patterns might implement initialization or control sequencing. No device, register protocol, object model, or initialization objective is established.

**Evidence status:** static inspection only. No runtime tests have been performed. Unresolved behavior is identified as **documented_only** rather than filled in with assumed dependency behavior.

## Interface

### Explicit inputs

| Position | Represented width or form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | Not explicitly consumed by the supplied body |
| Second | 32-bit uninterpreted value | Not explicitly consumed by the supplied body |
| Third | Pointer to a signed 16-bit quantity | Direct halfword destination and numeric seed for absolute addresses |
| Fourth | 16-bit uninterpreted value | Data for opening halfword stores |

The third argument is not established as an array or buffer. Scaling its numeric address constructs absolute destinations, not bounded offsets within an allocation. Its initially pointed-to halfword is not explicitly read.

Implicit inputs include an incoming 32-bit value, an incoming signed 16-bit value, and an incoming control address used to select the first indirect target. Shared memory and dependency result channels provide additional inputs.

### Outputs, completion, and preconditions

There is no explicit return value. Outputs are dependency interactions, direct memory effects, and shared-state writes.

If every reached dependency returns and every access completes, execution reaches an infinite loop. A dependency may prevent further progress; an access may fault. No local error result, recovery, or cleanup path is represented.

A valid object at the third argument is insufficient for successful execution. Reached scaled addresses, dependency-produced addresses, shared locations, literal address zero, and other low addresses must also support the represented accesses.

No allocation, release, ownership transfer, retention period, or restoration obligation is established. Passing an address to an unresolved dependency does not establish whether that dependency retains, modifies, or releases associated storage.

## Behavior

### Widths and contract notation

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Narrowing stores retain the low destination-width bits. No saturation, bounds validation, or null checking is represented.

Most integer and address intermediates are represented as 32-bit quantities. Some dependency results occupy 64-bit containers whose lower and upper 32-bit components are consumed separately. This does not establish a complete language-level return convention.

Unsigned right shifts are logical. Signed left-shift and multiplication overflow, pointer conversions, alignment, and endianness remain **documented_only**. Arithmetic simplifications depending on wraparound are conditional on 32-bit bit-vector semantics.

The following labels describe roles, not recovered identifiers:

- **P:** numeric third-argument address.
- **V:** fourth argument.
- **S:** implicit signed 16-bit input.
- **Seed:** shared 32-bit address seed.
- **Reset state:** shared destination explicitly cleared five times.
- **Auxiliary state:** shared location with an initial zero write, later captured reads, and a subsequent explicit clear.
- **Reset selector:** shared value observed three times during later processing.
- **Fixed word:** word at numeric address 68.
- **Supervisor state:** shared destination receiving a logically shifted result.

The full shared-storage layout, declaration widths, and overlap relationships are not established.

### Opening interactions and halfword writes

Four indirect calls precede the first direct store. Their displayed arguments, in order, are:

1. Twice P and the implicit 32-bit input shifted left four.
2. No explicit arguments.
3. Twice P in both displayed positions.
4. No explicit arguments.

The subsequent halfword writes are ordered as follows:

| Destination | Data | Repetitions and order |
|---|---|---|
| 2P | V | Once |
| P | Low halfword of S shifted left five | Once |
| 128P | V | Once |
| 64P | Same shifted-S halfword | Once |
| 128P, then 64P | V, then low halfword of P shifted left seven | Three pairs |
| 128P, then 64P | Zero, then the same shifted-P halfword | Four pairs |

Coincident addresses or equal data do not collapse these events.

### Three Seed observations

Before the first Seed-derived clearing store, Seed is observed three times:

- The first observation, **A**, is retained for the final four destinations.
- The second, **B**, determines the second destination.
- The third, **C**, determines the first destination.

Six halfword zero stores follow, at:

1. 64C.
2. 32B.
3. 1,048,576A.
4. 524,288A.
5. 1,048,576A again.
6. 524,288A again.

The second destination is captured before the first store. No dependency call intervenes between the three observations, but they remain separate represented reads; their values are not required to agree.

### Five Reset-state clears

The five explicit zero writes to Reset state have distinct boundaries:

1. After the six Seed-derived clears.
2. After four further calls, displaying four zeros, no arguments, two retained zeros, and no arguments.
3. After eight additional calls. These obtain and forward results, including one result both shifted left eight and unshifted, alongside zeros.
4. After the dependency-derived halfword region, including its complete trailing ten-store sequence described below.
5. After fourteen more calls and twelve halfword stores to literal address zero.

Calls and potentially aliasing stores can change shared memory between clears. An earlier zero write does not substitute for a later one or guarantee the value observed afterward.

### Six dependency-derived halfword groups

Between the third and fourth Reset-state clears, dependencies forward split result components and shifted values. Six principal groups use bases constructed from upper 32-bit result components shifted left 16.

For each group, let **X** denote its own base. The recurring masked-offset destination is X plus the logical-right-14 result of masking X to 24 bits.

| Group | Ordered halfword effects |
|---|---|
| First | Zero at 2X; zero at the masked-offset destination; low halfword of X shifted left two at 2X; low halfword of X shifted left eight at X |
| Second | Zero at 2X; retained halfword from the first group at the masked-offset destination; zero again at 2X; low halfword of X shifted left eight at X |
| Third | Low halfword of X at 2X; retained halfword from the second group at the masked-offset destination; field-derived halfword at 256X plus a dependency-produced offset; low halfword of X shifted left eight at 256X |
| Fourth | Zero at 2X; retained halfword from the third group at the masked-offset destination; zero at 256X plus a newly produced offset; low halfword of X shifted left ten at 256X |
| Fifth | Zero at 2X; retained halfword from the fourth group at the masked-offset destination; zero at 256X plus a newly produced offset; low halfword of X shifted left eight at 256X |
| Sixth | Zero at 2X; retained halfword from the fifth group at the masked-offset destination; zero at 256X plus a newly produced offset; low halfword of X shifted left eight at 256X |

In groups three through six, a two-call sequence supplies the offset between the second and third stores.

The third group’s field-derived data is obtained by masking its base to 30 bits, logically shifting right 20, shifting left 15, then narrowing to a halfword. Under 32-bit bit-vector semantics, that halfword can contain bit 15. It must not be treated as invariably zero.

Under the same semantics, each group base has its low 16 bits clear. Many other narrowed base-derived values therefore are zero; that simplification does not remove their stores.

### Complete trailing sequence after the sixth group

The sixth group’s direct store at 256X is followed by **three doubled-address/direct-address pairs**, then four alternating scaled-address zero stores.

For this subsection only:

- **X** is the sixth group’s main base.
- **M** is X masked to 24 bits, then logically shifted right eight.
- **D** is the low 16 bits of the sixth group’s dependency-produced offset.
- **H** is the retained low halfword of X shifted left eight, already used by the sixth group’s direct 256X store.
- **Y** is X logically shifted right 16.

The following ten halfword stores occur in exactly this order:

| Order | Destination | Data |
|---|---|---|
| 1 | 2M | D |
| 2 | M | H |
| 3 | 2X | D |
| 4 | X | Zero |
| 5 | 2X | D |
| 6 | X | Zero |
| 7 | 8,388,608Y | Zero |
| 8 | 4,194,304Y | Zero |
| 9 | 8,388,608Y | Zero |
| 10 | 4,194,304Y | Zero |

Thus the main-base pair occurs twice after the smaller-base pair. All six stores in those three pairs are required, including the repeated D write at 2X and repeated zero write at X.

No dependency call intervenes in this trailing ten-store sequence. The fourth Reset-state clear follows it. Equal addresses, zero-valued D or H, and overlapping destinations do not authorize omission or reordering.

### Literal-zero and subsequent halfword destinations

After the fourth Reset-state clear, seven call pairs prepare arguments derived from retained zeros. All displayed argument values in this preparation reduce to zero.

Twelve halfword stores then each write zero to numeric address zero. They are unguarded accesses, not skipped null cases. The fifth Reset-state clear follows.

Four subsequent calls forward split result components and produce a pointer-like result. Zero halfwords are stored at twice that result, then at the result itself.

Four later two-call sequences expose secondary pointer-like results. Each of the first three is followed by two doubled-address/direct-address zero-store pairs. The fourth is followed by one such pair.

### Byte-selected writes and word processing

Auxiliary state is initially written with a zero-valued expression after the final secondary-result halfword pair.

A long region then interleaves dependency calls, selector reads, byte writes, and word accesses. A recurring byte operation reads an unsigned byte and writes at its numeric value plus 17. These destinations range from 17 through 272 inclusive.

Selector sources include scaled addresses plus one. Stored bytes include zero, low bytes of dependency results or word reads, and narrowed logically shifted fields. Reobserving the same selector source after calls is a fresh read, not reuse of an earlier selector.

Word destinations frequently include an offset of 20. Stored data includes zeros, selectors, scaled values, dependency results, and words read elsewhere. This recurrence does not establish a common record layout.

Some words are captured before calls and consumed afterward. One captured word supplies its low byte and later its logical-right-22 byte, with fresh selector observations for the two stores. Another captured word-derived value selects a base for ordered byte stores at offsets 17 and one.

### Auxiliary-state lifecycle

The following observations are distinct:

1. **Initial zero write:** before the long byte/word region.
2. **First captured read:** immediately after a word store containing a masked upper field shifted left five. The captured Auxiliary-state value survives seven calls, then supplies data shifted left five for a word store at four times a newly returned destination value plus 20.
3. **Later explicit clear:** after paired-word processing and a high-field byte store.
4. **Post-clear capture:** five calls follow that clear, then a zero word is stored at four times a returned value plus 20. Auxiliary state is read only after that store. Its captured value supplies later byte data and dependency arguments.
5. **Further fresh read:** after additional calls, a word read through the third Reset-selector observation, and a self-referential word store. This fresh Auxiliary-state value is multiplied by 33,554,432 to construct a destination base. That base survives five calls before a word store at base plus 20.

Neither captured value is guaranteed zero. Dependencies and aliasing writes may intervene. The final fresh read cannot be replaced with the post-clear capture.

### Three Reset-selector observations

The first observation selects a zero-byte destination at its value plus 17. Its value survives calls and a separate word-to-byte operation, participates in dependency arguments, and eventually selects a fresh byte read at twice its value plus one.

The second occurs after the post-clear Auxiliary-state capture and five further calls. Its value plus 17 receives the low byte of that captured Auxiliary-state value.

The third follows nine more calls. Its value plus 17 receives the low byte of the same captured value logically shifted right 22. The third selector value survives five calls, then selects a word read at 64 times its value.

That word is stored at four times its own value plus 20. It is also retained through the calls preceding the store addressed by the final fresh Auxiliary-state observation.

The three selector observations need not agree. Their declaration width is unresolved; the unsigned-byte destination bound of 17–272 must not automatically be applied to them.

### Fixed-word observations and other late effects

There are three direct word reads at address 68:

1. After reading a word through a retained base and shifting it left ten, byte 8 is stored at that base plus 17. The first direct Fixed-word read supplies an argument to the next call.
2. After five calls, byte 5 is stored at the same base plus 17. A fresh direct Fixed-word read supplies an argument to the next call.
3. Much later, a third direct read supplies a word store at eight times a dependency result plus 20.

From the result used in the third case, a field is retained by masking to 30 bits and logically shifting right 20. After five calls, a fresh word read at that field plus 68 supplies a word store at four times a newly returned destination value plus 20.

This derived read remains separate even when its address equals 68. None of these four observations is required to agree.

Other late effects include:

- Two word-pair processing sequences involving offsets zero and four, with base plus twelve passed to dependencies.
- A byte store at offset 28 from a scaled result.
- Fresh selector rereads across calls.
- A dependency result logically shifted right 18 and written to Supervisor state.
- Further word stores connecting scaled values through destinations with offset 20.

### Terminal repetition

Before the loop, a dependency result shifted left two supplies a retained 32-bit data value and an initial call-argument value. An unsigned byte is read at address one; its value plus 17 receives the low byte of the retained data.

Each iteration performs five calls, freshly reads the byte at address one, and writes the low byte of the retained data logically shifted right 22 to the selected address plus 17. Five further calls follow. Their last result shifted left two becomes the next iteration’s call-argument value, while the retained byte-data value becomes zero.

The first loop-body byte may be nonzero. Every later loop-body byte is zero. Selectors remain fresh and call arguments can continue changing. The first call of each iteration also receives the previously captured selector shifted left 18.

No exit condition is represented.

## Side effects

Direct memory effects use byte, halfword, and word widths. Destinations include argument-derived and dependency-derived absolute addresses, shared locations, literal zero, and other low addresses.

There is no transaction, rollback, local validation, error translation, or represented cleanup. If progress stops, earlier calls and writes remain part of the observable prefix.

Thread safety, reentrancy, atomicity, interrupt interaction, and synchronization are **documented_only**. No unresolved dependency is assumed to preserve globals, pointed-to memory, or ownership.

## Dependencies

No resolved dependency identity other than F-3ed88ab274dd is supplied.

For opaque references, **F-U0001 through F-U0016** designate the first sixteen static call sites, in order—not sixteen proven distinct executable functions:

- F-U0001–F-U0004: opening calls.
- F-U0005–F-U0008: calls between the first and second Reset-state clears.
- F-U0009–F-U0016: calls between the second and third clears.

Later dependency identities remain **documented_only**. Similar target arithmetic does not establish identity or recursion.

Dependencies receive zero through four displayed arguments. Primary, secondary, and split result channels feed addresses, stored data, and subsequent calls. Complete signatures and calling conventions are unknown.

No-argument calls are not established as pure, and unused results do not make calls optional. Return behavior, memory effects, retention, and release behavior remain unresolved.

## Acceptance examples

These are conditional static expectations, not executed tests. They assume all preceding calls and accesses complete.

1. **Opening order.** For P = 0x1000, V = 0xABCD, and S = 1, the first four halfword stores write 0xABCD at 0x2000, 0x0020 at 0x1000, 0xABCD at 0x80000, and 0x0020 at 0x40000.

2. **Independent Seed observations.** If A, B, and C are respectively 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

3. **All three trailing halfword pairs.** Under 32-bit bit-vector semantics, let the sixth main base be 0x00120000 and its dependency-produced offset be 0x12345678. The smaller base is 0x1200, D is 0x5678, and H is zero. After the sixth group’s direct 256X store, the next six halfword stores are, in order: 0x5678 at 0x2400; zero at 0x1200; 0x5678 at 0x00240000; zero at 0x00120000; 0x5678 again at 0x00240000; zero again at 0x00120000. Four zero stores then alternate between 0x09000000 and 0x04800000 before the fourth Reset-state clear.

4. **Repeated writes remain observable.** If D is zero or the trailing destinations alias, the three pairs still contain six stores. Matching final contents are insufficient acceptance evidence.

5. **Captured Auxiliary state.** A first captured value of 3 supplies later word-store data 96, even if a dependency subsequently changes Auxiliary state.

6. **Post-clear mutation.** If Auxiliary state becomes 0x00400001 before its post-clear capture, the later low-byte data is 1 and its logical-right-22 byte is also 1.

7. **Fresh destination base.** A final fresh Auxiliary-state observation of 2 constructs base 0x04000000. Subsequent mutations do not replace that captured base.

8. **Distinct Fixed-word reads.** Different values supplied by the three direct reads must independently reach the two call arguments and later word store. The derived-address read remains fresh.

9. **Literal-zero access.** If the environment permits all twelve address-zero halfword stores, all twelve occur. If an access faults, no local recovery is specified.

10. **Terminal data and selectors.** Under 32-bit bit-vector semantics, a pre-loop result of 0x00100000 produces retained data 0x00400000. The first loop-body byte is 1; later loop-body bytes are zero. Fresh selectors of 3 and 9 select destinations 20 and 26.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and implicit input/result channels.
- Dependency identities, signatures, preservation rules, ownership effects, and failure behavior.
- Signed-overflow and pointer-conversion semantics.
- Endianness, alignment, permissions, and low-address validity.
- Exact shared-storage widths and overlap relationships.
- Ordinary-memory versus externally observable control-location interpretation.
- Behavior of omitted material.
- Independent machine-level confirmation of the unconditional loop.

These unknowns do not authorize merging observations, dropping repeated stores, assuming cleared state persists across calls, or inventing a device protocol.

## Evidence

Established claims derive from static inspection of the supplied representation: explicit access widths and ordering, arithmetic dependencies, captured versus fresh observations, split-result consumption, five Reset-state clears, and terminal unconditional repetition.

The post-sixth-group tail explicitly contains a smaller-base doubled/direct pair, two main-base doubled/direct pairs, and four alternating scaled-address zero stores. This establishes six pair stores followed by four additional stores before the fourth Reset-state clear.

Supplied annotations report omitted unreachable regions and overlapping shared symbols. They limit completeness and layout confidence; they do not establish behavior for omitted material.

No runtime tests, dependency implementations, or independent execution evidence were supplied. Initialization and control-sequencing interpretations remain inferred intent, not acceptance requirements.
