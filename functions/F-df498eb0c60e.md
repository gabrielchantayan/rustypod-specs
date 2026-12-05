<!-- Trusted provenance: F-df498eb0c60e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-df498eb0c60e

## Purpose

F-df498eb0c60e performs an ordered finite sequence of indirect calls, shared-state accesses, and computed-address memory updates, then enters an unconditional loop containing further calls and byte writes.

**Established static evidence:** The supplied representation includes 8-, 16-, and 32-bit memory accesses, captured dependency results, arithmetic-derived addresses, repeated shared-state reads and writes, and no normal return path.

**Inferred intent:** Portions resemble initialization, clearing, and repeated state servicing. No particular device, protocol, record type, or application purpose is established.

This contract describes static behavior, conditional on reached calls and accesses completing. Unresolved entry state, dependency interfaces, symbol overlap, and omitted regions remain **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs and implicit entry state

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No direct use shown. |
| Second argument | 32 bits | No direct use shown. |
| Third argument | 32-bit pointer representation | Its numeric address supplies scaled destinations and call arguments; nominal pointee width is 16 bits. |
| Fourth argument | 16 bits | Supplies opening halfword stores. |

The third argument is not used solely as an ordinary array pointer. Its numeric address is multiplied by factors as large as 128 during the opening phase. A valid original pointer does not establish that those computed destinations are valid.

Additional incoming machine state supplies a component of the first indirect-call target, a word shifted left by four for that call, and a 16-bit quantity shifted left by five for opening stores. Their origins and ABI roles are unresolved. The absence of direct uses of the first two explicit arguments does not establish their irrelevance to the actual ABI.

### Output, completion, and validity

No returned value or normal return is represented. If execution reaches the terminal loop and every subsequent call and access completes, execution continues indefinitely.

Every reached indirect target must be executable, and every reached memory access must be valid at its computed address and width. This includes low addresses, address zero, dependency-derived pointers, and scaled pointer values. Actual alignment requirements are unknown.

No visible bounds check, pointer validation, error result, rollback, or cleanup path is established. Fault behavior and dependency failures are **documented_only**.

### Ownership

No allocation, deallocation, ownership transfer, or lifetime guarantee is established. Dependency-produced pointers and auxiliary outputs must not be treated as owned allocations without separate contracts. Unknown dependencies must not be assumed to retain or release memory.

## Behavior

### Widths, arithmetic, and ordering

Ordinary words and addresses are represented as 32-bit quantities. Halfword stores retain the low 16 bits; byte stores retain the low eight bits. Some results are represented as 64-bit quantities, with their lower and upper 32-bit portions forwarded separately.

Unsigned right shifts are logical. Arithmetic formulas describe represented dataflow; they do not establish portable signed-overflow or signed-left-shift semantics. Deductions involving truncating shifts are conditional on the represented 32-bit model. Exact address wrapping remains unresolved.

Repeated accesses are separate ordered events, even when their addresses and values coincide. They must not be collapsed merely because ordinary-memory final contents would match.

The following descriptive shared-location labels do not imply physically disjoint storage:

- **Address seed:** supplies opening clearing destinations.
- **Reset-clear location:** explicitly cleared five times.
- **Retained-state word:** cleared twice and read three times.
- **Shared selector:** read three times for selected addressing.
- **Fixed word:** 32-bit memory at numeric address 68.
- **Shifted-result location:** receives a late unsigned result shifted right by 18.

### Opening calls and halfword writes

Four indirect calls precede the first explicit store. The first receives twice the third argument’s numeric address and the incoming word shifted left by four. The third receives twice the input address in both visible argument positions. The second and fourth have no explicit arguments.

Let **input address** denote the numeric third argument, and **incoming halfword** denote the low 16 bits of the incoming 16-bit state shifted left by five.

The ordered 16-bit stores are:

| Phase | Store sequence |
|---|---|
| Initial pair | Fourth argument at twice the input address; incoming halfword at the input address. |
| First scaled pair | Fourth argument at 128 times the input address; incoming halfword at 64 times the input address. |
| Three further pairs | Fourth argument at 128 times the input address; low halfword of 128 times the input address at 64 times the input address. |
| Four clearing pairs | Zero at 128 times the input address; the same address-derived halfword at 64 times the input address. |

Six halfword zero stores follow. Their destinations, in order, are 64 times the address seed, 32 times the address seed, then 1,048,576 and 524,288 times the captured seed, alternating twice.

