<!-- Trusted provenance: F-1a3de755fc2c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1a3de755fc2c

## Purpose

F-1a3de755fc2c performs ordered indirect calls, initialization writes, call-mediated memory accesses, and shared-state updates, then enters an unconditional repeating call-and-byte-write sequence.

**Established static evidence:** The supplied representation contains explicit 8-bit, 16-bit, and 32-bit accesses, address calculations using numeric pointer values, consumption of multiple call-output channels, and a final loop without a normal exit. No explicit validation, error result, rollback, or normal return is visible.

**Inferred intent:** The early writes resemble initialization and the final loop resembles persistent processing. No device, protocol, object model, reset operation, or privileged service is established.

This contract describes the represented behavior. It does not establish that the complete path can execute successfully in an ordinary hosted address space.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use. |
| Second | Opaque 32-bit value | No explicit body use. |
| Third | Pointer represented as addressing a signed 16-bit quantity | Direct destination and numeric operand for address generation. |
| Fourth | Opaque 16-bit value | Data for early halfword writes. |

Let **P** be the third argument’s numeric address and **V** the fourth argument’s 16-bit bit pattern. These are contract symbols, not implementation identifiers.

Multiplying P scales the numeric address, not an index within an established allocation. A write at 2P is not a write to the next halfword after P.

The first two arguments’ lack of explicit use does not prove irrelevance under the actual calling convention.

### Additional entry context

The visible path also consumes:

- An incoming control-address value used to select the first indirect target.
- An incoming 32-bit value used in an early shifted argument.
- An incoming 16-bit value used as initialization data.
- Additional call-output channels whose signatures are unresolved.

The four explicit arguments therefore do not determine the complete trace.

### Outputs, access requirements, and completion

There is no explicit return value. With returning dependencies, successful accesses, and no external interruption, execution continues indefinitely in the final loop.

Progress requires valid reached call targets and support for every reached access, including low numeric addresses, scaled numeric addresses, and addresses supplied through additional output channels. Required widths are part of the represented accesses; alignment, byte order, mapping, and access permissions are environmental requirements, not checks performed here.

No visible null, bounds, alignment, or region-size check precedes these accesses.

## Behavior

### Widths, arithmetic, and storage terminology

The representation uses 8-bit, 16-bit, 32-bit, and 64-bit quantities. Narrow stores retain the destination width’s low-order bits. Explicit unsigned byte reads produce values from 0 through 255. Unsigned right shifts introduce zeros. Represented 64-bit results are consumed as separate low and high 32-bit components.

Many address expressions involve signed-looking 32-bit shifts or multiplication. Their exact overflow semantics are unresolved. Statements relying on 32-bit wrapping below are conditional on 32-bit bit-vector address arithmetic; they are not claims of portable signed arithmetic.

For shared-access ordering, this contract distinguishes:

- **Seed storage:** the shared 32-bit value evaluated before six early halfword zero stores.
- **Clear storage:** a separate shared location explicitly assigned zero five times.
- **Scratch storage:** a shared location assigned zero twice and read at three later points.
- **Selector storage:** another shared value read three times and used as a numeric base.
- **Reduced-result storage:** the shared destination of a late unsigned right-shift result.
- **Fixed word:** the 32-bit value read at numeric address 68.

These labels distinguish represented accesses, not proven independent allocations. Shared-symbol widths and overlap are not fully established. In particular, a shared value converted to 32 bits is not thereby proven to occupy 32 bits in memory.

### Entry and argument-derived writes

Four indirect calls precede the first explicit write:

- The first receives 2P and the additional incoming 32-bit value shifted left by four.
- The second has no represented explicit arguments.
- The third receives 2P in both represented argument positions.
- The fourth has no represented explicit arguments.

Let **H** be the low 16 bits of the additional incoming 16-bit value shifted left by five, and **Q** the low 16 bits of P shifted left by seven, subject to the arithmetic qualification above.

The first writes are a halfword V at 2P, then a halfword H at P. Eight alternating halfword-write pairs follow, each targeting 128P first and 64P second:

| Pairs | Value at 128P | Value at 64P |
|---|---|---|
| First | V | H |
| Second through fourth | V | Q |
| Fifth through eighth | Zero | Q |

