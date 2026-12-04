<!-- Trusted provenance: F-ecd24f705ca9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ecd24f705ca9

## Purpose

F-ecd24f705ca9 performs an ordered sequence of indirect calls and computed-address memory accesses, then enters an unconditional repeating phase. No normal return is visible.

Its established behavior is a stream of calls, reads, writes, and retained state transitions. Device initialization, reset, buffer transfer, and protocol operation are not established purposes. Names attached to global storage do not establish those meanings.

This contract distinguishes:

- **Established static evidence:** operations and relationships visible in the supplied representation.
- **Conditional arithmetic consequences:** results under the explicitly stated width model.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only unknowns:** properties not established by the supplied material.

Every later operation is conditional on earlier calls returning and earlier accesses completing.

## Interface

### Explicit arguments

| Position | Represented form | Established consumption |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Address of 16-bit storage | Used as an address-valued quantity in scaling, shifts, call arguments, and write destinations. |
| Fourth | 16-bit value | Supplies the initial halfword write and four subsequent halfword writes. |

The third argument has no visible length, capacity, or termination parameter. Its scaled destinations are not ordinary array indexing. A valid original pointer does not imply that its multiplied address values are accessible.

The first two arguments cannot be declared irrelevant to the executable calling convention: unresolved calls and incoming machine state may expose information absent from the represented argument list.

### Additional entry state

The body depends on an incoming control-link value, another incoming register value, global storage, indirect-call results, secondary result channels, and computed-address memory.

The first indirect destination depends on the incoming control link plus 4,094. Subsequent destinations are formed from represented code-address values and fixed displacements. Those addresses do not establish callable dependency identities.

### Outputs, errors, and ownership

No ordinary return value or explicit error result is represented. There is no visible validation, status-dependent recovery, or rollback.

Successful progression requires executable call destinations and permitted memory accesses of the represented widths and alignment. These conditions are not checked.

No direct allocation, release, ownership transfer, or lifetime extension is established. Dependencies may retain addresses, change memory, release storage, or transfer control nonlocally; none of those properties is known. Caller memory and globals have no preservation guarantee.

## Behavior

### Widths and address interpretation

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities. Byte and halfword stores retain the low 8 and 16 bits respectively. Represented 64-bit results are sometimes separated into lower and upper 32-bit portions.

Arithmetic examples use **32-bit bit-vector address arithmetic**, with scaling and left shifts retaining the low 32 bits. Explicit unsigned right shifts introduce zeros. This model describes conditional consequences, not portable-language validity for every represented signed expression.

Byte order, actual address mapping, alignment requirements, and access volatility remain documented_only. Repeated writes remain separate represented events even when their payloads or destinations coincide.

The following descriptive storage labels distinguish accesses without assigning application semantics:

- **Address-source global:** supplies early halfword destinations.
- **Clear-target global:** receives five explicit zero stores.
- **Scratch global:** receives two explicit zero stores and is read at three distinct points.
- **Reset-selector global:** is read at three distinct points.
- **Shifted-result global:** receives an unsigned shifted dependency result.
- **Fixed word:** the 32-bit access at absolute address 68.

These labels do not imply disjoint storage. Overlap and computed-address aliasing remain possible.

### Entry calls and input-derived halfword writes

An initial succession of indirect calls precedes direct writes. Some calls have no explicit arguments; others receive a previous result shifted left by two.

One early call receives twice the third argument’s address and the incoming register value shifted left by four. A later call receives two copies of twice the third argument’s address. Calls separate these preparations from the ensuing stores.

Let the third argument’s address be the **input address**. The initial halfword events are:

- A store of the fourth argument at twice the input address.
- A store at the input address of the low 16 bits of that address shifted left by 15.
- Eight alternating pairs of stores at 128 times and 64 times the input address.

For the eight pairs, the ×128 destination receives the fourth argument four times, then zero four times. The ×64 destination receives the shift-by-15 halfword in the first pair, then the low 16 bits of the input address shifted left by seven in the remaining seven pairs.

These are not a contiguous fill. Aliasing does not eliminate their ordering.

