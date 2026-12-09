<!-- Trusted provenance: F-fb09a8afd8cb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fb09a8afd8cb

## Purpose

F-fb09a8afd8cb performs an ordered sequence of unresolved dependency invocations, transforms captured results, reads and mutates fixed and computed memory locations, and transfers control to an unresolved target.

No application-level purpose is established. Character-like constants, repeated stores, and address chains do not establish parsing, formatting, allocation, initialization, or a particular data structure.

This contract distinguishes:

- **Established static evidence:** represented widths, argument relationships, arithmetic dependencies, memory accesses, and ordering.
- **[INFERENCE]:** interpretations conditional on an execution model.
- **documented_only:** unresolved behavior for which no executable guarantee is supplied.

Every described operation is conditional on execution reaching it. The supplied representation does not independently establish the apparent function boundary, machine-level reachability, or successful completion.

## Interface

### Explicit inputs and result

The represented interface accepts two opaque 32-bit inputs and returns no explicit value. Neither input has an established signedness, pointer interpretation, ownership role, or object layout.

There is no explicit status, returned allocation, output length, or error code. Observable outputs consist of dependency effects, direct memory effects, and the final control transfer.

The initial dependency, F-unknown-01, receives four represented arguments, in order:

1. The first explicit input.
2. The second explicit input.
3. An implicit entry-state word shifted left by seven positions.
4. Another unchanged copy of the first explicit input.

Its target is an implicit entry-state address plus 0xffe. The explicit inputs alone therefore do not determine execution.

### Implicit inputs and preconditions

Additional inputs include implicit entry state, secondary results exposed after invocations, 64-bit dependency results, memory contents, and the unresolved final transfer target.

Successful traversal requires each reached invocation target and memory access to be supported by the execution environment. No validation of nullness, bounds, permissions, alignment, or initialization is established.

Low fixed addresses are accessed directly. Ordinary user-process memory assumptions cannot be imposed without a platform memory map.

### Widths and layout

| Quantity | Width | Represented treatment |
|---|---:|---|
| Byte | 8 bits | Stores retain the low eight bits; unsigned-byte reads widen without sign extension |
| Halfword | 16 bits | Stores include 0x003a and 0x0065 |
| Word | 32 bits | Used as opaque data, arithmetic operands, and addresses |
| Wide result | 64 bits | Numerically separated into lower and upper 32-bit portions |

Numerical separation of a wide result does not establish an in-memory record, endianness, or a complete calling convention.

All offsets below are byte offsets. Recurrent offsets do not establish fields, separate allocations, or nonoverlapping objects. Mixed-width accesses may overlap one another and fixed locations.

## Behavior

### Dependency prefix and arithmetic

A long ordered prefix of indirect invocations precedes the direct-memory region. No explicit validation branch or input-dependent loop is represented in this prefix.

Arguments depend on earlier returned words, lower and upper portions of wide results, secondary results, masks, shifts, zero values, and captures retained across intervening invocations. A displayed invocation without arguments does not establish a complete zero-argument calling convention.

Invocations remain significant even when their results are unused: effects, termination, and preservation rules are unknown. No failure-result check is established before subsequent use.

Most arithmetic operates on 32-bit quantities. Masks precede particular shifts and cannot generally be moved after them. Logical right shifts of 64-bit results by 34, 36, and 44 select the upper word shifted right by two, four, and twelve, respectively, before narrowing.

**[INFERENCE]** Under wrapping 32-bit arithmetic, multiplication and left shifting discard bits beyond bit 31 at each intermediate operation. Two successive left shifts by 28 therefore produce zero, rather than a widened 56-bit shift.

Some operands are represented as signed. Signed overflow, signed shifts, address wrapping, and their machine-level interpretation remain documented_only. Arithmetic descriptions below identify data relationships, not an assertion of portable signed semantics.

### Initial captures and mutations

The following descriptive values identify captured arithmetic results, not object types:

- **Scaled base:** a returned word multiplied by 2²⁵.
- **Shifted base:** another returned word shifted left by 25.
- **Small selector:** a returned word shifted left by eight, masked to its low fifteen bits, then logically shifted right by six.
- **Small doubled base:** twice the small selector.

