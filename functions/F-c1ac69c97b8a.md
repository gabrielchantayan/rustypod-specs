<!-- Trusted provenance: F-c1ac69c97b8a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c1ac69c97b8a

## Purpose

F-c1ac69c97b8a performs an ordered sequence of indirect calls, memory reads, and memory writes, then enters an unconditional repeating cycle with no visible normal exit.

Its established behavior is an execution trace rather than a bounded input-to-output transformation. Destinations depend on an incoming address, additional incoming execution state, shared storage, dependency results, and bytes read from memory. Explicit writes have widths of 8, 16, or 32 bits. Repeated accesses remain distinct events even when their addresses and values coincide.

**Inferred intent:** clearing and repeated call-and-write sequences may serve initialization followed by persistent servicing. No device, protocol, subsystem, or application purpose is established.

This contract describes the supplied static representation. It does not establish instruction-level behavior where arithmetic, calling conventions, or platform memory semantics remain unresolved.

## Interface

### Explicit arguments

| Position | Represented width and interpretation | Visible use |
|---|---|---|
| First | 32-bit unspecified value | Not directly consumed by an explicit expression. |
| Second | 32-bit unspecified value | Not directly consumed by an explicit expression. |
| Third | Address of a signed 16-bit quantity, repeatedly converted to a 32-bit numeric address | Supplies destinations and shifted call arguments. |
| Fourth | 16-bit unspecified pattern | Supplies repeated initial halfword writes. |

Let **P** denote the third argument’s 32-bit numeric address and **V** the fourth argument’s 16-bit pattern. These are documentation notation, not source identifiers.

The absence of explicit uses of the first two arguments does not establish that they are irrelevant to hidden dependency inputs or the execution environment.

P is not used merely as the base of a bounded array. Its numeric value is scaled to obtain other destinations. A valid two-byte object at P is insufficient to establish safe execution.

### Additional incoming state

The opening operations consume three values not initialized by the visible body:

- A 32-bit execution-state value used after a left shift of four bits.
- A signed 16-bit execution-state value used after a left shift of five bits and narrowing.
- A control-address value used to derive the first indirect-call target.

Consequently, the four explicit arguments do not completely determine execution.

### Result and termination

No explicit result value is represented.

If every dependency returns and every required memory operation completes, execution reaches an infinite terminal cycle. There is no visible completion notification, cancellation check, finite iteration count, or normal return.

A fault, nonreturning dependency, or external interruption can prevent later operations. No recovery behavior is established.

### Preconditions

For any claimed execution prefix:

- Each reached call target must support the actual calling convention and argument state.
- Each reached memory address must permit the represented access width.
- Address lifetimes, permissions, and alignment must support those accesses.
- Incoming and dependency-produced state must support the calculations that consume it.

No explicit validation enforces these conditions.

## Behavior

### Widths and arithmetic

The representation uses 32-bit address calculations and scalar values, 16-bit halfwords, unsigned 8-bit selectors, and dependency results sometimes represented as 64-bit quantities.

Narrow stores retain the low bits appropriate to their width. An unsigned byte selector contributes a numeric value between 0 and 255.

Some 64-bit results are separated into low and high 32-bit portions. Those portions can be forwarded independently or used in address calculations. This does not establish whether the underlying calling convention returns one 64-bit object or multiple register results.

Numeric formulas below describe represented calculations, not unrestricted mathematical addresses. Fixed-width truncation must be distinguished from unresolved signed-overflow and signed-left-shift semantics. Logical right shifts are established where operands are explicitly unsigned. No byte order is established.

### Opening calls and argument-derived writes

Four indirect calls precede the first explicit memory write:

1. F-unknown-001 receives twice P and the incoming 32-bit state shifted left by four.
2. An unresolved occurrence receives no explicit arguments.
3. An unresolved occurrence receives twice P in both explicit argument positions.
4. An unresolved occurrence receives no explicit arguments.

The first target depends on incoming control state. The other opening targets are derived from fixed control values. Their results are not explicitly tested.

Let **H** denote the incoming signed 16-bit state shifted left by five and narrowed to 16 bits. Let **J** denote P shifted left by seven and narrowed to 16 bits. Subject to the arithmetic qualifications above, the initial halfword-write order is:

| Write positions | Destination sequence | Value sequence |
|---|---|---|
| 1 | 2P | V |
| 2 | P | H |
| 3 | 128P | V |
| 4 | 64P | H |
| 5–10 | Three pairs, each at 128P then 64P | V then J |
| 11–18 | Four pairs, each at 128P then 64P | Zero then J |

These are numeric address products, not field offsets. Aliasing does not eliminate or reorder writes.

### Shared-value-derived clearing: three distinct reads

After those eighteen writes, one shared 32-bit location is evaluated **three times before the first clearing store**.

Denote the returned patterns, in read order, by **S₁**, **S₂**, and **S₃**:

- The first read captures S₁ for the final four clearing destinations.
- The second read captures S₂ for the destination scaled by 32.
- The third read supplies S₃ for the first clearing destination, scaled by 64.

There is no intervening explicit clearing write or dependency call between these three reads. Their equality is nevertheless not established: special-memory behavior and external mutation remain unresolved.

After all three reads, six zero-valued 16-bit stores occur:

| Store order | Numeric destination | Origin |
|---|---|---|
| 1 | 64S₃ | Third shared read |
| 2 | 32S₂ | Second shared read |
| 3 | 1,048,576S₁ | First shared read |
| 4 | 524,288S₁ | First shared read |
| 5 | 1,048,576S₁ | Retained first-read value |
| 6 | 524,288S₁ | Retained first-read value |

No fresh evaluation of this shared location supplies stores 3–6. Conversely, S₁ does not supply stores 1 or 2.

Replacing this sequence with one captured shared value requires an additional stability and read-side-effect assumption. Neither is supplied by the evidence. Even equal returned patterns do not independently justify removing read events.

A separate shared location, represented with overlapping symbols, is then assigned zero. Calls with zero arguments and calls forwarding earlier results follow. Further zero assignments to that same shared location are interspersed with these calls. Each assignment establishes its immediate written value, not persistence across unresolved dependencies.

### Dependency-derived halfword updates

The next region obtains dependency results, separates some into 32-bit portions, and constructs addresses from shifted portions.

A recurring address **A** is a dependency-derived 32-bit quantity shifted left by sixteen. Destination patterns include:

- 2A and A.
- A plus the unsigned displacement obtained by retaining A’s low 24 bits and shifting right by fourteen.
- 256A.
- A dependency-produced displacement plus 256A.

These patterns do not establish contiguous storage or an array layout.

The first group writes, in order:

- Zero at 2A.
- Zero at the masked-displacement destination.
- The low 16 bits of A shifted left by two at 2A.
- The low 16 bits of A shifted left by eight at A.

A later group uses a newly derived A and writes zero at 2A, a retained halfword at the masked-displacement destination, zero again at 2A, and a newly narrowed shifted value at A.

Subsequent groups place narrow writes before displacement-producing call sequences. After those calls, a write targets displacement plus 256A, followed by a write at 256A. Moving those calls across the surrounding writes would change the established ordering.

Under a fixed-width bit-pattern interpretation, A has sixteen zero low bits. Several associated narrow values therefore become zero. This does not remove their write events, validate their destinations, or resolve signed-expression semantics.

This region ends with paired halfword updates at further derived addresses and two repeated pairs of zero halfword stores at larger scaled destinations.

### Explicit zero-address block and auxiliary results

A later sequence explicitly initializes the relevant retained scalars to zero. Its displayed call arguments consequently evaluate to zero.

The following block contains twelve zero-valued halfword stores whose destinations also evaluate to numeric address zero. Those scalar zeros are not replaced by ordinary dependency results in the represented value flow.

Thus, reaching this block requires halfword accesses to address zero. The evidence does not establish that address zero is writable.

After another shared-location clear:

- A dependency-produced address is cleared at twice that address, then at the address itself.
- Four later call groups supply destinations through auxiliary result state.
- Each of the first three auxiliary-result groups performs two pairs of zero halfword writes, with each pair targeting twice the supplied address and then the address.
- The fourth auxiliary-result group performs one such pair.

The auxiliary-result convention is unresolved. An assumed ordinary scalar return is insufficient to determine these destinations.

Another shared location is then explicitly assigned zero.

### Byte-selected writes

Many middle and later operations read an unsigned byte from a computed address and use that byte’s numeric value as the base of a different destination. The explicit byte write targets the selected value plus 17.

