<!-- Trusted provenance: F-4b3f8bd4e5cc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4b3f8bd4e5cc

## Purpose

F-4b3f8bd4e5cc performs an ordered sequence of indirect calls and memory accesses, then enters an unconditional loop containing further calls and byte writes. Its directly visible effects include 8-bit, 16-bit, and 32-bit stores, repeated global assignments, and destination addresses calculated from argument values, global reads, call results, and byte selectors.

Setup or device-control activity is **inferred intent** only. The supplied representation does not establish an application-level operation, device, protocol, or conventional object model. Repeated zero stores do not by themselves establish reset semantics.

This contract describes static evidence from the supplied representation. It does not establish the accuracy of the recovered interface, calling convention, or control flow. All acceptance examples are conditional; no runtime tests have been performed.

## Interface

### Explicit arguments

| Position | Displayed width and interpretation | Visible use |
|---|---|---|
| First | 32-bit unspecified value | No explicit use appears. |
| Second | 32-bit unspecified value | No explicit use appears. |
| Third | Address of a signed 16-bit quantity | Its numeric address is shifted and multiplied to construct arguments and store destinations; the original address also receives a 16-bit store. |
| Fourth | 16-bit unspecified value | Supplies repeated early halfword stores. |

The third argument is not established as a conventional buffer. There is no accompanying capacity, element count, allocation boundary, or bounds check. Merely making the original 16-bit object writable does not satisfy the requirements of the other derived accesses.

The lack of explicit uses for the first two arguments does not prove their irrelevance to the executable’s actual interface. Calling-convention recovery remains incomplete.

### Additional entry state

Execution also depends on:

- An incoming return-link-like value used to construct the first indirect-call target.
- An incoming 32-bit register value, shifted left by four for the first call.
- An incoming signed 16-bit register value, shifted left by five for early stores.
- Global storage read or written throughout the body.
- Primary, paired, and secondary-register outputs of unresolved calls.

Consequently, the four displayed arguments alone do not define a complete invocation state.

### Results and termination

No explicit result or normal return is visible.

If execution reaches the final loop, and every subsequent call and memory access completes, execution continues indefinitely. A dependency may block, fault, terminate execution, or transfer control elsewhere; its behavior is not supplied.

### Preconditions

Completion of any execution prefix requires that all reached call targets be executable, the actual calling convention be satisfied, and all reached memory accesses be permitted at their calculated addresses and widths. Call-produced values used as addresses must support the corresponding accesses.

No visible validation enforces these conditions. Null, low-address, alignment, executable-target, and arithmetic checks are absent.

## Behavior

### Arithmetic and access widths

The representation distinguishes bytes, halfwords, words, and paired-width results:

- Byte accesses transfer 8 bits. Byte stores retain the low eight bits.
- Halfword accesses transfer 16 bits. Halfword stores retain the low sixteen bits.
- Word accesses transfer 32 bits.
- Some results are represented as 64 bits and separated into low and high 32-bit portions. Whether this denotes one 64-bit return value or two register results is unresolved.
- Explicit unsigned right shifts are logical.
- Address arithmetic is generally represented using 32-bit quantities.

Signed left shifts, signed multiplication, and pointer-to-integer conversions prevent a portable-language interpretation of every expression. Where arithmetic below is simplified using fixed-width bit vectors, the assumption is explicitly a 32-bit machine-arithmetic model, not a claim that overflowing signed operations have portable semantics.

Byte order, alignment requirements, and the treatment of invalid addresses are **documented_only**.

### Initial calls and argument-derived stores

Four indirect calls occur before the first direct store. The first receives twice the third argument’s numeric address and the incoming 32-bit register value shifted left by four. The third receives twice the third argument’s numeric address in both displayed argument positions. The second and fourth have no displayed arguments.

For this subsection only:

- \(P\) is the third argument’s numeric address.
- \(V\) is the fourth argument’s 16-bit value.
- \(R\) is the low sixteen bits of the incoming signed 16-bit register value shifted left by five.
- \(U\) is the low sixteen bits of \(P\) shifted left by seven.

The first eighteen direct writes are halfword writes, ordered as follows:

| Write positions | Destination sequence | Value sequence |
|---|---|---|
| 1–2 | \(2P\), then \(P\) | \(V\), then \(R\) |
| 3–4 | \(128P\), then \(64P\) | \(V\), then \(R\) |
| 5–10 | Three repetitions of \(128P\), then \(64P\) | \(V\), then \(U\) |
| 11–18 | Four repetitions of \(128P\), then \(64P\) | Zero, then \(U\) |

Repeated stores remain separate events even when their addresses and values are equal. Aliasing changes which contents survive, not the displayed store order.

There is no visible read of the original halfword addressed by the third argument before these stores.

### Three global reads followed by six clears

After the initial eighteen writes, the function reads the same initial numeric global **three separate times before the first halfword clear**.

Denote these 32-bit observations by \(G_1\), \(G_2\), and \(G_3\), in read order:

1. The first observation, \(G_1\), is retained for the final four clear destinations.
2. The second observation, \(G_2\), determines the second clear destination.
3. The third observation, \(G_3\), determines the first clear destination.

The ensuing six halfword stores all write zero:

| Clear order | Numeric destination |
|---|---:|
| 1 | \(64G_3\) |
| 2 | \(32G_2\) |
| 3 | \(2^{20}G_1\) |
| 4 | \(2^{19}G_1\) |
| 5 | \(2^{20}G_1\) |
| 6 | \(2^{19}G_1\) |

No indirect call intervenes between these three displayed reads or between these six stores. Nevertheless, the representation does not establish that the three observations are equal. Equality requires an explicit stability assumption covering the reads, including any relevant external or memory-mapped behavior.

The final four addresses use the first captured observation; they do not reread the global. A clear that overlaps that global therefore does not change those already captured address operands. It may still change storage observed later.

### Call-dependent setup

The function next assigns zero repeatedly to a recurring control global, interleaving those assignments with indirect-call chains.

Displayed arguments include four zeros, pairs of zeros, a prior result shifted left by eight, and earlier results repeated in multiple positions. Calls with no displayed arguments occur throughout. No visible status check gates continued progress.

These calls are observable dependencies, not established pure computations. They may change globals, selector memory, or other state used later.

### Call-derived halfword sequences

A substantial following section constructs address-like values from high 32-bit portions of paired results shifted left by sixteen. For a resulting numeric base \(A\), recurring store destinations include:

- \(2A\).
- \(A\).
- \(A + ((A \mathbin{\&} 0xFFFFFF) \mathbin{\gg} 14)\).
- \(256A\).
- \(256A\) plus a separately obtained call result.

The adjusted-address term selects bits 14 through 23 as a nonnegative offset; it is not a field displacement established by an object layout.

The early groups write at the doubled base, then the adjusted base, then revisit the doubled base, and finally write at the base itself. Later groups write at the doubled and adjusted bases, execute further calls, write at the call-offset destination, and then write at the unadjusted \(256A\) destination.

Values include explicit zeros, retained halfwords from earlier groups, truncated shifted bases, and a masked extraction shifted into the top bit of a halfword. Under a 32-bit bit-vector model, the last extraction retains only the contributing source bit after halfword truncation.

The same model makes many shifted-base halfword values zero: forming \(A\) by shifting left sixteen clears its low sixteen bits, and further left shifts do not restore them. This simplification concerns the **stored value**, not necessarily its destination.

The section concludes with stores through another related base derived by masking and shifting, stores of a truncated call result at doubled destinations, repeated zero stores at corresponding bases, and two repeated zero pairs using scaling factors \(2^{23}\) and \(2^{22}\). Another direct zero assignment to the recurring control global follows.

### Zero-derived and secondary-result stores

Several subsequent captured numeric operands are explicitly zero. Calls receive arguments calculated from those operands, but their local captured values are not replaced by the calls’ primary results.

In the displayed model, twelve following halfword stores therefore write zero to numeric address zero. These comprise two repeated doubled/base pairs and additional scaled expressions involving 128, 256, \(2^{26}\), and \(2^{27}\). Their distinct write events must not be collapsed.

After another control-global clear, a primary call-result address receives two halfword zero stores: first at twice the address, then at the address itself.

Four groups then use secondary-register outputs as addresses:

- Each of the first three groups performs two doubled/base zero pairs.
- The fourth performs one doubled/base zero pair.

