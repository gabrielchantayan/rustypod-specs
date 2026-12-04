<!-- Trusted provenance: F-bf18bfdcec5e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bf18bfdcec5e

## Purpose

F-bf18bfdcec5e performs a finite, ordered sequence of indirect calls and memory accesses, then enters an unconditional repeating call-and-byte-write sequence. The supplied representation contains no normal return path.

The application-level purpose is unknown. Initialization, clearing, and device-state manipulation are possible interpretations, not established requirements. Numerical addresses and repeated writes do not establish an object model, device interface, or subsystem.

This contract describes **established static evidence** from the supplied representation. Arithmetic conclusions that require modular 32-bit execution are conditional. Unresolved behavior is marked **documented_only**. No runtime tests have been performed.

## Interface

### Nominal arguments

| Position | Width and represented use |
|---|---|
| First | 32-bit value; no explicit use in the represented body. |
| Second | 32-bit value; no explicit use in the represented body. |
| Third | Pointer in a represented 32-bit address domain, nominally addressing signed 16-bit storage. Its numerical address supplies destinations and call arguments. |
| Fourth | 16-bit payload used by initial halfword stores. Its stored pattern does not require a signed interpretation. |

The third argument is not established to identify an array. Multiplication of its numerical address produces absolute destinations, not conventional indexing relative to the original pointer.

### Additional entry and shared state

Execution also depends on values outside the nominal arguments:

- Entry state determining the first indirect-call target.
- An additional 32-bit entry value shifted left by four for the first call.
- An additional signed 16-bit entry value shifted left by five for early stores.
- Shared-storage observations.
- Primary and secondary call-result state used as integers and addresses.

The nominal arguments alone therefore do not determine behavior. The complete entry convention is **documented_only**.

The following behavioral labels identify shared storage without assigning application meaning:

| Label | Represented role |
|---|---|
| **Clear-source** | Three explicit 32-bit reads supply early clearing destinations. |
| **Control** | Receives five explicit zero assignments during the finite prefix. |
| **Scratch** | Receives two explicit zero assignments and is independently observed at several later boundaries. |
| **Late-base** | Independently observed three times to select byte destinations and a retained word-read base. |
| **Shifted-result** | Receives a call result logically shifted right by eighteen. |

These labels do not imply disjoint storage. Complete widths, overlap relationships, and physical layouts of labelled storage remain unresolved.

### Outputs, errors, and preconditions

There is no represented result value or normal success return. Observable outputs are calls, memory writes, shared-state assignments, and continued repetition.

Progress requires each reached call target and memory access to be valid under the execution environment. Destinations include scaled addresses, low numerical addresses, address zero, and addresses derived from secondary results. No visible validation establishes null safety, alignment, allocation size, lifetime, or target validity.

No explicit error code, exception-handling branch, rollback mechanism, or recovery path is represented. A fault or nonreturning dependency may prevent later events. Unknown callees may modify or restore previously affected storage; fault-handling semantics are unresolved. The body does not guarantee either preservation or irreversibility of earlier memory effects.

## Behavior

### Access widths, arithmetic, and ordering

The represented operations distinguish:

- Byte accesses: eight bits.
- Halfword stores: sixteen bits.
- Word accesses: thirty-two bits.
- Combined call results: sixty-four bits, sometimes separated into low and high 32-bit portions.

Byte and halfword stores retain the low eight or sixteen bits respectively. Explicitly unsigned right shifts are logical. Masks apply before their associated shifts and address calculations.

Address calculations are represented using 32-bit quantities. Where overflow occurs, reduction modulo \(2^{32}\) is a conditional execution interpretation, not an independently established processor guarantee. Signed left-shift notation does not establish portable overflow behavior.

All offsets below are byte offsets unless stated otherwise. Endianness is unknown. A represented halfword store does not establish an order for two constituent byte writes.

Repeated stores and distinct reads remain separate events. Equal addresses or values do not justify collapsing them. Calls and aliasing accesses can affect later observations. Ordering described here follows the supplied representation; physical bus behavior and ordering between operands within a single expression are not independently established.

### Initial calls and payload stores

Four indirect calls precede the first explicit store. The first receives twice the numerical third-argument address and the additional 32-bit entry value shifted left by four. The third receives twice the third-argument address in both represented argument positions.

Let:

- \(P\) denote the numerical third-argument address.
- \(V\) denote the fourth argument’s 16-bit pattern.
- \(R\) denote the low sixteen bits of the additional signed entry value shifted left by five.
- \(S\) denote the low sixteen bits of \(P\) shifted left by seven.

The ordered halfword-store groups are:

| Group | Stores, in order |
|---|---|
| Original-address pair | \(V\) at \(2P\), then \(R\) at \(P\). |
| First scaled pair | \(V\) at \(128P\), then \(R\) at \(64P\). |
| Three further scaled pairs | Each writes \(V\) at \(128P\), then \(S\) at \(64P\). |
| Four clearing pairs | Each writes zero at \(128P\), then \(S\) at \(64P\). |

No preceding read of the halfword at \(P\) is represented. Five stores carry \(V\); subsequent overwrites do not eliminate those earlier write events.

### Three Clear-source observations

Clear-source is read three times as a 32-bit location before six halfword-clearing stores.

If the observations, in read order, are \(A\), \(B\), and \(C\), the ordered zero-store destinations are:

\[
64C,\quad 32B,\quad 1{,}048{,}576A,\quad 524{,}288A,\quad
1{,}048{,}576A,\quad 524{,}288A.
\]

The first observation supplies all four large-scale destinations. The second supplies the destination scaled by 32; the third supplies the first destination, scaled by 64.

These are three represented observations, not one captured snapshot. No intervening indirect call appears among them, but storage stability and read sensitivity are unresolved.

Control is then assigned zero. Four further explicit zero assignments occur later. No assignment establishes that Control remains zero across calls or overlapping accesses.

### Call-result-driven halfword phases

The next region alternates indirect calls with halfword stores. Call-produced values supply destinations, stored values, and offsets. Several combined results are consumed through separate low and high 32-bit portions.

Destination forms include:

- Twice a retained numerical base.
- The retained base itself.
- The base plus its low 24 bits logically shifted right by fourteen.
- The base multiplied by 256.
- That multiplied base plus a separately returned offset.

The masked-and-shifted addition is a byte offset, not a halfword index.

Stored values include explicit zeros, truncated address-derived values, and halfwords retained from preceding groups. Intervening calls prevent treating these groups as an uninterrupted transaction.

Several bases are formed by shifting a 32-bit quantity left by sixteen. Under modular 32-bit arithmetic, such bases have zero low sixteen bits; further left shifts retain that property. A derived halfword can consequently be zero even when the wider destination expression is nonzero.

One halfword payload is formed by masking a retained quantity with 0x3FFFFFFF, logically shifting right by twenty, then shifting left by fifteen. After sixteen-bit truncation, only bit twenty of the masked quantity contributes. The stored pattern is therefore zero or 0x8000. Its destination still depends on a separate call result.

Later stores include a pair at a masked-base-derived address, repeated pairs at another retained base, and four scaled clearing stores. These address relationships establish neither object boundaries nor ownership.

### Explicit address-zero phase

A later phase establishes zero-valued bases and then performs twelve successive halfword stores. Every store targets numerical address zero and stores zero.

These are explicit represented accesses, not omitted operations or a null-check branch. Whether address zero is writable is **documented_only**. The contract adds no protective check.

Control receives another zero assignment after this phase.

### Returned-address and secondary-result clearing

A call-produced address receives zero at twice the address and then zero at the address itself.

Four subsequent call groups expose secondary-result address bases:

- Each of the first three groups performs two halfword-store pairs.
- The fourth performs one pair.
- Every pair writes zero at twice its base, then zero at its base.

No represented allocation, ownership, lifetime, or accessibility guarantee accompanies those bases.

Scratch then receives its first explicit zero assignment, through an expression whose represented value is zero.

### Byte-selected destinations and word fields

Much of the later finite prefix uses an unsigned byte observation as a numerical selector. Seventeen is added to that observation, and one byte is written at the resulting address.

For this pattern, the destination lies between 17 and 272 inclusive. The observed byte is not a loaded pointer.

Selector-read addresses depend on retained values, returned values, scaled bases, and offsets of one. Many locations are read again after calls. A previous selector observation does not replace a later read.

Payloads include:

- Zero.
- Low bytes of returned or address-derived quantities.
- Low bytes of 32-bit memory observations.
- Masked or logically shifted retained values.

