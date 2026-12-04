<!-- Trusted provenance: F-f092acf396cf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f092acf396cf

## Purpose

F-f092acf396cf performs an ordered sequence of indirect calls, global accesses, and computed-address memory updates, then enters an unconditional loop.

**Established static evidence:** the supplied representation identifies access widths, repeated stores, selected call arguments and results, distinct global samples, and a final loop without a visible exit.

**Inferred intent:** repeated clearing and alternating writes may indicate initialization or control activity. No particular device, object, protocol, or application purpose is established.

**documented_only:** the complete calling convention, dependency behavior, memory mapping, and fidelity of several address and arithmetic expressions remain unresolved.

This contract describes reached operations. A dependency that does not return, or an access that cannot complete, can prevent every subsequent operation. No successful completion of the entire prefix is assumed.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption is visible. |
| Second | Opaque 32-bit value | No explicit consumption is visible. |
| Third | Pointer to a signed 16-bit quantity | Supplies a numeric address for multiplication and shifting; also receives a direct 16-bit store. |
| Fourth | Opaque 16-bit value | Supplies repeated opening halfword stores. |

The third argument is not used as an ordinary array base. Multiplying its numeric address by 64 or 128 does not mean advancing by that number of elements.

The absence of explicit uses of the first two arguments does not establish their irrelevance to dependencies operating under an incompletely represented calling convention.

### Additional incoming and result state

The visible four-argument interface is incomplete for executable invocation:

- An incoming control-address value contributes to the first indirect-call destination.
- An additional incoming 32-bit quantity supplies a value shifted left by four to the first call.
- An additional incoming signed 16-bit quantity supplies opening store data after a left shift by five.
- Several later operations consume secondary call-result state, including addresses and word-sized values not expressed as ordinary primary returns.
- Some results are represented as 64-bit quantities whose low and high 32-bit halves are consumed separately.

A represented 64-bit result does not by itself establish a single application-level 64-bit return value.

### Outputs and preconditions

No explicit return value or normal return is visible. If all reached calls return and all reached accesses complete, execution repeats indefinitely in the final loop.

For any executable prefix, the environment must supply executable indirect-call destinations, compatible calling conventions, and accessible memory at every reached address with the required width and alignment. Returned address-like values must remain usable through their actual accesses.

No visible validation enforces these preconditions. Accessibility of the third-argument address does not establish accessibility of any scaled address.

## Behavior

### Widths, arithmetic, and layout

Byte, halfword, and word operations have represented widths of 8, 16, and 32 bits respectively. Narrow stores retain the corresponding low bits. Explicitly unsigned right shifts operate on unsigned 32-bit bit patterns.

Address arithmetic includes multiplication, addition, masking, and shifts. Several expressions shift signed quantities or convert pointers to signed integers. Negative operands, signed overflow, pointer conversion, and address wraparound are **documented_only**. Mathematical examples below are conditional on defined arithmetic and suitable address interpretation; they do not impose portable unbounded or modulo arithmetic on unresolved expressions.

No byte order is established. A halfword or word access is not specified as an ordered series of byte accesses.

Offsets 0, 1, 4, 12, 17, 20, and 28 identify individual accesses, not complete object layouts. Reads at offsets 0 and 4 and address passing at offset 12 suggest a descriptor-like arrangement, but that interpretation establishes neither a structure type nor ownership.

### Opening calls and halfword stores

Four indirect calls precede the first direct store. D-001 and D-003 receive the numeric third-argument address shifted left by one. D-001 also receives the additional incoming word shifted left by four. D-003 additionally receives the previously calculated doubled address. D-002 and D-004 have no explicit arguments in the representation.

Let **P** denote the numeric third-argument address for the following table only.

