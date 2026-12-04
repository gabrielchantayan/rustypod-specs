<!-- Trusted provenance: F-ebb5bd0408b8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ebb5bd0408b8

## Purpose

F-ebb5bd0408b8 performs an extended sequence of indirect dependency invocations and memory updates, followed by an unconditional repeating phase. Its established effects include byte, halfword, and word stores; byte and word loads; changes to shared storage; and calls whose results supply later arguments and addresses.

No application-level purpose is established. Initialization, device programming, and control-state manipulation are possible interpretations, but remain **inferred intent**, not required semantics. The evidence does not identify the accessed addresses as ordinary objects, mapped devices, or valid memory.

This contract distinguishes:

- **Established static evidence:** explicit operations, widths, data dependencies, and ordering in the supplied representation.
- **Conditional consequences:** conclusions requiring a stated arithmetic or memory-model assumption.
- **documented_only:** behavior not resolved by the available evidence.

No runtime tests have been performed.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit dataflow is visible. |
| Second | Opaque 32-bit value | No explicit dataflow is visible. |
| Third | Pointer to 16-bit storage | Its numeric address participates in call arguments and a concentrated halfword-store sequence. |
| Fourth | Opaque 16-bit value | Repeatedly stored during that sequence. |

The absence of explicit uses of the first two arguments does not prove that indirect dependencies cannot observe their incoming machine-state representations.

The third argument is not established as an array or buffer. Its numeric value is multiplied and shifted to form absolute addresses. No conventional buffer extent follows from the interface.

The fourth argument is a 16-bit pattern. Signedness and semantic interpretation are unspecified.

### Implicit inputs

Execution additionally depends on:

- Incoming control state used to construct the first indirect target.
- An incoming byte with no visible initialization.
- Ordinary dependency results represented as 32 or 64 bits.
- Additional dependency outputs outside the displayed ordinary result.
- Shared-storage reads.
- Direct byte and 32-bit word loads at computed or fixed addresses.

The visible halfword accesses are stores, not loads. Halfword contents are therefore not established direct inputs. Dependencies might read halfwords, but that is unresolved dependency behavior.

### Output, completion, and preconditions

No return value is represented. The terminal phase has no exit condition.

Reaching and continuing that phase requires executable indirect targets, returning dependencies, valid memory accesses, and a target environment supporting the represented integer-derived addresses. No checks establish these conditions. In particular, a non-null third argument is insufficient.

A fault, interruption, or nonreturning dependency can prevent later effects. No structured error result, rollback, or recovery path is visible.

## Behavior

### Ordering and descriptive notation

Descriptions below preserve explicit snapshots and store order. They do not establish a hardware-level ordering among separate operand loads within one expression.

The following labels identify shared-storage roles without asserting disjoint addresses or semantic meanings:

| Label | Role |
|---|---|
| Branch word | 32-bit value captured before the early conditional. |
| Address seed | 32-bit value read three times before a clearing sequence. |
| Repeated-clear location | Shared storage repeatedly assigned zero; its width is unresolved. |
| Shared state word | Separate represented 32-bit storage that is assigned, captured, cleared, and reread. |
| Shared address selector | Shared value used directly as an address component; its declared width is unresolved. |
| Derived-output location | Shared storage receiving a logically shifted dependency result; its width is unresolved. |

These are descriptive labels, not recovered object names. An overlap warning prevents assuming that distinct labels designate independent storage.

Calls are observable boundaries. No dependency is assumed pure, globally preserving, or unable to modify later-read memory. Repeated reads and stores must not be eliminated on an unsupported assumption that they are redundant.

### Initial invocation sequence and conditional expansion

The initial phase contains many indirect calls. Common dataflows pass a result shifted left by two bits into a later call. Several points store the incoming implicit byte at an address formed by shifting a result left by three bits. Another uses a 23-bit left shift.

Some calls receive two copies of a result shifted left by 14 bits. Another receives both an unscaled result and its fourfold-scaled form. None is established as an allocator, copier, or standard service.

A represented unsigned 32-bit result controls the early conditional. The preamble order is:

1. Capture the branch word.
2. Store the implicit byte at the result-derived address formed by a three-bit left shift.
3. Evaluate whether the result’s low 30 bits are zero.

