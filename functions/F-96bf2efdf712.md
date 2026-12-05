<!-- Trusted provenance: F-96bf2efdf712; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-96bf2efdf712

## Purpose

F-96bf2efdf712 performs a finite, ordered sequence of indirect calls and raw memory accesses, then enters an unconditional repeating phase. The supplied static representation contains no normal return.

Its observable behavior comprises:

- Byte, halfword, and word reads and writes at numerically constructed addresses.
- Repeated accesses to identical destinations.
- Fresh shared-memory reads separated from earlier reads by stores or indirect calls.
- Propagation of primary, paired, and secondary call results into arguments, addresses, and stored values.
- An indefinitely repeating sequence of calls and selector-directed byte writes.

**Inferred intent:** The finite prefix resembles initialization followed by ongoing processing. No device, protocol, object model, or reset operation is established. Descriptive names in the supplied material do not establish semantics.

This is a conditional static behavioral contract. Execution of each later operation requires completion of preceding calls and memory accesses.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the visible body |
| Second | Opaque 32-bit value | No explicit use in the visible body |
| Third | Address represented as a pointer to a signed 16-bit element | Used directly as a halfword destination and numerically in address calculations |
| Fourth | Opaque 16-bit value | Repeatedly stored during the initial phase |

The third argument does not establish an array, allocation, or accessible extent. Doubling its numeric address does not mean advancing by one halfword.

The first two arguments are unused in the visible expressions; this does not establish that the actual calling convention or dependencies ignore their incoming machine-state locations.

### Additional inputs and outputs

Execution also depends on incoming 32-bit state, incoming signed 16-bit state, an incoming control/link value used to construct the first call target, shared memory, and secondary results left by dependencies.

There is no represented return value or normal completion. Outputs are the ordered accesses, calls, shared-state changes, and their consequences.

### Widths and preconditions

Addresses and ordinary calculations are represented as 32-bit quantities. Stores retain their destination width: 8, 16, or 32 bits. Some dependency results are represented as 64-bit containers, with low and high 32-bit portions consumed separately. Explicitly unsigned right shifts are logical.

Arithmetic deductions below use a **conditional low-32-bit interpretation**: address arithmetic retains the low 32 bits, independently of subsequent truncation to a stored byte or halfword. Exact machine semantics corresponding to signed overflow and signed left shifts remain **documented_only**.

Continued execution requires valid call targets and accessible destinations for every reached operation, including numeric addresses zero and one. No checks establish these conditions. Alignment requirements, endianness, and the behavior of special memory are unresolved.

## Behavior

### 1. Initial calls and argument-derived stores

Let \(P\) be the third argument’s numeric address, \(H\) the fourth argument, and \(S\) the incoming signed 16-bit state.

Four indirect calls precede the first explicit store:

- The first receives \(2P\) and incoming 32-bit state shifted left by four.
- The second has no explicit arguments.
- The third receives \(2P\) in both explicit argument positions.
- The fourth has no explicit arguments.

The first target depends on incoming control/link state. The other targets are constructed from represented numeric target values and offsets. Missing explicit arguments do not establish an argument-free ABI.

After those calls return, eighteen halfword stores occur without intervening calls:

| Store positions | Destinations, in order | Values |
|---|---|---|
| 1–2 | \(2P,\ P\) | \(H,\ \operatorname{low16}(S\ll5)\) |
| 3–4 | \(128P,\ 64P\) | \(H,\ \operatorname{low16}(S\ll5)\) |
| 5–10 | Three repetitions of \(128P,\ 64P\) | \(H,\ \operatorname{low16}(P\ll7)\) |
| 11–18 | Four repetitions of \(128P,\ 64P\) | Zero, \(\operatorname{low16}(P\ll7)\) |

Duplicate writes and aliasing remain observable. Final memory contents alone do not describe this phase.

### 2. Three shared reads and six clears

The next group reads one shared 32-bit location **three separate times before any of its six halfword stores**:

1. The first read is retained for four later destinations.
2. The second read determines a destination scaled by 32.
3. The third read determines a destination scaled by 64 and is followed by the first store.

If these read results are \(G_1,G_2,G_3\), the zero-halfword destinations are, in order:

\[
64G_3,\quad32G_2,\quad
1{,}048{,}576G_1,\quad524{,}288G_1,\quad
1{,}048{,}576G_1,\quad524{,}288G_1.
\]

There is no intervening call within this group. Nevertheless, equality of the three read results is not established. They must not be merged without an independently established memory-access model.

A shared control location is then assigned zero. The following early chains contain two further explicit zero assignments to that location, separating call groups. Calls receive all-zero arguments, retained results, and shifted results. One result is forwarded both unchanged and shifted left by eight. Subsequent chains separate represented 64-bit results into their low and high 32-bit portions.

No result selects an explicit error-handling branch.

### 3. Result-derived halfword operations

A substantial phase constructs addresses from high 32-bit call-result portions shifted left by 16. For such an address \(A\), recurring destinations include:

- \(2A\).
- \(A+((A\mathbin{\&}\text{0x00FFFFFF})\gg14)\).
- \(A\).
- \(256A\).
- \(256A\) plus a separately obtained call-result displacement.

The first four-store group writes, in order:

1. Zero at \(2A\).
2. Zero at the masked-offset destination.
3. \(\operatorname{low16}(A\ll2)\) at \(2A\).
4. \(\operatorname{low16}(A\ll8)\) at \(A\).

The next corresponding group writes zero at \(2A\), a retained halfword at its masked-offset destination, zero again at \(2A\), and a newly calculated shifted-address halfword at \(A\).

Later groups write at doubled and masked-offset addresses, execute dependency calls, then write at the displacement-plus-\(256A\) address followed by \(256A\) itself. Retained halfword values carry across groups; those stores are not replaced by reads of their earlier destinations.

Under the stated width interpretation:

- \(A\) has a zero low halfword.
- Halfword truncations of \(A\), \(A\ll2\), \(A\ll8\), and \(A\ll10\) are zero.
- **The 32-bit address \(256A\) is not necessarily zero.** For example, \(256\times\text{0x12340000}\) retains \(\text{0x34000000}\).
- A zero stored halfword therefore does not imply a zero destination.
- The halfword truncation of \(((A\mathbin{\&}\text{0x3FFFFFFF})\gg20)\ll15\) can be either zero or 0x8000; only bit 20 of \(A\) contributes to that truncation.

Near this phase’s end, a further address is obtained by masking a retained address to 24 bits and shifting right by eight. Paired halfword stores use that address and its double. Additional repeated stores use the retained address, its double, and two scales of its unsigned upper halfword. Another explicit shared-control clear follows.

### 4. Established zero-address stores and secondary-result stores

A subsequent call sequence uses retained values explicitly established as zero. Its following twelve halfword stores all have numeric destination zero and value zero. This conclusion follows from those zero-valued operands, not from the multiplication discussed above.

Another shared-control clear follows.

A later primary-result-derived address receives zero halfwords first at twice its numeric value and then at the address itself. Four subsequent call groups obtain addresses through secondary machine results:

- Each of the first three performs the doubled-address/address pair twice.
- The fourth performs that pair once.

A separate shared location, called **scratch state** here solely to distinguish it, is then explicitly assigned zero.

### 5. Selector-directed bytes and word accesses

The central finite portion intersperses many indirect calls with byte and word accesses.

A recurring operation reads an unsigned selector byte and writes one byte at numeric address \(17+\text{selector}\). These destinations range from 17 through 272 inclusive. The addition is not truncated to eight bits.

Selector addresses use varying scales and offsets, including twice a retained value plus one, four times a value plus one, and larger power-of-two scales. These are distinct address calculations, not an established uniform array layout.

Stored bytes include zero and low bytes of:

- Shifted call results.
- Word reads.
- Retained unsigned words shifted right by 22.
- Masked and shifted values.

Frequently, a selector-directed write precedes a call chain and another selector-directed write follows it. A fresh selector read after those calls can select a different destination. The later write is not necessarily a restoration or clear of the earlier destination.

Word accesses frequently use a calculated base plus 20. Bases include scaled call results, retained read values, and masked-and-shifted quantities. Values include zero, scaled results, retained words, and newly read words. The recurring offset does not establish a structure or header.

Other explicit operations include paired direct byte stores at offsets 17 and 1 from a calculated base, in that order. One pair stores the low byte of a word-derived quantity scaled by 1,024, which is zero under fixed-width truncation. Another pair stores a retained shifted-result byte.