The first direct word store writes the shifted base at the last wide result’s upper word plus 0x14. A byte at shifted base plus 0x09 receives the upper word’s low byte. Before that byte is overwritten with the shifted base’s low byte, a word at the last wide result’s lower word multiplied by 256, plus 0x54, receives the scaled base.

The word at scaled base plus 0x14 is cleared. An unsigned byte from scaled base plus 0x05 is captured. After a word clear at small doubled base plus 0x14, the captured byte is unsigned-widened into a word store at scaled base plus 0x34.

The word at scaled base plus 0x14 is then read back. Another small-base clear precedes two identical byte stores of this captured word’s low byte at small doubled base plus 0x15. Aliasing prevents an unconditional claim that the read-back word is zero.

### Early fixed-location interleaving

Only after those two identical byte stores is the unsigned byte at fixed address 0x05 read and widened into a computed-address base. Fixed byte 0x01 then receives the small doubled base’s low byte. A computed byte at the captured fixed-byte base plus 0x15 receives the small selector’s low byte.

The fixed 0x05 capture is not a later reread. Subsequent aliasing changes cannot retroactively alter it.

An earlier shifted result is temporarily written as a byte at scaled base plus 0x11 and as a word at the earlier read-back word plus 0x54. The temporary byte is cleared. A word is then captured from the fixed-byte-derived base plus 0x54 before that location is overwritten with the earlier read-back word. This new capture is the **pivot word**.

Further mutations read a word at scaled base plus 0x74, use it for stores at offsets 0x09 and 0x54, establish self-referential stores through small doubled base plus 0x74, and repeatedly write the pivot word at pivot word plus 0x24.

The fixed word store at 0x54 supplies twice the **retained pivot word**, not twice a fresh fixed-location read. It occurs between a return-derived word store at small doubled base plus 0x14 and two stores of the pivot word there.

Two subsequent byte stores at small doubled base plus 0x15 receive the low byte of four times the pivot word. Fixed byte 0x15 then receives the low byte of the **small doubled base**.

### Chained mutation and constants

The middle region forms four and eight times the pivot word, writes through computed bases, and follows words at offsets 0x04, 0x64, and 0x74. It includes temporary byte values, repeated stores, self-references, and rereads after intervening writes.

One chain reads an unsigned byte at offset 0x05 and uses its widened value as a base for a word read at offset 0x74. A later capture reached through this pattern is the **chain word**. Its doubled and quadrupled values are retained for later use.

The region stores 0x3a:

- As a byte at four times the chain word.
- Subsequently as a halfword at eight times the chain word.
- Subsequently as a word at four times the chain word plus 0x20.

These are different access widths, not equivalent character writes.

The **adjusted arithmetic value** is four times the pivot word minus 0x96. The **update base** is four times that adjusted value.

At update base plus 0x20, successive word payloads are 0x20, 0x2f, the unsigned-widened byte read from update base plus 0x04, and 0x20 again. That byte read occurs after the 0x2f store and before the widened-byte store; it is not an entry-state capture.

### Fixed-base capture and repeated updates

A fixed-location word is captured as the **fixed-loaded base** after the preceding overwrite sequence. This capture precedes the fixed word store of 0x20 at address 0x60 and the repeated updates. Later mutations of its storage do not replace the captured base.

Each repeated group has the same ordered effect pattern:

- A word at a scaled destination plus 0x54 receives four times the chain word.
- A byte at fixed-loaded base plus 0x19 receives the update base’s low byte.
- A byte at update base plus 0x11 receives the fixed-loaded base’s low byte.
- A word at fixed-loaded base plus 0x34 receives the scaled destination.

The first group uses eight times the pivot word as its destination. Subsequent groups use eight times the adjusted arithmetic value. The byte payloads are retained narrowed values, not memory rereads.

The representation explicitly repeats these groups without a loop condition. Their exact multiplicity is documented_only in this contract; the behavior is not reduced to one group or final memory values. Every repeated store can matter under aliasing or observable memory.

### Late fixed-global data flow

The late region first captures the **32-bit word at fixed address 0xa9**, then captures a word at four times the chain word plus 0x74.

