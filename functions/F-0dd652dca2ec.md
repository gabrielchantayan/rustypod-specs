<!-- Trusted provenance: F-0dd652dca2ec; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0dd652dca2ec

## Purpose

F-0dd652dca2ec executes an ordered finite prefix of indirect calls and memory accesses, then enters an unconditional repeating call-and-write sequence. The supplied static representation contains no normal return.

Established behavior includes:

- Halfword writes through argument-derived, shared-value-derived, and dependency-derived addresses.
- Repeated stores, including an explicit sequence of 12 halfword zero stores to numeric address zero.
- Unsigned byte-selector reads followed by byte writes at selector plus 17.
- Word reads and writes through scaled addresses.
- Separate reads and assignments of shared storage.
- A terminal loop with calls both before and after each byte write.

Initialization, reset, and device-control purposes are **inferred intent**, not established semantics. The representation does not establish a device model, an object model, or that all displayed accesses can succeed on a real memory map.

This contract describes the visible static behavior. It does not assign undocumented effects to dependencies or treat descriptive storage labels as proof of purpose.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the supplied body. |
| Second argument | 32 bits | No explicit use in the supplied body. |
| Third argument | Address used in 32-bit calculations | Halfword destination and numeric source for scaled addresses. |
| Fourth argument | 16 bits | Payload for opening halfword stores. |

The third argument is not established as an array pointer. Multiplication of its numeric address by 2, 64, and 128 constructs separate addresses, rather than demonstrated offsets within an allocated buffer.

### Additional entry state

Visible operations also consume:

- An incoming machine value shifted left by four for the first indirect call.
- An incoming signed 16-bit value shifted left by five for halfword stores.
- An incoming control-address value used to construct the first call target.

Their provenance and required calling convention are **documented_only**. The four displayed arguments do not fully describe the entry state consumed by the representation.

Dependencies also supply primary results, represented 64-bit results separated into two 32-bit portions, and secondary machine outputs. Their actual callable interfaces are unresolved.

### Outputs, widths, and preconditions

There is no explicit return value or normal completion path.

Explicit memory operations distinguish bytes of 8 bits, halfwords of 16 bits, and words of 32 bits. Narrow stores retain the destination-width portion of a value. Explicit byte selectors are unsigned and are zero-extended for address calculations.

Most calculations use represented 32-bit quantities. Where arithmetic is unsigned, shifts and products must respect that width. Where signed shifts or overflowing signed calculations occur, machine interpretation remains **documented_only**; unbounded arithmetic is not an equivalent default.

Reaching any particular operation requires preceding dependencies to return, their targets to be executable, and memory to permit the represented accesses. These are execution preconditions, not checks performed by the function. Alignment, endianness, address permissions, and hardware access behavior are not established.

For discussion, shared storage is distinguished by role:

- **Shared address source:** the explicitly read 32-bit value used by the first clearing sequence.
- **Reset-associated storage:** the destination of five explicit zero assignments.
- **Shared control storage:** a different destination, assigned zero twice and independently read three times.
- **Shared selector:** independently read three times for later destinations.
- **Shared status storage:** assigned a shifted dependency result.

These distinctions identify visible accesses, not guaranteed nonoverlapping storage layouts.

## Behavior

### 1. Entry calls and opening halfword writes

Four indirect calls precede the first explicit store:

1. A call receiving twice the third argument’s numeric address and the additional incoming machine value shifted left by four.
2. A call with no displayed arguments.
3. A call receiving twice the third argument’s numeric address in both displayed positions.
4. Another call with no displayed arguments.

An uninterrupted sequence of 18 halfword stores follows. Using “incoming address” for the third argument, “input payload” for the fourth, and “entry-derived payload” for the narrowed signed entry value shifted left by five, the order is:

| Ordered group | Halfword effects |
|---|---|
| Initial pair | Input payload at twice the incoming address; entry-derived payload at the incoming address. |
| Second pair | Input payload at 128 times the incoming address; entry-derived payload at 64 times that address. |
| Next three pairs | Input payload at the 128-times destination; low 16 bits of the incoming address shifted left by seven at the 64-times destination. |
| Final four pairs | Zero at the 128-times destination; the same narrowed address-derived payload at the 64-times destination. |

Each store is a separate event. Equal payloads or coincident destinations do not remove intermediate writes. No explicit read through the third argument precedes this sequence.

### 2. Three shared reads, clearing, and the first three reset assignments

