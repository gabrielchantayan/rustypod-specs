<!-- Trusted provenance: F-8bb5eaa95ef7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8bb5eaa95ef7

## Purpose

F-8bb5eaa95ef7 performs an ordered sequence of indirect calls and computed memory accesses, then enters an unconditional repeating call-and-byte-write cycle on the displayed continuation path.

Application-level purpose is **documented_only**. The supplied representation does not establish an initialization, rendering, device-control, or dispatch service. Repeated clearing and fixed-offset accesses suggest state manipulation; that is inferred intent, not an acceptance requirement.

This contract distinguishes explicit static behavior from arithmetic interpretations and unresolved dependency behavior. Every operation is conditional on execution reaching it and preceding calls and accesses completing normally. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use in the displayed body. |
| Second | 32-bit uninterpreted value | No explicit use in the displayed body. |
| Third | Pointer to 16-bit storage | Direct halfword stores and numeric address scaling. |
| Fourth | 16-bit uninterpreted value | Values for early halfword stores. |

The absence of explicit uses of the first two inputs does not establish their irrelevance to the actual machine interface.

The third input has no established element count or accessible extent. Its numeric address is multiplied to form other addresses. Twice that address does not mean the next halfword element.

### Implicit inputs

Behavior also depends on:

- Incoming control-link state forming the first indirect target.
- An incoming byte used in two early stores.
- An incoming 32-bit quantity shifted for an early call argument.
- Ordinary call results, including represented 64-bit results.
- Secondary machine-result state subsequently used as addresses or arguments.
- Mutable global storage, fixed-location words, and computed-address memory.

The four explicit inputs therefore do not define a complete invocation state.

### Output, progress, and preconditions

No return value is declared. The final displayed loop has no exit test or normal return. If reached, it continues indefinitely while dependencies and accesses continue normally.

Normal progress requires executable indirect targets, a compatible machine calling convention, and permitted memory accesses at every reached address and width. Non-nullness of the third input is insufficient: execution includes scaled addresses, address-zero halfword stores, and reads at address one.

No validation, status result, recovery protocol, or rollback is represented. A failed access or non-returning dependency can interrupt progress after earlier side effects.

## Behavior

### Widths, arithmetic, and access layout

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. Byte and halfword stores retain the low eight and sixteen bits respectively. Unsigned right shifts insert zero bits. Selected 64-bit results are split into low and high 32-bit portions, with the high portion independently affecting later addresses.

Address calculations mix signed-looking 32-bit arithmetic, unsigned arithmetic, shifts, and pointer conversions. Exact overflow and conversion semantics are **documented_only**. Consequences requiring 32-bit modular arithmetic are identified as conditional rather than imposed as verified execution semantics.

Fixed byte offsets include:

| Offset | Visible use |
|---|---|
| 1 | Selector-byte reads and some byte writes |
| 4 | Word reads |
| 12 | Address passed beyond a word-oriented base |
| 17 | Frequent byte-write destination |
| 20 | Frequent word-slot reads and writes |
| 28 | An explicit byte write |

These accesses do not establish one common structure, object size, packing convention, or byte order. Repeated accesses remain separate events even when their addresses or values coincide.

For describing global dependencies, this contract uses four labels:

- **Scale global:** the initial explicitly 32-bit global used for scaled halfword destinations.
- **Reset-clear storage:** globally named storage repeatedly assigned zero.
- **Retained-state global:** separate mutable storage initially assigned a zero-derived value, later read, explicitly cleared, and read twice more.
- **Reset-associated global:** a separately named global supplying three later address components.

These are descriptive labels, not assertions of disjoint storage. The supplied annotations report overlapping global symbols.

### Initial calls and input-dependent halfword writes

The initial region is a long ordered indirect-call sequence. Targets are formed from location-like quantities plus displacements; the first also depends on incoming control-link state.

Selected results, shifted left by two, become later call arguments. At two early sites, a returned quantity also determines a byte destination by a left shift of three. The incoming implicit byte is stored there before a call receives two copies of that returned quantity shifted left by fourteen.

