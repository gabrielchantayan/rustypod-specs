<!-- Trusted provenance: F-c3cfcc17656c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c3cfcc17656c

## Purpose

F-c3cfcc17656c performs an ordered sequence of indirect calls and address-derived memory accesses, followed by an unconditional terminal loop. The represented interface declares no return value, and the visible control flow contains no normal return.

No application-level purpose is established. Repeated zero writes and recurring offsets suggest initialization or control-state manipulation, but that is **inferred intent**, not a behavioral guarantee. The operation is not established as a reset routine, constructor, allocator, or device interface.

This contract describes the supplied static representation conditionally: each event occurs only if all preceding accesses and dependencies allow execution to reach it. Invalid memory, a nonreturning dependency, or external intervention can prevent the terminal loop from being reached.

## Interface

### Explicit inputs

| Input | Represented width | Established role |
|---|---|---|
| First argument, **N** | Signed 32-bit integer | Supplies the first byte-write address and two identical arguments to the first indirect call. |
| Second argument | 32-bit uninterpreted value | No explicit consumption is visible. |
| Third argument, **P** | Pointer to 16-bit storage, used through 32-bit integer conversions | Supplies numeric addresses, scaled destinations, truncated halfword data, and call arguments. |
| Fourth argument, **V** | 16 bits | Supplies early halfword-store data. |

P is not established as an ordinary array buffer. Its numeric address is multiplied and shifted; those transformations are not ordinary element indexing.

The declared arguments do not explain all inputs. Unresolved incoming machine state supplies the initial stored byte, a value shifted left by four for an early call, and the base for resolving the first indirect target. Later dependencies expose secondary machine results used as pointers or integers. Their ABI remains `documented_only`.

### Outputs and completion

There is no declared result, status code, output length, or error object. If the visible preliminary path completes, execution enters an endless call-and-store loop.

No ownership transfer is established. Pointer values passed to dependencies are not thereby known to be borrowed, retained, allocated, or released.

### Preconditions

Every reached destination must support its represented access width, and every reached indirect target must support execution under the actual calling convention. This includes zero, low absolute addresses, scaled pointer values, and addresses derived from dependency results or shared storage.

No bounds, capacity, alignment, executable-target, or null checks are visible. Non-null arguments alone are insufficient. Memory permissions, alignment requirements, valid lifetimes, and any special mapped-memory behavior are external prerequisites.

## Behavior

### Widths, notation, and observation boundaries

Explicit memory accesses use 8, 16, or 32 bits. Some call results are represented as 64-bit quantities consumed as separate lower and upper 32-bit halves; a scalar-return ABI is not established.

Address formulas below use a **conditional 32-bit bit-pattern interpretation**: multiplication, addition, and left shifts retain the low 32 bits; byte and halfword stores retain the low 8 and 16 bits respectively. Explicitly unsigned right shifts insert zero bits. This does not establish portable semantics for overflowing signed expressions or integer-to-pointer conversions.

The following opaque storage labels identify distinct symbolic access streams, not proven-disjoint allocations:

| Label | Role |
|---|---|
| **H** | Shared storage separately read three times before early scaled zero stores. These reads are represented as 32-bit values. |
| **A** | Shared symbol explicitly cleared five times. |
| **B** | Shared symbol initially assigned zero, later cached, cleared again, and reloaded twice. |
| **S** | Shared selector symbol read three times. |
| **D** | Shared symbol receiving a dependency-derived value near the terminal region. |

The exact underlying widths of symbolic assignments and S reads are not independently established. Their consumed values participate in 32-bit calculations. Storage overlap remains unresolved.

Distinct reads remain distinct observations, including adjacent reads without an intervening call. Cached values remain the previously observed values in the representation; this does not imply that their source storage remains unchanged.

### Entry and argument-derived halfword writes

The first visible event stores an unresolved incoming byte at address 2N. The first indirect call follows that store and receives N shifted left by 12 in both explicit argument positions.

