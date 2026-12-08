<!-- Trusted provenance: F-17adb3fcd5ef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-17adb3fcd5ef

## Purpose

F-17adb3fcd5ef performs a long, externally stateful sequence of dependency calls, calculated-address memory accesses, and an unconditional repeating tail. No domain-level purpose or successful completion condition is established.

Repeated accesses at offsets 0x14, 0x24, and 0x74 suggest structured-state manipulation. Byte stores selected by other bytes suggest an encoded or indirect addressing scheme. These are **inferred intent**, not established object layouts, protocols, or ownership rules.

This contract distinguishes:

- **Established static evidence:** explicitly represented operations, widths, dependencies, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only unknowns:** behavior the supplied representation does not resolve.

The representation warns about invalid instruction data, removed unreachable regions, and overlapping global storage. All behavioral requirements below are conditional on the represented operations being faithful to the executable.

## Interface

### Explicit arguments

| Position | Represented width and interpretation | Visible use |
|---|---|---|
| First | Opaque 32-bit value | Passed to the initial indirect dependency call. |
| Second | Opaque 32-bit value | No explicit use in the represented body. |
| Third | Unsigned 32-bit value | Determines several addresses and initializes an address-exposed local word. |
| Fourth | Signed 32-bit value | On one conditional path, shifted left by ten; the resulting bit pattern is retained as unsigned. |

The absence of an explicit use of the second argument does not establish its irrelevance to the actual calling convention or ambient state.

### Additional entry state

The represented interface also consumes:

- An incoming control-related value used to calculate the initial call target.
- An incoming address-like value used as a store base and arithmetic operand.
- An incoming unsigned 32-bit value used in a logical right shift.
- Two stack-sourced 32-bit values without visible initialization.
- An additional result component from an unresolved call.
- Existing memory at calculated addresses, including very low addresses.

Their provenance is **documented_only**. They may reflect hidden interface state, incomplete calling-convention recovery, or representation artifacts.

### Outputs and completion

No explicit return value or normal return path is represented.

If execution reaches the repeating tail, all dependencies keep returning, and all accesses complete, execution continues indefinitely. There is no terminal success state, returned status, or represented completion notification.

Dependency nonreturn, access faults, traps, and external termination remain possible; their handling is unspecified.

### Widths, arithmetic, and layout

Explicit byte accesses are 8 bits. Ordinary scalar values, word accesses, and address calculations are represented at 32 bits. Selected dependency results are represented at 64 bits and consumed as numerical lower and upper 32-bit halves.

Unsigned 32-bit multiplication and left shifts retain the low 32 bits. Unsigned right shifts introduce zeros. Byte stores retain the low eight bits. Selector-plus-offset address calculations are not truncated to eight bits.

Signed multiplication, addition, and left shifts require caution: portable signed-overflow and signed-left-shift behavior is not established. Numerical conclusions involving these operations are conditional on a 32-bit machine-bit interpretation.

No multi-byte endianness is established. Numerical extraction of a 64-bit result’s halves does not establish its in-memory layout.

Offsets describe accesses, not validated records. Neither an allocated object nor a minimum object size follows from an offset alone.

## Behavior

### Observable ordering

Dependency calls are observable boundaries, including calls without explicit arguments and calls whose results are not captured. No dependency is assumed pure, memory-preserving, ownership-neutral, or guaranteed to return.

The ordering below concerns explicit caller operations. Dependencies may introduce additional reads, writes, or external effects.

### Initial calls and word stores

The initial indirect call receives the first argument. After further calls, the routine writes the incoming unsigned value logically shifted right by five to offset 0x14 from the incoming address-like value. This store precedes a call receiving four times a preceding dependency result.

A later unsigned dependency result establishes two retained quantities:

- Its product with four, truncated to 32 bits.
- Its lowest thirty bits, shifted right by twenty, producing a small base from 0 through 1023.

Before subsequent calls, the four-times quantity is written to its own offset 0x24. Twice the incoming address-like value is then written at its offset 0x14.

After intervening calls, the small base is written to its own offset 0x24, followed by the doubled incoming address-like value at its offset 0x14.

