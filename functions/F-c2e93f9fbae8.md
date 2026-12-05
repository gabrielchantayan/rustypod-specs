<!-- Trusted provenance: F-c2e93f9fbae8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c2e93f9fbae8

## Purpose

F-c2e93f9fbae8 performs an ordered sequence of indirect calls, calculated-address memory accesses, and global-state changes, followed by an unconditional repetition with no visible normal exit.

**Established static evidence:** the operation writes halfwords, bytes, and words; uses dependency outputs and loaded memory as addresses; accesses address zero; and eventually repeats indefinitely if calls return and memory accesses succeed.

**Inferred intent:** some early writes resemble initialization. No application-level service, hardware protocol, reset operation, or data-structure format is established.

This is a static behavioral contract, not a claim of machine-level fidelity. Exhaustive ordering within one explicitly identified middle subsequence remains **documented_only** below. That limitation concerns the coverage of this document, not an absence of ordering in the supplied representation.

## Interface

### Explicit inputs

| Input | Represented form | Visible use |
|---|---|---|
| First argument | Opaque 32-bit value | No explicit use. |
| Second argument | Opaque 32-bit value | No explicit use. |
| Third argument | Pointer in a 32-bit address model, nominally to a signed 16-bit object | Numeric operand for addresses and payloads; also a direct write destination. |
| Fourth argument | Opaque 16-bit value | Payload for opening halfword stores. |

The third argument does not establish an array extent, object layout, allocation, or ownership. Multiplying its numeric address is not ordinary pointer-relative indexing. Its initial pointee is not explicitly read.

### Implicit inputs

Execution also depends on:

- An incoming link-related value determining the first indirect-call destination.
- Incoming 32-bit and signed 16-bit execution-state values.
- Global storage and a fixed word at address 68.
- Primary and secondary outputs of indirect calls.
- Bytes and words read from calculated addresses.

Consequently, the four explicit arguments are insufficient to describe a standalone invocation.

### Outputs, completion, and preconditions

No explicit return value, error result, or completion flag is represented. The terminal repetition has no visible exit.

A successful execution prefix requires executable indirect targets, valid implicit state, and memory supporting every reached access at its represented width. Calls must return when subsequent behavior is expected. No visible validation enforces these requirements.

Failure may occur before the terminal repetition. Fault behavior, exceptional transfers, and non-returning dependency behavior are unresolved. No rollback is visible.

## Behavior

### Interpretation rules

Bytes, halfwords, and words have represented widths of 8, 16, and 32 bits. Addresses are represented as 32-bit values. Some dependency outputs occupy a 64-bit container whose lower and upper words are consumed separately; this does not establish a conventional 64-bit return interface.

Stores retain the low 8, 16, or 32 payload bits according to their width. A loaded byte used as a selector is unsigned and therefore lies between 0 and 255.

Unsigned 32-bit arithmetic supports modulo-\(2^{32}\) interpretation. Signed shifts, signed overflow, and signed address arithmetic are not uniformly defined by the supplied representation. Expressions below describe the represented relationships; machine-width wrapping for otherwise ambiguous operations is conditional.

No endianness, alignment policy, address-space permissions, or memory-mapped-device semantics are established.

For compactness:

- \(P\) is the numeric third-argument address.
- \(V\) is the fourth argument.
- “Low halfword” and “low byte” mean truncation to 16 and 8 bits.
- A selector-derived byte write reads an unsigned byte \(s\) and writes at numeric address \(s+17\).

These are descriptive mathematical labels, not dependency identities.

### 1. Opening calls and eighteen halfword stores

Four indirect calls precede the first explicit store. The first receives \(2P\) and the incoming 32-bit state shifted left four places. The third receives \(2P\) in both visible argument positions. The second and fourth have no explicit arguments.

Let \(Q\) be the low halfword of the incoming signed halfword state shifted left five places, and \(T\) the low halfword of \(128P\). The following stores have no intervening visible call:

| Order | Halfword writes |
|---|---|
| First pair | \(V\) at \(2P\), then \(Q\) at \(P\). |
| Second pair | \(V\) at \(128P\), then \(Q\) at \(64P\). |
| Next three pairs | Each writes \(V\) at \(128P\), then \(T\) at \(64P\). |
| Last four pairs | Each writes zero at \(128P\), then \(T\) at \(64P\). |

