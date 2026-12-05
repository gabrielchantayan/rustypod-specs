<!-- Trusted provenance: F-93aec343ae9a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-93aec343ae9a

## Purpose

F-93aec343ae9a performs a finite sequence of indirect calls and ordered memory updates, then enters an unconditional repeating call-and-byte-write sequence. The supplied static representation contains no normal return path.

Its established behavior is mutation of memory using explicit inputs, ambient register state, shared-state reads, and indirect-call results. It is not established as an operation on an ordinary caller-provided array: the address of its pointer-shaped input is numerically scaled to construct other destinations.

Initialization or control-state manipulation is plausible **inferred intent**, not an established application-level purpose. Neither symbolic labels nor repeated zero stores establish a device protocol.

Every described effect is conditional on execution reaching it. A preceding call that does not return, or an access that cannot complete, may prevent all subsequent effects.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use in the represented body. |
| Second | 32-bit uninterpreted value | No explicit use in the represented body. |
| Third | Pointer-shaped value addressing signed 16-bit elements | Direct store destination and numeric source for scaled addresses and stored patterns. |
| Fourth | 16-bit uninterpreted value | Repeated initial halfword stores. |

Let \(P\) denote the third input’s 32-bit address pattern and \(V\) the fourth input’s 16-bit pattern. These are descriptive notation, not additional parameters.

The first two inputs’ apparent non-use does not establish that callees cannot observe incoming registers or other ABI state.

### Ambient inputs and shared-state notation

Execution also consumes an incoming control-address value, an incoming 32-bit register value, and an incoming signed 16-bit register value. Indirect calls supply primary results, paired results, and secondary-register values.

The following descriptive names distinguish shared accesses without assigning object meaning or asserting disjoint storage:

| Name | Meaning in this contract |
|---|---|
| Address seed | Shared 32-bit value read three times before the early six-store clearing group. |
| Reset word | Shared location explicitly cleared five times. |
| State word | Other shared 32-bit location explicitly assigned zero twice and subsequently read three times. |
| Address selector | Reset-related shared value read three times and used numerically in address calculations. |
| Shifted-result word | Shared location receiving an unsigned call result shifted right 18 places. |

The address selector’s original storage width is not supplied; conversion to a 32-bit unsigned value does not establish an 8-bit read or a 0–255 range.

### Outputs, errors, and ownership

No explicit return value or normal completion is represented. If all calls return and accesses succeed, execution continues indefinitely in the terminal loop.

No validation, bounds check, alignment check, status-based error branch, or recovery path is visible. Fault and nonlocal-transfer behavior is **documented_only**.

No allocation, release, ownership transfer, or lifetime guarantee is established. Unknown callees must not be assumed to preserve globals, preserve pointed-to memory, allocate returned storage, or release passed storage.

## Behavior

### Widths and arithmetic

Explicit accesses include 8-bit reads and writes, 16-bit writes, and 32-bit reads and writes. Paired call results are represented as 64 bits and consumed as low and high 32-bit portions.

Byte-selector reads are unsigned. Narrowing retains the low eight or low sixteen bits as appropriate. Unsigned right shifts are logical.

Address-bearing arithmetic is represented using 32-bit quantities. Some left shifts and products involve signed values. Overflow, signed-shift, and integer-to-address semantics remain **documented_only**; a wrapping machine interpretation is not an independently established language-level guarantee. Examples below avoid overflow.

Access widths do not establish byte order, alignment tolerance, atomicity, or ordinary-memory rather than hardware-visible semantics.

### Initial calls and input-derived stores

Four indirect calls precede the first explicit store. The first receives \(2P\) and the incoming 32-bit register value shifted left four places. The third receives \(2P\) in both explicit argument positions. The second and fourth have no explicit arguments in the representation.

The first four stores are, in order:

| Width | Destination | Value |
|---|---|---|
| 16 bits | \(2P\) | \(V\) |
| 16 bits | \(P\) | Incoming signed halfword shifted left five places, narrowed |
| 16 bits | \(128P\) | \(V\) |
| 16 bits | \(64P\) | Same shifted incoming-halfword pattern |

