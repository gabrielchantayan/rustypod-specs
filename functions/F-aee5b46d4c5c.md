<!-- Trusted provenance: F-aee5b46d4c5c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-aee5b46d4c5c

## Purpose

F-aee5b46d4c5c performs an ordered sequence of indirect calls, calculated-address memory accesses, and shared-storage updates, then enters an unconditional loop. Normal return is not present in the supplied representation.

Initialization is **inferred intent** only. The evidence does not establish a device, subsystem, object model, or successful initialized state. In particular, multiplying a numerical address does not establish indexing within an allocation.

This contract distinguishes established static behavior from unresolved execution semantics and explicitly identified documentation omissions. All continuation statements assume preceding calls return and preceding accesses complete.

## Interface

### Explicit inputs

| Input | Displayed representation | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use in the visible body. |
| Second argument | 32-bit opaque value | No explicit use in the visible body. |
| Third argument | Address displayed as a pointer to signed 16-bit storage | Direct and numerically scaled write addresses; shifted call arguments. |
| Fourth argument | 16-bit opaque value | Repeated early halfword writes. |

The first two arguments are not established to be irrelevant to the actual calling convention. Indirect dependencies and additional incoming machine state remain unresolved.

Effective additional inputs include an incoming control-related value selecting the first call target, an incoming value shifted left by four for that call, and an incoming signed 16-bit value shifted left by five for early writes. Shared storage, ordinary call results, split 64-bit results, and secondary machine-result channels supply further values and addresses.

There is no established result value, error code, or normal completion path.

### Widths, notation, and preconditions

The visible accesses distinguish unsigned 8-bit reads, 8-bit writes, 16-bit writes, and 32-bit word reads and writes. Some calls produce displayed 64-bit results whose low and high 32-bit halves are subsequently used separately.

Numerical consequences below are conditional on a **32-bit bit-vector model**: arithmetic retains the low 32 bits; unsigned right shifts insert zeros; narrowing retains low destination bits. This does not establish portable semantics for displayed signed shifts or overflowing signed arithmetic.

Mathematical labels below describe retained values, not recovered implementation identifiers. Let \(P\) be the third argument’s numerical address, \(V\) the fourth argument’s bits, and \(H\) the low 16 bits of the additional incoming signed value shifted left by five.

Successful continuation requires the actual computed call targets and accesses to be executable or accessible. No validation establishes those conditions. Alignment, endianness, memory mapping, and permission behavior are **documented_only** unknowns.

## Behavior

### Entry and initial halfword writes

Four indirect calls precede the first direct write. The first receives \(2P\) and the additional incoming value shifted left by four. The third receives \(2P\) twice. The second and fourth have no displayed arguments.

The ensuing eighteen halfword writes are ordered as follows:

- Write \(V\) at \(2P\), then \(H\) at \(P\).
- Write \(V\) at \(128P\), then \(H\) at \(64P\).
- Perform three pairs, each writing \(V\) at \(128P\), then the low 16 bits of \(128P\) at \(64P\).
- Perform four pairs, each writing zero at \(128P\), then that same retained narrowed value at \(64P\).

No indirect call intervenes within these eighteen writes. Repeated or aliasing writes remain separate ordered operations; their final memory image alone does not describe the behavior.

### Three shared-address reads and six clears

A shared 32-bit address-generating location is read **three separate times before the six ensuing halfword writes**.

The first read supplies a retained snapshot for the four large-scale destinations. The second supplies the multiply-by-32 destination. The third supplies the first, multiply-by-64 destination.

If these observations are \(a\), \(b\), and \(c\), in read order, the writes are zero halfwords at:

\[
64c,\quad 32b,\quad 1{,}048{,}576a,\quad 524{,}288a,\quad
1{,}048{,}576a,\quad 524{,}288a.
\]

There is no intervening call in this block. Nevertheless, the three reads are not specified as one snapshot. Concurrent changes, special storage behavior, or aliasing must not be excluded without additional evidence.

### Shared-storage access chronology

The following descriptive names identify shared locations without asserting their purpose or mutual independence.

| Location | Established explicit access sequence |
|---|---|
| Repeated-clear storage | Five zero assignments. |
| Auxiliary storage | An initial zero assignment; one later read; another zero assignment; two subsequent reads. |
| Address-valued storage | Three distinct later reads, with dependencies between them. |
| Shift-result storage | One assignment from an unsigned call result shifted right by 18. |
| Fixed word | Three separate 32-bit reads at numerical address \(0x44\). |

The **five repeated-clear assignments** occur at these boundaries:

1. Immediately after the six shared-address halfword clears.
2. After four setup calls following the first assignment.
3. After eight further calls, including result shifting, forwarding, and repeated-result arguments.
4. After the call-derived halfword-write regions described below.
5. After the twelve zero-address halfword writes.

