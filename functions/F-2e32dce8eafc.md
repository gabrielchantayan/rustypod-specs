<!-- Trusted provenance: F-2e32dce8eafc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2e32dce8eafc

## Purpose

F-2e32dce8eafc performs a finite sequence of indirect calls and calculated-address memory accesses, then enters an unconditional repeating call-and-write cycle. The supplied static representation contains no normal return path.

**Established static evidence:** observable operations include byte, 16-bit, and 32-bit writes; shared-storage evaluations; calculated-address reads; and dependency calls whose results supply addresses, arguments, and payloads. Access order, repeated evaluations, and retained snapshots affect behavior.

**Inferred intent:** the finite prefix followed by persistent repetition could represent initialization and continuing processing. No application, device, protocol, or service purpose is established.

This contract describes the supplied representation’s behavioral dependencies. It does not establish executable fidelity or a complete portable invocation interface.

## Interface

### Explicit inputs

| Position | Represented width or form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use shown. |
| Second | Opaque 32-bit value | No explicit use shown. |
| Third | Pointer to a signed 16-bit quantity | Direct write destination and numeric operand in address and argument calculations. |
| Fourth | Opaque 16-bit value | Repeated opening write payload. |

Let **P** denote the third input’s numeric address and **V** the fourth input’s value. These are contract notation, not implementation identifiers.

The third input is not established to designate an array or bounded output buffer. Multiplication of its numeric address is not ordinary element indexing. No opening read of the original halfword at P is shown.

### Additional entry state

The representation consumes incoming state beyond the four explicit inputs:

- Control-related state contributing to the first indirect call target.
- A 32-bit quantity shifted left four for the first call.
- A signed 16-bit quantity, designated **H**, used in opening write payloads.
- Secondary machine results from dependencies, including addresses not represented as ordinary return values.

The complete entry convention and secondary-result convention remain **documented_only**.

### Outputs and preconditions

There is no established return value. If every reached call returns and every access succeeds, execution reaches an indefinitely repeating cycle.

Observable outputs are ordered memory effects and dependency effects. No success result, cancellation mechanism, rollback, or normal completion indication is shown.

Progress requires valid callable targets, readable and writable calculated addresses of the required widths, supported alignment, and compatible machine-state conventions. The function does not validate those conditions. A non-null P is insufficient.

## Behavior

### Widths, arithmetic, and shared storage

Byte, halfword, and word accesses have widths of 8, 16, and 32 bits respectively. Narrow writes retain the corresponding low payload bits. Some dependency results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately; this does not establish a native 64-bit return convention.

Unsigned right shifts are zero-filling. Numerous address calculations pass through 32-bit integer quantities. Signed overflow, left shifts involving negative values, pointer conversions, and address wrapping are not independently resolved. Examples requiring wraparound-style reasoning explicitly assume 32-bit bit-vector arithmetic.

Byte order is unavailable. A halfword or word value does not establish its constituent byte order.

The following labels distinguish shared-storage roles without asserting disjoint addresses:

| Label | Established role |
|---|---|
| **Shared G** | Evaluated three times after the opening halfword writes. |
| **Shared Z** | Assigned zero repeatedly during early processing. |
| **Shared N** | Assigned zero twice and later evaluated for separate payload and address calculations. |
| **Shared R** | Evaluated at three separated points for byte destinations, arguments, and retained addressing. |
| **Shared S** | Receives a dependency result shifted right eighteen. |

Exact aliasing is unresolved. The supplied material reports overlapping shared symbols. Shared R is converted to a 32-bit unsigned value for retained calculations, but its underlying storage access width is not established.

### Opening calls and halfword writes

Four indirect calls precede the first direct memory write:

- The first receives twice P and the additional incoming 32-bit quantity shifted left four.
- The second has no explicit arguments shown.
- The third receives twice P in both shown argument positions.
- The fourth has no explicit arguments shown.

The following halfword writes occur without intervening calls:

| Group | Destinations, in order | Payloads, in order |
|---|---|---|
| Initial pair | 2P, P | V; low sixteen bits of H shifted left five |
| Next pair | 128P, 64P | V; the same shifted-H halfword |
| Next three pairs | 128P, 64P | V; low sixteen bits of P shifted left seven |
| Final four pairs | 128P, 64P | Zero; the same shifted-P halfword |

Consequently, 128P receives four V writes followed by four zero writes. Address 64P receives one shifted-H write followed by seven shifted-P writes.

