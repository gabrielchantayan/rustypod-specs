<!-- Trusted provenance: F-cd29baf6eb98; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cd29baf6eb98

## Purpose

F-cd29baf6eb98 performs an ordered sequence of indirect dependency calls, address calculations, mixed-width memory accesses, and global-state assignments, then enters an unconditional loop of further calls and byte stores.

The supplied body establishes no ordinary return path. If execution reaches the terminal loop and all reached operations continue completing normally, execution continues indefinitely. Loop entry is not a success return.

An initialization, reset, or device-control purpose is **inferred intent**, not established behavior. Repeated clearing does not establish the meaning of the affected storage.

This contract distinguishes:

- **Established static evidence:** explicitly represented operations, operand widths, dependencies between values, and sequencing.
- **Inferred intent:** possible interpretations without contractual force.
- **documented_only:** properties unresolved by the supplied material.

Ordering refers to the represented operation sequence. It does not establish physical bus transactions, atomicity, or a concurrent-memory model.

## Interface

### Explicit inputs

| Position | Represented input | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use in the supplied body |
| Second | 32-bit uninterpreted value | No explicit use in the supplied body |
| Third | Address represented as a pointer to signed 16-bit storage | Halfword destination and numeric operand for scaled absolute addresses |
| Fourth | 16-bit uninterpreted value | Repeated halfword stores in the opening sequence |

The third input is not used solely as an array base. Its numeric address is multiplied to construct other absolute addresses. Ordinary indexing relative to that input would not preserve those accesses.

The lack of explicit use of the first two inputs does not establish that their incoming machine representations are irrelevant to unresolved dependencies.

### Additional entry state

The body also consumes:

- An incoming control-address value used to construct the first indirect-call target.
- An incoming 32-bit value shifted left by four for that call.
- An incoming signed 16-bit value shifted left by five for early stores.
- Secondary machine results associated with dependencies, later used as addresses or arithmetic operands.

A conventional four-argument API therefore does not fully describe entry requirements. The actual calling convention, hidden inputs, and validity of represented dependency signatures are **documented_only**.

### Outputs, errors, and preconditions

No ordinary result value is represented. Observable outputs are memory effects, global-state interactions, dependency calls, and continued execution.

No explicit error result, recovery branch, validation, or rollback is shown. A fault, dependency non-return, or external interruption can prevent later operations. Earlier effects are not specified to be reversed.

Progress through any execution prefix requires executable call targets and accessible memory at every reached address and width. Alignment, address mapping, hidden-state validity, and calling-convention requirements must also be satisfied. None is checked explicitly.

A non-null third input is insufficient: the body also accesses scaled addresses, dependency-derived addresses, global-derived addresses, and low numeric addresses.

## Behavior

### Arithmetic, widths, and layout limits

Let \(P\) denote the third input’s numeric address, \(V\) the fourth input’s 16-bit pattern, and \(H\) the hidden signed 16-bit input. Let \(L_{16}\) and \(L_8\) denote retention of the low 16 and low 8 bits.

Explicit typed accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Some dependency results are represented as 64-bit values whose low and high 32-bit portions are consumed separately.

Narrowing to a byte or halfword retains the corresponding low-order pattern; no saturation or range rejection is represented. Explicit unsigned right shifts introduce zeros.

Many address expressions use signed 32-bit operands. Signed left shifts, overflowing signed multiplication, and integer-to-address conversions do not establish portable wrapping semantics. Conclusions requiring 32-bit bit-vector arithmetic are conditional on that interpretation.

Global storage requires separate treatment. The supplied body does not provide declarations for its named globals. Assignment of a 32-bit expression, conversion into a 32-bit operand, or use as a dependency argument does **not** establish the global’s underlying storage width or signedness.

No byte order is supplied. A halfword or word access must not be expanded into a claimed sequence of byte accesses. Address formulas do not establish arrays, records, buffer extents, or allocation boundaries.

### Opening dependency interactions and stores

Four indirect calls precede the first explicit memory store:

- The first receives doubled \(P\) and the hidden 32-bit input shifted left by four.
- The second has no displayed explicit arguments.
- The third receives doubled \(P\) in both displayed positions.
- The fourth has no displayed explicit arguments.

These are represented call-site operands, not complete dependency interfaces.

