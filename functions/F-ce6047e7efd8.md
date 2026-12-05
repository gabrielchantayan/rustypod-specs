<!-- Trusted provenance: F-ce6047e7efd8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce6047e7efd8

## Purpose

**Established static evidence:** F-ce6047e7efd8 executes an ordered sequence of indirect calls, global reads and assignments, and 8-, 16-, and 32-bit memory accesses. If all reached operations complete and all dependencies return, execution reaches an unconditional infinite loop. No normal return or explicit result is represented.

The application-level purpose is not established. Repeated zero writes and address transformations do not, by themselves, establish an initialization API, device operation, allocator, or conventional buffer-processing routine.

**Inferred intent:** Portions resemble state clearing and field programming. These interpretations impose no acceptance requirements.

This contract describes the supplied static representation, including unresolved execution inputs and low-address accesses. It does not repair apparently unusual behavior by assuming omitted validation, valid objects, stable globals, or conventional dependency semantics.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| Argument 1 | 32-bit opaque value | No explicit use in the body. |
| Argument 2 | 32-bit opaque value | No explicit use in the body. |
| Argument 3 | Pointer nominally addressing a signed 16-bit element; converted into 32-bit address arithmetic | Supplies numeric addresses, shifted values, call arguments, and one direct 16-bit destination. |
| Argument 4 | 16-bit opaque value | Stored unchanged at several destinations derived from Argument 3. |

Let **P** denote the numeric address supplied by Argument 3. This is contract notation, not an implementation identifier.

P is not established as an ordinary array base. Expressions involving twice P, 64 times P, or 128 times P transform the absolute numeric address; they are not demonstrated offsets within an allocated object.

The explicit nonuse of Arguments 1 and 2 does not establish that unresolved dependencies cannot observe their incoming machine-register contents.

### Additional execution inputs

The body also consumes:

- An incoming machine value contributing to the first indirect-call target.
- An incoming 32-bit machine value shifted left by four for that call.
- An incoming signed 16-bit machine value shifted left by five for early stores.
- Secondary machine-register outputs from calls, independently of nominal results.
- Global storage and dynamically addressed memory.

Their calling-convention meaning and required initial values are `documented_only`.

### Outputs and preconditions

There is no explicit scalar, pointer, or status output. Calls, memory accesses, global changes, and continued execution are observable outputs.

Every reached call target must be callable, and every reached memory access must be permitted at its represented width. Required mapping, alignment, and execution privileges are environmental preconditions, not checked conditions.

No explicit validation covers null addresses, transformed addresses, object bounds, call-produced addresses, hidden inputs, or dependency success. There is no established successful-return outcome.

## Behavior

### Arithmetic and access conventions

Addresses and most arithmetic quantities are represented through 32-bit values. Some call results are represented as 64-bit quantities whose low and high 32-bit halves are consumed separately.

An 8-bit store retains the low eight bits; a 16-bit store retains the low 16 bits. Explicit unsigned right shifts are logical. Numeric address scaling is distinct from pointer-element advancement: advancing a represented 32-bit element adds four bytes.

Signed overflow and signed-left-shift semantics are unresolved. Arithmetic conclusions requiring modulo-2³² behavior are conditional on a 32-bit bit-vector interpretation. Unbounded mathematical arithmetic must not silently replace that interpretation.

Endianness, access atomicity, alignment enforcement, and actual storage widths behind unresolved global symbols are not established.

### Entry calls and Argument 3 destinations

Four indirect calls precede the first explicit memory write:

- The first receives twice P and the hidden 32-bit input shifted left by four.
- The second has no explicit arguments.
- The third receives twice P in both explicit argument positions.
- The fourth has no explicit arguments.

If these calls return, eighteen 16-bit stores follow without intervening explicit calls:

| Store order | Destination | Stored value |
|---|---|---|
| 1 | Twice P | Argument 4 |
| 2 | P | Hidden signed 16-bit input shifted left by five, truncated |
| 3 | 128 times P | Argument 4 |
| 4 | 64 times P | Same hidden-input-derived value |
| 5–10 | Three alternating pairs at 128 times P, then 64 times P | Argument 4, then low 16 bits of P shifted left by seven |
| 11–18 | Four alternating pairs at those same destinations | Zero, then low 16 bits of P shifted left by seven |

The original element at P is not explicitly read before being overwritten. Repeated stores remain distinct operations even when destinations alias or values repeat.

