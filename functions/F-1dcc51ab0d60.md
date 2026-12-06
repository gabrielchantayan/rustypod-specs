<!-- Trusted provenance: F-1dcc51ab0d60; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-1dcc51ab0d60

## Purpose

F-1dcc51ab0d60 performs an ordered sequence of indirect dependency invocations, computed-address memory accesses, and packed-field publications. Its visible control flow ends in unconditional repetition; no normal return path is present.

**Established static evidence:** memory is modified before the first invocation. Dependency results determine later values, addresses, and some invocation targets. Two repeating regions occur in succession. The first has an unresolved overflow-related continuation condition. The second has no exit test.

**Inferred intent:** repeated scaling, field extraction, and publication suggest manipulation of encoded state. They do not establish a data structure, protocol, device, allocation scheme, or application-level operation.

This contract describes the supplied representation. It does not assume that unresolved dependencies preserve globals, leave memory unchanged, return normally, or transfer ownership.

## Interface

### Explicit inputs

The interface contains four 32-bit argument slots.

| Input | Established use |
|---|---|
| First argument | Written as a word, then used as the base of a word read at offset 20. |
| Second argument | Selects the initial destination, at four times its value plus 20; also reaches the first indirect invocation. |
| Third argument | No explicit use is visible. |
| Fourth argument | Shifted left by 25 and written over the initial destination. |

Neither the first nor second argument is established as a valid pointer or bounded index. The third argument’s lack of explicit use does not establish its invisibility to dependencies with unknown calling conventions.

### Implicit inputs

Execution also depends on:

- Incoming link-related state selecting the first invocation target.
- An incoming address-bearing machine value supplying an early selector-read base.
- An overflow-related condition controlling the first repeating region.
- An external 32-bit word, read once after that region exits.
- Memory at computed addresses.
- Dependency results, including results represented as two 32-bit components.
- An additional forwarded machine-result component without an established producer.

### Widths and arithmetic

Visible accesses are unsigned 8-bit reads, 8-bit writes, and 32-bit reads and writes. Byte writes retain only the low eight bits. Some dependency results are represented as 64 bits and consumed as separate low and high 32-bit components; a language-level 64-bit return convention is not established.

Unsigned right shifts are logical.

The formulas and numerical examples below use a **conditional 32-bit machine interpretation**: multiplication, addition, and left shifts retain the low 32 bits. This is not a claim about portable signed-language overflow semantics. The representation contains signed-looking arithmetic whose target semantics remain unresolved.

Byte order, alignment requirements, and address-wrap behavior are not supplied.

### Completion and preconditions

No explicit return value or normal completion path is visible. Reaching the final region permits indefinite progress, not return.

Successful progress requires every reached memory access and invocation target to be valid in the execution environment. The routine does not validate those requirements. Faults, nonreturning dependencies, and external interruptions have no visible local recovery path.

## Behavior

### Address conventions

For compactness, this document names four word-address families:

| Family | Numeric address |
|---|---|
| Four-scaled slot | Four times the selector, plus 20 |
| Sixteen-scaled slot | Sixteen times the selector, plus 20 |
| Sixty-four-scaled slot | Sixty-four times the selector, plus 20 |
| Page-scaled slot | 4,096 times the selector, plus 20 |

These formulas do not imply separate allocations.

A **selected-byte publication** reads an unsigned byte at a stated source address, then writes at numeric address 17 plus that byte. The destination is therefore between 17 and 272. It is not relative to the selector’s source.

A **selected-byte clear** performs the same selector read and writes zero to the selected destination. Every stated reread is a distinct access, including when intervening calls could have changed the selector.

### Entry and early word publications

The first operation writes the first argument to the four-scaled slot selected by the second argument. The routine then reads a word at the first argument plus 20 and retains twice that word. No dependency invocation separates this store and read.

Five indirect invocations follow; the first receives the second argument, and the fifth supplies a word result. The initial destination is then overwritten with the fourth argument shifted left by 25. Under conditional 32-bit arithmetic, only the fourth argument’s low seven bits contribute.

Subsequent invocation sequences repeatedly produce a selector, publish a scaled word, invoke more dependencies, and overwrite the retained destination. Their established transformations include:

- Four times a result written to its sixteen-scaled slot, followed by arguments containing that result shifted left by 29, eight times the initial word read, and twice a fresh four-scaled-slot read. The retained slot is later overwritten with eight times the initial word.
- A corresponding publication whose later replacement is the selector shifted left by four.
- A two-component result whose low component selects a sixteen-scaled slot. That slot first receives four times the low component, then receives the low component shifted left by seven. Intervening arguments include two copies of that seven-bit shift, a 29-bit shift, and the high component shifted left by twelve.
- Another sixteen-scaled publication first receiving four times its selector, then the selector shifted left by six. Intervening arguments include two copies of that six-bit shift and twice a fresh four-scaled-slot read.

Calls intervene between paired stores. These are not interchangeable with one final assignment.

### Early byte publications and decisions

An early selector read uses the incoming address-bearing machine value plus one. Its selected destination receives the low byte of four times a dependency result. After calls, a selector read at that scaled result plus one selects a publication of the original result’s bits 20–29.

Another result supplies a selector-read address scaled by 16,384. Its selected destination is cleared. A separately retained zero causes subsequent selector reads to use numeric address one. Calls separate these accesses.

Later operations use saved selectors shifted left by 25, fresh selector rereads, explicit clears, fields masked to 22 bits then shifted right by twelve, and transformations of fixed literal operands. Saving a selector for one calculation does not authorize replacing a later visible reread with that saved byte.

Two decisions test whether four times a dependency result is nonzero.

The first conditionally replaces retained state and enables a shifted contribution to a later byte publication. Its false path leaves that contribution zero.

The second decision has both memory and **target-selection** consequences:

- **False path:** conditional stores and calls are skipped. The common continuation receives two zero components through the target expression retained before the branch, documented as F-U005.
- **True path:** four times the tested result is written to its sixteen-scaled slot and becomes retained state. Calls follow; a later result selects a four-scaled slot receiving that retained state. A further invocation supplies two components. The common continuation passes those components through a different target expression established inside the branch, documented as F-U006.

F-U005 and F-U006 distinguish target expressions, not proven distinct implementations. Equal argument components would not eliminate the target-selection difference.

Under conditional arithmetic, a nonzero original result can have a zero four-times value.

### Relative fields and approach to repetition

The routine writes a word at a calculated base plus 36, then reads a word at that base plus 116. The read supplies a second base. After calls, retained state is written at the second base plus 36; its field at offset 116 is then read and passed onward. These reads cannot be moved ahead of their preceding stores or calls.

Further publications include:

- Two writes of the same retained shifted value to one sixteen-scaled slot, separated by calls.
- Four-scaled values written to sixteen-scaled slots.
- A selector shifted left by 30 written to its sixty-four-scaled slot.
- A four-scaled address component written at that component plus 20.
- A word read whose upper ten bits later select another word read at that field plus 20.

The second read occurs after calls and an intervening store. Its low byte is published through a selector. Further calls precede retention of its upper ten bits for the first repeating region.

### First repeating region

This region executes at least once. Each pass contains calls, then a fresh selector read and publication of a carried byte value. Further calls separate two additional fresh selector reads, each followed by a selected-byte clear. A final dependency result is multiplied by four.

At the end of every pass, the carried publication word and another retained word are explicitly reset to zero. Thus, after the first pass, the carried publication value is zero.

Continuation depends on an overflow-related condition whose provenance is unresolved. If it remains asserted, later behavior is unreachable.

On exit, the last scaled result is written to the page-scaled slot selected by the byte saved at the first selector read of the last pass. The external word is then read once. Calls establish the initial state of the unconditional region.

### Final region: carried state and access order

The following descriptive names are contract notation, not implementation identifiers:

- **Destination component** and **payload:** select and supply the first word store of a pass.
- **Index word:** supplies the first extracted-index read.
- **Selector base:** supplies the opening selected-byte accesses.
- **Invocation value:** passed to the opening dependency sequence.
- **Shift carry:** supplies a later left-shifted argument.

On the first pass, the destination component and invocation value are the same freshly obtained four-scaled result. The payload is the scaled result retained from the first region. The index word is the external word. The selector base was retained before the first region, and the shift carry is zero.

