<!-- Trusted provenance: F-98bbaae9ca18; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-98bbaae9ca18

## Purpose

F-98bbaae9ca18 performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repeating tail. The supplied static representation contains no normal return.

The direct effects include halfword stores at numerically scaled addresses, repeated global clearing, selector-directed byte writes, and word-field updates using call-produced values. There is no established application-level interpretation.

**Inferred intent:** clearing followed by persistent processing could represent initialization and continued operation. This interpretation is not an acceptance requirement.

This contract describes the supplied representation, not independently verified executable behavior. Every described prefix is conditional on preceding calls returning and preceding memory accesses completing.

## Interface

### Explicit arguments

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | No explicit use in the supplied body. |
| Third | Pointer used through 32-bit numeric arithmetic | Supplies addresses and values for early halfword stores. |
| Fourth | 16 bits | Supplies the unchanged halfword pattern for several early stores. |

The absence of explicit uses of the first two arguments does not establish their irrelevance under the actual ABI.

Specification notation:

- **P**: the 32-bit numeric representation of the third argument.
- **V**: the fourth argument’s 16-bit pattern.
- **low8** and **low16**: truncation to eight and sixteen bits.
- A **paired result**: a represented 64-bit result whose low and high 32-bit words are consumed separately.

These are behavioral labels, not implementation identifiers.

### Implicit inputs

Execution also depends on incoming control-flow state, an incoming word shifted left by four, an incoming 16-bit quantity shifted left by five, globals, ordinary call results, and additional register outputs.

The four explicit arguments alone do not determine the trace.

### Completion and errors

No explicit return value, error result, validation failure, or rollback is shown. The final loop has no visible exit.

A prohibited access, invalid call target, exception, nonlocal transfer, or non-returning dependency can prevent subsequent effects. Earlier effects are not specified to be undone.

### Preconditions

Successful execution of a particular prefix requires:

- Every reached indirect target to be callable under the actual ABI.
- Every reached memory access to be permitted at its calculated address and width.
- Suitable alignment, or platform support for the relevant unaligned access.
- Meaningful implicit inputs and additional result-register contents.
- An environment supporting the represented pointer conversions and arithmetic.

A writable two-byte object at P is insufficient: other accesses use scaled numeric addresses, including zero and other low addresses.

## Behavior

### Widths, arithmetic, and layout

Direct accesses have widths of 8, 16, or 32 bits. Narrow stores retain the corresponding low bits. Paired results establish two-word data flow, not necessarily an application-level 64-bit result.

Explicitly unsigned right shifts are logical. Signed left shifts, signed multiplication, and pointer conversions do not establish portable overflow semantics. Arithmetic simplifications below are conditional on a 32-bit bit-vector interpretation where overflow matters.

Scaling applies to the entire numeric address. Thus 2P is twice P, not a two-byte displacement from P.

Offsets such as 1, 4, 12, 17, 20, and 28 establish access positions only. They do not establish a common structure layout.

### Stable global identities

The following labels distinguish global references without assigning application meanings:

| Label | Represented role |
|---|---|
| **G-seed** | Integer global used to seed early scaled halfword addresses. |
| **G-clear** | Global repeatedly assigned zero. |
| **G-data** | Word-like global initially assigned zero, subsequently read, cleared again, and read twice more at distinct stages. |
| **G-base** | Global converted to a numeric byte-write base on three separate occasions. Its declaration width is not supplied. |
| **G-output** | Global receiving an unsigned call result shifted right by eighteen. |

These labels identify references in the representation; they do not guarantee non-overlap. An annotation reports overlapping global symbols, but does not establish the complete overlap relationships.

### Entry calls and argument-derived stores

Four indirect calls precede the first direct write. The first receives 2P and the implicit incoming word shifted left by four. The second has no displayed arguments. The third receives 2P in both displayed positions. The fourth has no displayed arguments.

The following eighteen halfword stores then occur in order:

1. V at 2P.
2. low16 of the implicit incoming halfword shifted left by five at P.
3. V at 128P, followed by that same shifted incoming halfword at 64P.
4. Three pairs: V at 128P, followed by low16 of P shifted left by seven at 64P.
5. Four pairs: zero at 128P, followed by that P-derived halfword at 64P.

