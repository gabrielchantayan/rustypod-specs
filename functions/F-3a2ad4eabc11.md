<!-- Trusted provenance: F-3a2ad4eabc11; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3a2ad4eabc11

## Purpose

F-3a2ad4eabc11 performs an ordered sequence of indirect calls, shared-storage observations, and byte-, halfword-, and word-sized writes, followed by an unconditional repeating phase. No normal return is represented.

A domain-level purpose is not established. Clearing and control-state manipulation are plausible interpretations, but neither symbolic storage labels nor unusual address calculations establish hardware semantics.

This contract describes the supplied static representation. It distinguishes explicit operations, arithmetic consequences conditional on represented widths, and unresolved behavior. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use in the supplied body. |
| Second argument | 32-bit opaque value | No explicit use in the supplied body. |
| Third argument | Pointer to 16-bit storage in a represented 32-bit address domain | Direct halfword destination and numeric source for scaled addresses and arguments. |
| Fourth argument | 16-bit value | Source of repeated early halfword stores. |

The first two arguments’ apparent nonuse does not establish that their incoming machine state is irrelevant to indirect dependencies.

The third argument is not an established contiguous output buffer. Multiplying its numeric address produces many destinations; a valid two-byte allocation alone is insufficient.

Additional inputs include incoming return-link state, an incoming byte used by an early store, an incoming 32-bit quantity used in a shifted argument, shared storage, and primary and secondary dependency-result channels.

### Result, errors, and preconditions

There is no established returned value, checked-error result, validation branch, or successful completion path. If the finite prefix completes and all subsequent calls return, execution repeats indefinitely.

Continued execution requires every reached call target and memory access to be valid in the actual environment. This includes low numeric addresses, scaled addresses, and destinations obtained through unresolved secondary-result channels. Alignment, mapped-memory requirements, fault delivery, and recovery are documented_only.

### Widths and naming

Bytes, halfwords, and words mean 8, 16, and 32 bits respectively. Some dependency results are represented as 64 bits split into low and high 32-bit portions. Offsets are byte offsets.

The following descriptive names identify observations, not proven object types:

- **Scale-base shared location:** early source of scaled halfword destinations.
- **Clear-control shared location:** target of explicit zero assignments.
- **Shared payload location:** initially assigned a calculated zero, observed later, cleared again, and observed twice afterward.
- **Global address-selector location:** supplies address-like values directly, without an intervening unsigned-byte load.
- **Status shared location:** receives a narrowed dependency result.
- **Fixed word location:** word source at numeric address 0x44.

Exact declared widths and overlap among named shared locations are not established. A value’s use in a 32-bit calculation does not independently establish its underlying storage width. Endianness, atomicity, and alignment enforcement are also unresolved.

Arithmetic consequences below assume the represented 32-bit bit-vector operations are accurate. Signed shifts and multiplications do not independently establish portable overflow behavior.

## Behavior

### Ordering and observation rules

The finite prefix precedes an unconditional loop. Calls and accesses retain their represented order. Equal repeated stores are separate events; they cannot be collapsed merely because ordinary RAM would retain the same final value.

Unknown dependencies may alter globals or memory. A retained observation remains the previously captured value in the represented data flow; a later explicit reload is a separate observation. Neither may be replaced by an earlier zero assignment or merged with another load.

Where an expression supplies both a source load and an address-selector load without an explicit intervening assignment, their finer machine-level evaluation order is not independently established. The accesses and their position relative to surrounding calls remain material.

### Opening calls and argument-derived halfword stores

The first indirect target depends on incoming return-link state. Later targets are formed from represented continuation locations and fixed displacements.

Repeated opening groups obtain a result, shift it left by two, and pass it onward. One early group instead writes the incoming byte to the address obtained by shifting a result left by three, then passes two copies of that result shifted left by fourteen. Resource allocation or ownership is not established by these patterns.

Let **P** be the third argument’s numeric address and **H** the fourth argument. Calls preceding the first concentrated halfword phase receive twice P and the additional incoming quantity shifted left by four.

The ensuing stores are:

- H at twice P, followed by the low 16 bits of P shifted left by fifteen at P.
- Eight alternating pairs at 128 times P and 64 times P.
- At 128 times P, the first four stores write H and the next four write zero.
- At 64 times P, the first store writes the low 16 bits of P shifted left by fifteen; the next seven write the low 16 bits of P shifted left by seven.

These are numeric address transformations, not ordinary element offsets. Under an even-address assumption, truncating P shifted left by fifteen to a halfword yields zero; this does not make its destination zero.

### Early shared observations and clearing trace

The scale-base shared location appears in three read expressions before the associated stores:

1. One observation is retained for four later halfword clears.
2. Another supplies the destination scaled by 32.
3. Another supplies the destination scaled by 64, which is cleared before the destination scaled by 32.

The four later clears use the first retained observation, alternating scales of 1,048,576 and 524,288 twice. No call intervenes among these read expressions, but their equality is not independently guaranteed by a shared-storage contract.

The supplied body establishes **five** explicit zero assignments to the clear-control shared location:

| Event | Placement |
|---|---|
| C1 | After the six scale-base-derived halfword clears and before a four-zero-argument call. |
| C2 | After the following four-call group, including a call with two explicitly zero-valued arguments, and before another four-zero-argument call. |
| C3 | After the next call-mediated transformation group and before split-result processing begins. |
| C4 | After the long split-result halfword phase and its final scaled halfword clears; before the zero-valued call/calculation phase. |
| C5 | Immediately after the twelve literal-zero-derived halfword stores; before further dependency-derived clearing. |

These are clearing events, not guarantees that the location remains zero. Storage width and hardware meaning are unresolved.

The feedback requests six such assignments, but a sixth assignment to this location is not present in the supplied body. Assignments to the shared payload location are distinct evidence and cannot be counted as additional clear-control writes without establishing aliasing.

### Split-result transformations and zero-derived accesses

The next long region separates dependency results into low and high halves, forwards them to later calls, and uses high halves in shifted address calculations.

Recurring halfword destinations include:

- Twice an address-like quantity.
- That quantity plus its low 24 bits shifted right by fourteen.
- 256 times the quantity.
- The latter scaled destination plus an additional dependency result.

Several address-like quantities originate from a 32-bit value shifted left by sixteen. Their low sixteen bits are therefore zero under the represented arithmetic. Truncating them, or further left-shifted forms, to a halfword yields zero without eliminating the corresponding address or store.

After C4, explicitly zeroed working quantities remain zero through the represented calculations. The ensuing twelve halfword stores all reduce to numeric address zero with value zero. They precede C5 and must not be repaired into accesses to a presumed buffer.

Subsequent clearing uses dependency-returned destinations: one primary-result destination receives clears at twice its value and at its value; later groups similarly use secondary-result channels. Their production and validity remain unresolved.

### Shared payload: complete observation sequence

Following the secondary-result clearing groups, the shared payload location receives a calculated zero. This is separate from C1–C5.

Its meaningful subsequent observations are:

| Observation | Ordering and use |
|---|---|
| Early retained payload | Much later, after the long byte-update region and additional word and byte operations, a fresh read follows a word store derived from a split result. This payload is retained across calls and supplies a later word-store value shifted left by five. |
| Second payload clear | After further calls, record-oriented accesses, and byte updates, the shared payload location is explicitly assigned zero again. |
| Later retained payload | Calls and a dependency-derived word clear intervene after that assignment. A fresh payload read is then retained across calls. It supplies a byte-store value, shifted call arguments, and a later byte-store value obtained by shifting right by twenty-two. |
| Later fresh payload | After further calls, a retained global selector supplies a word read, followed by a self-derived word store. Only then is the shared payload location freshly read again. Multiplication by 33,554,432 derives a destination base retained across more calls; a word is subsequently stored at that base plus 20. |

The last two observations are distinct. The first supplies retained data; the second supplies a destination calculation. Neither is established to equal zero or the other observation.

The value stored through the last destination is the previously loaded selector-derived word, not the newly observed payload.

