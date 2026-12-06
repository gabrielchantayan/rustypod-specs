<!-- Trusted provenance: F-af6e8fb97f5f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-af6e8fb97f5f

## Purpose

F-af6e8fb97f5f exposes a long, stateful sequence of indirect calls, address calculations, memory reads, and memory writes. Its application-level purpose is not established by the supplied static evidence.

The recoverable behavior is chiefly an **ordered interaction trace**, not a conventional input-to-output transformation. The function forwards its explicit argument to an initial dependency, obtains further values through opaque calls and implicit execution state, and uses those values to select memory locations and construct subsequent arguments.

No supported interpretation identifies the operation as initialization, serialization, device control, allocation, or cleanup. Repeated field offsets and scaled addresses suggest structured state manipulation, but assigning those structures application-specific meanings would exceed the evidence.

This contract distinguishes:

- **Established static evidence:** operations and ordering visible in the supplied representation.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only unknowns:** behavior requiring unavailable calling-convention, dependency, memory-map, or instruction evidence.

All requirements below are conditional on execution reaching the corresponding operation. The supplied representation explicitly reports invalid instruction data and ends at a truncated control-flow boundary.

## Interface

### Explicit input and output

The represented interface accepts one **32-bit opaque value**. Its signedness and semantic type are unknown. It is forwarded unchanged to the first indirect call.

No explicit result is returned in the supplied representation. This does not establish successful completion: the visible path ends in an invalid-instruction termination marker rather than an ordinary return.

There is no visible error-code result, output-length result, or explicit output-buffer argument.

### Implicit inputs

The function also depends on execution state not supplied through the explicit parameter:

- An entry-time control value used to calculate the first indirect target.
- An entry-time 8-bit value used by the first direct byte store.
- An entry-time address-like value used by the first direct byte read.
- An entry-time unsigned 32-bit value used in shifts and address calculations.
- Primary and secondary results from opaque calls.
- Existing contents of all subsequently accessed memory.
- The environment’s handling of a software interrupt and invalid instructions.

These dependencies prevent the explicit 32-bit argument alone from determining behavior.

### Widths and arithmetic

The visible memory-access widths are 8, 16, and 32 bits. Several dependencies produce a represented 64-bit result whose lower and upper 32-bit halves are separately consumed.

For address and bit-pattern examples, this contract uses:

- **low8** and **low16** for truncation to the least significant 8 or 16 bits.
- **scale4**, **scale8**, and **scale16** for multiplication by 4, 8, and 16.
- **selector access** for an unsigned byte read at an address plus 1, followed by a byte write at that byte’s value plus `0x11`.

Unsigned 32-bit shifts, multiplication, subtraction, and addition retain only their 32-bit result. Right shifts of explicitly unsigned values are logical. Operations represented with signed 32-bit intermediates do not establish a portable signed-overflow contract. Examples involving those operations assume representable intermediate values unless stated otherwise.

Memory byte order is not established. Truncating a numeric word to a byte selects its low numeric byte; it is not evidence that the first byte in the word’s memory representation is selected.

### Preconditions

For a particular trace to continue:

- Every reached indirect target must be executable under the actual calling convention.
- Every reached read must be permitted at its computed address and width.
- Every reached write must be permitted at its computed address and width.
- Implicit execution-state values must be meaningful under the actual entry convention.
- Dependencies and the interrupt handler must return or resume execution wherever continuation is required.

No corresponding validation is visible. Null values, low addresses, misalignment, invalid targets, and inaccessible memory have no demonstrated recovery path.

## Behavior

### Execution model and ordering

The represented path is linear. No explicit loop, conditional branch, bounds check, or retry is visible in F-af6e8fb97f5f itself.

Opaque calls are interleaved with direct memory effects. Their order is part of the visible contract. Calls whose ordinary return values are unused cannot be discarded: their effects, secondary results, or control behavior may matter.

There are three particularly important access patterns:

| Pattern | Visible interpretation |
|---|---|
| Byte at a base plus `1` | Read as an unsigned selector, sometimes later overwritten |
| Byte at selector plus `0x11` | Direct byte destination selected by the preceding read |
| Word at a base plus `0x74` | Read as a full 32-bit value, sometimes copied in truncated form to base plus `1` |

