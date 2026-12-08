<!-- Trusted provenance: F-ef105bd1f8bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ef105bd1f8bf

## Purpose

F-ef105bd1f8bf performs an ordered sequence of dependency calls, selector-directed byte stores, and numerical-addressed 32-bit memory updates. It then enters an unconditional repeating call-and-clear cycle.

The established behavior is memory-facing and arithmetic. Repeated clearing and numerical linking may manipulate structured state; that is **inferred intent**, not an established allocation, initialization, destruction, serialization, or device-control contract.

This specification describes the path represented by the supplied static evidence. Invalid-instruction warnings, omitted unreachable regions, and overlapping global symbols limit correspondence with actual executable behavior.

## Interface

### Inputs and outputs

No explicit parameters or ordinary return value are declared. Execution nevertheless consumes:

- An incoming register-carried address for initial selector reads.
- An incoming link-register value determining the first indirect call target.
- Separate 32-bit stack payloads at represented offsets `0xe0` and `0x1a0`.
- Existing bytes and words at fixed and computed addresses.
- Primary-register, secondary-register, and composite results from dependencies.

A separate 32-bit stack slot at represented offset `0x60` is assigned internally and later passed by address twice. Its incoming contents are not visibly read before assignment. These offsets identify represented storage; they do not establish a complete public stack convention.

There is no represented success value, error value, or completion notification. If execution reaches the terminal loop and dependencies continue returning normally, the function does not return normally.

### Widths and arithmetic

Selector reads are unsigned 8-bit accesses. Byte stores retain the low eight payload bits. Explicit word reads and writes are 32 bits. Composite results are treated numerically as 64-bit values with separate low and high 32-bit halves.

Unsigned right shifts introduce zeros. A thirty-bit mask followed by a right shift of twenty-six yields **four bits**, ranging from zero through fifteen. A twenty-eight-bit mask followed by that shift yields two bits.

The representation mixes signed and unsigned 32-bit arithmetic. Signed multiplication, signed left shifts, and overflow do not establish portable wraparound behavior. Statements involving truncation or discarded high bits are conditional on truncated 32-bit execution semantics, not unlimited-precision arithmetic.

Evaluation of the global associated with address `0x3c` is converted to an unsigned 32-bit capture. Its underlying access width is unresolved. Numerical splitting of composite results does not establish memory byte order.

### Preconditions and failure behavior

Each executed access requires valid storage of the required width; each call requires a callable target and compatible convention. Alignment requirements, fault delivery, and recovery are unresolved.

No explicit validation, rollback, or fault handling is represented. Earlier faults, nonreturning dependencies, and other transfers may prevent later effects.

## Behavior

### Access-order rules

A **selector-directed store** reads an unsigned byte from its stated selector source, then stores one byte at the numerical address equal to that selector plus `0x11`. Such destinations range from `0x11` through `0x110`; they are not established object-relative offsets.

Each selector-directed store uses a fresh selector read unless a retained capture is explicitly described. Dependencies may change selectors, globals, stack storage, and source words between accesses. A retained capture must not be replaced by a later reload.

The stages below preserve the order of direct effects and relevant call boundaries. Intervening calls remain observable operations, including calls with no represented arguments or unused results.

### Entry clears and initial word updates

The first access reads the selector one byte beyond the incoming address and clears its selected destination. The first indirect call then receives zero; its target derives from the incoming link-register value plus `0xffe`.

After additional calls produce a result, the entry selector is read again and its newly selected destination cleared. The result shifted left by two is then forwarded.

Subsequent call-separated updates:

- Clear the word at sixteen times a result plus `0x14`; call with zero and two copies of four times that result.
- Clear the word at four times another result plus `0x14`.
- Store four times a new result at sixteen times that result plus `0x14`.
- Clear another result-selected scale-of-four word at offset `0x14`.

An intervening dependency receives a secondary-register result between two zero arguments. That secondary result is unresolved, not established as zero.

### Byte associations and offset-`0x34` overwrites

Two retained results establish scale-of-four and scale-of-eight addresses. The low byte of the scale-of-eight value is stored at the scale-of-four address plus `0x11`. An earlier scale-of-four payload contributes its low byte at the scale-of-eight address plus `0x0d`.

After calls, the scale-of-eight byte is also stored at a destination formed from a retained result masked to thirty bits, shifted right by twenty, and increased by `0x11`. The earlier offset-`0x0d` destination then receives a replacement byte from a separately retained mask-and-shift transformation.

One retained result next supplies bases at scales sixteen, thirty-two, sixty-four, and one hundred twenty-eight. Each stage:

- Stores an identifying byte derived from its base.
- Writes a dependency result shifted left by two at base plus `0x34`.
- Makes intervening calls.
- Repeats the identifying-byte store.
- Overwrites the word with a composite result’s high half.
- Forwards the composite low half shifted left by two.