After this region, calls consume doubled forms of the third input’s numeric address and a shifted implicit input.

Let the third input’s numeric address be the **input address**. The following uninterrupted halfword-write sequence contains eighteen stores:

1. The fourth input is written at twice the input address.
2. The low sixteen bits of the input address shifted left by fifteen are written at the input address.
3. Eight pairs follow, each writing first at 128 times, then at 64 times, the input address.

For the first four pairs, the 128-times destination receives the fourth input. For the final four pairs, it receives zero. The first 64-times write receives the shift-by-fifteen halfword; the remaining seven receive the low sixteen bits of the input address shifted left by seven.

Aliasing does not remove stores or change their order. The shift-by-fifteen halfword is zero for an even address and 0x8000 for an odd address under the represented bit-level narrowing. This does not establish alignment validity.

### Three distinct scale-global reads

The scale-global region does not use one common snapshot.

Three 32-bit reads occur before the corresponding stores:

- The first captures a value retained for four large-scale destinations.
- The second determines the destination at 32 times its own read value.
- The third determines the destination of the first store, at 64 times its own read value.

The six following halfword stores all write zero, in this order:

| Store | Destination source |
|---|---|
| First | 64 times the third read |
| Second | 32 times the second read |
| Third | 1,048,576 times the first read |
| Fourth | 524,288 times the first read |
| Fifth | Same destination as the third store |
| Sixth | Same destination as the fourth store |

There are no intervening indirect calls within these three reads and six stores. Nevertheless, replacing the reads with one captured value requires storage-stability assumptions not supplied here.

Reset-clear storage is then assigned zero. Later regions repeat that assignment between call sequences. A clearing store establishes its value only at that event; subsequent dependencies may mutate it or overlapping storage.

### Derived halfword regions and low addresses

The middle region repeatedly uses upper 32-bit portions of represented 64-bit results to derive addresses. Common destinations include twice a derived address, the address itself, the address plus a low-24-bit masked displacement shifted right by fourteen, and 256 times the address with or without a call-produced displacement.

Stored halfwords include zero, narrowed shifted addresses, retained earlier halfword values, and narrowed call results. Some values cross intervening calls as captured values; this does not imply memory or globals remain unchanged.

Several address-producing quantities are formed by left shifts of sixteen. Under a 32-bit modular interpretation, their low sixteen bits vanish, and further multiplication or narrowing can produce zero addresses or zero values.

A later explicit zero-derived region performs twelve halfword stores to address zero before another reset-clear assignment. Additional groups write zero at addresses supplied by ordinary or secondary call results, often alternating between twice an address and the address itself.

Address zero is not rejected. Its mapping, access permissions, and physical meaning are **documented_only**.

### Selector bytes and word slots

A large later region interleaves calls with selector reads, byte writes, and word-slot updates.

Many byte destinations are formed by reading an unsigned byte and adding seventeen to its numeric value. Those destinations range from 17 through 272 inclusive. This is not a full-width pointer load.

Written bytes include zero, narrowed shifted results, low bytes of word reads, and selected upper portions of captured unsigned words. A later clearing write may use a fresh selector read after calls and therefore need not target the earlier destination.

Word writes frequently target a scaled quantity plus twenty. Their values include zero, scaled results, captured address-like values, and words read elsewhere. Some regions read words at a base and base plus four, use the first to derive a selector address, write the low byte of the second, and pass base plus twelve to an indirect dependency. No complete record schema follows.

Where selector and data reads are nested within one represented store expression, their mutual evaluation order is not independently established. Both supply that store before the subsequent displayed call.

### Retained-state global: assignment and three timed reads

After a secondary-result halfword-write group, the retained-state global receives an explicitly zero-derived 32-bit value. A long intervening call-and-memory region follows.

Its first later read occurs immediately after a word-slot store derived from the high 32 bits of a call result. The read value is retained across a call sequence that includes another represented 64-bit result. A subsequent call-produced destination receives a word equal to that captured value shifted left by five. Changes to the global during those calls do not replace the captured operand.

