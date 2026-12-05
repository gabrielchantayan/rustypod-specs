<!-- Trusted provenance: F-62a8fa40bba9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-62a8fa40bba9

## Purpose

F-62a8fa40bba9 performs an ordered sequence of indirect calls, memory accesses, and global updates, followed by an unconditional infinite loop.

No application-level purpose is established. Repeated clearing suggests initialization or reset activity, but that interpretation is not a behavioral guarantee. Unusual numeric address transformations do not establish a device, record format, or conventional process-memory model.

The supported contract is effect-oriented:

- Four explicit arguments are represented; only the third and fourth are visibly consumed.
- Additional incoming machine state affects calls and stored values.
- Memory destinations include numerically scaled addresses, call outputs, global-derived quantities, literal zero, and unsigned-byte-derived addresses.
- Distinct global reads and reads separated by calls must remain distinct.
- No normal return, success result, or explicit error-handling path is represented.

All statements concern the supplied static representation. No runtime behavior has been verified.

## Interface

### Explicit inputs

| Position | Represented width and interpretation | Visible use |
|---|---|---|
| First | 32-bit opaque value | No visible consumption. |
| Second | 32-bit opaque value | No visible consumption. |
| Third | Pointer to a signed 16-bit object, also treated as a 32-bit numeric address | Generates addresses and truncated values; receives one direct halfword store. |
| Fourth | 16-bit opaque value | Supplies early halfword stores. |

The third argument is not established as a buffer, array, handle, or descriptor. Providing only a valid two-byte object at that address does not satisfy the access requirements: scaled numeric addresses must also be accessible.

### Additional incoming state

Execution consumes an incoming control-related quantity for the first indirect target, an incoming 32-bit register quantity shifted left four bits for an early argument, and an incoming signed 16-bit register quantity shifted left five bits for early stores.

Subsequent behavior depends on global reads, ordinary memory contents, indirect-call results, and additional register outputs not represented as ordinary return values. Their calling convention and initialization requirements are unresolved.

### Outputs and completion

There is no represented return value. Outputs consist of explicit memory writes, global assignments, calls, and whatever effects those calls produce.

If every reached call returns normally and every reached access completes, execution enters the terminal loop and does not return. This is conditional: an earlier access may fault, or an indirect callee may fail, transfer control, or never return.

### Width and layout conventions

Byte, halfword, and word mean 8, 16, and 32 bits respectively. Some call results are represented as paired 32-bit quantities within a 64-bit result; both halves can affect later behavior.

Address formulas describe numeric 32-bit address quantities, not element-relative pointer arithmetic. Stored bytes and halfwords retain the low eight and sixteen bits respectively.

Unsigned right shifts support exact bit-field reasoning. Signed left shifts and overflowing signed arithmetic do not establish portable arithmetic semantics. Numerical examples involving those operations are conditional on a 32-bit bit-vector interpretation.

Endianness, alignment, atomicity, address-space mapping, and underlying global-object declarations are not established.

## Behavior

### Ordering and observation boundaries

The visible path is predominantly straight-line execution followed by an unconditional loop. No explicit input-validation branch provides an alternate outcome.

Repeated accesses are part of the behavior, not merely intermediate steps toward a final memory image. Destinations may overlap, alias globals, or represent externally observable storage.

Each indirect call is an unknown-effect boundary. A previously captured quantity remains a captured quantity; a later global or memory read obtains the value present at that later read. Neither global preservation nor memory preservation may be assumed.

Where a single expression requires multiple operand reads but does not establish their relative evaluation order, this contract does not invent that order.

### Entry calls and input-derived halfword writes

Four indirect calls precede the initial explicit stores. Their arguments include twice the numeric third-argument address and the shifted incoming 32-bit register quantity. The first target also depends on incoming control state.

For the following table:

- **Input address** is the numeric third-argument address.
- **Input value** is the fourth argument.
- **Register halfword** is the low sixteen bits of the incoming signed 16-bit quantity shifted left five bits.
- **Address halfword** is the low sixteen bits of the input address shifted left seven bits.

