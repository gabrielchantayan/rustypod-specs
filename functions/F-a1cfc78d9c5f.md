<!-- Trusted provenance: F-a1cfc78d9c5f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a1cfc78d9c5f

## Purpose

F-a1cfc78d9c5f combines an unsigned input word with results from an ordered sequence of unresolved indirect invocations, then performs interdependent, mixed-width memory mutations and a final four-argument indirect transfer.

The supplied static representation does not establish an application-level purpose. Repeated offsets do not establish a conventional object layout, and character-like constants do not establish text formatting or a protocol.

This contract separates:

- **Established static evidence:** represented dataflow, access widths, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved platform, dependency, or recovery behavior.

All described effects are conditional on execution reaching them. The representation does not prove that the entire path executes successfully.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit value use appears. |
| Second argument | 32 bits | No explicit value use appears. |
| Third argument | Unsigned 32 bits | Supplies masked and shifted arguments to early indirect invocations. |

No pointer, size, ownership, or validation semantics are established for the first two arguments. Their absence from explicit expressions does not establish independence from the underlying calling convention.

The third argument has no visible range check, sentinel check, or zero-input bypass.

### Implicit inputs

Execution also consumes:

- Entry continuation state used to derive the first indirect target.
- Unresolved indirect targets and their primary and secondary results.
- Existing contents of computed and fixed memory locations.
- A 32-bit global value read at 0x087FBBBC during direct mutation.
- Platform arithmetic, shift, addressing, alignment, and byte-order rules.

The global read is a late input, not an entry-time snapshot.

### Outputs and completion

No return value is declared. Observable outputs are indirect invocations, memory accesses, and the final indirect transfer.

The final transfer receives four represented 32-bit arguments:

1. Constant 0x72.
2. A word loaded at offset 0x64 from a base obtained by a late word read at offset 4.
3. An earlier captured word from a computed address at offset 0x14.
4. A later captured word at offset 0x74 from the same base used for the second argument.

The fourth argument is not the earlier fixed-location capture at 0xA9. The second argument is not replaced by a subsequent reload after the final mutations.

A return is represented after the transfer. Whether its unresolved target returns, and whether ordinary completion is possible, remain **documented_only**. No status code or error-reporting convention is established.

### Preconditions and ownership

No visible guards establish callable targets, valid addresses, suitable alignment, or sufficient object extents. Successful execution requires those conditions for every reached operation.

No explicit allocation, release, ownership transfer, or lifetime extension is established. Unknown dependencies may affect ownership, memory validity, or global state; none is assumed to preserve them.

## Behavior

### Indirect execution and input transformation

The visible body contains a long, ordered indirect-invocation sequence without an explicit loop, conditional branch, retry, or early return. This describes the supplied representation, not the internal behavior of its dependencies.

The first target depends on entry continuation state plus displacement 0xFFE. Most following targets use embedded continuation-like values with that displacement. These calculations do not resolve dependency identities.

Calls with unused primary results remain observable. They may change memory, supply secondary results, fail, or not return. Likewise, an invocation with no displayed arguments is not established to have no machine-level inputs.

For the unsigned third argument, the following input-derived quantities are established:

| Quantity | Maximum |
|---|---:|
| Lowest 22 bits shifted left by eight | 0x3FFFFF00 |
| Logical right shift by three, termed the **reduced input** | 0x1FFFFFFF |
| Reduced input logically shifted right by two | 0x07FFFFFF |
| Reduced input logically shifted right by three | 0x03FFFFFF |
| Lowest 22 bits of reduced input shifted left by eight | 0x3FFFFF00 |

The initial masked quantity is paired with a dependency result shifted left by 15. Subsequent invocations receive a shifted lower result word, an upper result word, and the reduced input. Later calls consume its further right shifts and masked form.

The reduction is local. No caller-visible argument writeback appears.

### Dependency-result arithmetic

Later calls consume transformed primary and secondary dependency results. Established transformations include:

- 32-bit left shifts and unsigned logical right shifts.
- Lower-word and upper-word extraction from represented 64-bit results.
- Unsigned 64-bit shifts by 34, 36, and 44 before narrowing.
- Masks selecting low portions of words.
- Repeated use of one transformed value in multiple argument positions.
- Explicit zero arguments and chains originating in zero.