### 6. Ordered shared reads and later direct accesses

The following boundaries remain distinct even when a location’s semantic role is unknown.

#### First reset-related selector read

During the central byte sequence, the function reads a reset-related shared selector for the **first** time and writes a zero byte at its numeric value plus 17.

Calls and additional selector-directed accesses follow. This retained value later participates in calculating another selector-byte address; that derived byte read is not another read of the shared selector.

The shared selector’s storage width and unsigned-byte range are not independently established. The 17–272 destination bound applies to explicit unsigned-byte selectors, not automatically to this shared value.

#### Scratch read retained across calls

After a result-derived word store, the function reads scratch state and retains that result.

Seven indirect calls occur before a word store at four times a newly obtained result plus 20. The stored word is the **retained scratch read shifted left by five**, not a fresh scratch read. Later dependency effects on scratch state do not change that retained operand in the represented data flow.

#### Separate absolute-address-68 reads

At another point, the function reads a word through a retained calculated base, shifts it left by ten, and directly writes byte value 8 at that base plus 17.

It then reads a 32-bit value from numeric address 68 for a call argument. After five indirect calls, it directly writes byte value 5 at the same base plus 17. A **fresh 32-bit read from numeric address 68** supplies an argument to the next call.

These two reads cannot be replaced by a single capture.

#### Word fields at offsets zero and four

Later groups read words at offsets zero and four from calculated bases. They use the first word to form a selector-byte address and the second word to supply a stored byte. An address twelve bytes beyond the calculated base is passed to dependencies.

Selector memory is reread after intervening calls. One subsequent stored byte comes from the retained second word logically shifted right by 22.

#### Scratch clear, intervening store, and reread

Later still, scratch state is explicitly assigned zero. Five indirect calls follow. The function then writes a zero word at four times the final result plus 20 and **only afterward rereads scratch state**.

That reread is retained. It is not guaranteed to return zero: dependencies and the intervening word store can affect memory, and aliasing has not been excluded.

Five further calls precede the **second reset-related selector read**. Its value plus 17 selects a destination receiving the low byte of the retained scratch read.

Nine indirect calls then precede the **third reset-related selector read**. Its value plus 17 selects a destination receiving the low byte of that same retained scratch read logically shifted right by 22. The second and third selector values need not agree.

After five more calls, a word is read at 64 times the third selector value. That word is stored at four times its own numeric value plus 20.

The function then makes a **fresh scratch-state read**, distinct from the retained scratch value above. This fresh value is multiplied by 33,554,432 to construct a retained destination base. Five calls intervene before the previously read word is stored at that base plus 20.

#### Later absolute and offset-68 reads

Farther along, another fresh 32-bit read from numeric address 68 supplies a word stored at eight times a call result plus 20.

After five calls, a separate word read uses a retained masked-and-shifted value **plus 68**, and its result is stored at four times a newly obtained result plus 20. This is a calculated-address read, not necessarily another absolute-address-68 read.

#### Other late shared output

A later unsigned call result is logically shifted right by 18 and assigned to another shared location. The retained shifted value lies between zero and 16,383, so its subsequent logical right shift by 19 is zero.

This bound applies to the retained value. It does not constrain later contents of the shared destination after unknown calls.

### 7. Terminal repeating phase

Before the loop, further call groups and word stores occur. The function retains a zero-valued state, obtains a call result shifted left by two, reads an unsigned byte from numeric address one, and writes the low byte of the shifted result at 17 plus that byte.

If reached, the unconditional loop executes at least once. Every iteration contains:

- Five indirect calls. The first receives the current shifted result and the retained selector byte shifted left by 18.
- A fresh byte read from numeric address one.
- A byte write at 17 plus the newly read selector.
- Five more indirect calls. Their first call receives the preceding result shifted left by two.
- An update of the shifted-result state from the final call result, and replacement of a separate retained write-value state with zero.

The selected write inside the first iteration uses the low byte of the initially retained shifted result logically shifted right by 22. Every subsequent iteration uses zero at that write point.

The changing call-input state and the state forced to zero are distinct. Selector reads continue on every iteration. There is no visible counter, condition, or exit.

## Side effects