Much later, after another selector-based byte write and additional calls, the retained-state global is explicitly cleared.

That clear is followed by five displayed indirect calls. A returned quantity then determines a word-slot destination, where zero is written. Only after this word write is the retained-state global read again.

This second captured value crosses more calls and supplies:

- A low-byte write using a fresh reset-associated-global address component.
- A call argument shifted left by two.
- A later call argument shifted unsigned right by six.
- A later byte value obtained by shifting unsigned right by twenty-two.

The second read is not established to return zero: calls and a word write intervene after the clear.

The final retained-state-global read occurs later still. After another call sequence, a word is read from an address determined by the final captured reset-associated value, and that word is stored in a word slot. The retained-state global is then read and multiplied by 33,554,432 to capture another destination component, before further calls.

After those calls, the previously read word is stored at that captured component plus twenty. Under 32-bit modular arithmetic, the multiplication retains only the original value’s low seven bits in address bits 25–31. This final read also must not be replaced with zero or either earlier captured value.

### Reset-associated global: three distinct reads

The reset-associated global supplies address components on three separate occasions:

1. **Early clearing use.** After a call sequence in the selector region, its value is captured and a byte zero is written at that value plus seventeen. The captured value also supplies later call arguments, including a left shift by two. After intervening calls and another selector-based write, a selector is read at twice this captured value plus one; that selector determines another clearing destination.
2. **Post-clear retained-state use.** Following the retained-state global’s explicit clear, intervening calls, zero word-slot write, second retained-state read, and further calls, the reset-associated global is read afresh. Its value plus seventeen receives the low byte of the second retained-state capture.
3. **Later captured use.** After additional calls, the reset-associated global is read again. Its value plus seventeen receives the low byte of that same retained-state capture shifted right by twenty-two. After five further displayed calls, a word is read at 64 times this final reset-associated capture.

That last word is written at four times its own numeric value plus twenty. It is also retained for the later destination determined by the final retained-state-global read.

The reset-associated reads are converted to 32-bit quantities. Their original storage access width is not established by the supplied declaration information. They must not automatically be classified as byte-selector reads or assumed equal to one another.

### Fixed address 0x44 and the later offset read

The word at fixed address 0x44 is read independently three times.

For the first use, a word from a retained word-oriented base is shifted left by ten. A byte value of eight is then written at that base plus seventeen. The word at 0x44 is read for the next call’s argument, alongside the shifted word.

After that call and four further calls, a byte value of five is written at the same retained base plus seventeen. The word at 0x44 is read again for another call argument. This second read is not reuse of the first.

Many calls and memory writes follow, including the retained-state clear and its subsequent dependencies. A later call returns an unsigned 32-bit quantity. A third independent word read at 0x44 supplies a word store at eight times that returned quantity plus twenty.

The returned quantity also determines a displacement: its low thirty bits, shifted unsigned right by twenty. This displacement ranges from zero through 1023; it is a byte displacement, not a word index.

After five intervening calls, a word is read at 0x44 plus that displacement and stored at four times another returned quantity plus twenty. Its starting address can range from 0x44 through 0x443 and need not be word-aligned.

Even when the displacement is zero, this later computed read remains a separate read event. No equality among the fixed-location reads or computed read is guaranteed.

### Late state and repeating continuation

A later unsigned call result is shifted right by eighteen and assigned to another globally named location. Its value is at most 0x3FFF and is passed to subsequent calls.

Further word-slot writes follow, including addresses supplied through secondary result state.

Before the final loop, the selector-address multiplier is explicitly zero. A call result shifted left by two supplies an initial loop-carried value. A selector byte is read at address one, and the initial value’s low byte is written at selector plus seventeen.

Each iteration performs five calls, rereads the selector at address one, and writes the low byte of the loop-carried value shifted unsigned right by twenty-two. Five further calls refresh a separate argument from a returned value shifted left by two. The loop-carried write value is then set to zero.

