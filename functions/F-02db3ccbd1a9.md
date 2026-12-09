<!-- Trusted provenance: F-02db3ccbd1a9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-02db3ccbd1a9

## Purpose

F-02db3ccbd1a9 performs an ordered chain of indirect invocations, transforms dependency results and implicit entry state, then modifies computed memory and absolute-address storage before a final indirect invocation.

**Established static evidence:** the represented interface has no explicit parameters or explicit return value. The body contains no local conditional validation, loop, error-reporting operation, or recovery path. Its observable behavior includes dependency invocations, reads, repeated writes, overwritten intermediate values, and mixed-width memory effects.

**[INFERENCE] Intent:** the scaling and recurring offsets suggest low-level state manipulation. They do not establish a particular application operation, object layout, text output, or hardware protocol.

This contract describes the supplied static representation, not independently verified executable behavior. Unavailable contracts and target semantics remain **documented_only**.

## Interface

### Inputs and outputs

There are no explicitly represented arguments. Execution nevertheless depends on:

- An incoming control-link value used to form the first invocation destination.
- Two incoming machine-state words used in early arguments.
- Primary results, combined results, and secondary machine-state outputs of dependencies.
- Storage at fixed addresses and memory reachable through computed addresses.
- A terminal indirect destination whose origin is not established.

There is no explicit result, success flag, error code, produced length, or ownership token. The represented function returns only if all preceding operations complete and the terminal invocation returns.

### Widths and layouts

| Item | Established represented width |
|---|---:|
| Explicit byte accesses | 8 bits |
| Explicit halfword stores | 16 bits |
| Explicit word accesses and ordinary integer state | 32 bits |
| Combined dependency results | 64 bits |
| Undeclared absolute-storage symbols | **documented_only** |

For a combined result, the low word is bits 0–31 and the high word is bits 32–63. This numerical split does not establish memory byte order.

An expression converted to 32 bits does not establish a 32-bit source read. Likewise, assigning an explicitly narrowed byte value to an undeclared storage symbol does not establish that symbol’s write width.

Recurring offsets include byte positions 0x01, 0x05, 0x08, 0x09, 0x0D, 0x11, 0x15, and 0x19, and word positions 0x04, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These are access positions, not validated structure definitions. Some byte accesses overlap word-access ranges.

### Preconditions

Reaching normal completion requires executable indirect destinations, compatible calling conventions, returning dependencies, accessible storage at every reached address, and target-supported arithmetic and alignment behavior.

The function does not verify these requirements. Non-null conventional object pointers alone are insufficient: some accesses use absolute low addresses or byte-derived bases.

## Behavior

### Dependency phase

The first invocation destination is the incoming control-link value plus 0xFFE. Subsequent destinations are generally formed from successive embedded code-location anchors plus that displacement. These calculations do not establish dependency identities.

The chain contains invocations with zero through four explicit arguments. Argument relationships include:

- A primary result shifted left eight bits.
- Separate forwarding of a combined result’s high word.
- Shifts of either result word into additional argument positions.
- Explicit zeros and repeated arguments.
- Reuse of saved results across intervening invocations.
- Masks followed by logical shifts.
- Secondary machine-state values without independently supplied producer contracts.

Early arguments use one incoming word shifted left seven and thirteen bits, and another shifted left twenty-six bits. Later groups include shifts by eight, sixteen, and twenty-two bits, together with numerous other scaling operations.

No dependency result is checked for success or failure. Zero may be forwarded, shifted, or used in addressing. Invocations with no explicit arguments remain part of the behavior even when no visible result is consumed.

### Arithmetic boundaries

Unsigned masks retain the specified low bits; examples include 24-bit, 22-bit, 20-bit, 19-bit, 13-bit, and 11-bit masks. Logical right shifts introduce zeros.

Shifting a 64-bit result right by 34, 36, or 44 bits extracts portions of its high word. These are not 32-bit shifts with reduced counts.

A left shift stored into 32-bit state followed by a logical right shift need not restore the original value: high bits may already have been discarded.

