<!-- Trusted provenance: F-5dfcddd2ae61; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5dfcddd2ae61

## Purpose

The established behavior is an ordered sequence of indirect calls, explicitly sized memory accesses, and shared-state updates, followed by an unconditional loop containing further calls and byte writes. The third explicit input supplies a numeric address seed; the fourth supplies a 16-bit value used in an early group of halfword writes.

No conventional application-level purpose is established. Repeated clearing and unusually transformed addresses suggest low-level state manipulation, but that is **inferred intent**, not a requirement. The operation is not established to be a buffer fill, device reset, allocator, or supervisor service.

This contract describes static evidence only. Reaching any event is conditional on preceding calls returning normally and preceding memory accesses succeeding. It does not promise that execution reaches the terminal loop.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit expression consumes it. |
| Second | 32-bit opaque value | No explicit expression consumes it. |
| Third | Pointer to 16-bit storage, converted to a 32-bit address-shaped value | Supplies shifted and multiplied call arguments and write destinations. |
| Fourth | 16-bit opaque value | Supplies several early halfword writes. |

Let **P** denote the numeric address supplied by the third input and **V** the fourth input’s 16-bit bit pattern.

P is not established to designate an array or an allocation of any particular extent. There is no accompanying length. Multiplying P does not mean advancing through adjacent halfwords.

The absence of explicit uses of the first two inputs does not establish their irrelevance to the actual machine interface. Unresolved calls may observe execution state not expressed in their apparent argument lists.

### Additional execution inputs

Execution also depends on:

- An incoming return-link value used to construct the first call target.
- An incoming byte-valued machine-state component, subsequently written to several destinations.
- Primary and secondary outputs of unresolved calls.
- Shared storage and memory reached through computed addresses.
- The actual calling convention, address mapping, alignment rules, and fault behavior.

The incoming byte has no visible initialization within this function. It must not be assumed zero.

For exposition, shared locations receive neutral labels:

- **Shared A:** the 32-bit capture associated with the early conditional sequence.
- **Shared B:** the separately read seed used immediately after the P-derived writes.
- **Shared C:** storage repeatedly assigned zero during the clearing phases.
- **Shared D:** storage assigned zero, later captured and freshly read for several distinct uses.
- **Shared E:** a shared value used directly as a selector or numeric base.
- **Shared F:** storage assigned an unsigned call result shifted right by 18.

These labels do not imply distinct allocations, non-overlap, application semantics, or a complete memory map. Shared E’s access width is not established by the supplied declaration information; converting its value to an unsigned 32-bit quantity does not prove an 8-bit load.

### Outputs, completion, and preconditions

There is no explicit return value or visible normal-return path. The terminal control flow has no exit condition.

Observable outputs are reached calls, reads, writes, and shared-state changes—not a successful-return postcondition.

No visible null, bounds, alignment, overflow, or error-result checks protect the computed accesses. To reach a particular event, preceding targets must be callable and return normally, and preceding accesses must be supported by the execution environment. Address zero is not treated as a sentinel that suppresses access.

## Behavior

### Widths, arithmetic, and layout

Direct memory operations include 8-bit byte accesses, 16-bit halfword writes, and 32-bit word accesses. Some call results are represented as 64-bit quantities, with their low and high 32-bit halves consumed separately.

Narrow writes retain the destination-width low bits. A 32-bit read followed by a byte write remains a word read; substituting a byte read is not justified.

Unsigned right shifts and explicit masks establish the stated bit extractions. Numerous other address calculations involve signed-looking 32-bit expressions, left shifts, or multiplication. Low-32-bit arithmetic is a plausible machine interpretation, but the representation alone does not certify all signed-shift and overflow behavior. Arithmetic examples below avoid the relevant overflow or state the necessary condition.

Offsets such as 1, 4, 12, 17, 20, and 28 establish individual accesses, not a complete object layout. Endianness, alignment requirements, and bus transaction splitting remain unknown.

Repeated accesses are observable events. Equal destinations or equal written values do not permit combining them. Computed writes may alias shared storage, selector sources, other destinations, or dependency-visible memory.

### Initial calls, byte writes, and conditional sequence