### Address-source global observations

Before the next halfword group, the representation evaluates the address-source global three times: first to retain a base value, then to retain a destination at 32 times a separately evaluated value, and then to obtain the destination at 64 times another evaluation. No dependency call intervenes.

The halfword stores occur in this order:

1. Zero at the ×64 destination.
2. Zero at the retained ×32 destination.
3. Two alternating zero-store pairs at 1,048,576 and 524,288 times the first retained value.

The representation does not establish whether the three source evaluations correspond to separate physical loads. They must not be described as three observations separated by calls, or as a guaranteed stable global value.

### Five explicit clear-target stores

There are **five**, not six, explicit zero stores to the clear-target global:

| Store | Position in the visible sequence |
|---|---|
| First | After the address-source-derived halfword stores. |
| Second | After an intervening call sequence using explicit zero arguments. |
| Third | After further calls using dependency results and shifted results. |
| Fourth | After the substantial result-derived halfword phase. |
| Fifth | After the later zero-derived halfword phase, before ordinary-return and secondary-result destination groups. |

These are direct store events. They do not guarantee that a later read of overlapping storage returns zero. Calls and computed-address stores can intervene.

The intervening calls use explicit zeros, retained 32-bit results, shifted results, and separated halves of represented 64-bit results. No explicit status check selects a recovery path.

### Result-derived halfword phases

Several destinations derive from an upper result portion shifted left by 16. For each such base, observable destination families include twice the base, the base itself, and the base plus its masked low 24 bits shifted right by 14.

The first group writes zero at twice its base, zero at the masked-offset destination, another halfword at twice the base, and a shifted halfword at the base. Later groups retain repeated stores and values carried from earlier groups; they are not specified solely by final memory contents.

Under the 32-bit model, a base formed by shifting left by 16 has its low 16 bits clear. Its low halfword, and the low halfword of that base shifted left by eight or ten, are therefore zero. This does not remove the corresponding writes.

Other groups combine:

- A store at twice a newly derived base.
- A store at its masked-offset destination.
- Calls receiving the base.
- A halfword store at a returned value plus 256 times the base.
- A halfword store at 256 times the base.

One payload derives from a masked result shifted right by 20 and then left by 15 before halfword truncation. Other payloads are zero or retained halfwords.

Near the end of this phase, another destination comes from the low 24 bits of a base shifted right by eight. Stores use that destination, twice it, the earlier base, twice that base, and alternating destinations scaled from the base’s upper 16 bits. The low halfword of a dependency result is written repeatedly at twice the earlier base, with zero stores at the base between them.

A subsequent phase uses arithmetic state explicitly set to zero. Its call arguments and repeated halfword destinations consequently include zero under the stated model. Non-null destinations are not guaranteed.

### Ordinary and secondary result destinations

After the fifth clear-target store, an ordinary dependency result supplies an address for a halfword zero store at twice that address followed by one at the address itself.

Four later groups instead use unresolved secondary result channels. The first three groups each contain two repetitions of the pair “zero at twice the supplied address, then zero at the supplied address.” The fourth contains one such pair.

Neither address provenance is interchangeable with the original third argument.

### Byte-selected accesses and word storage

The long later phase repeatedly reads an unsigned selector byte, zero-extends it, and writes a byte at the selector value plus 17. Such destinations range from 17 through 272 inclusive.

Selector-source addresses vary: some derive from dependency results, some from retained values, and some from earlier selectors. A later read of the same source formula remains a new observation after intervening calls. Payloads include zero, truncated scaled results, low bytes of loaded words, and portions shifted right by 22.

Word stores frequently use a computed base plus 20. Other relationships include offsets 1, 4, 8, 12, 17, 28, and 68. These accesses do not establish a complete object layout.

Some phases retain a word-oriented base, read a 32-bit value at offset zero and another at offset four, and pass an address twelve bytes beyond the base. The first loaded word controls a selector-source address; the second supplies a byte payload. Later calls do not retroactively change those retained values, although later selector reads can change destinations.

