<!-- Trusted provenance: F-49ca7a3ef6e9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-49ca7a3ef6e9

## Purpose

F-49ca7a3ef6e9 performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, then enters an unconditional repeating call-and-write sequence.

No application-level purpose is established. Initialization, device control, allocation, and data-structure maintenance are possible interpretations, not contractual semantics.

The observable behavior is an access-and-call trace, not merely a final memory image. Repeated writes remain separate events even when their values and destinations coincide.

All events described below require execution to reach them. An earlier dependency may not return, and an earlier memory access may fault.

## Interface

### Explicit inputs

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit consumption is represented. |
| Second | 32 bits | No explicit consumption is represented. |
| Third | Pointer used in 32-bit numeric calculations | Supplies addresses, stored values, and call arguments. |
| Fourth | 16 bits | Supplies early halfword-store payloads. |

Let \(P\) be the numeric address represented by the third argument and \(D\) the fourth argument.

A destination such as \(128P\) is an absolute address calculated from \(P\), not an element offset within an object beginning at \(P\). Writable storage at \(P\) alone is insufficient.

The first two arguments’ lack of explicit use does not establish irrelevance to incompletely represented dependency interfaces.

### Additional incoming state

The representation also consumes:

- A machine word used to form the first indirect target.
- A machine word shifted left by four for the first call.
- A signed 16-bit incoming value shifted left by five for early stores.

Their origins and calling-convention requirements are **documented_only**.

### Shared-storage notation

The following are descriptive labels, not source identifiers:

| Label | Role in this contract |
|---|---|
| Shared A | Word read three times before the early clearing group. |
| Shared B | Location repeatedly assigned zero during setup. |
| Shared C | Location initially assigned zero, later read three separate times, and explicitly cleared again between its first and second reads. |
| Shared D | Address-valued location read three separate times for later byte destinations. |
| Shared E | Location assigned an unsigned call result shifted right by 18. |

Separate labels do not guarantee disjoint storage. Exact declaration widths and overlaps are unavailable. Explicit byte, halfword, and word dereferences have represented widths of 8, 16, and 32 bits; shared accesses lacking declarations must not be assigned an unsupported physical width.

### Outputs and arithmetic

No explicit return value is represented. The terminal loop has no visible exit: if execution reaches it and its calls and accesses continue normally, the function does not return normally.

Narrowing retains the low 8 or 16 bits. Selector-byte loads are unsigned. Represented 64-bit call results are sometimes separated into low and high 32-bit portions. Unsigned right shifts are logical.

Address calculations use represented 32-bit operands. Claims involving signed overflow, signed left shifts, pointer conversion, or wrapping are conditional on the execution model. Where stated below, a **32-bit bit-vector interpretation** means truncation to 32 bits.

## Behavior

### 1. Entry calls and initial halfword writes

Four indirect calls precede the first explicit memory write:

1. A call receiving \(2P\) and the additional incoming word shifted left by four.
2. A call with no explicitly represented arguments.
3. A call receiving \(2P\) in both represented argument positions.
4. A call with no explicitly represented arguments.

The first target depends on incoming machine state. Later targets use embedded numeric bases and offsets. No represented argument list proves the absence of implicit inputs.

Let \(S\) be the narrowed incoming signed halfword shifted left by five, and let \(T\) be the low 16 bits of \(P\) shifted left by seven.

After the fourth call returns, the following halfword writes occur without intervening calls:

| Portion | Ordered writes |
|---|---|
| Initial pair | \(D\) at \(2P\), then \(S\) at \(P\). |
| First scaled pair | \(D\) at \(128P\), then \(S\) at \(64P\). |
| Next three pairs | Each writes \(D\) at \(128P\), then \(T\) at \(64P\). |
| Final four pairs | Each writes zero at \(128P\), then \(T\) at \(64P\). |

This is 18 halfword writes. At the scaled destinations, \(128P\) receives four \(D\) writes followed by four zero writes; \(64P\) receives \(S\), then seven \(T\) writes.

Aliasing does not reduce these event counts.

### 2. Three Shared A reads and clearing

Shared A is read three times before the first clearing store. Let their captured values, in read order, be \(A_1,A_2,A_3\).

The six halfword zero stores occur at:

| Store order | Destination |
|---:|---|
| 1 | \(64A_3\) |
| 2 | \(32A_2\) |
| 3 | \(1{,}048{,}576A_1\) |
| 4 | \(524{,}288A_1\) |
| 5 | \(1{,}048{,}576A_1\) |
| 6 | \(524{,}288A_1\) |

There are no intervening indirect calls within these reads and stores. Nevertheless, the three values are not guaranteed equal without assumptions about stability and read semantics.

All three reads precede all six stores. A clearing destination overlapping Shared A cannot retroactively change a captured value.

Shared B is then assigned zero.

### 3. Setup calls and call-derived halfword accesses

Further indirect-call groups are interspersed with additional zero assignments to Shared B. Represented relationships include:

- Calls receiving four zero arguments, and later calls receiving two or four zero values.
- A returned word forwarded unchanged and shifted left by eight.
- Returned words forwarded through subsequent calls.
- Low and high words of 64-bit results supplied separately.
- Captured high words shifted left by 2, 16, or 19.

No visible result-based error check interprets these outputs.

In the following region, several high result words shifted left by 16 form numeric addresses \(Q\). Recurring halfword destinations include:

- \(2Q\).
- \(Q+((Q\mathbin{\&}\text{0x00ffffff})\mathbin{\gg}14)\).
- \(Q\).
- \(256Q\).
- A returned word plus \(256Q\).

Payloads include zero, captured halfwords, and narrowed shifted values. Some payloads survive intervening calls as captured values; they are not necessarily reread from memory.

Under a 32-bit bit-vector interpretation, \(Q\) has a zero low halfword. Narrowing \(Q\), or \(Q\) shifted left by 2, 8, or 10, therefore yields zero. This does not imply that the 32-bit address \(256Q\) is zero.

A separate halfword payload comes from masking a captured word to 30 bits, shifting right by 20, shifting left by 15, and narrowing. It must not be substituted with the separately narrowed address values.

Later halfword accesses use an address formed from the low 24 bits of a captured address shifted right by eight, followed by accesses involving that original captured address and its unsigned upper halfword. These calculations establish no object layout or ownership.

### 4. Zero-derived destinations and secondary outputs

A later region explicitly sets captured numeric operands to zero. Their shifts and products produce twelve consecutive halfword zero writes to absolute address zero, without intervening calls.

There is no null-address guard.

Subsequent call outputs supply halfword destinations for zero-write pairs: first at twice the numeric output address, then at the output address itself. Some pairs are repeated.

Several such destinations are supplied through represented secondary machine-register outputs rather than ordinary declared returns. Their validity requires an unresolved calling convention.

Shared C is initially assigned zero through a calculation whose contributing captured value is explicitly zero. Many calls and accesses occur before its first later read; the assignment does not determine that read’s value.

### 5. Byte selectors, word slots, and record-like accesses

The later region repeatedly interleaves calls with these access families:

| Access family | Established behavior |
|---|---|
| Byte-selected store | Read an unsigned selector byte, then write a byte at absolute address selector plus 17. |
| Computed word slot | Write a 32-bit payload at an arithmetic destination, often four times a numeric result plus 20. |
| Record-like access | Read words at derived-base offsets 0 and 4; sometimes pass derived-base plus 12 onward. |

A selector-selected destination is between 17 and 272 inclusive. It is not the selector-source address plus 17.

Payloads include zero, low bytes of shifted results or loaded words, and low bytes of unsigned words shifted right by 22. Calls and fresh selector reads often separate a payload write from an apparent clear. The later write need not revisit the earlier destination.

Some selector-source addresses depend on previously captured selectors multiplied by two or four. Other sources depend on scaled call results or captured addresses.

Word-store payloads include widened selector bytes, zero, scaled results, and separately loaded words. Destination multipliers include 4, 8, 16, 512, and larger powers of two. Arithmetic offset 20 does not establish a structure field.

Other direct byte writes include:

- The same captured byte written at derived-base plus 17, then derived-base plus 1.
- A low byte of a scaled result written at that scaled address plus 28.
- Constants 8 and 5 written at a retained derived-base plus 17, with calls between them.

For compound accesses whose operand evaluation order is not established, the contract does not invent an ordering between independent payload and selector reads. Both required reads precede the resulting store.

### 6. Shared C and Shared D: distinct capture points

The following captures occur in this relative order:

\[
D_1,\ C_1,\ C_2,\ D_2,\ D_3,\ C_3.
\]

