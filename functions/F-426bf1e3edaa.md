<!-- Trusted provenance: F-426bf1e3edaa; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-426bf1e3edaa

## Purpose

F-426bf1e3edaa is a state-mutating entry point that performs a long sequence of indirect calls and computed-address memory accesses, then enters an unconditional repetition with no represented return path.

An application-level purpose is not established. Initialization or device-state programming is **inferred intent**, not a contractual guarantee. Symbolic names and comments do not establish that any accessed location is a reset register, exception vector, allocator field, or hardware interface.

This contract distinguishes:

- **Established static evidence:** behavior explicitly represented by the supplied decompilation.
- **Inferred intent:** possible explanations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which the supplied material does not establish a reliable contract.

All behavioral obligations below are conditional on execution reaching the relevant operations and those operations completing normally.

## Interface

### Explicit inputs

| Input | Represented width and form | Established use |
|---|---|---|
| First input | 32-bit opaque value | No explicit body use is represented. |
| Second input | 32-bit opaque value | No explicit body use is represented. |
| Third input | Pointer to 16-bit storage, numerically manipulated through 32-bit quantities | Retained and used in address calculations, call arguments, and stored-value calculations. |
| Fourth input | 16-bit opaque value | Repeatedly stored during an input-derived write phase. |

The absence of explicit uses for the first two inputs does not establish that indirect dependencies cannot observe incoming argument state. Their effective relevance is **documented_only**.

The third input has no associated length, capacity, terminator, or established object layout. The routine does not represent a bounded traversal of 16-bit elements. Multiplying its numeric address is not equivalent to indexing within the pointed-to allocation.

### Implicit inputs

Execution additionally depends on:

- Incoming control-flow state used to calculate the first indirect call target.
- An incoming 8-bit value with no represented initialization within this routine.
- Indirect-call results, including 64-bit results subsequently separated into 32-bit halves.
- Additional call-result state whose interface is not fully described.
- Shared-memory contents, including separately represented reads of the same location.
- Executability of computed call targets and accessibility of computed data addresses.

### Outputs and completion

No explicit return value is declared or returned.

If execution reaches the final repetition and its dependencies and memory accesses continue to complete normally, the routine does not return. This does not guarantee that execution reaches that repetition: an earlier access may fault, or a dependency may fail, transfer control, or never return.

No success status, recoverable-error result, timeout, cancellation facility, or exception-handling contract is established.

### Preconditions

Uninterrupted execution requires every computed call target to be executable with the effective calling convention, every data access to be permitted at its represented width, and any additional call-result state to be meaningful.

The environment must also support the represented alignment and address calculations, including accesses to address zero and other low addresses. No visible validation establishes these conditions before use.

## Behavior

### Widths, arithmetic, and layout

The representation uses 8-bit, 16-bit, 32-bit, and 64-bit quantities.

An 8-bit store retains the low eight bits of its value; a 16-bit store retains the low sixteen bits. Split 64-bit results contribute distinct low and high 32-bit portions to subsequent calls and calculations.

Addresses are generally calculated through 32-bit quantities. Some calculations use unsigned arithmetic; others involve signed shifts, multiplication, or addition that may overflow or involve negative values. A universal modulo-\(2^{32}\) arithmetic guarantee is therefore not established. Low-bit deductions below are conditional on interpreting the relevant calculations as 32-bit machine-bit-pattern operations, or otherwise establishing their validity.

Byte order is unknown. Access widths establish transferred bit patterns, not the ordering of constituent bytes.

Recurring offsets do not establish object types. In particular:

- An unsigned-byte selector followed by a store at selector plus 17 is not a full-width pointer dereference.
- A 32-bit access at a computed base plus 20 does not establish a field declaration.
- Later reads at a computed base and base plus 4, and a call argument equal to base plus 12, do not establish allocation boundaries or ownership.

### Initial indirect activity

