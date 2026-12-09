<!-- Trusted provenance: F-76bb5ca58def; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-76bb5ca58def

## Purpose

F-76bb5ca58def performs an ordered sequence of unresolved indirect invocations, transforms returned bit patterns, mutates memory through derived and fixed addresses, and ends with an unresolved four-argument indirect transfer.

No application-level purpose is established. The visible constants do not establish text production; self-address stores do not establish a collection or ownership protocol. The contract therefore describes access widths, data dependencies, ordering, and completion conditions without assigning domain meanings.

**Evidence status:** Static analysis of the supplied representation only. No runtime tests have been performed. Statements about actual execution remain conditional on the accuracy of the represented boundary, calling convention, arithmetic, and memory accesses.

## Interface

### Explicit inputs and completion

The represented interface accepts three opaque 32-bit values: **first input**, **second input**, and **third input**. Semantic types, signedness, and valid ranges are unknown.

The first indirect invocation receives these values unchanged and in order, followed by a fourth argument derived from implicit incoming state. The visible body does not subsequently refer directly to the explicit inputs. This does not make subsequent behavior independent of them: dependencies may retain information or change shared state.

There is no represented return value, success flag, error code, output length, or ownership-bearing result. Normal completion occurs only if execution reaches the final indirect invocation and that invocation returns as represented.

### Implicit inputs

Execution also depends on:

- An incoming execution-context word used to select the first target, with a represented displacement of 0xFFE.
- An incoming 32-bit word shifted left by five for the first invocation’s fourth argument.
- Ordinary and secondary result channels from unresolved invocations.
- Memory contents read after earlier calls and direct mutations.
- An unresolved final control-transfer destination.

Identical explicit inputs do not determine an identical access trace or outcome.

### Widths and address interpretation

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. Ordinary address-forming arithmetic is predominantly 32-bit.

In this document, the **conditional bit-pattern model** retains the low 32 bits after 32-bit multiplication, addition, subtraction, or left shift. Unsigned right shifts insert zeros. This model supports conditional examples; it does not resolve actual instruction semantics or make signed overflow portable.

Byte stores retain the low eight bits. Halfword stores occupy two bytes; word stores occupy four. Explicit unsigned byte loads widen to values between 0 and 255. A 64-bit result’s low and high words are defined by numerical significance, not by memory byte order.

Byte order, alignment requirements, and actual address-wrap behavior are **documented_only**.

### Preconditions and ownership

Every reached indirect target must support the actual invocation convention. Every reached memory access must be valid for its width and access mode, including very low fixed addresses and addresses constructed from byte values.

No visible validation enforces these conditions. There is no established allocation requirement, ownership transfer, lifetime guarantee, or release obligation. Unknown dependencies must not be assumed to preserve globals or retain, acquire, or release memory.

## Behavior

### Invocation phase

The first invocation forwards the explicit inputs and the shifted implicit word. A long straight-line sequence of further indirect invocations follows. The represented caller contains no conditional branch or loop selecting among these calls; dependencies may nevertheless branch, fail, or not return.

Observable properties of this phase include:

- Earlier results influence later arguments, including across intervening invocations.
- Some calls have no represented explicit arguments.
- Some results are discarded.
- Argument groups include repeated transformed values, literal zeros, high result words, and secondary result-channel values.

Neither an omitted argument list nor a discarded result establishes purity. Removing, merging, or reordering calls is not justified.

Recurring transformations include a low result word shifted left by eight, an unchanged high word, and a low word shifted left by fourteen. Other sites transform high words, mask fields before shifting, or shift an entire 64-bit result before narrowing.

The mask widths include 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits. Masking and truncation order matter. For example, a 64-bit logical right shift by 36 selects the high word shifted right by four. Two successive 32-bit left shifts by 28 yield zero under the conditional model; discarded bits cannot reappear.

Several retained quantities are explicitly initialized to zero and remain zero through their represented shifts. Secondary result channels without complete producer contracts remain **documented_only**, not implicit zeros.

### Entry to direct mutation

