<!-- Trusted provenance: F-15acdbbdaa7e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-15acdbbdaa7e

## Purpose

F-15acdbbdaa7e performs an extended sequence of indirect calls, address-derived memory accesses, shared-state updates, and an unconditional repeating tail. The supplied static representation does not establish a conventional application-level purpose.

**Inferred intent:** some regions resemble initialization or reconfiguration of externally mapped state. That interpretation is not an acceptance requirement. The operation must not be reduced to a generic reset, buffer initializer, memory copy, or successful-returning routine.

The contract is conditional: each reached access and call must retain its represented width, value dependencies, repetition, and ordering where the execution environment gives those operations meaning. Invalid addresses, unresolved calling conventions, and arithmetic ambiguities remain explicit limitations.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented shape | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use in the visible body. |
| Second argument | 32-bit opaque value | No explicit use in the visible body. |
| Third argument | Pointer to a signed 16-bit element | Direct halfword destination and numeric address seed. |
| Fourth argument | 16-bit opaque value | Stored at destinations derived from the third argument. |

The absence of explicit uses of the first two arguments does not resolve their relevance under the unknown machine calling convention.

Let \(P\) denote the numeric third-argument address and \(V\) the fourth argument. Numeric scaling of \(P\) produces absolute byte addresses: \(2P\) is not the next element of a halfword array.

### Additional execution inputs

Execution also depends on:

- An incoming control-address value selecting the initial indirect call.
- An incoming 32-bit register value shifted left by four for that call.
- An incoming signed 16-bit value used in early stores.
- Shared scalar and address-like storage.
- Indirect-call results, including apparent 64-bit containers split into lower and upper 32-bit portions.
- Secondary register outputs subsequently interpreted as integers or addresses.

Initialization, validity, and ABI interpretation of these inputs are **documented_only**.

### Output, termination, and preconditions

No return value is represented. If the final repeating region is reached and its calls and accesses continue completing, the function does not return normally.

Earlier execution may stop through an invalid access, an exception, or a callee that does not return. There is no explicit error status, recovery branch, or rollback.

Progress requires every reached call target and memory access to be meaningful in the environment. A valid third-argument pointer alone is insufficient: scaled addresses, call-derived addresses, shared-derived addresses, and low numeric addresses must also be usable. No bounds, null, alignment, or permission checks are visible.

## Behavior

### Widths, address notation, and snapshots

Explicit memory accesses use 8, 16, or 32 bits. Ordinary integer and address calculations are represented predominantly at 32 bits. A narrow store contributes only the low bits appropriate to its width.

Unsigned right shifts are logical. Address offsets below are byte offsets. The 64-bit result containers establish extraction of two 32-bit portions, not a confirmed return ABI.

Signed left shifts, signed multiplication, and signed address arithmetic are not uniformly defined for negative or overflowing operands at the language level. Their exact machine interpretation is **documented_only**. Claims requiring 32-bit wrapping are conditional on bit-vector semantics.

For shared storage, the following are descriptive labels, not application semantics:

- **Seed:** the explicitly 32-bit shared address seed.
- **Reset location:** the shared location explicitly cleared five times.
- **Scratch scalar:** shared storage initially cleared, subsequently read, cleared again, and read twice more.
- **Address selector:** shared address-like storage explicitly read three times.
- **Fixed word:** the 32-bit word at numeric address \(0x44\).
- **Result location:** shared storage receiving a right-shifted unsigned call result.

Declarations do not establish the storage widths of every named shared location. A 32-bit calculation involving a shared value does not independently establish its memory-access width.

A **snapshot** means the value retained by the represented local dataflow. It does not mean that the underlying shared location remains unchanged.

### Initial calls and halfword stores

Four indirect calls precede the first explicit store. The first receives \(2P\) and the incoming register value shifted left by four. The third receives \(2P\) in both visible argument positions. The second and fourth have no visible explicit arguments.

These calls may affect shared or pointed-to memory; purity is not established.

Let \(T\) be the 16-bit result of narrowing the incoming signed halfword shifted left by five, where that shift has a defined environmental interpretation. Let \(U\) be the low 16 bits of \(P\) shifted left by seven.

The following 18 stores then occur without intervening calls:

| Order | Numeric destination | Width | Value |
|---|---:|---:|---|
| 1 | \(2P\) | 16 bits | \(V\) |
| 2 | \(P\) | 16 bits | \(T\) |
| 3 | \(128P\) | 16 bits | \(V\) |
| 4 | \(64P\) | 16 bits | \(T\) |
| 5–10 | \(128P\), then \(64P\), repeated three times | 16 bits each | \(V\), then \(U\) |
| 11–18 | \(128P\), then \(64P\), repeated four times | 16 bits each | Zero, then \(U\) |

Repeated stores are distinct events even if destinations alias or values match. The old halfword at \(P\) is not explicitly read.

### Three seed observations and six clearing stores

The shared seed is evaluated **three separate times before the first clearing store**, in this order:

1. The first observed value, \(A\), is retained for four later large-factor destinations.
2. The second observed value, \(B\), determines a retained destination \(32B\).
3. The third observed value, \(C\), determines the first clearing destination \(64C\).

The resulting ordered 16-bit zero stores are:

| Order | Destination |
|---|---:|
| 1 | \(64C\) |
| 2 | \(32B\) |
| 3 | \(1{,}048{,}576A\) |
| 4 | \(524{,}288A\) |
| 5 | \(1{,}048{,}576A\) |
| 6 | \(524{,}288A\) |

There are no represented calls between these observations or stores. Nevertheless, neither stable shared storage nor absence of read side effects is established. Equality of \(A\), \(B\), and \(C\) must not be assumed.

The four large-factor destinations consume the first snapshot. The factor-32 destination consumes the second snapshot even if the first store changes the seed through aliasing.

### Call-mediated halfword processing

After the first reset-location clear, calls alternate with further shared clearing and result-dependent operations. Some calls receive only zero-valued visible arguments. Other calls consume:

- A returned 32-bit value together with that value shifted left by eight.
- The same returned word in multiple argument positions.
- Lower and upper portions of apparent 64-bit results.
- Shifted upper-result portions used as later address seeds.

Results are used without visible success checks.

The main halfword region repeatedly forms seeds from call outputs shifted left by sixteen. Observable destination families include:

- Twice a seed.
- The seed itself.
- The seed plus the logical right shift by fourteen of its low 24 bits.
- A seed multiplied by 256.
- That multiplied address plus a returned displacement.

Values include zero, carried halfwords from earlier groups, truncated shifted addresses, and a packed halfword derived from selected address bits. Calls separate groups of stores and determine subsequent dataflow.

Under 32-bit bit-vector semantics, shifting a word left by sixteen makes its low sixteen bits zero. Narrowing that seed, or that seed shifted left by eight or ten, therefore produces zero. This arithmetic consequence does not remove any store or intervening call.

Near the end of this region, a smaller numeric address is obtained from masked seed bits shifted right by eight. Stores occur at that smaller address and twice it, followed by repeated pairs at the larger seed and twice it. Four more halfword clears use the larger seed’s upper sixteen bits multiplied, alternately, by \(8{,}388{,}608\) and \(4{,}194{,}304\).

### Low-address writes and byte-selected updates

A subsequent call region uses explicitly zero-valued retained seeds. Its following sequence contains twelve separate 16-bit zero stores at numeric address zero.

These are represented writes, not null checks. If address zero is inaccessible, execution may stop before later behavior. Accessibility in the intended environment is unknown.

Later call results and secondary outputs supply destinations for additional paired halfword clears. A pair writes at twice a numeric destination and then at the destination itself; some pairs repeat.

The next major region interleaves call groups with byte and word accesses. Its recurring byte-selection operation reads an unsigned byte and uses that byte’s numeric value plus 17 as an 8-bit destination. For this specific pattern, the destination lies between 17 and 272 inclusive.

Other accesses include:

- Reading a 32-bit word at a calculated base plus four and storing its low byte at a selected destination.
- Re-reading selector bytes after calls before clearing or updating selected destinations.
- Writing 32-bit fields at scaled numeric addresses plus 20.
- Writing paired bytes at an address plus 17 and then that address plus one.
- Reading words at offsets zero and four of a derived base, while passing an address twelve bytes beyond that base onward.
- Writing a byte at a calculated address plus 28.

These formulas do not establish a contiguous application object or ownership model. The bounded destination range for byte-selected accesses does not apply to direct shared-address destinations.

### Ordered shared-access inventory

The following inventory preserves the order of the meaningful named shared accesses and direct fixed-word reads. Calls and calculated accesses occur between rows as described; the rows are not adjacent instructions.