Fourteen further stores alternate between \(128P\) and \(64P\). The seven stores at \(128P\) contain three further copies of \(V\), then four zeros. Each corresponding store at \(64P\) contains the low sixteen bits of \(128P\).

Repeated stores are separate effects, including when destinations alias.

### Three address-seed reads and six stores

The address seed is not captured once for this entire group. There are three distinct reads, in this order:

1. A read retained for the final four destinations.
2. A read used to construct the 32-times destination.
3. A read used to construct the first, 64-times destination.

All three reads precede the six stores. No indirect call occurs between these reads or within the store group. Read stability and freedom from read side effects are nevertheless not established.

If the three observed values are \(A\), \(B\), and \(C\), respectively, the six ordered 16-bit zero stores target:

\[
64C,\quad 32B,\quad 1{,}048{,}576A,\quad 524{,}288A,\quad
1{,}048{,}576A,\quad 524{,}288A.
\]

### Five reset-word clears

The five explicit clears of the reset word occur at distinct phase boundaries:

| Clear | Position and following activity |
|---|---|
| First | Immediately after the six address-seed-derived stores. Four calls follow: a four-zero-argument call, a companion call, a two-zero-argument call, and another companion. |
| Second | After those four calls. Eight calls follow, propagating results through arguments including a result shifted left eight places, a result in the third argument, and a result repeated in the first and third arguments. |
| Third | After those eight calls, before the extensive paired-result and halfword-write phase. |
| Fourth | After that phase’s final scaled halfword clearing group. Fourteen calls then use explicitly zero-derived arguments before twelve halfword zero stores to numeric address zero. |
| Fifth | Immediately after those twelve stores, before further result-derived and secondary-register-derived halfword clearing groups. |

Each clear is a point-in-time assignment. Intervening callees or aliased explicit accesses may change the location; the contract does not require it to remain zero.

### Call-derived halfword updates

The middle phase derives destinations from paired-result high portions, often shifted left sixteen places, and interleaves additional calls with halfword stores.

Recurring destination forms for a retained address \(Q\) include:

- \(2Q\);
- \(Q+((Q\mathbin{\&}\text{0x00FFFFFF})\mathbin{\text{logical-right-shift}}14)\);
- \(Q\);
- \(256Q\);
- a returned offset plus \(256Q\).

The masked offset ranges from 0 through 1,023. These forms alone do not establish a valid object extent or alignment.

Values include zero, narrowed shifted address patterns, and patterns retained from earlier groups. Under fixed-width bit interpretation, an address formed by shifting left sixteen places has its low sixteen bits clear; several later narrowed patterns consequently simplify to zero. Such simplification does not eliminate any represented access or call.

Later groups use masked address components, secondary-register destinations, and repeated paired stores. Some destinations receive successive writes without intervening calls.

The twelve explicit zero-address halfword writes following the fourth reset-word clear are not inferred null-pointer mistakes or safe buffer accesses. They are represented numeric-address-zero accesses. Reaching later phases requires those accesses to be permitted, or additional evidence establishing a different interpretation.

### State word: two zero assignments and three reads

After the fifth reset-word clear, four calls produce a destination for two halfword zero stores. Four subsequent two-call groups use secondary-register destinations for respectively four, four, four, and two halfword zero stores.

The **first state-word zero assignment** follows. Its expression is derived from a value explicitly set to zero.

Much later, the **first state-word read** occurs after a call-result-derived word store. That read is retained across seven indirect calls. The retained value, shifted left five places, then supplies a 32-bit store at \(4R+20\), where \(R\) is the last call’s result. The state word is not refreshed at that store.

After further byte and word updates, the **second state-word zero assignment** occurs following a structured-read byte-update group. Its later accesses are:

| Read | Ordered consumers and intervening activity |
|---|---|
| Second | Five calls follow the clear, then a zero word store at a result-derived address; the state word is independently read. Its value survives five more calls before supplying the low byte for a store at the second address-selector reading plus 17. It also supplies call arguments shifted left two places and logically right six places. After nine calls following that byte store, the retained value logically shifted right 22 places supplies another byte store, using the third address-selector reading. |
| Third | After the third selector reading, its byte store, five calls, a calculated word read, and a word store, the state word is independently read again. This reading constructs a destination base scaled by 33,554,432. Five calls intervene before a retained word is written at that base plus 20. |

The first reading need not equal zero merely because the state word was previously cleared. Likewise, the second and third readings need not equal zero or each other after the second clear.

### Byte-selected writes and address-selector reads

A recurring operation reads an unsigned byte from a calculated address and writes at that byte’s numeric value plus 17. These destinations lie from 17 through 272 inclusive.

They are not established as offset 17 within the object from which the byte was read. The byte is itself an address selector.

Values written include zero, low bytes of scaled results or word reads, and narrowed right-shifted values. Repeated selector reads separated by calls remain distinct; callees may change their contents.

The reset-related **address selector** has three separate reads:

1. **First reading:** immediately supplies a zero byte store at the read value plus 17. Five calls and an unrelated selected-byte copy follow. A subsequent call receives the retained selector in argument positions one, two, and four. After a companion call, another call receives that selector shifted left two places; four more calls follow. A byte is then read at twice the retained selector plus one, selecting another zero-byte destination.
2. **Second reading:** after the second state-word read and five calls, supplies the destination for the retained state word’s low byte. It is not required to equal the first selector reading.
3. **Third reading:** after nine further calls, supplies the destination for the retained state word shifted right 22 places and narrowed. This selector value is retained across five more calls, then used for a 32-bit read at 64 times that value. The selector is not refreshed for this word-address calculation.

The word obtained through the third reading is written to \(4W+20\), where \(W\) is that word’s value. It also supplies subsequent call arguments and, after five calls, the store at the destination constructed from the third state-word reading.

### Word updates, structured reads, and address 68

Other word stores use result-derived destinations including four-times, eight-times, sixteen-times, and other scaled values plus 20. These differing scales do not establish one common object layout.

Structured-read groups access a calculated base and its second 32-bit word, and pass the address twelve bytes beyond the base to a callee. This establishes offsets 0, 4, and 12, not a complete record layout or ownership rule.

A retained calculated address receives byte value 8 at offset 17, then byte value 5 at the same offset after five calls. The transition is observable.

There are **three direct 32-bit reads at numeric address 68**:

| Read | Consumer and ordering |
|---|---|
| First | After the offset-17 store of 8, supplies the second argument of a call whose first and third arguments use a retained word shifted left ten places. That call and four further calls precede the store of 5. |
| Second | Immediately after the store of 5, independently supplies the second argument of the next call; its first argument is a result shifted left two places. That call and four further calls precede the next word store. |
| Third | Much later, supplies the value stored at eight times a call result plus 20. No call separates this read from its consuming store. |

A **separate calculated-address word read** occurs after the third direct read and five calls. Let \(M\) be the earlier unsigned result masked to its low thirty bits and logically shifted right twenty places. This read is at numeric address \(68+M\), where \(0\leq M\leq1{,}023\). Its value is copied into a word store at four times a later result plus 20.

Even when \(M=0\), this remains a fresh read at 68, not reuse of the third direct reading.

### Late shared assignment and terminal loop

A later unsigned call result is logically shifted right eighteen places and assigned to the shifted-result word. That explicit assignment is between 0 and 16,383. The shifted value also supplies subsequent call arguments. Later callee effects on the shared destination remain unknown.

Near the end of the finite prefix, a fresh byte read at numeric address 1 selects a destination at the read value plus 17. The routine writes the low byte of a scaled call result there.

Each terminal-loop iteration contains five calls, a fresh byte read at address 1 and selected byte store, then another five calls. The second call group produces the newly scaled result carried into the next iteration. The first call also consumes the preceding selector byte shifted left eighteen places.