A long preparation sequence follows. It repeatedly interleaves calls without explicit arguments, calls returning consumed 32-bit values, and calls receiving a preceding result shifted left by two. No visible error branch or validation separates them. A call without explicit arguments is not established to have no machine-level inputs.

Before the first halfword stores, further calls receive doubled P-derived values and the unresolved incoming value shifted left by four.

The early halfword stores then have this order:

- V at 2P.
- The low 16 bits of P shifted left by 15 at P.
- Eight alternating pairs, first at 128P and then at 64P.

| Pair | Data at 128P | Data at 64P |
|---|---|---|
| First | V | Low 16 bits of P shifted left by 15 |
| Next three | V | Low 16 bits of P shifted left by seven |
| Final four | Zero | Low 16 bits of P shifted left by seven |

These are separate writes, even if destinations alias or data repeats.

### Early shared reads and the five clears of A

After those pairs, H is read **three times in order**:

1. The first observation is retained for the later large-scale destinations.
2. The second observation determines a retained destination equal to 32 times that observation.
3. The third observation determines the destination of the next halfword store, equal to 64 times that observation.

The store order is zero at the third observation’s 64-times destination, then zero at the second observation’s retained 32-times destination. Four further zero halfword stores alternate between 1,048,576 and 524,288 times the **first** observation.

One common H value describes all six destinations only under an additional stability assumption. No such assumption is established.

A’s five explicit clears occur at these separate boundaries:

| Clear | Position in the visible sequence |
|---|---|
| First | Immediately after the six H-derived zero halfword stores. |
| Second | After the following calls with explicit zero arguments and intervening calls without explicit arguments. |
| Third | After a further call sequence forwarding zero, shifted results, and repeated results in several argument positions. |
| Fourth | After the long split-result and scaled-halfword region, including repeated zero stores at two destinations derived from an upper-bit extraction. |
| Fifth | After a later region containing twelve zero halfword stores at address zero under the conditional arithmetic model. |

Calls occur between these clears. None establishes a persistent zero value, and the five assignments must not be collapsed into one initialization event.

### Split results and later halfword effects

Between the third and fourth clears of A, call groups repeatedly split represented 64-bit results into halves and forward those halves or shifted derivatives.

Several halfword-writing groups use a base formed by shifting a 32-bit result left by 16. Recurring destinations include twice that base, the base itself, and the base plus its low 24 bits shifted right by 14. Other destinations are 256 times a base, sometimes plus a later dependency result.

Under the conditional arithmetic model, such a base has its low 16 bits clear. Halfword data obtained by shifting it farther left therefore truncates to zero. This simplifies data only: the stores still occur, and their destinations are not thereby validated. Other halfword data uses truncated dependency results or masked bit extractions and is not universally zero.

After the fourth clear, the representation establishes zero-valued address calculations and performs twelve separate zero halfword stores at address zero before the fifth clear. There is no local rejection of that destination.

After the fifth clear, another dependency-derived pointer receives zero at its doubled address and at its own address. Four later secondary-result pointers receive further zero halfword writes: the first three each receive two alternating doubled-address/own-address pairs; the fourth receives one pair. Allocation, capacity, and lifetime guarantees for these pointers are unknown.

### B’s initial assignment and the byte-directed region

Immediately after the last of those secondary-pointer writes, B is assigned zero. This is B’s **first explicit zero assignment**, distinct from every clear of A.

The following broad region interleaves indirect calls, word fields, and byte-directed stores. A recurring form loads an unsigned byte from a computed address and uses the loaded value plus 17 as an absolute destination. That destination lies between 17 and 272 inclusive; it is not offset 17 from the original load address.

Data includes zero, truncated shifted dependency results, low bytes of word loads, and bytes extracted by unsigned right shifts. Repeated selector-byte loads remain fresh observations across intervening calls.

Recurring access offsets include:

| Offset | Width | Visible uses |
|---|---|---|
| 1 | 8 bits | Selector loads and some direct stores. |
| 17 | 8 bits | Selector-derived and direct stores, including values 8 and 5. |
| 20 | 32 bits | Zero, shifted values, address-derived values, and copied word data. |
| 28 | 8 bits | A truncated address-derived value. |

