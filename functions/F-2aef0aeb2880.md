<!-- Trusted provenance: F-2aef0aeb2880; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2aef0aeb2880

## Purpose

F-2aef0aeb2880 performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-storage updates, followed by an unconditional infinite loop.

No application-level purpose is established. Initialization, configuration, or transfer processing are possible interpretations, not supported interface promises. Symbolic storage labels do not establish processor-control, exception, or device semantics.

This contract distinguishes:

- **Established static evidence:** represented accesses, arithmetic, call-site arguments, and control flow.
- **Inferred intent:** possible application interpretations, none of which are binding.
- **documented_only:** unresolved interfaces, environment requirements, and behavior outside the supplied evidence.

All later behavior is conditional on reached accesses completing and reached dependencies returning. Neither condition is established.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit signed integer | Determines the initial byte-write address and two equal arguments to the first call. |
| Second | Opaque 32-bit value | No explicit use is represented. |
| Third | Address represented using 32-bit arithmetic, initially associated with 16-bit storage | Supplies numeric address-derived arguments and halfword-write destinations. |
| Fourth | Opaque 16-bit value | Supplies repeated halfword-write values. |

The third argument is not established as an ordinary array or bounded buffer. Multiplying its numeric address does not mean advancing by that number of elements. No length accompanies it.

The second argument’s lack of explicit use does not prove that incoming machine state associated with it is irrelevant to unresolved dependencies.

### Implicit inputs and shared-storage notation

Implicit inputs include an incoming byte, incoming return-link state, ordinary and secondary call results, selector bytes, and word values read during execution. The incoming byte is not initialized within the represented routine.

This contract assigns descriptive labels to shared storage without asserting physical separation:

| Label | Represented role |
|---|---|
| Shared A | 32-bit capture immediately after the conditional section’s controlling call. |
| Shared B | Address-construction input for an early halfword-clear group. |
| Shared C | Location explicitly assigned zero at five call-group boundaries. |
| Shared D | Location initially assigned a zero-valued unsigned shift expression, later captured, cleared, captured again, and reread. |
| Shared E | Selector-valued storage read during the later byte-write activity. |
| Shared F | Location assigned a logically right-shifted 32-bit call result. |

These are specification labels, not verified object identities. Storage overlap, including overlap with computed access destinations, remains documented_only.

### Outputs, widths, and arithmetic

No return value or ordinary completion is represented. Observable results are the direct access trace, call trace, and shared-state changes. No success flag, error code, or completion callback is shown.

Direct accesses use 8-bit bytes, 16-bit halfwords, and 32-bit words. Selected call results are represented as 64 bits, with low and high 32-bit portions consumed separately. Narrow stores retain the low 8 or 16 bits.

Unsigned masks and logical right shifts select bits at the represented width. Unsigned 32-bit arithmetic is not unlimited-precision arithmetic. Signed shifts, signed multiplication, address conversion, and overflow require the applicable target model; portable behavior for negative or overflowing signed operands is not established.

Every reached destination must support its access width and target alignment requirements. Every reached call target must be executable under the actual calling convention. No null, bounds, alignment, allocation-size, or ownership checks are represented.

No allocation, release, retention rule, or ownership transfer is established for passed or returned addresses.

## Behavior

### Initial calls and byte writes

The first direct effect stores the implicit incoming byte at the numeric address equal to twice the first argument. This precedes the first indirect call, whose two explicit arguments both equal the first argument shifted left by 12 bits. Its target depends on incoming return-link state.

A long ordered call sequence follows. Calls variously expose no arguments, a preceding result shifted left by two bits, a result together with its shifted form, or equal shifted arguments. No-argument call sites are not established to consume no machine state.

At several boundaries, the incoming byte is stored at a call result shifted left by three bits. Associated calls receive two copies of that result shifted left by 14 bits. Another early byte write uses a result shifted left by 23 bits and is followed by a call receiving two zeros.

These are numeric address constructions, not verified indices, handles, or object encodings.

### Conditional section: capture before the write

Let the controlling call’s unsigned 32-bit result be \(R\). The established order is:

1. The controlling call returns.
2. Shared A is read as a 32-bit quantity and captured.
3. The incoming byte is written at address \(R \ll 3\).
4. The low 30 bits of \(R\) are tested.

