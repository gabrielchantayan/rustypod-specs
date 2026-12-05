<!-- Trusted provenance: F-ca6f9a6f72f1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ca6f9a6f72f1

## Purpose

F-ca6f9a6f72f1 performs an ordered sequence of indirect calls, computed-address memory accesses, and global-state updates, then enters an unconditional repeating phase.

**Established static evidence:** the represented body has no normal return, explicit error return, or exit from its final loop. Its observable effects include individual byte, halfword, and word writes; global reads and writes; and indirect dependency invocations.

**Inferred intent:** some repeated clearing and paired writes resemble setup or control activity. No application-level purpose is established, and this interpretation is not an acceptance requirement.

**Unknown:** whether the supplied representation accurately identifies executable boundaries, calling conventions, and the relevant address spaces. The contract below describes the supplied static behavior, not a verified runtime service.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the body |
| Second argument | 32 bits | No explicit use in the body |
| Third argument | 32-bit address representation | Writable address and numeric source for other addresses and values |
| Fourth argument | 16 bits | Repeated initial halfword payload |

Let **P** denote the third argument’s address bits and **V** the fourth argument’s value. These are contract labels, not source identifiers.

Although the third argument is represented as referring to signed 16-bit storage, no array length or ordinary buffer layout is established. Numeric destinations such as 64P and 128P are scaled addresses, not element offsets from P.

### Ambient inputs

The trace also depends on incoming machine state, including:

- A word used to derive the first indirect-call target.
- A word shifted left by four for the first call.
- A signed halfword used in early stores.
- Global observations, computed-address memory contents, indirect-call results, and secondary machine-register outputs.

The explicit arguments alone do not determine execution.

### Outputs and completion

There is no established normal return value. If every reached access succeeds and every dependency returns, execution eventually remains in the final loop.

Dependencies may fail to return or may transfer control elsewhere. Memory accesses may fail under an actual execution environment. No local recovery or error-reporting channel is shown.

### Widths and layout

Direct accesses use 8-bit bytes, 16-bit halfwords, and 32-bit words. Some represented call results are 64 bits and are consumed as low and high 32-bit portions.

Address expressions below use 32-bit bit-pattern arithmetic. Narrowing a stored value retains its low 8 or 16 bits as appropriate. Explicit unsigned right shifts are logical.

This convention captures the represented machine-width operations; it does not establish portable signed-overflow semantics. Exact behavior of overflowing signed operations and integer-to-address conversions remains `documented_only`.

Byte order, alignment requirements, permissions, and address-space mapping are unknown. There is no established packed structure, buffer extent, or non-aliasing guarantee.

## Behavior

### Ordering and observation boundaries

Separate displayed accesses remain separate events. Repeated stores must not be collapsed merely because their addresses and values coincide.

Every dependency invocation is a possible memory and global mutation boundary. A saved observation remains a saved value, but a subsequent explicit read is a fresh observation. Equal global names do not imply equal observed values.

The represented statement order establishes sequencing between accesses and calls. Where one expression contains independent reads, their finer relative order is not established; each supplying read nevertheless precedes the dependent store or invocation.

No explicit argument validation, bounds check, null check, target validation, status check, or recovery branch is shown. Aliasing is governed by access order, not excluded by the interface.

### Initial calls and halfword writes

Four indirect invocations precede the initial stores:

1. A call receives 2P and the ambient word shifted left by four.
2. A call has no displayed explicit arguments.
3. A call receives 2P in both displayed argument positions.
4. Another call has no displayed explicit arguments.

The first target depends on incoming machine state. Later early targets are calculated using represented constants. Target identity and actual calling conventions are unresolved.

Let **H** be the low 16 bits of the ambient signed halfword shifted left by five, and **J** the low 16 bits of P shifted left by seven.

The initial halfword trace is:

| Store order | Numeric destination | Halfword payload |
|---:|---|---|
| 1 | 2P | V |
| 2 | P | H |
| 3 | 128P | V |
| 4 | 64P | H |
| 5–10 | Three successive pairs at 128P, then 64P | V, then J |
| 11–18 | Four successive pairs at 128P, then 64P | Zero, then J |

