<!-- Trusted provenance: F-e3c28c4d1e4a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e3c28c4d1e4a

## Purpose

F-e3c28c4d1e4a accepts three 32-bit arguments, performs a long sequence of unresolved indirect invocations, modifies memory through fixed and calculated addresses using several access widths, and finishes with an unresolved invocation receiving four argument words.

No application-level purpose is established. Character-like constants do not establish a text interface. Repeated address-following operations do not establish a list, tree, allocator, or ownership protocol.

This contract distinguishes:

- **Established static evidence:** operations, widths, value origins, and ordering explicitly present in the supplied representation.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** behavior not resolved by the available evidence.

Requirements concerning an operation are conditional on execution reaching it and the operation completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the represented body. |
| Second | 32 bits | No explicit use in the represented body. |
| Third | Signed 32 bits | Shifted left by 10 and supplied to an early indirect invocation. |

The absence of explicit uses for the first two arguments does not prove that unresolved targets cannot observe their incoming machine representations.

No buffer contract, length convention, encoding, nullability rule, or input-object layout is established.

### Implicit inputs and output

Execution also depends on incoming control-link state, another incoming machine-state word, primary and secondary call-result channels, global storage, and memory reached through calculated addresses. Equal explicit arguments therefore do not establish equal behavior.

No explicit return value is represented. The final invocation receives four 32-bit words, the first being `0x72`. Its remaining arguments are captured memory values described below.

There is no established success code, error result, returned allocation, or ownership transfer. Normal completion requires all preceding invocations and memory accesses to complete and the final target to return.

### Preconditions

Every reached indirect target must be executable, and every reached memory location must support its specified access width for execution to continue normally.

This includes fixed low addresses, a 32-bit read beginning at unaligned address `0xA9`, and calculated addresses whose source values are not proven pointers. No explicit validation checks these conditions.

Alignment policy, address mapping, calling convention, and machine arithmetic semantics remain **documented_only**.

## Behavior

### Execution, widths, and arithmetic

The represented body has an ordered invocation region followed by an ordered direct-memory region and the final unresolved invocation. No explicit conditional branch, retry, validation rejection, or recovery path appears. Unresolved targets may nevertheless branch, modify memory, fail, or not return.

Access widths are significant:

- Byte stores retain eight bits.
- Halfword stores affect 16 bits.
- Word stores affect 32 bits.
- Unsigned byte reads used as words are zero-extended.
- Unsigned right shifts introduce zeros.
- Wide-result extraction uses unsigned 64-bit shifts, including shifts by 32, 34, 36, and 44.

Some left shifts, scaling operations, and address additions involve represented signed 32-bit quantities. Overflow and signed-shift semantics are not established. Any example using truncation or wraparound explicitly assumes a 32-bit bit-vector model.

Byte order is unknown. Calculated locations may overlap one another or fixed storage; no nonaliasing guarantee permits reordering accesses.

### Indirect invocations

The initial target is calculated from incoming control-link state plus `0xFFE`. Subsequent targets predominantly use embedded control-location values plus that displacement. These expressions do not establish dependency identities or target equivalence.

Displayed argument counts range from zero through four. An invocation displaying no arguments is not proof that it has no machine-level inputs.

Argument construction includes shifts, masks, explicit zeros, repeated transformed words, splitting wide results into low and high words, and extracting higher fields from wide results. Some arguments depend on secondary result channels or otherwise incoming state. Those values must not be substituted with zero or equated to primary results.

Conversely, a working word explicitly set to zero remains zero through its represented unsigned shifts and masks until reassigned. This establishes some zero arguments, not permission to remove the invocations receiving them.

No target is assumed to preserve globals, return valid pointers, manage memory, or terminate.

### Descriptive address vocabulary

The following names describe captured values, not source identifiers or object types:

| Name | Value origin |
|---|---|
| **Shifted base** | A late signed call-result word multiplied by \(2^{25}\). |
| **Parallel base** | An earlier result-derived word shifted left by 25. |
| **Bounded component** | A late result shifted left by eight, masked with `0x7FFF`, then logically shifted right by six. |
| **Small base** | Twice the bounded component. |
| **Retained word** | Another late call result previously shifted left by eight. |
| **Link capture** | A word subsequently read using a captured fixed byte as its address base. |

Under 32-bit bit-vector arithmetic, the bounded component is a multiple of four between 0 and 508 inclusive; small base is a multiple of eight between 0 and 1016 inclusive. Shifted and parallel bases have zero low bytes.

