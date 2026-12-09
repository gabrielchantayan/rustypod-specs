<!-- Trusted provenance: F-c26d459f3eeb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c26d459f3eeb

## Purpose

F-c26d459f3eeb performs an ordered sequence of indirect dependency invocations, transforms returned and ambient values, updates memory through several interdependent address families, and ends with a four-argument indirect transfer.

The supplied static representation does not establish a domain-level purpose. Constants resembling characters do not establish text output, formatting, or serialization. Recurring offsets do not establish validated objects, record ownership, or a traversal protocol.

This contract distinguishes:

- **Established static evidence:** represented operations, operand widths, dependencies, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior or trace detail for which this document supplies no executable oracle.

All behavioral requirements are conditional on the supplied representation faithfully describing execution and on the environment supporting the executed calls and accesses. No runtime tests have been performed.

## Interface

### Explicit inputs and output

The interface has two explicit inputs, each 32 bits wide. Their semantic types are unresolved: neither is established as a pointer, handle, size, or signed number.

The first indirect invocation receives these inputs unchanged, in their original order, followed by two shifted forms of an incoming ambient value. Later operations do not directly reference the explicit inputs, but dependency effects may propagate from them.

No explicit return value is represented. A return follows the final indirect transfer in the representation; normal return depends on that target returning. Register preservation and any implicit result channels remain unresolved.

### Ambient inputs

Execution also depends on:

- Incoming control state from which the first target is derived.
- Two incoming 32-bit machine-state values used in early arithmetic.
- Primary 32-bit and 64-bit dependency results.
- Secondary result-channel values exposed after particular invocations.
- Shared memory, including fixed low addresses.
- A global word captured and subsequently used as an address base.
- The final unresolved transfer target.

Unresolved ambient inputs are not implicitly zero. Some internally established values are explicitly zero, but that does not initialize unrelated machine state.

### Memory widths and layout

Direct accesses have represented widths of 8, 16, or 32 bits. Offsets include 0x01, 0x04, 0x05, 0x08, 0x09, 0x0D, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74.

These are access offsets, not a structure declaration. Bases may come from arithmetic, full-word loads, or zero-extended byte loads. An address obtained from a byte remains byte-derived; it is not evidence of a recovered full-width pointer.

For supported execution, each effective address must permit the actual access width. Byte order, alignment restrictions, address wrapping, and memory-mapping rules are **documented_only**.

### Ownership and failure conditions

No visible operation establishes allocation, release, ownership transfer, or resource lifetime. Storing a pointer-like value does not establish transfer of ownership. Unknown dependencies may acquire or release resources; no preservation or lifetime guarantee is supplied.

There is no represented validation branch, error status, rollback, or recovery path. Invalid targets, unsupported arithmetic, and inaccessible memory are not visibly converted into a function-specific error result. Their consequences depend on the execution environment.

## Behavior

### Ordering model

The represented body is straight-line: no explicit data-dependent branch, loop, bounds check, or null check appears. Repetition consists of repeated operations rather than an established iteration protocol.

Execution has three broad stages:

1. Ordered indirect invocations and width-sensitive transformations.
2. Direct memory accesses whose addresses and values depend on preceding results and reads.
3. A final indirect transfer.

This ordering is part of the contract. A dependency with an unused primary result is still invoked. Direct accesses cannot be moved across unknown dependencies on an assumption of purity. Repeated writes cannot be collapsed merely because their final stored values match.

Completion is conditional. A dependency may not return, and an unsupported access may prevent subsequent effects.

### Dependency invocation stage

The first invocation forwards the two explicit inputs and then the incoming ambient value shifted left by 9 and 5 bits, respectively.

Subsequent invocations use varying argument arrangements involving:

- Low and high 32-bit halves of represented 64-bit results.
- Shifted and masked earlier results.
- Explicit zeros.
- Ambient values.
- Secondary result-channel values.

A recurring arrangement passes a low result word shifted left by 8 together with an unshifted high result word. Other arrangements shift the high word, duplicate an argument, reorder transformed values, or supply fewer displayed arguments. There is no established uniform signature.

