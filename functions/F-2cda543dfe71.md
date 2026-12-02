<!-- Trusted provenance: F-2cda543dfe71; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2cda543dfe71

## Purpose

F-2cda543dfe71 performs an ordered sequence of dependency interactions and memory modifications, then reaches a terminal control-transfer mechanism. The supplied static evidence does not establish an application-level purpose. In particular, it does not justify interpreting the function as initialization, reset, buffer processing, or device control.

The behavioral contract is therefore expressed in terms of externally distinguishable effects: access widths, written bit patterns, address relationships, dependency arguments, and ordering.

On the complete represented path, the direct data-memory effects comprise:

- 42 writes of one byte each.
- Two reads of two bytes each.
- One write of four bytes.
- One assignment to a distinguished global whose storage width is unavailable.

These are counts of represented access events, not counts of distinct objects or addresses. Dependency-mediated effects are additional.

All later effects are conditional on reaching them. The evidence does not guarantee that dependencies return, addresses are accessible, or every represented arithmetic operation has a defined executable interpretation.

## Interface

### Inputs

No explicit parameters are represented. Effective inputs nevertheless include ambient state and dependency outputs.

| Input category | Established width or interpretation | Behavioral relevance |
|---|---|---|
| Incoming control-link value | 32-bit integer representation | Selects the initial dependency target |
| Incoming byte | Eight-bit pattern | Written by the first six byte accesses |
| Auxiliary ambient value | Signed 32-bit integer | Supplies scaled destinations, dependency arguments, and a retained product |
| Ordinary dependency results | Generally 32-bit words; many are treated as signed | Supply destinations and forwarded or scaled operands |
| Retained unsigned dependency result | Unsigned 32-bit word | Supplies a repeated byte and a later bit field |
| Wide dependency result | 64-bit pattern | Supplies two ordered 32-bit arguments |
| Secondary dependency outputs | 32-bit representations | Supply a retained pointer, a separately retained signed word, and forwarded operands |
| Memory and global state | Object layouts unavailable | Receive direct accesses and may be observed or modified by dependencies |

The required machine locations, complete calling convention, implicit dependency inputs, stack requirements, and preservation rules are **documented_only**. “No explicit arguments” does not mean “no inputs.”

### Outputs and completion

No explicit return value, status code, output record, or completion flag is established.

Observable outputs consist of memory accesses, global assignment, dependency interactions, and the terminal transfer. At the represented endpoint, F-U003 receives selector zero and a fixed site token. A callable target supplied by that mechanism, designated F-U004, is then invoked without explicit arguments.

No ordinary-return continuation is established. Whether the terminal mechanism traps, dispatches, terminates execution, or transfers control by another means is **documented_only**.

### Preconditions

Every reached access requires a suitable mapping and sufficient permissions for its actual width. The eventual four-byte write requires the retained pointer’s unscaled referent to remain writable at that time.

No allocation extent, record size, array bound, or object identity is supplied. Numerical address scales are not evidence of element sizes or buffer capacities.

The function does not visibly establish address validity, required alignment, executable-target validity, or dependency-specific preconditions.

## Behavior

### Scope of the ordering guarantee

The represented body contains no explicit loop or data-dependent branch. This establishes an ordering in the supplied representation, not guaranteed uninterrupted execution.

A dependency interaction remains significant even when its result is unused. Similar-looking interactions cannot be merged merely because their explicit operands match. Dependencies may have different targets, implicit inputs, or side effects.

F-U001’s target is derived from incoming control-link state using a displacement of 4,094 bytes. The other ordinary interactions, grouped here as F-U002, use fixed embedded anchors with that displacement. This construction does not establish a separate read from a function-pointer table. Its executable interpretation is **documented_only**.

### Arithmetic boundaries

Address and argument relationships below are numerical byte-address relationships, subject to these restrictions:

- Explicitly unsigned calculations involving the retained unsigned result have 32-bit width. Left shifts discard bits beyond that width.
- Signed left shifts do not acquire unsigned wrapping semantics merely because their results are used as addresses.
- Signed multiplication and signed shifting are distinct operations. Overflow or negative operands may prevent a portable numerical interpretation.
- Narrowing a stored value to eight bits does not make its address calculation valid.
- Pointer-to-integer conversion, integer-to-pointer conversion, address truncation, and address wrapping are **documented_only**.
- A signed 32-bit intermediate subjected to a right shift by 32 positions has no established concrete result.

