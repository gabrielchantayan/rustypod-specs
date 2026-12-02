<!-- Trusted provenance: F-4f4dd6bf7fbe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4f4dd6bf7fbe

## Purpose

F-4f4dd6bf7fbe produces an ordered history of indirect dependency interactions and memory accesses. The supplied static representation does not establish an application-level service, a completed object, or a success criterion.

The direct access footprint comprises 42 one-byte writes, two two-byte reads, and one four-byte write. A separate assignment updates global storage whose destination width is not supplied. These counts describe represented access events, not distinct locations or guaranteed completed operations.

This contract specifies supported data relationships and ordering constraints without assigning a protocol or resource-management purpose. Every effect is conditional on execution reaching it. Dependency continuation, address validity, arithmetic interpretation, and terminal handling are not guaranteed.

## Interface

### Inputs and result

The represented interface has no explicit parameters and supplies no normal return value or status. Effective inputs nevertheless include entry state and information made available by dependencies.

| Effective input | Represented width | Behavioral use |
|---|---:|---|
| Entry continuation quantity | Signed 32-bit | Determines the first indirect target |
| Entry payload | 8 bits | Supplies six initial byte writes |
| Entry scalar | Signed 32-bit | Determines selected destinations and the final repeated payload |
| Ordinary dependency results | Primarily signed 32-bit | Determine destinations and arguments |
| Retained unsigned result | Unsigned 32-bit | Supplies two different payload selections |
| Associated pointer | Pointer width unspecified | Supplies a four-byte destination and, after signed 32-bit conversion, scaled addresses |
| Retained secondary scalar | Signed 32-bit | Supplies one destination and four mixed-argument interactions |
| Seven further secondary quantities | 32 bits each | Supply seven ordered single-argument interactions |
| Paired dependency result | 64 bits | Supplies lower and upper 32-bit argument portions |

These are semantic input roles, not a verified calling convention. In particular, the associated pointer and secondary quantities are not established formal parameters. Their physical production, availability, and preservation are **documented_only**.

Separate secondary roles do not imply unequal numerical values. Likewise, separately obtained ordinary results need not differ.

The observable result is the reached interaction and access history. No returned buffer, ownership-bearing handle, error object, or success indication is established.

### Memory layout and ownership

The contract requires valid storage at each reached access:

- Each byte destination must permit a one-byte write.
- Each halfword source must permit a two-byte read.
- The associated pointer must permit a four-byte write when the late overwrite occurs.
- The global destination must permit its assignment, including any required conversion.

There is no established record layout, array bound, allocation extent, string format, or shared backing object. Scaled numerical addresses do not establish valid indexing. Locations may coincide or overlap.

No explicit allocation, release, or ownership transfer is represented. Possession of the associated pointer establishes neither exclusivity nor responsibility for releasing storage. No ownership behavior is assigned to an unknown dependency.

Validity is required at access time, not merely at entry. Intervening dependencies may change mappings, permissions, lifetimes, memory contents, or global state.

### Numerical conventions

The represented access and result widths are 8, 16, 32, and 64 bits. Bit positions below are numbered from zero at the least significant bit.

Unsigned 32-bit scaling discards bits beyond position 31. Unsigned rightward extraction introduces zeros. These rules do not supply a wrapping interpretation for signed arithmetic.

Signed overflow, negative signed leftward shifting, signed shifts exceeding the representable range, and a rightward shift by 32 positions on a 32-bit operand are unresolved. Signed target-address addition and signed address-offset arithmetic have the same representability limitation.

A **low-32-bit model**, used only in conditional examples, retains the low 32-bit pattern of an arithmetic result. It is an illustrative numerical model, not an assertion of portable signed behavior.

Pointer conversion, integer-to-address conversion, character narrowing, halfword argument interpretation, and memory byte order remain **documented_only** where material.

## Behavior

### Observable history

The represented body has no explicit loop, conditional branch, retry, checked-error exit, or rollback. Its direct memory accesses have a fixed order, interspersed with indirect interactions.

The byte-write history has five successive payload groups:

1. Six writes of the entry payload.
2. One write of an address-derived, character-narrowed quantity.
3. Thirteen writes of one retained unsigned-derived byte.
4. One write of a different selection from that same unsigned result.
5. Twenty-one writes of one retained three-bit value derived from the entry scalar.

These groups describe byte-write order only. Dependency calls, halfword reads, and the global assignment occur within that history.

Equal payloads do not make repeated writes interchangeable. Aliasing, dependency effects, and externally observable storage may distinguish individual accesses. Final memory contents alone therefore cannot establish conformance. None of the direct byte writes explicitly reads its destination first.

