<!-- Trusted provenance: F-2ae3cdbdb295; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2ae3cdbdb295

## Purpose

F-2ae3cdbdb295 performs a long, ordered sequence of indirect calls and memory updates, then enters an unconditional perpetual loop. Its represented outcome is a sequence of observable effects, not a returned result.

**Established static evidence:** accesses include 8-bit, 16-bit, and 32-bit writes; address scaling; distinct reads of shared storage; apparent two-word dependency results; and a final loop without a represented exit.

**Inferred intent:** the repeated clearing and control-field updates suggest initialization followed by ongoing subsystem control. The subsystem and application-level purpose are not established. Storage names do not establish reset, exception, allocation, or device semantics.

This contract is conditional on execution reaching each operation, preceding dependencies returning, and the environment permitting the accesses. It does not certify that the supplied representation accurately recovers executable behavior.

## Interface

### Explicit arguments

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body use. |
| Second | 32-bit opaque value | No explicit body use. |
| Third | Pointer to 16-bit storage, also interpreted as a 32-bit numeric address | Supplies shifted call arguments, scaled destinations, and narrowed values. |
| Fourth | 16-bit opaque value | Supplies early halfword writes. |

The third argument is not treated as a bounded array. Its numeric address is multiplied by factors including 2, 64, and 128. A writable two-byte object alone does not satisfy the access requirements.

The fourth argument is a bit pattern; no signed range, enumeration, or validation is established. Although the first two arguments have no explicit consumers, incomplete dependency interfaces prevent a guarantee that execution is independent of their machine-level values.

### Additional entry state and preconditions

The representation also depends on:

- Incoming execution state used to calculate the first indirect target.
- An incoming byte used by three early stores.
- An incoming machine word used in a shifted call argument.
- Shared storage and arbitrary memory at computed addresses.
- Apparent primary and secondary dependency outputs.

Successful continuation requires valid indirect targets and accessible memory for every reached operation, including accesses at numeric addresses zero, one, and 68. No checks establish these conditions.

### Results and errors

No explicit return value or normal return is represented. Once the final loop is reached, execution remains there if all calls and accesses complete.

Faults, exceptions, and dependencies that do not return may interrupt progress. No returned error, rollback, or restoration mechanism is represented.

### Widths and arithmetic

Bytes are 8 bits, halfwords 16 bits, and working words and address expressions 32 bits. Some dependency results are represented as 64 bits and separated into low and high 32-bit portions.

Byte and halfword writes retain the low 8 and 16 bits respectively. Unsigned right shifts introduce zeros. Examples involving left shifts and products use a **conditional 32-bit bit-vector interpretation**, discarding bits beyond width 32 before narrowing.

Exact overflow behavior, signed-shift semantics, pointer conversions, alignment requirements, endianness, and atomicity remain **documented_only**. Address expressions must not be silently evaluated as unbounded integers.

## Behavior

### Ordering and shared-state model

The prefix is largely linear. No explicit validation, success, or returned-error branch appears.

Each dependency invocation is an observable boundary. Dependencies may change globals or referenced memory, invalidate addresses, or fail to return. Therefore, a later read is not interchangeable with an earlier capture, and a zero write does not establish the value of a read separated from it by dependency execution.

Repeated stores remain distinct effects, even when destinations and values coincide. The representation does not establish ordinary, side-effect-free memory.

For compound accesses, prerequisite reads precede their resulting write. Where operand evaluation order is not established, this contract does not impose a stronger machine-level ordering.

The following storage labels are descriptive, not semantic types:

- **G-seed:** shared storage used in an early clearing group.
- **G-reset:** shared storage repeatedly assigned zero.
- **G-selector:** storage labeled `Reset_1` in the supplied material.
- **G-aux:** shared storage with two represented zero assignments and several distinct reads.
- **G-service:** shared storage assigned a shifted result near the end.

G-selector and G-reset are distinct references in the representation. They must not be conflated. Conversely, annotations about overlapping shared symbols prevent a guarantee that these labels identify disjoint physical objects.

### Opening calls and byte writes

The opening phase contains numerous indirect calls. Most targets derive from execution-location-associated constants and fixed displacements; the first additionally depends on incoming execution state.

