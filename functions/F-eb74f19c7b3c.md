<!-- Trusted provenance: F-eb74f19c7b3c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eb74f19c7b3c

## Purpose

F-eb74f19c7b3c performs an ordered sequence of indirect calls, calculated memory accesses, and shared-storage updates, followed by an unconditional repeating call-and-byte-write sequence.

**Established static evidence:** explicit accesses include 8-, 16-, and 32-bit operations. Some incoming machine state is consumed beyond the four represented arguments. Certain observations are retained across calls; other storage is independently observed again. No normal return, explicit error result, or recovery path appears in the supplied representation.

**Inferred intent:** some patterns resemble initialization or control-field manipulation. No application, device, protocol, or subsystem purpose is established.

This is a static behavioral contract. It does not establish a complete machine-level calling convention or validate the represented arithmetic against actual instructions.

## Interface

### Inputs

| Position | Represented input | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use shown. |
| Second | Opaque 32-bit value | No explicit use shown. |
| Third | Pointer nominally addressing signed 16-bit storage | Write destination, numeric address operand, and indirect-call argument. |
| Fourth | Opaque 16-bit pattern | Initial halfword-write value. |

The following contract notation describes values, not implementation identifiers:

- **P:** numeric address of the third argument.
- **V:** fourth argument’s 16-bit pattern.
- **H:** additional incoming 16-bit machine-state pattern.
- **W:** additional incoming 32-bit machine-state value.

Additional incoming control state determines the first indirect-call target. Absence of explicit uses of the first two arguments does not prove their irrelevance to incompletely represented call interfaces.

### Shared storage

These neutral identities distinguish roles without asserting separate or nonoverlapping objects.

| Identity | Role and width evidence |
|---|---|
| **G-A** | Shared base input, observed three times through a represented 32-bit integer. |
| **G-B** | Shared storage explicitly assigned zero five times. Storage width unresolved. |
| **G-C** | Shared auxiliary storage assigned zero twice and observed three times. Observed values enter 32-bit calculations; storage width and conversions unresolved. |
| **G-D** | Shared address-producing input observed three times. Storage width and conversion details unresolved. |
| **G-E** | Shared destination assigned a logically shifted 32-bit result. Storage width unresolved. |
| **M44** | Undeclared shared symbol associated with numeric address 0x44, observed three distinct times. Storage width and conversion behavior unresolved. |

M44 is not established as a 32-bit memory input. Its first two observations supply unprototyped indirect-call arguments; its third supplies a 32-bit destination store. Neither use establishes the width of the underlying symbol observation. A later displaced access at \(0x44+Q\) explicitly reads 32 bits and is described separately.

### Outputs, preconditions, and ownership

No explicit result value is specified. If preceding accesses succeed and dependencies return, execution reaches the terminal loop and has no visible normal exit.

Every reached memory access and actual indirect-call target must be supported by the environment for execution to continue. A valid two-byte object at P is insufficient: calculated destinations include multiples of P, dependency-derived addresses, low numeric addresses, and address zero. No bounds, alignment, null, or executable-target checks are visible.

No allocation, release, ownership transfer, borrowing rule, or dependency preservation guarantee is established. Faults, nonreturning calls, and nonlocal transfers may interrupt execution. No rollback is shown.

## Behavior

### Arithmetic and access model

Explicit byte, halfword, and word accesses have widths of 8, 16, and 32 bits. Narrow stores retain the low destination-width bits under the conditional machine interpretation below. Explicit unsigned byte observations range from 0 through 255; unsigned right shifts are logical.

Address formulas and examples use a **conditional 32-bit machine interpretation** in which arithmetic results are retained modulo \(2^{32}\). This is not an assertion of portable semantics for represented signed overflow, signed left shifts, or integer-to-pointer conversions.

Byte order, atomicity, alignment handling, and memory-mapped-device semantics remain unresolved. Numeric address relationships do not establish object layouts.

### Initial calls and halfword writes

Four indirect calls precede the first explicit write:

- The first receives \(2P\) and W shifted left by four.
- The third receives \(2P\) in both visible argument positions.
- The second and fourth have no explicit arguments.

The first halfword writes are V at \(2P\), followed by the low 16 bits of H shifted left by five at P.

Eight ordered write pairs follow. Each pair writes \(128P\) before \(64P\):

