<!-- Trusted provenance: F-6fe39ff091db; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6fe39ff091db

## Purpose

F-6fe39ff091db performs an ordered sequence of indirect calls, fixed-width arithmetic, memory accesses, and a software-interrupt request. The supplied static evidence does not establish a higher-level application purpose.

Its externally relevant behavior includes byte, 16-bit, and 32-bit stores; fresh and retained memory reads; consumption of split results and auxiliary result state; accesses to low absolute addresses; and interrupt number 0xA8.

This contract is conditional on execution reaching each operation. A dependency that does not return, an inaccessible address, or an interrupt that does not resume the represented continuation can prevent subsequent effects. A conventional return and successful completion are not established.

## Interface

### Inputs

No explicit parameters are declared. Nevertheless, the represented execution consumes implicit incoming state:

| Input | Established role |
|---|---|
| Incoming continuation value | Selects the first indirect target after addition of 0xFFE. |
| Incoming address base | Receives the initial byte stores at offsets 0x11 and 0x01. |
| Incoming unsigned 32-bit word | Supplies initial byte values, shifted address material, and subsequent derivations. |
| Incoming shift operand | Supplies an early call argument after a left shift by one. |
| Ambient memory | Supplies selectors, full-width fields, and address-bearing words. |
| Dependency results | Supply addresses, stored data, and call arguments. |
| Auxiliary result state | Supplies additional 32-bit address and data values outside displayed primary results. |

Some dependency results are represented as 64 bits, with their low and high 32-bit portions consumed separately. Whether these are genuine 64-bit returns, paired register results, or an imperfectly recovered interface is `documented_only`.

### Outputs and termination

There is no established ordinary return value. Outputs comprise reached memory writes, dependency interactions, and the interrupt request.

The final represented operation is a bad-instruction termination marker. Its actual execution semantics and the original callable boundary remain `documented_only`; it is not evidence of a normal return.

### Widths and address conventions

For this contract:

- A **word** is 32 bits.
- A **byte** is eight bits.
- A **halfword** is 16 bits.
- A **scaled slot** selected by a word is the 32-bit location at four times that word plus 0x14.
- A **wide-stride slot** selected by a word is the 32-bit location at sixteen times that word plus 0x14.

These formulas do not establish arrays, object sizes, or allocation boundaries.

A **selector operation** reads an unsigned byte at a specified base plus 0x01 and uses that byte itself as an address base for a byte store at offset 0x11. Its destination therefore lies from absolute address 0x11 through 0x110. No independent table base is established.

Byte and halfword stores retain only the low eight and sixteen bits, respectively. Unsigned right shifts insert zeroes. Unsigned 32-bit arithmetic retains the low 32 bits after scaling, addition, and left shifts. Where the representation instead uses signed operands, overflow and signed-left-shift behavior remain `documented_only`.

Byte order, alignment requirements, atomicity, and the complete address-space model are not established.

### Execution requirements

Every reached indirect target must support the actual calling convention, and every reached memory access must be permitted at its calculated address and width. Continuing beyond the interrupt additionally requires its handler to resume the represented continuation.

These requirements are not checked conditions. No null rejection, bounds check, allocation check, alignment repair, or error-return protocol is established.

## Behavior

### Entry propagation and initial stores

The first dependency call precedes the initial direct writes. Its target depends on the incoming continuation value; its result supplies separate low and high words.

The low byte of the incoming unsigned word is then stored at the incoming address base plus 0x11, followed by the same base plus 0x01.

An early four-argument interaction receives, in order:

- The incoming shift operand shifted left by one.
- The first result’s high word.
- That same high word again.
- The first result’s low word shifted left by two.

Subsequent calls include immediate result forwarding and calls with no displayed arguments. Calls without displayed arguments are observable interactions, not established no-ops.

A later primary result is scaled by four. At that base, the low byte of the incoming unsigned word shifted right by 22 is stored first at offset 0x11 and then at offset 0x01. The scaled base is subsequently passed to a dependency.

The first result’s high word is stored in a dependency-selected wide-stride slot. A separate word read occurs at the incoming unsigned word shifted right by 22, plus 0x14. This **retained source word**, scaled by four, supplies a recurring selector-read base.

