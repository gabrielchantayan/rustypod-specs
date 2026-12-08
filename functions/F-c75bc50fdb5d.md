<!-- Trusted provenance: F-c75bc50fdb5d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c75bc50fdb5d

## Purpose

F-c75bc50fdb5d performs a finite prefix of dependency calls and memory accesses, then repeats indefinitely. The represented path has no normal return.

Its application-level purpose is not established. Scaled addresses, reciprocal stores, and selector updates do not establish allocation, initialization, decoding, cleanup, or device-control semantics.

This contract distinguishes **established static evidence**, **inferred intent**, and **documented_only** unknowns. Behavior is conditional on the represented path being executable, dependencies returning, and accesses succeeding. Recovery warnings limit correspondence to actual execution.

## Interface

### Explicit inputs

| Input | Representation | Established use |
|---|---|---|
| First input | Unsigned 32-bit quantity | Passed unchanged to the opening dependency; logically shifted right by four to derive selector-source addressing. |
| Second input | Signed 32-bit quantity | Shifted left by 20, passed onward, and subsequently shifted left by another 20. |

Neither input has an established pointer, size, handle, or flags interpretation.

### Output and execution context

No return value or normal return is represented. A dependency may not return; a memory access may fault. There is no explicit error result, recovery branch, or rollback.

Additional contextual inputs include incoming return-link state, auxiliary register outputs, two 32-bit stack quantities without visible local initialization, and memory at low and dependency-selected addresses. Another 32-bit stack slot is assigned locally and later exposed by address. These are not established additional public parameters.

Progress requires callable targets, compatible calling conventions, and accessible memory. Mapping, alignment, and the validity of exposed stack storage are environmental prerequisites, not validated conditions.

## Behavior

### Widths and interpretation

Explicit byte accesses are eight bits; explicit word accesses are 32 bits. Byte stores retain the low eight bits. Selector-byte reads are zero-extended: a destination of selector plus 0x11 lies between 0x11 and 0x110.

Paired results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately. This does not establish a language-level 64-bit return convention.

Unsigned right shifts are logical. Unsigned 32-bit arithmetic discards overflow above bit 31. Signed overflowing multiplication and signed left shifts do not establish portable arithmetic semantics. Examples involving those operations assume **32-bit truncating bit-vector behavior**; using wrapped values as addresses additionally requires compatible target-address semantics.

The supplied declarations do not establish access widths for the direct low-address locations 0x2A, 0x3C, and 0x74. Explicit pointer-based word accesses at offset 0x74 are distinct and have established 32-bit width.

### Opening selection and captured transfers

Five dependency calls precede the first explicit memory write. The opening call receives the unchanged first input; its target derives from incoming return-link state.

The first input, logically shifted right by four and increased by one, selects a byte read. That byte selects a zero-byte store at selector plus 0x11. After intervening calls, the second input is shifted left by 20, location 0x2A is cleared, and the input-derived selector is freshly read for another selected zero-byte store.

The shifted second input is passed to a dependency. A later call receives that already-shifted value shifted left by another 20. Under 32-bit truncation, the successive shifts produce zero for every original bit pattern. Portable signed-shift behavior remains unresolved.

A byte captured from address 0x01 becomes a retained base. Its offset 0x11 is cleared. After calls, a word read at retained base plus 0x74 supplies its low byte to retained base plus one.

A later result multiplied by four supplies another retained base. Two word-to-byte transfers use its offsets 0x74 and one, with calls between them. Each transfer reads the word afresh.

Separately, the low byte of the direct low-address value at 0x74 is stored at address 0x01. That source access width is unresolved. Subsequent represented reads of address 0x01 remain fresh; dependency calls establish no preservation guarantee.

An earlier paired result’s low word supplies arguments including its logical right shift by four. A later explicitly zeroed retained quantity supplies zero arguments and stores; it does not constrain dependency results.

### Scaled fields and selector links

The middle prefix includes word stores at sixteen-times-result and four-times-result addresses, each with offset 0x14. Contents include zero, retained scaled quantities, and retained extractions. Calls separate many initial and replacement stores; intermediate writes remain observable.

One byte-link sequence uses two results: one multiplied by four selects an offset-0x11 destination receiving the low byte of the other multiplied by eight. The eight-times base’s offset 0x0D receives an earlier saved low byte. After calls, a masked extraction of the first result selects another offset-0x11 destination receiving the retained eight-times low byte; the offset-0x0D byte is then replaced by a retained extraction.

A selector location derived from an explicitly retained zero is address 0x01. A retained result supplies bases scaled by sixteen, thirty-two, sixty-four, and one hundred twenty-eight, in that order. For each base:

- Its low byte is written to the selector location before a word store at base plus 0x34.
- The initial word is a dependency result shifted left by two.
- After calls, the selector byte is written again and the word is replaced by a later paired result’s high word.
- That paired result’s low word, shifted left by two, supplies a subsequent call.

A separate sixteen-times destination at offset 0x14 receives a retained four-times value and, after calls, zero.

### Self-address fields and conditional replacement

A result multiplied by four supplies a base whose offset 0x24 receives the base itself. Its offset 0x14 receives an earlier retained result shifted left by five.

The original result, masked with 0x3FFFFFFF and logically shifted right by 20, supplies a distinct extracted base. Later writes place that extracted base at its own offset 0x24 and the same retained shifted quantity at its offset 0x14. These bases are not interchangeable.

A paired result controls replacement of a retained unsigned argument:

- Any nonzero bit among its low 30 bits replaces the retained argument with zero.
- Otherwise, the previous argument remains.

A subsequent call receives the retained argument logically shifted right by five. Higher bits of the paired result do not affect this condition.

Surrounding selector stores write an extracted low byte and then zeros. Selector reads separated by calls are fresh.

### Derived record and stack-dependent selection

A record address retains eleven low bits of an earlier quantity and shifts them left by sixteen. Word reads occur at offsets 0x08, 0x10, and 0x00, in that order.

The offset-0x00 word multiplied by 1024 supplies selector-source addressing. The offset-0x08 capture supplies an initial low-byte store and, after calls, another store using its logical right shift by 22. The offset-0x10 capture is logically shifted right by five for later calculations.

A byte-sized dependency result, shifted left by two and reduced to a byte, is stored at another derived address plus 0x03. Further selected stores use retained extractions and zeros.

The two stack-derived byte stores have different capture timing:

1. The stack quantity used for logical right shift by 27 is captured **before seven intervening dependency calls**.
2. After those calls, address 0x01 is read and retained as the **earlier selector**. The captured stack quantity’s right-shift-by-27 extraction is stored as a byte at earlier selector plus 0x11.
3. Five more dependency calls intervene.
4. The second stack quantity supplies its low byte to a store selected by a **fresh read of address 0x01**, not by the earlier retained selector.

The earlier selector remains retained for later reciprocal-base construction. Changes to address 0x01 during the second call group can redirect the second byte store without changing that reciprocal base.

The separately initialized stack slot is later passed by address twice. No read-only, retention, ownership, or preservation restriction is established for either dependency.

### Retained-selector indexed and reciprocal writes

Two different addressing sources must remain distinct:

- The **reciprocal base** is the earlier selector masked with 0x3FFFFF and multiplied by 32.
- A separate retained quantity, masked with 0x3FFFFF and multiplied by 32, supplies another selector-source address after addition of one.

Because the earlier selector is an unsigned byte, its mask changes nothing. The reciprocal base ranges from zero to 0x1FE0.

The separate selector source is read repeatedly for zero-byte stores. A later read is retained as the **later selector**, immediately selects another zero-byte store at selector plus 0x11, and remains retained across five calls. The last call supplies an indexed destination result.

Two word writes then occur consecutively, without an intervening call:

| Order | Destination | Contents |
|---|---|---|
| First | Four times the indexed destination result, plus reciprocal base | Retained later selector |
| Second | Four times retained later selector, plus 0x14 | Retained reciprocal base |

Neither retained operand is refreshed between these writes. The second destination ranges from 0x14 to 0x410. Overlap does not permit reversing or omitting either write.

After another call group, the same later selector is stored as a word at a dependency-selected four-times base plus 0x14.

### Ordered offset-0x14 captures

Three immediate store/read relationships are established.

**First capture:** Four times a result is stored at sixteen times that result plus 0x14, immediately followed by a word read at four times that result plus 0x14. After calls, the captured word is logically shifted right by 22, then left by two, and stored at another dependency-selected four-times base plus 0x14.

**Extraction capture:** A later result produces the same immediate store/read relationship. After calls, the sixteen-times destination receives the retained four-times value again; the capture is not refreshed. The capture supplies its upper halfword, its upper 24 bits through right shift by eight, and its top byte through right shift by 24. The right-shift-by-eight quantity is not merely a byte. Multiplying it by eight supplies later addressing.

**Overwrite capture:** A distinct result again produces the immediate store/read relationship. After intervening calls, that retained capture logically shifted right by eight overwrites the same four-times location. This is not a fresh read.

Under ordinary coherent memory semantics, exact aliasing makes an immediate capture observe its preceding store. Partial overlap and byte-order consequences remain target-dependent.

