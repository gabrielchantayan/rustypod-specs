<!-- Trusted provenance: F-dd99939edbd0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dd99939edbd0

## Purpose

F-dd99939edbd0 performs an ordered sequence of indirect calls, computed-address memory accesses, and global state changes, followed by an unconditional repeating call-and-write phase.

No application-level purpose is established. Initialization or hardware control is possible intent, not a supported interface guarantee. The routine must not be specified as a conventional buffer initializer: destinations include numerically scaled addresses, selector-derived low addresses, global storage, and addresses obtained from unresolved call outputs.

This contract describes conditional behavior: each operation applies if execution reaches it and preceding operations complete normally. Static evidence does not establish that an invocation can successfully reach the final loop.

## Interface

### Explicit inputs

| Position | Represented input | Established use |
|---|---|---|
| First | Signed 32-bit integer | Determines the first byte-store address and two equal arguments to the first indirect call. |
| Second | Uninterpreted 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to 16-bit storage | Retained through early calls, then interpreted numerically for call arguments, addresses, and halfword values. |
| Fourth | Uninterpreted 16-bit value | Supplies repeated stores in the first halfword-write group. |

The representation uses 32-bit address calculations. A verified platform ABI is not available.

Additional execution inputs include an incoming byte-valued register state, incoming return-link state, global values, computed-address memory contents, ordinary call results, and auxiliary register outputs from calls. The incoming byte and return-link state have no demonstrated initialization within this routine.

### Outputs and termination

There is no specified return value and no represented normal return path. Observable outputs consist of memory stores, global assignments, and calls with derived arguments.

The final phase has no exit condition. This does not guarantee perpetual execution: earlier or later calls may block, fail, or transfer control, and memory accesses may fault.

### Preconditions and ownership

Normal progress requires every reached address to support the indicated access and every indirect target to support the actual calling convention. The explicit arguments alone cannot express sufficient preconditions.

No visible null, capacity, range, alignment, or error-status checks precede the corresponding operations. No allocation, release, ownership transfer, exclusive access, or lifetime guarantee is established.

## Behavior

### Arithmetic and memory model

Direct data accesses have widths of 8, 16, or 32 bits. Some call results are represented as 64 bits and separated into low and high 32-bit portions; this separation does not establish memory byte order.

Byte stores retain the low 8 bits; halfword stores retain the low 16 bits. Right shifts of explicitly unsigned quantities are logical. In particular:

- Mask `0x3fffffff` retains the low 30 bits.
- Mask `0x00ffffff` retains the low 24 bits.
- An unsigned 32-bit value shifted right by 18 is in the range 0 through `0x3fff`.

Multiplying a numerical pointer value is address scaling, not pointer traversal. A destination at twice an address is not the next halfword.

Signed left shifts, signed multiplication, overflow, and pointer conversions prevent a portable arithmetic interpretation for many expressions. Conclusions using 32-bit wrapping arithmetic are conditional on that machine interpretation. They are not language-level guarantees.

The ordering below is the explicit ordering represented by the supplied body. It does not establish atomicity, barriers, or a complete ordering of external effects inside dependencies.

### Entry and early call phase

The first direct action stores the incoming byte at twice the first argument’s numerical value. This precedes every visible indirect call.

The first call target depends on incoming return-link state. Its two explicit arguments are equal: the first argument shifted left by 12 bits.

A long ordered call sequence follows. Many sites have no recovered explicit arguments; others consume a previous result shifted left by two. Several intervening byte stores use a call result shifted left by three as their destination, followed by calls receiving two equal arguments formed by shifting that result left by 14. Another early byte store uses a result shifted left by 23.

A missing explicit argument list is not proof that a dependency consumes no register state. These calls cannot be treated as interchangeable or removed as inert operations.

### Low-30-bit conditional region

After obtaining an unsigned 32-bit result, the routine reads a separate global word-like value, then stores the incoming byte at the result shifted left by three.

An additional call sequence is selected exactly when the result’s low 30 bits are zero. The preceding global read and byte store occur regardless of branch selection.

The selected sequence begins with a call receiving zero. A later call consumes the previously captured global value shifted left by two, despite intervening calls. Further calls consume scaled results before control rejoins the subsequent sequence.

The condition accepts `0x00000000`, `0x40000000`, `0x80000000`, and `0xc0000000`; it does not require the whole result to be zero.