The first indirect target is formed by adding 0xFFE to the incoming return link. A long sequence follows, with targets constructed from code-associated numeric values and fixed offsets.

Many calls receive a preceding 32-bit result shifted left by two. Others have no explicit arguments. An apparently argumentless call does not establish the absence of machine-level inputs.

Before the P-derived phase, direct writes include six byte stores to destinations formed from call results shifted left by three and one byte store to a destination formed by shifting a result left by 23. Each supplies the incoming byte-valued state. Several stores precede calls receiving two copies of the corresponding result shifted left by 14.

The conditional sequence has a particularly important order:

1. Obtain the unsigned 32-bit result tested by the branch.
2. Capture Shared A.
3. Write the incoming byte at the result-derived destination formed by shifting left by three.
4. Test whether the result’s low 30 bits are all clear.
5. Execute the additional call sequence only when that test succeeds.

Thus the Shared A capture precedes the byte store, not merely the conditional calls. If that store aliases Shared A, the captured value still supplies the later shifted argument on the taken path. Re-reading Shared A after the store or intervening calls would change the established dependency.

The top two result bits do not affect the branch predicate. Both paths continue into the later sequence, although the immediately continued indirect target also depends on which path was taken.

### P-derived halfword writes and three separate seed reads

After additional calls, two call groups receive arguments including 2P and P shifted left by six. The subsequent direct halfword writes occur in this order:

| Group | Ordered writes |
|---|---|
| Initial pair | V at 2P; low 16 bits of P shifted left by 15 at P |
| First scaled pair | V at 128P; the same shifted-and-truncated value at 64P |
| Next three pairs | V at 128P; low 16 bits of P shifted left by seven at 64P |
| Final four pairs | Zero at 128P; low 16 bits of P shifted left by seven at 64P |

These are numeric address transformations. Coincident or overlapping destinations retain the stated write order.

The following clearing group reads Shared B **three separate times**, before its first store:

- The first read captures the value retained for all four later large-multiple destinations.
- The second read supplies the destination at multiplier 32.
- The third read supplies the first store’s destination, at multiplier 64.

The halfword-zero store order is then:

- Multiplier 64 of the third read.
- Multiplier 32 of the second read.
- Multipliers 1,048,576 and 524,288 of the first captured value, in that order, twice.

There are no intervening explicit calls in this group. Nevertheless, read identity and ordering remain distinct. In particular, both the retained large-multiple seed and the multiplier-32 destination have already been obtained before the multiplier-64 store, even if that store aliases Shared B.

### Clearing and call-derived halfword phases

Shared C is repeatedly assigned zero, interleaved with calls receiving zeroes, shifted results, and earlier outputs. A zero assignment establishes a direct write event, not a value guaranteed to survive later calls.

Several call groups consume represented 64-bit results. Their low and high halves are passed separately; high halves are shifted to construct further arguments and halfword destination seeds.

Subsequent halfword groups use seeds formed by shifting a call-produced value left by 16. Destination forms include twice a seed, the seed itself, and the seed plus the seed’s low 24 bits shifted right by 14. Other writes use 256 times a seed, optionally plus a later call-produced displacement.

Values include zero, low 16 bits of shifted address-shaped values, and a value retained from an earlier group. Calls separate some address-producing operations from their stores. Neither the extracted displacement nor the returned displacement is established to be a length, allocation size, or array index.

A later group extracts an address-shaped value’s low 24 bits and shifts them right by eight, writes through both that extracted value and the original address-shaped value, repeats clearing pairs, and clears Shared C again.

A following zero-valued calculation sequence produces twelve explicit halfword-zero stores at numeric address zero, conditional on reaching those operations. Their repeated occurrence is part of the trace.

Further groups clear halfwords through a primary call result and through four separate secondary register outputs. The primary result supplies writes at twice its numeric value and at the value itself. Several secondary-output groups repeat those pairs. Validity and meaning of these secondary outputs are unresolved.

### Selector-byte writes and word accesses

A substantial later phase reads unsigned selector bytes from computed addresses and writes a byte at the selector’s numeric value plus 17. Such a selector produces a destination in the inclusive range 17–272. It is not a pointer-sized read.

