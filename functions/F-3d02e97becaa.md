<!-- Trusted provenance: F-3d02e97becaa; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3d02e97becaa

## Purpose

F-3d02e97becaa performs an ordered sequence of unresolved indirect calls, then mutates memory through computed addresses and fixed low addresses, and finally makes an unresolved indirect transfer represented as a call.

The established behavior concerns machine-word transformations, mixed-width memory accesses, captured values, and access ordering. No application-level purpose is established. Allocation, formatting, text generation, and conventional object manipulation are not behavioral guarantees.

This contract distinguishes:

- **Established static evidence:** widths, expressions, access relationships, and ordering represented in the supplied material.
- **Inferred intent:** interpretations beyond those operations; none is required for acceptance.
- **documented_only:** unresolved properties that this contract does not assign executable semantics.

Every later effect is conditional on execution reaching it. A dependency that does not return, an invalid access, or unsupported arithmetic can prevent completion.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | Unsigned 32 bits | Forwarded to the first indirect call, both unchanged and logically shifted right by two. |
| Second argument | Opaque 32 bits | Forwarded unchanged as the second argument of that call. |

The first call receives three represented arguments: the first input, the second input, and the unsigned first input divided by four with truncation toward zero.

Neither explicit input is directly dereferenced in the visible body. An unresolved dependency may nevertheless interpret either value as an address.

### Implicit inputs

Behavior also depends on:

- Incoming machine state used to locate the first indirect destination.
- Another incoming machine value used in early shifted arguments.
- Primary and secondary outputs of preceding calls.
- Existing memory at computed and fixed addresses.
- A separately stored word captured before the repeated-write region.
- The destination and calling convention of the final transfer.

These inputs prevent a contract based solely on the two explicit arguments. Their initialization and calling conventions are **documented_only**.

### Outputs, preconditions, and ownership

No explicit return value, success status, output length, or returned pointer is represented. A return follows the final indirect call in the supplied representation; actual returnability is unresolved.

Complete, non-faulting execution requires every reached destination to be callable and every reached memory access to be supported. The body does not visibly validate addresses, bounds, alignment, allocation, or dependency results.

No ownership policy is established. There is no directly identified allocation or release operation. Unknown dependencies may retain, modify, or release referenced storage; this contract assumes neither that they do so nor that they refrain.

## Behavior

### Dependency-driven preparation

The preparation is represented as straight-line execution with a fixed ordering of indirect call sites and no visible conditional branches or loops.

The first destination is formed from incoming machine state plus displacement 0xffe. Later preparation destinations are formed from embedded execution locations plus the same displacement. This establishes computed destinations, not verified ordinary helper interfaces.

The sequence includes calls with:

- No explicit arguments shown.
- One to four represented arguments.
- Results represented as 32-bit words or 64-bit pairs.
- Arguments derived from recent results, saved earlier results, and secondary machine outputs.
- Arguments that are explicitly zero or become zero through represented transformations.

A call with no shown arguments may still depend on registers, memory, or an unrecovered convention. No dependency result is visibly checked for failure. In particular, zero does not establish an early exit, and calls with zero-valued arguments remain distinct events.

The complete preparation-call interface is **documented_only**. The established constraints are its represented ordering and data dependencies; this contract does not supply missing callee identities or preservation guarantees.

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and selected 64-bit results. Address calculations predominantly use represented 32-bit values.

For a 64-bit result, the low word contains bits 0–31 and the high word bits 32–63. Unsigned shifts of the full result by 34, 36, and 44 correspond respectively to logical right shifts of the high word by 2, 4, and 12.

Preparation uses low-field masks of several widths, including 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits, plus a single-bit mask. Mask placement matters: masking before a shift is not interchangeable with shifting a wider value without that mask.

Unsigned right shifts are logical. Unsigned 32-bit left shifts retain the resulting 32-bit value. Signed left shifts, signed multiplication, and signed address arithmetic also occur; portable semantics do not establish wrapping behavior for all operands. Any interpretation that treats these as wrapping machine-word operations is conditional, not a supplied target guarantee.

Byte-valued reads used as unsigned words are zero-extended. Byte and halfword stores represent narrow writes, not whole-word replacements. Byte order, alignment behavior, and the treatment of signed narrowing conversions remain target-dependent where relevant.

