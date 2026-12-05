<!-- Trusted provenance: F-5ef05af04eaa; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5ef05af04eaa

## Purpose

The supplied static representation establishes a sequence of indirect invocations, computed-address memory accesses, and global-state changes, followed by unconditional repetition. It does not establish a conventional application-level purpose.

Low-level initialization or configuration is **inferred intent**, not an established requirement. Repeated clearing, narrow writes, and scaled numerical addresses do not identify devices, supported platforms, or record types.

This contract preserves observable distinctions:

- Separate reads remain separate samples, including reads from the same global.
- Stores retain their widths, multiplicity, and ordering around dependencies.
- Numerical address scaling is not ordinary indexing within the third argument’s object.
- Previously stored zero does not determine a global’s value after unknown dependencies.
- Reaching the terminal region does not lead to an ordinary return.

All conclusions are static. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Visible representation | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body-level use. |
| Second | 32-bit opaque value | No explicit body-level use. |
| Third | Pointer to a nominal signed 16-bit element, converted through 32-bit numerical address calculations | Direct destination, basis for transformed destinations, and dependency argument. |
| Fourth | 16-bit opaque value | Early 16-bit store payload. |

Let **P** denote the third input’s numerical address and **V** the fourth input’s 16-bit pattern. These are specification notation, not implementation identifiers.

Additional incoming state contributes a 32-bit value shifted left by four, a signed 16-bit value shifted left by five, and a link-like value used to form the first indirect target. The four explicit inputs therefore do not determine the complete trace. Absence of explicit use of the first two inputs does not prove that their incoming machine-register contents are irrelevant to dependencies.

### Output and progress

No explicit result or normal return is visible.

If every preceding operation completes, execution enters an unconditional repeating region. If each operation there continues completing, the invocation remains in that region indefinitely. Dependencies may instead block, fail to return, or terminate execution; memory accesses may fault.

### Required environment

There is no visible validation of nullness, alignment, accessible extent, executable targets, address overflow, or dependency-produced destinations.

Progress requires a compatible environment for every reached access and invocation. A writable 16-bit object at P alone is insufficient. Numerical address zero and other low addresses are explicitly reached by some calculations.

## Behavior

### Widths and arithmetic

Explicit data accesses include 8-bit, 16-bit, and 32-bit operations. Narrow stores retain the low destination-width bits; they do not saturate. Byte selectors read through explicitly byte-sized accesses are unsigned and range from 0 through 255.

Address calculations use 32-bit representations, shifts, multiplication, addition, and masks. Some dependency results are represented as 64 bits and divided into numerical low and high 32-bit portions. That division does not establish memory byte order.

Unsigned right shifts are zero-filling. Signed left shifts and signed multiplication cannot be assigned portable overflow behavior merely from their recovered expressions. Examples requiring wrapping address arithmetic are conditional on that machine behavior.

### Entry-dependent halfword stores

Four indirect invocations precede the first explicit data store. The first receives twice P and the additional incoming 32-bit value shifted left by four. The third receives two doubled forms of P. The second and fourth show no explicit arguments; that does not establish absence of machine-level inputs.

The initial 16-bit stores target twice P and then P, carrying V and the narrowed incoming signed value shifted left by five, respectively.

Eight ordered pairs follow. Each pair writes at \(128P\) before \(64P\):

| Pair | Payload at \(128P\) | Payload at \(64P\) |
|---|---|---|
| First | V | Narrowed incoming signed value shifted left by five |
| Second through fourth | V | Low 16 bits of P shifted left by seven |
| Fifth through eighth | Zero | Low 16 bits of P shifted left by seven |

All repeated stores remain distinct events.

### Three global samples before initial clearing

Call the initial 32-bit address-basis global **G**. There are **three separate reads of G before the first clearing store**.

In read order:

1. The first sample supplies the final four clearing destinations.
2. The second sample supplies the second destination.
3. The third sample supplies the first destination.

