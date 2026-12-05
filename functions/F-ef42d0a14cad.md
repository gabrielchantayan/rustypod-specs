<!-- Trusted provenance: F-ef42d0a14cad; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ef42d0a14cad

## Purpose

F-ef42d0a14cad performs an ordered sequence of indirect calls and mixed-width memory accesses, then enters an unconditional call-and-write cycle. No normal return is represented.

The supplied static representation does not establish a business-level purpose. Initialization, reset, and device programming are possible interpretations, not contractual outcomes. In particular, writing zero to a global does not establish that a subsystem has reset.

This contract distinguishes directly represented behavior from arithmetic interpretations and unresolved environmental requirements. It does not certify the representation’s fidelity to executable instructions.

## Interface

### Explicit inputs

| Position | Represented type or width | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use is represented. |
| Second | Opaque 32-bit value | No explicit use is represented. |
| Third | Pointer to a signed 16-bit quantity | Supplies a numeric address for direct and scaled-address writes and call arguments. |
| Fourth | Opaque 16-bit value | Supplies repeated initial halfword-store payloads. |

Here, **P** means the numeric address supplied in the third position, and **V** means the fourth input’s 16-bit bit pattern. These are specification labels.

The first two positions’ lack of explicit use does not establish their machine-level irrelevance. The entry convention and indirect-call signatures remain unresolved.

### Additional entry requirements

The representation consumes additional incoming machine state:

- A value contributing to the first indirect-call target.
- A 32-bit value shifted left by four for that call.
- A signed 16-bit value shifted left by five for early stores.

The four explicit inputs therefore do not determine execution by themselves.

### Output, preconditions, and ownership

No return value or normal completion path is represented. If all reached calls return and all accesses succeed, execution eventually remains in the terminal cycle.

Conditional execution requires executable indirect targets, a compatible entry convention, and permission for every reached access at its actual address and width. Address scaling means that writable storage at P alone is insufficient.

No buffer capacity, allocation descriptor, or ownership token is supplied. No direct allocation or release is identifiable. Dependency allocation, release, retention, and ownership transfer are **documented_only**. Dependencies are not assumed to preserve globals or referenced memory.

## Behavior

### Widths, arithmetic, and ordering

The representation uses 8-bit bytes, 16-bit halfwords, 32-bit words and address-bearing quantities, and some results containing two 32-bit components represented together as 64 bits.

Byte and halfword stores retain the low eight and low 16 payload bits, respectively. Explicit unsigned-byte loads produce values from zero through 255 before widening.

Address multiplication is numeric scaling, not ordinary pointer displacement. For example, 64P denotes 64 times the numeric address, not P plus 64 bytes.

Unsigned operations support fixed-width reasoning. Signed shifts, signed multiplications, and conversions involving addresses do not independently establish executable overflow behavior. Overflow-dependent destinations and results remain conditional on actual machine semantics. No bounds check, saturation, or overflow-reporting path is represented.

The following order is local represented order. It establishes neither barriers nor cross-thread visibility. Within compound stores requiring independent payload and selector reads, both precede the store; their relative evaluation order is not reliably established.

### Entry calls and initial stores

Four indirect calls precede the initial stores:

- The first receives 2P and the additional incoming 32-bit value shifted left by four.
- The second has no explicit arguments.
- The third receives 2P in both explicit argument positions.
- The fourth has no explicit arguments.

If they return, 18 halfword stores follow:

| Ordered portion | Destinations and payloads |
|---|---|
| First two stores | V at 2P; then the low halfword of the signed entry value shifted left by five at P |
| Next pair | V at 128P; then that shifted entry halfword at 64P |
| Next three pairs | V at 128P; then the low halfword of P shifted left by seven at 64P |
| Final four pairs | Zero at 128P; then the same truncated P-derived payload at 64P |

No initial read of the halfword at P is represented. Repeated stores are distinct events, including when destinations alias or payloads match.

