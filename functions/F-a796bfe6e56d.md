<!-- Trusted provenance: F-a796bfe6e56d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a796bfe6e56d

## Purpose

F-a796bfe6e56d performs an ordered sequence of indirect calls, shared-storage accesses, and direct memory writes, then enters an unconditional repeating tail. The supplied representation contains no normal return path.

Its established effects include 16-bit writes at numerically transformed addresses, byte writes directed by unsigned-byte selectors, 32-bit memory propagation, and changes to shared storage. Repeated writes and intermediate values are observable parts of the behavior; matching final memory contents alone is insufficient.

**Inferred intent:** some regions resemble initialization, clearing, or device-state sequencing. These interpretations do not establish a reset service, object layout, device protocol, or successful-completion condition.

This is a static behavioral contract for the supplied representation. It does not establish that the represented function boundary, calling convention, or reconstructed arithmetic matches an executable implementation.

## Interface

### Explicit arguments

| Argument | Represented width or form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Pointer to signed 16-bit storage, numerically converted to 32 bits | Supplies direct and transformed write addresses and initial call operands. |
| Fourth | 16-bit opaque value | Supplies repeated initial halfword payloads. |

The third argument is not established to designate an array. Multiplication transforms its numeric address; it does not add an offset to an unchanged base.

### Implicit inputs and call-produced state

Execution also consumes:

- An incoming control-flow-related value used to derive the first indirect-call target.
- An additional 32-bit entry value, shifted left by four for that call.
- An additional signed 16-bit entry value, shifted left by five and narrowed for initial stores.
- Secondary call-produced values used as addresses or arithmetic operands.
- Results represented as 64 bits, subsequently separated into lower and upper 32-bit portions.

The origins and preservation rules of the implicit entry values are unresolved. A conventional invocation supplying only the four explicit arguments is not an established complete calling contract.

### Outputs, preconditions, and failure

There is no explicit returned value or visible handled error result.

A successful execution prefix requires executable indirect-call targets, compatible calling conventions, valid result state, and accessible memory at every reached address with the represented access width. No null, bounds, alignment, or address-validity checks are visible.

If the tail is reached and all subsequent calls return and accesses succeed, execution repeats indefinitely. A dependency may instead fail to return; an access may fault; external interruption may stop execution. None is represented as a handled completion mode.

## Behavior

### Widths and contract notation

Addresses and most integer intermediates are represented as 32 bits. Direct payload widths are 8, 16, and 32 bits. Narrowing retains the destination-width bit pattern.

Unsigned right shifts insert zeros. Consequently:

- A 32-bit unsigned value shifted right by 18 is at most 16,383.
- A value shifted right by 22 is at most 1,023.
- A value already shifted right by 18 becomes zero after a further right shift by 19.
- Retaining the lower 30 bits and shifting right by 20 yields at most 1,023.

Signed left shifts and overflowing signed arithmetic occur in the representation. Their machine-level interpretation is **documented_only** where negative operands or overflow matter. Examples requiring wrapping address arithmetic state that condition explicitly.

The following are specification labels, not source identifiers:

| Label | Meaning |
|---|---|
| A | Numeric third-argument address. |
| V | Fourth argument’s 16-bit pattern. |
| E | Additional signed 16-bit entry value. |
| Shared base | Shared value consumed by three separate early 32-bit reads. |
| Clear slot | Shared location explicitly assigned zero five times. |
| Working slot | Other shared location assigned zero twice and separately read three times. |
| Shared address value | Shared value read three times and consumed as a 32-bit address operand. |
| Low word | 32-bit storage at numeric address 0x44. |
| Bounded-result slot | Shared location assigned an unsigned result shifted right by 18. |

These labels do not establish disjoint storage. Shared-symbol overlap, derived-address aliasing, and access semantics remain unresolved.

### Initial calls and halfword writes

Four indirect calls precede the first direct store:

1. A call receives twice A and the additional 32-bit entry value shifted left by four.
2. A call has no explicit arguments.
3. A call receives twice A in both operand positions.
4. A call has no explicit arguments.

The following 18 direct halfword writes preserve this order:

- V at twice A, then the narrowed result of E shifted left by five at A.
- V at 128A, then the same entry-derived payload at 64A.
- Three pairs of V at 128A followed by the low 16 bits of A shifted left by seven at 64A.
- Four pairs of zero at 128A followed by that same address-derived payload at 64A.

No read of the original halfword at A is visible.

### Three shared-base reads and six clearing writes

The six following halfword clears do **not** share one read.

Before any of these six stores, the function separately:

1. Reads the shared base and retains that first value for the final four destinations.
2. Reads the shared base again and retains the destination calculated as 32 times this second value.
3. Reads the shared base a third time to calculate the first destination, scaled by 64.

The zero writes then target:

| Store order | Destination source |
|---|---|
| 1 | 64 times the third read. |
| 2 | 32 times the second read. |
| 3 | 1,048,576 times the first read. |
| 4 | 524,288 times the first read. |
| 5 | 1,048,576 times the first read. |
| 6 | 524,288 times the first read. |

Equality of the three reads is not established. Volatile, device, or externally changing storage may distinguish them. The first store could also affect shared storage; the later stores nevertheless use their already retained values or destinations, not replacement reads.

### Five explicit clears of the clear slot

The clear slot is assigned zero at five distinct positions:

| Clear | Position and following behavior |
|---|---|
| First | Immediately after the six shared-base-derived stores. A chain begins with four explicit zero arguments, followed by a no-argument call, a two-zero-operand call, and another no-argument call. |
| Second | After that chain. The next chains include four zero arguments, a result shifted left by eight alongside its unshifted value, and later result-dependent operands. |
| Third | After those early result-dependent chains and before the large result-derived halfword region. |
| Fourth | After the result-derived halfword region, including its final repeated high-half-derived clears, and before the zero-operand call region. |
| Fifth | After the twelve explicitly zero-address halfword writes and before the ordinary-result and secondary-result address clears. |

These are five accesses, not one initialization followed by an invariant. Calls and other memory effects occur between them. No explicit read of this slot is visible, but dependencies and aliased direct accesses may observe or change it.

### Result-derived halfword region

Between the third and fourth clear-slot assignments, call chains separate represented 64-bit results into 32-bit portions. Upper portions shifted left by 16 supply several address bases.

Writes use:

- Twice a derived base.
- The base itself.
- The base plus its lower 24 bits shifted right by 14.
- 256 times the base.
- A call-produced offset plus 256 times the base.

Payloads include explicit zeros, retained halfword values from earlier groups, narrowed shifted bases, and a masked field shifted left by 15 before narrowing.

Under wrapping 32-bit bit-vector interpretation, a base produced by a left shift of 16 has a zero low halfword. Several subsequent narrowed shifted payloads are therefore zero. This does not remove their writes or validate their destinations.

The final group additionally writes through a reduced address formed from the lower 24 bits shifted right by eight. A narrowed call result is written at doubled destinations, interleaved with zero writes at an unreduced base. Four final zero writes alternate destinations scaled by 8,388,608 and 4,194,304 from an unsigned high-half-derived value.

### Explicit zero-address and secondary-result writes

Following the fourth clear-slot assignment, retained numeric operands are explicitly set to zero. Calls intervene, but no visible reassignment changes those retained operands before the associated stores.

The function then issues twelve 16-bit zero writes whose represented destinations all reduce to numeric address zero.

Following the fifth clear-slot assignment:

- A result-derived address receives zero at twice the address and then at the address.
- Four later call groups provide address-like secondary results.
- The first three groups each perform four halfword clears, alternating twice the address and the address.
- The fourth performs one such pair.

Address zero is not treated as an optional or empty operation. Its accessibility and effects depend on the execution environment.

### Byte selectors and word propagation

The working slot’s first zero assignment follows the secondary-result halfword groups. A long middle region then alternates indirect-call chains with byte and word accesses.

A recurring byte-write form reads an unsigned byte from a computed address and writes one byte at the selector value plus 17. These particular destinations range from numeric address 17 through 272.

Payloads include zero, low bytes of shifted call results, low bytes of word reads, and narrowed unsigned bit fields. Selector reads occur again after intervening calls. A retained selector and a later fresh selector are not interchangeable.

Many word writes use a calculated base plus 20. Bases involve factors including 4, 8, 16, 128, 512, 1,024, and 4,096. Word reads also supply later addresses and payloads.

