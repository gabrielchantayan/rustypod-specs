<!-- Trusted provenance: F-d3e1bc35c3f8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d3e1bc35c3f8

## Purpose

F-d3e1bc35c3f8 performs an ordered sequence of indirect calls, shared-state accesses, and byte, halfword, and word writes. The displayed path ends in an unconditional cycle of further calls and selector-driven byte writes, with no normal return.

The established contract concerns observable effects rather than a returned result. No application-level purpose is established. Initialization, device control, and encoded-operation processing are possible interpretations, not requirements.

Throughout this document:

- **Established static evidence** means behavior explicitly represented in the supplied material.
- **Inferred intent** means a possible interpretation, without contractual force.
- **documented_only** identifies behavior that remains unresolved.

Progress to each operation is conditional on preceding calls returning and preceding memory accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use appears. |
| Second | 32-bit uninterpreted value | No explicit use appears. |
| Third | Pointer addressing signed 16-bit elements | Used numerically in address transformations and as a direct halfword destination. |
| Fourth | 16-bit uninterpreted value | Written repeatedly to destinations derived from the third input. |

Let **P** denote the numerical third-input address and **V** the fourth input’s 16-bit pattern. These are contract labels, not additional inputs.

The third input is not used as a conventional bounded array. Multiplying P by 64 or 128 transforms its numerical address; it does not describe an element offset within an established allocation.

The first two inputs have no explicit dataflow in the representation. Their irrelevance to the complete machine interface is not established because the indirect-call conventions remain unresolved.

### Implicit inputs and shared storage

Execution additionally depends on incoming machine state:

- A control-related value used to construct the first call target.
- A 32-bit value shifted left by four for that call.
- A signed 16-bit value used in opening stores.
- Post-call machine values whose provenance is not fully represented.

The following neutral labels distinguish shared locations without assigning application semantics:

| Label | Established role |
|---|---|
| **Shared A** | Numerical base read three times during an early clearing sequence. |
| **Shared B** | Repeatedly assigned zero during the halfword-write portion. |
| **Shared C** | Assigned zero twice, with three later explicit observations distributed across the function. |
| **Shared D** | Address-like value read separately at three points in the byte-write portion. |
| **Shared E** | Receives an unsigned call result shifted right by 18. |

These labels do not imply disjoint storage. The supplied annotations report overlapping shared symbols, without establishing the complete overlap layout.

### Outputs, validity, and ownership

No return value or normal return is represented. Outputs are direct memory effects and dependency interactions.

Reaching the final cycle requires executable call targets and support for every preceding access. Validity of the third input alone is insufficient: execution also accesses low numerical addresses and destinations derived from call results and shared state.

No allocation, release, ownership transfer, capacity agreement, or lifetime guarantee is established. An address passed to an unresolved dependency must not be assumed borrowed, retained, modified, or released.

## Behavior

### Widths and arithmetic

Direct accesses use 8-bit bytes, 16-bit halfwords, and 32-bit words. Narrow stores retain the corresponding low bits. Some dependency results are represented as 64-bit quantities and separated into low and high 32-bit portions; this establishes paired-word dataflow, not a confirmed wide-return convention.

The numerical examples below use a **conditional low-32-bit interpretation**: address additions, multiplications, and left shifts retain their low 32 bits. Signed overflow, signed left shifts, and pointer conversions are not independently validated by the representation. Unsigned right shifts are logical.

Endianness, alignment requirements, address-boundary handling, and fault semantics are documented_only. Byte offsets are numerical byte offsets, including offsets 1, 4, 17, 20, and 28.

### Opening calls and halfword writes

Four indirect calls precede the first explicit store:

1. A call receives twice P and the implicit 32-bit input shifted left by four.
2. A call has no explicit arguments.
3. A call receives twice P in both explicit positions.
4. A call has no explicit arguments.

Let **H** denote the stored low 16 bits of the implicit signed halfword shifted left by five, subject to the arithmetic qualification above.

The opening halfword trace is:

| Order | Destination | Stored pattern |
|---|---|---|
| 1 | 2P | V |
| 2 | P | H |
| 3 | 128P | V |
| 4 | 64P | H |
| 5–10 | Three repetitions of 128P, then 64P | V, then low 16 bits of P shifted left by seven |
| 11–18 | Four repetitions of 128P, then 64P | Zero, then low 16 bits of P shifted left by seven |

All 18 accesses matter. Aliasing or memory-mapped storage can make repeated writes observable even where final ordinary-memory contents coincide. No null, range, or alias check precedes them.

### Shared-base clearing: three observations

The early clearing sequence does **not** use one shared-base snapshot for all six stores.

Its represented order is:

1. Read Shared A and retain that first value.
2. Read Shared A again and retain 32 times this second observation as a destination.
3. Read Shared A a third time and write a zero halfword at 64 times this third observation.
4. Write a zero halfword at the destination retained from the second observation.
5. Using the first observation, write zero halfwords at scales 1,048,576; 524,288; 1,048,576; and 524,288, in that order.
6. Assign zero to Shared B.

No calls intervene in this sequence. Nevertheless, the three reads are separate observations; stability is not an unconditional guarantee. The six destinations can be described using one base only under an explicit assumption that all three reads return the same value.

### Call-mediated halfword transformations

A long call sequence follows. Its operands include zeros, duplicated results, shifted results, and low/high word portions. Shared B is assigned zero repeatedly at separate points; intervening dependency effects must not be discarded.

Several halfword-write groups derive a numerical base by shifting a result left by 16. Their access forms include:

- Twice the derived base.
- The derived base itself.
- The derived base plus its unsigned bits 14 through 23.
- 256 times the derived base.
- That scaled address plus a subsequent call result.

The extracted augmentation ranges from 0 through 1,023. It is an integer contribution to the address, not an index obtained through another memory read.

For a result **R**, let **Q** be R shifted left by 16 under low-32-bit arithmetic. Q has a zero low halfword. Consequently, stores taking the low halfword of Q shifted left by two, eight, or ten carry zero.

This does **not** make 256Q necessarily zero. Its low-32-bit value is determined by R’s low eight bits, positioned in bits 24 through 31. For R equal to 1, Q is 0x00010000 and 256Q is 0x01000000. Zero stored data and a zero destination are distinct properties.

Calls separate many of these write groups. Result-derived destinations and retained store values therefore must not be conflated with freshly observed shared state. One extracted-and-shifted halfword value in this portion can also retain a nonzero high bit; not every halfword in these groups is unconditionally zero.

### Explicit zero-address and post-call-address groups

A later segment uses working quantities explicitly reduced to zero. It performs twelve separate zero halfword writes to numerical address zero, without intervening calls between those twelve stores. Their completion requires an environment that supports those accesses.

A subsequent call chain supplies another numerical address. Two zero halfword stores follow: first at twice that address, then at the address itself.

Four further groups use addresses obtained through incompletely described post-call machine state:

- Each of the first three groups performs four zero halfword stores, alternating between twice its address and the address itself.
- The fourth performs two such stores, in that order.

Immediately after the fourth group, Shared C receives its **first zero assignment**. The displayed expression supplying that assignment evaluates to zero. Subsequent calls and memory activity occur before Shared C is first read.

### Byte selection and word-slot activity

A recurring byte-write operation reads an unsigned byte from a computed selector location and writes at numerical address **17 plus that byte**. Its destination therefore lies from 17 through 272. The selector is not a pointer-sized load.

Selector-location calculations include scales 2, 4, 16, 32, 64, 128, 1,024, 2,048, and 8,388,608, often followed by offset one. Stored byte data includes:

- Zero.
- Low bytes of shifted results.
- Low bytes of loaded words.
- Low bytes after unsigned right shifts by 22.
- Direct constants eight and five.

Selector reads remain separate observations even when their address expressions repeat. Calls between a data write and a later clearing write can change the selector or its destination.

Word stores commonly use offset 20 from scaled bases. Established scales include 4, 8, 16, 512, and 4,096. Data includes selectors, zero, scaled addresses, shifted retained values, and loaded words. These patterns do not establish object types or ownership.

Other direct accesses include paired byte stores at base-plus-17 and base-plus-one, a byte store at a result-derived address plus 28, and word reads at bases and base-plus-four. Addresses passed twelve bytes beyond a word-oriented base do not establish a structure boundary.