A selector is **not** a loaded pointer. If its value is 7, the selector-based destination is address `0x18`. Its possible destinations range from `0x11` through `0x110`.

Each repeated selector expression performs a new visible read. It is not permissible to assume an earlier selector remains current across intervening calls.

### Initial forwarding and word propagation

The function first calls an entry-state-selected target with the explicit argument. Four further calls occur before the first direct memory effect.

That effect reads a byte at the implicit entry base plus 1 and writes the implicit entry byte to the resulting selector destination.

A call-derived 32-bit value is multiplied by 4 for a subsequent call argument. Later, a represented 64-bit result is passed onward as:

- Its lower half multiplied by 4.
- Its upper half.
- Its lower half shifted left by 29 bits.

A subsequent 64-bit result supplies a 32-bit payload. The next relevant call receives the lower half, upper half, a stack-relative address, and the lower half again. Neither the size nor initialization of the stack-relative region is established.

After another call, the payload is written as a 32-bit word to `scale4(secondary result) + 0x14`. The secondary result multiplied by 16 is then supplied to another call.

The function also passes a call result together with the entry unsigned value shifted right by 24.

### Early indexed and selector updates

A later unsigned call result becomes an index. The initial payload is written to `scale4(index) + 0x14`.

After intervening calls, two consecutive 32-bit writes target the same address: the entry unsigned value shifted right by 9, plus `0x34`. Their values are, in order:

1. The index multiplied by 4.
2. The index multiplied by 8.

There is no visible call between these stores.

Further calls receive the entry unsigned value shifted right by 19, a secondary call result, and the index shifted left by 5. Another returned value, multiplied by 4, is then written twice consecutively to `scale8(index) + 0x34`.

The following selector-based byte updates use `scale8(index)` as their selector-read base:

- First, a byte derived from the index masked to 29 bits and shifted right by 19.
- Later, zero.

Between them, a 64-bit result is passed as two halves together with the masked index shifted right by 12.

A later 32-bit payload is stored as a **16-bit value** at `scale4(entry unsigned value shifted right by 9) + 0x14`. The full payload is subsequently forwarded and stored as a 32-bit value at a separately selected word destination. The halfword store does not authorize modifying neighboring bytes.

### Scaled links and saved-selector writes

The next region repeatedly obtains indices and stores scaled earlier results at indexed destinations. Visible forms include:

- A word at `scale4(index) + 0x14`.
- A word at `scale16(index) + 0x14`.
- A stored value equal to the relevant index multiplied by 4.

One index is subsequently multiplied by `0x80000` and used as a selector-read base. A returned value multiplied by 4 is truncated to a byte and written through that selector.

After more calls, the selector is read again and zero is written through it. This second selector value is retained across intervening calls. The retained value is later written as a 32-bit word both to:

- Its own value plus `0x68`.
- Its value multiplied by 4, plus `0x14`.

The retained selector is then supplied in multiple argument positions, including a call containing a literal zero. Further indexed word writes propagate it or propagate scaled call results.

### Packed-field updates and later replacement

Another call result drives two selector writes separated by opaque calls:

1. The low byte of the result multiplied by 4.
2. The low byte of the result masked to 30 bits and shifted right by 20.

The selector is reread for the second write. The selector value captured at that point is subsequently used for a word write at its value plus `0x68` and for an indexed word write at its value multiplied by 4, plus `0x14`.

After another call sequence, that indexed destination is explicitly written again, this time with the saved selector shifted right by 2. This later store remains required even if an earlier store appears redundant.

A subsequent returned index determines two word destinations:

- At `scale4(index) + 0x24`, store `scale4(index)`.
- At `scale4(index) + 0x14`, store the saved selector shifted left by 3.

The original index is also masked to 30 bits and shifted right by 20 to form another address-like value. That value receives itself at offset `0x24` and a separately obtained scaled result at offset `0x14`.

Further operations use secondary call results, including:

- A word store at four times a secondary result plus `0x14`, with that result shifted left by 18 as the value.
- A dependency argument formed by unsigned subtraction from an earlier scaled value.
- A payload store at a secondary-result-derived base plus `0x14`.
- A word store using a saved secondary result scaled by `0x100000` for the destination and by `0x40000` for the value.