| Pair | Halfword at \(128P\) | Halfword at \(64P\) |
|---|---|---|
| First | V | Low 16 bits of H shifted left by five |
| Second through fourth | V | Low 16 bits of P shifted left by seven |
| Fifth through eighth | Zero | Low 16 bits of P shifted left by seven |

Repeated writes remain distinct even when addresses or values coincide. No alias check occurs.

### Three shared-base observations

G-A has three separate observations:

1. **A1** is saved for later large-scale destinations.
2. **A2** supplies a retained destination \(32A2\).
3. **A3** supplies the first clearing destination \(64A3\).

Six zero-halfword writes then occur in this order:

\[
64A3,\quad32A2,\quad2^{20}A1,\quad2^{19}A1,\quad2^{20}A1,\quad2^{19}A1.
\]

No indirect call intervenes between the three observations. Their equality nevertheless requires a stability assumption: external mutation and storage-specific read behavior are not excluded. Subsequent writes do not recompute saved destinations.

### Five G-B clears

G-B is explicitly assigned zero at five separate milestones:

| Clear | Position |
|---|---|
| First | After the six G-A-derived halfword writes. |
| Second | After four intervening indirect calls. |
| Third | After eight further indirect calls propagating dependency results into later arguments. |
| Fourth | After the dependency-derived halfword phase and its final four scaled halfword clears. |
| Fifth | After fourteen further indirect calls and twelve zero-halfword writes to address zero. |

These are individual assignment events, not a persistent zero invariant. Intervening dependencies, external activity, and aliased stores may alter G-B.

### Dependency-derived halfword phase

Dependencies provide primary 32-bit results, represented 64-bit results whose low and high 32-bit components are consumed separately, and secondary result channels. Values become addresses or arithmetic operands without visible success or validity tests.

Several groups use a base **B** formed by shifting a dependency result component left by sixteen. Destination forms include:

- \(2B\) and B;
- \(B+((B\mathbin{\&}\text{0x00FFFFFF})\gg14)\);
- \(256B\);
- \(256B\) plus a dependency-provided displacement.

For such B, the masked adjustment ranges from 0 through 1020 in multiples of four. Narrowing B or further left shifts of B to 16 bits produces zero under the conditional arithmetic interpretation.

One displaced halfword store can instead be nonzero. Its value is the low 16 bits of

\[
((B\mathbin{\&}\text{0x3FFFFFFF})\gg20)\times2^{15}.
\]

This yields 0x8000 when bit 20 of B is set, otherwise zero. That displaced store precedes the following zero-halfword store at \(256B\).

Other writes use retained halfword values or the low halfword of a dependency result. Calls intervene between address construction, displacement acquisition, and stores. They may mutate pointed-to storage.

Later, a destination is derived by masking a preceding base to 24 bits and shifting right by eight. Stores address that destination, the preceding base, and doubled versions of both. Repeated stores using the preceding base remain separate events. Four subsequent zero-halfword writes alternate between two further scaled destinations before G-B’s fourth clear.

After fourteen calls, twelve explicit zero-halfword writes calculate address zero. They are unguarded; an access failure may stop execution at the first reached store. G-B’s fifth clear follows.

Additional halfword clears then use one primary dependency result and four secondary-result observations. Several doubled-address/base-address pairs occur twice.

### Long byte/word phase

G-C’s first zero assignment follows those additional halfword clears and precedes the long byte/word phase. Its assigned expression and a related retained address component evaluate to zero from a retained zero operand. Five calls precede a zero-word store at a dependency-derived base plus 0x14.

Recurring operations include:

- An unsigned selector-byte observation followed by a byte store at selector plus 0x11.
- Word reads and writes at calculated bases plus 0x14.
- Word observations at calculated bases plus four and at dependency-derived pointers.
- Two word observations at a base and base plus four, with base plus twelve subsequently passed onward.

These relationships do not establish arrays, records, transfer sizes, or ownership rules.

An unsigned selector chooses a byte destination from 0x11 through 0x110 inclusive. This range does not apply to destinations based on G-D or arbitrary word observations.

Stored bytes include zero, low bytes of shifted dependency results, low bytes of word observations, and low bytes remaining after logical right shifts by 22. Direct stores also use offsets one and 0x1C. Two direct byte stores write eight and then five at the same retained base plus 0x11, separated by calls.

Some selector values are retained for later arguments or address arithmetic; other selector locations are reread after calls. A later clearing store therefore need not target an earlier update. Some word destinations may be unaligned.

### G-C observation lifetimes