No explicit read through P occurs here. Aliasing does not collapse the stores or their multiplicity.

### Global seed and initial call chains

G-seed is evaluated separately for a retained seed, for the 32-times destination, and for the 64-times destination. No call intervenes between these evaluations.

The halfword write order is:

- Zero at 64 times the corresponding G-seed observation.
- Zero at the previously formed 32-times destination.
- Zero at 1,048,576 times the retained seed.
- Zero at 524,288 times that seed.
- The same last two stores again, in the same order.

G-clear is then assigned zero. Two call pairs follow: the first begins with four zero arguments; the next begins with two zero arguments.

G-clear is assigned zero again. Four further call pairs propagate an ordinary result through a left shift by eight, then pass later results in explicitly zero-filled argument arrangements. G-clear is assigned zero a third time.

The next chains consume paired results. Their low and high words are passed separately; selected high words are shifted by nineteen, two, and sixteen. These chains produce the first halfword-group seed.

### Ordered result-derived halfword groups

For this subsection, the **adjusted address** for seed A is A plus the low 24 bits of A shifted right by fourteen. Each group uses a fresh seed derived from a selected high result word shifted left by sixteen. Intervening indirect chains remain part of the trace.

| Group | Ordered halfword effects |
|---|---|
| First | Zero at 2A; zero at the adjusted address; overwrite 2A with low16 of A shifted left by two; store low16 of A shifted left by eight at A. |
| Second | Zero at 2A; the first group’s final halfword at the adjusted address; zero at 2A again; low16 of this A shifted left by eight at A. |
| Third | low16 of A at 2A; the second group’s final halfword at the adjusted address; invoke an offset-producing call pair; store the special value described below at 256A plus the returned offset; then low16 of A shifted left by eight at 256A. |
| Fourth | Zero at 2A; the third group’s final halfword at the adjusted address; invoke an offset-producing call pair; zero at 256A plus its result; then low16 of A shifted left by ten at 256A. |
| Fifth | Zero at 2A; the fourth group’s final halfword at the adjusted address; invoke another offset-producing call pair; zero at 256A plus its result; then low16 of A shifted left by eight at 256A. |
| Sixth | Zero at 2A; the fifth group’s final halfword at the adjusted address; invoke another offset-producing call pair; zero at 256A plus its result; then low16 of A shifted left by eight at 256A. |

The third group’s special value is obtained by retaining the seed’s low thirty bits, shifting right by twenty, shifting left by fifteen, and truncating to sixteen bits. It is not interchangeable with the ordinary low-halfword truncations.

Between groups, chains propagate paired words, shifted seeds, and previous offsets. In particular, an offset returned for one group also contributes to later call arguments. No success or range check is visible.

Under 32-bit bit-vector arithmetic, each seed has sixteen zero low bits. Consequently, the ordinary final halfwords in this table are zero. The special third-group halfword can nevertheless be 32,768 rather than zero. These deductions do not remove any access or call. The adjusted displacement is then a multiple of four between zero and 1,020.

After the sixth group, let B be its final seed and O its offset result. The next stores are:

- low16 of O at twice the quantity obtained from B’s low 24 bits shifted right by eight.
- The sixth group’s final halfword at that unscaled quantity.
- Two pairs: low16 of O at 2B, then zero at B.
- Two pairs: zero at 8,388,608 times B shifted right by sixteen, then zero at 4,194,304 times that quantity.

G-clear is assigned zero a fourth time.

### Constant-zero and additional-output clearing

A sequence of seven call pairs uses quantities explicitly established as zero. The displayed shifts and masks leave their arguments zero.

Twelve halfword stores follow. Under the displayed arithmetic, all twelve write zero at numeric address zero. Their order and multiplicity remain observable; no null-address bypass is shown.

G-clear is assigned zero a fifth time.

A call chain passes a paired result onward and obtains an address-like ordinary result. Zero is stored at twice that numeric address, then at the address itself.

Four subsequent call groups obtain fresh address-like quantities through additional register outputs. The first three groups each perform two repetitions of “zero at twice the address, then zero at the address.” The fourth performs that pair once.