The representation captures the seed and also references the shared seed during the initial destination formation. The exact number of underlying machine loads is not established.

### Reset clears and dependency-derived halfwords

The five reset-clear events retain these boundaries:

| Event | Placement |
|---|---|
| 1 | After the six seed-derived stores; followed by four calls. Their explicit operands are four zeros, no operands, two zeros, and no operands. |
| 2 | After those four calls; followed by eight calls forwarding results, shifted results, and zeros. |
| 3 | After those eight calls; before the extended two-word-result and halfword-update sequence. |
| 4 | After that sequence’s final scaled clearing stores; before fourteen calls whose explicit operands reduce to zero. |
| 5 | After twelve separate halfword zero stores at address zero; before dependency-pointer clearing. |

The reset-clear access width is not independently established.

After clear 3, separate upper result words shifted left by 16 establish six successive halfword-update bases. These are distinct captures, not interchangeable dependency results.

For the first base, four halfword stores precede the next call group:

- Zero at twice the base.
- Zero at the base plus its masked low 24 bits shifted right by 14.
- The low halfword of the base shifted left by two at twice the base.
- The low halfword of the base shifted left by eight at the base.

The second base receives the corresponding four-store pattern, using the first phase’s retained halfword at its offset destination. Under the represented 32-bit model, these base-derived halfwords are zero because each base has 16 zero low bits.

Each remaining base phase has two stores before a displacement-producing pair of calls and two afterward. Before the calls, zero is stored at twice the base, then the retained halfword at the base plus its masked-low-24-bit offset shifted right by 14. Afterward, halfwords are stored at the returned displacement plus 256 times the base, and at 256 times the base.

For the first displacement-bearing phase, the displaced value is the low halfword of the base’s masked low 30 bits shifted right by 20 and then left by 15. It can be zero or 32,768. The next three displaced values are explicitly zero. The non-displaced halfwords narrow to zero.

After the sixth phase, its masked low 24 bits shifted right by eight form a reduced address. The displacement’s low halfword is stored at twice that reduced address, then zero at the reduced address. Two additional pairs store that displacement halfword at twice the sixth base and zero at the sixth base.

The sixth base shifted right by 16 supplies four zero-store destinations alternating between multiplication by 8,388,608 and 4,194,304. Reset clear 4 follows.

After the fourteen zero-operand calls, twelve halfword zero stores target address zero. Reset clear 5 follows. Four calls then yield a pointer receiving zero at twice its numeric address and at its address. Four subsequent two-call groups expose auxiliary pointer outputs: each of the first three receives that zero-store pair twice; the fourth receives it once.

### Initial retained state and selected-byte progression

The retained-state word is first cleared after the auxiliary-pointer stores. Its assigned expression reduces to zero. Five calls follow, then a 32-bit zero store at four times the last result plus 20.

Another five calls precede the first selected-byte write. A byte read at address 1 supplies an unsigned selector. The destination is that selector plus 17; the stored value is the low byte of the last result shifted left by two.

A long finite progression alternates call groups with selected-byte data writes and clears:

- A byte-loaded selector is zero-extended, selecting a destination from address 17 through 272.
- Data comes from shifted dependency results or captured word reads.
- Clears obtain selectors after intervening calls and can therefore target different destinations.
- Selector-source addresses derive from captured results, earlier selectors, and advancing components, with scale factors including 2, 4, 1,024, and 2,048.

For the recurring relationship using a retained address component, the addresses are exactly:

| Access | Address |
|---|---|
| 32-bit data read | **component + 4** |
| Selector-byte read | **1,024 × (component + 8) + 1** |
| Selected byte store | **unsigned selector + 17** |

The stored byte is the word’s low byte. The addition of eight occurs **inside** the multiplication by 1,024. The selector address is not 1,024 × component + 8 + 1; that alternative is 8,184 bytes lower when evaluated without overflow.

Later components derive from doubled or quadrupled selectors, upper result words, or shifted captured words. These relationships do not establish a record layout or allocation boundary.

The first shared-selector read occurs after a data write and seven intervening calls. Its destination plus 17 is cleared. Five calls precede the next data write. Further calls consume that captured selector shifted left by two, before a fresh selector byte at twice its value plus one supplies another selected clear.

Where two reads appear in a single write expression, both precede the write, but their relative machine-instruction order is not established unless one is separately captured.

### Word propagation and paired byte fields

The progression later stores the latest captured byte selector as a 32-bit value at four times itself plus 20. Five calls precede another word store of that selector at four times a dependency result plus 20.

