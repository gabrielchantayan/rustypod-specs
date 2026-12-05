<!-- Trusted provenance: F-fee7fcc42a5c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fee7fcc42a5c

## Purpose

F-fee7fcc42a5c performs an ordered sequence of indirect calls, global accesses, numerically addressed memory writes, and memory reads. Its represented control flow ends in an unconditional loop, not a normal return.

The supported contract is a **conditional execution trace**. It is not a conventional input-to-output transformation: dependency results determine subsequent addresses, repeated stores may be observable individually, and execution may fail before reaching later phases.

An application-level purpose is not established. Initialization, device programming, and encoded-command execution are possible interpretations, but none is an acceptance requirement. Labels associated with global storage do not establish reset, exception, or hardware semantics.

This document distinguishes:

- **Established static evidence:** accesses, widths, dataflow, and ordering explicitly represented in the supplied body.
- **Inferred intent:** possible application-level explanations, not contractual behavior.
- **documented_only:** behavior requiring unavailable ABI, target, memory-map, or dependency information.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the represented body. |
| Second | Opaque 32-bit value | No explicit use in the represented body. |
| Third | Pointer-form address associated with signed 16-bit storage | Used as a numerical address operand and directly as a halfword destination. |
| Fourth | Opaque 16-bit value | Supplies early halfword stores. |

Let **P** be the numerical address supplied by the third input and **V** the fourth input’s 16-bit pattern.

Multiplying P means scaling the numerical address itself. It does not mean indexing adjacent elements relative to P. A replacement that interprets these expressions as ordinary array offsets changes the behavior.

### Implicit inputs and notation

Execution also consumes:

- An incoming control-address value used to form the first indirect-call destination.
- An incoming 32-bit register value, shifted left by four for that call.
- An incoming signed 16-bit register value, denoted **H**, shifted left by five for early stores.
- Global storage, other memory contents, dependency results, and secondary register results.

The displayed signature therefore does not define a complete portable interface. The actual ABI is **documented_only**.

The following descriptive global labels are specification notation, not claims about purpose or independent storage:

| Label | Role in this contract |
|---|---|
| **G-clear** | Operand read three times before a six-store clear burst. |
| **G-reset** | Global explicitly assigned zero five times. |
| **G-mutable** | Global assigned zero twice and read at several distinct later points. |
| **G-selector** | Global supplying later numerical byte-store destinations and a scaled word-read address. |
| **G-result** | Global assigned an unsigned dependency result shifted right by eighteen. |

Several operands are consumed as 32-bit quantities. Exact storage widths, signedness where not exposed by conversion, and overlap between global symbols remain **documented_only**.

### Outputs, ownership, and execution requirements

No explicit return value or normal exit is represented. If all reached accesses complete and every dependency returns, execution enters the terminal loop and continues indefinitely.

For a trace prefix to complete, its indirect targets must be executable and its reads and writes must satisfy the target’s mapping, permissions, and alignment requirements. Dependency-produced addresses must likewise be usable. These are requirements on the execution environment, not checks performed by this routine.

No allocation, release, reference-count change, or ownership transfer is explicitly established. Passing an address does not establish whether a dependency retains, owns, releases, or preserves the referenced memory.

## Behavior

### Widths and arithmetic

Explicit memory accesses are 8, 16, or 32 bits wide. Some call results are represented as 64-bit quantities whose low and high 32-bit halves are consumed separately.

Byte stores retain the low eight bits; halfword stores retain the low sixteen. Unsigned right shifts are logical. Address calculations use represented 32-bit operands.

Arithmetic consequences involving discarded high bits are conditional on a 32-bit bit-vector interpretation. Signed overflowing shifts, signed multiplication overflow, and pointer conversion do not have established portable semantics here. Exact machine behavior is **documented_only**.

Endianness, atomicity, unaligned-access behavior, and memory barriers are not supplied.

### Entry calls and early halfword burst

Four indirect calls precede the first explicit memory store:

- The first receives twice P and the incoming 32-bit register value shifted left by four.
- The second has no explicit arguments shown.
- The third receives twice P in both shown argument positions.
- The fourth has no explicit arguments shown.

After those calls, the first six stores are:

| Order | Numerical destination | Width | Value |
|---|---:|---:|---|
| 1 | 2P | 16 bits | V |
| 2 | P | 16 bits | Low sixteen bits of H shifted left by five |
| 3 | 128P | 16 bits | V |
| 4 | 64P | 16 bits | Low sixteen bits of H shifted left by five |
| 5 | 128P | 16 bits | V |
| 6 | 64P | 16 bits | Low sixteen bits of P shifted left by seven |

