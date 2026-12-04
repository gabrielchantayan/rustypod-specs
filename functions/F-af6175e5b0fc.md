<!-- Trusted provenance: F-af6175e5b0fc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-af6175e5b0fc

## Purpose

F-af6175e5b0fc performs an ordered finite sequence of indirect calls and memory accesses, then enters an unconditional loop containing further calls, selector reads, and byte writes. The supplied representation contains no reachable normal return.

Initialization or reset activity is **inferred intent**. Repeated zero stores support that interpretation but do not establish a device, protocol, object model, or completion condition.

This contract distinguishes visible accesses from assumptions about their environment. In particular, separate shared-memory reads remain separate even when an earlier write assigned zero. Unknown dependencies are not assumed to preserve shared state.

## Interface

### Explicit arguments

| Position | Represented width or interpretation | Visible use |
|---|---|---|
| First | 32-bit opaque value | No explicit use |
| Second | 32-bit opaque value | No explicit use |
| Third | Pointer represented as addressing a signed 16-bit quantity | Direct halfword destination and numeric input to address calculations |
| Fourth | 16-bit opaque value | Payload for initial halfword stores |

The third argument is not treated as a conventional bounded array. Its numeric address is multiplied by factors including 2, 64, and 128. A single writable halfword at the argument address is insufficient.

The original halfword at that address is not explicitly read before being overwritten.

### Additional entry-state dependencies

The visible behavior also consumes:

- Incoming link-related state determining the first indirect target.
- An incoming 32-bit register value used in the first call.
- An incoming signed 16-bit register value used in initial stores.
- Shared state and fixed-address memory.
- Primary, paired, and secondary register outputs from indirect calls.

These dependencies do not establish an intentional public calling convention.

### Outputs, termination, and preconditions

There is no represented return value or explicit error channel.

If every dependency returns and every required access succeeds, execution reaches the terminal loop and never returns normally. Dependency nonreturn, faults, and nonlocal transfers remain unresolved.

Following the represented path requires executable indirect targets and accessible memory for every indicated width. Alignment, instruction-state conventions, and address-space mapping must also be satisfied. No visible checks enforce these conditions. Low addresses, including zero, are used without rejection.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and paired 64-bit results.

Byte and halfword stores retain the low 8 and 16 bits respectively. Paired results supply separate low and high 32-bit components; they do not establish an eight-byte memory layout.

Address scaling operates on numeric addresses, not array indices. Explicit unsigned right shifts are logical. Extracting the low 24 bits and shifting right 14 produces a numeric offset, not a memory lookup.

Signed left shifts, signed multiplication overflow, and conversions between numeric values and addresses are **documented_only** where the target arithmetic model is not established. Conditional examples using wrapping arithmetic require an independently established 32-bit model.

Under that model, shifting a word left 16 bits produces a zero low halfword. Several later halfword payloads consequently become zero, but their stores remain observable.

### Initial calls and argument-derived stores

Four indirect calls precede the first direct store:

- The first receives twice the third argument’s numeric address and the hidden 32-bit entry value shifted left four bits.
- The second shows no explicit arguments.
- The third receives the doubled argument address in both shown positions.
- The fourth shows no explicit arguments.

After they return, the initial halfword write trace is:

1. The fourth argument at twice the third argument’s address.
2. The hidden signed halfword shifted left five bits, narrowed to 16 bits, at the third argument’s address.
3. Four alternating pairs at 128 times and 64 times that address. The first destination receives the fourth argument throughout. The second receives the shifted hidden halfword in the first pair and the low halfword of the argument address shifted left seven bits in the remaining three pairs.
4. Four further alternating pairs at those same destinations. The first destination receives zero; the second receives the same narrowed address-derived payload.

These are separate writes, not merely final-state requirements.

### Shared-state identities

The following neutral labels identify distinct represented locations. They do not assert physical disjointness; the supplied data warns of overlapping shared symbols, and computed addresses may alias them.