Further groups establish a result whose fourfold value is stored at sixteen times the result plus 20. A fresh word read at the fourfold value plus 20 supplies a shifted call argument. Later stores propagate the captured fourfold value to other result-derived destinations.

A separate word read uses the result’s masked low 30 bits shifted right by 20, plus 20. Its captured value supplies a selected low-byte write and, after intervening calls, a selected byte from its unsigned right shift by 22. The selector is reread for the latter write.

A dependency-derived pointer is dereferenced. The read word multiplied by 1,024 supplies a stored word and a further read address at offset 20. Another word read, addressed by that captured word shifted right by 22 plus 20, supplies a byte-field base. After intervening calls, offsets 17 and then 1 receive the low byte of the captured scaled value.

A separate result multiplied by 128 establishes another base whose offsets 17 and 1 receive a previously captured byte, in that order.

The first retained-state read occurs after a word store addressed using an upper dependency-result word. It is captured before seven calls, then shifted left by five for a word store at four times a later result plus 20. It cannot be replaced by the earlier explicit zero.

Further propagation includes word destinations with scale factors 16, 512, and 4,096. No uniform object layout is established.

### Fixed-word reads and later record-like accesses

A dependency-derived base supplies a word read shifted left by ten. Its byte at offset 17 is then written with 8.

Three separate 32-bit reads access the fixed word:

| Read | Timing and use |
|---|---|
| 1 | After the byte write of 8; supplies the next call’s second argument. |
| 2 | After that five-call group and a byte write of 5 at the same offset; supplies another call’s second argument. |
| 3 | Much later; supplies a result-derived word store. |

No read may substitute for another.

Later, a computed region supplies words at offsets 0 and 4. The first determines a selector location scaled by 1,024; the second supplies the selected low byte. A call receives the region address plus 12 in three positions and 100,663,296 in the fourth.

After calls and a selected clear, four times a fresh result establishes a base. Its byte at offset 28 receives that same base’s low byte. A selector at 8,388,608 times the unscaled result plus one is read for a clear and reread after five calls for another clear.

The offset-28 base multiplied by 2,048 establishes another region. Its words at offsets 0 and 4 supply a selector-source component and captured data. The data supplies a low-byte write and, after calls, a write from its unsigned right shift by 22. Intervening calls consume the region address plus 12, shifted data, and separately forwarded lower and upper result words.

Five more calls precede the second explicit retained-state clear.

### Final retained-state and fixed-word dataflow

After the second clear, five calls precede a zero word store at a result-derived destination with offset 20. The second retained-state read then captures a fresh word before another five calls.

The second shared-selector read selects a write of that captured word’s low byte. Nine calls follow. The third shared-selector read then selects a write of the same captured word shifted right by 22 and narrowed.

Five calls precede a 32-bit read at **64 times the captured third selector**. That read word is stored at four times itself plus 20.

The third retained-state read occurs after that store and before five more calls. Its value multiplied by 33,554,432 establishes a captured destination base. After those calls, the selector-derived word is stored at that base plus 20.

Further calls produce a result whose low shifted byte is written through a selector at the selector-derived word plus one. Nine calls precede a fresh selector read there and a write of the result’s masked low 30 bits shifted right by 20, narrowed to a byte.

After five more calls, a fresh result determines a destination at eight times itself plus 20. Fixed-word read 3 supplies the stored word.

That result also supplies a retained offset: its masked low 30 bits shifted right by 20. After five calls, a separate word read at **retained offset + 68** supplies another word store at four times a new result plus 20. This computed read remains a separate event even if its address happens to equal 68.

### Terminal preparation and loop

Later selected writes use the retained offset and then zero, with selector rereads separated by calls.

An unsigned result shifted right by 18 is written to the shifted-result location before two calls. Its range is 0–16,383; shifting it right by another 19 supplies zero. Separate selector reads at address 1 supply clears around intervening call groups.

Another result shifted right by 18 feeds calls. An auxiliary output determines a word-store destination receiving a previously captured byte selector. Further groups perform zero and scaled-result word stores.

Immediately before the loop, a fresh byte read at address 1 selects a write of the low byte of a result shifted left by two. That shifted word is retained separately.

Each iteration has ten calls, in two groups of five. The first call consumes the current shifted argument word and the previously captured selector shifted left by 18. Between groups, a fresh selector byte at address 1 selects a write of the retained word shifted right by 22 and narrowed.

