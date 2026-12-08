<!-- Trusted provenance: F-be39be9ccd3c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-be39be9ccd3c

## Purpose

F-be39be9ccd3c is a state-mutating routine with no declared explicit parameters or result. The supplied static representation shows a lengthy prefix of dependency calls, memory reads, byte writes, 32-bit writes, and bit-field transformations, followed by an unconditional repeating call-and-write cycle.

No application-level service is established. Repeated clearing, scaled addressing, and propagation of related values suggest initialization or state linkage, but those descriptions are **inferred intent**, not contractual meanings.

The established behavioral scope is:

- Consume implicit entry state, stack-associated values, existing memory, and dependency results.
- Derive call arguments and memory destinations from those values.
- Perform ordered byte and 32-bit mutations, including low-address mutations.
- Invoke F-de87e5a99b91 once on the represented prefix.
- Enter a tail with no represented normal exit.

The representation reports invalid instruction data, removed unreachable regions, and overlapping global symbols. Accordingly, this contract describes the represented path conditionally; it does not establish that the recovered boundaries and operations fully describe an original executable.

## Interface

### Entry and inputs

There are no declared explicit parameters. Required implicit inputs nevertheless include:

- An entry-time control-transfer value that contributes to the first call target.
- An entry base used for a byte write at offset 1 and a 32-bit read at offset 0x74.
- An unsigned 32-bit entry value used in shifts, masks, and byte truncation.
- Another entry base whose byte at offset 1 selects low-address write destinations.
- Stack-associated input values.
- Ordinary and secondary dependency results.
- Memory at fixed and computed locations.

The actual calling convention, register requirements, stack layout, and valid entry conditions are **documented_only**. Absence of declared parameters does not imply independence from caller state.

### Outputs and termination

No explicit return value is declared.

If all required accesses succeed and dependencies return, execution reaches the unconditional tail and does not return normally. A non-returning dependency, fault, or external interruption can prevent further progress. No handling for those events is established.

Observable outputs consist of dependency invocations and memory effects. There is no established success status, error status, output length, or completion notification.

### Widths and arithmetic

The representation establishes byte accesses, explicit 32-bit memory accesses, unsigned 32-bit transformations, and 64-bit results split into low and high 32-bit halves.

Byte stores retain the low eight value bits. Unsigned selector-byte reads produce values from 0 through 255. Unsigned 32-bit left shifts discard bits beyond bit 31; subsequent right shifts do not recover them.

Several address and argument calculations instead pass through signed 32-bit expressions. Signed overflow, shifts of negative values, and conversion of out-of-range values to signed types do not establish portable arithmetic behavior. Their machine-level interpretation is **documented_only** where not independently supported.

The fixed-address global associated with 0x3c is a distinct case: its value is explicitly converted to unsigned 32 bits, but its declaration and underlying read width are absent. The conversion width must not be treated as evidence of a 32-bit memory read.

Byte order is not established. Numerical truncation of a captured word selects its low eight value bits, not necessarily the byte at the lowest memory address.

### Preconditions

Uninterrupted traversal requires callable dependency targets, accessible read locations, writable destinations, and an environment permitting the reached low-address accesses. Calls must return for later operations to occur.

No visible validation enforces these requirements. Alignment, mapping, permissions, and fault behavior are environment-dependent.

## Behavior

### Ordering and captured state

The represented routine has a long prefix, one conditional value selection within that prefix, and an unconditional tail.

Dependency boundaries are observable. Unknown dependencies may modify globals, pointed-to memory, or exposed stack storage. This contract assumes neither preservation nor ownership by those dependencies.

A saved value reused after calls is distinct from a fresh memory read. Conversely, repeated selector reads are fresh observations even when their containing address is unchanged. Repeated stores remain separate events, including when their apparent address and value match.

The order below is the represented order of direct effects. It does not imply atomicity, synchronization, or a guarantee that compiler-level operations correspond one-for-one to physical bus transactions.

### Initial projection and selector writes

