<!-- Trusted provenance: F-1b13ceeded9f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1b13ceeded9f

## Purpose

F-1b13ceeded9f performs a finite sequence of indirect dependency invocations and ordered memory updates, modifies several global locations, and then enters an unconditional loop containing further calls and byte writes.

No application-level purpose is established. Initialization, reset, and device control are **[INFERENCE]**, not behavioral guarantees. The descriptive global roles used below distinguish access relationships without assigning hardware meaning.

The contract describes conditional execution: each later effect requires every preceding dependency invocation to return and every preceding access to succeed. The supplied representation contains no normal-return path.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit consumption in the represented body. |
| Second | 32 bits | No explicit consumption in the represented body. |
| Third | 32-bit address | Addresses a signed halfword and supplies the numeric basis for other addresses and arguments. |
| Fourth | 16 bits | Supplies repeated opening halfword-store payloads. |

Let **P** denote the numeric value of the third input. Expressions such as **64P** mean multiplication of that numeric address, not an offset within a known object.

The first two inputs are unused in the displayed explicit data flow. Their significance under the actual calling convention remains **documented_only**.

There is no represented length, capacity, validation flag, ownership parameter, or error-output parameter.

### Implicit inputs

The explicit interface is incomplete as a description of required machine state. Execution also consumes:

- An incoming control-flow quantity used to construct the first indirect target.
- An incoming 32-bit quantity shifted left by four for the first call.
- An incoming signed 16-bit quantity shifted left by five for early stores.
- Mutable globals and memory at numerically constructed addresses.
- Primary results, upper portions of represented 64-bit results, and secondary machine results from dependencies.
- Unsigned-byte selectors, including repeated reads at numeric address 1.
- Words at numeric address 68 and at separately computed addresses.

### Outputs, ownership, and preconditions

No return value or normal completion is represented. Observable outputs are dependency invocations, memory writes, global assignments, and continuing loop activity.

Every executed indirect target must be callable under the actual convention. Each executed memory access must support its stated width, permissions, and environmental alignment requirements. Dependency-produced addresses require the same conditions.

No visible checks enforce these requirements. A null third input is not rejected before dependency execution or argument-derived stores.

No explicit allocation, release, ownership transfer, or borrowing policy is established. An address obtained from a dependency is not thereby established to identify allocated storage or to carry a release obligation.

## Behavior

### Widths, arithmetic, and layout

Explicit memory operations distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Address quantities are represented as 32 bits. Some dependency results are represented as 64 bits and consumed through separate low and upper 32-bit portions.

Byte and halfword payloads retain the low eight and low sixteen bits, respectively. Right shifts of unsigned quantities are logical.

Some address constructions use signed conversions, signed multiplication, or signed left shifts. Their overflow and conversion behavior remains **documented_only**. Deductions relying on modulo arithmetic below are conditional on a 32-bit wrapping machine interpretation; they do not assert portable signed-arithmetic semantics.

No complete record, array, or device layout is established. The stated scales and offsets are numeric access relationships. Endianness, atomicity, barriers, and concurrent-observer guarantees are unknown.

Separately represented reads remain distinct events. Where a single store expression requires both a payload read and a destination-selector read without separately capturing their order, their relative evaluation order is not established.

### Opening calls and eighteen halfword stores

Four indirect calls occur before the first explicit store:

1. A call receiving 2P and the incoming implicit 32-bit quantity shifted left by four.
2. A call without displayed explicit arguments.
3. A call receiving 2P twice.
4. Another call without displayed explicit arguments.

The following halfword stores occur in order:

| Group | Ordered destination and payload relationships |
|---|---|
| Initial pair | Fourth input at 2P; shifted implicit signed-halfword payload at P. |
| First repeated pair | Fourth input at 128P; the same shifted implicit payload at 64P. |
| Next three pairs | Fourth input at 128P; low sixteen bits of 128P at 64P. |
| Final four pairs | Zero at 128P; low sixteen bits of 128P at 64P. |

The implicit payload is narrowed after the left shift by five.

There are eighteen stores, including repeated destinations. Acceptance depends on the ordered effects, not merely final contents. Aliasing, special mappings, or external observation may distinguish intermediate writes.

### Clearing-base captures and reset-associated assignments

The clearing-base global has three distinct 32-bit reads before six clearing stores:

- The first capture supplies the last four destinations.
- The second supplies the second destination.
- The third supplies the first destination.

