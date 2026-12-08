<!-- Trusted provenance: F-8de10f6eed5d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8de10f6eed5d

## Purpose

F-8de10f6eed5d performs a long sequence of dependency calls, byte stores, 32-bit word transfers, and arithmetic on captured values, followed by an unconditional terminal loop. The supplied static representation establishes no application-level purpose, normal return, success result, or explicit error-reporting protocol.

Repeated address scales and displacements suggest structured storage, but that interpretation is **inferred intent**, not an established object model. Allocation, serialization, device access, and collection management are not established purposes.

This contract describes the principal visible operations and their ordering. It is not a complete dependency-call transcript: intervening calls and some later word-propagation details are **documented_only**, rather than optional or proven absent.

Every described operation is conditional on reaching it, preceding dependencies returning, and the required memory accesses and call targets being usable. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four 32-bit arguments:

| Position | Represented interpretation | Established visible use |
|---|---|---|
| First | Uninterpreted 32-bit value | No explicit use. |
| Second | Uninterpreted 32-bit value | Supplied to the first dependency call. |
| Third | Unsigned 32-bit value | Logically shifted right by four to derive an early selector-byte address. |
| Fourth | Signed 32-bit value | Shifted left by 20, passed repeatedly, and subsequently shifted left by 20 again. |

The first argument’s apparent disuse does not prove its irrelevance to the actual executable interface.

Additional execution inputs include incoming return context, an incoming register value, additional result-register values of unresolved calling-convention significance, incoming stack words, mutable memory, and dependency results.

Some results are represented as 64-bit pairs. Their lower and upper 32-bit halves are consumed separately. This representation does not establish a public 64-bit return convention for the dependencies.

### Outputs and completion

Observable outputs are dependency invocations and memory effects. No normal return is represented. The terminal loop has no visible exit; faults or nonreturning dependencies can prevent reaching or continuing it.

The function supplies no visible validation of address ranges, permissions, alignment, or call-target validity. It establishes no explicit error code, exception handling, rollback, or recovery path.

### Widths and arithmetic

Byte accesses transfer eight bits. Explicit word accesses transfer 32 bits. A byte store retains only the low eight bits of its value. Selector bytes are treated as unsigned values.

Arithmetic examples and bounded-address conclusions below use **32-bit truncating machine semantics**: scaling, address addition, and left shifts discard bits outside that width. Signed operations in the representation do not establish portable signed-overflow or signed-left-shift semantics.

A paired result’s halves are each 32 bits. Logical right shifts of unsigned captured values insert zeros.

Access widths for the symbolic globals at absolute addresses **42**, **60**, and **116** are not independently established. The value read at address 60 is converted to unsigned 32-bit form. Explicitly addressed word reads at displacement 116 are 32-bit accesses.

Displacements are numeric address offsets, not proven object fields. Endianness, alignment requirements, memory attributes, and access-fault behavior remain unknown.

## Behavior

### Selection, capture, and ordering rules

A **selected byte store** consists of reading an unsigned byte at a specified selector address, then writing a byte at the numeric address equal to that selector value plus 17. Such destinations range from 17 through 272.

Each stated fresh selection rereads memory. Calls can change selector bytes or observe preceding writes, so selections separated by calls cannot be collapsed. A captured value, by contrast, remains the specified operand without an implicit reread of its original memory location.

Direct stores do not perform selector reads. Adjacent direct and selected stores retain their stated order, including where their addresses might alias.

### Entry and initial low-address effects

The first dependency target depends on incoming return context; that call receives the second explicit argument. Four further calls precede the first explicit byte store.

The function reads the selector byte at the third argument logically shifted right by four, plus one. The selected destination receives bits 22 through 29 of the incoming register value.

A dependency then receives four times the preceding call result, followed by four calls without represented explicit arguments.

Next, the function:

- Shifts the fourth argument left by 20.
- Clears the global at absolute address 42, with unresolved access width.
- Freshly rereads the third-argument-derived selector and performs a selected zero store.
- Calls a dependency with the shifted fourth argument in positions one, two, and four, and zero in position three.

