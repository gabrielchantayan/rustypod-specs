<!-- Trusted provenance: F-31b616cdffc6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-31b616cdffc6

## Purpose

F-31b616cdffc6 performs an ordered, externally stateful prefix of indirect calls and memory accesses, then enters an unconditional infinite loop. Its directly represented outputs are 8-, 16-, and 32-bit memory writes. There is no represented normal return.

**Established static evidence:** addresses depend on explicit arguments, additional incoming machine state, independent global reads, and opaque dependency results. Repeated writes and reads separated by calls are significant parts of the behavior.

**Inferred intent:** some sequences resemble initialization or device control. No particular device, protocol, object model, or successful initialization outcome is established.

**Unknown:** whether all represented accesses and call targets are executable in the intended environment. In particular, the body includes literal low-address accesses and twelve consecutive halfword stores to address zero.

## Interface

### Explicit inputs

| Input | Represented width or form | Established use |
|---|---|---|
| First argument | 32-bit opaque quantity | No explicit use is visible. |
| Second argument | 32-bit opaque quantity | No explicit use is visible. |
| Third argument | Address represented as pointing to a signed 16-bit quantity | Used numerically to derive addresses; also receives a direct 16-bit write. |
| Fourth argument | 16-bit quantity | Supplies early halfword writes. |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern. These are specification notation, not additional inputs.

The original halfword at P is not visibly read before being overwritten. Address derivation multiplies P itself; it is not ordinary indexing relative to P.

### Additional entry state

Execution also consumes:

- An incoming control-location value used to form the first indirect-call target.
- An incoming word-sized value shifted left by four for an early call argument.
- An incoming signed 16-bit value shifted left by five for early halfword stores.

Their provenance and calling convention are **documented_only**. The four explicit arguments do not form a sufficient standalone execution contract.

### Outputs and preconditions

There is no explicit return value and no represented path to normal completion. Observable output comprises direct memory activity, dependency invocation, and dependency effects.

Reaching the terminal loop requires executable, compatible indirect targets; permitted memory accesses; suitable incoming machine state; and dependencies that return when continuation is needed. The routine visibly enforces no null, bounds, alignment, accessibility, or target-compatibility checks.

Faults, external interruption, and nonreturning dependencies are not normal completion results.

## Behavior

### Widths, arithmetic, and storage notation

The representation predominantly uses 32-bit words and numeric addresses, with 16-bit and 8-bit accesses. Some dependency results occupy 64-bit containers whose lower and upper 32-bit portions are consumed independently.

Narrowing retains the low 16 or 8 bits. Explicit unsigned right shifts are logical. Masks 0x00FFFFFF and 0x3FFFFFFF retain the low 24 and 30 bits respectively.

Signed left shifts and overflowing signed arithmetic do not establish portable arithmetic semantics. Consequences relying on 32-bit wraparound are conditional on that machine interpretation. Byte order, alignment behavior, volatility, and access atomicity remain unresolved.

The following neutral global labels identify storage roles, not application semantics:

| Label | Role |
|---|---|
| **G-seed** | Supplies three separate early address-seed reads. |
| **G-reset** | Receives repeated explicit zero assignments. |
| **G-state** | Is cleared, independently read, and used for later values and addresses. |
| **G-base** | Supplies independently read numeric address bases. |
| **G-result** | Receives a logically shifted unsigned dependency result. |

These labels do not establish disjoint storage. Original symbol extents and overlap remain unresolved. Word-valued calculations below are represented as 32-bit operations; that does not resolve every global declaration’s storage width.

### Entry calls and input-derived writes

Four indirect calls precede the first direct store. Their arguments include doubled P and the additional incoming word shifted left by four. No direct store is represented before those calls, but dependency effects are unknown.

The first direct halfword write places V at 2P. The next places the narrowed, shifted incoming signed halfword at P.

The following accesses alternate between 128P and 64P:

- Four writes of V at 128P.
- The first intervening write at 64P uses the shifted incoming halfword.
- The next three intervening writes at 64P use the low halfword of P shifted left by seven.
- Four further zero writes at 128P, each followed by that same P-derived halfword at 64P.

