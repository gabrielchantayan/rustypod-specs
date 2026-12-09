<!-- Trusted provenance: F-b8eb0ceedfc4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b8eb0ceedfc4

## Purpose

F-b8eb0ceedfc4 performs an ordered prefix of indirect dependency invocations, derives values from dependency results and secondary register state, performs byte-, halfword-, and word-sized memory updates, and ends with an unresolved indirect invocation.

**Established static evidence:** the supplied representation exposes no explicit parameters, no result value, no conditional branches, and no loops. Calls, memory accesses, arithmetic transformations, and their ordering dominate the visible behavior.

**Inferred intent:** some updates resemble relationships between records; some constants resemble character values. Neither establishes an application-level purpose, a record-management interface, or text output.

**Contract boundary:** this is a static behavioral description, not proof of successful execution. Unresolved calling conventions, computed low addresses, overlapping accesses, and unknown indirect destinations prevent an unconditional execution guarantee.

## Interface

### Effective inputs and outputs

No explicit arguments are exposed. Effective inputs include:

- Incoming control state selecting the first indirect destination.
- Dependency results, including represented 64-bit results and secondary register values.
- Memory contents at fixed and computed locations, read at their particular capture points.
- Address mappings, alignment rules, integer semantics, and indirect-call conventions.

The function exposes no result value or success status. Observable outputs are dependency invocations, direct memory effects, and the final indirect invocation.

An invocation with no displayed arguments does not establish an absence of machine-level inputs.

### Widths and memory layout

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Ordinary integer or word access | 32 bits |
| Combined dependency result | 64 bits |
| Address arithmetic | Apparently 32 bits; effective pointer semantics unresolved |

Byte payloads use their low eight bits. Byte reads explicitly converted to unsigned word values are zero-extended: `0xfe` becomes 254, not −2. Halfword and word operations affect different extents even when their numeric payloads match.

The visible accesses use byte offsets including `0x01`, `0x04`, `0x05`, `0x08`, `0x09`, `0x0d`, `0x10`, `0x11`, `0x14`, `0x15`, `0x19`, `0x20`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, and `0x74`. These offsets do not establish object boundaries or a structure declaration. Byte and word accesses may overlap.

Combined results are sometimes split into low and high 32-bit portions. Other extractions shift the full unsigned 64-bit result by 34, 36, or 44 bits before narrowing. Narrowing first would lose required information.

### Execution prerequisites

Every reached indirect destination must be callable, and every reached memory access must be supported. This includes fixed low addresses, computed addresses near zero, potentially unaligned words, and addresses formed by scaling values also used as payloads.

These are prerequisites, not checks performed by the function. No explicit null, bounds, allocation-success, or overflow validation appears.

## Behavior

### Dependency prefix

The first indirect destination depends on incoming control state plus displacement `0xffe`. Later prefix destinations generally derive from internally selected control locations plus the same displacement. This does not establish that they share a callee identity.

The prefix preserves a fixed visible invocation order. Its argument construction includes:

- Explicit zero arguments and calls with no displayed arguments.
- Earlier 32-bit results, sometimes repeated in multiple argument positions.
- Low and high portions of represented 64-bit results.
- Secondary register values with unavailable producer contracts.
- Masks followed by shifts, logical right shifts of unsigned values, and successive shifts of captured values.

Visible left-shift counts extend through 31 bits. Common transformations include shifting low results by eight, shifting them by fourteen, masking to 24 bits before shifting by six, and masking to 22 bits before shifting by seven or eight.

No result is visibly tested as an error status. Continuation is conditional on each dependency returning; a zero argument does not make a call optional or side-effect-free.

### Arithmetic limits

Unsigned 32-bit arithmetic supports bit-vector reasoning. For example, masking to 24 bits and shifting left by six yields at most a 30-bit value. Successive 32-bit shifts can discard information that an equivalent-looking wide multiplication would retain.

