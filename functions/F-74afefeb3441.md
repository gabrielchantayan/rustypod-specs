<!-- Trusted provenance: F-74afefeb3441; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-74afefeb3441

## Purpose

F-74afefeb3441 performs an ordered sequence of indirect calls, narrow memory writes, word accesses, and global-state updates. Dependency results and ambient entry state influence subsequent addresses and values. Its final visible control flow repeats unconditionally, with no normal return.

**Established static evidence:** The supplied representation contains 8-, 16-, and 32-bit memory accesses, address scaling, global assignments and rereads, split 64-bit represented results, and an unconditional terminal loop.

**Inferred intent:** Some activity resembles low-level initialization or device programming. No particular device, protocol, or successful initialization state is established. Repeated accesses may be externally observable and must not be treated as redundant solely because their final ordinary-memory contents would match.

**Contract boundary:** This is a static behavioral contract for the supplied representation. It does not establish original-target executability, complete control-flow recovery, dependency termination, or a complete calling convention.

## Interface

### Explicit inputs

| Argument position | Represented width | Visible role |
|---|---:|---|
| First | 32 bits | No explicit use in the visible body. |
| Second | 32 bits | No explicit use in the visible body. |
| Third | Address subjected to 32-bit arithmetic | A halfword-write destination and a numerical operand for scaled addresses, values, and call arguments. |
| Fourth | 16 bits | Payload for several opening halfword writes. |

The third argument is not established as an array, buffer, object, or handle. Multiplication scales its numerical address rather than establishing offsets within one allocated object.

The first two arguments are unused explicitly, but their irrelevance to the complete execution is not established: indirect-call conventions and ambient register use remain unresolved.

### Additional entry state

The visible body also consumes:

- An ambient 32-bit value shifted left by four for the first call.
- An ambient signed 16-bit value shifted left by five for opening stores.
- An entry control-state value used to derive the first indirect-call target.

Consequently, the four explicit arguments alone do not fully determine the represented behavior.

### Outputs and termination

No explicit return value is established.

If all preceding accesses complete and all required dependencies return, execution reaches an unconditional loop. That loop has no visible success return, error return, iteration bound, or cancellation check. Faults, external interruption, and dependency nonreturn are not successful completion cases.

### Width and layout conventions

The representation distinguishes byte, halfword, and word accesses: 8, 16, and 32 bits respectively. Some dependency results are represented as 64 bits and consumed as separate lower and upper 32-bit components.

Narrow writes retain only the destination width. A halfword write does not preserve expression bits above bit 15; a byte write does not preserve bits above bit 7.

Unsigned right shifts are logical. Unsigned 32-bit arithmetic has a 32-bit result domain. Signed shifts and overflowing signed arithmetic occur in address and value expressions; their exact original-target interpretation is **documented_only**. Mathematical scaling descriptions below do not establish unbounded arithmetic or resolve signed-overflow behavior.

All layout offsets are numerical byte offsets. Endianness, alignment requirements, and access atomicity are unknown.

## Behavior

### Preconditions and failure boundary

The visible body provides no null, bounds, alignment, permission, or dependency-result validation. It does not branch to a recoverable error path.

Progress through a reached operation requires the relevant address or call target to be usable in the actual environment. Every required dependency must return before execution can advance beyond its call. A result later used as an address is not thereby proven to identify live writable storage.

An invalid access or nonreturning dependency can stop progress after earlier side effects. No rollback is represented.

### Opening calls and halfword writes

Four indirect calls precede the first direct store. They form two pairs:

- The first call consumes twice the numerical third argument and the ambient 32-bit entry value shifted left by four.
- The second has no explicit arguments.
- The third consumes twice the numerical third argument and the retained doubled value.
- The fourth has no explicit arguments.

These calls may have effects not visible in the body.

For the opening store sequence, let \(P\) mean the numerical third argument, \(V\) the fourth argument’s 16-bit pattern, \(S\) the narrowed ambient signed value shifted left by five, and \(T\) the low 16 bits of \(P\) shifted left by seven. These are explanatory labels, not additional interface fields.

