<!-- Trusted provenance: F-e4a0e61aa0c2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e4a0e61aa0c2

## Purpose

F-e4a0e61aa0c2 performs an extended sequence of indirect calls and memory mutations, then enters an unconditional loop containing further calls, selector reads, and byte writes.

**Established static evidence:** the supplied representation contains no normal return, explicit error result, or visible loop exit. If every dependency returns and every memory operation completes, execution continues indefinitely.

**Inferred intent:** the clearing and subsequent state propagation suggest initialization followed by continuing service. No device, protocol, application role, or meaning for the stored state values is established.

This contract describes the supplied static representation, not independently verified machine behavior. Unresolved interface, arithmetic, and storage properties remain **documented_only**.

## Interface

### Explicit arguments

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use |
| Second | Opaque 32-bit value | No explicit use |
| Third | Pointer to a signed 16-bit quantity, numerically converted to 32 bits | Supplies call arguments and absolute-address calculations; receives a 16-bit write |
| Fourth | Opaque 16-bit value | Supplies the initial payload for repeated halfword stores |

Address scaling is numeric, not ordinary pointer indexing. Twice the third argument’s numeric address is not the address two bytes beyond that argument.

No direct read through the third argument precedes its initial write.

### Environmental inputs

The body also consumes:

- Incoming control state selecting the first indirect target.
- An incoming 32-bit register value, shifted left by four for the first call.
- An incoming signed 16-bit register value, shifted left by five for early writes.
- Global storage and memory-resident selectors.
- Call results represented as 32-bit values or split 64-bit values.
- Additional call-produced register values whose interfaces are unresolved.

These cannot be replaced with invented initial values.

For clarity, this contract distinguishes the address-producing global, the reset-like global labeled `_Reset`, the scratch global labeled `_NotUsed`, the selector global labeled `Reset_1`, and the destination global labeled `_SupervisorCall`. These labels identify represented accesses, not proven independent objects. Overlapping global symbols are expressly reported.

### Output, preconditions, and failures

There is no represented returned value or successful completion.

Progress requires callable indirect targets and supported memory accesses, including accesses at low numeric addresses and address zero. The body does not visibly validate nullness, alignment, extent, permissions, arithmetic overflow, call success, or the lifetime of call-produced storage.

A dependency may not return. An access may fault. Earlier writes are not visibly rolled back. No such event is converted into a represented error code.

## Behavior

### Arithmetic and access conventions

Visible memory accesses have widths of 8, 16, and 32 bits. Represented 64-bit results are sometimes divided into low and high 32-bit portions.

Halfword and byte stores retain the low 16 and low eight bits respectively. Unsigned right shifts insert zeros. Address-derived masks apply to 32-bit patterns.

A 32-bit wrapping model provides conditional arithmetic examples below. It is not independently established for every signed multiplication or left shift. Signed overflow, shifting negative signed values, and machine-level address conversion remain **documented_only**. Endianness is not established.

The ordering described here is the represented access ordering; processor barriers, atomicity, and inter-context synchronization are not established.

### Initial calls and argument-derived stores

Four indirect calls precede the first visible store. The first receives twice the third argument’s numeric address and the incoming 32-bit register value shifted left by four. The third receives two copies of the doubled address. The intervening calls have no represented explicit arguments.

The ensuing stores contain no intervening calls:

- One payload halfword store at twice the third argument’s numeric address.
- One halfword store through the third argument itself, carrying the incoming signed 16-bit value shifted left by five and narrowed.
- Four payload stores at 128 times the argument’s numeric address, each followed by a halfword store at 64 times that address.
- Four zero stores at the 128-times address, each followed by another halfword store at the 64-times address.

The first companion store in the payload group carries the shifted incoming signed value. The other seven companion stores carry the low 16 bits of the argument’s numeric address shifted left by seven.

Repeated writes remain separate observable accesses, even when their addresses or values coincide.

### Three address-producing global reads

Before the next clearing group’s first store, the address-producing global is read **three times**, in order:

| Snapshot | Subsequent use |
|---|---|
| First read | Supplies the final four clearing destinations |
| Second read | Supplies the second clearing destination |
| Third read | Supplies the first clearing destination |

