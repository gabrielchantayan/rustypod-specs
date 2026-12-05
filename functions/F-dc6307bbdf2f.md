<!-- Trusted provenance: F-dc6307bbdf2f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dc6307bbdf2f

## Purpose

F-dc6307bbdf2f performs an ordered sequence of indirect calls, global-state accesses, and calculated memory writes, then enters unconditional repetition with no visible normal exit.

**Established static evidence:** accesses have represented widths of 8, 16, and 32 bits. Destinations and call arguments depend on explicit inputs, incoming register state, globals, dependency results, and previously loaded memory. Repeated identical stores remain distinct events.

**Inferred intent:** some operations resemble initialization or control-register programming. No device, protocol, reset semantics, object model, or successful initialization outcome is established.

This is a contract for the visible static behavior, not a guarantee that execution reaches any particular point. Every later event depends on earlier calls returning and earlier accesses completing.

## Interface

### Explicit inputs and output

The represented interface has four argument positions and no declared return value.

| Position | Represented width | Visible role |
|---|---:|---|
| First | 32 bits | Not explicitly consumed by the body. |
| Second | 32 bits | Not explicitly consumed by the body. |
| Third | Pointer interpreted through 32-bit address calculations | Opening write destination, numeric address seed, and dependency argument. |
| Fourth | 16 bits | Opening halfword payload. |

The third input is represented as a pointer to a signed 16-bit quantity. The opening operations consume its numeric address, not its pointed-to value.

No length, capacity, allocation descriptor, error-output pointer, or validation flag is visible. The apparent nonuse of the first two arguments does not establish their irrelevance under the original calling convention.

There is no established normal return, success code, or recoverable error result.

### Ambient inputs and preconditions

Execution additionally consumes:

- An incoming control-flow-related value used to form the first call target.
- An incoming register-sized value shifted left by four for that call.
- An incoming signed halfword used in opening stores.
- An address-seed global.
- Two globals designated **control one** and **control two**.
- A distinct **global selector**.
- Additional global state and calculated memory contents.
- Primary, secondary-register, and represented 64-bit dependency results.

These labels describe uses, not independent allocations. Globals and calculated destinations may overlap.

Progress requires executable call targets, returning dependencies, and accessible memory of the relevant widths. No visible validation enforces these conditions.

### Width and arithmetic conventions

A **word** is 32 bits, a **halfword** is 16 bits, and a **byte** is 8 bits. **low16** and **low8** mean retention of the least significant 16 or 8 bits.

Let **A** denote the numeric third-input address, **V** the fourth input’s 16-bit pattern, and **H** the incoming signed halfword. Multipliers apply to numeric byte addresses: twice A is not the next halfword element.

A **conditional 32-bit model** treats word arithmetic as 32-bit bit-vector arithmetic with discarded high bits. The representation also contains signed shifts and arithmetic whose portable overflow semantics are not established. Conclusions using this model are conditional, not assertions of language-defined execution.

Byte order, alignment, memory mapping, and access-fault semantics remain **documented_only**.

## Behavior

### Ordering rules

The visible body is straight-line execution followed by an unconditional loop. No bounds check, recovery branch, or normal-return branch is shown.

Separate stores must remain separate observable events, even when their addresses and payloads coincide. Final memory contents alone do not characterize the behavior.

Dependencies may modify globals and reachable memory. A saved value remains distinct from a subsequent read, and a preceding clear does not prove a later read returns zero.

Ordering between separate statements is represented. The relative order of multiple reads within a single expression is not independently established. For example, a selector-byte read and a payload-word read both precede their associated byte store, without an established mutual order.

### Opening calls and eighteen halfword stores

Four calls precede the first direct store:

1. A call receiving twice A and the incoming register-sized value shifted left by four.
2. A call with no explicit arguments.
3. A call receiving twice A in both visible argument positions.
4. A call with no explicit arguments.

The first target depends on incoming control-flow state.

The opening halfword writes have this order:

| Portion | Ordered writes |
|---|---|
| Initial pair | V at twice A; low16 of H shifted left by five at A. |
| First scaled pair | V at 128 × A; low16 of H shifted left by five at 64 × A. |
| Next three scaled pairs | V at 128 × A; low16 of A shifted left by seven at 64 × A. |
| Final four scaled pairs | Zero at 128 × A; low16 of A shifted left by seven at 64 × A. |

