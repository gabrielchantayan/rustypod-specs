<!-- Trusted provenance: F-7c610eb2fdaf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7c610eb2fdaf

## Purpose

F-7c610eb2fdaf performs an execution-context-dependent sequence of opaque calls, byte and word memory accesses, computed-address publications, and retained-value propagation. Its visible control flow ends in an unconditional repeating tail.

A domain-level purpose is not established. Field-like offsets and repeated scaling suggest encoded-state manipulation, but that is **inferred intent**, not evidence of a particular data structure, ownership model, or service.

This contract describes **established static evidence within the supplied representation**. Reported instruction and control-flow recovery problems limit confidence that the representation completely describes the executable. No runtime tests have been performed.

## Interface

### Entry, inputs, and completion

The displayed interface has no explicit parameters or return value. Operational inputs nevertheless include:

- An incoming unsigned 32-bit register word used in shifts, address calculations, and stored values.
- Another incoming 32-bit register-carried value published near entry.
- Incoming link-register state used to form the first indirect call target.
- Stack-associated values represented as 32-bit quantities at offsets `0xE0` and `0x1A0`.
- A stack-associated 32-bit slot at offset `0x60`, explicitly assigned and subsequently passed by address.
- A secondary register result associated with a later opaque call.
- Shared storage, selector bytes, table words, and opaque call results.

The stack-associated values are **not established entry-time snapshots**. Their consumption boundaries are specified below. Intervening calls cannot be assumed to preserve their backing locations.

The calling convention, valid caller context, frame boundaries, and complete register or stack clobber rules are **documented_only**.

There is no established successful return or error return. If execution reaches the repeating tail, all its calls return, and its accesses complete normally, execution continues indefinitely.

### Widths and arithmetic

Explicit byte accesses are eight bits. Explicit word accesses are 32 bits. Several call results are represented as 64-bit containers whose low and high 32-bit components are used separately; this does not establish their actual calling convention.

Byte stores retain the low eight bits. Selector bytes used in address arithmetic are unsigned: a selector of `0xFF` contributes 255, not −1.

Unsigned 32-bit arithmetic retains the low 32 bits where its result remains 32 bits. Unsigned right shifts are logical. Signed arithmetic and signed left shifts in the representation do not establish portable overflow behavior. Address calculations involving those operations are conditional on the underlying execution model; their overflow semantics remain **documented_only**.

A conversion of a declaration-free shared value to unsigned 32 bits establishes the retained value’s width, not its underlying access width. This distinction applies to the shared reference associated with address `0x3C`.

Endianness, alignment requirements, address-space mapping, and hardware access semantics are unresolved.

### Preconditions

Normal execution requires every reached call target and memory access to be valid in the actual execution context. No explicit bounds, null, alignment, or permission checks precede the represented accesses.

Low addresses are used directly. They must not be rejected merely because they would ordinarily be inaccessible in another environment.

## Behavior

### Ordering and retained state

The routine’s observable behavior is an interleaving of calls and memory operations, not merely a final memory image.

Calls with unused results remain observable dependencies. They may modify shared memory, affect stack-associated storage, fail, or not return. No such behavior is ruled out by the supplied evidence.

Repeated publications separated by calls remain distinct. A later selector read can choose a different destination; a previously captured scalar is not automatically refreshed when its original storage changes. Computed destinations can overlap.

### Initial publications

Four indirect calls precede the first explicit word publication. The first target depends on incoming link-register state. Subsequent initial targets use embedded address-like values. The fourth result supplies an index; the incoming early stored value is published as a 32-bit word at four times that index plus `0x14`. A following call receives the four-times-scaled index.

A later returned index produces a word publication at sixteen times that index plus `0x14`, containing four times the index. The low byte of that published value is retained for a subsequent byte update.

The incoming address-driving word supplies both a logical right shift by four and a product with `0x100000`. Another returned unsigned index determines a word destination at four times the index plus `0x14`; that word receives the incoming word shifted right by four.

This latter index also drives two ordered byte publications:

- A returned, independently scaled base plus `0x11` receives the low byte of eight times the index.
- Eight times the index plus `0x0D` receives the retained byte from the earlier sixteen-times-index word publication.

After intervening calls, a reduced base formed by masking a returned word with `0x3FFFFFFF` and shifting right by twenty receives another byte publication at offset `0x11`. The location at eight times the earlier index plus `0x0D` is then overwritten with the low byte of the retained quantity formed by masking its four-times-scaled value with `0x7FFFFFFF` and shifting right by three.

These formulas establish accesses, not independent objects or validated fields.

### Scaled replacement publications

Four successive regions use the same retained index scaled by sixteen, thirty-two, sixty-four, and 128.

Each region publishes a byte at the incoming word multiplied by `0x100000`, plus one, then a 32-bit word at the scaled index plus `0x34`. The initial word contains a call result shifted left by two.

Following calls, the word is replaced with the high 32-bit component of another represented 64-bit result. That result’s low component, shifted left by two, is passed onward.

The associated byte publication is repeated before the replacement word store. In the final region, however, this replacement-stage byte publication targets absolute address `0x1`, rather than the earlier input-derived address.

One intervening argument masks an unsigned word with `0x0FFFFFFF` and shifts right by twenty-six. Its range is zero through three; it cannot be replaced by an unconditional zero.

### Self-publication and conditional selection

A later returned index selects a word at sixteen times the index plus `0x14`. That word first receives an earlier four-times-scaled base and is later cleared, with calls between the two stores.

Another returned word supplies two bases:

- Four times the returned word.
- Its low thirty bits shifted right by twenty, yielding zero through `0x3FF`.

For each base, the word at offset `0x24` receives the base itself, and the word at offset `0x14` receives a retained index shifted left by five. Calls separate the publications through the two bases. The reduced base is not guaranteed to be word-aligned.

An explicit conditional tests whether the low thirty bits of a represented 64-bit result are nonzero. A nonzero result selects zero for a retained working word; a zero result preserves an earlier four-times-scaled word. The replacement evaluates to zero because its retained source was previously set to zero.

After a selector-based byte publication, the high 32-bit result component is passed to a call. A later call receives the selected working word logically shifted right by five. This is data selection, not an established validation or error path.

### Selector-driven bytes and table snapshots

A recurring access pattern reads an unsigned selector byte from a computed base plus one, then writes one byte at selector plus `0x11`. Such destinations range from `0x11` through `0x110`, inclusive.

The selector is reread for separate publications unless explicitly retained. Calls between publications may therefore change their destinations. Repeated zero writes are not interchangeable with a single clear.

A table base is formed by retaining eleven bits of an earlier word and shifting left by sixteen. The represented 32-bit table reads occur in this order:

1. Offset `0x08`.
2. Offset `0x10`.
3. Offset zero.

The offset-zero word supplies a base scaled by `0x400`. The retained offset-`0x08` word supplies both a low-byte publication and a later publication using its logical right shift by twenty-two. The retained offset-`0x10` word is logically shifted right by five and contributes further scaled addresses and call arguments.

Another returned value is narrowed to a byte and multiplied by four for a byte publication. Only the final low eight bits are stored.

### Stack sampling and retained selectors

The stack-associated value at offset `0xE0` is captured before a selector-based clear and before several further calls. Only after those calls does the routine read the byte at absolute address `0x1`. The selected destination, selector plus `0x11`, receives the captured stack value logically shifted right by twenty-seven.

Consequently, this publication combines an **earlier stack snapshot** with a **later selector sample**. It is not established to use either the entry-time stack contents or the stack contents current at the byte store.

After more calls, a separate publication uses a fresh selector from absolute address `0x1` and the low byte of the stack-associated value at offset `0x1A0`. That stack value is consumed at this later store expression; no earlier capture is represented. The relative evaluation order of the selector and stack operands within that expression is unresolved.