A recurring dependency relationship passes a 32-bit result shifted left by two to a later call. Calls with no explicit arguments do not establish absence of machine-level inputs.

Three early byte writes store the same incoming byte:

- The first destination is a dependency result shifted left by 23.
- The second and third destinations are their respective results shifted left by three.
- Following the first write, a call receives two zeros.
- Following each later write, a call receives two identical arguments formed by shifting the associated result left by 14.

No validation, ownership role, or semantic operation name is established for these calls.

### Third-argument halfword writes

Calls next receive shifted numeric forms of the third argument and the additional incoming word.

An uninterrupted group of 18 halfword writes then uses the third argument’s numeric address as its seed:

- The first writes the fourth argument at twice the seed.
- The second writes the low 16 bits of the seed shifted left by 15 at the seed itself.
- Eight pairs follow, each writing first at 128 times the seed, then at 64 times the seed.
- At the 128-times destination, the first four pairs write the fourth argument; the last four write zero.
- At the 64-times destination, the first pair writes the shift-by-15 value; the remaining seven write the low 16 bits of the seed shifted left by seven.

These are scaled addresses, not consecutive elements. Aliasing does not eliminate or reorder the writes.

### Three-read shared-seed clearing group

G-seed is read **three separate times**, before the first zero write in this group. Their roles differ:

| Read order | Use of that read |
|---|---|
| First | Captured seed for four later large-scale destinations. |
| Second | Captured destination equal to 32 times the value read. |
| Third | Destination equal to 64 times the value read, used by the first store. |

The halfword zero stores then occur in this order:

1. At 64 times the **third** reading.
2. At 32 times the **second** reading.
3. At 1,048,576 times the **first** reading.
4. At 524,288 times the **first** reading.
5. Again at 1,048,576 times the **first** reading.
6. Again at 524,288 times the **first** reading.

There is no represented dependency call between these three reads. Nevertheless, replacing them with one captured read is not justified: memory properties and external mutation are unresolved.

G-reset is then assigned zero and is cleared again at later call-sequence boundaries. Its exact access width and overlap layout are **documented_only**.

### Result-derived halfword phases

Later destinations derive from dependency results, including high portions of apparent 64-bit results. Access forms include halfword writes:

- At twice a derived seed and at the seed itself.
- At the seed plus the low 24 bits of that seed shifted right by 14.
- At 256 times a seed.
- At 256 times a seed plus another dependency result.

Values include zeros, narrowed shifts, retained halfwords, and dependency-derived values. These phases are not uniformly zero filling.

Several seeds are formed by shifting a 32-bit value left by 16. Under the conditional bit-vector interpretation, their low 16 bits are zero; some later narrowed values consequently become zero. This does not remove the access or establish its safety.

A later group explicitly reduces its address-producing values to zero and performs twelve distinct halfword zero writes at numeric address zero. No null guard is represented.

Further groups write halfwords at a dependency-produced address and twice that numeric address. Several such pairs repeat through apparent secondary outputs. Their validity and output-supply mechanism remain unresolved.

### Byte-selected updates and word fields

A common later pattern reads an unsigned byte, widens it, and adds 17 to obtain a destination. Such destinations range from numeric address 17 through 272. This is not a full-width pointer-table lookup.

Written bytes include narrowed shifted results, low bytes of word reads, zeros, and narrowed upper portions of captured words. Selector bytes are frequently reread after calls; recurring address expressions do not imply recurring selector values.

This pattern is distinct from **direct reads of G-selector**, whose source access width is not established here.

The routine also performs many word accesses at computed addresses plus 20, using scales including 4, 8, 16, and larger factors. Other represented offsets include byte offsets 1, 17, and 28, a word at offset 4, and dependency arguments advanced twelve bytes from computed bases. These accesses do not establish one common record layout.

Some direct byte updates write offset 17 and then offset 1 of the same computed base. Other sequences write a low-byte value, invoke dependencies, reread a selector byte, and write an upper-bit value through the newly selected destination.

### Distinct G-selector reads

Three direct reads of G-selector have materially different capture boundaries.

