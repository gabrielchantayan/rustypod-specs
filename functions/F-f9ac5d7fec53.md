<!-- Trusted provenance: F-f9ac5d7fec53; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f9ac5d7fec53

## Purpose

F-f9ac5d7fec53 performs an extended sequence of indirect calls and calculated memory accesses, then enters an unconditional loop containing further calls and byte writes. No normal return is represented.

The established behavior is an **ordered, externally stateful access-and-dispatch sequence**. An initialization-like purpose is an inference only. Neither repeated zero stores nor the global assignments establish a hardware reset, successful initialization, or a particular application protocol.

This contract describes the supplied static representation, including its unusual low-address accesses. It does not repair those accesses, infer missing dependency contracts, or treat the representation as proof that execution is valid.

Three evidence classes apply:

- **Established:** explicitly represented accesses, argument widths, dataflow, and control flow.
- **Inferred:** a likely 32-bit machine model and an initialization-like interpretation of the prefix.
- **documented_only:** unresolved execution conditions, dependency behavior, memory mapping, and representation limitations.

## Interface

### Explicit arguments

| Position | Displayed form | Represented use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption in the body. |
| Second | Opaque 32-bit value | No explicit consumption in the body. |
| Third | Pointer to a signed 16-bit quantity | Its numeric address supplies call arguments and calculated store destinations. |
| Fourth | Opaque 16-bit value | Supplies repeated early halfword stores. |

For this document, **P** denotes the third argument’s numeric address, and **V** denotes the fourth argument’s 16-bit pattern.

The third argument is not established as a buffer, array, or structured object. Destinations such as 64P and 128P are scaled numeric addresses, not ordinary element offsets from P. The representation does not first read the signed halfword designated by P.

### Implicit execution inputs

Additional consumed state includes:

- Incoming control context used to form the first indirect target.
- An incoming 32-bit context value shifted left by four for the first call.
- An incoming signed 16-bit context value shifted left by five for early stores.
- Global values sampled at specific points.
- Ordinary dependency results, including results represented as 64-bit pairs.
- Additional return-register channels used as addresses or integers.

The actual calling convention and origins of the implicit inputs are **documented_only**. The four displayed arguments do not form a complete execution interface.

### Outputs, widths, and completion

There is no explicit returned result. Outputs comprise direct memory writes, global assignments, and dependency interactions.

The represented accesses include unsigned byte reads, byte stores, 16-bit stores, and 32-bit word accesses. Some dependency results are represented as 64 bits and split into low and high 32-bit portions.

A 32-bit address model is strongly suggested. Where examples use that model, arithmetic retains the low 32 bits, and stores retain the destination width. This is a conditional machine-level interpretation, not a claim about portable signed-overflow or signed-shift semantics.

Endianness, alignment restrictions, access atomicity, and fault behavior remain **documented_only**.

## Behavior

### Execution conditions and observable ordering

The prefix has no represented validation, error return, or rollback. Execution requires every reached call target and memory access to be supported by the surrounding execution environment. A valid nonnull P alone is insufficient: scaling P, dependency results, or global values can produce unrelated or invalid destinations.

Each indirect call is an observable boundary. Unknown dependencies may modify globals or reachable memory, produce additional register outputs, fail, or not return. Values explicitly retained across calls remain distinct from memory that the function later rereads.

The order below is the represented access order. It is not a guarantee of hardware bus ordering, synchronization, or barriers.

### Initial calls and halfword stores

Four indirect calls precede the first direct store:

1. A call receives twice P and the incoming 32-bit context value shifted left by four.
2. A call has no explicit arguments.
3. A call receives twice P in both explicit argument positions.
4. A call has no explicit arguments.

The first target depends on incoming control context. Subsequent targets in this prefix are formed from fixed numeric bases and offsets. Their semantic identities are unresolved.

Let **S** be the low 16 bits of the incoming signed 16-bit context value shifted left by five, and **T** the low 16 bits of P shifted left by seven.

The function first stores V at 2P, then S at P. It then performs these eight pairs of halfword stores, always writing the 128P destination before the 64P destination:

| Pair | At 128P | At 64P |
|---|---:|---:|
| 1 | V | S |
| 2 | V | T |
| 3 | V | T |
| 4 | V | T |
| 5 | 0 | T |
| 6 | 0 | T |
| 7 | 0 | T |
| 8 | 0 | T |

There are no represented calls between these stores. Repeated or aliased destinations do not remove any access from the trace.

### Three global samples and six clearing stores

The next clearing group uses **three separately represented reads of one global integer**, not a single snapshot.

Call these observations the **first**, **second**, and **third clearing samples**. Their order and uses are:

- The first sample is retained for the four large-scale destinations.
- The second sample supplies the destination scaled by 32.
- The third sample supplies the destination scaled by 64.

All three reads precede the six stores. The stores are halfword zero writes in this order:

| Store | Numeric destination |
|---|---|
| 1 | Third clearing sample × 64 |
| 2 | Second clearing sample × 32 |
| 3 | First clearing sample × 1,048,576 |
| 4 | First clearing sample × 524,288 |
| 5 | First clearing sample × 1,048,576 |
| 6 | First clearing sample × 524,288 |

No intervening call is represented within this sampling-and-store group. Nevertheless, the representation does not establish that the three reads return equal values. Describing them as one retained sample would lose the represented sampling behavior.

### Global assignments and early result propagation

Four additional global locations are designated **G-A**, **G-B**, **G-C**, and **G-D**. These labels do not imply reset controls, unused storage, supervisor facilities, or any other semantic role. A fifth global is the clearing-sample source described above.

G-A receives five explicit zero assignments over the prefix:

1. Immediately after the six global-derived clearing stores.
2. After a four-call group containing a four-zero-argument call, a no-explicit-argument call, a two-zero-argument call, and another no-explicit-argument call.
3. After a further result-propagation call chain, before the long result-driven halfword phase.
4. Immediately before the retained-zero arithmetic-and-call phase.
5. After that phase’s twelve zero-address halfword stores.

The fourth and fifth assignments are distinct observable operations.

The early propagation chain passes dependency results into later calls, including a returned 32-bit value shifted left by eight. Nothing establishes that dependencies preserve G-A between its assignments.

### Result-driven halfword phase

The next phase interleaves calls with calculated halfword writes. Several results are represented as paired 32-bit portions. Selected high portions, shifted left by 16, become address-like bases.

For such a base **A**, represented destinations include:

- 2A and A.
- A plus the logical right shift by 14 of A’s low 24 bits.
- 256A.
- 256A plus a separately returned offset.

The first substantial store group writes, in order, zero at 2A, zero at the masked-offset destination, a truncated left-shifted form of A at 2A, and a truncated form of A shifted left by eight at A.

Later groups carry a previously captured halfword across intervening calls and store it at another base’s masked-offset destination. Some groups repeat a zero store at twice the base before writing at the base itself. Others call dependencies to obtain an offset, then store at the offset-adjusted 256A destination before storing at 256A.

The offset-adjusted values include zero and a halfword derived from masked and shifted result bits. Truncation is material: a base formed by a 32-bit left shift of 16 already has a zero low halfword.

Near the end of this phase, an address-like result is reduced to its low 24 bits and shifted right by eight to form another halfword destination. Further writes use the original result and destinations scaled from its high 16 bits. The last four large-scale writes alternate between multipliers 8,388,608 and 4,194,304.

No allocation, object extent, or common record layout is established for these destinations.

### Retained-zero phase and returned-address clearing

After the fourth G-A zero assignment, arithmetic state is explicitly set to zero. A series of indirect calls consumes shifted or masked forms of that retained state. The representation does not explicitly replace those retained values with dependency results.

Consequently, the following twelve halfword stores all have numeric destination zero and value zero. They remain twelve accesses, not one final-state assignment.

The fifth G-A zero assignment follows these stores. Further calls produce an address that receives a halfword zero store at twice its numeric value and then at the address itself.