The contract preserves access width, duplicate writes, fresh reads, retained values, and intervening call boundaries. Numerically equal destinations may alias shared locations or other accesses.

No explicit allocation, release, or ownership transfer is established. Arguments and calculated addresses have no demonstrated allocation ownership. Dependencies may retain, mutate, allocate, or release memory; their unavailable implementations provide no preservation guarantee.

There is no represented validation, error return, rollback, fault handler, or recovery path. Invalid accesses, nonreturning dependencies, or external interruption can prevent further progress. Nontermination is conditional on reaching the final loop and continued completion of its operations.

Atomicity, volatility, memory barriers, concurrency guarantees, and exact shared-symbol overlap remain **documented_only**. Source-level access order does not independently establish a hardware memory-ordering model.

## Dependencies

The supplied dependency map identifies F-96bf2efdf712 only. No opaque function IDs are supplied for its indirect callees; their identities remain **documented_only unresolved dependencies**.

Their established integration consists of target construction, explicit argument transformations, ordering relative to memory accesses, and consumption of primary, paired, or secondary results.

Repeated target-offset patterns do not establish identical callees. No dependency is assumed pure, returning, global-preserving, or ownership-neutral.

## Acceptance examples

These examples are conditional static expectations, not executed tests.

1. **Initial order:** If the first four calls return, the first store writes \(H\) as a halfword at \(2P\); the second writes the truncated five-bit shift of incoming signed state at \(P\).

2. **Signed-state truncation:** With incoming signed state −1 and fixed-width shift semantics, the corresponding early halfword value is 0xFFE0, without saturation.

3. **Aliased initial destinations:** With \(P=0\) and permitted address-zero accesses, all eighteen initial stores target zero. Their values and order remain distinct events.

4. **Address width versus stored width:** With \(A=\text{0x12340000}\), \(256A=\text{0x34000000}\) under low-32-bit arithmetic. A halfword derived from \(A\ll8\) is zero, but its store at \(256A\) targets 0x34000000, not zero.

5. **Three different shared reads:** If the initial shared reads return 1, 2, and 3, the six zero-halfword destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

6. **Selector maximum:** An explicit unsigned selector byte of 255 selects address 272, not address 16.

7. **Selector mutation:** Selector reads of 4 and then 9 select addresses 21 and 26. A later zero write need not clear the earlier destination.

8. **Retained scratch value:** If the first retained scratch read is 3 and a dependency later changes scratch state to 7, the specified shifted word store still contains 96 under fixed-width arithmetic.

9. **Post-clear scratch reread:** If calls after the later clear leave scratch state as 5, the reread can supply byte value 5 to the second reset-selector-directed write. Zero is not required.

10. **Fresh reads remain fresh:** Changes between the three reset-selector reads or between the separate absolute-address-68 reads may affect their respective consumers. Reusing an earlier capture is not equivalent.

11. **Terminal writes:** If the initial shifted retained value is 0x02000000, the first in-loop selected byte is 8. Subsequent iterations write zero there while continuing calls and fresh selector reads.

## Uncertainties

The following remain **documented_only**:

- Actual ABI and completeness of explicit arguments and incoming state.
- Indirect callee identities, effects, ownership behavior, and return guarantees.
- Whether represented 64-bit results are wide returns or paired machine outputs.
- Exact signed-overflow and signed-shift machine semantics.
- Address validity, alignment, and special-memory behavior.
- Some shared-location widths and their exact overlap relationships.
- Hardware ordering and concurrent-observer guarantees.
- Behavior of material reported as omitted or unreachable.
- Domain-specific intent.

These unknowns do not erase explicit read boundaries or justify replacing fresh reads with retained values.

## Evidence

The supplied static representation establishes the access widths, arithmetic expressions, ordered shared reads, stores, indirect-call boundaries, result consumption, and unconditional terminal loop described above.

Comments, symbolic names, the prior draft, and reviewer feedback are descriptive data, not independent behavioral authority. Intent claims are identified as inference; width-based simplifications are conditional.

A host-generated provenance envelope was supplied containing the function identifier and a pinned snapshot identifier. Receipt of that envelope is distinct from independently verifying the underlying snapshot, which did not occur. The snapshot identifier is not reproduced here.

No runtime tests have been performed. No independent machine-level verification or dependency implementation inspection was performed.
