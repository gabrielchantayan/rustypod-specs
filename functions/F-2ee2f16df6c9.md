<!-- Trusted provenance: F-2ee2f16df6c9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2ee2f16df6c9

## Purpose

F-2ee2f16df6c9 performs an ordered sequence of indirect calls, mixed-width memory accesses, global-state updates, and address-derived writes, followed by an unconditional terminal loop.

**Established static evidence:** The supplied representation declares no return value and shows no normal return. Explicit accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Several destinations are calculated by scaling the numeric representation of an address rather than by locating fields within an object.

**Inferred intent:** Repeated clearing and stores surrounding calls resemble initialization or device programming. No particular device, initialization protocol, allocation API, or application purpose is established.

This contract describes the supplied static representation, not independently verified executable behavior. Unresolved details are marked **documented_only**.

## Interface

### Explicit inputs

| Argument | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use is visible. |
| Second | Opaque 32-bit value | No explicit use is visible. |
| Third | Pointer to a signed 16-bit quantity, repeatedly converted to 32-bit integers | Direct destination and numeric source for scaled destinations and stored values. |
| Fourth | Opaque 16-bit pattern | Repeatedly stored during the opening sequence. |

A writable halfword at the third argument is insufficient for normal progress. The function also accesses scaled, global-derived, call-derived, fixed, and low addresses.

Additional effective inputs include:

- An entry-state 32-bit register value.
- An entry-state signed 16-bit register value.
- Entry link state used to calculate the first call target.
- Global storage and dynamically addressed memory.
- Primary results, secondary-register outputs, and paired 64-bit results from indirect calls.

The four declared arguments do not constitute a complete reproducible execution interface.

### Results and completion

There is no declared result and no visible successful return. If the terminal loop is reached and its calls and accesses continue normally, execution continues indefinitely.

A fault, trap, non-returning dependency, or external interruption may prevent further progress. No visible recovery mechanism handles these outcomes.

### Widths and notation

The following mathematical labels describe values, not implementation identifiers:

- \(P\): the third argument’s 32-bit numeric address.
- \(V\): the fourth argument’s 16-bit pattern.
- \(S\): the additional signed 16-bit entry value.
- \(A\): the low 16 bits of \(S\) shifted left by five.
- \(B\): the low 16 bits of \(P\) shifted left by seven.

Arithmetic intermediates are predominantly 32 bits. Halfword and byte stores retain only the low 16 or eight bits respectively. A paired result is separated into low and high 32-bit components; this does not specify its memory layout.

Unsigned masking and logical right shifts support bitwise conclusions. Signed overflow, signed left shifts outside their valid domain, and integer-to-pointer conversions do not establish portable arithmetic. Address formulas and examples involving them are conditional on the execution environment’s interpretation.

Endianness, alignment requirements, and hardware ordering are **documented_only**.

### Stable identities for global storage

These descriptive identities remain consistent throughout this contract:

| Identity | Established role |
|---|---|
| **Clearing-address region** | Read three times to supply the first global-derived clearing destinations. Its represented values are 32-bit integers. |
| **Repeated-clear region** | Assigned zero five times before the later word-and-byte body. |
| **Late-state region** | Assigned zero twice; independently read three times for later values and destinations. |
| **Selector-address region** | Independently read three times for numeric byte destinations and a retained word-read address. |
| **Quotient region** | Assigned a call-derived unsigned quantity shifted right by 18. |

Complete declarations are unavailable for the last four regions. Their access widths cannot be inferred solely from assignment syntax or subsequent 32-bit conversions. The selector-address region is not established as an unsigned-byte selector.

These labels distinguish represented storage references; they do not establish disjointness.

## Behavior

### 1. Entry calls and opening halfword writes

Four indirect calls precede the first explicit store:

1. A call receives \(P\) shifted left by one and the additional 32-bit entry value shifted left by four.
2. A call has no explicitly represented arguments.
3. A call receives \(P\) shifted left by one in both represented argument positions.
4. Another call has no explicitly represented arguments.

The first target depends on entry link state. Later targets are calculated using embedded constants. Omitted arguments do not establish an argument-free machine interface.

After normal continuation, the opening halfword stores occur in this order:

| Order | Destination | Value |
|---:|---|---|
| 1 | \(2P\) | \(V\) |
| 2 | \(P\) | \(A\) |
| 3 | \(128P\) | \(V\) |
| 4 | \(64P\) | \(A\) |
| 5, 7, 9 | \(128P\) | \(V\) |
| 6, 8, 10 | \(64P\) | \(B\) |
| 11, 13, 15, 17 | \(128P\) | Zero |
| 12, 14, 16, 18 | \(64P\) | \(B\) |

No indirect call separates these stores. Repeated stores remain distinct observable events; final memory contents alone do not describe the sequence.

### 2. Three global reads precede six clearing stores

The clearing-address region is read **three separate times before the first clearing store**:

- The **first snapshot** supplies the final four destinations.
- The **second snapshot** supplies the second destination.
- The **third snapshot** supplies the first destination.

The six stores are 16-bit zero writes:

| Store order | Destination |
|---:|---|
| 1 | Third snapshot multiplied by 64 |
| 2 | Second snapshot multiplied by 32 |
| 3 | First snapshot multiplied by 1,048,576 |
| 4 | First snapshot multiplied by 524,288 |
| 5 | First snapshot multiplied by 1,048,576 |
| 6 | First snapshot multiplied by 524,288 |

There are no represented calls between these reads and stores. That does not justify replacing the three reads with one: concurrent mutation, device-backed reads, or overlapping storage may distinguish them.

The final four stores reuse the first retained snapshot. They do not reload the region after either of the first two stores.

### 3. Call-dependent setup and halfword programming

The repeated-clear region receives five explicit zero assignments before the word-and-byte body. These assignments occur at separate boundaries among call and clearing groups; they are not one continuous clearing operation.

Calls in this portion receive explicit zeros, shifted earlier results, forwarded results, and components of paired results. There is no visible success/failure branch before results become values or addresses.

The middle halfword-programming section uses destinations including:

- Twice a derived address.
- A derived address itself.
- A derived address plus its low 24 bits logically shifted right by 14.
- A derived address multiplied by 256.
- That multiplied address plus a call-produced offset.
- A reduced address obtained from the low 24 bits of another address, logically shifted right by eight.

Values include zero, retained halfwords, truncated call results, and truncated shifted addresses. Calls separate many store groups, so memory and global state may change between them.

Several bases are formed by shifting 32-bit result components left by 16. Under a 32-bit bit-vector interpretation, their low 16 bits are zero. Converting those bases, or those bases shifted left by eight or ten, to halfwords consequently produces zero. Large displayed shifts do not establish nonzero configuration values.

A later group contains **twelve consecutive halfword zero stores to address zero**, derived from explicitly zero retained values. There is no null check or no-op interpretation. If address zero is not writable, normal progress may stop at the first store.

Following calls supply further destinations. One primary-result group writes zero at twice its result and at the result itself. Four additional groups use secondary-register outputs as destinations; the first three perform four alternating stores at twice the output and the output, while the fourth performs two. Their interfaces remain unresolved.

### 4. Word-and-byte processing

The later body repeatedly combines:

- Word stores at scaled bases plus 20.
- Word reads at offsets including zero, four, and 20.
- Unsigned-byte selector reads at derived addresses, often plus one.
- Byte stores at a loaded selector plus 17.
- Calls between value-setting, replacement, and clearing stores.

An unsigned-byte selector has range 0–255. A destination formed directly as that selector plus 17 therefore lies at addresses 17–272. This bound does **not** apply to destinations derived directly from the selector-address global region.

Some access combinations resemble records with words at offsets zero and four, a passed address at offset 12, and state at offsets 17 or 20. A single structure layout is not established: bases are repeatedly rescaled and dependencies may modify the underlying memory.

A word read remains a 32-bit access even when only its low byte is stored. Selector reloads remain separate accesses, especially across calls. Where a byte selector and word value occur within one represented store expression, their relative evaluation order is not independently established; both supply that store.

Two direct stores change the byte at a retained base plus 17 to **8**, then later **5**, with calls between them. The fixed-address reads described below occur around these transitions.

### 5. Late-state region: clear, snapshot, reload

