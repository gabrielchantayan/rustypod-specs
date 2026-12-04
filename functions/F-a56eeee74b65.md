<!-- Trusted provenance: F-a56eeee74b65; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a56eeee74b65

## Purpose

F-a56eeee74b65 performs an ordered sequence of indirect calls, calculated memory accesses, and shared-state assignments, followed by unconditional repetition. The supplied static representation shows no normal-return path.

Application-level purpose is **documented_only**. Repeated zero writes suggest initialization or state programming, but do not establish a device, protocol, or subsystem contract. Low numeric addresses are not established hardware registers.

Execution depends on four explicit arguments, additional incoming machine state, dependency results, and memory contents observed along the way. The explicit arguments alone do not determine behavior.

This contract describes the supplied representation, conditional on preceding accesses completing and dependencies returning. It does not establish runtime reachability or executable fidelity.

## Interface

### Explicit inputs

| Input | Represented width or form | Established use |
|---|---|---|
| First argument | 32-bit integer | Shifted left by 12 and supplied twice to the first indirect call. |
| Second argument | 32-bit integer | Its doubled numeric value determines the initial byte-write destination. |
| Third argument | Pointer to 16-bit storage | Retained and used as a numeric address through 32-bit integer conversions, scaling, and shifted call arguments. |
| Fourth argument | 16-bit value | Supplies repeated halfword-write values in an early group. |

There are no explicit lengths, capacities, error-output parameters, or optional-input indicators. Integer representations do not establish application-level signed meanings.

The third argument is not established as an ordinary array. Multiplying its complete numeric address is not element advancement.

### Additional incoming state

An unexplained incoming 8-bit value supplies the initial byte write and several later writes.

The first indirect target depends on incoming control state plus a fixed displacement. Later operations consume secondary machine results whose relationship to ordinary return values is unresolved.

Their origins and calling-convention roles are **documented_only**. They must not be replaced with zero or reconstructed from explicit arguments.

### Outputs, validity, and ownership

No explicit return value or normal completion is represented. Outputs consist of calls, memory accesses, shared-state assignments, and continuing terminal activity.

Every reached address and indirect target must be usable in the actual execution environment. No represented check establishes validity, alignment, executability, or dependency termination.

No allocation, release, ownership transfer, or borrowing discipline is established. Dependencies may affect shared state, pointed-to memory, or memory lifetime; retaining addresses or failing to return is not excluded.

## Behavior

### Widths and shared-storage labels

Explicit byte, halfword, and word accesses operate on 8, 16, and 32 bits respectively. Narrow stores retain the corresponding low bits. Some dependency results are represented as 64-bit quantities split into low and high 32-bit portions. Secondary machine results are distinct from these explicit paired results.

Unsigned right shifts are logical. Signed left shifts, signed multiplication, and pointer conversions have unresolved overflow or conversion semantics. Examples requiring wrapping arithmetic explicitly assume a 32-bit bit-vector interpretation.

The following labels identify shared expressions without asserting storage widths or nonoverlap:

| Label | Established value-level behavior | Underlying storage access |
|---|---|---|
| **Branch source** | Evaluated into a retained 32-bit integer before the masked branch. | Declaration and access width unavailable. |
| **Address source** | Evaluated three times; values feed retained 32-bit integers or calculated addresses. | Declaration and access width unavailable. |
| **Clear-state storage** | Assigned zero five times. | Assignment width unavailable. |
| **Auxiliary storage** | Assigned zero twice; evaluated at three later points for 32-bit snapshots or a retained address calculation. | Declaration and read/write widths unavailable. |
| **Shared destination source** | Evaluated three times. First and third values are explicitly converted to unsigned 32-bit integers; the second directly participates in an address expression. | Declaration, source width, signedness, and value range unavailable. |
| **Shift-result storage** | Assigned an unsigned 32-bit result logically shifted right by 18. | Assignment width unavailable. |
| **Fixed-address source** | Evaluated at numeric address `0x44` on three occasions. | Declaration and access width unavailable for these named-source evaluations. |

In particular, the shared destination source is **not established as byte-valued**. Conversion to unsigned 32 bits at two evaluations does not establish an 8-bit load, zero extension from a byte, or a range of zero through 255.

Storage identities, overlaps, and physical access widths remain **documented_only** where declarations are missing. A 32-bit retained value does not establish a 32-bit underlying load.

### Entry and call prefix

The initial memory effect writes the unexplained incoming byte at twice the second argument’s numeric value. This precedes every indirect call.

The first call receives two copies of the first argument shifted left by 12. A long ordered call prefix follows. Calls with no explicit arguments in the representation are not thereby proven to consume no machine state.

