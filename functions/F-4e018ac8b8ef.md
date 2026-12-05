<!-- Trusted provenance: F-4e018ac8b8ef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4e018ac8b8ef

## Purpose

F-4e018ac8b8ef performs an ordered sequence of indirect calls and computed-address memory accesses, then enters an unconditional repeating call-and-write sequence. No reachable normal return is represented.

Its application-level purpose is **documented_only**. Repeated clearing operations and overlapping shared storage suggest initialization or control-state manipulation, but do not establish a device, protocol, object model, or successful initialization outcome.

This contract distinguishes:

- **Established static evidence:** displayed access widths, operation order, arithmetic relationships, and control flow.
- **Inferred intent:** possible meanings that are not behavioral requirements.
- **documented_only:** unresolved behavior, including dependency effects and platform semantics.

Every later operation is conditional on preceding calls returning and preceding accesses completing.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No visible direct use. |
| Second | 32-bit opaque value | No visible direct use. |
| Third | Address represented as a pointer to a signed 16-bit element | Used numerically in address scaling and shifts; also receives a direct 16-bit write. |
| Fourth | 16-bit opaque pattern | Supplies repeated opening halfword writes. |

The third input is not a bounded-array interface. Its numeric address determines multiple destinations; a writable two-byte object at that address alone is insufficient.

### Implicit inputs

Execution additionally depends on:

- Entry return-link-related state used to construct the first call target.
- An implicit 32-bit value shifted left by four for the first call.
- An implicit signed 16-bit value used in opening stores.
- Additional machine-register outputs of calls, some treated as addresses.
- Shared storage and memory reached through computed addresses.

The complete calling convention is **documented_only**. The explicit inputs do not fully determine execution.

### Outputs, termination, and preconditions

There is no explicit result, success indication, or recoverable error result. If execution reaches the terminal loop and all subsequent operations complete, it does not return normally.

This does not promise infinite execution: a dependency may not return, an access may fault, or external control may intervene.

Reaching any operation requires executable call targets, valid implicit state, permitted memory accesses, and any platform-required alignment. No visible validation enforces these conditions. Null handling, bounds checking, and fault recovery are not established.

## Behavior

### Widths and arithmetic

Addresses and ordinary arithmetic operands are represented at 32-bit width. Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some call results are represented as 64-bit quantities whose low and high 32-bit components are consumed separately.

The following notation describes values, not implementation identifiers:

- \(P\): numeric address of the third input.
- \(D\): fourth input’s 16-bit pattern.
- \(H\): low 16 bits of the implicit signed halfword shifted left by five.
- \(Q\): low 16 bits of \(P\) shifted left by seven.
- \(\operatorname{low}_n(x)\): the low \(n\) bits of \(x\).

A narrow store retains only its destination width. Storing a word-derived byte therefore stores the word’s low eight bits, independently of memory byte order.

Where a 32-bit bit-vector interpretation applies, arithmetic discards overflow beyond 32 bits. Signed multiplication and signed left-shift semantics are **documented_only**; formulas involving them must not be interpreted as unrestricted mathematical integers or assumed portable.

All displacements below are byte displacements unless stated otherwise.

### Opening calls and halfword writes

Four indirect calls precede the first direct write:

1. A call receiving twice \(P\) and the implicit 32-bit value shifted left by four.
2. A call with no displayed explicit arguments.
3. A call receiving twice \(P\) in both displayed argument positions.
4. Another call with no displayed explicit arguments.

Their targets depend on entry state or embedded control-flow constants. Their effects are unresolved.

The following halfword writes then occur:

| Group | Ordered destinations | Ordered values |
|---|---|---|
| Initial | \(2P\), then \(P\) | \(D\), then \(H\) |
| First pair | \(128P\), then \(64P\) | \(D\), then \(H\) |
| Next three pairs | \(128P\), then \(64P\), for each pair | \(D\), then \(Q\) |
| Final four pairs | \(128P\), then \(64P\), for each pair | Zero, then \(Q\) |

These are numeric address multipliers, not element offsets. Repeated writes remain distinct events, including when addresses alias or storage has write side effects.

### Distinct shared locations

The representation exposes five separately identified shared roles:

| Contract designation | Established role |
|---|---|
| Address-source global | Read three times to construct the initial six clearing destinations. |
| Repeated-clear global | Receives five explicit zero assignments before the byte-oriented phase. |
| Word-state global | Receives two zero assignments and has three meaningful captures described below. |
| Selector/base global | Read on three separate occasions for direct byte destinations and a later scaled word read. |
| Shifted-result global | Receives a returned unsigned value shifted right by 18. |

These roles must not be merged into a generic shared-state snapshot. The overlapping-storage warning prevents assuming disjointness or exact declared widths for every shared symbol. In particular, the selector/base global is not established to be an unsigned byte.

### Initial shared-address reads and clearing

After the opening stores, the address-source global is read **three times before the first clearing store**:

- The first read supplies a retained 32-bit value, \(A_1\).
- The second supplies \(A_2\), used to construct the destination scaled by 32.
- The third supplies \(A_3\), used for the first clearing destination, scaled by 64.

The six 16-bit zero stores occur in this order:

| Position | Destination |
|---|---|
| 1 | \(64A_3\) |
| 2 | \(32A_2\) |
| 3 | \(2^{20}A_1\) |
| 4 | \(2^{19}A_1\) |
| 5 | \(2^{20}A_1\) |
| 6 | \(2^{19}A_1\) |

No indirect call or direct store is displayed between these three reads. Nevertheless, replacing them with one snapshot requires an independently established stability condition. Concurrent mutation, externally changing storage, or read-sensitive memory behavior cannot be excluded.

The repeated-clear global then receives zero. Its next two zero assignments follow separate call sequences. Its fourth follows the extensive result-derived halfword phase; its fifth follows the zero-derived halfword phase. These assignments do not establish a persistent zero value between them.

### Result-derived halfword phase

Indirect-call chains construct arguments and addresses from returned words and returned low/high word pairs. Established relationships include:

- A returned word supplied both unshifted and shifted left by eight.
- A returned word supplied in two argument positions.
- High result components shifted by 2, 16, and 19 bits.
- Further arguments involving shifts by 18, 21, 25, and 28 bits.

These operations do not establish allocation sizes or physical memory dimensions.

Several groups use a base \(B\) formed by shifting a returned high component left by 16. Their halfword destinations include:

- \(2B\) and \(B\).
- \(B+((B\mathbin{\&}0xFFFFFF)\mathbin{\text{logical-right-shift}}14)\).
- \(256B\).
- A returned offset plus \(256B\).

The groups differ in ordering, carried values, and inclusion of the \(256B\) destinations. They are not interchangeable.

The first group writes zero at \(2B\), zero at the masked-displacement address, a shifted-base halfword at \(2B\), and another shifted-base halfword at \(B\). Later groups reuse carried halfwords and introduce call-derived offsets.

Under 32-bit bit-vector arithmetic, a base formed by shifting left by 16 has zero low 16 bits. Several subsequent shifted values therefore truncate to zero on halfword stores. Those accesses remain observable events.

One masked-field calculation shifts a selected bit into the halfword’s highest bit. Its stored result is either zero or \(0x8000\), not an unrestricted shifted integer.

The phase also derives smaller addresses from a base’s masked low 24 bits and its upper 16 bits, then performs additional repeated halfword writes.

### Zero-derived and additional-output writes

A later phase explicitly establishes zero-valued working quantities. Their shifted and masked forms pass through further calls, followed by **twelve displayed halfword stores** whose destinations and values collapse to zero under the literal represented calculations.

The contract does not reinterpret address zero as a safe object. These operations require an environment permitting the represented low-address accesses.

After the fifth repeated-clear assignment, another call chain returns a primary address used for two halfword zero writes: first at twice that address, then at the address itself.

Four subsequent groups instead use additional machine-register outputs as addresses. The first three each perform that same ordered pair twice; the fourth performs it once. Validity and availability of those additional outputs are **documented_only**.

The word-state global then receives its first zero assignment.

### Byte-selected accesses and word-state writes

The extensive byte-oriented phase alternates call chains with direct accesses. A recurring relationship reads an unsigned byte from a computed address and writes one byte to address \(17+\text{selector}\). For this form alone, the destination is between 17 and 272 inclusive.

