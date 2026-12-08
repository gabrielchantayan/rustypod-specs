<!-- Trusted provenance: F-6bdeac5aed82; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6bdeac5aed82

## Purpose

F-6bdeac5aed82 performs an ordered sequence of dependency invocations, selector-directed byte stores, and computed-address accesses, then enters an unconditional loop.

No application-level purpose is established. Repeated offsets and scale factors suggest structured-state manipulation, but do not establish an object model, initialization protocol, allocation scheme, serialization format, or device interface.

This contract describes the supplied static representation. Its applicability to execution is conditional on the accuracy of recovered instructions, function boundaries, and control flow. Reported recovery warnings limit that assurance.

## Interface

### Nominal inputs

| Position | Represented width | Established use |
|---|---|---|
| First | 32 bits | No explicit use in the body |
| Second | 32 bits | No explicit use in the body |
| Third | Unsigned 32 bits | Forms selector-source addresses and a table base; copied into stack storage |
| Fourth | Signed 32 bits | Shifted left by 10 when an early condition is satisfied |

The apparent non-use of the first two inputs does not establish that their incoming machine locations are irrelevant to dependencies. The complete calling convention and dependency argument lists are unknown.

Additional entry state supplies:

- An unsigned 32-bit quantity whose upper 10 bits form an early base.
- A 32-bit value stored at that base plus `0x14`.
- An unsigned 32-bit quantity used in shifted dependency arguments.
- Incoming link-related state used to derive the first call target.
- Two incoming stack-resident 32-bit values used in later byte stores.

A later dependency supplies an additional result channel used independently of its ordinary represented result. The ABI meaning of that channel is unknown.

### Output and continuation

No ordinary return value or normal return path is represented.

Every later phase is conditional on preceding dependencies returning and memory operations completing. If execution reaches the terminal loop and its operations continue normally, the function remains in that loop indefinitely.

### Widths and arithmetic

Selectors are unsigned 8-bit values. Explicitly typed word reads and writes in the described computed-address operations are 32 bits.

**The global-value capture associated with address `0x3c` is an exception to any general read-width claim.** Its value is converted to an unsigned 32-bit quantity, but its declaration and underlying access width are not supplied. The two subsequent destination stores are explicitly 32 bits. The conversion does not establish a 32-bit source read.

Some dependency results are represented as 64-bit quantities whose low and high 32-bit halves are consumed separately. These may instead represent paired machine result channels.

Unsigned right shifts are logical. Byte stores retain the low 8 bits of their payloads. Address calculations and reductions below use a fixed-width 32-bit interpretation: multiplication and left shifts discard bits above bit 31, and address sums wrap modulo \(2^{32}\). This is an interpretation of the representation, not a portable signed-arithmetic guarantee. Signed shifts and overflow, including the fourth input shifted left by 10, have unresolved language-level semantics outside that model.

Byte order, alignment requirements, atomicity, memory permissions, and low-address mappings are unknown. Successful continuation requires usable accesses and call targets; the body does not validate those prerequisites.

## Behavior

### Ordering, fresh reads, and retained values

Explicit calls and memory operations retain their represented order. A dependency invocation with no displayed arguments is still an observable invocation; the empty display does not establish a zero-argument interface.

A recurring selector-directed update:

- Reads an unsigned byte at a specified source base plus 1.
- Writes one byte at the resulting selector plus `0x11`.

Destinations therefore range from `0x11` through `0x110`, inclusive.

Each occurrence rereads its selector unless capture and reuse are explicitly stated. Identical source expressions do not guarantee identical selectors: intervening dependencies may change memory.

Captured values are distinct from subsequent contents of their source locations. Reusing a capture does not reread its source. Dependencies are not assumed to preserve globals, selectors, exposed stack storage, or other memory.

### Entry and early selector phase

The early base is the incoming auxiliary unsigned quantity shifted right by 22, giving a value from 0 through 1023.

Seven dependency invocations precede the first explicit stores. The first target derives from incoming link-related state and receives the auxiliary call quantity shifted right by 5. A later invocation in this group receives a preceding result shifted left by 2.

The first explicit stores occur in this order:

1. Store the early base as 32 bits at early base plus `0x24`.
2. Store the other incoming auxiliary value as 32 bits at early base plus `0x14`.

Five more invocations precede a represented 64-bit result. Only its low 30 bits determine the early condition. If any of those bits is nonzero, the auxiliary call quantity becomes the fourth nominal input shifted left by 10. Otherwise its original value remains.

