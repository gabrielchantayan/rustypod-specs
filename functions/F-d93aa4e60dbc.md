<!-- Trusted provenance: F-d93aa4e60dbc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d93aa4e60dbc

## Purpose

F-d93aa4e60dbc performs an ordered sequence of indirect calls, calculated-address memory accesses, and global-state updates. Its visible control flow ends in an unconditional repeating sequence, with no normal return.

**Established static evidence:** the supplied representation contains byte, halfword, and word accesses; addresses calculated from incoming execution state and dependency results; repeated writes, including writes to numerical address zero; distinct global observations; and a terminal loop without a visible exit.

**Inferred intent:** the clearing patterns and control-like writes are consistent with low-level initialization or configuration. No particular device, subsystem, or application operation is established.

This contract describes the supplied representation, not a validated execution trace. Calling conventions, dependency identities, memory mapping, and some arithmetic semantics remain **documented_only**.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit use. |
| Second argument | 32 bits | No explicit use. |
| Address-bearing argument | Address used in 32-bit calculations | Supplies early call arguments and calculated halfword-store destinations. |
| Payload argument | 16 bits | Supplies five initial halfword writes. |

The address-bearing argument is represented as a pointer to a signed 16-bit element. This does not establish an array, a buffer extent, or ownership. Its numerical address is multiplied, rather than merely advanced through consecutive elements.

Absence of explicit uses of the first two arguments does not establish that their incoming execution-state values are irrelevant under the actual ABI.

### Implicit inputs and named state

Additional inputs include:

- An incoming execution-link value selecting the first indirect target.
- An incoming 32-bit execution value used after a left shift of four.
- An incoming signed 16-bit execution value used after a left shift of five.
- Dependency results, including represented 64-bit results and additional result channels.
- Contents of calculated memory locations.
- Five global locations, designated here as **address seed**, **first control**, **second state**, **global reference**, and **shifted-result state**.

These designations describe roles, not application meanings or source symbols. They do not establish that the locations are disjoint.

### Outputs, ownership, and preconditions

No explicit return value is exposed. If execution reaches the terminal loop and all subsequent operations complete normally, it does not return.

No allocation, release, ownership transfer, structured error result, or rollback mechanism is independently established. Passing an address to a dependency does not establish whether it is borrowed, retained, released, or interpreted as an address at all.

Uninterrupted execution requires callable indirect targets and accessible storage for every reached load and store, with architecture-appropriate permissions and alignment. A valid pointer to one halfword is insufficient: calculated destinations may be remote, overlapping, or zero.

## Behavior

### Widths, arithmetic, and observation rules

A byte is 8 bits, a halfword 16 bits, and a word 32 bits in the represented accesses. Narrow stores retain the corresponding low bits.

For address relationships, let **A** denote the incoming numerical address, **P** the payload, and **T** the incoming signed 16-bit implicit value. Other mathematical symbols below describe values, not implementation identifiers.

Address scaling is numerical: 128 times A is not the address of element 128 in an established array.

**documented_only:** exact treatment of signed overflow, signed left shifts, and pointer conversion. Conditional consequences stated under 32-bit modular arithmetic require that target arithmetic model. They are not portable signed-arithmetic guarantees.

Unsigned right shifts introduce zeros. A represented 64-bit result has separately used low and high 32-bit portions.

The ordering below is the ordering expressed by the supplied representation. It does not independently establish volatile semantics, physical bus transactions, atomicity, or a concurrent-memory model. Separate global evaluations must nevertheless remain distinct in this contract; they cannot be replaced by a shared snapshot without further evidence.

### Initial calls and halfword writes

Four indirect calls precede the first direct store:

1. A call receives twice A and the incoming 32-bit implicit value shifted left by four.
2. A call has no explicit arguments.
3. A call receives twice A in both visible argument positions.
4. A call has no explicit arguments.

If these calls complete, eighteen halfword stores follow without an intervening visible call:

| Store order | Numerical destination | Payload |
|---:|---|---|
| 1 | 2A | P |
| 2 | A | Low halfword of T shifted left by five |
| 3 | 128A | P |
| 4 | 64A | Low halfword of T shifted left by five |
| 5–10 | Three alternating pairs at 128A, then 64A | P, then low halfword of A shifted left by seven |
| 11–18 | Four alternating pairs at 128A, then 64A | Zero, then low halfword of A shifted left by seven |

Aliased destinations do not remove earlier write events. Ordinary-memory final contents follow the later successful stores; memory-mapped effects may depend on every write.

### Address-seed observations and clearing

After those eighteen stores, the address seed is evaluated **three times before the first clearing store**:

| Evaluation order | Retained role |
|---:|---|
| First | Supplies all four later large-multiplier destinations. |
| Second | Establishes the destination for the second clearing store. |
| Third | Establishes the destination for the first clearing store. |

If these observations produce S₁, S₂, and S₃ respectively, six halfword zero stores occur in this order:

1. At 64S₃.
2. At 32S₂.
3. At 1,048,576S₁.
4. At 524,288S₁.
5. Again at 1,048,576S₁.
6. Again at 524,288S₁.

The first observation is retained; it is not reloaded for each large-multiplier store. Conversely, equality of all three observations is not established merely because no explicit store separates their evaluations.

### Five first-control assignments

The first control location has exactly five explicit zero assignments in the visible body:

| Assignment | Position |
|---:|---|
| 1 | Immediately after the six seed-derived halfword stores. |
| 2 | After the following four calls: an all-zero four-argument call, a no-explicit-argument call, an all-zero two-argument call, and another no-explicit-argument call. |
| 3 | After the next eight calls, which include forwarding a result shifted left by eight and forwarding later results into selected argument positions. |
| 4 | After the dependency-derived halfword phase and its trailing repeated clearing stores. |
| 5 | Immediately after the twelve locally zero-derived halfword stores described below. |

These are separate state-changing events at distinct call-sequence boundaries. No explicit read of this location is shown. Neither zero persistence across dependencies nor non-aliasing with other accesses is established.

### Dependency-derived halfword phase

After the third first-control assignment, calls obtain and forward results, including separate halves of represented 64-bit results. Selected 32-bit values shifted left by sixteen establish six successive address bases.

For a base B, a recurring secondary destination is B plus the unsigned quantity obtained by masking B to its low 24 bits and shifting right by fourteen. That offset is between zero and 1,023. No object layout is implied.

The first two base groups each perform four halfword stores:

- A store at twice B.
- A store at the masked-offset destination.
- Another store at twice B.
- A store at B.

Their payloads include explicit zero, retained halfwords, and truncated shifts of B.

The remaining four groups each begin with stores at twice B and the masked-offset destination. Calls then supply an offset, followed by a store at 256B plus that offset and a store at 256B itself. Payloads include zero, retained values, and an extracted field shifted left by fifteen before halfword truncation. One group derives its final halfword from a shift of ten rather than eight.

Under 32-bit modular arithmetic, a base obtained by shifting left by sixteen has a zero low halfword. Further left shifts therefore force several halfword payloads to zero. This does not make all field-derived payloads zero or make their destinations interchangeable.

After the sixth group, additional halfword writes use:

- An address extracted from the last base’s low 24 bits.
- The last base and twice that base.
- Two repetitions of zero writes at addresses formed by multiplying the base’s unsigned upper halfword by 8,388,608 and 4,194,304.

The fourth first-control assignment follows this tail.

### Locally zero-derived writes and returned-address clearing

The next call sequence uses locally established zeros in all visible argument positions. Its following halfword group contains twelve stores whose represented destinations and payloads are all zero.

Unknown callees do not justify inventing nonzero replacements for these retained local values. If numerical address zero is writable, twelve distinct zero-halfword writes occur there. If it faults, progress stops at the first failing access according to platform rules. Whether the representation faithfully identifies this execution state remains **documented_only**.

After the fifth first-control assignment, calls supply an address for two zero-halfword stores: first at twice that address, then at the address itself.

Four later groups use additional result channels as addresses. The first three each perform two repetitions of the same twice-address/address clearing pair; the fourth performs one pair. These channels are not established as allocations, independently declared return values, or owned buffers.