The first absolute-address selector is separately retained and used in later calls and address calculations, even after the second selector sample. A further selector read from another computed location is also retained: it is published into an indexed word location and used to select a word at four times that selector plus `0x14`.

The offset-`0x60` stack slot is explicitly initialized with an earlier derived word. Its address is subsequently passed to two opaque calls. No explicit later dereference establishes what either call leaves in the slot.

Stack aliasing, callee access rights, physical stack-access details, and clobber rules remain **documented_only**. Nothing establishes that opaque calls preserve the unsampled stack locations.

### Ordered store-before-read snapshots

Three regions contain a particularly important dependency: a returned index causes a 32-bit store at sixteen times the index plus `0x14`, followed by a 32-bit read at four times that same index plus `0x14`, without an intervening call.

In each case the stored value is four times that index. The read is an ordered snapshot of memory **after** that store. It must not be modeled as an independent pre-store read.

The three snapshots have different downstream roles:

| Snapshot | Capture boundary | Retained downstream use |
|---|---|---|
| Earlier snapshot | After retained-selector word publications, before a later all-zero-argument call. | Logically shifted right by twenty-two, then left by two, and published to a subsequently returned index’s four-times-index `0x14` word. |
| Middle snapshot | After the two publications of the converted shared value associated with `0x3C`. | Retained across many calls and stores; portions shifted by sixteen feed calls, portions shifted by eight and scaled by eight select later word destinations, and its top byte contributes later publications. |
| Later snapshot | After a later returned index’s sixteen-times-index publication. | Logically shifted right by eight and written, after intervening calls, to the same four-times-index `0x14` address from which this snapshot was captured. |

The middle snapshot is not replaced by the later snapshot. Its downstream shifted portions remain derived from its own earlier capture.

The store and read addresses can coincide. For an index of zero, both are `0x14`: under ordinary coherent storage with successful accesses and no external interference, the snapshot observes the newly stored zero, not the prior contents. For unequal addresses, overlap or aliasing still depends on the execution model and arithmetic.

Following the middle capture, the routine also republishes the original four-times-scaled index to its sixteen-times-index destination after calls. That repeated store does not refresh the retained middle snapshot.

### Linked words, shared conversion, and later propagation

Other established effects include:

- Clearing a word at a retained selector multiplied by `0x200000`, plus `0x24`, then reading the word at the corresponding `0x74` offset.
- Using that read word as another base, clearing its `0x24` word, and reading its `0x74` word for a call argument.
- Publishing a represented result’s low 32-bit component at a derived base plus `0x74`, retaining that component, and later publishing it at another indexed `0x74` location.
- Repeatedly publishing derived scalar values through `0x14` fields, with calls between paired stores.
- Using a secondary register result for large-scale word addresses and stored values.
- Publishing a byte at a derived base plus `0x1C`.

The declaration-free shared reference associated with address `0x3C` is evaluated and explicitly converted to an unsigned 32-bit retained value. That retained value is published twice as a 32-bit word to the same calculated `0x14` destination, with calls between the publications.

The representation does not establish the shared reference’s original type or underlying memory-access width. It does establish the conversion, the retained 32-bit value, and both 32-bit destination stores. No second evaluation of that shared reference is shown for the second publication.

### Unconditional tail

Before the tail, a returned unsigned word is masked with `0x3FFFFFFF` and shifted right by twenty-five. The resulting value is zero through thirty-one. A call receives twice that value; another call supplies the first argument for the initial cycle.

Each cycle contains calls, a fresh selector-byte read and zero byte store, additional calls, and updates from a final returned word. One retained quantity becomes that result shifted left by two; another becomes the result shifted left by twenty-six.

The first cycle’s second argument is zero because its initial retained value is shifted right by eight. Later cycles use the updated retained quantity and need not pass zero.

The selector source base used by this repeating clear is retained from before the loop. The selector byte itself is reread each cycle.

There is no represented exit condition. Faults or nonreturning calls can prevent further operations, but no normal completion path is established.

## Side effects

Explicit effects comprise opaque calls, byte and word accesses, stack-slot assignment, and stack-address passage.

