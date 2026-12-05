<!-- Trusted provenance: F-ca04da1b964e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ca04da1b964e

## Purpose

F-ca04da1b964e performs an ordered sequence of indirect calls, global observations, and memory writes, then enters an unconditional repeating phase. The supplied representation contains no normal return.

Its application-level purpose is **documented_only**. Clearing storage and publishing transformed numeric values suggest initialization or state sequencing, but do not establish a device, protocol, object model, or completion state.

The operation is not confined to storage addressed by its explicit pointer argument. Destinations also arise from globals, dependency results, loaded bytes, and numeric address construction, including address zero.

All later behavior is conditional on preceding calls returning and preceding memory accesses completing.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the supplied body. |
| Second argument | 32 bits | No explicit use in the supplied body. |
| Third argument | Pointer to a signed 16-bit quantity; converted to a 32-bit numeric address | Direct and scaled halfword destinations; dependency arguments. |
| Fourth argument | 16 bits | Repeated opening halfword writes. |

The absence of explicit uses of the first two arguments does not establish their irrelevance to an unresolved calling convention or to indirect dependencies.

### Additional incoming state

The body consumes the following execution state without an earlier visible definition:

- A control-link value used to select the first indirect target.
- An incoming 32-bit register value, used after a left shift by four.
- An incoming signed 16-bit register value, used after a left shift by five.

How callers supply this state is **documented_only**.

Secondary result-register values exposed by later calls are **dependency outputs**, not established incoming requirements on the caller. They subsequently supply addresses and arithmetic operands. The body also consumes primary 32-bit results and represented 64-bit result aggregates.

Global and fixed-location contents are further environmental inputs, sampled at the boundaries described below.

### Outputs, widths, and preconditions

There is no declared result value and no visible normal return. If calls and accesses continue completing, execution eventually repeats indefinitely.

For descriptive notation:

- **P** is the third argument’s numeric address.
- **V** is the fourth argument’s 16-bit pattern.
- **H** is the low halfword of the incoming signed halfword shifted left by five.
- **K** is the low halfword of P shifted left by seven.

Explicit accesses use 8-bit bytes, 16-bit halfwords, and 32-bit words. Numeric addresses and ordinary arithmetic intermediates are represented as 32 bits. Aggregate results contribute separate low and high 32-bit portions.

Narrowing retains the low 8 or 16 bits. Explicit unsigned right shifts are logical. Signed shifts, signed overflow, pointer conversion, and overflowing address construction require target interpretation. Modular arithmetic examples below are conditional 32-bit bit-vector expectations.

Continuation requires every selected call target and accessed address to be usable under the actual execution environment. No visible null, range, alignment, dependency-status, or termination checks establish arbitrary inputs as valid.

## Behavior

### Opening calls and halfword writes

Four indirect calls precede the first explicit memory write:

1. A call selected using the incoming control-link value receives twice P and the incoming 32-bit value shifted left by four.
2. A call has no explicit arguments.
3. A call receives twice P in both explicit argument positions.
4. A call has no explicit arguments.

“No explicit arguments” does not mean that a dependency observes no other execution state.

The subsequent halfword-write order is:

| Group | Ordered writes |
|---|---|
| First pair | V at 2P; H at P |
| Second pair | V at 128P; H at 64P |
| Next three pairs | V at 128P; K at 64P |
| Final four pairs | Zero at 128P; K at 64P |

These destinations are scaled numeric addresses, not offsets within an allocation rooted at P. No explicit read of the original halfword at P precedes its replacement. Repeated writes remain separate events.

### Three global address-seed observations

A global address seed is read three times before the next halfword store. Let A, B, and C be its first, second, and third observations.

A is retained for the final four stores. B constructs the second-written destination. C constructs the first-written destination. The ordered zero-halfword destinations are:

| Store | Destination |
|---:|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

There is no intervening dependency call between these three reads, but their equality is not established. Collapsing them into one observation would require additional assumptions about storage stability and external mutation.

### Reset and dependency-derived halfword processing

A global designated **G-reset** is assigned zero at five separated points before the byte/word-processing region. Calls and writes separate these assignments; none guarantees that the global remains zero.

