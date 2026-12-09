<!-- Trusted provenance: F-66bae9eb9fc1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-66bae9eb9fc1

## Purpose

F-66bae9eb9fc1 performs an ordered prefix of indirect dependency invocations, derives values from dependency results and ambient machine state, and then performs mixed-width memory reads and writes through fixed and computed addresses. Its last represented action before return is an unresolved four-argument indirect invocation.

No application-level purpose is established. Numeric constants and recurring field offsets do not establish text processing, object initialization, allocation, or a particular data structure.

This contract distinguishes:

- **Established static evidence:** represented calls, arithmetic relationships, access widths, and access ordering.
- **[INFERENCE]:** conclusions conditional on explicitly stated arithmetic or memory assumptions.
- **documented_only:** unresolved behavior without an established executable acceptance requirement.

The contract does not supply a portable replacement implementation. No runtime tests have been performed.

## Interface

### Explicit input and output

The represented interface accepts one 32-bit integer and declares no return value.

The first indirect invocation has three displayed arguments, in this order:

1. The explicit input unchanged.
2. An ambient entry value shifted left by eight bits.
3. The explicit input shifted left by six bits.

Its target depends on another ambient entry value plus displacement 0xffe. A separate ambient entry value later contributes an argument shifted left by ten bits.

The explicit input is not directly dereferenced. No input-buffer layout, encoding, length, ownership transfer, output parameter, success indication, or error enumeration is established.

A return follows the final invocation in the supplied representation. Reaching that invocation, its termination, and subsequent normal return are not guaranteed.

### Implicit inputs and widths

Additional inputs include dependency results, secondary machine-result channels, preexisting memory, a later captured global address-like value, and an unresolved final dispatch target. Equal explicit inputs need not produce equal effects.

| Quantity or access | Represented width |
|---|---:|
| Byte loads and stores | 8 bits |
| Halfword constant stores | 16 bits |
| Explicit input, ordinary arithmetic, address-like values, word fields | 32 bits |
| Selected dependency-result containers | 64 bits |

Byte stores retain the low eight bits. Explicit unsigned byte loads widened to words produce values from 0 through 255. Halfword stores affect two bytes; word stores affect four.

A 64-bit result container is split into low and high 32-bit parts at numerous sites. This does not establish one logical 64-bit return value rather than multiple machine-result channels.

The declaration underlying the early global at fixed address 0x05 is absent. Its value is explicitly converted to unsigned 32 bits, but its underlying load width remains **documented_only**.

### Preconditions

There is no represented validation. Normal completion requires every executed dependency target to be callable and every executed memory access to be supported.

Endianness, alignment requirements, address mapping, access permissions, and address-overflow behavior are unresolved. No safe explicit-input range, null-address exception, or protection against invalid dependency results is established.

Previously captured addresses are subsequently used without displayed lifetime checks. Unknown dependencies are not assumed to preserve globals, memory contents, resource ownership, or address validity.

## Behavior

### Dependency-driven prefix

A long straight-line prefix of indirect invocations precedes the first explicit memory access. No conditional branch or loop is represented within it.

After the ambient-target first invocation, targets are formed from code-associated values plus displacement 0xffe. These sites remain unresolved dependencies. Similar arguments do not establish a common callee; different sites do not establish different callees.

Arguments include:

- Low result words shifted left, frequently by eight or fourteen bits.
- High result words, unchanged or transformed.
- Explicit zeros.
- Retained results reused in multiple positions or across intervening calls.
- Masked low-order fields and unsigned right-shift results.
- Secondary result-channel values not established as ordinary declared returns.

Invocations without displayed arguments remain ordered dependency events. They are not established as pure, input-free, or removable.

The complete site-by-site prefix trace is **documented_only** in this contract. This omission does not authorize parallelization, deduplication, or reordering of the represented invocations.

### Arithmetic constraints

Widths and intermediate truncation affect both arguments and addresses.

Established unsigned mask-and-shift bounds include:

- Low 24 bits shifted left six: at most 0x3fffffc0.
- Low 22 bits shifted left eight: at most 0x3fffff00.
- Low 19 bits shifted left two: at most 0x001ffffc.

Unsigned 64-bit right shifts by 34, 36, and 44 select different portions of result containers. They must not be replaced by an undifferentiated “high-word” extraction.