**documented_only:** target treatment of signed left shifts, signed multiplication overflow, address overflow, signed right shifts, and excessive computed shift counts. Neither unbounded arithmetic nor universal modulo-2³² arithmetic is established for every expression.

Explicit byte stores retain the low eight bits of their supplied values. Explicit halfword stores retain sixteen bits. These rules do not determine widths of undeclared absolute-storage symbols.

### Initial direct updates and first absolute-storage access

For description, the **scaled base** is a dependency result multiplied by 2²⁵. The **small doubled base** is twice a quantity obtained by shifting a separate result left eight bits, masking with 0x7FFF, and logically shifting right six bits. Subject to defined evaluation of that initial shift, the masked quantity is between 0 and 508 and is divisible by four.

The direct memory phase first stores a retained word at offset 0x14 from the final combined result’s high-word-derived base. It writes a byte at offset 0x09 from another retained base, stores the scaled base at the final low word multiplied by 256 plus 0x54, then overwrites that byte location.

Next it clears the word at scaled base plus 0x14, samples a byte at scaled base plus 0x05, clears the word at small doubled base plus 0x14, and publishes the zero-extended sampled byte at scaled base plus 0x34. It reads back the cleared word at scaled base plus 0x14, clears the small-base word again, and performs two identical byte stores at small doubled base plus 0x15.

It then reads storage at absolute address **0x05** and converts the obtained value to unsigned 32-bit state. The source access width is **documented_only**: no declaration establishes it. The converted value becomes an additional base.

Immediately after that conversion, storage at **0x01** receives the explicitly narrowed low byte of the small doubled base. The destination access width is **documented_only**.

After the 0x01 assignment, the function:

- Writes a byte at the additional base plus 0x15.
- Writes a retained value’s low byte at scaled base plus 0x11.
- Stores that retained word through the previously captured readback plus 0x54.
- Clears the byte at scaled base plus 0x11.

Under ordinary sequential memory behavior, with no external mutation and defined addressing, the earlier readback is zero. The readback-based word store consequently targets absolute address **0x54**. This is a computed, explicitly 32-bit store, distinct from the later assignment to undeclared storage at the same address.

The function then captures the word at additional base plus 0x54 before overwriting that location with the readback value. The captured word is called the **captured link** below. It is saved state, not a promise that the source location remains unchanged.

### Early absolute assignments interleaved with linked updates

After capturing the link, the function publishes the small quantity at small doubled base plus 0x34 and loads another base from scaled base plus 0x74. It performs linked word updates through offset 0x54, self-derived word stores at captured link plus 0x24, and repeated byte stores at the loaded base plus 0x09.

A word at small doubled base plus 0x14 first receives another shifted dependency result. Storage at absolute address **0x54** then receives twice the captured link. This symbolic destination’s width is **documented_only**, despite the word-sized expression.

Only after that absolute assignment does the function write the captured link twice to small doubled base plus 0x14. It also performs two byte stores at small doubled base plus 0x15 using the low byte of four times the captured link.

Storage at absolute address **0x15** next receives the explicitly narrowed low byte of the small doubled base. Its destination width is **documented_only**. This assignment is distinct from the preceding computed stores whose offset happens to be 0x15.

Subsequent operations scale the captured link by four and eight, publish scaled values, and use word loads at offsets 0x74, 0x04, and 0x64 as further bases. A byte loaded at offset 0x05 is also used as a base for a word read at offset 0x74.

Byte-derived bases receive no range validation. Repeated reads of memory are not interchangeable with previously saved values when intervening writes can alias them.

### Literal writes and repeated publication

A later linked base supplies separately scaled destinations for explicit stores of 0x3A: one byte, one halfword, and one word.

Four times the captured link is reduced by 0x96. This result is the **adjusted base**; four times it is the **publication base**. There is no represented underflow check.

At publication base plus 0x20, the function performs successive word stores of 0x20, 0x2F, a zero-extended byte sampled from publication base plus 0x04, and 0x20 again. The intervening read and overwritten values remain observable effects.

