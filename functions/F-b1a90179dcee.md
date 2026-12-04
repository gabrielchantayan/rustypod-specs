<!-- Trusted provenance: F-b1a90179dcee; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b1a90179dcee

## Purpose

F-b1a90179dcee performs an ordered sequence of indirect calls and memory accesses, then enters an unconditional loop with no visible return path.

Its established effects include 16-bit stores to numerically constructed addresses, byte-selected 8-bit writes, 32-bit state-field updates, explicit shared-storage clears, and repeated reads of shared or fixed-address inputs. Preserving only final memory values is insufficient: repeated accesses and intervening calls are part of the represented behavior.

**Inferred intent:** Portions resemble initialization or low-level state programming. No device protocol, reset semantics, application object model, or useful application-level result is established.

This contract describes static evidence only. Successful execution depends on unavailable calling-convention, dependency, and memory-map information.

## Interface

### Explicit arguments

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit quantity | No explicit use in the visible body. |
| Second | 32-bit quantity | No explicit use in the visible body. |
| Third | Address represented as a pointer to a signed 16-bit element | Direct store destination and numeric operand for derived addresses and call arguments. |
| Fourth | 16-bit quantity | Repeated payload in the initial stores. |

Let **P** denote the third argument’s numeric address. Multiplying P constructs numeric addresses; it does not establish conventional array indexing or permission to access the resulting locations.

The original 16-bit element at P is not explicitly read before being overwritten.

### Additional entry and dependency results

The explicit arguments do not fully determine execution. The body also consumes:

- An incoming control-address quantity used to construct the first indirect-call target.
- An incoming 32-bit quantity shifted left by four for the initial call.
- An incoming signed 16-bit quantity shifted left by five for initial stores.
- Additional result-channel values exposed after calls, including address-like quantities.
- Results represented as 64 bits whose low and high 32-bit portions are consumed separately.

Availability and interpretation of these machine-state inputs are **documented_only**.

### Result, progress, and preconditions

No return value is represented, and no normal return path is visible. If execution reaches the terminal loop and all subsequent calls and accesses complete, execution continues indefinitely.

Every reached call target must be executable under the actual calling convention. Every reached memory access must be valid for its width, alignment, and permissions. Numeric address zero and other small addresses are accessed without visible validation.

There is no visible error result or recovery contract. A failing access or non-returning dependency may terminate progress after earlier effects have occurred.

## Behavior

### Widths and address interpretation

Explicit memory accesses use 8-, 16-, and 32-bit widths. Narrow writes retain low-order bits rather than saturating. Explicit unsigned right shifts are logical.

Address construction uses represented 32-bit quantities, multiplication, shifts, masks, and addition. Under a 32-bit bit-vector interpretation, overflowing arithmetic retains the low 32 bits. Several expressions instead carry signed types, including signed left shifts; exact executable overflow and pointer-conversion semantics remain **documented_only**. Unbounded mathematical arithmetic is not an equivalent replacement.

The formulas below describe numeric relationships subject to those arithmetic qualifications. Offsets are in bytes.

### Behavioral labels for shared inputs

The following labels distinguish observed storage roles without assigning application semantics or asserting that their storage is disjoint:

| Label | Established role |
|---|---|
| **Early address input** | Read three times to derive the initial six zero-store destinations. |
| **Repeated-clear storage** | Explicitly cleared at five points; access width and overlap are unresolved. |
| **Shared destination input** | Read three times to obtain destinations for later byte writes. Its source width is unresolved. |
| **Twice-cleared word** | Written as a 32-bit zero twice and read three separate times. |
| **Shifted-result word** | Receives a 32-bit unsigned call result shifted right by 18. |

These labels do not imply preservation across calls, ownership, or non-aliasing.

### Initial calls and argument-derived stores

Four indirect calls precede the first explicit memory write:

1. A call receives twice P and the additional incoming 32-bit quantity shifted left by four.
2. A call has no explicit arguments.
3. A call receives twice P in two argument positions.
4. A call has no explicit arguments.

Their memory effects are unknown.

The initial 16-bit writes then occur in this order:

- The fourth argument is written at twice P.
- The narrowed incoming signed value shifted left by five is written at P.
- Eight pairs of stores alternate between 128 times P and 64 times P.

