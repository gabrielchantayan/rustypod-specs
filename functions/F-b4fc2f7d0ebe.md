<!-- Trusted provenance: F-b4fc2f7d0ebe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b4fc2f7d0ebe

## Purpose

F-b4fc2f7d0ebe mutates implicit context state, computed 32-bit word locations, and byte locations selected through unsigned byte reads. These operations are interleaved with indirect dependency calls. The visible control flow ends in unconditional repetition; it contains no reachable normal return.

Application-level purpose is **documented_only**. The supplied representation does not establish a collection, allocator, parser, device protocol, or ownership-management abstraction. Scaled addresses and repeated publications do not establish linking, allocation, or reference counting.

This contract distinguishes:

- **Established static evidence:** explicit access widths, arithmetic relationships, call ordering, branches, and repetitions.
- **Inferred interpretation:** modulo-\(2^{32}\) machine-word arithmetic for calculations displayed using signed 32-bit operands.
- **Unknown behavior:** dependency contracts, hidden-state provenance, memory validity, and execution behavior not established by the representation.

All execution examples are conditional static expectations. No runtime tests have been performed.

## Interface

### Explicit arguments and result

The visible interface has four 32-bit argument positions.

| Position | Established use |
|---|---|
| First | No explicit use in the displayed body. |
| Second | No explicit use in the displayed body. |
| Third | Written to an incoming context slot; shifted left by two bits for the first indirect call. |
| Fourth | Written to a second context slot; shifted left by 25 bits for calls, word publications, and a byte-selector source address. |

No result value is declared. If execution reaches the final repetition and all accesses and dependencies continue normally, execution does not return.

The first two arguments must not be declared semantically irrelevant: the complete calling convention and initial indirect transfer remain unresolved.

### Implicit inputs and prerequisites

The four explicit arguments do not define a self-contained callable interface. Execution also requires:

- An incoming context base.
- Incoming control-transfer state used to form the first indirect target.
- Secondary output state consumed after some calls.
- An overflow-condition input governing an inner repetition.
- A readable 32-bit global word.
- Accessible memory at all subsequently computed addresses.
- Valid indirect targets and dependency behavior permitting execution to continue.

There are no visible checks establishing these prerequisites.

### Access widths and partial layouts

| Location pattern | Width | Established role |
|---|---:|---|
| Context base plus `0x24` | 32 bits | Written state slot |
| Context base plus `0x74` | 32 bits | Read value used as another base or call argument |
| Computed address plus `0x14` | 32 bits | Word publication or lookup |
| Computed address plus `1` | 8 bits | Unsigned selector read |
| Selector plus `0x11` | 8 bits | Selector-addressed publication or clear |
| Computed base plus `0x11`, then plus `1` | 8 bits each | Ordered direct clears |

These are access patterns, not complete object definitions.

A selector is zero-extended from eight bits. Its selector-addressed destination is therefore between numerical addresses `0x11` and `0x110`, inclusive. Some word lookups also use small, unscaled numerical addresses.

Endianness, alignment requirements, memory-map validity, access atomicity, and ordinary-memory versus device-memory interpretation are **documented_only**.

### Arithmetic model

For conditional examples and derived address relationships, this contract uses 32-bit arithmetic with low-word retention:

- Products, additions, and left shifts retain their low 32 bits.
- Unsigned right shifts insert zeroes.
- Byte stores retain the low eight bits.
- A displayed paired result contributes low and high 32-bit components.

This model is an inference about machine behavior, not a portable signed-language arithmetic guarantee. The representation alone does not resolve every signed-overflow or signed-shift question.

## Behavior

### Initial context publication

The first explicit memory operation writes the third argument to the incoming context’s `0x24` slot. The routine then reads the same context’s `0x74` slot and retains the resulting second base.

The first indirect call receives the fourth argument shifted left by 25 bits and the third argument shifted left by two bits. Four more calls follow before the fourth argument is written to the retained second base’s `0x24` slot.

Only after that store does the routine read the second base’s `0x74` slot for another call. Changes to the original context’s `0x74` slot during intervening calls do not visibly replace the already retained second base.