**Two further pairs** follow, each writing V at 128P and then the address-derived halfword at 64P. Four final pairs write zero at 128P and the same address-derived halfword at 64P.

Thus the burst contains eighteen stores overall:

- Two initial stores at 2P and P.
- Eight stores at 128P: four of V, then four of zero.
- Eight stores at 64P: one of shifted H, then seven of the address-derived value.

Repeated stores remain distinct events even when their destinations or values coincide.

### Three global reads and six clears

The global-derived clear burst does not use one global snapshot for every destination.

Its represented access order is:

1. Read G-clear and retain that first operand.
2. Read G-clear again and retain a destination equal to this second value multiplied by 32.
3. Read G-clear a third time to determine the first store’s destination, scaled by 64.
4. Perform six 16-bit zero stores.

The destinations, in store order, are:

| Store | Destination source |
|---|---|
| 1 | Third G-clear read multiplied by 64 |
| 2 | Second G-clear read multiplied by 32 |
| 3 | First G-clear read multiplied by 1,048,576 |
| 4 | First G-clear read multiplied by 524,288 |
| 5 | First G-clear read multiplied by 1,048,576 |
| 6 | First G-clear read multiplied by 524,288 |

No dependency call intervenes between these three reads. Nevertheless, equality of their values is not established; concurrency or externally changing storage is not excluded. All three reads precede the six stores, so the stores do not trigger another G-clear reload within this burst.

### Five G-reset assignments and halfword phases

The five explicit zero assignments to G-reset occur at these distinct boundaries:

1. Immediately after the six global-derived clears.
2. After a four-call sequence using zero-valued arguments.
3. After a longer call chain forwarding primary results and shifted results.
4. After the large dependency-derived halfword region, including its final paired clears.
5. Immediately after the twelve-store zero-address burst described below.

Each assignment is an observable access. Intervening calls prevent a guarantee that the global remains zero between assignments. No explicit read of G-reset itself is represented.

The large middle region uses split dependency results, especially high 32-bit halves shifted left by sixteen, to construct halfword destinations. Calls receive zero operands, result halves, retained operands, and various left shifts. Results are not checked for success before use.

Recurring halfword destinations include:

- Twice a derived address.
- The derived address itself.
- That address plus its low 24 bits logically shifted right by fourteen.
- The address multiplied by 256.
- That multiplied address plus a dependency-produced displacement.

Values include zero, retained halfwords, low bits of shifted addresses, extracted fields, and low sixteen bits of a returned displacement. Several stores occur before another call sequence; others use an operand retained across calls.

Under 32-bit bit-vector arithmetic, an address formed by a sixteen-bit left shift has its low sixteen bits clear. Its halfword truncation, and halfword truncations after additional left shifts, are therefore zero. This arithmetic fact neither validates the destination nor removes the store.

Near the end of this region, another address is formed by masking a derived address to 24 bits and shifting right by eight. Writes through that address precede repeated writes through the original derived address. Four final halfword clears alternate between the original address’s upper sixteen bits multiplied by 8,388,608 and by 4,194,304.

### Explicit zero-address burst and secondary results

A subsequent phase explicitly initializes the relevant address operands to zero. Calls occur, but their returns are not assigned back into those operands.

If reached, the resulting burst performs **twelve separate 16-bit zero stores to numerical address zero**. It is not a checked failure, skipped operation, or abstract no-op.

After the fifth G-reset assignment, another call chain supplies a primary address for two halfword clears, first at twice that address and then at the address itself.

Further chains supply secondary register addresses. Three successive address groups each receive four halfword zero stores alternating between twice the address and the address itself. A final secondary-result address receives two such stores. The validity and acquisition of secondary results depend on the unavailable ABI.

### Byte-selected writes and word-field layouts

The later region repeatedly reads a 32-bit word and an unsigned selector byte, then writes the low byte of the word to numerical address seventeen plus the selector.

A byte selector produces destinations from 17 through 272 inclusive. It is not a pointer-width value loaded from memory. Adjacent bytes do not enlarge that destination.

Common source layouts include a word at a retained base plus four and a selector byte at a separately scaled address plus one. Many scales differ substantially, including 2, 4, 16, 64, 128, 1,024, and 2,048. Several record-like operands advance by eight bytes, but no single uniform structure is established.