All writes are separate events. Retaining only the final memory image would lose observable repetitions and order. No explicit read of the original halfword at P occurs before these writes.

### Three seed evaluations and six zero writes

Seed storage is evaluated **three times before the first store**, in this order:

1. A 32-bit value is retained for the final four destinations.
2. A fresh evaluation supplies the address scaled by 32.
3. A fresh evaluation supplies the address scaled by 64 for the first store.

The six halfword zero stores then target:

| Store | Address source |
|---|---|
| First | Third evaluation multiplied by 64 |
| Second | Second evaluation multiplied by 32 |
| Third | First, retained evaluation multiplied by 1,048,576 |
| Fourth | Retained evaluation multiplied by 524,288 |
| Fifth | Retained evaluation multiplied by 1,048,576 |
| Sixth | Retained evaluation multiplied by 524,288 |

No call is represented between these evaluations and stores. Nevertheless, the three evaluations must not be specified as one snapshot without an explicit stability assumption. Concurrent change or special memory semantics could distinguish them.

### Five clear-storage assignments

Clear storage has five explicit zero assignments at distinct boundaries:

| Assignment | Observable boundary |
|---|---|
| First | After the six seed-derived halfword zero stores. |
| Second | After four intervening calls: a four-zero-argument call, a no-argument call, a two-zero-argument call, and another no-argument call. |
| Third | After eight further calls that consume returned values and shifted arguments, before the long generated-address halfword phase. |
| Fourth | After that phase’s final scaled-address halfword zero stores, before the explicitly zero-based arithmetic and call phase. |
| Fifth | After the twelve zero-based halfword stores, before the call sequence yielding a directly used halfword address. |

These are writes, not guarantees that clear storage stays zero. Unknown calls, aliasing, or external activity may modify it between assignments.

### Generated-address halfword phase

Between the third and fourth clear-storage assignments, indirect calls repeatedly generate addresses and data. Both halves of represented 64-bit results affect later calls; high components are repeatedly shifted left by 16 to form addresses.

Visible destination forms include:

- Twice a generated address.
- The generated address itself.
- The address plus its low 24 bits shifted right by 14.
- The address multiplied by 256.
- That scaled address plus a returned displacement.

Some halfwords are captured before calls and written afterward. Other halfwords derive from address bits or returned displacement bits. Retained data must survive the intervening calls as represented; shared memory must not be assumed preserved.

Under 32-bit bit-vector arithmetic, addresses formed by shifting left by 16 have zero low 16 bits. Their halfword truncations and several further shifted halfwords are consequently zero. This does not make the addresses zero.

One masked expression selects bits before shifting left by 15 and truncating to a halfword. It can retain information and must not be discarded as necessarily zero.

The phase ends with additional halfword writes using a masked-and-shifted address, the original generated address, and alternating destinations scaled by 8,388,608 and 4,194,304 from its unsigned upper-half extraction. The fourth clear-storage assignment follows.

### Explicitly zero-based phase and additional output channels

The next phase explicitly sets arithmetic intermediates to zero, uses them in calls, and performs **twelve separate halfword zero stores at numeric address zero**. Their destinations follow from local zero values, not a dependency returning null.

After the fifth clear-storage assignment, calls provide an address receiving a halfword zero at twice the address and then directly at the address.

Four further call sequences provide addresses through additional output channels. The first three groups each perform four halfword zero writes, alternating twice-address and direct-address destinations. The fourth performs one such pair.

Immediately after the fourth group, scratch storage receives its **first explicit zero assignment**. This is distinct from all five clear-storage assignments.

### Long byte-write and word-state phase

The following phase interleaves calls, word accesses, and byte writes. An early returned quantity determines a word-zero destination of four times that quantity plus 20.

A recurring byte mechanism reads an unsigned byte at a computed address, then writes one byte at the byte’s numeric value plus 17. For this mechanism only, destinations range from 17 through 272. There is no additional array base.

Computed selector-read addresses include scaled retained quantities plus one. Some recur after calls and are read afresh. Written data includes low bytes of shifted call results, low bytes of word reads, selected upper portions of retained words, and zero.

Word-state operations use destinations such as four times a quantity plus 20 and sixteen times a quantity plus 20. Later reads remain separate accesses even where a preceding store appears related.

