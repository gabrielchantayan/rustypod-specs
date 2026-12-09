<!-- Trusted provenance: F-eb970c32f7eb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eb970c32f7eb

## Purpose

F-eb970c32f7eb invokes a long sequence of unresolved indirect dependencies, transforms selected machine results, modifies interconnected memory locations using mixed-width accesses, and finishes with an unresolved indirect transfer.

**Established static evidence:** the supplied representation exposes no explicit parameters or result. Execution depends on incoming machine state, dependency results, fixed-address state, and calculated memory addresses. No explicit validation, recovery, or rollback path is visible.

**Inferred intent:** shifts, masks, and recurring offsets suggest manipulation of packed or interconnected state. No application, protocol, object model, or character-output purpose is established.

This contract describes the supplied static representation, not a validated executable interface. Recovered types, comments, and control-transfer annotations are not independent evidence of runtime behavior.

## Interface

### Inputs and outputs

The apparent interface has no explicit arguments. Its implicit inputs include:

- An incoming machine value initially shifted left by five bits.
- Incoming continuation state used to calculate the first indirect target.
- Primary and secondary machine results from indirect invocations.
- Existing bytes and words at calculated addresses and fixed addresses.
- A stored base value fetched before the repeated-update region.
- An unresolved final transfer target.

Absence of explicit arguments does not imply independence from caller state.

No explicit return value or success status is constructed. Observable effects comprise ordered dependency invocations, memory reads and writes, fixed-state changes, and a final transfer with four visible arguments. The representation ends with a return after that transfer; actual return behavior is **documented_only**.

### Widths and layout

| Quantity | Represented width or treatment |
|---|---|
| Byte | 8 bits |
| Halfword | 16 bits |
| Word | 32 bits |
| Most arithmetic and address components | 32 bits |
| Selected combined dependency results | 64 bits |
| Low/high combined-result components | 32 bits each |

Byte stores retain the low eight bits. Explicit byte-to-word conversions zero-extend. Halfword constants occupy 16 bits, not a byte store followed by an implied neighboring write.

Logical extraction of a combined result does not establish the memory byte order of a stored 64-bit value. Endianness, alignment, atomicity, actual address width, and calling convention remain **documented_only**.

Offsets identify access locations relative to particular calculated bases. They do not establish structure members, allocation boundaries, or distinct objects. Different bases, fixed addresses, and accesses of different widths may overlap.

### Preconditions and failures

Every reached indirect target must be executable, and every reached memory access must be valid at its width. Dependencies must return for subsequent operations to execute.

No visible check enforces these conditions. Zero address components and low-memory destinations are not rejected. Fault handling, exceptions, blocking, and dependency failure conventions are **documented_only**. Earlier side effects need not be reversed if execution stops.

## Behavior

### Indirect invocation phase

The first indirect target is formed from incoming continuation state plus `0xFFE`. Later targets use embedded continuation-like values plus the same displacement. This establishes target arithmetic, not a dispatch-table lookup or known API.

The invocation chain is represented as straight-line execution. It includes calls with no explicit arguments, calls whose primary result is unused, and calls consuming up to four visible arguments. Their positions remain significant: an unused result does not make a call removable, and an empty visible argument list does not establish cleared argument registers.

Argument construction includes:

- Left-shifted low result components, commonly by eight or fourteen bits.
- High components passed unchanged, shifted, or masked.
- Unsigned right shifts and masked selections of narrower bit fields.
- Explicit zero arguments.
- The same transformed value supplied in multiple positions.
- Values retained across intervening invocations.
- Secondary machine-result state without a complete producer interface.

No dependency contract establishes preservation of memory, globals, ownership, or secondary result state. A replacement cannot assume those properties merely because the representation does not show an explicit result assignment.

### Arithmetic boundaries

Many operations use signed-looking 32-bit values in left shifts or multiplications that may exceed the signed range. Unbounded mathematical arithmetic is not established.

Modulo-\(2^{32}\) bit-vector arithmetic is a useful **conditional interpretation**, not a verified machine contract. Under that interpretation:

- Two successive left shifts by 28 bits produce zero.
- A value already shifted left by fourteen bits becomes zero after another left shift by 23 bits.
- Intermediate truncation matters when a later right shift follows an earlier left shift.

These deductions do not eliminate intervening dependency calls.

