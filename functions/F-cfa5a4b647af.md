<!-- Trusted provenance: F-cfa5a4b647af; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cfa5a4b647af

## Purpose

F-cfa5a4b647af performs an ordered sequence of computed calls, memory reads, narrow and word-sized stores, and global updates. If execution reaches the end of the represented straight-line portion, it enters an unconditional loop containing further calls and byte stores. No normal return path is represented.

The established behavior is numeric-address manipulation, not conventional processing of a caller-owned buffer. In particular, the third explicit input supplies an address whose numeric value is repeatedly multiplied to form separate destinations. Its pointed-to type does not establish an array, object boundary, or valid extent.

**Inferred intent:** the clearing operations and dispatch sequences could serve initialization or low-level control. No particular device, protocol, subsystem, or application purpose is established.

This contract describes the supplied static representation. Successful execution, valid addresses, stable globals, and ordinary memory semantics are not assumed.

## Interface

### Explicit inputs

| Input | Represented width | Established role |
|---|---:|---|
| First argument | 32 bits | No explicit use in the represented body. |
| Second argument | 32 bits | No explicit use in the represented body. |
| Third argument | Pointer used in 32-bit numeric expressions | Initial direct destination, source of scaled destinations, and source of call arguments. |
| Fourth argument | 16 bits | Value for several initial halfword stores. |

The third argument nominally points to a signed 16-bit element. The body does not establish a count, length, terminator, or contiguous input sequence.

Additional effective inputs are consumed from entry machine state:

- A 32-bit value shifted left by four for the first call.
- A signed 16-bit value shifted left by five for early halfword stores.
- A control-flow-related value used to compute the first call target.

Their origins and relationships to the explicit arguments are **documented_only**. The four explicit arguments therefore do not constitute a verified complete ABI.

### Outputs and completion

No value result is represented. Observable outputs include:

- Stores of 8, 16, and 32 bits.
- Assignments to global storage.
- Calls whose arguments depend on inputs, memory, and earlier call results.
- Repeated calls and byte stores in the terminal loop.

There is no represented success flag, finite completion condition, or graceful error result.

### Preconditions and ownership

Reaching any later operation requires all earlier calls and accesses to permit continued execution. Relevant addresses include numeric multiples of input addresses, dependency-derived addresses, address zero, address 1, address 68, and byte-selected low addresses.

The body provides no explicit checks for nullness, bounds, alignment, permissions, or executable-target validity.

No ownership transfer, allocation, release, object lifetime, or exclusive-access requirement is established. Unknown dependencies must not be assumed either to preserve memory or to own or release it.

## Behavior

### Widths and arithmetic

Addresses and most arithmetic operands are represented as 32-bit quantities. Narrow stores retain the destination-width portion of their values: eight bits for a byte, sixteen for a halfword, and thirty-two for a word.

Unsigned right shifts are logical. Represented 64-bit dependency results are sometimes split into low and high 32-bit portions, which are propagated independently. No pointer-and-length or other structured interpretation is established.

Numeric address multiplication is not element indexing. For example, multiplying the third argument’s numeric address by 128 does not designate its 128th pointed-to element.

A 32-bit bit-vector interpretation explains many truncations and zero results. However, the execution semantics of overflowing signed shifts and multiplications are not independently established. Conclusions requiring wraparound are conditional on that arithmetic model. Memory byte order is also unresolved.

### Entry dispatch and initial halfword stores

Four computed calls occur before the first explicit store. The first receives twice the numeric third argument and the additional entry word shifted left by four. The third again receives twice the numeric third argument, together with the previously computed doubled value. The second and fourth calls have no explicit arguments in the representation; this does not establish that their machine-level inputs are empty.

For the following trace, define these contract quantities:

- **P:** numeric value of the third argument.
- **D:** the fourth argument’s 16-bit value.
- **H:** the low sixteen bits of the entry signed halfword shifted left by five.
- **L:** the low sixteen bits of P shifted left by seven.

If the four calls return and execution continues, eighteen direct halfword stores occur without intervening calls:

| Store positions | Numeric destination | 16-bit value |
|---|---:|---:|
| 1 | 2 × P | D |
| 2 | P | H |
| 3 | 128 × P | D |
| 4 | 64 × P | H |
| 5–10 | Three ordered pairs: 128 × P, then 64 × P | D, then L |
| 11–18 | Four ordered pairs: 128 × P, then 64 × P | Zero, then L |

Repeated or aliased destinations do not collapse the represented stores into one event. No explicit read of the original halfword at P precedes its overwrite.

### Three-read global-seed clearing

Immediately after those eighteen stores, the same address-seed global is evaluated **three separate times**, in this order:

1. The first read is retained for four later large-scale destinations.
2. The second read determines a destination scaled by 32.
3. The third read determines a destination scaled by 64.

All three reads precede the first clearing store. No computed call intervenes between these reads or between the following six stores.

Let **G₁**, **G₂**, and **G₃** denote the values returned by those first, second, and third reads respectively. The subsequent halfword stores are:

| Order | Numeric destination | Value |
|---|---:|---:|
| 1 | 64 × G₃ | Zero |
| 2 | 32 × G₂ | Zero |
| 3 | 1,048,576 × G₁ | Zero |
| 4 | 524,288 × G₁ | Zero |
| 5 | 1,048,576 × G₁ | Zero |
| 6 | 524,288 × G₁ | Zero |

The read order and store order are different aspects of the contract: the third read supplies the first store, the second supplies the second, and the first supplies the remaining four.

There is no established guarantee that G₁, G₂, and G₃ are equal. Read-sensitive storage, external mutation, or other environmental behavior could distinguish them even without intervening calls. An equivalent single-snapshot description is valid only under additional conditions that make repeated reads stable and observationally interchangeable.

Once these values have been captured, an aliasing clearing store does not cause the represented function to refresh them. In particular, the four large-scale stores continue using G₁.

After the six stores, a separate global is assigned zero. Similar global clears occur at later boundaries. Neither the symbolic naming nor the assignments establish a hardware-reset operation; the full storage declarations are unavailable.

### Dispatch and dependency-derived halfword writes

Further ordered calls consume zeros, shifted 32-bit results, and independently propagated portions of 64-bit results. Some ordinary results are ignored, but the calls remain observable and may affect subsequent execution.

A major phase forms numeric addresses by shifting dependency-derived words left by sixteen. Recurring halfword destinations include:

- Twice such an address.
- The address itself.
- The address plus its low twenty-four bits logically shifted right by fourteen.
- 256 times the address.
- A returned offset added to 256 times the address.

Stores occur in ordered groups separated by calls. Values include zero, narrowed shifted addresses, retained halfwords from earlier groups, and a masked-and-shifted fragment.

Under 32-bit bit-vector arithmetic, an address formed by a left shift of sixteen has zero low sixteen bits. Narrowing that address, or further left shifts of it by eight or ten, therefore produces a zero halfword. This does not make all values in the phase zero: a separately masked fragment shifted left by fifteen can retain a bit and yield either zero or 32,768 after narrowing.

Later operations also write through a smaller address formed from the low twenty-four bits of an earlier address shifted right by eight. The phase includes repeated paired stores, additional large-scale clearing stores, and another global clear.

Computed zero values do not authorize removal, merging, or reordering of stores. Their effects depend on the actual memory environment.

### Explicit zero-address stores

A subsequent phase establishes zero-valued scalar state and passes zero-derived arguments through several call groups. The represented dataflow then produces twelve consecutive halfword stores of zero to numeric address zero, without intervening calls.

These are not guarded null-pointer operations. If address zero is inaccessible, the representation supplies no graceful recovery behavior. If mapped or device-backed, its effects depend on that mapping.

Further call groups provide destinations through ordinary or secondary result channels. Zero halfwords are written at those destinations and their numeric doubles; several pairs are repeated. The secondary-result ABI is unresolved.

### Word accesses and byte-selected writes