During this long phase, selector storage is read for the **first time**. Its value is converted to an unsigned 32-bit quantity and immediately used as the base for a zero byte store at base plus 17. That retained value then supplies dependency arguments; after intervening calls, an unsigned byte is read at twice that retained value plus one for another selector-based zero store. This is not another read of selector storage.

A shared selector value is not established to be an unsigned byte. The 17–272 destination bound does not apply to its direct base-plus-17 writes.

### Retained word data, paired byte writes, and first scratch read

Later operations read word-valued state before call groups, then use the retained data afterward. Two byte-write pairs store the same captured byte first at a base plus 17 and then at that base plus one. Calls separate the two pairs.

A subsequent word store uses the high 32-bit component of a represented 64-bit result to select a destination. **After that word store, scratch storage is read for the first time and retained.**

Calls then intervene before a word store at a newly returned destination receives that captured scratch value shifted left by five. The value is not freshly read at store time. Further calls and word stores occur before another substantial byte-write sequence.

### Flag writes and fixed-word reads

Within that later sequence, a retained word-addressed base is dereferenced and the read value shifted left by ten. A byte at base plus 17 is then set to **8**.

The fixed word at address 68 is freshly read for the following indirect call. Calls intervene; the same base-plus-17 byte is then set to **5**. The fixed word is freshly read again for the call following that second flag store.

The two reads are distinct. Neither may be replaced by the earlier fixed-word value without a preservation assumption covering the intervening calls and accesses.

Further word writes, calls, and byte-selected stores follow. These include reads from adjacent 32-bit positions, a byte at a result-derived address plus 28 receiving the low byte of that derived address, and later writes using retained word data shifted right by 22.

After this later call-mediated byte sequence and its following calls, scratch storage receives its **second explicit zero assignment**.

### Second scratch read, second and third selector reads

Following that zero assignment:

- Calls produce a destination for a word-zero store.
- Scratch storage is then read for the **second time** and captured.
- Further calls return a represented 64-bit result.
- Selector storage is read for the **second time**, as the base of a byte store receiving the captured scratch value’s low byte.

The captured scratch value also supplies shifted dependency arguments, including a left shift by two and an unsigned right shift by six.

After those calls, selector storage is read for the **third time**. A byte at this newly read base plus 17 receives the low byte of the captured scratch value shifted right by 22. This third selector value is retained for a later address calculation.

More calls intervene before a word is read at 64 times that retained selector value. Let **W** denote the resulting word. A word store at 4W plus 20 receives W.

Scratch storage is then read for the **third time**. This fresh value, multiplied by 33,554,432, determines a retained destination base. Calls intervene before W is stored at that base plus 20.

Thus the final scratch read affects a **destination**, not merely stored data. None of the three scratch reads may be merged with another or replaced by either preceding zero assignment.

### Third fixed-word read and distinct computed read

Further calls and byte-selected writes precede a new returned 32-bit quantity. The fixed word at address 68 is read for the **third time**, now as the value of a word store at eight times that returned quantity plus 20.

A retained selector is formed from that returned quantity by masking to its low 30 bits and shifting right by 20. It ranges from 0 through 1,023.

After another call group, a **separate 32-bit read at this selector plus 68** supplies a word store at a newly returned destination. This computed-location read is distinct even when its address happens to equal 68. It is not a reuse of the third fixed-word read.

### Reduced result and final word-state writes

A later 32-bit call result is unsigned-shifted right by 18 and written to reduced-result storage. Its range is 0 through 16,383. Shifting that retained reduced value right by 19 yields zero.

Calls and fresh unsigned-byte reads at numeric address one follow, with zero byte stores at the selected destinations. Another call result is independently shifted right by 18. Subsequent word writes include an additional-output-channel-derived destination receiving a retained selector and returned destinations receiving zero or retained scaled values.

### Persistent final loop

Immediately before loop entry, an unsigned byte is read at numeric address one. A byte at that selector plus 17 receives the low byte of a returned value shifted left by two.

Each iteration contains two groups of five indirect calls, separated by a fresh selector read and byte store:

- The first group begins with the current shifted quantity and the previous selector shifted left by 18.
- Address one is then freshly read as an unsigned byte.
- A byte is stored at the new selector plus 17.
- The second group yields the shifted quantity used by the next iteration.

