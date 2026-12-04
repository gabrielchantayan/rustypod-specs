<!-- Trusted provenance: F-c982a9faaf22; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c982a9faaf22

## Purpose

F-c982a9faaf22 performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, then enters an unconditional repeating call-and-write cycle. The supplied static representation contains no normal return.

Its application-level purpose is unknown. Clearing storage, splitting packed values, and repeatedly writing related locations suggest initialization or control-state manipulation, but these are **inferred intent**, not established requirements. No particular device, protocol, object model, or subsystem is established.

This contract distinguishes:

- **Established static evidence:** operations, data dependencies, and ordering visible in the supplied representation.
- **Inferred intent:** interpretations that add no behavioral guarantees.
- **documented_only:** details not resolved by the supplied evidence.

Every described later operation is conditional on execution reaching it. A dependency may not return, and a memory access may fault. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use is visible. |
| Second | Opaque 32-bit value | No explicit use is visible. |
| Third | Pointer to 16-bit storage, also converted to a 32-bit numeric address | Supplies address-derived call arguments and initial halfword-write destinations. |
| Fourth | Opaque 16-bit value | Supplies several initial halfword-store payloads. |

Absence of an explicit use does not establish machine-level irrelevance of the first two inputs. Implicit register inputs and complete dependency interfaces are unresolved.

The third input is not established as a conventional buffer. There is no visible length, bounds check, or null check. Its address is multiplied and shifted numerically; validity of the originally pointed-to halfword does not establish validity of the derived destinations.

### Implicit inputs and shared storage

Execution also depends on incoming control context, an incoming byte with no visible initialization, shared storage, dependency results, secondary register outputs, and memory used as addresses or payloads.

For clarity, this document assigns descriptive labels to shared storage. These labels do not assert object identity, disjointness, or application meaning:

| Label | Role in this contract |
|---|---|
| **branch source** | Shared 32-bit value captured before the early masked condition. |
| **scaling source** | Shared scalar referenced separately for the clearing group immediately after the initial halfword writes. |
| **clear target** | Shared location explicitly assigned zero six times before the terminal loop. |
| **scratch word** | Shared word assigned zero and read at several distinct later positions. |
| **shared selector** | Shared value read at three distinct positions for byte destinations and later address derivation. |
| **shared word source** | Shared 32-bit source independently read for two call arguments and a later word-store payload. |
| **published word** | Shared word receiving a logically right-shifted dependency result. |

The shared selector’s storage width is not independently declared in the supplied material. Its captured uses include conversion to an unsigned 32-bit quantity. It must not automatically be treated as an ordinary selector-byte load.

### Outputs, completion, and ownership

No returned payload, success code, failure code, completion object, or completion callback is established. Observable outputs are memory accesses and updates, shared-state changes, and dependency interactions.

The represented terminal region repeats indefinitely if its calls return and its accesses succeed.

No allocation, release, ownership transfer, reference counting, or lifetime guarantee is established. Direct writes do not prove ownership of their destinations. Unknown dependencies must not be assumed to preserve globals, retain memory, consume memory, or release memory.

## Behavior

### Widths, arithmetic, and layouts

The representation distinguishes bytes, 16-bit halfwords, 32-bit words and address values, and some 64-bit dependency results.

Byte and halfword stores retain the low 8 and 16 payload bits respectively. Represented 64-bit results are sometimes split into low and high 32-bit halves and forwarded separately. Right shifts of unsigned quantities are logical.

Address multiplication is numeric address arithmetic, not element traversal. Twice a numeric halfword address does not mean the next halfword. Likewise, multiplication by 64 or 128 does not imply a bounded array access.

Conditional arithmetic examples below use a **32-bit bit-vector model**: address calculations retain their low 32 bits. This model does not independently resolve every represented signed shift, signed overflow, or pointer conversion. Exact instruction-level arithmetic remains documented_only where those issues matter.

No byte order, alignment policy, atomicity, memory barrier, or memory-mapped-I/O classification is established. Repeated writes remain distinct ordered events, including when destinations alias.

Recurring byte offsets include `0x01`, `0x11`, and `0x1c`; recurring word offsets include `0x04` and `0x14`. Some word-bearing regions also supply a base word and an address 12 bytes beyond that base. These observations establish access positions, not complete structures, allocation sizes, or non-overlap.

### Startup calls and masked branch

Startup contains a long ordered chain of unresolved indirect calls. Many dependency results are shifted left by two before later calls. Other calls receive duplicated arguments shifted left by 14, or receive both a result and its fourfold-scaled value.

