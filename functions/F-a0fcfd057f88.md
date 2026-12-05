<!-- Trusted provenance: F-a0fcfd057f88; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a0fcfd057f88

## Purpose

F-a0fcfd057f88 performs an ordered sequence of indirect calls, address-derived memory writes, and shared-state updates, then enters an unconditional loop.

**Established static evidence:** the supplied representation contains no normal return, scalar result, success indication, or explicit error-reporting path. If execution reaches the terminal loop, all subsequent calls return, and all accesses complete, execution continues indefinitely.

**Inferred intent:** recurring clearing writes and small-offset accesses resemble initialization or control-state programming. No particular device, protocol, object model, or successful initialization outcome is established.

This contract describes visible behavior in the supplied representation. It does not establish an executable function boundary, complete calling convention, or behavior of omitted regions.

## Interface

### Explicit inputs

| Position | Represented width or form | Visible role |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use |
| Second | Opaque 32-bit value | No explicit body use |
| Third | Pointer used through 32-bit numeric address calculations | Supplies destinations, address components, and stored values |
| Fourth | Opaque 16-bit value | Supplies repeated initial halfword writes |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit value.

P is not established as an ordinary array base. Many destinations multiply its numeric address rather than add an element displacement. A large allocation beginning at P does not establish validity of those destinations.

The absence of explicit uses of the first two arguments does not establish that corresponding incoming machine state is irrelevant to unresolved calls.

### Implicit inputs

Visible behavior also depends on:

- An incoming control-related value determining the first indirect target.
- An incoming 32-bit value shifted left by four for the first call.
- An incoming signed 16-bit value, designated **H**, shifted left by five for early stores.
- Shared address-source, reset-like, scratch-like, selector-like, and supervisor-like storage.
- A 32-bit datum at absolute address hexadecimal 44.
- Primary, secondary, and represented paired outputs of unresolved calls.

Initialization requirements and the complete interface for these implicit inputs are **documented_only**.

### Outputs and arithmetic

No scalar return or validated output-buffer layout is established. Observable outputs are calls, memory accesses, shared-state changes, and continued execution.

Explicit byte, halfword, and word accesses have widths of 8, 16, and 32 bits. Some call results are represented as 64-bit containers whose low and high 32-bit portions are consumed separately. This does not prove a language-level 64-bit return contract.

“Low byte” and “low halfword” mean the least significant 8 and 16 bits. Destination formulas describe numeric addresses, not pointer-element indexing.

Unsigned masks and right shifts have directly characterizable results. Signed left shifts, signed multiplication, and pointer-to-signed-integer conversions do not establish portable overflow behavior. Arithmetic conclusions requiring modulo-\(2^{32}\) execution are conditional.

Continuing execution requires usable indirect targets and permitted accesses at every reached operation. The body performs no visible validation. Alignment, endianness, access permissions, and low-address mappings are **documented_only**.

## Behavior

### Ordering and call boundaries

The body follows a predominantly fixed sequence before the terminal loop. The ordering below is the order of explicit operations in the representation, not a hardware transaction-order or atomicity guarantee.

Every call boundary matters. An unresolved dependency may modify shared storage, invalidate memory, terminate execution, or fail to return. Therefore:

- Calls may cause memory effects before the first explicit store described here.
- A shared-state assignment does not guarantee that value survives subsequent calls.
- An explicit reread is a new observation.
- Captured values remain distinct from later observations of their source.
- Similar target expressions do not establish equivalent dependencies.

Aliasing is not excluded. Derived destinations may overlap each other or symbolic shared storage.

### Initial calls and halfword stores

Four indirect call occurrences precede the first explicit store:

1. D-01 receives twice P and the implicit 32-bit input shifted left by four.
2. D-02 receives no explicit arguments.
3. D-03 receives twice P in both explicit argument positions.
4. D-04 receives no explicit arguments.

If they return, the following halfword stores occur in order:

| Destination | Value | Repetition |
|---|---|---|
| Twice P | V | Once |
| P | Low halfword of H shifted left by five | Once |
| 128 times P | V | Once |
| 64 times P | Low halfword of H shifted left by five | Once |
| 128 times P, then 64 times P | V, then low halfword of P shifted left by seven | Three ordered pairs |
| 128 times P, then 64 times P | Zero, then low halfword of P shifted left by seven | Four ordered pairs |

