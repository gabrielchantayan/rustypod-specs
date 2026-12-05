<!-- Trusted provenance: F-bd27a252bbde; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bd27a252bbde

## Purpose

F-bd27a252bbde performs an ordered sequence of indirect calls and memory accesses, then enters an unconditional loop. The supplied representation contains no ordinary return path.

Established behavior includes repeated halfword stores, clearing at global-derived addresses, dependency-derived address construction, byte-selector-directed publications, and word-sized state updates. Initialization, reset, or device-service intent is plausible but not established; it is not an acceptance requirement.

This contract distinguishes:

- **Established static evidence:** accesses, calculations, calls, and control flow explicitly represented.
- **Conditional arithmetic conclusions:** consequences that require a stated 32-bit machine-arithmetic interpretation.
- **documented_only unknowns:** behavior not established by the supplied representation.

Unknown dependencies may modify memory or globals, retain or release referenced storage, fail to return, or perform nonlocal recovery. An explicit store establishes an access at that point, not persistence of its stored value.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the displayed body. |
| Second | 32 bits | No explicit use in the displayed body. |
| Third | 32-bit address representation | Halfword destination and numeric operand for scaled addresses and values. |
| Fourth | 16 bits | Repeated opening halfword-store value. |

The third input is not established as a conventional buffer pointer. Its numeric address is multiplied to construct other byte addresses. The halfword at the input address is overwritten without a preceding explicit read of that halfword.

The first two inputs’ lack of explicit use does not establish that their incoming machine-register contents are unobservable to dependencies. The complete calling convention is unavailable.

### Additional entry state

The body also consumes:

- An incoming 32-bit machine value, shifted left by four for the first call.
- An incoming signed 16-bit machine value, shifted left by five and narrowed for two opening stores.
- An incoming link-like machine value used to construct the first call target.

Dependency outputs are consumed as ordinary 32-bit results, represented low and high 32-bit portions of wider results, and secondary register outputs. The apparent four-input interface is therefore incomplete as a description of machine-state inputs.

### Outputs, preconditions, and errors

There is no explicit result value, success indicator, or represented ordinary completion.

Every reached call requires an executable target. Every reached memory access requires the corresponding address to support that access. Explicit accesses include numeric addresses zero, one, and `0x44`, as well as input-derived, global-derived, and dependency-derived addresses.

No null, alignment, bounds, permission, or dependency-result checks are represented. No error status, exception handler, or recovery protocol is established.

If all preceding operations complete through ordinary control flow, execution reaches the unconditional loop. A fault, non-returning dependency, or nonlocal transfer may prevent that outcome; its handling is documented_only.

## Behavior

### Widths, address units, and observability

Addresses and most calculations are represented with 32-bit quantities. All offsets in this contract are byte offsets. Halfword stores retain 16 bits; byte stores retain eight bits. Explicit unsigned right shifts are logical.

An access width does not establish byte order, atomicity, or support for unaligned access. Those properties remain unknown.

Some expressions involve signed left shifts or signed multiplication. Negative signed shifts and overflowing signed arithmetic are not assigned defined high-level-language semantics here. Statements relying on wraparound are explicitly conditional on 32-bit modular arithmetic.

Repeated accesses remain separate operations even when they use the same address and value. Derived destinations, global storage, selector sources, and dependency-accessed memory are not established as disjoint. Final memory contents alone cannot substitute for the represented access sequence.

### Opening calls and halfword stores

Four indirect calls precede the first explicit store:

1. A call receiving twice the third input’s numeric address and the additional incoming 32-bit value shifted left by four.
2. A call with no explicit arguments.
3. A call receiving twice the third input’s numeric address in both explicit argument positions.
4. A call with no explicit arguments.

The first target is formed from the incoming link-like value plus `0xFD8`.

The opening store sequence contains 18 halfword writes. Its first four writes are:

| Order | Destination | Stored value |
|---:|---|---|
| 1 | Twice the input address | Fourth input |
| 2 | Input address | Incoming signed halfword shifted left by five, narrowed to 16 bits |
| 3 | 128 times the input address | Fourth input |
| 4 | 64 times the input address | Same narrowed incoming-halfword value |

