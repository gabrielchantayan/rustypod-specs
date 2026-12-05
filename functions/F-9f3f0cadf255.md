<!-- Trusted provenance: F-9f3f0cadf255; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9f3f0cadf255

## Purpose

F-9f3f0cadf255 performs an ordered sequence of unresolved indirect calls, calculated-address memory accesses, and global assignments, followed by an unconditional repeating tail.

Its application-level purpose is **documented_only**. Repeated zero assignments and paired halfword writes suggest initialization or control-state programming. That is inferred intent, not evidence of a particular device, protocol, or successful configuration.

The visible path has no normal return. If all preceding accesses complete and dependencies return, execution reaches an indefinite loop containing further calls, selector reads, and byte writes. An earlier fault or non-returning dependency can prevent entry into that loop.

This contract describes the supplied static representation. It does not establish that the apparent entry boundary or unresolved calling conventions constitute a valid standalone machine-level interface.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---|---|
| First argument | 32 bits | No explicit use is visible. |
| Second argument | 32 bits | No explicit use is visible. |
| Third argument | Address manipulated through 32-bit quantities; nominal destination element is signed 16-bit | Supplies a direct halfword destination and numeric operands for scaled destinations and call arguments. |
| Fourth argument | 16 bits | Supplies repeated opening halfword values. |

Lack of explicit use does not establish that incoming machine state associated with the first two arguments is irrelevant to unresolved dependencies.

Additional incoming state supplies:

- The first indirect-call target.
- A 32-bit operand shifted left by four for an early call.
- A signed 16-bit operand shifted left by five for opening stores.

Later operations consume secondary call-produced machine state beyond ordinary represented return values. The complete entry convention and secondary-output convention are **documented_only**.

### Outputs and traversal requirements

No explicit result, status code, error object, completion flag, or normal-return path is visible. Observable outputs comprise calls, memory accesses, global assignments, and continued execution.

Traversal requires executable call targets and supported calculated-address accesses. Providing a writable halfword at the third argument is insufficient: its numeric address is repeatedly scaled. The visible path also includes selector-selected low addresses and twelve consecutive halfword zero writes to address zero.

No null, bounds, alignment, or dependency-result checks are visible. Address permissions, alignment tolerance, and fault handling are **documented_only**.

## Behavior

### Widths and interpretation

Explicit pointer-dereference accesses identify bytes, 16-bit halfwords, and 32-bit words. Selector bytes are unsigned and are zero-extended before use as addresses.

Most working quantities and address conversions are represented as 32 bits. Some call results occupy represented 64-bit containers, with their lower and upper 32-bit portions consumed separately. This establishes two-word data flow, not a verified public 64-bit return convention.

The following labels describe global roles without asserting distinct storage:

| Label | Role | Width and conversion evidence |
|---|---|---|
| Global A | Opening address-scaling source | A saved observation enters a signed 32-bit working quantity; the global declaration and complete source-access semantics are absent. |
| Global C | Repeated phase-boundary zero assignments | Storage width, signedness, and assignment conversion are unknown. |
| Global N | Two zero assignments and three later observations | Storage width and signedness are unknown; individual observations enter different working expressions. |
| Global B | Source of three later base observations | Original storage width and type are unknown. Some observations explicitly enter unsigned 32-bit working quantities. |
| Global S | Destination of a late shifted result | Storage width, signedness, and assignment conversion are unknown. |

“Clearing” C or N below means an explicit assignment whose source value is zero. It does **not** specify a 32-bit store, an all-zero object representation, the number of affected bytes, or the effect on overlapping storage.

Likewise, a value converted into a 32-bit working quantity does not establish a 32-bit global read. Global read widths, extension or truncation, and assignment conversions remain **documented_only** where declarations are absent.

For the opening trace:

- \(P\) is the numeric third-argument address.
- \(D\) is the fourth argument’s 16-bit pattern.
- \(H\) is the halfword value obtained from the incoming signed-halfword operand shifted left by five.
- \(Q\) is the low 16 bits of \(P\) shifted left by seven.

Explicit byte and halfword narrowing retains the low 8 and 16 bits, respectively. Unsigned right shifts are logical. Masking to 24 bits before shifting is not interchangeable with shifting an entire address.

Address formulas describe represented target computations, not unbounded mathematical addresses. Signed left shifts, signed overflow, and pointer conversions prevent an unconditional portable arithmetic interpretation. Expressions involving undeclared globals additionally depend on their unknown types and promotions. Numeric acceptance examples below require compatible arithmetic and conversions.