Other expressions use represented signed integers. Signed multiplication, subtraction, and left shifts do not independently establish portable wraparound semantics. Address calculations can underflow or overflow; the function does not visibly detect either.

The tail also contains a represented **signed right shift**. For a negative operand, the supplied representation does not independently establish sign extension. Counts of 32 or greater have no established portable result. Neither an arithmetic-shift rule nor count masking may be assumed.

### Opening direct-memory effects

The final prefix result supplies high and low portions used in the first direct stores. Earlier captures supply a shifted base, another scaled base, and a small derived base.

The opening access order matters. A word using an earlier shifted value is stored at the final high portion plus `0x14`; that high portion’s low byte is then stored at an earlier base plus `0x09`. A scaled word is stored at the final low portion multiplied by 256 plus `0x54`. The byte at offset `0x09` is overwritten with another captured low byte.

Next, a word at a different derived base plus `0x14` is cleared. Its byte at offset `0x05` is read before a small-base word at `0x14` is cleared. The captured byte is stored, zero-extended, at the other base plus `0x34`. Only afterward is the previously cleared word reread; the small-base clear is then repeated.

The small base derives from a captured value shifted left eight, masked to 15 bits, shifted right six, and doubled. Under 32-bit bit-vector assumptions, it ranges from 0 through 1016 in steps of eight. It is not established as a heap pointer.

A separate base derives from a 25-bit left shift. Under the same assumptions its low byte is zero. That arithmetic observation does not validate the address.

### Relationship-like updates

The next region mixes repeated byte writes, word payloads, and loaded address-like values. Significant behavior includes:

- Reading fixed byte address `0x05` and using its zero-extended value as a base.
- Writing fixed locations including `0x01`, `0x15`, and word address `0x54`.
- Reading a word at the byte-derived base plus `0x54` before replacing that field.
- Following values read at offsets `0x64` and `0x74` into subsequent accesses.
- Storing values at addresses derived from those same values.
- Overwriting fields at offsets `0x14`, `0x44`, and `0x54`.
- Repeating stores even when no intervening source-level change to their payload appears.
- Rereading a byte at offset `0x05` after intervening writes, then using it to locate another word at offset `0x74`.

Captured values and later reads are distinct inputs. An earlier clear does not justify replacing a later read with zero without establishing aliasing, memory semantics, and intervening effects.

For the remaining description, these are **contract-local value labels**, not ownership or layout claims:

- **Anchor:** the word captured from the byte-derived base plus `0x54` before that field is replaced.
- **Adjusted origin:** four times the anchor, minus `0x96`.
- **Companion base:** four times the adjusted origin.
- **Selected record:** the word obtained through the later offset-`0x05` byte read followed by an offset-`0x74` word read.
- **Doubled record:** twice the selected record.
- **Scaled record:** four times the selected record.
- **Publication base:** the word later captured from a fixed global slot.

These arithmetic descriptions retain the signed-arithmetic qualifications above.

### Constant writes and publication

Before publication, numeric `0x3a` is stored as a byte at the scaled record, as a halfword at eight times the selected record, and as a word at the scaled record plus `0x20`.

At companion base plus `0x20`, the ordered word payloads are `0x20`, `0x2f`, a byte freshly read from companion base plus `0x04` and zero-extended, and `0x20`.

**After that final word store, the publication base is captured from its fixed global slot. Only then is word value `0x20` stored at fixed address `0x60`.** Subsequent publication uses the captured base, not a replacement read after the fixed store. Aliased mappings or memory side effects could distinguish these orders.

The first publication group stores the scaled record at eight times the anchor plus `0x54`, then writes the companion base’s low byte at publication base plus `0x19`, the publication base’s low byte at companion base plus `0x11`, and eight times the anchor at publication base plus `0x34`.

The explicitly repeated later groups retain that four-store order but use eight times the adjusted origin for the scaled destination and final word payload. The publication base and byte payloads remain captured values throughout.