The additional section is selected exactly when those low 30 bits are zero. A complete-word zero test is not equivalent.

The selected section includes a call receiving zero, intervening calls, and a call receiving the captured Shared A value shifted left by two bits. It then continues through additional calls before joining the common sequence.

The capture must remain before the byte write. The write address is not established to be disjoint from Shared A; moving the capture afterward could change the later dependency argument. Calls within the selected section likewise do not justify replacing the capture with a reread.

### Third-argument halfword group

Let \(P\) be the third argument’s numeric address and \(H\) the fourth argument. Aliases of \(P\) are retained across preceding calls, including calls exposing address-derived arguments.

The contiguous halfword-write trace is:

| Order | Destination and value |
|---|---|
| First pair | \(H\) at \(2P\); then the low 16 bits of \(P \ll 15\) at \(P\). |
| Next pair | \(H\) at \(128P\); then that same initial shifted halfword at \(64P\). |
| Next three pairs | \(H\) at \(128P\); then the low 16 bits of \(P \ll 7\) at \(64P\). |
| Final four pairs | Zero at \(128P\); then the same seven-bit-shift-derived halfword at \(64P\). |

Repeated writes remain distinct trace events, even when address and value repeat.

Shared B is then read in three successive represented uses: a first capture for the large-multiple destinations, a second read for the \(32\)-times destination, and a third read for the \(64\)-times destination. The clear order is:

- Zero halfword at 64 times the third read.
- Zero halfword at 32 times the second read.
- Two repeated pairs of zero halfwords at 1,048,576 times the first capture, then 524,288 times that capture.

There are no intervening dependency calls within this small group. The separate reads nevertheless must not be silently replaced with one assumed value.

### Shared C: five distinct zero-write boundaries

The five explicit zero assignments to Shared C occur at distinguishable boundaries:

| Boundary | Preceding activity | Following activity |
|---|---|---|
| First | Shared B-derived halfword clears | A four-zero-argument call group, followed by a two-zero-argument group. |
| Second | Completion of those groups | A four-zero-argument group, then result-dependent groups using shifts and zero arguments. |
| Third | Completion of the result-dependent groups | Groups consuming 64-bit results and their separate halves. |
| Fourth | Completion of the extended halfword-write region and its final repeated clears | Further call groups whose explicitly retained unsigned operands are zero. |
| Fifth | Completion of twelve zero-valued halfword writes to numeric address zero | A four-zero-argument group, a wide-result forwarding call, and subsequent halfword clears. |

Each assignment establishes zero at that event only. Intervening dependencies may modify Shared C or overlapping storage. No permanent-zero invariant follows.

### Extended halfword activity

The wide-result groups pass low and high 32-bit portions separately. High portions shifted left by 16 bits construct several later halfword bases.

Represented destinations include twice a base, the base itself, 256 times a base, and a base plus an offset formed by masking its low 24 bits and logically shifting right by 14. Some writes use a call-produced offset added to the 256-times base.

Values include zero, narrowed address-derived quantities, and halfwords retained from preceding groups. Writes carrying an earlier halfword are not independent records with isolated state.

The region ends with additional paired writes and repeated clears. Later groups clear addresses obtained from ordinary call results and from secondary call-produced state. The twelve zero-address writes preceding Shared C’s fifth assignment are not omitted by a null check.

### Shared D: ordered lifecycle

Shared D has several distinct accesses separated by substantial call and memory activity.

**Initial assignment.** After a secondary-output halfword-clear group, Shared D receives an unsigned right-shift/left-shift expression whose retained operand is explicitly zero. Its value is therefore zero. A separately retained selector base is also zero. This assignment precedes the later byte-selector and word-linked activity.

**First capture and shifted word store.** Much later, a word is stored at four times the high half of a wide result plus 20. Only after that store is Shared D captured.

The capture survives a three-argument call, a wide-result-producing call, another three-argument call, and four further calls. A word store then writes the captured value shifted left by five bits at four times the latest result plus 20. Dependency changes to Shared D do not replace the retained capture.

**Explicit clear and second capture.** After further activity, including adjacent-word reads and selector writes, Shared D is explicitly assigned zero. A four-zero-argument call and four subsequent calls follow. A word zero is then stored at four times the latest result plus 20. Shared D is captured only after that word store.

