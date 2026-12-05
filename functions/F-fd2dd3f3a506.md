<!-- Trusted provenance: F-fd2dd3f3a506; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fd2dd3f3a506

## Purpose

F-fd2dd3f3a506 performs an ordered sequence of indirect calls, memory reads, and byte, halfword, and word writes. Its visible body ends in unconditional repetition that continues calling dependencies and updating byte-addressed storage.

No application-level purpose is established. Initialization, reset, and device-control interpretations are **inferred intent**, not requirements. Names attached to global storage do not establish what that storage represents.

This contract distinguishes:

- **Established static evidence:** explicitly represented operations, widths, dependencies, and ordering.
- **Inferred intent:** possible explanations without sufficient supporting evidence.
- **documented_only:** unresolved ABI, dependency, memory-map, or execution behavior.

Reaching the final repetition is conditional on all preceding accesses and calls allowing execution to continue. Once reached, the repetition has no visible exit.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the visible body. |
| Second argument | 32 bits | No explicit use in the visible body. |
| Third argument | Pointer, repeatedly converted to a 32-bit numeric address | Supplies direct and numerically scaled halfword destinations, and address-derived values. |
| Fourth argument | 16 bits | Supplies an uninterpreted pattern for early halfword stores. |

The third argument is not established to designate an ordinary array. Multiplying its numeric address produces absolute destinations, not offsets from an unchanged base.

### Additional entry state

The visible body also consumes:

- A 32-bit entry quantity shifted left by four for the first indirect call.
- A signed 16-bit entry quantity shifted left by five for early halfword stores.
- A link-related entry value used to calculate the first call target.

The four explicit arguments therefore do not establish a sufficient standalone calling environment.

### Output, errors, and preconditions

No explicit return value or normal return is represented. No validation, status reporting, rollback, or recovery path is visible.

Execution requires the actual indirect targets and every reached memory access to be supported by the environment. Ordinary heap validity for the third argument is insufficient: accesses include scaled absolute addresses, numeric address zero, numeric address 1, and numeric address 68.

An access fault or nonreturning dependency can prevent subsequent operations. Earlier effects are not visibly undone.

### Width and arithmetic conventions

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and some 64-bit call results split into low and high 32-bit halves.

For the conditional fixed-width interpretation used below:

- Narrowing retains the low 8 or 16 bits.
- Unsigned right shifts are logical.
- Address multiplication and left shifts use their low 32-bit results.

Exact target overflow, signed-shift, pointer-conversion, alignment, and byte-order rules remain **documented_only**. The supplied signed expressions are not a portable arithmetic specification.

## Behavior

### Entry calls and argument-derived halfword writes

Let **P** denote the third argument’s numeric address, **Q** the fourth argument’s 16-bit pattern, **H** the narrowed entry halfword shifted left by five, and **T** the low 16 bits of P shifted left by seven. These are descriptive quantities, not storage identities.

Four indirect calls occur before the first visible memory write:

1. A call receiving twice P and the additional 32-bit entry quantity shifted left by four.
2. A call with no explicit arguments.
3. A call receiving twice P in both visible argument positions.
4. A call with no explicit arguments.

Their represented results do not determine the following halfword values. Their side effects remain unknown.

The initial halfword trace is:

| Ordered group | Writes, in order |
|---|---|
| First | Q at 2P; H at P. |
| Second | Q at 128P; H at 64P. |
| Next three groups | Q at 128P; T at 64P, in each group. |
| Final four groups | Zero at 128P; T at 64P, in each group. |

These are separate writes. Aliasing, overlapping storage, or device-backed memory can make every write significant.

### Global-derived halfword clearing

A separate word-like global source is evaluated three times: first to capture a numeric value, then to form a destination multiplied by 32, and then to form a destination multiplied by 64.

The 64-times destination is cleared before the 32-times destination. The first captured value subsequently supplies four zero halfword stores, ordered by multipliers:

1. 1,048,576.
2. 524,288.
3. 1,048,576 again.
4. 524,288 again.

Combining the three source evaluations requires a stability assumption not established here.

### Call-derived halfword phases

