<!-- Trusted provenance: F-0b0cfbd39b21; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0b0cfbd39b21

## Purpose

F-0b0cfbd39b21 performs a long sequence of dependency invocations, byte-directed memory updates, and 32-bit word accesses, then enters a represented unconditional loop.

No domain-level purpose is established. The evidence does not justify classifying the routine as an allocator, serializer, constructor, device operation, or cleanup mechanism. Repeated offsets suggest structured state, but that is inferred intent, not an established object model.

This contract describes behavior conditional on the supplied static representation accurately reflecting executable operations. Execution of each successive operation also requires preceding dependencies to return and all relevant accesses and control transfers to succeed. The representation reports invalid instruction data and removal of unreachable regions; function boundaries and control-flow recovery are not independently verified.

## Interface

### Explicit arguments

| Position | Represented width and interpretation | Visible role |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use |
| Second | 32-bit uninterpreted value | No explicit use |
| Third | Unsigned 32-bit value | Address derivation, masked record selection, initialization of exposed stack storage |
| Fourth | Signed 32-bit value | Conditional left shift by 10 for subsequent argument construction |

The first two positions cannot be declared irrelevant to every dependency: most dependency interfaces are incomplete.

### Environmental inputs

Additional effective inputs appear outside the four explicit positions:

- An incoming unsigned 32-bit value whose upper 10 bits form an early address base.
- An incoming 32-bit value stored directly to memory.
- An incoming unsigned 32-bit auxiliary value, initially used after a right shift by five.
- Incoming link state used to derive the first dependency target.
- Two 32-bit stack-resident values read without visible initialization here.
- A secondary result-register value used late in address construction.
- Mutable byte state at absolute address 1.
- A global value associated with absolute address 0x3C, converted to 32 bits.

Their initialization, validity, and calling-convention interpretation are documented_only. They are not established additional public parameters.

### Outputs, termination, and access preconditions

No return value is represented. The visible terminal path does not return; it repeats indefinitely unless execution is interrupted, faults, or remains inside a dependency.

Observable outputs are memory accesses and dependency invocations. No completed object, output buffer, success indicator, or error code is established.

Successful progression requires executable dependency targets, readable selector and word locations, writable destinations, and any alignment required by the actual machine. The stack word whose address is exposed must be valid when accessed. No corresponding validation is visible.

## Behavior

### Widths and recurring access rules

Byte accesses are eight bits; ordinary word accesses are 32 bits. Some dependency results are represented as 64 bits and split into low and high 32-bit halves.

Unsigned right shifts introduce zeros. Byte stores retain only the low eight bits. Address calculations are not unbounded arithmetic: this contract uses a conditional 32-bit bit-pattern interpretation for truncating shifts, products, and sums. Signed-looking left shifts and products require instruction-level confirmation before overflow behavior can be guaranteed.

A recurring **selector-directed write** consists of:

- Reading an unsigned byte at a derived base plus 1.
- Writing a byte at the numeric address equal to that selector plus 0x11.

Its destination therefore ranges from 0x11 through 0x110. It is not a write at the original base plus 0x11.

Each displayed selector access is a fresh read unless explicitly described as saved. Calls and earlier stores may change later selectors, including through aliasing. Repeated zero writes remain distinct observable operations.

### Entry and initial selector updates

The upper 10 bits of an incoming unsigned value, obtained by a right shift of 22, become the entry-derived base. Its range is 0–1023.

An initial dependency sequence starts at a target derived from incoming link state. The first explicit argument is the incoming auxiliary value shifted right by five. Later targets are derived from represented code locations. Some returned values are shifted left by two and passed onward.

Following these calls, the routine performs two 32-bit writes, in order:

1. The entry-derived base to that base plus 0x24.
2. A separate incoming 32-bit value to that base plus 0x14.

A later represented 64-bit result controls replacement of the auxiliary value. Replacement occurs exactly when at least one of the result’s lowest 30 bits is set. The replacement is the fourth explicit argument shifted left by 10. Otherwise the incoming auxiliary value is retained. Low-half bits 30–31 and all high-half bits do not satisfy the condition.