| Label | Established access role |
|---|---|
| **Address source** | Three early 32-bit reads supplying scaled halfword destinations |
| **Clear location** | Five explicit zero assignments before later phases |
| **Staging location** | Two zero assignments and three later reads with different uses |
| **Shared selector** | Three separate symbol reads used for byte destinations and subsequent calculations |
| **Fixed word** | 32-bit storage at numeric address 68, read at three distinct points |
| **Result destination** | Receives a dependency result logically shifted right 18 bits |

The address source and fixed word have explicit word-width accesses. The staging location is consumed as a 32-bit arithmetic value and assigned zero. The result destination receives a 32-bit shifted result. The exact storage widths of other shared-symbol assignments and of the shared selector are not established by the supplied declarations. In particular, casts to unsigned 32 bits do not independently establish the selector’s storage width.

The shared selector is not automatically identified with the separately visible unsigned-byte selector at numeric address 1.

### Three early address-source reads

After the argument-derived stores, the address source is read three times, with distinct uses:

1. The first read captures a value retained for four later large-multiplier destinations.
2. The second read forms and retains the destination equal to 32 times that read value.
3. The third read forms the destination equal to 64 times that read value.

The six following halfword zero stores occur in this order:

| Store | Destination |
|---|---|
| First | 64 times the **third** read value |
| Second | 32 times the **second** read value |
| Third | 1,048,576 times the **first** read value |
| Fourth | 524,288 times the **first** read value |
| Fifth | 1,048,576 times the **first** read value |
| Sixth | 524,288 times the **first** read value |

Thus, the multiplier-32 address is prepared before the multiplier-64 access, but the multiplier-64 store executes first. The four large-multiplier stores reuse the first captured value; they do not reread the shared location.

These accesses must not be replaced by a single shared snapshot without independently established memory-access semantics.

### Clear location and result-processing phases

The clear location receives five visible zero assignments:

1. Immediately after the six address-source-derived stores, before a four-zero-argument call.
2. After the next four indirect calls, before another four-zero-argument call.
3. After scalar-result forwarding, before the paired-result chain leading to derived-address halfword writes.
4. After the extended derived-address halfword phase, before calls whose arguments are calculated from explicitly zeroed quantities.
5. After the subsequent zero-address halfword stores, before the primary- and secondary-output-address phases.

No explicit read of the clear location is shown. These assignments do not guarantee that it remains zero across calls.

The intervening dependency chains consume returned words both unshifted and shifted, forward paired low and high words, and use high words shifted by 2, 16, or 19 bits. Ignored results do not imply absent side effects.

### Derived-address halfword effects

The middle phase repeatedly derives addresses from dependency outputs, often by shifting a high result word left 16 bits. Halfword destinations include:

- Twice a derived address.
- The derived address itself.
- That address plus its low 24 bits logically shifted right 14.
- 256 times a derived address.
- That last scaled address plus a dependency-produced displacement.

Payloads include zero, retained earlier halfwords, narrowed shifted addresses, and selected high-bit fields. Payload width and destination width remain distinct.

Later writes use an address extracted from low address bits, another address’s high halfword scaled by 8,388,608 or 4,194,304, and repeated address/doubled-address pairs.

A following phase explicitly zeroes its address-generating quantities. It performs twelve halfword zero stores whose represented destinations are all address zero. Calls between the zero assignments and those stores do not explicitly replace the retained quantities.

Subsequent dependency outputs supply further halfword destinations. One primary output receives a doubled-address/store-at-address pair. Three secondary outputs each receive two such pairs; a fourth receives one pair. A primary-return-only dependency model is therefore insufficient.

### Byte routing and word accesses

Before byte routing begins, the staging location is explicitly assigned zero.

The routing phase repeatedly loads an unsigned byte and uses its zero-extended value plus 17 as a byte-store destination. Such destinations range from decimal 17 through 272. This is byte-to-address routing, not an established pointer-table format.

Selector source addresses vary: they include scaled dependency outputs, previously captured selectors, and descriptor-derived quantities. Some are reread after calls. A later store may therefore select a different destination.

Payloads include low bytes of shifted results, low bytes of loaded words, zero, and fields extracted by logical right shifts. Word destinations frequently have numeric displacement 20 from scaled values. Other accesses use displacements including 1, 4, 8, 12, 17, and 28. These offsets do not establish named structure fields.

