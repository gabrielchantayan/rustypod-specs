<!-- Trusted provenance: F-d59e5ed182dd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d59e5ed182dd

## Purpose

**Established static evidence:** F-d59e5ed182dd issues an ordered sequence of indirect invocations and memory accesses, followed by an unconditional loop. The supplied representation contains no normal return.

Its directly visible behavior includes:

- Writing 16-bit values through numerically scaled input and dependency-derived addresses.
- Repeatedly clearing global storage.
- Reading global storage at distinct points separated by dependency calls.
- Reading 8-bit selectors and writing to the numeric address given by a selector plus 17.
- Reading and writing 32-bit values at computed addresses, frequently with a displacement of 20 bytes.
- Continuing indefinitely with indirect calls and selector-directed byte writes, provided execution reaches the loop and its dependencies return.

**Inferred intent:** The accesses could represent initialization or interaction with address-sensitive storage. No particular service, device, object model, or ownership protocol is established.

Every described event is conditional on all preceding events completing. A dependency may modify shared storage, trap, or never return. Invalid accesses may also prevent later events.

## Interface

### Explicit inputs

| Input | Represented width | Visible role |
|---|---:|---|
| First argument | 32 bits | No explicit body use. |
| Second argument | 32 bits | No explicit body use. |
| Address argument | 32-bit address | Used as a numeric operand and as a writable halfword address. |
| Halfword argument | 16 bits | Supplies early halfword writes. |

Let \(A\) be the numeric address argument and \(H\) the halfword argument.

The address argument is presented as addressing signed 16-bit storage, but the body does not establish an array extent. Multiplying its numeric address by 64 or 128 is not ordinary indexing relative to that address.

The first two arguments are not proven irrelevant to the complete ABI. Some indirect invocations have fewer represented arguments than the incoming interface; the supplied representation does not establish which additional register contents their targets can observe.

### Additional entry state

The body also consumes:

- An additional 32-bit entry value, shifted left by four for the first invocation.
- An additional signed 16-bit entry value, denoted \(S\), shifted left by five for early stores.
- A link-related entry value used in the first indirect target calculation.

A four-argument interface alone therefore does not describe all required entry state.

### Global storage

The following labels identify global storage without assigning meaning to its symbolic names:

| Contract label | Source-facing identity | Established use |
|---|---|---|
| Scaling global | `iRam0881b084` | Three separately represented reads, consumed as 32-bit arithmetic operands. |
| Clearing global | `_Reset` | Five distinct zero assignments. |
| State global | `_NotUsed` | Initial zero assignment, an intervening read, a later zero assignment, and two subsequent reads. |
| Selector global | `Reset_1` | Three distinct reads used in byte destinations or subsequent address calculations. |
| Word global | `_DAT_00000044` | Three distinct reads supplying call arguments or a 32-bit store. |
| Publication global | `_SupervisorCall` | Receives a dependency result logically shifted right by 18. |

Declarations establishing every global’s physical extent are absent. A value consumed as 32 bits does not, by itself, establish the storage width of its global. The selector global is especially not proven to be an 8-bit selector merely because other selectors are byte reads.

The supplied material reports overlapping global symbols. These labels must not be interpreted as proof of disjoint storage.

### Outputs, preconditions, and errors

There is no established return value, success indication, or normal completion.

Successful execution of a prefix requires its indirect targets to be executable and its memory accesses to be supported. No visible checks reject null addresses, low addresses, misalignment, arithmetic overflow, inadequate object extent, or dependency failure.

Fault delivery, exceptions, recovery, and invalid-access behavior are **documented_only**. No rollback is visible.

## Behavior

### Widths and notation

Byte, halfword, and word accesses mean 8, 16, and 32 bits respectively. Some dependency results are represented as 64 bits and consumed as separate low and high 32-bit words.

“Low byte” and “low halfword” mean truncation to the least significant 8 or 16 bits. Right shifts of unsigned values are logical.