Writing the samples as \(G_a,G_b,G_c\), six 16-bit zero stores then target, in order:

\[
64G_c,\quad32G_b,\quad
1{,}048{,}576G_a,\quad524{,}288G_a,\quad
1{,}048{,}576G_a,\quad524{,}288G_a.
\]

No dependency invocation intervenes between these three reads. Nevertheless, treating them as one sample requires an additional stability assumption about the storage and execution environment. The static representation itself retains three read events.

### Five reset-like assignments

Call the reset-like global **R**. Its exact storage width and overlap with other symbols remain **documented_only**. Five explicit zero assignments occur in this order:

| Assignment | Position in the visible trace |
|---|---|
| First | Immediately after the six G-derived halfword clearing stores. |
| Second | After four subsequent indirect invocations, before another four-zero-argument invocation. |
| Third | After eight further indirect invocations involving returned values and shifted arguments, before the extended computed-halfword region. |
| Fourth | After that region’s final alternating scaled halfword clears, before the locally zero-derived setup calls. |
| Fifth | Immediately after twelve locally zero-derived halfword stores, before result-associated destination processing. |

These are separate writes, not one initialization fact. Unknown dependencies and possible aliasing prevent assuming R remains zero between assignments.

### Computed halfword regions

Several dependency chains produce 64-bit results whose high 32-bit portions contribute address bases shifted left by 16. Results and shifted portions also become later call arguments. No visible status comparison validates them.

Six successive halfword-write regions use such bases. Their destinations include twice a basis, the basis itself, and the basis plus a contribution formed by masking its low 24 bits and unsigned-right-shifting by 14.

The first region writes zero at twice its basis and at the masked-contribution destination, then overwrites the doubled destination with a narrowed shifted-basis value and writes a different narrowed shifted-basis value at the basis itself.

The second region includes two doubled-destination zero stores. Its masked-contribution store consumes a value retained from the preceding region before a replacement value is formed.

The remaining regions also reach 256 times their current basis, sometimes plus a displacement returned after intervening calls. They preserve distinct stores both with and without that displacement. Payloads include zero, narrowed shifted addresses, and retained values from earlier regions. One region retains a shift by ten where neighboring regions retain a shift by eight.

The final region additionally uses a basis masked to 24 bits and shifted right by eight. A narrowed dependency result is stored at its doubled destination. Repeated writes then reach the original doubled and unscaled bases. Four concluding zero stores alternate between scale factors 8,388,608 and 4,194,304 applied to an unsigned-right-shifted basis. R’s fourth zero assignment follows.

The next setup uses locally fixed zeros. Calls do not visibly replace these retained operands. Consequently, twelve successive 16-bit zero stores select numerical address zero. R’s fifth zero assignment follows.

### Result-associated destinations

Further calls produce a primary pointer-like result used for zero halfword stores at twice its numerical value and then at the value itself.

Four later call groups use additional result-associated machine-register values as destinations. The first three groups each perform two doubled/unscaled zero-store pairs. The fourth performs one pair.

These additional values are not established to equal primary returns. Their provenance, validity, and lifetime remain **documented_only**.

### Byte-selected and word-publication region

The later region interleaves indirect invocations with byte selector reads, byte stores, and computed word reads and writes.

An explicitly byte-read selector used directly plus 17 selects numerical addresses 17 through 272. This is not evidence of an allocation with a selector-indexed field. Other stores use computed bases plus 1, 17, or 28; word accesses frequently use displacement 20. Those displacements do not establish one shared record layout.

Repeated patterns include:

- Publishing the low byte of a sampled word or shifted dependency result.
- Reading a selector again after dependencies and publishing zero or a shifted field.
- Reading words at computed addresses before passing their values or transformations onward.
- Publishing word values at separately computed destinations.

Selector re-reads must not be replaced with retained selector values. Conversely, explicitly retained word payloads must not be silently re-read: dependencies may change their original storage.