Other byte writes use offsets one, seventeen, and twenty-eight from differently derived bases. In two paired-write groups, the write at offset seventeen precedes the write at offset one.

Word accesses frequently use offset twenty, but their bases have different scales, including four and sixteen. No uniform record layout is established.

A later pattern reads words at a derived base and base plus four and passes base plus twelve to calls. Only those accesses and arguments are established; no array extent or structure type follows.

### Scratch capture before its second zero assignment

Before Scratch is explicitly zeroed a second time, its contents are captured immediately after a word store carrying masked call-derived arithmetic.

The captured value is retained across intervening calls. A later word store, at four times a newly returned quantity plus twenty, uses that capture shifted left by five.

This is not a fresh Scratch read. The payload is not established to be zero: calls and potentially overlapping accesses have occurred since the first zero assignment.

Additional calls, stores, and selector operations separate this retained-value use from the second explicit zero assignment.

### Constant byte writes and address-68 observations

At a retained base, a word is read and its value shifted left by ten. The function then writes byte value eight at base plus seventeen.

A separate 32-bit read at numerical address 68 supplies an argument to the following indirect call. After additional calls, byte value five is written at the same retained base plus seventeen. Address 68 is independently read again for another call argument.

Thus eight precedes five, calls separate the two writes, and the address-68 observations are distinct. No lasting value at either destination is guaranteed.

Much later, a third independent 32-bit read at address 68 supplies a word-store payload. If the relevant returned 32-bit quantity is \(T\), the destination is \(8T+20\).

The function retains:

\[
D=(T\mathbin{\&}\text{0x3FFFFFFF})\mathbin{\gg}20,
\qquad 0\le D\le 1023.
\]

After intervening calls, a separately evaluated word read at \(68+D\) supplies a payload stored at four times a newly returned quantity plus twenty.

Even if \(D=0\), this is a new read of address 68. Nonzero offsets need not preserve word alignment.

### Late Scratch and Late-base boundaries

Late-base has three distinct observations:

| Observation | Use |
|---|---|
| First, earlier in the byte-writing region | Selects a zero-byte destination at observation plus seventeen; the retained value also feeds arithmetic and calls. |
| Second, after Scratch’s second zero assignment and later calls | Selects a byte destination receiving the low byte of a retained Scratch capture. |
| Third, after further calls | Selects another byte destination and is retained for a later word-read address scaled by 64. |

Only the third observation supplies that scaled word-read base.

The late Scratch ordering is:

1. Scratch receives its second explicit zero assignment.
2. Calls occur.
3. A zero word is stored at four times a returned quantity plus twenty.
4. Scratch is read and captured.
5. Further calls precede the second Late-base observation and its byte store.

The capture supplies that store’s low-byte payload and shifted call arguments, including a left shift by two and a logical right shift by six. After more calls, the third Late-base observation selects a byte destination receiving the low byte of the same capture logically shifted right by twenty-two.

Further calls precede a word read at 64 times the retained third Late-base observation. Let the observed word be \(W\). The function stores \(W\) at \(4W+20\).

Only after that store does a fresh Scratch read determine another base, scaled by 33,554,432. This base is retained across calls; a later word store places \(W\) at base plus twenty.

The post-zero capture and the fresh address-producing read are distinct. Neither the zero assignment nor the capture determines the fresh observation. The intervening word store could itself overlap Scratch.

### Final finite operations and terminal repetition

A returned unsigned 32-bit quantity is logically shifted right by eighteen and assigned to Shifted-result. Its value lies between zero and 16,383. A subsequent logical right shift of that retained quantity by nineteen yields zero. Calls receiving these values still have unknown effects.

Additional selector operations and word stores follow. Some word payloads are explicitly zero; others are scaled values retained across calls.

Immediately before the terminal loop:

- A returned quantity is shifted left by two.
- An unsigned byte is read at numerical address one.
- The shifted quantity’s low byte is written at selector plus seventeen.
- The shifted quantity is retained both as an initial call argument and as the initial loop-store source.

Each iteration contains two groups of five indirect calls. Between the groups, address one is reread and a byte is written at the new selector plus seventeen. Its payload is the low byte of the retained store-source quantity logically shifted right by twenty-two.

At the end of the first iteration, the store-source becomes zero. Consequently, every later loop byte-store payload is zero if execution continues.

