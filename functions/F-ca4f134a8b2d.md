<!-- Trusted provenance: F-ca4f134a8b2d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ca4f134a8b2d

## Purpose

F-ca4f134a8b2d performs an ordered sequence of indirect calls, address-derived memory accesses, global updates, and terminal repetition without a visible exit.

**Established static behavior:** the supplied representation contains narrow memory stores, word loads and stores, repeated evaluations of mutable global storage, call-result-dependent address construction, and an unconditional terminal loop. It contains no normal return or explicit error result.

**Inferred intent — [INFERENCE]:** some repeated publication-and-clearing sequences resemble initialization or command handling. This resemblance does not establish an application purpose, hardware role, or conventional API.

The contract below describes the represented effects, conditional on the recovered interface and operations accurately reflecting executable behavior. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the visible body. |
| Second | 32 bits | No explicit use in the visible body. |
| Third | Pointer participating in 32-bit address arithmetic | Supplies a writable 16-bit destination and the numeric basis for other destinations. |
| Fourth | 16 bits | Supplies repeated initial 16-bit store values. |

Let **P** denote the numeric address represented by the third argument. This is contract notation, not an implementation identifier.

The third argument is not established as an array pointer. Multiplying P by 64 or 128 constructs numeric addresses; it does not describe adjacent 16-bit elements. Its pointed-to value is not explicitly read before the initial stores.

### Implicit inputs and storage roles

Execution also consumes incoming register-derived state, indirect-call results, secondary result-register values, mutable globals, and dynamically addressed memory.

The following role labels distinguish global storage references without assigning domain meanings:

| Role | Established use |
|---|---|
| **Address seed** | Three initial evaluations determine six 16-bit clearing destinations. |
| **Clear-state global** | Repeatedly assigned zero at phase boundaries. |
| **Scratch global** | Assigned zero, captured across calls, reloaded after calls and a word store, and later freshly read to construct a destination. |
| **Address-valued global** | Separately read for an earlier byte clearing, later byte publications, and an address capture used by a subsequent word load. |
| **Publication global** | Receives an unsigned call-derived value shifted right by 18. |
| **Absolute word at address 68** | Read separately for call arguments and a later word store. |

These labels distinguish represented references, not proven disjoint allocations. Global widths, overlaps, and alias relationships remain unresolved where not explicitly supplied. In particular, the address-valued global is not established to be an unsigned byte.

### Completion and preconditions

There is no explicit result. If execution reaches the terminal loop and every subsequent access succeeds and dependency returns normally, the function does not return.

Successful execution of any prefix requires executable indirect targets, valid calling conventions, accessible derived addresses, and supported access alignment. No visible validation rejects null pointers, invalid ranges, misalignment, or low addresses.

An invalid access, invalid indirect target, nonreturning dependency, or dependency-controlled transfer may prevent continuation. None is represented as a handled error or returned status.

## Behavior

### Widths, arithmetic, and ordering

Direct memory accesses use 8-, 16-, and 32-bit widths. Narrow stores retain only the low destination-width bits.

Address arithmetic is predominantly represented with 32-bit quantities. Unsigned operations admit 32-bit bit-vector interpretation. Signed multiplication, signed left shifts, overflow, and conversions between integers and pointers require target-machine confirmation; this contract does not silently replace them with either unbounded arithmetic or guaranteed signed wraparound.

Logical right shifts operate on unsigned 32-bit values where stated. Represented 64-bit results are consumed as lower and upper 32-bit portions. This establishes consumption of both portions, not a verified language-level return convention.

The ordering below is the order shown by the supplied representation. Repeated stores remain separate accesses even when their destinations and values coincide. Captures and reloads are distinct: a captured value is used later without a represented reread, whereas a reload observes storage again. Unknown calls and potentially aliasing stores cannot be assumed to preserve that storage.

### Initial dispatch and argument-derived stores

Four indirect calls precede the first direct store:

- The first consumes doubled P and an incoming register-derived quantity shifted left by four.
- The second has no explicitly represented arguments.
- The third consumes doubled P and the previously calculated doubled-address quantity.
- The fourth has no explicitly represented arguments.

A separate incoming signed 16-bit quantity supplies a value shifted left by five and narrowed for stores.

The subsequent 16-bit write sequence is:

1. Fourth argument at \(2P\), then narrowed shifted incoming value at P.
2. Fourth argument at \(128P\), then narrowed shifted incoming value at \(64P\).
3. Three pairs comprising the fourth argument at \(128P\), then the low 16 bits of \(P \ll 7\) at \(64P\).
4. Four pairs comprising zero at \(128P\), then the same narrowed address-derived value at \(64P\).

Thus, the fourth argument supplies five stores overall: one at \(2P\) and four at \(128P\). No distinctness of destinations is guaranteed.

### Address-seed evaluations and clearing

The address seed is evaluated **three times before any of the following six stores**:

- The first evaluation is captured for the four later large-scale destinations.
- The second evaluation determines the destination scaled by 32.
- The third evaluation determines the first store’s destination, scaled by 64.

Let their respective observed values be \(S_1\), \(S_2\), and \(S_3\). The six ordered 16-bit zero stores target:

| Store order | Destination |
|---:|---|
| 1 | \(64S_3\) |
| 2 | \(32S_2\) |
| 3 | \(1{,}048{,}576S_1\) |
| 4 | \(524{,}288S_1\) |
| 5 | \(1{,}048{,}576S_1\) |
| 6 | \(524{,}288S_1\) |

No call intervenes between these three evaluations, but their equality is not established. They must not be replaced by one shared read without an independently justified storage model.

The clear-state global is then assigned zero. Further zero assignments occur later, separated by calls and other accesses. Neither the label nor these assignments establishes reset semantics.

### Call-mediated halfword updates

The middle region repeatedly interleaves indirect calls with 16-bit memory updates. Call results, including upper portions of represented wide results, supply address bases through shifts and scaling.

Established destination relationships include:

- Twice a derived base.
- The base itself.
- The base plus its low 24 bits logically shifted right by 14.
- The base scaled by 256.
- That scaled destination plus a newly returned offset.

Several groups first write at twice a base, then at the masked-offset destination, with subsequent stores at a scaled base or the base itself. Some stores carry previously computed 16-bit values rather than newly loaded memory. Calls separate groups and sometimes separate preparation of a value from its eventual store.

Under confirmed 32-bit bit-vector semantics, a base formed by shifting a 32-bit value left by 16 has zero low 16 bits. Further left shifts preserve that property, making several narrowed values zero. This does not eliminate their stores or resolve signed-operation uncertainties.

A later sequence explicitly reduces its address inputs to zero. It contains twelve 16-bit stores of zero at address zero under the literal represented model. No branch skips these accesses and no recovery path is shown.

Further groups use call-returned addresses or secondary result-register addresses to clear a destination and twice that destination. Some pairs repeat. These accesses do not establish allocation sizes or bulk-memory semantics.

The scratch global subsequently receives a zero value derived from an explicitly zero unsigned quantity.

### Byte-selected publications and word fields

A substantial region reads unsigned byte selectors and writes bytes at the selector value plus 17. For this addressing form, destinations range from 17 through 272 inclusive.

The selector is a numeric byte, not a pointer-sized table entry. Selector-source addresses vary: they may derive from calls, earlier selectors, scaled record-like positions, or fixed low addresses.

Published values include low bytes of shifted call results, low bytes of word loads, logically shifted unsigned values, and zero. Calls commonly separate a publication from a later clearing or second publication. The later selector read is a fresh access and may choose a different destination.

Some compound expressions contain both a selector load and a word-value load. The representation establishes both as inputs to the byte store but does not, by itself, resolve their mutual machine-level evaluation order.

Word accesses frequently occur at a computed base plus 20. Bases use several different scales, including four, sixteen, and larger factors. These accesses do not establish one uniform record layout.

During this region, the **address-valued global is directly read** for a byte clearing at its observed value plus 17. That is not the byte-selector addressing form, so the 17–272 bound does not apply. Its captured value also contributes to later calls and a subsequent selector-source calculation. Those uses do not constitute additional reads of the global.

### Scratch capture, direct byte updates, and absolute-word reads

Later, after a call-derived word store, the scratch global is captured. Calls then intervene before a 32-bit store publishes that captured value shifted left by five at a newly call-derived destination scaled by four, plus 20.

That store uses the capture, not a fresh scratch-global read. The capture is not necessarily zero merely because an earlier phase assigned zero to the global.

A later retained call-derived base supports several accesses and calls. Its word at offset zero is loaded and shifted left by ten. The same retained base then receives two direct byte updates at offset 17:

- First, the byte value 8 is stored.
- The absolute 32-bit word at address 68 is read for an ensuing call argument.
- Calls intervene.
- The byte value 5 is stored at that same base plus 17.
- The absolute 32-bit word at address 68 is read again for another call argument.

The two word reads are distinct. The second cannot be replaced with the first value. Both byte transitions remain observable even if the eventual stored byte is 5.

Additional call-derived word and selector-byte operations follow before the later scratch-global sequence.

### Record-like groups

Two later groups read 32-bit fields at offsets zero and four from derived bases. The first field determines a selector-source address through multiplication by 1,024 and addition of one. The second field supplies a byte publication.

An address twelve bytes beyond the corresponding base is passed onward. These observations establish those field offsets and the passed address only; they do not establish record length, allocation extent, ownership, or lifetime across calls.

The second group captures the second field as an unsigned word. After intervening calls, another selector read supports a publication of that captured word logically shifted right by 22.

An intervening direct byte store also uses a call-derived address scaled by four plus 28. Not every byte write belongs to the selector-plus-17 pattern.

### Later scratch reloads and address-valued-global reads

The following chronology distinguishes the meaningful storage evaluations:

| Order | Established event |
|---:|---|
| 1 | Scratch global is assigned zero. |
| 2 | Calls execute, then a 32-bit zero is stored at a call-derived address scaled by four plus 20. |
| 3 | Scratch global is freshly read and captured as an unsigned 32-bit quantity. |
| 4 | Further calls execute. Address-valued global is freshly read to determine a byte destination at its observed value plus 17; the low byte of the scratch capture is stored there. |
| 5 | Calls consume the scratch capture and derived quantities. |
| 6 | Address-valued global is freshly read again and captured. A byte store at this new captured address plus 17 publishes the low byte of the scratch capture logically shifted right by 22. |
| 7 | More calls execute. A 32-bit word is loaded from 64 times the captured address-valued-global value. There is no new global read for this address calculation. |
| 8 | The loaded word is stored at four times its own numeric value plus 20. |
| 9 | Scratch global is freshly read again. Its value multiplied by 33,554,432 determines a destination base retained across subsequent calls. |
| 10 | After those calls, the previously loaded word is stored at that retained destination base plus 20. |

The word store in order 8 may itself alias global storage. Consequently, the scratch read in order 9 cannot be equated with the capture in order 3, even under an assumption that calls preserve globals.

Likewise, the two later address-valued-global reads are not interchangeable. The second captured address persists into the word load despite intervening calls; the representation does not reload the global for that load.

### Further word reads and publication-global update

After more call-mediated byte publications, the absolute word at address 68 is read again. This fresh 32-bit value is stored at eight times an unsigned call result plus 20.

From that call result, a separate quantity is formed by masking to 30 bits and logically shifting right by 20. Its range is 0–1,023. After intervening calls, a word is read at **68 plus that quantity** and copied to another call-derived word destination. This is a separate access; it is an absolute-address-68 read only when the offset is zero.

Later, an unsigned call result logically shifted right by 18 is assigned to the publication global. The captured value lies between zero and 16,383. Subsequent calls consume this captured value; shifting it logically right by 19 produces zero without reloading the global.

Another, independently obtained call result is later shifted right by 18 and consumed by calls. It is not shown as a second assignment to the publication global. Other word stores publish selector-derived values and explicitly zero-derived values.

### Terminal repetition

Before the terminal loop, a call result shifted left by two supplies a carried unsigned 32-bit quantity. A byte is read from address 1, and the carried quantity’s low byte is stored at the selector value plus 17.

Each iteration contains:

- Five indirect calls before the next selector read. The first consumes the current carried call quantity and the previous selector shifted left by 18.
- A fresh unsigned byte read at address 1.
- A byte store at the new selector plus 17, using the low byte of a separate publication quantity logically shifted right by 22.
- Five more indirect calls. The first consumes a result from the preceding call group shifted left by two.
- Replacement of the next iteration’s carried call quantity with a new call result shifted left by two, and replacement of the shifted-publication quantity with zero.

Initially, both carried quantities contain the pre-loop shifted result. Therefore, only the first shifted loop publication can depend on that initial value; subsequent shifted publications are zero. Call arguments and selectors may continue changing.