All eighteen events are preserved even if addresses alias or repeated payloads agree.

### 2. Three global evaluations and six clearing stores

An address-generating global is evaluated **three separate times before the first clearing store**:

1. The first value is captured for the four large-scale destinations.
2. The second determines the scale-32 destination, which is captured.
3. The third determines the scale-64 destination.

Calling the three read results \(G_1,G_2,G_3\), the ordered halfword zero stores target:

\[
64G_3,\quad 32G_2,\quad 2^{20}G_1,\quad 2^{19}G_1,\quad
2^{20}G_1,\quad 2^{19}G_1.
\]

There is no intervening explicit call. Equal read results are nevertheless not established, particularly for side-effecting storage.

### 3. First three `_Reset` assignments and early calls

The five explicit assignments to `_Reset` are distinct events. The first three occur here:

| Assignment | Position and continuation |
|---|---|
| First zero | Immediately after the six global-derived clears. Four calls follow: a four-zero-argument call, an argumentless call, a two-zero-argument call, and an argumentless call. |
| Second zero | Immediately after those four calls. Eight calls follow. They introduce a returned word, pass its left-shifted form together with the unshifted word, and subsequently forward two later results through further calls. |
| Third zero | Immediately after those eight calls, before the first address-derived halfword group. |

The eight-call chain after the second assignment visibly passes, in order, four zeros; a result-producing argumentless call; that result shifted left eight places together with zero, the original result, and zero; another result-producing call; zero, zero, that result, and zero; another result-producing call; that result, zero, the same result, and zero; and an argumentless call.

These assignments do not establish that `_Reset` remains zero across calls.

### 4. Six address-derived halfword groups

Each of six successive groups obtains an address from an upper dependency-output word shifted left sixteen places. Denote the addresses \(A_1\) through \(A_6\). Under 32-bit machine arithmetic, each has sixteen low zero bits.

Before each group’s first stores, twelve indirect calls occur, arranged as three four-call chains. Intermediate paired outputs are forwarded, and upper words supply shifted arguments and ultimately the group address. The exact argument tuples for all these calls are **documented_only**; the store ordering and intervening offset-producing calls are specified here.

For an address \(A\), define the secondary destination relationship:

\[
A+\bigl((A\mathbin{\&}\text{0x00ffffff})\text{ shifted right }14\bigr).
\]

| Group | Ordered halfword stores and boundaries |
|---|---|
| \(A_1\) | Zero at \(2A_1\); zero at the secondary destination; low halfword of \(A_1\) shifted left two at \(2A_1\); low halfword of \(A_1\) shifted left eight at \(A_1\). Retain the last payload. |
| \(A_2\) | Zero at \(2A_2\); retained preceding payload at its secondary destination; zero again at \(2A_2\); low halfword of \(A_2\) shifted left eight at \(A_2\). Retain that payload. |
| \(A_3\) | Low halfword of \(A_3\) at \(2A_3\); retained payload at its secondary destination. Two calls then obtain an offset \(D_3\). Write the low halfword of \((((A_3\mathbin{\&}\text{0x3fffffff})\text{ shifted right }20)\text{ shifted left }15)\) at \(256A_3+D_3\), then the low halfword of \(A_3\) shifted left eight at \(256A_3\). |
| \(A_4\) | Zero at \(2A_4\); preceding retained payload at its secondary destination. Two calls obtain \(D_4\). Zero at \(256A_4+D_4\), then low halfword of \(A_4\) shifted left ten at \(256A_4\). |
| \(A_5\) | Zero at \(2A_5\); preceding retained payload at its secondary destination. Two calls obtain \(D_5\). Zero at \(256A_5+D_5\), then low halfword of \(A_5\) shifted left eight at \(256A_5\). |
| \(A_6\) | Zero at \(2A_6\); preceding retained payload at its secondary destination. Two calls obtain \(D_6\). Zero at \(256A_6+D_6\), then low halfword of \(A_6\) shifted left eight at \(256A_6\). |

Each twelve-call boundary separates the preceding group’s completed stores from the next group. Within groups three through six, the first two stores precede the two offset-producing calls; the final two follow them.

Several low-halfword payloads necessarily become zero under machine-width interpretation. This does not remove the stores or their order.

After group six, without another call:

1. An address is formed by masking \(A_6\) to 24 bits and shifting right eight.
2. Its doubled address receives the low halfword of \(D_6\); its own address receives the last retained halfword.
3. Two successive pairs each write the low halfword of \(D_6\) at \(2A_6\), then zero at \(A_6\).
4. With \(H=A_6\) shifted right sixteen as unsigned, four zero stores target \(2^{23}H,2^{22}H,2^{23}H,2^{22}H\).

### 5. Twelve zero-address stores and fifth `_Reset` assignment

The **fourth** `_Reset` zero assignment follows those four scaled clears.

Fourteen calls, in seven pairs, follow. Their visible numeric arguments reduce to zero. The caller’s retained address-generating values are explicitly zero before the following stores.

There are **twelve**, not ten, ordered halfword zero stores:

| Events | Destination construction |
|---|---|
| 1–4 | Twice the zero-valued pointer, the pointer itself, twice the pointer again, then the pointer itself. |
| 5–8 | The zero-valued unsigned operand scaled by 256, 128, \(2^{27}\), then \(2^{26}\). |
| 9–12 | That operand scaled by 256, 128, 256, then 128. |

Every destination and payload is zero. No call interrupts these twelve events.

The **fifth** `_Reset` zero assignment occurs immediately afterward. Four calls then produce a pointer whose doubled numeric address receives a halfword zero, followed by its own address.

Four later two-call groups expose secondary execution-state pointers. The first three groups each perform two zeroing pairs, doubled address first and original address second. The fourth group performs one such pair. These outputs are not established as ordinary declared return values.

### 6. First `_NotUsed` assignment and selector-processing region

Immediately after the fourth secondary-pointer group, `_NotUsed` receives an expression that evaluates to zero from explicitly zero caller state. This is its **first assignment**.

Five calls follow; the final result supplies a word-store destination at four times that result plus 20, receiving zero. Another five calls supply a word whose left-shift-by-two low byte is written through a selector read from address 1.

The ensuing long region alternates selector-derived writes, indirect-call chains, loaded-word payloads, and calculated address progression.

**Coverage boundary — documented_only:** the exhaustive internal read/write trace from that first selector write through the last selector clear immediately preceding the next word-update sequence is not specified here. In particular, this document does not prescribe every repetition count, every advancing-base replacement, every call tuple, or every selector-source address in that interval. Implementations with different traces are not thereby declared equivalent.

Established constraints within that interval include:

- Selectors are freshly loaded after intervening calls; an earlier selector cannot substitute for a later read.
- Loaded words contribute their low bytes to selector-derived writes.
- Working addresses sometimes advance by eight and sometimes are replaced by dependency outputs or doubled selectors.
- One explicit evaluation of `Reset_1` occurs after a call chain and supplies a captured address-generating value. Zero is written directly at that value plus 17. It is not a byte-selector read.
- After further calls and a loaded-word selector write, the captured `Reset_1` value, not a new global evaluation, supplies a left-shifted call argument and the source address relationship \(2R+1\) for a subsequent selector read.
- The interval ends with a freshly read selector and its associated zero byte write, followed by another call chain before the next word store.

No coherent buffer, record, list, or descriptor layout is established by these operations.

### 7. Word updates, retained loads, and paired byte writes

The next established sequence begins by storing the last retained selector as a word at four times that selector plus 20. Subsequent call chains separate the following major actions:

1. Store that retained selector at four times a dependency result plus 20.
2. Obtain another result \(X\); store \(4X\) at \(16X+20\). A later call argument reads the word at \(4X+20\), shifts it left two, and passes it onward. This read is not replaced by the preceding store, whose address differs.
3. Store retained \(4X\) at four times another result plus 20. Read and retain a word from \(((X\mathbin{\&}\text{0x3fffffff})\text{ shifted right }20)+20\).
4. Obtain a pointer from a lower output word shifted left two. A selector read at \(16X+1\) controls a byte write of the retained loaded word’s low byte.
5. After intervening calls, reread that selector-source address and write the low byte of the retained word shifted right 22.
6. After another call chain, load the word at the dependency-derived pointer and scale it by 1024. Store that scaled value at sixteen times a result plus 20, then read and retain the word at the scaled value plus 20.
7. After calls, store the same scaled value at four times another result plus 20. A word read at the retained loaded word shifted right 22, plus 20, supplies a new base.