Thus, the destination at 128 times P receives V four times, then zero four times. Repeated writes are separate operations. No explicit read of the halfword at P precedes its overwrite.

### Shared address-source clearing

The shared address source is evaluated three times before the first clearing store. Call the observations, in evaluation order, **B-first**, **B-second**, and **B-third**.

Six halfword zero stores follow:

| Store order | Destination |
|---|---|
| 1 | 64 times B-third |
| 2 | 32 times B-second |
| 3 | 1,048,576 times B-first |
| 4 | 524,288 times B-first |
| 5 | 1,048,576 times B-first |
| 6 | 524,288 times B-first |

No explicit store intervenes between the three observations. Combining them into one snapshot nevertheless requires assumptions about access semantics and external mutation.

The body then assigns zero to reset-like shared storage. “Reset-like” describes recurring use, not established reset semantics.

### Call-driven halfword phases

Further calls interleave with halfword stores at doubled addresses, shifted call-result addresses, and destinations combining call-produced addresses with heavily scaled captured values.

One recurring destination adds to a base its low 24 bits shifted unsigned right by 14. That displacement ranges from zero through 1,023. It is a numeric address displacement; no allocation bound is checked.

Several bases are formed by shifting represented 32-bit results left by 16. Under modulo-\(2^{32}\) arithmetic, those bases have zero low halfwords, and multiplying them by 256 produces address zero. Some subsequent shifts and halfword narrowings likewise produce zero values. These conditional consequences establish neither safe accesses nor hardware intent.

Captured halfword values are reused across intervening calls. Similar-looking write groups use different call outputs, scales, and retained values; they cannot be collapsed into a final-state summary.

Reset-like storage receives five explicit zero assignments before the later selector-dominated work:

1. After shared address-source clearing.
2. After the next four calls.
3. After a further eight calls.
4. After the long call-driven halfword sequence and its trailing clears.
5. After the twelve-store phase below.

These are separate assignments, not a persistent-zero guarantee.

### Twelve zero-address stores and secondary outputs

A later phase explicitly establishes zero unsigned intermediates, passes zero-derived arguments through calls, and performs twelve halfword stores. All twelve represented destinations are address zero, and all twelve stored values are zero.

No guard or recovery path is visible. A non-null, otherwise valid P does not make this phase safe.

Afterward, calls provide a primary address and then separate secondary-output addresses. The body clears halfwords at twice each supplied address and at the address itself. Several secondary-output groups repeat that ordered pair. Address validity and lifetime are not established.

After the last secondary-output halfword clearing pair, the body makes its first explicit assignment to scratch-like shared storage, as detailed below.

### Selector-mediated and direct byte updates

A long later sequence loads unsigned byte selectors and stores bytes at selector plus 17. For an explicit unsigned-byte selector, the destination lies between addresses 17 and 272 inclusive.

Selector-source addresses include:

- Scaled bases plus one.
- Twice or four times a previously captured selector, plus one.
- Addresses derived from primary or high-32-bit call outputs.
- Symbolic shared selector-like storage.

Stored nonzero values include low bytes of shifted results, captured 32-bit memory values, masked reductions, and unsigned values shifted right by 22. Other stores explicitly write zero.

Calls frequently separate a nonzero write from a later write or clear. Where the selector is reread, the later destination may differ. Not every pair reads from the same selector-source expression.

Direct byte accesses are separate from selector-mediated accesses:

- Two pairs write base plus 17 before base plus one.
- Another destination receives 8 and later 5, with calls between the writes.
- A further destination is a scaled call-produced base plus 28.

The 17–272 bound does not apply to these direct destinations.

### Word and record-shaped accesses

Word destinations include four, eight, sixteen, and larger multiples of produced or captured values, plus 20. A repeated offset of 20 does not establish one shared object layout.

Some word values are loaded before calls and retained; other accesses load memory after calls. Captures and rereads are not interchangeable.

Record-shaped phases access words at offsets zero and four, derive a selector-source address from the first word, and supply an address at offset twelve to calls. One phase supplies the offset-twelve address repeatedly alongside hexadecimal 06000000. Another captures the offset-four word for an initial low-byte write and, after calls, a byte write derived from its unsigned-right-shifted value.

These offsets identify accessed locations only. Record allocation, extent, validity, and ownership are not validated.

