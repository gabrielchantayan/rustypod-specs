<!-- Trusted provenance: F-fb070cc7f89c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fb070cc7f89c

## Purpose

F-fb070cc7f89c performs an ordered sequence of indirect calls, memory reads, narrow and full-word writes, and global-state updates. If execution reaches the final phase, it enters an unconditional loop. No normal return or explicit status result is represented.

**Established static evidence:** access widths include 8, 16, and 32 bits. Addresses are derived from argument values, captured globals, dependency results, secondary result channels, and low numerical addresses. Repeated accesses and intervening calls are behaviorally significant.

**Inferred intent:** clearing sequences and state-byte changes suggest initialization or control activity. No device, protocol, object model, or successful initialization condition is established.

This is a static behavioral contract. Every later effect is conditional on preceding calls returning and preceding accesses completing.

## Interface

### Explicit inputs

| Position | Represented width and interpretation | Visible use |
|---|---|---|
| First | Uninterpreted 32-bit value | No explicit use |
| Second | Uninterpreted 32-bit value | No explicit use |
| Third | Address of a signed 16-bit quantity, also converted to a 32-bit integer | Halfword destination, numerical address scaling, call arguments, and truncated values |
| Fourth | Uninterpreted 16-bit value | Opening halfword stores |

The third input is not used solely as an ordinary object pointer. Its numerical address is multiplied by 2, 64, and 128, among other transformations. Accessibility at the original address does not establish accessibility at those transformed addresses.

Additional incoming machine state supplies:

- A control-flow-related value used to construct the first indirect target.
- A 32-bit value shifted left by four for the first call.
- A signed 16-bit value shifted left by five for early halfword stores.

Their provenance and calling convention are **documented_only**. The two explicitly unused arguments do not establish that other incoming machine state is irrelevant.

### Outputs and preconditions

There is no explicit return value, completion flag, or error code. Outputs consist of the observable call-and-memory trace and, if reached, indefinite loop execution.

Continued execution requires executable indirect targets, compatible call interfaces, accessible memory at every reached numerical address, and valid lifetimes for dependency-derived destinations. No visible validation establishes these conditions.

No allocation size, object boundary, ownership transfer, retention period, or release obligation is established. Dependencies may modify, retain, allocate, or release memory; none of these possibilities may be excluded.

## Behavior

### Arithmetic and access model

Bytes, halfwords, and words are respectively 8, 16, and 32 bits. Represented 64-bit results sometimes supply separately consumed lower and upper 32-bit portions. This establishes result dataflow, not a verified wide-result calling convention.

Narrow writes retain the low 8 or 16 bits under a bit-vector interpretation. No saturation or range-error reporting appears.

Address multiplication is numerical scaling, not element indexing. Twice a numerical address is distinct from that address plus two.

Several left shifts and multiplications involve signed 32-bit quantities. Portable behavior for negative operands or overflow is not established. Examples relying on wrapping arithmetic explicitly assume a 32-bit bit-vector model. Right shifts of represented unsigned words are logical shifts.

Alignment, byte order, atomicity, and synchronization remain unresolved. Separately represented accesses must remain distinct. Where multiple reads occur within one expression, their relative evaluation order is not necessarily established.

### Opening calls and halfword writes

Four indirect calls occur before the first direct memory write. The first receives the doubled numerical third argument and the additional incoming word shifted left by four. The third receives the doubled third argument in both argument positions. The second and fourth have no explicit arguments.

The first direct halfword write places the fourth argument at twice the third argument’s numerical address. The next writes the incoming signed halfword shifted left by five, narrowed to 16 bits, at the original third-argument address.

Eight alternating pairs follow:

| Pairs | First destination: 128 times the third-argument address | Second destination: 64 times that address |
|---|---|---|
| First | Fourth argument | Shifted incoming signed halfword |
| Second through fourth | Fourth argument | Low halfword of the third-argument address shifted left by seven |
| Fifth through eighth | Zero | The same retained low halfword |

Within each pair, the 128-times write precedes the 64-times write. These are sixteen distinct writes, not merely two final values.

### Early global captures and clearing

A represented 32-bit address-supplying global is read three times before any of the following clearing stores:

1. The first capture is retained for destinations scaled by 1,048,576 and 524,288.
2. The second capture supplies a destination scaled by 32.
3. The third capture supplies a destination scaled by 64.