After additional calls, the byte at absolute address 1 is captured and its selected destination is cleared. Later, a dependency receives four times a result and the already-shifted fourth argument shifted left by another 20. The latter argument is zero under truncating 32-bit semantics.

A paired result is obtained. A 32-bit word at the captured selector value plus 116 is read, and its low byte is written at that captured value plus one. A following dependency receives zero, zero, the paired upper half, and the paired lower half. Another paired result contributes both halves to a subsequent call whose first argument is the earlier lower half logically shifted right by four.

### Word-to-byte transfers and initial word propagation

A later result, multiplied by four, supplies a retained base. The word at base plus 116 is read and narrowed into a byte at base plus one. A call receiving the base and four further calls intervene before the same transfer occurs again. The second transfer uses a fresh word read.

Later, the low byte of the symbolic global at absolute address 116 is written to absolute address 1. Several subsequent phases freshly read address 1 and clear their selected destinations, with intervening calls.

Initial scaled word operations include, in order:

- Clearing a word at sixteen times a result plus 20.
- Calling a dependency with zero and two copies of four times that result.
- Clearing a word at four times another result plus 20.
- Writing four times a result at sixteen times that result plus 20.
- Retaining the written value’s low byte for a later direct store.
- Clearing a word at four times a subsequent unsigned result plus 20.

These zeros follow visible retained state, not assumed zero-valued dependency results.

### Direct offset-17 stores and offset-13 overwrite

For this phase, **table result** means the retained unsigned result used by the preceding fourfold-base clear. **Destination result** means a later unsigned dependency result. These are explanatory roles, not additional parameters.

The first pair of direct byte stores writes:

1. The low byte of eight times the table result at four times the destination result plus 17.
2. The previously retained low byte of an earlier fourfold result at eight times the table result plus 13.

The second address is retained. A dependency receives two copies of four times the destination result, followed by four further calls.

The next pair writes:

1. The same low byte of eight times the table result at the destination result masked to 30 bits, logically shifted right by 20, plus 17.
2. The low byte of the table result multiplied by four, truncated to 32 bits, masked to 31 bits, and logically shifted right by three, at the retained offset-13 address.

Thus, the offset-13 destination is overwritten. The two offset-17 destinations use distinct direct formulas; neither reads a selector byte. The narrowed offset-17 destination ranges from 17 through 1,040.

### Offset-52 word stages

The table result supplies four scaled destinations: scales 16, 32, 64, and 128, each plus 52. Each stage initially writes a dependency result shifted left by two, then replaces that word with the upper half of a paired result after intervening calls.

Immediately before each word write, the function stores the low byte of that stage’s scaled table result at absolute address 1. The retained address calculation for these stores is zero plus one; the last replacement also explicitly writes address 1.

Most stage-driving calls receive a result shifted left by two. One instead receives the table result masked to 28 bits and shifted right by 26, yielding zero through three.

After the scale-128 stage, a word at sixteen times a new result plus 20 receives the retained fourfold destination result. Following calls, the same retained destination is cleared; it is not recalculated from an intervening result.

### Base records and conditional state change

A subsequent unsigned result supplies a fourfold base. The function writes:

- That base at base plus 36.
- An earlier retained result shifted left by five at base plus 20.

A second base is derived from the same unsigned result masked to 30 bits and shifted right by 20, yielding zero through 1,023. After calls, analogous writes occur at this narrowed base plus 36 and plus 20.

A later paired result controls the working base. If its low 30 bits are nonzero, the working base becomes zero. Otherwise, it retains the earlier fourfold base. Neither the upper half nor the lower half’s top two bits independently satisfies this condition.

The narrowed base’s low byte is then written through a fresh selector at an earlier retained reduction multiplied by 2,097,152, plus one.

Further calls consume the paired upper half and, separately, a fresh result together with the working base logically shifted right by five. Subsequent selected zero stores reread the selector byte.

### Derived region and direct offset-3 store

A retained unsigned reduction is saved into stack storage. Its low 11 bits, shifted left by 16, determine a region base ranging from zero through 134,152,192 in multiples of 65,536.

The explicit word reads occur in this order:

1. Region base plus 8.
2. Region base plus 16.
3. Region base itself.