Unsigned extraction of a 64-bit result by 34, 36, or 44 bits corresponds to shifting its high 32-bit component logically right by two, four, or twelve bits. These are not oversized shifts of a 32-bit operand.

A late variable right shift takes its count from the low byte of an address-derived value. Behavior for counts outside 0–31, and right shifts of negative signed values, remains **documented_only**. No masking of that count to five bits is established.

### Entry into direct memory updates

Near the invocation phase’s end, the routine retains several address-like values: a result shifted left by 25 bits, another multiplied by \(2^{25}\), a result shifted left by eight bits, and the components of a final combined result.

Another compact component is formed by shifting a result left by eight, retaining bits selected by `0x7FFF`, and shifting right by six. Under the 32-bit bit-vector interpretation, it ranges from zero through `0x1FC` in multiples of four. Its doubled base ranges through `0x3F8` in multiples of eight. These bounds prevent assuming that all calculated bases are conventional heap addresses.

The initial write cluster preserves these ordering constraints:

- A word at the final high component’s offset `0x14` receives the retained 25-bit-shifted value.
- An offset-nine byte through that shift-derived base receives the high component’s low byte.
- A word at offset `0x54` through the final low component multiplied by 256 receives the separately scaled base.
- The same offset-nine byte is written again, now from the retained shift-derived value.
- The separately scaled base’s offset `0x14` is cleared before its offset-five byte is read.
- The compact doubled base’s offset `0x14` is cleared before the fetched byte is zero-extended into the separately scaled base’s offset `0x34`.
- A subsequent word read of the separately scaled base’s offset `0x14` precedes another clear of the compact doubled base’s offset `0x14`.

Repeated writes and intervening reads are distinct represented events. Aliasing or externally observable memory can make them significant.

### Early fixed-state ordering and interconnected updates

After that cluster, two consecutive byte stores target offset `0x15` of the compact doubled base. Both contain the low byte of the word just fetched from the separately scaled base’s offset `0x14`.

**Only after those two stores** does execution read the fixed byte at `0x05`. That byte is zero-extended and subsequently used as a base. The fixed byte write at `0x01`, containing the compact doubled base’s low byte, follows the `0x05` read. Therefore, the fixed read is neither an entry-state snapshot nor a read after the `0x01` update.

Further updates follow words through offsets `0x54` and `0x74`, write self-references and scaled values, and repeatedly replace bytes and words. One assignment reads the same offset-`0x74` location both to derive a destination and to supply the stored word. The expression does not independently establish the relative evaluation order of those two reads.

The fixed word write at `0x54` occurs between an offset-`0x14` write of a shifted value and subsequent offset-`0x14` writes of a fetched word. It contains twice that fetched word. Later, another pair of consecutive offset-`0x15` byte stores precedes the fixed byte write at `0x15`.

Subsequent chains include byte reads at offset five whose zero-extended results become bases for word reads at offset `0x74`. Other word reads through offsets `0x04` and `0x64` supply additional bases. None of these fetched values is established as a validated pointer.

The visible relative-offset footprint is:

| Offset | Observed access forms |
|---|---|
| `0x01` | Byte write |
| `0x04` | Byte read and word read |
| `0x05` | Byte read |
| `0x08`, `0x09`, `0x0D` | Byte write |
| `0x10` | Byte write and word write |
| `0x11`, `0x15`, `0x19` | Byte write |
| `0x14` | Word read and write |
| `0x20`, `0x24`, `0x34` | Word write |
| `0x40` | Word read |
| `0x44`, `0x54` | Word read and write |
| `0x64` | Word read |
| `0x74` | Word read and write |

In particular, offset `0x04` is not exclusively word-sized: its byte read supplies the constant-write cluster described next.

### Constant writes and repeated updates

A later cluster writes `0x3A` as a byte through a four-times-fetched base, as a halfword through an eight-times-fetched base, and as a word at offset `0x20` through the four-times-fetched base. These are separate destinations and widths.

A retained base is adjusted by subtracting `0x96`. Four times that adjusted value becomes the base for successive offset-`0x20` word writes of `0x20`, `0x2F`, a zero-extended byte read from offset `0x04`, and `0x20`. The byte read occurs between the second and third stores. Its value cannot be assumed to predate earlier overlapping writes.

The stored base is then read **before** the fixed word at `0x60` is written with `0x20`. If those locations overlap, the retained base comes from the read before that write, not from a reload afterward.

