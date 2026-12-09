<!-- Trusted provenance: F-fa659dfc38ff; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fa659dfc38ff

## Purpose

F-fa659dfc38ff performs a state-dependent sequence of indirect dependency invocations, mixed-width memory mutations, and a terminal indirect transfer. Its application-level purpose is **documented_only**.

The established behavior is an **ordered effect contract**, not a transformation determined solely by the two explicit arguments. Incoming machine state, dependency results, secondary dependency outputs, and memory contents all contribute to observable behavior.

The supplied static representation does not establish a usable object model, a bounded output region, or a meaningful returned value. It also does not establish that any particular entry state reaches every displayed operation.

No runtime tests have been performed.

## Interface

### Inputs and completion

| Element | Established properties |
|---|---|
| First explicit input | Uninterpreted 32-bit pattern, forwarded unchanged to the first indirect invocation. |
| Second explicit input | Uninterpreted 32-bit pattern, forwarded unchanged to that invocation. |
| Additional entry state | Two incoming register-held values influence early arguments; incoming return-link state determines the first invocation target. |
| Dependency-produced state | Displayed 32-bit and 64-bit results, plus secondary register outputs whose interfaces are incompletely recovered. |
| Result | No explicit return value is represented. A return follows the terminal invocation if that invocation returns and execution continues normally. |

The explicit inputs are not directly dereferenced in the displayed body. Dependencies may nevertheless interpret them as addresses, handles, or other data.

A conventional interface supplying only two 32-bit arguments is insufficient to reproduce the represented behavior. The required additional calling convention remains **documented_only**.

### Memory widths and layout

The body contains 8-bit reads and writes, 16-bit writes, and 32-bit reads and writes. Some dependency results are represented as 64-bit quantities whose portions are consumed separately.

Relevant computed offsets include:

| Width and direction | Offsets from computed bases |
|---|---|
| Byte reads | `+0x04`, `+0x05` |
| Byte writes | `+0x01`, `+0x08`, `+0x09`, `+0x0d`, `+0x10`, `+0x11`, `+0x15`, `+0x19` |
| Word reads | `+0x04`, `+0x14`, `+0x40`, `+0x44`, `+0x54`, `+0x64`, `+0x74` |
| Word writes | `+0x10`, `+0x14`, `+0x20`, `+0x24`, `+0x34`, `+0x44`, `+0x54`, `+0x74` |

Other accesses use scaled addresses directly or fixed absolute storage. Offsets establish access locations, not field identities, allocation boundaries, or non-overlap.

Every reached access requires a suitable mapping, permissions, and whatever alignment the execution environment requires. No corresponding validation is shown.

## Behavior

### Ordering and arithmetic interpretation

The displayed body has an extended invocation phase, a direct-memory phase, and a terminal invocation. No explicit conditional branch or loop is represented. Dependencies, invalid targets, or memory failures may prevent later effects.

The first invocation receives the explicit inputs followed by the same additional incoming value shifted left by 9 and 5 bits. Its target incorporates incoming return-link state plus `0xffe`. Later targets predominantly incorporate instruction-position-derived values plus `0xffe`; target validity and identities are unresolved.

The invocation phase includes calls with no displayed arguments, displayed scalar results, displayed 64-bit results, and secondary outputs. No-argument notation does not establish absence of meaningful register inputs. Unused displayed results do not make calls removable.

Arithmetic frequently extracts low or high 32-bit portions, shifts, masks, and forwards retained values. Masks include low-24-bit and narrower subsets. A 64-bit unsigned shift by 36 extracts the high half shifted right by 4; a shift by 44 extracts the high half shifted right by 12. Neither operates on the low half alone.

For the arithmetic descriptions and conditional examples below, **32-bit bit-vector interpretation** means that scaling, addition, subtraction, and left shifts discard bits beyond bit 31. This is a qualification, not independently verified machine semantics: some displayed operations use signed-looking arithmetic.

Byte writes retain the low eight bits. Explicit unsigned-byte-to-word conversions zero-extend.

### Early memory effects and fixed storage

The following descriptive quantities identify data dependencies without asserting separate objects:

- **Shifted result:** a retained low dependency-result portion shifted left by 25.
- **Early scaled base:** another retained scalar result multiplied by \(2^{25}\).
- **Saved scaled argument:** a retained scalar result shifted left by 8.
- **Selector:** a later scalar result shifted left by 8, masked to its low 15 bits, then shifted right by 6.
- **Selector base:** twice the selector.