Only after both reads does fixed byte 0x3a receive the low eight bits of eight times the adjusted arithmetic value plus 0x30. Its payload is arithmetic-derived, not the constant 0x3a.

Next, two words are captured in order:

- The word at twice the chain word plus 0x14, called the **retained doubled-chain word**.
- The word at update base plus 0x04.

Both captures precede the next computed mutations. Those mutations write the retained update-base low byte at doubled chain base plus 0x0d; byte 0x6c at update base plus 0x08; the retained fixed-loaded-base low byte at update base plus 0x0d and then plus 0x09; and the doubled chain base itself at its offset 0x54.

Fixed byte 0x67 then receives the retained 0xa9 word’s low byte. A word is captured from doubled chain base plus 0x44. After that read, fixed byte 0x21 receives the **current byte at 0x67**. This is a memory reread, not reuse of the retained 0xa9 word.

The captured offset-0x44 word supplies its low byte to update base plus 0x10 and its full word to fixed-loaded base plus 0x54. A right-shifted version supplies a byte at doubled chain base plus 0x01. The shift count is the update base’s low eight bits; signed-right-shift semantics and counts above 31 remain unresolved. Fixed-loaded base plus 0x54 is then overwritten with the update base.

A word captured from update base plus 0x40 is subsequently written at update base plus 0x10. Between that capture and store, the earlier update-base offset-0x04 capture is written at fixed-loaded base plus 0x74. Doubled chain base is then written at fixed-loaded base plus 0x44.

A byte store at update base plus 0x09 reads the current fixed byte 0x67. The retained update-base low byte is then written at doubled chain base plus 0x09, and the full retained 0xa9 word at update base plus 0x44.

After a word capture from update base plus 0x54, another byte store at update base plus 0x09 again reads the current byte at 0x67. These two rereads need not agree: intervening computed stores may alias 0x67.

### Final chain and transfer

The word captured from update base plus 0x54 becomes the **final destination base**. Its offset 0x0d receives the low byte of the earlier capture from quadrupled chain base plus 0x74. The retained doubled-chain word is restored at doubled chain base plus 0x54.

A word is then captured from update base plus 0x14. Before the remaining address-chain reads, doubled chain base plus 0x11 receives the same byte used at final destination plus 0x0d; update base plus 0x09 receives the final destination base’s low byte; and update base plus 0x44 receives the full final destination base.

The remaining captures are distinct:

| Contract name | Captured 32-bit value | Capture position |
|---|---|---|
| **A** | Word at doubled chain base plus 0x04 | Before the halfword constant store |
| **B** | Word at A plus 0x64 | After the halfword store at twice A |
| **D** | Word at A plus 0x74 | After the final-destination constant store |
| **C** | Word at doubled chain base plus 0x64 | After D is captured |

After A is captured, halfword 0x0065 is written at twice A. B is then captured. The final destination’s offset 0x11 receives the low byte of the earlier update-base offset-0x14 capture, and its offset 0x54 receives word constant 100.

D and C are then captured, in that order. They are not read from the same base: D comes from A plus 0x74, whereas C comes from doubled chain base plus 0x64.

The final mutations, in order, are:

- A byte at doubled chain base plus 0x09 receives A’s low byte.
- A word at **C plus 0x54 receives B**.
- A word at **twice B receives C**.

B and C are separate retained captures. Neither final store substitutes a reread of their original locations.

F-unknown-03 then receives four represented arguments, in order:

1. 0x72.
2. **B**, the word captured from **A plus 0x64**.
3. The **retained doubled-chain word**, captured earlier from doubled chain base plus 0x14.
4. **D**, the word captured from **A plus 0x74**.

The second argument is **not C**. C determines the destination of the penultimate word store and the payload of the last word store, but is not the represented second transfer argument.

A return is represented after the transfer. Normal return from the unresolved target is not established.

## Side effects

Effects include unresolved invocations, fixed and computed reads, mixed-width stores, repeated stores, and the final transfer.

The function is not established as pure, atomic, transactional, idempotent, reentrant, or thread-safe. Overwritten intermediate values remain part of the represented access sequence.

No allocation, release, reference-count change, lock, or cleanup operation is explicitly identified. Unknown dependencies may perform such operations. No ownership transfer, lifetime extension, release obligation, or global-preservation guarantee is inferred.

