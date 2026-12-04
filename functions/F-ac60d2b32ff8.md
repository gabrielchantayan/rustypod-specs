<!-- Trusted provenance: F-ac60d2b32ff8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ac60d2b32ff8

## Purpose

F-ac60d2b32ff8 performs an ordered sequence of indirect calls and direct memory updates, followed by an unconditional, unbounded call-and-write cycle.

**Established static evidence:** The supplied representation exposes 8-bit, 16-bit, and 32-bit accesses; arithmetic-derived addresses; separately observed shared values; and results obtained from calls or additional machine state. The terminal cycle has no visible exit.

**Inferred intent:** Repeated clearing and narrow writes may indicate low-level state programming. No device, protocol, subsystem, or application purpose is established.

This contract describes recoverable behavior, not a conventional initialization API. It does not establish that the entry point can safely be invoked through an ordinary application calling convention.

## Interface

### Positional inputs

| Position | Represented width | Visible role |
|---|---:|---|
| First | 32 bits | No explicit use in the displayed body. |
| Second | 32 bits | No explicit use in the displayed body. |
| Third | Pointer to a 16-bit quantity, treated numerically as a 32-bit address | Supplies early arguments, destinations, and stored values. |
| Fourth | 16 bits | Supplies repeated early halfword writes. |

Let **P** denote the third input’s numeric address and **H** the fourth input’s 16-bit value. These are contract notation, not implementation identifiers.

P is not established as a buffer or structure. The function numerically scales its address rather than merely accessing successive 16-bit elements. No accessible extent, capacity, or element count is supplied.

The first two inputs’ lack of explicit use does not prove independence from them. Indirect dependencies may observe incoming machine state beyond their displayed arguments.

### Additional execution inputs

Behavior also depends on:

- Incoming machine state used to construct the first indirect target.
- Another incoming register-derived quantity used in an early shifted argument.
- Call results represented as 32-bit values or 64-bit containers.
- Secondary result state subsequently used as addresses or integers.
- Shared-memory observations made at distinct points.
- The behavior and validity of every reached indirect target.

The four positional inputs therefore do not determine a complete execution trace.

### Output, errors, and termination

No ordinary return value or returned error code is visible. Once the terminal cycle is reached, execution repeats indefinitely if its calls return and its memory operations succeed.

Invalid accesses, invalid call targets, non-returning dependencies, and external interruption may stop progress. No visible recovery, rollback, or error-reporting branch handles those events.

### Preconditions and ownership

For uninterrupted execution, each reached memory access must be valid for its width and the execution environment’s alignment rules. Every reached indirect target must be callable under the actual calling convention.

There are no visible null, size, range, or dependency-result checks before address use.

No explicit allocation, release, ownership transfer, or lifetime extension is established. Dependencies’ ownership behavior is unknown. Neither passing an address nor omitting a visible release proves retention or non-retention.

## Behavior

### Widths, arithmetic, and observation rules

Addresses and principal arithmetic quantities are represented as 32 bits. Narrowing to 16 or 8 bits retains the corresponding low bits; it does not validate or saturate.

Address relationships below use **conditional 32-bit machine arithmetic**, retaining the low 32 bits after scaling, shifting, and addition. This makes examples precise without asserting portable semantics for every displayed signed operation. Exact instruction-level behavior remains **documented_only**.

Established unsigned bounds include:

- A 32-bit quantity shifted right by 18 is at most `0x3FFF`.
- Shifting that result right by another 19 gives zero.
- Masking to 24 bits and shifting right by 14 gives at most `0x3FF`.
- Masking to 30 bits and shifting right by 20 gives at most `0x3FF`.

These constrain computed values, not shared storage after subsequent calls.

Direct operations retain their represented order across dependency boundaries. A call may observe previous writes, change shared storage, alias a future destination, or fail to return. Separately represented observations must not be collapsed merely because they reference the same location.

This is a representation-level observation contract. Volatile qualification, compiler transformations, and exact bus transactions are not established.

### Shared-state notation

The following neutral labels identify distinct shared locations without assigning application meaning:

| Contract label | Established role |
|---|---|
| **State A** | Source of three early 32-bit observations used for clearing destinations. |
| **State B** | Repeatedly assigned zero at phase boundaries; access width unresolved. |
| **State C** | Assigned zero, read at multiple independent points, and used in shifted values and address calculations. Its consumed values are represented as 32 bits. |
| **State D** | Source of two separate call-argument observations and a later 32-bit store-source observation. |
| **State E** | Shared numeric selector observed at several distinct points; original storage width unresolved. |
| **State F** | Receives a call-derived unsigned quantity shifted right by 18; destination width unresolved. |

These labels do not imply disjoint storage. Overlap and aliasing remain unresolved.

### Entry and input-derived halfword writes

An initial indirect target is derived from incoming machine state. Further indirect calls consume call-derived shifted values. Before the first direct stores, two calls receive doubled forms of P; another argument depends on incoming register-derived state.

The direct halfword trace then contains:

- H written at twice P.
- The low 16 bits of P shifted left by 15 written at P.
- Eight ordered pairs of writes, first at 128 times P, then at 64 times P.

For the eight pairs:

- The first destination receives H in the first four pairs and zero in the last four.
- The second destination receives the low 16 bits of P shifted left by 15 in the first pair.
- Its remaining seven writes receive the low 16 bits of P shifted left by 7.

The left-by-15 narrowed value is zero for even P and `0x8000` for odd P. The left-by-7 narrowed value depends only on P’s low nine bits.

All repetitions remain part of the trace. Scaled destinations may alias after address arithmetic; conceptual grouping does not make them independent fields.

### Three observations before shared-derived clearing

Before the first clearing store, State A is observed three separate times, in this order:

| Observation | Retained use |
|---|---|
| First | Supplies the base for the final four clearing stores. |
| Second | Supplies the destination scaled by 32. |
| Third | Supplies the destination scaled by 64. |

The ensuing six stores are all 16-bit zero writes. Their order is:

1. At 64 times the **third** observation.
2. At 32 times the **second** observation.
3. At 1,048,576 times the **first** observation.
4. At 524,288 times the **first** observation.
5. Again at 1,048,576 times the **first** observation.
6. Again at 524,288 times the **first** observation.

No call intervenes between these three observations. Nevertheless, equality is conditional on State A remaining stable; it is not established by textual identity. The first two stores also cannot retroactively replace the retained first observation.

State B is assigned zero after this group and again at later phase boundaries. Its label supplies no reset, interrupt, or hardware semantics.

### Dependency-derived halfword activity

Subsequent call groups consume zero arguments, shifted results, and separately extracted low and high 32-bit halves of represented 64-bit results. Those containers are not established as timestamps, pointers, or public return types.

Several halfword groups use bases formed by shifting a dependency-derived quantity left by 16. Under the conditional arithmetic model:

- Such a base has zero low 16 bits.
- Narrowing that base shifted left by 8 or 10 produces zero.
- Multiplication by 256 can discard further high bits.
- A companion address adds to the base its masked-low-24-bit value shifted right by 14.

The groups include writes at doubled bases, companion addresses, bases multiplied by 256, and dependency-provided offsets added to scaled bases. Some store values are retained across intervening calls.

Later halfword writes use an address derived by masking and shifting a prior address, followed by repeated zeroing through further scaled destinations. State B is cleared again.

A subsequent block uses explicitly zero-valued retained quantities, causing its halfword destinations to collapse numerically to address zero. This is an exposed access, not a null check.

Further call groups provide primary or secondary result addresses. The function writes zero at those numeric addresses and at their doubles, including repeated paired stores. Result validity is a precondition, not a dependency guarantee.

### Byte-selected writes and wider accesses

Much of the remaining body alternates calls with byte-selector accesses. An explicitly unsigned byte is loaded, promoted, increased by 17, and used as a byte-store destination. Such destinations range from 17 through 272, inclusive. Addition occurs after promotion: selector `0xFF` selects address 272, not address 16.

Written bytes include zero and narrowed portions of call results or 32-bit memory loads. Selector sources themselves use varying arithmetic-derived addresses, often with a one-byte offset. Re-reading the same selector source after calls may select a different destination.

Other byte stores use offsets 17, 1, or 28 from wider bases. Those destinations do not inherit the 17–272 bound.

Wider accesses include 32-bit reads and writes at scaled addresses, frequently with a 20-byte offset. Stored values include zero, retained values, loaded quantities, and shifted address-derived values.