For a represented 64-bit result, “low word” means bits 0–31 and “high word” means bits 32–63. This numerical split does not specify memory byte order. Unsigned right shifts of the 64-bit result by 34, 36, and 44 bits select its upper 30, 28, and 20 bits.

Invocations with no displayed arguments remain observable calls. Their presentation does not establish absence of implicit inputs, memory effects, or secondary results.

The complete invocation-by-invocation trace and dependency signatures are **documented_only** here. Similar argument patterns do not establish identical targets.

### Integer widths and derived bases

Byte stores retain the low 8 bits. Halfword stores retain the low 16 bits. A byte read used as an unsigned word is zero-extended to 32 bits.

Unsigned 32-bit transformations retain the low 32 bits where applicable. Several represented expressions instead involve signed intermediates. Their overflow, left-shift behavior, and conversions require underlying machine semantics; those details are **documented_only**, not permission to substitute arbitrary-precision arithmetic.

Transformation order matters:

- A 24-bit mask followed by a left shift of 6 places the retained payload in bits 6–29.
- A 32-bit left shift of 8 followed by an unsigned right shift of 8 discards the original upper byte.
- Consecutive shifts must preserve any intermediate truncation.
- A later mask does not restore discarded bits.

Near the memory stage, a result is shifted left by 8, masked with 0x7FFF, and shifted right by 6. Under a 32-bit bit-vector interpretation, this equals four times the original low 7 bits: 0–508 in multiples of four. Its doubled base ranges from 0–1016 in multiples of eight.

Another result is multiplied by 0x02000000. Under modulo-32-bit arithmetic, only its low 7 bits contribute. This is address-related scaling, not evidence of allocation.

For the later memory discussion:

- The **captured link** is a word saved from an offset-0x54 field before that field is overwritten.
- The **adjusted base** is four times that captured link, less 0x96.
- The **publication base** is four times the adjusted base.
- The **captured global base** is a separately loaded global word.
- The **node value** is a later word obtained through an address selected by a byte load; its doubled and quadrupled forms become further bases.

These descriptive labels identify data roles only. Their arithmetic remains subject to the width and signed-semantics qualifications above.

### Initial memory effects

The first direct accesses use both halves of the last represented 64-bit dependency result. Their order is significant:

- A derived 32-bit value is stored at the high result word plus 0x14.
- The high result word’s low byte is stored at another derived base plus 0x09.
- An earlier scaled result is stored at the low result word multiplied by 256, plus 0x54.
- The preceding offset-0x09 byte is overwritten with another derived value’s low byte.

The two byte stores are distinct effects even when their addresses coincide by construction.

Next, a word at a scaled base plus 0x14 is cleared, a byte at that base plus 0x05 is read, another word at the doubled small base plus 0x14 is cleared, and the zero-extended byte is stored at the scaled base plus 0x34.

A later read of the first cleared word occurs after intervening writes. Its result is not unconditionally zero: another access may alias it. The subsequent effects include another clear and two consecutive stores of the same byte at the doubled small base plus 0x15.

### Interdependent memory updates

The central stage combines full-word loads, byte loads, arithmetic-derived addresses, and stores through loaded values.

A fixed low-address value is read and used as a base. Its offset-0x54 word is captured before that field is overwritten. The captured link later supplies self-referential stores at offset 0x24 and several scaled bases.

Other ordering-sensitive effects include:

- Loading an offset-0x74 word before using it as a destination base.
- Reading another offset-0x74 field twice within a nested read-and-write operation.
- Loading bytes at offset 0x05 and using their zero-extended values as bases for word reads at offset 0x74.
- Reading offset-0x04 and offset-0x64 words for later addresses and stores.
- Repeatedly overwriting offset-0x14, offset-0x15, offset-0x44, and offset-0x54 fields.

The two represented reads within the nested operation must not silently become one cached read. Their precise intra-expression evaluation order is not established as a separate machine-level guarantee by this document.

Fixed-address effects include byte writes at 0x01 and 0x15 and word writes at 0x54 and 0x60. These are not assumed harmless symbolic variables. They may overlap derived accesses.

### Constants and repeated publication

