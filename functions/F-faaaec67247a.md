<!-- Trusted provenance: F-faaaec67247a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-faaaec67247a

## Purpose

F-faaaec67247a exposes a long sequence of indirect calls, computed memory accesses, integer transformations, and a software interrupt with immediate value 0xA8. Its visible updates include byte, halfword, and word stores, including byte stores to absolute addresses 0x0D and 0x11.

No application-level purpose is established. Scaling and repeated offsets do not establish an object layout, allocator, device protocol, or ownership scheme.

This contract describes static evidence, not verified execution. The supplied representation warns of unreliable instruction recovery and overlapping global storage. All effects are conditional on execution reaching them.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no declared return value. No ordinary return is recovered.

Implicit inputs include:

- Incoming execution-link state used to calculate the first indirect destination.
- An incoming 32-bit word supplying an initial shift count and byte value.
- An incoming address supplying early selector bytes.
- Ordinary 32-bit dependency results.
- Results represented as 64-bit pairs, consumed as low and high 32-bit halves.
- Secondary register-channel values exposed after calls.
- Memory at computed addresses.

Secondary-channel values are not established as initialized outputs or preserved inputs. Their interpretation requires an unavailable execution-convention contract.

One call receives an address within the current stack area. The accessible extent, initialization, retention permission, and usable lifetime are unknown.

### Widths and arithmetic

| Quantity or access | Represented width |
|---|---:|
| Selector and byte store | 8 bits |
| Halfword store | 16 bits |
| Ordinary scalar, address expression, and word access | 32 bits |
| Paired result | 64 bits, divided into two 32-bit halves |

Byte and halfword stores retain the low 8 or 16 bits. Converting a loaded word to a byte selects its numeric low byte, not necessarily its lowest-addressed byte.

Unsigned arithmetic uses 32-bit values, with addition, multiplication, and left shifts reduced to that width. Signed multiplication, signed left shifts, and signed/unsigned conversions also occur. Overflowing signed operations and out-of-range conversions remain **documented_only**; this contract does not silently replace them with unsigned wrapping.

The initial right-shift count is bits 22–29 of the incoming word, ranging from 0 to 255. The shifted operand is a signed 32-bit call result. Counts at least 32 and right shifts of negative values require target semantics not supplied here.

### Preconditions and errors

An uninterrupted trace requires executable indirect destinations, compatible calling conventions, permitted memory accesses, adequate alignment where required, returning dependencies, and interrupt resumption.

No explicit validation, error result, rollback, or recovery path is shown. A fault or nonreturn may leave an already-executed prefix of effects committed.

## Behavior

### Ordering conventions

The recovered body has no explicit loop or conditional branch. Calls and the interrupt can nevertheless fault, fail to return, or alter accessible state.

A **selector update** reads an unsigned byte at a base plus 1, then writes a byte at the selector’s numeric value plus 0x11. Such destinations range from 0x11 through 0x110.

A **scaled slot** is a word destination at four times an index plus 0x14.

Unless explicitly retained, selector values are freshly read. Retained scalars are distinct from later memory reads. Intervening dependencies must not be assumed to preserve globals or earlier writes.

### 1. Entry and initial selectors

The first indirect destination is derived from incoming execution-link state. A subsequent call supplies the signed operand for the initial right shift. The result becomes an unsigned working word.

After further calls, a selector read through the incoming address selects a byte destination receiving the low byte of the incoming word shifted right by 22.

Calls forward an unresolved secondary-channel value and an ordinary result. Later, a fresh selector read through the same incoming address selects a zero write. The two destinations need not agree. A following call receives another result shifted left by two.

### 2. Early pairs, stack exposure, and consecutive word writes

One paired result supplies a call with its low half shifted left by two, its high half, and its low half shifted left by 29.

A second pair supplies a call with its low half, high half, a stack-area address, and the low half again. The low half is retained across another call and stored in a scaled slot selected by a secondary-channel value. A following call receives that index shifted left by four.

Later forwarding includes an ordinary result and the top byte of the initial working word. A fresh call-selected index identifies another scaled slot receiving the retained low half.

Two consecutive word stores then target the initial working word shifted right by nine, plus 0x34. They write four times the fresh index, then eight times that index. Neither event is omitted.

A later call receives the working word shifted right by 19, an unresolved secondary value, and the fresh index shifted left by five.

### 3. Duplicate writes and halfword storage

A later result shifted left by two is stored twice consecutively at eight times the preceding index plus 0x34.

Following calls, a selector update based on eight times that index writes the low byte of the index masked to 29 bits and shifted right by 19. A paired result supplies low and high halves to another call, together with the masked index shifted right by 12.