Calls frequently separate a value write from a later clear. The selector is often reloaded after those calls; the clear can therefore target a different destination.

Other represented layouts include:

| Access | Layout |
|---|---|
| Word-field stores | Derived numerical base plus twenty bytes |
| Direct byte-state stores | Derived base plus seventeen bytes |
| Additional direct byte stores | Derived base plus one byte |
| Two-word source records | Word reads at base and base plus four |
| Address passed from a source record | Base plus twelve bytes |
| Isolated byte store | Derived base plus twenty-eight bytes |

Some word reads are captured before calls and later used both as byte values and as shifted call arguments. Later source reads are not interchangeable with those captures.

Where a compound store contains both a selector read and a word read, both precede the destination write. Their relative order is not always established. Separate statements that explicitly capture one operand do establish that capture before following calls or accesses.

### G-mutable and G-selector: capture versus reload

The meaningful global sequence extends across the byte and word regions.

**Initial G-mutable assignment.** After the final secondary-result halfword pair, G-mutable receives a zero-valued expression. The contributing unsigned operand is explicitly zero. Calls and numerous byte writes follow; the initial zero is not a preservation guarantee.

**First G-selector read.** Within the earlier byte-write region, G-selector is loaded into a 32-bit operand and a zero byte is written at that operand plus seventeen. The captured operand is subsequently forwarded to calls and shifted for another call. After those calls, a byte is read at twice the captured operand plus one; that newly read byte selects another clear destination. This is not another G-selector read.

**Captured G-mutable read.** Later, G-mutable is read before a dependency sequence. Following those calls, its captured value shifted left by five is written into a word field at a dependency-derived address plus twenty. A dependency change to G-mutable does not substitute a new value for this store.

**Second G-mutable zero assignment.** After further record-based byte writes and calls, G-mutable is explicitly assigned zero again. A call chain follows, then a dependency-derived word field is cleared. Only afterward is G-mutable read again and captured.

**Second G-selector read.** That captured G-mutable value survives another call chain. G-selector is then read afresh to select a destination at its value plus seventeen; the stored byte is the low byte of the captured G-mutable value.

**Third G-selector read.** Additional dependencies consume values derived from the same captured G-mutable operand, including left shift by two and logical right shift by six. G-selector is then reloaded into a retained 32-bit operand. A byte containing the captured G-mutable value logically shifted right by twenty-two is stored at this new selector value plus seventeen.

Calls follow that third selector capture. A later 32-bit read uses **64 times the retained selector value**, not a fresh global load. The loaded word is written to a word field at four times its own numerical value plus twenty.

G-mutable is then read distinctly again. This fresh value, multiplied by 33,554,432, determines another word-field destination with a twenty-byte offset. That destination operand and the previously loaded word survive intervening calls before the store.

The three G-selector reads are therefore separate global accesses. Its source width and signedness are not established well enough to impose the unsigned-byte destination range on these global-selected stores.

### Fixed low-address word reads

Numerical address **0x44** supplies three distinct 32-bit reads:

1. A direct byte-state location is assigned 8; then the word at 0x44 supplies a call argument.
2. After intervening calls, that same byte-state location is assigned 5; a fresh word read at 0x44 supplies another call argument.
3. Much later, after additional calls and byte writes, a fresh word read at 0x44 supplies a word store at eight times a dependency result plus twenty.

The third value is not either earlier call-argument snapshot.

After the third fixed-address read, an operand is derived from the same dependency result by masking to thirty bits and logically shifting right by twenty. Following another call chain, a separate word read occurs at **that operand plus 0x44**. Its value is stored at four times a newly returned result plus twenty.

Under the 32-bit interpretation, the derived operand ranges from zero through 1,023. Even when it is zero and the address coincides with 0x44, this remains a separate later read.

### Final global assignment and terminal loop

A later unsigned 32-bit dependency result is logically shifted right by eighteen and assigned to G-result. Its assigned value lies between zero and 16,383. This does not establish the storage width or semantic purpose of G-result.

Later operations include fresh selector-byte reads at numerical address one, dependency-derived word stores, and additional zero-valued fields.

Immediately before the loop, a dependency result shifted left by two supplies a 32-bit value. A byte read at address one selects a destination at seventeen plus that byte, where the low byte of the shifted value is written.

Each fully completed loop iteration contains ten indirect calls: five before the recurring byte store and five afterward. The first call receives the current shifted result and the retained selector shifted left by eighteen. Before the store, address one is read again, selecting the current destination.

