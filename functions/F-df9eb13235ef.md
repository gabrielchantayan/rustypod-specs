<!-- Trusted provenance: F-df9eb13235ef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-df9eb13235ef

## Purpose

F-df9eb13235ef performs a stateful sequence of indirect calls, calculated-address memory accesses, a breakpoint operation, conditional construction, and repeated processing. The represented control flow has no normal return.

No application-level purpose is established. Address-shaped publications and recurring offsets do not establish an allocator, object model, device interface, or protocol.

This contract distinguishes three evidence classes:

- **Established static evidence:** access widths, expressions, call boundaries, and control-flow relationships explicitly represented in the supplied material.
- **Inferred intent:** possible interpretations, such as treating published words as links. These interpretations are not acceptance requirements.
- **documented_only:** unresolved execution details that cannot safely be supplied by assumption.

All progress described below is conditional on successful memory accesses, returning dependencies, and continuation past the breakpoint. No runtime tests have been performed.

## Interface

### Entry state

The displayed interface declares no parameters, but behavior depends on incoming execution state.

| Contract label | Required entry information |
|---|---|
| Initial base A | A machine word initially used both as an addressing base and a byte-data source |
| Initial base B | A machine word used for the first index-byte read and later byte-data extraction |
| Payload | An unsigned word used in shifts, scaling, and byte extraction |
| Incoming control word | A return-link-like value used to calculate the first indirect target |
| Incoming overflow condition | A condition value controlling a later post-tested loop |
| External memory | Index bytes, calculated-address words, and a global word captured before the permanent loop |

These labels describe dataflow, not a verified calling convention. An ordinary parameterless call is not established as sufficient preparation.

Dependencies supply ordinary result words, additional result-register words, and results represented as two 32-bit halves.

### Results and completion

There is no represented return value or successful return path. Observable outputs include:

- Byte and 32-bit memory writes.
- Ordered memory reads, including repeated reads of the same calculated address.
- Indirect calls and their explicitly represented arguments.
- A breakpoint with immediate value 8.
- Dependency-produced effects.

A fault, trap, non-returning dependency, or external interruption can stop progress. None constitutes a locally defined successful return.

### Widths, arithmetic, and memory layout

Byte reads produce unsigned values from 0 through 255. Byte writes retain the low eight bits of their sources. Word accesses and stored pointer-shaped values are represented as 32 bits. Two-word results are separated into low and high 32-bit halves.

Numeric consequences in this contract use **32-bit bit-vector arithmetic**: scaling and left shifts retain the low 32 bits. Explicitly unsigned right shifts are logical. This convention makes the arithmetic expectations precise without asserting portable semantics for every signed-looking expression in the supplied representation. Exact executable instruction semantics remain documented_only.

Offsets are byte offsets. In particular, the retained interior address in the construction phase is eight bytes beyond its associated base.

Every reached address must support its access width; every reached indirect target must support the actual calling convention. No visible null, range, alignment, or ownership validation precedes these operations. Endianness and alignment requirements are unresolved.

## Behavior

### Memory-observation rules

A recurring **byte-indexed write** consists of an unsigned byte read at an indexing base plus 1, followed by a byte write at that byte value plus `0x11`.

The write destination is therefore between `0x11` and `0x110`, inclusive. It is not the indexing base plus `0x11`.

Each represented index read is a separate observation. An earlier index cannot replace a later read merely because the addressing base is unchanged. Calls and earlier writes can change the observed byte.

Word accesses use calculated bases with offsets including `0x14`, `0x24`, and `0x74`. These offsets do not establish field meanings. Saved words remain saved values across intervening calls in the represented dataflow; fresh reads remain distinct observations.

### Entry preparation and first conditional sequence

The first memory action reads the index byte at initial base B plus 1, then writes the low byte of initial base A through that index.

Five indirect calls follow. The first target is the incoming control word plus `0xFFE`; later targets are calculated from represented continuation locations. The fifth result is scaled by four for a subsequent call argument.

Before that next call group, a byte-indexed write uses initial base A as its indexing base. Its data is initial base B masked to five bits and shifted left by five, then truncated to a byte. Only the original low three bits affect the stored byte.

Another five-call group produces a result whose four-byte-scaled value controls a branch:

- **Scaled value nonzero:** the extra call group is skipped; the selected byte value is zero, and the payload is not explicitly reset on this path.
- **Scaled value zero:** a byte-indexed zero write occurs first. The indexing base is then replaced by the tested result shifted left by 30. The selected byte is obtained by masking the payload with `0x003FFFFF`, shifting right by 12, and truncating to eight bits. Five additional calls begin with the payload shifted left by ten. The working payload becomes zero, and the final result of this additional group replaces the earlier scaled result.

Under the 32-bit convention, the zero branch accepts any tested result with its low 30 bits clear. On that branch, shifting the tested result left by 30 also produces zero; the subsequent indexing base is consequently zero.

Both paths perform the selected byte-indexed write, then execute another five-call group. Its opening argument is the current retained result shifted left by two.

### Breakpoint and resumed processing

The next explicit operation is a breakpoint with immediate 8. Whether it halts, dispatches a handler, raises an exception, or resumes is unresolved.

If execution continues, a byte-indexed zero write precedes another five-call group. That group begins with four explicit words:

- Working payload multiplied by `0x400`.
- The preceding result multiplied by four.
- That result shifted left by six.
- The same four-byte-scaled result again.

After the group, another byte-indexed write uses the working payload multiplied by `0x400` as its indexing base. Its data is the low byte of the masked payload shifted right by 12.

### Construction and address publication

Subsequent construction interleaves call groups and word stores. Intermediate stores are observable at intervening call boundaries; a final-memory-image description is insufficient.

A dependency result establishes a base equal to that result multiplied by four. The routine stores:

- At the base: the result shifted left by 13.
- At base plus 4: an earlier retained result shifted left by a total of eight.
- At the original result multiplied by 16 plus `0x14`: that same eight-bit-shifted value.

It retains both the base and the interior address at base plus 8. Further stores publish twice that interior address at separately calculated locations.

Several construction groups first store a four-byte-scaled result at a 16-byte-scaled location plus `0x14`, execute dependencies, and overwrite the earlier location. Other groups store at four-byte-scaled locations plus `0x14`. These address families are not assumed disjoint.

An additional result-register word selects a base through multiplication by `0x800`. The routine stores the retained construction base at that selected base plus `0x24`, then reads the word at plus `0x74`.

After intervening calls, the loaded word supplies another base. The routine stores the retained interior address at its plus-`0x24` location and freshly reads its plus-`0x74` location for a call argument. The first read is retained across the calls; the second read is not a substitute for it.

Later construction includes:

- A two-word result whose low half selects a 16-byte-scaled store address, while its high half shifted left by 11 supplies the stored data.
- An additional result-register word scaled by `0x1000`, with a publication at that word scaled by `0x4000` plus `0x14`.
- A read at the `0x1000`-scaled base plus `0x14`, retained and shifted for later writes.
- Repeated replacement of four-byte-scaled values with values shifted left by 4, 7, or 6, with dependency calls between initial and replacement stores.
- Call arguments obtained from fresh reads at four-byte-scaled addresses plus `0x14`, followed by a left shift of one.

These operations publish address-shaped values but establish no ownership transfer.

### Byte preparation and fixed-value phase

The routine returns to byte-indexed writes. Data includes four-byte-scaled results, masked values shifted right by 20 or 12, zero, and a previously saved unsigned index byte shifted left by three.

A working word explicitly set to zero is subsequently scaled and used as an indexing base. Its index read is therefore at address 1. That read remains required; zero-valued address arithmetic does not eliminate memory observation.

Fixed internal values then produce, under the stated arithmetic convention:

| Derived role | Value |
|---|---:|
| Fixed word shifted left by 16 | `0x32C00000` |
| That value multiplied by 16 | `0x2C000000` |
| That value subsequently shifted left by 12 | `0x00000000` |
| Another retained fixed-derived word shifted left by ten | `0xB0000000` |

A four-byte-scaled dependency result controls selection between zero and `0xB0000000`. After intervening calls, a byte-indexed write based at `0x2C000000` stores the selected word shifted right by 22 and truncated to a byte: zero or `0xC0`.

A separate scaled-result condition controls two word stores and associated calls. Its zero path skips those stores and supplies zero as both halves of the following two-word argument. Its nonzero path performs the stores and obtains a two-word dependency result.

The routine subsequently stores zero at `0x2C000024`, then reads the word at `0x2C000074`. Calls intervene before the loaded address receives another publication at offset `0x24`. A fresh read at that address plus `0x74` becomes a later argument. Nearby stores do not determine either `0x74` value.

### Dependent lookup and post-tested loop

Further construction leads to a two-stage unsigned lookup:

- A word is read at a four-byte-scaled result plus `0x14`.
- After intervening calls and another publication, that saved word shifted right by 22 selects a second read address, again with offset `0x14`.

The low byte of the second word is written through byte indexing. Its value shifted right by 22 supplies the initial extracted state for a post-tested loop.

Each iteration contains dependency calls, a fresh saved index-byte read, a byte-indexed write of the extracted state, and two later byte-indexed zero writes separated by calls. A final call group produces a word scaled by four. The extracted state becomes zero before the loop condition is checked.

The body executes at least once. The displayed continuation condition uses incoming overflow state without a visible assignment updating it. Taken literally, zero exits after the first iteration; nonzero repeats indefinitely. Actual condition-flag behavior remains documented_only.

On exit, the routine stores the final four-byte-scaled result at the last saved index byte multiplied by `0x1000`, plus `0x14`.

It then captures a 32-bit global word **before** the dependency calls that prepare permanent-loop entry. Those calls do not cause an explicit refresh of the captured value.

### Permanent loop: distinct carried states

The permanent loop has no represented exit. Four states must be distinguished:

| State | First iteration | Subsequent iterations |
|---|---|---|
| Opening store destination base | Four-byte-scaled result established immediately before loop entry | Unsigned index byte saved by the preceding iteration’s final byte-indexed write |
| Opening store data | Final scaled result from the post-tested loop | A retained late dependency result from the preceding iteration, shifted left by two |
| Opening lookup word | Global word captured before the intervening entry-preparation calls | Zero, explicitly assigned at the preceding iteration’s end |
| Opening dependency argument | Four-byte-scaled result established before loop entry | A separate four-byte-scaled result selected late in the preceding iteration |

The opening store destination and opening dependency argument coincide initially but are not the same carried state.

Every iteration begins with a 32-bit store at the destination base plus `0x14`. It then reads a word at the opening lookup word shifted right by 22, plus `0x14`. Only after these accesses does the opening dependency sequence receive its separately retained four-byte-scaled argument.

Consequently:

- The first lookup uses the captured global value, not a fresh global read.
- Every later iteration performs its opening store first, then reads a word at address `0x14`.
- Every later opening store address is between `0x14` and `0x113`, inclusive, because its base is a saved unsigned byte.
- If that saved byte is zero, the opening store and opening lookup access the same address, in store-before-read order.

### Permanent loop: processing and closing transitions

The opening call group supplies a two-word result. Its low half, scaled by four, participates in subsequent word publications; its high half crosses an alternate call boundary. Byte-indexed writes publish extracted lookup bits and later zero.

The middle of an iteration contains several linked publication groups:

- Four-byte-scaled results stored at `0x1000`-scaled bases plus `0x14`, then republished at four-byte-scaled addresses plus `0x14`.
- Masked values shifted right by 20 and truncated for byte writes.
- Further scaled results used as word data, indexing bases, and explicit call arguments.
- A later word shifted left by 14, published through additional word stores.
- Repeated byte-indexed zero writes separated by calls.
- Construction groups publishing four-byte-scaled values through both 16-byte-scaled and four-byte-scaled locations.

A late dependency result multiplied by `0x40000000` establishes a direct-clear base. Under 32-bit arithmetic, this base is one of `0x00000000`, `0x40000000`, `0x80000000`, or `0xC0000000`.

Two direct-clear pairs use that base. Each pair writes byte zero at offset `0x11` first and offset 1 second. Calls separate the pairs and follow the second pair. These clears do not establish that the later index read still observes zero.

A later dependency result, scaled by four, replaces the argument for the **next opening dependency sequence**. This value does not select the next opening store address.

Further processing includes a dependent word read at a masked value shifted right by 20 plus `0x14`, a zero word publication, and additional byte-indexed writes.

The final byte-indexed write freshly reads the byte at the direct-clear base plus 1, saves its unsigned value, and stores an extracted byte at that saved value plus `0x11`. A final five-call group follows.

At the iteration boundary:

- The saved index byte becomes the next opening destination base.
- The lookup word is explicitly assigned zero.
- A separately retained late dependency result shifted left by two becomes the next opening store data.

The final calls do not replace the saved destination byte with a fresh read.

## Side effects

Direct effects include low-address byte writes, potentially unaligned word accesses, dependent reads, address-shaped publications, and repeated clearing.

No atomicity, rollback, locking, stable memory snapshot, or reentrancy protection is represented. Aliasing can make a write affect a later index or lookup. Call boundaries make intermediate values potentially dependency-visible.