Direct startup byte writes use addresses obtained by shifting dependency results left by three; another uses a shift of 23. Their payload is the unresolved incoming byte. Dependencies may observe these writes, so the call-and-write sequence cannot be reduced to a single initialization effect.

For the early conditional, the represented order is:

1. Obtain an unsigned 32-bit dependency result.
2. Capture the branch source.
3. Write the incoming byte at the result-derived address scaled by eight.
4. Test whether the result’s low 30 bits are zero.

A zero low-30-bit field selects an additional call sequence. Its first explicit argument is zero; a later call receives the previously captured branch source shifted left by two. Otherwise that sequence is skipped. Both routes continue through further indirect calls.

Bits 30 and 31 do not determine this condition. The captured branch source is not a fresh read at its later use.

### Initial halfword-write group

Let **A** be the third input’s represented 32-bit numeric address and **V** the fourth input. Let **H** be the low 16 bits of A shifted left by 15, and **J** the low 16 bits of A shifted left by seven.

Before the writes, dependencies receive address-derived arguments including shifts by one and six. The represented copies supplying this group have the same numeric address.

| Write order | Destination | Halfword payload |
|---|---|---|
| 1 | Twice A | V |
| 2 | A | H |
| 3 | 128 times A | V |
| 4 | 64 times A | H |
| 5–10 | Three pairs: 128 times A, then 64 times A | V, then J |
| 11–18 | Four pairs: 128 times A, then 64 times A | Zero, then J |

Address-width truncation may make destinations coincide. Such aliasing does not remove write events.

### Separate scaling-source evaluations

Immediately afterward, the representation references the scaling source at three separate positions:

- First, it captures a value for later use.
- Second, it references the shared source again to establish a destination scaled by 32.
- Third, it references the shared source again to establish the first zero-store destination, scaled by 64.

The zero halfword stores then occur at:

1. The destination based on the third reference, scaled by 64.
2. The destination already established from the second reference, scaled by 32.
3. Two successive pairs at 1,048,576 times the first captured value, then 524,288 times that captured value.

This is not established as one shared read reused throughout. Conversely, three represented references do not independently prove three machine-load instructions. Actual load count is documented_only.

No dependency call intervenes between those three reference positions. That fact does not establish a general stability guarantee for shared or externally observable storage. Later stores may also overlap the shared source, without changing the already represented captured destinations.

### Clearing and dependency-driven halfword writes

The clear target is assigned zero six times at distinct positions separated by dependency calls and memory activity. These are separate events, not one persistent zero-state guarantee.

Several subsequent call groups obtain 64-bit results, forward their halves, and derive addresses from a high half shifted left by 16. Halfword destinations include:

- Twice a derived address.
- The derived address itself.
- The address plus its masked low-24-bit portion logically shifted right by 14.
- 256 times the address, sometimes with an added dependency result.

Payloads include zero, narrowed shifted addresses, and narrowed extracted fields. Under the 32-bit model, a value shifted left by 16 has zero low 16 bits; further left shifts cannot make its narrowed halfword payload nonzero.

One extraction masks to 30 bits, shifts right by 20, shifts left by 15, and narrows to 16 bits. Only the extracted field’s lowest bit survives that narrowing; this is not preservation of an entire ten-bit field.

Later groups use pointer-like primary or secondary dependency outputs immediately, without visible validation. Some clear twice the output address and then the output address itself, repeating the pair. Another represented group derives zero addresses from explicitly zero intermediate values and performs repeated halfword clears there. A non-null third input therefore does not establish avoidance of numeric address zero.

### Byte-selected writes and word-bearing storage

A substantial region reads unsigned bytes from computed locations and uses them as numeric destination selectors. For these byte-read cases, the selected destination is the zero-extended byte plus `0x11`, giving the inclusive range `0x11` through `0x110`.

This does not imply a pointer stored in one byte. It also does not impose that range on destinations derived from the shared selector, whose storage width is unresolved.

Payloads include zero, low bytes of scaled dependency results, low bytes of word reads, and low bytes of right-shifted packed words. Temporary values are written, exposed across calls, and later replaced by zero. Selector locations are often reread after those calls rather than cached.

Word operations repeatedly publish address-derived values at computed bases plus `0x14`. Bases may come from dependencies, words read from memory, packed-field extraction, or shared snapshots. A literal call argument `0x06000000` occurs, but its meaning is unknown.