G-C’s direct-access sequence is:

1. **First zero assignment:** before the long byte/word phase.
2. **C1 observation:** after a dependency-derived word store. Seven calls intervene before C1 shifted left by five is stored as a word at a new dependency-derived base plus 0x14.
3. **Second zero assignment:** much later, following another selector-based byte-update sequence.
4. **C2 observation:** after five calls and a zero-word store following that assignment. C2 supplies later byte values and dependency arguments.
5. **C3 observation:** after the G-D-derived word read and immediately following word store described below. C3 supplies a retained destination component \(C3\times2^{25}\); five calls intervene before a word store at that component plus 0x14.

C1, C2, and C3 are independent observations. Neither zero assignment proves that a later observation is zero: calls intervene and calculated stores may alias G-C. Later G-C changes do not replace retained observations.

### G-D observations

G-D is not an explicitly unsigned selector-byte input.

- **D1:** an early observation is converted to a 32-bit unsigned value. It supplies a zero-byte destination D1 plus 0x11, later call arguments, and—after calls—the selector-read address \(2D1+1\). That selector chooses another zero-byte destination.
- **D2:** a fresh observation supplies destination D2 plus 0x11 for the low byte of retained C2. Five calls separate C2’s observation from this store.
- **D3:** after nine further calls, a fresh observation is retained as a 32-bit unsigned value. Destination D3 plus 0x11 receives the low byte of C2 logically shifted right by 22.

Five subsequent calls precede a 32-bit word read at \(64D3\). The observed word is then written at four times its own value plus 0x14. Only afterward is C3 observed.

The read at \(64D3\) uses retained D3, not another G-D observation. Dependency mutation of G-D does not change that saved address. Storage width and conversion details not established by explicit casts remain unresolved.

### M44 observations and the displaced 32-bit read

M44 has three distinct **symbol observations**, not three established word reads:

| Observation | Ordering and consumer | Width conclusion |
|---|---|---|
| **M1** | After the direct byte store of eight at a retained base plus 0x11; supplies an argument to the next indirect call. | Underlying storage width and argument conversion unresolved. |
| **M2** | After that call and four further calls, following the direct byte store of five at the same destination; supplies an argument to the next call. | Separate symbol observation; storage width and argument conversion unresolved. |
| **M3** | Much later, after the G-C/G-D sequence and further calls; supplies the value for a 32-bit store at \(8R+0x14\), where R is the current 32-bit dependency result. | Destination width is 32 bits; source observation width and conversion to that destination remain unresolved. |

The third assignment does not prove that M44 was read as 32-bit storage. A narrower or wider symbol observation, with unresolved conversion, cannot be ruled out from the supplied declaration information.

After M3’s destination store, the function retains

\[
Q=(R\mathbin{\&}\text{0x3FFFFFFF})\gg20.
\]

Five calls intervene. A **fresh, explicitly 32-bit memory read at \(0x44+Q\)** then supplies a 32-bit store at four times a newly obtained dependency result plus 0x14.

Q ranges from 0 through 1023. The read can therefore start from 0x44 through 0x443 inclusive and need not be aligned. When Q is zero, this remains a fresh explicit 32-bit read at 0x44. It is not reuse of M3, nor does it retroactively establish M44’s width.

### Late updates and terminal loop

A 32-bit dependency result is logically shifted right by eighteen and assigned to G-E. The retained shifted value supplies later arguments. Another result is independently shifted right by eighteen. Each retained value is at most 16383, so shifting it right by nineteen produces zero. This does not establish G-E’s contents after unknown calls.

Further operations include fresh selector observations at address one, a word store carrying a retained selector through a secondary-result-derived destination, a zero-word store, and repeated word stores carrying four times dependency results.

Immediately before the terminal loop, a fresh unsigned byte at address one chooses destination selector plus 0x11. That destination receives the low byte of a dependency result shifted left by two. The shifted 32-bit value is retained.

Each loop iteration has this observable structure:

- Five indirect calls occur.
- A fresh unsigned selector byte is observed at address one.
- Selector plus 0x11 receives the low byte of the retained byte-producing value logically shifted right by 22.
- Five more calls occur, producing the next shifted call value.
- The retained byte-producing value becomes zero.

The loop’s first byte write may be nonzero. Subsequent explicit loop byte writes are zero, with a freshly observed selector each iteration. Call arguments continue to evolve independently of that zeroed byte-producing value. No exit, normal return, or final cleanup is visible.