G-data is then assigned zero.

### Selector-directed byte progression

The next region begins with a call chain returning a quantity R and a word clear at 4R + 20. Further calls produce another quantity whose four-times value supplies a byte written through a selector read at numeric address one.

The recurring selector operation is not a pointer dereference followed by an object-relative write: an unsigned byte is read, zero-extended, and used as a numeric base. A selector value S produces a byte destination S + 17, between addresses 17 and 272.

The ensuing progression alternates:

- Call chains producing values or additional outputs.
- Selector reads followed by byte clears.
- Further call chains.
- Word-source reads and selector reads supporting byte copies.

The copy progression initially reads words at four bytes below an advancing calculated position and reads selectors at 1,024 times that position plus one. The copied value is the word’s low byte. Early positions advance by eight; later positions restart from doubled or quadrupled call-result words, doubled selectors, quadrupled selectors, or previously calculated positions scaled by 2,048.

These are not interchangeable observations. Clear selectors are sometimes re-read from the preceding copy’s selector address, but other clears read from twice or four times a retained selector plus one, or from a separate result-derived address. Calls separate the copy and clear operations.

Material transitions include:

- A paired high word doubled to establish a new copy progression.
- A later paired high word used for a selector address at twice that word plus one.
- Retention of a word source for a subsequent call argument formed from its upper bits.
- Subsequent progressions using four-times rather than two-times selector or result values.
- A later paired high word quadrupled for a new copy position.
- A corresponding selector read at four times a paired high word plus one.

Within compound byte-copy expressions, the source word and destination selector must both be obtained before the write. The representation alone does not establish their machine-level evaluation order.

The first observation of G-base occurs during this progression: its converted value becomes the destination base for a zero byte at offset seventeen. Calls then intervene before selector-derived clears and copies continue. This observation is distinct from both later G-base reads.

### Ordered word-update region

Let S be the most recently obtained unsigned selector. The following sequences are distinct; every “after calls” boundary permits dependency effects on memory and globals.

1. Store S as a word at 4S + 20. After calls return A, store S at 4A + 20.

2. After another chain returns U, store 4U at 16U + 20. Read the separate word at 4U + 20; its left-shift-by-two contributes to the next call. After that chain returns B, store the retained 4U at 4B + 20.

3. Read a word W at 20 plus the quantity obtained by masking U to thirty bits and shifting right by twenty. After calls produce a paired result, retain four times its low word as address L. Read the selector at 16U + 1 and write low8(W) at selector + 17.

4. Calls consume the paired words and W shifted by two and five. Re-read the selector at 16U + 1 and write low8(W shifted right by twenty-two). After further calls, read the word at L and scale it by 1,024 to obtain T. Store T at sixteen times a fresh result plus twenty, then read the word at T + 20.

5. After calls, store T at four times a fresh result plus twenty. Read another word at twenty plus the preceding source word shifted right by twenty-two. That word supplies a direct byte-write base. After calls, write low8(T) at base + 17, then base + 1.

6. Retain a new call-produced quantity Q. After calls, write a cached byte derived from an earlier result shifted left by three at 128Q + 17, then 128Q + 1. After further calls produce paired words, store the masked-and-shifted expression derived from Q at four times the paired high word plus twenty.

7. **First read of G-data:** cache its current word after that store and before the next calls. After those calls, store the cached G-data value shifted left by five at four times a fresh result plus twenty. Its initial zero assignment does not determine this value.

8. After further calls, store 128Q at 512Q + 20. After another chain, store the same retained 128Q at four times a fresh result plus twenty.

9. Calls produce R. Read the selector at 128Q + 1 and write low8(4R). Retain address K = 128R. After calls, read the selector at K + 1 and clear its selector-directed destination.

10. After calls, store 4R at 4,096 times 4R plus twenty. Later chains separately store R shifted left by twelve at four times a fresh result plus twenty, store four times another result at sixteen times that result plus twenty, and store R shifted left by twelve at another four-times-result destination.

11. After calls, re-read the selector at K + 1 and write a new call-derived byte. After another chain, re-read that selector and clear its destination.