### Byte-selected updates and direct global selection

The long byte-update region repeatedly reads an unsigned byte from a derived address at offset 1, uses it as a numeric selector, and stores a byte at selector plus 17. Such selected destinations lie within 17–272 inclusive.

Stored values include zero, low bytes of shifted results, and low bytes of 32-bit loads at derived offset 4. Address calculations sometimes advance by eight, but changes in scale, dependency results, and secondary-result channels prevent interpretation as one uniform array traversal.

The global address-selector location is a separate mechanism. Its three reads are not constrained to unsigned-byte values:

| Observation | Retention and use |
|---|---|
| First global selector | Read during the long byte-update region, then used directly for a zero byte store at its value plus 17. The captured value survives calls, supplies repeated and scaled call arguments, and later supplies the address for an unsigned-byte load at twice that captured value plus 1. |
| Second global selector | Freshly read after the second payload clear and the later retained-payload observation. Its value directly selects a byte destination at plus 17; the stored byte comes from the retained payload. This observation is not reused as the third observation. |
| Third global selector | Freshly read after further calls. Its value plus 17 receives the low byte of the retained payload shifted right by twenty-two. The selector is then retained across calls and supplies a word-load address at 64 times its captured value. |

The word loaded through the third selector subsequently supplies both a word-store value and its destination: four times that word plus 20.

The 17–272 range applies only to destinations selected by unsigned-byte loads. It does not constrain direct global-selected stores, direct offset stores, or arbitrary dependency-derived destinations.

### Word updates, records, and the fixed word source

Word stores frequently target scaled destinations at offset 20. Their values include zero, retained observations, and shifted address-like quantities. Some intervening word reads feed later calls or stores.

Visible layout fragments include:

| Fragment | Established accesses |
|---|---|
| Word-oriented record | Word reads at offsets 0 and 4; address at offset 12 passed to a dependency. |
| Direct byte-bearing base | Byte stores at offsets 17 and 1, in that order in paired updates. |
| Derived word-bearing destination | Word accesses at offset 20. |
| Additional scaled base | Byte store at offset 28. |

These fragments may alias and do not establish allocated object sizes.

The fixed word location at numeric address 0x44 has four ordered late observations:

1. A retained base receives byte value 8 at offset 17. The first fixed-location word read supplies an argument to the following call.
2. Intervening calls execute. The same retained base receives byte value 5 at offset 17. A fresh fixed-location word read supplies an argument to the next call.
3. Much later, after further calls and memory operations, another fresh word read at 0x44 supplies a word store at eight times a dependency result plus 20.
4. A derived offset is retained across more calls. A word read at numeric address 0x44 plus that offset supplies a later word store at four times another dependency result plus 20.

The offset in the fourth observation is the dependency result’s low 30 bits shifted right by twenty, giving 0–1023 under the represented unsigned width. It is a byte offset, not a word index. Alignment is not guaranteed.

The indexed read must not be assumed to alias the fixed-location read. Even when the offset is zero, it remains a later observation after intervening calls.

### Status and final repeating phase

Near the end, an unsigned 32-bit dependency result is shifted logically right by eighteen and stored in the status shared location. Its represented value is at most 16,383. A later argument shifts that retained narrowed value right by nineteen and is therefore zero. Another result is narrowed similarly later.

Further calls and word updates precede the loop. Explicit zero-valued state makes several late selector reads address numeric location 1.

Immediately before repetition, a fresh byte read at address 1 selects a destination at plus 17. That destination receives the low byte of a dependency result shifted left by two. The shifted result also initializes a retained store-value source.

Each loop iteration:

- Makes an initial call using a retained shifted result and a selector-derived argument.
- Executes further calls before freshly loading the byte at numeric address 1.
- Writes the low byte of the retained store-value source shifted right by twenty-two to selector plus 17.
- Executes another call group and obtains the shifted result for the next iteration.
- Sets the retained store-value source to zero.

Consequently, every iteration after the first explicitly writes zero. The destination may change because the selector is freshly loaded each time. There is no termination condition.

## Side effects