The following descriptive quantities identify important access relationships:

- **Final pair:** the low and high words of the last represented 64-bit result before direct mutation.
- **Shifted base:** an earlier result shifted left by 25.
- **Scaled base:** a different earlier result multiplied by \(2^{25}\).
- **Compact index:** an earlier result shifted left by eight, masked to 15 bits, then logically shifted right by six.
- **Compact base:** twice the compact index.
- **Retained shifted word:** another earlier result shifted left by eight.

Under the conditional model, the shifted base’s low byte is necessarily zero. The compact index is a multiple of four between 0 and 508; the compact base is a multiple of eight between 0 and 1,016. These ranges establish no access-safety guarantee.

The initial effects have a definite order:

1. A word at final-high-word plus 0x14 receives the shifted base.
2. A byte at shifted-base plus nine receives the final high word’s low byte.
3. A word at 256 times the final low word plus 0x54 receives the scaled base.
4. The same shifted-base byte receives the shifted base’s low byte—zero under the conditional model.

Both byte writes are part of the represented trace.

The function then clears the scaled base’s offset-0x14 word, reads its unsigned byte at offset five, clears the compact base’s offset-0x14 word, and stores the widened byte into the scaled base’s offset-0x34 word. It reloads the scaled base’s offset-0x14 word, clears the compact field again, and performs two byte writes at compact-base plus 0x15 using the reloaded word’s low byte.

The reload is not guaranteed to return zero. Intervening stores through other bases can overlap it.

### Fixed-address input at 0x05 and relationship mutation

Only after those initial mutations and duplicate compact-base byte writes does the function read fixed address **0x05** and convert the value to a 32-bit access base. The underlying fixed symbol’s declaration is absent, so its original access width is **documented_only**.

This is a live memory input, not an entry-time constant. Earlier direct writes may affect it through aliasing.

After that read, fixed byte address **0x01** receives the compact base’s low byte. The newly read base is used for a byte write at offset 0x15 and subsequently for a word read at offset 0x54. The old offset-0x54 word is retained before that field is replaced by the earlier scaled-field reload.

Call the retained old word the **relationship base**. Later effects use its scaled forms, self-address stores, and fields reached from other derived bases. They include:

- Two self-address word stores at relationship-base plus 0x24, interleaved with byte writes elsewhere.
- A word write at fixed **0x54** containing twice the relationship base.
- Replacements of the compact base’s offset-0x14 word, including repeated writes of the relationship base.
- A byte write at fixed **0x15** containing the compact base’s low byte.
- Accesses through four times the relationship base and values loaded through offsets four, 0x64, and 0x74.
- Word accesses whose base is obtained by widening an unsigned byte and adding 0x74.

Loads in this region observe memory at their respective positions. Repeated-looking field accesses are not interchangeable with retained earlier results.

### Access-layout inventory

The following offsets occur in explicitly represented accesses. They are not a shared structure declaration.

| Width | Observed base-relative offsets |
|---|---|
| 8 bits | 0, 1, 5, 8, 9, 0x0D, 0x10, 0x11, 0x15, 0x19 |
| 16 bits | 0 |
| 32 bits | 0, 4, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74 |

Offset 0x10 has both byte and word writes. Offset 0x20 has explicit word writes. Bases can differ or overlap; neither a common object size nor disjoint fields is established.

### Constants and publication-base capture

A later unsigned-byte-derived word load produces a **selected link**. Its doubled value becomes the **tail base**; its quadrupled value becomes the **publication link**.

The function stores 0x3A as a byte at four times the selected link, as a halfword at eight times that link, and as a word at publication-link plus 0x20.

Define the **adjusted relationship** as four times the relationship base minus decimal 150, and the **publication address** as four times that adjusted relationship. Its offset-0x20 word receives, in order:

- 0x20;
- 0x2F;
- the widened then-current unsigned byte at publication-address plus four;
- 0x20 again.