Consequently, this second capture is not guaranteed to be zero: the intervening calls or the intervening word store may affect Shared D.

Across later calls, the second capture supplies:

- Its low byte to a write at the then-read Shared E value plus 17.
- Shifted arguments to dependencies.
- Bits selected by logical right shift by 22 and byte narrowing to another write through a later Shared E capture.

The later Shared E capture is retained across further calls. A word is read at 64 times that retained value, and that word is stored at four times itself plus 20.

**Separate address-construction reread.** Shared D is then read again, after that word store. This new value, multiplied by 33,554,432, constructs a destination base retained across another call group. The previously obtained word is subsequently stored at that base plus 20.

This address uses the new Shared D read, not either earlier capture. Signed multiplication and valid-address requirements remain conditional.

### Byte selectors and word-linked state

A recurring operation reads an unsigned selector byte at a constructed address plus one and writes a byte at the selector plus 17. For this particular form, destinations range from 17 through 272.

Values include zero, narrowed shifted call results, narrowed word reads, and narrowed logical right shifts. Selector addresses may derive from retained values, earlier selectors, ordinary results, wide-result halves, or secondary outputs.

Many nonzero writes and later clears are separated by dependencies and fresh selector reads. A clear need not target the preceding write’s destination.

Shared E is also used directly as a numeric destination input. Its declaration and access width are not independently supplied; these uses must not be conflated with explicitly unsigned-byte selector reads or automatically assigned their destination range.

Word-linked activity reads and writes constructed addresses plus 20, sometimes carrying address-derived values forward into later accesses. Direct byte writes also occur at offsets one, 17, and 28. These offsets do not establish a verified structure layout.

Two later groups read adjacent 32-bit quantities at a constructed base and base plus four. The first quantity supplies a selector-address input; the second supplies a narrowed byte value. An address 12 bytes beyond the base is passed to dependencies. One call also receives `0x06000000`; no graphics or transfer semantics follow from that constant alone.

### Fixed word reads at `0x44`

Three distinct 32-bit reads use the fixed numeric address `0x44`:

1. A direct byte write of 8 at a retained base plus 17 precedes the first read. That read supplies the second argument of a three-argument call.
2. After that call and four further calls, a direct byte write of 5 at the same base plus 17 precedes a fresh read from `0x44`. This supplies the second argument of a separate two-argument call.
3. Much later, after additional calls, writes, and the Shared D sequence, another fresh read from `0x44` supplies a word store at eight times a newly returned unsigned result plus 20.

These reads need not yield equal words.

The third fixed-location read is followed by a distinct selected-offset read. Let \(T\) be the unsigned result used for that third store and let

\[
Q=(T\mathbin{\&}\texttt{0x3fffffff})\gg20.
\]

After an intervening call group, a word is read at \(Q+\texttt{0x44}\) and stored at four times the latest result plus 20. Here \(Q\) ranges from 0 through 1023; it is a byte-address addition, not a word index. This access is not another fixed-location read unless \(Q=0\), and alignment is not guaranteed.

### Final shared update and terminal loop

Shared F receives a 32-bit call result logically shifted right by 18 bits. Subsequent arguments use the retained shifted value, without implying Shared F remains unchanged.

Further calls, selector accesses, and word stores precede the loop. Some retained zero operands cause word stores of zero; call-produced destinations remain conditional.

Immediately before the loop, a shifted call result supplies a byte write selected by a read from numeric address one. The loop’s selector index is explicitly zero and remains zero.

Each iteration contains ten indirect calls, divided into two five-call groups. Between those groups, the routine rereads the selector byte from address one and writes at selector plus 17.

The first iteration writes the low byte of the initially retained 32-bit source logically shifted right by 22. At the iteration’s end:

- A later result shifted left by two bits becomes the next iteration’s first call-input value.
- The separate retained byte-write source becomes zero.
- The selector captured during the iteration remains available for the next iteration’s selector-derived call argument.

Subsequent iteration writes therefore use zero, but their destinations still depend on fresh selector reads. No loop exit or normal return is represented.

## Side effects

Established direct effects are byte, halfword, and word writes, together with the ordered shared-storage assignments and reads described above.

