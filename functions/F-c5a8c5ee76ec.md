<!-- Trusted provenance: F-c5a8c5ee76ec; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c5a8c5ee76ec

## Purpose

F-c5a8c5ee76ec performs an ordered sequence of indirect calls, computed-address memory accesses, and global assignments, then enters an unconditional loop. The supplied representation establishes no conventional buffer-processing result, success indication, or normal completion condition.

The third argument contributes its **numerical address** to arithmetic. Direct writes target multiples of that address and, subsequently, addresses derived from globals, call results, secondary register outputs, and memory contents. Supplying writable storage only at the third argument’s original address is insufficient.

Repeated clearing and recurring offsets suggest initialization or control activity. That is **inferred intent**, not an established device operation or protocol.

This contract describes static evidence in the supplied representation. It does not certify the recovered interface, function boundary, or executable memory map.

## Interface

### Explicit inputs

| Position | Represented width or form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit consumption is visible. |
| Second | 32-bit opaque value | No explicit consumption is visible. |
| Third | Pointer to 16-bit storage; converted to 32-bit address quantities | Supplies computed destinations and shifted call arguments. |
| Fourth | 16-bit opaque value | Supplies repeated initial store values. |

Let **P** denote the third argument’s numerical address and **V** the fourth argument. These and the other capitalized labels below are specification labels, not implementation identifiers.

Lack of explicit use does not prove the first two arguments irrelevant at executable level: the indirect-call interfaces are incompletely established.

Additional inputs include incoming machine state used to form the first call target, another incoming register quantity, ordinary call results, represented 64-bit results, secondary register outputs, globals, and computed-address memory contents. The explicit arguments therefore do not constitute the complete execution input.

### Outputs, preconditions, and errors

No explicit return value or normal return is visible. Reaching the terminal loop implies non-return only while all reached calls and accesses continue normally.

There is no visible length, capacity, output-object layout, ownership annotation, validation result, exception conversion, rollback, or cleanup path. Faults and non-returning dependencies can interrupt execution after earlier effects.

Fault-free execution requires every reached call target to be valid under the actual calling convention, and every reached address to permit the specified access width and direction. Alignment and arithmetic must also be supported by the executing architecture. No finite buffer-size requirement captures the footprint; literal low-address accesses include address zero.

## Behavior

### Widths, storage roles, and ordering

Direct memory accesses use 8-, 16-, and 32-bit widths. Some represented 64-bit results contribute their lower and upper 32-bit portions separately. Address calculations use 32-bit quantities.

Narrowing retains the low eight or sixteen bits. Unsigned right shifts introduce zeros. Some left shifts and multiplications use signed 32-bit quantities; their full-range behavior is not established independently of an architecture model. Unconditional modular arithmetic must not be imposed on those expressions.

The following labels distinguish global roles:

- **G**: the 32-bit address-producing global used in the first clearing phase.
- **A**: the global explicitly assigned zero five times.
- **B**: the mutable global explicitly cleared twice and read subsequently.
- **H**: the global supplying pointer-like address bases.
- **J**: the global receiving an unsigned result shifted right by eighteen.
- **W44**: the 32-bit word at numerical address 0x44.

These roles do not establish disjoint storage. Global overlap and aliasing with computed destinations remain unresolved.

Ordering below describes distinct evaluations and accesses in the representation, not merely final memory contents. It does not establish hardware barriers, atomicity, or externally visible bus ordering.

### Entry calls and argument-derived stores

Indirect calls precede the first direct store. Targets depend on incoming machine state or address-valued constants with offsets. Several returned quantities are shifted left by two for subsequent calls. Early argument combinations also include twice P and another incoming quantity shifted left by four.

No allocation, validation, or initialization service is established for these dependencies. Calls displayed without arguments may still depend on machine state.

The first direct accesses are eighteen 16-bit stores:

- First, V at twice P.
- Second, the low sixteen bits of P shifted left by fifteen, at P.
- Then eight alternating pairs, each targeting 128P before 64P.

The first pair writes V at 128P and the shift-by-fifteen value at 64P. The next three pairs write V at 128P and the low sixteen bits of P shifted left by seven at 64P. The final four pairs write zero at 128P and that same shift-by-seven value at 64P.

Under a 32-bit bit-pattern interpretation, the narrowed shift-by-fifteen value is zero for even P and 0x8000 for odd P. The narrowed shift-by-seven value depends on P’s low nine bits. These deductions do not establish valid arithmetic, alignment, or destinations.