The second group’s first call consumes the preceding group’s last result shifted left by two. Its own last result, shifted left by two, becomes the next iteration’s argument word. The retained data word is explicitly cleared.

Consequently, the first loop-body write may be nonzero; all subsequent loop-body writes are locally supplied with zero. Unknown callees may still change selectors and memory. No exit, delay guarantee, cancellation check, or completion event is represented.

## Side effects

Direct effects include ordered halfword, word, and byte writes; shared-state clears and rereads; three fixed-word reads; computed-address reads; and unbounded indirect calls if execution continues.

Earlier effects are not visibly undone after a later failure. Aliasing may make writes affect subsequent reads, including selectors and shared state.

Thread safety, reentrancy, interrupt safety, barriers, and atomicity are **documented_only**. Source ordering does not establish an atomic transaction.

## Dependencies

F-df498eb0c60e is the only supplied opaque function identity. Indirect dependency identities are unresolved; no additional identities or equivalences are asserted.

Visible call interfaces contain zero to four explicit word arguments, ignored results, word results, represented two-word results, and auxiliary machine-state outputs. These observations do not establish actual signatures, failure conventions, preservation rules, or ownership.

Unknown dependencies must not be assumed to preserve shared locations, selector bytes, pointed-to records, or other accessible memory.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume valid reached accesses, completing calls, and arithmetic consistent with the stated width model.

1. **Opening order:** The first explicit stores write the fourth argument at twice the input address, then the incoming shifted halfword at the input address.

2. **Seed alternation:** With a stable seed of 1, the final four seed stores target 1,048,576; 524,288; 1,048,576; 524,288, in that order.

3. **Aliased stores:** Coincident opening destinations do not eliminate any repeated halfword store.

4. **Unsigned selector:** A byte selector of 255 selects address 272.

5. **Parenthesized selector address:** For retained component 4, the recurring word read is at address 8 and the selector-byte read is at **1,024 × (4 + 8) + 1 = 12,289**. If the word’s low byte is 171 and that selector is 9, the selected write places byte 171 at address 26. Reading the selector at address 4,105 does not satisfy this relationship.

6. **Exceptional halfword:** A relevant base of 1,048,576 supplies 32,768 for the exceptional displaced halfword store.

7. **Fresh retained state:** Changes made by calls after a retained-state clear remain observable at subsequent fresh reads.

8. **Selector-scaled word:** If the third shared-selector capture is 3 and address 192 contains word 7, that word is stored at address 48. A fresh retained-state value of 2 establishes the later destination 67,108,884 for another store of 7.

9. **Independent fixed reads:** Values 11, 22, and 33 at the three fixed-read times supply the two call arguments and later word store respectively. A subsequent computed read with retained offset 4 accesses address 72 independently.

10. **Offset-28 relationship:** A captured result of 65 establishes base 260; address 288 receives byte 4.

11. **Loop transition:** A retained word of hexadecimal 04000000 supplies byte 16 at the first loop-body write. Later locally supplied loop-body bytes are zero. Continued successful execution never normally returns.

## Uncertainties

The following remain **documented_only**:

- Actual ABI, function boundary, implicit entry-state origins, and auxiliary-output conventions.
- Effects and reachability of omitted regions.
- Dependency identities, signatures, preservation, failures, and memory ownership.
- Physical widths of incompletely typed shared symbols, including the reset-clear location and shared selector.
- Shared-symbol overlap and aliasing with computed addresses.
- Exact signed-shift, overflow, address-wrap, endianness, and alignment semantics.
- Whether accesses target ordinary memory, externally observable registers, aliases, or invalid addresses.
- Relative machine ordering of independent reads within one expression.
- Machine-load multiplicity of repeated seed references.
- Application intent and intended termination policy.

These unknowns do not justify removing visible accesses, reusing earlier shared-state captures for fresh reads, or moving the selector formula’s addition outside its multiplication.

## Evidence

The sole evidence is the supplied static representation. It establishes explicit access widths, call boundaries, arithmetic relationships, shared-state capture points, repeated stores, and an unconditional terminal loop.

The recurring selector relationship forms the component-plus-eight quantity before scaling it by 1,024, then adds one. The associated word address remains component plus four.

Representation warnings identify omitted regions and overlapping shared symbols. Unresolved incoming state and auxiliary outputs limit interface reconstruction.

No execution trace, dependency implementation, runtime test, or reproduced failure is available. Acceptance examples are conditional deductions, not observed outcomes.
