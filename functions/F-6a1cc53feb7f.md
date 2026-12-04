<!-- Trusted provenance: F-6a1cc53feb7f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6a1cc53feb7f

## Purpose

F-6a1cc53feb7f performs an ordered sequence of indirect invocations, computed-address memory accesses, and global-state updates, followed by an unconditional repeating stage. No normal return is represented.

A domain-level purpose is not established. Repeated clearing and scaled-address writes suggest initialization or state programming, but that is **inferred intent**, not a contract requirement. No destination is established to be an allocated object, device register, conventional record, or valid buffer.

This contract describes the supplied static representation. It preserves distinct sampling events and repeated writes, including where dependencies or external activity could make those distinctions observable.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit use is visible. |
| Second argument | 32-bit opaque value | No explicit use is visible. |
| Third argument | Pointer to a nominally signed 16-bit element, used through 32-bit numeric address expressions | Supplies direct and scaled write destinations and address-derived values. |
| Fourth argument | 16-bit opaque value | Supplies repeated opening halfword writes. |

Let **P** mean the numeric third-argument address and **V** the fourth argument. These are contract notation, not source identifiers.

The nominal pointer type does not establish an array interface. A destination at 64 times P is a scaled numeric address, not an element 64 positions beyond P.

### Additional entry state

The recovered argument list is not a complete established calling interface. Execution also consumes:

- A return-link-related entry value used to construct the first indirect target.
- A 32-bit register-derived entry value shifted left by four for the first invocation.
- A signed 16-bit register-derived entry value shifted left by five for early halfword writes.

The calling convention and required provenance of these values are **documented_only**.

### Outputs and completion

There is no established scalar result, output object, length, or success indication. Outputs are memory effects and dependency interactions.

If execution reaches the terminal loop and subsequent operations continue successfully, it does not return. Earlier faults, dependency nonreturn, exceptions, and external interruption remain possible.

### Preconditions for progress

Each reached indirect target must be executable under the actual calling convention. Every reached memory access must have a valid address, width, and alignment for the platform.

These conditions are not visibly checked. Accessible storage at P alone is insufficient: accesses also use scaled addresses, dependency-produced addresses, globals interpreted numerically, and numeric addresses zero, one, and 68.

## Behavior

### Widths, arithmetic, and access relationships

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities.

- Selector-byte reads are unsigned, producing 0 through 255.
- Byte and halfword stores retain the low 8 and 16 bits respectively.
- Word accesses are 32 bits.
- Represented 64-bit results are sometimes separated into low and high 32-bit components. Whether the actual interface returns one 64-bit quantity or separate register results is unresolved.
- Explicit unsigned right shifts are logical.
- Unsigned 32-bit arithmetic has the represented 32-bit width; it must not be silently widened into unbounded address arithmetic.
- Signed shifts, signed overflow, and pointer-to-integer interpretation require platform confirmation and remain **documented_only**.

Offsets are byte offsets. Word locations at a base plus 4, 12, or 20 establish access relationships, not field names, object sizes, or ownership metadata. Aliasing between computed destinations, low addresses, and global storage is not excluded.

### Opening invocations and halfword writes

Four indirect invocations precede the first direct store:

1. An invocation receiving twice P and the additional 32-bit entry value shifted left by four.
2. An invocation without explicitly represented arguments.
3. An invocation receiving twice P in both represented argument positions.
4. Another invocation without explicitly represented arguments.

Their memory effects and preservation properties are unknown.

The opening halfword writes then occur in these ordered groups:

| Group | Ordered writes |
|---|---|
| Initial pair | V at twice P; then the truncated entry-derived value shifted left by five at P |
| First scaled pair | V at 128 times P; then that entry-derived halfword at 64 times P |
| Next three pairs | V at 128 times P; then the low 16 bits of P shifted left by seven at 64 times P |
| Final four pairs | Zero at 128 times P; then the same P-derived halfword at 64 times P |

Repeated writes are separate operations, even when their destinations or values coincide.