The capture precedes the byte store even if that store aliases the branch word. Both operations occur on either branch.

When selected, the expansion invokes further dependencies and later passes the captured branch-word value shifted left by two bits. It uses the earlier snapshot, not a replacement read after the byte store or intervening calls.

Results 0, 0x40000000, 0x80000000, and 0xC0000000 select the expansion. A result with any of its low 30 bits set does not. Both paths continue into a common invocation sequence, although the indirect target used at the merge is path-dependent.

### Argument-derived halfword stores

Let **P** denote the numeric third-argument address, and **V** the fourth argument. This notation describes address arithmetic, not an object layout.

After preceding calls, the following halfword-store groups occur without intervening calls:

| Group | Ordered stores |
|---|---|
| Initial pair | V at 2P; then the low 16 bits of P shifted left by 15 at P. |
| Next pair | V at 128P; then the same truncated value at 64P. |
| Next three pairs | V at 128P; then the low 16 bits of P shifted left by seven at 64P. |
| Final four pairs | Zero at 128P; then the seven-bit-shifted, truncated value at 64P. |

Thus, 128P receives four stores of V followed by four zero stores. Each is interleaved with a store at 64P.

These are scaled absolute destinations, not offsets into a conventional array. If address calculations coincide, all stores still occur in the represented order.

### Three address-seed snapshots and clearing

The next clearing group uses **three explicit reads** of the address seed. Their roles and ordering are distinct:

- The first read is retained for the large-scaled destinations.
- The second read supplies the address scaled by 32.
- The third read supplies the address scaled by 64.

The halfword stores then occur in this order:

| Order | Destination | Value |
|---|---|---|
| 1 | 64 times the third snapshot | Zero |
| 2 | 32 times the second snapshot | Zero |
| 3 | 1,048,576 times the first snapshot | Zero |
| 4 | 524,288 times the first snapshot | Zero |
| 5 | 1,048,576 times the first snapshot | Zero |
| 6 | 524,288 times the first snapshot | Zero |

No call separates these reads and stores. Nevertheless, equality of the three observations is not established without a memory model. The first large-scaled store follows both smaller-scaled stores; it does not obtain a fresh seed value.

The repeated-clear location is then assigned zero. Further call groups contain additional assignments of zero to that location. These clears are distinct from the later shared-state-word clear described below.

### Dependency-derived halfword stores

Several dependencies produce represented 64-bit results. Their low and high 32-bit portions separately feed later calls. No floating-point, timestamp, or arithmetic-service interpretation is established.

An extended phase forms address values by shifting dependency-result portions left by 16 bits. Halfword destinations include:

- Twice such an address.
- The address plus its low 24 bits shifted right by 14.
- The address itself.
- The address multiplied by 256.
- That 256-fold-scaled address plus a dependency-produced displacement.

Values include explicit zero, retained halfword patterns, and truncated shifted quantities. Calls separate some groups. Matching formulas across groups do not imply unchanged memory.

Under a 32-bit bit-vector model, a left shift by 16 produces 16 low zero bits. Subsequent low-16-bit extraction after additional left shifts consequently yields zero in several places. This consequence does not identify the purpose of the stores.

A later group derives its operands from explicit zero values and represents twelve zero halfword stores at numeric address zero. Dependencies occur before that group, not between those twelve stores. Repeated stores remain part of the trace.

Other groups write zero through ordinary dependency-produced addresses and additional dependency outputs, often alternating between an address and twice that address. There are no visible validity or null checks.

### Shared-state-word lifecycle

The shared state word must not be conflated with the repeated-clear location. Its meaningful snapshots occur in this order:

1. **Initial assignment.** After a dependency-output halfword-store group, it receives a value calculated from an explicitly zero unsigned operand. The represented assigned value is zero.
2. **Capture after a word store.** Much later, a computed word destination receives a masked-and-scaled value. The shared state word is then read, before the following call group. After those calls, that retained snapshot shifted left by five supplies another word store.
3. **Later clear.** Following table-derived byte writes and calls, the shared state word is explicitly assigned zero.
4. **Reread after calls and a store.** A call group follows the clear. A computed word destination is then written with zero, and the shared state word is read. This snapshot supplies subsequent byte values and call arguments.
5. **Destination-forming read.** After further calls, a word load through an address derived from the shared address selector supplies a value. That value is stored at four times itself plus 20. Only afterward is the shared state word read again. This last snapshot multiplied by 33,554,432 forms a retained destination base. Calls intervene before the previously loaded value is written at that base plus 20.