### Initial calculated accesses and fixed-byte capture

The direct-memory region begins with a word publication of parallel base at the last wide result’s high word plus `0x14`. A byte publication of that high word follows at parallel base plus 9. Shifted base is then stored as a word at 256 times the wide result’s low word plus `0x54`; the byte at parallel base plus 9 is overwritten with parallel base’s low byte.

Next, shifted base plus `0x14` receives a zero word, and the byte at shifted base plus 5 is captured. Small base plus `0x14` receives a zero word before the captured byte is published, zero-extended, at shifted base plus `0x34`. The word at shifted base plus `0x14` is read back. Another zero-word store to small base plus `0x14` precedes two separate byte stores of the readback’s low byte to small base plus `0x15`.

Fixed byte `0x05` is then read and zero-extended. Its captured value supplies an address base; later changes to `0x05` do not redirect uses of that capture. Immediately after this read, fixed byte `0x01` receives small base’s low byte. The bounded component’s low byte is published at the captured fixed-byte base plus `0x15`.

Retained word’s low byte is written at shifted base plus `0x11`. Retained word is also written as a word at the earlier readback plus `0x54`, after which shifted base plus `0x11` receives zero.

The word at the captured fixed-byte base plus `0x54` becomes link capture. That location is then replaced with the earlier readback. Small base plus `0x34` receives bounded component as a word.

### Link-derived updates and fixed stores

A word followed at shifted base plus `0x74` supplies a destination whose displacement `0x54` first receives the earlier shifted-base input shifted left by 26. A separate word followed through small base plus `0x74` supplies a self-publication at displacement `0x54`.

Link capture is published twice as a word at its own displacement `0x24`. Each publication is followed by a byte publication of its low byte at displacement 9 of the destination reached through shifted base plus `0x74`; between these pairs, that destination’s displacement `0x54` receives retained word.

Small base plus `0x14` then receives the earlier shift-by-26 value. **Fixed word `0x54` receives twice link capture next.** Small base plus `0x14` receives link capture twice. Two byte stores to small base plus `0x15` publish the low byte of four times link capture. **Fixed byte `0x15` then receives small base’s low byte.**

Subsequent updates use four and eight times link capture as address bases and values. They include a retained-word publication followed by a self-publication at four times link capture plus `0x54`, and publication of four times link capture at small base plus `0x34`.

A word read at small base plus `0x74`, doubled, supplies another base. A byte read at four times link capture plus 5 is zero-extended and used to follow a word at displacement `0x74`. The resulting word participates in byte publications at displacement `0x0D` and word publications at displacement `0x44`. Other followed words receive self-publications at displacement `0x14`.

A word captured at four times link capture plus 4 supplies a further base. Its byte at displacement 5 is read twice, with writes between the reads; the second observation supplies another displacement-`0x74` word read. These are independent observations, not a reusable snapshot.

The region also writes displacements 9, `0x14`, `0x15`, `0x44`, and `0x54` through the scaled and followed bases. Repeated byte stores, overwritten word values, and address-following reads remain separate effects. These offsets establish access locations, not a validated structure layout. Link manipulation is **inferred intent** only.

### Constants and repeated publication

Call the word obtained from the last byte-derived displacement-`0x74` read the **payload word**. It supplies:

- A byte location at four times payload word.
- A halfword location at eight times payload word.
- A word location at four times payload word plus `0x20`.

Those locations receive `0x3A`, in that order, at their respective widths.

For the remaining regions:

| Name | Definition |
|---|---|
| **Adjusted value** | Four times link capture minus `0x96`. |
| **Publication base** | Four times adjusted value. |
| **Scaled payload base** | Four times payload word. |
| **Doubled payload base** | Twice payload word. |
| **Captured global base** | The global address-base word captured before the fixed `0x60` store. |

Publication base plus `0x20` receives four ordered word stores: `0x20`, `0x2F`, the zero-extended byte read at publication base plus 4, and `0x20`. The byte read occurs after the first two stores and before the third.

**The global address-base word is captured next, before fixed word `0x60` receives `0x20`.** All following publications use that captured base. No reload follows the fixed store or appears within the repetitions.

After the fixed `0x60` store, the initial publication has the following exact access order:

| Order | Width | Destination | Published value |
|---:|---:|---|---|
| 1 | 32 bits | Eight times link capture plus `0x54` | Scaled payload base |
| 2 | 8 bits | Captured global base plus `0x19` | Publication base’s low byte |
| 3 | 8 bits | Publication base plus `0x11` | Captured global base’s low byte |
| 4 | 32 bits | Captured global base plus `0x34` | Eight times link capture |

