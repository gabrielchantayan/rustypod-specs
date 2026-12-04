<!-- Trusted provenance: F-5add5fd04df2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5add5fd04df2

## Purpose

F-5add5fd04df2 performs an ordered sequence of indirect dependency calls, global-state accesses, and byte, halfword, and word memory operations. If preceding operations complete, execution reaches an unconditional repeating phase. The supplied static body contains no normal return.

Application-level purpose is **documented_only**. Initialization or device programming is plausible **[INFERENCE]**, but the evidence does not establish a device protocol, object model, or conventional initialization API.

This contract distinguishes represented memory accesses from numeric address formation and dependency arguments. Passing an address to an unresolved dependency does not establish that this function, or that dependency, dereferences it.

All behavior below is conditional on preceding calls and accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs and additional entry state

| Input position | Represented form | Established use |
|---|---|---|
| First | 32-bit value | No explicit use in the supplied body. |
| Second | 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to a signed 16-bit quantity | Supplies an early halfword destination; its numeric address also supplies scaled destinations and call arguments. |
| Fourth | 16-bit value | Supplies early halfword payloads. |

The third input is not established as a bounded buffer. Its numeric address is scaled by 2, 64, and 128 without visible range or capacity checks.

Additional incoming machine state supplies a control-address value, a 32-bit operand shifted left by four for the first call, and a signed 16-bit operand shifted left by five for early halfword stores. The explicit inputs therefore do not establish a complete standalone calling convention.

### Outputs and arithmetic

There is no represented return value, success indicator, or ordinary completion path. Observable outputs consist of memory effects, global assignments, and dependency interactions.

Access widths are 8, 16, and 32 bits. Some dependency results are represented as 64-bit quantities whose low and high 32-bit components are consumed separately. Secondary outputs also supply addresses and arguments.

Arithmetic conventions:

- Byte and halfword stores retain the low 8 and low 16 payload bits.
- Selector-byte loads are unsigned and zero-extended.
- Unsigned 32-bit arithmetic wraps modulo \(2^{32}\).
- Logical right shifts introduce zeros.
- Conclusions involving signed left shifts or scaled numeric addresses are conditional on a 32-bit bit-vector interpretation. Portable behavior for signed overflow and negative signed operands is not established.

Each reached dereference requires an appropriate mapping and support for the represented width and alignment. Merely forming or forwarding an address does not establish a local readability or writability requirement for that address; dependency requirements remain unresolved.

Numeric addresses zero, one, and 68 occur as actual access destinations or sources. Endianness, atomicity, alignment-fault behavior, and device-memory semantics are **documented_only**.

### Global-state roles

These labels describe access roles, not authoritative storage identities:

| Role | Established interaction |
|---|---|
| **Address source** | Three reads supply six derived halfword clears. |
| **Clear state** | Five explicit zero assignments precede byte-oriented processing. |
| **Payload state** | Cleared, captured, cleared again, and independently reread. |
| **Direct base** | Read directly to obtain numeric byte-destination bases and retained operands. |
| **Reduced-result state** | Assigned an unsigned result logically shifted right by 18. |

Complete declarations and storage boundaries are unavailable. These roles do not imply independent storage, nonaliasing, ownership, or preservation across calls.

## Behavior

### Entry and input-derived halfword stores

Four indirect calls occur before the first visible store. The first receives twice the third input’s numeric address and the additional 32-bit entry operand shifted left by four. The third receives twice the third-input address in both represented argument positions. The second and fourth contain no explicit argument expressions; hidden inputs and effects remain unresolved.

Let \(P\) denote the third input’s numeric address, \(V\) the fourth input’s halfword payload, \(H\) the narrowed additional signed halfword shifted left by five, and \(Q\) the low halfword of \(P\) shifted left by seven.

The ordered halfword-store trace is:

| Group | Stores, in order |
|---|---|
| Initial pair | \(V\) at \(2P\), then \(H\) at \(P\). |
| First scaled pair | \(V\) at \(128P\), then \(H\) at \(64P\). |
| Next three pairs | Each stores \(V\) at \(128P\), then \(Q\) at \(64P\). |
| Final four pairs | Each stores zero at \(128P\), then \(Q\) at \(64P\). |

Every repetition is a distinct represented event. A final-memory image alone does not describe this behavior when destinations alias or accesses have environmental significance.

