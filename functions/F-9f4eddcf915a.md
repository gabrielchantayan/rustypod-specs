<!-- Trusted provenance: F-9f4eddcf915a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9f4eddcf915a

## Purpose

F-9f4eddcf915a describes a sequence of byte accesses, 32-bit word accesses, indirect dependency invocations, breakpoint 8, conditional state selection, a post-tested loop, and an unconditional outer loop.

No application-level purpose is established. Repeated field offsets suggest structured state manipulation, but do not establish object types, device operations, allocation, or a protocol.

This contract distinguishes relationships established by the supplied static representation from arithmetic interpretations and unavailable dependency behavior. Access order below means order in the displayed body, not guaranteed visibility to an external observer. No runtime tests have been performed.

## Interface

### Entry state

The displayed interface has no explicit parameters. Required implicit inputs include:

- An unsigned 32-bit **principal input**.
- An unsigned 32-bit **data input**.
- An address-bearing **entry base**.
- **Entry link state**, which determines the first indirect target.
- An **entry overflow condition**, tested by the post-tested loop.
- Existing memory at selector, calculated word, and global locations.

Dependencies provide primary 32-bit results, secondary machine results, and apparent 64-bit results. An apparent 64-bit result is described as a **low word** and **high word**, each 32 bits. The actual calling convention, hidden inputs, and sufficient entry preparation are unknown.

### Results and continuation

No normal return path is displayed. Reaching the outer loop is not successful completion; that loop has no displayed exit. Potential observable behavior includes memory accesses, dependency invocations, breakpoint handling, faults, and nonlocal dependency effects.

Continuation requires appropriate memory mappings, permissible accesses, valid indirect targets, dependencies that return when needed, and resumption after breakpoint 8. The body does not visibly enforce these requirements or provide an error result.

### Width and notation

A **selector output through a base** consists of an unsigned byte read at base plus one, followed by a byte store at the selector’s numerical value plus 0x11. The store address is not relative to the base. Unless explicitly captured, each selector output reads its selector afresh.

Byte stores retain eight low bits. Displayed word reads, word stores, and pointer-like stores occupy 32 bits.

For arithmetic descriptions and numerical examples, scaling, addition, and left shifts use a **32-bit bit-vector interpretation**, retaining the low 32 bits. Unsigned right shifts insert zeros. This interpretation does not resolve executable semantics where the recovered representation uses overflowing signed arithmetic.

A **chain** means exactly five ordered indirect calls. Stated arguments belong to the first call; the remaining four have no displayed arguments. The chain’s result is the fifth call’s result. “No displayed arguments” does not exclude hidden machine inputs.

For two-call sequences described below, only the first call has the stated arguments; the second has no displayed arguments and supplies any identified result. Dependency calls may independently read or modify memory.

## Behavior

### Entry and anchor construction

The first displayed memory operation is selector output through the entry base of the data input’s low byte.

An argumentless chain begins at a target formed from entry link state plus 0xFFE. Its result is the **entry result**. Selector output through principal input multiplied by 2²⁸ then writes the data input shifted unsigned-right by 22.

A chain receiving four times the entry result supplies the **breakpoint result**. Breakpoint 8 follows. If execution resumes, a fresh selector output through the same base writes zero.

The next chain receives, in order: principal input multiplied by 0x400; four times the breakpoint result; breakpoint result shifted left by six; and four times the breakpoint result. Selector output through principal input multiplied by 0x400 then writes the principal input masked to 22 bits and shifted unsigned-right by 12.

A chain receiving four times the preceding result supplies the **anchor result**. Define the **initial anchor** as four times that result, and the **adjacent anchor** as initial anchor plus eight. The following word stores occur in order:

| Destination | Stored value |
|---|---|
| Initial anchor | Anchor result shifted left by 13 |
| Initial anchor plus four | Breakpoint result shifted left by eight |
| Sixteen times anchor result plus 0x14 | Breakpoint result shifted left by eight |

A chain receiving initial anchor follows. Before a chain receiving four times its result, twice adjacent anchor is stored at anchor result multiplied by 0x400, plus 0x14.

