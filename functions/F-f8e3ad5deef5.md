<!-- Trusted provenance: F-f8e3ad5deef5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f8e3ad5deef5

## Purpose

F-f8e3ad5deef5 performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repeating call-and-write sequence. The supplied static representation contains no normal return path.

Established behavior includes input-address-derived halfword stores, repeated global clears, call-derived memory accesses, twelve consecutive zero-halfword stores at address zero, byte-selected destinations, computed word transfers, and three separate word reads at fixed address 0x44.

Initialization, reset, device control, and supervisor-service behavior are **inferred intent only**. Neither storage names nor access patterns establish those meanings.

This contract describes the supplied representation, not a verified executable trace. Separately represented accesses do not by themselves establish volatile semantics, externally observable transactions, or mandatory machine-level access counts.

## Interface

### Explicit inputs

| Position | Represented width or form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Pointer to a signed 16-bit quantity | Store destination, numerical address source, and call-argument source. |
| Fourth | 16-bit opaque value | Payload for early halfword stores. |

The third input is not established to identify an array. Its numerical address is multiplied to obtain other absolute destinations; these are not element offsets relative to the original pointer.

The visible body does not read the original halfword through that pointer before overwriting it. Earlier dependencies may access the same storage.

### Implicit inputs

Behavior additionally depends on:

- An incoming execution value used to form the first indirect target.
- An incoming 32-bit execution value shifted left four for the first call.
- An incoming signed 16-bit execution value shifted left five for early stores.
- Memory contents at each represented read.
- Ordinary call results, including represented 64-bit results.
- Additional post-call register results subsequently used as addresses or integers.

The four explicit inputs therefore do not determine the complete behavior.

### Completion, errors, and preconditions

No return value or normal completion is represented. If all reached accesses succeed and all dependencies return, execution eventually enters the terminal loop and continues indefinitely.

There are no visible null checks, bounds checks, result-status checks, rollback operations, or local fault-recovery paths. An inaccessible address, incompatible indirect target, or nonreturning dependency can prevent subsequent operations.

Progress requires compatible calling conventions and accessible storage at every reached access width, including any applicable alignment requirements. A valid third-input pointer is insufficient: its scaled addresses are separately accessed.

No allocation extent, buffer length, lifetime, or ownership transfer is specified. Unknown dependencies must not be assumed to borrow, preserve, retain, or release passed storage.

## Behavior

### Widths, arithmetic, and storage roles

Memory accesses use 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented as 64-bit containers with separately consumed low and high 32-bit portions. This numerical split does not establish memory endianness.

Byte and halfword payloads are narrowed to their low eight or sixteen bits. No saturation or range validation appears.

Address calculations predominantly use 32-bit quantities. Unsigned right shifts are logical. Some left shifts and multiplications involve signed representations, including numerical pointer values. Conclusions requiring modular arithmetic below are conditional on a **32-bit bit-vector arithmetic assumption**. Defined signed-overflow behavior and executable pointer-conversion rules remain **documented_only**.

The following labels describe storage roles without importing source names:

- **Early-address global:** supplies three early address snapshots.
- **Repeated-clear global:** receives repeated explicit zero assignments.
- **Retained-state global:** is cleared and later read at distinct points.
- **Global selector:** supplies direct byte-store destinations and a later word-read address.
- **Final-assigned global:** receives a call result logically shifted right eighteen.

Their declarations do not independently establish all widths or independence. Overlapping storage and aliasing remain possible.

### Entry calls and input-derived halfword stores

Four indirect calls precede the first explicit store. The first receives twice the third input’s numerical address and the incoming 32-bit value shifted left four. The third receives twice that address in both represented argument positions. The second and fourth have no explicit arguments.

The first four halfword stores are ordered as follows:

| Destination | Payload before narrowing |
|---|---|
| Twice the input address | Fourth input |
| Input address | Incoming signed halfword shifted left five |
| 128 times the input address | Fourth input |
| 64 times the input address | Incoming signed halfword shifted left five |

Three further pairs write the fourth input at the 128-times destination and the low sixteen bits of the input address shifted left seven at the 64-times destination.

Four final pairs write zero at the 128-times destination and the same retained pointer-derived halfword at the 64-times destination.

