<!-- Trusted provenance: F-d7dd6ff7a8d7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d7dd6ff7a8d7

## Purpose

F-d7dd6ff7a8d7 performs an ordered sequence of indirect calls and computed-address memory accesses, ending in unconditional repetition. Direct effects include 16-bit stores, unsigned byte reads, byte stores, 32-bit reads and stores, and updates to shared storage.

An application-level purpose is not established. Initialization, device control, and link-like state manipulation are possible interpretations, not contractual meanings.

This contract distinguishes:

- **Established static evidence:** access widths, arithmetic relationships, data retention, and ordering visible in the supplied representation.
- **Inferred intent:** possible semantic interpretations, which impose no acceptance requirements.
- **documented_only unknowns:** properties that cannot be resolved from that representation.

The described behavior is conditional on execution reaching each operation, earlier calls returning, and earlier accesses completing. It does not independently validate the represented function boundary or calling convention.

## Interface

### Explicit inputs

| Position | Represented width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit consumption in the body. |
| Second | 32 bits | No explicit consumption in the body. |
| Third | 32-bit address-valued quantity, presented as a pointer to signed 16-bit storage | Numeric address arithmetic, outgoing call arguments, and direct halfword destinations. |
| Fourth | 16 bits | Contents of repeated initial halfword stores. |

The third input is not established as an ordinary buffer pointer. Multiplying its numeric address by two, 64, or 128 scales the address itself; it does not describe an element offset within an allocated object.

The first two inputs’ apparent non-use does not establish that unresolved calls ignore their incoming machine-register contents.

### Implicit inputs and shared storage

Execution also depends on incoming machine state: a 32-bit value shifted left by four, a 16-bit value shifted left by five, and a control-address value used to calculate the first indirect target.

For this contract, shared locations receive descriptive labels, not semantic types:

- **Seed storage:** supplies three distinct address-seed observations.
- **Clear storage:** repeatedly receives zero.
- **Selector storage:** supplies three distinct address-valued observations.
- **Scratch storage:** a represented 32-bit word with multiple writes and reads.
- **Status storage:** receives an unsigned extracted field.

These labels do not establish disjoint storage. The supplied material warns that shared symbols overlap.

Other inputs include dependency results, secondary machine outputs, words read at numeric address `0x44`, and all memory reached through calculated addresses.

### Result, completion, and preconditions

No explicit return value is represented. The terminal region has no visible exit. Once reached, it continues indefinitely if its calls return and its accesses complete.

Each executed prefix requires executable indirect targets, a compatible actual calling convention, and permitted memory accesses at the represented widths and addresses. Alignment requirements are environment-dependent. Dependency outputs used as addresses must support the ensuing accesses.

No null, range, alignment, capacity, or dependency-failure checks are visible. Address zero is used without rejection. No recovery, rollback, or normal error return is established.

## Behavior

### Arithmetic and access model

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities:

- Byte stores retain the low eight bits.
- Halfword stores retain the low sixteen bits.
- Word accesses transfer 32 bits.
- Represented 64-bit results are separated into low and high 32-bit halves.
- Explicit byte selectors are unsigned and zero-extended.
- Explicit unsigned right shifts are logical.
- Low-24-bit and low-30-bit masks precede their associated shifts.

Address calculations suggest 32-bit machine arithmetic. Signed left shifts and multiplication do not, by themselves, establish defined overflow behavior. Arithmetic reductions and examples involving these operations are conditional on a 32-bit bit-vector interpretation.

Byte order, access atomicity, and device-memory semantics are unknown. A halfword or word access must not be replaced contractually with independently observable byte accesses.

### Opening calls and halfword stores

Four indirect calls precede the first direct store:

1. A call receiving twice the third input’s numeric address and the implicit 32-bit input shifted left by four.
2. A call with no explicit arguments shown.
3. A call receiving twice the third input’s numeric address in both shown argument positions.
4. Another call with no explicit arguments shown.

The first target depends on incoming control state. Subsequent opening targets depend on embedded control-address constants. Calls remain observable boundaries even when no result is visibly consumed.

Let **P** be the third input’s numeric address, **D** the fourth input’s 16-bit contents, **S** the low sixteen bits of the implicit 16-bit input shifted left by five, and **T** the low sixteen bits of P shifted left by seven.

The initial direct-store phase has eighteen halfword stores, without intervening calls:

| Portion | Ordered destinations and contents |
|---|---|
| Opening four stores | D at 2P; S at P; D at 128P; S at 64P. |
| Next three pairs | D at 128P, then T at 64P, repeated three times. |
| Final four pairs | Zero at 128P, then T at 64P, repeated four times. |

No original contents at these destinations are explicitly read first. Aliasing does not remove stores or change their order.

### Three seed observations and six clearing stores

Before the first seed-derived store, seed storage is read three times in order:

| Observation | Retained use |
|---|---|
| First | Supplies the captured seed for the final four scaled stores. |
| Second | Determines the destination scaled by 32. |
| Third | Determines the first destination, scaled by 64. |

There is no intervening indirect call among these three represented reads. Nevertheless, they are distinct observations; their values are not required to agree.

If their respective values are **A**, **B**, and **C**, six halfword zero stores follow in this order:

- At 64C, then at 32B.
- At 1,048,576A, then at 524,288A.
- Again at 1,048,576A, then at 524,288A.

The last four stores reuse the first captured value rather than rereading seed storage.

Clear storage then receives zero. Further explicit zero assignments separate later dependency phases. These assignments do not guarantee that the location remains zero across calls or overlapping accesses. Its exact width is documented_only.

### Dependency-derived halfword configuration

The next region contains indirect-call chains consuming zero argument groups, shifted primary results, split 64-bit results, and secondary machine outputs.

Several destination bases are formed by shifting a dependency-derived 32-bit value left by sixteen. Visible halfword destinations include:

- Twice a captured base.
- The base itself.
- The base plus its masked low 24 bits shifted right by fourteen.
- 256 times the base.
- 256 times the base plus another dependency result.

Repeated stores to the same destination remain distinct, including identical stores. Some halfword contents are retained from earlier groups and used in later groups; these are not independent records.

Under 32-bit bit-vector arithmetic, a base formed by a left shift of sixteen has a zero low halfword. Narrowing that base, or its further left shift by eight, to sixteen bits yields zero. These reductions do not validate destinations or eliminate accesses. Other extracted-and-shifted contents need not be zero.

A later tail also uses an address obtained from a base’s masked low 24 bits shifted right by eight, and destinations obtained from the base’s unsigned upper half scaled by 8,388,608 and 4,194,304.

After another clear-storage assignment and intervening calls, an explicitly zero-derived phase attempts twelve halfword zero stores to numeric address zero. There is no guard or duplicate-address suppression.

### Clearing through dependency outputs

A subsequent call chain provides a primary address-valued result. Two halfword zero stores target twice that numeric result and then the result itself.

Four later dependency groups supply secondary machine outputs used as addresses:

- Each of the first three groups causes four halfword zero stores, alternating between twice the captured output and the output itself.
- The fourth group causes two halfword zero stores, in that same destination order.

No allocation, ownership, extent, or address validation is established for these outputs.

### Extended byte and word updates

The extended region repeatedly reads an unsigned byte selector and stores a byte at numeric address **selector + 17**. These particular destinations range from `0x11` through `0x110`.

Selector-source addresses include computed bases plus one, with bases formed using scales such as two, four, sixteen, 64, 128, 1,024, and 2,048. Other sources use larger scales. Some selectors are retained for outgoing arguments; others are reread after intervening calls.

Stored byte contents include zero, narrowed shifted dependency results, low bytes of separately read words, and narrowed upper fields of previously captured words. Where a source word and selector occur within one store expression, their precise relative read order is not established beyond both preceding the resulting store.

Other byte stores use full-width computed destinations directly, including offsets one, seventeen, and twenty-eight. The unsigned-byte destination bound does not apply to those stores or to selector-storage-derived destinations.

Word updates include destinations at four, eight, sixteen, 512, and 4,096 times dependency-derived quantities, plus twenty. Values may be retained across calls, copied from memory, or obtained by shifting another value. Word reads also supply subsequent scaled addresses.

Offsets four and twelve occur within word-addressed access groups. These offsets establish access locations, not a verified object layout, record extent, ownership scheme, or type.

### Three selector-storage observations

The shared selector location is not interchangeable with an ordinary unsigned byte selector. Its source width is unresolved; visible uses treat its observed value as an address-valued quantity, including unsigned 32-bit conversions.

Three distinct observations occur:

1. **Extended-region observation.** After an indirect-call chain, selector storage is read and the captured value determines a byte destination at that value plus seventeen; zero is stored there. The capture survives subsequent call chains, supplies outgoing arguments directly and shifted left by two, and later determines the address of a fresh unsigned byte read at twice the capture plus one. That byte becomes a new selector; it is not another selector-storage read.

