<!-- Trusted provenance: F-bbbb4a246e9c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bbbb4a246e9c

## Purpose

F-bbbb4a246e9c performs an ordered sequence of indirect calls, computed-address memory accesses, global-state updates, and repeated narrow writes. Its represented control flow ends in an unconditional infinite loop. No normal completion or useful return value is established.

**Established static evidence:** Accesses include bytes, 16-bit halfwords, and 32-bit words. Addresses depend on explicit input, additional incoming machine state, repeated global reads, call results, and secondary return state.

**Inferred intent:** Repeated clearing and field updates may resemble initialization or device control. No application-level purpose, device identity, or record semantics is established.

**Contract boundary:** This specification describes the supplied static representation. Unknown call interfaces, incoming state, global declarations, and memory mappings prevent treating it as a safely callable ordinary application API.

## Interface

### Positional inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use shown |
| Second | 32-bit uninterpreted value | No explicit use shown |
| Third | Address represented as a pointer to a signed 16-bit element | Numeric address calculations and halfword writes |
| Fourth | 16-bit uninterpreted value | Repeated opening halfword writes |

The absence of explicit uses for the first two inputs does not prove their irrelevance to the actual machine interface.

Let \(P\) denote the third input’s numeric address and \(V\) the fourth input’s 16-bit value. Destinations such as \(2P\), \(64P\), and \(128P\) are multiplied absolute addresses, not ordinary element offsets. No extent, bounds, or null check is provided.

### Additional effective inputs

Execution also depends on:

- An incoming machine value shifted left four bits for the first call.
- An incoming signed 16-bit value shifted left five bits for early writes.
- Incoming control state determining the first indirect target.
- Global contents read at distinct points.
- Indirect-call results, sometimes represented as two 32-bit portions.
- Secondary return state used as addresses or later arguments.

Their initialization and actual calling convention are **documented_only**.

### Output, errors, and preconditions

No return value is declared. If execution reaches the terminal loop and its operations continue completing, execution does not return.

There is no explicit status result, error comparison, rollback, cancellation, or timeout. A dependency may trap, fail to return, or transfer control elsewhere; no handling is established.

Execution requires every accessed address to support the specified width and every indirect target to support the actual calling convention. This includes low addresses and explicit writes to address zero. Alignment, privilege, mapping, lifetime, and device-access requirements must already hold. The function does not visibly validate them.

## Behavior

### Width and ordering rules

Byte writes retain the low eight bits; halfword writes retain the low 16 bits. Explicit unsigned-byte reads produce values from 0 through 255. Word accesses are represented as 32 bits. Some call results are represented as 64 bits and separated into low and high 32-bit portions; that representation does not establish a dependency’s true prototype.

Unsigned right shifts introduce zeros. Address multiplication is numeric scaling, not implied allocation or array traversal.

Arithmetic examples below use a **conditional 32-bit wrapping interpretation**. Signed-overflow behavior, pointer conversion, and invalid-address effects are not established as executable-language semantics.

Repeated reads and writes are distinct events. Calls separate observable phases and may modify globals or memory. Accesses must not be coalesced merely because their expressions or supplied values repeat.

For clarity, four descriptive global labels are used:

- **Address-operand global:** explicitly read as a 32-bit address-calculation operand.
- **Reset-state global:** repeatedly assigned zero.
- **Auxiliary-state global:** assigned zero twice and read three times.
- **Direct-base global:** separately read three times and used directly as a byte-destination base.

These labels do not assert application semantics, disjoint storage, or widths absent from the supplied declarations.

### Opening calls and halfword writes

Four indirect calls precede the first explicit write. The first receives \(2P\) and the incoming machine value shifted left four bits. The third receives \(2P\) and the previously retained doubled address. The second and fourth have no explicit arguments shown.

Let \(S\) be the low halfword of the incoming signed-halfword value shifted left five bits, and \(T\) the low halfword of \(P\) shifted left seven bits.

The opening group contains 18 halfword writes, without intervening calls:

| Ordered portion | Destinations and supplied values |
|---|---|
| First two writes | \(2P \leftarrow V\), then \(P \leftarrow S\) |
| Next pair | \(128P \leftarrow V\), then \(64P \leftarrow S\) |
| Next three pairs | \(128P \leftarrow V\), then \(64P \leftarrow T\), repeated three times |
| Final four pairs | \(128P \leftarrow 0\), then \(64P \leftarrow T\), repeated four times |

No original halfword at \(P\) is explicitly read before replacement. Aliasing can make multiple calculated destinations coincide; the write order still applies.

### Three global reads before clearing

The address-operand global is read **three times before the first clearing write**:

1. The first read is retained for the final four destinations.
2. The second read determines the second destination.
3. The third read determines the first destination.

Calling the three observed 32-bit values \(A\), \(B\), and \(C\), respectively, the six halfword writes supply zero at:

\[
64C,\quad 32B,\quad 1{,}048{,}576A,\quad
524{,}288A,\quad 1{,}048{,}576A,\quad 524{,}288A.
\]

No intervening call is shown within these reads and writes. Nevertheless, one captured read cannot replace the three represented reads. Their equality is not established.

The reset-state global is then assigned zero.

### Zero-argument and result-derived phases

Subsequent call sequences include four-zero and two-zero argument lists, propagation of prior results, and a result shifted left eight bits. The reset-state global receives further zero assignments. Results are not compared with success or failure constants.

The following halfword-programming phase derives addresses repeatedly from high 32-bit portions of represented call results, commonly by shifting them left 16 bits. Destination forms include:

- Twice a derived address.
- The derived address itself.
- That address plus its masked low 24 bits shifted right 14.
- That address multiplied by 256.
- The 256-fold address plus a separately returned displacement.

Writes and intervening calls retain their order. A displacement is obtained through calls before its corresponding displaced write.

Supplied values include zero, retained earlier halfwords, narrowed shifted addresses, and a masked-address expression shifted toward bit 15. One displaced write uses the bit-derived expression; later analogous displaced writes explicitly supply zero.

Under the wrapping interpretation, a value formed by shifting a 32-bit operand left 16 bits has a zero low halfword. Further left shifts by eight or ten bits still yield a zero low halfword. This permits identifying the supplied halfword as zero, not omitting its write.

The phase ends with additional halfword writes through an address extracted from low address bits, repeated writes through the original derived address, and repeated zero writes at addresses scaled from its unsigned upper portion.

### Literal-zero and secondary-return destinations

A later sequence retains explicitly zero-valued operands while passing shifts and masks of them to dependencies. Its following group contains **12 halfword writes**, all supplying zero to numeric address zero under the represented arithmetic. No rejection or guard is shown.

After another reset-state zero assignment, calls yield a further address. Two halfword writes clear twice that address and then the address itself.

Four subsequent call-and-write groups use secondary return state as an address. The first three groups each perform two ordered zero-write pairs at twice the returned address and then the returned address. The fourth performs one pair.

The auxiliary-state global then receives its first zero assignment.

### Byte selection and computed word fields

The long byte-update phase alternates indirect-call sequences with narrow writes and computed 32-bit field updates.

A recurring selector operation reads an **unsigned byte** from a computed address and uses its value directly as a numeric destination base. The corresponding byte destination is the selector value plus 17, hence between addresses 17 and 272 inclusive.

Selectors are derived from varied expressions, including scaled call results, prior selector values, and calculated bases. Repeated selector expressions are reread after calls. A retained selector cannot replace a later read.

Supplied byte values include zero, narrowed shifted results, low bytes of related words, and portions of retained unsigned words shifted right 22 bits.

Computed word writes frequently use a scaled numeric value plus 20. The scales differ, including 4, 8, 16, and much larger factors; no uniform record layout is established. Values written include zero, captured selectors, scaled addresses, and shifted results.

Other visible access patterns include:

- Word reads at offsets zero and four from calculated bases.
- Passing a calculated base plus 12 to a dependency.
- Direct byte writes at offsets 17 and 1, in that order.
- A direct byte write at a calculated base plus 28.

These observations do not establish object identity, allocation extent, or ownership.

### Separate direct-base global reads