### First halfword-write group

Let \(P\) denote the numerical third-argument address and \(V\) the fourth argument. The retained pointer copies in this region represent \(P\) across the preceding calls.

Immediately before the store group, calls consume address-derived arguments, including \((2P,64P)\) and later \((2P,2P)\), with other calls between them.

Define two halfwords:

- \(H_{15}\): the low 16 bits of \(P\) shifted left by 15.
- \(H_7\): the low 16 bits of \(P\) shifted left by seven.

The uninterrupted store group has this order:

| Portion | Ordered 16-bit stores |
|---|---|
| Opening | \(V\) at \(2P\), then \(H_{15}\) at \(P\). |
| First pair | \(V\) at \(128P\), then \(H_{15}\) at \(64P\). |
| Next three pairs | Each writes \(V\) at \(128P\), then \(H_7\) at \(64P\). |
| Final four pairs | Each writes zero at \(128P\), then \(H_7\) at \(64P\). |

These are repeated accesses to scaled addresses, not eight distinct records. There are no calls within the group.

For valid, disjoint ordinary-memory destinations, its final values include zero at \(128P\) and \(H_7\) at \(64P\). Aliasing, partial overlap, or device semantics can invalidate that final-state simplification.

### Three global reads and six zero stores

The address-forming global immediately following that group is read **three times** before the next store:

1. The first read supplies a retained value, \(A\), for the later large-scale destinations.
2. The second supplies \(B\), whose numerical value is multiplied by 32.
3. The third supplies \(C\), whose numerical value is multiplied by 64.

The following six halfword stores all write zero, in this destination order:

| Store | Destination |
|---|---|
| 1 | \(64C\) |
| 2 | \(32B\) |
| 3 | \(2^{20}A\) |
| 4 | \(2^{19}A\) |
| 5 | \(2^{20}A\) |
| 6 | \(2^{19}A\) |

No call intervenes in these reads and stores. That does not establish that the three reads agree, particularly for externally changing or side-effectful storage. Nor does it establish that the destinations avoid the global itself or other global storage.

All three values have already been captured before the first zero store. A store that aliases the global therefore does not replace those captured values.

### Reset assignments and call-derived halfword phases

The global represented as `_Reset` receives five explicit zero assignments across the middle portion:

- After the six zero stores above, before a call with four zero arguments.
- After the following short call sequence, before another four-zero call.
- After a later sequence passing zeros and previous results, before a further four-zero call.
- After a larger call-derived halfword-write region, before another zero-argument sequence.
- After the twelve zero-address halfword stores described below.

These are distinct state changes separated by calls and memory operations. Later zero assignments must not be elided on the assumption that dependencies preserve the earlier value. No direct reread of this global is shown.

The intervening regions split 64-bit results into 32-bit halves, pass those halves and scaled values to further calls, and form addresses by shifting a recovered word left by 16. Halfword destinations include:

- Twice such a constructed address.
- The constructed address itself.
- That address plus its low 24 bits shifted right by 14.
- A scaled address plus a later call result.

Under 32-bit bit-vector arithmetic, a value formed solely by a 16-bit left shift has its low 16 bits clear. Several subsequent halfword values derived by further left shifts are consequently zero; apparent expression complexity does not imply nonzero configuration data.

A later uninterrupted group explicitly derives its state from zero and performs twelve halfword zero stores at numerical address zero. No calls intervene within that group. Accessibility of address zero is not established.

Further groups use call-returned pointers or auxiliary register outputs. Some repeatedly store zero at an output-derived address and its double. Those outputs have no established validity, alignment, lifetime, or ownership.

### Scratch-global state and captures

The global represented as `_NotUsed` has a specific history, not merely unspecified “global zeroing”:

1. **Early assignment:** following stores through an auxiliary call output, it receives a shifted expression derived from an explicitly zero unsigned value. Its represented assigned value is therefore zero.
2. **Capture before calls:** much later, after a word-field store, the routine reads this global and retains the value across intervening calls. That captured value, shifted left by five, supplies a later 32-bit store at a call-derived address plus `0x14`. The capture is not a reread at the store.
3. **Later explicit clear:** after additional selector and word-region operations, the global is explicitly assigned zero again.
4. **Reread after calls:** several calls follow that clear, then a call-derived word field is cleared, and only then is `_NotUsed` read again. This captured unsigned word supplies later byte values and call arguments. It is not statically guaranteed to remain zero.
5. **Separate destination-forming read:** after still more calls and accesses through the live reset view, `_NotUsed` is read afresh and multiplied by `0x02000000`. This scaled value is retained across another call sequence and later forms a word-store destination by adding `0x14`.