The representation also contains selected-base access sequences with:

- A direct 32-bit load at offset zero.
- A direct 32-bit load at offset four.
- Formation and passing of an address twelve bytes beyond the base.

The twelve-byte address is **not** visibly dereferenced by this function in those sequences. A receiving dependency’s access to it is unknown. These relationships do not establish a universal record layout.

Where a compound assignment requires both a selector read and a wider value read, their relative operand-read order is not reliably exposed. Both precede the resulting store.

### State C: retained observation, clear-and-reload, independent address source

State C is initially assigned a zero-valued expression after the secondary-result halfword groups. Many calls and direct updates occur before its first later observation.

That first observation is retained across subsequent calls. A later direct 32-bit store writes the retained value shifted left by five at a call-derived destination scaled by four and increased by 20. It does not reload State C at that store.

Much later, State C is explicitly cleared again. Calls then occur, followed by a call-derived 32-bit zero store. **Only after that store** is State C reloaded. The reload is therefore not interchangeable with the preceding zero assignment, even if dependencies are assumed benign: the intervening destination’s aliasing is also unresolved.

This second observation is retained across further calls and supplies:

- A narrowed low-byte write through a fresh State E observation.
- A shifted argument using a left shift of two.
- A later argument using an unsigned right shift of six.
- A later byte write using an unsigned right shift of 22.

After those operations and further calls, a 32-bit quantity is loaded through an address derived from a retained State E observation. That loaded quantity is written to a scaled destination. State C is then observed **again**, independently. This third observation, multiplied by 33,554,432, supplies the base of a later 32-bit destination at offset 20. Calls intervene between computing that base and performing the store.

None of these three State C observations is guaranteed equal to another.

### State D and the explicit 8-to-5 transition

A later sequence loads a 32-bit quantity through a retained base and shifts it left by ten. It then writes byte value 8 at offset 17 from that base.

State D is freshly observed for an argument to the following three-argument call. Further calls occur. The function then writes byte value 5 at the same offset-17 destination and freshly observes State D for a following two-argument call.

Thus:

- The direct byte write of 8 precedes the direct write of 5.
- The two State D call arguments come from separate observations.
- Intervening dependencies may change either State D or the byte destination.

Much later, after additional calls and memory activity, State D is independently observed as the source of a direct 32-bit write. Its destination is eight times a dependency-produced quantity, plus 20.

That store is not specified to use either earlier State D observation. A subsequent 32-bit load at a separately derived address plus 68 is also not automatically another observation of State D; address equality would require additional arithmetic and aliasing conditions.

### State E: distinct selectors and retained wider-read base

State E first appears as a numeric selector during the long byte-update phase. Its observed value is retained, zero is written at that value plus 17, and subsequent calls use the retained value. A later selector is loaded through an address derived from that retained value; this is not a fresh State E observation.

After State C’s second clear and reload, State E is observed afresh for the destination of a byte write using State C’s retained low byte.

Following intervening calls, State E is observed yet again. This observation is retained and serves two roles:

- Its value plus 17 selects the destination for the byte derived from State C shifted right by 22.
- After further calls, its value multiplied by 64 selects the address of a 32-bit load.

The wider load uses that retained observation, not a new State E read. Its result subsequently supplies direct 32-bit stores and byte-selector source addresses.

State E’s declaration width is absent. Its converted numeric value must not be restricted to 0–255 solely because other selectors originate from explicit unsigned-byte loads.

### Final setup and terminal cycle

Before the terminal cycle, call-derived unsigned values are shifted right by 18. One such quantity is assigned to State F and supplied to calls. Its directly computed range is zero through `0x3FFF`; a further right shift by 19 gives zero. This is not a lasting invariant of State F across calls.

Final setup includes repeated 32-bit writes and byte-selector accesses. A retained selector base is explicitly zero. The last pre-cycle selector load therefore reads the unsigned byte at address 1. A byte derived from a call result shifted left by two is written at the selector plus 17.

The terminal cycle contains two ordered five-call groups separated by a selector reload and byte store:

- The first group begins with arguments containing a carried 32-bit value and the current selector shifted left by 18.
- After that group, the unsigned byte at address 1 is freshly loaded.
- A byte is written at the newly observed selector plus 17.
- The second group obtains the next carried value by shifting a call result left by two.