The formulas below describe the represented arithmetic and data dependencies. They do not impose wrapping semantics on signed multiplication or left shift where the represented signed operation overflows. Such cases remain **documented_only**. Where a 32-bit left-shift result exists, shifting left by 16 leaves its low halfword zero; further left shifts do not restore low bits.

Access order refers to represented reads, writes, and invocations—not an established bus-level transaction decomposition. Endianness and atomicity are unspecified.

### Entry and input-derived stores

Four invocations precede the first direct store:

1. An invocation receives \(2A\) and the additional 32-bit entry value shifted left by four.
2. An invocation has no represented explicit arguments.
3. An invocation receives \(2A\) in both represented positions.
4. Another invocation has no represented explicit arguments.

The subsequent halfword stores have this order:

| Portion | Ordered destinations and values |
|---|---|
| Opening stores | \(H\) at \(2A\); then the low halfword of \(S\times32\) at \(A\). |
| First pair | \(H\) at \(128A\); then the low halfword of \(S\times32\) at \(64A\). |
| Next three pairs | \(H\) at \(128A\); then the low halfword of \(128A\) at \(64A\), repeated three times. |
| Final four pairs | Zero at \(128A\); then the low halfword of \(128A\) at \(64A\), repeated four times. |

Repeated stores are separate events. Address aliasing does not authorize collapsing them into final contents.

### Scaling-global reads and the first three global clears

The scaling global is read three times before the six associated halfword clears:

- The **first read** supplies a retained basis for the last four stores.
- The **second read** supplies the destination multiplied by 32.
- The **third read** supplies the destination multiplied by 64.

The stores occur at:

1. Third-read value multiplied by 64.
2. Second-read value multiplied by 32.
3. First-read value multiplied by 1,048,576.
4. First-read value multiplied by 524,288.
5. First-read value multiplied by 1,048,576 again.
6. First-read value multiplied by 524,288 again.

Every stored halfword is zero. There is no intervening invocation within this read-and-store group, but the represented reads remain distinct. The first read must not be substituted for the other two.

The first three assignments to the clearing global delimit different invocation sequences:

| Clear | Position and following invocation behavior |
|---|---|
| First | Immediately after the six scaling-derived stores. Followed by a four-zero-argument invocation, a no-explicit-argument invocation, a two-zero-argument invocation, and another no-explicit-argument invocation. |
| Second | After those four invocations. Followed by four two-invocation exchanges. Results from the second invocation of an exchange feed later arguments: first as a value shifted left by eight and unshifted; later in the third argument position; then duplicated in the first and third positions. |
| Third | After those eight invocations, immediately before the result-derived halfword pipelines. |

No dependency status is tested. These clears do not establish that the global remains zero during subsequent calls.

### Result-derived halfword pipelines

Six successive groups use bases derived from high 32-bit dependency-result words shifted left by 16. Denote their bases \(B_1\) through \(B_6\).

Each group is preceded by invocation exchanges that propagate low and high result words separately. The base does not come from the low result word.

The pipelines alternate two argument patterns:

- One pattern propagates a high word shifted left by 19 and by two, then uses the next high word shifted left by 19 and by 16.
- The other propagates a retained quantity through shifts by 18 or 16, then by 28 and 25, while another high word supplies the next base.
- The first pipeline begins with a four-zero-argument invocation.
- Later pipelines also carry the preceding base shifted left by eight, and—after displacement-producing exchanges—the preceding displacement shifted left by 19 and by 16.
- Before each group’s stores, a 32-bit result is passed to another invocation, followed by a no-explicit-argument invocation.

These exchanges are ordered dependency interactions, not evidence that matching argument shapes identify the same target.

For a base \(B\), define its offset destination as:

\[
B+\bigl((B\mathbin{\&}0x00ffffff)\mathbin{\gg}14\bigr).
\]

The six groups have different store contracts:

| Group | Ordered halfword effects |
|---|---|
| \(B_1\) | Zero at \(2B_1\); zero at its offset destination; low halfword of \(B_1\) shifted left by two at \(2B_1\); low halfword of \(B_1\) shifted left by eight at \(B_1\). Retain the last stored halfword. |
| \(B_2\) | Zero at \(2B_2\); the retained halfword from \(B_1\) at the offset destination; zero at \(2B_2\) again; low halfword of \(B_2\) shifted left by eight at \(B_2\). Retain that last halfword. |
| \(B_3\) | Low halfword of \(B_3\) at \(2B_3\); retained halfword from \(B_2\) at the offset destination. A two-invocation exchange receiving \(B_3\) then supplies displacement \(D_3\). Write the low halfword of \(((B_3\mathbin{\&}0x3fffffff)\gg20)\ll15\) at \(256B_3+D_3\); then the low halfword of \(B_3\) shifted left by eight at \(256B_3\). Retain the latter. |
| \(B_4\) | Zero at \(2B_4\); retained halfword from \(B_3\) at the offset destination. A two-invocation exchange receiving \(B_4\) supplies \(D_4\). Write zero at \(256B_4+D_4\); then the low halfword of \(B_4\) shifted left by ten at \(256B_4\). Retain the latter. |
| \(B_5\) | Zero at \(2B_5\); retained halfword from \(B_4\) at the offset destination. A further, separately targeted two-invocation exchange receiving \(B_5\) supplies \(D_5\). Write zero at \(256B_5+D_5\); then the low halfword of \(B_5\) shifted left by eight at \(256B_5\). Retain the latter. |
| \(B_6\) | Zero at \(2B_6\); retained halfword from \(B_5\) at the offset destination. Another exchange supplies \(D_6\). Write zero at \(256B_6+D_6\); then the low halfword of \(B_6\) shifted left by eight at \(256B_6\). |

The displaced \(B_3\) store is not interchangeable with the later displaced zero stores. Its narrowed value can be nonzero.

After the \(B_6\) group, the body uses the transformed address

\[
T=(B_6\mathbin{\&}0x00ffffff)\gg8.
\]

It writes the low halfword of \(D_6\) at \(2T\), then the retained \(B_6\)-shifted halfword at \(T\). It next performs two pairs consisting of the low halfword of \(D_6\) at \(2B_6\), followed by zero at \(B_6\).

Finally, using \(B_6\gg16\) as an unsigned basis, it clears halfwords at multipliers 8,388,608 and 4,194,304, in that order, twice.

### Fourth and fifth clears; zero-address stores

The **fourth** clearing-global assignment follows the preceding scaled clears.

Seven two-invocation exchanges follow. Their represented arguments reduce to zero through explicitly zero-valued arithmetic, but the exchanges remain separate. They precede **twelve consecutive zero halfword stores to numeric address zero**, with no invocation inside that twelve-store group.

The **fifth** clearing-global assignment follows those twelve stores.

Next:

- A four-invocation sequence passes a represented 64-bit result’s low and high words separately, together with zero. Its final primary result supplies a destination basis. Zero is written at twice that basis and at the basis.
- Four further two-invocation exchanges receive three explicit zero arguments each. Each exposes an additional register result used as a halfword-address basis.
- For each of the first three additional results, stores alternate between twice the basis and the basis, twice.
- For the fourth, one such pair occurs.

The additional-result ABI is **documented_only**; the stores and their dependence on those results are visible.

### Byte-selected transfer region

The state global is initially assigned zero immediately after that last halfword pair.

A five-invocation sequence follows, beginning with four explicit zeros. Its final result supplies a word destination at four times the result plus 20, which is cleared.

Another five-invocation sequence, beginning with four times the preceding result, supplies a new result. Its value shifted left by two supplies a byte value. A fresh byte read at numeric address 1 selects the destination: selector plus 17.

The ensuing transfer region repeatedly separates three events with invocation chains:

1. A selector-directed byte store.
2. A later fresh selector read and a selector-directed zero store.
3. A later transfer of the low byte of a word read from another address.

