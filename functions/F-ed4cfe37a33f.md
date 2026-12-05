<!-- Trusted provenance: F-ed4cfe37a33f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ed4cfe37a33f

## Purpose

F-ed4cfe37a33f performs a long, ordered sequence of indirect calls and direct memory accesses, then enters an unconditional repeating call-and-write cycle.

Its behavior depends on declared arguments, incoming machine state, shared storage, dependency results, and reads from numerically derived addresses. It is not established as a conventional transformation of its four declared arguments.

**Inferred intent:** the clearing operations and final repetition suggest initialization followed by persistent servicing. No device, protocol, resource type, or application-level purpose is established.

This contract describes static evidence only. No runtime tests have been performed.

## Interface

### Declared arguments

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the visible body. |
| Second | 32 bits | No explicit use in the visible body. |
| Third | 32-bit address representation, nominally addressing signed 16-bit storage | Used as a numeric address and as an arithmetic operand for derived addresses and stored values. |
| Fourth | 16 bits | Supplied to repeated initial halfword stores. |

The third argument is not established as an array base, allocation descriptor, or pointer to one isolated object. Its nominal pointed-to type does not bound the access footprint.

For this document, **A** means the third argument’s numeric address, **V** the fourth argument, and **S** an incoming signed 16-bit machine value. These are descriptive symbols, not implementation identifiers.

### Ambient inputs

Additional inputs include:

- An incoming link-related machine value used to derive the first indirect target.
- An incoming machine-register value shifted left by four for the first call.
- S, shifted left by five for early halfword stores.
- Shared values read at multiple distinct stages.
- Ordinary and secondary machine results from indirect calls.
- Unsigned bytes and 32-bit words read from derived addresses.

The declared arguments alone do not determine execution.

### Outputs, termination, and preconditions

No explicit return value is provided. The final cycle has an unconditional back edge and no visible normal exit.

If execution reaches that cycle and every subsequent operation completes, the function does not return normally. Faults, nonreturning dependencies, and external control transfers are not characterized.

Continued execution requires executable indirect targets and permitted memory accesses throughout the reached path. The footprint includes address zero, address one, address 68, scaled argument addresses, dependency-derived addresses, and potentially unaligned word addresses. There is no visible validation. A non-null third argument is neither sufficient nor established as necessary.

## Behavior

### Widths, addressing, and observation rules

The representation uses 32-bit words and addresses, 16-bit halfwords, and 8-bit bytes. Some call results are represented as 64-bit quantities whose lower and upper 32-bit halves are consumed separately.

- Halfword and byte stores retain the low 16 and low 8 bits, respectively.
- Byte-selector reads are unsigned.
- Explicitly unsigned right shifts are logical.
- Numerical address scaling is not indexing relative to a separately preserved base.
- Unsigned 32-bit arithmetic is bounded to 32 bits.
- Signed shifts and multiplications must not be silently replaced with unbounded arithmetic or universally assumed modular arithmetic. Their overflow interpretation is **documented_only**.

Repeated accesses are distinct events, even when they target the same address or write the same value. Aliasing, access-sensitive storage, and dependency effects prevent reducing the contract to final memory contents.

### Initial calls and argument-derived stores

Four indirect calls precede the first direct store. The first receives twice A and the incoming register value shifted left by four. The third receives twice A in both visible argument positions. The second and fourth have no explicit arguments in the representation; that does not establish an empty machine-level interface.

The following halfword stores occur in order:

| Group | Ordered stores |
|---|---|
| Initial pair | V at 2A; then the low halfword of S shifted left by five at A. |
| First scaled pair | V at 128A; then the same ambient-derived halfword at 64A. |
| Next three pairs | V at 128A; then the low halfword of A shifted left by seven at 64A, for each pair. |
| Final four pairs | Zero at 128A; then the same address-derived halfword at 64A, for each pair. |

The object nominally addressed by A is not visibly read before these writes.

### Three shared reads before six clears

An early shared word supplies three separate reads before the first shared-derived clear:

1. The first read is captured for four later large-scale destinations.
2. The second read determines the destination scaled by 32.
3. The third read determines the destination scaled by 64.

The subsequent halfword clears occur in this order:

| Store | Destination source |
|---|---|
| First | 64 times the third read. |
| Second | 32 times the second read. |
| Third | 1,048,576 times the first captured read. |
| Fourth | 524,288 times that first captured read. |
| Fifth | Same destination calculation as the third store. |
| Sixth | Same destination calculation as the fourth store. |

No indirect call intervenes between these three reads. Nevertheless, the evidence contains three read events, not one snapshot supplying all six addresses. Stability of the shared storage is not established.

### Five explicit clears of a shared control location

A separate shared control location receives five explicit zero assignments at distinct stages:

1. Immediately after the six shared-derived halfword clears.
2. After the next four indirect calls, which include calls with four zero arguments and with two zero arguments.
3. After the next eight indirect calls. This group consumes a result shifted left by eight and forwards other dependency results.
4. After the extensive derived-address halfword-writing phase described below, including its trailing scaled clears.
5. After the later group of twelve zero halfword stores at address zero.

These are five write events, not a persistent zero invariant. Calls between them may change this location or overlapping storage.

### Derived-address halfword phase

A substantial phase uses upper 32-bit halves of dependency results to form numeric bases, frequently by shifting left by 16. Calls propagate lower and upper result halves, shifted bases, zeros, and previous results.

Halfword destinations include:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits logically shifted right by 14.
- 256 times the base.
- A dependency-produced displacement plus 256 times the base.

Stored values include zero, truncated shifted addresses, previously captured halfwords, and masked bit selections. A store at twice a base may be followed by another store at that same address with a different value. Both accesses remain observable.

The phase also derives another address from the low 24 bits of a base shifted right by eight, writes halfwords through that address and its double, and performs repeated clears using scales of 8,388,608 and 4,194,304 applied to a base shifted right by 16.

Intervening calls are not assumed to preserve shared storage or addressed memory.

### Literal-zero stores and dependency-derived clears

After the fourth shared-control clear, a call sequence uses intermediates explicitly constructed as zero. The subsequent direct group contains twelve zero halfword stores, all at numeric address zero on the shown data flow.

These are not twelve array elements and are not guarded null accesses.

After the fifth shared-control clear, additional calls supply ordinary or secondary-result addresses. Direct stores repeatedly clear twice such an address and then the address itself. Several groups repeat that pair.

### Byte selectors, direct byte fields, and word fields

A recurring byte-selector operation reads an unsigned byte, adds 17 to its numeric value, and writes one byte at that address. Those immediate destinations range from 17 through 272 inclusive.

Selector-source addresses include scaled quantities plus one. Visible scales include 2, 4, 16, 32, 64, 128, 1,024, 2,048, and larger powers of two. Values written include zero, low bytes of scaled results or word reads, and low bytes of logically shifted quantities.

Selectors are often reread after calls. A later clear need not target the byte written earlier.

Not every byte write uses an unsigned-byte selector:

- Some use a shared address-like value directly, plus 17.
- Some write at offsets one and 17 from a word-derived or scaled base.
- A later pair writes literal 8, then literal 5, at offset 17 from the same captured base, with calls between them.
- Another direct byte store uses offset 28 from a scaled dependency result.

The 17–272 bound does not apply to these direct-address forms.

Word stores frequently use a scaled quantity plus byte offset 20, but scales vary. Individual record-like accesses read words at offsets zero and four and pass an address at offset twelve onward. These observations do not establish a complete structure layout, array length, or ownership model.

### Shared working-state timeline

A second cleared shared location acts as working state. Its direct timeline is distinct from the five-clear control location:

1. **Initial zero assignment.** It receives an expression known to be zero immediately after a dependency-derived halfword-clear pair.
2. **First captured read.** Much later, after substantial selector and word processing, its current value is captured. Intervening calls occur before that captured value, shifted left by five, is written as a word at a dependency-derived address scaled by four plus 20.
3. **Second zero assignment.** Later still, after additional record-derived selector activity, the location is explicitly cleared again.
4. **Second captured read.** Calls follow that clear, then a dependency-derived word field is cleared. The working state is read and captured after that word clear.
5. **Uses of the second capture.** After more calls, its low byte is written at the then-read shared address-like value plus 17. The capture also supplies call arguments shifted left by two and logically right by six. Later, its value logically shifted right by 22 supplies another byte write.
6. **Separate subsequent read.** After the later shared-address processing and a word store described below, the working state is read afresh. This new value, multiplied by 33,554,432, selects a word-store destination with offset 20. The computed destination survives intervening calls before the store.

Neither captured read is established as zero. The final fresh read is not interchangeable with either capture.

### Three reads of the shared selector/address value

Another shared location is used directly as a selector/address value. Its complete storage width and signedness are not supplied; the observed uses consume or convert it into the represented address arithmetic.

There are three distinct reads:

1. **Middle-body read.** Its value selects a direct byte-clear destination at that value plus 17. The captured value subsequently feeds call arguments and a later unsigned-byte selector read at twice the captured value plus one.
2. **First late read.** After the second working-state capture and intervening calls, this shared location is read again. Its current value plus 17 receives the low byte of that captured working-state value.
3. **Second late read.** More calls intervene before a third read. This value is captured, and its value plus 17 receives the low byte of the working-state capture logically shifted right by 22.

After further calls, the **third captured selector/address value**, not a fresh shared read, selects a word read at 64 times that captured value. The word obtained is then stored at four times its own numeric value plus 20.

Only after that word store is the fresh working-state read used to compute the destination scaled by 33,554,432. The word just obtained is later written at that destination plus 20.

These late reads may observe different shared values. No unsigned-byte bound is established for the shared location itself.

### Separate address-68 reads

The word at numeric address 68 participates in separate observable reads:

1. After the direct byte store of literal 8, it is read as an argument to a call that also receives a shifted word-derived value.
2. Following intervening calls and the direct byte store of literal 5, address 68 is read again for another call.
3. Much later, after additional shared-state and selector processing, address 68 is read as the value of a word store at eight times a dependency result plus 20.

The third read is followed by a separate derived-offset word read. An unsigned dependency result is masked to its low 30 bits and logically shifted right by 20. That quantity, ranging from zero through 1,023, is added to address 68. A word read at the resulting address supplies a word store at four times another dependency result plus 20.

Thus the derived read can start at addresses 68 through 1,091, including unaligned addresses. It is neither a guaranteed reread of address 68 nor an indexed, aligned word-table access.

### Late bounded assignment and final cycle

A further shared location receives an unsigned 32-bit result logically shifted right by 18. At that assignment, the value is between zero and 16,383 inclusive. Later calls may change the location.

Before the final cycle, a selector base is explicitly zero. A dependency result is shifted left by two, the byte at address one is read, and the low byte of the shifted result is written at the selected value plus 17. The shifted result is also captured separately.

Each cycle traversal:

- Performs five indirect calls before rereading the unsigned byte at address one.
- Writes a byte at the newly selected value plus 17.
- Performs five more indirect calls and obtains another result shifted left by two.
- Repeats unconditionally.

The first in-cycle byte value is the low byte of the initial capture logically shifted right by 22. At the end of that traversal, the separate capture is explicitly set to zero. Every subsequent corresponding in-cycle write is therefore zero.

Newly obtained shifted results continue feeding calls; they do not replace that separate capture.

## Side effects

Direct side effects include ordered byte, halfword, and word writes; repeated shared-state clears; captured and fresh shared reads; and indefinitely repeated calls and selector writes.

The operation is not atomic. Intermediate states are observable, and no rollback is visible if execution stops. Supplied storage-overlap annotations prevent assuming that separately described shared locations or numeric destinations are disjoint.

