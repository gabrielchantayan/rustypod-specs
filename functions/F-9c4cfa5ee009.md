<!-- Trusted provenance: F-9c4cfa5ee009; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9c4cfa5ee009

## Purpose

F-9c4cfa5ee009 performs an ordered sequence of indirect invocations, transforms selected returned values, and propagates data through mixed-width memory accesses. Its final represented action is an unresolved indirect invocation with four arguments.

No application-level purpose is established. Address-like values and repeated offsets do not establish allocation, serialization, rendering, initialization, or linked-structure maintenance.

This contract distinguishes:

- **Established static evidence:** represented operations, explicit widths, constants, value provenance, and ordering.
- **Conditional consequences:** results requiring a stated arithmetic model or ordinary coherent memory.
- **documented_only:** behavior that cannot be resolved from the supplied representation.

No runtime tests have been performed.

## Interface

### Entry and completion

The represented interface has no explicit parameters and no explicit return value. Effective inputs nevertheless include incoming machine state, an incoming control address, primary and secondary dependency results, global state, and memory reached through computed addresses.

A conventional parameterless invocation does not establish that these effective inputs are valid. Normal completion requires every reached invocation and access to complete, including the terminal invocation. No status value or result object is represented afterward.

There are no visible checks for valid targets, mapped addresses, alignment, bounds, object lifetime, or dependency readiness.

### Widths and layout

| Quantity | Established width or qualification |
|---|---|
| Explicit byte access | 8 bits; stores retain the low eight payload bits. |
| Explicit unsigned byte load | 8 bits, producing a value from 0 through 255. |
| Explicit halfword store | 16 bits; constant payloads include 0x003a and 0x0065. |
| Explicit word access and most scalar arithmetic | 32 bits. |
| Paired dependency result | 64 bits, with separately consumed low and high 32-bit portions. |
| Global value associated with address 0x05 | Converted to an unsigned 32-bit value; the underlying access width and signedness are **documented_only**. |

Offsets are byte offsets, not established fields or object boundaries. Byte order, alignment requirements, address mappings, and the physical calling convention are **documented_only**.

**An unsigned 32-bit conversion does not establish an unsigned-byte source access.** In particular, the global associated with address 0x05 is not explicitly loaded through an unsigned-byte access in the supplied expression. Its converted value must not be restricted to 0–255 without additional declaration or access-type evidence.

### Preconditions and errors

The environment must support all reached calls and accesses, including accesses to small numeric addresses and addresses produced by large scaling factors.

There is no represented error-result protocol, validation failure report, recovery branch, or rollback. A fault or nonreturning dependency may stop execution after earlier effects have occurred.

## Behavior

### Indirect invocation phase

A long, straight-line sequence of indirect invocations precedes direct-memory propagation. The first target uses incoming control state with displacement 0x0ffe. Subsequent targets use embedded address-like values with that displacement.

Calls have zero through four represented explicit arguments. These are not verified complete dependency signatures: secondary machine-result state is also consumed later.

Observable requirements include:

- Invocation order remains significant when primary results are discarded.
- Captured results remain inputs across intervening invocations.
- One paired result can supply both a shifted low word and an unshifted high word.
- Different argument positions sometimes receive identical transformed values.
- Explicit zero arguments are distinct from omitted arguments.
- Discarding a result does not imply absence of side effects.

No dependency is assumed to preserve globals, leave reachable memory unchanged, own or release storage, or return normally. This document characterizes the invocation phase without enumerating its entire per-call trace.

### Arithmetic interpretation

The representation mixes signed and unsigned 32-bit quantities with unsigned extraction from 64-bit results.

Under a truncating 32-bit machine-word model:

- A left shift by eight discards the original high eight bits.
- Two successive left shifts by 28 produce zero.
- A left shift by 14 followed by a left shift by 23 produces zero.
- Multiplication by 0x02000000 retains only the input’s low seven bits, placing them in the result’s high seven positions.

These consequences do not remove surrounding calls or accesses.

High-word extraction operates on a 64-bit value; it is not a 32-bit shift by 32. Unsigned 64-bit right shifts by 34, 36, and 44 select different upper-result ranges before narrowing. Masks including 0x00ffffff, 0x003fffff, 0x000fffff, 0x0007ffff, and 0x00001fff restrict surviving bits.