### Boundary values for direct mutation

The direct-memory region uses the following descriptive values. These are contract labels, not data-structure types:

| Label | Meaning |
|---|---|
| Shifted base | A preceding low-word result shifted left by 25. |
| Scaled base | A separate preceding signed result multiplied by \(2^{25}\). |
| Small index | A preceding result shifted left by eight, masked to 15 low bits, then logically shifted right by six. |
| Doubled index | Twice the small index. |
| Saved shifted word | Another preceding result shifted left by eight. |
| Final pair | The last represented 64-bit result before direct mutation. |

Under a 32-bit word interpretation, the small index is a multiple of four from 0 through 508. The doubled index is a multiple of eight from 0 through 1016. Neither is established as an unrestricted pointer.

### Initial mutation and low-address state

The first direct word store places the shifted base at offset 0x14 from the final pair’s high word. A byte at shifted-base offset 9 then receives the narrow high word. A word at the final pair’s low word multiplied by 256, plus 0x54, receives the scaled base. The byte at shifted-base offset 9 is then overwritten with the narrow shifted base.

The subsequent ordering is significant: scaled-base offset 0x14 is cleared; a byte is read at scaled-base offset 5; doubled-index offset 0x14 is cleared; the captured byte is widened into a word at scaled-base offset 0x34; and scaled-base offset 0x14 is loaded again. That reload is followed by another clear at doubled-index offset 0x14 and two consecutive equal byte stores at doubled-index offset 0x15.

The reload must not automatically become zero. Intervening computed accesses may overlap, and ordinary nonvolatile storage is not established.

Next, the byte at absolute address 0x05 is read and widened into a base. The byte at absolute address 0x01 receives the narrow doubled index. The byte-derived base’s offset 0x15 receives the narrow small index.

The scaled base’s offset 0x11 temporarily receives the narrow saved shifted word. Between that store and its replacement by zero, the saved shifted word is stored at offset 0x54 from the previously reloaded scaled-base field.

A word at byte-derived-base offset 0x54 is then captured before that field is replaced. This old word becomes the **root value** used below. The doubled index’s offset 0x34 receives the small index.

### Linked and scaled updates

The next region interleaves loads with stores through the root value, the doubled index, the scaled base, and newly loaded bases. Represented word offsets include 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74; byte offsets include 5, 9, 0x0d, 0x11, and 0x15.

Important relationships include:

- A base loaded from scaled-base offset 0x74 receives both shifted arithmetic values and, later, the saved shifted word at offset 0x54.
- A destination found through doubled-index offset 0x74 receives a value obtained by loading that offset again. These are separate loads; equality is not guaranteed under all memory models.
- Root offset 0x24 receives the root itself twice, interleaved with byte stores elsewhere.
- Absolute word address 0x54 receives twice the root. Absolute byte address 0x15 receives the narrow doubled index.
- Four times the root is repeatedly used as a base, while eight times the root is stored in other fields.
- A byte loaded at a computed offset 5 is widened and used directly as a base for an offset-0x74 word load.
- Loads at offsets 4 and 0x64 introduce further bases. Repeated byte loads at offset 5 remain separate accesses.

Fields sometimes receive their own base value. These patterns do not establish links, headers, counters, object sizes, or allocation boundaries.

For the remaining regions, define:

- **Link value:** the later offset-0x74 word obtained through a widened offset-5 byte.
- **Doubled link:** twice that link value.
- **Fourfold link:** four times that link value.
- **Adjusted value:** four times the root, minus 0x96.
- **Work base:** four times the adjusted value.
- **Captured base:** the separately stored word read before the fixed-address 0x60 store.

All scaling and subtraction remain subject to the arithmetic qualifications above.

### Constants and captured-base ordering

The constant-write region stores 0x3a through three widths: a byte at the fourfold link, a halfword at eight times the link value, and a word at fourfold-link offset 0x20.

Work-base offset 0x20 receives four ordered word stores: 0x20, 0x2f, the zero-extended byte read from work-base offset 4, and 0x20 again. The byte read occurs between the second and third stores.

**After those stores, the separately stored base word is loaded. Only then is the word 0x20 written at absolute address 0x60.** The repeated region uses this captured base value, not fresh loads of its storage location.