### Address-source reads and Clear-state assignments

Three separate Address-source reads supply values \(A\), \(B\), and \(C\), in that order. No dependency call separates them. The resulting halfword zero-store destinations are:

\[
64C,\quad 32B,\quad 2^{20}A,\quad 2^{19}A,\quad
2^{20}A,\quad 2^{19}A.
\]

The first read is retained for the final four destinations. Equality of the reads requires storage stability; external variation is not excluded.

Five explicit assignments of zero to Clear state occur:

1. After these six clears.
2. After two subsequent call pairs.
3. After four further call pairs, before extensive high-result-component processing.
4. After that derived-halfword phase and its trailing clears.
5. After the twelve zero-derived stores described below.

Dependency effects and aliasing writes may change the same storage between assignments. Five explicit assignments do not imply continuous zero state.

### Call-derived halfword processing

The middle phase forwards zeros, retained results, shifted results, and separate components of represented 64-bit results. One result is forwarded unchanged in one argument position and shifted left by eight in another. Later secondary outputs become halfword-address bases.

Several bases are formed from high 32-bit result components shifted left by 16. Destination forms include:

- Twice a derived base and the base itself.
- A base plus its low 24 bits logically shifted right by 14.
- 256 times a base.
- 256 times a base plus a later dependency result.

Retained operands remain snapshots across intervening calls.

Under the stated bit-vector interpretation, a base formed by shifting left by 16 has zero low 16 bits. Narrowing that base, or that base shifted left by two, eight, or ten, therefore produces a zero halfword. This does not remove the associated stores.

A distinct payload masks such a base to its low 30 bits, shifts right by 20, then left by 15 before halfword narrowing. Its value is either zero or 32,768. It is retained across two calls and stored at a destination incorporating a later result.

At the end of this phase, let \(L\) be the retained larger base formed by shifting a high result component left by 16, \(R\) its low 24 bits shifted right by eight, and \(T\) the low halfword of the immediately preceding relevant dependency result. Six consecutive stores occur without an intervening call:

| Order | Destination | Halfword payload |
|---|---|---|
| 1 | \(2R\) | \(T\) |
| 2 | \(R\) | Zero |
| 3 | \(2L\) | \(T\) |
| 4 | \(L\) | Zero |
| 5 | \(2L\) | \(T\) |
| 6 | \(L\) | Zero |

The first undoubled payload is a retained narrowing of \(L\) shifted left by eight; it evaluates to zero under the bit-vector interpretation. The other two undoubled payloads are explicit zeros.

Four trailing halfword clears use the unsigned upper 16-bit portion of \(L\), scaled by \(2^{23}\) and then \(2^{22}\), with that pair repeated. The fourth Clear-state assignment follows.

### Zero-derived accesses and later halfword clears

A subsequent block establishes zero arithmetic operands. All twelve halfword stores in that block consequently attempt to write zero at numeric address zero. They are accesses, not null checks. No local recovery branch is represented.

After the fifth Clear-state assignment, a primary dependency result supplies one doubled-base/base clear pair. Four later call sequences supply secondary-output bases: each of the first three supplies two such pairs, and the fourth supplies one. Within each pair, the doubled destination is written first.

### Byte selection, word dereferences, and forwarded addresses

Byte-oriented processing begins by assigning zero to Payload state from an explicitly zero operand.

A recurring operation reads an unsigned selector byte and stores a byte at numeric address selector plus 17. Its destination range is 17 through 272 inclusive. This differs from a direct store at Direct base plus 17, where the base is not established as an 8-bit selector.

Selector sources include address one, transformed dependency results, retained selectors scaled by two or four plus one, and larger computed addresses involving factors such as 1,024.

Payloads include zero, narrowed shifted results, low bytes of word loads, and narrowed high-bit extracts of retained words. A word load remains a 32-bit access even when only its low byte is subsequently stored.

Visible word stores include destinations at four or sixteen times dependency results plus 20, along with larger-scaled destinations. Visible word loads include computed bases and offsets such as 4 and 20. These accesses do not establish a uniform record size or layout.

Two later word-pointer sequences require a specific distinction:

- Each visibly loads a word at a computed base and another word at base plus four.
- Each also forms an address three 32-bit words beyond the base: a byte displacement of 12.
- In the first sequence, that advanced address is supplied in three argument positions of an unresolved call.
- In the second sequence, the advanced address is supplied in one argument position of an unresolved call.
- Neither sequence visibly loads a word through the advanced address merely by forming and forwarding it.