Under the bit-vector interpretation, the selector is four times the original result’s low seven bits. It ranges from 0 to 508; the selector base ranges from 0 to 1016.

The direct-memory phase begins with a word write at the final displayed 64-bit result’s high half plus `0x14`, carrying the shifted result. A byte at shifted result plus `0x09` receives the low byte of that high half. Between this byte write and its replacement, a word at 256 times the final result’s low half plus `0x54` receives the early scaled base. The replacement byte carries the shifted result’s low byte, which is zero under the bit-vector interpretation.

The early scaled base’s `+0x14` word is then cleared. Its `+0x05` byte is read before a word clear at selector base plus `0x14`. The byte is zero-extended into the early scaled base’s `+0x34` word. The cleared early `+0x14` word is read and saved, after which the selector-derived word clear is repeated. Two separate byte writes at selector base plus `0x15` carry the saved word’s low byte.

Only **after those duplicated byte writes** is the byte at absolute `0x05` read. This saved, zero-extended byte supplies subsequent addresses; it is not an entry-time snapshot.

The byte at absolute `0x01` next receives the selector base’s low byte. The saved byte from absolute `0x05`, plus `0x15`, identifies a byte destination receiving the selector’s low byte. This store may itself alias fixed storage.

Before reading through that saved byte’s `+0x54` location, the early scaled base’s `+0x11` byte receives the saved scaled argument’s low byte, the earlier saved word’s `+0x54` word receives the saved scaled argument, and the early `+0x11` byte is cleared.

The word at saved absolute-`0x05` byte plus `0x54` is then read and retained. This document calls it the **retained word**. That same location is replaced with the earlier word saved from the early scaled base’s `+0x14`. The retained word therefore reflects memory at this read position, including any preceding aliases.

A later portion writes a shifted dependency-derived payload to selector base plus `0x14`, then writes **twice the retained word as a 32-bit value to absolute `0x54`**. Only afterward does selector base plus `0x14` receive the retained word, twice, with intervening arithmetic but no intervening memory access between those two writes.

Define the **fourfold base** as four times the retained word. Two subsequent byte writes at selector base plus `0x15` carry the fourfold base’s low byte. Immediately afterward, **absolute `0x15` receives the selector base’s low byte**, before the next word write at fourfold base plus `0x54`.

These positions are significant: computed destinations can alias absolute `0x05`, `0x01`, `0x54`, or `0x15`. Fixed storage is not isolated from computed storage.

### Dependent rewiring

Between the early fixed-storage effects and publication, the body follows word and byte-derived links and repeatedly replaces previously written locations.

Established effects include:

- Reading an early `+0x74` link and writing through its `+0x54` and `+0x09` offsets.
- Writing the retained word into its own `+0x24` location twice.
- Using two, four, and eight times the retained word as addresses or payloads.
- Writing through `+0x44`, `+0x54`, `+0x14`, `+0x0d`, and `+0x15` locations derived from loaded links.
- Reading a byte at a loaded base’s `+0x05`, zero-extending it, and using it as the base of a word read at `+0x74`.
- Reading another byte at that same displayed byte location later, after intervening writes, rather than reusing its earlier value.

One assignment contains two word reads at selector base plus `0x74`: one supplies a destination base and the other the payload written at that base plus `0x54`. Their relative evaluation order is unresolved by the supplied notation. They are not established as one interchangeable read.

The later of the byte-derived `+0x74` word reads supplies a **publication link**. Twice that link is the **final link base**; four times that link is the **publication payload**. These names describe retained arithmetic values, not ownership or object types.

Repeated writes remain separate observable effects even where their payloads agree.

### Constants and publication

The publication link supplies three constant destinations: its fourfold address receives an 8-bit `0x3a`, its eightfold address receives a 16-bit `0x003a`, and its fourfold address plus `0x20` receives a 32-bit `0x0000003a`.

Separately, subtracting `0x96` from the fourfold base produces the **adjusted retained value**. Four times that value is the **adjusted base**.

At adjusted base plus `0x20`, the word payloads occur in this order: `0x20`, `0x2f`, the zero-extended byte read at adjusted base plus `0x04`, and `0x20`. The byte read occurs between the `0x2f` write and the byte-derived word write. Its value is not an earlier snapshot.