Bit positions are numbered from zero at the least significant bit.

### Written-value contract

The 42 byte writes form five successive provenance groups. Dependency calls occur within and between these groups; they are not contiguous batches of stores.

| Byte-write ordinals | Count | Required stored pattern |
|---|---:|---|
| 1–6 | 6 | Incoming byte |
| 7 | 1 | Low eight bits of that write’s calculated destination word |
| 8–20 | 13 | Low eight bits of the retained unsigned result after a three-position unsigned left shift |
| 21 | 1 | Original bits 19–26 of the retained unsigned result |
| 22–42 | 21 | Upper three bits of a captured high byte of the auxiliary product |

A destination may alias another destination, either read range, the global, or the four-byte output location. Nothing establishes disjoint storage.

Fresh dependency results are separate observations. Equal results are possible, but equality is not implied by repeated use of the same scaling relationship.

### Initial byte effects

Each of the first six writes uses a separate ordinary result scaled by eight as its destination. Each write precedes a consumer receiving two equal operands derived from the same result by a 14-position left shift.

The seventh write has the same destination relationship but different value provenance: its stored byte comes from the destination word itself, not from the incoming byte. Its following consumer receives the two equal 14-position-shifted operands and the destination word as a third explicit argument.

Intervening F-U002 interactions include calls without explicit arguments, forwarding of an unchanged result, and forwarding of results shifted left by two positions. Their additional behavior is unavailable.

### Retained unsigned value and auxiliary product

A later dependency supplies the unsigned 32-bit result used for writes 8–20 and write 21.

For write 8, this result supplies both:

- A destination formed by a four-position unsigned left shift.
- A repeated byte formed by retaining the low eight bits after a three-position unsigned left shift.

The following consumer receives two copies of the result shifted left by 15 positions, with unsigned 32-bit semantics.

The remaining twelve destinations for this repeated byte occur in the following groups:

| Position within writes 8–20 | Destination relationship |
|---|---|
| Second | Auxiliary ambient value shifted left by 16 positions |
| Third through fifth | Separate ordinary results shifted left by 13 positions |
| Sixth | Retained auxiliary product shifted left by 12 positions |
| Seventh | Another ordinary result shifted left by 13 positions |
| Eighth through thirteenth | Separate ordinary results shifted left by three positions |

The auxiliary product is formed during the auxiliary-value stage by signed multiplication by 32,768. It is not established as an entry-time snapshot.

The associated equal-operand consumers use these relationships:

- Auxiliary-value destination: two operands shifted left by 27 positions.
- Each of the next three destinations: two operands shifted left by 24 positions.
- Product-derived destination: two operands obtained from the product by a 23-position left shift.

These signed calculations remain subject to the arithmetic restrictions above.

After the product-derived consumer, the product’s unsigned 32-bit interpretation supplies a captured high byte. The upper three bits of this captured byte determine all final 21 byte values.

### First read and global assignment

Write 14 and the first two-byte read share an ordinary address-producing result but use different addresses:

- The byte destination is formed by a 13-position left shift.
- The read begins 56 bytes beyond a base formed by signed multiplication by 4,096.

The byte write precedes the read without an intervening represented dependency interaction. The read’s consumer receives the derived base first and the loaded two-byte quantity second.

If the access ranges overlap under the applicable address semantics, the read follows the byte modification. The evidence does not establish endianness or how the loaded quantity is extended into its argument location.

After further interactions, the repeated byte is assigned to the distinguished global. This assignment occurs between writes 14 and 15 and precedes a dependency call with two explicit zero arguments.

The global’s declaration is unavailable. Consequently, the assignment does not establish an additional one-byte memory access: its destination width and assignment conversion are **documented_only**.

Writes 15–20 then use the repeated byte at scale-eight destinations. The first five precede consumers with two equal 14-position-shifted operands. Write 20 instead precedes a consumer receiving two copies of the corresponding ordinary result multiplied by four.