The third captured word, multiplied by 1,024, supplies a selector source. A selected store writes the low byte of the captured offset-8 word. After calls, a fresh selection writes bits 22 through 29 of that same captured word; the word is not reread.

An earlier setup result was retained after a left shift by four. Shifting that retained value left by 21 and logically right by 27 produces a derived quantity from zero through 31.

Following another call sequence, an eight-bit result supplies a direct store: four times that byte, narrowed to eight bits, is written at the derived quantity plus **3**. Immediately afterward, a fresh region-derived selector read supports a selected store of the derived quantity. No call intervenes between these stores.

A dependency then receives three equal arguments formed from the captured offset-16 word logically shifted right by five and subsequently shifted left by ten.

### Stack-derived bytes and word propagation

Later selected zero stores use twice the derived quantity as their selector source.

One incoming stack word is captured before another call group. Its top five bits are stored using a captured selector read from absolute address 1. After calls, address 1 is freshly read and the low byte of another incoming stack word is stored at the newly selected destination. The first captured selector also supplies later call arguments; the second read does not replace that retained value.

Subsequent phases capture another selector byte, clear its selected destination, and propagate the captured byte into 32-bit storage. Visible operations include:

- Writing the widened captured byte at four times a result plus a retained displacement.
- Writing that displacement at four times the captured byte plus 20.
- Writing the captured byte at four times another result plus 20.
- Writing a fourfold result at a sixteenfold-result address plus 20, then reading a word at the corresponding fourfold-result address plus 20.
- Propagating shifted or retained words through further offset-20 destinations.

Later, a captured-byte-derived base scaled by 2,097,152 has its offset-36 word cleared and its offset-116 word read. A dependency receives that captured word and a separately retained shifted result. Further operations treat the captured word as an address, clearing its offset-36 word and reading its offset-116 word as a call argument.

These accesses establish arithmetic and ordering, not valid object boundaries.

### Stack-pointer exposure and resolved dependency

The previously written stack slot is passed by address to two dependencies. One receives zero, zero, and the slot address. Another receives two copies of a fourfold result and the same slot address. Their mutations, pointer retention, and ownership behavior are unknown.

Further phases alternate selected byte stores, scaled word writes, and calls.

A retained masked result reduced by 26 bits yields zero through 15. Shifting it left by ten and right by seven produces a multiple of eight from zero through 120. **F-de87e5a99b91** receives that value in all three visible argument positions.

A subsequent paired result supplies a lower half written at the retained bounded value plus 116. Its upper half, shifted left by three, is passed twice to another dependency alongside two copies of the lower half. Later, the same captured lower half is written at four times another result plus 116; that store does not reread the first destination.

### Address-60 capture and later narrowing

After further propagation and selected stores, the symbolic global at absolute address **60** is read once and converted to an unsigned 32-bit captured value.

The destination is four times the previously retained paired lower half logically shifted right by seven, plus 20. The captured global value is written there. A dependency receives that value, followed by four further calls. The function then writes the same captured value to the same retained destination. Address 60 is **not reread** for the second write.

Later phases capture words from calculated offset-20 addresses and propagate shifted forms. One unsigned captured word is narrowed successively by logical right shifts of 16, eight, and seven. The final quantity is zero or one.

### Direct offset-28 store and terminal loop

Near the terminal phase, a selected store writes the low byte of four times a retained result. After calls, another fresh selection writes the low byte of that result masked to 30 bits and shifted right by 20.

A call receiving four times a fresh result and four further calls produce another unsigned result. The function then:

1. Directly writes its fourfold low byte at the retained narrowing-chain value shifted right by seven, plus **28**.
2. Freshly reads a selector byte and performs a selected zero store.

No call intervenes. The direct destination is 28 or 29 because the retained address operand derives from the captured-word chain after shifts of 16 and eight.

Calls and further selected clears follow. A result masked to 30 bits and shifted right by 25 yields zero through 31. A dependency receives twice that quantity; the next call supplies the initial loop-carried first argument.

Every terminal-loop iteration contains an initial call, four further calls, a fresh selected zero store, and five more calls.

