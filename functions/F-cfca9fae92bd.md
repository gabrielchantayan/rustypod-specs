<!-- Trusted provenance: F-cfca9fae92bd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cfca9fae92bd

## Purpose

F-cfca9fae92bd performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional loop. If execution reaches that loop and its callees continue returning, the function does not return normally.

**Established static evidence:** the supplied representation exposes access widths, arithmetic dependencies, repeated global observations, call boundaries, and terminal control flow.

**Inferred intent:** repeated clearing and scaled destination calculations suggest initialization or state manipulation. Neither interpretation establishes an application-level service, device protocol, successful reset, or completed initialization state.

**documented_only:** the meaning of the affected storage and the behavior of unresolved callees remain unknown. This is not established as an ordinary buffer-processing interface.

## Interface

### Explicit inputs

| Position | Represented width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit consumption is represented. |
| Second | 32 bits | No explicit consumption is represented. |
| Third | 32-bit address | Supplies an initial halfword destination, scaled numeric destinations, and early call arguments. |
| Fourth | 16 bits | Supplies repeated opening halfword stores. |

The third input is represented as addressing signed 16-bit storage. No length, array extent, allocation, or enclosing object layout is supplied. Multiplying its numeric address does not establish access within the original object.

The first two positions have no visible direct use. This does not establish their irrelevance to implicit machine state consumed by unresolved calls.

### Implicit inputs

Execution also depends on:

- An incoming 32-bit machine value shifted left by four.
- An incoming signed 16-bit machine value shifted left by five.
- An incoming control-flow-related value used to construct the first call target.
- Global storage and computed-address memory.
- Indirect-call results, including additional register results.
- Results represented as 64 bits and subsequently consumed as two 32-bit halves.

For this contract, descriptive global labels distinguish the represented observations:

- **Clearing global:** sampled for the first global-derived halfword clears.
- **Reset global:** repeatedly assigned zero.
- **Selector global:** later used numerically to form byte destinations; its declaration and load width are unavailable.
- **Auxiliary global:** cleared and subsequently read on separate occasions.
- **Reduced-result global:** receives a call result shifted right by 18.

These labels describe uses, not authenticated meanings or proven nonoverlapping storage.

### Outputs, completion, and preconditions

No explicit return value, status code, error object, timeout, cancellation input, or normal cleanup path is represented.

Progress requires every reached memory access to be permitted at its represented width and every reached indirect target to support the actual calling convention. Alignment requirements are unknown. A valid two-byte object at the third input is insufficient: execution also accesses scaled addresses, call-derived addresses, global-derived addresses, and low absolute addresses.

A fault or nonreturning callee can prevent subsequent effects. Exact fault reporting and recovery are **documented_only**.

## Behavior

### Widths, arithmetic, and ordering

General values and addresses are predominantly represented at 32 bits. Explicit memory accesses include unsigned-byte reads and 8-, 16-, and 32-bit writes. Narrow stores retain the corresponding low-order bits.

Unsigned right shifts are logical. Masks operate on the represented 32-bit value. Splitting a represented 64-bit result yields its low and high 32-bit portions; this does not establish a semantic 64-bit return convention.

Some shifts and multiplications are represented using signed quantities. Their executable overflow semantics are **documented_only**. Arithmetic conclusions relying on 32-bit truncation are conditional on that machine-bit interpretation. No bounds or overflow checks are represented.

Repeated reads are separate observations. Repeated writes are separate effects, including equal-value writes to the same destination. Calls may observe prior writes and mutate storage used by later reads. No global-preservation assumption permits combining observations across calls.

### Opening calls and halfword writes

Four indirect calls precede the first explicit memory store:

1. A call receiving twice the third input’s numeric address and the implicit 32-bit value shifted left by four.
2. A call with no explicit arguments shown.
3. A call receiving twice the third input’s numeric address in both shown argument positions.
4. Another call with no explicit arguments shown.

An argument-free presentation does not establish that a callee consumes no registers or other machine state.

