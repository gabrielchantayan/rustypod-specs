<!-- Trusted provenance: F-dea4c090ade8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dea4c090ade8

## Purpose

F-dea4c090ade8 performs ordered word and byte mutations interleaved with indirect calls, followed by condition-controlled repetition and an unconditional outer loop.

**Established static evidence:** four explicit 32-bit inputs, additional incoming machine state, computed-address accesses, indirect calls, two shifted-result predicates, and no visible normal return.

**Inferred intent:** repeated offsets 0x14, 0x24, and 0x74 suggest related state locations. Byte selectors suggest control or status updates. Neither observation establishes an object model, device interface, or application purpose.

This contract describes the supplied representation, not verified executable behavior.

## Interface

### Inputs

| Explicit input | Established uses |
|---|---|
| First | Address-like base for a word store at offset 0x14. |
| Second | Stored word, initial address operand scaled by four, and first indirect-call argument. |
| Third | Stored word and call argument shifted left by two. |
| Fourth | Stored word and operand shifted left by 25 for calls, stores, and selector addressing. |

Each input is represented as 32 bits. Public calling convention, signed ranges, pointer validity, and nullability are not established.

Implicit inputs include an incoming register word, incoming control-link state, an overflow condition, auxiliary register outputs, dependency results, memory contents, and a global word read before outer-loop entry. The explicit inputs alone do not determine execution.

### Outputs and completion

No explicit return value or normal-return path is shown. Observable effects include memory reads and writes, indirect calls, their arguments, and dependency effects.

If the outer loop is reached and its operations continue completing, execution repeats indefinitely. Dependency termination, faults, exceptional transfers, and recovery are unresolved.

### Widths and access notation

A **word** is four bytes; a **byte** is one byte. Paired results are represented as 64 bits and consumed as low and high 32-bit halves.

A **selector-mediated write with base** means an unsigned byte is read at that base plus 1, then one byte is written at the selector’s numeric value plus 0x11. The destination therefore lies between 0x11 and 0x110 inclusive. This is not a pointer-sized load.

Unless explicitly retained, selectors are freshly read.

For numerical examples and reductions, this contract conditionally interprets arithmetic as retaining the low 32 bits. Unsigned right shifts are logical; byte stores retain the low eight bits. This interpretation does not establish defined high-level signed-overflow semantics.

Alignment, endianness, memory permissions, and valid indirect targets are unknown. Successful execution requires the reached operations to be supported by the execution environment.

## Behavior

### Entry and initial publication

The first visible effect is a word store of the incoming implicit register word at four times the second input plus 0x14. It precedes every call.

F-unknown-001 then receives the second input. Four further indirect calls follow; the last supplies a result.

Next, the second input is stored at the first input plus 0x14. A call receives the preceding result shifted left by two, followed by further calls.

An auxiliary result supplies a base scaled by 2,048. At that base:

- The third input is stored at offset 0x24.
- A word is subsequently read at offset 0x74.
- A call sequence begins with the fourth input shifted left by 25 and the third input shifted left by two.
- After those calls, the fourth input is stored at the previously loaded word plus 0x24.
- A fresh word read at the loaded word plus 0x74 supplies another call.

The loaded address-like word is retained across intervening calls. Its original memory location is not reread.

### Initial word-update groups

Successive dependency results drive the following ordered effects. Calls separate the described publication stages.

| Result relationship | Established memory behavior |
|---|---|
| First paired result | Store its high half shifted left by 11 at 16 times its low half plus 0x14; pass four times the low half onward. |
| Later ordinary result | Store that retained four-times value at four times the new result plus 0x14. |
| Later auxiliary result | Store 4,096 times that result at 16,384 times the result plus 0x14; read at 4,096 times the result plus 0x14 and double the word. After calls, overwrite the original destination with the fourth input shifted left by 25. |

Four further groups initially store four times their selecting result at 16 times that result plus 0x14. After calls, each overwrites that same destination:

| Group | Overwriting value | Material call operands |
|---|---|---|
| First | Previously loaded-and-doubled word shifted left by two | Selecting result shifted left by 29; overwriting value; doubled word read at four times the selecting result plus 0x14. |
| Second | Selecting result shifted left by four | That value; result shifted left by 29; another doubled word read. |
| Third | Selecting result shifted left by seven | That value twice; result shifted left by 29; paired high half shifted left by 12. |
| Fourth | Selecting result shifted left by six | That value twice; another doubled word read. |

