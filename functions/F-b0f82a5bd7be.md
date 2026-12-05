<!-- Trusted provenance: F-b0f82a5bd7be; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b0f82a5bd7be

## Purpose

F-b0f82a5bd7be performs an ordered sequence of indirect calls, computed-address memory accesses, and global-state updates, followed by unconditional repetition. The visible body provides no normal return after that repetition begins.

Its established behavior is a memory-access and call trace, not a conventional buffer transformation. The third explicit argument participates numerically in address multiplication; dependency results and environmental storage determine many later addresses.

**Established static evidence:** byte, halfword, and word accesses; five explicit zero assignments to one global location; separately captured global values reused across calls; dependency-result processing; and an unconditional terminal loop.

**Inferred intent:** some sequences resemble initialization or control-state manipulation. No device, protocol, allocator, or operating-system operation is established.

All behavior below is conditional on reaching the relevant operation. Invalid addresses, unsuitable call targets, nonreturning dependencies, or unresolved machine-state reconstruction may prevent later operations.

## Interface

### Explicit arguments

| Position | Represented width | Established interpretation |
|---|---:|---|
| First | 32 bits | Opaque input with no explicit use in the supplied body. |
| Second | 32 bits | Opaque input with no explicit use in the supplied body. |
| Third | Address of a signed 16-bit quantity, numerically represented through 32-bit quantities | Used directly as an address and multiplied or shifted to obtain other destinations and values. |
| Fourth | 16 bits | Bit pattern written repeatedly during the opening halfword sequence. |

There is no explicit read of the quantity originally addressed by the third argument. Its apparent pointer type does not establish a contiguous-buffer contract.

The first two arguments’ apparent nonuse does not establish that all incoming machine state associated with them is irrelevant to indirect calls. Complete argument and clobber conventions are unavailable.

### Environmental inputs

Additional effective inputs include:

- An incoming control-address value used to construct the first call target.
- An incoming 32-bit value shifted left by four for that call.
- An incoming signed 16-bit value shifted left by five for opening stores.
- Global address-seed storage.
- A global selector read at three distinct later points.
- A separately zeroed global whose subsequent snapshots affect stores and calls.
- A global word read repeatedly after intervening calls.
- Primary, split 64-bit, and secondary dependency-result channels.

### Output, ownership, and prerequisites

No explicit return value, success indicator, error indicator, or output length is provided.

No direct allocation, release, resource-close operation, or ownership transfer is identified. Dependencies may have such effects; their behavior is unknown. The function does not visibly acquire ownership of the third argument’s storage.

Every reached computed source and destination must support its access width. Call targets must be executable under the actual calling convention. Required alignment, mappings, and memory-mapped access rules must hold. No visible validation establishes these prerequisites.

A valid, non-null third argument is insufficient: later accesses depend on globals and call results, and one region explicitly writes to address zero.

## Behavior

### Widths and descriptive notation

Addresses and most arithmetic quantities are represented through 32-bit values. Direct memory accesses have widths of 8, 16, or 32 bits. Some dependency results are represented as 64 bits and divided into lower and upper 32-bit portions.

The following are specification labels, not implementation identifiers:

- **P:** numeric third-argument address.
- **V:** fourth argument’s 16-bit pattern.
- **H:** additional incoming signed 16-bit value.
- **clear-state global:** storage explicitly assigned zero five times.
- **snapshot global:** separately zeroed storage later read into retained 32-bit values.
- **selector global:** storage read directly to obtain numeric selectors.
- **environment word:** global storage supplying three fresh 32-bit values.
- **shifted-result global:** storage assigned a dependency result logically shifted right by 18.

These labels do not establish disjoint physical storage.

Narrowing retains the low 8 or 16 bits in the represented operations. Unsigned right shifts are logical. Byte order is not established.

Several signed shifts, multiplications, and pointer/integer conversions require machine-level confirmation. Where an example uses 32-bit wraparound, that assumption is explicit. The representation does not justify treating all signed arithmetic as portable, defined modular arithmetic.

### Opening calls and stores

Four indirect calls precede the first explicit store. The first receives twice P and the additional incoming 32-bit value shifted left by four. The third receives twice P in both visible argument positions. The second and fourth have no explicit arguments in the representation.

After their return, 18 halfword stores occur:

| Store group | Ordered destinations | Ordered 16-bit values |
|---|---|---|
| Initial pair | 2P, P | V, narrowed H shifted left by five |
| Next pair | 128P, 64P | V, narrowed H shifted left by five |
| Three further pairs | 128P, then 64P, each time | V, low 16 bits of P shifted left by seven |
| Four final pairs | 128P, then 64P, each time | Zero, low 16 bits of P shifted left by seven |

These are numeric address multiples, not element offsets from P. All repeated writes remain part of the trace, including when destinations alias.

### Address-seed clearing and five clear-state assignments

The next region evaluates the address-seed global three times in the representation:

1. A captured value supplies the later four large-scale destinations.
2. A further evaluation supplies the destination at 32 times the seed.
3. Another evaluation supplies the destination at 64 times the seed.

The six halfword zero stores are ordered as follows: the 64-times destination, the 32-times destination, then destinations at 1,048,576 and 524,288 times the first captured seed, followed by that same large-scale pair again.

There are no intervening calls between those seed evaluations. Whether their textual occurrences correspond to separate physical loads is unresolved; a single stable environmental value is not independently guaranteed.

The clear-state global receives **five**, not six, explicit zero assignments:

| Assignment | Position |
|---|---|
| First | After the six seed-derived halfword stores, before a zero-argument call sequence. |
| Second | After an intervening call sequence, before another sequence using zeros and returned quantities. |
| Third | After that sequence, immediately before the result-derived halfword phase. |
| Fourth | After the result-derived halfword phase and its final scaled zero stores. |
| Fifth | After the twelve constant-zero-derived halfword stores. |

Thus three precede the result-derived phase, one follows it, and one follows the twelve-store zero-address region. No later explicit assignment to this global is shown. Dependencies or aliasing stores may nevertheless change its storage.

### Result-derived halfword phase

Dependency chains produce 64-bit results, pass lower and upper 32-bit portions onward, and use upper portions shifted left by 16 to establish successive address bases.

The phase includes ordered halfword writes at:

- Twice a derived base.
- The base itself.
- The base plus the offset obtained by masking that base to 24 bits and logically shifting right by 14.
- 256 times a base.
- A dependency-returned offset plus 256 times a base.

Values include zero, narrowed shifted bases, and narrowed values retained from earlier stages. Some stores sharing a base are separated by dependency calls. Neither repeated destinations nor resulting zero values permit collapsing those accesses.

Under a 32-bit bit-vector interpretation, a base formed by a left shift of 16 has its low 16 bits clear. Consequently, narrowing that base shifted left by eight or ten to a halfword yields zero. The masked offset described above is a multiple of four. These are conditional arithmetic deductions, not evidence that the stores are absent.

Near the end, a smaller address is derived by masking a larger base to 24 bits and shifting right by eight. Stores at twice that smaller address and at the smaller address precede further stores through the larger base. The sequence concludes with four zero halfword stores alternating between two scaled destinations.

### Constant-zero and returned-address clearing

After the fourth clear-state assignment, calls receive quantities visibly derived from zero. No represented dependency-result assignment replaces the zero-derived address quantities before the associated stores.

The resulting group contains **twelve halfword zero stores at address zero**. This is not contingent on P being null.

The fifth clear-state assignment follows that group. Further calls then provide an address receiving two halfword zero stores, first at twice the address and then at the address.

Four additional call groups provide addresses through secondary result channels. The first three groups each perform four halfword zero stores, alternating twice the supplied address and the supplied address. The fourth group performs one such pair.

Whether address zero is intentionally writable or these operations reflect incomplete machine-state recovery is documented_only.

### Byte-selected accesses and computed word operations

A long later phase interleaves calls with unsigned-byte lookups and stores. In the recurring byte-selected form, an 8-bit source is read, zero-extended, and used numerically to select a destination at that value plus 17.

For this form alone, the destination range is 17 through 272 inclusive. The lookup address itself need not lie in that range.

Written bytes include zero and low-byte portions of:

- Shifted dependency results.
- Captured 32-bit memory values.
- Those values logically shifted right by 22.
- Masked quantities logically shifted right by 20.

Later clearing operations frequently perform a new lookup after calls. They need not clear the destination selected earlier.

Other operations include word accesses at four times a quantity plus 20, word stores at sixteen times a quantity plus 20, and stores at other explicitly scaled destinations. There are also direct byte writes at a captured base plus 17 and then plus 1, and a byte write at a scaled base plus 28.

Record-like accesses read a word at a derived base, another at base plus 4, and pass base plus 12 onward. This establishes those offsets and widths, not a complete record schema.