### Three global reads and six clearing stores

The address-related global is read **three separate times before the first clearing store**. Call their captured values A, B, and C in read order. The represented global value is consumed as a 32-bit integer.

The six subsequent halfword-zero stores have this destination order:

| Store | Destination |
|---|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

There are no represented calls between these three reads or within these six stores. Nevertheless, the accesses are three reads, not one snapshot. Their equality is not a contractual invariant; read-sensitive storage or external mutation may distinguish them.

### Five reset-related global clears

Exactly five direct zero assignments to the reset-related global appear, in this order:

| Clear | Placement |
|---|---|
| 1 | Immediately after the six global-derived halfword clears |
| 2 | After the following four-call group |
| 3 | After the next eight-call group, before dependency-derived halfword programming |
| 4 | After dependency-derived halfword programming and its final scaled-address clears |
| 5 | After the explicit-zero halfword sequence, before the next paired-result and pointer-result calls |

The first intervening four-call group contains a four-zero argument call, a no-explicit-argument call, a two-zero argument call, and another no-explicit-argument call. The following eight-call group mixes zero arguments with values obtained from earlier calls, including a returned value shifted left by eight.

The reset-related global’s storage width is not independently established. These five assignments are distinct write events, not evidence that the global remains zero between them. Calls and potentially overlapping accesses may alter its storage.

### Dependency-derived halfword programming

Successive indirect-call chains produce address-bearing values. Several chains use both halves of paired results: the lower word is forwarded, while the upper word contributes shifted arguments and destinations. A single-word-only return model would lose represented behavior.

Recurring destination constructions include:

- A returned word shifted left by 16, and twice that derived address.
- That address plus its low 24 bits shifted right by 14.
- An address multiplied by 256, sometimes with another dependency result added.
- A reduced address formed from low masked bits shifted right by eight.
- Larger scaled destinations formed from an upper portion of an address.

Payloads include zero, truncated shifted addresses, carried halfwords, a truncated dependency result, and a bit-derived halfword whose only possible nonzero bit is bit 15.

Under 32-bit fixed-width shift interpretation, a value shifted left by 16 has a zero low halfword. Further left shifts preserve that zero low halfword. Thus several apparently address-dependent payloads are zero without making their destinations constant.

Late in this phase, reduced-address stores precede unreduced-address stores. A truncated dependency result is written repeatedly at twice an unreduced address, interleaved with zero stores at that address. Four additional scaled-address zero stores precede reset-related clear 4.

No readback, validation, or rollback is represented.

### Explicit-zero and further halfword writes

The next phase propagates locally assigned zeros through shifts and masks. Its **12 direct halfword stores all write zero to numeric address zero** under the represented arithmetic. Calls occur while these zero values are carried, but no local reassignment makes them nonzero.

These are attempted stores, not null-pointer guards. Reaching this phase requires address zero to support those accesses if execution is to continue.

Reset-related clear 5 follows the 12 stores. Further calls yield a pointer-like result and additional address-bearing machine results. Zero halfword stores then target those values and twice those values, with repeated pairs. Some addresses come from results outside the ordinary nominal return value; their ABI interpretation remains unresolved.

### Scratch-like global: complete direct access sequence

The scratch-like global has five direct accesses, ordered as follows:

| Access | Established behavior |
|---|---|
| 1: assignment | After the later dependency-result halfword clears, it receives an expression locally determined to be zero. |
| 2: captured read | During word-field processing, its current value is captured before intervening dependency calls. A later word store uses that captured value shifted left by five. |
| 3: explicit clear | Much later, after another record-like byte-update sequence and calls, it is assigned zero again. |
| 4: captured read | After further calls and a word-zero store, its then-current value is captured for later byte payloads and call arguments. |
| 5: independent read | After additional calls and a computed-address word access, it is read again to form a word-store destination. |