Unsigned right shifts do not sign-extend. A later variable right shift has a represented signed 32-bit operand and a count taken from an eight-bit value. Negative operands and excessive counts require instruction-level semantics not established here.

Overflowing signed arithmetic, original instruction semantics, and address wrapping remain **documented_only**. Modular examples below are conditional on the stated machine-word model.

### Initial memory boundary

The final paired result supplies a high-word-derived base and a separately scaled low-word-derived base. Earlier captured results supply a large scaled base, a shifted-value base, and a small base.

The small base comes from a word shifted left by eight, masked with 0x7fff, shifted right by six, and doubled. Under truncating 32-bit arithmetic, it is a multiple of eight between 0 and 0x03f8.

The opening observable order is:

1. A word store at the high-word-derived base plus 0x14.
2. A byte store at the shifted-value base plus 9.
3. A word store at the scaled low-word-derived base plus 0x54.
4. A replacement byte store at the earlier offset-9 location.
5. A word clear at the large scaled base plus 0x14.

The function then loads an explicit unsigned byte from the large base plus 5, clears a word at the small base plus 0x14, and stores the zero-extended byte as a word at the large base plus 0x34. Only afterward does it read back the word at the large base plus 0x14.

**Under ordinary coherent memory, completed accesses, and no external modification, that readback is zero.** The intervening small-base clear contributes only zero bytes even if it overlaps. The word at the large base plus 0x34 is disjoint from the word at the same base plus 0x14, including under modular 32-bit address addition.

A nonzero observation therefore requires additional memory semantics, external interference, or another unresolved environmental effect—not aliasing among those represented writes.

Another small-base clear precedes two separate byte stores at the small base plus 0x15. They overlap its offset-0x14 word and carry the readback’s low byte: conditionally zero.

### Converted-global base and seed capture

Next, the function evaluates the global associated with address 0x05 and converts its value to unsigned 32 bits. This captured scalar is the **converted-global base**.

Its source width, source signedness, and declaration-dependent range are **documented_only**. The conversion establishes a 32-bit unsigned result, not a one-byte read or a 0–255 range. This evaluation is distinct from the explicitly typed unsigned-byte loads at computed offset 5 elsewhere.

After capturing this base, the function writes the narrowed small-base value at fixed address 0x01. It writes a byte at the converted-global base plus 0x15, performs further computed writes, and then captures the word at the converted-global base plus 0x54 before replacing that word with the earlier readback.

The captured word is the **propagation seed**. Its replacement is conditionally zero under the initial-readback conditions. Neither the seed’s address nor its possible aliasing relationships may be restricted by assuming an eight-bit converted-global base.

The captured base is not implicitly reevaluated after later writes, even if those writes overlap the global’s storage.

### Propagation through loaded addresses

Subsequent accesses use word offsets including 0x14, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. Computed byte-store offsets include 1, 9, 0x0d, 0x11, and 0x15.

**Computed offset 5 is used for explicit unsigned-byte loads, not byte stores.** Some such loaded bytes become bases for offset-0x74 word reads. Those particular bases are in 0–255; this does not constrain the separate converted-global base.

The propagation preserves captures before replacements and retains repeated stores as separate events. Loaded words become destinations, payloads, or scaled versions of both. Fixed address 0x54 receives twice the propagation seed, and fixed address 0x15 receives the narrowed small-base value.

For later descriptions:

| Descriptive term | Provenance |
|---|---|
| Loaded link | The later offset-0x74 word read using an explicitly loaded unsigned byte as its base. |
| Doubled link | Twice the loaded link. |
| Quadrupled link | Four times the loaded link. |
| Adjusted seed | Four times the propagation seed, minus 0x96. |
| Burst base | Four times the adjusted seed. |
| Fixed-state base | The 32-bit scalar captured from fixed-address state after the constant-valued burst. |

These names describe provenance only. They imply neither object types nor ownership relationships. Scaling and subtraction retain the arithmetic qualifications above.

Intervening writes can change later reads. In particular, repeated offset-5 byte loads are not generally interchangeable with one earlier capture.

### Constant-valued stores and fixed-state capture

The loaded link determines three stores containing 0x3a:

- A byte at four times the loaded link.
- A halfword at eight times the loaded link.
- A word at four times the loaded link plus 0x20.

At the burst base plus 0x20, four distinct word writes carry, in order, 0x20, 0x2f, the zero-extended byte read from the burst base plus 4, and 0x20. The byte read occurs after the first two writes.