Any overlapping destinations must be interpreted through this access order.

### Three Shared G evaluations

Immediately afterward, Shared G is evaluated three times before the six resulting halfword stores:

1. The first evaluation is retained for four large-multiplier destinations.
2. The second supplies the destination multiplied by 32.
3. The third supplies the first destination, multiplied by 64.

The six stores write zero in this order:

| Order | Destination |
|---|---|
| 1 | Third evaluation × 64 |
| 2 | Second evaluation × 32 |
| 3 | First evaluation × 1,048,576 |
| 4 | First evaluation × 524,288 |
| 5 | First evaluation × 1,048,576 |
| 6 | First evaluation × 524,288 |

No explicit call separates the three evaluations. Nevertheless, the representation contains three evaluations, not one snapshot reused throughout. Conversely, the last four stores reuse the first retained value.

### Shared clearing and result-fed halfword processing

Shared Z receives separate zero assignments at multiple points, with calls between them. These effects are not a single consolidated initialization.

Early dependency groups consume explicit zeros, earlier results, an earlier result both unchanged and shifted left eight, and separately extracted halves of represented 64-bit results. No error predicate is tested before reuse.

The middle halfword phase operates on result-derived addresses rather than an established contiguous buffer. Address relationships include:

- A returned base and its numeric double.
- A base plus its masked low twenty-four bits shifted right fourteen.
- A base multiplied by 256.
- That scaled base plus a dependency-produced displacement.
- A reduced base formed from masked low twenty-four bits shifted right eight.

Payloads include zero, retained halfwords, low halves of shifted addresses, and low halves of call results. Some groups write to a doubled base, write elsewhere, and then write to the doubled base again. Those are distinct accesses.

Many bases are formed by shifting a 32-bit quantity left sixteen. Under 32-bit bit-vector arithmetic, such bases have zero low sixteen bits; several resulting halfword payloads are therefore zero. This does not make their destinations zero, and returned displacements remain relevant.

A later group derives addresses and payloads from explicitly zeroed retained arithmetic state. It performs twelve halfword zero writes to numeric address zero. Intervening calls do not cause fresh shared-storage reads to replace that retained state in the supplied representation.

### Secondary-result halfword writes

A result-fed call sequence obtains an address and writes halfword zero first at twice that address, then at the address itself.

Four following groups each make a call with three explicit zero arguments and then another call. Each group consumes a secondary machine-result address and writes halfword zero at the doubled address followed by the address itself.

The first three groups perform that ordered pair twice. The fourth performs it once. Address validity, lifetime, and ownership remain **documented_only**.

Shared N’s first zero assignment follows the fourth group.

### Byte routing and word storage

The next phase interleaves dependency calls, byte routing, word reads, and word stores.

A recurring routing operation reads an unsigned lookup byte and writes at the lookup **value plus seventeen**. It does not write seventeen bytes beyond the lookup address. Destinations obtained directly from this lookup value range from numeric address 17 through 272 inclusive.

Lookup addresses include scaled quantities plus one and quantities derived through successive eight-byte advances. Payloads include zero, shifted-result low bytes, low bytes of word reads, and upper selections from retained words.

Other writes directly target a calculated base plus seventeen or plus one without a lookup. Those destinations do not inherit the 17–272 bound.

Many word stores use a calculated base plus twenty. Their bases have different scales and origins; a common offset does not establish a shared object layout.

Calls separate some value-bearing writes from later zero writes. A later lookup evaluation supplies a fresh routing value. Retained word payloads, however, remain earlier snapshots when no new word read is represented.

Direct paired byte writes occur at offset seventeen before offset one. Another retained base receives byte value eight at offset seventeen and, after intervening calls, byte value five at that same offset.

Later accesses read individual words at a calculated base and base plus four, while forwarding base plus twelve to calls. These accesses do not establish a complete record type, allocation extent, or ownership model. A separate direct byte write uses a calculated base plus twenty-eight.

### Shared N: payload snapshots versus destination snapshot

Shared N is assigned zero after the secondary-result halfword groups. Numerous calls and memory operations occur before its first later evaluation.

Its three later evaluations have distinct consumers:

