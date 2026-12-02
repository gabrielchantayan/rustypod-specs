<!-- Trusted provenance: F-9af16ddbd8b2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9af16ddbd8b2

## Purpose

F-9af16ddbd8b2 has an established contract at the level of dependency interactions and storage effects, not application semantics. It distributes entry-supplied and derived byte values, forwards dependency-provided information, observes two halfwords, assigns external state, and writes one word.

The evidence does not establish that these effects initialize, reset, clear, allocate, or release anything. Names and repetition are insufficient to establish such intent.

This document separates three kinds of claims:

- **Established static evidence:** access widths, information sources, explicit argument relationships, and ordering represented by the supplied body.
- **Conditional deductions:** numerical or storage consequences that require an expressly stated execution model.
- **documented_only:** behavior that cannot be resolved from the supplied evidence.

No runtime execution or tests have been performed. The contract does not establish that an entire invocation can execute successfully.

## Interface

### Entry information

The represented interface has no declared explicit parameters. Its behavior nevertheless depends on implicit entry information:

| Information | Represented width | Use |
|---|---:|---|
| Control linkage | 32 bits | Determines the opening indirect target |
| Entry number | Signed 32 bits | Contributes to destinations, arguments, and a three-bit payload |
| Entry byte | 8 bits | Supplies six byte writes |

How a caller supplies this information is **documented_only**. An ordinary invocation with no arguments is not independently established as sufficient.

Dependencies supply additional information through primary results and separately represented secondary channels. These include signed and unsigned 32-bit numbers, uninterpreted 32-bit values, address-like information, and one 64-bit result. A primary result and secondary information are not interchangeable.

Some address-like information undergoes signed 32-bit numerical conversion before contributing to an access. This establishes an intermediate numerical width, not native pointer width, valid pointer provenance, or accessible storage.

### Outputs and completion

No explicit return value, status result, success indicator, or ownership token is established.

Dependency interactions continue after the last byte write. The endpoint reaches F-D03 with an explicit zero and a fixed endpoint-location token. That operation is marked nonreturning in the supplied representation. A subsequent invocation of F-D04 through a target attributed to its result is also depicted, but its executability is **documented_only**.

Consequently, neither the last storage effect nor arrival at F-D03 constitutes an established successful return.

### Preconditions

Each reached access requires storage covering the complete access width, with suitable lifetime, mapping, permissions, and alignment where required. Each reached indirect interaction requires a usable target and a compatible invocation convention.

Integer-derived destinations additionally require an applicable integer-to-address interpretation. A numerical destination alone does not establish that the access is permitted.

No local validation of these conditions is represented. Destinations are not established to occupy one allocation, form a contiguous buffer, or share an owner.

## Behavior

### Effect inventory and ordering

Conditional on reaching every represented direct effect, the body contains:

- 42 writes of eight bits;
- two reads of sixteen bits;
- one write of thirty-two bits;
- one external-state assignment whose destination width is unavailable.

These counts describe events, not distinct locations. They exclude effects inside dependencies.

The byte writes have the following family order:

| Family | Events | Required information |
|---|---:|---|
| Entry copies | 6 | Entry byte |
| Address echo | 1 | Character-sized conversion of the numerical destination |
| Pattern distribution | 13 | One retained pattern byte |
| Independent field | 1 | Separately extracted information from the pattern-producing result |
| Payload distribution | 21 | One retained three-bit payload |

Occurrence numbers below distinguish events within a family. They do not imply array indexing, adjacency, or increasing addresses.

The additional direct effects fit into this order as follows:

- The first halfword read follows pattern occurrence 7.
- The external assignment occurs after that observation and its consumer, but before pattern occurrence 8.
- The second halfword read follows payload occurrence 15.
- The word write follows payload occurrence 17.

Dependencies intervene throughout the body, including before the first access and after the final byte write. The write families are not bulk operations: a dependency may observe or alter storage between their members.

No input-dependent local branch or loop is represented. Progression is nevertheless conditional on returning dependencies, usable accesses, and an execution model that resolves the arithmetic.

### Stored-value invariants

**Entry copies.** Each of the six writes takes its information from the same entry byte. The numerical destination is not the copied value.

**Address echo.** This write takes its information from its own numerical destination instead. Under low-eight-bit narrowing, it stores the destination modulo 256. Character-conversion behavior outside that model remains unresolved.

