<!-- Trusted provenance: F-ac7ba5c4911c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ac7ba5c4911c

## Purpose

F-ac7ba5c4911c performs an ordered sequence of indirect calls, address calculations, global accesses, and byte, halfword, and word stores. If execution reaches its final phase, it repeats an unconditional loop without a visible return path.

The supplied static representation establishes these effects, but not their application-level meaning. Initialization, hardware configuration, and encoded-operation execution are possible interpretations, not requirements.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, ordering, arithmetic dependencies, and control flow.
- **Inferred intent:** possible explanations that do not determine acceptance.
- **documented_only:** unresolved behavior requiring additional interface, dependency, memory-map, or instruction-level evidence.

Every later-stage requirement is conditional on preceding calls returning and preceding accesses succeeding.

## Interface

### Explicit arguments

| Position | Represented type information | Established use |
|---|---|---|
| First | 32-bit unspecified value | No explicit use in the represented body |
| Second | 32-bit unspecified value | No explicit use in the represented body |
| Third | Pointer to signed 16-bit storage; also interpreted as a 32-bit numeric address | Supplies initial destinations and shifted address values |
| Fourth | 16-bit unspecified value | Supplies repeated opening halfword payloads |

The third argument is not simply an array base. Its numeric address is doubled and multiplied by 64 and 128. These calculations do not mean element indexing or small offsets within the designated object.

There is no explicit size, capacity, access-permission, or validity argument.

### Additional entry state

The body also consumes:

- A 32-bit entry quantity shifted left by four for the first call.
- A signed 16-bit entry quantity shifted left by five for opening stores.
- A link-like entry quantity used to calculate the first call target.
- Global state and calculated-address storage.
- Secondary call-produced register values not represented as ordinary return values.

The four explicit arguments therefore do not fully specify a reproducible invocation.

### Global-state labels

The following labels describe storage roles without assigning application semantics:

| Label | Role |
|---|---|
| **Opening address global** | Supplies three distinct 32-bit reads before the first global-derived clearing store |
| **Repeated-clear global** | Explicitly assigned zero at several phase boundaries |
| **Snapshot global** | Zeroed twice; separately reread for word payloads, byte payloads, call arguments, and a large-multiplier destination |
| **Direct-selector global** | Separately read for displacement-17 writes and a later multiplier-64 word-read address |
| **Published-shift global** | Receives an unsigned dependency result logically shifted right by 18 |

The source does not provide complete declarations for these globals. In particular, a conversion of a global value to 32 bits does not independently establish its underlying access width.

### Outputs and preconditions

No ordinary return value is represented. The continuing path is non-returning.

Outputs are dependency calls, memory writes, global changes, and repeated terminal-loop accesses. No allocation, release, ownership transfer, or resource-preservation guarantee is established.

Every reached address must permit the represented access. This includes numeric address zero, address 1, address `0x44`, and addresses unrelated to the third argument’s object. Every reached indirect target must be executable.

No visible validation establishes these conditions.

## Behavior

### Widths, arithmetic, and layout

The representation uses 8-bit bytes, 16-bit halfwords, 32-bit words, and split 64-bit call results. A split result’s low and high 32-bit words have distinct uses.

A byte or halfword payload retains only its low 8 or 16 bits. Explicit unsigned right shifts are logical. Bit positions below are numbered from zero at the least significant bit.

Address formulas denote numeric byte addresses. Advancing a pointer to 32-bit storage by three elements, however, contributes 12 bytes.

Some shifts and multiplications have signed 32-bit intermediates. Their overflow and address-wrapping behavior is **documented_only**. Where this contract discusses truncating 32-bit bit patterns, that interpretation is explicit; it is not a general promise of portable signed arithmetic.

Byte order and alignment requirements are unresolved. Represented access widths remain significant regardless of byte order.

### Opening calls and stores

Four indirect calls precede the first explicit store:

- The first receives twice the third-argument address and the additional 32-bit entry quantity shifted left by four.
- The second has no explicit arguments.
- The third receives twice the third-argument address in both visible argument positions.
- The fourth has no explicit arguments.

Let **A** be the third argument’s numeric address, **V** the fourth argument, and **H** the low halfword of the additional signed entry quantity shifted left by five.

