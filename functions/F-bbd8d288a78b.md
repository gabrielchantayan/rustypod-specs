<!-- Trusted provenance: F-bbd8d288a78b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bbd8d288a78b

## Purpose

F-bbd8d288a78b performs a stateful sequence of indirect calls, byte-selector operations, transformed-address word accesses, a software breakpoint, conditional updates, and loops.

The supplied static representation establishes an ordered memory-and-control-flow contract, not an application-level service. It does not establish allocation, queue management, decoding, or device initialization.

No normal return is visible. If execution continues beyond the breakpoint and subsequent operations complete, a condition-controlled loop precedes an unconditional loop. The former may prevent the latter from being reached.

## Interface

### Explicit and implicit inputs

The explicit argument is one unsigned 32-bit **input word**. No explicit result delivery or normal return is represented.

Additional execution inputs include:

- An incoming address for the first selector read.
- An incoming unsigned 32-bit word supplying initial byte values.
- Incoming control state determining the first indirect-call target.
- Primary, secondary, and paired results from unresolved calls.
- An implicit overflow condition controlling the condition-controlled loop.
- A global word read before entry into the unconditional loop.
- Memory contents at all subsequently derived addresses.

The original entry convention and initialization requirements are unknown. The explicit argument alone cannot determine behavior.

### Widths and access notation

A **selector operation at base B with value V** consists of an unsigned byte read at B + 1, followed by a byte write at the address equal to that byte plus 0x11. The stored value is the low eight bits of V. Its destination is therefore between 0x11 and 0x110 inclusive, not B + 0x11.

A **word access** reads or writes 32 bits. Field offsets such as 0x14, 0x24, and 0x74 denote observed address displacements, not verified object layouts.

Paired results are represented as two 32-bit components carried together in a 64-bit quantity. The lower and upper components have distinct uses.

The arithmetic deductions below use a **32-bit wrapping interpretation**: multiplication and left shifts retain the low 32 bits, and unsigned right shifts introduce zeros. This interpretation supports the stated constants and branch examples. Exact instruction-level behavior for signed-looking overflow and shifts remains documented_only.

## Behavior

### Entry, breakpoint, and construction

The first data-memory operation reads the selector at the incoming address + 1. It then writes the low byte of the incoming implicit word through that selector.

The input word is scaled by 2²⁸. Five indirect calls occur before a selector operation at that scaled base writes the low byte of the implicit word shifted right by 22. The first call target depends on incoming control state; subsequent targets are fixed-derived.

A further five-call sequence begins by passing four times the preceding sequence’s final primary result. A software breakpoint with immediate value 8 follows. There is no represented local recovery or error conversion.

If execution continues, the selector at the input-derived 2²⁸-scaled base is read again and zero is written through it. The previous selector is not reused.

The next call sequence begins with four explicit words: the input scaled by 2¹⁰, four times a preceding primary result, 64 times that result, and four times that result again. A subsequent selector operation at the input scaled by 2¹⁰ stores input bits 12–19.

Later calls supply a **construction result**. Four times that result forms the **constructed base**. Without an intervening call:

1. The constructed base receives the construction result shifted left by 13.
2. Constructed base + 4 receives an earlier retained result shifted left by eight.
3. Sixteen times the construction result + 0x14 receives that same shifted value.

The **adjacent base** is constructed base + 8. Both bases remain explicit retained values across later calls. Their construction does not establish allocation, object size, validity, or ownership.

### Word fields and dependent accesses

The following phase interleaves calls and word effects:

- Twice the adjacent base is stored at the construction result scaled by 2¹⁰, plus 0x14.
- A fresh result-derived field at sixteen times that result + 0x14 first receives four times the result, then receives twice the adjacent base after intervening calls.
- Another fresh result produces a retained four-times value, stored first at sixteen times its originating result + 0x14 and later at the retained value + 0x14.