**Pattern distribution.** One unsigned 32-bit dependency result supplies the pattern. Its original bits 0–4 occupy byte positions 3–7; byte positions 0–2 are zero. The pattern therefore ranges over multiples of eight from 0 through 248.

Every pattern occurrence uses this retained byte. The external-state assignment uses the same source byte.

**Independent field.** The pattern-producing result also supplies an independent ten-bit field consisting of original bits 19–28. Its byte write uses character-sized narrowing. Under low-eight-bit narrowing, original bits 19–26 survive and bits 27–28 are discarded. Substituting the pattern byte would violate the information-source requirement.

**Payload distribution.** The entry number contributes a product scaled by 32,768 and retained as signed 32-bit information. The product’s unsigned interpretation supplies its most significant byte; the highest three bits of that byte determine the payload. Thus the payload represents product bits 29–31 and lies between 0 and 7.

The upper-byte extraction occurs after the dependency immediately following pattern occurrence 6. It is numerical extraction, not a storage read.

All reached payload writes use the same three-bit value. At payload occurrence 15, the retained upper-byte information is replaced by the reduced payload. Occurrences 16–21 use that reduced value without reducing it again. They are not required to become zero.

### Destination and consumer relationships

The following scales describe numerical relationships, not valid storage. Unless otherwise specified, each producer is a separate signed 32-bit primary result from F-D02. Equality between different producers is not established.

These scales are mathematical summaries only. They do not authorize combining arithmetic operations or treating signed arithmetic as wrapping.

#### Entry copies and address echo

Each destination is eight times its own producer.

After an entry copy, the associated consumer receives two equal explicit arguments, each corresponding numerically to 16,384 times that producer.

The address-echo consumer receives those two equal arguments followed by the numerical byte destination as its third argument.

In each case, the byte write precedes formation of the later consumer arguments. A representable destination does not establish representability of the larger argument values.

#### Pattern distribution and independent field

| Pattern occurrence | Numerical destination |
|---|---|
| 1 | Sixteen times the unsigned pattern-producing result, modulo \(2^{32}\) |
| 2 | 65,536 times the entry number |
| 3–5 and 7 | 8,192 times a separate producer |
| 6 | 4,096 times the retained entry-number product |
| 8–13 | Eight times a separate producer |

The entry-number product is formed before occurrence 2.

The consumer after occurrence 1 receives two equal arguments corresponding to the unsigned pattern-producing result scaled by 32,768, modulo \(2^{32}\).

After occurrences 2–6 and 8–12, the associated consumer receives two equal arguments mathematically corresponding to 2,048 times the byte destination. Occurrence 7 instead leads to the first halfword observation and its consumer.

After occurrence 13, the two explicit arguments are each four times its producer. The independent-field write likewise uses a fresh producer: its destination is eight times that producer, and its associated consumer receives four times that producer twice.

#### Payload distribution

Eighteen payload destinations are eight times separate primary producers. Three destinations use different information:

| Payload occurrence | Numerical destination | Associated equal arguments |
|---|---|---|
| 2 | Twice a transformed signed primary result | Each is 4,096 times the transformed result |
| 4 | Address-like secondary information converted to signed 32-bit numerical information, then scaled by 256 | Each is 524,288 times that conversion |
| 11 | A retained signed secondary number scaled by 2,048 | Each is 4,194,304 times that number |

The transformation used for occurrence 2 includes a signed 32-bit left shift by two and a subsequent right shift whose count is 32. That count equals the operand width. Its result and the possibility of subsequent progression are **documented_only** without an applicable execution model. Neither a zero result nor masked-count behavior is established.

For thirteen of the ordinary destinations, the associated next interaction receives two copies of the producer scaled by 16,384. The five ordinary exceptions are:

- occurrences 9, 16, and 20: the next invocation has no explicit arguments;
- occurrence 15: the next consumer uses the second halfword observation;
- occurrence 17: the byte write precedes the word-write boundary.

An invocation without explicit arguments may still consume implicit information and have side effects.

### Halfword observations and storage layout

Both observations read sixteen bits. Their signed interpretation, argument extension, and byte order are unavailable.

For the **first observation**, pattern occurrence 7 and the read share a numerical producer. No dependency intervenes between that byte write and the read. The byte destination is 8,192 times the producer. The halfword begins 56 bytes beyond a base equal to 4,096 times that producer.

Its consumer receives the base first and the observed halfword information second. The first argument is not the displaced read address.

Under flat numerical addressing modulo \(2^{32}\), this preceding byte destination cannot equal either byte of the halfword: their residues modulo 4,096 differ. This conditional result does not exclude aliasing through a different storage mapping.