These secondary outputs are not explicit formal return values in the displayed interface. Their ABI status is unresolved.

A separate state global is subsequently assigned an expression derived from a captured zero, producing zero in the displayed arithmetic.

### Byte routing and word-slot operations

Much of the remaining body alternates indirect-call chains with byte and word accesses.

A recurring byte-routing operation reads an unsigned byte from a computed selector location and writes a byte at the selector’s **numeric value plus 17**. Thus, for this pattern, the destination is between numeric addresses 17 and 272 inclusive. The selector read does not load a full-width pointer.

Selector locations include computed addresses with an added byte offset of 1. Their bases may be call-produced, scaled, derived from paired results, or themselves calculated from an earlier selector.

Routed values include:

- Zero.
- Low bytes of shifted call results.
- Low bytes of separately read words.
- Low bytes of captured unsigned words logically shifted right by 22.
- Low bytes of masked-and-shifted extractions.

Many value writes are followed by calls and then a zero write. Selector bytes are read again at numerous such boundaries. A later zero write therefore need not target the earlier value write’s destination. Some related writes also use different selector-location formulas.

Word accesses frequently target a scaled numeric quantity plus 20. Scaling factors include 4, 8, 16, 512, and larger powers of two. Stored words include zero, captured results, shifted values, selectors widened to words, and values read elsewhere.

Visible access relationships also include:

- Reading a word at a derived base and another word at base plus 4.
- Passing a derived address at base plus 12 to a dependency.
- Writing a byte at a scaled base plus 28.
- Writing the same captured byte first at a derived base plus 17, then at that base plus 1.
- Writing literal byte 8 at a captured base plus 17, executing calls, and later writing literal byte 5 at that same captured-base offset.

These are individual access relationships, not evidence of one complete structure, allocation size, or ownership boundary. In particular, direct base-plus-17 writes are not all selector-routed and do not all share the 17–272 destination bound.

A word at numeric address 68 is read repeatedly for calls and stores. Other word reads use derived offsets added to 68. Separate reads must not be treated as one stable observation without additional guarantees.

### Later global observations

The separate state global is directly cleared again later. Calls intervene before a subsequent read, so that read is not established to return zero. A later use reads the global again rather than necessarily reusing the earlier observation.

Another global supplies address-like values on separate reads. These observations support direct byte stores at value plus 17 and a word read at a value scaled by 64. The distinct global reads cannot be merged on the assumption that dependencies preserve the storage.

Near the end, a 32-bit unsigned call result is logically shifted right by eighteen and assigned to another global. The assigned value is in the range 0–16,383. Shifting that captured value right by nineteen yields zero. This fact does not establish the global’s value after subsequent calls.

Further calls and word writes follow, including a store using a secondary-register-derived destination and stores at scaled-result-plus-20 addresses.

### Final nonterminating phase

Before entering the loop, a captured selector-base operand is zero. The function reads an unsigned byte from numeric address 1 and writes the low byte of a call result shifted left by two at the selected numeric address plus 17.

Each loop iteration contains:

- A first chain of five indirect calls.
- A fresh unsigned-byte read from numeric address 1.
- One selector-routed byte write.
- A second chain of five indirect calls.

The first chain begins with the current shifted call result and the previously captured selector shifted left by eighteen. The second chain begins with the first chain’s final result shifted left by two. Its final result, also shifted left by two, becomes the next iteration’s current shifted quantity.

For the first loop write, the stored byte is the low byte of the original pre-loop shifted quantity logically shifted right by 22. At the end of that iteration, the captured extraction source becomes zero. Every later direct loop byte write therefore supplies zero in the displayed model.

The selector continues to be read again, so destinations may change. No exit condition or normal return is visible.

## Side effects

Directly visible side effects comprise indirect calls, byte and word reads, byte/halfword/word stores, and repeated global assignments.

There is no directly identifiable allocation, release, reference-count update, or ownership transfer. This does not establish their absence inside unresolved dependencies. Ownership of every accessed region is **documented_only**.

Repeated stores are preserved as separate events. Whether they are ordinary memory operations or externally significant transactions is unknown. The contract describes displayed order, not a guaranteed hardware ordering, atomicity, synchronization, or interrupt model.