The following subsections preserve the important shared-read positions within this larger region. They do not claim an exhaustive event-by-event reconstruction of every intervening dependency call or computed access; that finer dependency contract is documented_only.

### Shared-selector snapshots

The first shared-selector read occurs during the long byte-selected-write region, after a dependency result has been obtained. Its unsigned 32-bit conversion supplies a byte-clear destination at the captured value plus `0x11`.

Intervening calls and another selected write follow. The same captured value supplies repeated call arguments and a later argument scaled by four. After further calls, an unsigned byte is read from twice that captured value plus one; this new byte then selects another clear destination. That computed byte read is not another read of the shared selector.

Two fresh shared-selector references occur much later:

- After the scratch-word clear-and-reload sequence, intervening calls produce a split result. A fresh shared-selector reference supplies the byte destination for the low byte of the reloaded scratch snapshot.
- After further calls, another fresh shared-selector value is captured. A byte at that captured value plus `0x11` receives the low byte of the scratch snapshot logically shifted right by 22.

Following another call sequence, a word is read at **64 times the last captured shared-selector value**. That word is then written to a destination formed from four times its own numeric value plus `0x14`.

The word-read base uses the retained last snapshot, not an earlier shared-selector value or a newly assumed read. Unknown calls and unresolved overlap prevent merging these three shared-selector reference positions.

### Distinct scratch-word reads

The scratch word is initially assigned a value that reduces to zero from explicitly zero represented input. Many calls and writes follow before its first relevant read.

That earlier read is captured after a computed word store containing an extracted field shifted left by five. Several intervening dependencies execute before the captured scratch value, also shifted left by five, becomes the payload of another computed word store at an offset of `0x14`. A mutation of the shared scratch word during those calls does not replace this represented snapshot.

Much later, the scratch word is explicitly cleared again. The represented order then includes:

- Several dependency calls.
- A zero word store at a dependency-derived base plus `0x14`.
- A fresh scratch-word read.
- Further calls and uses of this new snapshot.

This new snapshot supplies the byte payloads described above and call arguments scaled left by two and logically right by six. It is not guaranteed zero: both the calls and potentially overlapping direct writes occur before the reload.

After the last shared-selector snapshot supplies the word read at its value multiplied by 64, and after the resulting self-derived word store, the scratch word is read **again**. This fresh value establishes a destination scaled by `0x02000000`.

Further calls occur before a word store at that established destination plus `0x14`. Its payload is the word previously read using the shared-selector snapshot. Thus the destination uses the newest scratch snapshot, while the payload retains a separate earlier word read. Neither snapshot may be substituted for the other.

### Independent shared-word-source reads

The shared word source is read independently at three positions:

1. A word is read from a computed word-bearing base and shifted left by ten. A byte at that base plus `0x11` is written with 8. The first shared-word-source read supplies a dependency argument alongside the shifted word.
2. After intervening calls, the same base-relative byte is written with 5. A fresh shared-word-source read supplies another dependency argument alongside a newly obtained result shifted left by two.
3. Much later, another fresh shared-word-source read supplies a word-store payload at eight times a dependency result plus `0x14`.

The values need not match. In particular, the first two reads are separated by unknown calls and must not be treated as one cached argument.

After the third read and store, a field is extracted from the associated dependency result by masking to 30 bits and logically shifting right by 20. Following more calls, a **separate computed-address word read** occurs at that field plus `0x44`; its value is written at another dependency-derived base plus `0x14`.

This computed read is not interchangeable with the shared word source. Possible address coincidence or overlap remains unresolved.

### Final publication and terminal loop

Near the end, an unsigned dependency result is logically shifted right by 18 and assigned to the published word. Additional calls, fresh selector reads, byte writes, and word stores precede the loop.

Immediately before loop entry, a dependency result shifted left by two establishes an initial 32-bit value. An unsigned byte is read from numeric address one; the initial value’s low byte is written at that selector plus `0x11`.

Each loop iteration performs an ordered dependency-call chain, freshly reads the unsigned byte at address one, and writes a byte at the newly selected value plus `0x11`. Further calls then recompute a dependency-derived value shifted left by two for the next iteration’s call argument.

The byte-write source and refreshed call argument are distinct:

- The first loop-body byte write uses the low byte of the initial retained value logically shifted right by 22.
- At each iteration’s end, that retained byte-write source is explicitly reset to zero.
- Consequently, subsequent loop-body byte writes carry zero, if reached.
- The call argument is recomputed from dependency results. Successive values may differ or remain identical.