Not every byte write uses a byte-sized selector. Some use full-width retained bases. Two groups write identical byte payloads at offsets 17 and 1 from a retained base, in that order. Another direct byte write uses a calculated base plus 28.

Offsets alone do not establish a record layout or an ownership relationship.

### Working-slot accesses and shared-address lifetimes

The working slot has two explicit zero assignments and three separate reads, in this order:

1. **First zero assignment:** immediately after the last secondary-result halfword pair.
2. **First read:** much later, after a word-field write containing a masked-and-scaled call-result field. Its value is retained across intervening call chains, then shifted left by five for a word store at a later result-derived address plus 20. The read is not deferred to that store.
3. **Second zero assignment:** after further word propagation, selector writes, and a selector write carrying a word value shifted right by 22.
4. **Second read:** after a new call chain and a zero word store at a result-derived address plus 20, but before another call chain. This snapshot supplies later byte payloads and call operands.
5. **Third read:** after the shared-address snapshot has supplied a word read and that word has been written to a derived destination. This fresh working-slot value is multiplied by 33,554,432. The resulting destination base is retained across calls for a subsequent word store at base plus 20.

Neither later read is guaranteed to observe zero. Dependencies or aliased accesses can change storage after either assignment.

The shared address value is read at three meaningful positions:

- **First read:** during the earlier long selector sequence, before the working slot’s first read. Its value supplies a byte clear at value plus 17, later call operands, and a retained operand for a subsequent selector-address calculation.
- **Second read:** after the working slot’s second read and intervening calls. It supplies the destination for a byte write carrying the low byte of that working-slot snapshot.
- **Third read:** after further calls. Its value is retained as a snapshot and immediately supplies a byte-write destination at snapshot plus 17; the payload is the earlier working-slot snapshot shifted right by 22 and narrowed.

After the third read’s byte write, more calls intervene. The function then reads a 32-bit word at **64 times that retained shared-address snapshot**. It does not reread the shared address value for this multiplication. The word supplies both a word-store payload and further derived addresses.

Thus the two later byte writes use separate fresh shared-address reads, while the subsequent word read deliberately reuses the third read’s retained value.

### Three low-word accesses

The low word at numeric address 0x44 is read three separate times:

| Read | Ordering and consumer |
|---|---|
| First | After reading and scaling a retained word and writing byte value 8 at a retained base plus 17. The low-word value supplies the middle operand of a three-operand call. |
| Second | After the following call chain and after byte value 5 is written at that same retained base plus 17. This fresh value supplies the second operand of a call whose first operand is a shifted call result. |
| Third | Much later, after the working-slot and shared-address operations described above. This fresh value is stored as 32 bits at eight times a new call result plus 20. |

The first two accesses supply calls; the third supplies a memory write. Calls between them may change the low word.

A following word-propagation step reads at 0x44 plus an unsigned field bounded by 1,023. That is a distinct computed read, not automatically another access to the fixed low word. It aliases address 0x44 only when the field is zero.

### Bounded result and final word writes

Near the tail, an unsigned call result shifted right by 18 is assigned to the bounded-result slot. Calls consume that retained bounded value and shifted forms. A later right shift by 19 is necessarily zero.

Byte selectors at numeric address 1 are reread and used for clears. A second unsigned call result is independently shifted right by 18. A word store through secondary call-produced state carries a previously retained selector byte, zero-extended to 32 bits.

Further word writes propagate zero and scaled call results through derived addresses. No comparison establishes success or failure.

### Unconditional repeating tail

Immediately before the loop, a call result is shifted left by two. The function reads an unsigned byte at numeric address 1, writes the low byte of the shifted result at selector plus 17, and retains the shifted result.

Each iteration contains two five-call chains separated by a selector-directed byte write:

- The first chain begins with the current shifted-result operand and the current selector shifted left by 18.
- After that chain, address 1 is reread and the byte write uses the new selector.
- The second chain begins with the first chain’s final result shifted left by two.
- The second chain’s final result, shifted left by two, supplies the next iteration’s first operand.

The first loop-body byte payload is the initially retained shifted value shifted unsigned right by 22 and narrowed to eight bits. At the end of every iteration, the retained payload source is explicitly set to zero. Later loop-body payloads are therefore zero.