| Store order | Destination | Halfword value |
|---|---|---|
| 1 | Twice the input address | Input value |
| 2 | Input address | Register halfword |
| 3 | Input address × 128 | Input value |
| 4 | Input address × 64 | Register halfword |
| 5–10 | Three alternating pairs at input address × 128 and × 64 | Input value, then address halfword |
| 11–18 | Four alternating pairs at those same destinations | Zero, then address halfword |

The original halfword at the input address is not explicitly read before these stores.

### Early global-derived clearing

The early address scalar is read **three times before the first zero store**:

1. The first read is retained for the final four stores.
2. The second read supplies the address quantity for the second store.
3. The third read supplies the address quantity for the first store.

The six halfword zero stores then occur in this order:

| Order | Destination |
|---|---|
| 1 | Third captured read × 64 |
| 2 | Second captured read × 32 |
| 3 | First captured read × 1,048,576 |
| 4 | First captured read × 524,288 |
| 5 | First captured read × 1,048,576 |
| 6 | First captured read × 524,288 |

These are separate reads even though no intervening call is represented. Their values are not required to differ, and they must not be described as a single capture.

The reset-assignment global, **_Reset**, is then assigned zero. Further call groups include zero tuples, forwarded results, and a returned word shifted left eight bits. Additional explicit zero assignments to _Reset separate portions of these groups.

Across the entire represented routine, _Reset is explicitly assigned zero five times. These assignments do not establish that callees leave it zero.

### Call-derived halfword region

A long region derives halfword destinations from indirect results, often using a returned high 32-bit half shifted left sixteen bits as a base.

Distinct destination forms include:

- Twice a generated base.
- The generated base itself.
- The base plus its low 24 bits shifted right fourteen bits.
- The base multiplied by 256.
- That multiplied base plus a call-produced displacement.

Stored values include zero, truncated shifted bases, a halfword retained from an earlier group, and a masked bit-field expression shifted into a halfword. Stores to the doubled base may repeat before the base itself is written.

A later subsection derives an address from a base’s low 24 bits shifted right eight bits. It writes at twice that derived address and at the derived address, then performs further stores through the preceding base and its doubled form.

The subsection ends with two repeated pairs of halfword zero stores at an upper-half-derived quantity multiplied by 8,388,608 and 4,194,304, followed by another zero assignment to _Reset.

These relationships establish individual accesses, not a contiguous data structure.

### Literal-zero and additional-register destinations

The next region initializes address-generating quantities to zero and makes calls without visibly replacing those captured quantities. It then performs twelve explicit halfword zero stores whose numeric destination is zero.

There is no null check or branch avoiding them. Whether address zero is valid in the execution environment remains unresolved.

After another zero assignment to _Reset, a call-produced pointer receives halfword zero at twice its numeric address, then at its own address.

Four subsequent call groups expose pointer-like quantities through an additional register output. The first three groups each produce two repeated pairs of halfword zero stores at the doubled address and the address itself. The fourth produces one such pair.

### Byte-directed updates and word-backed state

The long byte/word region begins after the first explicit zero assignment to **_NotUsed**, described separately below.

A recurring byte-directed access reads an unsigned byte, promotes its value to an address-sized quantity, and writes a byte at that quantity plus 17. Its final destination is therefore between numeric addresses 17 and 272 inclusive.

Byte-read addresses include transformed quantities plus 1: doubled or quadrupled values, values multiplied by 1,024 or 2,048, and larger scale factors. Some transformations use previously captured byte values; others use full-width call outputs.

Written bytes include low bytes of word reads, shifted call results, zero, and truncated high-bit extractions. Calls frequently separate a nonzero write from a subsequent zero write. The byte supplying the destination is often reread after those calls, so the two stores need not target the same location.

Word stores commonly use transformed addresses plus 20. Scale factors include 4, 8, 16, 512, 4,096, and larger powers of two. Values include zero, captured quantities, address-derived quantities, and word reads.

Not every byte store follows the unsigned-byte-directed pattern. Direct global-derived and full-word-derived destinations also occur.

### Separate reset-address global

**Reset_1** is distinct from _Reset and _NotUsed. No explicit assignment to Reset_1 is represented.

Its meaningful reads occur at three separate points:

1. **During the long byte-update region:** Reset_1 is read and converted to an unsigned 32-bit quantity. Zero is stored at that captured quantity plus 17. The capture is also used in later call arguments and, after calls, in a doubled-address-plus-1 byte read that generates another byte-store destination.
2. **After the second _NotUsed zero assignment:** following calls and a separate _NotUsed capture, Reset_1 is read again to form a direct byte-store destination at its current value plus 17. The stored byte comes from the retained _NotUsed capture.
3. **After further intervening calls:** Reset_1 is freshly read once more. This capture supplies another direct byte-store destination at capture plus 17. After another call sequence, the same capture supplies a word-read address at capture × 64.

The word obtained from that last address is stored at four times its own numeric value plus 20, and is subsequently used in calls and another word store.

These direct Reset_1-derived byte destinations are not restricted to addresses 17–272. The three captures may be equal or different; equality across calls is not guaranteed.

### Ordered _NotUsed accesses

_NotUsed has two explicit zero assignments and three meaningful reads:

| Phase | Ordered behavior |
|---|---|
| Before the long byte/word region | _NotUsed is assigned an expression whose retained input is zero, establishing an explicit zero assignment. Calls follow. |
| Between the two assignments | _NotUsed is captured before a call sequence. After those calls, that captured value shifted left five bits supplies a word store at a call-derived destination × 4 plus 20. |
| After later record-like accesses | _NotUsed is explicitly assigned zero again. |
| Following the second assignment | Five calls occur, followed by a call-derived word zero store. _NotUsed is then freshly captured. |
| Uses of that capture | After further calls, its low byte is stored at the second Reset_1-derived destination. It also supplies call arguments shifted left two bits and logically right six bits. After more calls, its value logically shifted right 22 bits supplies the byte at the third Reset_1-derived destination. |
| Later fresh read | Following further calls and the word read using the retained Reset_1 capture × 64, _NotUsed is read again. This fresh value multiplied by 33,554,432 supplies a retained word-store base. After another five-call sequence, the previously obtained word is stored at that base plus 20. |

Neither read after the second zero assignment is established to yield zero. The last read must not be replaced by the earlier _NotUsed capture.

Under 32-bit bit-vector arithmetic, the multiplication by 33,554,432 retains only the input’s low seven bits in the resulting address quantity. Its actual signed-overflow interpretation remains unresolved.

### Record-like accesses and fixed word reads

Later accesses use computed bases as sequences of 32-bit words:

- A word at offset 0 supplies another address.
- A word at offset 4 supplies byte values and shifted call arguments.
- The address at offset 12 is passed to calls.

No allocation size, field meaning, or ownership follows from those offsets.

Other direct byte stores include pairs at offsets 17 and 1 from a common derived base. A retained base also receives byte 8 at offset 17 and, after a call sequence, byte 5 at that same offset.

There are **three separate reads of the fixed word at numeric address 68**:

1. After the byte-8 store, the first fixed-word read supplies an argument to the next call sequence.
2. After that sequence and the byte-5 store, a second fixed-word read supplies an argument to a different call sequence.
3. Much later, after the second _NotUsed assignment and the subsequent global-derived operations, a third fixed-word read supplies the value of a word store at a returned quantity × 8 plus 20.

Calls intervene between these reads. They are fresh reads, not reuse of one captured word.

After the third fixed-word read, another call sequence precedes a separate word read at **a transformed quantity plus 68**, whose result supplies another word store. That access is not generally the fixed-address-68 access, even if particular inputs make the addresses coincide.

### Late state and terminal loop

A call result logically shifted right eighteen bits is assigned to **_SupervisorCall**. The captured reduced value lies between 0 and 16,383; logically shifting it right nineteen more bits yields zero. This concerns the capture, not any later value of the global.

Further calls, byte accesses through numeric address 1, and word stores precede the terminal loop.

Immediately before the loop, an address-generating quantity is zero. The routine reads the unsigned byte at numeric address 1 and stores the low byte of a call result shifted left two bits at the read byte’s value plus 17.

Each loop iteration contains:

- A first group of five indirect calls.
- A fresh unsigned-byte read at numeric address 1.
- A byte store at that byte’s value plus 17.
- A second group of five indirect calls.

The in-loop stored byte is the low byte of a retained quantity logically shifted right 22 bits. Initially that quantity is the pre-loop shifted call result. At each iteration’s end, it is explicitly set to zero, while a separate call-derived quantity shifted left two bits supplies the next iteration’s call input.