The middle and later portions interleave calls with word and byte operations. Established access forms include:

- Word stores at four times a result plus 20.
- Word stores at sixteen times a result plus 20.
- Additional word destinations using scale factors such as 8, 512, and 4,096, followed by a 20-byte displacement.
- Word reads at computed addresses with displacements including 4, 20, and 68.
- Byte reads at computed addresses plus 1.
- Byte stores at an unsigned-byte-selected address plus 17.
- Direct byte stores at computed addresses plus 1, 17, or 28.

A destination formed solely by zero-extending a byte and adding 17 lies between numeric addresses 17 and 272 inclusive. This range does not apply to destinations derived from a global whose complete width is unknown.

Numerous sequences write a low byte through a selector, execute calls, then read a selector again before writing zero or another fragment. A fresh selector read can choose a different destination. The contract does not establish that an apparent clearing store undoes an earlier write at the same address.

Some byte values come from low portions of words; others come from logical right shifts by twenty-two or from masked fragments shifted right by twenty. Narrowing still applies after those transformations.

Some address views read words at byte offsets 0 and 4 and pass a location at offset 12 to a dependency. These accesses do not establish a complete record layout, record length, allocation origin, or ownership transfer.

One later sequence reads a word through a captured address, shifts it left by ten, and writes byte value 8 at that captured address plus 17. After a group of calls, it writes byte value 5 at the same captured destination. Both intermediate values belong to the represented trace.

The fixed word at numeric address 68 is read on multiple occasions, including call-argument formation and a later word store. Those reads are not established to return the same value. Another later store reads from a fragment-derived address plus 68, which is not necessarily address 68.

### Later globals and terminal preparation

A word-like global is explicitly cleared and subsequently read after intervening calls. Its later value cannot be replaced with zero without an additional preservation guarantee. Captured values derived from that read remain distinct from subsequent fresh global reads.

A selector-like global is also read at multiple stages. Its values can determine direct byte destinations after adding 17 or contribute to scaled memory addresses. Complete width, aliasing, and semantic role remain **documented_only**.

Near the end, an unsigned 32-bit result is logically shifted right by eighteen and assigned to another global. The numeric assigned value is between zero and 16,383 inclusive. This is not a guaranteed final global state because later dependencies may change it.

Terminal preparation includes two separate fresh byte selections from numeric address 1, each followed by a zero byte store at the selected value plus 17, with calls between the selections.

### Unconditional terminal loop

Immediately before loop entry, another selector-address scalar is zero. The function consequently reads an unsigned byte at address 1 and writes the low byte of a dependency-derived word shifted left by two at the selected byte value plus 17.

Each represented loop iteration contains:

- A first ordered group of five calls.
- A fresh unsigned-byte read at address 1.
- A byte store at that fresh byte value plus 17.
- A second ordered group of five calls.

The byte value between the call groups is obtained by logically shifting a carried 32-bit word right by twenty-two and retaining eight bits.

On the first iteration, the carried word is the shifted word captured before loop entry. At the end of each iteration, the carried word becomes zero. Thus, from the second iteration onward, this explicit loop byte store writes zero if execution continues. Its destination remains freshly selected each iteration.

Other call arguments continue to change with dependency results and selector values. This is not an idle loop. No exit condition or finite bound on its effects is represented.

## Side effects

The function is non-transactional. Stores and calls precede later potentially failing operations. No rollback, cleanup path, or error translation is represented.

Distinct reads matter as well as distinct writes. In particular, the three address-seed reads cannot be collapsed merely because no call separates them. Likewise, repeated selectors, global reads, and fixed-address word reads require additional evidence before they can be treated as cached values.

Aliasing can connect narrow stores, global locations, selectors, and later word reads. The supplied warnings explicitly identify overlapping global symbols; separate labels do not prove separate storage.

No synchronization, atomicity, locking, memory barriers, or reentrancy guarantees are established. Nor is it established that every represented access corresponds to one indivisible hardware transaction.

Dependencies may introduce additional memory changes, allocation, release, traps, exceptions, nonlocal exits, or nontermination. Their contracts are unavailable.