### Three address-source reads and six clearing stores

Designate the address-source global **G-source**. Its represented accesses yield 32-bit values.

There are three separate reads, in this order:

1. **Source capture A**, retained for the last four clearing destinations.
2. **Source capture B**, retained for the 32-times destination.
3. **Source capture C**, used to form the first, 64-times destination.

No explicit call or store separates these three reads. That does not establish equal results: read-sensitive storage or external mutation remains possible.

Six 16-bit zero stores then occur in this order:

| Order | Destination |
|---|---|
| 1 | 64 × source capture C |
| 2 | 32 × source capture B |
| 3 | 1,048,576 × source capture A |
| 4 | 524,288 × source capture A |
| 5 | 1,048,576 × source capture A |
| 6 | 524,288 × source capture A |

The last four stores reuse capture A rather than rereading G-source. Describing all six destinations using one value requires an additional stability assumption.

The function next explicitly clears **G-reset**, a global represented by a symbol reported to overlap smaller storage. Its name here asserts no reset semantics.

### Initial call chains and 16-bit programming

Further indirect-call chains consume zeros, earlier results, and shifted earlier results. G-reset is explicitly cleared again at later boundaries. Those assignments do not establish that dependencies leave it zero.

Several represented 64-bit results supply both halves to subsequent calls or address construction. The high halves are meaningful inputs, not established padding.

The following region alternates call chains with 16-bit store groups. Many groups construct a base **B** by shifting a call-derived quantity left by 16. Destinations include:

- Twice B.
- B.
- B plus the logical-right-shift-by-14 of its low 24 bits.
- 256 times B.
- 256 times B plus a later call-derived offset.

The masked-and-shifted term is a byte displacement, not an established field index. Groups retain their represented ordering, including stores at twice B, then the masked-offset destination, then twice B again, then B.

Stored values include zeros, truncated shifted quantities, and 16-bit values carried from preceding groups. Some offset stores occur only after intervening calls have produced their offsets.

Under a 32-bit bit-vector interpretation, a base formed by a left shift of 16 has zero low 16 bits. Its low-16-bit value and the low 16 bits of further left shifts are therefore zero. Multiplication by 256 retains only the relevant low eight bits of the quantity originally shifted into the upper half. These consequences do not authorize omitting calls or repeated stores.

The region ends with stores through a reduced address, repeated stores through another derived address, and four alternating 16-bit zero stores at two destinations scaled from an upper-half quantity.

### Zero-address and secondary-result stores

After another G-reset clear and additional calls, explicitly zero-valued address bases produce twelve consecutive 16-bit zero stores at address zero. No explicit calls intervene.

There is no guard:

- If address zero permits these accesses, all twelve stores occur separately.
- If it does not, execution may fail at the first store.

After a further G-reset clear, calls produce an address used for a 16-bit zero store at twice that address, then at the address itself.

Four subsequent call chains use secondary machine-register outputs as addresses. The first three each perform two repetitions of that same doubled-address/address pair. The fourth performs one pair. The nominal dependency result types do not establish this secondary-result convention.

The function then explicitly clears **G-auxiliary** before entering the extensive byte-write and 32-bit-store region.

### Byte selectors, payloads, and retained addresses

The middle region repeatedly combines indirect calls with:

- 32-bit stores at derived bases plus byte offset 20.
- Unsigned-byte selector reads at derived addresses plus one.
- Byte writes at the zero-extended selector value plus 17.
- Copies of the low byte of a separately read 32-bit payload.

A selector value is between 0 and 255. Its selected destination is therefore between addresses 17 and 272 inclusive. This is not a full-width pointer read.

A recurring relationship reads a 32-bit payload at a working address plus four and uses the working address plus eight in later address construction. This does not establish an object type, array length, traversal protocol, or ownership model.

Selectors are frequently reread after calls before zero writes. Such reads cannot be merged with earlier selector captures: dependencies, aliasing, or external changes may select a different destination.

Where selector and payload reads occur within one combined expression, both precede the resulting store, but their relative evaluation order is not independently established. Other payload reads are explicitly captured earlier; those boundaries remain significant.

Later operations include direct byte writes at offsets one, 17, and 28, and transformed 32-bit stores at offset 20. A captured address is retained across calls and dereferenced later. Nothing establishes that dependencies preserve its contents or lifetime.