Six halfword zero writes then occur in this order:

1. Third capture multiplied by 64.
2. Second capture multiplied by 32.
3. First capture multiplied by 1,048,576.
4. First capture multiplied by 524,288.
5. First capture multiplied by 1,048,576 again.
6. First capture multiplied by 524,288 again.

There are no represented calls between the three captures. This does not establish that the storage is stable or that repeated reads are unobservable.

A separate reset-like global is cleared next. Further explicit clears of that location occur between subsequent call groups and after later halfword phases. Each clear establishes zero only at that write event. Intervening dependencies may change the location.

Calls consume zeros, retained scalar results, shifted results, and separate halves of wide results. No visible success test gates continuation.

### Dependency-derived halfword phases

Successive call groups provide quantities used to form halfword destinations. The represented address forms include:

- Twice a retained result-derived address.
- That address plus its low 24 bits shifted right by 14.
- The retained address itself.
- The retained address multiplied by 256, with or without a dependency-produced displacement.
- A reduced quantity formed from the low 24 bits of an address shifted right by eight.

The masked displacement is data-dependent. It is not established as a fixed field offset and need not preserve halfword alignment.

Values written include zero, low halfwords of shifted addresses, retained values from earlier phases, and narrowed dependency results. Calls intervene between groups and between some calculations and their later uses. Repeated writes and retained captures cannot be collapsed without additional assumptions.

A later zero-derived phase performs twelve distinct 16-bit zero writes at numerical address zero. No guard excludes these accesses. Another reset-like global clear follows.

A subsequent primary-result clearing phase writes halfword zero first at twice a returned address and then at that address. Four secondary-channel clearing groups follow. Each of the first three groups performs four alternating zero writes: doubled address, original address, doubled address, original address. The fourth group performs two zero writes: doubled address, then original address.

### Initial scratch-global zero write

For the remaining description, **scratch global** denotes the represented 32-bit global later captured three times. **Address global** denotes the other global later used for direct destinations and scalar arguments. These names describe roles, not intended semantics or guaranteed storage independence.

**Immediately after the fourth secondary-channel halfword-clearing group, the routine writes zero to the scratch global.** The value is explicitly zero-derived. No indirect call intervenes between the fourth group’s last halfword write and this global write.

The ordering at this boundary is:

| Order | Observable event |
|---|---|
| 1 | Fourth secondary-channel group writes halfword zero at twice its supplied address |
| 2 | That group writes halfword zero at the supplied address |
| 3 | Scratch global receives zero |
| 4 | Five indirect calls execute |
| 5 | A 32-bit zero is written at four times the final returned quantity plus 20 |

This is the initial explicit scratch-global zero write, distinct from the later clear described below. It precedes the long byte/word-processing sequence, the first late address-global capture, and the first late scratch-global capture.

Neither the five immediately following calls nor later dependencies are established to preserve zero. Aliasing may also change the scratch storage. Its subsequent captures must therefore remain actual reads rather than substitutions of this initial zero.

### Byte-selected writes and partial layouts

Many later writes obtain their destination by reading an unsigned byte, zero-extending it, and adding 17. Such destinations range from numerical address 17 through 272 inclusive. This is not a full-width pointer load.

Selector sources include scaled retained quantities plus one, dependency-derived addresses plus one, and numerical address one. Reads recur after calls. Consequently, a later clear may use a different destination from an earlier write even when both selector reads use the same source address.

Selected values include zero, low bytes of shifted results, low bytes of word reads, and narrowed right-shifted unsigned words.

Other byte writes directly target a computed base plus 17 or plus one. These must not be confused with selector-based destination formation.

Word accesses commonly use a computed base plus 20. Other represented layouts include word offsets zero and four, a byte offset 28, and call arguments twelve bytes beyond a computed base. Numerical scaling includes factors 4, 8, 16, 512, and larger powers of two. These access patterns do not establish a common structure, valid allocation extent, or field meaning.

Some phases read two words from a computed base, use one to locate a selector, and write a byte derived from the other. Later selector reads remain fresh even when the underlying word-derived address was retained.

### Direct state bytes and numerical address 68

A retained base supplies a word read whose value is shifted left by ten. The routine then writes byte value eight directly at that base plus 17.