Explicit writes reach argument-derived, shared-derived, dependency-derived, and literal-zero-derived addresses. Calls may observe earlier writes and modify storage before later observations.

No explicit allocation, release, retain, ownership transfer, rollback, synchronization, or logging operation is established. Dependencies may nevertheless perform such operations. Ownership and lifetime across calls are documented_only.

Partial execution may leave preceding stores and dependency effects visible. No transactional or recovery guarantee is represented.

## Dependencies

**F-000000000001** is an opaque discussion identifier for unresolved indirect dependency sites, not a verified identity for one shared implementation.

Its sites include return-link-derived and continuation-derived targets, calls with shifted or zero-valued arguments, primary 32-bit results, split 64-bit results, and uses of secondary-result channels.

No separate dependency implementation or contract is supplied. Calling conventions, result validity, global preservation, memory ownership, failure signaling, reentrancy, and eventual return are documented_only. A returned call does not automatically mean success.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Repeated writes:** If the initial destinations are valid, 128 times P receives four H stores followed by four zero stores, interleaved with eight stores at 64 times P. Keeping only final values loses established events.

2. **Payload freshness:** If a dependency changes the shared payload location after its second clearing, the later retained read observes the changed state under ordinary memory semantics. A subsequent fresh payload read may differ and must independently determine the scaled word destination.

3. **Retained payload:** If calls change shared payload storage after the later retained read, its already captured value still supplies the documented byte values. It is not implicitly reloaded.

4. **Global selector versus byte selector:** An unsigned-byte selector of 42 selects numeric address 59. A direct global-selector observation of 0x1000 instead selects 0x1011; the byte-selector range does not apply.

5. **Third selector retention:** If the global address-selector location changes after its third observation, the later word read still uses 64 times the captured selector in the represented data flow.

6. **Fixed word freshness:** If dependencies change the word at 0x44 between the two call-argument observations, the arguments may differ. The much later store-source observation is independent again.

7. **Indexed word boundary:** A derived offset of zero makes the indexed read address 0x44, but does not make its value equal an earlier read. An offset of one selects 0x45, whose alignment validity is unresolved.

8. **Clearing trace:** Reaching all five established clear-control events requires five distinct assignments at C1–C5. Intervening dependency writes are not suppressed by those assignments.

9. **Low-address prerequisite:** If address zero cannot accept a halfword store, execution cannot normally pass the twelve zero-derived stores. No checked-error return is established.

10. **Narrowing and repetition:** An unsigned result of 0xFFFFFFFF shifted right by eighteen becomes 0x3FFF; shifting that result right by nineteen yields zero. Once the loop completes its first iteration, later explicit loop byte stores write zero to freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- High-level purpose and hardware interpretation.
- Complete calling convention and hidden inputs.
- Dependency identities, contracts, and secondary-result provenance.
- Machine-level overflow and signed-shift semantics.
- Shared-storage widths, overlap, volatility, atomicity, and alignment.
- Validity of low and scaled numeric addresses.
- Ownership, lifetime, and concurrency requirements.
- Fault, interruption, and nonreturning-call behavior.
- Effects of unavailable control-flow regions.
- Existence or placement of a sixth clear-control assignment; only five appear in the supplied body.
- Fidelity of the represented unconditional loop to the complete executable.

## Evidence

**Established static evidence:** four explicit arguments; indirect calls; byte, halfword, and word accesses; split-result handling; five explicit clear-control assignments; distinct retained and fresh shared-payload observations; three direct global-selector observations; repeated fixed-word observations; and an unconditional final loop.

**Derived static consequences:** unsigned-byte-selected destinations span 17–272; twelve zero-derived halfword stores target address zero; the indexed fixed-word offset spans 0–1023; unsigned right-shift-by-eighteen results fit fourteen bits; and the loop’s retained store-value source becomes zero after its first iteration.

**Inferred intent:** clearing, initialization, and control-state manipulation are plausible but unproven.

**Verification limit:** static analysis only. No runtime tests, observed execution traces, dependency implementations, or independent machine-level validation are available.