No exit condition, timeout, counter, or success transition is visible.

## Side effects

The function directly changes dynamically addressed memory and global storage, observes mutable bytes and words, and invokes numerous unresolved indirect dependencies.

No allocation, deallocation, ownership transfer, reference counting, or release operation is identifiable among its direct operations. Dependencies may perform any of these actions. Passing or retaining an address does not establish ownership or guarantee that its storage remains accessible after a call.

No atomicity, locking, barrier, interrupt-exclusion, or reentrancy guarantee is established. Intermediate accesses, repeated global evaluations, and repeated stores are part of the represented trace, not merely final-state assignments.

## Dependencies

The only supplied opaque function identity is **F-ca4f134a8b2d**. No opaque identities are supplied for its indirect targets; assigning dependency identities would invent unsupported identity relationships.

The unresolved interactions include:

- Entry-state-derived dispatch consuming explicit-address and implicit-state quantities.
- Computed-target calls with zero to four explicitly represented arguments.
- Result-producing calls supplying 32-bit values or two consumed 32-bit portions.
- Calls supplying secondary register-derived addresses or values.
- Calls separating captures, writes, and fresh storage evaluations.

Similar target calculations do not establish identical callees. No dependency is assumed pure, returning, global-preserving, memory-preserving, or ownership-neutral. Actual prototypes and hidden arguments remain unresolved.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

### Initial writes and narrowing

If the initial calls return and accesses are valid, the fourth argument is stored at \(2P\) before the shifted incoming value is stored at P. At \(128P\), four fourth-argument stores precede four zero stores.

If P is 512 and the stated arithmetic is valid, the low 16 bits of \(P \ll 7\) are zero. The corresponding stores contain zero, not 65,536.

### Distinct address-seed evaluations

If the three seed reads observe 1, 2, and 3 respectively, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using 1 for every destination would not preserve the represented evaluations.

### Selector versus global address

A byte selector of 255 directs its associated store to address 272. By contrast, a later address-valued-global read of 4,096 directs its associated direct byte publication to address 4,113, subject to address validity.

### Scratch capture and reload

If scratch is captured as 7 before intervening calls, the later captured-value word store publishes 224 even if those calls change scratch.

After the subsequent zero assignment, if calls or the intervening zero word store change scratch before its reload, the reload consumes that changed value. A still later scratch read for the destination scaled by 33,554,432 may observe another value.

### Retained global-derived address

If the second later address-valued-global read captures 100, the later word load uses address 6,400, even if intervening calls change the global. Accessibility at that address remains a separate precondition.

### Absolute-word mutation

If address 68 contains different words when read after the byte updates to 8 and 5, the respective calls receive those different observations. The later read used by a word store is independent of both.

### Terminal progression and invalid accesses

If the initial publication quantity is 4,194,304, the first shifted loop publication is 1; subsequent such publications are zero. Each uses its newly read selector.

If address zero is unwritable when the twelve-store clearing sequence is reached, continuation is not guaranteed. No returned error or recovery path is required by the representation.

## Uncertainties

The following remain **documented_only**:

- Correctness of the recovered boundary, four-argument interface, and implicit entry-state requirements.
- Signed arithmetic, pointer-conversion, alignment, and endianness semantics.
- Global widths, overlaps, external mutation rules, and aliasing with computed destinations.
- Relative machine-level ordering of loads combined within individual expressions.
- Actual indirect-target identities, prototypes, result conventions, side effects, ownership behavior, and termination.
- Memory validity across calls and the nature of low-address storage.
- Reachability of regions reported as removed or unreachable.
- Whether unusual low-address writes and nontermination accurately represent executable behavior.
- Application-level purpose.

These uncertainties do not justify replacing the visible behavior with a returning initializer or treating repeated reads as constants.

## Evidence

This contract is based solely on the supplied static representation.

Direct evidence establishes the initial argument-derived writes; three separate address-seed evaluations before six stores; scratch captures and later reloads; separate address-valued-global evaluations and retained-address use; repeated word reads at address 68; byte-selector addressing; direct byte transitions to 8 and 5; and unconditional terminal repetition.

Annotations report removed unreachable regions and overlapping global symbols. They constrain confidence in completeness and layout but establish no additional executed behavior.

No implementation access, runtime execution, or runtime tests were used. No snapshot identifier is asserted here.
