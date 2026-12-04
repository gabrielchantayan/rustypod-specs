<!-- Trusted provenance: F-f5a58cce67bc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f5a58cce67bc

## Purpose

F-f5a58cce67bc performs an ordered sequence of indirect calls, mixed-width memory accesses, and shared-state updates, then enters an unconditional repeating call-and-write cycle. The supplied body contains no reachable normal return.

Its contract is an observable execution trace, not a transformation producing a returned value. Repeated stores, fresh shared-state reads, and values captured before calls remain distinct even where a stable-memory assumption would make their values equal.

**Inferred intent:** Repeated clearing and paired writes resemble initialization or device-state programming. No specific device, protocol, allocation service, or reset operation is established.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the supplied body. |
| Second | Opaque 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to signed 16-bit storage | Used as a store destination and as a numeric address subjected to shifts and multiplication. Its incoming pointee is not explicitly read. |
| Fourth | Opaque 16-bit value | Payload for repeated early stores. |

The following notation is introduced solely for this contract:

- **P:** numeric address supplied by the third input.
- **V:** fourth input.
- **H:** additional incoming machine value shifted left by four for the first call.
- **S:** additional incoming signed 16-bit machine value shifted left by five for early stores.

The first call target also depends on an incoming link-like machine value. Later operations consume secondary machine results not expressed as ordinary single-value returns. The four explicit inputs therefore do not completely specify an invocation.

### Shared-state notation

The following descriptive labels distinguish source-visible shared accesses without assigning domain semantics:

| Label | Established role |
|---|---|
| **Scale source** | Read three times before six early halfword clears. |
| **Clear state** | Assigned zero at five explicit points. |
| **Deferred state** | Assigned zero twice, captured for later payloads, and freshly read for a later destination. |
| **Address state** | Independently read for an earlier byte clear and two later byte writes; its last captured value also supplies a scaled word-read address. |
| **Shared datum** | Independently read for two call arguments and subsequently for a word-store payload. |
| **Shifted state** | Assigned an unsigned call result shifted right by 18. |

These values participate in 32-bit arithmetic or forwarding. Declarations establishing the physical widths of every named shared object are absent. In particular, an assignment of zero to a named object does not independently establish its store width. Explicit pointer-based accesses have the widths stated below.

These labels do not establish disjoint storage. The supplied material warns that some shared symbols overlap.

### Output, ownership, and preconditions

No return value, completion status, ownership transfer, allocation, or release is explicitly established. Dependencies may have such effects; their contracts are unresolved.

Reaching any operation requires executable indirect targets and accessible memory supporting the relevant widths and alignment. A valid two-byte object at P is insufficient: other destinations include numeric multiples of P, result-derived addresses, shared-state-derived addresses, and address zero.

There are no established null, bounds, permission, alignment, or ownership checks. Invalid targets, inaccessible memory, nonreturning dependencies, or external machine events may interrupt progress. No function-defined error code, recovery path, or rollback is represented.

## Behavior

### Arithmetic and memory model

The representation uses predominantly 32-bit values and numeric addresses, with:

- Unsigned 8-bit reads and 8-bit stores.
- 16-bit stores.
- 32-bit reads and stores.
- Call results split into low and high 32-bit portions of a represented 64-bit quantity.

An 8-bit or 16-bit store retains the corresponding low bits. Explicit unsigned right shifts are logical.

Numeric address scaling is literal. A destination at 128P is not a field 128 bytes beyond P. Offsets such as 17 and 20 are byte offsets.

Signed left shifts, signed multiplication, overflow, and integer-to-pointer conversion require an environmental arithmetic model. Where wrapping is discussed below, it is conditional on 32-bit modular arithmetic, not a portable-language guarantee. Byte order and unaligned-access behavior are unresolved.

The ordering described here is the source-visible ordering. Where one expression requires both a source-word read and a destination-selector read, their relative machine ordering is not independently established; both precede the resulting store.

### Entry calls and initial halfword writes

Four indirect calls precede the first explicit store:

1. A call receiving 2P and H shifted left by four.
2. A call with no displayed arguments.
3. A call receiving 2P in both displayed positions.
4. Another call with no displayed arguments.

The first target is entry-state-derived; subsequent targets are fixed-expression-derived. None has an established callee contract.

