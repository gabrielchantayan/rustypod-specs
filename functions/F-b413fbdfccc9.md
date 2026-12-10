<!-- Trusted provenance: F-b413fbdfccc9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b413fbdfccc9

## Purpose

F-b413fbdfccc9 performs an ordered sequence of unresolved indirect operations, directly reads and modifies memory using dependency-derived addresses, repeats a publication pattern, and ends with an unresolved indirect operation.

No application-level purpose is established. The evidence does not support classifying the function as a parser, formatter, allocator, container operation, or device initializer. Character-like constants do not establish text output.

This contract distinguishes:

- **Established static evidence:** represented argument relationships, access widths, constants, and ordering.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** behavior that cannot be resolved without target, dependency, or execution evidence.

Requirements are conditional on the supplied representation accurately describing the executed path. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit body use |
| Second argument | 32 bits | No explicit body use |
| Third argument | Unsigned 32 bits | Logical shifts, masking, and early indirect-operation arguments |

The first two arguments are not established as behaviorally irrelevant. Unresolved dependencies may observe incoming machine state beyond their represented arguments.

The third argument undergoes two successive logical right shifts by three. The first discards its lowest three bits; the second discards three more.

### Implicit inputs

Execution also depends on:

- Incoming control-link state used to derive the first indirect target.
- An incoming register-held quantity outside the explicit interface.
- Dependency results represented as 32-bit or 64-bit quantities.
- Auxiliary register results with incompletely recovered provenance.
- Existing memory contents, including low absolute addresses and a global location supplying a publication base.
- The terminal indirect target.

The explicit arguments alone therefore do not determine behavior.

### Outputs and completion

No return value is represented. Observable outputs include indirect invocations, direct memory accesses, dependency effects, and the terminal invocation.

A return follows the terminal operation in the representation. Whether execution reaches that return is **documented_only**.

### Preconditions

Normal completion requires executable indirect targets, suitable calling conventions, valid direct accesses of the represented widths, and an environment supplying the required implicit state.

No argument validation, bounds checking, null checking, alignment checking, or access-failure recovery is represented. Low addresses are not assumed valid.

The interface establishes no memory ownership.

## Behavior

### Sequencing model

The represented body has no explicit input-dependent branch or loop. Its phases are:

1. Indirect operations and argument construction.
2. Initial direct-memory mutations.
3. Mixed-width constants and repeated publication.
4. Closing snapshots, reloads, and mutations.
5. Terminal indirect invocation.

Absence of an explicit loop does not establish bounded execution: dependencies may block, recurse, fault, or fail to return.

Access order matters. Distinct computed addresses may alias, and memory may be access-sensitive. Repeated stores, overwritten stores, and repeated reads cannot be discarded solely because ordinary final-memory reasoning makes them appear redundant.

### Early argument construction

Two indirect operations precede an operation producing a represented 64-bit result. A later invocation receives its low 32 bits shifted left by eight, its high 32 bits, and the third argument after its first right shift.

Other early invocations combine a dependency result shifted left by eight with the incoming register-held quantity logically shifted right by two.

Before the third argument’s second shift, an invocation receives its once-shifted value masked to 22 bits and shifted left by eight. After the second shift, invocations use:

- The twice-shifted value masked to 22 bits and shifted left by eight.
- The twice-shifted value logically shifted right by two.
- A saved copy logically shifted right by three.

These relationships do not establish lengths, counts, offsets, or units. A zero third argument does not bypass the indirect sequence.

### Intermediate dependency processing

The indirect phase repeatedly splits represented 64-bit results into 32-bit portions, shifts portions left, masks values, logically shifts unsigned quantities right, supplies explicit zeros, and reuses saved results after intervening invocations.

Masks include widths of 24, 22, 20, 19, 18, 17, 13, 12, and 11 bits. Some intermediate quantities are explicitly zero and remain zero under their subsequent shifts. That fact does not imply zero for unrelated dependency results or implicit state.

Unsigned 64-bit right shifts by 34, 36, and 44 yield at most 30, 28, and 20 significant bits, respectively. These operations are not shifts of only the low 32-bit portion.

