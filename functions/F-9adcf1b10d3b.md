<!-- Trusted provenance: F-9adcf1b10d3b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9adcf1b10d3b

## Purpose

F-9adcf1b10d3b performs computed-address memory writes, invokes unresolved indirect dependencies, reads and updates shared storage, and ultimately enters an unconditional loop.

No application-level purpose is established. The material does not justify interpreting these effects as initialization, device configuration, interrupt handling, or a particular data-transfer protocol.

This contract distinguishes:

- **Established static evidence:** represented access widths, evaluation order, data relationships, calls, and control flow.
- **Inferred intent:** possible explanations, not acceptance requirements.
- **documented_only:** behavior that remains unresolved.

Every later operation is conditional on preceding accesses completing and preceding dependencies returning. Reaching the terminal loop is not guaranteed.

## Interface

### Explicit inputs

The represented interface has four arguments and no declared return value.

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit integer | Determines the first byte-store destination and the first invocation’s two identical explicit arguments. |
| Second argument | Opaque 32-bit value | No direct consumption is represented. |
| Third argument | Address represented as a pointer to 16-bit storage | Used numerically in shifts, multiplication, invocation arguments, and halfword-store destinations. |
| Fourth argument | Opaque 16-bit value | Supplies repeated values in the early halfword-store group. |

The third argument is not established to denote an array, bounded buffer, or owned allocation. Multiplication of its numeric address is not ordinary element indexing.

The second argument’s lack of direct use does not establish that dependencies cannot observe its incoming register state.

### Implicit inputs

Execution also depends on:

- An incoming byte-valued register component.
- An incoming machine-word register value used in an early shifted invocation argument.
- Incoming control-flow register state used to derive the first indirect target.
- Ordinary and secondary dependency results.
- Shared-storage values.
- Bytes and words read from computed addresses.

The four explicit arguments are therefore insufficient to predict the access trace.

### Outputs, ownership, and preconditions

No result object, success indicator, or normal-return path is represented. If execution reaches the terminal loop and its operations continue completing, the routine does not return.

No allocation, release, ownership transfer, or retention rule is established. Supplying an address to a dependency does not establish whether that dependency retains it, modifies its contents, or releases associated storage.

Execution requires the environment to support every reached access and invocation. A conventional non-null-buffer precondition is insufficient: represented destinations include numeric address zero and other low addresses.

### Width and arithmetic interpretation

Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some results are represented as 64-bit quantities split into low and high 32-bit components.

Arithmetic examples below use a **conditional 32-bit bit-vector interpretation**: address calculations retain their low 32 bits, and stores truncate values to their access width. This is not a claim about portable language overflow semantics.

Unsigned right shifts explicitly represented on 32-bit quantities are logical shifts. Endianness, alignment requirements, mappings, and exact machine arithmetic remain **documented_only** where not independently established.

## Behavior

### Entry and dependency-driven prefix

The first represented observable operation stores the incoming implicit byte at twice the first argument’s numeric value.

The first invocation follows that store. Its target depends on incoming control-flow state; its two explicit arguments are both the first argument shifted left by 12 bits.

A long ordered invocation sequence follows. Repeated portions obtain a 32-bit result and later supply that result shifted left by two bits. Invocations displayed without arguments do not establish input-free machine interfaces.

At two separated points, a dependency result determines both:

- A byte-store destination equal to the result shifted left by three.
- Two identical arguments to a subsequent invocation, each equal to that result shifted left by 14.

The byte store precedes its associated invocation. No destination validation is represented.

Before the early halfword stores, invocation arguments also include twice the third argument’s numeric address and the implicit incoming machine word shifted left by four.

### Third-argument halfword writes

Let \(P\) denote the third argument’s numeric address and \(V\) the fourth argument’s 16-bit value. After the preceding dependencies return, eighteen direct halfword stores occur in this order:

| Portion | Ordered destinations and values |
|---|---|
| Opening stores | \(2P\) receives \(V\); \(P\) receives the low 16 bits of \(P \ll 15\). |
| First scaled pair | \(128P\) receives \(V\); \(64P\) receives the same shifted-by-15 halfword value. |
| Three further pairs | Each writes \(V\) at \(128P\), then the low 16 bits of \(P \ll 7\) at \(64P\). |
| Four closing pairs | Each writes zero at \(128P\), then the shifted-by-seven halfword value at \(64P\). |

Repeated writes remain distinct accesses.

Under the conditional arithmetic interpretation, the shifted-by-15 halfword is zero or 0x8000, depending on the least significant bit of \(P\). The shifted-by-seven halfword retains contributions only from \(P\)’s lowest nine bits.

Destinations may alias through zero values or wrapping arithmetic. The contract concerns the ordered trace, not independent final values at presumed fields.

### Shared address-seed reads and clearing

A shared 32-bit **address-seed word** is evaluated three separate times before the next six stores:

1. The first read captures the seed for the final four stores.
2. The second read determines the second store’s destination.
3. The third read determines the first store’s destination.

All three evaluations precede the first store. They are not established to be interchangeable.

Let \(A\), \(B\), and \(C\) denote those first, second, and third read results respectively. The six halfword stores all write zero:

| Store order | Numeric destination |
|---|---|
| First | \(64C\) |
| Second | \(32B\) |
| Third | \(1{,}048{,}576A\) |
| Fourth | \(524{,}288A\) |
| Fifth | \(1{,}048{,}576A\) |
| Sixth | \(524{,}288A\) |

No reload of the address-seed word is represented between these stores. In particular, an aliasing first or second store does not change the already evaluated destination of a subsequent store.

No dependency invocation separates the three seed evaluations, but the representation does not establish stable shared memory or ordinary, side-effect-free read semantics.

### Repeated clear location and result-driven halfword activity

A separate shared **repeated-clear location** receives zero immediately after the six-store group. Five explicit zero assignments to this role appear across the body, separated by invocation sequences and direct accesses. Its backing width and semantic meaning are **documented_only**.

Subsequent dependencies consume combinations of zeros, shifted 32-bit results, and split 64-bit results. High and low result components have distinct uses; they must not be interchanged.

The middle halfword region uses result-derived bases, frequently a high 32-bit result shifted left by 16. Destinations include:

- Twice a derived base.
- The base itself.
- The base plus its masked low 24 bits shifted right by 14.
- The base multiplied by 256.
- A dependency-produced offset added to that multiplied base.

Values include zero, truncated shifted bases, retained halfwords, and a value formed from masked upper bits shifted left by 15. Stores at offset-added destinations follow dependencies that produce those offsets; they are not interchangeable with neighboring base stores.

For a 32-bit base formed by shifting left by 16, its low halfword is zero. Several further shifts consequently produce zero halfword values, but the corresponding accesses remain represented effects.

A later group contains twelve halfword zero stores whose destinations all reduce to numeric address zero under the conditional arithmetic model. Further groups write zero through an ordinary dependency-result address and through four separately exposed secondary-result addresses. Those addresses are not validated.

### Byte-selected writes and computed word activity

A large later region alternates dependencies with byte reads and writes. A common pattern obtains an unsigned byte selector from a computed address with offset one, then writes a byte at the selector’s numeric value plus 17.

That destination ranges from 17 through 272. It is not a full pointer loaded from selector memory.

Written values include zero, truncated shifted dependency results, low bytes of word reads, and low bytes of values shifted right by 22. Selectors are repeatedly re-read after dependencies. A later clear may therefore target a different destination from an earlier write using the same selector-address expression.

Word accesses use several distinct scaling rules. Stores at byte offset 20 include destinations scaled by four, eight, sixteen, and larger factors. Other reads occur at offset four, through previously loaded addresses, or through scaled numeric bases. These formulas do not establish one common structure layout.

At two sites, successive byte stores target offsets 17 and one from a retained base. Elsewhere, a retained base receives eight at offset 17 and later five there, with dependencies between the writes.

### Distinct shared-state roles and reload boundaries

