<!-- Trusted provenance: F-e9d0d4809dfd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e9d0d4809dfd

## Purpose

F-e9d0d4809dfd performs an ordered sequence of indirect calls and memory updates, then enters a terminal repetition with no represented normal exit.

An application-level purpose is not established. Names attached to global storage do not establish processor reset, supervisor invocation, allocation, or device configuration semantics.

This contract distinguishes:

- **Established static evidence:** accesses, widths, call boundaries, and value relationships visible in the supplied representation.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** unresolved dependency, ABI, platform, or representation properties.

All execution obligations are conditional on preceding calls returning and preceding accesses completing.

## Interface

### Explicit inputs

| Input | Represented form | Use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use shown. |
| Second argument | 32-bit opaque value | No explicit use shown. |
| **P** | Pointer to a signed 16-bit quantity, also converted to a 32-bit numeric address | Address formation and a direct 16-bit write. |
| **V** | 16-bit opaque value | Early 16-bit payloads. |

Additional effective inputs are an incoming execution-address value, an incoming 32-bit register-carried value, and an incoming signed 16-bit register-carried value. Their ABI is **documented_only**. Below, the latter two values are called the **incoming word** and **incoming halfword**.

The body also consumes globals, ordinary dependency results, paired low/high 32-bit results, and secondary register results. A paired result does not establish a scalar 64-bit return ABI.

There is no ordinary return value. The represented terminal loop has no exit condition.

### Preconditions and errors

For any execution prefix, reached indirect targets must be executable and all accessed destinations must support the required access widths, alignment, privilege, and lifetime. These conditions are not validated locally.

A dependency may prevent progress by not returning. Access faults and nonlocal dependency control flow are not handled by any represented recovery path. Earlier effects are not rolled back.

## Behavior

### Interpretation and notation

Addresses below are numeric addresses, not offsets within an established allocation. Thus “128P” means the numeric value of P multiplied by 128, not P advanced by 128 elements.

Byte stores retain eight bits; halfword stores retain sixteen bits. Byte selectors explicitly read as unsigned bytes range from 0 through 255. A selector-plus-17 destination consequently ranges from 17 through 272. This bound does not automatically apply to values read from named globals.

Arithmetic is represented at 32-bit width. Unsigned arithmetic has modulo-\(2^{32}\) relationships. Signed overflow, negative left shifts, and pointer/integer conversion semantics remain **documented_only**. Algebraic simplifications relying on target bit-vector behavior are identified as conditional.

For the six halfword phases below, define the address relationship:

\[
M(X)=X+((X\mathbin{\&}0x00FFFFFF)\text{ shifted right by }14).
\]

These expressions do not establish accessible memory.

### Entry and argument-derived stores

Four indirect calls precede the first direct store:

1. A call to an entry-state-derived target, receiving twice P and the incoming word shifted left four.
2. A call with no represented explicit arguments.
3. A call receiving twice P in both represented argument positions.
4. Another call with no represented explicit arguments.

The following eighteen halfword stores are ordered:

| Stores | Destinations and payloads |
|---|---|
| 1–4 | 2P receives V; P receives the incoming halfword shifted left five; 128P receives V; 64P receives the same shifted incoming halfword. |
| 5–10 | Three pairs: 128P receives V, then 64P receives the low sixteen bits of P shifted left seven. |
| 11–18 | Four pairs: 128P receives zero, then 64P receives that same retained address-derived payload. |

No initial read of the halfword at P is shown.

### Three global reads and six further halfword stores

The address-forming global, called **G** here, is read three separate times in the representation:

- One read supplies a retained value.
- Another supplies a separately retained destination equal to 32 times that read value.
- Another supplies the destination for the first following store, equal to 64 times that read value.

The six halfword zero stores occur at:

1. The 64-times destination.
2. The separately retained 32-times destination.
3. \(2^{20}\) times the first retained value.
4. \(2^{19}\) times the first retained value.
5. The same \(2^{20}\)-times destination again.
6. The same \(2^{19}\)-times destination again.

