<!-- Trusted provenance: F-0eb5446aaad3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0eb5446aaad3

## Purpose

F-0eb5446aaad3 performs an ordered sequence of dependency invocations, byte accesses, 32-bit memory publications, and arithmetic transformations, followed by an unconditional loop. The supplied representation contains no normal return.

No application-level purpose is established. Repeated masks and offsets suggest manipulation of packed state, but that is **inferred intent**, not evidence of a particular format, protocol, device, or ownership model.

This contract distinguishes **established static evidence**, **conditional arithmetic consequences**, and **documented_only unknowns**. Warnings about invalid instruction data, omitted unreachable regions, and overlapping global storage limit correspondence with executable behavior. Reachability of every represented operation is not established.

## Interface

### Explicit and implicit inputs

| Interface element | Width | Established use |
|---|---:|---|
| First explicit input | 32 bits | Argument to the initial indirect invocation. |
| Second explicit input | 32 bits | No explicit use represented. |
| Third explicit input | Unsigned 32 bits | Address calculations, masked-region selection, and initialization of an exposed stack slot. |
| Return value | None declared | No returned result or status represented. |

The second input’s lack of explicit use does not resolve its significance under the unknown calling convention.

Implicit inputs include an initial invocation-target basis, an incoming unsigned 32-bit arithmetic quantity, an early byte-write base, an opaque incoming word, two additional stack-resident words, and a late secondary call-associated result. Their initialization and origins are **documented_only**. Memory contents and dependency results are further inputs.

The incoming arithmetic quantity supplies scaled addresses and bytes. It also supplies an established dependency argument: its logical right shift by 30.

### Widths and layout

Explicit byte dereferences access eight bits; explicit word dereferences access 32 bits. Some dependency results are represented as 64 bits, with separately consumed low and high 32-bit halves.

The global associated with absolute location 0x3c is different: the representation establishes conversion of its value to unsigned 32 bits, but not its declaration or underlying load width.

Arithmetic consequences below use a conditional 32-bit bit-vector model: multiplication, addition, and left shifts retain the low 32 bits; unsigned right shifts are logical; byte publications retain the low eight bits. Signed-rendered expressions do not independently establish executable overflow or shift semantics.

Offsets are byte offsets. They establish address relationships, not object boundaries or semantic fields. Endianness, alignment, mappings, and permissions remain **documented_only**.

### Preconditions and errors

Progress requires valid reached invocation targets and valid memory accesses at their actual widths. Explicit inputs alone do not provide a sufficient validity predicate.

No validation, bounds checking, null checking, error return, or recovery is represented. Dependency failures, invalid-access outcomes, and non-returning calls remain unresolved.

## Behavior

### Observation model

The phases below preserve significant represented ordering. Dependency calls are observable boundaries, including calls with no displayed arguments or unused results. Displayed arguments do not establish a complete ABI.

A captured operand is distinguished from a later read of its original storage. Reuse of a captured value does not imply that dependencies preserved the storage. Repeated writes and fresh selector reads must not be replaced by descriptions of final state alone.

A **selected-byte publication through a component** means an eight-bit read at that component plus 1, zero-extension of the selector, and an eight-bit write at selector plus 0x11. Its destination lies between 0x11 and 0x110 inclusive. Each represented occurrence performs a fresh selector read unless explicitly described as using a captured selector.

### Initial scaled publications and arguments

The initial indirect invocation receives the first explicit input. Additional calls produce a 64-bit result. The routine writes the incoming arithmetic quantity’s low byte at the incoming byte-write base plus 1, then writes the result’s high half at the incoming arithmetic quantity plus 0x34.

The following table describes the successive publication pairs and the argument to the next invocation. Each pair writes the byte before the word. Calls intervene between pairs.

| Scale of incoming arithmetic quantity | Published 32-bit word | Next invocation’s displayed argument |
|---|---|---|
| One | Initial 64-bit result’s high half | That result’s low half shifted left by two |
| Two, first pair | A newly obtained result shifted left by two | Original incoming unsigned quantity logically shifted right by 30 |
| Two, second pair | A later 64-bit result’s high half | That result’s low half shifted left by two |
| Four, first pair | A newly obtained result shifted left by two | That same result shifted left by two |
| Four, second pair | A later 64-bit result’s high half | That result’s low half shifted left by two |
| Eight, first pair | A newly obtained result shifted left by two | That same result shifted left by two |
| Eight, second pair | A later 64-bit result’s high half | That result’s low half shifted left by two |