### Three initial global samples and six clears

The initial address-producing global is read as a 32-bit value **three times before the clearing stores**:

- The **first sample** is retained for four later destinations.
- The **second sample** supplies the destination scaled by 32.
- The **third sample** supplies the first destination, scaled by 64.

The six halfword zero stores occur in this order:

| Store | Destination |
|---|---|
| First | 64 times the third sample |
| Second | 32 times the second sample |
| Third | 1,048,576 times the first sample |
| Fourth | 524,288 times the first sample |
| Fifth | 1,048,576 times the first sample |
| Sixth | 524,288 times the first sample |

There is no represented dependency invocation between these three reads. Nevertheless, equality of the samples requires an explicit stability assumption; the representation does not justify replacing them with one shared read.

A separate global, called the **repeated-clear global** here, is then cleared and is cleared again at later phase boundaries. Unknown intervening dependencies prevent treating it as continuously zero.

### Dependency-driven halfword programming

Subsequent indirect chains receive explicit zeros, earlier results, shifted results, address-derived values, and components of represented 64-bit results. Results are consumed without visible validity or error discrimination.

A substantial middle stage forms addresses from high result components shifted left by 16. Its halfword-write relationships include:

- Twice a derived address.
- The derived address itself.
- The address plus its low 24 bits logically shifted right by 14.
- 256 times the address.
- That scaled address plus a dependency-produced offset.

The first such programming group writes zero at the doubled address, zero at the masked-offset destination, an address-derived halfword again at the doubled address, and another address-derived halfword at the unscaled address.

Later groups carry halfwords from preceding groups, repeat writes to doubled destinations, and invoke dependencies before offset-dependent writes. One stored extraction selects the low 30 bits, shifts right by 20, then left by 15 before halfword truncation; its resulting 16-bit pattern is either zero or 32,768.

A later group derives a smaller address by selecting the low 24 bits of a larger address and shifting right by eight. It writes a truncated dependency result at twice the smaller address and an address-derived halfword at the smaller address. Two further pairs write that result-derived halfword at twice the larger address and zero at the larger address.

Four halfword clears follow, alternating twice between the larger address’s unsigned upper 16 bits multiplied by 8,388,608 and by 4,194,304.

No transaction boundary, rollback, or contiguous-buffer interpretation is established.

### Explicit zero-address stage

A subsequent sequence uses explicitly zero-valued intermediates. Its twelve represented halfword stores all write zero to numeric address zero.

There is no visible null rejection or protective branch before this stage. Whether zero is mapped, meaningful, or faulting is unknown.

Afterward, a dependency-produced address receives zero halfwords at twice that address and at the address itself. Four later dependency sequences supply secondary register-derived addresses. Their zero-store groups contain four, four, four, and two halfword writes, alternating doubled and unscaled destinations.

### Byte-directed accesses and word programming

A recurring operation reads an unsigned selector byte and writes a byte at the selector’s numeric value plus 17. Such a destination lies between 17 and 272 inclusive. This is not automatically an object-relative write.

Selector-read addresses include scaled bases plus one, addresses derived from prior selector values, and numeric address one. Source bytes include:

- Explicit zero.
- Low bytes of shifted dependency results.
- Low bytes of 32-bit memory reads.
- Truncated upper portions of saved 32-bit values.

These reads recur after dependency chains. Reusing a previously sampled selector would change the represented behavior.

Word programming includes stores at scaled bases plus 20, stores of scaled addresses, copies of memory contents, and zero stores. Some word reads provide later values or construct further destinations. Dependencies between a read and its use do not turn that saved value into a fresh read.

Two later record-like access groups read words at a computed base and base plus 4, use the first word to construct a selector-byte address, and copy the low byte of the second word to the selected destination. A base-plus-12 address is passed to dependencies. These relationships do not establish a record type or extent.

### Late global sampling chronology

Two additional global roles must be distinguished:

- The **cleared-state global** is represented through 32-bit reads and assignments.
- The **destination-selector global** supplies numeric bases, but its underlying storage width and overlap relationships are unresolved.