These accesses do not establish a common record type. Bases undergo different transformations, and aliasing is unresolved.

During this region, the **first read of S** supplies a value used as the direct base for a zero byte store at S-value plus 17. The observed value is also consumed by later call arguments and address calculations; a subsequent selector-byte load from twice that retained value plus one is a separate memory observation, not another S read.

Later, after additional field and byte writes, B is read and **cached for the first time**. Multiple dependency calls intervene before that cached value, shifted left by five, is stored as a word at a dependency-derived destination of the form four times a result plus 20. Changes to B during those calls do not replace the cached observation.

### Fixed-low-address reads and the values 8 and 5

A later region retains a dependency-derived word pointer, **T**. The visible order around the first two fixed-address word reads is:

- Read the word at T and form its value shifted left by ten.
- Store byte 8 at T plus 17.
- Read the 32-bit word at absolute address 68 for a call receiving the shifted T-word value in its first and third positions.
- Perform four further dependency calls, the last yielding a consumed result.
- Store byte 5 at the same T-plus-17 location.
- Read the 32-bit word at absolute address 68 again for a call whose other explicit argument is that intervening result shifted left by two.

The two address-68 reads are separate observations. Dependencies between them may observe the temporary 8, change the word at address 68, or modify T’s storage. The later store of 5 is not evidence that 8 was unobservable.

Much later, after B’s second clear and subsequent reads described below, a **third** 32-bit read of absolute address 68 supplies data for a word store at eight times a fresh dependency result plus 20.

A further dependency-call group separates that operation from another word-copy operation. The latter reads a word from **68 plus a computed offset**, then stores it at four times another result plus 20. The retained offset is the earlier result masked to 30 bits and shifted right by 20, giving a range of 0–1023. The source address therefore ranges from 68 through 1091 under this interpretation. It can equal 68, but remains a separate access.

### B’s second clear, subsequent reloads, and remaining S reads

After additional byte-directed and field operations, B is explicitly cleared a **second** time. The following boundaries are significant:

1. Five dependency calls occur, followed by a zero word store at four times their consumed result plus 20.
2. B is freshly read and cached.
3. Another five-call group occurs.
4. The **second read of S** selects the direct byte-store destination at the observed S value plus 17. The stored byte is the low byte of the cached B observation.
5. Further calls consume derivatives of that cached B value, including a left shift by two and an unsigned right shift by six.
6. The **third read of S** supplies a fresh base. At that base plus 17, the function stores the low byte of the same cached B observation shifted right by 22.
7. After another call group, a word is read at 64 times the retained third S observation. If that word is W, W is stored at 4W plus 20.
8. B is read **again**. This latest observation determines a retained destination base equal to 33,554,432 times its value.
9. After intervening calls, W is stored at that retained base plus 20.

Neither B’s earlier clear nor its preceding cached read determines the final destination-base observation. Likewise, S’s three reads must not be merged. There is no fourth symbolic S read in the visible path.

The later fixed-address and computed-offset word-copy operations described above follow this sequence.

### Dependency-derived shared write and terminal behavior

After further selector-byte stores and calls, an unsigned 32-bit dependency result shifted right by 18 is assigned to D. The assigned value is consequently between 0 and 16,383 under the represented width.

That shared write precedes a call receiving the assigned value three times. Further calls and fresh byte reads from address 1 follow. A later, independently obtained result is also shifted right by 18 for calls, but is not visibly assigned to D.

Before the loop, additional word stores propagate selector values, zero, and scaled dependency results through offset-20 destinations.

Immediately before loop entry, a dependency result shifted left by two becomes the current call input. A byte is freshly read at address 1; its unsigned value plus 17 selects a store of that shifted result’s low byte.

Each iteration then contains:

- Five dependency calls, beginning with the current shifted input and the retained selector shifted left by 18.
- A fresh byte read at address 1 and a byte store at the new selector plus 17.
- Five more dependency calls, beginning with the first group’s consumed result shifted left by two.
- Replacement of the next call input by the second group’s final result shifted left by two.