These selected destinations therefore lie between numeric addresses 17 and 272 inclusive. The destination is not generally the address from which the selector was read.

Written values include:

- Zero.
- Low bytes of dependency results shifted left by two or three.
- Low bytes of 32-bit memory reads.
- Low bytes of unsigned values shifted right by twenty-two.
- Retained intermediates narrowed to eight bits.

Selector addresses can depend on dependency results, retained selectors, shared state, or scaled bases. A later selector read remains fresh even if its address equals an earlier selector address.

Calls commonly separate two reads of the same selector location. A dependency may change that location, changing the next destination. No cached-selector equivalence is established.

### Word-offset storage and isolated layout facts

The function repeatedly writes 32-bit quantities at scaled numeric addresses plus 20. Scaling factors include 4, 8, 16, 512, and larger powers of two.

Values include zero, retained scalars, shifted dependency results, shared values, and values read from other addresses. Some reads occur after stores to potentially aliased addresses; equivalence therefore requires preserving the represented order, not merely matching eventual contents.

The representation also establishes isolated access relationships:

- Some derived bases supply 32-bit reads at displacements 0 and 4.
- A related address at displacement 12 is passed to dependencies.
- Direct byte writes occur at displacements 1 and 17 from retained or scaled bases.
- A byte write targets a scaled result plus 28.
- At one retained base, the byte at displacement 17 is set to 8, dependency calls intervene, and that same byte is set to 5.

The displacement-17 direct writes are distinct from byte-selected writes. Their bases are not necessarily restricted to 0–255.

These accesses do not establish a complete structure definition, allocation size, ownership model, or record type.

### Late shared-state and fixed-address operations

A shared location cleared earlier is later read, shifted, and used for storage. It is subsequently cleared again, followed by calls and another read. These later computations consume the then-observed shared values; preceding clears cannot be propagated through unknown calls.

A different shared value supplies direct byte-write addresses and a scaled 32-bit read. No processor-reset or hardware-control meaning is established.

Numeric address 68 supplies 32-bit values for later calls and stores. Another 32-bit read uses an extracted quantity plus 68. These are memory reads, not established constants or table entries.

Another shared location receives an unsigned dependency result shifted right by eighteen. Immediately after this assignment, the stored quantity is between 0 and 16,383 inclusive. A subsequent dependency may change the shared location; the bound does not establish enduring shared-state contents.

### Persistent terminal cycle

Before entry to the cycle, the retained scalar selecting the byte-read address is explicitly zero. The selector address therefore evaluates to numeric address 1.

An unsigned byte is read there, and one byte is written at the selector value plus 17. Its value is the low byte of a dependency result shifted left by two.

Each completed cycle iteration then contains:

- Five ordered indirect calls before the cycle’s selector read and byte write.
- A fresh unsigned-byte read at address 1.
- A byte write at the newly selected value plus 17.
- Five further ordered indirect calls.
- Retention of a new dependency result shifted left by two for subsequent call arguments.

The cycle’s byte-write value is the low byte of a retained unsigned quantity shifted right by twenty-two. On the first iteration, that retained quantity is the shifted result used immediately before the cycle. At the end of the iteration it is explicitly set to zero. Corresponding writes in subsequent iterations therefore carry zero.

The newly retained shifted result continues to affect later call arguments; it does not replace that zeroed write-value state. The branch back to the cycle is unconditional.

## Side effects

### Access order and aliasing

Explicit read order, write order, and intervening dependency boundaries are part of the contract. Distinct formulas need not identify distinct storage.

In particular:

- The three shared reads preceding the six-store clearing block are separate events.
- All three precede the first clearing store.
- The final four destinations retain the first read’s value despite the two later reads.
- Repeated stores remain distinct even when addresses coincide.
- Dependencies may change globals, selector bytes, or earlier outputs before subsequent reads.

The evidence does not establish volatility, atomic accesses, memory barriers, cache effects, bus transactions, or synchronization with concurrent agents. The represented access sequence is not a complete platform memory model.

### Ownership and lifetime

No explicit allocation, release, ownership transfer, or lifetime-management operation is identified.

An address passed to a dependency is not thereby established as borrowed, retained, consumed, or freed. Such dependency behavior remains unresolved. The function directly accesses incoming and dependency-derived addresses without visible bounds or lifetime checks.

