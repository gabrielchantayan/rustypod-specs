<!-- Trusted provenance: F-86a90fef1f1b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-86a90fef1f1b

## Purpose

F-86a90fef1f1b performs an ordered sequence of indirect calls and memory accesses, followed by an unconditional repeating call-and-write phase. The supplied representation contains no normal return path.

Application-level purpose is not established. Repeated clearing and recurring offsets suggest initialization or control-state manipulation, but that is **inferred intent**, not a behavioral requirement. The evidence does not establish that the destinations are device registers, allocated objects, or entries in a particular data structure.

This contract distinguishes:

- **Established static evidence:** visible accesses, call boundaries, widths, and value relationships.
- **Inferred intent:** possible interpretations without a proven application-level meaning.
- **documented_only:** unresolved behavior that must not be replaced by assumptions.

Every described operation is conditional on execution reaching it and preceding dependencies returning normally. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Displayed interpretation | Established use |
|---|---|---|
| First input | Opaque 32-bit value | No explicit consumption in the visible body. |
| Second input | Opaque 32-bit value | No explicit consumption in the visible body. |
| Address input | Pointer to a signed 16-bit quantity | Used numerically to construct addresses; also directly receives a 16-bit store. |
| Payload input | Opaque 16-bit pattern | Supplies initial halfword stores. |

Absence of explicit consumption does not prove that the first two inputs are irrelevant to the actual calling convention. Indirect interfaces and implicit register state are incompletely established.

The address input is not a bounded-array interface. Multiplication of its numeric value constructs destinations; it is not ordinary indexing relative to an allocation.

### Implicit inputs and named storage

Implicit inputs include an incoming control-address value, an incoming 32-bit register value, an incoming signed 16-bit register value, dependency results, and externally accessible memory.

This document assigns descriptive labels to global-like storage without claiming distinct allocations or disjoint addresses:

| Label | Role |
|---|---|
| Initial-address global | Supplies three initial 32-bit reads used for clearing destinations. |
| Repeated-clear global | Explicitly assigned zero five times. |
| Saved-state global | Explicitly assigned zero twice; separately captured and reloaded later. |
| Direct-base global | Read once earlier and twice later to supply byte-write bases and a captured address base. |
| Datum at 68 | Global-like datum associated with numeric address 68; read on three distinct occasions. |
| Reduced-result global | Receives a call result shifted right by eighteen. |

Declaration widths and overlap relationships are not fully supplied. A value consumed as 32 bits does not, by itself, establish the storage width of its named global.

### Output, preconditions, and arithmetic

There is no explicit result value. If the terminal phase is reached and external operations continue returning successfully, execution repeats indefinitely.

Successful execution requires callable indirect targets and permission for every reached memory access, including accesses at numeric addresses zero and one. No validation establishes these conditions.

Address formulas below use 32-bit bit-vector arithmetic: multiplication and left shifts retain the low 32 bits; narrowing retains the low 8 or 16 bits. Unsigned right shifts insert zeroes. This describes the apparent low-level relationships, not portable signed-language arithmetic. Exact overflow, alignment, exception, and byte-order rules remain **documented_only**.

## Behavior

### Initial calls and payload stores

Four indirect calls precede the first explicit store. Their displayed arguments are, respectively:

1. Twice the address input, and the incoming 32-bit register value shifted left by four.
2. No displayed arguments.
3. Twice the address input in both displayed positions.
4. No displayed arguments.

Their unknown effects precede all initial stores.

Let \(A\) be the numeric address input, \(P\) the payload, \(H\) the low 16 bits of the incoming signed halfword shifted left by five, and \(J\) the low 16 bits of \(A\) shifted left by seven.

The initial store transactions are:

| Order | Destinations, in order | Values | Width |
|---|---|---|---|
| First pair | \(2A\), \(A\) | \(P\), \(H\) | 16 bits each |
| Second pair | \(128A\), \(64A\) | \(P\), \(H\) | 16 bits each |
| Next three pairs | \(128A\), \(64A\) | \(P\), \(J\) | 16 bits each |
| Final four pairs | \(128A\), \(64A\) | Zero, \(J\) | 16 bits each |

There are eighteen explicit halfword stores. Repetition and ordering remain significant even when destinations alias or stored values coincide.

### Initial global reads and clearing

