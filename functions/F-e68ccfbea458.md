<!-- Trusted provenance: F-e68ccfbea458; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e68ccfbea458

## Purpose

F-e68ccfbea458 performs an ordered sequence of indirect calls, mixed-width memory accesses, and global-state updates, then enters an unconditional loop. Its visible output is an execution trace and evolving memory state, not a returned result.

**Established static evidence:** The supplied representation contains 8-, 16-, and 32-bit memory accesses, address calculations using 32-bit values, calls yielding 32- and 64-bit results, and a final loop without a visible exit.

**Inferred intent:** Some operations resemble initialization or state publication. No device, protocol, object model, or application-level purpose is established. Such interpretations are not requirements.

Behavior below is conditional on reaching each operation. An invalid address, unresolved call target, nonreturning dependency, or nonlocal control transfer may prevent later events.

## Interface

### Explicit inputs

| Position | Represented type or width | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the visible body. |
| Second | Opaque 32-bit value | No explicit use in the visible body. |
| Third | Pointer nominally targeting a signed 16-bit element | Used as an address and as a numeric value in 32-bit shifts and multiplication. |
| Fourth | Opaque 16-bit value | Supplies early halfword stores. |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern. These are contract labels.

P is not established as a conventional array base. Doubling P numerically is not equivalent to advancing one 16-bit element.

### Additional entry state

Execution also depends on:

- An incoming control-address value determining the first indirect-call target.
- An incoming register value shifted left by four for an early argument.
- An incoming signed 16-bit register value shifted left by five for early stores.
- Global storage sampled at specific points.
- Primary and secondary call-result registers, including both halves of 64-bit results.

The four explicit arguments therefore do not determine the trace.

### Results, errors, and preconditions

No normal return value, success indicator, explicit error result, cancellation interface, or recovery path is visible. If execution reaches the final loop and dependencies continue returning, the function does not return normally.

Each reached operation requires suitable executable targets, calling conventions, memory mappings, access permissions, alignment, and storage lifetimes. Low addresses, including zero, 1, and 0x44, are accessed. A valid allocation at P alone is insufficient.

No visible checks enforce these conditions. The exact consequence of an invalid call or access is **documented_only**.

## Behavior

### Widths and address interpretation

Bytes, halfwords, words, and doublewords represent 8, 16, 32, and 64 bits. Narrow stores retain the corresponding low bits. Word accesses are not interchangeable with byte or halfword accesses.

A 64-bit result is sometimes divided into low and high 32-bit portions. Both can affect later arguments or addresses.

Address calculations use represented 32-bit quantities. Unsigned right shifts are logical. Some left shifts and multiplications involve signed values; behavior for signed overflow, negative left-shift operands, and wrapped addresses requires a target arithmetic model not supplied here. Arithmetic examples below explicitly assume wrapping 32-bit calculations where necessary.

Recurring offsets include:

| Offset or form | Visible access |
|---|---|
| Base + 1 | Frequently an unsigned byte read; sometimes a byte write. |
| Base + 0x11 | Frequently a byte write. |
| Base + 0x14 | Frequently a word read or write. |
| Base + 0x1c | A later byte write. |
| Word-oriented base + 4 | Payload word read. |
| Word-oriented base + 12 | Address passed to dependencies. |

These patterns do not establish one shared record layout.

A recurring publication operation reads an unsigned byte from a selector address and writes a byte at **the sampled byte’s numeric value plus 0x11**. Its destination is consequently between 0x11 and 0x110 inclusive. This is not a full-width pointer load.

### Initial calls and halfword stores

Four indirect calls precede the first direct store. The first receives twice P and the incoming register value shifted left by four. The third receives twice P in both displayed argument positions. The second and fourth have no displayed explicit arguments.

The first eighteen halfword stores are ordered as follows:

1. V at twice P.
2. The low 16 bits of the incoming signed halfword shifted left by five at P.
3. Eight alternating pairs at 128 × P and 64 × P.

