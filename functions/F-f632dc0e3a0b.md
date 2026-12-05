<!-- Trusted provenance: F-f632dc0e3a0b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f632dc0e3a0b

## Purpose

F-f632dc0e3a0b performs an ordered prefix of indirect calls and memory updates, followed by an unconditional repeating call-and-write sequence.

The supplied static representation establishes access widths, numeric address transformations, selected call arguments and results, and ordering between explicit operations. It does not establish an application-level purpose. Names associated with shared storage do not justify describing the function as initialization, reset handling, rendering, or memory management.

This is a **conditional execution contract**: each described operation applies if execution reaches it, preceding dependencies return, and required accesses succeed. Normal completion is not represented.

## Interface

### Explicit and additional inputs

The represented interface has four positional inputs:

| Position | Representation | Explicit use |
|---|---|---|
| First | 32-bit opaque value | No consumption shown. |
| Second | 32-bit opaque value | No consumption shown. |
| Third | Pointer to a signed 16-bit element, also converted to a 32-bit numeric address | Initial destinations and call arguments. |
| Fourth | 16-bit bit pattern | Repeated initial halfword stores. |

Let **P** denote the third input’s numeric address and **V** the fourth input’s bit pattern. These are specification notation, not implementation identifiers.

Additional incoming execution state supplies:

- A value used to construct the first indirect call target.
- A 32-bit value shifted left by four for that call.
- A signed 16-bit value used in early stores.

Their provenance and calling-convention requirements are **documented_only**. Four ordinary arguments alone are not established as sufficient. The first two arguments must not be omitted merely because the represented body does not explicitly consume them.

### Outputs, arithmetic, and preconditions

No ordinary return value or normal return path is shown. If the prefix completes, the function enters a loop without a represented exit.

Explicit accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Selected dependency results are represented as 64 bits and separated into low and high 32-bit components.

Addresses are numeric byte addresses. Scaling P by two doubles its address; it does not mean advancing one element.

For numerical examples and arithmetic deductions, this contract uses a **conditional 32-bit bit-vector interpretation**:

- Address multiplication, addition, and left shifts retain the low 32 bits.
- Byte and halfword stores retain the low 8 and 16 bits.
- Right shifts of explicitly unsigned quantities insert zero bits.

This interpretation is not a claim of portable semantics for signed overflowing expressions. Exact target arithmetic, byte order, alignment, atomicity, and memory mapping remain unresolved.

Continuation requires valid indirect targets and support for every reached memory access, including accesses at very low numeric addresses. There is no visible address validation or dependency-result status check.

## Behavior

### 1. Initial calls and eighteen halfword stores

Four indirect calls precede the first explicit store. Their displayed arguments are, in order:

- Doubled P and the additional incoming 32-bit value shifted left by four.
- No displayed arguments.
- Doubled P in both displayed positions.
- No displayed arguments.

Absence of displayed arguments does not exclude implicit inputs.

Let **S** be the low 16 bits of the incoming signed halfword shifted left by five, and **T** the low 16 bits of P shifted left by seven. The following uninterrupted halfword-store sequence contains eighteen events:

| Portion | Ordered stores |
|---|---|
| First pair | V at 2P; S at P. |
| Second pair | V at 128P; S at 64P. |
| Next three pairs | V at 128P; T at 64P, repeated three times. |
| Final four pairs | Zero at 128P; T at 64P, repeated four times. |

Repeated writes are part of the contract, not just a final-memory requirement. Aliasing is permitted; later writes can overwrite earlier ones.

### 2. Three ordered shared reads and six clears

Call the shared word used here **G0**. There are three distinct 32-bit reads, all before the first of these six stores:

1. The first read saves a value for the final four destinations.
2. The second read saves the destination obtained by scaling its value by 32.
3. The third read supplies the destination scaled by 64.

The function then writes halfword zero at the third-read-derived destination, followed by halfword zero at the saved second-read-derived destination. It next writes halfword zero at 1,048,576 times the first saved value, then 524,288 times that value, and repeats those last two stores once.