These names describe uses, not domain semantics.

#### Cleared-state global

Its meaningful chronology is:

1. It is initially assigned zero before the long byte-directed stage.
2. Much later, it is read after a computed word store and before a dependency chain. This saved sample subsequently supplies a word value shifted left by five, stored at a dependency-derived destination scaled by four plus 20. Intervening calls do not justify substituting a fresh global read or assuming the saved sample was zero.
3. After additional programming stages, the global is explicitly cleared again.
4. Five indirect invocations follow that clear. A zero word is then written at a dependency-derived address scaled by four plus 20.
5. Only after that computed word store is the cleared-state global reread. This second saved sample supplies later byte values and dependency arguments, including its low byte, its value shifted right by six, and its value shifted right by 22.
6. After further calls and a word read through a saved destination-selector sample, another computed word store occurs. The cleared-state global is then read again to construct a destination: this fresh sample is multiplied by 33,554,432, and 20 is added. That destination is retained across a dependency chain before the word store occurs.

The post-clear reads need not return zero. Dependencies and potentially aliasing writes occur between the clear and those reads.

#### Destination-selector global

Its distinct samples have different uses:

1. An earlier sample supplies a direct zero-byte destination at the sample plus 17. That saved sample also supplies later arguments and participates in subsequent byte-selector address construction.
2. Much later, after the cleared-state global’s second sample has been saved and another dependency chain has completed, a **fresh read** of the destination-selector global supplies a byte destination at that value plus 17. The source is the low byte of the saved cleared-state sample.
3. Following further invocations, the destination-selector global is **read again**. This later sample supplies a byte destination at its value plus 17; the stored byte comes from the saved cleared-state sample shifted right by 22.
4. After five more invocations, the saved later selector sample—not a new read of that global—is multiplied by 64 to locate a 32-bit read. That word then supplies both a value and a destination for a word store at four times the loaded word plus 20.

None of these sampling boundaries may be collapsed based on an assumed dependency-preservation rule.

### Separate word reads involving numeric address 68

A late sequence reads a word through a previously computed base and shifts that word left by ten. It then writes byte value 8 at that base plus 17.

The word at numeric address **68** is read for a dependency invocation receiving the shifted value, the address-68 sample, and the shifted value again. After that invocation and four more invocations, byte value 5 is written at the same saved base plus 17.

The word at address 68 is then read **separately** for another dependency invocation. Calls separate the two samples; they need not agree.

Still later, another read of the word at address 68 supplies a word store at eight times a fresh dependency result plus 20.

A subsequent word read uses **68 plus a computed offset**. The offset selects the low 30 bits of that dependency result and shifts them right by 20, yielding 0 through 1,023. Its loaded word is copied to another dependency-derived destination scaled by four plus 20.

Thus the final source-read address ranges from 68 through 1,091, without an established alignment guarantee. Even when the offset is zero, this is a later read, not reuse of an earlier address-68 sample.

### Final state updates and terminal loop

Near the end, a 32-bit dependency result is logically shifted right by 18 and assigned to a separate **late-result global**. At assignment, the value is between zero and 16,383. Subsequent calls prevent guaranteeing its later contents.

Further byte-selector reads at numeric address one, zero-byte writes, and computed word stores precede the loop.

Immediately before loop entry, a dependency result is shifted left by two. The function reads the unsigned byte at numeric address one and writes the low byte of that shifted result to the selected address plus 17.

Each loop iteration then performs:

- Five ordered indirect invocations.
- A fresh unsigned byte read at numeric address one.
- A byte store at the newly selected address plus 17.
- Five further ordered indirect invocations.
- Preparation of a shifted result for the next iteration’s first invocation.

The first body store uses the low byte of the initial shifted result logically shifted right by 22. Its carried source is then explicitly set to zero, so every later body store writes zero.

The selector is reread each iteration. Destinations may change. There is no represented exit condition or normal return.

## Side effects