The representation expands the repetitions rather than expressing a loop. Their total count is not specified here; an independently verified count remains **documented_only**. Repetition must not be reinterpreted as retries, synchronization, or permission to collapse the stores.

### Tail captures and fixed-byte rereads

After publication, the function captures a word from fixed address `0xa9`, then a word from scaled record plus `0x74`. It writes a byte derived from eight times the adjusted origin plus `0x30` at fixed address `0x3a`. It then captures a word from doubled record plus `0x14` and a word from companion base plus `0x04`.

The doubled-record `0x14` capture is retained for restoration and for the final invocation. Subsequent writes do not authorize refreshing it.

Initial tail writes update doubled record plus `0x0d`, companion base plus `0x08`, `0x0d`, and `0x09`, and doubled record plus `0x54`. The offset-`0x08` payload is byte `0x6c`; the other bytes use captured low-byte values.

The fixed-byte accesses have three distinct capture points:

1. The low byte of the captured fixed-address word is written at `0x67`. A word is then loaded from doubled record plus `0x44`. **After that word load**, byte address `0x67` is read for the byte store to `0x21`.
2. After further byte and word updates, including copying a captured word from companion base plus `0x40` to companion base plus `0x10` and updating publication-base fields, address `0x67` is read again for a byte store at companion base plus `0x09`.
3. After a byte update at doubled record plus `0x09`, a word write at companion base plus `0x44`, and a word load from companion base plus `0x54`, address `0x67` is read a third time for another byte store at companion base plus `0x09`.

These are actual rereads, not repeated uses of the original fixed-address word’s low byte. Intervening updates may alias `0x67`.

The word captured from doubled record plus `0x44` also supplies a byte at companion base plus `0x10`, a temporary word at publication base plus `0x54`, and the operand of the represented signed right shift. The shift count is the companion base’s low byte; only the resulting low byte is stored at doubled record plus `0x01`. Publication base plus `0x54` is subsequently overwritten with the companion base.

### Final updates and invocation

The later companion-base `0x54` read supplies another destination base. The earlier scaled-record `0x74` capture supplies low-byte writes at that destination plus `0x0d` and doubled record plus `0x11`. The saved doubled-record `0x14` word is restored at doubled record plus `0x54`.

A word is then captured from companion base plus `0x14`. Further writes place the destination base’s low byte at companion base plus `0x09` and the destination base as a word at companion base plus `0x44`.

The final region preserves these capture relationships:

- A word loaded from doubled record plus `0x04` becomes the **terminal base**. Halfword `0x65` is stored at twice that base.
- A word loaded from terminal base plus `0x64` becomes the **terminal value**.
- The earlier companion-base `0x14` capture supplies a byte at the current destination plus `0x11`; word value 100 is then stored at that destination plus `0x54`.
- **After the word store of 100**, terminal base plus `0x74` is read and retained as the fourth final argument.
- A separate base is then loaded from doubled record plus `0x64`.
- The terminal base’s low byte is written at doubled record plus `0x09`.
- The terminal value is stored as a word at the separately loaded base plus `0x54`.
- Finally, that separately loaded base is stored as a word at twice the terminal value.

The last computed-address word store is part of the behavior. Both final word stores occur after the fourth argument’s capture and may alias its source without changing the captured argument.

The final indirect invocation has four explicit arguments, in order:

1. `0x72`.
2. The terminal value.
3. The saved doubled-record `0x14` word.
4. The saved terminal-base `0x74` word.

A return is displayed afterward. Whether the final destination returns, and whether that return is reachable, remain unresolved.

## Side effects

Direct effects include byte, halfword, and word writes to computed destinations and fixed low-address locations. Prefix and final dependencies may introduce additional effects.

No allocation, deallocation, ownership transfer, retention, release, or reference-count contract is established. Address-like arguments do not prove valid objects or transferred ownership. Unknown dependencies must not be assumed to preserve globals.