The first cycle’s separating store uses the initial carried source shifted right by 22 and narrowed to eight bits. That source need not be zero. At the end of the first cycle, the retained source for this particular store is set to zero. Later cycles therefore directly write zero, while their carried call argument continues to be updated independently.

There is no visible exit condition, sleep, normal return, or recovery branch.

## Side effects

Established direct effects include ordered halfword writes, byte-selected writes, wider arithmetic-derived writes, repeated shared-state updates, and indefinite repeated activity in the terminal cycle.

Partial progress is observable. No transaction boundary, rollback, atomicity, lock, or memory barrier is established.

Aliasing can connect apparently unrelated operations, including shared observations and derived stores. A final memory image is insufficient to characterize conformance: repeated writes, retained observations, fresh observations, and intervening calls matter.

Idempotence, reentrancy, and concurrent-call safety are not established.

## Dependencies

All visible invocations are indirect. The supplied mapping identifies F-ac60d2b32ff8 itself but provides no opaque IDs for the indirect callees. Their identities remain **documented_only**; this contract assigns no fabricated dependency identity.

Visible call interfaces include zero through four displayed arguments, consumed 32-bit results, split 64-bit result containers, and secondary result state.

Displayed argument counts do not establish a complete calling convention. No dependency is established to preserve shared storage, validate addresses, retain or release memory, or implement a named system service.

Passing the address twelve bytes beyond a selected base establishes address delivery only. Any dereference or ownership effect inside the recipient remains unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Input preservation:** With H equal to `0xABCD`, valid destinations, and returning preceding calls, the first direct halfword store writes `0xABCD` at twice P. Byte order remains unspecified.

2. **Narrowing:** Odd P produces `0x8000` for the initial narrowed left-by-15 value; even P produces zero. Alignment validity is independent.

3. **Three clearing observations:** If State A’s first, second, and third observations are respectively 1, 2, and 3, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one observation for all six fails this conditional trace.

4. **Stable clearing source:** If State A remains equal to Q across all three observations, the destinations may be described using Q throughout. Stability is an explicit condition, not an inferred guarantee.

5. **Pointer versus load:** Passing a selected base plus twelve does not require a direct 32-bit load there by F-ac60d2b32ff8. Any recipient access requires that dependency’s contract.

6. **Independent State D values:** If its two argument observations and later store-source observation yield different values, each use consumes its own observation. The direct 8-before-5 byte-write order remains preserved.

7. **Retained State C value:** If its first retained observation is 3 and State C later changes, the associated shifted store still writes 96 under the arithmetic model.

8. **Retained State E base:** If the later retained observation is 7, its wider-read address is 448 even if a dependency subsequently changes State E.

9. **Terminal distinction:** An initial retained write source of `0x00400000` produces byte 1 in the first cycle’s separating store. Later cycles directly write zero at freshly selected destinations.

10. **Invalid access:** An invalid required destination does not imply a returned error or rollback. Handling remains environment-dependent.

## Uncertainties

The following remain **documented_only**:

- Exact instruction semantics, endianness, alignment, and calling convention.
- Completeness of the represented entry boundary and positional interface.
- Indirect dependency identities and contracts.
- Original widths of incompletely declared shared locations.
- Shared-location overlap and arithmetic-derived aliasing.
- Ordinary-memory, device-storage, or invalid-address interpretation.
- Exact operand-read ordering where not separately exposed.
- Physical transaction behavior of separately represented observations.
- Fault handling, external interruption, ownership effects, and dependency non-return.
- Fidelity of omitted regions and reachability annotations.

These unknowns do not justify inventing a normal return, collapsing distinct observations, or converting passed addresses into direct loads.

## Evidence

This contract uses only the supplied static representation. Embedded comments, descriptive names, prior prose, and reviewer feedback are not independent authority.

The established evidence consists of explicit access widths, narrowing operations, arithmetic relationships, retained versus fresh observations, ordered stores, call boundaries, address formation without direct dereference, and the unconditional terminal cycle.

Application purpose and dependency behavior are not established. No runtime tests, emulation, instrumentation, or independent implementation inspection have been performed.
