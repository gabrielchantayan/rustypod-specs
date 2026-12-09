<!-- Trusted provenance: F-9a0ea25ee9c5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9a0ea25ee9c5

## Purpose

F-9a0ea25ee9c5 performs an ordered chain of unresolved indirect invocations, derives integer values from their results, mutates memory through fixed and computed addresses, and ends with an unresolved four-argument indirect transfer.

The application-level purpose is **documented_only**. The supplied static representation does not establish parsing, formatting, serialization, initialization, or object management. Character-like constants do not establish text output.

This contract distinguishes:

- **Established static evidence:** represented argument relationships, access widths, memory effects, and ordering.
- **[INFERENCE]:** interpretations that require an execution-model assumption.
- **documented_only:** unresolved behavior that cannot safely become an unconditional requirement.

All progress statements are conditional on every preceding invocation, arithmetic operation, and memory access completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First input | 32 bits; interpretation unspecified | Forwarded unchanged as the first explicit argument of the initial invocation. |
| Second input | Signed 32-bit integer | Forwarded unchanged as the second explicit argument; its left shift by six supplies the third argument. |

Neither explicit input is directly dereferenced in the visible body. An unresolved dependency may nevertheless interpret either as an address or handle.

No explicit length, capacity, destination buffer, or status-output parameter is established.

### Implicit inputs and preconditions

Execution also depends on:

- Incoming continuation state used to compute the first target with displacement `0xFFE`.
- Embedded continuation-like values used to compute later targets with the same displacement.
- Primary and secondary results of unresolved invocations.
- Fixed-location storage.
- A globally loaded address used in the repeated-update region.
- Memory values that subsequently become addresses.

Successful completion therefore requires compatible invocation interfaces and accessible derived memory. No static guarantee establishes alignment, allocation extent, non-overlap, or validity of low addresses.

These requirements are conditional environmental preconditions, not checks performed by the function.

### Outputs and completion

The represented interface declares no return value. Observable outputs are dependency invocations and memory effects.

The final transfer receives four explicit 32-bit arguments:

1. `0x72`.
2. A word loaded late from offset `0x64` of a derived base.
3. A word saved earlier from offset `0x14` of another derived base.
4. A word loaded late from offset `0x74` of the base used for the second argument.

The exact relationships are detailed below. A return is represented after the transfer, but whether the target returns is **documented_only**. No success code, failure code, or completion flag is established.

## Behavior

### Ordering and execution structure

The body contains an invocation region, a direct-memory region, and a final indirect transfer. No explicit conditional branch or loop is represented.

This does not establish termination or bounded execution time. Dependencies may branch, block, fail, or not return. Arithmetic or memory operations may also prevent progress. No visible recovery branch bypasses such an event.

No explicit dependency invocation occurs between the beginning of direct-memory mutation and the final transfer. Memory-mapped storage may still have external effects.

### Invocation region

The initial invocation receives the first input, second input, and shifted second input, in that order.

Subsequent invocation arguments include:

- Individual 32-bit results.
- Low and high 32-bit portions of represented 64-bit results.
- Shifted or masked portions.
- Explicit zeros.
- Secondary result values with unresolved producing interfaces.
- Values retained across intervening invocations.

Calls with unused primary results remain observable operations. Calls with no explicit arguments are not established to be independent of implicit execution state.

The high half of a 64-bit result is selected by unsigned right shift by 32. Other extractions shift the combined result by 34, 36, or 44. These are integer bit selections, not memory accesses or evidence of byte order.

Frequent argument patterns combine a low result shifted left by eight with an unshifted high result. Masks select fields of various widths, including 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, 11, and one bit. These patterns establish bit manipulation, not an encoding format.

### Widths and arithmetic

The representation distinguishes 8-bit byte accesses, 16-bit halfword stores, 32-bit word accesses and integer values, and 64-bit combined invocation results.

Explicit unsigned byte reads widen to values from 0 through 255. Conversion to a stored byte retains the low eight bits. Halfword stores affect two bytes; word stores affect four. Their byte images depend on unresolved byte order.

