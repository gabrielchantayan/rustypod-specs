<!-- Trusted provenance: F-d47dacb8e553; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d47dacb8e553

## Purpose

F-d47dacb8e553 performs an ordered sequence of indirect calls and mixed-width memory transactions, then enters an unconditional loop of further calls and byte writes. If that loop is reached, dependencies return, and accesses succeed, no normal return is represented.

The behavioral contract concerns the **access-and-call trace**, not merely final memory contents. Repeated writes, intermediate values, fresh shared-state observations, and values retained across calls are significant.

**Inferred intent:** Some operations resemble initialization or control transactions. No device, protocol, application purpose, or successful configuration is established.

**Evidence boundary:** These requirements describe the supplied static representation. Missing declarations, unresolved indirect interfaces, overlapping storage, and notices about omitted regions limit conclusions about the underlying executable.

## Interface

### Apparent inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No direct use shown |
| Second | 32 bits | No direct use shown |
| Third | 32-bit numerical address | Halfword destination and source of scaled addresses and payloads |
| Fourth | 16 bits | Initial halfword payload |

Additional incoming machine state supplies a word shifted left by four, a signed halfword shifted left by five, and a return-link-like quantity used to construct the first indirect target. The apparent argument list is therefore not a complete invocation interface.

The third input is used numerically, including multiplication of its address value. No containing allocation, valid extent, or ordinary record type is established.

### Outputs, ownership, and preconditions

No return value or normal return path is visible. Outputs comprise memory transactions, shared-state changes, dependency invocations, and their effects.

No allocation, release, reference counting, or ownership transfer is identifiable. Passing an address to an unresolved dependency does not establish borrowing, transfer, release responsibility, or lifetime extension.

Progress requires each preceding access to succeed and each preceding dependency to return. No visible validation checks nullness, alignment, bounds, permissions, targets, or dependency-produced addresses. There is no represented error result, rollback, recovery, or cleanup path. Failure may leave all preceding effects intact.

## Behavior

### Widths and notation

Explicit byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Stores retain the destination width’s low bits. Represented 64-bit results are separated into low and high 32-bit components; the actual return convention remains unresolved.

For the formulas below, \(S_k(x)\) denotes left shift by \(k\), **conditionally interpreted as 32-bit machine arithmetic**, discarding bits above bit 31. Address multiplication and addition use that same conditional interpretation. Unsigned right shifts insert zeros. This does not establish portable semantics for signed overflow or signed left shifts.

Define:

\[
\Delta(x)=((x\mathbin{\&}0xffffff)\mathbin{\mathrm{>>}}14).
\]

An explicit unsigned byte selector plus 0x11 selects an address from 0x11 through 0x110. That bound does not automatically apply to undeclared named shared selectors.

Descriptive shared-state roles are:

- **Shared base:** three opening observations.
- **Reset storage:** five explicit clears.
- **Shared-word storage:** two clears and three later samples. The role name does not establish its declaration or access width.
- **Shared selector:** one observation during the copy train and two near the end.
- **Supervisor storage:** one explicit reduced-result update.
- **Fixed-address reference:** three separately occurring named observations associated with numerical address 0x44. Their read widths and signedness are unresolved.

These roles need not be disjoint. Calculated accesses may alias them.

### Opening transactions and reset boundaries

Let \(p\) be the third input’s numerical address and \(v\) the fourth input. Four calls precede the first store. Their explicit argument lists are, in order:

1. \(2p\), and the additional incoming word shifted left by four.
2. No explicit arguments.
3. \(2p,2p\).
4. No explicit arguments.

The first target depends on incoming execution state. Later displayed target constructions use constants, without establishing dependency identities.

Eighteen halfword stores follow:

| Portion | Ordered halfword effects |
|---|---|
| First pair | \(v\) at \(2p\); incoming signed halfword shifted left by five at \(p\) |
| Second pair | \(v\) at \(128p\); the same shifted halfword at \(64p\) |
| Next three pairs | \(v\) at \(128p\); low halfword of \(S_7(p)\) at \(64p\) |
| Final four pairs | Zero at \(128p\); low halfword of \(S_7(p)\) at \(64p\) |

No original halfword is read from \(p\). Aliasing does not combine the stores.

Three shared-base observations occur before the following clearing stores. For observations \(B_1,B_2,B_3\), in read order, six halfword zeros target:

\[
64B_3,\quad32B_2,\quad1048576B_1,\quad524288B_1,\quad
1048576B_1,\quad524288B_1.
\]