A direct byte store also occurs at a result-derived base plus 28. Other direct byte pairs use offsets 17 and 1, in that order. These are distinct from selector-directed writes.

### Scratch-global and reset-selector observations

The scratch global is first explicitly assigned a computed zero after the secondary-result halfword groups, before the long byte phase. Calls intervene before its first visible read.

Its three reads have distinct roles:

| Observation | Ordering and retained use |
|---|---|
| First scratch read | Occurs during later word processing, before the scratch global’s second explicit clear. The read value is retained across calls and later stored, shifted left by five, at a dependency-derived word destination plus 20. |
| Second scratch read | Occurs after the second explicit clear, several calls, and a word-zero store at a dependency-derived address plus 20. Its value supplies later byte payloads and call arguments. |
| Third scratch read | Occurs still later, after the reset-selector processing and a computed word store. Its value, multiplied by 33,554,432, supplies the base of a later word destination plus 20. |

Neither read following the second clear is guaranteed to observe zero. Calls intervene, and the intervening computed stores may themselves alias scratch storage.

The reset-selector global is independently read three times:

1. **Earlier byte phase:** its observed value selects a zero-byte destination at that value plus 17. The saved value also supplies subsequent call arguments and a later selector-source address before being replaced.
2. **After the second scratch read:** a fresh reset-selector observation selects the destination for the low byte of that retained scratch value. Calls separate the scratch read from this observation.
3. **After further calls:** another reset-selector observation selects the destination for the retained scratch value shifted right by 22 and truncated to a byte.

The third reset-selector value is retained across further calls. A word is then read at 64 times that saved value. That word is stored at four times itself plus 20. The third scratch read occurs afterward; its scaled address is retained across calls for another store of the already loaded word.

Thus the two later reset-selector reads may differ, while both associated byte payloads derive from the same earlier scratch observation. The later word lookup uses the third reset-selector observation, not the second or a new global read.

### Fixed-word reads and the 8-to-5 transition

At one retained base, the function writes byte value **8** at offset 17. It then reads the fixed word at absolute address 68 for a call argument.

After intervening calls, it writes **5** to that same retained byte destination, then independently reads the fixed word for another call argument. The two word observations need not agree.

Much later, after additional calls and memory activity, a **third independent read** of the fixed word supplies a 32-bit store at eight times a dependency result plus 20.

A subsequent word read uses address 68 plus a computed displacement: the dependency result masked to 30 bits and shifted right by 20. That displacement ranges from 0 through 1,023 under the stated model. This is a separate access, even when its address happens to equal 68. Its value supplies another dependency-derived word store.

The first two fixed-word reads are not reusable snapshots for the third read or for this computed-address read.

### Shifted-result storage and repeating phase

A later unsigned dependency result shifted right by 18 is stored in the shifted-result global. The stored value ranges from 0 through 16,383. Subsequent calls use the retained shifted value; they are not represented as rereading that global.

Before the final loop, the selector-source address-producing state is set to zero and remains unchanged throughout the loop. The loop’s selector source is therefore **absolute address 1**, not an unresolved computed location.

Three separate values define the loop state:

- **Current scaled result:** a dependency result shifted left by two.
- **Retained selector:** the most recently read unsigned byte from address 1.
- **Shifted-write payload:** initially the pre-loop scaled result, then zero after the first iteration.

Immediately before entry, the function reads the selector at address 1 and writes the low byte of the pre-loop scaled result at selector plus 17. It retains that selector for the first iteration.

Each iteration has this observable progression:

- Its first call receives the current scaled result and the previously retained selector shifted left by 18.
- Four further calls occur before the selector is reread.
- A fresh unsigned byte is read from address 1 and retained.
- The function writes the low byte of the shifted-write payload shifted right by 22 at the newly read selector plus 17.
- Another call receives a newly returned result shifted left by two, followed by four further calls.
- The last result, shifted left by two, becomes the next current scaled result. The shifted-write payload becomes zero.

Consequently, only the first loop-body write can use a nonzero shifted payload. Later writes are zero, but selector reads, calls, and current-result updates continue. The selector passed to an iteration’s first call precedes that iteration’s fresh read.