The capture in item 2, reread in item 4, and destination-forming read in item 5 are separate observations. Neither the initial zero assignment nor the later clear establishes their values after intervening calls or potentially aliasing stores.

### Shared address-selector observations

There are three explicit observations of the shared address selector in the later phase:

- An observation supplies an address component for a zero byte store at the observed value plus 17, after a call group and before the next call.
- After the shared-state-word clear, reread, and further calls, a fresh selector observation directs a byte store of the low eight bits of that retained state snapshot.
- After another call group, a fresh selector observation directs a byte store of the state snapshot logically shifted right by 22 and truncated to eight bits.

The third observation is retained across subsequent calls. It later forms the address of a 32-bit load at 64 times that observed selector value.

These observations are not interchangeable. Their read width is **documented_only** because the shared declaration is not supplied. Unlike explicitly loaded unsigned selector bytes, they are not established to lie between 0 and 255.

### Byte-selected stores and word loads

A recurring pattern loads an unsigned byte, uses its value as a numeric address component, and writes a byte at that value plus 17. Such destinations lie between numeric addresses 17 and 272 inclusive. Validity is not established.

Selector-load addresses vary: they include scaled dependency results, retained bases, earlier selector values scaled by two or four, and table-derived values. Calls frequently separate a pattern write from a later selector reread and clear. A later clear can therefore select a different destination.

Many pattern bytes come from the low eight bits of a 32-bit load, commonly at a retained progression base plus four. Other patterns extract higher bits of retained word snapshots. These are actual word inputs, not halfword loads.

Further word-load patterns include:

- A computed word read at a scaled result plus 20, used in a call after a preceding word store.
- Mask-derived word reads, sometimes supplying byte patterns only after intervening calls.
- Reads through retained bases, scaled to form further destinations.
- Table-like loads at byte offsets zero and four, with base plus 12 passed to a dependency.

Where separate loads occur within one expression, their mutual operand-evaluation order is not established. Their values must nevertheless be obtained before the dependent store or call.

The full per-event address progression of the long interleaved byte/word phase is **documented_only** here. The recurring shapes do not authorize replacing the distinct reads with one snapshot or assuming a uniform object layout.

### Fixed-address word inputs

Numeric address 68 supplies three distinct represented 32-bit reads:

| Position | Use |
|---|---|
| After a retained-base byte store of 8 at offset 17 | Argument to the following call |
| After calls and a byte store of 5 at that same offset | Argument to the following call |
| Much later, after another dependency result | Value stored at eight times that result plus 20 |

The first two reads are separated by calls and stores. The third is not a retained copy of either.

After the third fixed-address read and store, a masked field from the dependency result forms another read address: 68 plus the low-30-bit field shifted right by 20. Following intervening calls, a fresh 32-bit load at that address supplies another computed word store. Even if the masked field is zero, this remains a separate read at address 68.

### Other state updates and terminal phase

Other explicit effects include paired byte stores at retained-base offsets 17 and one, in that order, and word stores at differently scaled bases plus 20.

A dependency’s unsigned result is logically shifted right by 18 and assigned to the derived-output location before calls consume the retained shifted value. A later similarly shifted result is used in calls without an established second assignment to that location.

Immediately before the terminal loop, an unsigned selector byte is read at numeric address one. The low eight bits of a fourfold-scaled dependency result are stored at the selected value plus 17.

Each iteration then:

- Invokes a call group.
- Rereads the selector byte at numeric address one.
- Writes at that freshly selected value plus 17.
- Invokes further dependencies and refreshes a scaled result for the next iteration’s calls.

The first in-loop byte is the initial retained scaled quantity logically shifted right by 22, truncated to eight bits. That retained write quantity is then set to zero. All later iterations write zero, while calls and selector rereads continue indefinitely if execution remains possible.

