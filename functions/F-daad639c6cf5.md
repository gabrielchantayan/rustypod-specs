<!-- Trusted provenance: F-daad639c6cf5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-daad639c6cf5

## Purpose

F-daad639c6cf5 performs an ordered sequence of indirect calls, shared-state accesses, and narrow memory writes, then enters an unconditional repeating region. No normal return is represented.

The application-level purpose is **documented_only**. Repeated clearing and scaled-address writes could suggest initialization or control-state manipulation, but do not establish a device, protocol, object model, or reset operation. Shared-symbol names do not establish their operational meaning.

This contract distinguishes:

- **Established static evidence:** explicitly represented accesses, calculations, call boundaries, and control flow.
- **Inferred intent:** possible explanations that are not behavioral requirements.
- **documented_only:** unresolved behavior requiring additional entry-convention, dependency, memory-layout, or machine-level evidence.

Every operation is conditional on control reaching it. A preceding call may not return; an earlier access may prevent further execution. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | No explicit use in the supplied body. |
| Third | Pointer represented through 32-bit numeric conversions | Direct and scaled store destinations, call arguments, and narrowed values. |
| Fourth | 16 bits | Early halfword-store values. |

Let **P** denote the third input’s numeric address and **V** the fourth input’s 16-bit pattern. These are specification notation.

The third input’s pointer designation does not establish an array or allocation contract. Multiplying P by 64 or 128 scales the numeric address; it does not mean adding an element offset.

### Additional entry state

Execution also consumes state outside those four inputs:

- An incoming control address used to construct the first indirect-call target.
- An incoming 32-bit quantity shifted left by four for that call.
- An incoming signed 16-bit quantity shifted left by five for early halfword stores.
- Secondary dependency-result state subsequently interpreted as addresses or arithmetic operands.

The four explicit inputs therefore do not constitute a complete invocation contract. The actual entry convention is **documented_only**.

### Outputs and preconditions

No explicit result value is represented. Outputs are memory accesses, indirect-call interactions, shared-state changes, and any effects of dependencies.

Successful progress requires executable call targets and accessible, appropriately aligned sources and destinations for all reached accesses. These include numeric addresses zero, one, and 68, as well as heavily scaled addresses. No represented validation establishes their validity.

No allocation extent, ownership transfer, pointer lifetime, or dependency-preservation guarantee is established.

## Behavior

### Widths, arithmetic, and ordering

Explicit accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented as 64-bit containers from which lower and upper 32-bit portions are extracted. This representation does not establish a language-level 64-bit return convention.

Narrow stores retain the low-order bits appropriate to their width. Explicit byte selector loads are zero-extended before address calculation. A selector plus 17 therefore lies between numeric addresses 17 and 272.

Address multiplication, byte displacement, and word indexing remain distinct. A 32-bit word at index three is 12 bytes from its base; a slot at base plus 20 has a 20-byte displacement.

Signed 32-bit shifts and multiplications occur extensively. Overflow, shifts of negative signed values, and out-of-range pointer conversions are **documented_only** at machine level. Universal modulo-\(2^{32}\) semantics must not be assumed. Explicit unsigned masks and logical right shifts support their stated bit-pattern results.

Distinct represented reads and writes must remain distinct in the behavioral trace. This does not independently establish volatile qualification, atomicity, bus transactions, or concurrent-access semantics. When a single expression contains multiple source reads, their internal evaluation order is not established unless separately represented.

### Entry calls and initial halfword traffic

Four indirect calls precede the first explicit store. The first receives twice P and the additional incoming 32-bit quantity shifted left by four. The third receives twice P in both represented argument positions. The second and fourth have no explicit arguments.

The initial halfword stores occur in this order:

| Destination sequence | Values |
|---|---|
| Twice P, then P | V, then the incoming signed halfword shifted left by five and narrowed |
| 128 times P, then 64 times P | V, then the same shifted incoming halfword |
| Three further pairs at 128 times P, then 64 times P | V, then P shifted left by seven and narrowed |
| Four further pairs at 128 times P, then 64 times P | Zero, then that same narrowed P-derived value |

