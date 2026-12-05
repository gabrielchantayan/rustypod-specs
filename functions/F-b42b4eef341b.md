<!-- Trusted provenance: F-b42b4eef341b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b42b4eef341b

## Purpose

F-b42b4eef341b performs ordered indirect calls and memory updates, then enters an unconditional repeating sequence. The supplied representation contains no normal return.

Its established outputs are call sequencing and state mutation: halfword stores, byte-selected byte stores, word-field updates, and shared-storage accesses. Repeated writes are significant even when they leave the same final contents.

**Inferred intent:** the broad shape resembles initialization followed by continuing processing. No hardware role or application-level meaning is established. Storage labels below are opaque specification references, not claims about reset, interrupt, or supervisor semantics.

This contract describes the supplied static representation. It does not establish that recovered types, function boundaries, or call signatures accurately describe executable behavior.

## Interface

### Explicit inputs

| Position | Represented input | Visible use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the body. |
| Second | 32-bit opaque value | No explicit use in the body. |
| Third | Pointer to a signed 16-bit quantity | Used as a numeric address, a direct halfword destination, and the basis of scaled destinations. |
| Fourth | 16-bit opaque value | Repeatedly stored during the initial halfword-update group. |

The initial quantity addressed by the third argument is not explicitly read. The first two arguments are not proven irrelevant to actual machine execution: indirect-call conventions and incoming register relationships remain unresolved.

Additional incoming machine state supplies:

- A control-related value used to construct the first indirect target.
- An integer supplied to that call after a four-bit left shift.
- A signed 16-bit quantity stored after a five-bit left shift.

Their origins and preservation rules are `documented_only`.

### Outputs and completion

There is no explicit return value or normal completion path. Observable outputs comprise dependency invocations, direct memory reads and writes, shared-state updates, and continuing execution of the final loop.

Every described later operation is conditional on all preceding calls and accesses completing. A dependency may block, fault, fail, or transfer control elsewhere; its implementation is unavailable.

### Preconditions

The environment must supply executable indirect targets and permit every reached access. An ordinary valid pointer for the third input is insufficient: its numeric value is also multiplied by 2, 64, and 128 to form destinations.

No explicit checks establish null safety, alignment, bounds, address accessibility, or dependency-target validity. Some later represented accesses target numeric address zero or other low addresses.

## Behavior

### Widths, addresses, and storage references

Byte, halfword, and word accesses mean 8, 16, and 32 bits respectively. Narrow stores retain the low bits of the represented value. Some dependency results are represented as 64-bit containers, with their low and high 32-bit halves consumed separately; this does not establish a native 64-bit return convention.

Address arithmetic is numeric byte-address arithmetic. Pointer element scaling is included explicitly where relevant. Unsigned right shifts insert zeros.

Signed shifts, overflowing arithmetic, and pointer/integer conversions lack an authoritative machine interpretation. Consequences requiring 32-bit modular arithmetic are conditional, not portable-language guarantees. Endianness is unknown.

The following opaque shared-storage labels distinguish material accesses:

| Label | Represented role |
|---|---|
| S-A | Shared integer read three times before the first shared-derived clearing group. |
| S-B | Shared storage assigned zero at several phase boundaries. |
| S-C | Shared 32-bit value assigned zero twice, then explicitly read for distinct retained and fresh calculations. |
| S-D | Shared address-valued scalar freshly read for separate byte writes; selected captures also feed later calculations. |
| S-E | Shared 32-bit value read for two separate dependency invocations and later for a word store. |
| S-F | Shared destination receiving an unsigned dependency result shifted right by eighteen. |

These labels do not assert independent objects or disjoint storage. Exact declaration widths for S-B and S-D are unresolved; S-D participates in represented 32-bit address calculations.

### Initial calls and halfword writes

Four indirect calls precede the first explicit store. Supplied arguments include twice the numeric third-input address and the incoming integer shifted left by four. The third call receives twice the third-input address in both represented argument positions.

Let **P** be that input address, **V** the fourth input’s 16-bit pattern, and **H** the incoming signed halfword.

The initial stores occur in this order:

1. V at twice P.
2. The low sixteen bits of H shifted left by five at P.
3. V at 128 times P.
4. The same shifted-H halfword at 64 times P.