The six halfword stores write zero at these destinations, in order:

| Store | Destination |
|---|---|
| First | Third reading × 64 |
| Second | Second reading × 32 |
| Third | First reading × 1,048,576 |
| Fourth | First reading × 524,288 |
| Fifth | First reading × 1,048,576 |
| Sixth | First reading × 524,288 |

There is no displayed intervening dependency invocation within this group. The three reads nevertheless cannot be replaced contractually by one assumed capture.

The reset-associated global has exactly five explicit zero assignments in the represented finite prefix:

| Assignment | Position |
|---|---|
| First | After these six clearing stores. |
| Second | After four subsequent calls, including four-zero-argument and two-zero-argument invocations. |
| Third | After eight more calls propagating returned values, shifted values, and repeated arguments. |
| Fourth | After the dependency-derived halfword section described below. |
| Fifth | After the subsequent zero-derived halfword section. |

These are individual assignments, not a guarantee that the global remains zero between them. Dependencies and aliasing stores may modify the same storage.

### Dependency-derived halfword updates

After the third reset-associated assignment, call chains consume zero arguments and dependency results. Both portions of represented 64-bit results participate. Upper portions shifted left by sixteen supply six successive address bases.

For each base **B**, a recurring secondary destination is:

**B + ((B masked to 24 bits) logically shifted right by fourteen).**

The secondary offset is generally between 0 and 1,023. For a wrapping 32-bit base formed by shifting left sixteen, it is more constrained; this does not establish a structure-field layout.

The six update families preserve these ordered relationships:

| Family | Halfword effects |
|---|---|
| First | Zero at 2B; zero at the secondary destination; narrowed B shifted left two at 2B; narrowed B shifted left eight at B. |
| Second | Zero at 2B; the first family’s retained final payload at the secondary destination; zero again at 2B; narrowed new B shifted left eight at B. |
| Third | Narrowed B at 2B; the preceding retained payload at the secondary destination; after calls, a mask-and-shift payload at 256B plus a returned offset; narrowed B shifted left eight at 256B. |
| Fourth | Zero at 2B; the preceding retained payload at the secondary destination; after calls, zero at 256B plus a returned offset; narrowed B shifted left ten at 256B. |
| Fifth | The fourth family’s destination progression, with a final payload derived by shifting B left eight. |
| Sixth | The fifth family’s progression, followed by smaller-address updates and repeated clears. |

The third family’s offset-store payload comes from its retained base masked to thirty bits, logically shifted right twenty, shifted left fifteen, and narrowed to sixteen bits.

Under wrapping 32-bit interpretation, bases shifted left sixteen have sixteen low zero bits. Several narrowed payloads consequently equal zero. Their corresponding accesses remain required effects.

After the sixth family, a smaller address is formed by masking that family’s base to 24 bits and logically shifting right eight. Stores use this smaller address, twice it, the original base, and twice that base. A returned offset supplies retained halfword payloads.

Repeated original-base clears follow. Four further halfword clears alternate between the upper sixteen-bit base quantity multiplied by 8,388,608 and by 4,194,304. The fourth reset-associated zero assignment follows.

### Zero-derived stores and secondary-result clears

After the fourth reset-associated assignment, fourteen calls receive zero or zero-derived explicit arguments. The following twelve halfword stores have zero payloads and destinations evaluating to numeric address zero in the represented arithmetic.

These are actual accesses, not conditional no-ops. Whether address zero is writable, inaccessible, aliased, or specially mapped is unknown. The fifth reset-associated assignment follows.

Additional calls supply one primary-result halfword address and four secondary-result halfword addresses:

- The primary address receives zero at twice its numeric value, then at itself.
- Each of the first three secondary addresses receives that two-store pattern twice.
- The fourth secondary address receives the pattern once.

The scratch-associated global is then assigned zero before byte-selected activity begins.

### Byte-selected updates and word relationships

A recurring operation reads an unsigned byte from a computed lookup address and writes one byte at the selected byte’s numeric value plus seventeen. These particular selectors therefore choose destinations 17 through 272. They are byte values, not full-width pointers.

The opening activity includes a dependency-result-derived word clear. Further calls precede a payload write selected by the byte at numeric address 1.

For the recurring relationship paired with a word read at a retained base **A + 4**:

- The lookup address is **1,024 × (A + 8) + 1**.
- **Eight is added to A before multiplication by 1,024.**
- The unsigned byte read at that lookup address selects the destination by adding seventeen.
- The stored byte is the low byte of the word read at **A + 4**.

