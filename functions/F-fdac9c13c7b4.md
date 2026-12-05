<!-- Trusted provenance: F-fdac9c13c7b4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fdac9c13c7b4

## Purpose

F-fdac9c13c7b4 performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repeating call-and-byte-write sequence. The supplied static representation contains no normal return path.

Low-level initialization or device control is **inferred intent**, not an established purpose. Repeated clearing, narrow writes, and interleaved calls do not identify a device, protocol, or application-level success condition.

This contract distinguishes:

- **Established static evidence:** explicit operations, access widths, data dependencies, and displayed ordering.
- **Conditional interpretation:** consequences of an apparent 32-bit machine model, assuming preceding calls return and accesses complete.
- **documented_only:** behavior or environmental requirements not established by the supplied material.

Warnings identify omitted unreachable regions and overlapping global storage. The contract describes the visible representation; it does not establish complete executable fidelity.

## Interface

### Explicit inputs

| Position | Apparent representation | Established visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use. |
| Second | Opaque 32-bit value | No explicit body use. |
| Third | Address of a signed 16-bit quantity, apparently carried in 32 bits | Primarily treated as a numeric address for call arguments and write destinations. |
| Fourth | Opaque 16-bit value | Repeatedly stored with 16-bit width during the initial sequence. |

The absence of explicit uses for the first two inputs does not prove their irrelevance to the actual ABI. Implicit entry state and incompletely recovered calls prevent that conclusion.

Specification notation:

- $P$: numeric third-input address.
- $V$: fourth-input 16-bit value.
- $H$: apparent implicit 16-bit entry value.
- $J$: apparent implicit 32-bit entry value.
- $\operatorname{low}_n(x)$: low $n$ bits of $x$.
- $M_n(a)$: an explicit $n$-bit memory read at byte address $a$.

These labels are descriptive, not additional public parameters or source identifiers.

### Implicit inputs and globals

Execution also depends on an entry control-flow value, indirect-call results, secondary result channels, and globally identified storage.

Three descriptive global roles are important:

- **Address global:** supplies the early scaled clearing destinations.
- **Auxiliary global:** receives zero assignments and is subsequently read for word payloads, byte payloads, and a word destination.
- **Global address selector:** supplies numeric addresses for later byte writes and a captured base for another memory read.

These roles do not establish distinct nonoverlapping storage. Their exact layouts and overlap relationships are **documented_only**. A further global receives a call-derived value shifted right by eighteen.

### Output, completion, and preconditions

There is no explicit result value, completion status, cancellation input, or error return.

If all preceding operations complete, execution reaches an unconditional loop. Progress requires every executed indirect target to be callable and every executed memory access to be supported. A valid third-input address alone is insufficient: destinations also derive from globals, call results, bytes, and literal zero.

No recognizable allocation, release, reference counting, or ownership transfer appears directly. Dependency retention, allocation, release, and ownership effects remain **documented_only**.

## Behavior

### Arithmetic, widths, and layout

The apparent model has 32-bit numeric addresses and integers, 16-bit halfword accesses, 8-bit byte accesses, and some apparent 64-bit results separated into low and high 32-bit components.

The formulas below use **conditional 32-bit bit-vector arithmetic**: scaling and left shifts retain the low 32 bits; narrow stores retain only their destination width. This is not a claim of language-level signed-overflow behavior.

Addresses are byte addresses. Scaling a numeric pointer value is not ordinary traversal of a halfword array.

Byte order, alignment requirements, access-fault behavior, and atomicity are **documented_only**. An explicit unsigned-byte read yields 0–255; a read of a globally named scalar must not automatically be treated as such a byte read.

### Entry calls and initial stores

Four indirect calls precede the first explicit write:

1. A call receives $2P$ and $J \ll 4$.
2. A call has no explicitly represented arguments.
3. A call receives $2P$ twice.
4. Another call has no explicitly represented arguments.

The first target depends on implicit entry control-flow state. “No explicitly represented arguments” does not establish a zero-argument ABI.

The initial 16-bit stores write $V$ at $2P$, then $\operatorname{low}_{16}(H \ll 5)$ at $P$.