The latter chain supplies a **field result**. Four times field result is stored at sixteen times field result plus 0x14. A chain receiving four times initial anchor intervenes before that same destination is overwritten with twice adjacent anchor.

A chain receiving four times the intervening result supplies another result. Four times this new result is stored at sixteen times it plus 0x14. A chain receives the scaled value; afterward, that retained scaled value is also stored at its own numerical address plus 0x14. Another chain receives four times the latest result.

A secondary result from this last chain determines a **link base**, equal to the secondary result multiplied by 0x800. The body stores initial anchor at link base plus 0x24, then captures the word at link base plus 0x74.

A chain receives adjacent anchor shifted left by 25 and four times initial anchor. Using the captured word as a base, the body then stores adjacent anchor at offset 0x24. A fresh read at offset 0x74 supplies the next chain’s argument.

### Secondary results and field replacement

That chain supplies an apparent two-word result. Its high word shifted left by 11 is stored at sixteen times its low word plus 0x14. A chain receiving four times the low word follows. Four times the earlier low word is stored at four times this chain’s result plus 0x14.

A chain receiving four times the new result supplies a secondary machine result. Its associated sequence is:

- Store secondary result multiplied by 0x1000 at secondary result multiplied by 0x4000, plus 0x14.
- Read at secondary result multiplied by 0x1000, plus 0x14, retaining twice that word.
- Execute a chain receiving secondary result multiplied by 0x1000.
- Overwrite the first destination with adjacent anchor shifted left by 25.
- Execute a chain receiving four times the preceding chain’s result.

Four field-replacement groups follow. Each initially stores four times its incoming result at sixteen times that result plus 0x14. For the two-word third group, “result” in this address relationship means its low word.

| Group | Replacement-chain arguments, in order | Value subsequently stored at the initial destination |
|---|---|---|
| First | Incoming result shifted left by 29; four times retained doubled word; twice a fresh word read at four times incoming result plus 0x14 | Four times retained doubled word |
| Second | Incoming result shifted left by four; incoming result shifted left by 29; twice a fresh word read at four times incoming result plus 0x14 | Incoming result shifted left by four |
| Third | Low word shifted left by seven, repeated twice; low word shifted left by 29; high word shifted left by 12 | Low word shifted left by seven |
| Fourth | Incoming result shifted left by six, repeated twice; twice a fresh word read at four times incoming result plus 0x14 | Incoming result shifted left by six |

Each argument read follows the group’s initial store. The replacement chain separates that store from its overwrite. After each overwrite, a chain receiving four times the replacement-chain result supplies the next incoming result.

### Selector preparation and branches

The unsigned result following the fourth group is the **selector preparation result**. Selector output through adjacent anchor shifted left by 25 writes four times this result. A chain receives that scaled value. Selector output through the scaled value then writes the original result masked with 0x3FFFFFFF and shifted unsigned-right by 20.

A chain receiving four times the latest result supplies another result. The body retains four times it, captures the selector at result multiplied by 0x4000, plus one, and writes zero at captured selector plus 0x11.

A chain receiving zero follows. Selector output through base zero writes the captured selector masked to seven bits and shifted left by three. After a chain receiving four times its result, a fresh selector read at numerical address one directs a zero store. This new selector shifted left by 25 becomes the next selector base.

A chain receiving the retained scaled result shifted left by ten precedes output through that base of the retained value masked to 22 bits and shifted unsigned-right by 12. Another chain receiving four times the latest result precedes a fresh zero output through the same base.

Under the stated arithmetic interpretation, subsequent code-location-derived arithmetic supplies:

| Role | Value |
|---|---|
| Next selector base | 0x0B196000 |
| Fallback selected value | 0x632C0000 |
| Later field and selector base | 0x2C000000 |
| Later value stored at that field base plus 0x24 | Zero |

A chain receiving 0x0B196000 precedes selector output through that base of byte 0x2C. A chain receiving four times its result follows. **Four times this latter chain’s result**, not the unscaled result, controls the first branch:

- Nonzero: use the tested scaled value as the **selected value**, and select flag word 0xB0000000.
- Zero: retain the fallback selected value and select flag word zero.

Both paths perform a fresh zero selector output through 0x0B196000.