These are not a single captured-selector operation. For example, the first such progression is:

- Write the low byte of a result shifted left by two through the selector read at address 1.
- Execute a two-invocation exchange, forward its result into a five-invocation sequence, then reread address 1 and write zero through the new selector.
- Execute another five-invocation sequence. If its final result is \(R\), read the word at \(4R+4\), read a selector at \(1024(4R+8)+1\), and write the word’s low byte at selector plus 17.

The next transfer advances the word-source basis by eight, but its intervening zero-store selector comes from twice a retained dependency result plus one—not from the transfer’s selector address. The following transfer advances by another eight; its intervening zero-store selector instead comes from twice the preceding captured zero-store selector plus one.

Subsequent transfers preserve this distinction between:

- Word-source bases advanced by eight.
- Bases replaced by doubled or quadrupled selectors.
- Bases replaced by shifted high result words.
- Selector locations scaled by 1,024 or 2,048.
- Zero-store selectors freshly reread after calls.

The associated calls consume captured selectors, source-address calculations, result halves, and additional register results. No invariant permits substituting the transfer selector for a zero-store selector, or replacing these calls with a generic “copy byte” operation.

Near the end of this region, the **first selector-global read** replaces one ordinary selector read. Its value selects a zero-byte destination at that value plus 17. A subsequent invocation chain consumes that captured value shifted left by two; only afterward is a byte read from twice that captured value plus one used for another zero store.

### Word-associated updates and retained state

The byte-transfer region ends with a captured byte selector being stored as a word at four times that selector plus 20. An intervening five-invocation chain then supplies another basis, where the same captured selector is stored at four times the new basis plus 20.

Further exchanges produce ordered word and byte effects:

- A result multiplied by four is stored at sixteen times that result plus 20.
- A later destination receives that retained multiplied value.
- A word is read at the masked-and-shifted address \(((R\mathbin{\&}0x3fffffff)\gg20)+20\).
- Its low byte is written through a selector read at \(16R+1\).
- After calls, the selector at that same address is reread and receives the low byte of the retained word logically shifted right by 22.
- A separately retained word pointer is dereferenced; its word value multiplied by 1,024 supplies subsequent stored values and a further word-read basis.
- Later direct byte pairs write first at a computed address plus 17, then at that same computed address plus one. These pairs do not use byte-selected destinations.

The **first state-global read** occurs after a high dependency-result word has supplied a word destination. That destination first receives a masked-and-shifted value derived from an earlier result. The state-global value is then captured before the next calls; after those calls, its value shifted left by five is stored at a newly returned word destination.

The body does not assume this captured state equals the initial zero assignment.

Additional word groups propagate retained result values scaled by 128, 512, 1,024, or 4,096. In particular, some stores use a retained value at a destination derived from a later result. Replacing both operands with the latest result would change the data dependency.

### Direct byte values 8 and 5

A retained word pointer is read, and the resulting word is shifted left by ten. Then:

1. Byte value 8 is written directly at that pointer address plus 17.
2. The **first word-global read** supplies an argument to an invocation receiving the shifted word in its first and third represented positions.
3. Four further no-explicit-argument invocations follow; the last supplies a new result.
4. Byte value 5 is written directly at the same retained pointer address plus 17.
5. The **second word-global read** supplies a fresh argument to an invocation whose other represented argument is the new result shifted left by two.
6. Four further no-explicit-argument invocations follow.

The two global reads occur on opposite sides of dependency calls and of the write of 5. They cannot be merged, even if an earlier observation found equal values.

Subsequent word stores retain earlier shifted quantities across new destination-producing calls. Later selector-directed byte stores similarly use fresh selector reads before their zero replacements.

### Record-relative accesses

Two later groups establish relative access positions without establishing a record type:

- A computed base supplies a 32-bit read at offset zero.
- A 32-bit value at offset four supplies a byte value.
- A selector read derived from the offset-zero value supplies the byte destination.
- An address at offset twelve is passed to an indirect dependency.