Seven pairs follow. Each pair writes first at 128 times the input address and then at 64 times that address:

- The first three pairs store the fourth input, followed by the low 16 bits of the input address shifted left by seven.
- The final four pairs store zero, followed by that same narrowed shifted-address value.

The fourth input is written five times: positions 1, 3, 5, 7, and 9. Aliasing does not remove or reorder any write.

### Global sampling and six clears

The next phase reads the same represented 32-bit global quantity three times before its next six stores.

The first sample supplies four later destinations. The second sample supplies the second destination. The third sample supplies the first destination.

Six halfword zero stores follow:

| Store order | Destination |
|---:|---|
| 1 | Third sample multiplied by 64 |
| 2 | Second sample multiplied by 32 |
| 3 | First sample multiplied by 1,048,576 |
| 4 | First sample multiplied by 524,288 |
| 5 | First sample multiplied by 1,048,576 |
| 6 | First sample multiplied by 524,288 |

The three reads are not a guaranteed shared snapshot. Read-sensitive storage or external changes could distinguish their results even without an intervening explicit call.

A separate symbolic global is then assigned zero. Its exact access width and overlap with other storage are not established.

### Intervening dependency interactions

Further zero assignments to that symbolic global alternate with indirect-call sequences. Arguments include zero, captured dependency outputs, shifted outputs, and combinations of these quantities.

Some results are represented as 64-bit quantities whose low and high 32-bit portions are subsequently consumed separately. High portions also contribute to address construction. This establishes use of both portions, not a conventional scalar-return ABI.

Calls separating writes from later reads or replacement writes remain observable interactions. A later clear does not make an earlier publication or intervening call dispensable.

### Six dependency-derived halfword-update groups

Six principal base addresses are formed by shifting dependency-produced quantities left by 16. Calls separate the groups and, in several groups, precede displaced writes.

A recurring destination is the base plus the base’s low 24 bits shifted right by 14. The offset is measured in bytes and ranges from zero through 1,023.

| Group | Ordered halfword writes |
|---:|---|
| 1 | Zero at twice the base; zero at the masked-offset destination; narrowed base shifted left by two at twice the base; narrowed base shifted left by eight at the base. |
| 2 | Zero at twice the base; carried halfword at the masked-offset destination; zero again at twice the base; narrowed base shifted left by eight at the base. |
| 3 | Narrowed captured base value at twice the base; carried halfword at the masked-offset destination; after displacement-producing calls, an extracted halfword at 256 times the base plus the displacement; narrowed base shifted left by eight at 256 times the base. |
| 4 | Zero at twice the base; carried halfword at the masked-offset destination; after displacement-producing calls, zero at 256 times the base plus the displacement; narrowed base shifted left by ten at 256 times the base. |
| 5–6 | Same destination pattern as group 4, using a left-by-eight value for the final write. |

The third group’s extracted halfword is obtained by retaining the low 30 bits of a captured quantity, shifting right by 20, shifting left by 15, and narrowing to 16 bits. Only captured bit 20 survives, becoming stored bit 15. The stored result is therefore either zero or `0x8000`.

Under **32-bit modular arithmetic**, each shift-derived base has zero low 16 bits. Its left-by-two, left-by-eight, and left-by-ten derivatives consequently narrow to zero as halfwords. Multiplication of that base by 256 does not necessarily produce address zero: base `0x00010000` produces `0x01000000`.

After group 6, an address formed from the final base’s low 24 bits shifted right by eight receives a halfword write at twice that extracted address and another at the extracted address itself. The first carries the low halfword of the final displacement result; the second carries the final narrowed shifted-base value.

Two further pairs write the displacement halfword at twice the final base and zero at the final base. Four zero writes then alternate between destinations obtained by multiplying the final base’s upper 16 bits by `0x800000` and `0x400000`.

### Literal-zero and secondary-output clearing

A subsequent phase explicitly initializes address-construction quantities to zero and makes calls with zero-derived arguments. Its calculations produce 12 consecutive halfword zero stores to numeric address zero, with no intervening calls among those stores.

These are accesses, not no-ops. A fault on an earlier access can prevent later accesses.