### Errors and partial progress

No explicit error result, rollback, recovery branch, or exception translation appears. Dependency-produced addresses and values are used without success checks.

If execution stops, earlier writes and dependency effects may already have occurred. Transactional behavior and atomic completion are not established.

## Dependencies

Only F-c1ac69c97b8a has a resolved function identity in the supplied map.

**F-unknown-001** denotes the initial entry-state-derived target. **F-unknown-002[n]** denotes the nth remaining unresolved static call occurrence in encounter order. These opaque references identify occurrences, not distinct implementations. A terminal-cycle occurrence can execute repeatedly.

Established interactions include:

- Zero through four explicit arguments.
- Calls with no explicit arguments but unresolved hidden inputs.
- Forwarding earlier results and shifted results.
- Separating low and high 32-bit result portions.
- Consuming auxiliary result state.
- Passing computed addresses.
- Calls interleaved with explicit memory operations.

Dependency identities, preservation rules, mutation, ownership, failure behavior, and normal-return guarantees are **documented_only**. No dependency is assumed to preserve globals or to allocate, retain, or release memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening order.** If the opening calls return and the destinations support access, the first explicit write stores V at 2P, followed by H at P. Replacing the opening sequence with final clears is not equivalent.

2. **Three different shared observations.** Suppose the three clearing-block reads return 1, 2, and 3 respectively, arithmetic is representable, and all destinations are writable. The six zero halfword stores target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Using the first read for all destinations is incorrect.

3. **Read-before-store boundary.** If these shared reads have observable effects, all three occur before the first clearing store. Moving the second or third read after a clearing write changes the established trace.

4. **Equal values are not one read.** If all three shared reads return 2, the addresses can be described using that common numeric value. Eliminating two read events still requires an additional assumption that those reads have no relevant observable effects.

5. **Narrowing.** A 16-bit store receiving pattern 0x12345678 stores pattern 0x5678. No byte-order conclusion follows.

6. **Aliasing.** If several initial destination products coincide, the listed writes still occur in order. Final contents alone do not establish equivalence when access events are observable.

7. **Unsigned selection.** A selector of 0xF0 selects numeric destination 0x101, because 240 plus 17 is 257. Signed-byte interpretation is incorrect.

8. **Fresh observations after calls.** If a dependency changes a selector or previously cleared shared location before a later explicit read, that read consumes the new observation. Reusing a previous value is not accepted.

9. **Address-zero access.** If address zero is inaccessible when execution reaches the twelve-store block, no graceful failure is promised. Skipping that block is not established behavior.

10. **Terminal persistence.** If calls return and accesses remain valid, execution continues indefinitely. After the first completed iteration, the cycle’s right-shifted byte writes carry zero while their selectors continue to be reread.

## Uncertainties

The following remain **documented_only**:

- Complete calling conventions, hidden incoming state, and auxiliary-result semantics.
- Whether represented signed expressions match underlying instruction behavior.
- Signed overflow, address wraparound, alignment, and endianness.
- Shared-symbol overlap and widths not explicitly established by an access.
- Stability and read-side effects of shared storage, including the three clearing-block reads.
- Indirect dependency identities and contracts.
- Whether accessed addresses denote ordinary memory, special memory, executable storage, or invalid locations.
- Concurrent mutation, interrupts, reentrancy, and external termination.
- Intended application purpose.
- Whether omitted regions or representation limitations affect the apparent function boundary.

These unknowns do not justify inventing validation, retries, ownership guarantees, stable globals, or successful termination.

## Evidence

This contract rests solely on static inspection of the supplied representation. Prior prose and reviewer feedback are not independent behavioral authority.

The clearing-block read distinction is supported by three separate evaluations of the shared 32-bit location before any clearing store: one retained for the final four destinations, one used for the second destination, and one used for the first destination.

Other established evidence includes explicit argument widths, access widths, indirect-call boundaries, result splitting, auxiliary result consumption, repeated shared-state observations, and the unconditional terminal cycle. High-level purpose is identified as inference; unresolved platform and dependency behavior remains documented_only.

No dependency implementations, surrounding callers, platform specification, runtime tests, smoke runs, memory traces, or target executions were available or performed.
