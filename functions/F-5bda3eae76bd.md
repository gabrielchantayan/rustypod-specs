<!-- Trusted provenance: F-5bda3eae76bd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5bda3eae76bd

## Purpose

F-5bda3eae76bd performs a finite, ordered prefix of indirect calls and memory updates, then enters an unconditional repeating sequence. The supplied representation contains no normal return path.

Its established effects are calls, shared-state assignments, and memory accesses at numerically derived addresses. Direct stores have widths of 8, 16, and 32 bits. The address calculations do not establish ordinary arrays, validated object layouts, or a conventional pointer-based API.

**[INFERENCE]** The finite prefix followed by persistent processing could represent initialization and continued operation. No device, protocol, application role, or interpretation of the written constants is established.

This contract describes static evidence in the supplied representation. It does not certify the recovered interface, arithmetic, or control flow against an executable.

## Interface

### Explicit arguments

| Argument | Represented form | Visible use |
|---|---|---|
| First | 32-bit value | No explicit use in the supplied body. |
| Second | 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to a signed 16-bit element | Supplies a direct store destination and numeric operands for additional addresses. |
| Fourth | 16-bit value | Supplies repeated initial halfword stores. |

The initial contents pointed to by the third argument are not explicitly read. Its numeric address is multiplied by factors including 2, 64, and 128. Those results are absolute derived destinations, not element offsets relative to the argument.

The absence of explicit uses of the first two arguments does not establish their irrelevance under the actual calling convention.

### Additional entry state

Visible behavior also depends on:

- An additional 32-bit entry value shifted left by four for the first call.
- An additional signed 16-bit entry value shifted left by five for initial store data.
- A link-related entry value that contributes to the first indirect target.

These are effective inputs outside the represented four-argument interface. Their provenance and caller obligations are **documented_only**.

Later behavior consumes 32-bit call results, 64-bit results split into low and high 32-bit components, and secondary register outputs. The secondary outputs are not fully described by ordinary return-value declarations.

### Completion and preconditions

There is no explicit returned result and no visible normal completion. If all calls return and all accesses succeed, execution reaches the final loop and remains there.

Execution requires executable call targets, compatible calling conventions, permitted accesses at every reached address and width, and meaningful entry-register and secondary-output values. A valid third-argument pointer alone is insufficient: derived destinations include numeric address zero.

No visible validation enforces these conditions. Faults, blocking, nonreturning dependencies, and external termination have no defined recovery transition in this representation.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. Byte and halfword narrowing retains the low 8 and 16 bits, respectively. Unsigned right shifts are logical.

Several address calculations use represented signed 32-bit operands. Signed overflow and left shifts of negative values do not establish portable arithmetic semantics. Claims requiring modulo-\(2^{32}\) arithmetic are conditional on that interpretation.

Byte order, unaligned-access handling, address-space mapping, and access atomicity are **documented_only**. Numeric address relationships must not be interpreted as proof of valid objects.

### Opening calls and initial halfword stores

Four indirect calls occur before the first direct store. Visible arguments include twice the third argument’s numeric address and the additional 32-bit entry value shifted left by four. One call receives twice the third argument’s address in both visible argument positions. Two opening calls have no explicit arguments.

For the initial stores, define these descriptive quantities:

- **Input address:** the third argument’s numeric address.
- **Entry halfword:** the low 16 bits of the additional signed entry value shifted left by five.
- **Address halfword:** the low 16 bits of the input address shifted left by seven.

The first store writes the fourth argument as 16 bits at twice the input address. The second writes the entry halfword at the input address.

Eight ordered pairs follow. Each pair first writes at 128 times the input address, then at 64 times the input address:

| Pair | Data at 128 times the input address | Data at 64 times the input address |
|---|---|---|
| 1 | Fourth argument | Entry halfword |
| 2–4 | Fourth argument | Address halfword |
| 5–8 | Zero | Address halfword |

These are distinct ordered stores, including repeated stores of identical data. Aliasing does not remove events; for ordinary writable memory, later stores determine overlapping final contents.

### Three reads supplying six zero stores

Call the shared 32-bit address-producing location **Address source**.