Thus, the destination at 128 times P receives V four times followed by zero four times. Repeated accesses cannot be replaced merely by their final contents: destinations may alias or have access-dependent behavior.

### Three shared reads before six zero stores

The next region contains **three separate reads** of the shared quantity identified as `iRam0881b084`. Their roles and order are:

1. The first read captures the basis retained for four large-scale destinations.
2. The second read calculates the destination at 32 times its observed value.
3. The third read calculates the destination at 64 times its observed value.

Six 16-bit zero stores then occur:

1. At 64 times the third observation.
2. At 32 times the second observation.
3. At 1,048,576 times the first observation.
4. At 524,288 times the first observation.
5. Again at 1,048,576 times the first observation.
6. Again at 524,288 times the first observation.

There are no intervening indirect calls within this read-and-store sequence. Nevertheless, stability is not established, and the three observations are not interchangeable. The first observation is retained rather than refreshed for the four large-scale stores.

### Shared clears and result-derived halfword regions

Five explicit assignments of zero to `_Reset` occur, in the following progression:

| Clear | Position in the represented flow |
|---|---|
| First | Immediately after the six shared-basis zero halfword stores |
| Second | After the first four following indirect calls |
| Third | After the next eight indirect calls, before the long paired-result and halfword-write region |
| Fourth | After that region’s reduced-address writes and final four scaled halfword clears |
| Fifth | After the twelve explicitly zero-address halfword stores, before further result-pointer clearing |

The body contains no explicit named read of `_Reset`. Its width, overlap with other symbols, and any indirect observations or modifications are **documented_only**. These are five distinct assignments, not evidence that the location remains zero between them.

The intervening dependency chains pass zeros, returned 32-bit values, shifted results, and lower/upper result portions onward. Represented shifts include counts 2, 8, 16, 18, 19, 21, 25, and 28.

The substantial result-derived halfword region repeatedly forms bases from upper 32-bit result portions, often shifted left by 16. Its observable access patterns include:

- Halfword stores at twice a base.
- Stores at the base plus an adjustment formed by retaining its low 24 bits and shifting right by 14.
- Stores at the base itself.
- A call-result-derived destination plus 256 times a saved base.
- A separate destination at 256 times that base.

Values include zero, saved halfwords, narrowed shifted bases, and a value formed by retaining 30 bits, shifting right by 20, then left by 15 and narrowing. The adjusted offset is between zero and 1023.

These phases are not identical. For example, the first such base receives a zero at twice the base, a zero at the adjusted address, another write at twice the base using its narrowed left-shift-by-two value, and a narrowed left-shift-by-eight value at the base.

Under ordinary 32-bit bit-pattern interpretation, shifting a base left by 16 clears its low 16 bits. Some subsequent halfword values consequently become zero. That observation does not remove the corresponding accesses.

Later writes use both an unreduced base and an address obtained by retaining its low 24 bits and shifting right by eight. Additional scaled destinations are cleared before the fourth `_Reset` assignment.

### Explicit zero-address and result-pointer clearing

One region explicitly sets the address-forming quantities to zero and performs twelve represented 16-bit zero stores at numeric address zero. No null-address guard intervenes. An environment rejecting the first access need not reach the remaining eleven stores or any later phase.

After the fifth `_Reset` assignment and a call chain, a returned pointer supplies two halfword destinations: twice its numeric address, then the pointer itself. Both receive zero.

Four subsequent dependency groups use secondary result state as halfword pointers. The first three groups each perform two ordered pairs of zero stores, with twice the numeric address preceding the address itself. The fourth group performs one such pair.

### Byte selectors, word slots, and `_NotUsed`

After those pointer-clearing groups, `_NotUsed` receives its **first explicit zero assignment**. The represented expression evaluates to zero because its input quantity has already been set to zero.

A long byte-selected region follows. It combines explicit byte loads, stores at selector plus 17, narrowed 32-bit source values, dependency calls, and later selector loads followed by clears. Selector sources use calculated scales including two, four, 1024, and 2048. Some source positions advance by eight bytes, but no uniform table layout is established.

Separate 32-bit stores occur at calculated bases plus 20, with address scales including four, eight, sixteen, and larger powers of two. Their values include zero, saved arithmetic results, and dependency-derived quantities.

