<!-- Trusted provenance: F-baf07f73b47c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-baf07f73b47c

## Purpose

F-baf07f73b47c performs an ordered sequence of indirect calls, integer-derived memory accesses, and global updates, followed by an unconditional repeating phase. The supplied representation contains no normal return.

Initialization, clearing, or device programming is **inferred intent**, suggested by repeated zero writes and recurring access patterns. No application-level purpose, device, protocol, or successful initialization condition is established.

This contract distinguishes:

- **Established static evidence:** represented operations and dataflow, conditional on execution reaching them and preceding dependencies returning.
- **Inferred intent:** interpretations not established by those operations.
- **documented_only:** behavior unresolved by the supplied material.

The contract describes represented behavior, not independently verified executable behavior.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use shown. |
| Second | 32-bit opaque value | No explicit use shown. |
| Third | Pointer represented through a 32-bit address, nominally addressing a signed 16-bit object | Its numeric address supplies destinations and call arguments. |
| Fourth | 16-bit opaque value | Repeatedly stored during the opening phase. |

The third input is not established to identify an array. Multiplying its numeric address produces scaled absolute destinations, not array-element offsets. No explicit read of the original 16-bit object precedes its overwrite.

### Implicit entry state

The routine also consumes:

- An incoming word-sized register value, shifted left four bits for an early call.
- An incoming signed 16-bit register value, shifted left five bits and narrowed for opening stores.
- An incoming control-register value contributing to the first indirect call target.

The origins and calling-convention status of these values are **documented_only**. The four explicit inputs do not completely determine the represented execution.

### Outputs, errors, and preconditions

No explicit return value, status result, or error channel is represented. Outputs comprise direct memory writes and effects of indirect dependencies.

If execution reaches the final repeating phase and dependencies continue returning, there is no normal completion. A dependency may instead block, fault, terminate execution, or transfer control elsewhere; its behavior is unknown.

Every reached call target must support the actual machine interface. Every reached memory access must be permitted at its actual width and alignment. No local validation establishes these conditions. A valid third-input pointer is insufficient because later accesses use globals, dependency results, auxiliary register outputs, and low numeric addresses.

No represented recovery branch handles an invalid address or unsuccessful dependency result.

## Behavior

### Numeric model and descriptive labels

The representation uses 8-bit bytes, 16-bit halfwords, 32-bit words and addresses, and results represented as paired low and high 32-bit components.

Stores retain the destination width: eight, sixteen, or thirty-two low-order bits. Unsigned right shifts do not sign-extend. Byte order and the physical byte layout of wider accesses are **documented_only**.

The following are independent specification labels:

- \(A\): numeric address of the third input.
- \(V\): fourth input.
- \(H\): implicit signed 16-bit entry value.
- **Clearing-source global:** a global read as a 32-bit integer for early clearing destinations.
- **Repeated-zero global:** separately assigned zero at several phase boundaries.
- **Payload/address global:** explicitly cleared, captured for payloads, and freshly read for a scaled address.
- **Direct-base global:** read directly as a byte-write destination base.
- **Shifted-result global:** assigned a dependency result shifted right eighteen bits.

These labels distinguish represented roles, not guaranteed disjoint storage. Reported overlapping global storage prevents a general non-aliasing assumption.

Expressions such as \(128A\) denote scaled absolute addresses. Signed left shifts and signed multiplication occur in the representation; portable behavior when they overflow, or when signed-shift prerequisites fail, is not established. Statements relying on wrapping arithmetic are conditional on a 32-bit machine-arithmetic interpretation.

### Opening calls and halfword writes

Four indirect calls precede the first explicit write. Arguments include \(2A\) and the implicit incoming word shifted left four bits. The third call receives \(2A\) in both represented argument positions. No validation separates these calls from the opening stores.

The opening halfword-write trace is:

1. \(V\) at \(2A\).
2. The low sixteen bits of \(32H\) at \(A\).
3. Four alternating pairs at \(128A\), then \(64A\). Each first destination receives \(V\). The second destination receives the low sixteen bits of \(32H\) in the first pair, then the low sixteen bits of \(128A\) in the remaining three pairs.
4. Four further alternating pairs at \(128A\), then \(64A\), writing zero and the low sixteen bits of \(128A\), respectively.

Thus \(V\) is explicitly stored five times. Repeated writes remain separate observable events; final memory contents alone do not characterize this phase.

### Three-read global-derived clearing

The clearing-source global is read **three times before the first clearing store**, in this order:

| Read | Retained use |
|---|---|
| First | Supplies the final four clearing destinations. |
| Second | Supplies the destination scaled by thirty-two. |
| Third | Supplies the first destination, scaled by sixty-four. |

Let the observed values be \(C_1\), \(C_2\), and \(C_3\), respectively. Six halfword zero stores then occur at:

\[
64C_3,\quad 32C_2,\quad 2^{20}C_1,\quad 2^{19}C_1,\quad
2^{20}C_1,\quad 2^{19}C_1.
\]

No indirect calls intervene among these three reads. Nevertheless, replacing them with one snapshot requires an explicit stability assumption, including any relevant concurrent or read-sensitive memory behavior.

The repeated-zero global is then assigned zero. Further zero assignments to that global occur between dependency groups and around later halfword phases. These are discrete assignments, not a guarantee of zero throughout intervening calls.

### Dependency-derived halfword accesses

Subsequent dependency results, including high halves of paired results, determine halfword destinations and further call arguments.

Established destination relationships include:

- Twice a computed address.
- A computed address plus its low twenty-four bits shifted right fourteen.
- The computed address itself.
- The computed address multiplied by 256.
- That scaled address plus a dependency-provided displacement.

Values include zero, narrowed address transformations, retained halfwords, extracted fields, and narrowed dependency results. Results are used without a represented validity check.

Several bases are formed by shifting a 32-bit value left sixteen bits. Under 32-bit machine arithmetic, their low sixteen bits are zero. Shifting such a base left eight or ten bits and narrowing to sixteen bits consequently yields zero. This does **not** make every nearby store zero: a separately masked field shifted into bit fifteen can produce a nonzero halfword.

These accesses establish arithmetic relationships, not a validated object layout, bounds-checked table, or allocation.

### Zero-address and auxiliary-output accesses

A later sequence explicitly sets the values underlying twelve halfword stores to zero. If reached with represented local state intact, all twelve stores write zero to numeric address zero. There is no null-address guard.

After further calls:

- A returned pointer supplies two halfword zero destinations: twice its numeric address, then the address itself.
- Four subsequent groups obtain auxiliary register-derived pointers.
- Each of the first three groups performs two repeated pairs at the doubled address and original address.
- The fourth performs one pair.

The auxiliary outputs are not established to be ordinary declared return values. Their ABI interpretation is **documented_only**.

The payload/address global is then explicitly assigned zero through a zero-valued shifted expression. Later reads must not automatically be replaced with zero.

### Byte routing and word fields

Much of the middle phase alternates dependency groups with routed byte writes and word-field accesses.

A recurring relationship reads an unsigned routing byte and writes a byte at numeric address seventeen plus that byte. Such a destination is between 17 and 272 inclusive. Routing-byte source addresses are themselves computed and vary across the routine.

Payloads include low bytes of word reads, shifted dependency results, and extracted higher fields. Calls can intervene before another routing-byte read and a subsequent clear. The later destination therefore need not equal the earlier one.

Recurring word stores target twenty bytes beyond scaled numeric bases. Scales include four, eight, sixteen, and larger derived factors. Values include zero, captured words, transformed results, and scaled bases. A store at such an offset does not establish a structure type, queue operation, or ownership relationship.

Other established accesses include:

- Paired byte writes at base plus seventeen, then base plus one.
- A byte write at base plus twenty-eight.
- Record-like word reads at offsets zero and four.
- Passing an address twelve bytes beyond a record-like base to a dependency.