The initial-address global is read **three times before the first clearing store**. Denote the values by \(G_1\), \(G_2\), and \(G_3\), in read order.

- The first read supplies the final four clearing destinations.
- The second read supplies the second clearing destination.
- The third read supplies the first clearing destination.

The six subsequent 16-bit zero stores occur at:

| Store order | Destination |
|---|---|
| 1 | \(64G_3\) |
| 2 | \(32G_2\) |
| 3 | \(2^{20}G_1\) |
| 4 | \(2^{19}G_1\) |
| 5 | \(2^{20}G_1\) |
| 6 | \(2^{19}G_1\) |

No indirect call separates these three reads. Nevertheless, equality is conditional on stable storage; unknown volatility, concurrent changes, or external-memory behavior do not justify replacing them with one snapshot.

The repeated-clear global is then assigned zero. Its assignment width is unresolved.

### Result-derived halfword transactions

A long indirect-call phase follows. Calls consume zero argument groups, earlier results, shifted results, and independently used low and high 32-bit halves of displayed 64-bit results. These result containers do not establish a conventional multiple-return API.

The repeated-clear global is cleared twice more before the principal result-derived halfword transactions.

Six successive address bases are constructed by shifting selected high result halves left by sixteen. Their low sixteen bits are therefore zero under the stated arithmetic model.

The first two transaction groups each contain four halfword stores. They include a doubled-base destination, an adjusted destination formed by adding the base’s low 24 bits shifted right by fourteen, and the base itself. The doubled destination is written twice in each group. Values are explicit zeroes or narrowed shifted bases; these narrowed values reduce to zero.

Each of the next four groups begins with a doubled-base store and an adjusted-base store. A subsequent call pair supplies an offset for another destination: that offset plus 256 times the saved base. A further store targets 256 times the base itself.

Most values in these groups reduce to zero. One offset-addressed store in the third group instead uses a narrowed value derived from the saved base’s masked upper bits. Under the 32-bit interpretation, that halfword can be zero or `0x8000`; it is not established as an unconditional clear.

After the sixth group, additional stores use:

- A base obtained from the last shifted base’s low 24 bits shifted right by eight.
- The last shifted base and its doubled address.
- The upper half of that shifted base scaled by \(2^{23}\) and \(2^{22}\), alternating twice.

Some of these stores consume the low halfword of the last offset-producing call result. Calls and stores remain interleaved; this phase is not one uninterrupted clearing operation.

The repeated-clear global is then cleared a fourth time.

### Explicit zero-address stores and further clears

A subsequent call phase operates on captured numeric values explicitly reduced to zero. It is followed by twelve 16-bit zero stores whose destination expressions all reduce to numeric address zero.

These are actual displayed stores, not an input-rejection path. No visible guard skips them. Their repetition remains observable if the memory environment exposes access events.

The repeated-clear global is cleared a fifth time.

Another result-producing call sequence supplies an address that receives zero at twice that address and then at the address itself. Four subsequent groups use secondary result-register values as destinations: the first three repeat the doubled-address/address pair twice; the fourth performs it once.

The saved-state global then receives an expression that reduces to zero. This is its first explicit zero assignment.

### Byte-selected updates and word stores

The next region repeatedly combines indirect calls with byte reads, byte writes, and 32-bit accesses.

A common byte transaction obtains an unsigned selector byte and writes at the selector’s numeric value plus 17. For that specific destination form, the range is 17 through 272 inclusive. This bound does not apply to every offset-17 write.

Selector-read addresses include:

- Numeric address one.
- Computed quantities scaled by two or four, plus one.
- Quantities advanced by eight and scaled by 1024, plus one.
- Other saved bases and dependency-derived addresses.

Selectors are often read again after calls. A later write can therefore target a different address from an earlier write using the same selector-read location.

Many nonzero byte writes use the low byte of a 32-bit value read at a computed base plus four. Other values include scaled call results and saved values shifted right by twenty-two. Calls separate these writes from later zero or reduced-value writes.

Word stores commonly target scaled quantities plus 20. Visible scales include four, eight, sixteen, 512, and larger powers of two. Stored values include zero, saved selectors, scaled results, loaded words, and captured global-derived values. These offsets do not establish a common record layout.

### Earlier direct-base and saved-state captures

