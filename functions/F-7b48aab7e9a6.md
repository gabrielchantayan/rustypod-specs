<!-- Trusted provenance: F-7b48aab7e9a6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7b48aab7e9a6

## Purpose

F-7b48aab7e9a6 performs a dependency-driven sequence of memory updates followed by an unconditional loop. Its observable outputs are memory accesses, shared-state changes, and indirect dependency calls. No application-level result or successful-completion condition is established.

Repeated clearing writes and control-like byte updates suggest initialization or external-state manipulation. That is **inferred intent**, not an established resource model. In particular, the supplied representation does not establish that the computed addresses identify ordinary objects, device registers, or valid storage.

This contract describes the represented behavior conditionally: each later event requires earlier calls to return and earlier accesses to complete. It does not repair suspicious arithmetic, suppress low-address accesses, consolidate shared reads, or assume that dependencies preserve shared memory.

## Interface

### Explicit inputs

| Input position | Represented width or form | Established use |
|---|---|---|
| First | 32-bit quantity | No explicit body-level use. |
| Second | 32-bit quantity | No explicit body-level use. |
| Third | Address associated with 16-bit storage | Used numerically in scaling, shifting, call arguments, store addresses, and truncated store values. |
| Fourth | 16-bit quantity | Supplies repeated early halfword writes. |

The third input is not established as an array base. Scaling its numeric address by two does not mean advancing one 16-bit element.

The first two inputs cannot be declared behaviorally irrelevant: outgoing calls have unresolved interfaces, and their complete incoming machine state is unknown.

### Implicit inputs

Execution also depends on:

- Incoming control-link state that determines the first indirect target.
- An incoming 8-bit machine value used in the first explicit store.
- Another incoming machine quantity used in an early shifted argument.
- Shared memory, including repeated reads of the same represented location.
- Dependency results represented as 32-bit quantities, 64-bit pairs, and additional register-carried outputs.

The four displayed inputs therefore do not constitute a complete standalone invocation interface.

### Outputs, completion, and preconditions

No explicit return value or normal return path is represented. If the terminal loop is reached and its calls and accesses continue completing normally, execution continues indefinitely.

There are no visible validation checks. Progress requires executable indirect targets, readable and writable reached addresses, suitable access permissions and alignment, and an environment supplying the implicit machine state. A non-null third input is insufficient.

Failure behavior is not specified by an error code or recovery path. A dependency may fail, not return, or transfer control elsewhere; a memory access may fault after earlier effects have occurred.

## Behavior

### Arithmetic, access widths, and descriptive state

The represented data flow uses 8-bit bytes, 16-bit halfwords, 32-bit integers and addresses, and some 64-bit results split into low and high 32-bit portions.

Byte and halfword writes retain the low 8 and 16 bits respectively. Unsigned right shifts insert zeros. Byte order is unknown: a halfword or word access is not specified as an ordered series of byte accesses.

Numeric scaling is stated below without asserting portable semantics for overflow-sensitive signed expressions. Exact behavior of signed overflow, signed left shifts, and address wrapping remains **documented_only** without instruction-level evidence. Bounds derived from unsigned masks and right shifts are established.

The following descriptive names distinguish shared observations without assigning application roles:

- **Clearing source:** the early shared 32-bit quantity used for scaled halfword addresses.
- **Reset-written location:** the shared location repeatedly assigned zero.
- **Working shared location:** another shared location cleared earlier and again late, with separate intervening reads.
- **Reset-associated selector:** a shared quantity explicitly read three times.
- **Shifted-result location:** the shared destination receiving a dependency result shifted right by eighteen.

These names do not establish separate physical storage. Reported overlapping symbols, unknown dependencies, and potentially aliasing computed stores prevent that assumption. Except for the explicitly established 32-bit clearing source, shared access widths are not fully established where declarations are absent.

### Entry and setup

Several indirect calls precede the first explicit write. The first target depends on incoming control-link state; later targets are formed from represented control locations and fixed displacements.

The first explicit store writes the incoming byte to the numeric address obtained by shifting a dependency result left by three. A following call receives two equal arguments formed by shifting that result left by fourteen.

A substantial call sequence then forwards scaled results, frequently shifted left by two. Calls whose ordinary results are unused remain observable events. There is no visible status check that conditionally skips the subsequent setup.

### Early input-dependent halfword writes

