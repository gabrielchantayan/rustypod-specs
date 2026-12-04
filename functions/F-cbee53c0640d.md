<!-- Trusted provenance: F-cbee53c0640d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cbee53c0640d

## Purpose

F-cbee53c0640d produces an ordered sequence of indirect calls, calculated-address memory accesses, and shared-state updates, followed by an unconditional repeating phase. The supplied representation has no normal return path.

Its observable behavior is not adequately described by a final memory image. Repeated stores, fresh reads of previously accessed locations, and intermediate byte states remain significant, especially when memory is stateful, destinations overlap, or dependencies modify shared state.

**Inferred intent:** the finite prefix and continuing loop may represent setup followed by ongoing servicing. No device, protocol, application role, or semantic meaning for the shared locations is established.

This contract describes static evidence in the supplied representation. It does not establish that every represented operation can execute successfully in a particular environment.

## Interface

### Explicit arguments

| Position | Represented width | Established direct use |
|---|---:|---|
| First | 32 bits | No direct use is visible. |
| Second | 32 bits | No direct use is visible. |
| Third | 32-bit pointer-like value, nominally addressing a signed 16-bit element | Used as a write destination, a numeric address source, and a source of narrowed stored values. |
| Fourth | 16 bits | Supplies several early halfword stores. |

Let \(P\) denote the numeric address supplied by the third argument. Multiplying \(P\) by 64 or 128 means scaling the address value, not selecting an element at an ordinary field offset.

The first two arguments have no established direct effect. Their relevance to the actual calling convention or unresolved dependencies remains **documented_only**.

### Implicit inputs

Execution also depends on:

- An incoming execution-location value used to form the first call target.
- An implicit 32-bit entry value used after a four-bit left shift.
- An implicit signed 16-bit entry value used after a five-bit left shift.
- Shared storage and indirectly addressed memory.
- Primary, secondary, and represented paired results of dependencies.
- The execution environment’s arithmetic, alignment, and address-mapping rules.

The explicit arguments therefore do not define a self-contained invocation.

### Results, validity, and completion

No explicit return value, success status, or recoverable error result is visible. Outputs are the reached calls, reads, writes, and continuing execution.

Successful progress requires executable indirect targets and accessible memory at every reached calculated address, with the represented access widths. No visible validation enforces these conditions. In particular, a valid third-argument destination does not establish validity of its scaled destinations.

If all accesses and calls continue successfully, execution remains in the terminal loop indefinitely.

## Behavior

### Widths, arithmetic, and ordering

Direct memory accesses use 8-, 16-, and 32-bit widths. Narrow stores retain the corresponding low bits. No byte order or explicit neighboring-field preservation operation is established.

Most numeric calculations are represented in a 32-bit domain. Some dependency results are represented as 64 bits and separated into low and high 32-bit components; this does not establish 64-bit addresses or 64-bit memory transactions.

Explicit unsigned right shifts are zero-filling. Signed left shifts, signed multiplication overflow, and address wraparound do not acquire portable semantics merely from the representation. Statements below using multiplication after a left shift are conditional on the stated 32-bit modular interpretation.

Reads must remain distinct from captured values:

- A captured value is reused without another direct load.
- A fresh load may observe intervening calls, overlapping stores, asynchronous updates, or stateful-memory behavior.
- Equal address expressions do not justify merging access events.
- Source-level access order does not independently establish hardware atomicity or synchronization.

For shared-access descriptions, this document assigns neutral labels:

| Label | Role in this contract |
|---|---|
| Shared A | Initial 32-bit address source. |
| Shared B | First repeatedly cleared shared location. |
| Shared C | Second cleared shared location, later read for data and destinations. |
| Shared D | Shared address selector used later in the byte-update phase. |
| Shared E | Destination for a late extracted result. |

These labels identify represented accesses, not verified object boundaries. Exact widths of B–E and possible overlaps remain **documented_only**.

### Entry calls and argument-derived stores

Four indirect calls precede the first direct store. They form two successive pairs. The first call receives \(P\) shifted left by one and the implicit 32-bit entry value shifted left by four. The first call of the second pair receives two doubled-address values derived from \(P\). The other two calls have no explicit arguments shown.

The following uninterrupted halfword-store group is established:

1. Store the fourth argument at numeric address \(2P\).
2. Store the implicit signed 16-bit entry value shifted left by five directly at \(P\).
3. Perform eight alternating pairs of stores, first at \(128P\), then at \(64P\).

For the eight stores at \(128P\), the first four use the fourth argument and the last four use zero. At \(64P\), the first store uses the shifted implicit entry value; the remaining seven use the low 16 bits of \(P\) shifted left by seven.

These are distinct ordered stores, including when destinations coincide.

### Initial shared reads and clearing

Shared A is read **three separate times before the clearing stores**:

| Read order | Use of the captured value |
|---:|---|
| First | Supplies both later large-scale destinations, scaled by \(2^{20}\) and \(2^{19}\). |
| Second | Supplies the destination scaled by 32. |
| Third | Supplies the destination scaled by 64. |

The six subsequent halfword zero stores occur in this order:

- At 64 times the third read’s value.
- At 32 times the second read’s value.
- At \(2^{20}\) times the first read’s value.
- At \(2^{19}\) times the first read’s value.
- Again at the first large-scale destination.
- Again at the second large-scale destination.

The three reads are not interchangeable. There is no established memory or concurrency model requiring them to return the same value.

### Repeated clearing of Shared B

Five explicit zero assignments to Shared B occur in the finite prefix:

| Assignment | Position and intervening activity |
|---:|---|
| First | Immediately after the six Shared-A-derived halfword clears. |
| Second | After four intervening indirect calls, arranged as two pairs. |
| Third | After eight further indirect calls, including forwarding and shifting call results. |
| Fourth | After the long call-result-driven halfword phase and its extracted-address large-scale clears. |
| Fifth | After fourteen further indirect calls and an uninterrupted group of twelve halfword zero stores at numeric address zero. |

Each assignment is an independent state update. Calls between assignments are not known to preserve Shared B; therefore these writes cannot be contracted into one initial clear.

The location’s source spelling does not establish a hardware reset operation.

### Call-result-driven halfword phase

Between the third and fourth Shared-B assignments, indirect calls repeatedly produce values used as both data and addresses. Established patterns include:

- Forwarding low and high components of represented paired results.
- Forming numeric bases by shifting a high 32-bit result left by 16.
- Storing at twice such a base and at the base plus its low 24 bits shifted right by 14.
- In selected groups, subsequently storing again at the doubled address and directly at the base.
- Capturing a later call result as an offset, storing at that offset plus 256 times a base, then storing at 256 times the base itself.
- Extracting unsigned address components and using them for additional scaled clears.

Doubling a numeric address must not be replaced by adding a two-byte field offset.

Under a 32-bit bit-vector interpretation, numerous apparently address-derived halfword values are zero: a value already shifted left by 16 has zero low 16 bits, as do relevant further left shifts. Not every stored value is zero. A masked-and-shifted extraction can retain a halfword bit, and later stores use the low halfword of a captured dependency result.

Near the end of this phase, a captured base supplies repeated stores at itself and twice itself, followed by alternating clears at \(2^{23}\) and \(2^{22}\) times its unsigned upper-half extraction.

After the fourth Shared-B assignment and fourteen calls, locally represented address and data sources are explicitly zero. The resulting twelve halfword stores target numeric address zero. They are not guarded by a null check.

### Clearing addresses returned by dependencies

After the fifth Shared-B assignment, calls provide one primary pointer-like result and four secondary pointer-like results.

The primary result receives zero halfword stores at twice its numeric address and at its address. Each of the first three secondary results receives that two-store pattern twice. The fourth secondary result receives it once.

The function then assigns zero to Shared C, using an expression derived from an explicitly zero unsigned value. No preservation of this zero across later calls is established.

### Byte-selected updates and word access forms

A long subsequent phase alternates call sequences with unsigned selector-byte reads, byte stores, and 32-bit state accesses.

A selector byte commonly supplies the entire numeric destination component: selector plus `0x11`. Consequently, a selector from 0 through 255 yields a destination from `0x11` through `0x110`. No implicit object base may be added.

Observed access forms include:

| Access form | Established use |
|---|---|
| Byte at calculated base plus `0x01` | Unsigned selector read; direct byte store in selected later groups. |
| Byte at selector plus `0x11` | Store of zero, a narrowed value, or a shifted extraction. |
| Byte at calculated base plus `0x11` | Direct byte-state store in selected groups. |
| Word at calculated base plus `0x14` | 32-bit state read or write. |
| Byte at calculated base plus `0x1c` | One narrowed address-derived store. |
| Words at offsets 0 and 4 | Numeric source and associated data in later groups. |
| Address 12 bytes beyond a word-oriented base | Argument to dependencies. |

These forms do not establish a single structure layout. Some numeric sources advance by eight; others become doubled or quadrupled selectors, shifted result components, or newly loaded values. The phase is not a uniform record traversal.

Repeated selector reads at the same calculated address remain fresh reads across calls. A later zero store need not reach the destination of an earlier nonzero store.

### Shared C: captured data versus fresh destination reads

Shared C has two explicit zero assignments and three later direct reads in the visible sequence:

1. **First zero assignment:** after the result-address halfword clears.
2. **First read:** much later, after a word update in the byte/word phase. The value is captured before seven intervening calls, then used, shifted left by five, in a 32-bit store at a call-result-derived destination plus `0x14`. It is not reloaded for that store.
3. **Second zero assignment:** later still, after another selector/data update sequence.
4. Five calls follow, then a 32-bit zero store at four times a call result plus `0x14`.
5. **Second read:** Shared C is loaded and captured after that zero store. Five more calls precede using its low byte at a Shared-D-selected destination.
6. The same captured Shared-C value supplies subsequent call arguments and, after further calls, the low byte of its unsigned right shift by 22.
7. **Third read:** after a later word load and word store, Shared C is freshly loaded to form a destination base scaled by \(2^{25}\). That destination is captured before five calls; afterward, a previously captured word is stored at this base plus `0x14`.

The third read is not the second read reused. Neither is constrained to return either earlier assigned zero.

### Shared D: three separate selector reads

Three direct Shared-D reads are visible, separated by substantial call and memory activity:

- The first is converted to an unsigned numeric selector, followed by a zero byte store at selector plus `0x11`. Its captured value is also used in subsequent calls before a later byte read replaces that working selector.
- The second occurs after the second captured Shared-C read and intervening calls. It supplies the destination for storing that captured value’s low byte.
- The third follows nine more calls. It is captured separately and supplies the destination for storing the low byte of the same captured Shared-C value shifted right by 22.

After five further calls, the third captured Shared-D value is reused to read a 32-bit word at 64 times that value. The loaded word is then stored at four times its own numeric value plus `0x14`, retained through calls, and stored again at the separately captured Shared-C-derived destination described above.

Shared D’s access width and range are not established as eight bits. Unlike actual selector-byte reads, its destinations cannot automatically be bounded to `0x11`–`0x110`.

### Explicit byte states and fixed low-address reads

In a later word-oriented group, the function reads a word through a captured base and shifts it left by ten. It then writes byte state 8 at that base plus `0x11`.

The fixed 32-bit location at numeric address `0x44` is freshly read for the immediately following call. After that call and four more calls, byte state 5 is written to the same directly calculated field. A **second fresh read** of `0x44` supplies an argument to the next call.

Much later, a **third fresh read** of `0x44` supplies a 32-bit store at eight times a call result plus `0x14`.

A subsequent word store reads from `0x44` plus an unsigned extraction derived from that result’s low 30 bits shifted right by 20. The extraction ranges from 0 through 1023. This is another memory read, not reuse of the third fixed-location value; its address equals `0x44` only when the extraction is zero.

### Late extraction and terminal loop

Near the end of the finite prefix, an unsigned 32-bit call result is shifted right by 18 and assigned to Shared E. The extracted value is in 0–16383 and is reused in subsequent calls. A later independent result undergoes the same extraction without another explicit Shared-E assignment.

Additional word stores publish captured selector data, zero, and scaled dependency results.

Immediately before the loop, a result shifted left by two becomes the current 32-bit value. A selector byte is read at numeric address one, and the current value’s low byte is stored at selector plus `0x11`. A separate retained value initially equals the current value.

Each iteration has two five-call groups:

- The first starts with the current value and the captured selector shifted left by 18.
- A fresh selector byte is then read at address one.
- The low byte of the retained value shifted right by 22 is stored at this fresh selector plus `0x11`.
- The second group starts with the newly obtained result **shifted left by two**. Under 32-bit modular arithmetic, this multiplies by four, not two.
- The second group’s final result, shifted left by two, becomes the next current value.
- The retained value becomes zero.

The fresh selector is retained for the next iteration’s first call group, despite intervening calls. The first iteration’s retained-value store can be nonzero; from the second iteration onward, that particular store writes zero. Its destination remains freshly selected.

No exit condition, timeout, or normal return is visible.

## Side effects

Observable effects include all reached direct accesses and indirect calls in their represented order. Earlier effects are not rolled back if a later access or call fails.

No direct allocation, deallocation, ownership transfer, or resource release is visible. Passing storage to an unresolved dependency establishes neither borrowing nor ownership, retention, mutation, or release rights.

Shared-state preservation, reentrancy, and thread safety are **documented_only**. No synchronization or atomicity contract is established.

No explicit error reporting or recovery path is visible. Fault handling, dependency failures, blocking, and external interruption remain **documented_only**.

## Dependencies

**F-unresolved-01** labels the first incoming-location-derived call boundary.

**F-unresolved-02** labels subsequent unresolved call boundaries collectively. It is not a claim that they target one function. Equal target-calculation offsets do not establish equal callees.

Dependencies receive constants, numeric addresses, shifted values, captured memory values, and primary or paired result components. Their outputs influence later data and destinations.

Exact identities, signatures, secondary-result conventions, global effects, ownership effects, failure behavior, and termination properties remain **documented_only**. No dependency is assumed to preserve shared storage.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Distinct Shared-A reads.** Suppose the three reads return 1, 2, and 3, in order. With valid destinations and non-overflowing arithmetic, the halfword clears target 192, 64, \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\), in that order.

2. **Initial overlap.** If \(P=0\) and halfword writes at zero are supported, the initial argument-derived stores still occur individually in their established order. One final zero store is insufficient.

3. **Repeated shared clearing.** If a dependency changes Shared B between its first and second explicit assignments, the second assignment still clears it. The later assignments are likewise independent events.

4. **Captured versus fresh Shared C.** If the second Shared-C read yields `0x0040007a`, later calls do not change the captured data: its two related byte values are `0x7a` and 1. A later fresh Shared-C read may yield a different destination source.

5. **Fresh Shared-D destinations.** If the second and third Shared-D reads yield 7 and 9, their related stores target `0x18` and `0x1a`, respectively. They need not target the same byte.

6. **Fixed-word changes.** If `0x44` changes between the calls following states 8 and 5, those calls receive their respective freshly loaded values. The later word store also uses its own fresh read.

7. **Terminal scaling.** If the result entering the second loop call group is 3, its two-bit left shift supplies 12, assuming defined 32-bit arithmetic.

8. **Terminal retained value.** If the retained pre-loop value is `0x00400000`, the first iteration’s retained-value-derived store writes 1. Later iterations write zero through that store, while freshly selecting destinations.

9. **Continuing execution.** With all calls and accesses successful, reaching the loop does not produce a success return.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the represented execution boundaries and calling convention.
- Behavior excluded from the supplied representation.
- Signed-overflow, signed-shift, alignment, and address-wraparound behavior.
- Shared-location widths, overlaps, atomicity, and memory-access semantics beyond explicitly typed accesses.
- Memory mapping and significance of low numeric addresses.
- Complete dependency and asynchronous-actor effects.
- Intended application meaning.

These unknowns do not permit introducing validation, merging reads, suppressing low-address stores, or inventing ownership guarantees.

## Evidence

Established static evidence comprises the represented argument widths, direct access widths, ordered calls and stores, three initial Shared-A reads, five Shared-B zero assignments, Shared-C assignments and distinct reads, three Shared-D reads, separate fixed-word reads, byte states 8 and 5, unsigned extractions, and the unconditional terminal loop.

Intent is identified as inference. Unavailable execution and dependency semantics remain **documented_only**.

Only the supplied representation was examined. No runtime tests, execution traces, tool-assisted verification, or external implementation inspection have been performed.