Thus, these three-word advances do **not** establish word loads at a 12-byte offset. Whether dependencies read, write, retain, or otherwise use the advanced addresses is **documented_only**.

Calls frequently separate byte writes from later selector rereads; subsequent writes may select different destinations. When selector and payload reads occur within one represented store expression, both precede the store, but their relative order is not independently established.

### Payload-state and Direct-base snapshots

**Initial payload capture.** After many calls and byte/word operations, a word store whose destination uses a high result component is followed by a Payload-state read. Calls intervene before this retained snapshot, shifted left by five, becomes a word-store payload. The snapshot is not guaranteed zero.

**First Direct-base capture.** Earlier in byte-oriented processing, Direct base is captured as a 32-bit numeric base. A zero byte is stored at base plus 17. The retained base later supplies arguments, including its left shift by two, and a selector-read address at twice the base plus one. These later uses do not reread the global.

**Later clear and payload capture.** Payload state is explicitly cleared again. Calls follow, then a dependency-derived word destination is cleared. Only afterward is Payload state captured as an unsigned 32-bit value.

This snapshot supplies its low byte, an argument shifted left by two, an argument logically shifted right by six, and a byte obtained by shifting right by 22 and narrowing.

**Second and third Direct-base reads.** The low-byte write independently reads Direct base and uses that base plus 17. After more calls, a third Direct-base read is retained; its base plus 17 receives the right-shift-by-22 byte. Further calls precede a word load at 64 times this retained third base.

**Independent destination capture.** The loaded word is stored at four times its own value plus 20. Payload state is then read independently and multiplied by \(2^{25}\) to form a retained destination basis. Calls intervene before the previously loaded word is stored at that basis plus 20.

The payload and destination snapshots may differ. Neither is guaranteed zero by the earlier explicit clear.

### Other later effects

Two separate groups each store a retained byte at a base plus 17 and then at the same base plus one.

At another retained base, offset 17 receives 8 and later 5, with calls between the stores. A word at numeric address 68 is read for a call after the write of 8, and read again for another call after the write of 5.

Still later, a fresh address-68 word read supplies a payload stored at eight times a dependency result plus 20. After additional calls, a word at a reduced value plus 68 supplies another word-store payload. The reduced value is an unsigned result masked to 30 bits and shifted right by 20, giving a range of zero through 1,023. A zero reduced value does not merge this read with an earlier address-68 access.

Other effects include a byte store at four times a dependency result plus 28, selector rereads around low-byte and high-bit-extract writes, and assignment of an unsigned result shifted right by 18 to Reduced-result state.

A separate later result is also shifted right by 18 and retained for arguments. Both reduced values range from zero through 16,383; shifting either retained value right by 19 yields zero. This arithmetic does not establish global preservation.

### Unconditional repeating phase

Before the loop, a dependency result is shifted left by two into a 32-bit value. A selector is read from address one, and the shifted result’s low byte is stored at selector plus 17.

Each iteration contains two five-call groups:

1. The first begins with the current shifted result and the retained selector shifted left by 18. Its last call supplies another result.
2. Address one is read afresh. The selected destination plus 17 receives a retained payload source shifted right by 22 and narrowed to a byte.
3. The second group begins with the preceding result shifted left by two. Its final result, shifted left by two, supplies the next iteration’s argument value.
4. The retained payload source becomes zero.

The first iteration’s payload source is the pre-loop shifted result. Every subsequent iteration stores a zero byte while still reading a fresh selector. Each newly read selector is retained for the following iteration’s first call.

No exit condition, timeout, completion flag, or normal return is represented.

## Side effects

Calls, accesses, and assignments are ordered as described, except for unresolved relative read ordering within individual expressions. This establishes neither hardware memory ordering nor atomicity.

Derived addresses may alias globals, earlier destinations, or later sources. Repeated stores and fresh reads remain distinct events even when addresses coincide.

No explicit allocation, release, ownership transfer, locking, barrier protocol, transaction, rollback operation, or local restoration branch is established. Dependencies may perform such operations. Their absence from this body does not establish their absence from the wider execution.