Before write 21, an intervening interaction also consumes an ordinary result shifted left by one position. Other nearby forwarding interactions use two-position left shifts. These calls are not all instances of one universal argument scale.

### Unsigned field transition

Write 21 stores original bits 19–26 of the retained unsigned result at a fresh scale-eight destination. Its following consumer receives two copies of that ordinary result multiplied by four.

The represented field selection can retain ten bits before byte narrowing. Only eight bits are written. Neither the intermediate width nor a possibly signed character interpretation changes the established eight-bit stored pattern.

### Final three-bit values

Writes 22–42 all store the same numerical value between zero and seven: the upper three bits of the captured product high byte.

This invariant continues across later changes in how the retained field is represented. In particular, after the second read’s preceding byte write, subsequent writes use the already-extracted value. Applying another five-position right shift would violate the established provenance.

Eighteen destinations in this group use fresh ordinary results scaled by eight. The exceptions are:

| Byte-write ordinal | Destination source and scale |
|---|---|
| 23 | Unresolved shifted intermediate, scaled by two |
| 25 | Numeric representation of a retained secondary-output pointer, shifted left by eight positions |
| 32 | Separately retained signed secondary output, shifted left by 11 positions |

The exceptional intermediate for write 23 results from a signed 32-bit quantity shifted left by two positions and then right by 32 positions. Its concrete value is **documented_only**. Neither zero, sign replication, high-word extraction, nor processor-masked shift behavior is established.

Conditional on a supported interpretation, write 23 precedes a consumer receiving two equal operands formed from that intermediate by a 12-position left shift.

A later wide-result interaction, before write 24, passes the low 32-bit pattern of a 64-bit result first and the high 32-bit pattern second. This is argument order, not memory byte order. Numerical signed interpretations of the narrowed patterns are not independently established.

Many scale-eight writes precede consumers with equal 14-position-shifted operands. This is not universal: some instead precede calls without explicit arguments, the second read’s consumer, or the paired-write consumer.

### Retained secondary outputs and second read

The pointer used for write 25 is represented at 32 bits. Its following consumer receives two equal operands derived from its numeric representation by a 19-position left shift.

The same retained pointer representation later supplies the second read’s address calculation and the unscaled destination of the four-byte write. Retaining this representation does not establish continued allocation, ownership, accessibility, or stable contents.

A distinct signed 32-bit secondary output supplies write 32’s destination and two equal 22-position-shifted consumer operands. Four subsequent interactions receive this retained word unchanged as their second explicit argument; each first argument comes from a fresh ordinary result shifted left by two positions.

Seven other secondary-output occurrences are forwarded at separate interactions. Their meanings are unavailable. They are not established as statuses, sizes, handles, or ownership tokens.

The second two-byte read follows write 36 without an intervening represented dependency call. Its address is the retained pointer’s numeric word multiplied by 128, plus 32 bytes. It is not the unscaled pointer plus 32.

Only the loaded quantity is represented as an explicit argument to this read’s consumer. No separate base argument is supplied. Endianness, extension, and conversion behavior remain **documented_only**.

### Paired writes and remaining effects

At write 38, one fresh ordinary result supplies a scale-eight byte destination and a signed value obtained by multiplication by four.

The byte write occurs first. The multiplied value is then written as four bytes through the retained, unscaled pointer. No dependency interaction is represented between these writes. Both precede a consumer receiving three copies of the multiplied value.

If the access ranges overlap, the four-byte write is later; no overlap-specific handling is represented.

Four further byte writes follow. Intervening interactions include a consumer receiving two copies of another dependency result and, later, a consumer receiving a fresh two-position-shifted result followed by the retained multiplied value.

Further ordinary interactions occur after the final byte write and before the terminal F-U003/F-U004 sequence.

## Side effects

The direct effects are not transactional. No restoration is represented after a later fault, unsupported arithmetic operation, or non-returning dependency.

Dependencies may modify the global, earlier destinations, future source memory, or state relevant to later accesses. The ordering of a write before a call does not guarantee that its value persists after the call.

No direct allocation, release, ownership transfer, or exclusive-access claim is established. A retained pointer value alone creates no demonstrated release obligation and no guarantee of referent lifetime.

There is no explicit null rejection, bounds validation, error-status interpretation, retry, recovery, or rollback. A zero result can enter address formation without visible rejection. Invalid accesses have no promised clean-error outcome.

