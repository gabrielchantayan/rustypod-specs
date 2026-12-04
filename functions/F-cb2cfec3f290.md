<!-- Trusted provenance: F-cb2cfec3f290; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cb2cfec3f290

## Purpose

F-cb2cfec3f290 performs an ordered sequence of indirect calls, computed-address memory writes, and global-state updates, followed by an unconditional repeating call-and-write region. The supplied representation contains no normal return path.

Application-level purpose is **documented_only**. The clearing operations and repeated narrow writes may suggest initialization or low-level state manipulation, but they do not establish a device protocol, reset mechanism, object model, or supervisor operation.

This contract distinguishes:

- **Established static evidence:** explicit accesses, value dependencies, ordering, and control flow in the supplied representation.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** unresolved calling conventions, dependency semantics, memory-map properties, and execution details.

Every described operation is conditional on reaching it, earlier accesses succeeding, and earlier indirect calls returning.

## Interface

### Explicit inputs

| Argument position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the represented body. |
| Second | Opaque 32-bit value | No explicit use in the represented body. |
| Third | Pointer-like value used in 32-bit address calculations, nominally addressing signed 16-bit storage | Supplies numeric addresses and shifted call arguments. |
| Fourth | Opaque 16-bit value | Supplies opening halfword stores. |

The third argument does not establish an array interface. Its numeric representation is multiplied to obtain destinations, rather than merely advanced through adjacent elements.

Additional implicit inputs include an incoming control-address value, incoming 32-bit execution state, incoming signed 16-bit execution state, global values, dependency results, and secondary dependency output channels. The four explicit arguments therefore do not define a complete standalone invocation state.

### Neutral global labels

The following labels distinguish source-visible global accesses without assigning application semantics:

| Label | Established role |
|---|---|
| **Address-base global** | Evaluated three times before the initial global-derived clearing stores. |
| **Clear-state global** | Explicitly assigned zero repeatedly during the earlier prefix. |
| **Bookkeeping global** | Assigned zero, captured for a later shifted word store, subsequently zeroed again, and freshly read twice afterward. |
| **Selector global** | Read separately at three later points; its values supply direct destinations and downstream address calculations. |
| **Result-state global** | Receives an unsigned call result shifted right by 18. |

These labels do not establish disjoint storage. The supplied material warns of overlapping global descriptions. The address-base global has a represented 32-bit value; bookkeeping values are consumed as 32-bit quantities. Exact storage widths of other named locations are not uniformly established.

### Results, widths, and arithmetic

No result value is represented.

Visible memory accesses use 8-, 16-, and 32-bit quantities. Represented 64-bit dependency results are divided numerically into low and high 32-bit halves; no in-memory 64-bit layout follows from that division.

Arithmetic examples below use a **conditional 32-bit machine model**: address calculations retain their low 32 bits, and narrow stores retain the low 8 or 16 bits. This model supports useful bit-level consequences but does not resolve every represented signed shift or multiplication. Exact executable overflow semantics remain **documented_only**.

Endianness, alignment requirements, atomicity, and fault behavior are unresolved.

## Behavior

### Ordering requirements

Execution has a long straight-line prefix followed by an unconditional loop. Calls, repeated stores, fresh reads, and retained values are distinct observable events.

A later zero store does not erase the significance of an earlier nonzero store. Likewise, a previously captured global value is not interchangeable with a later read of that global. Dependencies may change globals or pointed-to storage; computed writes may alias them.

### Opening calls and argument-derived stores

Four indirect calls precede the first explicit memory write.

The first receives twice the third argument’s numeric representation and the incoming 32-bit execution-state value shifted left by four. The third receives twice the third argument’s numeric representation and the doubled value retained from before the first call. The intervening second call and following fourth call have no explicit arguments in the representation; this does not establish their complete machine-level interfaces.

Let \(P\) be the third argument’s numeric representation, \(V\) the fourth argument, and \(H\) the low 16 bits of the incoming signed 16-bit execution state shifted left by five.

The opening halfword writes are ordered as follows:

- Store \(V\) at \(2P\), then \(H\) at \(P\).
- Perform four pairs targeting \(128P\) first and \(64P\) second. Every first store supplies \(V\). The first pair’s second store supplies \(H\); the other three supply the low 16 bits of \(128P\).
- Perform four more pairs to the same destinations. Every first store supplies zero; every second store supplies the low 16 bits of \(128P\).

These are multiplied numeric addresses, not offsets from \(P\). No null, range, or alignment validation precedes them.

### Address-base global: three reads before clearing

After the argument-derived writes, the address-base global is evaluated **three separate times before the first clearing store**:

1. The first value is retained for four later destinations.
2. The second value is multiplied by 32, and that destination is retained separately.
3. The third value is multiplied by 64 to obtain the first clearing destination.

Calling these observed values \(a\), \(b\), and \(c\), the six ordered 16-bit zero stores target:

\[
64c,\quad 32b,\quad 2^{20}a,\quad 2^{19}a,\quad 2^{20}a,\quad 2^{19}a.
\]

There are no intervening calls or explicit stores among the three global evaluations. Nevertheless, the represented read/capture schedule is explicit: neither the times-32 destination nor the first destination is derived from the first retained value.

The clear-state global is then assigned zero. Further assignments of zero occur after intervening call groups, including before the call-derived halfword region, after that region, and after the literal-zero clearing region. These assignments do not establish any dependency-preservation guarantee.

### Call-derived addresses and halfword updates

The next region combines indirect calls, represented 64-bit results, retained narrow values, and halfword stores.

Low and high result halves are forwarded separately. Several high halves are shifted left by 16 to form address bases. Other arguments contain shifts by 2, 8, 16, 18, 19, 21, 25, or 28.

Recurring destination forms include:

- Twice a derived address.
- The derived address itself.
- The derived address plus its low 24 bits shifted right by 14.
- The derived address multiplied by 256.
- A returned numeric value added to that times-256 destination.

The first update group clears the doubled destination and the masked-offset destination, then writes narrowed shifted values to the doubled and original destinations. Later groups are not exact copies: they retain values from earlier groups, repeat some clears, and sometimes call dependencies before writing an additional returned-offset destination.

One halfword value is assembled by masking a retained 32-bit value to 30 bits, shifting right by 20, shifting left by 15, and retaining the low 16 bits. Other stores supply zero or narrowed address-derived values.

**Multiplication width matters.** If a pre-shift value is \(x\), and the derived address is

\[
A=(x\,2^{16})\bmod 2^{32},
\]

then

\[
256A=(x\,2^{24})\bmod 2^{32}.
\]

The product retains **the original lowest eight bits of \(x\)**, positioned in bits 24–31. It does not retain the original lowest eight bits of \(A\), which are already zero. For \(x=1\), \(A\) is `0x00010000`, and \(256A\) is `0x01000000`.

The low 16 bits of \(A\), \(A\) shifted left by eight, and \(A\) shifted left by ten are zero under this model. That makes some stored halfword values zero; it does not make their destinations zero or eliminate the accesses.

The region ends with additional paired halfword writes and clears, including destinations scaled from an extracted upper portion of a derived address.

### Literal-zero and secondary-output destinations

After further calls whose retained arithmetic operands are zero, the function performs **twelve consecutive 16-bit zero stores to numeric address zero** under the conditional arithmetic model.

This is a required accessibility condition for reaching subsequent regions, not an optional null-input case. There is no local recovery if these stores fail.

Later calls supply primary and secondary pointer-like outputs. Ordered zeroing groups comprise:

- Two halfword stores through one primary output: doubled address, then original address.
- Three secondary-output groups of four stores each: the doubled/original pair repeated.
- A fourth secondary-output group of two stores: doubled, then original.

The bookkeeping global is then assigned zero. No allocation or ownership meaning is established by these output channels.

### Byte-indirected updates and word fields

A substantial later region alternates call groups with byte and word accesses.

A recurring byte operation reads an **unsigned 8-bit selector**, zero-extends it, and stores at the selector’s numeric value plus 17. Such destinations range from 17 through 272 inclusive. The selector access is not a pointer-sized load.

