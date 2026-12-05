<!-- Trusted provenance: F-a33a3e0c94bd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a33a3e0c94bd

## Purpose

F-a33a3e0c94bd performs a long sequence of indirect calls and computed-address memory accesses, followed by an unconditional loop containing further calls and byte writes. The supplied representation contains no normal return path.

Its observable result is an execution trace: calls, reads, writes, and changes to shared state. Final memory contents alone do not characterize the behavior. Repeated stores, intermediate nonzero values, selector rereads, and low-address accesses are significant.

**Established static evidence:** the representation includes 8-, 16-, and 32-bit memory accesses, 32-bit address calculations, extraction of low and high 32-bit portions from apparent 64-bit call results, and a terminal loop without an exit condition.

**Inferred intent:** some sequences resemble initialization, clearing, or control-state programming. No particular device, protocol, subsystem, or application purpose is established.

**Contract boundary:** this document describes the supplied static representation. It does not establish actual-machine reachability, correctness of the displayed entry interface, or successful execution in any memory environment.

## Interface

### Explicit inputs

| Input | Displayed form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use is shown. |
| Second | Opaque 32-bit value | No explicit body use is shown. |
| Third | Address displayed as pointing to a signed 16-bit quantity | Used as a numeric address, scaled to form other addresses, and directly written through with a 16-bit store. |
| Fourth | Opaque 16-bit value | Stored repeatedly in the initial halfword-write sequence. |

There is no explicit length, capacity, allocation descriptor, or error-output parameter.

The third input does not establish an array or contiguous writable region. Multiplying its numeric address by 64 or 128 is not an ordinary element offset from that address. Supplying one writable halfword does not satisfy the represented access requirements.

### Additional incoming state

The displayed arguments are insufficient to describe an independently callable interface. The body also consumes:

- An incoming code-location-like value used to determine the first indirect target.
- An incoming 32-bit quantity shifted left by four for the first call.
- An incoming signed 16-bit quantity used in initial stores.
- Shared address-scaling and control-state storage.
- Additional call-result register state whose production is not completely expressed by the displayed return assignments.

These values have no supplied validation or initialization contract.

### Output, errors, and preconditions

No explicit return value or error result is defined. If execution reaches the terminal loop, every subsequent dependency returns, and all accesses succeed, execution continues indefinitely.

There is no visible bounds check, null check, alignment check, rollback, or fault recovery. Continuing through the represented path requires callable indirect targets and accessible memory for every reached access, including halfword writes to address zero and selector-routed byte writes to low addresses.

Faults, traps, nonreturning dependencies, and external interruption can prevent later effects. Their handling is **documented_only**: no concrete recovery or error-signaling behavior is supplied.

## Behavior

### Widths and arithmetic

Addresses and general integer calculations are displayed as 32-bit quantities. Halfword stores retain 16 bits; byte stores retain 8 bits. Narrowing is truncation, not saturation.

Address formulas below use a **conditional 32-bit bit-vector interpretation**: arithmetic retains the low 32 bits. This makes relationships explicit without claiming that signed overflow, signed left shifts, or pointer conversions have been resolved for the underlying machine.

Unsigned right shifts are zero-filling. Apparent 64-bit results are divided into low and high 32-bit portions. Whether this is a genuine 64-bit dependency return or a representation of multiple result registers remains unknown.

Each represented memory operation remains distinct even when its destination and value equal those of an adjacent operation. Aliasing can make differently expressed addresses refer to the same storage.

### Entry calls and initial halfword writes

Four indirect calls precede the first direct stores. The first receives the doubled numeric third-input address and the additional incoming 32-bit quantity shifted left by four. The third receives two explicit arguments, both equal to the doubled third-input address. The second and fourth have no explicit arguments shown.

For this section, let **P** denote the numeric third-input address, **V** the fourth input, and **S** the incoming signed 16-bit quantity. These are documentary labels.

The following 16-bit stores occur in order, without intervening dependency calls:

1. V at 2P.
2. The low 16 bits of S shifted left by five at P.
3. V at 128P.
4. The low 16 bits of S shifted left by five at 64P.
5. Three pairs consisting of V at 128P, then the low 16 bits of P shifted left by seven at 64P.
6. Four pairs consisting of zero at 128P, then that same address-derived halfword at 64P.

Thus, the nominal 128P destination receives four V stores followed by four zero stores. Address aliasing does not remove any of these operations or change their represented order.

### Shared-seed reads and clearing

The shared 32-bit address seed is read **three separate times before the six associated stores**:

- The first read captures the value used for the four widely scaled destinations.
- The second read determines the destination scaled by 32.
- The third read determines the destination scaled by 64.

Let the three observed values, in read order, be **A**, **B**, and **C**. The subsequent 16-bit zero stores occur in this order:

| Store order | Destination |
|---|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

No indirect call separates these reads or stores. Nevertheless, neither nonvolatile storage nor stability against external activity is supplied. The three observations must not be merged into one captured value. Their equivalence is conditional on the shared seed actually remaining stable across all three reads.

All three reads precede the first store. Consequently, aliasing between a clearing destination and the shared seed does not retroactively change any of these already captured destination calculations.

A reset-like shared location is then assigned zero.

### Call-mediated transitions

Several indirect-call groups follow, separated by further zero assignments to the reset-like location. Some calls receive only zeros. Others receive earlier results, including a result shifted left by eight or repeated in multiple argument positions.

These calls have no supplied purity, preservation, or termination guarantees. A direct zero assignment does not establish the value of a shared location after intervening calls. Later reads must use the state observed at their own positions in the trace.

### Result-derived halfword programming

A substantial region derives address-like quantities from the high 32-bit portions of apparent 64-bit dependency results. Several such quantities are formed by shifting a high portion left by 16.

The region contains ordered groups of halfword stores using these relationships:

- Twice an address-like quantity.
- That quantity plus its low 24 bits shifted right by 14.
- The quantity directly.
- The quantity multiplied by 256.
- That scaled address plus a displacement supplied by another dependency result.

The first such group writes zero at the doubled destination, zero at the masked-offset destination, an address-derived halfword at the doubled destination again, and another address-derived halfword directly at the base. Later groups use zeros and previously captured halfwords at corresponding destinations. Dependency calls separate many groups.

One displacement-bearing store uses a halfword formed by masking a captured 32-bit value with 0x3FFFFFFF, shifting right by 20, then shifting left by 15 before narrowing. Other displacement-bearing stores explicitly write zero. In these groups, the displacement-bearing store precedes the store at the undisplaced scale-256 destination.

Under the conditional bit-vector model, a base formed by shifting left by 16 has a zero low halfword. Narrowing that base, or narrowing it after a further left shift, therefore produces zero even when the full address is nonzero. Such width consequences do not authorize omitting the stores.

Near the end of this region:

- A destination is derived by retaining a base’s low 24 bits and shifting right by eight; halfwords are stored at twice that destination and at the destination itself.
- Two further pairs write a narrowed dependency result at twice the earlier base and zero directly at that base.
- Four zero stores alternate between two destinations scaled from the base shifted right by 16: scales 8,388,608 and 4,194,304.
- The reset-like shared location is assigned zero again.

This is not established to be a contiguous-buffer fill.

### Explicit zero-address region

A following region initializes working numeric quantities to zero, performs indirect calls, and then issues twelve 16-bit zero stores whose displayed destination calculations all evaluate to address zero.

The twelve stores are not a null check, an omitted operation, or one coalesced store. No guard is visible.

After another reset-like zero assignment and call chain, a dependency-derived address receives a zero halfword at twice the address and then at the address itself.

Four further call groups supply additional result-register state used as halfword destinations. The first three groups each perform two pairs of zero stores, doubled address first and direct address second. The fourth performs one pair. The provenance, validity, and lifetime of these destinations are unresolved.

### Selector-mediated byte writes and word state

The subsequent region interleaves many indirect calls with byte and 32-bit word accesses.

