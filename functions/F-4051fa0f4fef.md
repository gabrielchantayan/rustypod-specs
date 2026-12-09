<!-- Trusted provenance: F-4051fa0f4fef; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4051fa0f4fef

## Purpose

F-4051fa0f4fef performs an ordered sequence of indirect dependency interactions, transforms dependency results and ambient machine state, mutates memory through fixed and dynamically derived addresses, and reaches a final four-argument indirect dispatch.

The supplied representation does not establish an application-level purpose. Character-like constants and link-like writes do not establish text generation, collection maintenance, or a particular object model.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, data dependencies, and ordering.
- **[INFERENCE]:** conclusions conditional on an explicitly stated machine or memory model.
- **documented_only:** behavior not resolved by the supplied evidence.

The principal observable output is the sequence of dependency interactions and memory effects. There is no represented explicit return value.

## Interface

### Inputs and completion

The represented interface has no explicit parameters. Its implicit inputs include:

- Incoming control state used to derive the first indirect target by adding `0xFFE`.
- Ambient word state used in shifts near entry.
- Primary and secondary machine-result state produced by dependencies.
- Dynamically addressed bytes and words.
- Fixed-address state, including bytes at `0x05` and `0x67` and words at `0xA9` and a separate repeated-base global.
- An unresolved terminal dispatch target.

The complete callable ABI is **documented_only**. An empty represented parameter list does not establish independence from caller state.

Completion requires every reached dependency to return, every required target to be executable, and every reached memory access to be permitted at its actual width. The representation contains no explicit validation, error return, rollback, or recovery path. A fault or nonreturning dependency can prevent all later effects.

### Widths and layout

| Operation or value | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access | 32 bits |
| Combined dependency result | 64 bits |
| Arithmetic used for addresses | 32-bit quantities |
| Explicit unsigned-byte widening | Zero-extension to 32 bits |

Byte stores retain the low eight bits; halfword stores retain the low sixteen bits. Full-word stores are not interchangeable with either.

The combined-result transformations include extraction after unsigned shifts by 32, 34, 36, and 44 bits. Shifts greater than 32 operate on the combined 64-bit result before narrowing; they are not shifts of its lower word.

Byte order, alignment requirements, address wrapping, signed overflow, and the target interpretation of problematic signed shifts are not independently established. Arithmetic examples below explicitly identify where a 32-bit bit-vector model is assumed.

Offsets describe access locations, not validated fields in a common structure. Fixed-address accesses may overlap dynamically addressed accesses. No nonaliasing guarantee is established.

### Ownership

No direct allocation, release, or ownership transfer is identifiable. Dependency results used as addresses are not thereby established to be allocated objects, retained references, or owned memory. Dependencies have no supplied lifetime or preservation contract.

## Behavior

### Indirect dependency phase

The initial phase is a long straight-line sequence of indirect interactions. The first target depends on incoming control state; subsequent targets are predominantly derived from embedded control references plus `0xFFE`.

Dependencies receive zero to four represented arguments. Their results are consumed as primary words, combined 64-bit values, or secondary machine-result state. Some values remain live across many intervening calls.

Argument transformations include word-sized left shifts, unsigned right shifts, masks retaining selected low bits, upper-word extraction, and explicit zeros. Left-shift counts extend through 31 bits. No transformation establishes a serialization or character layout.

**[INFERENCE]:** Under 32-bit bit-vector arithmetic, sequential left shifts can eliminate all significant bits. A word shifted left by 28 and then again by 28 becomes zero. Unlimited-width arithmetic would not preserve this behavior.

Calls receiving zeros remain observable dependency interactions. Their implementations are unavailable; purity, global preservation, memory lifetime, and error conventions cannot be assumed.

### Direct-access terminology

The following descriptive roles identify saved values without assigning object types:

| Role | Meaning |
|---|---|
| Upper base | Upper word of the last combined result before direct mutation |
| Lower base | Lower word of that result |
| Earlier shifted address | Earlier dependency-derived word shifted left by 25 |
| Shifted base | A later primary result multiplied by `0x02000000` |
| Compact index | Earlier primary result shifted left by 8, masked with `0x7FFF`, then shifted right by 6 |
| Compact base | Twice the compact index |
| Payload | Earlier primary result shifted left by 8 |
| Predecessor | Word saved from the fixed-byte-derived base at offset `0x54` |
| Quadrupled predecessor | Four times the predecessor |
| Adjusted scale | Quadrupled predecessor minus `0x96` |
| Derived base | Four times the adjusted scale |
| Traversal result | Later word obtained through a zero-extended byte and offset `0x74` |
| Doubled traversal | Twice the traversal result |
| Quadrupled traversal | Four times the traversal result |
| Repeated base | Word saved from the separate repeated-base global |

**[INFERENCE]:** With 32-bit bit-vector transformations, the compact index is a multiple of four from 0 through 508. The compact base is a multiple of eight from 0 through 1016. These derived addresses do not justify ordinary heap-pointer assumptions.

### Initial mutation boundary

Before the first direct read, the function writes a word containing the earlier shifted address at upper base plus `0x14`; writes the low byte of upper base at earlier shifted address plus 9; writes the shifted base at 256 times lower base plus `0x54`; and overwrites the earlier byte with the low byte of the earlier shifted address.

The next access group clears a word at shifted base plus `0x14`, reads an unsigned byte at shifted base plus 5, clears a word at compact base plus `0x14`, and stores the zero-extended byte as a word at shifted base plus `0x34`. Only afterward does it read the word at shifted base plus `0x14`.

That read remains a distinct access. It is followed by another zero-word store at compact base plus `0x14` and two separate byte stores of the readback’s low byte at compact base plus `0x15`.

The fixed byte at `0x05` is then read and zero-extended as an address base. After that read, the low byte of compact base is written at fixed address `0x01`.

### Dynamic mutations and traversal

The fixed-byte-derived base receives the compact index’s low byte at offset `0x15`. The payload is written as a byte at shifted base plus `0x11` and as a word through the earlier readback plus `0x54`; the byte at shifted base plus `0x11` is then cleared.

This is a payload-byte write followed by a zero-byte write. There is no established condition making the earlier byte nonzero. **[INFERENCE]:** Under the bit-vector interpretation of the payload’s left shift by 8, that byte is itself zero; the two accesses nevertheless remain distinct.

The word at the fixed-byte-derived base plus `0x54` is saved as the predecessor before that location receives the earlier readback. Compact-base state is also overwritten, including offsets `0x14`, `0x15`, and `0x34`.

Further mutations use words loaded at offset `0x74` as new bases. They include repeated predecessor self-writes at offset `0x24`, repeated byte writes at offset 9, a fixed-address word write at `0x54` containing twice the predecessor, and a fixed-address byte write at `0x15`.

The predecessor is scaled by four and eight. Those scaled values become both addresses and stored words. A word obtained from compact base plus `0x74`, doubled, is propagated through offset-`0x44` writes. Separately, an unsigned byte read at a dynamic offset 5 supplies the base for a word read at offset `0x74`.

Later traversal includes word reads at offsets 4 and `0x64`, byte reads at offset 5, and another byte-derived offset-`0x74` word read. That last read supplies the traversal result used in the constant and terminal regions.

These writes can overlap each other and fixed state. A compound self-referential access using offset `0x74` does not establish one atomic read or a portable operand-evaluation order.

**[INFERENCE]:** Some effects resemble link maintenance. No list, tree, reachability, ownership, or consistency invariant is established.

### Constants and repeated-base capture

The traversal result determines three constant stores, in this order:

- Byte `0x3A` at four times the traversal result.
- Halfword `0x003A` at eight times the traversal result.
- Word `0x0000003A` at quadrupled traversal plus `0x20`.

At derived base plus `0x20`, the function performs four ordered word stores: `0x20`, `0x2F`, a zero-extended byte read from derived base plus 4, and `0x20`. The byte read occurs after the first two stores and before the third. Its value is therefore the value present at that read, not an entry-time value.

**After those four stores, the repeated-base global is read and saved. Only then is word `0x20` written at fixed address `0x60`.** Subsequent repeated stores use the saved base. A later change to the global does not imply another load.

These constants are memory payloads. No external text stream is established.

### Repeated stores

The repeated region has four-access groups:

- A word store of quadrupled traversal at a scaled destination plus `0x54`.
- A byte store of derived base’s low byte at repeated base plus `0x19`.
- A byte store of repeated base’s low byte at derived base plus `0x11`.
- A word store at repeated base plus `0x34`.

The first group uses eight times the predecessor for both its scaled destination and its final word payload. Later groups use eight times the adjusted scale for those roles.

There is no represented loop condition or repeated-base reload within this region. The exact group count is **documented_only** in this contract; no count-based acceptance claim is made.

Identical-looking stores must not be collapsed in an access-trace contract. Their multiplicity and order can matter for device memory, external observation, and overlapping destinations.

### Final reads and first fixed-byte mutation

The final region begins with a strict boundary:

- The fixed word at `0xA9` is saved.
- One dynamic word, at quadrupled traversal plus `0x74`, is saved.
- A byte is written at fixed address `0x3A`.
- Only afterward are the word at doubled traversal plus `0x14` and the word at derived base plus 4 saved, in that order.

The `0x3A` payload is the low byte of eight times the adjusted scale plus `0x30`. **[INFERENCE]:** Under bit-vector arithmetic, this is the same low-byte result as the represented byte-narrowed multiplication and addition.

The byte write must not move after the two later reads. It may overlap either word and change the saved value.

The saved doubled-traversal offset-`0x14` word is retained for terminal argument three. The saved quadrupled-traversal offset-`0x74` word supplies later byte payloads; it is not terminal argument four.

### Fixed byte `0x67`: three separate reads

Before writing `0x67`, the function writes derived base’s low byte at doubled traversal plus `0x0D`; writes byte `0x6C` at derived base plus 8; writes repeated base’s low byte at derived base plus `0x0D` and then plus 9; and writes doubled traversal into its own offset-`0x54` word.

It then writes the low byte of the saved `0xA9` word at fixed address `0x67`.

There are **three later reads of `0x67`**, with distinct consumers and intervening effects:

1. **First read:** after the write to `0x67`, a word is read at doubled traversal plus `0x44`. Only then is `0x67` read for the byte write at fixed address `0x21`. The dynamic word read is inside this ordering boundary and must not be omitted.

2. **Second read:** the loaded offset-`0x44` word supplies a byte store at derived base plus `0x10`, a word store at repeated base plus `0x54`, and a variable-shift byte store at doubled traversal plus 1. Repeated base plus `0x54` is then overwritten with derived base. The word at derived base plus `0x40` is saved; repeated base plus `0x74` receives the previously saved derived-base-plus-4 word; derived base plus `0x10` receives the saved offset-`0x40` word; and repeated base plus `0x44` receives doubled traversal. After these accesses, a fresh read of `0x67` supplies a byte store at derived base plus 9.

3. **Third read:** after that second-read consumer, a byte is written at doubled traversal plus 9, and the saved `0xA9` word is stored at derived base plus `0x44`. A word is then read at derived base plus `0x54`. Only afterward does another fresh read of `0x67` supply another byte store at derived base plus 9.

The intervening dynamic writes can overlap fixed state. The three reads are not interchangeable with one saved byte, even though all read the same fixed address.

The variable shift uses a signed word and a count taken from the low eight bits of derived base. No five-bit count mask is represented. Negative operands and counts of 32 or greater have **documented_only** target semantics.

The word store at derived base plus `0x10` also remains distinct from the preceding byte store at that same offset.

### Terminal mutations and dispatch

The word loaded from derived base plus `0x54` becomes another dynamic base. It receives, at offset `0x0D`, the low byte of the saved quadrupled-traversal offset-`0x74` word. Doubled traversal plus `0x54` is restored from its saved offset-`0x14` word.

A word read at derived base plus `0x14` then supplies a later byte payload. Doubled traversal plus `0x11` receives the saved offset-`0x74` word’s low byte. Derived base plus 9 and plus `0x44` receive the newly loaded dynamic base, narrowed for the byte store.

A further base is read at doubled traversal plus 4. Halfword `0x0065` is stored at twice that base. Its offset-`0x64` word is then read and retained. After a byte write at the other dynamic base plus `0x11` and a decimal-100 word store at that base plus `0x54`, the further base’s offset-`0x74` word is saved.

Finally, a word read at doubled traversal plus `0x64` supplies a destination base. A byte is written at doubled traversal plus 9; the retained offset-`0x64` value is written at destination base plus `0x54`; and destination base is written as a word at twice the retained value.