The opening halfword-write trace consists of a write of V at 2A, a write of H at A, and eight alternating pairs at 128A and 64A:

| Pair | Payload at 128A | Payload at 64A |
|---|---|---|
| First | V | H |
| Second through fourth | V | Low halfword of A shifted left by seven |
| Fifth through eighth | Zero | Low halfword of A shifted left by seven |

There are 18 explicit halfword stores in this phase. No dependency call intervenes among them. Aliasing does not authorize collapsing repeated stores.

### Three opening global reads and clearing

Before the first clearing store, the opening address global is read three times, in this order:

1. A 32-bit snapshot retained for the large-multiplier destinations.
2. A separate 32-bit read used to calculate the multiplier-32 destination.
3. A separate 32-bit read used to calculate the multiplier-64 destination.

The six halfword-zero stores then target, in order:

| Store | Destination source |
|---|---|
| First | Third read multiplied by 64 |
| Second | Second read multiplied by 32 |
| Third | First snapshot multiplied by 1,048,576 |
| Fourth | First snapshot multiplied by 524,288 |
| Fifth | First snapshot multiplied by 1,048,576 |
| Sixth | First snapshot multiplied by 524,288 |

There are no visible calls between these reads, but their values are not established as equal. Shared storage, access-sensitive storage, or aliasing may distinguish them.

The repeated-clear global is then assigned zero. Further zero assignments delimit later phases. None proves preservation across intervening calls or potentially aliasing stores.

### Call-result and halfword phases

The following call chains include calls with four zero arguments, calls using captured results and shifted forms, and calls passing the low and high words of 64-bit results separately. High result words contribute shifts by 19, 16, and two bits.

Several middle phases construct a 32-bit address quantity from a result word shifted left by 16. Their halfword destinations include:

- Twice that quantity.
- The quantity itself.
- The quantity plus the logical right shift by 14 of its low 24 bits.
- The quantity multiplied by 256.
- That multiplied destination plus a subsequently obtained call result.

Payloads include explicit zero, previously captured halfwords, narrowed shifts, and a halfword formed by masking to 30 bits, shifting right by 20, then shifting left by 15.

Under a truncating 32-bit interpretation, an address formed by shifting left by 16 has a zero low halfword. Narrowing its further shifts by eight or ten likewise gives zero. The masked-and-shifted halfword can retain only bit 15: its possible values are zero and `0x8000`, not an unrestricted configuration value.

Offset-producing calls separate earlier stores from later offset-dependent stores. The offset destination is written before the corresponding unoffset multiplier-256 destination.

A later subphase derives an address by masking a previous address to 24 bits and logically shifting right by eight. It writes halfwords at twice this derived address and at the address itself, then resumes writes at the earlier address and its double. Four subsequent zero stores alternate between multipliers 8,388,608 and 4,194,304 of a captured logical-right-shift-by-16 quantity.

### Explicit-zero and secondary-result clearing

Another phase explicitly initializes working quantities to zero and passes their shifted forms to dependencies. On the represented dataflow, twelve ensuing halfword-zero stores target numeric address zero. Intervening calls do not establish that zero-address storage is valid.

A further call chain supplies a pointer-like result. Zero halfwords are written at twice its numeric value and then at the value itself.

Four subsequent groups use secondary call-produced quantities as halfword addresses. Each of the first three groups writes two pairs at the doubled and undoubled address; the fourth writes one pair. Every payload is zero. These secondary quantities require an unresolved calling convention.

The snapshot global’s first explicit zero assignment follows this clearing sequence.

### Byte-selected writes and word fields

A long later phase repeatedly reads selector bytes from calculated addresses, writes bytes at the selector’s numeric value plus 17, and interleaves these writes with indirect calls.

A selector is an unsigned byte, not an implicit object pointer. Such selected destinations lie between numeric addresses 17 and 272 inclusive. No hidden base is established.

Payloads include low bytes of word reads, shifted result fragments, and zero. Selector-read addresses use different scales, including two, four, 16, 64, 128, 1,024, 2,048, and larger multipliers. A selector reread after calls is a new access, even when its address expression repeats.

Word stores at displacement 20 likewise use differing scales, including four, eight, 16, 512, and 4,096. These do not establish a uniform record stride. Some publish scaled quantities; others copy captured words or clear storage.