Extracted lower and upper words are numerical portions of a 64-bit result; they do not establish memory byte order.

The representation mixes signed and unsigned 32-bit arithmetic. Unsigned results have the corresponding 32-bit range; signed overflowing multiplication or left shifts do not acquire a portable wrapping rule merely because they are used in address calculations. Where needed below, a **32-bit bit-pattern model** means retaining the low 32 bits. That model is conditional, not an established executable-language guarantee.

Secondary machine-result values have incomplete interfaces. They cannot be replaced with zero or identified with a primary result without additional evidence.

### Entry into direct mutation

After the last represented dependency result, no further indirect invocation appears until the final transfer.

The following descriptive quantities identify dataflow, not validated pointers:

- **High-positioned base:** a dependency result multiplied by 0x02000000.
- **Shifted result base:** another dependency result shifted left by 25.
- **Selector:** a dependency result shifted left by eight, masked by 0x7FFF, then logically shifted right by six.
- **Doubled selector:** twice that selector.
- **Final pair:** the last represented 64-bit dependency result.

Under the bit-pattern model, the selector is a multiple of four from 0 through 508; the doubled selector is a multiple of eight from 0 through 1016. Neither range establishes valid memory.

Opening effects include a word store of the shifted result base through the final pair’s upper word at offset 0x14, and two distinct byte stores at shifted result base plus 9. The first byte comes from the upper result word; the second comes from the shifted result base. Between those byte stores, a word store places the high-positioned base at an address formed from the final pair’s lower word multiplied by 256, plus 0x54.

The high-positioned base’s offset-0x14 word is then cleared. A byte read at its offset 5 occurs before a clear of the doubled selector’s offset-0x14 word and a word store of that widened byte at high-positioned base plus 0x34.

A fresh word read follows at high-positioned base plus 0x14. Another clear at doubled selector plus 0x14 precedes two separate byte stores of that captured word’s low byte at doubled selector plus 0x15.

These repeated and overlapping accesses are not a single final-state update.

### Interdependent accesses and fixed-location ordering

The next region derives addresses from newly read memory as well as dependency results. Its fixed-location accesses participate in the same ordering as computed accesses.

The fixed-location read at **0x05 occurs after the two opening byte stores at doubled selector plus 0x15 and before the byte write at 0x01**. Its widened value supplies a computed base used at offsets 0x15 and 0x54. The 0x01 byte store contains the doubled selector’s low byte.

Before the word read at that new base plus 0x54, execution performs the computed offset-0x15 byte store, a byte store at high-positioned base plus 0x11, a word store through the earlier captured word at offset 0x54, and a zero-byte store at high-positioned base plus 0x11. Thus neither the 0x05 read nor the later offset-0x54 read can be moved ahead of all surrounding mutations.

Call the word captured from the 0x05-derived base plus 0x54 the **pivot word**. Its source is subsequently overwritten with the earlier captured word. The pivot remains a captured value.

Further effects include:

- Offset-0x74 word reads supplying additional bases.
- Word stores at offsets 0x24 and 0x54.
- Repeated byte stores at offset 9.
- Writes through doubled selector plus 0x14.
- Two reads from doubled selector plus 0x74 within one represented expression; equality or read coalescing is not guaranteed.

The **32-bit fixed-location write at 0x54 stores the pivot word shifted left by one**. It occurs after an offset-0x14 store derived from a dependency result, but before two further pivot-word stores at doubled selector plus 0x14, two byte stores there at offset 0x15, and the fixed byte write at **0x15**. That fixed byte contains the doubled selector’s low byte.

The 0x54 word write therefore precedes later computed mutations and the 0x15 byte write. Aliasing or observable memory behavior may make this ordering significant.

Subsequent address chains use four and eight times the pivot word, doubled loaded words, byte reads at offset 5, and word reads at offsets 4, 0x44, 0x64, and 0x74. The same offset-5 byte location is read more than once with intervening mutations. Those are fresh reads.

Address-like values are sometimes stored through themselves at an offset, or narrowed to a byte. These operations do not establish self-links, object types, or pointer serialization.

### Constant writes and late global capture

A later chain produces a word termed the **chain word**. It is loaded at offset 0x74 using a freshly read byte as the base. Twice this chain word becomes the **double-chain base**, used throughout final mutation.

