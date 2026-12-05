<!-- Trusted provenance: F-c15facb9d0f1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c15facb9d0f1

## Purpose

F-c15facb9d0f1 performs a long sequence of indirect calls and memory accesses, followed by an unconditional loop containing additional calls and byte writes. The supplied static representation establishes no normal completion or success result.

An initialization or device-control purpose is **inferred intent** only. Repeated clearing, narrow writes, and calls between writes do not establish a particular device, protocol, or application operation.

This contract distinguishes:

- **Established static evidence:** represented access widths, ordering, calculations, and data dependencies.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which the supplied material does not establish a safe executable contract.

The function depends on unrecovered entry state and indirect dependencies without supplied contracts. Its behavior is therefore conditional on those prerequisites and on the memory environment.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use is visible. |
| Second argument | 32-bit opaque value | No explicit use is visible. |
| Third argument | Address used with 32-bit arithmetic; nominally points to a signed 16-bit element | Supplies direct and numerically scaled write addresses. |
| Fourth argument | 16-bit opaque value | Supplies repeated initial halfword payloads. |

The third argument is not established to identify an array, record, or owned allocation. Multiplying its numeric address by 2, 64, or 128 produces absolute addresses, not ordinary element offsets.

### Additional entry state

The represented execution also requires:

- A control/address value locating the first indirect target.
- A 32-bit value shifted left by four for the first call.
- A signed 16-bit value shifted left by five for initial stores.

Their origins and calling convention are **documented_only**. The four explicit arguments alone do not establish a sufficient invocation contract.

### Output and termination

No explicit return value is represented. If execution reaches the final loop, every reached access succeeds, and every dependency returns, execution continues indefinitely.

A dependency that does not return, an access fault, or environmental interruption can stop progress. None is represented as successful completion.

### Widths and arithmetic

Addresses and most intermediate values are represented as 32 bits. Accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some call results are represented as 64 bits and consumed as separate low and high 32-bit portions.

Address formulas below use 32-bit bit-vector arithmetic: additions, multiplications, and left shifts retain the low 32 bits. Byte and halfword stores retain the low 8 or 16 bits. This convention describes the represented width effects; it does not claim that equivalent signed expressions in a high-level language have defined overflow behavior.

Explicit unsigned right shifts introduce zeros. The instruction-level treatment of the signed 16-bit entry value’s promotion and left shift remains **documented_only**.

Byte order, alignment requirements, and access-fault handling are unresolved.

## Behavior

### Execution conditions and ordering

Progress requires valid executable indirect targets and suitable memory mappings for every reached access. No explicit null, bounds, alignment, or pointer-validity checks are visible.

A writable allocation at the third argument is insufficient by itself: scaled absolute addresses and address zero are also written.

Ordering below concerns the function’s own represented operations. Dependencies can introduce additional effects. A stored zero does not establish the value of a later global read across calls, and repeated reads must not be merged merely because they address the same storage.

### Initial calls and argument-derived stores

Four indirect calls precede the first store. The first receives twice the third argument’s numeric address and the additional 32-bit entry value shifted left by four. The third receives the doubled address in both represented argument positions. The other two calls have no explicit arguments shown; their actual interfaces remain unresolved.

Let **P** denote the third argument’s numeric address, **V** the fourth argument, and **S** the additional signed 16-bit entry value. These are contract notation, not source identifiers.

The initial halfword-write trace is:

| Ordered portion | Effects |
|---|---|
| First pair | V at 2P, then the narrowed value of S shifted left by five at P. |
| Second pair | V at 128P, then the same narrowed shifted S at 64P. |
| Next three pairs | V at 128P, then the low halfword of P shifted left by seven at 64P. |
| Final four pairs | Zero at 128P, then that same address-derived halfword at 64P. |

There are no explicit calls between these stores. Repetition and aliasing are observable: coincident destinations do not remove or reorder writes.

### Three global reads before six clearing stores

A 32-bit integer global supplies addresses for the next six halfword zero stores. There are **three distinct reads before the stores**, with different dependencies:

1. The first read is captured for the last four store addresses.
2. The second read determines the second store address.
3. The third read determines the first store address.

Writing their respective observed values as **A**, **B**, and **C**, the stores occur in this order:

| Store | Destination | Payload |
|---|---|---|
| First | 64C | Zero |
| Second | 32B | Zero |
| Third | 1,048,576A | Zero |
| Fourth | 524,288A | Zero |
| Fifth | 1,048,576A | Zero |
| Sixth | 524,288A | Zero |

No explicit call separates these three reads. Nevertheless, the representation does not establish that they return equal values. The first capture remains the source for all four later addresses even if the global subsequently changes.

### Initial global clearing and call groups

A separate global storage location is then assigned zero. Indirect-call groups pass literal zeros, earlier results, and shifted results. Two further explicit zero assignments to that storage occur before the longer call-derived-address region.

Later, another zero assignment precedes the call groups leading into the twelve zero-address stores described below. A further zero assignment follows those twelve stores.

These are separate writes. Their labels or apparent purpose do not establish a reset protocol, synchronization effect, or preservation across calls.

### Call-derived halfword writes

The next region constructs addresses from dependency results, including high 32-bit portions of represented 64-bit results. Established halfword destinations include:

- Twice a computed base.
- The computed base itself.
- The base plus its low 24 bits shifted right by 14.
- 256 times the base.
- That scaled address plus a separately returned 32-bit value.

The low-24-bit offset ranges from 0 through 1023 and is a byte displacement, not an element count.

Many bases are formed by shifting a 32-bit value left by 16. Their low halfwords are therefore zero. Narrowing those bases, or those bases shifted further left by eight or ten, produces zero halfwords. This does not make their full address values zero or authorize removing their stores.

Another halfword payload is formed by retaining a value’s low 30 bits, shifting right by 20, shifting left by 15, and narrowing to 16 bits. Only one extracted bit survives: the payload is either zero or 32768.

Further effects include halfword writes using a masked-and-shifted address, and repeated doubled-address writes carrying a returned value’s low halfword. Four subsequent zero stores alternate between addresses obtained from a captured base shifted right by 16 and multiplied by 8,388,608 or 4,194,304.

Results used as addresses are not visibly checked.

### Explicit zero-address writes and returned addresses

A later region explicitly sets the relevant captured address values to zero. Intervening calls do not visibly replace those captures. Twelve successive halfword stores consequently target absolute address zero, each with payload zero.

This does not establish that address zero is writable. A fault at any reached access prevents any guarantee about later effects.

Subsequent call groups provide additional addresses:

- One directly returned address receives a zero halfword at twice its numeric value, followed by a zero halfword at the address itself.
- Four later groups consume additional register outputs as addresses.
- The first three of those groups each perform the doubled-address/direct-address pair twice.
- The fourth performs one pair.

The provenance, validity, and ownership of those addresses are **documented_only**.

### Byte selection and word-oriented memory

Much of the remaining straight-line region interleaves calls with byte and word accesses.

A recurring operation reads an unsigned byte from a computed source and treats its numeric value as a destination base. It writes one byte at that base plus 17. These particular destinations range from 17 through 272; no additional table base is represented.

Payloads include low bytes of word reads, shifted call results, zero, and narrowed high-bit fields. Selector reads occur again after calls. Some later selectors are read from a different computed address, rather than simply reloading the original source. A payload write and a later clearing write are not guaranteed to share a destination.

Represented layout fragments include:

| Relative byte displacement | Access or use |
|---|---|
| 0 | Word read. |
| 1 | Byte read or write. |
| 4 | Word read, sometimes narrowed for a byte payload. |
| 12 | Address passed to a dependency from a word-oriented base. |
| 17 | Byte write. |
| 20 | Word read or write. |
| 28 | Byte write in one later sequence. |

These fragments do not establish one common structure. Independently returned and differently scaled bases may alias.