Thus the lookup is not at **1,024A + 9**. The parenthesized addition changes the accessed address.

The retained base can come from dependency results, secondary results, captured selectors, or earlier address arithmetic. Calls separate many payload writes, later selector rereads, and zero writes. Repeated lookup addresses require fresh reads where represented; an earlier selector need not remain valid.

Other relationships use scales including 2, 4, 16, 64, 128, 2,048, and 8,388,608. Word destinations commonly have a scaled basis plus twenty. Payloads include zero, captured selectors, shifted results, and words read elsewhere.

Direct byte stores also occur at computed-base offsets one, seventeen, and twenty-eight. Some paired writes target offset seventeen before offset one.

A later word-based relationship reads a word at a computed base and another at base plus four; a related dependency argument uses base plus twelve. The first word supplies a lookup basis scaled by 1,024, while the second supplies payload bits. These relationships establish access offsets, not a complete object definition.

### Scratch-associated global: two assignments and three reads

The scratch-associated global has two explicit zero assignments and three distinct 32-bit reads:

| Event | Established relationship |
|---|---|
| Initial zero assignment | After the final secondary-result halfword clears. |
| First capture | After a word store with a thirty-bit-mask-derived payload. Retained across calls, then shifted left five for a word store at four times a later result plus twenty. |
| Later zero assignment | After additional byte and word activity and a call chain. |
| Second capture | After five subsequent calls and a zero word store at four times the resulting value plus twenty. Supplies later payload bytes and call arguments. |
| Third read | After further calls, selector activity, a computed word read, and a self-based word store. Multiplied by 33,554,432 to form a destination retained across calls. |

Neither the first nor second captured value is established to remain zero after its preceding assignment.

Before the third scratch read, the computed word is written at four times its own numeric value plus twenty. After the scratch-derived destination is captured and another call chain executes, the same retained computed word is written at that destination plus twenty.

Potential aliasing applies to these stores as well as dependency effects.

### Selector global: three distinct reads

The selector global is read at three separate stages:

1. A captured reading selects a zero byte store at its value plus seventeen. The capture also contributes to calls and a later unsigned-byte lookup at twice its value plus one.
2. After the second scratch capture and additional calls, a direct reading selects a destination plus seventeen for the scratch capture’s low byte.
3. After further dependencies, another captured reading selects a destination plus seventeen for the low byte of that same scratch capture logically shifted right twenty-two.

The third selector capture is retained across calls. A subsequent word read at sixty-four times that capture supplies the computed word used in the self-based store preceding the third scratch read.

The selector global’s access width is not established merely by conversion to a 32-bit quantity. Unlike explicit unsigned-byte lookup results, these readings have no established 0–255 bound.

### Three direct word reads at numeric address 68

Three separate 32-bit reads target numeric address 68:

1. After a direct byte store of eight at a computed base plus seventeen, a fresh address-68 reading supplies an argument to the following call.
2. After that call chain, a direct byte store of five targets the same location. Another address-68 reading supplies an argument to the next call.
3. Much later, after the second scratch assignment and subsequent scratch and selector activity, a fresh address-68 reading supplies a word-store payload at eight times a newly returned unsigned value plus twenty.

The third read does not reuse either earlier call argument.

A separate subsequent access uses that returned unsigned value masked to thirty bits and logically shifted right twenty. After further calls, a word is read at this reduced value plus 68 and stored at four times a later result plus twenty.

The reduced value ranges from 0 through 1,023. Its word-read starting address therefore ranges from 68 through 1,091. Coincidence with address 68 does not merge this access with an earlier read.

### Supervisor assignment and unconditional loop

A later unsigned 32-bit result is logically shifted right eighteen and assigned to the supervisor-associated global. The assigned numeric value lies between 0 and 16,383. Subsequent dependencies may change that storage.

Further byte lookups, zero stores, and word updates occur before loop entry. Immediately before entry, a result shifted left two supplies a low-byte payload selected by a fresh unsigned-byte read at numeric address 1.

Every loop iteration contains two groups of five indirect calls:

- The first group begins with arguments derived from the current shifted result and the retained selector shifted left eighteen.
- Between groups, address 1 is reread. A byte is written at this fresh selector plus seventeen.
- In the first iteration, that byte is the low byte of the retained pre-loop shifted quantity logically shifted right twenty-two.
- In later iterations, the inter-group payload is zero.
- The second group begins with a shifted result from the first group. Its final result, shifted left two, supplies the next iteration’s first argument.
- The selector captured between groups supplies the next iteration’s selector-derived argument.