### Payload guarantees

**Entry payload.** The six initial writes use the original eight-bit entry pattern. Intervening ordinary dependency results affect destinations and arguments, not this retained payload.

**Address-derived payload.** The following write derives both its destination and its payload from one ordinary result scaled eightfold. Its payload is a character-narrowed version of that address-forming quantity, not the entry payload and not a value read from memory. Under low-eight-bit narrowing, its stored patterns are multiples of eight between 0 and 248.

**Retained unsigned payload.** The next thirteen writes use the low eight bits of the retained unsigned result scaled eightfold. The possible patterns are again 0, 8, 16, through 248. This same retained byte supplies the global assignment. Later ordinary results do not replace it.

**Separate unsigned selection.** The subsequent one-byte write selects original unsigned-result bit positions 19 through 28 before character narrowing. The intermediate has ten bits and ranges from 0 through 1023. Under low-eight-bit narrowing, only original positions 19 through 26 affect the stored pattern. The destination access is still one byte wide.

**Final payload.** The entry scalar is multiplied by 32768 in signed 32-bit arithmetic. An unsigned interpretation of that product supplies its upper byte; the upper three bits of that byte form the final payload. Thus the selected product positions are 29 through 31, and the payload ranges from 0 through 7.

All twenty-one final writes use that same three-bit value. Later retention of the reduced byte does not reduce it again and does not make it Boolean. Under the low-32-bit model, the payload corresponds to entry-scalar positions 14 through 16. That correspondence does not resolve whether the signed multiplication is defined.

The product’s upper byte is retained after the sixth write of the thirteen-write unsigned group and its associated interaction, before the first halfword read. This retention does not change the unsigned group’s payload.

### Address relationships

An “ordinary destination” below is eight times a corresponding fresh signed 32-bit dependency result. Shared origins are specified explicitly; otherwise, one result must not be substituted for another.

Each of the six entry-payload writes has an ordinary destination. Its next dependency interaction receives two equal arguments, each equal to the address-producing result scaled by 16384.

The address-derived write also has an ordinary destination. Its next interaction receives the 16384-scaled result twice, followed by the eightfold address-forming quantity as a third argument.

The thirteen retained-unsigned writes have a nonuniform address contract:

- The first destination is the retained unsigned result scaled by 16. Its associated equal argument pair uses that unsigned result scaled by 32768.
- The second destination is the entry scalar scaled by 65536. Its associated equal pair uses the entry scalar scaled by \(2^{27}\).
- The third, fourth, and fifth destinations each use a fresh ordinary result scaled by 8192. Their associated equal pairs use the corresponding result scaled by \(2^{24}\).
- The sixth destination uses the retained entry-scalar product scaled by 4096. Its associated equal pair uses that product scaled by \(2^{23}\).
- The seventh destination uses another ordinary result scaled by 8192 and participates in the first halfword-read relationship described below.
- The remaining six destinations are ordinary destinations. The first five have associated equal argument pairs scaled by 16384; the last has an equal pair using four times its address-producing result.

The separate unsigned-selection write has an ordinary destination. Its next interaction receives four times the address-producing result in both argument positions.

Eighteen final-payload destinations are ordinary destinations. Three exceptions occur at the second, fourth, and eleventh writes of that final group:

- The second destination is twice an unresolved arithmetic result. Its next interaction receives that result scaled by 4096 twice.
- The fourth destination is the associated pointer’s signed 32-bit interpretation scaled by 256. Its next interaction receives that interpretation scaled by \(2^{19}\) twice.
- The eleventh destination is the retained secondary scalar scaled by 2048. Its next interaction receives that scalar scaled by \(2^{22}\) twice.

The unresolved result at the second final write comes from a signed 32-bit quantity shifted left by two positions and then right by 32 positions. A portable numerical value is not established. Widening the operand, masking the shift count, or selecting zero would introduce an unsupported interpretation.

Thirteen of the eighteen ordinary final destinations have immediate following interactions with equal arguments scaled by 16384. The exceptions are final writes 9, 15, 16, 17, and 20:

- Writes 9, 16, and 20 are followed by interactions with no displayed arguments.
- Write 15 immediately precedes the second halfword read.
- Write 17 immediately precedes the four-byte overwrite.

A uniform write-then-equal-pair rule would therefore be incorrect.

### Read and overwrite dependencies

**First halfword read.** The seventh retained-unsigned write and the first halfword read share one ordinary result. The byte destination is that result scaled by 8192. The two-byte source begins at that result multiplied by 4096, plus 56.