Next, the body reads the separate **publication-base global word** and retains its value as the **publication base**. This read precedes both the 32-bit store of `0x20` to absolute `0x60` and the first publication store. If absolute `0x60` overlaps that global, the retained publication base still comes from the earlier read.

Publication consists of an initial four-write group followed by numerous explicitly repeated four-write groups. Within each group, a word destination at an eight-scaled address plus `0x54` receives the publication payload; publication base plus `0x19` receives the adjusted base’s low byte; adjusted base plus `0x11` receives the publication base’s low byte; and publication base plus `0x34` receives an eight-scaled value.

The initial group uses eight times the retained word for its destination base and final payload. Subsequent groups instead use eight times the adjusted retained value. The publication base and byte payloads are retained values, not reloaded globals during these groups.

This is a finite explicit repetition, not an input-dependent loop. Exact repetition multiplicity is **documented_only** here; neither deduplication nor single-group equivalence is established.

### Final mutations and distinct fixed-byte reloads

After publication, the body reads the 32-bit word at absolute `0xa9`, then reads a word at publication payload plus `0x74`.

It next writes a byte to **absolute `0x3a`**, carrying the low-byte result of **eight times the adjusted retained value plus `0x30`**. Only afterward are words saved from final link base plus `0x14` and adjusted base plus `0x04`, in that order. The intervening absolute-`0x3a` write can affect either subsequent read through aliasing. It does not retroactively alter the already saved absolute-`0xa9` word or publication-payload link word.

The next mutation cluster writes:

- The adjusted base’s low byte at final link base plus `0x0d`.
- Byte `0x6c` at adjusted base plus `0x08`.
- The publication base’s low byte at adjusted base plus `0x0d` and then `+0x09`.
- The final link base itself as a word at its `+0x54`.

Absolute `0x67` then receives the low byte of the saved absolute-`0xa9` word. A word is read from final link base plus `0x44`. **After that word read**, absolute `0x67` is read again, and that newly read byte is stored at absolute `0x21`. This is not specified as forwarding an invariant saved byte.

The loaded `+0x44` word supplies a byte at adjusted base plus `0x10`, a word at publication base plus `0x54`, and a shifted byte at final link base plus `0x01`. The shift count is the adjusted base’s low eight bits. Shift signedness and counts of 32 or greater remain unresolved. Publication base plus `0x54` is then overwritten with the adjusted base.

A word read from adjusted base plus `0x40` later supplies its `+0x10` word. Before that copy, publication base plus `0x74` receives the word saved from adjusted base plus `0x04`. Publication base plus `0x44` then receives the final link base.

At this point, **absolute `0x67` is reloaded for the first computed store at adjusted base plus `0x09`**. Following that store, final link base plus `0x09` receives the adjusted base’s low byte, and adjusted base plus `0x44` receives the saved absolute-`0xa9` word. A word is then read from adjusted base plus `0x54`.

Only then is **absolute `0x67` reloaded again for the second computed store at adjusted base plus `0x09`**. Each of these two computed stores has its own byte read. The intervening writes can alias absolute `0x67`; external changes or read-sensitive mappings can also distinguish the reads.

The word just loaded from adjusted base plus `0x54` supplies a late destination base. Its `+0x0d` byte receives the low byte of the word saved from publication payload plus `0x74`. The final link base’s `+0x54` word is restored from its earlier saved `+0x14` word.

The remaining effects include a read from adjusted base plus `0x14`; a byte write at final link base plus `0x11`; replacement byte and word writes at adjusted base plus `0x09` and `+0x44`; and a word read from final link base plus `0x04` supplying a **terminal base**.

A 16-bit `0x0065` is written at twice the terminal base. The terminal base’s `+0x64` word is read and retained. Subsequent writes include the low byte of the saved adjusted `+0x14` word at the late destination’s `+0x11`, and word value 100 at that destination’s `+0x54`.

The terminal base’s `+0x74` word is read before another word read at final link base plus `0x64`. The final link base’s `+0x09` byte receives the terminal base’s low byte. The latter loaded base’s `+0x54` word receives the saved terminal `+0x64` word. The last direct write stores that latter loaded base as a word at twice the saved terminal `+0x64` value.