The repeated region combines four recurring effects:

- Writing the low byte of the four-times-adjusted address at the stored base’s offset `0x19`.
- Writing the stored base’s low byte at the four-times-adjusted base’s offset `0x11`.
- Writing a scaled address-like word at the stored base’s offset `0x34`.
- Writing a retained word through a scaled destination at offset `0x54`.

The first pass uses a scale from before the subtraction for selected updates; later passes use the adjusted scale. The region is not one uniformly idempotent operation. Its ending also does not justify assuming a complete additional four-effect group.

Repetition is explicit in the representation, not a visible data-dependent loop. Exact multiplicity is **documented_only** in this contract; no compressed final-state equivalence is asserted.

### Final fixed-state reads and cross-offset copy

For this phase, three descriptive bases distinguish access roles without asserting object identity:

- **Adjusted-address base:** four times the value remaining after subtraction of `0x96`.
- **Retained doubled base:** twice a word obtained earlier through an offset-`0x74` chain.
- **Stored base:** the value read before the fixed `0x60` write.

After the repeated region, the fixed word at `0xA9` is read and retained. A word at offset `0x74` of an earlier four-times-fetched base is read next. Both reads precede the fixed byte write at `0x3A`.

That `0x3A` write contains the low byte of eight times the adjusted value plus `0x30`. The saved word at offset `0x14` of the retained doubled base and the saved word at offset `0x04` of the adjusted-address base are read **after** this fixed write. They are not all snapshots taken before any intervening mutation. If either word overlaps `0x3A`, its read reflects the preceding write according to target byte order.

The saved offset-`0x14` word is later written to offset `0x54` of the retained doubled base. This is a **cross-offset copy**, not restoration of a value previously read from offset `0x54`. The same saved offset-`0x14` word also supplies the final transfer’s third argument.

### Final updates and three separate `0x67` reads

The routine writes retained low bytes at offset `0x0D` of the retained doubled base and at offsets `0x0D` and nine of the adjusted-address base. It writes `0x6C` at the adjusted-address base’s offset eight and establishes a word self-reference at the retained doubled base’s offset `0x54`.

The fixed byte at `0x67` then receives the low eight bits of the **saved word read from `0xA9`**. This is truncation of that saved word, not a new read from `0xA9`.

There are three subsequent, distinct fixed-byte reads from `0x67`:

1. After a word read at the retained doubled base’s offset `0x44`, the first `0x67` read supplies the fixed byte write at `0x21`.
2. Later calculated updates precede the second `0x67` read, which supplies an offset-nine byte write at the adjusted-address base.
3. Additional calculated updates and a word read at the adjusted-address base’s offset `0x54` precede the third `0x67` read, which supplies a separate offset-nine byte write there.

These reads are not copies of one cached byte. Intervening calculated writes may alias `0x67`, so all three may obtain different values.

Between the first and second reads, the routine writes a low byte at the adjusted-address base’s offset `0x10`, writes the fetched offset-`0x44` word to the stored base’s offset `0x54`, and writes a variable-shift-derived byte at the retained doubled base’s offset one. The stored base’s offset `0x54` is then replaced with the adjusted-address base.

A word fetched from the adjusted-address base’s offset `0x40` is written at its offset `0x10`, potentially overlapping the earlier byte write. The saved offset-`0x04` word is written at the stored base’s offset `0x74`, and its offset `0x44` receives the retained doubled base.

Between the second and third `0x67` reads, execution writes a retained byte at the retained doubled base’s offset nine, writes the saved `0xA9` word at the adjusted-address base’s offset `0x44`, and fetches the adjusted-address base’s offset-`0x54` word.

After the third read and its store, further mutations include:

- Low-byte copies derived from the saved offset-`0x74` word.
- The cross-offset `0x14`-to-`0x54` copy described above.
- A word read at the adjusted-address base’s offset `0x14`.
- Replacement of its offset-nine byte and offset-`0x44` word.
- A halfword `0x65` through twice a freshly fetched base.
- A word value 100 at offset `0x54` of another fetched base.
- Further offset-`0x64` and offset-`0x74` reads, an offset-nine byte write, an offset-`0x54` word write, and a final word write through twice a fetched value.