### Nested offset-0x24/0x74 accesses and shifted propagation

The retained later selector multiplied by 0x200000 supplies a base. A zero word is stored at base plus 0x24, followed by a word capture at base plus 0x74.

After calls, that captured word becomes another base. Its offset 0x24 receives zero; a fresh word read at its offset 0x74 supplies the next dependency argument. Aliasing may make preceding stores relevant to this fresh read.

A distinct retained dependency result is shifted left by 23 before this nested sequence and supplies the contents of **two later word stores**:

- Following the nested accesses and further calls, a paired result supplies the first destination: four times its **high 32-bit portion**, plus 0x14.
- Five dependency calls follow that first store. The first receives the paired result’s low word; the last supplies another destination result.
- The second store writes the same retained shifted-by-23 contents at four times the new result plus 0x14.

The contents are not recomputed from either destination result or from the separate shifted-by-23 argument used in an intervening call. Both stores remain required even if their destinations coincide.

### Later masked-extraction propagation

Following the paired-result propagation at offset 0x74, a new unsigned result supplies a separate propagation sequence.

Its masked low 30 bits, logically shifted right by five, are stored as a word at **sixteen times the original result plus 0x14**. The destination uses the original result, not the masked extraction.

The extraction remains retained across five dependency calls. The first receives four times the original result; the last supplies another destination result. The retained extraction is then stored at **four times that later result plus 0x14**.

A separate logical right shift by six of the same masked original result supplies subsequent selector-source addressing, with a byte read at that quantity plus one. After calls, fresh selector reads there select byte stores containing a newer result shifted left by two and, later, a masked right-shift-by-20 extraction of that newer result.

Thus the right-shift-by-five word contents and right-shift-by-six selector-source base have a common origin but different uses. Neither is derived from the later destination result.

### Other finite-prefix propagation

Additional established effects include:

- One call to F-de87e5a99b91 with three equal explicit arguments.
- Repeated offset-0x14 propagation of retained four-times quantities from sixteen-times destinations to later four-times destinations.
- A paired result’s low word stored at one derived base plus 0x74 and, after calls, another dependency-selected four-times base plus 0x74. Its high word shifted left by three supplies a call.
- A retained value captured from low address 0x3C and written twice to the same derived word destination, with calls between writes.
- Further selected low-byte, masked-extraction, and zero stores.
- A byte store at a derived base plus 0x1C containing the low byte of a result shifted left by two.

A later auxiliary register output with unresolved production supplies two additional word writes. Its product with 0x1000000 is retained and first stored at the same output multiplied by 0x4000000, plus 0x14. Five calls intervene; the first receives the retained contents, and the last supplies a new result. The same retained contents are then stored at four times that result plus 0x14. Both source multiplications are represented as signed 32-bit operations.

### Terminal repetition

A retained pre-loop result shifted left by two, then multiplied by 1024 and increased by one, supplies the loop’s fixed selector-source address. Iteration results do not replace this address source.

Another pre-loop result, masked with 0x3FFFFFFF and logically shifted right by 25, yields zero through 31. Twice that value supplies a call; a following result becomes the initial carried argument.

The first iteration’s opening target differs from the target retained at each iteration’s end for subsequent iterations.

Each iteration contains ten calls. The opening call receives the carried argument and the current unsigned shift-derived quantity logically shifted right by eight. Four more calls precede a fresh selector read at the fixed source and a zero-byte store at selector plus 0x11. Another call receives an intermediate result shifted left by two; four further calls complete the iteration.

The final result supplies the next carried argument through left shift by two and the next unsigned shift-derived quantity through left shift by 26. These shifts originate from a signed 32-bit result. The first opening right-shift argument is zero; later ones need not be. No exit is represented.

## Side effects

Explicit accesses retain their represented order. Calls between stores prevent treating intermediate mutations as expendable final-state assignments.

Dependencies have no established global-memory, selected-memory, stack-memory, or external-state preservation guarantees. Retained values in this contract describe represented captures, not a general callee-preservation contract.

No allocator, release operation, ownership transfer, or resource-retention policy is identified. Passing stack storage by address does not establish any such policy.

There is no visible rollback, synchronization, memory barrier, fault recovery, or error translation. Interrupted execution may leave partial mutations.

## Dependencies

| Opaque function ID | Established relationship |
|---|---|
| F-de87e5a99b91 | Called once in the finite prefix with three equal explicit arguments. |
| F-c75bc50fdb5d | Subject of this contract; no explicit recursive call is established. |