The identifying-byte destination derives from retained zero and is address `0x1`; the final repeated store explicitly addresses that global byte. The calls differ among stages. The scale-of-thirty-two stage forwards the two-bit extraction described under arithmetic.

### Word links and conditional argument selection

A later result-selected scale-of-sixteen word at offset `0x14` receives a retained scale-of-four payload and, after calls, is cleared.

Another result establishes two ordered word pairs. At its scale-of-four base, offset `0x24` receives the base itself, then offset `0x14` receives an earlier result shifted left by five. After calls, corresponding stores occur relative to a second base formed by masking the result to thirty bits and shifting right by twenty. These bases need not be disjoint.

A composite result controls a retained argument: nonzero low thirty bits replace it with zero; zero low thirty bits preserve its previous value. This condition does not skip subsequent execution. A selector-directed store still occurs, the high half is forwarded, and a later call receives another result followed by the selected argument shifted right by five.

### Stack assignment and table-like captures

Selector clears surround calls producing a retained result shifted left by four. A separate retained quantity is assigned to stack offset `0x60`.

A table-like base is formed from that quantity’s low eleven bits shifted left by sixteen, ranging from zero through `0x07ff0000`. Three separate 32-bit reads occur in this order:

1. Base plus `0x08`.
2. Base plus `0x10`.
3. Base plus `0x00`.

The offset-zero capture multiplied by `0x400` establishes a selector-source base. The offset-eight capture supplies an initial stored byte and, after calls, a replacement byte obtained by shifting right by twenty-two. The offset-sixteen capture shifted right by five feeds later address and argument transformations.

Further calls produce a character-sized result whose shifted low byte is stored at a separately computed destination. Additional selector writes and clears use retained table-derived transformations.

### Early stack capture and separate global-byte accesses

The 32-bit payload at stack offset `0xe0` is captured **before** a following selector-directed clear and dependency sequence. That sequence receives transformed table-derived arguments and forwards further results.

Only afterward is the unsigned byte at address `0x1` captured. It selects the destination receiving the earlier stack capture shifted right by twenty-seven. The payload therefore ranges from zero through thirty-one. Changes to the original stack storage during the intervening calls do not alter that captured payload.

After another call sequence, a fresh read of the byte at `0x1` selects the destination receiving the low byte of the separate stack payload at `0x1a0`. No corresponding early capture of this second stack payload is represented. Relative evaluation order of its payload read and selector read is unresolved.

The first global-byte capture remains retained. A following call receives that capture, twice it, the capture again, and four times it. Thirty-two times the capture establishes another retained base.

Before that base is used, selector clears instead use a table-derived base: thirty-two times the low twenty-two bits of a retained table transformation. Under truncated 32-bit semantics those low twenty-two bits are zero. This base is distinct from the global-byte-derived base.

### Captured selector and early offset-`0x14` word capture

A later selector read from the table-derived base plus one is captured and its selected destination cleared. After calls:

- A word at four times a result plus the global-byte-derived base receives the captured selector as a 32-bit value.
- The word at four times that selector plus `0x14` receives the global-byte-derived base.

The selector remains retained across calls and is subsequently stored at another result-selected scale-of-four offset-`0x14` destination.

A new result then causes a store of four times itself at sixteen times itself plus `0x14`. **Immediately afterward**, the word at four times that same result plus `0x14` is captured. The differently scaled addresses may alias, so the preceding store can affect this capture.

After calls, the captured word—not a reload—is shifted right by twenty-two and then left by two, and stored at another result-selected scale-of-four offset-`0x14` destination.

A further result supplies another scale-of-four payload. It is stored at the corresponding scale-of-sixteen offset-`0x14` destination, then copied after calls to a new scale-of-four destination. The result selecting that latter destination also supplies a retained left-shift-by-twenty-three payload.

### Ordered clears and address-bearing reads

The previously captured selector establishes a base equal to that byte multiplied by `0x200000`.

The function clears the word at this base plus `0x24`, then reads the word at the same base plus `0x74`. The loaded value is retained as an address-bearing quantity. A dependency receives it together with the retained left-shift-by-twenty-three payload.

Calls follow, including forwarding a result shifted right by six. Another primary result is separately retained.

The next word clear targets the **loaded address plus `0x24`**, not the earlier byte-scaled base. Afterward, the word at the loaded address plus `0x74` is read and passed directly to a dependency. The original address-bearing source is not reloaded.

Later calls receive a result shifted left by two and the separately retained primary result shifted left by twenty-three. A composite high half then selects a scale-of-four offset-`0x14` destination receiving the first retained shifted payload. After forwarding the composite low half and making further calls, another result-selected destination receives that same payload.

The retained loaded address also supplies subsequent selector sources at address plus one, freshly read across calls.