The first loop store uses the low byte of the pre-loop shifted input unsigned-right-shifted by 22. A separate retained data value is then set to zero, so subsequent loop stores explicitly write zero.

The selector passed to an iteration’s opening call is retained from the preceding selector read; intervening calls may already have changed address 1. Every iteration nevertheless performs a fresh selector read before its explicit store. There is no exit condition.

## Side effects

The operation is non-transactional. An executed prefix can leave byte, halfword, word, and symbolic shared writes in effect without rollback.

Repeated writes, temporary values, cached observations, fresh reloads, and dependency boundaries are part of the observable contract. Final memory contents alone cannot represent them.

No local allocation or release is identifiable. Dependencies may nevertheless allocate, release, retain pointers, mutate globals, or fail to return. Synchronization, reentrancy, and thread safety are `documented_only`; no visible locking or recovery establishes them.

## Dependencies

**F-unknown-001** labels the unresolved indirect-call boundary. It is an opaque documentation identifier, not a claim that all occurrences target one function or that any call is recursive.

Its occurrences include calls with zero, shifted, pointer-derived, memory-derived, or no explicit arguments; consumed 32-bit results; represented split 64-bit results; and secondary machine results.

Every occurrence retains an unresolved target and ABI. No dependency is assumed to preserve shared storage, preserve supplied memory, return normally, or have any particular ownership policy.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Entry order.** With N equal to 3 and incoming byte 0xA5, the first store writes 0xA5 at address 6. Only afterward does the first call receive 0x3000 twice.

2. **Halfword truncation.** With P equal to 2 and V equal to 0x1234, the first two halfword stores write 0x1234 at 4 and zero at 2. The eight later pairs write V four times and zero four times at 256; at 128 they write zero once and 0x0100 seven times.

3. **Three H observations.** If H’s ordered reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one sampled H value for all destinations is incorrect.

4. **Cached versus fresh B.** If B’s first cached read yields 7 and dependencies subsequently change B to 9, the delayed word store uses 7 shifted left by five. After the second clear, any later reload uses its own observed value, not necessarily zero.

5. **Fixed-address boundaries.** If the first address-68 read yields 0x11111111 and dependencies change that word to 0x22222222, the second call consumes the latter observation. Byte 8 was stored before the first read; byte 5 was stored before the second.

6. **Independent computed read.** If the later computed offset is 3, the final word-copy source is address 71, not address 68. If the offset is zero, it is still a new read at 68.

7. **Unsigned selector and loop data.** A selector byte of 0xFE selects address 271. A pre-loop shifted input of 0x04000000 produces first-loop store data 0x10; later explicit loop stores write zero, with freshly selected destinations.

8. **Failure prefix.** If a reached destination cannot support its access, no error return or rollback is established. Earlier completed effects are not promised to be undone.

## Uncertainties

The following remain `documented_only`:

- Authenticity and completeness of the recovered interface and control-flow boundary.
- Origins of unresolved incoming state and secondary results.
- Exact dependency targets, ABI, errors, and memory effects.
- Architectural overflow, pointer conversion, alignment, and byte order.
- Underlying widths and overlap of symbolic shared storage.
- Aliasing among computed addresses, globals, and low-address storage.
- Ordinary-memory versus externally observable mapped-memory semantics.
- Ownership, retention, allocation, release, synchronization, and lifetime rules.
- Whether the terminal loop reflects intended execution.

Notices concerning removed regions and overlapping symbols limit confidence; they do not establish alternative behavior.

## Evidence

This contract is based solely on the supplied static representation. No tools, implementation access, independent instruction inspection, or runtime tests were used.

Established static evidence includes represented access widths, arithmetic transformations, ordered shared observations, cached-versus-fresh uses, separate address-68 reads, intervening stores of 8 and 5, indirect-call boundaries, and the unconditional terminal loop.

Higher-level initialization intent is inferred only. Architectural execution semantics and dependency contracts remain unverified.