No explicit validation, error return, or local recovery branch is represented. Dependency results become operands and addresses without visible success checks. Faults, nonreturning dependencies, interruption, or nonlocal transfers may prevent later events. Handling and restoration are **documented_only**.

## Dependencies

**F-UNKNOWN-001** denotes the unresolved indirect dependency set. It does not assert that every call reaches one function.

Established interactions include constructed targets, zero through four explicit argument expressions, 32-bit results, separately consumed components of represented 64-bit results, and secondary outputs used as addresses or arguments.

Forwarded addresses include three-word advances, corresponding to 12-byte displacements from computed word-pointer bases. Forwarding establishes argument values, not dereferences, access widths, ownership, or lifetime obligations.

Dependency identities, complete calling conventions, hidden inputs, preservation guarantees, memory effects, ownership behavior, error signaling, nonreturning behavior, and possible restoration of earlier storage are **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests. Preceding operations must complete and reached accesses must be supported.

1. **Early truncation.** An additional signed halfword of 2 supplies payload 64 at \(P\). For \(P=512\), \(Q\) is zero; its stores still occur.

2. **Independent Address-source reads.** Values 1, 2, and 3 produce zero-store destinations 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

3. **Repeated writes.** Address \(128P\) receives four stores of \(V\), followed by four zero stores. Replacing these with one final store does not preserve the trace.

4. **Clear-state count.** Reaching byte-oriented processing traverses five explicit zero assignments to Clear state, without guaranteeing continuous zero state.

5. **Doubled destinations.** For \(L=\text{0x00120000}\) and \(T=\text{0xBEEF}\), \(R=\text{0x1200}\). The six-store group writes \(T\) at \(\text{0x2400}\), zero at \(\text{0x1200}\), then twice writes \(T\) at \(\text{0x00240000}\) followed by zero at \(\text{0x00120000}\).

6. **Selectors.** Selector values 3 and 255 select byte destinations 20 and 272. A later selector read may differ.

7. **Address formation versus access.** For a later computed word-pointer base of 4,096, the relevant sequence visibly loads words at 4,096 and 4,100 and forms advanced address 4,108 for dependency arguments. This does not establish a word read at 4,108. Any dependency access there remains unresolved.

8. **Retained payload.** An initial Payload-state snapshot of 7 supplies a later word payload of 224 despite subsequent global changes.

9. **Independent snapshots.** A later payload snapshot of \(2^{22}+5\) supplies bytes 5 and 1. An independent destination snapshot of 3 supplies destination \(3\times2^{25}+20\).

10. **Direct-base retention.** Second and third Direct-base reads of 100 and 200 select destinations 117 and 217. The later scaled word load uses 12,800 from the retained third value.

11. **Fresh fixed-address reads.** Address-68 reads after the writes of 8 and 5 may return different words. Later fixed and derived reads remain separate accesses.

12. **Loop transition.** A pre-loop shifted result of \(2^{24}\) supplies first-iteration byte payload 4. Later iterations supply zero with fresh selector reads.

13. **Failure boundary.** An inaccessible address zero may fault during the twelve-store block. No local recovery is established; external recovery or restoration remains unresolved. Indefinitely completing operations remain in the final loop rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Representation fidelity, function boundary, and complete entry convention.
- Executable treatment of signed arithmetic and numeric-address conversion.
- Complete global declarations, access widths, overlap, and preservation.
- Mapping, alignment, byte order, atomicity, and device-memory behavior.
- Dependency identities, hidden inputs, memory effects, ownership, and failures.
- Whether dependencies dereference forwarded addresses, including three-word advances.
- Whether dependencies or external handling restore earlier writes.
- Reentrancy, concurrent-call safety, interruption, and nonlocal termination.

Initialization or device programming remains inferred intent, not an acceptance requirement.

## Evidence

Established claims derive from the supplied static body and width-aware data flow, not comments, storage names, or prior prose.

The body represents three Address-source reads, five Clear-state assignments, distinct Payload-state and Direct-base capture boundaries, repeated address-68 word reads, and an unconditional final loop.

The later word-pointer sequences visibly distinguish base and base-plus-four word loads from three-word address advances supplied to unresolved calls. The advances establish 12-byte address displacements, not additional local word loads.

Arithmetic conclusions follow from represented widths, masks, shifts, and narrowing, subject to the signed-arithmetic qualifications above. No dependency implementation, execution trace, or runtime behavior has been independently verified.