For the **second observation**, no dependency intervenes after payload occurrence 15. The halfword begins 32 bytes beyond a base equal to 128 times the signed numerical conversion of address-like secondary information. Its consumer receives only the observed halfword information explicitly.

The preceding byte destination has different provenance, so non-overlap is not established. If ordinary sequential storage makes the write overlap the halfword, the read must account for the earlier byte write.

The displacements 56 and 32 are byte offsets. They establish neither a common structure nor a relationship between the two bases.

### External state

The external assignment takes the retained pattern byte as its source. Dependencies separate it from both neighboring pattern writes.

The immediately following dependency receives two explicit zeros, independently of the assigned byte value.

The destination declaration and assignment conversion are unavailable. An eight-bit source does not establish an eight-bit external access. Later dependencies may modify this state; the assignment therefore does not determine its final value.

### Retained and forwarded information

A signed secondary number captured between payload occurrences 4 and 5 supplies occurrence 11’s destination and paired arguments. The same retained number is the second explicit argument of four interactions before occurrences 12, 13, 14, and 15. Each corresponding first argument is four times a fresh primary result.

Seven other interactions receive separately represented 32-bit secondary information as their sole explicit argument. These occur between payload occurrences 4–5, 5–6, 6–7, 7–8, 10–11, 18–19, and 19–20. Equality among these values, or with adjacent primary results, is not established.

Between payload occurrences 2 and 3, one dependency supplies 64-bit information. Its consumer receives the lower-significance 32-bit portion first and the upper-significance portion second, each converted to signed 32-bit numerical information. This is significance order, not memory byte order. Out-of-range conversion remains model-dependent.

Other interactions forward uninterpreted primary results or consume signed primary information scaled by two or four. These uses do not establish handle, resource, status, or ownership semantics.

### Word-write boundary

At payload occurrence 17, one signed primary result supplies both an eightfold byte destination and a fourfold word value. Word-value formation precedes the byte write.

A thirty-two-bit write through address-like secondary information follows the byte write without an intervening dependency. The next consumer receives the retained word value in all three explicit argument positions.

Overlap is unchecked. If the word destination overlaps the byte destination, the word write can replace that byte effect. The resulting bytes depend on storage mapping and byte order.

Four payload writes remain after this boundary. Between occurrences 18 and 19, an interaction receives four times a fresh primary result first and the retained word value second. A change to the word’s storage destination does not itself change that retained numerical argument.

A separate interaction between occurrences 17 and 18 receives two copies of an uninterpreted primary result. That result is not established to equal the retained word value.

### Arithmetic constraints

Explicitly unsigned 32-bit scaling has modulo-\(2^{32}\) behavior. No universal wrapping rule is established for signed calculations, displacement addition, address conversion, or character conversion.

Material unresolved cases include:

- signed multiplication overflow;
- negative operands or unrepresentable results in signed left shifts;
- the width-equal right shift;
- out-of-range signed conversions;
- integer-derived addresses without an applicable mapping.

The entry-number multiplication by 32,768 is representable in signed 32-bit storage for entry numbers from −65,536 through 65,535 inclusive. This interval is not a complete valid-input range. Other calculations impose additional constraints, and it does not resolve the width-equal shift.

## Side effects

Dependencies may affect accessible memory, external state, and implicit execution state. Their effects are not bounded by the direct-access inventory.

No available contract establishes that they preserve globals or address-like secondary information. The retained-value relationships above describe static information provenance; they do not independently establish physical preservation under an unknown invocation convention. Repeated representation of address-like information also does not prove an unchanged address across intervening calls.

No direct allocation, release, ownership transfer, lifetime extension, or cleanup obligation is established. Passing address-like information does not establish that a callee retains, owns, or releases storage.

The body supplies no local bounds checks, null checks, status-based recovery, retries, rollback, or compensation. A nonreturning dependency can prevent later effects without undoing earlier ones. Unresolved arithmetic prevents an unconditional guarantee even of an ordinary execution prefix.

The access widths do not establish atomicity, volatility, synchronization, physical transaction counts, reentrancy, or concurrency safety.

## Dependencies

The IDs below identify interaction roles, not verified implementation identities.