Other visible layouts include paired byte writes at displacements 17 and 1 from the same calculated base, a byte write at displacement 28, and calculated word groups read at displacements zero and four. A pointer advanced three word elements is passed to dependencies; that is a 12-byte advance.

Within compound expressions containing independent source reads, exact operand-read ordering is not established beyond the represented data dependencies. This does not erase ordering across separate accesses and calls.

### Snapshot-global reads and retention

The snapshot global has three distinct reads after its first zero assignment:

**First snapshot.** Much later, after intervening calls and other stores, the function performs a word store derived from a split call result, then reads the snapshot global. Calls follow. A later word store at a call-derived multiplier-four destination plus 20 receives this captured value shifted left by five. It is not a fresh read at the eventual store.

**Second snapshot.** Still later, the snapshot global is explicitly zeroed again. A five-call chain follows, then a zero word store at a call-derived multiplier-four destination plus 20. Only then is the global read again.

This second snapshot survives further calls and supplies:

- A low-byte payload at a destination obtained from a fresh direct-selector-global read plus 17.
- A call argument shifted left by two.
- A later call argument logically shifted right by six.
- A later byte payload consisting of its logical-right-shift-by-22 low byte.

Its value is not established as zero merely because the earlier explicit assignment was zero.

**Third snapshot.** After the second snapshot’s byte writes, another call chain precedes a word read through the direct-selector-derived multiplier-64 address. That word is written at four times its own value plus 20. The snapshot global is then freshly read and multiplied by 33,554,432.

This third snapshot determines a later word-store destination plus 20. A call chain intervenes between destination capture and that store. The stored payload remains the previously read multiplier-64 word, not the third global snapshot.

### Direct-selector-global reads

The direct-selector global is read at separate stages; it is not merely another byte selected from memory.

An earlier read supplies a numeric destination plus 17 for a zero byte write. Its captured value also supplies subsequent call arguments and, after calls, an address of twice that value plus one for a new selector-byte read.

In the late snapshot phase:

1. A fresh direct-selector-global read supplies the destination for the second snapshot’s low-byte write.
2. Several calls intervene.
3. Another fresh direct-selector-global read supplies the destination for the second snapshot’s right-shift-by-22 byte write.
4. After another call chain, this latter captured selector value supplies the address multiplied by 64 for a 32-bit word read.

The two displacement-17 writes may target different addresses. The multiplier-64 word read uses the later captured value, not a new direct-selector-global read.

The global’s underlying width and signedness are **documented_only**; it must not be restricted to an 8-bit selector range without further evidence.

### Fixed and calculated low-address word reads

At one stage, a word is read through a retained pointer-like address and shifted left by ten. The function then writes byte value 8 at that address plus 17.

A distinct 32-bit read from numeric address `0x44` supplies an argument to the following call. After intervening calls, byte value 5 is written at the same retained address plus 17. Another distinct read from `0x44` supplies an argument to the next call.

Much later, after additional calls and byte writes, `0x44` is read a third time. Its word value is stored at eight times a newly obtained unsigned result plus 20.

From that same result, the function captures the quantity obtained by masking to 30 bits and logically shifting right by 20. After a further call chain, a separate word read from this calculated quantity plus `0x44` supplies a word store at a call-derived multiplier-four destination plus 20.

The calculated read equals a fixed-address `0x44` read only when the calculated quantity is zero. Neither equality nor stability of the three fixed-address reads is established.

### Final publication and terminal loop

A dependency-produced unsigned word is logically shifted right by 18 and assigned to the published-shift global. Its assigned value is between zero and 16,383. Later calls may change that global.

Before the loop, zero-derived selector bases cause repeated byte reads from numeric address 1. Other late effects include a word store using a secondary call-produced address, an explicit zero word store, and additional scaled word publications.

Let **R** denote the dependency word captured immediately before the final byte-write sequence, and **S** its 32-bit left-shift-by-two bit pattern.

The function reads a selector byte from address 1 and writes the low byte of S at that selector’s numeric value plus 17.

Each loop iteration then has two five-call groups separated by a selector reread and byte write:

- The first group’s initial call receives the retained shifted dependency word and the preceding selector shifted left by 18. Four calls without explicit arguments follow.
- The selector is freshly read from address 1. The function writes the current payload source logically shifted right by 22, narrowed to one byte, at the new selector plus 17.
- The second group’s initial call receives the last first-group result shifted left by two. Four calls without explicit arguments follow.
- The last result, shifted left by two, becomes the retained first-call argument for the next iteration. The byte-payload source becomes zero.

The first loop payload is the low byte of S logically shifted right by 22. It contains **R’s original bits 20 through 27**. Every subsequent explicit loop payload is zero.

The first-call argument continues to change from dependency results even though later byte payloads are zero. No exit condition is visible.

## Side effects

The function writes outside the third argument’s designated object and accesses globals, low numeric addresses, dependency-derived storage, and secondary-result-derived storage.

Repeated writes and fresh reads are distinct events. Earlier zeroing does not authorize replacing later global reads with zero. Retained snapshots, conversely, do not become fresh reads merely because calls intervene.

No explicit allocation or release is established. Dependencies may retain addresses, mutate memory or globals, invalidate storage, acquire resources, or release resources; none of these behaviors is guaranteed or excluded.

There is no visible error result, rollback, recovery branch, validation failure path, or cancellation check. A fault after earlier writes leaves no represented mechanism to undo them.

## Dependencies

**F-unknown-001** collectively labels unresolved indirect dependencies. It does not assert that different calls share a target or signature.

Established properties include an entry-derived first target, later numerically calculated targets, varying explicit argument counts, 32-bit results, split 64-bit results, and secondary register outputs.

Individual identities, effective signatures, global preservation, memory effects, ownership, failures, and return guarantees are **documented_only**. No requirement assumes that a dependency preserves globals or releases memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening addresses.** With A equal to `0x100`, the first two halfword destinations are `0x200` and `0x100`. The alternating destinations are `0x8000` and `0x4000`; the address-derived halfword is `0x8000`.

2. **Independent opening reads.** If the opening global’s first, second, and third reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

3. **Retained first snapshot.** If the first snapshot-global read yields 3, and a later call changes that global to 9, the specified later shifted payload remains 96, where the shift is valid.

4. **Second snapshot.** If the second snapshot is `0x00400001`, its low-byte and right-shift-by-22 byte payloads are both 1. Its right-shift-by-six call argument is `0x10000`. The preceding zero assignment does not alter these consequences.

5. **Fresh direct selectors.** If the two late direct-selector-global reads yield 20 and 40, their writes target 37 and 57. The later multiplier-64 word read targets 2,560.

6. **Distinct word sources.** If the three fixed `0x44` reads yield different words, each corresponding call or store uses its own read. If the later calculated quantity is 1, the calculated source address is `0x45`, not `0x44`.

7. **Terminal payload.** With R equal to `0x01234567`, S is `0x048D159C`. The initial pre-loop byte is `0x9C`; the first loop byte is `0x12`; later loop bytes are zero.

8. **Changing loop selector.** If a dependency changes address 1’s byte from 20 to 40 before the next reread, the next loop write targets 57 rather than 37.

9. **Continued execution.** If all calls return and accesses succeed indefinitely, control remains in the terminal loop. Normal return is not an acceptance outcome.

## Uncertainties

The following remain **documented_only**:

- Complete external calling convention and additional entry-state provenance.
- Dependency identities, signatures, secondary outputs, and preservation rules.
- Exact signed-overflow, pointer-conversion, and address-wrapping semantics.
- Global declarations, access widths where undeclared, overlap, and hardware meaning.
- Byte order, alignment, memory permissions, and validity of low addresses.
- Relative evaluation order of independent reads within compound expressions.
- Dependency termination, faults, asynchronous interference, and omitted behavior.
- Application meaning of the repeated writes and field-like displacements.

No inferred purpose resolves these unknowns.

## Evidence

This contract uses only the supplied static representation. Established findings come from explicit access widths, separate global reads, retained snapshots, arithmetic dependencies, call boundaries, split-result extraction, and unconditional loop control.

The supplied material reports removed unreachable regions and overlapping global storage. Their original behavior and layout are not independently established here.

No implementation inspection, dependency inspection, runtime execution, or tests have been performed. Acceptance examples express conditional consequences, not observed results.