The late-state region is initially assigned zero before the long selector-processing sequence. Three later reads have different retention boundaries.

**First snapshot — retained for a shifted word value.**  
After a call-dependent word store, the region is read. Calls then intervene before its retained value, shifted left by five, is stored as a word at a new call-derived base multiplied by four plus 20. This store uses the snapshot, not a reload after the calls. The earlier zero assignment does not prove that the snapshot is zero.

**Second snapshot — after the second clear and another word store.**  
Much later, the region is assigned zero again. A call group follows, then a word zero store at a call-derived base multiplied by four plus 20. Only after that store is the late-state region read again.

This second snapshot is retained across subsequent calls. Its low eight bits supply a byte store using the second selector-address read. Later, its bits 22–29 supply another byte store using the third selector-address snapshot. Both values come from this same late-state snapshot.

**Third snapshot — retained for a destination.**  
After the retained selector-address snapshot has supplied a word-read address, that word is stored at four times its own value plus 20. The late-state region is then read a third time. This fresh value is multiplied by \(2^{25}\) and retained as destination material across calls. A later word store writes the previously loaded word at that retained destination plus 20.

The third snapshot is neither the earlier shifted-word snapshot nor the second, byte-producing snapshot. The preceding word store may itself affect overlapping storage.

### 6. Selector-address region: three independent reads

The selector-address region is read three times, separately from ordinary byte-selector reads.

**First read — early direct byte destination.**  
During the long word-and-byte sequence, its value is converted to a 32-bit unsigned quantity, and a byte zero is stored at that value plus 17. The snapshot remains available across calls: it supplies call arguments and subsequently helps locate a fresh byte-selector read at twice the retained value plus one.

**Second read — direct destination using late-state data.**  
After the late-state region’s second snapshot has been retained across calls, the selector-address region is read again for a byte destination. The function stores the low eight bits of that late-state snapshot at the newly read address value plus 17. This destination is not derived from the first selector-address snapshot.

**Third read — shared byte destination and later word-read base.**  
After further calls, the selector-address region is read a third time and retained as a 32-bit unsigned value. A byte store at this value plus 17 receives bits 22–29 of the second late-state snapshot.

Calls then intervene before a word is read at **64 times this same retained selector-address value**. The global is not reloaded for that word address. Changes made by those calls can affect the word’s contents, but do not replace the already retained numeric base.

The loaded word subsequently supplies both stored data and further address calculations.

### 7. Fixed address 68 and the later derived-offset read

The representation contains three independent word reads at fixed address **68**:

1. After the direct byte store of 8 at a retained base plus 17, a word from address 68 supplies the second argument of a call.
2. Following intervening calls and the direct byte store of 5 at that base plus 17, another word from address 68 supplies a later call’s second argument.
3. Much later, a fresh word from address 68 supplies a word store at eight times a newly obtained call result plus 20.

None of these reads is established to equal another. In particular, calls between them may mutate address 68.

The third read is followed by calls and a **different word read**. Its address is 68 plus a retained unsigned quantity formed by masking the earlier call result to 30 bits and shifting right by 20. That quantity ranges from 0 through 1,023, so the derived read begins at an address from 68 through 1,091.

The derived read supplies a word store at four times a later call result plus 20. Even if its offset happens to be zero, it remains a new read after intervening calls, not reuse of the third fixed-address snapshot.

### 8. Quotient update and terminal loop

A call result, interpreted as unsigned 32 bits, is shifted right by 18 and assigned to the quotient region. The retained assigned quantity is between 0 and 16,383. Its later logical right shift by 19 is zero.

This conclusion concerns the retained value, not a reload of the global after calls.

Before the terminal loop, a retained index is explicitly zero. The associated selector read therefore accesses an unsigned byte at address 1. The function stores the low byte of a call-derived value shifted left by two at the selector plus 17.

The terminal loop has no visible exit. Each iteration performs calls, reloads the selector byte at address 1, writes at the newly selected address plus 17, performs further calls, and obtains a result shifted left by two for the next iteration’s first argument.

The first internal loop store uses bits 22–29 of the retained pre-loop shifted value. At the end of that iteration, its retained source is explicitly replaced with zero. Subsequent internal loop stores therefore contain zero, provided execution continues normally.