Each subsequent repetition has the same width order—**word, byte, byte, word**—but uses eight times adjusted value for both the first destination’s base and the last published word:

| Order | Width | Destination | Published value |
|---:|---:|---|---|
| 1 | 32 bits | Eight times adjusted value plus `0x54` | Scaled payload base |
| 2 | 8 bits | Captured global base plus `0x19` | Publication base’s low byte |
| 3 | 8 bits | Publication base plus `0x11` | Captured global base’s low byte |
| 4 | 32 bits | Captured global base plus `0x34` | Eight times adjusted value |

Thus each scaled-payload store precedes its associated two byte publications and global displacement-`0x34` word publication. Between repetitions, the preceding displacement-`0x34` store completes before the next scaled-payload store.

**The final repetition ends with the word store at captured global base plus `0x34`. There is no additional scaled-payload store after it and before the final snapshots.** Grouping all scaled-payload stores after the other publications would change behavior where destinations overlap.

The exact repetition count remains **documented_only** in this contract; no numerical write-count criterion is asserted.

### Final snapshots and publications

The final region opens with these ordered observations:

1. Capture the 32-bit word beginning at fixed address `0xA9`.
2. Capture the word at scaled payload base plus `0x74`.
3. Write fixed byte `0x3A` with the low byte of eight times adjusted value plus `0x30`.
4. Capture the word at doubled payload base plus `0x14`.
5. Capture the word at publication base plus 4.

The latter two captures are therefore post-`0x3A` observations; the first two are pre-`0x3A` observations.

Doubled payload base plus `0x0D` receives publication base’s low byte. Publication base plus 8 receives `0x6C`; displacements `0x0D` and 9 then receive captured global base’s low byte. Doubled payload base plus `0x54` receives doubled payload base as a word.

Fixed byte `0x67` receives the low byte of the captured `0xA9` word. A word at doubled payload base plus `0x44` is captured before fixed byte `0x67` is read and copied to fixed byte `0x21`.

The displacement-`0x44` capture supplies:

- A byte at publication base plus `0x10`.
- A word at captured global base plus `0x54`.
- A byte at doubled payload base plus 1, after a signed right shift whose count is publication base’s low eight bits.

Captured global base plus `0x54` is then overwritten with publication base.

A word captured at publication base plus `0x40` is later published at publication base plus `0x10`. Between its capture and publication, captured global base plus `0x74` receives the earlier publication-base-plus-4 snapshot. Captured global base plus `0x44` subsequently receives doubled payload base.

### Fresh fixed-byte reads and final arguments

The next byte read at fixed `0x67` supplies publication base plus 9. Doubled payload base plus 9 then receives publication base’s low byte; publication base plus `0x44` receives the captured `0xA9` word. A word at publication base plus `0x54` is captured as **replacement base**. Fixed byte `0x67` is read again and again published at publication base plus 9.

These reads, including the earlier read copied to `0x21`, are independent. Intervening calculated-address writes may overlap `0x67`; none is established to equal the byte originally published there.

Replacement base plus `0x0D` receives the opening scaled-payload-plus-`0x74` snapshot’s low byte. Doubled payload base plus `0x54` is restored from its earlier displacement-`0x14` snapshot. A fresh word is captured at publication base plus `0x14`.

Doubled payload base plus `0x11` receives the opening displacement-`0x74` snapshot’s low byte. Publication base plus 9 receives replacement base’s low byte, followed by a word publication of replacement base at publication base plus `0x44`.

A word read at doubled payload base plus 4 supplies a **late address base**. Twice that base receives `0x65` as a halfword. The word at late address base plus `0x64` is captured as the final second argument.

Replacement base plus `0x11` receives the fresh publication-base-plus-`0x14` snapshot’s low byte, and replacement base plus `0x54` receives the word 100. The word at late address base plus `0x74` is then captured as the final fourth argument.

A word read at doubled payload base plus `0x64` supplies the last destination base. Doubled payload base plus 9 receives late address base’s low byte. The last destination plus `0x54` receives the final second argument; twice the final second argument receives the last destination as a word.

The final unresolved invocation receives:

| Position | Value |
|---|---|
| First | `0x72` |
| Second | Captured word at late address base plus `0x64` |
| Third | Doubled-payload-plus-`0x14` snapshot taken after the `0x3A` write |
| Fourth | Captured word at late address base plus `0x74` |