Four subsequent groups consume addresses from additional return-register channels. Each of the first three performs two successive pairs of halfword zero stores, with each pair ordered as twice the address followed by the address itself. The fourth performs one pair.

These operations do not establish that address zero is safe or that the returned addresses designate ordinary memory.

### Byte-selected writes and word fields

G-B is then explicitly assigned zero. A long phase combines call chains, byte selectors, and calculated word fields.

A recurring byte-write rule is:

- Read an unsigned byte at a calculated selector address.
- Use that byte’s numeric value plus 17 as the destination.
- Store one byte there.

The resulting selected destination is between numeric addresses 17 and 272 inclusive. This is not established as indexing a known table.

Nonzero source bytes often come from the low byte of a 32-bit word read at a calculated base plus four. Other writes use zero or a shifted fragment of a retained result. Selector addresses include scaled bases plus one, with scales changing across the phase.

Selectors are repeatedly reread after calls. Even where the address expression repeats, the selected destination need not repeat.

Word accesses commonly use a calculated base plus 20. Bases are scaled by factors including four, eight, 16, 512, and larger powers of two. Some words contain retained addresses or shifted results; other words are copied from calculated source locations. These accesses do not establish a uniform structure type.

The representation also includes a read of a word at a retained base, a read at that base plus four, and arguments referring to that base plus 12. Four-byte spacing is represented; ownership and object boundaries are not.

### Later global observations and field updates

Later direct byte updates include equal byte patterns at offsets 17 and one of a retained base. Another retained base receives byte value 8 at offset 17, then value 5 at that same offset after an intervening call chain. These are not adjacent stores without calls.

Word reads from numeric address 68 occur separately. Other reads add 68 to a shifted or masked value; those are not necessarily reads of address 68.

G-B has three meaningful, separate later observations:

1. **Before the later field-update call chain:** G-B is read after a calculated word-field store. Its captured value is subsequently shifted left by five and written to a dependency-selected word field after intervening calls.
2. **After a subsequent explicit zero assignment:** G-B is assigned zero again. Calls and a calculated word zero store intervene before G-B is read. That sample supplies later byte data and shifted call arguments.
3. **For a large-scale word-store destination:** after further calls, G-C-based addressing, and another word store, G-B is read again and multiplied by 33,554,432. The calculated address is retained across calls and later receives a word at offset 20.

These observations cannot be merged. In particular, the second zero assignment does not prove that either subsequent G-B read returns zero.

G-C is also read at distinct points. Its values supply direct byte destinations at G-C plus 17 and further address calculations. One retained G-C observation is scaled by 64 to locate a word; that word then supplies additional stores and selector calculations. G-C is not established as an unsigned byte merely because some other selectors are bytes.

G-D receives a dependency’s unsigned 32-bit result logically shifted right by 18. Under that width interpretation, the stored value ranges from zero to 16,383. Shifting the same retained value right by 19 therefore produces zero. Later dependencies may still alter G-D; the arithmetic fact concerns the retained value, not a permanent global invariant.

### Terminal-loop state and dispatch

Immediately before the loop, a retained zero selects numeric address one for an unsigned byte read. A dependency result shifted left by two supplies a retained 32-bit value. Its low byte is written to the selected byte value plus 17.

The loop has ten represented indirect calls per completed iteration: five before its byte write and five afterward.

**The first call’s target differs between the first and subsequent iterations.** On first entry, its target base is retained from the prefix. Near the loop tail, a different fixed base is assigned and retained for the next iteration. Later iterations therefore use that tail-established base for the first call. The other nine call positions follow their represented fixed target calculations.

The first call receives the current retained shifted result and the previously sampled selector shifted left by 18. Following the first five calls, the function rereads the unsigned byte at numeric address one and writes to that newly selected value plus 17.

For this in-loop byte write:

- The first iteration uses the low byte of the initial retained result logically shifted right by 22.
- At the iteration tail, the particular retained value supplying that byte is set to zero.
- Subsequent iterations write zero at this position.