### Scratch-like shared-state sequence

The supplied body contains **two explicit assignments and three explicit reads** of scratch-like shared storage. The early assignment is a write, not a fourth read. These counts concern direct symbolic accesses; indirect aliases and dependencies may cause additional effects.

The ordered events are:

1. **First assignment.** Immediately after the last secondary-output halfword clearing pair, scratch receives an expression derived from an explicitly zero unsigned intermediate. The assigned value is zero. Five calls and a word-zero store follow, then extensive selector and word work. This assignment does not establish the value of any later scratch read.

2. **First read: capture for a shifted word value.** Much later, immediately after a word store whose destination uses a represented high-32-bit call output, the body reads scratch. Seven calls intervene before a word store at four times a fresh call result plus 20. Its value is the captured scratch value shifted left by five. The body does not reread scratch for that value.

3. **Second assignment.** After further word, byte, fixed-datum, and record-shaped work, the body explicitly assigns zero to scratch again.

4. **Second read: capture for byte updates.** Five calls follow the second assignment. The body then stores a zero word at four times a call result plus 20 and only afterward reads scratch. Five more calls precede a fresh shared-selector evaluation and a byte write of this capture’s low byte at observed selector plus 17.

   Further calls consume scratch-derived arguments. Another fresh shared-selector observation supplies the destination for a byte write of the same capture shifted unsigned right by 22 and narrowed to a byte. Neither byte value is supplied by a new scratch read.

5. **Third read: independent destination capture.** After another five calls, the body loads a word at 64 times the selector captured for the preceding shifted-byte update. It stores that word at four times the loaded word’s own value plus 20. It then independently reads scratch and scales this new observation by 33,554,432.

   Five calls follow. The previously loaded word is then stored at the captured scaled address plus 20.

The three scratch reads therefore have different consumers: a left-by-five word value, two byte values, and a scaled destination. The final destination cannot be derived from the second read without an additional equality assumption. Neither explicit zero assignment eliminates any later read.

### Shared selector observations

Symbolic shared selector-like storage is evaluated separately on three visible occasions:

- During the long selector sequence, an observation supplies a zero-byte destination at observed value plus 17. That capture also supplies later call arguments and a subsequent byte-selector lookup.
- After the second scratch assignment and second scratch read, a fresh observation supplies the low-byte destination.
- After intervening calls, another fresh observation supplies the shifted-byte destination.

The last observation is retained across calls and supplies the word-read address at 64 times the captured selector.

The underlying shared selector width is not independently established as 8 bits. Bounds established for explicit unsigned-byte loads do not automatically apply to these symbolic observations.

### Fixed-location datum reads

The 32-bit datum at hexadecimal 44 is evaluated independently three times:

1. After a record-base word read, a left shift by ten, and a direct byte write of 8 at record base plus 17. The datum supplies a call argument.
2. After four additional calls and a direct write of 5 to the same byte destination. A new datum observation supplies another call argument.
3. Much later, after scratch-related updates and additional selector work. A new observation supplies a word store at eight times a fresh call result plus 20.

The observations may differ.

After the third evaluation and intervening calls, a separate 32-bit read addresses hexadecimal 44 plus a captured reduction: a call result’s low 30 bits shifted unsigned right by 20. The displacement ranges from zero through 1,023. Its loaded word is stored at four times another call result plus 20.

Even when the displacement is zero, this computed read remains a separate later observation.

### Supervisor-like update and terminal loop

Near the end, a call result interpreted as unsigned 32 bits is shifted right by 18 and assigned to supervisor-like shared storage. The reduced expression ranges from zero through 16,383 before destination narrowing. Shifting it right by 19 yields zero.

A later, independent call result undergoes the same reduction and supplies calls. No second supervisor-like assignment is visible.

Further operations include a word store using a secondary output, explicit zero word stores, and scaled word updates.

Immediately before the loop, the body obtains a result, shifts it left by two, loads an unsigned byte at address one, and stores the shifted result’s low byte at selector plus 17.

Each loop iteration contains:

- Five ordered calls; the first receives the current shifted result and latest selector shifted left by 18.
- A fresh unsigned-byte read at address one and a selector-plus-17 byte store.
- Five more ordered calls, whose final result supplies the next iteration’s shifted argument.