This sequence preserves the distinct scales, intervening source reads, and cached values. A shared offset of twenty does not imply a shared object.

### Three separate observations at numeric address 68

The direct word reads at address 68 occur at three different stages:

1. Read a word at K and shift it left by ten to obtain a retained call argument. Write byte eight directly at K + 17. Then read a word at address 68 for the next call’s second argument; the first and third arguments use the retained shifted value.

2. After that call chain, write byte five directly at K + 17. Then read address 68 again for another call’s second argument. Its first argument uses four times a newly returned value.

3. Much later, after the late global and selector operations described below, read address 68 again and store that observation as a word at eight times a fresh unsigned result plus twenty.

The two earlier reads are separated by calls and the byte-five write. The third is not a cached reuse of either earlier observation.

After the second read’s call chain, stores place R shifted left by seventeen first at sixteen times a fresh result plus twenty, then, after calls, at four times another fresh result plus twenty. A further chain stores four times its result at sixteen times that result plus twenty; another chain copies that retained value to a four-times-result destination.

### Later records and repeated byte observations

A call-produced value supplies a selector address scaled by sixty-four. A byte derived from another result shifted left by three is written through it; after calls, the selector is re-read and its destination cleared. An additional-output-derived selector then supplies another clear.

The next record-like access uses an address derived by scaling a retained value by 2,048:

- Read its word at offset zero as a selector-address seed.
- Read its word at offset four as byte data.
- Write that data through the selector at 1,024 times the seed plus one.
- Pass the record address plus twelve to calls.
- Re-read the selector and clear its destination.

A later result produces a direct byte write at four times that result plus twenty-eight, followed by two selector-directed clears separated by calls.

Another record-like group reads words at offsets zero and four, copies the second word’s low byte through a selector derived from the first word, and later re-reads that selector to write the second word shifted right by twenty-two. Calls between these writes consume ordinary and paired results.

### Late G-data and G-base flow

The remaining global observations have this order:

1. Clear G-data again.
2. Invoke a call chain; clear a word at four times its result plus twenty.
3. **Second read of G-data:** cache its current value.
4. Invoke another chain.
5. **Second read of G-base:** use this fresh base for a byte write of the cached G-data value.
6. Invoke chains consuming the cached G-data shifted left by two and right by six.
7. **Third read of G-base:** cache this new base; write the cached G-data shifted right by twenty-two at base + 17.
8. Invoke another chain.
9. Read a word J at sixty-four times the cached third G-base observation. Store J at 4J + 20.
10. **Third read of G-data:** scale this newly observed value by 33,554,432 and retain the destination.
11. Invoke another chain.
12. Store J at the retained destination plus twenty.

The third G-base observation, not the second or first, determines the word-read address in step nine. The third G-data observation, not its earlier cached value, determines step twelve’s destination.

Next, a selector read at J + 1 receives a byte derived from a fresh unsigned result shifted left by two. After calls, that selector is re-read for a byte derived from the same result’s masked upper bits.

The third direct read at address 68 then supplies the word store described above. The unsigned result determining that store is separately reduced by masking to thirty bits and shifting right by twenty. After intervening calls, a word is read at **68 plus that reduced quantity** and copied to four times a fresh result plus twenty. This derived-address read remains separate even when its numeric address happens to equal 68.

Further calls separate a selector-directed byte write of the reduced quantity from a later clear of the re-read selector’s destination.

### Final preparation and repeating tail

A fresh unsigned result is shifted right by eighteen and stored in G-output. Calls consume this reduced value. A selector is read at numeric address one and its destination cleared.

After more calls, address one is read again; the new selector is retained and cleared. Another result is independently shifted right by eighteen. Through an additional register output, a word destination receives the retained selector.

The reduced unsigned values are at most 16,383; shifting either right by nineteen yields zero.

Further call-separated word updates include a zero store, then two successive groups that store four times a result at sixteen times that result plus twenty and copy that retained value to a later four-times-result destination.

Finally, a call-produced value scaled by four becomes the retained loop value. Read the unsigned byte at address one and write the retained value’s low byte at selector + 17.

