<!-- Trusted provenance: F-a41eeb926ca1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a41eeb926ca1

## Purpose

F-a41eeb926ca1 performs an ordered sequence of indirect calls, global-state accesses, and memory writes, followed by an unconditional loop. Its represented interface provides no result value, and its visible body has no normal-return path.

An application-level purpose is not established. Initialization or device control are possible interpretations of the repeated clearing and scaled-address accesses, but neither is a behavioral requirement. Memory locations are described by their observable roles, not by attached names.

This contract distinguishes:

- **Established static evidence:** access widths, data dependencies, explicit ordering, and control flow visible in the supplied representation.
- **Inferred intent:** possible application interpretations, not binding requirements.
- **documented_only:** unresolved architecture, dependency, and execution properties.

Every described operation is conditional on reaching it, successful execution of earlier accesses, and return from preceding dependencies.

## Interface

### Explicit inputs

| Position | Represented input | Visible use |
|---|---|---|
| First | Opaque 32-bit value | Not explicitly consumed |
| Second | Opaque 32-bit value | Not explicitly consumed |
| Third | Pointer to a signed 16-bit quantity | Used as an address and as a numerical operand in address and argument calculations |
| Fourth | Opaque 16-bit pattern | Repeatedly stored in the initial write block |

The third input does not establish an array, object layout, or allocation extent. Most initial destinations are numerical multiples of its address, not byte offsets into an object. A single writable 16-bit object at that address is insufficient to make the routine safe.

Absence of explicit uses of the first two inputs does not establish that unresolved dependencies cannot observe incoming machine state.

### Implicit inputs

The routine also consumes:

- Incoming control state that contributes to the first indirect target.
- Incoming 32-bit machine state used in an initial shifted argument.
- Incoming signed 16-bit machine state used in early stores.
- Global contents sampled at distinct points.
- Ordinary dependency results, including represented 64-bit results.
- Additional dependency-produced machine state outside ordinary return values.
- Bytes and 32-bit words read at computed or fixed numerical addresses.

The complete ABI supplying these inputs is **documented_only**.

### Result and preconditions

Observable outputs are calls, memory mutations, and global-state changes. No explicit return value or error result is represented.

Reaching an operation requires executable indirect targets, compatible calling conventions, and permitted accesses at every preceding effective address. Results used as addresses must be usable for the relevant access widths. No visible checks enforce these conditions.

Arrival at the terminal loop, with all subsequent dependencies returning, implies noncompletion. Earlier faults, nonreturning dependencies, and external interruption are not excluded.

## Behavior

### Numerical conventions and state notation

The following notation describes the contract, not implementation storage:

- **P:** numerical address of the third input.
- **D:** fourth input’s 16-bit pattern.
- **R:** low 16 bits of the incoming signed 16-bit state shifted left by five.
- **T:** low 16 bits of P shifted left by seven.
- **Seed global:** global supplying the early scaled clearing addresses.
- **Auxiliary global:** global cleared early, captured later, cleared again, and sampled again.
- **Destination-base global:** global sampled at three later points for byte destinations.
- **Clearing global:** recurring global explicitly assigned zero.
- **Status global:** global receiving a right-shifted dependency result.

These labels do not imply disjoint storage or application meaning.

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. Address calculations predominantly use 32-bit operands. Narrow stores retain only the destination-width bit pattern. Unsigned right shifts use zero fill.

Several signed left shifts and multiplications lack established overflow semantics. Conclusions using 32-bit modular arithmetic are conditional on that interpretation. Alignment, byte order, pointer conversion, and exact global-storage overlap are **documented_only**.

### Initial calls and 16-bit write trace

Four indirect calls precede the first explicit store:

1. A call receiving twice P and the incoming 32-bit state shifted left by four.
2. A call with no explicit arguments.
3. A call receiving twice P in both explicit argument positions.
4. A call with no explicit arguments.

All four are observable boundaries; discarded ordinary results do not imply absence of effects.

The following eighteen 16-bit stores then occur:

| Ordered group | Destinations | Values |
|---|---|---|
| 1 | 2P, then P | D, then R |
| 2 | 128P, then 64P | D, then R |
| 3 | 128P, then 64P; three consecutive pairs | D, then T |
| 4 | 128P, then 64P; four consecutive pairs | Zero, then T |