The prefix forwards results and shifted forms, especially left shifts by two. It also writes the incoming byte at destinations obtained by shifting results left by three, often followed by calls receiving two copies of that result shifted left by 14. Another write uses a result shifted left by 23 and is followed by a call with two explicit zero arguments.

Calls remain observable even when their explicit results are unused.

### Mask-controlled alternate sequence

An unsigned 32-bit dependency result controls the alternate sequence. The order is:

1. Evaluate the branch source into a retained 32-bit integer.
2. Write the incoming byte at the dependency result shifted left by three.
3. Test whether the dependency result’s low 30 bits are zero.

The alternate sequence executes exactly when masking with `0x3fffffff` yields zero. It begins with a call receiving zero. After intervening calls, a call receives the retained branch-source value shifted left by two. Further calls forward shifted results.

Otherwise, that sequence is skipped. Execution continues after the paths rejoin, with the immediately selected indirect target depending on the path.

The branch-source evaluation occurs on both paths and before the byte write. Overlap does not refresh its retained value. No success, failure, or retry interpretation is established.

### Third-argument halfword group

After calls involving shifted numeric forms of the third argument, 18 uninterrupted halfword writes use its retained address:

- Write the fourth argument at twice the address.
- Write the low halfword of the address shifted left by 15 at the address itself.
- Perform eight alternating pairs at 128 times and 64 times the address.

At the destination scaled by 128, the first four pairs write the fourth argument and the last four write zero. At the destination scaled by 64, the first pair writes the low halfword of the address shifted left by 15; the remaining seven write its low halfword after a left shift by seven.

These are ordered calculated writes, not a contiguous fill.

### Separate address-source evaluations

The address source is evaluated three times before the next halfword write:

| Evaluation | Use |
|---|---|
| First | Retained for the last four writes of the group. |
| Second | Determines the destination scaled by 32. |
| Third | Determines the destination scaled by 64. |

Six zero halfword writes follow: first at 64 times the third value, then at 32 times the second, then four alternating destinations scaled by `0x100000` and `0x80000` from the first retained value.

Separate evaluations are established, but separate physical load widths and different resulting values are not. Replacing them with one snapshot would erase represented evaluations.

### Clear-state assignments and middle halfword programming

Clear-state storage receives five zero assignments:

| Assignment | Position |
|---|---|
| First | After the six address-source-derived writes, before calls receiving four zeros and later two retained zeros. |
| Second | After those calls, before primary-result forwarding and shifted arguments. |
| Third | After that forwarding sequence, before extended high-result-derived programming. |
| Fourth | After extended programming and its final scaled-address writes. |
| Fifth | Immediately after twelve zero halfword writes at numeric address zero. |

These assignments have no established physical width. No explicit readback is shown, and preservation across calls or overlapping accesses is not established.

Extended middle programming derives addresses from high 32-bit result portions, frequently shifted left by 16. Destinations include twice a generated address; the address itself; the address plus its low 24 bits logically shifted right by 14; and 256 times the address, sometimes with a dependency-produced displacement.

Values include zeros, retained halfwords from earlier generators, and low halfwords of dependency results. Calls separate many groups. Under 32-bit bit-vector arithmetic, several shifted-and-truncated halfwords are necessarily zero; their accesses still occur.

Later, explicitly zeroed retained scalars produce twelve uninterrupted zero halfword writes at numeric address zero. Writability of zero is not established.

Following the fifth clear, a primary-result address receives zero halfwords at twice its value and at itself. Four secondary-result address groups follow: the first three repeat that pair, while the fourth performs it once. Secondary destinations must not be replaced with primary return values.

### Auxiliary storage and selected-byte operations

Auxiliary storage is first assigned zero from an expression whose retained input has explicitly been set to zero. An extended sequence of calls, byte operations, and word updates follows before its first later evaluation.

A recurring operation explicitly reads an unsigned byte at a calculated address and writes one byte at that byte’s numeric value plus `0x11`. **Only these explicitly byte-derived destinations** are bounded from `0x11` through `0x110`.

The body combines these operations with explicit 32-bit reads at record-like displacement four. Loaded words supply low bytes, later logically shifted bytes, and dependency arguments. Other word reads produce direct byte-write addresses; those destinations do not have the byte-selector bound.

Word destinations frequently use displacement `0x14`, with differently scaled bases. Values include zeros, shifted results, retained addresses, loaded words, and shared snapshots. No single record layout is established.

Additional effects include paired byte writes at displacements `0x11` and one from calculated bases, and a byte write at displacement `0x1c` from a scaled result.