The five reset-storage clears occur:

1. After these six stores.
2. After two preparation/completion pairs.
3. After four further preparation/completion pairs.
4. After the six result-derived groups and trailing halfword transactions below.
5. After twelve halfword zero stores at numerical address zero.

Reset-storage access width is unresolved.

Between clears one and two, preparations receive four zeros and then two retained zeros; each is followed by a no-explicit-argument completion.

Between clears two and three, a four-zero preparation is completed. Its result feeds the next preparation as result shifted left by eight, zero, result, zero. The next completion feeds the third argument of an otherwise-zero four-argument preparation. The following completion feeds the first and third arguments of another otherwise-zero preparation. No result is tested as a status.

### Six result-derived halfword groups

Each group contains two paired-result stages and a scalar-result stage. Each paired stage comprises preparation, completion, forwarding of low component, high component, and a third quantity, then another no-explicit-argument call. The scalar stage prepares with the second high component shifted by nineteen and sixteen; its completion is forwarded as one argument, followed by another no-explicit-argument call.

For group \(n\), \(A_n\) and \(H_n\) are the first and second high components, and \(X_n=S_{16}(H_n)\). \(O_n\), where present, is a later offset-producing completion.

| Group | First preparation arguments | First forwarding’s third quantity | Second preparation arguments | Second forwarding’s third quantity |
|---:|---|---|---|---|
| 1 | Four zeros | Zero | \(S_{19}(A_1),S_2(A_1)\) | \(S_{16}(A_1)\) |
| 2 | \(S_{21}(X_1),S_{18}(X_1),S_8(X_1),S_{18}(X_1)\) | \(S_{18}(X_1)\) | \(S_{28}(S_{18}(X_1)),S_{16}(A_2)\) | \(S_{25}(S_{18}(X_1))\) |
| 3 | \(S_{19}(X_2),S_{16}(X_2),S_8(X_2),S_{16}(X_2)\) | \(S_{16}(X_2)\) | \(S_{19}(A_3),S_2(A_3)\) | \(S_{16}(A_3)\) |
| 4 | \(S_{19}(O_3),S_{16}(O_3),S_8(X_3),S_{16}(O_3)\) | \(S_{16}(O_3)\) | \(S_{28}(S_{16}(O_3)),S_{16}(A_4)\) | \(S_{25}(S_{16}(O_3))\) |
| 5 | \(S_{19}(O_4),S_{16}(O_4),S_8(X_4),S_{16}(O_4)\) | \(S_{16}(O_4)\) | \(S_{19}(A_5),S_2(A_5)\) | \(S_{16}(A_5)\) |
| 6 | \(S_{19}(O_5),S_{16}(O_5),S_8(X_5),S_{16}(O_5)\) | \(S_{16}(O_5)\) | \(S_{28}(S_{16}(O_5)),S_{16}(A_6)\) | \(S_{25}(S_{16}(O_5))\) |

Let \(Q_n\) be each group’s final stored halfword payload.

| Group | Ordered halfword effects |
|---:|---|
| 1 | Zero at \(2X_1\); zero at \(X_1+\Delta(X_1)\); low halfword of \(S_2(X_1)\) at \(2X_1\); \(Q_1=\operatorname{low}_{16}(S_8(X_1))\) at \(X_1\) |
| 2 | Zero at \(2X_2\); \(Q_1\) at \(X_2+\Delta(X_2)\); zero at \(2X_2\); \(Q_2=\operatorname{low}_{16}(S_8(X_2))\) at \(X_2\) |
| 3 | Low halfword of \(X_3\) at \(2X_3\); \(Q_2\) at \(X_3+\Delta(X_3)\); offset call pair; mask-derived payload at \(256X_3+O_3\); \(Q_3=\operatorname{low}_{16}(S_8(X_3))\) at \(256X_3\) |
| 4 | Zero at \(2X_4\); \(Q_3\) at \(X_4+\Delta(X_4)\); offset pair; zero at \(256X_4+O_4\); \(Q_4=\operatorname{low}_{16}(S_{10}(X_4))\) at \(256X_4\) |
| 5 | Zero at \(2X_5\); \(Q_4\) at \(X_5+\Delta(X_5)\); offset pair; zero at \(256X_5+O_5\); \(Q_5=\operatorname{low}_{16}(S_8(X_5))\) at \(256X_5\) |
| 6 | Zero at \(2X_6\); \(Q_5\) at \(X_6+\Delta(X_6)\); offset pair; zero at \(256X_6+O_6\); \(Q_6=\operatorname{low}_{16}(S_8(X_6))\) at \(256X_6\) |