It then reads fixed-address storage at **0x087FBBBC** and converts the result into a 32-bit base used throughout the publication region. The source access width is **documented_only**.

**After that fixed-address base capture**, storage at **0x60** receives numeric value 0x20; its write width is **documented_only**. Thus, the supplied order places the base capture before the 0x60 assignment, not after it. The 0x60 assignment precedes the ensuing computed publication writes and the much later read at 0xA9.

The publication region repeatedly establishes low-byte relationships between the captured fixed-address base and the publication base, while storing a common scaled value through offset 0x54. Its initial scaled destination and offset-0x34 publication use eight times the captured link; subsequent groups use eight times the adjusted base.

The represented repetition is finite and straight-line, not a runtime loop. Individual stores and their multiplicity must not be collapsed merely because addresses and values repeat. This contract does not enumerate the repetition count.

### Late absolute-storage sequence and live reads

After the publication region, storage at absolute address **0xA9** is read into a retained 32-bit value. The source read width is **documented_only**. The function then captures a word at offset 0x74 from the retained scaled linked base.

Storage at **0x3A** is assigned a value formed by first converting the adjusted base to a character-sized value, multiplying by eight, and adding 0x30. The destination width and signedness of that character-sized conversion are **documented_only**. This must not be specified as an established byte store.

After the 0x3A assignment, the function captures words from a doubled linked base plus 0x14 and publication base plus 0x04. It performs computed byte stores at offsets 0x0D, 0x08, and 0x09, including explicit byte value 0x6C at publication base plus 0x08, and a self-value word store at doubled linked base plus 0x54.

Only then does storage at **0x67** receive the explicitly narrowed low byte of the saved 0xA9-derived value. Its destination width is **documented_only**.

Next, a word is loaded from doubled linked base plus 0x44. The function then **reads storage at 0x67** and assigns that read value to storage at **0x21**. Both symbolic access widths are **documented_only**. The word read between the initial 0x67 assignment and this copy remains part of the sequence.

Further computed effects include:

- A byte store at publication base plus 0x10.
- A word store through the captured fixed-address base plus 0x54.
- A byte store derived from a signed right shift whose count is the publication base’s low byte.
- An overwrite of that offset-0x54 word.
- A word read at publication base plus 0x40.
- Word publications at offsets 0x74, 0x10, and 0x44.

The function then **reads storage at 0x67 again**, narrowing the resulting value as needed for an explicit byte store at publication base plus 0x09.

After an intervening computed byte store and a word store at publication base plus 0x44 using the saved 0xA9-derived value, it loads a word from publication base plus 0x54. It then **reads storage at 0x67 a third time** for another explicit byte store at publication base plus 0x09.

The three reads of 0x67 are separate from its initial assignment. Intervening computed writes may alias 0x67, including through overlapping storage. These reads cannot generally be replaced with the originally assigned low byte or with one another. Conversely, the retained 0xA9-derived 32-bit value remains saved state when later published as a word.

### Final updates and terminal invocation

The remaining group performs further byte and word updates, captures a word from publication base plus 0x14, and loads a base from doubled linked base plus 0x04.

It writes halfword value 0x65 through twice that loaded base. It loads a word from that base plus 0x64, writes decimal 100 at a previously loaded destination plus 0x54, and captures a word from the loaded base plus 0x74. After another load from doubled linked base plus 0x64, it performs final linked updates, ending with a word store through twice the word obtained from the first base plus 0x64.

The terminal invocation receives four represented arguments:

1. Numeric value 0x72.
2. The word loaded from the first late base plus 0x64.
3. The earlier captured word from doubled linked base plus 0x14.
4. The later captured word from the first late base plus 0x74.

Their application roles are unknown. A return follows only if this invocation returns.

## Side effects

The direct memory phase mutates computed storage and named absolute-address storage. Its ordering includes early assignments at 0x01, 0x54, and 0x15; the 0x60 assignment following fixed-base capture; and the late 0xA9 read, 0x3A assignment, 0x67 assignment, and 0x67-to-0x21 copy.