The third explicit argument multiplied by 0x200000 forms the initial selector base. The first selector-directed store supplies the low byte of the entry-derived base.

Further calls receive the earlier 64-bit result’s high half, subsequent results, the retained or replaced auxiliary value shifted right by five, and results shifted left by two. Two later fresh reads through the initial selector base each produce a zero-byte store.

Another dependency result is retained in shifted forms. One call receives two copies shifted left by five and one copy shifted left by two. The third explicit argument is copied into a 32-bit stack word for later address exposure.

### Record selection and smaller selector bases

The low 11 bits of the third argument, shifted left by 16, select a record base. There are 2048 possible bases, spaced 65536 bytes apart. This arithmetic does not establish allocated storage.

After intervening calls and another zero-byte write through the initial selector base, three 32-bit words are read in this order:

1. Record offset 8.
2. Record offset 16.
3. Record offset 0.

The offset-0 word multiplied by 1024 becomes a selector base. The routine writes the offset-8 word’s low byte through that base, then later writes its unsigned-right-shift-by-22 value, truncated to a byte, through a fresh selector read.

A previously retained result undergoes left shifts by four and 21, followed by an unsigned right shift by 27. Under the conditional 32-bit interpretation, the resulting value extracts original bits 2–6 and ranges from 0 through 31.

The routine then:

- Writes a dependency-produced byte shifted left by two at that small value plus 3.
- Writes the small value through the current selector base.
- Uses twice the small value as a new selector base.
- Performs two separately selected zero-byte writes through that new base, with calls between them.

The offset-16 record word is shifted right by five. Subsequent left shifts of that retained value supply several call arguments.

### Absolute selectors and word relationships

The routine reads absolute address 1, saves the zero-extended selector, and writes bits 27–31 of an earlier stack-resident word at the saved selector plus 0x11.

After intervening calls, absolute address 1 is read again. The new selector directs a write of the low byte of the other stack-resident word. The second selector need not equal the first.

Following further selected zero writes, another selector is saved as a zero-extended 32-bit value. It participates in these ordered word updates:

1. The saved selector is written at a dependency-indexed word destination.
2. A derived base is written at four times the saved selector plus 0x14.
3. After further calls, the saved selector is written at four times another dependency result plus 0x14.

Later updates repeatedly use two address families:

| Destination | Stored value |
|---|---|
| Sixteen times a dependency result plus 0x14 | Four times that result |
| Four times a dependency result plus 0x14 | A retained earlier value |

These relationships do not establish disjoint records. Reads from the second family can observe preceding writes or dependency effects. One loaded word contributes its unsigned-right-shift-by-22 value, then shifted left by two, to a subsequent offset-0x14 store.

### Offset-0x74 traversal

Using the saved selector multiplied by 0x200000 as a base, the routine:

1. Clears the 32-bit word at offset 0x24.
2. Reads the 32-bit word at offset 0x74.
3. Passes that loaded word and a retained shifted value to a dependency.

After further calls, the loaded word itself is used as a base. Its offset-0x24 word is cleared, then its offset-0x74 word is read and passed to another dependency.

This is pointer-like use, not evidence of ownership or valid allocation.

A later 64-bit result supplies a destination from its high half: four times that half plus 0x14 receives a retained shifted value. The low half is passed to a dependency. Subsequent calls lead to another offset-0x14 write of the same retained value.

### Further byte updates and exposed stack storage

Calls then supply byte values for selector-directed writes through the previously loaded traversal base. Forms include:

- A result shifted left by two, truncated to eight bits.
- A retained result masked to 30 bits, shifted right by 20, then truncated.
- Zero.

Another masked result, shifted right by 21 and doubled, supplies a smaller selector base. Fresh selector reads through it direct further zero and nonzero writes.

Two dependency invocations expose the address of the stack word initialized from the third explicit argument. One receives two zeros and that address; a later one receives two copies of a derived word value and the same address. The evidence establishes neither read-only access nor ownership transfer. Modification or retention by dependencies is unresolved.