The third input multiplied by `0x200000` forms the early selector-source base. A fresh selector directs a byte store of the early base’s low byte. The high 32-bit half of the wide result is then passed to a dependency. Another invocation receives a preceding result together with the current auxiliary call quantity shifted right by 5.

Further calls are interleaved with three selector-directed zero stores using the same early source expression. Each store rereads its selector.

During this phase, a retained dependency result supplies three displayed arguments: two copies shifted left by 5 and one copy shifted left by 2. Before that invocation, the third nominal input is copied into a 32-bit stack slot. A separate derivation of the retained result is kept for compact indexing.

The stack slot’s address is exposed later. Its initial contents do not establish its contents after exposure.

### Table-derived phase

The table base is the third input’s low 11 bits shifted left by 16. It ranges from zero through `0x07ff0000`, in multiples of `0x10000`.

Three explicitly 32-bit table reads occur in this order:

| Offset | Retained use |
|---|---|
| `0x08` | Byte payloads from the captured value and its logical right shift by 22 |
| `0x10` | Shifted dependency arguments and further address derivations |
| `0x00` | Multiplication by `0x400` to form a selector-source base |

No validity, size, or bounds check precedes these reads.

The capture from offset `0x08` supplies its low byte to a selector-directed store. After intervening calls, it supplies the low byte of its right shift by 22 to another store. Both use the table-derived selector source, with a fresh selector read for each store.

The earlier retained dependency result also produces a compact index ranging from 0 through 31. A byte-valued dependency result shifted left by 2 is stored directly at compact index plus 3. The compact index is then stored through a freshly read table-derived selector.

The capture from offset `0x10` is shifted right by 5 before further left shifts. One resulting 32-bit quantity has its low 22 bits clear. Consequently:

- Masking it with `0x3fffff` and multiplying by `0x20` yields zero.
- Shifting it left by 23 yields zero.

These reductions are independent of table contents under the stated arithmetic model. Two subsequent selector-directed zero stores use twice the compact index as their source base.

### Incoming-stack and low-memory phase

One incoming stack value is captured before intervening dependency invocations. The byte associated with address `0x01` is then captured as a selector. The upper five bits of the captured stack value are stored at that selector plus `0x11`.

After further calls, the selector at address `0x01` is read again. This fresh selector directs a store of the other incoming stack value’s low byte.

The first captured low-memory selector is passed to a dependency in unscaled, doubled, unscaled, and quadrupled forms. It also determines a base equal to the selector multiplied by `0x20`, ranging from 0 through 8160.

Subsequent zero stores use the algebraically zero source base identified above; their selector reads therefore occur at address `0x01`.

Another selector is explicitly captured there and used to:

- Store zero at captured selector plus `0x11`.
- After intervening calls, store the captured selector as a 32-bit value at four times a new result plus the earlier selector-derived base.
- Store that earlier base at four times the captured selector plus `0x14`.

Further stores reuse this captured selector without rereading address `0x01`, including a result-indexed store at four times a later result plus `0x14`.

### First scaled capture and propagation

A dependency result causes a 32-bit store of four times that result at sixteen times that result plus `0x14`. Immediately afterward, with no intervening call, the function reads 32 bits at four times the same result plus `0x14`. This read is the **first scaled capture**.

The addresses can alias under 32-bit arithmetic. The read follows the store and therefore observes post-store state, subject to the environment’s memory semantics.

After intervening calls, the first scaled capture is logically shifted right by 22 and then left by 2. That derived value is stored at four times another result plus `0x14`. The original source is not reread.

Further updates propagate retained scaled results. A store at sixteen times one result plus `0x14` is followed, across dependency invocations, by a store of its retained four-times-result payload at four times another result plus `0x14`. Intervening dependencies may change either destination.

### Chained bases and byte updates

The captured selector multiplied by `0x200000` supplies a base for a zero store at offset `0x24`. Immediately afterward, a 32-bit read at offset `0x74` supplies a second base.

After calls, zero is stored at second base plus `0x24`. A fresh 32-bit read at second base plus `0x74` supplies a dependency argument. This is a separate access, not reuse of the preceding capture.

A later represented 64-bit result is split:

- Its high half indexes a 32-bit destination at four times that half plus `0x14`.
- Its low half is passed to another dependency.
- The stored payload is an earlier retained result shifted left by 23.

Another result-indexed store repeats that retained payload.

Selector-directed byte updates using the second base subsequently store:

- A captured result shifted left by 2.
- The low byte of that same result masked to 30 bits and shifted right by 20.
- Zero.

Each update reads a fresh selector.