During the selector-update region, the direct-base global is read once, converted to a 32-bit numeric value, and used directly as the base for a zero byte store at offset 17.

This is not established as an unsigned-byte selector read. Its destination must not be restricted to 17–272 without a proven declaration width.

That captured value is also passed to calls and used later to form a separate selector-read address at twice the captured value plus one. The resulting selector, not a fresh direct-base-global read, supplies the following offset-17 destination.

Later, after additional word and byte transactions, the saved-state global is read and captured. Across intervening calls, this saved value is retained and then shifted left by five for a 32-bit store at a dependency-produced destination scaled by four plus 20. This is a read after the first zero assignment, not proof that the stored value is zero.

### Record-like accesses and the first two reads of datum at 68

Later transactions include paired byte stores at offsets 17 and one from a computed base, with the offset-17 store preceding the offset-one store. Another such pair uses a separately computed base.

A dependency-derived pointer is retained across calls and subsequently dereferenced. Its loaded word supplies further scaled addresses. Other record-like transactions read words at offsets zero and four and pass a pointer twelve bytes beyond the same base to a dependency. Allocation boundaries and ownership are unknown.

At one retained pointer, a word is read and shifted left by ten. A byte value of eight is then written at that pointer plus 17. The **first read of datum at 68** supplies an argument to the following indirect call.

After intervening calls, the same pointer-plus-17 location receives byte value five. The **second read of datum at 68** supplies an argument to another call.

The second datum read is not reuse of the first. The calls and explicit byte stores between them may affect overlapping storage.

Further operations include a byte store at a computed base plus 28, additional selector rereads, and record-like offset-zero/offset-four reads. These precede the later global captures described next.

### Second zero assignment, direct-base reloads, and retained addresses

The later saved-state and direct-base sequence preserves the following distinctions:

1. **Second saved-state zero assignment.** The saved-state global is explicitly assigned zero. A call group follows, then a 32-bit zero store at a returned quantity scaled by four plus 20.

2. **Saved-state capture after that store.** The saved-state global is read into a retained 32-bit value. Both intervening calls and the preceding explicit word store can matter if storage overlaps. The captured value is not established as zero.

3. **First later direct-base read.** After another call group, the direct-base global is read anew. Its current value supplies a direct offset-17 byte-write destination. The byte written is the low eight bits of the retained saved-state value.

4. **Second later direct-base read.** After more calls, the direct-base global is read again and captured. Its current value supplies another direct offset-17 destination. This byte write uses the low eight bits of the retained saved-state value shifted right by twenty-two.

5. **Captured-base word read.** Following another call group, a 32-bit word is read at 64 times that second later direct-base capture. There is no fresh direct-base-global read for this address. The loaded word is then stored at four times its own numeric value plus 20.

6. **Independent saved-state reload.** After that word store, the saved-state global is read again. This fresh value, multiplied by \(2^{25}\), is retained as an address base across a call group. A subsequent 32-bit store at that retained base plus 20 writes the previously loaded word.

Thus the earlier saved-state capture supplies the two byte values, while the later reload supplies a word-store address. A dependency changing the global after either capture does not retroactively change that captured value.

### Third datum read and the separate computed read

Following additional calls and selector writes, another call returns a 32-bit quantity \(R\).

The **third read of datum at 68** supplies the value for a 32-bit store at \(8R+20\). It is independent of both earlier argument-supplying reads.

The function retains \(4R\) and derives \(K\) by masking \(R\) to its low 30 bits and shifting right by twenty. Consequently, \(K\) lies between zero and 1023.

After intervening calls, a **separate computed 32-bit read at \(K+68\)** supplies a later word store at a dependency-produced quantity scaled by four plus 20. This is not reuse of the third datum read. Even if \(K=0\), the access is a later read event with intervening calls.

The retained \(4R\) also supplies a selector-read address at offset one for subsequent byte writes.

### Reduced results and terminal repetition

A call result is shifted unsigned-right by eighteen and assigned to the reduced-result global. The retained reduced value lies between zero and 16,383; shifting it right by nineteen therefore yields zero. Later calls consume retained reductions, not proven reloads of that global.

Additional byte clears read selectors at numeric address one. Further word transactions store selectors, zeroes, and scaled call results at computed destinations plus 20.

Before the terminal loop, a call result is scaled by four. The byte at numeric address one is read, and the low byte of the scaled result is written at the selected value plus 17.

