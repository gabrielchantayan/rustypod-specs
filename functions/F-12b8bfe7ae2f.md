<!-- Trusted provenance: F-12b8bfe7ae2f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-12b8bfe7ae2f

## Purpose

F-12b8bfe7ae2f performs an ordered sequence of indirect calls, numeric address calculations, memory reads, and memory writes, then enters an unconditional repeating call-and-write cycle. The supplied static representation exposes no normal return.

**Inferred intent:** repeated clearing and replacement of small fields suggests initialization or control-state programming. No application domain, successful reset operation, allocation service, or message-processing role is established.

The contract distinguishes explicit accesses from retained snapshots. A global read is not interchangeable with another read of the same location. Unknown calls, potentially aliasing direct stores, and an unspecified memory model prevent assumptions that separately observed values agree.

All descriptions of progress are conditional on earlier calls returning and accesses completing.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption in the supplied body. |
| Second | Opaque 32-bit value | No explicit consumption in the supplied body. |
| Third | Pointer to a signed 16-bit object, also converted to a 32-bit numeric address | Direct halfword destination, seed for scaled destinations, and source of call arguments. |
| Fourth | Opaque 16-bit pattern | Repeated opening halfword writes. |

The third input does not describe a conventional bounded array. Multiplication of its numeric address produces additional destinations; one writable halfword is insufficient.

The first two inputs are unused in the visible expressions. Their irrelevance to the complete machine interface is not established because the actual calling convention and indirect-call interfaces are unresolved.

### Implicit inputs

The opening consumes an entry-state 32-bit quantity shifted left by four, an entry-state signed 16-bit quantity shifted left by five, and an entry-state control-address quantity determining the first indirect target.

Later execution consumes globals, ordinary dependency results, represented 64-bit result aggregates, and secondary machine-result channels. Their complete ABI meanings are **documented_only**.

For discussion, the labeled storage locations are called:

- **Address-seed global:** supplies three opening address observations.
- **Reset-state global:** explicitly cleared five times.
- **Auxiliary-state global:** cleared twice and explicitly read three times.
- **Selector global:** explicitly read three times.
- **Word at address 68:** independently read three times.
- **Shift-result global:** receives one dependency-derived assignment.

These are descriptive labels, not established semantic roles or guarantees that storage is disjoint.

### Outputs, ownership, and errors

There is no represented return value, success condition, or handled error result. Outputs are direct memory mutations and dependency effects.

No allocation, release, reference-count operation, or ownership transfer is established. Passing an address does not prove that a dependency owns it, retains it, validates it, or releases it.

Fault-free progress requires executable reached call targets and accessible memory for every reached access, including numeric addresses zero and one. No null, bounds, alignment, or dependency-result validation is visible. Fault handling, exceptions, cleanup, and recovery are **documented_only**.

## Behavior

### Widths and arithmetic

Visible direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Address-bearing calculations are represented using 32-bit quantities. Some results are represented as 64-bit aggregates whose low and high 32-bit portions are consumed separately.

“Low eight bits” and “low 16 bits” mean truncation, not saturation. Explicit unsigned right shifts are logical. Masks selecting 24 bits and 30 bits are distinct.

The formulas below describe the apparent 32-bit bit-pattern calculations. Exact machine behavior corresponding to signed overflow, signed left shifts, and address truncation remains **documented_only**; portable signed-arithmetic semantics are not asserted.

Global access widths are not uniformly declared in the supplied material. The address seed, auxiliary state, and word operands participate in 32-bit scalar expressions. The selector global’s actual storage width is unresolved: conversion to an unsigned 32-bit value does not itself prove an 8-bit load. Its observations must not automatically be assigned the bounds of explicitly loaded selector bytes.

### Opening calls and halfword sequence

Four indirect calls precede the first explicit memory write. The first receives twice the numeric third-input address and the implicit 32-bit quantity shifted left by four. The third receives twice the third-input address in both visible argument positions. The second and fourth have no represented explicit arguments.

Let \(P\) denote the third input’s numeric address, \(V\) the fourth input’s halfword pattern, \(H\) the low 16 bits of the implicit signed halfword shifted left by five, and \(K\) the low 16 bits of \(P\) shifted left by seven.

The opening writes are:

- A halfword \(V\) at \(2P\), followed by \(H\) at \(P\).
- Eight alternating pairs at \(128P\) and \(64P\).
- The first pair contains \(V,H\); the next three contain \(V,K\); the final four contain \(0,K\).

Thus \(128P\) receives four writes of \(V\), then four zero writes. The \(64P\) destination receives \(H\), then seven writes of \(K\). Repetition and ordering remain significant when destinations alias or represent observable control storage.

### Three address-seed observations

After the opening input-derived writes, the address-seed global is explicitly read three times before the associated zero stores. In observation order, call the values \(S_1,S_2,S_3\):

| Observation | Consumer |
|---|---|
| First, \(S_1\) | Retained for four later large-scale destinations. |
| Second, \(S_2\) | Determines the destination scaled by 32. |
| Third, \(S_3\) | Determines the destination scaled by 64. |

The resulting halfword stores occur in this order:

1. Zero at \(64S_3\).
2. Zero at \(32S_2\).
3. Four zero stores alternating between \(1{,}048{,}576S_1\) and \(524{,}288S_1\), beginning with the larger scale.

No dependency call separates these three explicit reads. That does not establish identical observations under an unspecified memory model. Conversely, the four large-scale stores use the retained first observation, not four new global reads.

### Five reset-state clears

The five explicit clears of the reset-state global occur at distinct boundaries:

| Clear | Position in the visible sequence |
|---|---|
| First | Immediately after the six address-seed-derived halfword stores. |
| Second | After four indirect calls following the first clear. These include a four-zero-argument call and a later two-zero-argument call. |
| Third | After eight further calls, including propagation of results, a result shifted left by eight, and duplicated result arguments. |
| Fourth | After the long result-derived halfword section, including its final alternating large-scale zero stores. |
| Fifth | After the subsequent zero-derived call chains and twelve explicit zero-address halfword writes. |

These are five stores, not one persistent zero state. No preservation across the intervening calls or direct writes is established.

### Result-derived halfword programming

Between the third and fourth reset-state clears, call chains repeatedly split represented aggregate results, shift high portions left by 16 to derive address seeds, and pass results and shifted derivatives into further calls.

For a derived address \(B\), important destination relationships include:

- \(2B\) and \(B\).
- \(B+((B\mathbin{\&}\text{0x00ffffff})\gg14)\).
- \(256B\).
- A dependency-produced displacement added to \(256B\).

The masked displacement is between zero and 1,023. It is an address displacement, not an established array index.

When \(B\) is formed by a 32-bit left shift of 16, its low 16 bits are zero. Halfword truncations of \(B\), \(2B\), and further left shifts by eight or ten therefore yield zero under the bit-pattern interpretation. Their writes still have distinct destinations and ordering.

Not every calculated halfword is consequently zero. One value retains the low 16 bits of
\[
((B\mathbin{\&}\text{0x3fffffff})\gg20)\ll15,
\]
which can be zero or 0x8000. Later writes also consume low halfwords of dependency-produced values.

The section ends with additional masked-address and doubled-address writes, repeated writes of a retained dependency-derived halfword, explicit clears at an undoubled destination, and four alternating zero stores at scales 8,388,608 and 4,194,304 of a retained unsigned high-half-derived quantity. The fourth reset-state clear follows.

### Literal-zero and returned-address clearing

After further calls with zero-derived arguments, twelve explicit halfword writes have both zero values and address expressions reducing to zero. They are not null-checked operations. If address zero rejects the first access, the shown path does not progress to subsequent operations.

After the fifth reset-state clear:

- A call chain supplies an address receiving zero at its doubled destination, then at the address itself.
- Four further chains supply destinations through secondary result channels.
- The first three secondary-result destinations each receive two doubled-then-undoubled pairs.
- The fourth receives one pair.

No result validity or ownership is established.

### Byte selectors and local layouts

Much of the later body reads an unsigned byte from a computed address and writes a byte at the selector’s numeric value plus 17. For these explicit byte loads, the destination is between 17 and 272 inclusive. Addition occurs after zero-extension; it is not eight-bit wrapping addition.

Written values include zero, truncated dependency results, truncated words read elsewhere, and shifted retained values. Calls frequently intervene before a fresh selector read. A later zero write therefore need not target the earlier destination.

Visible selector-source relationships include computed addresses plus one, with scale factors such as 2, 4, 16, 64, 128, 1,024, 2,048, and 8,388,608. No common object layout follows from this recurrence.