These destinations must not all be attributed to one captured read. The representation distinguishes the three evaluations; no stronger machine-level load-order guarantee is established.

The first explicit zero assignment to **_Reset** follows these stores.

### Initial dependency transformations and _Reset assignments

Four calls follow the first _Reset assignment: a four-zero-argument call, a no-explicit-argument call, a two-zero-argument call, and another no-explicit-argument call. The second explicit _Reset zero assignment follows.

The next eight calls form four successive call pairs:

- Four zero arguments, followed by a captured ordinary result.
- Arguments consisting of that result shifted left eight, zero, the unshifted result, and zero; followed by another captured result.
- Zero, zero, the preceding result, and zero; followed by another captured result.
- The preceding result, zero, that result again, and zero; followed by a call whose result is not explicitly consumed.

The third explicit _Reset zero assignment follows.

### Six ordered halfword phases

Six consecutive phases derive bases **A** through **F**. Each base is formed from an intermediate high 32-bit result shifted left sixteen. Twelve indirect calls precede each phase’s initial stores.

The first phase starts from four-zero-argument calls. Subsequent phases retain cross-phase dependencies:

- B’s calls consume A shifted left 21, 18, and 8.
- C’s calls consume B shifted left 19, 16, and 8.
- D’s calls consume the displacement obtained in phase C, together with C shifted left eight.
- E’s calls consume the displacement obtained in phase D, together with D shifted left eight.
- F’s calls consume the displacement obtained in phase E, together with E shifted left eight.

Within these boundaries, paired results have their low and high halves forwarded to later calls. Further arguments include retained quantities shifted left 2, 16, 19, 25, and 28. The shifts and retained results are inputs to unresolved calls, not evidence that those calls implement one common transformation.

The direct halfword effects are more specific than a bulk-clear pattern:

| Phase | Ordered stores before any displacement call | Stores after that call |
|---|---|---|
| A | 2A receives zero; M(A) receives zero; 2A receives the low sixteen bits of A shifted left two; A receives the low sixteen bits of A shifted left eight. | None. |
| B | 2B receives zero; M(B) receives the payload previously stored at A; 2B receives zero again; B receives the low sixteen bits of B shifted left eight. | None. |
| C | 2C receives the low sixteen bits of C; M(C) receives the payload previously stored at B. | After two calls, 256C plus the returned displacement receives the low sixteen bits of \(((C\mathbin{\&}0x3FFFFFFF)\text{ shifted right }20)\) shifted left fifteen; then 256C receives the low sixteen bits of C shifted left eight. |
| D | 2D receives zero; M(D) receives the payload previously stored at 256C. | After two calls, 256D plus the returned displacement receives zero; then 256D receives the low sixteen bits of D shifted left ten. |
| E | 2E receives zero; M(E) receives the payload previously stored at 256D. | After two calls, 256E plus the returned displacement receives zero; then 256E receives the low sixteen bits of E shifted left eight. |
| F | 2F receives zero; M(F) receives the payload previously stored at 256E. | After two calls, 256F plus the returned displacement receives zero; then 256F receives the low sixteen bits of F shifted left eight. |

The payloads described as “previously stored” are retained computed values, not fresh memory reads. Calls separate phases and separate each displacement-based store from its preceding masked-address store.

Under 32-bit bit-vector interpretation, many narrowed payloads in this table are zero. That does not remove their writes. The displacement payload in phase C can instead retain bit 15.

Phase F continues without another call boundary. Let **J** be the low 24 bits of F shifted right eight, and let **d** be phase F’s returned displacement. Ten further halfword stores occur:

- 2J receives the low sixteen bits of d; J receives the retained payload from 256F.
- Twice, in order: 2F receives the low sixteen bits of d, then F receives zero.
- Twice, in order: \(2^{23}\) times the unsigned upper sixteen bits of F receives zero, then \(2^{22}\) times those bits receives zero.

The fourth explicit _Reset zero assignment follows.

### Zero-address and dependency-pointer clearing