These calculated bases are not established pointers to allocated objects. In particular, the small base remains a value in the stated low-address range.

### Conditional selection and first byte-write region

A dependency supplies a represented 64-bit result. Only its lowest thirty bits control the selection:

- If any is set, the retained four-times quantity is replaced by the fourth argument shifted left by ten.
- Otherwise, the earlier quantity is retained.

The following observable ordering is established:

1. The routine reads an unsigned byte at one plus the low-32-bit product of the third argument and 0x200000.
2. It writes the small base’s low byte to the address selected by that byte plus 0x11.
3. It calls a dependency with the 64-bit result’s upper 32 bits.
4. Another dependency produces a value.
5. A subsequent call receives that value and the selected quantity logically shifted right by five.

Thus the first selector read and byte write occur **before both calls using the upper half and the shifted selected quantity**. Moving the write past either call changes observable behavior: a dependency could inspect the destination or modify selector memory.

Later, three zero-byte stores use the same third-argument-derived selector-read address, with calls interleaved. Each store performs a fresh selector read; their destinations need not match.

Before the third of these zero stores, the third argument is copied into a local 32-bit slot.

### Argument-derived word region

A separate base is formed from the third argument’s lowest eleven bits shifted left by sixteen.

After intervening calls, explicit word reads occur in this order:

1. Offset 0x08.
2. Offset 0x10.
3. Offset 0x00.

The word from offset 0x00 is multiplied by 0x400 to establish a selector-read base. A byte read at that base plus one selects the destination for the low byte of the retained offset-0x08 word.

Following calls, a fresh selector read selects the destination for the low byte of that retained word logically shifted right by twenty-two. The original word is not explicitly reread.

The offset-0x10 word is logically shifted right by five and participates in later scaling and calls.

Another retained shifted result yields a value from 0 through 31 under the unsigned-width model. A direct byte store at that value plus three receives a byte-sized dependency result shifted left by two and truncated. A separate selector-based store then writes the retained small value. Further calls and two fresh-selector zero stores follow.

### Two reads of the global byte at address one

The two explicit reads of the byte at absolute address one have different retention roles.

The first stack-sourced word is captured before an intervening call sequence. After that sequence:

- The byte at absolute address one is read and zero-extended to a retained 32-bit selector.
- That selector plus 0x11 is the destination for the first captured stack word’s upper five bits.

After further dependency calls, the routine reads the byte at absolute address one **again**. This second, fresh selector chooses the destination for the second stack-sourced word’s low byte. The second read does not replace the retained first selector.

A subsequent dependency receives four visible arguments, in order:

- The retained first selector.
- Twice the retained first selector.
- The retained first selector again.
- Four times the retained first selector.

These arguments do not use the second selector or a later reread of address one.

The first selector also establishes a later calculated word-region base: its lowest twenty-two bits multiplied by 0x20. Because it was zero-extended from one byte, this is exactly thirty-two times the first selector, ranging from zero through 8160.

Other selector reads and zero stores intervene before that region is used. Unknown dependencies may alter address one during those intervals; no global-preservation assumption is needed to explain the caller’s explicit reuse of the retained first value.

### Word-link and field-update region

A later selector, read from a different calculated address, is retained separately from the first address-one selector. The routine writes zero through this later selector, makes further calls, and then:

- Writes the later selector as a word at a dependency-selected position within the word region derived from the first address-one selector.
- Writes that region’s base at four times the later selector plus 0x14.

Subsequent call groups alternate explicit word stores and, in selected cases, word reads. Important distinctions include:

- A store at sixteen times a dependency result plus 0x14 containing four times that result.
- A later read at four times that result plus 0x14.
- Stores at four times other results plus 0x14 containing retained scaled values or shifted word fragments.

The sixteen-times destination and four-times read address are distinct expressions. Neither an object-field interpretation nor equality between them is established.

The later retained selector also determines a base by multiplication with 0x200000. The routine then:

1. Writes zero at that base plus 0x24.
2. Reads a word at that base plus 0x74.
3. Makes calls using that word and other retained values.
4. Writes zero at offset 0x24 from the previously read word used as another base.
5. Reads a word at offset 0x74 from this second base and passes it onward.