### Snapshot-global lifecycle

The snapshot global is explicitly assigned zero twice, but its meaningful later reads are distinct environmental observations.

**First zero assignment and first snapshot.** The first zero assignment occurs after the secondary-result halfword clearing groups. A substantial call-and-memory sequence follows. Later, immediately after a computed word store, the global is read into a retained 32-bit snapshot.

Calls then intervene before that snapshot, shifted left by five, is written as a 32-bit value at four times a subsequently returned quantity plus 20. The store uses the captured value, not a fresh global read. Its value cannot be inferred to be zero merely from the earlier zero assignment.

**Second zero assignment and second snapshot.** Much later, after record-like byte activity, the global is assigned zero again. Calls follow, then a computed word location receives zero. Only after that word store is the snapshot global read again.

This second snapshot supplies:

- A later low-byte store using the second direct selector-global read.
- A still later low-byte store of the snapshot logically shifted right by 22.
- Call arguments derived by shifting it left by two and logically right by six.

Calls separate capture from these uses. Subsequent mutation of the global does not replace this retained snapshot.

**Third, fresh snapshot for a destination.** After the third selector-global read has led to a computed word read and a word store, the snapshot global is read afresh. That value is multiplied by **33,554,432** to capture a destination base.

After further calls, a word is stored at that captured base plus 20. Its value is the previously captured computed word, not the snapshot-global value. This third read must not be merged with either earlier snapshot.

### Three direct selector-global reads

These accesses read the selector global itself. They are not unsigned-byte lookups through computed addresses, and no 0–255 range is established for their selector values.

1. **First selector read:** supplies a numeric destination for a byte-zero store at selector plus 17. Later calls receive that captured selector and shifted forms of it. A subsequent ordinary byte lookup uses twice the captured selector plus 1; that lookup is a separate access, not another direct selector-global read.
2. **Second selector read:** occurs much later, after the second snapshot-global capture and further calls. It supplies the destination at selector plus 17 for the low byte of that retained snapshot.
3. **Third selector read:** follows additional calls. It supplies the destination at selector plus 17 for the low byte of the same snapshot logically shifted right by 22.

The third selector value is retained across another call sequence. It is then multiplied by 64 to address a **32-bit read**. The returned word from that memory access is retained and written to four times its own numeric value plus 20.

That computed word store precedes the fresh snapshot-global read used to capture the 33,554,432-scaled destination described above.

The three selector reads cannot be collapsed into one stable selector. Their underlying storage width and signedness are not fully established by the supplied declarations; their numeric use in the represented address expressions is established.

### Environment-word reads and byte states

A captured base receives a byte value of **8 at offset 17**, and later **5 at the same offset**.

After the write of 8, a fresh environment-word read supplies a call argument. Calls then intervene before the write of 5. After the write of 5, another fresh environment-word read supplies a call argument. The second argument value need not equal the first.

Much later, after the snapshot-global and selector-global operations, a third fresh environment-word read supplies a 32-bit store at eight times a dependency-returned quantity plus 20.

A subsequent operation is different: after more calls, a word is read at a **derived address plus 68** and stored at four times a newly returned quantity plus 20. That derived address comes from masking the earlier returned quantity to 30 bits and shifting right by 20.

The computed read may happen to alias the environment word, but that is not established. It must not be described as another guaranteed read of that global.

### Final state updates and terminal repetition

Before terminal repetition, the body performs further byte clears and computed word stores. It assigns the shifted-result global a dependency result logically shifted right by 18. The assignment does not establish a processor privilege transition.

The terminal region initially reads the unsigned byte at address 1 and writes the low byte of a dependency result shifted left by two to the selected destination plus 17.

Each subsequent iteration contains:

- A call group receiving the current shifted result and the latest byte selector shifted left by 18.
- A fresh unsigned-byte read at address 1.
- A byte store at that selector’s numeric value plus 17.
- Another call group producing the shifted result used next.

The first loop-body byte store uses the initial retained shifted result logically shifted right by 22, narrowed to a byte. At the end of that iteration, the separately retained store-value source is set to zero. All later loop-body stores therefore write zero, conditional on continued execution.

The current dependency-derived call value continues to be refreshed independently. The zero stores do not make the loop inactive.

No exit predicate, return, sleep, iteration limit, or recovery branch appears.

## Side effects