After two initial calls, the routine reads a 32-bit value at offset 0x74 from an implicit entry base and writes its low byte at offset 1 of that base. The next call receives the preceding ordinary result shifted left by two.

After further calls, an unsigned byte at offset 1 of a second implicit base selects a destination. The routine writes the low byte of the unsigned entry value to the numerical address equal to the selector plus 0x11.

This is not a write at the containing base plus 0x11. The destination ranges from 0x11 through 0x110 inclusive.

The same entry value contributes two different call arguments:

- Its low nine bits shifted left by 19.
- Its unsigned 32-bit value shifted left by 23, then logically right by four.

The second operation is width-sensitive and is not an unrestricted wider shift.

Several subsequent stages reread the selector and clear its selected byte destination. Calls intervene, so those clears need not target the same address.

### Early word state and paired byte writes

Returned values serve as numerical indices in several distinct destination families: sixteen times an index plus 0x14, four times an index plus 0x14, and four times an index plus 0x24. These are separate addressing relationships, not an established common structure layout.

An unsigned working value is explicitly set to zero. The represented later uses of that saved zero include word stores, call arguments, and multiplication by 0x100000 to form a byte-write base. That base is zero, making its offset-1 byte destination address 1. Later operations also explicitly write address 1.

A captured unsigned result supplies scaled values used in paired byte updates:

- One byte destination depends on four times another result plus 0x11.
- The other depends on eight times the captured result plus 0x0d.

A later pair uses a destination derived from a masked and shifted result plus 0x11, followed by another write at the eight-times-result destination plus 0x0d. The written values include byte-truncated scales and a masked, logically shifted saved quantity.

Each pair consists of ordered stores, not an atomic update.

### Repeated scaled-field updates

A later group applies scales 16, 32, 64, and 128 to the same captured unsigned result.

For each scale, the represented effects include:

- A byte store of the scaled value’s low eight bits, at address 1 on the represented path.
- A 32-bit store at the scaled value plus 0x34, initially using a shifted dependency result.
- Intervening calls.
- Another byte store and a 32-bit store to that same apparent field, now using the high 32 bits of a 64-bit result.

The low 32 bits of each split result are separately shifted left by two for another call. Signed-shift qualifications apply where the representation converts that half to a signed value before shifting.

The later store does not eliminate the earlier store event. No final-value-only publication rule is established.

Subsequent operations write a saved four-times-result quantity to a sixteen-times-index destination plus 0x14 and later clear that same apparent destination. Other writes populate offsets 0x24 and 0x14 of both a four-times-result base and a separately masked-and-shifted base.

### Conditional argument selection

A 64-bit dependency result is tested only in its low 30 bits.

If any tested bit is set, a saved argument quantity becomes zero. Otherwise, it retains an earlier unsigned four-times-result quantity. A later call receives that selected quantity logically shifted right by five.

The high 32 bits of the tested result are passed separately to another call. The condition neither exits nor bypasses the remaining prefix.

Around this selection, a selector byte is read from offset 1 of a heavily scaled base, and a derived byte is written to selector plus 0x11. Later clears reread that selector after calls.

### Table-like reads and byte propagation

A saved quantity’s low 11 bits are shifted left by 16 to form a base. Calls occur after formation of that base and before its data reads.

The routine then reads 32-bit words at offsets 8, 16, and 0, in that order. These are ordered observations, not a snapshot taken when the base was formed.

The captured words contribute to a base scaled by 0x400, selected byte writes, logical shifts, and further call arguments. One selected write uses the low byte of the offset-8 word; a later selected write uses that word shifted right by 22.

A character-sized dependency result is shifted left by two and stored as a byte at a separate computed low address. The character’s signedness and portable promotion-and-shift behavior are unresolved.

The routine later reads the byte at address 1 and uses it to select a destination at selector plus 0x11. After calls, address 1 is read again for another selected write. The destinations may differ. Stack-associated values provide a high-bit field and a low byte for these updates.

### Related word stores and clearing

