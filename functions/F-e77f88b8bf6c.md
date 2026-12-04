<!-- Trusted provenance: F-e77f88b8bf6c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e77f88b8bf6c

## Purpose

F-e77f88b8bf6c performs an ordered sequence of indirect calls, computed memory accesses, and shared-state updates, followed by an unconditional repeating call-and-byte-write sequence.

A business-level purpose is not established. Initialization or control-state preparation is **inferred intent**, not a behavioral requirement. The supplied representation does not establish an allocator, reset API, device protocol, or successful-returning operation.

This contract distinguishes **established static evidence**, **inferred intent**, and **documented_only unknowns**. Every described operation is conditional on execution reaching it, preceding calls returning, and preceding accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | Signed 32-bit integer | Determines the initial byte-store address and two equal arguments to the first indirect call. |
| Second argument | Opaque 32-bit value | No explicit use is represented. |
| Third argument | Pointer in a represented 32-bit address domain | Receives halfword stores; its numeric address also supplies scaled addresses and call arguments. |
| Fourth argument | Opaque 16-bit value | Supplies halfword values in the first concentrated write group. |

The third argument has no supplied length, capacity, termination rule, or object layout. Scaling its numeric address does not establish array indexing.

The second argument’s lack of explicit use does not prove that dependencies cannot observe its incoming machine state.

### Implicit inputs and storage labels

Additional inputs include an incoming byte-sized machine-state value, incoming control-link state, indirect-call results, incompletely described post-call machine-state outputs, and memory contents.

The following are stable **specification labels**, not implementation identifiers:

| Label | Meaning in this contract |
|---|---|
| **BranchWord** | Shared 32-bit value captured immediately before the masked branch’s preceding byte store. |
| **ScaleWord** | Shared address-scaling value read three times before the six-store clearing group. |
| **ClearState** | Shared location explicitly cleared at five represented points. |
| **ReloadWord** | Separate shared word cleared early, subsequently read, cleared again, and reloaded later. |
| **AddressState** | Repeatedly read address-like shared value used for destination selection and an indirect word load. |
| **ReducedWord** | Shared location assigned an unsigned call result shifted right by 18. |
| **Fixed68** | Word storage at numeric address 68. |

These labels distinguish represented access sites; they do not guarantee physically disjoint storage. Symbol overlap, aliasing with computed accesses, and full underlying storage layouts remain **documented_only**.

### Output, preconditions, and ownership

No explicit return value is represented. If execution reaches the terminal loop and all subsequent operations complete, there is no normal return.

No argument validation, bounds check, null rejection, or alignment repair is visible. Uninterrupted execution requires every reached address and call target to support the actual access or invocation.

No allocation, release, ownership transfer, reference counting, or retained-buffer policy is established. Unknown dependencies must not be assumed to preserve memory, preserve globals, or acquire or release ownership.

## Behavior

### Width and arithmetic rules

Direct accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Some call results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately.

Narrow stores retain the low destination-width bits. Signed and unsigned halfword descriptions do not change the stored 16-bit pattern.

Address calculations operate in the represented 32-bit domain. Unsigned masks and unsigned right shifts establish precise bit-field properties. Signed multiplication and signed left shifts can overflow or otherwise lack a defined interpretation in the supplied representation. Their exact target behavior is **documented_only**; this contract does not universally substitute mathematical integers or guaranteed modulo arithmetic.

Expressions involving those operations require a target arithmetic interpretation or inputs for which the operations are unambiguous. Endianness, alignment constraints, memory mappings, and device semantics are not established.

### Entry and call prefix

The first explicit effect is a byte store of the incoming implicit byte value to the address obtained by doubling the first argument. It occurs before any represented call.

The first indirect call receives two equal arguments, each obtained by shifting the first argument left by 12. Its target depends on incoming control-link state.

A long ordered call prefix follows. Recurrent argument relationships include a preceding result shifted left by two, two equal result-derived arguments shifted left by 14, and result-derived byte stores before subsequent calls. One later prefix byte destination uses a shift of 23 rather than three.

These calls are observable boundaries, not established delays or interchangeable helpers. Their memory effects, preservation properties, and termination behavior are unknown.