These are separately represented stores. Volatile access semantics and external observability are not established. Coalescing cannot be justified merely from equal final contents when the applicable memory model, aliasing, or device behavior makes individual accesses significant.

### Three early address snapshots

The early-address global is read three separate times before the first of six halfword clears:

| Read | Use |
|---|---|
| First | Retained for the final four destinations |
| Second | Multiplied by 32 for the second destination |
| Third | Multiplied by 64 for the first destination |

The six zero-halfword stores then target, in order:

1. Third snapshot multiplied by 64.
2. Second snapshot multiplied by 32.
3. First snapshot multiplied by 1,048,576.
4. First snapshot multiplied by 524,288.
5. First snapshot multiplied by 1,048,576.
6. First snapshot multiplied by 524,288.

No explicit call intervenes among these reads and stores. The representation nevertheless contains three reads, not one retained snapshot. Equality of their values is not an established property; neither is external observability of each read.

### Global clearing and dependency-result propagation

Subsequent stages repeatedly clear the repeated-clear global and invoke dependencies with zeros, retained values, and previous results.

Represented dataflow includes a result passed both directly and shifted left eight, a result repeated in two argument positions, separate low and high halves of 64-bit results, and high halves shifted left nineteen, sixteen, or two.

No result is validated before use. A global clear establishes an assignment at that point, not a guarantee that intervening dependencies leave the storage unchanged.

### Call-derived halfword destinations

A substantial middle region forms bases from 32-bit result portions, commonly shifted left sixteen. Halfword destinations include:

- Twice a derived base.
- The base itself.
- The base plus its low twenty-four bits logically shifted right fourteen.
- 256 times the base.
- The 256-times address plus a subsequent call result.

Payloads include zero, narrowed shifts of a base, retained halfwords, and a field formed by masking to thirty bits, shifting right twenty, shifting left fifteen, and narrowing to sixteen bits.

These relationships describe absolute addresses, not adjacent structure members. Under the bit-vector assumption, a base produced by a left-sixteen shift has sixteen zero low bits. Narrowing that base, or a further left shift of it, may yield zero without making its destination accessible.

Later operations use both such a base and a smaller address formed from its low twenty-four bits shifted right eight. Further repeated clears target large multiples of the base’s upper sixteen bits.

### Zero-address stores and additional register results

A later region explicitly reduces its relevant address and payload operands to zero. Twelve consecutive zero-halfword stores at address zero are separately represented, with no intervening explicit call or read.

These are not guarded null-pointer cases. If the environment rejects the first access, later stores need not occur. If address zero is writable or device-mapped, individual stores may matter according to that environment; the representation alone does not establish twelve external transactions.

Subsequent calls produce a pointer-like result used for a clear at twice its numerical address followed by a clear at the address itself.

Four later call sequences expose additional register results used similarly. The first three each precede two clear pairs; the fourth precedes one pair. The calling convention governing these additional results is unresolved.

### Byte-selected destinations and computed word state

A recurring pattern reads an unsigned selector byte and writes a byte at the selector’s numerical value plus 0x11. These destinations range from 0x11 through 0x110 inclusive. The selector access is one byte, not a pointer-width load.

Selector addresses include scaled cursors plus one, addresses derived from earlier selectors, and call-derived addresses. The region uses varied scaling, including factors of two, four, sixteen, 64, 128, 1,024, and 2,048. No common array layout, traversal length, or bounds guarantee is established.

Payloads include zero, shifted call results, low bytes of word reads, and logically right-shifted fields.

Each required source read precedes its resulting store. Where a single store requires both a selector read and a word-payload read without separately sequencing them, their relative read order is unresolved.

Calls often separate a byte write from a later clear. A selector may be read again afterward, so the clear need not target the earlier destination. Dependencies must not be assumed to preserve selector memory.

Interleaved word transfers frequently use scaled destinations plus 0x14 and retain payloads across calls. These offsets establish numerical relationships and access widths, not validated object layouts.

### First later retained-state snapshot

The retained-state global is initially assigned zero before the long byte-and-word region.