## Side effects

Explicit accesses comprise 8-bit stores and loads, 16-bit stores, and 32-bit stores and loads. Some shared assignments have unresolved destination widths.

Earlier effects are not rolled back if a later access faults or a dependency fails to return. Memory-mapped behavior, aliasing, or external mutation can make repeated operations independently observable.

No ownership transfer, allocation, release, or lifetime guarantee is established. Passed addresses are not proven borrowed, retained, owned, or released by dependencies.

Endianness, access atomicity, synchronization, reentrancy, interrupt behavior, and concurrency guarantees are **documented_only**.

## Dependencies

Only F-ebb5bd0408b8 has a supplied opaque function ID. No separate opaque IDs are available for its indirect targets; assigning identities would invent evidence.

Established dependency characteristics include zero-valued argument groups, shifted-result arguments, retained memory snapshots, split 64-bit result portions, and additional outputs used as addresses.

Target identities, complete interfaces, calling conventions, global preservation, memory retention, ownership effects, failure behavior, and termination are **documented_only**. Every call preceding a later effect must return for that effect to be reached.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Conditional preamble and aliasing.** Suppose the branch word initially contains 7, and the following implicit-byte store changes it through aliasing. The order is still: capture 7, perform the byte store, evaluate the low-30-bit condition. If selected, the expansion’s snapshot-derived argument uses 7 shifted left by two, not the changed memory value. Results 0, 0x40000000, 0x80000000, and 0xC0000000 select the expansion; 1 does not.

2. **Distinct address-seed reads.** If the first, second, and third seed observations are 2, 3, and 4, the zero halfword destinations, in order, are 256; 96; 2,097,152; 1,048,576; 2,097,152; and 1,048,576. This assumes defined arithmetic and valid accesses.

3. **Halfword truncation.** With P numerically one, the two argument-derived patterns are 0x8000 and 0x0080. This arithmetic example does not assert that the resulting accesses are aligned or valid.

4. **Repeated writes.** At 128P, four V stores followed by four zero stores are required, interleaved with the corresponding 64P stores. One final zero store is not an equivalent trace.

5. **State mutation after clearing.** If a dependency changes the shared state word after its clear, the later explicit reread observes the then-current value. Its snapshot remains distinct from the subsequent destination-forming read.

6. **Fresh selectors.** Explicit unsigned byte observations of 7 and 9 direct stores to addresses 24 and 26. A clear following calls must not be forced to reuse the earlier destination.

7. **Fixed-address rereads.** If the first two word observations at address 68 differ, their respective calls receive their respective observed values. Reusing the first value is not equivalent.

8. **Terminal behavior.** An initial retained quantity of 0x00C00000 gives a first in-loop pattern of 3. Later iterations write zero at freshly selected destinations and continue calling dependencies. No normal return follows.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended memory environment.
- Completeness of the represented interface and control flow.
- Indirect-target identities and full per-call contracts.
- Origins of implicit incoming state and additional outputs.
- Exact widths of incompletely typed shared storage.
- Full event-level dataflow of the extended interleaved access phase.
- Memory permissions, alignment, aliasing, and access-triggered semantics.
- Dependency ownership, retention, release, and global effects.
- Fault handling and external interruption.

Arithmetic mixes signed 32-bit operations, unsigned 32-bit operations, pointer conversions, and large shifts. Unsigned masks and logical right shifts support precise bit-field conclusions. Signed overflow and signed left shifts do not establish portable modulo behavior.

Consequently, modulo-2³² address arithmetic is a conditional target model, not an unconditional guarantee. Mathematical scaling descriptions do not establish pointer validity or target fault behavior.

## Evidence

This contract is based solely on the supplied static representation. No implementation inspection beyond that material, dependency inspection, runtime observation, or tests support it.

Established evidence includes explicit access widths, snapshot placement, the low-30-bit mask, ordered repeated stores, three address-seed reads, distinct shared-state-word observations, repeated address-selector observations, fixed-address word inputs, split-result dataflow, and the unconditional terminal loop.

Warnings about removed unreachable regions and overlapping shared symbols limit completeness and disjointness claims. They do not establish additional behavior. Semantic interpretations remain separate from the required observable operations.