The initial stores precede the associated reads and calls. The overwrites are separate events, not redundant assignments that may be removed from the observable trace.

### Initial selector updates

An unsigned dependency result first supplies a four-times value. A selector-mediated write based on the fourth input shifted left by 25 stores its low byte.

After calls receiving that four-times value, a selector-mediated write based on the same retained value stores the low byte of the original unsigned result masked with 0x3FFFFFFF and shifted right by 20.

A subsequent returned word establishes another retained four-times value. The routine then:

- Reads a selector at 16,384 times that returned word plus 1 and writes zero through it.
- Calls dependencies beginning with zero.
- Reads a selector at numeric address 1 and writes the low byte of the saved selector’s low seven bits shifted left by three.
- Performs further calls, rereads address 1, saves that new selector, and writes zero through it.

Address 1 follows from an explicitly zero working quantity multiplied by 1,024. No nonzero object base is established for these accesses.

### Fixed operands and conditional selection

Two distinct fixed numeric operands are established: **0x0882C658** and **0x441632C0**. Their descendants serve different roles and must not be conflated.

The selector saved from address 1 is multiplied by 2²⁵ to form another selector-source base. Calls begin with the retained four-times result shifted left by ten. Afterwards, a selector-mediated write using this saved-selector-derived base stores the low byte of that retained value masked with 0x003FFFFF and shifted right by 12.

Following another call group:

- A provisional publication word becomes 0x441632C0 shifted left by 12.
- A fixed selector-source base becomes 0x0882C658 multiplied by 1,024.
- A fresh selector-mediated write using the saved-selector-derived base stores zero.
- A separate fixed descendant becomes 0x441632C0 shifted left by 16.

Calls then begin with the fixed selector-source base. Afterwards, a selector-mediated write using that base stores the low byte of 0x0882C658 masked with 0x003FFFFF and shifted right by 12.

Further calls produce a word that is shifted left by two and tested:

- **Shifted result zero:** retain the provisional publication word; set the conditional extraction operand to zero.
- **Shifted result nonzero:** replace the publication word with the shifted result; set the conditional extraction operand to the provisional publication word shifted left by ten.

The predicate tests the shifted 32-bit result, not the original returned word.

A fresh selector-mediated zero write using the fixed selector-source base follows this selection. Separately, the fixed descendant shifted left by 16 is:

- Shifted left by 12 for a later stored value.
- Multiplied by 16 for a later selector and word-access base.

The next calls include a call receiving the tested shifted result, forwarding of a returned word, and a call explicitly receiving zero. After further calls, a selector-mediated write using the fixed word-access base stores the low byte of the conditional extraction operand logically shifted right by 22.

Under the conditional low-32-bit interpretation, these relationships reduce to:

| Role | Reduced value |
|---|---:|
| Provisional publication word | 0x632C0000 |
| Fixed selector-source base | 0x0B196000 |
| Payload extracted directly from 0x0882C658 | 0x2C |
| Separate fixed descendant | 0x32C00000 |
| Fixed word-access base | 0x2C000000 |
| Conditional extraction operand, nonzero branch | 0xB0000000 |
| Conditional byte payload | 0x00 or 0xC0 |

Thus the fixed selector-source reads occur at 0x0B196001, while the conditional-payload selector read occurs at 0x2C000001.

### Optional word updates and fixed-base transition

Further calls produce another result, multiplied by four and tested. Before the branch, the descendant intended for the later fixed-base word store is shifted left by another 12 bits.

If the four-times result is zero, the optional stores and calls are skipped, and a paired continuation value remains zero.

Otherwise:

- The four-times result is stored at 16 times the original result plus 0x14.
- It replaces the retained publication word.
- A call receives the separate fixed descendant masked with 0x0FFFFFFF and shifted right by 11.
- After further calls, the same four-times result is stored at four times another returned word plus 0x14.
- A call receiving that latter scaled address supplies the paired continuation value.

The masked call argument reduces conditionally to 0x5800. The common continuation receives both paired halves; its target depends on whether the optional calls occurred.

Following further calls, a returned word shifted left by 29 is retained. The routine then stores the fixed-derived value at the fixed word-access base plus 0x24 and reads a word at that base plus 0x74.

Under low-32-bit arithmetic, the stored value is zero: the separate fixed descendant has undergone two successive left shifts by 12. Consequently, these accesses are a zero-word store at 0x2C000024 followed by a word read at 0x2C000074.

