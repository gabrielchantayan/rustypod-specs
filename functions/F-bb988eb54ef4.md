<!-- Trusted provenance: F-bb988eb54ef4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bb988eb54ef4

## Purpose

F-bb988eb54ef4 performs an ordered sequence of indirect calls, address-derived memory accesses, narrow stores, global-storage operations, and word propagation, then enters an unconditional loop.

**Established static behavior:** the supplied representation contains no normal-return path. Reaching any later effect requires all preceding calls to return and all preceding accesses to complete.

**Inferred intent:** no application-level purpose is established. The access patterns alone do not prove initialization, device control, reset handling, or supervisor behavior.

**Coverage limitation:** the generated-address and long byte/word regions below describe selected ordered subsequences rather than every represented call and access. Omitted sequencing is a documentation limitation, not evidence that the supplied representation leaves that sequencing unknown.

## Interface

### Explicit inputs

| Position | Represented shape | Established direct use |
|---|---|---|
| First | 32-bit opaque value | No explicit body use |
| Second | 32-bit opaque value | No explicit body use |
| Third | Pointer-shaped value addressing 16-bit storage | Numeric address arithmetic, shifted call arguments, and derived halfword destinations |
| Fourth | 16-bit opaque value | Payload for initial halfword stores |

The first two inputs are not necessarily unobservable. Early indirect calls have incomplete interfaces and may observe incoming machine state.

The third input is not established as an array, buffer, allocation, or ownership-bearing reference. Multiplying its numeric address does not establish traversal within an object.

### Implicit inputs

Execution also depends on:

- Incoming return-link-like state used to derive the first indirect target.
- Additional incoming register state used in an early shifted argument.
- Ordinary call results and additional call-produced register values.
- Results represented through lower and upper 32-bit components.
- Global storage and dynamically addressed memory.
- Address mappings, permissions, alignment requirements, and access semantics.

Equal explicit inputs therefore do not establish equal effects.

### Outputs and preconditions

No explicit result, status code, success flag, or error object is established. Observable outputs consist of memory effects, global assignments, dependency effects, and potentially indefinite execution or abnormal termination.

Complete valid-entry conditions are **documented_only**. Conditional progress requires every reached indirect target to be executable and every reached access to be supported. Address zero, address 1, and other low addresses are accessed without visible null, bounds, alignment, or permission checks.

### Widths, arithmetic, and storage roles

“Byte,” “halfword,” and “word” mean 8, 16, and 32 bits. Narrow stores retain the corresponding low-order payload bits.

Numerical reductions below use a **conditional 32-bit bit-vector model**: additions, products, and left shifts retain their low 32 bits. This states numerical relationships without asserting portable wrapping semantics for signed-looking expressions. Explicit unsigned right shifts are logical.

The following storage labels describe roles, not recovered names or proof of separate objects:

| Label | Established role |
|---|---|
| Base global | Supplies three observations for an initial clearing burst |
| Repeated-zero global | Receives five represented zero assignments |
| State global | Receives two zero-valued assignments and has three subsequent explicit observations |
| Address-base global | Supplies three separate observations used in address arithmetic |
| Extraction global | Receives an unsigned call result shifted right by 18 |

Global backing widths, unspecified access widths, and overlap relationships remain unresolved.

In particular, the address-base global’s declared width and signedness are unknown. Its accesses are not explicit unsigned-byte loads. The first and third observations are converted to unsigned 32-bit carriers, which does not establish the original storage width or prior sign or zero extension. The second observation participates directly in destination arithmetic without that explicit conversion.

## Behavior

### Ordering and retained observations

Calls and memory effects are interleaved. Individually represented repeated writes remain separate ordered accesses, even if their destinations alias or their payloads match.

Unknown calls may modify globals, addressed memory, ownership conditions, or unresolved machine state. Later explicit reads remain fresh observations. Uses of an explicitly captured value, however, are not fresh reads of its original storage.

Where one expression contains several operand reads, the supplied representation does not independently establish every machine-level ordering between those reads.

### Initial calls and input-derived halfword stores

Five indirect calls precede the first displayed argument-bearing call. They display no explicit arguments. The first target depends on incoming machine state; the others derive from embedded code-location values.

Four more calls precede the first visible store:

- A call receiving twice the third input’s numeric address and additional incoming register state shifted left by four.
- A call displaying no arguments.
- A call receiving two doubled-input-address operands.
- A call displaying no arguments.