Thus the scale-64 store precedes the scale-32 store, although the scale-32 destination was constructed first. The final four destinations reuse the first read; they do not reread G0. No dependency call intervenes in this segment, but equality of the three read values is not an established requirement.

A separate shared location, **G1**, is then assigned zero.

### 3. Early call chains and result-derived halfword updates

Several call chains follow, with additional clears of G1 at boundaries. Some calls receive four displayed zeros; others consume previous results and shifted forms of those results. Selected 64-bit results provide separate low and high words to later calls.

A recurring destination base is a high result word shifted left by 16. For such a base **B**, explicit halfword writes use:

- 2B.
- B plus the unsigned offset obtained by masking B to 24 bits and shifting right by 14.
- B itself.
- 256B.
- A dependency-produced displacement plus 256B.

The first such four-store cluster writes zero at 2B, zero at the extracted-offset destination, the low halfword of B shifted left by two at 2B, and the low halfword of B shifted left by eight at B. Later clusters retain halfword values across calls, repeat doubled-base writes, and use new result-derived bases.

Some clusters perform two writes before a two-call dependency boundary, then write at a returned displacement plus 256B and at 256B. One displacement-associated value is formed by masking a saved word to 30 bits, shifting right by 20, shifting left by 15, and narrowing to 16 bits.

Under the stated bit-vector interpretation, B has sixteen low zero bits. Several shifted-and-narrowed stored values are consequently zero; the masked expression shifted left by 15 can instead retain a nonzero halfword bit. Neither observation removes an access event.

The closing portion also uses a base extracted from B’s low 24 bits and shifted right by eight. It writes a returned displacement’s low halfword through doubled/direct extracted-base destinations and through B-derived destinations, interspersed with explicit zeros. Four further halfword zeros alternate between two destinations scaled from B’s unsigned upper halfword.

No conventional object layout, allocation, or valid address range follows from these calculations.

### 4. Zero-address stores and dependency-output clearing

After another clear of G1, call chains operate on quantities explicitly reduced to zero. Twelve consecutive halfword stores then write zero to numeric address zero. No guard bypasses these stores.

If the first access faults, later effects are not guaranteed. Continuation through the sequence requires writable zero-address storage.

G1 is cleared again. A subsequent four-call chain supplies a destination for two halfword-zero stores: doubled address first, direct address second.

Four further two-call groups supply addresses through additional register outputs whose ABI is undeclared. The first three groups each perform two doubled/direct clearing pairs; the fourth performs one pair. These are not established as conventional declared return values.

The shared location **G2** is then assigned zero. Later calls may modify it.

### 5. Selector-driven byte writes and word fields

A long region interleaves calls with selector-driven byte updates. A selector is an unsigned byte read from a computed address, frequently at displacement 1. The resulting byte value becomes the numeric base of a byte store at displacement 17.

Such selected destinations range from 17 through 272. The enclosing computed address is not retained as an object base for the destination.

Values include low bytes of shifted results, low bytes of loaded words, zeros, and bytes extracted by unsigned shifts. Calls frequently separate an initial selected write from a later selector reread and clearing write. A saved selector and a fresh selector are distinct inputs; neither may replace the other.

The region also writes words at displacement 20 from numerically scaled bases. Scales include 4, 8, 16, 512, and larger powers of two. Values include widened selector bytes, shifted results, zeros, and saved numeric addresses. Some words are later loaded for further address construction.

The access widths and offsets do not establish record sizes, array bounds, or allocation ownership.

### 6. Two direct paired byte-write sequences

Two sequences use direct computed bases rather than selector-selected destinations.

For the first, a saved base **K** is 1,024 times a previously loaded word. A word is read at K plus 20. After five calls and a word store of K to a result-derived field, another word is read at displacement 20 plus that saved word shifted unsigned right by 22. This second loaded word supplies the direct byte base.

Five more calls intervene before two adjacent byte stores: first at that base plus 17, then at that base plus 1. Both store the low byte of saved K. Under the bit-vector interpretation, that byte is zero because K is scaled by 1,024. No call occurs between these stores.