### Opening calls and halfword trace

Four indirect calls precede the opening stores:

1. A call using twice \(P\) and additional incoming state shifted left by four.
2. A call with no represented explicit arguments.
3. A call using two copies of twice \(P\).
4. A call with no represented explicit arguments.

The first target depends on incoming control-flow state. Later opening targets derive from constants. Returning from these calls establishes neither memory validity nor preservation.

The following halfword writes then occur:

| Order | Destination | Value |
|---|---:|---|
| 1 | \(2P\) | \(D\) |
| 2 | \(P\) | \(H\) |
| 3 | \(128P\) | \(D\) |
| 4 | \(64P\) | \(H\) |
| 5–10 | Three pairs at \(128P\), then \(64P\) | \(D\), then \(Q\) |
| 11–18 | Four pairs at \(128P\), then \(64P\) | Zero, then \(Q\) |

These are separate write events even when values coincide or destinations alias. Final contents alone do not characterize this trace.

### Opening global observations and phase boundaries

Global A appears in three separate read expressions before the first zero store in its clearing group:

- The first observation is saved in a signed 32-bit working quantity for the final four destinations.
- The second supplies a destination scaled by 32.
- The third supplies a destination scaled by 64.

The six halfword zero writes target, in order, the third-observation destination, the second-observation destination, and two successive pairs scaled by \(2^{20}\) and \(2^{19}\) from the saved first observation.

No call intervenes within this group. The representation nevertheless does not establish that the three observations are equal. Replacing them with one snapshot removes two represented observations and can change destinations. Exact source-access widths and arithmetic involving the undeclared global remain unresolved.

Global C then receives its first zero assignment. A short call chain includes a call with four zero arguments and another using saved zero working values. C receives a second zero assignment afterward.

A longer chain follows, forwarding call results unchanged or shifted left by eight. C receives its third zero assignment after that chain. These assignments define represented phase boundaries, not proven synchronization or device-reset operations.

### Result-derived halfword groups

A middle phase constructs address-like quantities principally from upper 32-bit result portions shifted left by 16. Calls separate groups of halfword writes.

Observable destination forms include:

- Twice a derived address.
- The derived address plus its low 24 bits logically shifted right by 14.
- The derived address itself.
- 256 times the derived address, optionally plus a call-produced displacement.

Repeated writes to twice an address can bracket another store. They cannot be collapsed solely because their values agree.

Values include zero, narrowed address shifts by two, eight, or ten, and a field transformation using a 30-bit mask, logical right shift by 20, left shift by 15, and halfword narrowing. Only one field bit survives the last transformation; its halfword result is zero or 32,768.

Another destination uses the low 24 address bits shifted right by eight. This is distinct from the displacement shifted right by 14. Later pairs write zero at destinations formed from an address’s upper halfword scaled by \(2^{23}\) and \(2^{22}\), with the pair repeated.

C receives its fourth zero assignment after this phase.

### Explicit zero destinations and secondary outputs

Subsequent call groups operate on working quantities explicitly set to zero. Their associated direct-store group contains twelve consecutive halfword zero writes to address zero, with no intervening call.

This is not a null-input branch. The destinations follow from explicit zero working state on the visible path.

C receives its fifth zero assignment afterward.

A later call-produced destination receives halfword zero first at twice its numeric address and then at the address itself. Four further call groups expose destinations through secondary machine state. The first three groups each perform two zero-writing pairs; the fourth performs one pair. Each pair targets twice the exposed address, then the exposed address itself.

N then receives its first zero assignment. Its source expression is derived from already-zero unsigned 32-bit working state. This establishes the assigned numeric source, not N’s storage width or representation.

### Selector-mediated bytes and word fields

A long phase interleaves calls with byte and word accesses.

A recurring operation reads an unsigned selector byte and writes one byte at the zero-extended selector plus 17. Such destinations range from 17 through 272 inclusive. The selector is not a full-width pointer.

Some selector observations are retained for later arguments. Others are reread after calls. A saved selector and a later observation at the same source address are not interchangeable.

Many byte writes transfer the low byte of a word observation. Later, call-separated writes clear a newly selected destination or transfer a high fragment. These operations need not target the same byte if the selector changes.

Many explicit word stores use displacement 20, but their bases have different scaling factors. The shared displacement does not establish a common record layout. Other accesses include byte displacements 1, 17, and 28 and word displacements 4 and 68. Some sequences supply their first two words while an address twelve bytes into the sequence is passed to dependencies. No ownership or complete object layout follows from that use.