The next eighteen accesses are 16-bit stores:

| Order | Destination | Payload |
|---|---|---|
| 1 | 2P | V |
| 2 | P | Low 16 bits of S shifted left by five |
| 3–4 | 128P, then 64P | V, then low 16 bits of S shifted left by five |
| Next three pairs | 128P, then 64P | V, then low 16 bits of P shifted left by seven |
| Final four pairs | 128P, then 64P | Zero, then low 16 bits of P shifted left by seven |

Aliasing does not eliminate any store from this trace.

### Three reads before six halfword clears

The Scale source is read **three separate times**, all before the following six stores:

1. The first read is captured for the final four stores.
2. The second read determines the second store’s destination.
3. The third read determines the first store’s destination.

Calling those observed values A, B, and C respectively, the six 16-bit zero stores occur at:

| Store order | Numeric destination |
|---|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

No call separates these three reads, but their equality still requires a stability assumption. They must not be replaced by one captured read.

### Ordered Clear-state assignments and result propagation

Clear state receives five explicit zero assignments, in this order:

| Assignment | Position in the execution trace |
|---|---|
| First | Immediately after the six Scale-source-derived stores. |
| Second | After the next four indirect calls. |
| Third | After a further eight indirect calls. |
| Fourth | After the long result-derived halfword-programming section and its trailing clears. |
| Fifth | After the later batch of twelve address-zero halfword stores. |

Between the second and third assignments, calls receive zeros, a result shifted left by eight, and repeated or selectively forwarded results. After the third assignment, represented 64-bit results are split and forwarded, and their high portions feed subsequent address construction.

Each assignment establishes a write event, not a persistent zero invariant. Calls and potentially overlapping computed writes may affect shared storage afterward.

### Result-derived halfword programming

The middle section repeatedly constructs addresses from high 32-bit result portions shifted left by 16. Its batches include stores at:

- Twice a constructed address.
- The constructed address itself.
- The constructed address plus its masked low 24 bits logically shifted right by 14.
- The constructed address multiplied by 256.
- A helper-produced numeric value plus that 256-scaled address.

The first such batch writes zero at the doubled address, clears the masked-offset destination, overwrites the doubled address with the low 16 bits of the address shifted left by two, and writes the low 16 bits of the address shifted left by eight at the address itself.

Later batches carry earlier 16-bit payloads into masked-offset destinations. Some doubled-address stores explicitly contain zero; others use computed payloads. Helper-derived destinations and scaled destinations are written separately, in that order.

Under wrapping 32-bit arithmetic, an address formed by a left shift of 16 has zero low 16 bits. Further left shifts therefore yield zero when truncated to a halfword. This can simplify payloads, but not the number, order, or destinations of accesses. Another payload selects bits from a masked value before shifting them into a halfword; it must not be generically classified as zero.

The trailing portion includes helper-result-derived halfword payloads, repeated doubled-address writes, direct clears, and two repeated pairs of scaled clears. Clear state is then assigned zero for the fourth time.

A later zero-controlled sequence passes zero-valued expressions through calls and performs twelve 16-bit zero stores at numeric address zero. The fifth Clear-state assignment follows. These accesses are not guarded or optional.

Subsequent batches clear destinations supplied by primary or secondary machine results. Several repeat the same doubled-address/direct-address pair twice.

### Deferred-state initialization and byte-selected updates

Before the long byte-update section, Deferred state receives an explicit assignment whose expression evaluates to zero.

Calls then alternate with byte-selected writes and word-slot updates. A recurring pattern reads an unsigned byte and writes one byte at the selector’s numeric value plus 17. That destination lies between 17 and 272 inclusive. This range does not apply to direct byte stores elsewhere.

Payloads include zero, low bits of scaled call results, low bytes of loaded words, and selected upper portions of captured words. Selectors are frequently reread after calls; an earlier selector cannot substitute for a fresh read.

Other access shapes include:

- Word slots at scaled addresses plus 20.
- Selector bytes at scaled addresses plus one.
- Word reads at arithmetic bases plus four.
- Record-like accesses at offsets zero and four, with an address at offset 12 passed onward.
- Direct byte writes at offsets one, 17, and 28.

These shapes do not establish arrays, structure extents, ownership, or traversal of one contiguous object.