The fourth and fifth assignments are separated by fourteen calls and the twelve writes. No assumption that calls preserve this storage is permitted. The assignment width of the overlapping shared symbol is not independently established.

The **initial auxiliary-storage zero assignment** follows the final secondary-result halfword pair. Its first later read occurs after a word store based on a high return half; that retained observation is shifted left by five for a later word store.

The auxiliary location is cleared again much later, after a pair of selected-byte writes associated with two retained words. Five calls and a zero word store follow; only then is the first post-clear read taken. That snapshot supplies a low-byte write and later shifted arguments and data. The second post-clear read occurs still later, after another address-valued-storage observation and a calculated word read and store. It supplies a destination scaled by \(2^{25}\). These are three different observations, not one reusable value.

The **address-valued location** is first read within the long selector-processing phase; its converted value supplies a byte destination at that value plus 17. The second read supplies another destination plus 17 after the later auxiliary clear and first post-clear snapshot. The third read, after intervening calls, supplies another such destination and is retained for a subsequent word read at 64 times that observation. Its storage width is unresolved; the visible computations convert its value to a 32-bit numerical quantity.

The **fixed word at \(0x44\)** is read separately for two calls surrounding byte writes of eight and five. A third fresh read much later supplies a word store. A subsequent read at \(0x44\) plus a retained calculated displacement is a different access, not a fourth guaranteed read of the fixed address.

### Call-derived halfword regions

Setup dependencies forward scalar results, use a result both directly and shifted left by eight, repeat a result in multiple arguments, and split displayed 64-bit results. Unknown call effects remain relevant even at sites with no displayed arguments.

Six successive halfword-write groups use bases formed from high 32-bit return halves shifted left by sixteen. Name these bases \(A\) through \(F\), in occurrence order, and define the byte displacement

\[
d(X)=((X\mathbin{\&}0x00ffffff)\gg14).
\]

The principal direct writes are:

| Group | Ordered halfword writes |
|---|---|
| \(A\) | Zero at \(2A\); zero at \(A+d(A)\); narrowed \(A\ll2\) at \(2A\); narrowed \(A\ll8\) at \(A\). |
| \(B\) | Zero at \(2B\); the retained narrowed \(A\ll8\) at \(B+d(B)\); zero again at \(2B\); narrowed \(B\ll8\) at \(B\). |
| \(C\) | Narrowed \(C\) at \(2C\); retained narrowed \(B\ll8\) at \(C+d(C)\); after two calls, a calculated halfword at \(256C\) plus a call-derived offset; then narrowed \(C\ll8\) at \(256C\). |
| \(D\) | Zero at \(2D\); retained narrowed \(C\ll8\) at \(D+d(D)\); after two calls, zero at \(256D\) plus their derived offset; then narrowed \(D\ll10\) at \(256D\). |
| \(E\) | Zero at \(2E\); retained narrowed \(D\ll10\) at \(E+d(E)\); after two calls, zero at \(256E\) plus their derived offset; then narrowed \(E\ll8\) at \(256E\). |
| \(F\) | Zero at \(2F\); retained narrowed \(E\ll8\) at \(F+d(F)\); after two calls, zero at \(256F\) plus their derived offset; then narrowed \(F\ll8\) at \(256F\). |

For group \(C\), the offset-destination value is the low 16 bits of

\[
((C\mathbin{\&}0x3fffffff)\gg20)\ll15.
\]

It can be \(0x8000\), not just zero. Dependencies separate the six groups; their complete argument and target trace is a documented omission.

Under the conditional model, every base has sixteen low zero bits. The other narrowed shifted-base values in this table are therefore zero, although their producing expressions and access order remain distinct.

After group \(F\), define \(T=(F\mathbin{\&}0x00ffffff)\gg8\), and let \(r\) be the retained offset-producing call result. The next writes place narrowed \(r\) at \(2T\), the retained narrowed \(F\ll8\) at \(T\), then perform two pairs placing narrowed \(r\) at \(2F\) and zero at \(F\). Four more zero halfwords follow, alternating destinations \(2^{23}(F\gg16)\) and \(2^{22}(F\gg16)\).

### Explicit zero-address and returned-address writes

Following the fourth repeated-clear assignment, locally retained zero values feed fourteen calls and the next address calculations. Under the conditional arithmetic model, twelve distinct halfword writes then attempt to store zero at numerical address zero. No null check or alternative error path is visible.

After the fifth repeated-clear assignment, a call sequence obtains an ordinary returned address and writes zero halfwords at twice that address and then at the address itself.

