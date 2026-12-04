<!-- Trusted provenance: F-c9b0af5d6bd5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c9b0af5d6bd5

## Purpose

F-c9b0af5d6bd5 performs an ordered sequence of indirect calls, shared-state observations, and narrow and full-word memory writes, followed by unconditional repetition. Its visible outcome is an execution trace rather than a returned value.

**Established static evidence:** the supplied representation contains byte, halfword, and word accesses; calculated and fixed numerical addresses; five reset-associated zero assignments; two auxiliary-state assignments; dependency-derived addresses; and a terminal loop without a visible exit.

**Inferred intent:** the clearing bursts and repeated interactions resemble initialization and subsequent servicing. No particular device, protocol, object model, or application purpose is established.

This contract is conditional on the supplied representation accurately describing the relevant execution. It does not repair unusual addresses, infer missing dependency contracts, or equate separate shared-state observations.

## Interface

### Explicit inputs

| Position | Displayed width | Visible role |
|---|---|---|
| First | 32 bits | No explicit consumption is displayed. |
| Second | 32 bits | No explicit consumption is displayed. |
| Third | Pointer-shaped, addressing 16-bit storage | Its numerical address supplies shifted values and scaled destinations. |
| Fourth | 16 bits | Supplies repeated initial halfword-store values. |

The third input is not established to designate an array. Multiplying its numerical address by 2, 64, or 128 does not describe conventional indexing into a known allocation. No extent or capacity is supplied.

Additional execution inputs include incoming return-link-related state, another incoming register value, shared-state contents, memory contents, indirect-call results, and additional post-call register outputs. The four displayed arguments therefore do not determine the trace by themselves. Their apparent nonuse also does not establish that unknown dependencies cannot observe related machine state.

### Output and termination

No explicit return value is shown.

If execution reaches the terminal loop, accesses succeed, and dependencies return, normal return does not occur. Dependency nonreturn, faults, exceptions, or other control transfers remain unspecified; they are not represented as explicit error results.

### Preconditions

Traversing any execution prefix requires executable indirect targets, suitable calling conventions, readable sources, writable destinations, and whatever alignment and mapping the environment requires. Low numerical addresses may need to be accessible.

No visible null, bounds, alignment, allocation-size, or dependency-result validation establishes these conditions. Address-shaped results have no demonstrated validity or lifetime guarantee.

## Behavior

### Width and arithmetic rules

Direct accesses have displayed widths of 8, 16, or 32 bits. Some call results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately. This does not establish a language-level 64-bit return convention.

Descriptions of calculated addresses below use **conditional 32-bit machine arithmetic**, retaining the low 32 bits of additions, multiplications, and left shifts. This is not a claim that the displayed signed operations have defined high-level language semantics. Actual instruction semantics remain documented_only.

Byte and halfword stores retain the low 8 and 16 bits respectively. Unsigned byte loads yield 0–255. Byte order, access atomicity, and alignment rules are not established.

A captured value and the shared location from which it was read are distinct. Later dependency calls do not authorize replacing a captured value with a new read, nor do they establish that a new read equals an earlier observation.

### Entry and initial halfword burst

Eight indirect calls precede the first direct store. The first target depends on incoming return-link-related state. Later targets use code-related values and fixed displacements.

One early call receives twice the third input’s numerical address and an incoming register value shifted left four bits. Another receives two doubled address-shaped values. Their effects and calling conventions are unresolved.

Subject to the displayed relationships between the third input and its saved address-shaped copies, the first burst contains 18 halfword stores:

- A store of the fourth input at twice the third input’s address.
- A store at the third input’s address of that address shifted left 15 bits and narrowed to 16 bits.
- Four alternating pairs at 128 times and 64 times the address. The 128-times destination receives the fourth input. The first 64-times store receives the preceding shift-by-15 value; the remaining three receive the address shifted left seven bits, narrowed to 16 bits.
- Four more alternating pairs at those destinations, writing zero at the 128-times destination and the shift-by-seven value at the 64-times destination.

The shift-by-15 halfword is zero for an even address and 32,768 for an odd address. The shift-by-seven halfword retains only the original low nine bits, shifted upward seven places.