**[INFERENCE]** Under truncating 32-bit intermediate arithmetic, discarded bits do not reappear. Two successive left shifts by 28 therefore yield zero; a wider intermediate can produce a different result.

Signed left shifts, signed multiplication and subtraction, arithmetic address wraparound, and a late signed variable-count right shift lack a verified machine-semantics contract. Their behavior outside supported operand ranges remains **documented_only**.

### Opening memory accesses

The final prefix result contributes low and high 32-bit parts. Earlier results contribute a retained payload, a large computed base, a small computed base, and another retained word. These are descriptive roles, not object types.

The opening stores occur in this order: a word at the final high part plus 0x14, a byte at payload plus 9, a word at 256 times the final low part plus 0x54, and another byte at payload plus 9. The latter byte uses the retained payload’s low byte rather than the high part used by the first byte store.

The large base’s offset-0x14 word is then cleared. Its offset-5 byte is captured before a word at twice the small base plus 0x14 is cleared. The captured byte, widened unsigned, is stored at large-base offset 0x34. Only afterward is the large-base offset-0x14 word read back.

That read-back is not unconditionally zero: intervening computed accesses may overlap the cleared field. The doubled-small-base clear is repeated, followed by two separate identical byte stores at its offset 0x15 using the read-back’s low byte.

### Early fixed addresses and retained link

The next fixed-address landmarks are ordered as follows, with computed accesses between them:

| Landmark | Effect |
|---|---|
| Capture at 0x05 | Retain the current global value as an unsigned 32-bit address-like value. |
| Byte store at 0x01 | Store the doubled small base’s low byte. |
| Word store at 0x54 | Later store twice a retained link word. |
| Byte store at 0x15 | Still later store the doubled small base’s low byte. |

Immediately after the 0x01 store, bytes are written at captured-address offset 0x15 and large-base offset 0x11. A word is stored through the earlier read-back value at offset 0x54, and the large-base offset-0x11 byte is then cleared.

The word at captured-address offset 0x54 is read and retained. Call this word **L**, the **retained link word**. The same location is subsequently overwritten with the earlier read-back. Neither access reloads the global at 0x05.

Before the fixed word store at 0x54, further effects include:

- A doubled-small-base offset-0x34 word store.
- A large-base offset-0x74 word read supplying an offset-0x54 destination.
- Repeated reads through doubled-small-base offset 0x74.
- Two self-address word stores at L plus 0x24.
- Two byte stores at another computed address plus 9.
- A doubled-small-base offset-0x14 store using a retained shifted result.

The doubled-small-base offset-0x74 expression supplies both a destination and a stored word in one represented assignment; a single stable lookup result is not established for both accesses.

After the fixed 0x54 store, the doubled-small-base offset-0x14 word receives L twice. Its offset-0x15 byte then receives the low byte of 4 × L twice. Only afterward does the fixed byte store at 0x15 occur.

Captured values remain captured even if intervening writes modify their originating storage.

### Subsequent computed linking effects

Later accesses scale retained values by two, four, and eight, follow word fields to further destinations, and store both full words and truncated address-like bytes.

The accessed offsets include 0x01, 0x04, 0x05, 0x08, 0x09, 0x0d, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These offsets do not establish a structure definition or minimum allocation size.

Among these effects:

- Fields based on 4 × L receive self-address words and values based on 8 × L.
- A word obtained through doubled-small-base offset 0x74 is doubled and used as a further base.
- An unsigned byte at a computed offset 5 is itself used as an address-like value for an offset-0x74 word lookup.
- Another offset-5 byte is read again after intervening writes and used for a later offset-0x74 lookup.

Those fresh byte reads cannot be merged solely because their expressions resemble earlier expressions.

**[INFERENCE]** Some stores resemble links or back-references. No list invariant, object identity, ownership relationship, or address-validity guarantee follows.

### Constant region and adjusted values

The later byte-directed offset-0x74 lookup produces a captured word called the **constant-region link**, denoted **C**.

The numeric value 0x3a is stored with three distinct widths:

- A byte at 4 × C.
- A halfword at 8 × C.
- A word at 4 × C plus 0x20.

