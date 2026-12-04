<!-- Trusted provenance: F-e1df86ef2e02; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e1df86ef2e02

## Purpose

F-e1df86ef2e02 performs an extended ordered sequence of indirect calls, memory reads, and writes, followed by an unconditional repeating call-and-write region.

An application-level purpose is not established. Some effects resemble initialization or configuration, but the evidence does not establish a device, subsystem, buffer-processing operation, or successful initialization outcome.

The established contract is an observable execution trace dependent on explicit arguments, incoming machine state, unresolved dependencies, and shared memory. If execution reaches the terminal loop and its calls and memory accesses continue to complete, the function does not return.

## Interface

### Explicit inputs

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit reference in the supplied body. |
| Second | 32-bit opaque value | No explicit reference in the supplied body. |
| Third | Pointer to 16-bit storage, converted to a 32-bit numeric address | Supplies addresses and values through multiplication, shifting, and narrowing. |
| Fourth | 16-bit opaque value | Supplies repeated 16-bit stores in an early write region. |

The third argument is not established as an array base. There is no length, terminator, allocation extent, or bounds check. Multiplying its numeric address does not mean advancing within an established object.

The absence of explicit uses of the first two arguments does not establish their irrelevance under the unresolved calling convention.

### Ambient inputs

Execution additionally depends on incoming control state, an incoming byte, an incoming 32-bit quantity, indirect-call results, additional post-call machine-state values, and memory at derived addresses. Some call results are represented as 64-bit quantities; their low and high 32-bit portions are used separately.

These inputs cannot safely be replaced with zero or inferred from the four arguments.

### Completion and preconditions

The represented interface provides no return value, and the represented body has no normal return path.

To reach any particular effect, preceding calls must return and preceding accesses must complete. Encountered targets must be executable, derived addresses must permit the specified access widths, and the environment must define the represented address conversions and arithmetic. A non-null third argument alone is insufficient.

No error return, checked failure status, rollback, or recovery path is established.

### Arithmetic conventions

Access widths are 8, 16, and 32 bits. Narrowing to a byte or halfword retains the low eight or sixteen bits, respectively.

Arithmetic simplifications below are conditional on 32-bit bit-vector arithmetic: address calculations wrap modulo \(2^{32}\), and explicitly unsigned right shifts insert zeros. Signed shifts and overflowing signed expressions in the supplied representation do not independently establish portable arithmetic semantics.

## Behavior

### Trace ordering and neutral storage labels

Separate represented operations retain their order. Repeated writes are separate effects, even when their address and value coincide. Calls separating accesses remain observable boundaries; no shared-state preservation is assumed.

The following neutral labels distinguish shared accesses without asserting non-aliasing:

| Label | Established role |
|---|---|
| **Shared A** | 32-bit address seed sampled before an early halfword-clearing group. |
| **Shared B** | Shared storage explicitly assigned zero five times across successive regions. |
| **Shared C** | 32-bit working storage assigned zero twice and sampled three separate times. |
| **Shared D** | Selector-like shared storage read at several later points; its declaration width is unavailable. |
| **Shared E** | 32-bit status storage assigned an unsigned shifted call result. |
| **Fixed word** | 32-bit storage at numeric address 68, sampled at multiple distinct points. |

The labels distinguish represented access sites, not proven independent physical objects. Overlapping shared storage is explicitly a limitation of the evidence.

Relative evaluation order between multiple reads within one compound expression is not established unless their data dependency requires it.

### Initial call-dominated region

Execution begins with a long ordered sequence of indirect calls. The first target depends on incoming control state. Most subsequent targets are expressed using code-location-derived arithmetic; their identities remain unresolved.

Recurring groups obtain a 32-bit result and pass that result shifted left by two to a later call. Similar shapes do not establish identical dependencies.

At two separate early points, a returned word supplies an address by left shift of three, and the incoming ambient byte is written there. Each write precedes a call receiving two copies of that result shifted left by fourteen.