Intervening call sequences consume zeros, previous results, aggregate-result halves, and shifted values. Results become addresses without visible validation.

Recurring halfword destinations are formed from a dependency-derived value shifted left by sixteen. Related destinations include:

- Twice that constructed address.
- The address plus its low 24 bits shifted logically right by fourteen.
- The address multiplied by 256.
- That multiplied address plus a later dependency result.

Values include zeros, retained halfwords, narrowed shifts, and the low halfword of a dependency result. Some values are captured before calls and written afterward. Under a 32-bit bit-vector interpretation, several narrowed values are necessarily zero because the preceding shifts clear their low bits. This does not eliminate the accesses.

A later zero-derived phase performs **twelve separate zero-halfword stores at numeric address zero**. The visible address-producing values remain zero throughout that phase. Address zero must support those accesses for execution to continue.

Another call sequence supplies an address receiving zero at twice the address, then at the address itself. Four subsequent groups use secondary dependency-result state as addresses: the first three perform that pair twice, and the fourth performs it once.

### Byte selection and word processing

The following region interleaves calls with byte and word accesses.

A recurring explicit unsigned-byte read supplies a numeric destination selector. If the byte is b, the corresponding byte destination is b + 17, within numeric addresses 17–272 inclusive. The selector is not an offset relative to its source object.

Byte values written through this mechanism include zero, narrowed shifted dependency results, low bytes of loaded words, and narrowed logical-right-shift results.

Other stores use computed bases directly. Their destinations do not inherit the byte-selector bound.

| Access family | Established access |
|---|---|
| Computed base plus one | Unsigned-byte read or direct byte write |
| Explicit byte selector plus seventeen | Byte write bounded to addresses 17–272 |
| Other computed base plus seventeen | Direct byte write, without that bound |
| Scaled numeric seed plus twenty | 32-bit word read or write |
| Computed base plus twenty-eight | Direct byte write |
| Base and base plus four | Separate 32-bit word reads |

Word destination scales include four, eight, sixteen, and larger factors. Written values include zero, dependency results, scaled addresses, and values loaded from global, fixed, or computed storage.

In two later regions, words at a scaled base and base plus four are consumed, while base plus twelve is passed to dependencies. These observations do not establish allocation size, payload length, or a complete record layout.

When a selector read and a value read feed one store, both precede that store. Their mutual evaluation order is not always established. Calls separating accesses preserve distinct observation boundaries.

### Three G-selector observations

The global designated **G-selector** is explicitly read three times:

| Observation | Capture and use |
|---|---|
| First | Converted to unsigned 32 bits, retained, and used for a zero-byte write at captured value plus seventeen. It also contributes to later call arguments and an explicit byte-load address. |
| Second | Read when constructing a byte destination at offset seventeen. The written byte comes from the second G-state sample described below. |
| Third | Converted to unsigned 32 bits, used for another byte destination at offset seventeen, and retained across calls for a word read at sixty-four times the captured value. |

These are separate observations. None is established as an unsigned-byte load: the declaration and storage width are absent.

Consequently, the 17–272 destination bound does not apply to these global-derived stores. A later explicit byte load using a captured global-derived value as its source address does produce a byte-bounded selector, but does not narrow the earlier global observation retroactively.

### Three G-state observations

The global designated **G-state** is explicitly cleared before the byte/word region and again much later. Its three reads have distinct capture boundaries.

**First observation.** A transformed dependency result is stored as a word at four times an aggregate result’s high portion, plus twenty. G-state is sampled immediately afterward, before further calls. A later store writes this captured sample shifted left by five at a dependency-derived destination scaled by four and offset by twenty. That store does not reread G-state.

**Second observation.** After the later clear, a call group executes and a zero word is stored at a dependency-derived destination scaled by four and offset by twenty. G-state is then sampled.

The captured second sample supplies:

- Its low byte, written using the second G-selector observation.
- Call arguments including a left shift by two and a logical right shift by six.
- The low byte of a logical right shift by twenty-two, written using the third G-selector observation.