Under the conditional arithmetic model, the initial halfword stores are ordered as follows:

1. The fourth input is stored at twice the third input’s address.
2. The low halfword of that address shifted left by 15 is stored directly at the input address.
3. Eight pairs follow, each storing at the 128-scaled address before the 64-scaled address.

| Pair | Payload at 128-scaled address | Payload at 64-scaled address |
|---|---|---|
| First | Fourth input | Low halfword of input address shifted left by 15 |
| Second through fourth | Fourth input | Low halfword of input address shifted left by seven |
| Fifth through eighth | Zero | Same shift-by-seven halfword |

The shift-by-15 halfword is zero for an even input address and 0x8000 for an odd input address. Neither outcome establishes valid alignment or addressability.

### Initial global-derived clearing

The base global is observed three times before the first clearing store. The first observation is retained for four large-scale destinations; the second supplies the 32-scaled destination; the third supplies the 64-scaled destination.

Six zero halfword stores follow:

| Position | Destination |
|---|---|
| First | Third observation multiplied by 64 |
| Second | Second observation multiplied by 32 |
| Third | First observation multiplied by 1,048,576 |
| Fourth | First observation multiplied by 524,288 |
| Fifth | First observation multiplied by 1,048,576 |
| Sixth | First observation multiplied by 524,288 |

There is no further explicit base-global read within this burst.

The repeated-zero global is then assigned zero. Its remaining four zero assignments occur after an initial zero-argument group, after a result-forwarding group, after the generated-address clearing tail, and after the zero-seeded burst below. Intervening calls prevent treating this storage as persistently zero.

### Generated-address halfword region

This subsection is **non-exhaustive**.

Several call groups expose lower and upper 32-bit result components. An upper component shifted left by 16 forms a generated address. Other calls forward result components and shifted operands before associated stores.

At the first generated address used for stores, four halfword writes occur in order:

- Zero at twice the address.
- Zero at the address plus a masked offset.
- The truncated shift-by-two address value at twice the address.
- The truncated shift-by-eight address value directly at the address.

The masked offset is the low 24 address bits shifted right by 14. It is not a validated index.

At the next generated address, the sequence is:

- Zero at twice the address.
- The preceding burst’s retained shift-by-eight halfword at the masked-offset destination.
- Zero again at twice the address.
- This address’s shift-by-eight halfword directly at the address.

Later bursts combine doubled-address and masked-offset stores with stores separated from them by calls. Those later stores target a 256-scaled generated address plus a returned displacement, followed by the undisplaced 256-scaled address. Retained halfwords connect successive bursts; several displaced payloads are explicitly zero.

Under the conditional arithmetic model, shifting a word left by 16 produces a zero low halfword. Consequently, several narrowed shifted payloads reduce to zero. The corresponding stores remain distinct required events.

The final tail stores a returned halfword at twice a reduced address, then a retained halfword directly at the reduced address. It next performs two pairs at an earlier generated address: returned halfword at twice the address, then zero directly at the address. Four final clears alternate scales of 8,388,608 and 4,194,304 applied to an upper-halfword extraction.

### Zero-seeded and additional-register-derived clears

After calls with zero-derived operands, twelve halfword stores have destinations and payloads that all reduce to zero under the conditional model. These are twelve accesses at address zero, not an established device-base operation.

Following another repeated-zero-global assignment and further calls, a returned pointer-shaped value is cleared first at twice its numeric address and then directly at its address.

Four additional call-produced register values supply further halfword destinations. Each of the first three receives two doubled/direct zero-store pairs. The fourth receives one doubled/direct pair.

Immediately after the last pair, the state global receives its first zero-valued assignment.

### Long selector-byte and word-propagation region

This subsection is also **non-exhaustive**.

An explicit selector operation reads an unsigned 8-bit value and stores one byte at that selector’s numeric value plus 17. Such destinations range from 0x11 through 0x110 inclusive. This bound applies to explicit selector-byte loads, not to accesses based directly on the address-base global.

The region begins with calls and a zero word store at four times a returned value plus 20. Later calls produce a value shifted left by two; its low byte is stored through a selector initially read at address 1. After more calls, address 1 is reread and the newly selected destination receives zero.

Many subsequent blocks alternate a selected byte store carrying a word-derived low byte, intervening calls, a fresh selector read and zero byte store, and further calls.