Let the third input’s numeric address be the **input address**, and the fourth input be the **input halfword**.

The early store sequence consists of:

1. A halfword write of the input halfword at twice the input address.
2. A halfword write at the input address, taking the low 16 bits of that address shifted left by fifteen.
3. Eight ordered pairs of halfword writes: first at 128 times the input address, then at 64 times that address.

For the eight pairs:

| Pair positions | Value at 128 times the input address | Value at 64 times the input address |
|---|---|---|
| First | Input halfword | Low 16 bits of input address shifted left by fifteen |
| Second through fourth | Input halfword | Low 16 bits of input address shifted left by seven |
| Fifth through eighth | Zero | Low 16 bits of input address shifted left by seven |

These are eighteen distinct writes, not a bulk fill or final-state description. Aliasing does not remove their order or multiplicity.

The fifteen-bit-shifted halfword is zero for an even numeric input address and 0x8000 for an odd one. This arithmetic observation does not establish access validity.

### Early clearing-source evaluations

The clearing source is evaluated **three separate times before the first clearing store**. Their consumers differ:

| Evaluation order | Retained information | Consumer |
|---|---|---|
| First | Integer snapshot | Four later halfword-store addresses |
| Second | Numeric address equal to this observation scaled by 32 | Second clearing store |
| Third | Value used immediately for an address scaled by 64 | First clearing store |

The six halfword zero writes occur in this order:

- At 64 times the **third** observation.
- At the address retained from 32 times the **second** observation.
- At 1,048,576 times the **first** observation.
- At 524,288 times the first observation.
- Again at 1,048,576 times the first observation.
- Again at 524,288 times the first observation.

No intervening dependency call is represented between these three evaluations, but they are not one read. Neither concurrent stability nor read-side-effect freedom is established. The four later stores use the retained first observation, not fresh shared reads; the second store uses the retained address from the second observation.

The reset-written location is then assigned zero. Two further zero assignments occur during the ensuing call sequences, before the dependency-derived halfword phase. These shared writes are separate events, with calls between them.

### Dependency-derived halfword updates

Subsequent call chains produce paired results. Their high 32-bit portions contribute to addresses shifted left by sixteen, while low portions and other retained values are forwarded to dependencies.

The halfword updates include ordered accesses at:

- A derived numeric address and twice that address.
- A derived address plus an offset formed from its low 24 bits shifted right by fourteen.
- An address scaled by 256 plus a dependency-provided offset.
- Further masked or scaled addresses.

The low-24-bit offset ranges from zero through 1023. It is a byte-address displacement, not an established element index or field identifier.

Some groups carry a previously computed halfword into a later write group. Others explicitly establish zero before calls and subsequently store that retained zero. Repeated equal stores remain separate accesses.

Near the end of this phase, another group writes through a masked-and-shifted address, writes repeatedly at a derived address and twice that address, and clears addresses obtained by scaling an unsigned high-half extraction by 8,388,608 and 4,194,304. The reset-written location is assigned zero again afterward.

### Explicitly zero-derived accesses

A later phase explicitly retains zero-valued quantities across dependency calls. Under the literal represented data flow, the following twelve halfword writes all attempt to store zero at numeric address zero.

Unknown call effects do not justify changing a retained local zero into an arbitrary value. However, incomplete calling-convention recovery limits confidence that this representation exactly captures executable register behavior.

This phase is not a null check or conditional omission. Following it, the reset-written location receives another explicit zero assignment.

Further dependencies provide addresses through ordinary and additional register-carried results. Halfword zero writes occur at those numeric addresses and twice those addresses, including repeated pairs. Their validity and resource meaning remain unknown.

### Byte-selected updates and word storage

A large middle region alternates call chains with byte and word accesses. A recurring byte-selection relationship reads one unsigned byte at a computed address plus one and uses that byte’s value plus seventeen as the destination of a one-byte write.

For these explicit byte selectors, destinations range from numeric address 17 through 272. The byte is a numeric selector, not a full pointer loaded from memory.

Stored bytes include zero, low bytes of dependency-derived values, low bytes of word reads, and bytes obtained after unsigned shifts. Similar selector expressions are read again after calls; a later access may therefore select a different destination.

The region also includes:

- Word stores at computed bases plus twenty, with bases scaled by four, eight, sixteen, or larger factors.
- Word reads supplying later byte values and call arguments.
- Paired byte writes at computed bases plus seventeen and plus one.
- A byte write at a computed base plus twenty-eight.
- A direct byte update to eight, and later to five, at the same retained base plus seventeen.

No uniform record layout follows from these offsets. The direct base-relative writes are distinct from byte-selected low-address writes.

Where one expression combines a word read and a selector-byte read, the supplied representation does not independently establish their machine-level relative order. Both precede the resulting write; that does not authorize moving either across intervening dependency events elsewhere in the trace.

### Fixed-address word observations

Numeric address **68** supplies three distinct 32-bit reads during the finite prefix.

The first two occur around the direct byte updates just described:

| Observation | Ordering and use |
|---|---|
| First word read at 68 | After the byte update to eight; supplies the middle argument of a dependency call whose other two arguments use a retained shifted word value. |
| Second word read at 68 | After intervening calls and the byte update to five; supplies another dependency-call argument alongside a newly returned value shifted left by two. |

The second observation is not a reuse of the first. The calls and explicit byte update between them may affect the observed memory, including through aliasing.

Much later, a third word read at 68 supplies a word store at eight times a dependency result plus twenty.

That dependency result also supplies a retained offset: mask to its low thirty bits, then shift right by twenty. The offset ranges from zero through 1023. After additional calls, a separate word read occurs at **68 plus that retained offset**, and its value is written at four times a later dependency result plus twenty.

The computed read is a fresh access even when its offset is zero. Its address ranges from 68 through 1091 before any other machine interpretation; alignment support is unknown.

### Working shared location and reset-associated selector

The working shared location is first assigned zero after an explicitly zero-derived halfword group. Much later, after calls and a word store derived from a paired result, it is read into a retained integer. Further calls precede a word store of that retained integer shifted left by five at a dependency-selected base plus twenty.

That earlier read cannot be replaced by the originally assigned zero: dependencies and potentially aliasing stores intervene.

The reset-associated selector has exactly **three explicit reads** in the supplied body:

| Read | Immediate use | Retention boundary |
|---|---|---|
| First, during the long byte-update region | Selects a byte-zero destination at its numeric value plus seventeen | Its retained value also feeds calls and a later byte read at twice that value plus one. That byte read is not a fresh read of the shared selector. |
| Second, after the late clearing sequence | Selects a destination receiving the low byte of a retained working-shared snapshot | This is a new shared observation, not reuse of the first. |
| Third, after further calls | Selects a destination receiving the retained working snapshot shifted right by twenty-two and truncated to a byte | Its value is retained across additional calls, then used for a word-read address scaled by 64. No fourth selector read occurs there. |

The late working-shared chronology is:

- Explicitly assign zero to the working shared location.
- Execute calls and a dependency-addressed word-zero store.
- Read the working shared location into a retained snapshot.
- Execute more calls, then perform the **second** selector read and selected byte write.
- Execute additional calls, then perform the **third** selector read and shifted-byte write using the same retained working snapshot.
- Execute more calls; read a word at 64 times the retained third selector value.
- Store that word at four times its numeric value plus twenty.
- Read the working shared location **again**, scaling this new observation by **33,554,432** to retain a destination base.
- Execute calls, then store the retained word at that retained base plus twenty.

The two late working-shared reads are distinct from each other and from the earlier read used for the left-shift-by-five store. The second late read follows a potentially aliasing word store. None is guaranteed to observe zero.

The shared selector’s declaration width and signedness are not supplied. The 17-through-272 bound applies to explicit unsigned-byte selectors, not automatically to these shared-selector observations.

### Shifted results and terminal loop

A dependency’s unsigned 32-bit result is shifted right by eighteen, assigned to the shifted-result location, and forwarded to calls. The retained shifted value has at most fourteen significant bits; shifting it right by nineteen yields zero. A later, separate dependency result undergoes the same eighteen-bit reduction.

Late byte writes repeatedly read a selector at numeric address one because the retained quantity used in their source-address calculation is explicitly zero. Calls between these reads may change the selected destination.

Immediately before the terminal loop, a dependency result shifted left by two is retained and its low byte is written through such a selector. The loop then:

- Performs dependency calls using a retained shifted result and retained selector information.
- Reads the selector byte again at numeric address one.
- Writes the low byte of the retained pre-loop value shifted right by twenty-two.
- Performs more calls and retains another result shifted left by two for subsequent calls.
- Sets the value supplying the shifted-byte write to zero.