The second pair follows seven calls. Its direct base is 128 times the result retained from the last call before the first pair. Both byte stores use the low byte of eight times the result that selected the earlier word-store destination for K. Again, displacement 17 is written before displacement 1, with no intervening call.

The two pairs therefore differ in both destination construction and value provenance. Neither pair reads a selector to choose its destination.

### 7. G2 captures, clears, and fresh reads

After the second direct pair, five calls produce a split result. A word derived from the retained result used for the 128-scaled base is stored at a destination derived from the high component. **G2 is then read and saved before the next dependency boundary.**

Seven calls follow. A word store uses the saved G2 value shifted left by five. Subsequent calls do not cause this particular store to reread G2.

Much later, after additional block-oriented updates, G2 is explicitly cleared again. The relevant ordering is:

- Five calls run.
- A result-derived word field is set to zero.
- G2 is freshly read and saved.
- Five more calls run.
- A fresh read of **G3** selects the numeric base for a byte write at displacement 17, using the saved G2 value’s low byte.

Nine further calls precede another fresh G3 read. The byte at that newly read base plus 17 receives the low byte of the same saved G2 value shifted unsigned right by 22.

After five additional calls, a word is read at 64 times the saved second G3 value. That word is written to a derived field. G2 is then read again, and its value scaled by 33,554,432 is saved as a destination base. Five calls intervene before a word store at that saved base plus 20.

The first G2 capture, the post-clear capture, and the later scaled-destination read are separate events. A prior zero assignment establishes neither capture’s value.

### 8. G3 reads, G4 reads, and the extracted-offset word read

G3 has an earlier direct read during the selector-heavy region. Its value supplies a direct base for a zero byte store at displacement 17 and arguments to subsequent calls. A later byte load at twice that saved value plus 1 is a different memory read, not a reread of G3.

The two later G3 reads described above occur across dependency boundaries. The second saved value, rather than a third G3 read, controls the subsequent scale-64 word load. G3’s declared storage width is not supplied.

**G4** denotes the 32-bit shared word at numeric address 68. Three direct reads have distinct uses:

1. After reading the start word of a computed block and writing byte 8 at its displacement 17, the first G4 read supplies a call argument.
2. Five calls later, the block’s displacement-17 byte is written with 5. A second G4 read supplies an argument to the next call.
3. Much later, a third G4 read supplies a word store at eight times a newly returned value plus 20.

The first two reads are not a shared snapshot across the intervening calls.

For the third-read sequence, let **R** be the newly returned 32-bit value and **E** its bits 20 through 29 interpreted unsigned, ranging from 0 through 1,023. The G4 value is stored at 8R plus 20. After five calls, a **new computed word read at E plus 68** supplies a store at four times the latest result plus 20.

This computed read is not forwarding the third G4 value. Even when E is zero and the numeric address coincides with G4, it remains a later access after dependencies. When E is nonzero, its address differs and need not be word-aligned.

### 9. Blocks and the displacement-28 byte write

Later block-oriented accesses read words at displacements 0 and 4 and pass addresses at displacement 12 to dependencies. The word at displacement 0 can construct a selector-read address; the word at displacement 4 can supply a low-byte store, shifted argument, or right-shifted byte store. Saved words remain distinct from selectors reread after calls.

One five-call group returns **R**, from which **C = 4R** is formed. The low byte of C is written directly at C plus 28. A selector is then read at 8,388,608R plus 1, and zero is written at that selector plus 17. No dependency call separates the direct displacement-28 store and this selected clearing write.

Five subsequent calls precede another selector read at the same constructed selector address and another selected zero write. The second read is fresh.

### 10. Final shared update and repeating tail

Near the end, an unsigned result shifted right by 18 is assigned to **G5**. Its range is 0 through 16,383, so its later unsigned right shift by 19 is zero.

Further calls, selector rereads, and word stores follow. Another result is independently shifted right by 18; this does not establish a second G5 assignment.

Before the loop, a fresh selector byte is read at numeric address 1. A byte store at selector plus 17 receives the low byte of a saved result shifted left by two.

Each loop iteration has:

- Five ordered indirect calls.
- A fresh unsigned-byte read at address 1.
- A byte store at that selector plus 17.
- Five more ordered indirect calls.