No visible exit condition exists.

## Side effects

Direct effects include halfword, byte, and word stores; repeated reads controlling addresses and arguments; five clear-target zero stores; two scratch zero stores; and the shifted-result global assignment.

Effects are ordered only as established above and by the represented call sequence. No atomicity, synchronization, reentrancy protection, or rollback is visible. Earlier effects can remain if execution faults or a dependency does not return.

Computed destinations may alias globals, selector locations, fixed-address storage, or one another. A store may therefore influence a subsequent read even without a dependency modifying memory.

## Dependencies

Only F-ecd24f705ca9 has an established opaque function ID. No supplied opaque IDs identify its indirect dependencies; assigning identities to them would fabricate provenance.

Distinct call sites are not proof of distinct callees or a shared callee. Dependency targets, calling conventions, exact executable interfaces, secondary result meanings, ownership effects, error behavior, and eventual return remain documented_only.

Calls with unused explicit results remain observable dependency activity. They cannot be replaced by no-ops or assumed to preserve globals.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Repeated halfword payloads.** With fourth argument 0xABCD, the initial twice-input-address store and the first four ×128 stores carry 0xABCD. The next four ×128 stores carry zero.

2. **Halfword truncation.** An odd input address yields 0x8000 for the shift-by-15 halfword; an even address yields zero. This does not establish that either invocation has valid destinations.

3. **Selector changes.** A byte selector of 0xFE selects address 271. A later observation of 0x03 selects address 20, regardless of an earlier saved selector.

4. **Scratch observations across calls.** If the second scratch read returns 0x00400005, its low-byte payload is 5 and its shifted-by-22 byte payload is 1. If the two later reset-selector observations return 7 and 9, those writes target addresses 24 and 26. The subsequent word lookup uses address 576, derived from the saved third observation.

5. **Independent fixed-word reads.** If the first two reads at address 68 observe different words, their respective call arguments use those different observations. A later store uses the third observation, not either earlier value.

6. **Aliasing after clear.** A scratch zero store followed by calls and an aliasing computed word store does not require the next scratch read to return zero.

7. **Loop state separation.** If the pre-loop scaled result is 0x00400000 and its selector is 3, the pre-loop byte payload is zero at address 20. The first loop call receives 0x00400000 and 0x000C0000. If the subsequent read at address 1 yields 9, the first loop-body write carries 1 at address 26. The next iteration’s first call uses selector 9 shifted left by 18; subsequent loop-body payloads are zero.

8. **Unsigned global assignment.** A dependency result of 0xFFFFFFFF yields 0x00003FFF for the shifted-result global store.

9. **Interrupted progression.** If an early dependency never returns, later stores are not promised. No rollback or ordinary error return is established.

## Uncertainties

The following remain **documented_only**:

- Whether the represented boundary and argument list match the executable entry convention.
- Exact dependency identities, interfaces, and secondary result channels.
- Byte order, alignment rules, physical load count for repeated symbolic evaluations, and signed-operation interpretation.
- Exact widths and overlap of symbolic globals where not explicitly established.
- Whether computed locations are ordinary memory, devices, aliases, or inaccessible addresses.
- Whether apparent address-zero accesses reflect executable behavior or representation limitations.
- Whether omitted regions affect actual execution.
- Dependency ownership, preservation, failure, and nonlocal-control behavior.

The final selector address of 1 and the separation of the three loop state values are established relationships, not unresolved matters. Intentional steady-state operation remains inferred intent only.

## Evidence

The supplied static representation is the sole evidence: apparent argument widths, explicit stores and reads, arithmetic relationships, indirect-call boundaries, retained values, and unconditional final repetition.

Its annotations report removed regions and overlapping global storage. Those annotations are cautionary data, not independent proof of runtime behavior or application meaning. The prior draft and reviewer feedback are not independent behavioral evidence.

No dependency bodies, executable trace, or implementation access were available. **No runtime tests have been performed.** Acceptance examples state conditional consequences of the supplied static evidence only.
