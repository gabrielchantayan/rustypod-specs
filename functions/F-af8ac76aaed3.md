<!-- Trusted provenance: F-af8ac76aaed3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-af8ac76aaed3

## Purpose

F-af8ac76aaed3 executes a long ordered sequence of indirect calls and mixed-width memory accesses, followed by an unconditional repeating call-and-write cycle. The supplied representation contains no normal return.

An application-level purpose is not established. Initialization, dispatch, or device control are possible interpretations, not contractual meanings. Global labels do not establish hardware operations or operating-system services.

This contract distinguishes:

- **Established static evidence:** accesses, calculations, and control flow explicitly represented in the supplied material.
- **Inferred intent:** possible interpretations that are unnecessary to specify those effects.
- **documented_only:** behavior requiring unavailable ABI, dependency, memory-map, or executable-control-flow information.

All behavior is conditional on execution reaching the operation concerned. No runtime tests have been performed.

## Interface

### Explicit arguments

| Position | Represented width | Established use |
|---|---|---|
| First | 32 bits | No explicit consumption in the represented body |
| Second | 32 bits | No explicit consumption in the represented body |
| Third | Address represented as a pointer to signed 16-bit storage | Direct halfword destination and numeric address-generation operand |
| Fourth | 16 bits | Data for repeated initial halfword stores |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern.

P is not treated as a bounded array base. Multiplications such as 2P, 64P, and 128P generate numeric addresses; they are not element offsets. There is no represented capacity, ownership flag, validation mode, null check, or bounds check.

### Additional entry state

The explicit arguments are insufficient to describe the function’s complete inputs:

- An inherited control-link value contributes to the first indirect call target.
- An inherited 32-bit value supplies a call argument shifted left by four.
- An inherited signed 16-bit value, denoted **H**, supplies initial store data shifted left by five.
- Globals, dependency results, and additional register outputs supply later data and addresses.

The origin and calling-convention meaning of inherited state and additional outputs are **documented_only**.

### Outputs, errors, and preconditions

No explicit return value or normal completion is represented. Calls may not return; accesses may fail. No explicit error result, recovery path, or rollback is visible.

Reaching an operation successfully requires an executable call target or accessible memory of the represented width, with whatever alignment and permissions the environment requires. These are access preconditions, not checks performed by the function.

Numeric zero is not rejected. Some later accesses target low numeric addresses independently of P.

## Behavior

### Widths, notation, and observable order

The representation uses 8-, 16-, and 32-bit memory operations, 32-bit address-generation quantities, and some dependency results represented as 64 bits. Splitting a 64-bit result selects its low and high 32-bit portions; it does not establish an in-memory layout.

A narrowed store uses the low bits appropriate to its width. Unsigned right shifts have the displayed logical interpretation. Signed left-shift overflow and exact address-wrap semantics remain **documented_only**. Calculations must not silently become unbounded arithmetic. Arithmetic simplifications below involving overflowing shifts are conditional on a 32-bit bit-vector interpretation.

Byte order is unknown. Adjacent words and explicit offsets establish access locations, not complete object layouts.

Repeated stores, repeated reads, and intervening calls are distinct events. They must not be merged merely because their expressions or final memory contents match. Aliasing, overlapping globals, externally changing memory, and dependency side effects can make their order observable. This describes represented order, not a verified concurrency or memory-barrier guarantee.

For clarity, this contract assigns neutral descriptive labels to global storage roles:

- **Clearing source:** the represented 32-bit global read before the early six-store clearing group.
- **Boundary global:** the separate global repeatedly assigned zero around earlier call phases.
- **Snapshot global:** the global assigned zero before the long byte/word phase, read three times later, and explicitly assigned zero a second time.
- **Byte-base global:** the global evaluated three times as a direct byte-store base.
- **Result global:** the later destination of an unsigned result shifted right by eighteen.

These labels do not assert separate physical objects or application meanings.

### Initial calls and argument-derived halfword stores

Four indirect calls precede the first direct store:

- The first receives 2P and the inherited 32-bit value shifted left by four.
- The second has no represented explicit arguments.
- The third receives 2P twice.
- The fourth has no represented explicit arguments.

Unused visible results do not imply side-effect-free calls.

After these calls return, the direct halfword stores occur in this order:

1. V at 2P.
2. The low 16 bits of H shifted left by five at P.
3. V at 128P, followed by the narrowed shifted-H value at 64P.
4. Three pairs: V at 128P, then the low 16 bits of P shifted left by seven at 64P.
5. Four pairs: zero at 128P, then that same narrowed shifted-P value at 64P.

These are separate writes even when destinations coincide.

### Clearing-source reads and six halfword clears

The clearing source is evaluated **three times before the six stores**, not once:

| Read order | Retained use |
|---|---|
| First | Supplies all four final destinations |
| Second | Supplies the second destination |
| Third | Supplies the first destination |

If those reads yield **A**, **B**, and **C**, respectively, the six halfword-zero destinations, in store order, are:

**64C, 32B, 1,048,576A, 524,288A, 1,048,576A, 524,288A.**

No indirect call is represented between these three reads or within this six-store group. Nevertheless, they remain three memory evaluations. No atomic-snapshot or stable-memory guarantee is supplied.

The boundary global is then assigned zero. Subsequent call groups include zero-valued argument tuples, a returned 32-bit quantity passed both directly and shifted left by eight, and forwarding of later results into further calls. Additional zero assignments to the boundary global occur at later phase boundaries. Their effects cannot be assumed to persist through dependencies.

### Dependency-derived halfword phases

The middle halfword phases alternate indirect calls with stores through generated addresses. Some address components come from the high 32 bits of represented 64-bit results; low portions are independently forwarded to calls.

Recurring destinations include:

- Twice a generated address.
- A generated address plus its low 24 bits shifted right by fourteen.
- The generated address itself.
- The generated address multiplied by 256.
- A returned displacement plus that multiplied address.

The low-24-bit mask is significant. Replacing it with a shift of the complete address changes the calculation.

Store data includes zero, narrowed shifted addresses, retained halfword values, and narrowed dependency results. Some retained halfwords cross call boundaries and are used in a later address group; they are not fresh loads.

Several generated bases are 32-bit quantities shifted left by sixteen. Under the bit-vector interpretation, their low sixteen bits are zero, as are the low sixteen bits of further left shifts by eight or ten. Corresponding narrowed halfwords therefore become zero. This does not make every store in these phases zero, nor does it establish valid destinations.

The phase includes repeated pairs of scaled-address clears, another boundary-global zero assignment, and call arguments that simplify to zero. A later group explicitly represents **twelve halfword-zero stores at numeric address zero**. No guard suppresses them.

### Result-addressed clearing

After another boundary-global zero assignment, a call chain supplies an address for two halfword-zero stores: first at twice the address, then at the address.

Four further groups use addresses represented as additional register outputs. Each writes zero at twice its supplied address and then at that address. The first three repeat this pair; the fourth performs one pair.

These additional outputs must not be replaced by assumed null addresses or conventional return values. Their ABI interpretation is unresolved.

### Byte-selected and word-field operations

Before the long byte/word phase, the snapshot global receives an expression that is zero under the displayed zero-valued arithmetic. Calls then lead to a 32-bit zero store at a generated base plus 20.

A recurring byte-selection operation reads an unsigned byte at a generated location and uses its numeric value, plus 17, as the destination of a byte store. A selector of 255 therefore selects numeric address 272. This is not a full-width pointer load.

The phase interleaves such accesses with:

- Word loads at generated bases plus 4.
- Word stores at generated bases plus 20.
- Selector reads at generated bases plus 1.
- Byte writes carrying low word bytes, zero, or higher-bit extractions.
- Call arguments derived from retained values, current selectors, and new dependency outputs.

Generated sources sometimes advance by eight, sometimes scale by two or four, and sometimes change to fresh dependency outputs. Similar shapes do not establish an array iteration.

A selector source may be evaluated again after calls. A later clearing write need not target the destination of an earlier nonzero write.

Other represented layouts include paired byte writes at offsets 17 and 1, and a direct byte at a generated base plus 28. One retained base receives byte value 8 at offset 17 and, after calls, byte value 5 at that same offset.

Word-oriented groups access adjacent 32-bit units at offsets 0 and 4 and pass a location twelve bytes beyond their base to dependencies. In one such group, the first word is retained for address generation while the second word is loaded later as byte-store data. In another, both word values are captured before subsequent calls. These accesses do not establish ownership or a larger record schema.

### Snapshot-global evaluations

The snapshot global has **three distinct subsequent reads**. Their lifetimes and placement are contractual.