They are six distinct shared-storage observations. The three Shared D values are not unsigned-byte selectors: their direct destinations are not restricted to addresses 17 through 272.

#### First Shared D read

Much earlier than the other two Shared D reads, a fresh read captures \(D_1\). The function immediately writes byte zero at \(D_1+17\).

That capture also survives calls and record-like accesses, supplies subsequent represented call arguments, and contributes to a selector-source address \(2D_1+1\). The byte subsequently loaded there is a new value, not another Shared D read.

#### First Shared C read

After further calls and accesses, including a computed word store derived from a high result word, the function reads Shared C and captures \(C_1\).

Calls intervene before a later 32-bit store writes \(C_1\) shifted left by five at four times a newly returned word plus 20. That payload uses the retained first capture, not a fresh Shared C read.

Neither the earlier zero assignment to Shared C nor any later Shared C value determines \(C_1\).

#### Second Shared C read and second Shared D read

Much later, after additional record-like and selector accesses, the function explicitly assigns zero to Shared C again.

It then performs a call group and a computed 32-bit zero store. Only after that store does it read Shared C a second time, capturing unsigned word \(C_2\). The intervening calls and possible aliasing store mean this read is not established as zero.

Following another call group, a fresh Shared D read supplies \(D_2\). The function writes the low byte of \(C_2\) directly at \(D_2+17\).

The captured \(C_2\) also supplies call arguments shifted left by two and logically right by six. A later byte payload uses its logical right shift by 22. Those uses retain \(C_2\); they do not reread Shared C.

#### Third Shared D read

After further calls, the function independently reads Shared D again, capturing \(D_3\), then writes the low byte of \(C_2\mathbin{\gg}22\) at \(D_3+17\).

The function retains \(D_3\) across another call group. It subsequently reads a 32-bit word \(X\) at \(64D_3\), then writes \(X\) as a 32-bit payload at \(4X+20\).

The word-read address uses the third capture, not the current Shared D value, \(D_2\), or the earlier byte-store destination.

#### Third Shared C read

After the \(X\) read and the store at \(4X+20\), the function independently reads Shared C a third time, capturing \(C_3\).

It multiplies that captured value by 33,554,432 to form a destination component. Following another call group, a 32-bit store writes the retained \(X\) at:

\[
33{,}554{,}432C_3+20.
\]

This capture determines a destination, unlike \(C_1\), which supplies a shifted word payload, and \(C_2\), which supplies byte payloads and call arguments.

No equality among these shared captures is guaranteed.

### 7. Separate address-68 reads and reduced results

Three reads of the 32-bit word at absolute address 68 are independently represented:

1. After reading a word from a retained derived base and writing byte 8 at that base plus 17, the function reads address 68 for a call’s second represented argument.
2. After intervening calls and a byte write of 5 at the same retained base plus 17, it rereads address 68 for another call’s second argument.
3. Much later, it rereads address 68 as the payload of a word store at eight times a newly returned unsigned word plus 20.

These are not one snapshot. Dependencies may change the word between observations.

A subsequent copy reads a word at \(68+K\), where a captured unsigned result masked to 30 bits and shifted right by 20 produces \(K\), ranging from 0 through 1023. This separate read addresses 68 only when \(K=0\).

Later, an unsigned call result shifted right by 18 is assigned to Shared E. The captured reduced value is between 0 and 16,383. Its subsequent logical right shift by 19 is zero, independently of any later mutation of Shared E. Another similarly reduced call result also supplies a necessarily zero right-shift-by-19 argument.

### 8. Terminal repeating sequence

Before loop entry, the function captures a returned word shifted left by two, reads an unsigned byte from absolute address 1, and writes the captured word’s low byte at selector plus 17.

Each iteration contains ten ordered indirect calls, divided by a fresh byte read and store:

- The first call uses the current captured argument word and the previous selector shifted left by 18.
- After five calls, the function rereads the unsigned byte at absolute address 1 and writes a byte at the fresh selector plus 17.
- Five further calls follow.
- The final returned word shifted left by two replaces the captured argument word.
- The captured value supplying the in-loop byte payload is explicitly set to zero.

The first in-loop payload is the initial captured shifted word logically shifted right by 22 and narrowed to a byte. Subsequent corresponding payloads are zero.

An iteration’s first call uses the previous selector; its store uses the fresh selector. There is no exit condition, selector validation, or call-success test.