The terminal dependency receives four represented arguments:

1. `0x72`.
2. The retained offset-`0x64` word from the further base.
3. The earlier saved doubled-traversal offset-`0x14` word.
4. The later saved further-base offset-`0x74` word.

A return is represented if that dispatch returns. Its actual control-transfer and ABI semantics remain **documented_only**.

## Side effects

Established effects include mixed-width memory accesses, fixed-state mutation, byte-derived addressing, self-referential writes, repeated stores, and indirect dependency interactions.

There is no visible transaction boundary. Earlier effects are not visibly rolled back if a later operation faults or fails to return.

Dependencies may mutate globals, retain addresses, allocate, release, or invalidate memory; none of those effects is established or excluded by the available dependency contracts. Thread safety, reentrancy, synchronization, and volatile-memory behavior are **documented_only**. No locking or atomic operation is represented.

## Dependencies

| Opaque ID | Dependency role | Established limitation |
|---|---|---|
| F-D001 | Incoming-state-derived initial target | Identity, ABI, and effects unresolved |
| F-D002 | Subsequent indirect dependency family | Individual identities, signatures, and effects unresolved |
| F-D003 | Terminal four-argument dispatch | Target, ABI, return, and failure semantics unresolved |

F-D002 is a family label, not a claim that all call sites resolve to the same function. No dependency is assumed pure, globally preserving, or responsible for ownership.

## Acceptance examples

These are conditional static deductions, not runtime results.

### Compact-index boundary

Under 32-bit bit-vector shifts, compact index can equal 508 but cannot equal 511. Compact base is correspondingly eight-byte-spaced from 0 through 1016.

### Byte widening and store width

If shifted base plus 5 yields byte `0xFE`, its subsequent word payload is `0x000000FE`. A halfword `0x003A` store affects two bytes, unlike the separate byte and word stores. Their byte encoding remains target-dependent.

### Payload followed by clearing

A payload-byte write followed by a zero-byte write is acceptable even when both payloads are zero. Requiring the earlier byte to be nonzero is unsupported.

### Repeated-base capture

If the `0x60` write changes the repeated-base global through an overlapping mapping, the repeated region still uses the value captured before that write. Loading the global afterward would violate the represented order.

### Final read boundary

If fixed address `0x3A` lies inside the word read at doubled traversal plus `0x14`, the saved word must reflect the preceding byte write according to target byte order. The two earlier word reads do not reflect that later write.

### Independent `0x67` consumers

If intervening dynamic writes change `0x67`, the values used for `0x21` and the two later derived-base-plus-9 stores may differ. Acceptance requires three read events and preserves the dynamic offset-`0x44` read before the first.

### Constant-store trace

For ordinary, valid, nonaliasing memory without external mutation, the four-store constant destination ends with word `0x20`. Trace acceptance must still retain all four stores and the intervening byte read.

### Terminal saved values

If dispatch is reached, argument one is `0x72`. Arguments three and four use their specified saved reads, not fresh reads at dispatch time.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended invariants.
- Complete ABI and ambient-input requirements.
- Individual dependency identities, effects, and ownership conventions.
- Exact repetition count in this contract.
- Valid address ranges, object boundaries, and permitted aliasing.
- Byte order, alignment, address wrapping, and signed-arithmetic semantics.
- Variable-count signed-right-shift behavior.
- Operand evaluation order inside compound memory expressions.
- Fault handling, concurrency guarantees, and terminal control-transfer semantics.

These limitations prevent a complete portable replacement specification. They do not justify omitting represented accesses or inventing conventional object semantics.

## Evidence

This contract derives from the supplied static representation of F-4051fa0f4fef, not from embedded explanatory comments or prior-document authority.

Static evidence establishes the repeated-base global read before the `0x60` write; the `0x3A` byte write between the initial two final-region reads and the subsequent saved-word reads; three distinct later reads of `0x67`; the intervening dynamic offset-`0x44` read; and a payload-byte write followed by clearing without a nonzero precondition.

No implementation execution, dependency inspection, or runtime tests have been performed. Acceptance examples are conditional deductions. No independently verified provenance or snapshot hash is asserted.