Each word destination is the corresponding scaled quantity plus 0x34. Each byte contains that scaled quantity’s low byte. All these byte writes target the incoming byte-write base plus 1 except the final scale-eight write, which targets absolute byte address 1.

The scale-two argument derived by shifting the original quantity right by 30 ranges from zero through three. It is not derived from the doubled quantity.

### Indexed publication and conditional replacement

A selected index receives the opaque incoming word at sixteen times that index plus 0x14. After calls, the same destination is cleared. The invocation following the first write receives four times the index; the invocation following the clear receives a newly obtained result shifted left by two.

Another unsigned result supplies a four-times-result component and a second component obtained by masking with 0x3fffffff and shifting right by 20. At the first component, the routine writes the component itself at offset 0x24, then the earlier index shifted left by five at offset 0x14.

A subsequent invocation receives the masked result shifted right by three and the four-times-result component. After further calls, including an invocation receiving a new result shifted left by two, the corresponding two writes occur relative to the second component. That component ranges from zero through 1023.

A later 64-bit result is tested for nonzero low 30 bits. A nonzero test replaces the retained four-times-result component with zero; otherwise it remains unchanged. A following invocation receives the tested result’s high half. Later, another invocation receives a dependency result together with the retained or replaced component shifted right by five.

### Third-input selectors and region reads

The third input multiplied by 0x200000 forms a selector component. One selected-byte publication contains the low byte of the earlier 0–1023 component. Three subsequent selected publications clear destinations through the same component, with calls between occurrences and a fresh selector read each time.

The third input is also saved into a 32-bit stack slot. A separate region base is formed by masking that input with 0x7ff and shifting left by 16.

The explicit 32-bit region reads occur in this order:

1. Offset 8.
2. Offset 16.
3. Offset 0.

The captured offset-0 word multiplied by 0x400 becomes a selector component. A selected byte receives the captured offset-8 word’s low byte. After calls, another selected byte receives that same captured word logically shifted right by 22 and truncated to eight bits.

The offset-16 word is logically shifted right by five. Subsequent shifted forms feed dependency arguments and later selector calculations.

### Five-bit extraction and stack-derived bytes

A separately captured dependency result undergoes 32-bit left shifts by four and 21, followed by a logical right shift by 27. Under the width model, this extracts original bits 2–6, producing zero through 31.

A direct byte write at extraction plus 3 precedes a selected-byte write through the component derived from the region’s offset-0 word. The direct write contains a dependency-produced byte shifted left by two and truncated. The selected write contains the extraction.

Twice the extraction becomes another selector component. Its selector source ranges over odd addresses 0x01–0x3f. Two selected clears through this component are separated by calls.

One incoming stack word is captured before additional calls. Later, the byte at absolute address 1 is captured and selects a destination receiving that word’s top five bits. After further calls, absolute address 1 is read again and selects a destination receiving the other incoming stack word’s low byte.

These are independent selector observations. A subsequent invocation uses the first captured selector, twice that selector, the selector again, and four times the selector.

Additional components formed by masking retained quantities with 0x3fffff and multiplying by 0x20 support further selected clears.

### Cross-indexed publications and chained bases

A selector is captured and its destination cleared. Following calls, that captured selector is published as a zero-extended word at four times a newly selected index plus a retained base. The base is then published at four times the captured selector plus 0x14.

Later transitions include publication of captured selectors at indexed destinations, publication of four times an index at sixteen times that index plus 0x14, and a word read at four times an index plus 0x14. The captured word shifted right by 22 and then left by two is published at a later four-times-index destination plus 0x14.

A retained byte multiplied by 0x200000 supplies another base. Its offset-0x24 word is cleared before its offset-0x74 word is read. After calls, the captured offset-0x74 word itself serves as a base: its offset-0x24 word is cleared, then its offset-0x74 word is read and passed to a dependency. Neither stage has a represented null check.

Further writes publish a retained index shifted left by 23. One destination uses a 64-bit result’s high half as an index; a later destination uses an independently selected index.

### Later selectors and stack-address exposure

Selected publications through the retained chained base contain a dependency result shifted left by two, then its masked-and-right-shifted portion, then zero. A later component derived from another masked result supports additional clears.

One unresolved fixed-target invocation receives two leading zeros and a newly obtained result shifted left by two.