Before the first store of the next clearing sequence, the representation contains **three separate reads** of the shared address source:

1. The first read captures the value used for four later widely scaled destinations.
2. The second read supplies the destination multiplied by 32.
3. The third read supplies the destination multiplied by 64.

The six halfword zero stores then occur in this order:

| Store | Destination source |
|---:|---|
| 1 | Third read, multiplied by 64. |
| 2 | Second read, multiplied by 32. |
| 3 | First read, multiplied by \(2^{20}\). |
| 4 | First read, multiplied by \(2^{19}\). |
| 5 | First read, multiplied by \(2^{20}\). |
| 6 | First read, multiplied by \(2^{19}\). |

There is no displayed dependency call between these three reads. Nevertheless, they are separate accesses; unresolved shared-state and memory behavior does not justify merging them or requiring equal values.

The first three zero assignments to reset-associated storage follow at distinct points:

1. **First assignment:** immediately after these six halfword clears.
2. **Second assignment:** after four intervening indirect calls, including a call displaying four zero arguments and a later call displaying two zero arguments.
3. **Third assignment:** after eight further indirect calls. Those calls propagate returned values into arguments, including a result shifted left by eight and later arguments combining retained results with zeros.

The shared assignment width and overlap boundaries are not independently established. None of these assignments proves that the location remains zero across dependencies.

### 3. Dependency-derived halfword transactions

The next phase repeatedly derives bases from dependency outputs, particularly an upper 32-bit result portion shifted left by 16.

The first two transaction groups each contain four ordered halfword stores:

- A store at twice the calculated base.
- A store at the base plus a displacement.
- Another store at twice the base.
- A store at the base itself.

The displacement is the low 24 bits of the base shifted right by 14. Its unconstrained range is 0 through 1023 bytes. For a 32-bit base formed by shifting left by 16, it is a multiple of four and no greater than 1020.

Payloads include zero and narrowed shifts of the base. In the first group, the third store uses the narrowed base shifted left by two; the final store uses the narrowed base shifted left by eight. The second group carries a retained halfword into its displacement-addressed store.

Four further transaction groups begin with a doubled-base store and a displacement-addressed store, then execute dependencies before two additional stores:

- One at 256 times the base plus a returned offset.
- One at 256 times the base without that offset.

These are **two ordered events with separately calculated destinations that may alias**. The offset may be zero; finite-width arithmetic may also make the destinations coincide. Both events remain required when they alias.

The first offset-addressed payload is a narrowed mask-and-shift result: mask a retained 32-bit quantity to 30 bits, shift right by 20, then left by 15 and narrow to 16 bits. Its narrowed value is either zero or 32768. The later three offset-addressed payloads are explicitly zero.

Under a 32-bit interpretation, these left-by-16 bases have zero low halfwords. Narrowing their shifts by eight or ten also produces zero. These arithmetic consequences do not eliminate the stores.

After the fourth offset transaction:

- A base obtained by retaining 24 bits and shifting right by eight receives two halfword stores, at its doubled and unscaled addresses.
- Earlier doubled and unscaled destinations are revisited in two pairs.
- Four halfword zero stores alternate between destinations scaled by \(2^{23}\) and \(2^{22}\), using an upper-half-derived quantity.

### 4. Remaining reset assignments and halfword clearing groups

The **fourth reset-associated zero assignment** occurs after the widely scaled stores just described.

Following it, retained arithmetic values are explicitly set to zero. Fourteen indirect calls intervene before a contiguous sequence of 12 halfword stores whose calculated destinations and payloads are all zero. These stores include repeated doubled/unscaled pairs and products of zero by several scale factors.

There is no null check, skip, or recovery branch around them.

The **fifth reset-associated zero assignment** follows the 12 stores. These are the five explicit assignments to that storage in the supplied body.

Further dependencies produce a halfword address that receives zero first at its doubled address and then at its unscaled address.

Four subsequent clearing groups use secondary dependency outputs as addresses:

- Each of the first three groups performs four halfword zero stores, alternating doubled and unscaled destinations.
- The fourth performs one doubled/unscaled pair.

Immediately after the fourth group, **shared control storage is assigned zero for the first time**. A separate retained calculation also becomes zero and later selects numeric address one as a byte-selector source. The shared assignment itself is not evidence that future reads must return zero.

### 5. Selector-driven byte transfers

A large finite region alternates indirect-call chains, word accesses, selector reads, and byte writes.