Seven call pairs follow. Their represented argument expressions all reduce to zero from explicitly zeroed retained values; their results do not change the subsequent represented zero-valued calculations.

Twelve consecutive halfword zero stores then target numeric address zero. The fifth explicit _Reset zero assignment follows them.

Four more calls produce a pointer-like result. Its doubled numeric address receives a halfword zero, followed by its own address receiving a halfword zero.

Four subsequent two-call groups expose secondary pointer-like results. Each of the first three groups performs four halfword zero stores, alternating between twice its result and the result itself. The fourth group performs one such pair.

The first explicit assignment to **_NotUsed** then stores zero, calculated from an explicitly zero retained quantity. A separate address-forming quantity is also retained as zero; later calls do not turn that retained quantity into a fresh global read.

### Initial byte selection and the ordered transfer stream

A five-call sequence produces a result whose four-times address plus 20 receives a 32-bit zero. Another five-call sequence produces a result shifted left two; its low byte is written at the address selected by an unsigned byte read at numeric address one, plus 17.

Seven calls intervene before another byte read at address one selects a zero-store destination. Five more calls precede the transfer stream below.

Each of the stream’s forty transfers reads a 32-bit payload at a **record base plus four**, reads an unsigned selector at **1024 times the record base plus eight, then plus one**, and writes the payload’s low byte at selector plus 17. The scaling applies to the entire base-plus-eight quantity.

After each transfer:

- Seven indirect calls precede a clearing access.
- That access writes a byte zero at its newly selected destination plus 17.
- Five further calls precede the next transfer, or the following word-update region.

The source-word read and selector read in a compound transfer are both prerequisites to its store; their relative machine-level order is not generally established.

The following table fixes cross-transfer addressing rather than treating the stream as repeated copies. **Bₙ** is a transfer’s record base, **Sₙ** its transfer selector, and **Zₙ** its later clearing selector. “Same selector address” means a reread, not reuse of Sₙ. A “returned word” or “returned high half” refers to the result of the second call after that row’s transfer, before the remaining five calls.

| Transfer | Record base | Later clearing-selector source |
|---|---|---|
| 1 | Four times the preceding five-call result | Byte at twice the returned word plus one |
| 2 | B₁ + 8 | Byte at 2Z₁ + 1 |
| 3 | B₂ + 8 | Same selector address |
| 4 | Twice transfer 3’s returned high half | Same selector address |
| 5 | 2Z₃ | Byte at twice the returned high half plus one |
| 6 | B₅ + 8 | Byte at 2Z₅ + 1 |
| 7 | B₆ + 8 | Same selector address |
| 8 | 2(B₇ + 8) | Same selector address |
| 9 | Z₈ | Byte at 2(B₉ + 8) + 1 |
| 10 | B₉ + 8 | Byte at 2(B₁₀ + 8) + 1 |
| 11 | B₁₀ + 8 | Same selector address |
| 12 | 4Z₁₀ | Same selector address |
| 13 | 2Z₁₁ | Byte at 2Z₁₂ + 1 |
| 14 | B₁₃ + 8 | Byte at 2Z₁₃ + 1 |
| 15 | B₁₄ + 8 | Same selector address |
| 16 | 2S₁₅ | Same selector address |
| 17 | 2S₁₆ | Byte at 4S₁₇ + 1 |
| 18 | B₁₇ + 8 | Byte at 2(B₁₈ + 8) + 1 |
| 19 | B₁₈ + 8 | Same selector address |
| 20 | Twice B₁₉ shifted unsigned right 22 | Same selector address |
| 21 | 2Z₁₉ | First represented read of Reset_1, converted to a 32-bit quantity |
| 22 | B₂₁ + 8 | Byte at twice the retained Reset_1 value plus one |
| 23 | B₂₂ + 8 | Same selector address |
| 24 | 2048(B₂₃ + 8) | Same selector address |
| 25 | Z₂₃ | Byte at 2048(B₂₅ + 8) + 1 |
| 26 | B₂₅ + 8 | Byte at 2048(B₂₆ + 8) + 1 |
| 27 | B₂₆ + 8 | Same selector address |
| 28 | 2Z₂₅ | Same selector address |
| 29 | 2Z₂₇ | Byte at 2Z₂₈ + 1 |
| 30 | B₂₉ + 8 | Byte at 2Z₂₉ + 1 |
| 31 | B₃₀ + 8 | Same selector address |
| 32 | Four times transfer 31’s returned word | Same selector address |
| 33 | Z₃₂ | Byte at four times the returned word plus one |
| 34 | B₃₃ + 8 | Byte at 4Z₃₃ + 1 |
| 35 | B₃₄ + 8 | Same selector address |
| 36 | Four times transfer 35’s returned high half | Same selector address |
| 37 | 4Z₃₅ | Byte at four times the returned high half plus one |
| 38 | B₃₇ + 8 | Byte at 4Z₃₇ + 1 |
| 39 | B₃₈ + 8 | Same selector address |
| 40 | 4(B₃₉ + 8) | Same selector address |