The byte write precedes the read, with no dependency interaction between them. The next interaction receives the 4096-scaled quantity first and the observed halfword second. The halfword’s argument extension is not established.

Under flat numerical addressing and the low-32-bit model, the byte destination cannot equal either byte of this halfword: the destination is divisible by 4096, while the halfword covers residues 56 and 57. This is not a guarantee against physical aliasing under unknown mappings.

**Global assignment.** The retained unsigned-derived byte is assigned to global storage after the first halfword read and intervening dependency interactions, but before the last six writes of the thirteen-write unsigned group. The next interaction receives zero twice.

The zero arguments neither identify nor replace the assigned byte. The global destination’s width, classification, and assignment conversion are unknown. Subsequent dependencies need not preserve its contents.

**Second halfword read.** The source begins at 128 times the associated pointer’s signed 32-bit interpretation, plus 32. Immediately before it, final write 15 stores the three-bit payload to an independently obtained ordinary destination. No dependency interaction separates those accesses. The next interaction receives the observed halfword as its sole displayed argument.

Independent origins do not exclude overlap. Under ordinary sequential memory semantics without external modification, an overlapping read incorporates the preceding byte write.

**Four-byte overwrite.** Final write 17 and the late four-byte payload share one ordinary dependency result. The byte destination is eight times that result; the four-byte payload is its signed fourfold product.

The byte write occurs first. The four-byte write then stores the product through the associated pointer, with no intervening dependency interaction. The next interaction receives that product in all three argument positions.

If the destinations overlap, the later write can replace the earlier byte. The resulting byte layout depends on byte order. The product is also retained for a later mixed-argument interaction.

### Information delivered to dependencies

Dependency arguments convey information independently of the byte payloads.

The initial primary result and numerous later ordinary results are delivered through signed fourfold leftward scaling. A later interaction instead receives a twofold-scaled result. Some 32-bit outputs are forwarded without arithmetic transformation.

Between the first and second final-payload writes, three interactions consume fourfold-scaled ordinary results and produce outputs forwarded to subsequent single-argument consumers. Those consumers receive the dependency outputs, not the scaled inputs.

After the second final-payload write, a 64-bit dependency result is supplied to another interaction as its lower 32-bit portion first and upper 32-bit portion second. This is argument order, not memory byte order. Signed conversion of portions outside the signed 32-bit range remains unresolved.

Seven single-argument interactions consume the seven further secondary quantities in their represented order:

- The first five occur respectively between final writes 4–5, 5–6, 6–7, 7–8, and 10–11.
- The sixth occurs between final writes 18–19.
- The seventh occurs between final writes 19–20.

Four mixed-argument interactions receive a fresh ordinary result scaled fourfold first and the retained secondary scalar second. They occur respectively between final writes 11–12, 12–13, 13–14, and 14–15.

A later mixed interaction, between final writes 18–19, instead receives the retained four-byte overwrite payload second. It follows the sixth secondary-quantity interaction.

After the three-argument interaction associated with the overwrite, another dependency output is forwarded unchanged into two equal argument positions.

Interactions with no displayed arguments still may have implicit inputs and effects. No-argument presentation does not establish purity.

### Terminal boundary

Dependency interactions continue after the final byte write. The represented terminal operation, F-D003, receives an immediate zero and an embedded execution-location operand. A further invocation, F-D004, is displayed through a target supplied by F-D003.

The supplied body does not establish a normal-return result. Neither the exceptional operation’s runtime handling nor executable continuation into F-D004 is known. A comment characterizing non-return is not independent evidence that F-D004 executes or cannot execute. This boundary remains **documented_only**.

## Side effects

Direct effects are the reached byte writes, halfword reads, four-byte overwrite, global assignment, indirect interactions, and terminal operation.

Dependencies may modify memory, globals, mappings, resources, implicit state, or control flow. Earlier writes need not survive a later interaction. Previously valid storage need not remain valid.

There is no represented null check, bounds check, alignment check, checked arithmetic failure, recoverable error status, transaction, rollback, synchronization, or cleanup path. Invalid storage or unresolved arithmetic does not imply a particular exception or error response.

If execution stops partway through, no represented mechanism undoes earlier effects. Atomicity, concurrency, external visibility, reentrancy, and thread safety are **documented_only**.

## Dependencies

The following opaque IDs name document-local dependency roles, not verified implementation identities.

| ID | Established role |
|---|---|
| F-D001 | Initial indirect interaction, with target formed from the entry continuation quantity plus 4094 |
| F-D002 | Family of subsequent indirect interaction sites, using embedded bases with displacement 4094 |
| F-D003 | Terminal exceptional-operation boundary with zero and execution-location operands |
| F-D004 | Displayed invocation through the target supplied by F-D003; reachability unresolved |

