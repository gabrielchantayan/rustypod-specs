<!-- Trusted provenance: F-a1adb6cbd3a1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a1adb6cbd3a1

## Purpose

F-a1adb6cbd3a1 performs a long, externally stateful prefix followed by an unconditional repeating phase. Observable behavior includes dependency invocations, calculated byte and 32-bit memory accesses, repeated replacement of stored values, exposure of a stack-associated address, and arithmetic on dependency results.

No domain-level purpose is established. Initialization-like activity and self-reference-like stores are interpretations, not guarantees of allocation, object construction, table management, or any particular application function.

The supplied static representation reports invalid instruction data, omitted unreachable regions, and overlapping global symbols. This contract describes the represented behavior without certifying that the represented control flow faithfully describes executable instructions.

## Interface

### Explicit inputs

| Position | Represented type | Established use |
|---|---|---|
| First | Signed 32-bit integer | Passed to the entry dependency; subsequently doubled and used in calls and address calculations. |
| Second | Opaque 32-bit value | No explicit consumption in the represented body. |
| Third | Opaque 32-bit value | No explicit consumption in the represented body. |
| Fourth | Unsigned 32-bit integer | Logically shifted right by four for two early dependency invocations. |

Unused explicit parameters do not establish that corresponding machine state is irrelevant to the actual ABI.

Additional inputs include incoming return-link state, unexplained register outputs, two incoming stack-associated 32-bit quantities, and memory at dynamically calculated addresses. The first dependency target depends on incoming return-link state. Numerous other targets depend on execution-location-like values and fixed displacements.

### Outputs and completion

No return value is declared. The final represented phase has no exit condition; normal return is not established.

Outputs are dependency calls and memory effects. No success indicator, error result, output length, or completion notification is represented.

### Widths and notation

- A **byte** is eight bits; a **word** is 32 bits.
- A **wide result** is a represented 64-bit dependency result. Its low and high words are numerical halves, independent of any assumed memory byte order.
- Byte stores retain the low eight bits of the supplied value.
- A **selector store using a base** reads a byte at that base plus 1, zero-extends it, then writes a byte at the selector value plus 0x11. Its destination is therefore between 0x11 and 0x110, not the original base plus 0x11.
- Named snapshots below denote values retained in represented dataflow, not additional memory objects.

Unsigned masks and logical right shifts have their represented 32-bit meanings. Signed multiplication and left shifts require the arithmetic qualification in **Uncertainties**; mathematical-integer or universal wrapping semantics must not be silently imposed.

Execution requires the dependencies to be callable and each reached memory access to be supported by the execution environment. No buffer extent, mapping, alignment, or ownership guarantee supplies those preconditions.

## Behavior

### Ordering and retained values

The prefix contains a long ordered sequence of calls and memory effects, with one represented conditional assignment. The final phase repeats unconditionally.

Calls between accesses are significant. Dependencies may change subsequently read memory, including selectors and globals. Repeated reads are fresh reads unless the representation explicitly retains an earlier value. Conversely, a saved value is not replaced merely because its original memory location is reread.

Calculated addresses may alias. Consequently, a word read following a store can observe that store if their addresses coincide. No disjoint-object assumption is established.

### Entry and early transfers

The first dependency receives the first input. A subsequent dependency supplies a wide result. The next relevant three-argument invocation receives, in order:

1. The fourth input logically shifted right by four.
2. The wide result’s high word.
3. Its low word.

After further calls, a returned quantity is multiplied by four to form an address base. A word is read at that base plus 0x74, and its low byte is stored at the base plus 1. After intervening calls, the same word-to-byte transfer is repeated with a fresh word read.

The first input is doubled. One dependency receives that doubled value twice, followed by an additional register-derived quantity. Another later invocation receives a dependency result in its first and third positions and the fourth input shifted right by four in its second position.

A word-to-byte transfer also reads at the doubled first input plus 0x74 and writes at that doubled input plus 1.

### Selector clearing and initial word relationships

Four selector clears using the doubled first input occur across intervening call sequences. Every clear independently reads its selector byte.

Subsequent word stores include:

- Zero at a dependency result multiplied by sixteen, plus 0x14.
- Zero at another result multiplied by four, plus 0x14.
- A result multiplied by four at that same result multiplied by sixteen, plus 0x14.
- Zero at another fourfold result plus 0x14.

