<!-- Trusted provenance: F-a56eefd1bfb5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a56eefd1bfb5

## Purpose

F-a56eefd1bfb5 performs a finite sequence of indirect calls, memory reads, and computed-address writes, followed by an unconditional repeating call-and-write sequence. The supplied representation has no normal-return path.

The established operation is an ordered sequence of effects. Initialization, device control, and reset are possible interpretations, but none is established by the accesses or storage names.

This contract distinguishes:

- **Established static evidence:** behavior directly represented in the supplied material.
- **Inferred intent:** possible explanations, not acceptance requirements.
- **documented_only:** unresolved behavior that must not be replaced with an assumption.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented type and width | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the displayed body. |
| Second | Opaque 32-bit value | No explicit use in the displayed body. |
| Third | Pointer to a signed 16-bit quantity; numeric address calculations represented at 32 bits | Direct write destination, numeric address input, and indirect-call argument. |
| Fourth | Opaque 16-bit value | Repeated opening halfword stores. |

The third argument does not establish an array, allocation extent, or ownership transfer. The body does not visibly read its initial pointed-to halfword.

The absence of explicit uses of the first two arguments does not resolve their role in the actual machine-level interface.

### Additional incoming state

The representation consumes three values beyond the four listed arguments:

- A 32-bit execution-context value contributing to the first call target.
- A 32-bit value shifted left by four for the first call.
- A signed 16-bit value shifted left by five for opening halfword stores.

Their acquisition, validity, and caller obligations are **documented_only**.

### Outputs, errors, and preconditions

No return value or normal completion is represented. If all preceding operations complete, execution reaches an endless loop.

There is no displayed validation, error status, exception translation, rollback, or cleanup path. A nonreturning dependency or failed access prevents later effects from being reached.

Continued execution requires:

- Writable storage at all computed destinations, including address zero.
- Readable selector bytes, computed words, and shared storage.
- Executable indirect targets under the actual calling convention.
- Valid dependency-produced primary and additional result channels.

These are environmental requirements, not conditions checked by the function.

## Behavior

### Widths, arithmetic, and layouts

Explicit memory accesses use 8-, 16-, or 32-bit widths. Address arithmetic and ordinary scalar calculations are represented at 32 bits. Some call results contain two 32-bit portions represented together as a 64-bit result.

A narrowed halfword or byte retains the low 16 or low 8 bits. Unsigned right shifts introduce high-order zeros. Numeric pointer scaling is not element indexing: twice an address is not that address plus two bytes.

Signed left shifts, signed multiplication overflow, and pointer/integer conversions prevent a general claim of portable wrapping semantics. Examples using 32-bit wrapping state that condition explicitly.

Endianness, alignment behavior, access atomicity, and device-memory semantics are **documented_only**. Ordering below concerns separately represented operations; it does not impose an otherwise unspecified evaluation order between operands within one combined expression.

### Opening calls and halfword stores

Four indirect calls precede the first explicit store:

1. A call receives twice the numeric third-argument address and the additional 32-bit incoming value shifted left by four.
2. A call has no displayed explicit arguments.
3. A call receives twice the third-argument address in both displayed argument positions.
4. Another call has no displayed explicit arguments.

Let **P** denote the third-argument numeric address, **V** the fourth argument, and **H** the low 16 bits of the additional signed input shifted left by five.

The opening halfword trace is:

- V at twice P, then H at P.
- Eight pairs at 128 times P and 64 times P, in that destination order:
  - One pair writes V, then H.
  - Three pairs write V, then the low 16 bits of P shifted left by seven.
  - Four pairs write zero, then that same narrowed shifted-address value.

No calls intervene between these stores. Aliasing does not remove repeated accesses or change their order.

### Three shared-source evaluations and six clears

The shared 32-bit clearing source is evaluated **three separate times before the clearing stores**:

| Evaluation order | Captured use |
|---|---|
| First | Retained value for the final four clearing addresses. |
| Second | Address of the second clear, using scale factor 32. |
| Third | Address of the first clear, using scale factor 64. |

The six 16-bit zero stores then occur in this order:

1. At 64 times the third evaluation.
2. At 32 times the second evaluation.
3. At 1,048,576 times the first evaluation.
4. At 524,288 times the first evaluation.
5. Again at 1,048,576 times the first evaluation.
6. Again at 524,288 times the first evaluation.

The absence of intervening calls does not establish equal read values or ordinary-memory behavior. Conversely, the final four addresses reuse the first captured value; they do not reread shared storage.

### Repeated-clear state and early call chains

A separate shared location, called the **repeated-clear state** here, receives zero immediately after those six stores. It receives zero at five distinct points in the finite prefix. Its independently declared storage width is unavailable.

The early call chains include zero-valued argument groups and result forwarding. One 32-bit result is passed onward both unchanged and shifted left by eight. Later calls consume earlier results, including separately consumed low and high 32-bit portions.

These calls are ordered dependencies, not independent notifications. Their side effects and preservation properties remain unresolved.

### Result-derived halfword region

The next region alternates calls with halfword writes. Several high 32-bit result portions are shifted left by 16 to form numeric address candidates.

For a candidate **A**, represented destinations include:

- Twice A.
- A plus the unsigned offset obtained by masking A to 24 bits and shifting right by 14.
- A itself.
- 256 times A.
- A returned displacement plus 256 times A.

The masked quantity supplies an arithmetic offset, not a memory read.

Written values include zero, retained halfwords, narrowed results, and narrowed shifted addresses. An early doubled-address destination is cleared and then overwritten with the low halfword of its candidate shifted left by two. Later groups retain earlier halfwords across calls and write them at newly calculated destinations.

Under conditional 32-bit wrapping arithmetic, a candidate formed by shifting a word left by 16 has zero low 16 bits. Further left shifts therefore still narrow to zero. This does not eliminate the calls or accesses.

Another retained halfword comes from a 30-bit mask, an unsigned right shift by 20, and a left shift by 15 before narrowing. Its value is either zero or 0x8000.

The region concludes with further scaled halfword stores and repeated clears before another zero assignment to the repeated-clear state.

### Literal zero-address and returned-pointer clearing

A following region explicitly initializes address-producing quantities to zero. Calls occur without changing those captured quantities in the displayed dataflow.

Twelve 16-bit zero stores consequently target numeric address zero:

- Four from two doubled-address/direct-address pairs.
- Eight from additional scaled-zero expressions.

These are writes, not null checks or empty operations.

A later two-part result is forwarded to another call. A returned pointer is then cleared at twice its numeric address and at the pointer itself.

Four further call groups expose additional outgoing pointer values. The first three groups each lead to two doubled-address/direct-address clearing pairs; the fourth leads to one pair. The validity and lifetime of these additional result channels are **documented_only**.

### Byte selectors, direct bases, and word fields

Much of the remaining prefix alternates calls with selected byte writes.

A **byte-selected destination** loads an unsigned 8-bit value from a computed selector address, treats that value numerically, and writes at that value plus 17. Such destinations range from address 17 through address 272 inclusive.

Selector sources include one plus scaled dependency results, retained values, and computed record-like addresses. Values written include low bytes of words, arithmetic results, right-shifted retained values, and zero. Selectors are repeatedly reloaded after calls; an earlier selector must not substitute for a later explicit read.

Not every byte-store base is a selector. Other accesses use a shared numeric address, a word-derived base, or a directly computed base without loading an intervening byte.

The region also contains 32-bit stores at offset 20 from scaled bases. Local groups access words at offsets zero and four and pass an address at offset 12. These offsets do not establish a complete record schema.

Other visible effects include:

- Paired byte writes at offsets 17 and one from the same direct base, in that order.
- A direct byte write of eight at offset 17, followed by calls, then a write of five at that offset.
- A byte write at offset 28 from a result scaled by four.
- Separate 32-bit reads at numeric address 68, passed to calls or copied to computed destinations.
- A later word read at address 68 plus a result-derived unsigned offset; this is not necessarily another read of address 68.

### Secondary-state chronology

A second shared state location, called the **secondary state**, has the following chronology. Its reads supply 32-bit computations; its independently declared storage width is unavailable.

