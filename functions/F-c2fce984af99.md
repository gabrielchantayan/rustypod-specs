<!-- Trusted provenance: F-c2fce984af99; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c2fce984af99

## Purpose

F-c2fce984af99 issues an extended, ordered sequence of indirect invocations and direct memory accesses, then enters an unconditional loop. No normal return path is visible.

Its established effects include halfword writes to arithmetic addresses, repeated global clears, propagation of dependency results into addresses and arguments, selector-directed byte writes, full-base byte writes, and word writes at destinations commonly displaced by twenty bytes.

Initialization, reset, or device programming is **inferred intent**, not an established purpose. The access patterns do not identify a device, protocol, object schema, or operating environment.

This contract describes the supplied static representation. It does not establish that every represented operation accurately reflects executable behavior.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32 bits | No explicit use in the visible body. |
| Second argument | 32 bits | No explicit use in the visible body. |
| Third argument | Address in a represented 32-bit domain, with a signed 16-bit pointee type | Numeric source for address arithmetic; destination of a halfword write. |
| Fourth argument | 16 bits | Repeated halfword payload. |

Let **P** denote the numeric address supplied by the third argument, and **D** the fourth argument’s 16-bit pattern. All displacements below are in bytes. Twice P means numeric address multiplication, not advancement by one array element.

There is no explicit length, capacity, error output, or resource descriptor.

### Additional entry state

The four arguments do not determine execution. Additional dependencies include:

- Entry-held state used to form the first indirect-call target.
- An entry-held integer used in a left shift by four.
- An entry-held signed 16-bit value used in a left shift by five.
- External address-forming storage and other global storage.
- Additional dependency result channels not represented as ordinary return values.

The origins and admissible values of these inputs are **documented_only**.

### Outputs, errors, and preconditions

No ordinary return value or normal completion is represented. Reaching the terminal loop implies noncompletion if its calls return and its accesses continue to succeed.

No validation, status-code construction, rollback, or recovery path is visible. Faults, exceptions, nonreturning dependencies, and nonlocal transfers remain uncharacterized.

Progression requires executable indirect targets, compatible calling conventions, readable sources, and writable destinations. Some accesses use address zero or other very low addresses. A non-null third argument alone does not satisfy these requirements.

## Behavior

### Widths, layouts, and ordering

The representation distinguishes 8-bit, 16-bit, 32-bit, and composite 64-bit quantities. Byte and halfword stores retain the low eight and sixteen bits respectively. Composite results are subsequently separated into low and high 32-bit halves; the external calling convention implementing those channels is unknown.

Unsigned right shifts are logical. Some address calculations use unsigned 32-bit arithmetic; others involve signed integers or signed conversions of addresses. A uniform wrapping 32-bit interpretation is therefore not an unconditional guarantee. Conclusions requiring that interpretation are identified below.

Endianness, alignment requirements, atomicity, and global-storage overlap are unresolved. The access widths and offsets do not establish structure layouts.

Ordering below is the explicit order in the representation, not a guarantee about hardware visibility or memory barriers. Repeated accesses remain distinct events. Saved values remain distinct from fresh reads even when their sources have the same address.

### Entry calls and argument-derived halfword writes

Four indirect invocations occur before the first direct write:

- The first receives twice P and the entry-held integer shifted left by four.
- The second has no explicit arguments.
- The third receives twice P in both explicit argument positions.
- The fourth has no explicit arguments.

Only the first target depends on the stated hidden entry value; the remaining prefix targets are formed from represented constants. Argument-free invocations are not established to be effect-free.

Let **S** be the low sixteen bits of the entry-held signed halfword shifted left by five, subject to the unresolved signed-shift semantics. Let **Q** be the low sixteen bits of P shifted left by seven.

The subsequent eighteen halfword writes have this order:

| Portion | Ordered destinations and payloads |
|---|---|
| First pair | D at twice P; S at P |
| Second pair | D at 128 times P; S at 64 times P |
| Next three pairs | D at 128 times P; Q at 64 times P |
| Final four pairs | Zero at 128 times P; Q at 64 times P |

The last two rows specify three and four repetitions respectively. Aliasing does not eliminate any access event. No direct load of the original halfword at P precedes its write.