The table preserves the interleaving of memory accesses. Unless explicitly described as uninterrupted, successive stages contain indirect invocations; their results supply the descriptive values introduced below. These calls may modify memory.

| Stage | Ordered observable behavior |
|---|---|
| 1 | Write the payload at destination component plus 20. Immediately read a word at index word shifted right by 22, plus 20. No call separates these accesses. Retain the read as the **opening word**. |
| 2 | Calls receive the invocation value and produce a two-component result. Let **first scale** denote four times its low component. Read a selector at selector base plus one; publish the opening word shifted right by 22. |
| 3 | Calls receive the high component, a forwarded result, and first scale shifted left by 28. After further calls, reread selector base plus one and clear its selected destination. |
| 4 | Further calls include two copies of a four-scaled result and produce another result. Let **first publication** denote four times that result. Write first publication to the page-scaled slot selected by first scale. |
| 5 | Calls receive first scale shifted left by 14. A later result selects a four-scaled slot receiving first publication. |
| 6 | Calls produce another two-component result. Let **second scale** denote four times its low component. Read a selector at 16,384 times first scale plus one; publish first publication masked to 30 bits, then shifted right by 20. |
| 7 | Calls consume the high component and forwarded results. Read a selector at second scale multiplied by \(2^{28}\), plus one; clear its selected destination. |
| 8 | Calls produce a new result, the **page source**. Retain four times it as the **second page selector**. Read a selector at four times second scale plus one; clear its selected destination. |
| 9 | Calls receive second scale shifted left by ten and, later, a forwarded result together with shift carry shifted left by 28. Reread four times second scale plus one and clear the newly selected destination. |
| 10 | After more calls, write page source shifted left by 14 to the page-scaled slot selected by second page selector. Retain that stored value as the **second publication**. |
| 11 | Calls receive second page selector shifted left by 14, then second publication shifted left by 28 and the unresolved additional machine-result component. A later result selects a four-scaled slot receiving second publication. |
| 12 | Further calls produce a result whose four-times value is the **third page selector**. Reread four times second scale plus one; publish second publication masked to 30 bits, then shifted right by 20. |
| 13 | Calls receive page source shifted left by 26, then a forwarded result and third page selector shifted left by 28. After more calls, reread four times second scale plus one and clear its selected destination. |
| 14 | Calls produce the **third publication**, equal to four times their final result. Write it to the page-scaled slot selected by third page selector. |
| 15 | Calls receive two copies of third page selector multiplied by 1,024, the unscaled result underlying that selector shifted left by 14, and third publication. A later result selects a four-scaled slot receiving third publication. |
| 16 | Calls produce a result whose sixteen-scaled slot receives four times that result. Calls receive three copies of the published value. A later result selects a four-scaled slot receiving the same value. |
| 17 | Another such pair follows: publish four times a new result to its sixteen-scaled slot, invoke dependencies with three copies of that value, then publish it to a later result’s four-scaled slot. Retain the original result multiplied by \(2^{30}\) as the **next selector base**, and retain the selector of the latter store as the **shift source**. |
| 18 | Calls produce the **masked-index source**. Clear next selector base plus 17, then next selector base plus one, with no call between these two byte stores. |
| 19 | After calls, repeat those same two direct clears in the same order. |
| 20 | Calls produce a result whose four-times value becomes the **next invocation value**. Write shift source shifted left by 31 to that result’s sixteen-scaled slot. Immediately read a word at masked-index source masked to 30 bits, shifted right by 20, plus 20. No call separates this store and read. |
| 21 | Calls receive next invocation value and produce the **next payload source**. A subsequent call receives the last word read shifted right by 22, then left by 28. Further calls produce a selector whose four-scaled word slot is cleared. |
| 22 | Calls produce the **final field source**. Read a selector at next selector base plus one; publish four times final field source as a byte. |
| 23 | Calls receive that four-times value and later a forwarded result together with final field source shifted left by 30. Reread next selector base plus one and save the byte as the **final selector**. Publish final field source masked to 30 bits, then shifted right by 20, at final selector plus 17. |
| 24 | Further calls occur. Explicitly reset the index word to zero. Establish the next payload as four times next payload source, and repeat unconditionally. |