Another dependency-selected scaled slot receives the first result’s high word shifted right by nine.

### Initial selector and masked-value updates

A dependency produces the **initial payload**. A selector read through four times the retained source word controls a byte store of the payload shifted left by two.

After intervening calls, a fresh selector read from that same address controls a byte store of the payload masked with 0x3FFFFFFF and shifted right by 20. The full-width masked expression and the stored byte are distinct values.

A separate retained quantity is derived by shifting the initial payload left by five, masking with 0x3FFFFFFF, and shifting right by seven. That quantity is:

- Stored in the scaled slot selected by itself.
- Passed to a dependency.
- Later stored in another dependency-selected scaled slot.

The retained source word, independently masked with 0x3FFFFFFF and shifted right by seven, also supplies call arguments, including three identical arguments to one interaction.

Another result supplies a four-times-scaled value that is stored in its corresponding wide-stride slot. A subsequent result selects a scaled slot receiving the scaled value masked with 0x3FFFFFFF and shifted right by 20.

That subsequent result also supplies two selector payloads through the earlier recurring selector-read base: first its masked value shifted left by one, then its masked value shifted right by 21. Calls separate the writes, and the later write uses a fresh selector read. The later captured selector is subsequently shifted right by one for a call argument.

The masked result shifted right by eight becomes another selector-read base. Two separate selector operations through that base write zero, with dependency interactions between them.

### Paired results, repeated stores, and the halfword store

Paired-result portions are forwarded into further calls. One interaction receives a temporary stack address as its third displayed argument, with the same primary word supplied as its first and fourth arguments. The temporary region’s extent, permitted uses, and retention rights are unknown.

A retained low result word is stored in an auxiliary-state-selected scaled slot, then in a later dependency-selected scaled slot.

Let that later selection be the **record selector**. At a destination formed from an earlier retained result shifted right by nine, plus 0x34, two consecutive word stores write four times the record selector and then eight times it. No dependency call separates those stores.

At eight times the record selector plus 0x34, a later result shifted left by two is stored twice consecutively. Both writes remain part of the contract.

A selector operation through eight times the record selector writes the low byte of the record selector masked with 0x1FFFFFFF and shifted right by 19. After further calls, a fresh selector read controls a zero store.

The only explicit halfword store writes the low sixteen bits of a dependency result at four times the earlier retained right-shifted result plus 0x14. The full result is subsequently forwarded and stored as a word elsewhere.

### Scaled references and captured byte-derived addresses

Further results create scaled references stored in scaled and wide-stride slots. Calls include repeated arguments, three identical arguments, and a scaled reference paired with explicit zero.

A retained result multiplied by 0x80000 establishes another recurring selector-read base. An initial selector operation writes a returned value shifted left by two. After calls, another selector is captured and receives a zero byte. That captured byte is subsequently used, without rereading its source, for ordered word stores:

- The captured selector itself at its address plus 0x68.
- The captured selector itself in its selected scaled slot.

Calls between capture and those stores do not refresh the captured value.

A later payload sequence through the same retained base contains **two distinct selector captures**:

- The first capture controls a byte store of the later payload shifted left by two. It also supplies a subsequent call argument scaled by four.
- Dependency calls intervene before the second capture. The second controls a byte store of the later payload masked with 0x3FFFFFFF and shifted right by 20.

The subsequent word stores use the **second capture**, not the first. They write the second selector to its address plus 0x68, then write the retained payload shifted left by two to the second selector’s scaled slot. After further calls, that slot is replaced with the second selector shifted right by two. These operations do not reread the selector source.

Other results establish bases whose offset 0x24 receives the base itself and whose offset 0x14 receives separately derived data. Auxiliary result state supplies further destinations and values, including a scaled-slot store of that auxiliary word shifted left by 18.

One dependency receives a retained scaled address minus a retained selector. This subtraction does not establish a validated size or length.

### Interrupt boundary and field-byte copies

Further call groups alternate shifted-payload selector writes, masked-right-shift selector writes, and zero selector writes.

After deriving a value by shifting a dependency result left by two, the routine requests software interrupt 0xA8. All subsequent behavior is conditional on continuation after that request.