There is no represented validation of these results or addresses.

### Argument-derived halfword writes

Calls later receive twice the third argument’s numeric address and, at one point, the incoming ambient word shifted left by four.

The following uninterrupted store region writes:

- The fourth argument at twice the third argument’s address.
- The low sixteen bits of that address shifted left by fifteen at the third argument’s address itself.
- At the address scaled by 128, four writes of the fourth argument followed by four zero writes.
- Immediately after each of those eight writes, a companion halfword write at the address scaled by 64.

The first companion value is the address shifted left by fifteen and narrowed to sixteen bits. The remaining seven companion values are the address shifted left by seven and narrowed to sixteen bits.

These are numeric-address transformations. Aliasing among destinations is not excluded.

### Early shared clearing and result-derived halfword writes

Shared A has three explicit read occurrences in the initial clearing setup: one supplies a retained seed, another supplies the destination scaled by 32, and another supplies the first destination scaled by 64. No call separates those occurrences, but the evidence does not require them to be one physical sample.

The halfword writes occur at the sampled seed scaled by 64, then the separately derived destination scaled by 32, then twice through the ordered pair of retained-seed destinations scaled by 1,048,576 and 524,288. Every value is zero.

Shared B is then cleared. Calls follow, Shared B is cleared again, further calls follow, and Shared B is cleared a third time before the extended result-derived halfword region.

That region consumes 32-bit and represented 64-bit call results. Recurring destination forms include:

- A high-result word shifted left by sixteen.
- Twice that address.
- That address plus its masked low 24 bits shifted right by fourteen.
- That address scaled by 256.
- That scaled address plus a newly returned offset.

Values include zero, narrowed shifted words, and an extracted bit shifted into a halfword’s top bit. Several destinations receive repeated writes, with intervening calls elsewhere in the region.

Under 32-bit bit-vector arithmetic, a word shifted left by sixteen has its low sixteen bits clear. Narrowing it, or further left shifts of it, therefore produces zero. This does not permit collapsing the region: addresses, calls, reads, and repeated writes remain observable.

The region ends with additional paired halfword writes, including repeated writes at twice a retained address followed by zero at that address, and two ordered pairs of zero writes at scales 8,388,608 and 4,194,304 of an extracted word. Shared B is cleared a fourth time.

### Explicitly zero-derived stores

A subsequent call sequence initializes working quantities to zero. Those quantities remain zero in the represented dataflow despite intervening calls.

The ensuing uninterrupted block contains twelve 16-bit zero writes to numeric address zero. No guard is represented. This is conditional static dataflow evidence, not evidence that address zero is writable.

Shared B is cleared a fifth time afterward. Further calls yield a pointer and additional post-call pointers used for zero halfword writes. Several groups repeat the ordered pair “twice the pointer’s numeric address, then the pointer itself.”

Shared C is then assigned zero for the first time. Its value is not assumed to remain zero across subsequent calls.

### Selector-directed byte and word operations

A large later region alternates calls with byte and 32-bit memory operations.

For the explicit byte-selector pattern, an unsigned byte is read and zero-extended; the write destination is its numeric value plus seventeen. This destination lies between 17 and 272 inclusive. It is not a field relative to a proven object base.

Selector-read addresses include scaled derived addresses plus one and retained values scaled by two or four plus one. Values written include zero, low bytes of shifted call results, low bytes of separately sampled words, and bytes extracted after unsigned right shifts.

Selectors are repeatedly sampled after calls. A later zero write need not target the same address as an earlier nonzero write.

The associated word operations frequently address a scaled quantity plus twenty. Values include zero, selectors, scaled call results, retained address quantities, and memory samples. Word reads also occur at derived bases and base plus four. Where a represented pointer advances by three 32-bit elements, the displacement is twelve bytes. These access forms do not establish an object schema or allocation extent.

### Two direct byte-store pairs

Two pairs in this region are direct writes, not selector-directed writes.

