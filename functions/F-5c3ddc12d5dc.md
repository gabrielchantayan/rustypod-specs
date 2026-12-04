<!-- Trusted provenance: F-5c3ddc12d5dc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5c3ddc12d5dc

## Purpose

F-5c3ddc12d5dc performs a long, ordered sequence of indirect calls and computed-address memory operations, ending in an unconditional loop.

An application-level purpose is not established. Repeated clearing and state writes suggest initialization or low-level state programming, but that is **inferred intent**, not a reset, buffer-fill, graphics, or memory-management guarantee.

This contract distinguishes:

- **Established static evidence:** represented calls, access widths, data dependencies, and ordering.
- **Conditional consequences:** behavior requiring execution to reach a region, valid accesses, returning dependencies, and stated arithmetic assumptions.
- **documented_only unknowns:** unresolved executable fidelity, dependency behavior, memory semantics, and interface requirements.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Established uses |
|---|---|---|
| First | 32-bit integer | Shifted left by 12 bits; the resulting value supplies both arguments of the first call. |
| Second | 32-bit integer | Doubled numerically to select the first byte-store address. |
| Third | Pointer to 16-bit storage, also converted to a 32-bit integer | Retained across calls, shifted for arguments, and multiplied numerically for halfword-store destinations. |
| Fourth | Opaque 16-bit pattern | Supplies repeated halfword stores in an intermediate region. |

No application-level units, input ranges, array extent, or length parameter are established. The third input is not established to designate an ordinary contiguous buffer.

### Implicit inputs

Execution also depends on:

- An incoming 8-bit machine-state value used by early stores.
- Incoming return-link state used to construct the first call target.
- External word-like and address-like state.
- Memory at absolute address 0x44 and numerous computed addresses.
- Call results represented as 32-bit values or 64-bit pairs.
- Additional post-call machine-state outputs without a resolved ordinary return-value contract.

Four explicit arguments therefore do not describe all invocation requirements.

### Output, completion, and preconditions

No explicit return value is represented. The final region has no normal exit. If reached, and if every subsequent call and access completes, it runs indefinitely.

Earlier non-returning calls, inaccessible memory, invalid call targets, or unresolved execution behavior may prevent reaching that loop. No error result or recovery interface is represented.

Every reached read, write, and indirect call requires a valid destination with the appropriate permissions and access width. Alignment requirements, byte order, actual pointer width, and low-address accessibility are documented_only. A non-null third input does not establish safety because many destinations are transformed numeric addresses rather than offsets into that input’s storage.

## Behavior

### Widths, addressing, and observation model

Visible accesses use 8-bit bytes, 16-bit halfwords, and 32-bit words. Paired 64-bit results are separated into low and high 32-bit portions. Narrow stores retain the corresponding low-order bits.

Unsigned right shifts perform zero-filling extraction. Several left shifts and products involve represented signed integers. Their overflow semantics are unresolved. Arithmetic examples below assume ordinary 32-bit machine bit-pattern arithmetic, including truncation to 32 bits where applicable; they do not assert defined language-level signed overflow.

Multiplying an address numerically by two is not advancing to the next halfword. Similarly, multiplying a retained address by 64 or 128 does not imply an array layout.

Ordering described here is the order of represented operations. It is not a memory-model visibility, atomicity, or persistence guarantee. Unknown dependencies and aliasing may affect later observations.

For discussion, **word-state** denotes one external 32-bit state location repeatedly cleared and later read. **address-state** denotes a separate external address-like selector. These are descriptive roles, not claims about application meaning, independent storage, or complete layout.

### Entry and early calls

The first represented side effect is a byte write to twice the second input’s numeric value. The stored byte comes from incoming implicit machine state, not the fourth input.

The first call follows that write. Its target is derived from incoming return-link state plus 0xFFE; both represented arguments are the first input shifted left by 12.

A lengthy sequence of indirect calls follows. Repeated shapes include:

- Calls with no represented explicit arguments.
- Passing a preceding 32-bit result shifted left by two.
- Writing the incoming implicit byte at a result shifted left by three, then calling with two copies of that result shifted left by 14.
- Passing a result together with that result shifted left by two.

A later boundary instead writes the implicit byte at a result shifted left by 23, followed by a call with two zero arguments. Repeated call shapes do not establish interchangeable targets, purity, or dispensable calls.