## Side effects

The function explicitly accesses byte, halfword, and word storage, including address zero, low absolute addresses, shared locations, and call-derived destinations.

No transaction, rollback, allocation, release, reference counting, or ownership transfer is established. A completed prefix of effects can remain after a fault or nonreturning dependency.

Calculated destinations may alias shared storage, selector sources, other destinations, or dependency-accessed memory. Separate descriptive labels do not establish independence.

Normal continuation requires executable targets, compatible calling conventions, meaningful incoming state, and permitted accesses of the represented widths. These are preconditions on execution, not validations performed by the function.

## Dependencies

F-49ca7a3ef6e9 is the only supplied mapped opaque function ID. No opaque IDs are supplied for the indirect dependencies; none are invented here.

Dependency identities, signatures, implicit inputs, memory effects, ownership rules, and return behavior remain **documented_only**. Repeated target-forming offsets do not establish identical targets when numeric bases differ.

No dependency is assumed to preserve shared storage, captured-address contents, selector bytes, or address 68. Retaining a captured numeric value does not guarantee that memory addressed by it remains unchanged.

## Acceptance examples

These are conditional static obligations, not executed tests. They assume the required calls return and the relevant accesses are supported.

1. **Initial trace:** The initial group performs 18 halfword writes. Coalescing repeated zero writes changes the specified trace.

2. **Narrowing:** With \(P=512\), \(T=0\); the seven \(T\)-payload writes at \(64P\) are zero even if \(S\) is nonzero.

3. **Three early reads:** If \(A_1=1,A_2=2,A_3=3\), the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

4. **Selector versus direct address:** Selector 255 selects address 272. A Shared D capture of 4096 instead selects direct byte destination 4113, without byte narrowing of the captured address.

5. **First Shared C capture:** If \(C_1=3\), its later word payload is 96. A dependency changing Shared C afterward does not replace that retained payload.

6. **Second and third Shared D captures:** If \(C_2=\text{0x00c000ab}\), \(D_2=100\), and \(D_3=200\), the associated direct byte writes put 171 at address 117 and 3 at address 217. After intervening calls, the retained third capture requires a word read at 12,800.

7. **Independent third Shared C capture:** If that word read yields \(X=7\) and the subsequent Shared C read yields \(C_3=1\), the immediate computed store writes 7 at address 48, and the later store writes 7 at address 33,554,452. Earlier Shared C clears or captures do not select the latter destination.

8. **Address-68 observations:** If its three reads yield 10, 20, and 30, the two call arguments receive 10 and 20, while the later word-store payload is 30.

9. **Loop transition:** An initial captured shifted word of \(\text{0x00400000}\) gives first in-loop payload 1; subsequent corresponding payloads are zero. Fresh selector reads still determine destinations.

10. **Failure prefix:** A fault during a derived-address store neither establishes later effects nor undoes earlier ones.

## Uncertainties

The following remain **documented_only**:

- Dependency identities, calling conventions, implicit inputs, and secondary-output validity.
- Exact shared declarations, access widths where declarations are absent, and storage overlaps.
- Signed-overflow, signed-shift, pointer-conversion, and address-wrap semantics.
- Endianness, alignment, memory permissions, and low-address accessibility.
- External mutation, read-sensitive storage, synchronization, and hardware ordering.
- Ownership, lifetimes, exception handling, and application-level invariants.
- Behavior omitted from the supplied representation as unreachable.

The distinct shared reads, their relative ordering, and their captured-value uses are established evidence, not unresolved dependency semantics. What remains unknown is what values those reads produce and what intervening dependencies do.

The middle-region descriptions summarize access families rather than enumerate every indirect target. They establish no additional dependency guarantees or semantic roles.

## Evidence

This contract is based on static examination of the supplied representation. Prior prose, embedded comments, and reviewer feedback are not independent behavioral proof.

The representation separately establishes the three Shared A reads, three Shared C reads, three Shared D reads, and three absolute-address-68 reads. Their capture points and later uses do not support replacing them with stable shared snapshots.

Access widths, initial write counts, selector bounds, narrowing relationships, and terminal-loop transitions follow from represented operations, subject to the arithmetic qualifications stated above.

No tools, external implementation inspection, runtime execution, or runtime tests have been performed. Acceptance examples are conditional reasoning checks, not observed results.