The six halfword zero stores then occur at:

1. 64 times the **third** snapshot.
2. 32 times the **second** snapshot.
3. 1,048,576 times the **first** snapshot.
4. 524,288 times the **first** snapshot.
5. 1,048,576 times the **first** snapshot again.
6. 524,288 times the **first** snapshot again.

All three reads precede all six stores. No intervening call is shown, but equality of the read values is not established. Substituting one captured value for the three reads changes the represented read-to-use relationships.

### Five reset-like global writes

There are five explicit zero writes to `_Reset`. Their phase boundaries are:

| Write | Position and following phase |
|---|---|
| First | Immediately after the six global-derived halfword clears. Followed by four calls: a four-zero-argument call, a call without explicit arguments, a two-zero-argument call, and another call without explicit arguments. |
| Second | Immediately after those four calls. Followed by eight calls, including forwarding a result unchanged and shifted left by eight, then forwarding subsequent results in four-argument arrangements. |
| Third | Immediately after that eight-call phase. Precedes the long split-result and call-derived halfword phase. |
| Fourth | After that phase’s final paired large-scale halfword clears. Precedes seven two-call groups whose represented explicit arguments reduce to zero. |
| Fifth | After the resulting twelve halfword zero stores at numeric address zero. Precedes the next split-result call group and subsequent call-produced-address halfword clears. |

A write does not establish that the global remains zero during later calls. Its label does not establish hardware-reset semantics. The exact global store width remains unresolved.

### Call-derived halfword phase

The middle phase repeatedly derives numeric addresses by shifting high 32-bit result portions left by 16. It interleaves further calls with halfword stores at:

- Twice such a derived address.
- The derived address plus its low 24 bits shifted right by 14.
- The derived address itself.
- 256 times the derived address.
- That 256-times address plus a call-produced offset.

Some locations are overwritten within a group. Values include zero, retained halfwords, shifted addresses, and narrowed call results. Calls separate groups and may affect later memory observations.

Under the conditional 32-bit model, an address constructed by a left shift of 16 has its low 16 bits clear. Narrowing that address, or an additional left shift of it, to a halfword yields zero. This does not eliminate the corresponding memory accesses.

One masked-value expression selects bits, shifts them left by 15, and narrows to 16 bits. Only the selected quantity’s least significant bit can survive, producing either zero or 0x8000 under that model.

After the fifth `_Reset` write, a split-result call group supplies a represented pointer for two halfword clears. Four later call groups supply additional register-produced addresses for repeated clears at those addresses and their numeric doubles. These addresses have no visible validity checks.

### Byte-selected updates and wider propagation

Much of the remaining prefix alternates indirect calls with byte-selected stores. A common relationship is:

- An unsigned byte is read from a computed source.
- Its numeric value selects an absolute destination base.
- A byte is stored at that base plus 17.

For byte-derived selectors, destinations range from numeric address 17 through 272 inclusive. This is not a full-width pointer load.

Selector sources include scaled call results, derived offsets, and doubled or quadrupled prior selectors. Payloads include zero, narrowed scaled results, low bytes of 32-bit memory reads, and narrowed values shifted right by 22.

Repeated selector reads separated by calls remain distinct, including rereads of unchanged source-address expressions. The representation does not establish the relative evaluation order of multiple reads contained within a single store expression.

Wider propagation includes 32-bit stores at scaled-result addresses plus 20. Values include zero, selectors, scaled results, shifted global snapshots, and other memory contents. Groups also read 32-bit quantities at offsets zero and four and pass an address at offset 12 to a dependency. These offsets do not establish a record type, object extent, or ownership.

Direct byte writes include:

- The same narrowed value at offsets 17 and one of a derived base, in that order.
- A write of 8 and, after intervening calls, a write of 5 at the same base plus 17.
- A later byte write at four times a call result plus 28.

These direct destinations are not restricted to the byte-selector address range.

### Scratch-global lifecycle

The scratch global `_NotUsed` is explicitly written zero twice. Its intervening and later reads are separate snapshots.

**First zero write.** This follows the last call-produced-address halfword-clearing group. Its represented value is an expression derived entirely from a quantity already set to zero.