Direct effects include repeated halfword stores, twelve halfword zero stores to numeric address zero, unsigned selector-byte reads, byte stores, word reads and writes, global clears, distinct global samples, and the late-result assignment.

Unknown dependencies may introduce additional effects. No general preservation guarantee applies to globals, memory, or ownership state.

No direct allocation or release operation is identified. Passing an address does not establish borrowing, retention, release, or continued validity.

No locking, atomicity, synchronization, memory-barrier behavior, or interrupt policy is established. Represented access order does not establish hardware ordering.

There is no visible validation result, error return, recovery branch, or rollback. If execution stops, earlier side effects may remain.

## Dependencies

The supplied map identifies only F-6a1cc53feb7f. No opaque function IDs are supplied for its indirect callees; their identities remain **documented_only** rather than being invented.

Established dependency characteristics include:

- Zero through four explicitly represented arguments.
- Results consumed as 32-bit values or separate components of represented 64-bit values.
- Secondary register-derived results used as addresses and arguments.
- Computed targets, including an entry-state-dependent first target.

Similar target-construction patterns do not establish identical callees. No invocation is assumed to preserve globals, preserve memory, return normally, or follow an ownership convention.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Distinct initial samples.** If the three initial global reads yield 1, 2, and 3 in that order, with arithmetic and accesses succeeding, the six clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one sample for all six is incompatible.

2. **Opening repeated writes.** After the first scaled pair, the next seven pairs comprise three V writes and then four zero writes at 128 times P, each followed by the P-derived halfword at 64 times P.

3. **Truncation.** A halfword source of 65,537 stores the 16-bit pattern 1. No saturation or range error is represented.

4. **Numeric zero.** If prior operations complete, the explicit zero-address stage attempts twelve zero halfword stores. An argument-validation exit would add unsupported behavior.

5. **Unsigned selection.** A selector byte of 255 selects numeric destination 272, not a destination computed from signed −1.

6. **Saved versus fresh cleared-state values.** If the sample preceding the shifted word store is 3, that store uses the represented result of shifting 3 left by five, even if a dependency changes the global before the store.

7. **Post-clear mutation.** If the cleared-state global becomes 64 before its post-clear reread, the saved sample supplies low byte 64 and logical right-shift-by-six value 1. Treating it as zero is incompatible.

8. **Selector sampling.** If the two late selector-global reads yield 7 and 9, their direct byte destinations are 24 and 26. The subsequent word read uses 576, from the saved later sample times 64.

9. **Address-68 separation.** Different values at the two call-related address-68 reads may supply different arguments. A later copy must use its own read, not either earlier sample.

10. **Terminal transition.** If the initial shifted value is 4,194,304, the first loop-body store writes 1. Later body stores write zero, with freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and additional entry-state requirements.
- Callee identities, contracts, ownership effects, and preservation behavior.
- Signed arithmetic, pointer conversion, endianness, and alignment requirements.
- Incompletely typed global widths and overlapping storage.
- Memory mappings, especially low numeric addresses.
- Ordinary-memory versus special-mapping interpretation.
- Actual multiword return conventions.
- Fault, interruption, and nonreturn behavior.
- Behavior in omitted regions and any domain-level purpose.

The supplied representation reports omitted unreachable regions and overlapping global symbols. Those reports limit completeness and typing confidence; they do not establish additional executable behavior.

## Evidence

**Established static evidence:** explicit widths; opening write order and repetition; three ordered initial global reads; six sample-specific clears; dependency-derived accesses; twelve zero-address halfword stores; unsigned selector semantics; saved-versus-fresh late global samples; distinct address-68 reads; the late-result assignment; and an unconditional terminal loop.

**Inferred intent:** initialization or state programming may explain the patterns. No requirement depends on that interpretation.

**Unknown:** dependency semantics, full interface, ownership, machine-specific arithmetic, mappings, and omitted-region behavior.

No runtime tests have been performed. Acceptance examples describe conditional consequences of static evidence, not observed execution.