Where two reads appear within one assignment expression, their relative evaluation order is not independently established. Both precede the resulting store. Separate statement-level accesses and intervening calls retain their represented order.

### First shared-destination evaluation

During the extended sequence, the shared destination source is evaluated and converted to an unsigned 32-bit retained value. Zero is written at that value plus `0x11`.

The retained value subsequently supplies dependency arguments, including a left shift by two. After intervening calls and accesses, an explicit byte read at twice the retained value plus one supplies a new selector for another zero-byte write.

The shared-source value has no established 8-bit bound. The later explicit byte read does: its selected destination lies from `0x11` through `0x110`. That byte read is not another evaluation of the shared destination source.

### First auxiliary snapshot

Much later, a word derived by extracting bits 20 through 29 of a retained unsigned result and shifting them left by five is written at four times a paired result’s high portion plus `0x14`.

Auxiliary storage is then evaluated into a retained 32-bit integer. After dependencies execute, that snapshot shifted left by five is written at another dependency-generated destination scaled by four plus `0x14`.

This is not an initialization snapshot. Numerous calls and accesses intervene between the first zero assignment and this evaluation. Its underlying load width remains unknown.

### Fixed-address evaluations

A later group has this order:

- Read an explicit 32-bit word through a retained base and shift it left by ten.
- Write byte eight at that base plus `0x11`.
- Evaluate the fixed-address source at `0x44` for the next call, alongside copies of the shifted word.
- After intervening calls, write byte five at the same base plus `0x11`.
- Evaluate the fixed-address source again for another call, alongside a shifted fresh result.

Still later, a third evaluation of the fixed-address source supplies a 32-bit store at eight times a fresh result plus `0x14`.

These are three distinct source evaluations; neither their preservation across calls nor their underlying access widths are established.

A subsequent copy explicitly reads 32 bits at `0x44` plus an offset and writes 32 bits to another calculated field. The offset extracts bits 20 through 29 of an unsigned result and ranges from zero through `0x3ff`. This calculated read is at exactly `0x44` only when the offset is zero.

### Second auxiliary clear and remaining shared-destination evaluations

Auxiliary storage is assigned zero a second time. The subsequent order is:

1. Dependencies execute.
2. A zero word is written at four times a result plus `0x14`.
3. Auxiliary storage is evaluated into a new unsigned 32-bit snapshot.
4. Further dependencies execute.
5. The shared destination source is evaluated a second time, directly in an address expression; its value plus `0x11` receives the snapshot’s low byte.
6. Calls consume shifted forms of the snapshot, including left shift by two and logical right shift by six.
7. The shared destination source is evaluated a third time and converted to unsigned 32 bits. Its retained value plus `0x11` receives the low byte of the same snapshot logically shifted right by 22.

The second shared-source evaluation has no explicit byte or unsigned-32 conversion before its address addition. Its expression width and conversion behavior are **documented_only**. No byte-range restriction applies to any of the three shared-source-selected destinations.

The auxiliary snapshot is not necessarily zero: dependencies and a calculated word write occur after the clear but before the evaluation.

After the third shared-source-directed byte write, more calls execute. A 32-bit word is read at 64 times the retained third shared-source value, then written at four times its own numeric value plus `0x14`.

Auxiliary storage is then evaluated a third time and multiplied by `0x2000000` to form a retained 32-bit destination generator. The source storage width and intermediate multiplication semantics are not established. After further calls, the previously loaded word is written at that retained generator plus `0x14`.

Neither earlier snapshots nor assigned zeros substitute for this third evaluation.

### Final shift-result updates

An unsigned 32-bit result logically shifted right by 18 is assigned to shift-result storage. The assigned expression and retained value range from zero through `0x3fff`; this does not establish the destination storage width or its subsequent contents.

Calls and fresh byte-selector reads follow. The retained value logically shifted right by 19 is necessarily zero.

A second dependency result is independently shifted right by 18. Its subsequent logical right shift by 19 is also zero. No second assignment to shift-result storage is shown.

Final groups include a word containing a retained byte selector written through an unresolved secondary-result destination, zero-valued field writes, and copies of scaled results.

### Terminal repetition

Immediately before repetition, a dependency result shifted left by two becomes a retained unsigned 32-bit value. An explicit byte read at numeric address one selects the destination for writing that value’s low byte.

Each iteration contains ten indirect calls. The first receives the current shifted result and the previously retained byte selector shifted left by 18.