There are eighteen stores in total. Within the eight scaled pairs, the first destination receives V four times and zero four times; the second receives one H-derived payload and seven A-derived payloads.

Aliasing does not alter this event order.

### Three seed reads and six clearing stores

The address-seed global has three distinct evaluations before the six clearing stores:

- **S₁:** saved for the four large-scale destinations.
- **S₂:** used to prepare the destination at 32 times the seed.
- **S₃:** used for the first store, at 64 times the seed.

The halfword-zero destinations, in order, are:

| Event | Numeric destination |
|---:|---|
| 1 | 64 × S₃ |
| 2 | 32 × S₂ |
| 3 | 1,048,576 × S₁ |
| 4 | 524,288 × S₁ |
| 5 | 1,048,576 × S₁ |
| 6 | 524,288 × S₁ |

No dependency call separates these seed evaluations. Their equality nevertheless requires a stability assumption; concurrency and special memory behavior are unresolved.

Control one is cleared afterward. Further clears separate subsequent call groups.

### Result-derived halfword programming

The next region interleaves dependency chains, result forwarding, zero-filled argument groups, and halfword writes. Some dependency results are represented as 64 bits, with their low and high 32-bit portions consumed separately. Their original calling-convention meaning is unresolved.

Several working addresses are dependency-derived words shifted left by sixteen. For such an address **B**, visible halfword destination forms include:

- Twice B.
- B.
- B plus the unsigned value extracted from bits 14–23 of B.
- 256 × B.
- 256 × B plus a dependency-derived offset.

Payloads include zero, truncated shifted addresses, saved payloads from earlier groups, and truncated dependency results. Calls sometimes separate payload preparation from its eventual store.

Under the conditional 32-bit model, B has sixteen low zero bits. Shifting B left by eight or ten therefore produces a zero low16 payload. This does not remove the associated write or establish that its destination is harmless.

Later operations form a smaller address from the low 24 bits of a working address shifted right by eight. Writes occur at that smaller numeric address and its double, followed by repeated writes at another working address and its double. Two repeated pairs of halfword-zero writes use destinations scaled by 8,388,608 and 4,194,304 from an extracted word. Control one is cleared again.

These calculations do not establish a contiguous allocation or complete structure layout.

### Dedicated zero-address halfword group

A subsequent group explicitly reduces its working quantities to zero, passes zero-derived call arguments, and performs twelve halfword-zero stores.

Their destination forms retain this order:

| Events | Destination forms |
|---|---|
| 1–4 | Twice the zero pointer; the zero pointer; twice the zero pointer; the zero pointer. |
| 5–8 | Zero multiplied by 256; 128; 134,217,728; 67,108,864. |
| 9–12 | Zero multiplied by 256; 128; 256; 128. |

All twelve numeric destinations and payloads are zero. These are stores, not null checks. Whether address zero is writable, traps, or denotes special storage is **documented_only**.

After another control-one clear, additional halfword-zero writes use pointer-like dependency results and doubled versions of those numeric addresses. Some repeated pairs consume secondary-register results.

Control two is then explicitly assigned zero.

### Byte selection and word updates

A large later region interleaves call chains with byte and word accesses.

A recurring operation loads an unsigned selector byte from calculated memory, interprets its value as a numeric address base, and writes a byte at that value plus 17. For these explicit byte-loaded selectors, destinations range from 17 through 272 inclusive.

Selector-load locations include scaled dependency results, twice or four times previous selector values plus one, and calculated record positions multiplied by 1,024 plus one.

Byte payloads include zero, low8 of shifted dependency results, low8 of separately loaded words, low8 of unsigned words shifted right by 22, and other extracted fields.

Many word destinations have an additive offset of 20 bytes, but their base multipliers vary. Payloads include saved selectors, zero, scaled results, shifted addresses, and values loaded elsewhere.

Local layout evidence includes:

- Byte stores at offsets 17 and 1 from a common base, in that order.
- Word reads at offsets 0 and 4 from calculated record bases.
- Addresses 12 bytes beyond calculated record bases passed to dependencies.
- A byte store 28 bytes beyond a scaled base.
- A byte at a calculated base plus 17 assigned 8 and later 5.

These offsets do not establish record counts, allocation extents, ownership, or a uniform array stride.

### Four distinct low-address word-read events

The body contains **three explicit word reads at numeric address 68**, followed by a separate word read at **68 plus an extracted field**. These are distinct evaluations, not uses of one cached word.

Their ordering and consumers are:

| Event | Position and read | Consumer |
|---|---|---|
| First | After a byte at a calculated base plus 17 is assigned 8, read a 32-bit word at address 68. | Second argument of a three-argument call. The first and third arguments are the same saved word-derived quantity shifted left by ten. |
| Second | After that call and four further calls, the same calculated byte is assigned 5. Then read a fresh 32-bit word at address 68. | Second argument of a two-argument call; its first argument is the preceding chain’s result shifted left by two. |
| Third | Much later, after further calls, byte accesses, and global-state operations, read a fresh 32-bit word at address 68. | Payload of a word store at eight times a dependency-derived word plus 20. |
| Fourth | After the third read and store, and a further five-call chain, read a word at 68 plus an extracted field. | Payload of a word store at four times the latest dependency-derived result plus 20. |

The extracted field for the fourth event comes from the dependency-derived word that supplied the third event’s destination scale. It retains bits 20–29 as an unsigned value, giving a range of zero through 1,023. The fourth read’s numeric address therefore ranges from 68 through 1,091 under the represented unsigned interpretation. Alignment is not established.

If that field is zero, the fourth event also reads address 68, but it remains a fresh evaluation.

The second argument read after assignment of 5 must not reuse the value read after assignment of 8. Neither earlier argument read supplies the later store payload by implication. Intervening dependencies may change address 68; calculated writes may also alias it.

The 8/5 byte sequence and its two argument reads precede the late control-two and global-selector sequence below. The third and fourth low-address reads follow that sequence.

### Saved and fresh control-two state

Three distinct control-two reads affect later updates:

1. **Earlier saved read:** taken during the word-update region before intervening calls. Its saved value, shifted left by five, later supplies a word store at four times a dependency-derived destination value plus 20.
2. **Late saved read:** taken after another explicit control-two clear, a dependency chain, and a calculated word-zero store. The calls and possible destination overlap prevent treating this read as necessarily zero. Its saved value supplies later byte payloads and call arguments.
3. **Later fresh read:** taken after further calls, selector-dependent byte writes, and a selector-scaled word read and store. This fresh control-two value is multiplied by 33,554,432 to prepare a destination base. Calls intervene before a word is stored at that saved base plus 20.

The third read is not interchangeable with either saved read.

### Three global-selector reads

The global selector likewise has three distinct reads:

| Read | Use |
|---|---|
| First | Earlier byte clear at the selector value plus 17. |
| Second | After the late saved control-two read and further calls, selects a destination receiving low8 of that saved control-two word. |
| Third | After another call chain, is reread and saved; selects a destination receiving low8 of the saved control-two word shifted right by 22. |

After the third selector read and its byte write, further calls occur. A word is read at 64 times that saved selector. Its value is stored at four times its own numeric value plus 20.

The fresh destination-forming control-two read follows that store. Its scaled destination later receives the same saved word.

The global selector’s storage width and signedness remain unresolved. The 17–272 destination bound applies to explicit unsigned-byte loads, not automatically to this global.

### Remaining operations and terminal repetition

Later operations include the third and fourth low-address word reads described above, fresh byte-selector evaluations separated by calls, and additional word updates.

A dependency-derived unsigned word shifted right by eighteen is assigned to another global. Its represented range is zero through 16,383. Shifting its saved value right by nineteen therefore yields zero; this constrains the argument, not the dependency’s effects.

Additional zero-derived and dependency-derived word stores precede terminal repetition.

At the terminal transition, the selector index is explicitly zero. An unsigned selector byte is loaded at numeric address 1. A byte at that selector plus 17 receives low8 of a dependency-derived word shifted left by two.

That shifted word also becomes the initial saved loop-payload source. Under the conditional 32-bit model, its low two bits are zero.

Each iteration contains:

- Five calls, beginning with the current word and the previously saved selector shifted left by eighteen.
- A fresh unsigned-byte read at address 1.
- A byte write at the newly selected value plus 17.
- Five more calls, beginning with the preceding chain’s result shifted left by two.
- Replacement of the current word by the final result shifted left by two.
- Clearing of the saved loop-payload source.

The first loop byte write uses low8 of the unsigned initial payload source shifted right by 22. Every subsequent loop byte write has payload zero. The pre-loop byte write is separate and uses the initial word’s low8.

Dependencies may change address 1 between reads. No visible condition exits the loop.

## Side effects

Observable effects include calls, repeated global and low-address reads, global assignments, halfword stores, selector-dependent byte writes, word updates, and ongoing terminal activity.