The saved-third-input slot’s address is subsequently passed as a third argument twice: first after two zero arguments, and later after two equal arguments derived from four times an index. No read-only restriction, retention permission, or ownership transfer is established.

A retained masked result shifted right by 26 supplies a quantity from zero through 15. Selected writes through that small component publish a shifted dependency result and, after calls, the top four bits of that captured shifted 32-bit result. These four bits are distinct from the earlier five-bit extraction.

Intervening indexed phases publish four-times-index values at sixteen-times-index destinations plus 0x14 and subsequently at independently selected four-times-index destinations plus 0x14.

### Mapped invocation and offset-0x74 writes

F-de87e5a99b91 receives three equal arguments. Each is the retained 0–15 quantity shifted left by ten and then logically right by seven: eight times that quantity, ranging from zero through 120 in increments of eight.

Additional calls produce a 64-bit result. Its low half is written at the small-derived base plus 0x74. Its high half shifted left by three is passed twice to another invocation, alongside two copies of the low half.

The captured low half is later written at four times a newly selected index plus 0x74.

Another result masked with 0x3fffffff supplies a right-shift-by-five value published first at a sixteen-times-index destination plus 0x14, then at an independently selected four-times-index destination plus 0x14. Its right-shift-by-six value becomes a selector component. Selected publications contain a new result shifted left by two and, after calls, its masked value shifted right by 20.

### Global capture and repeated publication

The value of the global associated with 0x3c is converted to unsigned 32 bits and captured. The destination is four times a previously captured low result half logically shifted right by seven, plus 0x14.

The captured conversion result is written there twice as a 32-bit word, with dependency calls between writes. The first following invocation receives that captured value. No second global evaluation is represented. The global’s underlying access width remains unknown.

### Ordered post-global memory transitions

The following captures and updates are distinct:

- A first selected index determines a sixteen-times-index destination plus 0x14, which receives four times that index. The routine then captures a word at four times the same index plus 0x14. After calls, it repeats the earlier write to the sixteen-times-index destination.
- A second selected index determines another sixteen-times-index destination plus 0x14, again receiving four times its index. The routine captures a second word at four times this second index plus 0x14. After calls, it writes the **second captured word logically shifted right by eight back to that captured address**. This is not a fresh read-modify-write of dependency-modified contents.
- A subsequent index receives its four-times-index value at its sixteen-times-index destination plus 0x14. After calls, including an invocation receiving the **first captured word shifted right by 16**, that four-times-index value is written at four times the same index plus 0x14.
- Another indexed phase writes and later republishes four times its selected index at the same sixteen-times-index destination plus 0x14.
- A further selected index is first associated with a publication of four times that index at its sixteen-times-index destination plus 0x14. A destination base is then formed as **eight times the first captured word logically shifted right by eight**. After intervening calls, four times this further selected index is written at that base plus 0x14.
- A later phase performs another sixteen-times-index publication. An invocation then receives the captured-word-derived base twice, the first captured word shifted right by 16, and a further shifted retained quantity. After calls, **the base itself is written at that same base plus 0x14**.

The first captured word remains the operand for these derivations; no reread of its original location is represented. Likewise, the second capture and its address remain operands across calls. Dependencies may alter any aliased memory between the explicit accesses.

### Remaining publications and terminal loop

A secondary call-associated result multiplied by 0x1000000 is written at that result multiplied by 0x4000000 plus 0x14. After calls, the same captured product is published at a newly selected four-times-index destination plus 0x14. The result’s origin and ABI status remain unresolved.

Further indexed phases publish scaled indices and a retained portion of the first post-global captured word. One destination first receives four times its selected index and, after calls, receives sixteen times that same index.

Later selected bytes receive a shifted dependency result and its masked-and-shifted portion. A direct destination formed from a retained quantity shifted right by seven plus 0x1c receives another shifted result’s low byte. Selected clears follow.

Before the loop, a new result masked with 0x3fffffff and shifted right by 25 produces zero through 31. A selected clear occurs, an invocation receives twice this small quantity, and another call supplies the initial carried argument.

Each iteration invokes a dependency with the carried argument and the loop quantity logically shifted right by eight. Further calls precede a fresh selector read at a fixed retained component multiplied by 0x400 plus 1 and a clear at selector plus 0x11. More calls follow. The final result shifted left by two becomes the next carried argument; that result shifted left by 26 replaces the loop quantity.

