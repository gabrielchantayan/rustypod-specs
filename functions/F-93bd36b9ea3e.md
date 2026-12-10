<!-- Trusted provenance: F-93bd36b9ea3e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-93bd36b9ea3e

## Purpose

F-93bd36b9ea3e performs an ordered sequence of unresolved indirect invocations, transforms returned and inherited machine-state values, and then executes extensive memory reads and writes. Its final represented control-flow action supplies four values to an unresolved indirect target.

No higher-level application purpose is established. The numeric constants, repeated offsets, and address calculations do not independently demonstrate initialization, serialization, text output, allocation, or linked-structure maintenance.

This contract distinguishes:

- **Established static evidence:** access widths, ordering, and value relationships present in the supplied representation.
- **[INFERENCE]:** arithmetic consequences conditional on explicitly stated machine and memory semantics.
- **documented_only:** behavior unresolved by the supplied material.

No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no declared result. It nevertheless consumes effective inputs from:

- Inherited control-flow state used to calculate the first invocation target.
- An inherited 32-bit value used in early shifts and masks.
- Primary and secondary results of unresolved invocations.
- Memory at computed addresses and fixed low addresses.
- A global word retained as an address base.
- An unresolved final transfer target.

Secondary machine-state results are not fully described by dependency signatures. They must not be assumed to be constants, conventional explicit return values, or preserved caller values.

No returned object, success flag, error code, output-buffer contract, or output length is established. Observable outputs comprise dependency effects, the ordered memory-access trace, and the final transfer’s supplied values.

### Widths and arithmetic

| Quantity | Represented width |
|---|---:|
| Byte access | 8 bits |
| Halfword store | 16 bits |
| Word access and ordinary address-like quantity | 32 bits |
| Paired invocation result | 64 bits |
| Low or high component of a pair | 32 bits |

The low component comprises bits 0–31; the high component comprises bits 32–63. Shifting a complete pair right by 36 selects bits 36–63, not its complete high word. Shifting it right by 44 selects bits 44–63.

Byte and halfword stores retain the low eight and sixteen bits, respectively. Explicit byte reads used in word expressions are zero-extended where represented.

**[INFERENCE]** Under a 32-bit bitvector interpretation, additions, products, left shifts, and address calculations discard bits above bit 31. This interpretation is used for the conditional arithmetic examples. Signed overflow and signed-shift notation in the representation do not establish the actual instruction semantics.

### Preconditions and ownership

Completion requires every reached invocation target to be callable and every reached memory access to be permitted. No visible validation establishes these conditions.

No allocation, ownership acquisition, ownership transfer, or release is established. A returned word used as an address is not proof of an owned object. No object extent, alignment guarantee, or general non-aliasing guarantee is supplied.

## Behavior

### Indirect-invocation phase

The opening region contains a long, straight-line sequence of indirect invocations. No conditional branch, iteration, or early return is visible within that represented sequence.

The first target is formed from inherited control-flow state plus 4094 bytes. Subsequent targets use embedded anchors plus the same offset. This does not establish a conventional function-pointer table or any familiar library operation.

Invocation order, supplied argument positions, and retained intermediate values are observable requirements:

- Invocations have between zero and four explicitly represented arguments.
- Zero explicit arguments do not establish absence of hidden inputs.
- Primary results may be ignored, used as words, or consumed as 64-bit pairs.
- Secondary machine-state results are sometimes forwarded or shifted.
- Values survive across intervening invocations in the representation.
- Some invocations receive the same value in multiple argument positions.
- Explicit zeros include results of shifts applied to retained zero values.

Immediately after the initial paired result, an invocation receives its low word shifted left by eight, its high word, zero, and zero, in that order.

Later transformations include left shifts by eight and other counts, logical right shifts of explicitly unsigned values, and masks including `0xffffff`, `0x1fffff`, `0xfffff`, `0x7ffff`, `0x3ffff`, `0x1ffff`, `0x1fff`, `0xfff`, and `0x7ff`. Masking before a shift is not generally equivalent to shifting the unmasked word.

The static material establishes many individual invocation relationships but does not provide dependency contracts. Invocations must not be collapsed because their argument expressions resemble one another, and ignored primary results do not imply absence of side effects. In particular, unknown dependencies may modify globals and memory.