Before the input-derived 16-bit writes, the routine performs numerous indirect calls. A recurring pattern passes a 32-bit result shifted left by two to a later dependency. Other calls have no explicitly represented arguments; their complete effective inputs remain unknown.

Several early stores write the implicit incoming byte to an address calculated by shifting a call-produced value left by three. Related calls receive two equal arguments calculated by shifting that result left by fourteen. Another byte store uses a result shifted left by twenty-three, followed by a call with two explicit zero arguments.

These are distinct calls and writes. They are not established as a single initialization operation, and repeated effects must not be collapsed.

### Early shared read and conditional section

An early unsigned 32-bit call result controls the visible conditional section. The relevant ordering is:

1. Obtain the controlling call result.
2. Read and capture a shared 32-bit value.
3. Store the implicit incoming byte at the address obtained by shifting the controlling result left by three.
4. Evaluate whether the controlling result’s low thirty bits are all zero.
5. Execute the additional call sequence only when that condition holds.

Thus, the shared read precedes the branch-associated byte store, not merely the conditional section.

On the taken path, the first additional call has an explicit zero argument. After four further indirect calls, another call receives the previously captured shared value shifted left by two. This argument uses the capture made before the byte store; it is not obtained by rereading shared memory after the intervening calls.

Aliasing between the byte destination and the shared location is not excluded. Nor is preservation of shared memory by those dependencies established.

The predicate ignores the upper two bits. A nonzero full-width result can therefore take the conditional path. Both paths subsequently enter the longer common sequence, with call-target state determined by the represented path.

### Input-derived 16-bit write phase

Let **P** denote the third input’s numeric address and **V** the fourth input’s 16-bit value. These are contract notation.

Before this phase, calls receive arguments derived from twice P and sixty-four times P, followed by arguments derived from twice P. Further calls occur before the first store. The represented retained-address relationships then produce eighteen 16-bit stores with no intervening calls:

| Order | Destination | Stored value |
|---|---|---|
| 1 | \(2P\) | V |
| 2 | P | Low 16 bits of P shifted left by 15 |
| 3–4 | \(128P\), then \(64P\) | V, then the value used by store 2 |
| 5–10 | Three successive pairs at \(128P\), then \(64P\) | V, then low 16 bits of P shifted left by 7 |
| 11–18 | Four successive pairs at \(128P\), then \(64P\) | Zero, then low 16 bits of P shifted left by 7 |

No 16-bit input element is read from P in this phase. The address itself supplies both destinations and derived values.

All eighteen stores remain separate events, including equal-value writes. Arithmetic and aliasing may cause destinations to coincide; the memory may also have access-sensitive behavior.

### Three shared reads and subsequent clearing

Immediately after the input-derived stores, the representation contains **three separate 32-bit reads of the same shared location**. Their uses and ordering are distinct:

| Event order | Access or effect |
|---|---|
| 1 | First shared read: capture the value for the later large-scale destinations. |
| 2 | Second shared read: calculate and retain the destination scaled by 32. |
| 3 | Third shared read: calculate the first destination scaled by 64. |
| 4 | Write 16-bit zero to the destination derived from the third read, scaled by 64. |
| 5 | Write 16-bit zero to the retained destination derived from the second read, scaled by 32. |
| 6–9 | Using only the first captured value, write 16-bit zero at scales \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\), in that order. |
| 10 | Clear another shared scalar location. |

There are no represented intervening calls within this sequence. Nevertheless, the three reads must not be replaced by one capture. The memory class, read side effects, concurrency, and equivalence of their returned values are not established.

The repeated large-scale destinations use the first captured value even if a preceding store changes the shared location through aliasing. Conversely, the scaled-by-32 and initial scaled-by-64 destinations do not derive from that capture.

Additional indirect calls follow. The shared scalar cleared at the end of this sequence is explicitly cleared again at several later points. Its name does not establish its application meaning or, by itself, its exact storage width.

### Further 16-bit programming