| Store order | Destination | Halfword data |
|---|---|---|
| 1 | 2 × P | Fourth argument |
| 2 | P | Low 16 bits of the incoming signed halfword shifted left by five |
| 3 | 128 × P | Fourth argument |
| 4 | 64 × P | Low 16 bits of the incoming signed halfword shifted left by five |
| 5–10 | Three pairs: 128 × P, then 64 × P | Fourth argument, then low 16 bits of P shifted left by seven |
| 11–18 | Four pairs: 128 × P, then 64 × P | Zero, then low 16 bits of P shifted left by seven |

These are eighteen separate stores in the indicated order. Equal destinations or equal data do not collapse the access trace.

### Address-seed sampling and clearing

After the opening stores, the address-seed global is read **three times before the first zero store**. Label those successive samples first, second, and third; these labels do not require different values.

The resulting six halfword zero stores occur in this order:

| Store order | Destination source | Scale |
|---|---|---|
| 1 | Third sample | 64 |
| 2 | Second sample | 32 |
| 3 | First sample | 1,048,576 |
| 4 | First sample | 524,288 |
| 5 | First sample | 1,048,576 |
| 6 | First sample | 524,288 |

There is no visible call or zero store between those three samples. Nevertheless, the representation contains three reads, not one reusable read. The final four destinations use the first captured sample without another visible seed read.

The function next clears a separate reset-related global before continuing into call-driven updates.

### Intermediate call-driven updates

The next region interleaves indirect-call sequences, repeated clearing of the reset-related global, and halfword writes through result-derived addresses.

Established dependencies include:

- Zero-valued argument groups passed to calls.
- Call results reused after intervening calls.
- Low and high 32-bit result halves passed separately.
- High result halves shifted left by sixteen to form numeric address bases.
- Halfword stores at twice such a base.
- Halfword stores at a base plus its low 24 bits shifted right by fourteen.
- Returned offsets added to bases scaled by 256.
- Repeated stores to scaled addresses and to addresses supplied through secondary result state.

These transformations do not establish array indexing or any known allocation layout.

Under a conventional 32-bit bit-vector interpretation, several data expressions have zero low halfwords: a value already shifted left by sixteen still has zero low sixteen bits after further left shifts. That observation does not remove the stores or resolve the signed-expression uncertainties.

A later clearing sequence explicitly derives zero-valued bases and performs repeated halfword zero stores whose destinations reduce to numeric address zero. No null-address check is visible. Whether those accesses fault, reach mapped storage, or reflect an inaccurate recovered interface is **documented_only**.

### Selector-directed byte updates and word storage

A substantial later region alternates indirect calls with byte and word accesses.

Many byte stores use an unsigned selector read from a computed location. The destination is numeric address **selector + 17**. An eight-bit selector therefore selects an address from 17 through 272 inclusive.

Data for these stores includes:

- Zero;
- Low bytes of shifted call results;
- Low bytes of words read elsewhere;
- Bytes obtained by unsigned high-order right shifts.

Selector locations include numeric address 1 and addresses formed from captured values, scaled bases, or secondary result state. Repeated occurrences often read the selector again after calls. Neither the selector nor its selected destination is globally stable.

Other byte operations include ordered pairs of writes at offsets 17 and 1 from a common base, a write at offset 28 from a scaled base, and a location written with 8 and later 5 with dependencies between those writes.

Numerous 32-bit stores use computed bases plus 20. Scales include 4, 8, 16, 128, 512, and larger factors. Data includes zero, selectors, shifted values, captured results, and words read from other locations. The shared offset does not establish a common object type.

Word reads from low numeric storage recur. In particular, storage at numeric address 68 is read on separate occasions; its earlier contents cannot substitute for later reads across dependencies.

Where a single represented expression contains both a selector read and a separate data-source read, both must precede the store. Their relative machine-level read order is not independently established.

### Scratch-global assignment, captures, and fresh reload

The scratch global has three distinct later read dependencies. They must not be treated as interchangeable.