Some writes use a word-derived or global-derived destination base directly, without an unsigned-byte selector. The 17–272 range does not apply to those writes.

### Ordered global captures and reloads

The following neutral descriptions distinguish global roles without asserting that their storage is disjoint.

**Shared word storage.** After the returned-address clearing groups, shared word storage is explicitly assigned zero. Its later reads are distinct:

1. **First capture:** much later, after additional calls and memory accesses, the shared word is read immediately after a call-result-derived word-field store and before another call group. That captured word is retained across the group and later supplies a word payload shifted left by five. It is not reloaded for that payload.
2. **Second clearing and capture:** after further byte-write sequences, the shared word is explicitly cleared again. A five-call group follows, then a call-result-derived word destination receives zero. Only then is the shared word read anew. This second capture supplies a later low-byte payload, shifted dependency arguments, and a later byte payload obtained by shifting right by 22.
3. **Destination capture:** following that second capture’s byte-write sequence and more calls, a word is read from an address derived from a captured global destination base. That word is written to a computed word field. The shared word is then read again, multiplied by 33,554,432, and retained as the base for a later word destination at displacement 20. Calls intervene before that destination is written.

Neither clearing fixes the contents of a later capture. The first capture’s shifted payload, the second capture’s byte payloads, and the third capture’s destination calculation must use their respective observed values.

**Direct byte-destination global.** A separate global value is read at three distinct stages:

1. During the long byte-write region, it is captured and used directly as the base for a zero byte write at displacement 17. After intervening calls, that capture also contributes to shifted arguments and a calculated selector-source address.
2. Much later, after the shared word’s second capture and another call group, the destination global is read anew. Its then-current value supplies the destination base for the low byte of the captured shared word.
3. After additional calls, it is read again. This newest capture supplies the destination for the shared-word capture shifted right by 22 and narrowed to a byte. After more calls, the same captured destination value, multiplied by 64, supplies a word-read address.

These three accesses are global reloads, not reuse of one earlier destination capture. The global’s declared storage width is not established by the supplied material; its values are consumed in 32-bit calculations.

**Shift-result global.** Near the end, a dependency result is shifted unsigned right by 18 and stored in another global. The captured shifted value ranges from 0 through 16383. A subsequent unsigned right shift of that same capture by 19 is necessarily zero, irrespective of later changes to the global.

### Mutable word reads at absolute address 68

The word at absolute address 68 is memory, not an established constant. Its accesses are distinct:

- A direct byte field first receives 8. The word at address 68 is then read as an argument to a dependency invocation.
- Following that invocation and additional calls, the field receives 5. Address 68 is read again for a second dependency invocation.
- Much later, address 68 is read a third time and its current word is copied to a computed word destination.

The three reads may observe different values. Calls and other effects separate them.

After the third read, further calls precede another word copy whose source is **a calculated address plus 68**. That calculated component is obtained by retaining a dependency result’s low 30 bits and shifting right by 20, giving a range of 0 through 1023. This is a separate read, not reuse of the earlier absolute-address word. Its source can numerically equal 68 when the calculated component is zero.

### Final nonterminating phase

Before loop entry, an unsigned byte is read from absolute address 1. The low byte of a captured call-derived value is written at that selector plus 17.

Each loop iteration then performs:

- Five indirect calls, including arguments derived from captured values and the previous selector.
- A fresh unsigned-byte read from absolute address 1.
- A byte write at the newly read selector plus 17.
- Five further indirect calls.
- Capture of a new shifted call result for the next iteration.

The first in-loop payload consists of bits 22 through 29 of the pre-loop captured value. At the iteration’s end, the capture supplying this high-field payload is explicitly set to zero. Every subsequent in-loop payload is therefore zero.

The separately updated call argument remains call-derived. Zero payloads do not eliminate selector reads, calls, or writes. No loop exit is represented.

## Side effects

Direct effects include repeated halfword writes, byte-selected and directly addressed byte writes, word reads and writes, global accesses, and indefinitely repeated indirect calls.