At one computed base, byte value 8 is written at displacement 17. After dependencies, byte value 5 is written at that same displacement. The intermediate 8 is observable.

### Selector-like named-global chronology

Call the selector-like named global **S**. Its declaration width and extension semantics are not independently supplied; do not automatically apply the 0–255 bound established for explicit byte reads.

Three distinct direct reads of S occur:

1. **Earlier zero publication.** After a dependency chain, S is sampled and zero is stored at the sampled numerical value plus 17. The sample also supplies subsequent call arguments. Later, a separate byte read at twice that retained sample plus 1 supplies another zero-byte destination.
2. **Later low-byte publication.** Much later, after the second zero assignment to the other state global described below, a computed zero-word store, another global sample, and further calls, S is read afresh. Its value plus 17 receives the low byte of that retained state-global sample.
3. **Subsequent shifted-field publication.** After additional dependencies, S is sampled again. Its value plus 17 receives the low byte of the retained state sample unsigned-right-shifted by 22.

The **third S sample is retained across five further invocations** and supplies a word-read address equal to 64 times that sample. The resulting 32-bit word is then stored at four times its own numerical value plus 20.

These direct S reads, the intervening byte reads, and the later scaled word read are different observable events.

### Other state-global chronology

Call the other state global **N**. Its represented values and publications are word-sized; overlapping-symbol storage details remain **documented_only**.

Its relevant chronology is:

1. **Initial zero assignment.** Immediately after the fourth additional-result destination group, N receives an expression derived from a locally retained zero. Thus the assigned value is zero, independently of N’s incoming contents.
2. **First sample.** Later, after a computed word publication derived from a masked dependency result, N is read once. Seven indirect invocations follow before that retained sample, shifted left by five, is stored at a dependency-derived word destination. This publication uses the earlier sample, not a fresh N read.
3. **Second zero assignment.** Much later, after another shifted-field byte publication and its following dependency chain, N is assigned zero explicitly.
4. **Second sample.** Five calls follow, then a computed 32-bit zero store. Only after that store is N sampled again. Five further calls precede the second direct S read and low-byte publication described above. This N sample also supplies shifted call arguments, including left shift by two and unsigned right shift by six, and the later byte payload obtained by unsigned right shift by 22.
5. **Third sample.** After the third S sample, intervening calls, the word read at 64 times that S sample, and the resulting computed word store, N is read afresh. This sample multiplied by 33,554,432 supplies the basis of a later word-store destination at displacement 20, across intervening calls.

Neither zero assignment establishes any later sampled value. Dependencies and potential aliases may change N between these events.

### Direct low-address word reads versus computed reads

A named 32-bit global at numerical address 68 is read separately:

- As an argument to a call after the byte-8 publication.
- As an argument to another call after intervening calls and the byte-5 publication.
- Much later, as the source of a word store at eight times a dependency-produced value plus 20.

These reads cannot be collapsed into one sample.

After the third direct read, a masked portion of that dependency-produced value is retained: low 30 bits, unsigned-right-shifted by 20. Following further calls, a separate word read occurs at **68 plus this retained displacement**, and its result is published at another computed word destination.

That computed read is not the same access as a direct read of the global at 68. Even if the displacement happens to be zero, the read remains a later event.

### Final global publication and repetition

A later dependency result is unsigned-right-shifted by 18 and assigned to another word-state global. The shifted value also supplies subsequent call arguments. Later calls produce another right-shifted result without establishing another assignment to that global.

Near the end, computed word publications include a sampled selector and locally zero-derived values.

Immediately before repetition, a fresh byte read from numerical address 1 selects a destination at its value plus 17. That destination receives the low byte of a retained shifted dependency result.

Each terminal repetition contains five indirect invocations before another byte read from address 1 and its selected byte store, followed by five more invocations. A subsequent result supplies a left-shifted argument for the next repetition.