Unsigned right shifts introduce zeros. Signed left shifts, multiplication, subtraction, and address scaling appear without range checks.

**[INFERENCE]:** Under a 32-bit bit-vector execution model, intermediate shifts, arithmetic, and address calculations retain the low 32 bits. This model must not be silently replaced with wider intermediates. The supplied representation does not establish portable signed-overflow semantics.

A late signed right shift uses a count derived from the low eight bits of an address-derived value. Signed-fill behavior and counts of 32 or greater are **documented_only**. No unconditional result is specified for those cases.

### Opening direct-memory effects

The last invocation before direct mutation supplies a represented 64-bit result. Its high half becomes a word-store base; its low half participates in a word-store address scaled by `0x100`.

The opening effects impose these constraints:

- A word store at offset `0x14` of the high-half-derived base precedes a byte write at offset `0x09` of another derived base.
- The scaled-address word store at offset `0x54` occurs between two writes to that byte.
- A word field at offset `0x14` of a further base is cleared before an unsigned byte read at its offset `0x05`.
- That byte is widened into a word at offset `0x34`.
- The cleared word is subsequently read, with another derived-base word store intervening between clear and read.
- Duplicate clears and duplicate byte writes at offset `0x15` remain represented effects.

Derived bases are not proven disjoint. Consequently, the later word read is not guaranteed to obtain zero.

### Access layout

Offsets describe accesses, not a proven object type or allocation:

| Relative offset | Represented accesses |
|---:|---|
| `0x01` | Byte write |
| `0x04` | Word reads; byte read in the transient-update sequence |
| `0x05` | Unsigned byte reads |
| `0x08`, `0x09`, `0x0D` | Byte writes |
| `0x10` | Byte and word writes |
| `0x11` | Byte writes |
| `0x14` | Word reads and writes |
| `0x15`, `0x19` | Byte writes |
| `0x20`, `0x24`, `0x34` | Word writes |
| `0x40` | Word read |
| `0x44`, `0x54` | Word reads and writes |
| `0x64` | Word reads |
| `0x74` | Word reads and writes |

Decimal offset 100 is `0x64`, not `0x74`.

A byte at `0x15` can overlap the word beginning at `0x14`. A word at `0x10` can overwrite preceding byte updates at `0x10` and `0x11`.

Some scaled values are complete addresses rather than offsets into an established object. Examples include byte stores at four times a loaded value, halfword stores at twice or eight times a value, and word stores through addresses loaded from other fields.

### Fixed-location effects before repetition

Fixed addresses are distinct from relative offsets, although computed accesses may alias them.

An unsigned byte read from absolute address `0x05` supplies a widened derived base. It precedes a byte write to absolute address `0x01`; the latter receives the low byte of a doubled derived value. Subsequent operations use the captured byte-derived base, not a fresh read from `0x05`.

For the remaining description, **saved anchor** means the word read from offset `0x54` of that byte-derived base before the field is overwritten.

Later, a word write to absolute address `0x54` stores twice the saved anchor. That write precedes the byte write to absolute address `0x15`, which receives the low byte of the doubled derived value used in this region. Intervening computed stores remain relevant if they overlap either fixed location.

Additional mutation includes repeated self-valued word stores, byte writes at `0x09`, `0x0D`, and `0x15`, and pointer-producing reads at `0x04`, `0x64`, and `0x74`. An offset-`0x05` byte is read more than once; later reads cannot be replaced by an earlier observation where intervening stores may alias it.

### Transient stores and repeated groups

Before the long repeated region, a loaded word determines:

- A **payload base**, equal to four times that word.
- A **companion base**, equal to twice that word.

The function writes `0x3A` as a byte at the payload base, as a halfword at eight times the loaded word, and as a word at payload-base offset `0x20`.

The **reduced scale** is four times the saved anchor minus `0x96`. The **working base** is four times that reduced scale. All these relationships remain subject to the arithmetic qualifications above.