For the 128-fold destination, the first four payloads are the fourth argument and the next four are zero. For the 64-fold destination, the first payload is the narrowed incoming signed value shifted left by five; the remaining seven are the low 16 bits of P shifted left by seven.

All eighteen writes are separate events, including repeated writes of identical values.

### Three early shared reads and six zero stores

The **early address input** is not captured once for the entire group. Three separate represented 32-bit reads occur:

| Capture, in read order | Consumer |
|---|---|
| First capture | Retained for the four large-scale destinations written later. |
| Second capture | Supplies the destination equal to 32 times this capture. |
| Third capture | Supplies the destination equal to 64 times this capture. |

The first capture occurs before the second; the second occurs before the third. The third read supplies the first store’s address.

The six 16-bit zero stores are ordered as follows:

1. At 64 times the **third** capture.
2. At 32 times the **second** capture.
3. At 1,048,576 times the **first** capture.
4. At 524,288 times the **first** capture.
5. Again at 1,048,576 times the **first** capture.
6. Again at 524,288 times the **first** capture.

Equality among the three captures is not established. Externally changing storage can therefore select three different address families even though no dependency call separates these reads.

### Call chains and intermediate 16-bit updates

Repeated-clear storage is cleared between several call chains. An explicit clear establishes only that write event, not the value surviving subsequent calls.

The chains consume zeros, scalar results, shifted results, and split 64-bit results. Some high 32-bit portions become later address operands. Additional result channels also supply addresses; they cannot be discarded merely because a nominal scalar return appears unused.

Several store groups use a working address formed by shifting a result left by 16. Their destinations include:

- Twice the working address.
- The working address itself.
- The working address plus its low 24 bits shifted right by 14.
- 256 times the working address.
- That 256-fold address plus a subsequent scalar call result.

Payloads include zero, narrowed shifts of current working addresses, and values retained from preceding groups. Some writes are separated by calls that supply a later destination component.

Under 32-bit bit-vector arithmetic, a quantity shifted left by 16 has zero low 16 bits. Its further left shifts by eight or ten therefore narrow to zero in a 16-bit store. Another masked-and-shifted payload can retain one bit at position 15. These arithmetic consequences do not establish address validity.

A later group also uses the low 24 bits of a working address shifted right by eight, performs repeated paired stores to doubled and undoubled addresses, and writes zeros to destinations scaled from the working address’s upper 16 bits.

### Explicit zero-address region

After working quantities are explicitly set to zero, several call boundaries receive zero-derived arguments. Twelve subsequent 16-bit stores have destinations that evaluate to numeric address zero in the supplied representation. Their payloads also evaluate to zero.

No null check or alternate branch bypasses these stores. Address zero is not an optional-buffer marker.

After another call chain, two 16-bit zero stores target twice a returned address and then that address itself.

Four following groups use addresses exposed through an additional result channel. The first three each make four zero stores, alternating doubled address and original address twice. The fourth makes one doubled/original pair.

The twice-cleared word receives its first explicit 32-bit zero after these additional-result-channel stores.

### Byte-selected updates and wider fields

A recurring pattern reads an unsigned selector byte, adds 17 to its numeric value, and writes one byte at that numeric address. These destinations range from 17 through 272. They are not necessarily fields within the object containing the selector.

Other groups read a 32-bit source quantity and write only its low byte to a separately selected destination. Later writes sometimes use bits 22 through 29 of a retained unsigned source instead.

The contract preserves these distinctions:

- A selector read precedes its consuming write.
- A selector explicitly reread after calls is fresh.
- A retained selector or payload remains the earlier capture.
- A 32-bit payload read is not replaced by an 8-bit read merely because only its low byte is stored.
- Dependencies between reads and writes are established; every instruction-level order between multiple reads within one expression is not.

Later 32-bit stores commonly target a scaled base plus 20. Scale factors include four, eight, sixteen, and larger values. Some stores are followed by reads at other derived addresses. Similar offsets do not establish one coherent structure layout.

Descriptor-shaped accesses include 32-bit reads at offsets zero and four, and passing an address at offset twelve to dependencies. There are also direct byte writes at offsets one, 17, and 28 from selected bases.