Address carriers vary. Some retain earlier arithmetic bases; others derive from new results, additional call-produced register values, or captured selectors. No uniform object layout is established.

Later word destinations use scales including four, eight, 16, 512, and larger powers of two, followed by offset 20. Payloads include zero, captured observations, scaled addresses, and separately loaded words.

Other established effects include two pairs of byte stores, each ordered at a base plus 17 before that base plus 1, and a later byte store at a computed base plus 28. Recurring offsets do not prove shared record fields.

### State-global chronology

The state global has three explicit observations:

1. **First observation.** Extensive calls and accesses follow its initial zero-valued assignment. Immediately before this observation, a word store carries a masked-and-extracted value shifted left by five. The captured state survives further calls and later supplies a word payload shifted left by five, stored at four times a returned value plus 20.

2. **Second observation.** Much later, the state global is assigned zero again. Five calls follow, then a zero word store at four times a returned value plus 20. Only afterward is state read. This captured observation supplies a low-byte payload, shifted call operands, and a later byte payload obtained by shifting right by 22.

3. **Third observation.** After more calls, a word is read using the third address-base-global observation. That word is stored at four times its own value plus 20. State is then freshly observed and multiplied by 33,554,432 to capture a destination base. After another call group, the previously read word is stored at that base plus 20.

Neither later state observation is guaranteed to be zero. The third is a fresh observation, not reuse of the second.

### Three address-base-global observations

| Observation | Established relationships |
|---|---|
| First | Converted to an unsigned 32-bit carrier; supplies an immediate zero byte-store destination at offset 17. The captured value also supplies intervening call arguments and later a selector-byte read address at twice its value plus 1. |
| Second | Used directly as the base for a byte store at offset 17, carrying the low byte of the second captured state observation. Source width, signedness, and arithmetic promotion remain unresolved. |
| Third | Converted to an unsigned 32-bit carrier; supplies a byte-store base at offset 17, carrying the captured state shifted right by 22. The same captured carrier survives further calls and supplies a word-read address scaled by 64. |

These are separate global observations. The later 64-scaled word read does not reread the global.

The first captured global base and the selector subsequently loaded from its doubled-plus-one address are distinct values. Only the latter is explicitly an unsigned byte. No 8-bit truncation or 0–255 bound is established for the global observations themselves.

### Absolute word reads and final preparation

Three separate word reads occur at absolute address 0x44:

- **First observation:** a word is first read through a retained pointer-shaped address and shifted left by ten. A byte store of 8 then targets that retained address plus 17. The absolute-address observation supplies the **second explicit argument** of the next relevant indirect call. That call has three explicit arguments; its first and third carry the shifted pointer-derived word.
- **Second observation:** intervening calls return a new value, then a byte store of 5 targets the same retained address plus 17. A fresh absolute-address observation supplies the **second explicit argument** of a different indirect call. This call has two explicit arguments; its first carries the new returned value shifted left by two.
- **Third observation:** much later, another absolute-address observation supplies the word-store payload at eight times a returned value plus 20.

Thus, “first” and “second” distinguish the relevant calls and observations, not different argument positions. Both call-bound observations occupy argument position two. The three observations need not agree.

A distinct word read uses a masked extraction from a captured result plus 0x44, then propagates that word to another destination. It remains a separate address computation even when its effective address happens to equal 0x44.

Later, the extraction global receives an unsigned 32-bit call result shifted right by 18. The assigned value ranges from zero through 16,383. Subsequent calls may modify that storage.

Further selected-byte stores and word propagation precede the terminal loop. Several selector reads reach address 1 because their retained address carriers are explicitly zero.

### Terminal loop

Immediately before loop entry, an unsigned selector byte is read at address 1. Its selected destination receives the low byte of a call result shifted left by two. That shifted value is also retained for the first loop payload.

Each iteration contains:

1. Five indirect calls, beginning with the current shifted result and the previously captured selector shifted left by 18.
2. A fresh unsigned selector-byte read at address 1.
3. A byte store at the new selector plus 17.
4. Five more indirect calls, beginning with a newly returned value shifted left by two.
5. Capture of another shifted result for the next iteration.

The first loop store carries the low byte of the initially retained shifted value shifted right by 22. Its dedicated payload carrier is then set to zero, so corresponding stores in later iterations carry zero. Continuing call operands are not thereby all zero.

No exit condition, cancellation check, delay, or return is represented.

## Side effects