The last result shifted left by two supplies the next iteration’s first argument. The first call also consumes the most recently retained selector shifted left by 18.

The first iteration’s store is the low byte of the initially saved shifted result, unsigned-shifted right by 22. The controlling saved quantity is then explicitly cleared, making every subsequent loop store zero. Selector addresses may still change every iteration. No conditional exit is represented.

## Side effects

Direct effects include ordered byte, halfword, and word writes; repeated clears of G1; two explicit zero assignments to G2; and the G5 assignment.

No persistent final shared state is guaranteed. Dependencies may modify globals or alias explicit destinations. There is no represented transaction, rollback, clean error return, or recovery path. A fault or nonreturning dependency can leave earlier effects in place.

No explicit allocation, release, retention, ownership transfer, or lifetime extension is established. Passing an address to a dependency establishes none of these behaviors.

Synchronization, interrupt exclusion, barriers, and device mappings are unknown. The ordering described here is the explicit represented access order, not a verified hardware bus trace.

## Dependencies

All unresolved indirect dependencies are designated **F-unknown**. Different occurrences are not asserted to identify the same function.

Established call-boundary information consists of relative ordering, displayed argument dependencies, consumed results, and additional register outputs. The following remain **documented_only**:

- Identities, exact signatures, and calling conventions.
- Register and global preservation.
- Memory footprint and ownership behavior.
- Return, fault, exception, and device behavior.

No consumed result is visibly checked for failure before use as data or an address.

## Acceptance examples

These are conditional static expectations, not executed tests.

- **Initial destinations:** With P = 0x1000, V = 0x1234, and incoming signed halfword 3, the first four stores are 0x1234 at 0x2000, 0x0060 at 0x1000, 0x1234 at 0x80000, and 0x0060 at 0x40000. T is zero.
- **Initial aliasing:** With P zero and writable address zero, all eighteen initial stores still occur. The last halfword written is zero.
- **Three G0 reads:** If the ordered reads yield 2, 3, and 5, the six zero-store destinations are 320, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576.
- **Saved G2 versus mutation:** If a G2 capture yields 3 and dependencies later change G2 to 9, the store based on that capture shifted left by five uses 96. A later fresh G2 read is not required to yield 3.
- **Direct paired writes:** If the second pair’s retained result is 0x23, both stored bytes are 0x18. The displacement-17 write precedes displacement 1 at the same saved base.
- **Displacement 28:** If R is 0x21, C is 0x84. The direct byte write stores 0x84 at 0xA0 before the adjacent selector-driven clearing operation.
- **Computed G4-region read:** If E is 4, the later word comes from numeric address 72, not from the earlier direct read at 68. If E is zero, acceptance still requires the later read at 68.
- **Loop transition:** If the initial saved loop quantity is 0xABCDEF00, the first loop store is 0xAF; subsequent loop stores are zero. Selector values 7 and 9 produce destinations 24 and 26.
- **Invalid destination:** An inaccessible returned address need not produce a clean failure return. Earlier effects may remain; later effects are not guaranteed.

## Uncertainties

The following are **documented_only**: application intent; fidelity of the represented function boundary; removed unreachable regions; executable target validity; dependency ABIs; exact signed arithmetic; shared-storage declarations and overlaps; endianness; alignment; permissions; concurrency; device effects; exception handling; and actual reachability of the final loop.

Repeated stores, zero-address accesses, extra execution inputs, and undeclared register outputs do not justify discarding represented operations or assuming a complete executable ABI.

## Evidence

**Established static evidence:** the supplied representation supports the interface, explicit access widths, ordered shared reads and saved-value uses, paired direct byte stores, displacement-28 write, separate G4 and extracted-offset reads, indirect-call boundaries, split results, zero-address sequence, and unconditional loop.

**Inferred interpretation:** 32-bit bit-vector arithmetic used for truncation, ranges, and numerical examples.

**Unknown:** application semantics, dependency preservation and ownership, executable validity, and runtime reachability.

No runtime tests have been performed. No external implementation or dependency inspection was available. The acceptance examples are conditional obligations, not observed executions.