F-D002 is not one verified function with one common signature. Its sites have different displayed arguments and result roles.

Executable targets, complete interfaces, implicit inputs, clobbers, failures, ownership effects, and continuation rules are **documented_only**. No dependency is assumed to return, preserve globals, preserve memory, retain pointer validity, or acquire or release ownership.

## Acceptance examples

These are conditional static consequences, not executed tests. Each assumes the relevant effect is reached, suitable storage exists, dependencies continue as needed, and the stated arithmetic or memory model applies.

1. **Entry retention.** Entry payload 165 supplies all six initial writes. Different address-producing results do not change those payloads.

2. **Address-derived byte.** Ordinary result 33, with defined relevant scaling and low-eight-bit character narrowing, gives destination 264 and stored pattern 8. The associated arguments are 540672, 540672, and 264.

3. **Unsigned retention and global delivery.** Retained unsigned result 35 gives byte payload 24 and first destination 560. All thirteen unsigned-group writes retain 24. The global assignment uses that byte subject to its unknown conversion; the following zero arguments do not make the assignment zero.

4. **Ten-bit selection, one-byte access.** If unsigned-result positions 19–28 are all set, the selected intermediate is 1023. Low-eight-bit narrowing yields pattern 255 in a one-byte write. This does not establish the platform’s character conversion rule.

5. **Three-bit rather than Boolean.** Under the low-32-bit model, entry scalar 114688 gives product pattern 3758096384, upper byte 224, and final payload 7. Every final-group write retains 7, including those after later payload retention. This is not a defined signed-overflow execution example.

6. **First read placement.** Shared ordinary result 1 gives byte destination 8192 and halfword start 4152. The consumer receives 4096 first and the observed halfword second.

7. **Read-after-write overlap.** Assume associated-pointer integer interpretation 1, adjacent byte-producing result 20, final payload 7, and little-endian sequential memory without external modification. Both the byte write and second halfword read begin at address 160. If address 161 contains 18, the read pattern is 4615. Argument extension remains unresolved.

8. **Paired delivery.** A 64-bit result with lower portion 5 and upper portion 9 is delivered as arguments 5 then 9, independently of memory byte order.

9. **Overwrite precedence.** Assume ordinary result 12, associated pointer address 96, final payload 7, and little-endian sequential memory. Address 96 first receives byte 7, then the four-byte value 48. Immediately before the next interaction, addresses 96–99 contain 48, 0, 0, and 0. All three displayed arguments are 48.

10. **Argument origins and forwarding.** With retained secondary scalar 11 and overwrite payload 48, the four earlier mixed interactions receive 11 second; the later mixed interaction receives 48 second. Separately, if a scaled-input dependency receives 20 and produces 99, its forwarding consumer receives 99, not 20.

11. **Unresolved full-width shift.** An acceptance rule that requires the second final destination to be zero solely because a rightward shift uses count 32 is unsupported. That destination requires an independently established execution interpretation.

## Uncertainties

The following remain **documented_only**:

- Physical calling convention and production or preservation of secondary state.
- Fidelity and executable reachability of the supplied representation.
- Signed arithmetic overflow, negative or excessive signed shifting, and full-width shifting.
- Character conversion, halfword interpretation, and argument extension.
- Signed conversion of the paired result’s portions.
- Pointer width, conversion, mapping, alignment, permissions, and lifetime.
- Byte order, physical aliasing, concurrent modification, and external visibility.
- Global destination width, classification, and assignment conversion.
- Dependency identities, full behavior, failures, ownership, and continuation.
- Terminal handling, normal-return behavior, and reachability of F-D004.

**[INFERENCE] Intent:** repeated writes separated by indirect interactions may coordinate externally observable state. The evidence does not identify a device, protocol, initialization operation, or resource lifecycle. No acceptance requirement depends on that inference.

## Evidence

**Established static evidence:** the supplied body supports the represented access widths and counts, ordered payload groups, retained data origins, nonuniform address relationships, argument distinctions, output forwarding, global-assignment placement, lower-before-upper paired delivery, both byte-before-halfword relationships, and byte-before-four-byte overwrite ordering.

**Evidence boundary:** embedded names, comments, the prior document, and reviewer feedback are not independent behavioral evidence. Dependency implementations, verified calling conventions, memory mappings, and executable observations are absent. Represented ordering does not establish portable semantics for unresolved arithmetic or guarantee completion.

No tools or implementation access were used. No runtime tests have been performed. Acceptance examples are conditional deductions, not observed results.