Stored bytes include low portions of shifted call results, low portions of loaded words, high-bit extractions, and zero. Some later clears reread the selector after calls, so they may target a different destination from the preceding write.

Other established access forms include:

- 32-bit stores at computed bases plus 20.
- 32-bit reads at offsets 0, 4, and 20.
- Direct byte stores at offsets 1, 17, and 28.
- Addresses 12 bytes beyond word-oriented bases passed to dependencies.
- Scaling retained or returned values by powers of two.

These accesses do not establish a validated record layout.

Two direct byte stores update the same retained base-plus-17 destination first with 8 and later with 5, with calls between them. Elsewhere, equal bytes are written at base-plus-17 and then base-plus-1; there are two such paired-update groups.

The function separately reads a 32-bit quantity at numeric address 68 on multiple occasions. A later word read uses an extracted numeric value plus 68. These are reads of memory, not established constants.

### Bookkeeping and selector global read/capture schedule

The following dependencies are established static behavior, even though the effects of intervening calls are unknown.

**Earlier selector capture.** During the long byte-update region, the selector global is read and retained. A zero byte is written directly at that captured value plus 17. The retained value is subsequently passed in call arguments and later used to select an unsigned byte at twice the retained value plus 1. That downstream access does not reread the selector global.

**Earlier bookkeeping capture.** After a word store whose destination derives from a represented 64-bit result’s high half, the bookkeeping global is read and retained. Seven indirect calls intervene before a later 32-bit store writes this retained value shifted left by five at a returned value times four plus 20. That word store uses the earlier capture, not the then-current bookkeeping global.

**Later bookkeeping zero and fresh capture.** Much later, the bookkeeping global is explicitly assigned zero. Five indirect calls follow, then a 32-bit zero store at a returned value times four plus 20. Only **after that word store** is the bookkeeping global freshly read and retained.

Five further calls intervene before this retained bookkeeping value supplies a byte store. The destination comes from a **new, direct read of the selector global**, plus 17. The stored byte is the low eight bits of the retained bookkeeping value. This selector read is separate from the earlier selector capture.

**Subsequent selector capture.** Following additional calls, the selector global is read again and retained. A byte at this newly captured value plus 17 receives the low eight bits of the retained bookkeeping value shifted right by 22.

After another five calls, the function reads a 32-bit word at 64 times this latest selector capture. Denote the loaded word by \(W\). It stores \(W\) at \(4W+20\).

**Later bookkeeping destination capture.** After that store, the bookkeeping global is freshly read again. Its value multiplied by \(2^{25}\) is retained as a destination base. Five calls intervene before \(W\) is stored at that retained base plus 20. Both the destination and \(W\) survive those calls as retained values; neither is recomputed from a fresh global or memory read at the final store.

Thus the later bookkeeping reads cannot be replaced by zero merely because of the earlier explicit zero assignment. The selector-global reads likewise cannot be collapsed into one capture.

### Remaining prefix and final loop

Later byte-indirected writes use retained loaded values and call results. The result-state global receives an unsigned 32-bit call result shifted right by 18, giving a value between 0 and 16,383 at that assignment. Later dependencies or aliasing accesses may change it.

The remaining prefix includes more word stores at computed destinations plus 20 and additional reads of selectors at numeric address 1.

Immediately before the final loop, a retained selector base is zero. An unsigned byte is read at that base times 32 plus 1, therefore at numeric address 1. A returned value shifted left by two is narrowed and stored at the selector value plus 17. The shifted 32-bit value is retained.

Each loop iteration contains two groups of five indirect calls, separated by a fresh selector read at address 1 and a byte store at the newly read selector plus 17.

The first call group receives the retained shifted result and the preceding selector observation shifted left by 18. The midpoint store in the first iteration supplies the low eight bits of the pre-loop retained value shifted right by 22.

After the second call group, a new returned value shifted left by two becomes the retained argument for the next iteration. Separately, the value supplying the midpoint extraction is set to zero. Consequently, subsequent iterations write zero at their midpoint store, while continuing to reread the selector and execute all ten calls.

