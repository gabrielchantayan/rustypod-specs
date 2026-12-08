<!-- Trusted provenance: F-ed981efa6fbd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ed981efa6fbd

## Purpose

F-ed981efa6fbd performs an externally state-dependent sequence of dependency calls, address calculations, byte stores, and 32-bit stores, followed by an unconditional repetition region.

No domain-level purpose is established. Scaling, masking, and propagation of address-like values suggest encoded-reference or state manipulation, but these interpretations are inferred intent, not acceptance requirements. The routine cannot be identified reliably as an allocator, initializer, serializer, or device interface.

This contract describes the supplied static representation conditionally: each operation is reached only if preceding calls return and preceding accesses complete. Reported instruction-decoding problems and removed control-flow regions prevent a claim that the representation completely describes executable behavior.

No runtime tests have been performed.

## Interface

### Explicit inputs and result

| Input | Represented width | Established use |
|---|---:|---|
| First input | 32 bits | Supplied to the first indirect call. |
| Second input | 32 bits | No explicit use in the represented body. |
| Third input | 8 bits | Stored at a computed byte destination during the initial updates. |

The represented interface has no return value. No normal return appears. If the final repetition region is reached and its calls and accesses continue completing, execution remains there indefinitely.

The second input’s lack of explicit use does not establish irrelevance under the actual calling convention. Unresolved dependencies and recovered signatures do not establish which incoming machine state they consume.

### Additional entry state

Behavior also depends on:

- An incoming return-address-like value used to calculate the first call target.
- An incoming address-like base used for repeated byte stores.
- An incoming 32-bit register value used by the first word store.
- Two recovered 32-bit stack values whose initialization is not shown.
- A stack location assigned a derived 32-bit value and subsequently exposed by address.
- An additional register result whose producer’s signature is unresolved.
- Dependency results represented as byte-sized, 32-bit, or 64-bit values.
- Existing memory, including an explicit byte at absolute address 0x00000001 and an overlapping global associated with absolute address 0x0000003C.

The global at 0x0000003C is evaluated and its value converted to a 32-bit unsigned value. Its declaration is absent. **The underlying memory-load width is not established by that conversion.** Later stores of the converted value are explicitly 32-bit stores.

### Arithmetic and access preconditions

Unsigned 32-bit arithmetic wraps modulo 2³². Byte stores retain eight bits. Results represented as 64 bits are sometimes separated into distinct low and high 32-bit portions.

Scaling must occur at its represented width before subsequent masking or shifting. Multiplying an unsigned 32-bit value by four can discard its two highest bits; unlimited-precision multiplication is not equivalent.

Some calculations instead use signed 32-bit intermediates, including left shifts and address arithmetic. Their behavior on overflow or invalid signed shifts is documented_only. This contract does not impose portable signed-overflow semantics.

Every reached call target must be executable, and every reached access must be supported by the target environment. No visible validation establishes those conditions. Alignment, endianness, permissions, and low-address mappings are unknown.

## Behavior

### Ordering and observation

Dependency invocations are observable even when their results are unused. Intervening calls prevent treating repeated stores as redundant: dependencies may observe or modify memory between them.

A byte-selected store first reads an unsigned byte from a calculated selector address, then writes one byte at the numeric address obtained by adding 0x11 to that byte. Its destination therefore lies between 0x11 and 0x110 inclusive. The selector read is not a pointer-width load.

Each separately represented selector evaluation is a new read. Equal selector-address formulas do not guarantee equal destinations, particularly across calls or potentially aliasing stores.

### Initial updates

An initial chain of five indirect calls produces an unsigned 32-bit result. Its wrapped four-times-scaled value determines a word destination at offset 0x14. The incoming auxiliary 32-bit register value is stored there.

After another call chain, a second unsigned result determines another four-times-scaled quantity. Two byte stores follow, in order:

1. At offset 0x11 from that second scaled quantity, the routine stores the low byte of eight times the first result.
2. At offset 0x0D from the eight-times-scaled first result, it stores the third explicit input.

Further calls precede two more byte stores:

1. The low byte of eight times the first result is stored at an address obtained by masking the second result to 30 bits, shifting right by 20, and adding 0x11.
2. The earlier offset-0x0D destination is overwritten with the low byte of the first result’s wrapped four-times-scaled value, masked with 0x7FFFFFFF and shifted right by three.

The third input is therefore an intermediate stored value, not a guaranteed final value. Dependencies may observe it before replacement. Aliasing may also make these updates overlap other accesses.

### Four scaled word-update groups

The routine next uses scales 16, 32, 64, and 128 of the first unsigned result. Each group targets a 32-bit location at offset 0x34 from its scaled quantity.

Within each group:

- A scale-derived byte is stored.
- A dependency result shifted left by two is stored at the word destination.
- Dependencies execute.
- The scale-derived byte is stored again.
- The high 32 bits of a represented 64-bit result overwrite the word destination.
- The low 32 bits of that wide result, shifted left by two, are passed onward.

The byte destination is normally offset one from the incoming auxiliary base. In the second half of the scale-128 group, it is instead absolute address 0x00000001.