A call receives the loaded word and the retained 29-bit-shifted result. After intervening calls, the publication word is stored at the loaded word plus 0x24. A fresh read at the loaded word plus 0x74 supplies another call.

The publication word therefore reflects both predicates: its fixed-derived default, replacement by the first shifted result, or overriding replacement by the second four-times result.

### Progression toward repetition

Later groups publish scaled results at offset 0x14. They include:

- Two stores of the retained 29-bit-shifted value to the same 16-scaled destination, separated by calls.
- A store of four times a result at its 16-scaled destination, followed later by a store of that result shifted left by 30 at its 64-scaled destination.
- Further stores at 16-scaled and four-scaled destinations.
- A word read following a publication, retained as unsigned state.
- After calls and another store, a dependent word read at that unsigned state shifted right by 22, plus 0x14.

After further calls, the low byte of the dependent-read value is written through a selector. Calls consume additional shifted operands; the dependent-read value shifted right by 22 becomes the initial byte payload for the next repetition.

### Overflow-conditioned repetition

This repetition executes at least once. Each body includes calls, a selector read and payload write, a fresh selector-mediated zero write, a call receiving the saved selector, further calls, and another fresh selector-mediated zero write.

A later result shifted left by two is retained for subsequent publication. At the end of each body, two working quantities become zero, including the payload for later iterations.

The selector saved near the start of the final iteration determines a subsequent word-store destination.

The continuation condition is the represented incoming overflow condition. Its instruction-level evolution is unresolved. If treated literally as unchanged, zero permits one iteration; nonzero prevents this region from completing.

### Outer-loop entry and recurrence

After the overflow-conditioned repetition completes:

1. The retained shifted result is stored at 4,096 times the final saved selector plus 0x14.
2. A global word is read and retained as the initial dependent-read seed.
3. Calls consume the saved selector shifted left by 14 and the retained shifted result shifted left by 28.
4. A later returned word shifted left by two initializes both the current store base and a separately retained call operand.

The outer loop has no visible exit. Its entry state and completed-iteration recurrence are distinct:

| State role | First iteration | Each subsequent iteration |
|---|---|---|
| Current store base | Initial returned word shifted left by two | Final saved unsigned selector from the preceding iteration. |
| Separately retained call operand | Same initial shifted word | Four times the result selecting the preceding iteration’s late 16-scaled word store. |
| Carried publication word | Shifted result retained from the overflow-conditioned repetition | Four times the result of the preceding iteration’s call immediately after its late masked-dependent word read. |
| Dependent-read seed | Captured global word | Zero. |
| Early selector-source base | Retained 16-scaled base from before the overflow-conditioned repetition | Preceding iteration’s direct-byte base. |

At each iteration’s start, the carried publication word is stored at the current store base plus 0x14. Only then is a word read at the dependent-read seed logically shifted right by 22, plus 0x14. The separately retained call operand is passed onward independently of the current store base.

Because the seed is explicitly assigned zero at every completed iteration’s end, this particular dependent read uses numeric address **0x14 on every subsequent iteration** under the stated width interpretation. The global is not reread for this seed.

### Effects within each outer iteration

The loop contains the following ordered groups, with indirect calls between their publication stages:

- A paired result supplies a low half shifted left by two and a separately forwarded high half. A selector-mediated write stores the low byte of the opening dependent-read value shifted right by 22; a later fresh selector-mediated write stores zero.
- A transformed result is published first at a 4,096-scaled destination and later at a returned-word-derived four-scaled destination. Another paired result supplies a new shifted low half and separately forwarded high half.
- Selector writes extract the earlier publication masked with 0x3FFFFFFF and shifted right by 20. Further selector-mediated zero writes use bases derived independently from the new shifted low half.
- Another result shifted left by 14 is published at 4,096-scaled and four-scaled destinations. Calls also consume an auxiliary register output and a retained prior-iteration result shifted left by 28; that retained result is initially zero.
- Further extracted-byte and zero writes precede another pair of word publications. One call receives a scaled operand twice, another shifted operand, and the newly published word.
- Two groups publish four times a result at 16-scaled and later four-scaled destinations. Their initiating calls receive the publication value three times.

The second of those final groups establishes a **direct-byte base** equal to its selecting result multiplied by 0x40000000.

Two direct zero-byte stores follow: base plus 0x11 first, then base plus 1. After calls, the same ordered pair occurs again. These stores do not first load selectors.

A later result determines both a 16-scaled store destination and the separately retained call operand for the next iteration. That store publishes an earlier returned word shifted left by 31.

