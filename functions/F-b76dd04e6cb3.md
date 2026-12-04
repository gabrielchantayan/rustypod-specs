<!-- Trusted provenance: F-b76dd04e6cb3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b76dd04e6cb3

## Purpose

F-b76dd04e6cb3 performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, followed by an unconditional repeating call-and-byte-write phase.

No higher-level service is established. Clearing, initialization, or device interaction are possible interpretations, but remain **inferred intent**, not contractual guarantees.

There is no represented normal return. If execution reaches the repeating phase, dependencies keep returning, and memory accesses remain supported, execution continues indefinitely.

This contract distinguishes:

- **Established static evidence:** represented access widths, ordering, data dependencies, and control conditions.
- **Inferred intent:** interpretations not required for acceptance.
- **documented_only:** unresolved properties that must not be supplied by assumption.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use is represented. |
| Second | Opaque 32-bit value | No explicit use is represented. |
| Third | Pointer to 16-bit storage | Its numeric address is retained, scaled, shifted, passed to dependencies, and used to construct destinations and stored values. |
| Fourth | Opaque 16-bit value | Repeatedly stored at destinations derived from the third input. |

The third input is not established to identify an array or bounded object. Multiplying its numeric address is not conventional element indexing. Providing a valid two-byte object does not establish that the subsequent accesses are valid.

The apparent nonuse of the first two inputs does not resolve the actual calling convention: argument lists and additional output channels are incompletely represented.

### Implicit inputs and shared storage

Execution also depends on incoming return context, an incoming byte with no supplied definition, dependency results, additional result channels, and memory contents.

The following descriptive labels identify shared storage without assigning semantic roles:

| Label | Established access characteristic |
|---|---|
| Branch word | Read as a 32-bit value immediately before the conditional-boundary byte store. |
| Clearing seed | Read separately three times before a six-store clearing group. |
| Reset cell | Explicitly assigned zero at five distinct boundaries. Its declaration and full store width are unavailable. |
| Retained-state cell | Initially assigned an expression evaluating to zero, subsequently sampled, later explicitly cleared, and sampled twice more. Its consumers use 32-bit values. |
| Pointer-state cell | Read independently at three separated boundaries and used numerically as an address. |
| Publication cell | Receives an unsigned 32-bit result shifted right by 18. |

These labels do not establish disjoint storage. The supplied representation warns of overlapping symbols; aliasing with computed accesses is not excluded.

### Outputs, errors, and preconditions

No explicit return value, success status, error status, or recovery interface is represented. Observable outputs are calls, memory accesses, shared-state updates, and nontermination.

Uninterrupted execution requires every reached target to be executable and every reached access to be supported. Address validity, alignment, permissions, pointer provenance, and low-memory accessibility are **documented_only**. No validation, null-destination suppression, or rollback is visible.

## Behavior

### Ordering and arithmetic

The represented control flow has an extended prefix, one conditional expansion, and an unconditional repeating suffix.

Explicit accesses retain their represented order. Dependencies may read or modify shared storage and pointed-to memory between those accesses. A saved snapshot remains the operand of its later represented use; it is not equivalent to rereading shared storage. Conversely, a later explicit reread cannot be replaced with an earlier snapshot or clear.

Stores retain eight, 16, or 32 bits according to destination width. Repeated stores remain separate events, including when their destinations and values coincide.

Address scaling below describes numeric address calculations, not object layouts. Many expressions use signed 32-bit operands. Their overflow and left-shift behavior is not independently established as portable arithmetic or universally modulo \(2^{32}\). Conclusions requiring a particular arithmetic model are conditional on that model. Explicit unsigned masks and right shifts support the stated branch and range conclusions.

### Opening calls and conditional expansion

The initial indirect target depends on incoming return context plus a fixed displacement. Numerous later targets are computed from represented entry references and displacements. Their identities and services are unresolved.

The opening calls frequently pass returned words shifted left by two. Other sites pass duplicated values, an unshifted value together with a shifted value, or explicit zeros. Several byte stores use the incoming unresolved byte and destinations obtained by shifting returned words left by three; another uses a shift of 23.

At the conditional boundary, the established order is:

1. Obtain the unsigned 32-bit controlling result.
2. Read and save the separate branch word.
3. Store the incoming byte at the address formed by shifting the controlling result left by three.
4. Select the expansion exactly when the controlling result’s low 30 bits are zero.

The selected expansion begins with a call receiving an explicit zero. Four further calls precede the call receiving the saved branch word shifted left by two. That argument comes from the pre-store snapshot, even if the byte store aliases the branch word or those intervening calls modify it.

The top two bits of the controlling result do not affect selection. No success or error interpretation is established.

Both paths continue into the later prefix. The branch also changes the retained target reference used by the immediately following indirect call; a fully identical continuation call trace must not be assumed.

### Input-address halfword stores

After further calls, saved copies of the third input’s numeric address supply an uninterrupted group of 18 halfword stores.

The first store writes the fourth input at twice the input address. The second writes the low 16 bits of the input address shifted left by 15 at the original address.

Eight pairs then alternate between destinations scaled by 128 and 64:

- At the scale-128 destination, the first four stores write the fourth input; the next four write zero.
- At the scale-64 destination, the first store writes the low 16 bits of the input address shifted left by 15. The remaining seven write the low 16 bits of that address shifted left by seven.

No dependency call intervenes within this group. Aliasing may cause later stores to replace earlier contents, but does not remove earlier access events.

### Three seed reads and six clearing stores

The clearing seed is read three separate times before the first zero store:

| Read order | Snapshot use |
|---|---|
| First | Retained for the final four stores. |
| Second | Determines the destination scaled by 32. |
| Third | Determines the destination scaled by 64. |

The six 16-bit zero stores then occur in this order:

- Scale 64 from the third read.
- Scale 32 from the second read.
- Scale 1,048,576 from the first read.
- Scale 524,288 from the first read.
- The same two first-snapshot destinations again, in that order.

There is no represented call between these reads and stores. Nevertheless, equivalence of the three read values is unestablished; memory-map behavior or external mutation is unresolved.

### Five reset boundaries

The reset cell receives five individual zero assignments:

| Boundary | Placement |
|---|---|
| First | Immediately after the six seed-derived zero stores, before a four-zero-argument call phase. |
| Second | After that phase’s four calls, including a call supplied with two retained zeros; before another four-zero-argument call. |
| Third | After the subsequent result-processing calls that pass shifted, duplicated, and zero-paired results; before the extended split-result and halfword-access region. |
| Fourth | After that region’s final halfword stores, including four alternating zero stores scaled by 8,388,608 and 4,194,304 from a retained upper-address component; before a new zero-derived call phase. |
| Fifth | Immediately after the twelve address-zero halfword stores described below; before a further split-result call phase. |

These are separate observable assignments. Later dependencies may modify the reset cell, and its zero value is not guaranteed to persist.

### Split results and further halfword accesses

Multiple represented 64-bit dependency results are separated into low and high 32-bit components. Calls receive those components separately. High components also contribute to shifted addresses and subsequent arguments. No floating-point, allocation, descriptor, or ownership meaning is established.

The intervening halfword regions use:

- Bases formed by shifting 32-bit components left by 16.
- Doubled bases.
- A base plus its low 24 bits shifted right by 14.
- Bases scaled by 256, sometimes with a returned displacement added.
- Further masked, shifted, and upper-component-derived destinations.

Stored values include zero, truncated shifted addresses, retained earlier halfwords, and truncated call results. Dependencies separate several related access groups, so neither destination contents nor shared values are assumed preserved.

In a later uninterrupted group, address operands have explicitly been reduced to zero. Twelve separate 16-bit zero stores therefore target numeric address zero under the represented arithmetic. No null check or intervening call is represented.

After the fifth reset, further calls supply a pointer-like result and four additional destination channels. Halfword zero stores use those values and their doubled numeric addresses, sometimes repeating the pair.

### Retained-state initialization and byte-directed prefix

After the last additional-channel halfword pair, the retained-state cell is assigned an expression involving an explicitly zero unsigned value. The expression evaluates to zero. This is the first assignment, not a later explicit reread.