After further calls, a fresh selector read through the same base selects a zero write. Later forwarding includes one shifted result passed twice.

A new ordinary word is truncated to 16 bits and stored at four times the initial working word shifted right by nine, plus 0x14. The full word is then forwarded and, after another result selects a destination, stored in a scaled slot. The halfword operation does not establish replacement of an entire word.

### 4. Retained scales and selectors

The middle sequence repeatedly retains values across calls. Established relationships include:

- A preceding index shifted left by four is stored in a fresh scaled slot.
- Four times an index is stored at sixteen times that index plus 0x14.
- A scaled value is forwarded with zero, then stored in a later scaled slot.
- A scaled value is passed in three argument positions.
- Another scaled value is passed twice alongside its original index shifted left by five.

A retained index multiplied by 0x80000 supplies a selector base. A selector update writes a result shifted left by two, truncated to a byte. After calls, a fresh selector selects a zero write.

That latter selector is retained as an unsigned byte. Following more calls, two word stores write it at its own numeric value plus 0x68 and at its scaled slot. A call receives it in argument positions one, two, and four, with zero third. A later call-selected scaled slot also receives it.

### 5. Extracted fields and an unscaled destination

Another selector cycle writes the low byte of a fresh unsigned result shifted left by two. After calls, a fresh selector receives the low byte of that result masked to 30 bits and shifted right by 20.

The second selector is retained. Following calls, its value is stored as a word at itself plus 0x68, and its scaled slot receives the earlier result shifted left by two. A call receives the selector four times. After further calls, the same scaled slot receives the selector shifted right by two.

A fresh unsigned result supplies two ordered word stores: its four-times-scaled value is stored at that scaled value plus 0x24, then the retained selector shifted left by three is stored at the scaled value plus 0x14.

The fresh result masked to 30 bits and shifted right by 20 selects additional destinations. At the extracted value plus 0x24, the routine stores the extracted value; at plus 0x14, it stores four times a later result.

A secondary-channel word selects a scaled slot receiving that word shifted left by 18. The word is retained. A dependency receives the difference between a scaled result and the earlier retained selector.

An ordinary returned word is forwarded with the retained secondary word shifted right by two. After further calls, that same ordinary result is stored at the secondary word **plus 0x14, without multiplication by four**.

Later, the retained secondary word multiplied by 0x40000 is stored at that word multiplied by 0x100000, plus 0x14. The retained product also reaches a later call-selected scaled slot. Further paired forwarding and scaled-slot stores follow.

### 6. Byte cycles and interrupt

Additional selector cycles write a result shifted left by two, its masked right-shifted extraction, and zero, with calls and fresh selector reads between updates. Two successive zero-update groups remain separate events.

A fresh result shifted left by two is retained before software interrupt 0xA8. If execution resumes, another selector-mediated zero write occurs. A call then receives the retained shifted value in its first three positions and zero fourth.

Later selector bases use that retained unsigned value shifted right by two. Interrupt service, preservation, and resumption rules remain unknown.

### 7. Global clear and word-to-byte transfers

Following more calls and selector clears, a global location is assigned zero. Its width and overlapping-symbol relationships are unresolved. A selector clear follows.

A call result multiplied by four supplies a transfer base. The routine reads a word at plus 0x74 and stores its low byte at plus 1. It then reads the word at plus 0x74 again for call arguments. The byte store separates these distinct reads.

A later transfer saves its loaded word before writing the low byte. After calls, the saved full word is stored in a scaled slot selected by a secondary-channel value. Another call-selected scaled slot receives an explicit word-sized zero.

### 8. Derived selectors and two distinct plus-4 snapshots

Further operations store four times a returned index at sixteen times that index plus 0x14. A word read at four times the index plus 0x14 supplies its top byte as a selector base. Shifted-result and extracted-byte selector updates follow.

A separately retained derived base receives a byte directly at plus 0x0F. The same byte is written through a selector based on that derived base multiplied by 0x400. Following calls, a fresh selector through the multiplied base receives an extracted byte.

The retained derived base masked to 22 bits and shifted left by eight supplies another unsigned derived value. Its product with 0x80000 supplies two selector-mediated zero writes separated by calls. The second selector is retained and participates in a word-to-byte transfer at offsets +0x74 and +1. Another call-selected transfer follows.

The derived value’s product with 0x100000 then supplies another selector base:

- A fresh selector read selects a zero write.
- Calls intervene, including production and forwarding of an ordinary result retained for the first snapshot.
- A fresh selector read through the same base selects a byte write containing the base’s **unsigned top byte**, obtained by shifting its 32-bit representation right by 24.