Within the later word-slot region, `_NotUsed` is **read and captured once**. After intervening calls, that captured value shifted left by five supplies a 32-bit store at a result-derived destination plus 20. The function does not refresh `_NotUsed` for this store.

Much later, following additional byte-selected and record-like operations, `_NotUsed` receives its **second explicit zero assignment**. Its subsequent named-access sequence is:

1. Several calls execute and a result-derived word slot is cleared.
2. `_NotUsed` is read into a saved 32-bit quantity.
3. Further calls execute.
4. The saved quantity supplies byte writes and shifted call arguments across additional calls.
5. After further operations described below, `_NotUsed` is read again, separately.
6. This last observation is multiplied by 33,554,432 to calculate a destination basis; following calls, a 32-bit value is stored at that basis plus 20.

The first captured read, the post-second-clear read, and the final scaled-address read are three distinct snapshots. Neither zero assignment establishes the values of subsequent reads.

### Three `Reset_1` observations

`Reset_1` is read at three distinct points:

1. **Earlier byte-selected region:** its observed value is captured, and a byte is cleared at that value plus 17. The saved observation also supplies later call arguments and the basis for a separate byte-selector load at twice the observation plus one.
2. **After the second `_NotUsed` clear and its following captured read:** a fresh `Reset_1` observation supplies a destination at observation plus 17. The low byte of the saved `_NotUsed` quantity is written there.
3. **After intervening dependency calls:** another fresh `Reset_1` observation is captured. At this observation plus 17, the function stores the low byte of the saved `_NotUsed` quantity logically shifted right by 22.

The third observation remains live across another group of calls. It then calculates a **32-bit source address at 64 times that captured value**. The word loaded there supplies a later word-slot value and related arguments.

This source address is not calculated from a fourth `Reset_1` read. Conversely, the second and third observations must not be merged. The declaration needed to establish `Reset_1`’s actual access width and extension rules is unavailable; unlike explicit byte-selector loads, these named reads must not automatically be classified as bytes.

### Local layouts and numeric address 68

Limited layout relationships are visible, without establishing complete structures:

| Relationship | Established access |
|---|---|
| Base and base plus 4 | Separate 32-bit source words |
| Base plus 12 | Address passed to dependencies |
| Base plus 17, then base plus 1 | Ordered byte writes carrying the same saved value |
| Calculated base plus 20 | 32-bit slot |
| Calculated base plus 28 | Byte destination |

Two regions perform the byte-write order “plus 17, then plus one.”

Another region writes eight at a saved base plus 17, executes calls, then writes five at the same destination. The intermediate eight is observable in the represented trace.

There are **three separate direct 32-bit reads at numeric address 68**:

1. After the byte value eight is written, the first read supplies an indirect-call argument alongside a saved shifted word.
2. After intervening calls and the byte value five write, the second read supplies another call argument.
3. Much later, after the final named-global sequence and additional calls, the third read supplies a 32-bit store at eight times a dependency-derived quantity plus 20.

After that third read, the function retains the low 30 bits of the relevant dependency-derived quantity and shifts right by 20, producing a displacement between zero and 1023. Following more calls, a **separate 32-bit load at displacement plus 68** supplies another word-slot store.

That calculated-address load is distinct from all three direct reads, even when its displacement is zero. No evidence permits substituting one observation for another.

### Final shared write and terminal repetition

A later dependency result is logically shifted right by 18. The resulting value, between zero and 16,383, is assigned to `_SupervisorCall` and passed to subsequent calls. The name does not prove a supervisor-service operation.

Additional byte clears reload selectors from numeric address one. Further result-derived word-slot stores precede the terminal region.

Immediately before repetition, a dependency-derived 32-bit quantity shifted left by two is saved. A selector is loaded from address one, and its value plus 17 receives the saved quantity’s low byte.

The unconditional loop then:

- Executes a group of indirect calls.
- Reloads the selector from address one.
- Stores the low byte of the saved quantity logically shifted right by 22 at selector plus 17.
- Executes another call group and updates a separate argument for the next iteration.
- Replaces the quantity supplying that right-shifted store with zero.