The middle portion repeatedly interleaves indirect calls with halfword updates. Represented 64-bit results are split and forwarded as separate 32-bit arguments. High result halves shifted left by 16 also supply numeric memory bases.

For such a base, the visible destinations include:

- Twice the base.
- The base itself.
- The base plus an offset extracted from its bits 14–23.
- The base multiplied by 256.
- That 256-times destination plus an intervening call result.

Repeated writes to the same represented destination remain distinct. Several groups carry a previously narrowed halfword across intervening calls.

A base formed by a 32-bit left shift of 16 has zero low 16 bits. Narrowing that base, or a further left shift of it, therefore produces zero under the fixed-width interpretation. This can explain stored values but does not eliminate the accesses.

One halfword value is formed by extracting bits 20–29 of a 32-bit quantity, shifting the extracted field left by 15, and narrowing. Only bit 20 of the original quantity can survive, as destination bit 15.

Later halfword groups use an extracted portion of a base as another numeric address, write a narrowed call result at twice that address, and repeat stores at the original base and twice the original base. Further zero stores use an upper-half-derived quantity multiplied by 8,388,608 and 4,194,304.

After additional calls, arithmetic destination quantities are explicitly zero. The resulting uninterrupted sequence contains **twelve zero halfword writes to numeric address zero**. No dependency call intervenes within those twelve writes.

Subsequent call-produced addresses receive zero at twice the address and then at the address itself. Three secondary-result address groups receive that pair twice; a fourth receives it once. No pointer validity check is visible.

### Byte-selected and direct byte updates

A large later region repeatedly reads an unsigned byte, zero-extends it, and writes one byte at the selected numeric value plus 17. Such a destination lies between 17 and 272 inclusive. It is not established to be an object field.

Selector-read addresses include:

- Numeric address 1.
- Derived addresses plus 1.
- Previously selected values multiplied by 2 or 4, plus 1.
- Derived quantities multiplied by 1,024, 2,048, or 8,388,608, plus 1.

Payloads include zero, narrowed call-derived shifts, low bytes of word reads, and low bytes of logically right-shifted captured words. Repeated selector reads across calls are fresh accesses; identical read addresses do not establish identical selected destinations.

Not all byte writes use byte selectors. The body also:

- Writes paired bytes at a derived base plus 17 and then that base plus 1.
- Writes a narrowed address-derived value at a derived address plus 28.
- Writes the constants 8 and later 5 at a retained derived base plus 17.

These direct destinations must not be replaced with selector-based addressing.

### Word layouts and fixed-address reads

Word-oriented updates commonly use a scaled numeric quantity plus 20. Visible destination scale factors include 4, 8, 16, 512, and 4,096. Payloads include zero, a captured unsigned byte, call-derived arithmetic, captured global values, and other word reads.

Other visible word reads occur at derived bases, base plus 4, base plus 20, and extracted-field-derived addresses plus 20. A derived base plus 12 is also passed to calls. These offsets do not establish a coherent object type or ownership model.

The following four word-read events are independently significant:

| Read event | Evaluation boundary and use |
|---|---|
| First fixed-address read | After a retained derived base receives byte value 8 at offset 17, a 32-bit read at **numeric address 68** supplies the second argument of an indirect call. The first and third arguments use an earlier word read shifted left by ten. |
| Second fixed-address read | After the ensuing calls, the same retained base receives byte value 5 at offset 17. A **fresh 32-bit read at numeric address 68** supplies the second argument of another indirect call. |
| Third fixed-address read | Much later, after the second auxiliary clear and the subsequent global-dependent updates described below, a **fresh 32-bit read at numeric address 68** supplies a word store at eight times a call-derived quantity plus 20. |
| Extracted-field read | After further calls, a distinct 32-bit read occurs at **68 plus bits 20–29 extracted from that call-derived quantity**. Its value supplies a word store at four times a later call result plus 20. |

The first three reads cannot be treated as one captured value. Unknown calls intervene. The fourth address ranges from 68 through 1,091 under the stated unsigned extraction; it equals 68 only when the extracted field is zero.

