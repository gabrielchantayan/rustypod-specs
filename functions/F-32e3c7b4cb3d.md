<!-- Trusted provenance: F-32e3c7b4cb3d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-32e3c7b4cb3d

## Purpose

F-32e3c7b4cb3d performs an ordered sequence of dependency calls, byte publications, and 32-bit field updates, followed by an unconditional repeating call-and-write sequence.

The supplied static representation establishes effects and data dependencies, but not an application-level purpose. Repeated scaling, masking, and offset-based accesses suggest manipulation of encoded references or structured state. That interpretation is not a required behavior.

The supported contract is conditional on execution reaching each operation, memory being accessible, call targets being valid, and dependencies returning as represented. Under those conditions, the routine:

- Publishes an incoming byte before forwarding its explicit argument.
- Derives addresses and values from implicit entry state, dependency results, and memory samples.
- Preserves selected samples across calls while refreshing other selectors.
- Exposes the address of local stack storage to two dependencies.
- Invokes F-de87e5a99b91 once on the displayed path.
- Reaches a repeating tail with no displayed normal exit.

## Interface

### Explicit input

One argument carries 32 uninterpreted bits. The first indirect dependency receives those bits unchanged.

No direct dereference, validation, or semantic interpretation of this argument is established. It is not proven to be a pointer, length, handle, or selector.

### Implicit inputs

Behavior also depends on:

- An incoming address-bearing value whose offset-1 byte selects the first publication destination.
- An incoming byte used as the first publication value.
- An incoming control-address value involved in selecting the first call target.
- Additional machine-result values outside the displayed ordinary return signatures.
- Incoming stack-associated values used for byte extraction.
- Existing memory, including the byte at absolute address 1 and an overlapping global associated with address 0x3C.
- Results and side effects of unresolved dependencies.

The complete entry convention, required stack extent, and initialization obligations are **documented_only**.

### Outputs and completion

No explicit return value or status result is established. Outputs are dependency interactions and memory effects.

The displayed tail repeats unconditionally. If execution reaches it and all dependencies continue returning, the routine does not return normally. Faults, exceptions, nonlocal transfers, and nonreturning dependency behavior remain unspecified.

### Widths and arithmetic

The representation distinguishes byte accesses, 32-bit word accesses, 32-bit arithmetic values, and selected 64-bit dependency results.

- Byte publications retain eight bits of their source.
- Explicit word accesses transfer 32 bits.
- Unsigned right shifts discard low-order bits and introduce zeros.
- A represented 64-bit result may have separate consumers for its low and high 32-bit halves.
- Masks apply at their displayed positions; they cannot generally be moved across scaling or shifting.

Unsigned 32-bit arithmetic has a low-32-bit interpretation in the representation. Several address calculations instead pass through signed 32-bit multiplication or left shifts. Overflowing signed arithmetic and character-promotion behavior are **documented_only**. A wrapping machine interpretation must not be silently promoted to a portable arithmetic guarantee.

## Behavior

### Ordering and selector publications

Calls are observable sequencing boundaries. Dependencies are not established to preserve globals, selector sources, or destinations. Repeated stores separated by calls therefore remain distinct effects.

A recurring publication reads an unsigned byte from a source address plus 1, adds 0x11 to the byte’s numeric value, and writes one byte at that resulting absolute address. Its destination lies between 0x11 and 0x110 inclusive.

The selector source is not the destination base. A selector read from a large address can still select a low absolute destination.

Each displayed selector access is a fresh read unless the selector is expressly retained. Retaining an address calculation does not retain the byte stored there.

### Entry publication and early updates

The first direct effect reads the incoming offset-1 selector and publishes the incoming byte at selector plus 0x11. Only afterward does the first indirect call receive the explicit 32-bit argument.

Following further calls, the routine rereads the incoming selector source and publishes zero. Another call group precedes another fresh-selector zero publication. These publications need not share a destination.

Early word updates use dependency-derived destinations, including values scaled by 4 or 16 with an added offset of 0x14. Stored values include zero, a result scaled by 4, and a retained scaled result.