Later memory overwrites do not replace these captures with fresh reads.

## Side effects

The footprint includes byte, halfword, and word writes; byte and word reads; global storage; fixed low storage; scaled addresses; and addresses followed through stored words.

Overlapping widths matter. For example, displacement `0x15` lies within a word beginning at displacement `0x14`. Numeric consequences depend on byte order. Repeated stores and overwritten intermediate values remain part of the represented ordering, not merely final-state descriptions.

No explicit allocation, release, retain, or ownership transfer is identified. Address-like values are not proven to denote live objects. Unresolved targets have no assumed memory-management or global-preservation guarantees.

No rollback or explicit error reporting appears. A failed access or nonreturning invocation can prevent later effects after earlier writes have occurred. Failure atomicity is not established.

## Dependencies

Only F-e3c28c4d1e4a has a supplied opaque function identity. No opaque identities are available for the unresolved targets; none are invented.

| Interaction | Established evidence | Unresolved behavior |
|---|---|---|
| Initial indirect invocation | Target depends on incoming control-link state. | Identity, inputs, results, effects, termination. |
| Intermediate invocations | Ordered transformed arguments and primary/secondary result use. | Signatures, target equivalence, memory effects, ownership. |
| Final invocation | Four argument words with the specified origins. | Meaning, effects, errors, return behavior. |

No recursive dependency is established.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Width and bounded arithmetic

Under 32-bit bit-vector shifting, third argument 1 supplies `0x400` in its early transformed argument position. A value containing only bit 22 supplies zero there after truncation; this does not imply equivalent overall execution.

If the bounded-component input’s low seven bits are all set, bounded component is 508 and small base is 1016. If those bits are zero, small base is zero. No rejection prevents subsequent accesses at `0x14` and `0x15`.

### Captured fixed and global bases

If fixed byte `0x05` is captured as `0x40`, the bounded-component byte publication addresses `0x55`, and the link-capture word read addresses `0x94`. Later changes to `0x05` do not redirect these uses.

If the fixed `0x60` store changes the global address-base storage through overlap, publication still uses the base captured before that store.

### Publication ordering and boundary

If a scaled-payload destination overlaps its associated captured-global-base-plus-`0x34` destination, the scaled-payload word store occurs first; the displacement-`0x34` publication occurs after both intervening byte stores. Reversing those word stores is not equivalent.

With no overlapping byte effects, an identical word destination ends that repetition holding the link-derived scaled word, not scaled payload base.

The final displacement-`0x34` publication is followed by the fixed `0xA9` snapshot, not another scaled-payload store. An implementation must not append such a store to complete an incorrectly grouped sequence.

### Final-region observations

If the `0x3A` byte write overlaps the later doubled-payload-plus-`0x14` read, the final third argument reflects the post-write observation.

If an intervening calculated write changes fixed byte `0x67`, the next specified read observes the changed byte. Reusing the original `0xA9` low byte is not equivalent.

### Completion

The `0x3A` byte, halfword, and word publications retain their distinct widths. The ordered word publications `0x20`, `0x2F`, byte-derived value, and `0x20` cannot be collapsed into one final store.

If all operations and the final target return normally, the function completes without an explicit result. No success code is required.

## Uncertainties

The following remain **documented_only**:

- Application purpose and validity of the represented control-flow reconstruction.
- Dependency identities, signatures, incoming-state requirements, and termination.
- Byte order, alignment, address mapping, and actual overlap relationships.
- Signed overflow, signed left shifts, negative signed right shifts, and shift counts exceeding 31.
- Exact repeated-publication count.
- Object extents, ownership, lifetime, concurrency, and reentrancy.
- Ordinary-memory versus device-memory behavior.
- Fault behavior and normal-return guarantees.

Neither character-like constants nor link-like offsets resolve these unknowns.

## Evidence

Established behavior derives from explicit access widths, value transformations, call-result captures, address expressions, fixed-storage accesses, and their ordering in the supplied static representation.

In particular, the representation places each repeated scaled-payload word store before its associated byte, byte, and word publications, and ends the repetition region with the captured-global-base-plus-`0x34` word store. It also places the global-base capture before the fixed `0x60` store, the final third-argument snapshot after the fixed `0x3A` write, and distinct reads at fixed byte `0x67`.

Comments, prior prose, and reviewer feedback are not independent behavioral authority. No dependency inspection, implementation access, runtime execution, smoke run, or runtime tests have been performed.