The first loop byte store uses the initially retained unsigned value shifted right by 22 and narrowed to a byte. That retained source is then set to zero. Later loop byte stores therefore write zero, while call arguments continue to incorporate fresh results.

No loop exit is visible.

## Side effects

Explicit effects include writes to argument-derived, shared-source-derived, call-result-derived, and low-address storage, plus assignments to reset-like, scratch-like, and supervisor-like storage. These categories may overlap.

The body establishes no allocation, deallocation, ownership transfer, synchronization discipline, or whole-routine atomicity. Dependencies may retain, release, modify, or invalidate memory; their behavior is unknown.

No structured handling appears for inaccessible or misaligned addresses, invalid indirect targets, overflow, protected storage, or invalid secondary outputs. Fault propagation, exceptions, and external termination are **documented_only**. No visible path converts such events into a return status.

## Dependencies

D-01 through D-04 are document-local opaque IDs for the initial call occurrences, not resolved function identities.

Remaining indirect occurrences are unresolved dependencies. Their visible roles include producing address components, yielding low/high result portions or secondary outputs, consuming captured values, and separating writes from later observations.

No dependency is assumed to preserve globals, preserve memory, maintain lifetimes, own or release storage, or return normally. A resolved dependency inventory is **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial store order.** If D-01 through D-04 return and accesses succeed, the first two explicit stores afterward write V at twice P, then the shifted H halfword at P. Calls may already have written memory.

2. **Three address-source observations.** If the ordered observations are 2, 3, and 5, the six clearing destinations are 320, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576.

3. **First scratch read survives later mutation.** If the first explicit scratch read yields 3 and intervening calls change scratch to 9, the left-by-five word value is still 96, where that arithmetic is defined. No second read supplies this store.

4. **Second assignment does not force the second read to zero.** If calls after the second scratch assignment change scratch to hexadecimal 004000AB before the second read, its byte updates store hexadecimal AB and 1. Assuming zero solely from the earlier assignment is unsupported.

5. **Third scratch read independently controls the destination.** If the third read yields 2, the later scaled destination is 67,108,884. This destination uses neither the first scratch capture nor hexadecimal 004000AB from the preceding example. Both explicit scratch assignments remain writes, not additional read observations.

6. **Fixed datum changes.** If the three fixed-location reads yield 10, 20, and 30, the two calls consume 10 and 20 respectively, and the later word store receives 30. A subsequent computed read remains independent even at zero displacement.

7. **Selector reread.** If an explicit byte selector yields 7 before calls and 9 afterward, corresponding destinations are 24 and 26. Reusing the first observation changes behavior.

8. **Zero-address fault.** If halfword stores at address zero fault, the twelve-store phase may stop at its first store. A non-null P supplies no recovery guarantee.

9. **Terminal continuation.** If the initially retained loop value is hexadecimal 12000004, the first loop byte value is hexadecimal 48. Subsequent loop writes are zero, each using a fresh selector read. Successful accesses and returning calls do not produce a normal return.

## Uncertainties

The following remain **documented_only**:

- Executable function boundary and complete calling convention.
- Dependency identities, contracts, and secondary-output validity.
- Exact widths, access semantics, and overlap of symbolic shared storage.
- Endianness, alignment, permissions, and low-address mappings.
- Signed-overflow and address-conversion behavior.
- Ownership, lifetimes, concurrency, and external mutation.
- Dependency faults, termination, or control redirection.
- Hardware significance of repeated stores.
- Behavior absent from the supplied representation.

These unknowns do not erase the two direct scratch assignments, three direct scratch reads, their ordering, or their distinct captured-value consumers.

## Evidence

Established claims derive from explicit accesses, represented widths, arithmetic, call-result data flow, shared-state evaluations, and the unconditional loop in the supplied body. Comments, symbolic names, prior prose, and reviewer feedback are not independent behavioral evidence.

Scratch accounting follows the visible access directions: two assignments to shared storage and three observations from it. The three observations supply, respectively, the later left-by-five word value, the byte-update values, and the independently scaled word-store destination.

Initialization, control-state, and record interpretations are inferred intent only. Modulo-\(2^{32}\) consequences remain conditional where signed expressions prevent a portable conclusion.

**No runtime tests have been performed.** No execution trace, memory map, dependency implementation, or calling-convention validation establishes behavior beyond the static representation.