For access 4, subsequent payloads include the captured value’s low byte and the low byte of its logical right shift by 22. The snapshot is also used in shifted call arguments.

For access 5, the newly read value is multiplied by 33,554,432; adding 20 produces a later word-store destination. The destination is captured before another call group. The eventual payload is a previously obtained word.

Neither read is established to equal zero merely because of an earlier assignment. Access 5 is not established to equal access 4. Likewise, the shifted word-store payload from access 2 uses its earlier snapshot, not a fresh read after the intervening calls.

These values are consumed in 32-bit arithmetic; the global’s exact declared storage width and overlap remain unresolved.

### Explicit byte selectors versus a direct global base

Many byte stores load an unsigned selector byte, then use its numeric value as an absolute destination base plus 17. **Only these explicitly byte-loaded destinations are bounded to addresses 17 through 272 inclusive.**

Selector sources include address one, scaled dependency-derived positions plus one, twice or four times a carried value plus one, and positions multiplied by 1,024 or larger factors plus one.

Payloads include zero, truncated shifted results, and low bytes of words read at computed positions plus four. Calls often intervene before selector rereads. A later clear may therefore target a different address from an earlier payload write.

A separate, incompletely typed global supplies a destination base directly. It is read at three distinct points:

1. For an earlier byte clear at the read base plus 17.
2. After scratch access 4 has been captured and further calls have occurred, for a byte write carrying that snapshot’s low byte.
3. After additional calls, for a byte write carrying that same snapshot shifted right by 22 and truncated.

These are **not established as unsigned eight-bit loads**. Their load width, interpretation before conversion, and resulting destination range are **documented_only**. The three base values need not match.

After the third read and another call group, the captured third base is multiplied by 64 to locate a 32-bit read. That returned word supplies both a word-store payload and another destination calculation. This computed-address read is separate from the fixed-address reads described below.

### Word fields, layouts, and fixed-address reads

Word accesses frequently use offset 20 from a computed base. Bases include dependency results multiplied by four, 16, and larger powers of two. Payloads include zeros, widened byte selectors, scaled values, previous word reads, and shifted or masked results.

Recurring layouts do not establish one coherent object type. Locally represented arrangements include:

- Words at offsets zero and four from a computed base.
- An address 12 bytes beyond that base passed to dependencies.
- Equal byte payloads stored at offsets 17 and one, with offset 17 first.
- A direct byte field at offset 17 written with eight, then five after calls.
- A byte at offset 28 from a scaled base receiving a truncated address-derived value.

A word at **fixed numeric address 68** is read three distinct times:

| Read | Use |
|---|---|
| First | Supplies an argument to the call chain following the direct byte-field write of eight |
| Second | Supplies an argument to a separate chain following the write of five |
| Third | Much later, supplies a word-store payload at a dependency-derived destination of the form eight times a result plus 20 |

Calls intervene. None of these reads can be replaced by a shared stable snapshot.

After the third fixed-address read and another call group, a **different computed-address word read** occurs at offset 68 from a reduced value. That reduced value is formed by masking a prior unsigned result to its low 30 bits and shifting right by 20. Its range is zero through 1,023, so the computed read address ranges from 68 through 1,091 before environmental access constraints. It can coincide with address 68, but it remains a separate read event.

A status-like global receives an unsigned dependency result logically shifted right by 18. The assigned numeric value is therefore zero through 16,383. A subsequent right shift by 19 of the retained reduced value produces zero; this does not require rereading the global.

### Terminal cycle

After preparatory word stores, an unsigned selector is read from address one. A byte containing the low eight bits of four times a dependency result is stored at selector plus 17.

Each unconditional iteration then contains:

- A five-call chain, whose first call receives the current shifted result and the previously captured selector shifted left by 18.
- A fresh selector-byte read from address one, followed by a byte store at that selector plus 17.
- A second five-call chain. Its final result, shifted left by two, supplies a value for the next iteration.

