<!-- Trusted provenance: F-de1223c8c5bb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-de1223c8c5bb

## Purpose

F-de1223c8c5bb performs an extensive ordered sequence of indirect calls, memory reads, and narrow and word-sized writes, then enters an unconditional repeating call-and-byte-write cycle. The represented interface has no result value and no normal return path.

An application-level purpose is not established. Initialization or hardware-control intent is **inferred intent** only; neither interpretation permits replacing the represented accesses with a conventional initializer.

This contract describes execution prefixes conditionally: every operation requires that preceding accesses complete and preceding dependencies return. It does not guarantee that the terminal cycle is reachable.

## Interface

### Explicit inputs

| Input | Represented width | Use |
|---|---:|---|
| First scalar | 32 bits | Shifted left by 12 and supplied twice to the first indirect call. |
| Second scalar | 32 bits | Doubled numerically to obtain the initial byte-store address. |
| Address input | Apparent 32-bit address associated with 16-bit storage | Used both as a destination and as a numeric operand in scaled address calculations. |
| Halfword value | 16 bits | Stored repeatedly during the address-input write phase. |

The address input is not established to identify an array, allocation, or conventional output buffer. Multiplying its numeric value by two does not mean advancing one halfword.

Additional effective inputs include an incoming byte, incoming control-flow state determining the first call target, global and fixed-location contents, dependency results, and additional register-derived outputs without complete represented return conventions.

### Outputs, ownership, and errors

There is no represented status or returned object. Outputs consist of direct memory effects, calls, and dependency effects.

No direct allocation, release, ownership transfer, or retention operation is established. Dependencies have unknown ownership behavior; their arguments must not be assumed borrowed, consumed, retained, or released.

No checked error path or rollback is represented. Inaccessible destinations, invalid call targets, alignment faults, dependency failures, and nonlocal transfers have no established recovery behavior. Earlier effects remain part of the executed prefix.

Progress requires valid executable targets and accessible storage at every reached address, including low or zero addresses where used. Access rights, alignment, mappings, and lifetimes are not checked.

## Behavior

### Arithmetic and storage notation

The represented widths are 8, 16, and 32 bits, with some call results represented as 64-bit aggregates divided into low and high 32-bit portions.

Address arithmetic below uses the apparent 32-bit target interpretation: additions, multiplications, and left shifts retain their low 32 bits; byte and halfword stores retain their low 8 and 16 bits. This is not a portable-language overflow guarantee. Exact machine arithmetic remains **documented_only** where the representation uses signed-looking operations.

Unsigned right shifts introduce zeros. A 32-bit value shifted left by 16 has a zero low halfword, but need not be numerically zero. Masking to 30 bits before shifting must be preserved.

For distinguishing storage without assigning application semantics:

- **Seed global:** supplies three reads for the initial global-derived clearing sequence.
- **Clear-target global:** the supplied global labeled `_Reset`.
- **Scratch global:** the supplied global labeled `_NotUsed`.
- **Destination global:** the supplied global labeled `Reset_1`.
- **Fixed word:** the 32-bit storage at numeric address 68.
- **Publication global:** receives an unsigned dependency result shifted right by 18.

Global labels do not establish purpose, declared width, volatility, or independence from overlapping storage. Captures named below are contract notation, not extra interface arguments.

### Entry and preliminary calls

The first direct effect is a byte store of the incoming byte at twice the second scalar’s numeric value. It precedes the first indirect call.

The first call’s target depends on incoming control-flow state. Its two represented arguments are identical: the first scalar shifted left by 12.

Extensive ordered indirect-call phases follow. Many calls show no explicit arguments; that does not establish absence of implicit machine-state inputs. Repeated groups obtain a result and supply its fourfold-scaled value to a later call.

Interspersed byte stores write the incoming byte to dependency-derived addresses, principally results shifted left by three and, at one later point, a result shifted left by 23. Several stores are followed by calls receiving two identical 14-position-shifted forms of the relevant result. These calls and stores remain distinct effects.

A preliminary unsigned result controls the only represented conditional phase:

- A separate global word is captured before the associated byte store.
- The incoming byte is stored at the result shifted left by three.
- An additional call sequence executes exactly when the result’s low 30 bits are zero.

The additional sequence includes an explicit-zero call and a later call consuming the previously captured global word shifted left by two. Intervening calls do not justify rereading that global or assuming its backing storage stayed unchanged.

The condition accepts zero and values containing only either or both top two bits. It is not a whole-word zero test. After reconvergence, further calls and byte stores precede the halfword phase.

### Address-input halfword phase

Let \(P\) be the numeric address input and \(H\) the halfword input. The represented address copies retain \(P\); the following description is conditional on the actual calling convention supporting that represented data flow.

The phase comprises 18 halfword writes:

- \(H\) at \(2P\), followed by the low halfword of \(P\) shifted left by 15 at \(P\).
- Eight alternating pairs at \(128P\), then \(64P\).
- The first four writes at \(128P\) contain \(H\); the remaining four contain zero.
- The first write at \(64P\) contains the preceding 15-position-shifted halfword. The other seven contain the low halfword of \(P\) shifted left by seven.

These are scaled absolute destinations, not offsets from \(P\). No calls intervene within this concentrated write sequence.

### Three seed reads and clear 1

The seed global is read **three separate times before the first clearing store**, in this order:

| Capture | Subsequent use |
|---|---|
| First read, \(S_1\) | Retained for the later large-scale destinations. |
| Second read, \(S_2\) | Supplies the destination scaled by 32. |
| Third read, \(S_3\) | Supplies the destination scaled by 64. |

Six halfword zero stores then occur, ordered at:

\(64S_3,\ 32S_2,\ 1{,}048{,}576S_1,\ 524{,}288S_1,\ 1{,}048{,}576S_1,\ 524{,}288S_1\).

No dependency call separates these reads, but equality is not established: asynchronous mutation, mapped storage behavior, and representation fidelity remain unresolved. A single-seed description is valid only under an explicit external stability assumption.

**Clear 1** immediately follows these six stores: the clear-target global is assigned zero.

### Clears 2 and 3

Between **clear 1** and **clear 2**, four calls occur. Their represented arguments are, in order: four zeros, no explicit arguments, two zeros, and no explicit arguments. **Clear 2** follows the fourth call.

Between **clear 2** and **clear 3**, eight calls occur. They include:

- A four-zero call and a call producing a scalar.
- A call consuming that scalar shifted left by eight, zero, the unshifted scalar, and zero.
- Calls obtaining and forwarding further results, first alongside zeros and then with one result supplied twice alongside zeros.

**Clear 3** follows this eight-call group.

These are three separate writes after different execution prefixes. No dependency contract establishes that the clear-target global remains zero between them.

### Aggregate-fed halfword phase and clear 4

After clear 3, a long call-and-write phase consumes aggregate results as separate low and high words. High-word components shifted left by 16 supply successive address bases.

The direct halfword effects include:

- Stores at twice a base.
- Stores at a base plus its masked-low-24-bit value shifted right by 14.
- Stores directly at a base.
- Stores at 256 times a base.
- Stores at a dependency-produced offset plus 256 times a base.

Several stored halfwords are necessarily zero under the apparent 32-bit model because their values derive from already 16-position-shifted bases. Other values include an extracted bit shifted into the halfword’s top position and narrowed dependency results. Zero-valued contents do not eliminate the accesses or imply zero destinations.

The closing portion also forms a smaller address from a base’s masked low 24 bits, performs halfword writes involving that address and the original base, and issues four alternating zero stores at destinations scaled by 8,388,608 and 4,194,304 from the base shifted right by 16.

**Clear 4** occurs after those four final stores, not at the beginning of this aggregate-fed phase.

### Zero-address phase and clear 5

Following clear 4, seven calls consume arguments that are all zero under the represented local data flow. The explicitly zeroed working values are not represented as call results.

Twelve consecutive halfword zero stores then target numeric address zero. Their distinct represented expressions do not make them different destinations.

**Clear 5** occurs immediately after these twelve stores.