### Three G reads and six stores

G is evaluated three times before the first clearing store. In read order:

1. **G₁** is captured for the final four stores.
2. **G₂** determines the 32-times destination.
3. **G₃** determines the 64-times destination.

The subsequent 16-bit zero-store destinations, in order, are:

| Order | Destination |
|---|---|
| 1 | 64G₃ |
| 2 | 32G₂ |
| 3 | 1,048,576G₁ |
| 4 | 524,288G₁ |
| 5 | 1,048,576G₁ |
| 6 | 524,288G₁ |

There is no clearing store between the three reads. Nevertheless, externally changing or read-sensitive storage can distinguish them; substituting one captured value requires an additional stability assumption.

### Five separate assignments to A

The five explicit zero assignments to A have distinct ordering boundaries:

| Assignment | Position and following phase |
|---|---|
| First | Immediately after the six G-derived stores. A call phase follows with four zero arguments, then a separate call, then two repeated zero-valued arguments, then another call. |
| Second | After that first call phase. A different phase follows: a four-zero-argument call; calls passing a result shifted left by eight alongside the unshifted result and zeros; calls forwarding subsequent results with zeros and repeated arguments. |
| Third | After that second call phase, before the calls obtaining and forwarding represented 64-bit results for the result-derived 16-bit write groups. |
| Fourth | After all six result-derived groups **and their tail stores**, including the repeated large-scale zero stores. It precedes the zero-valued call phase leading to the twelve address-zero stores. |
| Fifth | Immediately after those twelve stores, before further calls and returned-address clearing. |

These are five stores, not one persistent state assertion. Each establishes zero only at its own assignment. Intervening calls and potentially aliasing accesses may change A. No final value is guaranteed.

### Six result-derived 16-bit write groups

Each group obtains a fresh address quantity **D** from an upper 32-bit portion of a represented 64-bit call result, shifted left by sixteen. Multiple result-producing and forwarding calls participate; one stable address must not replace the six independently obtained quantities.

A recurring adjusted destination is D plus the low 24 bits of D shifted right by fourteen.

The first two groups each perform four 16-bit stores, ordered as follows: twice D, the adjusted destination, twice D again, then D. The first group writes zero initially and at the adjusted destination; its revisited doubled destination receives the low sixteen bits of D shifted left by two. The second group writes zero at both doubled-destination visits, while its adjusted-destination value is carried from the preceding group. Both final D stores use the narrowed value of D shifted left by eight.

Each remaining group begins with stores at twice D and the adjusted destination. Intervening calls then produce an offset for a store at 256D plus that offset, followed by a store at 256D.

For these last four groups:

- The adjusted-destination value is carried from the preceding group.
- The first offset-destination value is the low sixteen bits of the quantity obtained by masking D to thirty low bits, shifting right by twenty, then shifting left by fifteen.
- The other three offset-destination values are explicitly zero.
- The final 256D store uses D shifted left by eight, except in the second of these four groups, which uses a shift by ten; values are narrowed to sixteen bits.

Conditionally, a 32-bit left shift by sixteen leaves sixteen zero low bits. Narrowing D, or further left shifts of D, to sixteen bits then yields zero. This numerical simplification does not remove the accesses, their distinct destinations, or values derived independently from D.

After the sixth group, the tail:

- Forms another address from D’s low 24 bits shifted right by eight, stores a narrowed call result at twice that address, then a carried value at the address itself.
- Performs two pairs of stores at twice D and D, using the narrowed call result and zero respectively.
- Uses unsigned D shifted right by sixteen to determine two repeated pairs of zero stores, scaled by 8,388,608 and 4,194,304, in that order.

A’s fourth assignment follows these tail stores.

### Twelve literal address-zero stores

After A’s fourth assignment, the represented working quantities controlling the next phase are explicitly zero. Intervening calls receive zero-valued combinations derived from those quantities.

The ensuing direct-store sequence contains **twelve consecutive 16-bit zero stores at numerical address zero**. Different scaled-address expressions coincide because their governing values are zero. This is not an empty-buffer operation or a skipped null access.

A’s fifth assignment immediately follows the twelve stores.

### Returned and secondary-output addresses; first B clearing

Further calls produce an address that receives two 16-bit zero stores: doubled destination first, original destination second.

