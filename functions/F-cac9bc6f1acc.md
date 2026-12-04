<!-- Trusted provenance: F-cac9bc6f1acc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cac9bc6f1acc

## Purpose

F-cac9bc6f1acc performs an ordered sequence of indirect calls and externally addressed memory accesses, followed by an unconditional loop containing further calls and byte writes.

Established responsibilities include:

- Writing an incoming byte to an address derived from the second explicit input.
- Passing transformed explicit inputs, dependency results, and additional execution state to indirect callees.
- Performing repeated 16-bit writes through numerically scaled addresses.
- Capturing and re-reading shared storage at distinct points.
- Reading byte selectors and 32-bit memory values that determine subsequent destinations, payloads, and call arguments.
- Continuing indefinitely if all reached accesses succeed and all dependencies return.

A subsystem-level purpose is not established. Initialization or low-level configuration is **inferred intent**, suggested by repeated clearing and field-like accesses. The evidence does not establish a conventional buffer operation, reset API, allocator, or hardware-control interface.

This contract describes the supplied static representation. It does not certify the recovered function boundary, execution convention, or target memory model.

## Interface

### Explicit inputs

The apparent interface has four inputs and no declared return value.

| Input | Represented form | Established use |
|---|---|---|
| First input | 32-bit integer | Shifted left by 12 bits and supplied in both visible argument positions of the first call. |
| Second input | 32-bit integer | Doubled numerically to obtain the first byte-write address. |
| Third input | Pointer-like value addressing 16-bit units, apparently using 32-bit addresses | Copied, passed in shifted numerical forms, and used to generate scaled halfword-write addresses. |
| Fourth input | 16-bit quantity | Repeated payload in the early halfword-write sequence. |

The third input is not established as an ordinary array base. Multiplying its numerical address by 64 or 128 is not equivalent to indexing a contiguous array from that base.

### Additional execution-state inputs

The representation also consumes:

- An incoming byte used by the entry write and two subsequent byte writes.
- An incoming 32-bit quantity used in an early call argument.
- An incoming return-link-like quantity used to construct the first call target.
- Secondary result state exposed after certain calls.
- Memory contents read during execution.

Their origins and execution-convention guarantees are **documented_only**. They must not be replaced with zero or guessed explicit inputs.

### Outputs, validity, and completion

There is no explicit returned result or status. Outputs comprise the ordered memory accesses, indirect calls, shared-state updates, and unresolved dependency effects.

Reaching later behavior requires every preceding access to be valid and every preceding dependency to return. Validity includes access width, alignment where required, permissions, and continued memory lifetime. A non-null third input is insufficient: some destinations become zero independently of it.

No visible validation, rollback, recovery, or normal-return path exists. An invalid access, invalid target, or non-returning dependency can prevent progression; the resulting failure behavior is environment-dependent.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. Byte and halfword assignments retain the low eight and low 16 bits respectively. Represented 64-bit results are separated into low and high 32-bit portions, which independently influence subsequent behavior.

Unsigned right shifts insert zeros. The masks `0xFFFFFF` and `0x3FFFFFFF` select the low 24 and low 30 bits respectively.

Addresses appear to be 32 bits. Exact semantics of signed multiplication, signed left shifts, and overflowing address calculations remain **documented_only**. Formulas below describe the represented transformations, not unbounded mathematical arithmetic. Conclusions requiring 32-bit wraparound are explicitly conditional on that interpretation.

### Shared-location terminology

The following contract labels identify recurring shared-location roles without assigning application meaning:

| Label | Role |
|---|---|
| **S-clear** | Shared 32-bit integer read three times before six halfword clears. |
| **S-reset** | Recurring shared location repeatedly assigned zero. |
| **S-snapshot** | Shared value assigned zero at separate stages, captured across calls, and later freshly read for address generation. Its uses indicate a 32-bit value. |
| **S-selector** | Shared location separately read to generate byte-store destinations. Its declared storage width is not established here. |
| **S-result** | Shared destination assigned an unsigned 32-bit call result shifted right by 18 bits. |

These labels do not establish disjoint storage. Overlap or aliasing between shared locations and other accesses remains possible.

### Entry and initial dispatch

The first represented external effect is a byte write at twice the numerical second input. Its payload is the incoming byte-valued execution state.

Only afterward does the first indirect call occur. Its two visible arguments are both the first input shifted left by 12 bits. Its target depends on the incoming return-link-like quantity plus `0xFFE`.