### Opening direct-memory effects

The following descriptive labels identify value relationships, not source identifiers:

- **Scaled base:** a retained invocation result multiplied by \(2^{25}\).
- **Shifted base:** an earlier paired result’s low word shifted left by 25.
- **Compact value:** a retained word shifted left by eight, masked with `0x7fff`, then shifted logically right by six.
- **Compact base:** twice the compact value.
- **Final pair:** the paired result immediately preceding direct memory mutation.

The opening effects have this order:

1. A word containing the shifted base is stored at the final pair’s high word plus `0x14`.
2. The low byte of that high word is stored at shifted base plus `9`.
3. The scaled base is stored as a word at 256 times the final pair’s low word plus `0x54`.
4. Shifted base plus `9` receives the low byte of the shifted base.
5. Scaled base plus `0x14` is cleared by a word store.
6. A byte is read at scaled base plus `5`.
7. Compact base plus `0x14` is cleared by a word store.
8. The saved byte is zero-extended and stored as a word at scaled base plus `0x34`.
9. A word is read at scaled base plus `0x14`.

**[INFERENCE]** Under 32-bit truncating shifts, the shifted base has 25 trailing zero bits. Its second byte store at offset `9` therefore writes zero.

**[INFERENCE]** The compact value ranges from 0 through 508 in multiples of four. The compact base ranges from 0 through 1016 in multiples of eight. These ranges expose low-address accesses; they do not validate them.

**[INFERENCE]** With ordinary byte-addressed memory and no external mutation or access-triggered effects, the opening word read at scaled base plus `0x14` returns zero. The intervening compact-base store also writes zero. The potentially nonzero word store at scaled base plus `0x34` cannot overlap the four bytes at scaled base plus `0x14`, including under the stated 32-bit address interpretation.

Uncertainty about this read therefore concerns device behavior, external mutation, or other unresolved memory semantics—not a nonzero overlapping store in this opening interval.

### Interleaved computed accesses

The next region mixes fresh reads with repeated byte and word stores. Recurring word offsets include `0x14`, `0x24`, `0x34`, `0x44`, `0x54`, `0x64`, and `0x74`; recurring byte offsets include `5`, `9`, `0x0d`, `0x11`, and `0x15`.

These offsets are access locations, not established structure fields. Words read at offset `0x74` can become address bases. Bytes read at offset `5` can also become small address bases for subsequent word reads.

The region includes:

- Duplicate stores and temporary values later overwritten.
- Self-related stores in which a word is written to an address derived from that word.
- Address scaling by two, four, and eight.
- Fixed byte stores at `0x01` and `0x15`, and a fixed word store at `0x54`.
- A read associated with fixed address `0x05`, whose original access width is not established by the supplied declaration information.

For later descriptions, **retained word** means the word first read from the low-address-derived base plus `0x54`, before that location is overwritten. **Adjusted retained value** means four times this retained word minus `0x96`. **Publication base** means four times the adjusted retained value.

These are arithmetic relationships, not object-layout or ownership claims.

### Constants and repeated publication

A later region stores numeric `0x3a` through three widths: a byte at four times a freshly read word, a halfword at eight times that word, and a word at four times that word plus `0x20`.

At publication base plus `0x20`, the ordered word-store values are:

- `0x20`;
- `0x2f`;
- the zero-extended byte freshly read at publication base plus `4`;
- `0x20`.

The global word used as the repeated-write base is loaded **after those stores and before** the fixed word store of `0x20` at address `0x60`. The loaded value is retained; the representation does not reload it after the `0x60` store. Moving the load across that store requires an independence guarantee not supplied here.

The subsequent repeated groups each contain, in order:

- A word store at a scaled destination plus `0x54`.
- A byte store at the retained global base plus `0x19`, containing the publication base’s low byte.
- A byte store at publication base plus `0x11`, containing the retained global base’s low byte.
- A word store at the retained global base plus `0x34`.

The first group uses eight times the retained word for its scaled destination and its publication at offset `0x34`. Later groups use eight times the adjusted retained value. Their first word-store payload remains four times the earlier freshly read word used for the three `0x3a` stores.