The first iteration’s byte payload is bits 22–29 of the carried pre-cycle 32-bit value. At the end of that iteration, the carried payload value is set to zero. Subsequent iterations therefore write zero at this point while continuing calls and selector rereads.

No exit test or normal return is represented.

## Side effects

Direct effects comprise ordered byte, halfword, and word accesses; the five reset-related clears; scratch assignments and independent snapshots; a status-like assignment; and unbounded terminal calls and byte stores.

Duplicate writes and accesses to numeric address zero remain observable events. Aliasing may make earlier stores affect later reads, including selectors or global storage.

No direct logging, file access, allocation, release, or synchronization operation is identifiable. Dependency effects are unrestricted by the supplied evidence. No restoration follows a failed call or access.

Thread safety, reentrancy, atomicity, memory-mapped-device semantics, and isolation are not established.

## Dependencies

Only F-ef42d0a14cad has an authoritative opaque function ID in the supplied mapping. All called targets are unresolved indirect dependencies; their identities are **documented_only**. No additional function IDs are invented.

Similar target-construction patterns do not prove identical callees. Every represented call remains a distinct ordering point.

Unknown dependency contracts include argument interpretation, return widths, additional result registers, global mutation, memory mutation, ownership, failures, and whether execution returns. Calls cannot safely be removed because their nominal results appear unused.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Initial writes

If P is 256, V is 0x1234, and the signed additional entry value is three, the initial stores include 0x1234 at 512 and 0x0060 at 256. Address 32,768 receives repeated 0x1234 stores followed by zero stores. Address 16,384 first receives 0x0060, then repeated 0x8000 stores.

Acceptance preserves the 18 events, not merely final contents.

### Distinct global snapshots

If the three address-related global reads yield one, two, and three, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Reading the global once would not satisfy this case.

### Selector and direct-base distinction

If an explicit selector byte is 255, its destination is 272. If the separately typed direct-base global yields 512 under the actual load semantics, its destination is 529, not a byte-truncated address. This second case is conditional on the unresolved global type permitting that value.

### Scratch snapshots

If scratch access 2 yields three, its later shifted word-store payload is 96 despite subsequent global mutation.

If access 4 yields 0x004000AB, its two later byte payloads are 0xAB and 0x01. If access 5 independently yields two, its later destination is 67,108,884. The earlier captured value does not determine that destination.

### Independent fixed-address reads

If the three word reads at address 68 yield different values, each call argument or store must use its respective read. A later computed read at reduced-base plus 68 must still occur, even when the reduced base is zero.

### Zero-address writes and continuing execution

If address zero permits halfword writes, reaching the explicit-zero phase produces 12 zero stores there, followed by reset-related clear 5.

If terminal calls return and the selector remains four, terminal stores target address 21. Zero payloads after the first iteration do not terminate execution.

## Uncertainties

The following remain **documented_only**:

- Intended purpose, caller, and exact entry ABI.
- Indirect dependency identities and contracts.
- Signed-overflow and signed-shift fidelity.
- Global storage widths, overlap, and direct-base interpretation.
- Memory map, endianness, alignment, and fault behavior.
- Ordinary-memory versus device-access semantics.
- Independent operand-read evaluation order.
- Completeness and correctness of represented function boundaries.

Initialization-like intent is an inference. Idempotence is not established.

## Evidence

Established static evidence includes access widths, repeated reads and writes, call interposition, paired-result consumption, locally propagated zeros, the five reset-related clears, distinct scratch snapshots, three fixed-address word reads, and the unconditional terminal cycle.

Embedded names and comments are not authoritative semantic explanations. Notices concerning removed unreachable regions and overlapping storage limit confidence in representation and layout; they do not establish additional reachable behavior.

No runtime tests, execution traces, dependency resolution, or memory-map verification have been performed. Acceptance examples express conditional consequences of the supplied static representation, not observed execution.