A locally established unsigned zero contributes zero-valued shifted and multiplied expressions during this phase. This local fact does not imply that memory remains zero across calls.

The routine also performs paired byte updates:

- One destination is a dependency result scaled by 4, plus 0x11.
- Another is a different retained result scaled by 8, plus 0x0D.

The first pair publishes a scaled result and a previously retained byte. After intervening calls, another pair uses a masked-and-shifted destination for its first write and a differently derived byte for its second write. These are separate publications, not one final-state assignment.

### Four scaled destinations with offset 0x34

A retained dependency result supplies bases scaled by 16, 32, 64, and 128, in that order. Each scale participates in two publications:

1. A byte receives the low eight bits of the scaled base, followed by a 32-bit write at base plus 0x34 containing another dependency result shifted left by two.
2. After calls produce a represented 64-bit result, the byte is published again and the offset-0x34 word receives that result’s high 32 bits.

The low half of each wide result, shifted left by two, is then forwarded separately.

The byte destination reduces to absolute address 1 through the established local zero calculation; the last repeated publication also names that absolute byte directly. Thus the sequence repeatedly changes a global byte that later operations may sample. Calls between publications prevent an assumption that its contents remain unchanged.

### Offset 0x24 fields and low-30-bit conditional

Subsequent calls precede a word write of a retained scaled value and, later, a zero overwrite at the same offset-0x14 destination.

Another result produces a base scaled by 4. The routine writes:

- That base itself at base plus 0x24.
- A previously derived value shifted left by five at base plus 0x14.

Related writes later occur at a different base formed by masking the original result to 30 bits and shifting right by 20.

A represented 64-bit result is then tested only in its low 30 bits:

- If those bits are zero, the earlier scaled value is retained.
- If any is set, the selected value becomes a left shift of an established local zero, yielding zero.

Neither the high half nor bits 30–31 of the low half affect this choice. The high half is forwarded independently. A later dependency receives another dependency result as its first argument and the selected value shifted right by five as its second.

Selector-based publications occur around this sequence and must retain their positions relative to calls.

### Derived record and stack storage

A saved unsigned value is masked to its low 11 bits and shifted left by 16 to form a record address. Consequently, the represented address lies between zero and 0x07FF0000, on a 0x10000 boundary.

The routine subsequently reads three 32-bit words in this order:

| Relative offset | Established use |
|---|---|
| 8 | Supplies a low-byte publication and, later, a publication after an unsigned right shift by 22. |
| 16 | Is shifted right by five and then scaled for calls and address calculations. |
| 0 | Is multiplied by 1024 to form a selector-source address. |

These accesses establish neither a complete record schema nor an atomic snapshot.

A 32-bit local stack slot is assigned a saved derived value. Much later, two separate calls receive its address:

- One has two zero-valued preceding arguments.
- Another has two equal scaled-value preceding arguments.

The slot is not shown being reinitialized between those exposures. Its contents at the second exposure cannot be assumed equal to its original assignment if the first dependency can write it. Permitted access extent, retention, and lifetime requirements remain unknown.

### Two distinct samples of absolute byte address 1

The middle portion contains two explicitly separate reads of the byte at absolute address 1. Their ordering and different uses are material.

Before the first read, a stack-associated 32-bit value has already been sampled and retained across calls. The routine then:

- Reads absolute byte address 1 and retains the unsigned selector value.
- Writes the earlier stack sample shifted right by 27 to retained selector plus 0x11. This publication is between zero and 31.
- Executes intervening dependency calls.
- Reads absolute byte address 1 again.
- Uses this refreshed selector to choose the destination for the low byte of a different stack-associated value.

The second read does not replace the retained first selector in subsequent calculations.

After the refreshed-selector publication, a dependency receives four arguments derived from the **first** selector, in this order: the selector, twice the selector, the selector again, and four times the selector. These are bounded by 255, 510, 255, and 1020 respectively.

The first selector also supplies a later base obtained by masking to 22 bits and multiplying by 32. Because the saved value is a byte, that mask does not change it; the base lies between zero and 8160.

Later, the routine samples a different derived selector source and uses that new retained byte in linking operations. That later replacement must not be confused with the earlier reread of absolute address 1.