Dependencies have no established preservation contract. They may change globals, selector bytes, retained-address contents, or memory subsequently read; they may also fail to return.

No guarantees establish atomicity, device-register semantics, hardware ordering, synchronization, thread safety, reentrancy, allocation, release, or rollback. Representation order describes the static trace, not a proven hardware memory-ordering model.

No local error-handling path is shown. A fault or nonreturning dependency prevents any guarantee about later effects. Earlier writes are not represented as rolled back.

## Dependencies

F-2aef0aeb2880 is the only verified opaque function identity supplied. Other calls are unresolved indirect dependencies; assigning additional verified function IDs would invent information.

Their call sites expose zero through four explicit arguments, selected 32-bit or 64-bit results, and some secondary machine-state outputs. Complete calling conventions, target equivalence, identities, and implementations remain documented_only.

No dependency is assumed pure, globally preserving, memory-owning, memory-releasing, or terminating. Similar target constructions do not prove identical dependency identities.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Initial ordering

With first argument 3, incoming byte `0xA5`, and a valid byte destination at address 6, the initial write stores `0xA5` there. The following call receives two values of 12,288. Its success is not a prerequisite for the preceding write.

### Conditional capture can precede an aliasing write

Suppose Shared A contains 7 when the controlling call returns, and the subsequent byte write overlaps its storage. The selected branch must still use the captured 7, shifted left by two, even if the write changes the stored word.

Results `0x40000000`, `0x80000000`, and `0xC0000000` select the extra section because their low 30 bits are zero. Result 1 does not. Reaching the test requires the preceding write to complete.

### Halfword narrowing

For \(P=2\), fourth argument `0xBEEF`, and valid destinations, the halfword group begins with `0xBEEF` at address 4 and zero at address 2. Its seven-bit-shift-derived halfword is `0x0100`. The final four pairs write zero at address 256 and `0x0100` at address 128.

The repeated trace, not merely final contents, is required.

### Independent shared captures

Suppose Shared D’s first capture is 3 and dependencies subsequently change its storage to 9. The first shifted word store uses 96, not 288, under applicable arithmetic.

After the later explicit zero assignment, dependencies may set Shared D to 5 before the second capture. That capture may therefore be 5. If the final separate reread yields 1, its retained address base is 33,554,432, not a base derived from 5.

### Independent fixed-location reads

If the three fixed reads at `0x44` yield `0x11111111`, `0x22222222`, and `0x33333333`, the first two respective call arguments use the first two values, and the later word store uses the third.

If \(Q=1\), the subsequent selected-offset word read is at `0x45`, subject to target access rules. It cannot be replaced by a cached read from `0x44`.

### Selector and loop transitions

A selector of 7 targets address 24. A later selector of 9 targets address 26, including when the later operation is a clear.

An initial loop write-source of `0x00400000` produces byte 1 during the first iteration. Later iterations produce zero. If all calls return and all accesses complete, the loop still does not return.

## Uncertainties

The following remain documented_only:

- Application purpose, supported callers, and accuracy of the represented function boundary.
- Provenance of implicit incoming state.
- Dependency identities, conventions, secondary outputs, and preservation behavior.
- Valid address ranges, alignment, byte order, and target signed-arithmetic semantics.
- Shared-storage widths where declarations are absent.
- Physical identity and overlap of symbolic storage and computed destinations.
- Whether accesses address ordinary memory, devices, aliases, or invalid locations.
- Ownership, lifetimes, retention, release, faults, and dependency nontermination.
- Behavior of omitted regions reported as unreachable.

No inferred initialization, transfer, or processor-control algorithm resolves these unknowns.

## Evidence

This contract derives from the supplied static representation, independently of the prior draft’s assertions.

Established evidence includes access widths, arithmetic operands, explicit call-site arguments, capture-before-write ordering in the conditional section, distinct fixed-location and selected-offset word reads, Shared C’s five zero-write boundaries, Shared D’s ordered captures and reread, repeated stores, and the unconditional terminal loop.

The supplied notices about omitted unreachable regions and overlapping symbolic storage limit completeness and layout confidence; they do not establish additional behavior.

No implementation execution, dependency bodies, runtime traces, or verified execution environment were available. No runtime tests have been performed.
