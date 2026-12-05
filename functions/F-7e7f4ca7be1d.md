<!-- Trusted provenance: F-7e7f4ca7be1d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7e7f4ca7be1d

## Purpose

F-7e7f4ca7be1d performs a stateful sequence of indirect calls, computed-address memory accesses, and global updates, followed by an unconditional repetition with no visible normal return.

**Established static evidence:** the supplied representation contains explicit 8-, 16-, and 32-bit memory effects. Dependency results influence subsequent arguments, addresses, and stored values. Repeated reads and writes remain significant even where arithmetic suggests equal values or coincident destinations.

**Inferred intent:** paired writes and repeated clearing resemble initialization or control-state programming. No device, protocol, application purpose, or conventional reset behavior is established.

The behavioral output is an ordered execution trace, not a returned result or final stable memory image. This contract describes the supplied static representation; fidelity to an executable implementation remains **documented_only**.

## Interface

### Explicit inputs

| Position | Displayed representation | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use. |
| Second | Opaque 32-bit value | No explicit body use. |
| Third | Pointer to signed 16-bit storage, also converted to a 32-bit integer | Direct halfword destination; numeric basis for scaled addresses and call arguments. |
| Fourth | Opaque 16-bit value | Repeated initial halfword stores. |

The first two inputs are not proven irrelevant to unresolved dependencies or the actual machine calling convention.

Let **P** denote the third input’s numeric address. Expressions such as “128 × P” describe multiplication of that address, not indexing relative to P. Valid storage at P alone is insufficient.

Additional entry state includes an incoming control-location value, an incoming word shifted left by four, an incoming signed halfword shifted left by five, global storage, and secondary machine-result values. The displayed four-input interface is therefore not a complete calling-convention specification.

### Completion, errors, and preconditions

There is no explicit return value and no visible normal return path. Progress requires every reached dependency to return and every reached memory access to succeed.

Required environmental conditions include executable indirect targets, valid destinations and sources for their access widths, appropriate alignment, and support for the low-address accesses described below. No visible validation enforces these conditions.

No explicit error result, recovery branch, rollback, or conversion of dependency failures is established. Faults, exceptions, dependency nontermination, and invalid-target behavior are **documented_only**.

### Storage terminology

The following contract labels distinguish global storage without assigning application semantics:

- **Address-seed global:** evaluated three times immediately before six early halfword stores.
- **Repeated-clear global:** explicitly cleared several times during the earlier prefix.
- **Twice-cleared global:** assigned zero at two separated stages and read at three meaningful occurrences.
- **Destination-base global:** read separately for direct and indirect address construction.
- **Reduced-result global:** receives an unsigned call result shifted right by 18.
- **Absolute word at address 68:** read at three separated stages.

These labels do not establish distinct allocations or nonoverlapping storage. Supplied overlap annotations and missing declarations leave exact global layouts partly **documented_only**.

## Behavior

### Arithmetic and access rules

Addresses and ordinary word quantities are displayed as 32 bits. Halfword stores access 16 bits; byte stores access eight bits. Several call results are represented as 64 bits and split into low and high 32-bit portions. This does not establish one semantic 64-bit return value.

Narrow stores retain the destination-width low bits. A four-byte read whose result is narrowed to a byte remains a four-byte access.

Some shifts and products use signed 32-bit operands. Portable signed-overflow and negative-left-shift behavior is not established. Algebraic reductions requiring modulo-2³² arithmetic are conditional on 32-bit machine bit-vector semantics. Explicit unsigned right shifts are logical.

The visible offsets include bytes at 1, 17, and 28; words at 0, 4, and 20; and an address at offset 12 passed to dependencies. These do not establish a single structure layout. Where multiple reads occur within one expression, the representation does not necessarily establish their internal evaluation order; ordering across separate visible statements and calls is preserved.

### Entry calls and initial stores

Four indirect calls precede the first explicit store. The first receives twice P and the additional incoming word shifted left by four. The third receives twice P in both displayed argument positions. The second and fourth display no arguments.

If those calls return, the initial halfword trace is:

| Order | Numeric destination | Stored value |
|---|---|---|
| 1 | 2 × P | Fourth input |
| 2 | P | Low 16 bits of the incoming signed halfword shifted left by five |
| 3 | 128 × P | Fourth input |
| 4 | 64 × P | Same shifted incoming-halfword value |
| 5–10 | Three pairs: 128 × P, then 64 × P | Fourth input, then low 16 bits of P shifted left by seven |
| 11–18 | Four pairs: 128 × P, then 64 × P | Zero, then low 16 bits of P shifted left by seven |

Repeated accesses are not replaceable by a final-image description. Aliasing between computed destinations is not rejected.

### Three address-seed evaluations and six stores

The address-seed global is evaluated **three times**, in this order, before any of the following six halfword stores:

1. The first value is retained for the final four destinations.
2. The second value supplies the destination scaled by 32.
3. The third value supplies the first destination, scaled by 64.

Calling those read results **A**, **B**, and **C**, respectively, the halfword zero-store order is:

1. 64 × C.
2. 32 × B.
3. 1,048,576 × A.
4. 524,288 × A.
5. 1,048,576 × A again.
6. 524,288 × A again.

There are no displayed calls between these three evaluations. Nevertheless, one common seed is justified only if all three reads agree. Storage semantics or external mutation may make distinct evaluations significant.

The first explicit clear of the repeated-clear global follows these stores.

### Call-driven halfword phases

The next phases interleave further clears with indirect calls. Arguments include zeros, retained results, and shifts by 8, 16, and 19 bits. Represented two-word results feed later calls through both their low and high portions; upper portions repeatedly seed address construction.

Recurring destination families include:

- Twice a seed formed by shifting a call-derived word left by 16.
- That seed plus its low 24 bits shifted logically right by 14.
- The seed itself.
- The seed multiplied by 256.
- A call-produced displacement added to that multiplied destination.

Stores include zeros, retained halfwords, and truncated shifts. Calls separate some accesses, so dependency effects cannot be ignored.

Under 32-bit bit-vector semantics, a seed formed by shifting left by 16 has a zero low halfword. Further left shifts by eight or ten also have zero low halfwords, but the resulting full addresses need not be zero.

One stored halfword is obtained by retaining 30 bits, shifting logically right by 20, shifting left by 15, and narrowing to 16 bits. Its possible values are zero and 32,768.

Later, explicitly zeroed retained quantities produce **twelve halfword zero stores at address zero** in the displayed dataflow, despite intervening calls. These are unconditional accesses, not guarded null handling.

A subsequent primary-result address receives a halfword zero at twice its numeric value and then at the address itself. Four later secondary-result address groups also write zero to twice the address and then the address. The first three groups repeat that pair; the fourth performs one pair.

The twice-cleared global is then assigned zero for the first time.

### Byte-selected updates and word-linked storage

A long middle phase repeatedly reads an unsigned byte at offset 1 from a derived address, zero-extends it, and stores one byte at address 17 plus that value. Such destinations lie between 17 and 272 inclusive.

Written values include zero, narrowed call-result shifts, low bytes of word reads, and selected upper bits of retained words. Selecting bytes are frequently reread after intervening calls. Neither the earlier selecting value nor its destination may be reused where a fresh read is shown.

Some selecting reads themselves follow earlier byte values, using destinations such as twice or four times a retained byte value plus one. Other selectors use full-width call-derived or word-derived bases. These are not one uniform traversal.

Word writes repeatedly target offset 20 from numerically scaled bases, including factors 4, 8, and 16 and larger powers of two. Values include zero, retained indices, scaled addresses, memory-read words, and transformed globals.

Two sequences write matching bytes first at offset 17 and then at offset 1 of a full-width base. A separate retained-base sequence writes byte value 8 at offset 17 and later byte value 5 at the same offset, with calls between them.

Descriptor-like groups read words at offsets 0 and 4 and pass an address at offset 12 onward. The address passed onward is not evidence of allocation, ownership transfer, or a particular descriptor type.

### Meaningful global reads and their ordering