The earlier clear does not prove that this sample is zero. Later changes do not refresh the captured sample.

**Third observation.** After further calls, a word is read at sixty-four times the captured third G-selector value. Let L denote that word. L is stored at numeric address 4L + 20.

Only after that read and store is G-state sampled a third time. The new sample is multiplied by 33,554,432 to retain a destination base across another call group. A subsequent word store writes L at that base plus twenty.

Under modular 32-bit arithmetic, this multiplication retains only the sample’s low seven bits in the base. The represented signed multiplication’s target semantics remain unresolved.

### Fixed-word observation boundaries

There are **three explicit 32-bit reads at numeric address 0x44**, followed later by a further word read at 0x44 plus a computed displacement. They must not be treated as one captured fixed value.

| Observation | Boundary and consumer |
|---|---|
| First read at 0x44 | Occurs after a direct byte write of eight at a computed base plus seventeen. The observed word supplies an argument to the next dependency call. |
| Second read at 0x44 | Occurs after intervening calls and a direct byte write of five at that same computed base plus seventeen. This fresh word supplies an argument to the next dependency call. |
| Third read at 0x44 | Occurs substantially later, after further calls and memory processing. Its value is copied into a computed word destination. |
| Read at 0x44 plus displacement | Occurs after the third observation’s destination write and another intervening call group. Its value supplies a different computed word store. |

For the third observation, let R be the relevant 32-bit dependency result. The destination is 8R + 20. The displacement retained for the fourth observation is R masked to its low thirty bits, then shifted logically right by twenty. It therefore lies between 0 and 1,023 inclusive.

After the intervening call group supplies another destination result S, the fourth observation reads a word at 0x44 plus that retained displacement and writes it at 4S + 20. No dependency call is shown between this fourth read and its consuming store.

The ordering is therefore:

- Byte eight is written before the first fixed-word read and its consuming call.
- Byte five is written later, before the second fixed-word read and its consuming call.
- Much later, a third fixed-word observation supplies a computed word store.
- Calls intervene before the displaced word observation supplies another store.

Neither earlier observations nor intervening writes establish later observed values. The displacement may be zero, making the fourth source address 0x44 again; it is still a fresh read. Nonzero displacements may require target-specific alignment support.

### Status assignment and terminal repetition

A global designated **G-status** receives a dependency result shifted logically right by eighteen. The assigned numeric value lies within 0–16,383. Later calls consume the captured shifted value; preservation of the global assignment is not established.

Before terminal repetition, an address-producing seed is zero. A dependency result shifted left by two supplies a 32-bit value. An unsigned byte is read from numeric address one, and the shifted value’s low byte is written at the selected byte plus seventeen. The shifted value is also retained separately for the first iteration.

Each iteration performs:

- Five indirect calls; the first receives the current shifted result and the preceding captured selector shifted left by eighteen.
- A fresh unsigned-byte read from address one.
- A byte store at the newly selected destination plus seventeen, using the low byte of the separately retained value shifted logically right by twenty-two.
- Five further indirect calls.
- Capture of a new result shifted left by two for the next iteration’s argument, while the separately retained byte-source value becomes zero.

Thus the first iteration’s byte depends on the pre-loop retained value. Subsequent iterations write zero at this point, but their destinations can change because the selector is reread.

There is no visible exit condition or return.

## Side effects

Direct effects include halfword, byte, and word writes to argument-derived, global-derived, dependency-derived, low numeric, and zero-derived addresses, plus assignments to G-reset, G-state, and G-status.

Repeated stores and fresh reads are distinct interactions even when addresses or values coincide. Aliasing may allow writes to affect later observations, including fixed words and globals. The supplied overlap warning prevents assuming that descriptively distinct globals occupy independent storage.

No explicit allocation or release operation is identifiable. Dependencies may nevertheless allocate, release, or mutate storage. No ownership transfer, borrowing lifetime, memory-preservation guarantee, or global-preservation guarantee is established.

There is no visible rollback, atomic transaction, synchronization protocol, or reentrancy guarantee. No checked error result or recovery path is established. Earlier effects are not visibly undone if a later access faults or a dependency fails to return; fault handling itself is **documented_only**.