Repeated writes remain part of the trace even when their values coincide. Aliasing, device behavior, or external observation can make intermediate writes significant.

### Three early seed reads

The six subsequent zero stores do **not** all use one seed capture.

Before the first of those stores, the representation contains three ordered reads of the seed global:

| Read | Retained use |
|---|---|
| First | Supplies the final four destinations |
| Second | Supplies the destination scaled by 32 |
| Third | Supplies the first destination, scaled by 64 |

Let the observed values be S₁, S₂, and S₃ respectively. The six 16-bit zero stores occur at:

| Store order | Numerical destination |
|---|---:|
| 1 | 64S₃ |
| 2 | 32S₂ |
| 3 | 1,048,576S₁ |
| 4 | 524,288S₁ |
| 5 | 1,048,576S₁ |
| 6 | 524,288S₁ |

All three reads precede all six stores. No intervening indirect call separates these reads, but equality of their values is not established. Concurrent or externally driven mutation cannot be ruled out. Conversely, a store in this block does not cause the already captured destination values to be refreshed.

### Global clearing and result propagation

The clearing global is repeatedly assigned zero around indirect-call sequences. Some calls receive all-zero tuples; others receive earlier results, shifted results, or mixtures of zeros and retained values.

Several results are represented as 64-bit quantities. Their low and high 32-bit halves are consumed separately. High halves feed subsequent shifts, arguments, and address construction. Reducing these results to only their low halves would omit visible dependencies.

An explicit zero assignment establishes the value written at that boundary, not the global’s contents after later calls or potentially overlapping accesses.

### Derived 16-bit destinations

A substantial middle region constructs addresses from dependency results, especially high 32-bit halves shifted left by sixteen. Its write patterns include:

- A 16-bit store at twice a derived address.
- A 16-bit store at the derived address itself.
- A 16-bit store at that address plus its masked low 24 bits shifted right by fourteen.
- A 16-bit store at 256 times a derived address.
- A 16-bit store at that scaled address plus a dependency-result displacement.

Some values stored are zero; others are narrowed shifted addresses or retained values from preceding blocks. Calls between these stores remain observable and may affect other memory or globals.

Under a 32-bit bit-pattern interpretation, an address formed by shifting left sixteen has zero low sixteen bits. Narrowing further left-shifted forms of that address to 16 bits therefore yields zero. This arithmetic consequence does not establish a clearing or device-control purpose.

A later block contains twelve 16-bit zero stores whose addresses all evaluate to numerical zero from explicitly retained zero values. Intervening calls do not replace those retained values with unknown results. The block establishes attempted zero-address accesses, not that such accesses are valid or reachable on an ordinary protected system.

Subsequent clearing blocks use both ordinary dependency results and additional machine-state outputs as addresses. Those addresses are not visibly validated.

### Byte-selected writes and word fields

Many later operations read an unsigned byte and use its numerical value plus 17 as a byte-store destination. A selector of 0 through 255 yields a destination of 17 through 272. This is a one-byte selector read, not a full-width pointer load.

Selector-read addresses vary. They include scaled results plus one, scaled retained selectors plus one, and numerical address one. Calls separate many repeated reads. Neither the selector value nor the resulting destination may be assumed stable across those boundaries.

Other byte writes use wider bases directly. The 17–272 range does not apply to them.

The routine also accesses 32-bit fields at computed addresses plus 20 bytes. Visible scales include four, eight, sixteen, and larger powers of two. Similar offsets do not establish a common structure type or shared allocation.

Additional layout evidence includes:

- Separate 32-bit reads at offsets zero and four from derived bases.
- Passing an address twelve bytes beyond a base to dependencies.
- A byte write at a derived base plus 28 bytes.
- Paired byte writes at offsets 17 and one from wider bases.
- A byte location receiving 8 and later 5, with calls between the writes.

Some compound assignments require both a word-source read and a byte-selector read without independently establishing their relative evaluation order. Both precede the resulting store. Explicitly separated reads, stores, and call boundaries must remain distinguishable.

### Auxiliary-global read boundaries

The auxiliary global has three meaningful later reads, not one persistent value inferred from an earlier clear.