1. **Initial zero assignment.** Immediately after the fourth additional-pointer clearing group, the secondary state receives an expression that evaluates to zero. This precedes the long byte-selected region.
2. **First captured read.** Much later, after intervening calls and byte/word operations, the secondary state is read and retained. Calls intervene before that captured value, shifted left by five, is stored as a 32-bit word at offset 20 from a dependency-derived base scaled by four.
3. **Second zero assignment.** After additional selected-byte operations and calls, the secondary state is assigned zero again.
4. **Fresh read after calls.** Five calls follow that assignment. A 32-bit zero store then occurs at offset 20 from a result scaled by four, and the secondary state is read again. This new snapshot survives later calls. Its low byte and its unsigned right shift by 22 supply two byte writes described below; its shifted forms also supply call arguments.
5. **Separately scaled destination read.** After further calls, a word is loaded using a captured address-bearing value scaled by 64. That word is stored at four times its numeric value plus 20. Only then is the secondary state freshly evaluated to form a destination base scaled by 33,554,432. Across subsequent calls, that computed base is retained, and the previously loaded word is stored at that base plus 20.

Neither zero assignment establishes what a later read returns. The three described reads are not one snapshot. The first shifted word store uses its earlier capture; the final scaled destination uses the later evaluation.

### Address-bearing shared-state chronology

A distinct **address-bearing shared location** supplies numeric bases. Its declared width and alias relationships are unresolved. Its evaluations must be distinguished from unsigned-byte selector loads.

Its relevant chronology is:

1. During the long selected-write region, it is read and numerically converted for a byte clear at that value plus 17. This clear does **not** load a selector byte from that value.
2. Calls and other selected-byte operations follow. The captured value also supplies call arguments and later contributes to a separate selector-source address at twice that value plus one.
3. After the secondary state's second zero assignment and fresh capture, more calls occur. The address-bearing location is freshly evaluated directly as the base for a byte write at offset 17. The value written is the low byte of the captured secondary-state value. Again, there is no selector-byte load.
4. After further calls, the address-bearing location is read again and captured. At this newly captured base plus 17, the body writes the low byte of the retained secondary-state value shifted right by 22.
5. Five more calls intervene. The final captured address-bearing value—not a fresh shared read—then supplies the address of a 32-bit word read at 64 times that value.

Calls may alter either shared location. Fresh shared evaluations must remain fresh; explicitly captured values must retain their specified uses.

### Late state and terminal transition

Late in the prefix, an unsigned dependency result is shifted right by 18 and assigned to another shared location. The captured shifted value lies between zero and 16,383; shifting that capture right by 19 yields zero. This arithmetic fact does not imply the shared location remains unchanged across calls.

Further calls, selected clears, and word stores occur before loop entry.

Immediately before the loop, the body:

- Takes a dependency result shifted left by two.
- Reads an unsigned selector byte at address one.
- Writes the low byte of the shifted result at selector plus 17.

The terminal loop has ten indirect calls per iteration, with no displayed exit.

The **first call target changes between initial entry and steady state**:

- The first iteration uses a computed target carried from the finite prefix.
- Each later iteration uses a different computed target carried from the end of the preceding iteration.

These are distinct represented numeric target calculations. No resolved dependency identity or semantic equivalence is established.

Each iteration preserves this order:

1. The first call receives the current shifted result and the retained selector shifted left by 18.
2. Four further calls occur.
3. The byte at address one is reread.
4. A byte is written at that newly read selector plus 17.
5. A call receives the latest primary result shifted left by two.
6. Four further calls occur.
7. The final primary result shifted left by two supplies the next iteration's first argument.

The first in-loop store uses the low byte of the pre-loop shifted result after an unsigned right shift by 22. Its retained source is then explicitly set to zero. Subsequent in-loop stores write zero, while selectors continue to be reread.

## Side effects

The direct effects include ordered halfword, byte, and word writes; selector and word reads; separate shared-location evaluations; and repeated shared-state assignments separated by calls.

Repeated accesses remain distinct observable events. Aliasing may change later reads or final ordinary-memory contents. There is no transaction boundary or represented undo operation.