At working-base offset `0x20`, word stores occur in this order: `0x20`, `0x2F`, a widened unsigned byte read from working-base offset `0x04`, and `0x20` again. The read occurs after the first two stores and before the final store.

The function then loads the **global base** from a global storage slot. This load precedes the word write of `0x20` to absolute address `0x60`, which precedes the first repeated group. The captured global base is used throughout these groups; no reload of that slot is represented.

Each repeated group interleaves four writes in this order:

| Position | Width and destination | Value |
|---:|---|---|
| 1 | Word at a scaled destination plus `0x54` | Payload base |
| 2 | Byte at global-base offset `0x19` | Low byte of working base |
| 3 | Byte at working-base offset `0x11` | Low byte of global base |
| 4 | Word at global-base offset `0x34` | Scaled destination base |

The first group uses **eight times the saved anchor** as its scaled destination base. Subsequent groups use **eight times the reduced scale**.

Thus both the offset-`0x54` destination and the offset-`0x34` stored value change after the first group. The offset-`0x34` writes are not a separate series after the other three writes: each completes its own group before the next group begins.

The exact repetition count is **documented_only** here. The established per-group order and first-group distinction must not be reduced to final-state assignments.

### Late fixed-location reads and captured values

After the repeated groups, the function reads a word at absolute address `0xA9` and retains it. It next reads a word from payload-base offset `0x74`, before writing a byte to absolute address `0x3A`.

The byte written to `0x3A` is the low-eight-bit result of eight times the low byte of the reduced scale plus `0x30`. This establishes a byte value, not a text-output operation.

The `0xA9` read and `0x3A` write precede subsequent word reads from companion-base offset `0x14` and working-base offset `0x04`. Those two values are saved before further mutation.

Following several derived byte writes and a self-valued word write at companion-base offset `0x54`, absolute address `0x67` receives the low byte of the previously captured word from `0xA9`.

Three later byte reads of `0x67` have separate roles:

- After a word read from companion-base offset `0x44`, a read of `0x67` supplies the byte written to absolute address `0x21`.
- After further derived updates, another read of `0x67` supplies a byte write at working-base offset `0x09`.
- Following intervening derived writes and a word read from working-base offset `0x54`, a third read of `0x67` supplies another byte write at working-base offset `0x09`.

These are fresh observations. They cannot be replaced by the low byte originally written to `0x67`: intervening computed writes may overlap fixed storage. Likewise, the captured word from `0xA9` remains a saved value even if its original memory changes.

### Final derived updates and transfer

The late region also:

- Stores the saved working-base offset-`0x04` word at global-base offset `0x74`.
- Reads a word from working-base offset `0x40` and writes it at working-base offset `0x10`, potentially overwriting earlier byte updates.
- Writes the captured `0xA9` word at working-base offset `0x44`, then later overwrites that field with a derived address.
- Restores companion-base offset `0x54` from the word previously saved at its offset `0x14`.
- Uses the low byte of the saved payload-base offset-`0x74` word for derived byte writes.

A word loaded from companion-base offset `0x04` supplies the **final source base**. A halfword store of `0x65` occurs at twice that base before the word load from final-source-base offset `0x64`.

A derived offset-`0x54` field then receives decimal 100. A word is read from final-source-base offset `0x74`, and another from companion-base offset `0x64`. Subsequent stores place the earlier final-source-base offset-`0x64` value into an offset-`0x54` field and write a word at twice that earlier value.

If all preceding operations complete, the final transfer receives:

1. `0x72`.
2. The saved word from final-source-base offset `0x64`.
3. The word saved from companion-base offset `0x14` before the late mutations.
4. The saved word from final-source-base offset `0x74`.

Intervening writes do not turn these saved values into fresh reads.

## Side effects

Explicit effects include byte, halfword, and word writes; fixed-location reads and writes; repeated and overlapping updates; and reads whose values determine later addresses.

Fixed-location word spans may overlap nearby byte storage. Neither fixed symbols nor descriptive bases establish independent objects.