The remaining carried transitions are established: the next destination component is the saved final selector; the next selector base is next selector base; the next invocation value is the value retained in stage 20; and the next shift carry is next payload source.

Consequently:

- Every pass after the first begins with a word store at an address between 20 and 275.
- Every pass after the first performs its opening extracted-index read at numeric address 20.
- The external word supplies only the first pass’s index. It is not reread.
- The final selector is saved before its selected-byte publication and the trailing calls. Later memory mutation does not replace that saved destination component.
- The two direct-clear pairs do not guarantee that a later selector read returns zero: calls intervene.

## Side effects

Visible effects consist of memory reads, word and byte writes, and dependency interactions. Computed access families may alias one another, including low numeric addresses.

No allocation, release, ownership transfer, reference-count operation, synchronization guarantee, or rollback is established. Such behavior inside unresolved dependencies remains unknown.

Partial changes can survive interrupted progress. Stores precede potentially failing accesses and calls, with no visible cleanup or error reporting.

## Dependencies

Opaque IDs below document unresolved interfaces or state sources; they do not assert unique implementations.

| ID | Role |
|---|---|
| F-U001 | Initial invocation selected through incoming link-related state; receives the second argument. |
| F-U002 | Remaining indirect invocations, except the separately distinguished continuation targets. Signatures and target expressions vary. |
| F-U003 | External 32-bit state source, read once after the first region exits. |
| F-U004 | Incoming implicit machine state and the additional forwarded result component. |
| F-U005 | Common-continuation target expression retained on the second conditional publication’s false path. |
| F-U006 | Different common-continuation target expression established on its true path. |

Calls visibly use zero to four word arguments, word results, or paired components. Complete signatures, hidden inputs, memory effects, ownership behavior, target identities, and normal-return guarantees are **documented_only**.

## Acceptance examples

These are conditional static examples, not runtime tests.

1. **Entry aliasing:** if the initial destination equals the first argument plus 20, successful ordinary-memory execution without external interference makes the following read observe the preceding store.

2. **Truncation:** fourth-argument values one and 129 both produce `0x02000000` for the entry overwrite under conditional arithmetic.

3. **Scaled zero:** a dependency result of `0x40000000` becomes zero when multiplied by four. The corresponding condition takes its false path.

4. **Branch-selected continuation:** the second condition’s false path invokes F-U005 with two zero components. Its true path invokes F-U006 with dependency-produced components, even if those components happen to be zero.

5. **Unsigned selection:** selector byte 255 selects numeric destination 272, independently of its source address.

6. **Field truncation:** a bits-20–29 field of 1,023 produces byte value 255 when published.

7. **First-region minimum:** a clear continuation condition at the first check still permits one complete pass.

8. **External index lifetime:** if the external word is `0xFFC00000`, the first final-region opening read uses address 1,043. Every later opening read uses address 20, regardless of subsequent external-word changes.

9. **Saved destination:** if the final selector is 200, the next pass begins by storing its payload at address 220. A later change to the selector’s source byte does not alter that saved component.

10. **Reread sensitivity:** if a dependency changes a selector between a publication and a later clear, the clear uses the newly read selector, not necessarily the earlier destination.

## Uncertainties

The following remain **documented_only**:

- Intended operation, data model, valid inputs, and required memory map.
- Target overflow, wrapping, alignment, byte order, and fault semantics.
- Complete dependency contracts and invocation conventions.
- Provenance and evolution of the first region’s overflow-related condition.
- Meaning of paired results and the additional forwarded machine component.
- External-state initialization, concurrent mutation, and overlap.
- Whether visible unconditional repetition reflects intended execution.

These uncertainties do not weaken explicit carried-state assignments, selector rereads, target-expression changes, or the one-time external read.

## Evidence

This contract is based solely on the supplied static representation. Established evidence includes access widths and formulas, dependency boundaries, branch-dependent target expressions, interleaved publications, explicit carried-state resets, and both repeating-region structures.

High-level intent is identified as inference. Unavailable machine and dependency semantics remain documented uncertainties.

No runtime tests have been performed. No successful execution, observed output trace, ownership guarantee, or runtime termination claim is asserted.