The following roles identify represented access sites, not proven disjoint allocations. Aliasing among them and computed destinations remains unknown.

#### Captured-state location

A shared **captured-state location** first receives zero before the extended word-and-byte region.

Its earlier read occurs after a word store indexed by a high dependency-result component. That read is retained across dependencies and later supplies a word-store value equal to the captured value shifted left by five. It is not reloaded for that store.

Much later, the same role is explicitly cleared again. The represented order then includes:

- Dependencies, followed by a zero word store at a dependency-derived destination.
- A fresh read of the captured-state location.
- Further dependencies.
- A byte store using the low byte of that captured value.
- Further dependencies and another byte store using its right-by-22 extraction.

The fresh read cannot be replaced with zero: dependencies and the intervening word store may have affected the location.

After another dependency sequence, a word is read using a retained control-selector value multiplied by 64. The loaded word is stored at four times its own numeric value plus 20.

Only **after that word store** does another separate read of the captured-state location occur. This new value, multiplied by \(2^{25}\), determines a destination base retained across dependencies; the previously loaded word is subsequently stored at that base plus 20. Reusing the earlier captured-state read would erase a represented reload boundary.

#### Control-selector location

A shared **control-selector location** is read at three separated sites:

1. An earlier read supplies a numeric selector whose value plus 17 receives zero.
2. A later read supplies the destination calculation for the low-byte store of the freshly captured state.
3. After intervening dependencies, another reload supplies the destination for the captured state’s right-by-22 extraction.

The third result is retained and later multiplied by 64 to address a word read. It is not replaced by a fourth control-selector reload at that point.

The storage width of this shared role is not independently established. It must not be identified with the explicitly 8-bit selectors merely because both influence byte-store destinations.

#### Fixed low-address word and separate computed read

The 32-bit word at numeric address 0x44 is independently read at three sites:

| Relative site | Use |
|---|---|
| After the retained-base byte store of eight | Supplies an invocation argument. |
| After intervening dependencies and the retained-base byte store of five | Supplies another invocation argument. |
| Much later, after further dependencies | Supplies a word-store value at a dependency-derived destination scaled by eight, plus 20. |

These are separate reads, not one captured constant.

A further word read is distinct. Its address is 0x44 plus an offset obtained by masking a dependency result to 30 bits and shifting right by 20. That offset ranges from zero through 1,023, so the numeric address ranges from 68 through 1,091 before target-specific interpretation.

This computed read occurs after additional dependencies and supplies a later word store at a separately derived destination scaled by four, plus 20. An offset of zero makes its address coincide with 0x44, but does not eliminate the later read.

#### Shifted-result location

A further shared location receives a dependency’s unsigned 32-bit result shifted right by 18. The value, between zero and 16,383 inclusive, is passed onward.

Its later right-by-19 extraction is zero. Another later dependency result is independently shifted right by 18 and used in subsequent calls; the representation does not show that second value being stored to this shared location.

### Terminal loop

Immediately before the loop, the routine reads an unsigned byte at numeric address one and writes the low byte of a dependency-derived 32-bit value at selector plus 17.

Each iteration then:

- Invokes a dependency with the carried value and the retained selector shifted left by 18.
- Performs further dependencies.
- Re-reads the byte at numeric address one.
- Writes a byte at the newly selected address plus 17.
- Performs further dependencies, including one consuming a result shifted left by two.
- Obtains another result whose left-by-two value becomes the next iteration’s carried value.

The in-loop byte value comes from a separate retained quantity shifted right by 22 and truncated to eight bits. Initially that quantity equals the pre-loop carried value. It is explicitly zeroed at the end of the first iteration, so subsequent iterations write zero through this path.

The selector continues to be re-read. Later zero writes need not revisit the same address. No exit condition is represented.

## Side effects

Direct effects comprise byte, halfword, and word accesses; shared-storage reads and assignments; unresolved indirect invocations; and conditional nontermination.

The memory footprint cannot be bounded from explicit arguments alone. Dependency results, secondary results, shared values, and loaded memory contents all influence addresses.