In particular, the three fixed-address word reads at 68 and the later field-offset read are separate memory events with different consumers. Observing only their eventual store payloads would omit the two earlier call-argument reads.

No allocation, release, reference-count operation, or ownership transfer is independently established. Passing an address does not establish borrowing, retention, ownership, or release by a dependency.

There is no visible rollback or cleanup path. A fault, nonreturning dependency, trap, or external interruption may leave any completed prefix of effects in place.

Reentrancy, concurrency safety, atomicity, barriers, and processor or device ordering guarantees are **documented_only**.

## Dependencies

F-dc6307bbdf2f is the only identity established by the supplied opaque mapping. No verified opaque IDs are available for its indirect callees; their identities and individual contracts remain **documented_only**.

Repeated call-target construction does not independently prove shared identity or behavior.

Visible call interfaces use zero through four explicit argument positions, forwarded results, separately consumed 32-bit result halves, and secondary-register values interpreted as addresses or integers.

Dependencies are not assumed to preserve globals or memory, validate addresses, return normally, or own, allocate, retain, or release storage.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Opening order:** if calls return and destinations are writable, the store of V at twice A precedes the H-derived store at A and all eight scaled pairs.

2. **Truncation:** H equal to 2,047 produces the halfword payload 65,504 when shifted left by five. H equal to 2,048 produces low16 equal to zero. No saturation is visible.

3. **Opening aliasing:** if A is zero and accesses complete, all eighteen opening writes target zero. They remain eighteen ordered events.

4. **Changing seed:** seed reads of 1, 2, and 3 select clearing destinations 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288.

5. **Dedicated zero group:** writable numeric address zero receives twelve separate halfword-zero writes, not ten or one deduplicated write.

6. **Selector bounds:** explicit selector-byte values 255 and zero select destinations 272 and 17 respectively. This does not constrain the global selector.

7. **Independent address-68 values:** if the first, second, and third fixed-address reads yield 11, 22, and 33, the two earlier calls receive second arguments 11 and 22 respectively, and the later word store receives payload 33. Reusing 11 for all three is inconsistent with the separate evaluations.

8. **Zero extracted field:** if the fourth low-address event’s field is zero and its fresh read yields 44, its word-store payload is 44 even if the third read at address 68 yielded 33.

9. **Saved versus fresh control:** if the late saved control-two read yields 1 and the later fresh read yields 2, the saved byte payloads derive from 1; the later destination base is 67,108,864 under the conditional model.

10. **Distinct selector reads:** global-selector values 10, 20, and 30 select byte destinations 27, 37, and 47. The later word read uses the saved third value and reads address 1,920.

11. **Terminal payload:** an initial shifted word of 0xFFFFFFFC is conditionally reachable from 0x3FFFFFFF shifted left by two. Its pre-loop byte payload is 252, its first loop payload is 255, and subsequent loop payloads are zero.

12. **Interrupted prefix:** a nonreturning dependency or failed access prevents any guarantee of later writes or loop entry. Earlier effects are not visibly restored.

## Uncertainties

The following remain **documented_only**:

- Original purpose and calling convention.
- Indirect dependency identities and contracts.
- Reliability of represented ambient and secondary-register inputs.
- Global widths not established by explicit typed accesses.
- Global-selector width and signedness.
- Aliasing among globals, calculated records, and low-address memory.
- Stability of repeated reads, including seed, selector, control, and address-68 reads.
- Memory mapping, byte order, alignment, overflow, and signed-shift semantics.
- Concurrent writers, interrupts, external termination, and behavior absent from the supplied representation.

These unknowns do not justify merging reads, deleting repeated stores, or assuming cleared state remains zero.

## Evidence

This contract uses static inspection of the supplied representation only. Names, comments, prior prose, and reviewer feedback are not independent behavioral proof.

Established evidence includes represented access widths, arithmetic destinations, call-argument positions, result uses, three seed evaluations, twelve dedicated zero-address halfword stores, distinct saved and fresh global reads, and unconditional terminal repetition.

The low-address evidence specifically distinguishes two address-68 reads consumed as call arguments after byte assignments of 8 and 5, a later address-68 read consumed as a word-store payload, and a subsequent read at 68 plus an extracted field consumed by another word store.

Initialization or hardware-programming purpose remains inference. No runtime tests, execution traces, dependency inspection, or memory-map verification have been performed.