A recurring routing operation reads an unsigned byte from a computed selector address, then uses that byte as a numeric destination component for a byte write at component plus 17. Such a destination is between addresses 17 and 272 inclusive. No larger object base is retained by this routing operation.

Selector-address calculations include doubling, quadrupling, and scales of 16, 64, 128, 1,024, 2,048, and 8,388,608, often followed by addition of one. Some calculations use dependency results; others use previously captured selector bytes or values read from memory.

Routed byte values include:

- Low bytes of shifted dependency results.
- Low bytes of 32-bit memory reads.
- Zero.
- Bytes obtained from higher portions of captured 32-bit values.

Calls frequently separate a value-bearing write from a later zero write. Where the selector is read again, that read is a new observation. The later write can target a different address.

The word accesses commonly use computed bases plus 20. Other reads use offsets 4 and 68. Some later grouped word reads use offsets zero and four, while an address at offset 12 is passed to dependencies. These relationships do not establish a complete object layout.

Additional direct effects include paired byte writes at captured base plus 17 and base plus one, in that order. Another captured base receives byte value 8 at offset 17, then calls occur, then byte value 5 is written at that same captured destination.

A shared 32-bit quantity at fixed address 68 is read on multiple occasions. Scratch-like and reset-related shared storage is also reread and used in later address calculations. Those reads are not interchangeable with earlier assignments.

### Distinct direct byte write at offset 28

Later in the byte/word region, a dependency supplies a 32-bit result. Let **R** denote that captured result and **Q** its numeric value multiplied by four under the conditional address model.

A **direct 8-bit store** writes the low byte of Q at address **Q plus 28**. The stored byte is derived from the scaled result itself, not from the final destination after adding 28.

This store follows a call chain that occurs after a selector-routed clearing operation. Immediately after the direct store, with no intervening dependency call, another selector operation reads a byte at **8,388,608R plus one** and writes zero at the observed byte plus 17.

Further calls follow, including a call receiving Q and R shifted left by 25. After those calls, the selector at 8,388,608R plus one is read again for another routed zero write.

The direct offset-28 store is distinct from all selector-routed offset-17 writes, paired direct writes at offsets 17 and one, and word writes at offset 20. If its destination aliases the immediately following selector address, that selector read occurs after the direct write and can observe its effect.

### Final preparation and terminal loop

Near the end, an unsigned 32-bit dependency result is shifted right by 18 and assigned to a supervisor-related shared location. A later independent result is also shifted right by 18; equality between the two is not established.

Each shifted result is at most 16,383. Shifting either captured result right by another 19 therefore yields zero. Calls receiving that expression receive zero under the displayed unsigned widths.

Further word writes include a captured selector value stored through result-register-derived addressing, explicit zero stores, and scaled dependency-result values stored at computed bases plus 20.

Immediately before the terminal loop:

- An unsigned selector byte is read from address one.
- A dependency result shifted left by two supplies a byte written at selector plus 17.
- That shifted 32-bit value is retained as the first iteration’s byte-value source.

Each completed iteration contains five indirect calls before a fresh selector-byte read from address one and its associated byte write. Five further calls follow the write.

The first iteration writes the low byte of the captured initial source shifted right by 22. At the end of that iteration, this particular source is explicitly set to zero; later iterations therefore write zero through newly read selectors.

The last dependency result in an iteration, shifted left by two, supplies an argument for the next iteration. The selector observed during the current iteration also supplies a shifted argument for the next iteration. There is no represented exit condition.

## Side effects

The function directly modifies shared storage and individually computed addresses. No synchronization, transaction, restoration, or rollback is visible.

Read timing matters independently of call timing. In particular:

- The three initial seed reads are distinct even without intervening calls.
- The direct offset-28 byte store precedes the immediately following selector read.
- Selector rereads after calls can route writes differently.
- Computed-address writes can alias shared storage or future read locations.

A fault or nonreturning dependency can leave an arbitrary completed prefix of the represented effects. No later clearing operation is guaranteed to execute.

No explicit allocation or release operation is identifiable. Using a dependency-produced value as an address does not establish allocation, ownership transfer, retention permission, or lifetime. Whether dependencies allocate, release, retain, or invalidate memory is **documented_only**.