Three further pairs store V at 128 times P and the low sixteen bits of P shifted left by seven at 64 times P. Four final pairs store zero at 128 times P and that same address-derived halfword at 64 times P.

There are no intervening calls within this group. Aliased destinations retain the stated ordering; repeated stores cannot be collapsed merely because final memory contents agree.

### Three-read shared clearing and state construction

The next region reads S-A **three times before performing its six clears**:

- The first read captures the base retained for all four large-scale clears.
- The second read determines the destination scaled by 32.
- The third read determines the destination scaled by 64.

The halfword zero stores then occur at:

1. 64 times the third-read value.
2. 32 times the second-read value.
3. 1,048,576 times the first-read value.
4. 524,288 times the first-read value.
5. The same first-read-derived destination as store 3.
6. The same first-read-derived destination as store 4.

There are no intervening dependency calls in this read-and-clear group. Nevertheless, the three reads are distinct operations. A single common base is equivalent only under an additional stable-storage assumption.

S-B is then assigned zero. More zero assignments occur after intervening call sequences and later clearing phases.

Subsequent dependencies consume zeros, earlier results, extracted 32-bit result halves, and shifted values. Shift counts include 16, 19, 25, and 28. Results feed both later calls and address calculations without visible error checks.

### Intermediate halfword updates

Call chains alternate with halfword stores at dependency-derived addresses. A recurring base is a dependency-derived quantity shifted left by sixteen. Destinations include twice that base, the base plus its low twenty-four bits shifted right by fourteen, 256 times the base, and a dependency result added to the last destination.

Stored values include zeros, truncated shifted addresses, and halfwords captured in preceding phases. A retained halfword remains distinct from a fresh read of memory after a call.

Under 32-bit modular semantics, a value formed by a sixteen-bit left shift has sixteen zero low bits. Shifting it left by another eight bits and narrowing to a halfword therefore produces zero. This arithmetic consequence does not remove the associated store.

A subsequent subphase explicitly establishes zero arithmetic inputs. Its literal represented path performs repeated halfword accesses at numeric address zero; no guard is visible.

Another chain supplies an address cleared first at twice the address and then at the address itself. Four following groups use additional represented machine-register outputs as addresses. Each of the first three groups performs two repetitions of the doubled-address/original-address clear pair; the fourth performs one pair. Those outputs are not ordinary explicit returns in the represented signatures. Their ABI meaning and accessibility remain `documented_only`.

### Byte-selected updates and field accesses

A common later operation reads an unsigned selector byte and writes a byte at numeric address **17 plus the selector value**. Its destination range is 17 through 272 inclusive. This is neither an offset from the selector’s address nor a full-width pointer loaded from that address.

Selector locations include scaled dependency results plus one, scaled retained positions plus one, and positions derived from previously read selector values. Some positions advance by eight; others are replaced or rescaled. A conventional array traversal is not established.

Stored bytes include zero, truncated shifted results, low bytes of word fields at offset four, and upper portions of retained words. Calls often separate a byte assignment from a later assignment using a fresh selector read. The later destination may differ.

Word stores commonly use offset twenty from a scaled base. Other accesses establish individual fields at offsets zero, four, and twenty-eight. Two later groups read words at offsets zero and four from a derived base and pass an address twelve bytes beyond that base to dependencies. These accesses do not establish an object’s full size or schema.

### Material shared-state snapshots and reloads

The following ordering is part of the contract. It cannot be replaced by a general assumption that shared storage remains constant across calls.

**First S-C assignment and retained snapshot.** S-C is first assigned a zero-valued expression after the dependency-supplied halfword-clearing groups. Numerous calls and byte/word updates follow. Later, immediately after a word-field update, S-C is read into a retained 32-bit snapshot. Further calls occur before this snapshot, shifted left by five, is stored as a word at twenty bytes beyond four times a newly obtained dependency result.

That word store uses the earlier snapshot, not a reload at store time. The prior zero assignment does not establish that the snapshot is zero.

**Earlier S-D capture.** In the byte-update region, S-D is freshly read and zero is stored at seventeen bytes beyond the captured value. This capture is subsequently supplied to dependencies. After intervening calls, it also determines a selector-byte read at twice the captured value plus one, followed by a byte clear at seventeen plus that selector. This sequence does not freshly read S-D for the selector address.