A related address seed is also zero. After calls and a computed 32-bit zero store at a scaled base plus 20, the byte-directed phase begins.

Its recurring accesses include:

- Reading an unsigned selector byte.
- Writing one byte at numeric address equal to that selector plus 17.
- Reading 32-bit fields and using their low bytes in such writes.
- Rereading selectors after dependencies and writing zero or another retained byte.

A byte-selected destination lies between 17 and 272 inclusive. This bound does not apply to destinations derived directly from the pointer-state cell.

Selector-read addresses vary: they include numeric address 1, scaled bases plus 1, and addresses derived from earlier selector values. Related word reads use computed addresses plus four; other stores use scaled bases plus 20. These individual accesses do not establish a universal record layout.

### Pointer-state, retained-state, and fixed-memory timeline

The following boundaries preserve the meaningful rereads and snapshot lifetimes.

**Earlier pointer-state read.** During the extended byte-clearing prefix, the pointer-state cell is read and its numeric value plus 17 receives a zero byte. The saved value also supplies subsequent call arguments, including its scale-four form. After intervening calls, a selector is read from twice that saved value plus one, and a zero byte is written at the selector plus 17. This is not another pointer-state-cell read.

**First retained-state snapshot.** Later, after a computed 32-bit store based on a high result component, the retained-state cell is read as a 32-bit value. It is retained across multiple calls and then supplies a 32-bit store value shifted left by five, at a subsequently returned base scaled by four plus 20. Its earlier zero assignment cannot replace this read.

**First two fixed-address reads.** Still later, a computed pointer supplies a 32-bit read whose value is shifted left by ten. A byte value of eight is written at that pointer plus 17, and the fixed 32-bit location at numeric address 68 is read for a call receiving that shifted value.

After intervening dependencies, the same pointer-plus-17 destination receives byte value five. Numeric address 68 is then read again for another call receiving a newly returned value shifted left by two. The second fixed-address read is independent of the first.

Further word-store and byte-directed phases follow, including reads from computed word-bearing storage and selector rereads.

**Explicit clear and second retained-state snapshot.** The retained-state cell is explicitly assigned zero. Calls follow, then a computed 32-bit zero store at a returned base scaled by four plus 20. Only after that store is the retained-state cell reread.

This second snapshot survives subsequent dependencies. It supplies:

- A low-byte write through a fresh pointer-state read.
- Call arguments formed by shifting it left by two and logically right by six.
- A later byte write formed by logically shifting it right by 22 and truncating to eight bits.

The snapshot is not necessarily zero.

**Second and third pointer-state reads.** The second pointer-state read occurs at the first byte write using that retained-state snapshot. Its numeric value plus 17 is the destination.

After further dependencies, the pointer-state cell is read a third time. This third value plus 17 receives the snapshot’s right-shifted byte. That pointer-state value is retained across another call sequence and subsequently supplies a 32-bit read address scaled by 64. Neither earlier pointer-state value substitutes for it.

**Third retained-state snapshot.** The word obtained through that scale-64 read is stored at its own numeric value scaled by four plus 20. After this separate computed word store, the retained-state cell is read again. This third snapshot is multiplied by 33,554,432 and retained across calls to form a later 32-bit destination with an added offset of 20. The stored data is the previously read word.

**Third fixed-address read and subsequent derived read.** After additional byte-directed writes and calls, numeric address 68 is read a third time. Its 32-bit contents are stored at a returned value scaled by eight plus 20.

That returned value is separately masked to its low 30 bits and shifted right by 20. After more dependencies, a 32-bit read uses this derived value plus 68; its contents are stored at another returned base scaled by four plus 20. This derived-address read occurs after the third fixed-address read. It is a distinct event even when its address also equals 68.

### Publication and terminal repetition

A later unsigned 32-bit call result is shifted right by 18 and written to the publication cell before another call. The published value lies from zero through 16,383. Its retained value shifted right by another 19 bits is necessarily zero.

After further calls, selector reads, and word stores, a final shifted result is retained as an unsigned 32-bit value. A byte is read from numeric address 1, and the low byte of the shifted result is written at that selector plus 17.

The unconditional repeating phase then:

- Makes calls using the current shifted result and the previously read selector shifted left by 18.
- Rereads the selector byte at numeric address 1.
- Writes a byte at the newly read selector plus 17.
- Makes further calls that supply the next shifted result.

The first iteration’s byte is the initial retained unsigned value shifted right by 22 and truncated to eight bits. At the end of that iteration the retained write-value source becomes zero; every subsequent iteration writes zero.

The selector is reread each iteration. Its source address remains 1, but its contents and selected destination may change. No exit condition is represented.

## Side effects

Established side effects include indirect calls; 8-bit, 16-bit, and 32-bit writes; repeated shared-state reads; five reset assignments; retained-state assignments and snapshots; publication; and indefinite terminal activity.

Address-zero and other low-address accesses are explicit, not optional error cases. No recovery or rollback is visible. A fault or nonreturning dependency can leave all earlier effects observable.

No explicit allocation or release operation is identifiable. Dependency allocation, release, retention, ownership transfer, synchronization, atomicity, and thread safety remain **documented_only**. Passing an address does not establish an ownership transfer.

## Dependencies

F-b76dd04e6cb3 is the only supplied opaque function ID. No opaque IDs or contracts are supplied for the indirect callees. This contract therefore leaves their identities unresolved rather than inventing IDs or assigning familiar library roles.

Their unresolved interface includes computed targets, incompletely represented argument lists, 32-bit results, represented 64-bit results, and additional output channels used as values or destinations.

No dependency is assumed to preserve globals or pointed-to contents, return normally, retain or release memory, or obey a recovered semantic type.

## Acceptance examples

These are conditional static expectations, not executed tests.

- **Conditional selection:** Results 0, 0x40000000, 0x80000000, and 0xC0000000 select the expansion. Results 1 and 0x40000001 do not.
- **Pre-store branch snapshot:** If the boundary byte store aliases the branch word, the selected branch still passes the pre-store snapshot shifted left by two. Later dependency mutation does not change that saved argument.
- **Independent seed reads:** If the first, second, and third seed reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, assuming supported accesses.
- **Halfword truncation:** An odd numeric third-input address produces 0x8000 when shifted left by 15 and truncated to 16 bits; an even address produces zero.
- **Repeated writes:** With fourth input 0x1234 and supported nonaliasing destinations, the scale-128 location receives four halfword writes of 0x1234 followed by four halfword zero writes.
- **Clear does not replace reread:** If a dependency changes the retained-state cell after its explicit clear but before the second snapshot, that changed value supplies the later byte writes and arguments. The third snapshot is independently obtained after the subsequent computed word store.
- **Pointer-state changes:** Different second and third pointer-state values select different direct byte destinations. The later scale-64 word read uses the third value.
- **Fixed-memory changes:** Different contents observed at numeric address 68 on its three reads independently supply the two calls and later word store.
- **Publication:** An unsigned result of 0xFFFFFFFF publishes 16,383; zero publishes zero.
- **Terminal transition:** If the initial retained terminal value is 0x00400000 and the relevant selector reads yield seven, the pre-loop store writes zero at address 24 and the first loop store writes one there. Later iterations write zero at their freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose and actual dependency identities.
- Complete calling convention, implicit inputs, and output channels.
- Undeclared shared-cell widths and overlapping-storage relationships.
- Platform arithmetic for signed shifts, overflow, and address conversion.
- Endianness, alignment, access permissions, and memory-map behavior.
- Ownership, lifetime, concurrency, and dependency preservation guarantees.
- Fault delivery, external interruption, and nonreturning calls.
- Completeness of the represented control flow and arguments.

Annotations about omitted unreachable regions and overlapping symbols indicate representation uncertainty. They do not establish missing behavior.

## Evidence

This contract is based solely on the supplied static representation. No tools, implementation access, or runtime tests were used.

Established evidence includes distinct seed reads, the pre-store branch-word snapshot, five reset boundaries, three retained-state snapshots, three pointer-state reads, three fixed-address word reads, the later derived-address read, explicit access widths, unsigned range reductions, and unconditional terminal repetition.

Acceptance examples express conditional consequences of that evidence, not observed successful execution.
