<!-- Trusted provenance: F-adaa952c636a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-adaa952c636a

## Purpose

F-adaa952c636a performs an ordered sequence of indirect dependency invocations, then directly reads and mutates memory through dependency-derived, loaded, and absolute addresses. It finishes with an unresolved four-argument indirect invocation and a nominal return without an explicit result.

**Established static evidence:** argument transformations, consumption of dependency results, memory-access widths, address relationships, repeated accesses, and ordering between represented effects.

**Inferred intent:** masks, shifts, and recurring offsets suggest packed-state manipulation. No application-level purpose, protocol, validated record layout, or ownership model is established.

This contract describes static evidence, not verified executable behavior. Incomplete calling conventions, unresolved targets, and machine-dependent arithmetic remain **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs and output

| Item | Width | Established use |
|---|---:|---|
| First input | 32 bits | Passed unchanged as the first explicit argument of the initial invocation. |
| Second input | 32 bits, represented as signed | Supplies initial arguments shifted left by 8 and 14 positions. |
| Return | No declared result | A nominal return follows the final indirect invocation if it returns. |

Neither explicit input is established to be a pointer, length, handle, or owned resource. No explicit success flag, error code, allocation, or output pointer is returned.

The explicit inputs are not a complete executable interface. The first target depends on incoming return-link state. Additional incoming register contents supply later arguments without an internal definition. Secondary result-register contents are consumed despite incomplete dependency result conventions.

Consequently, identical explicit inputs do not guarantee identical behavior. Incoming machine state, dependency effects, and accessed memory also matter.

### Widths and arithmetic

Direct accesses include unsigned 8-bit reads, 8-bit writes, 16-bit writes, and 32-bit reads and writes. Represented 64-bit dependency results contribute separate low and high 32-bit portions.

An 8-bit write retains the payload’s low eight bits; a 16-bit write retains its low sixteen. Unsigned bytes used as word payloads or address bases are zero-extended.

Arithmetic descriptions below use a **conditional 32-bit machine-bitvector interpretation**: a represented 32-bit intermediate retains its low 32 bits. This does not establish defined source-language behavior for signed overflow, negative left-shift operands, or overflowing signed multiplication.

Unsigned right shifts introduce zeros. A late right shift has a signed 32-bit operand and a count taken from the calculated address’s low eight bits. Its actual treatment for negative operands or counts of 32 or greater remains **documented_only**.

Byte order, alignment requirements, address wrapping, and memory mapping are not established.

### Preconditions

Normal completion requires every reached indirect target to be callable and every reached memory access to be permitted at its actual width and alignment. Incoming and secondary-register values must have meanings compatible with the actual calling convention.

No represented validation enforces these conditions. Low absolute addresses are accessed directly; their numerical size alone does not prove invalidity. Every preceding dependency, including the final target, must return for the nominal return to be reached.

## Behavior

### Dependency phase

The initial invocation receives the first input unchanged, followed by the second input shifted left by 8 and 14. Its target is formed by adding 0xffe to incoming return-link state.

Further indirect invocations form a long straight-line sequence. Their targets combine embedded address-like quantities with the same offset. The evidence does not establish whether these designate distinct functions, alternate entries, or another control-transfer mechanism.

Invocation order and result dependencies are observable constraints. Calls with unused results still occur. An invocation with no explicit arguments is not established to have no machine-level inputs or side effects. No consumed result is visibly interpreted as a success or failure indicator.

Argument preparation uses retained results, low and high halves of represented 64-bit results, secondary-register values, hidden incoming state, and explicit zeros. Transformations include:

- 32-bit left shifts, notably by 8 and 14;
- extraction of low 24, 22, or 19 bits before further shifts;
- unsigned 64-bit right shifts by 34, 36, and 44, equivalent to shifting the high word right by 2, 4, and 12;
- successive shifts whose earlier truncation cannot be undone;
- shifts of explicitly initialized zero values, without eliminating the calls receiving them.

The complete per-invocation argument trace is not enumerated here and remains **documented_only**. No dependency is assumed to preserve globals, shared memory, or resource lifetimes.

### Address quantities at the memory boundary

The following descriptive quantities distinguish retained values without assigning object types:

- **shifted base:** a dependency-derived word shifted left by 25;
- **multiplied base:** a later dependency result multiplied by 2²⁵;
- **compact quantity:** a dependency word shifted left by 8, masked to its low 15 bits, then shifted right by 6;
- **doubled compact base:** twice the compact quantity;
- **retained shifted word:** another dependency-derived word shifted left by 8;
- **shifted-result payload:** the dependency result underlying the multiplied base, shifted left by 26.

Under the conditional bitvector interpretation, the compact quantity is four times its contributing result’s low seven bits. It ranges from 0 to 508 in steps of four; the doubled compact base ranges from 0 to 1016 in steps of eight.

The final represented 64-bit dependency result supplies another high-word base and a low word scaled by 256.

The first direct mutations occur in this order: a 32-bit write of the shifted base at offset 0x14 from that final high word; an 8-bit write of the high word’s low byte at shifted-base offset 9; a 32-bit write of the multiplied base at offset 0x54 from the scaled final low word; and another 8-bit write at shifted-base offset 9, now carrying the shifted base’s low byte.

Both byte writes remain distinct effects, including when their payloads coincide.

### Clearing and address-dependent updates

The multiplied base’s offset-0x14 word is cleared. A byte is read from its offset 5, a word at doubled-compact-base offset 0x14 is cleared, and the zero-extended byte is written as a word at multiplied-base offset 0x34.

A subsequent 32-bit read from multiplied-base offset 0x14 is retained as another address quantity. It cannot unconditionally be replaced with zero: intervening accesses through other bases may alias the cleared word.

After another clear at doubled-compact-base offset 0x14, two separate byte writes at its offset 0x15 carry the retained read’s low byte.

The absolute byte at address 5 is then read and zero-extended as a base. An 8-bit write at absolute address 1 carries the doubled compact base’s low byte. Updates through the byte-derived base include an offset-0x15 byte write and an offset-0x54 word access.

In particular, the operation reads a 32-bit word at offset 0x54 from the zero-extended absolute byte. Call this the **retained word**. The same destination is subsequently overwritten with the earlier retained read from multiplied-base offset 0x14. Later references to the retained word use the captured value, not that overwritten destination.

Other updates use words loaded from offsets 0x74, write through offsets 0x24 and 0x54, and repeat byte writes at offset 9. Separate occurrences of the offset-0x74 word read remain separate observations.

### Absolute writes within the address-dependent region

Two absolute-address mutations are established, with dependencies and ordering independent of any interpretation of the surrounding fields.

First, the operation writes the shifted-result payload as a **32-bit word at doubled-compact-base offset 0x14**. It then writes the **retained word shifted left by one as a 32-bit word at absolute address 0x54**. Only after that absolute write does it perform **two separate 32-bit writes of the unshifted retained word at doubled-compact-base offset 0x14**.

Thus, the absolute-0x54 write is between the shifted-result write and both retained-word writes. It affects four bytes, addresses 0x54–0x57, rather than just the low byte.

Next, two separate **8-bit writes at doubled-compact-base offset 0x15** each carry the low byte of **four times the retained word**. After both writes, an **8-bit write at absolute address 0x15** carries the low byte of the **doubled compact base**.

The absolute-0x15 payload is therefore address-derived, not another copy of the four-times-retained-word payload. This absolute write follows both offset-0x15 byte writes and precedes the subsequent word write at offset 0x54 from four times the retained word.

Neither absolute destination is established to be disjoint from later calculated accesses. The absolute-0x54 word write and absolute-0x15 byte write must participate in alias analysis and later memory observations. Their effects cannot be discarded merely because the retained word and doubled compact base remain available internally.

### Loaded-base propagation and constants

Further address quantities derive from the retained word scaled by four and eight, a word read at doubled-compact-base offset 0x74 and scaled by two, and words reached through zero-extended byte bases.

This region writes words at offsets including 0x14, 0x34, 0x44, and 0x54, and bytes at offsets including 9, 0x0d, and 0x15. Loaded words become new bases without validation. Repeated byte reads at offset 5 are fresh observations, separated by mutations.

A later loaded word produces numerical value 0x3a at three widths: an 8-bit write at four times that word, a 16-bit write at eight times it, and a 32-bit write at offset 0x20 from its four-times base.