Aliasing does not collapse this sequence. Repeated writes remain separate displayed events even when their values or destinations coincide.

### Three shared-base observations

After that burst, a shared 32-bit base-like location is observed **three times before the first clearing store**.

| Observation order | Use |
|---|---|
| First | Supplies the final four clearing destinations. |
| Second | Supplies the second clearing destination. |
| Third | Supplies the first clearing destination. |

The six halfword stores all write zero, in this order:

1. 64 times the third observation.
2. 32 times the second observation.
3. 1,048,576 times the first observation.
4. 524,288 times the first observation.
5. 1,048,576 times the first observation again.
6. 524,288 times the first observation again.

These observations must not be replaced with one common snapshot without an established access contract. Even without an intervening displayed call, the evidence does not establish interchangeable reads.

### Reset-associated assignment boundaries

There are exactly **five explicit zero assignments** to the reset-associated shared location:

| Assignment | Displayed boundary |
|---|---|
| First | Immediately after the six shared-base clearing stores; before the first four-zero-argument call sequence. |
| Second | After that initial call sequence, including a call with two captured zero arguments and its following call; before the next four-zero-argument call. |
| Third | After the ensuing result-dependent call chain; before the chain that begins forwarding paired result portions. |
| Fourth | After the extensive dependency-derived halfword operations and their trailing clearing burst; before the next zero-derived call sequences. |
| Fifth | After the 12 zero-address halfword stores described below; before another paired-result and pointer-result call sequence. |

Their widths and overlap with other shared locations are not established. They are five ordered mutations, not one persistent initialization invariant. Dependencies between them may modify shared state.

### Dependency-derived halfword operations

Following the third reset-associated assignment, calls consume zeroes, shifted results, and low and high 32-bit result portions. Several high portions shifted left 16 bits become numerical bases.

Six such bases support successive four-store groups. For the first two, destinations are, in order, twice the base, the base plus a masked displacement, twice the base again, and the base itself. The displacement is the low 24 bits of the base logically shifted right 14 bits.

For the next four groups, the destinations are twice the base, that masked-displacement destination, an independently returned offset plus 256 times the base, and 256 times the base. Dependency calls intervene before the last two stores.

Under the conditional arithmetic interpretation, these groups write zero except for the first returned-offset store: its halfword is either zero or 32,768, selected by bit 20 of that group’s captured base. Shifting a base already formed by a left shift of 16 bits produces zero low halfwords in the other indicated cases. Zero data does not make a destination independent of its inputs.

The trailing burst uses the last such base and the low halfword of a dependency result. It writes at twice a masked-and-shifted derivative, at that derivative, and twice at both the doubled base and the base. It then performs four zero halfword stores, alternating between 8,388,608 and 4,194,304 times the base’s logical right shift by 16.

After the fourth reset-associated assignment, explicitly zero-valued intermediates feed calls and then **12 halfword stores at numerical address zero**, all writing zero. These are not guarded or redirected in the representation.

After the fifth reset-associated assignment, a returned address receives two zero halfword stores: first at twice its numerical value, then at the value itself. Four later additional-output address observations support further clearing bursts containing respectively four, four, four, and two halfword stores. Each burst alternates doubled-address and base-address stores.

### Auxiliary assignments and snapshot boundaries

The auxiliary shared location has exactly **two explicit assignments**:

- The first follows the last two-store additional-output clearing burst. Its value is derived from an explicitly zero-valued 32-bit intermediate and is zero under the displayed arithmetic.
- The second occurs much later, after an adjacent-word and upper-bit byte-write sequence and intervening calls. It explicitly assigns zero before a new call sequence and a later zero-valued word store.

Three subsequent observations have different lifetimes:

1. **First auxiliary snapshot.** It is captured after an intervening calculated word store, before calls consuming other captured results. After those calls, its captured value shifted left five bits supplies a word-store value at a dependency-derived fourfold-scaled destination plus 20. This is not a read at the eventual store.
2. **Second auxiliary snapshot.** Following the second assignment, five calls occur, then a zero word store at a returned value scaled by four plus 20. The auxiliary location is read after that store. This snapshot survives further calls and supplies low-byte and upper-bit-derived byte writes, as well as shifted call arguments.
3. **Third auxiliary snapshot.** Later, after a word load through the final shared address-basis snapshot and a store derived from that loaded word, the auxiliary location is observed again. This observation determines a destination scaled by 33,554,432. Calls intervene before a word is stored at that captured destination plus 20.