Each iteration’s first call also uses the previously retained selector shifted left by 18. The later fresh selector read supplies that iteration’s byte destination and the next retained selector. Caching address one across iterations is unsupported.

## Side effects

Established direct effects include ordered byte, halfword, and word accesses; repeated shared clears; independent shared reads; computed-address writes; publication of a shifted result; and indefinite dependency interactions.

Accesses may alias shared storage or earlier computed destinations. A direct store may therefore affect a later shared read independently of dependency side effects. Captured values retain their represented snapshot uses; fresh references must not be replaced by earlier snapshots.

There is no visible rollback, locking, exception translation, cleanup-on-failure, or normal-return path. Reentrancy and thread safety are not established.

Invalid accesses, nonreturning dependencies, traps, or dependency failures have no visible local recovery. Their external manifestation is documented_only.

## Dependencies

F-c982a9faaf22 is the only supplied opaque function ID. No independent IDs identify the indirect targets. Their identities must remain unresolved rather than being assigned invented published IDs.

Dependency interactions include no-explicit-argument calls, repeated arguments, zero arguments, scaled values, split 64-bit results, pointer-like values, and secondary register outputs.

“No explicit arguments shown” does not prove absence of implicit inputs. Similar call shapes do not prove target identity. Complete calling conventions, side effects, preservation rules, ownership behavior, errors, and termination are documented_only.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Masked branch:** A relevant unsigned result of `0x40000000` selects the extra sequence because its low 30 bits are zero. A result of 1 skips it. The preceding byte store occurs on either route if reached.

2. **Halfword narrowing:** With A equal to `0x1000` and V equal to `0xabcd`, the initial stores begin with `0xabcd` at `0x2000`, then zero at `0x1000`. H and J both narrow to zero. Later writes remain separate events.

3. **Scaling-source references:** If all three represented evaluations yield `0x100`, the next clearing group targets `0x4000`, then `0x2000`, followed by two pairs at `0x10000000` and `0x08000000`. This does not establish the actual machine-load count.

4. **Earlier scratch snapshot:** If the earlier scratch read yields 3, its later shifted word-store payload is `0x60` under the 32-bit model, even if a dependency changes the shared scratch word before that store.

5. **Later scratch snapshots:** If the reload after the later clear yields `0x00400001`, its low-byte payload is 1 and its right-shift-by-22 byte payload is 1. If the subsequent fresh scratch read yields 2, the later scaled destination is `0x04000014`, not a destination derived from the earlier reload.

6. **Retained shared selector:** If the last shared-selector capture is 2, the later word read uses address `0x80`. An intervening dependency changing the shared selector does not replace that captured base.

7. **Independent word-source values:** If the two argument reads observe `0x11` and `0x22`, the respective calls receive those distinct values. A later word-store read may observe a third value. The subsequent field-derived read at an offset of `0x44` remains separate.

8. **Byte selection:** A computed unsigned-byte read yielding `0xfe` selects destination `0x10f`.

9. **Terminal transition:** With initial shifted value `0x00400000`, the pre-loop byte payload is zero, the first loop-body payload is one, and subsequent loop-body payloads are zero. Refreshed call arguments may nevertheless remain constant.

10. **No finite success return:** If all accesses succeed and every dependency returns, execution continues around the terminal loop rather than returning normally.

## Uncertainties

The following remain **documented_only**:

- Application purpose, intended caller, and interface completeness.
- Dependency identities, full calling conventions, and secondary-output production.
- Exact machine-load count for separately represented shared references.
- Shared-selector storage width and unresolved storage overlap.
- Instruction-level signed arithmetic and address-conversion semantics.
- Memory mappings, byte order, alignment, atomicity, and hardware effects.
- Allocation boundaries, ownership, and lifetimes.
- Exhaustive semantics of the unenumerated middle-region dependency trace.
- Original-executable reachability of all represented regions.
- External interruption, recovery, or termination.
- Actual runtime values and dependency behavior.

## Evidence

This contract uses only the supplied static representation. No dependency bodies, instruction-level inspection, implementation access, execution, or runtime tests were available.

Static evidence establishes the represented widths, initial write trace, separate scaling-source references, masked branch, shared-read positions and snapshot uses, independent word-source reads, shifted publication, and unconditional terminal loop.

Embedded warnings about removed regions and overlapping symbols are cautions within the supplied material, not independent proof of accurate recovery. Initialization and device-control interpretations remain inferred intent. No provenance hash or verified runtime behavior is asserted.