The allocation extent and semantic interpretation of these regions remain unknown.

### Global capture and reload boundaries

The payload/address and direct-base globals have distinct dataflow that must survive intervening calls.

**Earlier payload/address capture.** After a word store containing a masked and shifted dependency-derived field, the payload/address global is read and retained. Dependency groups then execute. A later word store, twenty bytes beyond four times a subsequently returned value, receives this retained global value shifted left five bits. It does not use a fresh global read.

**Later clearing and payload capture.** Much later, after record-derived byte programming and additional calls, the payload/address global is explicitly cleared again. Five calls follow; a zero word is then stored twenty bytes beyond four times the last returned value. Only **after that word store** is the payload/address global read and captured for later byte payloads.

That capture may differ from zero because intervening calls or the intervening word store may affect the global. Subsequent dependency groups do not trigger a refresh of this retained payload.

**Separate direct-base reads.** The direct-base global is first used earlier in the middle phase as the base for a byte zero write at offset seventeen. That read is distinct from its later uses.

During the later payload sequence:

- After another dependency group, a fresh direct-base read supplies the destination for the low byte of the retained payload/address capture, at offset seventeen.
- After intervening calls, the direct-base global is read again and retained.
- The low byte of the retained payload shifted right twenty-two bits is written at this newly captured base plus seventeen.
- Following another call group, this same retained base, multiplied by sixty-four, supplies a word-read address. It is not reloaded for that word read.

**Fresh scaled-address read.** The word just read is stored twenty bytes beyond four times its own numeric value. After that store, the payload/address global is freshly read and multiplied by \(2^{25}\). This derived base is retained across another dependency group and then used for a word store at offset twenty, containing the previously read word.

These captures and reloads are separate observations. Neither explicit clearing nor dependency calls establish global stability.

### Literal-eight/literal-five sequence and address 68

At a retained computed base, the routine writes literal byte eight at offset seventeen. The following call independently reads a 32-bit word at **numeric address 68** for a represented argument.

After that call and four more calls, the routine writes literal byte five to the same retained base plus seventeen. The following call performs another independent word read at **numeric address 68**. It need not observe the earlier contents.

Much later, a third word read at **numeric address 68** supplies a word store twenty bytes beyond eight times a dependency-derived value.

A further, distinct word read uses a **computed address displaced by 68**. Its displacement base is the low thirty bits of that same dependency-derived value shifted right twenty bits. This field ranges from zero through 1,023, so the computed read address ranges from 68 through 1,091. It equals numeric address 68 only when the field is zero. Its result supplies another word store twenty bytes beyond four times a later dependency result.

These are four separate read events. Intervening calls and explicit writes prohibit treating their contents as one invariant value.

### Later global assignment and final repetition

The shifted-result global receives an unsigned 32-bit dependency result shifted right eighteen bits. The assigned value is consequently between zero and 16,383; the global storage width itself is not independently established.

Later accesses include further routed clears and word stores. Before the loop, a byte read at numeric address one routes a write of the low byte of an initial retained payload to seventeen plus the routing byte.

Each completed loop iteration:

- Executes five indirect calls.
- Reads the routing byte at numeric address one again.
- Writes the low byte of the retained payload shifted right twenty-two bits at seventeen plus that newly read byte.
- Executes five more indirect calls.
- Derives the next iteration’s call input by multiplying a new result by four.
- Clears the retained payload to zero.

Thus the first loop write can be nonzero. Every later loop write is zero if execution continues with represented local state intact. The routing destination is freshly selected each iteration. There is no represented loop exit.

## Side effects

Direct side effects include byte, halfword, and word writes to computed addresses, global assignments, repeated writes, and accesses to low numeric addresses.

Reads and writes may alias each other, global storage, or device registers. Equal-value writes cannot be collapsed merely because ordinary memory would end with the same contents.

Indirect dependencies have unconstrained additional effects. They may change globals, routing bytes, record contents, device state, or control flow.