A later group stores 0x3A using three widths: an 8-bit store at four times the node value, a 16-bit store at eight times that value, and a 32-bit store at four times that value plus 0x20.

At the publication base plus 0x20, four successive word writes carry:

1. 0x20.
2. 0x2F.
3. A zero-extended byte read from the publication base plus 0x04.
4. 0x20.

That byte is read after the first two writes. Its value depends on memory at that time, including possible aliasing.

After the global base is captured, a long publication run repeatedly performs a word store to a scaled base plus 0x54, a byte store to the captured global base plus 0x19, a byte store to the publication base plus 0x11, and a word store to the captured global base plus 0x34.

The initial group uses eight times the captured link for the relevant scaled base and final stored value. Following groups use eight times the adjusted base. The low bytes exchanged between the captured global base and publication base are captured operands, not repeated loads from their original sources.

The captured global base is not visibly reloaded during this run. Repetition establishes neither traversal nor advancement. The exact repetition count is not enumerated in this contract and remains **documented_only**; that omission does not authorize collapsing the run.

### Final captures: an intervening write

The opening of the final stage is not a block of four uninterrupted captures. The represented access order is:

1. Read a 32-bit word at fixed address 0xA9.
2. Read a 32-bit word at the quadrupled-node base plus 0x74.
3. Write one byte at fixed address 0x3A.
4. Read a 32-bit word at the doubled-node base plus 0x14.
5. Read a 32-bit word at the publication base plus 0x04.

The fixed-address byte write carries the low-byte result of eight times the adjusted base plus 0x30, subject to the arithmetic qualifications above.

The offset-0x14 and publication-base offset-0x04 captures therefore occur **after** the write at 0x3A. If either accessed word overlaps that byte, its captured value may reflect the write. The earlier 0xA9 and offset-0x74 captures are already saved and are not reread at this point.

### Fixed-address byte rereads

Later, the low byte of the saved 0xA9 word is assigned to fixed address 0x67. That assignment does not establish an immutable byte operand for the rest of execution.

There are three distinct subsequent reads of address 0x67:

- After a word read at the doubled-node base plus 0x44, the first byte read supplies the write at fixed address 0x21.
- After several derived-address stores, a second byte read supplies a write at the publication base plus 0x09.
- After further derived-address stores and a publication-base offset-0x54 word read, a third byte read supplies another write at the publication base plus 0x09.

Between the first and second reads, writes include a byte at publication offset 0x10, two word writes at captured-global offset 0x54, a shifted-value byte at doubled-node offset 0x01, a word at captured-global offset 0x74, a word at publication offset 0x10, and a word at captured-global offset 0x44.

Between the second and third reads, a byte is written at doubled-node offset 0x09 and the saved 0xA9 word is written at publication offset 0x44. The publication offset-0x54 word is then read before the third 0x67 read.

Any intervening derived store may overlap 0x67 where its width permits. Each read therefore obtains the byte then present. Reusing the original assignment or the first read’s value requires an additional non-aliasing and stability assumption absent from the evidence.

### Remaining effects and final transfer

The final stage also includes:

- A byte constant 0x6C at publication offset 0x08.
- Byte writes at offsets 0x09, 0x0D, 0x10, and 0x11.
- Full-word transfers involving offsets 0x10, 0x40, 0x44, 0x54, and 0x74.
- A byte derived from a signed right shift whose count is the publication base’s low byte.
- Restoration of a previously captured offset-0x14 word into an offset-0x54 field.
- A 16-bit store of 0x65 at twice a loaded word.
- A 32-bit store of decimal 100 at a derived offset-0x54 destination.
- A word store at twice another loaded word.

Signed right-shift semantics and counts of 32 or greater remain **documented_only**. Neither count rejection nor reduction modulo 32 is established.

If execution reaches the final transfer, its four represented arguments are, in order:

1. 0x72.
2. A word loaded through an offset-0x64 access.
3. The offset-0x14 word captured after the fixed-address 0x3A write.
4. A later word loaded through an offset-0x74 access.

The fourth argument is not the earlier offset-0x74 capture made before the 0x3A write.