Thus the first loop store uses the saved initial quantity; subsequent loop stores use zero. Destinations still depend on fresh selector observations. No exit condition or normal return is represented.

## Side effects

Established direct effects are ordered memory reads and writes, five `_Reset` clears, two `_NotUsed` zero assignments and three later named reads, three `Reset_1` observations, one `_SupervisorCall` assignment, indirect calls, and unbounded repetition if execution continues successfully.

The distinct reads do not imply stability, volatility, atomicity, or freedom from aliasing. Named globals may overlap narrower accesses. Dependencies may modify memory or shared state.

No direct allocation or deallocation primitive is identified. Dependencies may nevertheless allocate, release, retain, or otherwise affect ownership; their contracts are unknown.

There is no represented error return, validation branch, bounds check, exception handler, rollback, or recovery path. Earlier effects are not undone by later failure. Fault handling and dependency nonreturn behavior are **documented_only**.

## Dependencies

F-daad639c6cf5 is the only function with an established opaque ID in the supplied dependency map. No opaque IDs identify its indirect callees. Their identities therefore remain **documented_only**; assigning invented IDs would imply unsupported resolution.

Observable distinctions include call occurrence, order, represented arguments, extracted result portions, and subsequent uses. Different calculated targets are not proven to identify different functions.

Unresolved dependency contracts include argument and return conventions, secondary result state, memory effects, global preservation, ownership, pointer retention, executable-target validity, and whether each call returns. A call with no explicit arguments is not established to be harmless.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Initial repeated writes.** If execution reaches the entire initial sequence, 128 times P receives V four times, then zero four times. A single final zero store is not equivalent.

2. **Three shared observations.** If the first three shared-basis reads yield 1, 2, and 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order, assuming valid arithmetic and accesses.

3. **Five clears.** If execution reaches all five `_Reset` assignments, all five remain distinct. A dependency modification between them is not contradicted by the contract.

4. **Saved `_NotUsed` value.** If its first captured read yields three and dependencies later change the global, the subsequent captured-value word store still uses 96, subject to the stated arithmetic conditions.

5. **Separate later `_NotUsed` reads.** If the read after its second clear yields seven, later changing the global to one does not change the saved byte value seven. The final separate read may nevertheless observe one and calculate a destination basis of 33,554,432.

6. **Captured final `Reset_1`.** If its third read yields four, then calls change the global to nine, the subsequent 32-bit source load still uses address 256, not 576.

7. **Independent address-68 observations.** If the three direct reads observe 10, 20, and 30, the two call arguments and later word store use their respective observations. A later calculated-address load remains another read, even at zero displacement.

8. **Selector range.** An explicit byte selector of 255 produces destination address 272. It is not a full-width object pointer.

9. **Low-address failure.** If address zero rejects halfword stores, the explicit twelve-store region may stop on its first access; later effects are conditional on successful progress.

10. **Terminal transition.** With continuing successful calls and accesses, the first loop byte uses the saved initial quantity shifted right by 22 and narrowed. Later loop bytes are zero, with freshly selected destinations. The loop does not return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended memory map.
- Complete entry convention and validity of the represented function boundary.
- Machine-level signed arithmetic, overflow, pointer conversions, alignment, and endianness.
- Actual widths and overlap relationships of named shared symbols lacking declarations.
- Volatile, atomic, concurrent, or access-triggered behavior.
- Indirect dependency identities, preservation, ownership, and termination.
- Validity of low and calculated addresses.
- Completeness of represented control flow and effects of regions reported as unreachable.

Initialization or device-control interpretations remain inferred intent only.

## Evidence

This contract is based solely on static inspection of the supplied representation. No tools, implementation access, runtime execution, or tests were used.

The established distinctions include the three early shared-basis reads, six resulting store destinations, five `_Reset` assignments, complete named `_NotUsed` sequence, three `Reset_1` snapshots and final captured reuse, three direct address-68 reads, and later calculated-address load.

Annotations concerning unreachable regions and overlapping shared symbols limit confidence in completeness and layout. They do not independently establish runtime behavior or global preservation. No snapshot hash is asserted.