The last read is independent of the earlier captured word. Under 32-bit wrapping arithmetic, its scale retains only the source’s low seven bits in the resulting address value. Accessibility of the result is unknown.

### Selector accesses and live reset reads

A recurring access reads an unsigned byte and stores a byte at that selector plus `0x11`. These selector-derived destinations range from `0x11` through `0x110`, inclusive. This is not a pointer-sized destination loaded from memory.

Selector sources include computed addresses with an offset of one. Calls frequently intervene before a later read of the same source, so repeated reads are independently observable and need not agree.

The global view represented as `Reset_1` is read at three distinct stages:

- An earlier read supplies a retained unsigned value used for a zero byte store at that value plus `0x11`, subsequent call arguments, and later selector-address calculations.
- Following the later `_NotUsed` clear and reread, a **fresh** `Reset_1` read supplies the destination base for a byte store of the captured scratch word’s low byte.
- After intervening calls, another **fresh** read supplies the destination base for a byte store of that captured scratch word shifted right by 22. This last reset value is retained for a subsequent word read at 64 times its value.

The source declaration of `Reset_1` is unavailable. It must not automatically be treated as an 8-bit selector, and the selector-derived destination bound above must not be applied to it without additional evidence.

After the word read through the final retained reset value, the loaded word is stored at four times its own value plus `0x14`. The later destination derived from the separate `_NotUsed` read receives that same loaded word.

### Word fields, state bytes, and low-memory word reads

Numerous 32-bit stores target a scaled base plus `0x14`; the scale is not uniformly four. Other direct byte offsets include `0x01`, `0x11`, and `0x1c`. These accesses establish locations and widths, not a complete object schema.

A retained base has its byte at offset `0x11` set to 8, then later to 5, with calls between the writes. At those stages, the word represented as `_DAT_00000044` is independently read for call arguments:

- After the state-byte write of 8, it supplies the middle argument of a three-argument call.
- After intervening calls and the state-byte write of 5, it is read again for a two-argument call.

Later, a third direct read of that word supplies a 32-bit store at eight times a call result plus `0x14`. After more calls, a separate word read occurs at `0x44` plus a derived index. That indexed access is not necessarily the same storage as the direct word at `0x44`.

Other word-region accesses read offsets zero and four and pass an address twelve bytes beyond the region to a dependency. Neither a complete allocation size nor an ownership protocol follows.

### Explicit shifted-result global output

Near the final phase, an indirect call produces an unsigned 32-bit result. The routine logically shifts it right by 18 and assigns the resulting word to the global represented as `_SupervisorCall`.

That assignment occurs **before** the next indirect call. The next call receives three equal arguments, each the shifted value, not three rereads of the global. The written value is between zero and `0x3fff`.

Subsequent calls use further transformations of this retained shifted result. A later, separate result is also shifted right by 18 and passed onward, but no second assignment to `_SupervisorCall` is shown.

### Final-loop recurrence

Before loop entry, additional word-field stores occur. A call-derived result shifted left by two supplies an initial unsigned scaled value. The routine reads an unsigned selector byte from numerical address one, then stores the scaled value’s low byte at selector plus `0x11`.

The loop maintains three distinct pieces of state:

- **Current scaled result:** initially the value just stored; replaced by later call results.
- **Retained byte-source word:** initially equal to the current scaled result; explicitly cleared at the end of the first iteration.
- **Previous selector:** initially the pre-loop selector; subsequently the latest selector read within the loop.

Each iteration has this observable progression:

1. The opening call consumes the current scaled result and the previous selector shifted left by 18.
2. Four further calls follow; the last produces a result used after the byte store.
3. The selector byte at numerical address one is reread.
4. A byte is stored at the new selector plus `0x11`, taking the retained byte-source word logically shifted right by 22 and truncated to eight bits.
5. A call consumes the result from step 2 shifted left by two.
6. Four further calls follow. The last result shifted left by two becomes the next iteration’s current scaled result.
7. The retained byte-source word is set to zero.