No validation, status interpretation, or rollback is visible.

### Initial word-state publications

Successive dependency sequences supply values used in several distinct publication relationships:

- A paired result determines a word address at sixteen times its low component plus `0x14`. The payload is its high component shifted left by 11 bits.
- Four times that low component is passed onward and later stored at four times another dependency result plus `0x14`.
- A secondary output supplies a value whose `0x1000`-scaled form is stored at its `0x4000`-scaled address plus `0x14`.
- A word is then read at the `0x1000`-scaled address plus `0x14` and doubled.
- After further calls, another secondary output determines a `0x4000`-scaled word address receiving the fourth argument shifted left by 25 bits.

The secondary outputs are not established to be ordinary declared return values.

Several later stages first publish four times a result at sixteen times that result plus `0x14`, invoke dependencies, and overwrite the same word location. The successive overwrite payloads are:

- The earlier doubled read shifted left by another two bits.
- A stage result shifted left by four bits.
- A stage result shifted left by seven bits.
- A stage result shifted left by six bits.

Their intervening call arguments include shifted results, duplicated arguments, doubled word reads at four-times-scaled addresses, and a paired result’s high component shifted left by 12 bits.

The initial publications and later overwrites are separate observable events. The intervening calls prevent treating them as merely a single final assignment.

### Selector-mediated byte publications

Each selector-mediated operation reads an unsigned byte and uses that captured value as a numerical destination offset from `0x11`.

The first such source is the fourth argument shifted left by 25 bits, plus `1`. Its destination receives the low byte of four times a dependency result.

A subsequent operation reads a selector from that scaled result plus `1`. Its payload is the earlier unscaled result masked with `0x3FFFFFFF`, shifted right by 20 bits, and truncated to a byte.

The following region includes:

- A selector read from a dependency result multiplied by `0x4000`, plus `1`, followed by a clear.
- A selector read at numerical address `1`, followed by publication of a captured selector’s masked and shifted fragment.
- A fresh selector read at address `1`, followed by a clear.
- A selector source formed from that newly captured selector shifted left by 25 bits.
- Publications of fragments masked with `0x3FFFFF` and shifted right by 12 bits, interleaved with clears.

The address-`1` accesses arise because a retained zero remains zero through multiplication. Later computations also use fixed literals. Their semantic purpose is unresolved.

Calls separate many reads and writes. A later read of the same selector source is a new observation, not permission to reuse an earlier byte.

### Conditional retained-state changes

Two decisions test four times a dependency result against zero. Under the inferred arithmetic model, this is a test of the scaled 32-bit value, not of the original result.

At the first decision, a zero-scaled result preserves an existing retained word and leaves a publication fragment zero. A nonzero-scaled result replaces the retained word and selects a shifted fragment derived from the prior retained value. The following selector clear and dependency calls occur on either branch.

At the second decision, a zero-scaled result skips additional word publications and supplies a zero low/high pair to the following call. A nonzero-scaled result:

- Publishes the scaled result at a sixteen-times-scaled address plus `0x14`.
- Replaces the retained word.
- Invokes additional dependencies.
- Publishes the same scaled result through a later four-times-scaled address.
- Obtains the pair passed onward.

Neither decision is visibly a success/failure classification.

### Later contexts and lookup preparation

A later context-like phase writes a derived value to a computed base plus `0x24`, reads that base plus `0x74`, and retains the resulting next base across dependency calls. It then writes the retained word to the next base plus `0x24` and reads its `0x74` slot for another call.

Under the inferred arithmetic model, the first payload in this context phase is zero because preceding shifts discard all significant bits.

Further word publications include:

- Two writes of the same retained shifted payload to the same sixteen-times-scaled address, separated by calls.
- Four-times-scaled result publications.
- A result shifted left by 30 bits, written at sixty-four times that result plus `0x14`.
- A scaled result written through both sixteen-times-scaled and four-times-scaled addresses.

A subsequent two-level lookup first reads a word at four times a result plus `0x14`. After intervening calls and a word publication, it reads another word at the first captured word shifted right by 22 bits, plus `0x14`.