Eight store pairs follow. Each writes $128P$ before $64P$:

| Pair | Payload at $128P$ | Payload at $64P$ |
|---|---|---|
| First | $V$ | $\operatorname{low}_{16}(H \ll 5)$ |
| Second through fourth | $V$ | $\operatorname{low}_{16}(P \ll 7)$ |
| Fifth through eighth | Zero | $\operatorname{low}_{16}(P \ll 7)$ |

Every repetition is a separate write event. No null, bounds, or alignment check precedes these stores.

### Early address-global evaluations and clearing

The address global is evaluated **three times before the first clearing store**, in this order:

1. The first evaluation is captured for four later large-scale destinations.
2. The second evaluation determines the destination scaled by 32.
3. The third evaluation determines the destination scaled by 64.

Let their respective results be $G_1$, $G_2$, and $G_3$. Six 16-bit zero stores then occur in this order:

| Store | Destination |
|---|---|
| First | $64G_3$ |
| Second | $32G_2$ |
| Third | $2^{20}G_1$ |
| Fourth | $2^{19}G_1$ |
| Fifth | $2^{20}G_1$ |
| Sixth | $2^{19}G_1$ |

The last four destinations reuse the first captured value; they do not reread the global. Equality of all three evaluations requires an additional environmental assumption. No intervening call is needed for the distinction to matter if reads themselves are observable or the environment can change the location.

A separate reset-like global is then assigned zero. Its label does not establish a processor-reset action; exact width and overlap require external layout information.

### Interleaved call and halfword phases

The middle region alternates calls and halfword stores. Calls include all-zero argument groups, forwarding of earlier results, shifts by 2, 8, 16, and 19 bits, and forwarding of apparent low/high result components. Reset-like zero assignments separate several groups.

Several store groups use a base $B$ formed by shifting a call-derived 32-bit component left by sixteen. Their destinations include:

- $2B$;
- $B + ((B \mathbin{\&} \text{0x00FFFFFF}) \gg 14)$;
- $B$;
- $256B$;
- a returned displacement plus $256B$.

The initial doubled-base store precedes the masked-offset store. Some groups then repeat a doubled-base store and write the direct base. Other groups make additional calls before writing the displacement-based destination and then $256B$.

Payloads include zero, saved halfwords, narrowed shifted addresses, and narrowed call results. Under the conditional arithmetic model, $\operatorname{low}_{16}(B)$ and the low halfwords of $B \ll 2$, $B \ll 8$, and $B \ll 10$ are zero. This does not make their writes dispensable.

Not every derived halfword payload is necessarily zero. One displacement-based payload narrows

$\big((B \mathbin{\&} \text{0x3FFFFFFF}) \gg 20\big) \ll 15$.

Its retained value can be 0x0000 or 0x8000. Neither destination nor payload may be replaced by a generic clearing operation.

A later group derives a smaller numeric address from $(B \mathbin{\&} \text{0x00FFFFFF}) \gg 8$, writes its doubled address before its direct address, repeats doubled/direct updates of the original base, and clears further scaled destinations.

Another region explicitly fixes its address-driving quantities to zero. Intervening calls do not explicitly replace those captured quantities. Twelve 16-bit zero stores therefore target numeric address zero, followed by another reset-like zero assignment.

Later clearing uses a returned address and then several apparent secondary-channel addresses. Doubled destinations precede direct destinations; several doubled/direct pairs repeat. These addresses are unchecked.

### Byte-selected updates and word accesses

A recurring byte operation reads an unsigned byte at a computed selector position and writes at that byte’s numeric value plus 17. For this mechanism alone, destinations lie in the inclusive range 17–272.

Selector positions vary. They include scaled call results, scaled captured byte values, record-derived values, and numeric address 1. The selector byte is not a full-width pointer load.

Payloads include zero, narrowed shifted results, the low byte of a word read, and a saved unsigned word shifted right by 22. Calls commonly separate an initial update from a later update. A later selector read is a new event even when its position is unchanged.

Word stores use destinations with different scales, commonly a computed value plus 20. These scales do not establish one common record layout.

Some later groups read words at offsets 0 and 4 and pass an address at offset 12 to a call. These are established offsets, not proof of record size, bounds, ownership, or field meanings. Captured field values can survive calls while selector bytes are reread.