| ID | Established role |
|---|---|
| F-D01 | Opening indirect interaction selected from implicit control linkage using displacement 4,094; no explicit arguments |
| F-D02 | Site-selected indirect interactions using displacement 4,094, with differing explicit arguments and result interpretations |
| F-D03 | Endpoint operation marked nonreturning, receiving zero and a fixed endpoint-location token |
| F-D04 | Depicted no-explicit-argument invocation through a target attributed to F-D03’s result |

F-D01 supplies signed primary information whose fourfold transformation is passed to the following F-D02 interaction.

F-D02 groups distinct interaction sites. It does not imply one target, a shared signature, uniform effects, or common preservation rules. Target-selection displacement does not by itself establish a data-memory read.

Complete signatures, secondary-channel associations, errors, ownership effects, preservation, and termination are **documented_only**. Repeated arguments or unused results do not make an interaction removable. Intervening calls cannot be treated as inert merely because their effects are unavailable.

## Acceptance examples

These examples are conditional static deductions, not executed tests. Each assumes reachability, usable targets and storage, returning preceding dependencies where needed, and the stated arithmetic or storage model. None proves a valid complete invocation.

### Information-source distinctions

- With entry byte 0xA5 and entry-copy producer 3, destination 24 receives 0xA5. The associated arguments are 49,152 each. Writing the numerical destination instead would violate the contract.
- With address-echo producer 35, destination 280 receives bit pattern 0x18 under low-eight-bit narrowing. Its consumer receives 573,440, 573,440, and 280, in that order.
- A pattern-producing result of 3 yields pattern byte 24, first pattern destination 48, and associated arguments of 98,304 each. The external assignment also uses 24, while its following consumer receives two zeros.
- A pattern-producing result of 0x1FF80000 supplies independent ten-bit field 1,023. Under low-eight-bit narrowing, its separate byte write stores 0xFF.
- As an isolated payload derivation, entry number 16,384 yields product 536,870,912 and payload 1. Every reached payload write uses 1, including occurrences 16–21. This does not validate intervening signed calculations.

### Layout and effect order

- With first-observation producer 1, the preceding pattern destination is 8,192, the halfword base is 4,096, and the read begins at 4,152. The consumer receives 4,096 as its first argument, not 4,152.
- The 64-bit value 0x1122334455667788 supplies portions 0x55667788 and 0x11223344 in that order, independently of memory byte order.
- If the second halfword overlaps the immediately preceding payload byte under ordinary sequential storage, requiring the observation to ignore that write is incompatible with the contract.
- With occurrence-17 producer 3 and word destination 24, the payload byte write at 24 precedes a word write of 12 there. The next consumer receives 12 three times. Immediately after the word write, ordinary little-endian storage places 0x0C at address 24; ordinary big-endian storage places 0x00 there. Subsequent dependencies may change those contents.

### Unresolved acceptance boundaries

- A zero producer does not resolve a right shift whose count equals its operand width. It does not independently justify requiring a zero transformed destination.
- Completion of the last byte write is not an established success condition.
- Arrival at F-D03 does not establish execution of F-D04 or ordinary return.

## Uncertainties

The following remain **documented_only**:

- Correspondence between the supplied representation and executable behavior.
- Application purpose, implicit-input delivery, and invocation convention.
- Dependency identities, complete signatures, secondary channels, preservation, errors, effects, ownership, and termination.
- The width-equal shift and applicable signed-arithmetic, narrowing, and address-conversion models.
- Storage extent, lifetime, permissions, alignment, mapping, and aliasing.
- Halfword interpretation and argument extension; halfword and word byte order.
- External-state declaration, access width, location, assignment conversion, and meaning.
- Preservation, refresh, and validity of address-like secondary information across interactions.
- Concurrency behavior, reentrancy, final storage contents, and exceptional endpoint continuation.

These unknowns are not replaced with assumptions about conventional calling behavior, successful completion, global preservation, or memory ownership.

## Evidence

**Established static evidence:** the supplied body supports the direct-effect inventory, information-source distinctions, access widths, byte displacements, explicit argument relationships, and relative ordering described above.

**Conditional deductions:** bit-pattern examples, low-eight-bit narrowing results, overlap consequences, the product representability interval, and first-observation numerical non-overlap require their stated arithmetic and storage assumptions.

**Inferred intent:** none is adopted. The contract describes observable obligations without assigning application-level meaning.

**Unavailable evidence:** dependency implementations, execution conventions, external declarations, storage mappings, and endpoint continuation are not supplied.

The prior draft, feedback, comments, and symbolic names are not independent behavioral evidence. No tools, external implementation access, runtime execution, or runtime tests were used.