Calls, changing operands, and fresh selector reads continue. The loop has no visible exit.

## Side effects

- Direct memory reads and writes include low-address accesses and repeated 8-, 16-, and 32-bit stores.
- Shared-storage access positions and retained snapshot lifetimes are significant independently of final values.
- Unknown dependencies may mutate globals, memory, address mappings, or ownership state.
- No direct allocation, release, reference-count change, or ownership transfer is established.
- No atomicity, rollback, synchronization, or transaction guarantee is visible.
- Invalid accesses and calls have environment-dependent consequences; no recovery or cleanup path is represented.
- No quiescent final state is guaranteed.

## Dependencies

F-a796bfe6e56d is the only verified opaque function ID supplied. All visible external calls are indirect; their dependency IDs remain **documented_only**.

Repeated target-construction patterns do not establish equal callee identities. No dependency is assumed to preserve globals, retain memory validity, own returned addresses, release memory, or return normally.

An executable dependency contract would require verified identities, argument widths, ordinary and secondary result conventions, memory effects, ownership effects, and return behavior. Unknown identities do not make the visible ordering of surrounding accesses unknown.

## Acceptance examples

These examples are conditional static checks, not executed tests.

1. **Initial payload:** if the initial calls return and accesses are valid, V equal to 0xBEEF requires the first direct halfword store to carry 0xBEEF at twice A.

2. **Distinct shared-base reads:** if the three early reads yield 1, 2, and 3, respectively, the six zero-store addresses are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing one read fails this condition.

3. **Store-induced shared change:** if the first shared-base-derived store changes the shared base through aliasing, the remaining five destinations still use values captured before that store.

4. **Working-slot snapshot:** if its first read yields 7 and an intervening dependency changes the slot to 9, the associated later word payload remains 224 under the represented shift semantics, not 288.

5. **Shared-address snapshot:** if the third shared-address read yields 2 and later calls change that storage to 3, the subsequent snapshot-derived word read targets 128, not 192.

6. **Separate low-word reads:** if the three reads observe 10, 20, and 30, the first two respective calls consume 10 and 20; the later word store carries 30.

7. **Intermediate byte state:** the retained location written with 8 must receive 8 before the intervening calls and the later write of 5. Writing only 5 does not match.

8. **Fresh selector:** selector values 3 and 9 on separate reads direct their respective writes to addresses 20 and 26. Caching the first selector changes behavior.

9. **Zero-address group:** reaching the twelve zero-derived halfword writes requires attempting all twelve accesses. Silently skipping them is not equivalent.

10. **Tail transition:** if the retained initial shifted value is 0x00400000, the first loop-body payload is 1; later loop-body payloads are zero. Continuing calls and selector rereads remain required.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the function boundary and explicit interface.
- Origins and preservation rules of implicit machine state.
- Indirect dependency identities and calling conventions.
- Whether represented 64-bit results are scalar returns or paired state outputs.
- Exact declared widths and overlap relationships of shared symbols, especially the clear slot and shared address value.
- Signed-shift, signed-overflow, and pointer-conversion semantics.
- Endianness, alignment requirements, address mapping, and device behavior.
- Dependency allocation, release, ownership, and non-return behavior.
- Effects of regions not represented in the supplied body.
- Application-level intent.

The representation establishes separate read positions and snapshot reuse. Whether those accesses observe volatile storage or device state is unresolved; that uncertainty does not justify merging them.

## Evidence

**Established static evidence:** the supplied body represents the argument widths, three early shared-base reads, six subsequent clears, five clear-slot assignments, ordered working-slot accesses, three shared-address reads with retained-snapshot reuse, three fixed low-word reads, result-dependent accesses, and unconditional repeating tail described above.

**Inferred intent:** initialization, clearing, device sequencing, and field-oriented propagation are plausible interpretations only.

**Evidence limitations:** embedded comments, warnings, and prior descriptions are untrusted annotations, not independent proof of control flow, layout, or runtime effects. Behavioral claims here are grounded in the supplied operations, subject to the documented uncertainties.

No implementation access, independent execution, or runtime testing was available. No runtime tests have been performed.