Unresolved dependencies may modify globals, memory, devices, or external state. No preservation guarantee is available.

No resolved allocation or release operation establishes ownership. Argument passing does not prove transfer, borrowing duration, continued validity, or release responsibility. Stored address-like values do not establish ownership by their destinations.

No visible null, bounds, capacity, or alignment checks precede the accesses. No explicit error return, rollback, cleanup path, transaction boundary, or retry policy is established. Failure may occur after partial effects.

## Dependencies

The supplied dependency mapping identifies only F-9a0ea25ee9c5. It provides no opaque IDs for the indirect targets. No dependency IDs are invented.

The initial continuation-relative target, subsequent computed invocation targets, and final transfer target remain unresolved. Their argument meanings, calling conventions, secondary results, memory ownership, global preservation, error behavior, and termination behavior are **documented_only**.

Different represented target expressions are not proof of distinct functions.

## Acceptance examples

These examples are conditional static requirements, not executed tests.

### Initial arguments

With second input 3 and a compatible initial target, the first invocation receives the unchanged first input, 3, and 192. This case requires no overflow assumption.

### Zero inputs

With both explicit inputs zero, the initial invocation receives three zeros. Zero inputs do not select a visible early-return branch. Any later operation is reached only if every preceding invocation, arithmetic operation, and memory access completes.

### Unsigned widening

If an explicit unsigned byte read obtains `0xFF`, its widened word value is 255, not −1. Byte order affects the stored image, not that numeric value.

### Aliasing after a clear

If an intervening derived store overlaps a cleared word, the later read uses the memory state at its actual read point. Acceptance must not assume the clear remains effective.

### Repeated-group order

For accessible, distinguishable destinations, the first repeated group writes the payload to offset `0x54` of eight times the saved anchor, performs the two byte updates, and then stores that scaled base at global-base offset `0x34`.

The next group uses eight times the reduced scale for both its destination base and final stored value. A trace that postpones all offset-`0x34` writes until the end does not match.

### Fixed reads are not cached

Suppose the low byte captured from `0xA9` is `0x12`, but an intervening derived write changes absolute `0x67` to `0x34` before the read supplying `0x21`. The write to `0x21` must use `0x34`.

The two later reads supplying derived offset-`0x09` stores independently observe their respective read points.

### Transient values

In an environment observing individual stores, working-base offset `0x20` must expose the represented sequence `0x20`, `0x2F`, the widened byte value, and `0x20`. Matching only the final value is insufficient.

### Conditional arithmetic

Under the 32-bit bit-vector interpretation, two successive left shifts by 28 erase all bits. Retaining a wider intermediate would not match that interpretation. This does not establish signed-overflow semantics for every environment.

### Final transfer

If every preceding operation completes, the four final arguments must follow the saved-value relationships above. Acceptance does not require a return, success result, or unchanged memory after the target executes.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid input domains.
- Indirect-target identities and interfaces.
- Reliability of reconstructed control flow and types.
- Producing interfaces for secondary results.
- Byte order, alignment rules, atomicity, and concurrency behavior.
- Signed overflow, address wrapping, and oversized shift counts.
- Validity and device meaning of fixed low addresses.
- Allocation boundaries, ownership, and lifetime.
- Exact repeated-group count.
- Failure signaling and final-transfer termination.

**[INFERENCE]:** Repeated offsets may describe structured mutable state. This does not establish object types, list relationships, or ownership rules.

## Evidence

This contract derives from static inspection of the supplied representation, not from prior prose, reviewer assertions, comments, or warnings treated as authoritative.

The represented operations establish the initial argument relationship, result splitting, mixed-width accesses, fixed-location ordering, interleaved repeated groups with a distinct first scaled base, separate reads of `0x67`, and final saved-value argument relationships.

No dependency bodies, implementation environment, or execution traces were accessed. No runtime tests were performed. Exact invocation-chain and repetition-count trace equivalence remains outside the established detail of this document.