These occurrences are part of the observable contract, not interchangeable examples of generic memory access.

#### Destination-base global: first occurrence

During the long byte-update phase, a fresh evaluation of the destination-base global is converted to an unsigned 32-bit base. A byte zero is written at that base plus 17.

Calls and additional memory updates follow. The retained base contributes to call arguments, including a left shift by two. Later, an unsigned byte is read at twice that retained base plus one; zero is written at 17 plus the newly selected byte.

This indirect byte read uses the retained first value. It is not a fresh evaluation of the global.

#### Twice-cleared global: first read

After the paired full-width-base byte writes and a subsequent call group:

1. A word is stored at offset 20 from four times a call-derived upper result.
2. The twice-cleared global is read and retained.
3. Further calls occur.
4. The retained global value shifted left by five is stored at offset 20 from four times a later call result.

The earlier clear does not establish that this read yields zero.

#### Absolute address 68: first and second reads

Later, after reading a word from a retained base and shifting it left by ten:

1. Byte value 8 is stored at that base plus 17.
2. The absolute word at address 68 is read for the second argument of a three-argument indirect call.
3. Several calls occur.
4. Byte value 5 is stored at the retained base plus 17.
5. Address 68 is read again for the second argument of a later two-argument indirect call.

These are separate word-read occurrences. Calls may change the storage between them; equal argument values are not established.

#### Twice-cleared global: second clear and second read

After later descriptor-like and byte-update phases, the twice-cleared global is assigned zero again.

A call group follows, then a word zero is stored at offset 20 from four times a call result. Only then is the twice-cleared global read again and retained as an unsigned word.

Calls follow this read before its value is used in the next destination-base sequence. This second read is not replaceable by either the earlier read or the most recent explicit zero assignment.

#### Destination-base global: second and third occurrences

Using the retained second read of the twice-cleared global:

1. After intervening calls, the destination-base global is freshly evaluated as the direct base of an offset-17 byte store. The stored byte is the retained word’s low byte.
2. Further calls use transformations of that retained word, including a left shift by two and a logical right shift by six.
3. The destination-base global is read again and retained as an unsigned base.
4. At this newly retained base plus 17, a byte from the retained word shifted logically right by 22 is stored.
5. Further calls occur.
6. A word is read at 64 times this third destination-base value. That word is then stored at offset 20 from four times its own value.

Thus, the first, second, and third destination-base evaluations need not identify the same destination. The last derived word read uses the retained third value, not another global evaluation.

#### Twice-cleared global: third read

After that derived word read and self-derived word store, the twice-cleared global is read a third time. This newly read value is multiplied by 33,554,432 and retained as a destination base.

Calls intervene before the previously read word is stored at offset 20 from this retained scaled base. This destination does not derive from the earlier retained read of the same global.

#### Absolute address 68: third read and later derived read

After further byte updates and calls:

1. A fresh call-derived unsigned word determines a destination at eight times its value plus 20.
2. The absolute word at address 68 is read a third time and stored at that destination.
3. A retained field is formed by masking that call-derived unsigned word to 30 bits and shifting logically right by 20.
4. Further calls occur.
5. A word is read at **68 plus that retained field** and stored at offset 20 from four times a later call result.

The final read is a derived-address read, not necessarily another read of absolute address 68. The field ranges from 0 through 1,023, so its numeric address ranges from 68 through 1,091; alignment and validity remain environmental requirements. Even when the field is zero, intervening calls prevent assuming equality with an earlier address-68 value.

### Reduced-result global and terminal repetition

A later unsigned call result is shifted logically right by 18 and assigned to the reduced-result global. At assignment, its value ranges from 0 through 16,383. A right shift by 19 of that retained reduced value is zero; this does not constrain subsequent dependency mutations of the global.

Additional word writes follow, including writes using secondary machine results and offset-20 derived destinations.

Immediately before repetition, a call-derived word shifted left by two supplies a byte value. An unsigned selecting byte is read from address 1, and the low byte of the shifted word is stored at 17 plus that selector.