After the eight pairs, Address source is read three separate times before the six following stores:

| Read, in evaluation order | Use of the captured value |
|---|---|
| First | Supplies the last four destinations. |
| Second | Supplies the second destination. |
| Third | Supplies the first destination. |

The six 16-bit zero stores then target, in order:

1. 64 times the third read.
2. 32 times the second read.
3. 1,048,576 times the first read.
4. 524,288 times the first read.
5. 1,048,576 times the first read again.
6. 524,288 times the first read again.

There is no intervening indirect call within these three reads and six stores. The reads are nevertheless separate evaluations, not one captured value. Equality or inequality of their results is not established. The last four destinations reuse the retained first result without reloading Address source.

### Five assignments to a shared clear-state location

Call the separately represented shared location **Clear state**. Its assignment width is not independently established by the supplied declaration material.

Five explicit assignments of zero occur:

| Assignment | Position in the observable sequence |
|---|---|
| First | Immediately after the six zero stores derived from Address source. |
| Second | After four intervening calls: a four-zero-argument call, a no-explicit-argument call, a two-zero-argument call, and another no-explicit-argument call. |
| Third | After eight further calls that propagate and shift returned values. |
| Fourth | After the extended halfword-transformation region and before the zero-operand call region. |
| Fifth | After that region’s fourteen calls and twelve halfword stores to numeric address zero; before the returned-address clearing groups. |

These are five writes, not a single initialization assumed to persist. Indirect dependencies may mutate the location between assignments.

### Halfword transformations and zero-address writes

Between the third and fourth Clear state assignments, indirect calls produce values used in halfword address and data calculations. Represented 64-bit results are split into low and high 32-bit components. Both components can become call arguments, while high components also supply subsequent shifts and addresses.

Recurring constructions form a base by shifting a 32-bit component left by 16. Direct halfword destinations include:

- Twice that base.
- The base itself.
- The base plus its low 24 bits shifted right unsigned by 14.
- 256 times the base.
- 256 times the base plus a later call result.

These relationships establish numeric destinations, not a contiguous layout. Under 32-bit bit-vector arithmetic, a base formed by a left shift of 16 has a zero low halfword. Further left shifts followed by halfword narrowing therefore produce zero in several stores. Other data derives from masked bit fields or later results; not every halfword value in this region is established as zero.

Following the fourth Clear state assignment, fourteen indirect calls precede twelve 16-bit zero stores whose computed numeric destination is zero. The operands establishing these destinations are visibly zero, rather than unknown returned addresses.

No access-permission test precedes the block. A fault on its first store can prevent all later effects. If address zero accepts these accesses, all twelve remain distinct writes. The fifth Clear state assignment follows.

Returned-address clearing then comprises:

- One primary-result address receiving a pair of zero stores, first at twice that address and then at the address.
- Three successive secondary-output address groups, each receiving that pair twice.
- A final secondary-output address group receiving one pair.

Thus, this region contains sixteen halfword stores across five returned-address groups. Calls separate the groups.

### Selector-mediated byte writes

Many later updates first load an unsigned byte from a computed address, then use that byte directly as the numeric base for a byte store at offset 17. Their final destinations range from 17 through 272 inclusive.

The loaded byte is not scaled as an index into pointer-sized entries. Data includes zero, low bytes of shifted call results, low bytes of loaded words, and low bytes of unsigned-right-shifted words.

Intervening calls separate many selector accesses. A repeated selector-read address is still evaluated again and may yield a different destination.

These operations are distinct from direct byte stores at offsets 1, 17, and 28 from other computed bases. In particular, one retained base receives the constant 8 at offset 17 and later the constant 5 at that offset, with calls between the stores. No semantic state names are established for these constants.

### Shared word and shared destination-base evaluations

Two additional descriptive labels are required:

- **Working word:** a shared 32-bit location with two explicit zero assignments and three explicit reads.
- **Destination source:** a shared symbol read three times to obtain numeric destination bases. Its underlying load width is **documented_only**; the consumed values participate in represented 32-bit address calculations.

These labels distinguish source references. They do not assert that storage is disjoint from Clear state, Address source, or other symbols.

Their sequence is:

| Event | Established ordering and use |
|---|---|
| Working word: first zero assignment | After the final returned-address clearing pair, before the later word/selector processing. Its assigned expression is zero because its operand has been established as zero. |
| Destination source: first read | Later, after intervening calls and selector updates. The freshly read value supplies a byte-store destination at that value plus 17; the data is zero. |
| Working word: first read | Later still, after further calls and direct updates. The read occurs after a word store based on a high return component and before another call sequence. Its retained result, shifted left by five, supplies a subsequent 32-bit store. |
| Working word: second zero assignment | Much later, after the second retained-base group’s selector update using a word shifted right unsigned by 22 and subsequent calls. |
| Working word: second read | After five intervening calls and a 32-bit zero store at a call-derived base plus 20. This freshly read value is retained across further calls. |
| Destination source: second read | After further calls. This fresh base receives the low byte of the retained second Working word read at offset 17. |
| Destination source: third read | After another intervening call sequence. This fresh base receives the low byte of that same retained Working word value shifted right unsigned by 22, at offset 17. The new base is retained for subsequent addressing. |
| Working word: third read | After further calls, a 32-bit load from 64 times the retained third destination base, and a store of that loaded value at four times itself plus 20. This fresh Working word read, multiplied by 33,554,432, supplies a retained destination base. Following additional calls, a 32-bit store at that base plus 20 writes the previously loaded data. |

The second Working word read is not repeated for its two byte-data uses. Conversely, the second and third Destination source evaluations are fresh reads, not reuse of one captured base.

Neither zero assignment proves any later Working word read returns zero. Calls intervene, direct accesses may alias shared storage, and the supplied overlap warning prevents assuming independent symbols.

### Word accesses, address 68, and address-only arguments

Numerous 32-bit stores use scaled numeric bases plus 20, including scaling by 4, 8, and 16. Data includes zero, retained selectors, shifted shared values, scaled results, and words loaded elsewhere.

Numeric address 68 is explicitly read as a 32-bit memory source on three distinct occasions:

1. After the direct byte assignment of 8 at offset 17 of a retained base, as an argument to an indirect call.
2. After intervening calls and the later assignment of 5 at that offset, as an argument to another indirect call.
3. Much later, as the data source for a 32-bit store at eight times a call-produced value plus 20.

These are fresh reads. The representation does not capture one address-68 value for all three uses.

After the third fixed-address read, a separate 32-bit read uses a computed base plus 68. That base comes from masking a call result to 30 bits and shifting right unsigned by 20. Under the represented unsigned arithmetic, it ranges from 0 through 1023. This fourth read is distinct even if its computed base happens to be zero.

Some retained-base groups explicitly load 32-bit words at offsets 0 and 4. They also form an address twelve bytes beyond a base and pass it to an indirect dependency. The offset-12 expressions do **not** establish direct loads or stores there. Whether a dependency accesses that address, and at what width, is unknown.

### Final shared assignment and repeating behavior

Late in the finite prefix, a 32-bit call result is shifted right unsigned by 18 and assigned to a separately represented shared result location. The assigned value is between 0 and 16,383 inclusive. Further calls and memory updates follow before the loop.

Immediately before loop entry, a fresh unsigned byte is read from numeric address 1. Its value selects a byte-store destination at selector plus 17. The data is the low byte of a call result shifted left by two.

Each iteration has two call sequences. The first receives the current shifted value and the retained selector shifted left by 18. It is followed by a fresh byte read from address 1 and a byte store at the new selector plus 17. The data for this store is a retained prior value shifted right unsigned by 22 and narrowed to a byte. The second call sequence establishes the next current value from a result shifted left by two.

The prior value used for that right-shift-derived store initially equals the pre-loop shifted value. It is explicitly set to zero at the end of the first iteration. Consequently, that store writes zero from the second iteration onward. Its destination remains freshly selected each iteration.

There is no visible exit condition, iteration limit, cancellation check, or return transition.

## Side effects

Direct effects comprise ordered indirect calls, shared-state assignments, and 8-, 16-, and 32-bit memory accesses. Repeated stores may be independently observable; describing only final contents is insufficient.

