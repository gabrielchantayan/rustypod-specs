<!-- Trusted provenance: F-a5f6e80b0a8d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a5f6e80b0a8d

## Purpose

F-a5f6e80b0a8d performs an ordered sequence of indirect calls and explicit memory accesses, followed by unconditional repetition. The supplied representation contains no reachable normal return.

Its observable behavior includes individual reads, writes, and call boundaries. Stores subsequently overwritten, repeated stores to the same address, and reads repeated after calls remain separate events. A matching final memory image alone is insufficient.

**Established static evidence:** explicit memory accesses have widths of 8, 16, and 32 bits. Address calculations use represented 32-bit quantities. Dependency results are consumed as individual 32-bit words, paired words, and additional register-carried values.

**Inferred intent:** some phases resemble initialization or low-level state programming. No device, protocol, reset operation, or application-level objective is established.

**documented_only:** actual dependency interfaces, some global access widths, target memory semantics, and the reliability of the recovered control flow remain unresolved.

## Interface

### Declared inputs

| Position | Represented input | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the supplied body. |
| Second | Opaque 32-bit value | No explicit use in the supplied body. |
| Third | Pointer, used through 32-bit numeric address calculations; nominal pointee is a signed 16-bit element | Supplies write addresses and numeric operands. Its incoming pointee is not explicitly read. |
| Fourth | Opaque 16-bit value | Supplies repeated early halfword stores. |

No explicit use of the first two inputs does not prove irrelevance under the actual entry convention. Hidden machine state and dependency arguments are incompletely represented.

Additional consumed entry state comprises:

- A register-carried 32-bit value, shifted left by four for the first call.
- A register-carried signed 16-bit value, shifted left by five for early halfword stores.
- An incoming control address used to calculate the first call target.

Their origins and preservation rules are **documented_only**.

### Outputs, memory, and arithmetic

There is no declared result. Continued execution eventually enters an unconditional loop, provided preceding accesses complete and dependencies return.

This contract describes address arithmetic using a qualified **32-bit bit-pattern model**: additions, multiplications, and left shifts retain the low 32 bits; byte and halfword stores retain the low 8 and 16 bits respectively. Explicit unsigned right shifts are logical. This model does not establish portable semantics for reconstructed signed left shifts or prove target overflow behavior.

Addresses are byte addresses. Multiplying a pointer’s numeric address is not indexing relative to that pointer.

For clarity, the following descriptive storage labels are used; they do not assert object types or dependency identities:

- **Address seed:** the global used immediately after the argument-derived halfword stores.
- **State region A:** the global repeatedly assigned zero during the halfword phases.
- **State region B:** the global assigned zero before the long byte/word phase and again near its end.
- **Global selector:** global storage read to select several byte-write destinations.
- **State region C:** the global assigned a dependency result shifted right by 18.

The address seed is represented as 32 bits. Exact access widths and possible overlap of the other global-labelled regions are **documented_only**. In particular, reading the global selector is not established to be an unsigned-byte read.

Progress requires executable call targets, supported accesses at every reached address and width, and returning dependencies wherever later behavior is considered. No visible checks enforce these requirements. A valid third-input pointee alone is insufficient.

## Behavior

### Initial calls and argument-derived halfword stores

Four indirect calls precede the first explicit store. The first receives twice the third input’s numeric address and the additional 32-bit entry value shifted left by four. The third receives the doubled third-input address in both represented argument positions. The other two show no explicit arguments.

After these calls return, two 16-bit stores write:

1. The fourth input at twice the third-input address.
2. The additional signed entry value shifted left by five, narrowed to 16 bits, at the third-input address.

Eight ordered pairs of 16-bit stores follow:

| Pair | At 128 times the third-input address | At 64 times the third-input address |
|---|---|---|
| 1 | Fourth input | Narrowed entry value shifted left by five |
| 2–4 | Fourth input | Low 16 bits of the third-input address shifted left by seven |
| 5–8 | Zero | Low 16 bits of the third-input address shifted left by seven |