The fixed-state base is captured after this burst and before the fixed-address update at 0x60 with payload 0x20. Later destinations use the captured scalar rather than an implicit reload.

### Repeated cross-location updates

The first cross-location group has four ordered effects:

| Order | Destination | Payload |
|---:|---|---|
| 1 | Word at eight times the propagation seed plus 0x54 | Quadrupled link |
| 2 | Byte at the fixed-state base plus 0x19 | Low byte of the burst base |
| 3 | Byte at the burst base plus 0x11 | Low byte of the fixed-state base |
| 4 | Word at the fixed-state base plus 0x34 | Eight times the propagation seed |

Later groups replace the seed-dependent destination in the first effect and payload in the fourth effect with eight times the adjusted seed. The byte destinations and payloads remain unchanged.

The later group repeats a statically fixed number of times without intervening dependency invocations. This document does not enumerate that count; it is a coverage omission, not runtime-dependent behavior.

Repeated writes cannot be collapsed merely because their payloads match. Aliasing, device effects, observers, and faults can distinguish them. Captured values are not reloaded because a destination overlaps their original storage.

### Final propagation and capture boundaries

The final phase first captures a 32-bit value from fixed state associated with address 0xa9, then a word from the quadrupled link plus 0x74. A byte update at fixed address 0x3a follows, carrying the low byte of eight times the adjusted seed plus 0x30.

Only after that update are words captured from the doubled link plus 0x14 and the burst base plus 4. If either read span contains address 0x3a, it can observe the new byte under ordinary memory semantics and the applicable byte order.

Further byte stores include:

- 0x6c at the burst base plus 8.
- The low byte of the burst base at the doubled link plus 0x0d.
- The low byte of the fixed-state base at burst-base offsets 0x0d and 9.

The doubled link is also written as a word into its own offset 0x54.

The low byte of the 0xa9 capture is written at fixed address 0x67. A word load from the doubled link plus 0x44 precedes copying the byte at 0x67 to fixed address 0x21.

That loaded word supplies byte data, word data, and the operand of the variable right shift. The count is the low eight bits of the burst base. The fixed-state base plus 0x54 first receives the loaded word and later the burst base.

A word captured from the burst base plus 0x40 is copied to its offset 0x10. The earlier post-0x3a capture from the burst base plus 4 is copied to the fixed-state base plus 0x74.

### Fixed-byte rereads and completion

Two separate later evaluations of the byte at fixed address 0x67 supply stores at the burst base plus 9.

The first follows a word write of the doubled link at the fixed-state base plus 0x44. Between the two evaluations, the function writes a byte at the doubled link plus 9, writes the full 0xa9 capture at the burst base plus 0x44, and loads a new base from the burst base plus 0x54. The second evaluation follows that new-base load.

Computed writes may alias 0x67. Neither byte copy is guaranteed to equal the original narrowed capture, and the two copies need not match.

The new base receives a byte from the earlier quadrupled-link offset-0x74 capture. The doubled link plus 0x54 receives the post-0x3a capture from the doubled link plus 0x14.

A later word capture from the burst base plus 0x14 supplies another narrowed payload. Subsequent writes replace the burst base’s offset-9 byte and offset-0x44 word with narrowed and full forms of the new base.

A word loaded from the doubled link plus 4 determines a halfword destination at twice that word; the payload is 0x0065. Its offsets 0x64 and 0x74 supply separate word captures. The new base receives decimal 100 as a word at offset 0x54.

A further word loaded from the doubled link plus 0x64 supplies another destination base. Final updates include a byte replacement at the doubled link plus 9, a word store at that further base plus 0x54, and a word store at twice the offset-0x64 capture.

The terminal invocation receives four ordered arguments:

1. 0x72.
2. The word captured from offset 0x64 of the word loaded from the doubled link plus 4.
3. The post-0x3a capture from the doubled link plus 0x14.
4. The later word captured from offset 0x74 of the word loaded from the doubled link plus 4.

No explicit result is consumed afterward.

## Side effects

Direct effects include explicit byte, halfword, and word accesses, plus symbolic fixed-state evaluations and updates. Where a global declaration is absent, the width of a converted scalar must not be treated as independent proof of the underlying memory-access width.