Direct byte updates also occur without byte selection. One pair writes the same narrowed saved payload at a computed base plus 17 and then base plus 1. Another later pair writes 8 and subsequently 5 at a captured base plus 17, with calls between them.

### Later global-read ordering

The following global accesses are distinct established events, not merely potential dependency effects.

**Auxiliary global lifecycle**

1. After the secondary-channel halfword-clearing groups, the auxiliary global is assigned zero through an expression whose captured input is zero.
2. Much later, after a call-result-derived word store, the auxiliary global is read and captured. Calls intervene before that captured value, shifted left by five, becomes a word-store payload. The payload is not a fresh global read.
3. After further record and byte-update phases, the auxiliary global is assigned zero again.
4. Five calls follow; a zero word is stored at a returned-value-derived destination. Only then is the auxiliary global reread and captured as an unsigned value $A$.
5. Further calls precede byte writes using $\operatorname{low}_8(A)$ and $\operatorname{low}_8(A \gg 22)$. Both payloads use that same capture.
6. Later still, the auxiliary global is freshly read to derive a word destination. Its value is scaled by $2^{25}$ and captured before another call group. A subsequent word store uses that captured destination plus 20.

The earlier capture, later zero assignment, post-call payload capture, and fresh destination-driving read are not interchangeable.

**Global address selector lifecycle**

An earlier read of the global address selector is captured as $S$. It immediately drives a zero byte write at $S+17$. Calls and another byte-update phase follow. The captured $S$, rather than a reread global, is forwarded to calls and later determines the explicit unsigned-byte read at $2S+1$.

In the later auxiliary-payload phase:

- A **fresh global-selector evaluation** determines the destination for $\operatorname{low}_8(A)$.
- After intervening calls, another **fresh evaluation** is captured as $T$ and determines the destination for $\operatorname{low}_8(A \gg 22)$.
- Further calls occur before a word is read at $64T$. This read uses captured $T$, not a newly evaluated selector.

If that word is $D$, a word store writes $D$ at $4D+20$. The subsequent fresh auxiliary-global evaluation supplies the separately captured destination for another store of $D$.

The source establishes capture versus reread. Whether dependencies change globals, and whether computed writes alias them, remain unknown. No preservation assumption may erase these distinctions.

### Separate numeric-address-68 reads

Numeric address 68 participates in four distinct word-read events:

| Event | Ordering and consumer |
|---|---|
| First direct read | After a word is read through a captured base and shifted left by ten, byte value 8 is written at that base plus 17. A fresh word read at address 68 supplies the second argument of a three-argument call; the shifted word supplies the first and third arguments. |
| Second direct read | Following that call group, byte value 5 is written at the same captured base plus 17. Another word read at address 68 supplies the second argument of a different call; its first argument is a preceding result shifted left by two. |
| Later direct read | After extensive intervening operations, a fresh word read at address 68 supplies the payload of a word store at $8R+20$, where $R$ is a newly obtained result. |
| Computed-displacement read | Define $Q=(R \mathbin{\&} \text{0x3FFFFFFF}) \gg 20$. After another call group, a word read at $Q+68$ supplies a word-store payload at a newly returned destination scaled by four plus 20. |

Under the conditional model, $Q$ lies between 0 and 1023. The computed read can therefore begin at addresses 68–1091, including potentially unaligned addresses.

Even when $Q=0$, the fourth event is a separate read, not reuse of any earlier address-68 value. Calls and writes separate these observations. No evidence establishes stable contents or a shared captured result.

### Final global update and terminal loop

A later unsigned call result shifted right by eighteen is written to another globally identified location. Additional byte clears, word stores, and calls precede the terminal phase.

The terminal selector-position quantity is explicitly zero. An unsigned byte is read at numeric address 1, and a data-derived byte is written at that selector plus 17.

Each unconditional iteration then:

- Makes an ordered group of five calls. The first receives the current forwarded value and the previously captured selector shifted left by eighteen.
- Rereads the unsigned byte at numeric address 1.
- Writes at the newly selected address plus 17.
- Makes a second ordered group of five calls, whose first receives the first group’s final result shifted left by two.
- Derives the next forwarded value from the second group’s final result shifted left by two.
- Sets the saved payload-driving quantity to zero.