2. **Later direct-destination observation.** Following the later scratch clear, scratch capture, and another call chain, selector storage is freshly read to determine a byte destination at its observed value plus seventeen. The contents are the low byte of the retained scratch capture.

3. **Final retained observation.** After further calls, selector storage is freshly read again. This capture determines a byte destination at capture plus seventeen, receiving the low byte of the retained scratch value logically shifted right by twenty-two. After five further indirect calls, the same selector capture—not a fresh shared read—determines a 32-bit read at 64 times its value.

The word obtained by that last read is then stored at four times its own numeric value plus twenty. Changes to selector storage after the final capture do not change this word-read address.

### Scratch-storage chronology

The scratch word’s direct accesses have the following chronology:

1. **Initial zero assignment.** After the secondary-output clearing groups, scratch storage receives zero before the extended byte/word region.
2. **First retained read.** Much later, after a derived word store, the scratch word is read. Seven intervening indirect calls occur before its captured value, shifted left by five, is stored at a dependency-derived word destination of the form four times a result plus twenty. That store uses the capture, not a later shared read.
3. **Second zero assignment.** After further byte/word activity, scratch storage is explicitly cleared again.
4. **Post-call retained read.** Five calls follow that clear, then a dependency-derived word destination receives zero. Scratch storage is then read and captured. Another five calls precede the byte store using the second selector-storage observation. The scratch capture supplies that byte’s low eight bits, a call argument shifted left by two, a later argument logically shifted right by six, and the later byte contents obtained by a right shift of twenty-two.
5. **Additional destination-forming read.** After the final selector capture has supplied the scaled word read and the resulting word store, scratch storage is freshly read again. This observation is multiplied by 33,554,432 to capture another destination base. Five calls intervene before a word store at that base plus twenty; its value is the word previously read using the final selector capture.

Neither explicit clear permits later observations to be inferred as zero. Nor may all scratch reads be replaced by one snapshot.

### Independent reads at and near `0x44`

There are three distinct 32-bit reads at numeric address `0x44`, plus a separate field-derived word read:

- A direct byte destination first receives eight. A word read at `0x44` then supplies the second argument of a call whose first and third shown arguments are the same shifted word-derived value.
- Four further calls follow that consuming call. The same direct byte destination then receives five. A fresh word read at `0x44` supplies the second argument of a different call, whose first shown argument is a newly returned result shifted left by two.
- Much later, another fresh word read at `0x44` supplies a word-store value. Its destination is eight times a newly returned 32-bit quantity plus twenty.
- That returned quantity also supplies an extracted field: its low thirty bits, logically shifted right by twenty. Following another five-call chain, a separate word read at **field + `0x44`** supplies a word-store value at four times another result plus twenty.

The field ranges from zero through 1,023, so the last source address ranges from `0x44` through `0x443`. Even when the field is zero, the field-derived read remains a distinct observation. Neither earlier call-argument read supplies the later store by caching.

### Status and terminal repetition

A dependency’s unsigned 32-bit result is logically shifted right by eighteen and assigned to status storage. The extracted value ranges from zero through 16,383. A subsequent right shift of such an extracted value by nineteen is necessarily zero; this does not eliminate the calls receiving it.

Before the final repetition, additional word stores propagate zero and dependency-derived scaled values. A final dependency result is shifted left by two. Its low byte is written to selector plus seventeen, using a fresh unsigned byte read from numeric address one.

The repeating body then:

- Executes at least once and has no visible exit condition.
- Contains ten indirect calls, divided into two groups of five.
- Starts the first group using the current shifted result and the previously captured selector shifted left by eighteen.
- After that group, rereads an unsigned byte at numeric address one and stores a byte at the newly observed selector plus seventeen.
- Uses the low byte of a retained unsigned value shifted right by twenty-two for that store.
- Uses the first group’s final primary result, shifted left by two, in the second group’s opening call.
- Retains the second group’s final result shifted left by two for the next iteration’s opening arguments.

The write-source retention is separate from the changing call-argument value. Initially it contains the pre-loop shifted result; at the end of the first iteration it is explicitly set to zero and is not replaced by later results. Therefore, all subsequent repeating-body byte stores supply zero, while their destinations may change.

## Side effects