**First read:** an earlier prefix read is converted to a working unsigned value. It supplies the destination for a byte zero write at that value plus 17. The captured value survives intervening dependency execution and supplies later call arguments, including repeated unshifted arguments and a left shift by two. Subsequently, a byte is read at twice that captured value plus one; this is a separate memory read, not another direct G-selector read.

**Second read:** much later, after the second G-aux zero assignment and a subsequent G-aux capture, G-selector is read to obtain the destination for writing the **low byte of the captured G-aux value** at the reading plus 17. This destination does not come from an intervening byte dereference.

**Third read:** after intervening calls, G-selector is read afresh. Its value supplies the destination for the captured G-aux value’s unsigned right shift by 22, narrowed to a byte, again at the reading plus 17.

The third reading is also retained across further calls. It later determines a **word-read address equal to 64 times that captured reading**. The word obtained there is written at four times its own numeric value plus 20 and supplies later call arguments.

Thus, the low-byte update, upper-bit update, and later scaled word read are not all governed by one G-selector snapshot. No equality between the three direct readings is established.

### G-aux write/read sequence

G-aux has the following represented state dependencies, in order:

1. **Initial zero assignment.** Its assigned expression reduces to zero under the represented values.
2. **First later capture.** Following substantial dependency execution, G-aux is read. This captured value survives further calls and is eventually shifted left by five for a word write at a dependency-result-derived destination scaled by four, plus 20.
3. **Second zero assignment.** This occurs much later, after additional byte-update phases.
4. **Second later capture.** Calls and a separate word zero write intervene before G-aux is read again. This reading supplies the low-byte and upper-bit updates through the second and third G-selector readings described above. It also supplies call arguments, including a left shift by two and an unsigned right shift by six.
5. **Subsequent fresh read.** After the third G-selector reading, further calls, the scaled word read, and the first write of that word, G-aux is read afresh. This fresh reading is multiplied by 33,554,432 to capture a destination base. After more calls, the previously obtained word is written at that base plus 20.

Neither zero assignment establishes the values obtained by subsequent reads across unresolved calls. The final fresh reading determines a destination; it is not interchangeable with the earlier value used for byte updates.

### Separate reads involving address 68

Three word reads use **fixed numeric address 68**:

- A computed byte field at offset 17 is set to 8, then a word from address 68 is supplied to a call.
- After intervening dependency execution, that field is set to 5, and a **fresh** word from address 68 is supplied to another call.
- Much later, another fresh word from address 68 is written to eight times a dependency result plus 20.

No single captured word supplies all three uses.

A subsequent word-copy operation instead reads at **a computed address plus 68**. Its computed component is obtained by masking a retained 32-bit result to its low 30 bits and shifting right by 20; it ranges from 0 through 1,023. The resulting read address ranges from 68 through 1,091.

That read coincides numerically with address 68 only when its computed component is zero. It remains a distinct, later read, with dependency execution separating it from the preceding fixed-address read.

### Final shared write and perpetual loop

Near the end, an unsigned dependency result shifted right by 18 is assigned to G-service. Its represented value at assignment is between 0 and 16,383; subsequent calls need not preserve it.

Additional word writes and selector-based byte clears precede loop entry. The final selector source resolves to numeric address one. Before the loop, a dependency result shifted left by two supplies a narrowed byte write at the selector plus 17.

Each loop iteration:

- Uses a shifted dependency-derived word and the retained selector shifted left by 18 in an indirect call sequence.
- Reads the selector afresh from numeric address one.
- Writes the low byte of a retained word shifted right by 22 at the new selector plus 17.
- Executes further calls that supply the shifted word for the next iteration.
- Sets the retained word used by the right-shifted byte write to zero.

The first iteration’s right-shifted byte write may be nonzero. That particular write is zero from the second iteration onward under the represented assignments. Its destination can change every iteration.

There is no represented exit test, bound, normal return, or explicit suspension primitive.

## Side effects

Direct effects include indirect invocations, computed and fixed-address reads, shared-storage updates, repeated narrow writes, word writes, and potentially unbounded loop activity.

No purity, reentrancy, thread safety, atomicity, or idempotence is established. Repeated zero writes may remain observable when memory is device-defined or externally modified.

No allocation, release, or ownership transfer is identified. The third argument is not proven to identify owned memory. Passing a computed address to a dependency establishes neither borrowing nor transfer, retention, validity preservation, or release.