### Earlier Address-state read

During the long byte-update section, Address state is freshly read and captured. A byte is immediately cleared at that captured numeric value plus 17.

After intervening calls and another byte-selected update, the earlier captured value supplies call arguments, including its four-scaled form. A later unsigned selector read uses twice that captured value plus one, followed by a byte clear at selector plus 17.

These are uses of the captured Address-state value, not additional reads of Address state.

### Deferred-state capture for a shifted word payload

Later, after a result-derived word-slot update, Deferred state is explicitly read and captured.

Intervening calls produce another destination selector. A 32-bit store at four times a call result plus 20 receives the captured Deferred-state value shifted left by five.

This store uses the earlier capture. It does not freshly read Deferred state at the store, and its payload is not established as zero merely because Deferred state was assigned zero much earlier.

Further word updates propagate scaled results. Repeated selector reads continue around calls.

### Two independent Shared-datum argument reads

A later direct-update sequence reads a word from a retained computed base and shifts it left by ten. It then:

1. Writes byte value eight at that base plus 17.
2. Freshly reads Shared datum for the second argument of an indirect call.
3. Performs the subsequent call group.
4. Writes byte value five at the same retained base plus 17.
5. Freshly reads Shared datum again for the second argument of another indirect call.

The two Shared-datum reads are separated by calls and direct writes. Their values need not agree.

Both byte writes are observable. Neither is a final-state guarantee.

### Late Deferred-state and Address-state trace

After further word updates, byte-selected writes, and record-like reads, the following shared-state sequence is established:

1. **Deferred state is assigned zero again.**
2. Five calls occur; a call-result-selected 32-bit slot at four times the result plus 20 is cleared.
3. **Deferred state is freshly read and captured.** The earlier clear does not prove this read returns zero.
4. Five calls occur.
5. **Address state is freshly read.** A byte is written at that newly read value plus 17, using the low byte of the captured Deferred-state value.
6. Calls forward the captured Deferred-state value in shifted forms, including a left shift by two and a logical right shift by six.
7. **Address state is freshly read again and captured.** A byte is written at this newly captured address plus 17, using the low byte of the captured Deferred-state value logically shifted right by 22.
8. Five calls occur.
9. A 32-bit word is read at 64 times the **captured Address-state value from step 7**.
10. Calling that word W, a 32-bit store writes W at 4W plus 20.
11. **Deferred state is freshly read again.** Its value is multiplied by 33,554,432 and the resulting destination base is retained.
12. Five calls occur.
13. A 32-bit store writes the earlier W at the retained destination base plus 20.

Thus, the Address-state capture survives calls before the scaled word read. The final Deferred-state read constructs a destination; it does not reuse the earlier Deferred-state payload capture.

### Third Shared-datum read and separate offset-68 read

After additional byte updates and calls, Shared datum is independently read a third time. A 32-bit store copies that read value to eight times a new unsigned call result plus 20.

The call result is separately reduced by masking to 30 bits and logically shifting right by 20. Calling the reduced value Q, Q ranges from zero through 1,023.

After intervening calls, a new 32-bit read occurs at numeric address Q plus 68. Its value is copied to a call-result-selected word slot.

This computed-address read is **not established to read Shared datum**. An offset of 68 does not establish shared-object identity. Any aliasing requires additional address information.

### Shifted-state assignment and terminal preparation

A later unsigned 32-bit result is logically shifted right by 18 and assigned to Shifted state. The assigned value lies between zero and 16,383.

The captured shifted result is also passed to calls. Its further logical right shift by 19 is zero. A separate later result undergoes the same reduction; this does not establish a second assignment to Shifted state.

Additional effects include selector reads from numeric address one, byte clears, word stores using a secondary machine result as destination input, and propagation of scaled words through slots at offset 20.

Immediately before the terminal loop, a call result is scaled by four. An unsigned byte is read from address one, and the low byte of the scaled result is written at selector plus 17.

### Terminal repeating behavior

Each iteration contains ten indirect calls and one explicit byte store:

- The first five-call group begins with the current four-scaled result and the current selector shifted left by 18.
- The selector is freshly read from address one.
- A byte is written at the fresh selector plus 17.
- The second five-call group begins with its latest result scaled by four.
- The final result supplies the four-scaled argument for the next iteration.

