<!-- Trusted provenance: F-355a5ac6be1b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-355a5ac6be1b

## Purpose

F-355a5ac6be1b performs an ordered sequence of dependency calls, byte writes, and 32-bit state mutations, followed by an unconditional repeating suffix.

The supplied static representation establishes access patterns and numerical relationships, but not an application-level purpose. It does not establish that the routine initializes an object, implements a protocol, or manages a resource. Repeated scaled addresses and field offsets suggest structured or encoded state; that interpretation is not required by this contract.

The representation carries warnings about invalid instruction data, removed unreachable regions, and overlapping global symbols. Accordingly, this contract distinguishes behavior visible in that representation from guarantees about an executable implementation. Instruction-level fidelity, unresolved interfaces, and unavailable declarations remain **documented_only**.

## Interface

### Explicit arguments

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits, interpretation unspecified | Supplied to the initial indirect call. |
| Second argument | 32 bits, interpretation unspecified | No direct use appears in the represented body. |
| Third argument | Unsigned 32 bits | Participates in scaled address formation, selects a masked memory region, and initializes an address-exposed stack slot. |

The second argument’s absence from visible expressions does not prove that actual execution or dependencies cannot observe it.

### Additional state

The represented body also consumes:

- An incoming control-link value used to form the initial indirect call target.
- An incoming unsigned 32-bit scaling value.
- An incoming address-like base for early byte writes.
- An incoming unspecified 32-bit payload for an early word write.
- Two separately referenced stack-resident 32-bit values.
- An auxiliary value attributed to a later dependency’s additional result channel.

The auxiliary result is not established as an entry argument. Its production and calling-convention meaning are unavailable.

These requirements prevent treating the routine as a fully specified portable three-argument API. Implicit register inputs, stack placement, pointer representation, and auxiliary return channels are **documented_only**.

### Outputs and completion

No explicit return value is represented.

If execution reaches the final repetition, accesses continue to succeed, and dependencies return normally, the represented routine does not return. This does not exclude earlier faults, dependency termination, nonlocal control transfer, or differences between the supplied representation and executable behavior.

### Widths and arithmetic

The representation explicitly distinguishes byte accesses, 32-bit accesses, and dependency results represented as 32 or 64 bits. Where a 64-bit result is split, the lower and upper halves each contain 32 bits.

Byte stores retain the low eight bits of their payload. Unsigned right shifts are logical. Bit masks apply to the represented numerical value; they do not establish byte order.

Numerical examples involving overflowing multiplication or signed left shifts assume a **truncating 32-bit machine interpretation**: the resulting bit pattern retains the low 32 bits. That assumption is not an unconditional source-language guarantee. Actual instruction arithmetic, signed-overflow behavior, alignment, and byte order remain **documented_only**.

A separate exception concerns the global associated with absolute address 0x3C: its value is consumed after conversion to an unsigned 32-bit quantity, but its declaration and underlying memory-access width are unavailable. That conversion establishes the captured low 32 bits, not a 32-bit backing read.

## Behavior

### Observable ordering

Dependency calls and memory accesses occur in the represented order. A write preceding a dependency is not interchangeable with a write following it.

Numerous call sequences have five invocations: an initial invocation with displayed arguments, three intermediate invocations without displayed arguments, and a final invocation whose result is consumed. Other sequences have different arrangements. They must not be collapsed into a single pure operation.

Calls with no displayed arguments may still consume implicit state or alter memory. No dependency contract establishes preservation of globals, selectors, stack storage, or other reachable memory.

The descriptions below group related transitions without asserting that the groups are atomic or isolated.

### Initial scaled writes

An initial indirect call receives the first explicit argument. Subsequent call sequences alternate with paired byte and word writes.

Let the *entry scale* denote the incoming unsigned scaling value and the *entry byte base* denote the incoming byte destination base. The paired writes have this progression:

| Stage | Byte destination | Byte payload | 32-bit destination | 32-bit payload |
|---|---|---|---|---|
| Original scale | Entry byte base + 1 | Entry scale, truncated | Entry scale + 0x34 | Upper half of a 64-bit result |
| Twice the scale | Entry byte base + 1 | Twice the entry scale, truncated | Twice the entry scale + 0x34 | A 32-bit result shifted left 2 |
| Twice the scale, repeated | Entry byte base + 1 | Same scaled payload | Same scaled destination | Upper half of a later 64-bit result |
| Four times the scale | Entry byte base + 1 | Four times the entry scale, truncated | Four times the entry scale + 0x34 | A 32-bit result shifted left 2 |
| Four times the scale, repeated | Entry byte base + 1 | Same scaled payload | Same scaled destination | Upper half of a later 64-bit result |
| Eight times the scale | Entry byte base + 1 | Eight times the entry scale, truncated | Eight times the entry scale + 0x34 | A 32-bit result shifted left 2 |
| Eight times the scale, repeated | Absolute address 0x01 | Same scaled payload | Same scaled destination | Upper half of a later 64-bit result |

Each row writes the byte before the word. Dependency calls separate the rows. Lower halves of the paired results, shifted left two bits, are forwarded to subsequent calls. Other arguments include the entry scale shifted right 30 bits and shifted forms of intervening results.

The final byte destination is explicitly absolute address 0x01. It is not established as equivalent to the entry byte base plus 1.

A later dependency result determines a word destination by multiplication by 16 and addition of 0x14. The incoming unspecified 32-bit payload is written there. After another call sequence, the same retained destination receives zero. Both writes remain observable.

### Derived word fields and conditional retained value

An unsigned dependency result produces two quantities:

- Four times the result.
- Its low 30 bits shifted right 20, yielding a value from 0 through 1023.

For each quantity, the routine writes the quantity at its own offset 0x24 and writes an earlier result shifted left five bits at offset 0x14. The first pair precedes intervening calls; the second pair follows them.

A subsequent 64-bit result controls a conditional change to the retained multiply-by-four value:

- If any of the result’s low 30 bits is set, the retained value becomes zero.
- Otherwise, it retains the earlier multiply-by-four value.

The zero assignment derives from state visibly set to zero earlier. Bits above bit 29 do not select this assignment.

### Byte-selected writes and third-argument region

A recurring operation first reads an unsigned byte from a selector base plus 1, then writes one byte at the selector value plus 0x11. The final destination therefore lies between absolute addresses 0x11 and 0x110 inclusive.

Each explicitly represented selector access is a fresh read. Calls between accesses can change the next destination.

Initially, the selector base is the third argument multiplied by 0x200000. The first payload is the low byte of the preceding low-30-bit, right-shift-20 quantity. Three later accesses through this selector base write zero, with intervening calls.

The third argument is also copied into a 32-bit stack slot. Its low 11 bits select a region base by shifting left 16 bits. After further calls, the routine reads three 32-bit fields from that region, in this order:

1. Offset 0x08.
2. Offset 0x10.
3. Offset 0x00.

The offset-0 word, multiplied by 0x400, becomes another selector base. Through that base, the routine writes the low byte of the offset-8 word, later writes the low byte of that word shifted right 22, and later writes a small derived integer.

The offset-0x10 word is shifted right five bits and used in further scaling. A distinct dependency-derived quantity, narrowed by shifts, selects a direct byte destination between 0x03 and 0x22. That direct store receives a dependency-produced byte value shifted left two bits and then narrowed back to a byte.

### Absolute selectors and table-like mutations

Further selector writes include repeated zero payloads, the upper five bits of one incoming stack word, and the low byte of another incoming stack word.

The first stack-derived write captures the byte at absolute address 0x01 and uses that captured selector. The second stack-derived write reads that absolute selector again after intervening calls. The two writes need not target the same address.

Under truncating 32-bit arithmetic, another selector base in this segment becomes zero: an accumulated left shift places all retained bits above the low 22 bits, after which a low-22-bit mask removes them. Its selector access consequently reaches absolute address 0x01. This arithmetic consequence does not establish intentional low-memory use.

The routine subsequently captures another selector and performs 32-bit table-like mutations. Visible relationships include:

- A dependency-derived index multiplied by 4, plus a retained base, receives the captured selector.
- The selector multiplied by 4, plus 0x14, receives that retained base.
- Further dependency-derived indices multiplied by 4, plus 0x14, receive captured or shifted values.
- An index multiplied by 16, plus 0x14, receives that index multiplied by 4.
- A word read at an index multiplied by 4, plus 0x14, later supplies a payload shifted right 22 and then left 2.