The direct-base global is not the recurring computed-address byte selector. Its declaration is absent, so its actual load width and source signedness remain **documented_only**. Its three separate reads and their uses are visible:

1. **During the long byte-update phase:** its value is converted to a represented unsigned 32-bit base, followed by a zero byte write at base plus 17. The captured base also supplies later call arguments. After intervening dependencies, a distinct unsigned-byte selector is read from twice that captured base plus one.
2. **After the second auxiliary-state read:** following another call sequence, the direct-base global is freshly read for a byte write at base plus 17. The supplied byte is the low byte of the retained auxiliary value.
3. **After further calls:** the direct-base global is read again, converted to a represented unsigned 32-bit base, and used for a byte write at base plus 17. This time the supplied byte is the retained auxiliary value shifted right 22 bits and narrowed. The captured base subsequently determines a word-read address scaled by 64.

The range 17–272 does **not** apply to these global-derived destinations. No equality among the three base values is established.

### Auxiliary-state assignment and reload sequence

The auxiliary-state global has this established access sequence:

1. **Initial zero assignment:** immediately after the secondary-return halfword groups.
2. **First read:** much later, after intervening dependencies, byte writes, and a computed word write. The read value is retained across further calls; its value shifted left five bits is then written to a call-result-derived word destination.
3. **Second zero assignment:** after additional byte-update sequences and dependencies.
4. **Second read:** after a five-call sequence and a computed zero word write at four times a call result plus 20. This read supplies the later global-based byte writes described above, as well as call arguments containing a left shift by two and an unsigned right shift by six. Its unsigned right shift by 22 supplies the later byte value.
5. **Third read:** after further calls, the third direct-base read, additional calls, a word read from 64 times the captured direct base, and a computed word write using that word. This fresh auxiliary value is multiplied by **33,554,432** to form a separately retained destination calculation. After another call sequence, the previously read word is written at that retained destination plus 20.

Neither zero assignment establishes subsequent read values. The three reads cannot be merged across dependencies or replaced by assumed zero.

The third read’s scaled destination is captured before its intervening calls; it is not obtained by reloading the auxiliary global afterward.

### Independent address-68 reads

Four relevant read events must remain separate:

1. A direct byte field at a retained calculated base plus 17 is set to **8**. A fresh read of the represented word at numeric address **68** supplies an argument to the next indirect call. Other arguments depend on a separately read and shifted word.
2. After that call sequence, the same direct byte field is set to **5**. Another fresh address-68 read supplies an argument to a different call. The earlier value is not reused.
3. Much later, after additional dependencies and writes, another fresh address-68 read supplies a computed **32-bit write** at eight times a newly obtained call result plus 20.
4. A subsequent read is from **68 plus a calculated displacement**, not necessarily address 68 itself. The displacement is the earlier result masked to its low 30 bits and then shifted right 20 bits. Its range is 0–1023. That read supplies a different computed 32-bit write at four times a later call result plus 20.

The first two reads are separated by dependencies and the field transition from 8 to 5. The later reads occur across still more dependency boundaries. No preservation of address-68 contents is assumed.

Even if the displacement is zero, the fourth read remains a new event. The displaced address need not be word-aligned.

### Final global update and terminal loop

A further global receives an unsigned 32-bit call result shifted right 18 bits. The captured shifted value is at most 16,383. Passing that captured value shifted right another 19 bits therefore supplies zero; this conclusion does not require reloading the global.

Later word updates propagate captured selectors, zero, and scaled call results through computed destinations.

Immediately before the loop, a fresh call result is shifted left two bits. An unsigned selector byte is read from numeric address **1**, and the low byte of the shifted result is written at selector plus 17.

Each completed loop iteration has:

- Five indirect calls. The first receives the current shifted result and the retained selector shifted left 18 bits.
- A fresh unsigned-byte read from address 1.
- A byte write at that new selector plus 17.
- Five more indirect calls, with the first receiving the fifth call’s result shifted left two bits.
- Capture of the tenth call’s result shifted left two bits for the next iteration.

The first iteration’s middle byte write uses bits 22–29 of the initially captured shifted value. At iteration end, that write’s retained value source is set to zero. Every later completed iteration therefore supplies zero at this write, although its selector is freshly read.