Four individual calls follow: one receiving the tested value; an argumentless call producing a result; a call receiving that result; and an argumentless call. A chain receiving zero follows. Selector output through 0x2C000000 writes the flag shifted unsigned-right by 22, yielding byte 0xC0 or zero.

A chain receiving four times the latest result supplies the second branch operand, again scaled by four:

- Zero: skip the conditional stores and calls; retain an apparent two-word zero result.
- Nonzero: store the scaled operand at sixteen times its unscaled result plus 0x14 and make it the selected value. Execute a chain receiving 0x5800, store selected value at four times its result plus 0x14, and invoke an individual call with that destination base excluding 0x14. This call supplies an apparent two-word result.

An individual call receives both result words on either path; its target depends on the path. Three more individual calls follow. The last result shifted left by 29 becomes the **retained field word**.

### Propagation toward the post-tested loop

The body stores zero at 0x2C000024 and captures the word at 0x2C000074. An individual call receives the captured word and retained field word. A second individual call produces a result supplied to a chain.

Using the captured word as a base, the body stores selected value at offset 0x24. A fresh offset-0x74 read starts another chain. Subsequent propagation has these distinct relationships:

- Retained field word is stored at sixteen times the new result plus 0x14. A chain receiving four times that result intervenes before the identical store is repeated.
- A chain receiving four times the latest result supplies a new result. Four times it is stored at sixteen times it plus 0x14. After a chain receiving that scaled value, the original result shifted left by 30 is stored at **sixty-four times** the original result plus 0x14.
- A chain receiving four times the latest result supplies the **selector-source result**. Four times it is stored at sixteen times it plus 0x14. A chain receiving the earlier scaled field result shifted left by 28 intervenes before the retained scaled selector-source result is also stored at its own numerical address plus 0x14.
- A chain receiving four times the latest result supplies the **read-source result**. Four times it is stored at sixteen times it plus 0x14, then the word at four times it plus 0x14 is captured.
- A chain receives four times read-source result three times, followed by read-source result shifted left by 30. At four times this chain’s result plus 0x14, the body stores four times read-source result.
- The **final read word** is read at the previously captured word shifted unsigned-right by 22, plus 0x14.

A chain receiving four times the latest result precedes selector output through sixteen times selector-source result of final read word’s low byte.

Exactly six individual calls separate this output from the loop boundary: a call receiving selector-source result shifted left by 16 and final read word shifted left by one; an argumentless result-producing call; a call forwarding that result; another argumentless result-producing call; a call forwarding its result; and a final argumentless call.

Final read word shifted unsigned-right by 22 supplies the first loop iteration’s byte source.

### Post-tested loop and global capture

The loop executes at least once, retaining sixteen times selector-source result as its selector base. Each iteration contains, in order:

1. Three individual calls, the third producing a result.
2. Selector capture and byte output of the carried byte source.
3. A chain receiving four times that result, then a fresh zero selector output.
4. An individual call receiving the captured selector, followed by an argumentless result-producing call.
5. A chain receiving that result, then another fresh zero selector output.
6. A chain receiving four times the latest result.

Four times the final chain result is retained for subsequent stores. Both the carried byte source and a separate carried dependency result become zero.

The displayed continuation condition is the unchanged entry overflow condition. A zero condition exits after one iteration; a nonzero condition repeats while execution continues. Actual processor-flag evolution remains unresolved.

On exit, the retained scaled result is stored at captured selector multiplied by 0x1000, plus 0x14. The body then captures a global word **once**, before additional dependencies.

Two calls begin with captured selector shifted left by 14. A chain receiving the retained scaled result shifted left by 28 follows. Four times its result initializes both the outer destination base and retained call argument.

### Unconditional outer loop

The first iteration carries the destination base and retained call argument just established; the post-tested loop’s final scaled result as stored value; the captured global as read-chain input; sixteen times selector-source result as selector base; and zero as separate dependency result.

Each iteration first stores the carried value at destination base plus 0x14, then reads a word at read-chain input shifted unsigned-right by 22, plus 0x14.

#### Early propagation

A chain receiving the retained call argument supplies two words. **First scale** is four times its low word. Selector output through the carried selector base writes the new read word shifted unsigned-right by 22.