Later calls produce an ordinary returned address that receives two halfword zero stores: first at twice the address, then at the address.

Four more groups consume secondary register outputs as addresses. The first three groups each perform four halfword zero writes alternating between twice the supplied address and the address. The fourth performs two writes in that order.

### Selector-directed bytes and word-sized state

A long later phase interleaves calls with byte and word accesses.

A recurring publication reads an unsigned selector byte, adds `0x11` to its numeric value, and writes a byte at that destination. Such destinations range from `0x11` through `0x110`, inclusive.

That bound applies only to byte-selector-derived destinations. Direct destinations formed from a computed or global-derived base plus `0x11`, one, or `0x1C` are not covered.

Published bytes include:

- Low bytes of shifted dependency outputs.
- Low bytes of loaded words.
- Zero.
- Narrowed fields obtained through masks or logical right shifts.

Selector sources include scaled quantities plus one. Some publications reread a selector source after calls; others derive a different source from an earlier selector or dependency result. A subsequent clear is not generally guaranteed to select the preceding publication’s destination.

Record-like accesses load a word at a preceding base plus four, publish its low byte through a selector associated with another scaled address, and pass a base-plus-eight address to dependencies. These patterns do not establish a conventional structure or uniform traversal.

Other regions provide word reads at offsets zero and four. Their offset-12 address is passed onward without a represented read of its contents at that point. The word at offset zero can supply a selector-source address.

Numerous word stores target derived quantities plus `0x14`. Address scales include four, eight, 16, 512, and 4,096, among others. Stored values include zero, scaled quantities, captured results, and loaded words.

Direct paired byte writes occur at a shared base plus `0x11`, then that base plus one. Separately, one captured base plus `0x11` receives eight and later five, with calls between those writes.

### Independent reads involving `0x44`

Three direct word reads from numeric address `0x44` occur at distinct points:

1. After a captured region’s first word is read and shifted, and its base plus `0x11` receives eight, the first direct read supplies a call argument.
2. After further calls and a write of five at that same captured base plus `0x11`, the second direct read supplies another call argument.
3. After substantial intervening calls and accesses, the third direct read supplies a word store at eight times a dependency result plus `0x14`.

Following that third read and additional calls, another word store uses a separate read at a derived offset plus `0x44`. The offset is the low 30 bits of the previously captured dependency result shifted right by 20, ranging from zero through 1,023.

A zero offset makes the derived read address equal numeric `0x44`; it does not merge the access with an earlier read. No equality among the read values is guaranteed.

### Global rereads and terminal loop

Another symbolic global is assigned zero and later explicitly reread after calls. The reread value is consumed; substituting constant zero would require an unsupported preservation assumption.

A further global-like quantity is repeatedly read as an address component. Those reads likewise do not establish a stable shared value.

Near the end, a dependency-produced unsigned word is shifted right by 18 and assigned to another symbolic global. The assigned numeric value ranges from zero through 16,383. The destination’s exact store width is undocumented.

Additional publications and word writes precede the loop. Immediately before loop entry, a selector byte is read from numeric address one, and the low byte of a dependency result shifted left by two is published at the selector plus `0x11`.

Each loop iteration contains ten represented calls:

- Five calls precede its byte publication.
- Five calls follow that publication.

The first call receives the current shifted dependency quantity and the previously captured selector shifted left by 18. After the first five calls, the selector at address one is reread.

The first iteration publishes bits 22–29 of the 32-bit shifted quantity captured immediately before loop entry. At iteration end, the publication quantity is explicitly replaced with zero. Subsequent iterations therefore issue zero-valued byte stores, while continuing selector rereads and dependency calls.

The final call result shifted left by two supplies the next iteration’s first argument. The selector-source address remains one; no increment, timeout, condition, ordinary return, or explicit error exit is represented.

## Side effects

Observable effects comprise ordered byte, halfword, and word accesses; symbolic-global accesses; indirect calls; and continued loop execution if reached.

The displayed body supplies **no explicit rollback mechanism**. This does not establish that earlier stored values persist. A dependency may overwrite earlier destinations, restore previous values, release or invalidate referenced storage, or perform nonlocal recovery before failing to return.