These are distinct accesses even when values or destinations coincide.

### Independently read global seeds

The next clearing sequence does **not** establish one shared snapshot of G-seed.

Its read order is:

1. A word read retained for the later large-multiplier stores.
2. A separate read used to capture the address 32 times that read’s value.
3. A separate read used for the first destination, 64 times that read’s value.

After these reads, six halfword zero stores occur in this order:

| Store | Destination basis |
|---|---|
| First | 64 times the third read |
| Second | The previously captured address, 32 times the second read |
| Third | 1,048,576 times the first, retained read |
| Fourth | 524,288 times the retained read |
| Fifth | Again 1,048,576 times the retained read |
| Sixth | Again 524,288 times the retained read |

There are no represented dependency calls between these three reads, but volatility and external mutation are unresolved. Equal values therefore cannot be guaranteed. Only if all three reads return the same value may all six addresses be described using one common seed.

The four large-multiplier stores use the retained word without rereading G-seed. Aliasing during those stores does not itself refresh that retained value.

G-reset is then assigned zero and is cleared again at several later boundaries. Those assignments do not establish reset semantics or preservation across calls.

### Opaque-call chains and shift-derived halfword accesses

The next substantial region interleaves indirect-call chains with halfword writes. Calls receive zero values, shifted earlier results, and separately consumed halves of wide result containers. Results are not established to be pointers, pure values, or ownership-bearing objects.

Several groups derive an address seed by shifting an opaque word left by 16. Their halfword access relationships include:

- Twice the seed, sometimes accessed repeatedly.
- The seed plus its masked low-24-bit portion logically shifted right by 14.
- The seed itself.
- 256 times the seed.
- A returned numeric offset plus 256 times the seed.

Values include explicit zero, narrowed shifts of a seed, and a halfword retained from an earlier group. A retained halfword is not automatically recomputed from the current seed.

Under 32-bit wraparound, such a seed has a zero low halfword. Its low halfword, and the low halfwords after further left shifts by eight or ten, are zero. Multiplication by 256 leaves at most a top-byte address contribution. These arithmetic consequences do not make the accesses optional or establish valid destinations.

A subsequent tail derives another halfword-address base from the masked seed, writes a narrowed returned quantity through that base and through twice the previous seed, clears the previous seed location, and repeats selected writes. It then performs four additional halfword zero stores using large multiples of the previous seed’s upper halfword.

### Literal zero-address clearing and auxiliary results

After further calls, working quantities explicitly set to zero determine twelve consecutive halfword zero writes at numeric address zero. The intervening calls before this block do not visibly replace those represented quantities with results.

These are literal zero-address stores under the displayed dataflow, conditional on execution reaching them and dependencies returning. They are not unknown-address clears or no-ops.

Further calls then provide an ordinary represented return address and auxiliary machine-result addresses for additional halfword clearing. Both returned bases and twice those bases are written; some pairs repeat. The auxiliary-result convention remains **documented_only**.

### Byte selectors, word updates, and retained bases

A later region combines many call chains with selector-byte reads and byte writes. A common relationship is:

- Read an unsigned byte from a computed location.
- Use its value as a numeric selector.
- Write a byte at selector plus 0x11.

This reads a byte, not a full pointer. Its destination is between 0x11 and 0x110 inclusive. A zero selector still causes a write at 0x11.

Written values include zero, low bytes of shifted dependency results, low bytes of full-word reads, low bytes after unsigned right shift by 22, and low bytes after masking to 30 bits and shifting right by 20.

Selector locations are often reread after calls. The later read may select a different destination. Other address bases are full-word values or global-derived quantities; the narrow-selector range does not apply to those accesses.

The region also contains:

- Word reads and writes involving offsets 0, 4, and 0x14.
- Word writes at scaled bases plus 0x14.
- Paired byte writes at offsets 0x11 and 1, in that order.
- A byte write at a derived base plus 0x1C.
- Dependency arguments pointing 12 bytes beyond a computed word-oriented base.