The second address uses the extracted value directly as a byte offset. No multiplication by four is visible. The resulting word’s low byte is published through a selector, and its upper ten bits become the fragment initially used by the inner repetition.

### Overflow-conditioned inner repetition

The inner body executes at least once. Each iteration publishes the current fragment through a selector read from a retained source base plus `1`, performs dependency calls, and clears destinations selected by two later fresh reads of that source. More calls produce a result retained after multiplication by four. Two carried values are set to zero before the continuation test.

The selector captured for the iteration’s first publication is retained separately from the selectors used by the later clears. On exit, the routine writes the final scaled result at that retained selector multiplied by `0x1000`, plus `0x14`.

The continuation test uses an incoming overflow-condition value with no explicit assignment visible in the body. Its provenance and relation to actual machine condition-state changes are **documented_only**. A zero value at the first test permits exit after one iteration; a persistently nonzero value prevents progression.

After exit, the routine reads the global word. That captured word becomes the first outer lookup seed and is retained across preparatory calls without a visible reload.

### Unconditional outer repetition: separate carried channels

The final repetition has no visible exit. Its opening state has distinct channels:

| Channel | First iteration | Subsequent iterations |
|---|---|---|
| Opening-store address offset | Four times a preparatory dependency result | The zero-extended selector captured near the preceding iteration’s end |
| Opening-store payload | Final scaled result from the inner repetition | Four times a dependency result retained from an earlier late-stage call |
| Opening lookup seed | Previously captured global word | Zero |
| Opening call argument | Initial four-times-scaled preparatory result | A separately retained four-times-scaled result from the preceding iteration |

The opening word store writes the payload at the carried address offset plus `0x14`. The next explicit word read uses the lookup seed shifted right by 22 bits, plus `0x14`.

**The payload is not the lookup seed.** After the first iteration, the opening lookup address is numerical `0x14`, regardless of the opening payload. Likewise, only the first opening-store address is initialized from a result multiplied by four. Later addresses come from captured byte selectors.

Address independence does not imply memory independence: the opening store can alias and change the word subsequently read.

### Outer-iteration effects and transition

After the opening store and lookup, the iteration obtains a paired result, publishes the lookup word’s upper fragment through a selector, and later clears a destination selected by a fresh read. Dependency calls separate these effects.

The middle region publishes scaled results through `0x1000`-scaled and four-times-scaled word addresses. It publishes masked fragments through selectors, performs repeated selector-based clears, and writes intermediate words before passing related scaled values to dependencies.

A later region performs two ordered direct-clear pairs. Each pair clears a computed base plus `0x11` before clearing that base plus `1`; dependency calls separate the pairs. The direct-clear base is a result multiplied by `0x40000000` under the inferred arithmetic model.

After additional calls and a word publication, another lookup reads a word at a result masked with `0x3FFFFFFF`, shifted right by 20 bits, plus `0x14`. A later dependency-selected word location is explicitly cleared.

Near iteration end, a result supplies two byte publications through the direct-clear base’s selector source:

- Its four-times-scaled low byte is published using one selector read.
- After intervening calls, its masked, right-shifted fragment is published using a fresh selector read.

The selector captured for the second publication becomes the next opening-store address offset. Additional calls occur after capture; there is no visible selector reread before the next opening store. Later mutation of the selector source therefore does not itself change that retained offset.

Separately, a dependency result captured before these final publications supplies the next opening-store payload after multiplication by four. This is not necessarily the last dependency result obtained in the iteration.

At the iteration boundary, the lookup seed is reset to zero. The next iteration consequently begins with a payload store at the captured selector plus `0x14`, followed by a lookup at numerical address `0x14`.

Some carried bases are replaced during the iteration by control-related values or dependency results. A stable object-layout interpretation across the whole loop is not established.

## Side effects

All explicit writes are incremental and potentially observable before later calls or faults. There is no visible transaction boundary or rollback.

The routine may mutate incoming and derived contexts, computed word locations, selector-addressed bytes, and directly addressed bytes. Dependencies may produce additional effects.