A later sequence captures a selector byte, clears its selected destination, and retains the captured selector across calls. It then stores that selector as a 32-bit value at an indexed destination and stores a derived base at four times the selector plus 0x14.

Additional stages repeatedly:

- Store four times an index at sixteen times that index plus 0x14.
- Read or propagate values through four-times-index destinations plus 0x14.
- Use captured data after intervening calls.

These relationships resemble linkage, but object identities, field meanings, and ownership are not established.

Another stage clears a 32-bit location at offset 0x24 of a heavily scaled base, then reads a 32-bit value at offset 0x74. Later, it clears offset 0x24 of the captured base and passes a read from that base’s offset 0x74 to a dependency.

These are ordered clears and reads, not established reset or release operations.

### Stack exposure and F-de87e5a99b91

Two later calls receive an address into active stack storage previously assigned a derived value. One receives zero in its first two explicit arguments; another receives two equal scaled quantities before the stack address.

Whether those dependencies read, modify, or retain the address is unknown. No permission to retain it beyond the storage lifetime is established.

Before F-de87e5a99b91, an unsigned quantity is shifted left by ten and later logically right by seven, at 32-bit width. The resulting value is supplied as all three explicit arguments.

F-de87e5a99b91 is invoked once on the represented prefix. No return value is explicitly consumed at this call site.

### Later captured words and the global associated with 0x3c

A subsequent 64-bit result is split. Its low half is stored at offset 0x74 of a derived base and later at a separate four-times-index destination plus 0x74. Its high half is shifted left by three for call arguments.

Further stages combine masked 30-bit and 31-bit quantities, logical shifts, selector-based byte writes, and repeated 32-bit stores.

The global associated with fixed address 0x3c is then evaluated and converted to an unsigned 32-bit value. The underlying access width is unknown. The converted value is captured and:

- Stored through an explicitly 32-bit destination.
- Passed to a dependency.
- Stored again at the same saved destination after intervening calls.

There is no represented second evaluation of that global for the repeated store. A dependency changing the global does not, by itself, change the captured value used by the second store.

Later, the routine captures another unsigned 32-bit word from a four-times-index destination plus 0x14. That captured word supplies several successive fields, including its upper half and ultimately its top byte. Other word reads in this region are separate captures and must not be substituted for it.

### Direct byte mutation near the end of the prefix

Near the end of the prefix, a newly returned unsigned 32-bit value is shifted left by two. Its low eight bits are stored directly at a low address determined by the saved top byte of the earlier captured word.

The destination is 0x1c plus that top byte logically shifted right by seven. Therefore:

- A top byte from 0x00 through 0x7f selects address 0x1c.
- A top byte from 0x80 through 0xff selects address 0x1d.

The stored byte is the new result’s low six bits shifted left by two; it ranges from 0x00 to 0xfc in multiples of four.

Immediately afterward, without an intervening dependency call, the routine reads a selector byte from a separately derived base plus 1 and clears the byte at selector plus 0x11.

This direct-address store is distinct from the selector-based clear. Its ordering matters: the selector read follows the direct store. No disjointness is established. If the direct store aliases the selector’s storage, it can affect that read; if the selected clear destination aliases the direct-store destination, the clear can overwrite the newly stored byte.

Further calls follow, including arguments derived from the saved top byte and the masked new result. Another selector-based clear occurs before preparation for the tail.

### Unconditional tail

Immediately before the tail, a returned unsigned value is masked to 30 bits and shifted right by 25, producing a quantity from 0 through 31. A selected byte is cleared, a call receives twice that quantity, and another call supplies the initial carried result.

Each iteration makes a call with the carried result and the carried unsigned quantity logically shifted right by eight. It then performs further calls, rereads a selector, clears selector plus 0x11, forwards another result shifted left by two, and performs more calls.

The final result of the iteration supplies the next carried result through a left shift by two and the next unsigned quantity through a left shift by 26.

The first iteration’s right-shifted argument is zero because its initial source is at most 31. Later iterations use the different derivation and are not generally zero.