Consequently, the first in-loop byte may be nonzero; every later in-loop byte is explicitly zero. The destination remains dependent on a fresh read and can change on every iteration. No exit condition is represented.

## Side effects

Explicit effects include byte, halfword, and word writes; five zero assignments to _Reset; two zero assignments to _NotUsed; and the assignment to _SupervisorCall.

No final memory snapshot is promised. Execution has no normal completion, accesses may overlap, and callees have unknown effects.

No explicit allocation, release, reference counting, or ownership transfer is identifiable. This does not establish that dependencies preserve ownership or refrain from freeing storage.

Every reached access and indirect target must be valid for that execution prefix to complete. Repeatedly used storage must remain valid through its last use, including unbounded terminal-loop accesses.

No explicit error result, rollback, exception translation, or recovery path appears. Failures can leave prior effects intact. Thread safety, reentrancy, synchronization, and hardware memory ordering are documented_only.

## Dependencies

The only supplied opaque function identity is **F-62a8fa40bba9**. No identities or contracts are supplied for its indirect dependencies; none are invented.

The dependency surface includes an entry target derived from incoming control state, numerous computed targets, calls with zero through four explicit arguments, word and paired-word results, pointer-like results, and additional register outputs.

Similar target expressions do not establish shared dependency identity. No unresolved dependency is assumed to preserve globals, preserve memory, own or release storage, return normally, or report errors in any particular way.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Three early global captures.** If the early scalar reads yield 1, 2, and 3 in order, and arithmetic and accesses are valid, the first two halfword zero destinations are 192 and 64. The final four destinations alternate between 1,048,576 and 524,288. If all reads yield the same value, the reads nevertheless remain distinct events.

2. **Initial multiplicity.** With normally returning entry calls and valid destinations, the input value is stored four times at input address × 128 before four zero stores there. Keeping only the final zero loses required effects.

3. **Halfword truncation.** Under bit-vector shifting, incoming halfword pattern 0x0801 shifted left five bits produces stored halfword 0x0020.

4. **Byte-directed versus global-derived destinations.** An unsigned-byte read of 0xFE generates destination 271. A Reset_1 capture of 0x1000 instead generates direct destination 0x1011; it is not truncated to a byte.

5. **Retained Reset_1 value.** If the third Reset_1 capture is 3, the associated byte destination is 20 and the later word-read address is 192. An intervening callee changing Reset_1 does not replace that retained capture.

6. **Distinct _NotUsed captures.** If the between-assignment capture is 3, its shifted word-store value is 96. If a later fresh read is 2, its scaled word-store base is 67,108,864. Neither follows from the zero assignments alone.

7. **Fresh fixed-word reads.** If the three fixed-address-68 reads yield distinct values, the first two call sequences receive their respective fresh values, and the later word store receives the third. Reusing the first read is not equivalent.

8. **Terminal behavior and failure.** If calls and accesses continue completing, execution never returns. From the second iteration onward, the explicit in-loop byte is zero. If a reached zero-address store is invalid, no graceful rejection or rollback is specified.

## Uncertainties

**Established static evidence:** explicit access widths, captured data dependencies, the three early scalar reads, separate global rereads, distinct fixed-word reads, repeated stores, call boundaries, and unconditional terminal looping.

**Inferred intent:** reset, initialization, device control, or interpreter-like activity is plausible but non-normative.

**documented_only:** executable accuracy of the supplied representation; true calling convention; indirect identities; additional-register semantics; signed arithmetic and overflow; global storage widths and overlap; address mapping; endianness; alignment; atomicity; dependency ownership; concurrency; and whether earlier failures prevent reaching the loop.

These unresolved matters prevent treating this document as a complete executable replacement specification.

## Evidence

This contract is based only on the supplied static representation. Embedded comments, prior prose, and reviewer assertions are not independent evidence of behavior or intent.

The ordered access distinctions above follow from separate represented reads and their subsequent uses, rather than assumed global stability.

No implementation inspection, dependency inspection, runtime execution, smoke run, or runtime tests have been performed. Acceptance examples are conditional deductions, not observed results. No snapshot identifier or independently verified provenance is asserted.
