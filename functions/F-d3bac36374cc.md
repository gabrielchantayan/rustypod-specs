<!-- Trusted provenance: F-d3bac36374cc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d3bac36374cc

## Purpose

F-d3bac36374cc performs a dependency-driven sequence of memory updates and then enters an unconditional repeating tail. Its visible effects include byte-selected writes, 32-bit word propagation, fixed-address accesses, extraction of result halves, and exposure of a stack-resident slot to dependencies.

No application-level purpose is established. Repeated offsets suggest structured state manipulation, but do not establish an object format, allocator, parser, device protocol, or ownership model.

This contract describes the supplied static representation. It does not repair suspicious accesses or assume missing dependency behavior. Control-flow recovery warnings limit conclusions about the original operation.

If execution reaches the repeating tail, all subsequent calls return normally, and all accesses succeed, the represented operation does not return.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First input | 32 bits | No explicit use shown. |
| Second input | 32 bits | Passed to the first indirect dependency call. |
| Third input | Unsigned 32 bits | Logically shifted right by four for a call argument; also multiplied by 1,048,576 for byte-load addressing. |

The first input’s lack of visible use does not establish its irrelevance under an incompletely recovered calling convention.

### Additional incoming state

Execution also consumes:

- An incoming return-address-related value used to calculate the first call target by adding 4,094.
- An additional incoming register value, stored as a 32-bit word early in execution.
- Incoming stack-resident values used in later byte writes.
- Secondary dependency results, separately from primary results.
- Represented 64-bit dependency results whose low and high 32-bit halves are consumed independently.
- Existing memory at fixed and calculated addresses.

The three explicit inputs therefore do not determine execution by themselves.

### Outputs and errors

No return value or normal completion path is established. The representation declares no result and ends in an unconditional loop.

No validation, success status, explicit failure status, cancellation mechanism, or rollback is visible. Invalid memory, invalid call targets, exceptions, nonlocal transfers, and dependency termination behavior have no established handling contract.

### Execution preconditions

Successful traversal of the represented path requires callable dependency targets, compatible calling conventions, valid accesses of the required widths, and meaningful additional incoming state. Any actual alignment requirements must also be satisfied.

Low addresses are actively accessed. An environment that ordinarily leaves them unmapped cannot be assumed suitable. These requirements are environmental preconditions, not conditions checked by the operation.

## Behavior

### Widths, arithmetic, and layout

Explicit unsigned byte loads yield values from 0 through 255. Byte stores retain the low eight bits. Explicit word accesses are 32 bits.

Unsigned 32-bit arithmetic uses its represented width: left shifts and multiplication do not retain arbitrarily wide results. Expressions represented with signed multiplication or signed left shifts do not independently establish overflow semantics. Conclusions that require truncating machine arithmetic are identified accordingly.

The following offsets describe access patterns, not a proven common structure:

| Location | Direct effect |
|---|---|
| Calculated address plus 1 | Byte load or byte store. |
| Unsigned byte value plus 17 | Byte write at an address from 17 through 272. |
| Calculated base plus 20 | Repeated 32-bit propagation or clearing. |
| Calculated base plus 36 | 32-bit self-value store or zero store. |
| Calculated base plus 52 | 32-bit shifted-result or high-result-half store. |
| Calculated base plus 116 | Explicitly typed 32-bit reads and writes. |
| Derived small address plus 3 | Separate byte write using a shifted byte-valued result. |
| Later derived base plus 28 | Separate byte write using a shifted result’s low byte. |

Calculated regions may overlap. Equal offsets do not prove equal object types, and different formulas do not prove distinct addresses.

Fixed-address accesses require separate treatment:

- Address 1 is explicitly byte-valued.
- The zero write at address 42 uses an overlapping symbol of unknown declared width.
- The value obtained at address 60 is converted to an unsigned 32-bit retained value; the underlying symbol’s access width and signedness are unavailable.
- The value obtained at address 116 is narrowed to a byte. Its underlying access width is **not established**. This differs from explicitly typed 32-bit accesses at calculated bases plus 116.

### Initial calls and word propagation

The first visible action is an indirect call receiving the second explicit input. More dependency calls precede the first direct memory write.

The early word effects occur in this order, with dependency calls separating the relevant stages:

1. A dependency result, scaled by four and offset by 20, selects a 32-bit destination for the additional incoming register value.
2. Another result, scaled by sixteen and offset by 20, selects a destination receiving four times that result.
3. A call receives that four-times value in three argument positions and the third explicit input logically shifted right by four in another position.
4. A later result, scaled by four and offset by 20, selects a destination receiving the retained four-times value.

Calls are observable boundaries. Their memory effects cannot be discarded or assumed absent.

### Two-stage byte addressing and early clears

The third explicit input contributes to an unsigned 32-bit address calculation: multiplication by 1,048,576, followed by addition of one. A byte loaded there selects a second address by addition of 17. The second address receives the low byte of a dependency result shifted left by two.

This is byte-selected addressing, not a pointer-width dereference.

The same dependency result is masked to its low thirty bits and shifted right by two. A byte loaded one beyond that transformed value selects a destination that is cleared. After intervening calls, execution writes zero to the overlapping symbol at address 42 and performs another selected clear. The selector byte is loaded again; the second clear need not target the first clear’s address.

An intermediate undergoes a two-bit left shift and subsequently two twenty-bit left shifts. Under truncating 32-bit machine arithmetic, the value supplied after the second twenty-bit shift is zero. An unlimited-width interpretation would be inconsistent with that assumption.

### Fixed-address state and narrowed word copies

The byte at address 1 is loaded and retained as an unsigned component. Execution clears the byte seventeen beyond that component.

After dependency calls, an explicitly typed 32-bit word at the retained component plus 116 is read. Its low byte is written at that component plus one. This uses the retained component, not a fresh read of address 1.

Related operations use a dependency result scaled by four as a retained base. A 32-bit read at base plus 116 supplies a byte write at base plus one. The read-and-narrow operation is repeated after intervening calls. It is a fresh word read on each occurrence, not necessarily a repeated write of one retained word value.

Later, the overlapping fixed-address symbol at address 116 is read and narrowed to a byte written at address 1. The representation does not establish that this fixed-address read is 32 bits.

Subsequent clears repeatedly obtain the current byte at address 1 and clear the byte seventeen beyond it. Dependencies may change the selector between occurrences.

### Scaled-base updates and intermediate overwrites

The middle region includes zero stores and scaled-value stores at offset 20 from four-times and sixteen-times dependency-derived bases.

Further effects use bases scaled by eight, sixteen, thirty-two, sixty-four, and 128:

- A byte at a four-times base plus 17 receives the low byte of an eight-times base.
- A byte at the eight-times base plus 13 receives one retained byte and later a different narrowed value.
- A mask-and-shift-derived small address plus 17 receives another byte.
- A retained address formed by multiplication by 1,048,576, plus one, receives repeated narrowed base values.

For each scale of sixteen, thirty-two, sixty-four, and 128, a word at the scaled base plus 52 first receives a primary dependency result shifted left by two. After intervening calls, the same retained destination receives a later result’s high 32-bit half. These are distinct writes; the initial value must not be eliminated merely because a later write replaces it.

The multiplier-derived byte address in this region uses an earlier value visibly set to zero. Its repeated byte writes therefore target address 1 under the represented arithmetic. This does not eliminate intervening writes by dependencies.

Another offset-20 destination receives a retained value and is later cleared after calls. Subsequent paired stores write a calculated base into its own offset-36 word and a shifted retained value into its offset-20 word. A similar pair uses a smaller base obtained by masking thirty bits and shifting right by twenty.

A visible branch tests whether the low thirty bits of a represented 64-bit dependency result are nonzero. On the nonzero branch, a retained argument-producing value becomes zero because the assigned expression shifts an already-zero value by ten. Otherwise, that retained value remains available. A later call consumes it logically shifted right by five.

### Selected region, direct small-address write, and stack state

An unsigned retained value is masked to eleven bits and shifted left by sixteen to select a region. Three explicit 32-bit reads occur in order:

1. Region plus 8.
2. Region plus 16.
3. Region plus 0.

They are separate accesses, not an atomic snapshot.

The offset-0 word is multiplied by 1,024 to form another byte-load address component. A selected byte destination first receives the low byte of the offset-8 word and, after calls, receives the low byte of that retained word shifted right by twenty-two. The selector is reloaded for each destination selection.