Every terminal iteration contains indirect calls, a fresh unsigned-byte read from address 1, and a byte store at 17 plus that fresh selector. The stored value is a retained unsigned word shifted right by 22 and narrowed to eight bits.

At the end of the first iteration, that retained word is set to zero. Consequently, the first corresponding loop store may write any byte value; subsequent iterations write zero at that point. Destinations can still vary because address 1 is reread. Other retained values continue feeding calls; zeroing the byte-value source does not eliminate those calls.

There is no visible exit condition.

## Side effects

Direct effects comprise computed-address reads and writes, explicit global assignments, and indirect calls. There is no visible transactional boundary or restoration.

Repeated stores, repeated global evaluations, and call boundaries must remain distinct. Hardware effects, volatility, synchronization, barriers, atomicity, thread safety, reentrancy, and interrupt behavior are **documented_only**.

No explicit allocation, release, or ownership transfer is established. A dependency receiving an address is not thereby proven to borrow, copy, retain, or free it. No dependency is assumed to preserve globals or addressed storage.

## Dependencies

F-7e7f4ca7be1d is the only supplied opaque function identity. No opaque identities are supplied for its indirect callees; their identities remain **documented_only** rather than being invented or merged.

Established interactions include entry-state-derived and numerically constructed targets, displayed argument lists of zero through four values, primary word results, represented two-word results, and secondary machine-result values.

Complete calling conventions, argument domains, global preservation, memory effects, ownership, callbacks, exceptions, and completion guarantees remain **documented_only**. Empty displayed argument lists do not establish absence of machine-level inputs.

## Acceptance examples

All examples are conditional static expectations, not executed tests.

1. **Distinct seed evaluations.** If the address-seed reads yield 1, 2, and 3 in evaluation order, the six halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. A common seed is valid only when the three reads agree.

2. **Initial ordering.** If the four entry calls return and destinations are valid, the fourth input is first stored at twice P; the direct store at P follows.

3. **Changing destination-base global.** If its second and third evaluations yield different bases, the corresponding offset-17 stores use those different bases. The later word read uses 64 times the retained third value.

4. **Changing twice-cleared global.** If a dependency changes it after either clear, the next explicit read observes whatever value the environment supplies. Its first retained shift-by-five use, second retained byte uses, and third scaled-destination use remain distinct.

5. **Repeated address-68 reads.** If the first two reads return different words, the two calls receive different second arguments. The third read supplies a later stored word, independently of both.

6. **Derived address plus 68.** If the retained field is 3, the later word read is at address 71, not 68. Whether that unaligned read succeeds is not established.

7. **Byte selection and narrowing.** A selector of 255 produces destination 272. A source word with low byte 171 stores byte 171, but any preceding word read still accesses four bytes.

8. **Faulting zero-derived access.** If address zero is inaccessible, the unconditional halfword access has no established recovery path or rollback.

9. **Terminal behavior.** If all accesses succeed and every dependency returns, execution does not normally return. After the first iteration, the retained-value-derived loop byte is zero, while its destination may change.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the displayed boundary, interface, and omitted-region annotations.
- Actual processor arithmetic, alignment, byte order, and fault behavior.
- Exact global declarations, access widths where not independently explicit, and overlap relationships.
- Complete dependency identities and calling conventions.
- Secondary-result provenance and stability.
- Valid memory ranges, device semantics, and external mutation.
- Ownership and lifetime requirements.
- Application meanings of constants, offsets, and global state.

These unknowns do not erase visible read occurrences or justify assuming preserved globals, shared read values, conventional initialization, or optional low-address accesses.

## Evidence

The contract is based solely on the supplied static representation. No implementation access, runtime execution, or tests have been performed.

Established claims concern displayed widths, arithmetic, separate global evaluations, call boundaries, result use, ordered accesses, assignments, and unconditional repetition. Initialization-like purpose and descriptor-like organization are inferences only.

Comments, warning text, labels, prior prose, and reviewer feedback are not independent behavioral authority. Unresolved executable fidelity remains explicit. No snapshot hash or independently verified provenance is asserted.
