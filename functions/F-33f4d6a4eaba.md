<!-- Trusted provenance: F-33f4d6a4eaba; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-33f4d6a4eaba

## Purpose

F-33f4d6a4eaba performs an ordered finite prefix of indirect calls and memory mutations, then enters an unconditional call-and-write loop. The supplied static representation contains no normal return.

Its established output is an access trace and continued execution, not a returned value. Initialization or control activity is **inferred intent** suggested by repeated clearing and fixed-offset writes. No device, protocol, reset operation, or application-level purpose is established.

Successful traversal is conditional on valid call targets and memory accesses. The represented behavior includes halfword stores at address zero, byte reads at address 1, word reads at address 68, and destinations formed by scaling numeric addresses. Ordinary pointer validity at the nominal input address is insufficient.

## Interface

### Nominal arguments

| Position | Represented type or width | Visible use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use in the supplied body. |
| Second | 32-bit uninterpreted value | No explicit use in the supplied body. |
| Third | Pointer to a signed 16-bit element | Its numeric address supplies initial destinations and call arguments. |
| Fourth | 16-bit uninterpreted value | Supplies early halfword stores. |

The third argument is repeatedly converted to a 32-bit numeric address. Multiples of that number become absolute destinations; they are not offsets added to the original pointer.

The apparent nonuse of the first two arguments does not establish their irrelevance under the actual entry convention. That convention is unresolved.

### Additional environmental inputs

Execution also depends on incoming control state selecting the first indirect target, an incoming 32-bit value used in a shifted argument, and an incoming signed 16-bit value used in stores. Primary, secondary, and represented 64-bit call-result channels supply subsequent values and addresses.

These inputs are visible dependencies, but their initialization and calling conventions are **documented_only**.

### Outputs, widths, and preconditions

There is no explicit return value, success flag, error code, validation branch, or cleanup interface.

Byte, halfword, and word accesses have represented widths of 8, 16, and 32 bits. Represented 64-bit results are separated into low and high 32-bit portions. Narrow stores retain the low 8 or 16 bits.

Address arithmetic is predominantly 32-bit. The representation mixes signed shifts, signed multiplication, unsigned operations, and pointer conversions. Bit-pattern simplifications in this contract are conditional on the corresponding 32-bit interpretation; they do not establish portable signed-overflow or signed-shift semantics.

Continuation requires each executed target and access to be valid when used. Alignment, endianness, permissions, and the meaning of low addresses are unresolved.

For clarity, the shared locations receive descriptive documentation labels:

- **Address seed:** the shared value used for the first scaled clearing group.
- **Control-clear location:** the location repeatedly assigned zero at phase boundaries.
- **Clear/sample location:** the location first cleared after secondary-result clearing, then sampled and cleared again later.
- **Byte-base location:** the shared value sampled directly as a byte-write base.
- **Bounded-result location:** the location assigned a call result reduced by an unsigned right shift.

These labels assert neither disjoint storage nor semantic roles. Shared-symbol overlap and exact storage widths remain unresolved. Sampled values are consumed through the represented 32-bit computations described below.

## Behavior

### Ordering and execution model

The finite prefix is predominantly straight-line execution. Its explicit accesses and indirect calls retain their represented order. Repeated writes are separate events, even when their destinations and values coincide.

Calls can observe earlier mutations and alter memory subsequently sampled. A retained numeric snapshot, however, is distinct from a later read of the shared location that originally supplied it. The contract neither assumes global preservation nor replaces retained values with fresh reads.

No barriers, atomicity, cross-thread synchronization, or device transaction semantics are established.

### Initial argument-derived stores

Four indirect calls precede the first explicit store. Their visible arguments include twice the third argument’s numeric address and a shifted incoming 32-bit value. The first target depends on incoming control state.

The early halfword writes then occur in this order:

1. The fourth argument at twice the third argument’s numeric address.
2. The incoming signed halfword shifted left by five, narrowed to 16 bits, at the original address.
3. The fourth argument at 128 times the original address.
4. The shifted incoming halfword at 64 times the original address.
5. Three pairs: the fourth argument at the 128-times destination, then the low halfword of the original numeric address shifted left by seven at the 64-times destination.
6. Four further pairs: zero at the 128-times destination, then the same address-derived halfword at the 64-times destination.

Aliasing can affect final bytes but does not remove earlier accesses.

### Address-seed clearing and result-derived halfword processing

The address-seed accesses establish destinations scaled by 64 and 32, followed by four destinations derived from a retained sample: scale 1,048,576, scale 524,288, then those two scales again. Each destination receives halfword zero. The visible expressions access the address seed more than once before the first pair; they do not establish one universal snapshot for all six destinations.

The control-clear location is then assigned zero. Further explicit clears occur between subsequent call groups and after later halfword phases.

An extended phase interleaves calls with halfword updates. Primary results are forwarded directly or shifted; represented 64-bit results supply separate low and high portions. Selected high portions shifted left by 16 form address bases.

Visible destinations include:

- Twice a result-derived base.
- The base plus its low 24 bits shifted unsigned right by 14.
- The base itself.
- The base multiplied by 256.
- A returned displacement plus that multiplied base.

The groups differ in call arguments, interleaving, and values. They are not established as an array traversal or bounded copy. Under a 32-bit bit-pattern interpretation, narrowing a value already shifted left by 16 yields zero; further left shifts do not restore low bits. Other extracted values need not simplify to zero.

A later reduced base comes from a result-derived base’s low 24 bits shifted right by eight. Halfword stores target that reduced address and twice it. Additional pairs target a prior result-derived base and twice that base, followed by repeated scaled clears.

Another group explicitly initializes its arithmetic inputs to zero. Its twelve halfword stores consequently target address zero and carry zero under the literal represented dataflow. Preceding calls do not visibly replace those retained zero inputs with results.

### Secondary-result clearing

After further calls, a primary result supplies a halfword address. Zero is stored at twice that address and then at the address itself.

Four subsequent groups use secondary result channels. The first three each perform two consecutive clearing pairs; the fourth performs one pair. Every pair writes halfword zero first at twice its supplied address, then at the supplied address.

Immediately afterward, the clear/sample location receives zero. This begins its ordered access sequence described below.

### Byte-directed and word-slot activity

A long phase interleaves calls, unsigned selector-byte reads, byte writes, and word accesses. In a recurring operation, a selector byte is widened and increased by 17 to form an absolute byte-write destination. Such destinations range from 17 through 272 inclusive. That bound does not constrain the selector’s source address.

Byte values include zero, narrowed scaled results, low bytes of word reads, and narrowed unsigned shifted values. Selector source addresses include scaled retained quantities plus one. Calls frequently separate two selector reads even when their address expressions coincide.

Word destinations commonly use a displacement of 20 from a scaled numeric quantity. Scales include 4, 8, 16, and larger factors. Equal displacements do not establish a common object layout.

Later record-like uses establish word reads at offsets zero and four and an interior address at offset twelve passed to dependencies. No allocation size, capacity, or complete record layout is established.

### Ordered accesses to the clear/sample location

The direct accesses to this location are distinct:

| Event | Established access and consumer |
|---|---|
| First clear | Zero is assigned immediately after the last secondary-result halfword pair. |
| First sample | Much later, after additional calls and word/byte activity, a sample is retained across intervening calls. Its 32-bit value shifted left by five supplies a word store at four times a later call result plus 20. |
| Second clear | Near the end of the finite prefix, after a record-derived shifted-byte write and further calls, the location is explicitly assigned zero again. |
| Second sample | Calls follow that clear. A word-zero store at four times a call result plus 20 occurs, then the location is sampled afresh. This retained unsigned quantity supplies later byte values and call arguments. |
| Third sample | Still later, after further calls, a word read using a retained byte-base sample, and a word store, the location is sampled again. Its value multiplied by 33,554,432 forms a retained destination base. |