These relationships do not establish a conventional structure or bounded array.

### G-state accesses across the prefix

G-state has meaningful accesses well before its later clearing:

1. **Initial clearing.** Following the auxiliary-result halfword-clearing region, G-state receives an explicit zero assignment. Its assigned expression is zero because the relevant working value is explicitly zero.
2. **First captured read.** A long sequence of calls, selector accesses, and word updates follows. G-state is then read after a word-state write and before another call sequence. The captured value ultimately supplies a word write at a dependency-derived, four-times-scaled base plus 0x14, with the captured value shifted left by five.
3. **Second clearing.** Much later, after additional selector and word activity, G-state is explicitly assigned zero again.
4. **Second captured read.** Calls follow that clearing. A zero word store occurs at a dependency-derived address plus 0x14, and G-state is then read. This captured unsigned word supplies later byte values, including its low byte and the low byte after logical right shift by 22. It also supplies shifted call arguments.
5. **Independent address-producing read.** After further calls and global-base-derived activity, G-state is reread independently. This read determines a later word-store destination: 33,554,432 times the newly read value, plus 0x14.

Neither captured read is guaranteed zero merely because a prior assignment was zero. Calls or aliasing may alter G-state. The two captured values and the later address-producing read cannot be merged.

### Independent G-base reads

G-base is read at three distinct boundaries:

- **Earlier zero-byte destination:** a read supplies a base for a zero-byte write at base plus 0x11. The captured value also participates in subsequent calls and selector-address calculations.
- **Later byte destination:** after the second G-state clearing and subsequent calls, a fresh G-base read determines where the low byte of the second captured G-state value is written, again at base plus 0x11.
- **Post-call byte destination and retained word-read base:** after more calls, G-base is independently read again. A byte from the same captured G-state value, shifted right by 22, is written at this new base plus 0x11.

The third G-base value remains captured across another call sequence. It subsequently determines a full-word read address at 64 times that captured base. The word read there is then stored at four times its own value plus 0x14, and is retained for additional use.

That word store precedes the independent G-state read that computes the later destination described above. The later destination receives the retained word.

The three G-base reads need not agree. In particular, the third read’s captured value—not an assumed reread or the second value—determines the 64-times-base word-read address.

### Fixed address 0x44 and computed-offset reads

The word at numeric address 0x44 is independently read three times:

- After a retained base receives byte value 8 at offset 0x11, the first read supplies a dependency argument.
- Calls intervene. The same retained base then receives byte value 5 at offset 0x11, and a fresh read at 0x44 supplies another dependency argument.
- Much later, after further calls and memory operations, a third read at 0x44 supplies a word store at eight times an unsigned dependency result plus 0x14.

These are separate reads; no stable value is established.

The following related word transfer uses a different source address. A captured dependency result is masked to 30 bits and logically shifted right by 20. After intervening calls, the routine reads a word at that computed offset plus 0x44 and stores it at a different dependency-derived destination.

The offset ranges from 0 through 1023, so the numeric read address ranges from 0x44 through 0x443 before access-validity considerations. Offset zero makes the address equal to 0x44, but the access remains a later independent read. It is not reuse of the third fixed-address value.

### Result publication and terminal loop

G-result receives an unsigned dependency result logically shifted right by 18. Under the represented 32-bit width, the assigned value is between 0 and 16,383. Subsequent calls and possible aliases prevent a guaranteed final global snapshot.

After further word updates, the routine captures a dependency result shifted left by two. It reads an unsigned selector byte at numeric address 1 and writes the captured quantity’s low byte at selector plus 0x11.

The unconditional loop then repeatedly performs indirect calls, rereads the selector byte at address 1, and writes through the newly selected destination:

- The first iteration writes the low byte of the initially captured quantity logically shifted right by 22.
- At that iteration’s end, the retained supplier of this particular write is set to zero.
- Subsequent iterations therefore write zero through this mechanism.

Another quantity used by the loop’s calls is refreshed from a dependency result each iteration. The calls are not established to have constant arguments. There is no represented exit condition, timeout, or success return.