### All three G-auxiliary readbacks

G-auxiliary has two explicit zero assignments and three distinct readbacks. They must not be collapsed.

**Auxiliary capture A — before the second clear.** Following a call-derived 32-bit store at a high-half-derived base plus 20, the function reads G-auxiliary. It retains this value across several calls. A later 32-bit store at another call-derived base plus 20 receives this captured value shifted left by five. There is no reread for that payload.

**Auxiliary capture B — after the second clear.** The function explicitly clears G-auxiliary, invokes calls, and performs a call-derived 32-bit zero store at four times a returned quantity plus 20. It then reads G-auxiliary and retains that new capture across calls.

This capture supplies:

- Its low byte to a direct-base byte write.
- Its left-shift-by-two value to a call argument.
- Its logical-right-shift-by-six value to another call argument.
- Bits 22–29, through a logical shift and byte truncation, to a later direct-base byte write.

**Auxiliary capture C — later destination construction.** After further calls, a dynamically addressed 32-bit read, and a 32-bit store using that read value, the function separately reads G-auxiliary. It multiplies this capture by 33,554,432 and retains the resulting destination base across calls. A later 32-bit store at that base plus 20 receives the previously read dynamic value.

None of these three captures is established to be zero. Calls intervene after the relevant clear, and captures A, B, and C have separate observation boundaries.

### Three direct-base global reads

Designate another global **G-direct-base**. Its values are used directly as destination bases rather than as byte selectors. The original storage width and overlap relationships remain unresolved; its uses participate in represented 32-bit address arithmetic.

There are three reads:

1. **Direct-base capture A**, in the middle byte-write region. A byte zero is stored at capture A plus 17. The capture subsequently feeds call arguments and a byte-selector address at twice capture A plus one.
2. **Direct-base capture B**, after auxiliary capture B and an intervening call chain. The low byte of auxiliary capture B is stored at this newly read base plus 17.
3. **Direct-base capture C**, after more calls. Bits 22–29 of auxiliary capture B are stored at this newly captured base plus 17.

Calls separate captures B and C. Equality is not required.

After additional calls, capture C is reused to construct a 32-bit read address at 64 times that captured value. The result supplies a 32-bit store at four times the read value plus 20 and the later store whose destination comes from auxiliary capture C. The scaled read does not reread G-direct-base.

### Three fixed-address-68 reads

The global at numeric address 68, designated **G-68**, is accessed independently three times:

1. After reading through a retained address and writing byte value eight at that retained base plus 17, G-68 supplies a call argument.
2. After intervening calls and a byte write of five at the same retained base plus 17, a fresh G-68 read supplies another call argument.
3. Much later, a fresh read supplies the payload of a 32-bit store at eight times a call-produced quantity plus 20.

These observations need not agree. The payload use is represented as 32 bits; unresolved global declarations and overlap still limit conclusions about underlying storage.

A subsequent 32-bit read at **a derived displacement plus 68** is a different access. Its displacement comes from masking a captured unsigned call result to 30 bits and logically shifting right by 20, giving a range of 0–1023. Its address can therefore range from 68 to 1091. Even when the displacement is zero, it remains a later read separated by calls, not reuse of the third G-68 capture.

### Late global assignment and infinite loop

A call-produced unsigned 32-bit value is logically shifted right by 18 and assigned to **G-supervisor**. The captured shifted value is at most 16,383; shifting that capture right by another 19 yields zero. This does not establish what G-supervisor contains after later calls.

Additional byte-selector accesses, 32-bit stores, and calls precede loop entry.

A selector-index quantity is explicitly zero. An unsigned byte is read from address one, and the low byte of a shifted call result is stored at that selector plus 17.

Each loop iteration includes calls, a fresh unsigned-byte read from address one, a selected byte write, more calls, and preparation of a shifted call result for the next iteration’s arguments.

The first loop-body byte write receives bits 22–29 of the initially captured shifted 32-bit value. At each iteration’s end, the value feeding that byte write is explicitly set to zero. Consequently, subsequent loop-body byte writes are zero-valued, while destinations still depend on fresh reads from address one.

There is no exit condition.

## Side effects

The represented ordering of calls, captures, reads, and writes is part of the contract. In particular:

- All three G-source reads precede their six clearing stores.
- Each global readback described above remains a separate observation.
- Captured values remain the inputs to their later operations; a dependency changing the underlying global does not retroactively change a capture.
- Fresh reads after calls cannot be replaced by earlier captures.
- Repeated writes remain separate operations.