This resembles traversal, but valid pointers and linked-object semantics are not established.

A later represented 64-bit result supplies an upper half used in a four-times-plus-0x14 store destination. Its lower half is passed onward. Another dependency-derived destination subsequently receives the same retained stored value.

### Address-exposed local word

The local word initialized from the third argument is passed by address to unresolved dependencies twice.

At the first exposure, the first two visible arguments are zero. At the second exposure, the first two visible arguments are the same retained scaled quantity.

The caller does not visibly reinitialize the slot between exposures. Its value at the second exposure therefore must not be specified as unchanged from the third argument: an earlier dependency may have modified it.

Neither exposure establishes that the dependency reads, writes, retains, owns, or releases the slot. The lifetime or validity of any retained address is **documented_only**.

### Known dependency and later updates

F-de87e5a99b91 is called once before the repeating tail, with three equal visible arguments.

The common argument derives from a thirty-bit-masked quantity shifted right by twenty-six, then left by ten and right by seven. It is a multiple of eight from zero through 120. No return value is explicitly captured.

A subsequent 64-bit result has its lower and upper halves passed onward, together with the lower half logically shifted right by eight.

A later 64-bit result supplies:

- A lower half written at offset 0x74 from the small base used for F-de87e5a99b91’s arguments.
- That same retained lower half, later written at four times another dependency result plus 0x74.
- An upper half shifted left by three and supplied twice to a call that also receives the lower half twice.

Further operations include offset-0x14 word stores, selector-based byte writes of shifted fragments, and zero stores.

The routine obtains the low 32 bits of global storage beginning at absolute address 0x3c. It stores that retained value at a destination derived from a retained lower-half result shifted right by seven, multiplied by four, plus 0x14. After dependency calls, it stores the same retained global value at the same calculated destination again. No explicit reread of the global occurs between these stores.

The remaining word updates retain several distinctions:

- Some stores at sixteen-times-plus-0x14 are followed by reads at four-times-plus-0x14.
- Some destinations are rewritten after dependency calls using previously retained values.
- One retained word is later stored after a logical right shift by eight.
- Fragments shifted right by sixteen or twenty-four are used in later calls or stores.
- An unresolved additional result component supplies both a stored value scaled by 0x1000000 and a destination scaled by 0x4000000 plus 0x14.

A later direct byte store uses a retained value shifted right by seven, plus 0x1c. It precedes another selector-based zero store and additional calls.

### Unconditional repeating tail

Immediately before the loop, a dependency result is masked to thirty bits and shifted right by twenty-five. The resulting initial loop value is from 0 through 31. A dependency receives twice that value, and another provides the initial carried result.

Each iteration makes a sequence of calls, with these established relationships:

- The first call receives the carried result and the loop value logically shifted right by eight.
- After further calls, a fresh selector read chooses a zero-byte-store destination.
- A following call receives four times an intermediate result.
- Later calls obtain the final result for that iteration.
- Four times that final result becomes the next carried result.
- That final result shifted left by twenty-six becomes the next loop value.

The selector-read address is retained from before the loop, but the selector byte is reread every iteration.

There is no represented exit condition. The first iteration’s shifted loop argument is necessarily zero. Later iterations need not pass zero: under the 32-bit bit-pattern interpretation, the previous final result’s low six bits determine this argument.

## Side effects

Explicit effects comprise dependency calls, byte and word memory reads and writes, and exposure of a local word’s address.

Every selector-based store reads an unsigned byte and writes a complete byte at selector plus 0x11. Destinations range from 0x11 through 0x110. These are replacement stores, not masked field updates.

Repeated reads and writes remain individually observable. Neither equal calculated addresses nor equal stored values permits removing an operation across an unknown call. Aliasing may also cause explicit writes to affect later reads.

No explicit allocation, release, ownership transfer, bounds validation, null checking, lock operation, rollback, or error-reporting mechanism is established. Unknown dependencies are not assigned these responsibilities.