Post-interrupt operations include fresh zero selector writes and a zero store to a represented global location. The global’s storage width and overlaps are not established.

Several operations copy a field byte by reading a word at a derived base plus 0x74 and storing its low byte at that base plus 0x01.

The occurrences have different retention behavior:

- At the first such occurrence, the field is read again after the byte store to supply a call argument.
- At other occurrences, a captured full-width field is retained for later stores or arguments.
- Some later occurrences only perform the read-and-byte-store pair.

A fresh read cannot be replaced by an earlier capture, and a retained value cannot be implicitly refreshed after a dependency call.

### Post-interrupt wide-stride store and independent read

A later dependency result selects a wide-stride slot. The routine writes four times that result as a word at sixteen times the result plus 0x14.

**Before the next dependency call**, it performs a distinct word read at four times the same result plus 0x14. The read word’s unsigned upper byte—its value shifted right by 24—is retained as a new selector-read base.

These addresses differ in general. The read must not be described as obtaining the preceding stored value. It obtains that value only if the calculated addresses alias and the execution environment otherwise permits that interpretation.

The following call receives the four-times-scaled result twice and the original result shifted left by five. Later selector operations read a byte at the retained upper-byte value plus 0x01, using fresh reads for the shifted-payload and masked-right-shift writes.

### Direct offset-0x0F store and later address chains

A retained unsigned base is formed by shifting an earlier dependency result left by 19. For a later payload, the routine performs these distinct effects in order:

- A direct byte store at the retained shifted base plus 0x0F, containing the payload shifted left by two and truncated to eight bits.
- A selector-byte read at the retained shifted base multiplied by 0x400, plus 0x01.
- A byte store at that selector plus 0x11, containing the same truncated payload.

No dependency call separates the direct store from that selector operation. Failure of the later selector read does not undo the preceding direct store.

After intervening calls, a fresh read from the same selector source controls a masked-right-shift payload-byte store.

Another retained unsigned quantity is formed by masking the shifted base with 0x3FFFFF and shifting left by eight. It is a multiple of 2²⁷. Its 32-bit product with 0x80000 is therefore zero, making the associated selector source absolute address 0x01.

Later chains also read words at offset 0x04. Those words, or right-shifted forms of them, become selector-read bases. Captured selectors and captured offset-0x74 fields supply further addresses, stores, and arguments.

### Final state-writing region

The final region continues scaled-slot and wide-stride-slot stores, paired-result forwarding, selector operations, and direct field stores.

Established effects include:

- Direct byte stores at derived offsets 0x01, 0x0D, and 0x07.
- Word stores at derived offsets 0x14, 0x24, and 0x34.
- Replacement of an earlier offset-0x34 word with a paired result’s high word.
- Repeated byte stores at a retained derived offset-0x0D destination.
- A direct byte store to absolute address 0x11.
- A byte store of a captured selector to absolute address 0x0D, followed later by a byte store of 0xC0 to that same absolute address.

One call receives twice a captured selector, followed by 0x98 and 0x260. Their meanings are not established.

A later word read at a derived offset 0x74 supplies both call arguments and another address base. A subsequent call receives a fresh word read at that new base plus 0x74.

Near the end, one paired result’s high word selects a scaled slot receiving a retained right-shifted value. Its low word, shifted left by two, supplies repeated arguments and a later dependency-selected scaled-slot store.

The final selector groups write a shifted payload byte, then a masked-right-shift payload byte through a fresh selector read. Two later selector operations write zero through a base derived from the shifted payload multiplied by 0x400. Further indirect calls precede the terminal bad-instruction marker.

## Side effects

All reached direct stores are relevant as individual events. Consecutive stores are not collapsed into final-state assignments, including identical duplicate stores.

Fresh reads remain distinct accesses. Calls may change memory subsequently read. Retained values remain captured even if their original sources change.

Calculated destinations may alias or overlap, including byte, halfword, and word accesses. Intermediate overwritten values may matter to an external observer. No synchronization, transaction boundary, rollback, or cleanup guarantee is established.

The representation shows no explicit allocation or release. This establishes neither ownership of incoming or returned addresses nor allocation-free behavior of dependencies. Dependencies may alter globals and memory; their retention, allocation, release, and preservation behavior is unknown.