Other dependency identities are unresolved. Visible arguments and result uses do not establish complete prototypes, hidden inputs, ownership, preservation, error behavior, or termination.

The incoming-state-derived opening target and the distinction between loop-entry and subsequent-iteration targets remain consequential.

## Acceptance examples

These are conditional static deductions, not runtime observations. Address examples assume accessible memory and compatible target arithmetic.

1. **Input selection:** First input 0x20 selects a byte read at 0x03. Selector 0x7F causes a zero-byte store at 0x90. A fresh selector of 0x80 redirects a later store to 0x91.

2. **Word narrowing:** A captured word of 0x123456AB supplies byte 0xAB to its corresponding word-to-byte transfer.

3. **Successive shifts:** Under 32-bit truncation, second input 1 becomes 0x00100000 and then zero after the additional left shift by 20.

4. **Conditional boundary:** Paired result 0x0000000040000000 does not trigger replacement; result 1 does. Only the low 30 bits control replacement.

5. **Stack timing:** A first stack capture of 0xA8000000 supplies byte 0x15. If address 0x01 is 3 after the first call group, that byte is stored at 0x14. If subsequent calls change the selector to 7 and the second stack quantity’s low byte is 0xAB, the second store writes 0xAB at 0x18. The reciprocal base nevertheless remains 0x60.

6. **Indexed writes:** With reciprocal base 0x60, later selector 5, and indexed result 7, word 5 is stored at 0x7C, immediately followed by word 0x60 at 0x28. Intervening selector-source changes do not refresh retained operands.

7. **Capture aliasing:** If an immediate sixteen-times-store/four-times-read result is zero, both addresses are 0x14. Under coherent memory semantics, the capture observes the just-written zero.

8. **Retained captures:** First capture 0x00400000 supplies later shifted contents 4. Overwrite capture 0x12345678 supplies 0x00123456 even if calls changed its source memory.

9. **Nested freshness:** Nested capture 0x2000 selects the later zero-word store at 0x2024. A fresh word read at 0x2074 supplies the next argument.

10. **Shifted-by-23 propagation:** Under truncating arithmetic, retained result 3 supplies contents 0x01800000. Paired high word 5 selects the first destination 0x28; later result 7 selects destination 0x30 for the same contents after the intervening calls.

11. **Masked propagation:** Original unsigned result 0x40000080 supplies masked extractions 4 and 2 through right shifts by five and six. The first word store writes 4 at 0x814 under 32-bit unsigned arithmetic. Later result 7 selects a second store of 4 at 0x30. Subsequent selector reads use address 0x03, not an address derived from 7.

12. **Auxiliary propagation:** Auxiliary output 3 supplies contents 0x03000000 at destination 0x0C000014. Later result 8 selects a second store of those retained contents at 0x34.

13. **Loop transition:** Under truncation, final iteration result 1 produces next carried argument 4 and next opening shifted argument 0x00040000. Changing the fixed-source byte from 0x10 to 0x20 redirects successive zero stores from 0x21 to 0x31. Subsequent iterations use the backedge-retained opening target.

## Uncertainties

- **documented_only — Recovery fidelity:** Invalid-instruction and removed-control-flow warnings limit executable correspondence.
- **documented_only — Arithmetic and addresses:** Signed overflow, signed left shifts, address conversion, and target-address wraparound need target confirmation.
- **documented_only — Memory:** Mapping, alignment, endianness, overlapping symbols, and partial-overlap effects remain unresolved.
- **documented_only — Low-address widths:** Direct accesses at 0x2A, 0x3C, and 0x74 lack established widths.
- **documented_only — Auxiliary and stack origins:** Auxiliary-output production and the origins of the two externally supplied stack quantities are incomplete.
- **documented_only — Dependencies:** Complete interfaces, preservation, retention, ownership, errors, and nontermination remain unknown.
- **documented_only — Execution environment:** Exceptional termination, concurrency, thread safety, and reentrancy are not established.
- **Inferred intent only:** Reciprocal and scaled stores may resemble linked-state construction; that interpretation is not required behavior.

## Evidence

The supplied static representation establishes explicit access widths, capture timing, fresh versus retained selectors, ordered stores and reads, result-half selection, stack-address exposure, and loop state transitions.

In particular, it establishes the two retained shifted-by-23 word stores after the nested accesses, the later masked right-shift-by-five propagation with separate right-shift-by-six selector addressing, and the earlier selector’s retention across the second stack-derived store for reciprocal-base construction.

The prior draft and feedback are not independent behavioral authority. No runtime execution or runtime tests have been performed. Acceptance examples are conditional deductions from the supplied static evidence.
