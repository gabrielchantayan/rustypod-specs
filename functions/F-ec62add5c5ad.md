<!-- Trusted provenance: F-ec62add5c5ad; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ec62add5c5ad

## Purpose

F-ec62add5c5ad performs a stateful sequence of unresolved dependency calls, calculated memory accesses, and shared-storage updates, followed by an unconditional repeating phase.

Its application-level purpose is not established. Initialization or device-control intent is plausible **inferred intent**, but neither storage labels nor repeated writes establish peripheral, interrupt, reset, or operating-system semantics.

This contract describes **established static evidence** in the supplied representation. It does not establish a portable executable replacement: incoming machine-state values, incomplete dependency interfaces, overlapping storage, and recovery omissions remain material limitations.

## Interface

### Explicit inputs

| Input | Represented width or layout | Established use |
|---|---|---|
| First argument | 32 bits | No explicit consumption is visible. |
| Second argument | 32 bits | No explicit consumption is visible. |
| Third argument | Address of 16-bit storage, manipulated as a 32-bit quantity | Supplies dependency arguments, calculated write destinations, and address-derived data. |
| Fourth argument | 16 bits | Supplies repeated halfword writes. |

The third argument is not established as an array, descriptor, or conventional output buffer. Multiplication of its numeric address must not be interpreted as ordinary indexing.

Absence of explicit uses of the first two arguments does not prove that they are irrelevant to the executable. The calling convention and unresolved call interfaces are incomplete.

### Implicit inputs

Execution also depends on:

- An incoming link-related machine value that determines the first call target.
- An incoming 8-bit machine value used in calculated byte stores.
- Dependency results, including represented 64-bit results consumed as separate low and high 32-bit components.
- Secondary register results not established as conventional return values.
- Shared storage and memory at dependency-derived, input-derived, and low numeric addresses.

### Outputs, completion, and errors

No explicit return value or normal return is visible. Outputs consist of dependency interactions and memory effects.

If the final loop is reached and dependencies and accesses continue normally, execution repeats indefinitely. A dependency may instead fail to return, trap, or transfer control; a memory access may fault. No structured error result, rollback, cleanup, or recovery path is visible.

### Preconditions and ownership

No null, range, alignment, or bounds checks are visible. Execution requires a platform on which each reached call and access has defined behavior. Address zero is not established as either valid or inaccessible.

No ownership transfer, allocation, retention, or release is established for the third argument or calculated addresses. Dependency ownership and lifetime effects are **documented_only**. Dependencies must not be assumed to preserve globals or passed memory.

## Behavior

### Widths and notation

Bytes, halfwords, and words are represented as 8, 16, and 32 bits. Byte and halfword writes retain the low 8 and low 16 bits respectively. Explicit unsigned right shifts are logical.

Address calculations and many left shifts use represented signed 32-bit operands. Overflow, address wrapping, and pointer conversion semantics are unresolved. Arithmetic consequences that require 32-bit bitvector behavior are conditional on that interpretation.

The following labels identify storage roles, not recovered identities or guaranteed disjoint objects:

| Contract label | Role |
|---|---|
| Preliminary word | Shared 32-bit value captured near the masked branch. |
| Scale word | Shared word used for six scaled halfword destinations. |
| Cleared region | Shared storage repeatedly assigned zero. |
| Working word | Shared word assigned zero, subsequently reloaded and used in calculations. |
| Shared selector | Shared storage whose numeric value selects later byte destinations and a word-read address. |
| Extraction word | Shared word receiving a dependency result shifted right by 18. |

Aliasing between these roles, calculated destinations, or dependency-visible storage is unresolved. The read width of the shared selector is not established by its conversion to a 32-bit numeric value.

### Preliminary calls and masked branch

Execution starts with an indirect call derived from incoming machine state. A lengthy sequence of further unresolved calls follows, with targets derived from location-like values and displacements.

Visible argument relationships include dependency results shifted left by two, an unshifted result paired with that transformation, two equal arguments shifted left by fourteen, and explicit zeros.

Several boundaries include a byte store of the incoming byte to a dependency result shifted left by three. A later store instead uses a twenty-three-bit shift. These accesses occur between calls and cannot be combined merely because their values repeat.

At the preliminary decision:

- A call supplies an unsigned 32-bit result.
- The preliminary word is read and captured.
- The incoming byte is stored through the result shifted left by three.
- The optional block is selected when the result’s low 30 bits are zero.

The preliminary-word read therefore occurs **before the byte store and on both branch outcomes**. If the store aliases that word, it occurs after the capture.

The optional block begins with a zero-argument-value interaction. Later calls consume the captured preliminary word shifted left by two, not a fresh read after the optional calls. Those calls may modify shared storage without changing this represented captured value.

The skipped and entered paths continue into later interactions. No success or error meaning is established for either outcome.

### Third-argument write sequence

Let **P** be the incoming third argument’s numeric address and **V** the fourth argument. Saved address copies remain equal to P in the represented dataflow despite intervening calls.

Before the writes, dependency arguments include doubled copies of P and a copy scaled by 64. The following halfword writes then occur without an intervening visible dependency call:

| Position | Destination | Data |
|---|---:|---|
| Initial write | 2P | V |
| Next write | P | Low 16 bits of P shifted left by 15 |
| Pair 1, first write | 128P | V |
| Pair 1, second write | 64P | Low 16 bits of P shifted left by 15 |
| Pairs 2–4, first write | 128P | V |
| Pairs 2–4, second write | 64P | Low 16 bits of P shifted left by 7 |
| Pairs 5–8, first write | 128P | Zero |
| Pairs 5–8, second write | 64P | Low 16 bits of P shifted left by 7 |

Each pair represents two separate ordered accesses. No original halfword at P is read to obtain these data values.

### Scale-word reads and calculated halfword phases

The scale-word phase distinguishes captured and freshly read values:

- An initial read captures the scale word.
- Another read forms the retained destination scaled by 32.
- Another read forms the first store destination, scaled by 64.
- Zero is written at that scale-64 destination, then at the retained scale-32 destination.
- The initial capture supplies four further zero-store destinations, alternating scales 1,048,576 and 524,288 twice.

No dependency call separates these reads and six writes. Their storage identity and stability under external mutation remain unresolved; the representation does not establish one common snapshot for every destination.

The cleared region is then assigned zero repeatedly at distinct boundaries separated by dependencies. Calls consume explicit zeros, prior ordinary results, and low/high components of represented wide results.

Later halfword accesses include:

- Doubled destinations.
- A base plus its low 24 bits logically shifted right by fourteen.
- Destinations scaled by 256, with and without a dependency-derived displacement.
- Destinations derived from secondary register results.
- Repeated writes to the same destination.

Several bases are formed from a 32-bit result component shifted left by sixteen. Under 32-bit bitvector interpretation, their low sixteen bits are zero, so some subsequent narrowed data transformations are zero. That does not remove the accesses or their ordering.

A later phase explicitly uses retained zeros in its address calculations and performs multiple halfword stores at numeric address zero. These are not null checks. Subsequent phases also write zero through dependency-derived and secondary-register-derived addresses.

The working word is assigned zero before the extensive byte-selected phase. Its later reads are distinct observations, not permission to substitute that earlier zero indefinitely.

### Byte-selected destinations and word accesses

A recurring operation reads an unsigned byte from a calculated selector address and writes a byte at the selector’s numeric value plus 17. Such destinations range from 17 through 272 inclusive.

The selector is a byte value, not a full-width pointer loaded from a pointer field. A selector read returning 127 selects numeric address 144.

The extensive middle sequence alternates these accesses with dependencies. It includes:

- Word reads at displacement 4 and calculated positions advanced by 8.
- Selector reads at scaled positions plus 1.
- Byte writes carrying a word’s low byte, zero, or a high-bit extraction.
- Word writes at displacement 20 from differently scaled bases.
- Retained word captures used across subsequent calls.
- Fresh selector reads before later writes, including reads using an earlier selector scaled by two or four.

Recurring displacements do not establish one coherent record layout. For accesses whose store expression contains both a word read and a selector read, both supply that store; the supplied representation does not independently establish their relative machine-level read order.

A shared-selector read occurs during this sequence. Its captured numeric value selects a zero-byte destination at displacement 17 and supplies later dependency arguments. After further calls, a byte is read at twice that captured value plus 1, selecting another zero-byte destination. That byte read is not a reread of the shared-selector storage.

### Working-word captures and shared-selector reloads

The later shared-storage behavior has several separate snapshots:

**First working-word reload.** After a calculated word store, the working word is freshly read. Subsequent calls occur before its captured value, shifted left by five, is written to another calculated word destination. The earlier zero assignment does not establish this captured value: dependencies or aliases may have changed it.

**Second zero assignment and reload.** Later, the working word is explicitly assigned zero again. Dependencies execute, a calculated word destination receives zero, and only then is the working word freshly read. This capture supplies a low-byte write and dependency arguments containing left shifts and a logical right shift by six.

**Shared-selector reads around those uses.** After the second working-word capture and further calls, the shared-selector storage is read to choose the destination for that capture’s low byte at displacement 17. Following another dependency sequence, the shared selector is read again. This fresh selector chooses the destination for the captured working word shifted right by twenty-two and narrowed to a byte.

After more calls, a word is read at **64 times the second captured selector**. This uses the retained selector, not a third shared-selector read. The loaded word is written to its own numeric value scaled by four plus 20.

The working word is then freshly read again and scaled by 33,554,432 to retain a later word-store base. Following calls, the previously loaded word is written at that base plus 20.

Thus, working-word data, shared-selector snapshots, and the word loaded through a selector-derived address have separate lifetimes. A later dependency mutation does not retroactively change a captured value, but it may affect any later fresh read.

### Retained bases and reads at numeric address 68

Another phase retains a dependency-derived word-address base. Selector bytes at that base plus 1 are reread across dependency calls.

A word at the retained base is loaded and shifted left by ten. A byte value of 8 is then written at the retained base plus 17. The ensuing dependency call consumes the shifted word, a **fresh 32-bit read at numeric address 68**, and the shifted word again.

After several calls, including one whose result is retained, the same retained-base-plus-17 destination receives 5. The next call consumes the intervening result shifted left by two and **another fresh word read at address 68**. The two address-68 observations need not agree.

Later, after additional calculated reads, stores, and calls, a third direct word read at address 68 supplies a word store at eight times a dependency result plus 20.

That dependency result’s low 30 bits are also logically shifted right by twenty, producing a value from 0 through 1,023. After further calls, a word is freshly read at that value plus 68 and copied to a calculated word destination. This address ranges from 68 through 1,091. When the extraction is zero, this is another address-68 read, not reuse of any earlier capture.

Other established effects include paired byte stores at displacements 17 and 1, a byte store at displacement 28, and word reads from calculated bases and their displacement-4 positions. Their broader layout semantics remain unresolved.

### Late extraction and final loop

A late unsigned 32-bit dependency result is shifted right by eighteen. The resulting value, ranging from 0 through 16,383, is written to the extraction word and passed repeatedly to dependencies. Its logical right shift by nineteen is necessarily zero.

During this region, selector bytes are read at numeric address **1** at separate points across calls and used for zero-byte destinations at selector plus 17. A retained selector also supplies a later calculated word write. Another dependency result undergoes the same eighteen-bit extraction without a visible store to the extraction word.

Immediately before the final loop:

- A dependency result shifted left by two becomes the current shifted value.
- An unsigned byte is read at numeric address 1.
- The current shifted value’s low byte is written at that selector plus 17.
- A separate retained copy of the initial shifted value is preserved for the loop’s high-bit-derived byte.

Each iteration has two call groups separated by a selector refresh and byte write.

The **first group** starts by consuming the current shifted value and the **retained selector shifted left by eighteen**. The selector is from the preceding read: before the loop for iteration one, and from the preceding iteration thereafter. There is no fresh selector read immediately before this call. Four further calls follow; the last supplies a result.

The selector byte at numeric address 1 is then freshly read. It selects the byte-write destination at selector plus 17 and is retained for the next iteration’s first group. The written byte is the retained initial shifted value logically shifted right by twenty-two, narrowed to eight bits.

The **second group** begins by forwarding the first group’s final result shifted left by two. Four more calls follow. The last result, shifted left by two, becomes the next iteration’s current shifted value. The separate high-bit-data retention is explicitly replaced by zero.

Consequently, only the first iteration’s internal byte write can carry nonzero high-bit-derived data. Later corresponding writes supply zero, while current shifted dependency results and freshly read selectors continue evolving. No visible exit condition exists.

## Side effects

Established effects include unresolved calls; byte, halfword, and word accesses; repeated shared-storage updates; fresh shared-storage reads; and accesses at zero and other low numeric addresses.

