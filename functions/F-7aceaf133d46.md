<!-- Trusted provenance: F-7aceaf133d46; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7aceaf133d46

## Purpose

F-7aceaf133d46 invokes an extended sequence of unresolved dependencies, transforms returned bit patterns, and performs ordered memory updates through computed addresses and fixed low-address locations. It ends with an unresolved four-argument invocation.

No application-level purpose is established. Recurring offsets, reciprocal-looking stores, and character-like constants do not establish object initialization, collection management, text formatting, or a protocol.

This contract distinguishes:

- **Established static evidence:** displayed operations, access widths, data dependencies, and ordering.
- **[INFERENCE]:** conclusions conditional on a stated arithmetic or execution model.
- **documented_only:** unresolved behavior or details not fully specified here.

The observable boundary includes individual memory accesses and dependency invocations. Preserving only the final memory image is insufficient where stores are repeated, values are overwritten, or intervening reads may observe aliases.

## Interface

### Inputs and outputs

The displayed interface has no explicit parameters and no explicit scalar result. Execution nevertheless depends on:

- Two incoming 32-bit machine words used before any visible assignment.
- Incoming control-address state used to derive the initial indirect target.
- Primary and secondary dependency results.
- Existing memory contents at fixed and computed addresses.
- A stored address retained for the repeated-update region.
- An unresolved terminal invocation target.

The incoming words participate in left shifts by 7, 13, and 26 bits. Secondary results are consumed without a complete declared return contract. Their availability is a prerequisite; they must not be assumed to be zero.

The observable outputs are memory effects, dependency effects, and the terminal invocation. No success code, failure code, output-buffer interface, or ownership transfer is established.

### Widths and representation

| Quantity or access | Established treatment |
|---|---|
| Byte | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Most address-producing arithmetic | 32-bit quantities |
| Combined dependency result | 64 bits |
| Byte promoted to word | Unsigned extension |
| Word narrowed for byte storage | Low 8 bits |
| Word narrowed for halfword storage | Low 16 bits |

Combined results are commonly divided into low and high 32-bit words. Other extractions shift the entire unsigned 64-bit result right by 34, 36, or 44 bits before narrowing. These are not ordinary high-word extractions.

**[INFERENCE]** Under a 32-bit bit-pattern model, left shifts and multiplication discard bits above bit 31 at each word-width intermediate. This contract uses that model only where explicitly stated. Signed-overflow behavior, address wrapping, and excessive shift counts remain unresolved.

Endianness and alignment requirements are not established. An 8-bit write must not be treated as a 32-bit write; a 32-bit write may overlap several earlier byte destinations.

### Preconditions and ownership

Reaching the terminal invocation requires executable indirect targets, compatible calling conventions, available secondary results, returning dependencies, and accessible memory at every reached address and width. Fixed low addresses and byte-derived addresses must be meaningful in the actual environment. No visible validation enforces these requirements.

No address-like result is established to be owned, borrowed, allocated, or releasable. Dependencies may allocate, release, or invalidate memory; no preservation or lifetime guarantee is supplied.

## Behavior

### Invocation and arithmetic phase

The first target is derived from incoming control state plus displacement 0xffe. Many subsequent targets are derived from embedded control locations using the same displacement. Target identity and equivalence remain unresolved.

The displayed invocation sequence is straight-line: no visible branch, retry, or condition-controlled loop surrounds it. Each later action depends on earlier invocations returning.

Displayed calls range from argument-free invocations to invocations with four word arguments. Argument-free notation does not establish the absence of implicit machine-state inputs.

Recurring argument relationships include:

- A primary result shifted left by 8 bits.
- A shifted low result word paired with an unmodified high word.
- Duplicated arguments, explicit zeros, and retained earlier results.
- Shifted high words and secondary results.
- Masking, unsigned right shifts, and successive word-width transformations.

The initial invocation receives the first incoming word shifted left by 7. Early later invocations also use that word shifted left by 13. Another group uses the second incoming word shifted left by 26, including an invocation with an explicit zero argument.

Masks select bit ranges of several widths, including 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits. These operations establish bit selection, not a serialization format.

Intermediate width matters:

- **[INFERENCE]** Two successive 28-bit left shifts at 32-bit width yield zero.
- **[INFERENCE]** A 30-bit left shift followed by a 7-bit left shift at 32-bit width yields zero.
- An unsigned 64-bit right shift by 44 leaves at most 20 significant bits.
- An unsigned byte used as an address component contributes a value between 0 and 255.