### First shared-destination capture

The **shared destination input** is read three times in total, not once for all later writes.

Its first capture occurs within the long byte-update region, after a dependency chain. A zero byte is written at that capture plus 17.

The retained capture subsequently contributes to call arguments, including a left shift by two, and to a selector-byte read at twice the retained capture plus one. That later byte read is not a second read of the shared destination input.

Unlike destinations selected by an explicitly unsigned byte read, the shared destination input’s destination range cannot be bounded to 17–272 from the supplied evidence.

### First twice-cleared-word capture

The **twice-cleared word** is read three times in total.

Its first capture occurs well after its first zero write and before its second zero write. Immediately before this capture, a separate 32-bit field receives a masked-and-shifted result-derived value.

The capture is retained across dependency calls. A later 32-bit store at four times a call-derived result plus 20 receives the capture shifted left by five.

Neither the earlier clear nor the intervening calls establish that this capture is zero.

### Fixed-address reads at 0x44

Three distinct 32-bit reads target numeric address **0x44**:

| Read | Ordering and consumer |
|---|---|
| First | After a direct byte write of eight at a selected base plus 17; supplies the second argument of the following call. |
| Second | After intervening calls and a direct byte write of five at the same selected base plus 17; supplies the second argument of the following call. |
| Third | Much later, after the second twice-cleared-word region; supplies a 32-bit store at eight times a fresh unsigned call result plus 20. |

The eight and five writes are observable intermediate states. The first two fixed-address reads occur after their respective byte writes; intervening calls separate the reads. No read may be replaced with a constant or a preserved earlier capture.

The third fixed-address read is distinct from the subsequent 32-bit read at a **computed address ending in an added offset of 0x44**. For that subsequent read:

- A prior unsigned call result is masked to its low 30 bits and shifted right by 20.
- The resulting quantity is retained across calls.
- A 32-bit value is read at that quantity plus 0x44.
- That value is written at four times a later call result plus 20.

The computed source address ranges from 0x44 through 0x443 under the represented unsigned arithmetic. It can equal 0x44, but it remains a separate read event.

### Second clear and remaining shared captures

Later, the twice-cleared word receives its second explicit 32-bit zero. A dependency chain follows, then a separate 32-bit field is cleared.

The **second twice-cleared-word capture** occurs after that field clear and before another dependency chain. It is retained for:

- A byte write of its low eight bits.
- Call arguments containing a left shift by two and an unsigned right shift by six.
- A later byte write containing its bits 22 through 29.

The two byte destinations come from separate shared-input reads:

1. The **second shared-destination capture** occurs after the call chain following the word capture. Its value plus 17 receives the word capture’s low byte.
2. Further dependencies execute.
3. The **third shared-destination capture** is read freshly. Its value plus 17 receives bits 22 through 29 of the same retained word capture.

The second destination capture is not reused for the third write.

After further calls, the retained **third shared-destination capture** is multiplied by 64 to select a 32-bit source read. Let the resulting source value be **V**. A 32-bit store writes V at four times V plus 20.

The **third twice-cleared-word capture** then occurs, before another dependency chain. It is multiplied by 33,554,432 to construct a destination base. After those calls, V is written as 32 bits at that retained base plus 20.

Thus the third word read constructs an address, whereas the second supplies payloads and call arguments. Neither can be replaced by the second explicit zero assignment.

### Final state updates and terminal loop

A later unsigned call result is shifted right by 18 and written to the shifted-result word. At that write, the payload lies between zero and 16,383. Subsequent calls need not preserve it.

Further operations include fresh selector reads from numeric address one, zero-valued byte writes selected by those reads, and 32-bit field stores using call-derived addresses or additional result-channel values.

Immediately before the terminal loop, a call-derived 32-bit quantity is shifted left by two. Its low byte is written to a destination selected by a fresh unsigned byte read at numeric address one, plus 17.

Each loop iteration:

- Executes an indirect-call chain.
- Rereads the selector byte at numeric address one.
- Writes one byte at that fresh selector plus 17.
- Executes another indirect-call chain that determines a next-iteration argument.