**Read between the zero writes.** Much later, after several byte and wider-state updates, `_NotUsed` is read once. That snapshot is retained across seven indirect calls. It is then shifted left by five and stored as a 32-bit value at four times a newly returned value plus 20.

This store uses the retained snapshot, not a new global read. Neither the first zero write nor later dependency activity establishes its value.

**Second zero write.** This occurs after a later byte-propagation group that writes a low byte and then, following calls and a selector reread, a byte derived by shifting the retained payload right by 22.

Five calls follow the second zero write. Their final result selects a 32-bit zero store at four times that result plus 20. Only after that store is `_NotUsed` freshly read.

**First read after the second write.** This snapshot is retained across further calls. It supplies:

- The low byte for a store selected by a fresh `Reset_1` read.
- A call argument shifted left by two.
- A later call argument shifted right by six.
- The byte obtained by shifting right by 22 for a later store selected by another fresh `Reset_1` read.

The right shifts here operate on the unsigned 32-bit snapshot.

**Second read after the second write.** After those byte stores and additional calls, another independent `_NotUsed` read supplies a destination base scaled by 33,554,432. That scaled base is retained across five calls before a 32-bit store at base plus 20.

This last store carries a separately retained 32-bit memory value described below. It does not use the earlier scratch snapshot to select its destination.

### Three selector-global reads

`Reset_1` is read three distinct times.

**Earlier read.** During the long byte-update phase, its value is captured and selects a zero byte store at the captured value plus 17. That same snapshot is subsequently forwarded in call arguments, including a left shift by two. It also supplies the address for a later unsigned-byte read at twice the snapshot plus one. The byte read there becomes another selector.

**First late read.** After the second `_NotUsed` zero write and the fresh scratch snapshot described above, a new `Reset_1` read selects the destination for the scratch snapshot’s low byte.

**Second late read.** Nine calls after that low-byte store, `Reset_1` is read again. This new snapshot selects the destination for the scratch snapshot shifted right by 22 and narrowed to a byte.

After five further calls, this **second late snapshot**, still retained, supplies a 32-bit read at 64 times its numeric value. The loaded value is then:

- Stored at four times itself plus 20.
- Passed to subsequent calls, both unchanged and shifted.
- Retained across the separate scaled scratch-global destination calculation and five calls.
- Stored at the scratch-derived base plus 20.

Thus destination selection and payload propagation involve different global snapshots. They cannot be modeled as one stable selector or one stable scratch value.

The supplied material does not establish `Reset_1`’s declaration width. Its reads are not explicitly represented as unsigned-byte memory loads; the 17–272 destination bound must not automatically be applied to them.

### Three fixed-address reads and a later computed read

There are three separate 32-bit reads of storage at numeric address 68:

1. After the direct byte write of 8 at the derived base plus 17, the first read supplies the middle argument of a three-argument call. The other two arguments carry the same retained shifted-memory value.
2. After five intervening calls and the direct byte write of 5 at that base plus 17, a fresh read supplies the second argument of a two-argument call. The first argument is a shifted call result.
3. Much later, after the late global-snapshot propagation, another fresh read supplies the value stored at eight times a call result plus 20.

These reads must not be collapsed into one retained value.

A subsequent 32-bit read is different: its source is a **computed address plus 68**. The computed component selects bits 20 through 29 of the call result that selected the third fixed-address read’s destination. Five intervening calls occur before this computed read, whose value is stored at four times another call result plus 20.

Under the conditional 32-bit model, the computed component ranges from zero through 1,023. The read address therefore ranges from 68 through 1,091; only a zero component selects numeric address 68. Alignment is not checked.

### Final global update and terminal loop

A later unsigned call result shifted right by 18 is written to `_SupervisorCall`. The represented value is at most 16,383. Shifting that retained value right by 19 therefore yields zero; calls still explicitly consume the derived quantity. The exact destination global width is unresolved.

After further 32-bit propagation, the function prepares the terminal loop:

- A call result shifted left by two supplies the working value.
- An unsigned byte read at numeric address one supplies the selector.
- The working value’s low byte is stored at selector plus 17.
- The initial working value is retained separately.

Each iteration contains two groups of five calls. The first call receives the current working value and the current selector shifted left by 18.