### Selector transformations and stack-address exposure

Selector writes propagate a result shifted left by two, then its thirty-bit-masked value shifted right by twenty. Another masked result supplies repeated scale-of-four arguments and a selector-source base formed by shifting right by twenty-one and multiplying by two.

Distinct selector clears follow. One unresolved dependency receives two zeros and a result shifted left by two; another receives the masked value shifted right by twenty-six.

The stack slot at `0x60` is exposed twice:

- First with zero, zero, and the slot’s address.
- Later with two equal scale-of-four arguments and the same address, after further selector writes and a scale-of-sixteen word update.

Neither call’s reading, writing, retention, or exposure of that address is established. Further call-separated scale-of-sixteen and scale-of-four offset-`0x14` stores propagate newly computed payloads.

### F-de87e5a99b91 and retained composite payloads

Further selector writes and clears precede F-de87e5a99b91. Its three arguments are equal: a thirty-bit-masked value shifted right by twenty-six, then left by ten and right by seven. The result is eight times the four-bit extraction: a multiple of eight from zero through `120`. Its return value is not visibly consumed.

Later calls produce a composite result. Its captured low half is stored at the retained equal-argument value plus `0x74`. Its high half shifted left by three supplies two repeated arguments, followed by two copies of the low half. After further calls, the same low-half capture is stored at another result-selected scale-of-four address plus `0x74`.

A later result supplies a thirty-bit-masked right-shift-by-five payload. It is stored first at that result’s scale-of-sixteen offset-`0x14` destination and later at another scale-of-four destination. Its masked right-shift-by-six value supplies a selector-source base.

The global associated with `0x3c` is then evaluated once and converted to an unsigned 32-bit capture. The destination is four times the earlier composite low half shifted right by seven, plus `0x14`. That destination receives the capture twice, with calls intervening. The global is not reevaluated for the second store.

### Two distinct later offset-`0x14` captures

**First capture.** A result establishes scale-of-four and scale-of-sixteen bases. The function stores the scale-of-four base at the scale-of-sixteen base plus `0x14`, then captures the word at the scale-of-four base plus `0x14`.

The next relevant four-argument call receives, in order, the scale-of-sixteen base, the scale-of-four base, the original result shifted left by twenty-six, and the scale-of-four base again. After additional calls, the scale-of-sixteen destination is rewritten with the retained scale-of-four base.

**Second capture.** A different result establishes another scale-of-four base. That base is stored at its corresponding scale-of-sixteen offset-`0x14` destination, then the word at the new scale-of-four base plus `0x14` is captured. Calls receive two copies of the new base and forward intervening results. Only afterward is the second captured word shifted right by eight and stored at its captured source address. This is not a reload-and-transform operation.

The first capture survives this sequence. Its upper sixteen bits supply **four argument occurrences**, in order:

1. As a sole argument.
2. As the second argument alongside an intervening dependency result.
3. Again as the second argument alongside another intervening dependency result.
4. As the third argument of a later four-argument call.

Eight times the first capture shifted right by eight establishes a retained destination base. That base plus `0x14` first receives a newly computed scale-of-four payload.

The fourth upper-sixteen-bit use occurs after another scale-of-sixteen link store. Its call receives, in order:

- The retained destination base.
- That same base again.
- The first capture’s upper sixteen bits.
- A separately shifted retained quantity originating in the earlier result shifted left by twenty-six.

For this fourth argument, the earlier left-shifted quantity has undergone three successive unsigned right shifts by seven. Under truncated 32-bit semantics, this is its truncated left-shift-by-twenty-six value shifted right by twenty-one.

After this call and intervening calls, the retained destination base is stored at **its own address plus `0x14`**. Neither the fourth upper-bit use nor this self-link store reloads the first capture.

### Secondary-register effect and final propagation

A later secondary-register result determines a word destination and payload: the result multiplied by `0x1000000` is stored at the result multiplied by `0x4000000`, plus `0x14`. The payload is forwarded and, after calls, stored at another primary-result-selected scale-of-four offset-`0x14` destination.

The first later capture’s top byte remains retained. Subsequent stages establish scale-of-sixteen links, propagate scale-of-four payloads, store the retained top byte at a later scale-of-four destination, and overwrite another scale-of-sixteen link with its scale-of-sixteen base.

Selector writes then use a retained scale-of-four payload masked to thirty-one bits and shifted right by seven as their selector-source base. A later shifted-result byte is written at the retained top byte shifted right by seven, plus `0x1c`. Further selector clears and calls follow.

### Terminal repetition

A final pre-loop result is masked to thirty bits and shifted right by twenty-five, yielding zero through thirty-one. Twice that extraction is passed to a dependency; another call supplies the initial retained loop argument.

Each iteration calls a dependency with the retained argument and a second retained quantity shifted right by eight. Additional calls precede a fresh selector read and selected-byte clear. A result shifted left by two is forwarded, followed by further calls.