The second sample is not necessarily zero: calls occur after the second clear and before the sample. Its low byte supplies a write using a fresh byte-base read. The same retained sample later supplies its unsigned-right-shift-by-22 low byte, as well as shifted call arguments. These consumers do not resample the clear/sample location.

For the third sample, the preceding word read is at 64 times the final byte-base snapshot. Let its word value be the **retained word**. Before the third sample, that word is stored at four times its own numeric value plus 20. The third sample then forms the scaled destination base. Calls intervene before the retained word is stored at that base plus 20.

Consequently, neither the destination base nor the stored word is replaced by a later shared-memory sample merely because intervening calls may mutate their original sources.

### Repeated samples of the byte-base location

Three direct sampling events are established:

1. **Earlier zero-byte event.** During the long byte-directed phase, the location is sampled and zero is written at the sampled numeric base plus 17. The sample also participates in subsequent call arguments and a later selector-address calculation before that working value is replaced.
2. **Low-byte event.** After the clear/sample location’s second clear, intervening calls, the explicit word-zero store, and its second sample, additional calls occur. A fresh byte-base read then selects the destination for the low byte of that separately retained clear/sample value.
3. **Shifted-byte and word-read event.** After further calls, another fresh byte-base sample is taken. The low byte of the retained clear/sample value shifted unsigned right by 22 is written at this sample plus 17. Calls follow, but this same final byte-base snapshot—not a new sample—then supplies the address for the word read at 64 times the snapshot.

The direct shared base is not an unsigned-byte selector. Its plus-17 destinations are therefore not subject to the 17–272 bound.

### Byte-state changes and distinct low-address word reads

The function writes matching byte values at offsets 17 and 1 of selected derived bases, in that order. Later it writes byte value 8 at offset 17 of another derived base, executes calls, then writes byte value 5 at that same offset.

Three separate fixed-address word reads and one later computed-address word read must remain distinct:

- After the byte-8 store, a fresh word read at address 68 supplies an argument to the following call.
- After the byte-5 store, another fresh word read at address 68 supplies an argument to the following call.
- Much later, after substantial intervening activity, a fresh word read at address 68 supplies a word-store value. If the relevant unsigned call result is represented by the mathematical name \(R\), the destination is \(8R+20\).
- After intervening calls, a word read at address \(68+Q\) supplies another word-store value, at four times a later result plus 20. Here \(Q\) is bits 20 through 29 of the earlier \(R\), interpreted unsigned.

Thus \(Q\) ranges from 0 through 1,023, and the computed source address ranges from 68 through 1,091. It need not be aligned. Even when \(Q=0\), this is a later read, not reuse of the earlier fixed-address sample.

### Bounded shared update and terminal loop

Near the end, an unsigned 32-bit call result shifted right by 18 is assigned to the bounded-result location. The assigned value lies between 0 and 16,383. A later unsigned right shift by 19 of the retained reduced result is necessarily zero; this is not evidence of a fresh shared-location read.

Further calls, byte clears, and word stores precede loop entry.

Immediately before the loop, a call result shifted left by two forms a retained 32-bit value. The function reads the unsigned byte at address 1 and writes the retained value’s low byte at the selected address plus 17.

Each loop pass contains two groups of five indirect calls, with a byte read and write between the groups. The first group receives the current result-derived value and the retained selector shifted left by 18. After that group, address 1 is read afresh. The selected destination receives the low byte of the retained write value shifted unsigned right by 22.

On the first pass, this write value is the pre-entry derived value. At the end of the pass it is explicitly set to zero, so all subsequent corresponding loop writes carry zero. The other result-derived value is refreshed each pass. The selector is also refreshed, affecting both the write destination and the next pass’s argument.

There is no represented exit condition.

## Side effects