Thus only the retained byte-source word becomes permanently zero in the represented recurrence. The current scaled result continues changing with dependency results, and the next opening call uses the selector obtained during the preceding iteration.

There is no explicit exit, delay, cancellation check, or error branch.

## Side effects

Direct side effects include byte, halfword, and word stores; five reset-global clears; two scratch-global zero assignments with intervening captures and rereads; and the shifted-result global output.

Unknown dependencies may introduce further effects. No global preservation, synchronization, reentrancy, rollback, idempotence, or memory ownership guarantee is established.

Computed stores may alias each other or global storage. Equal-value repeated writes remain distinct observable operations, especially for device memory. Earlier effects are not visibly undone if a later access or call fails.

No explicit diagnostic, error return, exception translation, or recovery mechanism appears.

## Dependencies

**F-opaque-001** designates the unresolved indirect-call dependency set for this document. It is an opaque reference label, not a claim that every call targets one implementation. No resolved opaque IDs for individual targets are supplied.

Its sites consume explicit zeros, scaled values, addresses, split result halves, captured globals, and auxiliary register outputs. Results include represented 32-bit words, 64-bit quantities, and incompletely specified register outputs.

The dependency contracts remain **documented_only**. Allocation, release, copying, hardware behavior, global preservation, and failure semantics are unknown.

## Acceptance examples

These are conditional static examples, not executed tests.

### Entry and branch selection

With first argument 3 and incoming byte `0xa7`, the first store writes `0xa7` at numerical address 6 before any call. The first call’s two explicit arguments are `0x3000`.

A conditional-region result of `0x80000000` selects the extra sequence; result 1 does not. Both attempt the preceding byte store first.

### Halfword truncation

With \(P=2\), \(H_{15}=0\) and \(H_7=\texttt{0x0100}\). For valid disjoint ordinary memory, the first group ends with zero at address 256 and `0x0100` at address 128. Earlier writes of the fourth argument at address 256 still occur.

### Independent address-global reads

If the three reads yield \(A=1\), \(B=2\), and \(C=3\), the six zero-store destinations are, in order:

192, 64, `0x100000`, `0x80000`, `0x100000`, `0x80000`.

Acceptance must not substitute a single captured global value for all three.

### Captured versus live globals

If `_NotUsed` is captured as 3 before intervening calls, the associated later store uses 96 under ordinary arithmetic, even if a call changes the global.

If calls change it to `0x0040005a` after the later explicit clear but before its reread, the subsequent captured-word byte outputs are `0x5a` and 1. Fresh `Reset_1` reads may give those stores different destinations. A later `_NotUsed` read independently determines the scaled word-store destination.

### Shifted-result output

If the relevant unsigned result is `0x80000000`, `_SupervisorCall` receives `0x2000` before the next call receives three arguments equal to `0x2000`. Acceptance must not require the global to remain unchanged after that call.

### Loop recurrence

If the initial scaled result is `0x00c00000` and the pre-loop selector is 2, the first opening call receives `0x00c00000` and `0x00080000`.

If the selector is then reread as 7, the in-loop byte store writes 3 at `0x18`. If the final result-producing call returns 5, the next opening call receives 20 and `0x001c0000`. Subsequent iterations write zero at the retained-word byte-store site, but their opening call inputs remain result- and selector-dependent.

## Uncertainties

The following remain **documented_only**:

- Authentic function boundaries and executable control flow.
- Calling conventions and auxiliary register-output meanings.
- Exact dependency identities and effects.
- Signed overflow, shifts, pointer conversions, and address wrapping.
- Alignment requirements and multi-byte byte order.
- Global declaration widths where not supplied, including `Reset_1`.
- Aliasing among global views and computed destinations.
- Accessibility and meaning of zero and other low addresses.
- Whether storage is ordinary memory, device memory, or invalid.
- Failure behavior and application-level intent.

## Evidence

This contract rests solely on static examination of the supplied representation. Embedded comments, symbolic names, prior prose, and reviewer feedback do not independently establish behavior.

Established evidence includes explicit access widths and ordering, three separate address-global reads, the scratch-global assignment/capture/reread history, live reset-view reads, repeated low-memory word reads, the shifted-result global assignment before its consuming call, and the final loop’s separate changing and cleared state.

Machine-arithmetic interpretations and possible application intent are identified separately. No dependency inspection, implementation access, runtime tests, smoke execution, or external validation has been performed.