Limited local layouts are established:

- Some computed bases support 32-bit reads at offsets zero and four; a related address at offset 12 is passed to dependencies.
- Some sequences write bytes at offsets 17 and one of the same base, in that order.
- One retained base receives byte 8 at offset 17, then calls intervene, then byte 5 at that same offset.
- A separate byte store uses a scaled base plus 28.

Word accesses frequently use a scaled numeric value plus 20. Scales including 4, 8, 16, 512, and 4,096 must not be conflated into one record layout.

### Auxiliary-state snapshots

The auxiliary-state global has two explicit clears and three distinct reads:

| Access | Ordering and consumer |
|---|---|
| Initial zero assignment | After the returned-address halfword clearing, before the long byte-selector and word-update region. |
| First read, \(A_1\) | Much later, immediately after a dependency-derived word write. It precedes an intervening call chain; its retained value eventually supplies a word value \(A_1\ll5\) at a destination of the form \(4R+20\), where \(R\) comes from that later chain. |
| Second zero assignment | After later selector, local-layout, and word-update operations. |
| Second read, \(A_2\) | After a five-call chain following that clear and a zero word store at \(4R+20\). It supplies subsequent byte values and call arguments. |
| Third read, \(A_3\) | After more calls, a selector-derived word read, and a word store using the loaded value. It determines a retained destination \(33{,}554{,}432A_3+20\), written after another call chain. |

The low byte of \(A_2\) supplies one selector-global-directed byte write; its logical right shift by 22 supplies another. It also contributes call arguments shifted left by two and right by six.

The first clear cannot replace \(A_1\), and the second clear cannot replace \(A_2\) or \(A_3\). Each snapshot has its own consumer. Calls and potentially aliasing stores intervene; even the word store immediately preceding \(A_3\) may matter.

### Three selector-global observations

The selector global is read at three distinct points:

1. **Earlier observation:** during the long byte-selector region, its converted numeric value selects a zero-byte destination at that value plus 17. The retained observation also participates in subsequent call arguments and a later computed byte-source address.
2. **Later observation:** after auxiliary snapshot \(A_2\) and intervening calls, a fresh observation selects the destination receiving the low byte of \(A_2\).
3. **Final observation:** after additional calls, another fresh observation selects the destination receiving the low byte of \(A_2\gg22\). This observation is retained through further calls and then determines a 32-bit read at 64 times its numeric value.

Let \(W\) denote the word obtained by that final scaled read. The function writes \(W\) at \(4W+20\), then reads auxiliary snapshot \(A_3\). After intervening calls, it writes the retained \(W\) at \(33{,}554{,}432A_3+20\).

These are not three reads of an established stable selector. Nor is the scaled word read a fresh selector-global observation.

### Address 68 and the separate computed load

The word at numeric address 68 has three explicit reads:

- After byte 8 is stored at offset 17 of a retained base, the first observation becomes the second argument of a call.
- Calls intervene, byte 5 is stored at that same base-relative destination, and a second observation becomes the second argument of a later call.
- Much later, after the second auxiliary-state clear and its associated operations, a third observation supplies a word stored at \(8T+20\), where \(T\) is a dependency result.

None of these observations is required to agree.

After further calls, another word is read at
\[
((T\mathbin{\&}\text{0x3fffffff})\gg20)+68
\]
and stored at a later result-derived destination \(4R+20\). This is a separate computed-address access, not a fourth necessarily identical read of the labeled word at address 68. Its displacement ranges from zero through 1,023; it can coincide with address 68 when the displacement is zero.

### Shift-result assignment and terminal repetition

A later unsigned dependency result is shifted right by 18 and assigned to the shift-result global. The retained assigned value is between zero and 16,383. Its subsequent logical right shift by 19 is zero. This is not evidence that dependencies preserve the global.

Before the terminal cycle, the retained selector-source index is zero. A byte is read at numeric address one, and a shifted dependency result supplies the initial byte written at the selector value plus 17.

Each cycle contains:

- Five indirect calls, the first consuming a retained result shifted left by two and the preceding selector shifted left by 18.
- A fresh unsigned byte read at address one and one selector-directed byte write.
- Five more indirect calls, beginning with an argument derived from the preceding group’s final result shifted left by two.
- Retention of the second group’s final result shifted left by two for the next cycle.