The constant 0x3A is stored with three different widths: a byte at four times the chain word, a halfword at eight times the chain word, and a word at four times the chain word plus 0x20.

The four-times-pivot quantity is reduced by 0x96 to form the **adjusted quantity**. Four times the adjusted quantity forms the **adjusted base**. At adjusted base plus 0x20, four word stores occur in order: 0x20, 0x2F, a widened byte freshly read from adjusted base plus 4, and 0x20.

**After the last of those stores, a 32-bit read at 0x087FBBBC captures the global base. Only after that read does the fixed 32-bit write of 0x20 at 0x60 occur.**

The captured global value supplies both addresses and byte values throughout the repeated-write region. It is not reread for each group. A later mutation of the global’s storage does not retroactively change this captured value.

### Repeated-write region

Each represented group has four ordered stores:

| Position within group | Effect |
|---|---|
| First | Word store at a scaled source plus 0x54, containing four times the chain word |
| Second | Byte store at captured global base plus 0x19, containing the adjusted base’s low byte |
| Third | Byte store at adjusted base plus 0x11, containing the captured global base’s low byte |
| Fourth | Word store at captured global base plus 0x34, containing the scaled source |

The first group’s scaled source is eight times the pivot word. Following groups use eight times the adjusted quantity.

These are explicit repeated occurrences, not an established runtime loop. Their reads and writes cannot be reduced to final memory contents where access multiplicity is observable. The exact counted expansion remains **documented_only** in this contract; this does not authorize an arbitrary group count or a single-store replacement.

### Final interleaving and fresh byte reads

The final region is not a capture phase followed by a mutation phase.

First, a word is captured at fixed address **0xA9**, followed by a word read at **four times the chain word plus 0x74**. Then the fixed byte at **0x3A** is written with the low byte of eight times the adjusted quantity plus 0x30.

**Only after the 0x3A write** are words captured at double-chain base plus **0x14** and adjusted base plus **4**, in that order. The former supplies the final transfer’s third argument. The latter is used by later memory stores. Both reads may observe effects of the preceding 0x3A write if their accesses overlap it.

Further mutations place bytes at double-chain base plus 0x0D, adjusted base plus 8, 0x0D, and 9, followed by a word store at double-chain base plus 0x54. The byte at adjusted base plus 8 is 0x6C.

The captured 0xA9 word’s low byte is then written to **0x67**. This starts a distinct memory-mediated sequence:

- A word read at double-chain base plus 0x44 intervenes before a **fresh byte read of 0x67** supplies the write to **0x21**.
- After additional byte and word writes, a word read at adjusted base plus 0x40, and further mutations, another **fresh byte read of 0x67** supplies a byte store at adjusted base plus 9.
- More mutations and a word read at adjusted base plus 0x54 intervene before a third **fresh byte read of 0x67** supplies another byte store at adjusted base plus 9.

The three reads are not interchangeable with the originally captured byte. Aliasing, external mutation, or device behavior may make their values differ.

Other final effects include a signed right-shift-derived byte at double-chain base plus 1. Its shift count is the adjusted base’s low byte, not an established five-bit masked count. Negative signed operands and counts outside 0–31 remain **documented_only**.

A later word read at adjusted base plus 0x14 supplies a byte store through another loaded base. Another read, at double-chain base plus 4, supplies the **terminal base**. A halfword 0x65 is written at twice that terminal base before the word read at terminal base plus 0x64 that supplies the final transfer’s second argument.

Intervening effects include a byte store at offset 0x11 and a word store of decimal 100 at offset 0x54 through another loaded base. The word read at terminal base plus 0x74 then supplies the fourth argument. Additional reads and stores occur before the transfer, including a word store at twice the captured second argument. No final-argument reload is shown.

## Side effects

### Widths, layout, and overlap

| Access category | Established treatment |
|---|---|
| Explicit byte read | Unsigned when widened from a represented byte |
| Byte store | Low eight bits |
| Halfword store | 16 bits |
| Word read or store | 32 bits |
| Dependency pair | Represented 64-bit result, numerically divided into words |

Offsets identify access locations, not fields of a validated structure. No object sizes, disjointness guarantees, alignment guarantees, or memory byte order are established.