The first iteration’s store uses the low byte of the initial retained scaled result logically shifted right by 22. At the end of that iteration, the retained payload source is explicitly set to zero. Corresponding stores in later iterations therefore write zero.

There is no exit condition or represented return. Continued cycling is conditional on calls returning and accesses completing.

## Side effects

All established outputs are memory effects, dependency effects, or continued execution.

The direct effects include mixed-width accesses, repeated writes, fresh shared-state reads, captured-value propagation across calls, and an unbounded terminal cycle.

No atomicity, synchronization, transaction, rollback, reentrancy, or global-preservation guarantee is established. Earlier effects remain even if a later operation fails.

Dependency ownership, retention, allocation, and release behavior is **documented_only**. Passing an address does not establish ownership transfer, and an unresolved call cannot be assumed to preserve shared memory.

## Dependencies

F-f5a58cce67bc is the only resolved opaque function ID supplied.

**F-opaque-01** denotes the unresolved dependency set, not one verified function identity. It includes entry-state-derived and fixed-expression-derived indirect targets.

Represented dependency interactions include:

- Zero through four displayed arguments.
- Single 32-bit results.
- Results interpreted as low and high 32-bit portions.
- Secondary machine results used in address construction.
- Forwarding captured values after intervening calls.

Similar argument shapes do not prove target identity. No dependency signature, error convention, memory-preservation rule, or resource contract is established.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Distinct Scale-source reads.**  
   If its three reads return 1, 2, and 3 respectively, with valid arithmetic and mappings, the six clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one value for all six changes the trace.

2. **Initial aliasing.**  
   If P is zero and address zero supports halfword stores, all eighteen initial stores target zero. Their order remains required; the final payload is zero.

3. **Unsigned selector.**  
   A selector value of 255 produces destination 272. It is neither sign-extended nor reduced to an eight-bit address.

4. **Deferred payload capture.**  
   If the earlier Deferred-state capture yields three, the later shifted word payload is 96 under defined arithmetic, even if calls subsequently change Deferred state.

5. **Fresh read after a clear.**  
   If calls change Deferred state between its late clear and the following capture, later byte payloads use the captured changed value, not the earlier zero.

6. **Retained Address-state value.**  
   If the last Address-state capture yields two, the subsequent scaled word read targets 128 despite intervening calls changing Address state.

7. **Independent Shared-datum reads.**  
   If the two argument reads yield seven and nine, the respective calls receive seven and nine. The later word-copy read remains independent of both.

8. **Separate computed word source.**  
   If Q is one, the later computed read targets 69. Its payload cannot be substituted with a captured Shared-datum value without an established alias.

9. **Zero-address failure.**  
   If address zero is inaccessible, reaching the twelve-store batch may prevent further execution. Skipping it or returning a function-defined error is not represented.

10. **Terminal transition.**  
    If the initial retained scaled result is 0x00400000, the first loop payload is one. After that iteration completes, corresponding loop payloads are zero. Destinations may still change.

11. **No normal completion.**  
    If all accesses complete and dependencies return, execution continues indefinitely rather than returning after a bounded number of iterations.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and incoming machine-state requirements.
- Dependency identities, signatures, side effects, and failure behavior.
- Actual overflow, signed-shift, and pointer-conversion semantics.
- Physical widths and exact overlap relationships of named shared objects whose declarations are absent.
- Address-space meaning, byte order, alignment, and low-address accessibility.
- Concurrency, interrupts, and external termination.
- Ownership and resource effects of dependencies.
- Behavior absent from the supplied representation.

Reported removal of unreachable regions limits conclusions to the supplied reachable body. It does not justify inventing omitted behavior.

## Evidence

**Established static evidence:** The supplied body contains the three distinct Scale-source reads, five Clear-state assignments, individually ordered Deferred-state accesses, three Address-state reads, three Shared-datum reads, the separate computed offset-68 word read, mixed-width memory effects, unresolved indirect calls, and an unconditional terminal loop.

**Inferred intent:** Initialization or device programming is plausible but is not an acceptance requirement.

**Verification status:** Static analysis only. No runtime tests have been performed. The examples establish conditional arithmetic and dataflow consequences, not executable targets, valid memory mappings, or observed machine behavior.