The first Reset_1 value is captured before further calls. Transfer 22’s later clearing access uses that capture, not another Reset_1 read.

### Word updates and retained-pointer byte updates

Let **Z** be the final clearing selector. The next region has the following ordered relationships; call sequences separate the successive result-producing stages.

First, 4Z plus 20 receives Z as a 32-bit value. A dependency-selected four-times-result address plus 20 then receives the same Z. A subsequent unsigned result **Q** supplies a retained payload 4Q: that payload is stored at 16Q plus 20 and, after calls, at another four-times-result address plus 20. An intervening call argument reads the word at 4Q plus 20 and shifts it left two.

A word **W** is then captured from the address formed by the low thirty bits of Q shifted right twenty, plus 20. After calls produce a retained pointer **K**, two byte-store stages use selector reads at 16Q plus one:

- The first writes W’s low byte.
- After further calls forwarding W shifted left two and five, the second rereads the selector and writes the low byte of W shifted unsigned right 22.

Next, the word at K is read and multiplied by 1024, producing **D**. A dependency-derived sixteen-times address plus 20 receives D; the word at D plus 20 is captured. After calls, another four-times address plus 20 receives D. A further pointer is read from the captured word shifted unsigned right 22, plus 20.

After another call sequence, that retained pointer’s offsets 17 and 1 receive the low byte of D, in that order. A separate retained payload—the low byte of an earlier dependency result shifted left three—is subsequently written at offsets 17 and 1 of 128 times a newer unsigned result **T**, again in that order.

The next paired result supplies a high-half-derived destination, four times that half plus 20. It receives the low-thirty-bit field of T shifted right twenty and then left five.

At this point the **first read of _NotUsed** is captured. Calls intervene before its value shifted left five is stored at another dependency-derived four-times address plus 20. The value is not reread for that store.

Further stages store 128T at 512T plus 20 and, after calls, at another four-times-result address plus 20. A newer result **U** supplies a byte payload 4U selected through a byte read at 128T plus one. The pointer **128U** is retained for later accesses.

Following calls, a selector reread at 128U plus one selects a zero store. The subsequent word updates, separated by calls, are:

1. 4096 times 4U plus 20 receives 4U.
2. A dependency-derived four-times address plus 20 receives U shifted left twelve.
3. A dependency-derived sixteen-times address plus 20 receives four times that stage’s result.
4. Another dependency-derived four-times address plus 20 receives U shifted left twelve.

Another result shifted left two supplies a byte payload through a selector reread at 128U plus one. Calls intervene before a further reread selects a zero store.

The word at 128U is then read and shifted left ten. Offset 17 of 128U receives byte 8. The **first read of _DAT_00000044** supplies an argument to the following call sequence. Offset 17 of the same retained pointer then receives byte 5. The **second read of _DAT_00000044**, after those calls and that store, supplies an argument to the next sequence.

Subsequent word stages store U shifted left seventeen at a sixteen-times-result address plus 20, then at a four-times-result address plus 20. Another result’s four-times value is stored at its sixteen-times address plus 20 and later at a dependency-derived four-times address plus 20.