A fault or nonreturning dependency may occur after earlier effects have become observable. No rollback is represented.

## Dependencies

Only F-2ae3cdbdb295 has a supplied opaque function ID. The indirect dependencies have no resolved opaque IDs; this contract does not invent identities or equate targets merely because their calculations resemble one another.

Their established participation includes accepting zeros, shifted words, captured values, and computed addresses; producing apparent 32-bit or two-word results; and supplying apparent secondary outputs.

Their effects on globals, memory lifetime, ownership, exceptions, scheduling, and termination remain **documented_only**. Calls whose apparent results are unused must not be treated as effect-free.

## Acceptance examples

These are conditional static expectations, not executed tests. Numeric calculations assume the stated 32-bit bit-vector interpretation and successful accesses.

1. **Argument narrowing.** A third-argument numeric address of 1 produces 32,768 for the initial shift-by-15 halfword value. An address of 2 produces zero. Neither establishes valid memory.

2. **Fourth-argument propagation.** A fourth argument of 43,981 is written first at twice the argument-derived seed and at the first four 128-times destinations. The final four writes at that scale are zero.

3. **Three seed readings.** If G-seed returns 1, then 2, then 3, the six zero-write destinations are, in order: 192; 64; 1,048,576; 524,288; 1,048,576; 524,288. Using one snapshot for all six is unacceptable.

4. **Direct selector captures.** If the three direct G-selector readings are 3, 7, and 9, their associated byte destinations are 20, 24, and 26. The later scaled word read uses address 576, derived from the third reading, even if dependencies subsequently change G-selector.

5. **First G-aux capture.** If the first later G-aux read returns 3 despite its earlier zero assignment, the eventual left-shift-by-five word value is 96. It is not forced to zero.

6. **Second capture versus fresh read.** If the second G-aux capture is 12,583,077, its low-byte update writes 165 and its right-shift-by-22 update writes 3. If the subsequent fresh G-aux reading is 2, the separately captured word-store destination is 67,108,884. That destination does not derive from the byte-update capture.

7. **Independent address-68 reads.** If the three fixed-address reads return 11, 22, and 33, the two calls receive 11 and 22 respectively, and the later word write receives 33. If the following computed component is 5, its source is address 73, not fixed address 68.

8. **Byte selection.** A byte selector of 255 selects address 272; a later selector of zero selects address 17.

9. **Service boundary and loop.** A maximum unsigned 32-bit result produces 16,383 at the G-service assignment. If execution reaches the loop and continues, the retained-word-derived byte write is zero from iteration two onward, possibly at changing destinations.

10. **Faulting access.** A fault during a numeric-zero write has no represented returned-error or restoration path. Earlier effects remain potentially observable.

## Uncertainties

The following remain **documented_only**:

- Accuracy of represented function boundaries and control flow.
- Complete calling convention and additional entry-state requirements.
- Dependency identities, contracts, and actual return conventions.
- Reliability of apparent 64-bit results and secondary outputs.
- Exact shared-storage access widths and overlap layout, especially for G-reset, G-selector, G-aux, and G-service.
- Machine arithmetic, pointer-conversion, alignment, endianness, and atomicity rules.
- Whether addresses denote ordinary memory, device state, or inaccessible storage.
- Concurrent or external mutation and memory validity across dependencies.
- Ownership, retention, release, and exception behavior.
- Whether any concrete invocation reaches the final loop.

These unknowns do not justify adding guards, early returns, error codes, ownership rules, or assumptions that unusual accesses are harmless.

## Evidence

The contract derives solely from the supplied static representation. The prior draft and review comments are not independent behavioral authority.

The material explicitly represents three ordered G-seed reads; three distinct direct G-selector reads; two G-aux zero assignments with separate later captures and a fresh destination-producing read; three fixed-address-68 reads; and a later computed-address-plus-68 read. These boundaries support the corresponding conditional examples.

Warnings concerning removed unreachable regions and overlapping shared symbols limit confidence in recovery and layout. They do not establish omitted behavior or disjoint objects.

No runtime execution, dependency resolution, or tests have been performed. All acceptance examples are static consequences under their stated conditions, not observed results.