### Masked branch and unconditional shared read

After the controlling call returns, the function reads **BranchWord** and captures its 32-bit value. This read occurs on both paths, before the result-derived byte store and before condition evaluation.

The function then stores the implicit incoming byte at the address obtained by shifting the controlling unsigned result left by three. Only afterward does it test whether the result’s low 30 bits are zero.

The optional segment executes when those low 30 bits are zero, regardless of the upper two bits. It begins with a call receiving zero. After four further calls, another call receives the previously captured BranchWord value shifted left by two.

Consequently, the optional segment uses the pre-store, pre-branch capture—not a fresh read after its intervening calls. A potentially aliasing byte store does not retroactively change that captured value. No success, failure, or status meaning is established for the condition.

The paths rejoin an additional ordered call sequence.

### First concentrated halfword-write group

Let **P** be the numeric address of the third argument. After further calls, the function performs:

- A halfword store of the fourth argument at **2P**.
- A halfword store at **P**, containing the low 16 bits of **P shifted left by 15**.
- Eight ordered pairs of halfword stores, each first targeting **128P**, then **64P**.

For the eight pairs, the **128P** stores contain the fourth argument for the first four pairs and zero for the last four. The first **64P** store contains the low 16 bits of **P shifted left by 15**; the remaining seven contain the low 16 bits of **P shifted left by seven**.

Multiplicity and order are required even if destinations coincide or values repeat.

The following clearing group uses **three distinct reads of ScaleWord**, all before the six stores:

| ScaleWord observation | Associated destinations |
|---|---|
| Earliest read | Last four stores |
| Second read | Second store |
| Third read | First store |

Writing the observations as **S₁**, **S₂**, and **S₃** in read order, the six zero-valued halfword destinations are, in store order:

**64S₃**, **32S₂**, **1,048,576S₁**, **524,288S₁**, **1,048,576S₁**, **524,288S₁**.

No represented call separates these three reads. Their equality nevertheless is not established as an unconditional requirement: storage behavior, concurrent modification, or aliasing semantics are unknown. The group must not be described as one shared snapshot.

### ClearState and later halfword phases

**ClearState** receives five explicit zero assignments:

- Immediately after the six ScaleWord-derived stores.
- After the next four calls.
- After a further call sequence that forwards scalar results.
- After the extensive result-derived halfword groups and their final repeated clearing stores.
- After a subsequent group of twelve zero halfword stores at numeric address zero.

No explicit read of ClearState is shown. Intervening dependencies or aliased accesses may still observe or alter it.

The intervening halfword phases consume scalar results, high and low portions of 64-bit results, and captured values across calls. Several groups form an address by shifting a result-derived 32-bit value left by 16. Destinations include twice that address, the address itself, and the address plus its masked low-24-bit field shifted right by 14. Other stores target 256 times the address or that scaled address plus a call-produced offset.

Values include zero, truncated shifted addresses, retained halfwords, and a halfword derived from a masked field. Under a 32-bit bit-vector interpretation, an address formed by a left shift of 16 has zero low 16 bits; several visually complex halfword values therefore reduce to zero.

A later group has twelve explicitly zero halfword stores at numeric address zero, with no calls between those stores. This is conditional on reaching the group and completing its accesses, not a claim that zero is mapped or writable.

Subsequent clearing groups use a returned address and additional post-call address-like outputs whose complete interfaces are unavailable. Repeated stores at an address and its double remain distinct effects.

### Byte-selected destinations and computed word fields

A long later region alternates calls with byte and word accesses.

A recurring destination calculation reads an unsigned byte, adds 17, and stores a byte at that numeric address. Such destinations lie between **17 and 272 inclusive**. This bound does not apply to direct base-plus-offset stores or destinations selected from AddressState.

Selector source addresses vary: scaled values plus one, doubled or quadrupled values plus one, large result-derived scales, and address-like shared state all participate.

Stored bytes include zero, low bytes of shifted results, low bytes of loaded words, and bytes obtained by shifting retained unsigned values right by 22. Calls often separate a write from a later clearing write. If the selector source is reread, the later destination uses that new observation and need not equal the earlier destination.