Within every pair, the 128-times target is written first. All eight pairs are distinct observable events.

### Three address-seed reads and six stores

Before any of the next six halfword stores, the address seed is evaluated **three times**, in this order:

1. A value is read and retained for the last four targets.
2. A fresh value is read to determine the 32-times target.
3. A fresh value is read to determine the first, 64-times target.

The six zero-valued 16-bit stores then target:

| Store | Target |
|---|---|
| 1 | 64 times the third seed read |
| 2 | 32 times the second seed read |
| 3 | 1,048,576 times the first, retained seed read |
| 4 | 524,288 times the retained seed read |
| 5 | 1,048,576 times the retained seed read |
| 6 | 524,288 times the retained seed read |

There are no represented calls between these reads and stores. Nevertheless, replacing the three reads with one collapses the established access sequence and assumes stable storage without evidence.

State region A is then assigned zero.

### Early call chains and call-derived halfword programming

Two further zero assignments to state region A separate early call chains. The chains begin with four zero arguments; later calls consume returned words, zeros, and a returned word shifted left by eight. A subsequent chain consumes paired 32-bit results and begins the main call-derived halfword phase.

This phase interleaves calls with 16-bit stores. Recurring addresses are formed by shifting a returned word left by 16. Related targets include:

- Twice such an address.
- The address plus its low 24 bits logically shifted right by 14.
- The address itself.
- 256 times the address.
- A returned displacement added to 256 times the address.

Stored values include zero, retained halfwords, narrowed shifted addresses, and a masked field shifted left by 15. Calls consume transformations including left shifts by 2, 8, 16, 18, 19, 21, 25, and 28. Paired result halves are used independently; they are not established to form a single application-level integer.

Under the qualified arithmetic model:

- An address formed by shifting left by 16 has a zero low halfword.
- Narrowing that address after a further left shift by eight or ten yields zero.
- Shifting an already 18-bit-shifted word left by 28 yields zero.
- Masking a word to 30 bits, shifting right by 20, then left by 15 yields a stored halfword of either zero or 32,768.

These consequences constrain values, not the removability of calls or memory events.

The phase ends with additional halfword stores through a low-24-bit-derived address, the original shifted address, and scaled versions of its upper halfword. State region A is assigned zero again.

### Explicit zero-address and result-carried stores

A call sequence operates on locally retained zeros. The following twelve explicit 16-bit stores consequently all write zero at address zero: two consecutive pairs, four individual stores, and two final pairs. No represented dependency result replaces the zeros supplying their targets or values.

State region A is then assigned zero again.

A dependency result next supplies an address for two zero-valued halfword stores: twice the address first, then the address itself.

Four further groups obtain addresses through an additional result register. The first three groups each contain two pairs of zero-valued halfword stores; the fourth contains one pair. Every pair writes at twice the address before the address itself.

State region B receives its first explicit zero assignment.

### Long byte-selection and word-publication phase

The next phase interleaves long call chains with byte writes and 32-bit stores.

A recurring byte-selection operation reads an **unsigned byte**, adds 17 to its zero-extended value, and writes one byte at that numeric destination. Such destinations range from 17 through 272. Source-byte addresses include scaled dependency results, scaled positions plus one, and addresses derived from retained selectors.

That range does **not** apply automatically to direct destinations formed from the global selector, whose read width is unresolved.

Written bytes include zero, low bytes of shifted results or memory words, bits selected after a logical right shift by 22, and the low byte of a masked field shifted right by 20. A value-bearing write is often followed by calls and a second write through a freshly read selector. The second destination need not match the first.

Word stores frequently target four times a quantity plus 20. Other targets use scaling by 8, 16, 512, or 4,096 before adding 20. Values include zero, retained selectors, shifted quantities, dependency results, and explicitly read memory words. These offsets do not establish records, arrays, allocation extents, or ownership.

During the long selector sequence, the global selector is read for a zero byte write at its value plus 17. That retained value also supplies dependency arguments. After intervening calls, a new unsigned byte is read at twice the retained value plus one; this new byte selects a subsequent zero write. This is not another read of the global selector.