No explicit allocation or release is identified. Indirect dependencies may nevertheless allocate, release, or invalidate storage. Ownership, extent, lifetime, and release obligations for argument-derived and dependency-derived addresses are **documented_only**.

No synchronization, interrupt exclusion, memory barrier, or preservation of unrelated state is established.

## Dependencies

The supplied map identifies only F-a56eefd1bfb5. It provides no opaque IDs for indirect dependencies. Their identities remain **documented_only**; assigning invented IDs would imply unsupported resolution.

The visible dependency contract consists of call ordering, computed target selection, displayed arguments, and consumed result channels:

- Calls consume zeros, captured reads, shifted values, and prior results.
- Results include primary 32-bit values, paired 32-bit portions, and additional outgoing values.
- Calls without displayed arguments do not establish an argument-free machine interface.
- Distinct computed targets do not establish distinct underlying services.
- The terminal first-call target has an initial-entry form and a different steady-state form.

No dependency is assumed to preserve globals, selectors, pointed-to storage, or ownership.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening values.** With permitted destinations, representable arithmetic, fourth argument 0x1234, and additional signed input three, the first stores write 0x1234 at twice P and 0x0060 at P. The eight scaled pairs follow separately.

2. **Three clearing-source reads.** If the first, second, and third evaluations return one, two, and three, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one shared snapshot would violate this trace.

3. **Opening aliasing.** If P is zero and address-zero writes are permitted, every opening destination aliases zero. All stores still occur; the final opening store writes zero.

4. **Conditional narrowing.** Under wrapping 32-bit arithmetic, shifting 0x12345678 left by 16 produces 0x56780000. A further left shift by eight narrows to a zero halfword.

5. **Selector versus numeric base.** A selector byte of 0xFE selects address 0x10F. An address-bearing shared value of 0x1000 instead supplies direct base-plus-17 address 0x1011; it is not first narrowed to a selector.

6. **Fresh selector.** If a selector changes from seven to nine across calls, a later explicit reload selects address 26, not 24.

7. **Captured secondary state.** Under wrapping arithmetic, if its first captured read returns three and later calls change shared storage to seven, the specified shifted word store still writes 96, not 224.

8. **Fresh address base and captured reuse.** If the two later address-bearing evaluations return 0x1000 and 0x2000, their byte stores target 0x1011 and 0x2011. The subsequent word read uses address 0x80000, even if shared storage changes again during intervening calls.

9. **Separately scaled state read.** If the final secondary-state evaluation returns two, its retained destination base is 0x04000000. The later word store targets 0x04000014, regardless of the earlier zero assignments.

10. **Terminal transition.** With pre-loop shifted result 0x00C00000 and first in-loop selector four, the first in-loop store writes three at address 21. Later iterations write zero at freshly selected destinations. Their first calls use the steady-state target, not the prefix-carried target.

11. **Interrupted execution.** A nonreturning prefix dependency prevents later direct effects. No cleanup or returned failure code is represented.

12. **Successful continuation.** If every loop call returns and every access remains permitted, ten-call iterations continue indefinitely without normal return.

## Uncertainties

The following remain **documented_only**:

- Actual entry convention and additional incoming-state sources.
- Indirect dependency identities, signatures, side effects, and failure modes.
- Signed-overflow and pointer-conversion behavior.
- Shared-storage declarations, widths where unavailable, and alias relationships.
- Endianness, alignment, atomicity, low-address mapping, and device semantics.
- Ownership and lifetime of all externally supplied addresses.
- Whether the representation accurately captures original control flow and additional result channels.

No initialization, reset, exception, or hardware interpretation is an acceptance requirement.

## Evidence

This contract uses the supplied static representation only. Comments, storage names, and the prior draft are not independent proof.

The principal evidence is explicit access width, separately represented read/write ordering, captured-value reuse, result forwarding, computed call targets, and unconditional loop control.

Reported omitted unreachable regions and overlapping global symbols limit reconstruction; they do not justify inventing missing behavior.

No implementation access, dependency inspection, runtime execution, or tests were performed. The acceptance examples are conditional consequences of static evidence, not observed results.