When a single represented assignment needs both a selector read and a separate word read, their mutual evaluation order is not independently established. Both supply the ensuing write; this contract does not invent a finer read order.

### Shared C, Shared D, and address 68: ordered observations

The following chronology preserves the meaningful shared-state and fixed-address accesses. Calls and other accesses occur between the listed events unless a tighter relationship is stated.

| Event | Established observation or effect |
|---|---|
| 1 | Shared C receives its first zero assignment after the fourth post-call-address halfword group. |
| 2 | Much later, during the byte-selected portion, Shared D is read. That observation supplies a direct zero byte write at the observed value plus 17 and later call operands. A later selector read uses twice this retained value plus one. |
| 3 | Later word and byte activity includes a word store using an extracted result. Shared C is then read for the first time. |
| 4 | That first Shared C observation is retained across multiple calls. Its left-shift-by-five value is subsequently stored as a word at a call-derived, four-times-scaled destination plus 20. No fresh Shared C read supplies that store. |
| 5 | Later, a byte at a retained base plus 17 receives eight. A separate word read at numerical address 68 supplies an argument to the following call. |
| 6 | After intervening calls, the byte at that retained base plus 17 receives five. A second, distinct word read at address 68 supplies an argument to the following call. |
| 7 | Substantial further call and memory activity follows, including selector-driven writes and word reads. Shared C then receives its second zero assignment. |
| 8 | Five calls follow that assignment. A zero word store occurs at a result-derived destination, then Shared C is read for the second time. |
| 9 | After another call group, Shared D is read for the second time. A byte at that observed address plus 17 receives the low byte of the retained second Shared C observation. That retained Shared C value also supplies shifted call operands. |
| 10 | Following further calls, Shared D is read for the third time. A byte at this newly observed address plus 17 receives the low byte of the retained second Shared C observation shifted right by 22. |
| 11 | After further calls, a word is read at 64 times the retained third Shared D observation. That loaded word is stored at four times its own value plus 20. |
| 12 | Shared C is read for the third time. Its value multiplied by 33,554,432 is retained as a destination base. |
| 13 | Calls intervene before the word loaded in event 11 is stored at that retained destination base plus 20. |
| 14 | Later, a third distinct word read at address 68 supplies a word store at eight times a call result plus 20. |
| 15 | After more calls, another word read uses address 68 plus an extracted unsigned quantity and supplies a further word store. |

Neither zero assignment to Shared C guarantees the values of its later observations. The second observation supplies byte data and call operands; the third supplies a scaled destination. Merging them changes the contract.

The two pre-assignment address-68 reads supply calls, whereas the later address-68 read supplies a store. They are not one cached observation. Likewise, the three Shared D reads must remain distinct.

### Publication and terminal cycle

Later, an unsigned 32-bit call result shifted right by 18 is assigned to Shared E. The published value is between 0 and 16,383. Shifting that retained reduced value right by 19 yields zero. Subsequent calls can change Shared E; retained arithmetic does not establish persistent shared contents.

Further call groups, low-address selector writes, and word updates precede the final cycle. The displayed selector offset is eventually zero.

Immediately before the cycle, an unsigned byte is read at numerical address one. A byte at that selector plus 17 receives the low byte of a call-derived value shifted left by two.

Each cycle then has this observable structure:

- Five indirect calls. The first receives a retained operand and the preceding selector shifted left by 18; the remaining four have no explicit arguments.
- A fresh unsigned-byte read at address one.
- A byte write at the new selector plus 17.
- Five further indirect calls. The first receives a result shifted left by two; the other four have no explicit arguments.
- Replacement of the retained operand for the next cycle.

The first cycle writes the low byte of the initially retained unsigned value shifted right by 22. The source retained for byte data is then explicitly set to zero, so every later cycle writes zero. The call operand continues to be updated independently.

There is no exit test, timeout, explicit wait, recovery branch, or return. Calls can nevertheless block, fault, or terminate execution.

## Side effects

The function is neither pure nor transactional. Its effects include ordered narrow and word accesses, repeated writes, shared-state updates, indirect-call effects, and indefinitely repeated selector-driven writes when the terminal cycle continues.