Next, a distinct dependent word read uses a retained unsigned result masked with 0x3FFFFFFF, shifted right by 20, plus 0x14. A subsequent call supplies the result whose four-times value becomes the next iteration’s carried publication word.

The remaining effects include:

- Calls consuming a transformation of that dependent-read value.
- A separate four-byte zero store at four times another result plus 0x14.
- A selector-mediated write using the direct-byte base, storing a returned unsigned word shifted left by two.
- Further calls, followed by a fresh selector read using the same direct-byte base.
- A byte write through that saved selector, extracting the retained unsigned word with mask 0x3FFFFFFF and right shift 20.
- Final calls, then assignment of zero to the dependent-read seed and preparation of the carried publication word.

The final saved selector becomes the next current store base. It does not replace the separately retained call operand. Direct offset-1 writes can affect later selector reads when addresses coincide.

## Side effects

No disjointness is established. Word stores, byte stores, selector sources, globals, and dependency-accessed memory may overlap. Reads occur after the preceding visible stores and calls; retained values must not be replaced with fresh reads, nor fresh reads eliminated by assuming unchanged memory.

No atomicity, synchronization, barrier, or volatile-access guarantee is established.

Allocation, ownership transfer, retention, and release behavior are unknown. Address-like results are not proven allocated objects. Dependencies are not assumed to preserve globals or own or release passed memory.

No explicit error status, validation path, or recovery branch is shown. This routine provides **no visible rollback mechanism and no established rollback guarantee**. Unresolved dependencies may modify previously written locations; their failure and recovery behavior remain unknown.

Zero is not generally an error. Outside the two shifted-result predicates, it can participate directly in addresses and arguments.

## Dependencies

These opaque IDs identify unresolved call mechanisms, not proven shared implementations:

| ID | Established relationship |
|---|---|
| F-unknown-001 | Initial target derived from incoming control-link state; receives the second input. |
| F-unknown-002 | Repeated targets derived from internal control-position values plus 0xFFE. |
| F-unknown-003 | Targets using other represented relative adjustments: 0xFEC, 0xFC4, 0xFD8, 0xF92, 0xFF6, or 0xF88. |
| F-unknown-004 | Common continuation whose target depends on optional-call execution. |

Calls without explicit arguments may still consume implicit machine state. Argument types, preservation guarantees, side effects, failure modes, ownership behavior, and termination are **documented_only**.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **First effect:** with second input 3, the incoming register word is stored at 0x20 before the initial call, which receives 3.

2. **Selector width:** selector 0xFF selects destination 0x110. A payload expression producing 0x345 stores byte 0x45.

3. **Shifted-zero branch:** under low-32-bit arithmetic, result 0x40000000 shifted left by two is zero and takes the zero case.

4. **Fixed extraction:** the fixed-derived selector source is 0x0B196001. Its extracted payload is 0x2C, followed later by a fresh selector-mediated zero write using the same source.

5. **Conditional payload:** the selector at 0x2C000001 selects a byte destination receiving 0x00 for the first zero case or 0xC0 for its nonzero case.

6. **Fixed-base publication:** reaching the transition produces a zero-word store at 0x2C000024 before reading 0x2C000074. Optional publication-word replacement does not change this fixed-derived zero.

7. **Outer seed:** captured global value 0x01000000 selects opening read address 0x18 on the first iteration. Every later completed-entry recurrence selects 0x14, regardless of later global changes.

8. **Independent recurrence fields:** if the final selector is 0x20, the retained call operand is 0x0C, and the carried publication word is 0x14, the next iteration stores 0x14 at 0x34 and separately calls with 0x0C.

## Uncertainties

The following remain **documented_only**:

- Intended purpose, actual reachability, and validity of the represented function boundary.
- Exact target identities, calling convention, and auxiliary-result provenance.
- Whether paired results are one 64-bit value or separate register outputs.
- Machine arithmetic where displayed signed expressions overflow.
- Alignment, byte order, mappings, permissions, and concurrency.
- Evolution of the overflow condition.
- Meanings of offsets, global storage, and fixed numeric operands.
- Dependency preservation, ownership, failure, and recovery behavior.

## Evidence

The supplied static representation is the sole evidence. Its reconstruction notices do not establish omitted behavior or a reliable global layout.

Arithmetic reductions and acceptance examples are conditional deductions. No implementation inspection beyond the supplied representation, dependency inspection, runtime execution, or tests have been performed.