The first direct stores are a halfword \(V\) at numeric address \(2P\), followed by \(L_{16}(H\times32)\) at numeric address \(P\).

Eight alternating pairs then follow:

| Pair | Halfword at \(128P\) | Halfword at \(64P\) |
|---|---|---|
| 1 | \(V\) | \(L_{16}(H\times32)\) |
| 2–4 | \(V\) | \(L_{16}(128P)\) |
| 5–8 | Zero | \(L_{16}(128P)\) |

Within each pair, the store at \(128P\) comes first. Repeated identical stores remain distinct represented operations.

No direct read through the third input precedes these stores. This does not constrain memory accesses by the opening dependencies.

### Global-derived clearing and call propagation

An address-source global is evaluated separately for a saved numeric operand and for addresses scaled by 32 and 64. Six halfword zero stores follow:

1. At the times-64 address.
2. At the previously formed times-32 address.
3. At the saved operand scaled by \(2^{20}\).
4. At the saved operand scaled by \(2^{19}\).
5. Again at the saved operand scaled by \(2^{20}\).
6. Again at the saved operand scaled by \(2^{19}\).

The separate global evaluations are not an established immutable snapshot. Its declaration and storage width remain unknown, and aliasing or environmental changes are not excluded.

Across the following regions, a control global receives five explicit zero assignments. Calls and other memory effects separate those assignments. No persistent-zero invariant follows.

Intervening dependency chains propagate explicit zeros, primary results, secondary results, shifted 32-bit operands, and the two 32-bit portions of represented 64-bit results. No displayed result check selects an error path. Calls without displayed arguments may still consume machine state or modify memory and globals.

### Dependency-derived halfword regions

Six successive groups derive a base address from a dependency-supplied 32-bit portion shifted left by 16. Each group has its own base; these must not be treated as one stable address.

For a group base \(B\), define the masked-offset destination

\[
M(B)=B+((B\mathbin{\&}\text{0x00ffffff})\gg14).
\]

The established store patterns are:

| Group | Ordered halfword effects |
|---|---|
| First | Zero at \(2B\); zero at \(M(B)\); \(L_{16}(B\ll2)\) at \(2B\); \(L_{16}(B\ll8)\) at \(B\) |
| Second | Zero at \(2B\); the first group’s retained halfword at \(M(B)\); zero again at \(2B\); \(L_{16}(B\ll8)\) at \(B\) |
| Third | A narrowed shifted-base value at \(2B\); the second group’s retained halfword at \(M(B)\); after dependency calls, a masked-and-shifted halfword at \(256B+D\), then \(L_{16}(B\ll8)\) at \(256B\) |
| Fourth | Zero at \(2B\); the third group’s retained halfword at \(M(B)\); after calls, zero at \(256B+D\), then \(L_{16}(B\ll10)\) at \(256B\) |
| Fifth | Zero at \(2B\); the fourth group’s retained halfword at \(M(B)\); after calls, zero at \(256B+D\), then \(L_{16}(B\ll8)\) at \(256B\) |
| Sixth | Zero at \(2B\); the fifth group’s retained halfword at \(M(B)\); after calls, zero at \(256B+D\), then \(L_{16}(B\ll8)\) at \(256B\) |

Here \(D\) is the applicable dependency result, not a fixed shared offset. The third group’s masked-and-shifted value retains the low 16 bits of \(((B\mathbin{\&}\text{0x3fffffff})\gg20)\ll15\).

Under 32-bit bit-vector arithmetic, these bases have zero low 16 bits, making several narrowed shifted values zero. That does not make their stores optional.

After the sixth group, additional halfword stores use:

- A destination formed from the base masked to 24 bits and shifted right by eight, and its doubled numeric form.
- The original base and its doubled numeric form, with repeated writes.
- The unsigned upper 16 bits of the base, scaled alternately by \(2^{23}\) and \(2^{22}\), twice each.

Subsequently, explicitly zero-derived operands produce twelve consecutive halfword zero stores at numeric address zero under the literal represented arithmetic. No null check is displayed.

Further call chains provide one primary address and four secondary addresses. Halfword zeros are written at their doubled numeric addresses and then their base addresses. The first three secondary-address groups repeat that pair; the fourth performs it once. No allocation or ownership meaning follows from these results.

### Byte selectors and word state