Calls also consume derived arguments that need not equal the neighboring stored word. In particular, the first call after the initial scale-32 word store receives the first result masked with 0x0FFFFFFF and shifted right by 26, a value from zero through three.

These access patterns do not establish an allocation size or object layout.

### Self-valued and conditionally selected propagation

A later dependency result determines a sixteen-times-scaled destination at offset 0x14. That location first receives the second initial result’s four-times-scaled value and later receives zero, with calls between the stores.

Another unsigned result establishes two quantities:

- Its wrapped four-times-scaled value.
- Its value masked to 30 bits and shifted right by 20.

For the first quantity, a 32-bit store at offset 0x24 writes the quantity itself, followed by a store at offset 0x14 of a retained earlier result shifted left by five. After intervening calls, the corresponding two stores occur for the second quantity.

A represented 64-bit dependency result then controls a data selection. If its low 30 bits are nonzero, the retained four-times-scaled working quantity becomes zero. Otherwise, it remains unchanged. A subsequent call receives the selected quantity shifted right by five. The wide result’s high half is passed separately to an earlier call.

This is the only explicit conditional branch before the final repetition region. It selects data, not a visible error or recovery path.

### Selector and table accesses

Several byte-selected writes follow, including repeated zero stores separated by calls.

A table base is formed by retaining 11 bits of an earlier derived quantity and shifting left by 16. Three explicit 32-bit reads occur at offsets 8, 16, and 0, in that order:

- The offset-8 value supplies a byte directly and later after an unsigned right shift by 22.
- The offset-16 value is shifted right by five and used in further scaling.
- The offset-0 value is multiplied by 1024 to form a selector-address base.

A separate byte destination is a shifted unsigned intermediate plus three. The stored value is a byte-sized dependency result shifted left by two and narrowed to eight bits.

Later, the byte at absolute address 0x00000001 selects a destination at offset 0x11. The routine stores the upper five bits of one recovered stack word there. After intervening calls, it reads the absolute selector byte again and stores the low byte of the other recovered stack word at the newly selected destination.

The first selector value is also retained for later arguments and calculations. Those uses do not re-read the absolute byte.

### Further word propagation and stack exposure

The middle portion alternates calls, selector-based byte stores, and explicit 32-bit accesses. Word destinations include:

- A dependency-result index multiplied by four, with an additional derived base.
- Four-times-scaled addresses plus 0x14.
- Sixteen-times-scaled addresses plus 0x14.
- Large scaled bases plus 0x24 or 0x74.

Some offset-0x14 locations receive a four-times-scaled value associated with their own index; others receive retained values or shifted contents read earlier.

At one large base, the routine clears offset 0x24 before reading offset 0x74 and passing that word to a dependency. A later operation uses the retained offset-0x74 value as another base, clears its offset 0x24, then reads its offset 0x74 for another call.

The routine assigns an earlier derived 32-bit value to a stack location. Two later calls receive that location’s address. The representation supplies no read-only, non-retention, or ownership guarantee for these calls. The stack location’s contents after exposure are not established.

### Identified dependency and wide-result propagation

F-de87e5a99b91 is invoked once with three equal arguments.

The argument originates from an unsigned result masked to 30 bits and shifted right by 26. That produces zero through 15. A later left shift by ten and right shift by seven produces a multiple of eight from zero through 120. The visible result of F-de87e5a99b91 is unused; its effects remain unknown.

Subsequently, a represented 64-bit result supplies a low 32-bit value that is stored at offset 0x74 from one derived base. After calls, that same retained low-half value is stored at offset 0x74 from another four-times-scaled address. The high half, shifted left by three, contributes to intervening call arguments.

Later phases store masked-and-shifted values at offset 0x14 and perform further byte-selected updates.

### Global-value conversion and repeated stores

The routine evaluates the overlapping global associated with absolute address 0x0000003C and converts its value to unsigned 32 bits. The source representation does not establish the global’s declared type or the underlying load width.

The converted value is retained. A destination is calculated by shifting an earlier retained unsigned value right by seven, multiplying by four, and adding 0x14. The routine then:

- Stores the converted value with an explicit 32-bit store.
- Passes that value to a dependency and executes further calls.
- Stores the same retained converted value again, with another explicit 32-bit store to the same calculated destination.

There is no second explicit evaluation of the global between these stores. Changes to the original global during intervening calls therefore do not, by themselves, replace the retained value used by the second store.

The conversion does not prove a four-byte read, a particular byte order, atomicity, or which neighboring overlapping symbols participate in the underlying access.

### Later propagation and final repetition

Further phases read explicit 32-bit values from calculated offset-0x14 locations and propagate derived forms, including unsigned right shifts by eight and sixteen. Repeated stores remain separated by dependencies.

An additional register result is used to derive a value scaled by 2²⁴ and a destination scaled by 2²⁶ plus 0x14. The producing dependency’s full result signature is not established.

Before the final region, an unsigned dependency result is masked to 30 bits and shifted right by 25, yielding zero through 31. Twice that quantity is passed to a dependency. A byte-selected zero store also occurs before entry to the repetition region.