The second state location is then explicitly assigned zero for the first time.

### Central byte-directed and word-state operations

Dense call sequences interleave with word stores at calculated bases plus 0x14, word loads used in subsequent calculations, and byte-selected byte writes.

A recurring operation loads an unsigned selector byte and stores a byte at numerical address selector plus 0x11. This uses the byte as the entire address base, not as an index relative to an established object. Such destinations range from 0x11 through 0x110.

Other selector addresses are formed from retained values or dependency results using scaling by two, four, 1,024, 2,048, or larger factors, followed by an offset of one. Data writes frequently use the low byte of a separately loaded word; later calls precede fresh selector loads and clearing writes. A clear therefore need not select the earlier destination.

Further represented layouts include:

- Word accesses at calculated bases plus 0x14.
- Paired byte stores at base plus 0x11, then base plus one.
- A byte store at a calculated base plus 0x1c.
- Word loads at a base and base plus four, with an address twelve bytes beyond that base passed to a dependency.
- A direct byte write of eight, followed by calls and a direct byte write of five to the same retained base plus 0x11.

These relationships do not establish complete structures, record extents, or bounds.

### Second-state observations and retention

The second state location has two explicit zero assignments and three explicit loads. Their roles are distinct:

1. **Initial zero assignment:** occurs after returned-address halfword clearing, before the central byte and word operations.
2. **First load:** occurs later, after a dependency-derived word store and before another call group. Its value is retained across calls. A subsequent word store at four times a dependency result plus 0x14 uses that retained value shifted left by five.
3. **Second zero assignment:** occurs late, after a selector-directed sequence using two loaded words.
4. **Second load:** occurs after intervening calls and a direct zero-word store at four times a dependency result plus 0x14. This fresh value is retained across further calls. Its low byte and its unsigned right-shift-by-22 result supply two later global-reference-based byte writes. It also supplies shifted call arguments.
5. **Third load:** occurs still later, after additional calls, the final global-reference reload, a reference-derived word load, and a word store using that loaded word. This fresh second-state value is multiplied by 33,554,432 to establish a word-store destination base. That base is retained across another call group; the ensuing store at base plus 0x14 writes the previously loaded reference-derived word.

Neither earlier zero assignment determines any later load across unknown calls and potentially aliasing writes. Conversely, once a value is visibly retained, its subsequent use is not a fresh global load.

### Three global-reference observations

The global reference is evaluated three times:

- **Central observation:** during the central byte-clearing sequence, its numerical value is retained and used directly as the base of a zero-byte store at reference plus 0x11. Later calls use that retained value, and a subsequent selector load uses twice it plus one.
- **First late observation:** after the second-state second load and further calls, a fresh reference supplies the direct byte-store base. The payload is the low byte of the retained second-state value.
- **Second late observation:** after another call sequence, the reference is loaded again and retained. A byte store at this newly observed reference plus 0x11 uses the retained second-state value shifted right by 22. Following further calls, a word is loaded from 64 times this retained reference.

The central observation is not one of the two late observations. None may be replaced with a preserved reference value from another observation. Direct reference-based writes do not first load a selector byte through that reference.

### Fixed-address and subsequent offset-based reads

The word at numerical address 0x44 is independently read three times:

1. After the direct byte write of eight, its value supplies the second argument of a three-argument call.
2. After intervening calls and the direct byte write of five, it is read again for the second argument of a two-argument call.
3. Much later, it is read as the payload of a word store at eight times a dependency result plus 0x14.

No shared preserved value is established among these observations.

After the third read and further calls, a separate word read occurs at 0x44 plus an offset formed by masking that dependency result to its low 30 bits and shifting right by twenty. The offset ranges from zero through 1,023. This freshly read word supplies another word store at four times a later dependency result plus 0x14.

Even when this offset is zero, the later access remains a separate observation of numerical address 0x44.

### Shifted-result state and terminal behavior

Late in execution, an unsigned 32-bit dependency result is shifted right by eighteen and assigned to shifted-result state. The assigned value ranges from zero through 16,383. Shifting the retained value right by nineteen therefore yields zero in subsequent arguments; this does not establish preservation of the global across calls.