Define the **post-subtraction value** as **P = 4 × L − 150**, and the **adjusted base** as **A = 4 × P**. These mathematical names describe represented arithmetic provenance, subject to the width and overflow uncertainties above.

The subtraction is retained in later uses of P. It is not merely an adjustment used to obtain A.

At A plus 0x20, four word writes occur in order: 0x20, 0x2f, an unsigned-widened freshly read byte from A plus 4, and 0x20 again. The byte read follows the first two word writes.

After all four writes, a globally stored 32-bit address-like value is captured as the **repetition anchor**, denoted **R**. This capture precedes the fixed word store of 0x20 at address 0x60.

R is not reloaded during the repeated region. Moving its capture after the 0x60 store can change behavior if that store overlaps the anchor’s storage.

### Repeated writes

After the fixed 0x60 store, a finite unrolled region repeats an ordered four-access pattern:

1. A word store at a scaled destination plus 0x54, carrying 4 × C.
2. A byte store at R plus 0x19, carrying A’s low byte.
3. A byte store at A plus 0x11, carrying R’s low byte.
4. A word store at R plus 0x34, carrying the scaled destination value.

The first group uses 8 × L as its scaled value. Subsequent groups use 8 × P, including the subtraction of 150 within P.

The exact repetition count is **documented_only** in this contract. The region is not an established polling loop. Separate accesses remain separate represented effects even when addresses and payloads repeat.

### Final captures and fixed byte at 0x3a

Define the **late base** as **B = 2 × C**.

The final capture region starts with a 32-bit capture from fixed address 0xa9, followed by a word capture from 4 × C plus 0x74.

Next, a byte is written at fixed address 0x3a. Its value is the low byte of:

**8 × P + 0x30 = 8 × (4 × L − 150) + 0x30.**

The post-subtraction value supplies this byte. Using 8 × (4 × L) + 0x30 instead is incorrect, including under truncating arithmetic.

**[INFERENCE]** With truncating arithmetic and low-byte reduction, the specified byte equals the residue of 32 × L + 0x80 modulo 256. Omitting the subtraction instead gives the residue of 32 × L + 0x30. Their difference modulo 256 is 0x50.

Only after the fixed 0x3a write are words captured from B plus 0x14 and A plus 4. Any permitted overlap with the fixed byte store therefore affects those captures according to the applicable memory semantics.

Subsequent computed byte writes affect B plus 0x0d and A plus 8, 0x0d, and 9. A plus 8 receives 0x6c. B plus 0x54 then receives B as a word.

### Fresh reads of fixed address 0x67

The low byte of the captured 0xa9 word is stored at fixed address 0x67. A word is then read from B plus 0x44. Only after that read is the current byte at 0x67 freshly read and copied to fixed address 0x21.

The B-plus-0x44 capture also supplies a byte at A plus 0x10 and a word at R plus 0x54. A byte at B plus 1 receives a signed right-shift result derived from that capture, with a shift count restricted to A’s low eight bits. This restriction does not establish a count below 32. R plus 0x54 is subsequently overwritten with A.

A word captured from A plus 0x40 is stored at A plus 0x10, replacing the earlier byte-level effect there. Between that capture and store, R plus 0x74 receives the earlier A-plus-4 capture.

After a word store of B at R plus 0x44, two computed byte stores at A plus 9 each freshly read 0x67. Between them are:

- A byte store at B plus 9.
- A word store at A plus 0x44 using the captured 0xa9 word.
- A word read from A plus 0x54.

Thus, there are three subsequent reads of 0x67: one feeding fixed address 0x21 and two feeding computed destinations. None is specified to reuse the original captured low byte.

### Final field updates and dispatch

The A-plus-0x54 capture supplies a further base. Its offset-0x0d byte receives the low byte of the earlier 4 × C-plus-0x74 capture. B plus 0x54 is restored from the earlier B-plus-0x14 capture.

A fresh word is read from A plus 0x14. Further byte and word updates affect B plus 0x11, A plus 9, and A plus 0x44.

A word read from B plus 4 supplies another address. A halfword of 0x65 is stored at twice that address before its offset-0x64 word is captured. Later, its offset-0x74 word is captured.