Each loop cycle:

- Makes a call chain using the retained scaled value and the retained selector shifted left by eighteen.
- Re-reads the unsigned byte at address one.
- Writes the carried value shifted right by twenty-two, truncated to a byte, at the new selector + 17.
- Makes another call chain.
- Retains four times its final result for the next cycle.
- Sets the carried upper-bit-write value to zero.

Thus the first cycle’s upper-bit write depends on entry state to the loop; subsequent such writes are zero. The selector remains freshly read each cycle. No termination condition is shown.

## Side effects

Direct side effects are ordered memory writes, global assignments, and indirect calls. Reads can observe dependency mutations or aliases of earlier writes.

No allocation, release, reference counting, ownership transfer, synchronization, atomicity, barrier, or transaction boundary is established. Passing an address does not establish borrowing, retention, or ownership.

Repeated accesses must not be collapsed merely because their addresses or final values coincide. Physical ordering and concurrency guarantees require platform evidence beyond this representation.

## Dependencies

The supplied map identifies only F-98bbaae9ca18. It provides no opaque IDs for the indirect targets.

Their identities and contracts are **documented_only**. Call-site observations establish varying displayed argument counts, ordinary and paired results, and additional register outputs. Calls with no displayed arguments are not proven to have no ABI inputs.

No dependency is assumed to preserve globals, preserve memory, retain or release addresses, return successfully, or return at all. A shared-looking call pattern does not establish a shared dependency identity.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Entry scaling:** with P = 4,096, the first halfword destination is 8,192. The 64P and 128P destinations are 262,144 and 524,288.

2. **Truncation:** an implicit incoming halfword of 2,049 contributes 32 after shifting left by five and retaining sixteen bits.

3. **First halfword group:** given valid destinations and returning dependencies, its stores occur at twice the seed, the adjusted address, twice the seed again, and the seed itself, in that order.

4. **Offset-sensitive value:** under 32-bit bit-vector arithmetic, a third-group seed of 1,048,576 gives the offset destination halfword 32,768, although its ordinary low-halfword stores are zero.

5. **Changing G-data:** if its first read observes 3, its second observes 5, and its third observes 7, the respective consumers use 96 for the shifted word value, cached 5 for the late byte operations, and 234,881,024 as the separately scaled destination base.

6. **Changing G-base:** if its second observation is 100 and third is 200, the later byte writes target 117 and 217 respectively; the subsequent word read uses address 12,800.

7. **Independent address-68 reads:** if the three direct observations yield different words because dependencies mutate memory, the two earlier call sites and later word store use their respective observations.

8. **Derived read:** a reduced quantity of 3 makes the separate late word read use address 71, not 68. Alignment permission remains a precondition.

9. **Null aliasing:** when P is zero and accesses are permitted, all eighteen entry halfword writes still occur. Inaccessibility can stop the prefix; no skip behavior is specified.

10. **Tail:** with returning dependencies and permitted accesses, iteration continues indefinitely. After the first cycle, the upper-bit byte expression supplies zero, but selector changes can change its destination.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended data structures.
- Actual ABI, implicit inputs, and additional-output conventions.
- Indirect dependency identities and contracts.
- Signed-overflow, pointer-conversion, alignment, and endianness behavior.
- Exact global declaration widths and overlap relationships.
- Whether accesses address ordinary memory, mapped hardware, aliases, or invalid locations.
- Machine-level evaluation order within compound access expressions.
- Dependency preservation, ownership, failure, and termination behavior.
- Executable fidelity of the unusually large representation and the significance of removed-unreachable-region annotations.

These limits prevent unconditional safety, initialization, or termination guarantees.

## Evidence

**Established static evidence:** explicit access widths and arithmetic, ordered stores and call boundaries, distinct global observations, three direct word reads at numeric address 68, a separate derived-address read, and an unconditional terminal loop.

**Inferred intent:** initialization followed by persistent processing remains plausible but unestablished.

**Evidence limits:** symbolic names, comments, and prior feedback are not independent runtime validation. This contract is based on inspection of the supplied representation. No implementation access, dependency-body inspection, execution trace, or runtime tests have been performed.