Descriptor-like accesses load words at a base and four bytes beyond it, then pass the address twelve bytes beyond the base to dependencies. A record-processing interpretation is inferred; bounds, validity, and ownership are unknown.

Two occasions write a captured byte to displacement 17 and then displacement 1 from a computed base. Another location receives byte value 8, then value 5 after intervening calls.

### Shared-selector, staging, and fixed-word chronology

The following chronology preserves the visible captures and rereads within the finite prefix.

**First shared-selector read.** During the routing sequence, the shared selector is captured as an unsigned 32-bit value. Zero is stored at that captured value plus 17. The capture also supplies later call arguments, including a left shift by two bits. A subsequent unsigned-byte read at twice that captured value plus 1 is a different access, not a second read of the shared symbol.

**First staging read.** Later, after another result-derived word store, the staging location is captured. Intervening calls occur before its captured value shifted left five bits is written as a word at a dependency-derived destination with displacement 20. This payload uses the capture, not a fresh staging read. Its earlier zero assignment does not justify replacing the capture with zero.

**First and second fixed-word reads.** Still later, after a byte location receives 8, the fixed word at address 68 is read for an indirect-call argument. After intervening calls, the byte location receives 5, and the fixed word is read again for another call argument. The second argument uses the second read, not the first capture.

**Second staging clear and second staging read.** After further descriptor routing and calls, the staging location is assigned zero again. Five calls follow, then a dependency-derived word destination is cleared. Only after that store is the staging location read and captured again. This second capture persists across subsequent calls.

**Second shared-selector read.** After those calls produce a paired result, the shared selector is read afresh. Its current value plus 17 receives the low byte of the second staging capture. Dependencies also receive transformations of that staging capture, including a left shift by two and a logical right shift by six.

**Third shared-selector read.** After additional calls, the shared selector is read again and captured as unsigned 32 bits. Its value plus 17 receives the low byte of the second staging capture logically shifted right 22 bits. The destination must use this third selector read, not the second.

After further calls, a word is loaded at 64 times the third selector capture. That loaded word is then stored at four times its own numeric value plus 20.

**Third staging read.** Immediately after that word store, the staging location is read again. Its current value multiplied by 33,554,432 determines a destination base retained across calls. The previously loaded word is subsequently stored at that retained base plus 20. This read is independent of the second staging capture.

**Third fixed-word read.** Later, address 68 is read again as a word-store payload. Its destination is eight times a current dependency-produced word plus 20.

A separate later access loads a word at address 68 plus an extracted offset and forwards that word to another destination. The offset is the current result’s low 30 bits shifted right 20, ranging from 0 through 1,023. This is not interchangeable with the third fixed-word read, although its address coincides when the offset is zero.

### Result destination and low-address selectors

Near the end of the finite prefix, a returned unsigned word is logically shifted right 18 bits. The result is assigned to the result destination and retained for call arguments. The visible body does not reread that destination.

A later argument logically shifts the retained value right another 19 bits. Since the original input is 32 bits, that argument is zero. This conclusion does not rely on the destination remaining unchanged.

Two unsigned-byte reads at address 1 occur across intervening calls, each followed by a zero byte store at the newly selected value plus 17. The second selector is retained and later written as a word through a destination derived from a secondary output register.

Another returned word is independently shifted right 18 bits later. That calculation is not another assignment to the result destination.

### Terminal loop

Before loop entry, a returned word shifted left two bits becomes the current value. An unsigned byte is read from address 1, and the current value’s low byte is stored at the selector plus 17.

Each iteration then:

- Makes five indirect calls, with the first receiving the current value and the preceding selector shifted left 18 bits.
- Rereads the unsigned byte at address 1.
- Writes an extracted byte to that freshly selected value plus 17.
- Makes five further indirect calls.
- Uses the last returned word shifted left two bits as the next current value.

For the first iteration, the extracted byte is the low byte of the initial current value logically shifted right 22 bits. Its retained source is then explicitly zeroed. Later iterations write zero at their freshly selected destinations, while call arguments continue to depend on new results.