No allocation, release, ownership transfer, pointer retention, or lifetime extension is explicitly established. Passing an address does not prove that a dependency owns it, preserves it, or releases it.

No rollback, transaction boundary, synchronization, interrupt exclusion, or thread-safety guarantee is represented. Earlier effects are not explicitly undone if a later access fails.

## Dependencies

The supplied identity map identifies only F-baf07f73b47c. No opaque function IDs are available for its indirect dependencies; their identities remain **documented_only**, rather than being invented.

Their established roles are limited to receiving transformed values and addresses, producing word or paired results, supplying auxiliary register state, and intervening between observable memory operations.

Similar target calculations do not establish a common dependency identity. Calls without represented arguments do not prove that the actual callee consumes no arguments or implicit machine state.

Purity, global preservation, register preservation, ownership, error signaling, and return guarantees remain unresolved.

## Acceptance examples

These are conditional static criteria, not runtime tests. Each assumes preceding calls return, accesses are permitted, and the stated arithmetic is meaningful.

### Opening trace and narrowing

For \(A=256\), \(V=\text{0xBEEF}\), and \(H=3\):

- The first writes are `0xBEEF` at 512, then 96 at 256.
- Four alternating pairs write `0xBEEF` at 32,768 and, at 16,384, respectively 96, 32,768, 32,768, and 32,768.
- Four further pairs write zero at 32,768 and 32,768 at 16,384.

For \(A=512\), the low sixteen bits of \(128A\) are zero. Stores using that narrowed value contain zero, not 65,536.

### Distinct clearing reads

If the clearing-source reads observe \(C_1=1\), \(C_2=2\), and \(C_3=3\), the six halfword zero destinations are:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using one captured value for all six is incorrect without a stability assumption.

### Captured global versus fresh global

If the earlier payload/address capture is three and a dependency subsequently changes that global to nine, the delayed shifted word payload is 96, not 288.

If the later payload capture is `0x00C000AB`, its low-byte payload is `0xAB` and its shifted payload is three, regardless of later changes to the global.

If the corresponding direct-base reads observe 100 and then 200, these byte destinations are 117 and 217. The subsequent word read uses address 12,800 from the retained second base.

### Independent address-68 observations

If numeric address 68 supplies 11 after the byte-eight write, 22 after the byte-five write, and 33 at the later word-store read, those uses consume 11, 22, and 33 independently.

If the later dependency-derived value is `0x00400000`, its extracted displacement field is four. The subsequent computed word read uses address 72, not 68.

### Routing and termination boundaries

If routing reads observe seven and later nine, a payload write targets 24 and a later clear targets 26.

If zero-address halfword writes are rejected, the routine has no represented local recovery path; reaching subsequent phases is not required.

For initial loop payload `0x00C00000` and routing byte four, the pre-loop write stores zero at 21, the first loop write stores three there, and subsequent loop writes store zero there. Changing routing bytes changes destinations.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and successful-operation criteria.
- Actual calling interface and origins of implicit entry state.
- Indirect dependency identities and contracts.
- Signed-overflow and signed-shift machine semantics.
- Endianness, alignment, permissions, and device-access behavior.
- Widths of globals not independently established and exact storage overlaps.
- Whether low-address operations reflect executable behavior or representation artifacts.
- Dependency preservation of registers, globals, and addressed memory.
- External termination, fault handling, and any omitted executable behavior.

Suggestive names and repeated zero writes do not resolve these uncertainties.

## Evidence

This contract is based exclusively on static inspection of the supplied representation. No runtime tests have been performed. No executable instructions, dependency implementations, or external memory definitions have been inspected.

The established evidence includes access widths, represented ordering, three separate early global reads, retained versus freshly loaded global values, independent numeric-address-68 reads, the distinct computed-offset read, narrowing relationships, and the unconditional final loop.

Notices concerning removed unreachable regions and overlapping global storage limit confidence in coverage and physical storage interpretation. They do not establish additional behavior.

All acceptance examples are deductions under stated assumptions, not observed execution results.