The first recurring store writes the low byte obtained by logically shifting the pre-loop shifted value right by twenty-two. The operand supplying that recurring store is then explicitly set to zero. Later recurring stores consequently write zero.

New dependency results, shifted left by two, continue supplying call arguments. They do not replace the zeroed operand used by the recurring store. No termination condition or normal return is represented.

## Side effects

Direct effects include ordered byte, halfword, and word stores; global reads and assignments; indirect calls; and indefinite execution if the terminal loop continues completing.

The routine is not transactional. No rollback, cleanup, recovery, validation, or checked error result is represented. A fault or non-returning dependency can leave any already completed trace prefix visible.

Repeated writes, transient values, separate global reloads, and fixed-address reloads are part of that trace. Final memory equality alone does not establish equivalent behavior.

Dependency effects, concurrency safety, reentrancy, interrupt interactions, and memory preservation are **documented_only**.

## Dependencies

**F-unknown-001** denotes the unresolved indirect-call population. It is an opaque documentation grouping, not an assertion that every call targets one function.

Established interactions include:

- Entry-state-derived dispatch and destinations formed from embedded control-address operands.
- Zero through four explicit argument words shown at different sites.
- Primary 32-bit results, paired 32-bit result halves, and secondary register results.
- Forwarding, shifting, and address use without success checks.

Individual identities, complete argument lists, calling conventions, failure signaling, non-return behavior, ownership effects, and global preservation are **documented_only**. No explicit recursive invocation of F-fee7fcc42a5c is represented.

## Acceptance examples

These are conditional static requirements, not executed tests.

1. **Early count and order.** If all entry operations complete, the first stores target 2P and P. The subsequent 128P trace contains exactly four V writes followed by four zero writes, interleaved with eight 64P stores.

2. **Numerical scaling.** For P = 0x1000 without overflow, 2P, 64P, and 128P are 0x2000, 0x40000, and 0x80000—not neighboring halfwords.

3. **Distinct clear operands.** If the three G-clear reads yield 1, 2, and 3, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing the first read for all six is inconsistent.

4. **Captured versus fresh mutable value.** If a captured G-mutable read yields 3 and a dependency subsequently changes the global to 9, the capture-based left-shift-by-five store uses 96 under 32-bit arithmetic. A separately represented later global read may obtain 9.

5. **Retained selector.** If the third G-selector read yields 2 and calls later change it to 7, the subsequent scaled word read still targets numerical address 128.

6. **Fixed-address reloads.** If the three reached reads at 0x44 obtain different words, the two call arguments and later word store use their respective reads. No preservation assumption permits merging them.

7. **Byte selection.** An unsigned selector byte of 255 selects numerical address 272. A dependency changing that byte before a later clear may redirect the clear.

8. **Zero-address failure.** If address zero rejects halfword writes, the twelve-store burst cannot complete; no alternate destination or recovery is represented.

9. **Loop transition.** A nonzero extracted pre-loop byte may appear in the first recurring loop store. Subsequent recurring stores use zero while calls continue receiving newly derived arguments.

10. **Non-return.** If the loop is reached and every operation completes, continued execution is required. Returning normally is not an equivalent outcome.

## Uncertainties

The following remain **documented_only**:

- Application purpose and reliability of the represented function boundary.
- Complete ABI, implicit entry-state interpretation, and secondary-result conventions.
- Overflow, pointer conversion, alignment, endianness, and atomicity.
- Memory mapping, especially low-address accessibility.
- Whether storage is ordinary memory, externally observable memory, or overlapping global storage.
- Global widths, signedness not established by use, and alias relationships.
- Dependency identities, ownership, preservation, and error behavior.
- Behavior of omitted regions mentioned by annotations.
- Whether the terminal loop reflects intended machine execution.

These unknowns do not authorize suppressing accesses, merging reloads, replacing numerical scaling with array indexing, assuming global preservation, or adding a return path.

## Evidence

This contract uses only the supplied static body of F-fee7fcc42a5c. The prior draft, reviewer feedback, symbolic labels, and source annotations are not independent evidence.

The represented body supports the corrected early-store count, three G-clear reads, five G-reset assignments, two zero assignments and distinct reads of G-mutable, three G-selector reads, three fixed-address word reads, the separate derived-offset word read, and the unconditional terminal loop.

Annotations about removed regions and overlapping symbols identify possible limitations; their underlying claims have not been independently verified.

No dependency implementations, machine-instruction listing, ABI documentation, memory map, or runtime trace were supplied. No runtime tests have been performed.