Between the fifth and sixth calls, address one is read again. The fresh byte selects a destination plus `0x11`. The first such in-loop write contains the low byte of the initial retained value logically shifted right by 22. Every later in-loop write contains zero, because its supplying scalar is explicitly zeroed at each iteration’s end.

The last five calls produce the shifted result for the next iteration. There is no conditional exit.

## Side effects

Observable ordering includes reads and source evaluations, not just final memory contents:

- The entry byte write precedes every call.
- The branch snapshot precedes its associated byte write.
- Three address-source evaluations precede the six-write group.
- Auxiliary evaluations occur at distinct later points, not at the zero assignments.
- Three shared-destination evaluations remain distinct across intervening activity.
- Explicit byte reads retain their 8-bit bounds; undeclared shared sources do not acquire those bounds.
- Repeated writes remain distinct even when calculated addresses coincide.

No validation, rollback, diagnostic, exception handler, failure status, or error return is established. Invalid accesses and nonreturning dependencies may prevent later behavior. Fault type and recoverability are **documented_only**.

## Dependencies

F-a56eeee74b65 is the only supplied opaque function ID. No indirect target is independently mapped to an opaque dependency ID. This does not establish recursion.

Target identities and contracts are **documented_only**. Observed value flows include shifted arguments, primary 32-bit results, paired 32-bit portions, and unresolved secondary machine results.

No dependency is assumed to preserve globals, preserve pointed-to contents, own or release memory, or return normally.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Entry ordering.** Second argument `0x100` and incoming byte `0x7a` give the first byte write at `0x200`, before any call.

2. **Masked branch.** Results zero, `0x40000000`, `0x80000000`, and `0xc0000000` select the alternate sequence. Result one skips it. The branch-source evaluation precedes the associated byte write in every case.

3. **Overlap-sensitive snapshot.** If that byte write overlaps branch storage, the later alternate-path argument uses the previously retained 32-bit value, not a post-write reconstruction.

4. **Separate address evaluations.** If all three address-source evaluations yield `0x100`, zero halfword destinations begin `0x4000`, `0x2000`, then alternate `0x10000000` and `0x08000000`. Three evaluations are still required.

5. **Third-argument scaling.** Address `0x100` and fourth argument `0x1234` begin the halfword group with `0x1234` at `0x200` and zero at `0x100`. Paired destinations are `0x8000` and `0x4000`.

6. **Unbounded shared-source selection.** If the first shared-source conversion yields `0x1234`, zero is written at `0x1245`, not `0x45`. This example assumes the source can produce that value; its declaration does not establish whether it can. The later explicit byte read uses address `0x2469` under ordinary nonoverflowing arithmetic.

7. **Independent later evaluations.** If the second shared-source address expression evaluates to `0x200` and the third unsigned conversion yields `0x300`, their byte destinations are `0x211` and `0x311`. The subsequent word read uses `0xc000`. Neither value is truncated to a byte.

8. **Post-clear mutation.** If intervening activity changes auxiliary storage so its second snapshot is `0x00c0007a`, the two shared-source-directed byte writes contain `0x7a` and `0x03`, respectively.

9. **Terminal transition.** Under 32-bit bit-vector arithmetic, initial shifted value `0x00c00004` gives pre-loop byte four, first in-loop byte three, then zero on later iterations. Destinations still follow fresh byte reads.

## Uncertainties

The following remain **documented_only**:

- Application purpose, actual calling convention, and unexplained incoming state.
- Dependency identities, interfaces, side effects, and lifetime behavior.
- Undeclared shared-source widths, signedness, access widths, and overlaps.
- The shared destination source’s value range and second-evaluation arithmetic type.
- Physical widths of the five clear-state assignments, auxiliary assignments and evaluations, shift-result assignment, and named fixed-address evaluations.
- Overflow, pointer conversion, endianness, alignment, concurrency, and memory-ordering semantics.
- Whether calculated locations represent ordinary memory, device state, aliases, or representation artifacts.
- Runtime reachability and fidelity of terminal repetition.

Separate evaluations need not yield different values. Zero assignments do not establish preservation. Value-level widths do not resolve undeclared storage widths.

## Evidence

Established claims derive from the supplied static representation: explicit access widths, retained-value types, arithmetic, statement-level ordering, result forwarding, the low-30-bit predicate, shared-expression evaluations, and unconditional repetition.

The supplied annotations report omitted unreachable regions and overlapping symbols. These are limitations reported by the input, not independent proof of additional behavior or a complete memory layout.

Initialization intent is an inference only. No dependency bodies, shared declarations, memory map, executable trace, or independent calling-convention evidence were supplied. No runtime tests have been performed.