Neither assignment guarantees that any later observation is zero. Neither intervening calls nor direct stores may be assumed unable to affect these locations.

### Byte selectors, word accesses, and layouts

Much of the middle region alternates unresolved call chains with selector operations and word storage.

A recurring selector operation loads an unsigned byte from a calculated address, then writes a byte at the **loaded numerical value plus 17**. Such destinations lie between numerical addresses 17 and 272 inclusive. The loaded byte is not a demonstrated full-width pointer.

Other byte writes use a captured full address-like value plus 17 directly. Those destinations have no corresponding 17–272 restriction.

Written bytes include zero, low bytes of shifted results and loaded words, selected upper bits of captured words, and the literals 8 and 5. Some paired writes target offsets 17 and 1 of the same calculated base, in that order.

Word stores frequently use a calculated scale plus 20. Displayed scales include 4, 8, 16, and larger powers of two. These accesses do not establish one common structure or named field. Some later regions load adjacent words at offsets 0 and 4 and pass a calculated address at offset 12 to dependencies. No containing allocation size, ownership, or layout beyond those accesses is established.

Where a single displayed assignment contains both a selector load and a word load, their internal evaluation order is not independently validated here. Both provide inputs to the ensuing byte store.

### Three shared address-basis observations

The other shared address-basis location has **three displayed reads**:

1. An earlier selector-region observation directly determines a zero byte-store destination at its value plus 17. Its captured value is subsequently passed to dependencies and used to calculate a selector source at twice that value plus 1.
2. After the second auxiliary snapshot and further calls, a new observation directly determines a byte-store destination at its value plus 17. The stored byte is the low byte of the second auxiliary snapshot.
3. Following another dependency sequence, a final observation determines a byte-store destination at its value plus 17. The stored byte comes from the second auxiliary snapshot logically shifted right 22 bits.

The **third captured address-basis value is reused after further calls** for a word load at 64 times that value. This is not a fourth shared-location read. The loaded word then supplies both a value and a fourfold-scaled word-store destination.

The shared location’s access width and extension semantics are not independently established. Descriptions concern its displayed numerical uses, not a proven pointer or object type.

### Fixed numerical address 68

There are three distinct displayed 32-bit observations at **numerical address 68**:

- After a word load through an earlier calculated base and a direct byte write of **8** at that base plus 17, the first observation is passed as a dependency argument.
- Calls intervene, then **5** is written at the same captured base plus 17. A second observation at numerical address 68 is passed to another dependency.
- Much later, after further calls and mutations, a third observation supplies the value of a word store at eight times a returned 32-bit value plus 20.

These are separate inputs. The first two are not one cached value, and the third is not established equal to either. The ordering includes the direct writes of 8 and 5; aliasing and dependency effects cannot be excluded.

A subsequent word read is different: its source is **68 plus a calculated displacement**, formed from a captured result masked to 30 bits and logically shifted right 20. That displacement ranges from 0 to 1,023. Its loaded word supplies another calculated word store. Coincidence with numerical address 68 when the displacement is zero does not merge the observations.

### Final shared result and repeating phase

A dependency-derived unsigned 32-bit result is logically shifted right 18 bits and assigned to another shared location. The captured shifted value lies between 0 and 16,383. A later argument formed by shifting that captured value right another 19 bits is zero. No later shared-memory preservation follows from this arithmetic.

Before terminal repetition, further calculated word stores occur. A dependency-derived result shifted left two bits becomes the initial running value. The function reads a selector byte at **numerical address 1** and stores the running value’s low byte at selector plus 17.

Each loop iteration contains:

- An initial call receiving the current running value and the previously captured selector shifted left 18 bits, followed by further calls.
- A fresh selector-byte read at numerical address 1.
- A byte store at the newly observed selector plus 17.
- Further calls producing the next running value, again shifted left two bits.