Unused explicit results do not establish side-effect-free invocations. Complete dependency semantics and exhaustive intermediate-call equivalence remain **documented_only**.

### Widths and arithmetic

Byte, halfword, and word accesses transfer 8, 16, and 32 bits. Narrow stores retain the corresponding low bits. Byte values used as unsigned quantities are zero-extended.

Unsigned 32-bit transformations discard overflow bits. A left shift by eight followed by a logical right shift by eight retains only the original low 24 bits.

Signed-looking shifts, multiplication, and address arithmetic require target semantics. Modular 32-bit arithmetic is a conditional interpretation, not an unconditional guarantee. Addresses must not silently be evaluated using arbitrary-precision or widened arithmetic.

One early base is formed by shifting a dependency result left by eight, retaining the lowest 15 bits, logically shifting right by six, and doubling. Under 32-bit bit-vector interpretation, the pre-doubling quantity is a multiple of four from 0 through 508; the base is a multiple of eight from 0 through 1016. This does not establish accessible memory there.

Other addresses involve scaling by two, four, eight, and \(2^{25}\). None is established as an allocated-object pointer.

### Initial direct-memory mutations

The first stores publish dependency-derived values at computed offsets including +0x14, +0x09, and +0x54.

A byte at one base plus +0x09 first receives the low byte of a dependency result’s high 32-bit portion, then the low byte of a quantity shifted left by 25. Under 32-bit bit-vector semantics, the latter byte is zero.

A word clear at another base plus +0x14 precedes a byte read at +0x05. Between that read and publication of its zero-extended value at +0x34, a different computed base receives a word clear at +0x14. A subsequent word read at the former base plus +0x14 supplies a value used in later writes; another clear and duplicate byte publications follow at the other base.

Further operations interleave word accesses at +0x14, +0x24, +0x34, +0x44, +0x54, +0x64, and +0x74 with byte accesses. Word reads supply later bases. Some unsigned byte reads also supply bases for subsequent word reads.

No coherent structure layout is established. In particular:

- A byte at +0x15 lies within a word beginning at +0x14.
- A computed store may change a later-read address or scalar.
- A byte-derived base is not automatically a full-width object pointer.
- Repeated reads at +0x74 cannot automatically be cached across mutations.

Where an expression contains multiple reads without an intervening represented statement, their finer evaluation order is not independently established.

### Constants and repeated publication

The pre-publication region includes an 8-bit store of 0x3A, a 16-bit store of 0x003A at a separately scaled address, and a word store of 0x0000003A at +0x20 of another computed base.

An adjusted quantity is formed by subtracting 150 from an intermediate value. At four times that adjusted quantity plus +0x20, successive word stores contain 0x20, 0x2F, a zero-extended byte freshly read at +0x04 of that base, and 0x20. A separate low absolute word location, 0x60, receives 0x20.

A global location supplies a publication base. The repeated pattern includes:

- A word publication at +0x54 of a scaled base.
- The low byte of the adjusted fourfold base at publication-base +0x19.
- The low byte of the publication base at adjusted-fourfold-base +0x11.
- A scaled quantity at publication-base +0x34.

The first group uses an earlier scaled quantity; subsequent groups use scaling of the quantity after subtraction of 150. The global-derived base and byte values are retained across these groups, not freshly loaded for each publication.

Repetition is explicit evidence. Collapsing the region to one final-state update is unjustified. Its exact numeric event count is **documented_only** in this contract; no application-level meaning is assigned to it.

### Closing-phase address roles

The following descriptive roles identify retained quantities, not source identifiers or validated objects:

| Role | Meaning |
|---|---|
| Publication base | Retained base obtained from the global location before repetition |
| Adjusted fourfold base | Four times the quantity remaining after subtraction of 150 |
| Retained doubled base | Twice an earlier word loaded through a byte-derived address |
| Retained fourfold base | Four times that same earlier loaded word |

These bases may overlap each other or absolute locations. All following ordering requirements preserve that possibility.

### Closing snapshots and intervening absolute write

The closing phase does **not** take all snapshots before further mutation.