There is no established atomicity, locking, rollback, idempotence, concurrency safety, or reentrancy guarantee. Intermediate and repeated writes remain relevant where observable; source-level order is not a hardware memory-ordering guarantee.

No explicit error-reporting or recovery path appears. An invalid access or invocation may stop progress, but the representation establishes no particular exception, signal, status, or rollback. Earlier effects are not visibly undone.

## Dependencies

Dependency references below are opaque and contract-local.

| Function ID | Role | Unresolved contract |
|---|---|---|
| F-opaque-001 | Initial incoming-state-selected invocation | Destination, complete inputs, effects, and return convention |
| F-opaque-002 | Ordered family of subsequent prefix invocations | Distinct identities, secondary outputs, global effects, ownership, and returning behavior |
| F-opaque-003 | Final indirect invocation | Destination, calling convention, effects, and whether it returns |

F-opaque-002 denotes a family, not one proven function. These IDs assert no external dependency-map entries.

## Acceptance examples

All examples are conditional static criteria, not executed tests.

### Width and information preservation

If a byte read yields `0xfe`, a following explicitly zero-extended word payload is 254. If a byte payload is `0x12345678`, its low-byte effect is `0x78`, not an implicit adjacent-word write.

Assuming valid 32-bit bit-vector evaluation, a captured value whose low seven bits are all one yields small base 1016 after the specified shift, mask, right shift, and doubling.

### Publication-base capture

Suppose the global-slot read yields base A, and the following fixed store at `0x60` changes that slot through an aliased mapping or side effect. Publication still uses A. Loading the publication base after the fixed store would not satisfy the capture order.

### Fixed-byte rereads

Suppose the write to `0x67` places `0x12`, but the intervening doubled-record `0x44` load causes that byte to become `0x34`. The store to `0x21` uses the reread value `0x34`.

Likewise, if updates between the second and third reads of `0x67` change it from `0x56` to `0x78`, the two companion-base byte stores use those respective values. Reusing `0x12` for all three consumers is not justified.

### Final argument stability and last store

Suppose terminal base plus `0x74` yields word W. If either subsequent word store aliases and changes that location, the fourth final argument remains W.

If the terminal value is `0x100` and the separately loaded base is `0x300`, under valid nonoverflowing address arithmetic the last word store places `0x300` at address `0x200`. Omitting that store changes behavior.

### Signed shift boundary

For a nonnegative signed operand and count below 32, the low-byte store follows the represented right shift. For a negative operand, this contract does not select sign-extending versus non-sign-extending behavior. For counts of 32 or greater, it specifies no portable result.

### Partial execution

If a publication store faults, no rollback or returned error code is required by the visible representation. Earlier completed effects are not visibly reversed.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and intended data model.
- Exact indirect dependency identities and contracts.
- Complete incoming register state and calling conventions.
- Whether combined results are actual 64-bit returns or reconstructed register pairs.
- Effective address width, mappings, endianness, and alignment requirements.
- Object boundaries, alias relationships, and whether accesses involve ordinary memory or devices.
- Signed overflow, signed left shifts, negative signed right shifts, and oversized shift counts.
- An independently verified total publication-group count.
- Ownership, lifetime, concurrency, and reentrancy guarantees.
- Final-destination return behavior and successful completion.

These gaps do not authorize added checks, suppressed writes, invented ownership rules, or replacement of rereads with earlier captures.

## Evidence

The evidence is the supplied static representation alone. It supports the represented access widths, argument transformations, ordered captures and writes, fixed-address rereads, final computed-address store, and unresolved indirect control flow.

Comments, prior prose, and reviewer feedback are not independent behavioral proof. The ordering and capture distinctions above derive from the supplied operation sequence.

No implementation access, dependency inspection, runtime execution, or tests have been performed. No snapshot hash or independently verified provenance is asserted.
