<!-- Trusted provenance: F-bddb2b423a35; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bddb2b423a35

## Purpose

F-bddb2b423a35 performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional terminal loop. No normal return is visible.

The established behavior is effect-oriented. Inputs and dependency results contribute to numeric addresses; direct stores have 8-, 16-, and 32-bit widths; global values are read at distinct points; and calls separate many related accesses. Preserving only final memory contents would not preserve the represented sequence.

A domain-level purpose—such as initialization, reset handling, or device control—is not established. Repeated clearing and recurring offsets suggest control-state manipulation, but that is **inferred intent**, not an interface guarantee.

This contract describes the supplied static representation. It does not establish executable reachability, architectural validity, or the behavior of unresolved dependencies.

## Interface

### Explicit inputs

| Position | Apparent representation | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use is visible. |
| Second | Opaque 32-bit value | No explicit use is visible. |
| Third | Pointer to a signed 16-bit quantity | Its numeric address is scaled for calls and stores; the original address also receives a 16-bit store. |
| Fourth | Opaque 16-bit value | Supplies repeated initial 16-bit stores. |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s sixteen bits. These are specification labels.

Scaling P means multiplying its numeric address, not advancing from P by an element count. No initial read of the 16-bit object at P is visible.

### Implicit inputs and global labels

The apparent explicit interface is incomplete. Early behavior also requires incoming control state for the first indirect-call target, an incoming 32-bit machine value, and an incoming signed 16-bit machine value. Later behavior consumes primary results, represented 64-bit results, and secondary machine outputs whose production convention is unresolved.

The following descriptive labels distinguish global access roles without asserting disjoint storage:

- **Address global:** a represented 32-bit value used for the early six-store clearing sequence.
- **First control global:** receives five explicit zero assignments.
- **Second control global:** receives two explicit zero assignments and supplies three later snapshots.
- **Byte-base global:** explicitly read three times to supply numeric byte-destination bases.
- **Final control global:** receives a late dependency-derived value.

Warnings about overlapping global symbols prevent assuming these locations are independent.

### Outputs, widths, and preconditions

No result or normal completion status is visible. If execution reaches the terminal loop and its operations continue completing, execution is indefinite.

Direct stores retain the low eight, sixteen, or thirty-two bits according to their width. Unsigned byte selectors are zero-extended before adding 17; that addition is not an 8-bit wrapping addition.

Address arithmetic is represented through 32-bit quantities. Several signed left shifts and multiplications lack an established portable overflow interpretation. Examples involving such arithmetic are conditional on nonproblematic operands or an explicitly assumed 32-bit low-bit machine interpretation. Endianness, alignment, address mapping, and exact storage widths of incompletely typed globals remain **documented_only**.

Safe execution requires valid call targets and readable or writable memory for every reached access, including low numeric addresses. No complete validity predicate or validation mechanism is supplied.

## Behavior

### Entry and argument-derived stores

Four indirect calls occur before the first direct store. The first receives 2P and the incoming 32-bit machine value shifted left by four. The third receives 2P in both visible argument positions. The second and fourth show no explicit arguments.

Let **H** be the low sixteen bits of the incoming signed 16-bit machine value shifted left by five. The following uninterrupted region contains eighteen 16-bit stores:

| Ordered group | Stores within the group |
|---|---|
| First pair | V at 2P; H at P |
| Second pair | V at 128P; H at 64P |
| Next three pairs | V at 128P; low sixteen bits of 128P at 64P |
| Final four pairs | Zero at 128P; low sixteen bits of 128P at 64P |

There are no intervening calls within these eighteen stores. Aliasing does not change their represented order. No null, range, bounds, or permission check is visible.

### Three address-global reads and six clearing stores

The six-store sequence is preceded by **three distinct reads** of the address global:

1. The first read supplies a retained snapshot for the final four destinations.
2. The second read supplies a retained destination equal to that snapshot multiplied by 32.
3. The third read supplies the first destination, equal to that snapshot multiplied by 64.