The represented ordering does not establish atomicity, synchronization, concurrent visibility, interrupt behavior, or device-memory semantics. A four-byte access width does not by itself establish an atomic four-byte update.

## Dependencies

The following opaque IDs designate documentary roles, not recovered implementation identities.

| Function ID | Role |
|---|---|
| F-U001 | Initial interaction selected from incoming control-link state |
| F-U002 | Family of ordinary fixed-anchor interactions |
| F-U003 | Terminal mechanism receiving selector zero and a fixed site token |
| F-U004 | Callable target supplied by F-U003 |

F-U002 is a grouping only. Its occurrences need not share a target, signature, implementation, or preservation contract. They include producers, consumers, calls with unused results, and calls without explicit arguments.

Complete signatures, implicit operands, secondary-output conventions, clobbers, failure behavior, memory effects, and ownership rules are **documented_only**. Neither terminal dependency has an established ordinary-return contract.

## Acceptance examples

These examples are conditional static consequences, not executed tests. Numerical examples assume reachability, valid storage, and arithmetic and conversion semantics supporting the stated values.

### Incoming byte versus destination-derived byte

If the initial result is 3 and the incoming byte is 0xA5, the first byte destination is address 24. The following consumer receives 49,152 twice.

If write 7’s producer supplies 35, its destination word is 280 and its stored byte pattern is 0x18, regardless of whether the incoming byte is 0xA5.

### Unsigned width and field narrowing

For retained unsigned result 0x12345678, the repeated byte is 0xC0. Write 8’s destination word is 0x23456780 after 32-bit unsigned truncation.

For retained unsigned result 0x1FF80000, write 21 stores 0xFF. Although the represented intermediate field contains ten bits, the memory write remains one byte.

### Three-bit invariant

If the established captured product high byte is 0x60, every reached write from 22 through 42 stores 3. Writes after the second read do not become zero through repeated extraction.

This example does not establish wrapping for an overflowing signed product or validity of earlier signed address calculations.

### Distinct read addresses and interfaces

If the first read’s derived base is 0x1000, the read begins at 0x1038. A loaded pattern 0xBEEF is supplied after the base as the second explicit argument, subject to unresolved extension rules.

For retained pointer word 16, the second read begins at address 2,080, not 48. Only its loaded quantity is explicitly passed to the consumer.

### Wide-result order

For wide-result pattern 0x1122334455667788, the consumer receives 0x55667788 first and 0x11223344 second.

### Paired access and interruption

For paired-stage ordinary result 7, write 38 targets byte address 56. The later four-byte write stores value 28 through the retained pointer. The consumer follows both writes and receives 28 three times.

If the four-byte access fails, restoration of the preceding byte write is not promised. Likewise, no concrete write-23 address is accepted solely by choosing a familiar processor rule for the unresolved shift.

## Uncertainties

The following remain **documented_only**:

- Application intent and storage organization.
- Complete entry-state and calling-convention requirements.
- Executable interpretation and per-occurrence identity of dependencies.
- Global storage width, meaning, and assignment conversion.
- Signed overflow, signed-shift behavior, and the right shift by 32 positions.
- Pointer conversions, address truncation, and wrapping.
- Endianness, alignment requirements, and load-argument extension.
- Ownership, lifetime, concurrency, synchronization, and atomicity.
- Actual reachability and terminal behavior.
- Fidelity of the supplied representation to executable behavior.

**[INFERENCE]:** Repeated word-sized arguments suggest machine-word-oriented interactions. They do not establish a shared interface, a known record format, or universal modulo-\(2^{32}\) arithmetic.

An annotation describes omitted material as unreachable. Without the omitted material or independent reachability evidence, that annotation establishes no additional behavioral guarantee.

## Evidence

Established static evidence comprises the represented access widths and counts, the five written-value provenance groups, address and argument relationships, retained-value uses, read/write ordering landmarks, wide-result argument order, and terminal dependency sequence.

The prior draft, reviewer label, source names, and comments are not independent evidence of application semantics. No dependency implementations, complete global declaration, executable instruction semantics, or runtime observations were supplied.

No runtime tests have been performed.