The later region repeatedly reads unsigned bytes and uses their values as absolute-address selectors. An explicit unsigned-byte selector \(s\) produces a byte destination \(s+17\), between numeric addresses 17 and 272 inclusive.

This bound does not automatically apply to a value read from a global of unknown declaration.

The byte activity includes:

- Low-byte stores from shifted dependency results.
- Low-byte stores from explicit 32-bit memory reads.
- Zero stores separated from earlier stores by calls.
- Stores of low bytes from unsigned right-shift results.
- A byte store at a computed base plus 28.
- Paired stores at offsets 17 and 1 from one base, in that order.
- A store of 8 and, after intervening calls, a store of 5 at offset 17 from a dependency-derived base.

Common word destinations include four times an operand plus 20, sixteen times an operand plus 20, and other scaled forms. Explicit word sources include computed bases plus four and computed addresses plus 20.

Some address operands advance by eight. Others are replaced with dependency results, high portions of represented 64-bit results, shifted values, or byte selectors. These shapes do not establish a uniform traversal or common structure layout.

Each selector read remains a separate observation. Calls can change the selector source between reads, so later destinations need not match earlier destinations.

When a store depends on both a word-source read and a selector read within one represented expression, both must supply the store. Their mutual machine-level evaluation order is not resolved by that expression alone. Separately represented reads and stores retain their displayed sequencing.

### Later global effects and the address-68 distinction

A separate state global first receives an explicitly zero-derived expression and is later assigned zero again. Its value is subsequently consumed through signed and unsigned 32-bit operands.

Those operand conversions establish the widths of the receiving operands, not the global’s storage declaration. Calls and potentially aliased stores intervene, so later reads cannot assume the earlier zero assignment remains effective.

A selector global also supplies byte destinations. Its storage width, signedness, range, overlap, and relationship to other globals are **documented_only**.

The body directly references another global whose label associates it with numeric address 68. Its value is passed to unresolved dependencies and is later assigned into an explicit 32-bit memory destination. These uses establish value propagation, but **do not establish the direct global read width or signedness**. There is no supplied declaration or explicit source-width dereference for those direct references. They are not embedded constant values, and separate references must not be assumed equal across intervening calls.

A later access is materially different: it explicitly reads a **32-bit word** at a computed numeric address formed by adding 68 to a retained masked-and-shifted unsigned operand, then stores that word into another explicit 32-bit destination. The offset is \((R\mathbin{\&}\text{0x3fffffff})\gg20\), where \(R\) is the applicable unsigned 32-bit dependency result. The offset ranges from 0 to 1023, so the computed source address ranges from 68 to 1091. No alignment check is shown.

Even when that offset is zero, the explicit word dereference does not retroactively establish the width of the separate direct global references.

Another global receives an unsigned 32-bit dependency result shifted right by 18. The expression before assignment ranges from 0 to 16383 inclusive. The destination’s storage width, signedness, assignment conversion, and stored numeric value remain **documented_only**.

### Terminal loop

Before loop entry, a dependency-derived 32-bit result is shifted left by two. The body reads an unsigned byte at numeric address 1 and stores the low byte of the shifted result at the selector plus 17.

The shifted result initializes both the leading call operand and a saved unsigned value.

Each iteration contains:

- Five indirect calls, with the leading call receiving the current shifted result and the previously retained selector shifted left by 18.
- A fresh unsigned-byte read at numeric address 1.
- A byte store at that fresh selector plus 17.
- Five more indirect calls, whose leading argument is the first group’s final result shifted left by two.
- Formation of the next leading operand from the second group’s final result shifted left by two.

The loop store writes \(L_8(S\gg22)\), where \(S\) is the saved unsigned value. Initially, \(S\) is the pre-loop shifted result. At the end of the first iteration, the body explicitly replaces it with zero. All subsequent loop stores therefore write zero, assuming continued normal execution.

The selector is still reread, both five-call groups still execute, and each byte store still occurs. No exit condition is represented.

## Side effects

Established direct effects include repeated mixed-width memory accesses, global reads and assignments, low-address accesses, and indefinite dependency interaction after loop entry.

No explicit allocation, release, ownership transfer, or restoration is established. A dependency-returned address must not be presumed newly allocated, caller-owned, or releasable.

Effects are not transactional. A completed prefix may remain visible after a later fault or dependency non-return.