First, it reads a 32-bit word at absolute address 0xA9, then a 32-bit word at retained-fourfold-base +0x74. Next, it writes a byte at absolute address 0x3A.

That byte is the low-eight-bit result of eight times the adjusted quantity plus 0x30, subject to the target arithmetic qualifications above.

Only **after the 0x3A write** does it save the word at retained-doubled-base +0x14, followed by the word at adjusted-fourfold-base +0x04.

The 0x3A write must remain between these two pairs of reads. If either later word overlaps 0x3A, its saved value reflects the intervening write under the target’s actual storage semantics.

Subsequent byte stores publish retained address bytes at retained-doubled-base +0x0D and adjusted-fourfold-base +0x0D and +0x09. Adjusted-fourfold-base +0x08 receives 0x6C. A word at retained-doubled-base +0x54 then receives the retained doubled base itself.

### Closing absolute-byte reloads

The low byte of the saved 0xA9 word is written to absolute address 0x67. The next represented memory read obtains a word at retained-doubled-base +0x44. Only then is **0x67 read**, with the byte obtained written to absolute address 0x21.

Computed mutations follow: a byte at adjusted-fourfold-base +0x10 receives the low byte of the +0x44 word; publication-base +0x54 receives that word and later the adjusted fourfold base; retained-doubled-base +0x01 receives a shift-derived byte.

The shift uses the signed-looking +0x44 word and a count equal to the low eight bits of the adjusted fourfold base. Negative-operand behavior and counts exceeding 31 remain **documented_only**.

A fresh word read at adjusted-fourfold-base +0x40 supplies a later word store beginning at adjusted-fourfold-base +0x10, overwriting its earlier byte publication. Before that word store, publication-base +0x74 receives the saved adjusted-fourfold-base +0x04 word. Publication-base +0x44 then receives the retained doubled base.

At this point, **0x67 is read again**, and that newly obtained byte is stored at adjusted-fourfold-base +0x09. This is not reuse of the byte previously written to 0x21.

Next, a byte is written at retained-doubled-base +0x09, the full saved 0xA9 word is stored at adjusted-fourfold-base +0x44, and a word is freshly read at adjusted-fourfold-base +0x54 to obtain another base.

Then **0x67 is read a third time**, separately, and that byte is stored again at adjusted-fourfold-base +0x09.

These three reads of 0x67 are distinct ordered events. Intervening computed stores may alias 0x67. Neither later publication is guaranteed to equal the initially published low byte of the saved 0xA9 word.

### Remaining closing mutations and terminal invocation

The base freshly obtained from adjusted-fourfold-base +0x54 receives the low byte of the saved retained-fourfold-base +0x74 word at +0x0D. The saved retained-doubled-base +0x14 word is then written to retained-doubled-base +0x54.

A later word read at adjusted-fourfold-base +0x14 is saved. Further publications include:

- The low byte of the earlier saved +0x74 word at retained-doubled-base +0x11.
- The low byte of the newly obtained base at adjusted-fourfold-base +0x09.
- That newly obtained base as a word at adjusted-fourfold-base +0x44.

A fresh word at retained-doubled-base +0x04 supplies a further base. A halfword containing 0x0065 is stored at twice that further base, before reading its word at +0x64.

The newly obtained base receives the low byte of the saved adjusted-fourfold-base +0x14 word at +0x11, then the word 100 at +0x54. A word is subsequently saved from further-base +0x74, followed by a fresh word read at retained-doubled-base +0x64.

The final direct writes publish the low byte of the further base at retained-doubled-base +0x09, write the further-base +0x64 result at +0x54 of the last loaded base, and write that last loaded base at twice the further-base +0x64 result.

The terminal indirect operation receives:

1. Literal 0x72.
2. The saved further-base +0x64 word.
3. The retained-doubled-base +0x14 word saved **after** the absolute 0x3A write.
4. The later saved further-base +0x74 word.

No terminal status is inspected.

## Side effects

### Memory layout

