<!-- Trusted provenance: F-937e67ed8dba; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-937e67ed8dba

## Purpose

F-937e67ed8dba describes a state-mutating routine that performs indirect calls, calculated-address memory accesses, global updates, and an unconditional terminal loop.

**Established static behavior:** no ordinary return path is represented. If execution reaches the terminal loop and all subsequent calls and accesses complete, execution continues indefinitely.

**Inferred intent:** repeated clearing and narrow writes could implement initialization or control operations. No device, protocol, subsystem, or object model is established.

This contract describes the supplied static representation. It does not establish that every represented operation is reachable at runtime or that the displayed arguments capture the complete entry convention.

## Interface

### Explicit inputs

| Position | Represented width or form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit reference in the represented body. |
| Second | 32-bit opaque value | No explicit reference in the represented body. |
| Third | Address represented through 32-bit calculations, with a 16-bit pointee | Used for writes, numeric address calculations, and call arguments. |
| Fourth | 16-bit opaque value | Supplies early halfword-write payloads. |

**P** denotes the third input’s numeric address. **V** denotes the fourth input’s 16-bit value. These are contract labels, not source identifiers.

The third input is not established to reference an array, record, string, or allocated buffer. Multiplying P scales its numeric address, not an element index.

The first two inputs are not proven irrelevant to the actual machine interface. Unresolved dependencies and an incompletely represented calling convention may expose additional entry state.

### Implicit inputs and dependency results

The representation also consumes:

- An incoming return-link value used to calculate the first indirect-call target.
- An incoming 8-bit write payload.
- An incoming 32-bit value used in a shifted call argument.
- Secondary machine outputs from dependencies, some subsequently interpreted as addresses.

Dependency results appear as 32-bit quantities, combined 64-bit quantities, and secondary outputs. These forms do not establish a uniform language-level calling convention.

### Outputs, ownership, and preconditions

No normal completion or returned result is represented. Observable outputs consist of memory accesses, global updates, dependency interactions, and persistent execution.

No allocation, release, ownership transfer, or lifetime-management operation is directly identifiable. Dependency behavior is unknown; neither ownership nor preservation of referenced storage is guaranteed.

A reached execution prefix can complete only if its indirect targets are callable and its accesses are supported at their required widths and addresses. The routine does not explicitly check nullness, alignment, bounds, capacity, or dependency status.

## Behavior

### Widths, address arithmetic, and layout

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. A **byte**, **halfword**, and **word** mean 8, 16, and 32 bits respectively. Offsets are byte offsets.

A narrow write retains the low bits appropriate to its width. Extracting the upper half of a 64-bit dependency result selects bits 32–63; it does not depend on memory endianness.

An explicitly unsigned-byte memory read establishes a value in 0–255. Its widened numeric value plus 17 therefore selects an address in 17–272.

**That range does not apply unconditionally to state E.** Its declaration, storage width, and signedness are absent. Conversion of a state E read to an unsigned 32-bit quantity establishes the converted result’s width, not an eight-bit source load or zero-extension from eight bits.

Numerical examples involving 32-bit addresses use a conditional bit-vector interpretation: shifts, products, and additions are reduced modulo \(2^{32}\). This interpretation does not establish portable signed arithmetic or resolve architecture-specific faults. State E’s unconverted address-forming expression additionally depends on its missing declared type and promotion rules.

Access offsets and scales establish address relationships only. They do not establish record boundaries, allocation sizes, or field meanings.

### Entry preparation and argument-related writes

Indirect calls precede the argument-related writes. The first target depends on the incoming return link plus a fixed offset. Later targets are calculated from represented code-location values and fixed offsets. Similar call shapes do not establish shared callee identity.

Preparatory call groups repeatedly obtain a result and later pass that result shifted left by two. Another group writes the incoming byte at the result shifted left by three, then passes that result shifted left by fourteen as two arguments.

Calls before the argument-related writes receive doubled forms of P and an incoming 32-bit value shifted left by four. The represented argument-derived address is retained across these calls.

The ensuing halfword-write trace is:

1. V at \(2P\).
2. The low sixteen bits of \(P\times2^{15}\) at P.
3. Eight ordered pairs, each writing first at \(128P\), then at \(64P\).