Repeated accesses are distinct effects, including reads without intervening calls. Aliasing can cause earlier stores to affect later reads. The supplied material warns that global storage overlaps smaller symbols; descriptive global roles must not be assumed disjoint.

No allocation, release, ownership transfer, lock, barrier, or error-reporting operation is explicitly identifiable. This does not establish their absence inside dependencies.

There is no established ownership transfer for arguments or returned addresses, and no guarantee that dependencies preserve, retain, or release referenced storage.

No rollback or recovery path is visible. A fault, nonreturning call, or interruption can leave only a completed prefix of effects.

## Dependencies

The only supplied opaque function identity is F-c15facb9d0f1. External indirect targets have no supplied opaque IDs or contracts; their identities remain **documented_only** rather than being invented.

Established interactions include passing scalars, zeros, computed addresses, and shifted captures; consuming word results; splitting represented 64-bit results; and consuming additional register outputs beyond the recovered signature.

Similar target-construction patterns do not establish common dependency identity. No dependency may be assumed to preserve globals, selectors, memory permissions, or ownership. Actual argument conventions, side effects, faults, and nonreturning behavior remain unresolved.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Three-read clearing trace.** If the first, second, and third reads of the clearing-address global observe 1, 2, and 3, the six destinations are respectively 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Deriving all six from any single observation is not equivalent.

2. **Initial narrowing.** If S is 2048, multiplication by 32 produces 65536 mathematically; the stored halfword is zero.

3. **Aliased repetition.** If P is zero and address zero accepts halfword writes, the initial destinations coincide. Every represented write still occurs in order. This is not successful null-pointer handling.

4. **Literal zero-address region.** If that region is reached, twelve halfword zero stores target address zero. Redirecting them to an allocated substitute changes the behavior.

5. **Mutable address-68 word.** If the two dependency-argument reads observe 11 and 22, and the much later copying read observes 33, those respective values must be consumed. A later calculated-source read at 68 plus an offset observes memory separately.

6. **Captured shared-word payload.** If the first shared-word capture observes 3 and calls subsequently change the global to 9, its later shifted word payload is 96, not 288.

7. **Reload after clearing.** If the second shared-word clearing is followed by calls that change it to hexadecimal 00400007, the subsequent capture supplies low-byte payload 7 and right-shifted-by-22 byte payload 1, subject to completion of the intervening operations.

8. **Destination-global reloads.** If the two late destination-global reads observe 100 and 200, their byte destinations are 117 and 217. The later word read derived from the second capture uses address 12800.

9. **Late shared-word address capture.** If the late shared-word read observes 1, its retained destination is address 33,554,452 after adding displacement 20. A subsequent global change does not replace that capture.

10. **Loop continuation.** If address 1 always contains 3 and dependencies return, the recurring byte destination is 20. Payloads are zero from the second iteration onward, but calls and reads continue.

## Uncertainties

The following remain **documented_only**:

- Complete entry-state requirements, calling convention, and function-boundary reliability.
- Behavior omitted from the supplied representation.
- Dependency identities, signatures, result conventions, and additional register outputs.
- Global declaration widths where unspecified, overlap details, and volatile or externally changing behavior.
- Byte order, alignment, memory permissions, and fault handling.
- Device, protocol, success, error, and ownership meanings.
- Real-environment reachability of the final loop.
- Exact instruction semantics where the representation uses signed shifts or overflow-sensitive expressions.

These unknowns do not justify merging reads, assuming global preservation, treating mutable memory as constant, or replacing invalid-looking addresses with safer alternatives.

## Evidence

This contract uses only the supplied static representation. Evidence includes explicit access widths, three separate clearing-address global reads, ordered global captures and reloads, three separate absolute-address-68 word reads, the later calculated-source read, repeated narrow stores, dependency boundaries, and the unconditional final loop.

Warnings about omitted regions and overlapping storage limit a complete executable interpretation. Application purpose remains inferred rather than established.

No external dependency resolution, runtime execution, or runtime tests have been performed. All acceptance examples are conditional static deductions.
