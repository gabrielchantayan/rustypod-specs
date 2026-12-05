<!-- Trusted provenance: F-a1fb3e5d9bb7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a1fb3e5d9bb7

## Purpose

F-a1fb3e5d9bb7 performs an ordered sequence of indirect calls, arithmetic-derived memory accesses, and global-state updates, then enters an unconditional repeating call-and-write sequence. The supplied representation declares no return value and contains no normal return path.

**Established static evidence:** explicit stores have widths of 8, 16, and 32 bits. Addresses and stored values depend on declared arguments, incoming execution context, global observations, ordinary memory reads, and dependency results.

**Inferred intent:** some sequences resemble initialization followed by repeated state updates. No device, protocol, object model, reset operation, or supervisory operation is established.

This contract preserves separate memory observations and their consumers. Identical storage locations do not imply identical observed values, particularly across unknown calls.

## Interface

### Declared arguments

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit quantity | No explicit use appears. |
| Second | 32-bit quantity | No explicit use appears. |
| Third | Pointer to a signed 16-bit quantity | Its numeric address supplies call arguments and scaled write destinations. |
| Fourth | 16-bit quantity | Supplies opening halfword stores. |

The third argument is not established to reference an array. Multiplying its numeric address by 64 or 128 is not an element offset within an established allocation. The opening block writes through that argument without explicitly reading its existing halfword contents.

Additional execution inputs include:

- An incoming 32-bit register quantity, shifted left by four.
- An incoming signed 16-bit register quantity, shifted left by five.
- Incoming link context used to derive the first call target.
- Global storage and fixed-address memory.
- Primary and secondary dependency results, including results represented as two 32-bit halves.

The declared arguments therefore do not form a complete ABI contract.

### Outputs, completion, and prerequisites

There is no declared returned value. Observable outputs are memory writes and dependency effects.

If execution reaches the terminal loop, every reached access succeeds, and every dependency returns, execution repeats indefinitely. No success status, failure status, cancellation check, or exit condition is visible.

Uninterrupted execution requires executable call targets and supported memory accesses at every reached destination, including zero and other low addresses. The function does not validate nullness, alignment, bounds, capacity, access permissions, or dependency results.

No allocation size, ownership transfer, retention permission, or release obligation is established.

## Behavior

### Widths and observation model

Addresses are represented through 32-bit arithmetic. Explicit narrowing retains the low 8, 16, or 32 bits. Unsigned 32-bit right shifts are logical. A represented 64-bit result has distinct low and high 32-bit components.

Address calculations below use a **conditional 32-bit target-word model**, including truncation after overflowing arithmetic. The representation alone does not establish actual processor overflow semantics; signed left shifts cannot safely be interpreted as portable language arithmetic.

Every described store remains an event, including zero stores and repeated stores to the same address. Aliasing is resolved by execution order, not by assuming distinct objects.

For clarity, global regions receive descriptive labels:

- **Early-address global:** explicitly consumed as a 32-bit quantity.
- **Repeated-clear region:** repeatedly assigned zero; exact storage width is unavailable.
- **State region:** initially assigned a zero-derived value, later read and cleared.
- **Global destination-base region:** read to obtain direct byte-store bases.
- **Shifted-result region:** receives an unsigned result shifted right by 18.

These labels do not assert disjoint storage. Global overlap is unresolved.

### Opening calls and halfword stores

Four indirect calls occur before the first explicit store. The first receives twice the third argument’s numeric address and the incoming 32-bit context quantity shifted left by four. The third receives twice the third-argument address in both visible positions. The second and fourth show no explicit arguments.

After these calls return, eighteen halfword stores occur without an intervening call:

1. The fourth argument is stored at twice the third-argument address.
2. The shifted incoming signed halfword is narrowed and stored at the third-argument address.
3. Four pairs target 128 times, then 64 times, the third-argument address. Each first destination receives the fourth argument. The first pair’s second destination receives the shifted context halfword; the other three receive the low 16 bits of the third-argument address shifted left by seven.
4. Four more pairs target those same scaled destinations. Each first destination receives zero; each second destination receives the address-derived halfword.