Much later, immediately after a computed word store carrying a masked-and-shifted field, the global is read again. This **first later snapshot** is retained across unknown calls. Its value shifted left five becomes a word payload at a call-derived destination scaled by four plus 0x14.

The payload derives from that snapshot, not a fresh global read at the eventual store. The initial zero assignment does not establish that this later snapshot is zero.

### Direct byte writes, descriptors, and the first two 0x44 reads

Later operations include byte pairs at calculated base-plus-0x11 and base-plus-one destinations.

At another retained base, a word is read and shifted left ten. Byte value 8 is then stored at that base plus 0x11. A **first explicit word read at fixed address 0x44** supplies the second argument of the immediately following call.

Five calls occur before byte value 5 is stored at the same retained base plus 0x11. A **second explicit word read at fixed address 0x44** supplies the second argument of the next call. The intervening calls and store prevent treating these as one retained value.

Subsequent descriptor-like accesses read words at a calculated base and base plus four; base plus twelve is formed as a call argument. The second word supplies byte payloads and shifted arguments. These offsets do not establish a descriptor type, allocation size, or ownership rule.

An earlier direct read of the global selector also occurs within the long transfer region. It selects a clear destination and contributes to later arguments and selector calculations. It is distinct from the two late selector reads below.

### Second retained-state snapshot and separate late selectors

After additional transfers, the retained-state global is explicitly cleared again. Five calls follow, then a zero word is stored at a call-derived address scaled by four plus 0x14. Only then is the retained-state global read afresh.

This **second later snapshot** is retained across calls and supplies:

- A low-byte store payload.
- A left-two-shifted call argument.
- A logical right-six-shifted call argument.
- A later byte payload obtained by logical right shift twenty-two.

The two byte destinations use separate reads of the global selector:

| Selector snapshot | Use |
|---|---|
| First late read | Low-byte payload destination, selector plus 0x11 |
| Second late read, after intervening calls | Right-twenty-two-shifted payload destination, selector plus 0x11 |

The second selector snapshot is retained across further calls and multiplied by 64 to obtain a word-read address. The loaded word is then written at four times its own numerical value plus 0x14, with that same word as payload.

Only after this store is the retained-state global read again. This **fresh address snapshot** is multiplied by 33,554,432 and retained across five calls. Adding 0x14 determines a later word-store destination. Its payload remains the previously loaded word.

Thus the retained-state payload, both selector snapshots, and fresh address snapshot are distinct inputs. Earlier clears establish neither zero values nor equality among them.

### Third fixed read and computed-plus-0x44 read

After further transfers and calls, a **third explicit word read at fixed address 0x44** supplies a word store at eight times a call result plus 0x14.

That same call result, masked to thirty bits and logically shifted right twenty, produces a retained offset. After five more calls, a word is read at that offset plus 0x44 and copied to another call-derived destination scaled by four plus 0x14.

The computed-address read is separate from the third fixed-address read. Its offset ranges from zero through 0x3FF. A zero offset makes the address equal 0x44, but does not merge the two reads or their timing.

### Final state and terminal loop

A call result logically shifted right eighteen is assigned to the final-assigned global. The retained shifted value is at most 0x3FFF, so its subsequent logical right-nineteen shift yields zero. Dependencies may later change the global.

Further computed word stores include a selector-derived payload written through an additional register-derived address and zero or retained scaled values written at computed-plus-0x14 destinations.

Immediately before the loop, a fresh selector byte is read at address one. The low byte of a call result shifted left two is stored at that selector plus 0x11.

Each loop iteration contains:

- Five indirect calls before a fresh selector-byte read at address one.
- A byte store at that fresh selector plus 0x11.
- Five further indirect calls.
- Recalculation of the next leading argument from the last result shifted left two.

The first loop store carries bits 22–29 of the retained 32-bit pre-loop payload. That retained payload is then explicitly set to zero; subsequent loop stores carry zero.

The leading call argument is recomputed from the last call result shifted left two and may vary. Identical dependency results can instead produce an unchanged argument across iterations.

There is no exit condition. Fresh selectors may choose different destinations, but destination variation is not required.

## Side effects

Explicit effects include byte, halfword, and word stores at input-derived, global-derived, call-derived, low, and zero addresses, together with repeated global assignments.

