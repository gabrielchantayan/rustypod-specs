<!-- Trusted provenance: F-afcd7d0c38e2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-afcd7d0c38e2

## Purpose

F-afcd7d0c38e2 performs an ordered sequence of dependency calls, byte accesses, four-byte accesses, and updates to stack-associated storage. The represented prefix leads into an unconditional repeating call-and-update cycle.

No application-level purpose is established. Object construction, decoding, collection management, and protocol processing are not supported interpretations without further evidence.

This contract describes the supplied static representation, not verified executable behavior. Its instruction-validity and control-flow warnings remain material limitations.

The principal observable effects are:

- Calls through predominantly computed targets.
- Writes derived from incoming machine state and dependency results.
- Fresh selector-byte reads that direct writes into low addresses.
- Word snapshots retained across subsequent dependency calls.
- Exposure of a stack-associated word’s address to dependencies.
- Entry into a loop with no represented normal-return path.

## Interface

### Inputs and calling context

The displayed interface declares no explicit parameters or return value. Its behavior nevertheless depends on machine state outside that declaration.

| Input | Represented width | Use |
|---|---:|---|
| Incoming register 3 | 32 bits | Shifts, scaling, arguments, and address formation |
| Incoming register 7 | 32 bits | Early four-byte stored value |
| Incoming link register | Represented in a 32-bit address context | First computed call target |
| Additional register output from an early dependency | 32 bits | Subsequent call argument |
| Additional register output from a late dependency | 32 bits | Large-scale address and value calculations |
| Stack-associated storage at relative offsets 0xE0 and 0x1A0 | 32 bits each | Sources of later byte values |
| Reachable memory | Byte and four-byte accesses | Selectors, snapshots, and modified state |

The stack offsets describe the representation. A stable caller-visible frame layout is not established.

A stack-associated word at relative offset 0x60 receives a computed value. Its address is later passed to two dependencies. Those dependencies are not established to treat it as read-only, avoid retaining it, or preserve surrounding state.

### Outputs, termination, and errors

No normal return value or returning path is represented. If execution reaches the final loop and all accesses and calls continue successfully, execution repeats indefinitely.

There is no represented validation failure, error code, exception translation, or recovery path. Dependencies may fault, transfer control elsewhere, or fail to return; their contracts are unknown.

### Preconditions

Successful traversal requires readable and writable reached addresses, support for the represented four-byte accesses, and valid reached call targets under the actual calling context. Dependency results used in address calculations must lead to accessible memory.

These conditions are not checked. Zero values, low addresses, overlapping destinations, and large inputs are not rejected.

## Behavior

### Widths, arithmetic, and selector accesses

A byte store retains the low eight bits. A word access occupies four bytes. Represented 64-bit results are separated into low and upper 32-bit portions where specified.

Unsigned 32-bit multiplication and left shifting retain only 32 bits. Unsigned right shifts introduce zeros. In particular, 0x3FFFFFFF retains 30 bits and 0x7FFFFFFF retains 31 bits.

Other calculations use represented signed integers, including address multiplications and left shifts. Their behavior for negative operands or signed overflow is **documented_only**. This contract does not replace those operations with unbounded arithmetic or silently impose portable wraparound semantics. Endianness and alignment requirements are unknown.

A **selector-directed store through a base** has two ordered memory accesses: read the unsigned byte at base plus one, then write one byte at the selector’s numeric value plus 0x11. The destination therefore ranges from 0x11 through 0x110. It is not generally a field within the original base.

Each stated selector-directed store rereads its selector unless retention is explicitly described. Calls and overlapping writes can change subsequent selections.

### Initial calls and word stores

The first call target is formed from the incoming link register plus 0xFFE. Its ordinary result is forwarded to another computed dependency. Further calls include one receiving incoming register 3 shifted right by four in its first and third argument positions, with an additional register output between them.

After further calls, a returned integer selects a word destination at four times that integer plus 0x14. Incoming register 7 is stored there; four times the integer is then passed to a dependency.

Another result selects a destination at sixteen times that result plus 0x14, where four times the same result is stored. The low byte of this four-times value is retained for an upcoming byte store.

A subsequent unsigned result supplies an early base equal to four times that result. Incoming register 3 shifted right by four is stored at early base plus 0x14.

A newer result supplies another four-times base. Two byte writes follow:

- At newer base plus 0x11, the low byte of eight times the earlier unsigned result.
- At eight times that earlier result plus 0x0D, the retained byte from the preceding sixteen-times-indexed word-store stage.

A dependency receives the newer base twice. After intervening calls, the first byte value is also stored at 0x11 plus the newer result masked to 30 bits and shifted right by 20. The byte at the eight-times-derived address plus 0x0D is overwritten with the low byte of the early base masked to 31 bits and shifted right by three.

### Four scaled record stages

The earlier unsigned result then supplies bases scaled by 16, 32, 64, and 128, in that order. Each stage has two update points separated by dependency calls:

- A byte identifying the scaled base is stored, and a word at scaled base plus 0x34 receives a dependency result shifted left by two.
- The identifying byte is stored again, and the same word receives the upper 32 bits of a represented 64-bit result. Its low 32 bits, shifted left by two, are passed to a dependency.

The first seven identifying-byte writes target incoming register 3 multiplied by 0x100000, plus one. The eighth instead targets absolute address 0x00000001. This exceptional address is not interchangeable with the preceding destination.

One intervening argument masks the earlier unsigned result with 0x0FFFFFFF and shifts right by 26. Its range is 0 through 3.

### Intermediate records and conditional selection

A later result selects a sixteen-times-derived destination plus 0x14. A retained four-times value is stored there and, after calls, that same destination is cleared with a four-byte zero.

Another unsigned result supplies a four-times base. The function stores that base at its offset 0x24 and an earlier result shifted left by five at offset 0x14. After calls, analogous stores occur at a second base: the unsigned result masked to 30 bits and shifted right by 20.

A represented 64-bit result controls the only explicit pre-loop conditional. If its low 30 bits are nonzero, a retained word becomes zero. Otherwise, it remains the preceding four-times base. The branch’s zero follows from an explicitly zero-initialized operand with no intervening reassignment in the represented local dataflow.

The upper 32 bits are passed to a dependency. The retained word shifted right by five later becomes another call argument.

Around these calls, selector-directed stores use a base derived from the earlier 31-bit-masked, right-shifted quantity multiplied by 0x200000. The first stores the low byte of the second record base; three subsequent occurrences store zero, with separate selector reads.

### Table-shaped reads and stack-derived writes

The earlier masked-and-shifted quantity is written to stack-associated offset 0x60. Retaining its low 11 bits and shifting left by 16 forms a table-shaped address. Four-byte reads occur at offsets 0x08, 0x10, and 0x00, in that order.

The offset-zero word multiplied by 0x400 supplies a selector base. Successive selector-directed writes store the low byte of the offset-0x08 word, then the low byte of that word shifted right by 22.

A dependency supplies a byte-sized result. Its value shifted left by two is narrowed to a byte and written directly at an address from 3 through 34. The address component before adding three is a separately derived unsigned value from 0 through 31. That component also becomes the byte value of another selector-directed store. Twice the component supplies a later selector base for zero writes.

The offset-0x10 word is shifted right by five and repeatedly scaled for subsequent arguments. Calls and zero stores separate these stages.

The stack-associated word at offset 0xE0 is captured before intervening calls. Later, absolute address 0x00000001 is read as a selector, and the captured word shifted right by 27 supplies a byte written at selector plus 0x11. After further calls, address 0x00000001 is reread and selects the destination for the low byte of the word at stack-associated offset 0x1A0. The two destinations need not match.

### Linked stores and offset-0x74 propagation

Following additional zero stores and a call with three explicit zero arguments, another selector byte is retained as an unsigned word-sized value. It is stored at a dependency-indexed address plus a separately computed base. That base is also stored at four times the retained selector plus 0x14.

Further calls and word stores lead to a sixteen-times-indexed write followed by a four-times-indexed read, both with offset 0x14. These locations can alias but are not generally equal. This earlier snapshot supplies a later stored value obtained by shifting it right by 22 and then left by two.

The retained selector multiplied by 0x200000 supplies a larger base. Offset 0x24 is cleared before offset 0x74 is read. The loaded word becomes another base. After calls, its offset 0x24 is cleared, and its offset-0x74 word is read for a dependency argument.

Additional results select four-times-indexed word destinations plus 0x14. Selector-directed stores through the loaded base write bytes derived from a dependency result shifted left by two and from that result masked to 30 bits and shifted right by 20.