Direct effects include byte, halfword, and word writes to argument-derived addresses, result-derived addresses, shared locations, and low absolute addresses.

No identifiable allocation, release, ownership transfer, rollback, or cleanup operation is established. Indirect dependencies may allocate, release, retain pointers, invalidate memory, mutate shared state, fault, or fail to return. Subsequent caller accesses do not prove otherwise.

A fault or nonreturning dependency can leave any completed prefix of mutations in place. Idempotence, reentrancy, and thread safety are not established.

## Dependencies

**F-unknown-001** denotes the unresolved entry-state-selected dependency.

**F-unknown-002** denotes the collection of later unresolved indirect dependencies. This is an opaque documentation grouping, not evidence that those call sites share an implementation.

Visible calls supply zero through four explicit arguments. Results are consumed through 32-bit, represented 64-bit, and secondary machine-result channels.

Identities, signatures, ownership effects, global preservation, failure behavior, and return guarantees are **documented_only**. No dependency is presumed pure.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Scaled input address.** With third-argument numeric address 256, the 64-times and 128-times destinations are 16,384 and 32,768, not offsets added to 256.

2. **Initial forwarding.** If the initial calls return and accesses are valid, a fourth argument of 0xABCD is stored at twice the input address before the store at the original address.

3. **Zero-address failure.** If address zero rejects halfword stores, the literal twelve-store group cannot complete normally. No graceful error return is specified.

4. **Unsigned selector.** A selector byte of 255 selects destination 272, not destination 16.

5. **Separate clear/sample snapshots.** If the first sample is 3, its later shifted word value is 96 under ordinary 32-bit bit semantics. If calls change the location to 9 after the second clear but before the second sample, the later low-byte consumer uses 9, not zero or 3.

6. **Retained scaled destination.** If the third clear/sample read yields 2, its destination base is 67,108,864 and the later word store targets 67,108,884. Changing the shared location during the intervening calls does not change that retained base.

7. **Fresh byte-base reads.** If the three direct base samples are 100, 200, and 300, their byte destinations are 117, 217, and 317. The later word read uses address 19,200 from the retained final sample.

8. **Independent fixed reads.** If address 68 changes between the byte-8 and byte-5 events, their following calls receive the separately read values. A later word-store source is sampled independently again.

9. **Computed source.** If the extracted quantity \(Q\) is 3, the later computed word source is address 71, not 68. Completion requires that potentially unaligned access to be valid.

10. **Loop transition.** A pre-entry derived value of 0x00C00000 makes the first intervening loop write carry 3. Later corresponding writes carry zero. Selector changes from 4 to 9 change destinations from 21 to 26.

## Uncertainties

The following remain **documented_only**:

- Actual entry convention, function boundary, and incoming-state initialization.
- Indirect-target identities and result-channel conventions.
- Signed arithmetic, overflow, shift, and address-conversion semantics.
- Shared-location storage widths, overlaps, and memory-map meanings.
- Alignment, endianness, permissions, and low-address accessibility.
- Dependency ownership, mutation, nonlocal transfer, and fault behavior.
- Whether repeated accesses represent ordinary memory or device-visible operations.
- Whether execution can reach the terminal loop.

These uncertainties do not erase the established separate samples, repeated clears, retained snapshots, or distinct source addresses.

## Evidence

**Established static evidence:** the supplied representation contains the nominal interface, additional entry-state dependencies, ordered indirect calls, narrow and word accesses, split results, separate shared-location samples, retained scaled destinations, distinct reads at address 68 and computed nearby addresses, and an unconditional terminal loop.

**Inferred intent:** repeated clearing and fixed-offset writes suggest initialization or control activity. No domain-specific purpose is established.

**Evidence limits:** supplied recovery annotations report omitted unreachable regions and overlapping shared symbols. Those annotations are limitations, not independently verified execution facts. No independent implementation inspection, dependency resolution, machine-level validation, or runtime tests have been performed.