No transaction, rollback, synchronization, or multi-access atomicity is established. A fault may leave any completed prefix observable.

Computed regions may overlap each other, low-address selector destinations, and fixed-address storage. Offsets such as `0x14`, `0x24`, and `0x74` do not establish object boundaries or linked-structure invariants.

No explicit allocation, release, or ownership transfer is established. Opaque callees may allocate, release, retain pointers, or modify globals; none of these contracts is known. Passing the stack-slot address does not establish permission to retain it beyond its valid lifetime.

## Dependencies

| Opaque function ID | Established relationship | Unresolved contract |
|---|---|---|
| F-de87e5a99b91 | A direct call receives the same derived unsigned word in three argument positions. | Result meaning, memory effects, ownership, clobbers, errors, and termination. |

Other dependencies are unresolved indirect or fixed-target calls without supplied opaque identities. Their individual contracts are **documented_only**; no additional identities are invented.

Unresolved dependencies include calls consuming preceding results, calls represented as returning paired 32-bit components, and calls receiving the stack-slot address. None is assumed to preserve globals, stack-associated storage, or memory ownership.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Byte truncation.** A byte publication supplied with `0x1234` stores `0x34`.

2. **Unsigned selector.** A selector of `0xFF` selects address `0x110`, not a negative displacement.

3. **Selector freshness.** If a selector changes from `0x20` to `0x30` between represented rereads, the later destination is `0x41`, not `0x31`.

4. **Conditional mask.** A result whose low word is `0x40000000` takes the low-thirty-bits-zero outcome. A low word of one takes the nonzero outcome.

5. **Narrow argument.** Masking `0x0FFFFFFF` and shifting right by twenty-six yields three.

6. **Earlier stack capture.** If the offset-`0xE0` value is captured as `0xF8000000`, then changed before the later selector read, the associated byte publication still uses `0x1F`, subject to the represented retained-value behavior.

7. **Later stack consumption.** If offset `0x1A0` changes during preceding calls, the contract does not require its entry-time value. The later store consumes its then-sampled value’s low byte.

8. **Store-before-read alias.** For any of the three snapshot regions, index zero causes a zero word store at `0x14` before the snapshot read there. Under ordinary coherent storage without interference, the snapshot is zero.

9. **Distinct snapshots.** If the middle snapshot is `0x11223344` and the later snapshot is `0x55667788`, the later shifted publication uses `0x00556677`; subsequent middle-snapshot uses remain derived from `0x11223344`.

10. **Shared conversion.** If conversion of the shared reference associated with `0x3C` yields `0x11223344`, both destination publications store that 32-bit value despite an intervening change to the shared source. This does not require a 32-bit source access.

11. **Partial effects and repetition.** No rollback is required after a later fault. If the tail continues normally, cycles continue without a successful return; only the first cycle is guaranteed to have the specified zero second argument.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and consumer meaning.
- Complete executable control flow and accurate function boundaries.
- Calling convention, paired-result representation, and secondary register results.
- Signed overflow, address wrapping, alignment, endianness, and fault semantics.
- Original type and access width of the shared reference associated with `0x3C`.
- Stack-frame interpretation, stack clobber rules, and operand sampling order within the later stack-dependent store.
- Callee contracts, pointer retention, and ownership effects.
- Hardware-specific or concurrent observation of accesses.
- Whether the repeating tail is intentional or a recovery artifact.
- Any external error-reporting protocol.

These unknowns do not erase the represented ordering between explicit stores, snapshot reads, calls, and retained-value uses.

## Evidence

Static support consists of the supplied representation’s explicit access types, arithmetic, masks, offsets, call dependencies, stack capture boundaries, conditional selection, and unconditional tail.

Reported instruction-recovery problems, removed blocks, and overlapping global symbols limit the account. Addressed storage is not treated as proof of independent objects. A declaration-free global reference is not assigned an access width solely from its subsequent conversion.

No independent implementation or dependency inspection, runtime observation, or test execution has been performed.