A fresh 32-bit read at numerical address 68 supplies an argument to the following indirect call. After intervening calls, the routine writes byte value five at the same retained base plus 17 and performs a second, separate word read at numerical address 68 for another call.

Neither read may be replaced by the other’s value. Dependencies may alter the location, and the direct byte writes may alias it under some address assignments.

Much later, after the late-global sequence, a third fresh word read at numerical address 68 supplies a word write at eight times a newly returned unsigned quantity plus 20.

The low 30 bits of that unsigned quantity, shifted right by 20, are also retained. After further calls, a distinct word read occurs at this reduced quantity plus 68. Its value is stored at four times another returned quantity plus 20.

The reduced quantity ranges from zero through 1,023 under the represented unsigned interpretation. The computed read therefore ranges from numerical address 68 through 1,091 and is not necessarily aligned. Even when its displacement is zero, it remains a separate later read.

### Late global captures and the later scratch clear

The initial scratch write precedes all captures in this table:

| Capture order | Global read | Retained use |
|---|---|---|
| 1 | First address-global read | Direct byte-clear destination at capture plus 17; later arguments; selector source at twice the capture plus one |
| 2 | First scratch-global read | After calls, shifted left by five for a word-store value |
| 3 | Second scratch-global read | After the later explicit clear and subsequent word-zero store; retained for byte values and arguments |
| 4 | Second address-global read | Direct destination at capture plus 17 for the second scratch capture’s low byte |
| 5 | Third address-global read | Direct byte destination and, after calls, a word-read address scaled by 64 |
| 6 | Third scratch-global read | Destination scaled by 33,554,432 and retained across calls |

The first scratch capture occurs during word/byte processing, long after the initial scratch zero write. It is retained across calls before supplying its shifted word-store value. No preservation assumption links that capture to the initial zero.

Later, after another series of selector-based writes and calls, the scratch global is explicitly cleared again. Five calls follow, then a word zero write at four times a returned quantity plus 20. **Only after that word store does the second scratch-global read occur.** This capture is neither the earlier captured value nor a guaranteed zero.

Five more calls precede the second address-global read and the direct byte write containing the retained second scratch capture’s low byte. Further calls consume that retained scratch value shifted left by two and right by six.

The third address-global capture supplies a direct destination at capture plus 17 for the low byte of the second scratch capture shifted right by 22. Five calls then intervene before a word is read at 64 times the retained third address capture.

That word is stored at four times its own numerical value plus 20. Only then is the scratch global read for the third time. The captured scratch value, multiplied by 33,554,432, determines a destination retained across five calls. The previously captured word is then stored at that destination plus 20.

All six global reads are distinct. Calls and aliasing may change the storage between them.

### Remaining updates and terminal loop

Following the fresh and computed address-68 reads, additional selector writes and call groups occur.

Another global receives an unsigned dependency result shifted right by 18, giving a represented range of zero through 16,383. Later calls are not established to preserve that assignment.

Remaining word writes include secondary-channel-derived destinations, zero values, and retained scaled quantities. No visible error or completion check interrupts progression.

Immediately before the loop, a zero-valued retained index makes numerical address one the selector source. The selected destination receives the low byte of a dependency result shifted left by two. The shifted 32-bit quantity is retained.

Each loop iteration contains five indirect calls, a fresh selector read at numerical address one and one selected byte write, then five further indirect calls.

- The first iteration writes the low byte of the retained unsigned quantity shifted right by 22.
- At the iteration’s end, the retained store-value quantity becomes zero.
- Subsequent iterations therefore write zero through freshly read selectors.
- A separate call-argument quantity is refreshed from a new dependency result shifted left by two.

The loop is unconditional and executes at least once if reached. Dependencies can still fault, fail to return, or cause other effects. No normal return, cancellation path, or explicit error exit is represented.

## Side effects

The contract is an ordered trace, not a transaction.

- Earlier effects remain if a later operation faults or does not return.
- No rollback, cleanup, diagnostic output, or explicit error status is visible.
- Repeated stores remain distinct when intermediate writes are observable.
- Fresh reads remain distinct even when their addresses match.
- Both explicit scratch-global zero writes are observable state updates; neither guarantees a later zero capture.
- Unknown dependencies may alter globals, selectors, accessed memory, or memory lifetime.
- No locking, reentrancy protection, atomicity guarantee, or cross-thread ordering contract is established.