After further calls, **two consecutive byte writes** target that loaded base plus 17 and then plus 1, both using the low byte of the scaled value. No call separates the pair.

A later captured dependency result, scaled by 128, supplies another base. After calls, two consecutive byte writes target this base plus 17 and then plus 1, both carrying a retained low byte derived from an earlier result shifted left three.

The full call tuples and remaining intermediate word-update trace in this subsection are **documented_only**; the pairs, loaded-value dependencies, and specified boundaries are not interchangeable with unordered pattern inventories.

### 8. `_NotUsed` snapshot and fixed-address word reads

After the second paired byte write and further calls, a word is stored at four times an upper output word plus 20. **The first read of `_NotUsed` occurs immediately after that store and before the next call chain.** Its value is captured.

After that chain, the captured value shifted left five is stored at four times the new result plus 20. A callee changing `_NotUsed` does not retroactively change this payload.

Further word stores and selector writes follow. Their exhaustive intervening trace remains **documented_only**. The following ordered anchors are established:

- A retained pointer’s selector-source byte is read for a nonzero-derived payload, reread after calls for a zero payload, later read for another shifted-result payload, and reread after calls for zero.
- The word at the retained pointer is then loaded and shifted left ten. Byte value 8 is written directly at the pointer plus 17.
- **First fixed read at address 68:** supplies an argument to the immediately following call, together with the shifted loaded word. Five calls complete.
- Byte value 5 is written directly at the same pointer plus 17.
- **Second fixed read at address 68:** supplies an argument to the next call, paired with a shifted dependency result. Another five calls complete.

Thus neither the pointer-plus-17 writes nor the address-68 reads may be merged.

Later ordered regions read adjacent words from calculated bases, use a first word to select a byte source, and use a second word as payload. One call receives the address twelve bytes beyond such a base in three visible positions and constant `0x06000000` in the fourth. Selector sources are reread after calls.

### 9. Late `_NotUsed` and `Reset_1` accesses

Following the later adjacent-word processing:

1. `_NotUsed` is assigned zero for the **second** time.
2. Five calls occur, then a word zero is stored at four times the result plus 20.
3. `_NotUsed` is read for the **second** time, capturing a snapshot before another five-call chain.
4. `Reset_1` is evaluated for the **second** time. The snapshot’s low byte is written at this freshly evaluated address plus 17.
5. Further calls consume the snapshot and shifted forms of it.
6. `Reset_1` is evaluated for the **third** time, after those calls. The low byte of the same snapshot shifted right 22 is written at this newly evaluated address plus 17.
7. Five more calls occur. A word is read at 64 times the third `Reset_1` value. That loaded word is stored at four times itself plus 20.
8. `_NotUsed` is read for the **third** time, freshly. Its value scaled by \(2^{25}\) determines a destination retained across the next five calls; the previously loaded word is then stored at that destination plus 20.

The second and third `Reset_1` evaluations may differ. The second `_NotUsed` snapshot and third `_NotUsed` read may also differ.

After another call chain, a result supplies a shifted byte payload through a selector read at the retained loaded word plus 1. Further calls precede a fresh read of that same selector-source address and a second byte write using a masked high-field payload.

Next, another result determines a word destination at eight times the result plus 20. **The third fixed read at address 68** supplies that word’s payload.

After calls, a separate word read at address \(68+E\), where \(E\) is a masked field extracted from the retained result, supplies another word store. This is a calculated-address read, not an additional unconditional fixed-address-68 read; it coincides with address 68 only when \(E=0\).

### 10. Final preparation and terminal repetition

A retained zero base leads to selector reads from address 1. The final preparation includes:

- A selector-derived field-byte write and, after calls, a fresh selector read followed by zero.
- An unsigned dependency result shifted right 18, assigned to `_SupervisorCall` before the next calls. The assigned value lies in 0–16,383.
- Further address-1 selector reads and zero writes separated by calls.
- A second unsigned result shifted right 18.
- A word store carrying a captured selector at four times a secondary execution-state output plus 20.
- A zero word store followed by two ordered pairs of word stores. Each pair first stores four times a new result at sixteen times that result plus 20, then, after calls, stores the retained scaled value at four times another result plus 20.