If a dependency does not return ordinarily, subsequent represented operations are not reached through that ordinary return. Memory state following the dependency remains unknown without its contract. The same limitation applies to external fault or recovery behavior.

No represented operation establishes allocation, ownership transfer, reference counting, or release. Passing an address does not establish whether the recipient retains, modifies, owns, invalidates, or releases the referenced storage.

No synchronization, reentrancy guarantee, or concurrent-execution safety is established.

## Dependencies

F-bd27a252bbde is the only supplied opaque function identity. Separate opaque IDs and behavioral contracts for its indirect dependencies are unavailable and remain **documented_only**.

Established interaction properties include:

- Computed targets, including an initial target dependent on entry machine state.
- Calls with varying explicit argument counts, including no explicit arguments.
- Consumption of ordinary results, split low/high portions, and secondary register outputs.
- Calls between publications and later rereads, clears, or replacements.

Similar target constructions do not establish identical dependency behavior. No dependency is assumed to preserve globals, selectors, other memory, storage ownership, or ordinary control flow.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Opening trace.** With returning calls and accessible destinations, the 18 opening halfword stores occur in the specified order. Matching final memory contents alone is insufficient.

2. **Zero input address.** If address-zero writes are supported, all opening destinations coincide. The fourth input is still written five times, at positions 1, 3, 5, 7, and 9. No explicit null rejection precedes them.

3. **Signed-halfword narrowing.** If the incoming signed halfword is negative one and the target shift produces the corresponding two’s-complement pattern, the two opening stores using that value contain `0xFFE0`.

4. **Distinct global samples.** If the three global reads return one, two, and three respectively, clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. All three reads precede these stores.

5. **Nonzero scaled destination.** Under 32-bit modular arithmetic, base `0x00010000` multiplied by 256 yields address `0x01000000`. Its left-by-eight and left-by-ten derivatives nevertheless narrow to zero as halfwords.

6. **Selector mutation.** Selector `0xFF` selects `0x110`. If an intervening dependency changes a selector that is subsequently reread from two to seven, the later destination is `0x18`, not `0x13`.

7. **Independent reads.** Different values from the three direct `0x44` reads feed their respective consumers independently. The later derived-address read remains separate even with zero offset.

8. **Global mutation.** A dependency changing a global after its zero assignment affects a later explicit reread. Constant-zero substitution is not justified.

9. **Loop transition.** A captured shifted quantity of `0x00C00000` produces first-loop publication three. Later loop publications issue zero stores, conditional on continued execution. This does not guarantee persistent zero contents.

10. **Non-returning dependency.** Subsequent represented operations are not reached through ordinary return. The displayed body supplies no explicit rollback. A dependency that restores an earlier destination before transferring control elsewhere is consistent with the available evidence; persistence of earlier stored values is unknown.

## Uncertainties

The following remain **documented_only**:

- Complete entry calling convention and secondary-output conventions.
- Dependency identities, clobbers, ownership effects, termination, and recovery behavior.
- Persistence or restoration of memory values across dependencies and faults.
- Instruction-level signed-shift and overflow behavior.
- Symbolic-global widths, overlap, and read sensitivity.
- Memory mapping, permissions, alignment, endianness, and atomicity.
- Executability of the unusual low-address accesses.
- Whether wider results represent scalars, register pairs, or incomplete interface recovery.
- Behavior of regions omitted as unreachable.
- External interruption, fault handling, and nonlocal recovery.

Initialization or service intent remains inference rather than established behavior.

## Evidence

This contract rests on static examination of the supplied representation: explicit widths, ordered accesses, masks and shifts, three opening global samples, independent reads involving `0x44`, dependency-result consumption, global rereads, and unconditional looping.

The displayed body contains no explicit rollback sequence. Unknown dependency bodies provide no evidence that earlier values survive, are restored, or remain accessible after a dependency fails to return.

Notices concerning omitted unreachable regions and overlapping global storage limit conclusions about complete control flow and storage layout. They neither establish omitted behavior nor justify merging represented accesses.

No implementation execution, dependency inspection, instruction-level verification, or runtime tests were performed.