Explicit effects include memory reads, 8-, 16-, and 32-bit stores, global assignments, and indirect calls. A global access without an independently established width must not inherit a width from a nearby narrow store.

No synchronization, atomicity, interrupt exclusion, rollback, or reentrancy guarantee is established.

No explicit allocation, release, retention, or ownership transfer is identified. Pointer-shaped results are consumed as addresses without visible ownership handling. Dependencies may allocate, release, retain, or invalidate memory; their absence cannot be assumed.

Invalid targets or unsupported accesses may prevent continuation. Whether an access traps, is ignored, or causes device-specific effects is **documented_only**. No error-recovery path is represented.

## Dependencies

F-bb988eb54ef4 is the only supplied opaque function identity. No additional opaque dependency IDs or dependency bodies are supplied. Indirect calls therefore remain unidentified rather than receiving invented identities.

Their complete calling conventions, additional result registers, global-preservation behavior, ownership effects, error signaling, and termination are **documented_only**. Similar target expressions do not establish identical callees.

A represented 64-bit result carrier supports extraction of two 32-bit components. This does not establish a public 64-bit return convention.

## Acceptance examples

These are conditional static criteria, not executed tests. Subsequent criteria apply only if preceding calls return and accesses complete.

1. **Separate base observations.** Observations of 2, 3, and 4 produce initial clearing destinations 256, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576, in that order.

2. **Input narrowing.** An odd input address yields 0x8000 for the shift-by-15 halfword; an even address yields zero. Access validity remains a separate requirement.

3. **Captured state.** If the first state observation is 3 and a later call changes global storage to 9, the associated shifted word payload remains 96.

4. **Fresh state destination.** A third state observation of 2 yields destination 0x04000014 under the conditional model, independently of the second observation.

5. **Address-base retention.** If the third address-base observation converts to 0xA0, its immediate byte destination is 0xB1 and its later word-read address is 0x2800. Neither use requires a fresh global read.

6. **No invented byte truncation.** If the actual global declaration permits an observation converting to 0x1A0, the corresponding destinations are 0x1B1 and 0x6800, not those obtained from 0xA0. This example does not establish that the unknown declaration permits that value.

7. **Explicit selector boundaries.** Selector bytes 0 and 255 select destinations 0x11 and 0x110. These bounds do not constrain direct address-base-global destinations.

8. **Independent absolute reads and argument positions.** Absolute-address 0x44 observations of 1 and 2 supply the **second explicit arguments of the first and second relevant indirect calls**, respectively. Observation 3 supplies the later word-store payload. The first observation does not occupy the first argument position.

9. **Store width.** A selected-byte payload derived from word 0x123456AB stores only 0xAB. Aliasing does not authorize widening or merging stores.

10. **Loop transition.** A retained pre-loop shifted value of 0xFFC00000 yields first loop payload 0xFF. Later corresponding payloads are zero while fresh selector reads continue.

11. **Low-address failure.** Rejection of a reached zero-address halfword store or address-1 selector read provides no promised continuation. Skipping that access is unsupported.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete valid-entry conditions.
- Fidelity of represented control flow and calling conventions.
- Endianness, address mappings, alignment requirements, and fault behavior.
- Global declarations, backing widths, overlap, and unspecified access widths.
- Address-base-global read width, signedness, conversion provenance, and the second observation’s arithmetic promotions.
- Machine semantics underlying signed-looking arithmetic.
- Dependency effects, ownership, and whether calls return.
- Behavior absent from the supplied representation.

The non-exhaustive middle-region descriptions separately omit known represented sequencing. That limitation is not callee uncertainty.

## Evidence

This contract relies only on the supplied static representation for F-bb988eb54ef4. No implementation access, dependency bodies, runtime traces, or runtime tests were available or performed.

Static evidence supports explicit access widths, ordered stores, distinct global observations, captured-value relationships, call boundaries, and the unconditional terminal loop.

For the first two absolute-address 0x44 reads, the represented call interfaces place each read in the second explicit argument position: first in a three-argument call, then in a two-argument call. The third absolute read supplies a later word-store payload.

Explicit selector loads establish unsigned-byte values. Address-base-global observations lack a supplied declaration; conversion into an unsigned 32-bit carrier does not prove an unsigned 8-bit source read.

The supplied representation reports removed unreachable regions and overlapping global views. These reports limit completeness and layout confidence without establishing omitted behavior or application meaning.