These destinations may coincide.

### Three early global observations and clearing

The early-address global is read **three distinct times before the first clearing store**:

| Observation order | Consumer |
|---|---|
| First | Four later stores using factors 1,048,576 and 524,288 |
| Second | Store using factor 32 |
| Third | Store using factor 64 |

The six halfword zero stores then occur in this order:

- Factor 64 applied to the third observation.
- Factor 32 applied to the second observation.
- Factor 1,048,576 applied to the first observation.
- Factor 524,288 applied to the first observation.
- The same two first-observation destinations again, in that order.

No call separates these reads, but their equality is not established. Asynchronous changes, unusual memory semantics, or aliases must not be excluded without environmental evidence.

The repeated-clear region is then cleared. Subsequent call groups include four-zero-argument and two-zero-argument calls, forwarding of returned values, and forwarding of a result both unchanged and shifted left by eight. More clears of the repeated-clear region separate groups.

Zero arguments do not imply zero results. A clear does not establish preservation across a dependency.

### Result-derived halfword accesses

Further call chains expose primary results, high 32-bit result components, and secondary outputs. Several destination bases are formed by shifting a high component left by 16.

The halfword-access patterns include destinations at:

- Twice a result-derived base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- 256 times the base.
- 256 times the base plus a separately returned displacement.

Calls separate several groups. Some stored halfwords are retained from an earlier group rather than reread.

Under the target-word model, a base formed by a 16-bit left shift has zero low 16 bits. Narrowing that base, or its further eight- or ten-bit left shift, therefore produces zero. This does not eliminate the stores.

Not every transformed halfword is necessarily zero. One displacement-store value masks such a base to 30 bits, shifts right by 20, then left by 15 before narrowing. Its halfword result can be zero or 32,768.

The phase ends with additional paired writes through derived bases, four alternating large-scale zero stores, and another clear of the repeated-clear region.

### Zero-address and returned-address clearing

A later call sequence uses quantities explicitly initialized to zero. No represented reassignment changes the quantities forming the following twelve destinations. Consequently, under the stated model, the next twelve halfword stores all write zero at address zero.

Calls preceding this block do not justify inventing hidden nonzero assignments. Whether these constants accurately describe original execution remains a representation-fidelity uncertainty.

After another global clear:

- Dependencies produce an address used for zero halfword stores at twice that address and at the address itself.
- Four further dependency groups expose secondary-result addresses.
- The first three groups each perform two pairs of zero halfword stores, ordered doubled address then address.
- The fourth performs one such pair.

The state region is then assigned a value derived from an explicitly zero quantity, hence zero in the visible model.

### Selector-driven middle sequence

The extensive middle sequence alternates dependency chains with byte and word accesses.

A recurring selector operation reads an unsigned byte and uses its numeric value as an absolute destination base. The ensuing byte store targets that base plus 17. Such destinations range from 17 through 272 inclusive.

Selector source addresses include scaled results plus one, previously selected byte values scaled by two or four plus one, and more heavily scaled arithmetic bases. The byte is not established to be a pointer, handle, validated index, or object identity.

Stored byte values include zero, low bytes of shifted results, low bytes of word reads, and narrowed unsigned right-shift results. Where a selector is explicitly reread after calls, the new observation controls the new destination.

Word accesses repeatedly use offset 20 beyond numeric bases scaled by 4, 8, 16, and larger factors. Their values include previous results, scaled quantities, zeros, and separately read words. These patterns do not establish a common structure type.

An earlier observation of the global destination-base region supplies a direct zero byte store at the observed base plus 17. Calls then intervene before a byte is read at twice that captured base plus one; this byte selects a subsequent zero-store destination. The captured global base and the later selector byte are different observations with different consumers.

### Captured state and later compound updates

Later groups combine word reads at offsets zero and four, dependency arguments 12 bytes beyond computed bases, word stores at offset 20, and byte writes at offsets one and 17.

A meaningful state-region chronology is:

1. A result-dependent word store occurs.
2. The state region is read.
3. Two dependencies and a further five-call chain intervene.
4. The captured state value, shifted left by five, supplies a word store at four times the final chain result plus 20.

That stored value comes from the captured observation, not a fresh global read. The state region’s earlier zero assignment does not establish that this later observation is zero.

Other compound updates retain words read from computed bases across calls. Some direct byte writes occur as ordered offset-17 and offset-one pairs. No common object layout or dependency preservation rule is established.

### Fixed-address-68 observations

The fixed-address accesses have distinct roles and ordering.

First, a word is read from a computed base and shifted left by ten. A direct byte store writes **8** at that base plus 17. The next dependency receives the shifted word in its first and third positions and a **fresh 32-bit observation at address 68** in its second position.

Four additional calls follow that dependency, with the last yielding another result. A direct byte store then writes **5** at the same captured base plus 17. The next dependency receives that new result shifted left by two and a **second fresh 32-bit observation at address 68**.

Thus, the two call-argument observations straddle calls and the transition from byte value 8 to byte value 5. They cannot be replaced with one captured word.

Much later, a **third fresh 32-bit read at address 68** supplies a word store at eight times a newly returned unsigned quantity plus 20.

That unsigned quantity is separately reduced by retaining its low 30 bits and shifting right by 20. After a further five-call chain, a **separate word read at the reduced quantity plus 68** supplies a store at four times the new chain result plus 20.

The reduced offset lies between zero and 1,023. Even when it is zero, the derived-address read remains a separate, later observation rather than reuse of the third fixed-address read.

### Later state clear and global-base rereads

After another compound selector sequence, the state region is explicitly cleared again. The following events remain distinct:

1. A five-call chain completes.
2. Zero is stored as a word at four times its result plus 20.
3. **Only then** is the state region reread.
4. Another five-call chain completes.
5. The global destination-base region is freshly read, and the captured state value’s low byte is stored at that observed base plus 17.
6. Further dependency groups and calls execute.
7. The global destination-base region is read **again**, and the low byte of the same captured state value shifted right by 22 is stored at this newly observed base plus 17.

The second base observation may differ from the first. Neither byte write is established to contain zero merely because the state region was cleared before intervening calls and a word store.

The second base observation is retained across a further five-call chain. A word read at 64 times that captured base supplies both an address-bearing value and a word store at four times that value plus 20.

**After that word store**, the state region is independently reread. This observation, multiplied by 33,554,432, selects a destination base. A further five-call chain intervenes before the previously read address-bearing word is stored at that captured destination plus 20.

This last state read supplies an address, not the earlier low-byte value or five-bit-shifted word value. All three state observations have separate consumers.

### Final finite updates and terminal repetition

An unsigned dependency result shifted right by 18 is assigned to the shifted-result region. Its immediate assigned value is between zero and 16,383. A subsequent right shift by 19 of that same retained quantity is zero. Unknown calls may nevertheless change the global region itself.

Further operations include fresh selector reads at address one, zero byte writes, secondary-result-derived word destinations, and repeated word stores at scaled bases plus 20.

Immediately before the terminal loop:

- A result is shifted left by two and retained.
- An unsigned byte is read at address one.
- The shifted result’s low byte is written at the selected address plus 17.

Each terminal iteration then contains:

- A five-call chain whose first call receives the current shifted result and the previously observed selector shifted left by 18.
- A fresh selector-byte read at address one.
- A byte store at the newly selected address plus 17.
- A second five-call chain producing the next iteration’s result, shifted left by two.

The byte value in the first iteration is the low byte of the initially retained shifted result logically shifted right by 22. The controlling retained value is then set to zero, so subsequent iterations’ byte values are zero. Destinations may continue changing because the selector is freshly read.

There is no visible loop exit.

## Side effects

Direct side effects are global assignments and ordered byte, halfword, and word stores to arithmetic-derived destinations. Destinations may alias one another, global storage, selector sources, or memory modified by dependencies.