## Dependencies

The supplied map identifies this operation as **F-ca04da1b964e**, but supplies no opaque function IDs for its indirect callees. Those identities are **documented_only: unresolved opaque function IDs**. No replacement identities are invented.

Observed dependency interfaces include explicit arguments, primary 32-bit results, represented 64-bit aggregates, and secondary result-register outputs. Secondary outputs are consumed after calls as addresses or arithmetic inputs; they are not additional caller-provided entry arguments.

Similar target-construction patterns do not prove common identity, calling convention, or purpose. Unused results do not make calls unobservable.

Dependency contracts for mutation, ownership, release, error signaling, preservation, and eventual return are unavailable.

## Acceptance examples

These are conditional static expectations, not executed tests. Each assumes the required calls return and accesses complete.

1. **Opening trace.** V equal to 0xBEEF is written at 2P before H is written at P, and before the writes at 128P.

2. **Halfword narrowing.** For P equal to 0x00000201, K is 0x0080 under the stated bit-vector interpretation.

3. **Independent seed reads.** If A, B, and C are 1, 2, and 3, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in order.

4. **Selector distinction.** An explicitly loaded byte of 0xA0 selects destination 0xB1. A G-selector conversion yielding 0x00000100 instead selects 0x00000111; no supplied declaration restricts that global observation to eight bits.

5. **Captured state.** If the first G-state sample is 3 and later calls change the global to 9, its consuming shifted store uses 96, where the shift is defined. It does not use 288.

6. **Later state samples.** A second G-state sample of 0x004000A5 supplies bytes 0xA5 and 1. A third sample of 2 retains destination 0x04000014 for L under the stated arithmetic interpretation.

7. **Distinct fixed-word observations.** If the first, second, and third reads at 0x44 observe 0x11, 0x22, and 0x33, the first consuming call receives 0x11 after the byte-eight write, the second receives 0x22 after the byte-five write, and the later computed word store receives 0x33. Reusing the first sample for either later consumer violates these boundaries.

8. **Displaced observation after calls.** For R equal to 0x00400000, the third fixed-word value is written at 0x02000014 and the retained displacement is four. After the intervening calls, a fresh word from 0x48 supplies the store at 4S + 20. Its value need not match any observation at 0x44.

9. **Zero displacement.** If the displacement is zero and intervening activity changes the word at 0x44, the fourth observation uses the newly observed word, not the third captured value.

10. **Zero-address phase.** Reaching this phase requires twelve separate zero-halfword stores at address zero. An unsupported access can prevent all later behavior.

11. **Status and repetition.** A status-source result of 0xFFFFFFFF assigns 0x00003FFF. A pre-loop retained value of 0x00400000 supplies byte 1 in the first iteration and zero in subsequent iterations, with freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- Application purpose and meanings of written state.
- Complete entry convention and indirect dependency identities.
- Target arithmetic, pointer-conversion, and overflow rules.
- Alignment, byte order, accessibility, and volatility.
- Global declarations, widths, signedness, and overlap relationships.
- Dependency mutation, ownership, allocation, release, failures, and nonreturn behavior.
- Effects of representation-recovery limitations on the apparent function boundary and control flow.

Fixed storage is not established as immutable. Dependency calls are not established as preserving globals or memory.

## Evidence

This contract is based solely on static inspection of the supplied representation. **No runtime tests have been performed.**

**Established static evidence:** access widths; opening call and write order; three address-seed observations; three G-selector observations; three G-state capture boundaries; three separate reads at 0x44 and a later displaced word read; the byte-eight and byte-five ordering; dependency-result consumption; global assignments; and unconditional terminal repetition.

**Inferred intent:** initialization-like or state-sequencing behavior. This interpretation is not required behavior.

**Unknown:** dependency semantics, actual address mappings, target arithmetic details, ownership, and application outcomes.

Warnings about removed unreachable regions and overlapping globals limit confidence in recovered structure. They do not establish missing branches, stable storage, conventional object-relative addressing, or eventual normal return.