### Retained globals and fixed-address chronology

**First B observation.** During the selector phase, B is converted into an unsigned 32-bit working base. A byte zero is written directly at that saved base plus 17; this is not selector indirection. The saved base also supplies later call arguments. After intervening calls, a fresh selector at twice the saved base plus one determines another byte-clear destination.

**First N observation.** After a word store of a masked-and-shifted result at a scaled call-produced destination plus 20, N is read into a signed 32-bit working quantity. That converted snapshot survives calls and later supplies a word value shifted left by five. The earlier zero assignment does not establish that the observation is still zero.

**First two address-68 observations.** Later, a retained calculated base supplies a word shifted left by ten. Its byte at displacement 17 is set to 8. A named fixed-address source at absolute address 68 is then observed for a call argument. After a call chain, the byte field is set to 5, and the address-68 source is observed again for another argument.

These are distinct observations. The fixed-address source’s declaration is absent, so its original access width and signedness are **documented_only**; argument use alone does not establish them. Neither 8 nor 5 is established as the byte field’s persistent final value.

**Second N zero assignment and observation.** Further operations include two-word reads and a call-separated high-fragment byte write. N then receives its second explicit zero assignment.

Five indirect calls follow. An explicit word zero is written at four times a call-produced value plus 20. Only then is N read into unsigned 32-bit working state.

This second converted snapshot supplies a low-byte write, call operands shifted left by two and logically right by six, and a later byte value obtained by logical right shift by 22. It is neither an immediate readback of the zero assignment nor reuse of the first snapshot.

**Second and third B observations.** After the second N observation and another call chain, B is observed afresh for a direct byte destination at its current value plus 17. The value written is the low byte of the second N snapshot. This destination expression depends on B’s unknown type and conversions.

After more calls, B is again converted into an unsigned 32-bit saved base. A byte at this base plus 17 receives the low byte of the second N snapshot logically shifted right by 22.

The third B snapshot remains live across another chain. A subsequent explicit 32-bit read uses 64 times that saved value as its address. There is no additional B observation for this read.

**Third N observation.** Let \(R\) denote the signed 32-bit word obtained from that B-derived address. The routine first writes \(R\) as a word at \(4R+20\). It then observes N afresh in an expression scaled by \(2^{25}\), with the resulting base entering signed 32-bit working state and surviving calls. A later word store writes retained \(R\) at that saved base plus 20.

Unlike the first two N observations, this observation determines a destination. Its expression’s promotions, overflow behavior, and conversion depend on N’s unknown declaration. The read follows the \(R\)-derived word store, so aliasing can matter even without callee effects.

**Third address-68 observation.** Later, another fresh observation of the named absolute-address-68 source supplies an explicit 32-bit store at eight times a call-produced value plus 20. The destination store’s width is established; the source object’s width and conversion are not.

A following chain precedes an explicit 32-bit read at a calculated masked field plus 68. This is not necessarily absolute address 68; the addresses coincide when the field is zero.

### Late result assignment and repeating tail

An unsigned 32-bit call result is logically shifted right by 18. The resulting **working value** lies between 0 and 16,383 inclusive. That value is assigned to S.

S’s stored value, access width, and representation depend on its unknown type and assignment conversion. The working-value range is not an unconditional range guarantee for the stored global.

A separate later result undergoes the same unsigned shift without another visible S assignment. Shifting either reduced working value right by 19 yields zero, independently of S’s conversion.

Additional word operations store retained selectors and zero-derived values. With a working position explicitly zero, the routine reads a selector at address one and writes the low byte of a call result shifted left by two at selector plus 17.

The indefinite tail contains two call chains per iteration. The first consumes the current derived word and the saved selector shifted left by 18. A fresh selector is then read from address one and used for a byte-fragment destination. The second chain supplies the next derived word.

The first loop-fragment value is the low byte of the initial working word logically shifted right by 22. The fragment source is then explicitly zeroed, making subsequent fragment writes zero. Newly produced results continue to affect later call arguments. The loop is not an empty spin.

## Side effects

The routine exposes separate byte, halfword, word, and global-expression effects. It is not an atomic state transition.

Global assignments must not be treated as word stores merely because their source expressions are 32-bit. Unknown global widths and overlap can affect neighboring storage and later observations.

The supplied annotations report overlapping global symbols. Complete alias relationships among globals, fixed-address sources, and calculated accesses are **documented_only**.

No rollback or recovery path is visible. A fault or non-returning dependency can leave all preceding effects in place.