The first in-loop byte store uses the low byte of the initial running value logically shifted right 22 bits: bits 22–29 of that captured value. Before repetition, its separate saved source is set to zero. All later in-loop byte stores therefore write zero under the displayed local-value relationships.

The selector remains freshly read on every iteration. The loop has no visible bound or exit.

## Side effects

Direct effects include ordered byte, halfword, and word accesses; fixed low-address reads; calculated and potentially aliased stores; shared-state mutations; and indefinite dependency interaction.

Unknown dependencies may additionally alter memory, shared state, devices, ownership, allocation state, exception state, or control flow. No preservation guarantee is supplied.

No allocation, release, ownership transfer, lock operation, rollback, or cleanup is directly established. Address-shaped inputs and results must not be classified as owned, borrowed, newly allocated, or automatically released.

Execution is not visibly transactional. Earlier stores remain part of a completed prefix if a subsequent access faults or a dependency does not return. Synchronization, reentrancy, concurrency safety, and access atomicity remain undocumented.

## Dependencies

F-c9b0af5d6bd5 is the only supplied opaque function ID. No opaque IDs or contracts identify the indirect dependencies; their identities remain **documented_only** rather than receiving invented IDs or source-derived names.

Observed call shapes include zero through four explicit arguments, 32-bit results, paired 32-bit result portions, and additional post-call register outputs. These are not validated ABI declarations.

Dependency contracts would need to establish target identity, input and output widths, register outputs, preservation rules, memory validity, ownership, return behavior, and exceptional control flow. None is assumed here.

## Acceptance examples

These are conditional criteria, not executed tests.

1. **Independent base reads.** If the first three base observations are respectively 1, 2, and 3, clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Access validity remains an environmental condition.
2. **Initial narrowing.** An odd third-input address yields 32,768 for the shift-by-15 halfword; an even address yields zero. Repeated initial stores remain distinct.
3. **Zero-address prefix.** If address zero is accessible and the relevant prefix completes, all 12 zero-derived halfword stores occur. They are not replaced by one store.
4. **Selector addressing.** A loaded selector of 200 directs its associated byte store to numerical address 217, not to the selector-source address plus 17.
5. **Fixed-address independence.** If address 68 yields 11 at the first observation, 22 at the second, and 33 at the third, the two dependencies receive 11 and 22 respectively, and the later eightfold-scaled word store receives 33.
6. **Captured auxiliary value.** If the first auxiliary snapshot is 7, its later shift-by-five word-store value is 224 even if a dependency changes the shared location before that store.
7. **Captured address basis.** If the final address-basis observation is 9, the later reused word-load address is 576. A subsequent shared-location change does not itself change that captured address.
8. **Loop transition.** If the initial running value is 16,777,216, the first in-loop byte store writes 4. Subsequent in-loop stores write zero, while re-reading the selector each time.
9. **Interrupted execution.** A nonreturning dependency after completed writes does not imply rollback, cleanup, or an error return.

## Uncertainties

The following remain **documented_only**:

- Function-boundary accuracy and indirect-call conventions.
- Actual instruction semantics for signed shifts and overflow.
- Shared-location widths, overlap, access semantics, and extension rules where not established.
- Byte order, alignment, mappings, and atomicity.
- Dependency identities, effects, and additional register outputs.
- Address validity, lifetime, ownership, and exceptional behavior.
- Whether apparent zero-address accesses execute on the actual machine.
- Exact ordering of multiple source loads within individual displayed expressions.
- Subsystem purpose and behavior of omitted regions.

Removed-region annotations do not independently establish reachability or authorize reconstructing omitted behavior.

## Evidence

The evidence is the supplied static representation: explicit access widths, arithmetic relationships, ordered direct operations, separate shared observations, captured-value reuse, fixed-address word reads, assignment boundaries, and unconditional terminal repetition.

Incomplete machine-state inputs, unresolved call interfaces, overlapping-symbol warnings, and omitted-region annotations limit executable interpretation. Purpose remains inferred; unresolved properties remain documented_only.

No runtime tests, dependency inspection, implementation access, or independent instruction-level validation have been performed.