Only after this sequence does the function read a 32-bit value at fixed address **0x087FBBBC**. That captured value is the **publication base**, retained throughout the repeated region. Earlier stores may have changed the fixed-address word before capture.

Following capture, fixed word address **0x60** receives 0x20.

### Repeated publication region

A preliminary publication group writes the publication link into a word at eight times the relationship base plus 0x54. It then publishes:

- The publication address’s low byte at publication-base plus 0x19.
- The publication base’s low byte at publication-address plus 0x11.
- Eight times the relationship base at publication-base plus 0x34.

Subsequent repeated groups use eight times the **adjusted relationship** instead of eight times the relationship base. Within each group, the relationship-word write precedes the two byte writes, which precede the publication-base offset-0x34 word write.

The publication base and byte payloads are retained values, not fresh reads of 0x087FBBBC. Aliasing stores can alter that fixed location without changing the already captured base.

The exact independently verified repetition count is **documented_only**. The represented repetition must not be collapsed into one group for an observed, faulting, concurrently accessed, or memory-mapped access trace.

### Tail captures and fixed-address mutations

Immediately after the repeated region, the function captures the 32-bit value at fixed address **0xA9**. It next reads the word at publication-link plus 0x74. Both reads occur after the repeated writes and can reflect their aliases.

Fixed byte address **0x3A** then receives the low eight bits of eight times the adjusted relationship plus 0x30. This is a computed byte write, distinct from the earlier stores whose payload is 0x3A.

After that fixed write, the function captures the tail base’s offset-0x14 word and the publication address’s offset-four word. The former is retained for restoration and the final invocation.

Before publishing to fixed 0x67, the function performs byte writes at tail-base plus 0x0D and publication-address offsets eight, 0x0D, and nine, including the literal 0x6C at offset eight. It also stores the tail base into its own offset-0x54 word.

Fixed byte **0x67** then receives the low byte of the captured 0xA9 word. The next represented memory operation reads the tail base’s offset-0x44 word. Only afterward is the then-current byte at **0x67** copied to fixed byte **0x21**.

The value copied to 0x21 must therefore be described as a read of current storage, not as direct forwarding of the retained 0xA9 word.

### Intervening tail accesses and later 0x67 reads

After the copy to 0x21, intervening effects include:

- A byte write at publication-address plus 0x10.
- A word write at publication-base plus 0x54.
- A computed byte write at tail-base plus one.
- A replacement word write at publication-base plus 0x54.
- A word read at publication-address plus 0x40.
- Word writes at publication-base plus 0x74, publication-address plus 0x10, and publication-base plus 0x44.

The computed byte uses a signed right shift of the previously loaded tail offset-0x44 word. Its shift count is the publication address’s low byte. Out-of-range counts and negative-value shift semantics require target-specific resolution.

Only after these accesses is **0x67 read again**, with the byte stored at publication-address plus nine. A tail-base offset-nine byte write and a publication-address offset-0x44 word write follow, the latter carrying the captured 0xA9 word. The function then reads the publication address’s offset-0x54 word before **another read of 0x67**, again used for an offset-nine byte write.

These reads are separate observable inputs. Intervening word or byte stores may overlap 0x67, so neither later read is guaranteed to equal the initially published byte or the byte copied to 0x21.

### Remaining tail and final transfer

The newly loaded publication offset-0x54 word becomes a further mutation base. The function writes byte fields through it, restores the retained tail offset-0x14 word into tail-base plus 0x54, and captures the publication address’s offset-0x14 word for another byte payload.

Further replacements include publication-address plus nine and plus 0x44. A word loaded from tail-base plus four supplies the address for a halfword store of **0x65** at twice that loaded value.

Subsequent accesses include:

- A word read at offset 0x64 from that loaded base.
- A byte write and a word store of decimal **100** through the further mutation base.
- A later word read at offset 0x74 from the loaded base.
- A word read at tail-base plus 0x64.
- A tail-base offset-nine byte write.
- A word write through the latter offset-0x64 result.
- A word write at twice the previously loaded offset-0x64 value.

The final unresolved destination receives four represented arguments, in order:

1. 0x72.
2. The word loaded from offset 0x64 of the base obtained through tail-base plus four.
3. The retained tail-base offset-0x14 word captured after the fixed 0x3A write.
4. The later word loaded from offset 0x74 of that same base.

No callback, dispatcher, or nonreturning-transfer semantics are established.

## Side effects

Observable effects comprise indirect invocations, their unknown effects, ordered direct reads and writes, and final control transfer.

There is no visible transaction, rollback, cleanup, validation, or error translation. A failed access or nonreturning dependency can leave any preceding effects completed.

Aliasing is unrestricted by the evidence. Fixed reads at 0x05, 0x087FBBBC, 0xA9, and 0x67 are therefore time-sensitive memory inputs, not immutable configuration.

Atomicity, synchronization, reentrancy, and thread safety are **documented_only**. No allocation or release operation is identified reliably, and unknown dependencies may affect resources.

## Dependencies

The supplied map identifies F-76bb5ca58def only. No opaque function IDs are supplied for its indirect destinations; none are invented here.

All invoked destinations remain **unresolved dependencies**. Their target identities, implicit inputs, result channels, global preservation, ownership effects, failure behavior, and termination are **documented_only**. Similar target-selection expressions do not establish that sites invoke the same dependency.

## Acceptance examples

These are conditional acceptance criteria, not executed tests.

1. **Entry forwarding.** With implicit incoming word three, the first invocation receives the three explicit inputs unchanged, followed by 96 under the conditional model.

2. **Word separation.** A result with low word one and high word two supplies 256, two, and 16,384 to a represented low-left-eight, high-word, low-left-fourteen argument group.

3. **Truncation.** Shifting 0x01000000 left by eight as a 32-bit operation yields zero under the conditional model. Later right shifts cannot recover the discarded bit.

4. **Reachable duplicate-byte trace.** If the final high word’s low byte is 0xAB, the initial shifted-base offset-nine writes carry 0xAB and then zero. A second payload of 0xCD is impossible under the conditional model.

5. **Unsigned widening.** If the scaled-base offset-five byte is 0xFE and relevant accesses do not alias, its offset-0x34 word receives 254.

6. **Late fixed-base observation.** If a preceding store changes 0x087FBBBC, the publication base is the word present when that fixed read occurs, not its entry-time value. Later changes do not replace the retained base.

7. **Tail publication without intervening aliasing.** If the captured 0xA9 word is 0x123456AB and no intervening access changes 0x67, that byte receives 0xAB, the copy to 0x21 carries 0xAB, and both later reads carry 0xAB.

8. **Tail publication with aliasing.** If an intervening word write changes 0x67 before a later read, that read uses the changed byte. Reusing the original 0xAB would not satisfy the represented access behavior.

9. **Partial completion.** A nonreturning dependency prevents later caller operations. A later fault has no established rollback of completed effects.

## Uncertainties

The following remain **documented_only**:

- Application purpose and semantic input types.
- Execution boundary, target resolution, and calling convention.
- Secondary-result producers and dependency contracts.
- Target overflow, shifting, byte order, alignment, and address semantics.
- Original access width of the undeclared fixed symbol at 0x05.
- Validity and intended meaning of fixed and low-address accesses.
- Layouts, aliases, ownership, and lifetimes.
- Independently verified repeated-group count.
- Fault recovery and final-transfer return behavior.

**[INFERENCE]** Masks and shifts may process packed fields; self-address stores may maintain relationships. Neither inference establishes a domain contract.

## Evidence

The supplied static representation supports the input widths, invocation ordering, arithmetic transformations, access inventory, ordered fixed-address captures, repeated publications, tail mutations, and final argument dependencies described here.

The arithmetic constraints in the acceptance examples follow conditionally from the stated 32-bit model. Executability, valid memory, dependency purity, ownership, and successful completion are not established.

Embedded comments and prior prose provide no independent authority. No implementation inspection beyond the supplied representation, tool execution, runtime testing, or acceptance-test execution was performed.