| Pair | Value at 128 × P | Value at 64 × P |
|---|---|---|
| 1 | V | Incoming signed halfword shifted left by five, truncated to 16 bits |
| 2–4 | V | P shifted left by seven, truncated to 16 bits |
| 5–8 | Zero | P shifted left by seven, truncated to 16 bits |

Repeated writes remain distinct source-visible events. Aliasing can make later events overwrite earlier values.

### Three separate address-seed samples

A global address-seed location, **G-S**, is read three times before the next clearing stores. In read order:

- **S₁** is retained for four later stores.
- **S₂** determines the destination scaled by 32.
- **S₃** determines the first clearing destination, scaled by 64.

The six halfword stores then clear these destinations, in order:

| Store | Destination |
|---|---|
| 1 | 64 × S₃ |
| 2 | 32 × S₂ |
| 3 | 1,048,576 × S₁ |
| 4 | 524,288 × S₁ |
| 5 | 1,048,576 × S₁ |
| 6 | 524,288 × S₁ |

There is no intervening displayed call between these three reads. Nevertheless, their equivalence is not established: asynchronous changes or read-sensitive storage could distinguish them. The contract does not replace them with one sample.

### Global clears and result-dependent halfword setup

A global location **G-A** is explicitly cleared five times. Its declaration width is not supplied. The first three clears separate early call groups; the fourth precedes the explicitly zero-valued group described below; the fifth follows that group’s stores.

Intervening dependencies receive combinations of zero, prior results, and shifted results. Some return 64-bit values whose high words supply later address seeds.

For a seed **B** formed by shifting a high result word left by sixteen, visible halfword destinations include:

- Twice B.
- B itself.
- B plus the result of masking B to 24 bits and logically shifting right by fourteen.
- 256 × B.
- 256 × B plus a returned displacement.

The masked offset ranges from zero through 1,023 for an arbitrary 32-bit value; constructing B by a sixteen-bit shift constrains it further. Some groups overwrite twice B before continuing. Others retain a halfword from an earlier group for the masked-offset store. Calls separate groups and may affect accessible memory.

Under a wrapping 32-bit model, B has sixteen zero low bits, so truncating B shifted left by eight to a halfword yields zero. This arithmetic consequence does not remove the store event.

A later group derives a smaller address by masking a seed to 24 bits and shifting right by eight. It writes there and at twice that address, revisits the preceding seed, and clears two further scaled destinations twice each.

The explicitly zero-valued group performs twelve halfword stores of zero at address zero. No visible validation bypasses those accesses.

Subsequent calls supply one primary returned address and four secondary-result addresses. Halfwords at twice each address and at the address itself are cleared. The first three secondary-result groups repeat that pair; the fourth performs it once.

### Publication phase and global chronology

A global location **G-B** is first assigned zero through arithmetic on an explicitly zero quantity. The same setup produces a zero selector index, eventually causing an unsigned byte read at address 1.

A long publication phase alternates calls, selector reads, byte writes, payload word reads, and word-state stores. Word-state destinations commonly have the form four times a returned index plus 0x14, but other scale factors occur.

Publication and later clearing often reread the same selector location with calls between them. The new selector sample determines the clearing destination; the earlier destination is not retained implicitly. Payload progression uses four- and eight-byte offsets but is interrupted by call results, shifts, and byte-derived values. A single contiguous-table interpretation is unsupported.

Two global locations require explicit snapshot tracking:

- **G-B**, whose values are used in arithmetic and publication.
- **G-D**, sampled three times for direct byte destinations.

G-D is not established to be an 8-bit selector. Its original declaration width and signedness are unavailable; uses convert or incorporate its value into represented address arithmetic.

#### First G-D sample

During the long publication phase, G-D is sampled as **D₁**. A zero byte is written at D₁ + 0x11.

The retained D₁ also supplies later call arguments, including a left shift by two. After calls, a separate unsigned byte read at twice D₁ plus 1 selects another destination to clear. This latter byte read is distinct from the G-D read.

#### G-B sample before its second clear