No calls intervene among these eighteen stores. The original halfword at P is not read to produce H or J. J comes from the address bits themselves.

### Three global observations before the clearing phase

The next phase reads one 32-bit global **three times before its first clear**. Denote the observations, in order, by **S₁**, **S₂**, and **S₃**:

- S₁ is saved for the final four clears.
- S₂ supplies the destination scaled by 32.
- S₃ supplies the destination scaled by 64.

The six halfword clears then occur in this order:

| Clear order | Numeric destination |
|---:|---|
| 1 | 64S₃ |
| 2 | 32S₂ |
| 3 | 1,048,576S₁ |
| 4 | 524,288S₁ |
| 5 | 1,048,576S₁ |
| 6 | 524,288S₁ |

There are no intervening calls among these three reads and six stores. That does not establish that the three observations are equal: external mutation, mapped-memory behavior, and global volatility are unresolved. Replacing them with one read requires an additional stability guarantee.

The body subsequently writes zero to **global A**. This and other global labels identify access roles, not proven independent storage objects.

### Call-driven halfword destinations

Call chains follow, separated at several points by further zero assignments to global A. Displayed arguments include zeros, repeated returned words, shifted returned words, and low/high portions of represented 64-bit results. Results are used without a success or address-validity check.

A recurring halfword address basis is a high result word shifted left by 16. For such a basis **T**, destinations include:

- 2T and T.
- T plus the logical right shift by 14 of its low 24 bits.
- 256T.
- A dependency-returned displacement plus 256T.

Call arguments include shifts by 2, 8, 16, 18, 19, 21, 25, and 28 at different points. Similar argument shapes do not establish interchangeable dependencies.

Many halfword payloads necessarily become zero after narrowing. In particular, the low 16 bits of T, T shifted left by two, and T shifted left by eight are zero.

One distinct payload extracts the low 30 bits of a 32-bit quantity, shifts them right by 20, then left by 15, and narrows to 16 bits. Only original bit 20 survives; the resulting halfword is either zero or 0x8000.

A later address uses the low 24 bits of a basis shifted right by eight. Stores through that address and the earlier basis remain distinct, ordered events.

After further calls using locally established zeros, twelve consecutive halfword stores have numeric destination zero and payload zero under the stated arithmetic convention. Low-address access is therefore part of the continuing represented path, not merely a possible consequence of an invalid explicit argument.

### Returned and secondary-output addresses

A subsequent call result supplies an address for two halfword clears, first at twice that address and then at the address itself.

Four further call groups supply secondary machine-register outputs. The first three groups each produce four halfword clears, alternating doubled and undoubled addresses. The fourth group produces two clears.

These secondary outputs are not established as ordinary explicit return values. Their validity and calling-convention provenance remain `documented_only`.

The body then assigns zero to **global B**, beginning the longer word-and-byte phase.

### Word updates and byte-selected destinations

Word destinations commonly have the form four or sixteen times a numeric selector, plus 0x14. Other scales also occur. The evidence does not establish that these are fields of one structure.

A recurring byte-transfer pattern reads an unsigned selector byte from a computed address and writes a payload to the numeric selector value plus 0x11. For selector **q**, this selected destination lies between 0x11 and 0x110 inclusive. It is not an offset into a caller-provided buffer.

Payloads include:

- Low bytes of shifted call results.
- Low bytes of computed-address word reads.
- Zero.
- Low bytes of words logically shifted right by 22.

Calls frequently separate payload writes from later clears or replacement payloads. Selector memory is often reread afterward, so a later store can select a different destination.

Other writes use a full computed address basis directly, rather than an 8-bit selector. These destinations must not be restricted to the selector range.

Some phases write matching bytes at offsets 0x11 and one from a saved numeric basis. Another phase writes eight at offset 0x11, performs calls, and later writes five at the same saved offset. Both writes remain observable.

The body also performs repeated 32-bit reads at numeric address 0x44 and reads at derived offsets added to 0x44. These are memory observations, not uses of the immediate value 0x44.