All three reads occur before the first store. The six stores then write 16-bit zero, in this order:

| Store | Destination |
|---|---|
| 1 | Third snapshot × 64 |
| 2 | Second snapshot × 32 |
| 3 | First snapshot × 1,048,576 |
| 4 | First snapshot × 524,288 |
| 5 | First snapshot × 1,048,576 |
| 6 | First snapshot × 524,288 |

There are no intervening calls in this read/store region. Nevertheless, the representation does not establish that separate global reads are interchangeable, particularly for externally changing or specially mapped storage.

### First-control clearing milestones

The first control global has exactly five explicit zero assignments in the visible body. Their placement is significant:

1. **After the six address-global clearing stores**, before the initial zero-argument call chain.
2. **After that initial chain**, before the next result-propagation chain.
3. **After the result-propagation chain**, before the large dependency-derived 16-bit update region.
4. **After that update region’s final two scaled zero-store pairs**, before the zero-derived call and store region.
5. **After the twelve-store zero-derived group**, before calls producing a primary destination and then secondary destinations.

The initial chain includes a call with four zero arguments and another with two zero arguments, each followed by a call with no explicit arguments. The next chain forwards dependency results, including a result shifted left by eight and repeated result arguments. No success check precedes their reuse.

The global’s descriptive role does not establish reset semantics or a reliable storage width.

### Dependency-derived 16-bit updates

The large update region repeatedly obtains dependency results, separates represented 64-bit results into low and high 32-bit portions, and forwards those portions or shifted forms into further calls.

Many store bases are formed by shifting a dependency-produced 32-bit quantity left by sixteen. Recurring destinations include:

- Twice such a base.
- The base plus its low twenty-four bits shifted right by fourteen.
- The base itself.
- The base multiplied by 256.
- That 256-scaled base plus another dependency result.

Values include zero, narrowed addresses, retained values from earlier groups, and narrowed dependency results. This is not a uniform clearing pass.

Some related stores are separated by calls. Dependencies can therefore encounter intermediate memory state and can change memory subsequently read by this function.

Under a 32-bit low-bit interpretation, a base formed by shifting left sixteen has zero low sixteen bits. Narrowing that base, or its further shifts left by eight or ten, to sixteen bits produces zero. This observation neither nullifies its destination nor removes the access.

The region concludes with stores through a masked-and-shifted address, repeated doubled-base/base pairs, and two pairs of 16-bit zero stores. The final pairs alternate destinations formed by multiplying an extracted value by 8,388,608 and 4,194,304. The fourth first-control clear follows these pairs.

### Zero-derived and secondary-result stores

A subsequent region explicitly sets retained arithmetic quantities to zero and makes several calls using zero-derived arguments. It then performs twelve uninterrupted 16-bit zero stores. Every destination in that twelve-store group reduces to numeric address zero under the represented zero arithmetic.

The fifth first-control clear follows this group.

Further calls produce a primary destination used for a doubled-address/base-address zero-store pair. Four separately exposed secondary results then supply additional destinations:

- Each of the first three supplies two repeated doubled-address/base-address pairs.
- The fourth supplies one doubled-address/base-address pair.

All these stores are sixteen bits wide. The secondary outputs’ calling convention, validity, and relationship to ordinary return values are unresolved.

The second control global is then assigned a zero-derived value. This is its first explicit clear.

### Byte selectors and word-field effects

A long middle region interleaves calls with byte-selected stores. A recurring pattern reads an unsigned byte from a computed address, adds 17 after zero-extension, and stores one byte at the resulting numeric address. Such destinations lie between 17 and 272 inclusive.

Stored bytes include zero, low bytes of dependency results or memory words, and bytes extracted by unsigned shifts. A selector is often reread after calls. The later clear may therefore target a different destination from the earlier store.

Other byte stores use direct base-relative offsets, including 1, 17, and 28. These must not be confused with selector-plus-17 destinations.

Recurring 32-bit stores use offset 20 from differently scaled numeric bases. Values include zero, retained scaled quantities, dependency results, and loaded words. The varying scales do not establish a common structure layout.