The terminal invocation receives, in order: `0x72`, the saved terminal `+0x64` word, the word saved earlier from final link base plus `0x14`, and the saved terminal `+0x74` word.

## Side effects

Memory effects include fixed-address byte writes at `0x01`, `0x15`, `0x21`, `0x3a`, and `0x67`; word writes at `0x54` and `0x60`; a byte read at `0x05`; a word read at `0xa9`; and three distinct subsequent reads of byte storage at `0x67`.

These accesses participate in the ordered behavior above. Their addresses do not establish ordinary application globals or device semantics.

Mixed-width accesses may overlap. Endianness, atomicity, synchronization, concurrency, and read-sensitive memory behavior are not established. Earlier writes may remain observable if a later access fails.

No direct allocation, release, or ownership transfer is identified. Dependencies may nevertheless allocate, release, retain arguments, invalidate storage, or mutate globals.

No explicit error result, status check, exception handler, retry, rollback, or cleanup path appears. Invalid addresses or invocation targets have environment-dependent consequences; successful no-op behavior is not established.

## Dependencies

Only F-fa659dfc38ff has an established identity mapping. The following opaque IDs are document-local invocation references, not recovered callee identities:

| Reference | Established interface | Unresolved properties |
|---|---|---|
| F-000000000001 | First invocation; four displayed 32-bit arguments; target depends on incoming return-link state. | Identity, complete convention, results, memory effects, ownership, termination. |
| F-000000000002 | Terminal invocation; four displayed arguments beginning with `0x72`. | Identity, result convention, memory effects, whether it returns. |
| Other indirect invocations | Ordered calls with varied displayed arguments and 32-bit, 64-bit, or secondary outputs. | Per-target identities, complete interfaces, preservation rules, resource effects. |

The two references need not identify distinct targets. No unknown dependency is assumed to preserve globals or to own, retain, or release memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry forwarding.** If the incoming value used by the first invocation’s shifts is 3, its third and fourth displayed arguments are `0x600` and `0x60`. The explicit input patterns remain unchanged.

2. **Selector boundary.** Under the bit-vector interpretation, low seven source bits of `0x7f` produce selector 508 and selector base 1016, regardless of higher source bits.

3. **Early fixed-byte timing.** If absolute `0x05` contains `0x12` on entry but contains `0x80` when read after the duplicated selector-derived byte writes, subsequent saved-byte addressing uses `0x80`, including the word location `0xd4`, not `0x66`.

4. **Fixed payloads.** If the retained word is 7, the represented absolute-`0x54` word payload is 14. The later absolute-`0x15` byte payload is the selector base’s low byte, not the fourfold base’s low byte.

5. **Publication snapshot.** If the publication-base global overlaps absolute `0x60`, publication uses the word read before the `0x20` store, subject to earlier aliases—not a reload after that store.

6. **Final-read aliasing.** If the absolute-`0x3a` byte store overlaps final link base plus `0x14`, the saved word there reflects the intervening byte mutation under the environment’s byte layout. Treating this word as saved before the mutation is incorrect.

7. **Independent reloads.** If the three reads of absolute `0x67` yield `0x11`, `0x22`, and `0x33`, absolute `0x21` receives `0x11`; the two later reload-derived stores at adjusted base plus `0x09` receive `0x22` and `0x33`. Later overwrites remain separate effects.

8. **Failure boundary.** An unmapped reached address does not imply normal return or reversal of preceding writes.

## Uncertainties

The following remain **documented_only**: application purpose; valid entry states and calling convention; dependency identities and full outputs; accuracy of displayed 64-bit result grouping; machine arithmetic and large-count shift semantics; memory mapping, endianness, and alignment; publication repetition count; concurrency and reentrancy; dependency ownership behavior; and terminal return behavior.

A relationship-maintenance interpretation is **[INFERENCE]** from repeated linked accesses. Character-like constants do not establish textual output.

## Evidence

Established static observations are displayed widths, masks, arithmetic dependencies, invocation ordering, memory-access positions, constants, repeated writes, distinct fixed-storage reloads, and the unresolved terminal transfer.

Comments, inferred types, the prior draft, and reviewer feedback are not independent behavioral authority. This contract is grounded in the supplied static representation, with unresolved instruction semantics retained explicitly.

No implementation inspection beyond that supplied representation, dependency inspection, machine-level validation, or runtime testing has been performed.