More offset-0x14 updates follow, including writes of four-times-result values at sixteen-times-result destinations and propagation of retained values to four-times-result destinations.

### Mapped dependency and offset-0x74 propagation

A retained masked value is reduced to the range 0–15, shifted left by 10, then shifted right by seven. The resulting argument is a multiple of eight from 0 through 120.

F-de87e5a99b91 is invoked once with that value in all three explicit positions. The visible caller does not directly consume its result.

Subsequent unresolved calls produce 64-bit results. For one such result, its low half and high half are supplied separately to a dependency, along with the low half shifted right by eight.

A later 64-bit result supplies a low half written at the mapped-call argument plus 0x74. Its high half shifted left by three contributes to the following call. The same saved low half is subsequently written at four times another dependency result plus 0x74.

### Global snapshot, word narrowing, and late byte writes

Another result supplies two masked quantities: its low 30 bits shifted right by five become an offset-0x14 stored value; shifting those masked bits right by six supplies a selector base.

Byte writes through this base include a returned value shifted left by two, a masked high portion of that retained result, and later updates.

The global associated with absolute address 0x3C is read once and converted to 32 bits. That retained conversion is written twice to the same computed offset-0x14 destination, with dependency calls between the writes. There is no visible second global read for the second store.

Later phases interleave calls with:

- Writes of four-times-result values at sixteen-times-result addresses plus 0x14.
- Reads at four-times-result addresses plus 0x14.
- Repeated stores to saved destinations using retained values.
- Arguments derived from saved words shifted right by eight or 16.
- A store of a saved word shifted right by eight.
- Destinations based on eight times a saved word shifted right by eight.
- Stores of some derived bases into their own offset-0x14 locations.

A secondary result-register value contributes a word value through multiplication by 0x1000000 and a destination through multiplication by 0x4000000, followed by addition of 0x14. Its producer and calling-convention status are not established.

Near the end, a returned value shifted left by two is narrowed to a byte and written at a retained narrowed value shifted right by seven, plus 0x1C. Further selector-directed zero stores occur separately, including one immediately after this direct byte write.

### Unconditional terminal loop

Before the loop, a dependency result is masked to 30 bits and shifted right by 25, producing a value from 0 through 31. After a selector-directed zero store, twice this reduced value is passed to a dependency. The following dependency returns the first iteration’s carried argument.

Each complete iteration has this observable ordering:

1. A leading dependency receives the current carried argument and the retained state shifted unsigned right by eight.
2. Four further dependency calls occur; the fourth produces an intermediate result.
3. The routine freshly reads the loop selector and writes a zero byte through it.
4. Only after that store, a dependency receives the intermediate result shifted left by two.
5. Four further dependency calls occur; the fourth produces the iteration’s final result.
6. Two distinct retained values are formed for the next iteration: the carried argument is the final result shifted left by two, while the retained state is the final result shifted left by 26.

Thus a completed iteration contains ten dependency invocations and one selector-directed zero store. The store precedes the dependency consuming the shifted intermediate result. Reversing these operations would change the contract because that dependency may observe or modify the relevant memory.

The first leading call uses the pre-loop returned argument without the loop-end left shift. Its second explicit argument is zero because the initial retained state is at most 31 before shifting right by eight.

For later iterations, the first explicit argument is the preceding final result shifted left by two. The second is the preceding final result shifted left by 26 at 32-bit width, then shifted unsigned right by eight. Equivalently, under that interpretation, the latter depends on the final result’s lowest six bits, moved to bits 18–23.

The leading call’s represented target differs between the first and subsequent iterations because target-calculation state is replaced inside the loop. The caller retains the loop’s selector-base calculation, but rereads the byte at that base plus 1 every iteration.

No visible condition exits the loop.

## Side effects

Direct side effects include byte writes, 32-bit word writes, record and traversal reads, absolute selector reads, a global-derived read, and exposure of a stack-word address. Dependencies may add arbitrary effects not established here.