A further right shift by 19 of either right-shift-by-18 extraction is zero at the represented unsigned width.

Finally, address 1 supplies a selector, and the low byte of a dependency result shifted left two is written at selector plus 17. That shifted result initializes both a current call argument and a separate retained payload.

Each terminal iteration has ten calls in two five-call chains:

1. The first chain receives the current word and the previous selector shifted left 18.
2. Address 1 is freshly read.
3. The low byte of the retained payload shifted right 22 is written at the new selector plus 17.
4. The second chain begins with the preceding chain’s result shifted left two.
5. Its final result, shifted left two, becomes the next current word. The separate retained payload becomes zero.

Only the first iteration can use a nonzero retained payload. Later iterations explicitly write zero. There is no visible exit condition.

## Side effects

Direct effects include 8-, 16-, and 32-bit writes, global assignments, and byte or word reads that influence subsequent addresses and payloads.

Writes are ordered events, not merely final memory contents. Aliasing is not excluded. Accesses may affect later accesses, and dependencies may change globals or selector-source memory.

No allocation, release, ownership transfer, synchronization, transaction boundary, or recovery mechanism is explicitly identified. Nothing establishes that dependencies preserve globals, retain ownership, release memory, or return normally.

Partial effects may remain after a fault or non-returning call. Reentrancy, concurrency safety, and isolation are unknown.

## Dependencies

Only F-c2e93f9fbae8 has a supplied opaque identity. No opaque IDs are supplied for indirect callees; their identities remain **unresolved**.

Observable interactions include zero-valued arguments, forwarded results, shifted addresses, loaded words, constants, and primary or secondary outputs later treated as pointers.

Similar calling patterns do not establish common target identity or common contracts. No callee preservation, validation, memory-management, or termination guarantee is assumed.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Three global reads:** if the opening address-generating reads yield 1, 2, and 3 respectively, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, subject to access validity.

2. **Twelve zero-address events:** if address zero supports the reached halfword writes, all twelve zero stores occur in their specified order. Four pointer-derived events plus only six unsigned-operand events is insufficient.

3. **Snapshot versus reread:** if the first `_NotUsed` read yields 3 and a following call changes the global to 7, the corresponding snapshot-derived word payload remains \(3\) shifted left five.

4. **Late global separation:** if the second and third `Reset_1` evaluations yield 100 and 200, the associated direct byte destinations are 117 and 217. Reusing the first address is incorrect.

5. **Fresh late `_NotUsed`:** if its late snapshot is zero but its final read is 1, the final read supplies the scale-\(2^{25}\) destination. The earlier zero does not determine that destination.

6. **Paired byte order:** for either specified paired write, base-plus-17 is written before base-plus-1, without an intervening visible call.

7. **Selector range:** selector 255 selects address 272; selector zero selects address 17. This bound does not apply to direct `Reset_1`-derived writes.

8. **Terminal transition:** retained payload `0x00400000` produces first-iteration byte 1. Subsequent iteration payloads are zero, while address 1 is still reread.

9. **Persistence:** if every terminal call returns and every access succeeds, no normal return occurs.

## Uncertainties

The following remain **documented_only**:

- Representation fidelity, omitted regions, actual calling convention, and implicit-state recovery.
- Indirect targets and their contracts.
- Signed arithmetic outside established unsigned operations.
- Exact global-symbol widths and overlapping-storage relationships, notwithstanding explicit access forms.
- Endianness, alignment, permissions, fault handling, and device semantics.
- Dependency ownership, allocation, release, synchronization, and external interruption behavior.
- Exhaustive ordering and argument coverage within the expressly delimited middle subsequences.
- Application purpose and interpretation of apparent fields.

Document coverage gaps do not imply that visible caller ordering is unknowable. Nor do unresolved dependencies justify inventing validation, ownership, or termination.

## Evidence

Evidence consists solely of the supplied static representation and identity mapping.

Established findings include eighteen opening stores; three separate initial global evaluations; five `_Reset` zero assignments; twelve zero-address halfword stores; two `_NotUsed` assignments and three reads; three `Reset_1` evaluations; three unconditional fixed-word reads at address 68; the `_SupervisorCall` assignment; and the unconditional terminal repetition.

Initialization-like purpose is inferred. Callee semantics and environmental behavior are unknown.

No runtime tests have been performed.