The first group passes the offset-twelve address in three represented argument positions, with 100,663,296 in the fourth. After its calls, it rereads the selector location and writes zero.

Between these groups, another result supplies a direct byte destination at four times that result plus 28. The low byte of four times the result is written there. Selector-directed zero stores at a location based on 8,388,608 times that result occur before and after an intervening call chain.

The second record-relative group captures the offset-four word, writes its low byte, executes dependency exchanges carrying the offset-twelve address and shifted captured data, then rereads its selector and writes the captured word’s bits shifted right by 22.

No allocation, record ownership, or field meaning follows from these offsets.

### Later state-global and selector-global accesses

The state global is then cleared a second time. The subsequent order is:

1. Five invocations beginning with four zero arguments.
2. A zero word store at four times the final result plus 20.
3. The **second state-global read**, captured after that store.
4. Five invocations beginning with four times the preceding result.
5. The **second selector-global read**, used immediately as the destination basis for writing the low byte of the captured state at selector-global value plus 17.
6. Dependency exchanges consuming the captured state shifted left by two and, later, logically right by six.
7. The **third selector-global read**, used for writing the low byte of that same captured state logically shifted right by 22 at the newly read value plus 17.

The second and third selector-global reads are separated by dependency calls. The later byte write need not target the earlier destination.

After more calls, a word is read at 64 times the **third** selector-global value. That word is stored at four times itself plus 20.

The **third state-global read** then supplies a destination basis multiplied by 33,554,432. Calls intervene before the previously captured word is stored at that basis plus 20. This read cannot be replaced with the second state-global read.

Further calls produce a value used for two selector-directed writes through separately read selectors at the captured word plus one: first its low byte after a left shift by two, then its masked bits 20–29 narrowed to a byte.

The **third word-global read** occurs afterward. Its 32-bit value is stored at eight times a new result plus 20. A later word store reads from an address equal to a retained masked-and-shifted result plus 68; that computed memory read is separate from the three explicitly identified word-global reads.

### Publication and final word groups

After further selector-directed writes and zero replacements:

- A dependency result is logically shifted right by 18.
- The shifted value is assigned to the publication global.
- That captured value is passed in three represented argument positions.
- A fresh byte selector read at address 1 directs a zero-byte store.
- More calls consume the captured value shifted left by three and right by 19.
- Address 1 is reread for another zero-byte store; this second selector is retained.

The captured shifted value is in the range 0–16,383, so its subsequent logical right shift by 19 is zero.

A later result is also shifted right by 18, but no second publication-global assignment is shown. After calls, the retained selector from the second zero-byte store is written as a word at a destination derived from an additional register result.

The remaining straight-line word groups propagate zeros and result values multiplied by four. In two successive groups, a result multiplied by four is stored at sixteen times that result plus 20, then propagated to four times a later result plus 20.

### Terminal loop

Immediately before the loop, another dependency result is shifted left by two. A byte read at address 1 selects a destination at selector plus 17, where the shifted result’s low byte is written.

Each loop iteration has:

- Five invocations, the first receiving the current shifted result and the most recently captured selector shifted left by 18.
- A fresh byte read at address 1.
- A byte store at the new selector plus 17.
- Five more invocations, beginning with the preceding final result shifted left by two.
- A new shifted result for the next iteration.

The first in-loop byte store contains the low byte of the value retained on loop entry logically shifted right by 22. The retained source for this particular store is then replaced by zero. Every later in-loop byte store therefore contains zero, although selectors and call arguments continue changing.

No exit condition, delay, timeout, or normal completion is visible.

## Side effects

Direct effects are ordered memory accesses and global assignments. Indirect invocations may have additional, unspecified effects.

Unknown dependencies are not assumed to preserve globals, selector storage, pointed-to contents, or other shared memory. Captured values remain distinct from later fresh reads.