These operations alternate with calls, zero-valued selected writes, word reads, and word writes at derived addresses plus 20. Selector source forms include a retained base plus one, twice a preceding selector plus one, four times a preceding selector plus one, and scaled call-derived bases plus one.

Several groups advance an address-shaped value by eight, read a word at the preceding value plus four, and write that word’s low byte through a separately obtained selector. Calls separate successive groups. Identical selector-source addresses must therefore be read again where represented; their previous bytes cannot be reused merely because an earlier selected write supplied zero.

Some operations capture a word before calls and subsequently write its low byte or bits obtained by shifting it right by 22. Other operations write the same retained byte first at a base plus 17 and then at that base plus one. Those two destinations use the numeric base directly, rather than loading a selector byte first.

Shared E is also read during this broader selector sequence. Its converted value supplies a selected zero write, later call arguments, and a subsequent selector-source calculation. It cannot be inferred from earlier clearing of potentially overlapping shared storage.

### Later shared captures and fresh reads

Shared D is first assigned a zero-valued expression after secondary-output halfword clearing. Much later, the function performs a derived word write and then captures Shared D **before** an intervening sequence of calls. A subsequent word store at a call-derived destination plus 20 receives that captured value shifted left by five.

This use is tied to the earlier capture. Dependencies may change Shared D in the meantime; the later store is not defined by a fresh read.

After additional selector operations, Shared D is explicitly assigned zero again. The following ordering remains significant:

- Calls execute.
- A call-derived word destination plus 20 receives zero.
- Shared D is read and captured anew.
- Further calls execute.
- Shared E is read to select a destination receiving the captured Shared D value’s low byte.
- Calls execute using the captured value and its derived arguments.
- Shared E is read again; that fresh value selects a destination receiving the captured Shared D value shifted right by 22 and truncated to a byte.
- More calls execute.
- The second Shared E value, retained numerically, supplies a word-read address at 64 times that value.
- The resulting word supplies a self-related word store at four times the result plus 20.
- Shared D is freshly read again and multiplied by 33,554,432 to form another destination base.
- Calls execute before the word obtained through the Shared E-derived address is stored at that retained destination base plus 20.

The Shared D reads in this sequence are distinct from its earlier capture and from each other. Likewise, the two Shared E reads surrounding selected byte writes are separate events. Neither shared location may be replaced by an assumed zero or cached across unresolved dependencies.

### Separate reads at numeric address 68

Three explicit word reads use numeric address 68 at different points:

- After a retained word is read and shifted left by ten, a byte value 8 is written at a retained base plus 17. The first address-68 read supplies an argument to the following call.
- After intervening calls, byte value 5 is written at that same retained base plus 17. A fresh address-68 read supplies an argument to another call.
- Much later, after additional calls and selected writes, another fresh address-68 read supplies a word store at eight times a call result plus 20.

The values of these three reads need not agree. Both byte writes, 8 then 5, remain observable.

After the third read and further calls, another word is read at an extracted value **plus 68** and copied to a different derived word destination. This is a separate access, not automatically another read of numeric address 68.

### Final update and perpetual loop

Near the end, an unsigned 32-bit call result shifted right by 18 is assigned to Shared F. That direct written value lies between zero and 16,383 inclusive. Calls follow; persistence is not guaranteed.

Another result undergoes the same right shift before further calls and word stores. Because the shifted value has at most 14 significant bits, subsequently shifting it right by 19 supplies zero. Other late word writes retain secondary outputs, selector values, zeroes, or scaled call results as their address or data sources.

Immediately before the terminal loop, a call result shifted left by two becomes a retained 32-bit call argument. A selector byte is read from numeric address one, and the retained value’s low byte is written at selector plus 17.

Each iteration:

- Begins with a call using the retained argument and the preceding selector shifted left by 18.
- Performs additional calls.
- Freshly reads the selector byte at numeric address one.
- Performs the selected byte write.
- Performs further calls and obtains the next retained argument by shifting a new result left by two.

The first loop-body selected write supplies the low byte of the original retained value logically shifted right by 22. At the end of that iteration, the carried write-data value becomes zero. Every later loop-body selected write therefore supplies zero, independently of the changing retained call argument.

There is no visible iteration limit, return, or exit branch.