## Dependencies

F-a33a3e0c94bd is the only resolved opaque function identity supplied.

**F-unresolved-001** is a documentary opaque identifier for the unresolved indirect-call dependency set. It does not assert a single shared target, implementation, or API.

The represented call sites have zero to four explicit arguments, ignored or consumed results, apparent 32-bit returns, apparent 64-bit returns, and additional result-register outputs outside complete displayed signatures.

Targets are calculated from code-location-like quantities and offsets. Repeated offset patterns do not establish target identity.

Calling convention, register preservation, global mutation, ownership behavior, error signaling, reentrancy, and termination remain unknown. No dependency may be assumed to preserve shared storage or keep previously produced addresses valid.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial repeated stores remain observable.**  
   With V equal to 0xABCD and accessible distinct destinations, 128P receives four 0xABCD halfword stores followed by four zero halfword stores. Observing only the final zero is insufficient.

2. **Halfword narrowing truncates.**  
   With positive S equal to 0x0801, the initial shift-by-five stores contribute 0x0020. This example does not require a rule for shifting negative signed values.

3. **Separate seed observations determine separate destinations.**  
   If the three seed reads return 1, 2, and 3 respectively, the six zero halfword stores target addresses 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. All three reads precede these stores.

4. **Stable seed equivalence is conditional.**  
   If stable shared storage makes all three seed observations equal to K, the destinations reduce to 64K, 32K, and two alternating pairs at 1,048,576K and 524,288K. The equality does not remove the three reads.

5. **A selector becomes a low destination component.**  
   An unsigned selector byte of 0xA0 routes its byte write to address 0xB1. It does not preserve a presumed enclosing object base.

6. **The direct offset-28 store uses the scaled value.**  
   If the relevant dependency result R is 3, Q is 12. The direct store writes byte 0x0C at address 40. Next, the selector at address 0x01800001 is read for a routed zero write, before the following dependency calls.

7. **Selector rereads are independent.**  
   If separate selector reads return 0x20 and 0x30, their routed destinations are 0x31 and 0x41. Intervening calls need not preserve the selector.

8. **Zero-address writes are not skipped.**  
   Reaching the explicit zero-address region entails twelve zero halfword stores at address zero. Rejection of the first access does not imply execution reaches the remaining eleven.

9. **The loop has no normal completion.**  
   If calls return and accesses succeed, execution repeats indefinitely. Its first loop write uses the captured source shifted right by 22; subsequent loop writes use zero, each through a fresh selector read.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the displayed entry interface and additional execution-state inputs.
- Exact indirect targets and dependency contracts.
- Signed overflow, signed left shifts, address wrapping, and pointer conversion.
- Endianness, alignment requirements, permissions, and memory mapping.
- Shared-storage volatility, concurrency, aliasing, and overlap.
- Widths or layouts of shared locations not explicitly established by typed accesses.
- Operand-read ordering within expressions where no separate ordering is shown.
- Validity and lifetime of dependency-produced addresses.
- Fault, interrupt, and nonreturning-call behavior.
- Reachability and the effects of regions reported as removed or omitted.

The represented order of the three seed reads and six subsequent stores is established; the values observed by those reads are not. The direct byte store’s width, scaled address/value relationship, and precedence over the following selector operation are likewise established without proving successful runtime execution.

## Evidence

This contract uses the supplied static representation as evidence, not the prior draft or reviewer feedback as authority.

The representation explicitly supports three separate seed observations before the six clearing stores. It also explicitly supports the direct byte store at a four-times-result address plus 28, followed immediately by a selector read and routed zero write.

Other established evidence includes access widths, repeated-store ordering, dependency-result dataflow, low-address operations, and the unconditional terminal loop. Supplied notices about removed regions and overlapping shared storage limit whole-function conclusions.

No dependency inspection, implementation access, runtime execution, smoke run, or tests have been performed. No successful execution, subsystem identity, ownership convention, or dependency purity is asserted.