Consequently, an overlap between the separately stored word and a later store cannot redirect the repeated writes by changing that stored word. The captured value is already established.

### Repeated cross-base writes

Each repeated group has four ordered stores:

- A word at offset 0x54 from an eightfold base receives the fourfold link.
- Captured-base offset 0x19 receives the narrow work base.
- Work-base offset 0x11 receives the narrow captured base.
- Captured-base offset 0x34 receives that eightfold base.

The first group uses eight times the root. Subsequent groups use eight times the adjusted value.

The captured base and both narrow values are reused throughout. There is no represented reload of the separately stored base between groups. Even equal stores remain separate represented events.

This is a finite expanded sequence, not an established runtime loop. Its exact group count is **documented_only** here; a single group is not a trace-equivalent replacement.

### Final fixed-address accesses and interleaved mutations

The final region must preserve access order, not merely final values.

It begins by capturing a word from absolute address 0xa9, then a word from fourfold-link offset 0x74. **After both loads**, absolute byte address 0x3a receives the narrow result of eight times the adjusted value plus 0x30, as represented through byte-sized conversion and arithmetic. **Only after this byte store** are words captured from doubled-link offset 0x14 and work-base offset 4.

The doubled link’s offset 0x0d then receives the previously retained narrow work base. Work-base offset 8 receives 0x6c; offsets 0x0d and 9 receive the retained narrow captured base. Doubled-link offset 0x54 receives the doubled link itself.

Absolute byte address 0x67 next receives the narrow word captured from 0xa9. A word is then loaded from doubled-link offset 0x44. **That computed load occurs before the read of 0x67 whose value is written to absolute byte address 0x21.** Thus the 0x21 update is not specified as a direct reuse of the earlier 0xa9 value.

The offset-0x44 word supplies a byte store at work-base offset 0x10 and a word store at captured-base offset 0x54. It also supplies the signed operand of a right-shift expression, whose count is the low byte of the work base; the narrow result is stored at doubled-link offset 1. Captured-base offset 0x54 is then overwritten with the work base.

For this signed right-shift expression, nonnegative operands and counts from 0 through 31 have the ordinary quotient-by-power-of-two interpretation. **Negative-operand behavior is documented_only:** portable signed-shift rules do not establish arithmetic right shift without target evidence. Counts of 32 or greater are also **documented_only**. This contract supplies neither sign-fill nor masked-count behavior for those cases.

A word is next read from work-base offset 0x40. The earlier work-base offset-4 capture is stored at captured-base offset 0x74, and the new offset-0x40 value is stored at work-base offset 0x10. Captured-base offset 0x44 receives the doubled link.

There are then **two additional reads of absolute byte address 0x67**, each supplying a separate byte store at work-base offset 9:

- The first follows the captured-base offset-0x44 store. It precedes a byte store at doubled-link offset 9, a word store of the saved 0xa9 value at work-base offset 0x44, and a word load from work-base offset 0x54.
- The second follows that offset-0x54 load. It precedes the remaining restoration and linked updates.

Neither reread may be replaced unconditionally by the earlier value read for address 0x21. Intervening computed accesses may overlap 0x67.

The word just loaded from work-base offset 0x54 becomes the **late base**. Its offset 0x0d receives the narrow saved fourfold-link offset-0x74 word. The saved doubled-link offset-0x14 word is restored into doubled-link offset 0x54. A word is then captured from work-base offset 0x14.

Doubled-link offset 0x11 receives the narrow saved fourfold-link field. Work-base offset 9 and offset 0x44 receive, respectively, the narrow and full late base.

Finally, a word loaded from doubled-link offset 4 becomes the **terminal base**. A halfword at twice that base receives 0x65, followed by a load from terminal-base offset 0x64. The late base receives the narrow saved work-base offset-0x14 value at offset 0x11 and decimal 100 at offset 0x54.

A word is then captured from terminal-base offset 0x74, followed by a word load from doubled-link offset 0x64. The terminal base’s narrow value is stored at doubled-link offset 9. The last loaded base receives the terminal-base offset-0x64 value at offset 0x54, and a word at twice that latter value receives the last loaded base.

The final indirect call has four represented arguments:

1. 0x72.
2. The captured terminal-base offset-0x64 word.
3. The earlier saved doubled-link offset-0x14 word.
4. The captured terminal-base offset-0x74 word.

Their positions are established; the evaluation order of independent argument expressions is not separately established.

## Side effects

Direct effects include byte, halfword, and word stores; fixed low-address accesses; overwritten intermediate values; repeated equal stores; and dereferences of values obtained from mutable memory.

No distinctness guarantee exists between computed bases, fixed addresses, or fields. Partial writes may overlap words, including words used later as addresses. A final-memory-only interpretation loses represented access events and may change later load results.

No synchronization, atomicity, rollback, or transactional boundary is shown. Earlier writes have no promised reversal if a later operation fails.

Dependencies may change memory or globals before the direct region. Their state preservation, ownership effects, exceptions, and return behavior remain unknown.

## Dependencies

The supplied dependency map provides only F-3d02e97becaa. It supplies no opaque function IDs for the indirect destinations.

Those destinations therefore remain **documented_only**, without invented IDs or claims that different call sites resolve to the same implementation. They comprise the incoming-state-derived first call, the ordered computed-call sequence, and the final indirect transfer.

For each unresolved dependency, the actual interface, implicit inputs, secondary outputs, global effects, memory ownership, failure behavior, and return guarantees are unknown.

## Acceptance examples

These are conditional static examples, not executed tests.

### Input forwarding and pair extraction

A first input of 7 produces first-call arguments 7, the unchanged second input, and 1. Input 0xffffffff produces a third argument of 0x3fffffff.

A 64-bit result of 0x123456789abcdef0 has low word 0x9abcdef0 and high word 0x12345678. Its unsigned shift by 36 yields 0x01234567. This establishes no memory byte order.

### Bounded index

Under a 32-bit word interpretation, an index-producing input of 0x7f yields small index 508 and doubled index 1016. Input 0x80 yields zero. Treating the masked intermediate as an unrestricted 15-bit index changes behavior.

### Captured base

If the separately stored word yields address value 0x1000, repeated-group accesses use offsets from 0x1000 even if the subsequent absolute-address 0x60 store or another store changes the original storage location. This does not guarantee that memory at those computed destinations remains unchanged.

### Fixed-address ordering and rereads

If a computed access overlapping 0x67 changes its byte after the update of 0x21, a later work-base offset-9 store may receive a different byte. The two later reads of 0x67 are also separated by memory accesses and need not agree.

Likewise, the absolute 0x3a store precedes the saved doubled-link offset-0x14 and work-base offset-4 loads. If either load overlaps that byte, acceptance must account for the preceding store.

### Signed shift boundary

If the final signed-shift operand is 64 and the count is 2, the shifted value is 16 before narrowing. A negative operand does not establish sign-filling behavior. A count of 32 does not establish masking to zero.

### Intermediate effects and failure

On write-observable memory, the four work-base offset-0x20 stores remain distinct events. Keeping only the final 0x20 is insufficient.

If a dependency does not return, later effects are not required. A later fault carries no promised rollback. Reaching the final transfer establishes its represented arguments, not an invented success result.

## Uncertainties

The following remain **documented_only**:

- Application purpose and data-structure meaning.
- Indirect destination identities and actual interfaces.
- Implicit machine inputs and secondary-output conventions.
- Complete independently validated preparation-call trace.
- Exact repeated-group count.
- Endianness, alignment, address validity, and low-address accessibility.
- Ordinary, volatile, device, or otherwise observable memory semantics.
- Signed overflow, negative left shifts, narrowing details, and address wrapping.
- Negative-operand signed right shifts and oversized shift counts.
- Alias relationships, storage lifetimes, ownership, concurrency, and reentrancy.
- Actual final-transfer behavior and returnability.

## Evidence

This contract derives from the supplied static representation, not from the prior draft’s claims or comments as independent authority.

Established evidence includes explicit input widths, first-call forwarding, ordered indirect calls, masks and shifts, mixed-width accesses, captured-base loading before the 0x60 store, the placement of the 0x3a store, all three final reads of 0x67, and the final four-argument transfer.

No implementation beyond the supplied representation was accessed. No runtime tests, smoke runs, memory traces, or dependency executions have been performed. The acceptance examples are conditional consequences of static evidence, not observed execution results.