For the **first pair**, a word is read from a derived address, scaled by 1,024, and retained. A later word read at that scaled quantity plus twenty supplies another value; a further word read at that value shifted right by twenty-two, plus twenty, supplies the pair’s direct base. Calls occur before the pair is written.

The retained byte is the low eight bits of the quantity scaled by 1,024. It is written first at the direct base plus seventeen, then at the same base plus one. No call separates these writes. Under 32-bit bit-vector arithmetic, this retained byte is zero.

For the **second pair**, the base is 128 times a separate call result. Its retained byte is the low eight bits of an earlier call result shifted left by three—the earlier result also supplied a preceding word-store destination. Calls separate this pair from the first pair.

The second pair again writes first at its base plus seventeen, then at its base plus one, without an intervening call. Its byte is not established as equal to the first pair’s byte. Neither pair reads a selector to choose its two destinations.

### Direct byte write at displacement twenty-eight

Later, a call result is multiplied by four to form a retained base. A byte write at that base plus twenty-eight stores the base’s low eight bits.

That direct write precedes a zero byte write selected by an unsigned byte read at 8,388,608 times the same call result, plus one. No call intervenes between the direct write and the selector-directed operation.

After subsequent calls, the selector is read again at the same represented selector address and another selector-directed zero write occurs. Reusing the earlier selector is not equivalent.

### Shared C and Shared D sampling

Shared C has two explicit zero assignments and three distinct read points:

1. **Before the second clear:** after the direct byte pairs and a subsequent word write, Shared C is sampled. Calls follow, and a later word store uses this retained sample shifted left by five.
2. **After the second clear:** much later, Shared C is cleared again. Calls and a zero word store follow before Shared C is sampled anew. Further calls precede a byte store using that sample’s low eight bits, directed by a fresh Shared D read.
3. **After further calls:** the preceding sample also supplies a later byte extracted by right shift of twenty-two, but Shared D is read again to select that destination. Additional calls follow. A word is then read at 64 times the retained Shared D sample and written at four times that word plus twenty. Only then is Shared C read a third time.

The third Shared C sample is multiplied by 33,554,432 to derive a retained address. After another group of calls, a word store at that address plus twenty receives the retained word obtained through Shared D.

The third read is not reuse of the second sample. Consequently, even the second zero assignment does not establish any of these later samples as zero.

Shared D is also sampled earlier in the selector/word region to direct a zero byte write. Its later samples and the earlier sample are not interchangeable. Its missing declaration prevents asserting the explicit byte-selector range for every Shared D-directed access.

### Fixed-word sampling and later status effects

At a retained direct base plus seventeen, the function writes byte value eight, performs calls, and writes byte value five to that same retained destination.

The fixed word at numeric address 68 is read separately for the call following the value-eight write and for the call following the value-five write. Calls separate these reads; they are not one retained sample.

Much later, the fixed word is read a third time and copied to a word destination at eight times a newly returned value plus twenty. After intervening calls, a further word read occurs at numeric address 68 plus a displacement derived from that returned value: mask to its low thirty bits, then shift right by twenty. This displaced read supplies another word store. It is not reuse of the third fixed-address sample, even when the displacement is zero.

Later, an unsigned call result shifted right by eighteen is assigned to Shared E. Its value is between zero and 16,383 inclusive. Subsequent calls are not assumed to preserve Shared E.

Additional operations include fresh selector reads from numeric address one, zero byte stores, and word stores using post-call machine-state values.

### Terminal repeating region

Before the loop, a retained loop-related quantity is zero. The function obtains a call result, scales it by four, reads an unsigned byte selector from numeric address one, and writes the scaled word’s low byte at selector plus seventeen.

Each loop iteration performs an ordered group of five indirect calls, re-reads the selector from address one, performs a byte write at selector plus seventeen, and performs another ordered group of five calls. The final result supplies a newly scaled word for the next iteration.