Calls consume scaled results and explicitly zero-valued quantities. One call also consumes an unexplained additional register output.

Byte stores then relate separately scaled results: a fourfold-result base plus 0x11 receives the low byte of an eightfold result, and that eightfold result plus 0x0d receives a previously retained byte. Later stores use a thirty-bit-masked result shifted right by twenty, and a scaled value masked to 31 bits and shifted right by three. These establish widths and arithmetic relationships, not a record schema.

### Four scaled destinations and replacement stores

One retained dependency result supplies bases at sixteen, thirty-two, sixty-four, and one hundred twenty-eight times its value.

For each base, a byte containing the base’s low eight bits is written to a retained selector-like location, followed by a word store at the base plus 0x34. The first word value is another dependency result shifted left by two.

After intervening calls, the byte is written again and the word at the same destination is replaced with the high word of a newly obtained wide result. That wide result’s low word, shifted left by two, is passed onward.

The final byte write in this sequence explicitly targets absolute address 1. Earlier byte destinations also derive from a quantity explicitly represented as zero.

These are separate stores, not a combined 64-bit update. Dependencies can observe the first word before its replacement.

### Masked addresses and conditional state

Further word stores install a retained fourfold quantity at a sixteenfold-result destination plus 0x14, then replace it with zero after calls.

Another result supplies both:

- A fourfold base, receiving itself at offset 0x24 and an earlier result shifted left by five at offset 0x14.
- A reduced base obtained by masking to thirty bits and shifting right by twenty, receiving corresponding stores at offsets 0x24 and 0x14.

A wide result then controls the only represented conditional assignment. If any of its low thirty bits are nonzero, a carried unsigned word becomes zero. Otherwise, it retains its preceding fourfold-result value. Bits 30 through 63 alone do not trigger this assignment.

A selector store writes the reduced base’s low byte before a dependency receives the wide result’s high word. A later invocation consumes the carried word logically shifted right by five. Additional calls separate subsequent selector clears.

### Stack-associated state and ordered word reads

A derived unsigned word is assigned to a stack-associated slot. Dependencies later receive that slot’s address.

A separate memory base retains eleven bits of a derived quantity and shifts them left by sixteen. Word reads at that base occur in this order:

1. Offset 8.
2. Offset 16.
3. Offset 0.

The offset-zero value, multiplied by 0x400, supplies a selector-address base. Selector stores through that base use the low byte of the offset-eight snapshot and, after calls, that same snapshot logically shifted right by twenty-two.

The offset-sixteen snapshot is logically shifted right by five and participates in subsequent scaling and call arguments. Another derived unsigned quantity supplies a five-bit portion through a logical right shift by twenty-seven. A byte store at that portion plus 3 receives a dependency-produced byte shifted left by two and narrowed again. A following selector store writes the five-bit portion.

Further calls consume scaled quantities, including repeated equal arguments and a four-argument invocation. Selector clears remain interspersed with these calls.

### Absolute-address snapshots

An incoming stack-associated word is captured before intervening calls. Later, the byte at absolute address 1 is read and retained as the **saved low-address selector**.

The byte at the saved selector plus 0x11 receives the captured word’s top five bits. Calls follow. Absolute address 1 is then read afresh, and the byte at this fresh selector plus 0x11 receives the low byte of a different incoming stack-associated word.

The fresh read does not replace the saved selector. A later four-argument dependency receives the saved selector, its doubled value, the saved selector again, and its fourfold value. A subsequent base calculation also uses the saved selector masked to twenty-two bits and multiplied by thirty-two. Because the saved selector originated as a byte, this base is its value multiplied by thirty-two.

Additional clears use another retained calculated base. A byte read from that other base plus 1 is itself retained, cleared through offset 0x11, and later used in word addressing. Word stores relate this retained byte, the saved-selector-derived base, and new dependency-derived destinations.

### Further linked-looking stores and dependency processing

The routine continues with word stores at fourfold and sixteenfold dependency-derived bases plus 0x14. One word read at a fourfold base plus 0x14 is retained across calls; its logical-right-shift-by-twenty-two portion, shifted left by two, is stored at another destination.

A heavily scaled base receives zero at offset 0x24, followed by a word read at offset 0x74. The loaded value becomes another base. After calls, that loaded base receives zero at offset 0x24; its offset-0x74 word is read and passed to a dependency.