| Group | Ordered 16-bit writes |
|---|---|
| Opening pair | \(V\) at \(2P\), then \(S\) at \(P\). |
| First scaled pair | \(V\) at \(128P\), then \(S\) at \(64P\). |
| Three further pairs | Each writes \(V\) at \(128P\), then \(T\) at \(64P\). |
| Four closing pairs | Each writes zero at \(128P\), then \(T\) at \(64P\). |

This establishes 18 ordered halfword stores. There is no alias rejection or deduplication. If destinations coincide under actual target arithmetic, the stores still occur in the represented order.

### Three global reads and the clearing sequence

Immediately after those stores, the routine reads the same address-scaling global **three separate times**. The reads have distinct uses and all precede the first clearing store.

| Read order | Use of that observation |
|---|---|
| First | Retained for all four later high-scale clearing destinations. |
| Second | Determines the destination scaled by 32. |
| Third | Determines the destination scaled by 64. |

The resulting six direct stores are all 16-bit zero writes, ordered as follows:

| Store order | Destination |
|---|---|
| First | 64 times the **third** observed global value. |
| Second | 32 times the **second** observed global value. |
| Third | 1,048,576 times the **first** observed global value. |
| Fourth | 524,288 times the **first** observed global value. |
| Fifth | 1,048,576 times the **first** observed global value. |
| Sixth | 524,288 times the **first** observed global value. |

There is no indirect call between these three reads. Nevertheless, their equality is not established. The memory may have externally changing or read-sensitive behavior, and no stability or synchronization guarantee is supplied.

The final four stores reuse the first observation; they do not reload the global. Conversely, the scale-32 and scale-64 destinations must not be computed from that first observation without an additional stability assumption. The scale-64 store precedes the scale-32 store even though its contributing read occurs later.

### Global assignments and dependency-result phases

After clearing, a separate global receives zero. Further zero assignments to that global occur between later call phases. Its symbolic presentation does not establish reset semantics or a reset guarantee.

The ensuing indirect calls consume combinations of zero arguments, retained results, shifted results, and split 64-bit represented results. Some results feed later calls without direct memory access; others become numerical address components.

Calls with no explicit arguments remain observable dependency boundaries. Neither ignored results nor algebraically zero later arguments justify removing preceding calls.

### Dependency-driven halfword programming

A substantial middle section derives multiple bases from dependency-result components shifted left by 16. It performs nonuniform groups of halfword writes involving:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits logically shifted right by 14.
- The base scaled by 256.
- A dependency-produced displacement added to that scale-256 address.

The masked offset ranges from zero through 1,023. It does not independently guarantee halfword alignment.

The first such group writes zero at twice its base, zero at its masked-offset address, a narrowed shifted base again at twice the base, and another narrowed shifted base at the base itself. The next group instead uses a retained halfword at the masked-offset destination and repeats a zero write at twice its base. Later groups include call boundaries before displacement-based stores.

These groups are not interchangeable record writes. Their repeated destinations, retained payloads, and intervening calls remain significant.

Under a 32-bit bit-vector interpretation, a base obtained by shifting a 32-bit component left by 16 has a zero low halfword. Narrowing that base, or narrowing it after another left shift by eight, yields zero. This is an arithmetic consequence conditional on that interpretation, not evidence that the dependency returned zero.

The section closes with additional paired halfword stores, including stores at bases derived by masking and shifting previous address values. Repeated zero writes at two high-scale destinations follow, then another global-zero assignment.

### Zero-derived and secondary-result accesses

A subsequent phase explicitly initializes numerical intermediates to zero and carries zero-derived expressions through several call groups.

The following uninterrupted direct-store group contains 12 represented halfword writes. On the shown scalar dataflow, every destination and payload in that group evaluates to zero. There is no guard against numerical address zero.

Whether this faults depends on the actual memory map. Neither ordinary null-pointer safety nor a mandatory null-address fault is established.