Explicit access widths and unknown symbolic widths must remain distinct. Address coincidence does not make a symbolic assignment equivalent to an explicit word or byte access.

No lock, atomic transaction, memory barrier, rollback, or cleanup protocol is established. Repeated writes, intermediate values, and fresh reads may matter for aliasing, device memory, concurrent observation, and faults.

No allocation, release, retain, or ownership-transfer operation is identified. Addressed memory has unknown ownership and lifetime. Dependencies may have additional effects; preservation of globals and memory ownership must not be assumed.

There is no local error handling for invalid destinations, inaccessible memory, unsuitable alignment, arithmetic failure, or dependency failure. Earlier writes need not be undone if execution later faults or transfers control elsewhere.

## Dependencies

The following opaque IDs name unresolved roles, not verified implementation identities:

| Opaque ID | Role | Established use |
|---|---|---|
| F-U01 | Initial indirect invocation | Entry-link-derived destination; no explicit arguments |
| F-U02 | Remaining pre-memory invocation sites | Ordered family; zero through four explicit arguments |
| F-U03 | Terminal indirect invocation | Four arguments; first is 0x72 |

F-U02 does not imply one shared callee. Calling conventions, secondary outputs, memory effects, ownership behavior, validity guarantees, and termination are **documented_only** beyond their visible use.

## Acceptance examples

These are conditional static examples, not executed tests.

### Result separation

If a combined result has low word 0x00000001 and high word 0x12345678, forwarding the low word shifted eight bits and the high word unchanged produces arguments 0x00000100 and 0x12345678, provided that shift is defined.

### Conversion is not access width

If storage at 0x05 supplies value 0x7F, its unsigned 32-bit conversion yields 0x0000007F. Acceptance does not require a 32-bit read at 0x05: the supplied declaration needed to establish that read width is absent.

### Absolute and computed writes remain distinct

If all relevant accesses complete, the early computed word store targeting 0x54 and the later symbolic assignment at 0x54 are separate events. Replacing both with only the later final value loses established ordering and may lose width-sensitive behavior.

### Fresh reads at 0x67

If the initial assignment places value 0x12 in storage at 0x67, but an intervening computed write changes its subsequently read value to 0x34, a later computed byte store sourced from 0x67 uses 0x34. Reusing saved value 0x12 would not preserve that relationship.

This condition does not change later word stores explicitly sourced from the independently saved 0xA9-derived value.

### Overwritten publications

If individual stores at publication base plus 0x20 are observable, their sequence is 0x20, 0x2F, the sampled byte as a word, and 0x20. Matching only the final word is insufficient.

### Terminal non-return

If F-U03 does not return, no normal return is required. If it returns after all earlier operations complete, the represented function returns without an explicit result.

## Uncertainties

The following remain **documented_only**:

- Execution accuracy and completeness of the supplied representation.
- Entry convention, implicit-state requirements, and dependency contracts.
- Access widths of undeclared absolute-storage symbols.
- Byte order, alignment requirements, address permissions, and device-memory behavior.
- Signed arithmetic, computed shifts, and address overflow.
- Actual aliasing and external mutation.
- Ownership and lifetime of addressed memory.
- Application meaning of offsets and numeric constants.
- The terminal transfer’s underlying control-flow mechanism.

The exact repeated-store count is not enumerated here; its omission is a documentation limit, not evidence of a data-dependent loop.

## Evidence

The supplied body is the sole basis for the established claims. It supports the invocation ordering, visible transformations, explicit memory widths, absolute-storage sequence, repeated and overwritten writes, live reads of 0x67, absence of local validation, and terminal four-argument invocation.

No declarations establish the disputed absolute-storage access widths. Conversions and narrowed assignment values therefore remain separate from claims about memory access size.

Ordinary-memory consequences are conditional. Application intent is identified as inference. No dependency preservation, ownership, or error-handling contract has been supplied.

**No runtime tests have been performed.**