Direct effects comprise ordered reads and writes at computed addresses and shared locations. Repeated writes, independent reads, and call boundaries are observable obligations, not merely a specification of final memory contents.

No direct allocation, release, resource acquisition, or ownership transfer is established. A dependency receiving an address is not thereby known to retain, free, exclusively own, or preserve it.

No locking, atomic protocol, interrupt exclusion, or reentrancy protection is visible. Earlier effects may remain if a later access faults or a dependency never returns. There is no established cleanup or rollback.

## Dependencies

Only F-d7dd6ff7a8d7 has a resolved opaque identity. The following opaque labels describe unresolved dependency surfaces, not verified distinct functions:

| Opaque label | Surface |
|---|---|
| F-unresolved-01 | Opening target derived from incoming control state. |
| F-unresolved-02 | Targets derived from embedded control-address constants. |
| F-unresolved-03 | Calls supplying primary 32-bit numeric or address-valued results. |
| F-unresolved-04 | Calls represented as producing split 64-bit results. |
| F-unresolved-05 | Calls associated with consumed secondary machine outputs. |

These labels may refer to overlapping actual targets. No interchangeable API is established.

For every unresolved dependency, global preservation, memory effects, ownership, error handling, calling convention, and return behavior remain documented_only. Calls with no shown arguments may still consume implicit machine state.

## Acceptance examples

These are conditional static obligations, not executed tests. All assume prior calls return and the relevant accesses are permitted.

### Initial ordering and aliasing

For P = `0x100`, D = `0x1234`, and implicit 16-bit input three, the opening stores supply `0x1234` at `0x200`, `0x0060` at `0x100`, `0x1234` at `0x8000`, and `0x0060` at `0x4000`. Later stores at `0x4000` supply `0x8000`.

For P = zero, all eighteen initial destinations coincide at zero. Every store is still attempted in order.

### Independent seed observations

If the three seed reads yield one, two, and three, the six zero-store destinations are, in order:

`0xC0`, `0x40`, `0x100000`, `0x80000`, `0x100000`, `0x80000`.

Using any one observation for all six addresses violates the represented mapping.

### Selector-storage capture and reuse

If the later direct-destination observation yields `0x100`, its byte destination is `0x111`. If the final retained observation yields `0x200`, its byte destination is `0x211` and the subsequent word-read address is `0x8000`.

A dependency changing selector storage to `0x300` before that word read does not change the captured address to `0xC000`.

### Scratch mutation across calls

If the first retained scratch read yields three, its subsequent shifted word store supplies 96 despite a later dependency changing scratch storage.

If the post-clear scratch capture yields `0x004000AB`, its two associated byte stores supply `0xAB` and one. If the additional destination-forming read yields two, its retained destination is `0x04000014`, irrespective of the earlier capture.

### Separate `0x44` observations

If the two call-argument reads yield different words, the respective calls receive those different observations. If the later fixed-address read yields a third word, that third word supplies its store.

For a later returned quantity of `0x00400000`, the fixed-address copy targets `0x02000014`, and the separate extracted-field source is `0x48`.

### Repetition and partial failure

A retained initial shifted value of `0x00400000` supplies one to the first repeating-body byte store; later iterations supply zero. Selector seven gives destination `0x18`.

If an earlier store succeeds and a later access faults, no restoration of the earlier contents is established.

## Uncertainties

The following remain documented_only:

- Accuracy of the apparent interface, boundary, and implicit machine inputs.
- Actual dependency identities, contracts, return widths, and secondary outputs.
- Exact widths and overlap relationships of shared locations other than represented word accesses.
- Whether addresses identify RAM, device registers, aliases, or invalid memory.
- Alignment, byte order, atomicity, and asynchronous mutation mechanisms.
- Signed overflow and shift interpretation outside the conditional bit-vector model.
- Operand-read ordering not resolved by the supplied representation.
- Effects of reported removed unreachable regions on control-flow confidence.
- Whether unconditional repetition reflects intentional application behavior.

Initialization and protocol-like processing remain inferred intent only.

## Evidence

This contract derives solely from static inspection of the supplied representation. Ordering claims distinguish explicit separate reads, captured-value reuse across calls, narrowed stores, computed destinations, and unconditional repetition.

The supplied warnings about overlapping shared symbols and removed unreachable regions are limitations, not evidence of missing semantic behavior.

No runtime tests, memory traces, instruction-level validation, implementation access, or dependency resolution have been performed. Acceptance examples are arithmetic and ordering criteria, not observed executions.