Other writes use direct bases plus 1 or 17. In particular, a destination formed directly from the selector/base global is not automatically constrained to that byte-selected range.

Word-derived selected writes retain only the source word’s low byte. Later writes often reread the selector after unknown calls; they need not target the earlier destination.

Established word accesses include:

- Stores at a computed quantity scaled by 4, 8, or 16, plus 20.
- Other scaled word stores with the same 20-byte displacement.
- Reads feeding later byte stores and call arguments.
- Word collections accessed at offsets 0 and 4, with addresses at offset 12 passed to calls.

An address passed at offset 12 does not establish a direct read at that offset, a complete record layout, ownership, or record count.

Additional direct byte effects include a write at a computed base plus 28 and writes of 8, then 5, at one retained base plus 17. Calls separate the 8 and 5 writes; no visible acknowledgment controls the transition.

### Shared captures and their read order

The word-state global has three meaningful reads, distinct from its two zero assignments.

**Earlier capture.** Well after its first zero assignment, a word-store operation is followed by a read of the word-state global. That captured 32-bit value survives intervening call sequences and later supplies a word-store value shifted left by five. The source is not reread for that store. The earlier zero assignment does not establish that the capture is zero.

**Later zero assignment and capture.** After further byte and word-collection operations, the word-state global is assigned zero again. Calls follow, then a computed word destination receives zero. Only afterward is the word-state global captured again, as an unsigned 32-bit value \(W\).

**Subsequent fresh read.** After the uses of \(W\) described below, the word-state global is read afresh to construct another word-store destination. This is not reuse of \(W\).

The selector/base global has three separate reads in this order:

| Read | Uses and ordering |
|---|---|
| First | Occurs during the earlier byte-oriented phase. Its converted value supplies a direct zero-byte destination at that value plus 17 and later call arguments. A subsequent byte selector is read from twice the captured value plus 1. |
| Second | Occurs after the later capture \(W\) and intervening calls. Its value supplies the direct destination for storing \(\operatorname{low}_8(W)\) at that value plus 17. |
| Third | Occurs after further calls using \(W\), including arguments derived from \(W\) shifted left by two and logically right by six. Its captured value \(S\) supplies the destination for storing \(\operatorname{low}_8(W\mathbin{\text{logical-right-shift}}22)\) at \(S+17\). After additional calls, the same captured \(S\), not a fourth global read, supplies a 32-bit read address \(64S\). |

Let \(M\) be the word read at \(64S\). The function stores \(M\) at \(4M+20\). It then performs the fresh word-state-global read, constructs a destination from that read multiplied by \(2^{25}\), and retains that destination across intervening calls. A later word store writes \(M\) at the retained destination plus 20.

Thus the later byte values depend on captured \(W\), while the later scaled store destination depends on a fresh shared read. Unknown calls and possible aliasing prevent substituting either value for the other.

### Fixed and computed low-memory reads

The fixed 32-bit word at numeric address 68 is read on three separate occasions:

1. After the retained-base byte write of 8, as an indirect-call argument.
2. After intervening calls and the byte write of 5, as another indirect-call argument.
3. Much later, as data for a word store at a returned unsigned quantity scaled by eight plus 20.

These are fresh reads, not one cached value.

After the third fixed-address read, a masked field is derived from that returned quantity:

\[
K=(R\mathbin{\&}0x3FFFFFFF)\mathbin{\text{logical-right-shift}}20.
\]

Further calls precede a separate 32-bit read at \(K+68\); its value is stored at another call-derived destination scaled by four plus 20. This is a **computed-address read with a 68-byte displacement**, not an unconditional fourth read of the fixed word. Under the represented unsigned arithmetic, \(K\) ranges from 0 through 1023. The computed read coincides with address 68 only when \(K=0\).

### Final bounded results and terminal loop

A returned unsigned 32-bit value is logically shifted right by 18 and assigned to the shifted-result global. The assigned numeric value is between 0 and 16,383. Calls and byte writes follow; persistence of that global assignment is not established.

A separate later returned value is also shifted right by 18. Its further logical right shift by 19 supplies zero as a call argument. This is a separate result dependency, not a readback of the shifted-result global.