**First snapshot.** After a generated word store carrying a masked-and-shifted value, the snapshot global is read once and cached. Several indirect calls intervene before this cached value, shifted left by five, supplies a later 32-bit store at another generated base plus 20. That store does not reread the global.

**Second explicit zero assignment and second snapshot.** Much later, following additional byte/word activity, the snapshot global is explicitly assigned zero again. A call chain follows, then a generated word-zero store. Only after that store is the global read for the second snapshot.

The second snapshot remains cached across subsequent calls. It supplies:

- Its low byte to a direct byte-base-global-addressed store.
- Call arguments formed by shifting left by two and right by six.
- Its value shifted right by twenty-two, narrowed to a byte, for a later direct byte-base-global-addressed store.

The second snapshot is not automatically zero: calls and the intervening word store occur before its read. A dependency changing the global after the read does not change the already captured value.

**Third snapshot.** After the third byte-base-global evaluation and later calls, a word is loaded through an address derived from that retained byte base and is written to a generated word field. The snapshot global is then freshly read and multiplied by **33,554,432**.

That product is retained across another call chain and supplies the base for a later word store at offset 20. The store data is the previously loaded word. This destination uses the third snapshot, not either earlier snapshot, and is not recomputed from the global after the intervening calls.

### Byte-base-global evaluations

The byte-base global is evaluated at **three distinct points**, with indirect calls between them:

1. **First evaluation:** late in the long byte-selection phase, its value directly supplies the base for a byte-zero store at offset 17. The captured value also contributes to subsequent call arguments and a later selector-source calculation.
2. **Second evaluation:** after the snapshot global’s second read and another call chain, the byte-base global is freshly evaluated. A byte store at this base plus 17 receives the low byte of the cached second snapshot.
3. **Third evaluation:** after further calls, the byte-base global is freshly evaluated again. A byte store at this base plus 17 receives the narrowed second snapshot shifted right by twenty-two.

The **third byte-base value is retained**. Following another call chain, it is multiplied by 64 to locate a 32-bit load. That load does not reread the byte-base global.

The representation does not establish this global’s declaration width in the supplied fragment. Its values participate in 32-bit address calculations, but no eight-bit restriction analogous to an explicit selector-byte load is justified.

### Numeric-address-68 reads

The 32-bit location at numeric address **68** is evaluated separately three times:

| Evaluation | Observable use and ordering |
|---|---|
| First | After writing byte 8 at a retained base plus 17, supplies a call argument |
| Second | After intervening calls and writing byte 5 at that same offset, supplies a later call argument |
| Third | Much later, supplies data for a word store at a dependency-derived address multiplied by eight, plus 20 |

The first two arguments need not be equal. The third read cannot reuse either earlier argument value.

After the third read and its word store, further calls precede a **separate word load at a derived address plus 68**. Its displacement is formed from a returned unsigned quantity masked to its low thirty bits, then shifted right by twenty. That displacement ranges from 0 through 1,023.

The derived load therefore accesses numeric addresses from 68 through 1,091 under that arithmetic. It can coincide numerically with address 68, but is still a later, distinct evaluation. Its loaded word supplies another generated word-field store.

### Late prefix and terminal cycle

Near the end of the nonrepeating prefix, an unsigned 32-bit dependency result shifted right by eighteen is assigned to the result global. The assigned value lies between 0 and 16,383. Later dependencies may modify the global.

Further accesses include fresh selector reads at numeric address 1, selector-addressed byte-zero stores, and generated word stores. Some destinations use additional register outputs.

Immediately before the terminal cycle, a fresh byte read at numeric address 1 selects a destination at its value plus 17. The low byte of a newly produced 32-bit quantity shifted left by two is written there. The shifted quantity is retained separately for the first cycle’s extraction.

The unconditional cycle:

- Executes indirect-call chains.
- Rereads the selector byte at numeric address 1.
- Writes a byte at that fresh selector value plus 17.
- Refreshes a separate 32-bit call-driving quantity from dependency output.

The first cycle’s byte data is the low eight bits of the retained entry quantity shifted right by twenty-two. The state supplying this extraction is then explicitly set to zero. Every subsequent cycle therefore writes zero for this particular byte operation, if execution continues.

The refreshed call-driving quantity and fresh selector reads prevent treating the cycle as a constant-destination zero-store loop. No exit condition or normal return is represented.

## Side effects

Direct effects include byte, halfword, and word stores to argument-derived, dependency-derived, global-derived, fixed-low-address, and selector-derived destinations.