The quantity equal to four times the retained word is reduced by 0x96. Four times that post-subtraction quantity becomes the **calculated base**. Its offset-0x20 word receives, in order, 0x20, 0x2f, a zero-extended byte freshly read from calculated-base offset 4, and 0x20 again. The byte read follows the first two writes.

A separate global word is then read once and retained as the **global-derived base**. A 32-bit write of 0x20 follows at absolute address 0x60.

Repeated groups combine an offset-0x54 word write through a scaled base, an offset-0x19 byte write through the global-derived base, an offset-0x11 byte write through the calculated base, and an offset-0x34 word write through the global-derived base, in that order.

The first group uses eight times the retained word for its scaled base; subsequent groups use eight times the post-subtraction quantity. The global-derived base is retained rather than reloaded. Exact group multiplicity is not enumerated here and remains **documented_only**; the repeated writes are nevertheless distinct represented effects.

### Final read/write interleaving

For this region, **doubled loaded base** means the later loaded word scaled by two; **fourfold loaded base** means that same word scaled by four.

The opening observations are a 32-bit read at absolute address 0xa9 and a 32-bit read at fourfold-loaded-base offset 0x74. An 8-bit write at absolute address 0x3a follows, carrying the low byte of eight times the post-subtraction quantity plus 0x30.

Only after that byte write are words read from doubled-loaded-base offset 0x14 and calculated-base offset 4. Both are retained for later use. If absolute address 0x3a overlaps either word, these reads observe the intervening byte mutation.

Subsequent byte writes affect doubled-loaded-base offset 0x0d and calculated-base offsets 8, 0x0d, and 9. The offset-8 byte receives 0x6c. A word at doubled-loaded-base offset 0x54 receives that base itself.

### Three fresh reads of absolute byte 0x67

The low byte of the retained absolute-0xa9 word is written to absolute address 0x67. The next represented observation is a 32-bit read at doubled-loaded-base offset 0x44. Only afterward is byte 0x67 freshly read for an 8-bit write at absolute address 0x21.

The loaded offset-0x44 word also supplies an **8-bit write at calculated-base offset 0x10** and a 32-bit write at global-derived-base offset 0x54. A byte at doubled-loaded-base offset 1 receives the low byte of its variable-count signed right-shift result. The global-derived offset-0x54 word is then overwritten with the calculated base.

A word is read at calculated-base offset 0x40. Later word writes affect global-derived-base offsets 0x74 and 0x44 and calculated-base offset 0x10. The latter is a full 32-bit write, distinct from the earlier byte write at the same offset.

The **second fresh read of byte 0x67** supplies an 8-bit write at calculated-base offset 9. The operation then writes a retained byte at doubled-loaded-base offset 9, writes the retained absolute-0xa9 word at calculated-base offset 0x44, and reads a word at calculated-base offset 0x54.

The **third fresh read of byte 0x67** supplies another byte write at calculated-base offset 9. These three reads cannot be replaced with one cached payload: intervening writes may alias 0x67, and the memory may have externally observable read semantics.

### Remaining mutations and final invocation

The latest word read at calculated-base offset 0x54 becomes another destination base. Its offset-0x0d byte is updated, and the earlier retained word from doubled-loaded-base offset 0x14 is restored at doubled-loaded-base offset 0x54.

A fresh word read at calculated-base offset 0x14 supplies a later byte payload. Other writes affect doubled-loaded-base offset 0x11 and calculated-base offsets 9 and 0x44. The offset-9 byte now receives the low byte of the latest loaded destination base rather than another read of 0x67.

A word read at doubled-loaded-base offset 4 supplies a **new base**. A 16-bit write of 0x65 occurs at twice that base. A word at new-base offset 0x64 is retained; a byte at the previous destination base’s offset 0x11 is written; and decimal 100 is written as a word at that destination’s offset 0x54. A word at new-base offset 0x74 is then retained.

A further word read at doubled-loaded-base offset 0x64 supplies a destination base. Final direct writes include a byte at doubled-loaded-base offset 9, a word at that newly read destination’s offset 0x54, and a word at twice the retained new-base offset-0x64 value.

The final unresolved invocation receives:

1. 0x72;
2. the retained word read at new-base offset 0x64;
3. the earlier word read at doubled-loaded-base offset 0x14, after the absolute-0x3a write;
4. the retained word read at new-base offset 0x74.