Some call arguments themselves require fresh word reads after earlier stores. Forwarding a remembered store payload instead can change behavior through aliasing or externally observable storage.

### Modified globals and snapshot boundaries

Three modified global locations are described here as the **reset-like location**, **auxiliary location**, and **supervisor-like location**. A fourth is the **global selector**. These labels assert no domain meaning.

The reset-like location receives five explicit zero assignments. The supervisor-like location receives a call-derived unsigned 32-bit value logically shifted right by 18. Declaration-level widths and overlaps of symbolic globals are not independently established.

The auxiliary location receives two explicit zero-valued assignments and has **three direct reads**. The global selector has **three direct reads**. Their ordering and capture relationships are:

#### First auxiliary snapshot

The first auxiliary clear precedes the large byte-update region.

Much later, after a call-result-derived word store whose payload is an extracted field shifted left by five, the auxiliary location is read. This **first auxiliary snapshot** is retained across intervening calls. It eventually supplies a 32-bit store at four times a later call result plus 20, with the snapshot shifted left by five.

This is reuse of the captured value, not a new auxiliary read at the store. The earlier clear does not establish that the snapshot is zero.

#### First global-selector snapshot

Before the first auxiliary read, within the large byte-update region, the global selector is read directly. This **first selector snapshot** immediately supplies a zero-byte destination at the snapshot plus 17.

The captured value is subsequently reused in call arguments and in forming a later byte-read address at twice the snapshot plus 1. These uses do not reread the global selector.

#### Second auxiliary snapshot and second selector snapshot

Later, the auxiliary location is explicitly cleared a second time. Five indirect calls follow, then a zero word store at four times a call result plus 20.

Only after that word clear is the auxiliary location read again. This **second auxiliary snapshot** is retained across the next calls and supplies:

- A byte payload narrowed directly from the snapshot.
- Call arguments derived by shifting the snapshot left by two and logically right by six.
- A later byte payload narrowed from the snapshot logically shifted right by 22.

After five calls following this auxiliary read, the global selector is read directly a second time. This **second selector snapshot** supplies the destination, snapshot plus 17, for the direct low-byte payload from the second auxiliary snapshot.

#### Third selector snapshot and third auxiliary snapshot

Further indirect calls precede a third direct global-selector read. This **third selector snapshot** supplies the destination for the byte payload obtained from the second auxiliary snapshot shifted right by 22.

After another five calls, the same captured third selector value supplies a 32-bit read address at **64 times that snapshot**. There is no intervening fresh global-selector read for this address.

The word obtained there is stored at four times its own numeric value plus 20. After that read and store, the auxiliary location is read a third time.

This **third auxiliary snapshot**, multiplied by **33,554,432**, determines a later word-store destination with an additional displacement of 20. Calls intervene before that store. Its payload is the word previously read using the third selector snapshot.

Neither the second auxiliary clear nor either earlier auxiliary snapshot determines this third read’s value. Likewise, the three selector snapshots need not agree.

### Final repetition

Before the final repetition, later word-update groups write captured byte values, zero, and call-derived arithmetic to derived word destinations.

Immediately before entry, an address-contributing quantity is zero. An unsigned byte is read from numeric address 1, and the low byte of a call-derived 32-bit value shifted left by two is written at that selector plus 17. The shifted value is also retained as the initial repetition payload source.

Every repetition contains:

- Five calls, the first receiving the current shifted call-derived value and the retained selector shifted left by 18.
- A fresh unsigned-byte read at numeric address 1, followed by a write at the new selector plus 17.
- Five more calls, the first receiving the preceding call result shifted left by two.
- Formation of the next shifted call-derived value, followed by clearing the separate payload source.

The first repetition’s byte payload is the low eight bits of the retained initial shifted value logically shifted right by 22. Every later repetition’s payload is zero.

The first call group uses the selector retained from the preceding selection. The subsequent byte write uses the newly read selector. There is no visible cancellation read, bound, condition, or exit.

## Side effects

Observable effects comprise indirect calls, memory reads, memory writes, global assignments, and potential nontermination.

The function is not established to be atomic, transactional, reentrant, thread-safe, idempotent, alias-safe, or restricted to argument-reachable memory.