There is no visible loop exit.

## Side effects

Explicit effects consist of indirect calls, byte/halfword/word writes, and repeated global accesses. No direct file, network, console, allocation, or release interface is identified.

The operation is non-transactional. An executed prefix may remain observable if a later access faults or a dependency does not return. No rollback or final-state guarantee is established.

Unknown calls and computed writes may alter or alias globals, selectors, and prior destinations. Repeated stores matter independently of eventual contents.

No synchronization, memory barrier, locking, or interrupt exclusion is established. Thread safety and reentrancy are **documented_only**.

No ownership transfer is established. Passing an address to a dependency does not prove borrowing, retention, consumption, allocation, or release.

## Dependencies

The only established opaque function identity is **F-bbbb4a246e9c**. No separate opaque identities are supplied for outgoing indirect targets.

All outgoing calls therefore remain unresolved indirect dependencies. Similar target calculations do not establish identical identities or semantics.

Their prototypes, side effects, error mechanisms, memory ownership rules, global preservation, secondary return behavior, and normal return are **documented_only**. A result used as an address is not thereby proven valid.

## Acceptance examples

These are conditional examples, not executed tests.

1. **Opening addressing:** If \(P=256\), opening destinations include 512, 256, 32,768, and 16,384. The supplied value \(T\) is 32,768. Adjacent-array-element interpretation is incorrect.

2. **Repeated writes:** If opening destinations are writable device registers, matching only final register contents is insufficient. All 18 ordered halfword writes remain required.

3. **Three clearing reads:** If the address-operand reads produce 1, 2, and 3, the six zero-write destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

4. **Zero input:** If \(P=0\) and the opening calls return, opening writes target address zero. No explicit early rejection is established.

5. **Selector versus global base:** A computed unsigned-byte selector of 255 selects address 272. If a direct-base global read instead converts to 4096, its corresponding destination is 4113; the byte-selector range does not constrain it.

6. **Independent auxiliary reads:** If the auxiliary reads yield 3, 64, and 2 despite preceding zero assignments, the first retained shifted value is 96. The second read supplies byte values 64 and 0 at its specified later writes. The third retains destination base 67,108,864 before intervening calls.

7. **Address-68 mutation:** If the first two address-68 reads produce different words, the respective calls receive those different words. Reusing the first read after the field changes to 5 is incorrect.

8. **Displaced word read:** If the masked result yields displacement 3, the later source word is read at address 71. The environment must define that access; alignment rejection or correction is not shown.

9. **Loop transition:** If the initial shifted value is 0x00400000, the first loop-middle write supplies byte 1. Later completed iterations supply zero there, using fresh address-1 selectors.

10. **Dependency interruption:** If a dependency never returns, subsequent writes are not required to occur. Earlier writes have no established rollback.

## Uncertainties

The following remain **documented_only**:

- Actual machine entry convention and complete input set.
- Application-level purpose.
- Indirect-target identities, interfaces, side effects, and errors.
- Global declarations and widths where not fixed by explicit access.
- Global overlap and aliasing with computed destinations.
- Endianness, unaligned-access behavior, and invalid-address effects.
- Address validity, ownership, and lifetime.
- Overflow and signed-shift behavior beyond the conditional arithmetic model.
- Whether represented low addresses denote accessible memory, devices, or inaccessible space.
- Accuracy of recovered control flow relative to executable behavior.

The terminal infinite loop is explicit in the representation. Reachability in a real environment is unresolved.

## Evidence

This contract uses only the supplied static representation. Prior prose and reviewer feedback are not independent behavioral evidence.

Established evidence includes the ordered opening writes, three address-operand reads, separate direct-base reads, both auxiliary zero assignments and all three reloads, independent address-68 reads, explicit access widths, result-derived addressing, zero-address writes, and unconditional terminal loop.

The supplied warnings report removed unreachable blocks, overlapping global symbols, and a restart to delay dead-code elimination. They do **not** establish interrupted analysis or incomplete termination of analysis.

Initialization or device-control intent remains inference. No runtime tests, execution traces, dependency inspection, or independent implementation verification have been performed.