### Mask-controlled additional calls

An unsigned 32-bit result controls an additional call region.

After obtaining that result, the operation reads an external word, then writes the incoming implicit byte to the result shifted left by three. The additional region is selected when the result’s low 30 bits are zero. Its upper two bits do not affect selection.

The selected region begins with a call receiving zero. After further calls, an argument uses the previously read external word shifted left by two. This is a retained observation, not a fresh read after those calls. Further result-scaled calls follow.

Both paths continue into the remaining operation. This branch is not an error, success, or completion path.

### Third-input and fourth-input halfword stores

Retained copies of the third input supply call arguments shifted left by one or six. A subsequent call-free store group performs:

- A halfword write of the fourth input at twice the retained third-input address.
- A halfword write at the retained address itself, storing its address shifted left by 15 and narrowed to 16 bits.
- Eight alternating pairs of halfword writes at 128 times and 64 times the retained address.

At the 128-times destination, the first four writes store the fourth input; the next four store zero. Every such write is followed by a write at the 64-times destination.

The first 64-times write stores the narrowed address shifted left by 15. The remaining seven store the narrowed address shifted left by seven.

These are repeated computed-address operations, not eight successive elements. Aliasing can make destinations coincide; access-sensitive storage can make repetition significant.

### External-address clearing and paired-result regions

An external integer-like address source has three represented evaluations before the next calls:

1. One value is retained for the later large-multiplier destinations.
2. Another supplies a destination at 32 times its value.
3. Another supplies the destination of the first clearing store, at 64 times its value.

The stores occur at the 64-times destination, then the previously formed 32-times destination, followed by two alternating pairs at 1,048,576 and 524,288 times the first retained value. All store zero as halfwords. The representation does not establish independently mutable read semantics or permit assuming all evaluations necessarily observe one immutable value.

A different external state location is then cleared repeatedly at call-separated boundaries. Those clears do not establish its value after dependencies execute.

A substantial middle region consumes paired results. High 32-bit portions shifted left by 16 form address-like values. Calls intervene before some uses. Halfword destinations include:

- Twice a derived address.
- The derived address itself.
- The derived address plus its low 24 bits shifted right by 14.
- 256 times a derived address.
- A call result added to that multiplied address.

Values include zero, narrowed shifted quantities, and retained values from preceding groups.

Under 32-bit bit-pattern arithmetic, a value formed by shifting left by 16 has zero low 16 bits. Narrowing that value, or further left shifts of it, to a halfword yields zero. This does not imply that every store in these regions is zero: other stores use call-result portions or differently extracted values.

Later, explicitly zero retained quantities generate halfword writes at address zero. Further groups write halfwords through ordinary call results and unresolved post-call address outputs, including repeated writes at an output address and twice that address. Zero-valued stores remain memory operations.

### Selector-directed bytes and word updates

A recurring access reads an unsigned byte at a computed address plus 1, then writes a byte at the numeric address equal to that byte’s value plus 0x11. This selects addresses from 0x11 through 0x110.

That destination is distinct from a direct write at the original computed base plus 0x11. Both forms occur.

Calls frequently separate a selector-directed write from another selector read and write. A later read may select a different destination; a later zero write need not clear the earlier destination. Not every adjacent-looking pair uses the same selector-source expression.

The later body also includes:

- Word writes at scaled bases plus 0x14.
- Word reads whose values become later bases, arguments, or narrowed bytes.
- A byte write at a computed base plus 0x1C.
- Direct paired byte writes at offsets 0x11 and 1.
- Word reads at a derived base and base plus four.
- Arguments designating a derived base plus twelve.

No complete structure layout follows from these offsets.

### Distinct word-state observations

The word-state accesses must remain separate:

1. **Initial assignment.** After an explicitly zero retained value is used in halfword stores, word-state is assigned a shifted expression that is also zero.
2. **First cached read.** Much later, after direct byte-store groups and a word write derived from a paired result, word-state is read and cached before further calls. After those calls, a word is written at four times a newly obtained result plus 0x14. Its value is the **cached observation shifted left by five**. It is not a fresh word-state read and is not established to be zero.
3. **Second clear.** Following more selector-directed operations and calls, word-state is explicitly assigned zero again.
4. **Second cached read.** Calls follow that clear. A zero word is then written at a call-result-derived destination, and word-state is read again, before another call sequence. This second observation supplies a later byte store and shifted arguments. Its low byte is written using a fresh address-state observation; later, its value shifted right by 22 supplies another byte write. The earlier clear does not determine this read.
5. **Later fresh read for a destination.** After the address-state-dependent word read described below, and after a word store of that read value, word-state is read afresh and multiplied by 33,554,432. This destination base is formed **before** further calls. After those calls, the retained word value is stored at that base plus 0x14. No second word-state read at store time is represented.

Neither earlier cached values nor explicit clears determine the later observations. Unknown calls and aliasing may change the underlying state.

### Distinct address-state observations

The address-state reads likewise have different roles:

- An earlier read supplies the destination of a zero byte write at the observed address plus 0x11. Its retained value also participates in subsequent calls and a later computed selector-byte read.
- After the second word-state clear and subsequent word-state read, a **new address-state read** supplies the destination for writing the low byte of the second cached word-state observation. There is no guarantee that it matches the earlier read.
- After intervening calls, address-state is read **again**. At this newly observed address plus 0x11, the operation writes the cached word-state observation shifted right by 22 and narrowed to a byte.
- That last address-state observation is retained across further calls. It is multiplied by 64 to select a 32-bit word read. This uses the retained observation, not a fresh address-state read.

The word obtained at 64 times the retained address-state value is written at four times itself plus 0x14. The subsequent fresh word-state read constructs another destination for storing this same retained word after calls.

Address-state’s exact storage width and interpretation remain documented_only; these uses treat its observed value as an address-like integer.

### Absolute 0x44 reads versus a derived-address read

Four word-read events must not be merged:

| Event | Read location and ordering | Use |
|---|---|---|
| First | Absolute 0x44, after a direct byte write of 8 at a retained base plus 0x11 | Supplies an argument to the following call, alongside a retained word shifted left by ten. |
| Second | Absolute 0x44 again, after intervening calls and a direct byte write of 5 at that same retained base plus 0x11 | Supplies an argument to a different call. |
| Third | Absolute 0x44 much later, after additional state and selector operations | Supplies a word store at eight times a newly obtained unsigned result plus 0x14. |
| Fourth | A retained derived value plus 0x44, after further calls | Supplies a word store at four times another call result plus 0x14. |

The fourth read’s derived value is the third event’s unsigned result masked to its low 30 bits and shifted right by 20. It ranges from 0 through 1,023. Thus the fourth read is absolute 0x44 only when that derived value is zero. Its source address otherwise differs, and the read occurs later regardless.

The first two absolute reads are separated by calls and need not agree. The third is also independent. No caching or preservation guarantee equates any of these observations.

### Shifted state and terminal loop

Near the end, an unsigned 32-bit result is shifted right by 18 and assigned to another external state location. The assigned value lies in 0–16,383. That retained value shifted right by 19 is necessarily zero and supplies a later argument.

A second result is independently shifted right by 18. Its further right shift by 19 is also zero. Additional word stores use retained selector values, zero, and scaled results; one destination depends on unresolved post-call machine state.

Before the final loop, a retained index is zero. A selector byte is read at 32 times that index plus 1—therefore address 1—and a byte derived from a call result shifted left by two is written at the selector value plus 0x11.

Each loop iteration contains an ordered call sequence, a fresh read of the selector at address 1, a selector-directed byte write, and additional calls producing the next shifted argument.

The first iteration’s recurring byte write uses the pre-loop retained value shifted right by 22 and narrowed to eight bits. At iteration end, that retained value is set to zero. Every subsequent complete iteration therefore writes zero at that position. Fresh selector reads can still change the destination.

No cleanup or normal return follows.

## Side effects

The visible operation performs ordered indirect calls, memory reads, byte/halfword/word writes, and external-state assignments.

No explicit rollback, bounds validation, null validation, recoverable error reporting, or transactional protocol is represented. Ordered writes do **not** establish that their values persist or become externally visible: subsequent writes, aliasing, or unknown dependencies may overwrite them.

No allocation or release primitive is identified in the visible body. Ownership transfer, retention, modification, and release by dependencies remain unknown. The third input cannot be promised either transferred or preserved.