Offset preparations receive \(X_n\). Target constructions differ between groups 3–4 and 5–6; equivalent dependency behavior is not established.

Group 3’s mask-derived payload is:

\[
\operatorname{low}_{16}
\left(S_{15}((X_3\mathbin{\&}0x3fffffff)\mathbin{\mathrm{>>}}20)\right).
\]

After group 6, \(D=(X_6\mathbin{\&}0xffffff)\mathrm{>>}8\). Halfword stores write the low halfword of \(O_6\) at \(2D\), then \(Q_6\) at \(D\). Two pairs then write the low halfword of \(O_6\) at \(2X_6\) and zero at \(X_6\). Four zeros follow, alternating between \(8388608(X_6\mathrm{>>}16)\) and \(4194304(X_6\mathrm{>>}16)\).

### Zero-address and additional-output clearing

After reset clear four, seven preparation/completion pairs have respectively four, two, two, four, four, four, and two explicit zero arguments. Their expressions reduce to zero independently of dependency effects.

Twelve separate halfword zero stores target numerical address zero, followed by reset clear five.

A four-zero preparation produces paired components, forwarded with zero. The following completion supplies an address; halfword zeros target twice that address and the address itself.

Four three-zero preparation/completion pairs supply additional machine outputs used as addresses. Each of the first three causes four alternating halfword zeros at twice its address and its address. The fourth causes two such stores. These outputs are not established as ordinary scalar return values.

Shared-word storage is then cleared for the first time.

### Forty copy/clear transactions

A preliminary sequence writes a word zero at four times a completion plus 0x14. A later completion, multiplied by four, supplies a byte payload through a selector read at address 1. Calls intervene before address 1 is reread to select a destination to clear.

For each subsequent transaction \(n\):

- \(b_n\) is its base.
- Copy selector \(t_n\) is read as an unsigned byte at \(1024(b_n+8)+1\).
- A 32-bit word at \(b_n+4\) supplies the low byte written at \(t_n+0x11\).
- After calls, fresh selector \(z_n\) selects a byte destination \(z_n+0x11\) to clear.
- \(P_n,H_n\) are the primary and represented high components of the completion immediately after that transaction’s first call.
- “Same” means reread the copy-selector address, not reuse its value.

| \(n\) | Base \(b_n\) | Clear-selector source |
|---:|---|---|
| 1 | Four times a new completion | \(2P_1+1\) |
| 2 | \(b_1+8\) | \(2z_1+1\) |
| 3 | \(b_2+8\) | Same |
| 4 | \(2H_3\) | Same |
| 5 | \(2z_3\) | \(2H_5+1\) |
| 6 | \(b_5+8\) | \(2z_5+1\) |
| 7 | \(b_6+8\) | Same |
| 8 | \(2(b_7+8)\) | Same |
| 9 | \(z_8\) | \(2(b_9+8)+1\) |
| 10 | \(b_9+8\) | \(2(b_{10}+8)+1\) |
| 11 | \(b_{10}+8\) | Same |
| 12 | \(4z_{10}\) | Same |
| 13 | \(2z_{11}\) | \(2z_{12}+1\) |
| 14 | \(b_{13}+8\) | \(2z_{13}+1\) |
| 15 | \(b_{14}+8\) | Same |
| 16 | \(2t_{15}\) | Same |
| 17 | \(2t_{16}\) | \(4t_{17}+1\) |
| 18 | \(b_{17}+8\) | \(2(b_{18}+8)+1\) |
| 19 | \(b_{18}+8\) | Same |
| 20 | \(2(b_{19}\mathrm{>>}22)\), unsigned | Same |
| 21 | \(2z_{19}\) | First named shared-selector sample |
| 22 | \(b_{21}+8\) | \(2z_{21}+1\) |
| 23 | \(b_{22}+8\) | Same |
| 24 | \(2048(b_{23}+8)\) | Same |
| 25 | \(z_{23}\) | \(2048(b_{25}+8)+1\) |
| 26 | \(b_{25}+8\) | \(2048(b_{26}+8)+1\) |
| 27 | \(b_{26}+8\) | Same |
| 28 | \(2z_{25}\) | Same |
| 29 | \(2z_{27}\) | \(2z_{28}+1\) |
| 30 | \(b_{29}+8\) | \(2z_{29}+1\) |
| 31 | \(b_{30}+8\) | Same |
| 32 | \(4P_{31}\) | Same |
| 33 | \(z_{32}\) | \(4P_{33}+1\) |
| 34 | \(b_{33}+8\) | \(4z_{33}+1\) |
| 35 | \(b_{34}+8\) | Same |
| 36 | \(4H_{35}\) | Same |
| 37 | \(4z_{35}\) | \(4H_{37}+1\) |
| 38 | \(b_{37}+8\) | \(4z_{37}+1\) |
| 39 | \(b_{38}+8\) | Same |
| 40 | \(4(b_{39}+8)\) | Same |