No general disjointness guarantee exists. Byte stores can affect later word captures, and word stores can affect later fixed-byte evaluations. This does not invalidate the specifically established initial zero-readback consequence.

No locks, barriers, atomicity, transactions, or rollback are established. Reentrancy and thread safety are **documented_only**.

No explicit allocation or release is established in direct-memory propagation. Dependencies may affect memory or ownership. Storing an address-like value does not establish retention, release, transfer, or lifetime extension.

## Dependencies

The supplied mapping resolves only F-9c4cfa5ee009. No opaque function IDs are available for the indirect dependencies. Assigning them this function’s ID would falsely assert identity; inventing resolved IDs would also be unsupported.

| Interaction | Established | documented_only |
|---|---|---|
| Entry-derived invocation | Target depends on incoming control state; result is consumed later. | Identity, full signature, validity, effects, ownership, return behavior. |
| Embedded-target sequence | Ordered invocations consume transformed values and secondary result state. | Individual identities, complete interfaces, preservation guarantees. |
| Terminal invocation | Follows memory propagation and receives four ordered arguments. | Target selection, effects, ownership, normal return. |

## Acceptance examples

These are conditional criteria, not executed tests.

### Width preservation

An explicit byte-store payload of 0x123456ab contributes 0xab. An explicit unsigned-byte load of 0xfe, subsequently stored as a word, contributes 254 rather than −2.

### Converted-global base

If evaluation and unsigned 32-bit conversion of the global associated with address 0x05 yield 0x00001234, the subsequent converted-global-base destinations include 0x00001249 and 0x00001288. Acceptance must not truncate the base to 0x34.

A 0–255 base restriction is acceptable only if additional source-type evidence establishes it. Merely observing an unsigned 32-bit conversion is insufficient.

### Paired-result selection

For a paired result with low word 0x11223344 and high word 0xaabbccdd, high-word extraction yields 0xaabbccdd. Under truncating 32-bit arithmetic, shifting the low word left by eight yields 0x22334400.

### Initial zero readback

With ordinary coherent memory, completed accesses, and no external modification, the initial readback at the large base plus 0x14 is zero. Overlap by the intervening zero clear cannot make it nonzero. The following duplicate small-base byte stores therefore carry zero.

### Explicit offset-5 load

If a computed offset-5 unsigned-byte load returns 0xfe and supplies an offset-0x74 word-read base, that base is 254. This criterion concerns the explicitly typed load, not the separate global conversion associated with fixed address 0x05.

### Ordering and late captures

An observer sees all four burst writes, including the intermediate 0x2f and byte-derived payload. The fixed-state capture follows the burst and precedes the 0x60 update.

A post-0x3a word capture whose span includes 0x3a can observe the updated byte. Later copies from 0x67 use their respective observations rather than a cached original.

### Terminal provenance

If execution reaches the terminal invocation, its third argument is the post-0x3a capture from the doubled link plus 0x14, not an earlier assumed snapshot.

## Uncertainties

The following remain **documented_only**:

- Original ABI, valid incoming state, dependency identities, and complete signatures.
- Secondary-result conventions and preservation guarantees.
- The declaration, access width, signedness, and declaration-dependent range of the global associated with address 0x05.
- Physical access details of other undeclared symbolic globals.
- Byte order, alignment, mappings, device behavior, faults, and interference.
- Overflowing signed arithmetic and variable-shift instruction semantics.
- Object boundaries, lifetime, ownership, synchronization, and normal termination.
- Application meaning of constants and address-like values.

The unenumerated invocation trace and repetition count are specification coverage limitations, not unresolved runtime choices. This is not a complete executable replacement specification.

## Evidence

The supplied static representation establishes explicit access widths, conversions, arithmetic expressions, constants, capture provenance, and ordering.

For the global associated with address 0x05, it establishes conversion to unsigned 32 bits but supplies no declaration or explicit unsigned-byte access. The converted base’s source width and 0–255 restriction therefore remain unestablished. Separate computed offset-5 accesses explicitly establish unsigned-byte loads and their bounded results.

The representation also establishes the initial zero-clear/readback boundary, fixed-state capture before the 0x60 update, the 0x3a update before two later captures, and distinct later evaluations of 0x67.

Comments, warnings, prior prose, and reviewer assertions are not independent behavioral evidence. No implementation access, runtime execution, instrumentation, or runtime tests were used. No provenance hash is asserted.