| Event | Access and ordering anchor | Snapshot lifetime and consumers |
|---|---|---|
| Reset clear 1 | Immediately after the six seed-derived halfword clears. | No later reset-location value is assumed preserved. |
| Reset clear 2 | After four intervening indirect calls, before another zero-argument setup group. | A distinct write, not an extension of clear 1. |
| Reset clear 3 | After eight more calls that propagate returned words and shifted results. | Precedes the extensive derived-halfword region. |
| Reset clear 4 | After that region’s final paired stores and four upper-seed-scaled clears. | Precedes the zero-seed call region. |
| Reset clear 5 | After the twelve address-zero halfword stores. | Precedes calls supplying further halfword-clear destinations. |
| Scratch clear 1 | After the last such secondary-output destination pair. Its represented value calculation evaluates to zero. | Does not justify folding subsequent scratch reads to zero. |
| Address-selector read 1 | During later byte processing, after many calls. Its observed value is retained and a byte at that value plus 17 is cleared. | The snapshot supplies repeated call arguments and a shifted argument. After further calls, it selects a fresh byte read at twice the snapshot plus one; that byte selects another clear at byte value plus 17. |
| Scratch read 1 | After a call-result-derived 32-bit field update. | Retained across seven calls. Its value shifted left by five is then stored as a 32-bit field at four times a later call result plus 20. No fresh scratch read supplies that field. |
| Fixed-word read 1 | After reading a derived base word, scaling it left by ten, and writing 8 to a byte at that base plus 17. | The freshly read 32-bit word at \(0x44\) is a visible argument of the next call. |
| Fixed-word read 2 | After that call group completes and the same base-plus-17 byte is assigned 5. | A fresh 32-bit read at \(0x44\) supplies a later call argument; the first observation is not reused. |
| Scratch clear 2 | After subsequent word updates, record-like reads, and paired byte transfers. | Distinct from the initial clear; calls follow before the next read. |
| Scratch read 2 | After five calls following clear 2 and a calculated 32-bit zero store. | Retained across subsequent call groups. Its low byte, shifted arguments, and later right-shifted portion are consumed without re-reading scratch. |
| Address-selector read 2 | After five calls following scratch read 2. | Its fresh value plus 17 receives the low byte of the retained scratch-read-2 value. |
| Address-selector read 3 | After additional call groups using that scratch snapshot. | Its fresh value plus 17 receives the low byte of the scratch snapshot logically shifted right by 22. The address snapshot is then retained across another call group and multiplied by 64 to locate a 32-bit read. |
| Scratch read 3 | After the word at 64 times address-selector snapshot 3 has been read and stored at four times that word plus 20. | A fresh scratch observation determines a retained address by multiplication by \(33{,}554{,}432\). Across five calls, the earlier word is retained and then stored at that address plus 20. |
| Fixed-word read 3 | After further selector transfers and calls. | A fresh 32-bit read at \(0x44\) supplies a 32-bit store at eight times an unsigned call result plus 20. |
| Result-location write | After later call-mediated stores and clears. | Receives an unsigned 32-bit call result logically shifted right by eighteen. Subsequent calls use the retained shifted result, not a fresh shared read. |

For scratch read 2, consumers include a left shift by two passed to one call, a logical right shift by six passed to another, and the two byte stores described above. None uses an assumed zero from clear 2.

For address-selector read 3, the word read at its retained value multiplied by 64 is itself a separate observation. Its returned contents become both data and an address seed; intervening calls do not replace the retained selector with a new shared-selector read.

After fixed-word read 3, an additional 32-bit read occurs at \(0x44+D\), where \(D\) is derived from masked bits of the same unsigned call result. Specifically, \(D\) retains bits 20–29 as a value from zero through 1,023. This is an **indexed read**, not a fourth unconditional direct read of the fixed word. If \(D=0\), the physical address coincides, but the read remains a separate event after intervening calls.

The result-location value lies between zero and 16,383. A subsequent logical right shift of that retained value by nineteen is necessarily zero. Another independently obtained unsigned result is later shifted in the same way; it is not established as another write to the result location.

### Unconditional repeating tail

Before the tail, additional call-mediated 32-bit updates occur. A retained zero seed makes the selector source numeric address one. An unsigned byte is read there, and its value plus 17 receives the low byte of a call-derived word shifted left by two.

Each iteration then contains:

1. Five indirect calls.
2. A fresh unsigned-byte read from address one.
3. An 8-bit store at that newly read byte value plus 17.
4. Five further indirect calls.
5. Preparation of the next shifted call-result word.