Fixed-location effects include the read at 0x05; byte stores at 0x01, 0x15, 0x21, 0x3A, and 0x67; word stores at 0x54 and 0x60; the word read at 0xA9; and the word read at 0x087FBBBC. The later 0x67 accesses include three distinct reads.

Computed accesses may overlap fixed locations or one another. Clears do not justify replacing later reads with zero unless intervening aliases and external changes are excluded. Likewise, repeated loads cannot generally be replaced with captured values.

### State and failure

Purity, idempotence, reentrancy, thread safety, and atomicity are not established. No locking, rollback, restoration, or transactional error handling appears.

An access fault or nonreturning dependency may leave earlier effects intact. Whether low-address accesses execute on a real target, and their device or ordinary-storage semantics, remain **documented_only**.

## Dependencies

The only mapped opaque function ID supplied is F-a1cfc78d9c5f. No opaque IDs are available for its invoked targets; assigning identities would fabricate evidence.

| Dependency category | Established role | Unresolved contract |
|---|---|---|
| Entry-state-derived target | Starts indirect execution | Inputs, outputs, identity, effects |
| Ordered indirect targets | Consume transformed words and supply primary or secondary results | Interfaces, global mutation, ownership, failure |
| Final indirect target | Receives four words beginning with 0x72 | Interpretation, effects, return behavior |

No unknown target is assumed to preserve globals, maintain address validity, or retain or release memory.

## Acceptance examples

These are conditional static examples, not executed tests.

### Unsigned input boundaries

For third argument 7, the reduced input is zero, but the initial masked-and-shifted quantity is 0x700. For 8, they are one and 0x800. Discarding the lowest three bits before every early transformation would change behavior.

For 0xFFFFFFFF, the initial masked quantity is 0x3FFFFF00. The reduced input is 0x1FFFFFFF; its further right shifts by two and three are 0x07FFFFFF and 0x03FFFFFF.

### Selector range

Under the bit-pattern model, a selector-producing result whose low seven bits are 0x7F yields selector 508 and doubled selector 1016. This proves an arithmetic bound, not address validity.

### Late global value

If the 0x087FBBBC read yields a particular word, the repeated groups use that captured word as their global base and as the source of their global-derived byte. Reading the global at entry, after the 0x60 store, or once per group would not preserve the represented dependency.

### Fixed-location ordering

An observable trace must place the 0x05 read before the 0x01 byte write. It must also place the 0x54 word write before the later doubled-selector mutations and fixed 0x15 byte write. Merely reproducing final contents is insufficient.

### Interleaved capture

If double-chain base is 0x26, its offset-0x14 word begins at 0x3A. Subject to valid accesses, that capture occurs after the fixed byte write at 0x3A and must observe memory accordingly. The earlier 0xA9 and computed offset-0x74 captures occur before that byte write.

### Fresh 0x67 reads

If observable memory changes 0x67 between its write and subsequent reads, the 0x21 store and later computed byte stores use their respective fresh read results. Substituting the original captured low byte is not equivalent.

### Interrupted execution

If an intermediate dependency does not return, later direct mutations and the final transfer need not occur. Earlier completed effects need not be undone.

## Uncertainties

The following remain **documented_only**:

- Application purpose and completeness of represented control flow.
- Dependency identities, complete calling interfaces, and secondary-result provenance.
- Real-target executability of low-memory accesses.
- Platform alignment, byte order, address ranges, and wrap behavior.
- Signed overflow, signed shifts, and out-of-range shift counts.
- The undeclared fixed 0x05 symbol’s exact underlying type beyond its represented widening use.
- Exact counted expansion of the repeated-write region.
- External mutation, device access behavior, ownership, and lifetime.
- Final target identity, return behavior, and error reporting.

Character-like constants provide only weak inferred intent; no formatting requirements follow.

## Evidence

This contract derives from the supplied static representation, not from the prior draft’s assertions, comments, or reviewer interpretations.

The representation establishes unsigned input reductions, ordered indirect execution, mixed-width memory access, the late 0x087FBBBC global capture, fixed-location ordering, interleaved final captures, three fresh 0x67 reads, and the final four-argument transfer.

No runtime tests, tracing, compilation, or independent implementation access have been performed. Static evidence alone does not supply the dependency and platform contracts needed for a complete executable replacement.