No visible error result, rollback, validation response, or recovery path exists. A failing access or dependency can prevent later effects after earlier effects have already occurred. The final unconditional repetition is not established as an error-retry mechanism.

## Dependencies

The only supplied opaque function identity is F-4b3f8bd4e5cc. No opaque identities are supplied for its indirect callees; those dependencies remain unresolved rather than being assigned invented identities or descriptive function names.

Their visible contributions include receiving zero-filled and shifted argument combinations, returning primary or paired results, and leaving secondary-register values subsequently consumed as addresses or arguments.

Similar target-construction patterns do not prove identical callees. Displayed argument counts do not establish correct prototypes.

No dependency is assumed to preserve globals, selectors, captured-address memory, ownership, or execution continuity. No dependency is assumed to allocate or release memory.

## Acceptance examples

These are conditional static acceptance cases, not executed tests.

1. **Initial store prefix.** With valid call targets and accessible destinations, the first direct store writes the fourth argument as a halfword at \(2P\). The next writes the captured shifted incoming halfword at \(P\).

2. **Distinct global observations.** If the three ordered global reads return 1, 2, and 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. All products fit signed 32-bit positive range. Using one observation for all six destinations would not match this case.

3. **Stable-global special case.** If an explicit stability assumption makes all three reads return \(G\), the destinations simplify to \(64G\), \(32G\), \(2^{20}G\), and \(2^{19}G\), with the last two repeated. Stability is an added condition, not established behavior.

4. **Captured operands survive overlapping clears.** If an early clear overlaps the initial numeric global, the final four clear addresses still use the first captured observation, provided execution continues. Their operands are not reread after that store.

5. **Repeated stores.** With independently observable writes, the final four initial pairs remain four zero stores at \(128P\), each followed by a store of \(U\) at \(64P\). Final memory contents alone are insufficient evidence of this sequence.

6. **Selector interpretation.** A selector value of 255 routes the corresponding byte write to numeric address 272, not to a full-width pointer obtained from address 255.

7. **Mutation across calls.** If separately read selectors are 3 and 9, their corresponding destinations are 20 and 26. Intervening calls do not justify keeping the earlier destination.

8. **Truncation and reloads.** A halfword store whose value has low sixteen bits 0x8000 transfers that bit pattern without visible saturation. A global read after intervening calls uses its new observation, even if the function previously cleared that global.

9. **Loop continuation.** If all loop operations complete, another iteration follows. Only the first loop byte write may use the nonzero captured extraction; subsequent direct loop writes supply zero while continuing to reread the selector.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the recovered function boundary, argument list, and control flow.
- Actual calling convention and required incoming register state.
- Indirect dependency identities, prototypes, side effects, and ownership behavior.
- Meaning of secondary-register outputs.
- Executable semantics of overflowing signed arithmetic and address conversions.
- Global widths where no explicit-width access establishes them.
- Storage overlap among globals and derived destinations.
- Stability and memory semantics of the three initial global reads.
- Memory permissions, alignment, byte order, and low-address validity.
- Atomicity, hardware ordering, concurrency, and device behavior.
- Reachability or effects of omitted material.
- Runtime faults, blocking, nonlocal transfers, and termination.
- Application-level meanings of the constants and writes.

These unknowns do not erase the displayed read/write distinctions, and they do not justify assuming state preservation across dependencies.

## Evidence

**Established static evidence:** the supplied representation contains four initial calls before direct writes; eighteen initial halfword stores; three ordered reads of the initial numeric global before six zero-halfword stores; call-derived and secondary-register-derived destinations; unsigned-byte routing; word-slot operations; repeated global assignments; and an unconditional final loop with two five-call chains per iteration.

**Evidence limitations:** supplied annotations report omitted unreachable material and overlapping global storage. These annotations limit confidence but do not establish intended behavior. Incomplete entry-state information and inconsistent displayed call shapes prevent an ABI-complete contract.

**Inferred intent:** the repeated clearing and configuration-shaped access patterns suggest setup or control activity. No particular subsystem, reset operation, or protocol is established.

**Verification status:** static review of the supplied text only. No executable inspection, dependency resolution, runtime tests, or observed memory traces have been performed.