### External-address clearing: three distinct reads

The next clearing group uses three separate reads of the same external 32-bit integer, in this order:

1. A read whose value is retained for the final four destinations.
2. A fresh read used to form and retain the destination scaled by 32.
3. A fresh read used to form the destination scaled by 64.

The six halfword zero stores then occur at:

| Store order | Address source |
|---|---|
| 1 | Third read, multiplied by 64 |
| 2 | Second read, multiplied by 32 |
| 3 | First read, multiplied by 1,048,576 |
| 4 | First read, multiplied by 524,288 |
| 5 | First read, multiplied by 1,048,576 |
| 6 | First read, multiplied by 524,288 |

There are no intervening indirect calls in this group, but that does not establish stable values for mapped or externally changing storage. Replacing the three reads with one snapshot requires an independent stable ordinary-memory assumption.

The body next clears external storage designated here as the **clear target**. Its exact width and overlap relationships are unresolved.

### Call-result propagation and derived halfword groups

Further invocation sequences are separated by repeated clears of the clear target. Explicit arguments include zeros, previous results, shifted results, and combinations of composite-result halves. A clear before an invocation does not establish the global’s value afterward.

A substantial middle region forms six successive halfword-write groups from dependency results. Their bases are derived from high 32-bit result halves shifted left by sixteen. Relevant destination forms include:

- Twice a base.
- The base itself.
- The base plus its low 24 bits logically shifted right by fourteen.
- A dependency result plus 256 times a base.
- 256 times a base.

The first group writes zero at twice its base, zero at the masked-offset destination, a truncated base shifted left by two at twice the base, and a truncated base shifted left by eight at the base.

The second group writes zero at twice its new base, a halfword carried from the first group at the masked-offset destination, zero again at twice the base, and a newly truncated shifted-base value at the base.

The remaining four groups begin with a halfword at twice their respective base and a carried halfword at the masked-offset destination. Calls then intervene before writes involving a returned offset and the base scaled by 256. The first of these groups computes a payload from selected upper bits; subsequent groups use explicit zero for the returned-offset write. A shifted-base halfword is also carried forward.

Under a wrapping 32-bit interpretation, these bases have sixteen low zero bits. Several truncated shifted-base payloads consequently equal zero. Their stores and intervening calls remain distinct.

After the sixth group, additional halfword writes use a base derived from masked bits, the retained full base, and the retained base’s upper sixteen bits. They include repeated stores to twice the full base and repeated zero stores at scales 8,388,608 and 4,194,304 of its upper-half value.

A later region explicitly fixes its address-forming quantities to zero. Following its preceding calls, it performs twelve halfword zero stores at address zero under the literal represented arithmetic, with no calls between those twelve stores.

Subsequent groups write zero through ordinary and additional dependency-result channels. A returned address first receives zero at twice that address and then at the address itself. Four later groups use additional result-channel addresses, with respective halfword-write counts of four, four, four, and two. Their order and multiplicity are observable.

### Selector-directed byte updates

Much of the later body reads an unsigned byte, zero-extends it, and uses that numeric value as a destination base. For selector **s**, a selector-plus-seventeen write targets address **s + 17**, ranging from 17 through 272.

This is not a full-width pointer load. It writes one byte, not a word.

Selector sources include computed addresses displaced by one, saved selectors scaled and displaced by one, and addresses formed from dependency results. Payloads include:

- Low bytes of loaded 32-bit quantities.
- Truncated shifted dependency results.
- Upper-bit extractions from saved unsigned words.
- Explicit zero.

Many payload writes and later clears are separated by calls. The selector is often reread, so the clear need not target the earlier payload destination. Some operations instead use retained selectors as subsequent call arguments or address-forming inputs.

The representation preserves both forms: a saved selector is not interchangeable with a fresh read, and a fresh selector cannot be replaced by an earlier one merely because its source address matches.

### Full-base byte writes and word-associated state

Not all byte destinations are selector-derived. The following are direct effects:

- A full 32-bit loaded base receives matching byte payloads at base plus seventeen and then base plus one. The payload is the low byte of an earlier value formed by multiplying a loaded word by 1,024.
- A separate base, formed by multiplying a saved unsigned dependency result by 128, receives matching byte payloads at base plus seventeen and then base plus one. This payload is a truncated earlier result shifted left by three.
- Later, four times a dependency result serves as both a derived address and a payload source: its low byte is written at that derived address plus twenty-eight. This occurs before the adjacent selector-directed zero write, without an intervening invocation.
- Another retained full base receives byte value 8 at displacement seventeen and, after intervening calls, byte value 5 at that same displacement.

The two matching-payload pairs have no invocation between the writes within each pair. Their bases are not restricted to 0–255, and the second write of a pair follows the first even if aliasing affects other storage.

The body also performs 32-bit writes at arithmetic destinations commonly displaced by twenty bytes. Payloads include zeros, saved selectors, scaled values, loaded words, and shifted results. Scales include four, eight, sixteen, and larger powers of two. These are not established as fields of a single object.

Some loaded words and computed bases are retained across calls; other words are loaded only after intervening calls. Neither a prior store nor an apparent arithmetic relationship authorizes replacing a later explicit read.

### Global reloads and retained snapshots

For description, **scratch target**, **external base source**, and **shifted-result target** distinguish three external storage roles. These labels imply neither disjoint storage nor semantic ownership.

The scratch target first receives an expression equal to zero under the visible local flow. Later, its value is freshly read, retained across calls, shifted left by five, and written as a word at a dependency-derived destination. This read is not replaceable by zero.

Still later, the scratch target is explicitly cleared. After calls and a word zero store, it is read again. This saved unsigned value supplies a low-byte payload, shifted call arguments, and a later byte payload extracted by logical right shift by twenty-two. Another fresh scratch-target read, later in this sequence, forms a destination scaled by 33,554,432; that destination is retained across calls before receiving a saved word.

The external base source has several distinct read points:

- In the earlier byte-routing region, it is freshly read and the resulting numeric value supplies a direct byte-zero destination at value plus seventeen. That saved value also participates in subsequent calls and selector addressing.
- After the later scratch-target reload, the external base source is freshly read for a direct byte write at value plus seventeen, carrying the saved scratch value’s low byte.
- After intervening calls, it is read again. This new snapshot supplies a byte destination at snapshot plus seventeen, carrying the saved scratch value logically shifted right by twenty-two and truncated.
- That last external-base snapshot is retained across five subsequent calls. A 32-bit load then occurs at 64 times the retained snapshot—not at 64 times a fresh global value. The loaded word is stored at four times itself plus twenty and remains available for later effects.

The value at numeric address 68 is also read repeatedly:

- A fresh 32-bit read supplies an argument to the invocation following the full-base byte write of 8.
- After calls and the byte write of 5, another fresh 32-bit read supplies an argument to a later invocation.
- Much later, another fresh read supplies a word store at eight times a new dependency result plus twenty.
- After further calls, a distinct word load occurs at address 68 plus an offset extracted from that saved dependency result. Its result is stored at another derived destination.

The displaced load is not necessarily another load at address 68: its offset ranges from 0 through 1,023 under the explicit unsigned extraction.

The shifted-result target receives an unsigned 32-bit dependency result logically shifted right by eighteen. Later calls use that saved shifted value. A separate later result is also shifted right by eighteen without establishing a second write to that target.

### Terminal loop and carried arguments

Before loop entry, a dependency result is shifted left by two to produce an initial 32-bit carried value. The body reads an unsigned selector byte at address one, writes the carried value’s low byte at selector plus seventeen, and retains both the selector and the carried value.

Each iteration contains ten indirect invocations, divided by one selector read and byte write:

- The first invocation receives the current carried value and the previously retained selector shifted left by eighteen.
- Four further invocations occur before the next selector read.
- The body freshly reads the unsigned byte at address one, retains this new selector, and writes a payload at new selector plus seventeen.
- Five further invocations occur. The first receives the fifth invocation’s result shifted left by two.
- The tenth invocation’s result, shifted left by two, becomes the next iteration’s first argument.

Initially, the first invocation uses the pre-loop selector. Subsequent iterations use the selector read during the preceding iteration. The current iteration’s selector read therefore cannot determine that iteration’s first invocation argument.