This is the fifth and final explicit clear of the clear-target global. Unknown dependencies and unresolved storage overlap prevent treating any two clears as interchangeable or promising that the global remains cleared afterward.

### Register-derived clearing and initial scratch assignment

After clear 5, calls produce an address and additional register-derived addresses. Sixteen halfword zero stores are distributed across successive groups, alternating between an address and its doubled numeric value. The incomplete result convention prevents deriving all these addresses from ordinary explicit returns alone.

The scratch global is then assigned zero, as the represented expression uses an explicitly zero working value. This establishes only the assignment at that point.

A substantial byte-selector and word-field phase follows before the first later read of the scratch global.

### Byte selectors, fields, and the first destination-global read

Many later writes use a byte read as an absolute destination selector. A selector byte \(b\) selects address \(b+17\), hence destinations 17 through 272 inclusive.

Selector-source addresses vary: some derive from retained byte values, dependency results, aggregate components, or larger computed bases. Written bytes include zero, low bytes of scaled results or word reads, and selected high-bit portions of retained words.

Repeated reads across unknown calls must remain fresh. Where one represented write requires both a selector read and a separate word read, their necessity is established, but their relative machine evaluation order is not.

Word accesses include computed fields at offset 20. Other byte fields occur at offsets 1, 17, and 28. Calls also receive addresses 12 bytes beyond computed word-addressed bases. No coherent object layout or minimum allocation follows from these patterns.

During this extended phase, the **first destination-global read** captures a value and writes zero at that value plus 17. Later calls use the capture, including shifted forms; after intervening calls, a byte is read at twice that capture plus one to select a further zero-write destination. This global read is not interchangeable with later destination-global reads.

### First scratch capture

After numerous calls and writes following the initial scratch assignment, a word field is written and the scratch global is read. Call this capture \(N_1\).

Seven intervening calls precede a word store of \(N_1\) shifted left by five at a dependency-selected destination plus 20.

The stored value depends on the captured read, not the earlier zero assignment and not a fresh read at store time. Dependencies may have modified the global before capture.

### Byte-field transition and two fixed-word reads

Later, a computed byte field at offset 17 receives **8**. The next call consumes a newly read fixed word as one argument.

Four further calls intervene before the same byte field receives **5**. The following call independently reads the fixed word for another argument.

Thus the fixed word is read twice for two different calls, with unknown calls and the 8-to-5 field transition between them. The second argument value must not be replaced with the first capture.

Additional word and byte operations follow, including word-pair reads and calls receiving a position 12 bytes beyond a computed base.

### Scratch clear, second capture, and two later destination-global reads

After another byte write using a retained word shifted right by 22 and further calls, the scratch global is explicitly cleared.

Five calls follow, then a dependency-selected word field is cleared. Only afterward is the scratch global read again. Call this unsigned capture \(N_2\); it is not established to be zero.

After five more calls, the **second destination-global read** selects a byte destination at its value plus 17. That destination receives the low byte of \(N_2\). Subsequent calls consume \(N_2\) shifted left by two and, separately, shifted right by six.

After those calls, the **third destination-global read** produces a fresh capture \(R_3\). A byte at \(R_3+17\) receives the low byte of \(N_2\) shifted right by 22.

Five intervening calls precede a word read at \(64R_3\). The resulting word \(W\) is stored at \(4W+20\).

A **fresh third scratch read**, \(N_3\), then supplies a destination base scaled by 33,554,432. After five calls, \(W\) is stored at \(33{,}554{,}432N_3+20\).

Neither \(N_2\) nor \(N_3\) may be replaced with zero, \(N_1\), or each other. Likewise, \(R_3\) is the retained third destination-global capture, not a reread at the later word access.

### Third fixed-word read and computed-plus-68 read

Following further calls and selector writes, an unsigned dependency result \(Q\) supplies a destination \(8Q+20\). The fixed word is freshly read and stored there. This is the **third fixed-word read** identified here.

The function retains \(4Q\) and separately derives \((Q\text{ masked to 30 bits})\) shifted right by 20. After intervening calls, a word is read at that derived value **plus 68** and written to another computed field at offset 20.