**Early clear and first capture.** An explicit zero assignment follows one of the dependency-output-based 16-bit clearing blocks. A long sequence of calls and accesses follows. The first later capture occurs immediately after a result-derived 32-bit field store. Its captured value is retained across subsequent opaque calls and later supplies a field-store value shifted left by five.

That first capture is not established to be zero. Neither the early assignment nor the dependency contracts justify global preservation across the intervening operations.

**Second clear and second capture.** Much later, after additional byte and word operations, the auxiliary global is explicitly assigned zero again. Five indirect calls follow. The routine then writes a 32-bit zero at a result-scaled address plus 20 and only afterward captures the auxiliary global again.

This second captured value is retained across further calls. It supplies:

- A byte-store value narrowed to eight bits.
- A dependency argument shifted left by two.
- A later unsigned-right-shifted argument.
- A subsequent byte-store value obtained by shifting right twenty-two and narrowing to eight bits.

The capture occurs after both the call sequence and the zero field store. Possible overlap of that field store with global storage remains unresolved.

**Third, independent read.** After a later word read and a field store described below, the routine independently reads the auxiliary global again. This fresh value is multiplied by 33,554,432 to construct an address base. That computed base is retained across another call sequence and then receives a 32-bit store at offset 20.

This third read must not be replaced by either earlier capture or by the last explicitly written zero.

### Destination-base global: three distinct samples

The destination-base global is read at three separate later points, with opaque calls between them.

| Sample | Immediate use | Further retained use |
|---|---|---|
| First | Byte zero store at sampled base plus 17 | Arguments and a later selector read at twice that captured base plus one |
| Second | Byte store at sampled base plus 17, using the low byte of the auxiliary global’s second capture | No substitution for the later third sample |
| Third | Byte store at sampled base plus 17, using the auxiliary capture shifted right twenty-two | Supplies a later word-read address scaled by 64 |

The first sample occurs before the auxiliary global’s first later capture. The second and third occur after its second capture.

After the third sample’s byte store, five indirect calls intervene before the routine reads a 32-bit word at 64 times that **captured third base**. It does not reread the destination-base global for this word access.

Let that word be W. The routine writes W as a 32-bit value at 4W + 20. It then performs the auxiliary global’s third independent read. After subsequent calls, it stores the retained W at 33,554,432 times that auxiliary sample, plus 20.

Thus both boundaries matter: the word address uses a retained destination-base sample, while the later field address uses a fresh auxiliary-global sample.

### Three fixed-address word reads and one displaced read

The routine independently reads a 32-bit word at numerical address 68 three times:

1. After a byte store of 8 at a retained base plus 17, the first read supplies an argument to an indirect call.
2. Five calls later, after a byte store of 5 to that same retained byte location, a second read supplies an argument to a different call.
3. Much later, another read supplies the value for a 32-bit field store at eight times a new dependency result, plus 20.

These are separate observations. No equality, caching, or preservation across calls is established.

A further word read uses **a computed displacement plus 68**. Its displacement is obtained from the result that selected the preceding eight-times field destination: mask to the low thirty bits, then shift right twenty. Its represented range is 0 through 1,023.

This displaced read therefore addresses numerical locations 68 through 1,091 before architecture-specific interpretation. It coincides with address 68 only when the displacement is zero. Its value is stored into another result-scaled 32-bit field after intervening calls.

### Final state changes and terminal loop

Near the end, an unsigned 32-bit dependency result shifted right eighteen is assigned to the status global. Before any destination-width conversion, that value lies between 0 and 16,383. The routine also performs further byte-selector reads at numerical address one, field stores, and call sequences before entering the loop.

Immediately before loop entry, a retained zero makes the selector-read address numerical one. The routine reads an unsigned byte there and writes the low byte of a dependency result shifted left by two to the selector plus 17.

Each completed loop iteration has:

- Five indirect calls before a fresh selector read at address one.
- A byte write at the newly selected destination plus 17.
- Five further indirect calls.
- A result from the second group retained in left-shifted form for the next iteration’s arguments.
- An explicit reset to zero of the retained value used for the shifted byte write.

The first call of an iteration uses the retained shifted result and the retained selector shifted left eighteen. The selector is refreshed only after the first five calls.

The first loop-body byte write uses bits 22–29 of the value retained on entry. Subsequent completed iterations write zero at that point because the write-value state was explicitly reset. Their destinations can still change because address one is reread each iteration.

No termination condition, success return, or error exit is visible.