The first loop-body payload is bits 22 through 29 of the retained initial shifted quantity. At the end of that iteration, the payload-producing retained quantity is set to zero. Every later explicit loop-body byte payload is therefore zero.

The call-derived next-iteration argument continues to be refreshed. Zero byte payloads do not make the loop inert.

## Side effects

All explicit reads, writes, and call boundaries contribute to the execution prefix. Updates are not transactional. Repeated writes may matter through aliasing, mapped I/O, concurrent observation, or dependency behavior.

No complete final-state guarantee exists: there is no visible normal completion, and dependencies or overlapping writes may alter shared storage.

No direct allocation, release, ownership transfer, or lifetime extension is established. Using returned or additional-channel addresses does not prove allocation or ownership.

There is no visible validation, rollback, cleanup, exception handling, or explicit error reporting. Reentrancy, synchronization, thread safety, and interrupt safety are **documented_only**.

## Dependencies

All visible calls are indirect. The supplied mapping identifies F-b1a90179dcee but provides no opaque IDs for reached callees. Their identities and individual contracts are therefore **documented_only**; assigning function IDs would invent provenance.

Observed dependency requirements include entry-state-derived targets, numerically constructed targets, consumed scalar results, consumed split 64-bit results, and additional result channels used as addresses or arithmetic operands.

Repeated call shapes do not prove identical callees. No dependency is established to preserve globals, preserve addressed memory, allocate, release, or return successfully.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

1. **Initial stores.** If the first four calls return and destinations are valid, the first explicit store writes the fourth argument at twice P. The next writes the narrowed incoming signed quantity shifted left by five at P.

2. **Three early captures.** If the early address input yields two, three, and five in read order, the six zero-store destinations are 320, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576. Reusing the first capture for all six changes behavior.

3. **Repeated writes.** If the initial 128-fold destination is an observable register, it receives four fourth-argument writes followed by four zero writes, interleaved with the 64-fold writes. A final zero alone is insufficient.

4. **Fixed-address mutation.** If the first two reads at 0x44 return different words, the calls after the byte writes of eight and five receive those respective words. The second call must not receive a cached first value.

5. **Fixed versus computed source.** If the retained masked-and-shifted address quantity is three, the later computed word read targets 0x47, not 0x44.

6. **Fresh shared destinations.** If the second and third shared-destination captures are three and nine, their corresponding byte destinations are 20 and 26. Both payloads still derive from the same second twice-cleared-word capture.

7. **Post-clear mutation.** If dependencies change the twice-cleared word after its second clear, its second read consumes the changed value. If it changes again before the third read, the scaled destination uses that newer capture.

8. **Narrowing.** A retained word of 0x123456AB contributes 0xAB to a low-byte write, not four bytes and not a saturated value.

9. **Zero-address failure.** If address zero is unwritable, reaching the twelve-store zero-address group does not promise progress beyond the first invalid access.

10. **Loop transition.** If all later calls return and accesses succeed, execution continues indefinitely. The first loop-body byte may be nonzero; subsequent loop-body bytes are zero, with fresh selector reads and continuing calls.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and additional incoming machine-state meanings.
- Dependency identities, side effects, ownership behavior, and non-return behavior.
- Executable signed-overflow, signed-shift, and numeric-address conversion semantics.
- Endianness, alignment, permissions, and mapped-I/O behavior.
- Source width and extension behavior of the shared destination input.
- Width and overlap of repeated-clear storage; possible aliasing among shared roles.
- Exact instruction-level ordering of reads combined within expressions.
- Fidelity of unusual derived addresses and zero-address accesses to executable behavior.
- Application-level meaning of descriptor-shaped storage and shared fields.

The labels distinguish dataflow roles, not proven physical separation. Initialization or device-programming intent remains inference.

## Evidence

Established claims derive from the supplied static body: represented widths, separate read occurrences, read-to-consumer relationships, explicit store order, call boundaries, split results, additional result channels, and the unconditional terminal loop.

The supplied comments report removed unreachable regions and overlapping global symbols. These reports limit completeness and storage interpretation; they do not establish omitted behavior.

No dependency implementations, runtime traces, target memory map, or executable arithmetic confirmation were provided. **No runtime tests have been performed.**