**Initial assignment and earlier capture.** Earlier in the prefix, the function assigns the scratch global an expression derived from a captured unsigned zero. That assignment writes zero. Much later, after a computed word store, the function reads the scratch global into a captured 32-bit quantity. Intervening calls separate that earlier zero assignment from this read.

The captured quantity survives another sequence of calls and supplies word-store data after a left shift by five. The data depends on the earlier sample, not on a fresh scratch-global read at the eventual store. Dependency mutation can therefore make the captured value nonzero or make current global contents differ from the captured value.

**Later clear and second capture.** In a later region, the function explicitly assigns zero to the scratch global. It then performs five indirect calls and a computed 32-bit zero store before reading the scratch global again. The zero store precedes this read and could matter if storage aliases.

This second captured value is retained across further calls and supplies:

- A low-byte store through a separately read global address base plus 17;
- A call argument shifted left by two;
- A later call argument shifted right unsigned by six;
- A later byte store using its unsigned right shift by twenty-two.

The address-base global is read again for the later byte store. Neither that base nor the scratch sample is guaranteed to remain zero or unchanged across dependencies.

**Still later fresh read.** After additional calls, the function reads a word through an address derived from the captured address base scaled by 64, then performs a word store using that newly read word as both address contributor and data.

Only after that store does it freshly read the scratch global. This fresh value supplies an address base scaled by **33,554,432**, or **2^25**. The scaled base is captured before another sequence of calls; the subsequent word store targets that base plus 20 and stores the previously read word.

This third read is not a reuse of either earlier sample. Conversely, changes after this third sample do not automatically change its already captured destination.

### Supervisor-call global assignment

Near the final transition, D-005 produces a value consumed as an **unsigned 32-bit result**. The function shifts it right by eighteen and assigns the result to the supervisor-call global.

The assigned value ranges from 0 through 16,383 inclusive. It is not necessarily zero.

The assignment occurs before subsequent indirect calls and selector-directed zero stores. The first following call visibly receives the shifted value in three argument positions. A later call receives that captured value shifted left by three and shifted right unsigned by nineteen; the latter argument is necessarily zero because the captured value has at most fourteen significant bits.

The global assignment remains an observable side effect even if subsequent dependencies overwrite the global. Later computation of another right-shifted result does not establish another assignment to this global.

### Final transition and indefinite repetition

The remaining prefix performs further computed word stores. Immediately before the loop, a call result is shifted left by two to form a 32-bit quantity. The function reads the selector byte at numeric address 1 and writes the low byte of that quantity to selector + 17.

The loop then repeats without a visible exit:

- Five ordered indirect calls precede a fresh selector read at numeric address 1.
- The associated byte store targets the newly observed selector + 17.
- Five further ordered indirect calls precede calculation of the next call-derived quantity shifted left by two.

The first group receives the current shifted quantity and the previously sampled selector shifted left by eighteen. The second group begins with an argument derived from the immediately preceding call result shifted left by two.

The first in-loop byte store uses the low byte of the initial captured quantity shifted right unsigned by twenty-two. At the end of that iteration, this byte-data contributor is explicitly set to zero. Every later in-loop byte store therefore writes zero if reached.

The selector and other call-derived arguments continue to change independently. Zero byte data does not imply zero call arguments or a fixed destination.

## Side effects

Established effects are indirect calls and direct memory reads and writes. No file, network, console, or application event interface is identified.

Repeated accesses retain their represented order and multiplicity. In particular, the three seed reads, scratch captures, repeated clearing stores, and supervisor-call global assignment must not be reduced to an assumed final memory state.

Computed destinations may alias globals, selector storage, later read locations, one another, or dependency-accessible storage. No alias rejection is visible. Textual sequencing does not establish atomicity, memory barriers, or inter-thread visibility.

No allocation, release, retention, or ownership transfer is positively identified. Returned addresses are subsequently used, but use does not prove ownership. Passing an address does not establish whether a dependency retains or releases it. Lifetimes and access rights must support actual uses; stronger guarantees are **documented_only**.