The final result supplies the next retained argument through left shift by two and the next secondary quantity through left shift by twenty-six. No exit condition is represented.

The first shifted secondary argument is zero. Under truncated 32-bit semantics, subsequent such arguments equal the preceding final result’s low six bits shifted left by eighteen.

## Side effects

Direct effects include byte reads and stores, 32-bit reads and stores, stack assignment, and exposure of a stack address. The underlying width of the `0x3c` global evaluation remains unresolved.

Aliasing may connect destinations with selectors, source words, globals, or stack storage. Ordered stores can therefore affect subsequent reads. Retained captures remain independent of later mutations to their original storage.

No allocation, release, ownership transfer, synchronization, transaction, or restoration is established. Numerical links do not prove ownership; clearing does not prove destruction. Dependencies may add external effects.

## Dependencies

**F-de87e5a99b91** receives three equal transformed arguments as specified above. Its purpose, side effects, ownership obligations, error behavior, and preservation properties are unknown.

Other call targets are **documented_only unresolved dependencies**. No opaque identities are fabricated. Observed roles include accepting transformed and repeated arguments, returning primary or composite values, leaving secondary-register results, and receiving stack storage by address.

No dependency is assumed pure, memory-preserving, nonretaining, releasing, or normally returning.

## Acceptance examples

These are conditional static examples, not runtime tests. They assume valid accesses, compatible returning dependencies where required, and applicable arithmetic semantics.

1. **Entry reload:** Selector `0x7f` selects address `0x90`. If intervening calls change it to `2`, the later clear selects `0x13`.

2. **Early stack capture:** Capturing `0xf8000000` from offset `0xe0` produces payload `31`. Changing its source storage afterward does not change that payload.

3. **Separate stack use:** A first global-byte capture of `2` and later reload of `7` select `0x13` and `0x18`. Subsequent first-capture arguments remain `2, 4, 2, 8`; the `0x1a0` payload is separate.

4. **Early word extraction:** A captured word of `0xabc00000` produces `0x00000abc` after right shift by twenty-two and left shift by two, despite later source mutation.

5. **Loaded address:** If the byte-scaled base’s offset-`0x74` word contains `0x1000`, the next address-relative clear targets `0x1024` and read targets `0x1074`.

6. **Four upper-bit uses:** If the first later capture is `0x12345678`, all four upper-sixteen-bit argument occurrences use `0x1234`. Its retained destination base is `0x0091a2b0`. The fourth relevant call receives that base twice, `0x1234`, and the separately shifted quantity. After intervening calls, address `0x0091a2c4` receives `0x0091a2b0`.

7. **Independent second capture:** If the second later capture is `0xaabbccdd`, its delayed store writes `0x00aabbcc` at its source address. This does not replace the retained first capture.

8. **Equal arguments:** A four-bit extraction of fifteen supplies `120` for all three F-de87e5a99b91 arguments.

9. **Captured global:** A `0x3c` evaluation converted to `0x11223344` supplies both stores, despite intervening changes to the global.

10. **Secondary result and loop:** A secondary result of one produces destination `0x04000014` and payload `0x01000000`. Continued normal returns in the terminal loop produce repetition, not completion.

## Uncertainties

The following remain **documented_only**:

- Fidelity of instruction interpretation and recovered control flow.
- Entry convention, implicit-input ABI, and stack-frame relationship.
- Unresolved dependency identities, contracts, and secondary-result conventions.
- Signed overflow, alignment, byte order, and fault behavior.
- Underlying access width of the `0x3c` global.
- Relative order of independent reads within expressions where not separately sequenced.
- Address-map meaning, object boundaries, and aliasing.
- Dependency mutation, address retention, lifetime obligations, and nonreturning behavior.
- Ownership, application-level purpose, reentrancy, and concurrent safety.

## Evidence

**Established static evidence:** ordered selector accesses; early `0xe0` capture; separate `0x1a0` use; ordered table reads; retained word captures; address-bearing offset-`0x74` reads; composite splitting; secondary-register-dependent stores; stack-address exposure; F-de87e5a99b91; and unconditional terminal repetition.

The first later word capture’s upper sixteen bits occur in four call arguments: one sole argument, two second arguments paired with intervening results, and one third argument in a four-argument call. That last call receives the retained destination base twice and the separately shifted quantity fourth. After intervening calls, the base is stored at its own offset-`0x14` destination.

**Evidence limitations:** invalid-instruction warnings, removed unreachable regions, overlapping globals, incomplete calling conventions, and no supplied declaration establishing the `0x3c` global’s width.

**Inferred intent:** repeated clearing and numerical linking may manipulate structured state. No higher-level purpose is established.

**Runtime evidence:** none. No runtime tests or executable validation have been performed.