A further dependency produces a byte-valued result. Execution writes that result, shifted left by two and narrowed to a byte, at a separately derived small address plus 3. The address component comes from an unsigned 32-bit quantity shifted right by twenty-seven, so this destination lies from address 3 through address 34. It is not an offset-17 selected write.

The byte result’s signedness and signed-shift interpretation are unresolved. Under truncating machine arithmetic, the stored byte is four times its eight-bit pattern modulo 256.

Immediately afterward, a selected offset-17 destination receives the extracted small component. Other calls consume shifted forms of the retained offset-16 word.

A 32-bit stack-resident slot is assigned a retained value. Its address is later passed to unresolved dependencies on two occasions. Those dependencies may read, modify, or retain the pointer unless separate contracts restrict them. Neither ownership transfer nor safe retention beyond the slot’s lifetime is established.

Other incoming stack-resident values supply a value logically shifted right by twenty-seven and a low-byte value for later selected writes. Their status as arguments, saved state, or other frame contents remains unknown.

### Later propagation and ordered clear/read sequence

A retained unsigned byte is stored into a dependency-indexed word. Its four-times value plus 20 selects another word receiving a calculated base. Additional offset-20 updates propagate retained bases and shifted words.

The later offset-36 clears and offset-116 reads have this specific ordering:

1. A first base is formed from a retained unsigned byte multiplied by 2,097,152.
2. Its offset-36 word is cleared with an explicit 32-bit zero store.
3. Its offset-116 word is read as 32 bits, and the read value is retained as a subsequent base.
4. Dependency calls intervene; one receives that retained value.
5. The offset-36 word at the **retained loaded base** is cleared.
6. A 32-bit read at that retained base plus 116 supplies another dependency call argument.

The second base is not a fresh dependency result. It is the earlier offset-116 read. The two bases may coincide, and both reads do not occur after both clears.

Later selected byte writes alternate shifted-result bytes, masked-result bytes, and clears. Each selector load remains a separate access.

### Identified dependency and later result storage

F-de87e5a99b91 is called once in the visible straight-line region. Its three visible arguments are equal.

The argument originates from a thirty-bit-masked quantity shifted right by twenty-six, then shifted left by ten and logically right by seven. The resulting possible values are 0, 8, 16, …, 120.

Later dependency results supply explicit 32-bit writes at calculated bases plus 116, including propagation of one retained low result half into another destination after calls.

Additional offset-20 stores use masks and logical right shifts by eight and sixteen. These establish bit extraction and propagation, not a confirmed serialization or byte-order conversion.

### Fixed-address snapshot and rewrite

The overlapping symbol at address 60 is read once and converted to a retained unsigned 32-bit value.

A retained earlier result, logically shifted right by seven and multiplied by four, determines a base. Execution stores the retained address-60 value as 32 bits at that base plus 20.

Dependency calls follow, including a call receiving the retained value. Execution then stores the same retained value again into the same retained destination. There is no second direct read of address 60 for this rewrite.

Consequently, changing address 60 during those calls does not change the represented second store’s value. Changing the destination during those calls does not remove the second store’s overwrite.

### Later direct offset-28 byte write

Near the end of the straight-line region, a dependency result is shifted left by two. Its low byte is written at a derived base plus 28, before a separate selected offset-17 clear.

The base is obtained by logically shifting a retained unsigned quantity right by seven. Tracing the preceding retained extractions, this is the top bit of an earlier explicit 32-bit word read. Thus the destination is address 28 or 29.

This direct write is distinct from offset-17 clears and offset-20 word propagation, although physical aliasing remains possible. Under represented unsigned arithmetic, the stored byte is four times the result modulo 256.

### Unconditional repeating tail

Before loop entry, a dependency result is masked to thirty bits and logically shifted right by twenty-five, yielding 0 through 31. A call receives twice that quantity; another supplies an initial retained result.

Each iteration then:

- Calls dependencies using the retained result and the current unsigned quantity logically shifted right by eight.
- Performs a byte-selected clear after intervening calls.
- Passes an intermediate result shifted left by two to another dependency.
- Obtains a final result that supplies the next retained result through a two-bit left shift and the next unsigned quantity through a twenty-six-bit left shift.

The selector for the clear is reloaded each iteration from a retained calculated address. The selected destination may therefore change.