Repeated accesses must not be collapsed merely because they appear redundant. Their significance depends on aliasing, dependency effects, and whether storage is externally observable.

No explicit allocation or release operation is identifiable. Dependencies may nevertheless allocate, retain, modify, or release memory. No ownership transfer or borrowed-lifetime guarantee is established for any address-like argument or result.

## Dependencies

The supplied identity map resolves only **F-fd2dd3f3a506** itself. No indirect dependency has a resolved opaque function ID.

Dependency identities therefore remain **documented_only**; this contract does not invent IDs or merge call sites based on similar target calculations.

Unknown dependency properties include:

- Calling convention and complete machine-state inputs.
- Meaning and width of returned or secondary-result state.
- Memory and global preservation.
- Allocation, retention, release, and ownership behavior.
- Error signaling, nonlocal control transfer, and termination.

A visible empty argument list does not establish that a dependency consumes no state.

## Acceptance examples

These are conditional static deductions, not executed tests. Each assumes execution reaches the relevant phase and the required accesses are supported.

### Initial ordering and narrowing

For Q equal to 0x1234, address 128P receives four writes of 0x1234 followed by four zero writes. Address 64P receives H followed by seven writes of T.

If the signed entry halfword is −1, fixed-width narrowing gives H equal to 0xFFE0. Acceptance preserves these ordered halfword writes, not merely final contents.

For P equal to zero, the initial destinations coincide at numeric address zero. This does not establish null safety.

### Repeated zero-address writes

In an environment observing individual halfword stores, the explicit zero-address sequence produces twelve zero halfword writes at address zero. One combined write or an omitted sequence is not equivalent.

### Independently changing address-68 values

Suppose the first two fixed-address word reads return 0x11111111 and 0x22222222, and the later fixed-address read returns 0x33333333.

The respective call arguments and later word-store payload use those separate values. The distinct extracted-field read uses its own address and current contents; it does not reuse 0x33333333 automatically.

### Auxiliary captures versus rereads

Suppose the first auxiliary snapshot is 3, the second is 0x00400009, and the third is 2.

Under fixed-width arithmetic:

- The first snapshot supplies word payload 96, even if a dependency changes the auxiliary location afterward.
- The second supplies byte payloads 9 and 1 at the two specified selector-based writes.
- The third supplies destination 0x04000014 for its later word store.

The second clear does not force either subsequent snapshot to zero.

### Selector capture boundaries

Suppose the three direct global-selector reads yield 7, 9, and 11.

Their immediate destinations are respectively 24, 26, and 28. The later scaled word read uses address 704, derived from the captured third value, even if a dependency subsequently changes the global selector.

### Final repetition payload

If the retained initial shifted value is 0xFFC00000 and address 1 consistently supplies selector 3, the first repetition writes 0xFF at address 20. Later repetitions write zero there, with indirect calls continuing between writes.

## Uncertainties

The following remain **documented_only**:

- Accurate function boundaries, reachability, and entry ABI.
- Whether scaled numeric addresses faithfully represent executable target accesses.
- Target byte order, alignment, memory map, and fault behavior.
- Exact signed arithmetic and pointer-conversion semantics.
- Symbolic-global widths, signedness, and overlap relationships.
- Whether accesses represent ordinary storage or device-visible transactions.
- Dependency identity, effects, preservation, ownership, and termination.
- Application purpose and intentionality of the unconditional repetition.

In particular, only byte-loaded selectors establish the 17–272 destination range. The symbolic global selector’s declaration is unavailable, so that range cannot automatically be assigned to its direct reads.

These unknowns prevent a complete standalone implementation contract. They do not justify invented checks, skipped accesses, stable globals, ownership rules, or successful termination.

## Evidence

This document is based solely on the supplied static representation. Established claims concern visible access widths, ordering, arithmetic dependencies, capture boundaries, explicit writes, and unconditional repetition.

Warnings about removed regions and overlapping global storage establish limitations of the representation, not omitted behavior or a reliable memory layout.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed. Acceptance examples describe conditional requirements, not observed outcomes.