No explicit allocation, release, or ownership transfer is established. Passing an address to an indirect dependency does not establish borrowing, retention, consumption, or release. Dependencies may themselves allocate or release resources.

No explicit error result, bounds check, null check, recovery path, or cleanup-on-failure path is visible. Synchronization, reentrancy, interrupt behavior, and memory barriers are **documented_only**.

## Dependencies

F-ed4cfe37a33f is the only supplied opaque function identity. No opaque identity is supplied for an indirect callee; none is invented here.

| Dependency class | Established role | Unresolved behavior |
|---|---|---|
| Initial ambient-target call | Receives address-derived and ambient-register-derived values. | Target identity, signature, effects, return behavior. |
| Staged indirect calls | Receive zeros, shifted quantities, captured values, and earlier results. | Full interface and whether different sites reach the same implementation. |
| Result-producing calls | Supply ordinary results, paired 32-bit halves, or secondary machine results. | Exact calling convention, meaning, and validity guarantees. |
| Final-cycle calls | Separate selector reads and produce subsequent shifted call inputs. | Progress, external effects, and nonreturning behavior. |

No dependency is assumed to preserve globals, preserve addressed memory, or own or release passed storage.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial order:** if the initial calls return and accesses are permitted, V is written at 2A before the ambient-derived halfword is written at A.

2. **Truncation:** if S is 2,048, its shift by five yields 65,536, whose stored low halfword is zero.

3. **Three early shared reads:** if the early shared reads yield 1, 2, and 3 respectively, the six halfword-clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, subject to permitted address arithmetic and access.

4. **Five control clears:** if execution reaches all five stages, five explicit zero assignments occur. A dependency mutation between stages does not eliminate the later clear.

5. **Captured working state:** if the first captured working-state read yields 3 and a later call changes shared storage to 9, the delayed shift-by-five word store uses 96, not 288, provided the represented arithmetic completes.

6. **Fresh destination read:** if the second working-state capture is 4 but the later fresh read is 1, its earlier byte uses derive from 4, while the later word-store destination is 33,554,452.

7. **Late shared-address capture:** if the two late shared-address reads yield 2 and 3, the corresponding direct byte destinations are 19 and 20. The later word-read address is 192, derived from the third read’s captured value.

8. **Independent address-68 reads:** if its three direct reads yield different words, each call or store consumes the value from its own read. Reusing the first word for all three contradicts the observed read events.

9. **Unsigned selector:** a byte-selector value of 255 selects address 272. This bound does not constrain direct shared-address writes.

10. **Final transition:** an initial captured shifted value of hexadecimal 00C00000 produces 3 for the first in-cycle byte write. Subsequent corresponding writes contain zero, while destinations may change.

11. **No normal completion:** if all operations continue completing in the final cycle, a normal return contradicts the visible control flow.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and hardware interpretation.
- Completeness of the declared interface and exact machine calling convention.
- Indirect target identities, signatures, side effects, and termination.
- Whether represented 64-bit results are scalar returns or combined machine results.
- Signed-shift and signed-overflow semantics.
- Endianness, alignment requirements, atomicity, and memory permissions.
- Shared-storage widths and signedness where declarations are absent.
- Complete alias relationships and asynchronous mutation possibilities.
- Ownership, allocation, and release inside dependencies.
- Behavior of regions omitted under unreachable-region annotations.

These unknowns do not authorize inventing validation, stable shared snapshots, cleanup, conventional buffer semantics, or termination.

## Evidence

**Established static evidence:** the supplied body shows the ordered calls and memory accesses, three early shared-word reads, five shared-control clears, distinct working-state captures and fresh read, three shared selector/address reads, separate address-68 reads, explicit truncations, and unconditional final back edge described above.

**Inferred intent:** initialization followed by persistent servicing is plausible, but no domain-specific interpretation is established.

**Evidence limits:** supplied annotations mention overlapping storage and omitted unreachable regions. They are not independent runtime proof. No dependency implementation, executable memory map, runtime trace, or test result was supplied. No runtime tests have been performed.