A newly returned quantity shifted left by two independently refreshes the next iteration’s call argument. The latest selector also supplies a later call argument shifted left by eighteen. Zero store payloads do not imply zero future call arguments.

No exit condition, timeout, iteration limit, or normal return is represented.

## Side effects

The established footprint includes indirect calls, byte and word reads, byte/halfword/word stores, explicit shared-state assignments, and potentially unbounded repetition.

No atomicity, reentrancy, thread-safety, idempotence, or storage-disjointness guarantee is established. Intermediate accesses and call boundaries matter even when final memory contents coincide.

No explicit rollback is represented. This does not prohibit dependencies from overwriting or restoring earlier contents, and it does not determine fault-handler behavior. A write event establishes an access in the represented sequence, not a guarantee that its value remains stored.

No explicit allocation or release operation is identifiable in this body. Dependencies may allocate or release memory. Arguments, returned addresses, and shared locations carry no established ownership transfer or lifetime guarantee.

## Dependencies

The supplied opaque mapping identifies F-bf18bfdcec5e only. No opaque function IDs are supplied for the indirect dependencies; their identities and individual contracts remain **documented_only**.

Unknown dependency properties include:

- Argument and return conventions.
- Meaning and validity of secondary-result state.
- Whether paired result portions constitute one actual 64-bit return.
- Preserved registers and shared state.
- Memory modification, restoration, allocation, and release.
- Normal return, nontermination, and fault behavior.

Call boundaries cannot be replaced by no-ops. Shared observations separated by calls cannot be merged without additional stability evidence.

## Acceptance examples

These examples are conditional static consequences, not executed tests. They assume preceding execution reaches the described operation and the relevant arithmetic and accesses are supported.

1. **Initial payload.** With fourth-argument pattern 0xA55A, five initial halfword-store events carry 0xA55A. Later clearing may replace their contents without removing those events from the described sequence.

2. **Independent clearing observations.** If the three Clear-source reads yield 1, 2, and 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

3. **Address-68 changes.** If calls modify address 68 between reads, each argument or payload uses its respective observation. A later zero masked offset still requires another independent read.

4. **Retained early Scratch.** If the pre-second-zero capture is 3, its later shifted word payload is 96. Subsequent modifications of Scratch do not substitute a new observation for that capture.

5. **Late Scratch capture.** If the post-zero capture is 0x00400001, the two described byte payloads are one and one. A later fresh Scratch observation independently determines the scaled destination.

6. **Late-base retention.** If its three observations differ, the later word-read address uses 64 times the third observation, not either earlier value.

7. **Selector boundary.** Selector observations of zero and 255 choose numerical destinations 17 and 272 respectively. An observation of 200 chooses 217, not an address loaded from a pointer table.

8. **Terminal transition.** If the initial loop-store source is 0x00400000, the first loop byte store writes one. Subsequent loop stores write zero while independently rereading their selectors.

9. **Inaccessible zero address.** If address zero is not writable when the twelve-store phase is reached, continued execution is not guaranteed. No recovery result is established.

10. **Dependency restoration.** If a reached dependency restores storage modified earlier, that restoration is not excluded by this contract. The body supplies no explicit rollback mechanism and no guarantee that earlier contents remain changed.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete entry convention.
- Processor overflow, pointer conversion, alignment, endianness, access ordering, and fault semantics.
- Accessibility and physical meaning of scaled and low numerical addresses.
- Complete shared-storage widths, overlaps, volatility, and external mutation.
- Dependency identities, state preservation, memory effects, ownership, and return behavior.
- Whether dependencies or fault handlers restore previously modified storage.
- Object boundaries and lifetimes.
- Completeness of the supplied representation and actual reachability of terminal repetition.

Stable globals, harmless repeated stores, persistent write values, and irreversible effects are not assumed.

## Evidence

This contract derives from the supplied static representation. No implementation access, dependency inspection, runtime execution, or tests have been performed.

Established evidence comprises represented access widths, distinct read boundaries, retained-value relationships, numerical address calculations, repeated stores, call ordering, shared-state assignments, and unconditional terminal repetition. The absence of an explicit rollback operation establishes only that absence within the represented body.

The supplied material reports removed unreachable regions and overlapping shared-storage symbols. Those reports limit completeness and layout conclusions; they do not establish additional behavior, justify merging observations, or constrain unknown dependency and fault-handler effects.