### Linking and field propagation

The middle-to-late portion combines selector publications with word operations at offsets 0x14, 0x24, and 0x74.

One retained selector contributes to a computed destination where a word is written, and to another destination at selector scaled by 4 plus 0x14. Further calls precede additional offset-0x14 writes and reads.

A later sequence:

- Writes zero at offset 0x24 of a computed base.
- Reads a 32-bit word at offset 0x74 of that base and retains it as another base.
- Executes calls.
- Writes zero at offset 0x24 of the retained base.
- Reads its offset-0x74 word and forwards that word to a dependency.

A subsequent wide result supplies its high half for a scaled offset-0x14 destination, while its low half is passed onward separately. Other calls precede another write of the retained field value.

This resembles link propagation, but it establishes no allocation, reference validity, or ownership rule.

### Bounded call and offset 0x74 publications

A dependency result is masked to 30 bits and shifted right by 26, yielding a field from zero through 15. After a left shift by ten and a right shift by seven, its derived value is eight times that field.

F-de87e5a99b91 receives this value as all three arguments. Each argument is therefore a multiple of eight from zero through 120. The shifts in this bounded calculation do not lose significant bits.

Later, another represented 64-bit result is split:

- Its low half is written at a computed base plus 0x74.
- Its high half, shifted left by three, is forwarded separately.
- After intervening calls, the retained low half is written at another computed destination plus 0x74.

The second word publication reuses the retained low half; it does not obtain a new wide result.

### Converted global value associated with 0x3C

A later expression obtains the value of an overlapping global associated with absolute address 0x3C and converts that value to unsigned 32-bit form.

The converted result is retained. The routine writes it twice to the same computed offset-0x14 destination, with dependency calls between the writes. The first intervening call also receives the converted result.

This establishes a 32-bit **converted value** and two 32-bit destination stores. It does not establish a 32-bit physical source load. The global’s declaration, storage extent, and underlying access width are absent.

The second store uses the saved conversion result rather than resampling the global.

### Final propagation and repeating tail

Further operations sample explicit 32-bit words at derived offset-0x14 locations, propagate saved values, and use shifted portions in arguments and destination calculations. These include right shifts by 8 and 16 and scaled destinations based on saved words.

Some writes repeat an earlier publication after calls; others replace a field with a shifted sample or with a computed base. No checksum, parser, or byte-order conversion purpose is established.

Near the tail, a dependency result is masked to 30 bits and shifted right by 25, yielding zero through 31. Twice that value is forwarded before loop entry.

Each displayed iteration:

- Calls dependencies using a carried argument and a carried field shifted right by eight.
- Reads a selector at a retained derived source and publishes zero.
- Calls dependencies using a result shifted left by two.
- Obtains a result used to construct the next carried argument and field.

The first shifted-field argument is zero because its initial value is at most 31. Thereafter, the carried field comes from a dependency result shifted left by 26; the initial bound no longer applies. Signed-shift uncertainty applies to that construction.

No termination condition, cancellation check, iteration bound, or normal return is displayed.

## Side effects

Direct effects include byte reads and writes, explicit 32-bit word reads and writes, evaluation of the global associated with 0x3C, and publication of a stack address to dependencies.

Offsets 0x0D, 0x11, 0x14, 0x24, 0x34, and 0x74 do not establish one common object layout. Different bases may refer to unrelated storage.

No bounds, null, alignment, or call-target checks are displayed. Successful progress requires each reached access and call to be valid in the actual environment. Low absolute addresses cannot be presumed invalid merely from ordinary hosted-process conventions.

Computed locations may alias each other, selector sources, stack storage, or overlapping globals. Consequently:

- Fresh reads cannot be replaced with saved selectors.
- Retained selectors cannot be replaced with refreshed reads.
- Stores separated by calls cannot be collapsed.
- Saved samples remain distinct from subsequent memory contents.

No direct allocation, release, or ownership transfer is established. Dependencies may perform such actions; their contracts are unknown.

No explicit error status, rollback, cleanup, or retry path appears. Earlier effects can precede a failure. Atomicity, concurrency safety, reentrancy, and memory-order guarantees are **documented_only**.