**S-E arguments around the eight/five transition.** A separate retained base supplies a word read at offset zero, shifted left by ten. A byte value eight is then stored at offset seventeen from that base. S-E is read for the second represented argument of the following invocation; the shifted word supplies its first and third arguments.

After that invocation and four additional calls, byte value five is stored at offset seventeen from the same retained base. S-E is read again for the next invocation, whose first argument is a newly returned result shifted left by two. The two S-E reads need not agree.

**Second S-C assignment and later snapshot.** Farther along, S-C is assigned zero again. A five-call chain follows, ending in a word clear at twenty bytes beyond four times its result. Only after that word clear is S-C read into a new unsigned 32-bit snapshot.

A further five-call chain occurs before S-D is freshly read for a byte write at seventeen bytes beyond its current value. The byte is the low byte of the retained S-C snapshot. The snapshot also supplies shifted dependency arguments, including a two-bit left shift and a logical right shift by six.

After further calls, S-D is freshly read again. At seventeen bytes beyond this newly captured value, the routine stores the low byte of the same S-C snapshot shifted right by twenty-two. The destination is not necessarily the destination of the preceding byte write.

**Retained S-D base, then fresh S-C calculation.** The most recent S-D capture survives another five-call chain and then supplies a word read at 64 times that captured value. The loaded word is retained and written at twenty bytes beyond four times its own numeric value.

Only after that store does the routine freshly read S-C for multiplication by 33,554,432. This fresh calculation is distinct from the earlier retained S-C snapshot. After another call chain, the retained loaded word is stored at twenty bytes beyond that captured scaled destination. Neither address calculation is recomputed from a later shared read.

**Later S-E word-store value.** Still later, S-E is freshly read as the value of a word store at twenty bytes beyond eight times a dependency result. This is a third distinct S-E consumption, not reuse of either earlier call argument.

After intervening calls, another word is read from address 68 plus a reduced value derived from the earlier dependency result, and stored into a different word field. This calculated read is not generally equivalent to the fixed S-E read, even if a particular reduced value makes their addresses coincide.

### Final preparation and repeating behavior

An unsigned 32-bit dependency result is shifted right by eighteen and written to S-F. Its stored value is therefore between zero and 16,383 inclusive. Subsequent calls receive this value and shifted derivatives; no application-level meaning follows.

Further byte clears and word-field updates precede the final loop. Some inputs are explicitly zero. A selector read from numeric address one also supplies a retained value later stored into a word field through an additional machine-register-derived address.

Immediately before looping, a dependency result shifted left by two becomes the initial payload. A selector byte is read from numeric address one, and the payload’s low byte is stored at address seventeen plus that selector. A separate retained value is initialized from the payload.

Each iteration contains two groups of five indirect calls:

- The first group begins with the current payload and current selector shifted left by eighteen.
- After that group, the selector is reread from numeric address one. The low byte of the retained value logically shifted right by twenty-two is stored at seventeen plus the newly read selector.
- The second group begins with the preceding result shifted left by two. Its final result, shifted left by two, supplies the next payload.
- The separate retained value is then set to zero.

Thus the first in-loop byte write extracts bits 22 through 29 of the initial payload. All later in-loop byte writes store zero on the literal represented path. The payload can continue changing, and the selector is reread each iteration.

There is no exit test, iteration limit, or visible return.

## Side effects

Direct accesses involve input-derived, dependency-derived, shared-derived, selector-derived, zero, and other low numeric addresses. Repetition, overlap, and access width remain observable.

No volatility, atomicity, memory barrier, synchronization, or device semantics are established. The stated ordering is the ordering shown by the representation, not an independently verified processor-level memory-order guarantee.

Unknown dependencies may change shared storage or other addressed memory. Earlier zero assignments do not establish later zero reads. Explicitly retained values are nevertheless distinct data dependencies from fresh reads.

No direct allocation or release operation is identifiable. Dependency allocation, release, pointer retention, ownership transfer, and lifetime obligations are `documented_only`. Passing an address does not establish that a callee owns it or releases it.