The evidence does not establish that secondary results observed at different call boundaries are equal.

### Interrupt boundary and repeated zero stores

Later selector updates repeat the low-byte and masked-upper-field pattern. They are followed by several explicit zero writes, separated by opaque calls.

The function then derives an unsigned value by multiplying a call result by 4 and invokes **software interrupt `0xa8`**.

If execution resumes:

- Another selector-based zero write occurs.
- A dependency receives the derived value three times and zero as its fourth argument.
- The derived value shifted right by 2 becomes another selector-read base.
- Multiple further selector-based zero writes occur, each at its own visible point.
- A named global storage location is assigned zero.

The global store’s width and overlap with other storage are not established. Its placement before a following selector write is visible.

The interrupt is not established to be an error report, system call, successful exit, or resumable service. Post-interrupt requirements apply only if control reaches them.

### Word-to-byte copies and width-sensitive low addresses

The next region reads a word at a scaled base plus `0x74`, writes its low byte to that base plus 1, and passes a full word read onward. In the first such occurrence, the word is visibly read again after the byte store. Those two reads must not be collapsed into one assumed value.

A subsequent occurrence captures a word, copies its low byte to offset 1, and later writes the captured full word to an indexed destination after intervening calls.

More indexed stores and selector updates follow, including a direct zero word store. A word’s most significant byte is extracted by shifting right by 24 and is then used as an address-like base for selector operations.

Later calculations derive an unsigned value by shifting left by 19. That value is used for a direct byte write at offset `0x0f` and for selector operations based on multiplication by `0x400`.

A further value is formed by masking that shifted value with `0x3fffff` and shifting left by 8. Under unsigned 32-bit arithmetic, this result can contain bits only in positions 27 through 29. Consequently, multiplying it by `0x80000` or `0x100000` yields zero.

Thus, on the represented arithmetic, later selector reads using those products plus 1 target **address `0x01`**. These are not necessarily ordinary object-relative accesses. The corresponding selector destinations remain dependent on the byte actually read at address `0x01`.

### Final linked-state region

The remaining visible region includes:

- Additional word reads at offset `0x74` and low-byte copies to offset 1.
- A word read at offset 4, followed by selector operations through that value and through a right-shifted derivative.
- Extraction of upper word fields, including shifts by 22 and masks of 9 bits.
- Indexed stores of shifted field values.
- Word writes at offsets `0x14`, `0x24`, and `0x34`.
- Byte writes at offsets `1`, `7`, `0x0d`, and selector destinations.

A represented 64-bit result supplies an upper 32-bit half that is written to an address at offset `0x34`, replacing an earlier value there after intervening calls.

The path also contains direct byte stores to **address `0x11`** and **address `0x0d`**. Address `0x0d` first receives a saved byte and later receives `0xc0`; opaque calls occur between these stores.

A call in this region receives twice a saved byte together with the literal arguments `0x98` and `0x260`. These literals are established argument values; their meanings are unknown.

Near the end, a word is read at a derived base plus `0x74`, further indexed writes propagate call-derived values, and selector bytes are written first with a truncated multiplied value and later with a masked upper field. Two additional selector-based zero stores occur with calls between them.

The final visible operations are indirect calls, followed by an invalid-instruction termination marker. No ordinary return or completed cleanup is established.

## Side effects

The function directly mutates memory selected by implicit state, call results, secondary results, loaded words, and loaded bytes.

Observable ordering includes:

- Repeated writes to the same destination.
- Repeated reads that may produce different values.
- A read, intervening write, and second read of a word.
- Stores before and after opaque calls.
- Stores before and conditionally after the interrupt.
- Direct writes to low numeric addresses.

No transactional behavior, rollback, atomicity, synchronization, or idempotence is established.

No visible operation explicitly allocates or releases memory. Passing a stack-relative address to a dependency does not establish ownership transfer, permitted retention, or safe asynchronous use.

Dependencies may independently modify globals or any shared memory available to them. This contract does not assume they preserve earlier memory contents.

## Dependencies