The middle portion combines indirect calls, split 64-bit results, shifted arguments, shared-state clears, and several families of 16-bit writes:

- Stores at twice a computed numeric base.
- Stores at a base plus the quantity obtained by masking that base to its low 24 bits and logically shifting right by fourteen.
- Stores at 256 times a base, sometimes preceded by a store at that scaled destination plus a call-produced offset.
- Repeated stores at retained destinations, including alternating destinations.

Several bases are formed by shifting a 32-bit value left by sixteen. Under the machine-bit-pattern interpretation, these bases have sixteen zero low bits. Their direct low-16-bit truncations, and truncations after further left shifts, are therefore zero.

That deduction does not make every derived stored value zero. One calculation masks a retained 32-bit quantity to thirty bits, shifts right by twenty, then left by fifteen before 16-bit truncation. Depending on the retained bits, that value can be 0x8000.

Later arithmetic inputs are explicitly set to zero and used to form destinations. The resulting sequence contains twelve represented 16-bit zero stores to address zero on a literal arithmetic reading, followed by another shared-scalar clear. No null-address guard is represented.

Further zero-writing groups use an ordinary call result or additional call-result state as an address, with stores at that numeric address and twice that address. These groups do not establish the validity, ownership, or lifetime of their destinations.

### Byte-selected writes and 32-bit state

A long later phase repeatedly reads an unsigned byte from a computed address and writes a byte at the selector’s numeric value plus 17. Such destinations range from 17 through 272 inclusive.

Selectors come from several address families, including scaled call-produced values plus one and addresses derived from earlier selectors. They are often reread after calls. Each represented read is distinct; a previous selector cannot be reused merely because the address expression recurs.

Written bytes include:

- Low bytes of shifted call results.
- Low bytes of 32-bit memory reads.
- Zero.
- Low bytes after logical right shifts or masking.

The phase also performs 32-bit stores at computed addresses plus 20. Destinations include multiples of call-produced or retained values; stored values include zero, captured values, and scaled values. Some subsequent reads occur after these stores, so aliasing can affect later behavior.

Other established effects include:

- Ordered byte stores at base plus 17 and base plus 1 for computed bases.
- A byte store at a computed address plus 28.
- Writing 8, then later 5, to the same represented byte destination, with calls between them.
- Reads associated with address 0x44, including separate reads used as call arguments.
- Clearing a shared scalar, then rereading it after intervening calls and memory effects.
- Logically shifting an unsigned 32-bit call result right by eighteen and storing it into another shared scalar.

An earlier shared-state clear does not establish that a later read returns zero. Dependency effects and aliasing remain unresolved.

### Final unconditional repetition

Immediately before the repetition, a call-produced 32-bit value shifted left by two is retained. An unsigned byte is read at address 1, and the low byte of the shifted value is written at selector plus 17.

Each repetition then:

- Calls an indirect dependency with the current shifted value and the current selector shifted left by eighteen.
- Performs four more indirect calls.
- Rereads the unsigned byte at address 1.
- Writes at that newly read selector plus 17.
- Performs another call using a fresh result shifted left by two, followed by four additional calls.
- Retains the final result shifted left by two for the next repetition.

The first selected store inside the repetition writes the low eight bits of the initial retained value logically shifted right by twenty-two. The retained source for that particular store is set to zero before the next repetition. Subsequent stores at that point therefore write zero in the represented dataflow.

There is no represented exit condition or finite iteration limit.

## Side effects

Direct side effects include 8-bit, 16-bit, and 32-bit writes, shared-memory reads, shared-scalar updates, and indirect dependency calls. Earlier effects are not rolled back if a later operation fails.

The represented access and call order is material:

- The early shared capture precedes the branch-associated byte store.
- The three post-input shared reads remain distinct and ordered.
- Captured values remain distinct from later rereads.
- Repeated writes remain separate events.
- Calls between accesses cannot be treated as preserving shared memory.