No allocation, release, reference-count operation, or ownership transfer is explicitly established. Passing an address does not establish borrowing or retention; receiving one does not establish allocation provenance or lifetime.

There is no explicit error result, recovery branch, rollback, exception handler, synchronization protocol, or memory-ordering primitive. An invalid access, invalid target, nonreturning dependency, or dependency failure can prevent later effects. No visible mechanism rolls back earlier effects.

Thread safety, reentrancy, interrupt safety, and special-register semantics are `documented_only`.

## Dependencies

F-ce6047e7efd8 is the only supplied opaque function identity. No external indirect target has a supplied opaque dependency ID, and no self-call is established. External identities remain `documented_only`; invented identities would falsely imply resolved targets.

The dependency boundary includes calls with zero through four explicit arguments, ignored results, represented 32-bit results, represented 64-bit results split into halves, and secondary machine-register outputs consumed as addresses or arithmetic inputs.

Targets are formed from numeric bases and displacements; the first also depends on incoming machine state. Similar construction does not prove equivalent targets or behavior.

No dependency is assumed to return normally, preserve globals, preserve address validity, avoid aliasing, or retain or release memory.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Entry stores.** With P equal to 4, hidden signed input equal to 3, and Argument 4 equal to 0xBEEF, the first destinations are 8, 4, 512, and 256. The hidden-derived value is 96; the P-derived value is 512. Subsequent pairs retain the stated order.

2. **Aliased entry addresses.** With P equal to zero and writable address zero, all eighteen entry stores target zero. They remain eighteen operations; the last stores zero.

3. **Distinct G-source observations.** If captures A, B, and C are 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. One-load behavior would not satisfy this trace.

4. **Retained auxiliary payload.** If auxiliary capture A is 3 and a later dependency changes G-auxiliary to 9, the designated later shifted payload is still 96.

5. **Independent later auxiliary reads.** If auxiliary capture B is 0x004000AB, its direct byte writes receive 0xAB and 1. If auxiliary capture C is independently 1, its destination base is 33,554,432 and the later destination is 33,554,452.

6. **Independent direct bases.** If direct-base captures B and C are 100 and 200, the corresponding byte destinations are 117 and 217. The subsequent scaled 32-bit read uses address 12,800 from capture C, even if the global changes again.

7. **Fixed versus displaced address 68.** If a dependency changes G-68 between its two argument reads, those arguments may differ. Its later payload read is independent. A subsequent derived displacement of four selects address 72, not the fixed global address 68.

8. **Byte selector.** A selector of 0xFE selects address 271. A 32-bit payload of 0x123456AB contributes byte 0xAB, not a pointer.

9. **Unavoidable low-address boundary.** A valid nonzero P does not avoid the later twelve zero-address stores. If zero is unmapped, execution may stop at their first access.

10. **Continued execution.** If all dependencies return and accesses remain permitted, execution does not return success. Later loop-body writes are zero-valued but can target different addresses as the byte at address one changes.

## Uncertainties

The following remain `documented_only`:

- Reliability of the apparent function boundary and four-argument signature.
- Hidden-input meanings and secondary-result calling conventions.
- External dependency identities and behavior.
- Signed arithmetic overflow and left-shift semantics.
- Global storage widths, overlapping-symbol relationships, and read sensitivity.
- Endianness, alignment enforcement, and access atomicity.
- Low-address mapping and possible special-storage semantics.
- Relative evaluation order of independent reads within combined expressions.
- Dependency effects on globals, ownership, aliasing, and retained addresses.
- Significance of reported removed unreachable regions.
- Application-level purpose and intended completion semantics.

The infinite loop and zero-address stores are explicit static evidence, not defects this contract may silently correct.

## Evidence

This contract is based solely on static inspection of the supplied representation. The prior draft and reviewer feedback are not independent behavioral evidence.

The representation supports the access widths, repeated-store counts, three G-source captures, three G-auxiliary readbacks, three direct-base reads, three fixed-address-68 reads, separate displaced read, retained-value relationships, global assignments, and unconditional loop described above.

Reported overlapping globals and removed unreachable regions limit confidence in reconstructed structure; they do not establish missing behavior.

No dependency bodies, implementation access, or runtime traces were available. No runtime tests have been performed.