There is no represented exit condition, break, or return.

## Side effects

Direct effects include halfword, byte, and word writes through argument-derived, global-derived, call-derived, and literal low addresses, plus explicit global assignments.

No stable final memory state is guaranteed. Execution does not normally complete, and later calls or aliasing writes can overwrite earlier values.

No explicit allocation, release, reference-count protocol, or ownership transfer is established. Passing an address does not establish whether a dependency retains, modifies, or releases it. Storage must remain accessible whenever a represented access reaches it; broader lifetime requirements are **documented_only**.

Continued execution requires valid call targets and readable or writable computed addresses, including addresses zero, one, and 68. There is no represented validation, error result, rollback, or local exception handling. Concurrency, reentrancy, synchronization, and device-ordering guarantees are unresolved.

## Dependencies

F-cb2cfec3f290 is the only supplied resolvable opaque function ID. No trustworthy opaque IDs are provided for its indirect callees, so their identities remain **documented_only** rather than receiving invented identities or semantic names.

Established dependency interactions include explicit 32-bit arguments, calls with no represented arguments, primary 32-bit results, represented 64-bit results, and secondary output channels consumed as addresses or values.

Repeated target-construction patterns do not prove identical callees. No dependency is assumed to preserve globals or memory, return normally, or own or release passed storage.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Opening order.** With accessible destinations and returning dependencies, the first stores write \(V\) at \(2P\), then \(H\) at \(P\). Later repeated stores remain distinct accesses even when their values match.

2. **Three address-base observations.** If the three initial global evaluations observe \(a\), \(b\), and \(c\), the clearing destinations begin with \(64c\), then \(32b\); the remaining four use \(a\). Using \(32a\) instead of the separately captured destination changes the specified dependency.

3. **Times-256 calculation.** For pre-shift value 1, the shift-derived address is `0x00010000`, and its times-256 destination is `0x01000000`. A narrowed zero store may therefore target a nonzero address.

4. **Retained bookkeeping value.** If the earlier bookkeeping capture is 3 and a dependency subsequently changes the global to 7, the delayed shifted word store supplies 96, not 224.

5. **Post-zero bookkeeping read.** If calls or the intervening word store change the bookkeeping global after its later zero assignment, the following fresh read observes the changed value. Its later byte writes use that capture.

6. **Independent selector reads.** If the direct later selector read observes 100 and the subsequent captured read observes 200, the corresponding direct byte destinations are 117 and 217. Downstream times-64 addressing uses 200.

7. **Retained late destination.** If the final bookkeeping read observes 1, its retained destination base is `0x02000000`. A later global change does not redirect the delayed store from base plus 20.

8. **Low-address conditions.** Selector byte 255 chooses destination 272. If address zero rejects halfword writes, the twelve-store clearing region cannot complete; no local recovery is specified.

9. **Loop transition.** The first midpoint loop store uses the retained pre-loop value’s shifted extraction. The second uses zero, with a freshly selected destination. Successful indefinite execution continues calling and writing rather than returning.

## Uncertainties

The following remain **documented_only**:

- Application purpose, intended invocation state, and complete calling convention.
- Indirect-callee identities, secondary-output conventions, and dependency semantics.
- Complete memory map, obscured global widths, alias relationships, and storage lifetime rules.
- Exact signed-expression overflow behavior, alignment, endianness, atomicity, and faults.
- Whether literal low-address accesses reflect intended execution or limitations of the representation.
- Nonlocal control transfers and ownership effects inside dependencies.
- Behavior of omitted regions.

These uncertainties do not obscure the explicit global read/capture/use schedules described above.

## Evidence

Evidence consists solely of the supplied static representation. It establishes the represented widths, ordered accesses, arithmetic dependencies, separate global evaluations, retained values across calls, and unconditional final loop.

Warnings about omitted unreachable regions and overlapping global descriptions limit executable interpretation; they do not establish additional behavior.

No implementation access, dependency inspection, runtime execution, smoke run, or tests have been performed. All acceptance examples are conditional consequences of static evidence, not observed outcomes.