Accesses include numerical addresses zero, one, and 68. Arbitrary derived destinations may overlap inputs, shared storage, selectors, or earlier destinations. No non-aliasing guarantee is established.

There is no displayed rollback, release, or cleanup path. Earlier effects may remain visible if a later access fails or a dependency does not return. Atomicity, synchronization, reentrancy, interrupt safety, cache behavior, and volatile-access guarantees are documented_only.

## Dependencies

The supplied dependency map provides only F-d3e1bc35c3f8. No opaque IDs are available for the indirect callees. Their identities are therefore **documented_only unresolved**; this contract does not invent dependency IDs or API names.

Established characteristics:

- Calls use computed targets and zero through four explicit operands.
- Results influence later call operands, destinations, and stored data.
- Some results are represented as paired 32-bit words.
- Some accesses depend on post-call machine state outside a complete return declaration.
- No visible failure check guards subsequent result use.

No dependency is assumed to preserve shared state or memory, return normally, or allocate or release storage. Similar target-construction patterns do not establish equivalent callees.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Opening trace and aliasing

If calls return and destinations support halfword accesses, all 18 opening writes occur in the stated order. With V equal to 0xABCD, five writes carry 0xABCD; four later opening writes clear the 128P destination.

If destinations alias, acceptance follows the ordered trace, not independent final-value expectations.

### Three shared-base observations

If the first, second, and third Shared A reads yield 1, 2, and 3, respectively, the first two clearing destinations are 192 and 64. The remaining four are 1,048,576; 524,288; 1,048,576; and 524,288.

Using 64 and 32 for the first two destinations would incorrectly collapse the reads.

### Scaled result-derived address

Under low-32-bit arithmetic, R equal to 1 gives Q equal to 0x00010000 and 256Q equal to 0x01000000. A halfword derived from Q shifted left by eight is zero, but its destination is not thereby zero.

### Shared-state interference and retention

If Shared C’s first read observes 3, its later retained left-shift-by-five store carries 96 even if intervening calls change Shared C.

After the second zero assignment, suppose the second Shared C observation is 0x00400001 and the third is 2. The earlier observation supplies byte patterns 1 and 1 for its two data writes; the later observation supplies destination base 0x04000000. Neither may be substituted for the other.

### Separate fixed-address and selector reads

If successive word reads at address 68 observe different values, their respective calls or stores use those separate observations.

If a selector read yields 200, its selected destination is 217. A later read yielding 201 selects 218, even if the selector-location expression is unchanged.

### Zero-address accesses and non-returning cycle

If the explicit zero-derived segment completes, twelve separate zero halfword stores occur at address zero.

If execution reaches the terminal cycle and calls continue returning, each cycle rereads address one. The first cycle’s byte may be nonzero; later cycles write zero. No successful return is required or represented.

An unusable address establishes no recovery guarantee. Silently skipping the access, retrying it, or substituting a default destination would add behavior absent from the evidence.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended memory mapping.
- Complete entry and dependency calling conventions.
- Dependency identities and contracts.
- Interpretation of paired-word returns and extra post-call state.
- Exact widths of shared accesses not independently typed.
- Shared-storage overlap relationships.
- Alignment, endianness, faults, and access atomicity.
- Arithmetic semantics where signed shifts, overflow, or pointer conversions are insufficiently established.
- Dependency ownership, retention, release, and preservation behavior.
- Whether removed or omitted regions affect the complete original control-flow contract.

The displayed terminal cycle is unconditional once reached. Unconditional arrival is not established.

## Evidence

This contract rests solely on the supplied static representation: explicit access widths, ordered stores, separate shared reads, retained-value dataflow across calls, address scaling and extraction, distinct address-68 observations, unsigned range reductions, and terminal unconditional repetition.

Comments reporting removed unreachable regions and overlapping storage are interpretation limits, not independent runtime proof. Prior prose and reviewer feedback do not substitute for the represented operations.

No implementation inspection beyond the supplied material, dependency inspection, execution, tracing, or runtime testing has been performed. No snapshot hash or independently verified provenance is asserted.