Let **P** be the third input’s numeric address, **V** the fourth input’s 16-bit pattern, and **H** the low 16 bits of the implicit signed halfword shifted left by five. The following halfword writes occur in order:

- V at 2P, then H at P.
- V at 128P, then H at 64P.
- Three pairs, each writing V at 128P and the low halfword of P shifted left by seven at 64P.
- Four pairs, each writing zero at 128P and that same narrowed shifted-P value at 64P.

Aliasing does not remove or reorder these accesses.

### Three observations of the clearing global

After the opening writes, the clearing global is read **three times before the first clearing store**. Denote the observations, in read order, by **A**, **B**, and **C**.

- A supplies all repeated destinations scaled by 1,048,576 and 524,288.
- B supplies the destination scaled by 32.
- C supplies the destination scaled by 64.

The ordered 16-bit zero stores are:

| Store order | Destination |
|---:|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

There is no represented intervening call among these three reads, but equality is not established. Asynchronous changes, overlapping mappings, or read-sensitive storage cannot be excluded. Describing the destinations using one sample requires an explicit stability assumption.

The reset global is then assigned zero.

### Initial call chains and derived halfword destinations

Several ordered indirect-call chains follow, separated in places by further zero assignments to the reset global. Early shown arguments are zero; later arguments include shifted results, repeated results, and low/high portions of represented 64-bit results. No success or address-validity checks precede consumption of these results.

A substantial middle region derives addresses from high result portions, commonly by shifting left by 16. Its explicit halfword effects include writes:

- At twice a derived address.
- At the derived address itself.
- At that address plus its low 24 bits logically shifted right by 14.
- At 256 times the address.
- At that scaled address plus a displacement produced by intervening calls.

Values include zero, narrowed shifted addresses, previously retained halfwords, and masked bit fields. Some writes are consecutive; others follow calls made after address preparation.

Under 32-bit bit-vector semantics, shifting an address left by 16 clears its low halfword. Further left shifts cannot restore those discarded low bits. Several narrowed values are consequently zero, but the associated stores remain observable.

A later subregion forms a smaller destination by masking a derived address to 24 bits and shifting right by eight. It writes at that destination and twice that destination, then performs repeated halfword writes and scaled clears.

The complete site-by-site middle call trace is **documented_only** in this account. These recurring forms do not authorize replacing distinct sites with one generic operation or changing their call/write order.

### Zero-address and result-address clearing

A later region establishes zero-valued quantities and derives twelve halfword destinations that collapse to address zero under the represented local data flow. All twelve stores write zero, with no represented validation. Calls precede the store sequence; none is represented between these twelve stores.

This establishes neither that address zero is writable nor that the accesses are harmless. Validity of that mapping is an execution precondition, not an inferred guarantee.

After another reset-global zero assignment and an indirect-call chain, a returned address receives a zero halfword at twice the address and then at the address itself.

Four subsequent groups use additional register results as address bases:

- Each of the first three groups performs two ordered pairs: zero at twice the base, then zero at the base.
- The fourth group performs one such pair.

The auxiliary global is then assigned zero through a zero-valued expression. No ownership or lifetime of these result-derived destinations is established.

### Explicit byte selectors and word-oriented storage

The next large region interleaves calls with byte and word accesses.

A recurring pattern reads an **unsigned byte** from a computed address, adds 17 to that byte’s numeric value, and writes one byte at the resulting destination. These destinations lie from 17 through 272 inclusive. This is not a full-width pointer load.

Written values include zero, narrowed shifted call results, low bytes of 32-bit memory reads, values shifted right by 22, and masked fields. A later clearing write often obtains a fresh selector after calls. A nonzero write and a subsequent zero write therefore need not target the same address.

Word accesses include reads at displacements four and 20 and writes at displacement 20. Some bases are scaled by four, eight, 16, or larger factors. Other regions read adjacent words at offsets zero and four and pass an address displaced by 12 to a call. These facts do not establish one common object type, array length, or ownership model.

Other explicit effects include:

- Two byte writes carrying the same retained value, first at base plus 17 and then at base plus one.
- A byte write of eight and, after calls, a byte write of five at the same retained base plus 17.
- A narrowed scaled-value write at displacement 28.
- Word writes followed by later calls and reads that may observe intervening changes.

Where a statement combines a word-value read with a destination-selector read, finer operand-read ordering is **documented_only**; both supply the subsequent byte store.

### Selector-global observations

The selector global is distinct from the explicit unsigned-byte selector reads above. Its declaration, signedness, and load width are not supplied. Conversion of an observation to unsigned 32 bits does not establish an 8-bit load.

Three relevant observations occur at separate stages:

1. **Earlier zero-write observation.** After a call chain, the selector global is sampled and converted to unsigned 32 bits. Zero is written as one byte at that value plus 17. Following calls use the retained value. A later selector read instead reads an explicit unsigned byte at twice that retained value plus one, then clears byte storage at the newly read byte plus 17.
2. **Auxiliary-value write observation.** Much later, after the auxiliary snapshot described below and another call chain, the selector global is read again to form the destination for the low byte of that snapshot.
3. **Shifted-value write observation.** After further calls, the selector global is sampled again and converted to unsigned 32 bits. This fresh sample selects the destination for the low byte of the auxiliary snapshot shifted right by 22. The sample is retained across another call chain and later supplies a **32-bit read at 64 times its value**.

The second and third observations are not reuse of the first. The retained third sample, rather than a fresh selector-global read, supplies the later 64-scaled word-read address.

No 17–272 destination bound is established for these global-derived writes.

### Auxiliary-global observations and late dependencies

An earlier auxiliary-global read occurs after its initial zero assignment and many calls. That observation is retained across more calls and shifted left by five for a later 32-bit store. Its value is not established as zero.

Later, the auxiliary global is explicitly assigned zero again. The ordering is:

- A call chain executes.
- A call-derived destination receives a 32-bit zero.
- The auxiliary global is read into a retained snapshot.
- Another call chain executes.
- A fresh selector-global observation supplies the destination for a byte containing the snapshot’s low eight bits.
- Further calls execute, including arguments derived from the snapshot.
- Another selector-global observation supplies the destination for a byte containing the snapshot logically shifted right by 22, narrowed to eight bits.
- Further calls execute.
- The retained selector sample supplies the word read at its value multiplied by 64.
- That word is written at four times its own value plus 20.
- The auxiliary global is **independently reread**. This new observation, multiplied by 33,554,432, supplies a retained destination base.
- Another call chain executes.
- The previously read word is stored at that retained base plus 20.

Thus the last word-store destination uses the later auxiliary observation, not the earlier snapshot. Calls separate those observations and also separate preparation of the final destination from its store. No equality or zero value follows from the preceding clear.

### Separate observations of absolute address 68

The represented 32-bit storage at absolute byte address 68 is observed separately:

- After writing eight at a retained base plus 17, it is read for a call argument.
- After that call chain and the byte write of five, it is read again for another call argument.
- Much later, after numerous additional effects and calls, it is read again as the source of a 32-bit store at eight times a current call result plus 20.

These are three observations, not one cached value.

After the third observation, a masked field derived from the current call result is retained. Following another call chain, a separate 32-bit read occurs at **that field plus 68**, and its value supplies another word store. This derived-address read is not necessarily a fourth observation of absolute address 68; it coincides only when the field is zero.

### Reduced result and terminal loop

A later call result is logically shifted right by 18 and assigned to the reduced-result global. Under unsigned 32-bit semantics, the assigned value is between zero and 16,383. Shifting that retained reduced value right by another 19 produces zero in nearby call arguments. Those calls may still have effects.

Before the terminal loop, further word writes and call chains occur. A retained selector-base quantity is zero. An unsigned byte is therefore read from absolute address one, and the low byte of a call result shifted left by two is written at selector plus 17.

Each loop iteration contains:

- Five ordered indirect calls, beginning with arguments containing a carried 32-bit value and the current selector shifted left by 18.
- A fresh unsigned-byte read from address one.
- One byte write at that fresh selector plus 17.
- Five further ordered indirect calls, the first receiving a result shifted left by two.
- An update of the carried value from the final result shifted left by two.