The first in-loop payload is the low byte of the saved pre-loop quantity shifted right by 22. Subsequent in-loop payloads are zero. Selector reads continue, so destinations can change.

There is no exit test. A nonreturning dependency or failed access can prevent further iterations.

## Side effects

Direct effects include halfword and byte writes, word reads and writes, repeated global accesses, and indefinite indirect calls.

The sequence is not transactional. No rollback, cleanup, restoration, or recovery path is visible. An access failure can leave earlier effects intact; no explicit fault-to-status conversion is represented.

No direct logging, file, network, or memory-management operation is identified. Such dependency effects remain unknown.

Displayed sequencing establishes neither barriers nor atomicity, interrupt exclusion, concurrency safety, or storage nonaliasing. Repeated writes and reads remain distinct even when their values or numeric addresses coincide.

## Dependencies

F-fdac9c13c7b4 is the only supplied mapped opaque function ID. No mapped opaque IDs are available for external targets.

All calls are unresolved indirect dependencies, **documented_only**. Descriptions of call order or argument shape do not identify a callee. Similar target expressions must not be merged into an invented dependency identity.

Unresolved contracts include actual argument counts and widths, return-channel interpretation, register preservation, global mutation, memory effects, pointer retention, ownership, allocation, release, faults, and nonreturning behavior.

No dependency is established as pure, globally preserving, or memory-owning.

## Acceptance examples

These are conditional static acceptance examples, not executed tests.

1. **Initial order:** If the first four calls return, the first two stores write $V$ at $2P$, then $\operatorname{low}_{16}(H \ll 5)$ at $P$. Distinct writable destinations make a reversal observably inconsistent.

2. **Three early evaluations:** If the address-global evaluations yield 1, 2, and 3 respectively, clearing destinations are 192, 64, 1048576, 524288, 1048576, and 524288. One shared capture would produce different behavior.

3. **Narrowing:** For $H=\text{0x0801}$, its shifted halfword payload is 0x0020. No explicit overflow error is represented.

4. **Zero input:** For $P=0$, returning preliminary calls lead to an explicit store at address zero without prior rejection. Whether it completes is platform-dependent.

5. **Byte selection:** A selector byte of 0xFE selects address 271. It does not cause a pointer-sized load.

6. **Captured auxiliary payload:** If the post-call auxiliary read yields 0x004000AB, the associated byte payloads are 0xAB and 0x01, even if later calls change the auxiliary global.

7. **Fresh destination-driving read:** If a subsequent auxiliary read yields 3, its captured word destination is 0x06000014. The earlier byte-payload capture does not determine that destination.

8. **Selector freshness:** If successive global-selector evaluations yield different values, the associated byte writes can target different addresses. The later word read nevertheless uses its designated captured selector scaled by 64, despite intervening calls.

9. **Separate address-68 observations:** Different values returned by the two early address-68 reads must reach their respective calls. A later direct read supplies its own word-store payload. If $Q=1$, the computed-displacement read begins at address 69, not 68.

10. **Terminal behavior:** If all operations complete, the loop does not return. Only the first in-loop payload may depend on the saved pre-loop quantity; later payloads are zero, with freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, implicit entry state, and recovered-interface accuracy.
- Complete executable control flow, including omitted regions.
- Target architecture, byte order, alignment, and executable overflow behavior.
- Exact global widths, addresses, and overlap layout.
- Whether destinations are RAM, devices, aliases, or invalid storage.
- Dependency identities, preservation rules, failures, and ownership effects.
- Application-level intent and whether the terminal loop is intended behavior.

These unknowns do not make explicit read order, capture points, widths, or consumers unresolved.

## Evidence

Evidence is limited to the supplied static representation and its warnings. Established claims derive from explicit access widths, separate global evaluations, captured-value reuse, address calculations, call/store ordering, distinct address-68 consumers, and unconditional terminal repetition.

Initialization intent is inference. Platform behavior and dependency semantics are unknown.

No runtime tests have been performed.