Consequently, the first loop write at that position may be nonzero; subsequent iterations write zero under the represented local data flow. Each iteration freshly reads the selector before that write. There is no termination condition or normal exit.

## Side effects

The explicit body performs byte, halfword, and word reads and writes, shared assignments, and indirect calls. Dependencies may add effects not visible in this body.

Ordering is observable. Separate shared reads cannot be cached into one observation. Conversely, a visibly retained snapshot must not be replaced by a later shared read. Repeated stores cannot be collapsed merely because their values or addresses coincide.

No non-aliasing, synchronization, atomicity, or concurrency-support guarantee is established. Earlier writes remain potentially observable if a later call or access fails; no rollback is represented.

No allocation, release, or ownership transfer is identifiable. Argument retention, dependency-result ownership, memory lifetime requirements, and release responsibility are **documented_only**. Absence of an explicit release does not establish that dependencies release nothing.

## Dependencies

F-7b48aab7e9a6 is the only supplied resolved opaque function ID. All outgoing dependency identities remain unresolved; no additional IDs or application roles are assigned.

Established boundary properties include indirect dispatch, arguments containing constants and scaled values, paired results, and additional register-carried outputs. Calls occur throughout the finite prefix and terminal loop.

Normal return, failure behavior, shared-memory effects, ownership, and complete calling conventions are unknown. No dependency is assumed to preserve globals or own or release memory.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Three clearing observations differ.** If the clearing source yields 1, 2, and 3 in its three evaluations, the six zero-halfword destinations are respectively 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Consolidating the observations changes behavior.

2. **Even input address.** An even third-input numeric address produces zero for the early fifteen-bit-shifted halfword. It does not make any resulting access safe.

3. **Byte-selector boundary.** A selector byte of 255 selects numeric destination 272. It does not represent a pointer of value 255.

4. **Distinct reads at 68.** If the first and second reads at 68 yield different words, the corresponding dependency arguments use those different observations. The first value cannot substitute for the second.

5. **Computed offset zero.** A retained computed offset of zero makes the later computed word read address 68, but that read remains separate from the earlier fixed-address read.

6. **Late shared snapshots differ.** If the first late working-shared read yields 4 and the second yields 3, the selected byte updates use the retained 4, while the later retained destination base is 100,663,296.

7. **Final selector retention.** If the third shared-selector read yields 7 and a subsequent call changes shared selector storage to 9, the later word-read address remains 448, subject to the represented numeric interpretation.

8. **Literal zero-derived accesses.** If the zero-derived phase is reached and accurately represents executable data flow, twelve halfword-zero accesses at numeric address zero are attempted. Silently skipping them is not equivalent.

9. **Loop transition.** A retained pre-loop value of 0x00400000 produces byte value 1 at the first shifted loop-write position. Later iterations produce zero there, while their destinations may change.

10. **Dependency does not return.** No later explicit access is required if an earlier reached dependency never returns. Reaching the terminal loop is not guaranteed.

## Uncertainties

The following remain **documented_only**:

- Application purpose and resource identities.
- Completeness of the interface and implicit machine-state requirements.
- Dependency identities, semantics, and calling conventions.
- Undeclared shared widths, signedness, and physical overlap.
- Exact machine ordering of reads combined within individual expressions.
- Byte order, alignment behavior, permissions, and low-address memory mapping.
- Overflow-sensitive signed arithmetic and executable address semantics.
- Accuracy of the represented function boundary and recovered control flow.
- Effects of regions reported as removed or unreachable.
- Ownership, concurrency support, and failure recovery.

Initialization-like intent does not establish safety, idempotence, successful initialization, or eventual completion.

## Evidence

This contract rests solely on the supplied static representation. Established evidence includes explicit access widths, distinct shared evaluations and their retained consumers, three fixed-address word reads at 68, the subsequent computed-offset word read, three reset-associated selector reads, separate working-shared snapshots, dependency calls, and the unconditional terminal loop.

Reports of overlapping shared symbols and removed unreachable regions limit conclusions about object boundaries and executable control flow; they do not establish missing behavior.

No independent dependency descriptions, instruction-level validation, or runtime observations were available. **No runtime tests have been performed.**