| Width | Representative offsets or forms |
|---|---|
| 8 bits | +0x01, +0x05, +0x08, +0x09, +0x0D, +0x10, +0x11, +0x15, +0x19 |
| 16 bits | Twice or eight times a loaded quantity |
| 32 bits | +0x04, +0x14, +0x20, +0x24, +0x34, +0x40, +0x44, +0x54, +0x64, +0x74 |

Absolute accesses include 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, and 0xA9. These are not established as independent objects.

Endianness, alignment requirements, atomicity, synchronization, and object extents are unresolved. Word-store byte layouts must not be inferred without target evidence.

### Ownership and errors

No allocation, release, ownership transfer, reference-count change, or lifetime extension is established. Unknown dependencies may affect ownership; neither preservation nor release may be assumed.

No rollback, transactional boundary, retry, diagnostic, or status return is represented. Failure after mutation does not explicitly undo earlier effects. Fault and exception behavior remain environment-dependent.

## Dependencies

F-b413fbdfccc9 is the only established opaque function ID in the supplied map. Other dependency identities remain unresolved; no additional function IDs are invented.

Dependencies comprise the entry-state-derived indirect target, subsequent computed indirect targets, and terminal indirect target. Apparent argument-free invocations do not establish that incoming registers are unobserved.

For every unresolved dependency, calling conventions, global preservation, ownership, synchronization, callbacks, reentrancy, blocking, failure, and return behavior are **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

### Third-argument boundaries

Third arguments 7 and 8 produce first-shift values zero and one. Arguments 63 and 64 produce second-shift values zero and one. Neither boundary bypasses the represented early invocations.

For 0xFFFFFFFF, the successive shifted values are 0x1FFFFFFF and 0x03FFFFFF. Masking either to 22 bits and shifting left by eight yields 0x3FFFFF00.

### Narrow publication

An 8-bit publication of 0x12345678 transfers 0x78, not four bytes. A 32-bit quantity shifted left by 25 has a zero low byte.

### Snapshot ordering across 0x3A

If the later +0x14 or +0x04 snapshot overlaps absolute 0x3A, it must reflect the preceding byte write according to target storage semantics. Taking both snapshots before that write is incompatible.

The earlier 0xA9 and retained-fourfold-base +0x74 snapshots remain saved values; later mutations do not retroactively refresh them.

### Separate 0x67 reloads

If 0x67 initially receives 0x78 and remains unchanged until its first reload, 0x21 receives 0x78.

If a subsequent computed store changes 0x67 to 0xAB before the second reload, the first reload-driven +0x09 publication receives 0xAB. If another intervening store changes 0x67 to 0xCD before the third reload, the second publication receives 0xCD. Reusing 0x78 for both publications is incompatible.

These outcomes assume ordinary byte storage and the stated aliases.

### Repetition, failure, and shifts

For access-sensitive memory, identical repeated writes remain separate events; final-memory equivalence alone is insufficient.

A late failure provides no rollback guarantee.

A closing shift count of 40 has no accepted numeric result without target shift semantics.

## Uncertainties

The following remain **documented_only**:

- Application purpose and authenticity of the represented executable path.
- Dependency identities, conventions, and implicit register provenance.
- Signed overflow, address overflow, and problematic shift behavior.
- Endianness, alignment, memory mapping, and exact alias relationships.
- Shared-memory or access-triggered behavior.
- Exhaustive intermediate indirect-call behavior and numeric repeated-region event count.
- Terminal return behavior and complete input-to-final-state mapping.

Closing snapshot placement around 0x3A and the three separate 0x67 reloads are established represented ordering, not unresolved alternatives.

Interpretations involving textual output, packed fields, or linked objects are inferred intent only.

## Evidence

This contract uses the supplied static representation and its one-entry opaque dependency map. The prior draft, reviewer feedback, comments, and warnings are not independent proof.

Established claims derive from represented widths, masks, shifts, indirect-result dataflow, access offsets, literals, retained values, and read/write ordering. The closing requirements distinguish saved values from fresh reads and preserve intervening writes that may alias them.

No runtime tests, memory traces, target inspection, or dependency execution have been performed. No executable authenticity claim or provenance hash is asserted.