The first iteration’s store uses the initially retained shifted word logically shifted right by 22, narrowed to eight bits. At the end of that iteration, this store-value source is explicitly set to zero. All later loop stores therefore contain zero under the represented local dataflow.

A separate shifted call-result word is refreshed each iteration and continues supplying call arguments. Those arguments and the selectors need not become zero.

The next iteration’s first call uses the selector retained from the preceding iteration’s read. The following store uses a fresh read after the first five calls. There is no visible exit condition.

## Side effects

- Performs explicit 8-, 16-, and 32-bit writes at supplied, shared-derived, call-derived, scaled, and low numeric addresses.
- Repeats stores that may be observable independently.
- Clears the reset location five times and the scratch scalar twice.
- Reads shared storage afresh at the inventory points, retaining selected observations across calls.
- Invokes unresolved indirect dependencies throughout.
- May continue indefinitely without returning.

No explicit allocation or deallocation is established. Passing addresses to unknown callees does not establish ownership transfer, retention, release, or borrowing duration.

Aliasing may make calculated accesses affect named shared storage. Synchronization, atomicity, reentrancy, and interrupt safety are **documented_only**.

## Dependencies

F-15acdbbdaa7e is the only supplied resolvable opaque function ID. No dependency ID can be assigned from the available map without fabrication.

All indirect dependencies therefore remain **documented_only**. Their observable roles include consuming zero-valued, shifted, address-like, and prior-result arguments; producing apparent one-word or two-word results; and supplying secondary register outputs.

Similar target-expression shapes do not establish identical callees. No callee is assumed to preserve globals, leave pointed-to memory unchanged, return normally, or manage memory.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

1. **Distinct seed observations.** If the three seed reads observe 1, 2, and 3, and all accesses are permitted, the six halfword clears target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

2. **Seed aliasing during stores.** If the factor-64 store changes the shared seed, the factor-32 destination still comes from the already retained second observation. The four large-factor destinations still use the first observation.

3. **Repeated initial writes.** If \(V=0\), its stores still occur at the specified positions. Matching final memory does not justify deleting repeated writes.

4. **Retained scratch value.** If scratch read 1 observes 3 and a later callee changes scratch to 9, the specified later field receives \(3\) shifted left by five, not \(9\) shifted left by five.

5. **Fresh scratch after clear.** If a callee changes scratch after clear 2, scratch read 2 observes the value actually available then. Its subsequent byte transfers and call arguments use that retained observation until superseded by the distinct third read.

6. **Changing shared selector.** If address-selector reads 2 and 3 observe different addresses, the two byte stores use their respective addresses plus 17. The later multiply-by-64 word read uses observation 3.

7. **Changing fixed word.** If the word at \(0x44\) changes between its first and second direct reads, the two calls receive their respective fresh observations.

8. **Rejected low-address store.** If address-zero writes are forbidden, execution may stop at the first reached such store. No successful return or entry into the tail is promised.

9. **Tail continuation.** With returning callees and successful accesses, tail execution continues indefinitely. Its selector is freshly read each iteration; stores after the first iteration contain zero despite changing call results.

## Uncertainties

The following remain **documented_only**:

- Application purpose and hardware interpretation.
- Completeness and fidelity of the recovered control flow.
- Exact ABI, pointer representation, byte order, and alignment requirements.
- Signed-overflow and signed-left-shift behavior.
- Missing shared-storage declarations and their access widths.
- Indirect dependency identities, signatures, side effects, and termination.
- Address validity, permissions, and special mapped-memory behavior.
- Aliasing among shared storage and calculated destinations.
- Ownership, lifetime, retention, and release across calls.
- Behavior of regions reported as removed or unreachable.

These gaps preclude a fully executable replacement specification. They do not justify suppressing unusual accesses or assuming stable globals.

## Evidence

**Established static evidence:** four explicit arguments; three separately ordered seed evaluations; the enumerated narrow-store sequences; five reset clears; the scratch and address-selector observation lifetimes; three direct fixed-word reads; indirect-call result dependencies; and an unconditional final cycle.

**Derived static consequences:** byte-selected destinations lie in 17–272; masked fixed-word displacements lie in 0–1,023; an unsigned 32-bit value shifted right by eighteen fits in fourteen bits; and the reached tail has no visible normal exit when calls return.

**Inferred intent:** initialization or reconfiguration of specialized external state. This is not established behavior.

**Evidence limitations:** the supplied material reports removed regions and overlapping shared symbols. No runtime execution, independent machine-level validation, or test result supports this contract.