The named transaction-21 sample is not an explicit byte dereference; its declaration and load width remain unresolved.

Calls separate each copy from its clear and each clear from the next copy. The recurring boundary comprises an explicit-argument call, completion, forwarding call, four no-explicit-argument calls, clear, a call receiving four times the latest completion, and four further no-explicit-argument calls. Argument constructions vary.

Additional machine outputs supply doubled forwarding after transaction 2 and quadrupled forwarding after transaction 34. Transaction 18 retains its source word for forwarding after unsigned right shift by twenty-two and left shift by one. Transactions 14–17 retain selectors in distinct argument streams.

Where source-word and selector reads occur in one expression without separate sequencing, their mutual order is unresolved; both precede the byte store.

### Subsequent word and byte transactions

After transaction 40, retained \(z_{40}\) is stored as a word at \(4z_{40}+0x14\), then, after calls, at four times a completion plus 0x14.

A new unsigned completion \(U\) supplies \(4U\), stored at \(16U+0x14\). A word read at \(4U+0x14\), shifted left by two, feeds a call. Retained \(4U\) is later stored at another completion-derived destination. A separate word read at

\[
((U\mathbin{\&}0x3fffffff)\mathrm{>>}20)+0x14
\]

supplies retained word \(W\).

An ensuing paired completion supplies low component \(L\) and high component \(H\). **Before the next forwarding call**, the represented sequence establishes the retained address \(A=S_2(L)\), reads an unsigned byte selector at \(16U+1\), and writes the low byte of \(W\) at selector plus 0x11. **Only after that selector read and byte store** does forwarding occur, with arguments in this order:

\[
A,\quad H,\quad S_2(W),\quad A.
\]

The initial byte write must not be moved after forwarding. The opaque dependency may observe or mutate the selector, selected destination, or other memory. A fault during the selector read or byte store also prevents reaching that forwarding call.

Further calls include another paired completion and forwarding with the retained \(W\) shifted left by five. Later, \(16U+1\) is reread; its newly selected destination receives the low byte of \(W\mathrm{>>}22\).

Only after that second byte transaction and further calls is a 32-bit word loaded from retained address \(A\). **The address is \(S_2(L)\), not \(L\); the loaded value, not the address, is multiplied by 0x400.** This product is stored at sixteen times a completion plus 0x14 and supplies a word read at product plus 0x14. It survives calls and is stored again at four times a later completion plus 0x14.

The newly read word, unsigned-right-shifted by twenty-two and increased by 0x14, selects another word read. That second word supplies a direct byte-write base. Stores at offsets 0x11 then 1 receive the product’s retained low byte.

A later unsigned completion establishes a separate base scaled by 0x80. Bytes at offsets 0x11 then 1 receive the low byte of an earlier completion scaled by eight. Subsequent word transactions include:

- A paired high component scaled by four plus 0x14, receiving a mask/shift-derived payload.
- A completion scaled by four plus 0x14, receiving the first shared-word sample shifted left by five.
- The unsigned completion scaled by 0x200 plus 0x14, receiving its retained 0x80-scaled value.
- A later completion scaled by four plus 0x14, receiving that same retained value.

The first shared-word sample precedes intervening calls; it is not sampled at its eventual store.

A new completion supplies a four-times byte payload through the preceding 0x80-base selector. Its own 0x80-scaled address is retained. Intervening word transactions store a retained four-times value at its 0x1000-scaled destination, preserve an originating completion shifted left by twelve for two other stores, and store a fresh completion’s four-times value at its sixteen-times destination.

The retained selector source is then sampled for a result-derived byte write and, after calls, reread for a zero write.

A word loaded directly from the retained 0x80-scaled address is shifted left by ten. Byte 8 is written at that address plus 0x11. A call receives the shifted word and the **first fixed-address sample**. After calls, byte 5 replaces byte 8. Another call receives a newly shifted result and the **second fixed-address sample**. These observations are distinct; neither has an established read width.