Word stores frequently use a byte offset of 20 from scaled bases. Values include zero, captured integers, shifted results, and separately loaded words. Direct byte writes also use offsets of one, 17, and 28.

These relationships do not establish structure field names, allocation boundaries, array strides, or nonoverlap.

### ReloadWord: clearing does not determine later reads

Before the byte-directed region, **ReloadWord** is assigned zero. Much later, after numerous calls and computed accesses, it is read immediately after a computed word-field update. That captured value survives a further call sequence and supplies a word store as its value shifted left by five.

Still later, ReloadWord is explicitly cleared again. Four subsequent calls are followed by a zero word store at a call-derived scaled address plus 20. **Only after that store** is ReloadWord read again.

This second capture supplies:

- A low-byte store at a destination selected by a fresh AddressState read plus 17.
- Shifted call arguments, including a left shift by two and an unsigned right shift by six.
- A later byte store containing its unsigned right-by-22 result.

Those uses retain the capture across calls; they are not additional ReloadWord reads.

After that later byte store and another call sequence, the function loads a word through an AddressState-derived address and performs a computed word store. It then **reads ReloadWord again**, scales that fresh value by 33,554,432, and retains the resulting base across calls. A later word store uses that base plus 20 as its destination.

Neither explicit clearing justifies replacing any of these later reads with zero.

### AddressState: distinct observations and retained selections

Three meaningful reads of **AddressState** are represented:

1. During the earlier byte-directed region, after calls, its value selects a zero byte-store destination at **AddressState + 17**. The captured value is subsequently used in call arguments and in a separate byte load from twice that value plus one.
2. After the second ReloadWord capture and another call sequence, a fresh AddressState read selects a byte-store destination at **AddressState + 17**. The stored value is the low byte of that ReloadWord capture.
3. After further calls, AddressState is read again. This observation selects the destination for the ReloadWord capture’s right-by-22 byte store.

The third AddressState observation is retained across another call sequence and then multiplied by 64 to select a **32-bit memory load**. The loaded word supplies a computed word-store value and address relationship.

The first, second, and third observations are not interchangeable. In particular, the second and third byte stores may target different addresses. The later multiply-by-64 load uses the third captured observation, not an additional implied AddressState reload.

### Fixed68 and the separate offset-68 load

**Fixed68** has three distinct explicit reads:

- After a computed word load and a direct byte store of eight at a retained base plus 17, Fixed68 is read for the second argument of a three-argument call.
- Following intervening calls, the function stores five at that same retained base plus 17, then reads Fixed68 again for the second argument of another call.
- Much later, after additional calls and computed accesses, Fixed68 is read again and copied into a word destination at eight times a new unsigned call result plus 20.

The two argument reads may differ. The later copied value is not established to equal either earlier argument.

The function then derives a separate field from that latest call result: its low 30 bits shifted right by 20. After intervening calls, it loads a word from **that field plus 68** and copies it to another result-derived word destination at four times a call result plus 20.

This last load is a **computed-address load**, not an unconditional read of Fixed68. Its field ranges from zero through 1,023, so its numeric source address ranges from 68 through 1,091. It coincides with Fixed68 only when the field is zero; alignment and validity remain prerequisites.

### ReducedWord and terminal behavior

Near the end, an unsigned call result is shifted right by 18 and assigned to **ReducedWord**. The assigned value lies between zero and 16,383. Calls consume the retained reduced value; a later right shift of that retained value by 19 yields zero. That property does not imply a fresh ReducedWord read or preservation of its storage.

Before the terminal loop, the function captures a call result shifted left by two, reads an unsigned byte at numeric address one, and stores the low byte of the shifted result at the selector plus 17. A separate retained loop value is initialized from the shifted result.

Each iteration has two call subsequences separated by a fresh byte read at address one and a byte store:

- The first subsequence receives the current shifted result and the previously captured selector shifted left by 18.
- The intervening store uses the fresh selector plus 17 and the low byte of the retained loop value shifted right by 22.
- The second subsequence consumes another shifted result and produces the current shifted result for the next iteration.

At the end of the first iteration, the retained loop value becomes zero and remains zero. Thus the first loop-body store may be nonzero; every subsequent loop-body store writes zero. Destinations may continue changing because address one is reread.