The first repeating-region byte payload is the earlier retained 32-bit value unsigned-right-shifted by 22 and truncated to eight bits. That retained payload source is then explicitly set to zero. Subsequent corresponding writes therefore carry zero, provided execution progresses. Their destinations can still change because address 1 is re-read each time.

There is no visible exit condition, ordinary return, or explicit sleep.

## Side effects

Memory effects include repeated byte, halfword, and word writes; separate byte and word reads; named-global accesses; and potentially unbounded terminal calls and byte writes.

The represented order is significant, particularly across indirect invocations. Hardware atomicity, barriers, cache behavior, and interprocessor or device ordering are **documented_only**.

Calculated destinations may alias one another or global storage. No non-aliasing guarantee is visible.

No explicit allocation or release is identifiable in the body. This does not establish that dependencies preserve, retain, allocate, transfer, or release any memory or resource. Ownership and lifetime of incoming and dependency-produced destinations are unresolved.

There is no explicit error result, rollback, recovery branch, or cleanup guarantee. If execution stops at a dependency or access, earlier completed effects may remain observable.

## Dependencies

F-5ef05af04eaa is the only supplied resolved opaque function ID. No independently identified dependency IDs or bodies are supplied.

All remaining invocations are unresolved indirect dependencies, **documented_only**. Equal-looking target displacements do not prove identical callees.

Dependencies contribute continuation, primary 32-bit or paired-word results, additional result-associated machine state, and potentially arbitrary memory, global-state, resource, or control effects. No preservation or ownership behavior is assumed.

## Acceptance examples

These are conditional static examples, not executed tests.

### Separate initial samples

If G’s three reads yield 1, 2, and 3, respectively, and all arithmetic and accesses succeed, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

Using one sample for all six destinations is equivalent only under an additional stability condition.

### Early payload preservation

If V is hexadecimal BEEF, the initial doubled-P store and the first four \(128P\) stores carry BEEF. The final four \(128P\) stores carry zero.

If P is hexadecimal 00000100, the corresponding P-shifted-by-seven halfword payload is hexadecimal 8000.

### Global changes across dependencies

If the later low-byte S read yields 3 and the subsequent shifted-field S read yields 9, their destinations are 20 and 26. The later scaled word read uses address 576, from the retained third sample.

If the retained N sample is hexadecimal 004000AB, those byte publications carry hexadecimal AB and 01, respectively. They do not become zero merely because N was previously assigned zero.

### Distinct low-address samples

If the two call-argument reads at address 68 yield different words, each call receives its own sample. A later direct publication uses its own third sample.

A subsequent computed read at displacement 4 accesses address 72, not address 68.

### Repetition and completion

If the terminal retained value is hexadecimal 00400000, the first repeating-region byte payload is 1 and subsequent corresponding payloads are zero. Fresh selectors may choose different destinations.

If every terminal operation completes, execution continues repeating rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Complete argument, result, and machine-register conventions.
- Indirect dependency identities and effects.
- Declaration widths and extension behavior of incompletely specified named globals.
- Overlapping global storage and alias relationships.
- Signed overflow behavior and address wrapping.
- Byte order, alignment, address mapping, and access-failure behavior.
- Ownership, lifetime, and resource effects.
- Device meanings and record layouts beyond explicit access relationships.
- Completeness and accuracy of the recovered static representation.

Initialization-like intent does not resolve these unknowns.

## Evidence

Established evidence consists of the supplied interface, explicit access widths, arithmetic relationships, separate global reads, five reset-like assignments, state-sample dependencies, indirect invocations, and unconditional terminal repetition.

Embedded comments, symbolic names, and prior prose are not authority for purpose or semantics. Notices about removed unreachable material establish no behavior for that material.

No dependency bodies, executable observations, runtime tests, or independently verified provenance were available. Acceptance examples are conditional deductions, not observed results.