Another result masked to 30 bits supplies a selector-source base equal to twice its right shift by 21, and a compact extraction equal to its right shift by 26. The compact extraction ranges from 0 through 15.

Calls and fresh-selector stores continue. The stack slot initially containing the third input is passed by address to two dependencies: once alongside two displayed zeros, and once alongside two identical scaled-result arguments. Its subsequent contents are unknown.

### Identified dependency and subsequent captures

F-de87e5a99b91 receives three identical displayed arguments. Each is the earlier 4-bit extraction multiplied by 8, hence a multiple of 8 from 0 through 120. Its ordinary result is not explicitly consumed.

Nearby selector updates use distinct source expressions, including:

- The 4-bit extraction itself.
- Another compact extraction multiplied by `0x400000`.
- An earlier result shifted left by 2 and then multiplied by `0x400`.

These sources are not interchangeable.

After further calls, a represented 64-bit result supplies a low half stored as 32 bits at the compact argument value plus `0x74`. Its high half shifted left by 3 supplies two displayed arguments to a subsequent invocation, together with two copies of the low half. The captured low half is later stored at four times another result plus `0x74`.

A subsequent result masked to 30 bits and shifted right by 5 supplies a payload for scaled stores. A separate right shift by 6 determines a selector-source base. Byte updates using this source continue to read fresh selectors across calls.

### Global-value capture at `0x3c`

The global associated with address `0x3c` supplies one captured value, converted to an unsigned 32-bit quantity.

The global’s declaration, underlying type, read width, and memory-access semantics are not supplied. This capture must not be specified as a known 32-bit read. In particular, conversion of a potentially wider value to 32 bits does not make its underlying access equivalent to reading only 32 bits at that address.

The converted capture is stored as 32 bits at a destination formed from an earlier retained result shifted right by 7, multiplied by 4, and offset by `0x14`. It is also supplied to a dependency. After intervening calls, the same converted capture is stored again at the same retained destination.

There is no second explicit evaluation of the global value for these two stores. Changes to the global after capture do not by themselves change the retained payload.

### Later primary and secondary captures

A later dependency result produces another immediate pair:

- Store four times the result as 32 bits at sixteen times the result plus `0x14`.
- Read 32 bits at four times the result plus `0x14`.

This read is the **later primary capture**, distinct from the first scaled capture. The result shifted left by 26 is retained separately.

After calls, the original sixteen-times-result destination is written again with the retained four-times-result payload.

A subsequent result produces the same store/read address pattern. Its read is the **later secondary capture**. After intervening calls, that secondary capture shifted right by 8 is stored back at its four-times-result address plus `0x14`, without rereading the capture source.

The primary capture remains distinct and supplies:

- Its right shift by 16 to several dependency arguments.
- Its right shift by 8 multiplied by 8 as a derived address component.
- Its right shift by 24 for later stores and byte-address derivations.

Later updates include repeated writes to retained destinations, scaled-result stores at derived bases plus `0x14`, and self-base payloads. An additional dependency result channel supplies a value multiplied by `0x01000000`, stored at that channel multiplied by `0x04000000` plus `0x14`; that payload is subsequently propagated to another result-indexed destination.

A direct byte store uses primary capture shifted right by 31 plus `0x1c`, yielding address `0x1c` or `0x1d`. Its payload is the low byte of a later result shifted left by 2. Separate selector-directed updates continue.

### Terminal loop

Before loop entry, a retained result shifted left by 2 and multiplied by `0x400` defines the terminal selector-source base. Under 32-bit arithmetic, this equals that result shifted left by 12.

**The loop does not update this base.** Every iteration rereads the selector at the same base plus 1. Dependencies may modify that byte, so destinations may still vary.

A separate pre-loop result, masked to 30 bits and shifted right by 25, initializes loop state to 0–31. Twice that state is passed to a dependency. A following invocation supplies the first iteration’s carried argument.

Each iteration contains ten dependency invocations:

1. A first invocation receives the carried argument and loop state shifted right by 8.
2. Four invocations with no displayed arguments follow.
3. A fresh terminal selector directs a zero-byte store.
4. The fifth invocation’s result shifted left by 2 is passed to the next invocation.
5. Four more invocations follow.

The final result shifted left by 2 becomes the next carried argument; shifted left by 26, it becomes the next loop state.

The first iteration’s shifted-state argument is zero. Subsequently, it contains the preceding final result’s low six bits positioned at bits 18–23. The represented first-call target differs between initial entry and backedge context.

No exit condition or normal return is represented.

## Side effects