A long ordered call sequence follows. Many call sites show no explicit arguments; repeated groups obtain a 32-bit result and supply that result shifted left by two to a subsequent call.

Twice during this sequence, a result generates a byte-write address by being shifted left by three. The incoming byte is written there before a following call receives that result shifted left by 14 in both visible argument positions.

These are distinct events. Similar syntax does not establish identical targets, and absence of visible arguments does not establish absence of execution-state inputs or side effects.

### Early halfword writes

Two later call groups use shifted forms of the third input and the additional incoming 32-bit quantity. The representation then performs the following halfword sequence.

Let **P** denote the numerical third-input address represented by its retained copies.

| Order | Destination byte address | 16-bit payload |
|---|---|---|
| 1 | Twice P | Fourth input |
| 2 | P | Low 16 bits of P shifted left by 15 |
| 3 | 128 times P | Fourth input |
| 4 | 64 times P | Same payload as order 2 |
| 5–10 | Three alternating pairs: 128 times P, then 64 times P | Fourth input, then low 16 bits of P shifted left by seven |
| 11–18 | Four alternating pairs at those same destinations | Zero, then low 16 bits of P shifted left by seven |

Repeated writes remain separate even when destinations coincide.

Under the bit interpretation, the payload derived from shifting P left by 15 is zero for even P and `0x8000` for odd P. This does not establish that odd-addressed halfword accesses are valid.

### Three-read shared clearing

The clearing group performs **three distinct reads of S-clear**, in this order:

1. Capture the first read as a retained 32-bit integer.
2. Read again to construct an address scaled by 32.
3. Read again to construct the first store destination, scaled by 64.

The six subsequent halfword stores all write zero, in this order:

| Store | Destination |
|---|---|
| 1 | 64 times the third read |
| 2 | 32 times the second read |
| 3 | `0x100000` times the first captured read |
| 4 | `0x80000` times the first captured read |
| 5 | Repeat store 3’s destination |
| 6 | Repeat store 4’s destination |

There are no represented calls between these three reads. That does not establish that their values are equal. The second destination is already constructed before the third read and first store. The final four stores use the first capture rather than fresh reads.

S-reset is then assigned zero. Later assignments to S-reset are separated by calls and other accesses; no hardware meaning or cross-call invariance is established.

### Intermediate result-derived writes

The middle portion combines calls with zero arguments, shifted results, split 64-bit results, and halfword stores through derived addresses.

A recurring address construction shifts a 32-bit result portion left by 16. Associated stores use:

- Twice the resulting numerical address.
- The address itself.
- The address plus its low 24 bits shifted unsigned right by 14.
- The address multiplied by 256, sometimes augmented by a separate call result.

The payloads include zero, truncated shifted values, and retained payloads from preceding groups. Calls separate groups and occur between some address calculations and their associated stores.

Under a 32-bit bit-vector interpretation, an address formed by shifting left by 16 has zero low 16 bits. Further left shifts followed by 16-bit truncation can therefore produce zero. Such simplification changes the payload calculation, not the existence or order of the write.

A later phase explicitly establishes zero-valued address-generating quantities and performs twelve halfword writes at destinations that consequently resolve to address zero. No visible branch suppresses those accesses.

Subsequently, a pointer-like call result supplies two zero halfword stores: first at twice its numerical address, then at the address itself. Four later groups use secondary result state for similar clearing pairs; the first three groups repeat their pair, while the fourth performs one pair.

### Byte selectors and recurring layouts

A common addressing form reads an unsigned byte from a computed location, adds `0x11`, and writes a byte at that resulting address. For this form, the destination is between `0x11` and `0x110`, inclusive.

The selector is an address-generating byte, not an established full-width pointer. Some selector reads occur one byte beyond values scaled by two, four, 64, 128, `0x400`, `0x800`, or larger factors.

Many phases write a temporary payload, execute calls, re-read a selector, and clear or replace the newly selected destination. The later selector is not necessarily equal to the earlier selector.

Other recurring layouts include:

- Direct byte fields at offsets `0x01` and `0x11`.
- A direct byte write at offset `0x1C` from a result scaled by four.
- Word reads and writes at offset `0x14`.
- Word reads at offset `0x04`.
- Word-oriented regions whose first word generates a selector-read address and whose second word supplies a payload.
- A pointer 12 bytes beyond such a region’s base, passed to dependencies.