Two calls begin with the high word. A chain receives their result and first scale shifted left by 28. A fresh zero selector output follows. Two successive chains receive, respectively, four times the latest result, then four times their predecessor’s result twice. **Second scale** is four times the latter result.

Second scale is stored at first scale multiplied by 0x1000, plus 0x14. A chain receiving first scale shifted left by 14 intervenes before second scale is stored at four times the new result plus 0x14. A chain receiving that destination base supplies two words; **third scale** is four times the low word.

Selector output through first scale multiplied by 0x4000 writes second scale masked with 0x3FFFFFFF and shifted unsigned-right by 20. Two calls begin with the high word. Five individual calls then forward their result, obtain a two-word result, consume both words, and make two argumentless calls. Selector output through third scale multiplied by 2²⁸ writes zero.

#### Middle propagation

A chain receiving four times the latest result supplies the **middle result**. **Middle scale** is four times it; **middle selector base** is four times third scale.

A zero selector output through middle selector base precedes two calls beginning with third scale shifted left by ten. A chain receives their result and the separately carried dependency result shifted left by 28. Another fresh zero output precedes a chain receiving four times the latest result.

The **middle word**, middle result shifted left by 14, is stored at middle scale multiplied by 0x1000, plus 0x14. Two calls begin with middle scale shifted left by 14. A chain receives middle word shifted left by 28 and a secondary machine result from those calls. Middle word is stored at four times the chain result plus 0x14. A chain receiving that destination base supplies a result whose four-times-scaled value is **next scale**.

Selector output through middle selector base writes middle word masked with 0x3FFFFFFF and shifted unsigned-right by 20. Two calls begin with middle result shifted left by 26. Five individual calls receive their result alongside next scale shifted left by 28, obtain a two-word result, consume both words, and make two argumentless calls. A fresh zero selector output follows.

A chain receiving four times the latest result supplies a result whose four-times-scaled value is the **propagated word**. It is stored at next scale multiplied by 0x1000, plus 0x14.

The next chain receives next scale multiplied by 0x400 twice, the unscaled result underlying next scale shifted left by 14, and propagated word. Propagated word is stored at four times its result plus 0x14. A chain receives that destination base.

#### Tail and carried-state transition

Two propagation groups follow. Each stores four times its incoming result at sixteen times that result plus 0x14; executes a chain receiving the scaled value three times; stores the scaled value at four times the chain result plus 0x14; and executes a chain receiving this latter destination base.

The second group’s initial result shifted left by 30 establishes the **direct-byte base**. Retain its destination-producing result and its final chain result, the **tail read-source**.

Zero is stored directly at direct-byte base plus 0x11, then plus one. Two calls begin with four times tail read-source; their result starts a chain. The same two direct zero stores repeat in the same order.

A chain receiving four times the latest result supplies the **tail field result**. At sixteen times it plus 0x14, the body stores the preserved second-group destination-producing result shifted left by 31. A word is then read at tail read-source masked with 0x3FFFFFFF and shifted unsigned-right by 20, plus 0x14.

Two calls begin with four times tail field result; the second supplies the **tail retained result**. A chain receives the new read word shifted unsigned-right by 22 and then left by 28. Zero is stored at four times its result plus 0x14. A chain receiving that destination base supplies the **final byte result**.

Selector output through direct-byte base writes four times final byte result. Two calls begin with that scaled value; their result starts a chain also receiving final byte result shifted left by 30. The selector at direct-byte base plus one is captured afresh, and final byte result masked with 0x3FFFFFFF and shifted unsigned-right by 20 is written at captured selector plus 0x11. A final chain receives four times the latest result.

The next iteration carries:

| State | Next value |
|---|---|
| Destination base | Captured selector |
| Stored value | Four times tail retained result |
| Retained call argument | Four times tail field result |
| Selector base | Direct-byte base |
| Separate dependency result | Tail retained result |
| Read-chain input | Zero |

Consequently, every later iteration begins with a store at the preceding captured selector plus 0x14, followed by a word read at numerical address 0x14. The body does not reload the global.

## Side effects