## Side effects

Explicit side effects comprise memory observations, memory writes, shared-storage assignments, and indirect calls.

Repeated accesses, separate shared observations, retained snapshots, and intervening calls are behaviorally significant. Equal final memory contents do not establish equivalence: dependencies may observe earlier stores or mutate later inputs.

The three M44 observations remain separate events even though their underlying storage width is unresolved. They must not be collapsed into one cached value or conflated with the later explicit 32-bit displaced read.

No barriers, synchronization, thread safety, reentrancy, transactional behavior, or device semantics are established. Independent reads embedded within one expression do not by themselves establish instruction-level ordering between those reads.

## Dependencies

The supplied identity mapping establishes only F-eb74f19c7b3c. No opaque function IDs are available for the indirect callees. Their identities remain **documented_only**; no dependency names or identities are invented.

The visible boundary includes incoming-state-derived and numerically constructed call targets, zero through four explicit arguments, primary 32-bit results, paired 32-bit result components, and secondary result channels.

Similar target-construction expressions do not prove identical callees. No dependency is known to preserve globals or pointed-to storage, validate addresses, own or release memory, or return normally. Calls without explicit arguments may consume incompletely represented machine state. Unprototyped calls receiving M44 do not establish that symbol’s storage width or argument conversion.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Halfword truncation:** if H is 0x0801, its initial shifted halfword is 0x0020 under the conditional machine interpretation.

2. **Repeated writes:** four V writes followed by four zero writes at \(128P\) remain eight distinct writes. One final zero store is not equivalent.

3. **Independent bases:** if A1, A2, and A3 are 1, 2, and 3, the six clearing destinations are 192, 64, 0x100000, 0x80000, 0x100000, and 0x80000.

4. **Retained auxiliary value:** if C2 is 0x004000AB and G-C later becomes 7, the two C2-derived byte values remain 0xAB and 0x01. C3 still requires an independent observation.

5. **Retained address:** if D3 is 3 and a subsequent dependency changes G-D to 9, the later word-read address remains 192, not 576.

6. **M44 observation independence:** M1 and M2 must be separately obtained. If their observations and applicable argument conversions yield different argument values, the corresponding calls receive those different values. No particular observation width is required by this example.

7. **M44 destination width:** M3 supplies a 32-bit destination store. Acceptance requires the applicable source-to-destination conversion, but that conversion is **documented_only**, not specified as a 32-bit source read.

8. **Zero displacement:** if Q is zero and a dependency changes memory at 0x44 after M3, the later explicit 32-bit read must observe memory anew. Reusing M3 is unacceptable, regardless of whether its unresolved representation could have produced the same value.

9. **Unsigned selector:** selector 0xFE chooses destination 0x10F. This bound cannot be generalized to G-D.

10. **Fault and continuation:** rejection of a reached address-zero halfword store may interrupt execution without recovery. If all accesses succeed and dependencies continue returning, the terminal loop persists; only its first explicit loop byte write may be nonzero.

## Uncertainties

The following remain **documented_only**:

- Complete ABI, incoming-state origins, and indirect dependency contracts.
- Instruction semantics behind represented signed arithmetic and pointer conversions.
- Shared-storage widths, overlaps, and conversions where not explicit.
- In particular, M44’s storage width and the conversions associated with M1, M2, and M3.
- Valid memory regions, byte order, alignment behavior, concurrency, and atomicity.
- Whether calculated addresses denote ordinary memory, devices, unmapped space, or inaccurately represented expressions.
- Completeness of represented control flow.
- Dependency ownership effects, faults, and nonlocal transfers.

The explicit 32-bit displaced read is established despite the unresolved M44 observations. Nontermination is established for the displayed terminal loop, conditional on reaching it and continued successful accesses and dependency returns.

## Evidence

This contract derives from the supplied representation’s explicit access widths, arithmetic dependencies, ordered assignments, argument and result uses, distinct observations, retained snapshots, and unconditional terminal loop.

For M44, the first three uses refer to an undeclared symbol without an explicit access-width declaration. Argument use and assignment into a 32-bit destination establish consumers, not source storage width. The later displaced operation explicitly specifies a 32-bit dereference and therefore supports a different, stronger width conclusion.

Comments, symbolic names, prior wording, and reviewer claims are not independent evidence of purpose or machine behavior. No implementation access, runtime execution, or tests have been performed.