| Pair | Payload at \(128P\) | Payload at \(64P\) |
|---|---|---|
| 1 | V | Low sixteen bits of \(P\times2^{15}\) |
| 2–4 | V | Low sixteen bits of \(128P\) |
| 5–8 | Zero | Low sixteen bits of \(128P\) |

Repeated accesses remain separate, including when calculated addresses alias.

### State A and repeated clearing

**State A** is represented as a 32-bit global. Three reads occur before its associated clearing writes:

- The first value is retained for the last four destinations.
- The second supplies a retained destination scaled by 32.
- The third supplies the first destination, scaled by 64.

Six zero-valued halfword writes follow in this order:

| Write | Destination |
|---|---|
| 1 | Third state A value multiplied by 64 |
| 2 | Second state A value multiplied by 32 |
| 3 | First state A value multiplied by \(2^{20}\) |
| 4 | First state A value multiplied by \(2^{19}\) |
| 5 | First state A value multiplied by \(2^{20}\) |
| 6 | First state A value multiplied by \(2^{19}\) |

There is no intervening dependency call between these three reads. Nevertheless, the representation does not justify replacing them with one access: mutable or read-sensitive storage could distinguish them.

**State B** is then cleared and is cleared repeatedly in later regions. Its storage width and physical overlap with other symbols are unresolved.

### Further halfword-access regions

Later dependency results supply bases, often through the upper 32-bit portion of a combined result followed by a left shift of sixteen. Destinations include:

- Twice a base and the base itself.
- A base plus its low 24 bits shifted right by fourteen.
- A base multiplied by 256, with or without an added dependency result.
- Addresses derived from masked or shifted portions of earlier bases.

Payloads include zero, truncated shifts, and retained prior values. Writes to the same calculated destination may carry different payloads and occur on opposite sides of calls.

Some represented address bases become zero through arithmetic before use. The corresponding accesses are not skipped; under the stated bit-vector interpretation, they access numeric address zero.

A later direct dependency result supplies a base for zero-valued halfword writes at twice that base and at the base. Four subsequent secondary-result sequences also supply bases. Each of the first three receives two such write pairs; the fourth receives one pair.

### Calculated byte selectors and word-access regions

A large later region interleaves calls with explicit unsigned-byte selector reads and one-byte writes at selector plus 17. These particular destinations lie in 17–272; their validity is not established.

Selector-read addresses frequently have the form of a calculated quantity multiplied by 1024, plus one. Other accesses use different scales, including two, four, sixteen, 32, 64, 128, 2048, and larger powers of two. These scales are not interchangeable.

Payloads include zero, low bytes of word reads, shifted dependency results, and values shifted right unsigned by 22. Repeated selector reads remain fresh accesses even when their address expressions match.

Word destinations frequently use a calculated base plus 20. Relationships also include:

- Word reads at offsets zero and four from a calculated base.
- Passing an address twelve bytes beyond a base to dependencies.
- Direct byte writes at offsets one, seventeen, and 28.
- Writing 8 and subsequently 5 at the same retained base-plus-17 destination, with calls between the writes.

A selector-based destination is distinct from a direct base-plus-offset destination, even when their numerical addresses happen to coincide.

### State C: clears and three distinct snapshots

**State C** is consumed as a 32-bit quantity. Its earlier clears do not establish the values of later reads.

An early assignment clears state C. Much later, after a calculated word store and before further calls, its **first represented read** captures a snapshot. A subsequent word store uses this retained snapshot shifted left by five as its payload at a dependency-derived address plus 20.

State C is later cleared again. Calls follow, then a direct zero-valued word store occurs at a calculated address plus 20. **After that store**, the **second snapshot** is read and retained across further calls. It supplies:

- A low-byte payload for a destination formed using a fresh state E read.
- A later byte payload formed by unsigned right shift by 22.
- Call arguments including a left shift by two and an unsigned right shift by six.

After additional calls, a word read based on retained state E information and a direct word store precede the **third, fresh state C read**. That third value is multiplied by \(2^{25}\) to form a retained destination basis. Calls intervene before a word is written at that basis plus 20.