This computed-plus-68 access is distinct from the fixed-word read. It addresses numeric 68 only when its derived component is zero.

### Publication and terminal cycle

Further selector updates and calls precede assignment of an unsigned dependency result shifted right by 18 to the publication global. Its assigned value is therefore at most 16,383. Subsequent unknown calls may change the storage.

Additional word-field writes lead to the terminal cycle. Before entry, a dependency result is shifted left by two, a byte is read at numeric address 1, and the shifted result’s low byte is stored at that selector plus 17.

Each repetition has five calls, a fresh selector read at address 1, a byte write at selector plus 17, and five further calls. The byte value is the low byte of a retained unsigned value shifted right by 22.

Initially, that retained value is the pre-loop shifted result. At each repetition’s end it is explicitly set to zero, while a separate call-fed working value is updated. Consequently, terminal byte updates after the first repetition contain zero.

The first repetition’s initial call-target basis differs from the basis retained for later repetitions. Calls may modify the selector byte at address 1, changing future destinations. There is no represented exit test.

## Side effects

Direct effects include byte, halfword, and word reads and writes; five explicit clear-target assignments; two scratch assignments and three later scratch reads; separated destination-global reads; separated fixed-word reads; and potentially unbounded calls and byte writes.

Repeated stores are observable operations, not merely final contents. Aliasing may make writes affect later reads, globals, or mapped devices.

No atomicity, synchronization, reentrancy, interrupt-safety, or concurrency guarantee is established.

## Dependencies

F-de1223c8c5bb is the only authoritative opaque function ID supplied. The indirect dependencies have no supplied opaque IDs and remain **documented_only: unresolved indirect dependencies**. No invented stable identities are assigned.

Their represented interfaces range from no explicit arguments to four, with results used as scalars, pointers, aggregate halves, or additional register outputs. Similar call patterns do not establish identical targets or semantics.

Termination, global preservation, implicit inputs, memory ownership, and failure behavior are unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry ordering:** the initial byte store precedes the first call, whose two represented arguments are identical 12-position-shifted values.

2. **Branch boundary:** results 0, 1,073,741,824, 2,147,483,648, and 3,221,225,472 enter the additional preliminary sequence; result 1 skips it.

3. **Halfword truncation:** an odd address input produces 32,768 for its 15-position-shifted halfword; an even input produces zero.

4. **Distinct seed captures:** if the three seed reads yield 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

5. **Scratch mutation:** if \(N_1=3\), its later shifted word value is 96. If calls after the scratch clear produce \(N_2=4{,}194{,}305\), the two described byte values are 1 and 1; the right-by-six argument is 65,536. Neither follows from the clear alone.

6. **Independent later scratch read:** if \(N_3=2\), its selected word destination is 67,108,884, regardless of \(N_2\), absent aliasing effects on the execution prefix.

7. **Destination-global freshness:** if the second and third destination-global reads yield 4 and 9, their byte destinations are 21 and 26. The subsequent word read uses address 576 from the retained third capture.

8. **Fixed versus computed access:** if the masked-and-shifted component is 3, the later word read is at address 71, not 68.

9. **Terminal progression:** if all dependencies continue returning, there is no normal return; terminal byte updates after the first repetition contain zero, while destinations may still change.

## Uncertainties

The following remain **documented_only**: application purpose; boundary and representation fidelity; exact ABI and implicit results; dependency identities; target arithmetic details; endianness; alignment and mappings; global declaration widths and overlap; asynchronous storage behavior; ownership and lifetime; faults and nonlocal transfers; and concrete reachability of the terminal cycle.

No stability assumption is established for repeated global reads, even without intervening calls. No unknown callee is assumed to preserve globals or own or release memory.

## Evidence

Established static evidence consists of the supplied represented control flow, explicit access widths, arithmetic transformations, distinct read occurrences, ordered assignments, call boundaries, low-30-bit condition, five clear-target assignments, and unconditional terminal cycle.

Comments, labels, and prior prose are not authoritative evidence of intent. Arithmetic consequences are conditional on the stated apparent 32-bit target interpretation.

No implementation access, independent binary inspection, runtime execution, or tests have been performed.