Further wide-result processing supplies word destinations and selector-store values. Additional selector stores, clears, self-reference-like word stores, and copies occur across call sequences. The stack-associated slot’s address is passed on two occasions, once alongside two zero arguments and once alongside two equal scaled arguments.

F-de87e5a99b91 is invoked once with three equal derived 32-bit arguments. No return value from that invocation is explicitly consumed before the following dependency call.

Later, the low word of a wide result is saved and stored at a derived base plus 0x74. After calls, the same saved low word is stored at a new fourfold-result base plus 0x74. The high word is separately shifted left by three and passed twice in a four-argument invocation whose remaining arguments are the saved low word twice.

Further masked-result stores and selector updates precede the global-like read.

### Global-like read and the substantial remaining prefix

The quantity associated with absolute address 0x3c is read and converted to an unsigned 32-bit value. Its original access width is unresolved. That converted snapshot is stored twice at the same calculated base plus 0x14, with dependency calls between the stores. The second store does not reread address 0x3c.

The following behavior occurs before loop entry:

1. **First retained word snapshot.** A new dependency result supplies fourfold and sixteenfold bases. The sixteenfold base plus 0x14 receives the fourfold base; then a word is read at the fourfold base plus 0x14. This is the **first tail snapshot**, retained across many calls. A shifted derivative of the originating result is also retained. Calls consume the bases and shifted derivative. The sixteenfold-base store is subsequently repeated with its saved original value.

2. **Second retained word snapshot.** Another result supplies a new pair of fourfold and sixteenfold bases. A word store at the latter plus 0x14 precedes a read at the former plus 0x14. After calls, the saved second snapshot, logically shifted right by eight, replaces the word at that same fourfold-base address. It is not a fresh read or a store through the newest returned base.

3. **First-snapshot consumers and replacements.** Further results supply self-reference-like stores. The first tail snapshot shifted right by sixteen is passed to dependencies, including once as the second argument alongside another dependency result. Another sixteenfold-base word store is repeated after calls using its retained original value.

4. **Snapshot-derived destination.** The first tail snapshot shifted right by eight and multiplied by eight supplies another base. A word at this base plus 0x14 first receives a retained fourfold dependency result. After another self-reference-like store and calls, that destination is replaced with the snapshot-derived base itself. Calls also consume the first snapshot’s upper sixteen bits and a progressively right-shifted derivative of the earlier originating result.

5. **Additional register output.** An unexplained register output is multiplied by 0x01000000 for a stored value and by 0x04000000 for a destination base. The value is written at that base plus 0x14, passed to a dependency, and later copied to another fourfold-result destination plus 0x14.

6. **Further word relationships.** More sixteenfold-base stores install corresponding fourfold quantities. After intervening calls, related fourfold-result destinations receive either a saved fourfold quantity or the first tail snapshot’s top byte. A later sixteenfold base plus 0x14 is first given its associated fourfold value and subsequently replaced with the sixteenfold base itself.

7. **Final byte effects.** A retained fourfold quantity, masked to 31 bits and logically shifted right by seven, becomes a selector-address base. Selector stores write the low byte of a new result shifted left by two, then a portion of that same saved result masked to thirty bits and shifted right by twenty. A subsequent result shifted left by two supplies a byte store at the first tail snapshot’s top bit plus 0x1c. Thus this explicit destination is 0x1c or 0x1d. The selector is then cleared, calls consume the snapshot’s top bit and a masked portion of the subsequent result, and another selector clear follows.

These accesses and retained-value relationships are explicit represented behavior. Unknown dependency semantics do not make their ordering or snapshot sources unknown.

### Final repeating phase

The result used for the final byte store also supplies, after its left shift by two, a retained base multiplied by 0x400. This is the **fixed loop selector base**. A selector clear uses it before loop entry, and every iteration uses it again. The base is not recomputed from either loop-carried value.

A later dependency result is masked to thirty bits and logically shifted right by twenty-five, giving a value from 0 through 31. Its doubled value is passed to a dependency; another call supplies the initial primary carried value.

Each iteration:

- Passes the primary carried value and the secondary carried value logically shifted right by eight to a dependency.
- Performs further calls, then clears through the fixed loop selector base using a fresh selector read.
- Passes an intermediate result shifted left by two to another dependency.
- Performs further calls, obtaining a final signed 32-bit result.
- Derives the next primary carried value by shifting that final result left by two.
- Derives the next secondary carried value from the same final result shifted left by twenty-six, represented thereafter as unsigned.