Intervening effects include an offset-0x11 byte store using the fresh A-plus-0x14 capture and an offset-0x54 word store of decimal 100. A fresh B-plus-0x64 read supplies a final destination. The last direct writes include a byte at B plus 9, an offset-0x54 word store, and a word store through twice the offset-0x64 capture.

The final indirect invocation receives, in order:

1. 0x72.
2. The word captured from the B-plus-4-derived address at offset 0x64.
3. The earlier B-plus-0x14 capture.
4. The later word captured from that derived address at offset 0x74.

## Side effects

Direct effects include byte, halfword, and word writes. Dependencies may have additional effects.

Aliasing is not excluded among computed destinations, fixed locations, or global storage. Later reads may observe earlier overlapping writes; captured values do not track subsequent changes at their original locations.

Represented ordering is a contract constraint, not evidence of volatility, atomicity, synchronization, or a concurrent execution model.

No allocation, release, borrowing, retention, or ownership transfer is identified. Dependency ownership effects remain unknown.

There are no represented validation checks, error branches, retries, rollback, or cleanup paths. If a call or access prevents further execution, preceding effects may already have occurred. Atomic completion and fault recovery are **documented_only**.

## Dependencies

| Opaque ID | Unresolved role |
|---|---|
| F-UNRESOLVED-01 | Ambient-target first invocation |
| F-UNRESOLVED-02 | Remaining prefix invocation sites |
| F-UNRESOLVED-03 | Final four-argument dispatch |

F-UNRESOLVED-02 identifies a family of sites, not a proven shared function.

For every dependency, calling convention, true argument count, result-channel interpretation, global preservation, memory effects, ownership effects, errors, and termination remain **documented_only**.

## Acceptance examples

These are conditional static-review examples, not executed tests.

### Input forwarding

For explicit input 1 and supported shift semantics, the first invocation receives 1 in its first displayed position and 64 in its third. Its target and second argument still depend on ambient state.

### Captured addresses

If the early 0x05 capture yields 0x200, subsequent accesses based on that capture continue to use 0x200 even if intervening writes alter memory at 0x05.

If the anchor’s storage overlaps the word at 0x60, repetition uses R captured before that word receives 0x20.

### Post-subtraction byte provenance

Suppose L is decimal 40 and the relevant arithmetic is supported. Then P is 10 and A is 40. The fixed byte at 0x3a receives:

**8 × 10 + 0x30 = 128 = 0x80.**

An interpretation omitting the subtraction would produce low byte 0x30 instead. Reject that interpretation.

The 0x3a byte store still precedes the B-plus-0x14 and A-plus-4 captures.

### Fresh global-byte reads

Suppose the captured 0xa9 word has low byte 0x12. The initial 0x67 store carries 0x12.

If permitted memory behavior changes 0x67 to 0x34 before its copy to 0x21, that copy uses 0x34. If an overlapping intervening write changes 0x67 between the two computed-store source reads, their bytes may differ.

### Widths and final dispatch

The byte, halfword, and word stores of 0x3a remain distinct effects. Selecting the low 24 bits of 0xffffffff and shifting left six yields 0x3fffffc0.

If execution reaches final dispatch, its first displayed argument is 0x72 and its other arguments retain the capture provenance above. No success status or guaranteed return follows.

## Uncertainties

The following remain **documented_only**:

- Application intent, object layouts, and logical invariants.
- Complete prefix call trace and exact repetition count in this contract.
- Function-boundary accuracy and dependency signatures.
- Ambient input and secondary result-channel meanings.
- Signed arithmetic, variable-shift, and address-overflow semantics.
- The underlying load width at 0x05.
- Endianness, alignment, permissions, lifetime, aliasing restrictions, and concurrency.
- Dependency ownership effects, errors, and termination.

These unknowns do not remove the established subtraction from the fixed-0x3a byte’s provenance.

## Evidence

The supplied static representation establishes the explicit interface, indirect-call prefix, mixed-width accesses, captured-value relationships, and ordered memory effects described above.

The fixed-0x3a byte derives from the value already reduced by decimal 150 after scaling L by four. That post-subtraction value also supplies A and the later repeated scaled values. The byte expression therefore retains the subtraction independently of assumptions about application intent.

No dependency implementations, complete global declarations, verified architecture contract, runtime traces, or execution results were supplied. No runtime tests have been performed.