No stronger atomicity, hardware memory-ordering, synchronization, or barrier guarantee is established. Purity, idempotence, transactional behavior, thread safety, and reentrancy are not established.

No explicit allocation or release operation is identified. Ownership transfer is **documented_only**. Dependencies may retain references, allocate, release, or modify memory; none of these behaviors may be assumed absent. The third input is not guaranteed to remain valid or unmodified.

## Dependencies

The supplied mapping establishes only F-426bf1e3edaa itself. Opaque function IDs for its indirect dependencies are **documented_only**; no additional identities are invented or equated.

The visible dependency interfaces include:

- Targets derived from incoming control-flow state.
- Targets calculated from retained code-related values and fixed displacements.
- Calls with differing explicit argument counts, including up to four arguments.
- 32-bit results, split 64-bit results, and additional result state used as integers or addresses.

For every unresolved dependency, calling convention, complete effective arguments, global preservation, ownership behavior, errors, and termination remain **documented_only**. Calls with no explicit arguments are not guaranteed to have no effective inputs.

## Acceptance examples

These are conditional static expectations, not executed tests. Arithmetic examples assume valid accesses and the stated 32-bit interpretation.

### Branch boundaries

Controlling results 0, 0x40000000, 0x80000000, and 0xC0000000 all take the additional call sequence. Result 1 skips it.

In every case, the shared 32-bit capture occurs before the associated byte store, and that store occurs before branch selection.

### Capture preserved across branch effects

Suppose the early shared read returns 3. The following byte store or an intervening dependency changes shared memory to 9.

If the conditional path is taken, the later argument derived from that capture is 12, not 36. No replacement read is represented.

### Three independently valued shared reads

Suppose the three post-input shared reads return 1, 2, and 3 respectively. The six following 16-bit zero-store destinations are, in order:

192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

Deriving all six destinations from the first read would not satisfy the represented behavior.

### Input-address truncation and repeated writes

If P is even, its left shift by fifteen has low sixteen bits equal to zero. If P is odd, those bits equal 0x8000. This does not establish alignment validity for odd P.

For V equal to 0x1234, the input-derived phase includes four writes of 0x1234 to \(128P\), followed by four zero writes there, interleaved with writes to \(64P\). A single final zero write is not equivalent.

### Selector rereading

A selector value of 7 selects address 24. If a later read returns 9 after intervening calls, its associated store selects address 26. Reusing 7 would change behavior.

### Infinite-tail transition

Suppose the initial retained shifted value is 0x00400004. The pre-repetition selected store writes 0x04; the first in-repetition selected store writes 0x01. Later stores at that in-repetition point write zero.

Each store uses its own represented selector read. If all operations continue normally, the routine does not return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and correspondence to actual executable control flow.
- Effective relevance of the first two explicit inputs.
- Dependency identities, complete interfaces, and additional result-state conventions.
- Memory classes, read side effects, and equality of separately read shared values.
- Exact widths of shared symbols where not independently established by access typing.
- Signed-overflow, address-wrap, byte-order, and alignment semantics.
- Aliasing among shared locations, computed destinations, and input-associated storage.
- Low-address mapping, hardware effects, ownership, synchronization, and error propagation.
- Behavior of regions omitted from the supplied representation.

Initialization or hardware-control interpretations remain inferred intent only.

## Evidence

Only the supplied decompiled implementation was inspected. No separate original source, executable verification, or runtime evidence was used. No runtime tests were performed.

The strongest static evidence is the represented access widths, truncations, split-result usage, explicit read and store ordering, low-thirty-bit predicate, repeated writes, shared-state rereads, and unconditional final repetition.

In particular, the representation places the early shared read before its associated byte store and separately represents all three shared reads following the input-derived writes. Neither ordering depends on assigning semantic authority to symbolic names or comments.

The acceptance examples are conditional consequences of that static representation, not observed execution outcomes.