Later, a dependency-result-derived address receives zero at twice its numerical value and then zero at the address itself.

Four additional call groups consume secondary-result addresses:

- Each of the first three groups performs two pairs of halfword zero writes.
- The fourth performs one pair.
- Each pair writes at twice the address before writing at the address itself.

The secondary-result convention is unresolved. These values are not established as conventional return values, output parameters, or owned allocations.

### Byte selectors, word fields, and calculated regions

The next large phase interleaves indirect-call chains with byte and word accesses.

A recurring selector operation reads an unsigned byte from a calculated address, widens it, adds 17, and writes one byte at that numerical destination. The selected destination therefore lies between 17 and 272 inclusive. The selector is not a loaded 32-bit pointer.

Selector-read addresses commonly use a scaled value plus one. Scales vary, including 2, 4, 16, 32, 64, 128, 1,024, 2,048, and larger powers of two. Some selection inputs are themselves previously read selector bytes.

Payloads include zero, low bytes of shifted dependency results, and low bytes of loaded words. Calls often separate an initial payload write from a later clearing or reduced-payload write. Where the selector is reread, the later destination follows the new observation; it need not match the earlier destination.

Direct byte writes also occur without selector indirection. Observed offsets include one, 17, and 28. One direct offset-17 location receives value 8 and later value 5, with calls between the writes. Those calls may observe or alter the intervening state.

Many word accesses use offset 20 from calculated bases. Stored values include zero, retained numerical values, scaled results, loaded words, and a word obtained from fixed numerical address 68. That fixed address is read at multiple points; its value is not established as constant.

Other word reads use reduced numerical values plus offsets such as 20 or 68. An offset-20 word access and an offset-17 byte access do not establish a common object, allocation, or record layout.

Calculated regions also supply a first word for further address calculation and a second word for a byte payload or shifted call argument. Some calls receive an address 12 bytes beyond a region’s base. Region extent, remaining fields, and ownership are unknown.

### Global rereads and reduced results

A global assigned zero earlier is subsequently reread after indirect calls. Those rereads consume the then-current value, not necessarily zero.

Another global supplies numerical bases for offset-17 byte writes at multiple points. Its observations are not established as equal.

Near the end, an unsigned 32-bit dependency result shifted right by 18 is assigned to another global. The assigned value lies between zero and 16,383 inclusive. Later calls may change it.

The routine also passes a value reduced by an unsigned right shift of 18 through a further right shift of 19. That second reduction necessarily yields zero. This applies to the relevant argument expression, not to the dependency’s effects or other arguments.

### Terminal repetition

Before entering the loop, the routine reads a selector from numerical address one and writes the low byte of a dependency result shifted left by two at selector plus 17.

Each loop iteration then:

- Crosses a chain of indirect-call boundaries.
- Rereads the byte selector at numerical address one.
- Writes a byte at the newly observed selector plus 17.
- Crosses further call boundaries and obtains the shifted result used by the next iteration.

The first loop-body payload is the retained pre-loop shifted value logically shifted right by 22 and narrowed to a byte. At the end of the iteration, its retained source is set to zero. Subsequent loop-body payloads therefore evaluate to zero on the represented scalar dataflow.

This does not freeze selectors, call arguments, dependency effects, or externally modified memory. No exit is visible.

## Side effects

- **Access order matters.** Calls, global observations, narrow stores, and word accesses retain their represented sequencing.
- **Distinct global observations matter.** The clearing phase has three reads before six stores. Equality of those reads requires an additional stability assumption.
- **Repeated accesses matter.** Equal addresses or payloads do not justify combining observable operations.
- **Aliasing is unrestricted.** Calculated destinations may overlap other destinations, globals, selectors, or dependency-accessed storage.
- **Assignments establish point-in-time state.** They do not guarantee values after unknown calls or external modification.
- **Partial state persists on interrupted progress.** No transaction or rollback is visible.
- **Ownership is unresolved.** No identifiable allocation or release contract is supplied. Calls cannot be assumed to allocate, retain, transfer, preserve, or release memory.
- **Concurrency guarantees are absent.** Atomicity, locking, exclusion, reentrancy, and interruption safety are **documented_only**.