Stores and subsequent reads can alias. Their ordering must be preserved rather than interpreted as independent object-field updates.

### Clearing and propagation through offsets 0x24 and 0x74

A captured byte selector multiplied by 0x200000 forms a base. The routine writes zero at that base plus 0x24, then reads a 32-bit word at that base plus 0x74.

After intervening calls, the loaded address-like value receives zero at offset 0x24. A further 32-bit value is read at its offset 0x74 and passed to a dependency.

A subsequent 64-bit result contributes its upper half as a scaled word-store index. Its lower half is passed onward. A retained shifted payload is written at the upper-half-derived index multiplied by 4 plus 0x14, and later at another dependency-derived destination with the same offset.

The representation establishes no pointer validation or resource-release meaning for these operations.

### Stack-address exposure and mapped dependency

Later calls receive the address of the stack slot initialized from the third argument. One such call has two zero arguments before that address. Another has two equal scaled arguments before the address.

Dependencies may mutate or retain that address; neither read-only access nor non-retention is established. The visible slot initialization does not establish ownership transfer.

Additional table-like writes propagate indices multiplied by 4 into destinations formed by multiplication by 16 and offset 0x14. Byte-selected writes continue, carrying shifted result bytes and upper fragments.

A retained four-bit quantity is scaled, and F-de87e5a99b91 is invoked once on the represented forward path with three equal arguments. Under truncating 32-bit arithmetic, their common value is eight times that four-bit quantity: 0 through 120 inclusive, in increments of 8.

After further calls, another 64-bit result supplies:

- A lower-half payload written at a retained base plus 0x74.
- An upper half shifted left three bits and passed as two equal arguments.

The lower-half payload is retained and later written at another dependency-derived index multiplied by 4 plus 0x74.

### Later transformations and the global associated with 0x3C

Further mutations use low-30-bit fragments shifted right five or six bits, propagated through word stores, and byte-selected writes of shifted payloads followed by masked upper fragments.

The routine then reads the global associated with absolute address 0x3C and captures its low 32 bits. **The declaration, backing storage width, and underlying load width are unknown.** The visible unsigned conversion must not be interpreted as evidence of a 32-bit memory read.

The captured 32-bit value is:

- Written as a 32-bit payload at a retained destination derived from an earlier result shifted right seven bits, multiplied by 4, and offset by 0x14.
- Passed to a dependency.
- Written again as a 32-bit payload to the same retained destination after intervening calls.

No second read of the 0x3C-associated global is represented for that second store.

Subsequent operations include explicit 32-bit word loads at scaled destinations plus 0x14, later propagation of right-shifted values, repeated stores to retained destinations, and calls receiving values shifted right 8 or 16 bits.

An auxiliary dependency result supplies large-scale expressions: a value multiplied by 0x1000000 is stored at that auxiliary value multiplied by 0x4000000 plus 0x14, then propagated to another dependency-derived word destination.

Near the end of the forward path, byte-selected stores continue. A direct byte store at a derived address plus 0x1C precedes a zero byte-selected store. Further calls and zero writes lead into the repeating suffix.

### Unconditional repeating suffix

A dependency result is masked to 30 bits and shifted right 25, producing an initial unsigned loop quantity from 0 through 31. A zero byte-selected write follows. A dependency receives twice the loop quantity, and another call produces the initial carried result.

Each iteration contains two ordered five-call sequences:

- The first starts with the carried result and the current unsigned loop quantity shifted right eight bits.
- Its final result is followed by a selector read and a zero byte store.
- The second starts with that final result shifted left two bits.
- The second sequence’s final result supplies the next carried result by shifting left two bits, and the next unsigned loop quantity by shifting left 26 bits.

The selector base is retained from before the loop. The byte at that base plus 1 is reread once per iteration; its value selects the zero-store destination.

The first iteration’s right-shifted argument is necessarily zero. Later iterations need not pass zero. There is no represented exit condition, iteration bound, or error branch.

## Side effects

The routine can mutate low absolute memory, entry-state-derived memory, dependency-derived memory, and stack storage. It reads the third-argument-selected region; the representation does not require that region to be a distinct allocation.