No explicit error reporting or recovery protocol is present. Invalid targets, inaccessible memory, unsupported interrupt handling, and nonreturning dependencies may stop the represented progression.

## Dependencies

The following opaque IDs classify unresolved interactions. Grouping sites does not assert shared callee identity.

| ID | Interaction |
|---|---|
| F-unknown-001 | Initial indirect call selected from incoming continuation state. |
| F-unknown-002 | Remaining unresolved indirect-call sites. |
| F-unknown-003 | Interrupt 0xA8 and environment-defined handling. |
| F-unknown-004 | Represented terminal bad-instruction operation. |

F-unknown-002 includes calls with no displayed arguments and calls with one through four displayed arguments. Primary words, split result portions, and auxiliary result state are consumed.

Complete argument lists, calling conventions, target equivalence, memory preservation, ownership transfer, callbacks, and normal return behavior are `documented_only`.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Initial truncation.** If the incoming unsigned word ends in 0xAB and the first call returns, the initial stores write 0xAB at incoming-base offset 0x11 and then offset 0x01.

2. **Fresh selector reads.** A selector of 0x20 targets address 0x31. If an intervening call changes the source to 0x40, a later fresh operation targets 0x51.

3. **Full expression versus stored byte.** For payload 0x12345678, the unsigned left shift by two is 0x48D159E0; its stored byte is 0xE0. Masking the payload with 0x3FFFFFFF and shifting right by 20 produces the full-width value **0x123**. Only the subsequent byte store truncates this to **0x23**.

4. **Two later captures.** If the first later capture is 0x20 and the second is 0x40, the shifted-payload byte targets 0x31 and the masked-right-shift byte targets 0x51. The subsequent word destinations are 0xA8 and 0x114, both selected by 0x40. The latter slot first receives the retained shifted payload and later 0x10.

5. **Independent post-interrupt read.** For a selecting result of two, the wide-stride store writes eight at address 0x34. The following word read is at address 0x1C. If that read yields 0xA5123456, the retained selector-read base is 0xA5, and later selector reads use address 0xA6.

6. **Direct store before selector access.** If the retained shifted base is 0x80000 and the payload is 0x12345678, the direct store writes 0xE0 at 0x8000F. The following selector source is 0x20000001. If it yields 0x20, the selector-derived store writes 0xE0 at 0x31.

7. **Consecutive stores.** For record selector three, the shared offset-0x34 destination receives 12 and then 24. Observing final value 24 alone does not demonstrate both writes.

8. **Halfword boundary.** Result 0x1234ABCD produces 0xABCD at the halfword destination. It does not authorize a four-byte overwrite.

9. **Field-copy retention.** Field value 0x123456A5 supplies byte 0xA5. Where a second field read is represented, its value need not equal the first read.

10. **Low addresses and arithmetic collapse.** Selector zero targets 0x11 without an established null check. The later multiple-of-2²⁷ quantity multiplied by 0x80000 produces zero under unsigned 32-bit arithmetic, so its selector read occurs at 0x01.

11. **Interrupt continuation.** A nonreturning interrupt handler prevents post-interrupt effects. Resumption along the represented continuation makes those effects applicable.

## Uncertainties

**Established static evidence:** displayed access widths and order, arithmetic constants, masks, shifts, duplicate stores, separate selector captures, the independent post-interrupt read, the direct offset-0x0F store, split results, interrupt number, and terminal marker.

**Inferred intent:** recurring offsets and scaling may represent records or encoded references. No object model, reference format, or business operation is required by this contract.

**`documented_only`:** complete control-flow reliability; original callable boundary; actual termination; dependency interfaces; signed-overflow semantics; byte order; alignment; global width and overlap; low-address mapping; concurrency guarantees; temporary-storage extent; and ownership or retention rights.

## Evidence

The sole evidence is the supplied static representation, including warnings about bad instruction data and overlapping global symbols.

No dependency definitions, platform ABI, memory map, runtime trace, or implementation execution was available. No runtime tests have been performed.

Acceptance examples express conditional consequences of the represented operations, not observed execution or proof of successful completion.