Four subsequent groups use secondary register outputs as addresses. Each of the first three groups performs two repeated doubled/original pairs of 16-bit zero stores. The fourth performs one pair.

B is then explicitly assigned zero for the first time. This assignment does not establish that later reads of B return zero.

### Byte selection, including the early captured H read

The following long region interleaves calls, selector-byte reads, byte writes, and word accesses. A recurring mechanism reads an **unsigned byte selector** and writes at its numerical value plus 0x11. Such a selected destination lies between 0x11 and 0x110 inclusive.

Values include narrowed shifted results, low bytes of loaded words, narrowed upper portions of captured words, and zero. Selector-source addresses depend on scaled quantities, call results, secondary outputs, and offsets of one. Repeated reads can choose different destinations after intervening calls.

**Before B’s second clearing, H is read and captured during this region.** Let this captured address value be **H₀**. Its ordered uses are:

- A zero byte is written directly at H₀ plus 0x11. H₀ is not a byte selector and is not restricted to eight bits.
- Calls and another selector-based write intervene.
- H₀ supplies repeated indirect-call arguments, including an argument combination containing H₀ three times, and subsequently H₀ shifted left by two.
- After further calls, a selector byte is read at twice H₀ plus one.
- A zero byte is written at that selector’s numerical value plus 0x11.

The selector-source address uses the captured H₀, not a fresh H read. Calls or the first computed store may change H without changing this captured dependency.

### Computed word fields and captured B

The word-access region includes 32-bit stores at scaled bases plus 0x14, with factors including four, eight, sixteen, 512, and 4096. It also contains word reads at computed bases and offsets such as 0x04 and 0x14, and a byte store at a computed base plus 0x1C.

Separate pairs of direct byte stores use captured bases plus 0x11 and plus 0x01, with the 0x11 store first. These offsets establish access locations, not validated object layouts.

During this region, a computed 32-bit store is followed by a read of B. That read is captured before intervening calls. Once those calls produce a destination quantity, the captured B value shifted left by five supplies a 32-bit store at four times that quantity plus 0x14. Neither a fresh B read nor B’s earlier assigned zero may replace the capture.

### Fixed W44 reads versus a computed offset

A captured base receives byte eight at base plus 0x11. A fresh W44 read then supplies a call argument. After intervening calls, byte five is written at the **same captured base plus 0x11**, followed by a second W44 read for another call argument.

Much later, a third fresh W44 read supplies a 32-bit store at eight times a call-produced quantity plus 0x14.

A subsequent word read uses a computed base plus 0x44. That base is formed by masking an unsigned quantity to thirty low bits and shifting right by twenty. This is not generally a fixed W44 read. Even if the computed base is zero, the access remains a separate evaluation.

### Second B clearing and later H reads

B is explicitly assigned zero again after additional selector and word-processing activity. Calls follow, then a 32-bit zero store at four times a call-produced quantity plus 0x14. Only after that store is B read and captured.

This captured B value supplies:

- A low-byte store at a freshly read H-derived base plus 0x11.
- Shifted call arguments, including a left shift by two and an unsigned right shift by six.
- A later byte store using the captured B value shifted right by twenty-two.

H is read again for that later byte destination. This second later H value is captured across subsequent calls and determines a word read at 64 times its numerical value.

The loaded word is then stored at four times its own numerical value plus 0x14. **After this computed store**, B is independently reread to form a destination scaled by 33,554,432. Following more calls, another 32-bit store uses that captured scaled destination plus 0x14 and the previously loaded word as its value.

Thus the two late B reads cannot be merged or replaced with zero. The earlier H₀ capture and the two later H reads are also distinct evaluations.

### Remaining globals and terminal loop

J receives an unsigned 32-bit call result shifted right by eighteen, so its assigned value is at most 0x3FFF. Later calls may change J.

Late activity includes fresh selector reads at numerical address one, computed word stores, and a word destination derived from a secondary register output.

Immediately before the loop, the function reads a selector byte at address one and writes the low byte of a captured, shifted 32-bit result at selector plus 0x11.

Each iteration makes calls, rereads the selector at address one, performs one explicit byte store at the newly selected address plus 0x11, and makes further calls producing the next iteration’s shifted argument.