No recovery or rollback path is represented. Earlier effects are not specified to be undone after faults, dependency failure, nontermination, or unsuccessful transfer. Fault delivery and exception propagation are documented_only.

## Dependencies

Only F-fb09a8afd8cb has a supplied published identity. The following opaque references are document-local:

| Reference | Role | Established relationship |
|---|---|---|
| F-unknown-01 | Initial entry-state-derived target | Receives the four arguments specified in Interface |
| F-unknown-02 | Collection of intervening unresolved targets | Supplies captured words, wide results, and secondary results |
| F-unknown-03 | Final unresolved target | Receives 0x72, B, the retained doubled-chain word, and D |

F-unknown-02 does not assert that its invocations share one target identity. Complete calling conventions, preservation rules, ownership effects, termination, and error contracts remain unknown for all unresolved dependencies.

## Acceptance examples

These are conditional static acceptance cases, not executed tests. They assume the stated captures are reached and relevant accesses are supported.

- **Initial arguments:** Inputs 0x11223344 and 0xaabbccdd, with implicit shift source 3, produce initial arguments 0x11223344, 0xaabbccdd, 0x00000180, and 0x11223344, conditional on ordinary 32-bit shifting.

- **Mask before shift:** Selecting the low 24 bits of 0xff123456 and shifting left by six produces 0x048d1580 under wrapping word arithmetic.

- **Early fixed-byte capture:** A fixed 0x05 read yielding 0xfe supplies unsigned address component 254. A subsequent mutation of 0x05 does not replace that capture.

- **Early fixed stores:** Pivot word 0x123 and small doubled base 0x108 yield word payload 0x246 at fixed 0x54 and byte payload 0x08 at fixed 0x15.

- **Derived late byte:** Adjusted arithmetic value 5 yields byte 0x58 at fixed 0x3a: eight times five plus 0x30.

- **Retained word versus reread byte:** A captured 0xa9 word of 0x11223344 initially supplies byte 0x44 to 0x67. If an intervening aliasing store changes 0x67 to 0xab, a subsequent reread supplies 0xab. The later full-word store still uses retained 0x11223344.

- **Distinct final offset-0x64 captures:** Suppose A is 0x1000, B is captured as 0x2000 from 0x1064, C is later captured as 0x3000 from doubled chain base plus 0x64, and D is captured as 0x456789ab from 0x1074. The final word stores place 0x2000 at 0x3054, then 0x3000 at 0x4000. The transfer’s second argument is 0x2000; its fourth is 0x456789ab.

- **Captured values survive storage changes:** If a final mutation aliases B’s original storage, the transfer still uses retained B. No final reread of A plus 0x64 is represented.

- **Unsupported access:** An unsupported computed address has no established successful no-op or returned-error behavior. Prior effects are not specified to roll back.

## Uncertainties

The following remain documented_only:

- Application purpose, intended structures, function boundaries, and reachability.
- Complete dependency identities and calling conventions.
- Exact repeated-group multiplicity specified by this contract.
- Endianness, mappings, alignment, concurrency, and device-memory behavior.
- Aliasing among fixed locations and computed accesses.
- Signed arithmetic, signed shifts, oversized shift counts, and address wrapping.
- Ownership, lifetime, allocation, and release behavior.
- Error propagation, termination, and normal return.

The identities of A, B, C, and D as separate captures, their read locations, their relative ordering, and their uses in the final stores and transfer are established static relationships—not unresolved alternatives.

Character-like constants suggest textual content only as **[INFERENCE]**. No encoding, string termination, or formatting contract follows.

## Evidence

This contract is based solely on the supplied static representation. Prior prose, comments, and reviewer statements are not independent proof.

The final data flow establishes two distinct offset-0x64 captures: B through A, and later C through doubled chain base. The final stores use B as payload through C and C as payload through twice B. The transfer uses retained B as its second argument and D from A plus 0x74 as its fourth.

Other established evidence includes access widths, constants, numerical wide-result separation, argument relationships, arithmetic dependencies, fixed-location captures and rereads, and ordering of represented mutations.

No dependency bodies, callers, executable, platform memory map, or external documents were inspected. No runtime tests have been performed.