Its opening operations include a word zero store at four times a dependency result plus 20. Later calls produce a value shifted left by two; its low byte is written to a destination selected by the unsigned byte at numeric address one, plus 17. After intervening calls, address one is read again for a separate zero-byte write.

Recurring data-transfer forms use:

- A selector byte at a calculated base plus one.
- A word payload at another calculated base plus four.
- A destination equal to the unsigned selector plus 17.
- Selector-source calculations involving multiplication by 1024.

For an explicitly read byte selector, the destination range is numeric addresses 17 through 272. This does not establish an allocated record or object layout.

The repeated regions have different sources and scales: doubled or quadrupled retained values, upper portions of paired results, secondary outputs, and previously read selectors. They are not interchangeable iterations over one demonstrated array.

Fresh selector reads remain fresh even when the source address repeats. Dependencies and aliasing stores can change their results. Conversely, where a selector or word is captured and retained, later use follows that captured value rather than an implicit reread.

Within the later part of this region, **the first direct read of the shared selector** supplies a destination at its captured value plus 17 for a zero-byte store. Calls then intervene before further byte transfers. This shared read is distinct from surrounding explicit byte reads at calculated addresses; its storage width is not independently established.

### 6. Word-state transformations and later shared events

Word-state updates interleave with byte transfers. Visible forms include storing a value at four times itself plus 20, storing four times a result at 16 times that result plus 20, and reading a word before multiplying it by 1024.

Matching byte payloads are also written, in order, at offsets 17 and one from retained bases. Later structures expose word accesses at offsets zero and four and pass an address at offset 12 to dependencies. These observations do not establish ownership or a complete record type.

The meaningful shared events proceed as follows.

**First shared-control read and retained word payload.** After a dependency-derived word store, shared control storage is read. Its captured value survives intervening calls and is later shifted left by five for a 32-bit store at four times a newly returned result plus 20. This is a read followed by a delayed use, not a late reread or an assumed zero payload.

**First and second reads at numeric address 68.** Later, a word is read through a retained address and shifted left by ten. A byte value of 8 is then written at that retained address plus 17. A separate 32-bit read at numeric address 68 supplies a call argument.

After that call and further calls, byte value 5 is written to the same retained byte destination. A **new** word read at numeric address 68 supplies another call argument. The two address-68 reads cannot be consolidated across the unknown calls.

**Second shared-control zero assignment and second read.** Much later, after further word and selector transactions, shared control storage is assigned zero again. Five indirect calls follow; a word zero store then occurs at four times a dependency result plus 20. Shared control storage is read immediately after that store and before another call chain.

The captured shared-control value supplies the low-byte payload of a later write whose destination is selected by **the second direct read of the shared selector**, plus 17.

More dependencies intervene. **The third direct read of the shared selector** supplies another destination at its captured value plus 17, receiving the low byte of the same retained control value shifted right by 22.

This third selector value is also retained across subsequent calls. It later selects a **word-read address equal to 64 times that captured selector**. No fresh shared-selector read is substituted for this address calculation.

**Third shared-control read and scaled destination.** The word just read becomes both a payload and an address source: it is stored at four times itself plus 20. Shared control storage is then independently read a third time and multiplied by \(2^{25}\). That calculated base is retained across calls; the previously read word is subsequently stored at that base plus 20.

This third control read is not interchangeable with the second read used for byte payloads.

**Third read at numeric address 68, followed by a calculated read.** Later, a new dependency result determines a word destination at eight times that result plus 20. A third independent word read at numeric address 68 supplies its payload.

After further calls, another word is read at a **calculated address plus 68** and written at four times a newly returned result plus 20. The calculated addend is obtained by masking the earlier unsigned result to 30 bits and shifting right by 20, giving a range of 0 through 1023. This final source is not necessarily numeric address 68.

**Shared status assignment.** Near the end of the finite prefix, an unsigned 32-bit dependency result shifted right by 18 is assigned to shared status storage. Its numeric range is 0 through 16383. The destination’s storage width and semantic meaning remain unresolved.

Further calls, fresh selector reads at address one, and word stores occur before the terminal loop. A later dependency result is also shifted right by 18, but is not shown as another assignment to shared status storage.

### 7. Terminal repeating behavior

Immediately before the loop, a dependency result is shifted left by two. The unsigned selector byte at numeric address one is read, and the shifted result’s low byte is written at selector plus 17.

Each loop iteration then has this observable structure:

- Five indirect calls occur before the selector read and byte store.
- Address one is freshly read as an unsigned byte.
- A byte is written at that newly selected destination plus 17.
- Five more indirect calls occur.
- The final result shifted left by two becomes retained input for the next iteration’s calls.

The first loop write uses bits 22 through 29 of the initial retained shifted value. At the end of that iteration, the separate retained payload source is explicitly set to zero. All subsequent loop writes therefore carry zero, despite continued calls and fresh selector reads.

There is no visible exit condition.

## Side effects

The function performs byte, halfword, word, and ambiguously sized shared-storage accesses. Completed writes remain observable if a later dependency fails to return or a memory access fails. No rollback or transactional boundary is shown.

Aliasing is unrestricted. Destinations can coincide with other destinations, selector sources, shared storage, or memory observed by dependencies. Captured values and fresh reads must remain distinguished.

No explicit allocation, release, or ownership transfer is established. Dependencies may retain or mutate passed addresses; their lifetime and ownership effects are **documented_only**.

No explicit validation, bounds checking, error result, exception handler, or recovery policy appears. Synchronization, atomicity, reentrancy, and interrupt interaction are not established. Displayed static access order does not independently establish hardware ordering guarantees.

## Dependencies

The supplied identity map provides only F-0dd652dca2ec. No external target has a supplied opaque function ID; external identities remain **documented_only**, without invented IDs.

Visible dependencies include entry-state-derived and calculated indirect targets, calls with no displayed arguments, and calls receiving zeros, shifted values, addresses, or retained results. Primary, paired, and secondary outputs feed subsequent accesses.

Repeated target-construction patterns do not prove common callee identity. Displayed argument lists do not establish that unlisted machine state is irrelevant. No dependency is assumed to preserve shared storage, selectors, pointed-to memory, or ownership.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening order:** If the first four dependencies return and destinations are writable, the first two stores carry the input payload to twice the incoming address, then the entry-derived halfword to the unscaled address. All 18 opening stores remain separate.

2. **Independent initial shared reads:** If the three reads return 1, 2, and 3 respectively, the first two clearing destinations are 192 and 64. The remaining four use the first captured value: \(2^{20}\), \(2^{19}\), \(2^{20}\), \(2^{19}\).

3. **Aliasing offset stores:** If a returned offset is zero, both stores at the 256-times base occur in order, even if the second overwrites the first.

4. **Explicit zero address:** If execution reaches the zero-base sequence and address zero permits halfword writes, all 12 zero stores occur. Inaccessibility does not establish a graceful return.

5. **Delayed shared-control use:** If the first control read captures 3 and a dependency later changes that storage, the delayed shifted word payload is still 96, subject to the represented arithmetic.

6. **Retained third shared selector:** If the third shared-selector read yields 7, it selects byte destination 24 and, after calls, word source address 448. Later shared-selector changes do not replace the captured 7.

7. **Independent address-68 reads:** If its first two reads yield different words, the respective calls receive those different captured values. Byte writes of 8 and 5 remain intervening observable states.

8. **Unsigned byte selector:** An explicit selector byte of 255 selects address 272, without sign extension.

9. **Terminal transition:** If the initial retained shifted value is 0x00400000, the first loop payload is 1 and later payloads are zero. Each iteration rereads address one between its two five-call groups.

10. **No normal completion:** If all calls return and accesses succeed, execution remains in the terminal loop.

## Uncertainties

The following remain **documented_only**:

- True calling convention, additional entry-state provenance, and dependency identities.
- Actual meaning of paired and secondary outputs.
- Signed-overflow and signed-left-shift interpretation.
- Shared-storage widths, overlaps, and shared-selector range.
- Alignment, endianness, permissions, device semantics, and bus behavior.
- Dependency mutation, ownership, retention, and release effects.
- Real-world reachability of the terminal loop.
- Behavior outside the supplied visible representation.

Reset or initialization intent remains inferred. Explicit zero assignments do not establish persistent zero state across calls, aliasing accesses, or external mutation.

## Evidence

Established static evidence comprises the displayed input widths, explicit access widths, separate shared reads, five reset-associated zero assignments, shared-control capture points, three shared-selector reads, independent address-68 reads, ordered calls and stores, narrowing operations, and unconditional loop.

Arithmetic conclusions follow from the represented widths, conditionally where signed machine semantics are unresolved. Comments, descriptive names, and prior prose are not behavioral authority.

This contract uses only the supplied static representation. No runtime execution or runtime tests have been performed.