## Dependencies

| Dependency | Established interaction | Unresolved contract |
|---|---|---|
| F-de87e5a99b91 | One displayed call with three equal, bounded arguments. | Meaning, result convention, effects, ownership, failure, and termination. |
| Unresolved indirect dependencies | Ordered calls carrying scaled values, masked fields, wide-result halves, implicit results, and stack addresses. | Identities, complete signatures, target validity, global preservation, access extent, and all semantic guarantees. |
| Additional unresolved target | Receives two zeros followed by a dependency-derived value shifted left by two. | Identity and behavior. |

Unresolved call sites are not assigned invented stable function identities. Separate sites are not assumed to share a dependency contract.

## Acceptance examples

These examples are conditional static obligations, not executed tests.

1. **Entry order.** If the incoming selector is 5 and the incoming byte is 0xAB, the first write publishes 0xAB at 0x16 before the explicit argument is forwarded.

2. **Fresh selector.** If calls change that selector to 9, a later fresh-selector zero publication targets 0x1A rather than 0x16.

3. **Distinct global samples.** Suppose the retained stack sample is 0xA8000000, the first absolute-address-1 sample is 5, the second sample is 9, and the other stack-associated value has low byte 0xCD. The identified publications are 0x15 at 0x16, then 0xCD at 0x1A. The later four arguments remain 5, 10, 5, and 20; the later first-selector-derived base is 160.

4. **Byte truncation.** A publication whose source has low 16 bits 0x1234 writes 0x34. Adjacent bytes are not included in that direct write.

5. **Conditional boundary.** A wide result with nonzero high half but zero low 30 bits retains the earlier selected value. Setting any low-30-bit position selects zero. Bits 30–31 alone do not select zero.

6. **Wide-result separation.** In an offset-0x34 update, low half 3 and high half 7 produce a high-half store of 7 and a separately forwarded shifted-low-half argument of 12.

7. **Named dependency bound.** An extracted field of 15 gives F-de87e5a99b91 three arguments of 120.

8. **Converted global reuse.** If evaluation and conversion of the 0x3C-associated global yield 0x11223344, both identified destination stores use 0x11223344 despite intervening source changes. This makes no claim about source storage or physical load width.

9. **Stack mutation remains possible.** If the first stack-address dependency changes the exposed slot, the contract does not require restoration before the second exposure.

10. **Tail behavior.** An initial tail field of 31 still yields a first shifted-field argument of zero. Later iterations need not do so. If all calls return, the displayed tail continues without normal completion.

## Uncertainties

The following are **documented_only**:

- Fidelity of executable reconstruction, given invalid-instruction and omitted-reachability warnings.
- Complete entry convention and implicit machine-state requirements.
- Signed overflow, signed left shifts, and character signedness.
- Endianness, alignment requirements, and address wrapping.
- Whether represented wide results are scalar returns or paired machine results.
- The 0x3C-associated global’s declaration, storage width, and physical access width.
- Dependency identities, hidden outputs, memory effects, ownership, and termination.
- Stack-pointer retention and permitted access extent.
- Meaning and accessibility of low-address memory.
- Fault handling, nonlocal transfers, synchronization, and actual runtime termination.

These gaps prevent a complete standalone callable API contract. They do not justify invented validation, preservation, cleanup, or ownership guarantees.

## Evidence

**Established static evidence:** explicit 32-bit argument forwarding; ordered byte and word effects; separate saved and refreshed samples of absolute byte address 1; continued use of the first saved selector; conversion and reuse of the 0x3C-associated global value; wide-result splitting; the low-30-bit conditional; stack-address exposure; one bounded invocation of F-de87e5a99b91; and an unconditional repeating tail.

**Inferred intent:** scaling and recurring field offsets may represent encoded references or structured state. This interpretation is not an acceptance requirement.

**Evidence limitations:** the supplied representation reports invalid instruction data, omitted unreachable regions, and overlapping global storage. Dependency contracts and some machine-state relationships are absent.

No runtime tests have been performed. No execution trace, observed fault, memory snapshot, or independent implementation evidence is available.