No direct allocation or release is identified. Passing addresses establishes neither borrowing nor ownership transfer. Dependencies may retain or modify memory; their allocation and release behavior is unknown. Normal return cannot be relied upon for reclamation.

No locking, interrupt exclusion, compound atomicity, reentrancy guarantee, or explicit error-reporting interface is established.

## Dependencies

F-9f3f0cadf255 invokes unresolved indirect dependencies. No distinct mapped opaque function IDs or dependency bodies are supplied. Their identities and individual contracts remain **documented_only**; no invented dependency IDs are assigned.

Call-site evidence includes zero to four represented explicit arguments, 32-bit results, represented two-word results, and secondary machine-state outputs.

Repeated target-construction patterns do not establish dependency identity or a shared contract. No dependency is established to preserve globals, pointed-to memory, ownership, or control flow. Surrounding observations and writes cannot be reordered on such assumptions.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume required calls return, accesses complete, and the stated arithmetic and conversions are supported.

1. **Opening narrowing.** With incoming signed-halfword state 3 and \(P=512\), \(H=96\) and \(Q=0\). The first write at \(64P\) stores 96; the following seven writes there store zero.

2. **Trace versus final contents.** With distinct destinations and nonzero \(D\), \(128P\) receives four writes of \(D\), followed by four zero writes. Keeping only the final write does not preserve the trace.

3. **Separate A observations.** If the three observations produce compatible numeric operands 1, 2, and 3, the first two clearing destinations are 192 and 64. The remaining four alternate between \(2^{20}\) and \(2^{19}\), using the first saved observation.

4. **Converted N snapshots.** If N’s type and conversions support a first signed 32-bit snapshot of 3, its later shifted word value is 96 despite intervening changes to N. If the second observation converts to unsigned 32-bit value \(2^{22}+7\), it supplies low byte 7 and high-fragment byte 1. These values are conditional; N is not established to be capable of storing that large value.

5. **N-derived destination.** If the third N expression supports multiplication of numeric value 2 by \(2^{25}\) and conversion without alteration, the retained \(R\) is later written at \(2^{26}+20\). Unknown N typing prevents making this unconditional.

6. **Independent B observations.** If B’s types and conversions support observations 100, 200, and 300, the three direct byte destinations are 117, 217, and 317. The later scaled word source is 19,200, using the saved third observation.

7. **Repeated fixed-address observations.** If the three address-68 observations supply compatible values 10, 20, and 30, the first two feed separate calls and the third supplies the later word store after conversion. Earlier values cannot replace later observations.

8. **Selector boundary.** Selector byte 255 selects address 272, not a negative address or a full-width pointer destination.

9. **Zero-address traversal.** If address zero cannot accept halfword writes, traversal through the twelve-write group is not established. No visible branch skips it.

10. **S conversion boundary.** An all-ones unsigned result produces working value 16,383 after shifting right by 18. S receives that value through its unknown assignment conversion; its stored value cannot be specified as 16,383 without a compatible destination type.

11. **Loop transition.** An initial fragment source with bit 22 set can produce a nonzero first fragment. Subsequent fragments are zero while selector rereads and calls continue.

12. **No completion result.** If all visible operations complete, execution remains in the unconditional tail rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid entry convention, and secondary-output interfaces.
- Dependency identities, effects, ownership, and termination.
- Global storage widths, signedness, conversions, and complete overlap.
- In particular, C and N zero-assignment access widths and S’s stored-value range.
- Source-object width and conversion for the named address-68 observations.
- Exact arithmetic involving undeclared globals.
- Endianness, alignment, permissions, device semantics, and concurrency.
- Signed-shift, overflow, and pointer-conversion behavior.
- Whether suspicious low-address operations accurately represent execution.
- Behavior outside the supplied visible representation.

## Evidence

Static evidence establishes the opening halfword trace; three A read expressions; five C zero assignments; two N zero assignments and three later N observations; three B observations with retention of the third; three named address-68 observations; the separate calculated-displacement-68 word read; twelve consecutive zero-address halfword stores; and the unconditional terminal loop.

Explicit dereferences establish byte, halfword, and word widths where specified. Missing global declarations do not establish equivalent global access widths. The 0–16,383 range belongs to the shifted unsigned working result before assignment to S.

Supplied annotations report omitted blocks and overlapping global symbols. These annotations are limitations of the supplied representation, not independent proof of additional behavior.

Only the embedded static representation was examined. No dependency bodies, implementation access, or runtime traces were available. **No runtime tests have been performed.**