These are access patterns, not complete object definitions. Sizes, valid extents, packing, and field meanings remain unknown.

### Shared snapshots retained across calls

S-snapshot is initially assigned a value that evaluates to zero from an explicitly zero quantity. Numerous calls and memory accesses occur before its later capture. That capture must not be inferred to remain zero.

The first meaningful capture is taken after a result-derived word store and before another call group. After the intervening calls, the function writes a word containing that **captured value shifted left by five** to a destination formed from a later call result scaled by four, plus `0x14`. The payload does not use a fresh S-snapshot read at the store.

Much later, S-snapshot is explicitly assigned zero again. The subsequent order is:

- Calls execute.
- A word at a result-derived address scaled by four, plus `0x14`, is cleared.
- S-snapshot is captured again.
- Further calls execute before the captured value supplies byte payloads and call arguments.

The second capture is not guaranteed to be zero: both the preceding calls and potentially aliasing accesses matter.

### Separate shared-selector reads

S-selector is first read during the long selector-driven phase. That read supplies the destination of a zero byte write at the read value plus `0x11`. Its captured value also influences later calls and a subsequent byte read at twice that captured value plus one.

Later, after the second S-snapshot capture:

- A **fresh S-selector read** supplies the destination for the low byte of the captured S-snapshot value.
- Calls intervene.
- Another **fresh S-selector read** supplies the destination for the low byte of that same captured value shifted unsigned right by 22.

Both destinations add `0x11`. Unlike explicitly unsigned-byte selector reads, the shared-selector reads do not independently justify restricting their destinations to `0x11`–`0x110`.

The last shared-selector value is then retained across further calls and scaled by 64 to obtain a word-read address. Let **W** denote the word read there. W is written to an address equal to four times W plus `0x14`.

Only after that store does a **fresh S-snapshot read** generate an address scaled by `0x2000000`. Calls then intervene before W is written at that retained scaled address plus `0x14`. This address uses neither the first nor the second S-snapshot capture.

### Fixed-address word reads and ordered field writes

A later direct-field phase reads the first word of a retained word-oriented region and shifts it left by ten. It then:

- Writes byte value eight at that region’s direct offset `0x11`.
- Reads a 32-bit word at absolute address `0x44` for a call argument.
- Executes that call and further calls.
- Writes byte value five at the same direct offset `0x11`.
- Reads a 32-bit word at absolute address `0x44` again for another call argument.

The two reads are separate and need not agree. The first supplies the second argument of a call with three visible arguments; the second supplies the second argument of a call with two visible arguments. The writes of eight and five are not merely a final value of five.

Still later, after the shared-snapshot and shared-selector operations described above, another result supplies a different word-store phase. Let **Q** denote that unsigned 32-bit result.

A **third read at absolute address `0x44`** supplies the payload of a word store at eight times Q plus `0x14`.

A low-bit extraction from Q—its low 30 bits shifted unsigned right by 20—is retained. After intervening calls, a separate word read at that extracted value plus `0x44` supplies a word store at a fresh result scaled by four, plus `0x14`.

The extracted value ranges from zero through `0x3FF`. The computed read can therefore address `0x44` through `0x443`; alignment validity is not established. Even when it addresses `0x44`, it remains a separate read. None of these memory values is an established constant.

### Late shared update and terminal loop

S-result receives an unsigned 32-bit call result shifted right by 18. The assigned value is therefore at most `0x3FFF`. The shared location’s role does not establish an instruction or service invocation.

Further calls, word writes, and byte-selected clears follow.

Immediately before the terminal loop, a result shifted left by two supplies both a byte payload and an initial carried value. A fresh byte read at absolute address one selects the pre-loop destination by addition of `0x11`.

Each iteration contains two ordered groups of five indirect calls, separated by a byte access:

- The first call group begins with the current shifted-result value and the previously obtained selector shifted left by 18 as visible arguments.
- A fresh byte read at address one selects a destination plus `0x11`.
- The function writes the low byte of the carried value shifted unsigned right by 22.
- The second call group begins by consuming a fresh result shifted left by two.
- Its final result, shifted left by two, supplies the next iteration’s initial argument.
- The carried payload value becomes zero.

Thus the first loop payload may depend on the pre-loop result. All subsequent corresponding loop payloads are zero. Destinations can still change because address one is re-read each iteration.