The initial secondary value is the pre-loop 0-through-31 quantity, so the first right-shift-by-eight argument is zero. Later arguments derive from the updated secondary value and need not be zero under a 32-bit bit-vector interpretation.

There is no represented exit. The signed-left-shift qualification remains applicable to both carried-state updates.

## Side effects

Explicit effects include byte and word accesses at calculated addresses, byte reads and writes involving absolute address 1, the global-like read at 0x3c, and exposure of a stack-associated slot.

Dependencies may alter memory, globals, resources, or control flow. Allocation, release, I/O, synchronization, and nonlocal transfer are neither established nor excluded.

No ownership transfer is established. Passing the stack-associated address establishes access exposure, not whether a dependency reads, writes, retains, or releases anything. Safe retention must not be assumed.

No explicit null, bounds, alignment, or error checks are represented. There is no rollback. A fault or non-returning dependency can leave prior stores visible. Atomicity, thread safety, reentrancy, and transactional behavior are undocumented.

## Dependencies

- **F-de87e5a99b91:** One represented invocation with three equal 32-bit arguments. Semantics, memory effects, ownership, and return convention are undocumented.
- **Unmapped dependencies:** Numerous calculated-target invocations and one additional fixed-target invocation have no supplied opaque identity mapping. They cannot be assigned identities or equated merely from similar target calculations. Results include represented words, wide results, and separately consumed register outputs.

All statements about later phases are conditional on preceding dependencies returning control and preceding accesses completing.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Input reduction:** Fourth inputs 0x10 and 0x1f each produce 1 for both explicit early right-shift-by-four arguments. Whole-routine equivalence does not follow.

2. **Truncation:** A transferred word of 0x123456ab produces byte 0xab.

3. **Selector destination:** Selector 0xfe targets address 0x10f. If a dependency changes a later selector read to 7, that later store targets 0x18.

4. **Saved versus fresh address-1 values:** If the saved read returns 2 and the fresh read returns 7, the top-five-bit store targets 0x13 and the low-byte store targets 0x18. The later four arguments remain 2, 4, 2, 8; the saved-selector-derived thirty-twofold base remains 0x40.

5. **Conditional boundary:** Low word 0x40000000 does not trigger zero replacement. Low word 1 does, regardless of the high word.

6. **Tail snapshots:** If the second tail snapshot is 0x12345678, its later replacement store writes 0x00123456 even if dependencies have changed the original word meanwhile.

7. **Tail byte destination:** A first tail snapshot with top bit zero selects 0x1c for the final derived-address byte store; top bit one selects 0x1d.

8. **Loop transition:** Conditional on wrapping 32-bit left-shift semantics, a final iteration result of 1 produces next carried values 4 and 0x04000000. The next shifted secondary argument is 0x00040000. The fixed selector base remains unchanged, although its selector byte is reread.

9. **Continuation:** If dependencies return and accesses remain executable, the represented loop continues without normal return.

## Uncertainties

The following remain **documented_only**:

- Executable faithfulness of the represented instructions and control flow.
- Exact ABI, hidden inputs, and production of additional register outputs.
- Unmapped dependency identities, effects, and resource behavior.
- Original access width of the overlapping quantity associated with 0x3c.
- Address validity, alignment, byte order, mapping behavior, and concurrency semantics.
- Whether low-address accesses and the unconditional loop reflect actual executable behavior.
- Object schemas, ownership, and domain purpose.
- Signed arithmetic semantics where multiplication overflows or left shifts involve negative or unrepresentable values.

Unsigned masks and right shifts support the stated bit ranges. They do not resolve preceding signed-operation validity. Examples relying on wrapping explicitly condition that interpretation rather than establishing it.

## Evidence

Established evidence consists solely of the supplied static routine representation and opaque dependency mapping. It supports the represented widths, access order, saved-versus-fresh values, offsets, argument ordering, conditional assignment, stack-address exposure, tail dataflow, and loop-carried transitions.

Initialization-like intent and linked-object interpretations are inferences only. Dependency behavior and runtime validity remain unresolved.

No runtime tests have been performed. Memory safety, actual execution, error behavior, and termination have not been experimentally verified.