Later, after a word-state store, G-B is sampled as **B₁**. B₁ is retained across calls and subsequently shifted left by five for a word store at four times a returned index plus 0x14.

The initial zero assignment to G-B does not establish B₁ as zero. No dependency preservation guarantee is supplied.

Further publication and word-state operations follow before the second explicit clear of G-B.

#### G-B sample after its second clear

Following that clear:

1. Five indirect calls occur.
2. A zero word is stored at four times the returned index plus 0x14.
3. G-B is read as a new snapshot, **B₂**.
4. Further calls occur before the next G-D-dependent byte store.

B₂ supplies later byte values and call arguments, including its left shift by two and its logical right shift by six. It is not replaced by B₁ or by the preceding clear’s zero.

#### Second and third G-D samples

After the calls following B₂’s capture, G-D is read again as **D₂**. The low byte of B₂ is written at D₂ + 0x11.

Further calls intervene before a third G-D read, **D₃**. The low byte of B₂ logically shifted right by twenty-two is written at D₃ + 0x11.

D₃ is retained across another call group. It then determines a word-read address at 64 × D₃. Let **W** be that word’s sampled value. W is written to four times W plus 0x14.

D₁, D₂, and D₃ are independent observations. The third is reused for the scaled word-read address; G-D is not resampled for that particular calculation.

#### Later independent G-B sample

After obtaining W and performing its first word store, G-B is read independently as **B₃**. Its value multiplied by 33,554,432 determines a retained destination base.

After intervening calls, W is stored at that base plus 0x14. This destination uses B₃, not B₂, B₁, or an assumed zero.

The original widths of G-B and G-D remain unresolved despite their represented 32-bit uses.

### Other retained-address effects and absolute reads

Later operations include byte stores at both base + 0x11 and base + 1, with the +0x11 store first. Another operation writes the low byte of four times a returned index at that scaled address plus 0x1c.

A retained address receives byte values 8 and then 5 at offset 0x11, separated by calls. Three explicit word reads from absolute address 0x44 occur at distinct points:

| Observation | Ordering and use |
|---|---|
| First | After the byte store of 8; supplies a call argument. |
| Second | After intervening calls and the byte store of 5; supplies a later call argument. |
| Third | Much later, after further calls and publication; supplies a word store at eight times a newly returned index plus 0x14. |

These are separate reads, not three uses of one saved value.

A further word read occurs after more calls at **H + 0x44**, where H is obtained from the third-read phase’s returned index by masking to 30 bits and logically shifting right by twenty. H ranges from zero through 1,023. That word is stored at four times another returned index plus 0x14.

This derived-address read remains separate even when H is zero and its numeric address coincides with 0x44. The address may also be unaligned.

### Final setup and loop

Near the end, an unsigned call result logically shifted right by eighteen is written to **G-C**. The derived value is at most 16,383; logically shifting it right by nineteen yields zero.

Further calls and word stores publish selector-derived values, clear word-state destinations, and copy scaled results. A loop index is explicitly zero, making the loop’s selector-read address 1.

Before entering the loop, a byte read at address 1 selects a destination at its value plus 0x11. That destination receives the low byte of a call result shifted left by two.

Each iteration contains:

- Five indirect calls.
- A fresh unsigned byte read at address 1 and a byte store at the selected destination plus 0x11.
- Five more indirect calls.
- Capture of a new result shifted left by two for the next iteration’s call argument.

The middle store uses a separately saved value. On the first iteration, it writes the low byte of the initial shifted value logically shifted right by twenty-two. That saved value is then set to zero. Every later iteration’s middle store therefore writes zero, while calls and selector reads continue.

No visible exit, restoration, release, or normal return follows.

## Side effects

Ordering includes separate global samples, repeated identical stores, low-address accesses, and calls between publication events. Replacing fresh reads with retained values changes the contract unless equivalence is independently established.

Direct writes may themselves alias globals or selector storage. No nonaliasing guarantee is supplied. Calls may modify globals, selector bytes, payloads, or storage validity.