## Side effects

Direct effects include byte, halfword, and word writes to widely separated computed addresses, repeated shared clears, and the Shared F update. Aliasing can make a store affect later reads or dependency behavior.

No allocation or release operation is identifiable from the available dependency information. This does not establish that dependencies allocate nothing, release nothing, or preserve the third input’s lifetime. No ownership transfer, borrowing duration, or retained-allocation guarantee is established.

No explicit error result, diagnostic, recovery branch, or rollback path is visible. It is **not established** that earlier effects remain unchanged after failure: unresolved dependencies or unspecified fault handling could modify or restore previously written storage.

Faults, nonlocal exits, asynchronous interruption, synchronization, reentrancy, and thread safety are documented_only.

## Dependencies

The supplied dependency map identifies only **F-5dfcddd2ae61**. No opaque IDs are supplied for the indirect targets, so no additional dependency identities are invented.

Those targets remain **documented_only unresolved dependencies**. Their apparent interfaces include zero through four explicit arguments, 32-bit results, represented 64-bit results, and secondary register outputs.

No dependency is assumed pure, total, global-preserving, ownership-preserving, or guaranteed to return. Similar target-construction patterns do not establish identical targets or behavior.

## Acceptance examples

These are conditional static consequences, not executed tests.

1. **Branch boundary and capture order.** Results 0, 0x40000000, 0x80000000, and 0xC0000000 select the additional sequence; 1 and 0x40000001 do not. Shared A is captured before the preceding byte store. If that store changes Shared A, the taken-path argument still uses the captured value shifted left by two.

2. **P-derived writes.** With P = 0x100 and V = 0x1234, the first four halfword writes supply 0x1234 at 0x200, zero at 0x100, 0x1234 at 0x8000, and zero at 0x4000. Later pairs supply 0x8000 at 0x4000; the final four pairs supply zero at 0x8000.

3. **Three seed reads.** If Shared B’s first, second, and third reads yield 1, 2, and 3, respectively, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Assigning all six destinations to any one read is incorrect.

4. **Captured versus fresh shared values.** If the earlier Shared D capture yields 3 and dependencies subsequently change it to 9, the associated shifted word store supplies 96, not 288. Later fresh Shared D reads remain unconstrained by that capture.

5. **Successive shared selectors.** If the two late Shared E reads yield 2 and 7, their selected destinations are 19 and 24. The later word-read address derived from the second value is 448, not 128.

6. **Independent address-68 reads.** If its three reads yield different words, the respective call arguments and later copied word must use those distinct observations. The reads cannot be merged across calls.

7. **Selector width.** A selector-byte value 0xFE selects numeric destination 0x10F.

8. **Loop transition.** An initial retained value of 0x00C00000 makes the first loop-body selected write supply 3. Later loop-body selected writes supply zero. Dependencies’ own writes are not constrained by this example.

## Uncertainties

The following remain documented_only:

- Application purpose and intended valid input domain.
- Actual calling convention and completeness of the apparent signature.
- Indirect target identities, effects, and ownership rules.
- Incoming machine-state initialization and secondary-output validity.
- Signed-shift and overflowing-address arithmetic interpretation.
- Shared-storage widths not established by declarations, aliases, and complete layouts.
- Endianness, alignment, memory-mapped behavior, and access atomicity.
- Fault handling, external interruption, and concurrency behavior.
- Fidelity effects of reported unreachable-region removal.

These gaps prevent a complete executable replacement contract. They do not justify collapsing distinct reads, assuming shared zeroes survive calls, suppressing address-zero accesses, or inventing normal completion.

## Evidence

**Established static evidence:** explicit access widths; ordered indirect calls; the low-30-bit predicate; capture-before-store ordering; three separate Shared B reads; retained and fresh shared reads; distinct address-68 accesses; and an unconditional terminal loop.

**Inferred intent:** low-level initialization or state manipulation is plausible, but supplies no additional guarantees.

**Evidence limitations:** the supplied representation reports removed unreachable regions and overlapping shared symbols. Dependency implementations, a verified machine interface, and a memory map are absent.

No runtime tests have been performed. Acceptance examples express arithmetic and ordering consequences of the supplied representation under the stated conditions.