The first in-cycle write uses bits 22–29 of the initially retained shifted value. At cycle end, the separate retained write-value source becomes zero. All later in-cycle writes therefore store zero, but still use newly read selectors.

There is no visible exit condition or normal return.

## Side effects

Direct effects include repeated halfword programming, explicit zero-address writes, byte-selector reads and writes, scaled word accesses, five reset-state clears, two auxiliary-state clears, and the shift-result global assignment.

All explicit accesses retain their represented ordering. Repeated stores are not reduced to final-state assignments. Distinct reads are not merged into one stable observation.

Dependencies may mutate memory or globals, retain passed addresses, fail to return, or have other effects. No preservation guarantee is established. There is no visible rollback, synchronization protocol, or cleanup sequence. Atomicity, memory ordering beyond the represented sequence, volatile-device semantics, and thread safety are **documented_only**.

## Dependencies

The supplied identity mapping establishes only F-12b8bfe7ae2f. Opaque IDs for the indirect dependencies are unavailable; their identities remain **documented_only** rather than being invented.

Observed interfaces include calls with no represented explicit arguments, calls with one through four 32-bit argument positions, represented 32-bit results, represented 64-bit aggregates, and secondary machine-result channels.

Matching call shapes do not establish matching dependency identities. Calls without represented arguments are not proven parameterless. Aggregate and secondary results do not establish a conventional multi-result ABI.

No dependency is assumed to preserve globals, validate addresses, allocate or release memory, or return normally.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Opening repetition:** With distinct writable destinations and fourth-input pattern 0x1234, \(128P\) receives four writes of 0x1234 followed by four zeros. Preserving only the final zero is insufficient.

2. **Halfword narrowing:** An implicit signed halfword of −1 yields pattern 0xffe0 after shifting and narrowing under the bit-pattern interpretation.

3. **Independent seed observations:** If the three address-seed reads observe 1, 2, and 3, the first two associated zero stores target 192 and 64. The next four alternate between 1,048,576 and 524,288.

4. **Selector-byte boundary:** An explicitly loaded selector byte of 255 selects address 272, not 16. This bound is not automatically applicable to the selector global.

5. **Auxiliary snapshots:** If \(A_1=3\), its shifted word value is 96 even if the auxiliary global changes before the destination-producing calls finish. If \(A_2=\text{0x004000ab}\), its two relevant byte values are 0xab and 1. Neither is inferred from the preceding clear.

6. **Later auxiliary destination:** If \(A_3=2\), the retained destination is 0x04000014 under the stated arithmetic interpretation. A subsequent global change does not replace that retained calculation.

7. **Independent selector observations:** Later selector-global observations of 3 and 9 select byte destinations 20 and 26. The retained final observation also selects the word read at 576.

8. **Address-68 observations:** If its first two reads observe different words, the corresponding call arguments differ. The later word-store source is independently observed; the computed-address-plus-68 load remains separate.

9. **Aliasing and completion:** With \(P=0\), opening destinations coincide and write order matters. If all dependencies return and accesses remain valid, reaching the terminal cycle still does not lead to normal return.

## Uncertainties

The following remain **documented_only**:

- Complete ABI, implicit inputs, and secondary-result interpretation.
- Indirect dependency identities and behavior.
- Actual global storage widths, overlap, and selector-global range.
- Signed-overflow, address-truncation, alignment, and endianness rules.
- Validity and purpose of zero and other low-address accesses.
- Ownership, lifetime, atomicity, and external memory mutation.
- Application meanings of fields and constants.
- Effects of omitted regions and actual runtime reachability.

No error policy, timeout, retry behavior, cleanup guarantee, or successful-completion condition is established.

## Evidence

**Established static evidence:** represented input widths; access widths; opening write order; three address-seed reads and their distinct consumers; five reset-state clears; two auxiliary-state clears and three snapshots; three selector-global observations; three independent reads of the word at address 68; a separate computed-address-plus-68 load; result propagation; literal-zero writes; and unconditional terminal repetition.

**Inferred intent:** initialization or control-state programming, based on repeated clears and field writes.

**Unknown:** dependency implementations, complete machine interface, actual memory model, application semantics, and runtime reachability.

The supplied representation includes notices about omitted unreachable regions and overlapping labeled storage. It supports this static contract, not a verified execution trace. No runtime tests have been performed.