| Snapshot | Position and retention | Consumer |
|---|---|---|
| First | Read after a result-derived word store; retained across calls | Word payload shifted left five, stored at four times a later result plus twenty |
| Second | Read after a later explicit zero assignment, intervening calls, and a result-derived zero word store | Retained byte payloads and dependency arguments |
| Third | Read after a word read through retained Shared R state and an immediate word store | Destination multiplied by 33,554,432, then increased by twenty |

The first snapshot is not established to be zero merely because of the earlier assignment.

The second snapshot supplies its low byte to a later direct byte write. It is also passed shifted left two and unsigned-right-shifted six. After further calls, another direct byte write uses its unsigned-right-shift-twenty-two value truncated to eight bits. These operations use the retained second snapshot, not fresh Shared N evaluations.

The third snapshot supplies an address calculation retained across further calls. Its eventual store payload is a previously read word, not Shared N itself.

Neither zero assignment establishes the value of a later evaluation: intervening calls and unresolved aliasing cannot be assumed harmless.

### Shared R: three evaluations and retained addressing

Shared R has three explicit evaluation points separated by calls and other effects.

**First evaluation:** its converted value supplies a direct zero-byte destination at value plus seventeen. The retained value later supplies several arguments, including a left-shift-two argument. After intervening calls, a lookup at twice that retained value plus one routes another zero-byte write.

**Second evaluation:** much later, after Shared N’s second snapshot and further calls, Shared R supplies the direct destination receiving that snapshot’s low byte.

**Third evaluation:** after additional calls, Shared R is evaluated again for the direct destination receiving the byte selected from Shared N’s retained second snapshot by unsigned right shift twenty-two.

The third Shared R snapshot is then retained across five calls. A word is read at sixty-four times that snapshot. Designate this word **T**. T is immediately stored at four times T plus twenty.

Shared N is then freshly evaluated for its third snapshot. After another call group, T is stored at 33,554,432 times that snapshot plus twenty.

The word-read address depends on the retained third Shared R snapshot, not a later current value. The final destination depends on a fresh Shared N evaluation, not either earlier payload snapshot.

### Numeric address 68

The word at numeric address 68 is read separately on three occasions:

1. After the distinguished byte write of eight, for a dependency argument.
2. After intervening calls and the byte write of five, for another dependency argument.
3. Much later, for the payload of a word store at eight times a newly returned quantity plus twenty.

These values need not be equal.

The result determining the third store’s destination also supplies a retained reduced quantity: its masked low thirty bits shifted right twenty. This quantity ranges from zero through 1,023.

After further calls, a word is read at that reduced quantity plus 68 and stored at four times another result plus twenty. This is a separate access. Even when the reduced quantity is zero, the operation is a later read at address 68, not reuse of a prior snapshot.

### Shift-derived state and terminal cycle

An unsigned 32-bit dependency result is shifted right eighteen and assigned to Shared S. The retained shifted value is forwarded to calls. It has at most fourteen significant bits, so shifting it right another nineteen produces zero.

Later zero-payload stores retain result-dependent destinations. Zero payload does not imply a zero address.

Immediately before the terminal cycle:

- A dependency result is shifted left two.
- A byte is read at numeric address one.
- The low byte of the shifted result is written at the lookup value plus seventeen.
- The shifted result is retained separately for the first cyclic payload.

Each cycle contains ten calls with a routed byte write between the two five-call groups.

The first group’s first call receives the retained shifted-result argument and the retained lookup byte shifted left eighteen. After the fifth call, address one is read again. That fresh lookup byte determines the destination of the cyclic write.

The second five-call group begins with an argument derived from the first group’s final result shifted left two. Its final call supplies a fresh result, shifted left two for the next cycle’s first argument. The separately retained payload-producing quantity is then set to zero.

The first cyclic payload is the pre-cycle shifted value unsigned-right-shifted twenty-two and truncated to eight bits. Every later cyclic payload is zero.

Result-derived call arguments **are recomputed from fresh dependency results and may remain unchanged**. Fresh evaluation does not require numerical variation. Constant-return dependencies remain compatible with this behavior.

No termination predicate or normal return is represented.

## Side effects

Direct effects include ordered one-, two-, and four-byte writes; shared-storage and calculated-address reads; accesses to potentially overlapping destinations; twelve halfword writes at address zero; and repeated byte reads at address one.

No direct allocation, release, ownership transfer, synchronization, rollback, or state restoration is established. Dependencies may retain or release memory or produce other effects; absence of those behaviors cannot be assumed.

The function is not established to preserve globals, confine writes to caller-owned storage, or support reentrancy. Atomicity and concurrency guarantees are unavailable.