The final unresolved transfer receives, in order, `0x72`, a retained word fetched through offset `0x64`, the saved word from the retained doubled base’s offset `0x14`, and a retained word fetched through offset `0x74`. These are retained values, not necessarily the contents of those locations at transfer time.

## Side effects

Direct effects include mixed-width calculated-memory updates and fixed-state accesses at `0x01`, `0x05`, `0x15`, `0x21`, `0x3A`, `0x54`, `0x60`, `0x67`, and `0xA9`. Their meaningful ordering is specified above; this inventory is not permission to reorder them.

No direct allocation or release operation is identified. Dependencies may nevertheless allocate, release, retain, or transfer resources. Ownership, borrowing, reference counting, and lifetime rules are **documented_only**.

No transaction, synchronization, bounds check, rollback, or fault handler is visible. Reentrancy, thread safety, and interrupt safety are not established.

Repeated stores must not be collapsed solely because their destinations and supplied values appear equal. Equivalence requires additional assumptions about aliasing, faults, volatility, and external observation.

## Dependencies

The supplied map identifies only F-eb970c32f7eb. It assigns no opaque function IDs to the indirect targets or final transfer. Those dependencies therefore remain **unresolved; documented_only**. No invented API names or function identities are assigned here.

Missing dependency contracts include target identity, calling convention, primary and secondary result production, global preservation, memory effects, ownership effects, errors, blocking, and non-return behavior.

No unresolved invocation is established as recursion or as another invocation of F-eb970c32f7eb.

## Acceptance examples

These are conditional static deductions, not executed tests.

### Width and widening

A byte store supplied with `0x123456AB` writes `0xAB`. An explicitly widened byte read of `0xFE` supplies `0x000000FE` to a word assignment, not `0xFFFFFFFE`.

This applies to the offset-`0x04` byte read between the `0x2F` and byte-derived offset-`0x20` word writes.

### Combined-result extraction

For a combined result whose high component is `0x80000000`, unsigned extraction by 36 bits produces `0x08000000`. A 32-bit shift by 36 is not an equivalent interpretation.

### Cross-offset copy

If the post-`0x3A` read at the retained doubled base’s offset `0x14` yields `0x11223344`, the later cross-offset store supplies `0x11223344` at offset `0x54`, regardless of that destination’s earlier value. The final transfer’s third argument uses the saved word.

### Distinct fixed-byte reloads

If the saved `0xA9` word is `0x123456AB`, the fixed `0x67` write supplies `0xAB`. If no intervening effect changes that byte, its three later reads obtain `0xAB`.

If calculated writes instead change `0x67` between those reads, the `0x21` store and two later offset-nine stores use their respective newly read bytes. Reusing one cached value would not preserve this behavior.

### Aliasing across the `0x3A` write

If a saved word read overlaps fixed address `0x3A`, it reflects the fixed byte write that precedes it. Assuming its entry-state value is incorrect. The exact changed word depends on endianness and overlap position.

### Ordering, faults, and non-return

An observer of the constant-write destination may distinguish `0x20`, `0x2F`, the widened byte, and `0x20`. A final-store-only implementation is not established as equivalent.

If a dependency never returns, later effects need not execute. If a calculated access faults in low memory, no graceful error result or reversal of earlier effects is required by the visible representation.

## Uncertainties

The following remain **documented_only**:

- Application purpose and validity of the apparent entry point.
- Complete indirect-call trace contracts and target identities.
- Signed overflow, oversized shifts, and actual machine arithmetic.
- Endianness, alignment, atomicity, permissions, and address width.
- Object boundaries, alias restrictions, valid ranges, and lifetimes.
- Volatile or device-memory semantics.
- Exact repeated-region multiplicity and representation fidelity.
- Dependency ownership, preservation, failures, and concurrency behavior.
- Final target, normal return, and termination.

These gaps prevent certification of a complete executable replacement. They do not justify assuming harmless duplicate writes, ordinary heap objects, cached fixed-state reads, or global preservation.

## Evidence

The evidence is the supplied static function representation and its dependency map. The prior draft, reviewer feedback, comments, recovered types, and warnings are not independent authorities.

The representation supports the width-sensitive transformations, ordered memory operations, distinct fixed-byte reloads, cross-offset copy, fixed-state ordering, and unresolved final transfer described here.

No runtime tests, smoke runs, executable validation, or independent implementation inspection have been performed. Acceptance examples are conditional deductions only.