The first iteration’s byte store contains the pre-loop scaled result logically shifted right 22 places and narrowed. At the iteration’s end, the separate retained value supplying this store is set to zero. All later iterations therefore explicitly store zero, while their destinations continue to depend on fresh reads at address 1.

No loop exit, timeout, status check, or normal return is represented.

## Side effects

Established effects are ordered calls, reads, and 8-, 16-, and 32-bit writes, including repeated accesses and accesses to low numeric addresses.

Writes are not confined to conventional storage reachable from \(P\). Destinations and shared locations may overlap. A write can therefore affect a subsequent read, and repeated equal-valued stores may remain externally observable.

No transaction, rollback, synchronization, or atomic multi-access update is visible. Interrupted execution can leave any executed prefix of effects.

Allocation, external I/O, and other callee-internal effects are **documented_only**.

## Dependencies

The only supplied opaque function identity is F-93aec343ae9a. No opaque identities or contracts are provided for its indirect callees; their identities remain **documented_only: unresolved**.

Their established caller-boundary roles include receiving input-derived values, zeros, shared-state readings, and previous results; returning 32-bit or paired values; and providing secondary-register values subsequently consumed as addresses or arguments.

Similar call expressions do not establish identical dependencies. Calls without explicit arguments are not established as input-free or side-effect-free.

## Acceptance examples

These are conditional static examples, not executed tests.

### Initial ordering

For \(P=256\), \(V=\text{0x1234}\), and incoming signed halfword 3, the first four halfword stores target 512, 256, 32,768, and 16,384, with patterns 0x1234, 0x0060, 0x1234, and 0x0060.

The following alternating stores at 16,384 contain 0x8000. Stores at 32,768 contain three more copies of 0x1234 followed by four zeros.

### Distinct seed readings

If the address-seed readings produce 1, 2, and 3 in order, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using 64 and 32 for the first two destinations would incorrectly merge the reads.

### Retained state and independent rereads

If the first state-word read yields 3, its consuming word store contains 96 even if a callee changes the shared location before that store.

If the second read yields 0x004000AB, its two byte consumers receive 0xAB and 1. A different third reading independently controls the 33,554,432-scaled destination.

### Retained selector

If the third address-selector reading yields 2, the subsequent calculated word read uses address 128 even if a callee changes the selector to 7 before that access.

### Address-68 reads

Different values observed by the first and second direct reads must reach their respective call arguments independently. A later calculated read with \(M=0\) must still perform a fresh read at 68.

### Terminal behavior and failures

A pre-loop scaled result of 0x00C00000 produces first-iteration byte value 3; later iterations write zero. Each iteration freshly selects its destination.

If a required zero-address access cannot complete, reaching the terminal loop is not required. If every call returns and access succeeds, normal return after any finite iteration count contradicts the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Complete entry ABI and reliability of the apparent four-input interface.
- Callee identities, effects, ownership behavior, and nonlocal control transfers.
- Whether paired results are true 64-bit returns or separate register outputs.
- Address-selector storage width and exact overlap among symbolic shared locations.
- Signed arithmetic, address conversion, alignment, byte order, and fault semantics.
- Whether calculated addresses denote ordinary memory, hardware-visible storage, or incomplete recovered expressions.
- Completeness of function boundaries and omitted regions.

These unknowns do not erase established distinct reads, retained values, explicit clears, or consuming accesses.

## Evidence

This contract is based on the supplied static representation only. No implementation access, runtime execution, or tests have been performed.

Established evidence includes explicit widths, masks, shifts, call-result propagation, repeated stores, three separate early address-seed reads, five reset-word clears, two state-word zero assignments and three later reads, three address-selector reads, three direct reads at address 68, the separate calculated read based at 68, and the unconditional terminal loop.

Notices concerning omitted unreachable regions and overlapping symbolic storage limit completeness and object interpretation. They do not establish successful execution, dependency contracts, or application-level purpose.