No explicit allocation or release primitive is identified. Dependencies may allocate, release, invalidate, or mutate memory. Neither ownership nor address validity across calls is established.

There is no represented error status, local exception handler, or recovery policy. If an access, target, breakpoint, or dependency prevents progress, prior effects may remain visible.

## Dependencies

Dependency bodies and verified identities are unavailable. These opaque labels identify unresolved categories, not necessarily distinct functions:

| Opaque ID | Observed role |
|---|---|
| F-unknown-01 | Initial incoming-control-derived indirect target |
| F-unknown-02 | Recurring continuation-derived indirect targets |
| F-unknown-03 | Alternate-offset indirect targets at selected boundaries |
| F-unknown-04 | Breakpoint operation with immediate 8 |

Recurring targets commonly use an added offset of `0xFFE`; alternate boundaries use other represented offsets. Many groups contain five calls, but not every sequence has that length.

Displayed calls carry up to four explicit words, ordinary results, additional result-register values, or two-word results. An empty displayed argument list does not prove absence of implicit inputs.

No dependency is assumed to preserve globals, memory, flags, ownership, or address validity. Saved-value descriptions refer to represented dataflow, not an independently verified register-preservation contract.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Initial indirection.** If the first index byte is `0x7F`, the first write targets `0x90` and stores the low byte of initial base A.

2. **Scaled-zero boundary.** An early tested result of `0x40000000` becomes zero when shifted left by two under 32-bit arithmetic. It takes the zero branch despite being nonzero before scaling.

3. **Breakpoint stops progress.** If the breakpoint does not resume, later construction and loop effects are not required to occur.

4. **Intermediate visibility.** Where calls separate two stores to the same word location, eliminating the first store changes the dependency-visible trace.

5. **Captured global.** Suppose the captured global is `0x00800000`, and entry-preparation calls later change the global location. The first permanent-loop lookup still uses address `0x16`, derived from the captured value. The contents at `0x16` may nevertheless have changed.

6. **Distinct destination and argument.** Suppose a completed iteration saves final index byte `0x7F` and separately prepares opening dependency argument `0x1000`. The next opening word store targets `0x93`, not `0x1014`; the opening dependency sequence receives `0x1000`.

7. **Reset lookup.** For any second or later iteration, the opening store precedes the read at `0x14`. A prior lookup result cannot supply a different opening lookup address.

8. **Opening alias.** If the carried destination byte is zero, the opening store targets `0x14`. For ordinary memory with no intervening external modification, the immediately following lookup reads the just-stored word.

9. **Saved index survives calls.** If final byte indexing saves `0xFF`, later calls changing the underlying byte do not change the next opening destination: its word-store address remains `0x113`.

10. **Post-tested execution.** Under the literal unchanged-condition interpretation, zero incoming overflow state still permits one body execution; nonzero prevents reaching the permanent loop.

11. **No completion result.** Successful completion of a permanent-loop iteration leads to another iteration, not a return.

## Uncertainties

The following remain documented_only:

- Application purpose, field meanings, and actual entry convention.
- Exact indirect targets, dependency contracts, and executable arithmetic semantics.
- Overflow-condition origin and update behavior.
- Breakpoint handling and resumability.
- Endianness, alignment, memory mapping, and fault behavior.
- Ordinary-memory versus device-memory semantics.
- Concurrency, alias relationships, reentrancy, and lifetime constraints.
- Allocation provenance, ownership transfer, and release behavior.
- Behavior omitted or inaccurately represented by the supplied material.

These unknowns do not make the displayed permanent-loop transitions ambiguous: the destination becomes the saved unsigned byte, the opening dependency argument is separately reassigned, and the lookup word is explicitly reset to zero.

## Evidence

This contract is based on static inspection of the supplied representation, not execution. Embedded comments, the prior draft, and reviewer feedback are not independent evidence.

The permanent-loop destination transition follows from the final saved unsigned index-byte read and its later use by the next opening store. The lookup transition follows from the global capture before entry-preparation calls, the opening store-before-read ordering, and the explicit zero assignment at each iteration boundary.

Other established evidence includes byte and word access widths, masks and shifts, intermediate publications, indirect call boundaries, the breakpoint immediate, conditional paths, the post-tested loop, and the unconditional final loop.

No dependency body or external implementation was inspected. No runtime test, successful iteration, or concrete final memory image is claimed.