There is no visible exit condition, delay, normal return, or termination check.

## Side effects

Access ordering is part of the contract: repeated reads, duplicate writes, temporary payloads, and intervening calls cannot be reduced to final memory contents.

Distinct formulas may alias. Shared storage may overlap smaller locations, and byte or halfword writes may affect later word reads. Without an endianness and layout contract, the resulting combined word values cannot be predicted.

No allocation, release, retention, or ownership transfer is established. Passing an address to an unresolved dependency does not prove that the dependency preserves its contents or lifetime.

No synchronization guarantee is visible. Atomicity, thread safety, reentrancy, and interrupt safety are **documented_only**. Invalid accesses have no represented recovery or rollback.

## Dependencies

The supplied mapping identifies F-cac9bc6f1acc but supplies no opaque IDs for its indirect targets. No additional dependency identities can be asserted, and the mapping does not establish recursion.

All indirect targets remain **documented_only unresolved dependencies**. Visible interactions include calls with zero through four explicit arguments, 32-bit results, split 64-bit results, and secondary result state.

Dependency bodies, calling conventions, global preservation, ownership behavior, memory effects, and normal-return guarantees are unavailable. Every cross-call memory assumption must therefore remain conditional.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Entry ordering.** If twice the second input is writable and the incoming byte is `0xA5`, that address receives `0xA5` before initial dispatch. A first input of three supplies `0x3000` in both initial argument positions.

2. **Repeated early writes.** At 128 times P, the early sequence writes the fourth input four times and then zero four times, interleaved with writes at 64 times P. Equal final contents do not permit removing those accesses.

3. **Three distinct clearing reads.** If the S-clear reads yield two, four, and six, in that order, the six zero halfword stores target decimal addresses 384, 128, 2,097,152, 1,048,576, 2,097,152, and 1,048,576, assuming those accesses are valid.

4. **Captured snapshot survives a changed global.** If the first S-snapshot capture is three and a subsequent dependency changes that location to seven, the later captured-payload word store contains 96, not 224, for this non-overflowing transformation.

5. **Snapshot and selector are independent observations.** If the second S-snapshot capture is `0x00C000A5`, and the two later S-selector reads yield `0x20` and `0x30`, the corresponding byte writes target `0x31` with `0xA5`, then `0x41` with three.

6. **Fresh address-generating snapshot.** If the subsequent fresh S-snapshot read yields two, the retained scaled destination for W is `0x04000014`. Earlier captures do not determine it.

7. **Fixed-address reads may differ.** If the first two reads at `0x44` yield different words, their respective calls receive those different words. The direct field receives eight before the first read and five before the second read.

8. **Computed word source remains a read.** If Q’s extracted low-bit value is two, the later word payload comes from address `0x46`, provided that word access is supported; it does not automatically reuse the preceding word from `0x44`.

9. **Zero-page accesses remain present.** Reaching the explicitly zero-derived clearing phase entails its writes at address zero. An unmapped zero page prevents assuming later execution.

10. **Loop transition.** With pre-loop carried value `0x00C00000`, the first loop write contains three; later corresponding writes contain zero. Their destinations follow fresh reads at address one.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the function boundary, apparent parameters, and incoming execution-state interpretation.
- Indirect target identities and dependency contracts.
- Target arithmetic semantics for signed shifts, overflow, and address conversion.
- Endianness, alignment requirements, permissions, and memory-mapped access behavior.
- Exact widths and overlap relationships of symbolically represented shared storage.
- Whether low addresses denote ordinary memory, hardware, or representation artifacts.
- Complete layouts, valid extents, and memory lifetime.
- Runtime reachability of later phases and the terminal loop.
- Application purpose and hardware meaning.

Earlier zero assignments do not resolve later reads across unresolved calls or aliasing accesses.

## Evidence

Established static evidence consists of the supplied access widths, transformations, call/result relationships, repeated stores, three ordered S-clear reads, retained and fresh shared-state observations, separate word reads at `0x44`, computed-offset word reads, and unconditional terminal loop.

Annotations report removed unreachable material and overlapping shared symbols. They limit confidence; they do not resolve omitted behavior, aliasing, or the execution interface.

Initialization-like purpose is inferred intent only. Dependency behavior and target-specific execution details remain unresolved.

No implementation access, dependency bodies, execution traces, or runtime tests were available. No runtime tests have been performed.