Two later memory-use regions read words at offsets 0 and 4 from computed bases and pass addresses twelve bytes beyond those bases to dependencies. This establishes access offsets, not allocation size or ownership.

### Distinct byte-base and second-control snapshots

The byte-base global is used directly, rather than through an unsigned byte selector, on three occasions.

**First byte-base read.** During the long byte-update region, a fresh read supplies a numeric base for an 8-bit zero store at base + 17. That snapshot also contributes to subsequent call arguments and later selector-address arithmetic. Its destination is not constrained to addresses 17–272.

**First later second-control read.** Later, after another direct 32-bit store, the function reads the second control global. This first snapshot is retained across calls. A subsequent 32-bit store writes that retained snapshot shifted left by five at a dependency-derived four-scaled base plus 20. It is not a fresh global read at the time of that store.

More call and memory-update regions follow, including the two fixed-address word reads described below and the two offset-0/offset-4 memory-use regions.

**Second second-control clear and snapshot.** The function explicitly clears the second control global again. Several calls follow, then a direct 32-bit zero store at a dependency-derived four-scaled base plus 20. Only after this direct store does the function read and retain its second snapshot of the second control global.

Both the calls and the intervening direct store can affect that snapshot. In particular, an alias between the direct store and global storage cannot be excluded.

**Second byte-base read.** After further calls, a fresh byte-base-global read supplies the destination base for a byte store of the second control snapshot’s low eight bits at base + 17. Calls also consume forms of that retained control snapshot, including a left shift by two and an unsigned right shift by six.

**Third byte-base read.** After further calls, another fresh byte-base read supplies a byte destination at base + 17. The stored byte is the low eight bits of the retained second control snapshot shifted right by twenty-two. This third byte-base snapshot is retained across another call group.

The function then reads a 32-bit word at **64 times that retained third byte-base snapshot**. Let **W** denote the loaded word. It stores W as a 32-bit value at 4W + 20.

**Third second-control read.** After that direct store, a fresh read of the second control global supplies a destination component multiplied by 33,554,432. The component is retained across calls, after which W is stored as a 32-bit value at that scaled component + 20.

Thus the three second-control snapshots have different roles: shifted word data, retained byte/call data, and a scaled word-destination component. None may be substituted for another merely because both explicit assignments to the global write zero.

### Fixed-address word reads and the later computed read

The visible body reads the 32-bit word at numeric address **68** three separate times:

1. After writing byte value 8 at a retained base + 17, the first read supplies an argument to one call group.
2. After intervening calls and a byte store of 5 at that same retained base + 17, a second read supplies an argument to a different call group.
3. Much later, after the second-control and byte-base snapshot sequence, a third read supplies the data for a direct 32-bit store at a dependency-derived value multiplied by eight, plus 20.

Intervening calls prevent treating these as one stable word. The byte transition from 8 to 5 is also part of the ordered effects.

After the third fixed-address read, a retained dependency value is reduced to its low thirty bits and shifted right by twenty. Following further calls, the function reads a word at **that extracted value + 68** and stores it at another dependency-derived four-scaled base + 20.

This computed-address read is distinct from the three fixed-address reads. Its extracted component ranges from 0 through 1,023, so its numeric address ranges from 68 through 1,091; alignment and readability remain unestablished.

### Final control update and terminal loop

Near the end, an unsigned dependency result shifted right by eighteen is assigned to the final control global. A later, independent result is also shifted right by eighteen for subsequent processing. It does not replace or redefine the value already assigned globally.

Further word stores and calls precede the loop. Immediately before entry, the function:

- Forms a retained 32-bit value from a dependency result shifted left by two.
- Reads the unsigned byte at numeric address 1.
- Stores the retained value’s low byte at the selector plus 17.

Each loop iteration contains five ordered indirect calls before its selected-byte store and five afterward. The first call uses the current shifted dependency value and the retained selector shifted left by eighteen.