The first loop store uses the pre-loop captured unsigned value shifted right by twenty-two and narrowed to eight bits. That need not equal the preceding pre-loop byte write. The value governing these loop-store contents is then explicitly set to zero. Every subsequent explicit loop byte store is zero; selectors and call-produced arguments can still vary.

No exit, iteration bound, completion flag, or normal return is visible.

## Side effects

Established direct effects are the ordered memory accesses and global assignments described above. Unknown callees may add effects.

No direct allocation or deallocation is identified. This does not establish allocation-free execution. Callees must not be assumed to preserve globals, maintain address validity, or refrain from allocating or releasing memory.

Ownership and lifetime of P, returned addresses, secondary-output addresses, and global-derived addresses are **documented_only**. No transfer, retention, release, borrowing duration, or post-call usability guarantee is established.

No synchronization, transaction boundary, interrupt masking, or recovery mechanism is visible. Partial effects can precede failure. Reentrancy, concurrency safety, and idempotence are unresolved.

## Dependencies

F-c5a8c5ee76ec is the only resolved opaque function ID supplied. No opaque IDs are available for its indirect callees.

Those dependencies remain **documented_only** rather than receiving invented identities or semantic service names. Similar target expressions do not prove identical implementations.

Target resolution, calling conventions, ordinary and secondary result channels, global mutation, memory ownership, errors, and termination require independent dependency evidence.

## Acceptance examples

These are conditional static examples, not executed tests. Each assumes reached calls return normally and the relevant arithmetic and accesses are valid.

### Initial narrowing and distinct G evaluations

V must be stored at twice P before the narrowed shift-by-fifteen value is stored at P.

If G’s three evaluations yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing the first read for all destinations changes behavior.

### Five A transitions

Suppose calls mutate A after its first, second, and third zero assignments. Each subsequent explicit assignment still writes zero at its own boundary.

In particular, the fourth assignment must occur after the result-derived groups and tail, before the zero-valued call phase. The fifth must occur after all twelve address-zero stores. Merging those assignments, or moving the fourth past that call phase, fails to preserve the represented transitions.

### Early H capture across mutation

Suppose the early H read yields 0x100. The direct zero-byte destination is 0x111. If intervening calls change H to 0x200, the later selector-source address remains 0x201, not 0x401.

If that selector read yields 0x20, the subsequent zero-byte destination is 0x31. Relevant call arguments remain derived from the captured 0x100, including the shifted value 0x400.

### Captured and independent B reads

If the B read preceding the shift-by-five store yields 3 and intervening calls change B to 9, that store uses 96.

Separately, if the first late B read yields 4 and the later destination-producing read yields 2, earlier captured-value uses remain based on 4, while the later destination is 67,108,864 plus 0x14. The intervening self-indexed word store precedes the second read.

### Read freshness and terminal progression

Different W44 read results must supply their respective calls or store independently. A computed-base-plus-0x44 read cannot reuse them solely because its offset matches.

Selector reads yielding 0x20 and 0x40 select destinations 0x31 and 0x51. A later zero write need not restore an earlier destination.

The twelve address-zero writes remain twelve accesses. In the terminal loop, the first explicit byte-store value comes from the pre-loop capture shifted right by twenty-two; subsequent values are zero. Returning after a fixed iteration count is not equivalent.

## Uncertainties

The following remain **documented_only**:

- Recovered interface, function boundary, and completeness of visible control flow.
- Architecture-specific signed arithmetic, alignment, and byte order.
- Exact widths of insufficiently typed global assignments and overlapping storage.
- Memory permissions, low-address meaning, and the complete dynamic footprint.
- External mutation and read-sensitive storage.
- Dependency effects, ownership, failure behavior, and termination.
- Intended meaning of the unconditional loop and any success or error protocol.

Initialization or device-control interpretations remain inference only.

## Evidence

Established static evidence consists of explicit access widths, arithmetic dependencies, ordered stores, separately evaluated globals, captured values, indirect calls, secondary-output uses, and the unconditional loop.

The representation specifically distinguishes five zero assignments to A; the early H capture and its later selector-source use; two subsequent H reads; B’s two clearings and independent captures; three G evaluations; three fixed W44 reads; and the separate computed-base-plus-0x44 read.

Supplied warnings report removed unreachable regions and overlapping global symbols. These limit completeness and storage interpretation; they do not establish behavior for omitted regions.

No dependency implementations, callers, authoritative memory map, architecture specification, or runtime traces were supplied. **No runtime tests have been performed.**