No transaction, rollback, or recovery action appears. Earlier effects are not visibly undone if a later call or access interrupts execution.

No direct operation establishes allocation, release, reference counting, or ownership transfer. Unknown dependencies may perform such operations. Passing a numeric address does not establish borrowing, retention, ownership, or release obligations.

Synchronization, reentrancy, interrupt safety, and thread safety are **documented_only**. Device-backed memory could make repeated accesses significant, but such a memory map is not established.

## Dependencies

F-5bda3eae76bd is the only supplied opaque function identity. No opaque identities are supplied for its indirect dependencies; they remain **documented_only**, without invented IDs or semantic names.

Visible dependency boundaries have zero through four explicit arguments. Results are consumed as 32-bit quantities, split 64-bit quantities, and secondary register outputs. The first target depends on entry execution state; later targets use fixed numeric relationships in the representation.

Similar target-expression patterns do not establish identical dependencies. Separate call sites do not establish different semantic dependencies.

No dependency is established to return normally, preserve shared state, preserve pointed-to memory, obey a particular ownership rule, or access an address merely because it receives that address.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering.** If the opening calls return and accesses succeed, the fourth argument is stored at twice the input address before the entry halfword is stored at the input address. The eight pairs then follow in their specified order.

2. **Separate address-source reads.** If the three Address source reads yield 1, 2, and 3, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. If all three yield 1, the destinations instead begin 64 and 32. Neither scenario requires the reads inherently to differ.

3. **Wrapping boundary.** Under 32-bit wrapping-address arithmetic, an input address of 33,554,432 yields zero when multiplied by 128. No visible rejection precedes the corresponding store.

4. **Zero-address fault.** If halfword stores to zero fault, interruption at the first of the twelve explicit zero-address stores is consistent with the representation. The fifth Clear state assignment is then not reached.

5. **Selector interpretation.** A selector byte of 255 selects numeric destination 272. Replacing this with pointer-table indexing would change the behavior.

6. **Shared mutation and retention.** If calls change Working word after its second zero assignment, its second explicit read consumes the then-current value. Subsequent calls do not turn its retained byte-data operand into a fresh read. The two associated destination bases nevertheless come from separate Destination source reads.

7. **Repeated address-68 reads.** If memory at 68 changes between the two argument-producing reads, the calls receive their respective fresh values. The later store-source read is evaluated independently again.

8. **Offset-12 formation.** If a retained base is 4096, forming and passing 4108 does not itself require a direct memory access at 4108. Any dependency access remains outside the established direct effects.

9. **Shared-result range.** A result of 4,294,967,295 shifted right unsigned by 18 produces 16,383 for the final shared-result assignment.

10. **Persistent loop.** If calls return and accesses succeed indefinitely, execution repeats indefinitely. From iteration two onward, the specified right-shift-derived byte store writes zero to the destination selected by that iteration’s fresh address-1 read.

## Uncertainties

The following remain **documented_only**:

- Recovered function boundary, calling convention, register inputs, and secondary outputs.
- Indirect dependency identities, effects, memory contracts, and ownership behavior.
- Signed arithmetic and address-conversion semantics.
- Memory map, permissions, byte order, alignment, and atomicity.
- Unspecified shared-symbol widths and all shared-storage alias relationships.
- Meanings of selectors, recurring offsets, constants, and packed transformations.
- Reachability in the intended environment, fault handling, and external termination.

The supplied material warns about removed unreachable regions and overlapping shared symbols. Those warnings limit structural confidence; they do not establish omitted behavior, stable globals, disjoint storage, validation, or a return path.

## Evidence

**Established static evidence:** The supplied representation contains the three ordered Address source reads, six dependent stores, five Clear state zero assignments, two Working word zero assignments and three reads, three Destination source reads, three fixed-address-68 reads, separate computed-base-plus-68 read, address-only offset-12 arguments, and unconditional final loop described above.

**[INFERENCE]:** Initialization followed by persistent processing is a possible intent, not an acceptance requirement.

**Unknown:** Executable behavior, platform semantics, and dependency contracts have not been independently verified.

No runtime tests have been performed. This contract uses only the supplied static representation; no executable, implementation repository, or external documentation has been inspected.