These updates precede both snapshots. They remain separate reads and writes even if their values agree. Under defined evaluation of the preceding 32-bit expressions, the derived value has at least 27 low zero bits, so both large unsigned products reduce to zero. This arithmetic observation does not remove any access or call.

The snapshots have different address origins:

1. **First snapshot:** after further calls, a fresh result shifted left by two is retained separately. A word is read at the earlier retained dependency result plus 4. This saved word supplies the base for a selector-mediated clear. After calls, the saved word shifted right by two supplies another selector base. That selector is retained and cleared.

2. **Second snapshot:** after additional calls, a word is read at the separately retained shifted-result address plus 4. Next, a word is read at the retained selector plus 0x74, and its low byte is stored at the selector plus 1. A call receives that latter word and shifted arguments; another call produces an ordinary result. Only then is the saved second snapshot shifted right by 22.

The second snapshot’s shifted value later supplies a nine-bit-masked form shifted left by 21 in two call arguments, and a form shifted left by 23 stored in a later scaled slot. Neither use reloads the snapshot.

### 9. Late word, byte, and absolute-address writes

An unsigned result supplies a retained four-times-scaled value. That value is stored at sixteen times the result plus 0x14. The result masked to 30 bits is retained and forwarded; a fresh destination index selects a scaled slot receiving the masked result.

The following relationships distinguish that destination index, the retained four-times-scaled value, and a subsequent fresh unsigned result:

- Eight times the destination index is written as a byte at an earlier retained word-derived address plus 1.
- The fresh result shifted left by two is stored at eight times the destination index plus 0x34.
- Calls intervene, and the fresh result masked to 30 bits is retained.
- After a paired return, the truncated eight-times-index value is written at this **retained masked result plus 1**.
- Immediately afterward, the pair’s high half is stored at the eight-times-index base plus 0x34.

The two byte destinations have different derivations. Equality and preservation of the earlier byte are not guaranteed.

After further calls, sixteen times the destination index is written as a byte at the fresh result’s masked extraction plus 0x11. The low byte of the retained four-times-scaled value is then stored at sixteen times the destination index plus 0x0D.

Following intervening calls, absolute byte address 0x11 receives the truncated sixteen-times-index value. Immediately afterward, the store at sixteen-times-index plus 0x0D is performed **again**, with the same retained source. Unknown dependency effects prevent treating this second event as redundant.

After more calls, a new unsigned result is obtained. Before deriving its new base, the routine performs two adjacent stores through the earlier retained masked result:

- A 32-bit store at plus 0x14 writes the retained four-times-scaled value.
- A byte store at plus 0x0D writes the truncated doubled masked result.

The new unsigned result determines a base equal to 32 times itself. Its value shifted left by seven is retained across calls. After those calls, a word store at the new base plus 0x14 writes that retained shifted value. Immediately afterward, a byte store at plus 0x0D writes a later result shifted left by two, truncated to a byte.

Further calls precede a byte store at an extracted address plus 7 and a selector update through the 32-times-result base. A later fresh selector is retained when its destination is cleared.

After additional calls, a byte derived from an earlier unsigned result shifted right by three is saved and written at the 32-times-result base plus 0x0D. Absolute address 0x0D then receives the retained selector. A call receives twice that selector, 0x98, and 0x260.

After intervening calls, the saved byte is written at twice the selector plus 0x0D. Absolute address 0x0D then receives 0xC0.

### 10. Final retained values and termination

A fresh result shifted left by two is stored at twice the retained selector plus 0x24. A word at that base plus 0x74 is retained and forwarded with its doubled value, the fresh result shifted left by five, and the loaded word masked to 31 bits and shifted right by two.

After calls, the fresh result shifted left by five is stored at the retained loaded word plus 0x24. A word at that loaded-word address plus 0x74 is read and forwarded.

The final paired sequence preserves these relationships:

- The first pair’s high half selects a scaled slot receiving an earlier retained ordinary result shifted right by three.
- The first pair’s low half shifted left by two is retained separately.
- A call receives that shifted low half three times and the first pair’s high half shifted right by three fourth.
- A second pair supplies another call with low half, high half, low half again, and high half shifted right by three.
- After further calls, a fresh index selects a scaled slot receiving the retained shifted low half of the **first** pair.

A final byte cycle uses the earlier retained loaded word as selector base, writing a fresh result shifted left by two and then its masked extraction. Two later selector-mediated zero writes use the retained shifted result multiplied by 0x400 as base, with intervening calls.