A retained dependency result selects byte reads at 64 times that value plus one. A newer result shifted left three supplies the first byte payload; after calls, a selector reread selects a zero store. Another call sequence uses a secondary register result twice and the earlier retained shifted word shifted left 23. Its later byte selector is read at twice that secondary result plus one and selects a zero store.

### Two pointer-derived record stages

A retained shifted result, multiplied by 2048, supplies a record address. The function reads its word at offset zero, uses that header to select a byte at 1024 times the header plus one, and writes the low byte of the record’s word at offset four to selector plus 17. Calls receive the record address plus twelve in three argument positions and 0x06000000 in another. A later selector reread selects a zero store.

A newer result supplies a retained base equal to four times that result. Offset 28 receives the low byte of that base. Two separate selector reads at \(2^{23}\) times the result plus one select zero stores, with calls between them.

The retained base multiplied by 2048 supplies a second record address. Its header and offset-four word are captured. The header-derived selector receives the payload’s low byte. Calls consume the record address plus twelve, the payload shifted left two, paired results, and the captured selector shifted left 23. A later selector reread receives the low byte of the retained payload shifted unsigned right 22.

After further calls, the **second explicit _NotUsed assignment** stores zero.

### Later named-global reads and final word stages

Five calls precede a 32-bit zero store at a dependency-derived four-times address plus 20. The **second read of _NotUsed** is then captured as a 32-bit unsigned value **N**.

Calls intervene before the **second read of Reset_1** supplies a byte-store address: Reset_1 plus 17 receives N’s low byte. Further calls consume N shifted left two and right six. The **third read of Reset_1** supplies a new retained address **R**; R plus 17 receives the low byte of N shifted unsigned right 22. Neither Reset_1 read is replaceable by the first captured value.

After calls, the word at 64R is read as **X**. The address 4X plus 20 receives X. The **third read of _NotUsed** then supplies a destination retained as its value multiplied by \(2^{25}\). Calls intervene before that retained destination plus 20 receives X.

A new unsigned result **Y** supplies two byte payloads through separate selector reads at X plus one: first Y shifted left two, then, after calls, the low-thirty-bit field of Y shifted right twenty. Y shifted left four is retained for later call arguments.

Another unsigned result **Q₂** supplies a retained address 4Q₂ and a field consisting of its low thirty bits shifted right twenty. The **third read of _DAT_00000044** supplies the 32-bit payload stored at 8Q₂ plus 20. After calls, a word read at that retained field plus 68 is stored at a dependency-derived four-times address plus 20. This indirect read is distinct from the named-global read, even if actual addresses alias.

Separate selector reads at 4Q₂ plus one then select a store of the field’s low byte and, after calls, a zero store.

A dependency result shifted unsigned right eighteen is assigned to **_SupervisorCall**. Its assigned value lies from 0 through 16,383. Calls consume it in three argument positions. A byte read at numeric address one selects a zero store; further calls precede another address-one selector read and zero store.

Another dependency result shifted unsigned right eighteen is passed onward. A secondary result supplies a four-times address plus 20 that receives the retained second address-one selector as a 32-bit value.

After further calls, the following word stages occur:

- A dependency-derived four-times address plus 20 receives zero.
- Twice in succession, a result’s four-times value is stored at its sixteen-times address plus 20, then, after calls, at a newer dependency-derived four-times address plus 20.

### Terminal repetition

A final dependency result shifted left two supplies an initial retained unsigned quantity. An unsigned byte read at numeric address one selects a destination plus 17, which receives that quantity’s low byte.

Each loop iteration then contains two five-call sequences:

- The first begins with the current shifted result and the preceding selector shifted left eighteen.
- Address one is reread, and the newly selected destination plus 17 receives a byte.
- The second sequence begins with a result from the first sequence shifted left two. Its final result shifted left two becomes the next iteration’s call input.

The first loop store uses the initial retained quantity shifted unsigned right 22, narrowed to one byte. At the end of that iteration, the retained payload is set to zero; all subsequent loop stores use zero.