Between groups, the byte at numeric address one is freshly read. A byte store at the new selector plus 17 carries the retained initial working value shifted right by 22 and narrowed. After the first iteration, that retained payload is explicitly zero, so later iterations request zero stores.

The second group’s final result, shifted left by two, becomes the next working value. The newly read selector supplies the next iteration’s selector argument. There is no visible exit condition.

## Side effects

The function writes caller-addressed, global, computed, and low-address storage. Aliasing can make read timing and repeated writes consequential. No disjointness, ordinary-memory behavior, or permission model is established.

No explicit allocation or release operation is identifiable in the visible body. Dependencies may allocate, release, retain, or mutate storage. The absence of a direct release does not establish ownership preservation for the third argument or any call-produced address.

There is no visible rollback, locking, interrupt exclusion, or synchronization guarantee.

## Dependencies

Only F-e4a0e61aa0c2 has a supplied opaque function ID. No distinct dependency IDs are available; assigning them would invent identity mappings.

Unresolved indirect dependencies include the incoming-control-selected first target and targets computed from embedded control-address values. Calls have zero through four represented explicit arguments, with 32-bit results, split 64-bit results, and additional register outputs.

Target identity, full calling convention, failure behavior, memory ownership, and global preservation remain **documented_only**. Calls without explicit arguments are not proven to consume no machine state. Similar target-selection expressions do not establish identical callees.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial narrowing:** an incoming signed value of 0x1234 produces halfword 0x4680 after a left shift by five and narrowing.

2. **Numeric scaling:** a third-argument address of 0x1000 selects initial payload address 0x2000, not 0x1002. The 64-times and 128-times destinations are 0x40000 and 0x80000.

3. **Independent clearing snapshots:** if the three address-producing reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

4. **Retained scratch snapshot:** if the between-writes scratch read yields 3, subsequent dependency changes to the global do not change the retained value used by the later shifted 32-bit store: its payload is 96.

5. **Independent late global reads:** if the late scratch snapshot is 0x004000AB and the two late selector-global reads yield 3 and 9, the corresponding byte stores write 0xAB at address 20 and 1 at address 26. The later scaled 32-bit read uses address 576, derived from the second selector snapshot.

6. **Fresh fixed-address reads:** if dependencies change storage at address 68 between its three reads, each consuming call or store receives its corresponding observed value. Reusing the first value is not equivalent.

7. **Computed-plus-68 distinction:** if the selected ten-bit component is 2, the later computed 32-bit read uses address 70, not 68. Whether that unaligned access succeeds is unresolved.

8. **Unsigned byte selector:** a selector byte of 0xFE selects destination 0x10F. Signed-byte interpretation violates the represented relationship.

9. **Loop payload:** an initial retained working value of 0xFFC00000 produces first-iteration byte 0xFF after the right shift and narrowing. Later iterations request zero payloads while continuing to reread selectors.

10. **Fault and nontermination:** unsupported writable address zero may fault during the explicit halfword clears. If all accesses succeed and all calls return, the terminal loop still does not complete normally.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented function boundary, explicit signature, and implicit inputs.
- Machine-level signed arithmetic and address-conversion semantics.
- Exact widths, signedness, and aliasing of incompletely declared globals.
- Dependency identities, effects, ownership rules, and return conventions.
- Whether low addresses represent ordinary memory, device storage, or recovery artifacts.
- Fault handling, concurrent mutation, interrupt behavior, and external termination.
- Behavior of blocks reported as unreachable and removed.
- Application-level meanings of globals, offsets, constants, and state bytes.

These limits do not justify merging distinct reads, treating written globals as permanently zero, or replacing repeated accesses with final-state assignments.

## Evidence

The evidence is solely the supplied static representation for F-e4a0e61aa0c2. It establishes the represented access widths, snapshot-to-use relationships, five reset-like zero-write boundaries, separate fixed and computed address reads, indirect-call ordering, and unconditional terminal loop described above.

Annotations concerning removed blocks and overlapping symbols are limitations of that material, not independent proof of machine execution.

No implementation access, independent dependency definitions, machine-level inspection, or runtime tests have been performed. Arithmetic examples are conditional deductions, not observed execution results.