The first snapshot supplies a word payload; the second supplies byte payloads and call arguments; the third supplies an address. None may be replaced by an earlier clear or another snapshot without additional preservation evidence.

### State E: unresolved source type, distinct uses

**State E** names a represented global access whose storage width and signedness are **documented_only**. It is not established to be byte-valued. Its three reads have different timing and conversion behavior.

| Read | Address-forming use | Additional retained use |
|---|---|---|
| First | Explicitly converted to unsigned 32 bits; the converted value plus 17 selects a zero-byte destination. | The converted value supplies call arguments and a later calculated unsigned-byte read at twice that value plus one. |
| Second | Used directly, without the explicit unsigned-32 conversion shown for the other reads, in an address expression adding 17. | Selects the destination for the low byte of state C’s second snapshot. |
| Third | Explicitly converted to unsigned 32 bits; the converted value plus 17 selects a byte destination. | The converted value is retained and later multiplied by 64 for a word-read address. |

The first read occurs within the large byte-write region. The second follows state C’s second snapshot and intervening calls. The third follows further calls and selects the destination for the low byte of that same state C snapshot shifted right unsigned by 22.

The calculated unsigned-byte read at twice the first converted state E value plus one is **not** another global state E read. That calculated load has an established 0–255 result even though its address basis does not.

After the third global read, further calls precede a word read at 64 times its retained converted value. The resulting word becomes both payload and address data: it is written at four times its own value plus 20. It later also supplies the word store whose destination comes from state C’s third snapshot.

The two explicit unsigned-32 conversions do not establish whether their source values were narrow, wide, signed, or unsigned. The second read’s direct arithmetic cannot be assigned the same conversion semantics without the missing declaration. No global state E destination is unconditionally restricted to 17–272.

### Reads at numeric address 68

A represented 32-bit global at numeric address 68 is read separately:

1. After the direct byte write of 8 at a retained base plus 17, supplying a call argument.
2. After intervening calls and the write of 5 at that same retained destination, supplying another argument.
3. Much later, supplying a word payload at eight times a dependency result plus 20.

Calls then precede a further word read at **a calculated offset plus 68**. The offset is the relevant result masked to its low thirty bits, then shifted right by twenty, giving 0–1023.

An offset of zero makes this another access at address 68, not reuse of an earlier result.

### State D and terminal execution

**State D** receives an unsigned 32-bit dependency result shifted right by eighteen. The assigned numeric value is in 0–16383. Subsequent calls consume the retained derived value and transformations of it; this does not establish global preservation or state D’s storage declaration.

Before the terminal loop, a dependency result is shifted left by two. An explicit unsigned-byte selector is read from numeric address one, and the low byte of the shifted result is written at selector plus 17.

Each iteration contains calls, a fresh unsigned-byte selector read from address one, and another selected byte write. The first loop write uses the retained initial shifted result shifted right unsigned by 22 and truncated to eight bits. Before the next iteration, its retained payload basis becomes zero. Later iterations consequently write zero while calls and selector reads continue.

A loop-head call uses the previously captured selector. The fresh selector read later in that iteration chooses its write destination and remains available for the next iteration. Another shifted-result argument is refreshed each iteration.

No loop exit is represented.

## Side effects

Direct effects include byte, halfword, and word writes; calculated memory reads; global updates; and indirect calls. State E’s global-read access width remains unresolved despite its use in byte-write address calculations.

Access order is significant. Equal final ordinary-memory contents do not justify removing repeated writes, merging global reads, or moving accesses across calls. Where an expression contains multiple memory reads without an explicit sequencing boundary, their exact hardware order is not established.

Dependencies may modify globals, calculated destinations, allocations, or memory mappings. Retained values remain distinct from fresh reads.

No routine-defined error result, rollback, retry, or recovery path is represented. A dependency that does not return, or an access that cannot complete, can prevent all later effects. Architectural trap and exception behavior is unresolved.

Atomicity, volatility, synchronization, interrupt interaction, and reentrancy are **documented_only**.

## Dependencies

Only F-937e67ed8dba has an established identity in the supplied dependency map. The following are document-local opaque references, not verified callee identities:

| Reference | Established interaction | Unknown contract |
|---|---|---|
| F-U001 | Initial return-link-derived indirect call. | Entry convention, implicit inputs, results, effects, ownership, and completion. |
| F-U002 | Subsequent indirect-call set consuming numeric values, calculated addresses, shifts, zeroes, and result portions. | Individual identities, target aliasing, calling conventions, memory effects, failures, and preservation. |

F-U002 denotes a set of unresolved calls, not one shared function. Repeated target-calculation patterns do not establish interchangeable behavior.

## Acceptance examples

These are conditional static consequences, not executed tests. Each assumes its region is reached and all prerequisite operations complete.

1. **Argument-write order.** The write of V at \(2P\) precedes the write at P and the eight ordered pairs. For P equal to zero, the destinations alias address zero, but the separate accesses remain.

2. **Halfword truncation.** The low sixteen bits of \(P\times2^{15}\) equal 32768 for odd P and zero for even P. This does not establish address validity.

3. **State A freshness.** If its three reads yield 1, 2, and 3, the clearing destinations are 192, 64, 1048576, 524288, 1048576, and 524288.

4. **Explicit unsigned-byte selector.** A selector load returning 255 selects address 272. This conclusion applies to an explicitly unsigned-byte load, not automatically to a state E read.

5. **Potential wider state E value.** If state E’s unresolved declaration permits a value whose explicit unsigned-32 conversion is 300, its first converted destination is 317 under the stated arithmetic interpretation. If the third conversion also yields 300, its retained word-read address is 19200. Restricting either converted value to eight bits would change these consequences without evidence.

6. **Direct state E arithmetic.** If its second read supplies the numeric value 300 and its actual type and arithmetic rules make adding 17 yield 317, the low-byte state C payload is written at 317. This example does not establish that the missing declaration permits 300 or that all direct uses have unsigned-32 semantics.

7. **State C retention.** A first snapshot of 3 supplies a later word payload of 96 despite subsequent global changes. A second snapshot of 4194305 supplies 1 for both described byte payloads.

8. **Third state C snapshot.** A third read of 2 supplies destination 67108884 for the later word store under 32-bit arithmetic, independently of the earlier snapshots.

9. **State E rereads.** If its second direct address calculation yields 24 and its third converted value is 9, the corresponding byte destinations are 24 and 26. The later word read uses address 576 even if state E changes afterward.

10. **Address-68 freshness and terminal persistence.** Distinct values from successive reads at 68 remain distinct call inputs or payloads. After the first terminal-loop iteration, zero payloads do not terminate calls or selector reads. Failure of a preceding operation provides no guarantee of later effects or rollback.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, complete implicit entry state, and reliability of the represented function boundary.
- Indirect callee identities, result conventions, ownership behavior, and preservation guarantees.
- State E’s declaration, storage width, signedness, source-load extension, and the promotion rules governing its direct address expression.
- Other unresolved global storage widths, physical overlap, and aliasing with calculated accesses.
- Memory map, endianness, alignment requirements, and accessibility of low numeric addresses.
- Whether accesses involve ordinary memory, read-sensitive storage, mapped controls, or imperfect static recovery.
- Architectural overflow, fault, exception, and synchronization semantics.
- Runtime reachability and subsystem-specific purpose.

These gaps do not justify invented validation, byte-range assumptions for state E, constant global values, or dependency preservation.

## Evidence

Established behavior is grounded in the supplied static representation’s explicit access widths, arithmetic relationships, separate global reads, retained values, intervening calls, and unconditional loop.

Explicit unsigned-byte loads support the 0–255 selector range. State E’s global reads lack an equivalent explicit load type: two uses show unsigned-32 conversion, while another forms an address directly. No supplied declaration independently establishes an eight-bit unsigned state E.

Warnings concerning removed unreachable regions and overlapping global symbols limit completeness and storage-boundary confidence; they do not establish additional behavior.

Initialization or control purpose is inferred intent only. Dependency, ABI, and memory-map contracts remain unknown.

No runtime tests have been performed. Acceptance examples express conditional arithmetic and ordering consequences, not execution observations.