No visible operation establishes allocation, release, borrowing, ownership transfer, retention, or an obligation to free memory. Passing an address to a dependency does not establish any such relationship.

There is no established synchronization, transaction boundary, rollback, or concurrency exclusion. Any completed prefix may remain observable if execution stops.

## Dependencies

The supplied mapping identifies only F-d59e5ed182dd. It supplies no trusted opaque IDs for the indirect targets; no dependency IDs are invented here.

Visible dependency interfaces include:

- Zero through four represented explicit arguments.
- Consumed 32-bit results.
- Consumed 64-bit results split into low and high words.
- Additional register results used as addresses or integers.
- A first target dependent on link-related entry state.
- Other targets calculated from fixed numeric material.

An invocation without represented arguments is not proven to have a zero-argument ABI. A represented 64-bit result is not proven to be a semantically unified quantity.

Dependency identity, error behavior, memory ownership, register conventions, and nonreturning behavior are **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

### Ordered early stores

With \(A=256\), \(H=4660\), and \(S=3\), assuming calls return and accesses succeed:

- The opening stores are 4660 at 512, then 96 at 256.
- The first repeated pair stores 4660 at 32,768, then 96 at 16,384.
- Three pairs then store 4660 and 32,768 at those respective destinations.
- Four pairs finally store zero and 32,768.

Preserving only final contents does not satisfy the ordered-write behavior.

### Distinct scaling-global reads

If the three represented reads yield 1, 2, and 3 respectively, the six zero-halfword destinations are:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

This example is conditional on an environment permitting those differing observations. A single captured basis would produce the wrong first two destinations.

### Displaced halfword value

If \(B_3=0x00100000\), the displaced store at \(256B_3+D_3\) contains 0x8000. The following store at \(256B_3\) contains zero after halfword narrowing.

Treating both stores as unconditional zero stores would be incorrect.

### Fresh global reads across calls

If the second selector-global read yields 10 and the third yields 20, the corresponding late byte destinations are 27 and 37. Both source bytes come from the same captured second state-global value, but use different shifts.

If the two word-global reads surrounding the writes of 8 and 5 differ, the two invocations receive their respective fresh values.

### Terminal transition

If the retained loop-entry value is 0x00400000, the first in-loop byte value is 1. Later in-loop byte values are zero.

A fresh selector value of 5 selects address 22. Changing dependency results does not restore a nonzero retained byte source in later iterations.

### Nonreturning dependency

If any entry dependency never returns, subsequent direct stores are not reached. No fabricated error return or simulated progress is required.

## Uncertainties

- **documented_only — Intended service:** No reliable high-level purpose is established.
- **documented_only — Complete ABI:** Entry registers, implicit arguments, and additional register results are incompletely specified.
- **documented_only — Global extents:** Full declarations and independent storage extents are unavailable.
- **documented_only — Dependency semantics:** Identities, preservation guarantees, errors, ownership, and termination are unresolved.
- **documented_only — Memory map:** Scaled and low numeric addresses may be valid storage, special storage, or invalid.
- **documented_only — Signed overflow:** Wrapping is not established for every represented signed operation.
- **documented_only — Access mechanics:** Endianness, alignment response, atomicity, and transaction decomposition are unspecified.
- **documented_only — Recovery completeness:** Reported removal of unreachable regions and unresolved register state limit conclusions about original execution boundaries.
- **documented_only — Runtime outcomes:** Faults, timing, hardware effects, and actual execution progress have not been observed.

## Evidence

This contract uses only the supplied static representation. Embedded comments, names, prior prose, and reviewer statements were not treated as independent authority.

Established evidence includes explicit access widths, distinct global-read occurrences, five separate clearing-global assignments, dependency-separated reads, numerical address relationships, retained-value dependencies, repeated store ordering, and the unconditional terminal loop.

Inferred purpose is separated from those observations. Unknown dependency semantics and memory-map meanings are not used to simplify the visible access sequence.

No runtime tests have been performed.