Repeated accesses remain separate in the supplied representation. Whether they constitute individually observable effects depends on the executable memory model, storage mapping, aliasing, and device behavior. Volatility, atomicity, barriers, concurrency safety, interrupt behavior, and reentrancy are not established.

No transaction or restoration guarantee appears. Failure after earlier writes may leave partial state changes.

No visible operation independently establishes allocation or release. Dependencies may allocate, retain, transfer, modify, or release memory.

## Dependencies

**F-unresolved-01** denotes the unresolved indirect dependency set. It does not imply that all call sites invoke one implementation.

Calls have varying represented argument counts. Results are consumed as 32-bit quantities, low and high portions of 64-bit quantities, additional register results, or no explicit result.

Dependency identities, calling conventions, clobbers, memory effects, ownership rules, error conventions, and return guarantees remain **documented_only**. Calls without explicit arguments may consume implicit execution state.

## Acceptance examples

These are conditional static expectations, not executed tests. They assume reached dependencies return and required accesses succeed.

1. **Initial stores.** With input address 0x1000, fourth input 0x1234, and incoming signed halfword three, the first four halfword stores target 0x2000, 0x1000, 0x80000, and 0x40000, carrying 0x1234, 0x0060, 0x1234, and 0x0060.

2. **Three early snapshots.** If the ordered global reads yield 1, 2, and 3, the six clear destinations are 0xC0, 0x40, 0x100000, 0x80000, 0x100000, and 0x80000.

3. **Retained payload.** If the first later retained-state snapshot is three, its eventual shifted word payload is 0x60 under the bit-vector assumption, even if dependencies subsequently change the global.

4. **Late selectors.** If the second later retained-state snapshot is 0x00C000AB and the late selector reads yield 0x20 and 0x30, the byte stores target 0x31 and 0x41 with payloads 0xAB and 0x03. The later selector-derived word read uses address 0xC00.

5. **Fresh address snapshot.** If the further retained-state read yields two, the eventual destination is 0x04000014 under bit-vector arithmetic. The payload still comes from the earlier selector-derived word read.

6. **Independent fixed reads.** Values 0x11111111 and 0x22222222 from the first two reads at 0x44 become different call arguments. A third value, 0x33333333, supplies the later word store. The subsequent computed-plus-0x44 read remains independent.

7. **Byte-selection boundary.** Selector byte 0xFF selects destination 0x110. A changed selector can make a later clear target another address.

8. **Zero-address rejection.** Rejection of the first zero-address halfword store prevents guaranteed progress through the remaining eleven. No recovery is represented.

9. **Repeated-access significance.** The early repeated writes remain separate in the representation. An environment exposing individual device writes may distinguish them; an ordinary-memory final-state check alone does not establish their external access count.

10. **Terminal transition.** Retained pre-loop payload 0x00C00000 produces first-loop byte 0x03, followed by zero payloads. If every iteration’s final dependency returns the same 32-bit value, the recomputed leading argument can remain constant. Neither case introduces normal completion.

## Uncertainties

The following remain **documented_only**:

- Exact executable boundary, signature, and implicit execution inputs.
- Dependency interfaces and additional-register conventions.
- Global widths, overlap, and aliasing.
- Endianness, alignment restrictions, faults, and storage mapping.
- Signed arithmetic and pointer-conversion semantics.
- Volatile semantics and external observability of individual accesses.
- Dependency preservation, ownership, and return behavior.
- Effects of omitted regions annotated as unreachable.
- Higher-level initialization, reset, device, or service intent.

No runtime tests have been performed.

## Evidence

Established evidence is limited to the supplied static representation: access widths, separately represented reads and writes, retained dataflow, narrowing, indirect calls, numerical result splitting, and the unconditional terminal loop.

The three early global reads, distinct retained-state snapshots, separate late selector reads, and three fixed-address 0x44 reads are individually represented. They are not inferred from storage names or assumed dependency preservation.

The terminal argument is explicitly recomputed from a dependency result; continued variation is not established. Repeated stores are explicitly represented; volatile semantics and external observability are not established.

Annotations about omitted unreachable regions and overlapping global symbols identify limitations rather than independently validating executable behavior. No executable trace or dependency implementation was available.