The first right-shift-by-eight argument is zero. Subsequent arguments need not be zero. No loop bound, cancellation branch, success indication, or normal return is represented.

## Side effects

Explicit effects include byte and 32-bit writes, stack-slot initialization, stack-address exposure, and dependency invocations.

Accesses may alias each other, selector storage, globals, or dependency-visible storage. Even accesses without intervening calls may interact through aliasing. No disjointness, atomicity, synchronization, transaction, rollback, or recovery guarantee is established.

No allocation or release is identifiable by meaning. Dependencies are not assumed to preserve globals, stack storage, or other memory, or to acquire, retain, or release ownership. They may fail or not return.

## Dependencies

| Dependency | Established interaction | Unresolved properties |
|---|---|---|
| F-de87e5a99b91 | One invocation with three equal arguments: 0, 8, …, 120. | Meaning, complete ABI, result, effects, ownership, errors, termination. |
| Unresolved indirect targets | Ordered invocations whose displayed arguments and selected results participate in the described transitions. | Identities, undisplayed arguments, preservation rules, lifetimes, errors, termination. |
| Unresolved fixed target | One invocation with two zeros followed by a dependency-derived value shifted left by two. | Identity and semantic guarantees. |

Unresolved targets are not assigned invented function identities.

## Acceptance examples

These are **conditional static examples**, not executed tests. Each assumes the relevant operations are reached and accesses and invocations are valid.

1. **Scale-two argument:** An incoming unsigned arithmetic quantity of 0xc0000001 gives argument 3 immediately after the first doubled-quantity publication pair. The argument uses the original quantity, not its doubled value.

2. **Five-bit extraction:** A dependency result of 8 produces extraction 2, direct destination 0x05, selected publication value 2, and doubled selector component 4. A result of 0x7c produces 31; 0x80 produces zero.

3. **Fresh selectors:** Selector observations of 2 and 7 select destinations 0x13 and 0x18, despite an unchanged selector-source expression.

4. **Region selection:** Third inputs 1 and 0x801 both produce region base 0x10000. Overall behavior need not match because unmasked uses remain. The region’s word reads remain ordered at offsets 8, 16, and 0.

5. **Conditional replacement:** Any nonzero low-30-bit portion triggers replacement with zero. Bits exclusively above that portion do not.

6. **Global capture:** A conversion result of 0x11223344 is published twice, even if a dependency changes the global between writes. This establishes no underlying global load width.

7. **Second post-global capture:** If the second captured word is 0x12345678, its later writeback is 0x00123456 at the captured address, even if intervening calls changed that address’s contents.

8. **First-capture-derived destination:** A first captured word of 0x00001234 produces base 0x90. If the relevant separately selected index is 7, the earlier publication at 0xa4 is 0x1c; the later publication there is 0x90. Intervening dependency writes are not excluded.

9. **Mapped invocation:** Retained small quantity 15 produces three arguments equal to 120.

10. **Loop transition:** If an iteration’s final result is 1, the next carried argument is 4 and the next loop quantity’s right shift by eight is 0x40000 under the width model.

## Uncertainties

The following remain **documented_only**:

- Entry validity, instruction boundaries, omitted regions, and executable reachability.
- Complete calling conventions and implicit-input origins.
- Executable treatment of signed-rendered arithmetic.
- The global at 0x3c: declaration, underlying access width, physical access decomposition, and overlapping-storage relationships.
- Alignment, endianness, mappings, permissions, and low-address accessibility.
- Dependency identities and semantic contracts, including preservation, ownership, failure, and termination.
- Storage extents, semantic layouts, lifetimes, alias restrictions, and concurrency behavior.
- Whether dependencies modify or retain the exposed stack address.
- Executable exits absent from the supplied representation.

## Evidence

The supplied static representation and opaque dependency mapping are the behavioral evidence. Prior prose and reviewer feedback are not independent evidence.

Explicit accesses establish byte and 32-bit word operations, ordered region reads, fresh selector observations, captured-value reuse, stack-address exposure, the mapped invocation, and the unconditional loop.

The initial scale-two sequence explicitly supplies the original incoming unsigned quantity shifted right by 30. The post-global sequence explicitly establishes two separate word captures, second-capture shifted writeback, and two ordered publications to a base derived from the first capture.

The global expression establishes an unsigned 32-bit conversion, not a known-width load. Arithmetic ranges and extraction examples are conditional on the stated width model.

**No runtime tests have been performed.**