No allocation, release, reference counting, locking, rollback, or ownership transfer is established. Numeric pointer-like use alone grants no ownership.

The routine is not established as atomic, reentrant, thread-safe, idempotent, or transactional. Earlier effects may remain visible if a later dependency faults, fails to return, or transfers control elsewhere. No explicit error handling or recovery is represented.

## Dependencies

**F-de87e5a99b91** has one visible invocation with three identical explicit arguments, each a multiple of eight from 0 through 120 under the stated arithmetic interpretation. Its internal effects, memory ownership behavior, and failure behavior are documented_only.

Other dependencies lack supplied opaque identities and verified interfaces. They are not assigned invented function IDs here. Most are indirect calls; another unresolved target is directly represented. Some produce 32-bit values, some represented 64-bit values, and some receive an exposed stack address.

No dependency may be assumed pure, globally preserving, memory preserving, or responsible for releasing storage. Calls with no recovered explicit arguments do not establish zero-argument interfaces. Unused results do not establish absence of effects.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

1. **Conditional replacement:** A 64-bit result containing only low-half bit 30 does not replace the auxiliary value. Setting low-half bit 0 does.

2. **Selector destination:** A selector of 0xFF directs the byte store to 0x110. A supplied value of 0x1234 stores 0x34.

3. **Fresh selectors:** If an intervening dependency changes a selector from 2 to 9, successive selected stores target 0x13 and 0x1A. Caching the earlier selector is not equivalent.

4. **Masked record selection:** Third-argument values 0x00000001 and 0x00000801 select record base 0x00010000. They need not behave identically elsewhere because the full argument has other uses.

5. **Mapped-call boundary:** A reduced value of 15 produces three arguments of 120 to F-de87e5a99b91; zero produces three zeros.

6. **Global snapshot:** If the retained 32-bit global conversion is 0xAABBCCDD, both snapshot-based writes supply that value even if intervening calls change the global.

7. **Loop access ordering:** If the loop’s fresh selector is 9, the zero store to 0x1A occurs before the dependency consuming the intermediate result shifted left by two. That dependency may therefore observe the zero, absent other intervening effects.

8. **Distinct loop recurrences:** If an iteration’s final result is 1, the next leading call receives first argument 4 and second argument 0x00040000 under 32-bit arithmetic. The retained state before its right shift is 0x04000000.

9. **Loop truncation:** If the final result is 0x40, the next first argument is 0x100, but the retained left-shift-by-26 state truncates to zero, making the second argument zero.

10. **Continuation:** If all calls return and accesses succeed, completing a terminal-loop iteration leads to another iteration, not a return.

## Uncertainties

The following remain documented_only:

- Executable accuracy of the represented function boundary and control flow.
- Initialization and meaning of incoming register-derived and stack state.
- Most dependency identities, signatures, clobbers, and failure modes.
- Instruction-level semantics of signed-looking overflowing arithmetic.
- Endianness, alignment behavior, address mappings, and alias relationships.
- The original access width and overlapping-symbol interpretation of the global associated with 0x3C.
- Whether low addresses denote usable storage or representation artifacts.
- Whether dependencies retain or later access the exposed stack address.
- Runtime reachability of the terminal loop.

Repeated offsets suggest structured records; repeated call patterns suggest transformed control flow. Neither inference establishes additional guarantees.

## Evidence

The evidence is the supplied static representation and dependency map. No runtime tests, instruction inspection, dependency-body inspection, or implementation access have been performed.

Established static observations include represented access widths, explicit argument construction, direct-access ordering, the low-30-bit conditional, stack-address exposure, the mapped dependency invocation, and the unconditional terminal loop.

The loop evidence specifically places the selector read and zero store before consumption of the shifted intermediate result. Its final result separately supplies the next carried argument through a left shift by two and the next retained state through a left shift by 26.

Invalid instruction data, removed unreachable regions, and overlapping global symbols limit confidence in executable correspondence. All acceptance examples remain conditional on the represented operations and stated width interpretation.