Aliasing is unrestricted by the evidence. In particular:

- Directly clearing a source byte can change a later selector read.
- A selector destination can overlap another state location.
- The opening outer store can overlap its following lookup.
- Dependencies can change pointed-to memory or globals between accesses.

No allocation, release, ownership transfer, synchronization, or cleanup is explicitly established. Dependency ownership behavior is **documented_only**; neither preservation nor release may be assumed.

There is no visible error result, bounds check, exception handler, cancellation check, or recovery path. Invalid accesses and targets have no specified recovery in the supplied evidence.

## Dependencies

F-b4fc2f7d0ebe is the only supplied mapped opaque function ID. Dependency function IDs, signatures, and contracts are **documented_only**; no identities are invented here.

The visible dependencies include indirect calls with ignored results, single-word results, paired results, and secondary output state. The initial target depends on incoming control-transfer state; later targets use control-related constants and offsets.

Similar call patterns do not establish identical callees. A call with no displayed arguments does not establish purity. No dependency is assumed to preserve globals, selectors, memory, condition state, or ownership.

All ordering claims involving operations after a call are conditional on that call returning normally.

## Acceptance examples

These examples assume valid accesses, normally returning dependencies, and the stated arithmetic interpretation.

1. **Initial publication order.** The third argument is written before the first call. The second context base is captured before that call; changing the original context’s base slot afterward does not visibly redirect the later store.

2. **Byte truncation.** A result of `0x12345678` scales by four to `0x48D159E0`; a corresponding byte publication writes `0xE0`. Masking the original result with `0x3FFFFFFF` and shifting right by 20 yields `0x123`, whose byte publication is `0x23`.

3. **Scaled-zero branch.** A result of `0x40000000` becomes zero when multiplied by four modulo \(2^{32}\), so it takes a zero-scaled branch despite being nonzero.

4. **Fresh selectors.** A captured selector `0x20` targets `0x31`. If a later fresh read yields `0x40`, that operation targets `0x51`.

5. **Unscaled lookup.** A seed of `0xFFC00000` selects address `0x413`: shifting right by 22 gives `0x3FF`, then adding `0x14` gives the address.

6. **Separate first-iteration channels.** With opening address offset `0x80`, payload `0x11223344`, and global-derived seed `0xFFC00000`, the opening store targets `0x94`; the following lookup targets `0x413`. The payload does not select that lookup.

7. **Captured next address.** If the final retained selector is `0x20` and the retained payload-producing result is `3`, the next opening store writes `12` at `0x34`. Changing the selector source to `0x40` during the intervening calls does not redirect this store.

8. **Zero-seed aliasing.** Subsequent opening lookups target `0x14`. If the retained selector is zero, the immediately preceding opening store also targets `0x14`; absent other effects, the lookup reads that stored payload.

9. **Repetition.** A zero overflow condition at its first test still permits one inner iteration. Reaching the final region does not permit normal completion while accesses and dependencies continue normally.

## Uncertainties

The following remain **documented_only**:

- Application purpose, meaningful argument names, and complete calling convention.
- Hidden-state initialization and overflow-condition provenance.
- Dependency identities, signatures, secondary outputs, and ownership effects.
- Memory validity, alignment, endianness, atomicity, and device semantics.
- Global storage boundaries and overlapping-symbol interpretation.
- Dependency nontermination, faults, and nonlocal control transfers.
- Effects of omitted material on interpretation of the recovered interface.

These unknowns are not safety guarantees.

## Evidence

This contract uses only the supplied static representation. Explicit loads, stores, arithmetic dependencies, two scaled-value branches, the condition-controlled inner repetition, and the unconditional final repetition establish the described ordering.

The outer-loop state distinction follows from separate values feeding the opening store address, opening store payload, lookup read, and iteration-boundary assignments. The final selector capture survives intervening calls without a visible reread; the lookup seed is independently reset to zero.

Modulo-\(2^{32}\) arithmetic is explicitly identified as an interpretation. Application intent and unresolved dependency behavior are not established. No implementation inspection beyond the supplied material, runtime execution, or runtime tests were performed.