The destination is not fixed: address 1 is read again each iteration and may have changed.

## Side effects

Explicit effects include halfword writes through supplied, scaled, global-derived, call-derived, and zero addresses; word reads and writes through computed addresses; low-address byte reads and writes; and assignments to the identified global regions.

The supplied material reports overlapping global storage views. Neither the descriptive regions nor dynamically calculated destinations may be assumed disjoint. A store can therefore affect a later global reload, selector read, or fixed-address read.

No explicit allocation or release primitive is identified. This does not establish that dependencies allocate nothing or release nothing. No ownership transfer, exclusive access, lifetime extension, or release permission is established.

Normal progress requires callable indirect targets and supported memory accesses. Dependency outputs become addresses, so checking only the explicit inputs cannot establish these preconditions.

There is no visible validation, error return, rollback, exception handler, or recovery branch. Earlier effects are not visibly undone after a fault. Atomicity, reentrancy, thread safety, and idempotence are not established.

## Dependencies

The only supplied canonical opaque function ID is **F-2ee2f16df6c9**. No opaque IDs are supplied for its indirect dependencies; their identities remain **documented_only** rather than being invented.

Unresolved dependency properties include signatures, calling conventions, argument meanings, primary and secondary results, paired-result interpretation, global preservation, memory mutation, allocation, release, error signaling, and non-returning behavior.

Repeated target-calculation patterns do not establish a shared dependency identity. Calls with omitted represented arguments are not established as pure or free of machine-state inputs.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening trace.** Given normal entry-call continuation and supported addresses, the first two explicit stores are \(V\) at \(2P\), then \(A\) at \(P\). The opening trace contains four stores of \(V\) at \(128P\), followed by four zero stores there, interleaved with stores at \(64P\).

2. **Distinct clearing snapshots.** If the clearing-address reads yield 1, 2, and 3 in that order, the first destinations are 192 and 64. The remaining destinations alternate 1,048,576 and 524,288 twice. Using one snapshot for all six destinations is inconsistent.

3. **Snapshot across calls.** If the first late-state snapshot is 3 and a later dependency changes its storage to 9, the shifted word store still receives 96, subject to supported arithmetic. A later independent read may observe 9 or another current value.

4. **Second clear is not a constant guarantee.** If a dependency or the intervening word store changes late-state storage after its second clearing, the second snapshot need not be zero.

5. **Retained selector-address base.** If the third selector-address read yields 10, its byte destination is 27 and the later word-read address is 640. A dependency changing the global to 20 does not change that retained address to 1,280.

6. **Independent address-68 reads.** If successive fixed-address reads yield 7, 11, and 13, the two call arguments use 7 and 11, and the later word store uses 13. A subsequent derived-offset read has its own value, including when its offset is zero.

7. **Byte-selector boundary.** A byte selector of 255 selects destination 272. This does not bound destinations obtained directly from the selector-address region.

8. **Fault and continuation.** An unsupported address-zero write may stop progress without recovery. Conversely, if the terminal loop continues normally, it does not return, and its internal byte stores contain zero from the second iteration onward.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the supplied representation to executable control flow and calling conventions.
- Intended application behavior.
- Missing global declarations, exact access widths, aliases, and initial contents.
- Target treatment of signed overflow, shifts, and integer-derived addresses.
- Endianness, alignment faults, memory permissions, device semantics, and concurrency.
- Dependency contracts and secondary-register provenance.
- Relative evaluation order of accesses embedded within single expressions.
- External fault handling or nonlocal control transfer.
- A complete concrete address trace through dependency-dependent portions.

These unknowns prevent treating the function as a portable initializer or a complete four-argument API.

## Evidence

This contract rests solely on static inspection of the supplied representation.

Established evidence includes the explicit widths, opening store order, three clearing-address reads before their stores, late-state and selector-address snapshot boundaries, independent fixed-address-68 reads, mixed-width accesses, address-zero stores, indirect result propagation, and unconditional terminal loop.

Initialization and device-programming interpretations are inferred intent only. Dependency semantics and executable runtime outcomes are unverified.

No implementation access, runtime execution, or tests have been performed.