There is no represented return, exit test, iteration limit, or delay guarantee.

## Side effects

Direct effects include halfword, byte, and word stores, selector and pointer reads, indirect calls, and global accesses.

The meaningful named-global sequence includes:

- Five explicit _Reset zero assignments at the stages identified above.
- Two explicit _NotUsed zero assignments, with three later reads at distinct stages.
- Three Reset_1 reads used for byte-store addressing.
- Three _DAT_00000044 reads: two call arguments surrounding the retained-pointer values 8 and 5, and one later word-store payload.
- One _SupervisorCall assignment.

Calls and address aliases may modify overlapping storage between these accesses. An explicit zero assignment does not establish a persistent zero; a captured value is not a later reread.

No ownership transfer, allocation, release, lock, atomicity, rollback, or memory-ordering guarantee is established. Dependency-produced addresses have no visible lifetime validation. Dependencies must not be assumed to preserve globals or retain or release memory in any particular way.

## Dependencies

F-e9d0d4809dfd is the only supplied opaque function identity. No resolved opaque IDs are supplied for the indirect targets; their identities are **documented_only**.

The first target depends on incoming execution state. Later targets are constant-derived. Argument counts vary, and consumed outputs include ordinary words, paired halves, and secondary register results.

Repeated call shapes do not establish repeated dependency identities. Dependency semantics, memory effects, ownership rules, exceptions, and termination remain unresolved.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Independent global evaluations.** If G’s three represented reads yield 1, 2, and 3 respectively, and arithmetic and accesses complete, the six following halfword stores target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. They do not all derive from 1.

2. **Early propagation.** With V equal to 0xBEEF, the first store at 2P and four early stores at 128P carry 0xBEEF. Four later stores at 128P carry zero.

3. **Halfword narrowing.** For incoming halfword −1, under low-bit-preserving target shift semantics, its shifted halfword payload is 0xFFE0. This does not require a sign-extended 32-bit store.

4. **Phase C displacement payload.** If C is 0x00100000 under 32-bit bit-vector arithmetic, its displacement-based halfword payload is 0x8000, not zero. The destination still depends on the intervening calls’ returned displacement.

5. **Aliasing.** If P is zero and all preceding operations complete, all eighteen argument-derived stores target zero. Their multiplicity and order remain required.

6. **Selector mutation.** If a transfer selector changes across calls, its later clearing reread may select another destination. Clearing the original destination is not promised.

7. **Captured versus reread globals.** If _NotUsed changes after its first read, the later shifted-payload store still uses the captured value. Its second and third reads may independently observe newer values.

8. **Retained pointer updates.** The byte values 8 and 5 target the same retained pointer plus 17, but the two intervening _DAT_00000044 reads need not agree.

9. **Terminal distinction.** If the initial retained shifted quantity is 0x00400000, the first loop store carries byte 1; later loop stores carry zero. Each uses a newly read selector.

10. **Partial execution.** A nonreturning dependency permits no inference about subsequent stores or loop entry. Earlier completed effects have no represented rollback.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered boundary and omitted unreachable regions.
- Actual ABI, hidden entry state, secondary results, and stack requirements.
- Signed arithmetic and pointer-conversion behavior.
- Alignment, byte order, privileges, and address mappings.
- Exact declarations and storage widths of named globals where not independently specified.
- Global overlap and aliasing with directly accessed addresses.
- Machine-level ordering within compound expressions and external memory ordering.
- Dependency identities, side effects, memory ownership, and nonlocal control flow.
- Any application-level interpretation.

The visible terminal loop is established for the supplied representation; actual reachability and uninterrupted execution are not proven.

## Evidence

This contract is based exclusively on static inspection of the supplied representation. The prior draft and reviewer feedback are not independent execution evidence.

The representation supports the ordered accesses, separate global evaluations, retained-value relationships, call boundaries, and terminal repetition described above. Its annotations concerning removed regions and overlapping globals limit interpretation.

No runtime tests, executable inspection, memory traces, or dependency execution have been performed.