No visible exit condition, break, cleanup, or return exists.

## Side effects

Direct effects include ordered byte, halfword, and word writes; repeated global zero assignments; distinct global reads; accesses at low numeric addresses; and an unbounded call-and-byte-write trace if execution reaches and continues through the loop.

No explicit error result, validation failure path, rollback, logging, or recovery mechanism is represented. A fault or nonreturning dependency may leave any already executed prefix of effects.

No dependency is assumed to preserve globals, lookup bytes, addressed memory, or ownership state. Computed stores may alias globals or other later-read storage. Descriptive global roles do not imply distinct objects.

## Dependencies

F-1b13ceeded9f is the only function with a supplied opaque identity. No opaque identities are supplied for its indirect dependencies; their identification remains **documented_only** rather than receiving invented function IDs.

Represented dependency interfaces include zero through four explicit arguments, 32-bit results, 64-bit results consumed in portions, and secondary machine results subsequently used as addresses or arithmetic inputs.

Similar target-construction patterns do not establish identical callees. An invocation without displayed explicit arguments does not establish absence of meaningful machine-state inputs.

Dependency ownership, resource release, failures, preservation guarantees, and nonreturn behavior remain unresolved.

## Acceptance examples

These examples are conditional static deductions, not executed tests. Every example requires preceding calls to return and relevant accesses to succeed.

- **Opening payload:** With fourth input 0x1234, there is one such halfword store at 2P, four at 128P, and four later zero stores at 128P. Final memory contents alone do not demonstrate the required trace.
- **Signed implicit payload:** An incoming signed halfword of −1 produces 0xFFE0 under ordinary machine shift-and-narrow interpretation. This example does not establish portable signed-shift behavior.
- **Null input address:** With P equal to zero, the first argument-derived store targets zero after the opening calls. No validation return intervenes.
- **Clearing-base captures:** If all three readings equal two, the six destinations are 128, 64, 2,097,152, 1,048,576, 2,097,152, and 1,048,576. Three separate reads remain required.
- **Parenthesized lookup address:** For a recurring base A of 16, the payload word is read at 20 and the lookup byte at 24,577: 1,024 × (16 + 8) + 1. If that word is 0x123456AB and the lookup byte is seven, this operation writes 0xAB at address 24. Address 16,393, obtained by placing the eight outside the multiplication, is not this operation’s lookup address.
- **Scratch mutation:** If scratch becomes 0x00400007 before its second capture, its later selector-directed payload bytes are 0x07 and 0x01. The earlier zero assignment does not force them to zero.
- **Selector changes:** Readings of three, nine, and twelve select immediate destinations 20, 26, and 29. The third capture also supplies the later word-read address 768.
- **Address-68 changes:** Distinct values from the three direct reads feed their respective two calls and later store. The subsequent computed-offset read remains a separate event.
- **Continuing loop:** If calls keep returning and accesses succeed, address 1 is reread once between the call groups in each iteration. The inter-group payload is initial-derived once and zero thereafter; no normal return occurs.

## Uncertainties

The following remain **documented_only**:

- Application purpose, complete calling convention, and implicit-input recovery.
- Signed overflow, signed shifts, address conversion, and executable arithmetic semantics.
- Indirect dependency identities, effects, failures, preservation, and ownership.
- Global widths where explicit access evidence is insufficient.
- Aliasing, mapping, alignment, endianness, atomicity, and concurrency behavior.
- Whether low numeric addresses are intentional or accessible.
- Completeness and executable reachability of the supplied representation.

These uncertainties do not justify assuming pure dependencies, merging distinct reads, eliminating repeated writes, or substituting a conventional buffer or record layout.

## Evidence

Established behavior derives from the supplied static representation: represented widths, explicit input use, ordered stores, separately captured reads, dependency-result consumption, address relationships, global assignments, and the unconditional loop.

The recurring word/lookup relationship adds eight to the retained base before multiplying by 1,024, then adds one for the lookup byte address. The paired payload word is read at the retained base plus four.

The supplied material reports omitted unreachable regions and overlapping global symbols. Those reports limit completeness claims and prevent assuming that descriptive globals occupy independent storage; they establish no additional executable behavior.

No implementation access, executable inspection, runtime tests, or smoke runs have been performed.