Wider intermediates, saturation, sign extension of byte reads, or reordered masking are not justified substitutions.

The complete invocation trace and exact call count are **documented_only** here.

### Initial explicit memory updates

“Terminal combined result” denotes the last 64-bit dependency result before the explicit store region.

The opening stores preserve this order: a retained word shifted left by 25 is written at the terminal high word plus 0x14; the low byte of that high word is written at the shifted word plus 9; a retained result multiplied by \(2^{25}\) is written at 256 times the terminal low word plus 0x54; and the byte at the shifted word plus 9 is overwritten with the shifted word’s low byte.

**[INFERENCE]** Under 32-bit bit-pattern arithmetic, the last byte is zero. The preceding byte store remains a distinct access.

The next group clears a word at the retained \(2^{25}\)-scaled base plus 0x14 and reads a byte at that base plus 5. It then clears a word at a small doubled base plus 0x14, writes the zero-extended byte at the first base plus 0x34, reads the first cleared word, and clears the small-base word again. Two byte stores at the small base plus 0x15 use the low byte of the word just read.

The small base comes from doubling a masked and shifted dependency result. It is not established to identify an object.

A preceding zero store does not unconditionally determine a later read in device memory or under concurrent interference. Aliasing also prevents treating nominally different destinations as independent.

### Linked-address updates and access layout

The following region uses words read at offsets 4, 0x44, 0x54, 0x64, and 0x74 to derive further destinations. Bytes read at offset 5 are unsigned address components, not word-sized pointer loads.

Established access relationships include:

- A byte read at fixed address 0x05 precedes a byte write at fixed address 0x01.
- A word at a byte-derived base plus 0x54 is read before replacement.
- A base loaded from offset 0x74 is used for an offset-0x54 store.
- One dependent update contains two reads of the same nominal offset-0x74 location; equality is not guaranteed.
- A retained address is repeatedly written to its own offset 0x24, with its low byte written through another base plus 9.
- Fixed word address 0x54 receives twice a retained word.
- Fixed byte address 0x15 receives a doubled small base’s low byte.

Later updates use four and eight times a retained word, and twice a word loaded from offset 0x74. These quantities serve both as data and as address bases.

The heterogeneous access inventory is:

| Offset | Visible uses across different bases |
|---|---|
| 1 | Byte write |
| 4 | Word read and byte read |
| 5 | Byte read |
| 8, 9, 0x0d, 0x11, 0x15, 0x19 | Byte writes |
| 0x10 | Byte write and word write |
| 0x14 | Word reads and writes |
| 0x20 | Word writes |
| 0x24, 0x34 | Word writes |
| 0x40 | Word read |
| 0x44, 0x54 | Word reads and writes |
| 0x64 | Word reads |
| 0x74 | Word reads and word write |

This is not a structure definition. Different bases may alias; offset 0x10 is not exclusively byte-sized, and offset 0x74 is not read-only.

### Constant stores and repeated updates

A word loaded through a byte-derived base supplies three constant-store destinations: an 8-bit store of 0x3a at four times the loaded word, a 16-bit store of 0x003a at eight times that word, and a 32-bit store of 0x0000003a at four times that word plus 0x20, in that order.

For the remaining description, the following role names identify retained values, not source identifiers or object types:

- **Original retained word:** the earlier word used to form four-times and eight-times quantities.
- **Adjusted quantity:** four times the original retained word, minus 0x96.
- **Scaled base:** four times the adjusted quantity.
- **Loaded word:** the byte-derived offset-0x74 word used for the three constant stores.
- **Doubled base:** twice the loaded word.
- **Fourfold base:** four times the loaded word.
- **Stored-address base:** an address subsequently read from a stored location and retained.

At scaled base plus 0x20, three consecutive word stores write 0x20, 0x2f, and the zero-extended result of a byte read at scaled base plus 4. A fourth word store writes 0x20. The byte read occurs between the second and third stores.

After loading the stored-address base, execution writes 0x20 at fixed word address 0x60 and stores the fourfold base at eight times the original retained word plus 0x54.

The expanded repeated region then preserves these relationships:

- A byte at stored-address base plus 0x19 receives the scaled base’s low byte.
- A byte at scaled base plus 0x11 receives the stored-address base’s low byte.
- A word at stored-address base plus 0x34 first receives eight times the original retained word; later repetitions use eight times the adjusted quantity.
- Interleaved word stores at eight times the adjusted quantity plus 0x54 receive the fourfold base.

The final repetition has no trailing offset-0x54 store before the following reads. The exact expanded repetition count is **documented_only** here. No condition-controlled loop is established, and collapsing the region to one update would lose access-level behavior.

### Opening of the final memory region

The opening order is significant:

1. Read the word at fixed address 0xa9.
2. Read the word at fourfold base plus 0x74.
3. Write the byte at fixed address 0x3a.
4. Read and retain the word at doubled base plus 0x14.
5. Read and retain the word at scaled base plus 4.

The fixed-address byte is the low-byte result of eight times the adjusted quantity plus 0x30. **[INFERENCE]** Under modulo-256 arithmetic this also equals twice the scaled base plus 0x30, narrowed to a byte.

The saved offset-0x14 word supplies the terminal invocation’s third argument. It is read after the 0x3a write, not before it. Aliasing may therefore affect its value.

### Fixed-byte rereads and overlapping writes

Subsequent accesses first write the scaled base’s low byte at doubled base plus 0x0d, 0x6c at scaled base plus 8, and the stored-address base’s low byte at scaled base plus 0x0d and plus 9. A self-referential word store writes the doubled base at doubled base plus 0x54.

Fixed byte address 0x67 then receives the low byte of the saved fixed-address-0xa9 word. Its later uses involve **three fresh reads**, positioned as follows:

- After reading the word at doubled base plus 0x44, the first 0x67 read supplies the byte copied to fixed address 0x21.
- After the overlapping and linked writes described below, the second 0x67 read supplies a byte store at scaled base plus 9.
- After further computed-address accesses, the third 0x67 read supplies another byte store at scaled base plus 9.

Between the first and second reads, the low byte of the offset-0x44 word is written at scaled base plus 0x10, and that word is stored at stored-address base plus 0x54. A byte derived from a signed-looking right shift of that word is written at doubled base plus 1; the shift count is the scaled base’s low byte. The stored-address-base offset-0x54 word is then replaced by the scaled base.

Next, a word is read at scaled base plus 0x40. Before that word is written at scaled base plus 0x10, the previously saved scaled-base offset-4 word is written at **stored-address base plus 0x74**. A word store at stored-address base plus 0x44 then writes the doubled base. Only afterward does the second fresh read of 0x67 supply the scaled-base offset-9 byte.

Between the second and third 0x67 reads, a byte at doubled base plus 9 receives the scaled base’s low byte; a word at scaled base plus 0x44 receives the saved fixed-address-0xa9 word; and a word is read at scaled base plus 0x54.

That last word is the **selected base** used below. The third fresh 0x67 read supplies the next scaled-base offset-9 store. Intervening computed writes may alias 0x67, so none of these reads is guaranteed to return the originally written byte.

### Final linked updates and terminal invocation

The retained fourfold-base offset-0x74 word’s low byte is written at selected base plus 0x0d. The saved doubled-base offset-0x14 word is restored at doubled base plus 0x54. A word is then read at scaled base plus 0x14 and retained for a later byte store.

Further byte and word updates write the retained offset-0x74 low byte at doubled base plus 0x11, the selected base’s low byte at scaled base plus 9, and the selected base itself at scaled base plus 0x44.

The final linked group preserves these ordering constraints:

- An address is read at doubled base plus 4.
- The halfword 0x0065 is stored at twice that loaded address.
- A word is read at the loaded address plus 0x64 and retained.
- The saved scaled-base offset-0x14 word’s low byte is stored at selected base plus 0x11.
- The word 100 is stored at selected base plus 0x54.
- **Only then** is the word at the loaded address plus 0x74 read.

The last read supplies the terminal invocation’s fourth argument. It may observe either preceding store if addresses overlap.

Execution next reads another address at doubled base plus 0x64, writes the loaded offset-4 address’s low byte at doubled base plus 9, stores the retained loaded-address offset-0x64 word through the newly read address plus 0x54, and writes the newly read address at twice that retained word.

The terminal invocation receives, in order:

1. 0x72.
2. The retained word read at the loaded address plus 0x64.
3. The earlier saved word read at doubled base plus 0x14.
4. The word read at the loaded address plus 0x74, after the stores at selected-base offsets 0x11 and 0x54.

A return is displayed afterward. Actual terminal-transfer return behavior is **documented_only**.

## Side effects

Explicit effects include byte, halfword, and word writes, fixed-address accesses, repeated writes, overlapping writes, and address-producing reads. Fixed locations include 0x01, 0x05, 0x15, 0x21, 0x3a, 0x54, 0x60, 0x67, and 0xa9.

Dependencies may additionally change memory, globals, devices, allocation state, or control state. No callee preservation guarantee is established.

There is no visible transaction, rollback, locking, atomicity guarantee, error reporting, recovery, or explicit ownership cleanup. A fault or nonreturning dependency may leave partial effects. Reentrancy, thread safety, and idempotence are not established.

## Dependencies

Only F-7aceaf133d46 has a supplied resolved opaque identity. The following documentation-only IDs identify unresolved invocation classes, not proven individual functions:

| Opaque ID | Role | Status |
|---|---|---|
| F-000000000001 | Initial incoming-control-derived target | documented_only |
| F-000000000002 | Subsequent computed-target invocation sequence | documented_only |
| F-000000000003 | Terminal four-argument invocation | documented_only |

F-000000000002 does not imply shared implementation. Target identities, implicit inputs, return conventions, side effects, ownership, and memory preservation remain unresolved.

## Acceptance examples

These are conditional criteria, not executed tests.

### Access width and unsigned addressing

A byte store receiving a word ending in 0xab writes 0xab without requiring adjacent bytes to change. If a byte-derived base is 0xf0, an access at that base plus 0x74 addresses 0x164 under ordinary nonwrapping arithmetic, not an address formed from −16.

### Overwritten stores

An access observer at scaled base plus 0x20 must observe word stores of 0x20, 0x2f, the intervening byte read’s zero-extended value, and 0x20. The final value alone is insufficient.

### Saved third argument

If doubled base plus 0x14 aliases fixed byte address 0x3a in ordinary writable memory, the saved word is read after the 0x3a write. Acceptance must account for that byte modification using the environment’s endianness. Later changes to the location do not replace the retained third argument.

### Fresh fixed-byte reads

If an intervening computed-address write changes 0x67, a later scaled-base offset-9 store uses its corresponding fresh read. Reusing the byte originally written to 0x67 is not conforming.

### Late fourth-argument read

If selected base plus 0x54 equals the loaded address plus 0x74, and ordinary memory has no interference, the store of 100 precedes the fourth-argument read. That read therefore returns 100.

### Offset-0x74 propagation

If the saved scaled-base offset-4 word is 0x12345678, the word store at stored-address base plus 0x74 carries that saved value. It occurs before the word store at scaled base plus 0x10, including when the destinations overlap.

### Nonreturning dependency

If a dependency does not return, subsequent accesses and the terminal invocation are not required to occur. No fallback path is evidenced.

## Uncertainties

The following remain **documented_only**:

- Application purpose and validity of the displayed function boundary.
- Actual calling convention, implicit inputs, and secondary-result contracts.
- Resolved dependency targets and complete invocation trace.
- Exact expanded repetition count.
- Signed-overflow, address-wrap, and excessive-shift behavior.
- Exact semantics of the signed-looking right shift, especially for counts of 32 or greater.
- Endianness, alignment, and accessibility of low-address memory.
- Aliasing, concurrency, and device-mediated effects.
- Ownership, lifetime, and dependency preservation guarantees.
- Actual terminal invocation return behavior.

**[INFERENCE]** Repeated offsets may suggest structured state manipulation, but they do not justify object types or collection invariants.

## Evidence

The supplied static representation establishes the described widths, arithmetic relationships, saved-value reuse, and access ordering. In particular, it places the 0x3a write before the saved offset-0x14 read; places the final stores at offsets 0x11 and 0x54 before the terminal fourth-argument read; displays three separate reads of fixed byte address 0x67; and includes the word write at stored-address-base offset 0x74.

Comments, warnings, prior prose, and feedback are not independent behavioral proof. No dependency bodies or verified calling-convention descriptions were supplied.

No runtime tests have been performed. No execution trace, fault behavior, final memory image, or application-level result has been observed. Unresolved details are retained explicitly rather than replaced with assumed executable-equivalence claims.