Within a compound expression, the relative ordering of independent reads is not always established. Their consuming store follows the reads required to determine its address and value. Source-visible access events do not independently establish hardware transaction counts, volatility, atomicity, or memory barriers.

There is no visible allocation, deallocation, ownership transfer, locking, rollback, or lifetime validation. This does not constrain dependencies to avoid those effects. Returned addresses are used without established ownership or retention rights.

Earlier effects need not be undone if execution stops. Concurrent and device-specific memory behavior remains unspecified.

## Dependencies

No canonical dependency identities or contracts are supplied.

**F-unresolved-001** denotes the first indirect dependency, whose target depends on incoming control state. **F-unresolved-002** denotes the remaining unresolved call sites collectively; it does not assert that they share one target.

Requirements and limits:

- Preserve call-site distinctions and displayed argument/result dependencies.
- Matching target-calculation patterns do not establish identical functions.
- Displayed argument counts do not establish complete signatures.
- Calls without displayed arguments may still have effects.
- Secondary result-register values require an actual calling-convention interpretation.
- Dependencies may modify globals, invalidate storage, fail to return, or transfer control nonlocally.
- No ownership, allocation, release, or global-preservation behavior is established.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial stores.** With P = 0x100, V = 0xbeef, and incoming signed halfword 3, the first stores write 0xbeef at 0x200 and 0x0060 at 0x100. Eight pairs target 0x8000 and 0x4000. The former receives four writes of 0xbeef followed by four zeros; the latter receives 0x0060 followed by seven writes of 0x8000.

2. **Distinct seed reads.** If S₁ = 1, S₂ = 2, and S₃ = 3, the six clearing destinations are 0xc0, 0x40, 0x100000, 0x80000, 0x100000, and 0x80000, in that order.

3. **Selector mutation.** A selector sample of 0x20 makes publication target 0x31. If calls change the selector to 0x30 before clearing, clearing targets 0x41 instead.

4. **Independent global snapshots.** If B₁ = 3 and B₂ = 0x00c000a5, the earlier B₁-dependent word store receives 0x60. Later G-D-based byte stores receive 0xa5 and 0x03. Neither is forced to zero by G-B’s second clear.

5. **Three G-D observations.** If D₁ = 0x100, D₂ = 0x200, and D₃ = 0x300, the corresponding byte destinations are 0x111, 0x211, and 0x311. The retained third sample later selects the word-read address 0xc000.

6. **Later G-B destination.** Under wrapping 32-bit arithmetic, B₃ = 2 selects base 0x04000000. The later W store targets 0x04000014 regardless of earlier G-B samples.

7. **Independent absolute reads.** If the three reads at 0x44 produce 0x11111111, 0x22222222, and 0x33333333, the first two supply their respective call arguments; the third supplies the later word store. A subsequent derived-address read requires its own observation.

8. **Loop transition and failure.** Returning dependencies keep execution in the loop; middle stores become zero after the first iteration. An invalid low-address access has no visible checked recovery result.

## Uncertainties

The following remain **documented_only**:

- Application purpose, hardware interpretation, endianness, and memory map.
- Exact signed-arithmetic, alignment, and address-wrap rules.
- Global declaration widths, signedness, overlap, and access semantics.
- Accuracy and completeness of the represented interface.
- Origins of incoming register state and secondary results.
- Dependency identities, signatures, effects, and ownership behavior.
- Failure mechanisms and externally supplied cancellation.
- Behavior absent from the supplied representation.

Notices about removed regions and overlapping globals limit completeness; they do not establish missing behavior.

## Evidence

This contract derives from static examination of the supplied representation only.

Established evidence includes the three ordered G-S reads and their distinct uses; three G-D samples and reuse of the third; G-B’s two clears and three subsequent value-carrying observations; three separate absolute 0x44 reads; the additional derived-address word read; mixed-width stores; result splitting; and the unconditional final loop.

Arithmetic examples are conditional deductions, not runtime observations. No separate implementation or dependency was inspected. No runtime tests were performed.