There is no represented exit condition.

## Side effects

Established direct effects include byte writes, explicit 32-bit writes, computed-address reads, low-address accesses, and dependency invocations. Evaluation of the global associated with 0x3c has an unknown underlying access width despite its explicit unsigned 32-bit conversion.

The routine establishes no transaction, rollback, synchronization, atomicity, bounds validation, ownership transfer, allocation, release, cleanup, or error-recovery guarantee.

Unknown dependencies may introduce additional effects. Stack-address exposure does not establish ownership transfer or safe retention.

## Dependencies

**F-de87e5a99b91**

- Invoked once before the repeating tail, if execution reaches it.
- Receives three equal derived unsigned arguments.
- Has no explicitly consumed return value at this site.
- Effects, ownership, errors, and termination are **documented_only**.

**Unidentified dependencies**

The remaining computed targets and an additional direct target have no supplied opaque function IDs. They cannot be assigned established identities from the available mapping.

Observed call shapes include zero through four explicit arguments, 32-bit results, split 64-bit results, secondary results, and stack-address arguments. No common signature or preservation contract is established.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial projection.** If the initial 32-bit read yields 0x123456ab, the following byte write stores 0xab at offset 1 of the same implicit base.

2. **Selector addressing.** A selector value of 0x20 selects numerical address 0x31, not the selector’s containing base plus 0x11.

3. **Fresh observation.** If a dependency changes a selector from 0x20 to 0x40, a subsequent fresh selector-based write targets 0x51.

4. **Intermediate visibility.** A scaled field’s initial 32-bit store and later high-half replacement are both represented events.

5. **Conditional selection.** A tested result with only bit 30 set leaves the earlier argument quantity unchanged. Bit 0 set selects zero.

6. **Width-sensitive shift.** An unsigned value of 0x00400000 shifted left by ten at 32 bits becomes zero; the following right shift by seven remains zero.

7. **Global conversion and reuse.** If evaluation of the global associated with 0x3c converts to 0x11223344, both later destination stores use that captured value despite an intervening change to the global. This criterion says nothing about the global’s read width.

8. **Direct-store lower destination.** If the earlier captured word is 0x7f123456, its top byte selects address 0x1c. If the new unsigned result is 0x1234567f, the stored byte is 0xfc.

9. **Direct-store upper destination.** A captured word of 0x80123456 selects address 0x1d. The following selector read and selected clear occur after that direct store, with no intervening call.

10. **Overwriting clear.** If the direct destination is 0x1c and the following selector read yields 0x0b, the clear also targets 0x1c. Both stores occur in order.

11. **Dependency and termination.** Reaching F-de87e5a99b91 supplies equal arguments. If all subsequent calls return and accesses succeed indefinitely, the tail continues without normal return.

## Uncertainties

The following remain **documented_only**:

- Reliability of recovered control flow, boundaries, and omitted regions.
- Actual calling convention and implicit entry requirements.
- Identities and behavior of unidentified dependencies.
- Signed overflow, signed shifts, and address-conversion semantics.
- The declaration and underlying read width of the global associated with 0x3c.
- Memory mapping, alignment, byte order, and fault handling.
- Aliasing among computed destinations, selectors, globals, and stack storage.
- Application-level field meanings and invariants.
- Stack mutation or retention by dependencies.
- Ownership, allocation, release, synchronization, and reentrancy.

Initialization and linkage remain possible interpretations only.

## Evidence

Established static evidence consists of represented access widths where explicit, offsets, masks, shift counts, dependency argument relationships, captured-value reuse, and control-flow ordering.

In particular, the representation establishes an unsigned 32-bit conversion of the global associated with 0x3c—not its underlying read width—and a distinct direct byte store at 0x1c or 0x1d immediately before a fresh selector read and selected clear.

Warnings about invalid instruction data, removed unreachable regions, and overlapping symbols limit confidence in correspondence to executable behavior.

No runtime tests have been performed. Acceptance examples are deductions under stated conditions, not observed outcomes.