The initial call’s second argument is guaranteed zero on the first iteration because the pre-loop bounded quantity is shifted right by eight. For later iterations, it equals the preceding iteration’s final result’s low six bits shifted left by 18. It is therefore also zero whenever those six bits are clear.

The preceding iteration’s final result, shifted left by two, supplies the next initial call’s first argument. The first iteration instead uses the pre-loop result directly. The selector address remains retained, but its byte is reread every iteration. No loop exit is represented.

## Side effects

The function accesses low absolute addresses, calculated addresses, and stack storage. Dependency calls can observe preceding effects or change memory used by later reads. No dependency preservation guarantee is supplied.

Effects can occur before a fault or nonreturning call. No atomicity, synchronization, rollback, bounded memory footprint, reentrancy guarantee, allocation, release, or ownership transfer is established.

Passing a stack address does not establish permission to retain it beyond its valid lifetime.

## Dependencies

**F-de87e5a99b91** is the only resolved dependency identity supplied. Its three equal bounded arguments are specified above. Its return behavior, memory effects, ownership rules, and termination behavior remain unknown.

Other dependencies have unresolved identities, including computed calls and a separately represented direct call. No identities are invented for them.

Visible arguments include explicit inputs, zeros, scaled results, paired-result halves, captured memory values, and stack addresses. An empty represented argument list does not prove absence of hidden inputs.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

1. **Early selection:** Third argument 0x120 gives selector address 0x13. A selector byte of 0x40 gives destination 0x51.

2. **Incoming bits:** Incoming register value 0xC0400000, logically shifted right by 22 and narrowed to a byte, stores 0x01.

3. **Repeated left shift:** Fourth argument 1 becomes 0x00100000 after the first left shift by 20 and zero after the second under 32-bit truncation.

4. **Offset-13 overwrite:** Table result 3 gives destination 37. The second store writes **1**: four times 3 is 12, and masking to 31 bits followed by a logical right shift of three yields 1. The first stored byte depends on the separately retained earlier result.

5. **Distinct direct destinations:** Destination result 0x00100002 gives offset-17 destinations 0x00400019 and 18. Neither calculation reads a selector byte.

6. **Offset-3 ordering:** Derived quantity 5 and returned byte 0x43 cause a direct write of 0x0C at address 8, followed by a fresh selector read and selected write of 5.

7. **Captured global:** If address 60 yields 0x12345678, both specified word stores use that captured value even if an intervening dependency changes the global.

8. **Offset-28 boundary:** Captured word 0x80000000 narrows through shifts of 16, eight, and seven to 1. The direct destination is 29, and its byte store precedes the adjacent selected clear.

9. **Conditional mask:** Lower paired half 0x40000000 does not trigger working-base zeroing. Lower half 1 does.

10. **Loop carry:** Final iteration result 3 gives the next initial call a second argument of 0x000C0000. Final result 64 gives that argument zero. Thus zero is guaranteed initially but is not exclusive to the first iteration.

## Uncertainties

The following remain **documented_only**:

- Accuracy and completeness of the represented interface and control flow.
- Dependency identities, contracts, hidden inputs, memory effects, and nonreturn behavior.
- Intervening call arguments and propagation details not enumerated here.
- Actual signed-arithmetic semantics, address wrapping, endianness, alignment, and faults.
- Incompletely typed symbolic-global access widths.
- Object layouts, valid memory ranges, ownership, and escaped-stack-pointer treatment.
- Application purpose and any intended successful outcome.

No safe-invocation guarantee for arbitrary four-argument inputs is supported.

## Evidence

Established evidence is limited to the supplied static representation and dependency map. It supports the explicit access widths, numeric displacements, arithmetic relationships, described ordering, captured-value reuse, conditional mask, resolved dependency, and unconditional terminal loop.

The representation includes warnings about invalid instruction data, removed unreachable regions, and overlapping global symbols. These constrain confidence in interface recovery, global typing, and control-flow completeness.

Structured-storage interpretations remain inferred intent. Unresolved dependency behavior is not replaced by assumptions about global preservation or memory ownership.

No runtime tests, execution traces, dependency inspection, or independent implementation checks have been performed.