Writes may alias later load sources or global storage. The supplied material reports overlapping global symbols; distinct descriptive roles do not imply independent storage.

No explicit allocation, deallocation, ownership transfer, or resource release is visible. Dependencies may perform such operations. The absence of an explicit release of the third argument does not establish a lifetime guarantee.

Failures may leave all preceding effects observable. There is no represented transactional boundary.

Reentrancy, concurrency safety, interrupt safety, memory-mapped-I/O semantics, and idempotence are **documented_only**.

## Dependencies

F-af8ac76aaed3 is the only supplied mapped function identity. All external calls remain **unresolved indirect dependencies**; no additional opaque function IDs are available.

Established interaction properties are:

- The first target depends on inherited control state.
- Later targets derive from embedded numeric target calculations.
- Represented argument counts vary.
- Outputs include 32-bit quantities, split 64-bit quantities, and additional register outputs.
- Outputs influence later arguments, addresses, stored data, and cycle state.

No dependency contract establishes normal return, global preservation, unchanged selectors, allocation behavior, ownership, or memory release. Repeated call shapes do not establish identical targets or semantics.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering:** If the first four calls return and accesses succeed, V is written at 2P before the shifted-H halfword is written at P. Aliasing does not permit reversing these events.

2. **Three clearing-source snapshots:** If the three reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Deriving all six from 1 is inconsistent with the representation.

3. **Cached first snapshot:** If the first snapshot-global read yields 3 and a dependency subsequently changes that global to 9, the later cached-value word store receives 96, not 288, assuming the displayed arithmetic.

4. **Second snapshot after intervening effects:** If the second explicit zero assignment is followed by a dependency setting the snapshot global to 0x00400005 before its second read, the associated low-byte write receives 0x05 and the later shifted-byte write receives 0x01. Both use that snapshot despite subsequent global changes.

5. **Fresh destination snapshot:** If the third snapshot-global read yields 2, the retained scaled base is 67,108,864, and its subsequent word store targets 67,108,884. A dependency changing the global afterward does not recompute that destination.

6. **Three byte-base evaluations:** If the three byte-base evaluations yield 100, 200, and 300, their direct byte writes target 117, 217, and 317. The later retained-base word load uses 19,200, subject to valid accesses.

7. **Separate address-68 reads:** If address 68 supplies 7, then 9, then 11 at its three evaluations, the first two call arguments use 7 and 9, and the later word-store data is 11. A subsequent derived-address-plus-68 load remains independent.

8. **Selector width:** An explicit selector byte of 0xE0 selects destination 0xF1. No full-width pointer read is implied.

9. **Zero address:** P equal to zero produces initial destinations at zero without early rejection. Success or failure depends on the environment.

10. **Terminal transition:** A retained first-cycle quantity of 0xFFC00000 produces byte 0xFF for the first cycle’s extraction. Later cycles produce zero for that store while rereading the selector.

11. **Unsigned global assignment:** A result of 0xFFFFFFFF shifted right by eighteen assigns 0x00003FFF to the result global.

12. **No normal completion:** If calls return and accesses succeed indefinitely, the terminal cycle continues indefinitely.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, inherited-state origins, and additional-output interpretation.
- Exact dependency identities, signatures, effects, and failure behavior.
- Instruction-level signed arithmetic and address-wrap behavior.
- Memory mapping, alignment, permissions, byte order, and access atomicity.
- Global declaration widths where unspecified, physical overlap, and external mutation.
- Whether accesses target ordinary memory or observable device registers.
- Validity of reconstructed boundaries and omitted control-flow regions.
- Whether the represented unconditional cycle matches executable control flow.
- Application purpose, ownership protocols, and error semantics.

Inferred initialization or control intent supplies none of these missing guarantees.

## Evidence

The supplied static representation is the sole evidence. It explicitly distinguishes three clearing-source evaluations, three snapshot-global reads with different retained uses, three byte-base-global evaluations, three fixed-address-68 reads, and a separate derived-address-plus-68 load.

It also represents mixed-width stores, split dependency results, additional register outputs, repeated low-address accesses, and an unconditional terminal cycle.

Reported removed regions and overlapping global storage limit confidence in reconstructed types, boundaries, and control flow. No omitted behavior is invented to resolve those limitations.

No runtime tests, independent executable inspection, dependency implementation review, memory-map validation, or ABI verification have been performed.