Four subsequent dependency sequences supply secondary-channel addresses. The first three each receive two repetitions of the same pair: zero at twice the address, then zero at the address. The fourth receives one such pair. These are fourteen returned-address halfword writes in total. The initial auxiliary-storage clear follows.

### Selected-byte processing and documentation boundary

A selected-byte write first reads an unsigned selector byte, zero-extends it, and uses its numerical value plus 17 as the destination. There is no visible additional object base. Selectors zero and 255 therefore designate numerical addresses 17 and 272.

The byte-processing phase starts with five calls and a zero word store at four times their final result plus 20. Five more calls obtain a result whose left-shift-by-two low byte is written through a selector read at numerical address one. Further calls precede a fresh read of that selector and a selected zero write.

Thereafter, a long sequence alternates:

- Word reads whose low bytes supply selected writes.
- Selector reads at differently scaled numerical addresses plus one.
- Selected zero writes.
- Call groups that obtain new results or consume retained selectors, shifted results, and secondary-channel values.

For example, an early word-derived selected write uses a selector read at \(1024(4q+8)+1\), with data from a word read at \(4q+4\), where \(q\) is the relevant call result. Later operations advance retained numerical addresses by eight or replace them using selectors or split return halves. These are not one uniform array traversal.

**documented_only — explicit documentation omission:** The complete multiplicity, scaling formulas, retained-value transitions, and intervening call arguments of this long selector-processing phase are not enumerated here. Its boundary begins after the initial selected zero write and ends immediately before the selector is stored as a word at its own scaled destination, described next. The first address-valued-storage read lies inside this interval. The recurring-pattern description does not define an exact replacement trace for that interval.

### Distinct word destinations and retained snapshots

At the end of that interval, a retained selector \(s\) is stored as a 32-bit word at \(4s+20\). Five calls follow, the first receiving \(s,s,8,s\); their final result \(q\) selects a second word destination, \(4q+20\), which receives the same retained \(s\). These are separate stores.

Another five-call group begins with argument \(4q\) and produces a result \(w\). The next store places \(4w\) at \(16w+20\), not at either preceding destination. A following call receives \(4w\), \(w\ll7\), a freshly read word at \(4w+20\) shifted left by two, and \(w\ll5\).

Subsequent dependencies lead to another word store of retained \(4w\) at four times a new call result plus 20. A fresh word is then read at

\[
((w\mathbin{\&}0x3fffffff)\gg20)+20.
\]

Its low byte is written through a selector read at \(16w+1\). After dependencies, that selector address is read again for a write of the retained word shifted right by 22 and narrowed to a byte.

Further accesses dereference a retained call-derived address, scale the loaded word by 1024, store that scaled value at differently scaled destinations, and read another word relative to it. Some later byte pairs write at offsets 17 and one from the same retained base.

**documented_only — explicit documentation omission:** The complete intervening mixed byte/word trace, from this dereference-driven region through the later retained-word selected-byte pair preceding the second auxiliary clear, is not fully enumerated. Established distinguishing operations within it include:

- Word stores at result-scaled destinations plus 20, using scales including four, sixteen, and larger powers of two.
- Fresh selector rereads around dependencies.
- Byte writes of eight and then five at offset 17 from one retained base, with calls and separate fixed-word reads between them.
- Reads of two 32-bit words four bytes apart, with their base-plus-twelve address passed to a dependency.
- A byte write at four times a call result plus 28, followed by two separately selected zero writes with dependencies between them.
- A retained word’s low byte and later its unsigned-right-shift-by-22 byte written through separately read selectors.

No exact ordering beyond the stated relationships is supplied for omitted operations.

### Final state-building region

After the second auxiliary clear, the shared-access chronology above governs the fresh auxiliary and address-valued observations. A word read at 64 times the third address-valued observation supplies a retained value \(x\). The function stores \(x\) at \(4x+20\), reads auxiliary storage again, and later stores \(x\) at \(2^{25}\) times that fresh observation plus 20.

A later result supplies two byte values through separate selector reads at \(x+1\): first its left-shift-by-two low byte, then the low byte of its masked right-shift-by-20 value. Dependencies separate the reads.

Another call result \(y\) selects a word destination \(8y+20\), which receives a fresh read of the fixed word at \(0x44\). A retained displacement \((y\mathbin{\&}0x3fffffff)\gg20\) later selects a word read at that displacement plus \(0x44\); its value is stored at four times a new result plus 20. Selected-byte writes follow at a selector read from \(4y+1\), first carrying the narrowed displacement and later zero.

An unsigned result shifted right by eighteen is assigned to shift-result storage. Its retained value is in the range 0–16,383; shifting that retained value right by nineteen yields zero. Calls may change the shared destination afterward without changing this retained calculation.