There is no visible error result, rollback, exception handler, validation, or retry policy. An interrupted prefix can leave all earlier effects in place.

## Dependencies

Only F-f092acf396cf has a supplied canonical function identity. The following opaque IDs label selected unresolved call occurrences:

| ID | Occurrence |
|---|---|
| D-001 | First opening indirect call |
| D-002 | Second opening indirect call |
| D-003 | Third opening indirect call |
| D-004 | Fourth opening indirect call |
| D-005 | Producer of the unsigned result later shifted into the supervisor-call global |

These are occurrence identifiers, not established distinct function identities. Other indirect-call occurrences remain unresolved.

No dependency is established to preserve globals, selector storage, pointed-to memory, or secondary machine state. Apparent argument-free calls may consume state omitted from the explicit interface. No general return guarantee, success convention, memory-ownership rule, or stable result-address lifetime is supplied.

## Acceptance examples

These are conditional static deductions, not executed tests.

### Opening transactions

With defined address arithmetic and accessible destinations, a fourth argument of 0xBEEF produces the corresponding opening halfword transactions. Subsequent zero stores do not remove those earlier transactions from an observable trace.

For a third-argument numeric address of 0x1000, the first destination is 0x2000; the 64-times and 128-times destinations are 0x40000 and 0x80000. Adjacent-element addressing would not satisfy this behavior.

### Three seed samples

If the three seed reads yield 1, 2, and 3 respectively, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

If all three reads yield the same value, the same sampling and store rules apply. Equality of results does not eliminate two reads.

### Distinct scratch dependencies

If the earlier scratch capture observes 3, the later shifted word data is 96, assuming defined arithmetic, even if a dependency changes the scratch global before that store.

If the later clear is followed by dependency mutation and the second capture observes 0x00400041, its low-byte store writes 0x41, its unsigned right shift by six supplies 0x00010001, and its later high-order byte expression supplies 1.

If the still later fresh scratch read observes 2, its captured scaled base is 0x04000000 and the associated word-store destination is 0x04000014. Earlier scratch samples do not select that destination.

### Nonzero supervisor assignment

If D-005 returns 0x80000000, the supervisor-call global receives 0x2000 before the subsequent calls and selector-directed stores. If it returns 0xFFFFFFFF, the assignment is 0x3FFF. Treating this assignment as unconditional clearing is incorrect.

### Selector and loop behavior

A selector of 0x7F directs its associated byte store to 0x90. A later selector read must still occur where represented.

If the initial final-loop quantity is 0xFFC00000, the first in-loop store writes 0xFF. Every later in-loop store writes zero, but destinations may differ.

### Interrupted execution

A nonreturning dependency requires no later direct writes. An inaccessible computed destination has no specified graceful rejection or restoration behavior.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and additional incoming state;
- Dependency identities, effects, termination, and ownership behavior;
- Exact declaration widths and overlaps of incompletely typed global storage;
- Signed shifts, overflow, pointer conversion, and address wraparound;
- Alignment, byte order, low-address mapping, and control-storage semantics;
- Object extents and storage lifetimes;
- Concurrency, interrupts, reentrancy, and external mutation;
- Fidelity of suspicious computed and low-address accesses.

Notices about omitted unreachable regions and overlapping global symbols limit confidence. They do not supply behavior for omitted regions or justify merging distinct accesses.

## Evidence

The contract is grounded only in the supplied static representation. Embedded comments, the prior draft, and reviewer feedback are not independent behavioral authority.

Direct static evidence supports the three ordered seed reads and their destination dependencies; the scratch global’s separate assignments, captures, and reload; the unsigned right-shifted supervisor-call assignment; repeated access widths and ordering; and the unconditional final loop.

Application purpose and unresolved dependency or machine semantics are not promoted to guarantees. No implementation access, runtime execution, smoke run, or runtime tests have been performed.