No synchronization, preservation contract, or complete affected-state set establishes thread safety or reentrancy. Repeated stores cannot be collapsed merely because their represented values match.

## Dependencies

F-cd29baf6eb98 is the only supplied opaque function identity. The supplied map identifies no outgoing dependency. Outgoing function IDs are therefore **documented_only**; inventing substitute identities would imply unsupported mapping.

Established call-site requirements include consuming represented numeric operands, addresses, zeros, and earlier results, and supplying primary or secondary values later used by this function.

For outgoing dependencies, the following remain unresolved:

- Complete argument lists and calling conventions.
- Return representation and secondary-result validity.
- Memory and global preservation.
- Allocation, release, and ownership effects.
- Error signaling and normal-return behavior.

No displayed argument list is a guarantee of purity or absence of hidden inputs.

## Acceptance examples

These are conditional static consequences, not runtime observations.

1. **Opening order.** With \(P=4096\), \(V=\text{0x1234}\), and \(H=3\), assuming valid accesses and normally returning opening calls, the first direct stores write halfword \(\text{0x1234}\) at 8192 and halfword 96 at 4096. The eight pairs then target 524288 and 262144 in the specified order.

2. **Halfword narrowing.** With \(H=2048\), multiplication by 32 yields 65536. The corresponding halfword pattern is zero, not a saturated maximum.

3. **Unsigned selector boundary.** An explicit unsigned-byte selector of 255 selects numeric destination 272. Sign-extending that byte and selecting address 16 changes behavior.

4. **Selector mutation.** If successive selector reads yield 7 and 9, their destinations are 24 and 26. Retaining the earlier selector across the later read is not equivalent.

5. **Global mutation after clearing.** If a dependency changes the separately cleared state global before a later read, subsequent arithmetic consumes that later value with the represented conversion. Neither persistent zero nor 32-bit global storage may be required.

6. **Direct global versus explicit word read.** An acceptance criterion requiring a four-byte direct read from the global labeled at 68 is unsupported. In contrast, if the later computed offset is four, the explicit source access is a 32-bit read at numeric address 72. Even an offset of zero establishes only that explicit dereference’s width.

7. **Expression bound, not storage guarantee.** An unsigned dependency result of \(\text{0xffffffff}\), shifted right by 18, yields 16383 before global assignment. Requiring the destination global to retain numeric 16383 needs its missing declaration and conversion rules.

8. **Loop transition.** Under compatible 32-bit arithmetic, a saved pre-loop shifted value of \(\text{0x02c00000}\) produces first-loop byte value 11. Subsequent loop stores write zero while selector rereads and both call groups continue.

9. **Faulting destination.** If a reached address is inaccessible, no graceful error return or reversal of earlier writes is established.

## Uncertainties

The following remain **documented_only**:

- Actual entry convention, hidden inputs, and dependency identities.
- Dependency signatures, secondary results, preservation, ownership, and errors.
- Global declarations, storage widths, signedness, overlap, and assignment conversions.
- In particular, the width and signedness of direct references to the global labeled at numeric address 68.
- The stored numeric value of the unsigned-result destination global.
- Address mapping, alignment, byte order, volatility, atomicity, and concurrency semantics.
- Overflow and signed-shift behavior in address calculations.
- Meaning and validity of low-address accesses.
- Omitted behavior and higher-level purpose.

These limits prohibit treating the body as a safe portable four-argument API. They do not authorize removing accesses, inventing validation, assuming dependency preservation, or replacing indefinite execution with a return.

## Evidence

This contract is based on the supplied static body. The previous draft and reviewer feedback are not independent evidence.

Explicit access annotations support byte, halfword, and word widths where present. They support the opening store sequence, scaled-address clearing, dependency-result propagation, selector-based destinations, repeated global assignments, and unconditional terminal loop.

The direct references to the global labeled at 68 lack a supplied declaration or explicit source-width cast. Their argument and destination contexts do not resolve their read width or signedness. The later computed-address dereference explicitly establishes a separate 32-bit source access.

Supplied notices describe omitted unreachable regions and overlapping global symbols. They limit completeness without establishing omitted behavior or a definitive storage layout.

No dependency inspection, runtime execution, or runtime tests have been performed. Acceptance examples are conditional arithmetic and sequencing consequences, not observed execution results.