The first body store receives bits 22 through 29 of the retained pre-loop shifted quantity. At the iteration’s end, the separate retained source for that byte is set to zero. Every subsequent body store therefore writes zero, although its destination may change because address one is reread.

No exit condition is visible.

## Side effects

The access footprint is not bounded to a caller-provided object. Numeric address zero, address one, fixed word storage, scaled addresses, shared values, returned values, and additional output channels all participate.

Calls can observe preceding writes and may alter globals or later-read memory. No preservation, synchronization, reentrancy, or multi-byte atomicity guarantee is established.

No explicit allocation, release, or ownership transfer is visible. Returned addresses are not proven newly allocated, exclusively owned, or releasable. Dependency ownership effects remain unknown.

An access fault or nonreturning dependency can stop progress after partial effects. No rollback, diagnostic, portable exception contract, or error code is visible. Such external failure behavior is `documented_only`.

## Dependencies

The only supplied opaque function identity is F-1a3de755fc2c. No opaque IDs resolve the indirect callees; assigning identities would invent dependency resolution.

The unresolved calls consume zero, shifted, repeated, retained, and address-derived arguments. Outputs include primary 32-bit values, represented 64-bit values, and additional channels used as addresses or arithmetic inputs.

Target identity, signature, calling convention, termination, global preservation, ownership effects, and failure semantics are `documented_only`. Similar call shapes do not establish identical dependencies.

## Acceptance examples

These are conditional static obligations, not runtime results.

- **Early order:** Given returning entry calls and writable destinations, the first writes are halfword V at 2P, then H at P. Collapsing the eight subsequent pairs to final values is insufficient where writes are observable.
- **Independent seed evaluations:** If the three evaluations yield 1, 2, and 3, respectively, and arithmetic and mapping permit the accesses, the first destinations are 192 and 64. The remaining four use the retained value 1, alternating 1,048,576 and 524,288. A single-snapshot substitution fails this case.
- **Zero address:** With P equal to zero, early stores target zero without rejection. The later twelve zero-based stores also target zero independently of P.
- **Scratch capture:** If the first scratch read yields 3 and calls subsequently change scratch storage, its associated shifted word store still receives 96. Later scratch reads must observe their own access-time values.
- **Scratch-derived destination:** If the third scratch read yields 2, the retained destination is 67,108,864 plus 20 under suitable address arithmetic, regardless of scratch changes during intervening calls.
- **Selector freshness:** If the second and third selector-storage reads yield 100 and 200, the corresponding direct byte destinations are 117 and 217. The later word read uses 12,800, derived from the retained third value.
- **Fixed-word freshness:** If address 68 changes between the flag-8 and flag-5 calls, each call receives its own read value. The later fixed-word store and computed-location read likewise remain independent accesses.
- **Unsigned byte boundary:** A selector byte of 255 selects address 272, not a signed-negative destination.
- **Reduced result:** An unsigned 32-bit result of hexadecimal FFFFFFFF yields 16,383 after shifting right by 18, then zero after another right shift by 19.
- **Loop transition:** The first body store may be nonzero; subsequent body stores are zero. Every iteration still rereads address one.
- **Nontermination:** With successful accesses and returning dependencies, normal return is not acceptable.

## Uncertainties

The following remain `documented_only`:

- Actual entry convention and completeness of recovered entry context.
- Signed shift, overflow, pointer-conversion, and address-wrap semantics.
- Indirect target identities and additional-output-channel conventions.
- Exact shared-storage widths, overlap, and memory attributes.
- Endianness, alignment, atomicity, and low-address mapping.
- Dependency mutation, ownership, failure, and termination behavior.
- Completeness beyond the supplied representation.
- Application-level meaning.

These uncertainties do not justify deleting accesses, adding validation, merging reads, or inventing successful completion.

## Evidence

Established claims derive from the supplied static representation’s access widths, repeated shared evaluations, captured values, call boundaries, stores, arithmetic expressions, and unconditional loop.

Embedded names, comments, warnings, and prior prose are not authority for application semantics. No runtime tests have been performed. Acceptance examples express conditional consequences of static evidence; they do not prove address validity, dependency behavior, or successful execution of the complete path.