Explicit effects include low-address byte writes, computed-address 32-bit reads and writes, incoming-stack reads, one global-value capture of unknown underlying access width, exposure of a local stack-slot address, and indefinitely repeated invocations and byte stores after loop entry.

No allocation, release, reference counting, ownership transfer, or cleanup operation is explicitly established. Passing a stack address does not establish ownership transfer or safe retention beyond the storage lifetime.

No explicit rollback is represented. Dependencies could nevertheless restore or reverse earlier changes; routine-wide irreversibility is not established.

No explicit error return, bounds check, null check, validation branch, or recovery path is represented. Invalid accesses and call targets have environment-dependent consequences.

## Dependencies

### F-de87e5a99b91

One represented invocation supplies three identical 32-bit arguments, each in 0–120 in steps of 8. Its ordinary result is not explicitly consumed.

Its termination, errors, memory effects, global preservation, and ownership behavior are unknown.

### Unresolved dependencies

Other invocations have no supplied opaque dependency IDs; their identities remain documented_only.

They include an incoming-state-derived target, numerous computed targets, and invocations with incomplete displayed argument lists. Empty displayed lists do not establish argument counts.

No dependency is assumed to preserve global values, selectors, exposed stack contents, or other memory, or to acquire or release ownership. Wide results are not confirmed scalar ABI return types.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Condition width.** An early wide result whose low half is `0x40000000` does not replace the auxiliary call quantity, regardless of its high half. A low half of 1 does.

2. **Table base.** Third inputs sharing their low 11 bits select the same table base. Their complete executions need not match because other expressions use different input bits.

3. **Selector range.** Selector `0xff` directs its byte store to `0x110`.

4. **Fresh selector reads.** If a dependency changes a selector from 2 to 7 between updates, those updates target `0x13` and `0x18`.

5. **Immediate ordering.** For a scaled result of 1, the paired store writes 4 at `0x24`, then reads at `0x18`. For result zero, both addresses are `0x14`; the read follows the zero store.

6. **First capture retention.** A first scaled capture of `0xffc00000` produces the later payload `0x00000ffc`, even if a dependency subsequently changes its source memory.

7. **Distinct later captures.** A secondary capture of `0x12345678` produces writeback `0x00123456`. Primary-derived arguments still use the separate primary capture.

8. **Converted global reuse.** If the global-value capture converts to `0x89abcdef`, both associated 32-bit stores use `0x89abcdef`, despite intervening changes to the global. This criterion does not prescribe the source access width.

9. **Conditional wider global.** If the unknown global type is a 64-bit unsigned integer and its captured value is `0x1234567889abcdef`, conversion yields `0x89abcdef`. This conditional example does not establish a 64-bit declaration or permit replacing its underlying access with a 32-bit read.

10. **Identified dependency range.** A 4-bit extraction of 15 gives F-de87e5a99b91 three displayed arguments of 120.

11. **Fixed terminal source.** A retained pre-loop result of 3 gives terminal selector address `0x3001` on every iteration. A final iteration result of 5 changes the next carried argument to 20 and shifted-state argument to `0x00140000`, not the selector address.

12. **Nontermination.** Normal completion of every dependency and access after loop entry does not produce a normal return.

## Uncertainties

The following remain documented_only:

- Application intent, function-boundary accuracy, and recovered control-flow completeness.
- Calling convention, complete dependency arguments, and auxiliary-state initialization.
- Validity and meaning of computed addresses and targets.
- The declaration, underlying type, and access width of the global associated with `0x3c`.
- Endianness, alignment, concurrency, volatile behavior, and atomicity.
- Dependency errors, ownership, memory effects, restoration behavior, and nonlocal transfers.
- Whether represented wide results are scalar returns or paired result channels.
- Actual fault, interruption, and termination behavior.

Reported overlapping globals make the unknown global read width material: a wider capture may involve storage or access effects not represented by a 32-bit read. No equivalence between those accesses is established.

Structured-state manipulation remains inferred intent only. No object types or field meanings are established.

## Evidence

Established static evidence comprises the supplied representation’s nominal widths, explicit typed accesses, arithmetic, dependency ordering, conditional branch, retained captures, conversion of the global value to unsigned 32 bits, and unconditional loop.

The representation establishes two 32-bit stores reusing that converted global capture. It does not supply the global declaration or establish its underlying read width.

Reported bad instruction data, removed unreachable regions, and overlapping global representations limit confidence in complete recovery of executable behavior.

Ranges, zero reductions, and alias examples are derived under the stated 32-bit arithmetic interpretation. No implementation access, dependency inspection, runtime execution, or tests have been performed.