## Side effects

The routine directly attempts 8-, 16-, and 32-bit writes, including repeated writes, low-address writes, and scaled-address writes. Global assignments and indirect calls are additional observable effects.

No explicit allocation or release is identifiable in the body. This does not establish that dependencies allocate nothing, release nothing, or retain no addresses. Ownership transfer, borrowing duration, retention rights, and release obligations are **documented_only**.

No rollback or recovery path is visible. Effects preceding a later failure are not visibly undone.

Synchronization, atomicity, reentrancy, and thread safety are not established. The separate-read requirements describe the represented trace; they do not supply a language-level concurrency model or guarantee successful concurrent execution.

## Dependencies

F-a41eeb926ca1 is the only supplied opaque function identity. The indirect dependencies have no resolved opaque IDs in the supplied identity map. Their identities are **documented_only**; no additional function IDs or preservation contracts are invented.

| Property | Established evidence |
|---|---|
| Target construction | Incoming control state initially; numerical target constructions later |
| Explicit arguments | Zero through four at visible call sites |
| Ordinary results | Ignored results, consumed 32-bit results, and split 64-bit results |
| Additional outputs | Machine-state outputs later used as addresses or arguments |
| Global preservation | Unknown |
| Ownership and retention | Unknown |
| Failure and nonreturning behavior | Unknown |

Similar-looking target constructions do not independently establish a shared dependency implementation.

## Acceptance examples

These are conditional static consequences, not runtime tests.

### Initial trace

For P = 2, D = 0x1234, and incoming signed 16-bit state equal to 3, with prior calls returning and accesses permitted:

- The first stores write 0x1234 at address 4 and 96 at address 2.
- The next pair writes 0x1234 at 256 and 96 at 128.
- Three pairs write 0x1234 at 256 and 256 at 128.
- Four pairs write zero at 256 and 256 at 128.

Emitting only the final values would lose the write trace.

For P = 0, all initial destinations coincide at zero; no null-input rejection is established. For P = 0x0200, T is zero after 16-bit narrowing, not 0x00010000.

### Distinct seed observations

If the three seed reads observe 1, 2, and 3 respectively, without overflow, the six zero-store destinations are:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using one sample for all six would contradict the represented dependencies.

### Retained versus fresh global values

Suppose the auxiliary global’s second capture is 0x004000AB. Its associated byte values are 0xAB and 1, regardless of later changes to that global.

If its third independent read instead observes 2, the later scaled field destination is 67,108,884. Using the earlier capture for that address would be incorrect.

If the destination-base global’s third sample is 3, its later word-read address is 192 even if opaque calls subsequently change the global. If that word yields 5, the immediate field store writes 5 at address 40.

### Fixed and displaced reads

If the three independent reads at address 68 observe 10, 20, and 30, the two call arguments use 10 and 20 respectively, and the later fixed-read field store uses 30.

A computed displacement of 4 makes the further word read occur at address 72, not 68.

### Selectors and noncompletion

A selector byte of 255 selects address 272. Reading a wider pointer would change both the access width and destination construction.

Successive terminal-loop selectors of 7 and 9 select addresses 24 and 26. They must not be collapsed into one cached selector.

Arrival at the loop with every dependency returning does not produce normal completion.

## Uncertainties

The following remain **documented_only**:

- Complete ABI and validity of the represented function boundary.
- Indirect dependency identities and contracts.
- Signed overflow, signed-shift, address-wrap, and pointer-conversion rules.
- Alignment, byte order, global widths, and exact storage overlap.
- Validity and meaning of low numerical addresses.
- Unspecified relative read ordering within some compound expressions.
- Dependency effects on memory, globals, ownership, and lifetime.
- Fault handling, asynchronous interruption, and reachability of later operations.

Initialization and device-control interpretations remain inferred intent only.

## Evidence

This contract uses the supplied static representation as behavioral evidence. Comments, attached names, prior prose, and reviewer feedback do not independently establish semantics.

The explicit accesses support the three early seed reads, the auxiliary global’s separate captures and reread, the destination-base global’s three samples and retained scaled word address, and the three independent fixed-address word reads distinguished from the displaced read.

No implementation access, runtime observations, or runtime tests have been performed. Successful execution, safe mappings, dependency semantics, and application purpose are not established.