## Dependencies

The supplied opaque-ID map identifies only **F-cfa5a4b647af**, the subject of this contract. It provides no distinct dependency IDs.

All visible calls use computed targets. Their identities and contracts remain **documented_only**; this contract does not invent stable opaque IDs or infer that repeated target-construction patterns necessarily identify one dependency.

The dependency surface includes:

- An initial target derived from entry control-flow state.
- Further computed call targets.
- Results represented as 32-bit quantities.
- Results represented as low and high 32-bit portions.
- Secondary result channels consumed as addresses or arithmetic inputs.

An empty explicit argument list does not verify an empty machine-level interface. An unused ordinary result does not imply a side-effect-free call.

Normal return and preservation of globals, captured-address contents, selectors, and ownership are not guaranteed.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes execution reaches the relevant phase.

1. **Initial trace.** If the four entry calls return and all destinations are supported, the first two halfword stores write D at 2 × P, then H at P. The remaining sixteen stores follow the initial table.

2. **Initial aliasing.** If P is zero and low-address stores are supported, all eighteen initial destinations coincide. Preserving only the final value does not preserve the represented write trace.

3. **Three different seed reads.** If the address-seed global returns 1, then 2, then 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. All three reads occur before the store at 192. Using 1 for every destination is incorrect.

4. **Stable-seed conditional equivalence.** If all three seed reads return 2, their effects are ordinary and interchangeable, and no environmental observer distinguishes them, the destinations numerically match a single-snapshot calculation: 128, 64, 2,097,152, 1,048,576, then the latter pair again. Numerical agreement alone does not establish read-trace equivalence.

5. **Narrowing.** For an entry signed halfword of 2, the early shifted halfword H is 64. A fourth argument of 65,535 remains that 16-bit pattern in D stores; those operations do not become word stores.

6. **Fresh selector.** If an initial selector read returns 3 and a later fresh read returns 9, the corresponding selected destinations are 20 and 26. Intervening dependencies need not preserve the first selector or destination.

7. **Global mutation.** If a dependency modifies a previously cleared global before its next explicit read, that read uses the then-observed value. The earlier clear is not proof of a later zero.

8. **Loop transition.** If the pre-loop carried word is 4,194,304 and the first loop selector is 7, the first loop byte store writes 1 at address 24. Subsequent loop byte stores write zero, with destinations determined by their own fresh reads.

9. **Invalid low address.** If address zero is inaccessible when the twelve-store phase is reached, no graceful error return is required by the static evidence. Earlier effects are not rolled back.

## Uncertainties

The following remain **documented_only**:

- Complete ABI, entry-state inputs, and secondary-result conventions.
- Computed dependency identities and normal-return behavior.
- Accuracy of recovered boundaries and omitted control flow.
- Overflow behavior for signed arithmetic and shifts.
- Memory byte order, alignment requirements, and fault handling.
- Ordinary-memory versus read-sensitive or device-backed semantics.
- Stability and physical access behavior of the three seed evaluations.
- Complete global widths, overlaps, and external mutation rules.
- Object extents, lifetimes, allocation provenance, and ownership.
- Application-level meaning of the clearing and dispatch activity.

These unknowns do not erase established read multiplicity, captured-value use, write ordering, or unconditional represented repetition.

## Evidence

The evidence is the supplied static representation and opaque-ID map, not the prior draft’s conclusions.

Established observations include four calls before the initial eighteen stores; three ordered evaluations of one address-seed global before six clearing stores; separate use of the first, second, and third observations; narrow and word stores; fresh selector reads; global updates; split result consumption; and terminal unconditional repetition.

Warnings report omitted unreachable blocks and overlapping global symbols. They limit confidence in a complete executable interpretation but do not supply missing behavior.

Initialization or low-level control purpose is inference only. Runtime memory semantics, dependency behavior, and ABI correctness remain unresolved.

No runtime tests, execution traces, external implementation inspection, or independent ABI verification have been performed.