No allocation, release, reference counting, ownership transfer, rollback, or transactional guarantee is established. Unknown dependencies may perform such operations.

Writes are incremental. A later fault or dependency failure does not visibly undo earlier writes.

Successful continuation requires valid call targets and accessible memory for every reached access, including low absolute addresses. No bounds, null, alignment, or pointer-validity checks are represented. Fault handling is **documented_only**.

Repeated identical writes separated by calls remain distinct effects. Aliasing or dependency mutations may make the later write significant.

Concurrency, atomicity, volatile semantics, and reentrancy are **documented_only**.

## Dependencies

| Dependency category | Established interaction | Unresolved behavior |
|---|---|---|
| F-de87e5a99b91 | One direct invocation with three equal derived arguments. | Purpose, return behavior, memory effects, failures, and ownership. |
| Unresolved indirect targets | Numerous ordered invocations, with zero to four displayed arguments and results consumed at represented widths. | Opaque identities, complete interfaces, implicit inputs, side effects, and termination. |
| Unresolved fixed target | One invocation with two zeros and a dependency-produced value shifted left two bits. | Opaque identity and all further semantics. |

No opaque function IDs are available for the unresolved targets; none are invented. No represented call establishes recursion into F-355a5ac6be1b.

## Acceptance examples

These are conditional consequences of the static representation, not executed tests.

1. **Byte truncation.** A byte payload of 0x12345678 stores 0x78. An associated explicit word store remains 32 bits wide.

2. **Low-30-bit condition.** A tested 64-bit result of 0xFFFFFFFF00000000 does not select the zero assignment. A result of 1 does. A result of 0x40000000 also does not: bit 30 is outside the mask.

3. **Masked region.** Third arguments 0x00000001 and 0x00000801 both select region base 0x00010000. Their other uses are not thereby equivalent.

4. **Fresh selectors.** A selector of 5 directs a byte write to 0x16. If an intervening dependency changes the selector to 9, a later explicit reload directs its write to 0x1A.

5. **Captured global value, unknown read width.** If the value read from the global associated with 0x3C has low 32 bits 0x11223344, both subsequent represented 32-bit stores use 0x11223344. A dependency changing the backing global between those stores does not itself imply a refresh. This example assumes retained state is not otherwise altered and makes no claim about the backing read width.

6. **Split result.** For a 64-bit result of 0x1122334455667788, its upper-half payload is 0x11223344. Its lower half shifted left two bits is 0x5599DE20 under truncating 32-bit arithmetic.

7. **Mapped-call arguments.** If the retained four-bit quantity is 15, F-de87e5a99b91 receives 120 in each of its three displayed argument positions.

8. **Loop transition.** The initial loop quantity is at most 31, so its right shift by eight is zero. If an iteration’s final controlling result is 1, the next carried result is 4 and the next loop quantity is 0x04000000; the following right-shifted argument is 0x00040000.

9. **Non-returning suffix.** With successful accesses and normally returning dependencies, reaching the represented suffix causes indefinite repetition rather than normal return.

## Uncertainties

The following remain **documented_only**:

- Fidelity of recovered instruction behavior, control flow, and function boundaries.
- Complete calling convention, implicit inputs, and auxiliary result channels.
- Signed arithmetic, address wrapping, byte order, and alignment requirements.
- Declaration and backing access width of the global associated with 0x3C.
- Identities and contracts of unresolved dependencies.
- Memory-map meaning of low absolute addresses.
- Object boundaries and semantics of recurring field offsets.
- Dependency mutation or retention of exposed stack storage.
- Ownership, allocation, release, and global-preservation guarantees.
- Fault handling, interruption, nonlocal exits, and executable reachability of the loop.

## Evidence

**Established static evidence:** the supplied representation shows three explicit 32-bit arguments, additional incoming state, ordered dependency calls, explicit byte and word operations, split 64-bit results, stack-address exposure, one mapped direct dependency, and an unconditional repeating suffix. The 0x3C-associated global contributes a value converted to unsigned 32 bits; its backing access width is not established.

**Inferred intent:** scaled stores and repeated offsets may maintain encoded references or structured state. No domain interpretation is adopted.

**Verification status:** no implementation access, runtime execution, smoke checks, or tests have been performed. Acceptance examples describe conditional static consequences, not observed execution.