Further selected zero writes reread numerical address one. One retained selector is stored at four times a secondary-channel result plus 20. Later word stores include an explicit zero and two successive pairs that store a result scaled by four first at sixteen times that result plus 20, then at four times another result plus 20. Dependencies separate these stores.

### Terminal loop

Before the loop, a call-derived 32-bit result shifted left by two is retained as both the current call argument and the initial byte-data source. The selector is freshly read at numerical address one; the shifted result’s low byte is written at that selector plus 17.

Each iteration has ten call occurrences, divided by one selector read and byte write:

- The first call receives both the refreshed shifted result and the **previously retained selector shifted left by eighteen**.
- Four more calls occur before any new selector read.
- The selector at numerical address one is then reread and retained for the next iteration’s first call.
- A byte is written at this new selector plus 17.
- Five further calls occur; their final result shifted left by two becomes the next iteration’s refreshed argument.

The written byte is the retained byte-data source shifted right by 22 and narrowed. That source equals the pre-loop shifted result during the first iteration and is explicitly set to zero afterward. Subsequent loop writes therefore carry zero, while refreshed call arguments remain call-dependent.

The first call’s computed target differs between the first iteration and later iterations: its target-base state initially comes from the pre-loop region and is replaced inside the loop by the later call-site base. Fixed lexical call order does not imply one invariant target for that occurrence.

There is no termination condition or final cleanup.

## Side effects

Direct effects include byte, halfword, and word accesses and shared-storage assignments. They are not confined to memory reachable from the third argument.

No allocation, release, ownership transfer, or reference-count protocol is established by direct operations. Dependencies may perform such actions. Returned addresses have no established lifetime, ownership, or validity across later calls.

No rollback, synchronization, atomicity, or recovery guarantee is visible. A fault or nonreturning dependency can leave preceding effects observable.

## Dependencies

Only the subject function has a supplied identity mapping. The following opaque IDs identify unresolved dependency-site families, not proven callee identities:

| Opaque ID | Role |
|---|---|
| F-DEP-001 | Entry calls, including the incoming-state-selected target. |
| F-DEP-002 | Setup and halfword-region calls producing scalars, split results, and addresses. |
| F-DEP-003 | Calls interleaved with byte, word, and shared-storage accesses. |
| F-DEP-004 | Terminal-loop call occurrences. |

Grouping does not establish shared targets. Complete signatures, register preservation, secondary-result conventions, shared-memory mutations, ownership, faults, and termination are **documented_only** unknowns.

## Acceptance examples

These are conditional static consequences, not executed tests.

- **Three address snapshots:** If the early shared reads observe one, two, and three, the six zero halfwords target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.
- **Distinct word stores:** If retained selector \(s=7\), the self-scaled destination is 48 and receives seven. If the following result is eleven, the next destination is 64 and also receives seven. A later result of three causes twelve to be stored at 68.
- **Fresh shared observation:** Clearing auxiliary storage does not require its later snapshot to be zero. An intervening dependency may change it.
- **Fresh fixed-word reads:** Different values observed at \(0x44\) for the two calls and later store must remain distinct; one cached snapshot is insufficient.
- **Nonzero calculated halfword:** For \(C=0x00100000\), the special group-\(C\) offset write carries \(0x8000\) under the conditional model.
- **Zero-address access:** Reaching the explicit zero-address block requires attempted writes, not silent omission or successful early return.
- **Loop selector transition:** If the retained selector is seven and the read after five calls observes nine, the first call uses \(7\ll18\), the byte destination is 26, and the next iteration uses \(9\ll18\).
- **Loop target transition:** Preserving the first iteration’s first-call target for every iteration does not match the displayed target-base update.

## Uncertainties

- **documented_only — Machine interface:** Complete calling convention and additional incoming state.
- **documented_only — Arithmetic:** Actual signed-overflow, address-conversion, and signed-shift semantics.
- **documented_only — Storage:** Shared-symbol widths, overlaps, mapping, alignment, and access behavior.
- **documented_only — Dependencies:** No preservation, lifetime, ownership, or termination assumptions.
- **documented_only — Documentation omissions:** The explicitly bounded selector and mixed-access traces, and complete nonterminal dependency argument/target sequences, remain unspecified here despite visible operations in the supplied material.
- **documented_only — Failures:** No established error result, handler, validation policy, or recovery path.
- **Inferred intent:** Setup-like repetition suggests initialization but proves no higher-level outcome.

## Evidence

The established claims derive from static inspection of the supplied representation: access widths, ordered assignments and reads, numerical scaling, retained-value dependencies, split results, and terminal control flow.

Reports of removed unreachable regions and overlapping shared symbols limit conclusions about completeness and layout. They do not establish omitted runtime behavior.

No dependency implementations, memory map, execution traces, or independently verified calling convention were supplied. No runtime tests have been performed.