### First retained read of state region B

Later, after paired byte writes at offsets 17 and one and a field-derived word store, state region B is read **before its second zero assignment**.

That read is retained across seven represented indirect calls. Its value, shifted left by five, supplies a subsequent 32-bit store at four times a returned word plus 20.

The initial zero assignment to state region B does not establish this stored value as zero: intervening dependencies have unknown effects. Conversely, changes to state region B after this read do not replace the retained operand for that store.

Further calls and word stores follow.

### Separate fixed-low-memory reads

A retained derived base word is read and shifted left by ten. A byte value of eight is then written at the derived base plus 17.

The next call obtains a **fresh 32-bit value from address 68** as one of its represented arguments, alongside the retained shifted word. Five calls occur from that argument-bearing call through the next result-producing call.

The function then writes byte value five at the same base-plus-17 address. The following call obtains **another fresh 32-bit value from address 68** as an argument. Five calls, beginning with this call, precede the next explicit word store.

These are two separate fixed-address reads, with calls and the byte write of five between them. Neither can be replaced by a cached value from the other.

A third read of the 32-bit word at address 68 occurs substantially later, after the second state-region-B assignment and the global-selector sequence described below. That third value supplies a word store, not either earlier call argument.

### Derived regions: reads versus passed addresses

Two later groups explicitly read a derived region’s base word and its word at offset four. Those words supply selector-address calculations and byte values. Selector bytes are reread after calls.

Each group also constructs a pointer **12 bytes beyond the derived base** and passes it to an indirect dependency. This establishes address construction and argument passing, **not an explicit read at offset 12**. Whether a dependency reads or writes through that pointer is **documented_only**.

Other intervening effects include a byte store at a calculated address plus 28 and repeated zero byte writes through freshly read selectors.

### Second state-region-B assignment and terminal global reads

After the second derived-region group, state region B is explicitly assigned zero for the second time. The following ordering is established:

1. Five indirect calls occur.
2. A 32-bit zero is stored at four times a returned word plus 20.
3. State region B is read and retained.
4. Five more calls occur.
5. The global selector is read to select a byte write at its value plus 17. The written byte is the low byte of the retained state-region-B value.
6. Nine calls occur, including calls consuming shifts of that retained value.
7. The global selector is read **again**. At this freshly selected address plus 17, the function writes the low byte of the retained state-region-B value shifted right by 22.
8. Five calls occur.
9. Using the **second retained global-selector value**, the function reads a 32-bit word at 64 times that value. The loaded word is then stored at four times itself plus 20.
10. State region B is read **again**, separately from its earlier retained read. This new value, multiplied by 33,554,432, determines a later word-store base.
11. Five calls occur, after which the previously loaded word is stored at that retained base plus 20.

Thus, both global-selector reads and both post-assignment state-region-B reads are distinct. Calls may change the globals. The second selector remains the operand for the later 64-times memory-read address despite intervening calls.

### Remaining word stores and terminal repetition

Further byte writes use fresh selectors while retaining dependency-derived data across calls.

A fresh dependency result then determines a word-store destination at eight times that result plus 20. The stored value is the **third fresh 32-bit read from address 68**. A retained field derived by masking that result to 30 bits and shifting right by 20 subsequently supplies another memory-read address: that field plus 68. This calculated read is distinct from the fixed-address read, although the addresses coincide when the field is zero.

Later, a dependency’s unsigned 32-bit result shifted right by 18 is assigned to state region C. The assigned value lies between zero and 16,383. Shifting that retained value right by 19 yields zero; this does not establish that state region C remains unchanged across calls.

After further selector reads, calls, and word stores, execution reads an unsigned byte at address one. It writes the low byte of a dependency-derived word shifted left by two at the selected byte value plus 17, retaining the shifted word.

The unconditional loop then repeats:

- A chain of five calls occurs.
- The byte at address one is freshly read.
- A byte is written at that new selector plus 17.
- Another chain of five calls occurs.