There is no visible exit condition.

## Side effects

Direct effects include byte, halfword, and word writes; shared-state reads and assignments; low-address accesses; and calls through unresolved targets.

Call/access order and repeated operations matter. Neither repeated stores nor separate reads may be collapsed solely because ordinary final memory contents would match. Exact machine ordering among multiple reads inside a single compound expression remains **documented_only**.

No allocation, release, reference-count operation, or ownership transfer is identifiable from direct operations. Dependencies receive addresses, but retention, mutation, allocation, and release behavior are unknown.

No validation branch, rollback, error return, or recovery handler is visible. Failure may leave all preceding effects in place. Atomicity, synchronization, reentrancy, and interrupt behavior are unresolved.

## Dependencies

The only supplied opaque function mapping identifies F-af6175e5b0fc itself. No opaque IDs are supplied for its indirect targets; their identities are **documented_only** rather than invented.

All visible calls are indirect. The first target depends on incoming link-related state; later targets use represented numeric calculations. Shown interfaces vary and consume scalar words, paired results, and secondary register outputs.

Complete calling conventions, global preservation, memory ownership, failure behavior, and target equivalence are unknown. Similar target calculations do not independently establish identical callees.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Distinct early reads

If the three address-source reads produce 1, 2, and 3 respectively, and all accesses are permitted, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Using one value for all six destinations disagrees with the visible dependencies.

### Halfword payload

If the fourth argument is hexadecimal BEEF, its initial payload stores write that 16-bit value, not an eight-bit truncation or a 32-bit extension. Byte order remains target-dependent.

### Staging capture versus reread

If the first staging read produces 3 and dependencies subsequently change the location to 7, the later shifted payload based on that capture is 96. Conversely, the second and third staging reads must access the then-current location; neither may reuse 3 or assume zero from a prior clear.

### Shared-selector changes

If the second shared-selector read produces 3 and the third produces 9, the corresponding byte destinations are 20 and 26. The second staging capture supplies both payload transformations, but does not freeze the selector.

### Fixed-word changes

If address 68 yields different values at its first two reads, the corresponding call arguments use those respective values. The later word-store payload requires a third read rather than reuse of either earlier value.

### Low-address failure

If execution reaches the zero-address halfword phase where address zero is unwritable, no successful continuation or normal error result is specified. Earlier effects may already have occurred.

### Loop transition

If the initial shifted current value is hexadecimal 00400000, the first loop extraction writes byte 1. Later iterations write zero from the explicitly cleared payload source, while rereading address 1 and processing new call results.

### Nontermination

If all calls return and accesses succeed, eventual normal return disagrees with the visible control flow.

## Uncertainties

The following remain **documented_only**:

- Intended subsystem and API meaning.
- Accuracy of the recovered function boundary and explicit interface.
- Meaning of hidden entry registers and unresolved output registers.
- Indirect dependency identities and complete contracts.
- Signed arithmetic, pointer conversion, endianness, and alignment rules.
- Shared-symbol widths where not explicit, physical overlap, and aliasing.
- Volatile, device-memory, concurrent-update, and access-coalescing semantics.
- Exact read order within compound expressions.
- Dependency failure, nonlocal transfer, retention, and release behavior.
- Fidelity of low-address operations and completeness of omitted regions.

These unknowns do not justify merging the documented reads, substituting earlier clears, or replacing the terminal loop with a returning initializer.

## Evidence

**Established static evidence:** explicit argument widths; hidden entry dependencies; ordered indirect calls; three distinct early address-source reads; five clear-location assignments; staging clear/read chronology; three shared-selector reads; three fixed-word reads and a separate offset-derived read; narrowed stores; secondary-output addressing; and the unconditional terminal loop.

**Inferred intent:** initialization or reset activity, descriptor processing, and possible interaction with specialized memory.

**Unverified:** runtime behavior, dependency contracts, address validity, target ABI, and equivalence to original machine execution.

No runtime tests, external dependency resolution, or implementation access beyond the supplied representation have been performed.