### Three distinct observations of global B

Global B has two explicit zero assignments and **three explicit reads**. They serve different later operations.

**First observation, B₁ — before the second zero assignment.**  
A computed word store first writes a shifted, extracted call-result quantity. The body then reads and saves B₁. Subsequent indirect calls consume call-result quantities, including portions of a represented 64-bit result. A later word store at four times a returned address basis plus 0x14 receives B₁ shifted left by five.

This payload comes from the saved first observation, not from a later read and not necessarily from the initial zero assignment.

**Second observation, B₂ — after the second zero assignment.**  
Much later, after additional transfers and calls, the body assigns zero to global B again. An ordered five-call group follows. A returned basis then selects a 32-bit clear at four times that basis plus 0x14. **Only after that clear** does the body read and save B₂.

Another five-call group follows this read. B₂ subsequently supplies:

- The low-byte payload of a direct global-C-based byte write.
- Shifted call arguments, including a left shift by two and a logical right shift by six.
- The low byte of B₂ logically shifted right by 22 for a later global-C-based byte write.

Intervening calls may change global B, but these consumers use saved B₂.

**Third observation, B₃ — after further calls and a word access/store.**  
Following the second B₂-derived byte write, further calls occur. A word is then read using the third global C observation multiplied by 64. Call the resulting word **W**. W is written to numeric address 4W + 0x14.

**After that read and store**, the body freshly reads global B as B₃ and saves the numeric address basis 33,554,432B₃. More calls follow. W is subsequently written at that saved basis plus 0x14.

B₁, B₂, and B₃ are independent observations. Neither zero assignment establishes that any of them is zero, because calls intervene before the reads; preceding stores may also alias relevant storage.

### Three distinct observations of global C

The body explicitly reads **global C three times**.

**First observation, C₁ — during the long update phase.**  
After an indirect-call chain, C₁ is read and saved, then a zero byte is written directly at C₁ + 0x11. Subsequent calls and a separate byte transfer occur. Saved C₁ is also used in call arguments, including a left shift by two. A later selector read at 2C₁ + 1 supplies another selected byte-clear destination.

This is distinct from the later C observations.

**Second observation, C₂ — after global B’s second zero assignment.**  
After that assignment, the five-call group, computed word clear, B₂ read, and following five-call group described above, the body freshly reads global C. It writes the low byte of saved B₂ directly at C₂ + 0x11.

**Third observation, C₃ — after another intervening call chain.**  
Further calls consume saved B₂-derived arguments. The body then freshly reads and saves C₃ and writes the low byte of B₂ logically shifted right by 22 directly at C₃ + 0x11.

After additional calls, **saved C₃**, not a fourth global read, supplies the word-read destination 64C₃. That read produces W for the stores described above.

C₁, C₂, and C₃ need not be equal. In particular, neither earlier byte-write basis may substitute for C₃ in the scaled word read. The supplied representation does not establish global C’s storage width sufficiently to impose an exact external global layout.

### Late preparation and the final loop

Further ordered transfers and word updates follow. A returned unsigned word is logically shifted right by 18 and assigned to **global D**. Its assigned value is between zero and 16,383. A subsequent logical right shift by 19 of that saved value is necessarily zero; it is not a fresh read of global D.

Later word stores include zeros, secondary-output-derived destinations, and address-derived payloads.

Immediately before the loop, a selector byte is read at numeric address one: its represented local address basis is zero. A returned word shifted left by two supplies the initial byte payload written at the selector plus 0x11.

The loop maintains two distinct carried quantities: a call-argument word and a payload-source word. Initially they have the same shifted result. Each iteration:

- Performs five ordered indirect calls, beginning with arguments derived from the carried call-argument word and the previously observed selector.
- Freshly reads the selector byte at address one.
- Writes the low byte of the payload-source word logically shifted right by 22 at the new selector plus 0x11.
- Performs five more ordered calls.
- Obtains a new returned word shifted left by two for the next iteration’s call arguments.
- Establishes zero as the payload-source word for subsequent iterations.