Final memory contents depend on aliasing, dependency behavior, access semantics, and how far execution progresses.

## Dependencies

The supplied opaque identity **F-fb070cc7f89c** identifies this routine. No separate opaque function IDs are supplied for its indirect callees. It must not be treated as its own dependency merely because it is the only mapped identity.

Indirect dependencies remain **documented_only**. Their visible interfaces include zero through four explicit arguments, primary scalar results, separately consumed halves of represented wide results, and secondary-channel outputs.

Targets are constructed from incoming control-flow state or embedded control-flow quantities and offsets. Target identity, equivalence, complete signatures, preservation rules, ownership, retention, failure behavior, and nonreturn behavior are unresolved. Similar target-construction patterns do not establish identical contracts.

## Acceptance examples

These are conditional static criteria, not executed tests. Examples assume preceding operations complete and all required destinations are accessible.

1. **Opening order.** The fourth argument is written at twice the third-argument address before the shifted incoming halfword is written at the original address. Reversal changes the trace.

2. **Narrowing.** Under 32-bit bit-vector arithmetic, a third-argument address of 65,538 shifted left by seven has low halfword 256. The associated narrow writes contain 256.

3. **Distinct early captures.** If the three early global reads yield 1, 2, and 3, the six clearing addresses are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

4. **Initial scratch clear.** If the fourth secondary-channel address is 100, its final two halfword clears target 200 and 100. The scratch-global zero write follows before any call in the next five-call chain. The word-zero store follows those five calls.

5. **Zero need not persist.** If a dependency changes the scratch global after its initial zero write, the first later scratch read captures the changed value. Substituting zero violates the represented read behavior.

6. **Selector mutation.** A selector byte of 200 directs a write to address 217. A later selector read after a dependency uses the then-current byte, not automatically the earlier destination.

7. **Separate address-68 reads.** If the reads following the direct byte-eight and byte-five writes yield 100 and 200, their respective calls receive those values independently. The later word-store source may observe a third value.

8. **Computed read.** If the later unsigned result is 3,145,728, its reduced quantity is three. The subsequent computed word read occurs at address 71, not 68.

9. **Later scratch capture.** A nonzero second scratch capture, despite the later explicit clear, supplies the subsequent byte values and shifted arguments. Later mutations do not change retained uses retroactively.

10. **Retained late destinations.** Mutating the address global after its third capture does not change the later read at 64 times that capture. Mutating the scratch global during the following calls does not change the destination derived from its third capture.

11. **Loop transition.** The first loop byte write uses the retained quantity shifted right by 22; later loop byte writes are zero. Each completed iteration still performs a fresh selector read and ten indirect calls.

## Uncertainties

The following remain **documented_only**:

- Actual machine-level boundaries and completeness of represented control flow.
- Calling convention and origins of additional incoming state.
- Indirect dependency identities and contracts.
- Wide-result and secondary-channel interpretation.
- Signed-shift, overflow, and address-conversion semantics.
- Memory map, low-address accessibility, alignment, and byte order.
- Width and conversion behavior of the incompletely typed address global.
- Widths and overlap of other incompletely typed globals.
- Object identity, bounds, ownership, lifetime, and release behavior.
- Asynchronous mutation and hardware-specific access effects.
- Reachability of later phases and the terminal loop.
- Any initialization, protocol, or device-control meaning.

Warnings concerning omitted unreachable regions and overlapping global storage limit confidence in completeness. They do not establish validation, stable globals, safe allocations, cleanup, or additional exits.

## Evidence

This contract uses static inspection of the supplied representation only. Prior prose, comments, and reviewer feedback are not independent proof.

Established observations include explicit access widths; alternating halfword writes; three early global captures; twelve zero-address halfword writes; four secondary-channel clearing groups; the initial scratch zero write immediately following the fourth group; its following five-call chain and word-zero store; the distinct later scratch clear; retained global captures; fresh selector reads; separate numerical-address-68 reads; and the unconditional terminal loop.

Initialization and control interpretations are inferred intent only. Dependency semantics and target execution remain unresolved.

No tools, implementation access beyond the supplied representation, runtime tests, or memory traces were used. Acceptance examples describe conditional expectations, not observed execution.