Only F-af6e8fb97f5f has a supplied verified function identity. The following opaque IDs are **contract-local labels for unresolved dependency roles**, not claims that target identities have been recovered:

| Opaque ID | Role |
|---|---|
| F-000000000001 | Initial indirect call, selected from implicit entry control state; receives the explicit 32-bit argument |
| F-000000000002 | Remaining unresolved indirect-call occurrences, with occurrence-specific targets, arguments, and results |
| F-000000000003 | Environment handling of software interrupt `0xa8` |
| F-000000000004 | Environment behavior at the invalid-instruction boundary |

F-000000000002 denotes a family of unresolved occurrences, **not one shared callee**. Most targets are calculated from site-associated control values plus a common displacement; several use different displacements. Target arithmetic alone does not establish semantic equivalence.

Unknown dependency properties include return guarantees, result conventions, global preservation, memory ownership, exceptions, and external effects. Represented 64-bit results might reflect a paired-result convention rather than a semantic 64-bit object.

## Acceptance examples

These examples specify conditional static trace expectations. They are not runtime results.

1. **Initial forwarding.** If execution reaches the first dependency with explicit input `0x89abcdef`, that dependency receives the unchanged 32-bit pattern `0x89abcdef`.

2. **Selector addressing.** If a selector read yields `0x7f`, the following selector-based byte store targets `0x90`. It does not target the original base plus `0x11`.

3. **Rereading selectors.** If an intervening dependency changes a selector from 3 to 9, a later visible selector read uses 9 and selects address `0x1a`, not `0x14`.

4. **Consecutive word stores.** If the early index is 5, the paired stores at the entry-derived base plus `0x34` write 20 and then 40. Observing only final memory is insufficient to validate the ordered trace.

5. **Halfword truncation.** If the payload for the halfword store is `0x12345678`, the numeric 16-bit value stored is `0x5678`. Adjacent bytes outside that halfword are not part of this store.

6. **Packed byte extraction.** For the 30-bit-masked, right-by-20 selector update, a result of `0x12345678` produces intermediate value `0x123` and stored byte `0x23`. The store is truncated, not saturated.

7. **Repeated word read.** If the first word read at offset `0x74` yields one value and the read after the offset-1 byte store yields another, the forwarded argument follows the second read where the representation explicitly rereads it.

8. **Interrupt termination.** If interrupt handling does not resume, no post-interrupt store is required. If it resumes at the represented continuation, subsequent visible effects remain required.

9. **Unsigned product collapse.** For the masked-and-shifted value described above, multiplication by `0x80000` produces zero in 32 bits. The associated selector read therefore targets `0x01`.

10. **Failure before continuation.** If an early indirect target faults, the evidence provides no requirement that later stores occur, that earlier stores are undone, or that an error status is returned.

## Uncertainties

The following remain **documented_only**:

- Whether the represented path accurately reflects executable instructions throughout.
- The true entry convention and validity of implicit inputs.
- Application-level purpose and object layouts.
- The identities and contracts of indirect targets.
- Exact production points and guarantees of secondary results.
- Endianness, alignment rules, and mapped status of low addresses.
- The width and aliasing of the zeroed named global.
- Whether apparent structures are objects, hardware mappings, encoded references, or representation artifacts.
- Whether interrupt handling resumes.
- Whether the invalid-instruction boundary is reachable.
- Whether execution continues beyond the supplied boundary.
- Any successful completion, recovery, allocation, release, or ownership protocol.

Repeated offsets suggest structured state; repeated scaled values suggest links or encoded references. These are inferred possibilities only and impose no acceptance criteria.

## Evidence

This contract is based solely on the supplied static representation.

Established evidence includes the explicit 32-bit parameter, indirect-call ordering, visible argument construction, access widths, selector reads, truncating stores, masks and shifts, software interrupt `0xa8`, direct low-address writes, and the reported invalid-instruction boundary.

Confidence is limited by explicit warnings concerning invalid instruction data and overlapping global storage. Those warnings preclude treating the representation as a complete, validated execution model.

No runtime tests have been performed. No dependency implementation, memory map, caller, instruction stream, or external behavioral trace has been examined. All acceptance examples are conditional consequences of the supplied static evidence.