These are retained arguments, not established reloads at invocation time. A nominal no-result return follows if the target returns.

## Side effects

The representation establishes access widths and address relationships, not disjoint fields or declared records.

An offset-0x14 word overlaps an offset-0x15 byte. An offset-0x10 word overlaps an offset-0x11 byte. An offset-4 word overlaps an offset-5 byte. Absolute writes at 0x15 and 0x54 can likewise overlap calculated accesses. Numerical results after partial-byte mutations depend on byte order.

No direct allocation, release, reference counting, ownership transfer, or lifetime guarantee is established. Unknown dependencies may affect resources and shared state.

No explicit locking, rollback, transaction, or memory-ordering protocol is visible. There is no explicit error-reporting or recovery path. Faults, invalid targets, or nonreturning dependencies may interrupt execution without undoing earlier effects.

## Dependencies

The supplied identity mapping verifies only **F-adaa952c636a**. No verified opaque function IDs are available for its indirect dependencies. Their identities remain **documented_only**; no substitute IDs are invented.

Different invocation sites consume 32-bit results, portions of represented 64-bit results, and secondary-register values. Complete calling conventions and preservation obligations are unknown.

No dependency is assumed to preserve globals, validate addresses, own or release memory, or return normally.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Initial truncation

Under the 32-bit bitvector interpretation, a second input of 1 supplies initial shifted arguments 0x100 and 0x4000. A second input of 0x01000000 supplies zero for both. The first input remains unchanged.

### Compact extraction

If the contributing result’s low seven bits are all set, the compact quantity is 508 and the doubled compact base is 1016. Higher bits do not affect the extraction. Neither value establishes address validity.

### Absolute-0x54 payload and order

If the retained word is 0x12345679, the 32-bit payload written at absolute address 0x54 is 0x2468acf2. Acceptance requires that write after the shifted-result word write at doubled-compact-base offset 0x14 and before both writes of 0x12345679 at that offset.

A byte write of 0xf2 at 0x54 is not equivalent.

### Absolute-0x15 overlap

If the doubled compact base is zero and the retained word is 0x12345679, the two offset-0x15 byte writes both target absolute address 0x15 and carry 0xe4. The following absolute-0x15 byte write carries zero.

In ordinary writable memory, immediately after this three-write sequence, that byte is zero. Retaining only the two 0xe4 writes or omitting the final zero write changes behavior.

### Later alias observations

If a later calculated word read targets 0x54 and no intervening mutation changes its bytes, ordinary memory exposes the earlier absolute-0x54 word payload. Similarly, a later byte read targeting 0x15 observes the absolute-0x15 mutation unless subsequently overwritten.

### Final-region observations

If the absolute-0x3a write overlaps a later word read, that read must occur after the mutation. If a write between the second and third reads of 0x67 changes that address, those reads can supply different bytes.

Acceptance also distinguishes the early 8-bit write at calculated-base offset 0x10 from the later 32-bit write there.

### Partial completion

A nonreturning dependency prevents subsequent effects. A later fault does not establish rollback of earlier writes. Normal return exposes no additional success criterion.

## Uncertainties

The following remain **documented_only**:

- executable fidelity and complete calling conventions;
- dependency identities, hidden inputs, and dependency effects;
- the unenumerated complete invocation trace and repeated-group multiplicity;
- byte order, alignment, address mappings, and memory-access semantics;
- signed-overflow and variable-count-shift behavior;
- semantic layouts, ownership, concurrency, and reentrancy;
- final target resolution and return behavior.

These uncertainties do not make the absolute-0x54 and absolute-0x15 mutations optional. Their widths, payload dependencies, and relative ordering are established static observations.

## Evidence

Evidence is limited to the supplied function representation: explicit argument expressions, widths, arithmetic, masks, result consumption, memory accesses, and their represented order.

The address-dependent region establishes a 32-bit absolute-0x54 write between the shifted-result and retained-word writes, followed later by an 8-bit absolute-0x15 write after two four-times-retained-word byte writes.

The final region establishes the write-before-read ordering around 0x3a, three distinct reads of byte 0x67, and different-width writes at calculated-base offset 0x10.

Comments, prior prose, and reviewer assertions are not independent evidence of purpose or runtime validity. No external implementation inspection, executable verification, or runtime testing has been performed.