Further stores retain an earlier completion shifted left by seventeen, first at a sixteen-times destination and then a four-times destination. A fresh completion’s four-times value is likewise stored at its sixteen-times destination and later at another four-times destination.

An eight-times result is written through a selector at 64 times a retained completion plus one. Calls precede selector rereading and clearing. Another additional machine output supplies two call arguments and a later selector source at twice that output plus one; an earlier shifted word supplies the third argument.

Two record-like transactions use 0x800-scaled bases. Each accesses words at offsets zero and four and passes offset twelve to calls. This establishes layout, not a declared type. Effects include a low-byte write selected through the offset-zero word scaled by 0x400, its later reread and clear, a direct byte write at four times a completion plus 0x1c, and two separately selected clears through 0x800000 times a retained completion plus one. The second record’s retained offset-four word later supplies a byte payload shifted right by twenty-two.

### Final shared-state transactions

Shared-word storage is cleared a second time. Five calls precede a word-zero store at four times a completion plus 0x14. The second overall shared-word sample follows.

That sample survives calls. Two separate shared-selector observations select destinations receiving its low byte and, later, its unsigned-right-shift-by-twenty-two payload. Calls also receive its left-shift-by-two and right-shift-by-six forms.

A word is read at 64 times the latest shared-selector observation and stored at four times itself plus 0x14. The third shared-word sample, multiplied by 0x2000000, establishes another destination. After calls, the previously loaded word is stored there at offset 0x14.

A new unsigned completion supplies a selector-based byte payload shifted left by two and, after calls and selector rereading, a payload masked to thirty bits and shifted right by twenty.

Another completion determines a word-store destination at eight times itself plus 0x14. The **third fixed-address sample** supplies the value converted for this 32-bit store. Its consumer does not establish the sample’s load width or original signedness.

That completion’s masked-thirty-bit value shifted right by twenty is retained. After calls, an **explicit 32-bit load** at the retained reduced value plus 0x44 supplies another completion-derived word store. This calculated load is distinct from the three named fixed-address observations and need not address exactly 0x44.

The reduced value is written through a byte selector at four times the original completion plus one; calls precede selector rereading and clearing.

Two distinct unsigned completion results are subsequently shifted right by eighteen. The first updates supervisor storage and is forwarded three times to a call. The second is retained for later arguments without a visible supervisor update. Each reduced value’s subsequent unsigned right shift by nineteen is zero; this does not establish preservation of shared storage by calls.

Address 1 supplies two fresh selectors for zero writes, separated by calls. The second selector is retained and stored as a word at four times an additional machine output plus 0x14. Further word transactions write zero, then perform two successive retain-and-store sequences: four times a completion is stored at sixteen times that completion plus 0x14 and, after calls, at four times a later completion plus 0x14.

### Terminal loop

Immediately before the loop, a completion shifted left by two supplies a byte payload through a fresh selector at address 1. The shifted result and selector are retained.

Each iteration begins with a call receiving the current shifted result and retained selector shifted left by eighteen, followed by four no-explicit-argument calls. Address 1 is reread, and its new selector selects a byte destination at selector plus 0x11. Another call receives four times the latest completion, followed by four no-explicit-argument calls. Four times the final completion becomes the next iteration’s shifted result.

The first iteration writes the low byte of the initial shifted result unsigned-right-shifted by twenty-two. Its separate payload source is then zeroed, so subsequent loop writes are zero. The selector supplied to an iteration’s opening call need not equal the selector reread for its byte write.

No exit condition or normal return is visible.

## Side effects

Explicit named effects comprise five reset clears, two shared-word clears and three samples, three shared-selector samples, three fixed-address samples of unresolved width, and one supervisor-storage update. Calculated byte, halfword, and word accesses occur additionally.

Counts exclude dependency effects and calculated-address aliases. Distinct roles may concern overlapping storage.

Every indirect call is an opaque side-effect boundary. No dependency is established to preserve globals, addressable memory, selector values, pointer validity, or ownership. In particular, the initial \(W\)-derived byte transaction is already complete when forwarding receives the scaled paired-low address.

No atomicity, barrier, device-register, concurrency, reentrancy, or bounded-time guarantee is established.

## Dependencies

The supplied opaque mapping identifies only the subject, **F-d47dacb8e553**. Opaque IDs for indirect dependencies are unavailable and remain **documented_only**. “Preparation,” “completion,” and “forwarding” describe call roles, not dependency identities.