The first loop byte store contains the low byte of the initial shifted value logically shifted right by 22. A separate retained store-source quantity is then set to zero. Every subsequent loop byte store contains zero.

The selector is reread each iteration, so destinations may change. No loop exit, explicit delay, or normal return is represented.

## Side effects

The visible side-effect surface comprises ordered byte, halfword, and word accesses; global assignments and repeated observations; indirect calls with unknown transitive effects; and potentially indefinite execution.

No visible operation establishes allocation, ownership transfer, retention, reference counting, or release. Unresolved callees may nevertheless allocate, retain addresses, mutate globals, or release resources.

There is no represented rollback. Earlier effects may remain if a later access faults or a callee does not return.

Thread safety, reentrancy, atomicity, synchronization, interrupt behavior, and device ordering are **documented_only**. Access width alone establishes none of them.

## Dependencies

The supplied dependency map identifies only **F-cfca9fae92bd** itself. No separate opaque function IDs are available for the indirect targets.

Those targets remain **documented_only unresolved dependencies**. Repeated target-construction forms do not establish shared callee identity.

Their visible roles include accepting shown argument patterns, producing 32-bit results, producing represented low/high result pairs, and supplying additional register results used as addresses or values. Their actual signatures, error conventions, global effects, preservation rules, and ownership behavior are unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening narrowing.** If the implicit signed halfword is −1 and the shift follows machine-bit semantics, H is `0xFFE0`. The store remains 16 bits.

2. **Independent clearing samples.** If the clearing-global observations are A = 1, B = 2, and C = 3, the first two zero-halfword destinations are 192 and 64. The remaining destinations alternate 1,048,576 and 524,288 twice. Substituting one sample for all three is incorrect.

3. **Unsigned-byte selector.** An explicit selector-byte read of 255 selects destination 272, not 16.

4. **Global-selector width.** If the selector global’s actual declaration and load permit a value of 300, a corresponding plus-17 destination is 317. This example does not establish that such a load is supported; it demonstrates why the byte-selector bound cannot be imposed without that prerequisite.

5. **Distinct late selector observations.** If the three selector-global observations differ, each global-derived byte write uses its own observation. The 64-scaled word read uses the retained third observation despite intervening calls.

6. **Auxiliary reread.** If the earlier auxiliary snapshot is 7 and the later reread is 1, snapshot-derived byte values use 7, while the later word-store destination is 33,554,452. Reusing 7 for that destination is incorrect.

7. **Address-68 mutation.** If calls change the word at address 68 between its three observations, each consumer receives its corresponding observed value. The later field-plus-68 read remains independent.

8. **Aliasing and completion.** Coincident destinations retain their ordered writes. If the terminal loop is reached and all calls return, execution continues indefinitely; after the first loop store, subsequent loop stores contain zero at freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- Recovered function boundaries, calling conventions, and omitted control flow.
- Exact declarations and access widths of globals not explicitly typed in the supplied material.
- Global overlap, storage meaning, asynchronous mutation, and read-sensitive behavior.
- Signed overflow, alignment, endianness, and fault semantics.
- Indirect-target identity, resource behavior, and transitive effects.
- Whether represented 64-bit results are semantic wide returns or paired register outputs.
- Finer expression-level read ordering and the complete middle-region call trace.
- Whether the terminal loop represents intended permanent execution.
- Any application-level success condition.

No safe-null, bounded-execution, idempotence, complete-reset, or cleanup guarantee is established.

## Evidence

This contract uses only the supplied static representation. Its strongest evidence is explicit access width, literal displacement and scale, retained-value dependency, separate global observation, call boundary, repeated store, and unconditional loop structure.

Recovery warnings report omitted unreachable regions and overlapping global symbols. They limit interpretation rather than authenticate symbol meanings.

No implementation access, runtime tests, execution traces, fault observations, or hardware verification have been performed. No snapshot identifier is asserted here.