## Side effects

Direct memory activity spans byte, halfword, and word widths. Repeated accesses remain observable even when their addresses and values coincide.

Aliasing is not excluded among input-derived locations, globals, selectors, and dependency-derived storage. Earlier writes may affect later reads. Distinct address formulas do not imply distinct storage.

No explicit allocation or release operation is identified in the body. Dependencies may nevertheless allocate, release, retain, or transfer ownership. Computed and returned addresses carry no established ownership or lifetime guarantee.

There is no represented error-reporting channel, rollback, or local recovery. Invalid accesses, incompatible targets, and dependency failures may interrupt execution after a partially visible prefix. No transactional guarantee is supported.

## Dependencies

The only supplied opaque function ID is **F-31b616cdffc6**. No distinct dependency IDs or implementations are supplied, and no recursive self-call is established.

All invoked targets are **unresolved indirect dependencies**, with identity **documented_only**. Their represented roles include consuming numeric addresses and shifted values, producing word or paired-word results, and supplying auxiliary machine-result values.

Argument counts vary. No stable source-level signature, global-preservation guarantee, memory-ownership rule, or normal-return guarantee can be assigned. Similar invocation shapes do not establish identical targets.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Input propagation.** If the first four calls return and destinations are writable, V = 0xABCD produces a halfword write of 0xABCD at 2P. The following write at P uses incoming machine state, not P’s original contents.

2. **Independent seed reads.** If successive G-seed reads yield 1, 2, and 3, the six zero-store addresses are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. A single-snapshot interpretation is incorrect.

3. **State mutation after clearing.** If a dependency changes G-state to 3 before its first captured read, and arithmetic is otherwise valid, the later captured-state word store receives 96. The earlier zero assignment does not force zero.

4. **Separate state destination read.** If the second captured G-state value is 1 but the later independent read yields 2, the byte values use the captured 1, while the later state-derived destination is 0x04000014 under 32-bit arithmetic.

5. **Independent global bases.** If the later G-base reads yield 0x1000 and 0x2000, their byte destinations are 0x1011 and 0x2011. The retained third base subsequently gives word-read address 0x80000.

6. **Fixed and offset reads.** The two argument reads at 0x44 and the later store-source read may all differ. A subsequent computed offset of 4 causes a separate word read at 0x48, not reuse of any value read at 0x44.

7. **Narrow selector.** Selector 0xFE directs a byte write to 0x10F. Mutation before a later selector read may redirect the next write.

8. **Zero-address boundary.** If address zero is unwritable when the twelve-store block is reached, normal continuation is not guaranteed. Treating the stores as no-ops is unsupported.

9. **Terminal transition.** Conditional on 32-bit wraparound and captured quantity 0xC0400000, the pre-loop byte is zero, the first loop byte is 1, and subsequent loop bytes are zero. Selector changes may alter destinations.

10. **No normal completion.** If accesses succeed and dependencies return, execution remains in the terminal loop rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and additional entry-state provenance.
- Intended application purpose and executable reachability.
- Exact semantics of signed shifts and overflowing arithmetic.
- Dependency identities, signatures, clobbers, ownership effects, and failure behavior.
- Whether wide result containers represent wide returns or paired machine registers.
- Global widths, overlaps, volatility, and external mutation.
- Byte order, alignment requirements, and access atomicity.
- Validity or hardware significance of low-address storage.
- External mechanisms capable of interrupting or redirecting the loop.

Warnings report removed unreachable regions and overlapping global symbols. They limit completeness claims but do not establish alternative behavior.

## Evidence

This contract is based exclusively on static inspection of the supplied representation. The prior document and feedback are not independent behavioral evidence.

The independent G-seed reads, G-state captures and reread, three G-base reads, fixed-address and computed-offset word reads, repeated narrow writes, call boundaries, and unconditional loop are directly represented.

Device-control intent is inference only. Dependency semantics and environmental validity remain unresolved.

No runtime tests, execution traces, memory observations, or implementation-access checks have been performed.