The groups are directly repeated in the representation, not expressed as a termination-controlled loop. Exact repetition count remains **documented_only** in this contract. Neither the retained global base nor the two retained byte values is freshly loaded between groups.

### Final-region read ordering

Two additional labels clarify the final region:

- **Doubled base:** twice the freshly read word underlying the three earlier `0x3a` stores.
- **Quadrupled base:** four times that same word.

After repeated publication, the function reads and saves a word from fixed address `0xa9`, then reads and saves a word at quadrupled base plus `0x74`.

Next, **before** the subsequent reads at doubled base plus `0x14` and publication base plus `4`, it stores a byte at fixed address `0x3a`. The stored value is:

\[
\bigl(8 \times \operatorname{low8}(\text{adjusted retained value}) + 0x30\bigr)
\bmod 256.
\]

This fixed store is part of the observable trace. It can affect the following computed reads when their byte ranges overlap `0x3a`. The saved word from `0xa9` and the saved word from quadrupled base plus `0x74` were read before it.

### Saved words versus fresh fixed-byte reads

The following mutation region writes retained low bytes at several computed offsets, writes byte `0x6c` at publication base plus `8`, and stores the doubled base as a word at doubled base plus `0x54`.

Fixed byte address `0x67` then receives the low byte of the saved word from `0xa9`. After a word read at doubled base plus `0x44`, fixed byte address `0x21` receives a **fresh read from `0x67`**. It is not represented as a direct extraction from the saved word.

Further computed writes follow, including:

- A byte at publication base plus `0x10`.
- Two successive word stores at retained global base plus `0x54`: first the word just read at doubled base plus `0x44`, then the publication base.
- A byte at doubled base plus `1`, derived from signed right shifting that read word by the publication base’s low eight bits.

A word read at publication base plus `0x40` precedes a word store of that value at publication base plus `0x10`. Other word stores publish the earlier saved publication-base-plus-`4` word at retained global base plus `0x74`, and the doubled base at retained global base plus `0x44`.

Only after these intervening effects does publication base plus `9` receive another **fresh byte read from `0x67`**.

Subsequently, the function stores a retained byte at doubled base plus `9`, writes the complete saved word from `0xa9` at publication base plus `0x44`, and reads a word at publication base plus `0x54`. It then writes publication base plus `9` using **another fresh read from `0x67`**.

Computed stores may overlap `0x67`. Neither later byte read is guaranteed to equal its initial contents or the saved word’s low byte. The saved word itself remains a retained value used for its later word store.

### Final mutations and transfer

The closing mutations use the saved quadrupled-base-plus-`0x74` word’s low byte for stores at a freshly read base plus `0x0d` and doubled base plus `0x11`. The saved doubled-base-plus-`0x14` word is written at doubled base plus `0x54`.

Further effects include:

- A fresh word read at publication base plus `0x14`.
- Replacement of publication base plus `9` and plus `0x44` using the word read earlier at publication base plus `0x54`.
- A fresh word read at doubled base plus `4`.
- A halfword store of `0x65` at twice that freshly read word.
- A word read at that word’s address plus `0x64`.
- A byte store derived from the publication-base-plus-`0x14` read and a word store of decimal 100 at the earlier freshly read base plus `0x54`.
- A later word read at offset `0x74`, followed by another read at doubled base plus `0x64`.
- Closing byte and word stores, including a word store at twice the word obtained from offset `0x64`.

The final unresolved target receives, in order:

1. `0x72`.
2. The retained word read at offset `0x64` of the base obtained from doubled base plus `4`.
3. The saved word read earlier at doubled base plus `0x14`, after the fixed `0x3a` byte store.
4. The later word read at offset `0x74` of the base obtained from doubled base plus `4`.

A return follows in the representation. Whether the indirect operation actually returns, tail-transfers, or has another control-flow meaning is **documented_only**.

## Side effects

Established effects are unresolved dependency execution, memory reads, byte/halfword/word writes, and the final transfer.

Access order matters independently of final contents. Repeated stores and overwritten values cannot be removed merely because ordinary memory might retain only the final value. Device mappings and external observation are unresolved.