Represented store and call boundaries matter. In particular:

- Captures are not fresh reads.
- Fresh reads cannot be replaced by earlier zero stores or snapshots.
- Repeated writes remain separate accesses.
- Dependencies may change globals, selector bytes, address-68 contents, or passed memory.

Endianness, atomicity, device semantics, concurrency safety, reentrancy, and ownership effects are **documented_only**. The represented sequence does not establish hardware memory-ordering guarantees.

## Dependencies

No called target has a resolved independent identity in the supplied dependency map.

| Opaque ID | Documentation role | Established interaction |
|---|---|---|
| F-U001 | Entry-call role | Indirect target depends on incoming link-related machine state. |
| F-U002 | Remaining unresolved call roles collectively | Consume explicit values and supply results used by subsequent calls and memory accesses. |

F-U002 is a collective documentation label, not a claim that its call sites identify one function. Visible calls supply zero through four explicit arguments, but complete prototypes are unresolved. Wide results and secondary register values further limit interface recovery.

No dependency is assumed to preserve globals, preserve memory, own or release resources, or return normally.

## Acceptance examples

These examples are conditional static expectations. **No runtime tests have been performed.**

1. **Unconditional preliminary capture.** Whether the branch result is 0x40000000 or 0x40000001, the preliminary-word read precedes the result-derived byte store. The first result enters the optional block; the second skips it.

2. **Captured preliminary data.** If the preliminary capture is 3 and optional calls later change that storage to 9, the capture-derived argument remains 12, assuming the represented shift is valid. It is not 36.

3. **Third-argument writes.** With P = 0x1000, V = 0x1234, valid destinations, and nonoverflowing arithmetic, the first destinations are 0x2000 and 0x1000. Eight pairs then target 0x80000 followed by 0x40000. The first four writes to 0x80000 carry 0x1234; the last four carry zero. The narrowed shifted address-derived data are zero.

4. **Reload after clearing.** If a dependency changes the working word after its zero assignment but before a documented reload, subsequent capture-derived behavior uses the changed value.

5. **Fresh shared selector.** If the two late shared-selector reads produce 32 and 48, their displacement-17 writes target 49 and 65. The subsequent selector-derived word read uses address 3,072, from the second captured selector.

6. **Distinct address-68 observations.** If address 68 contains 7 after the byte-8 store and 11 after the later byte-5 store, the corresponding calls consume 7 and 11 respectively.

7. **Extraction boundary.** A late unsigned result of 0xFFFFFFFF yields 0x3FFF after the eighteen-bit extraction. Its subsequent nineteen-bit logical right shift yields zero.

8. **Loop selector retention.** If the pre-loop address-1 read yields 2, the first group receives a selector-derived argument of 0x80000, even if a dependency changes address 1 before that call. If the in-loop refresh yields 3, the internal write targets 20 and the next iteration retains selector 3.

9. **Loop data transition.** An initial shifted value of 0x04000000 supplies first-iteration internal byte data 0x10. Later corresponding writes supply zero. The second group separately forwards the first group’s final result shifted left by two.

10. **Faulting access.** If a reached zero-address halfword write faults, no recovery, successful return, or final-loop entry is required by the visible evidence.

## Uncertainties

The following remain **documented_only**:

- Actual function boundary, calling convention, and complete input interface.
- Incoming and secondary register meanings.
- Dependency identities, termination, ownership, and mutation contracts.
- Signed overflow, address wrapping, alignment, and memory mapping.
- Shared-selector storage width and shared-storage aliases.
- Relative machine ordering of reads embedded in one compound access expression.
- Endianness, atomicity, external mutation, and device effects.
- Effects and reachability of omitted regions.
- Application-level purpose.

These limits do not erase established fresh reads, captured-value lifetimes, access widths, represented ordering, or final-loop argument relationships.

## Evidence

The evidence is solely the supplied static representation of F-ec62add5c5ad. Established observations include explicit widths, visible reads and writes, call boundaries, masking and narrowing, shared-storage captures and reloads, distinct address-68 reads, and final-loop dataflow.

Initialization and device-control interpretations are inferred intent only. Recovery warnings, overlapping storage, incomplete machine-state definitions, and omitted regions limit executable interpretation.

No implementation access, dependency-body inspection, platform verification, or runtime testing has been performed.