Unresolved properties include target resolution, calling conventions, argument widths beyond represented expressions, paired-result interpretation, additional machine outputs, memory effects, ownership, callbacks, errors, and non-return.

Similar target constructions do not establish identical callees. Recursive invocation of F-d47dacb8e553 is not established.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Independent base observations.** If opening shared-base observations are 1, 2, and 3, clearing destinations are 192, 64, 1048576, 524288, 1048576, and 524288. Sampling once changes the trace.

2. **Repeated or overlapping stores.** If group 2’s destinations alias, all four stores still occur in the specified order. Final-value equivalence alone is insufficient.

3. **Offset result.** A nonzero group-4 offset selects \(256X_4+O_4\) before the separate store at \(256X_4\).

4. **Fresh selectors.** Copy selector 0xff and subsequent clear selector 2 select destinations 0x110 and 0x13. The clear must not reuse the copy observation.

5. **Retained selectors.** If transactions 23 and 24 obtain different clear selectors, transaction 25 still uses transaction 23’s observation as its base. Transaction 28 similarly retains transaction 25’s observation.

6. **Byte transaction before forwarding.** Suppose \(U=0x10\), \(W=0x004000ab\), \(L=0x100\), and the initial byte selector at 0x101 is 2. The byte write of 0xab at 0x13 precedes forwarding with arguments \(0x400,H,0x010002ac,0x400\). If that call changes the selector to 5 and it remains 5 until the later reread, the later \(W\mathrm{>>}22\) byte write is 1 at 0x16. Moving the initial selector read or initial store after forwarding violates the contract.

7. **Failure before forwarding.** If the initial selector read or \(W\)-derived byte store faults, the following forwarding call has not yet occurred. Calling first would change the effects preceding failure.

8. **Scaled paired-low address.** With paired low component 0x100, the later word load uses 0x400, not 0x100. If the load yields 3, its product is 0xc00 and the product-relative word read uses 0xc14.

9. **Address truncation.** Under the conditional 32-bit model, paired low component 0x40000003 produces retained address 0x0000000c. Unbounded arithmetic would differ.

10. **Fixed-address observations.** Different values at the three sampling positions may reach two calls and the later word store. Caching one observation is unsupported; prescribing three 32-bit loads is also unsupported without declaration or machine-level evidence.

11. **Shared mutation and intermediate values.** Dependencies may change shared-word storage after its second clear. Later samples are independent. Likewise, byte 8 must precede calls and byte 5 at the retained address plus 0x11.

12. **Non-return.** With supported accesses and returning dependencies, the terminal loop continues indefinitely. An earlier address-zero fault is not normal completion or recovery.

## Uncertainties

The following remain **documented_only**:

- Reliability of the apparent function boundary, inputs, and additional incoming state.
- Exact executable semantics of signed shifts and overflow-prone arithmetic.
- Indirect dependency identities, interfaces, effects, and additional outputs.
- Missing shared declarations, including fixed-address read widths and signedness.
- Conversions from undeclared shared references into call arguments or explicit stores.
- Shared-location widths, overlap, and special-address meaning.
- Mutual order of reads not separately sequenced.
- Mapping, alignment, permissions, byte order, and pointer lifetimes.
- Consequences of omitted regions for executable control flow.
- Whether the underlying executable exhibits the represented infinite loop.

The initial \(W\)-derived selector read and byte store preceding forwarding are established by separate sequencing, not an unresolved expression-evaluation order.

Initialization intent remains inferred. Memory safety, successful configuration, meaningful final state, and termination are not established.

## Evidence

The supplied static representation establishes the relevant paired-result sequence: derive the address from the low 32-bit component shifted left by two; read the byte selector at \(16U+1\); store \(W\)’s low byte through that selector; then invoke forwarding with the scaled address in the first and fourth argument positions, the high component second, and \(W\) shifted left by two third.

It separately establishes a later selector reread and byte store before the eventual word dereference through that retained scaled address. Multiplication by 0x400 applies to the loaded word.

Three separately occurring named fixed-address references lack declarations. Two feed calls and one feeds an explicit 32-bit store; these uses establish consumers and sampling positions, not read widths. A later calculated dereference at a reduced value plus 0x44 explicitly establishes a separate 32-bit load.

Other static evidence supports the opening shared-base observations, ordered mixed-width accesses, differentiated halfword groups, additional-output destinations, forty copy/clear transactions, retained values across calls, independent shared-state samples, and unconditional terminal loop.

Notices about omitted regions and overlapping storage constrain confidence without resolving missing behavior. No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