Each loop iteration:

- Begins with a call receiving the current scaled result and the retained selector shifted left by eighteen.
- Performs four further calls before rereading the byte at address one.
- Writes a byte at the newly selected address plus 17.
- Performs another five-call group that obtains the next scaled result.

The first loop-body byte write uses the low byte of the initial scaled result shifted right by twenty-two. Every later loop-body byte write explicitly uses zero. The selector is reread each iteration. No exit condition is visible.

## Side effects

Established effects are ordered 8-bit, 16-bit, and 32-bit memory stores and indirect calls with unknown additional effects. Reads may also be externally observable where the environment gives them such semantics.

No explicit allocation, release, ownership transfer, bounds check, error report, rollback, or synchronization is established. Dependencies must not be assumed to perform—or refrain from—those operations.

There is no visible recovery path for inaccessible memory, invalid targets, dependency failures, or nonreturning dependencies. Reentrancy, thread safety, atomicity, and idempotence are not established.

## Dependencies

**F-U001** identifies the unresolved indirect-dependency set for this contract. It does not assert one shared callee.

Displayed call sites have zero through four arguments, primary results, independently consumed low and high result halves, and secondary result-register values later used as addresses.

Distinct identities, full signatures, clobber rules, memory effects, ownership, and termination behavior are **documented_only**. No dependency is assumed to preserve globals, preserve pointed-to memory, allocate returned addresses, or release passed addresses.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Payload ordering.** With payload `0xABCD`, the first halfword store writes that pattern at \(2A\). The four payload-bearing pairs at \(128A\) precede the four zero-bearing pairs.

2. **Halfword narrowing.** An incoming halfword pattern `0xFFFF` produces \(H=\texttt{0xFFE0}\) under the stated arithmetic model.

3. **Three initial global reads.** If successive reads yield 1, 2, and 3, the first two clearing destinations are 192 and 64. The final four use the first value: 1,048,576; 524,288; then those two addresses again. A single-snapshot implementation does not preserve this behavior.

4. **Saved versus reloaded state.** If the saved-state capture is `0x00400001`, the two later direct-base writes store bytes one and one. If its independent later reload is three, the retained word-store base is `0x06000000`, regardless of subsequent global changes before that store.

5. **Direct-base changes.** If the two later direct-base reads yield 100 and 200, their immediate byte destinations are 117 and 217. The subsequent scaled word read uses address 12,800 from the captured second value, not a fresh global value.

6. **Datum reloads.** If the three datum-at-68 reads yield different values, the first two calls receive their respective current values; the later word store receives the third. The computed read at \(K+68\) remains a fourth, separate event even when \(K=0\).

7. **Selector boundary.** An unsigned selector byte `0xFF` selects destination 272 for the applicable selector-plus-17 write.

8. **Terminal behavior.** Initial scaled value `0x00400000` produces pre-loop byte zero, first loop-body byte one, and later loop-body bytes zero. Destinations still depend on fresh selectors.

9. **Faulting or aliased memory.** Unwritable address zero has no established graceful-failure behavior. Aliased destinations still receive every reached store in order; final memory contents alone are insufficient evidence of equivalence.

## Uncertainties

The following remain **documented_only**:

- Application purpose, intended environment, and complete calling convention.
- Accuracy and completeness of the supplied representation and removed control-flow regions.
- Instruction-level arithmetic, alignment, byte order, and fault behavior.
- Named-global widths, volatility, overlap, and concurrent modification rules.
- Whether destinations are ordinary memory, mapped control locations, or consequences of missing context.
- Complete dependency interfaces, ownership, lifetimes, and exceptional behavior.
- Whether an external operation prevents arrival at the terminal loop.

Initialization-like intent does not justify inventing validation, retries, recovery, field layouts, or preservation guarantees.

## Evidence

The contract uses the supplied static representation only. Relevant evidence includes explicit-width memory accesses, three distinct initial global reads, separate later captures and reloads, unresolved indirect calls, implicit register inputs, overlapping-symbol warnings, removed-block warnings, and an unconditional terminal loop.

Global labels and mathematical symbols are explanatory notation, not resolved storage identities. Static access order is distinguished from unsupported claims about physical memory transactions.

No implementation inspection beyond the supplied material, dependency inspection, runtime execution, or tests has been performed.