The first in-loop byte write uses the initial scaled word shifted right by twenty-two and narrowed to eight bits. The retained value supplying this extraction becomes zero at the end of the first iteration. Corresponding writes on every later iteration therefore carry zero, although their selectors may change.

Call arguments still depend on evolving results and sampled selectors. This is not established as an inert spin. There is no represented exit condition or normal return.

## Side effects

The explicit memory footprint contains byte, halfword, and word writes, byte and word reads, repeated shared-storage assignments, and accesses to low numeric addresses. It cannot be bounded using the explicit arguments alone.

No explicit allocation, release, ownership transfer, or lifetime management is established. Unresolved dependencies may nevertheless allocate, retain, mutate, or release memory. Returned and post-call pointers have no established ownership or lifetime contract.

Partial effects may precede an invalid access or non-returning dependency. No atomicity, synchronization, reentrancy, thread-safety, or ordinary-memory interpretation is established. Repeated writes cannot be reduced to their final memory image.

## Dependencies

F-e1df86ef2e02 is the only supplied opaque function identity.

All other calls are unresolved indirect dependencies. Their identities, signatures, effects, ownership behavior, failure modes, and global-preservation properties are **documented_only**. The dependency map provides no additional opaque function IDs; none are invented here.

Represented 64-bit results and additional post-call machine-state values do not establish a conventional public return-value layout. Similar call shapes do not prove dependency equivalence.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Repeated writes:** if the argument-derived region completes, the destination scaled by 128 receives four halfword writes of the fourth argument followed by four zero writes, with the specified companion write after each.

2. **Narrowing:** under 32-bit bit-vector arithmetic, shifting an address left by fifteen and narrowing to sixteen bits retains only original bit zero, placed at bit fifteen. An even address produces zero.

3. **Zero-address block:** if reached under the represented dataflow, the block performs twelve halfword zero writes to numeric address zero. Silently skipping them changes the trace.

4. **Unsigned selector:** an explicit byte selector of 255 selects numeric address 272, not a negative or base-relative address.

5. **Direct pairs:** the first pair must write its retained byte at direct base plus seventeen before base plus one, without a call between. The second pair must independently do the same with its own base and retained byte.

6. **Displacement twenty-eight:** if the relevant call result is 65, its four-times base is 260. The direct store writes byte value four at address 288, before the selector-directed zero operation and without an intervening call.

7. **Shared C resampling:** if its three read points observe distinct values, the early shifted word store uses the first, the later byte extractions use the second, and the address scaled by 33,554,432 uses the third.

8. **Fixed-word mutation:** if the first two fixed-word reads observe seven and nine, their respective call arguments must reflect seven and nine. Later fixed and displaced reads remain independent.

9. **Status extraction:** an unsigned result of 0xFFFFFFFF produces 0x3FFF in Shared E after right shift by eighteen.

10. **Loop:** if all operations complete, the first in-loop byte may contain extracted initial-result bits; later corresponding bytes are zero. A normal return contradicts the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Application-level intent and successful subsystem behavior.
- Complete calling convention, ambient-input requirements, and dependency identities.
- Shared B and Shared D declaration widths and shared-storage overlap.
- Endianness, alignment, address-space mappings, and low-address validity.
- Whether destinations are ordinary memory, device registers, or incomplete-recovery artifacts.
- Exact machine semantics of signed overflow and pointer conversions.
- Reachability effects of omitted or incompletely represented regions.
- Pointer lifetimes, ownership, aliasing, external interruption, and fault behavior.

## Evidence

This contract uses only the supplied static representation. Established observations include explicit widths, ordered direct stores, selector reads, separate shared-state sampling points, repeated fixed-address reads, represented result splitting, and the unconditional terminal loop.

Arithmetic deductions are conditional on the stated bit-vector interpretation. Initialization and configuration are inferred possibilities, not established purposes.

The supplied warnings report removed unreachable regions and overlapping shared symbols. They limit completeness and independence claims; they do not establish omitted behavior.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