Additional calls precede an invalid-instruction termination marker. This does not establish successful completion, intentional halting, or an ordinary return.

## Side effects

The established surface includes computed reads and writes, absolute low-address writes, indirect execution, stack-address exposure, a global clear, and interrupt invocation.

No explicit allocation, release, ownership transfer, transaction, or rollback is identified. Passing an address does not establish permission to retain or release it.

Addresses can alias, and different-width accesses can overlap. Dependencies can modify selector bytes or shared state. A clear is therefore an event, not a persistent cleared-state guarantee. Reentrancy and thread safety are not established.

## Dependencies

Only the subject has a supplied concrete opaque identity. These additional opaque IDs distinguish unresolved dependency roles, not proven destination identities:

| Opaque ID | Role |
|---|---|
| F-opaque-001 | Initial execution-link-derived call |
| F-opaque-002 | Other unresolved indirect calls |
| F-opaque-003 | Calls represented as yielding 64-bit pairs |
| F-opaque-004 | Call receiving a stack-area address |
| F-opaque-005 | Interrupt boundary with immediate 0xA8 |

Argument and result relationships are established only where described. Preservation, ownership, memory effects, and termination contracts are unknown.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume required accesses and arithmetic are permitted.

1. **Fresh selectors:** selector values 3 and later 7 select byte destinations 0x14 and 0x18. Intervening calls may redirect the later update.

2. **Width:** a source of 0x43 shifted left by two supplies byte 0x0C. A halfword source of 0x1234ABCD stores 0xABCD, not a full-word replacement.

3. **Repeated events:** an early index of 5 produces consecutive same-address word stores of 20 and 40. The separate duplicate-store site likewise requires both stores.

4. **Unscaled destination:** a retained secondary word of 0x100 and saved ordinary result of 0x12345678 require the unscaled store at 0x114, not 0x414. Intervening return values do not replace its source.

5. **Derived-base updates:** if the unsigned derived value is 0x08000000, multiplication by 0x100000 reduces to zero. The selector-mediated zero write and later top-byte write each read a selector at address 1; calls may make their destinations differ.

6. **Distinct snapshots:** an earlier retained address of 0x1000 supplies the first snapshot from 0x1004. A separately retained shifted address of 0x2000 supplies the second from 0x2004. Saving 0x00800000 in the second snapshot yields 2 upon its later unsigned right shift by 22, despite subsequent memory changes.

7. **Two late byte destinations:** with destination index 2, earlier word-derived address 0x3000, and fresh masked result 0x1000, the two byte stores write 0x10 at 0x3001 and 0x1001. The second precedes the paired high-half word store at 0x44.

8. **Late word stores:** if the retained four-times-scaled value is 12 and the retained masked result is 0x1000, address 0x1014 receives word 12 immediately before the byte update at 0x100D. Separately, a new unsigned result of 3 determines base 0x60 and retained shifted value 0x180; after calls, address 0x74 receives word 0x180 before the byte update at 0x6D.

9. **Repeated plus-0x0D store:** both stores at sixteen-times-index plus 0x0D occur. The second immediately follows the absolute 0x11 byte store, regardless of intervening dependency changes.

10. **Final pairs:** an earlier retained result of 0x90, first-pair low half 3 and high half 5, and later slot index 9 produce word 0x12 at 0x28 and later word 12 at 0x38. The second pair does not replace 12.

11. **Failure boundary:** a shift count of 40 has no unconditional specified result. A nonresuming interrupt requires neither later effects nor rollback.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid execution environment, and recovered-flow reachability.
- ABI, incoming state requirements, and secondary-channel validity.
- Concrete dependency identities, preservation, ownership, and termination.
- Signed overflow, invalid shifts, negative signed right shifts, and out-of-range conversions.
- Endianness, alignment, address mapping, aliasing, and external memory behavior.
- Global-clear width and storage overlap.
- Stack exposure extent and retention safety.
- Interrupt effects and terminal-region behavior.

Packed-field processing and structured storage are possible inferred intentions, not established semantics.

## Evidence

Evidence consists solely of the supplied static representation and opaque dependency mapping. It establishes displayed access widths, arithmetic dependencies, retained-value uses, call boundaries, repeated accesses, the interrupt immediate, and the terminal recovery warning.

In particular, the representation distinguishes the two late plus-1 byte destinations, both late word stores and their adjacent byte updates, the repeated sixteen-times-index plus-0x0D store, and the ordered derived-base zero/top-byte selector updates before the snapshots.

No dependency implementations, ABI specification, target instruction semantics, memory map, or execution traces were supplied. No runtime tests have been performed.