A secondary call result scaled by 2¹¹ supplies a base. Its offset 0x24 receives the constructed base; its offset 0x74 is then read. After calls, offset 0x24 of the reached base receives the adjacent base. A word at the reached base’s offset 0x74 is read for another call.

A paired result then causes a store at sixteen times its lower component + 0x14, using its upper component shifted left by 11. Four times the lower component is retained and later stored at four times another result + 0x14.

Another secondary result supplies both a 2¹²-scaled base and a 2¹⁴-scaled destination. The destination + 0x14 receives the former base. The former base + 0x14 is read and doubled. After calls, the destination is overwritten with the adjacent base shifted left by 25.

Further groups initialize result-derived fields with four times their originating result and overwrite them after calls. Replacement values include shifts by 4, 6, and 7, and the retained doubled memory value scaled again by four. Some call arguments use a separate read at four times a result + 0x14, doubled; this read is not interchangeable with a store at sixteen times that result + 0x14.

One four-argument call receives two equal values formed by shifting a paired result’s lower component left by seven, that component shifted left by 29, and the upper component shifted left by 12. Another call receives two equal shift-by-six values and a doubled memory-derived argument.

Repeated stores remain distinct observable effects when separated by dependencies.

### Selector transformations and conditional paths

The next phase includes selector operations storing:

- The low byte of four times a fresh unsigned result.
- Bits 20–27 of that result.
- Zero, using a selector at another result scaled by 2¹⁴.
- A retained selector shifted left by three, truncated to a byte.
- Zero, using a fresh selector read at address 1.

Further selectors derive from retained bytes and fixed arithmetic. Under the wrapping interpretation, notable retained values are 0x632C0000 and 0x32C00000; later bases include 0x2C000000 and 0xB1956000. The latter base supplies a selector for a 0x2C byte write and, after calls and a fresh selector read, a zero write.

A fresh result scaled by four is tested for zero:

- Nonzero: it replaces the retained candidate word; another retained value becomes 0xB0000000.
- Zero: the candidate remains 0x632C0000; the other retained value remains zero.

The scaled word is tested, not the original result. Under wrapping arithmetic, a nonzero original result can take the zero branch.

After calls, a selector operation at base 0x2C000000 stores the low byte of that other value shifted right by 22: 0xC0 on the nonzero branch, zero otherwise.

A second scaled-by-four zero test controls additional effects. On its nonzero branch, the scaled result is stored at sixteen times its originating result + 0x14 and becomes the retained candidate. Additional calls occur; the candidate is stored at four times another result + 0x14; and a paired result is obtained. On the zero branch, these stores and calls are omitted and the paired value for the common continuation is zero.

### Lookup preparation and condition-controlled loop

A later result is shifted left by 29 and retained. Under wrapping arithmetic, preceding repeated shifts have produced zero, which is stored at base 0x2C000000 + 0x24. The word at that base + 0x74 is read. After calls, the reached base’s offset 0x24 receives the candidate, and its offset 0x74 is read for another call.

Further fields receive the retained shift-by-29 value, including two stores to the same field separated by calls. Other effects include a shift-by-30 store.

A two-stage lookup follows. First, a word is read at four times a fresh result + 0x14. After calls and another store, a second word is read at the first word shifted right by 22, plus 0x14. The second word’s low byte is written through a selector. Its unsigned shift right by 22 seeds the condition-controlled loop.

That loop executes at least once. Each iteration includes calls and three selector operations at one retained base:

1. Store the low byte of the retained lookup-derived value.
2. After calls, re-read the selector and store zero.
3. After further calls, re-read the selector and store zero again.

The lookup-derived value is explicitly cleared at each iteration’s end. Only the first iteration can use its original nonzero value.

Continuation depends on the implicit overflow condition. No reliable update tying that condition to a particular operation is established, so neither a bound nor termination is guaranteed.

If the loop exits, four times its final primary result is stored at 2¹² times the selector sampled for the **first selector operation of the final iteration**, plus 0x14. The later two selector reads do not replace that retained selector. The global word is then read once.

### Unconditional loop: entry and carried state