Another 30-bit-masked result supplies a selector base equal to twice its value shifted right by 21. Separate zero and nonzero selector-directed stores follow. Calls expose the address of stack-associated offset 0x60, first with two zero arguments and later with two repeated scaled arguments. Additional word stores link four-times-derived values through sixteen-times-indexed destinations.

### Identified dependency and absolute-0x3C value

F-de87e5a99b91 is called once in the represented prefix with three identical arguments. The argument originates from a 30-bit-masked value shifted right by 26, then left by ten and right by seven. Its possible values are 0, 8, 16, …, 120.

A zero-valued selector-directed store precedes this call. Another occurs later through the same represented base expression, with a fresh selector read.

A subsequent represented 64-bit result supplies a low word stored at the shared argument plus 0x74. Its upper word shifted left by three is passed to a dependency. The low word is retained across calls and later stored at another dependency-derived four-times base plus 0x74.

Further stages store masked-and-shifted values at offset 0x14 and perform selector-directed byte updates. A global-associated value at absolute address 0x0000003C is then read and converted to 32 bits. Its source access width is not established.

The converted value is stored at four times the previously retained low word shifted right by seven, plus 0x14. After dependency calls, the same retained converted value is stored again at the same destination. The source at 0x3C is not represented as being reread.

### Two distinct snapshots after the absolute read

The following snapshots are separate from both the absolute-0x3C value and the earlier snapshot described above.

**First snapshot.** A dependency returns an integer. The function stores four times that integer at sixteen times that integer plus 0x14, then immediately reads a four-byte unsigned word at four times that integer plus 0x14. This read precedes further dependency calls.

The read and write addresses are not generally identical. If they alias, the store affects the read; otherwise, the snapshot comes from a distinct location. The stored four-times value is also written again to its sixteen-times-derived destination after calls.

**Second snapshot.** Later, a different dependency result undergoes another sixteen-times-indexed store of its four-times value, immediately followed by an unsigned word read at its four-times-derived address plus 0x14. Again, the read occurs before the ensuing calls, and aliasing is possible but not assured.

The second snapshot and its read destination are retained across calls. The snapshot shifted right by eight is subsequently stored back at that earlier four-times-derived destination plus 0x14. This write uses the retained snapshot, not a fresh read. Dependencies may have changed that destination meanwhile.

The first snapshot has additional consumers:

- Its value shifted right by 16 is passed to several later dependencies, alone or alongside other results.
- Eight times its value shifted right by eight supplies a derived base. A dependency receives this base; a later word store at base plus 0x14 writes a retained four-times dependency result. A subsequent store there writes the base itself.
- Its value shifted right by 24 is retained and later stored as a word at a dependency-derived four-times destination plus 0x14.
- Its value shifted right by 23 supplies a later argument.
- Its highest bit ultimately selects the late direct byte-write destination described below.

None of these consumers establishes equality between the first snapshot, the second snapshot, or the earlier absolute-0x3C value.

### Remaining prefix and late direct byte write

Intervening stages continue ordered sixteen-times-indexed and four-times-indexed word stores. Some destinations are written again after calls. A shifted quantity originating from the dependency result associated with the first snapshot also supplies later arguments; it is distinct from the snapshot’s memory contents.

A late additional register output supplies a value multiplied by 0x1000000. That value is stored at the register output multiplied by 0x4000000, plus 0x14, and later propagated through another word store. Its exact provenance and signed-arithmetic validity remain unresolved.

Another retained four-times dependency result, masked to 31 bits and shifted right by seven, supplies a selector base. Byte updates through it first store the low byte of a result shifted left by two, then a byte derived from that result masked to 30 bits and shifted right by 20.

A newer unsigned dependency result then causes a **direct byte store**, not a selector-directed store:

- If the first snapshot’s highest bit is zero, the destination is 0x1C.
- If that bit is one, the destination is 0x1D.
- The value is the low byte of the newer result shifted left by two.

This direct write occurs before a separate zero-valued selector-directed store. Calls follow, including one receiving the same highest-bit value and another receiving the newer result masked to 30 bits and shifted right by six. Further calls and a separate selector-directed zero store follow.

### Final loop preparation and repetition

A subsequent result is masked to 30 bits and shifted right by 25, yielding 0 through 31. A zero-valued selector-directed store occurs through a base formed from the earlier direct-write result shifted left by two and multiplied by 0x400. Twice the new 0-through-31 value is passed to a dependency. Another dependency supplies the initial carried result.