Each final-region iteration contains ten represented dependency calls and **one** byte-selected zero store. The selector is evaluated anew for that store in each iteration. The pre-entry zero store is separate, not a second store within each iteration.

The first call of an iteration receives a retained dependency result and the working unsigned quantity shifted right by eight. On the first iteration, the second argument is zero because the initial quantity is at most 31.

At the end of each iteration, a dependency result produces both a left-by-two value for the next iteration’s first argument and a left-by-26 working quantity. Thus, the first iteration’s zero second argument does not constrain later iterations.

No loop exit or normal completion event is represented.

## Side effects

Established direct effects include explicit 8-bit and 32-bit memory accesses, mutation of a stack location, exposure of its address, and dependency invocation.

There is additionally an evaluation of the global associated with 0x0000003C whose underlying load width is unknown. Its conversion result is 32-bit unsigned, and its two later stores are established 32-bit stores. The routine’s memory effects therefore cannot be characterized exhaustively as only known-width byte and word accesses.

Important constraints:

- Calls may observe intermediate stores and may modify memory before later accesses.
- Different address formulas may alias; no disjointness guarantee exists.
- Retained values and fresh memory reads are distinct.
- No allocation, release, ownership transfer, synchronization, rollback, or cleanup operation is positively identified.
- No atomicity or concurrent-access guarantee is established.
- No visible error path undoes earlier effects.

Invalid targets, inaccessible memory, unsupported alignment, and dependency failures have no established recovery or reporting behavior. Dependencies may fail to return or terminate execution.

## Dependencies

| Dependency | Established interaction | Unknown contract |
|---|---|---|
| F-de87e5a99b91 | One call with three equal arguments, each a multiple of eight from 0 through 120; visible result unused. | Semantics, side effects, preservation, ownership, errors, termination. |
| Unidentified dependencies | Numerous calls, principally indirect; some receive derived addresses or a stack address. Represented results include byte-sized, 32-bit, and 64-bit quantities. | Identities, signatures, calling conventions, aliasing, memory retention or release, global modification, failure behavior. |

No additional opaque identities are supplied or invented. Unidentified calls must not be treated as pure, harmless, or memory-preserving.

## Acceptance examples

These are conditional static examples, not executed tests. Each assumes that execution reaches the relevant operation and that required calls and accesses complete.

1. **Transient third input.** With a third input of 0xA5, the initial offset-0x0D byte store writes 0xA5. The later replacement store remains a separate observable event.

2. **Byte narrowing.** If the first unsigned result is 0x21, eight times that value is 0x108. Its associated byte stores write 0x08.

3. **Unsigned wraparound.** If that result is 0x40000000, its wrapped four-times-scaled value is zero. The first 32-bit store targets address 0x14, conditional on access validity.

4. **Selector semantics.** A selector byte of 0xFE chooses address 0x10F. A later selector byte of 0x02 chooses address 0x13.

5. **Wide halves remain distinct.** A relevant wide result with high half 0x11223344 and low half 3 produces a word overwrite of 0x11223344 and an onward shifted-low argument of 12.

6. **Equal constrained arguments.** If the quantity before the final left-ten/right-seven transformation is 15, F-de87e5a99b91 receives 120 in all three argument positions.

7. **Converted value is retained.** If the global evaluation converts to 0x89ABCDEF, both subsequent explicit 32-bit stores write that value. A dependency changing the original global between stores does not require another evaluation. This example asserts no underlying load width.

8. **Loop behavior.** The first iteration’s shifted working argument is zero. Each completed iteration contains one explicit byte-selected zero store. If every operation continues completing, repetition continues without a represented return.

## Uncertainties

The following remain documented_only:

- Executable completeness and control-flow validity given the reported decoding problems and removed regions.
- Target ABI, endianness, alignment, permissions, and low-address memory mappings.
- Signed-overflow and signed-shift behavior.
- The declaration, underlying load width, access atomicity, and overlap semantics of the global at 0x0000003C.
- Unresolved dependency identities, signatures, and preservation guarantees.
- Initialization and meaning of incoming auxiliary registers and recovered stack values.
- Whether repeated offsets describe related objects.
- Ownership and lifetime of computed addresses.
- Whether dependencies retain stack addresses, modify globals, release memory, or return.
- Termination or recovery outside the represented path.

Possible encoded-reference manipulation remains inferred intent only.

## Evidence

Established static evidence consists of the represented input widths; explicit dependency arguments; explicitly typed byte and 32-bit accesses; arithmetic masks, shifts, and scaling; ordering of represented operations; conditional data selection; the call to F-de87e5a99b91; and unconditional final repetition.

For the global associated with 0x0000003C, evidence establishes evaluation followed by conversion to unsigned 32 bits, retention of that converted value, and two explicit 32-bit stores. It does not establish the underlying memory-load width.

The supplied warnings concerning invalid instruction data, removed regions, and overlapping globals limit executable and layout claims. No independent implementation access, runtime execution, dependency inspection, or memory-layout validation was performed.