No exit condition, timeout, completion state, or established polling interpretation is visible.

## Side effects

Established direct effects include byte, halfword, and word reads and writes; repeated shared-storage updates; ordered indirect calls; and unbounded calls and byte accesses after terminal-loop entry.

There is no visible rollback or transaction boundary. Earlier effects may remain if a later call does not return or an access faults.

Final memory contents alone are insufficient: repeated writes, potentially overlapping destinations, separately timed reads, and intervening calls are part of the represented trace.

No concurrency, reentrancy, interrupt-safety, synchronization, or access-atomicity guarantee is established.

## Dependencies

Only **F-e77f88b8bf6c** has a supplied opaque function ID. The indirect targets have no supplied opaque IDs and remain **unresolved dependencies, documented_only**. Assigning invented dependency IDs or semantic API names would assert unsupported identities.

Unknown dependency properties include calling conventions, complete argument and result interfaces, additional machine-state outputs, memory effects, shared-state preservation, ownership effects, error signaling, and nonreturning behavior.

An apparently argument-free call is not proven to have no inputs. A discarded result is not proof of no observable effect.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Entry ordering.** With valid arithmetic and memory, the initial byte store at twice the first argument precedes the first call and uses the implicit incoming byte.

2. **Unconditional branch capture.** Whether the optional segment runs or not, BranchWord is read after the controlling call and before the result-derived byte store. If that store aliases BranchWord, the optional segment still uses the earlier capture.

3. **Masked condition.** Results `0x00000000`, `0x40000000`, `0x80000000`, and `0xC0000000` select the optional segment; `0x00000001` does not.

4. **Three scaling observations.** If the three ScaleWord reads yield one, two, and three respectively, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. This requires valid halfword destinations and the stated arithmetic.

5. **Repeated writes.** The first concentrated group writes the fourth argument four times at 128P, then zero four times there, interleaved with eight writes at 64P. A final-state-only description is insufficient.

6. **Fresh fixed-word reads.** If Fixed68 yields 7, 9, and 11 at its three read sites, the two call arguments use 7 and 9, and the later word copy uses 11. No earlier capture substitutes for a later read.

7. **Computed offset 68.** A derived field of four selects numeric address 72, not Fixed68.

8. **Reload after clearing.** If dependencies change ReloadWord after a clear, later explicit reads use their then-current observations. Its shifted-by-five store and scaled destination need not derive from zero or from the same observation.

9. **Destination reselection.** Selector bytes of three and nine produce offset-17 destinations 20 and 26. Likewise, differing AddressState observations can redirect the later shared-derived byte stores.

10. **Reduced result and loop.** An unsigned result of `0xFFFFFFFF` assigns 16,383 to ReducedWord. If the terminal loop is reached, its second and subsequent loop-body stores write zero, and no normal return is represented.

## Uncertainties

The following remain **documented_only**:

- Business purpose and semantic success criteria.
- Completeness of the represented function boundary and omitted regions.
- Target behavior for overflowing signed arithmetic.
- Memory mappings, endianness, alignment, faults, and device effects.
- Shared-symbol widths beyond established value uses, overlap, and aliasing.
- Dependency identities, complete interfaces, preservation, and ownership effects.
- Origins of implicit incoming and additional post-call machine state.
- Real reachability and external concurrent modification.
- Error handling inside dependencies.

No explicit local error return, recovery path, validation failure, or exception handler is visible. This does not establish infallibility.

## Evidence

This contract is based on the supplied static representation, not on the prior draft or reviewer assertions. Comments and warnings are contextual data, not independently established execution facts.

Established evidence includes access widths, masks, unsigned shifts, direct read/write ordering, distinct shared-read sites, retained captures across calls, repeated stores, and the unconditional terminal loop. In particular, the representation distinguishes the three ScaleWord reads, the unconditional pre-branch BranchWord capture, the three Fixed68 reads, and the separate ReloadWord and AddressState observations.

Initialization-like meaning remains inferred. Unavailable execution and dependency semantics remain documented_only.

No tools, implementation access, runtime tests, or execution traces were used.