Further selector reads, word writes, and calls precede the final loop. Immediately before it, a dependency result shifted left by two supplies a byte payload. An unsigned selector is read from numerical address one, and the payload’s low byte is written to selector plus 0x11.

Each loop iteration:

- Performs a call group using the current shifted dependency value and the retained selector shifted left by eighteen.
- Reloads the selector from numerical address one.
- Writes a byte at the newly selected address plus 0x11.
- Performs another call group and refreshes the dependency-derived value shifted left by two.

The first loop payload is the initially retained shifted value logically shifted right by 22 and narrowed to a byte. The retained payload source is then replaced with zero, so later loop payloads are zero. Selector reads and call-argument values remain dynamic. No exit condition is visible.

## Side effects

Direct effects comprise ordered indirect calls, memory reads and writes, five first-control zero assignments, two second-state zero assignments, and the shifted-result-state assignment.

Dependencies may introduce additional effects. Earlier writes can remain observable after a fault or nonreturning call; no restoration or cleanup path is shown.

No memory barriers, atomicity guarantees, synchronization protocol, thread safety, or reentrancy guarantee is established. Repeated accesses must not be collapsed merely because ordinary-memory final contents might match.

## Dependencies

**F-unknown-01** designates the unresolved indirect-call dependency set. This opaque ID does not assert that all call sites reach one target or that similarly shaped calls share a signature.

Observed requirements include zero through four explicit arguments; ignored results; 32-bit results used as addresses, offsets, and payloads; split 64-bit results; and additional result channels.

Target identities, ABI details, memory effects, global preservation, termination, result validity, and ownership behavior remain **documented_only**. No dependency is established as pure or harmless.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering:** if the first four calls complete, the first direct store writes P as a halfword at 2A.

2. **Initial aliasing:** if A is zero and address-zero writes are permitted, all eighteen initial stores target zero. The last writes zero under the represented arithmetic, but earlier writes remain distinct events.

3. **Seed evaluation roles:** if the memory model permits the three seed evaluations to produce one, two, and three, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. All three observations precede the first store.

4. **Retained second state:** if its first load yields three and a dependency later changes the global to nine, the described shifted word payload remains 96, provided execution continues and the retained value is unaffected.

5. **Fresh late second state:** if the second and third loads yield one and two, respectively, the earlier retained byte payload remains one, while the later destination base is 67,108,864 under 32-bit modular arithmetic.

6. **Fresh references:** if the late observations yield different addresses, their byte writes use those respective bases. The subsequent word read uses 64 times the final retained reference.

7. **Independent fixed reads:** if the three observations at 0x44 yield different words, the two call arguments and later word-store payload use their respective observations. An offset-zero read later remains fresh.

8. **Selector width:** selector 255 produces destination 0x110, not a full-width pointer loaded from the selector location.

9. **Terminal transition:** an initial shifted value of 0xC0400000 produces a zero pre-loop byte and a first-loop byte of one. Later loop payloads are zero; destinations may still change.

10. **Faults:** an inaccessible calculated destination need not produce a normal error return or restore earlier writes.

## Uncertainties

The following remain **documented_only**:

- Function-boundary and calling-convention fidelity.
- Provenance of implicit incoming values and additional result channels.
- Signed overflow, signed-shift, and pointer-conversion semantics.
- Physical widths of global accesses whose declarations are absent, despite their represented 32-bit uses.
- Alignment, endianness, permissions, volatile behavior, and memory-mapped effects.
- Aliasing among globals and calculated addresses.
- Dependency identities, ownership effects, and control transfers.
- Effects of representation warnings about omitted regions and overlapping global symbols.
- Application meaning and real-execution reachability of the terminal loop.

## Evidence

Evidence consists solely of the supplied static representation for F-d93aa4e60dbc.

The represented widths, ordered access relationships, three seed evaluations, five first-control assignments, second-state retention and reload points, three global-reference observations, independent fixed-address reads, and unconditional terminal loop support the established claims.

Initialization intent is inferred. Dependency semantics and target memory behavior are unresolved. No implementation access, runtime execution, smoke run, or runtime tests have been performed.