Thus the first iteration may write a nonzero shifted byte; subsequent iterations write zero. Selectors and refreshed call arguments may continue changing. No termination condition is displayed.

## Side effects

Established effects include indirect control transfers; byte, halfword, and word memory accesses; repeated global assignments; consumption of implicit result state; and potentially unbounded execution.

Write counts, access widths, captured values, fresh reads, and call boundaries are observable parts of the contract. Final memory contents alone are insufficient, particularly for aliased or externally observable storage.

No allocation, release, ownership transfer, retention, exclusivity, atomicity, synchronization, rollback, or reentrancy guarantee is established. Unknown dependencies may modify globals and other accessible memory, retain addresses, release memory, fail, or not return.

## Dependencies

F-8bb5eaa95ef7 is the only supplied opaque function identity. No resolved opaque identities are supplied for its indirect callees. This contract neither invents dependency IDs nor equates different call sites.

Dependency semantics are **documented_only**, including calling conventions, actual argument counts, ordinary and secondary result conventions, memory effects, ownership behavior, and termination.

Visible usage establishes that calls consume scaled quantities, produce address-like values and represented two-word results, and participate in the final repetition. Those uses do not establish application-level meaning.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume valid reached accesses and normal call returns; arithmetic examples additionally assume the stated bit-vector interpretation.

### Separate scale-global reads

If the three scale-global reads yield 2, 3, and 5 respectively, zero halfwords are written at addresses 320, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576, in that order. A single-snapshot substitution fails this criterion.

### Captured retained state versus fresh reads

If the first retained-state read yields 1, its later shifted word-slot write receives 32 even if an intervening dependency changes the global to 7.

If the post-clear read yields 0x00400001, its two reset-associated byte writes receive 1 and 1 respectively. Neither is forced to zero by the earlier clear.

If the final retained-state read yields 3, its captured later destination is 0x06000014 under 32-bit modular arithmetic, regardless of changes during the following calls.

### Three reset-associated captures

If the three reset-associated reads yield 2, 3, and 4, their immediate byte destinations are 19, 20, and 21. The first capture later selects a byte at address 5; the final capture later determines a word read at address 256.

Later global changes do not alter these already captured operands.

### Independent fixed-location reads

If successive word reads at 0x44 yield 0x11, 0x22, and 0x33, the two call arguments consume 0x11 and 0x22, while the later word store receives 0x33.

If the quantity controlling the computed displacement is 0x00200000, the subsequent word read starts at 0x46. Its value comes from that later read, not from an earlier 0x44 capture.

### Selector and loop transitions

A selector of 3 directs a byte write to address 20. A later selector of 9 directs its clearing write to address 26, not necessarily address 20.

In the final loop, only the first iteration can reflect the initial loop-carried value’s bits above bit 21. Subsequent iterations write zero while rereading selectors and continuing calls.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the supplied function boundary and explicit interface.
- Behavior of regions reported as unreachable and omitted.
- Actual executability and identities of computed call targets.
- Exact signed-overflow, shift, pointer-conversion, alignment, and endianness rules.
- Mapping and permissions of zero, low, and computed addresses.
- Storage width of incompletely declared globals.
- Aliasing among globals, fixed locations, computed destinations, and input storage.
- External mutation mechanisms and stability between distinct reads.
- Dependency ownership, preservation, failure, and non-return behavior.
- Reachability of the final loop in an actual invocation.

These unknowns do not erase the established global-read timing or fixed-location dependencies.

## Evidence

This contract is based solely on the supplied static representation. Prior prose and reviewer feedback are not independent behavioral evidence.

Explicit evidence includes access widths, three scale-global reads, the retained-state assignment and three timed reads, three reset-associated reads, three fixed-address 0x44 reads, the later computed offset read, repeated stores, captured operands crossing calls, and the unconditional final loop.

Arithmetic implications are conditional where they require a particular machine model. Application-level interpretations remain inferred only. No implementation inspection, dependency inspection, executable control-flow validation, execution trace, or runtime test supports this document.