The displayed body contains no explicit rollback, validation, synchronization, or recovery. **Persistence and observer visibility of earlier writes remain unknown.** An intervening dependency may overwrite or reverse changes before a later fault or nonlocal exit; displayed ordering alone does not establish lasting state.

Selector-directed byte destinations range from 0x11 through 0x110. Direct byte stores are separate. Calculated locations may alias each other, selectors, or the global location.

No allocation, release, ownership transfer, object lifetime, or exclusive-access guarantee is established. Dependencies may affect memory, ownership, mappings, globals, or control flow.

## Dependencies

Only F-9f4eddcf915a has a supplied opaque identity. Individual indirect dependency identities and contracts remain **documented_only**; assigning additional function IDs would invent provenance.

Their invocation counts, order, displayed arguments, and consumed result portions are nevertheless part of this contract. Five-call chains, six-call pre-loop preparation, and three-call loop openings are distinct.

Targets predominantly use code-location-derived values plus 0xFFE. Other displayed displacements include 0xFEC, 0xFD8, 0xFC4, 0xF92, 0xFF6, and 0xF88. The first target depends on entry link state; one later target is branch-dependent.

No dependency is assumed to preserve globals, return normally, consume only displayed arguments, or own or release memory.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Selector addressing:** Selector 0x20 directs output to numerical address 0x31. Output value 0x1234 stores byte 0x34.
- **Fresh reads:** If a dependency changes a selector from 0x20 to 0x40, successive fresh outputs target 0x31 and 0x51.
- **Secondary scaling:** Secondary result one gives a store of 0x1000 at 0x4014, then a read at 0x1014. Read value three yields retained doubled value six.
- **Scaled branches:** Under the bit-vector interpretation, result 0x40000000 scaled by four is zero. Each branch using that scaled operand takes its zero path.
- **Flag output:** A nonzero first branch produces flag-output byte 0xC0; its zero path produces zero.
- **Call boundary:** After final read word’s low-byte output, all six preparation calls precede the loop’s three opening calls. Counting the sixth preparation call as a loop call is incorrect.
- **Global capture:** Captured global 0x01000000 gives first outer read address 0x18. A later dependency write to the global does not constitute a body reload.
- **Outer transition:** Tail selector 0x20 and tail retained result three give the next iteration a store of 12 at 0x34, followed by a read at 0x14.
- **Breakpoint:** Without resumption after breakpoint 8, later body operations are not required.
- **Loop behavior:** Literal zero entry overflow condition permits one post-tested iteration. Zero propagated data does not terminate the outer loop.
- **No persistence guarantee:** If a dependency overwrites an earlier store before exiting nonlocally, the earlier store’s displayed position does not require its value to remain present or externally visible.

## Uncertainties

- **documented_only — executable fidelity:** Supplied warnings identify an unreachable block and overlapping global symbols. Their executable implications are unverified.
- **documented_only — arithmetic:** Signed-overflow semantics and recovered-shift fidelity require instruction-level evidence.
- **documented_only — condition state:** The displayed overflow condition is not updated; actual processor-flag behavior is unresolved.
- **documented_only — invocation:** Hidden inputs, register preservation, secondary-result conventions, and valid entry preparation are unknown.
- **documented_only — memory:** Endianness, alignment, atomicity, volatility, mappings, concurrency, object bounds, write persistence, and observer visibility are unspecified.
- **documented_only — dependencies:** Bodies, memory effects, ownership effects, failure behavior, and nonlocal exits are unavailable.
- **Inferred intent:** Repeated offsets resemble structured state propagation. No domain interpretation is an acceptance requirement.

The displayed six-call boundary, single global capture, scaled branch operands, distinct address calculations, and explicit outer state transition are established static relationships, not inferred application intent.

## Evidence

Static inspection of the supplied representation establishes displayed access widths, selector indirection, arithmetic operands, call-relative ordering, breakpoint immediate 8, branch structure, loop boundaries, and carried-state assignments.

The body displays no rollback operation. This absence does not constrain unknown dependencies or establish persistence, reversibility, or external visibility of writes.

Comments, recovered types, and apparent signatures do not independently establish runtime semantics. No dependency bodies, instruction listing, memory map, or calling-convention specification were supplied. No runtime tests have been performed.