There is no visible validation failure, error return, handler, rollback, or cleanup path. Invalid targets, inaccessible memory, blocking calls, or external control transfers can prevent subsequent operations. Earlier mutations have no visible rollback mechanism.

## Dependencies

All outbound calls are indirect. No trustworthy resolved dependency identity is supplied.

| Opaque ID | Call-site role |
|---|---|
| F-unresolved-01 | Entry-state-dependent invocation before initial writes. |
| F-unresolved-02 | Setup and state-construction invocations. |
| F-unresolved-03 | Invocations supplying represented addresses, paired results, or additional register outputs. |
| F-unresolved-04 | Invocations interleaved with byte, word, and shared-state accesses. |
| F-unresolved-05 | Ten invocation sites repeated by the final loop. |

These IDs group unresolved call-site roles, not proven identical functions. Different groups may reach the same target; sites within one group may reach different targets. Argument semantics, ABI, clobbers, completion, ownership, and side effects remain unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering.** If the first four calls complete, the first stores are V at twice P, shifted H at P, V at 128 times P, and shifted H at 64 times P. Reversing either pair does not match.

2. **Repeated writes.** With write-sensitive storage, all three later V/address-derived pairs and four zero/address-derived pairs remain present. Matching final halfwords alone is insufficient.

3. **Three S-A reads.** If the successive reads yield 1, 2, and 3, with accessible destinations and ordinary nonoverflowing arithmetic, the six halfword clears target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Using one read for all six destinations does not match.

4. **Retained first S-C snapshot.** If that snapshot is 3 and a subsequent dependency changes S-C to 9, the later five-bit-shifted word store uses 96, not 288, under the represented arithmetic.

5. **Second S-C snapshot versus fresh calculation.** Suppose the post-clear snapshot is 0x00C00007. Its two byte consumers store 0x07 and 0x03. If S-C becomes 2 before the subsequent fresh scaling read, that calculation uses 2 times 33,554,432, not the retained snapshot.

6. **Fresh S-D destinations and retained base.** If the two later S-D reads yield 256 and 512, the snapshot-derived byte stores target 273 and 529. If calls then change S-D, the subsequent scaled word read still uses 512 times 64, or 32,768.

7. **Separate S-E reads.** If the reads around the eight/five transition yield 10 and 20, those invocations receive 10 and 20 respectively. A later S-E read yielding 30 supplies 30 to its word store. Caching 10 for all three consumers does not match.

8. **Unsigned selector.** A selector byte of 255 targets numeric address 272, not address sixteen. A fresh selector read after calls may select a different destination.

9. **Loop extraction and continuation.** An initial payload of 0x0FC00000 produces 0x3F at the first in-loop byte store. Later in-loop stores are zero. If all reached operations complete, execution continues looping rather than returning.

## Uncertainties

The following remain `documented_only`:

- Authoritative signature, function boundary, register inputs, and additional-output conventions.
- Signed arithmetic, overflow, pointer conversion, and effective address width.
- Endianness, alignment, permissions, memory map, and low-address accessibility.
- Exact shared-storage layouts, declaration widths, and aliasing.
- Dependency identities, effects, failures, preservation, ownership, and lifetime rules.
- Concurrency, asynchronous storage changes, reentrancy, and interrupt interaction.
- Meanings of selectors, fields, shifted quantities, and paired results.
- Whether omitted regions are unreachable or contain behavior relevant to actual execution.

These unknowns do not justify merging distinct reads, replacing snapshots with reloads, or assuming that dependencies preserve globals.

## Evidence

**Established static evidence:** the supplied representation contains the explicit inputs, incoming-state dependencies, ordered accesses, indirect calls, three distinct S-A reads, retained and fresh S-C/S-D dependencies, separate S-E consumptions, and unconditional final loop described above.

**Inferred intent:** initialization and ongoing processing describe only the broad shape; they are not acceptance requirements.

**Evidence limits:** recovery annotations report omitted regions and overlapping symbols. They are unverified metadata, not authoritative executable facts. This contract does not adopt the prior draft or reviewer feedback as independent evidence.

No runtime tests have been performed. No execution trace, dependency implementation, authoritative calling convention, or verified memory map was available.