A fault or nonreturning dependency may interrupt execution after any preceding effects. No recovery or reversal is shown. Identical repeated writes cannot be collapsed solely because final memory contents would match.

## Dependencies

F-2e32dce8eafc is the only supplied opaque function ID. No opaque IDs are provided for its indirect dependencies. Their identities are therefore **documented_only**; no invented function identities or semantic names are assigned here.

Established dependency characteristics include:

- Computed indirect targets.
- Zero through four explicit argument positions.
- Consumed 32-bit results, represented 64-bit result pairs, and secondary machine results.
- Results reused as addresses, displacements, payloads, and subsequent arguments.
- No explicit error-status handling before reuse.

Calling conventions, target identities, side effects, return guarantees, and memory ownership are unknown. Calls without explicit arguments remain separate invocations. Behavioral grouping does not authorize merging calls or assuming that calls preserve shared storage.

## Acceptance examples

These are conditional obligations, not executed tests. Each assumes reached calls return and required accesses are supported.

### Opening order and truncation

With H equal to two and P equal to 512, under 32-bit bit-vector arithmetic, the shifted-H halfword is 64 and the shifted-P halfword is zero.

Acceptance still requires every opening write in order, including four V writes followed by four zero writes at 128P. Matching only the final contents is insufficient.

### Separate Shared G evaluations

If the three evaluations yield one, two, and three respectively, the six zero-halfword destinations are:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using one snapshot for all six destinations violates the represented dependencies.

### Shared N consumers

If the first later snapshot is three, the shifted word payload is 96 despite the earlier zero assignment.

If the second snapshot is 4,194,307, its low-byte payload is three, its unsigned-right-shift-six argument is 65,536, and its later upper-selected byte is one.

If the third snapshot is two, its destination is 67,108,884 under the stated arithmetic interpretation. The payload remains T, not two.

### Retained Shared R and fresh address-68 reads

If Shared R’s third snapshot is seven, the later word read uses address 448 despite intervening changes to Shared R. If the read yields nine, the immediate word store writes nine at address 56.

If successive address-68 reads yield seven, eleven, and thirteen, the first two supply their respective arguments and thirteen supplies the later store payload. A reduced quantity of four makes the subsequent calculated read use address 72.

### Routing and terminal transitions

A lookup byte of 200 routes a write to address 217. A later fresh lookup of three routes that later write to address 20.

If the pre-cycle shifted value is 4,194,304, the first cyclic payload is one. Later cyclic payloads are zero.

If every result supplying the next iteration’s first argument is 1,048,576, that argument is repeatedly recomputed as 4,194,304. Its unchanged value is acceptable: the calls and result-dependent recomputation must still occur.

Normal return after finitely many completed cycles would not match the supplied representation.

### Interrupted execution

An invalid access or nonreturning dependency establishes no requirement for an error code, rollback, or completion.

## Uncertainties

- **documented_only — Execution fidelity:** reported removed regions and overlapping shared symbols have not been independently checked against executable behavior.
- **documented_only — Arithmetic:** signed overflow, shifts of negative operands, pointer conversion, and address wrapping remain unresolved.
- **documented_only — ABI:** hidden inputs, secondary results, and complete argument and result conventions are unavailable.
- **documented_only — Dependencies:** identities, effects, ownership, memory retention or release, and return behavior are unknown.
- **documented_only — Memory layout:** mappings, extents, alignment, byte order, atomicity, and exact shared-storage aliasing are unavailable.
- **documented_only — Failures:** fault delivery, interruption, exceptions, and recovery behavior are not shown.
- **documented_only — Complete call trace:** the grouped description is not an exhaustive independently identified dependency-call catalogue.
- **Inferred intent only:** initialization, device control, dispatch, and persistent processing are possible interpretations, not established semantics.

## Evidence

The supplied static representation supports the described access widths, operation ordering, arithmetic dependencies, separate shared evaluations, retained snapshots, repeated address-68 reads, and unconditional terminal repetition.

The terminal cycle obtains a fresh dependency result and shifts it left two for the next iteration’s first argument. It contains no comparison or other constraint requiring that result or argument to differ from its predecessor. The separately retained payload state is set to zero after each cycle.

No runtime tests have been performed. No dependency bodies, executable memory map, complete ABI specification, or independent execution trace were available. Acceptance examples are conditional criteria, not observed executions.