The first in-loop byte payload is the low byte of the initial carried value logically shifted right by twenty-two. Subsequent in-loop payloads are zero because that payload source is explicitly zeroed after the first iteration. This does not zero the separate carried first-call argument or suppress any invocation.

No loop exit condition is represented.

## Side effects

Direct effects comprise indirect invocations, width-specific memory reads and writes, and global state changes. They include selector-directed byte accesses, full-base byte pairs, the derived-address-plus-twenty-eight byte write, halfword accesses, and word accesses.

No direct allocation, deallocation, resource release, or ownership transfer is established. Dependency behavior may include such effects; it is unknown.

The third argument supplies addresses and receives a write, but no lifetime or ownership policy follows from that use. Dependencies are not assumed to preserve globals, selector sources, saved-address contents, or other memory.

Partial execution may leave prior effects in place. Reentrancy, thread safety, interrupt safety, memory barriers, and device-ordering guarantees are **documented_only**.

## Dependencies

The supplied opaque identity is **F-c2fce984af99**. No opaque identities are supplied for its indirect callees; their identities remain **documented_only** rather than being invented.

Represented invocation interfaces include zero through four explicit arguments, ignored results, 32-bit results, composite 64-bit results, and additional result channels.

Similar arithmetic target constructions do not establish callee equivalence. Different argument counts do not establish valid or distinct prototypes. Every continuation is conditional on the preceding dependency returning.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry ordering.** All four entry invocations precede the first direct write. That write carries D at twice P; the next carries S at P.

2. **Aliasing.** If P is zero and address-zero writes are supported, the eighteen prefix writes remain eighteen ordered events at address zero.

3. **Separate external reads.** If the three clearing reads yield 1, 2, and 3, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. A one-snapshot implementation would differ.

4. **Selector width.** Selector 255 gives byte destination 272. Payload 4,660 stores byte value 52.

5. **Selector reload.** A payload selector of 7 and later reread selector of 9 produce destinations 24 and 26, not two accesses to 24.

6. **Full-base pair.** Given retained base 4,096 and payload 171, a matching-payload pair writes byte 171 at 4,113 and then 4,097.

7. **Displacement twenty-eight.** If the relevant dependency result is 3, the derived address is 12; byte value 12 is written at address 40 before the following selector-directed clear.

8. **Retained external base.** If the later external-base snapshot is 3, and a dependency subsequently changes the source global to 4, the scaled word load still uses address 192, not 256.

9. **Fresh address-68 reads.** If the first two reads at address 68 yield different words, their respective invocations receive those different words; forwarding the first sample twice is not equivalent.

10. **Loop selector lag.** If the pre-loop selector is 7 and the first in-loop read yields 9, the first iteration’s first invocation receives 1,835,008 as its selector-derived argument. The next iteration receives 2,359,296 from the retained 9.

11. **Loop payload transition.** An initial shifted value of 4,194,304 produces first in-loop payload 1. Later in-loop payloads are zero, while arguments, selector reads, and calls continue.

12. **Noncompletion.** If the terminal loop is reached and its operations continue successfully, ordinary completion is not permitted by the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the function boundary, interface, and hidden entry state.
- Indirect-callee identities, prototypes, and result-channel conventions.
- Signed overflow, signed left shifts, and address-conversion semantics.
- Endianness, alignment, atomicity, valid mappings, and global overlap.
- Ordinary-memory versus mapped-device semantics.
- Dependency effects, ownership behavior, faults, and nonlocal transfers.
- Intended protocol, device, structure schema, or resource lifecycle.

These uncertainties do not justify discarding explicit reads, merging repeated writes, or replacing saved values with freshly read globals.

## Evidence

**Established static evidence:** The supplied representation contains the described width-specific accesses, separate external reads, saved-value flows across calls, direct byte-write forms, repeated global clears, and unconditional terminal loop.

**Evidence limitations:** Supplied notices identify removed unreachable regions and overlapping global symbols. They do not resolve omitted behavior or storage layouts.

**Inferred intent:** Initialization, reset, and device programming are plausible interpretations only. No acceptance criterion depends on them.

**Runtime evidence:** None. No runtime tests, execution traces, dependency inspections, or hardware observations have been performed.