Additional calls precede the unconditional loop. Its explicitly retained data state has these roles:

| Role | First iteration | Subsequent iterations |
|---|---|---|
| Opening-store base | Four times a fresh pre-entry result | Final selector byte sampled in the preceding iteration |
| Opening-store value | Four times the condition-controlled loop’s final result | Four times a saved late primary result from the preceding iteration |
| Opening-lookup seed | The previously read global word | Zero |
| Opening selector base | A retained base formed earlier as sixteen times a result | The preceding iteration’s direct-byte-store base |
| Opening call argument | Four times the fresh pre-entry result | A separate late result scaled by four |
| Retained late-call input | Zero | The saved late primary result, unscaled |

The opening call argument and opening-store base are equal only on first entry; later iterations obtain them from different sources.

Each iteration begins with a 32-bit store at the opening-store base + 0x14. **Only after that store**, with no intervening dependency call, it reads a 32-bit word at the opening-lookup seed shifted right by 22, plus 0x14.

Consequently:

- The global word seeds only the first opening lookup.
- Every subsequent opening lookup reads address 0x14.
- Every subsequent opening store targets the retained selector byte + 0x14, in the inclusive range 0x14–0x113.
- A retained selector of zero makes that store target address 0x14 itself, immediately before the lookup at that address.

This is a definite access-order and aliasing possibility. It does not require dependencies to preserve memory between iterations.

### Unconditional loop: remaining observable phases

After the opening lookup, calls produce a paired result. Four times its lower component is retained; the opening selector base supplies a selector for a write of lookup bits 22–29. Calls consume the upper component and other transformed arguments. A subsequent selector operation at the same base writes zero.

The middle of the iteration includes:

- Calls with duplicated scaled arguments.
- A word store at the retained lower-component-derived value scaled by 2¹², plus 0x14, followed after calls by a store of the same value at four times another result + 0x14.
- A paired-result phase with a selector write using bits 20–27 of a retained scaled value.
- Zero selector writes at a base derived by scaling a result by 2³⁰ and at another result-derived base, separated by calls.
- A call receiving the retained late-call input shifted left by 28; that input is zero on first entry.
- Further 2¹²-scaled word stores, four-times-result word stores, byte extractions, paired-result calls, and a four-argument call with two equal scaled arguments.
- Result-derived field initialization and calls receiving three equal arguments.

Later, a fresh result scaled by 2³⁰ becomes the **direct-byte-store base**. Under wrapping arithmetic it is one of 0, 0x40000000, 0x80000000, or 0xC0000000.

Two pairs of direct byte stores occur, separated by calls. Each pair writes zero first at this base + 0x11, then at this base + 1. These are not selector operations.

After further calls, a fresh result scaled by four becomes the **next opening call argument**. A result-derived word field receives an earlier result shifted left by 31. A lookup then reads a word at bits 20–29 of a retained unsigned result, interpreted as an unscaled offset, plus 0x14.

Calls consume the next opening call argument and produce the **saved late primary result**. Later calls consume the lookup word’s shift-right-by-22 value shifted left by 28. A word at four times another result + 0x14 is explicitly cleared.

Near the end, another unsigned result supplies two selector values at the direct-byte-store base: first its scaled-by-four low byte, then, after calls and a fresh selector read, its bits 20–27. The selector byte sampled for the second write is retained as the **next opening-store base**.

Further calls still occur after that sample. They may modify memory, including the selector location. Nevertheless, the already sampled byte determines the next opening-store address; it is not re-read for that store.

Finally, the opening-lookup seed is explicitly set to zero and the next opening-store value becomes four times the saved late primary result. Execution repeats without an exit condition. The direct-byte-store base becomes the next opening selector base.

## Side effects

Selector operations impose a byte-read-before-byte-write order. Word accesses are 32 bits wide; byte writes retain only eight bits. Endianness, alignment requirements, atomicity, and synchronization are not established.