The first iteration’s right-shift-by-eight argument is necessarily zero. Later iterations do not retain the initial 0–31 bound. Under truncating 32-bit arithmetic, their unsigned quantity has its low twenty-six bits clear.

No exit condition is visible.

## Side effects

Direct effects include byte writes, explicit 32-bit writes, accesses through overlapping fixed-address symbols of unresolved width, and stack-slot modification.

No atomicity, synchronization, memory barriers, volatile behavior, or thread-safety guarantee is established. Separate reads and repeated writes must not be treated as one transaction.

No direct allocation, release, reference counting, or ownership-transfer protocol is visible. Dependencies may nevertheless allocate, release, retain pointers, modify globals, or transfer control. Their contracts are unavailable.

Earlier writes may remain observable if execution stops partway through. No rollback is represented.

## Dependencies

- **F-de87e5a99b91:** One identified dependency, called with three equal visible arguments. Its behavior, result convention, ownership rules, and memory effects are unknown.
- **Unresolved indirect dependency sites — documented_only:** Most calls use calculated targets. Their opaque function IDs and contracts are unavailable.
- **Unresolved fixed-target dependency site — documented_only:** One additional directly represented target lacks an available opaque function ID and behavioral contract.

Similar target calculations do not prove identical dependencies. Separate call sites do not prove distinct functions. No unresolved dependency is assumed to preserve globals, preserve exposed stack storage, or own or release memory.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Unsigned selector:** A selector byte of 255 selects address 272 for an offset-17 write, not address 16.

2. **Byte narrowing:** An unsigned result of 65 shifted left by two produces a stored byte of 4.

3. **Calculated word copy:** An explicit 32-bit read at a calculated base plus 116 yielding 0x123456AB supplies byte 0xAB to the associated base-plus-one store. This does not establish the width of the fixed-address-116 access.

4. **Fresh selector:** If intervening calls change a selector byte from 5 to 9, successive offset-17 writes can target addresses 22 and 26.

5. **Ordered clears and reads:** If the first clear’s base is 0x1000 and its offset-116 word contains 0x2000, the subsequent clear targets 0x2024, and the later argument read targets 0x2074. Calls intervene between the first read and second clear.

6. **Coincident bases:** If that first offset-116 read instead equals the first base, both clears address the same offset-36 word. Distinct bases are not required.

7. **Snapshot rewrite:** If the address-60 access converts to 7, both associated 32-bit stores write 7. An intervening dependency changing the global to 9 does not cause a fresh read for the second store.

8. **Small-address byte write:** If the extracted small component is 5 and the byte-valued dependency result is 3, the direct plus-3 write targets address 8 and stores 12.

9. **Offset-28 byte write:** If the earlier word’s top bit is one and the applicable unsigned result is 65, the direct byte write targets address 29 and stores 4.

10. **Identified dependency:** A relevant thirty-bit quantity of 0x3FFFFFFF produces three arguments of 120 for F-de87e5a99b91.

11. **Tail:** The first right-shift-by-eight loop argument is zero. Normal dependency returns and successful accesses do not lead to a normal function return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended caller.
- Complete calling convention and secondary-result rules.
- Unresolved dependency identities, effects, ownership, and pointer retention.
- Access widths and declared signedness of overlapping fixed-address symbols.
- Validity, alignment, aliasing, and device-memory status of calculated addresses.
- Signed overflow and signed-shift behavior, including the byte-valued shifted result.
- Concurrency, reentrancy, and abnormal termination behavior.
- Whether omitted or incorrectly recovered control flow changes reachability or termination.

The supplied representation reports bad instruction data, removed unreachable regions, and overlapping globals. These warnings limit reconstruction confidence without justifying invented behavior.

## Evidence

**Established static evidence:** Three explicit 32-bit inputs; additional incoming state; numerous dependency calls; byte and explicit word accesses; fixed-symbol width ambiguity; retained-value rewrites; ordered clear/read relationships; direct plus-3 and plus-28 byte writes; stack-address exposure; one visible conditional update; and an unconditional repeating tail.

**Inferred intent:** Repeated offset-based operations suggest structured state manipulation. No particular data model or application purpose is established.

**Unknown:** Runtime memory mappings, actual dependency behavior, complete interface recovery, and fidelity of recovered control flow.

No runtime tests have been performed. The acceptance examples express conditional consequences of the supplied representation, not observed executions.