No allocation or release operation is explicitly identified. Address passing does not establish borrowing, ownership, retention, or release by a dependency.

No atomicity, synchronization, interrupt exclusion, memory barrier, reentrancy guarantee, or stable final state is visible.

If an access faults or a dependency blocks, terminates execution, or does not return, earlier effects may already have occurred. No rollback or error-recovery path is represented. Dependency-specific failures and additional effects remain unknown.

## Dependencies

F-a1fb3e5d9bb7 is the only supplied opaque function identity. No opaque IDs are supplied for its indirect dependencies; their identities remain **documented_only** rather than being invented or inferred from similar argument patterns.

The dependency surface includes:

- A target derived from incoming link context.
- Numerous targets derived from embedded numeric values.
- Calls showing zero through four explicit arguments.
- Primary 32-bit results.
- Paired 32-bit result components.
- Secondary outputs subsequently used as addresses or arithmetic inputs.

A call with no explicit arguments is not proof of a no-input ABI. For every unresolved dependency, global preservation, memory effects, ownership, error behavior, and termination are **documented_only**.

## Acceptance examples

These examples are conditional consequences of the static model, not runtime observations.

1. **Opening signed-halfword narrowing.** With incoming signed context −1, shifting left by five and narrowing produces halfword FFE0, or 65,504, under the target-word model.

2. **Opening aliasing.** If the third argument’s numeric address is zero and those accesses are supported, all eighteen opening destinations coincide. All stores still occur; the final halfword in that uninterrupted block is zero.

3. **Distinct early observations.** If the early-address global’s three observations are respectively 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

4. **Captured state survives as data.** If the state-region observation preceding the five-bit-shifted word update is 3, and later calls change the region to 9, that update still stores 96 under the stated arithmetic model.

5. **A clear does not establish a later observation.** If a dependency changes the state region to hexadecimal 123456AB after its later clear but before its explicit reread, the subsequent low-byte write contains AB, not zero.

6. **Separate global byte bases.** If the later low-byte and shifted-byte writes observe global bases 100 and 200, they target 117 and 217 respectively, even though their values derive from the same captured state observation.

7. **Fixed-address argument freshness.** If address 68 yields 7 for the call following byte value 8 and 11 for the call following byte value 5, those calls receive 7 and 11 respectively. Reusing 7 violates the observation order.

8. **Separate derived-address word.** If the later unsigned result is hexadecimal 00500000, its reduced offset is 5. The fixed-address store reads address 68; the later derived-address store reads address 73.

9. **Terminal transition.** If the initially retained shifted result is hexadecimal 00400000, the first loop byte is 1. Later loop bytes are zero, at destinations chosen by fresh selector reads.

10. **Nontermination.** If all reached accesses succeed and all terminal dependencies return, a normal function return contradicts the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Exact ABI, processor arithmetic, byte order, and alignment requirements.
- Accuracy of the apparent function boundary and represented call signatures.
- Exact widths, aliases, and overlap relationships of global regions not explicitly typed.
- Whether destinations are ordinary memory, mapped registers, protected storage, or invalid addresses.
- Valid incoming register and link-context values.
- Dependency identities and contracts.
- Meaning and fidelity of secondary outputs.
- Semantic significance of recurring offsets.
- Effects of regions reported as removed.
- Whether conspicuous zero-address accesses reflect actual target execution or representation artifacts.

Separate explicit observations are established in the representation; their equality and physical visibility are not. No safer substitute behavior is inferred.

## Evidence

This contract uses only the supplied static representation. Prior prose and review feedback are not treated as independent behavioral authority.

Static evidence establishes explicit access widths, ordered store blocks, three early global reads, captured and fresh global observations with distinct consumers, separate fixed-address-68 reads, result-component data flow, and the unconditional terminal loop.

Annotations concerning removed regions and overlapping global symbols limit completeness and layout confidence. They do not establish omitted behavior.

No implementation inspection beyond the supplied representation, dependency inspection, runtime execution, memory tracing, or tests has been performed. Acceptance examples are conditional static deductions.