Dependencies may modify memory, globals, flags, or resource ownership. Explicitly retained values in the representation do not imply that pointed-to memory remains unchanged.

In particular, the two direct writes to a selector location do not establish that its later sampled value is zero: intervening dependencies may alter it. Likewise, the one-time global read is not repeated merely because dependencies might change the global.

No explicit allocation, release, rollback, bounds validation, alignment validation, or error-status return is visible. Ownership of all reached storage remains unknown. Earlier effects may remain if a later operation faults, a dependency fails to return, or the breakpoint stops execution.

## Dependencies

Only F-bbd8d288a78b has an established identity. These opaque IDs classify unresolved dependencies; grouping sites does not establish shared callees.

| Opaque ID | Established role |
|---|---|
| F-unknown-001 | Initial indirect call selected using incoming control state. |
| F-unknown-002 | Ordinary indirect-call sites with varying explicit arguments and result uses. |
| F-unknown-003 | Alternate-target indirect-call sites interspersed with ordinary sites. |
| F-unknown-004 | Software breakpoint operation carrying immediate value 8. |

No-argument displays do not prove a zero-argument calling convention. Primary, secondary, and paired results affect subsequent behavior. Callee identities, preservation rules, ownership effects, and failure behavior remain unresolved.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Selector destination:** If the initial selector is 0xFF and the implicit word ends in 0xAB, the first byte write stores 0xAB at address 0x110.

2. **Input extraction:** An input of 0x000AB000 supplies byte 0xAB to the input-derived selector operation following the four-argument sequence, if reached.

3. **Fresh reads:** If a dependency changes a selector, the next selector operation uses the newly read byte, not the earlier destination.

4. **Breakpoint stop:** If breakpoint 8 stops execution permanently, later effects are not reached; preceding effects have already occurred.

5. **Scaled-zero branch:** Under wrapping arithmetic, 0x40000000 scaled by four is zero and takes a scaled-zero branch.

6. **Conditional byte:** Under that interpretation, the first nonzero scaled-result branch supplies 0xC0 to its associated selector write; the zero branch supplies zero.

7. **Condition-controlled persistence:** If the overflow condition remains nonzero, the global read and unconditional loop may never be reached.

8. **One-time global seed:** If the global read yields 0x00800000, the first opening lookup targets 0x16. Subsequent opening lookups target 0x14 because the seed is cleared.

9. **Opening alias:** If an iteration’s final sampled selector is zero, the next iteration stores its carried word at 0x14, then reads 0x14. Under ordinary successful memory semantics, absent an intervening external modification, that read observes the stored word.

10. **Retained byte versus memory:** If the final sampled selector is 0x7F, the next opening store targets 0x93 even if a subsequent dependency changes the selector location. The opening lookup still targets 0x14.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and intended reachability.
- True calling convention and implicit entry-state requirements.
- Exact dependency targets, signatures, clobbers, ownership, and failure behavior.
- Whether paired results are genuine 64-bit values or grouped machine-register outputs.
- Instruction-level arithmetic where signed-looking operations overflow.
- Memory mapping, endianness, alignment, and access-fault behavior.
- Source and evolution of the overflow condition.
- Breakpoint disposition and possible continuation.
- Meaning and ownership of the global word and reached storage.

Inferred intent is limited to an apparent use of repeated call sequences and transformed addresses. No object model or resource-management purpose is established.

The unconditional loop’s zeroed lookup seed, retained final selector, opening access order, and corresponding alias possibility are established by the represented assignments and accesses; they are not unresolved callee-preservation assumptions.

## Evidence

Evidence consists solely of the supplied static representation: declared widths, access expressions, explicit assignments, indirect calls, breakpoint operation, branches, and loops. Comments and prior documents are not independent proof.

The loop-state conclusions follow from explicit value retention and clearing. Memory values across intervening dependencies remain unconstrained.

No implementation access, instruction inspection, runtime execution, or runtime tests have been performed. Acceptance examples are deductions conditional on their stated assumptions. No snapshot hash or independently verified provenance is asserted.