Before the terminal loop, a zero-valued selector-base quantity makes the selector read address equal to 1. A call result scaled by four supplies the initial selected byte write.

Each loop pass:

- Executes indirect-call chains using the current scaled result and a selector-derived argument.
- Rereads the selector byte at address 1.
- Writes a shifted saved-value byte at selector plus 17.
- Executes further calls and obtains the next scaled result.

The first loop write uses the saved unsigned value logically shifted right by 22, truncated to eight bits. At that pass’s end the saved value becomes zero. Every subsequent loop write therefore supplies zero, while still rereading the selector and performing the calls. No termination condition is represented.

## Side effects

Direct effects include ordered byte, halfword, word, and shared-location writes. Destinations depend on explicit inputs, implicit state, repeated shared reads, call results, additional register outputs, and loaded memory.

No non-aliasing guarantee is established. Writes may overlap shared storage, future read sources, other destinations, or memory relevant to indirect execution.

Displayed ordering does not establish atomicity, bus transactions, volatile semantics, memory barriers, synchronization, or reentrancy.

No allocation, release, or ownership transfer is explicitly identified. Dependencies may retain pointers, mutate globals, allocate, release memory, or perform external operations; none of these possibilities is excluded.

There is no visible error result, rollback, cleanup path, or fault handler. A failure may prevent later effects without undoing earlier ones.

## Dependencies

Only F-4e018ac8b8ef has a supplied opaque function ID. Indirect dependencies have no established opaque IDs or resolved identities; no additional identities are invented here.

Their unresolved contracts include target resolution, argument conventions, result pairing, additional register outputs, return behavior, shared-state mutation, and resource lifetime.

Similar target-construction expressions do not establish identical dependencies. No dependency is assumed to preserve globals or retain the validity of referenced memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening order.** With valid accesses and \(D=0xA55A\), the first two halfword writes carry \(0xA55A\) at \(2P\), then \(H\) at \(P\), before the eight pairs.

2. **Three address-source reads.** If the three ordered reads yield 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. One captured snapshot would not reproduce these dependencies.

3. **Separate selector/base captures.** If its second read yields 100 and its third yields 200, the low-\(W\) byte targets 117, the shifted-\(W\) byte targets 217, and the subsequent word read targets 12,800.

4. **Captured versus fresh word-state value.** If \(W=0x004000AB\), the two shared-base byte writes carry \(0xAB\) and 1. If the later fresh word-state read yields 1, the retained word-store destination is \(2^{25}+20\), independently of \(W\).

5. **Fixed-word freshness.** If the three fixed-address reads produce different words, each respective argument or store uses its own read. If \(K=4\), the later computed read targets address 72, not 68.

6. **Selector reread and truncation.** A word \(0x123456AB\) supplies byte \(0xAB\). If calls change a reread selector from 3 to 9, selected destinations may change from 20 to 26.

7. **Terminal loop.** A saved scaled value \(0x00400000\) produces first-loop byte 1. Subsequent loop writes carry zero, with fresh selector reads. Continued completion does not produce a normal return.

8. **Aliasing or inaccessible memory.** Coincident destinations retain their established write order. A prohibited low-address access provides no promised recovery; earlier effects may already have occurred.

## Uncertainties

The following remain **documented_only**:

- Application purpose and external protocol.
- Complete calling convention and indirect dependency identities.
- Memory mappings, permissions, alignment, and fault delivery.
- Exact widths of overlapping shared symbols where not independently established.
- Signed-overflow and signed-shift interpretation.
- Endianness, concurrency, read-sensitive storage, and reentrancy.
- Whether execution reaches the terminal loop in the intended environment.

Initialization-like intent and status-like meanings for byte values are inferences only. Neither repeated zero assignments nor earlier captures establish a stable global state.

## Evidence

The contract rests solely on static inspection of the supplied representation: explicit access widths, arithmetic dependencies, ordered shared reads, indirect-call boundaries, repeated assignments, selector rereads, and the unconditional terminal loop.

Reports of removed unreachable regions and overlapping global storage limit completeness and storage-typing conclusions. They do not establish additional behavior.

No implementation inspection beyond the supplied material, dependency inspection, or runtime tests have been performed. Acceptance examples express conditional obligations, not observed executions.