Direct side effects comprise the represented memory writes and dependency calls in order. Captured values remain distinct from later fresh reads, particularly across call boundaries.

Unknown callees must not be assumed to preserve globals, selector bytes, reachable memory, ownership, or machine state. Direct stores may also affect later global reads if storage aliases.

No atomicity, synchronization, reentrancy, interrupt safety, or thread safety is established. Partial progress is observable. No rollback or graceful error path is visible if an access faults or a dependency fails.

The storage requirements cannot be expressed as one buffer length: destinations depend on numeric scaling, global observations, byte selectors, and dependency results.

## Dependencies

The supplied mapping identifies F-b0f82a5bd7be only. It provides no opaque function IDs for the indirect callees. Their identities and individual contracts remain **documented_only**; assigning invented IDs would imply unavailable provenance.

Visible dependency interfaces include zero through four explicit argument positions, 32-bit results, 64-bit results subsequently split into halves, and secondary result channels used as addresses or integers.

Target identity, hidden arguments, clobbers, memory effects, ownership effects, failures, and return behavior are unknown. Similar call-target expressions do not independently establish identical implementations.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening stores:** With P = 2, H = 3, V = 0x1234, returning opening calls, and accessible destinations, the first stores write 0x1234 at address 4 and 96 at address 2. The next pair writes 0x1234 at 256 and 96 at 128. Three pairs then write 0x1234 and 256; four final pairs write zero and 256.

2. **Narrowing and aliasing:** With P = 512, the opening P-derived halfword value is zero. Its stores still occur. With P = 0 and writable address zero, all 18 opening stores alias, and their order remains significant.

3. **Clear-state count:** A trace reaching the late byte phase contains five explicit clear-state zero assignments at the positions specified above. Six seed-derived halfword clears do not imply six global assignments.

4. **Selector boundaries:** An ordinary lookup byte of 255 selects address 272. A direct selector-global value of 300 instead selects address 317; it must not be narrowed to a byte.

5. **Snapshot retention:** If the first snapshot-global capture yields 3 and calls later change the global to 9, the associated shifted word store writes 96, not 288.

6. **Distinct late snapshots:** If the second snapshot is 0x014000A5, its low-byte store writes 0xA5 and its right-by-22 store writes 5. If the second and third selector reads yield 300 and 400, those stores target addresses 317 and 417 respectively.

7. **Retained selector and fresh destination:** Continuing that example, later mutation of the selector global does not replace retained selector 400: the computed word read addresses 25,600. If the subsequent fresh snapshot-global read yields 2, the captured destination base is 67,108,864, with the later word store at base plus 20.

8. **Environment changes:** If the environment-word reads after byte states 8 and 5 yield different values, the corresponding calls receive those distinct values. A later computed read at derived base plus 68 is not automatically substituted with either value.

9. **Completion and faults:** Reaching the terminal loop with continuing operations produces no normal return; later loop-body stores write zero. Reaching the twelve zero-address halfword stores with address zero inaccessible has no specified successful outcome or graceful error result.

## Uncertainties

- **documented_only — arithmetic:** original instruction behavior for signed overflow, left shifts, address truncation, and pointer/integer conversion is unavailable.
- **documented_only — global layout:** physical widths, overlap, and alias relationships are incompletely established, especially for the selector and clear-state globals.
- **documented_only — read ordering:** relative order of multiple source reads within one expression is not reliably established. Their required completion before the dependent destination write is established.
- **documented_only — dependencies:** no individual callee contracts or verified clobber conventions are available.
- **documented_only — representation completeness:** supplied notices describe omitted regions and overlapping symbols; the omitted behavior and original storage layout are unavailable.
- **Inferred intent only:** initialization, reset, device control, and record processing are interpretations, not contractual semantics.
- **Established completion limit:** no normal terminal-loop exit is visible; reaching that loop remains conditional.

## Evidence

This contract derives from the supplied static body’s explicit access widths, arithmetic dependencies, ordered global observations and assignments, call boundaries, and unconditional repetition.

The five clear-state assignments, three direct selector-global reads, three meaningful snapshot-global captures, and three fresh environment-word reads are independently distinguishable in that body. The computed word read at derived base plus 68 has a separate address dependency.

Embedded names, prior prose, and comments are not authoritative evidence of intent. No implementation access, machine-instruction inspection, dependency inspection, or runtime tests have been performed. Acceptance examples are deductions under stated prerequisites, not observed execution results.