The first loop write contains bits 22–29 of the initially retained shifted word. Later loop writes explicitly contain zero because that retained data operand is cleared during the first iteration. A separate call-derived operand is refreshed each iteration, so dependency arguments need not become constant.

## Side effects

Explicit effects include calculated-address byte, halfword, and word writes; global assignments; global reads; fixed-low-memory reads; and dependency-derived memory reads.

No allocation, release, ownership transfer, or lifetime operation is explicitly identifiable. Dependencies are not thereby guaranteed to preserve memory or avoid allocation and release. Passed addresses do not establish ownership transfer.

No rollback, structured error result, validation, lock, or cleanup path is visible. A fault or nonreturning dependency may leave earlier writes observable. Address zero and other low addresses are not treated specially by the represented body.

Idempotence, reentrancy, thread safety, access atomicity, alignment requirements, and physical transaction widths are not established.

## Dependencies

The supplied mapping identifies only F-a5f6e80b0a8d. No verified opaque function IDs are supplied for the indirect dependencies; their identities remain **documented_only**. Similar target calculations do not establish identical callees.

Established dependency interactions include explicit arguments, calls with no arguments shown, paired result-word consumption, and additional result-register addresses. An omitted argument list does not prove a zero-argument interface.

Dependencies may modify globals and memory later read by this function. No preservation, ownership, error-reporting, or termination guarantee is available.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial writes.** With third-input address 4,096, fourth input 46,609, additional signed entry value three, returning calls, and accessible targets, the first stores write 46,609 at 8,192 and 96 at 4,096. The eight-pair targets are 524,288 and 262,144; the address-derived halfword is zero.

2. **Three seed reads.** If the environment supplies seed values one, two, and three in read order, the six zero-store targets are 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288. Using one seed value for all six targets is not equivalent.

3. **Retained versus fresh state.** If the first read of state region B returns seven, the later retained-value store contains 224 under the stated arithmetic model. A subsequent dependency change does not replace that retained value. Later explicit reads must still observe storage anew.

4. **Global-selector reread.** If the two terminal global-selector reads return three and five, the corresponding byte destinations are 20 and 22. The later word-read address is 320, even if calls subsequently change the global selector.

5. **Fixed-address mutation.** If address 68 supplies different words at its three read boundaries, the first two values feed their respective call arguments and the third feeds the later word store. A single cached read fails this criterion.

6. **Pointer without explicit dereference.** For an accessible derived base, explicit region-word reads occur at offsets zero and four. Constructing and passing base plus 12 does not itself require an explicit offset-12 read. Dependency accesses remain unresolved.

7. **Terminal loop.** Selector bytes seven and nine on successive loop reads select destinations 24 and 26. After the first iteration, explicit loop byte values are zero, but reads and calls continue.

8. **Failure prefix.** If the first reached zero-address halfword store faults, no later behavior is guaranteed. No represented error return or rollback follows. A nonreturning dependency similarly prevents subsequent explicit events.

## Uncertainties

The following remain **documented_only**:

- Function boundaries, completeness, and recovered control-flow reliability.
- Actual dependency identities, signatures, and register conventions.
- Global access widths, storage overlap, and selector extension semantics.
- Endianness, alignment, overflow, faults, and address-space accessibility.
- Whether accesses represent ordinary memory or device I/O.
- Dependency ownership, lifetime, concurrency, and interruption effects.
- Intended high-level outcome or caller-visible success criterion.

Suspicious calculations do not justify inventing missing bases, implicit offset-12 reads, validation, retries, or safer replacement behavior.

## Evidence

This contract uses only the supplied static representation. Embedded comments, diagnostic labels, the prior draft, and reviewer feedback are not independent behavioral authority.

Established observations include explicit access widths, repeated stores, three address-seed evaluations, retained and fresh global reads, separate address-68 reads, offset-zero and offset-four region reads, offset-12 pointer arguments, indirect calls, and unconditional terminal repetition.

Arithmetic conclusions depend on the qualified 32-bit interpretation. Initialization-like intent is inference only.

No runtime tests, execution traces, implementation access, or external dependency validation have been performed.