## Dependencies

F-74afefeb3441 is the only supplied opaque function ID. No opaque IDs are mapped to its indirect call targets. Dependency identities therefore remain **documented_only**; no invented function IDs or domain-specific names are assigned.

Established dependency characteristics:

- The first target depends on ambient entry control state; later targets use numerical target construction.
- Calls expose zero through four explicit arguments.
- Results are consumed as 32-bit values, split 64-bit represented values, or secondary-register values.
- Similar target-construction patterns do not establish a shared callee.
- Calls can intervene between related memory observations and writes.

Unknown characteristics include ABI details, global preservation, memory effects, result meaning, ownership, error conventions, and termination. No dependency may be presumed pure or memory-preserving.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening trace:** If the first four calls return and all opening destinations are writable, the trace contains the 18 halfword stores in the specified order. Matching final contents alone is insufficient.

2. **Payload width:** With fourth-argument pattern 43,981, the corresponding opening payload stores write that 16-bit pattern, not a 32-bit word.

3. **Distinct clearing observations:** Suppose the three ordered reads of the address-scaling global yield 1, 2, and 3. With arithmetic and accesses supported, all three reads occur first. The six zero-halfword destinations are then 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using 64 and 32 for the first two destinations would incorrectly substitute the first observation.

4. **Stable clearing global:** If an additional environmental guarantee makes all three observations equal to 4, the destinations are 256, 128, 4,194,304, 2,097,152, 4,194,304, and 2,097,152. The guarantee permits equal values; it does not erase the three represented reads.

5. **Selector redirection:** If an initial selector is 7 and a reread after calls is 9, the corresponding selected destinations are 24 and 26. The later write need not clear the earlier destination.

6. **Global mutation:** If a dependency changes a previously zeroed global before its visible reread, that reread consumes the changed value. Substituting zero is not justified.

7. **Low-address failure:** If address zero is inaccessible and execution reaches a zero-derived halfword write, progress may fault there after earlier effects. A validation-error return is not represented.

8. **Unsigned reduction:** A 32-bit result of 4,294,967,295 shifted right by 18 yields 16,383. Shifting that reduced value right by 19 yields zero.

9. **Terminal behavior:** If execution reaches the loop and its accesses and dependencies continue completing, no normal return occurs. Later loop-body payloads are zero, while selector observations and dependency effects may continue changing.

## Uncertainties

The following remain **documented_only**:

- Complete effective interface and calling convention.
- Original-target handling of signed shifts and overflow.
- Memory map, endianness, permissions, alignment, and access atomicity.
- Read-sensitive or externally changing behavior of globals and selectors, including stability across the three clearing-phase reads.
- Indirect dependency identities, contracts, and termination.
- Widths and alias relationships of incompletely typed or overlapping global storage.
- Correspondence between represented 64-bit results and actual return-register conventions.
- Completeness after reported block removal.
- Domain-level purpose, intended successful state, and runtime reachability of the terminal loop.

These uncertainties do not justify either a safe-buffer interpretation or a hardware-specific interpretation.

## Evidence

This contract uses only the supplied static representation. Reviewer feedback and the prior draft are not independent behavioral evidence.

The clearing-phase dataflow establishes three separate observations: first the value retained for four high-scale stores, then the value used for the scale-32 destination, then the value used for the scale-64 destination. All precede the first clearing write; the scale-64 write occurs before the scale-32 write.

Other established observations include opening access widths and ordering, global assignments and rereads, dependency-derived addresses, byte-selector indirection, fixed-address word reads, and unconditional terminal repetition.

Reported block removal and overlapping global symbols limit completeness and storage interpretation. No implementation access, dependency inspection, runtime execution, or tests were performed.