Continued execution requires callable targets and memory accessible for every reached operation. Alignment, permissions, memory-mapped effects, concurrency, atomicity, and fault recovery are **documented_only**.

## Dependencies

### F-de87e5a99b91

Established caller interaction:

- One visible call before the repeating tail.
- Three equal arguments, each a multiple of eight from zero through 120.
- No explicitly captured return value.

Its internal behavior, ownership effects, memory accesses, failures, and termination are unknown.

### Unresolved dependencies

Other call targets lack supplied opaque identities. They remain **documented_only unresolved dependencies** rather than receiving invented identities or being merged by apparent call similarity.

Their visible interactions include zero-argument calls, scaled and shifted scalar arguments, represented 32-bit and 64-bit results, local-address arguments, and an additional consumed result component.

No explicit argument list establishes independence from ambient machine state. No dependency is assumed to preserve globals, retain or release memory, or leave the address-exposed word unchanged.

## Acceptance examples

These are conditional static acceptance examples, not runtime observations. Each assumes execution reaches the operation and required calls and accesses succeed.

1. **Branch boundary.** A 64-bit result whose lower half is 0x40000000 does not trigger replacement. Lower half 1 does. A nonzero upper half alone does not.

2. **First-store ordering.** If the third-argument-derived selector is 2, the first byte store targets 0x13 before the dependency receiving the upper half is called. If that dependency subsequently changes the selector to 9, this cannot retroactively move the first store.

3. **Distinct global reads.** Suppose address one contains 2 at its first read and 9 at its second. The first stack-derived byte targets 0x13; the second targets 0x1a. The subsequent four-argument call receives 2, 4, 2, and 8. The later first-selector-derived word-region base is 64, not 288.

4. **Stack fragments.** A captured first stack word of 0xf8000000 supplies byte 0x1f. A second stack word ending in 0xab supplies byte 0xab, independently of its upper bits.

5. **Selector width.** Selector 0xff selects address 0x110, not 0x10. Byte-sized selector storage does not make address addition byte-sized.

6. **Argument masking and wraparound.** Third arguments zero and 0x800 produce the same eleven-bit-derived word-region base. For 0x800, the unsigned product with 0x200000 wraps to zero, so the initial selector-read address is one. These arguments are not interchangeable for every use.

7. **Byte truncation.** A byte-sized dependency result 0x7f shifted left by two supplies stored byte 0xfc; no saturation is represented.

8. **Known dependency.** If the relevant thirty-bit quantity shifted right by twenty-six is 15, F-de87e5a99b91 receives 120 in all three positions.

9. **Retained global value.** If the selected low 32 bits at address 0x3c are initially 7 and an intervening dependency changes them to 11, both explicit stores still use retained value 7.

10. **Loop transition.** The first shifted loop argument is zero. If an iteration’s final result is 1, the next loop value is 0x04000000 and its right shift by eight is 0x00040000.

11. **Noncompletion.** If every dependency returns and every access succeeds after tail entry, no normal return is permitted by the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the representation given its instruction-data and control-flow warnings.
- Complete calling convention and provenance of hidden inputs and additional results.
- Unresolved dependency identities and contracts.
- Semantic meaning of fields, scaling, low addresses, and apparent traversal.
- Actual access width of overlapping global storage when only its low 32 bits are consumed.
- Signed-overflow, signed-shift, alignment, and fault semantics.
- Ownership, allocation, release, retention, and local-address lifetime behavior.
- Dependency failure handling and nonreturn behavior.
- Reentrancy, synchronization, and atomicity.
- Whether the unconditional tail is intentional.

These uncertainties do not justify adding validation, cleanup, pointer semantics, global-preservation assumptions, or eventual termination.

## Evidence

The contract uses only the supplied static representation and dependency mapping. No runtime tests have been performed.

Established evidence includes explicit argument widths, masks and shifts, represented access widths, ordering around calls, both address-one reads and retention of the first selector, the first byte store’s position before subsequent calls, two local-address exposures, the F-de87e5a99b91 call, and the unconditional tail.

Structured-state and traversal interpretations remain inference. Dependency internals and executable fidelity remain unresolved.