No bounds checks, null checks, alignment checks, error-status branches, transaction boundary, locking, memory barriers, or explicit rollback mechanism are represented.

**Persistence of earlier effects is not guaranteed.** Dependencies, aliasing stores, and unknown recovery behavior may overwrite or restore storage. The established fact is only that this body represents no rollback mechanism.

Invalid accesses may fault. Dependency failures, fault delivery, recovery, external control transfers, and nonreturning invocations are **documented_only**.

## Dependencies

The only supplied opaque function identity is **F-9adcf1b10d3b**. No opaque identities are supplied for the indirect targets; their identities remain **documented_only**. No library or application behavior is attributed to them.

Represented dependency interfaces include zero through four explicit argument expressions, 32-bit results, split 64-bit results, and secondary-register outputs subsequently treated as integers or addresses.

No dependency is established to:

- Return normally.
- Preserve shared storage, selector memory, or computed-address contents.
- Produce valid or aligned addresses.
- Preserve otherwise implicit machine inputs.
- Allocate, retain, transfer, or release memory.

Similar invocation shapes do not establish common dependency identity.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Entry ordering.** With first argument three and incoming byte 0xA5, the first direct effect writes 0xA5 at address six. The following invocation receives two explicit values of 0x3000.

2. **Halfword truncation.** With \(P=0x102\) and \(V=0xBEEF\), the shifted-by-15 halfword is zero and the shifted-by-seven halfword is 0x8100. All eighteen stores remain required.

3. **Aliased destinations.** With \(P=0\), the early halfword destinations coincide at zero. Acceptance requires the ordered overwrites, not separate logical fields.

4. **Three address-seed evaluations.** If the three reads yield \(A=1\), \(B=2\), and \(C=3\), the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. One seed read cannot reproduce this trace.

5. **Captured-state reload.** If the read following the late clear yields 0x12345678, its byte-store values are 0x78 and 0x48. If the subsequent separate read yields three, the later destination is \(3 \times 2^{25}+20\), not a destination based on 0x12345678.

6. **Control-selector changes.** If its three reads yield five, nine, and thirteen, the corresponding byte destinations are 22, 26, and 30. The retained third selector later determines the word-read address \(13 \times 64=832\).

7. **Independent fixed-word reads.** If the three reads at 0x44 yield different words, the two invocation arguments and later word-store value use their respective read results. A subsequent computed read with zero offset must still obtain its own then-current word.

8. **Late unsigned extraction.** An unsigned result of 0xFFFFFFFF shifted right by 18 yields 0x3FFF. Shifting that result right by 19 yields zero.

9. **Terminal continuation.** If every reached operation completes, execution does not return from the terminal loop. After its first iteration, this loop’s byte stores carry zero while their destinations may change.

## Uncertainties

The following remain **documented_only**:

- Application-level intent.
- Complete calling convention and implicit-register requirements.
- Dependency identities, complete signatures, and effects.
- Backing widths of shared roles not explicitly established.
- Endianness, alignment restrictions, mappings, and exact overflow semantics.
- Ordinary-memory versus device-memory behavior.
- Aliasing among shared roles, fixed addresses, and computed destinations.
- Concurrent or externally changing storage.
- Ownership, retention, and lifetime rules.
- Fault handling, restoration, external transfers, and dependency nontermination.
- Fidelity and completeness of the supplied static representation.

Descriptive storage roles do not establish disjointness or semantic object types. No bounded-buffer abstraction resolves the represented low-address accesses.

## Evidence

This contract uses only the supplied static representation. Embedded comments, labels, prior prose, and feedback are not independent behavioral evidence.

Established observations derive from explicit access widths, ordered evaluations, retained values, separate reloads, dependency arguments, result splitting, and unconditional terminal repetition.

Annotations about omitted regions and overlapping storage limit completeness and layout confidence; they do not establish additional executable behavior.

No implementation access, runtime observation, smoke execution, or tests were performed. Arithmetic examples are conditional deductions, not observed results.