Thread safety, reentrancy, interrupt safety, synchronization, atomicity, and preservation of unrelated state are documented_only.

## Dependencies

F-5c3ddc12d5dc is the only supplied opaque function ID. No opaque identities are supplied for its indirect dependencies; they remain unresolved rather than receiving invented function IDs.

Represented interactions include zero through four explicit arguments, 32-bit results, paired 64-bit results, and additional post-call machine-state outputs.

For every unresolved dependency, target identity, complete calling convention, implicit arguments, state mutation, memory ownership, allocation, release, failure, traps, and non-return behavior remain documented_only. No guarantee relies on dependencies preserving globals, selector bytes, or pointed-to memory.

## Acceptance examples

These are conditional static criteria, not executed tests. All require reaching the relevant region and valid calls and accesses.

1. **Entry ordering.** The incoming implicit byte is written at twice the second input before the first call. Substituting the fourth input as this byte would violate the represented behavior.

2. **Branch boundary.** Results 0, 0x40000000, 0x80000000, and 0xC0000000 select the additional region; result 1 does not. The external-word read and preceding byte store occur on either path.

3. **Repeated halfwords.** The 128-times third-input destination receives four writes of the fourth input followed by four zero writes, each interleaved with the specified 64-times write. Under bit-pattern arithmetic, the halfword of an address shifted left by 15 is zero for an even address and 0x8000 for an odd address; this does not validate odd halfword alignment.

4. **Cached first word-state value.** If its first cached read observes 3, the later word store uses 96 under the stated arithmetic model, even if calls subsequently change word-state to 4.

5. **Clear does not determine a later read.** If calls after the second clear make the second cached read observe 0x00400007, its low-byte write uses 7 and its later right-shift-by-22 byte write uses 1, not necessarily zero.

6. **Independent address-state reads.** If the two later address-state reads observe 0x100 and 0x200, their byte destinations are 0x111 and 0x211. The retained second observation selects the later word read at 0x8000, even if calls subsequently change address-state.

7. **Fresh destination-state observation.** If the later fresh word-state read observes 2, the retained destination base is 0x04000000 and the subsequent word destination is 0x04000014. Changing word-state during intervening calls does not itself recompute that destination.

8. **Distinct word sources.** The three absolute 0x44 reads may observe different values. If the retained masked-and-shifted value for the fourth read is 3, its source is address 0x47, not 0x44, subject to that word access being supported.

9. **Selector mutation.** Re-reading a selector as 7 after previously observing 3 changes a selector-directed destination from 0x14 to 0x18. No same-destination clear is guaranteed.

10. **Bounded shift and loop.** An unsigned result of 0xFFFFFFFF becomes 16,383 after shifting right by 18; another right shift by 19 yields zero. If the terminal loop continues, recurring writes after its first complete iteration store zero, with destinations determined by fresh selector reads.

11. **Invalid access.** An inaccessible reached destination has no specified recoverable error result or rollback outcome.

## Uncertainties

The following remain **documented_only**:

- Fidelity of represented function boundaries, control flow, and implicit machine state.
- Actual pointer width, alignment, byte order, and overflow behavior.
- Accessibility and access-sensitive semantics of low and computed addresses.
- External-state layouts, aliasing, and widths not explicit in the representation.
- Indirect dependency identities, complete interfaces, side effects, and ownership behavior.
- Valid input ranges and whether any invocation reaches the terminal loop.
- Persistence, synchronization, or external visibility of individual writes.

Initialization-like intent remains an inference. External labels and clearing patterns do not establish an application-level reset contract.

## Evidence

This contract derives solely from the supplied static representation for F-5c3ddc12d5dc. The prior draft and reviewer feedback are not independent behavioral evidence.

Direct evidence includes access widths, argument positions, the low-30-bit condition, repeated computed-address stores, distinct external-state read sites, cached-value uses across calls, three absolute 0x44 reads, the later derived-address read, and the unconditional terminal loop.

Reported removal of unreachable regions and overlapping external symbols limits confidence in completeness and recovered layout; it establishes no additional behavior.

No executable inspection, dependency inspection, runtime tracing, smoke execution, or runtime tests have been performed. Acceptance examples describe conditional consequences, not observed executions.