Each iteration calls a dependency with the carried result and the current unsigned state shifted right by eight. Ordered calls follow, then a zero-valued selector-directed store through the fixed represented base expression. A returned result shifted left by two is passed to another dependency. Further calls supply the integer used to derive the next carried result by a left shift of two and the next state by a left shift of 26.

The first iteration’s second argument is zero because the initial state is at most 31. Later iterations need not pass zero. Signed-shift limitations still apply to the represented derivations.

There is no represented exit condition or cleanup epilogue.

## Side effects

Byte and four-byte writes affect derived addresses, low absolute addresses, and stack-associated storage. Repeated stores remain distinct ordered events, including when they repeat an unchanged value across dependency calls.

No disjointness, atomicity, synchronization, or rollback guarantee is established. Overlapping writes may alter selectors or later word reads. Dependencies may independently modify the same memory.

No allocation, release, or ownership transfer is established. Returned address-like values are not proven owned pointers. Passing stack storage does not establish borrowing rules or prevent retention.

Fault handling and the visibility of completed writes after a fault are **documented_only**.

## Dependencies

F-de87e5a99b91 is the only dependency with a supplied opaque identity. Its ordinary return value is not explicitly consumed. Its calling requirements, memory effects, termination, and ownership behavior are unknown.

Other dependencies remain unidentified. Their targets are predominantly computed from address-like continuation values and offsets; the first also depends on the incoming link register. No identity equivalence is inferred between similar-looking call sites.

Some dependencies expose represented 64-bit results or additional register outputs. Whether these reflect actual ABI results or representation artifacts is **documented_only**. No dependency is assumed to preserve globals, selector memory, snapshot destinations, or exposed stack storage.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Byte narrowing.** A represented byte value of 0x128 produces a stored byte of 0x28.

2. **Fresh selection.** Selector values 5 and 9 at successive reads produce destinations 0x16 and 0x1A. Reusing the first selector would contradict the represented accesses.

3. **Conditional zeroing.** Zero low 30 bits preserve the retained four-times base; nonzero low 30 bits replace it with zero.

4. **Identified dependency.** A relevant masked value shifted right by 26 equal to 7 produces three arguments of 56 to F-de87e5a99b91.

5. **Nonaliasing snapshot.** If a post-0x3C snapshot-stage dependency result is 1, the preceding word store targets 0x24 and the snapshot read targets 0x18. The snapshot is whatever is read at 0x18, not automatically 4.

6. **Retained second snapshot.** If the second snapshot is 0x12345678, its later write-back value is 0x00123456. An intervening dependency changing the destination does not change this retained value.

7. **First-snapshot consumers.** For a first snapshot of 0x81234567, the right-by-16 argument is 0x8123, the eight-times-right-by-eight base is 0x04091A28, and the retained right-by-24 word is 0x81.

8. **Late direct write.** With a newer dependency result of 0x53, the direct byte value is 0x4C. A first snapshot of 0x7FFFFFFF selects 0x1C; 0x80000000 selects 0x1D. Neither case reads a selector to choose this destination.

9. **Loop behavior.** The first loop’s shifted-state argument is zero. With indefinitely returning dependencies and successful accesses, the loop continues rather than returning.

## Uncertainties

The following remain **documented_only**:

- Executable validity of the represented function boundary and control flow.
- Actual caller interface and incoming-register requirements.
- Unidentified dependency identities and contracts.
- Signed overflow, signed shifts, address-width details, alignment, and endianness.
- Source width of the global-associated read at 0x3C.
- Accessibility and meaning of low addresses.
- Ownership, allocation, release, concurrency, and reentrancy.
- Dependency-induced mutation, faults, nonlocal transfers, and nontermination.
- ABI meaning of multiword and additional-register results.

Higher-level intent is unknown. “Record,” “base,” “table-shaped,” and “snapshot” are descriptive terms, not established object types.

## Evidence

Established static evidence consists of the supplied representation and dependency map: ordered calls, explicit access widths, masks and shifts, stack-associated accesses, the conditional, F-de87e5a99b91, the distinct post-0x3C snapshots, the late direct byte write, and the unconditional final loop.

The material warns of invalid instruction data, removed unreachable regions, and overlapping global symbols. These warnings limit executable-level confidence.

Arithmetic ranges and acceptance examples are deductions from the represented operations, conditional on their stated arithmetic limits. No runtime tests have been performed.