Thus the first loop payload may be nonzero; every later explicit loop payload is zero. New call-argument words still depend on returned values. The selector is reread each iteration, so later zeros need not revisit earlier destinations. There is no exit test.

## Side effects

The body reads and writes memory at computed and fixed numeric addresses, updates globals, and invokes unresolved dependencies. Repeated writes and fresh global observations are part of the contract.

No atomicity, synchronization, interrupt exclusion, or transaction boundary is established. A fault or nonreturning dependency can leave any completed prefix visible.

No explicit allocation or release operation is identified. Passing an address to an unresolved dependency establishes neither ownership transfer nor preservation. Retention, release, borrowing duration, and other lifetime effects remain unknown.

Continuation requires every reached call target to be callable and returning, and every reached memory access to be supported by the environment, including explicit zero-address and other low-address accesses. No condition on the four explicit arguments alone establishes these requirements.

## Dependencies

The supplied map identifies only F-ca6f9a6f72f1. It provides no opaque function IDs for the indirect targets; none are invented here.

All indirect dependencies are unresolved, `documented_only`. Established facts are limited to displayed call order, argument use, and result consumption.

Unknown dependency properties include identity, equivalence between call sites, complete parameter lists, global preservation, memory ownership effects, failure behavior, and termination. Represented 64-bit results may be logical wide values or paired machine outputs. Secondary-register output contracts are also unknown.

Calls must not be merged or removed merely because they have similar argument shapes.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial narrowing.** If P is 0x00000100, J is 0x8000. If P is 0x00000200, J is zero. Neither result depends on the original halfword at P.

2. **Independent clearing observations.** If S₁, S₂, and S₃ are respectively one, two, and three, the six clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one seed for all six is not accepted without stability evidence.

3. **Saved first B observation.** If B₁ is three and later observations differ, its designated word-store payload remains 96 under 32-bit arithmetic.

4. **Mutation after B’s second clear.** If dependencies change global B to 0x00400009 before B₂ is read, its designated byte payloads are nine and one. The preceding zero assignment does not make them zero.

5. **Fresh third B observation.** If B₃ is two, the later saved destination basis is 0x04000000. The W store targets 0x04000014, regardless of B₁ and B₂.

6. **Independent C observations.** If C₁, C₂, and C₃ are 0x100, 0x200, and 0x300, their direct byte-write destinations are 0x111, 0x211, and 0x311. The later scaled word read uses 0xC000, derived only from saved C₃.

7. **Changing selectors.** Selector observations three and seven produce selected destinations 0x14 and 0x18. A later clear need not revisit the earlier payload destination.

8. **Repeated writes and aliasing.** Coincident destinations do not erase earlier events. The eighteen initial stores, including repeated pairs, remain ordered observations.

9. **Loop transition.** An initial payload-source word of 0x00400000 yields first-loop payload one. Later loop payloads are zero, while destinations follow fresh selector reads.

10. **No normal completion.** Successful accesses and returning dependencies do not lead to a normal return after reaching the loop.

## Uncertainties

The following remain `documented_only`:

- Application-level purpose and valid caller inputs.
- Accuracy of represented boundaries and ambient-state dependencies.
- Indirect dependency identities and contracts.
- Signed-overflow, address-conversion, alignment, byte-order, and fault semantics.
- Global storage overlap, exact layouts, volatility, and external mutation.
- Fine ordering of independent reads within individual expressions.
- Runtime significance of regions annotated as removed or unreachable.

These unknowns do not justify inventing validation, stable globals, safe memory, ownership guarantees, or successful completion.

## Evidence

This contract is derived solely from the supplied static representation. In particular, it distinguishes the three pre-clear global observations, all three global B reads, and all three global C reads by their consumers and their positions relative to calls and stores.

Annotations concerning removed regions and overlapping global symbols limit interpretation; they do not prove independent global storage or establish missing dependency behavior.

No implementation access, dependency inspection, execution, runtime trace, or tests have been performed. Acceptance examples are arithmetic and ordering consequences of the represented behavior, conditional on reaching the relevant operations.