The loop rereads address 1 before its byte store. The first iteration stores bits 22–29 of the retained pre-loop shifted value. At iteration end, that retained data value is explicitly set to zero. Consequently, later loop-body byte stores supply zero, while another dependency result continues updating the next iteration’s call argument.

The selector can change on every reread. There is no visible break, finite bound, or return.

## Side effects

Direct effects include repeated global assignments, distinct global snapshots, low-address accesses, and writes through explicit-input-, global-, and dependency-derived addresses. Read/store order matters where memory aliases or has externally observable access behavior. No architectural synchronization or memory-barrier guarantee is established.

No allocation, release, reference-count, or ownership-transfer protocol is established. Passing an address to a dependency does not prove borrowing, retention, modification rights, or release behavior.

No explicit error result, rollback, validation-failure branch, or cleanup path is visible. A fault or nonreturning dependency can leave all preceding effects in place. No transactional, thread-safe, or reentrant behavior is promised.

## Dependencies

**F-unknown-001** denotes the ordered stream of unresolved indirect-call occurrences. It is an opaque documentation ID, not a claim that all occurrences share one target or signature.

Visible interactions include zero arguments, shifted inputs, global snapshots, memory-derived words, primary results, paired 32-bit portions, and secondary machine outputs.

Dependency identities, signatures, global preservation, memory effects, ownership rules, error signaling, and termination are **documented_only**. Calls showing no explicit arguments must not be assumed argument-free under an authoritative machine calling convention.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Three early global snapshots remain distinct.** If the address-global reads yield 1, 2, and 3 in order, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

2. **Initial stores remain ordered.** If the entry calls return and destinations are valid, the first direct store writes V at 2P and the second writes H at P. Aliasing does not justify retaining only the final store.

3. **Zero-derived stores remain accesses.** Reaching the twelve-store group requires twelve represented 16-bit zero stores at address zero, not an empty operation.

4. **Second-control retention survives later modification.** If its first later snapshot is 3, the subsequent shifted word data is 96, even if a dependency changes the global before the store.

5. **Post-clear direct-store aliasing matters.** If the word store between the second clear and second snapshot overlaps the second control global, acceptance must reflect the resulting read, not assume the earlier clear fixes its value.

6. **Byte-base rereads and retention differ.** If the second and third byte-base reads produce 100 and 200, the corresponding byte destinations are 117 and 217. The later word read uses address 12,800 from the retained third snapshot, even if the global changes again.

7. **The third control snapshot selects an address.** If it is 2, the later destination is 67,108,884, including offset 20. The stored data is W, not the control snapshot.

8. **Fixed word reads remain separate.** If successive reads at address 68 produce 10, 20, and 30, the first two call groups receive 10 and 20 respectively, and the later direct store receives 30.

9. **Loop data changes after one iteration.** If the retained pre-loop shifted value is 0x00C00000, the first loop-body byte store supplies 3. Later loop-body stores supply zero; their destinations can still change.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and reliability of the apparent function boundary.
- Complete calling convention and required incoming machine state.
- Dependency contracts and secondary-output semantics.
- Exact global storage widths and overlap relationships.
- Overflow, alignment, endianness, and memory-map behavior.
- Exceptional or nonlocal control transfers.
- Dependency ownership and lifetime obligations.
- Whether omitted regions affect the represented interpretation.

These unknowns do not authorize invented validation, benign low-address fallbacks, stable-global assumptions, or a guessed initialization API.

## Evidence

**Established static evidence:** four entry calls; eighteen initial 16-bit stores; three address-global reads before six clearing stores; five first-control clears; twelve zero-derived stores; separate second-control and byte-base snapshots; three fixed-address word reads at 68; a distinct computed-address word read; and an unconditional terminal loop.

**Inferred intent:** clearing and recurring offsets may indicate control-state setup. No particular subsystem or resource model is established.

**Evidence limitations:** the supplied representation reports omitted unreachable regions and overlapping global symbols. Dependency bodies, an authoritative calling convention, and a memory-map specification are absent.

No runtime tests, execution traces, or implementation checks have been performed.