## Side effects

Observable effects include dependency invocations, memory reads, memory writes, and the final transfer—not merely final memory contents.

No dependency is established to preserve globals, memory, ambient result channels, or resource lifetimes. A zero argument does not imply a no-op. An unused result does not imply a removable invocation.

Within the direct-memory stage, fixed addresses and derived addresses may overlap. Partial overlap matters: a byte write can alter a later word read, and a word write can change the byte subsequently read at 0x67.

No locking, atomic transaction, memory barrier, or rollback is represented. Thread safety, reentrancy, interrupt safety, and concurrent visibility are unresolved. Distinct represented accesses do not establish particular hardware bus transactions or synchronization semantics.

## Dependencies

The only supplied opaque function identity is **F-c26d459f3eeb**. No opaque IDs or contracts are supplied for its indirect dependencies; this document does not invent stable identities for them.

The unresolved dependency surface comprises the initial target derived from incoming control state, the ordered later indirect targets derived from represented control anchors, and the final transfer target.

Their signatures, implicit inputs, secondary results, preservation rules, ownership effects, exceptions, and termination behavior are **documented_only**. Similar call forms do not establish identical targets; different anchors do not prove distinct runtime targets.

## Acceptance examples

These are conditional acceptance requirements, not executed tests.

### Explicit input forwarding

With supported ambient state and a callable first target, both explicit 32-bit inputs reach that invocation unchanged and in order. Narrowing or swapping them is inconsistent with the evidence.

### Small-base boundary

Under 32-bit bit-vector arithmetic, a result with low 7 bits equal to 0x7F produces the small extracted value 508 and doubled base 1016. Changing only higher bits does not change those values.

### Width-sensitive storage

A byte-store operand of 0x123456AB stores 0xAB at that access. This does not authorize a word store or modification of neighboring bytes by that operation.

### Ordered constant overwrite

With stable, non-overlapping ordinary memory, the publication offset-0x20 sequence ends at 0x20. Acceptance still requires the intermediate writes of 0x2F and the zero-extended byte value.

### Capture affected by the 0x3A write

If the later offset-0x14 capture overlaps address 0x3A, it must use memory after the intervening byte write. Its exact word value depends on byte order and overlap position. Capturing it before that write is unacceptable.

The same condition applies independently to the publication offset-0x04 capture.

### Three potentially different 0x67 operands

If intervening derived stores change address 0x67 between its three reads, the write at 0x21 and the two publication offset-0x09 writes consume their respective read values. They need not match.

If no intervening operation or external effect changes 0x67, all three reads may agree. Equality is conditional, not an unconditional cached-value contract.

### Saved values versus later rereads

An earlier captured word remains the operand of its later use even if its original memory location changes. Conversely, the repeated 0x67 operands come from fresh reads. Substituting one category for the other violates the represented dependencies.

### Final transfer

Upon reaching the final transfer, the four arguments retain their specified order and capture origins. A synthetic success return in place of the transfer does not satisfy the contract.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, semantic parameter types, and complete calling convention.
- Indirect dependency identities and contracts.
- Signed overflow, shifts, conversions, and target address arithmetic.
- Variable-shift behavior outside ordinary word-sized counts.
- Byte order, alignment, permissions, alias relationships, and external memory mutation.
- Interpretation and validity of fixed low-address accesses.
- The complete invocation trace and exact publication repetition count.
- Machine-level ordering within nested expressions.
- Ownership, allocation, release, and lifetime.
- Final-target resolution and normal-return behavior.
- Fidelity of the supplied static representation to executable instructions.

Repeated publication or record linkage is possible inferred intent, not a required abstraction.

## Evidence

This contract uses the supplied static representation as evidence, not the prior draft, comments, or reviewer claims as behavioral authority.

The represented final-stage ordering places the fixed-address 0x3A byte write between two earlier word reads and two later captures. The representation also contains three separate reads of fixed address 0x67 after its assignment, with derived stores between those reads. These access dependencies support the alias-sensitive requirements above.

No runtime behavior, tests, dependency purity, validated object layout, or ownership policy has been independently observed. No snapshot hash is asserted.