No transaction, rollback, exception handler, retry, diagnostic, or error conversion is represented. A nonreturning dependency or failing access can prevent all later effects; earlier effects have no visible rollback.

Endianness, alignment faults, concurrency, reentrancy, device-memory behavior, and external mutation remain **documented_only**. The fixed word read at `0xa9` is unaligned under ordinary four-byte alignment.

## Dependencies

The supplied map identifies only F-93bd36b9ea3e. It assigns no opaque IDs to unresolved callees; none are invented here.

| Dependency interaction | Established | documented_only |
|---|---|---|
| Initial unresolved invocation | Inherited-state-relative target; paired result consumed | Identity, hidden inputs, calling convention |
| Subsequent unresolved invocations | Ordered anchor-relative targets and transformed supplied arguments | Target equivalence, memory effects, secondary-result rules |
| Final unresolved transfer | Four supplied values in the specified order | Identity, return behavior, ownership effects |

No dependency is assumed to preserve globals, validate addresses, allocate memory, or release memory.

## Acceptance examples

These are conditional static examples, not executed tests.

### Pair extraction

For an initial pair with low word `0x12345678` and high word `0x9abcdef0`, 32-bit truncating shifts produce supplied values `0x34567800`, `0x9abcdef0`, zero, and zero. Carrying shifted low-word bits into the high-word argument would not match.

### Compact boundary and opening clear

If the compact-value producer’s low seven bits are all set, compact value is 508 and compact base is 1016. If those bits are clear, both are zero.

With ordinary memory and no external mutation, the opening scaled-base-plus-`0x14` read returns zero even if the compact clear overlaps it. A nonzero result requires additional memory-model behavior, not the intervening nonzero store at offset `0x34`.

### Fixed-store aliasing

If doubled base is `0x26`, its subsequent offset-`0x14` word read starts at `0x3a`. If the adjusted retained value is `0x6a`, the preceding fixed byte store writes `0x80`.

In little-endian ordinary memory, if the other three bytes of that word are zero, the read yields `0x00000080`. Reading the word before the fixed byte store would change the result.

### Fresh reads from `0x67`

Suppose the saved word’s low byte is `0x12`, retained global base is `0x13`, and publication base is `0x1a8`. With little-endian ordinary memory and no other overlapping effects, the initial fixed store makes `0x67` contain `0x12`, and the early copy makes `0x21` contain `0x12`.

The later word store of publication base at retained global base plus `0x54` starts at `0x67`, replacing that byte with `0xa8`. Later offset-`9` stores that read `0x67` must use its then-current byte, not automatically reuse `0x12`.

### Retained global load

If the fixed `0x60` store affects the backing storage of the global read under the actual mapping, repeated publication still uses the value loaded before that store. Reloading afterward is not equivalent.

### Failure and final transfer

If any dependency does not return, later effects are not required. If all preceding operations complete, the final target receives the four specified values; no interpretation of `0x72` as text, status, or command is required.

## Uncertainties

The following remain **documented_only**:

- Recovered function boundary and indirect-target accuracy.
- Complete calling convention and secondary machine-state production rules.
- Dependency identities, hidden inputs, side effects, and ownership behavior.
- Validity and interpretation of computed or low addresses.
- Width of the read associated with fixed address `0x05`.
- Endianness, alignment behavior, and special memory mappings.
- Instruction semantics for signed overflow and signed shifts.
- Final variable-shift behavior for counts of 32 or greater.
- Exact repeated-group count.
- Final-transfer return behavior.
- Higher-level application intent.

Low addresses and heavily scaled calculations warrant caution about representation accuracy. They do not justify substituting a more plausible algorithm.

## Evidence

Evidence is limited to the supplied static representation and dependency map.

The represented access sequence supports the global load before the fixed `0x60` store; the fixed `0x3a` byte store between the two early final-region reads and the later computed reads; and the distinction between the saved `0xa9` word and repeated fresh byte reads from `0x67`.

The opening zero-read conclusion and arithmetic examples are **[INFERENCE]** under their stated width and memory assumptions. No runtime execution, dependency validation, memory-map inspection, or instruction-level verification has been performed.