The second five-call group begins with an argument formed by shifting a result from the first group left by two. Its final result, also shifted left by two, updates the value supplied to the next iteration’s first call. That updated call argument is distinct from the byte-data state forced to zero.

The address-one selector remains freshly read each iteration. There is no represented exit, timeout, return, or completion flag.

## Side effects

Direct effects include byte, halfword, and word stores to calculated addresses and the explicit global assignments described above. Unknown dependencies can add effects not bounded by this representation.

The contract establishes no:

- Allocation, release, or ownership transfer.
- Global-preservation guarantee across calls.
- Transactional completion or rollback.
- Synchronization, reentrancy, or concurrency guarantee.
- Fault recovery or structured error-reporting path.

Calculated destinations may alias each other, globals, or selector storage. Repeated stores therefore remain separate observable accesses. A fault or nonreturning dependency may leave every earlier effect in place.

## Dependencies

F-f9ac5d7fec53 is the only supplied opaque function identity. No opaque identities are available for its indirect targets; they remain **unresolved dependencies** rather than receiving invented function IDs.

Represented dependency interface shapes include:

- No explicit arguments or one through four explicit arguments.
- Ordinary 32-bit results.
- Results represented as low and high 32-bit portions of a 64-bit value.
- Additional return-register outputs consumed as integers or addresses.

Matching offsets or argument shapes do not establish identical dependency semantics. Dependency ownership, memory effects, global effects, failure behavior, and nonreturn behavior are **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Early access trace.** With V equal to 0xBEEF and writable destinations, the first halfword store writes 0xBEEF at 2P. Four later zero writes at 128P do not eliminate the four earlier V writes there.

2. **Halfword truncation.** Under 32-bit machine arithmetic, P with low halfword 0x0200 gives T equal to zero: the shift produces low bits 0x10000 before halfword truncation.

3. **Independent clearing samples.** If the three global reads return one, two, and three respectively, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one sample for all six is not equivalent.

4. **G-A boundaries.** If the retained-zero phase is reached, its trace includes a G-A zero assignment before its calls and twelve zero-address stores, then another G-A zero assignment afterward.

5. **Selected byte destination.** A selector byte of 0x7F selects address 144. A source word of 0x123456AB contributes byte 0xAB when the operation uses its low byte.

6. **Fresh G-B observations.** If G-B returns two at the earlier field-update read, three after the later zero assignment and intervening calls, and four at the large-scale destination read, those uses consume two, three, and four independently. Under 32-bit arithmetic, the last sample selects word-store address 0x08000014.

7. **Selector mutation.** If calls change a selector from three to nine before a reread, the later selected destination is 26, not 20.

8. **Loop entry distinction.** If two iterations complete, their first calls use different retained target bases: the prefix-established base first, the loop-tail-established base second.

9. **Loop byte state.** If the initial shifted result is 0x00400000, the first in-loop byte write stores one. Later iterations store zero at that position while continuing to reread address one.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, implicit inputs, and additional result channels.
- Exact identities and contracts of indirect targets.
- Whether every represented call is a conventional function invocation.
- Validity and memory type of low addresses and scaled destinations.
- Exact global storage extents and overlapping layouts.
- Endianness, alignment, atomicity, barriers, and fault delivery.
- Signed arithmetic and signed-shift interpretation.
- Effects or relevance of blocks reported as omitted.
- External interruption or escape from the terminal loop.
- High-level purpose, success criteria, and application ownership rules.

These uncertainties do not justify suppressing accesses, inventing validation, assuming preserved globals, or promising successful completion.

## Evidence

This contract uses only the supplied static representation. No tools, implementation access, or runtime tests were used.

Established evidence includes the displayed argument forms, ordered direct accesses, three separate clearing-source reads, five G-A zero assignments, distinct later G-B observations, additional return-register consumption, and unconditional terminal loop.

The loop-entry target distinction follows from a prefix-retained target base and its replacement near the loop tail. The repeated zero-byte behavior follows from a separate retained data value explicitly cleared at that tail.

The likely 32-bit machine model and initialization-like interpretation are inferences. Dependency semantics, address validity, and runtime outcomes are not established.
